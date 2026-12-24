# Examen diario — Semana 31, Día 2: Buffer cache

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 31, Día 2: *Buffer cache*), `FUNDAMENTALS/S31D2_BUFFER_CACHE.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Cabeceras de búfer, tabla *hash* y cadenas.
  - Conjuntos de trabajo, LRU, inserción en el punto medio y *touch count*.
  - Estados de un búfer y clones de lectura consistente.
  - Lecturas lógicas paso a paso; búferes libres.
  - Esperas por un búfer concreto; bloques calientes.
  - Lecturas directas en serie.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Shared pool* → Semana 31, Día 3; *redo buffer* → Día 4; PGA → Día 5.
  - Planes y elección de accesos → Semana 32; *undo* interno, *latches* y esperas en detalle → Semana 33.
  - Diseño de índices → Semana 35; Cache Fusion y RAC → Semana 49.
  - Asesor de la caché y *pools* `KEEP`/`RECYCLE` (Semana 18, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué contiene la cabecera de un búfer y por qué existe separada del bloque?

2. ¿Cómo localiza Oracle un bloque en la caché y qué protege el *latch* `cache buffers chains`?

3. ¿Por qué los bloques leídos se insertan en el punto medio de la LRU y no en el extremo caliente?

4. ¿Por qué el contador de toques se incrementa como máximo una vez cada pocos segundos y por qué acceder a un búfer no lo mueve?

5. ¿Qué es un clon de lectura consistente? ¿Qué costes tiene mantener muchos?

6. Distingue `consistent gets`, `db block gets` y `physical reads`.

7. Compara `buffer busy waits`, `read by other session` y `latch: cache buffers chains`.

8. ¿Cuándo decide Oracle leer directamente a la PGA en un recorrido en serie? ¿Qué debe hacer antes?

9. ¿Qué significa `free buffer waits` y por qué no siempre se resuelve con más caché?

---

## Sección práctica

**Ejercicio 1. Buscar una víctima.** Desde el extremo frío, la LRU contiene (contador de toques / sucio / fijado):

| Orden | Búfer | Toques | Sucio | Fijado |
| --- | --- | --- | --- | --- |
| 1 | A | 1 | Sí | No |
| 2 | B | 5 | No | No |
| 3 | C | 1 | No | Sí |
| 4 | D | 0 | No | No |

a) Recorre la lista e indica qué se hace con cada búfer.
b) ¿Cuál se reutiliza?
c) ¿Qué ocurre después con A?
d) ¿Qué pasaría si se recorriesen cientos de búferes sucios sin encontrar ninguno libre?
e) ¿Dónde se insertará el nuevo bloque?

**Ejercicio 2. Diagnosticar esperas.** Indica la causa probable, cómo confirmarla y una acción:

a) `buffer busy waits` sobre un bloque de datos, siempre el mismo, durante inserciones masivas concurrentes.
b) `latch: cache buffers chains` con CPU al 95 % y sin apenas lecturas físicas.
c) `read by other session` cuando 40 usuarios abren el mismo informe a las 9:00.
d) `free buffer waits` con latencia de escritura de 30 ms.
e) `write complete waits`.

**Ejercicio 3. El índice de la derecha.** 500 sesiones insertan pedidos con `id` generado por una secuencia. Aparecen `buffer busy waits` y `enq: TX - index contention`.

a) Explica por qué todas compiten por el mismo bloque.
b) ¿Qué ocurre cuando ese bloque se llena?
c) Compara tres mitigaciones y el coste de cada una.
d) ¿Ayudaría aumentar `DB_CACHE_SIZE`? ¿Por qué?
e) ¿Por qué un índice de clave invertida complica las búsquedas por rango?

**Ejercicio 4. Un plan que no cambió.** Un informe lee por completo una tabla que ha crecido de 6 a 14 GB. El plan es idéntico, pero ha pasado de `db file scattered read` a `direct path read` y tarda el triple en su segunda ejecución del día.

a) Explica el cambio.
b) ¿Por qué la segunda ejecución ya no se beneficia de la primera?
c) ¿Qué es `enq: KO - fast object checkpoint` y por qué aparece?
d) ¿Es malo este comportamiento para el resto de la base?
e) ¿Qué dos preguntas te harías antes de intentar evitarlo?

**Ejercicio 5. Lecturas consistentes.** Una consulta de 20 minutos lee una tabla que se actualiza sin parar. `CR blocks created` se dispara y la consulta tarda mucho más que por la noche.

a) ¿Qué trabajo adicional realiza por cada bloque modificado?
b) ¿Qué lecturas físicas inesperadas puede provocar?
c) ¿Por qué puede aumentar la contención en las cadenas?
d) ¿Qué error podría aparecer si se alarga más? Explícalo en términos generales.
e) Propón dos soluciones.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Dirección, objeto, estado, contador, punteros a cadena y listas, *pins*. Permite localizar y gestionar sin tocar el bloque. |
| T2 | *Hash* de archivo y bloque → *bucket* → cadena. Protege las cadenas de un grupo de *buckets* mientras se recorren o modifican. |
| T3 | Un bloque leído una sola vez no debe desplazar a los que se usan con frecuencia. |
| T4 | Evita que una ráfaga de una sola operación lo haga parecer caliente; no moverlo ahorra trabajo con *latch*. |
| T5 | Copia del bloque reconstruida a un SCN anterior con *undo*. CPU, lecturas de *undo*, más búferes y cadenas más largas. |
| T6 | Lecturas lógicas a un SCN, lecturas de la versión actual (para modificar) y bloques traídos del disco. |
| T7 | Búfer fijado en modo incompatible; otra sesión lo está leyendo; competencia por recorrer la cadena (accesos muy frecuentes). |
| T8 | Según el tamaño del segmento respecto a la caché, los bloques ya presentes y los sucios. Antes escribe los bloques sucios del objeto. |
| T9 | No se encuentran búferes reutilizables: DBWn no limpia a tiempo. Puede deberse a E/S de escritura lenta. |
| P1 | a) A: sucio, a la lista de escritura. B: supera el umbral, pasa al extremo caliente con el contador reducido. C: fijado, se salta. D: víctima. b) D. c) DBWn lo escribe y podrá reutilizarse. d) Aviso a DBWn y `free buffer waits`. e) Punto medio. |
| P2 | a) Bloque caliente: `P1`/`P2`/`P3` y ASH; repartir las inserciones. b) Bloques leídos lógicamente sin parar: hijo del *latch* y `TCH`; reducir lecturas lógicas. c) Lecturas concurrentes de los mismos bloques: revisar plan o escalonar. d) DBWn o almacenamiento: E/S asíncrona, escritores, discos. e) El búfer se está escribiendo: mejorar la escritura. |
| P3 | a) Las claves crecientes van a la hoja más a la derecha. b) Se divide y las demás esperan esa transacción interna. c) Partición *hash* del índice (más accesos en rangos), secuencia escalable (claves menos compactas), clave invertida (pierde rangos), con más caché de secuencia como ayuda. d) No: el bloque ya está en memoria; el problema es la concurrencia. e) Las claves contiguas quedan dispersas. |
| P4 | a) Al crecer superó el umbral y pasó a lectura directa. b) Los bloques van a la PGA y no quedan en la caché. c) Escritura previa de los bloques sucios del segmento. d) No: protege la caché, aunque añade E/S. e) ¿Necesita leer toda la tabla? ¿Cuántas ejecuciones concurrentes hay? |
| P5 | a) Clonar el bloque y aplicar *undo* hasta su SCN. b) Bloques de *undo*. c) Más clones por bloque: cadenas más largas. d) `ORA-01555`: el *undo* necesario ya se sobrescribió. e) Ejecutarla en horas tranquilas o en una *standby*; hacerla más rápida o separarla de los bloques activos. |

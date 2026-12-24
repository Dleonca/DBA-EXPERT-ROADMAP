# Examen diario — Semana 35, Día 4: Índices Oracle

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 35, Día 4: *Índices Oracle*), `FUNDAMENTALS/S35D4_INDICES_ORACLE.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y elección):**
  - Estructura del B*-tree; entradas únicas y no únicas.
  - Recorridos de índice.
  - Estadísticas y *clustering factor*.
  - Variantes: clave inversa, descendente, basados en funciones, compresión.
  - Índices *bitmap* y su bloqueo; tablas organizadas por índice.
  - Índices locales y globales; indexación parcial (visión general).
  - Índices invisibles e inutilizables; seguimiento de uso.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Metodología de diseño de índices → Semana 35, Día 5.
  - Trabajo práctico con el CBO y asesores → Semana 37.
  - RAC → Semana 49; almacenes de datos → Semana 66; diseño de particiones → Semana 68.
  - Índices de dominio, JSON y vectoriales: solo se exige saber que existen.
  - Divisiones 50/50 y 90/10 (Semana 34, Día 4) y *enqueues* (Semana 33, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué indica `BLEVEL` y por qué rara vez supera 3?

2. ¿En qué se diferencia una entrada de un índice único de la de uno no único?

3. Compara `INDEX FULL SCAN` e `INDEX FAST FULL SCAN`.

4. ¿Qué mide el *clustering factor* y entre qué valores se mueve? ¿Por qué solo puede ser bueno para un orden?

5. ¿Por qué ASSM puede hacer que el *clustering factor* parezca peor de lo que es? ¿Qué preferencia lo corrige?

6. ¿Qué problema resuelve un índice de clave inversa y qué se pierde?

7. ¿Por qué los índices *bitmap* no son adecuados para OLTP?

8. ¿Qué es una tabla organizada por índice y qué particularidad tienen sus índices secundarios?

9. ¿Qué diferencia hay entre un índice `INVISIBLE` y uno `UNUSABLE`?

---

## Sección práctica

**Ejercicio 1. Interpretar estadísticas.** Una tabla tiene 10 millones de filas en 200.000 bloques. Sus índices:

| Índice | `BLEVEL` | `LEAF_BLOCKS` | `DISTINCT_KEYS` | `CLUSTERING_FACTOR` |
| --- | --- | --- | --- | --- |
| IX_FECHA | 2 | 26.000 | 3.600 | 215.000 |
| IX_CLIENTE | 2 | 28.000 | 400.000 | 9.600.000 |

a) ¿Cómo valoras cada *clustering factor*?
b) Estima los bloques de tabla que costaría leer el 1 % de las filas con cada índice.
c) ¿Con cuál sería razonable un recorrido completo ya con ese 1 %?
d) ¿Se arregla `IX_CLIENTE` reconstruyéndolo?
e) ¿Qué opciones reales hay para agrupar por cliente y qué coste tienen?

**Ejercicio 2. Identificar el recorrido.** Existe `IX (region, fecha, importe)`; `region` tiene 6 valores y `fecha` no admite nulos. Indica el acceso probable:

a) `region = 'N' AND fecha >= :f`.
b) `fecha = :f` sin condición sobre `region`.
c) `SELECT region, SUM(importe) … GROUP BY region` sobre toda la tabla.
d) `SELECT MAX(id)` con `id` como clave primaria.
e) `UPPER(cliente) = 'ANA'` con índice sobre `cliente`. Corrígelo.
f) `WHERE codigo IS NULL` con índice solo sobre `codigo`. Explica y propón una solución.

**Ejercicio 3. Bitmap en el sitio equivocado.** Se crea un índice *bitmap* sobre `pedidos.estado` (4 valores) en una base OLTP. Aparecen `enq: TX - row lock contention` y `ORA-00060` entre sesiones que modifican pedidos distintos.

a) Explica por qué se bloquean filas diferentes.
b) ¿Cuántas entradas toca un cambio de estado?
c) ¿Qué harías de inmediato y qué índice pondrías en su lugar?
d) ¿En qué entorno sería una buena elección? Da un ejemplo de consulta.
e) Una carga nocturna actualiza 5 millones de filas en una tabla con *bitmap*. ¿Qué estrategia usarías?

**Ejercicio 4. La hoja caliente.** Una clave primaria basada en secuencia sufre contención con 300 sesiones insertando. Hay consultas `WHERE id BETWEEN …`.

a) ¿Es válida la clave inversa?
b) Explica cómo ayuda un índice global particionado por *hash* y qué ocurre con los rangos.
c) ¿Qué aporta una secuencia escalable y qué inconveniente tiene?
d) ¿Cuál elegirías aquí? Justifícalo.
e) ¿Cómo sustituirías el índice sin quedarte sin él?

**Ejercicio 5. Tablas particionadas y retirada de índices.** `movimientos` está particionada por mes (84 particiones) y tiene un índice global no particionado sobre `cuenta_id` y uno local sobre `fecha`.

a) Se elimina una partición antigua sin cláusulas adicionales. ¿Qué pasa con cada índice?
b) ¿Qué aporta `UPDATE GLOBAL INDEXES` desde 12c y qué queda pendiente después?
c) Si `cuenta_id` tuviera un índice local, ¿cuántas particiones de índice recorrería una búsqueda sin fecha?
d) Se requiere unicidad de `operacion_id`. ¿Puede ser local?
e) Describe el procedimiento seguro para retirar un índice que parece no usarse.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Niveles de ramas sobre las hojas. Cada rama tiene cientos de hijos: pocos niveles cubren millones de hojas. |
| T2 | El `ROWID` es un dato en el único y forma parte de la clave en el no único. |
| T3 | En orden y bloque a bloque; todos los bloques con lecturas multibloque, sin orden. |
| T4 | Cambios de bloque de tabla al recorrer el índice: del número de bloques al de filas. La tabla solo tiene un orden físico. |
| T5 | Reparte filas consecutivas entre varios bloques que estarán en caché. `TABLE_CACHED_BLOCKS`. |
| T6 | La hoja caliente de claves crecientes; se pierden los recorridos por rango. |
| T7 | Un cambio bloquea la entrada que cubre muchas filas: serialización y deadlocks. |
| T8 | Las filas están en las hojas de la clave primaria; usan `ROWID` lógicos con una suposición que puede quedar obsoleta. |
| T9 | Se mantiene, pero el optimizador lo ignora; no se mantiene y no tiene segmento. |
| P1 | a) `IX_FECHA`, casi ideal; `IX_CLIENTE`, casi el peor. b) ≈ 2.150 y ≈ 96.000. c) `IX_CLIENTE`. d) No: depende del orden de la tabla. e) Reorganizar por cliente, *attribute clustering* o IOT: empeora el orden por fecha y exige mantenimiento. |
| P2 | a) `INDEX RANGE SCAN`. b) `INDEX SKIP SCAN` posible. c) `INDEX FAST FULL SCAN`: cubre la consulta. d) `INDEX FULL SCAN (MIN/MAX)`. e) Recorrido completo: índice basado en función. f) Las claves nulas no se indexan: índice con una constante o columna no nula adicional. |
| P3 | a) Comparten entrada de *bitmap* por rango de `ROWID`. b) Al menos dos: la del valor antiguo y la del nuevo. c) Eliminarlo o hacerlo inutilizable tras valorar el impacto; B-tree compuesto, si alguna consulta lo necesita. d) Almacén con carga por lotes: combinar `region`, `canal` y `estado`. e) Marcar inutilizables los índices, cargar y reconstruir. |
| P4 | a) No: perdería los rangos. b) Reparte las inserciones en varios puntos; los rangos siguen siendo posibles, pero recorren todas las particiones. c) Prefijo por instancia y sesión: claves largas y sin orden temporal. d) *Hash* global: conserva la igualdad y admite los rangos con sobrecoste. e) Crear el nuevo `INVISIBLE` y `ONLINE` sobre las mismas columnas y alternar la visibilidad; con la clave primaria, reasociar la restricción. |
| P5 | a) El global queda `UNUSABLE` (si la partición tenía filas); del local desaparece solo su partición. b) Mantiene el índice utilizable con limpieza diferida: quedan entradas huérfanas hasta el trabajo automático. c) 84. d) Solo si incluye la clave de partición; en otro caso, global. e) Revisar el uso en un ciclo completo, guardar la definición, `INVISIBLE`, observar y eliminar. |

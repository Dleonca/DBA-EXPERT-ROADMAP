# Examen diario — Semana 27, Día 2: Shared buffers

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 27, Día 2: *Shared buffers*), `FUNDAMENTALS/S27D2_SHARED_BUFFERS.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y dimensionamiento):**
  - Estructuras del *buffer pool*: bloques, descriptores, tabla de correspondencia particionada, etiqueta.
  - Estado de un búfer (referencias, uso, sucio, válido) y su ciclo de vida.
  - Búferes locales y tablas temporales.
  - Estrategias de acceso y anillos.
  - Relación con la caché del SO; dimensionamiento basado en medidas.
  - Operaciones que recorren todo el *pool*; precalentamiento y desalojo para pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Pins*, bloqueos de contenido, barrido del reloj en detalle y vías de escritura → Semana 27, Día 3.
  - Contextos de memoria y `work_mem` interno → Día 4.
  - *Checkpoints* en detalle → Semana 29; *vacuum* interno → Semana 30.
  - *Buffer cache* de Oracle → Semana 31; benchmarking → Semana 38.
  - La regla inicial del 25 % (Semana 15, Día 2) se da por conocida.

---

## Sección teórica

1. ¿Qué tres estructuras forman el *buffer pool* y qué papel tiene cada una para localizar una página?

2. ¿Qué identifica la etiqueta de un búfer? ¿Por qué usa el archivo de la relación y no su OID?

3. ¿Por qué la tabla de correspondencia está particionada y qué patrón de carga genera contención en ella?

4. Distingue el contador de referencias del contador de uso. ¿Qué decide cada uno respecto al desalojo?

5. ¿Qué son los búferes locales? Cita dos diferencias con los compartidos y su efecto en el diagnóstico.

6. ¿Para qué sirven los anillos? Compara los de lectura masiva, escritura masiva y *vacuum*.

7. ¿Por qué `blks_read` no equivale a lecturas de disco? ¿Qué medida ayuda a distinguirlas?

8. Da cuatro razones por las que aumentar `shared_buffers` puede no mejorar, o incluso empeorar, el rendimiento.

9. ¿Qué problema resuelve el precalentamiento y cómo funciona la recarga automática tras un reinicio?

---

## Sección práctica

**Ejercicio 1. Cálculos.** Un servidor tiene 128 GB de RAM y `shared_buffers = 32GB`.

a) ¿Cuántos búferes hay y cuánto ocupan aproximadamente sus descriptores?
b) ¿A partir de qué tamaño de tabla un recorrido secuencial usa un anillo?
c) ¿Cuántos búferes ocupará como máximo el anillo de ese recorrido? ¿Qué porcentaje del *pool* representa?
d) Una tabla de 6 GB se recorre completa. ¿Qué ocurre con la caché?
e) ¿Por qué el segundo recorrido de una tabla de 100 GB no aparece como aciertos en `shared_buffers`, aunque pueda ser algo más rápido?

**Ejercicio 2. Leer el estado.** `pg_buffercache_usage_counts()` devuelve, en un *pool* de 2.097.152 búferes: uso 0 → 180.000; 1 → 210.000; 2 → 95.000; 3 → 72.000; 4 → 60.152; 5 → 1.480.000.

a) ¿Qué porcentaje tiene uso 5 y qué indica?
b) ¿Basta este dato para decidir ampliar `shared_buffers`? ¿Qué más mirarías?
c) Escribe una consulta que muestre las diez relaciones de la base actual con más búferes en caché.
d) ¿Por qué esa consulta debe filtrar por la base y unir por `relfilenode`?
e) ¿Por qué no conviene ejecutarla cada segundo?

**Ejercicio 3. Decidir el tamaño.** Para cada caso indica si ampliarías `shared_buffers` y por qué:

a) RAM de 64 GB, `shared_buffers = 16GB`, desalojos casi nulos en contexto `normal`.
b) RAM de 256 GB, `shared_buffers = 8GB`, desalojos altos y crecientes, esperas `LWLock:BufferMapping`; conjunto de trabajo estimado en 45 GB.
c) Las lecturas tardan de media 0,02 ms.
d) Las lecturas tardan 9 ms, no queda RAM libre y el conjunto de trabajo es de 2 TB.
e) La aplicación crea y elimina miles de tablas por hora y `shared_buffers` es de 200 GB.
f) Describe el procedimiento de ajuste que seguirías en el caso b.

**Ejercicio 4. Casos de comportamiento.** Explica la causa y la solución:

a) Un informe que usa una tabla temporal de 5 GB genera mucha E/S con `local read` y `local written`, aunque el servidor tiene memoria libre.
b) Tras un reinicio planificado, el servicio tarda 40 minutos en volver a sus tiempos normales.
c) Un `COPY` masivo va más lento de lo esperado y muestra escrituras propias en contexto `bulkwrite`.
d) Tras un `VACUUM FULL` de una tabla, sus páginas ya no están en caché.
e) Un `TRUNCATE` de una tabla grande tarda varios segundos en un servidor con un *pool* enorme.

**Ejercicio 5. Diseñar una prueba.** Quieres comparar una consulta con la caché fría y caliente.

a) ¿Cómo medirías aciertos y lecturas en cada ejecución?
b) ¿Cómo vaciarías la relación de `shared_buffers` sin reiniciar y desde qué versión?
c) ¿Por qué, aun así, la prueba puede no ser "fría"?
d) ¿Qué parámetro activarías para distinguir el origen de las lecturas?
e) ¿Por qué no harías esta prueba en producción?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Bloques (copia de la página), descriptores (estado y etiqueta) y tabla de correspondencia (etiqueta → número de búfer). |
| T2 | Tablespace, base, archivo, *fork* y bloque. Tras una reescritura cambia el archivo, no el OID: las páginas antiguas dejan de corresponder. |
| T3 | Para repartir la contención en 128 particiones con su *LWLock*. Muchas sesiones cargando y desalojando páginas (conjunto de trabajo que no cabe). |
| T4 | Referencias: procesos que lo tienen fijado, impide el desalojo. Uso (0–5): popularidad reciente, retrasa la elección como víctima. |
| T5 | Memoria privada para tablas temporales (`temp_buffers`): sin bloqueos compartidos ni WAL de datos, invisibles en `pg_buffercache` y contados como `local`. |
| T6 | Evitar que las operaciones masivas expulsen el conjunto de trabajo: 256 KB, 16 MB y `vacuum_buffer_usage_limit` (16+). |
| T7 | Puede servirlas la caché del SO. El tiempo con `track_io_timing`: microsegundos frente a milisegundos. |
| T8 | El conjunto ya cabe; el SO ya las servía; menos memoria para SO y `work_mem`; más páginas sucias por *checkpoint*; recorridos del *pool* más caros; tablas de páginas sin páginas enormes. |
| T9 | La caché fría tras reinicios. `autoprewarm` guarda la lista de bloques y un trabajador los recarga. |
| P1 | a) 4.194.304; unos 256 MB. b) Más de 8 GB (un cuarto). c) 32 (256 KB), en torno al 0,0008 %. d) No supera el umbral: usa la estrategia normal y puede ocupar hasta 6 GB. e) El anillo reutiliza sus pocos búferes; la mejora procede de la caché del SO. |
| P2 | a) ≈ 70,6 %: caché mayoritariamente caliente. b) No: desalojos, latencia de lectura, escrituras de clientes y RAM disponible. c) `pg_buffercache` unida a `pg_class` por `pg_relation_filenode(oid)`, agrupada y ordenada. d) El *pool* es de todo el clúster y los números de archivo pueden repetirse entre bases. e) Recorre todos los descriptores; usar el resumen. |
| P3 | a) No: ya cabe. b) Sí: el conjunto no cabe en el *pool*, pero sí en la RAM. c) Aporta poco: las sirve el SO. d) No resuelve: reducir lecturas, más RAM o mejor almacenamiento. e) No (o reducirlo): recorridos por eliminación. f) Pasos progresivos con carga real, midiendo desalojos, latencia, *checkpoints* y memoria libre, con reinicio y páginas enormes. |
| P4 | a) `temp_buffers` pequeño: ampliarlo en la sesión antes del primer uso de tablas temporales. b) Caché fría: `autoprewarm`. c) El anillo sucio lo escribe el propio proceso: comportamiento esperado que protege la caché. d) Archivo nuevo: precalentar si hace falta. e) Invalidación de búferes con recorrido del *pool*. |
| P5 | a) `EXPLAIN (ANALYZE, BUFFERS)`. b) Funciones de desalojo de `pg_buffercache` (17, por búfer; ampliadas en la 18). c) La caché del SO conserva las páginas. d) `track_io_timing`. e) Degrada la caché de todos los usuarios. |

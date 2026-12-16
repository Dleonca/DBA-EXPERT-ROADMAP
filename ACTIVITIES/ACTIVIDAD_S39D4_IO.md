# Actividad práctica — Semana 39, Día 4: I/O

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S39D4_IO.md`).

## 1. Las tres métricas y la cola

Un volumen muestra 8.000 IOPS, 64 MB/s y una latencia media de 4 ms con una profundidad de cola de 32. Usa la ley de Little para comprobar la coherencia de los datos y explica qué ocurriría con la latencia si las sesiones aumentaran la profundidad de cola sin que el dispositivo pudiera atender más IOPS.

## 2. Interpretar esperas de E/S

Para cada espera, indica qué operación representa, la clase de problema y la acción:

a) Oracle: `log file sync` de 15 ms con `log file parallel write` de 12 ms.
b) Oracle: `direct path read temp` dominante en un proceso de informes.
c) Oracle: `log file switch (checkpoint incomplete)`.
d) PostgreSQL: esperas `WALSync` altas en todas las confirmaciones.
e) PostgreSQL: `pg_stat_io` muestra que los backends cliente hacen muchas escrituras.

## 3. Modelos de E/S

Compara el modelo de E/S de PostgreSQL (con buffer y `fsync`, E/S asíncrona de lectura en la 18) con el de Oracle (E/S directa y asíncrona, ASM). Explica qué configuración de Oracle activa la E/S directa y asíncrona sobre sistemas de archivos y por qué PostgreSQL protege contra escrituras parciales con `full_page_writes`.

## 4. Diagnóstico y práctica profesional

a) `iostat` muestra `%util` al 100 % en un volumen NVMe, pero la latencia es baja. Explica por qué `%util` engaña.
b) En la nube, un volumen de alto rendimiento no mejora nada. Explica qué límite podría ser la causa.
c) Una LUN compartida con otra aplicación sufre picos de latencia que no se explican desde la base. Indica qué harías.
d) Enumera cinco medidas para reducir la E/S antes de ampliar el almacenamiento y explica por qué la latencia del log de transacciones es la prioridad.

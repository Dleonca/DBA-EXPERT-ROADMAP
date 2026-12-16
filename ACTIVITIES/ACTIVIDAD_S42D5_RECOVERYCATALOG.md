# Actividad práctica — Semana 42, Día 5: Recovery catalog

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S42D5_RECOVERY_CATALOG.md`).

## 1. ¿Hace falta un catálogo?

Decide si usarías un catálogo de recuperación en cada organización y justifica:

a) Una sola base pequeña con retención de 14 días.
b) 60 bases de datos administradas por tres equipos, con informes de cumplimiento centralizados.
c) Una base con Data Guard donde los backups se toman en la standby.
d) Una base que debe conservar backups mensuales durante 7 años con `KEEP FOREVER`.

## 2. Ubicación y protección

Diseña dónde y cómo alojarías la base del catálogo: infraestructura, modo de archivado, estrategia de backup propia (y por qué no debe catalogarse a sí misma), protección de la información que contiene y cómo evitarías que se convierta en un punto único de fallo para los backups productivos.

## 3. Sincronización y control file

a) Explica la relación entre el control file y el catálogo: cuál es la fuente primaria y cuándo se resincroniza.
b) Explica qué valor debe tener `CONTROL_FILE_RECORD_KEEP_TIME` cuando se usa catálogo y por qué.
c) Se perdieron todos los control files y el catálogo no está disponible. Describe cómo recuperarías el control file (autobackup, DBID) y por qué documentar el DBID de cada base es imprescindible.

## 4. Operación del catálogo

a) Tras actualizar los clientes RMAN a una versión más reciente, los backups empiezan a fallar al conectar al catálogo. Explica la causa y la acción.
b) Diseña la delegación del catálogo a tres equipos con mínimo privilegio usando catálogos virtuales privados.
c) Propón un script global almacenado y un informe con vistas `RC_*` del último backup correcto por base.
d) Evalúa los riesgos de `UNREGISTER DATABASE` y `DROP CATALOG`, y qué revisarías sobre licencias.

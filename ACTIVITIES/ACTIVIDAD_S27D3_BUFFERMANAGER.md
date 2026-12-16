# Actividad práctica — Semana 27, Día 3: Buffer manager

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S27D3_BUFFER_MANAGER.md`).

## 1. Lectura de una página

Describe los pasos que sigue `ReadBuffer` cuando la página **no** está en `shared_buffers` y el búfer víctima elegido por el barrido del reloj está sucio. Explica en qué punto puede tener que esperar al WAL y por qué (escritura anticipada).

## 2. ¿Quién escribe?

`pg_stat_io` muestra que los procesos cliente realizan el 45 % de las escrituras de búferes en contexto `normal`, y `maxwritten_clean` crece continuamente en `pg_stat_bgwriter`. Explica qué significa cada señal, por qué es indeseable que escriban los procesos cliente y qué parámetros ajustarías. Indica qué vigilarías después de cambiarlos.

## 3. Lecturas que escriben

Tras una carga nocturna de 200 millones de filas, la primera consulta de informes de la mañana genera escrituras y mucho WAL, aunque solo lee. Explica las causas (bits de pista, imágenes de página completa, sumas de verificación) y qué harías al final de la carga para evitarlo.

## 4. Diagnóstico de esperas y riesgos

Para cada situación, identifica la causa probable y la actuación del material:

a) `LWLock:BufferContent` concentrado en un índice sobre una clave secuencial con miles de inserciones por segundo.
b) `VACUUM` y la réplica esperan en `BufferPin`.
c) Picos de latencia cada vez que se completa un *checkpoint*, con la fase `sync` alta en el registro.
d) Un administrador propone `full_page_writes = off` "para generar menos WAL".
e) Se plantea `io_method = io_uring` en la versión 18 sin comprobar el núcleo.

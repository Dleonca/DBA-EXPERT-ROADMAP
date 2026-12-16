# Actividad práctica — Semana 47, Día 2: Physical standby

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S47D2_PHYSICAL_STANDBY.md`).

## 1. Crear la standby

Redacta el procedimiento para crear una standby física de una base de 5 TB con `DUPLICATE FROM ACTIVE DATABASE`: preparación de la primaria, red (`tnsnames.ora` y listener estático, y por qué es necesario), arranque de la instancia standby, duplicación (y cómo acelerarla), inicio de la aplicación y habilitación del transporte. Indica qué comprobaciones harías al final.

## 2. Modos de apertura

Para cada necesidad, indica el modo adecuado de la standby y sus implicaciones (licencia, capacidad de failover, requisitos):

a) Aplicar redo sin abrir la base.
b) Atender consultas de informes con datos casi en tiempo real.
c) Probar un parche de aplicación con escrituras sobre una copia real y luego descartar los cambios.
d) Validar backups RMAN tomados en la standby.

## 3. Operación a lo largo del tiempo

Para cada evento en la primaria, explica qué ocurre en la standby y qué harías:

a) Se añade un datafile y `STANDBY_FILE_MANAGEMENT` está en `MANUAL`.
b) Se carga una tabla con `NOLOGGING` y la primaria no tiene `FORCE LOGGING`.
c) Se cambian los tamaños de los online redo logs.
d) Se añade un tempfile.
e) Se enchufa una PDB nueva.

## 4. Capacidad y uso

a) Explica por qué la standby debe dimensionarse como la primaria y qué supervisarías de su capacidad de aplicación.
b) Diseña el uso de la standby para descargar los backups de la primaria y explica qué debes tener en cuenta.
c) Explica cuándo usarías una standby en cascada.
d) Explica por qué una snapshot standby no puede ser destino de failover inmediato y qué recurso necesita.

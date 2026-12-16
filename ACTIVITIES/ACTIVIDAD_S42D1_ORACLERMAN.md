# Actividad práctica — Semana 42, Día 1: Oracle RMAN

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S42D1_ORACLE_RMAN.md`).

## 1. Estrategia a partir de RPO/RTO

Una base Enterprise Edition de 6 TB tiene un RPO de 15 minutos y un RTO de 4 horas, y la actividad baja los domingos. Diseña su estrategia RMAN: nivel 0 e incrementales (frecuencia y tipo), backup de archived logs, política de retención (por qué `RECOVERY WINDOW` y no redundancia), autobackup, Block Change Tracking y paralelismo. Justifica cada decisión.

## 2. ¿Qué no cubre RMAN?

Enumera los elementos que RMAN no respalda o que requieren atención especial (archivos de la base, configuración, claves) y explica cómo cubrirías cada uno. Explica en particular por qué perder el keystore deja inservibles los backups cifrados y por qué los online redo logs no se respaldan.

## 3. Mantenimiento del repositorio

Explica qué hace cada comando y qué riesgo tiene si se usa mal: `CROSSCHECK`, `DELETE EXPIRED`, `DELETE OBSOLETE`, `REPORT OBSOLETE`. Después, analiza este caso: una base sin catálogo tiene `CONTROL_FILE_RECORD_KEEP_TIME` en 7 días y una ventana de recuperación de 30 días. ¿Qué puede ocurrir y cómo lo corregirías?

## 4. Supervisión y validación

a) Diseña la supervisión diaria de los backups RMAN: qué vistas consultarías, qué alertas configurarías y qué vigilarías en la FRA.
b) Explica la diferencia entre `BACKUP VALIDATE CHECK LOGICAL` y `RESTORE ... VALIDATE`, y por qué no sustituyen a una restauración de prueba completa.
c) Un DBA hace un backup `FULL` y espera usarlo como base de los incrementales. Explica el error.
d) Indica qué funcionalidades vistas en el material tienen implicaciones de licencia o requieren Enterprise Edition.

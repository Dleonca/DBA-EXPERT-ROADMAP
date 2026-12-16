# Actividad práctica — Semana 43, Día 1: Oracle recovery

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S43D1_ORACLE_RECOVERY.md`).

## 1. Mapa de escenarios

Clasifica cada fallo, indica si requiere recuperación de instancia o de medios, en qué estado debe estar la base (NOMOUNT, MOUNT u OPEN) y la técnica de menor impacto:

a) Corte de energía del servidor.
b) Se borra el datafile de un tablespace de aplicación no crítico.
c) Se pierde el datafile de `SYSTEM`.
d) Se pierde una de las tres copias del control file.
e) Se pierde un miembro de un grupo de redo multiplexado.
f) Se pierde el grupo de redo `CURRENT` completo, sin standby.
g) Un usuario borra por error 2.000 filas hace 10 minutos.

## 2. Cómo decide Oracle

Explica qué elementos determinan si la base necesita recuperación al abrirse (SCN de los datafiles, control file, cabeceras), qué es el *roll forward* y el *rollback*, y qué vistas consultarías para diagnosticar un datafile que requiere recuperación. Explica también qué significa `RESETLOGS` y qué es una nueva *incarnation*.

## 3. Restore frente a recover

Explica la diferencia entre restaurar y recuperar, entre recuperación completa e incompleta, y por qué se prefiere la completa. Para el caso b) del punto 1, describe la recuperación en línea del datafile con la base abierta.

## 4. Preparación

Una auditoría pregunta qué tiene preparado el equipo para recuperar una base crítica. Elabora la lista de preparación del material (multiplexación, autobackup, modo de archivado, Flashback, DBID, verificación previa con `PREVIEW` y `VALIDATE`, runbooks) y explica qué riesgo cubre cada elemento. Indica qué funciones dependen de Enterprise Edition y por qué no basarías procedimientos en Data Recovery Advisor.

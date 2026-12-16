# Actividad práctica — Semana 42, Día 4: Archivelog

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S42D4_ARCHIVELOG.md`).

## 1. ¿ARCHIVELOG o no?

Para cada base, decide el modo de archivado y justifica qué tipo de backup y recuperación permite:

a) Base de producción de facturación con RPO de minutos.
b) Base de pruebas que se recrea cada semana desde un dump.
c) Base que será primaria en Data Guard.
d) Almacén de datos que se recarga cada noche mediante operaciones `NOLOGGING`.

Describe además el procedimiento para pasar una base a ARCHIVELOG y qué harías inmediatamente después.

## 2. Bloqueo por archivado

A las 03:00 la aplicación queda congelada y aparece `ORA-00257`. La FRA está al 100 %. Explica la cadena de causas (grupos de redo, archivado, FRA), qué **no** harías nunca para liberar espacio y el procedimiento seguro para resolverlo sin comprometer la recuperabilidad. Indica qué supervisión habría evitado el incidente.

## 3. Destinos y redo

a) Diseña la configuración de destinos de archivado con dos copias de cada archived log y explica el riesgo de declarar un destino `MANDATORY` que falla.
b) Los cambios de log ocurren cada 40 segundos en hora punta. Explica el problema y cómo dimensionarías los online redo logs.
c) Explica por qué deben multiplexarse los online redo logs y en qué discos.

## 4. NOLOGGING, huecos y entornos especiales

a) Explica qué ocurre en una recuperación con bloques cargados mediante `NOLOGGING` sin `FORCE LOGGING`, y cómo detectarías esas operaciones.
b) Hay un hueco en la secuencia de archived logs. ¿Hasta dónde se puede recuperar?
c) Explica qué cambia en el archivado en una base multitenant y en RAC.
d) Indica qué formato mínimo deben tener los nombres de los archived logs fuera de OMF y por qué.

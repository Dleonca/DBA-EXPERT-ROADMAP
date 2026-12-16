# Actividad práctica — Semana 44, Día 2: Physical replication

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S44D2_PHYSICAL_REPLICATION.md`).

## 1. Conflictos de recuperación

En un standby dedicado a informes, las consultas de 2 horas se cancelan con errores de conflicto de recuperación. En el standby de alta disponibilidad, en cambio, se necesita el menor retraso posible. Explica los tipos de conflicto del material y configura los dos standbys de forma distinta (`max_standby_streaming_delay`, `hot_standby_feedback`, etc.), justificando cada valor y su efecto en el primario.

## 2. Standby con retraso

Diseña un standby con retraso intencionado de 4 horas para protegerse de errores lógicos. Describe cómo recuperarías una tabla borrada por error hace una hora usando ese standby, y explica por qué no puede ser el standby candidato a alta disponibilidad y qué incompatibilidad tiene con `remote_apply`.

## 3. Switchover y failover

a) Redacta el procedimiento de un switchover planificado y explica en qué se diferencia de un failover.
b) Tras un failover, el antiguo primario vuelve a estar disponible. Explica por qué no puede reincorporarse directamente, cómo lo harías con `pg_rewind` y qué requisito debió configurarse desde el principio.
c) Explica qué es el *split-brain* y cómo se previene.

## 4. Lo que no se replica

Enumera lo que no se replica o se comporta de forma distinta en el standby (configuración, slots, tablas unlogged, etc.) y explica qué consecuencia tiene cada elemento tras una promoción. Indica qué criterio seguirías para elegir el standby a promover y qué supervisión específica del hot standby mantendrías.

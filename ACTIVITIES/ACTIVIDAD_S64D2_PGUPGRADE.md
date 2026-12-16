# Actividad práctica — Semana 64, Día 2: pg_upgrade

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S64D2_PG_UPGRADE.md`).

## 1. Modos de transferencia

Compara los modos de `pg_upgrade` (copia, enlace, clonación y, en versiones recientes, intercambio) en tiempo de parada, espacio necesario y posibilidad de vuelta atrás. Elige el modo para cada caso y justifica:

a) Base de 6 TB con poco espacio libre y ventana de 20 minutos.
b) Base de 200 GB con espacio de sobra y necesidad de vuelta atrás inmediata.
c) Base de 3 TB en un sistema de archivos que admite clonación de archivos.

## 2. Preparación y comprobación

Redacta los pasos de preparación de una actualización de PostgreSQL 14 a 18: lectura de notas de versión intermedias, instalación de binarios y extensiones, creación del clúster nuevo con las mismas opciones (y la atención especial a los checksums en la 18), ejecución de `--check` con antelación, ensayo con una copia de producción y backup verificado. Explica qué detecta `--check` y qué no.

## 3. Lo que no se traslada

Enumera lo que `pg_upgrade` no traslada o requiere acción posterior (configuración, estadísticas antes de la 18, WAL, extensiones, réplicas) y explica qué harías con cada elemento. Explica en particular por qué los backups del clúster antiguo no sirven para PITR en el nuevo y qué harías inmediatamente después de la actualización.

## 4. Alta disponibilidad y riesgos

a) Explica qué ocurre con las réplicas de un clúster Patroni tras `pg_upgrade` y cómo las reconstruirías.
b) Explica por qué no combinarías la actualización con un cambio de SO en la misma ventana.
c) Explica qué consideraciones tiene saltar varias versiones a la vez.
d) Diseña la validación posterior a la actualización.

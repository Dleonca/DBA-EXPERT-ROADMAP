# Actividad práctica — Semana 64, Día 1: Migraciones PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S64D1_MIGRACIONES_POSTGRESQL.md`).

## 1. Elegir el método

Para cada migración, elige el método (dump/restore, `pg_upgrade`, replicación lógica, replicación física, herramienta del proveedor) y justifica con los factores de decisión del material (tamaño, ventana, versiones, plataforma, vuelta atrás):

a) Base de 50 GB de PostgreSQL 13 a 17, con ventana de 4 horas un domingo.
b) Base de 4 TB de PostgreSQL 15 a 17 en el mismo servidor, con ventana de 30 minutos.
c) Base de 2 TB de un servidor propio a RDS, con corte de menos de 5 minutos.
d) Traslado de un clúster PostgreSQL 16 a servidores nuevos con la misma versión y el mismo SO.
e) Base de 300 GB que debe cambiar también de distribución de Linux.

## 2. Evaluación previa

Elabora la lista de inventario que harías antes de una migración: extensiones y sus versiones, tamaño y objetos grandes, collations, tablas sin clave primaria, secuencias e identidades, roles y privilegios, parámetros, dependencias de la aplicación y conexiones. Explica qué problema concreto puede aparecer si no se revisa cada elemento.

## 3. Plan de corte

Redacta el resumen de un runbook de corte para el caso c) del punto 1: criterios go/no-go, detención de escrituras, verificaciones, punto de no retorno, redirección de la aplicación y plan de vuelta atrás. Explica por qué hay que ensayar la migración completa con datos representativos y medir los tiempos.

## 4. Validación y postmigración

a) Diseña la validación posterior: estructura, recuentos, sumas de control, integridad, funcionalidad y rendimiento.
b) Explica qué ocurre con las estadísticas tras un dump/restore y qué harías.
c) Explica el riesgo de un cambio de glibc en una migración de plataforma y cómo lo tratarías.
d) Enumera las tareas de postmigración (monitorización reforzada, backups del destino, retirada controlada del origen, inventario).
e) Explica qué restricciones imponen los servicios gestionados a los métodos de migración.

# Actividad práctica — Semana 71, Día 1: Gestión de cambios

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S71D1_GESTION_DE_CAMBIOS.md`).

## 1. Clasificar y autorizar

Clasifica cada cambio (estándar, normal o emergencia), evalúa su riesgo con los criterios del material (impacto, reversibilidad, bloqueos, volumen, dependencias) y decide el tipo de autorización (automatización, revisión entre pares, CAB):

a) Ampliar el almacenamiento de una instancia RDS según el procedimiento habitual.
b) Añadir una columna `NOT NULL` con valor por defecto a una tabla de 800 millones de filas.
c) Aplicar la versión menor trimestral de PostgreSQL en un clúster Patroni.
d) Corregir un parámetro que está provocando un incidente Sev 1.
e) Actualizar 30 millones de filas para corregir un error de datos.

## 2. Bloqueos y operaciones en línea

Explica la cola de bloqueos de PostgreSQL: por qué un `ALTER TABLE` que espera un bloqueo detiene a las sesiones que llegan detrás. Diseña una migración segura con `lock_timeout` y reintentos, y la creación de un índice y una restricción sin bloqueos prolongados (`CONCURRENTLY`, `NOT VALID` + validación). Explica qué limitaciones tiene `CREATE INDEX CONCURRENTLY` y qué ofrece Oracle con la redefinición en línea, recordando que su DDL confirma implícitamente.

## 3. Vuelta atrás y patrones

a) Para el cambio b) del punto 1, redacta el plan de vuelta atrás y los criterios de abandono, y explica cuándo es preferible corregir hacia delante.
b) Describe el patrón expandir/contraer para renombrar una columna sin parada.
c) Diseña la ejecución del cambio e) en lotes y explica su efecto en el WAL/redo, las réplicas y el bloat/undo.
d) Redacta el contenido de un registro de cambio normal.

## 4. Proceso y métricas

a) Diseña la integración de los cambios de esquema en CI/CD con revisión entre pares y comprobaciones automáticas de migraciones.
b) Explica cómo se usan el calendario de cambios, las ventanas y las congelaciones, y su relación con el presupuesto de errores.
c) Explica cómo detectarías cambios no registrados.
d) Define métricas del proceso (tasa de fallo de cambios, tiempo de entrega) y explica por qué un proceso de aprobación pesado no reduce por sí solo los fallos.

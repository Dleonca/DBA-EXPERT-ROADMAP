# Actividad práctica — Semana 61, Día 2: Aurora PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S61D2_AURORA_POSTGRESQL.md`).

## 1. Arquitectura

Explica la arquitectura de Aurora PostgreSQL: clúster, almacenamiento distribuido con copias en varias zonas y quórum, réplicas que comparten el volumen, y los endpoints (escritor, lector, personalizados, de instancia). Explica por qué una réplica de Aurora tiene un retraso típicamente menor que una réplica de lectura de RDS.

## 2. Diferencias con PostgreSQL estándar

Para cada práctica de un DBA de PostgreSQL autogestionado, indica si aplica en Aurora y qué cambia:

a) Configurar `archive_command` y usar pgBackRest.
b) Ajustar los checkpoints y `max_wal_size`.
c) Dimensionar `shared_buffers` como en un servidor normal.
d) Leer en la réplica justo después de escribir en el primario.
e) Actualizar a la nueva versión de la comunidad el mismo día de su publicación.

## 3. Elegir Aurora o RDS

Decide entre Aurora y RDS for PostgreSQL para cada sistema y justifica:

a) Aplicación con muchas lecturas que necesita varias réplicas con poco retraso.
b) Base pequeña con carga estable y presupuesto ajustado.
c) Sistema con DR entre regiones con RPO de segundos.
d) Entorno de pruebas con carga muy variable y periodos sin uso.
e) Carga con mucha E/S por consultas ineficientes en el modelo Standard.

Explica la diferencia entre Aurora Standard e I/O-Optimized y entre provisionado y Serverless v2.

## 4. HA, clones y pruebas

a) Diseña la alta disponibilidad: réplicas en otras zonas del mismo tamaño, niveles de prioridad de failover y cómo deben reconectar las aplicaciones (RDS Proxy o controladores conscientes del failover).
b) Explica cómo usarías el clonado rápido para probar una migración de esquema.
c) Describe una prueba de failover y qué medirías.
d) Explica qué ofrece Aurora Global Database y qué opción hay para Oracle según el material.

# Actividad práctica — Semana 40, Día 4: Backups físicos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S40D4_BACKUPS_FISICOS.md`).

## 1. ¿Por qué no basta copiar archivos?

Un administrador de sistemas propone respaldar PostgreSQL copiando `PGDATA` con `rsync` cada noche, con el servidor en marcha. Explica por qué la copia resultante es inconsistente (copia *fuzzy*, páginas rotas), qué papel juega el WAL para hacerla restaurable y qué hace PostgreSQL con las imágenes completas de página durante un backup en caliente.

## 2. Elegir el tipo de backup físico

Para cada entorno, elige el tipo de backup físico y justifica:

a) Servidor de desarrollo que puede pararse cada noche.
b) Base de 300 GB en producción sin herramientas especializadas.
c) Base de 20 TB con requisitos de retención, cifrado e incrementales.
d) Clúster con los datos en dos volúmenes distintos y una cabina con snapshots no atómicos entre volúmenes.

Explica también la diferencia entre backup completo, diferencial e incremental, y qué aporta PostgreSQL 17 de forma nativa.

## 3. Restricciones del backup físico

Para cada intención, indica si es posible con un backup físico y por qué:

a) Restaurar solo la base `ventas` del clúster.
b) Restaurar un backup de PostgreSQL 16 en un servidor con PostgreSQL 17.
c) Restaurar en un servidor con otra versión de glibc.
d) Recuperar los datos de una tabla `unlogged`.
e) Obtener una copia limpia de una tabla con bloques corruptos en el origen.

## 4. API de bajo nivel y buenas prácticas

a) Un script heredado usa `pg_start_backup()` y `pg_stop_backup()` y cierra la sesión entre ambas llamadas. Explica qué problemas tiene en versiones actuales.
b) Explica por qué nunca se debe eliminar `backup_label` de una copia.
c) Diseña una estrategia física para una base crítica aplicando la regla 3-2-1, la protección del WAL (qué vigilarías en `pg_stat_archiver`), los checksums, la verificación y la restauración periódica.
d) Compara el backup físico de PostgreSQL con RMAN.

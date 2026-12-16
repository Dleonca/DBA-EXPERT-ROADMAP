# Actividad práctica — Semana 29, Día 1: WAL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S29D1_WAL.md`).

## 1. ¿De dónde sale tanto WAL?

Un servidor genera 900 GB de WAL al día con un volumen de negocio modesto. Las réplicas se retrasan y el archivado se satura. Plantea al menos cinco hipótesis sobre el origen del WAL según el material y, para cada una, indica qué fuente usarías para confirmarla (`pg_stat_wal`, `EXPLAIN (ANALYZE, WAL)`, `pg_stat_statements`, `pg_walinspect`, `pg_waldump --stats`, diferencias de LSN).

## 2. Interpretar esperas del WAL

Explica qué indica cada espera y qué actuación propondrías:

a) Muchas sesiones en `WALWrite` y `WALSync` con latencias altas en las confirmaciones.
b) Esperas de `WALInsert` en un servidor con decenas de núcleos y miles de inserciones pequeñas por segundo.
c) `wal_buffers_full` crece continuamente en `pg_stat_wal`.

Indica qué herramienta usarías para medir la latencia de sincronización del almacenamiento y dónde ubicarías el WAL.

## 3. `synchronous_commit` con criterio

Para cada proceso, decide si usarías confirmación asíncrona y a qué nivel (global, rol o transacción), justificando qué se pierde en caso de caída:

a) Registro de clics de navegación web, regenerable desde otra fuente.
b) Pagos con tarjeta.
c) Carga nocturna de una tabla intermedia que se recalcula si falla.
d) Una propuesta de poner `synchronous_commit = off` en `postgresql.conf` "para ir más rápido".

Para el caso c), valora también si una tabla sin registro sería adecuada y qué implica para las réplicas.

## 4. Configuración y comparación

a) Revisa y corrige estas decisiones: `fsync = off` en producción; `wal_level = minimal` en un servidor que necesita archivado; leer con `pg_waldump` el segmento que se está escribiendo.
b) Compara en una tabla breve el WAL de PostgreSQL y el *redo* de Oracle en: estructura, posición, imágenes completas, existencia de *undo* y proceso escritor.

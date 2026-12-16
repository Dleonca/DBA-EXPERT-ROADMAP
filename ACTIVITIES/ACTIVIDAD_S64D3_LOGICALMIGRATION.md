# Actividad práctica — Semana 64, Día 3: Logical migration

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S64D3_LOGICAL_MIGRATION.md`).

## 1. Preparación del origen

Vas a migrar una base PostgreSQL 13 autogestionada de 3 TB a PostgreSQL 17 con replicación lógica. Diseña la preparación del origen: `wal_level`, slots y límite de WAL retenido, identidad de réplica de todas las tablas, usuario dedicado con privilegios mínimos y TLS. Explica qué ocurre si se publica una tabla sin identidad de réplica utilizable.

## 2. Fases y carga inicial

Describe las fases de la migración lógica (esquema en el destino, carga inicial, aplicación de cambios, validación, corte) y explica:

- Por qué se congela el DDL durante la migración.
- Por qué puede convenir crear los índices secundarios tras la carga inicial.
- Cómo abordarías la carga inicial de tablas muy grandes.
- Cómo medirías el retraso.

## 3. Corte con vuelta atrás

Redacta el procedimiento de corte: detención de escrituras, comprobación de retraso cero, sincronización de secuencias, redirección de la aplicación y replicación inversa preparada (incluido en qué momento debe crearse el slot inverso y por qué). Explica qué ocurriría si el slot inverso se creara después de las primeras escrituras en el destino.

## 4. Riesgos, herramientas y limpieza

a) Explica el riesgo de un slot abandonado tras la migración.
b) Explica qué detiene la replicación en el destino y cómo afectan las transacciones grandes.
c) Explica cuándo usarías `pg_createsubscriber` (17+) y qué ventaja tiene.
d) Compara ventajas y costes de la migración lógica frente a `pg_upgrade`.
e) Enumera lo que limpiarías al terminar (slots, publicaciones, suscripciones, credenciales).

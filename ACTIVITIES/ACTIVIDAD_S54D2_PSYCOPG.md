# Actividad práctica — Semana 54, Día 2: psycopg

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S54D2_PSYCOPG.md`).

## 1. Conexión para herramientas DBA

Diseña el módulo de acceso a PostgreSQL de las herramientas del equipo: parámetros de conexión (incluido `application_name`), tiempos máximos, modo solo lectura cuando corresponda, uso de un pool, rol con privilegios mínimos para monitorización y adaptación de las consultas a la versión del servidor. Justifica cada decisión.

## 2. SQL seguro

Para cada caso, indica cómo lo escribirías con psycopg y por qué:

a) Filtrar `pg_stat_activity` por un usuario recibido como argumento.
b) Ejecutar `VACUUM` sobre una tabla cuyo nombre viene del inventario.
c) Ejecutar `SET statement_timeout` con un valor variable.
d) Ejecutar `NOTIFY` con un canal variable.

Explica la diferencia entre parámetros para valores y `psycopg.sql` para identificadores, y qué limitación introduce el enlace de parámetros en el servidor.

## 3. Transacciones y errores

a) Una herramienta de monitorización deja conexiones `idle in transaction` durante horas. Explica la causa y la corrección.
b) Explica por qué `VACUUM` necesita autocommit.
c) Diseña una transacción con savepoints y reintento ante un error de serialización; indica qué SQLSTATE o tipo de excepción reintentarías y cuáles no.
d) Explica qué cambió en `with psycopg.connect()` respecto a psycopg2.

## 4. Volumen y entorno

a) Debes leer 50 millones de filas para un informe: explica por qué un cursor normal es un problema y qué usarías.
b) Debes cargar un inventario de 2 millones de filas: explica qué mecanismo usarías.
c) Las herramientas se conectan a través de PgBouncer en modo transacción y fallan con sentencias preparadas. Explica la causa y la solución.
d) Explica cómo consultarías el retraso de las réplicas de 80 instancias a la vez.

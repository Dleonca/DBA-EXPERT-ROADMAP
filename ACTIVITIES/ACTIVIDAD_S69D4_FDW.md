# Actividad práctica — Semana 69, Día 4: FDW

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S69D4_FDW.md`).

## 1. ¿Cuándo usar FDW?

Para cada necesidad, decide si usarías un FDW o una alternativa (replicación, DW, ETL, aplicación) y justifica:

a) Consultar ocasionalmente una tabla de referencia de otra base PostgreSQL.
b) Alimentar cada noche un DW con millones de filas de varias bases.
c) Migrar datos de Oracle a PostgreSQL de forma puntual.
d) Mantener sincronizadas en tiempo real dos bases.
e) Consultar particiones históricas archivadas en otro servidor.

## 2. Configuración y delegación

Diseña la configuración completa de `postgres_fdw` (servidor, mapeo de usuarios, tablas externas) con TLS, mínimo privilegio y sin contraseñas cuando sea posible. Después, explica cómo verificarías con `EXPLAIN (VERBOSE)` que filtros, uniones y agregaciones se delegan al remoto, qué expresiones no se delegan y cómo reescribirías una consulta que trae millones de filas para filtrarlas localmente.

## 3. Rendimiento

a) Una unión local entre una tabla local y una remota genera una consulta remota por fila. Explica por qué y cómo lo evitarías.
b) Explica para qué sirven `fetch_size`, `batch_size`, `use_remote_estimate` y `async_capable`.
c) Explica por qué las tablas externas no se analizan automáticamente y qué harías.
d) Diseña particiones remotas con ejecución asíncrona (14+).

## 4. Transacciones, conexiones y Oracle

a) Explica por qué el commit con `postgres_fdw` no es atómico entre servidores y qué implica para escrituras en varios servidores.
b) Explica cuántas conexiones remotas puede abrir cada sesión y cómo las controlarías.
c) Diseña la extracción desde Oracle con `oracle_fdw`.
d) Compara FDW con los database links y gateways de Oracle.
e) Diseña la supervisión y el inventario de servidores externos.

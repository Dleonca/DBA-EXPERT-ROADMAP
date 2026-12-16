# Actividad práctica — Semana 50, Día 3: PgBouncer

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S50D3_PGBOUNCER.md`).

## 1. Modo de pooling

Para cada aplicación, elige el modo de pooling (session, transaction, statement) y justifica; si eliges transacción, indica qué funcionalidades debe revisar la aplicación:

a) Microservicio que ejecuta transacciones cortas y no usa estado de sesión.
b) Aplicación que usa `SET search_path` por sesión, tablas temporales y `LISTEN/NOTIFY`.
c) Aplicación que usa advisory locks de sesión para coordinar trabajos.
d) Aplicación que depende de sentencias preparadas del protocolo.

## 2. Dimensionar

Hay 60 instancias de aplicación, cada una con un pool de 20 conexiones, contra un servidor PostgreSQL de 32 núcleos. Diseña los parámetros de PgBouncer (`max_client_conn`, `default_pool_size`, reservas, límites por base) para que el total de conexiones al servidor dependa de la capacidad del servidor y no del número de clientes. Explica por qué ampliar los pools no soluciona transacciones lentas y qué efecto tienen las sesiones `idle in transaction`.

## 3. Switchover sin errores

Describe cómo integrarías PgBouncer en un switchover planificado (`PAUSE`, `RECONNECT`, `RESUME`) y en un failover (callbacks). Explica qué precaución tomarías antes de `PAUSE` y qué vería la aplicación en cada caso.

## 4. Arquitectura, seguridad y supervisión

a) Explica dónde ubicarías PgBouncer (junto a la aplicación, junto a la base o en una capa intermedia) para no crear un punto único de fallo.
b) PgBouncer es monohilo y está saturado. Indica la solución del material y su efecto en el total de conexiones al servidor.
c) Diseña la autenticación con `auth_query` y SCRAM, y explica qué rol usarías.
d) Explica qué ve PostgreSQL como IP de origen y qué implica para `pg_hba.conf` y la auditoría.
e) Define las métricas de la consola de administración que supervisarías.

# Actividad práctica — Semana 67, Día 5: Sharding

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S67D5_SHARDING.md`).

## 1. ¿Hace falta sharding?

Una plataforma SaaS con una base PostgreSQL de 4 TB tiene CPU al 85 % en horas punta. Antes de proponer sharding, enumera las alternativas del material que agotarías y en qué orden, y las señales concretas que indicarían que el sharding es realmente necesario. Enumera también los costes y riesgos del sharding.

## 2. Elegir la clave de sharding

Para la plataforma SaaS (muchos inquilinos, algunos muy grandes), evalúa como clave de sharding: `id_inquilino`, `id_pedido`, la fecha y el país. Para cada una, analiza los patrones de consulta, la distribución, el crecimiento, la coubicación y el riesgo de puntos calientes, y elige una. Explica cómo tratarías las tablas de referencia pequeñas y por qué cambiar la clave de sharding equivale a una migración completa.

## 3. Consultas y operación

a) Clasifica estas consultas como de un solo shard o multishard y explica su coste: pedidos de un inquilino, informe global de ventas, unión entre pedidos y productos de referencia, búsqueda de un pedido por su número sin conocer el inquilino.
b) Explica cómo garantizarías la unicidad y las secuencias en un sistema con sharding.
c) Explica qué ocurre con las transacciones multishard (2PC, transacciones en duda).
d) Diseña cómo aislarías un inquilino muy grande y cómo reequilibrarías al añadir un nodo.

## 4. Implementaciones y operación

a) Compara Citus, Oracle Globally Distributed Database y el sharding en la aplicación con un directorio de inquilinos.
b) Diseña la operación de cada shard: alta disponibilidad, backups coordinados con puntos de restauración consistentes, monitorización agregada y migraciones de esquema.
c) Explica por qué el coordinador o catálogo necesita alta disponibilidad.
d) Explica por qué separarías la analítica multishard pesada del OLTP.

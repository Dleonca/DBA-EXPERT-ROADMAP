# Actividad práctica — Semana 36, Día 1: Query Planner

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S36D1_QUERY_PLANNER.md`).

## 1. Fases y transformaciones

Describe las fases del planificador de PostgreSQL y, para cada transformación, indica si PostgreSQL la aplica y qué efecto tiene en el problema a resolver:

a) Aplanar una subconsulta en `FROM` sin agregaciones.
b) Convertir un `EXISTS` en una semiunión.
c) Eliminar una unión externa con una tabla de la que no se usa ninguna columna y cuya clave es única.
d) Integrar (*inline*) una CTE no materializada.
e) Una transformación compleja de tipo "estrella" como las del CBO de Oracle.

Explica el papel de las clases de equivalencia y de los *pathkeys* en la elección de caminos.

## 2. `LIMIT` y coste de arranque

La consulta `SELECT * FROM pedidos WHERE cliente_id = 99 ORDER BY fecha LIMIT 10` tarda 40 segundos porque el planificador recorre el índice de `fecha` esperando encontrar pronto 10 filas del cliente 99, que en realidad tiene pocas filas y antiguas. Explica el razonamiento del planificador (coste de arranque frente a coste total) y propone dos formas de corregirlo según el material.

## 3. ¿Por qué cambió el plan?

Un plan cambió esta mañana "sin que nadie tocara nada". Enumera las causas posibles del material (estadísticas, crecimiento de datos, parámetros, planes genéricos frente a personalizados, etc.) y cómo comprobarías cada una. Para una aplicación con sentencias preparadas sobre datos sesgados, explica cómo decide PostgreSQL entre plan genérico y personalizado y dónde aplicarías `plan_cache_mode` si fuera necesario.

## 4. Influir con criterio

Clasifica cada medida como **adecuada**, **solo para diagnóstico** o **último recurso**, y justifica:

a) Ajustar `random_page_cost` al tipo de almacenamiento.
b) `SET enable_nestloop = off` en `postgresql.conf`.
c) Mejorar estadísticas con objetivos por columna y estadísticas extendidas.
d) Usar `pg_hint_plan` con una tabla de pistas.
e) `ALTER FUNCTION ... SET` para un proceso nocturno concreto.
f) Declarar `ROWS` en una función que devuelve un conjunto.

Explica también qué harías con una consulta generada que une 25 tablas y tarda más en planificarse que en ejecutarse.

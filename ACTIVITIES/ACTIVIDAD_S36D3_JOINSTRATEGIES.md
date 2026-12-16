# Actividad práctica — Semana 36, Día 3: Join strategies

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S36D3_JOIN_STRATEGIES.md`).

## 1. ¿Qué método y por qué?

Para cada escenario, indica qué método de unión esperarías (bucles anidados, *hash* o *merge*) y por qué:

a) 20 pedidos de un cliente unidos con sus líneas, con índice en `lineas(pedido_id)`.
b) Unión de dos tablas de 50 millones de filas sin filtros selectivos, con memoria suficiente para la menor.
c) Unión de dos tablas grandes que ya llegan ordenadas por la clave de unión desde sus índices.
d) Unión por una condición de rango (`a.fecha BETWEEN b.inicio AND b.fin`).
e) Un bucle anidado donde el interior repite muchas veces los mismos valores de búsqueda.

## 2. Diagnóstico de una unión lenta

Un plan muestra un bucle anidado con el interior ejecutado 3 millones de veces, aunque el planificador estimaba 40 filas en el exterior. Siguiendo el método del material, describe los pasos para diagnosticarlo, cómo probarías el método alternativo en una sesión y por qué la solución no debe ser fijar el método, sino corregir la causa.

## 3. *Hash join* que derrama

Un *hash join* muestra `Batches: 128` y el lado de construcción es la tabla mayor. Explica qué está ocurriendo, por qué la estimación de filas de las entradas es clave, y qué harías con `work_mem` y `hash_mem_multiplier` (y a qué nivel). Explica qué ocurre si la clave de unión tiene un valor dominante.

## 4. Semi uniones y comparación

a) Una consulta usa `WHERE id NOT IN (SELECT cliente_id FROM bajas)` y `cliente_id` admite `NULL`. Explica el problema de resultados y de plan, y qué escribirías en su lugar.
b) Explica cuándo PostgreSQL puede aprovechar la unicidad demostrada del lado interior.
c) Explica por qué las uniones por particiones están desactivadas por defecto y cuándo las activarías.
d) Compara la adaptación en ejecución de las uniones en PostgreSQL y en Oracle.

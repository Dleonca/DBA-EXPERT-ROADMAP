# Actividad práctica — Semana 5, Día 4: CTE

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S5D4_CTE.md`).

**Esquema de la actividad:** el esquema de ventas del material (`cliente`, `pedido`, `linea`, `producto`).

1. **Consulta en pasos con nombre.** Escribe una consulta con varias CTE que obtenga, para cada categoría de producto, el ingreso total de 2026, el número de clientes distintos que la compraron y el porcentaje que representa sobre el ingreso total de la empresa. Cada CTE debe representar un paso con un nombre que explique qué calcula. Explica qué reglas de alcance respeta tu consulta (qué CTE puede ver a cuál).

2. **¿Integrar o materializar?** Para cada situación, decide si preferirías que la CTE se integre en la consulta principal o que se materialice, y explica cómo lo forzarías o lo indicarías en PostgreSQL (`MATERIALIZED` / `NOT MATERIALIZED`) y en Oracle:
   - a) Una CTE que calcula un agregado costoso y se referencia tres veces en la consulta principal.
   - b) Una CTE que filtra pedidos, referenciada una sola vez, y la consulta principal añade un filtro muy selectivo por cliente.
   - c) Una CTE que llama a una función volátil y debe evaluarse una sola vez.

   En el caso b), explica qué perdería la consulta si la CTE se materializara (inserción de predicados y estimaciones de cardinalidad).

3. **CTE que modifican datos.** Hay que mover a una tabla `pedido_historico` los pedidos cerrados de hace más de 3 años y borrarlos de `pedido`, de forma atómica. Describe cómo lo harías en PostgreSQL con una CTE que modifica datos, y explica por qué esa forma garantiza que no se pierdan ni se dupliquen pedidos. Después explica qué alternativa necesitarías en Oracle, que no ofrece CTE que modifiquen datos.

4. **CTE frente a tabla temporal.** Un proceso nocturno ejecuta 5 pasos que reutilizan resultados intermedios de millones de filas y, en uno de ellos, necesita un índice sobre el resultado intermedio. Decide si lo implementarías con una sola consulta con CTE o con tablas temporales, justificando con lo que dice el material sobre legibilidad, rendimiento y estimaciones. Por último, describe en qué consiste la estructura de una CTE recursiva (miembro ancla y miembro recursivo) y para qué la usarías en este proceso, por ejemplo, para generar la serie de fechas del periodo procesado.

# Actividad práctica — Semana 5, Día 5: Consultas complejas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S5D5_CONSULTAS_COMPLEJAS.md`).

**Esquema de la actividad:** el esquema de referencia del material (`cliente`, `pedido`, `linea`, `producto`, `pago`).

1. **Construir por pasos controlando el grano.** Construye, siguiendo la metodología del material, una consulta que devuelva por región y mes de 2026: número de pedidos, ingresos por líneas, importe cobrado por pagos y porcentaje cobrado. Para cada paso, indica cuál es el grano (qué representa cada fila) y cómo comprobarías que no se ha multiplicado ni perdido ninguna fila antes de pasar al siguiente.

2. **Agregación condicional y pivotado.** Escribe una consulta que muestre, por cliente, el número de pedidos en cada estado (pendiente, pagado, enviado, cancelado) como columnas separadas. Escríbela con agregación condicional (válida en ambos motores) y explica qué ofrecería `PIVOT` en Oracle. Después escribe una consulta que obtenga en un solo paso los totales por región, por categoría y el total general, y explica qué ventaja tiene usar `GROUPING SETS` o `ROLLUP` frente a varias consultas unidas con `UNION ALL`.

3. **Predicados y determinismo.** Analiza cada fragmento, explica el problema y reescríbelo:
   - a) `WHERE EXTRACT(YEAR FROM fecha) = 2026` sobre una columna `fecha` indexada.
   - b) Una consulta paginada con `ORDER BY fecha` donde varios pedidos tienen la misma fecha y algunos aparecen repetidos o se saltan entre páginas.
   - c) Un buscador con filtros opcionales escrito como `WHERE (:cliente IS NULL OR cliente_id = :cliente) AND (:estado IS NULL OR estado = :estado)`.
   - d) Una consulta que necesita un `DISTINCT` para "quitar duplicados" tras unir cuatro tablas.

4. **Diagnóstico de una consulta compleja.** Una consulta de informes de 12 tablas tarda 40 minutos. Describe cómo usarías el plan de ejecución real para encontrar la primera estimación de filas errónea y por qué ese punto suele explicar el resto del plan. Explica qué vistas o herramientas del material usarías en cada motor para identificar las consultas que más recursos consumen en el servidor, y cómo afectan las variables de enlace a la caché de planes.

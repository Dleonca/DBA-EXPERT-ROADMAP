# Actividad práctica — Semana 6, Día 1: Window functions

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S6D1_WINDOW_FUNCTIONS.md`).

**Esquema de la actividad:**

```text
venta (venta_id PK, tienda_id, vendedor_id, fecha, importe)
```

1. **Detalle y contexto en la misma fila.** Escribe una consulta que muestre cada venta con: el total de su tienda, el porcentaje que la venta representa sobre ese total, el acumulado de la tienda por fecha y la media móvil de las últimas 7 ventas de la tienda. Para cada columna, indica la partición, el orden y el marco que usaste, y explica por qué la misma consulta con `GROUP BY` no podría mostrar a la vez el detalle y el total.

2. **El marco por defecto.** Un analista calcula el acumulado diario con `SUM(importe) OVER (PARTITION BY tienda_id ORDER BY fecha)` y observa que dos ventas del mismo día muestran el mismo acumulado. Explica, según el material, por qué ocurre, qué marco aplica el motor por defecto y cómo cambiaría el resultado con `ROWS` en lugar de `RANGE`. Añade qué problema de determinismo aparece si cambias a `ROWS` sin añadir más columnas al orden, y cómo lo resolverías.

3. **Ranking y top-N por grupo.** Para un concurso de vendedores:
   - a) Explica con un ejemplo de 5 vendedores (dos de ellos empatados) qué número asignarían `ROW_NUMBER`, `RANK` y `DENSE_RANK`, y cuál elegirías si el premio es para "los 3 mejores puestos" con empates incluidos.
   - b) Escribe una consulta que obtenga los 3 mejores vendedores de cada tienda por importe del último mes. Explica por qué el filtro no puede ir en el `WHERE` de la misma consulta, según el orden lógico de evaluación.
   - c) Describe cómo eliminarías ventas duplicadas (misma tienda, vendedor, fecha e importe) conservando solo la de mayor `venta_id`.

4. **Rendimiento.** Una consulta con cuatro funciones de ventana sobre 50 millones de ventas tarda mucho. Dos de ellas usan `PARTITION BY tienda_id ORDER BY fecha` y las otras dos `PARTITION BY vendedor_id ORDER BY importe`. Explica qué operadores esperas ver en el plan de cada motor, por qué ventanas incompatibles obligan a ordenar varias veces, qué índice podría evitar una ordenación y qué indicadores de memoria o espacio temporal revisarías.

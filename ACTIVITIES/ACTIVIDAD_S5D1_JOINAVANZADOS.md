# Actividad práctica — Semana 5, Día 1: JOIN avanzados

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S5D1_JOIN_AVANZADOS.md`).

**Esquema de la actividad** (el mismo del material, con pagos):

```text
cliente  (cliente_id PK, nombre, ciudad, segmento)
pedido   (pedido_id PK, cliente_id FK, fecha, estado, total)
linea    (pedido_id FK, linea_no, producto_id FK, cantidad, precio)
producto (producto_id PK, nombre, categoria)
pago     (pago_id PK, pedido_id FK, fecha, monto)
```

1. **Elegir el join y escribirlo.** Escribe una consulta para cada necesidad, eligiendo el tipo de join adecuado y justificando en una línea por qué no sirve otro tipo:
   - a) Todos los clientes con el número de pedidos que hicieron en 2026, incluidos los que no hicieron ninguno (deben aparecer con 0).
   - b) Los productos que nunca se han vendido.
   - c) Una conciliación entre los pedidos con estado "PAGADO" y la tabla de pagos, mostrando pedidos pagados sin pago registrado y pagos de pedidos que no figuran como pagados.
   - d) Para cada cliente, sus 3 pedidos más recientes, sin usar funciones que todavía no se han estudiado.

2. **`ON` frente a `WHERE`.** Un analista escribe un `LEFT JOIN` de `cliente` con `pedido` y, para limitarlo a los pedidos de 2026, pone la condición de fecha en el `WHERE`. Explica qué filas se pierden y por qué el resultado ya no es un join externo en la práctica. Reescribe la consulta para obtener lo que el analista quería y explica cómo trata el resultado a los clientes sin pedidos en 2026.

3. **La trampa del abismo.** Un informe quiere, por cliente, el total de sus pedidos y el total de sus pagos, y une `cliente`, `pedido` y `pago` en una sola consulta con `SUM`. Explica con un ejemplo numérico concreto por qué los totales salen inflados, por qué añadir `DISTINCT` no es una corrección válida y describe la estructura de una consulta correcta (sin necesidad de escribirla entera).

4. **Leer y diagnosticar el plan.** Una consulta que une `pedido` (10 millones de filas) con `cliente` (200 000 filas) filtrando por una ciudad tarda mucho. Describe qué buscarías en el plan de ejecución de PostgreSQL y de Oracle para saber qué algoritmo de join eligió el optimizador (nested loop, hash o merge), qué estimación de filas hizo y si esa estimación se aleja de la realidad. Explica en qué situación cada uno de los tres algoritmos sería la elección razonable y por qué forzar un algoritmo con una pista o un parámetro solo debería usarse para diagnosticar.

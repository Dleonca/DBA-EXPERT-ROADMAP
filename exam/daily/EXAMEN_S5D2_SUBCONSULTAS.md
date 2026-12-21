# Examen diario — Semana 5, Día 2: Subconsultas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 5, Día 2: *Subconsultas*), `FUNDAMENTALS/S5D2_SUBCONSULTAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL y transformación por el optimizador):**
  - Clasificación de subconsultas por forma (escalar, de fila, de columna, de tabla) y por ubicación.
  - Subconsultas correlacionadas y no correlacionadas.
  - Alcance de los nombres y resolución hacia afuera; equivalencias con joins.
  - Representación en cada motor: `InitPlan`, `SubPlan`, `hashed SubPlan`, `Subquery Scan`; unnesting, view merging, `FILTER`, `VIEW`.
  - Factores que impiden transformaciones (`LIMIT`, `ROWNUM`, agregados, funciones volátiles, `OFFSET 0`).
  - Evaluación de subconsultas no correlacionadas y correlacionadas.
  - Caché de subconsultas escalares en Oracle; transformación a join con tabla derivada agregada.
  - Fusión e inserción de predicados en tablas derivadas; subconsultas escalares en el `SELECT`; comparaciones de fila.
  - Alias de tablas derivadas; Top-N y `ROWNUM`; NULL y agregados vacíos.
  - Subconsultas en DML (`UPDATE` correlacionado, `UPDATE ... FROM`, `MERGE`, vista actualizable); lectura y escritura de la misma tabla.
  - Vistas y seguridad, a nivel introductorio; cuándo usar cada forma.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `EXISTS`, `IN`/`NOT IN` con NULL, `ANY`/`ALL` y operadores de conjunto en profundidad → Semana 5, Día 3.
  - CTE → Semana 5, Día 4; consultas complejas, agregación y paginación → Semana 5, Día 5.
  - Funciones de ventana para Top-N por grupo → Semana 6, Día 1.
  - Vistas en detalle → Semana 6, Día 4.
  - Planes de ejecución en profundidad → Semana 13; Semanas 32, 36 y 37.
  - Hints y estabilidad de planes → Semana 37.
  - VPD y seguridad avanzada → Semanas 65 y 72.
  - No se pide ejecutar consultas.

---

## Sección teórica

1. Clasifica las subconsultas según la forma de su resultado. ¿Qué ocurre con una subconsulta escalar que devuelve cero filas y con una que devuelve varias? ¿Por qué ese error puede aparecer meses después de desplegar la consulta?

2. Explica la diferencia entre una subconsulta **correlacionada** y una **no correlacionada**. ¿Qué significa que la correlacionada se evalúe "conceptualmente" una vez por fila?

3. Explica la resolución de nombres hacia afuera y el error silencioso que provoca. ¿Qué regla profesional lo evita?

4. ¿Por qué una subconsulta escalar en el `SELECT` y un `JOIN` interno no son semánticamente idénticos? ¿Y por qué `IN`/`EXISTS` no equivalen a un `JOIN`?

5. Explica las diferencias entre `InitPlan`, `SubPlan` y `hashed SubPlan` en PostgreSQL. ¿Qué operación de Oracle indica una subconsulta que no se desanidó?

6. Explica la **caché de subconsultas** de Oracle. ¿De qué depende su eficacia y por qué no conviene que una consulta crítica dependa de ella? ¿Tiene PostgreSQL un equivalente para los `SubPlan`?

7. Explica la transformación de una subconsulta correlacionada con agregado en un join con tabla derivada agregada. ¿Cuál de los dos motores la aplica automáticamente y cuál no?

8. Explica la fusión de una tabla derivada y la inserción de predicados. ¿Por qué un filtro sobre una columna de agrupación puede insertarse y uno sobre un agregado no?

9. Enumera cuatro factores que impiden la transformación de una subconsulta y explica por qué cada uno lo impide.

---

## Sección práctica

**Ejercicio 1. Clasificar subconsultas.** Para cada fragmento, indica la forma, la ubicación, si es correlacionada y cómo la representaría previsiblemente cada motor:

a) `WHERE precio > (SELECT AVG(precio) FROM producto)`
b) `WHERE p.precio > (SELECT AVG(p2.precio) FROM producto p2 WHERE p2.categoria = p.categoria)`
c) `SELECT p.pedido_id, (SELECT c.nombre FROM cliente c WHERE c.cliente_id = p.cliente_id) FROM pedido p`
d) `FROM (SELECT region, SUM(total) AS total FROM venta GROUP BY region) t WHERE t.region = 'Norte'`
e) `WHERE (cliente_id, fecha) IN (SELECT cliente_id, MAX(fecha) FROM pedido GROUP BY cliente_id)`

**Ejercicio 2. Detectar errores silenciosos.** Explica qué ocurre y cómo se corrige:

a) `SELECT * FROM producto WHERE producto_id IN (SELECT producto_id FROM pedido);`, donde `pedido` no tiene la columna `producto_id`.
b) `UPDATE cliente c SET segmento = (SELECT k.segmento FROM clasificacion k WHERE k.cliente_id = c.cliente_id);` sin `WHERE`.
c) En PostgreSQL, `UPDATE ... FROM` donde una fila destino tiene dos correspondencias en el origen.
d) En Oracle, `SELECT pedido_id, total FROM pedido WHERE ROWNUM <= 10 ORDER BY total DESC;` para obtener los 10 pedidos mayores.
e) `WHERE precio > (SELECT MAX(precio) FROM producto WHERE categoria = 'X')` cuando la categoría X no tiene productos.

**Ejercicio 3. Análisis de rendimiento.** Para la consulta "productos cuyo precio supera el promedio de su categoría" sobre 100.000 productos y 30 categorías:

a) Calcula aproximadamente cuántas filas se leerían si la subconsulta correlacionada se ejecuta por fila sin índice, y cómo cambia con un índice por categoría.
b) ¿Cuántas ejecuciones aproximadas haría Oracle con la caché de subconsultas?
c) Describe la reescritura que convierte el cálculo por fila en un cálculo por grupo y su coste.
d) ¿Por qué esta reescritura es especialmente importante en PostgreSQL?

**Ejercicio 4. Elegir la forma adecuada.** Indica la forma recomendada y el motivo:

a) Mostrar el nombre del cliente para 20 pedidos de hoy.
b) Mostrar nombre, ciudad y segmento del cliente para 5 millones de pedidos.
c) Clientes con al menos un pedido en 2026.
d) Comparar cada venta con el promedio de su región.
e) Los 10 pedidos de mayor importe en Oracle 19c y su traducción a PostgreSQL.
f) Actualizar el segmento de los clientes desde una tabla de clasificación en Oracle 19c y en PostgreSQL.

**Ejercicio 5. DML y operación segura.** Analiza:

a) `DELETE FROM empleado WHERE salario > (SELECT AVG(salario) FROM empleado);` ¿Cambia el promedio a medida que se borran filas? ¿Por qué?
b) Antes de ejecutar un `DELETE` con subconsulta en producción, ¿qué verificación previa recomienda el material?
c) Una vista restringe filas por usuario y se combina con una función que filtra datos. ¿Qué riesgo de seguridad introduce la fusión de vistas y qué mecanismos existen en cada motor?
d) En PostgreSQL, un desarrollador añade `OFFSET 0` en una subconsulta. ¿Qué efecto busca?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Escalar, de fila, de columna y de tabla. Con cero filas devuelve NULL; con varias falla (`ORA-01427` o el error de PG). Depende de los datos: garantizar la unicidad con la condición o con una restricción. |
| T2 | La no correlacionada no tiene referencias externas y se calcula una vez. La correlacionada depende de la fila; el optimizador puede transformarla. |
| T3 | El nombre no encontrado dentro se resuelve en el nivel externo: la condición se vuelve siempre verdadera. Regla: calificar siempre las columnas con alias. |
| T4 | La escalar actúa como join externo (NULL si no hay correspondencia) y falla con varias; el `JOIN` interno elimina y multiplica filas. `IN`/`EXISTS` no multiplican. |
| T5 | `InitPlan`: una vez. `SubPlan`: por fila. `hashed SubPlan`: tabla hash para `IN`, si cabe en `work_mem`. Oracle: `FILTER`. |
| T6 | Tabla hash entrada→resultado de tamaño limitado; depende de los valores distintos, del orden y de las colisiones. No está garantizada. PG no la tiene para `SubPlan` (Memoize es para nested loops). |
| T7 | Agregar por grupo una vez y unir con hash join. Oracle lo decide por costo; PG no desanida escalares con agregado (salvo casos de la v17). |
| T8 | Fusión: las tablas se integran y se reordenan libremente. Inserción: filtrar antes de agrupar. El agregado solo existe después de agrupar. |
| T9 | `LIMIT`/`ROWNUM` (el resultado depende del límite), agregados/`DISTINCT`, funciones volátiles (cambia el número de evaluaciones), `OFFSET 0`, hints `NO_UNNEST`/`NO_MERGE`, ventanas, `UNION`. |
| P1 | a) Escalar no correlacionada: `InitPlan`. b) Escalar correlacionada: `SubPlan` en PG; unnesting o `FILTER` con caché en Oracle. c) Escalar en el `SELECT`: `SubPlan`; Oracle con caché o unnesting a join externo. d) Tabla derivada con inserción de predicado sobre `region`. e) Subconsulta de fila con `IN`. |
| P2 | a) Devuelve todos los productos por la resolución hacia afuera: calificar `pe.producto_id`, lo que dará error. b) Pone NULL a los clientes sin clasificación: añadir `WHERE EXISTS`, o usar `UPDATE…FROM` / `MERGE`. c) Elige una correspondencia impredecible: garantizar la unicidad. d) `ROWNUM` se asigna antes del orden: ordenar en la vista en línea o usar `FETCH FIRST`. e) NULL, así que no devuelve filas y no da error. |
| P3 | a) Unos 10.000 millones de filas; con índice, 100.000 búsquedas. b) Unas 30. c) Join con promedios agrupados: dos recorridos y un hash join. d) PG ejecuta `SubPlan` por fila sin caché. |
| P4 | a) Escalar o join. b) `LEFT JOIN`. c) `EXISTS`/`IN`. d) Join con derivada agregada (o ventana, en la semana 6). e) Vista en línea + `ROWNUM` o `FETCH FIRST` (12c+) / `ORDER BY … LIMIT`. f) `MERGE` o vista con clave preservada / `UPDATE … FROM`. |
| P5 | a) No: la lectura es consistente con el inicio de la sentencia. b) Ejecutar el mismo `WHERE` en un `SELECT COUNT(*)`. c) Una función puede ver filas ocultas antes del filtro: `security_barrier` y `LEAKPROOF` en PG; VPD en Oracle. d) Barrera que impide fusionar la subconsulta. |

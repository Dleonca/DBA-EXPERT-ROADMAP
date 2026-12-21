# Examen diario — Semana 6, Día 1: Window Functions

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 6, Día 1: *Window Functions*), `FUNDAMENTALS/S6D1_WINDOW_FUNCTIONS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL y ejecución introductoria):**
  - Anatomía de una función de ventana: `OVER`, `PARTITION BY`, `ORDER BY`, marco; fila actual, partición, pares.
  - Lugar en el orden lógico (no en `WHERE`/`HAVING`; filtrar en una tabla derivada o CTE); agregados dentro de ventanas.
  - Categorías de funciones y cuáles usan el marco.
  - Marco por defecto (`RANGE ... CURRENT ROW` con pares); modos `ROWS`, `RANGE`, `GROUPS`; `EXCLUDE`.
  - Soporte por motor y versión (`GROUPS`, `EXCLUDE`, `WINDOW` desde Oracle 21c).
  - Operadores en los planes (`WindowAgg`, `WINDOW SORT/BUFFER/NOSORT`); ventanas incompatibles y ordenaciones; ventanas con nombre.
  - Ejecución paso a paso; agregados con marco móvil (invertibles o no).
  - Top-N por grupo (`PUSHED RANK`, *run condition*); comparación con subconsultas correlacionadas; memoria.
  - `ROW_NUMBER`, `RANK` y `DENSE_RANK`; NULL en el orden; determinismo; relación con el `ORDER BY` final; paralelismo; índices de apoyo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `LAG`/`LEAD`, `FIRST_VALUE`/`LAST_VALUE`/`NTH_VALUE`, `NTILE`, `PERCENT_RANK`, `CUME_DIST` e `IGNORE NULLS` en detalle → Semana 6, Día 2.
  - Consultas recursivas → Semana 6, Día 3; vistas → Semana 6, Días 4 y 5.
  - Agregados de usuario y programación → Semana 7.
  - Planes de ejecución y estadísticas en profundidad → Semana 13; Semanas 36 y 37.
  - Parámetros de memoria → Semanas 15 y 31.
  - Diseño de índices → Semana 35.
  - Paralelismo y particionamiento → Semanas 38 y 68.
  - No se pide escribir consultas completas.

---

## Sección teórica

1. Describe los elementos de una función de ventana. ¿Qué diferencia hay entre una partición de ventana y el particionamiento de tablas? ¿Qué son las filas pares?

2. ¿Por qué no se puede usar una función de ventana en el `WHERE`? ¿Cómo se filtra por su resultado en PostgreSQL y en Oracle? ¿Qué filas ve una función de ventana en una consulta con `WHERE` y `GROUP BY`?

3. Explica `SUM(SUM(total)) OVER ()` en una consulta agrupada por región.

4. Explica el marco por defecto con y sin `ORDER BY` en la ventana. ¿Por qué añadir un `ORDER BY` cambia el significado de `SUM(...) OVER (PARTITION BY ...)`? ¿Qué efecto tiene que el marco por defecto sea `RANGE` y no `ROWS`?

5. Compara los modos `ROWS`, `RANGE` y `GROUPS`. ¿Para qué sirve `RANGE` con un desplazamiento temporal? ¿Para qué sirve `EXCLUDE CURRENT ROW`?

6. ¿Qué funciones usan el marco y cuáles lo ignoran? Explica por qué `ROW_NUMBER` da el mismo resultado con cualquier marco.

7. Explica por qué una consulta con varias ventanas distintas puede requerir varias ordenaciones. ¿Qué aportan las ventanas con nombre (cláusula `WINDOW`) y desde qué versión las admite cada motor?

8. Explica cómo optimizan ambos motores el patrón "N primeras filas por grupo" con `ROW_NUMBER` y un filtro. ¿Cuándo puede ser mejor un join lateral?

9. ¿Por qué un acumulado con subconsulta correlacionada tiene coste cuadrático y la función de ventana no? Explica la diferencia entre agregados invertibles y no invertibles en un marco móvil.

---

## Sección práctica

**Ejercicio 1. Predecir resultados.** Un cliente tiene estos pedidos (fecha, total): (03-01, 100), (03-05, 50), (03-05, 100), (03-09, 20). Calcula para cada fila:

a) `SUM(total) OVER (PARTITION BY cliente_id)`
b) `SUM(total) OVER (PARTITION BY cliente_id ORDER BY fecha)`
c) `SUM(total) OVER (PARTITION BY cliente_id ORDER BY fecha, pedido_id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` (suponiendo que el pedido de 50 tiene menor `pedido_id`).
d) `ROW_NUMBER()`, `RANK()` y `DENSE_RANK()` con `ORDER BY total DESC`.
e) Explica por qué b) y c) difieren en las filas del 03-05.

**Ejercicio 2. Elegir la función de ranking.** Indica la función y el filtro adecuados:

a) El pedido más reciente de cada cliente, exactamente uno.
b) Los productos del podio de ventas, incluidos los empates.
c) Las tres puntuaciones distintas más altas de un examen.
d) Eliminar duplicados de una tabla de staging conservando la fila con mayor `id`.
e) Un ranking `ORDER BY ventas DESC` pone primero a los vendedores sin ventas registradas. ¿Por qué y cómo se corrige?

**Ejercicio 3. Determinismo y orden.** Analiza:

a) `ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY fecha) = 1` con dos pedidos el mismo día. ¿Por qué el resultado puede cambiar tras un `VACUUM FULL` o en ejecución paralela? ¿Cómo se corrige?
b) Un desarrollador confía en que el resultado sale ordenado por el `ORDER BY` de la ventana. ¿Es correcto?
c) Una consulta usa `GROUPS` y `EXCLUDE` y debe ejecutarse en Oracle 19c y en PostgreSQL 16. ¿Qué ocurre?
d) En Oracle se escribe `RANK() OVER (PARTITION BY region)`. ¿Qué error se produce?

**Ejercicio 4. Rendimiento.** Explica la causa probable según el material y la mejora:

a) Una consulta con cinco ventanas de `PARTITION BY` distintos sobre 200 millones de filas genera mucho espacio temporal.
b) Una media móvil de 30 filas con `MAX` es mucho más lenta que la misma con `AVG`.
c) Un acumulado calculado con una subconsulta correlacionada tarda horas para clientes con 10.000 pedidos.
d) En PostgreSQL, una consulta analítica paralela pierde el paralelismo en el paso de ventana.
e) Una consulta top-3 por cliente muestra `WINDOW SORT PUSHED RANK` en Oracle o `Run Condition` en PostgreSQL. ¿Qué significan?
f) ¿Qué índice evitaría la ordenación para `OVER (PARTITION BY cliente_id ORDER BY fecha)` y cuándo no conviene usarlo?

**Ejercicio 5. Reescribir con funciones de ventana.** Describe la técnica con funciones de ventana que sustituye a cada técnica tradicional:

a) Mostrar cada pedido junto al total del cliente mediante un join con una tabla derivada agregada.
b) Calcular el porcentaje de cada región sobre el total con una subconsulta escalar.
c) Comparar el importe de cada venta con el promedio de las demás ventas del mismo vendedor.
d) Calcular el total de ventas de los últimos 7 días naturales para cada día, con días sin ventas en los datos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Función, `OVER`, `PARTITION BY`, `ORDER BY` y marco. La partición de ventana es un grupo lógico de cálculo, no un particionamiento físico. Pares = mismo valor en el `ORDER BY` de la ventana. |
| T2 | Se evalúan después de `WHERE`, `GROUP BY` y `HAVING`. Filtrar en una tabla derivada o CTE (no hay `QUALIFY`). Ven las filas ya filtradas y agrupadas. |
| T3 | El `SUM` interno es el agregado por región; el `SUM … OVER ()` suma esos totales: porcentaje sobre el total. |
| T4 | Sin `ORDER BY`: toda la partición. Con `ORDER BY`: `RANGE UNBOUNDED PRECEDING … CURRENT ROW`, que se vuelve un acumulado. Los pares se incluyen juntos y el acumulado avanza por grupos de empate. |
| T5 | `ROWS` cuenta filas físicas, `RANGE` valores de la expresión de orden, `GROUPS` grupos de pares. `RANGE INTERVAL` = ventana por tiempo, independiente del número de filas. `EXCLUDE CURRENT ROW` compara la fila con las demás. |
| T6 | Usan el marco los agregados y `FIRST_VALUE`/`LAST_VALUE`/`NTH_VALUE`. El ranking y el desplazamiento solo dependen de la partición y el orden. |
| T7 | Cada orden incompatible requiere un `Sort` o `WINDOW SORT`; las ventanas compatibles se comparten. `WINDOW` mejora la legibilidad y asegura una ventana idéntica: PG 8.4+, Oracle 21c+. |
| T8 | Oracle conserva solo N filas por partición durante la ordenación (`PUSHED RANK`); PG 15+ deja de procesar la partición (*run condition*) con funciones monótonas. `LATERAL` con índice conviene con pocos grupos de muchas filas. |
| T9 | La subconsulta suma 1+2+…+k (≈k²/2); la ventana hace una ordenación y un recorrido lineal. Invertibles (`SUM`, `AVG`): suma y resta al moverse. No invertibles (`MIN`, `MAX`): recalcular. |
| P1 | a) 270 en todas. b) 100, 250, 250, 270. c) 100, 150, 250, 270. d) Totales 100,100,50,20 con orden DESC: `ROW_NUMBER` 1,2,3,4 (empate arbitrario); `RANK` 1,1,3,4; `DENSE_RANK` 1,1,2,3. e) `RANGE` incluye los pares; `ROWS` va fila a fila. |
| P2 | a) `ROW_NUMBER` con desempate por clave, `= 1`. b) `RANK <= 3`. c) `DENSE_RANK <= 3`. d) `ROW_NUMBER` con partición por la clave de negocio y `ORDER BY id DESC`, conservar `= 1`. e) NULL es el mayor y queda primero en DESC: `NULLS LAST`. |
| P3 | a) El empate depende del orden físico: añadir la PK al `ORDER BY`. b) No: hace falta un `ORDER BY` final. c) Falla en Oracle 19c (21c+); funciona en PG 11+. d) `ORA-30485`: falta `ORDER BY`. |
| P4 | a) Una ordenación por ventana incompatible: reducir o unificar ventanas, revisar memoria. b) `MAX` no es invertible y recalcula. c) Coste cuadrático: usar la ventana. d) `WindowAgg` corre en un solo proceso tras el `Gather Merge`. e) Filtro top-N empujado al cálculo. f) Índice `(cliente_id, fecha)`; en lecturas masivas puede ser más lento que leer la tabla y ordenar. |
| P5 | a) `SUM() OVER (PARTITION BY cliente)`. b) `x / SUM(x) OVER ()`. c) `AVG() OVER (PARTITION BY vendedor EXCLUDE CURRENT ROW)` (PG 11+ / Oracle 21c+). d) `RANGE BETWEEN INTERVAL '6' DAY PRECEDING AND CURRENT ROW` sobre la fecha. |

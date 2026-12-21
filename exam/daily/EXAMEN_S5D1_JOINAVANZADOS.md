# Examen diario — Semana 5, Día 1: JOIN avanzados

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 5, Día 1: *JOIN avanzados*), `FUNDAMENTALS/S5D1_JOIN_AVANZADOS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL y funcionamiento introductorio del optimizador):**
  - Terminología: tabla preservada y tabla que aporta NULL; entrada externa e interna.
  - Sintaxis ANSI frente a tradicional y el operador `(+)` de Oracle.
  - Tipos de join y semántica exacta del join externo; `ON` frente a `WHERE`.
  - NULL en las columnas de join; multiplicación de filas y trampa del abismo.
  - Fases de procesamiento y plan como árbol de operadores.
  - Los tres algoritmos (nested loop, hash, merge) y variantes por motor (Memoize, planes adaptativos, Bloom), a nivel de reconocimiento.
  - Orden de los joins (`join_collapse_limit`, GEQO) y estimación de cardinalidad.
  - Semi-join y anti-join (y la trampa de `NOT IN`); transformaciones del optimizador.
  - Memoria y espacio temporal (lotes, modos óptimo, one-pass y multi-pass).
  - Joins laterales, self-joins, non-equi joins, `NATURAL JOIN` y `USING`, `FULL OUTER JOIN`.
  - Conversiones de tipos en las columnas de join.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Subconsultas en detalle → Semana 5, Día 2.
  - `EXISTS`, `IN`, `ANY`/`ALL` y operadores de conjunto en profundidad → Semana 5, Día 3.
  - CTE → Semana 5, Día 4; consultas complejas y agregación → Semana 5, Día 5.
  - Funciones de ventana → Semana 6, Día 1; consultas recursivas (`WITH RECURSIVE`, `CONNECT BY`) → Semana 6, Día 3.
  - Estadísticas y planes de ejecución en profundidad → Semana 13; Semanas 36 y 37.
  - Parámetros de memoria (`work_mem`, PGA) en la práctica → Semanas 15 y 31.
  - Diseño de índices → Semana 35; estrategias de join en profundidad → Semana 36, Día 3.
  - Hints, SQL Plan Baselines y SQL Profiles → Semana 37.
  - Particionamiento → Semana 68.
  - No se pide ejecutar consultas ni interpretar planes reales completos.

---

## Sección teórica

1. ¿Por qué se recomienda la sintaxis ANSI frente a la tradicional? Explica los riesgos del operador `(+)` de Oracle.

2. Describe la semántica de un `LEFT JOIN` paso a paso. ¿Por qué un filtro sobre la tabla que aporta NULL colocado en el `WHERE` convierte el join externo en interno? Enuncia la regla práctica del material.

3. ¿Por qué las filas con NULL en la columna de join nunca se emparejan? ¿Cómo se expresa en cada motor que NULL empareje con NULL y qué coste tiene en PostgreSQL?

4. Explica la **trampa del abismo**. ¿Por qué usar `DISTINCT` para "arreglar" duplicados suele ocultar un error?

5. Compara los tres algoritmos de join según la condición que admiten, la memoria, el mejor y el peor caso. ¿Por qué el nested loop es el único que empieza a devolver filas de inmediato?

6. ¿Cómo elige PostgreSQL el orden de los joins? Explica `join_collapse_limit` y el papel de GEQO a partir de `geqo_threshold`.

7. Explica la fórmula base de estimación de cardinalidad de un equi-join y cuatro situaciones en que falla. ¿Cuál es el síntoma típico de una subestimación?

8. Explica qué es un semi-join y por qué no multiplica filas. ¿Por qué `NOT IN` es peligroso cuando la subconsulta puede devolver NULL?

9. Explica la eliminación de joins. ¿Por qué las claves foráneas validadas ayudan al rendimiento?

---

## Sección práctica

**Ejercicio 1. `ON` frente a `WHERE`.** Analiza estas dos consultas sobre `cliente` y `pedido`:

```sql
-- A
SELECT c.nombre, p.pedido_id
FROM cliente c LEFT JOIN pedido p
  ON p.cliente_id = c.cliente_id AND p.estado = 'PAGADO';

-- B
SELECT c.nombre, p.pedido_id
FROM cliente c LEFT JOIN pedido p
  ON p.cliente_id = c.cliente_id
WHERE p.estado = 'PAGADO';
```

a) Describe el resultado de cada una para un cliente sin pedidos y para un cliente con solo pedidos pendientes.
b) ¿Qué transformación aplica el optimizador a B?
c) Un analista quiere "todos los clientes de Bogotá con sus pedidos pagados, si los tienen". ¿Dónde va cada filtro?
*(Consultas ilustrativas; no se pide ejecutarlas.)*

**Ejercicio 2. Corregir la trampa del abismo.** Un informe une `cliente`, `pedido` y `pago` en una sola consulta con `SUM(p.total)` y `SUM(g.monto)` agrupados por cliente.

a) Si un cliente tiene 3 pedidos y 4 pagos, calcula cuántas filas produce el join y explica cuánto se inflan los totales.
b) Describe conceptualmente la corrección.
c) Un desarrollador propone añadir `DISTINCT`. Explica por qué no es la solución.

**Ejercicio 3. Elegir el algoritmo esperado.** Indica qué algoritmo de join es esperable en cada caso y justifícalo:

a) Obtener las líneas de un pedido concreto; existe un índice sobre `linea_pedido.pedido_id`.
b) Unir dos tablas de 50 millones de filas por igualdad, sin índices útiles, en un informe nocturno.
c) Asignar a cada venta su tramo de comisión con `monto >= desde AND monto < hasta`.
d) Ambas entradas llegan ya ordenadas por la clave de join desde un índice.
e) Una consulta OLTP con `FETCH FIRST 10 ROWS ONLY`.

**Ejercicio 4. Diagnóstico de planes y memoria.** Explica la causa probable según el material y la acción del DBA:

a) Un plan muestra un nested loop con 1 fila estimada y 400.000 filas reales en la entrada externa.
b) En PostgreSQL, `EXPLAIN ANALYZE` muestra `Batches: 16` en un hash join.
c) En Oracle, una consulta falla con `ORA-01652` y `V$SQL_WORKAREA` muestra operaciones multi-pass.
d) Un administrador sube `work_mem` a 1 GB globalmente en un servidor con 500 conexiones.
e) En Oracle, un join entre `cliente.codigo VARCHAR2` y `factura.codigo NUMBER` no usa el índice y a veces falla con `ORA-01722`.

**Ejercicio 5. Elegir el tipo de join adecuado.** Indica la construcción más adecuada y justifícala:

a) Los tres últimos pedidos de cada cliente.
b) Conciliar los movimientos del banco con los del ERP para encontrar los que solo están en uno de los lados.
c) Clientes que no tienen ningún pedido, con la columna `pedido.cliente_id` admitiendo NULL.
d) Mostrar cada empleado con el nombre de su jefe directo.
e) Un desarrollador usa `NATURAL JOIN` entre `pedido` y `cliente`. ¿Qué riesgo futuro existe?
f) En Oracle, se usa `JOIN ... USING (cliente_id)` y luego se escribe `p.cliente_id` en el `SELECT`. ¿Qué ocurre?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | ANSI separa la condición de unión de los filtros, hace visible un producto cartesiano y es portable. `(+)` no admite `FULL`, tiene limitaciones, y olvidarlo en un predicado convierte el join en interno sin aviso. |
| T2 | Busca correspondencias, una fila por cada una, una fila con NULL si no hay ninguna, y después se aplica el `WHERE`. `NULL = 'X'` es desconocido y descarta la fila. Regla: filtros de la tabla preservada en el `WHERE`; de la que aporta NULL, en el `ON`. |
| T3 | `NULL = NULL` es desconocido. `IS NOT DISTINCT FROM` en PG (sin B-tree ni hash: lento); en Oracle, `OR` con `IS NULL` o `DECODE`. |
| T4 | Dos relaciones 1:N independientes multiplican las filas (N×M) e inflan los agregados. `DISTINCT` oculta el error y cuesta una ordenación o hash; hay que agregar por separado. |
| T5 | NL: cualquier condición, poca memoria; bueno con externa pequeña e índice, malo con externa grande sin índice. Hash: solo igualdad, construye en memoria y usa lotes si no cabe. Merge: ordenación, admite desigualdad en Oracle. NL produce filas a medida que recorre; hash necesita construir la tabla entera. |
| T6 | Programación dinámica. Hasta 8 elementos reordena libremente; con 1 respeta el orden escrito. A partir de 12, búsqueda genética heurística, más rápida pero posiblemente peor y no determinista. |
| T7 | filas(A)×filas(B)/max(distintos). Falla con estadísticas viejas, correlación, sesgo sin histogramas, expresiones y muchos joins encadenados. Síntoma: nested loop estimado para pocas filas que recorre cientos de miles. |
| T8 | Para en la primera correspondencia y no duplica filas. `x NOT IN (…, NULL)` es desconocido y devuelve 0 filas; además, en PG no se convierte en anti-join eficiente. |
| T9 | Quita un join que no aporta columnas ni cambia el número de filas. La FK validada garantiza que no cambia la cardinalidad (Oracle con `INNER`; PG limitado al `LEFT` hacia clave única). |
| P1 | a) A: el cliente sin pedidos aparece con NULL, y el que solo tiene pendientes también aparece con NULL. B: ambos desaparecen. b) Convierte el join externo en interno. c) `ciudad` en el `WHERE`; `estado` en el `ON`. |
| P2 | a) 12 filas: cada pedido se suma 4 veces y cada pago 3 veces. b) Agregar pedidos y pagos por separado (subconsultas o CTE) y unir por cliente. c) Oculta el error, cuesta, y además eliminaría importes iguales legítimos. |
| P3 | a) Nested loop con índice. b) Hash join. c) Nested loop (o sort-merge con desigualdad en Oracle), porque no hay hash posible. d) Merge join. e) Nested loop (devuelve filas pronto). |
| P4 | a) Subestimación: estadísticas, correlación o sesgo. b) El hash no cabe en memoria: E/S temporal; revisar la estimación o la memoria con cuidado. c) Área de trabajo insuficiente o join descontrolado; revisar plan, PGA y temporal. d) El límite es por operación y proceso: riesgo de agotar la memoria. e) `TO_NUMBER` implícito sobre la columna: unificar tipos en el diseño. |
| P5 | a) `LATERAL` / `CROSS APPLY` con índice. b) `FULL OUTER JOIN`. c) `NOT EXISTS` (o `LEFT JOIN … IS NULL`), evitando `NOT IN`. d) Self-join con `LEFT JOIN` para el empleado sin jefe. e) Si se añaden columnas homónimas, el join cambia de significado. f) `ORA-25154`: la columna de `USING` no se califica. |

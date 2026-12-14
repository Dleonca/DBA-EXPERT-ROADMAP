# Estrategias de unión en PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** los tres métodos de unión (bucles anidados, *hash*, *merge*) con sus casos favorables, y las semi y anti uniones, se presentaron en [S13D3](S13D3_PLANES_EJECUCION.md) (sección 2.3); los tipos de unión del SQL, *Memoize* y los límites de reordenación, en [S5D1](S5D1_JOIN_AVANZADOS.md); `work_mem` y `hash_mem_multiplier`, en [S15D2](S15D2_MEMORIA.md); el planificador y la búsqueda del orden de uniones, en [S36D1](S36D1_QUERY_PLANNER.md); la lectura de los datos de cada nodo, en [S36D2](S36D2_EXPLAIN_ANALYZE.md). Este documento estudia **cómo ejecuta y cómo valora** PostgreSQL cada método de unión: los **bucles anidados** (caminos **parametrizados**, *Materialize*, *Memoize* por dentro); el ***hash join*** (construcción y sondeo, cubos, **lotes** y su crecimiento, **optimización de sesgo** con valores frecuentes, *Parallel Hash*); el ***merge join*** (condiciones de fusión, ordenaciones, marca y restauración); las **semi y anti uniones** y la unicidad interior; las **uniones externas** y sus restricciones de orden; la **eliminación** de uniones; las uniones **por particiones**; los **costes** de cada método y por qué una mala estimación de filas elige el método equivocado; y un **método de diagnóstico**. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

En las consultas con varias tablas, la mayor parte del tiempo suele irse en las **uniones**. Para cada par de entradas, el planificador elige un método y un orden, y la elección correcta depende de cuatro factores:

- el **tamaño real** de cada entrada;
- la existencia de **índices** y de **orden** útil;
- la **memoria** disponible;
- el tipo de **condición** (igualdad, desigualdad, unión externa).

Los tres métodos tienen perfiles de coste muy distintos. Los bucles anidados son baratos con entradas exteriores pequeñas y desastrosos con grandes. El *hash join* es robusto con entradas grandes, pero derrama a disco si la memoria no basta. El *merge join* brilla cuando las entradas ya vienen ordenadas. Entender su mecánica interna permite leer un plan y saber, sin adivinar, si el método elegido es el problema o el síntoma.

---

## 2. Fundamentos y conceptos

### 2.1. Bucles anidados

| Variante | Funcionamiento |
| --- | --- |
| Básica | Por cada fila exterior, recorrer **toda** la entrada interior y evaluar la condición (`Join Filter`) |
| **Parametrizada** (la habitual) | Por cada fila exterior, ejecutar un camino interior **parametrizado** con el valor de la fila: `Index Scan` con `Index Cond: (p.cliente_id = c.id)` |
| Con **`Materialize`** | El interior (no parametrizado) se materializa en memoria la primera vez y se relee en cada bucle |
| Con **`Memoize`** (14+) | Caché de resultados del interior parametrizado por valor de la clave: si el exterior repite valores, se evitan búsquedas |
| Condiciones | Cualquier condición, incluidas desigualdades y expresiones arbitrarias (el único método que las admite todas) |
| Arranque | Inmediato: produce filas desde la primera (bueno con `LIMIT`) |
| Coste | ≈ coste exterior + filas exteriores × coste de un recorrido interior |

| *Memoize* por dentro | Detalle |
| --- | --- |
| Estructura | Tabla *hash* por valor de la clave, con lista LRU para desalojar |
| Memoria | `work_mem × hash_mem_multiplier` |
| Decisión | El planificador estima cuántos valores **distintos** tendrá el exterior: con muchas repeticiones, *Memoize* compensa |
| Riesgo | Si `n_distinct` está mal estimado, la caché falla casi siempre (desalojos) y solo añade coste |
| Requisitos | Operadores de igualdad con *hash*; interior determinista |

### 2.2. *Hash join*

| Fase | Detalle |
| --- | --- |
| **Construcción** (*build*) | Leer la entrada **interior** (la que el planificador estima menor) y meterla en una tabla *hash* por la clave de unión |
| **Sondeo** (*probe*) | Leer la entrada exterior y buscar cada fila en la tabla |
| Memoria | `work_mem × hash_mem_multiplier` (2,0 por defecto desde la 15) |
| **Cubos** | Número de cubos (potencia de 2) dimensionado por la estimación de filas; se **duplica** durante la construcción si hay más filas de las previstas (`Buckets: … (originally …)`) |
| **Lotes** (*batches*) | Si la tabla no cabe, se divide la entrada interior en N lotes por los bits del *hash*: el lote 0 en memoria, los demás en archivos temporales; la entrada exterior se reparte igual; cada lote se procesa después |
| Crecimiento de lotes | Si un lote no cabe, se **duplica** el número de lotes durante la ejecución (`Batches: … (originally …)`) |
| Explosión de lotes | Con muchos valores **iguales** en la clave, un lote no se puede dividir (todas las filas tienen el mismo *hash*): crecimiento inútil y uso de memoria mayor del previsto |
| **Optimización de sesgo** | Si la clave del lado **exterior** tiene valores muy frecuentes (MCV), sus filas interiores se guardan en "cubos de sesgo" siempre en memoria (hasta un 2 % de la memoria): las filas exteriores más frecuentes no se derraman a disco |
| Condiciones | Solo **igualdad** con operadores con *hash* (más condiciones adicionales como filtro) |
| Arranque | Bloqueante: hay que construir la tabla antes de producir la primera fila |

| *Parallel Hash* (11+) | Detalle |
| --- | --- |
| Funcionamiento | Los trabajadores construyen **una tabla compartida** en memoria dinámica compartida, en lugar de que cada uno construya la suya |
| Memoria | Suma de la de los participantes |
| Lotes | También pueden ser paralelos |
| En el plan | `Parallel Hash Join` y `Parallel Hash` |

### 2.3. *Merge join*

| Aspecto | Detalle |
| --- | --- |
| Funcionamiento | Recorrer ambas entradas **ordenadas** por la clave y avanzar la que tenga el valor menor |
| Orden | Proporcionado por un índice (*pathkeys*), por un `Sort`, o heredado de una unión anterior |
| Duplicados | Para cada grupo de valores iguales del exterior, el interior debe **volver** al inicio del grupo: **marca y restauración** (el interior debe soportarlo, o se añade `Materialize`) |
| Condiciones | Igualdad con operadores B-tree compatibles (*mergejoinable*); en PostgreSQL no admite rangos como condición de fusión |
| Ventajas | Sin límite de memoria (salvo las ordenaciones); resultado ordenado útil para el nivel superior (`ORDER BY`, `GroupAggregate`, otro *merge join*) |
| Uniones externas completas | `FULL JOIN` solo se puede hacer con *merge* o *hash* (no con bucles anidados) |

---

## 3. Arquitectura y componentes

### 3.1. Semi uniones, anti uniones y unicidad

| Tipo | Origen | Comportamiento |
| --- | --- | --- |
| **Semi unión** | `EXISTS`, `IN (subconsulta)` | Para cada fila exterior, basta **una** coincidencia: se detiene en la primera |
| **Anti unión** | `NOT EXISTS`, `LEFT JOIN ... WHERE derecha IS NULL` | Fila exterior sin coincidencias |
| `NOT IN` | Solo se convierte en anti unión si ni la columna ni la subconsulta pueden ser `NULL`; si no, `SubPlan` (a menudo con *hash*) y semántica de `NULL` diferente | Preferir `NOT EXISTS` |
| *Unique-ification* | Una semi unión puede ejecutarse como unión interna tras eliminar duplicados del interior (`HashAggregate`/`Unique`) si así se puede reordenar mejor |
| **`Inner Unique: true`** (con `VERBOSE`, 10+) | El planificador ha demostrado que el interior tiene como máximo una coincidencia (clave única): el ejecutor deja de buscar tras la primera, como en una semi unión |

### 3.2. Uniones externas

| Aspecto | Detalle |
| --- | --- |
| Orden | `A LEFT JOIN B` exige que A sea el lado que conserva filas: el planificador puede ejecutarlo como `B RIGHT JOIN A` (cambiando lados) en *hash* y *merge* |
| Reordenación | Limitada por las identidades de asociatividad válidas: no todos los órdenes son posibles |
| Reducción | Una condición `WHERE` que rechaza `NULL` en el lado opcional convierte la unión en interna ([S36D1](S36D1_QUERY_PLANNER.md)) |
| Condiciones en `ON` frente a `WHERE` | En una unión externa no son equivalentes: `ON` decide la coincidencia; `WHERE` filtra el resultado |
| Eliminación | `LEFT JOIN` innecesario (columnas no usadas, clave única) se elimina |

### 3.3. Uniones por particiones

| Aspecto | Detalle |
| --- | --- |
| Condición | Ambas tablas particionadas por la **misma clave** con límites compatibles (desde la 13, también límites no idénticos en ciertos casos), y la condición de unión incluye la clave de partición |
| Parámetro | `enable_partitionwise_join` (desactivado por defecto) |
| Plan | `Append` de uniones partición a partición, cada una con su propio método |
| Ventaja | Tablas *hash* más pequeñas, paralelismo natural, poda |
| Coste | Planificación más larga |

### 3.4. Costes de cada método

| Método | Coste aproximado | Sensible a |
| --- | --- | --- |
| Bucles anidados parametrizados | Exterior + filas_exterior × (descenso de índice + filas por clave) | **Filas exteriores** estimadas; caché (`effective_cache_size`) |
| *Hash join* | Interior (construcción) + exterior (sondeo) + E/S de lotes si no cabe | Tamaño del interior estimado; memoria |
| *Merge join* | Ordenaciones (si hacen falta) + recorrido lineal de ambas | Existencia de orden; tamaño de las ordenaciones |

El método equivocado casi siempre se debe a una **estimación de filas equivocada**: si el planificador cree que el exterior tiene 10 filas y tiene 100 000, los bucles anidados parecen baratos; si cree que el interior tiene 1 000 filas y tiene 50 millones, la tabla *hash* se derrama en cientos de lotes ([S36D4](S36D4_CARDINALIDAD.md)).

---

## 4. Funcionamiento interno

### 4.1. *Hash join* que derrama

```text
Hash Join  (actual time=8200..21400 rows=9800000 loops=1)
  Hash Cond: (l.producto_id = pr.id)
  -> Seq Scan on linea l  (rows=9800000)
  -> Hash  (actual time=8100..8100 rows=6000000 loops=1)
        Buckets: 262144 (originally 2048)  Batches: 64 (originally 1)  Memory Usage: 8193kB
        -> Seq Scan on producto pr  (rows=6000000)  (estimado: rows=1000)
Lectura: el planificador esperaba 1 000 productos (estimación errónea: tabla recién cargada sin ANALYZE);
  construyó el hash para 1 000, lo redimensionó y lo dividió en 64 lotes en disco.
  Con estadísticas, habría elegido construir el hash con la tabla adecuada y quizá más memoria.
```

### 4.2. Bucle anidado por subestimación

```text
Nested Loop  (rows estimadas=12, reales=240000)
  -> Bitmap Heap Scan on pedido p  (rows estimadas=12 reales=240000)
       Recheck Cond: (estado = 'PENDIENTE' AND region = 'NORTE')    ← columnas correlacionadas
  -> Index Scan using cliente_pkey on cliente c  (loops=240000)
Causa: independencia supuesta entre estado y region → selectividad multiplicada → 12 filas
Remedio: estadísticas extendidas (dependencies/mcv) sobre (estado, region); el plan pasa a hash join
```

---

## 5. Conceptos técnicos importantes

### 5.1. Método de diagnóstico de uniones

| Paso | Qué buscar |
| --- | --- |
| 1 | El nodo de unión con más tiempo propio (× `loops`) |
| 2 | Estimación frente a realidad de sus **entradas** (no solo de la unión) |
| 3 | Bucles anidados: ¿`loops` del interior enorme? ¿el interior usa índice (`Index Cond`) o `Join Filter`? |
| 4 | *Hash*: ¿`Batches` > 1? ¿"originally" distinto? ¿lado de construcción el menor? |
| 5 | *Merge*: ¿`Sort` caros solo para la unión? ¿`Materialize` por duplicados? |
| 6 | *Memoize*: ¿aciertos frente a fallos? |
| 7 | Probar el método alternativo en una sesión (`SET LOCAL enable_nestloop = off`...) y comparar el tiempo **real** |
| 8 | Corregir la **causa** (estadísticas, índice, memoria, reescritura), no fijar el método |

### 5.2. Uniones: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Métodos | Bucles anidados, *hash*, *merge* | Los mismos, con variantes (*nested loops batching*, *hash join* derecho, *merge join cartesian*) |
| Caché del interior | *Memoize* | Caché de resultados escalares, *buffer cache* |
| Adaptación en ejecución | Redimensionado de cubos y lotes | **Planes adaptativos**: el método se decide en ejecución entre bucles anidados y *hash* (*statistics collector*) |
| *Hash* con sesgo | Cubos de sesgo por MCV | Distribución adaptativa en paralelo (*hybrid hash*) |
| Uniones por rango | Solo bucles anidados | *Merge join* admite desigualdades |
| Uniones por particiones | Desactivadas por defecto | Totales o parciales (*partition-wise joins*), muy usadas en paralelo |

---

## 6. Ejemplos ilustrativos

### 6.1. Bucle anidado parametrizado

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT c.nombre, p.total FROM ventas.cliente c JOIN ventas.pedido p ON p.cliente_id = c.id
WHERE  c.id IN (17, 42, 99);
-- Nested Loop → Index Scan on cliente (3 filas) → Index Scan using pedido_cliente_ix  Index Cond: (cliente_id = c.id)
```

### 6.2. Memoria del *hash join* y lotes

```sql
SET work_mem = '16MB';
EXPLAIN (ANALYZE) SELECT ... FROM ventas.linea l JOIN catalogo.producto pr ON pr.id = l.producto_id;
-- Hash ... Batches: 16  Memory Usage: 32769kB      (work_mem × hash_mem_multiplier = 32 MB)
SET work_mem = '256MB';                               -- solo en la sesión de prueba
EXPLAIN (ANALYZE) SELECT ...;
-- Hash ... Batches: 1  Memory Usage: 410000kB
RESET work_mem;
```

### 6.3. *Merge join* aprovechando índices

```sql
EXPLAIN SELECT * FROM ventas.pedido p JOIN ventas.factura f ON f.pedido_id = p.id ORDER BY p.id;
-- Merge Join  Merge Cond: (p.id = f.pedido_id)
--   -> Index Scan using pedido_pkey on pedido p
--   -> Index Scan using factura_pedido_ix on factura f
```

### 6.4. `NOT IN` frente a `NOT EXISTS`

```sql
EXPLAIN SELECT * FROM ventas.cliente c WHERE c.id NOT IN (SELECT cliente_id FROM ventas.pedido);
-- Seq Scan on cliente  Filter: (NOT (hashed SubPlan 1))   (o SubPlan por fila si no cabe)
EXPLAIN SELECT * FROM ventas.cliente c WHERE NOT EXISTS (SELECT 1 FROM ventas.pedido p WHERE p.cliente_id = c.id);
-- Hash Anti Join  Hash Cond: (c.id = p.cliente_id)
```

### 6.5. Unicidad interior demostrada

```sql
EXPLAIN (VERBOSE, COSTS OFF)
SELECT p.id, c.nombre FROM ventas.pedido p JOIN ventas.cliente c ON c.id = p.cliente_id;
-- Hash Join  Inner Unique: true  Hash Cond: (p.cliente_id = c.id)
```

### 6.6. Uniones por particiones

```sql
SET enable_partitionwise_join = on;
EXPLAIN SELECT ... FROM ventas.pedido_part p JOIN ventas.linea_part l
  ON l.pedido_id = p.id AND l.mes = p.mes WHERE p.mes BETWEEN '2026-10' AND '2026-12';
-- Append → Hash Join (pedido_part_2026_10 ⋈ linea_part_2026_10) → Hash Join (…_11) → Hash Join (…_12)
```

---

## 7. Enfoque profesional DBA

- **Conocer la mecánica** de cada método: caminos parametrizados y *Memoize*; construcción, cubos, lotes y sesgo en *hash*; orden, marca y restauración en *merge*.
- **Reconocer en el plan** las señales de un método mal elegido (bucles enormes, lotes, ordenaciones innecesarias).
- **Relacionar** el método con la **estimación de filas** de las entradas y corregir la causa.
- **Preferir `NOT EXISTS`** a `NOT IN` y conocer las semi uniones y la unicidad interior.
- **Usar** las uniones por particiones cuando el diseño lo permite.
- **Dimensionar la memoria** (`work_mem`, `hash_mem_multiplier`) con datos de derrames reales.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Fijar `enable_nestloop = off` globalmente | Planes peores en consultas OLTP | Solo diagnóstico |
| `work_mem` alto global para evitar lotes | Memoria multiplicada por nodos y sesiones | Por sesión, rol o función |
| Claves de unión con un valor dominante | Explosión de lotes | Revisar datos; filtros previos |
| `NOT IN` con columnas que admiten `NULL` | Resultados vacíos inesperados y planes malos | `NOT EXISTS` |
| *Memoize* con estimación de distintos errónea | Sobrecoste | Estadísticas; `enable_memoize` para comparar |
| Uniones por particiones con miles de particiones | Planificación costosa | Activarlas por consulta |

---

## 9. Resumen conceptual

- Los **bucles anidados** usan caminos interiores **parametrizados** (índices) y admiten cualquier condición. Su arranque es inmediato, pero su coste crece con las filas exteriores. ***Memoize*** almacena en caché los resultados del interior.
- El ***hash join*** construye una tabla con el interior y la sondea con el exterior. Si la memoria (`work_mem × hash_mem_multiplier`) no basta, usa **lotes** en disco. Redimensiona cubos y lotes ante estimaciones erróneas, protege los **valores frecuentes** del exterior y puede ser **paralelo y compartido**.
- El ***merge join*** recorre entradas **ordenadas** y usa marca y restauración para los duplicados. No consume memoria propia y produce un resultado ordenado.
- Las **semi y anti uniones** (de `EXISTS`/`NOT EXISTS`) y la **unicidad interior** detienen la búsqueda en la primera coincidencia. `NOT IN` tiene una semántica de `NULL` que impide optimizarlo.
- Las **uniones externas** limitan el orden y pueden reducirse a internas o eliminarse. Las **uniones por particiones** unen partición a partición.
- Elegir un método equivocado es casi siempre consecuencia de una **mala estimación de filas**.

---

## Referencias y documentación oficial

- [PostgreSQL — Planner/Optimizer: Generating Possible Plans](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [PostgreSQL — Using EXPLAIN (ejemplos de uniones)](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — Resource Consumption: `work_mem`, `hash_mem_multiplier`](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Planner Method Configuration: `enable_hashjoin`, `enable_mergejoin`, `enable_nestloop`, `enable_memoize`, `enable_partitionwise_join`](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — Parallel Hash Join; Parallel Joins](https://www.postgresql.org/docs/current/parallel-plans.html)
- [PostgreSQL — `src/backend/executor/nodeHashjoin.c` y `nodeHash.c` (comentarios sobre lotes y sesgo)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/executor)

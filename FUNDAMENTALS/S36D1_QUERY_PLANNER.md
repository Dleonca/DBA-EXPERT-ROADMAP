# El planificador de consultas de PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** el optimizador basado en costes como concepto se presentó en [S13D1](S13D1_SQL_TUNING_BASICO.md) (sección 2.4); el recorrido de una consulta por el código (*parser*, reescritor, planificador, ejecutor), en [S27D1](S27D1_ARQUITECTURA_INTERNA.md) (sección 2.2); los límites de reordenación de uniones (`join_collapse_limit`, `from_collapse_limit`, GEQO) y las transformaciones de subconsultas, en [S5D1](S5D1_JOIN_AVANZADOS.md) y [S5D2](S5D2_SUBCONSULTAS.md); los parámetros de coste y su ajuste al almacenamiento, en [S15D5](S15D5_PARAMETROS_SERVIDOR.md); el CBO de Oracle, en [S32D3](S32D3_CBO.md). Este documento abre la semana del planificador de PostgreSQL estudiando **cómo construye un plan**: las fases del planificador (**preprocesamiento**, aplanamiento de subconsultas y subenlaces, *inlining* de funciones, simplificación de expresiones, **clases de equivalencia**); las estructuras internas (**`RelOptInfo`**, **caminos** y ***pathkeys***); la **generación de caminos** de acceso y la **poda por dominancia** (`add_path`); la **búsqueda del orden de uniones** (programación dinámica y GEQO); el **modelo de costes** completo (arranque frente a total, fracción de cursor, `LIMIT`); la planificación **paralela** y por particiones; los **planes genéricos y personalizados**; y las formas de **influir** en el planificador (parámetros `enable_*`, extensiones de pistas). Las estimaciones de filas se estudian en [S36D4](S36D4_CARDINALIDAD.md) y las estadísticas en [S36D5](S36D5_ESTADISTICAS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL no tiene *hints* nativos y su planificador no guarda planes entre sesiones de forma persistente. Cada sentencia se planifica a partir de las estadísticas y de un modelo de costes, salvo los planes que se reutilizan dentro de una sesión. Esto tiene dos consecuencias para el DBA:

- La única forma "oficial" de influir en el plan es **dar al planificador mejor información**: estadísticas, costes correctos, consultas bien escritas e índices adecuados.
- Para diagnosticar un mal plan hay que entender **cómo razona**: qué alternativas considera, cuáles descarta y por qué, y qué supuestos hace.

Este documento sigue el camino de una consulta desde el árbol reescrito hasta el plan elegido.

---

## 2. Fundamentos y conceptos

### 2.1. Fases del planificador

```text
Árbol de consulta reescrito (Query)
  │
  ├─ 1. Preprocesamiento (subquery_planner)
  │     · aplanar subconsultas del FROM (pull-up) y subenlaces IN/EXISTS → semi/anti uniones
  │     · inlining de funciones SQL simples; expansión de vistas (ya hecha por el reescritor)
  │     · simplificación de expresiones constantes; reducción de uniones externas a internas
  │     · distribución de condiciones a cada relación; clases de equivalencia
  │     · expansión de herencia y particiones (con poda en tiempo de planificación)
  │
  ├─ 2. Caminos de exploración por relación base (set_base_rel_pathlists)
  │     · Seq Scan, Index Scan, Index Only Scan, Bitmap Heap Scan, TID Scan, caminos paralelos
  │
  ├─ 3. Búsqueda del orden de uniones (make_rel_from_joinlist)
  │     · programación dinámica por niveles, o GEQO si hay muchas relaciones
  │
  ├─ 4. Caminos de nivel superior (grouping_planner)
  │     · agregación, ventanas, DISTINCT, ORDER BY, LIMIT, conjuntos (UNION...)
  │
  └─ 5. Elegir el camino más barato y convertirlo en plan (create_plan) → setrefs
```

### 2.2. Preprocesamiento: transformaciones que cambian el problema

| Transformación | Efecto |
| --- | --- |
| **Aplanamiento de subconsultas** (*pull-up*) | Una subconsulta simple del `FROM` (sin agregación, `LIMIT`, funciones de ventana...) se integra en la consulta: sus tablas entran en la búsqueda de uniones |
| **Subenlaces** `IN`/`EXISTS` | Se convierten en **semi uniones**; `NOT EXISTS` en **anti uniones** (`NOT IN` solo si no puede haber `NULL`) |
| ***Inlining*** de funciones SQL | Funciones `LANGUAGE sql` simples se sustituyen por su cuerpo (escalares y, si son `STABLE`/`IMMUTABLE` y de una sola sentencia, las que devuelven conjuntos) |
| CTE | Se integran en la consulta si se referencian una vez y no tienen efectos secundarios (12+), salvo `MATERIALIZED` |
| **Reducción de uniones externas** | `LEFT JOIN` con una condición `WHERE` que rechaza `NULL` en el lado derecho se convierte en unión interna |
| **Eliminación de uniones** | `LEFT JOIN` a una tabla cuyas columnas no se usan y cuya clave de unión es única: se elimina; en la **18**, también ciertas autouniones (*self-join elimination*) |
| Constantes | Plegado de expresiones constantes y funciones inmutables |
| Particiones | Poda en planificación con valores conocidos; la poda en ejecución queda para parámetros |

### 2.3. Clases de equivalencia

| Concepto | Detalle |
| --- | --- |
| Qué son | Conjuntos de expresiones que deben ser iguales según las condiciones `a = b` de la consulta (`p.cliente_id = c.id AND c.id = 42` → {p.cliente_id, c.id, 42}) |
| Usos | **Deducir** condiciones nuevas (`p.cliente_id = 42` aunque no esté escrita); generar condiciones de unión entre cualquier par de la clase; razonar sobre **orden** (*pathkeys*) |
| Efecto | Un índice en `p.cliente_id` puede usarse con la constante deducida; más órdenes de unión posibles |
| Limitación | Solo con igualdades sobre operadores B-tree; las desigualdades no se propagan |

### 2.4. Caminos, *pathkeys* y dominancia

| Concepto | Detalle |
| --- | --- |
| **`RelOptInfo`** | Representa una relación (base o unión de varias) con su tamaño estimado y la lista de **caminos** posibles |
| **Camino** (*Path*) | Una forma de obtener la relación: tipo de nodo, coste de arranque, coste total, filas, ***pathkeys*** (orden de las filas que produce), parametrización (valores que necesita de fuera), si es paralelo |
| ***Pathkeys*** | El orden útil de un camino: un *Index Scan* produce filas ordenadas, que pueden ahorrar un `Sort` para un `Merge Join`, un `ORDER BY` o un `GroupAggregate` |
| **Poda** (`add_path`) | Un camino nuevo se descarta si otro existente es **igual o mejor** en coste total, coste de arranque, orden, parametrización y filas (con una tolerancia del 1 %); se conservan solo los caminos "no dominados" |
| Consecuencia | Un camino más caro **sobrevive** si aporta un orden útil o un arranque más rápido: el planificador lo usa más arriba si compensa |

---

## 3. Arquitectura y componentes

### 3.1. Búsqueda del orden de uniones

| Método | Detalle |
| --- | --- |
| **Programación dinámica** (por niveles) | Nivel 1: relaciones base. Nivel 2: todas las uniones de dos relaciones con condición de unión entre sí. Nivel k: combinar relaciones de niveles inferiores. En cada nivel se conservan los caminos no dominados de cada conjunto de relaciones |
| Evitar productos cartesianos | Solo se unen conjuntos con condición de unión entre sí, salvo que no quede otra opción |
| Restricciones de uniones externas | Las reglas de asociatividad de `LEFT`/`FULL JOIN` limitan los órdenes válidos |
| Límites | `from_collapse_limit` y `join_collapse_limit` (8): por encima, se respetan subproblemas según la forma escrita ([S5D1](S5D1_JOIN_AVANZADOS.md)) |
| **GEQO** | Con `geqo_threshold` (12) o más elementos: algoritmo genético; planificación más rápida pero no exhaustiva y, salvo `geqo_seed` fija, potencialmente distinta en cada planificación |
| Coste de planificar | Crece exponencialmente con el número de relaciones: consultas con 15–20 tablas pueden tardar más en planificarse que en ejecutarse (`Planning Time`) |

### 3.2. Modelo de costes

| Parámetro | Por defecto | Interviene en |
| --- | --- | --- |
| `seq_page_cost` | 1,0 | Páginas leídas secuencialmente (unidad de referencia) |
| `random_page_cost` | 4,0 | Páginas leídas aleatoriamente (índices, acceso al *heap* por índice) |
| `cpu_tuple_cost` | 0,01 | Cada fila procesada |
| `cpu_index_tuple_cost` | 0,005 | Cada entrada de índice |
| `cpu_operator_cost` | 0,0025 | Cada operador o función evaluado (multiplicado por el `COST` de la función) |
| `effective_cache_size` | 4 GB | Probabilidad de que las páginas de un índice ya estén en caché en accesos repetidos |
| `parallel_setup_cost`, `parallel_tuple_cost` | 1000, 0,1 | Arranque de trabajadores y paso de filas al líder |
| `min_parallel_table_scan_size`, `min_parallel_index_scan_size` | 8 MB, 512 kB | Tamaño mínimo para considerar paralelismo y número de trabajadores |
| `jit_above_cost` (y `jit_inline_above_cost`, `jit_optimize_above_cost`) | 100 000 (500 000) | Activar la compilación JIT |
| Por tablespace | `seq_page_cost`/`random_page_cost`/`effective_io_concurrency` con `ALTER TABLESPACE ... SET` | Almacenamientos distintos |

```text
Coste de un Seq Scan ≈ páginas × seq_page_cost + filas × (cpu_tuple_cost + nº_condiciones × cpu_operator_cost)
Coste de un Index Scan ≈ páginas de índice × random_page_cost + entradas × cpu_index_tuple_cost
                         + páginas del heap (según correlación, entre secuencial y aleatorio) + CPU por fila
```

### 3.3. Coste de arranque, coste total y `LIMIT`

| Situación | Qué optimiza el planificador |
| --- | --- |
| Consulta normal | Coste **total** |
| `LIMIT n` | Fracción del coste: `arranque + (total − arranque) × n / filas` — favorece caminos con arranque bajo que producen filas en el orden pedido (índices ordenados, bucles anidados) |
| Cursores (`DECLARE CURSOR`) | `cursor_tuple_fraction` (0,1): supone que se leerá el 10 % del resultado |
| Riesgo de `LIMIT` | Si la estimación de filas es mala (por ejemplo, las filas buscadas están todas al final del índice), el plan "rápido" lee casi todo |

### 3.4. Planificación paralela y por particiones

| Mecanismo | Detalle |
| --- | --- |
| Caminos paralelos | Recorridos paralelos (secuencial, índice, *bitmap*), uniones con un lado paralelo, *Parallel Hash*, agregación parcial + final, `Gather` / `Gather Merge` |
| Restricciones | Funciones `PARALLEL UNSAFE` en la consulta, escrituras (salvo ciertos `CREATE TABLE AS`), cursores, consultas dentro de funciones paralelas... impiden o limitan el paralelismo |
| Número de trabajadores | Según el tamaño de la tabla (crece de forma logarítmica), `max_parallel_workers_per_gather` y `parallel_workers` por tabla |
| **Uniones por particiones** (`enable_partitionwise_join`, desactivado por defecto) | Si dos tablas están particionadas igual, unir partición con partición |
| **Agregación por particiones** (`enable_partitionwise_aggregate`) | Agregar cada partición por separado |
| Coste | Ambas multiplican el número de caminos que se evalúan: más tiempo y memoria de planificación |

### 3.5. Planes genéricos y personalizados

| Aspecto | Detalle |
| --- | --- |
| Sentencias preparadas | `PREPARE`, protocolo extendido de los controladores, sentencias de PL/pgSQL |
| Plan **personalizado** | Se planifica con los **valores** concretos de los parámetros en cada ejecución |
| Plan **genérico** | Se planifica una vez sin valores (estimaciones medias) y se reutiliza |
| Heurística | Las primeras **5** ejecuciones usan planes personalizados; después se compara el coste del genérico con el coste medio de los personalizados (más el coste de planificar) y se pasa al genérico si no es peor |
| `plan_cache_mode` | `auto` (por defecto), `force_custom_plan`, `force_generic_plan` (por sesión, función o usuario) |
| Riesgo | Datos sesgados: el plan genérico es bueno para el valor medio y malo para los valores extremos |
| Inspección | `EXPLAIN (GENERIC_PLAN)` (16+); `pg_prepared_statements.generic_plans` y `custom_plans` (14+) |

---

## 4. Funcionamiento interno

### 4.1. Una consulta de tres tablas

```sql
SELECT c.nombre, SUM(l.importe)
FROM   cliente c JOIN pedido p ON p.cliente_id = c.id
                 JOIN linea l  ON l.pedido_id = p.id
WHERE  c.region = 'NORTE' AND p.fecha >= DATE '2026-12-01'
GROUP  BY c.nombre;
```

```text
Preprocesamiento: condiciones c.region (a c), p.fecha (a p); clases {p.cliente_id, c.id}, {l.pedido_id, p.id}
Nivel 1: caminos para c (Seq Scan; Index Scan por región), p (Index Scan por fecha; Seq Scan),
         l (Seq Scan; Index Scan parametrizado por pedido_id)
Nivel 2: {c,p} con NL/Hash/Merge en ambos órdenes; {p,l}; ({c,l} no tiene condición directa → no)
Nivel 3: {c,p,l} = {c,p}⋈l o {p,l}⋈c, con cada método; se conservan los no dominados
Arriba:  HashAggregate o Sort + GroupAggregate según el coste; el camino total más barato gana
```

### 4.2. Por qué cambia un plan sin que nadie toque nada

| Causa | Mecanismo |
| --- | --- |
| Crecimiento de la tabla | El planificador escala `reltuples` por las páginas **actuales**: estimaciones y costes se mueven |
| Nuevo `ANALYZE` | Distribuciones distintas (muestreo) |
| Paso a plan genérico | Tras 5 ejecuciones de una sentencia preparada |
| Cambio de parámetros | `work_mem`, `random_page_cost`, `effective_cache_size` por sesión, usuario o base |
| Valores fuera del histograma | La estimación consulta el extremo real del índice |
| GEQO | Planes no deterministas en consultas grandes |

---

## 5. Conceptos técnicos importantes

### 5.1. Formas de influir en el planificador

| Medio | Uso | Precaución |
| --- | --- | --- |
| Estadísticas (objetivo, `n_distinct`, extendidas) | Primera opción | [S36D5](S36D5_ESTADISTICAS.md) |
| Parámetros de coste ajustados al hardware | Configuración global | No retocar para arreglar una consulta |
| `enable_*` (`enable_nestloop`, `enable_hashjoin`, `enable_seqscan`...) | **Diagnóstico** en una sesión: ver qué plan alternativo existe y su coste real | No desactivan del todo: añaden un coste enorme (en la 18, se muestran como `Disabled` en `EXPLAIN`); no usar globalmente |
| `SET` local en una función (`ALTER FUNCTION ... SET`) | Ajustes acotados a un proceso concreto | Documentar |
| Reescritura de la consulta | CTE `MATERIALIZED` como barrera, `OFFSET 0` (barrera tradicional), `LATERAL`, `UNION ALL` en lugar de `OR` | Mantener la intención clara |
| `COST` y `ROWS` de funciones; funciones de soporte | Información sobre funciones opacas | [S36D4](S36D4_CARDINALIDAD.md) |
| Extensión **`pg_hint_plan`** | Pistas en comentarios y tabla de pistas por consulta | Extensión externa; mantenimiento tras actualizaciones |

### 5.2. Planificador de PostgreSQL frente al CBO de Oracle

| Aspecto | PostgreSQL | Oracle ([S32D3](S32D3_CBO.md)) |
| --- | --- | --- |
| Transformaciones | Aplanamiento, semi/anti uniones, eliminación de uniones, *inlining* | Muchas más, basadas en heurística y en coste (fusión de vistas, *unnesting*, *OR expansion*, estrella...) |
| Búsqueda de uniones | Programación dinámica completa hasta límites; GEQO | Permutaciones con poda y límites internos |
| Modelo de costes | Páginas y CPU con parámetros configurables | Lecturas de un bloque y multibloque, CPU; estadísticas del sistema |
| Pistas | No nativas (`pg_hint_plan`) | Nativas |
| Planes compartidos entre sesiones | No (caché por sesión) | Sí (*shared pool*) |
| Estabilidad del plan | Sin mecanismo nativo | SPM, perfiles, *outlines* |
| Adaptación en ejecución | Poda de particiones en ejecución, *Memoize*, lotes de *hash* | Planes adaptativos, estadísticas dinámicas |

---

## 6. Ejemplos ilustrativos

### 6.1. Ver el efecto del preprocesamiento

```sql
EXPLAIN (VERBOSE, COSTS OFF)
SELECT * FROM ventas.pedido p
WHERE  p.cliente_id = 42 AND EXISTS (SELECT 1 FROM ventas.linea l WHERE l.pedido_id = p.id);
-- Nested Loop Semi Join  (EXISTS convertido en semi unión)
```

### 6.2. Unión eliminada

```sql
EXPLAIN SELECT p.id, p.fecha FROM ventas.pedido p LEFT JOIN ventas.cliente c ON c.id = p.cliente_id;
-- Seq Scan on pedido p  — la unión desaparece: c.id es único y no se usa ninguna columna de c
```

### 6.3. Tiempo de planificación con muchas tablas

```sql
EXPLAIN (SUMMARY, MEMORY) SELECT ... FROM t1 JOIN t2 ... JOIN t14 ...;
-- Planning: Buffers: ... Memory: used=24576kB
-- Planning Time: 312.4 ms        ← más que la ejecución
SET join_collapse_limit = 6;      -- en sesión, para medir el efecto (respeta más el orden escrito)
```

### 6.4. Plan alternativo para diagnóstico

```sql
BEGIN;
SET LOCAL enable_nestloop = off;
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;     -- ¿el plan con hash join es mejor de verdad?
ROLLBACK;
```

### 6.5. Planes genéricos de las sentencias preparadas de la sesión

```sql
SELECT name, generic_plans, custom_plans, LEFT(statement, 60) FROM pg_prepared_statements;
EXPLAIN (GENERIC_PLAN) SELECT * FROM ventas.pedido WHERE estado = $1 AND fecha >= $2;
```

### 6.6. Costes distintos por tablespace

```sql
ALTER TABLESPACE historico SET (seq_page_cost = 2, random_page_cost = 6);   -- almacenamiento más lento
```

### 6.7. `LIMIT` que elige un índice equivocado

```sql
EXPLAIN ANALYZE SELECT * FROM app.evento WHERE tipo = 'RARO' ORDER BY creado LIMIT 10;
-- Limit → Index Scan using evento_creado_ix  Filter: (tipo = 'RARO')  Rows Removed by Filter: 9 800 000
-- El planificador supuso que las filas 'RARO' estaban repartidas y aparecerían pronto en el orden de creado.
-- Remedio: índice (tipo, creado), o estadísticas que reflejen la rareza
```

---

## 7. Enfoque profesional DBA

- **Conocer las fases** del planificador y las transformaciones que aplica (y las que no).
- **Entender caminos, *pathkeys* y dominancia** para explicar por qué un plan "más caro" a nivel de nodo gana en el total.
- **Dominar el modelo de costes** y ajustarlo al hardware, no a una consulta.
- **Vigilar el tiempo de planificación** en consultas con muchas tablas o particiones.
- **Gestionar planes genéricos y personalizados** en aplicaciones con sentencias preparadas.
- **Usar `enable_*` solo para diagnóstico**, y extensiones de pistas como último recurso documentado.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `enable_*` desactivados globalmente | Planes malos en otras consultas | Solo en sesión de diagnóstico |
| Consultas generadas con decenas de tablas | Planificación lenta, GEQO no determinista | Simplificar; límites de colapso |
| Muchas particiones sin poda en planificación | Planificación costosa | Poda, menos particiones |
| `force_generic_plan` global | Planes malos con datos sesgados | Por función o usuario concretos |
| Funciones sin `COST`/`ROWS` adecuados | Estimaciones arbitrarias | Declararlos |
| `pg_hint_plan` sin control | Pistas olvidadas tras cambios de datos | Inventario y revisión |

---

## 9. Resumen conceptual

- El planificador **preprocesa** la consulta. Aplana subconsultas, convierte `IN`/`EXISTS` en semi uniones, hace *inlining* de funciones, reduce y elimina uniones, y deduce condiciones con **clases de equivalencia**.
- Para cada relación genera **caminos** con coste de arranque, coste total, orden (***pathkeys***) y parametrización. Solo conserva los **no dominados**.
- Busca el **orden de uniones** con **programación dinámica** por niveles, dentro de los límites de colapso, o con **GEQO** cuando hay muchas relaciones.
- El **modelo de costes** combina páginas (secuenciales o aleatorias) y CPU con parámetros configurables. `LIMIT` y los cursores favorecen los arranques rápidos.
- La planificación **paralela** y **por particiones** amplía las alternativas a cambio de tiempo de planificación.
- Las sentencias preparadas pasan de planes **personalizados** a **genéricos** tras 5 ejecuciones si el genérico no es peor.
- Se influye en el planificador sobre todo con **mejor información**. `enable_*` sirve para diagnóstico y `pg_hint_plan` es la vía extraordinaria.

---

## Referencias y documentación oficial

- [PostgreSQL — Overview of PostgreSQL Internals: Planner/Optimizer](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [PostgreSQL — Genetic Query Optimizer](https://www.postgresql.org/docs/current/geqo.html)
- [PostgreSQL — Query Planning (parámetros: Planner Method Configuration, Planner Cost Constants, Other Planner Options)](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — Controlling the Planner with Explicit JOIN Clauses](https://www.postgresql.org/docs/current/explicit-joins.html)
- [PostgreSQL — PREPARE (planes genéricos y personalizados)](https://www.postgresql.org/docs/current/sql-prepare.html)
- [PostgreSQL — `src/backend/optimizer/README` (caminos, clases de equivalencia, búsqueda de uniones)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/optimizer/README)
- [pg_hint_plan](https://github.com/ossc-db/pg_hint_plan)

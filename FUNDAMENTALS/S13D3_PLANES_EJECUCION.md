# Planes de ejecución

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia cómo **obtener, leer e interpretar** los planes de ejecución en ambos motores. Se cubren: la estructura de un plan como **árbol de operaciones** y su orden de ejecución; los **métodos de acceso** (recorridos completos, por índice, solo de índice, *bitmap*), los **métodos de unión** (bucles anidados, *hash*, *merge*) y las operaciones de **agregación, ordenación, partición y paralelismo**; en **PostgreSQL**, `EXPLAIN` y sus opciones (`ANALYZE`, `BUFFERS`, `VERBOSE`, `SETTINGS`, `GENERIC_PLAN`, `SERIALIZE`, `MEMORY`), la interpretación de costes, filas, bucles, filas descartadas y búferes; en **Oracle**, `EXPLAIN PLAN` frente a **`DBMS_XPLAN.DISPLAY_CURSOR`**, los formatos (`ALLSTATS LAST`, `+PEEKED_BINDS`, `+OUTLINE`, `ADAPTIVE`), las columnas `E-Rows`/`A-Rows`/`Starts`/`Buffers`, la **información de predicados** (acceso frente a filtro), la sección de **notas**, el valor *hash* del plan y los planes históricos; y un **método de diagnóstico** basado en localizar el primer paso donde las estimaciones se separan de la realidad y el paso donde se consume el tiempo. El método de optimización y los índices se estudiaron en [S13D1](S13D1_SQL_TUNING_BASICO.md) y las estadísticas en [S13D2](S13D2_ESTADISTICAS.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Un **plan de ejecución** es la receta concreta que el motor seguirá para obtener el resultado de una sentencia: qué tablas lee, en qué orden, con qué método de acceso, cómo las une, dónde filtra, ordena y agrupa. El SQL es declarativo (dice **qué** se quiere); el plan es la decisión del optimizador sobre **cómo** obtenerlo.

Saber leer planes es la habilidad central de la optimización de SQL:

- Explica **por qué** una sentencia es lenta: un recorrido completo de una tabla enorme, un bucle anidado que se repite millones de veces, una ordenación en disco.
- Revela **errores de estimación**: el optimizador creía que un paso devolvería 10 filas y devolvió 3 millones.
- Muestra si un **índice** se usa, cómo (para acceder o solo para filtrar) y con qué condiciones.
- Permite **comparar** el plan de hoy con el de ayer cuando una sentencia "de repente" empeora.
- Verifica el efecto de un cambio (índice, estadísticas, reescritura) antes de llevarlo a producción.

Los planes de PostgreSQL y de Oracle se presentan de forma distinta, pero los conceptos son los mismos. Este documento enseña a leer ambos.

---

## 2. Fundamentos y conceptos

### 2.1. El plan como árbol

Un plan es un **árbol de operaciones** (nodos). Cada nodo recibe filas de sus **hijos**, las procesa y entrega filas a su **padre**. Las hojas son accesos a tablas o índices; la raíz entrega el resultado al cliente.

```text
                Sort (ORDER BY)
                    │
                Hash Join (p.cliente_id = c.cliente_id)
                 ┌──┴───────────────┐
      Seq Scan pedido p         Hash
      (filtro: fecha >= …)        │
                               Index Scan cliente c
                               (región = 'NORTE')
```

Reglas de lectura comunes a ambos motores:

| Regla | Detalle |
| --- | --- |
| Se lee **de dentro hacia fuera** (de las hojas a la raíz) | Las operaciones más indentadas se ejecutan primero |
| Entre hermanos, **el primero** suele ser la entrada principal | En un *hash join*, el primer hijo (en Oracle) es el que se usa para **construir** la tabla *hash*; en PostgreSQL, la tabla *hash* se construye con el hijo marcado `Hash` (el segundo); en bucles anidados, el primer hijo es el **exterior** (el que dirige el bucle) |
| La ejecución es en **tubería** (*pipeline*) cuando es posible | Muchos nodos producen filas a medida que las reciben (un `Limit` puede detener a sus hijos antes de que terminen); otros son **bloqueantes** (`Sort`, `Hash`, agregaciones con *hash*): necesitan toda su entrada antes de producir la primera fila |
| Un nodo puede ejecutarse **muchas veces** | El hijo interior de un bucle anidado se ejecuta una vez por cada fila del exterior (`loops` en PostgreSQL; `Starts` en Oracle) |

### 2.2. Métodos de acceso

| Método | PostgreSQL | Oracle | Cuándo es adecuado |
| --- | --- | --- | --- |
| **Recorrido completo** | `Seq Scan` | `TABLE ACCESS FULL` | Gran parte de la tabla, tablas pequeñas, predicados no sargables |
| **Por índice** | `Index Scan` (índice + tabla) | `INDEX RANGE SCAN` / `UNIQUE SCAN` + `TABLE ACCESS BY INDEX ROWID [BATCHED]` | Pocas filas, o filas necesarias en el orden del índice |
| **Solo de índice** | `Index Only Scan` (con `Heap Fetches` si el mapa de visibilidad no está al día) | `INDEX RANGE SCAN` / `INDEX FAST FULL SCAN` sin acceso a la tabla | El índice contiene todas las columnas necesarias |
| **Bitmap** | `Bitmap Index Scan` + `Bitmap Heap Scan` (con `BitmapAnd`/`BitmapOr` para combinar índices) | Conversiones a *bitmap* de índices B-tree (`BITMAP CONVERSION FROM ROWIDS`) o índices *bitmap* | Selectividad intermedia; combinar varios índices |
| Recorrido completo del índice | `Index Scan` sin condición (por el orden) | `INDEX FULL SCAN` (ordenado) / `INDEX FAST FULL SCAN` (multibloque, sin orden) | El índice es más pequeño que la tabla o aporta el orden |
| Salto de índice | *Skip scan* en B-tree (PostgreSQL 18) | `INDEX SKIP SCAN` | La primera columna del índice tiene pocos valores distintos y no se filtra |
| Por partición | `Append` con particiones podadas (`Subplans Removed`) | `PARTITION RANGE SINGLE/ITERATOR/ALL` con `Pstart`/`Pstop` | Tablas particionadas |

### 2.3. Métodos de unión

| Método | Funcionamiento | Bueno cuando | Malo cuando |
| --- | --- | --- | --- |
| **Bucles anidados** (*nested loops*) | Por cada fila de la entrada exterior, busca las coincidentes en la interior (idealmente por índice) | La entrada exterior es **pequeña** y la interior tiene un índice en la columna de unión; se necesitan las primeras filas rápido | La entrada exterior es grande (millones de búsquedas) o la interior no tiene índice |
| **Hash join** | Construye una tabla *hash* en memoria con una entrada (la más pequeña) y recorre la otra buscando en ella | Entradas grandes sin orden útil, uniones por igualdad | Solo igualdad; la tabla *hash* no cabe en memoria (se divide en lotes en disco); bloqueante en la construcción |
| **Merge join** | Recorre dos entradas **ordenadas** por la clave de unión en paralelo | Ambas entradas ya ordenadas (índices) o el resultado se necesita ordenado; uniones por rango (Oracle) | Hay que ordenar entradas grandes solo para unir |
| Semi / anti unión | Variantes para `EXISTS`/`IN` y `NOT EXISTS`/`NOT IN` | Se detienen en la primera coincidencia | — |

Una regla útil: el error más dañino de un plan suele ser un **bucle anidado** elegido porque el optimizador **subestimó** la entrada exterior (creía 10 filas y eran 500 000); el resultado son 500 000 búsquedas por índice donde un *hash join* habría leído las dos tablas una sola vez.

### 2.4. Otras operaciones frecuentes

| Operación | PostgreSQL | Oracle | Observación |
| --- | --- | --- | --- |
| Ordenación | `Sort` (`Sort Method: quicksort` en memoria, `top-N heapsort` con `LIMIT`, `external merge Disk: …kB`) | `SORT ORDER BY`, `SORT ORDER BY STOPKEY` | En disco cuando no cabe en la memoria de trabajo |
| Ordenación incremental | `Incremental Sort` (13+) | — | Aprovecha un orden parcial existente |
| Agregación | `HashAggregate` (con lotes en disco desde 13), `GroupAggregate` (sobre entrada ordenada), `Aggregate` | `HASH GROUP BY`, `SORT GROUP BY`, `SORT AGGREGATE` | — |
| Límite | `Limit` | `COUNT STOPKEY` | Puede detener la ejecución de los hijos |
| Subconsulta | `SubPlan` (por fila), `InitPlan` (una vez) | `FILTER` con subconsulta, `VIEW` | Un `SubPlan` con muchos `loops` es una subconsulta correlacionada ejecutada por fila |
| Materialización y caché | `Materialize`, **`Memoize`** (14+: caché de resultados del lado interior de un bucle anidado) | `BUFFER SORT`, `VIEW` materializada, `TEMP TABLE TRANSFORMATION` | — |
| CTE | `CTE Scan` (si se materializa) | `TEMP TABLE TRANSFORMATION` / `LOAD AS SELECT` (si se materializa) | [S5D4](S5D4_CTE.md) |
| Paralelismo | `Gather` / `Gather Merge` con `Workers Planned/Launched`; nodos `Parallel …` | Operaciones `PX` (`PX COORDINATOR`, `PX SEND`, `PX RECEIVE`, `PX BLOCK ITERATOR`) | Comprobar los trabajadores realmente lanzados |
| Funciones de ventana | `WindowAgg` | `WINDOW SORT`, `WINDOW BUFFER` | [S6D1](S6D1_WINDOW_FUNCTIONS.md) |

### 2.5. Plan estimado frente a plan real

| Tipo | Qué muestra | Cómo se obtiene |
| --- | --- | --- |
| **Plan estimado** | El plan que el optimizador **elegiría** y sus estimaciones; la sentencia **no** se ejecuta | `EXPLAIN` (PostgreSQL); `EXPLAIN PLAN` + `DBMS_XPLAN.DISPLAY` (Oracle) |
| **Plan con estadísticas de ejecución** | El plan **realmente usado**, con filas, tiempos y lecturas **reales** por operación | `EXPLAIN (ANALYZE)` (PostgreSQL, **ejecuta** la sentencia); `DBMS_XPLAN.DISPLAY_CURSOR` con `ALLSTATS LAST` tras ejecutar con `GATHER_PLAN_STATISTICS` (Oracle); SQL Monitor; `auto_explain` |

El plan estimado puede **no coincidir** con el que se usa en la ejecución real:

- En Oracle, `EXPLAIN PLAN` no mira los valores de las variables de enlace y trata todas como `VARCHAR2`; la ejecución real usa *bind peeking*, los tipos reales y puede adaptar el plan. Por eso **`DISPLAY_CURSOR`** (el plan del cursor en memoria) es la fuente fiable.
- En PostgreSQL, `EXPLAIN` de una sentencia con constantes muestra un plan personalizado; la aplicación, con sentencias preparadas, puede estar usando un **plan genérico** ([S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 3.3). `EXPLAIN (GENERIC_PLAN)` (16+) muestra el plan genérico de una sentencia con parámetros `$n`.

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: `EXPLAIN` y sus opciones

| Opción | Efecto |
| --- | --- |
| (ninguna) | Plan estimado: coste, filas y anchura estimadas |
| **`ANALYZE`** | **Ejecuta** la sentencia y añade tiempos, filas y bucles reales. Con `INSERT`/`UPDATE`/`DELETE`, los cambios **se aplican**: envolver en `BEGIN; ... ROLLBACK;` |
| **`BUFFERS`** | Bloques compartidos leídos de caché (`hit`), de disco (`read`), ensuciados y escritos; bloques temporales y locales. Por defecto con `ANALYZE` desde PostgreSQL 18 |
| `VERBOSE` | Columnas de salida de cada nodo, nombres calificados, detalles de los trabajadores paralelos |
| `SETTINGS` | Parámetros del optimizador con valores distintos del predeterminado |
| `WAL` | Registros y bytes de WAL generados (con `ANALYZE`) |
| `TIMING OFF` | Sin medición de tiempo por nodo (reduce la sobrecarga de `ANALYZE` en sentencias con muchísimas filas) |
| `GENERIC_PLAN` (16+) | Plan genérico de una sentencia con parámetros `$1...` |
| `SERIALIZE` (17+) | Mide el coste de convertir el resultado al formato de salida (por ejemplo, valores grandes destostados) |
| `MEMORY` (17+) | Memoria usada por el planificador |
| `SUMMARY` | Tiempos de planificación y ejecución |
| `FORMAT TEXT \| JSON \| YAML \| XML` | Formato de salida (JSON para herramientas de visualización) |

### 3.2. PostgreSQL: anatomía de una línea del plan

```text
Index Scan using pedido_cliente_idx on pedido p  (cost=0.43..812.55 rows=210 width=48) (actual time=0.031..4.912 rows=198 loops=25)
  Index Cond: (cliente_id = c.cliente_id)
  Filter: (estado = 'PENDIENTE'::text)
  Rows Removed by Filter: 1840
  Buffers: shared hit=5120 read=88
```

| Elemento | Significado |
| --- | --- |
| `cost=0.43..812.55` | Coste estimado de **arranque** (hasta la primera fila) y **total** (hasta la última), en unidades del optimizador (`seq_page_cost = 1`), **acumulado** con los hijos |
| `rows=210` | Filas estimadas **por ejecución** del nodo |
| `width=48` | Bytes medios por fila |
| `actual time=0.031..4.912` | Milisegundos reales hasta la primera y la última fila, **por bucle** (promedio) |
| `rows=198` | Filas reales **por bucle** (promedio) |
| **`loops=25`** | Veces que se ejecutó el nodo: **multiplicar** tiempo y filas por `loops` para obtener el total (aquí, ≈ 4 950 filas y ≈ 123 ms en total) |
| `Index Cond` | Condición usada para **acceder** por el índice (acota la búsqueda) |
| `Filter` | Condición aplicada **después** de leer la fila (no acota la búsqueda) |
| `Rows Removed by Filter` | Filas leídas y descartadas (por bucle): muchas indican un acceso poco selectivo o un índice que no cubre la condición |
| `Buffers: shared hit / read` | Páginas encontradas en `shared_buffers` / leídas del sistema operativo (posiblemente de su caché), acumuladas con los hijos |
| `Heap Fetches` (en `Index Only Scan`) | Visitas a la tabla por páginas no marcadas como visibles |
| `Recheck Cond`, `Heap Blocks: exact=… lossy=…` (en `Bitmap Heap Scan`) | Bloques *lossy* indican que el *bitmap* no cupo en `work_mem` y hay que volver a comprobar todas las filas del bloque |
| `Batches`, `Memory Usage` (en `Hash`) | Más de un lote indica que la tabla *hash* no cupo en memoria |
| `Workers Planned / Launched` | Paralelismo previsto y obtenido |
| `Planning Time`, `Execution Time` | Tiempos totales; un tiempo de planificación alto también es un problema |

### 3.3. Oracle: `EXPLAIN PLAN` y `DBMS_XPLAN`

| Función | Fuente | Uso |
| --- | --- | --- |
| `EXPLAIN PLAN FOR ...` + **`DBMS_XPLAN.DISPLAY`** | `PLAN_TABLE` | Plan estimado (sin ejecutar; sin *bind peeking*) |
| **`DBMS_XPLAN.DISPLAY_CURSOR(sql_id, child, formato)`** | `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL` | **Plan real** de un cursor en memoria; con estadísticas de ejecución si se recogieron |
| `DBMS_XPLAN.DISPLAY_AWR` / `DISPLAY_WORKLOAD_REPOSITORY` | `DBA_HIST_SQL_PLAN` | Planes históricos (Diagnostics Pack) |
| `DBMS_XPLAN.DISPLAY_SQL_PLAN_BASELINE` | Líneas base | Planes de SQL Plan Management |
| `DBMS_XPLAN.COMPARE_PLANS` (versiones recientes) | Varias fuentes | Informe de diferencias entre dos planes |
| SQL Monitor (`DBMS_SQL_MONITOR.REPORT_SQL_MONITOR`) | `V$SQL_PLAN_MONITOR` | Plan con actividad por línea **en tiempo real** (Tuning Pack) |

Formatos de `DISPLAY_CURSOR`:

| Formato | Contenido |
| --- | --- |
| `TYPICAL` (por defecto) | Plan, estimaciones, predicados, notas |
| **`ALLSTATS LAST`** | Estadísticas reales de la **última** ejecución: `Starts`, `A-Rows`, `A-Time`, `Buffers`, `Reads`, memoria de las áreas de trabajo |
| `ALLSTATS` | Acumuladas de todas las ejecuciones |
| `+PEEKED_BINDS` | Valores de enlace observados en el análisis |
| `+OUTLINE` | Indicaciones completas que reproducen el plan |
| `+ADAPTIVE` | Partes de un plan adaptativo, activas e inactivas |
| `+ALIAS`, `+PROJECTION`, `+COST`, `+PARALLEL` | Detalles adicionales |

Para que haya estadísticas reales por operación, la sentencia se ejecuta con la indicación `/*+ GATHER_PLAN_STATISTICS */` o con `STATISTICS_LEVEL = ALL` en la sesión (con un coste de medición).

### 3.4. Oracle: anatomía del plan

```text
SQL_ID  7h3k2mq9x1z4c, child number 0
Plan hash value: 2948576120

--------------------------------------------------------------------------------------------------------
| Id  | Operation                             | Name               | Starts | E-Rows | A-Rows | Buffers |
--------------------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT                      |                    |      1 |        |    198 |    5310 |
|   1 |  NESTED LOOPS                         |                    |      1 |    210 |    198 |    5310 |
|   2 |   TABLE ACCESS BY INDEX ROWID BATCHED | CLIENTE            |      1 |     25 |     25 |      12 |
|*  3 |    INDEX RANGE SCAN                   | CLIENTE_REGION_IX  |      1 |     25 |     25 |       2 |
|*  4 |   TABLE ACCESS BY INDEX ROWID BATCHED | PEDIDO             |     25 |      8 |    198 |    5298 |
|*  5 |    INDEX RANGE SCAN                   | PEDIDO_CLIENTE_IX  |     25 |     80 |   2038 |      51 |
--------------------------------------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------
   3 - access("C"."REGION"='NORTE')
   4 - filter("P"."ESTADO"='PENDIENTE')
   5 - access("P"."CLIENTE_ID"="C"."CLIENTE_ID")

Note
-----
   - this is an adaptive plan
```

| Elemento | Significado |
| --- | --- |
| `Id` / indentación | Árbol de operaciones; `*` indica que la operación tiene predicados |
| `Starts` | Veces que se ejecutó la operación |
| **`E-Rows`** | Filas estimadas **por ejecución** (`Starts`) |
| **`A-Rows`** | Filas reales **totales** (de todas las ejecuciones): comparar `A-Rows` con `E-Rows × Starts` |
| `A-Time` | Tiempo real acumulado (incluye el de los hijos) |
| `Buffers`, `Reads` | Lecturas lógicas y físicas acumuladas (incluye hijos) |
| `OMem`, `1Mem`, `Used-Mem`, `Used-Tmp` | Memoria óptima, de una pasada, usada, y espacio temporal de las áreas de trabajo |
| `Cost (%CPU)`, `Time` | Coste y tiempo estimados (formato `TYPICAL`) |
| `Pstart`/`Pstop` | Particiones accedidas (`KEY` = determinadas en ejecución) |
| **`access(...)`** | Predicado usado para **acceder** (acota el recorrido del índice o la unión) |
| **`filter(...)`** | Predicado aplicado **después** de obtener las filas; un `filter` en una operación de índice indica que parte de la condición no acota la búsqueda |
| **`Note`** | Información crítica: estadísticas dinámicas usadas, línea base o perfil aplicado, plan adaptativo, retroalimentación de estadísticas, perfil o parche SQL |
| `Plan hash value` | Identificador del plan: dos ejecuciones con distinto valor usaron planes distintos |

### 3.5. Fuentes de planes históricos

| Necesidad | PostgreSQL | Oracle |
| --- | --- | --- |
| Plan de una ejecución pasada | `auto_explain` en el log | `DBA_HIST_SQL_PLAN` (AWR), Statspack (nivel 6+) |
| Historial de planes por sentencia | No integrado (extensiones como `pg_store_plans`) | `DBA_HIST_SQLSTAT` por `PLAN_HASH_VALUE` y periodo |
| Plan actual de una sesión en ejecución | No directamente (extensiones como `pg_show_plans`) | `V$SQL_PLAN` por `SQL_ID` y `CHILD_NUMBER` de `V$SESSION`; SQL Monitor |

---

## 4. Funcionamiento interno

### 4.1. Método de lectura de un plan con estadísticas reales

1. **Mirar el total**: tiempo de ejecución, lecturas totales, filas devueltas. ¿Es coherente el trabajo con el resultado? (Leer 2 millones de bloques para devolver 20 filas no lo es.)
2. **Localizar dónde está el tiempo o las lecturas**: recorrer el árbol buscando el nodo donde el tiempo o los búferes **saltan** (recordar que son acumulados: el tiempo propio de un nodo es el suyo menos el de sus hijos).
3. **Comparar estimaciones y realidad** en cada nodo, empezando por las **hojas**: buscar el **primer** nodo (el más profundo) donde las filas reales difieren de las estimadas en un factor grande (10× o más). Ese es el origen del error; los errores de los nodos superiores suelen ser consecuencia.
4. **Relacionar el error con su causa**: estadísticas obsoletas, columnas correlacionadas, sesgo, valor fuera de rango, predicado no estimable ([S13D2](S13D2_ESTADISTICAS.md)).
5. **Evaluar las decisiones derivadas**: con la cardinalidad real, ¿se habría elegido otro método de unión u otro orden? (Un bucle anidado con 500 000 ejecuciones del lado interior es el caso típico.)
6. **Revisar los accesos**: condiciones de acceso frente a filtros, filas descartadas, `Heap Fetches`, conversiones implícitas en los predicados.
7. **Revisar la memoria**: ordenaciones, *hash* y agregaciones en disco.

### 4.2. Errores típicos que revela un plan

| Patrón en el plan | Problema | Posible solución |
| --- | --- | --- |
| Bucle anidado con lado interior de `loops`/`Starts` enorme | Subestimación del lado exterior | Corregir la estimación (estadísticas, estadísticas extendidas); a veces reescribir |
| `Seq Scan` / `TABLE ACCESS FULL` de una tabla grande para pocas filas | Falta de índice, predicado no sargable, estimación errónea | Índice, reescritura del predicado, estadísticas |
| `Rows Removed by Filter` alto en un `Index Scan` / `filter` en una operación de índice | El índice acota solo parte de la condición | Índice compuesto que incluya la columna filtrada |
| `Index Scan` con muchas filas y lecturas aleatorias | Predicado poco selectivo o mala correlación | Recorrido completo o *bitmap* (el optimizador puede haberse equivocado por estimación) |
| `Heap Fetches` altos en `Index Only Scan` | Mapa de visibilidad desactualizado | `VACUUM` |
| `Sort Method: external merge Disk`, `Used-Tmp` | Memoria de trabajo insuficiente o volumen excesivo | Reducir filas antes de ordenar, índice que aporte el orden, más memoria para la sesión |
| `Hash` con `Batches` > 1 | La tabla *hash* no cabe en memoria | Memoria, o construir con la entrada más pequeña (revisar estimación) |
| `SubPlan` / `FILTER` con muchas ejecuciones | Subconsulta correlacionada por fila | Reescritura como unión o semiunión ([S5D2](S5D2_SUBCONSULTAS.md)) |
| Todas las particiones accedidas (`PARTITION RANGE ALL`, `Append` sin poda) | Predicado que no permite podar | Predicado sobre la clave de partición, sin funciones |
| Conversiones en los predicados (`TO_NUMBER("COL")`, `(col)::numeric`) | Conversión implícita de la columna | Tipos coherentes |
| `Workers Launched` menor que `Planned` | Falta de procesos paralelos disponibles | Capacidad de trabajadores paralelos |
| Nota de "dynamic statistics used" en Oracle | Faltan estadísticas o hay directivas | Recopilar estadísticas |
| Nota de "SQL plan baseline … used" / "SQL profile … used" | El plan está guiado | Tener en cuenta al analizar por qué no cambia |

### 4.3. El coste no es tiempo

El **coste** es una estimación interna del optimizador en unidades propias; sirve para comparar planes **de la misma sentencia** en la misma base, no para predecir segundos ni para comparar sentencias distintas. Un plan de coste 1 000 puede tardar más que uno de coste 50 000 si las estimaciones de filas son erróneas. Por eso el diagnóstico se basa en **filas y tiempos reales**, no en el coste.

### 4.4. Sobrecarga de la medición

| Herramienta | Coste |
| --- | --- |
| `EXPLAIN` sin `ANALYZE` | Solo planificación |
| `EXPLAIN ANALYZE` | Ejecuta la sentencia completa; la medición del tiempo por nodo añade sobrecarga (relevante con muchas filas, según el reloj del sistema; `TIMING OFF` la reduce) |
| `GATHER_PLAN_STATISTICS` / `STATISTICS_LEVEL = ALL` | Medición por operación con algo de sobrecarga; no activar `ALL` a nivel de sistema |
| `auto_explain.log_analyze` | Sobrecarga en **todas** las sentencias medidas (usar muestreo) |
| SQL Monitor | Bajo; automático para sentencias largas (con licencia) |

---

## 5. Conceptos técnicos importantes

### 5.1. Comparación de la terminología

| Concepto | PostgreSQL | Oracle |
| --- | --- | --- |
| Filas estimadas | `rows` (por bucle) | `E-Rows` (por `Starts`) |
| Filas reales | `actual rows` (**promedio por bucle**) | `A-Rows` (**total**) |
| Ejecuciones del nodo | `loops` | `Starts` |
| Tiempo real | `actual time` (por bucle, primera..última fila) | `A-Time` (acumulado) |
| Lecturas | `Buffers: shared hit/read` | `Buffers`, `Reads` |
| Condición de acceso | `Index Cond`, `Hash Cond`, `Merge Cond` | `access(...)` |
| Condición de filtro | `Filter`, `Join Filter` | `filter(...)` |
| Identificador del plan | — (comparar el texto) | `Plan hash value` |
| Notas del optimizador | — | Sección `Note` |
| Memoria de áreas de trabajo | `Sort Method`, `Memory Usage`, `Batches` | `OMem`, `1Mem`, `Used-Mem`, `Used-Tmp` |

La diferencia en la semántica de las filas reales es una fuente habitual de confusión: en PostgreSQL se multiplica `rows × loops`; en Oracle se compara `A-Rows` con `E-Rows × Starts`.

### 5.2. Herramientas de visualización

| Herramienta | Motor | Uso |
| --- | --- | --- |
| explain.depesz.com | PostgreSQL | Resalta los nodos con más tiempo propio y los errores de estimación |
| explain.dalibo.com (PEV2) | PostgreSQL | Visualización gráfica de planes en JSON |
| pgAdmin, DBeaver | PostgreSQL / ambos | Planes gráficos |
| SQL Developer, SQLcl, Enterprise Manager | Oracle | Planes, SQL Monitor (con licencia) |
| SQLT (SQLTXPLAIN) | Oracle | Informe completo de diagnóstico de una sentencia (herramienta de soporte de Oracle) |

Al usar servicios web para visualizar planes, hay que tener en cuenta que los planes contienen **nombres de objetos y, a veces, valores** de los datos (constantes en los predicados): no deben publicarse planes de sistemas con datos sensibles sin anonimizarlos (o usar las versiones instalables localmente).

### 5.3. Del plan a la acción

| Diagnóstico | Acción preferente |
| --- | --- |
| Estimación errónea por estadísticas | Estadísticas ([S13D2](S13D2_ESTADISTICAS.md)) |
| Estimación errónea por correlación | Estadísticas extendidas / grupos de columnas |
| Acceso ineficiente con estimación correcta | Índice adecuado o reescritura ([S13D1](S13D1_SQL_TUNING_BASICO.md)) |
| Predicado no sargable | Reescritura o índice de expresión |
| Trabajo innecesario (columnas, filas, ordenaciones) | Reescritura de la sentencia o de la aplicación |
| Plan correcto pero memoria insuficiente | Memoria de trabajo para esa sesión u operación |
| Plan inestable (cambia entre ejecuciones) | Causa en estadísticas o en valores de enlace; en Oracle, línea base de planes como estabilización |

---

## 6. Ejemplos ilustrativos

### 6.1. `EXPLAIN (ANALYZE, BUFFERS)` de una consulta con unión (PostgreSQL)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT c.nombre, p.pedido_id, p.total
FROM   cliente c
JOIN   pedido  p ON p.cliente_id = c.cliente_id
WHERE  c.region = 'NORTE'
AND    p.fecha >= DATE '2026-12-01'
ORDER  BY p.total DESC
LIMIT  20;
```

```text
Limit  (cost=18235.10..18235.15 rows=20 width=44) (actual time=842.913..842.918 rows=20 loops=1)
  Buffers: shared hit=401233 read=12880
  ->  Sort  (cost=18235.10..18240.35 rows=2100 width=44) (actual time=842.911..842.914 rows=20 loops=1)
        Sort Key: p.total DESC
        Sort Method: top-N heapsort  Memory: 28kB
        ->  Nested Loop  (cost=0.86..18179.22 rows=2100 width=44) (actual time=0.052..801.477 rows=181220 loops=1)
              ->  Index Scan using cliente_region_idx on cliente c  (cost=0.43..95.12 rows=30 width=24) (actual time=0.021..12.310 rows=24890 loops=1)
                    Index Cond: (region = 'NORTE'::text)
              ->  Index Scan using pedido_cliente_idx on pedido p  (cost=0.43..601.70 rows=70 width=28) (actual time=0.004..0.030 rows=7 loops=24890)
                    Index Cond: (cliente_id = c.cliente_id)
                    Filter: (fecha >= '2026-12-01'::date)
                    Rows Removed by Filter: 112
Planning Time: 0.412 ms
Execution Time: 843.002 ms
```

Lectura (plan ilustrativo):

1. El tiempo está en el `Nested Loop` (≈ 800 ms).
2. El **primer error de estimación** está en la hoja `Index Scan ... cliente`: estimaba **30** clientes del norte y hay **24 890** (factor ≈ 800). Por eso el optimizador eligió un bucle anidado: creía que haría 30 búsquedas en `pedido`, y hizo 24 890.
3. En el lado interior, `Rows Removed by Filter: 112` por bucle: el índice de `pedido` acota por cliente pero no por fecha; se leen unas 120 filas por cliente para quedarse con 7 (unos 3 millones de filas leídas en total).
4. Acciones posibles: corregir la estimación de `region` (estadísticas; ¿la región fue reorganizada recientemente?) y un índice `pedido (cliente_id, fecha)` que acote ambas condiciones; con la estimación correcta, un *hash join* probablemente sería preferible.

### 6.2. Plan genérico de una sentencia preparada (PostgreSQL 16+)

```sql
EXPLAIN (GENERIC_PLAN)
SELECT * FROM pedido WHERE cliente_id = $1 AND estado = $2;
--  Index Scan using pedido_cliente_idx on pedido  (cost=0.43..118.20 rows=12 width=60)
--    Index Cond: (cliente_id = $1)
--    Filter: (estado = $2)
```

Muestra el plan que se usaría sin conocer los valores: útil para entender por qué una sentencia preparada se comporta distinto de la misma consulta con constantes.

### 6.3. Plan real con estadísticas de ejecución (Oracle)

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ c.nombre, p.pedido_id, p.total
FROM   cliente c JOIN pedido p ON p.cliente_id = c.cliente_id
WHERE  c.region = 'NORTE' AND p.fecha >= DATE '2026-12-01'
ORDER  BY p.total DESC
FETCH FIRST 20 ROWS ONLY;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST +PEEKED_BINDS'));
```

```text
-----------------------------------------------------------------------------------------------------------------
| Id  | Operation                               | Name              | Starts | E-Rows | A-Rows |   A-Time   | Buffers |
-----------------------------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT                        |                   |      1 |        |     20 |00:00:00.91 |    408K |
|*  1 |  VIEW                                   |                   |      1 |     20 |     20 |00:00:00.91 |    408K |
|*  2 |   WINDOW SORT PUSHED RANK               |                   |      1 |   2100 |     20 |00:00:00.91 |    408K |
|   3 |    NESTED LOOPS                         |                   |      1 |   2100 |   181K |00:00:00.85 |    408K |
|   4 |     TABLE ACCESS BY INDEX ROWID BATCHED | CLIENTE           |      1 |     30 |  24890 |00:00:00.02 |     310 |
|*  5 |      INDEX RANGE SCAN                   | CLIENTE_REGION_IX |      1 |     30 |  24890 |00:00:00.01 |      52 |
|*  6 |     TABLE ACCESS BY INDEX ROWID BATCHED | PEDIDO            |  24890 |     70 |   181K |00:00:00.79 |    408K |
|*  7 |      INDEX RANGE SCAN                   | PEDIDO_CLIENTE_IX |  24890 |    120 |  2980K |00:00:00.21 |   74670 |
-----------------------------------------------------------------------------------------------------------------
Predicate Information (identified by operation id):
   5 - access("C"."REGION"='NORTE')
   6 - filter("P"."FECHA">=TO_DATE(' 2026-12-01 00:00:00', 'syyyy-mm-dd hh24:mi:ss'))
   7 - access("P"."CLIENTE_ID"="C"."CLIENTE_ID")
```

El mismo diagnóstico en notación de Oracle: en la línea 5, `E-Rows = 30` frente a `A-Rows = 24 890`; la línea 6 se ejecuta 24 890 veces (`Starts`); `A-Rows = 181K` frente a `E-Rows × Starts`; el filtro de fecha se aplica tras acceder a la tabla (línea 6, `filter`), no en el índice (línea 7, `access` solo por cliente). Plan ilustrativo.

### 6.4. `EXPLAIN PLAN` engaña con variables de enlace (Oracle)

```sql
-- La columna CODIGO es VARCHAR2; la aplicación la consulta con una variable numérica
VARIABLE v NUMBER
EXEC :v := 501344
EXPLAIN PLAN FOR SELECT * FROM producto WHERE codigo = :v;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
-- INDEX UNIQUE SCAN   ← EXPLAIN PLAN trata :v como VARCHAR2

SELECT * FROM producto WHERE codigo = :v;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR);
-- TABLE ACCESS FULL, filter(TO_NUMBER("CODIGO")=:V)   ← el plan real, con la conversión implícita
```

Por eso, para diagnosticar, se usa el plan del cursor realmente ejecutado.

### 6.5. Ordenación en disco y memoria de trabajo (PostgreSQL)

```text
Sort  (actual time=5210.4..6105.8 rows=4800000 loops=1)
  Sort Key: fecha, cliente_id
  Sort Method: external merge  Disk: 412800kB
  Buffers: shared hit=120 read=88411, temp read=51600 written=51650
```

```sql
-- Probar en la sesión con más memoria de trabajo
SET work_mem = '512MB';
EXPLAIN (ANALYZE, BUFFERS) SELECT ... ;
--  Sort Method: quicksort  Memory: 498211kB
RESET work_mem;
```

Antes de aumentar la memoria, preguntarse si hace falta ordenar 4,8 millones de filas (¿hay un `LIMIT` posible?, ¿un índice que aporte el orden?, ¿se puede agregar antes?).

### 6.6. Poda de particiones

```text
-- PostgreSQL
Append  (actual rows=51200 loops=1)
  Subplans Removed: 34
  ->  Index Scan using movimiento_2026_12_fecha_idx on movimiento_2026_12 ...
  ->  Index Scan using movimiento_2026_11_fecha_idx on movimiento_2026_11 ...

-- Oracle
| PARTITION RANGE ITERATOR |  | Pstart: 35 | Pstop: 36 |
```

Si aparece `PARTITION RANGE ALL` o un `Append` con todas las particiones, revisar si el predicado sobre la clave de partición tiene funciones o conversiones.

### 6.7. Subconsulta correlacionada ejecutada por fila

```text
Seq Scan on cliente c  (actual rows=24890 loops=1)
  Filter: (region = 'NORTE')
  SubPlan 1
    ->  Aggregate  (actual time=0.810..0.811 rows=1 loops=24890)
          ->  Index Scan using pedido_cliente_idx on pedido p  (actual rows=120 loops=24890)
```

`loops=24890` en el `SubPlan` indica que la subconsulta del `SELECT` se ejecuta una vez por cliente (≈ 20 s en total). Una reescritura con una agregación previa unida a `cliente` (o `LATERAL` con un índice adecuado) suele reducir el trabajo de forma drástica.

### 6.8. Comparar el plan actual con el histórico (Oracle, con Diagnostics Pack)

```sql
SELECT snap_id, plan_hash_value, executions_delta,
       ROUND(elapsed_time_delta / NULLIF(executions_delta, 0) / 1000, 1) AS ms_por_ejecucion
FROM   dba_hist_sqlstat
WHERE  sql_id = '7h3k2mq9x1z4c'
ORDER  BY snap_id;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_AWR('7h3k2mq9x1z4c', plan_hash_value => 1840221933));
```

Un cambio de `PLAN_HASH_VALUE` que coincide con el aumento del tiempo por ejecución identifica una **regresión de plan**; comparar los dos planes muestra qué cambió (método de unión, índice, orden).

---

## 7. Enfoque profesional DBA

- **Usar siempre planes con estadísticas reales** para diagnosticar (`EXPLAIN (ANALYZE, BUFFERS)`; `DISPLAY_CURSOR` con `ALLSTATS LAST`; SQL Monitor si hay licencia), y el plan estimado solo para explorar alternativas.
- **Obtener el plan que usa la aplicación**, no el de una prueba distinta: mismos valores y tipos de enlace, planes genéricos frente a personalizados, cursor real en Oracle.
- **Aplicar un método de lectura**: totales, dónde está el tiempo, primer error de estimación desde las hojas, causa del error, decisiones derivadas, accesos y filtros, memoria.
- **Dominar la notación de cada motor**, en especial la semántica de las filas reales (`rows × loops` en PostgreSQL; `A-Rows` frente a `E-Rows × Starts` en Oracle) y la distinción entre condiciones de acceso y filtros.
- **Leer las notas** de Oracle (estadísticas dinámicas, líneas base, perfiles, planes adaptativos) y los indicadores de memoria y paralelismo de ambos motores.
- **Conservar los planes**: `auto_explain` en PostgreSQL; AWR o Statspack en Oracle, para detectar y explicar regresiones.
- **Ejecutar `EXPLAIN ANALYZE` de DML con cuidado** (dentro de una transacción revertida) y considerar su coste en sentencias pesadas en producción.
- **Proteger la información** de los planes al compartirlos (nombres y valores de los datos).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Diagnosticar con el plan estimado | El plan real puede ser otro | Planes con estadísticas de ejecución del cursor real |
| `EXPLAIN PLAN` con variables de enlace en Oracle | Ignora valores y tipos reales | `DISPLAY_CURSOR` |
| Probar con constantes una sentencia que la aplicación prepara | Plan personalizado frente al genérico usado | `EXPLAIN (GENERIC_PLAN)`; `plan_cache_mode` |
| `EXPLAIN ANALYZE` de `UPDATE`/`DELETE` | Los cambios se aplican | `BEGIN; ... ROLLBACK;` |
| `EXPLAIN ANALYZE` de consultas muy pesadas en producción | Carga adicional | Ejecutar en réplica o entorno de pruebas representativo; `auto_explain` |
| Comparar costes entre sentencias distintas | Conclusiones sin sentido | El coste compara planes de una misma sentencia |
| Olvidar multiplicar por `loops` (PostgreSQL) | Subestimar el trabajo de los nodos interiores | `rows × loops`, `time × loops` |
| Comparar `A-Rows` con `E-Rows` sin `Starts` (Oracle) | Falsos errores de estimación | `E-Rows × Starts` |
| Fijarse en el error de estimación del nodo superior | Atacar la consecuencia, no la causa | Buscar el primer error desde las hojas |
| Caché caliente en las pruebas | Tiempos irreales | Comparar búferes y lecturas; considerar caché fría |
| `STATISTICS_LEVEL = ALL` a nivel de sistema | Sobrecarga | Indicación `GATHER_PLAN_STATISTICS` o nivel de sesión |
| Publicar planes en servicios web | Exposición de nombres y datos | Anonimizar o usar herramientas locales |
| Ignorar la sección `Note` | No ver líneas base, perfiles o estadísticas dinámicas | Leerla siempre |

---

## 9. Resumen conceptual

- Un **plan de ejecución** es un **árbol** de operaciones que se lee de las hojas a la raíz; algunos nodos trabajan en tubería y otros son **bloqueantes**; los nodos interiores de los bucles anidados se ejecutan **muchas veces**.
- **Métodos de acceso**: recorrido completo, por índice, solo de índice, *bitmap*, por partición. **Métodos de unión**: **bucles anidados** (exterior pequeño e índice en el interior), **hash join** (entradas grandes, igualdad), **merge join** (entradas ordenadas). El error más dañino suele ser un bucle anidado por **subestimación** del lado exterior.
- El **plan estimado** (`EXPLAIN`; `EXPLAIN PLAN`) puede diferir del **plan real**; para diagnosticar se usa el plan con **estadísticas de ejecución**: `EXPLAIN (ANALYZE, BUFFERS)` en PostgreSQL (ejecuta la sentencia) y **`DBMS_XPLAN.DISPLAY_CURSOR`** con `ALLSTATS LAST` en Oracle (con `GATHER_PLAN_STATISTICS`).
- **PostgreSQL**: coste de arranque y total, `rows` estimadas y reales **por bucle**, `loops`, `Index Cond` frente a `Filter`, `Rows Removed by Filter`, `Buffers`, `Heap Fetches`, `Sort Method`, `Batches`, trabajadores; opciones `GENERIC_PLAN` (16+), `SERIALIZE` y `MEMORY` (17+), `BUFFERS` por defecto con `ANALYZE` en la 18.
- **Oracle**: `Starts`, `E-Rows` (por ejecución), `A-Rows` (total), `A-Time`, `Buffers`, memoria de las áreas de trabajo, predicados **`access`** frente a **`filter`**, la sección **`Note`** y el **`Plan hash value`**; planes históricos en AWR (con licencia).
- El **método**: totales, dónde está el tiempo, **primer error de estimación desde las hojas**, causa, decisiones derivadas, accesos y filtros, memoria. El **coste** no es tiempo.
- El plan dirige la acción: estadísticas, índices, reescritura, memoria o estabilización del plan.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — EXPLAIN (opciones `ANALYZE`, `BUFFERS`, `GENERIC_PLAN`, `SERIALIZE`, `MEMORY`)](https://www.postgresql.org/docs/current/sql-explain.html)
- [PostgreSQL — Planner/Optimizer (visión general)](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [PostgreSQL — Controlling the Planner with Explicit JOIN Clauses](https://www.postgresql.org/docs/current/explicit-joins.html)
- [PostgreSQL — Parallel Plans](https://www.postgresql.org/docs/current/parallel-plans.html)
- [PostgreSQL — Partition Pruning](https://www.postgresql.org/docs/current/ddl-partitioning.html#DDL-PARTITION-PRUNING)
- [PostgreSQL — auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)

### Oracle Database

- [Oracle Database 19c — SQL Tuning Guide: Generating and Displaying Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html)
- [Oracle Database 19c — SQL Tuning Guide: Reading Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/reading-execution-plans.html)
- [Oracle Database 19c — SQL Tuning Guide: Joins](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/joins.html)
- [Oracle Database 19c — SQL Tuning Guide: Optimizer Access Paths](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_XPLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html)
- [Oracle Database 19c — SQL Tuning Guide: Monitoring Database Operations (SQL Monitor)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/monitoring-database-operations.html)
- [Oracle Database 19c — Reference: `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL`, `DBA_HIST_SQL_PLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

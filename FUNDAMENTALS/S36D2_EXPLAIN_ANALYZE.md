# `EXPLAIN ANALYZE` en profundidad

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** las opciones de `EXPLAIN`, la anatomía de una línea del plan (coste, filas, `loops`, `Index Cond` frente a `Filter`, `Buffers`), el método de lectura de un plan, la sobrecarga de la medición y las herramientas de visualización se estudiaron en [S13D3](S13D3_PLANES_EJECUCION.md); `auto_explain` como registro de planes lentos, en [S13D1](S13D1_SQL_TUNING_BASICO.md) (ejemplo 6.11); el planificador, en [S36D1](S36D1_QUERY_PLANNER.md). Este documento profundiza en **qué mide realmente** `EXPLAIN ANALYZE` y cómo interpretar cada dato: la **instrumentación** del ejecutor (contadores por nodo, temporizador y su sobrecarga, `pg_test_timing`); la semántica exacta de **tiempos, filas y bucles** (promedios, nodos `never executed`, filas fraccionarias en la 18); los **búferes** (compartidos, locales y temporales; *hit*, *read*, *dirtied*, *written*) y los **tiempos de E/S** (`track_io_timing`); la información **específica de cada nodo** (ordenaciones, *hash*, agregaciones, *bitmap*, *Memoize*, ordenación incremental, uniones, paralelismo); las secciones de **planificación**, **JIT**, **disparadores** y **serialización**; los **efectos secundarios** (DML, caché caliente y fría); y `auto_explain` como instrumento de producción. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

`EXPLAIN ANALYZE` es el instrumento de medida más importante de PostgreSQL: ejecuta la sentencia y anota en cada nodo del plan lo que realmente ocurrió. Pero es un instrumento, y como tal tiene **resolución, sobrecarga y sesgos**:

- los tiempos son promedios por bucle;
- los búferes se acumulan hacia arriba;
- la primera ejecución lee de disco y la segunda no;
- los trabajadores paralelos aparecen agregados;
- medir cada fila puede costar más que procesarla.

Interpretar mal estos detalles lleva a conclusiones equivocadas: optimizar un nodo que no era el problema, o atribuir a la consulta un tiempo que era de la red. Este documento recorre cada dato del plan real con su significado exacto.

---

## 2. Fundamentos y conceptos

### 2.1. Cómo se instrumenta la ejecución

| Elemento | Detalle |
| --- | --- |
| Contadores por nodo | Cada nodo del plan tiene una estructura de instrumentación: número de inicios (`loops`), filas producidas, tiempo hasta la primera fila y total, búferes, WAL |
| Medición del tiempo | Lectura del reloj al entrar y salir del nodo **por cada fila** pedida: con millones de filas, millones de lecturas del reloj |
| **Sobrecarga** | Depende de la fuente de reloj del sistema: con `tsc` es pequeña; con `hpet` o en ciertas máquinas virtuales puede multiplicar el tiempo de ejecución |
| Medirla | `pg_test_timing` (utilidad del servidor) muestra el coste de leer el reloj; `EXPLAIN (ANALYZE, TIMING OFF)` mide filas y búferes sin tiempos por nodo |
| Tiempo total | `Execution Time` incluye la ejecución completa pero **no** el envío de filas al cliente (salvo con `SERIALIZE`, que mide la conversión sin enviarla) ni el tiempo de red |

### 2.2. Tiempos, filas y bucles

| Dato | Semántica exacta |
| --- | --- |
| `actual time=A..B` | **Por bucle, promedio**: A = milisegundos hasta la primera fila; B = hasta la última; **incluye** a los hijos |
| `rows=R` | Filas producidas **por bucle, promedio**; en la **18** se muestran con decimales (antes se redondeaban: 0 podía significar "0,4 por bucle") |
| `loops=L` | Veces que se ejecutó el nodo (bucles anidados, `SubPlan`, trabajadores paralelos) |
| Total real del nodo | `B × L` ms y `R × L` filas |
| Tiempo **propio** del nodo | Su total menos el total de sus hijos (las herramientas de visualización lo calculan) |
| `(never executed)` | El nodo no llegó a ejecutarse (por ejemplo, el lado interior de una unión cuyo exterior no devolvió filas, o ramas podadas en ejecución) |
| Primera fila | El tiempo hasta la primera fila (A) muestra los nodos **bloqueantes** (ordenación, construcción del *hash*) |

### 2.3. Búferes y E/S

| Dato | Significado |
| --- | --- |
| `shared hit` | Páginas encontradas en `shared_buffers` |
| `shared read` | Páginas pedidas al SO: pueden venir de la **caché del SO** (rápido) o del disco (lento); `BUFFERS` no los distingue |
| `shared dirtied` | Páginas que el nodo modificó (incluye lecturas que fijan bits de pista: una `SELECT` puede ensuciar páginas) |
| `shared written` | Páginas sucias que la sesión tuvo que **escribir** para liberar un búfer (síntoma de presión en la caché o *bgwriter* insuficiente) |
| `local ...` | Tablas temporales (búferes locales de la sesión) |
| `temp read/written` | Archivos temporales: ordenaciones, *hash* o materializaciones que no cupieron en `work_mem` |
| Acumulación | Los búferes de un nodo **incluyen los de sus hijos** |
| **`I/O Timings`** (con `track_io_timing = on`) | `shared read=… write=…`, `temp read=… write=…`: tiempo real en llamadas de E/S; distingue caché del SO (microsegundos) de disco (milisegundos) |
| `Planning: Buffers` (13+) | Páginas leídas al planificar (catálogos, estadísticas, extremos de índices) |
| `WAL: records=… fpi=… bytes=…` (opción `WAL`) | WAL generado; `fpi` = imágenes de página completas |

---

## 3. Arquitectura y componentes

### 3.1. Información específica de cada nodo

| Nodo | Datos | Interpretación |
| --- | --- | --- |
| `Sort` | `Sort Method: quicksort / top-N heapsort / external merge`, `Memory: …kB` o `Disk: …kB` | `external merge` = no cupo en `work_mem` |
| `Incremental Sort` | `Full-sort Groups`, `Pre-sorted Groups`, memoria media y máxima | Aprovecha un orden parcial |
| `Hash` | `Buckets: … (originally …)`, `Batches: … (originally …)`, `Memory Usage` | `Batches` > 1 = lotes en disco; "originally" distinto = la estimación de filas falló y se redimensionó |
| `HashAggregate` | `Batches`, `Memory Usage`, `Disk Usage` (13+) | Agregación que derramó a disco |
| `Bitmap Heap Scan` | `Recheck Cond`, `Rows Removed by Index Recheck`, `Heap Blocks: exact=… lossy=…` | `lossy` = *bitmap* degradado por `work_mem` |
| `Index Only Scan` | `Heap Fetches` | Visitas al *heap* por páginas no *all-visible* |
| `Index Scan` (18) | `Index Searches` | Descensos del índice (`= ANY`, *skip scan*) |
| `Memoize` (14+) | `Cache Key`, `Hits`, `Misses`, `Evictions`, `Overflows`, `Memory Usage` | Muchas desalojos o pocos aciertos = caché poco útil |
| Uniones | `Join Filter`, `Rows Removed by Join Filter`, `Hash Cond`, `Merge Cond`, `Inner Unique` (con `VERBOSE`) | Muchas filas eliminadas por el filtro de unión = condición no usable para el acceso |
| Recorridos | `Filter`, `Rows Removed by Filter` | Filas leídas y descartadas |
| `Gather` / `Gather Merge` | `Workers Planned`, `Workers Launched` | Trabajadores no lanzados por falta de procesos (`max_parallel_workers`) |
| Nodos paralelos (con `VERBOSE`) | `Worker N: actual time=… rows=… loops=…` | Reparto entre líder y trabajadores |
| `Append` | `Subplans Removed: N` | Particiones podadas en ejecución |
| `LockRows`, `ModifyTable` | Filas bloqueadas o modificadas; `Tuples Inserted`, `Conflicting Tuples` (`ON CONFLICT`) | — |
| `Limit` | Corte del resultado | Los hijos pueden mostrar menos filas de las estimadas (correcto) |

### 3.2. Secciones al final del plan

| Sección | Contenido |
| --- | --- |
| `Planning Time` | Tiempo de planificación (más `Planning: Buffers` y `Memory` con `MEMORY`, 17+) |
| `Execution Time` | Tiempo de ejecución en el servidor |
| `Trigger <nombre>: time=… calls=…` | Tiempo de disparadores, incluidos los de claves foráneas (`RI_ConstraintTrigger`): un `DELETE` lento puede ser una clave foránea sin índice en la tabla hija |
| `JIT:` | Funciones compiladas y tiempos de generación, *inlining*, optimización y emisión: en consultas cortas, el JIT puede costar más de lo que ahorra |
| `Serialization: time=… output=…` (opción `SERIALIZE`, 17+) | Coste de convertir el resultado al formato de salida (incluye leer valores TOAST que `EXPLAIN ANALYZE` normal no lee) |

### 3.3. Efectos secundarios y sesgos

| Situación | Detalle |
| --- | --- |
| **DML** | `EXPLAIN ANALYZE` de `INSERT`/`UPDATE`/`DELETE` **modifica datos**: dentro de `BEGIN; ... ROLLBACK;` (los disparadores, secuencias y efectos externos sí ocurren) |
| Funciones con efectos | Se ejecutan |
| Caché fría frente a caliente | La primera ejecución lee del disco; la segunda, de la caché: comparar planes en el mismo estado, o mirar `shared read` |
| Valores TOAST | No se leen si la consulta no los necesita para filtrar: `EXPLAIN ANALYZE` puede ser más rápido que la consulta real (usar `SERIALIZE`) |
| Red y cliente | No incluidos: una consulta "lenta" en la aplicación puede ser rápida en el servidor (volumen de datos, latencia, N+1) |
| Valores de parámetros | Ejecutar con los **mismos** valores y el mismo tipo de plan (genérico o personalizado) que la aplicación |
| Sobrecarga de temporización | Ver sección 2.1 |

### 3.4. `auto_explain` en producción

| Parámetro | Uso |
| --- | --- |
| `auto_explain.log_min_duration` | Registrar planes de sentencias que superan este tiempo |
| `auto_explain.log_analyze` | Incluir datos reales (instrumenta **todas** las sentencias, no solo las registradas: sobrecarga) |
| `auto_explain.log_timing` | Desactivarlo reduce la sobrecarga manteniendo filas reales |
| `auto_explain.log_buffers`, `log_wal`, `log_settings`, `log_verbose`, `log_format` | Información adicional |
| `auto_explain.log_nested_statements` | Incluir sentencias dentro de funciones (crucial para PL/pgSQL) |
| `auto_explain.sample_rate` | Instrumentar solo una fracción de las sentencias |
| `auto_explain.log_parameter_max_length` (16+) | Registrar los valores de los parámetros |
| Carga | `session_preload_libraries` o `shared_preload_libraries`; o `LOAD 'auto_explain'` en una sesión de prueba |

---

## 4. Funcionamiento interno

### 4.1. Leer los bucles correctamente

```text
Nested Loop  (actual time=0.05..1850.20 rows=48000 loops=1)
  -> Index Scan using cliente_region_ix on cliente c  (actual time=0.02..1.10 rows=1200 loops=1)
  -> Index Scan using pedido_cliente_ix on pedido p  (actual time=0.01..1.52 rows=40 loops=1200)
        Buffers: shared hit=410000 read=36000
Lectura:
  - el lado interior se ejecutó 1 200 veces: 1,52 ms × 1 200 ≈ 1 824 ms → casi todo el tiempo
  - 40 filas por bucle × 1 200 = 48 000 filas
  - 36 000 páginas leídas del SO en el interior: acceso disperso (correlación baja)
  - ¿la estimación de c era 1 200 o 12? si era 12, el planificador eligió NL por subestimación
```

### 4.2. Paralelismo en el plan

```text
Gather  (actual time=12.1..2410.5 rows=3 loops=1)
  Workers Planned: 4
  Workers Launched: 2                          ← faltaron procesos: max_parallel_workers / max_worker_processes
  -> Partial HashAggregate  (actual time=2398.0..2398.1 rows=1 loops=3)   ← 3 = líder + 2 trabajadores
       -> Parallel Seq Scan on evento  (actual time=0.1..1810.0 rows=3333333 loops=3)
Las filas por bucle son por proceso: total = 3 333 333 × 3 ≈ 10 M filas
```

---

## 5. Conceptos técnicos importantes

### 5.1. Lista de comprobación al leer un plan real

| Pregunta | Dónde mirar |
| --- | --- |
| ¿Dónde se va el tiempo? | Tiempo propio por nodo × `loops` |
| ¿Dónde se separan estimación y realidad? | `rows` estimadas frente a reales (× `loops`) en el nodo más profundo donde divergen ([S36D4](S36D4_CARDINALIDAD.md)) |
| ¿Hay E/S real? | `shared read` + `I/O Timings` |
| ¿Hay derrames a disco? | `Sort Method: external`, `Batches` > 1, `temp read/written`, `Disk Usage` |
| ¿Se leen filas inútiles? | `Rows Removed by Filter/Join Filter/Index Recheck` |
| ¿Se ejecuta algo por fila? | `SubPlan` con muchos `loops`; disparadores |
| ¿El paralelismo funciona? | `Workers Launched` |
| ¿La planificación es un problema? | `Planning Time` |
| ¿El JIT ayuda o estorba? | Sección `JIT` |

### 5.2. `EXPLAIN ANALYZE` frente a las estadísticas reales de Oracle

| Aspecto | PostgreSQL | Oracle ([S32D5](S32D5_EXECUTION_PLANS.md)) |
| --- | --- | --- |
| Obtención | Ejecutar `EXPLAIN ANALYZE` (o `auto_explain`) | `GATHER_PLAN_STATISTICS` / `STATISTICS_LEVEL=ALL` + `DISPLAY_CURSOR(... 'ALLSTATS LAST')`; SQL Monitor |
| Filas | Por bucle (promedio) × `loops` | `A-Rows` total; `Starts` |
| Tiempo | Por bucle, incluye hijos | `A-Time` acumulado con hijos |
| Lecturas | `Buffers` (hit/read) | `Buffers`, `Reads`, `Writes` |
| Memoria y temporales | Por nodo (sort, hash) | `OMem`, `1Mem`, `Used-Mem`, `Used-Tmp` |
| Producción sin ejecutar a mano | `auto_explain` | Planes en caché con estadísticas, SQL Monitor (Tuning Pack), AWR |

---

## 6. Ejemplos ilustrativos

### 6.1. Medición completa

```sql
SET track_io_timing = on;            -- requiere privilegios; o activo en el servidor
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, WAL, FORMAT TEXT)
SELECT c.region, count(*), sum(p.total)
FROM   ventas.pedido p JOIN ventas.cliente c ON c.id = p.cliente_id
WHERE  p.fecha >= DATE '2026-11-01'
GROUP  BY c.region;
```

### 6.2. Coste del reloj

```text
$ pg_test_timing
Testing timing overhead for 3 seconds.
Per loop time including overhead: 19.8 ns      ← bajo: TIMING ON es asumible
(con > 1 µs por lectura, usar TIMING OFF en consultas con millones de filas)
```

### 6.3. DML sin consecuencias

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) DELETE FROM ventas.cliente WHERE id = 42;
-- Trigger for constraint pedido_cliente_fk: time=2840.1 calls=1   ← clave foránea sin índice en pedido
ROLLBACK;
```

### 6.4. Coste de la serialización y de TOAST

```sql
EXPLAIN (ANALYZE, SERIALIZE) SELECT * FROM docs.articulo WHERE categoria = 'TECNICO';
-- Serialization: time=1840.2 ms  output=812345kB  format=text   ← destostar y convertir documentos grandes
```

### 6.5. *Memoize* poco útil

```text
Memoize  (actual time=0.01..0.02 rows=1 loops=500000)
  Cache Key: p.producto_id
  Hits: 12000  Misses: 488000  Evictions: 470000  Overflows: 0  Memory Usage: 4097kB
→ casi todo son fallos: pocas repeticiones o caché pequeña (hash_mem); comparar con enable_memoize = off
```

### 6.6. `auto_explain` en una sesión de prueba

```sql
LOAD 'auto_explain';
SET auto_explain.log_min_duration = '200ms';
SET auto_explain.log_analyze = on;
SET auto_explain.log_buffers = on;
SET auto_explain.log_nested_statements = on;
SELECT app.procesar_cierre(DATE '2026-12-13');   -- los planes de las sentencias internas van al registro
```

### 6.7. JIT que no compensa

```text
JIT:
  Functions: 42
  Options: Inlining true, Optimization true, Expressions true, Deforming true
  Timing: Generation 8.1 ms, Inlining 95.3 ms, Optimization 210.4 ms, Emission 140.2 ms, Total 454.0 ms
Execution Time: 520.3 ms                 ← el JIT es el 87 % del tiempo: revisar jit_*_above_cost o jit = off en OLTP
```

---

## 7. Enfoque profesional DBA

- **Conocer la semántica exacta** de tiempos, filas y bucles (promedios por bucle, totales por multiplicación).
- **Interpretar los búferes** y activar `track_io_timing` para distinguir caché de disco.
- **Leer la información de cada nodo** (ordenaciones, *hash*, *bitmap*, *Memoize*, paralelismo) para localizar derrames y lecturas inútiles.
- **Revisar las secciones finales**: planificación, disparadores, JIT y serialización.
- **Controlar los sesgos**: DML en transacciones revertidas, estado de la caché, parámetros reales, sobrecarga del reloj.
- **Usar `auto_explain`** con muestreo y umbrales en producción.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `EXPLAIN ANALYZE` de DML fuera de una transacción | Cambios aplicados | `BEGIN ... ROLLBACK` |
| Medir solo con caché caliente | Subestimar el tiempo real | Observar `shared read`, repetir en frío si procede |
| `TIMING ON` en máquinas con reloj lento | Tiempos inflados | `pg_test_timing`, `TIMING OFF` |
| `auto_explain.log_analyze` sin muestreo | Sobrecarga en todas las sentencias | `sample_rate`, `log_timing = off` |
| Planes en el registro con datos sensibles en parámetros | Exposición | Controlar `log_parameter_max_length` y el acceso a los registros |
| Comparar planes con valores de parámetros distintos | Conclusiones erróneas | Mismos valores y tipo de plan |

---

## 9. Resumen conceptual

- `EXPLAIN ANALYZE` **ejecuta** la sentencia con instrumentación por nodo. Su sobrecarga depende del coste de leer el reloj (`pg_test_timing`, `TIMING OFF`).
- Tiempos y filas son **promedios por bucle** e incluyen a los hijos. El total se obtiene multiplicando por `loops`. En la 18 las filas se muestran con decimales.
- Los **búferes** distinguen caché compartida, lecturas al SO, páginas ensuciadas, escrituras forzadas y temporales. `track_io_timing` añade el tiempo real de E/S.
- Cada nodo aporta datos propios (ordenación, lotes de *hash*, *bitmap* con pérdida, *Memoize*, trabajadores, particiones podadas). Las secciones finales muestran planificación, disparadores, JIT y serialización.
- Hay que controlar los **sesgos**: DML, caché, TOAST no leído, red, parámetros.
- **`auto_explain`** lleva la misma información a producción con umbrales y muestreo.

---

## Referencias y documentación oficial

- [PostgreSQL — Using EXPLAIN (EXPLAIN ANALYZE, Caveats)](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — EXPLAIN (opciones `BUFFERS`, `WAL`, `TIMING`, `SERIALIZE`, `MEMORY`, `GENERIC_PLAN`)](https://www.postgresql.org/docs/current/sql-explain.html)
- [PostgreSQL — pg_test_timing](https://www.postgresql.org/docs/current/pgtesttiming.html)
- [PostgreSQL — auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)
- [PostgreSQL — Run-time Statistics: `track_io_timing`](https://www.postgresql.org/docs/current/runtime-config-statistics.html)
- [PostgreSQL — JIT: When to JIT?](https://www.postgresql.org/docs/current/jit-decision.html)
- [PostgreSQL 18 — Release Notes (cambios en la salida de `EXPLAIN`)](https://www.postgresql.org/docs/18/release-18.html)

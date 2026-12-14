# `VACUUM` por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** las fases de `VACUUM` vistas desde la administración, sus optimizaciones, opciones, control de coste y lectura de `VACUUM VERBOSE` se estudiaron en [S17D4](S17D4_VACUUM.md); las situaciones a escala, en [S24D3](S24D3_VACUUM_AVANZADO.md); las tuplas, la poda y el mapa de visibilidad, en [S28D2](S28D2_TUPLAS.md) y [S28D3](S28D3_VISIBILITY_MAP.md). Este documento recorre la implementación de `VACUUM` (`vacuumlazy.c`, `vacuum.c`, `pruneheap.c`): el **cálculo de los límites** al inicio (`OldestXmin`, límites de congelamiento y de MultiXact, decisión de agresividad); el **recorrido del *heap*** (lectura en flujo, decisión de omitir páginas, bloqueo de limpieza y su alternativa sin él); la **poda y congelamiento** de cada página y su registro en el WAL; el **almacén de identificadores muertos**; la **limpieza de índices** a través de la interfaz de cada método de acceso (en especial el borrado de páginas de B-tree en dos fases y su reciclado); la **segunda pasada** del *heap*; la **actualización** de mapas y estadísticas; el **truncado** y su bloqueo; los **puntos de espera** del control de coste; la limpieza **paralela** de índices; y la implementación de **`VACUUM FULL`**. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Desde fuera, `VACUUM` "limpia filas muertas". Por dentro es un algoritmo cuidadosamente diseñado para hacer ese trabajo **sin bloquear** las lecturas ni las escrituras, **sin leer** lo que no hace falta y **sin perder** la seguridad ante caídas. Comprender sus pasos internos permite explicar comportamientos concretos:

- por qué un `VACUUM` puede terminar sin eliminar casi nada;
- por qué recorre todos los índices aunque solo haya unas pocas filas muertas (o por qué a veces no lo hace);
- por qué las páginas vacías de un índice no se reutilizan inmediatamente;
- por qué el truncado final a veces no ocurre;
- por qué `VACUUM` genera tanto WAL en ciertas tablas;
- por qué `VACUUM FULL` necesita el doble de espacio.

---

## 2. Fundamentos y conceptos

### 2.1. Inicio: cálculo de los límites (`vacuum_get_cutoffs`)

| Límite | Cálculo | Uso |
| --- | --- | --- |
| **`OldestXmin`** | El horizonte de limpieza para esta tabla (según su tipo: datos, catálogo, compartida) ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 2.5) | Las tuplas borradas por transacciones anteriores son **eliminables**; las creadas antes son **visibles para todos** |
| **`FreezeLimit`** | `OldestXmin − vacuum_freeze_min_age` (acotado) | Los `xmin` anteriores **deben** congelarse |
| `MultiXactCutoff` | Análogo con `vacuum_multixact_freeze_min_age` | Los MultiXact anteriores deben eliminarse o sustituirse |
| **¿Agresivo?** | `age(relfrozenxid) > vacuum_freeze_table_age` o `mxid_age(relminmxid) > vacuum_multixact_freeze_table_age` (o `FREEZE`, `DISABLE_PAGE_SKIPPING`) | Recorrer todas las páginas no *all-frozen* para poder avanzar `relfrozenxid` |
| Modo de emergencia | Edad por encima de `vacuum_failsafe_age` (se comprueba también durante la ejecución) | Sin coste, sin índices, solo congelar |

`OldestXmin` se fija **al inicio**: lo que muera durante el `VACUUM` no se eliminará en esta ejecución.

### 2.2. Recorrido del *heap* (primera pasada)

| Paso | Detalle |
| --- | --- |
| Siguiente bloque | Consultar el mapa de visibilidad: omitir rangos de ≥ 32 páginas *all-visible* (normal) o *all-frozen* (agresivo) ([S28D3](S28D3_VISIBILITY_MAP.md), sección 3.2) |
| Lectura | Con la estrategia de anillo `VACUUM` ([S27D2](S27D2_SHARED_BUFFERS.md)); en la 17, mediante **lecturas en flujo** que combinan y anticipan las lecturas |
| **Bloqueo de limpieza** | Intentar el bloqueo de limpieza (exclusivo y sin otros *pins*) sin esperar (`ConditionalLockBufferForCleanup`) |
| Si no se obtiene | Un `VACUUM` normal procesa la página de forma **reducida** con un bloqueo compartido (`lazy_scan_noprune`): cuenta tuplas, recoge punteros ya muertos, pero no poda; solo un `VACUUM` agresivo que **necesita** congelar esa página espera el bloqueo (`BufferPin`) |
| Poda y congelamiento | `heap_page_prune_and_freeze` (§2.3) |
| Identificadores muertos | Los punteros `LP_DEAD` resultantes se añaden al **almacén de TID** |
| Si el almacén se llena | Pausar el recorrido, hacer una **pasada de índices** y una **segunda pasada** del *heap*, vaciar el almacén y continuar |
| Punto de espera | Cada página llama a `vacuum_delay_point()`: aquí actúa el **control de coste** |

### 2.3. Poda y congelamiento de una página

| Acción | Detalle |
| --- | --- |
| Poda de cadenas HOT | Las versiones muertas de cadenas HOT se eliminan; la raíz pasa a `LP_REDIRECT` hacia la versión viva o a `LP_DEAD` si toda la cadena está muerta ([S28D2](S28D2_TUPLAS.md), sección 2.4) |
| Tuplas no HOT muertas | Su puntero pasa a **`LP_DEAD`** (los índices aún apuntan a él: no puede pasar a `LP_UNUSED` hasta limpiar los índices) |
| Desfragmentación | Los datos de las tuplas vivas se compactan; el espacio libre queda contiguo |
| Congelamiento | Las tuplas cuyo `xmin` precede a `FreezeLimit` se congelan; desde la 16, si la página va a quedar *all-frozen* o ya se va a registrar su imagen completa, se congelan **todas** las elegibles (congelamiento oportunista) ([S30D4](S30D4_FREEZE.md)) |
| Mapa de visibilidad | Si todas las tuplas restantes son visibles para todos (y no quedan `LP_DEAD`), se marca *all-visible* (y *all-frozen* si procede) |
| **WAL** | Un registro de poda/congelamiento por página (en la 17, unificados en un único registro `PRUNE_VACUUM_SCAN`), con imagen completa si es la primera modificación tras el *checkpoint* |

### 2.4. Almacén de identificadores muertos

| Versión | Estructura | Límite |
| --- | --- | --- |
| Hasta la 16 | *Array* ordenado de TID de 6 bytes | `maintenance_work_mem`/`autovacuum_work_mem`, máximo 1 GB (~178 millones de TID) |
| **17+** | **TidStore** (árbol *radix* adaptativo): almacena por bloque un mapa de bits de desplazamientos | Mucho más compacto; ya no tiene el tope de 1 GB |
| Consulta | Las funciones de limpieza de índices preguntan, para cada entrada, "¿está este TID en el almacén?" (`lazy_tid_reaped`): búsqueda binaria (≤ 16) o consulta en el árbol (17+) |

---

## 3. Arquitectura y componentes

### 3.1. Limpieza de índices

| Paso | Interfaz del método de acceso | Detalle |
| --- | --- | --- |
| **`ambulkdelete`** | Recorre el índice completo y elimina las entradas cuyo TID está en el almacén | Para B-tree: recorrido **físico** de todas las páginas (no en orden lógico), eliminando entradas y marcando páginas vacías |
| **`amvacuumcleanup`** | Limpieza final y estadísticas | Se llama una vez al final, aunque no haya habido `ambulkdelete` (puede omitir el recorrido si no hay nada que hacer) |
| Omisión | `INDEX_CLEANUP AUTO`: si las páginas con `LP_DEAD` son menos de ~2 % de la tabla y sus TID caben de sobra en memoria, se **omite** la limpieza de índices en esta ejecución ([S17D4](S17D4_VACUUM.md), sección 2.3) |
| **Paralelo** | `VACUUM (PARALLEL n)`: el líder reparte los índices entre trabajadores (cada índice lo procesa uno); el almacén de TID se comparte en memoria dinámica; los índices pequeños (menores que `min_parallel_index_scan_size`) los procesa el líder |

### 3.2. Borrado de páginas de B-tree

| Fase | Detalle |
| --- | --- |
| Página vacía | Tras eliminar todas sus entradas |
| **Marcado como semi-borrada** (*half-dead*) | Se desconecta de su padre |
| **Borrado** | Se desconecta de sus hermanas; se marca **borrada** con el **XID de seguridad** (el siguiente XID en ese momento) |
| **Reciclado** | Solo cuando ninguna transacción que pudiera estar recorriendo el índice "en vuelo" puede llegar a ella (cuando el XID de seguridad es anterior al horizonte): entonces se anota en el **FSM del índice** y puede reutilizarse |
| Consecuencia | Las páginas borradas en un `VACUUM` normalmente se reciclan en un `VACUUM` **posterior**; un horizonte retenido retrasa el reciclado |
| Estadística | `VACUUM VERBOSE`: `index "x": pages: N in total, M newly deleted, D currently deleted, R reusable` |

### 3.3. Segunda pasada del *heap*

| Paso | Detalle |
| --- | --- |
| Recorrer solo las páginas con TID en el almacén | No toda la tabla |
| Pasar `LP_DEAD` → **`LP_UNUSED`** | Ya ningún índice apunta a ellos |
| Truncar el array de punteros al final de la página si quedan libres | — |
| Mapa de visibilidad | Si la página ya no tiene `LP_DEAD` y todo es visible para todos, marcarla |
| FSM | Registrar el espacio libre de la página |
| WAL | Registro `VACUUM` por página |

### 3.4. Final

| Paso | Detalle |
| --- | --- |
| `amvacuumcleanup` de cada índice | Estadísticas y reciclado |
| **Truncado** (§4.1) | Si hay suficientes páginas vacías al final |
| FSM | `FreeSpaceMapVacuum`: actualizar los niveles superiores del árbol del FSM |
| **Estadísticas** | `pg_class.relpages`, `reltuples` (estimado combinando las páginas recorridas con la estimación previa para las omitidas), `relallvisible` (y `relallfrozen` en la 18) |
| **`relfrozenxid`/`relminmxid`** | Se avanzan si se recorrieron todas las páginas no *all-frozen* (§[S30D4](S30D4_FREEZE.md)) |
| `datfrozenxid` | Recalculado para la base (`vac_update_datfrozenxid`) |
| Estadísticas acumuladas | `n_dead_tup`, `last_(auto)vacuum`, contadores; registro con `log_autovacuum_min_duration` |

---

## 4. Funcionamiento interno

### 4.1. El truncado y su bloqueo

| Paso | Detalle |
| --- | --- |
| Condición | Las páginas vacías al final superan un mínimo (≥ 1 000 páginas o 1/16 de la tabla) |
| Bloqueo | Intentar **`ACCESS EXCLUSIVE`** sin esperar, reintentando durante un tiempo breve (unos 5 s); si no lo consigue, **renuncia** al truncado |
| Mientras lo tiene | Recorre hacia atrás desde el final comprobando que las páginas siguen vacías; si detecta que otro proceso espera un bloqueo sobre la tabla, **suspende** el recorrido y trunca lo verificado hasta entonces |
| Truncar | `smgrtruncate` + WAL; las réplicas reproducen el bloqueo (`confl_lock`) |
| Desactivar | Parámetro de almacenamiento `vacuum_truncate = false` u opción `TRUNCATE OFF` ([S24D3](S24D3_VACUUM_AVANZADO.md), sección 2.3) |

En tablas con mucha actividad, el truncado raramente consigue el bloqueo: el espacio final se reutiliza en lugar de devolverse.

### 4.2. Control de coste en los puntos de espera

| Elemento | Detalle |
| --- | --- |
| Contabilidad | Cada acceso a búfer suma coste: acierto (`vacuum_cost_page_hit` = 1), lectura (`vacuum_cost_page_miss` = 2), página ensuciada (`vacuum_cost_page_dirty` = 20) |
| Punto de espera | `vacuum_delay_point()` (por página del *heap*, en los recorridos de índices): si el coste acumulado supera `vacuum_cost_limit`, **duerme** `vacuum_cost_delay` |
| Autovacuum | Límite y espera propios (`autovacuum_vacuum_cost_*`), **repartidos** entre los trabajadores activos ([S30D2](S30D2_AUTOVACUUM.md)) |
| Recarga dinámica | Desde la 16, autovacuum aplica los cambios de los parámetros de coste durante la ejecución |
| Modo de emergencia | Desactiva el control de coste |
| Medición (18) | `track_cost_delay_timing` y tiempo de espera en `pg_stat_progress_vacuum` (`delay_time`) |

### 4.3. `VACUUM FULL` por dentro

| Paso | Detalle |
| --- | --- |
| Bloqueo | `ACCESS EXCLUSIVE` sobre la tabla durante **toda** la operación |
| Reescritura | Crea un **nuevo archivo** (`relfilenode` nuevo) y copia las tuplas visibles (comparte la implementación con `CLUSTER`, `cluster.c`), congelándolas si procede |
| Índices | Se **reconstruyen** todos desde cero |
| Intercambio | Se cambia el `relfilenode` en el catálogo; el archivo antiguo se elimina al confirmar |
| Espacio | Tabla nueva + índices nuevos coexistiendo con los antiguos: hasta el **doble** |
| WAL | Toda la tabla y los índices (con `wal_level` ≥ `replica`) |
| Estadísticas | Se reinician algunos contadores; `relfrozenxid` avanza |

---

## 5. Conceptos técnicos importantes

### 5.1. Lo que cada fase revela en `pg_stat_progress_vacuum`

| Fase (`phase`) | Significado | Columnas útiles |
| --- | --- | --- |
| `initializing` | Cálculo de límites, apertura de índices | — |
| **`scanning heap`** | Primera pasada | `heap_blks_scanned` / `heap_blks_total`, `num_dead_item_ids` (17+; antes `num_dead_tuples`), `dead_tuple_bytes`/`max_dead_tuple_bytes` (17+) |
| **`vacuuming indexes`** | Limpieza de índices | `index_vacuum_count` (pasadas), `indexes_total`/`indexes_processed` (17+) |
| `vacuuming heap` | Segunda pasada | `heap_blks_vacuumed` |
| `cleaning up indexes` | `amvacuumcleanup` | `indexes_processed` |
| `truncating heap` | Truncado | — |
| `performing final cleanup` | FSM, estadísticas, `datfrozenxid` | — |
| (18) `delay_time` | Tiempo dormido por el control de coste | — |

### 5.2. `VACUUM` frente a la limpieza de Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Qué limpia | Versiones muertas en el *heap* y entradas de índice | Nada equivalente: el *undo* caduca; la limpieza de bloques es diferida y automática |
| Índices | Recorrido completo de cada índice por pasada | Las entradas se eliminan en el momento del borrado (con *undo*) |
| Bloqueos | `SHARE UPDATE EXCLUSIVE` + breves de limpieza por página + `ACCESS EXCLUSIVE` opcional para truncar | — |
| Reescritura completa | `VACUUM FULL` / `CLUSTER` | `ALTER TABLE ... MOVE` / `SHRINK` ([S25D2](S25D2_SEGMENTOS.md)) |

---

## 6. Ejemplos ilustrativos

### 6.1. Progreso de un `VACUUM` y su fase (17+)

```sql
SELECT pid, relid::regclass AS tabla, phase,
       ROUND(100.0 * heap_blks_scanned / NULLIF(heap_blks_total, 0), 1) AS pct_recorrido,
       heap_blks_vacuumed, index_vacuum_count,
       indexes_processed || '/' || indexes_total AS indices,
       num_dead_item_ids, pg_size_pretty(dead_tuple_bytes) AS tid_en_memoria,
       pg_size_pretty(max_dead_tuple_bytes) AS tid_maximo
FROM   pg_stat_progress_vacuum;
```

### 6.2. `VACUUM VERBOSE` comentado

```text
INFO:  vacuuming "erp.app.pedidos"
INFO:  finished vacuuming "erp.app.pedidos": index scans: 1
pages: 0 removed, 812331 remain, 204112 scanned (25.13% of total)          ← 75 % omitido por el mapa
tuples: 2410221 removed, 31203112 remain, 8120 are dead but not yet removable
removable cutoff: 88123004, which was 412 XIDs old when operation ended    ← horizonte reciente: bien
new relfrozenxid: 87011220, which is 1102331 XIDs ahead of previous value  ← avanzó (no agresivo pero completo)
frozen: 31022 pages from table (3.82% of total) had 1830221 tuples frozen
index scan needed: 160221 pages from table (19.72% of total) had 2410221 dead item identifiers removed
index "pedidos_pkey": pages: 120331 in total, 1022 newly deleted, 3110 currently deleted, 2088 reusable
avg read rate: 98.211 MB/s, avg write rate: 41.022 MB/s
buffer usage: 410331 hits, 201220 misses, 160022 dirtied
WAL usage: 412033 records, 98011 full page images, 612331022 bytes
system usage: CPU: user: 18.12 s, system: 4.01 s, elapsed: 52.33 s
```

### 6.3. Páginas de índice borradas pero no recicladas

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT deleted_pages, empty_pages, leaf_pages, avg_leaf_density FROM pgstatindex('app.pedidos_pkey');
```

Muchas `deleted_pages` que no pasan a reutilizables entre vacíos sucesivos indican un horizonte retenido (el XID de seguridad no es todavía anterior al horizonte).

### 6.4. Truncado que no ocurre

```sql
SELECT relpages, pg_relation_size('app.cola') / 8192 AS paginas_archivo FROM pg_class WHERE oid = 'app.cola'::regclass;
VACUUM (VERBOSE) app.cola;
-- "pages: 0 removed" pese a tener el final vacío: el bloqueo ACCESS EXCLUSIVE no se obtuvo por la actividad continua
```

### 6.5. Limpieza paralela de índices

```sql
SET max_parallel_maintenance_workers = 4;
VACUUM (VERBOSE, PARALLEL 4) app.movimientos;
-- INFO:  launched 4 parallel vacuum workers for index vacuuming (planned: 4)
```

---

## 7. Enfoque profesional DBA

- **Conocer los límites** que `VACUUM` calcula al inicio y por qué determinan qué elimina y qué congela.
- **Interpretar el recorrido**: omisión de páginas, bloqueo de limpieza condicional, procesamiento reducido de páginas fijadas.
- **Entender la limpieza de índices** (recorridos completos, omisión cuando hay poco que limpiar, paralelismo) y el **reciclado diferido** de las páginas de B-tree.
- **Relacionar las fases** con `pg_stat_progress_vacuum` y con cada línea de `VACUUM VERBOSE`.
- **Saber por qué el truncado** puede no ocurrir y cuándo desactivarlo.
- **Conocer el coste real** de `VACUUM FULL` (bloqueo total, doble espacio, WAL) y preferir alternativas en línea.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Páginas fijadas por cursores largos | Páginas no podadas en vacíos normales; esperas en agresivos | Cursores cortos |
| Muchas pasadas de índices (≤ 16) | Vacíos muy largos | Memoria; actualizar a 17 |
| Muchos índices grandes | Cada pasada los recorre todos | Eliminar índices sin uso |
| Horizonte retenido | Ni elimina tuplas ni recicla páginas de índice | Despejar el horizonte |
| Truncado con réplicas consultadas | Conflictos `confl_lock` | `vacuum_truncate = false` |
| `VACUUM FULL` sin espacio | Fallo a mitad (sin daño, pero tiempo perdido) | Espacio para el doble |
| `VACUUM` con coste muy restrictivo en tablas grandes | Nunca termina antes de que vuelva a hacer falta | Ajustar coste por tabla |

---

## 9. Resumen conceptual

- `VACUUM` calcula al inicio **`OldestXmin`**, los límites de **congelamiento** y de **MultiXact** y si debe ser **agresivo**.
- En la **primera pasada** recorre el *heap* (omitiendo páginas según el mapa de visibilidad, con lecturas en flujo en la 17), intenta el **bloqueo de limpieza** sin esperar y, en cada página, **poda**, **congela**, marca el **mapa de visibilidad** y acumula los punteros **`LP_DEAD`** en el **almacén de TID** (árbol *radix* desde la 17).
- La **limpieza de índices** recorre cada índice completo con `ambulkdelete` (o se omite si hay poco que limpiar, o se paraleliza); las páginas de B-tree se **borran en dos fases** y se **reciclan** en vacíos posteriores.
- La **segunda pasada** convierte `LP_DEAD` en `LP_UNUSED` y actualiza mapas; al final se **trunca** (si obtiene un bloqueo exclusivo breve), se actualizan **estadísticas**, `relfrozenxid` y `datfrozenxid`.
- El **control de coste** actúa en puntos de espera por página; **`VACUUM FULL`** reescribe la tabla y sus índices con un bloqueo total y el doble de espacio.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- [PostgreSQL 17 — VACUUM](https://www.postgresql.org/docs/17/sql-vacuum.html)
- [PostgreSQL 17 — Progress Reporting: VACUUM](https://www.postgresql.org/docs/17/progress-reporting.html#VACUUM-PROGRESS-REPORTING)
- [PostgreSQL 17 — Index Access Method Interface (`ambulkdelete`, `amvacuumcleanup`)](https://www.postgresql.org/docs/17/index-functions.html)
- [PostgreSQL — código fuente: `src/backend/access/heap/vacuumlazy.c`, `pruneheap.c`, `src/backend/access/nbtree/README` (borrado de páginas)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/access)

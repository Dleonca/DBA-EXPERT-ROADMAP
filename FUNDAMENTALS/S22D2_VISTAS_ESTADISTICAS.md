# Vistas de estadísticas acumuladas en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las estadísticas **del optimizador** (`pg_statistic`, `pg_stats`, `ANALYZE`) se estudiaron en [S13D2](S13D2_ESTADISTICAS.md) y son algo distinto: describen los **datos**. Este documento estudia el **sistema de estadísticas acumuladas** (*cumulative statistics system*), que describe la **actividad** del servidor: su arquitectura (memoria compartida desde PostgreSQL 15, persistencia, `stats_fetch_consistency`); los parámetros `track_*`; las vistas por **base de datos** (`pg_stat_database`), por **tabla** e **índice** (`pg_stat_*_tables`, `pg_stat_*_indexes`, `pg_statio_*`), por **función**; las vistas de **E/S** (`pg_stat_io`), **WAL** (`pg_stat_wal`), ***checkpointer*** y ***background writer***, **archivador**, **SLRU**, **replicación** y **suscripciones**; las vistas de **progreso** (`pg_stat_progress_*`); la extensión **`pg_stat_statements`**; los **reinicios** de contadores; y cómo convertir contadores acumulados en **métricas** útiles. La actividad de las sesiones (`pg_stat_activity`) se estudia en [S22D3](S22D3_SESIONES.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL cuenta continuamente lo que ocurre: cuántas filas se leen e insertan en cada tabla, cuántas veces se usa cada índice, cuántos bloques se leen de la caché o del disco, cuántos *checkpoints* se producen, cuánto WAL se genera, cuántas transacciones se confirman o revierten, cuántas veces se ha ejecutado cada consulta y cuánto tiempo ha tardado. Estos **contadores acumulados** se exponen mediante las vistas **`pg_stat_*`** y **`pg_statio_*`**.

Para el DBA son la base de:

- el **monitoreo** (tasas de transacciones, aciertos de caché, generación de WAL, *checkpoints*);
- el **diagnóstico** de rendimiento (consultas más costosas, tablas con recorridos secuenciales masivos);
- el **mantenimiento** (tablas con filas muertas, índices no usados, actividad de autovacuum);
- la **planificación de capacidad** (crecimiento de la actividad).

Una característica esencial: los valores son **acumulados desde el último reinicio** de los contadores. Un valor aislado dice poco; lo útil son las **diferencias entre dos instantes** (tasas) y las **proporciones**.

---

## 2. Fundamentos y conceptos

### 2.1. Arquitectura

| Aspecto | PostgreSQL 15+ | Antes de 15 |
| --- | --- | --- |
| Almacenamiento | **Memoria compartida** | Proceso *stats collector* que recibía mensajes UDP |
| Actualización | Cada proceso acumula localmente y **vuelca** a la memoria compartida periódicamente (como mucho cada segundo aproximadamente, y al terminar la transacción en algunos casos) | Envío de mensajes; posibles pérdidas bajo carga |
| Persistencia | Se guardan en `pg_stat/` en una **parada limpia** y se cargan al arrancar | Similar (`pg_stat_tmp`) |
| Tras una caída o una recuperación | **Se pierden** (se reinician a cero) | Igual |
| En una réplica | Contadores propios de la réplica (actividad de lectura); muchas vistas de tablas reflejan solo su actividad local | — |

Consecuencia importante: tras una caída, autovacuum pierde la información de filas muertas e inserciones (`n_dead_tup`, `n_mod_since_analyze`) hasta que se acumula de nuevo, lo que puede retrasar su trabajo.

### 2.2. Coherencia de las lecturas

| `stats_fetch_consistency` (15+) | Comportamiento |
| --- | --- |
| `none` | Cada acceso lee el valor actual (más eficiente; valores de distintos instantes) |
| **`cache`** (por defecto) | Los valores de un objeto se cachean durante la transacción |
| `snapshot` | Instantánea de **todas** las estadísticas al primer acceso dentro de la transacción (coherente, más costosa) |

Dentro de una transacción, los contadores no avanzan (con `cache`/`snapshot`): para medir diferencias se toman dos lecturas en **transacciones distintas** (o `pg_stat_clear_snapshot()`).

### 2.3. Parámetros `track_*`

| Parámetro | Efecto | Por defecto |
| --- | --- | --- |
| `track_activities` | Información de la sentencia en curso en `pg_stat_activity` | `on` |
| **`track_counts`** | Contadores de tablas e índices (**necesario para autovacuum**) | `on` |
| **`track_io_timing`** | **Tiempos** de lectura y escritura de bloques (en `pg_stat_database`, `pg_stat_io`, `pg_stat_statements`, `EXPLAIN (ANALYZE, BUFFERS)`) | `off` (conviene activarlo tras comprobar el coste del reloj con `pg_test_timing`) |
| `track_wal_io_timing` | Tiempos de escritura y sincronización del WAL | `off` |
| `track_functions` | Estadísticas de funciones (`none`, `pl`, `all`) | `none` |
| `track_activity_query_size` | Longitud máxima del texto de consulta guardado | 1024 bytes |
| `track_cost_delay_timing` (18) | Tiempo de espera por el control de coste de *vacuum* | `off` (confirmar en la versión) |

### 2.4. Vistas por base de datos: `pg_stat_database`

| Columnas | Significado |
| --- | --- |
| `numbackends` | Conexiones actuales |
| `xact_commit`, `xact_rollback` | Transacciones confirmadas y revertidas |
| `blks_read`, `blks_hit` | Bloques leídos fuera de `shared_buffers` y encontrados en ellos |
| `tup_returned`, `tup_fetched`, `tup_inserted`, `tup_updated`, `tup_deleted` | Filas procesadas |
| `conflicts` | Consultas canceladas en réplicas por conflictos con la recuperación |
| **`temp_files`, `temp_bytes`** | Archivos temporales (señal de `work_mem` insuficiente) ([S15D2](S15D2_MEMORIA.md)) |
| **`deadlocks`** | Deadlocks |
| `checksum_failures` | Fallos de suma de verificación |
| `blk_read_time`, `blk_write_time` | Tiempos de E/S (con `track_io_timing`) |
| `session_time`, `active_time`, `idle_in_transaction_time`, `sessions`, `sessions_abandoned`, `sessions_fatal`, `sessions_killed` (14+) | Estadísticas de sesiones |
| `stats_reset` | Último reinicio |

`pg_stat_database_conflicts` desglosa los conflictos de las réplicas por causa.

### 2.5. Vistas por tabla e índice

| Vista | Contenido principal |
| --- | --- |
| **`pg_stat_user_tables`** (y `_all_`, `_sys_`) | `seq_scan`, `seq_tup_read`, `idx_scan`, `idx_tup_fetch`, `n_tup_ins/upd/del`, **`n_tup_hot_upd`**, `n_tup_newpage_upd` (16+), **`n_live_tup`**, **`n_dead_tup`**, `n_mod_since_analyze`, `n_ins_since_vacuum`, **`last_vacuum`/`last_autovacuum`/`last_analyze`/`last_autoanalyze`** y sus contadores, `last_seq_scan`, `last_idx_scan` (16+); en 18, tiempos totales de *vacuum* y *analyze* |
| **`pg_stat_user_indexes`** | `idx_scan` (veces usado), `idx_tup_read`, `idx_tup_fetch`, `last_idx_scan` (16+) |
| `pg_statio_user_tables` | Bloques de la tabla, sus índices, TOAST: `heap_blks_read/hit`, `idx_blks_read/hit`, `toast_blks_read/hit` |
| `pg_statio_user_indexes`, `pg_statio_user_sequences` | Bloques por índice y secuencia |
| `pg_stat_user_functions` | Llamadas, tiempo total y propio por función (con `track_functions`) |
| `pg_stat_xact_*` | Lo mismo, solo de la transacción actual |

### 2.6. Vistas de E/S, WAL y procesos auxiliares

| Vista | Contenido | Versión |
| --- | --- | --- |
| **`pg_stat_io`** | E/S por **tipo de proceso** (cliente, autovacuum, *checkpointer*, *bgwriter*...), **objeto** (relación, relación temporal; WAL en 18) y **contexto** (normal, *vacuum*, *bulkread*, *bulkwrite*): lecturas, escrituras, extensiones, *hits*, desalojos, reutilizaciones, *fsyncs* y tiempos; en 18, también bytes | 16+ |
| **`pg_stat_wal`** | Registros de WAL, **FPI** (imágenes de página completa), bytes generados, `wal_buffers_full`; escrituras y sincronizaciones (que en 18 pasan a `pg_stat_io`) | 14+ |
| **`pg_stat_checkpointer`** | *Checkpoints* programados (`num_timed`) y solicitados (`num_requested`), puntos de reinicio en réplicas, tiempos de escritura y sincronización, búferes escritos | 17+ (antes en `pg_stat_bgwriter`) |
| `pg_stat_bgwriter` | Búferes limpiados por el *background writer*, `maxwritten_clean`, `buffers_alloc` | — |
| **`pg_stat_archiver`** | Segmentos archivados, **fallos**, último archivado y último fallo | 9.4+ |
| `pg_stat_slru` | Actividad de las cachés SLRU (estado de transacciones, subtransacciones, *multixacts*...) | 13+ |
| `pg_stat_replication`, `pg_stat_wal_receiver`, `pg_stat_replication_slots` | Replicación (semanas posteriores) | — |
| `pg_stat_subscription`, `pg_stat_subscription_stats` | Replicación lógica | — |
| `pg_stat_recovery_prefetch` | Precarga de bloques en la recuperación | 15+ |

### 2.7. Vistas de progreso

| Vista | Operación |
| --- | --- |
| `pg_stat_progress_vacuum` | `VACUUM` y autovacuum: fase, bloques recorridos y limpiados, índices ([S17D4](S17D4_VACUUM.md)) |
| `pg_stat_progress_analyze` | `ANALYZE` |
| `pg_stat_progress_create_index` | `CREATE INDEX`, `REINDEX` (incluido `CONCURRENTLY`) |
| `pg_stat_progress_cluster` | `CLUSTER`, `VACUUM FULL` |
| `pg_stat_progress_copy` | `COPY` |
| `pg_stat_progress_basebackup` | Copias base |

### 2.8. `pg_stat_statements`

| Aspecto | Detalle |
| --- | --- |
| Qué es | Extensión incluida en la distribución (*contrib*) que acumula estadísticas **por consulta normalizada** (constantes sustituidas por parámetros) |
| Instalación | `shared_preload_libraries = 'pg_stat_statements'` (requiere reinicio) y `CREATE EXTENSION pg_stat_statements` |
| Identificación | `queryid` (también visible en `pg_stat_activity.query_id` y en los registros con `compute_query_id`) |
| Métricas | `calls`, `total_exec_time`, `mean_exec_time`, `stddev_exec_time`, `rows`, `shared_blks_hit/read/dirtied/written`, `temp_blks_*`, tiempos de E/S, `wal_records`, `wal_fpi`, `wal_bytes`, tiempos de planificación (con `pg_stat_statements.track_planning`), JIT; en 17, `stats_since`, `minmax_stats_since`, mínimos y máximos reiniciables |
| Parámetros | `pg_stat_statements.max` (consultas distintas; por defecto 5 000), `.track` (`top`, `all`, `none`), `.track_utility`, `.save` |
| Desalojo | Cuando se supera `max`, se descartan las consultas menos ejecutadas: `pg_stat_statements_info.dealloc` indica cuántas veces ocurrió |

Es la herramienta principal para encontrar **qué consultas consumen** el tiempo y la E/S del servidor ([S13D1](S13D1_SQL_TUNING_BASICO.md)).

---

## 3. Arquitectura y componentes

### 3.1. Reinicio de contadores

| Función | Reinicia |
| --- | --- |
| `pg_stat_reset()` | Contadores de la base actual (tablas, índices, funciones, `pg_stat_database`) |
| `pg_stat_reset_shared('io' | 'wal' | 'bgwriter' | 'checkpointer' | 'archiver' | 'recovery_prefetch' | 'slru')` | Contadores globales (los valores admitidos dependen de la versión; en 18 sin argumento reinicia todos) |
| `pg_stat_reset_single_table_counters(oid)`, `pg_stat_reset_single_function_counters(oid)` | Un objeto |
| `pg_stat_reset_replication_slot`, `pg_stat_reset_subscription_stats` | Replicación |
| `pg_stat_statements_reset(userid, dbid, queryid, minmax_only)` | `pg_stat_statements` (total o parcial) |

**Precaución**: `pg_stat_reset()` también pone a cero `n_dead_tup` y `n_mod_since_analyze`, los contadores en los que se basa **autovacuum**: tras reiniciarlos, autovacuum puede tardar en volver a tratar tablas que lo necesitan. Es preferible calcular diferencias que reiniciar. La columna `stats_reset` indica desde cuándo se acumulan.

### 3.2. De contadores a métricas

| Métrica | Cálculo |
| --- | --- |
| Transacciones por segundo | Δ(`xact_commit` + `xact_rollback`) / Δt |
| Proporción de *rollback* | Δ`xact_rollback` / Δ(total) |
| Aciertos de caché | Δ`blks_hit` / Δ(`blks_hit` + `blks_read`) (con los matices de [S15D2](S15D2_MEMORIA.md), sección 5.2: `blks_read` incluye lecturas servidas por la caché del SO) |
| WAL por segundo | Δ`wal_bytes` / Δt |
| *Checkpoints* solicitados frente a programados | `num_requested` / (`num_timed` + `num_requested`): si es alto, `max_wal_size` es pequeño |
| Archivos temporales por hora | Δ`temp_files`, Δ`temp_bytes` |
| Proporción de actualizaciones HOT | `n_tup_hot_upd` / `n_tup_upd` por tabla |
| Filas muertas | `n_dead_tup` / (`n_live_tup` + `n_dead_tup`) |
| Consultas más costosas | Orden por `total_exec_time` en `pg_stat_statements`, comparando dos instantáneas |

Las herramientas de monitoreo (exportadores de Prometheus, Zabbix, pgwatch, PMM, servicios en la nube) automatizan la toma periódica de valores y el cálculo de las tasas.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de actualización

1. Un proceso servidor ejecuta sentencias y acumula los contadores en su memoria local (tablas tocadas, filas, bloques).
2. Al terminar la transacción (o periódicamente durante sesiones largas), vuelca las diferencias a la **memoria compartida** de estadísticas, con un intervalo mínimo para no generar contención.
3. Las lecturas de las vistas obtienen los valores de la memoria compartida (con la coherencia de `stats_fetch_consistency`).
4. En una parada limpia, el *checkpointer* escribe las estadísticas en `pg_stat/pgstat.stat`; al arrancar se cargan, salvo tras una recuperación.

Por eso una transacción muy larga puede no reflejar su actividad en las vistas hasta su final, y los contadores de una sesión no son visibles al instante desde otra.

### 4.2. Contadores que se reinician implícitamente

| Situación | Efecto |
| --- | --- |
| Caída de la instancia / `pg_ctl stop -m immediate` | Todas las estadísticas acumuladas a cero |
| Promoción de una réplica | Parte desde las estadísticas de la réplica |
| Actualización de versión con `pg_upgrade` | No se conservan las estadísticas acumuladas (sí las del optimizador en 18, confirmar) |
| `TRUNCATE`, reescritura de tabla | Algunos contadores de la tabla se mantienen, otros (`n_live_tup`) se ajustan |

---

## 5. Conceptos técnicos importantes

### 5.1. Usos administrativos típicos

| Pregunta | Vista y criterio |
| --- | --- |
| ¿Qué tablas se recorren secuencialmente con frecuencia? | `pg_stat_user_tables`: `seq_scan`, `seq_tup_read` altos en tablas grandes |
| ¿Qué índices no se usan? | `pg_stat_user_indexes.idx_scan = 0` desde hace tiempo (comprobando `stats_reset`, réplicas y procesos periódicos; excluyendo los de restricciones) |
| ¿Qué tablas necesitan *vacuum*? | `n_dead_tup`, `last_autovacuum` ([S17D5](S17D5_AUTOVACUUM.md)) |
| ¿Hay `work_mem` insuficiente? | `temp_files`/`temp_bytes` en `pg_stat_database` y por consulta en `pg_stat_statements` |
| ¿Los *checkpoints* son demasiado frecuentes? | `pg_stat_checkpointer` |
| ¿Falla el archivado? | `pg_stat_archiver.failed_count`, `last_failed_time` |
| ¿Qué procesos escriben los bloques? | `pg_stat_io`: escrituras de los procesos cliente frente a *checkpointer*/*bgwriter* |
| ¿Qué consultas consumen más? | `pg_stat_statements` |

### 5.2. Estadísticas acumuladas frente a las de Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Contadores globales | `pg_stat_database`, `pg_stat_io`, `pg_stat_wal` | `V$SYSSTAT`, `V$SYSTEM_EVENT`, `V$IOSTAT_*` |
| Por segmento | `pg_stat_user_tables/indexes` | `V$SEGMENT_STATISTICS` |
| Por consulta | `pg_stat_statements` (extensión) | `V$SQL`, `V$SQLSTATS` (nativas) |
| Historial | No nativo (herramientas externas) | **AWR** (con licencia) / Statspack (Semana 23) |
| Muestreo de sesiones activas | No nativo (extensiones como `pg_wait_sampling`) | **ASH** (con licencia) |
| Eventos de espera acumulados | No (solo instantáneos en `pg_stat_activity`) | `V$SYSTEM_EVENT`, `V$SESSION_EVENT` |

---

## 6. Ejemplos ilustrativos

### 6.1. Resumen por base de datos

```sql
SELECT datname, numbackends AS conexiones,
       xact_commit, xact_rollback,
       ROUND(100.0 * blks_hit / NULLIF(blks_hit + blks_read, 0), 2) AS pct_cache,
       temp_files, pg_size_pretty(temp_bytes) AS temp, deadlocks, conflicts, stats_reset
FROM   pg_stat_database
WHERE  datname IS NOT NULL
ORDER  BY xact_commit DESC;
```

### 6.2. Tasa de transacciones entre dos instantes

```sql
CREATE TEMP TABLE muestra AS
SELECT now() AS t, SUM(xact_commit + xact_rollback) AS tx, SUM(tup_inserted + tup_updated + tup_deleted) AS dml
FROM pg_stat_database;
-- ... esperar 60 s (otra transacción) ...
SELECT ROUND((d.tx - m.tx) / EXTRACT(EPOCH FROM now() - m.t)) AS tps,
       ROUND((d.dml - m.dml) / EXTRACT(EPOCH FROM now() - m.t)) AS filas_modificadas_s
FROM   muestra m,
       (SELECT SUM(xact_commit + xact_rollback) AS tx, SUM(tup_inserted + tup_updated + tup_deleted) AS dml
        FROM pg_stat_database) d;
```

### 6.3. Tablas con más recorridos secuenciales

```sql
SELECT relid::regclass AS tabla, seq_scan, seq_tup_read,
       ROUND(seq_tup_read::numeric / NULLIF(seq_scan, 0)) AS filas_por_recorrido,
       idx_scan, pg_size_pretty(pg_relation_size(relid)) AS tamano
FROM   pg_stat_user_tables
WHERE  pg_relation_size(relid) > 100 * 1024 * 1024
ORDER  BY seq_tup_read DESC LIMIT 15;
```

### 6.4. Índices no usados

```sql
SELECT s.indexrelid::regclass AS indice, s.relid::regclass AS tabla, s.idx_scan, s.last_idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS tamano
FROM   pg_stat_user_indexes s JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE  s.idx_scan = 0
AND    NOT i.indisunique AND NOT i.indisprimary
ORDER  BY pg_relation_size(s.indexrelid) DESC;
```

Antes de eliminar un índice: comprobar el uso en **todas las réplicas** (sus contadores son independientes), la fecha de `stats_reset` y los procesos poco frecuentes (cierres mensuales, anuales).

### 6.5. *Checkpoints* (17+)

```sql
SELECT num_timed, num_requested,
       ROUND(100.0 * num_requested / NULLIF(num_timed + num_requested, 0), 1) AS pct_solicitados,
       buffers_written, write_time, sync_time, stats_reset
FROM   pg_stat_checkpointer;
```

### 6.6. E/S por tipo de proceso (16+)

```sql
SELECT backend_type, object, context, reads, writes, extends, hits, evictions, fsyncs
FROM   pg_stat_io
WHERE  (reads + writes + extends) > 0
ORDER  BY writes DESC NULLS LAST;
```

Muchas escrituras de `client backend` en contexto `normal` indican que las sesiones escriben ellas mismas bloques sucios para obtener búferes libres: `shared_buffers` o el *background writer* pueden necesitar ajuste.

### 6.7. Consultas más costosas

```sql
SELECT queryid, calls,
       ROUND(total_exec_time::numeric / 1000, 1)      AS total_s,
       ROUND(mean_exec_time::numeric, 2)              AS media_ms,
       rows, shared_blks_read, temp_blks_written,
       pg_size_pretty(wal_bytes)                      AS wal,
       LEFT(regexp_replace(query, '\s+', ' ', 'g'), 80) AS consulta
FROM   pg_stat_statements
ORDER  BY total_exec_time DESC LIMIT 10;
```

### 6.8. Progreso de un `CREATE INDEX CONCURRENTLY`

```sql
SELECT pid, relid::regclass AS tabla, index_relid::regclass AS indice, phase,
       blocks_done, blocks_total,
       ROUND(100.0 * blocks_done / NULLIF(blocks_total, 0), 1) AS pct
FROM   pg_stat_progress_create_index;
```

### 6.9. Estado del archivado

```sql
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM   pg_stat_archiver;
```

---

## 7. Enfoque profesional DBA

- **Entender la naturaleza acumulada** de los contadores: trabajar con diferencias y tasas, y conocer cuándo se reinician (caídas, `pg_stat_reset`).
- **Activar lo necesario**: `track_io_timing` (tras medir el coste), `pg_stat_statements` en todos los servidores, `track_functions` si se usa mucho PL/pgSQL.
- **No reiniciar contadores** a la ligera, por su efecto sobre autovacuum.
- **Integrar las vistas en el monitoreo** (tasas, *checkpoints*, archivado, temporales, deadlocks, aciertos de caché, WAL) con almacenamiento histórico externo.
- **Usar las vistas en el mantenimiento**: índices no usados, recorridos secuenciales, filas muertas, actividad de autovacuum.
- **Seguir las operaciones largas** con las vistas de progreso.
- **Revisar los cambios de las vistas** en cada versión mayor (por ejemplo, `pg_stat_checkpointer` en 17, columnas de `pg_stat_wal` y `pg_stat_io` en 18).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Interpretar valores acumulados como actuales | Conclusiones erróneas | Diferencias entre instantes |
| `pg_stat_reset()` en producción | Autovacuum pierde su información | Evitarlo; usar diferencias |
| Eliminar índices "no usados" mirando solo el primario | Romper consultas de réplicas o procesos periódicos | Revisar todas las instancias y periodos |
| `pg_stat_statements.max` bajo | Desalojo continuo; consultas que desaparecen | Aumentarlo; vigilar `dealloc` |
| Aplicación sin variables de enlace | Miles de consultas "distintas" | Normalización por `queryid` y corrección de la aplicación |
| `track_io_timing` en sistemas con reloj lento | Sobrecarga | `pg_test_timing` |
| Medir dentro de una transacción abierta | Valores congelados | Lecturas en transacciones distintas |
| Esperar estadísticas tras una caída | Contadores a cero | Tenerlo en cuenta en las tendencias |
| Consultas de monitoreo para una versión | Columnas cambiadas en la siguiente | Mantenerlas por versión |
| Proporción de caché como única métrica | Diagnóstico pobre | Combinar con E/S, esperas, consultas |

---

## 9. Resumen conceptual

- El **sistema de estadísticas acumuladas** cuenta la **actividad** (no describe los datos como `pg_stats`); desde PostgreSQL 15 reside en **memoria compartida**, se guarda en las paradas limpias y **se pierde** tras una caída.
- Los parámetros **`track_*`** controlan qué se mide (`track_counts` es necesario para autovacuum; `track_io_timing` añade tiempos de E/S).
- **`pg_stat_database`** resume cada base; **`pg_stat_user_tables`/`_indexes`** y **`pg_statio_*`** detallan tablas e índices; **`pg_stat_io`**, **`pg_stat_wal`**, **`pg_stat_checkpointer`** (17+), `pg_stat_bgwriter` y **`pg_stat_archiver`** describen la E/S, el WAL, los *checkpoints* y el archivado; las vistas **`pg_stat_progress_*`** siguen las operaciones largas.
- **`pg_stat_statements`** acumula métricas por consulta normalizada y es la herramienta principal para identificar las consultas costosas.
- Los contadores son **acumulados**: las métricas útiles se obtienen como **diferencias** y **proporciones**; reiniciarlos afecta a autovacuum.
- PostgreSQL no guarda historial ni muestreo de sesiones de forma nativa: las herramientas de monitoreo externas toman y almacenan las muestras.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — The Cumulative Statistics System](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 17 — Progress Reporting](https://www.postgresql.org/docs/17/progress-reporting.html)
- [PostgreSQL 17 — pg_stat_statements](https://www.postgresql.org/docs/17/pgstatstatements.html)
- [PostgreSQL 17 — Run-time Statistics (`track_*`, `stats_fetch_consistency`)](https://www.postgresql.org/docs/17/runtime-config-statistics.html)
- [PostgreSQL 17 — Statistics Functions (reinicio)](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-STATS-FUNCTIONS)
- [PostgreSQL 18 — Release Notes (cambios en `pg_stat_io`, `pg_stat_wal` y estadísticas de *vacuum*)](https://www.postgresql.org/docs/18/release-18.html)

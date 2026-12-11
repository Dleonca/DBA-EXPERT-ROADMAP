# `VACUUM`

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** por qué existe `VACUUM` (versiones muertas de MVCC), qué retiene el horizonte de limpieza, el mapa de visibilidad, el congelamiento y el reinicio circular de XID, y la diferencia con `VACUUM FULL` se estudiaron en [S11D3](S11D3_MVCC.md) (secciones 3.2 a 3.4 y 5.1); la estructura de páginas, punteros y tuplas, en [S17D3](S17D3_PAGINAS_TUPLAS.md). Este documento estudia **`VACUUM` como operación**: sus **fases** (recorrido del *heap*, limpieza de índices, segunda pasada, limpieza final, truncado), las estructuras que usa (almacén de TID, mapa de visibilidad, mapa de espacio libre), las **optimizaciones** (omisión de páginas, omisión de la limpieza de índices, modo de emergencia), sus **opciones** (`VERBOSE`, `ANALYZE`, `FREEZE`, `FULL`, `DISABLE_PAGE_SKIPPING`, `SKIP_LOCKED`, `INDEX_CLEANUP`, `PROCESS_MAIN`, `PROCESS_TOAST`, `TRUNCATE`, `PARALLEL`, `BUFFER_USAGE_LIMIT`...), el **congelamiento** a fondo (vacíos agresivos, congelamiento oportunista y anticipado, MultiXact), los **bloqueos** que toma y lo que lo bloquea, el **control de coste**, la herramienta **`vacuumdb`**, el **monitoreo** (`pg_stat_progress_vacuum`, salida de `VERBOSE`), la **respuesta ante el riesgo de reinicio circular**, y las alternativas de **reescritura** (`VACUUM FULL`, `CLUSTER`, `pg_repack`). La ejecución automática se estudia en [S17D5](S17D5_AUTOVACUUM.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

`VACUUM` es la operación de mantenimiento más importante de PostgreSQL. Su trabajo es consecuencia directa del diseño MVCC del motor: como las actualizaciones y los borrados dejan versiones antiguas en las propias tablas, alguien debe:

1. **Eliminar las versiones muertas** y hacer reutilizable su espacio.
2. **Limpiar los índices** de entradas que apuntan a esas versiones.
3. **Mantener el mapa de visibilidad**, imprescindible para las exploraciones solo de índice y para que los siguientes `VACUUM` sean rápidos.
4. **Congelar** los identificadores de transacción antiguos para evitar el reinicio circular.
5. Opcionalmente, **recopilar estadísticas** (`VACUUM ANALYZE`).

Normalmente lo ejecuta **autovacuum** ([S17D5](S17D5_AUTOVACUUM.md)), pero el DBA necesita entender `VACUUM` a fondo porque:

- Cuando autovacuum no da abasto, la hinchazón y la degradación aparecen gradualmente.
- Las operaciones masivas, las cargas y las migraciones requieren `VACUUM` manuales planificados.
- El riesgo de **reinicio circular de XID** es una emergencia que puede detener las escrituras del clúster.
- Su salida (`VERBOSE`, registros de autovacuum) es la principal fuente para diagnosticar problemas de limpieza.

---

## 2. Fundamentos y conceptos

### 2.1. `VACUUM` frente a `VACUUM FULL`

| Aspecto | `VACUUM` | `VACUUM FULL` |
| --- | --- | --- |
| Funcionamiento | Limpia **en el lugar** | **Reescribe** la tabla y sus índices completos |
| Bloqueo | `SHARE UPDATE EXCLUSIVE`: compatible con lecturas y escrituras (no con otro `VACUUM`, ciertos `ALTER TABLE`, `CREATE INDEX CONCURRENTLY`...) | **`ACCESS EXCLUSIVE`**: bloquea todo durante toda la operación |
| Espacio liberado | Reutilizable dentro de la tabla; solo devuelve al SO las páginas vacías del final | Devuelve todo el espacio sobrante al SO |
| Espacio adicional necesario | Ninguno | El tamaño de la tabla compactada |
| Uso | Mantenimiento habitual | Excepcional, en ventanas; alternativas en línea preferibles |

### 2.2. Fases de `VACUUM`

| Fase (`pg_stat_progress_vacuum.phase`) | Trabajo |
| --- | --- |
| `initializing` | Preparación |
| **`scanning heap`** | Recorre las páginas del *heap* (omitiendo las que el mapa de visibilidad permite): **poda** cada página, recoge los TID de los punteros muertos, **congela** tuplas, actualiza los mapas |
| **`vacuuming indexes`** | Recorre **cada índice** completo y elimina las entradas que apuntan a los TID recogidos |
| **`vacuuming heap`** | Segunda pasada sobre las páginas con punteros muertos: los convierte en `LP_UNUSED` y actualiza el mapa de espacio libre |
| `cleaning up indexes` | Limpieza final de los índices (estadísticas, páginas eliminadas reciclables) |
| `truncating heap` | Trunca las páginas vacías del final del archivo |
| `performing final cleanup` | Actualiza el mapa de espacio libre y las estadísticas (`relpages`, `reltuples`, `relfrozenxid`...) |

Si la memoria para los TID (`maintenance_work_mem` o `autovacuum_work_mem`) se llena durante el recorrido del *heap*, `VACUUM` alterna: limpia los índices y hace la segunda pasada con los TID acumulados, y continúa el recorrido. Cada ciclo adicional implica **recorrer de nuevo todos los índices**. Hasta la versión 16, la memoria útil para TID estaba limitada a 1 GB (unos 179 millones de TID); desde la **17**, un almacén de TID compacto (*TidStore*) usa mucha menos memoria por TID y no tiene ese límite, de modo que la mayoría de los `VACUUM` completan la limpieza de índices en una sola pasada.

### 2.3. Optimizaciones

| Optimización | Funcionamiento |
| --- | --- |
| **Omisión de páginas** | Las páginas *all-visible* no tienen versiones muertas: se omiten (salvo en vacíos agresivos, que solo omiten las *all-frozen*) |
| **Omisión de la limpieza de índices** (14+) | Si las páginas con punteros muertos son muy pocas (en torno al 2 % de la tabla), `VACUUM` puede **omitir** la limpieza de índices y la segunda pasada en esa ejecución (`INDEX_CLEANUP AUTO`), porque recorrer todos los índices por tan poco no compensa |
| **Modo de emergencia** (*failsafe*, 14+) | Si la edad de `relfrozenxid` o `relminmxid` supera `vacuum_failsafe_age` (1 600 millones) o `vacuum_multixact_failsafe_age`, `VACUUM` deja de aplicar el control de coste, omite la limpieza de índices y se concentra en congelar lo antes posible |
| **Congelamiento oportunista** (16+) | Si una página va a escribirse de todas formas con una imagen completa en el WAL, se congelan todas sus tuplas aunque no lleguen a `vacuum_freeze_min_age`, porque el coste adicional es mínimo |
| **Congelamiento anticipado de páginas** *all-visible* (18+) | Los `VACUUM` normales recorren y congelan una parte de las páginas *all-visible* no congeladas, repartiendo el trabajo que antes concentraban los vacíos agresivos (`vacuum_max_eager_freeze_failure_rate`) |
| Anillo de búferes | `VACUUM` usa un pequeño anillo de búferes para no expulsar la caché útil; su tamaño es ajustable con `vacuum_buffer_usage_limit` (16+) |
| Paralelismo de índices (13+) | `VACUUM (PARALLEL n)` procesa varios índices en paralelo (solo `VACUUM` manual, no autovacuum) |

### 2.4. Congelamiento a fondo

| Concepto | Detalle |
| --- | --- |
| Tupla **congelada** | Su `xmin` se considera "anterior a todo": visible para todas las transacciones, independientemente del contador de XID (se marca con bits en `t_infomask`) |
| Página *all-frozen* | Todas sus tuplas congeladas: el mapa de visibilidad la marca y los vacíos agresivos la omiten |
| **`relfrozenxid`** | XID más antiguo no congelado de la tabla; su **edad** (`age(relfrozenxid)`) mide el riesgo |
| `datfrozenxid` | Mínimo de `relfrozenxid` de todas las tablas de la base |
| `vacuum_freeze_min_age` (50 M) | Edad mínima para congelar una tupla en un `VACUUM` normal |
| **`vacuum_freeze_table_age`** (150 M) | Si la edad de `relfrozenxid` supera este valor, el `VACUUM` es **agresivo**: recorre todas las páginas no congeladas (no solo las no visibles) para poder avanzar `relfrozenxid` |
| **`autovacuum_freeze_max_age`** (200 M) | Autovacuum lanza un vacío **para prevenir el reinicio circular** en la tabla aunque no haya otros motivos |
| `vacuum_failsafe_age` (1 600 M) | Modo de emergencia |
| **MultiXact** | Los grupos de transacciones que bloquean una fila (`pg_multixact`) también tienen identificadores de 32 bits con su propio riesgo de reinicio circular: `relminmxid`, `vacuum_multixact_freeze_min_age`, `vacuum_multixact_freeze_table_age`, `autovacuum_multixact_freeze_max_age`; además, el **espacio de miembros** de MultiXact puede agotarse antes que los identificadores |

Si la edad se acerca al límite (unos 2 000 millones), PostgreSQL emite advertencias (`database "x" must be vacuumed within N transactions`) y, cuando quedan unos 3 millones de XID, **deja de asignar XID nuevos**: las transacciones que escriben fallan (`database is not accepting commands that assign new transaction IDs to avoid wraparound data loss`), aunque las lecturas siguen funcionando.

### 2.5. Opciones de `VACUUM`

| Opción | Efecto |
| --- | --- |
| `VERBOSE` | Informe detallado de cada fase y de los resultados |
| `ANALYZE` | Recopila estadísticas después de limpiar |
| `FREEZE` | Congela todas las tuplas posibles (equivale a edades de congelamiento 0): útil tras cargas masivas |
| `FULL` | Reescritura completa (sección 2.1) |
| `DISABLE_PAGE_SKIPPING` | No omite páginas (para recuperar un mapa de visibilidad sospechoso de estar dañado) |
| `SKIP_LOCKED` | Omite las relaciones que no puede bloquear inmediatamente |
| `INDEX_CLEANUP AUTO \| ON \| OFF` | Limpieza de índices automática (por defecto), forzada u omitida (para acelerar un congelamiento urgente) |
| `PROCESS_MAIN` (16+), `PROCESS_TOAST` (14+) | Procesar la tabla principal y su tabla TOAST |
| `TRUNCATE ON \| OFF` | Truncar las páginas vacías del final (requiere bloqueo `ACCESS EXCLUSIVE` breve) |
| `PARALLEL n` (13+) | Trabajadores paralelos para los índices |
| `BUFFER_USAGE_LIMIT` (16+) | Tamaño del anillo de búferes (mayor = más rápido, más impacto en la caché) |
| `SKIP_DATABASE_STATS`, `ONLY_DATABASE_STATS` (16+) | Controlar la actualización de `datfrozenxid` (útil al procesar muchas tablas por separado) |

---

## 3. Arquitectura y componentes

### 3.1. Lo que `VACUUM` actualiza

| Elemento | Actualización |
| --- | --- |
| Páginas del *heap* | Poda, desfragmentación, congelamiento, punteros `LP_UNUSED` |
| Índices | Eliminación de entradas muertas; páginas vacías marcadas para reciclar |
| Mapa de espacio libre | Espacio disponible por página |
| Mapa de visibilidad | Bits *all-visible* y *all-frozen* |
| `pg_class` | `relpages`, `reltuples`, `relallvisible`, `relfrozenxid`, `relminmxid` |
| `pg_database` | `datfrozenxid`, `datminmxid` |
| Estadísticas acumuladas | `n_dead_tup`, `last_vacuum`/`last_autovacuum`, `vacuum_count` |
| `pg_xact`, `pg_multixact` | Se **truncan** cuando avanza el mínimo de toda la instancia |

### 3.2. Bloqueos e interacción con otras operaciones

| Situación | Comportamiento |
| --- | --- |
| `VACUUM` y DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) | Compatibles |
| `VACUUM` y DDL o `CREATE INDEX CONCURRENTLY`, `ANALYZE`, otro `VACUUM` | Incompatibles (`SHARE UPDATE EXCLUSIVE` consigo mismo): uno espera |
| Páginas fijadas (*pinned*) por otras sesiones | `VACUUM` no puede podar una página que otro proceso tiene fijada (por ejemplo, un cursor posicionado en ella); en vacíos normales la omite y la deja para la próxima vez; en los agresivos debe esperar |
| **Truncado** del final | Requiere `ACCESS EXCLUSIVE`; `VACUUM` lo intenta brevemente y, si hay esperas, desiste del truncado (en réplicas, el bloqueo exclusivo reproducido puede cancelar consultas) |
| Horizonte retenido | `VACUUM` no puede eliminar versiones más recientes que el horizonte ([S11D3](S11D3_MVCC.md), sección 3.2): las cuenta como "muertas pero aún no eliminables" |

### 3.3. Control de coste

| Parámetro | `VACUUM` manual | Autovacuum |
| --- | --- | --- |
| `vacuum_cost_delay` | **0** (sin pausas por defecto) | `autovacuum_vacuum_cost_delay` (2 ms) |
| `vacuum_cost_limit` | 200 | `autovacuum_vacuum_cost_limit` (-1 = 200, repartido entre trabajadores) |
| `vacuum_cost_page_hit`, `vacuum_cost_page_miss`, `vacuum_cost_page_dirty` | 1, 2 (desde la 14), 20 | Iguales |

Un `VACUUM` manual se ejecuta, por defecto, a **toda velocidad**, con el consiguiente impacto en la E/S del servidor: en producción, se puede limitar fijando `vacuum_cost_delay` en la sesión.

### 3.4. `vacuumdb`

| Opción | Uso |
| --- | --- |
| `--all`, `--dbname`, `--table`, `--schema` | Ámbito |
| `--jobs n` | Varias tablas en paralelo (conexiones simultáneas) |
| `--analyze`, `--analyze-only`, **`--analyze-in-stages`** | Estadísticas (por etapas tras restauraciones o actualizaciones; [S13D2](S13D2_ESTADISTICAS.md)) |
| `--freeze` | Congelamiento |
| **`--min-xid-age`**, `--min-mxid-age` | Solo tablas con edad de congelamiento superior a un umbral: útil para atacar primero las más urgentes |
| `--skip-locked`, `--no-index-cleanup`, `--no-truncate`, `--no-process-toast`, `--buffer-usage-limit` | Equivalentes a las opciones de `VACUUM` |

---

## 4. Funcionamiento interno

### 4.1. Un `VACUUM` paso a paso

1. Toma el bloqueo `SHARE UPDATE EXCLUSIVE` sobre la tabla.
2. Calcula el **horizonte** (el XID más antiguo que alguna instantánea puede necesitar) y los **límites de congelamiento**; decide si el vacío es **agresivo** (edad de `relfrozenxid` > `vacuum_freeze_table_age`).
3. **Recorre el *heap***, consultando el mapa de visibilidad para omitir páginas; en cada página:
   - Poda versiones muertas anteriores al horizonte ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 4.3).
   - Recoge los TID de los punteros muertos en el almacén de TID.
   - Congela las tuplas que cumplen los criterios (o toda la página, si es oportuno).
   - Si la página queda sin versiones muertas y todas son visibles, la marca *all-visible* (y *all-frozen* si todo está congelado).
4. Si hay TID que limpiar (y no se omite la limpieza de índices): **recorre cada índice** y elimina sus entradas; después hace la **segunda pasada** sobre el *heap* para liberar los punteros.
5. Limpia los índices (estadísticas, páginas reciclables).
6. Intenta **truncar** las páginas vacías del final.
7. Actualiza `pg_class` (incluido `relfrozenxid` si el recorrido lo permite) y, al final, `datfrozenxid` de la base.
8. Repite para la tabla **TOAST** asociada.

### 4.2. Lectura de la salida de `VACUUM VERBOSE`

```text
INFO:  vacuuming "erp.ventas.pedido"
INFO:  finished vacuuming "erp.ventas.pedido": index scans: 1
pages: 0 removed, 2301442 remain, 188210 scanned (8.18% of total)
tuples: 410224 removed, 48119822 remain, 3120 are dead but not yet removable
removable cutoff: 734600011, which was 12 XIDs old when operation ended
new relfrozenxid: 702114533, which is 18833012 XIDs ahead of previous value
frozen: 22140 pages from table (0.96% of total) had 1201330 tuples frozen
index scan needed: 61022 pages from table (2.65% of total) had 410224 dead item identifiers removed
index "pedido_pkey": pages: 132011 in total, 0 newly deleted, 0 currently deleted, 0 reusable
index "pedido_cliente_idx": pages: 98210 in total, 412 newly deleted, 412 currently deleted, 0 reusable
avg read rate: 41.220 MB/s, avg write rate: 18.910 MB/s
buffer usage: 391022 hits, 188441 misses, 86412 dirtied
WAL usage: 211034 records, 52011 full page images, 98110344 bytes
system usage: CPU: user: 21.30 s, system: 3.12 s, elapsed: 35.71 s
```

| Línea | Interpretación |
| --- | --- |
| `index scans: 1` | Los TID cupieron en memoria: una sola pasada por los índices |
| `188210 scanned (8.18% of total)` | El mapa de visibilidad permitió omitir más del 90 % de las páginas |
| `3120 are dead but not yet removable` | Versiones muertas retenidas por el **horizonte** (alguna transacción o réplica antigua) |
| `removable cutoff ... 12 XIDs old` | El horizonte era reciente: no hay retenciones importantes |
| `new relfrozenxid` | El congelamiento avanzó |
| `index scan needed` | Páginas con punteros muertos que obligaron a limpiar los índices |
| Tasas de lectura y escritura, uso de búferes y de WAL | Impacto en la E/S y en el WAL (imágenes completas de página) |

Salida ilustrativa (el formato exacto varía entre versiones). La misma información aparece en el registro para autovacuum con `log_autovacuum_min_duration` ([S15D4](S15D4_LOGS.md)).

### 4.3. Respuesta ante el riesgo de reinicio circular

| Situación | Acción |
| --- | --- |
| Edad de `datfrozenxid` creciendo hacia `autovacuum_freeze_max_age` y más allá | Investigar por qué no avanza: **horizonte retenido** (transacciones largas, transacciones preparadas, ranuras de replicación, réplicas con *feedback*), autovacuum sin capacidad o cancelado, tablas enormes |
| Advertencias `must be vacuumed within N transactions` | Eliminar las causas de retención; ejecutar `VACUUM` (o `vacuumdb --min-xid-age`) sobre las tablas más antiguas, sin control de coste |
| **El servidor rechaza escrituras** por riesgo de reinicio circular | Eliminar retenciones (terminar transacciones, eliminar transacciones preparadas y ranuras obsoletas); ejecutar `VACUUM` (sin `FULL`) sobre las tablas más antiguas en modo normal; la documentación actual desaconseja recurrir al modo de usuario único |

Prevención: vigilar la edad de `datfrozenxid` y `relfrozenxid` (y la de MultiXact) con alertas muy por debajo de los límites, y asegurar que nada retenga el horizonte durante días.

---

## 5. Conceptos técnicos importantes

### 5.1. Cuándo ejecutar `VACUUM` manualmente

| Situación | Operación |
| --- | --- |
| Tras una **carga masiva** en una tabla nueva | `VACUUM (FREEZE, ANALYZE)` (o `COPY ... FREEZE`; [S12D5](S12D5_BULK_PROCESSING.md)) para dejar el mapa de visibilidad y el congelamiento al día |
| Tras **borrados o actualizaciones masivos** | `VACUUM (ANALYZE)` de las tablas afectadas |
| Edad de congelamiento alta | `vacuumdb --min-xid-age` o `VACUUM (FREEZE)` de las tablas más antiguas, en horario de baja carga |
| Antes de una actualización mayor o de una copia importante | Dejar las tablas limpias y congeladas |
| Tablas en las que autovacuum no termina (por cancelaciones o tamaño) | `VACUUM` manual programado en ventana |
| Mapa de visibilidad sospechoso | `VACUUM (DISABLE_PAGE_SKIPPING)` |

### 5.2. `VACUUM FULL` y sus alternativas

| Técnica | Bloqueo | Espacio adicional | Observaciones |
| --- | --- | --- | --- |
| `VACUUM FULL` | `ACCESS EXCLUSIVE` toda la operación | Tamaño final | Simple; solo en ventanas |
| `CLUSTER` | `ACCESS EXCLUSIVE` | Tamaño final | Además ordena por un índice |
| **`pg_repack`** | Breves al inicio y al final | Tamaño final + registro de cambios | Requiere clave primaria o única; reconstruye en línea |
| `pg_squeeze` | Breves | Similar | Basado en decodificación lógica |
| `REINDEX CONCURRENTLY` | Breves | Tamaño del índice | Solo índices |

Antes de reescribir, conviene comprobar que el espacio libre **no se va a reutilizar** pronto (si la tabla volverá a crecer, la reescritura solo aporta temporalmente).

### 5.3. Qué impide que `VACUUM` haga su trabajo

| Causa | Síntoma | Solución |
| --- | --- | --- |
| Transacciones largas o abandonadas | "dead but not yet removable" alto | Tiempos máximos; corregir la aplicación |
| Transacciones preparadas olvidadas | Igual | `pg_prepared_xacts` |
| Ranuras de replicación abandonadas | Horizonte (de catálogo o global) retenido | Eliminar ranuras obsoletas |
| Réplicas con `hot_standby_feedback` y consultas largas | Igual | Réplicas dedicadas, tiempos máximos |
| Autovacuum cancelado por bloqueos | `canceling autovacuum task` en el registro | Revisar DDL o bloqueos frecuentes ([S17D5](S17D5_AUTOVACUUM.md)) |
| Control de coste demasiado restrictivo | `VACUUM` muy lento | Ajustar límites |
| Memoria de TID insuficiente (hasta la 16) | `index scans` > 1 | `maintenance_work_mem`/`autovacuum_work_mem` |

### 5.4. Monitoreo

| Necesidad | Fuente |
| --- | --- |
| Progreso de un `VACUUM` en curso | **`pg_stat_progress_vacuum`** (fase, páginas recorridas y limpiadas, ciclos de índices, TID acumulados) |
| Filas muertas y últimos vacíos por tabla | `pg_stat_user_tables` |
| Edad de congelamiento | `age(datfrozenxid)`, `age(relfrozenxid)`, `mxid_age(...)` |
| Resultados detallados | `VACUUM VERBOSE`, `log_autovacuum_min_duration` |
| Horizonte | `pg_stat_activity.backend_xmin`, `pg_replication_slots`, `pg_prepared_xacts` |

---

## 6. Ejemplos ilustrativos

### 6.1. `VACUUM` tras un borrado masivo, con impacto limitado

```sql
SET vacuum_cost_delay = '2ms';             -- limitar el impacto en la E/S (manual: 0 por defecto)
SET vacuum_cost_limit = 2000;
VACUUM (VERBOSE, ANALYZE, BUFFER_USAGE_LIMIT '64MB') app.evento;
```

### 6.2. Congelar tras una carga inicial

```sql
VACUUM (FREEZE, ANALYZE, VERBOSE) hist.movimiento_2024;
-- Deja todas las páginas all-visible y all-frozen: los vacíos futuros las omitirán
```

### 6.3. Progreso de un `VACUUM`

```sql
SELECT p.pid, p.relid::regclass AS tabla, p.phase,
       p.heap_blks_total, p.heap_blks_scanned, p.heap_blks_vacuumed,
       round(100.0 * p.heap_blks_scanned / NULLIF(p.heap_blks_total, 0), 1) AS pct_recorrido,
       p.index_vacuum_count, p.dead_tuple_bytes, p.max_dead_tuple_bytes,      -- columnas de la 17
       now() - a.xact_start AS duracion
FROM   pg_stat_progress_vacuum p
JOIN   pg_stat_activity a USING (pid);
```

En versiones anteriores a la 17, las columnas de memoria eran `num_dead_tuples` y `max_dead_tuples`.

### 6.4. Tablas con mayor edad de congelamiento

```sql
SELECT c.oid::regclass AS tabla,
       age(c.relfrozenxid)    AS edad_xid,
       mxid_age(c.relminmxid) AS edad_mxid,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS tamano,
       s.last_autovacuum, s.last_vacuum
FROM   pg_class c
LEFT   JOIN pg_stat_user_tables s ON s.relid = c.oid
WHERE  c.relkind IN ('r', 'm', 't')
ORDER  BY age(c.relfrozenxid) DESC
LIMIT  10;

SELECT datname, age(datfrozenxid) AS edad_xid, mxid_age(datminmxid) AS edad_mxid
FROM   pg_database ORDER BY 2 DESC;
```

### 6.5. Congelar primero lo más urgente con `vacuumdb`

```bash
# Tablas con edad de relfrozenxid superior a 500 millones, 4 en paralelo, en todas las bases
vacuumdb --all --jobs=4 --min-xid-age=500000000 --verbose
```

### 6.6. Omitir la limpieza de índices en una emergencia

```sql
-- Prioridad: avanzar relfrozenxid cuanto antes en una tabla enorme cercana al límite
VACUUM (FREEZE, INDEX_CLEANUP OFF, TRUNCATE OFF, VERBOSE) ventas.movimiento;
-- Posteriormente, un VACUUM normal limpiará los índices
```

### 6.7. Encontrar qué retiene el horizonte

```sql
SELECT 'sesión'     AS origen, pid::text AS id, age(backend_xmin) AS edad, state, now() - xact_start AS duracion
FROM   pg_stat_activity WHERE backend_xmin IS NOT NULL
UNION ALL
SELECT 'ranura', slot_name, age(xmin), CASE WHEN active THEN 'activa' ELSE 'inactiva' END, NULL
FROM   pg_replication_slots WHERE xmin IS NOT NULL
UNION ALL
SELECT 'ranura (catálogo)', slot_name, age(catalog_xmin), CASE WHEN active THEN 'activa' ELSE 'inactiva' END, NULL
FROM   pg_replication_slots WHERE catalog_xmin IS NOT NULL
UNION ALL
SELECT 'preparada', gid, age(transaction), NULL, now() - prepared
FROM   pg_prepared_xacts
ORDER  BY edad DESC NULLS LAST
LIMIT  10;
```

### 6.8. Reconstruir en línea una tabla hinchada

```bash
pg_repack --dbname=erp --table=ventas.pedido --jobs=2 --wait-timeout=60
# Requiere la extensión pg_repack en la base y una clave primaria o única en la tabla
```

---

## 7. Enfoque profesional DBA

- **Comprender las fases** de `VACUUM` y su coste (recorrido del *heap*, recorrido completo de cada índice, segunda pasada) para interpretar su duración y su impacto.
- **Leer la salida** de `VACUUM VERBOSE` y de los registros de autovacuum: páginas recorridas, versiones muertas no eliminables (horizonte), pasadas por índices, congelamiento, E/S y WAL.
- **Vigilar la edad de congelamiento** (XID y MultiXact) por base y por tabla, con alertas tempranas, y tener preparado el procedimiento ante el riesgo de reinicio circular.
- **Eliminar las causas** que retienen el horizonte antes de "forzar" `VACUUM`.
- **Ejecutar `VACUUM` manuales** en los momentos adecuados (tras cargas y operaciones masivas, para congelar de forma anticipada) controlando su impacto (coste, anillo de búferes, paralelismo).
- **Usar `vacuumdb`** para operaciones a escala (`--jobs`, `--min-xid-age`, `--analyze-in-stages`).
- **Reservar `VACUUM FULL`** para ventanas de mantenimiento y preferir `pg_repack` o `REINDEX CONCURRENTLY` en producción.
- **Aprovechar las mejoras de versión** (almacén de TID de la 17, congelamiento oportunista de la 16 y anticipado de la 18, omisión de limpieza de índices de la 14).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `VACUUM FULL` en producción | Tabla bloqueada durante la reescritura | `pg_repack`; ventanas |
| `VACUUM` manual sin control de coste en horario punta | Saturación de E/S | `vacuum_cost_delay` en la sesión |
| Memoria de TID insuficiente (hasta la 16) | Varias pasadas por todos los índices | Más `maintenance_work_mem`; actualizar a la 17 |
| Horizonte retenido | `VACUUM` no elimina nada; hinchazón | Eliminar la retención |
| Tablas enormes sin congelamiento anticipado | Vacíos agresivos largos e imprevistos | `VACUUM FREEZE` planificado; versiones recientes |
| MultiXact sin vigilancia | Reinicio circular de MultiXact o agotamiento de miembros | Vigilar `mxid_age` |
| Truncado del final con lecturas constantes | `VACUUM` espera o desiste; conflictos en réplicas | `vacuum_truncate = false` en esas tablas |
| `DISABLE_PAGE_SKIPPING` habitual | Recorridos completos innecesarios | Solo para diagnóstico |
| `INDEX_CLEANUP OFF` permanente | Índices hinchados | Solo en emergencias |
| Modo de usuario único ante el reinicio circular | Más complejo y arriesgado de lo necesario | `VACUUM` en modo normal tras eliminar retenciones |

---

## 9. Resumen conceptual

- **`VACUUM`** elimina versiones muertas, limpia índices, mantiene los mapas de espacio libre y de visibilidad, actualiza estadísticas del catálogo y **congela** XID antiguos; toma un bloqueo compatible con lecturas y escrituras. **`VACUUM FULL`** reescribe la tabla con bloqueo exclusivo.
- Sus **fases** son: recorrido del *heap* (poda, recogida de TID muertos, congelamiento, mapas), **recorrido completo de cada índice**, segunda pasada sobre el *heap* (punteros a `LP_UNUSED`), limpieza de índices, truncado del final y limpieza final. Si los TID no caben en memoria, se repiten las pasadas por índices (el almacén de TID de la **17** lo evita en la mayoría de los casos).
- **Optimizaciones**: omisión de páginas *all-visible*, omisión de la limpieza de índices con pocos muertos (14+), modo de emergencia (*failsafe*, 14+), congelamiento oportunista (16+) y anticipado (18+), anillo de búferes configurable (16+), paralelismo de índices en `VACUUM` manual (13+).
- El **congelamiento** evita el reinicio circular: vacíos **agresivos** al superar `vacuum_freeze_table_age`, vacíos para prevenir el reinicio al superar `autovacuum_freeze_max_age`, y el mismo mecanismo para **MultiXact**; cerca del límite, el servidor deja de aceptar escrituras.
- Las **opciones** (`VERBOSE`, `ANALYZE`, `FREEZE`, `INDEX_CLEANUP`, `TRUNCATE`, `PARALLEL`, `BUFFER_USAGE_LIMIT`, `SKIP_LOCKED`...) y **`vacuumdb`** (`--jobs`, `--min-xid-age`) adaptan la operación; el `VACUUM` manual no tiene control de coste por defecto.
- Lo que más limita a `VACUUM` es el **horizonte retenido**; se diagnostica con la salida `VERBOSE` ("dead but not yet removable") y con las consultas de retención.
- `pg_stat_progress_vacuum`, `pg_stat_user_tables` y las edades de congelamiento son las fuentes de monitoreo; `pg_repack` y `REINDEX CONCURRENTLY` sustituyen a `VACUUM FULL` en producción.

---

## Referencias y documentación oficial

- [PostgreSQL — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL — Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [PostgreSQL — VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html)
- [PostgreSQL — vacuumdb](https://www.postgresql.org/docs/current/app-vacuumdb.html)
- [PostgreSQL — Resource Consumption: Cost-based Vacuum Delay](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-VACUUM-COST)
- [PostgreSQL — Client Connection Defaults: Statement Behavior (`vacuum_freeze_*`, `vacuum_failsafe_age`, `vacuum_buffer_usage_limit`)](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — Progress Reporting: VACUUM](https://www.postgresql.org/docs/current/progress-reporting.html#VACUUM-PROGRESS-REPORTING)
- [PostgreSQL — Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html)
- [PostgreSQL 17 — Release Notes (nueva gestión de memoria de VACUUM)](https://www.postgresql.org/docs/release/17.0/)
- [PostgreSQL 18 — Release Notes (congelamiento anticipado)](https://www.postgresql.org/docs/release/18.0/)
- [pg_repack](https://reorg.github.io/pg_repack/)

# `VACUUM` avanzado en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** los fundamentos de `VACUUM` —fases, optimizaciones, congelamiento, opciones, control de coste, `vacuumdb`, lectura de `VACUUM VERBOSE`, respuesta al riesgo de reinicio circular y causas que lo bloquean— se estudiaron en [S17D4](S17D4_VACUUM.md); autovacuum, sus fórmulas y su ajuste por tabla, en [S17D5](S17D5_AUTOVACUUM.md). Este documento trata **situaciones avanzadas**: `VACUUM` en **tablas muy grandes** (memoria de TID antes y después de la 17, número de pasadas de índices, duración); la **estrategia de congelamiento** a largo plazo (evitar las tormentas de vacíos agresivos, tablas de solo inserción, congelamiento anticipado de la 18); la **interacción con las réplicas** (conflictos, `hot_standby_feedback`, truncado y bloqueos en la *standby*); el control del **impacto en E/S y caché**; las **tablas particionadas**, **TOAST**, **temporales** y los **objetos grandes**; la gestión de **MultiXact**; el diseño para **reducir** el trabajo de `VACUUM` (HOT, `fillfactor`, particionado); y el **diagnóstico** de un autovacuum que no avanza, con casos completos. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

En bases pequeñas o con carga moderada, autovacuum con un ajuste razonable resuelve la limpieza sin intervención. Los problemas aparecen a escala:

- Tablas de **cientos de GB o varios TB**, donde un `VACUUM` dura horas y cada pasada por los índices cuesta tanto como la limpieza de la tabla.
- Tablas que reciben **cientos de millones de transacciones** al mes y obligan a congelar continuamente.
- **Réplicas** con consultas largas que entran en conflicto con la limpieza del primario.
- Tablas de **solo inserción** que nunca disparaban autovacuum hasta que llegaba el congelamiento forzoso.
- Vacíos **agresivos** que coinciden en varias tablas grandes y saturan la E/S.

Este documento reúne las técnicas para esas situaciones. El enfoque general es siempre el mismo: **entender qué limita a `VACUUM`** (memoria, E/S, horizonte, bloqueos, coste) y **repartir el trabajo** para que nunca se acumule.

---

## 2. Fundamentos y conceptos

### 2.1. `VACUUM` en tablas muy grandes

| Aspecto | Hasta PostgreSQL 16 | PostgreSQL 17+ |
| --- | --- | --- |
| Almacén de TID muertos | *Array* limitado por `maintenance_work_mem`/`autovacuum_work_mem` y como máximo **1 GB** (unos 178 millones de TID) | **Almacén basado en un árbol *radix*** (TidStore), mucho más compacto; sin el límite de 1 GB |
| Pasadas de índices | Cuando el *array* se llena, se recorren **todos los índices** y se vacía; tablas grandes con muchas filas muertas → varias pasadas (`index scans: N` en `VERBOSE`) | Muchas menos pasadas con la misma memoria |
| Consecuencia | Aumentar `autovacuum_work_mem` hasta 1 GB era una de las optimizaciones más eficaces | La memoria sigue importando, pero el límite deja de ser un problema práctico |

| Factor de duración | Mitigación |
| --- | --- |
| Tamaño del *heap* recorrido | Mapa de visibilidad al día (las páginas *all-visible* se omiten); tablas de solo inserción vaciadas a tiempo |
| Número y tamaño de los índices | Eliminar índices sin uso; `PARALLEL` en vacíos manuales; omisión de la limpieza de índices cuando hay pocas filas muertas (14+) |
| Control de coste | Límites acordes con el almacenamiento ([S17D5](S17D5_AUTOVACUUM.md), sección 2.3) |
| Anillo de búferes | `vacuum_buffer_usage_limit` / `BUFFER_USAGE_LIMIT` (16+) mayor para vacíos manuales urgentes |
| Particionado | Divide una tabla enorme en unidades que se limpian (y congelan) por separado |

### 2.2. Estrategia de congelamiento

| Problema | Causa | Estrategia |
| --- | --- | --- |
| **Tormenta de vacíos agresivos** | Muchas tablas grandes cargadas en la misma época alcanzan `autovacuum_freeze_max_age` a la vez | Congelar tras las cargas masivas (`VACUUM (FREEZE)`); escalonar congelamientos manuales en horas valle antes de llegar al umbral |
| Vacíos agresivos muy largos en tablas grandes con pocas modificaciones | El vacío agresivo recorre todas las páginas no congeladas | Mantener el mapa *all-frozen* al día con vacíos regulares; en la 16+ el congelamiento oportunista y en la 18 el **congelamiento anticipado** (`vacuum_max_eager_freeze_failure_rate`) reparten el trabajo |
| **Tablas de solo inserción** | Sin filas muertas, el umbral normal de autovacuum nunca se alcanzaba (hasta la 12) | Desde la 13, **`autovacuum_vacuum_insert_threshold`** y `..._insert_scale_factor` lanzan vacíos por inserciones (marcan páginas *all-visible* y congelan) |
| Tablas enormes con umbrales proporcionales | Con `scale_factor` 0,2, una tabla de 1 000 millones de filas espera 200 millones de filas muertas | Ajuste por tabla (umbrales absolutos); en la 18, **`autovacuum_vacuum_max_threshold`** limita el umbral (por defecto 100 millones) |
| Edad que crece pese a los vacíos | El horizonte está retenido (las tuplas no pueden congelarse si no son visibles para todos) | Buscar la causa en el horizonte ([S17D4](S17D4_VACUUM.md), sección 5.3) |
| Agotamiento de MultiXact | Muchas transacciones que bloquean las mismas filas (`SELECT ... FOR SHARE`, claves foráneas con mucha concurrencia) | Vigilar `mxid_age` y el espacio de miembros (`pg_multixact/members`); `autovacuum_multixact_freeze_max_age` |

### 2.3. `VACUUM` y las réplicas

| Fenómeno | Explicación | Gestión |
| --- | --- | --- |
| **Conflictos de recuperación** | El WAL de limpieza del primario elimina versiones que una consulta de la réplica aún necesita; la réplica espera hasta `max_standby_streaming_delay` y después **cancela** la consulta (`canceling statement due to conflict with recovery`) | Aceptar cancelaciones, aumentar el retraso permitido (la réplica se retrasa) o usar `hot_standby_feedback` |
| **`hot_standby_feedback = on`** | La réplica informa al primario de su horizonte: el primario no limpia lo que la réplica necesita | Elimina los conflictos de limpieza **a costa de** hinchazón en el primario si hay consultas largas en la réplica; combinarlo con `statement_timeout` en la réplica |
| **Truncado de páginas finales** | `VACUUM` toma un bloqueo `ACCESS EXCLUSIVE` breve para truncar; en la réplica, la reproducción de ese bloqueo **cancela** las consultas sobre la tabla | `vacuum_truncate = off` en las tablas afectadas (parámetro de almacenamiento) o `TRUNCATE OFF`; en la 18, también como parámetro global `vacuum_truncate` |
| Slots de replicación lógica | Retienen el horizonte del **catálogo** (y del WAL) | Vigilar los *slots* inactivos |
| `vacuum_defer_cleanup_age` | Retrasaba la limpieza un número de transacciones | **Eliminado en la 16** |

### 2.4. Control del impacto

| Recurso | Mecanismo |
| --- | --- |
| E/S de lectura y escritura | Control de coste (`*_cost_delay`, `*_cost_limit`); en la 18, `track_cost_delay_timing` para medir cuánto tiempo pasa `VACUUM` esperando por el control de coste |
| Caché compartida | Anillo de búferes (`vacuum_buffer_usage_limit`) |
| WAL | Imágenes de página completa tras *checkpoints*; congelamientos masivos generan mucho WAL → réplicas y archivado |
| Bloqueos | `SHARE UPDATE EXCLUSIVE` (no bloquea DML, sí DDL y otros `VACUUM`); truncado breve `ACCESS EXCLUSIVE` |
| Trabajadores | `autovacuum_max_workers` (en la 18 ajustable sin reinicio dentro de `autovacuum_worker_slots`) |

### 2.5. Casos especiales

| Objeto | Comportamiento | Gestión |
| --- | --- | --- |
| **Tablas particionadas** | Autovacuum limpia y analiza cada **partición**; la tabla **padre** (sin datos) **no se analiza** automáticamente, y sus estadísticas son necesarias para algunas estimaciones | `ANALYZE` periódico del padre |
| **TOAST** | Tiene su propia tabla con su propio autovacuum (parámetros `toast.*`) | Ajustar si los valores grandes se actualizan mucho; `PROCESS_TOAST` |
| **Tablas temporales** | Autovacuum **no** puede acceder a ellas (son privadas de la sesión) | La aplicación debe ejecutar `VACUUM`/`ANALYZE` si las usa mucho tiempo |
| **Tablas sin registro** (*unlogged*) | Se limpian normalmente | — |
| **Objetos grandes** (`pg_largeobject`) | Los objetos huérfanos (sin referencias) no se eliminan solos | `vacuumlo` para eliminar huérfanos, después `VACUUM` |
| **Catálogos del sistema** | Autovacuum los trata como tablas | Vigilar su hinchazón con DDL intenso ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md), sección 4.1) |

---

## 3. Arquitectura y componentes

### 3.1. Reducir el trabajo de `VACUUM` desde el diseño

| Técnica | Efecto |
| --- | --- |
| **Actualizaciones HOT** | No crean entradas de índice nuevas y permiten la **poda** dentro de la página sin `VACUUM` ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 4.2); requieren espacio libre en la página y no modificar columnas indexadas |
| **`fillfactor`** < 100 en tablas muy actualizadas | Deja espacio para versiones HOT en la misma página |
| No indexar columnas que se actualizan con frecuencia (si no es necesario) | Más actualizaciones HOT |
| **Particionado** por tiempo con eliminación de particiones | La purga es `DROP`/`DETACH` (sin filas muertas ni `VACUUM`) |
| Evitar actualizaciones masivas innecesarias | `UPDATE ... SET x = x` o actualizaciones que no cambian nada generan versiones nuevas |
| Lotes en lugar de una transacción gigante | Permite a `VACUUM` avanzar entre lotes |
| Transacciones cortas | Horizonte despejado |

### 3.2. Señales en `VACUUM VERBOSE` y en el registro de autovacuum

| Línea | Interpretación |
| --- | --- |
| `index scans: N` (N > 1) | Memoria de TID insuficiente (sobre todo hasta la 16) |
| `tuples: X removed, Y remain, Z are dead but not yet removable` | `Z` alto: horizonte retenido |
| `removable cutoff: ..., which was N XIDs old when operation ended` | `N` grande: transacción antigua o *slot* |
| `frozen: N pages from table (X% of total) had M tuples frozen` | Trabajo de congelamiento |
| `pages: N removed` | Truncado realizado |
| `index "x": pages: ..., N newly deleted` | Limpieza de índices |
| `avg read rate`, `avg write rate`, `buffer usage` | E/S |
| `system usage: CPU ... elapsed ...` | Duración |
| `delay time` (18) | Tiempo de espera por el control de coste |

---

## 4. Funcionamiento interno

### 4.1. Por qué un autovacuum "no termina nunca"

```text
1. Tabla de 800 GB con 6 índices; autovacuum lanza el vacío al superar el umbral
2. Control de coste por defecto (antes de la 12: 20 ms de espera; hoy 2 ms) ──► recorrido lento
3. Memoria de TID de 64 MB (hasta la 16) ──► se llena cada pocos GB ──► 6 índices recorridos completos cada vez
4. Mientras tanto, la tabla acumula más filas muertas
5. Un DDL (ALTER TABLE) o un LOCK TABLE ──► autovacuum se cancela y vuelve a empezar
6. El vacío nunca completa ──► relfrozenxid no avanza ──► vacío agresivo forzoso, hinchazón creciente
```

Respuesta: aumentar la memoria (o actualizar a la 17), ajustar el coste para esa tabla, reducir índices, evitar los DDL que cancelan, y lanzar un `VACUUM` manual con `PARALLEL` en una ventana para ponerse al día.

### 4.2. `VACUUM` manual de recuperación en una tabla enorme

| Paso | Detalle |
| --- | --- |
| 1 | Comprobar el horizonte (si está retenido, el vacío no limpiará) |
| 2 | Sesión con `maintenance_work_mem` alto (hasta la 16, 1 GB es el máximo útil) |
| 3 | `VACUUM (VERBOSE, PARALLEL 4, BUFFER_USAGE_LIMIT '2GB')` en horas valle (sin control de coste: el `VACUUM` manual no lo aplica por defecto, `vacuum_cost_delay = 0`) |
| 4 | Vigilar `pg_stat_progress_vacuum`, el WAL y las réplicas |
| 5 | Después, ajustar autovacuum para la tabla para que no vuelva a acumularse |

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de autovacuum

| Pregunta | Fuente |
| --- | --- |
| ¿Qué tablas esperan autovacuum? | Umbral efectivo frente a `n_dead_tup` y `n_ins_since_vacuum` ([S17D5](S17D5_AUTOVACUUM.md), sección 6.2) |
| ¿Están todos los trabajadores ocupados? | `pg_stat_activity` con `backend_type = 'autovacuum worker'` frente a `autovacuum_max_workers` |
| ¿Cuánto tarda cada tabla? | `log_autovacuum_min_duration` y su análisis ([S24D5](S24D5_LOGS.md)); en la 18, columnas de tiempo total en `pg_stat_all_tables` |
| ¿Se cancela? | `canceling autovacuum task` en el registro |
| ¿El vacío es "anti-wraparound"? | `query` de `pg_stat_activity` termina en `(to prevent wraparound)` |
| ¿Limpia de verdad? | "dead but not yet removable" en el registro |

### 5.2. `VACUUM` de PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Necesidad | Imprescindible (MVCC en la tabla) | No existe ([S20D5](S20D5_UNDO.md)) |
| Conflictos con réplicas | Conflictos de recuperación, `hot_standby_feedback` | Las *standby* con Active Data Guard leen con el *undo* replicado; `ORA-01555` posible |
| Congelamiento | Necesario (XID de 32 bits) | No (SCN de 48 bits) |
| Coste en tablas enormes | Recorridos de tabla e índices | La limpieza de bloques es diferida y el *undo* caduca solo |

---

## 6. Ejemplos ilustrativos

### 6.1. Ajuste para una tabla grande y muy modificada

```sql
ALTER TABLE app.movimientos SET (
  autovacuum_vacuum_scale_factor  = 0,
  autovacuum_vacuum_threshold     = 2000000,      -- cada 2 M de filas muertas
  autovacuum_vacuum_insert_scale_factor = 0,
  autovacuum_vacuum_insert_threshold    = 5000000,
  autovacuum_analyze_scale_factor = 0,
  autovacuum_analyze_threshold    = 1000000,
  autovacuum_vacuum_cost_limit    = 4000,         -- más trabajo por ciclo para esta tabla
  fillfactor                      = 85            -- espacio para actualizaciones HOT (afecta a las páginas nuevas o reescritas)
);
```

### 6.2. Vacío manual de recuperación

```sql
SET maintenance_work_mem = '1GB';
VACUUM (VERBOSE, PARALLEL 4, BUFFER_USAGE_LIMIT '2GB') app.movimientos;
```

### 6.3. Escalonar congelamientos antes de una tormenta

```sql
-- Tablas grandes más cercanas a autovacuum_freeze_max_age
SELECT c.oid::regclass AS tabla, age(c.relfrozenxid) AS edad,
       pg_size_pretty(pg_table_size(c.oid)) AS tamano
FROM   pg_class c
WHERE  c.relkind IN ('r', 'm', 't')
AND    age(c.relfrozenxid) > 0.6 * current_setting('autovacuum_freeze_max_age')::bigint
ORDER  BY pg_table_size(c.oid) DESC;
```

```bash
# Congelar una o dos por noche en horas valle
vacuumdb --dbname=erp --table=app.historico_2024 --freeze --jobs=1 --verbose
```

### 6.4. Truncado desactivado en tablas consultadas en las réplicas

```sql
ALTER TABLE app.eventos SET (vacuum_truncate = false);
```

### 6.5. Conflictos de recuperación en una réplica

```sql
-- En la réplica
SELECT datname, confl_snapshot, confl_lock, confl_bufferpin, confl_deadlock
FROM   pg_stat_database_conflicts WHERE datname = 'erp';
```

```text
 datname | confl_snapshot | confl_lock | confl_bufferpin | confl_deadlock
---------+----------------+------------+-----------------+----------------
 erp     |            412 |         38 |               2 |              0
```

`confl_snapshot` alto: limpieza del primario que cancela consultas (valorar `hot_standby_feedback` con límites de tiempo); `confl_lock`: bloqueos reproducidos, a menudo por el truncado de `VACUUM`.

### 6.6. MultiXact

```sql
SELECT datname, mxid_age(datminmxid) AS edad_mxid FROM pg_database ORDER BY 2 DESC;

SELECT c.oid::regclass AS tabla, mxid_age(c.relminmxid) AS edad_mxid
FROM   pg_class c WHERE c.relkind = 'r' ORDER BY 2 DESC LIMIT 10;
```

### 6.7. Objetos grandes huérfanos

```bash
vacuumlo -n -v erp          # simulación: lista los objetos grandes huérfanos
vacuumlo -v erp             # los elimina; después, VACUUM pg_largeobject
```

### 6.8. `ANALYZE` de las tablas particionadas padre

```sql
SELECT c.oid::regclass AS tabla_particionada, s.last_analyze
FROM   pg_class c LEFT JOIN pg_stat_user_tables s ON s.relid = c.oid
WHERE  c.relkind = 'p';

ANALYZE app.eventos;        -- padre: recopila estadísticas del conjunto (y de las particiones)
```

---

## 7. Enfoque profesional DBA

- **Entender los límites** de `VACUUM` en tablas grandes (memoria de TID, pasadas de índices, coste, cancelaciones) y aprovechar las mejoras de la 17 y la 18.
- **Diseñar una estrategia de congelamiento**: congelar tras cargas, escalonar antes de los umbrales, vigilar XID y MultiXact, umbrales por inserción.
- **Gestionar la interacción con las réplicas**: conflictos, `hot_standby_feedback` con tiempos máximos, truncado desactivado donde moleste.
- **Controlar el impacto** en E/S, caché y WAL.
- **Cubrir los casos especiales**: padres particionados, TOAST, temporales, objetos grandes, catálogos.
- **Reducir el trabajo desde el diseño**: HOT, `fillfactor`, particionado, lotes, transacciones cortas.
- **Diagnosticar** con el registro de autovacuum, `VERBOSE` y las vistas de progreso.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `autovacuum_work_mem` bajo en tablas grandes (≤ 16) | Múltiples pasadas de índices | Hasta 1 GB, o actualizar |
| Escala proporcional en tablas enormes | Vacíos muy espaciados y largos | Umbrales absolutos por tabla |
| Cargas masivas sin congelar | Tormenta de vacíos agresivos meses después | `VACUUM (FREEZE)` tras cargar |
| `hot_standby_feedback` con consultas de horas en la réplica | Hinchazón en el primario | Tiempos máximos en la réplica |
| Truncado de `VACUUM` con consultas en réplicas | Cancelaciones | `vacuum_truncate = false` |
| DDL frecuente sobre tablas grandes | Autovacuum cancelado repetidamente | Revisar el proceso |
| Tablas temporales de larga vida | Sin estadísticas ni limpieza | `ANALYZE`/`VACUUM` en la aplicación |
| Padres particionados sin `ANALYZE` | Estimaciones pobres | Programarlo |
| Objetos grandes huérfanos | Espacio perdido | `vacuumlo` |
| MultiXact no vigilado | Agotamiento inesperado | `mxid_age` y espacio de miembros |

---

## 9. Resumen conceptual

- En **tablas muy grandes**, `VACUUM` está limitado por la **memoria de TID** (hasta la 16, máximo 1 GB y varias pasadas de índices; en la 17, un almacén mucho más compacto), el número de índices, el **control de coste** y las **cancelaciones**.
- La **estrategia de congelamiento** evita tormentas de vacíos agresivos: congelar tras cargas, escalonar, umbrales por inserción (13+), congelamiento oportunista (16+) y anticipado (18), vigilancia de XID y **MultiXact**.
- Con **réplicas**, la limpieza produce **conflictos de recuperación**; `hot_standby_feedback` los evita a costa de hinchazón, y el **truncado** puede desactivarse por tabla.
- El impacto se controla con el coste, el **anillo de búferes** y la vigilancia del WAL.
- Hay casos especiales: **padres particionados** sin análisis automático, **TOAST**, **temporales** sin autovacuum, **objetos grandes** huérfanos, catálogos.
- El mejor `VACUUM` es el que no hace falta: **HOT**, `fillfactor`, **particionado** y transacciones cortas reducen su trabajo.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- [PostgreSQL 17 — VACUUM](https://www.postgresql.org/docs/17/sql-vacuum.html)
- [PostgreSQL 17 — Automatic Vacuuming (parámetros)](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html)
- [PostgreSQL 17 — Hot Standby: Handling Query Conflicts](https://www.postgresql.org/docs/17/hot-standby.html#HOT-STANDBY-CONFLICT)
- [PostgreSQL 17 — Release Notes (almacén de TID de `VACUUM`)](https://www.postgresql.org/docs/17/release-17.html)
- [PostgreSQL 18 — Release Notes (congelamiento anticipado, `autovacuum_vacuum_max_threshold`, `vacuum_truncate`)](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL 17 — vacuumlo](https://www.postgresql.org/docs/17/vacuumlo.html)

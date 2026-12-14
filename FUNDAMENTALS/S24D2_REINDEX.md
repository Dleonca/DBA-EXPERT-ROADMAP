# Reconstrucción de índices (`REINDEX`) en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** la estructura de las páginas B-tree se estudió en [S17D3](S17D3_PAGINAS_TUPLAS.md) (sección 3.1); la limpieza de índices durante `VACUUM`, en [S17D4](S17D4_VACUUM.md); el uso de los índices por el optimizador, en [S13D1](S13D1_SQL_TUNING_BASICO.md). Este documento estudia la **reconstrucción de índices**: por qué un índice se **degrada** (hinchazón de B-tree, páginas medio vacías, ausencia de fusión) y qué mitiga PostgreSQL (deduplicación, eliminación *bottom-up*); **cuándo** reconstruir (hinchazón, corrupción, cambios de intercalación, índices inválidos, cambio de tablespace o de parámetros); las formas de **`REINDEX`** (`INDEX`, `TABLE`, `SCHEMA`, `DATABASE`, `SYSTEM`) y sus bloqueos; **`REINDEX CONCURRENTLY`** con sus fases, requisitos y forma de fallar; la alternativa **`CREATE INDEX CONCURRENTLY` + intercambio**; `reindexdb`; el **paralelismo** y la memoria; el **espacio** y el **WAL**; la **medición** (`pgstattuple`, `pgstatindex`) y la **verificación** (`amcheck`); y el progreso. La hinchazón en general se estudia en [S24D4](S24D4_BLOAT.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Un índice B-tree recién creado está **compacto**: sus páginas hoja se llenan al 90 % (factor de relleno por defecto) y están ordenadas físicamente. Con el tiempo, las inserciones, actualizaciones y borrados lo degradan: páginas divididas que quedan medio vacías, entradas muertas pendientes de limpieza, páginas vacías que no se devuelven. El índice ocupa más, cabe peor en la caché y sus recorridos leen más páginas.

PostgreSQL, a diferencia de otros motores, **no fusiona** páginas B-tree parcialmente vacías: solo recicla las que quedan completamente vacías. Por eso, en tablas con ciertos patrones de modificación, los índices pueden crecer mucho más que los datos que indexan, y la **reconstrucción** periódica de algunos índices es una tarea de mantenimiento habitual.

Además, hay situaciones en las que reconstruir no es una optimización sino una **corrección**: índices corruptos, índices inválidos tras un `CREATE INDEX CONCURRENTLY` fallido o índices afectados por un cambio de intercalación.

---

## 2. Fundamentos y conceptos

### 2.1. Por qué se degrada un índice B-tree

| Causa | Efecto |
| --- | --- |
| **Divisiones de página** | Al llenarse una página hoja, se divide en dos medio llenas; con inserciones aleatorias (UUID v4, claves no secuenciales) las páginas quedan en torno al 70 % de ocupación de media |
| **Borrados y actualizaciones** | Las entradas que apuntan a versiones muertas se eliminan en `VACUUM` (o antes, por limpieza oportunista), dejando huecos |
| **Ausencia de fusión** | Las páginas parcialmente vacías no se fusionan con sus vecinas: el espacio solo se reutiliza para claves que caigan en ese rango |
| **Patrón "cola"** | Tablas donde se insertan claves crecientes y se borran las antiguas (colas, sesiones): el lado izquierdo del índice queda casi vacío pero sus páginas no se reciclan hasta quedar totalmente vacías |
| **Actualizaciones no HOT** | Cada actualización que no es HOT añade una entrada en **todos** los índices ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 4.2) |
| **Transacciones largas** | Impiden eliminar entradas muertas, que se acumulan y provocan divisiones innecesarias |

### 2.2. Mitigaciones de PostgreSQL

| Mecanismo | Versión | Efecto |
| --- | --- | --- |
| **Deduplicación** | 13+ | Las entradas con la misma clave se almacenan como una lista de TID: índices sobre columnas con valores repetidos mucho más pequeños |
| **Eliminación *bottom-up*** | 14+ | Antes de dividir una página, se intenta eliminar entradas de versiones muertas producidas por actualizaciones no HOT que no cambiaron la clave del índice |
| Limpieza oportunista (*simple deletion*) | — | Las entradas marcadas como muertas por recorridos de índice se eliminan al necesitar espacio |
| Reciclado de páginas vacías | — | `VACUUM` marca como reutilizables las páginas completamente vacías (tras un periodo de seguridad) |

Gracias a estas mejoras, la necesidad de reconstruir índices es menor desde las versiones 13 y 14 que en versiones antiguas, aunque no desaparece.

### 2.3. Cuándo reconstruir

| Situación | ¿Reconstruir? |
| --- | --- |
| Índice muy **hinchado** (densidad de hojas baja, tamaño muy superior al de un índice recién creado) y relevante para el rendimiento o el espacio | Sí, preferiblemente con `CONCURRENTLY` |
| **Corrupción** detectada (`amcheck`, errores de lectura) | Sí (tras investigar la causa) |
| **Cambio de intercalación** (actualización de `glibc` o ICU) en índices sobre texto | Sí, obligatorio ([S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md), sección 2.3) |
| **Índice inválido** (`indisvalid = false`) tras un `CREATE INDEX CONCURRENTLY` o un `REINDEX CONCURRENTLY` fallido | Reconstruir o eliminar |
| Cambio de **tablespace** o de **parámetros de almacenamiento** (`fillfactor`, `deduplicate_items`) | Sí, para aplicarlos |
| Tras una actualización mayor con `pg_upgrade` desde versiones anteriores a la 13 | Opcional: para obtener la deduplicación |
| "Mantenimiento preventivo" de todos los índices sin medir | **No**: coste sin beneficio demostrado |
| Índices de catálogos del sistema hinchados | Con precaución (`REINDEX SYSTEM` bloquea; no admite `CONCURRENTLY` en catálogos compartidos) |

### 2.4. Formas de `REINDEX`

| Forma | Alcance |
| --- | --- |
| `REINDEX INDEX nombre` | Un índice |
| `REINDEX TABLE nombre` | Todos los índices de la tabla (incluida su tabla TOAST) |
| `REINDEX SCHEMA nombre` | Todos los índices del esquema |
| `REINDEX DATABASE nombre` | Todos los índices de la base actual (en 16+ sin incluir los catálogos del sistema salvo que se indique) |
| `REINDEX SYSTEM nombre` | Índices de los catálogos del sistema |

| Opción | Efecto |
| --- | --- |
| **`CONCURRENTLY`** (12+) | Reconstrucción en línea (§2.6) |
| `TABLESPACE ts` (14+) | Reconstruir en otro tablespace |
| `VERBOSE` | Información de progreso |

### 2.5. Bloqueos de `REINDEX` (sin `CONCURRENTLY`)

| Objeto | Bloqueo | Efecto |
| --- | --- | --- |
| Tabla | `SHARE` | Bloquea **escrituras** (`INSERT`, `UPDATE`, `DELETE`); permite lecturas |
| Índice reconstruido | `ACCESS EXCLUSIVE` | Las consultas que **planifiquen** usar ese índice se bloquean (incluso las de lectura, porque el planificador abre todos los índices de la tabla) |

En la práctica, un `REINDEX` normal de un índice de una tabla activa **detiene** la aplicación durante la reconstrucción.

### 2.6. `REINDEX CONCURRENTLY`

| Fase | Qué ocurre | Bloqueo |
| --- | --- | --- |
| 1 | Se crea un índice nuevo (`nombre_ccnew`) en el catálogo, inválido | Breve |
| 2 | Se construye el índice nuevo con un primer recorrido de la tabla | `SHARE UPDATE EXCLUSIVE` (permite lecturas y escrituras) |
| 3 | Se espera a que terminen las transacciones que podrían no ver el índice; segundo recorrido para añadir los cambios ocurridos durante la construcción | Igual |
| 4 | El índice nuevo se marca válido; **se intercambian** los nombres (el antiguo pasa a `nombre_ccold`) | Breve, más fuerte |
| 5 | El antiguo se marca inválido y se elimina tras esperar a las transacciones que lo usaban | Breve |

| Característica | Detalle |
| --- | --- |
| Duración | Más larga que un `REINDEX` normal (dos recorridos y esperas) |
| Esperas | Debe esperar a **todas** las transacciones en curso en ciertos puntos: una transacción larga en **cualquier** tabla puede retrasarlo |
| Restricciones | No dentro de un bloque de transacción; no en catálogos del sistema; un `REINDEX TABLE CONCURRENTLY` procesa los índices de uno en uno |
| **Fallo** | Si se interrumpe o falla (por ejemplo, una violación de unicidad, un cancelado, `lock_timeout`), quedan índices **inválidos** `_ccnew` (o `_ccold`) que siguen recibiendo actualizaciones y ocupando espacio: hay que **eliminarlos** con `DROP INDEX CONCURRENTLY` y reintentar |
| Espacio | El índice nuevo coexiste con el antiguo |

### 2.7. Alternativa: crear un índice nuevo e intercambiarlo

```sql
CREATE INDEX CONCURRENTLY pedidos_cliente_idx_new ON app.pedidos (cliente_id);
BEGIN;
DROP INDEX app.pedidos_cliente_idx;                      -- bloqueo breve si se usa en una transacción corta
ALTER INDEX app.pedidos_cliente_idx_new RENAME TO pedidos_cliente_idx;
COMMIT;
-- o, sin transacción: DROP INDEX CONCURRENTLY + ALTER INDEX ... RENAME
```

Era la técnica estándar antes de la versión 12; sigue siendo útil para **cambiar la definición** del índice a la vez (columnas, predicado, `INCLUDE`, `fillfactor`). No sirve directamente para índices que respaldan restricciones (clave primaria, únicas referenciadas por claves foráneas) sin pasos adicionales (`ALTER TABLE ... ADD CONSTRAINT ... USING INDEX`).

---

## 3. Arquitectura y componentes

### 3.1. Recursos de una reconstrucción

| Recurso | Consumo | Ajuste |
| --- | --- | --- |
| **Memoria** | Ordenación de las claves | `maintenance_work_mem` (en la sesión: `SET maintenance_work_mem = '2GB'`) |
| **CPU** | Ordenación | **`max_parallel_maintenance_workers`** (11+): construcción paralela de B-tree |
| **Espacio** | Tamaño del índice nuevo (más temporales de ordenación) mientras coexiste con el antiguo | Comprobar antes |
| **WAL** | El índice completo se escribe en el WAL | Vigilar el retraso de las réplicas y el archivado; espaciar las reconstrucciones |
| **E/S** | Lectura completa de la tabla (dos veces con `CONCURRENTLY`) | Horas de baja carga |

### 3.2. `reindexdb`

| Opción | Efecto |
| --- | --- |
| `--concurrently` | `REINDEX CONCURRENTLY` |
| `--jobs=N` | Varias reconstrucciones en paralelo (por tablas, o por índices con `--index`) |
| `--table`, `--index`, `--schema`, `--all`, `--system` | Alcance |
| `--tablespace` | Tablespace destino |

### 3.3. Medición y verificación

| Herramienta | Uso |
| --- | --- |
| **`pgstatindex(índice)`** (extensión `pgstattuple`) | `avg_leaf_density` (densidad media de las hojas; un índice nuevo ronda el 90 %), `leaf_fragmentation`, `deleted_pages`, `empty_pages`; lee el índice completo |
| Estimaciones estadísticas | Comparar el tamaño real con el estimado a partir de `reltuples` y el ancho de las claves (consultas conocidas en la comunidad; [S24D4](S24D4_BLOAT.md)) |
| **`amcheck`**: `bt_index_check`, `bt_index_parent_check` (con `heapallindexed`) | Verificar la estructura y que todas las tuplas estén indexadas |
| `pg_stat_progress_create_index` | Progreso de `CREATE INDEX` y `REINDEX` ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) |
| `pg_stat_user_indexes.idx_scan` | Antes de reconstruir, comprobar que el índice se **usa**: un índice sin uso se elimina, no se reconstruye |

---

## 4. Funcionamiento interno

### 4.1. Cómo construye PostgreSQL un B-tree

1. Recorre la tabla y extrae las claves con sus TID.
2. Las **ordena** (en memoria con `maintenance_work_mem` o en archivos temporales); con trabajadores paralelos, cada uno ordena una parte y el líder las fusiona.
3. Construye las páginas hoja de izquierda a derecha llenándolas hasta el `fillfactor` (90 % por defecto), aplicando la deduplicación.
4. Construye los niveles superiores.
5. Escribe el índice (y su WAL).

El resultado es un índice **compacto y ordenado físicamente**, que es lo que se pierde con el tiempo y lo que la reconstrucción recupera.

### 4.2. Índices inválidos

| Origen | Estado |
| --- | --- |
| `CREATE INDEX CONCURRENTLY` cancelado o fallido (por ejemplo, duplicados en un índice único) | `indisvalid = false`; el índice **no se usa** en las consultas pero **sí se mantiene** en cada escritura |
| `REINDEX CONCURRENTLY` fallido | Índices `_ccnew`/`_ccold` inválidos |
| Índice de una tabla particionada creado con `ON ONLY` | Inválido hasta que se conectan los índices de todas las particiones |

Los índices inválidos consumen espacio y ralentizan las escrituras sin aportar nada: se detectan con `pg_index.indisvalid` y se eliminan o reconstruyen.

---

## 5. Conceptos técnicos importantes

### 5.1. Estrategia de reconstrucción

| Paso | Detalle |
| --- | --- |
| 1. Medir | Estimación de hinchazón de todos los índices; `pgstatindex` para confirmar en los candidatos |
| 2. Priorizar | Índices grandes, muy usados (`idx_scan`) y muy hinchados |
| 3. Descartar | Índices sin uso (eliminar) y duplicados ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md), sección 6.4) |
| 4. Corregir la causa | Transacciones largas, actualizaciones no HOT evitables (`fillfactor` de la tabla), autovacuum insuficiente |
| 5. Reconstruir | `REINDEX INDEX CONCURRENTLY` uno a uno, con `lock_timeout`, en horas de baja carga, vigilando WAL y réplicas |
| 6. Verificar | `indisvalid`, tamaño, ausencia de `_ccnew`/`_ccold` |
| 7. Seguir | Ritmo de nueva hinchazón: si vuelve rápido, revisar el diseño (patrón cola, UUID aleatorios, particionado) |

### 5.2. Índices en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Fusión de páginas B-tree | No (solo reciclado de páginas vacías) | Los bloques vacíos se reutilizan; `COALESCE` fusiona hojas adyacentes en línea |
| Necesidad de reconstruir | Moderada (menor desde 13/14) | Rara; las guías de Oracle desaconsejan reconstrucciones rutinarias |
| Reconstrucción en línea | `REINDEX CONCURRENTLY` | `ALTER INDEX ... REBUILD ONLINE` |
| Compactación sin reconstruir | No | `ALTER INDEX ... SHRINK SPACE` / `COALESCE` |
| Índices inválidos | `indisvalid = false` | `UNUSABLE` (tras operaciones de partición o `MOVE`) |
| Intercalación del SO | Riesgo con `libc` | No (reglas propias) |

---

## 6. Ejemplos ilustrativos

### 6.1. Densidad de un índice

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT index_size, avg_leaf_density, leaf_fragmentation, deleted_pages, empty_pages
FROM   pgstatindex('app.pedidos_cliente_idx');
```

```text
 index_size  | avg_leaf_density | leaf_fragmentation | deleted_pages | empty_pages
-------------+------------------+--------------------+---------------+-------------
 12884901888 |            31.42 |              48.10 |         21877 |           0
```

Una densidad del 31 % frente al ~90 % de un índice nuevo indica que la reconstrucción reduciría su tamaño a aproximadamente un tercio.

### 6.2. Reconstrucción en línea con protección

```sql
SET lock_timeout = '5s';
SET maintenance_work_mem = '2GB';
SET max_parallel_maintenance_workers = 4;
REINDEX (VERBOSE) INDEX CONCURRENTLY app.pedidos_cliente_idx;
```

### 6.3. Progreso

```sql
SELECT pid, index_relid::regclass AS indice, phase, lockers_total, lockers_done,
       blocks_done, blocks_total, tuples_done, tuples_total
FROM   pg_stat_progress_create_index;
```

La fase `waiting for old snapshots` indica que espera a transacciones antiguas: revisar `pg_stat_activity` por transacciones largas.

### 6.4. Limpiar restos de una reconstrucción fallida

```sql
SELECT c.oid::regclass AS indice, i.indrelid::regclass AS tabla, pg_size_pretty(pg_relation_size(c.oid)) AS tamano
FROM   pg_index i JOIN pg_class c ON c.oid = i.indexrelid
WHERE  NOT i.indisvalid;

DROP INDEX CONCURRENTLY app.pedidos_cliente_idx_ccnew;
```

### 6.5. Índices afectados por la intercalación

```sql
SELECT DISTINCT i.indexrelid::regclass AS indice, i.indrelid::regclass AS tabla
FROM   pg_index i
JOIN   pg_attribute a ON a.attrelid = i.indrelid AND a.attnum = ANY (i.indkey)
JOIN   pg_collation co ON co.oid = a.attcollation
WHERE  co.collprovider IN ('c', 'd')          -- libc o la intercalación por defecto de la base
AND    a.atttypid IN ('text'::regtype, 'varchar'::regtype, 'bpchar'::regtype, 'citext'::regtype);
```

Consulta orientativa: no cubre índices sobre expresiones ni tipos compuestos; `amcheck` con `bt_index_parent_check` confirma los índices realmente inconsistentes.

### 6.6. Verificar un índice con `amcheck`

```sql
CREATE EXTENSION IF NOT EXISTS amcheck;
SELECT bt_index_check('app.pedidos_cliente_idx'::regclass, heapallindexed => true);
-- bt_index_parent_check es más completo pero toma un bloqueo SHARE (bloquea escrituras)
```

### 6.7. `reindexdb` en paralelo

```bash
reindexdb --dbname=erp --concurrently --jobs=2 \
          --index=app.pedidos_cliente_idx --index=app.pedidos_fecha_idx --index=app.lineas_pedido_pedido_idx
```

### 6.8. Cambiar la definición al reconstruir

```sql
CREATE INDEX CONCURRENTLY pedidos_cliente_fecha_idx ON app.pedidos (cliente_id, fecha DESC) INCLUDE (estado)
  WITH (fillfactor = 80);
DROP INDEX CONCURRENTLY app.pedidos_cliente_idx;    -- tras comprobar que el nuevo cubre sus usos
```

---

## 7. Enfoque profesional DBA

- **Medir antes de reconstruir**: estimación de hinchazón, `pgstatindex`, uso real del índice.
- **Reconstruir en línea** con `REINDEX CONCURRENTLY`, `lock_timeout`, memoria y paralelismo adecuados, en horas de baja carga y vigilando WAL y réplicas.
- **Gestionar los fallos**: detectar y eliminar índices inválidos `_ccnew`/`_ccold`.
- **Reconstruir obligatoriamente** ante corrupción o cambios de intercalación.
- **Eliminar** índices sin uso o duplicados en lugar de mantenerlos.
- **Atacar las causas**: transacciones largas, actualizaciones no HOT, autovacuum insuficiente, patrones de claves.
- **Verificar** con `amcheck` como parte del mantenimiento.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `REINDEX` sin `CONCURRENTLY` en producción | Bloqueo de escrituras y de consultas | `CONCURRENTLY` |
| `REINDEX CONCURRENTLY` con transacciones largas | Esperas prolongadas | Revisar sesiones antes |
| Fallo de `REINDEX CONCURRENTLY` | Índices inválidos que penalizan escrituras | Detectar y eliminar |
| `REINDEX DATABASE` completo "por rutina" | Horas de E/S y WAL sin beneficio | Solo los índices que lo necesitan |
| Reconstruir sin espacio libre suficiente | Llenado del volumen | Comprobar el tamaño del índice |
| Muchas reconstrucciones seguidas | Retraso de réplicas, archivado saturado | Espaciar |
| Ignorar un cambio de `glibc` | Índices incoherentes | Detección y reconstrucción |
| Reconstruir índices que nadie usa | Coste inútil | Eliminarlos |
| `bt_index_parent_check` en horas de carga | Bloqueo de escrituras | `bt_index_check` o réplica |
| Reconstruir un índice de restricción con la técnica de intercambio | Restricciones o claves foráneas rotas | `REINDEX CONCURRENTLY` |

---

## 9. Resumen conceptual

- Los índices B-tree se **degradan** por divisiones de página, borrados, actualizaciones no HOT y transacciones largas; PostgreSQL **no fusiona** páginas parcialmente vacías, aunque la **deduplicación** (13+) y la **eliminación *bottom-up*** (14+) reducen el problema.
- Se reconstruye ante **hinchazón** medida y relevante, **corrupción**, **cambios de intercalación**, **índices inválidos** o cambios de tablespace y parámetros; no "por rutina".
- `REINDEX` normal bloquea escrituras (tabla) y consultas que usen el índice; **`REINDEX CONCURRENTLY`** (12+) reconstruye en línea con dos recorridos, esperas a transacciones e intercambio final, y si falla deja índices **inválidos** que hay que eliminar.
- La reconstrucción consume **memoria** (`maintenance_work_mem`), **CPU** (trabajadores paralelos), **espacio** (coexisten dos índices) y **WAL**.
- `pgstatindex` mide la densidad, `amcheck` verifica la estructura y `pg_stat_progress_create_index` sigue el progreso.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — REINDEX](https://www.postgresql.org/docs/17/sql-reindex.html)
- [PostgreSQL 17 — Routine Reindexing](https://www.postgresql.org/docs/17/routine-reindex.html)
- [PostgreSQL 17 — CREATE INDEX (Building Indexes Concurrently)](https://www.postgresql.org/docs/17/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [PostgreSQL 17 — B-Tree Indexes: Implementation (deduplicación, eliminación *bottom-up*)](https://www.postgresql.org/docs/17/btree.html)
- [PostgreSQL 17 — pgstattuple](https://www.postgresql.org/docs/17/pgstattuple.html) y [amcheck](https://www.postgresql.org/docs/17/amcheck.html)
- [PostgreSQL 17 — reindexdb](https://www.postgresql.org/docs/17/app-reindexdb.html)

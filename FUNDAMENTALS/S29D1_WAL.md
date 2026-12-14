# El WAL por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el papel del WAL en la durabilidad y la atomicidad se estudió en [S11D2](S11D2_ACID.md); los parámetros de WAL, durabilidad, *checkpoints* y archivado, en [S15D5](S15D5_PARAMETROS_SERVIDOR.md) (secciones 2.1 a 2.3); el directorio `pg_wal` y el ciclo de vida de los segmentos, en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md) (secciones 2.6 y 4.3); la regla de escritura anticipada y las imágenes de página completa, en [S27D3](S27D3_BUFFER_MANAGER.md). Este documento estudia el WAL **como estructura y como mecanismo**: el **LSN** y la organización en segmentos y páginas; la **estructura de un registro** (cabecera, referencias a bloques, datos principales, CRC); los **gestores de recursos** (*resource managers*) y qué registra cada operación; el **camino de inserción** (reserva de espacio, *locks* de inserción, `wal_buffers`); la **escritura y sincronización** (`XLogWrite`, `XLogFlush`, `WALWriteLock`, confirmación agrupada, `synchronous_commit`, *walwriter*); el efecto de **`wal_level`** y de las tablas sin registro; la **medición** del volumen de WAL (`pg_stat_wal`, `EXPLAIN (WAL)`, `pg_stat_statements`); y la **inspección** de registros con `pg_waldump` y `pg_walinspect`. Los *checkpoints*, el *background writer*, el archivado y la recuperación se estudian en [S29D2](S29D2_CHECKPOINTS.md) a [S29D5](S29D5_RECOVERY_INTERNALS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El ***Write-Ahead Log*** (WAL) es el registro secuencial de **todos los cambios** físicos que PostgreSQL hace en los datos. Es la base de la durabilidad (una transacción está confirmada cuando su registro de confirmación está en disco), de la recuperación tras caídas, de las copias en caliente con recuperación a un punto en el tiempo, de la replicación física y lógica y de las copias incrementales.

Para el rendimiento, el WAL es a menudo el **cuello de botella** de las escrituras:

- Cada confirmación espera una sincronización del WAL (`fsync`).
- Todas las sesiones que escriben compiten por insertar en el mismo registro secuencial.
- Las imágenes de página completa pueden multiplicar el volumen.
- El volumen de WAL determina el coste de la replicación, el archivado y las copias.

Entender cómo se construye, inserta, escribe y sincroniza el WAL permite interpretar esperas como `LWLock:WALInsert`, `LWLock:WALWrite`, `IO:WALSync` o `WALWrite`, y reducir el volumen generado.

---

## 2. Fundamentos y conceptos

### 2.1. LSN, segmentos y páginas

| Concepto | Detalle |
| --- | --- |
| **LSN** (*Log Sequence Number*) | Posición de 64 bits en el flujo del WAL, en **bytes** desde el inicio; se muestra como `X/YYYYYYYY` (32 bits altos / 32 bits bajos) |
| Flujo continuo | El WAL es un único flujo lógico creciente; se divide físicamente en **segmentos** |
| **Segmento** | Archivo de 16 MB por defecto (configurable en `initdb --wal-segsize`, de 1 MB a 1 GB); nombre de 24 caracteres hexadecimales: línea temporal (8) + número de segmento lógico (16) |
| Página de WAL | 8 KB (`XLOG_BLCKSZ`), con cabecera propia; la primera de cada segmento tiene una cabecera larga (identificador del sistema, tamaño de segmento) |
| `pd_lsn` | Cada página de datos guarda el LSN del final del último registro que la modificó ([S27D3](S27D3_BUFFER_MANAGER.md), sección 2.4) |
| Funciones | `pg_current_wal_lsn()`, `pg_current_wal_insert_lsn()`, `pg_current_wal_flush_lsn()`, `pg_walfile_name(lsn)`, `pg_wal_lsn_diff(a, b)` |

### 2.2. Estructura de un registro

| Parte | Contenido |
| --- | --- |
| **Cabecera** (`XLogRecord`, 24 bytes) | Longitud total, **XID**, **puntero al registro anterior** (`xl_prev`), información específica (`xl_info`), **gestor de recursos** (`xl_rmid`), **CRC-32C** |
| **Referencias a bloques** | Para cada página modificada: relación (tablespace, base, `relfilenumber`), *fork*, número de bloque, opcionalmente la **imagen completa** (comprimible y sin el "agujero" libre de la página) y datos específicos del bloque |
| **Datos principales** | Información de la operación (por ejemplo, la tupla insertada, el desplazamiento) |
| Alineación | Los registros se alinean a 8 bytes y pueden cruzar páginas y segmentos |

### 2.3. Gestores de recursos

Cada registro pertenece a un **gestor de recursos** que sabe **reproducirlo** (función *redo*) en la recuperación:

| Gestor | Operaciones registradas |
| --- | --- |
| `XLOG` | *Checkpoints*, cambios de segmento, imágenes de página "sueltas" (*FPI for hint*), parámetros |
| `Transaction` | Confirmaciones y abortos (con lista de subtransacciones, ficheros a eliminar, invalidaciones) |
| `Storage` | Creación y truncado de archivos de relaciones |
| `Heap`, `Heap2` | Inserción, actualización (normal y HOT), borrado, bloqueo, poda, congelamiento, mapa de visibilidad, inserciones múltiples (`COPY`) |
| `Btree`, `Hash`, `Gin`, `Gist`, `SPGist`, `BRIN` | Cambios en los índices (inserciones, divisiones de página, borrados) |
| `Sequence` | Avance de secuencias (por bloques de 32 valores) |
| `MultiXact`, `CLOG`, `CommitTs` | Estructuras SLRU |
| `Standby` | Bloqueos y transacciones en curso para las réplicas (`RUNNING_XACTS`) |
| `Database`, `Tablespace`, `RelMap` | Operaciones de bases, tablespaces y mapas de relaciones del catálogo |
| `LogicalMessage` | `pg_logical_emit_message()` |
| Gestores personalizados (15+) | Definidos por extensiones |

### 2.4. `wal_level` y lo que se registra

| Nivel | Contenido adicional | Uso |
| --- | --- | --- |
| `minimal` | Lo imprescindible para la recuperación tras caída; ciertas operaciones sobre relaciones creadas o truncadas en la misma transacción **no** se registran (se sincronizan al confirmar) | Sin réplicas ni archivado |
| **`replica`** (por defecto) | Todo lo necesario para archivado, recuperación a un punto en el tiempo y réplicas físicas (incluidos los registros `Standby`) | Lo habitual |
| `logical` | Además, información para la **decodificación lógica** (identidad de las filas según `REPLICA IDENTITY`, información de catálogo) | Replicación lógica, captura de cambios |

| Objeto | Registro en el WAL |
| --- | --- |
| Tablas **sin registro** (`UNLOGGED`) | Sus datos **no** se registran (más rápidas, se vacían tras una caída, no se replican) |
| Tablas temporales | No se registran |
| Índices *hash* | Registrados desde la 10 |

---

## 3. Arquitectura y componentes

### 3.1. Camino de inserción (`XLogInsert`)

```text
1. El método de acceso prepara el registro (XLogBeginInsert, XLogRegisterBuffer, XLogRegisterData)
   └─ decide si incluir la imagen completa de cada bloque (primera modificación tras el redo del checkpoint)
2. XLogInsertRecord:
   a. Tomar UNA de las WAL insertion locks (NUM_XLOGINSERT_LOCKS = 8)        → LWLock:WALInsert
   b. Reservar espacio en el flujo con un spinlock breve (avanzar CurrBytePos) → posición (LSN) del registro
   c. Copiar el registro a wal_buffers en esa posición (en paralelo con otras sesiones)
   d. Liberar la insertion lock
3. Devolver el LSN de fin: el método de acceso lo pone en pd_lsn de las páginas modificadas
```

| Elemento | Detalle |
| --- | --- |
| *Insertion locks* | Permiten que hasta 8 sesiones copien sus registros en los búferes a la vez; la reserva de posición es lo único estrictamente serializado |
| **`wal_buffers`** | Búferes de WAL en memoria compartida; por defecto 1/32 de `shared_buffers` (entre 64 KB y un segmento, 16 MB); valores mayores ayudan con mucha escritura concurrente |
| Búferes llenos | Si una sesión necesita un búfer que aún no se ha escrito, debe escribirlo ella (`pg_stat_wal.wal_buffers_full`) |

### 3.2. Escritura y sincronización

| Operación | Quién | Qué hace |
| --- | --- | --- |
| **`XLogWrite`** | Cualquier proceso que necesite el WAL en disco, el *walwriter* | Escribe los búferes de WAL a los segmentos (`write`), y si se pide, sincroniza (`fsync`/`fdatasync`) |
| **`XLogFlush(lsn)`** | Confirmaciones, el gestor de búferes antes de escribir una página | Garantiza que el WAL hasta `lsn` está **sincronizado**; toma `WALWriteLock` |
| **Confirmación agrupada** | Automática | Mientras una sesión sincroniza, las demás que esperan `WALWriteLock` encuentran a menudo que su registro **ya** quedó sincronizado en esa misma operación |
| `commit_delay` / `commit_siblings` | Configurable | Espera breve antes de sincronizar para agrupar más confirmaciones (solo si hay al menos `commit_siblings` transacciones activas) |
| ***walwriter*** | Proceso auxiliar | Cada `wal_writer_delay` (200 ms) escribe y sincroniza el WAL pendiente (sobre todo de transacciones con `synchronous_commit = off`) |
| `wal_sync_method` | Configuración | `fdatasync` (Linux por defecto), `open_datasync`, `fsync`...; medir con `pg_test_fsync` |

### 3.3. `synchronous_commit`

| Valor | El `COMMIT` espera a | Riesgo |
| --- | --- | --- |
| `off` | Nada (el *walwriter* sincroniza en ≤ 3 × `wal_writer_delay`) | Pérdida de las últimas transacciones confirmadas ante una caída del servidor (sin corrupción) |
| `local` | Sincronización local | — |
| `on` (por defecto) | Sincronización local y, si hay réplicas síncronas, su sincronización | — |
| `remote_write` | Local + réplica síncrona recibió y escribió (sin sincronizar) | Caída simultánea de ambos SO |
| `remote_apply` | Local + réplica síncrona **aplicó** el cambio (visible en lecturas allí) | Mayor latencia |

Se puede fijar **por transacción** o por rol: `SET LOCAL synchronous_commit = off` en procesos de carga cuya pérdida parcial es aceptable reduce drásticamente las esperas `IO:WALSync`.

---

## 4. Funcionamiento interno

### 4.1. Un `INSERT` confirmado, en el WAL

```text
LSN 4A/1B2C3D40  Heap  INSERT   rel 1663/16384/16412 blk 1022 off 7      (+ imagen completa si es la primera vez tras el checkpoint)
LSN 4A/1B2C3DA8  Btree INSERT_LEAF rel 1663/16384/16420 blk 311           (índice de la clave primaria)
LSN 4A/1B2C3DF0  Btree INSERT_LEAF rel 1663/16384/16425 blk 77            (otro índice)
LSN 4A/1B2C3E38  Transaction COMMIT 2026-12-14 10:02:14.118 UTC  xid 88123150
                 └─ XLogFlush(4A/1B2C3E60) → la sesión espera WALWrite/WALSync → COMMIT devuelto al cliente
```

### 4.2. Esperas del WAL

| Espera | Significado | Causas | Mitigación |
| --- | --- | --- | --- |
| `LWLock:WALInsert` | Competencia por las *insertion locks* | Muchísimas sesiones escribiendo registros pequeños | Lotes, menos registros (por ejemplo, `COPY` o inserciones múltiples) |
| `LWLock:WALWrite` | Esperando a que otro proceso termine de escribir/sincronizar | Confirmaciones muy frecuentes; almacenamiento del WAL lento | Agrupar confirmaciones, almacenamiento de baja latencia |
| `IO:WALSync` / `IO:WALWrite` | Sincronización o escritura del WAL en curso | Latencia del almacenamiento del WAL | Discos con caché protegida, volumen separado, `synchronous_commit` relajado donde proceda |
| `IO:WALInitWrite`, `IO:WALInitSync` | Creación de segmentos nuevos | `min_wal_size` pequeño (pocos segmentos reciclables) | `min_wal_size` mayor |
| `WALSenderWaitForWAL`, `SyncRep` | Replicación | Réplicas síncronas lentas | — |

### 4.3. Lo que genera mucho WAL

| Origen | Motivo | Reducción |
| --- | --- | --- |
| **Imágenes de página completa** | Primera modificación de cada página tras cada *checkpoint* | *Checkpoints* más espaciados, `wal_compression` ([S29D2](S29D2_CHECKPOINTS.md)) |
| Actualizaciones no HOT | Registros de tabla y de cada índice | Favorecer HOT ([S28D2](S28D2_TUPLAS.md)) |
| Bits de pista con sumas de verificación | Imágenes completas al poner bits de pista | `VACUUM` tras cargas |
| Creación de índices y reescrituras | Se registra todo el índice o la tabla (con `wal_level` ≥ `replica`) | Ventanas; tablas sin registro para datos intermedios |
| `VACUUM` y congelamiento | Registros de poda y congelamiento | Congelamiento oportunista y anticipado |
| Actualizaciones masivas | Cada fila | Lotes, diseño |

---

## 5. Conceptos técnicos importantes

### 5.1. Medición del WAL

| Fuente | Información |
| --- | --- |
| **`pg_stat_wal`** (14+) | `wal_records`, `wal_fpi`, `wal_bytes`, `wal_buffers_full`; hasta la 17, también escrituras y sincronizaciones con sus tiempos (con `track_wal_io_timing`); en la 18, la E/S del WAL pasa a `pg_stat_io` |
| `EXPLAIN (ANALYZE, WAL)` | Registros, FPI y bytes de WAL de una sentencia |
| `pg_stat_statements` | `wal_records`, `wal_fpi`, `wal_bytes` por consulta |
| Diferencia de LSN | `pg_wal_lsn_diff(pg_current_wal_lsn(), lsn_anterior)` = bytes generados |
| `pg_waldump --stats` | Estadísticas por gestor de recursos y tipo de registro de un rango de WAL |
| **`pg_walinspect`** (15+) | Funciones SQL para leer registros y estadísticas del WAL desde la base: `pg_get_wal_records_info`, `pg_get_wal_stats`, `pg_get_wal_block_info` (16+) |

### 5.2. WAL de PostgreSQL frente al *redo* de Oracle

| Aspecto | PostgreSQL | Oracle (Semana 33) |
| --- | --- | --- |
| Estructura | Flujo continuo en segmentos reciclados | Grupos de *redo* fijos y circulares ([S20D4](S20D4_REDO_LOGS.md)) |
| Posición | LSN (bytes) | SCN + RBA |
| Imágenes completas | Tras cada *checkpoint* (contra páginas rotas) | No (salvo copias en caliente fuera de RMAN) |
| *Undo* en el registro | No existe *undo* | El *redo* protege también el *undo* |
| Inserción concurrente | 8 *insertion locks* + reserva | *Redo allocation/copy latches*, *strands* privados |
| Escritor | Cualquier proceso + *walwriter* | LGWR (y auxiliares LGnn) |
| Confirmación asíncrona | `synchronous_commit = off` | `COMMIT_WAIT = NOWAIT` |

---

## 6. Ejemplos ilustrativos

### 6.1. Posiciones del WAL

```sql
SELECT pg_current_wal_insert_lsn() AS insertado,
       pg_current_wal_lsn()        AS escrito,
       pg_current_wal_flush_lsn()  AS sincronizado,
       pg_walfile_name(pg_current_wal_lsn()) AS segmento_actual;
```

### 6.2. WAL generado por una operación

```sql
SELECT pg_current_wal_lsn() AS antes \gset
UPDATE app.precios SET importe = importe * 1.02 WHERE categoria = 'A';
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'antes')) AS wal_generado;
```

```sql
EXPLAIN (ANALYZE, WAL) UPDATE app.precios SET importe = importe * 1.02 WHERE categoria = 'A';
--   WAL: records=412203 fpi=18022 bytes=201331022
```

### 6.3. Composición del WAL por tipo de registro (15+)

```sql
CREATE EXTENSION IF NOT EXISTS pg_walinspect;
SELECT "resource_manager/record_type" AS tipo, count, round(count_percentage, 1) AS pct_registros,
       pg_size_pretty(combined_size::bigint) AS tamano, round(combined_size_percentage, 1) AS pct_tamano
FROM   pg_get_wal_stats('4A/00000000', '4A/40000000', per_record => true)
ORDER  BY combined_size DESC LIMIT 10;
```

```text
        tipo          |  count  | pct_registros |  tamano  | pct_tamano
----------------------+---------+---------------+----------+-----------
 Heap/UPDATE          | 3120044 |          41.2 | 412 MB   |       40.3
 XLOG/FPI_FOR_HINT    |   82011 |           1.1 | 301 MB   |       29.4
 Btree/INSERT_LEAF    | 2410221 |          31.8 | 160 MB   |       15.6
 Heap/HOT_UPDATE      |  901233 |          11.9 |  62 MB   |        6.1
```

Lectura: casi un 30 % del WAL son imágenes de página por bits de pista (sumas de verificación activas tras una carga): un `VACUUM` tras la carga lo habría evitado.

### 6.4. `pg_waldump` de un segmento

```bash
pg_waldump --path=$PGDATA/pg_wal --start=4A/1B2C3D40 --limit=5
pg_waldump --stats=record $PGDATA/pg_wal/000000010000004A0000001B
```

### 6.5. Carga con confirmación asíncrona

```sql
BEGIN;
SET LOCAL synchronous_commit = off;
INSERT INTO staging.eventos SELECT ... ;      -- la confirmación no espera el fsync
COMMIT;
```

### 6.6. Latencia de sincronización del almacenamiento

```bash
pg_test_fsync -f /var/lib/postgresql/17/main/pg_wal/test.out
# compara fdatasync, open_datasync, fsync... en operaciones por segundo
```

---

## 7. Enfoque profesional DBA

- **Entender el LSN**, los segmentos y la estructura de los registros para leer `pg_waldump`/`pg_walinspect` y los mensajes de replicación y recuperación.
- **Conocer el camino de inserción y sincronización** para interpretar `WALInsert`, `WALWrite` y `WALSync`.
- **Medir el volumen de WAL** por consulta y por tipo de registro, e identificar sus orígenes (imágenes completas, actualizaciones no HOT, bits de pista, reescrituras).
- **Reducir el WAL** donde sea posible (espaciado de *checkpoints*, compresión, HOT, lotes, `VACUUM` tras cargas, tablas sin registro para datos intermedios).
- **Usar `synchronous_commit` selectivamente** para procesos cuya pérdida parcial es aceptable.
- **Ubicar el WAL** en almacenamiento de baja latencia y medirlo con `pg_test_fsync`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `fsync = off` | Corrupción tras una caída | Nunca en producción |
| `synchronous_commit = off` global | Pérdida de confirmaciones recientes | Solo por transacción o rol |
| `wal_buffers` pequeño con mucha escritura | `wal_buffers_full` y esperas | Valor automático o mayor |
| WAL en el mismo almacenamiento que los datos | Latencia de confirmación | Volumen separado de baja latencia |
| Tablas sin registro para datos importantes | Pérdida tras una caída; no replicadas | Solo datos regenerables |
| `wal_level = minimal` | Sin archivado ni réplicas | `replica` en producción |
| Inspeccionar WAL con `pg_waldump` en segmentos en uso | Lecturas parciales | Segmentos completos o `pg_walinspect` |
| Ignorar el volumen de WAL | Réplicas retrasadas, archivado saturado, copias grandes | Medir y reducir |

---

## 9. Resumen conceptual

- El WAL es un flujo continuo identificado por el **LSN** (bytes), dividido en **segmentos** (16 MB por defecto) y páginas de 8 KB.
- Cada **registro** tiene una cabecera con XID, puntero al anterior, **gestor de recursos** y **CRC**, referencias a bloques (con **imágenes completas** opcionales) y datos; cada gestor sabe **reproducir** sus registros.
- La **inserción** usa 8 *insertion locks* y una reserva de posición serializada; los registros se copian a **`wal_buffers`**.
- **`XLogWrite`/`XLogFlush`** escriben y sincronizan con `WALWriteLock`, con **confirmación agrupada** natural; el ***walwriter*** sincroniza periódicamente; **`synchronous_commit`** decide a qué espera el `COMMIT`.
- **`wal_level`** determina la información registrada; las tablas sin registro y temporales no generan WAL de datos.
- El volumen se mide con **`pg_stat_wal`**, `EXPLAIN (WAL)`, `pg_stat_statements`, **`pg_waldump`** y **`pg_walinspect`**, y se reduce actuando sobre imágenes completas, actualizaciones no HOT, bits de pista y reescrituras.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/17/wal.html)
- [PostgreSQL 17 — WAL Internals](https://www.postgresql.org/docs/17/wal-internals.html)
- [PostgreSQL 17 — WAL Configuration](https://www.postgresql.org/docs/17/wal-configuration.html)
- [PostgreSQL 17 — Asynchronous Commit](https://www.postgresql.org/docs/17/wal-async-commit.html)
- [PostgreSQL 17 — pg_waldump](https://www.postgresql.org/docs/17/pgwaldump.html) y [pg_walinspect](https://www.postgresql.org/docs/17/pgwalinspect.html)
- [PostgreSQL — código fuente: `src/backend/access/transam/xlog.c`, `xloginsert.c`, `README`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/access/transam)

# Semana 39 · Día 4 — Performance Engineering: I/O

> **Módulo:** Performance Engineering
> **Tema:** I/O (entrada/salida de almacenamiento) como recurso de rendimiento en bases de datos
> **Motores de referencia:** PostgreSQL 16/17/18 y Oracle Database 19c / 23ai (las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **E/S** (*I/O, Input/Output*) de almacenamiento es el movimiento de datos entre la memoria del servidor y el almacenamiento persistente (discos, SSD, cabinas SAN, volúmenes en la nube). En una base de datos incluye:

- **Lecturas** de bloques de datos e índices que no están en memoria.
- **Escrituras** de bloques modificados (de forma diferida).
- **Escrituras del log de transacciones** (WAL en PostgreSQL, redo en Oracle), que son **síncronas con el commit**.
- E/S de **archivos temporales**, **archivado** de logs, **backups**, **replicación** y **mantenimiento**.

### 1.2 Importancia

- Es el recurso con **mayor latencia** del sistema: incluso el almacenamiento flash es cientos de veces más lento que la RAM.
- La **durabilidad** de las transacciones (la "D" de ACID) depende de que el log se escriba en almacenamiento persistente antes de confirmar el commit: la latencia de escritura del log es parte del tiempo de cada transacción.
- Muchos problemas de rendimiento "de base de datos" son en realidad problemas de E/S: almacenamiento compartido saturado, límites de IOPS en la nube, configuración incorrecta del sistema de archivos.
- La E/S es la consecuencia de lo estudiado en el día 3: lo que no cabe en memoria se convierte en E/S.

### 1.3 Contexto

Este tema enlaza memoria (qué evita la E/S), CPU (la E/S también consume CPU de kernel) y el próximo tema, cuellos de botella, donde la E/S es uno de los candidatos más frecuentes.

---

## 2. Fundamentos y conceptos

### 2.1 Las tres métricas de la E/S

| Métrica | Definición | Relevancia |
|---|---|---|
| **IOPS** | Operaciones de E/S por segundo | Cargas con muchas operaciones pequeñas y aleatorias (OLTP) |
| **Throughput / ancho de banda** | MB/s transferidos | Lecturas o escrituras grandes y secuenciales (escaneos, backups, carga masiva) |
| **Latencia** | Tiempo por operación (ms o µs) | Lo que percibe cada sesión; el mejor indicador de saturación |

Se relacionan así:

```text
Throughput = IOPS × Tamaño medio de operación
```

10.000 IOPS de 8 kB = ~80 MB/s; 1.000 IOPS de 1 MB = ~1.000 MB/s. Un mismo sistema puede estar limitado por IOPS en una carga y por throughput en otra.

### 2.2 Profundidad de cola y ley de Little

La **profundidad de cola** (*queue depth*) es el número de operaciones de E/S pendientes simultáneamente. Por la ley de Little:

```text
Operaciones en vuelo = IOPS × Latencia
```

- Un dispositivo NVMe puede atender cientos de operaciones en paralelo: para aprovechar sus IOPS se necesita **concurrencia** (varias operaciones en vuelo).
- Una sola sesión que lee bloque a bloque esperando cada respuesta (profundidad 1) está limitada por la latencia: con 0,2 ms por lectura, como máximo ~5.000 lecturas/s, aunque el dispositivo soporte 500.000 IOPS.
- Por eso existen la **E/S asíncrona** y la **lectura anticipada** (*prefetch*): permiten tener varias peticiones en vuelo desde un mismo proceso.

### 2.3 Patrones de acceso

| Patrón | Ejemplos en una base de datos |
|---|---|
| **Lectura aleatoria pequeña** | Acceso por índice a filas concretas (OLTP) |
| **Lectura secuencial grande** | Full table scan, backups, consultas analíticas |
| **Escritura secuencial pequeña y síncrona** | WAL / redo en cada commit |
| **Escritura aleatoria diferida** | Checkpoints, background writer, DBWn |
| **Lectura/escritura secuencial temporal** | Sorts y hashes que desbordan memoria |

El log de transacciones tiene un patrón muy distinto al de los datos: es pequeño, secuencial y **sensible a la latencia**. Por eso se recomienda a menudo separarlo físicamente o, al menos, garantizar que su latencia no se vea afectada por la E/S de datos.

### 2.4 Tecnologías de almacenamiento

| Tecnología | Latencia típica de lectura aleatoria | Características |
|---|---|---|
| Disco mecánico (HDD) | 5–10 ms | ~100–200 IOPS por disco; bueno en secuencial |
| SSD SATA/SAS | ~0,1–0,2 ms | Decenas de miles de IOPS |
| SSD NVMe local | ~0,02–0,1 ms | Cientos de miles de IOPS, colas paralelas |
| Cabina SAN all-flash | ~0,2–1 ms | Añade red (FC/iSCSI) y controladoras; compartida |
| NAS / NFS | Variable | Depende de la red y del servidor NFS |
| Volúmenes en la nube | ~0,5–2 ms (según tipo) | IOPS y throughput **limitados y facturados** por volumen e instancia |

Los valores son órdenes de magnitud orientativos; cada sistema debe medirse.

### 2.5 Pila de E/S en Linux

```text
Proceso de base de datos
        │  read()/pread()/write()/io_submit()/io_uring
        ▼
Sistema de archivos (XFS, ext4)  ──►  Page cache (si E/S con buffer)
        │
        ▼
Capa de bloques: planificador de E/S (none, mq-deadline, ...)
        │
        ▼
Device mapper / LVM / multipath / RAID software
        │
        ▼
Controlador (NVMe, SCSI, HBA) ──► red de almacenamiento ──► cabina / disco
```

Cada capa añade latencia y posibilidades de limitación. Un problema de E/S puede estar en cualquiera de ellas.

### 2.6 E/S con buffer vs E/S directa

- **E/S con buffer:** las lecturas y escrituras pasan por el page cache del sistema operativo. Las escrituras regresan rápido (quedan en memoria) y el kernel las escribe después; la durabilidad exige llamar a **`fsync()`** (o abrir con flags de sincronización).
- **E/S directa (`O_DIRECT`):** se evita el page cache; los datos van directamente entre la memoria del proceso y el dispositivo. La base de datos gestiona su propia caché.

### 2.7 Síncrono vs asíncrono

- **Síncrona:** el proceso emite una operación y queda bloqueado hasta que termina.
- **Asíncrona:** el proceso emite varias operaciones y recoge los resultados después, manteniendo la cola llena.

### 2.8 Durabilidad y cachés de escritura

Una escritura se considera duradera cuando el dispositivo confirma que está en medio persistente. Las cabinas y controladoras usan **caché de escritura con batería o memoria no volátil**, que permite confirmar rápido sin perder durabilidad. Una caché de escritura **volátil** que confirma sin persistir rompe la durabilidad: ante un corte de energía se pierden transacciones confirmadas o se corrompen datos.

---

## 3. Arquitectura: quién hace E/S en una base de datos

### 3.1 Flujo general de lectura

1. Una sesión necesita un bloque.
2. Si está en la caché del motor → lectura lógica, sin E/S.
3. Si no → lectura física: la sesión emite la E/S y espera (o la emite un proceso auxiliar en modo asíncrono).
4. El bloque se coloca en la caché (o en memoria privada si es una lectura directa).

### 3.2 Flujo general de escritura (patrón WAL / redo)

Los dos motores siguen el principio **Write-Ahead Logging**: el registro del cambio se persiste **antes** que el bloque de datos.

1. La sesión modifica el bloque **en memoria** (queda "sucio").
2. Genera un registro de log que describe el cambio en el buffer de log.
3. Al hacer **commit**, el log hasta ese punto se escribe y sincroniza en disco. **Esta es la única E/S que la sesión espera obligatoriamente** para confirmar.
4. Los bloques sucios se escriben después, en segundo plano (checkpoints, procesos escritores).
5. Ante una caída, la recuperación reaplica el log sobre los bloques de datos.

**Consecuencia:** la latencia de commit depende de la latencia de escritura del log; el volumen de escritura de datos se reparte en el tiempo.

### 3.3 Procesos de E/S

| Función | PostgreSQL | Oracle |
|---|---|---|
| Escribir log en commit | El propio backend (`XLogFlush`) o **walwriter** | **LGWR** |
| Escribir bloques sucios en segundo plano | **background writer** | **DBWn** |
| Checkpoints | **checkpointer** | **CKPT** (coordina) + DBWn (escribe) |
| Archivado de log | **archiver** (`archive_command` / `archive_library`) | **ARCn** |
| Lectura de datos | Backends; desde PG 18 también **I/O workers** (`io_method = worker`) | Procesos servidores; procesos de ejecución paralela |
| Envío a réplicas | **walsender** | **LNSn / TTnn** (Data Guard, según versión) |

---

## 4. E/S en PostgreSQL

### 4.1 Modelo de E/S

- PostgreSQL usa tradicionalmente **E/S con buffer** del sistema operativo: los archivos de datos se leen y escriben a través del page cache, y la durabilidad se garantiza con `fsync()` en los checkpoints y en el WAL.
- Cada tabla/índice se almacena en archivos (segmentos de 1 GB) bajo el directorio de datos; el WAL en `pg_wal/` en segmentos de 16 MB por defecto.
- Las lecturas de datos eran tradicionalmente **síncronas**, apoyándose en la lectura anticipada del kernel para escaneos secuenciales y en `posix_fadvise` (controlado por `effective_io_concurrency`) para bitmap heap scans.

### 4.2 E/S asíncrona en PostgreSQL 18

PostgreSQL 18 introdujo un **subsistema de E/S asíncrona** para lecturas:

| `io_method` | Funcionamiento |
|---|---|
| `sync` | Comportamiento clásico síncrono |
| `worker` (por defecto) | Procesos **I/O workers** (`io_workers`) ejecutan las lecturas en nombre de los backends |
| `io_uring` | Usa la interfaz `io_uring` de Linux (si el sistema la soporta y PostgreSQL se compiló con ella) |

Se aplica en esta versión a lecturas como escaneos secuenciales, bitmap heap scans y VACUUM; las escrituras siguen el camino tradicional. Permite mantener más lecturas en vuelo por backend y aprovechar mejor almacenamiento de baja latencia y alta concurrencia, especialmente en la nube. Al ser reciente, conviene revisar las notas de versión y el comportamiento con la carga real.

### 4.3 WAL y commit

```ini
# postgresql.conf — parámetros de WAL relacionados con E/S (valores ilustrativos)
wal_level               = replica
synchronous_commit      = on        # esperar a que el WAL esté en disco al confirmar
wal_sync_method         = fdatasync # método de sincronización (el defecto depende de la plataforma)
wal_compression         = lz4       # comprime las imágenes completas de páginas (PG 15+: pglz, lz4, zstd)
full_page_writes        = on
commit_delay            = 0
wal_buffers             = -1
```

**Qué representan:**

- `synchronous_commit = on`: cada commit espera a que su WAL esté en disco. Con `off`, el commit regresa antes y el WAL se escribe poco después: menor latencia a costa de **perder las últimas transacciones confirmadas** si el servidor cae (sin corrupción). Puede fijarse por transacción para cargas que lo toleran.
- `full_page_writes`: tras cada checkpoint, la primera modificación de una página escribe la **página completa** en el WAL, para protegerse de escrituras parciales. Por eso el volumen de WAL aumenta justo después de cada checkpoint, y por eso checkpoints más espaciados generan menos WAL.
- `wal_compression`: reduce el volumen de esas imágenes completas a cambio de CPU.
- `commit_delay`: permite agrupar varios commits en un mismo flush (*group commit*) en sistemas con mucha concurrencia.

### 4.4 Checkpoints

Un **checkpoint** escribe todos los bloques sucios y marca un punto a partir del cual la recuperación puede empezar.

```ini
checkpoint_timeout           = 15min   # máximo tiempo entre checkpoints
max_wal_size                 = 16GB    # WAL que dispara un checkpoint si se alcanza antes
checkpoint_completion_target = 0.9     # repartir las escrituras en el 90 % del intervalo (valor por defecto desde PG 14)
log_checkpoints              = on      # por defecto on desde PG 15
```

**Funcionamiento:** el checkpointer reparte la escritura de bloques sucios a lo largo del intervalo para evitar picos de E/S. Si los checkpoints ocurren por volumen de WAL (*requested*) en lugar de por tiempo (*timed*), `max_wal_size` es pequeño para la carga: se producen checkpoints frecuentes, más E/S y más WAL por `full_page_writes`.

### 4.5 Métricas de E/S

| Vista / parámetro | Información |
|---|---|
| **`track_io_timing`** | Activa la medición de tiempos de E/S (con coste bajo en la mayoría de plataformas; comprobar con `pg_test_timing`) |
| **`pg_stat_io`** (PG 16+) | E/S por tipo de backend, objeto y contexto: lecturas, escrituras, extensiones, `fsync`, aciertos, expulsiones, tiempos. En PG 18 incorpora columnas de bytes y estadísticas de WAL |
| **`pg_stat_database`** | `blks_read`, `blk_read_time`, `blk_write_time`, `temp_bytes` |
| **`pg_stat_statements`** | `shared_blks_read`, `shared_blks_written`, `temp_blks_*`, tiempos de lectura/escritura por sentencia (con `track_io_timing`) |
| **`pg_stat_checkpointer`** (PG 17+) / **`pg_stat_bgwriter`** | Checkpoints por tiempo y por petición, buffers escritos, tiempos de escritura y sincronización |
| **`pg_stat_wal`** (PG 14+) | Registros, bytes y full page images de WAL |
| **`pg_statio_user_tables` / `_indexes`** | Lecturas y aciertos por objeto |
| **Wait events tipo `IO`** | `DataFileRead`, `WALWrite`, `WALSync`, `BufFileRead`, etc., en `pg_stat_activity` |

### 4.6 Ejemplos ilustrativos (PostgreSQL)

#### Quién hace E/S y cuánto tarda (PG 16+)

```sql
SELECT backend_type, object, context,
       reads, round(read_time::numeric, 0)   AS read_ms,
       round((read_time / NULLIF(reads, 0))::numeric, 3) AS ms_por_lectura,
       writes, round(write_time::numeric, 0) AS write_ms,
       fsyncs
FROM   pg_stat_io
WHERE  reads > 0 OR writes > 0
ORDER  BY reads + writes DESC;
```

**Qué representa:** la E/S agrupada por tipo de proceso (client backend, checkpointer, background writer, autovacuum worker...), objeto (relación, temporal; WAL en PG 18) y contexto (normal, bulkread, bulkwrite, vacuum). Permite ver, por ejemplo, si son los **backends** quienes escriben bloques sucios (`writes` de `client backend` en contexto `normal`), lo que indica que el background writer y el checkpointer no dan abasto y las sesiones pagan esa latencia. Los tiempos requieren `track_io_timing = on`.

#### Checkpoints solicitados frente a programados (PG 17+)

```sql
SELECT num_timed,
       num_requested,
       round(100.0 * num_requested / NULLIF(num_timed + num_requested, 0), 1) AS pct_solicitados,
       buffers_written,
       round(write_time::numeric / 1000, 0) AS write_seg,
       round(sync_time::numeric  / 1000, 0) AS sync_seg
FROM   pg_stat_checkpointer;
```

**Interpretación:** un porcentaje alto de checkpoints solicitados indica que `max_wal_size` se alcanza antes que `checkpoint_timeout`. Un `sync_time` elevado indica que las llamadas `fsync` tardan: el almacenamiento tiene dificultades para absorber las escrituras acumuladas. En versiones anteriores a PG 17, columnas equivalentes están en `pg_stat_bgwriter` (`checkpoints_timed`, `checkpoints_req`, etc.).

#### Sentencias que más leen del almacenamiento

```sql
SELECT queryid, calls,
       shared_blks_read,
       round(shared_blk_read_time::numeric, 0)  AS read_ms,
       temp_blks_written,
       round(total_exec_time::numeric, 0)       AS total_ms
FROM   pg_stat_statements
ORDER  BY shared_blks_read DESC
LIMIT  10;
```

**Qué representa:** las sentencias que más bloques traen desde fuera de `shared_buffers` y cuánto tiempo pasan esperando esas lecturas. En PG 17 las columnas `blk_read_time` se renombraron a `shared_blk_read_time` / `local_blk_read_time`; en versiones anteriores se usa `blk_read_time`.

#### Planes con información de E/S

```text
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM pedidos WHERE fecha >= '2026-01-01';

 Bitmap Heap Scan on pedidos  (actual time=12.3..1840.6 rows=412000 loops=1)
   Recheck Cond: (fecha >= '2026-01-01'::date)
   Heap Blocks: exact=98200
   Buffers: shared hit=2100 read=97400
   I/O Timings: shared read=1610.2
   ->  Bitmap Index Scan on pedidos_fecha_idx  (actual time=10.1..10.1 rows=412000 loops=1)
```

**Interpretación:** de 1.840 ms, 1.610 ms fueron espera de lectura de 97.400 bloques (~0,017 ms por bloque, lo que sugiere que muchos venían del page cache o de un almacenamiento muy rápido). La consulta es I/O-bound: las palancas son mantener esos datos en caché, reducir los bloques necesarios (índice más selectivo, particionamiento por fecha) o mejorar la concurrencia de lectura.

#### Generación de WAL

```sql
SELECT wal_records, wal_fpi, pg_size_pretty(wal_bytes) AS wal_total, stats_reset
FROM   pg_stat_wal;
```

**Qué representa:** `wal_fpi` (*full page images*) frente a `wal_records` indica qué fracción del WAL proviene de imágenes completas de páginas. Si es alta, espaciar checkpoints o activar `wal_compression` puede reducir mucho el volumen de escritura.

### 4.7 Planificador y coste de E/S

El planificador de PostgreSQL estima el coste de E/S con `seq_page_cost` (1.0 por defecto) y `random_page_cost` (4.0 por defecto). Los valores por defecto reflejan discos mecánicos; en almacenamiento SSD/NVMe, o cuando el working set cabe en memoria, es habitual reducir `random_page_cost` (por ejemplo, a 1.1–1.5) para que el planificador no infravalore los accesos por índice. `effective_io_concurrency` indica cuántas lecturas concurrentes puede soportar el almacenamiento para los mecanismos de prefetch.

---

## 5. E/S en Oracle Database

### 5.1 Modelo de E/S

- Oracle gestiona su propia caché (buffer cache) y suele configurarse con **E/S directa y asíncrona**:
  - En sistemas de archivos: `FILESYSTEMIO_OPTIONS = SETALL` (directa + asíncrona) y `DISK_ASYNCH_IO = TRUE`.
  - Con **ASM** (*Automatic Storage Management*): E/S directa sobre dispositivos de bloque gestionados por Oracle, con **striping** (reparto de datos en todos los discos del grupo) y **mirroring** opcional.
- **Lecturas de un solo bloque** para accesos por índice y **lecturas multibloque** para escaneos (tamaño controlado por `DB_FILE_MULTIBLOCK_READ_COUNT`, que por defecto Oracle ajusta automáticamente al tamaño de E/S óptimo de la plataforma).
- **Direct path reads/writes:** operaciones que leen o escriben directamente entre el disco y la PGA, sin pasar por el buffer cache (escaneos grandes en serie o paralelos, cargas directas, temporales).

### 5.2 Procesos de escritura

- **LGWR** escribe el redo log buffer en los **online redo logs** en cada commit (y en otras condiciones). La sesión que hace commit espera en **`log file sync`**.
- **DBWn** escribe bloques sucios de forma diferida y asíncrona.
- **CKPT** actualiza las cabeceras de archivos y el control file en los checkpoints.
- **ARCn** copia los redo logs llenos al destino de archivado (normalmente la FRA).

Los redo logs online deben dimensionarse para que los **cambios de log** (*log switches*) no sean demasiado frecuentes: un objetivo habitual es del orden de pocos cambios por hora en el pico. Si LGWR necesita reutilizar un grupo cuyo checkpoint no ha terminado o que no se ha archivado, las sesiones esperan en `log file switch (checkpoint incomplete)` o `log file switch (archiving needed)`.

### 5.3 Eventos de espera de E/S

| Evento | Significado | Interpretación habitual |
|---|---|---|
| **`db file sequential read`** | Lectura de un solo bloque hacia el buffer cache | Accesos por índice, lecturas de undo; latencia típica de flash < 1 ms |
| **`db file scattered read`** | Lectura multibloque hacia el buffer cache | Full scans o index fast full scans que pasan por la caché |
| **`db file parallel read`** | Varias lecturas de bloque individual emitidas en paralelo | Prefetch de bloques de tabla a partir de un índice |
| **`direct path read`** | Lectura directa a la PGA | Escaneos grandes, paralelos o serial direct path |
| **`direct path read temp` / `write temp`** | Lectura/escritura de segmentos temporales | Sorts y hashes que desbordan la PGA |
| **`log file sync`** | La sesión espera la confirmación de LGWR en el commit | Incluye E/S de redo + CPU y planificación de LGWR + coordinación |
| **`log file parallel write`** | LGWR escribiendo el redo | La parte de E/S pura de `log file sync` |
| **`db file parallel write`** | DBWn escribiendo bloques | Evento de fondo; si es lento, puede generar `free buffer waits` |
| **`free buffer waits`** | No hay buffers libres; se espera a DBWn | DBWn no da abasto o caché demasiado pequeña |
| **`log file switch (...)`** | Espera en el cambio de redo log | Redo logs pequeños, archivado lento, checkpoints lentos |
| **`control file parallel write` / `sequential read`** | E/S del control file | Normalmente bajo; alto si hay muchos log switches o consultas a vistas que leen el control file |

**Diagnóstico clave del commit:** si `log file sync` es mucho mayor que `log file parallel write`, el problema no es solo la E/S del redo: puede ser CPU (LGWR no consigue CPU), commits excesivamente frecuentes (commit por fila) u otras causas de coordinación.

### 5.4 Ejemplos ilustrativos (Oracle)

#### Latencia media de los principales eventos de E/S

```sql
SELECT event,
       total_waits,
       ROUND(time_waited_micro / 1e6, 1)                         AS seg_esperados,
       ROUND(time_waited_micro / NULLIF(total_waits, 0) / 1000, 2) AS ms_medio
FROM   v$system_event
WHERE  event IN ('db file sequential read', 'db file scattered read',
                 'direct path read', 'direct path read temp',
                 'log file sync', 'log file parallel write',
                 'db file parallel write', 'free buffer waits')
ORDER  BY time_waited_micro DESC;
```

**Qué representa:** acumulados desde el arranque. Una media puede esconder colas largas: por eso se complementa con histogramas.

#### Distribución de latencias

```sql
SELECT event, wait_time_milli AS hasta_ms, wait_count
FROM   v$event_histogram
WHERE  event IN ('db file sequential read', 'log file parallel write')
ORDER  BY event, wait_time_milli;
```

**Interpretación:** `WAIT_TIME_MILLI` es el límite superior de cada cubeta (1, 2, 4, 8... ms). En almacenamiento flash sano, la mayoría de lecturas de un bloque deben caer en la primera cubeta; un "cola" significativa en 16–64 ms indica saturación o problemas intermitentes del almacenamiento. Desde 12c existe además `V$EVENT_HISTOGRAM_MICRO` con resolución de microsegundos.

#### E/S por función de la base de datos

```sql
SELECT function_name,
       small_read_reqs, large_read_reqs,
       small_write_reqs, large_write_reqs,
       small_read_megabytes + large_read_megabytes   AS read_mb,
       small_write_megabytes + large_write_megabytes AS write_mb,
       number_of_waits,
       wait_time
FROM   v$iostat_function
ORDER  BY read_mb + write_mb DESC;
```

**Qué representa:** reparto de la E/S entre funciones (Buffer Cache Reads, Direct Reads, Direct Writes, DBWR, LGWR, ARCH, RMAN, Data Pump, etc.). Responde a preguntas como "¿cuánta E/S consume el backup?" o "¿la E/S viene de lecturas directas de consultas analíticas o del buffer cache?". Su histórico está en `DBA_HIST_IOSTAT_FUNCTION`.

#### E/S por archivo de datos

```sql
SELECT d.name AS archivo,
       f.small_read_reqs,
       ROUND(f.small_read_servicetime / NULLIF(f.small_read_reqs, 0), 2) AS ms_lectura_pequena,
       f.large_read_reqs,
       f.small_write_reqs
FROM   v$iostat_file f
JOIN   v$datafile   d ON d.file# = f.file_no
WHERE  f.filetype_name = 'Data File'
ORDER  BY f.small_read_reqs DESC
FETCH  FIRST 15 ROWS ONLY;
```

**Propósito:** detectar archivos (y por tanto discos o LUNs) con más actividad o mayor latencia; útil cuando no se usa ASM o cuando los archivos residen en volúmenes distintos.

#### Frecuencia de cambios de redo log

```sql
SELECT TO_CHAR(first_time, 'YYYY-MM-DD HH24') AS hora,
       COUNT(*)                              AS cambios_de_log
FROM   v$log_history
WHERE  first_time > SYSDATE - 2
GROUP  BY TO_CHAR(first_time, 'YYYY-MM-DD HH24')
ORDER  BY hora;
```

**Interpretación:** decenas de cambios por hora en el pico indican redo logs pequeños para el volumen de redo: más checkpoints, más E/S de control file y riesgo de esperas `log file switch`. Se corrige con grupos de redo log más grandes.

#### Calibración de E/S

```sql
-- Genera carga intensa sobre el almacenamiento: solo en ventanas controladas
SET SERVEROUTPUT ON
DECLARE
  l_max_iops  PLS_INTEGER;
  l_max_mbps  PLS_INTEGER;
  l_latency   PLS_INTEGER;
BEGIN
  DBMS_RESOURCE_MANAGER.CALIBRATE_IO(
    num_physical_disks => 20,
    max_latency        => 10,
    max_iops           => l_max_iops,
    max_mbps           => l_max_mbps,
    actual_latency     => l_latency);
  DBMS_OUTPUT.PUT_LINE('IOPS=' || l_max_iops || ' MBPS=' || l_max_mbps ||
                       ' Latencia=' || l_latency);
END;
/
```

**Qué representa:** Oracle genera una carga de E/S de lectura sobre los archivos de datos para estimar las IOPS máximas (con la latencia indicada), el throughput máximo y la latencia real. Requiere E/S asíncrona y privilegios administrativos; los resultados se guardan en `DBA_RSRC_IO_CALIBRATE` y los usa, entre otros, el cálculo automático del grado de paralelismo. Es una medida de capacidad, no una herramienta de monitorización.

---

## 6. Conceptos técnicos importantes

### 6.1 Amplificación de escritura

Una modificación lógica de pocos bytes puede generar:

1. Registro en el log de transacciones (WAL/redo), más una imagen completa de página en PostgreSQL tras el checkpoint.
2. Escritura del bloque de datos completo (8 kB) en el checkpoint.
3. Escritura de cada índice afectado.
4. Undo (Oracle) y su propio redo.
5. Archivado del log, envío a réplicas, backups de archivados.
6. En el almacenamiento: paridad RAID, copia en cabina, recolección de basura del SSD.

Por eso el volumen de escritura física suele ser muchas veces el volumen de datos modificados.

### 6.2 RAID y striping

| Nivel | Características | Uso en bases de datos |
|---|---|---|
| **RAID 0** | Striping sin redundancia | No para producción |
| **RAID 1 / 10** | Espejo (+ striping) | Recomendado para datos y log: buen rendimiento de escritura |
| **RAID 5 / 6** | Paridad distribuida | Mayor coste de escritura (*write penalty*): cada escritura pequeña implica leer y escribir paridad; aceptable en cabinas con caché, desaconsejado para cargas intensivas de escritura en RAID software |

El principio **SAME** (*Stripe And Mirror Everything*) recomendado históricamente por Oracle, y aplicado por ASM, reparte toda la E/S sobre todos los discos para evitar puntos calientes.

### 6.3 Sistemas de archivos y opciones de montaje

- En Linux, **XFS** y **ext4** son las opciones habituales.
- `noatime` evita actualizar la hora de último acceso en cada lectura.
- Para PostgreSQL es esencial que el sistema de archivos y el almacenamiento **respeten `fsync`**; desactivar las barreras de escritura sin caché protegida pone en riesgo la integridad.
- El **planificador de E/S** del kernel para dispositivos NVMe suele ser `none`; para otros, `mq-deadline`.

### 6.4 %util de iostat: una métrica engañosa

`%util` indica el porcentaje de tiempo con al menos una operación en curso. Para un disco mecánico (una operación a la vez) se aproxima a la saturación; para SSD, NVMe y LUNs de cabina, que procesan muchas operaciones en paralelo, un 100 % de `%util` **no implica saturación**. Las métricas fiables son la **latencia** (`r_await`, `w_await`) y la **cola media** (`aqu-sz`) frente a la capacidad conocida.

```bash
iostat -x -m 5
# Device  r/s     w/s    rMB/s  wMB/s  r_await  w_await  aqu-sz  %util
# nvme0n1 8200.0  2100.0 64.1   48.3   0.18     0.05     1.6     99.8
```

**Interpretación:** este dispositivo NVMe muestra `%util` casi al 100 % pero con latencias de lectura de 0,18 ms y escritura de 0,05 ms: está trabajando, no saturado.

### 6.5 Nube: límites de IOPS y throughput

- Los volúmenes tienen IOPS y MB/s aprovisionados o asociados a su tamaño.
- La **instancia** tiene su propio límite de ancho de banda hacia el almacenamiento: un volumen de 64.000 IOPS en una instancia pequeña no entregará esas IOPS.
- Algunos tipos tienen **créditos de ráfaga**; al agotarse, el rendimiento cae al nivel base.
- Al alcanzar el límite, el proveedor **limita** (*throttling*): la latencia sube bruscamente sin que el sistema operativo vea un dispositivo "ocupado" en el sentido clásico.
- Las métricas del proveedor (operaciones en cola, porcentaje de límite consumido) son imprescindibles.

### 6.6 Herramientas de medición del almacenamiento

- **`fio`:** herramienta estándar en Linux para medir IOPS, throughput y latencia con patrones configurables (tamaño de bloque, aleatorio/secuencial, profundidad de cola, E/S directa).
- **`pg_test_fsync`** (PostgreSQL): mide la velocidad de los distintos métodos de sincronización del WAL en el almacenamiento real.
- **`DBMS_RESOURCE_MANAGER.CALIBRATE_IO`** (Oracle): estimación desde la propia base de datos.

Medir el almacenamiento **antes** de poner una base de datos en producción proporciona una línea base para comparar cuando aparezcan problemas.

```bash
# Ejemplo ilustrativo de fio: lecturas aleatorias de 8 kB, E/S directa, 32 operaciones en vuelo
fio --name=randread8k --filename=/u02/testfile --size=20G \
    --rw=randread --bs=8k --direct=1 --ioengine=libaio \
    --iodepth=32 --numjobs=4 --runtime=120 --time_based --group_reporting
```

**Qué representa:** un patrón similar a lecturas de bloque de una base de datos OLTP. Debe ejecutarse sobre un archivo de prueba, nunca sobre archivos o dispositivos de la base de datos.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Modelo de E/S de datos | Con buffer (page cache) + `fsync`; E/S asíncrona de lectura desde PG 18 | Directa y asíncrona (`SETALL`, ASM) |
| Gestor de volúmenes propio | No; depende del SO (LVM, RAID) | ASM |
| Log de transacciones | WAL en `pg_wal/`, segmentos de 16 MB por defecto | Online redo logs (grupos y miembros) + archivados |
| Espera de commit | Wait events `WALWrite` / `WALSync` | `log file sync` / `log file parallel write` |
| Protección contra escrituras parciales | `full_page_writes` (imágenes completas en WAL) | Mecanismos propios de bloque (no usa imágenes completas en redo de forma general) |
| Escritura diferida | background writer + checkpointer | DBWn + CKPT |
| Métricas de E/S | `pg_stat_io`, `pg_stat_statements`, `track_io_timing` | `V$SYSTEM_EVENT`, `V$EVENT_HISTOGRAM`, `V$IOSTAT_*`, AWR |
| Lecturas que evitan la caché | Buffer rings para escaneos grandes (siguen pasando por shared_buffers) | Direct path reads a la PGA |
| Calibración | Herramientas externas (`fio`, `pg_test_fsync`) | `CALIBRATE_IO` + herramientas externas |

---

## 8. Enfoque profesional DBA

- **Conocer el almacenamiento:** tecnología, RAID, cabina, red de almacenamiento, límites cloud, caché de escritura protegida. Mantener una **línea base de rendimiento** medida.
- **Priorizar la latencia del log de transacciones:** es la E/S que cada commit espera. Vigilar `WALWrite`/`WALSync` (PostgreSQL) y `log file sync` frente a `log file parallel write` (Oracle).
- **Medir latencias, no solo volúmenes:** histogramas y percentiles, no solo medias.
- **Distinguir la fuente de la E/S:** consultas de usuario, checkpoints, autovacuum/estadísticas, backups, archivado, replicación. `pg_stat_io` y `V$IOSTAT_FUNCTION` responden a esta pregunta.
- **Reducir la E/S antes de comprarla:** índices adecuados, planes correctos, memoria suficiente para el working set, particionamiento, evitar el desbordamiento de sorts y hashes.
- **Suavizar picos:** checkpoints espaciados y repartidos, redo logs correctamente dimensionados, programación de backups y procesos batch fuera del pico.
- **Separar y aislar** cuando aporta valor: log en almacenamiento de baja latencia, temporales separados, backups hacia almacenamiento distinto.
- **Coordinar con el equipo de almacenamiento:** una LUN compartida con otras aplicaciones puede sufrir sus picos; las métricas de la cabina completan las del servidor.
- **No sacrificar la durabilidad sin una decisión explícita:** `synchronous_commit = off`, `fsync = off` (nunca en producción con datos valiosos) o cachés volátiles cambian las garantías del sistema.

---

## 9. Consideraciones técnicas

- **`%util` alto no significa saturación** en SSD/NVMe/cabinas.
- **Medias engañosas:** una media de 2 ms puede esconder un 1 % de operaciones de 200 ms que arruinan el p99 de la aplicación.
- **iowait de CPU** es un síntoma, no una medida de la E/S: puede ser bajo con E/S lenta si hay otra carga de CPU, y alto en sistemas ociosos con poca E/S.
- **El page cache** puede ocultar problemas de E/S en PostgreSQL hasta que el working set deja de caber en memoria.
- **Los checkpoints** provocan picos de escritura y, en PostgreSQL, aumentos temporales de WAL por full page writes.
- **El volumen de WAL/redo** determina el espacio de archivado, el ancho de banda de replicación y la duración de la recuperación.
- **Las réplicas también necesitan E/S suficiente** para aplicar el log al ritmo del primario; si no, el retraso de replicación crece.
- **Los backups** compiten por E/S con la carga productiva; las herramientas suelen permitir limitar su velocidad.
- **`fsync = off` en PostgreSQL** puede producir corrupción irrecuperable ante una caída; solo es aceptable en entornos desechables.
- **Dependencia de versión:** la E/S asíncrona de PostgreSQL 18, los nombres de columnas de `pg_stat_io` y `pg_stat_statements`, y los valores por defecto cambian entre versiones; contrastar con la documentación de la versión en uso.

---

## 10. Resumen conceptual

- La E/S es el recurso más lento; se caracteriza por **IOPS**, **throughput** y **latencia**, relacionados entre sí y con la profundidad de cola (ley de Little).
- Los motores siguen el principio **Write-Ahead Logging**: el commit espera solo la escritura del log; los bloques de datos se escriben después. La latencia del log es parte del tiempo de cada transacción.
- La concurrencia de E/S (asíncrona, prefetch, paralelismo) es necesaria para aprovechar el almacenamiento moderno.
- **PostgreSQL:** E/S con buffer y `fsync`, doble caché, checkpoints con full page writes, E/S asíncrona de lectura desde PG 18 (`io_method`); métricas en `pg_stat_io`, `pg_stat_checkpointer`, `pg_stat_wal`, `pg_stat_statements` con `track_io_timing`.
- **Oracle:** E/S directa y asíncrona, ASM, LGWR/DBWn/CKPT/ARCn; eventos `db file sequential read`, `direct path read`, `log file sync` vs `log file parallel write`, `free buffer waits`; métricas en `V$SYSTEM_EVENT`, `V$EVENT_HISTOGRAM`, `V$IOSTAT_FUNCTION` y AWR.
- Las métricas del sistema operativo deben interpretarse con cuidado (`%util`, iowait), y en la nube hay límites de volumen y de instancia.
- La mejor E/S es la que no se hace: memoria, índices y buenos planes reducen la E/S más que cualquier almacenamiento.

---

## 11. Referencias y documentación

### PostgreSQL

- [Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)
- [WAL Configuration (checkpoints)](https://www.postgresql.org/docs/current/wal-configuration.html)
- [Write Ahead Log — parámetros](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [Resource Consumption — Asynchronous Behavior / I/O](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [pg_stat_io](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)
- [Planner Cost Constants (random_page_cost)](https://www.postgresql.org/docs/current/runtime-config-query.html#RUNTIME-CONFIG-QUERY-CONSTANTS)
- [pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html)
- [PostgreSQL 18 Release Notes](https://www.postgresql.org/docs/18/release-18.html)

### Oracle Database

- [Oracle Database 19c Performance Tuning Guide — I/O Configuration and Design](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c Reference — Wait Events](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)
- [V$IOSTAT_FUNCTION (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-IOSTAT_FUNCTION.html)
- [V$EVENT_HISTOGRAM (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-EVENT_HISTOGRAM.html)
- [Oracle Automatic Storage Management Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [DBMS_RESOURCE_MANAGER.CALIBRATE_IO](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_RESOURCE_MANAGER.html)
- [Oracle Database 19c Administrator's Guide — Managing the Redo Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-the-redo-log.html)

### Sistema operativo y herramientas

- [fio — Flexible I/O Tester (documentación)](https://fio.readthedocs.io/)
- [Linux kernel documentation — Block layer](https://docs.kernel.org/block/index.html)
- [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html)

# IOPS, caudal y medición del almacenamiento

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** la pila de almacenamiento de Linux, RAID, sistemas de archivos, planificadores de E/S, `iostat` (`r/s`, `w/s`, `await`, `%util`) y `pg_test_fsync`, en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md); los patrones de E/S de PostgreSQL (WAL, *checkpoints*, *background writer*), en [S29D1](S29D1_WAL.md), [S29D2](S29D2_CHECKPOINTS.md) y [S29D3](S29D3_BACKGROUND_WRITER.md); los de Oracle (*redo*, DBWn, lecturas), en [S31D2](S31D2_BUFFER_CACHE.md) y [S31D4](S31D4_REDO_BUFFER.md); ASM, en [S34D5](S34D5_ASM_FUNDAMENTOS.md); la latencia en general, en [S38D4](S38D4_LATENCIA.md). Este documento cierra la semana con la **capacidad del almacenamiento**: las magnitudes (**IOPS**, **caudal**, **latencia**, **tamaño de E/S**, **profundidad de cola**) y sus relaciones; los **patrones** de E/S de las bases de datos (aleatoria o secuencial, lectura o escritura, sincronizada o no); las características de cada **tipo de dispositivo** y de los **volúmenes en la nube** (IOPS aprovisionadas, ráfagas, límites de caudal y de instancia); la **medición sintética** con **`fio`** (parámetros, trabajos que imitan a la base de datos, interpretación de percentiles) y con herramientas de los motores (`pg_test_fsync`, `DBMS_RESOURCE_MANAGER.CALIBRATE_IO`, ORION, SLOB); la **medición en producción** desde la base de datos (`pg_stat_io`, `V$IOSTAT_*`, AWR); y el **dimensionamiento** de IOPS y caudal a partir de la carga. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c/23ai** en Linux.

---

## 1. Introducción

"¿Cuántas IOPS necesita esta base de datos?" es una pregunta habitual al comprar almacenamiento o elegir un tipo de volumen en la nube. Mal planteada, lleva a errores caros. Las IOPS sin el **tamaño** de la E/S, la **latencia** y la **profundidad de cola** a la que se midieron no significan nada:

- un dispositivo puede dar 500 000 IOPS de lectura aleatoria de 4 KB con 256 peticiones en cola, y solo 15 000 con una petición a la vez;
- puede dar 2 GB/s secuenciales y aun así tener una latencia de `fsync` de 3 ms que limita los `COMMIT`.

El DBA debe saber:

- traducir la carga de la base de datos a patrones de E/S;
- medir el almacenamiento con pruebas que imiten esos patrones;
- leer las métricas de E/S de los motores;
- dimensionar con margen.

---

## 2. Fundamentos y conceptos

### 2.1. Magnitudes y relaciones

| Magnitud | Definición |
| --- | --- |
| **IOPS** | Operaciones de E/S por segundo |
| **Caudal** (*throughput*, MB/s) | Bytes transferidos por segundo |
| **Tamaño de E/S** | Bytes por operación (8 KB en PostgreSQL; bloque o multibloque en Oracle; hasta 1 MB en lecturas secuenciales) |
| **Latencia** | Tiempo de cada operación (servicio + cola) |
| **Profundidad de cola** (QD) | Operaciones pendientes simultáneamente |

```text
Caudal = IOPS × tamaño de E/S              (20 000 IOPS × 8 KB ≈ 160 MB/s; 2 000 IOPS × 1 MB = 2 GB/s)
IOPS ≈ profundidad de cola / latencia      (ley de Little: QD 1 con 0,1 ms → 10 000 IOPS; QD 32 con 0,4 ms → 80 000)
```

| Consecuencia | Detalle |
| --- | --- |
| Un proceso con E/S síncrona (QD 1) | Sus IOPS están limitadas por la **latencia**: 1 / latencia |
| Muchas sesiones o E/S asíncrona | Más cola → más IOPS, hasta que la latencia empieza a crecer |
| Cifras de los fabricantes | Normalmente con 4 KB, QD alta y lectura aleatoria: no comparables con la carga real |

### 2.2. Patrones de E/S de las bases de datos

| Operación | PostgreSQL | Oracle | Patrón |
| --- | --- | --- | --- |
| Lectura por índice de datos fuera de caché | Lectura de 8 KB (`DataFileRead`) | `db file sequential read` (un bloque) | Aleatoria, pequeña, **sensible a la latencia** |
| Recorridos completos | Lecturas secuenciales (con lectura anticipada del SO; E/S combinada en la 17/18) | `db file scattered read`, `direct path read` (multibloque) | Secuencial, grande, **sensible al caudal** |
| Confirmación | Escritura y `fsync` del WAL (`WALSync`) | `log file parallel write` / `log file sync` | Secuencial, pequeña-mediana, **sincronizada**: latencia crítica |
| Escritura de datos | *Checkpointer*, *bgwriter*, procesos de servidor | DBWn (`db file parallel write`) | Aleatoria, asíncrona, en ráfagas |
| Temporales | Archivos temporales de ordenaciones y *hash* | `direct path read/write temp` | Secuencial, grande |
| Archivado y copias | Copia de segmentos de WAL; `pg_basebackup` | ARCn; RMAN | Secuencial, grande |

### 2.3. Tipos de dispositivo (órdenes de magnitud)

| Dispositivo | IOPS aleatorias 4–8 KB | Latencia típica | Caudal |
| --- | --- | --- | --- |
| HDD 7 200/15 000 rpm | 80–200 por disco | 5–15 ms | 150–250 MB/s secuencial |
| SSD SATA/SAS | Decenas de miles | 0,1–0,5 ms | 500 MB/s – 1 GB/s |
| **NVMe** local | Cientos de miles a más de un millón | 20–100 µs | 3–14 GB/s |
| Cabina SAN (SSD) | Cientos de miles en total, compartidas | 0,3–2 ms (más la red de almacenamiento) | Según puertos |
| Volúmenes de bloque en la nube | Según el tipo: **IOPS aprovisionadas** o proporcionales al tamaño, con límites | 0,5–3 ms habituales (red) | Límite por volumen y por **instancia** |

| Particularidades de la nube | Detalle |
| --- | --- |
| IOPS base y **ráfaga** | Algunos tipos acumulan créditos y permiten ráfagas temporales: las pruebas cortas sobreestiman |
| Límites de la instancia | El tipo de máquina limita IOPS y caudal totales hacia el almacenamiento, aunque los volúmenes permitan más |
| Tamaño de E/S contable | Las operaciones grandes pueden contar como varias IOPS |
| Discos locales efímeros | Muy rápidos, pero se pierden al detener la instancia |

---

## 3. Arquitectura y componentes

### 3.1. `fio`

| Parámetro | Significado |
| --- | --- |
| `--rw` | `randread`, `randwrite`, `randrw` (con `--rwmixread=70`), `read`, `write` |
| `--bs` | Tamaño de bloque (8k, 128k, 1m...) |
| `--iodepth` | Profundidad de cola por trabajo (con motor asíncrono) |
| `--numjobs` | Trabajos en paralelo (procesos) |
| `--ioengine` | `libaio`, `io_uring` (asíncronos), `psync`/`sync` (síncronos, QD 1 por trabajo) |
| `--direct=1` | Evitar la caché de páginas del SO (medir el dispositivo) |
| `--fsync=1` / `--fdatasync=1` | Sincronizar tras cada escritura (imitar el WAL/*redo*) |
| `--size`, `--filename`, `--directory` | Archivo de prueba (mayor que cualquier caché) |
| `--runtime`, `--time_based`, `--ramp_time` | Duración y calentamiento |
| `--group_reporting`, `--percentile_list` | Resumen agregado y percentiles |
| `--output-format=json` | Salida procesable |

| Lectura de la salida | Detalle |
| --- | --- |
| `IOPS=`, `BW=` | IOPS y caudal |
| `slat`, `clat`, `lat` | Latencia de envío, de completado y total |
| `clat percentiles` | Distribución: p50, p99, p99,9, p99,99 |
| `util` (por disco) | Utilización del dispositivo |

**Precaución**: `fio` con `--filename` apuntando a un **dispositivo** (`/dev/...`) o a archivos existentes **destruye** sus datos en escritura; usar archivos de prueba en un sistema de archivos de pruebas.

### 3.2. Herramientas de los motores

| Herramienta | Qué mide | Notas |
| --- | --- | --- |
| `pg_test_fsync` | Latencia y operaciones por segundo de cada método de sincronización para escrituras pequeñas | Elegir `wal_sync_method`; detectar cachés de escritura sin protección (valores imposibles) ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md)) |
| **`DBMS_RESOURCE_MANAGER.CALIBRATE_IO`** | Máximo de IOPS (bloques pequeños), MB/s (grandes) y latencia de lectura observada, con E/S **aleatoria de lectura** a través de Oracle | Requiere E/S asíncrona y estadísticas temporizadas; una calibración a la vez; genera carga notable; resultados en `DBA_RSRC_IO_CALIBRATE`; usados por el paralelismo automático |
| ORION | Herramienta de Oracle que simula E/S de base de datos sin instalarla | Incluida en algunas distribuciones; comprobar disponibilidad y estado en la versión |
| SLOB | E/S física a través de Oracle con sesiones que leen y escriben bloques | Herramienta externa |
| `pgbench` con escala mayor que la RAM | E/S aleatoria a través de PostgreSQL | Mide la base y el almacenamiento juntos |

### 3.3. Métricas de E/S de los motores

| PostgreSQL | Contenido |
| --- | --- |
| **`pg_stat_io`** (16+) | Lecturas, escrituras, extensiones, `fsync`, aciertos y desalojos por **tipo de proceso**, **objeto** (relación, temporal; WAL en la 18) y **contexto** (normal, *vacuum*, *bulkread*, *bulkwrite*); tiempos con `track_io_timing`; bytes en la 18 |
| `pg_statio_user_tables/indexes` | Bloques leídos y en caché por objeto |
| `pg_stat_wal` | Registros, bytes, escrituras y sincronizaciones del WAL |
| `pg_stat_checkpointer` (17+), `pg_stat_bgwriter` | Escrituras de *checkpoint* y del *bgwriter* |
| Esperas `IO:*` | `DataFileRead`, `WALSync`, `WALWrite`... en `pg_stat_activity` |

| Oracle | Contenido |
| --- | --- |
| **`V$IOSTAT_FUNCTION`** | E/S por función (DBWR, LGWR, *Buffer Cache Reads*, *Direct Reads*, *ARCH*, *RMAN*...): solicitudes y MB pequeñas y grandes, tiempo de espera |
| `V$IOSTAT_FILE` | Por archivo y tipo |
| `V$IOSTAT_CONSUMER_GROUP` | Por grupo de consumidores |
| `V$SYSMETRIC` | *Physical Read/Write Total IO Requests Per Sec*, *Bytes Per Sec* |
| AWR | *IOStat by Function summary*, *IOStat by Filetype*, *Tablespace IO Stats*, *File IO Stats* |
| Histogramas | `db file sequential read`, `log file parallel write` en `V$EVENT_HISTOGRAM` |

---

## 4. Funcionamiento interno

### 4.1. Pruebas `fio` que imitan a una base de datos

```text
1. Lecturas aleatorias de datos (OLTP con caché insuficiente)
   rw=randread bs=8k direct=1 ioengine=io_uring iodepth=4 numjobs=16 → IOPS y p99 de clat
2. Escrituras del WAL/redo (latencia de COMMIT)
   rw=write bs=8k direct=1 ioengine=psync fdatasync=1 numjobs=1 → latencia por escritura sincronizada
   (comparar con pg_test_fsync / log file parallel write)
3. Mezcla OLTP
   rw=randrw rwmixread=70 bs=8k iodepth=8 numjobs=16 → comportamiento con escrituras concurrentes
4. Recorridos y copias
   rw=read bs=1m iodepth=16 numjobs=4 → caudal secuencial
5. Barrido de profundidad de cola: iodepth 1, 2, 4, 8, 16, 32, 64 → curva IOPS–latencia; el codo marca
   la capacidad útil con latencia aceptable
```

### 4.2. Dimensionar IOPS a partir de la carga

```text
Medición actual (AWR / pg_stat_io en hora punta):
  lecturas físicas aleatorias: 9 500/s (8 KB); escrituras de datos: 3 200/s; WAL/redo: 2 800 sync/s, 45 MB/s
  lecturas secuenciales (informes, copias): 350 MB/s en ventanas nocturnas
Crecimiento previsto 2 años: ×1,8 en transacciones; datos ×2,2 (menor acierto de caché → más lecturas)
Estimación: lecturas aleatorias ≈ 9 500 × 1,8 × 1,3 (menor acierto) ≈ 22 000/s; escrituras ≈ 5 800/s
Requisito: ≈ 28 000 IOPS de 8 KB con p99 < 2 ms en datos; WAL con latencia de sincronización < 0,5 ms;
           ≥ 600 MB/s secuenciales; margen del 40 % → ~40 000 IOPS aprovisionadas; comprobar límite de instancia
Validación: fio con el patrón (sección 4.1) y prueba de carga (S38D3)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Errores habituales al medir almacenamiento

| Error | Efecto |
| --- | --- |
| Sin `direct=1` o archivo de prueba más pequeño que la caché | Se mide la RAM |
| Solo QD alta | IOPS de catálogo, irrelevantes para procesos síncronos |
| Solo QD 1 | Subestima la capacidad con muchas sesiones |
| Bloques de 4 KB cuando la base usa 8 KB | Cifras no comparables |
| Pruebas cortas en la nube | Créditos de ráfaga |
| Ignorar las escrituras sincronizadas | El `COMMIT` sigue lento aunque las IOPS sean altas |
| Mirar `%util` en NVMe o cabinas | Falsa saturación ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md)) |
| Prueba en el volumen de producción | Riesgo para los datos y el servicio |

### 5.2. Reducir la E/S antes de comprar IOPS

| Medida | Efecto |
| --- | --- |
| Más memoria de caché (`shared_buffers` + caché del SO; *buffer cache*) | Menos lecturas físicas |
| Planes e índices adecuados | Menos lecturas por transacción |
| *Checkpoints* espaciados y suavizados | Menos imágenes completas de página (PostgreSQL), escrituras más uniformes |
| Compresión (WAL, tablas, índices) | Menos bytes |
| Separar WAL/*redo* de los datos | Latencia de confirmación estable |
| Particionado y purga por particiones | Menos E/S de mantenimiento |
| Evitar la hinchazón | Menos páginas que leer ([S30D3](S30D3_BLOAT.md)) |

---

## 6. Ejemplos ilustrativos

### 6.1. Lectura aleatoria de 8 KB con varias profundidades de cola

```bash
mkdir -p /pruebas/fio && cd /pruebas/fio     # sistema de archivos de pruebas, no producción
for qd in 1 4 16 64; do
  fio --name=randread_qd$qd --directory=/pruebas/fio --size=64G --rw=randread --bs=8k --direct=1 \
      --ioengine=io_uring --iodepth=$qd --numjobs=8 --runtime=120 --ramp_time=15 --time_based \
      --group_reporting --percentile_list=50:95:99:99.9 --output-format=json > randread_qd$qd.json
done
```

### 6.2. Latencia de escritura sincronizada (tipo WAL/*redo*)

```bash
fio --name=walsim --directory=/pruebas/wal --size=4G --rw=write --bs=8k --direct=1 --ioengine=psync \
    --fdatasync=1 --numjobs=1 --runtime=60 --time_based --percentile_list=50:99:99.9
pg_test_fsync -f /pruebas/wal/prueba_fsync -s 5
```

### 6.3. Calibración de E/S en Oracle (entorno de pruebas)

```sql
SET SERVEROUTPUT ON
DECLARE
  l_iops PLS_INTEGER; l_mbps PLS_INTEGER; l_lat PLS_INTEGER;
BEGIN
  DBMS_RESOURCE_MANAGER.CALIBRATE_IO(num_physical_disks => 24, max_latency => 10,
                                     max_iops => l_iops, max_mbps => l_mbps, actual_latency => l_lat);
  DBMS_OUTPUT.PUT_LINE('IOPS=' || l_iops || ' MB/s=' || l_mbps || ' latencia=' || l_lat || ' ms');
END;
/
SELECT max_iops, max_mbps, max_pmbps, latency, num_physical_disks FROM dba_rsrc_io_calibrate;
```

### 6.4. E/S por tipo de proceso y contexto (PostgreSQL 16+)

```sql
SELECT backend_type, object, context, reads, read_time, writes, write_time, fsyncs, hits, evictions
FROM   pg_stat_io WHERE reads + writes + fsyncs > 0 ORDER BY reads + writes DESC;
```

### 6.5. E/S por función (Oracle)

```sql
SELECT function_name, small_read_reqs, large_read_reqs, small_write_reqs, large_write_reqs,
       small_read_megabytes + large_read_megabytes AS mb_leidos, number_of_waits, wait_time
FROM   v$iostat_function ORDER BY small_read_reqs + large_read_reqs + small_write_reqs + large_write_reqs DESC;
```

### 6.6. IOPS y caudal actuales (Oracle)

```sql
SELECT metric_name, ROUND(value) AS valor, metric_unit
FROM   v$sysmetric
WHERE  group_id = 2 AND metric_name IN ('Physical Read Total IO Requests Per Sec', 'Physical Write Total IO Requests Per Sec',
                                         'Physical Read Total Bytes Per Sec', 'Physical Write Total Bytes Per Sec');
```

---

## 7. Enfoque profesional DBA

- **Expresar los requisitos** con IOPS, tamaño de E/S, latencia (percentiles) y profundidad de cola, no solo con IOPS.
- **Traducir la carga** de la base de datos a patrones de E/S (aleatoria, secuencial, sincronizada).
- **Conocer los dispositivos** y las particularidades de la nube (ráfagas, límites de instancia).
- **Medir con `fio`** imitando a la base de datos, con barridos de cola y percentiles, y con las herramientas de los motores.
- **Leer las métricas de E/S** de PostgreSQL y Oracle para dimensionar con datos.
- **Reducir la E/S** antes de comprar capacidad, y dimensionar con margen.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `fio` contra dispositivos o volúmenes con datos | Destrucción de datos | Archivos de prueba en volúmenes de prueba |
| `CALIBRATE_IO` en producción | Carga de E/S intensa | Ventana o entorno de pruebas |
| Requisitos solo en IOPS | Almacenamiento con latencia inadecuada | IOPS + latencia + tamaño |
| Volúmenes con ráfagas para cargas sostenidas | Caída de rendimiento al agotar créditos | Tipos con rendimiento sostenido |
| Ignorar el límite de la instancia en la nube | Volúmenes rápidos sin efecto | Revisar el tipo de máquina |
| Cachés de escritura sin protección | Pérdida de datos confirmados | Verificar con `pg_test_fsync` y el fabricante |

---

## 9. Resumen conceptual

- **IOPS**, **caudal**, **tamaño de E/S**, **latencia** y **profundidad de cola** están relacionados: `caudal = IOPS × tamaño` e `IOPS ≈ QD / latencia`. Una cifra de IOPS sin las demás no significa nada.
- Las bases de datos combinan lecturas **aleatorias pequeñas** (sensibles a la latencia), **secuenciales grandes** (caudal) y escrituras **sincronizadas** del WAL/*redo* (latencia de `COMMIT`).
- Los dispositivos van de cientos de IOPS (HDD) a cientos de miles (NVMe). En la nube mandan las IOPS aprovisionadas, las **ráfagas** y los **límites de la instancia**.
- **`fio`** mide el almacenamiento con patrones que imitan a la base de datos (`direct`, `bs=8k`, barridos de cola, `fdatasync`, percentiles). `pg_test_fsync`, **`CALIBRATE_IO`**, ORION y SLOB miden desde los motores.
- En producción se mide con **`pg_stat_io`**, `pg_stat_wal`, **`V$IOSTAT_FUNCTION`**, `V$SYSMETRIC` y AWR.
- Se **dimensiona** a partir de la carga con crecimiento y margen, después de **reducir la E/S** innecesaria.

---

## Referencias y documentación oficial

- [fio — Flexible I/O Tester: documentation](https://fio.readthedocs.io/en/latest/fio_doc.html)
- [PostgreSQL — pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html); [pg_stat_io](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_RESOURCE_MANAGER.CALIBRATE_IO`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_RESOURCE_MANAGER.html)
- [Oracle Database 19c — Performance Tuning Guide: I/O Configuration and Design; Measuring I/O Performance (ORION, I/O Calibration)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Reference: `V$IOSTAT_FUNCTION`, `V$IOSTAT_FILE`, `DBA_RSRC_IO_CALIBRATE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [SLOB — Kevin Closson](https://kevinclosson.net/slob/)
- Documentación del proveedor de nube correspondiente sobre tipos de volúmenes, IOPS aprovisionadas y límites por instancia

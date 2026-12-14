# Latencia

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** la latencia de E/S en Linux (`await`, referencias por tipo de dispositivo, `pg_test_fsync`), en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md); la latencia añadida por la gestión de energía y la CPU, en [S9D5](S9D5_MEMORIA_CPU.md); la interfaz de esperas y los histogramas de eventos de Oracle, en [S33D5](S33D5_LATCHES_WAITS.md); la medición con `pgbench` y la carga abierta, en [S38D1](S38D1_PGBENCH.md) y [S38D3](S38D3_PRUEBAS_CARGA.md). Este documento estudia la **latencia** como métrica central del rendimiento percibido: sus **componentes** (servicio, espera, cola) y su **presupuesto** desde el cliente hasta el disco; por qué la **media engaña** y cómo se usan los **percentiles** y los **histogramas**; la **latencia de cola** y sus causas en bases de datos; la **teoría de colas** básica (ley de Little, utilización y latencia); la **omisión coordinada** al medir; la latencia de **`COMMIT`** y de **red** (viajes de ida y vuelta); y **cómo medirla** en PostgreSQL y en Oracle, desde el cliente, el servidor y el sistema operativo. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c/23ai**.

---

## 1. Introducción

Los usuarios no perciben el rendimiento en transacciones por segundo: lo perciben en **tiempo de respuesta**. Un sistema que procesa 20 000 tps puede ser inaceptable si el 1 % de las peticiones tarda 3 segundos. Una página que hace 40 consultas casi siempre sufre alguna de las lentas, así que el percentil 99 de la base de datos se convierte en la experiencia **habitual** del usuario.

La latencia tiene particularidades que la hacen difícil de medir y fácil de malinterpretar:

- se distribuye con **colas largas**;
- crece de forma **no lineal** con la utilización;
- se acumula a lo largo de varias capas;
- muchas herramientas la **promedian** o la miden mal bajo carga.

Este documento da el marco para medirla, descomponerla y reducirla.

---

## 2. Fundamentos y conceptos

### 2.1. Definiciones

| Término | Significado |
| --- | --- |
| **Tiempo de servicio** | Tiempo que un recurso trabaja en la petición (CPU, lectura del disco) |
| **Tiempo de espera / cola** | Tiempo esperando a que el recurso esté libre (cola de CPU, de E/S, bloqueos, *latches*) |
| **Tiempo de respuesta** (latencia) | Servicio + esperas, medido desde quien pide |
| Latencia de **extremo a extremo** | Desde el usuario hasta la respuesta: incluye aplicación, red, pool, base de datos |
| **Rendimiento** (*throughput*) | Peticiones completadas por unidad de tiempo |

### 2.2. Percentiles e histogramas

| Concepto | Detalle |
| --- | --- |
| **Percentil p** | Valor por debajo del cual está el p % de las mediciones: p50 (mediana), p95, p99, p99,9 |
| Por qué no la media | Las distribuciones de latencia son **asimétricas** con colas largas: una media de 5 ms puede esconder un p99 de 400 ms |
| Desviación típica | Poco útil en distribuciones no normales |
| **Máximo** | Sensible a valores atípicos, pero revela los peores casos |
| **Histograma** | Distribución completa: muestra **modos** (por ejemplo, aciertos de caché a 0,2 ms y lecturas de disco a 5 ms) |
| Escalas logarítmicas | Cubetas en potencias de 2 (como los histogramas de Oracle) para abarcar microsegundos a segundos |
| No promediar percentiles | El p99 de un día **no** es la media de los p99 por minuto: hay que combinar histogramas o datos brutos |
| Efecto de amplificación | Si una petición hace N llamadas, la probabilidad de que al menos una supere el p99 es `1 − 0,99^N` (con N = 40: 33 %) |

### 2.3. Teoría de colas básica

| Ley o modelo | Expresión | Consecuencia |
| --- | --- | --- |
| **Ley de Little** | `L = λ × W` (elementos en el sistema = ritmo de llegada × tiempo en el sistema) | Sesiones activas = tps × latencia; permite validar mediciones y dimensionar pools |
| Utilización | `U = λ × S` (ritmo × tiempo de servicio) | — |
| Cola simple (M/M/1, aproximación) | `R = S / (1 − U)` | Con U = 50 %, R = 2S; con 80 %, 5S; con 90 %, 10S; con 95 %, 20S |
| Varios servidores (M/M/c) | La curva se retrasa pero sigue siendo explosiva cerca del 100 % | Varios núcleos o discos toleran más utilización antes del codo |
| Lección | Mantener **margen** de utilización en los recursos críticos: la latencia se dispara mucho antes del 100 % | — |

### 2.4. Latencia de cola: causas en bases de datos

| Causa | Mecanismo |
| --- | --- |
| Fallos de caché | La mayoría de lecturas en memoria (µs), algunas en disco (ms) |
| ***Checkpoints*** y escrituras en ráfaga | Saturación momentánea de la E/S; en PostgreSQL, imágenes completas de página tras cada *checkpoint* |
| Mantenimiento | Autovacuum, recopilación de estadísticas, reconstrucciones, copias |
| Bloqueos | Una transacción larga bloquea a otras |
| Contención de memoria compartida | *Latches*, *mutex*, bloqueos ligeros ([S33D5](S33D5_LATCHES_WAITS.md)) |
| Cambio de plan | Un parámetro distinto usa otro plan |
| Planificación o análisis | Análisis duros, JIT |
| SO | Recuperación de memoria, compactación (THP), cambios de frecuencia de CPU, planificación de procesos |
| Virtualización y nube | Vecinos ruidosos, límites de IOPS, *throttling* |
| Red | Retransmisiones, congestión |
| Pools | Esperas por conexión libre |

---

## 3. Arquitectura y componentes

### 3.1. Presupuesto de latencia de una transacción

```text
Cliente → [red RTT 0,3 ms] → pool (espera de conexión 0–?) → servidor:
   análisis/planificación (0,05–5 ms) → ejecución:
       CPU (µs–ms) + lecturas de caché (µs) + lecturas de disco (0,1–10 ms c/u) + bloqueos (0–s)
   → COMMIT: escritura y sincronización del WAL/redo (0,05–5 ms) [+ réplica síncrona: RTT + fsync remoto]
→ [transferencia del resultado + red] → cliente
Cada viaje de ida y vuelta (sentencia) paga la red: 40 sentencias × 0,3 ms = 12 ms solo de red
```

| Componente | Reducción |
| --- | --- |
| Red (viajes) | Menos sentencias por transacción (procedimientos, `RETURNING`, lotes, *array fetch*, modo *pipeline* de libpq) |
| Pool | Dimensionar según la ley de Little |
| Análisis | Sentencias preparadas, cursores compartidos |
| Ejecución | Planes e índices; datos en caché |
| `COMMIT` | Almacenamiento de baja latencia para el WAL/*redo*; agrupación de confirmaciones |
| Réplica síncrona | Proximidad, modos de sincronía adecuados |

### 3.2. Latencia de `COMMIT`

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Qué espera | `fsync` del WAL hasta el registro de confirmación | LGWR escribe el *redo* (espera `log file sync`) |
| Medición | `pg_stat_wal` (`wal_sync`, `wal_sync_time` con `track_wal_io_timing`; en 18, en `pg_stat_io`), `pg_test_fsync` | `log file sync` (sesión) frente a `log file parallel write` (LGWR) en histogramas |
| Agrupación | Varios `COMMIT` comparten un `fsync` (automático); `commit_delay`/`commit_siblings` | *Group commit* de LGWR |
| Relajación | `synchronous_commit = off` por transacción (riesgo de perder las últimas confirmaciones, sin corrupción) | `COMMIT_WAIT = NOWAIT`, `COMMIT_LOGGING = BATCH` (mismo tipo de riesgo) |
| Réplicas síncronas | `synchronous_commit = remote_write/on/remote_apply` | Data Guard `SYNC`/`FASTSYNC` |

### 3.3. Medición en PostgreSQL

| Fuente | Qué da | Limitación |
| --- | --- | --- |
| `pg_stat_statements` | `mean_exec_time`, `stddev_exec_time`, `min`, `max` por sentencia (y de planificación con `track_planning`) | **Sin percentiles**; solo tiempo del servidor |
| `log_min_duration_statement` | Sentencias lentas con su duración | Solo las que superan el umbral |
| `log_min_duration_sample` + `log_statement_sample_rate` | Muestreo de sentencias por encima de otro umbral | Muestra |
| `auto_explain` | Planes de las lentas | Sobrecarga con `log_analyze` |
| Muestreo de `pg_stat_activity` / `pg_wait_sampling` | Dónde esperan las sesiones activas | Muestreo |
| `pg_stat_io` (16+), `track_io_timing` | Tiempo de E/S por tipo de proceso y contexto | Agregado |
| Cliente (`pgbench -l`, la aplicación) | Latencia real con red y percentiles | Requiere instrumentar el cliente |

### 3.4. Medición en Oracle

| Fuente | Qué da |
| --- | --- |
| `V$EVENT_HISTOGRAM`, **`V$EVENT_HISTOGRAM_MICRO`** | Histograma por evento de espera (ms o µs, potencias de 2) |
| `DBA_HIST_EVENT_HISTOGRAM` | Histogramas históricos (AWR) |
| `V$SQLSTATS` / `DBA_HIST_SQLSTAT` | Tiempo por ejecución (medio) por sentencia |
| ASH | Distribución de esperas por sesión, sentencia, objeto |
| `V$SESSION_WAIT_HISTORY` | Últimas esperas de una sesión |
| AWR: *Wait Event Histogram*, *Wait Event Histogram Detail* | Distribución de latencias de E/S y `log file sync` |
| `V$SYSMETRIC` | *Average Synchronous Single-Block Read Latency*, *SQL Service Response Time* |
| Traza 10046 | Cada espera con su duración (percentiles exactos para una sesión) |
| SQL Monitor | Tiempo y esperas por operación |

---

## 4. Funcionamiento interno

### 4.1. Omisión coordinada

```text
Generador cerrado: 1 cliente, una petición tras otra; latencia normal 1 ms
Durante 10 s el servidor se detiene (checkpoint mal configurado, bloqueo)
Medición cerrada: 1 petición con 10 000 ms + miles de peticiones de 1 ms → p99 ≈ 1 ms (la pausa "desaparece")
Realidad para usuarios que llegan a 1 000 peticiones/s: 10 000 peticiones esperan entre 0 y 10 s
  → p99 real de varios segundos
Corrección: carga abierta con ritmo (pgbench -R) y latencia medida desde el momento programado
  (pgbench incluye el retraso de programación), o corrección de las herramientas (HdrHistogram)
```

### 4.2. Latencia frente a utilización en un pool

```text
Pool de 32 conexiones; cada transacción ocupa la conexión 4 ms (S)
Capacidad: 32 / 0,004 = 8 000 tps
Ritmo 4 000 tps (U = 50 %): espera en el pool despreciable; latencia ≈ 4 ms
Ritmo 7 200 tps (U = 90 %): colas frecuentes; p99 de espera en el pool de decenas de ms
Ritmo 8 400 tps (U > 100 %): la cola crece sin límite: tiempos de espera de conexión y errores
Ley de Little: conexiones ocupadas = 7 200 × 0,004 = 28,8 de 32
```

---

## 5. Conceptos técnicos importantes

### 5.1. Objetivos de latencia (SLO)

| Práctica | Detalle |
| --- | --- |
| Definir por transacción crítica | "Alta de pedido p99 < 300 ms a carga punta" |
| Percentil y ventana | p95/p99 por ventana (5 min) y su cumplimiento (99 % de las ventanas) |
| Medir donde importa | En el cliente o la aplicación (extremo a extremo), complementado con la base de datos |
| Presupuesto por capa | Asignar parte del objetivo a la base de datos (por ejemplo, 50 ms de 300) |
| Margen | Utilización de recursos que mantenga el codo de la curva lejos |

### 5.2. Herramientas de latencia: PostgreSQL frente a Oracle

| Necesidad | PostgreSQL | Oracle |
| --- | --- | --- |
| Histogramas de esperas | No nativos (extensiones de muestreo) | `V$EVENT_HISTOGRAM(_MICRO)`, AWR |
| Percentiles por sentencia | No nativos (cliente, registros) | No directos (ASH, trazas, SQL Monitor) |
| Latencia de `COMMIT` | `pg_stat_wal`/`pg_stat_io`, `pg_test_fsync` | `log file sync` |
| Latencia media de servicio | `pg_stat_statements` | `SQL Service Response Time`, `V$SQLSTATS` |

---

## 6. Ejemplos ilustrativos

### 6.1. Percentiles desde los registros de `pgbench`

```bash
pgbench -n -M prepared -c 64 -j 16 -T 600 -R 8000 -l --log-prefix=lat -f mezcla.sql erp_test
# columnas: cliente, nº transacción, latencia (µs), nº script, época (s), µs, [retraso de programación]
cat lat.* | awk '{print $3}' | sort -n | awk '{a[NR]=$1} END {print "p50="a[int(NR*0.5)]" p95="a[int(NR*0.95)]" p99="a[int(NR*0.99)]" p99.9="a[int(NR*0.999)]" max="a[NR]}'
```

### 6.2. Sentencias con mayor dispersión (PostgreSQL)

```sql
SELECT queryid, calls, round(mean_exec_time::numeric, 2) AS media_ms, round(stddev_exec_time::numeric, 2) AS desv_ms,
       round(max_exec_time::numeric, 1) AS max_ms, LEFT(query, 60)
FROM   pg_stat_statements WHERE calls > 1000
ORDER  BY stddev_exec_time / NULLIF(mean_exec_time, 0) DESC LIMIT 15;
```

### 6.3. Latencia de sincronización del WAL (PostgreSQL)

```sql
-- requiere track_wal_io_timing = on (17); en 18, las columnas de tiempo pasan a pg_stat_io (object = 'wal')
SELECT wal_sync, wal_sync_time, round((wal_sync_time / NULLIF(wal_sync, 0))::numeric, 3) AS ms_por_sync
FROM   pg_stat_wal;
```

### 6.4. Histograma de `log file sync` (Oracle)

```sql
SELECT event, wait_time_format, wait_count
FROM   v$event_histogram_micro WHERE event IN ('log file sync', 'log file parallel write')
ORDER  BY event, wait_time_micro;
```

### 6.5. Latencia de lectura de un bloque y tiempo de respuesta (Oracle)

```sql
SELECT metric_name, ROUND(value, 3) AS valor, metric_unit
FROM   v$sysmetric
WHERE  group_id = 2 AND metric_name IN ('Average Synchronous Single-Block Read Latency',
                                         'SQL Service Response Time', 'User Transaction Per Sec');
```

### 6.6. Reducir viajes de ida y vuelta

```sql
-- PostgreSQL: una sentencia en lugar de INSERT + SELECT
INSERT INTO ventas.pedido (cliente_id, fecha) VALUES ($1, now()) RETURNING id, fecha;
-- Oracle: lectura por lotes en el cliente (tamaño de array) y RETURNING INTO
INSERT INTO ventas.pedidos (cliente_id, fecha) VALUES (:c, SYSDATE) RETURNING id INTO :id;
```

---

## 7. Enfoque profesional DBA

- **Pensar en latencia**, no solo en rendimiento: percentiles, histogramas y colas.
- **Descomponer** la latencia de extremo a extremo y atacar la capa que domina.
- **Aplicar la ley de Little** para validar mediciones y dimensionar pools.
- **Mantener margen** de utilización en los recursos críticos.
- **Identificar las causas** de la latencia de cola (*checkpoints*, mantenimiento, bloqueos, SO, nube).
- **Medir correctamente** (carga abierta, sin omisión coordinada, combinando histogramas) en cliente, servidor y SO.
- **Definir objetivos de latencia** por transacción y con presupuesto por capa.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Informar solo de medias | Colas ocultas | Percentiles e histogramas |
| Promediar percentiles por intervalos | Valores erróneos | Datos brutos o histogramas combinables |
| `synchronous_commit = off` / `COMMIT_WAIT = NOWAIT` global | Pérdida de confirmaciones ante caídas | Solo en transacciones que lo toleran |
| Utilización sostenida > 80 % en E/S o CPU | Latencias explosivas en picos | Capacidad con margen |
| Trazas 10046 o `log_min_duration_statement = 0` prolongados | Sobrecarga y volumen | Ventanas cortas |
| Medir solo en la base de datos | Ignorar red, pool y aplicación | Medición de extremo a extremo |

---

## 9. Resumen conceptual

- La **latencia** es servicio más esperas y es lo que perciben los usuarios. Se describe con **percentiles** (p50, p95, p99, p99,9, máximo) e **histogramas**, nunca solo con la media. Los percentiles no se promedian.
- Las peticiones con varias llamadas **amplifican** la cola.
- La **ley de Little** relaciona concurrencia, ritmo y latencia. La latencia crece de forma **explosiva** al acercarse la utilización al 100 %: hace falta margen.
- Las causas típicas de la **latencia de cola** son los fallos de caché, los *checkpoints*, el mantenimiento, los bloqueos, la contención, el SO, la nube y la red.
- Se descompone en un **presupuesto**: red y viajes, pool, análisis, ejecución, `COMMIT` y réplica síncrona.
- La **omisión coordinada** de las cargas cerradas oculta las pausas: hay que medir con carga abierta.
- En PostgreSQL se mide con `pg_stat_statements`, registros, `pg_stat_io`/`pg_stat_wal` y el cliente. En Oracle, con histogramas de eventos, ASH, AWR, métricas y trazas.

---

## Referencias y documentación oficial

- [PostgreSQL — pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html); [The Cumulative Statistics System (`pg_stat_io`, `pg_stat_wal`)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — WAL Configuration (`synchronous_commit`, `commit_delay`)](https://www.postgresql.org/docs/current/wal-configuration.html)
- [PostgreSQL — libpq: Pipeline Mode](https://www.postgresql.org/docs/current/libpq-pipeline-mode.html)
- [Oracle Database 19c — Reference: `V$EVENT_HISTOGRAM`, `V$EVENT_HISTOGRAM_MICRO`, `V$SYSMETRIC`, `COMMIT_WAIT`, `COMMIT_LOGGING`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Performance Tuning Guide: Instance Tuning Using Performance Views (log file sync)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- Gil Tene, "How NOT to Measure Latency" (conferencia; omisión coordinada) y [HdrHistogram](https://hdrhistogram.github.io/HdrHistogram/)
- Brendan Gregg, *Systems Performance*, 2.ª ed. (Addison-Wesley, 2020): latencia, colas y metodología USE

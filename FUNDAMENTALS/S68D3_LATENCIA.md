# Semana 68 · Día 3 — Arquitectura avanzada y sistemas distribuidos: Latencia

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** La latencia en sistemas de bases de datos locales y distribuidos: origen físico, componentes, percentiles y latencia de cola, coste de los viajes de ida y vuelta, impacto de la replicación síncrona y del consenso, medición y técnicas de reducción
> **Tecnologías:** PostgreSQL 14–18 (modo *pipeline* de libpq desde PG 14, `pg_stat_statements`, eventos de espera, `synchronous_commit`), Oracle Database 19c/23ai (eventos de espera, *array fetch*, SDU, *pipelining* de sentencias en controladores 23ai, `log file sync`), herramientas de red (`ping`, `mtr`, `iperf3`). Los valores numéricos son órdenes de magnitud orientativos.

---

## 1. Introducción

### 1.1 Definición

La **latencia** es el **tiempo que transcurre** entre que se inicia una operación y se obtiene su resultado: el tiempo de un viaje de red, de una lectura de disco, de un commit o de una petición completa de un usuario. Se distingue del **rendimiento** (*throughput*: operaciones por unidad de tiempo): un sistema puede procesar muchas operaciones por segundo y aun así responder lentamente a cada una.

### 1.2 Propósito

- **Diseñar** arquitecturas (ubicación de aplicación, base de datos y réplicas) compatibles con los tiempos de respuesta exigidos.
- **Cuantificar** el coste de decisiones como la replicación síncrona, el consenso entre regiones o las transacciones distribuidas.
- **Diagnosticar** lentitud separando red, base de datos, almacenamiento y aplicación.
- **Optimizar** patrones de acceso que multiplican la latencia (aplicaciones "conversacionales").

### 1.3 Importancia y contexto

La latencia ha aparecido en toda la semana: la replicación geográfica (día 1) y las arquitecturas multirregión (día 2) están condicionadas por ella, y el quórum y el consenso (días 4 y 5) la pagan en cada commit. PACELC (S67D3) la sitúa como el compromiso cotidiano frente a la consistencia. Esta lección da el marco cuantitativo para razonar sobre ella.

---

## 2. Fundamentos y conceptos

### 2.1 Órdenes de magnitud

| Operación | Latencia aproximada |
|---|---|
| Acceso a memoria principal | ~100 ns |
| Lectura aleatoria de 4 KB en NVMe local | ~10–100 µs |
| Viaje de ida y vuelta (RTT) en el mismo centro / misma zona | ~0,1–0,5 ms |
| Lectura en almacenamiento en bloque de red cloud (EBS, discos gestionados) | ~0,5–2 ms |
| `fsync` del WAL/redo en almacenamiento de red | ~0,5–3 ms |
| RTT entre zonas de disponibilidad de una región | ~0,5–2 ms |
| RTT Madrid–Frankfurt | ~20–30 ms |
| RTT Europa occidental–costa este de EE. UU. | ~70–90 ms |
| RTT Europa–Asia oriental / Australia | ~150–300 ms |
| Lectura aleatoria en disco magnético | ~5–10 ms |

### 2.2 El límite físico

```text
 La luz en fibra óptica viaja a ~200 000 km/s  (≈ 2/3 de c)
   ⇒ ~5 µs por km en un sentido  ⇒  ~1 ms de RTT por cada 100 km de fibra
 Las rutas reales son más largas que la distancia en línea recta y añaden equipos (routers, cifrado)
   ⇒ RTT real ≈ 1,5–2 × el teórico
 Ejemplo: Madrid–Frankfurt ≈ 1 450 km en línea recta → mínimo teórico ~15 ms RTT; medido ~25 ms
```

Ninguna optimización de software reduce este mínimo: solo se puede **reducir el número de viajes** o **acercar los datos**.

### 2.3 Componentes de la latencia de una transacción

```text
 Latencia percibida = red cliente↔BD × (número de viajes de ida y vuelta)
                    + espera de conexión (pool)
                    + análisis/planificación
                    + ejecución (CPU, E/S, esperas de bloqueos/latches)
                    + commit: escritura y fsync del WAL/redo
                    + replicación síncrona (RTT a la réplica + su escritura) o consenso (RTT a la mayoría)
                    + transferencia del resultado (tamaño / ancho de banda + viajes por lotes de filas)
```

### 2.4 Latencia, rendimiento y concurrencia

**Ley de Little**: `concurrencia media = rendimiento × latencia media`.

| Consecuencia | Ejemplo |
|---|---|
| Para mantener el rendimiento con más latencia hace falta más concurrencia | 1 000 tps con 2 ms → 2 transacciones en curso; con 80 ms → 80 en curso (más conexiones, más bloqueos retenidos más tiempo) |
| Un proceso serie está limitado por la latencia | Un trabajo por lotes que hace 1 commit por fila a 10 ms solo procesa 100 filas/s, aunque la base de datos esté ociosa |
| Los bloqueos se retienen durante la latencia | Transacciones que cruzan la WAN con bloqueos abiertos reducen la concurrencia de todos |

### 2.5 Percentiles y latencia de cola

| Medida | Significado |
|---|---|
| Media | Oculta los casos lentos; poco útil sola |
| Mediana (p50) | La experiencia típica |
| p95 / p99 / p99,9 | La **latencia de cola**: lo que sufren 1 de cada 20, 100 o 1 000 peticiones |
| Máximo | Valores atípicos (pausas, bloqueos, failovers) |

- Una petición de usuario que hace **N llamadas** a la base de datos sufre la cola con más frecuencia: con 100 llamadas independientes por petición, cerca del 63 % de las peticiones incluye al menos una del 1 % más lento (1 − 0,99¹⁰⁰).
- Causas típicas de cola: esperas de bloqueos, checkpoints, autovacuum/E/S de fondo, GC de la aplicación, colas en el pool, retransmisiones de red, réplicas síncronas lentas.
- Los SLO de latencia se expresan con percentiles (S67D3).

---

## 3. Arquitectura

### 3.1 Ubicación de los componentes

| Decisión | Efecto en la latencia |
|---|---|
| Aplicación y base de datos en la **misma zona** | RTT mínimo (~0,1–0,5 ms) |
| Aplicación en otra zona que el primario | +0,5–2 ms por viaje; tras un failover entre zonas, la aplicación puede quedar "lejos" |
| Aplicación en otra región que la base de datos | +decenas de ms por viaje: inviable para aplicaciones conversacionales |
| Pooler (PgBouncer, CMAN, proxies gestionados) | Un salto más (pequeño) a cambio de evitar el coste de conexión |
| Réplica síncrona en la misma zona / en otra zona / en otra región | Commit +0,1 ms / +1 ms / +decenas de ms |

Regla de diseño: **la aplicación debe moverse con el primario** (o el primario con la aplicación) en failovers entre zonas y regiones, o aceptar la latencia añadida.

### 3.2 Latencia del commit según la durabilidad

| Configuración | Latencia del commit |
|---|---|
| PostgreSQL `synchronous_commit = off` | No espera el fsync (riesgo de perder las últimas transacciones confirmadas ante caída) |
| `local` / sin réplicas síncronas | fsync local del WAL |
| `remote_write` | + RTT a la réplica + escritura en su SO |
| `on` (con réplica síncrona) | + RTT + fsync en la réplica |
| `remote_apply` | + RTT + fsync + aplicación en la réplica |
| Oracle Data Guard SYNC (Maximum Availability/Protection) | + RTT a la standby + escritura del redo (con `FASTSYNC`/NOAFFIRM: sin esperar la E/S de la standby) |
| Far Sync | + RTT a la instancia Far Sync cercana |
| Consenso (Raft/Paxos) | + RTT a la réplica más lenta de la mayoría necesaria |

### 3.3 Mecanismos de agrupación y canalización

| Técnica | PostgreSQL | Oracle |
|---|---|---|
| **Commit agrupado** (*group commit*) | `commit_delay` / `commit_siblings` (efecto limitado; el WAL ya agrupa) | LGWR agrupa automáticamente los commits concurrentes |
| **Lotes de sentencias** | `executemany`/`COPY`, `INSERT ... VALUES (...), (...)`, `unnest` de arrays | *Array DML* (`executemany`, `FORALL`, `addBatch`) |
| **Canalización** (*pipelining*) | Modo *pipeline* de libpq (PG 14+): varias consultas sin esperar cada respuesta | Pipelining en controladores compatibles (23ai) |
| **Lectura por lotes** | Tamaño de *fetch* del cursor | `arraysize`/*prefetch* (por defecto pequeño en algunos clientes) |
| **Lógica en el servidor** | Funciones/procedimientos PL/pgSQL | PL/SQL |
| **Tamaño de la unidad de red** | — | `SDU` (*Session Data Unit*) y búferes TCP en Oracle Net |

---

## 4. Funcionamiento interno

### 4.1 El problema de los viajes de ida y vuelta

```text
 Transacción "conversacional" (ORM típico): 12 sentencias, cada una espera su respuesta
   Mismo centro (RTT 0,3 ms):     12 × 0,3 =   3,6 ms de red
   Otra zona   (RTT 1,5 ms):      12 × 1,5 =  18 ms
   Otra región (RTT 80 ms):       12 × 80  = 960 ms  ← inaceptable, aunque cada consulta tarde 0,1 ms en el servidor

 La misma lógica en un procedimiento o en un lote: 1–2 viajes → 80–160 ms incluso entre regiones
```

En sistemas distribuidos, el **número de viajes** suele dominar sobre el coste de ejecución. Es la razón por la que las bases de datos con consenso agrupan operaciones y por la que mover la aplicación lejos de la base de datos degrada drásticamente el rendimiento.

### 4.2 Producto ancho de banda × retardo (BDP)

```text
 BDP = ancho de banda × RTT
 Ejemplo: enlace de 1 Gbit/s con RTT de 80 ms → 1e9 × 0,08 / 8 = 10 MB "en vuelo"
 Si la ventana TCP es menor que el BDP, la conexión no aprovecha el enlace:
   rendimiento máximo ≈ ventana / RTT  →  con ventana de 64 KB: 64 KB / 0,08 s ≈ 0,8 MB/s
```

- Afecta a la replicación geográfica (día 1), las copias de backups y la transferencia de resultados grandes.
- Mitigación: ajuste automático de ventanas TCP del SO (habitualmente activo), búferes adecuados (`net.ipv4.tcp_rmem/wmem` en Linux; `RECV_BUF_SIZE`/`SEND_BUF_SIZE` y `SDU` en Oracle Net), varias conexiones en paralelo (pgBackRest `process-max`, RMAN con varios canales).

### 4.3 Latencia de cola en sistemas replicados

- Con réplica síncrona **única**, el commit espera a esa réplica: su latencia de cola (E/S, pausas) se convierte en la del primario.
- Con **quórum** (`ANY 1 (r1, r2)` en PostgreSQL, mayoría en consenso), el commit espera a la **más rápida** de las necesarias: mejora la cola (día 4).
- Las lecturas **paralelas** a varias réplicas con "la primera respuesta gana" (*hedged requests*) reducen la cola a costa de carga extra.

### 4.4 Fuentes de latencia en el servidor

| Fuente | PostgreSQL (eventos de espera) | Oracle (eventos de espera) |
|---|---|---|
| Commit / fsync | `IO:WALSync`, `IO:WALWrite`, `LWLock:WALWrite` | `log file sync`, `log file parallel write` |
| Réplica síncrona | `IPC:SyncRep` | `LGWR` esperando transporte SYNC (`SYNC Remote Write`, según versión) |
| Bloqueos | `Lock:transactionid`, `Lock:tuple` | `enq: TX - row lock contention` |
| E/S de datos | `IO:DataFileRead` | `db file sequential read`, `db file scattered read` |
| Red / cliente | `Client:ClientRead` (esperando al cliente) | `SQL*Net message from client`, `SQL*Net more data to client` |

Una sesión mayoritariamente en `ClientRead` / `SQL*Net message from client` dentro de una transacción indica que la latencia está **en la aplicación o en la red**, no en la base de datos.

---

## 5. Conceptos técnicos importantes

### 5.1 Medición de la latencia

| Nivel | Herramienta |
|---|---|
| Red | `ping`/`mtr` (RTT y pérdidas), `iperf3` (ancho de banda), métricas del proveedor cloud |
| Base de datos (servidor) | `pg_stat_statements` (`mean_exec_time`, `stddev_exec_time`), `auto_explain`; AWR/ASH, `V$SQL`, histogramas de eventos `V$EVENT_HISTOGRAM` |
| Commit/replicación | `pg_stat_replication` (`write_lag`, `flush_lag`, `replay_lag`); `V$DATAGUARD_STATS`, histogramas de `log file sync` |
| Cliente (de extremo a extremo) | Trazas distribuidas (OpenTelemetry), métricas de la aplicación con percentiles, `\timing` en psql, `SET TIMING ON` en SQL*Plus |
| Sintética | Sondas de transacción desde cada región (S60D2) |

La latencia "de servidor" (`pg_stat_statements`) **no incluye** la red ni la espera en el pool: comparar siempre con la medida del cliente.

### 5.2 Técnicas de reducción

| Técnica | Efecto |
|---|---|
| Coubicar aplicación y primario | Reduce el RTT por viaje |
| Menos viajes: lotes, `RETURNING`, CTE, procedimientos, canalización | Reduce el número de viajes |
| *Fetch* por lotes (`arraysize`, cursores con tamaño de lote) | Menos viajes al leer muchas filas |
| Pool de conexiones cerca de la aplicación | Evita el coste de establecer conexiones (TLS + autenticación: varios RTT) |
| Sentencias preparadas | Evita la planificación repetida |
| Réplicas de lectura locales | Lecturas sin cruzar la WAN (consistencia eventual) |
| Cachés | Evita la base de datos para datos estables |
| Durabilidad ajustada por transacción | `synchronous_commit` local para datos no críticos (S67D2) |
| Quórum en la replicación síncrona | El commit espera a la réplica más rápida |
| Optimización de consultas e índices | Reduce la ejecución en el servidor |
| Transacciones cortas | Menos tiempo con bloqueos retenidos |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Medir solo la media | Ignora la cola que perciben los usuarios |
| Mover la aplicación o el primario de región sin mover el otro | Latencia multiplicada por el número de viajes |
| ORM con N+1 consultas | Cientos de viajes por petición |
| Commit por fila en procesos masivos | Rendimiento limitado por la latencia del fsync/replicación |
| Réplica síncrona en otra región para OLTP | Cada commit paga decenas de ms |
| Transacciones abiertas esperando al usuario o a servicios externos | Bloqueos retenidos, `idle in transaction` |
| Cifrado/conexión nueva por petición | Varios RTT adicionales (TCP + TLS + autenticación) |

### 5.4 Presupuesto de latencia

```text
 SLO de la API "confirmar pedido": p99 < 300 ms
   Red usuario → región (CDN/balanceador)          60 ms
   Lógica de la aplicación                           40 ms
   Base de datos: 4 viajes × 0,5 ms                   2 ms
   Ejecución en el servidor (p99)                    20 ms
   Commit con réplica síncrona en otra zona (p99)     5 ms
   Servicio externo de pagos (p99)                  120 ms
   Margen                                            53 ms
```

Repartir el objetivo entre los componentes permite decidir qué arquitectura de base de datos es compatible (por ejemplo, un commit con consenso entre regiones de 90 ms no cabría).

---

## 6. Ejemplos ilustrativos

### 6.1 Medir el coste de la replicación síncrona en el commit (PostgreSQL)

```bash
# Carga de solo escritura con pgbench, comparando niveles de synchronous_commit
cat > /tmp/insert.sql <<'EOF'
INSERT INTO prueba_lat (v) VALUES (random());
EOF
for nivel in local remote_write on remote_apply; do
  PGOPTIONS="-c synchronous_commit=$nivel" \
    pgbench -n -c 8 -T 60 -f /tmp/insert.sql -r erp | grep -E 'latency average|tps'
done
```

```text
 Resultado ilustrativo (réplica síncrona en otra zona, RTT ~1,2 ms):
   local          latency average = 0,9 ms   tps = 8 800
   remote_write   latency average = 2,1 ms   tps = 3 800
   on             latency average = 2,6 ms   tps = 3 050
   remote_apply   latency average = 3,4 ms   tps = 2 350
```

**Qué representa:** la latencia del commit crece con cada garantía añadida y el rendimiento con concurrencia fija cae en proporción (ley de Little). Con más clientes concurrentes el rendimiento total se recupera en parte (el WAL agrupa commits), pero la latencia por transacción no.

### 6.2 Reducir viajes: de N sentencias a una

```python
# Antes: un viaje por línea (100 líneas × RTT)
for linea in lineas:
    cur.execute("INSERT INTO lineas_pedido (pedido_id, producto_id, cantidad) VALUES (%s, %s, %s)",
                (pedido_id, linea.producto, linea.cantidad))

# Después: un solo viaje con arrays (PostgreSQL)
cur.execute("""
    INSERT INTO lineas_pedido (pedido_id, producto_id, cantidad)
    SELECT %s, p, c FROM unnest(%s::int[], %s::int[]) AS t(p, c)""",
    (pedido_id, [l.producto for l in lineas], [l.cantidad for l in lineas]))
```

```python
# Oracle (python-oracledb): array DML en un viaje
cur.executemany("INSERT INTO lineas_pedido (pedido_id, producto_id, cantidad) VALUES (:1, :2, :3)",
                [(pedido_id, l.producto, l.cantidad) for l in lineas])
```

**Qué representa:** con RTT de 1,5 ms, 100 inserciones individuales cuestan ~150 ms solo de red; en un viaje, ~1,5 ms más la ejecución. Entre regiones, la diferencia es de segundos frente a decenas de milisegundos.

### 6.3 Modo pipeline (psycopg 3 sobre libpq, PostgreSQL 14+)

```python
with conn.pipeline():                              # las sentencias se envían sin esperar cada respuesta
    for evento in eventos:
        conn.execute("INSERT INTO auditoria (tipo, datos) VALUES (%s, %s)", (evento.tipo, evento.datos))
# Al salir del bloque se sincroniza y se reciben todos los resultados
```

**Qué representa:** la canalización mantiene la semántica de sentencias individuales pero solapa sus viajes; especialmente útil cuando la aplicación no puede agrupar las sentencias en una sola.

### 6.4 Diagnóstico: ¿la latencia está en la base de datos o fuera?

```sql
-- PostgreSQL: sesiones con transacción abierta esperando al cliente
SELECT pid, usename, application_name, state, wait_event_type, wait_event,
       now() - xact_start AS duracion_tx, now() - state_change AS en_este_estado
FROM   pg_stat_activity
WHERE  state IN ('idle in transaction', 'active') AND xact_start IS NOT NULL
ORDER  BY duracion_tx DESC LIMIT 20;

-- Oracle: distribución de la latencia de commit
SELECT wait_time_milli, wait_count FROM v$event_histogram
WHERE  event = 'log file sync' ORDER BY wait_time_milli;

-- Oracle: tiempo de una sesión repartido entre base de datos y cliente
SELECT event, total_waits, time_waited_micro / 1e6 AS segundos
FROM   v$session_event WHERE sid = :sid ORDER BY time_waited_micro DESC FETCH FIRST 5 ROWS ONLY;
```

**Qué representa:** si domina la espera del cliente (`idle in transaction`, `SQL*Net message from client`), el problema es el número de viajes o la lógica de la aplicación; si domina `log file sync`/`IO:WALSync`/`SyncRep`, el commit (almacenamiento o replicación síncrona); el histograma revela la cola.

### 6.5 Medición de red entre regiones

```bash
mtr --report --report-cycles 100 pg-fra.erp.example.com      # RTT por salto y pérdidas
iperf3 -c pg-fra.erp.example.com -t 30 -P 4                   # ancho de banda con 4 flujos paralelos
psql "host=pg-fra.erp.example.com dbname=erp" -c '\timing on' -c 'SELECT 1' -c 'SELECT 1'
```

**Qué representa:** las tres capas: red (RTT, pérdidas, ancho de banda) y viaje completo a la base de datos; un `SELECT 1` mide el suelo de latencia de cualquier consulta desde esa ubicación.

---

## 7. Latencia en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Latencia del commit | `synchronous_commit` por sesión/transacción | `COMMIT_WAIT`/`COMMIT_LOGGING` (`NOWAIT`, `BATCH`) por sesión/sentencia |
| Replicación síncrona | `synchronous_standby_names` (FIRST/ANY) | Data Guard SYNC/AFFIRM, `FASTSYNC` (NOAFFIRM), Far Sync |
| Canalización | Modo pipeline de libpq (PG 14+) | Pipelining en controladores 23ai |
| Lotes | `COPY`, arrays, `executemany` | Array DML, `FORALL`, `arraysize` |
| Diagnóstico | `pg_stat_statements`, eventos de espera, `pg_stat_replication` lags | AWR/ASH, `V$EVENT_HISTOGRAM`, `V$DATAGUARD_STATS` |
| Red | Parámetros TCP del SO, `tcp_keepalives_*` | SDU, búferes de Oracle Net |

---

## 8. Enfoque profesional DBA

- **Conocer los órdenes de magnitud** y el límite físico: 1 ms de RTT por cada 100 km de fibra.
- **Medir percentiles** (p95/p99) de extremo a extremo, no solo la media del servidor.
- **Situar aplicación y primario juntos** y gestionar qué ocurre tras un failover entre zonas/regiones.
- **Reducir viajes**: lotes, canalización, procedimientos, fetch por lotes.
- **Elegir la durabilidad** (síncrona, quórum, por transacción) conociendo su coste en latencia.
- **Construir presupuestos de latencia** para validar arquitecturas antes de implantarlas.
- **Diagnosticar con eventos de espera** dónde se gasta el tiempo.

---

## 9. Consideraciones técnicas

- **La distancia** impone un mínimo de latencia que ningún software elimina.
- **El número de viajes** multiplica el RTT: crítico entre zonas y regiones.
- **La replicación síncrona y el consenso** añaden al menos un RTT a cada commit.
- **La ventana TCP** limita el rendimiento en enlaces con mucho retardo.
- **La latencia de servidor** no incluye red ni colas del pool.
- **Reducir la durabilidad** para ganar latencia es una decisión de negocio (posible pérdida de datos).

---

## 10. Resumen conceptual

- **Latencia**: tiempo por operación; distinta del **rendimiento**; relacionadas por la **ley de Little**.
- **Límite físico**: ~1 ms de RTT por 100 km de fibra; órdenes de magnitud de memoria, disco, zona y región.
- **Componentes**: viajes de red × RTT, pool, planificación, ejecución, commit (fsync), replicación síncrona/consenso, transferencia.
- **Percentiles y cola**: p99 domina la experiencia cuando una petición hace muchas llamadas.
- **Reducción**: coubicación, menos viajes (lotes, pipeline, procedimientos), réplicas locales, cachés, durabilidad ajustada, quórum.
- **Medición**: red (`mtr`, `iperf3`), servidor (`pg_stat_statements`, AWR/ASH), eventos de espera y trazas de extremo a extremo.

---

## 11. Referencias y documentación

- [PostgreSQL — libpq Pipeline Mode](https://www.postgresql.org/docs/current/libpq-pipeline-mode.html)
- [PostgreSQL — WAL configuration (synchronous_commit, commit_delay)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL — The Cumulative Statistics System (wait events)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [Psycopg 3 — Pipeline mode](https://www.psycopg.org/psycopg3/docs/advanced/pipeline.html)
- [Oracle Database Net Services Administrator's Guide 19c (SDU, buffer sizes)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Database Performance Tuning Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [python-oracledb — Batch statement execution](https://python-oracledb.readthedocs.io/en/latest/user_guide/batch_statement.html)
- Dean, J.; Barroso, L. A. *The Tail at Scale* (Communications of the ACM, 2013)

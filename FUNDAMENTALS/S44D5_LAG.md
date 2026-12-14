# Semana 44 · Día 5 — Replicación y alta disponibilidad: Lag

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Lag (retraso de replicación)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

El **retraso de replicación** (*replication lag*) es la **distancia** entre el estado del primario y el estado de un standby. Puede medirse:

- En **bytes de WAL** (cuánto WAL generado por el primario no ha llegado o no se ha aplicado en el standby).
- En **tiempo** (cuánto tiempo tarda un cambio en llegar o hacerse visible en el standby, o cuánto tiempo hace desde la última transacción aplicada).

Y en distintas **fases**: envío, escritura, sincronización y aplicación.

### 1.2 Propósito

Medir y controlar el retraso permite:

- Conocer el **RPO real** en caso de failover asíncrono (lo no recibido se pierde).
- Estimar el **RTO** del failover (lo recibido pero no aplicado debe aplicarse antes de promover).
- Garantizar la **frescura** de los datos leídos en réplicas.
- Detectar **problemas** en la red, el standby o la carga.
- Dimensionar la **retención de WAL** (slots, `wal_keep_size`, archivo).

### 1.3 Importancia y contexto

El retraso es la métrica operativa central de cualquier sistema replicado. En los días anteriores se vio que los standbys asíncronos pueden quedarse atrás (día 4), que los conflictos pueden detener la aplicación (día 2) y que los slots retienen WAL mientras el standby no avanza (día 3). Hoy se estudia cómo medirlo correctamente, qué lo causa y cómo actuar.

---

## 2. Fundamentos y conceptos

### 2.1 Fases del retraso

```text
Primario                          Red                     Standby
pg_current_wal_lsn() ──► sent_lsn ─────────► write_lsn ──► flush_lsn ──► replay_lsn
        │                   │                   │             │              │
        └─ lag de envío ────┘                   │             │              │
                            └─ lag de red y escritura ────────┘              │
                                                              └─ lag de aplicación (replay)
```

| Fase | Medida | Qué la causa |
|---|---|---|
| **Envío** | `pg_current_wal_lsn() - sent_lsn` | Walsender lento, red saturada, standby que no consume |
| **Escritura** | `sent_lsn - write_lsn` | Red, latencia, walreceiver |
| **Sincronización** | `write_lsn - flush_lsn` | E/S del disco del standby |
| **Aplicación** | `flush_lsn - replay_lsn` | Proceso startup lento, conflictos con consultas, pausa, retraso intencionado |
| **Total** | `pg_current_wal_lsn() - replay_lsn` | Suma de todo lo anterior |

### 2.2 Retraso en bytes frente a retraso en tiempo

| | Bytes de WAL | Tiempo |
|---|---|---|
| Cálculo | Diferencia de LSN (`pg_wal_lsn_diff`) | `write_lag`, `flush_lag`, `replay_lag`; o marca de tiempo de la última transacción aplicada |
| Ventaja | Exacto, independiente de la actividad | Comprensible para negocio ("los datos de la réplica tienen 40 s de antigüedad") |
| Limitación | 100 MB pueden ser 1 s en un sistema muy activo o 1 hora en uno tranquilo | Puede ser engañoso cuando el primario está inactivo |

Se recomienda supervisar **ambos**.

### 2.3 `write_lag`, `flush_lag`, `replay_lag` (PG 10+)

Disponibles en `pg_stat_replication` del primario, miden el **tiempo** transcurrido entre que el primario escribió y sincronizó localmente un WAL reciente y que recibió la confirmación del standby de haberlo escrito, sincronizado o aplicado.

- Reflejan la **latencia de una transacción** al ser replicada en cada fase (lo que esperaría un commit síncrono en ese nivel).
- Si el primario está **inactivo** (no genera WAL), los valores se mantienen hasta la última actividad y, tras confirmarse todo, pasan a `NULL`.
- No miden cuánto **WAL pendiente** hay: un standby con mucho WAL pendiente pero procesando a buen ritmo puede mostrar valores de tiempo pequeños para la transacción más reciente medida.

### 2.4 Retraso medido desde el standby

| Función | Significado |
|---|---|
| `pg_last_wal_receive_lsn()` | Último WAL recibido y sincronizado |
| `pg_last_wal_replay_lsn()` | Último WAL aplicado |
| `pg_last_xact_replay_timestamp()` | Hora (en el primario) del commit de la última transacción aplicada |
| `now() - pg_last_xact_replay_timestamp()` | "Antigüedad" de los datos del standby |

**Trampa clásica:** si el primario no tiene actividad durante 10 minutos, `now() - pg_last_xact_replay_timestamp()` mostrará 10 minutos de "retraso" aunque el standby esté perfectamente al día. Para distinguirlo, se compara con `pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn()` (sin WAL pendiente de aplicar), o se usa una tabla de **latido** (*heartbeat*) actualizada periódicamente en el primario.

### 2.5 Retraso intencionado

`recovery_min_apply_delay` (día 2) produce un retraso de aplicación **deliberado**. En esos standbys, el retraso de replay esperado es el configurado; lo relevante es que el retraso de **recepción** sea bajo (el WAL está a salvo en el standby aunque no se aplique).

---

## 3. Arquitectura: causas del retraso

### 3.1 Causas por fase

| Fase | Causa | Indicadores |
|---|---|---|
| **Envío/red** | Ancho de banda insuficiente frente a la generación de WAL | Diferencia `current - sent` creciente; uso de red al 100 % |
| | Latencia alta (larga distancia) | `write_lag` alto incluso con poco WAL |
| | Pérdida de paquetes, retransmisiones | Métricas de red |
| | Standby desconectado | Sin fila en `pg_stat_replication`; `pg_stat_wal_receiver` sin `streaming` |
| **Escritura/sincronización en el standby** | Disco lento o saturado | `flush_lag - write_lag` alto; latencias de E/S en el standby |
| **Aplicación** | Proceso startup **monoproceso** que no da abasto | `replay_lag` creciente con CPU del startup al 100 % o esperas de E/S |
| | **Conflictos** de recuperación: el startup espera a consultas (hasta `max_standby_streaming_delay`) | Retrasos en escalones; `pg_stat_database_conflicts`; consultas largas en el standby |
| | Operaciones costosas de reproducir (por ejemplo, `VACUUM` de tablas enormes, creación de índices, `DROP` de muchas relaciones) | Picos de retraso coincidentes con mantenimiento en el primario |
| | Pausa manual (`pg_wal_replay_pause()`) | `pg_get_wal_replay_pause_state() = 'paused'` |
| | Retraso intencionado | `recovery_min_apply_delay` |
| **Primario** | Picos de generación de WAL (cargas masivas, `UPDATE` masivos, `VACUUM FULL`, reindexaciones) | Generación de WAL por minuto (`pg_stat_wal`, S39D4) |
| | Muchos standbys conectados al primario | Carga de walsenders |

### 3.2 El proceso startup como cuello de botella

En el primario, el WAL lo generan **muchos backends en paralelo**; en el standby lo aplica **un único proceso**. En cargas de escritura muy intensas y dispersas, la aplicación puede no seguir el ritmo:

- El startup lee cada registro, localiza el bloque (posiblemente leyéndolo del disco) y aplica el cambio.
- Si los bloques no están en `shared_buffers` del standby, cada registro puede implicar una lectura aleatoria.
- **`recovery_prefetch`** (PG 15+, por defecto `try`) anticipa la lectura de bloques referenciados en el WAL (*prefetch*), reduciendo las esperas de E/S. Su efectividad depende de `maintenance_io_concurrency` y del almacenamiento.
- Un standby con menos memoria, CPU o E/S que el primario es más propenso a acumular retraso.

### 3.3 Retraso y conflictos

```text
Consulta larga en el standby (snapshot antiguo)
        │
        ▼
Llega WAL de VACUUM que elimina filas que esa consulta necesita
        │
        ▼
El startup espera hasta max_standby_streaming_delay (p. ej. 30 s)
        │
        ├── la consulta termina antes → el startup continúa (retraso transitorio)
        └── no termina → la consulta se cancela y el startup continúa
```

Con `max_standby_streaming_delay = -1`, el startup puede esperar **indefinidamente**: el retraso de replay crece sin límite mientras dure la consulta.

---

## 4. Funcionamiento interno: cómo se miden los retrasos

### 4.1 Confirmaciones del standby

El walreceiver envía al walsender mensajes de estado con:

- `write`, `flush` y `apply` LSN.
- Marca de tiempo del mensaje.
- Si se solicita respuesta.

Se envían al menos cada **`wal_receiver_status_interval`** (por defecto 10 s), y además tras escribir/sincronizar/aplicar WAL cuando hay replicación síncrona o cuando el primario lo pide. El primario usa esos mensajes para calcular `write_lag`, `flush_lag` y `replay_lag` comparando con las marcas de tiempo de cuándo generó esos LSN.

### 4.2 Retraso visible para la aplicación

Para una aplicación que lee de una réplica, lo que importa es: "¿cuánto tiempo después de confirmarse una transacción en el primario la veo en la réplica?". Es aproximadamente:

```text
retraso de visibilidad ≈ replay_lag (en estado estable)
                       + retraso adicional en picos o conflictos
```

Para garantías estrictas, se usa `remote_apply` (día 4) o la aplicación espera a que el standby alcance el LSN de su escritura.

### 4.3 Retraso y RPO/RTO en un failover

| Medida en el momento del fallo | Consecuencia |
|---|---|
| WAL **no recibido** por el standby (`current - flush` en el primario) | **Pérdida de datos** (RPO) si se promueve ese standby |
| WAL **recibido pero no aplicado** (`flush - replay`) | No se pierde, pero **debe aplicarse antes** de completar la promoción: alarga el **RTO** |

Por eso las herramientas de HA consideran ambos: eligen el standby con más WAL **recibido** y pueden negarse a promover si el retraso supera un umbral (por ejemplo, `maximum_lag_on_failover` en Patroni).

---

## 5. Conceptos técnicos importantes

### 5.1 Tabla de latido (heartbeat)

Para medir el retraso real en tiempo, independientemente de la actividad:

1. En el primario, un proceso actualiza cada pocos segundos una fila con `now()`.
2. En el standby, el retraso es `now() - valor_de_la_fila`.

Así, el retraso se mide de forma continua incluso sin carga, y se incluye en él todo el camino (envío, escritura y aplicación). Requiere relojes sincronizados (NTP/chrony) entre servidores.

### 5.2 Umbrales y alertas

| Métrica | Ejemplo de umbral | Motivo |
|---|---|---|
| Retraso de recepción (bytes) en standby de HA | > 16 MB o > 10 s | Riesgo de pérdida de datos en failover |
| `replay_lag` en standby de HA | > 30 s | RTO de failover y frescura de lecturas |
| `replay_lag` en standby de informes | > 30 min | Datos demasiado antiguos para los informes |
| Standby sin conexión | > 1 min | Retraso creciente y retención de WAL |
| WAL retenido por el slot del standby | Umbral según espacio | Riesgo para el primario |
| Conflictos por minuto | Crecientes | Necesidad de ajustar consultas o parámetros |

Los umbrales dependen del rol de cada standby.

### 5.3 Reducir el retraso

| Causa | Acción |
|---|---|
| Red | Más ancho de banda, compresión (por ejemplo, red/VPN con compresión; `wal_compression` reduce el volumen de imágenes completas), standby en cascada en el sitio remoto |
| Disco del standby | Almacenamiento equivalente al primario; WAL en volumen rápido |
| Aplicación (startup) | Más memoria (`shared_buffers`) y E/S en el standby; `recovery_prefetch`; evitar picos masivos de WAL en el primario (cargas por lotes más pequeños) |
| Conflictos | Ajustar `max_standby_streaming_delay`; mover consultas largas a otro standby; `hot_standby_feedback` (con su coste) |
| Picos de mantenimiento | Programar `VACUUM FULL`, reindexaciones y cargas masivas fuera de los picos; preferir `REINDEX CONCURRENTLY` y técnicas menos agresivas |
| Standby subdimensionado | Igualar recursos con el primario (especialmente en standbys candidatos a failover) |

### 5.4 Lag y slots

Un standby con retraso creciente hace que su slot retenga cada vez más WAL en el primario (día 3). Un retraso que no se recupera es, a la vez, un problema de RPO/RTO y un riesgo de **espacio** en el primario.

### 5.5 Lag en la replicación en cascada

En una cascada, el retraso de un standby final es la **suma** del retraso entre primario e intermedio y entre intermedio y final. El primario no ve directamente a los standbys en cascada: hay que medirlos en el standby intermedio (`pg_stat_replication` del intermedio) o con heartbeat.

---

## 6. Ejemplos ilustrativos

### 6.1 Retraso completo desde el primario

```sql
SELECT application_name,
       state,
       sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn))   AS pendiente_envio,
       pg_size_pretty(pg_wal_lsn_diff(sent_lsn, flush_lsn))              AS pendiente_flush,
       pg_size_pretty(pg_wal_lsn_diff(flush_lsn, replay_lsn))            AS pendiente_replay,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS total,
       write_lag, flush_lag, replay_lag
FROM   pg_stat_replication
ORDER  BY pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) DESC;
```

```text
 application_name | state     | sync_state | pendiente_envio | pendiente_flush | pendiente_replay | total   | write_lag | flush_lag | replay_lag
------------------+-----------+------------+-----------------+-----------------+------------------+---------+-----------+-----------+------------
 db04             | streaming | async      | 0 bytes         | 1840 kB         | 6312 MB          | 6314 MB | 00:00:00.04 | 00:00:00.05 | 00:12:41.3
 db02             | streaming | sync       | 0 bytes         | 0 bytes         | 120 kB           | 120 kB  | 00:00:00.0004 | 00:00:00.0009 | 00:00:00.002
```

**Interpretación:** `db04` recibe el WAL casi al instante (envío y flush mínimos: no hay riesgo de pérdida de datos), pero tiene **6 GB pendientes de aplicar** y más de 12 minutos de retraso de aplicación. La causa está en la fase de replay: conflictos con consultas largas o un startup que no da abasto. `db02` está prácticamente al día.

### 6.2 Retraso desde el standby, distinguiendo inactividad

```sql
SELECT pg_is_in_recovery()                                     AS en_recuperacion,
       pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn()    AS todo_aplicado,
       pg_size_pretty(pg_wal_lsn_diff(pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn())) AS pendiente_aplicar,
       CASE WHEN pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn()
            THEN interval '0'
            ELSE now() - pg_last_xact_replay_timestamp()
       END                                                     AS retraso_aplicacion;
```

**Qué representa:** si todo lo recibido está aplicado, el retraso de aplicación se considera cero (aunque la última transacción sea antigua porque el primario está inactivo). No detecta el retraso de **recepción** (si el standby está desconectado, no sabe lo que no ha recibido): para eso se usa `pg_stat_wal_receiver` o el heartbeat.

### 6.3 Tabla de latido

```sql
-- En el primario
CREATE TABLE dba.heartbeat (id int PRIMARY KEY, ts timestamptz NOT NULL);
INSERT INTO dba.heartbeat VALUES (1, now());

-- Tarea programada cada 5 s (pg_cron, cron del SO o agente de monitorización)
UPDATE dba.heartbeat SET ts = now() WHERE id = 1;
```

```sql
-- En cualquier standby (incluidos los de cascada)
SELECT now() - ts AS retraso_real FROM dba.heartbeat WHERE id = 1;
--  retraso_real
-- --------------
--  00:00:01.84
```

**Qué representa:** retraso de extremo a extremo con una resolución de unos segundos, válido aunque no haya actividad de la aplicación y medible en standbys en cascada que el primario no ve.

### 6.4 Diagnóstico de retraso de aplicación por conflictos

```sql
-- En el standby db04
SELECT pid, usename, state, now() - xact_start AS duracion, left(query, 60)
FROM   pg_stat_activity
WHERE  backend_type = 'client backend' AND state <> 'idle'
ORDER  BY xact_start
LIMIT  5;

SELECT backend_type, wait_event_type, wait_event
FROM   pg_stat_activity
WHERE  backend_type = 'startup';
```

```text
 backend_type | wait_event_type | wait_event
--------------+-----------------+--------------------------
 startup      | IPC             | RecoveryConflictSnapshot
```

**Interpretación:** el proceso startup está esperando por un conflicto de snapshot con una consulta del standby (el nombre exacto del evento puede variar según la versión). Si `max_standby_streaming_delay` es alto o `-1`, seguirá esperando: de ahí los 12 minutos de retraso del ejemplo 6.1.

### 6.5 Generación de WAL frente a capacidad de aplicación

```sql
-- En el primario: WAL generado en el último minuto (muestreo, S39D4)
SELECT pg_current_wal_lsn();  -- muestra 1
-- ... 60 s después
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), 'B/7A000000')) AS wal_por_minuto;
--  2,4 GB

-- En el standby: velocidad de aplicación en el mismo intervalo
SELECT pg_last_wal_replay_lsn();  -- muestra 1 y muestra 2 → 1,6 GB/min
```

**Interpretación:** el primario genera 2,4 GB/min y el standby aplica 1,6 GB/min: el retraso crecerá mientras dure la carga (por ejemplo, una carga masiva). Si es puntual, se recuperará después; si es la carga habitual, el standby necesita más recursos o hay que reducir el volumen de WAL.

### 6.6 Alerta combinada (ejemplo de consulta para monitorización)

```sql
SELECT application_name,
       CASE
         WHEN state <> 'streaming'                                          THEN 'CRITICAL: no streaming'
         WHEN pg_wal_lsn_diff(pg_current_wal_lsn(), flush_lsn) > 64*1024^2 THEN 'CRITICAL: riesgo de pérdida > 64 MB'
         WHEN replay_lag > interval '60 seconds'                             THEN 'WARNING: replay_lag > 60 s'
         ELSE 'OK'
       END AS estado
FROM   pg_stat_replication;
```

**Qué representa:** una evaluación por standby que distingue el riesgo de pérdida de datos (WAL no recibido) del retraso de aplicación. Se complementa con una alerta cuando un standby esperado **no aparece** en la vista.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Data Guard |
|---|---|---|
| Retraso de transporte | `pg_current_wal_lsn() - flush_lsn`, `write_lag`/`flush_lag` | **Transport lag** (`V$DATAGUARD_STATS`) |
| Retraso de aplicación | `replay_lag`, `flush_lsn - replay_lsn` | **Apply lag** (`V$DATAGUARD_STATS`) |
| Aplicación | Proceso startup único (con prefetch) | Redo Apply multiproceso |
| Retraso intencionado | `recovery_min_apply_delay` | `DELAY` en el destino |
| Umbral para failover automático | Configurado en la herramienta de HA | `FastStartFailoverLagLimit` en el broker |
| Conflictos de lectura | Pueden detener la aplicación | Active Data Guard no detiene Redo Apply por consultas de la misma forma |

El retraso en Data Guard se estudia en la semana 48.

---

## 8. Enfoque profesional DBA

- **Medir todas las fases**: recepción (riesgo de pérdida), aplicación (RTO y frescura) y total.
- **Usar bytes y tiempo**, y una **tabla de latido** para retrasos reales independientes de la actividad.
- **Definir umbrales por rol** del standby (HA, DR, informes, con retraso).
- **Investigar la causa por fase**: red, disco, startup, conflictos o picos del primario.
- **Dimensionar los standbys candidatos a failover** como el primario.
- **Separar standbys** de HA (consultas cortas, retraso mínimo) y de informes (consultas largas, retraso tolerado).
- **Programar operaciones masivas** pensando en su impacto en las réplicas.
- **Integrar el retraso** en las decisiones de failover (herramientas de HA) y en la comunicación con negocio (frescura de datos en réplicas).
- **Vigilar la relación** entre retraso y retención de WAL en slots.

---

## 9. Consideraciones técnicas

- **`now() - pg_last_xact_replay_timestamp()`** sobrestima el retraso cuando el primario está inactivo.
- **`write_lag`/`flush_lag`/`replay_lag`** pasan a `NULL` sin actividad y no indican el volumen pendiente.
- **Un standby desconectado no informa** de su retraso: hay que alertar por su ausencia.
- **El startup es monoproceso**: cargas de escritura muy intensas pueden superar su capacidad.
- **`max_standby_streaming_delay = -1`** permite retrasos ilimitados por consultas.
- **Los standbys en cascada** acumulan retrasos y no son visibles desde el primario.
- **El heartbeat requiere relojes sincronizados.**
- **El retraso de recepción** determina la pérdida de datos en failover asíncrono; el de aplicación, el tiempo de promoción.

---

## 10. Resumen conceptual

- El **lag** es la distancia entre primario y standby, en **bytes de WAL** o en **tiempo**, en las fases de **envío, escritura, sincronización y aplicación**.
- Se mide en el primario con **`pg_stat_replication`** (`sent/write/flush/replay_lsn`, `write/flush/replay_lag`) y en el standby con **`pg_last_wal_receive_lsn()`**, **`pg_last_wal_replay_lsn()`** y **`pg_last_xact_replay_timestamp()`**.
- La **tabla de latido** mide el retraso real de extremo a extremo.
- Causas: **red**, **disco del standby**, **proceso startup monoproceso**, **conflictos** con consultas, **picos de WAL** y **retrasos intencionados**.
- El WAL **no recibido** es pérdida de datos potencial (RPO); el **recibido no aplicado** alarga la promoción (RTO).
- Los umbrales y acciones dependen del **rol** de cada standby.

---

## 11. Referencias y documentación

- [Monitoring — Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-MONITORING)
- [pg_stat_replication](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)
- [pg_stat_wal_receiver](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-WAL-RECEIVER-VIEW)
- [Recovery Information Functions (pg_last_wal_replay_lsn, pg_last_xact_replay_timestamp)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-INFO-TABLE)
- [Hot Standby — Handling Query Conflicts](https://www.postgresql.org/docs/current/hot-standby.html#HOT-STANDBY-CONFLICT)
- [Write Ahead Log — Recovery (recovery_prefetch)](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY)
- [pg_stat_recovery_prefetch](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-RECOVERY-PREFETCH)
- [Oracle Data Guard Concepts and Administration — Monitoring Data Guard (V$DATAGUARD_STATS)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/) (referencia comparativa)

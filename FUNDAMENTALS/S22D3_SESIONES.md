# Sesiones en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** el modelo de un proceso por conexión, los parámetros de conexión y `pg_hba.conf` se estudiaron en [S15D3](S15D3_CONEXIONES.md); los bloqueos y el árbol de bloqueos, en [S11D5](S11D5_LOCKS_DEADLOCKS.md). Este documento estudia la **sesión** como objeto de observación y control operativo: su **ciclo de vida** y sus **estados** (`active`, `idle`, `idle in transaction`, `idle in transaction (aborted)`, `fastpath function call`, `disabled`); la vista **`pg_stat_activity`** columna a columna (tipos de proceso, tiempos, eventos de espera, `backend_xmin`, `query_id`, procesos paralelos); los **eventos de espera** y su interpretación; las sesiones **bloqueadas** (`pg_blocking_pids`); las sesiones **problemáticas** (transacciones largas, `idle in transaction`, sesiones que retienen el horizonte de limpieza); la **memoria** de una sesión; los **tiempos máximos** (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `idle_session_timeout`, `transaction_timeout`); la **cancelación y terminación** de sesiones; el **estado de la sesión** (parámetros, `application_name`, tablas temporales, sentencias preparadas); y la identificación de las sesiones en los registros. Las conexiones como recurso (*pools*, límites, saturación) se estudian en [S22D4](S22D4_CONEXIONES.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Una **sesión** es el contexto de trabajo de un cliente conectado: un proceso servidor dedicado, un usuario, una base de datos, unos parámetros y, en cada momento, quizá una transacción y una sentencia en curso. Casi todos los incidentes operativos de PostgreSQL se manifiestan —y se resuelven— a nivel de sesión:

- Una consulta que lleva horas ejecutándose y consume recursos.
- Una sesión **`idle in transaction`** que bloquea a otras o impide que *vacuum* limpie.
- Una cadena de sesiones bloqueadas detrás de un DDL.
- Una aplicación que deja conexiones abiertas sin uso.
- Un proceso que consume mucha memoria.

El DBA debe saber **observar** las sesiones (`pg_stat_activity` y vistas relacionadas), **interpretar** sus estados y esperas, **identificar** a quién pertenecen y **actuar** (configurar tiempos máximos, cancelar, terminar) con criterio.

---

## 2. Fundamentos y conceptos

### 2.1. Ciclo de vida de una sesión

1. El cliente se conecta; el *postmaster* crea un **proceso servidor** (*backend*) que autentica al cliente ([S15D3](S15D3_CONEXIONES.md), sección 3.1).
2. La sesión aplica los parámetros por defecto (configuración, por base, por rol, por base y rol) y los que envía el cliente (`application_name`, `options`).
3. La sesión alterna entre **ejecutar** sentencias y **esperar** al cliente, dentro o fuera de transacciones.
4. Al desconectarse (o ser terminada), el proceso libera sus recursos: revierte la transacción abierta, elimina las tablas temporales, libera los bloqueos y los bloqueos de asesoramiento de sesión.

### 2.2. Estados (`pg_stat_activity.state`)

| Estado | Significado | ¿Problemático? |
| --- | --- | --- |
| **`active`** | Ejecutando una sentencia (puede estar esperando un bloqueo o E/S: ver `wait_event`) | Si dura mucho o espera bloqueos |
| **`idle`** | Esperando una orden del cliente, **sin** transacción abierta | Consume una conexión y memoria, pero no retiene recursos transaccionales |
| **`idle in transaction`** | Esperando al cliente **con una transacción abierta** | **Sí** si se prolonga: retiene bloqueos y el horizonte de *vacuum* |
| **`idle in transaction (aborted)`** | Transacción fallida esperando `ROLLBACK` | Similar |
| `fastpath function call` | Ejecutando una función por la interfaz *fast-path* | Raro |
| `disabled` | `track_activities` desactivado para la sesión | — |

### 2.3. `pg_stat_activity`

| Grupo | Columnas |
| --- | --- |
| Identidad | `pid`, `datname`, `usename`, `application_name`, `client_addr`, `client_hostname`, `client_port`, **`backend_type`** |
| Tiempos | `backend_start` (conexión), **`xact_start`** (transacción), **`query_start`** (sentencia actual o última), **`state_change`** |
| Estado | `state`, **`wait_event_type`**, **`wait_event`** |
| Transacción | `backend_xid` (XID asignado si ha escrito), **`backend_xmin`** (horizonte de su instantánea) |
| Sentencia | `query` (actual o **última** si está `idle`), **`query_id`** (14+, con `compute_query_id`) |
| Paralelismo | **`leader_pid`** (13+): los trabajadores paralelos apuntan al líder |

| `backend_type` | Proceso |
| --- | --- |
| `client backend` | Sesiones de clientes |
| `autovacuum launcher`, `autovacuum worker` | Autovacuum |
| `background writer`, `checkpointer`, `walwriter`, `archiver` | Procesos auxiliares |
| `walsender`, `walreceiver`, `startup` | Replicación y recuperación |
| `parallel worker` | Trabajadores de consultas paralelas |
| `logical replication launcher/worker` | Replicación lógica |
| Nombre de una extensión | Trabajadores en segundo plano (por ejemplo, `pg_cron scheduler`) |

Vistas complementarias por sesión: `pg_stat_ssl` (cifrado), `pg_stat_gssapi`, `pg_locks` (bloqueos), `pg_stat_progress_*` (progreso) ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)).

### 2.4. Eventos de espera

| `wait_event_type` | Significado | Ejemplos de `wait_event` |
| --- | --- | --- |
| **`Lock`** | Espera de un bloqueo pesado | `relation`, `transactionid`, `tuple`, `advisory` |
| **`LWLock`** | Bloqueo ligero de estructuras internas | `WALWrite`, `BufferContent`, `LockManager`, `SubtransSLRU`, `MultiXactOffsetSLRU` |
| **`IO`** | Operación de E/S | `DataFileRead`, `WALWrite`, `WALSync`, `BufFileRead` |
| **`Client`** | Esperando al cliente | `ClientRead` (normal en `idle`), `ClientWrite` (el cliente no consume los resultados) |
| `Activity` | Proceso auxiliar inactivo | `CheckpointerMain`, `AutovacuumMain`, `WalSenderMain` |
| `IPC` | Comunicación entre procesos | `BgWorkerShutdown`, `ExecuteGather`, `SyncRep` (réplica síncrona) |
| `Timeout` | Espera temporizada | `PgSleep`, `VacuumDelay` |
| `BufferPin` | Espera a que se libere un búfer | — |
| `Extension` | Espera definida por una extensión | — |
| `NULL` con `state = active` | **En CPU** (no espera) | — |

`pg_wait_events` (17+) describe cada evento. Las esperas son **instantáneas**: para conocer su distribución en el tiempo hay que **muestrear** `pg_stat_activity` periódicamente (o usar extensiones como `pg_wait_sampling`).

### 2.5. Tiempos máximos

| Parámetro | Efecto | Ámbito recomendado |
| --- | --- | --- |
| **`statement_timeout`** | Cancela sentencias que superen el tiempo | Por rol o base (aplicaciones OLTP, usuarios de informes) |
| **`lock_timeout`** | Cancela la sentencia si espera un bloqueo más de lo indicado | Sesiones que ejecutan DDL ([S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 5.6) |
| **`idle_in_transaction_session_timeout`** | **Termina** la sesión que permanece `idle in transaction` más del tiempo | Global o por rol: protege de transacciones abandonadas |
| `idle_session_timeout` (14+) | Termina sesiones `idle` (sin transacción) | Con cuidado: los *pools* mantienen conexiones inactivas |
| **`transaction_timeout`** (17+) | Termina la sesión cuya transacción supera el tiempo total | Límite de duración de transacciones |
| `client_connection_check_interval` (14+) | Comprueba periódicamente si el cliente sigue conectado durante consultas largas | Cancelar trabajo de clientes desaparecidos |
| `deadlock_timeout` | Espera antes de buscar deadlocks (y de registrar esperas con `log_lock_waits`) | — |

### 2.6. Cancelar y terminar

| Función | Efecto | Quién puede |
| --- | --- | --- |
| **`pg_cancel_backend(pid)`** | Cancela la **sentencia** en curso (señal `SIGINT`); la sesión sigue conectada; la transacción queda abortada | El propio usuario, miembros de `pg_signal_backend` (salvo superusuarios), superusuarios |
| **`pg_terminate_backend(pid [, timeout])`** | **Termina la sesión** (`SIGTERM`): revierte la transacción y cierra la conexión; con `timeout` (14+) espera a que termine | Igual |

Nunca se debe matar un proceso servidor con `kill -9` desde el sistema operativo: el *postmaster* lo interpreta como una caída que puede haber dejado la memoria compartida inconsistente y **reinicia todas las sesiones** (recuperación de la instancia).

### 2.7. Estado de una sesión

| Elemento | Detalle |
| --- | --- |
| Parámetros | `SET` (sesión o `LOCAL` a la transacción); `RESET`; `SHOW`; valores visibles en `pg_settings` con `source = 'session'` |
| `application_name` | Identifica el programa: fundamental para el diagnóstico; se fija en la cadena de conexión |
| Tablas temporales | Propias de la sesión (esquema `pg_temp_N`) |
| Sentencias preparadas | `pg_prepared_statements` |
| Cursores | `pg_cursors` |
| Bloqueos de asesoramiento de sesión | Se mantienen hasta liberarlos o desconectar |
| `search_path`, rol actual (`SET ROLE`) | Afectan a la resolución de nombres y a los privilegios |
| Memoria | `pg_backend_memory_contexts` (sesión propia); `pg_log_backend_memory_contexts(pid)` vuelca la de otra sesión al registro (14+) |

Estos elementos explican las incompatibilidades con los *pools* en modo transacción ([S22D4](S22D4_CONEXIONES.md)).

---

## 3. Arquitectura y componentes

### 3.1. Sesiones y horizonte de limpieza

El **`backend_xmin`** de una sesión es el XID más antiguo que su instantánea necesita ver. *Vacuum* no puede eliminar versiones de filas más recientes que el **mínimo** de todos los `backend_xmin` (y de los *slots* de replicación, transacciones preparadas y réplicas con `hot_standby_feedback`) ([S17D4](S17D4_VACUUM.md)).

| Sesión | Efecto en el horizonte |
| --- | --- |
| Consulta larga en `REPEATABLE READ` o `SERIALIZABLE` | Retiene el horizonte durante **toda la transacción** |
| Consulta larga en `READ COMMITTED` | Durante la **sentencia** |
| `idle in transaction` tras una lectura (transacción con instantánea) | Retiene el horizonte **indefinidamente** |
| `idle` sin transacción | No lo retiene |

Por eso una única sesión olvidada en `idle in transaction` puede provocar **hinchazón** en todas las tablas de la base.

### 3.2. Sesiones en los registros

| Parámetro | Uso |
| --- | --- |
| `log_line_prefix` con `%p` (pid), `%u`, `%d`, `%a` (aplicación), `%h` (cliente), `%c` (id de sesión), `%x` (XID), `%Q` (query_id, 14+) | Correlacionar registros con sesiones ([S15D4](S15D4_LOGS.md)) |
| `log_connections`, `log_disconnections` | Inicio y fin de cada sesión (con su duración) |
| `log_min_duration_statement` | Sentencias lentas |
| `log_lock_waits` | Esperas de bloqueo superiores a `deadlock_timeout` |

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre al cancelar una sentencia

1. `pg_cancel_backend(pid)` envía `SIGINT` al proceso.
2. El proceso activa una marca de interrupción; en el siguiente **punto de comprobación** (`CHECK_FOR_INTERRUPTS`, presente en los bucles de ejecución, esperas y E/S), lanza el error `canceling statement due to user request`.
3. La transacción queda abortada; el cliente debe hacer `ROLLBACK`.

Si el proceso está en una zona sin puntos de comprobación (por ejemplo, ciertas llamadas a bibliotecas externas o código C de extensiones), la cancelación tarda o no surte efecto; entonces se usa `pg_terminate_backend`, que también actúa en esos puntos. Una sesión que no responde a ninguna de las dos indica un problema más grave (E/S bloqueada en el núcleo, por ejemplo).

### 4.2. Sesiones paralelas

Una consulta paralela tiene un proceso **líder** y varios **trabajadores** (`backend_type = 'parallel worker'`, `leader_pid` = pid del líder). Cancelar o terminar al líder detiene a sus trabajadores. Las esperas `IPC:ExecuteGather` en el líder indican que espera resultados de los trabajadores.

---

## 5. Conceptos técnicos importantes

### 5.1. Sesiones problemáticas y actuación

| Patrón | Detección | Actuación |
| --- | --- | --- |
| Sentencia muy larga | `now() - query_start` con `state = 'active'` | Analizar el plan; cancelar si procede; `statement_timeout` |
| `idle in transaction` prolongada | `now() - state_change` con ese estado | Terminar; corregir la aplicación; `idle_in_transaction_session_timeout` |
| Transacción muy antigua | `now() - xact_start` | Identificar la aplicación; `transaction_timeout` |
| Sesión que retiene el horizonte | `age(backend_xmin)` alto | Terminar si bloquea la limpieza de forma grave |
| Cadena de bloqueos | `pg_blocking_pids(pid)` | Actuar sobre la cabeza de la cadena ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| Muchas sesiones en una espera de `LWLock` | Agrupación por `wait_event` | Contención interna (por ejemplo, `LockManager` con muchas particiones, `SubtransSLRU` con muchos *savepoints*) |
| `ClientWrite` | Cliente que no lee los resultados | Revisar la aplicación o la red |
| Sesión con mucha memoria | Memoria del proceso en el SO, `pg_log_backend_memory_contexts` | Revisar la consulta y `work_mem` |

Antes de terminar una sesión: identificar **quién** es (aplicación, usuario, origen), **qué** hace y **qué** implica revertir su transacción (una reversión larga también tarda).

### 5.2. Sesiones en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Vista principal | `pg_stat_activity` | `V$SESSION` (+ `V$PROCESS`) |
| Identificador | `pid` | `SID`, `SERIAL#` (+ `SPID` del proceso) |
| Estados | `active`, `idle`, `idle in transaction` | `ACTIVE`, `INACTIVE` (+ transacción en `V$TRANSACTION`) |
| Eventos de espera | Instantáneos | Instantáneos + acumulados (`V$SESSION_EVENT`) + historial (ASH, licencia) |
| Bloqueadores | `pg_blocking_pids` | `BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION` |
| Cancelar / terminar | `pg_cancel_backend` / `pg_terminate_backend` | `ALTER SYSTEM CANCEL SQL` / `ALTER SYSTEM KILL SESSION` / `DISCONNECT SESSION` |
| Identificación de la aplicación | `application_name` | `MODULE`, `ACTION`, `CLIENT_IDENTIFIER`, `PROGRAM` |
| Sesión sin transacción con impacto | No retiene horizonte | — |
| Transacción abierta inactiva | Retiene el horizonte de *vacuum* | Retiene *undo* `ACTIVE` y bloqueos |

---

## 6. Ejemplos ilustrativos

### 6.1. Vista general de las sesiones de clientes

```sql
SELECT pid, usename, datname, application_name, client_addr, state,
       wait_event_type || ':' || wait_event AS espera,
       now() - xact_start  AS duracion_tx,
       now() - query_start AS duracion_sentencia,
       LEFT(regexp_replace(query, '\s+', ' ', 'g'), 60) AS consulta
FROM   pg_stat_activity
WHERE  backend_type = 'client backend' AND pid <> pg_backend_pid()
ORDER  BY xact_start NULLS LAST;
```

### 6.2. Recuento por estado y espera

```sql
SELECT state, wait_event_type, wait_event, COUNT(*)
FROM   pg_stat_activity
WHERE  backend_type = 'client backend'
GROUP  BY 1, 2, 3 ORDER BY 4 DESC;
```

```text
        state        | wait_event_type |  wait_event   | count
---------------------+-----------------+---------------+-------
 idle                | Client          | ClientRead    |   184
 active              |                 |               |    12
 active              | IO              | DataFileRead  |     7
 idle in transaction | Client          | ClientRead    |     5
 active              | Lock            | transactionid |     3
```

### 6.3. Sesiones `idle in transaction` y su efecto en el horizonte

```sql
SELECT pid, usename, application_name, client_addr,
       now() - state_change AS inactiva_desde,
       now() - xact_start   AS transaccion_desde,
       age(backend_xmin)    AS edad_xmin,
       LEFT(query, 60)      AS ultima_sentencia
FROM   pg_stat_activity
WHERE  state LIKE 'idle in transaction%'
ORDER  BY xact_start;
```

### 6.4. Sesiones bloqueadas y sus bloqueadores

```sql
SELECT a.pid AS bloqueada, a.usename, now() - a.query_start AS esperando,
       pg_blocking_pids(a.pid) AS bloqueadores,
       LEFT(a.query, 50) AS consulta
FROM   pg_stat_activity a
WHERE  cardinality(pg_blocking_pids(a.pid)) > 0;
```

### 6.5. Tiempos máximos por rol y base

```sql
ALTER ROLE app_user SET statement_timeout = '30s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '5min';
ALTER ROLE informes SET statement_timeout = '15min';
ALTER DATABASE ventas SET transaction_timeout = '1h';        -- 17+
ALTER ROLE dba_migraciones SET lock_timeout = '5s';
```

### 6.6. Cancelar y terminar

```sql
-- Cancelar las sentencias de más de 30 minutos de un usuario de informes
SELECT pid, pg_cancel_backend(pid)
FROM   pg_stat_activity
WHERE  usename = 'informes' AND state = 'active' AND now() - query_start > interval '30 minutes';

-- Terminar sesiones idle in transaction de más de una hora, esperando hasta 5 s
SELECT pid, pg_terminate_backend(pid, 5000)
FROM   pg_stat_activity
WHERE  state = 'idle in transaction' AND now() - state_change > interval '1 hour';
```

### 6.7. Memoria de una sesión

```sql
SELECT pg_log_backend_memory_contexts(48211);     -- vuelca los contextos al registro del servidor
```

```text
LOG:  logging memory contexts of PID 48211
LOG:  level: 0; TopMemoryContext: 97664 total in 5 blocks; ...
LOG:  level: 1; ExecutorState: 1610612736 total in 210 blocks; ...
```

### 6.8. Consultas paralelas con su líder

```sql
SELECT COALESCE(leader_pid, pid) AS grupo, pid, backend_type, state, wait_event
FROM   pg_stat_activity
WHERE  leader_pid IS NOT NULL OR pid IN (SELECT leader_pid FROM pg_stat_activity WHERE leader_pid IS NOT NULL)
ORDER  BY grupo, backend_type;
```

### 6.9. Muestreo sencillo de esperas desde `psql`

```text
app=# SELECT now()::time(0), wait_event_type, wait_event, count(*)
app-#   FROM pg_stat_activity WHERE state = 'active' GROUP BY 1, 2, 3 ORDER BY 4 DESC \watch 5
```

---

## 7. Enfoque profesional DBA

- **Observar** las sesiones con `pg_stat_activity` y sus vistas relacionadas, y **muestrear** periódicamente estados y esperas para tener historial.
- **Interpretar** estados y eventos de espera: CPU, E/S, bloqueos, contención interna, cliente.
- **Exigir `application_name`** a las aplicaciones y configurar `log_line_prefix` para identificar las sesiones en los registros.
- **Configurar tiempos máximos** por rol y base: `statement_timeout`, `idle_in_transaction_session_timeout`, `lock_timeout`, `transaction_timeout`.
- **Detectar** transacciones largas, `idle in transaction` y sesiones que retienen el horizonte de limpieza.
- **Cancelar antes que terminar**, con criterio y registro, y **nunca** usar `kill -9`.
- **Delegar** la cancelación con `pg_signal_backend` a operadores sin darles superusuario.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Sesiones `idle in transaction` sin límite | Hinchazón generalizada y bloqueos | `idle_in_transaction_session_timeout` |
| `statement_timeout` global bajo | Cancelación de mantenimientos y procesos legítimos | Por rol |
| `idle_session_timeout` con *pools* | Conexiones del *pool* cortadas | Validación en el *pool* o no aplicarlo a esos roles |
| `kill -9` a un proceso servidor | Reinicio de todas las sesiones | `pg_terminate_backend` |
| Terminar una sesión con una transacción enorme | Reversión larga | Valorar antes |
| Diagnosticar solo con una instantánea | Conclusiones parciales | Muestreo periódico |
| `query` en sesiones `idle` | Es la **última** sentencia, no la actual | Fijarse en `state` |
| Sin `application_name` | Imposible saber qué aplicación causa un problema | Exigirlo |
| `track_activity_query_size` pequeño | Consultas truncadas | Aumentarlo (requiere reinicio) |
| Operadores con superusuario solo para cancelar | Privilegios excesivos | `pg_signal_backend` |

---

## 9. Resumen conceptual

- Una **sesión** es un proceso servidor dedicado con su usuario, base, parámetros y, en cada momento, quizá una transacción y una sentencia; sus estados son **`active`**, **`idle`** e **`idle in transaction`** (este último, problemático si se prolonga).
- **`pg_stat_activity`** muestra identidad, tiempos (`xact_start`, `query_start`, `state_change`), estado, **eventos de espera**, `backend_xmin`, `query_id` y paralelismo.
- Los **eventos de espera** (`Lock`, `LWLock`, `IO`, `Client`, `IPC`...) explican en qué gasta el tiempo una sesión; son instantáneos y requieren muestreo para analizarlos en el tiempo.
- Las sesiones con transacciones abiertas retienen el **horizonte de limpieza** (`backend_xmin`) y bloqueos; `pg_blocking_pids` muestra las cadenas de bloqueo.
- Los **tiempos máximos** (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `idle_session_timeout`, `transaction_timeout`) limitan los comportamientos problemáticos, preferiblemente por rol o base.
- **`pg_cancel_backend`** cancela la sentencia y **`pg_terminate_backend`** la sesión; `kill -9` provoca el reinicio de todas las sesiones.
- `application_name`, `log_line_prefix` y las vistas de memoria y progreso completan la identificación y el diagnóstico.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — The Cumulative Statistics System: `pg_stat_activity`](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)
- [PostgreSQL 17 — Wait Events](https://www.postgresql.org/docs/17/monitoring-stats.html#WAIT-EVENT-TABLE) y [`pg_wait_events`](https://www.postgresql.org/docs/17/view-pg-wait-events.html)
- [PostgreSQL 17 — Server Signaling Functions](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [PostgreSQL 17 — Client Connection Defaults (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`)](https://www.postgresql.org/docs/17/runtime-config-client.html)
- [PostgreSQL 17 — Predefined Roles (`pg_signal_backend`)](https://www.postgresql.org/docs/17/predefined-roles.html)
- [PostgreSQL 17 — `pg_backend_memory_contexts`](https://www.postgresql.org/docs/17/view-pg-backend-memory-contexts.html)

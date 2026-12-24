# Semana 70 · Día 3 — DBA Senior: Diagnóstico de incidentes

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 17 — DBA Senior: gestión operativa y arquitectura empresarial
> **Tema:** Metodología de diagnóstico bajo presión en incidentes de bases de datos: razonamiento por hipótesis, métodos USE/RED, "¿qué ha cambiado?", recorrido por capas, patrones de incidentes frecuentes en PostgreSQL y Oracle, herramientas de diagnóstico del motor y del sistema operativo, y errores cognitivos habituales
> **Tecnologías:** PostgreSQL 14–18 (`pg_stat_activity`, `pg_locks`, eventos de espera, `pg_stat_statements`, `pg_stat_io` desde 16, `auto_explain`), Oracle Database 19c/23ai (ASH, AWR, ADDM, SQL Monitor —Diagnostics y Tuning Packs—, ADR/`adrci`, AHF/TFA), Linux (`top`, `vmstat`, `iostat`, `pidstat`, `ss`, `perf`, `dmesg`).

---

## 1. Introducción

### 1.1 Definición

El **diagnóstico** de un incidente es el proceso de identificar, a partir de síntomas y datos, **dónde está el fallo y qué lo provoca**, con el objetivo inmediato de elegir una **mitigación eficaz** (día 1) y, después, de conocer la causa para su corrección definitiva (postmortem, día 5). En un incidente, el diagnóstico se hace **bajo presión de tiempo**, con información incompleta y en sistemas que están fallando.

### 1.2 Propósito

- **Localizar** la capa y el componente responsables (aplicación, red, base de datos, almacenamiento, sistema).
- **Encontrar la causa inmediata** suficiente para mitigar.
- **Evitar** acciones erróneas que empeoren el incidente o destruyan evidencias.
- **Documentar** hallazgos para el postmortem.

### 1.3 Importancia y contexto

A lo largo del curso se estudiaron las herramientas de rendimiento y monitorización (Etapa IV, S60). Esta lección no repite su uso detallado: se centra en la **metodología** para aplicarlas en un incidente real, con un recorrido sistemático y un catálogo de **patrones frecuentes** que permiten reconocer rápidamente los casos habituales. Es la competencia técnica más visible del DBA senior durante un incidente.

---

## 2. Fundamentos y conceptos

### 2.1 Razonamiento por hipótesis

```text
 Síntoma (errores, latencia)
   → Datos iniciales (alertas, paneles, sesiones, logs)
   → Hipótesis candidatas (ordenadas por probabilidad × facilidad de verificar × gravedad)
   → Prueba discriminante (¿qué dato confirma o descarta cada hipótesis?)
   → Confirmar/descartar → nueva hipótesis o acción
```

| Buena práctica | Ejemplo |
|---|---|
| Formular hipótesis **falsables** | "Si es un bloqueo, habrá sesiones esperando `Lock` con un bloqueador común" |
| Buscar **pruebas discriminantes** | El tiempo de respuesta del servidor (`pg_stat_statements`) frente al del cliente distingue base de datos de red/aplicación |
| Empezar por lo **probable y barato de comprobar** | Revisar cambios recientes antes de analizar volcados de memoria |
| Escribir las hipótesis y su estado en el canal | Evita repetir comprobaciones y alinea al equipo |

### 2.2 "¿Qué ha cambiado?"

La mayoría de los incidentes se correlacionan con un **cambio**: despliegue de aplicación, parche, cambio de parámetros, migración, nuevo índice, crecimiento de datos, cambio de carga (campaña, cierre de mes), estadísticas recalculadas, expiración de certificados, rotación de credenciales, cambios en la red o en la nube.

| Fuente | Qué buscar |
|---|---|
| Calendario de cambios / CI/CD | Despliegues en las horas previas |
| Historial de configuración | `pg_settings` con `source`, `ALTER SYSTEM`; `V$PARAMETER`, historial de AWR (`DBA_HIST_PARAMETER`) |
| Planes de ejecución | Cambios de plan (`pg_stat_statements` + `auto_explain`; `DBA_HIST_SQLSTAT` por `plan_hash_value`) |
| Estadísticas | `last_analyze`/`last_autoanalyze`; `DBA_TAB_STATS_HISTORY`, tarea automática de estadísticas |
| Volumen y carga | Métricas de tasa de transacciones, conexiones, tamaño de tablas |
| Infraestructura | Eventos del proveedor cloud, mantenimiento del almacenamiento, cambios de red |

### 2.3 Métodos sistemáticos

| Método | Para | Pregunta por cada recurso/servicio |
|---|---|---|
| **USE** (Brendan Gregg) | Recursos: CPU, memoria, disco, red, conexiones, bloqueos | **U**tilización, **S**aturación (colas), **E**rrores |
| **RED** | Servicios: base de datos vista desde las aplicaciones | **R**ate (tasa), **E**rrors, **D**uration (latencia) |
| **Cuatro señales doradas** (SRE) | Servicios | Latencia, tráfico, errores, saturación |
| **Tiempo de base de datos / eventos de espera** | Dentro del motor | ¿En qué se gasta el tiempo de las sesiones activas? |

### 2.4 Recorrido por capas

```text
 1. Cliente/aplicación   ¿Errores de conexión, timeouts, pool agotado? ¿Todas las aplicaciones o una?
 2. Red / DNS / balanceo ¿Se resuelve y se alcanza el endpoint? ¿Latencia, pérdidas? ¿Apunta al primario correcto?
 3. Proxy / pooler       PgBouncer, HAProxy, CMAN: ¿colas, límites, backends caídos?
 4. Instancia            ¿Acepta conexiones? ¿Rol correcto (primario/standby)? ¿Errores en el log/alert log?
 5. Sesiones y esperas   ¿Cuántas activas? ¿En qué esperan? ¿Hay bloqueos?
 6. SQL                  ¿Qué consultas consumen? ¿Cambió algún plan?
 7. Recursos del SO      CPU, memoria (swap, OOM), E/S (latencia, colas), disco lleno, red
 8. Almacenamiento/infra Volúmenes, cabina, hipervisor, servicio cloud
 9. Dependencias         Replicación, DCS (etcd), backups/archivado, servicios externos (FDW, enlaces)
```

Dos estrategias complementarias: **de arriba abajo** (desde el síntoma del usuario) y **de abajo arriba** (comprobación rápida de recursos básicos: ¿disco lleno?, ¿CPU al 100 %?). En la práctica se hace un barrido rápido de abajo arriba (2 minutos) y luego se profundiza de arriba abajo.

---

## 3. Arquitectura: fuentes de diagnóstico

### 3.1 PostgreSQL

| Fuente | Información |
|---|---|
| `pg_stat_activity` | Sesiones: estado, consulta, `wait_event_type`/`wait_event`, `xact_start`, `backend_type`, `application_name` |
| `pg_locks` + `pg_blocking_pids()` | Bloqueos y cadenas de bloqueo |
| `pg_stat_statements` | Consultas acumuladas: llamadas, tiempo total/medio, filas, bloques (requiere precarga) |
| `pg_stat_io` (16+), `pg_stat_bgwriter`, `pg_stat_checkpointer` (17+), `pg_stat_wal` | E/S por tipo de proceso, checkpoints, WAL |
| `pg_stat_replication`, `pg_replication_slots`, `pg_stat_wal_receiver` | Replicación |
| `pg_stat_user_tables`, `pg_stat_progress_*` | Vacuum, análisis, índices en curso |
| Log del servidor | Errores, `log_min_duration_statement`, `log_lock_waits`, `log_checkpoints`, `log_autovacuum_min_duration`, `log_temp_files` |
| `auto_explain` | Planes de consultas lentas |
| Muestreo de esperas (`pg_wait_sampling`, herramientas externas) | Historial de esperas (no nativo) |

### 3.2 Oracle

| Fuente | Información | Licencia |
|---|---|---|
| `V$SESSION`, `V$SESSION_WAIT`, `V$LOCK`, `BLOCKING_SESSION` | Estado actual de sesiones y bloqueos | Incluido |
| **ASH** (`V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_ACTIVE_SESS_HISTORY`) | Muestras por segundo de sesiones activas: esperas, SQL, objetos, bloqueadores | Diagnostics Pack |
| **AWR** e informes AWR/ASH, **ADDM** | Comparativas por periodos, diagnóstico automático | Diagnostics Pack |
| **SQL Monitor** (`DBMS_SQL_MONITOR`, `V$SQL_MONITOR`) | Ejecución en tiempo real de sentencias largas/paralelas | Tuning Pack |
| Alert log, trazas, **ADR** (`adrci`) | Errores, incidentes (ORA-00600/07445), volcados | Incluido |
| AHF / **TFA** (`tfactl`) | Recogida coordinada de diagnósticos (también en RAC) | Incluido (descarga de Oracle Support) |
| Statspack | Alternativa sin licencia a AWR (menos detallada) | Incluido |
| `V$SYSMETRIC`, `V$OSSTAT`, `V$EVENT_HISTOGRAM` | Métricas del sistema y distribuciones de espera | Incluido |

### 3.3 Sistema operativo (Linux)

| Herramienta | Uso |
|---|---|
| `uptime`, `top`/`htop`, `pidstat` | Carga, CPU por proceso (qué backend consume) |
| `vmstat 1` | Cola de ejecución, swap, CPU de usuario/sistema/espera de E/S |
| `iostat -x 1` | Latencia (`r_await`, `w_await`), utilización y colas por dispositivo |
| `free`, `/proc/meminfo`, `dmesg` | Memoria, *huge pages*, **OOM killer** |
| `df -h`, `df -i` | Espacio y nodos-i |
| `ss -s`, `ss -tanp` | Conexiones de red y estados |
| `perf top`, `strace`, `gdb`/`pstack` | Perfilado y pilas de procesos en casos avanzados |
| `journalctl`, `/var/log/messages` | Eventos del sistema, reinicios de servicios |

---

## 4. Funcionamiento interno: patrones frecuentes

### 4.1 Catálogo de patrones (PostgreSQL)

| Patrón | Síntomas | Confirmación | Mitigación típica |
|---|---|---|---|
| **Conexiones agotadas** | `FATAL: sorry, too many clients already` / `remaining connection slots are reserved` | `count(*)` por `state` y `application_name`; muchas `idle in transaction` | Terminar sesiones ociosas en transacción; limitar en el pooler; `idle_in_transaction_session_timeout` |
| **Tormenta de bloqueos** | Latencia general, sesiones en `Lock` | Cadena con `pg_blocking_pids`; bloqueador raíz (a menudo DDL o transacción larga) | Terminar el bloqueador raíz; `lock_timeout` en DDL |
| **Consulta desbocada / regresión de plan** | CPU o E/S altas, una consulta domina `pg_stat_statements` | Plan actual frente a anterior (`auto_explain`), estadísticas recientes | Cancelar; `ANALYZE`; revertir el cambio; índice; ajustar la consulta |
| **Disco de WAL lleno** | `PANIC: could not write to file "pg_wal/..."`, instancia detenida | `du pg_wal`; slot inactivo (`pg_replication_slots`), archivado fallido (`pg_stat_archiver`) | Liberar espacio de forma segura (eliminar slot huérfano, corregir `archive_command`, ampliar volumen); **nunca borrar archivos de `pg_wal` a mano** |
| **Riesgo de wraparound** | Avisos de vacuum; en el extremo, rechazo de escrituras | `age(datfrozenxid)`, `age(relfrozenxid)`; transacciones largas o slots que retienen el horizonte | Eliminar lo que retiene el horizonte; `VACUUM (FREEZE)` dirigido |
| **Bloat / autovacuum atrasado** | Degradación progresiva, tablas que crecen | `n_dead_tup`, `last_autovacuum`, `pg_stat_progress_vacuum` | Vacuum manual; ajustar parámetros por tabla |
| **Saturación de E/S** | Esperas `IO:DataFileRead`, alta `await` en `iostat` | `pg_stat_io`, consultas con muchos `shared_blks_read` | Identificar consultas; límites del volumen cloud (IOPS/rendimiento) |
| **Retraso/caída de replicación** | Lecturas obsoletas, alertas de lag | `pg_stat_replication` (`write/flush/replay_lag`), conflictos en la réplica | Revisar red, E/S de la réplica, consultas largas en la réplica |
| **Memoria / OOM** | Backends terminados, reinicio de todos los procesos | `dmesg` (OOM killer), `work_mem` × sesiones | Reducir concurrencia o `work_mem`; `vm.overcommit_memory = 2` |
| **Failover inesperado** | Cambio de primario | Logs de Patroni/operador, DCS, red | Verificar el estado del clúster y la causa (DCS, red, carga) |

### 4.2 Catálogo de patrones (Oracle)

| Patrón | Síntomas | Confirmación | Mitigación típica |
|---|---|---|---|
| **Archivador detenido** (ORA-00257/ORA-16038) | Sesiones esperando `log file switch (archiving needed)` | Espacio de FRA (`V$RECOVERY_AREA_USAGE`), destino de archivado | Liberar FRA (backup y borrado de archivados con RMAN), ampliar `DB_RECOVERY_FILE_DEST_SIZE` |
| **Bloqueos de filas** | `enq: TX - row lock contention` | `BLOCKING_SESSION`, ASH por bloqueador | Terminar la sesión bloqueadora (tras confirmar con la aplicación) |
| **Regresión de plan** | Un `SQL_ID` domina el tiempo de base de datos | `plan_hash_value` distinto en `DBA_HIST_SQLSTAT` | Fijar el plan anterior (SQL Plan Baseline, SQL Patch), estadísticas |
| **Presión de memoria compartida** (ORA-04031) | Errores de asignación en el *shared pool* | `V$SGASTAT`, SQL sin variables de enlace | Ajustar SGA; corregir literales (`CURSOR_SHARING` como mitigación temporal) |
| **Undo insuficiente** (ORA-01555, ORA-30036) | Consultas largas fallan; transacciones no pueden crecer | `V$UNDOSTAT`, retención | Ampliar el tablespace de undo / `UNDO_RETENTION` |
| **Checkpoint/redo** | `log file sync`, `checkpoint not complete` | Tamaño y número de grupos de redo, E/S de LGWR | Más/mayores grupos de redo; E/S |
| **Tablespace lleno** (ORA-01653/ORA-01654) | Inserciones fallidas | `DBA_TABLESPACE_USAGE_METRICS` | Añadir/ampliar ficheros de datos |
| **Errores internos** (ORA-00600/07445) | Incidentes en ADR | `adrci show incident`, argumentos del error | Buscar en Oracle Support, paquete IPS, SR (día 4) |
| **Contención en RAC** | `gc cr request`, `gc buffer busy` | ASH por clase de espera *Cluster* | Afinidad de servicios, revisión de la aplicación |
| **Data Guard con huecos** | Retraso de transporte | `V$ARCHIVE_GAP`, `V$DATAGUARD_STATS` | Resolver la red o recuperar los archivados ausentes |

### 4.3 Interpretación del tiempo de base de datos

```text
 Tiempo total de las sesiones activas = CPU + esperas (E/S, bloqueos, red/cliente, commit, concurrencia interna...)
   Domina CPU            → consultas costosas, planes malos, demasiada concurrencia, o CPU insuficiente
   Domina E/S            → lecturas físicas (índices/planes), almacenamiento saturado o lento
   Dominan bloqueos      → contención de la aplicación, DDL, transacciones largas
   Domina commit/WAL     → almacenamiento del log lento o replicación síncrona (S68D3)
   Domina cliente/red    → la aplicación no consume resultados o la red es lenta (la BD no es el cuello)
   Pocas sesiones activas y usuarios con lentitud → el problema probablemente no está en la base de datos
```

### 4.4 Errores cognitivos durante el diagnóstico

| Sesgo | Manifestación | Contramedida |
|---|---|---|
| **Anclaje** | Seguir con la primera hipótesis aunque los datos no encajen | Plazos para cada hipótesis; revisar alternativas |
| **Sesgo de confirmación** | Buscar solo datos que confirman | Buscar activamente la prueba que **refutaría** la hipótesis |
| **Disponibilidad** | "La última vez fue el disco" | Seguir el recorrido sistemático |
| **Correlación ≠ causalidad** | La CPU es alta, luego la CPU es la causa | Preguntar si es causa o síntoma (la CPU alta puede deberse a reintentos de la aplicación) |
| **Visión de túnel** | Todo el equipo analizando el mismo detalle | El coordinador mantiene la visión global |
| **Cambiar varias cosas a la vez** | No se sabe qué funcionó | Una acción cada vez (día 1) |

---

## 5. Conceptos técnicos importantes

### 5.1 Comparar con una línea base

Diagnosticar requiere saber qué es **normal**: paneles con comparación a la misma hora de la semana anterior, informes AWR comparativos (`awrddrpt.sql`), percentiles históricos de latencia y referencias de `pg_stat_statements` (instantáneas periódicas). Sin línea base, "la CPU está al 70 %" no dice nada.

### 5.2 Preparación previa al incidente

| Preparación | Beneficio |
|---|---|
| Paneles por capa con línea base | Barrido rápido |
| `pg_stat_statements`, `auto_explain`, `log_lock_waits`, `log_min_duration_statement` activos | Datos disponibles cuando ocurre el incidente |
| Historial de esperas (muestreo) en PostgreSQL | Equivalente aproximado a ASH |
| Diagnostics Pack o Statspack en Oracle | Historial de rendimiento |
| Consultas de diagnóstico probadas en el runbook | No improvisar SQL bajo presión |
| Acceso de solo lectura de diagnóstico (`pg_monitor`, `SELECT_CATALOG_ROLE`) | Diagnóstico seguro sin privilegios excesivos |
| Conexiones reservadas | Acceso incluso con conexiones agotadas |

### 5.3 Diagnóstico seguro

- Las consultas de diagnóstico también consumen recursos: evitar consultas pesadas sobre catálogos en un sistema saturado (por ejemplo, tamaños de todas las tablas con `pg_total_relation_size` en miles de tablas).
- Preferir lecturas de vistas en memoria (`pg_stat_*`, `V$`) frente a operaciones que bloqueen.
- No ejecutar `EXPLAIN ANALYZE` de una consulta que modifica datos (la ejecuta) ni de una consulta desbocada en producción saturada.
- Volcados pesados (Oracle `systemstate`) solo cuando estén justificados.

### 5.4 Del diagnóstico a la decisión

El diagnóstico termina cuando se tiene **suficiente certeza para una mitigación segura**, no necesariamente la causa raíz. El DBA comunica al coordinador: hallazgo, nivel de confianza, opciones de mitigación con sus riesgos y recomendación.

---

## 6. Ejemplos ilustrativos

### 6.1 Barrido rápido de dos minutos (PostgreSQL)

```sql
-- 1. ¿Qué hacen las sesiones? (estado y espera)
SELECT state, wait_event_type, wait_event, count(*)
FROM   pg_stat_activity WHERE backend_type = 'client backend'
GROUP  BY 1, 2, 3 ORDER BY 4 DESC;

-- 2. ¿Hay transacciones largas o bloqueos?
SELECT pid, usename, application_name, state, now() - xact_start AS tx, wait_event, left(query, 80) AS consulta,
       pg_blocking_pids(pid) AS bloqueado_por
FROM   pg_stat_activity
WHERE  xact_start IS NOT NULL ORDER BY xact_start LIMIT 15;

-- 3. ¿Replicación, archivado y slots sanos?
SELECT slot_name, active, wal_status, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retenido
FROM   pg_replication_slots;
SELECT archived_count, failed_count, last_failed_wal, last_failed_time FROM pg_stat_archiver;

-- 4. ¿Qué consultas consumen ahora? (diferencia con una instantánea anterior si existe)
SELECT queryid, calls, round(total_exec_time) AS ms_total, round(mean_exec_time::numeric, 1) AS ms_medio, left(query, 80)
FROM   pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;
```

```bash
uptime; vmstat 1 3; iostat -x 1 2 | tail -n +4; df -h | grep -E 'pgdata|pg_wal|/$'; dmesg -T | tail -20
```

**Qué representa:** el barrido sistemático que en dos minutos responde a las preguntas básicas: en qué esperan las sesiones, si hay bloqueos o transacciones largas, si la replicación y el archivado están sanos, qué consultas dominan y si hay saturación o falta de espacio en el sistema.

### 6.2 Encontrar el bloqueador raíz (PostgreSQL)

```sql
WITH esperas AS MATERIALIZED (                     -- cada sesión en espera, una sola vez
  SELECT pid, pg_blocking_pids(pid) AS bloqueadores
  FROM   pg_stat_activity
  WHERE  wait_event_type = 'Lock'),
bloqueos AS (
  SELECT DISTINCT b.pid AS bloqueador, e.pid AS bloqueado
  FROM   esperas e CROSS JOIN LATERAL unnest(e.bloqueadores) AS b(pid))
SELECT a.pid, a.usename, a.application_name, a.state, now() - a.xact_start AS duracion_tx,
       a.wait_event_type, left(a.query, 100) AS consulta,
       (SELECT count(*) FROM bloqueos b WHERE b.bloqueador = a.pid) AS bloquea_directamente
FROM   pg_stat_activity a
WHERE  a.pid IN (SELECT bloqueador FROM bloqueos)        -- bloquea a alguien
  AND  a.pid NOT IN (SELECT bloqueado FROM bloqueos)     -- y no está bloqueado por nadie: es raíz
ORDER  BY bloquea_directamente DESC;
```

**Qué representa:** en una tormenta de bloqueos, terminar sesiones al azar no resuelve nada: hay que encontrar la **raíz** (una sesión que bloquea y no está bloqueada), a menudo una transacción ociosa o un DDL esperando. Después: confirmar con la aplicación y `pg_terminate_backend(pid)`. No hace falta recorrer la cadena con una consulta recursiva: `pg_blocking_pids()` incluye también a quienes esperan delante en la cola, y el número de caminos crece tan rápido que la consulta puede no terminar con unas decenas de sesiones. Si aparece el PID 0 como bloqueador, es una transacción preparada (`pg_prepared_xacts`).

### 6.3 Diagnóstico con ASH (Oracle, Diagnostics Pack)

```sql
-- Últimos 15 minutos: en qué se gasta el tiempo de base de datos
SELECT NVL(event, 'ON CPU') AS evento, wait_class, COUNT(*) AS muestras,
       ROUND(100 * RATIO_TO_REPORT(COUNT(*)) OVER (), 1) AS pct
FROM   v$active_session_history
WHERE  sample_time > SYSTIMESTAMP - INTERVAL '15' MINUTE
GROUP  BY event, wait_class ORDER BY muestras DESC FETCH FIRST 10 ROWS ONLY;

-- SQL que más tiempo consume y su plan
SELECT sql_id, sql_plan_hash_value, COUNT(*) AS muestras
FROM   v$active_session_history
WHERE  sample_time > SYSTIMESTAMP - INTERVAL '15' MINUTE
GROUP  BY sql_id, sql_plan_hash_value ORDER BY muestras DESC FETCH FIRST 5 ROWS ONLY;

-- ¿Cambió el plan? historial por SQL_ID
SELECT snap_id, TO_CHAR(n.begin_interval_time, 'DD HH24:MI') AS inicio, s.plan_hash_value,
       ROUND(s.elapsed_time_delta / NULLIF(s.executions_delta, 0) / 1000, 1) AS ms_por_ejec
FROM   dba_hist_sqlstat s JOIN dba_hist_snapshot n USING (snap_id, dbid, instance_number)
WHERE  s.sql_id = :sql_id ORDER BY snap_id;       -- las columnas de USING no llevan prefijo (ORA-25154)
```

**Qué representa:** con ASH, cada segundo de actividad está muestreado: la distribución por evento indica la naturaleza del problema; la distribución por `SQL_ID` y plan señala la sentencia responsable; el historial de AWR revela si el plan cambió (regresión), en cuyo caso la mitigación es fijar el plan bueno con una línea base de planes.

### 6.4 Errores internos y diagnósticos en ADR (Oracle)

```bash
adrci
adrci> show homes
adrci> set home diag/rdbms/erp/ERP1
adrci> show alert -tail 50
adrci> show incident -mode brief -last 10
adrci> show problem
adrci> ips pack incident 48213 in /tmp       # paquete para Oracle Support

# Recogida coordinada (AHF/TFA), también en RAC, del intervalo del incidente
tfactl diagcollect -since 2h -database erp
```

**Qué representa:** los errores internos (ORA-00600/07445) generan incidentes en ADR con trazas asociadas; `adrci` permite consultarlos y empaquetarlos, y TFA recopila de forma coordinada logs de base de datos, Clusterware y sistema para el periodo del incidente, que es lo que solicitará Oracle Support (día 4).

### 6.5 Caso guiado: "la aplicación va lenta"

```text
 Síntoma: p99 de la API de pedidos 4 s (normal 200 ms) desde las 11:05.
 Barrido (2 min):  CPU del servidor de BD 35 % (normal 30 %); iostat normal; disco OK; 12 sesiones activas (normal 8).
 Hipótesis 1: bloqueos  → pg_stat_activity: 0 esperas Lock.                                     DESCARTADA
 Hipótesis 2: regresión de plan → pg_stat_statements: tiempos medios sin cambios relevantes.     DESCARTADA
 Observación: muchas sesiones de pedidos-api en estado "idle" con Client:ClientRead; tiempo de servidor normal.
 Hipótesis 3: el cuello está fuera de la BD (pool o red) → métricas del pool de la aplicación: 100 % ocupado,
              cola de espera 3,8 s; el pool tiene 10 conexiones (antes 50) desde el despliegue de las 11:00.
 Conclusión: configuración del pool reducida por error en el despliegue. Mitigación: restaurar tamaño del pool / revertir.
```

**Qué representa:** la disciplina de hipótesis falsables y pruebas discriminantes: el tiempo de servidor normal y las sesiones esperando al cliente demostraron que la base de datos **no** era el cuello de botella, evitando acciones inútiles sobre ella.

---

## 7. Herramientas de diagnóstico en PostgreSQL y Oracle

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Sesiones y esperas actuales | `pg_stat_activity` | `V$SESSION`, `V$SESSION_WAIT` |
| Historial de actividad | Muestreo externo / `pg_wait_sampling` | **ASH**, AWR (Diagnostics Pack); Statspack |
| Consultas costosas | `pg_stat_statements` | `V$SQL`, `V$SQLSTATS`, AWR |
| Planes | `EXPLAIN`, `auto_explain` | `DBMS_XPLAN`, SQL Monitor (Tuning Pack) |
| Bloqueos | `pg_locks`, `pg_blocking_pids` | `V$LOCK`, `BLOCKING_SESSION`, `DBA_WAITERS` |
| Errores | Log del servidor | Alert log, ADR, `adrci` |
| Recogida para soporte | Logs + scripts propios | IPS, AHF/TFA |
| Diagnóstico automático | — | ADDM |

---

## 8. Enfoque profesional DBA

- **Aplicar un método**: barrido rápido por capas, hipótesis falsables, pruebas discriminantes.
- **Preguntar siempre qué ha cambiado** y consultar el calendario de cambios.
- **Conocer los patrones frecuentes** de cada motor y sus mitigaciones seguras.
- **Interpretar el tiempo de base de datos** para saber si el problema está dentro o fuera del motor.
- **Prepararse antes**: líneas base, estadísticas e historial activados, consultas probadas, accesos de diagnóstico.
- **Diagnosticar sin empeorar**: consultas ligeras, sin `EXPLAIN ANALYZE` peligrosos, volcados con criterio.
- **Comunicar** hallazgos con nivel de confianza y opciones al coordinador.

---

## 9. Consideraciones técnicas

- **ASH, AWR y ADDM** requieren Diagnostics Pack; SQL Monitor, Tuning Pack.
- **PostgreSQL no conserva historial de esperas** sin extensiones o herramientas externas.
- **Nunca borrar archivos de `pg_wal`** manualmente.
- **`EXPLAIN ANALYZE` ejecuta la sentencia**.
- **Las métricas acumuladas** (`pg_stat_statements`) requieren comparar instantáneas para ver el presente.
- **La CPU o la E/S altas** pueden ser síntomas, no causas.

---

## 10. Resumen conceptual

- **Diagnóstico**: localizar el fallo y su causa inmediata para mitigar, bajo presión y con información incompleta.
- **Método**: hipótesis falsables → pruebas discriminantes; **¿qué ha cambiado?**; **USE/RED/señales doradas**; recorrido **por capas**.
- **Fuentes**: vistas `pg_stat_*`, logs y `auto_explain` (PostgreSQL); `V$`, ASH/AWR/ADDM, SQL Monitor, ADR/TFA (Oracle); herramientas del SO.
- **Patrones** frecuentes con síntomas, confirmación y mitigación (conexiones, bloqueos, planes, WAL/archivado, wraparound, ORA-00257/04031/01555, ORA-00600…).
- **Tiempo de base de datos**: CPU frente a esperas; si domina el cliente, el problema está fuera.
- **Sesgos** cognitivos y su control; **preparación** previa y **diagnóstico seguro**.

---

## 11. Referencias y documentación

- Gregg, B. *The USE Method* — [brendangregg.com/usemethod.html](https://www.brendangregg.com/usemethod.html)
- [Google SRE Book — Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [PostgreSQL — The Cumulative Statistics System](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — Viewing Locks](https://www.postgresql.org/docs/current/monitoring-locks.html)
- [Oracle Database Performance Tuning Guide 19c (ASH, AWR, ADDM)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database Administrator's Guide 19c — ADR and adrci](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Autonomous Health Framework User's Guide](https://docs.oracle.com/en/engineered-systems/health-diagnostics/autonomous-health-framework/)

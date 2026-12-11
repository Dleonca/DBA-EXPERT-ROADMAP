# Vistas dinámicas de rendimiento de Oracle (`V$` y `GV$`)

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las vistas `V$` se presentaron con una lista de ejemplos en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 5.2) y se han usado en todos los documentos de Oracle desde la Semana 18. Este documento estudia las **vistas dinámicas de rendimiento** como sistema: su **arquitectura** (tablas fijas `X$`, vistas `GV$` y `V$`, sinónimos públicos); su **disponibilidad** según la fase de la instancia; su **semántica** (sin lectura consistente, valores acumulados desde el arranque); el **modelo de esperas** (eventos y clases de espera) y el **modelo de tiempo** (*DB time*); las vistas por área (instancia y base, sesiones y procesos, estadísticas, esperas, SQL y cursores, memoria, bloqueos, E/S, operaciones largas, métricas); las vistas en **RAC** (`GV$`) y en **CDB** (`CON_ID`); el **coste** de consultarlas; y las consideraciones de **licencia**. El historial de estas métricas (AWR y ASH) se estudia en [S23D3](S23D3_AWR.md) y [S23D4](S23D4_ASH.md); el equivalente en PostgreSQL, en [S22D2](S22D2_VISTAS_ESTADISTICAS.md) y [S22D3](S22D3_SESIONES.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Las **vistas dinámicas de rendimiento** muestran el **estado actual** de la instancia: qué sesiones hay y qué hacen, en qué esperan, qué sentencias se han ejecutado y cuánto han costado, cómo se usa la memoria, qué bloqueos existen, cuánta E/S se hace en cada archivo. Se llaman "dinámicas" porque su contenido cambia continuamente mientras la instancia funciona, y se conocen como **vistas `V$`** por su prefijo.

Son la base de todo el diagnóstico de rendimiento en Oracle: las herramientas de monitoreo, Enterprise Manager, AWR, ASH y los *scripts* de los DBA las consultan. Oracle está **intensamente instrumentado**: miles de estadísticas y cientos de eventos de espera, lo que permite responder con precisión a la pregunta fundamental del rendimiento: **¿en qué gasta el tiempo la base de datos?**

---

## 2. Fundamentos y conceptos

### 2.1. Arquitectura: `X$`, `GV$`, `V$`

| Capa | Descripción |
| --- | --- |
| **Tablas fijas `X$`** | Estructuras de memoria de la instancia (SGA, PGA, archivo de control) presentadas como tablas; propiedad de `SYS`, nombres crípticos (`X$KSUSE`, `X$KSLED`...), sin documentación oficial |
| **`GV$`** (vistas globales) | Vistas sobre las `X$` con la columna **`INST_ID`**; en RAC muestran datos de **todas** las instancias |
| **`V$`** | Vistas sobre las `GV$` filtradas a la **instancia actual** |
| `V_$` y sinónimos | Las vistas reales son `SYS.V_$SESSION`; los usuarios acceden mediante el **sinónimo público** `V$SESSION`; los privilegios se conceden sobre `V_$...` |
| Catálogo | `V$FIXED_TABLE` (lista de tablas y vistas fijas), `V$FIXED_VIEW_DEFINITION` (definición de cada vista) |

### 2.2. Disponibilidad por fase

| Fase | Vistas disponibles |
| --- | --- |
| **`NOMOUNT`** | Las que dependen solo de la memoria: `V$INSTANCE`, `V$PARAMETER`, `V$SGA`, `V$SESSION`, `V$PROCESS`, `V$BGPROCESS`, `V$OPTION`, `V$VERSION` |
| **`MOUNT`** | Además, las que leen el **archivo de control**: `V$DATABASE`, `V$DATAFILE`, `V$LOG`, `V$LOGFILE`, `V$CONTROLFILE`, `V$ARCHIVED_LOG`, `V$BACKUP_*`, `V$RECOVER_FILE` |
| **`OPEN`** | Todas, y también el diccionario (`DBA_*`) |

Por eso, en una base montada para una recuperación, el DBA trabaja con las `V$` (el diccionario aún no está disponible) ([S19D4](S19D4_STARTUP_SHUTDOWN.md)).

### 2.3. Semántica

| Característica | Consecuencia |
| --- | --- |
| **Sin lectura consistente** | Los valores pueden cambiar mientras se ejecuta la consulta: dos vistas consultadas en una unión pueden reflejar instantes distintos |
| **Acumuladas desde el arranque** | Las estadísticas (`V$SYSSTAT`, `V$SYSTEM_EVENT`) son contadores desde el inicio de la instancia: como en PostgreSQL, lo útil son las **diferencias** |
| Por sesión | `V$SESSTAT`, `V$SESSION_EVENT` acumulan desde el inicio de la sesión y desaparecen al terminar |
| Volátiles | `V$SQL` muestra los cursores **presentes en la *shared pool***: los que se desalojan desaparecen |
| Instantáneas | `V$SESSION` (espera actual) es un instante |

### 2.4. Modelo de esperas

Cuando una sesión no está en CPU, está **esperando** algo, y Oracle registra el **evento de espera** con su duración.

| Clase de espera (`WAIT_CLASS`) | Ejemplos de eventos |
| --- | --- |
| **User I/O** | `db file sequential read` (lectura de un bloque, típicamente por índice), `db file scattered read` (lecturas multibloque, recorridos completos), `direct path read`, `direct path read temp` |
| **System I/O** | `log file parallel write`, `db file parallel write`, `control file parallel write` |
| **Commit** | `log file sync` ([S20D4](S20D4_REDO_LOGS.md)) |
| **Concurrency** | `buffer busy waits`, `library cache lock`, `cursor: pin S wait on X`, `row cache lock`, `latch: ...` |
| **Application** | `enq: TX - row lock contention` (bloqueos de fila), `enq: TM - contention`, `SQL*Net break/reset` |
| **Configuration** | `log file switch (checkpoint incomplete)`, `free buffer waits`, `enq: HW - contention` |
| **Cluster** | `gc cr request`, `gc buffer busy` (RAC) |
| **Network** | `SQL*Net more data to client` |
| **Administrative** | Operaciones de administración (reconstrucción de índices, copias) |
| **Scheduler** | `resmgr:cpu quantum` (limitación por Resource Manager) |
| **Queueing** | Colas (AQ, *streams*) |
| **Other** | Diversos |
| **Idle** | `SQL*Net message from client` (la sesión espera al cliente): **no** cuenta como tiempo de la base |

Cada evento tiene tres parámetros (`P1`, `P2`, `P3`) con información adicional: por ejemplo, en `db file sequential read`, el número de archivo, el bloque y el número de bloques.

### 2.5. Modelo de tiempo (*DB time*)

| Concepto | Definición |
| --- | --- |
| **DB time** | Tiempo total que las sesiones de usuario han pasado **dentro de llamadas a la base de datos** = tiempo en **CPU** + tiempo en **esperas no inactivas** |
| DB CPU | Parte en CPU |
| Sesiones activas medias (AAS) | DB time / tiempo transcurrido: si en 60 s se acumulan 240 s de DB time, hay de media **4 sesiones activas** |
| `V$SYS_TIME_MODEL` / `V$SESS_TIME_MODEL` | Desglose: `DB time`, `DB CPU`, `sql execute elapsed time`, `parse time elapsed`, `hard parse elapsed time`, `PL/SQL execution elapsed time`, `connection management call elapsed time`... |

El objetivo del ajuste de rendimiento en Oracle es **reducir el DB time** (o el de las operaciones importantes): el modelo de tiempo indica **dónde** se gasta, y el de esperas, **en qué** se espera.

---

## 3. Arquitectura y componentes

### 3.1. Vistas principales por área

| Área | Vistas |
| --- | --- |
| **Instancia y base** | `V$INSTANCE`, `V$DATABASE`, `V$VERSION`, `V$OPTION`, `V$PARAMETER`, `V$SPPARAMETER` ([S19D2](S19D2_PARAMETROS.md)), `V$DIAG_INFO` |
| **Sesiones y procesos** | **`V$SESSION`** (identidad, estado, `SQL_ID`, espera actual, `BLOCKING_SESSION`, `MODULE`, `ACTION`, `CLIENT_IDENTIFIER`, `SERVICE_NAME`), `V$PROCESS` (proceso del SO: `SPID`, memoria PGA), `V$SESSION_CONNECT_INFO` |
| **Esperas** | `V$SESSION_WAIT` (actual; incluida en `V$SESSION`), **`V$SESSION_EVENT`** (acumulado por sesión), **`V$SYSTEM_EVENT`** (acumulado de la instancia), `V$SYSTEM_WAIT_CLASS`, `V$EVENT_NAME`, `V$EVENT_HISTOGRAM` |
| **Estadísticas** | **`V$SYSSTAT`**, `V$SESSTAT`, `V$MYSTAT` (propia sesión), `V$STATNAME`: `session logical reads`, `physical reads`, `redo size`, `parse count (hard)`, `execute count`, `user commits`, `user calls`, `sorts (disk)`... |
| **Modelo de tiempo** | `V$SYS_TIME_MODEL`, `V$SESS_TIME_MODEL` |
| **SQL y cursores** | **`V$SQL`** (un registro por cursor hijo), `V$SQLAREA` (por sentencia), **`V$SQLSTATS`** (más ligera, conserva datos algo más tiempo), `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL`, `V$SQL_BIND_CAPTURE`, `V$SQL_SHARED_CURSOR` (por qué no se comparten cursores), `V$OPEN_CURSOR` |
| **Memoria** | `V$SGA`, `V$SGAINFO`, `V$SGASTAT`, `V$SGA_DYNAMIC_COMPONENTS`, `V$SGA_RESIZE_OPS`, `V$PGASTAT`, `V$PROCESS_MEMORY`, `V$SHARED_POOL_RESERVED`, asesores (`V$DB_CACHE_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$SGA_TARGET_ADVICE`) ([S18D2](S18D2_SGA_PGA.md)) |
| **Bloqueos** | `V$LOCK`, `V$LOCKED_OBJECT`, `V$TRANSACTION`, `DBA_BLOCKERS`/`DBA_WAITERS` ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **E/S** | `V$FILESTAT`, `V$TEMPSTAT`, `V$IOSTAT_FILE`, `V$IOSTAT_FUNCTION`, `V$FILE_HISTOGRAM` ([S20D2](S20D2_DATAFILES.md)) |
| ***Redo* y *undo*** | `V$LOG`, `V$LOG_HISTORY`, `V$UNDOSTAT` ([S20D4](S20D4_REDO_LOGS.md), [S20D5](S20D5_UNDO.md)) |
| **Operaciones largas** | **`V$SESSION_LONGOPS`** (progreso de recorridos completos, ordenaciones, copias de RMAN, `MOVE DATAFILE`) |
| **Métricas** | `V$SYSMETRIC` (valores de los últimos 15 y 60 segundos: tasas ya calculadas), `V$SYSMETRIC_HISTORY`, `V$SYSMETRIC_SUMMARY`, `V$METRIC`, `V$METRICNAME`, `V$FILEMETRIC`, `V$SERVICEMETRIC` |
| **Servicios** | `V$SERVICES`, `V$SERVICE_STATS`, `V$SERVICE_EVENT` |
| **Sistema operativo** | `V$OSSTAT` (CPU, memoria, carga del servidor) |
| **Recursos** | `V$RESOURCE_LIMIT` (uso máximo de procesos, sesiones, transacciones frente a los límites) |
| **Contenedores** | `V$CONTAINERS`, `V$PDBS` ([S18D5](S18D5_CDB_PDB.md)) |
| **Historial de sesiones activas** | `V$ACTIVE_SESSION_HISTORY` (con licencia, [S23D4](S23D4_ASH.md)) |
| **Monitorización en tiempo real de SQL** | `V$SQL_MONITOR`, `V$SQL_PLAN_MONITOR` (con licencia del Tuning Pack) |

### 3.2. RAC y CDB

| Entorno | Comportamiento |
| --- | --- |
| **RAC** | `V$` muestra la instancia a la que se está conectado; **`GV$`** todas (columna `INST_ID`), mediante procesos paralelos en cada instancia |
| **CDB** | La mayoría de vistas tienen **`CON_ID`**: desde la raíz se ven todos los contenedores (`CON_ID` 0 = toda la CDB, 1 = raíz, 2 = semilla, 3+ = PDB); desde una PDB, solo los datos de esa PDB |

### 3.3. Licencias

| Vistas | Licencia |
| --- | --- |
| La mayoría de `V$` (sesiones, esperas, estadísticas, SQL, memoria, E/S) | Incluidas en la base de datos |
| `V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_*`, informes AWR/ADDM/ASH | **Diagnostics Pack** (Enterprise Edition) |
| `V$SQL_MONITOR`, `V$SQL_PLAN_MONITOR`, asesores de ajuste de SQL | **Tuning Pack** (requiere Diagnostics) |
| Algunas vistas de métricas | Revisar la *Database Licensing Information User Manual* de la versión: la lista exacta de vistas sujetas a cada paquete está allí |

`CONTROL_MANAGEMENT_PACK_ACCESS` (`NONE`, `DIAGNOSTIC`, `DIAGNOSTIC+TUNING`) controla qué funcionalidades de los paquetes están activas; ponerlo a `NONE` en bases sin licencia evita usos accidentales ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 3.2).

---

## 4. Funcionamiento interno

### 4.1. De `V$SESSION` a la causa de un problema

```text
1. V$SESSION: ¿qué sesiones están activas (STATUS = 'ACTIVE', WAIT_CLASS <> 'Idle')?
2. ¿En CPU o esperando? (STATE = 'WAITING' frente a 'WAITED ...')
3. Si esperan: EVENT, P1/P2/P3, SECONDS_IN_WAIT / WAIT_TIME_MICRO
4. ¿Qué ejecutan? SQL_ID, SQL_CHILD_NUMBER ──► V$SQL, V$SQL_PLAN
5. ¿Las bloquea alguien? BLOCKING_SESSION, FINAL_BLOCKING_SESSION
6. ¿Quién son? USERNAME, MODULE, ACTION, PROGRAM, MACHINE, SERVICE_NAME
7. ¿Cuánto llevan? LAST_CALL_ET, SQL_EXEC_START
```

### 4.2. Coste de consultar las vistas `V$`

| Vista | Coste |
| --- | --- |
| `V$SESSION`, `V$SYSSTAT`, `V$SYSTEM_EVENT` | Bajo |
| **`V$SQL`, `V$SQLAREA`** | Pueden ser costosas en sistemas con muchos cursores: recorren la *library cache* y adquieren *mutex*; consultarlas con frecuencia desde el monitoreo puede causar contención |
| `V$SQLSTATS` | Diseñada para el monitoreo: más barata que `V$SQL` |
| Uniones complejas entre `V$` | Planes deficientes si faltan estadísticas de objetos fijos ([S23D1](S23D1_DICCIONARIO_ORACLE.md), sección 4.3) |
| `GV$` en RAC | Lanza procesos paralelos en cada instancia |

---

## 5. Conceptos técnicos importantes

### 5.1. Método de diagnóstico con las vistas

| Pregunta | Fuente |
| --- | --- |
| ¿Cuánto trabajo hay ahora? | Sesiones activas (`V$SESSION`), `V$SYSMETRIC` (*Average Active Sessions*, *Database Time Per Sec*) |
| ¿En qué se gasta el tiempo? | Diferencias de `V$SYS_TIME_MODEL` y `V$SYSTEM_EVENT` (o `V$SYSTEM_WAIT_CLASS`) entre dos instantes |
| ¿Qué sentencias consumen? | Diferencias de `V$SQLSTATS` (tiempo, CPU, lecturas, ejecuciones) |
| ¿Qué hace una sesión concreta? | `V$SESSION`, `V$SESSION_EVENT`, `V$SESSTAT`, `V$SESS_TIME_MODEL` |
| ¿Hay bloqueos? | `V$SESSION.BLOCKING_SESSION`, `V$LOCK` |
| ¿Hay presión de memoria? | `V$SGA_RESIZE_OPS`, `V$PGASTAT`, asesores |
| ¿Se acerca a algún límite? | `V$RESOURCE_LIMIT` |
| ¿Cuánto falta para una operación larga? | `V$SESSION_LONGOPS` |

### 5.2. Vistas `V$` frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Sesiones | `V$SESSION` | `pg_stat_activity` |
| Esperas acumuladas | `V$SYSTEM_EVENT`, `V$SESSION_EVENT` | No (solo instantáneas) |
| Modelo de tiempo | `V$SYS_TIME_MODEL` | No nativo |
| Estadísticas globales | `V$SYSSTAT` (miles) | `pg_stat_database`, `pg_stat_io`, `pg_stat_wal` |
| SQL | `V$SQL`, `V$SQLSTATS` (nativas) | `pg_stat_statements` (extensión) |
| Planes en memoria | `V$SQL_PLAN` | No (`auto_explain` en los registros) |
| Métricas calculadas | `V$SYSMETRIC` | No (herramientas externas) |
| Operaciones largas | `V$SESSION_LONGOPS` | `pg_stat_progress_*` |
| Límites | `V$RESOURCE_LIMIT` | Comparación manual con `max_connections` |

---

## 6. Ejemplos ilustrativos

### 6.1. Sesiones activas y su espera actual

```sql
SELECT s.sid, s.serial#, s.username, s.status, s.sql_id, s.event, s.wait_class,
       s.state, ROUND(s.wait_time_micro / 1e6, 1) AS espera_s,
       s.blocking_session, s.module, s.machine, s.last_call_et AS segundos_en_llamada
FROM   v$session s
WHERE  s.type = 'USER' AND s.status = 'ACTIVE' AND s.wait_class <> 'Idle'
ORDER  BY s.last_call_et DESC;
```

### 6.2. Principales esperas de la instancia desde el arranque

```sql
SELECT event, wait_class, total_waits,
       ROUND(time_waited_micro / 1e6)                         AS segundos,
       ROUND(time_waited_micro / NULLIF(total_waits, 0) / 1000, 2) AS ms_media
FROM   v$system_event
WHERE  wait_class <> 'Idle'
ORDER  BY time_waited_micro DESC FETCH FIRST 10 ROWS ONLY;
```

Al ser acumulado desde el arranque, conviene compararlo con dos lecturas separadas en el tiempo (o usar AWR/Statspack).

### 6.3. Modelo de tiempo

```sql
SELECT stat_name, ROUND(value / 1e6) AS segundos
FROM   v$sys_time_model
WHERE  stat_name IN ('DB time', 'DB CPU', 'sql execute elapsed time', 'parse time elapsed',
                     'hard parse elapsed time', 'PL/SQL execution elapsed time')
ORDER  BY value DESC;
```

### 6.4. Métricas del último minuto

```sql
SELECT metric_name, ROUND(value, 2) AS valor, metric_unit
FROM   v$sysmetric
WHERE  group_id = 2                                  -- intervalo de 60 s
AND    metric_name IN ('Average Active Sessions', 'Database Time Per Sec', 'Host CPU Utilization (%)',
                       'User Transaction Per Sec', 'Physical Reads Per Sec', 'Redo Generated Per Sec',
                       'Hard Parse Count Per Sec', 'Executions Per Sec');
```

### 6.5. Sentencias que más tiempo consumen (en memoria)

```sql
SELECT sql_id, executions,
       ROUND(elapsed_time / 1e6)                              AS total_s,
       ROUND(elapsed_time / NULLIF(executions, 0) / 1000, 1)  AS ms_por_ejec,
       ROUND(cpu_time / 1e6)                                  AS cpu_s,
       buffer_gets, disk_reads, rows_processed,
       SUBSTR(sql_text, 1, 60)                                AS texto
FROM   v$sqlstats
ORDER  BY elapsed_time DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.6. Plan de un cursor en memoria

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('8w3k2t9q1xvzn', NULL, 'TYPICAL'));
```

([S13D3](S13D3_PLANES_EJECUCION.md))

### 6.7. Uso de los límites de recursos

```sql
SELECT resource_name, current_utilization, max_utilization, limit_value
FROM   v$resource_limit
WHERE  resource_name IN ('processes', 'sessions', 'transactions', 'parallel_max_servers');
```

### 6.8. Progreso de operaciones largas

```sql
SELECT sid, opname, target, sofar, totalwork,
       ROUND(100 * sofar / NULLIF(totalwork, 0), 1) AS pct, time_remaining AS seg_restantes
FROM   v$session_longops
WHERE  sofar < totalwork;
```

### 6.9. Definición de una vista dinámica

```sql
SELECT view_definition FROM v$fixed_view_definition WHERE view_name = 'GV$SESSION_LONGOPS';
```

---

## 7. Enfoque profesional DBA

- **Comprender la arquitectura** (`X$` → `GV$` → `V$`) y la disponibilidad de las vistas en cada fase.
- **Aplicar el método de tiempo**: DB time y modelo de tiempo para saber dónde, esperas para saber en qué, SQL para saber quién.
- **Trabajar con diferencias** de los valores acumulados, o con las métricas ya calculadas de `V$SYSMETRIC`.
- **Conocer los eventos de espera** más frecuentes y lo que indica cada clase.
- **Consultar con cuidado**: `V$SQLSTATS` en lugar de `V$SQL` para el monitoreo frecuente, estadísticas de objetos fijos al día.
- **Usar `GV$`** en RAC y `CON_ID` en CDB.
- **Respetar las licencias** (ASH, AWR, SQL Monitor) y configurar `CONTROL_MANAGEMENT_PACK_ACCESS` en consecuencia.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Interpretar acumulados desde el arranque como actuales | Conclusiones erróneas | Diferencias o métricas |
| Uniones de varias `V$` | Valores de instantes distintos | Interpretar con cautela |
| Consultas frecuentes a `V$SQL` desde el monitoreo | Contención en la *library cache* | `V$SQLSTATS`, menor frecuencia |
| Buscar sentencias antiguas en `V$SQL` | Ya desalojadas | AWR o Statspack |
| Consultar `V$ACTIVE_SESSION_HISTORY` sin licencia | Incumplimiento de licencia | `CONTROL_MANAGEMENT_PACK_ACCESS` y alternativas |
| `V$` en RAC esperando ver todo el clúster | Solo la instancia local | `GV$` |
| Esperas `Idle` incluidas en los análisis | Distorsión (tiempo del cliente) | Excluirlas |
| Optimizar la mayor espera sin relacionarla con el DB time | Esfuerzo sin impacto | Priorizar por contribución al DB time |
| Estadísticas de objetos fijos ausentes | Consultas lentas a `V$` | `GATHER_FIXED_OBJECTS_STATS` |
| Conceder `SELECT ANY DICTIONARY` a todos para ver `V$` | Exposición | `SELECT_CATALOG_ROLE` a quien lo necesite |

---

## 9. Resumen conceptual

- Las **vistas dinámicas** muestran el **estado en memoria** de la instancia; se construyen sobre las **tablas fijas `X$`**, con **`GV$`** (todas las instancias, `INST_ID`) y **`V$`** (la instancia actual), y se acceden mediante sinónimos públicos.
- Su disponibilidad depende de la fase: memoria en `NOMOUNT`, archivo de control en `MOUNT`, todo en `OPEN`; **no tienen lectura consistente** y sus estadísticas son **acumuladas** desde el arranque.
- El **modelo de esperas** clasifica el tiempo no en CPU en **eventos** y **clases** (User I/O, Commit, Concurrency, Application, Configuration...); el **modelo de tiempo** define el **DB time** (CPU + esperas no inactivas) como la medida a reducir.
- Las vistas cubren instancia y base, **sesiones** y procesos, **esperas**, **estadísticas**, **SQL** y cursores, memoria, bloqueos, E/S, operaciones largas, **métricas**, servicios y límites de recursos.
- En CDB se usa `CON_ID`; en RAC, `GV$`.
- `V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_*` y `V$SQL_MONITOR` requieren **paquetes con licencia**.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Reference: Dynamic Performance Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/dynamic-performance-views.html)
- [Oracle Database 19c — Reference: Oracle Wait Events](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/oracle-wait-events.html)
- [Oracle Database 19c — Reference: Statistics Descriptions](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/statistics-descriptions-2.html)
- [Oracle Database 19c — Performance Tuning Guide: Measuring Database Performance (modelo de tiempo)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/measuring-database-performance.html)
- [Oracle Database 19c — Database Licensing Information User Manual (Diagnostics y Tuning Pack)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [Oracle Database 19c — Concepts: Data Dictionary and Dynamic Performance Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-dictionary-and-dynamic-performance-views.html)

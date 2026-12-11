# ASH: Active Session History (conceptos)

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** el modelo de esperas, el DB time y `V$SESSION` se estudiaron en [S23D2](S23D2_VISTAS_DINAMICAS.md); AWR, que conserva una parte de ASH, en [S23D3](S23D3_AWR.md). Este documento estudia los **conceptos de ASH**: el principio del **muestreo** de sesiones activas; su **arquitectura** (muestras cada segundo en un *buffer* circular de la SGA, `V$ACTIVE_SESSION_HISTORY`, volcado de una de cada diez muestras a `DBA_HIST_ACTIVE_SESS_HISTORY`); el **contenido** de una muestra (sesión, estado, evento, SQL, línea del plan, bloqueador, objeto, contexto de la aplicación); la **interpretación estadística** (una muestra ≈ un segundo de DB time; diez segundos en AWR); el análisis por **dimensiones** (eventos, SQL, sesiones, módulos, objetos, bloqueadores, líneas de plan); el **informe ASH** y las herramientas gráficas; los **límites** del muestreo; ASH en **RAC** y **CDB**; la **licencia** y las alternativas sin ella. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

AWR responde a "¿qué pasó en esta hora?" con **totales** del intervalo. Pero muchos problemas son **cortos o concretos**:

- "Entre las 10:12 y las 10:15 la aplicación se congeló."
- "Este usuario se quejó de lentitud a las 9:40."
- "¿Qué línea del plan de esta consulta consume el tiempo?"
- "¿Quién bloqueaba a quién hace veinte minutos?"

Los totales de AWR diluyen un problema de tres minutos en una hora, y las vistas `V$SESSION` solo muestran el instante actual. **Active Session History** (ASH) cubre ese hueco: **cada segundo**, Oracle toma una **muestra** del estado de todas las sesiones **activas** y la guarda. Con esas muestras se puede reconstruir, con granularidad de segundos, qué hacía la base en cualquier momento reciente, y agregar el tiempo por cualquier dimensión: evento, sentencia, sesión, usuario, módulo, objeto, línea del plan.

ASH forma parte del **Diagnostics Pack** (licencia de Enterprise Edition), como AWR.

---

## 2. Fundamentos y conceptos

### 2.1. El principio del muestreo

| Concepto | Detalle |
| --- | --- |
| Qué se muestrea | Las sesiones **activas**: en CPU o esperando en un evento **no inactivo** (las sesiones esperando al cliente no se muestrean) |
| Frecuencia | **Una vez por segundo** |
| Coste | Muy bajo: se lee directamente la memoria de las estructuras de sesión, sin SQL ni bloqueos |
| Consecuencia estadística | Cada muestra representa **aproximadamente un segundo de DB time** de esa sesión |

Por tanto, **contar muestras** equivale a **estimar tiempo**: si en un minuto hay 480 muestras, hubo de media 8 sesiones activas (480 s de DB time / 60 s); si 300 de esas muestras tienen el evento `enq: TX - row lock contention`, ese evento supuso unos 300 segundos de DB time.

### 2.2. Arquitectura

| Componente | Detalle |
| --- | --- |
| *Buffer* de ASH | Área **circular** en la SGA (en la *shared pool*); su tamaño depende del número de CPU y está acotado; suele cubrir de **minutos a pocas horas** según la actividad |
| **`V$ACTIVE_SESSION_HISTORY`** | Contenido del *buffer* en memoria: **todas** las muestras (una por segundo) |
| Volcado a AWR | **Una de cada diez muestras** se guarda en **`DBA_HIST_ACTIVE_SESS_HISTORY`** (en cada instantánea de AWR o cuando el *buffer* se llena en dos tercios, por MMNL) |
| Retención en AWR | La de AWR ([S23D3](S23D3_AWR.md)) |

Consecuencia: en `V$ACTIVE_SESSION_HISTORY` cada muestra ≈ **1 segundo**; en `DBA_HIST_ACTIVE_SESS_HISTORY` cada muestra ≈ **10 segundos**.

### 2.3. Contenido de una muestra

| Grupo | Columnas principales |
| --- | --- |
| Cuándo | `SAMPLE_ID`, **`SAMPLE_TIME`** |
| Quién | `SESSION_ID`, `SESSION_SERIAL#`, `USER_ID`, `SESSION_TYPE` (`FOREGROUND`/`BACKGROUND`), **`PROGRAM`**, **`MODULE`**, **`ACTION`**, `CLIENT_ID`, `MACHINE`, `SERVICE_HASH`, `CON_ID` |
| Qué estado | **`SESSION_STATE`** (`ON CPU` / `WAITING`), **`EVENT`**, **`WAIT_CLASS`**, `P1`/`P2`/`P3`, `TIME_WAITED` |
| Qué ejecuta | **`SQL_ID`**, `SQL_CHILD_NUMBER`, **`SQL_PLAN_HASH_VALUE`**, **`SQL_PLAN_LINE_ID`**, `SQL_PLAN_OPERATION`, `SQL_PLAN_OPTIONS`, `SQL_EXEC_ID`, `SQL_EXEC_START`, **`TOP_LEVEL_SQL_ID`** (la sentencia o llamada PL/SQL de nivel superior), `PLSQL_ENTRY_OBJECT_ID` |
| Fase | `IN_PARSE`, `IN_HARD_PARSE`, `IN_SQL_EXECUTION`, `IN_PLSQL_EXECUTION`, `IN_CONNECTION_MGMT`... |
| Bloqueo | **`BLOCKING_SESSION`**, `BLOCKING_SESSION_SERIAL#`, `BLOCKING_SESSION_STATUS`, `BLOCKING_INST_ID` |
| Objeto | **`CURRENT_OBJ#`**, `CURRENT_FILE#`, `CURRENT_BLOCK#`, `CURRENT_ROW#` (válidos en esperas relacionadas con objetos) |
| Recursos | `PGA_ALLOCATED`, `TEMP_SPACE_ALLOCATED`, `TM_DELTA_TIME`, `TM_DELTA_CPU_TIME`, `DELTA_READ_IO_REQUESTS`... |
| Paralelismo | `QC_SESSION_ID`, `QC_INSTANCE_ID` (coordinador de la consulta paralela) |

### 2.4. Análisis por dimensiones

| Dimensión | Pregunta |
| --- | --- |
| **Tiempo** | ¿Cuándo empezó y terminó el problema? (muestras por minuto) |
| **Evento / clase de espera** | ¿En qué se gastó el tiempo? |
| **SQL_ID** | ¿Qué sentencias? |
| **SQL_PLAN_LINE_ID** | ¿Qué operación del plan? |
| **Sesión / usuario / módulo / programa / servicio** | ¿Qué aplicación o proceso? |
| **CURRENT_OBJ#** | ¿Qué objeto (en esperas de E/S o bloqueos)? |
| **BLOCKING_SESSION** | ¿Quién bloqueaba? |
| **Fase** | ¿Análisis, ejecución SQL, PL/SQL? |

El análisis típico es **multidimensional**: por ejemplo, "en los tres minutos del incidente, el 70 % de las muestras era `enq: TX - row lock contention`, todas en la sentencia X, bloqueadas por la sesión 812 del módulo `CARGA_NOCTURNA`".

---

## 3. Arquitectura y componentes

### 3.1. Herramientas de análisis

| Herramienta | Descripción |
| --- | --- |
| **SQL sobre `V$ACTIVE_SESSION_HISTORY` / `DBA_HIST_ACTIVE_SESS_HISTORY`** | Máxima flexibilidad: agrupar por cualquier dimensión |
| **`ashrpt.sql`** / `ashrpti.sql` | **Informe ASH** de un intervalo (incluso de unos minutos): *top events*, *top SQL*, *top sessions*, *top objects*, actividad por intervalos, bloqueadores |
| `DBMS_WORKLOAD_REPOSITORY.ASH_REPORT_HTML` | Igual, como función |
| Enterprise Manager: ASH Analytics, *Performance Hub* | Visualización gráfica con filtros por dimensión |
| `DBMS_PERF.REPORT_PERFHUB` | *Performance Hub* en HTML activo sin Enterprise Manager |
| `ashdump` (`ALTER SESSION SET EVENTS 'immediate trace name ashdump level 10'`) | Volcado del *buffer* a un archivo de traza, útil cuando la base está tan saturada que no se puede consultar |
| `V$ACTIVE_SESSION_HISTORY` desde una *standby* (Active Data Guard) | ASH de la *standby* |

### 3.2. ASH en RAC y CDB

| Entorno | Comportamiento |
| --- | --- |
| RAC | Cada instancia tiene su *buffer*; `GV$ACTIVE_SESSION_HISTORY` reúne todas; `INST_ID`/`INSTANCE_NUMBER`; esperas `gc ...` de clúster |
| CDB | `CON_ID` en cada muestra; desde una PDB, solo sus sesiones |

### 3.3. Licencia y alternativas

| Aspecto | Detalle |
| --- | --- |
| Licencia | `V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_ACTIVE_SESS_HISTORY`, `ashrpt.sql` y las herramientas basadas en ASH requieren el **Diagnostics Pack** |
| Sin licencia | Muestreo propio de `V$SESSION` (por ejemplo, un trabajo que guarda cada pocos segundos las sesiones activas con su evento, `SQL_ID` y bloqueador en una tabla); hay implementaciones conocidas de "ASH simulado" en la comunidad |
| Limitaciones de la alternativa | Menor frecuencia, coste mayor (SQL en lugar de lectura directa de memoria), menos columnas (sin línea del plan en versiones antiguas: `V$SESSION` incluye `SQL_EXEC_ID` pero la línea del plan solo está en ASH y SQL Monitor) |

---

## 4. Funcionamiento interno

### 4.1. Ciclo de muestreo

1. Cada segundo, el proceso de muestreo (asociado a MMNL) recorre las estructuras de las sesiones en la SGA **sin adquirir bloqueos** (lectura "sucia").
2. Para cada sesión activa, escribe una fila en el *buffer* circular con su estado.
3. Cuando el *buffer* se llena en dos tercios, o en cada instantánea de AWR, MMNL/MMON vuelcan una de cada diez muestras a las tablas de AWR.
4. Las muestras más antiguas del *buffer* se sobrescriben.

Al leer la memoria sin bloqueos, ASH sigue funcionando cuando la base está colapsada (bloqueos de *latch*, *shared pool* agotada), precisamente cuando más se necesita.

### 4.2. Interpretación estadística correcta

| Afirmación | ¿Válida? |
| --- | --- |
| "La sentencia X aparece en 600 muestras de `V$ASH` en una hora: consumió unos 600 s de DB time" | **Sí** (estimación) |
| "La sentencia X aparece en 60 muestras de `DBA_HIST_ASH`: unos 600 s" | **Sí** (×10) |
| "Una consulta que dura 0,2 s y se ejecuta una vez no aparece: no existe" | **No**: las operaciones muy cortas pueden no ser muestreadas; ASH capta bien lo que **consume tiempo en total** (lo frecuente o lo largo) |
| "Número de ejecuciones de una sentencia a partir de ASH" | **No**: ASH estima tiempo, no cuenta ejecuciones (para eso, `V$SQLSTATS`/AWR); con `SQL_EXEC_ID` se pueden distinguir ejecuciones largas |
| "`TIME_WAITED` de las muestras suma el tiempo de espera" | **No**: `TIME_WAITED` solo se rellena en la última muestra de una espera y sumarlo sesga el resultado; se cuentan muestras |
| "Duración de una espera concreta larga" | Aproximadamente, por el número de muestras consecutivas de esa sesión en esa espera |

La regla: **contar muestras**, no sumar tiempos de columnas.

---

## 5. Conceptos técnicos importantes

### 5.1. ASH frente a AWR y `V$`

| Aspecto | `V$SESSION` | ASH | AWR |
| --- | --- | --- | --- |
| Granularidad temporal | Instante actual | Segundos (10 s en el historial) | Intervalo de la instantánea |
| Alcance histórico | Ninguno | Minutos-horas en memoria; retención de AWR en disco | Retención de AWR |
| Unidad de análisis | Sesión | Muestra (≈ tiempo) | Totales del intervalo |
| Problemas cortos | Si se observa en el momento | **Sí** | Diluidos |
| Problemas de una sesión o usuario | Sí (ahora) | **Sí** | No |
| Ejecuciones y totales exactos | No | No | **Sí** |
| Licencia | Incluida | Diagnostics Pack | Diagnostics Pack |

Los dos se complementan: AWR para la visión de conjunto y las tendencias; ASH para localizar el problema en el tiempo y en sus dimensiones.

### 5.2. ASH frente a PostgreSQL

| Aspecto | Oracle ASH | PostgreSQL |
| --- | --- | --- |
| Muestreo nativo | Sí, cada segundo | No |
| Alternativas | — | Muestreo propio de `pg_stat_activity` ([S22D3](S22D3_SESIONES.md)), extensión `pg_wait_sampling`, herramientas como pgwatch, PMM, *Performance Insights* en la nube |
| Línea del plan | Sí (`SQL_PLAN_LINE_ID`) | No |
| Bloqueador en la muestra | Sí | `pg_blocking_pids` en el muestreo propio |

---

## 6. Ejemplos ilustrativos

### 6.1. Perfil de actividad por minuto en un incidente

```sql
SELECT TO_CHAR(TRUNC(sample_time, 'MI'), 'HH24:MI') AS minuto,
       ROUND(COUNT(*) / 60, 1)                                        AS sesiones_activas_medias,
       ROUND(SUM(CASE WHEN session_state = 'ON CPU' THEN 1 ELSE 0 END) / 60, 1) AS en_cpu
FROM   v$active_session_history
WHERE  sample_time BETWEEN TIMESTAMP '2026-12-11 10:05:00' AND TIMESTAMP '2026-12-11 10:25:00'
GROUP  BY TRUNC(sample_time, 'MI')
ORDER  BY 1;
```

```text
MINUTO SESIONES_ACTIVAS_MEDIAS EN_CPU
------ ----------------------- ------
10:10                      6.2    3.9
10:11                      6.8    4.1
10:12                     41.5    3.6
10:13                     44.0    3.2
10:14                     39.8    3.5
10:15                      7.1    4.2
```

### 6.2. En qué se gastó el tiempo durante el pico

```sql
SELECT NVL(event, 'ON CPU') AS evento, wait_class, COUNT(*) AS muestras,
       ROUND(100 * RATIO_TO_REPORT(COUNT(*)) OVER (), 1) AS pct
FROM   v$active_session_history
WHERE  sample_time BETWEEN TIMESTAMP '2026-12-11 10:12:00' AND TIMESTAMP '2026-12-11 10:15:00'
GROUP  BY event, wait_class
ORDER  BY muestras DESC FETCH FIRST 5 ROWS ONLY;
```

```text
EVENTO                          WAIT_CLASS   MUESTRAS   PCT
------------------------------- ----------- --------- -----
enq: TX - row lock contention   Application      5412  71.3
ON CPU                                           1210  15.9
db file sequential read         User I/O          602   7.9
```

### 6.3. Quién bloqueaba

```sql
SELECT blocking_session, blocking_session_serial#, COUNT(*) AS muestras_bloqueadas,
       COUNT(DISTINCT session_id) AS sesiones_bloqueadas
FROM   v$active_session_history
WHERE  sample_time BETWEEN TIMESTAMP '2026-12-11 10:12:00' AND TIMESTAMP '2026-12-11 10:15:00'
AND    event = 'enq: TX - row lock contention'
GROUP  BY blocking_session, blocking_session_serial#
ORDER  BY muestras_bloqueadas DESC;

-- ¿Qué hacía el bloqueador? (si estaba activo aparece en ASH; si estaba inactivo con la transacción abierta, no)
SELECT sample_time, session_state, event, sql_id, module, action
FROM   v$active_session_history
WHERE  session_id = 812 AND session_serial# = 40211
AND    sample_time BETWEEN TIMESTAMP '2026-12-11 10:10:00' AND TIMESTAMP '2026-12-11 10:16:00'
ORDER  BY sample_time;
```

Si el bloqueador **no aparece** en ASH durante el bloqueo, estaba **inactivo** con una transacción abierta (por ejemplo, una aplicación que no confirmó): la información de quién era se obtiene de las muestras anteriores o de la auditoría.

### 6.4. Qué línea del plan consume el tiempo de una sentencia

```sql
SELECT sql_plan_hash_value, sql_plan_line_id, sql_plan_operation, sql_plan_options,
       NVL(event, 'ON CPU') AS evento, COUNT(*) AS muestras
FROM   v$active_session_history
WHERE  sql_id = '8w3k2t9q1xvzn' AND sample_time > SYSDATE - 1/24
GROUP  BY sql_plan_hash_value, sql_plan_line_id, sql_plan_operation, sql_plan_options, event
ORDER  BY muestras DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.5. Actividad histórica de un módulo (AWR: ×10)

```sql
SELECT TRUNC(sample_time, 'HH24') AS hora, module,
       COUNT(*) * 10 AS segundos_db_time_estimados
FROM   dba_hist_active_sess_history
WHERE  sample_time > SYSDATE - 7 AND module = 'CARGA_NOCTURNA'
GROUP  BY TRUNC(sample_time, 'HH24'), module
ORDER  BY 1;
```

### 6.6. Informe ASH de un intervalo corto

```text
SQL> @?/rdbms/admin/ashrpt.sql
Enter value for report_type: html
Enter value for begin_time: 12/11/26 10:12:00
Enter value for duration: 3
Enter value for report_name: ash_erp_20261211_1012.html
```

### 6.7. Muestreo propio sin licencia (esquema)

```sql
CREATE TABLE dba_mon.muestras_sesiones AS
SELECT SYSTIMESTAMP AS momento, sid, serial#, username, status, sql_id, event, wait_class,
       blocking_session, module, action, machine
FROM   v$session WHERE 1 = 0;

-- Programado cada 10–15 segundos con el Scheduler (S23D5), con purga periódica
INSERT INTO dba_mon.muestras_sesiones
SELECT SYSTIMESTAMP, sid, serial#, username, status, sql_id, event, wait_class,
       blocking_session, module, action, machine
FROM   v$session
WHERE  type = 'USER' AND status = 'ACTIVE' AND wait_class <> 'Idle';
```

---

## 7. Enfoque profesional DBA

- **Confirmar la licencia** antes de usar ASH; sin ella, implantar un **muestreo propio** de `V$SESSION`.
- **Usar ASH para problemas acotados**: localizar el intervalo exacto, el evento dominante, las sentencias, las líneas del plan, los objetos, los bloqueadores y la aplicación.
- **Aplicar la interpretación estadística** correcta: contar muestras (×1 en memoria, ×10 en AWR), no sumar `TIME_WAITED`, no contar ejecuciones.
- **Combinar ASH con AWR**: visión de conjunto con AWR, detalle temporal y dimensional con ASH.
- **Aprovechar `MODULE`, `ACTION` y `CLIENT_IDENTIFIER`**: pedir a las aplicaciones que los rellenen (`DBMS_APPLICATION_INFO`) para que ASH identifique qué parte de la aplicación genera la carga.
- **Conocer los recursos de emergencia** (`ashdump`) para bases colapsadas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Usar ASH sin licencia | Incumplimiento | Muestreo propio |
| Sumar `TIME_WAITED` | Estimaciones erróneas | Contar muestras |
| Olvidar el factor 10 en `DBA_HIST_ACTIVE_SESS_HISTORY` | Subestimar el tiempo | ×10 |
| Buscar en `V$ASH` un incidente de ayer | Ya sobrescrito | `DBA_HIST_ACTIVE_SESS_HISTORY` |
| Buscar el bloqueador inactivo en ASH | No aparece (solo se muestrean sesiones activas) | Muestras anteriores, auditoría, `V$SESSION` en el momento |
| Contar ejecuciones con ASH | Imposible | `V$SQLSTATS`, AWR |
| Aplicaciones sin `MODULE`/`ACTION` | No se distingue qué funcionalidad genera la carga | `DBMS_APPLICATION_INFO` |
| Concluir sobre operaciones muy cortas y poco frecuentes | Poco representadas | Trazas o SQL Monitor |
| Consultas sobre `DBA_HIST_ASH` sin filtro de fecha | Lentitud | Filtrar por `SAMPLE_TIME` y `SNAP_ID` |
| Esperar ASH en sesiones *idle* | No hay muestras | Es el diseño: solo actividad |

---

## 9. Resumen conceptual

- **ASH** muestrea **cada segundo** las sesiones **activas** (en CPU o en esperas no inactivas) leyendo la memoria sin bloqueos, y guarda las muestras en un ***buffer* circular** de la SGA (**`V$ACTIVE_SESSION_HISTORY`**); **una de cada diez** se conserva en AWR (**`DBA_HIST_ACTIVE_SESS_HISTORY`**).
- Cada muestra registra sesión, usuario, programa, **módulo/acción**, **estado**, **evento**, **`SQL_ID`**, **línea del plan**, **bloqueador**, **objeto** y recursos.
- **Contar muestras estima tiempo**: una muestra ≈ 1 s de DB time en memoria y ≈ 10 s en AWR; no se suman `TIME_WAITED` ni se cuentan ejecuciones.
- ASH permite analizar problemas **cortos** o de **una sesión** por cualquier **dimensión** (tiempo, evento, SQL, línea del plan, aplicación, objeto, bloqueador), con SQL, `ashrpt.sql` o herramientas gráficas.
- Complementa a AWR (totales e historial) y a `V$SESSION` (instante actual).
- Requiere el **Diagnostics Pack**; sin licencia, se implanta un muestreo propio de `V$SESSION`.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Performance Tuning Guide: Resolving Transient Performance Problems (ASH)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/resolving-transient-performance-problems.html)
- [Oracle Database 19c — Reference: `V$ACTIVE_SESSION_HISTORY`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ACTIVE_SESSION_HISTORY.html) y [`DBA_HIST_ACTIVE_SESS_HISTORY`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DBA_HIST_ACTIVE_SESS_HISTORY.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_WORKLOAD_REPOSITORY (`ASH_REPORT_*`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_WORKLOAD_REPOSITORY.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_APPLICATION_INFO](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_APPLICATION_INFO.html)
- [Oracle Database 19c — Database Licensing Information User Manual: Oracle Diagnostics Pack](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

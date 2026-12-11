# AWR: Automatic Workload Repository (conceptos)

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las vistas dinámicas, el modelo de esperas y el modelo de tiempo (*DB time*) se estudiaron en [S23D2](S23D2_VISTAS_DINAMICAS.md); AWR se mencionó como fuente de información (con su licencia) en [S13D1](S13D1_SQL_TUNING_BASICO.md) (sección 3.2). Este documento estudia los **conceptos de AWR**: qué problema resuelve (historial de rendimiento); su **arquitectura** (MMON y MMNL, instantáneas, tablas `WRH$`/`WRM$` en `SYSAUX`, vistas `DBA_HIST_*`); la **configuración** (intervalo, retención, número de sentencias); las **instantáneas manuales**; las **líneas base** (fijas, ventana móvil, plantillas) y los umbrales adaptativos; los **informes** (`awrrpt.sql` y variantes, comparación de periodos, informe de una sentencia, RAC) y la **lectura** de sus secciones principales; **ADDM**; AWR en **CDB/PDB** y en **RAC**; la exportación e importación de datos de AWR; el espacio en `SYSAUX`; la **licencia** (Diagnostics Pack) y la alternativa **Statspack**. El muestreo de sesiones activas (ASH) se estudia en [S23D4](S23D4_ASH.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Las vistas `V$` responden a "¿qué pasa **ahora**?" y acumulan contadores **desde el arranque**. Pero las preguntas habituales del rendimiento son otras:

- "Ayer entre las 10:00 y las 11:00 la aplicación fue lenta: ¿qué pasó?"
- "¿Qué ha cambiado desde la semana pasada, cuando todo iba bien?"
- "¿Cómo ha evolucionado la carga en los últimos meses?"
- "¿Qué sentencias consumieron más durante el cierre de mes?"

El **Automatic Workload Repository** (AWR) responde guardando **instantáneas** (*snapshots*) periódicas de las estadísticas de rendimiento de la instancia en tablas de la base de datos. La diferencia entre dos instantáneas describe la actividad de ese **intervalo**: tiempo de base de datos, esperas, sentencias principales, E/S, memoria. Sobre AWR se construyen los **informes AWR**, el diagnóstico automático **ADDM**, los asesores y buena parte de Enterprise Manager.

AWR forma parte del **Oracle Diagnostics Pack**, una opción con licencia de Enterprise Edition: el DBA debe saber si su organización la tiene antes de usarlo.

---

## 2. Fundamentos y conceptos

### 2.1. Arquitectura

| Componente | Función |
| --- | --- |
| **MMON** (*Manageability Monitor*) | Toma las **instantáneas** periódicas, calcula métricas, genera alertas, lanza ADDM tras cada instantánea ([S18D3](S18D3_PROCESOS_BACKGROUND.md)) |
| **MMNL** (*Manageability Monitor Light*) | Tareas ligeras y frecuentes, como volcar el *buffer* de ASH cuando se llena |
| Instantánea | Copia de los valores acumulados de muchas vistas `V$` (estadísticas, esperas, modelo de tiempo, SQL, segmentos, E/S, memoria, sistema operativo) en un instante, identificada por `SNAP_ID`, `DBID` e `INSTANCE_NUMBER` |
| Tablas | `WRH$_*` (datos históricos), `WRM$_*` (metadatos), `WRR$`, en el tablespace **`SYSAUX`** |
| Vistas | **`DBA_HIST_*`**: `DBA_HIST_SNAPSHOT`, `DBA_HIST_SYSSTAT`, `DBA_HIST_SYSTEM_EVENT`, `DBA_HIST_SYS_TIME_MODEL`, `DBA_HIST_SQLSTAT`, `DBA_HIST_SQLTEXT`, `DBA_HIST_SQL_PLAN`, `DBA_HIST_SEG_STAT`, `DBA_HIST_OSSTAT`, `DBA_HIST_ACTIVE_SESS_HISTORY`... |

### 2.2. Qué se guarda

| Categoría | Ejemplos |
| --- | --- |
| Estadísticas del sistema | `V$SYSSTAT`, `V$OSSTAT`, `V$SYS_TIME_MODEL` |
| Esperas | `V$SYSTEM_EVENT`, histogramas de espera |
| **SQL principal** | Las sentencias que más contribuyen en cada dimensión (tiempo, CPU, lecturas lógicas y físicas, ejecuciones, análisis...), con texto, planes y estadísticas por intervalo |
| Segmentos principales | Objetos con más lecturas lógicas y físicas, esperas de búfer, bloqueos de fila |
| E/S | Por archivo y por función |
| Memoria | SGA, PGA, asesores, redimensionamientos |
| ASH | Una de cada diez muestras de `V$ACTIVE_SESSION_HISTORY` ([S23D4](S23D4_ASH.md)) |
| Métricas | Historial de métricas del sistema |
| Configuración | Parámetros de inicialización |

Las estadísticas acumuladas se guardan **tal cual** (valores en el instante); los informes calculan las **diferencias** entre dos instantáneas. Por eso no se puede analizar un intervalo que cruce un **reinicio** de la instancia (los contadores vuelven a cero).

### 2.3. Configuración

| Atributo | Valor por defecto | Ajuste |
| --- | --- | --- |
| **Intervalo** | **60 minutos** | 15–30 minutos en sistemas con picos cortos (más detalle, más espacio) |
| **Retención** | **8 días** | Habitualmente 30–45 días o más: debe cubrir al menos un ciclo de negocio completo (un cierre de mes) para poder comparar |
| Número de sentencias por instantánea (`TOPNSQL`) | `DEFAULT` (30 por criterio, de forma aproximada) | Aumentar si interesan más sentencias |
| Nivel | `STATISTICS_LEVEL = TYPICAL` (necesario); `BASIC` desactiva AWR | — |

```sql
EXEC DBMS_WORKLOAD_REPOSITORY.MODIFY_SNAPSHOT_SETTINGS(retention => 43200, interval => 30);   -- minutos
SELECT snap_interval, retention, topnsql FROM dba_hist_wr_control;
```

### 2.4. Líneas base

| Tipo | Descripción |
| --- | --- |
| **Línea base fija** | Par de instantáneas que delimita un periodo "bueno" o representativo (por ejemplo, el último cierre de mes sin incidencias); sus instantáneas **no se purgan** |
| **Ventana móvil** (`SYSTEM_MOVING_WINDOW`) | Línea base que abarca los últimos N días (por defecto, igual a la retención); base de los **umbrales adaptativos** de las métricas |
| **Plantillas** | Crear líneas base automáticamente en el futuro, de una vez o periódicamente (por ejemplo, cada lunes de 9:00 a 12:00) |

Las líneas base permiten comparar el comportamiento actual con un periodo de referencia y conservar periodos importantes más allá de la retención.

### 2.5. Informes

| *Script* (`$ORACLE_HOME/rdbms/admin`) | Informe |
| --- | --- |
| **`awrrpt.sql`** | Informe AWR de la instancia actual entre dos instantáneas (HTML o texto) |
| `awrrpti.sql` | Igual, eligiendo base e instancia |
| **`awrddrpt.sql`** | **Comparación** de dos periodos (*diff report*) |
| **`awrsqrpt.sql`** | Informe de **una sentencia** (`SQL_ID`): estadísticas y planes en el periodo |
| `awrgrpt.sql`, `awrgdrpt.sql` | Informes **globales** de RAC (y su comparación) |
| `addmrpt.sql` | Informe de ADDM |
| `ashrpt.sql` | Informe de ASH ([S23D4](S23D4_ASH.md)) |
| `awrinfo.sql` | Información sobre el propio AWR (espacio, configuración) |
| `awrextr.sql`, `awrload.sql` | **Exportar** e **importar** datos de AWR (para analizarlos en otra base o enviarlos a Soporte) |
| `DBMS_WORKLOAD_REPOSITORY.AWR_REPORT_HTML/TEXT` | Las mismas salidas como funciones |

### 2.6. ADDM

**ADDM** (*Automatic Database Diagnostic Monitor*) analiza automáticamente cada par de instantáneas consecutivas:

| Aspecto | Detalle |
| --- | --- |
| Objetivo | Reducir el **DB time**: identifica los problemas que más contribuyen y cuantifica su impacto |
| Hallazgos | Por ejemplo: "SQL statements consuming significant database time", "Hard parsing", "Undersized SGA", "Commits and rollbacks", "Row lock waits", "I/O throughput" |
| Recomendaciones | Ajustar una sentencia (ejecutar el SQL Tuning Advisor), redimensionar memoria, cambiar el diseño de la aplicación, revisar E/S |
| Consulta | `DBA_ADDM_TASKS`, `DBA_ADDM_FINDINGS`, `DBA_ADVISOR_RECOMMENDATIONS`; `addmrpt.sql`; `DBMS_ADDM` |
| Modos | Por instancia, de base de datos (RAC), de PDB (versiones recientes) |

ADDM es un buen punto de partida, pero sus recomendaciones se **verifican**: la causa raíz puede estar fuera de su alcance (por ejemplo, un cambio en la aplicación).

---

## 3. Arquitectura y componentes

### 3.1. Estructura de un informe AWR y cómo leerlo

| Sección | Qué buscar |
| --- | --- |
| **Cabecera** | Base, instancia, versión, servidor, CPU, memoria; instantáneas, **Elapsed** (duración) y **DB Time** |
| **Load Profile** | Por segundo y por transacción: DB time, DB CPU, *redo*, lecturas lógicas y físicas, ejecuciones, *hard parses*, transacciones, inicios de sesión: comparar con la normalidad |
| **Instance Efficiency** | Proporciones (aciertos de caché, análisis): solo útiles como orientación |
| **Top 10 Foreground Events by Total Wait Time** | Dónde se gasta el DB time: **DB CPU** y los eventos principales con su **% DB time** y su latencia media |
| **Wait Classes / Time Model Statistics** | Desglose por clase y por componente (ejecución SQL, análisis, PL/SQL) |
| **Operating System Statistics** | CPU del servidor, carga, memoria: si la CPU del servidor está saturada por otros procesos |
| **SQL ordered by Elapsed Time / CPU Time / Gets / Reads / Executions / Parse Calls** | Las sentencias principales y su contribución |
| **Segments by Logical Reads / Physical Reads / Row Lock Waits / Buffer Busy Waits** | Objetos implicados |
| **IO Stats** | Por función y archivo: latencias |
| **Advisory Statistics** | Asesores de memoria |
| **init.ora Parameters** | Parámetros no por defecto |

Método de lectura habitual:

1. **Contexto**: duración, DB time y sesiones activas medias (DB time / Elapsed), comparados con el número de CPU.
2. **Dónde se va el tiempo**: *Top events* y modelo de tiempo.
3. **Quién lo consume**: SQL principales en la dimensión que corresponda al evento dominante (por ejemplo, lecturas físicas si domina `db file sequential read`).
4. **Qué objetos**: estadísticas de segmentos.
5. **Comparar** con un periodo normal (informe de comparación o línea base).

### 3.2. AWR en CDB y PDB

| Aspecto | Comportamiento |
| --- | --- |
| Instantáneas de la CDB | Se toman en la raíz y contienen datos de todos los contenedores (con `CON_ID`) |
| **Instantáneas por PDB** (12.2+) | Con `AWR_PDB_AUTOFLUSH_ENABLED = TRUE` (por defecto `FALSE`) se toman instantáneas propias en cada PDB, con su configuración |
| Vistas | `AWR_ROOT_*` (datos de la raíz vistos desde una PDB), `AWR_PDB_*` (datos de la PDB), `DBA_HIST_*` según el contexto |
| Informes | Desde la raíz o desde la PDB |

### 3.3. AWR en RAC y repositorios remotos

| Entorno | Detalle |
| --- | --- |
| RAC | Instantáneas coordinadas en todas las instancias con el mismo `SNAP_ID`; informes por instancia y globales |
| *Standby* con Active Data Guard | AWR remoto (*Remote Management Framework*, 12.2+) para guardar instantáneas de la *standby* en el primario o en otra base |
| AWR Warehouse | Repositorio central de AWR de muchas bases (Enterprise Manager) |

### 3.4. Espacio en `SYSAUX`

AWR (con ASH) suele ser el **mayor consumidor de `SYSAUX`** ([S20D1](S20D1_TABLESPACES_ORACLE.md), sección 6.6). El espacio depende del intervalo, la retención, `TOPNSQL`, el número de sentencias y objetos, y el número de contenedores e instancias. `awrinfo.sql` muestra el reparto. Las purgas automáticas pueden quedarse atrás (particiones de `WRH$` que no se dividen) y hacer crecer `SYSAUX`: hay notas de Soporte con los procedimientos de corrección.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de una instantánea

1. Al cumplirse el intervalo, **MMON** inicia la instantánea (en RAC, coordinada).
2. Lee las vistas `V$` correspondientes y las inserta en las tablas `WRH$` con el nuevo `SNAP_ID`.
3. Para el SQL, selecciona las sentencias principales según varios criterios comparando con la instantánea anterior, y guarda sus estadísticas, texto y planes.
4. Vuelca las muestras de ASH pendientes (una de cada diez).
5. Lanza **ADDM** sobre el intervalo recién cerrado.
6. Periódicamente, purga las instantáneas anteriores a la retención (salvo las de líneas base).

### 4.2. Instantáneas manuales

```sql
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;
```

Útiles para delimitar exactamente una prueba de carga, un proceso por lotes o un cambio: instantánea antes, ejecución, instantánea después, informe del intervalo.

---

## 5. Conceptos técnicos importantes

### 5.1. Licencia y alternativas

| Aspecto | Detalle |
| --- | --- |
| Licencia | AWR, ADDM, ASH, las vistas `DBA_HIST_*` y sus informes forman parte del **Diagnostics Pack** (Enterprise Edition); consultarlos constituye uso |
| Control | `CONTROL_MANAGEMENT_PACK_ACCESS` (`DIAGNOSTIC+TUNING` por defecto en EE; `NONE` desactiva el uso) |
| Registro de uso | `DBA_FEATURE_USAGE_STATISTICS` registra el uso de AWR (relevante en auditorías de licencias) |
| **Statspack** | Alternativa **gratuita** (incluida también en Standard Edition): instantáneas programadas en el esquema `PERFSTAT` (instalación con `spcreate.sql`) e informes con `spreport.sql`; menos detalle, sin ADDM ni ASH |
| Excepciones | Algunas plataformas en la nube incluyen los paquetes; Oracle ha anunciado cambios de licencia en algunas versiones o servicios: confirmar en la documentación de licencias vigente |

### 5.2. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Confirmar la licencia antes de usar AWR | Cumplimiento |
| Retención de al menos un ciclo de negocio (30–45 días) | Comparar con periodos equivalentes |
| Intervalo de 15–30 minutos en sistemas con picos | Los promedios de una hora ocultan picos cortos |
| Líneas base de periodos representativos | Referencia para comparar |
| Instantáneas manuales alrededor de pruebas y cambios | Intervalos exactos |
| Vigilar `SYSAUX` | Crecimiento de AWR |
| Leer los informes por el **tiempo** (DB time), no por las proporciones | Las proporciones engañan |
| Analizar intervalos cortos y relevantes | Los intervalos largos diluyen los problemas |

### 5.3. AWR frente a PostgreSQL

| Aspecto | Oracle AWR | PostgreSQL |
| --- | --- | --- |
| Historial nativo | Sí (con licencia) | No |
| Equivalentes | Statspack (gratuito) | Herramientas externas: `pg_profile`, `pgwatch`, PMM, Prometheus con exportadores, *Performance Insights* en la nube |
| Diagnóstico automático | ADDM | No nativo |
| SQL histórico | `DBA_HIST_SQLSTAT`, `DBA_HIST_SQL_PLAN` | Instantáneas de `pg_stat_statements` tomadas por herramientas externas ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) |

---

## 6. Ejemplos ilustrativos

### 6.1. Instantáneas disponibles

```sql
SELECT snap_id, instance_number,
       TO_CHAR(begin_interval_time, 'YYYY-MM-DD HH24:MI') AS inicio,
       TO_CHAR(end_interval_time, 'HH24:MI')              AS fin,
       startup_time
FROM   dba_hist_snapshot
WHERE  begin_interval_time > SYSDATE - 1
ORDER  BY snap_id;
```

### 6.2. Generar un informe AWR

```text
SQL> @?/rdbms/admin/awrrpt.sql
Enter value for report_type: html
Enter value for num_days: 1
Enter value for begin_snap: 48211
Enter value for end_snap: 48213
Enter value for report_name: awr_erp_20261211_1000_1100.html
```

### 6.3. Extracto ilustrativo de un informe (texto)

```text
              Snap Id      Snap Time      Sessions Curs/Sess
            --------- ------------------- -------- ---------
Begin Snap:     48211 11-Dic-26 10:00:02       412       3.1
  End Snap:     48213 11-Dic-26 11:00:05       438       3.3
   Elapsed:               60.05 (mins)
   DB Time:              482.40 (mins)

Load Profile                    Per Second   Per Transaction
~~~~~~~~~~~~~~~            ---------------   ---------------
             DB Time(s):               8.0               0.0
              DB CPU(s):               3.1               0.0
      Redo size (bytes):       4,812,331.2           2,904.1
  Logical read (blocks):         912,442.8             550.6
          Physical read:          21,330.1              12.9
             Executions:           6,812.4               4.1
           Hard parses:               41.2               0.0

Top 10 Foreground Events by Total Wait Time
Event                            Waits  Total Wait Time (sec)  Avg Wait  % DB time  Wait Class
------------------------- ------------ ---------------------- --------- ---------- ----------
DB CPU                                                 11,160               38.6
db file sequential read     12,881,402                  9,018   0.70ms       31.2  User I/O
enq: TX - row lock contention    4,210                  3,402  808.04ms      11.8  Application
log file sync                1,902,331                  1,544   0.81ms        5.3  Commit
```

Lectura: 8 sesiones activas de media (482 min de DB time en 60 min); el 39 % es CPU, el 31 % lecturas de un bloque con latencia buena (0,7 ms: muchas lecturas, no lentas) y un 12 % bloqueos de fila con esperas medias de 0,8 s. Siguientes pasos: sentencias por lecturas físicas y por tiempo, segmentos con *row lock waits* y la aplicación implicada en los bloqueos.

### 6.4. Evolución de una sentencia en el tiempo

```sql
SELECT s.snap_id, TO_CHAR(n.begin_interval_time, 'MM-DD HH24:MI') AS inicio,
       s.plan_hash_value, s.executions_delta AS ejec,
       ROUND(s.elapsed_time_delta / NULLIF(s.executions_delta, 0) / 1000, 1) AS ms_por_ejec,
       ROUND(s.buffer_gets_delta / NULLIF(s.executions_delta, 0))           AS gets_por_ejec
FROM   dba_hist_sqlstat s JOIN dba_hist_snapshot n USING (snap_id, dbid, instance_number)
WHERE  s.sql_id = '8w3k2t9q1xvzn'
ORDER  BY s.snap_id;
```

Un cambio de `PLAN_HASH_VALUE` coincidente con el aumento del tiempo por ejecución señala una **regresión de plan** ([S13D1](S13D1_SQL_TUNING_BASICO.md)).

### 6.5. Línea base del cierre de mes

```sql
BEGIN
  DBMS_WORKLOAD_REPOSITORY.CREATE_BASELINE(
    start_snap_id => 47012, end_snap_id => 47060, baseline_name => 'CIERRE_NOV_2026');
END;
/
SELECT baseline_name, start_snap_id, end_snap_id FROM dba_hist_baseline;
```

### 6.6. Hallazgos de ADDM

```sql
SELECT f.task_name, f.type, f.impact_type, ROUND(f.impact / 1e6) AS impacto_s, f.message
FROM   dba_advisor_findings f JOIN dba_addm_tasks t ON t.task_name = f.task_name
WHERE  t.begin_snap_id = 48212
ORDER  BY f.impact DESC;
```

### 6.7. Comprobar la licencia configurada

```sql
SHOW PARAMETER control_management_pack_access
SELECT name, detected_usages, last_usage_date FROM dba_feature_usage_statistics
WHERE  name LIKE '%Automatic Workload Repository%' OR name LIKE 'ADDM%';
```

---

## 7. Enfoque profesional DBA

- **Confirmar la licencia** del Diagnostics Pack y configurar `CONTROL_MANAGEMENT_PACK_ACCESS`; si no la hay, usar **Statspack**.
- **Configurar AWR** con una retención que cubra los ciclos de negocio y un intervalo acorde con los picos de carga.
- **Crear líneas base** de periodos representativos e instantáneas manuales alrededor de pruebas y cambios.
- **Leer los informes** con método: DB time y sesiones activas, eventos principales, sentencias y segmentos, comparación con lo normal.
- **Usar `DBA_HIST_*`** para análisis específicos (evolución de una sentencia, tendencias de carga).
- **Tomar ADDM** como punto de partida verificable.
- **Vigilar el espacio** de AWR en `SYSAUX`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Usar AWR sin licencia | Incumplimiento | Statspack o licencia |
| Retención de 8 días | Imposible comparar con el mes anterior | 30–45 días |
| Intervalos de una hora con picos de minutos | Problemas diluidos | Intervalos menores o ASH |
| Informe que cruza un reinicio | No es posible (contadores reiniciados) | Intervalos dentro de un mismo arranque |
| Informe de 24 horas | Promedios sin significado | Intervalos cortos del problema |
| Interpretar proporciones (*hit ratios*) como diagnóstico | Conclusiones erróneas | Tiempo y esperas |
| `STATISTICS_LEVEL = BASIC` | AWR desactivado | `TYPICAL` |
| `SYSAUX` creciendo por AWR | Espacio | Revisar la retención y las purgas |
| Aplicar ciegamente las recomendaciones de ADDM | Cambios innecesarios | Verificar |
| AWR por PDB sin necesidad | Espacio y sobrecarga | Activarlo solo donde aporte |

---

## 9. Resumen conceptual

- **AWR** guarda **instantáneas** periódicas (por defecto cada **60 minutos**, con **8 días** de retención) de las estadísticas de rendimiento en tablas `WRH$` de `SYSAUX`, consultables con las vistas **`DBA_HIST_*`**; las toma **MMON**.
- Los informes calculan **diferencias** entre dos instantáneas: **`awrrpt.sql`** (periodo), **`awrddrpt.sql`** (comparación), **`awrsqrpt.sql`** (una sentencia), informes globales de RAC; se leen por **DB time**, eventos principales, SQL y segmentos.
- Las **líneas base** conservan periodos de referencia y alimentan los umbrales adaptativos; las **instantáneas manuales** delimitan pruebas y cambios.
- **ADDM** analiza cada intervalo, cuantifica los problemas por su impacto en el DB time y propone recomendaciones.
- AWR funciona por CDB y, opcionalmente, por **PDB**; en RAC, de forma coordinada; sus datos pueden exportarse e importarse.
- AWR, ASH y ADDM requieren el **Diagnostics Pack**; **Statspack** es la alternativa gratuita.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Performance Tuning Guide: Gathering Database Statistics (AWR)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/gathering-database-statistics.html)
- [Oracle Database 19c — Performance Tuning Guide: Automatic Performance Diagnostics (ADDM)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/automatic-performance-diagnostics.html)
- [Oracle Database 19c — Performance Tuning Guide: Comparing Database Performance Over Time](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_WORKLOAD_REPOSITORY](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_WORKLOAD_REPOSITORY.html)
- [Oracle Database 19c — Database Licensing Information User Manual: Oracle Diagnostics Pack](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [Oracle Database 19c — Reference: `CONTROL_MANAGEMENT_PACK_ACCESS`, `STATISTICS_LEVEL`, `AWR_PDB_AUTOFLUSH_ENABLED`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

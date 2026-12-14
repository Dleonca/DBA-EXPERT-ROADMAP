# Diagnóstico de problemas en producción: método común para PostgreSQL y Oracle

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las herramientas de diagnóstico se estudiaron por motor: en PostgreSQL, las vistas de estadísticas ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)), las sesiones y esperas ([S22D3](S22D3_SESIONES.md)), las conexiones ([S22D4](S22D4_CONEXIONES.md)) y los registros ([S24D5](S24D5_LOGS.md)); en Oracle, las vistas dinámicas y el modelo de tiempo ([S23D2](S23D2_VISTAS_DINAMICAS.md)), AWR ([S23D3](S23D3_AWR.md)), ASH ([S23D4](S23D4_ASH.md)) y el registro de alertas ([S19D5](S19D5_ALERT_LOG.md)); la optimización de sentencias, en [S13D1](S13D1_SQL_TUNING_BASICO.md). Este documento propone un **método de diagnóstico** aplicable a ambos motores: la **clasificación** de los problemas (disponibilidad, rendimiento, errores, recursos, datos); el **proceso** (delimitar, medir, formular hipótesis, verificar, actuar, confirmar, documentar); el diagnóstico **por capas** (aplicación, red, conexiones, sesiones, base de datos, sistema operativo, almacenamiento); el análisis **basado en el tiempo** (dónde se gasta el tiempo de la base); los **árboles de decisión** para los síntomas más frecuentes ("la base va lenta", "no se puede conectar", "la base no arranca", "el disco se llena", "una consulta va lenta", "hay bloqueos"); la diferencia entre **mitigar** y **resolver**; la **recogida de evidencias**; y los errores de diagnóstico habituales. Versiones de referencia: **PostgreSQL 17/18** y **Oracle Database 19c y 23ai/26ai**.

---

## 1. Introducción

Un incidente en producción llega casi siempre como un **síntoma impreciso**: "la aplicación va lenta", "los usuarios no pueden entrar", "se cayó la base". Bajo presión, la tentación es actuar sobre la primera hipótesis (reiniciar, aumentar memoria, matar sesiones, reconstruir índices), lo que a veces alivia el síntoma, a menudo no, y casi siempre destruye las evidencias que permitirían entender la causa.

El diagnóstico profesional se apoya en un **método**:

- **Delimitar** el problema con hechos (qué, desde cuándo, a quién afecta, qué cambió).
- **Medir** en lugar de suponer, empezando por **dónde se gasta el tiempo**.
- **Recorrer las capas** de forma ordenada.
- **Separar** la mitigación inmediata de la resolución de la causa.
- **Documentar** para que no vuelva a ocurrir.

El método es el mismo en PostgreSQL y en Oracle; cambian las herramientas.

---

## 2. Fundamentos y conceptos

### 2.1. Clasificación de los problemas

| Tipo | Ejemplos | Primera pregunta |
| --- | --- | --- |
| **Disponibilidad** | La base no arranca, no acepta conexiones, se detuvo | ¿Está la instancia en marcha y qué dice su registro? |
| **Rendimiento** | Todo va lento; una función concreta va lenta; picos | ¿En qué se gasta el tiempo y desde cuándo? |
| **Errores** | Errores nuevos en la aplicación | ¿Qué error exacto, con qué código y desde cuándo? |
| **Recursos** | Disco lleno, memoria, conexiones agotadas, CPU al 100 % | ¿Qué recurso, quién lo consume y a qué ritmo? |
| **Datos** | Resultados incorrectos, corrupción, datos perdidos | ¿Qué datos, desde cuándo, qué operaciones los tocaron? |
| **Replicación / alta disponibilidad** | Réplica retrasada, conmutación fallida | ¿Dónde se detiene el flujo (envío, recepción, aplicación)? |

### 2.2. El proceso

| Fase | Contenido |
| --- | --- |
| **1. Delimitar** | Síntoma exacto, momento de inicio, alcance (todos los usuarios o algunos, una función o todas, un servidor o varios), qué cambió (despliegues, parches, configuración, volumen de datos, infraestructura) |
| **2. Medir** | Datos objetivos: sesiones activas y esperas, consumo de recursos, registros, métricas históricas |
| **3. Hipótesis** | Explicaciones compatibles con **todos** los datos |
| **4. Verificar** | Buscar datos que confirmen o descarten cada hipótesis (no solo los que la apoyan) |
| **5. Actuar** | Mitigar (restaurar el servicio) y, después, resolver la causa |
| **6. Confirmar** | Comprobar con datos que el problema desapareció y no se crearon otros |
| **7. Documentar** | Cronología, causa raíz, acciones, prevención |

### 2.3. Diagnóstico por capas

```text
Usuario / aplicación ──► red ──► pool de conexiones ──► sesión de base de datos ──► motor (CPU, memoria, bloqueos, E/S)
                                                                                         └─► sistema operativo ──► almacenamiento
```

| Capa | Preguntas | PostgreSQL | Oracle |
| --- | --- | --- | --- |
| Aplicación | ¿El tiempo se pasa en la base o fuera? ¿Cuántas llamadas por operación? | Métricas de la aplicación, `pg_stat_statements` (llamadas) | Métricas de la aplicación, `V$SQLSTATS`, `MODULE`/`ACTION` |
| Red | ¿Latencia, pérdidas, resolución de nombres? | `ping`, `ss`, tiempos de conexión ([S10D1](S10D1_TCP_IP.md)) | Igual; `tnsping`, registros del *listener* |
| *Pool* | ¿Esperas para obtener conexión? | PgBouncer `SHOW POOLS` | Métricas del *pool*, DRCP |
| Sesiones | ¿Cuántas activas, en qué estado, esperando qué? | `pg_stat_activity` | `V$SESSION`, ASH |
| Motor | ¿CPU, bloqueos, contención interna, E/S? | Eventos de espera, `pg_stat_io`, `pg_locks` | Modelo de tiempo, eventos, `V$LOCK` |
| SO | ¿CPU, memoria, intercambio, procesos? | `top`, `vmstat`, `pidstat` ([S9D5](S9D5_MEMORIA_CPU.md)) | Igual; `V$OSSTAT` |
| Almacenamiento | ¿Latencia, saturación, espacio? | `iostat -x`, `df` ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md)) | Igual; `V$IOSTAT_*`, ASM |

### 2.4. Análisis basado en el tiempo

La pregunta central del rendimiento es **en qué se gasta el tiempo**:

| Motor | Medida del trabajo de la base | Desglose |
| --- | --- | --- |
| **Oracle** | **DB time** (CPU + esperas no inactivas) y sesiones activas medias (AAS) | Modelo de tiempo, eventos de espera, ASH por SQL/sesión/objeto ([S23D2](S23D2_VISTAS_DINAMICAS.md)) |
| **PostgreSQL** | Sesiones activas (muestreo de `pg_stat_activity`) y tiempo total de las sentencias (`pg_stat_statements.total_exec_time`) | Eventos de espera muestreados; E/S y CPU por sentencia |

| Patrón | Interpretación |
| --- | --- |
| Sesiones activas ≤ núcleos de CPU, mayoría en CPU | Carga de cálculo: buscar las sentencias que más CPU consumen |
| Sesiones activas >> núcleos, en CPU | Saturación de CPU: cola de ejecución; reducir trabajo o concurrencia |
| Mayoría esperando E/S | Lecturas físicas: sentencias que leen mucho, caché insuficiente o almacenamiento lento (comparar latencia media) |
| Mayoría esperando bloqueos | Contención de aplicación: identificar la cabeza de la cadena |
| Esperas de contención interna (`LWLock`, *latches*, *mutex*) | Patrón de uso concreto (análisis duros, secuencias, particiones, subtransacciones) |
| Esperas de confirmación (`WALWrite`/`WALSync`, `log file sync`) | Latencia del registro de transacciones o confirmaciones excesivas |
| Pocas sesiones activas pero la aplicación lenta | El tiempo **no** está en la base: aplicación, red, *pool* |

---

## 3. Arquitectura y componentes

### 3.1. Árbol de decisión: "la base va lenta"

| Paso | Comprobación | Si... |
| --- | --- | --- |
| 1 | ¿Hay más sesiones activas de lo normal? | No → el tiempo está fuera de la base (paso 7) |
| 2 | ¿En qué esperan o están en CPU? | Agrupar por evento ([S22D3](S22D3_SESIONES.md) ejemplo 6.2; [S23D4](S23D4_ASH.md) ejemplo 6.2) |
| 3 | ¿Bloqueos? | Cabeza de la cadena: ¿sesión inactiva con transacción abierta? ¿DDL encolado? ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| 4 | ¿Pocas sentencias concentran el tiempo? | Sentencias principales: ¿cambio de plan? ¿más volumen? ([S13D1](S13D1_SQL_TUNING_BASICO.md)) |
| 5 | ¿E/S lenta? | Latencias del almacenamiento frente a lo normal |
| 6 | ¿Recursos del SO? | CPU, memoria, intercambio, procesos ajenos |
| 7 | Fuera de la base | *Pool* (esperas), red, aplicación (más llamadas por operación, N+1) |
| 8 | ¿Qué cambió? | Despliegues, estadísticas, configuración, volumen, infraestructura |

### 3.2. Árbol de decisión: "no se puede conectar"

| Paso | PostgreSQL | Oracle |
| --- | --- | --- |
| 1. ¿Está la instancia en marcha? | `systemctl status`, `pg_isready` | `ps -ef \| grep pmon`, `srvctl status database` |
| 2. ¿Escucha? | `ss -ltnp \| grep 5432`, `listen_addresses` | `lsnrctl status`, servicios registrados |
| 3. ¿Llega la conexión? (red, cortafuegos) | `Connection refused` / `timed out` ([S10D4](S10D4_SSH_FIREWALL.md)) | `TNS-12541`, `TNS-12170` |
| 4. ¿Se autoriza? | `pg_hba.conf`, contraseña, rol | `ORA-01017`, cuenta bloqueada o caducada |
| 5. ¿Hay plazas? | `too many clients`, límites por rol | `ORA-00020`, `ORA-12516/12520` |
| 6. ¿Servicio o base correctos? | Base inexistente, `datallowconn` | `ORA-12514` (servicio no registrado), PDB cerrada |
| 7. ¿TLS? | Certificados, `sslmode` | Configuración de red cifrada |

### 3.3. Árbol de decisión: "la base no arranca"

| Paso | PostgreSQL | Oracle |
| --- | --- | --- |
| 1. Registro | Registro del servidor o `journalctl -u postgresql*` | Registro de alertas ([S19D5](S19D5_ALERT_LOG.md)) |
| 2. Configuración | Error de sintaxis en `postgresql.conf` | `ORA-01078`, SPFILE erróneo ([S19D3](S19D3_SPFILE_PFILE.md)) |
| 3. Memoria | `could not map anonymous shared memory`, páginas enormes | `ORA-27102`, `ORA-00845` |
| 4. Archivos | Permisos del directorio de datos, `postmaster.pid` obsoleto, volumen no montado | `ORA-00205` (control), `ORA-01157` (datos) ([S19D4](S19D4_STARTUP_SHUTDOWN.md)) |
| 5. Recuperación | Recuperación larga en curso (`log_startup_progress_interval`), WAL dañado | `ORA-01113`, *redo* dañado |
| 6. Espacio | Volumen de datos o de WAL lleno | FRA o sistema de archivos llenos |

### 3.4. Árbol de decisión: "el disco se llena"

| Pregunta | PostgreSQL | Oracle |
| --- | --- | --- |
| ¿Qué volumen y qué directorio crece? | `du` sobre `PGDATA`, `pg_wal`, registros, temporales | `du`, ASM `USABLE_FILE_MB`, FRA, ADR, `adump` |
| ¿Registro de transacciones? | Archivado fallido, *slots* inactivos ([S26D1](S26D1_COMPARACION_PRODUCCION.md), ejemplo 6.3) | FRA: archivados sin copiar o sin borrar |
| ¿Datos? | Crecimiento, hinchazón ([S24D4](S24D4_BLOAT.md)) | Segmentos, papelera ([S25D2](S25D2_SEGMENTOS.md)) |
| ¿Temporales? | Consultas con archivos temporales grandes | `TEMP` |
| ¿Registros y trazas? | Registro detallado olvidado | Trazas e incidentes repetidos, `listener.log` |

---

## 4. Funcionamiento interno

### 4.1. Mitigar frente a resolver

| Acción de mitigación | Efecto inmediato | Lo que **no** resuelve | Coste en evidencias |
| --- | --- | --- | --- |
| Reiniciar la instancia | Libera bloqueos, memoria, conexiones | La causa (volverá) | **Alto**: se pierden sesiones, estadísticas acumuladas (PostgreSQL), memoria |
| Terminar sesiones | Libera bloqueos o recursos | Por qué la sesión se comportó así | Medio |
| Ampliar espacio | Evita la parada | El crecimiento anómalo | Bajo |
| Restaurar estadísticas o fijar un plan | Recupera el rendimiento de una sentencia | Por qué cambió | Bajo |
| Conmutar a la réplica | Restaura el servicio | El fallo del primario | Bajo si se preserva el primario |

Regla práctica: **antes de mitigar, capturar las evidencias** que se perderán (unos minutos bastan): sesiones y esperas, bloqueos, registro, métricas del SO. Si el impacto exige actuar de inmediato, capturar lo mínimo imprescindible.

### 4.2. Kit de captura de evidencias

| Evidencia | PostgreSQL | Oracle |
| --- | --- | --- |
| Sesiones y esperas | `pg_stat_activity` completa (varias veces, con segundos de diferencia) | `V$SESSION` completa; ASH (si hay licencia) |
| Bloqueos | `pg_locks` + `pg_blocking_pids` | `V$LOCK`, `BLOCKING_SESSION` |
| Sentencias | Instantánea de `pg_stat_statements` | `V$SQLSTATS`; instantánea manual de AWR/Statspack |
| Registro | Fragmento del registro del servidor | Registro de alertas, trazas referenciadas |
| SO | `top -b -n1`, `vmstat 1 10`, `iostat -x 1 10`, `free -m`, `dmesg -T \| tail` | Igual |
| Memoria de una sesión | `pg_log_backend_memory_contexts(pid)` | `V$PROCESS_MEMORY` |
| Sistema colgado | `pstack`/`gdb` de procesos (con cuidado) | `oradebug hanganalyze`, `systemstate` (bajo indicación de Soporte) |

Tener el kit preparado como *script* para cada motor ahorra minutos críticos.

---

## 5. Conceptos técnicos importantes

### 5.1. Errores de diagnóstico habituales

| Error | Consecuencia | Alternativa |
| --- | --- | --- |
| Actuar sin delimitar | Se resuelve otro problema | Hechos primero |
| Confirmar solo la hipótesis favorita | Causa real ignorada | Buscar datos que la refuten |
| Mirar proporciones (*hit ratios*) en lugar de tiempo | Diagnósticos erróneos | Tiempo y esperas |
| Promedios de intervalos largos | Picos invisibles | Intervalos cortos, muestreo |
| Correlación tomada como causa | Acciones inútiles | Mecanismo explicable |
| Reiniciar como primera respuesta | Pérdida de evidencias; recurrencia | Capturar y diagnosticar |
| Cambiar varias cosas a la vez | No se sabe qué funcionó | Un cambio cada vez |
| Ignorar "qué cambió" | Causa evidente pasada por alto | Revisar cambios recientes |
| Culpar a la base sin medir | Tiempo perdido | Comprobar si el tiempo está en la base |
| No documentar | El problema se repite | Informe de incidente |

### 5.2. Fuentes de diagnóstico por motor (resumen)

| Necesidad | PostgreSQL | Oracle |
| --- | --- | --- |
| Estado actual | `pg_stat_activity`, `pg_locks` | `V$SESSION`, `V$LOCK` |
| Historial de actividad | Muestreo propio, pgwatch, `pg_wait_sampling` | ASH, AWR (licencia), Statspack |
| Sentencias | `pg_stat_statements`, `auto_explain` | `V$SQLSTATS`, `DBMS_XPLAN`, SQL Monitor (licencia) |
| Eventos | Registro del servidor | Registro de alertas, trazas, incidentes |
| Planes | `EXPLAIN (ANALYZE, BUFFERS)` ([S13D3](S13D3_PLANES_EJECUCION.md)) | `DBMS_XPLAN.DISPLAY_CURSOR` |
| Trazas detalladas | `log_statement`, `auto_explain` | Traza 10046 + `tkprof` |

---

## 6. Ejemplos ilustrativos

### 6.1. Delimitación de un incidente

```text
Síntoma:      "La aplicación de pedidos va lenta"
Hechos:       desde las 10:12 (alertas de latencia de la aplicación); solo la pantalla de alta de pedidos;
              el resto de funciones normal; ningún despliegue hoy; carga nocturna terminó a las 09:55 (más tarde de lo habitual)
Primera medida: sesiones activas 40 (normal 6); 70 % esperando bloqueos de fila
Hipótesis:    una transacción de la carga nocturna o un proceso posterior mantiene bloqueos sobre filas de existencias
Verificación: la cabeza de la cadena es una sesión del módulo CARGA_NOCTURNA, idle in transaction desde las 09:55
Mitigación:   terminar la sesión (tras registrar sus datos) ──► bloqueos liberados a las 10:31
Resolución:   el proceso de carga no confirmaba en una rama de error; corregido y añadido idle_in_transaction_session_timeout
```

### 6.2. Captura rápida en PostgreSQL

```bash
#!/bin/bash
# /opt/dba/bin/captura_pg.sh — evidencias en 1 minuto
D=/var/tmp/captura_$(date +%Y%m%d_%H%M%S); mkdir -p "$D"
for i in 1 2 3; do
  psql -XAt -d erp -c "COPY (SELECT now(), * FROM pg_stat_activity) TO STDOUT WITH CSV HEADER" > "$D/activity_$i.csv"
  psql -XAt -d erp -c "COPY (SELECT pid, pg_blocking_pids(pid), wait_event_type, wait_event, state, query
                             FROM pg_stat_activity WHERE cardinality(pg_blocking_pids(pid)) > 0) TO STDOUT WITH CSV" > "$D/bloqueos_$i.csv"
  sleep 5
done
psql -XAt -d erp -c "COPY (SELECT * FROM pg_stat_statements) TO STDOUT WITH CSV HEADER" > "$D/statements.csv"
top -b -n1 > "$D/top.txt"; vmstat 1 10 > "$D/vmstat.txt"; iostat -x 1 10 > "$D/iostat.txt"
tail -n 2000 /var/log/postgresql/postgresql-$(date +%F).log > "$D/servidor.log" 2>/dev/null
echo "Evidencias en $D"
```

### 6.3. Captura rápida en Oracle

```sql
-- captura_ora.sql (SQL*Plus, como usuario con SELECT_CATALOG_ROLE)
SET MARKUP CSV ON
SPOOL /var/tmp/captura_sesiones.csv
SELECT SYSTIMESTAMP, sid, serial#, username, status, sql_id, event, wait_class, state,
       seconds_in_wait, blocking_session, final_blocking_session, module, action, machine, program
FROM   v$session WHERE type = 'USER';
SPOOL OFF
SPOOL /var/tmp/captura_sql.csv
SELECT sql_id, executions, elapsed_time, cpu_time, buffer_gets, disk_reads FROM v$sqlstats
ORDER BY elapsed_time DESC FETCH FIRST 50 ROWS ONLY;
SPOOL OFF
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;     -- solo con licencia del Diagnostics Pack (o Statspack: EXEC statspack.snap)
```

### 6.4. ¿Está el tiempo en la base?

| Medida | Valor | Conclusión |
| --- | --- | --- |
| Latencia de la operación en la aplicación | 4 s | — |
| Tiempo en la base por operación (suma de las sentencias de la operación en `pg_stat_statements`/`V$SQLSTATS`) | 0,3 s en 120 llamadas | El 92 % del tiempo está fuera de la base: probable patrón N+1 o latencia de red × 120 llamadas |

### 6.5. Plantilla de informe de incidente

```text
Título / severidad / fechas de inicio, detección, mitigación y resolución
Impacto: usuarios y funciones afectados, duración
Cronología: eventos con hora (fuentes: alertas, registros, acciones)
Causa raíz: mecanismo técnico y por qué no se detectó/previno
Acciones de mitigación: qué se hizo y su efecto
Acciones correctivas y preventivas: con responsable y fecha
Lecciones: monitoreo, procedimientos, diseño
```

---

## 7. Enfoque profesional DBA

- **Seguir un método**: delimitar, medir, formular y verificar hipótesis, mitigar, resolver, confirmar y documentar.
- **Recorrer las capas** y comprobar primero si el tiempo está en la base.
- **Analizar por tiempo** (DB time, sesiones activas, esperas), no por proporciones.
- **Usar árboles de decisión** para los síntomas frecuentes, adaptados a cada motor.
- **Capturar evidencias antes de mitigar**, con *scripts* preparados.
- **Separar mitigación y resolución**, y no dar un incidente por cerrado sin causa raíz y acciones preventivas.
- **Revisar siempre qué cambió**.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Sin historial de actividad (sin ASH ni muestreo) | Imposible analizar incidentes pasados | Muestreo propio o herramientas |
| Sin registro de cambios | "Qué cambió" sin respuesta | Gestión de cambios |
| Herramientas de diagnóstico preparadas durante el incidente | Minutos perdidos | Kit preparado y probado |
| Usar vistas con licencia durante una urgencia | Incumplimiento | Conocer las alternativas |
| Reinicio sin captura | Recurrencia sin explicación | Captura mínima |
| Diagnóstico solo desde la base | Causas de red o aplicación ignoradas | Enfoque por capas |
| Informe de incidente sin acciones preventivas | El problema se repite | Acciones con responsable y fecha |

---

## 9. Resumen conceptual

- El diagnóstico en producción sigue un **método**: **delimitar** con hechos, **medir**, formular y **verificar** hipótesis, **mitigar**, **resolver** la causa, **confirmar** y **documentar**.
- Los problemas se clasifican en **disponibilidad**, **rendimiento**, **errores**, **recursos**, **datos** y **replicación**, y se analizan **por capas** (aplicación, red, *pool*, sesiones, motor, SO, almacenamiento).
- El rendimiento se analiza **por tiempo**: DB time y AAS en Oracle; sesiones activas muestreadas y tiempo de las sentencias en PostgreSQL; las esperas indican en qué se gasta.
- Los **árboles de decisión** guían los síntomas frecuentes (lentitud, conexión, arranque, espacio) con las herramientas de cada motor.
- **Mitigar no es resolver**: antes de mitigar se capturan las evidencias con un **kit** preparado.
- Los errores habituales (actuar sin datos, proporciones, promedios largos, reinicios, varios cambios a la vez, no revisar cambios) se evitan con disciplina y documentación.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Monitoring Database Activity](https://www.postgresql.org/docs/17/monitoring.html)
- [PostgreSQL 17 — Using EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)
- [Oracle Database 19c — Performance Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Administrator's Guide: Diagnosing and Resolving Problems](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Database 19c — SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)

# El registro de alertas (*alert log*)

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** la estructura del ADR (`DIAGNOSTIC_DEST`, directorios `alert`, `trace`, `incident`) y la utilidad `adrci` se presentaron en [S18D4](S18D4_ARCHIVOS_FISICOS.md) (sección 2.4). Este documento estudia el **registro de alertas** como herramienta central de la administración de Oracle: su **ubicación** y sus dos **formatos** (XML y texto); su **contenido** (arranques y paradas con los parámetros no por defecto, cambios de configuración, operaciones administrativas, cambios de grupo de *redo*, archivado, problemas de espacio, errores internos, incidentes, eventos de Data Guard y de ASM); la **estructura** de los mensajes y su relación con las **trazas** y los **incidentes**; las formas de **consultarlo** (`tail`, `adrci`, `V$DIAG_ALERT_EXT`); su **monitoreo** (qué mensajes deben generar alertas, herramientas, integración con plataformas centralizadas); su **mantenimiento** (rotación, purga, retención); otros registros relacionados (del *listener*, de Data Guard, de ASM y Clusterware); y su **uso en el diagnóstico** de incidentes. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El **registro de alertas** (*alert log*) es el **diario** de una instancia de Oracle: un registro cronológico de los eventos importantes y de los errores que afectan a la instancia en su conjunto. Es lo **primero** que consulta un DBA de Oracle ante cualquier problema:

- La instancia no arranca: el registro de alertas indica en qué fase se detuvo y por qué.
- La base se detuvo inesperadamente: el registro indica qué proceso la terminó y con qué error.
- Las sesiones se quedan esperando: el registro muestra `Checkpoint not complete`, errores del archivador o un destino de archivo lleno.
- Aparecen errores internos (`ORA-00600`): el registro indica el incidente y su archivo de traza.
- Alguien cambió un parámetro o ejecutó una operación administrativa: queda registrado con su hora.

A diferencia de PostgreSQL, donde el registro del servidor mezcla eventos operativos y, si se configura, sentencias y conexiones ([S15D4](S15D4_LOGS.md)), el registro de alertas de Oracle se centra en los **eventos de la instancia**; el detalle de cada proceso va a las **trazas** y el de cada error grave, a los **incidentes**.

El DBA debe saber localizarlo, leerlo, vigilarlo de forma automatizada y mantenerlo.

---

## 2. Fundamentos y conceptos

### 2.1. Ubicación y formatos

| Formato | Ubicación | Uso |
| --- | --- | --- |
| **XML** (`log.xml`) | `$DIAGNOSTIC_DEST/diag/rdbms/<db_unique_name>/<instancia>/alert/` | Formato estructurado que usan `adrci`, Enterprise Manager y las vistas; se rota en archivos `log_N.xml` |
| **Texto** (`alert_<SID>.log`) | `$DIAGNOSTIC_DEST/diag/rdbms/<db_unique_name>/<instancia>/trace/` | Formato legible tradicional, el que se consulta con `tail` |

```sql
SELECT value FROM v$diag_info WHERE name = 'Diag Trace';   -- directorio donde está alert_<SID>.log
SELECT value FROM v$diag_info WHERE name = 'Diag Alert';   -- directorio de log.xml
```

En una **CDB** hay un único registro de alertas para la instancia: los mensajes relativos a una PDB indican su nombre o su `CON_ID`. En **RAC**, cada instancia tiene su propio registro.

### 2.2. Formato de los mensajes

Desde 12.2, cada entrada del registro de texto comienza con una **marca de tiempo** en formato ISO 8601 con zona horaria y microsegundos:

```text
2026-12-11T06:02:14.118341-05:00
Starting ORACLE instance (normal) (OS id: 2195)
```

Muchas entradas incluyen el **proceso** que las genera, el **contenedor** (en CDB) y, en el caso de errores, la referencia al **archivo de traza** o al **incidente** con el detalle:

```text
2026-12-11T14:22:03.118341-05:00
ERPPDB(3):Errors in file /u01/app/oracle/diag/rdbms/erp/ERP/trace/ERP_ora_41822.trc  (incident=48211) (PDBNAME=ERPPDB):
ORA-00600: internal error code, arguments: [kdsgrp1], [], [], [], [], [], [], [], [], [], [], []
Incident details in: /u01/app/oracle/diag/rdbms/erp/ERP/incident/incdir_48211/ERP_ora_41822_i48211.trc
```

### 2.3. Contenido del registro de alertas

| Categoría | Ejemplos de mensajes |
| --- | --- |
| **Arranque** | Versión, sistema operativo, memoria, uso de páginas enormes, **lista de parámetros no por defecto**, procesos iniciados, fases (`ALTER DATABASE MOUNT`, `OPEN`), recuperación de la instancia |
| **Parada** | Modo de parada, sesiones y transacciones pendientes, cierre de PDB, `Instance shutdown complete` |
| **Cambios de configuración** | Cada `ALTER SYSTEM SET` con su valor y alcance |
| **Operaciones administrativas** | `ALTER DATABASE`, `CREATE`/`DROP TABLESPACE`, añadir archivos de datos, cambios de modo de archivado, operaciones de PDB (`CREATE`, `OPEN`, `CLOSE`, `UNPLUG`), `ALTER SYSTEM KILL SESSION` |
| ***Redo* y archivado** | Cada **cambio de grupo** (*log switch*) con su secuencia; `Thread 1 cannot allocate new log ... Checkpoint not complete`; errores del archivador (`ORA-19809`, `ORA-19804` por FRA llena; `ORA-16038`) |
| **Espacio** | `ORA-1653: unable to extend table`, `ORA-1654` (índice), `ORA-1652` (temporal), alertas de umbral de tablespaces (si se configuran) |
| **Errores críticos e internos** | **`ORA-00600`** (error interno), **`ORA-07445`** (excepción del sistema operativo en un proceso), `ORA-04031` (memoria compartida), `ORA-01555` (*snapshot too old*, con la sentencia), errores de E/S, corrupción de bloques (`ORA-01578`) |
| **Procesos** | Muerte de procesos de fondo (`terminating the instance`), procesos que no responden, `ORA-00020` |
| **Deadlocks** | `ORA-00060: Deadlock detected. More info in file ...` ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **Data Guard** | Transporte y aplicación de *redo*, huecos, conmutaciones |
| **Seguridad** | Algunos eventos (por ejemplo, intentos de conexión administrativa fallidos según la configuración) |

### 2.4. Trazas e incidentes

| Elemento | Contenido | Relación con el registro de alertas |
| --- | --- | --- |
| **Archivo de traza** (`<SID>_<proceso>_<pid>.trc`) | Detalle de lo que hizo o le ocurrió a un proceso (volcados, pilas de llamadas, estado) | El registro de alertas lo **referencia** (`Errors in file ...`) |
| **Incidente** | Ocurrencia de un **error crítico** (`ORA-00600`, `ORA-07445`, `ORA-04031`, ciertos errores de corrupción): Oracle guarda automáticamente toda la información de diagnóstico en `incident/incdir_N/` | El registro de alertas indica el número de incidente |
| **Problema** | Conjunto de incidentes con la misma **clave de problema** (por ejemplo, `ORA 600 [kdsgrp1]`) | Se agrupan para no repetir volcados |
| **Paquete de incidentes** (IPS) | Archivo ZIP con la información de un problema, generado con `adrci` para enviarlo a Oracle Support | — |

---

## 3. Arquitectura y componentes

### 3.1. Formas de consultar el registro

| Herramienta | Uso |
| --- | --- |
| `tail -f alert_<SID>.log` / `less` | Seguimiento en tiempo real y lectura directa |
| **`adrci`** | `show alert` (con filtros), `show alert -tail 100 -f`, `show alert -p "message_text like '%ORA-%'"`, `show incident`, `show problem`, `ips pack` |
| **`V$DIAG_ALERT_EXT`** (y `X$DBGALERTEXT`) | Consultar el registro con **SQL**: filtrar por fecha, texto, nivel, contenedor; útil para *scripts* de monitoreo y para acceder sin entrar al servidor |
| Enterprise Manager | Métricas y alertas basadas en el registro (con licencia según la funcionalidad) |
| Plataformas de registros | Agentes que leen el archivo de texto o el XML y lo envían a sistemas centralizados |

Columnas útiles de `V$DIAG_ALERT_EXT`: `ORIGINATING_TIMESTAMP`, `MESSAGE_TEXT`, `MESSAGE_LEVEL` (1 = crítico, 2 = grave, 8 = importante, 16 = normal), `MESSAGE_TYPE` (1 = desconocido, 2 = incidente, 3 = error, 4 = advertencia, 5 = notificación, 6 = traza), `PROBLEM_KEY`, `CON_ID`, `COMPONENT_ID`, `HOST_ID`.

### 3.2. Registros relacionados

| Registro | Ubicación | Contenido |
| --- | --- | --- |
| Registro del ***listener*** | `diag/tnslsnr/<host>/<listener>/alert/log.xml` y `trace/<listener>.log` | Conexiones recibidas, registros de servicios, errores de red (`TNS-12541`, `TNS-12514`...) |
| Registro del ***broker* de Data Guard** (`drc<SID>.log`) | `trace/` | Operaciones y estado de la configuración de Data Guard |
| Registro de alertas de **ASM** | `diag/asm/+asm/+ASM/trace/alert_+ASM.log` | Grupos de discos, rebalanceos, fallos de discos |
| Registros de **Clusterware** | `diag/crs/...` | Recursos, nodos, votación |
| Auditoría del SO (`adump`) | `AUDIT_FILE_DEST` | Conexiones administrativas ([S18D4](S18D4_ARCHIVOS_FISICOS.md), sección 2.5) |

### 3.3. Retención y mantenimiento

| Aspecto | Gestión |
| --- | --- |
| Archivo de texto | Crece indefinidamente; se rota **moviéndolo o renombrándolo** (Oracle crea uno nuevo en la siguiente escritura), por ejemplo con `logrotate` y la opción `copytruncate` o renombrando y comprimiendo |
| XML | Oracle lo rota automáticamente en archivos de tamaño acotado |
| Trazas e incidentes | **Políticas de purga** del ADR: `SHORTP_POLICY` (por defecto 720 horas = 30 días; trazas, volcados) y `LONGP_POLICY` (por defecto 8 760 horas = 365 días; incidentes, registro de alertas); purga automática por MMON y manual con `adrci purge` |
| Tamaño del ADR | Vigilar el sistema de archivos de `DIAGNOSTIC_DEST`: volcados de incidentes repetidos pueden ocupar mucho espacio |

---

## 4. Funcionamiento interno

### 4.1. Un arranque en el registro de alertas

```text
2026-12-11T06:02:14.118341-05:00
Starting ORACLE instance (normal) (OS id: 2195)
...
Supported system pagesize(s):
  PAGESIZE  AVAILABLE_PAGES  EXPECTED_PAGES  ALLOCATED_PAGES  ERROR(s)
     2048K            82000           81921           81921        NONE
...
System parameters with non-default values:
  processes                = 2000
  sga_target               = 150G
  control_files            = "/u02/oradata/ERP/control01.ctl"
  control_files            = "/u03/fra/ERP/control02.ctl"
  db_block_size            = 8192
  compatible               = "19.0.0"
  db_recovery_file_dest    = "/u03/fra"
  open_cursors             = 800
  pga_aggregate_target     = 40G
  ...
Starting background process PMON
...
2026-12-11T06:02:21.402211-05:00
ALTER DATABASE   MOUNT
...
Successful mount of redo thread 1, with mount id 2948576120
Completed: ALTER DATABASE   MOUNT
ALTER DATABASE OPEN
...
Opening pdb ERPPDB (3) with no Resource Manager plan active
ERPPDB(3):Completed: ALTER PLUGGABLE DATABASE ERPPDB OPEN
Completed: ALTER DATABASE OPEN
```

La lista de **parámetros no por defecto** de cada arranque permite reconstruir un PFILE si se pierde el SPFILE sin copias ([S19D3](S19D3_SPFILE_PFILE.md), sección 3.3).

### 4.2. Patrones típicos y su significado

| Mensaje | Significado | Acción |
| --- | --- | --- |
| `Thread 1 cannot allocate new log, sequence N` + `Checkpoint not complete` | El grupo siguiente aún no puede reutilizarse porque su *checkpoint* no ha terminado | Más grupos de *redo*, grupos mayores, DBWn más eficaz (Semana 20) |
| `Thread 1 cannot allocate new log` + `All online logs needed archiving` | El archivador no ha terminado de archivar | Destino de archivo lento o lleno |
| `ORA-19809: limit exceeded for recovery files` / `ORA-19815: WARNING: db_recovery_file_dest_size ... is X% used` | FRA llena o casi llena | Liberar espacio (copias, eliminar archivados ya copiados) o ampliarla |
| `ORA-1653: unable to extend table X by N in tablespace Y` | Tablespace sin espacio | Ampliar archivos de datos o añadir otros |
| `ORA-01555 caused by SQL statement below (SQL ID: ..., Query Duration=N sec, SCN: ...)` | *Snapshot too old* | Retención del *undo* o consultas largas ([S11D3](S11D3_MVCC.md)) |
| `ORA-00060: Deadlock detected` | Deadlock, con traza | Analizar el gráfico de la traza ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| `ORA-00600` / `ORA-07445` con incidente | Error interno | Buscar en My Oracle Support por los argumentos; empaquetar el incidente; abrir una solicitud de servicio |
| `ORA-04031` | Memoria compartida agotada | [S18D2](S18D2_SGA_PGA.md), sección 2.5 |
| `ORA-01578: ORACLE data block corrupted` | Bloque corrupto | Identificar el objeto; recuperación de bloques con RMAN |
| `... terminating the instance due to ORA error ...` | Caída de la instancia por un proceso crítico | Analizar el error y la traza del proceso |
| `WARNING: too many parse errors` (19c+) | Muchas sentencias con errores de análisis | Revisar las aplicaciones |
| `Resize operation completed for file#` / `Completed: ALTER TABLESPACE ... ADD DATAFILE` | Operaciones de almacenamiento | Registro de cambios |

---

## 5. Conceptos técnicos importantes

### 5.1. Qué vigilar automáticamente

| Prioridad | Patrón | Motivo |
| --- | --- | --- |
| Crítica | `ORA-00600`, `ORA-07445`, `ORA-00603`, `terminating the instance`, `ORA-01578` (corrupción), `ORA-00353`/`ORA-00312` (*redo*), errores de E/S (`ORA-27072`, `ORA-27063`) | Errores internos, caídas, corrupción, almacenamiento |
| Alta | `ORA-04031`, `ORA-19809`/`ORA-19815` (FRA), `ORA-1653`/`ORA-1654`/`ORA-1652`, `ORA-00020`, `Checkpoint not complete` frecuente, errores del archivador, errores de Data Guard | Recursos agotados, riesgo de detención |
| Media | `ORA-01555`, `ORA-00060`, `WARNING` diversos | Problemas de aplicación o de configuración |
| Información | Arranques, paradas, `ALTER SYSTEM`, operaciones de PDB | Auditoría de cambios |

El monitoreo debe tener en cuenta las **repeticiones** (un error que se repite cientos de veces) y evitar el ruido (mensajes normales como los cambios de grupo de *redo*), pero también la **ausencia** de mensajes esperados (por ejemplo, la falta de cambios de grupo durante horas en una base activa puede indicar un problema).

### 5.2. Uso en el diagnóstico de incidentes

| Paso | Uso del registro de alertas |
| --- | --- |
| 1. Delimitar el momento | Buscar los mensajes alrededor de la hora del incidente |
| 2. Identificar la causa inmediata | Primer error de la secuencia (los posteriores suelen ser consecuencias) |
| 3. Seguir las referencias | Archivos de traza e incidentes indicados |
| 4. Correlacionar | Con el registro del *listener*, el de ASM, los registros del sistema operativo (`journalctl`, `dmesg`: errores de disco, OOM) y las métricas |
| 5. Reconstruir los cambios previos | `ALTER SYSTEM`, operaciones administrativas, arranques recientes |
| 6. Documentar | Extractos del registro en el informe del incidente |

### 5.3. Registro de alertas de Oracle frente al registro de PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Contenido | Eventos de la instancia; el detalle va a trazas e incidentes | Eventos, errores y, según la configuración, sentencias, conexiones, *checkpoints*, autovacuum ([S15D4](S15D4_LOGS.md)) |
| Formatos | XML + texto | `stderr`, CSV, JSON, `syslog` |
| Configuración de qué se registra | Fija (con algunos parámetros de diagnóstico) | Muy configurable (`log_*`) |
| Consulta con SQL | `V$DIAG_ALERT_EXT` | `pg_read_file` (con privilegios) o herramientas externas |
| Errores internos | Incidentes con paquetes para Soporte | Mensajes `PANIC`/`FATAL` y volcados del SO |
| Parámetros al arrancar | Lista de parámetros no por defecto | No se listan por defecto |

---

## 6. Ejemplos ilustrativos

### 6.1. Seguir el registro en tiempo real

```bash
cd $(sqlplus -S / as sysdba <<< "SET HEADING OFF FEEDBACK OFF
SELECT value FROM v\$diag_info WHERE name = 'Diag Trace';" | xargs)
tail -f alert_${ORACLE_SID}.log
```

### 6.2. Buscar errores con `adrci`

```bash
adrci exec="set home diag/rdbms/erp/ERP; show alert -p \"message_text like '%ORA-%'\" -term" | tail -40
adrci exec="set home diag/rdbms/erp/ERP; show problem"
adrci exec="set home diag/rdbms/erp/ERP; show incident -mode detail -p \"incident_id=48211\""
```

### 6.3. Consultar el registro con SQL

```sql
-- Errores de las últimas 24 horas
SELECT originating_timestamp, con_id, message_level, SUBSTR(message_text, 1, 150) AS mensaje
FROM   v$diag_alert_ext
WHERE  originating_timestamp > SYSTIMESTAMP - INTERVAL '1' DAY
AND    (message_text LIKE '%ORA-%' OR message_level <= 2)
ORDER  BY originating_timestamp;

-- Frecuencia de "Checkpoint not complete" por hora
SELECT TRUNC(CAST(originating_timestamp AS DATE), 'HH24') AS hora, COUNT(*) AS veces
FROM   v$diag_alert_ext
WHERE  message_text LIKE '%Checkpoint not complete%'
AND    originating_timestamp > SYSTIMESTAMP - INTERVAL '7' DAY
GROUP  BY TRUNC(CAST(originating_timestamp AS DATE), 'HH24')
ORDER  BY 1;
```

`V$DIAG_ALERT_EXT` lee el XML del ADR: consultas sobre periodos largos pueden ser lentas; conviene filtrar por fecha.

### 6.4. *Script* de monitoreo de errores nuevos

```bash
#!/bin/bash
# Envía al sistema de alertas las líneas ORA- aparecidas desde la última ejecución
ALERT=/u01/app/oracle/diag/rdbms/erp/ERP/trace/alert_ERP.log
STATE=/var/lib/oracle-monitor/alert_ERP.offset
last=$(cat "$STATE" 2>/dev/null || echo 0)
size=$(stat -c %s "$ALERT")
[ "$size" -lt "$last" ] && last=0                     # el archivo se rotó
tail -c +$((last + 1)) "$ALERT" \
  | grep -E 'ORA-(00600|07445|04031|01578|00353|00312|19809|1653|1654|00020)|terminating the instance' \
  | while read -r linea; do enviar_alerta "ERP" "$linea"; done      # función de integración propia
echo "$size" > "$STATE"
```

Esquema ilustrativo: en organizaciones con plataformas de monitoreo (Enterprise Manager, Zabbix, Prometheus con exportadores, agentes de registros), se usan sus integraciones con el registro de alertas.

### 6.5. Empaquetar un incidente para Oracle Support

```bash
adrci
adrci> set home diag/rdbms/erp/ERP
adrci> show problem
#   PROBLEM_ID  PROBLEM_KEY                     LAST_INCIDENT  LASTINC_TIME
#   12          ORA 600 [kdsgrp1]               48211          2026-12-11 14:22:03
adrci> ips pack problem 12 in /tmp
#   Generated package 1 in file /tmp/ORA600kds_20261211143012_COM_1.zip, mode complete
```

### 6.6. Rotación del archivo de texto

```text
# /etc/logrotate.d/oracle-alert
/u01/app/oracle/diag/rdbms/*/*/trace/alert_*.log {
    weekly
    rotate 12
    compress
    dateext
    copytruncate
    missingok
    notifempty
    su oracle oinstall
}
```

### 6.7. Políticas de retención del ADR

```bash
adrci exec="set home diag/rdbms/erp/ERP; show control"
#   SHORTP_POLICY: 720    LONGP_POLICY: 8760  ...
adrci exec="set home diag/rdbms/erp/ERP; set control (SHORTP_POLICY = 336)"    # 14 días para trazas
adrci exec="set home diag/rdbms/erp/ERP; purge -age 20160 -type incident"      # incidentes de más de 14 días (minutos)
```

### 6.8. Escribir una marca en el registro de alertas

```sql
-- Marcar el inicio y el fin de un mantenimiento (procedimiento interno no documentado oficialmente;
-- usarlo con precaución o sustituirlo por registros propios)
EXEC SYS.DBMS_SYSTEM.KSDWRT(2, 'MANTENIMIENTO CHG-4471: inicio');
```

```text
2026-12-11T22:00:00.000123-05:00
MANTENIMIENTO CHG-4471: inicio
```

Facilita la correlación de los mensajes con las intervenciones.

---

## 7. Enfoque profesional DBA

- **Consultar el registro de alertas** como primer paso ante cualquier incidente, y saber localizarlo (`V$DIAG_INFO`, ADR, `adrci`) en cualquier servidor.
- **Interpretar** los mensajes habituales: arranques y parámetros, cambios de grupo y `Checkpoint not complete`, archivado y FRA, espacio, `ORA-01555`, deadlocks, `ORA-04031`, errores internos e incidentes.
- **Monitorear automáticamente** los patrones críticos y altos, gestionando repeticiones y ruido, y vigilando también la ausencia de mensajes esperados.
- **Seguir las referencias** a trazas e incidentes, y empaquetar los incidentes con `adrci` para Oracle Support.
- **Correlacionar** con los registros del *listener*, de ASM, de Clusterware, de Data Guard y del sistema operativo.
- **Mantener** el registro y el ADR: rotación del archivo de texto, políticas de retención, vigilancia del espacio de `DIAGNOSTIC_DEST`.
- **Usar el registro como auditoría de cambios** (parámetros, operaciones administrativas) y marcar los mantenimientos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| No revisar el registro de alertas | Problemas detectados tarde (FRA llena, espacio, corrupción) | Monitoreo automatizado |
| Monitorear solo `ORA-` sin contexto | Ruido o alertas sin significado | Patrones priorizados |
| Archivo de texto sin rotación | Archivo enorme, difícil de manejar | `logrotate` o rotación manual |
| ADR sin purga | Disco de `DIAGNOSTIC_DEST` lleno | Políticas de retención |
| Ignorar `Checkpoint not complete` | Esperas periódicas de todas las transacciones | Dimensionar el *redo* |
| Ignorar `ORA-00600` aislados | Problemas latentes (corrupción, errores del software) | Investigar y consultar Soporte |
| Borrar trazas de incidentes antes de analizarlos | Pérdida del diagnóstico | Empaquetar primero |
| Consultas sin filtro sobre `V$DIAG_ALERT_EXT` | Lentitud | Filtrar por fecha |
| Confundir el registro de la base con el del *listener* | Diagnósticos de conexión incompletos | Revisar ambos |
| Registro en RAC: revisar una sola instancia | Eventos de otras instancias ignorados | Revisar todas |

---

## 9. Resumen conceptual

- El **registro de alertas** es el diario cronológico de la instancia; está en el **ADR** en dos formatos: **XML** (`alert/log.xml`) y **texto** (`trace/alert_<SID>.log`); hay uno por instancia (compartido por las PDB de una CDB).
- Registra **arranques** (con los **parámetros no por defecto**), **paradas**, **cambios de parámetros**, **operaciones administrativas**, **cambios de grupo de *redo*** y archivado, problemas de **espacio**, **errores críticos** e internos (`ORA-00600`, `ORA-07445`), **deadlocks**, `ORA-01555`, caídas de procesos y eventos de Data Guard.
- Los mensajes llevan marca de tiempo ISO 8601 (12.2+) y, en los errores, referencias a **archivos de traza** e **incidentes**; los incidentes se agrupan en **problemas** y se empaquetan con `adrci ips pack` para Soporte.
- Se consulta con `tail`, con **`adrci`** (`show alert`, `show problem`, `show incident`) y con SQL mediante **`V$DIAG_ALERT_EXT`**.
- Debe **monitorearse automáticamente** con patrones priorizados (errores internos, caídas, corrupción, *redo*, FRA, espacio, memoria, procesos), y **mantenerse** con rotación del texto y políticas de retención del ADR (`SHORTP_POLICY`, `LONGP_POLICY`).
- Se complementa con los registros del ***listener***, de **ASM**, de **Clusterware**, del ***broker*** de Data Guard y del sistema operativo, y es la primera herramienta en el diagnóstico de cualquier incidente.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Diagnosing and Resolving Problems (ADR, registro de alertas, incidentes y problemas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Database 19c — Administrator's Guide: Monitoring the Database: Monitoring Errors with Trace Files and the Alert Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/monitoring-the-database.html)
- [Oracle Database 19c — Utilities: ADRCI: ADR Command Interpreter](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-adr-command-interpreter-adrci.html)
- [Oracle Database 19c — Reference: `V$DIAG_INFO`, `V$DIAG_ALERT_EXT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Error Messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)
- [Oracle Database 19c — Net Services Administrator's Guide: Troubleshooting Oracle Net Services (registros del *listener*)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [My Oracle Support — ORA-600/ORA-7445/ORA-700 Error Look-up Tool (acceso con cuenta de soporte)](https://support.oracle.com/)

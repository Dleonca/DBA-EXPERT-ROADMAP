# Mantenimiento de Oracle: programa y tareas

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las operaciones concretas se estudian por separado: segmentos y recuperación de espacio en [S25D2](S25D2_SEGMENTOS.md); gestión operativa de tablespaces en [S25D3](S25D3_TABLESPACE_MANAGEMENT.md); estadísticas en [S25D4](S25D4_ESTADISTICAS_ORACLE.md); tareas automáticas y trabajos de mantenimiento en [S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md); el registro de alertas en [S19D5](S19D5_ALERT_LOG.md); el parcheo con OPatch y `datapatch` en [S18D1](S18D1_INSTALACION_INSTANCIAS.md). El equivalente para PostgreSQL se estudió en [S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md). Este documento estudia el **mantenimiento de una base Oracle como programa**: qué automatiza Oracle y qué no; la **clasificación** de las tareas; el **parcheo** periódico (RU, `datapatch`, objetos inválidos, inventario); la **purga** de los repositorios internos (AWR, auditoría, historial del Scheduler, ADR, papelera, historial de estadísticas, registros del *listener*); la vigilancia del **espacio** (tablespaces, FRA, ADR, archivados); la **integridad** (RMAN `VALIDATE`, Health Monitor); las **cuentas** y la seguridad; el **calendario**; la **preparación** de intervenciones; y las **comprobaciones de salud** (incluidas herramientas como ORAchk). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Oracle automatiza mucho más que PostgreSQL: no necesita `VACUUM` (el *undo* caduca solo), recopila estadísticas automáticamente en ventanas de mantenimiento, ejecuta asesores, purga AWR y ADR, y gestiona memoria y procesos. Aun así, una base Oracle sin un programa de mantenimiento se degrada:

- Los **parches** trimestrales (RU) se acumulan sin aplicar, con vulnerabilidades y errores ya corregidos.
- `SYSAUX` crece por AWR, la auditoría unificada o el historial de estadísticas.
- La **FRA** se llena de archivados y la base se detiene.
- Tras un parche, quedan **objetos inválidos** o componentes en estado `INVALID`.
- Las contraseñas de cuentas de servicio **caducan** y las aplicaciones dejan de conectarse.
- Las copias no se **validan** y se descubre una corrupción cuando ya no hay copias buenas.
- Las tareas automáticas se ejecutan en ventanas que coinciden con la carga del negocio.

Como en PostgreSQL, el mantenimiento es un **programa**: tareas con frecuencia, responsable, procedimiento, verificación y registro.

---

## 2. Fundamentos y conceptos

### 2.1. Lo que Oracle automatiza (y hay que vigilar)

| Mecanismo automático | Qué hace | Qué vigilar |
| --- | --- | --- |
| **Tareas automáticas de mantenimiento** | Estadísticas del optimizador, asesor de segmentos, asesor de SQL (con Tuning Pack) en las ventanas de mantenimiento | Que se ejecuten y terminen; horarios adecuados ([S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md)) |
| Instantáneas y purga de **AWR** | MMON toma y purga instantáneas | Espacio en `SYSAUX` ([S23D3](S23D3_AWR.md)) |
| Purga del **ADR** | MMON purga trazas e incidentes según `SHORTP_POLICY`/`LONGP_POLICY` | Espacio en `DIAGNOSTIC_DEST` ([S19D5](S19D5_ALERT_LOG.md)) |
| Purga del historial del **Scheduler** | `LOG_HISTORY` | Retención adecuada ([S23D5](S23D5_SCHEDULER.md)) |
| Historial de **estadísticas** | Retención de 31 días por defecto | Espacio en `SYSAUX` |
| Gestión de la **FRA** | Elimina archivos obsoletos según la política de retención de RMAN cuando hace falta espacio | Que la política permita liberar espacio |
| *Undo* | Retención autoajustada | Errores `ORA-01555`/`ORA-30036` ([S20D5](S20D5_UNDO.md)) |

### 2.2. Tareas que requieren al DBA

| Área | Tarea |
| --- | --- |
| **Parcheo** | Aplicar la RU trimestral (o la política de la organización) con OPatch y `datapatch`; revisar el inventario (`opatch lspatches`, `DBA_REGISTRY_SQLPATCH`); recompilar inválidos; limpiar parches antiguos de los *homes* (`opatch util deleteinactivepatches`) |
| **Objetos y componentes** | Revisar objetos inválidos y `DBA_REGISTRY` ([S23D1](S23D1_DICCIONARIO_ORACLE.md)) |
| **Purga de auditoría** | `DBMS_AUDIT_MGMT` tras archivar ([S21D5](S21D5_AUDITORIA.md)) |
| **Papelera** (*recycle bin*) | `PURGE DBA_RECYCLEBIN` periódico o por tablespace ([S25D2](S25D2_SEGMENTOS.md)) |
| **Registros externos** | Rotar el texto del registro de alertas y los registros del *listener* (`listener.log`), que no se purgan solos |
| **Espacio** | Tablespaces, `SYSAUX`, `TEMP`, *undo*, FRA, archivados, ADR, `adump` ([S25D3](S25D3_TABLESPACE_MANAGEMENT.md)) |
| **Copias** | Verificar las copias (`RESTORE ... VALIDATE`), validar la base (`VALIDATE DATABASE`), pruebas de restauración |
| **Integridad** | `V$DATABASE_BLOCK_CORRUPTION`, Health Monitor (`DBMS_HM`) |
| **Estadísticas especiales** | Del diccionario y de objetos fijos tras parches y cambios ([S25D4](S25D4_ESTADISTICAS_ORACLE.md)) |
| **Cuentas** | Contraseñas próximas a caducar, cuentas bloqueadas, inactivas, con contraseña por defecto ([S21D1](S21D1_USUARIOS.md)) |
| **Certificados y *wallets*** | Caducidad de certificados TLS y copias de los almacenes de claves TDE |
| **Rendimiento** | Revisión periódica de AWR/Statspack y ADDM |
| **Configuración** | Deriva de parámetros; inventario comparado entre entornos ([S19D2](S19D2_PARAMETROS.md)) |
| **Ciclo de vida** | Planificación de actualizaciones mayores (19c tiene soporte de larga duración) |

### 2.3. Parcheo como mantenimiento recurrente

| Elemento | Detalle |
| --- | --- |
| **Release Update (RU)** | Parche trimestral acumulativo (enero, abril, julio, octubre) con correcciones de seguridad y errores |
| Monthly Recommended Patches (MRP) | Parches recomendados mensuales sobre las RU recientes (19c) |
| Parcheo **fuera del sitio** | Nuevo *home* parcheado y cambio de las bases al nuevo *home*: menor tiempo de parada y vuelta atrás sencilla ([S18D1](S18D1_INSTALACION_INSTANCIAS.md), sección 6.7) |
| `datapatch` | Aplica los cambios SQL del parche en la base (y en cada PDB) |
| Verificación | `opatch lspatches`, `DBA_REGISTRY_SQLPATCH`, objetos inválidos, `DBA_REGISTRY` |
| Data Guard | Parchear primero la *standby* (*standby-first*), conmutar, parchear el antiguo primario; `datapatch` solo en el primario |
| RAC | Parcheo en rodadura (*rolling*) nodo a nodo |

---

## 3. Arquitectura y componentes

### 3.1. Calendario orientativo

| Frecuencia | Tareas |
| --- | --- |
| **Continua** | Monitoreo: disponibilidad, registro de alertas, espacio, FRA, archivado, Data Guard, sesiones bloqueadas, tareas fallidas |
| **Diaria** | Revisión del registro de alertas; estado de la copia del día; trabajos fallidos del Scheduler; cuentas bloqueadas |
| **Semanal** | Informe AWR/Statspack de la semana; crecimiento de tablespaces y de `SYSAUX`; resultado de las tareas automáticas; purga de papelera; contraseñas próximas a caducar |
| **Mensual** | Validación de copias y de la base con RMAN; revisión de objetos inválidos; asesor de segmentos y recuperación de espacio; purga de auditoría (tras archivar); revisión de privilegios |
| **Trimestral** | RU (tras pruebas en no producción); estadísticas del diccionario y de objetos fijos tras el parche; prueba de restauración; revisión de configuración |
| **Anual** | Planificación de actualizaciones y de capacidad; revisión de licencias (`DBA_FEATURE_USAGE_STATISTICS`) |

### 3.2. Herramientas de comprobación

| Herramienta | Uso |
| --- | --- |
| **ORAchk** (y **EXAchk** en Exadata), incluidos en **AHF** (*Autonomous Health Framework*) | Revisión automática de buenas prácticas, parches recomendados y riesgos conocidos; informe HTML con puntuación |
| **Health Monitor** (`DBMS_HM`) | Comprobaciones del diccionario, de bloques, de *redo*, de *undo*, de archivos (`V$HM_CHECK`, `V$HM_RUN`, `V$HM_FINDING`) |
| RMAN `VALIDATE` | Integridad física y lógica de archivos y copias ([S20D2](S20D2_DATAFILES.md)) |
| `DBA_FEATURE_USAGE_STATISTICS` | Uso de funcionalidades con licencia |
| AWR/Statspack, ADDM | Rendimiento |
| Consultas propias de salud | Indicadores con umbrales (§5.1) |

---

## 4. Funcionamiento interno

### 4.1. Preparación de una intervención

| Paso | Detalle |
| --- | --- |
| 1. Objetivo | Qué y por qué (por ejemplo, aplicar la RU de octubre) |
| 2. Pruebas | En no producción con la misma versión y componentes |
| 3. Estimación | Duración, espacio (*home* nuevo, segmentos reescritos), *redo* generado (archivado, Data Guard) |
| 4. Comprobaciones previas | Copia reciente válida (y del *home* si se parchea en el sitio), espacio, Data Guard sincronizado, sin trabajos críticos en la ventana, inventario de inválidos **antes** (para comparar después) |
| 5. Control del impacto | Operaciones en línea (`ONLINE`, `SHRINK`, `MOVE ONLINE`, redefinición); `DDL_LOCK_TIMEOUT`; Resource Manager |
| 6. Ejecución | Con registro (*spool*), marca en el registro de alertas ([S19D5](S19D5_ALERT_LOG.md), sección 6.8) |
| 7. Verificación | Inválidos comparados con los de antes, componentes `VALID`, parches registrados, servicios y aplicaciones funcionando, Data Guard al día |
| 8. Registro | Intervención documentada con su número de cambio |

### 4.2. Por qué comparar los objetos inválidos antes y después

Siempre hay algún objeto inválido en una base real (código de aplicación obsoleto, objetos de componentes no usados). Lo importante es detectar los objetos que **pasan a inválidos por la intervención**. Guardar la lista antes (`CREATE TABLE ... AS SELECT` desde `DBA_OBJECTS`) y compararla después de `utlrp.sql` evita tanto las falsas alarmas como pasar por alto los nuevos.

---

## 5. Conceptos técnicos importantes

### 5.1. Comprobación de salud

| Indicador | Fuente | Umbral orientativo |
| --- | --- | --- |
| Errores recientes en el registro de alertas | `V$DIAG_ALERT_EXT` | Ninguno crítico |
| Ocupación de tablespaces respecto al máximo | `DBA_TABLESPACE_USAGE_METRICS` | 85 % / 95 % |
| FRA | `V$RECOVERY_AREA_USAGE`, `V$RECOVERY_FILE_DEST` | < 80 % reclamable incluido |
| Última copia correcta | `V$RMAN_BACKUP_JOB_DETAILS` | Según la política |
| Objetos inválidos nuevos | `DBA_OBJECTS` | Ninguno |
| Componentes | `DBA_REGISTRY` | Todos `VALID` |
| Última RU aplicada | `DBA_REGISTRY_SQLPATCH` | Dentro de la política (por ejemplo, ≤ 2 trimestres) |
| Cuentas que caducan en 14 días | `DBA_USERS.EXPIRY_DATE` | Ninguna de servicio |
| Trabajos fallidos | `DBA_SCHEDULER_JOB_RUN_DETAILS` | Ninguno sin revisar |
| Tareas automáticas | `DBA_AUTOTASK_JOB_HISTORY` | Terminadas en su ventana |
| Bloques corruptos | `V$DATABASE_BLOCK_CORRUPTION` | Ninguno |
| Límites de recursos | `V$RESOURCE_LIMIT` | < 80 % de `PROCESSES`/`SESSIONS` |
| Data Guard | `V$DATAGUARD_STATS` (*transport lag*, *apply lag*) | Según el objetivo |

### 5.2. Mantenimiento de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md)) |
| --- | --- | --- |
| Limpieza de versiones | No necesaria | `VACUUM` imprescindible |
| Estadísticas | Tarea automática en ventanas | Autoanalyze por umbral |
| Parches | RU trimestrales + `datapatch` + inválidos | Versiones menores (binarios) |
| Repositorios internos que purgar | AWR, auditoría, Scheduler, ADR, papelera, historial de estadísticas | `cron.job_run_details`, registros |
| Riesgo de identificadores | No | XID/MultiXact |
| Herramientas de revisión | ORAchk, Health Monitor, ADDM | `amcheck`, consultas propias |
| Licencias | Revisar el uso de funcionalidades | No aplica |

---

## 6. Ejemplos ilustrativos

### 6.1. Inventario de parches y componentes

```bash
$ORACLE_HOME/OPatch/opatch lspatches
```

```sql
SELECT patch_id, action, status, TO_CHAR(action_time, 'YYYY-MM-DD') AS fecha, description
FROM   dba_registry_sqlpatch ORDER BY action_time DESC FETCH FIRST 5 ROWS ONLY;

SELECT comp_id, version_full, status FROM dba_registry WHERE status <> 'VALID';
```

### 6.2. Inválidos antes y después de una intervención

```sql
CREATE TABLE dba_admin.invalidos_antes_chg5301 AS
SELECT owner, object_type, object_name FROM dba_objects WHERE status = 'INVALID';

-- ... intervención y @?/rdbms/admin/utlrp.sql ...

SELECT owner, object_type, object_name FROM dba_objects WHERE status = 'INVALID'
MINUS
SELECT owner, object_type, object_name FROM dba_admin.invalidos_antes_chg5301;
```

### 6.3. Uso de la FRA

```sql
SELECT file_type, percent_space_used, percent_space_reclaimable, number_of_files
FROM   v$recovery_area_usage WHERE percent_space_used > 0;

SELECT name, ROUND(space_limit / 1024 / 1024 / 1024) AS limite_gb,
       ROUND(space_used / 1024 / 1024 / 1024) AS usado_gb,
       ROUND(space_reclaimable / 1024 / 1024 / 1024) AS reclamable_gb
FROM   v$recovery_file_dest;
```

### 6.4. Validación con RMAN

```text
RMAN> VALIDATE CHECK LOGICAL DATABASE;
RMAN> RESTORE DATABASE VALIDATE;            -- comprueba que las copias necesarias existen y son legibles
RMAN> RESTORE ARCHIVELOG ALL VALIDATE;
```

### 6.5. Health Monitor

```sql
BEGIN
  DBMS_HM.RUN_CHECK(check_name => 'Dictionary Integrity Check', run_name => 'HM_DICT_202612');
END;
/
SELECT DBMS_HM.GET_RUN_REPORT('HM_DICT_202612') FROM dual;
```

### 6.6. Cuentas de servicio que caducan pronto

```sql
SELECT username, profile, account_status, expiry_date
FROM   dba_users
WHERE  oracle_maintained = 'N' AND expiry_date < SYSDATE + 14
ORDER  BY expiry_date;
```

### 6.7. Rotación del registro del *listener*

```bash
# El registro de texto del listener crece sin límite; rotarlo (logrotate con copytruncate)
lsnrctl show log_file
# o desactivar temporalmente, mover y reactivar:
lsnrctl set log_status off; mv listener.log listener_20261211.log; lsnrctl set log_status on
```

### 6.8. ORAchk

```bash
# Con AHF instalado
orachk -profile dba -showpass
# Genera un informe HTML con comprobaciones superadas y fallidas y recomendaciones
```

---

## 7. Enfoque profesional DBA

- **Diseñar el programa de mantenimiento**: inventario, calendario, procedimientos, automatización con el Scheduler, ventanas, registro e indicadores.
- **Parchear con regularidad** (RU), preferiblemente fuera del sitio y *standby-first*, con `datapatch` y verificación de inválidos y componentes.
- **Purgar los repositorios internos** y rotar los registros que Oracle no purga.
- **Vigilar el espacio** de tablespaces, `SYSAUX`, FRA, ADR y archivados.
- **Validar** copias y base con RMAN, y usar Health Monitor y ORAchk.
- **Gestionar cuentas y certificados** antes de que caduquen.
- **Revisar las tareas automáticas** y sus ventanas.
- **Preparar, verificar y documentar** cada intervención.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| RU sin aplicar durante años | Vulnerabilidades y errores conocidos | Ciclo trimestral o semestral |
| Olvidar `datapatch` | Binarios y diccionario incoherentes | Verificar `DBA_REGISTRY_SQLPATCH` |
| No comparar inválidos | Falsas alarmas o problemas ocultos | Lista previa |
| `SYSAUX` sin vigilancia | Llenado por AWR o auditoría | Retenciones y purgas |
| FRA llena | Base detenida (archivado) | Vigilancia y política de retención |
| `listener.log` sin rotar | Archivos de GB que llenan el disco | Rotación |
| Copias sin validar | Restauraciones fallidas | `RESTORE ... VALIDATE` y pruebas |
| Contraseñas de servicio que caducan | Caída de aplicaciones | Perfiles y vigilancia ([S21D4](S21D4_PROFILES.md)) |
| Tareas automáticas en hora punta | Degradación | Ajustar ventanas |
| Intervenciones sin registro | Imposible correlacionar | Registro de intervenciones |

---

## 9. Resumen conceptual

- Oracle automatiza **estadísticas**, **asesores**, **AWR**, **ADR** y el **historial del Scheduler**, pero un programa de mantenimiento sigue siendo necesario para **vigilar** esos automatismos y cubrir lo que no hacen.
- Las tareas del DBA incluyen el **parcheo** (RU, `datapatch`, inválidos, inventario), la **purga** de auditoría, papelera y registros externos, el **espacio** (tablespaces, `SYSAUX`, FRA, ADR), la **validación** de copias e integridad, las estadísticas del **diccionario** y de **objetos fijos**, las **cuentas** y los **certificados**.
- Un **calendario** reparte las tareas en continuas, diarias, semanales, mensuales, trimestrales y anuales.
- Cada intervención se **prueba**, **prepara**, ejecuta con operaciones en línea, **verifica** (inválidos comparados, componentes, parches) y **registra**.
- **ORAchk**, **Health Monitor**, RMAN `VALIDATE` y una **comprobación de salud** con indicadores completan el programa.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Automated Database Maintenance Tasks](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-automated-database-maintenance-tasks.html)
- [Oracle Database 19c — Patching: OPatch User's Guide y Database Patching](https://docs.oracle.com/en/database/oracle/oracle-database/19/)
- [Oracle Database 19c — Administrator's Guide: Diagnosing and Resolving Problems (Health Monitor)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Validating Database Files and Backups](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Autonomous Health Framework (ORAchk/EXAchk) — documentación](https://docs.oracle.com/en/engineered-systems/health-diagnostics/autonomous-health-framework/)
- [My Oracle Support — Primary Note for Database Proactive Patch Program (acceso con cuenta de soporte)](https://support.oracle.com/)

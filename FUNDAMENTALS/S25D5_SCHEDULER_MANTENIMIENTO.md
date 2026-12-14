# El Scheduler en el mantenimiento de Oracle: tareas automáticas y trabajos del DBA

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** la arquitectura y los objetos del Scheduler (coordinador, esclavos, trabajos, programas, calendarios, clases, ventanas, cadenas, credenciales, privilegios, RAC, Data Guard, CDB, `DBMS_JOB`) se estudiaron en [S23D5](S23D5_SCHEDULER.md). Este documento aplica el Scheduler al **mantenimiento**: las **tareas automáticas de mantenimiento** (`DBMS_AUTO_TASK_ADMIN`): clientes, ventanas, grupos de consumidores, activación y desactivación, historial; la **personalización de las ventanas de mantenimiento** al horario del negocio; las tareas automáticas en **CDB** (límites de PDB activas, mantenimiento por PDB); el **diseño de los trabajos de mantenimiento del DBA** (purgas de auditoría, AWR y repositorios, papelera, recopilaciones complementarias, rotación de registros, comprobaciones de salud, validaciones); su organización en **clases** y **cadenas**; las **notificaciones** y la **monitorización** de los trabajos; y las precauciones en **RAC**, **Data Guard** y clones. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

En Oracle, el mantenimiento rutinario se apoya en dos tipos de trabajos programados:

| Tipo | Ejemplos | Gestionados por |
| --- | --- | --- |
| **Tareas automáticas de mantenimiento** (*automated maintenance tasks*) | Recopilación automática de estadísticas, asesor de segmentos, asesor de SQL | Oracle, a través de `DBMS_AUTO_TASK_ADMIN` y las **ventanas de mantenimiento** |
| **Trabajos de mantenimiento del DBA** | Purgas, recopilaciones complementarias, comprobaciones de salud, informes, validaciones | El DBA, con `DBMS_SCHEDULER` |
| Trabajos internos de Oracle | Purga del historial del Scheduler, de AWR, del ADR, de los registros de estadísticas | Oracle (MMON, trabajos `ORA$*`) |

Las tareas automáticas funcionan "solas", pero con valores por defecto que rara vez se ajustan al negocio: ventanas que empiezan a las 22:00 cuando el proceso nocturno arranca a la misma hora, el asesor de SQL activo en bases sin licencia del Tuning Pack, ventanas de 20 horas el fin de semana que coinciden con cargas. Y los trabajos del DBA necesitan un diseño cuidado para ser fiables y no interferir con la carga.

---

## 2. Fundamentos y conceptos

### 2.1. Clientes de las tareas automáticas

| Cliente (`DBA_AUTOTASK_CLIENT.CLIENT_NAME`) | Función | Licencia |
| --- | --- | --- |
| **`auto optimizer stats collection`** | Estadísticas del optimizador ([S25D4](S25D4_ESTADISTICAS_ORACLE.md)) | Incluida |
| **`auto space advisor`** | Asesor de segmentos ([S25D2](S25D2_SEGMENTOS.md)) | Incluida |
| **`sql tuning advisor`** | Asesor automático de ajuste de SQL sobre las sentencias más costosas de AWR (puede aceptar perfiles SQL automáticamente si se configura) | **Tuning Pack** (y Diagnostics Pack) |

| Componentes asociados | Detalle |
| --- | --- |
| **Ventanas** | `MONDAY_WINDOW` … `SUNDAY_WINDOW` en `MAINTENANCE_WINDOW_GROUP` ([S23D5](S23D5_SCHEDULER.md), sección 3.3) |
| Plan de recursos | `DEFAULT_MAINTENANCE_PLAN`: limita la CPU de las tareas (grupo `ORA$AUTOTASK`) frente a la carga de usuario |
| Trabajos | Se crean dinámicamente al abrir la ventana (`ORA$AT_OS_OPT_...`, `ORA$AT_SA_SPC_...`, `ORA$AT_SQ_SQL_...`) |
| Asesor de estadísticas | Tarea `AUTO_STATS_ADVISOR_TASK` (12.2+) |
| Otros (según versión y plataforma) | Índices automáticos (19c, Exadata y Autonomous), estadísticas de alta frecuencia, evolución automática de SPM |

### 2.2. Administración (`DBMS_AUTO_TASK_ADMIN`)

| Procedimiento | Efecto |
| --- | --- |
| `ENABLE(client_name, operation, window_name)` / `DISABLE(...)` | Activar o desactivar un cliente, globalmente o en ventanas concretas |
| `GET_P1_RESOURCES` / `SET_P1_RESOURCES` | Recursos asignados a las tareas de alta prioridad |
| `OVERRIDE_PRIORITY` | Prioridad de un cliente u operación |
| `DISABLE` sin argumentos | Desactiva **todas** las tareas automáticas (mantenimiento automático deshabilitado) |

### 2.3. Vistas

| Vista | Contenido |
| --- | --- |
| **`DBA_AUTOTASK_CLIENT`** | Estado de cada cliente (`ENABLED`/`DISABLED`), grupo de consumidores, ventana, duración media y máxima, consumo de CPU |
| `DBA_AUTOTASK_CLIENT_HISTORY` | Historial por ventana: trabajos creados, iniciados, completados |
| **`DBA_AUTOTASK_JOB_HISTORY`** | Historial de cada trabajo: inicio, duración, estado (`SUCCEEDED`, `STOPPED` al cerrarse la ventana, `FAILED`) |
| `DBA_AUTOTASK_WINDOW_CLIENTS` | Qué clientes están activos en cada ventana |
| `DBA_AUTOTASK_SCHEDULE` | Calendario previsto de las ventanas |
| `DBA_AUTOTASK_TASK`, `DBA_AUTOTASK_OPERATION` | Detalle de tareas y operaciones |
| `DBA_SCHEDULER_WINDOWS`, `DBA_SCHEDULER_WINDOW_LOG` | Ventanas y apertura/cierre |

### 2.4. Personalización de las ventanas

| Objetivo | Acción |
| --- | --- |
| Adaptar la hora de inicio al negocio (por ejemplo, empezar a la 01:00 tras el proceso nocturno) | `DBMS_SCHEDULER.SET_ATTRIBUTE('MONDAY_WINDOW', 'repeat_interval', 'FREQ=WEEKLY;BYDAY=MON;BYHOUR=1;BYMINUTE=0')` |
| Cambiar la duración | Atributo `duration` |
| Reducir las ventanas de fin de semana | `duration` de `SATURDAY_WINDOW` y `SUNDAY_WINDOW` |
| Cambiar el plan de recursos | Atributo `resource_plan` (por ejemplo, un plan propio que proteja procesos concretos) |
| Crear una ventana propia | `CREATE_WINDOW` y añadirla al grupo de mantenimiento |
| Zona horaria | Las ventanas usan la zona de su `START_DATE`/calendario: revisar tras cambiar la zona horaria del servidor |

Los cambios de atributos de una ventana se aplican de forma segura con la ventana **deshabilitada** (`DISABLE` → `SET_ATTRIBUTE` → `ENABLE`).

### 2.5. Tareas automáticas en una CDB

| Aspecto | Comportamiento |
| --- | --- |
| Ejecución | Las tareas se ejecutan en la raíz **y en cada PDB** abierta, con sus propias ventanas (las PDB heredan la configuración o tienen la suya) |
| **`AUTOTASK_MAX_ACTIVE_PDBS`** (12.2+) | Número máximo de PDB que ejecutan tareas automáticas simultáneamente (evita que decenas de PDB recopilen estadísticas a la vez) |
| `ENABLE_AUTOMATIC_MAINTENANCE_PDB` (12.2+) | Activar o desactivar el mantenimiento automático en las PDB |
| Ventanas por PDB | Pueden escalonarse para repartir la carga en consolidaciones grandes |

---

## 3. Arquitectura y componentes

### 3.1. Trabajos de mantenimiento del DBA

| Trabajo | Frecuencia típica | Implementación |
| --- | --- | --- |
| Purga de **auditoría unificada** (tras archivar) | Diaria | `DBMS_AUDIT_MGMT.CREATE_PURGE_JOB` o trabajo propio con `SET_LAST_ARCHIVE_TIMESTAMP` + `CLEAN_AUDIT_TRAIL` ([S21D5](S21D5_AUDITORIA.md)) |
| Purga de la **papelera** | Semanal | `PURGE DBA_RECYCLEBIN` (o por tablespace) |
| **Historial de tablespaces** y tendencias | Diaria | Inserción en una tabla propia ([S25D3](S25D3_TABLESPACE_MANAGEMENT.md), ejemplo 6.2) |
| Recopilación **complementaria** de estadísticas | Tras las cargas | Paso de la cadena de carga ([S25D4](S25D4_ESTADISTICAS_ORACLE.md)) |
| Copia de estadísticas a **particiones nuevas** | Mensual (antes de que empiecen a usarse) | `COPY_TABLE_STATS` |
| **Gestión de particiones** (crear, archivar, eliminar) | Según el particionado (el particionado por intervalo crea las nuevas automáticamente) | Procedimiento propio |
| **Comprobación de salud** con alerta | Diaria | Procedimiento que evalúa los indicadores y envía el resultado ([S25D1](S25D1_MANTENIMIENTO_ORACLE.md), sección 5.1) |
| Rotación de **registros** del *listener* y de alertas | Semanal | Trabajo externo (`EXTERNAL_SCRIPT`) o `logrotate` del SO |
| Purga del **ADR** adicional | Semanal | `adrci` en un trabajo externo (además de la purga automática) |
| **Validación** de copias | Semanal/mensual | `BACKUP_SCRIPT` de RMAN (`RESTORE ... VALIDATE`) o la herramienta de copias |
| Muestreo de sesiones **sin licencia de ASH** | Cada 10–15 s | Trabajo PL/SQL ligero ([S23D4](S23D4_ASH.md), ejemplo 6.7) |
| Informes AWR/Statspack periódicos | Semanal | Generación y envío |

### 3.2. Organización

| Elemento | Uso en mantenimiento |
| --- | --- |
| **Esquema propio** (por ejemplo, `DBA_ADMIN`) | Propietario de los procedimientos y trabajos del DBA, con los privilegios mínimos necesarios (no `SYS`) |
| **Clase** `CLS_MANTENIMIENTO_DBA` | Grupo de consumidores con prioridad baja, nivel de registro, retención del historial |
| **Programas** reutilizables | Lógica separada de los calendarios |
| **Cadenas** | Secuencias con dependencias: por ejemplo, validar copias → si falla, alertar |
| **Ventanas** propias o la de mantenimiento | Los trabajos pesados pueden programarse "en la ventana" para heredar su plan de recursos |
| **Credenciales** | Para trabajos externos (`adrci`, `logrotate`, RMAN) |

### 3.3. Notificaciones y monitorización

| Mecanismo | Uso |
| --- | --- |
| **Notificaciones por correo** (`DBMS_SCHEDULER.ADD_JOB_EMAIL_NOTIFICATION`) | Correo al fallar, al superar la duración máxima o al deshabilitarse un trabajo; requiere configurar el servidor de correo del Scheduler (`email_server`, `email_sender`) |
| **Eventos** (`RAISE_EVENTS`) | Integración con colas para que otros procesos reaccionen |
| Monitoreo externo | Consultas sobre `DBA_SCHEDULER_JOB_RUN_DETAILS` y `DBA_AUTOTASK_JOB_HISTORY` desde la plataforma de monitoreo |
| Indicador de **ausencia** | Cada trabajo crítico debe tener una alerta si no hay una ejecución correcta en su periodo esperado |

---

## 4. Funcionamiento interno

### 4.1. Una noche de mantenimiento

```text
01:00  Se abre MONDAY_WINDOW ──► se activa DEFAULT_MAINTENANCE_PLAN (o el plan propio)
01:00  Se crean los trabajos ORA$AT_OS_OPT_* (estadísticas) y ORA$AT_SA_SPC_* (asesor de segmentos)
       ├─ estadísticas: objetos priorizados; con CONCURRENT, varios a la vez; registrados en DBA_OPTSTAT_OPERATIONS
       └─ asesor de segmentos: analiza segmentos candidatos; resultados en DBMS_SPACE.ASA_RECOMMENDATIONS
02:30  Trabajos del DBA programados en la ventana (clase de mantenimiento): purga de papelera, historial de espacio
05:00  Se cierra la ventana ──► los trabajos de tareas automáticas aún en curso se detienen (STOPPED);
       los objetos pendientes quedan para la siguiente ventana; se restaura el plan de recursos diurno
06:00  Comprobación de salud ──► correo con el resumen
```

### 4.2. Por qué desactivar el asesor de SQL sin licencia

El cliente `sql tuning advisor` usa AWR y el *SQL Tuning Advisor*, que forman parte del Diagnostics Pack y del Tuning Pack. Si la organización no los tiene licenciados, dejarlo activo genera uso registrado en `DBA_FEATURE_USAGE_STATISTICS`. En esas bases se desactiva explícitamente y se fija `CONTROL_MANAGEMENT_PACK_ACCESS = NONE` ([S23D3](S23D3_AWR.md), sección 5.1).

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Ajustar las ventanas al calendario real del negocio (procesos nocturnos, cierres, fines de semana) | Evitar competir con la carga |
| Desactivar los clientes sin licencia | Cumplimiento |
| Revisar semanalmente `DBA_AUTOTASK_JOB_HISTORY` | Detectar tareas que no terminan (`STOPPED`) o fallan |
| `AUTOTASK_MAX_ACTIVE_PDBS` y ventanas escalonadas en CDB grandes | Repartir la carga |
| Trabajos del DBA en un esquema propio, clase de baja prioridad, idempotentes y registrados | Robustez y trazabilidad |
| Notificaciones por fallo y por ausencia | Fallos silenciosos |
| Cadenas para procesos con dependencias | Orden garantizado |
| `JOB_QUEUE_PROCESSES = 0` al abrir clones; revisar trabajos antes de reactivarlos | Evitar purgas o envíos en el entorno equivocado |
| Documentar el calendario de trabajos y ventanas | Coordinación con copias y cargas |

### 5.2. Mantenimiento programado en Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Tareas automáticas | Clientes en ventanas (estadísticas, asesores) | Autovacuum/autoanalyze continuos |
| Ventanas con recursos | Sí (Resource Manager) | No |
| Trabajos del DBA | Scheduler integrado | `pg_cron`, `cron`, `systemd` ([S22D5](S22D5_JOBS.md)) |
| Notificaciones | Correo y eventos del Scheduler | Externas |
| CDB / varias bases | Por PDB con límites de concurrencia | Por base (un trabajo por base en `pg_cron`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Estado de las tareas automáticas

```sql
SELECT client_name, status, consumer_group, window_group,
       mean_job_duration, max_duration_last_7_days
FROM   dba_autotask_client;
```

```text
CLIENT_NAME                          STATUS   CONSUMER_GROUP          WINDOW_GROUP
------------------------------------ -------- ----------------------- -----------------------
auto optimizer stats collection      ENABLED  ORA$AUTOTASK            ORA$AT_WGRP_OS
auto space advisor                   ENABLED  ORA$AUTOTASK            ORA$AT_WGRP_SA
sql tuning advisor                   ENABLED  ORA$AUTOTASK            ORA$AT_WGRP_SQ
```

### 6.2. Historial: ¿terminan las tareas?

```sql
SELECT client_name, window_name, job_start_time, job_duration, job_status, job_error
FROM   dba_autotask_job_history
WHERE  job_start_time > SYSTIMESTAMP - INTERVAL '7' DAY
ORDER  BY job_start_time DESC;
```

Varias ejecuciones `STOPPED` de las estadísticas indican que la ventana no basta.

### 6.3. Desactivar el asesor de SQL (sin Tuning Pack)

```sql
BEGIN
  DBMS_AUTO_TASK_ADMIN.DISABLE(client_name => 'sql tuning advisor', operation => NULL, window_name => NULL);
END;
/
```

### 6.4. Mover las ventanas de los días laborables a la 01:00 con 4 horas

```sql
BEGIN
  FOR d IN (SELECT column_value AS dia FROM TABLE(sys.odcivarchar2list('MONDAY','TUESDAY','WEDNESDAY','THURSDAY','FRIDAY'))) LOOP
    DBMS_SCHEDULER.DISABLE(d.dia || '_WINDOW');
    DBMS_SCHEDULER.SET_ATTRIBUTE(d.dia || '_WINDOW', 'repeat_interval',
                                 'FREQ=WEEKLY;BYDAY=' || SUBSTR(d.dia, 1, 3) || ';BYHOUR=1;BYMINUTE=0;BYSECOND=0');
    DBMS_SCHEDULER.SET_ATTRIBUTE(d.dia || '_WINDOW', 'duration', NUMTODSINTERVAL(4, 'HOUR'));
    DBMS_SCHEDULER.ENABLE(d.dia || '_WINDOW');
  END LOOP;
END;
/
SELECT window_name, repeat_interval, duration, next_start_date FROM dba_scheduler_windows;
```

### 6.5. Clase y trabajo de purga de papelera del DBA

```sql
BEGIN
  DBMS_SCHEDULER.CREATE_JOB_CLASS(
    job_class_name          => 'CLS_MANTENIMIENTO_DBA',
    resource_consumer_group => 'ORA$AUTOTASK',          -- o un grupo propio de baja prioridad
    logging_level           => DBMS_SCHEDULER.LOGGING_RUNS,
    log_history             => 90);

  DBMS_SCHEDULER.CREATE_JOB(
    job_name        => 'DBA_ADMIN.PURGA_PAPELERA',
    job_type        => 'PLSQL_BLOCK',
    job_action      => q'[BEGIN EXECUTE IMMEDIATE 'PURGE DBA_RECYCLEBIN'; END;]',
    schedule_name   => 'SYS.MAINTENANCE_WINDOW_GROUP',  -- se ejecuta al abrirse una ventana de mantenimiento
    job_class       => 'CLS_MANTENIMIENTO_DBA',
    enabled         => TRUE);
END;
/
```

(Para usar el grupo de ventanas como calendario y ejecutar `PURGE DBA_RECYCLEBIN`, el propietario necesita los privilegios correspondientes, como `PURGE DBA_RECYCLEBIN` en la versión usada y `EXECUTE` sobre las clases y ventanas.)

### 6.6. Notificación por correo ante fallos

```sql
BEGIN
  DBMS_SCHEDULER.SET_SCHEDULER_ATTRIBUTE('email_server', 'smtp.interno:25');
  DBMS_SCHEDULER.SET_SCHEDULER_ATTRIBUTE('email_sender', 'oracle-erp@empresa.example');
  DBMS_SCHEDULER.ADD_JOB_EMAIL_NOTIFICATION(
    job_name   => 'DBA_ADMIN.PURGA_PAPELERA',
    recipients => 'dba-guardia@empresa.example',
    events     => 'JOB_FAILED, JOB_BROKEN, JOB_OVER_MAX_DUR');
END;
/
```

### 6.7. Límite de PDB con tareas automáticas simultáneas

```sql
-- En CDB$ROOT
ALTER SYSTEM SET autotask_max_active_pdbs = 4 SCOPE = BOTH;
```

### 6.8. Cadena de validación de copias con alerta

```sql
BEGIN
  DBMS_SCHEDULER.CREATE_PROGRAM('DBA_ADMIN.PRG_VALIDAR_COPIAS', 'BACKUP_SCRIPT',
     'RESTORE DATABASE VALIDATE; RESTORE ARCHIVELOG FROM TIME ''SYSDATE-7'' VALIDATE;', enabled => TRUE);
  DBMS_SCHEDULER.CREATE_PROGRAM('DBA_ADMIN.PRG_ALERTA', 'STORED_PROCEDURE',
     'DBA_ADMIN.PKG_ALERTAS.ENVIAR_FALLO_VALIDACION', enabled => TRUE);
  DBMS_SCHEDULER.CREATE_CHAIN('DBA_ADMIN.CADENA_VALIDACION');
  DBMS_SCHEDULER.DEFINE_CHAIN_STEP('DBA_ADMIN.CADENA_VALIDACION', 'VALIDAR', 'DBA_ADMIN.PRG_VALIDAR_COPIAS');
  DBMS_SCHEDULER.DEFINE_CHAIN_STEP('DBA_ADMIN.CADENA_VALIDACION', 'ALERTAR', 'DBA_ADMIN.PRG_ALERTA');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('DBA_ADMIN.CADENA_VALIDACION', 'TRUE', 'START VALIDAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('DBA_ADMIN.CADENA_VALIDACION', 'VALIDAR FAILED', 'START ALERTAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('DBA_ADMIN.CADENA_VALIDACION', 'VALIDAR SUCCEEDED OR ALERTAR COMPLETED', 'END');
  DBMS_SCHEDULER.ENABLE('DBA_ADMIN.CADENA_VALIDACION');
END;
/
```

(Los trabajos de tipo `BACKUP_SCRIPT` necesitan una credencial del SO y, en su caso, de la base; el trabajo que lanza la cadena se crea con `job_type => 'CHAIN'` y su calendario.)

---

## 7. Enfoque profesional DBA

- **Administrar las tareas automáticas**: saber qué clientes hay, cuáles están licenciados, cuáles terminan y cuánto tardan.
- **Ajustar las ventanas de mantenimiento** al calendario del negocio y su plan de recursos.
- **Limitar y escalonar** las tareas en CDB con muchas PDB.
- **Diseñar los trabajos del DBA** en un esquema propio, con clase de baja prioridad, programas y cadenas, idempotentes y registrados.
- **Notificar** fallos, duraciones excesivas y ausencias de ejecución.
- **Proteger los clones** desactivando los trabajos al abrirlos.
- **Documentar** el calendario conjunto de ventanas, tareas automáticas, trabajos del DBA, copias y cargas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Ventanas por defecto coincidiendo con procesos nocturnos | Competencia por recursos, procesos más lentos | Ajustar horarios |
| Ventanas de 20 horas el fin de semana con cargas | Interferencias | Reducir duración |
| Asesor de SQL sin licencia | Uso no licenciado | Desactivarlo |
| Tareas `STOPPED` repetidamente | Estadísticas que nunca se completan | Ventana mayor, `CONCURRENT` |
| Todas las PDB con tareas a la vez | Sobrecarga de la CDB | `AUTOTASK_MAX_ACTIVE_PDBS`, escalonar |
| Trabajos del DBA como `SYS` | Riesgo y falta de trazabilidad | Esquema propio |
| Sin notificaciones | Fallos silenciosos | Correo y monitoreo de ausencias |
| Cambiar atributos de una ventana abierta | Comportamiento inesperado | Deshabilitar, cambiar, habilitar |
| Clon abierto con trabajos activos | Purgas o envíos en el entorno equivocado | `JOB_QUEUE_PROCESSES = 0` |
| Desactivar todo el mantenimiento automático | Estadísticas obsoletas | Desactivar solo lo necesario |

---

## 9. Resumen conceptual

- Las **tareas automáticas de mantenimiento** (estadísticas, asesor de segmentos y asesor de SQL) se ejecutan en las **ventanas de mantenimiento** con un plan de recursos y se administran con **`DBMS_AUTO_TASK_ADMIN`**; su estado e historial están en `DBA_AUTOTASK_CLIENT` y **`DBA_AUTOTASK_JOB_HISTORY`**.
- Las **ventanas** se ajustan al calendario del negocio (hora, duración, plan de recursos); el asesor de SQL se **desactiva** si no hay licencia del Tuning Pack.
- En CDB, **`AUTOTASK_MAX_ACTIVE_PDBS`** y las ventanas escalonadas reparten la carga.
- Los **trabajos de mantenimiento del DBA** (purgas, historial de espacio, estadísticas complementarias, particiones, comprobaciones de salud, validaciones, rotación de registros) se diseñan en un esquema propio con **clases**, **programas**, **cadenas** y **notificaciones**.
- La **monitorización** de fallos, duraciones y ausencias y la protección de los **clones** completan la operación.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Automated Database Maintenance Tasks](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-automated-database-maintenance-tasks.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_AUTO_TASK_ADMIN](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_AUTO_TASK_ADMIN.html)
- [Oracle Database 19c — Administrator's Guide: Administering Oracle Scheduler (notificaciones por correo, ventanas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/administering-oracle-scheduler.html)
- [Oracle Database 19c — Reference: `AUTOTASK_MAX_ACTIVE_PDBS`, `ENABLE_AUTOMATIC_MAINTENANCE_PDB`, `DBA_AUTOTASK_*`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Database Licensing Information User Manual (Tuning Pack)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

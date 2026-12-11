# Oracle Scheduler (`DBMS_SCHEDULER`)

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** el proceso coordinador de trabajos (CJQ0) se presentó en [S18D3](S18D3_PROCESOS_BACKGROUND.md), y la programación de trabajos en PostgreSQL (sin planificador nativo) en [S22D5](S22D5_JOBS.md). Este documento estudia el **Oracle Scheduler**: su **arquitectura** (coordinador CJQ0, esclavos Jnnn, `JOB_QUEUE_PROCESSES`); sus **objetos** (trabajos, programas, calendarios, clases de trabajo, ventanas y grupos de ventanas, cadenas, credenciales, destinos, observadores de archivos); los **tipos de trabajo** (bloques PL/SQL, procedimientos, ejecutables externos, *scripts*, cadenas); la **sintaxis de calendario**; los trabajos **por eventos**, **ligeros** y **en memoria**; la integración con **Resource Manager** mediante clases y ventanas; el **registro** y la monitorización; los **privilegios**; el comportamiento en **RAC**, **Data Guard** y **CDB**; el antiguo **`DBMS_JOB`**; y una introducción a las **tareas automáticas de mantenimiento** (que se estudian con detalle en la Semana 25). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

A diferencia de PostgreSQL ([S22D5](S22D5_JOBS.md)), Oracle incluye un **planificador empresarial** integrado en la base de datos: el **Oracle Scheduler**, administrado con el paquete **`DBMS_SCHEDULER`**. Permite programar:

- código PL/SQL y procedimientos almacenados;
- programas y *scripts* del **sistema operativo**, local o remotamente;
- **cadenas** de pasos con dependencias y condiciones;
- trabajos activados por **eventos** (mensajes en colas, llegada de archivos);
- todo ello con **ventanas** de tiempo que activan planes de **Resource Manager**, **clases** que agrupan trabajos, **registro** detallado, reintentos y notificaciones.

El propio Oracle usa el Scheduler para sus **tareas automáticas** (recopilación de estadísticas, asesores, purgas de AWR y auditoría). Para el DBA, el Scheduler es a la vez una herramienta (sus propios trabajos de mantenimiento y monitoreo) y un componente a administrar (los trabajos de las aplicaciones y de Oracle, sus ventanas y sus recursos).

---

## 2. Fundamentos y conceptos

### 2.1. Arquitectura

| Componente | Función |
| --- | --- |
| **Tablas del Scheduler** (diccionario) | Definiciones de trabajos, programas, calendarios, ventanas, historial |
| **Coordinador (CJQ0)** | Proceso de fondo que revisa periódicamente qué trabajos deben ejecutarse y asigna esclavos; se arranca y detiene dinámicamente |
| **Esclavos (Jnnn)** | Procesos que ejecutan los trabajos de base de datos; se crean según la demanda |
| **`JOB_QUEUE_PROCESSES`** | Máximo de esclavos simultáneos por instancia (en 19c, valor por defecto alto, 4 000 como máximo); **`0` desactiva** la ejecución de trabajos (útil en mantenimientos y en clones de prueba) |
| **Agente externo** (`extjob`/`extjobo`) | Ejecuta los trabajos del sistema operativo locales con las credenciales indicadas |
| **Agente del Scheduler** | Proceso instalado en servidores remotos para ejecutar trabajos externos remotos |

### 2.2. Objetos

| Objeto | Descripción |
| --- | --- |
| **Trabajo** (*job*) | Qué ejecutar y cuándo: puede definirse en línea (acción y calendario en el propio trabajo) o referenciando un programa y un calendario |
| **Programa** (*program*) | Qué ejecutar (tipo, acción, argumentos), reutilizable por varios trabajos |
| **Calendario** (*schedule*) | Cuándo ejecutar, reutilizable |
| **Clase de trabajo** (*job class*) | Agrupa trabajos y les asigna un **grupo de consumidores** de Resource Manager, un **servicio** (RAC), un nivel de registro y una retención del historial |
| **Ventana** (*window*) | Intervalo de tiempo recurrente que **activa un plan de Resource Manager**; los trabajos pueden programarse "en la ventana" |
| **Grupo de ventanas** | Conjunto de ventanas (por ejemplo, `MAINTENANCE_WINDOW_GROUP` con las ventanas diarias) |
| **Cadena** (*chain*) | Conjunto de pasos (programas, otras cadenas, eventos) con **reglas** que deciden qué paso se ejecuta según el resultado de los anteriores |
| **Credencial** | Usuario y contraseña del SO (o de una base remota) para trabajos externos y remotos, guardados cifrados (`DBMS_CREDENTIAL`) |
| **Destino** | Servidor o base remota donde se ejecuta un trabajo |
| **Observador de archivos** (*file watcher*) | Lanza un trabajo cuando llega un archivo a un directorio |

### 2.3. Tipos de trabajo

| `JOB_TYPE` / `PROGRAM_TYPE` | Ejecuta |
| --- | --- |
| **`PLSQL_BLOCK`** | Un bloque anónimo PL/SQL |
| **`STORED_PROCEDURE`** | Un procedimiento almacenado (con argumentos) |
| **`EXECUTABLE`** | Un ejecutable del SO (requiere credencial; privilegio `CREATE EXTERNAL JOB`) |
| `EXTERNAL_SCRIPT` (12c+) | Un *script* del SO (*shell* o `cmd`) |
| `SQL_SCRIPT` (12c+) | Un *script* de SQL*Plus |
| `BACKUP_SCRIPT` (12c+) | Un *script* de RMAN |
| **`CHAIN`** | Una cadena |

### 2.4. Sintaxis de calendario

```text
FREQ=DAILY; BYHOUR=2; BYMINUTE=30; BYSECOND=0                 -- todos los días a las 02:30
FREQ=MINUTELY; INTERVAL=15                                     -- cada 15 minutos
FREQ=WEEKLY; BYDAY=MON,WED,FRI; BYHOUR=6                       -- lunes, miércoles y viernes a las 06:00
FREQ=MONTHLY; BYMONTHDAY=-1; BYHOUR=23                         -- último día del mes a las 23:00
FREQ=MONTHLY; BYDAY=1MON                                       -- primer lunes de cada mes
FREQ=YEARLY; BYDATE=0101,0701                                  -- 1 de enero y 1 de julio
FREQ=DAILY; BYHOUR=8; EXCLUDE=festivos                         -- excluyendo un calendario con nombre
```

| Aspecto | Detalle |
| --- | --- |
| Expresión PL/SQL | Alternativa: una expresión de fecha (`SYSTIMESTAMP + INTERVAL '1' HOUR`) |
| **Zona horaria** | `START_DATE` con zona horaria explícita (`TIMESTAMP WITH TIME ZONE`) o el atributo `DEFAULT_TIMEZONE` del Scheduler: determina el comportamiento en los cambios de horario |
| Prueba | `DBMS_SCHEDULER.EVALUATE_CALENDAR_STRING` devuelve las próximas fechas de ejecución |

### 2.5. Atributos importantes de un trabajo

| Atributo | Efecto |
| --- | --- |
| `ENABLED` | Un trabajo creado está **deshabilitado** salvo que se indique `enabled => TRUE` |
| `AUTO_DROP` | Se elimina al terminar su última ejecución (por defecto `TRUE`: los trabajos de una sola ejecución desaparecen) |
| `MAX_RUN_DURATION` | Duración tras la cual se genera un evento (para alertar) |
| `MAX_FAILURES`, `MAX_RUNS` | Se deshabilita tras N fallos o N ejecuciones |
| `RESTARTABLE` | Reintenta si falla (y tras caídas de la instancia) |
| `JOB_PRIORITY` | Prioridad dentro de la clase |
| `LOGGING_LEVEL` | `OFF`, `RUNS`, `FAILED RUNS`, `FULL` |
| `STORE_OUTPUT` | Guarda la salida (incluida la de trabajos externos) en `DBA_SCHEDULER_JOB_RUN_DETAILS.OUTPUT` |
| `RAISE_EVENTS` | Genera eventos (inicio, fallo, fin, superación de la duración) en una cola, para otros trabajos o alertas |
| `INSTANCE_ID` / clase con servicio | Instancia o servicio de ejecución (RAC) |
| `DATABASE_ROLE` | `PRIMARY` o `LOGICAL STANDBY`: en qué rol de Data Guard se ejecuta |
| `JOB_STYLE` | `REGULAR`, `LIGHTWEIGHT` (sin metadatos propios, para grandes cantidades de trabajos cortos), `IN_MEMORY_RUNTIME`/`IN_MEMORY_FULL` (12.2+, sin escritura en el diccionario) |

### 2.6. Privilegios

| Privilegio | Permite |
| --- | --- |
| `CREATE JOB` | Crear trabajos en el propio esquema |
| `CREATE ANY JOB` | Crear trabajos en cualquier esquema (**muy poderoso**: el trabajo se ejecuta como el propietario del esquema) ([S21D3](S21D3_PRIVILEGIOS.md)) |
| **`CREATE EXTERNAL JOB`** | Trabajos del SO |
| `MANAGE SCHEDULER` | Administrar clases, ventanas, atributos globales |
| `EXECUTE ANY PROGRAM`, `EXECUTE ANY CLASS` | Usar programas o clases ajenos |
| `CREATE CREDENTIAL` | Crear credenciales |
| `SCHEDULER_ADMIN` (rol) | Todos los anteriores con `ADMIN OPTION` |

---

## 3. Arquitectura y componentes

### 3.1. Vistas

| Vista | Contenido |
| --- | --- |
| **`DBA_SCHEDULER_JOBS`** | Trabajos: estado (`STATE`: `SCHEDULED`, `RUNNING`, `DISABLED`, `BROKEN`, `COMPLETED`...), calendario, `NEXT_RUN_DATE`, `LAST_START_DATE`, `RUN_COUNT`, `FAILURE_COUNT`, clase |
| **`DBA_SCHEDULER_RUNNING_JOBS`** | Trabajos en ejecución con su sesión (`SESSION_ID`) y tiempo |
| **`DBA_SCHEDULER_JOB_RUN_DETAILS`** | Historial de ejecuciones: estado (`SUCCEEDED`, `FAILED`, `STOPPED`), duración, error (`ERROR#`, `ADDITIONAL_INFO`), salida |
| `DBA_SCHEDULER_JOB_LOG` | Operaciones sobre los trabajos (creación, ejecución, deshabilitación) |
| `DBA_SCHEDULER_PROGRAMS`, `DBA_SCHEDULER_SCHEDULES`, `DBA_SCHEDULER_JOB_CLASSES` | Programas, calendarios, clases |
| `DBA_SCHEDULER_WINDOWS`, `DBA_SCHEDULER_WINDOW_GROUPS`, `DBA_SCHEDULER_WINDOW_LOG` | Ventanas y su historial |
| `DBA_SCHEDULER_CHAINS`, `DBA_SCHEDULER_CHAIN_STEPS`, `DBA_SCHEDULER_RUNNING_CHAINS` | Cadenas |
| `DBA_SCHEDULER_GLOBAL_ATTRIBUTE` | Atributos globales (`LOG_HISTORY`, `DEFAULT_TIMEZONE`, `MAX_JOB_SLAVE_PROCESSES`...) |
| `DBA_SCHEDULER_CREDENTIALS` | Credenciales (sin la contraseña) |

### 3.2. Historial y su purga

| Aspecto | Detalle |
| --- | --- |
| Retención | Atributo global **`LOG_HISTORY`** (por defecto **30 días**), o por clase |
| Purga | Automática (trabajo interno `PURGE_LOG`) o manual con `DBMS_SCHEDULER.PURGE_LOG` |
| Nivel | `LOGGING_LEVEL` de la clase o del trabajo |

### 3.3. Ventanas y Resource Manager

| Elemento | Función |
| --- | --- |
| Ventana | Intervalo (calendario + duración) con un **plan de Resource Manager** |
| Al abrirse | Se activa el plan de la ventana (por ejemplo, uno que da prioridad a los trabajos de mantenimiento) |
| Al cerrarse | Se restaura el plan anterior; los trabajos con `STOP_ON_WINDOW_CLOSE` se detienen |
| Ventanas de mantenimiento predefinidas | `MONDAY_WINDOW` … `SUNDAY_WINDOW` (por defecto: entre semana de 22:00 a 02:00; fin de semana 20 horas desde las 06:00), en el grupo `MAINTENANCE_WINDOW_GROUP`, con el plan `DEFAULT_MAINTENANCE_PLAN` |

### 3.4. Tareas automáticas de mantenimiento (introducción)

| Tarea | Función |
| --- | --- |
| *auto optimizer stats collection* | Recopilación automática de estadísticas del optimizador ([S13D2](S13D2_ESTADISTICAS.md)) |
| *auto space advisor* | Asesor de segmentos (espacio recuperable) |
| *sql tuning advisor* | Asesor de ajuste de SQL automático (requiere el Tuning Pack) |

Se ejecutan en las ventanas de mantenimiento y se administran con `DBMS_AUTO_TASK_ADMIN` y las vistas `DBA_AUTOTASK_CLIENT`, `DBA_AUTOTASK_JOB_HISTORY`. Su ajuste (horarios adaptados al negocio, desactivación de asesores sin licencia) se estudia en la Semana 25.

### 3.5. RAC, Data Guard y CDB

| Entorno | Comportamiento |
| --- | --- |
| **RAC** | Los trabajos se ejecutan en cualquier instancia disponible, salvo que una **clase** los asocie a un **servicio** o se fije `INSTANCE_ID`; si la instancia cae, se reasignan |
| **Data Guard** | Los trabajos se replican con la base; `DATABASE_ROLE` decide si se ejecutan cuando la base es primaria (por defecto) o *standby* lógica; una *standby* física (incluso con Active Data Guard) no ejecuta trabajos que escriban |
| **CDB** | Cada PDB tiene sus trabajos; `JOB_QUEUE_PROCESSES` se fija en la raíz (y puede limitarse por PDB); hay trabajos de Oracle en la raíz y en cada PDB |
| **Clones y copias de prueba** | Al restaurar producción en otro entorno, los trabajos se ejecutarían allí: fijar `JOB_QUEUE_PROCESSES = 0` antes de abrir y revisarlos |

### 3.6. `DBMS_JOB`

| Aspecto | Detalle |
| --- | --- |
| Situación | Interfaz antigua (desde Oracle 7), **desaconsejada** |
| 19c | Los trabajos de `DBMS_JOB` se implementan internamente como trabajos del Scheduler (`DBA_JOBS` sigue mostrándolos) |
| Particularidad | `DBMS_JOB.SUBMIT` es **transaccional** (el trabajo solo existe si se confirma), lo que algunas aplicaciones usan; `DBMS_SCHEDULER.CREATE_JOB` hace un `COMMIT` implícito (como el DDL) |
| Recomendación | Migrar a `DBMS_SCHEDULER` |

---

## 4. Funcionamiento interno

### 4.1. Ciclo de ejecución de un trabajo

1. El coordinador **CJQ0** consulta los trabajos habilitados cuyo `NEXT_RUN_DATE` ha llegado (y los activados por eventos).
2. Ordena los candidatos por clase, prioridad y recursos disponibles.
3. Asigna un **esclavo Jnnn** (dentro de `JOB_QUEUE_PROCESSES`) que abre una sesión como el **propietario** del trabajo, con su clase (grupo de consumidores, servicio).
4. El esclavo ejecuta la acción (o, si es externa, la delega en el agente externo con la credencial).
5. Al terminar, registra el resultado en el historial, actualiza `RUN_COUNT`/`FAILURE_COUNT`, calcula la siguiente ejecución y genera eventos si se configuraron.
6. Si el trabajo falla `MAX_FAILURES` veces, se deshabilita (estado `BROKEN` o `DISABLED`).

Un trabajo no se lanza de nuevo mientras su ejecución anterior sigue en curso: si se retrasa, las ejecuciones perdidas no se acumulan, sino que se calcula la siguiente según el calendario.

### 4.2. Detener un trabajo

| Operación | Efecto |
| --- | --- |
| `DBMS_SCHEDULER.STOP_JOB('nombre')` | Detiene la ejecución en curso (equivalente a interrumpir la sesión) |
| `STOP_JOB(..., force => TRUE)` | Detención forzada (requiere `MANAGE SCHEDULER`) |
| `DBMS_SCHEDULER.DISABLE('nombre')` | Impide ejecuciones futuras (con `force` si está en ejecución) |
| `ALTER SYSTEM SET job_queue_processes = 0` | Detiene la ejecución de nuevos trabajos en la instancia (los que están en curso terminan) |

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Programas y calendarios con nombre para lógica compartida | Reutilización y cambios en un solo lugar |
| **Clases** por área (mantenimiento, cargas, informes) con su grupo de consumidores | Control de recursos y de registro |
| `START_DATE` con **zona horaria** explícita | Comportamiento predecible en los cambios de horario |
| `MAX_RUN_DURATION`, `RAISE_EVENTS` y notificaciones | Detectar trabajos lentos o fallidos |
| Idempotencia, procesamiento por lotes, `DBMS_APPLICATION_INFO.SET_MODULE` en el código | Robustez e identificación en ASH y `V$SESSION` ([S23D4](S23D4_ASH.md)) |
| `CREATE EXTERNAL JOB` y `CREATE ANY JOB` muy restringidos | Ejecución en el SO y suplantación |
| Credenciales con `DBMS_CREDENTIAL`, nunca contraseñas en el código | Seguridad |
| `JOB_QUEUE_PROCESSES = 0` al abrir clones de producción | Evitar que los trabajos actúen en el entorno equivocado (correos, integraciones) |
| Revisar las ventanas de mantenimiento según el horario del negocio | Que no coincidan con la carga punta |
| Vigilar trabajos deshabilitados, rotos o sin ejecución reciente | Fallos silenciosos |

### 5.2. Scheduler de Oracle frente a PostgreSQL

| Aspecto | Oracle Scheduler | PostgreSQL ([S22D5](S22D5_JOBS.md)) |
| --- | --- | --- |
| Integración | Nativo | Extensiones (`pg_cron`) o herramientas externas |
| Trabajos del SO | Sí (con credenciales) | `cron`, `systemd`, orquestadores |
| Cadenas | Sí | pg_timetable, orquestadores |
| Eventos | Colas, archivos | No |
| Ventanas y recursos | Ventanas + Resource Manager | No |
| Historial | `DBA_SCHEDULER_JOB_RUN_DETAILS` | `cron.job_run_details` |
| Mantenimiento automático | Tareas en ventanas | Autovacuum (proceso propio) |
| Solapamiento | No relanza un trabajo en curso | `pg_cron` tampoco |

---

## 6. Ejemplos ilustrativos

### 6.1. Trabajo PL/SQL diario

```sql
BEGIN
  DBMS_SCHEDULER.CREATE_JOB(
    job_name        => 'APP_OWNER.PURGA_SESIONES_WEB',
    job_type        => 'STORED_PROCEDURE',
    job_action      => 'APP_OWNER.PKG_MANTENIMIENTO.PURGAR_SESIONES',
    start_date      => TIMESTAMP '2026-12-12 03:15:00 Europe/Madrid',
    repeat_interval => 'FREQ=DAILY; BYHOUR=3; BYMINUTE=15',
    job_class       => 'CLS_MANTENIMIENTO_APP',
    enabled         => TRUE,
    comments        => 'Purga de sesiones web caducadas (CHG-5120)');
  DBMS_SCHEDULER.SET_ATTRIBUTE('APP_OWNER.PURGA_SESIONES_WEB', 'max_run_duration', INTERVAL '30' MINUTE);
  DBMS_SCHEDULER.SET_ATTRIBUTE('APP_OWNER.PURGA_SESIONES_WEB', 'raise_events',
                               DBMS_SCHEDULER.JOB_FAILED + DBMS_SCHEDULER.JOB_RUN_COMPLETED + DBMS_SCHEDULER.JOB_OVER_MAX_DUR);
END;
/
```

### 6.2. Clase de trabajo asociada a un grupo de consumidores

```sql
BEGIN
  DBMS_SCHEDULER.CREATE_JOB_CLASS(
    job_class_name          => 'CLS_MANTENIMIENTO_APP',
    resource_consumer_group => 'MANTENIMIENTO_GRP',
    logging_level           => DBMS_SCHEDULER.LOGGING_FAILED_RUNS,
    log_history             => 60,
    comments                => 'Trabajos de mantenimiento de aplicaciones');
END;
/
```

### 6.3. Comprobar una expresión de calendario

```sql
DECLARE
  v_inicio TIMESTAMP WITH TIME ZONE := SYSTIMESTAMP;
  v_sig    TIMESTAMP WITH TIME ZONE;
BEGIN
  FOR i IN 1..5 LOOP
    DBMS_SCHEDULER.EVALUATE_CALENDAR_STRING('FREQ=MONTHLY; BYMONTHDAY=-1; BYHOUR=23', NULL, v_inicio, v_sig);
    DBMS_OUTPUT.PUT_LINE(TO_CHAR(v_sig, 'YYYY-MM-DD HH24:MI TZR'));
    v_inicio := v_sig;
  END LOOP;
END;
/
```

### 6.4. Trabajo externo con credencial

```sql
BEGIN
  DBMS_CREDENTIAL.CREATE_CREDENTIAL(
    credential_name => 'CRED_ORACLE_OS',
    username        => 'oracle',
    password        => '<contraseña del SO, introducida de forma segura>');

  DBMS_SCHEDULER.CREATE_JOB(
    job_name            => 'DBA_ADMIN.COMPRIMIR_EXPORTACIONES',
    job_type            => 'EXTERNAL_SCRIPT',
    job_action          => '/opt/dba/bin/comprimir_exportaciones.sh',
    credential_name     => 'CRED_ORACLE_OS',
    repeat_interval     => 'FREQ=DAILY; BYHOUR=5',
    enabled             => TRUE);
  DBMS_SCHEDULER.SET_ATTRIBUTE('DBA_ADMIN.COMPRIMIR_EXPORTACIONES', 'store_output', TRUE);
END;
/
```

La contraseña se muestra como marcador: en la práctica no se deja en *scripts* versionados.

### 6.5. Cadena: carga → validación → publicación o alerta

```sql
BEGIN
  DBMS_SCHEDULER.CREATE_CHAIN('APP_OWNER.CADENA_CARGA_DIARIA');
  DBMS_SCHEDULER.DEFINE_CHAIN_STEP('APP_OWNER.CADENA_CARGA_DIARIA', 'CARGAR',    'APP_OWNER.PRG_CARGAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_STEP('APP_OWNER.CADENA_CARGA_DIARIA', 'VALIDAR',   'APP_OWNER.PRG_VALIDAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_STEP('APP_OWNER.CADENA_CARGA_DIARIA', 'PUBLICAR',  'APP_OWNER.PRG_PUBLICAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_STEP('APP_OWNER.CADENA_CARGA_DIARIA', 'ALERTAR',   'APP_OWNER.PRG_ALERTAR');

  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('APP_OWNER.CADENA_CARGA_DIARIA', 'TRUE',                       'START CARGAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('APP_OWNER.CADENA_CARGA_DIARIA', 'CARGAR SUCCEEDED',          'START VALIDAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('APP_OWNER.CADENA_CARGA_DIARIA', 'VALIDAR SUCCEEDED',         'START PUBLICAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('APP_OWNER.CADENA_CARGA_DIARIA', 'CARGAR FAILED OR VALIDAR FAILED', 'START ALERTAR');
  DBMS_SCHEDULER.DEFINE_CHAIN_RULE('APP_OWNER.CADENA_CARGA_DIARIA', 'PUBLICAR COMPLETED OR ALERTAR COMPLETED', 'END');
  DBMS_SCHEDULER.ENABLE('APP_OWNER.CADENA_CARGA_DIARIA');
END;
/
```

(Los programas `PRG_*` se crean previamente con `CREATE_PROGRAM`; un trabajo de tipo `CHAIN` lanza la cadena según su calendario.)

### 6.6. Estado de los trabajos y últimas ejecuciones

```sql
SELECT owner, job_name, state, enabled, TO_CHAR(next_run_date, 'YYYY-MM-DD HH24:MI') AS proxima,
       run_count, failure_count
FROM   dba_scheduler_jobs
WHERE  owner NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
ORDER  BY owner, job_name;

SELECT owner, job_name, status, TO_CHAR(actual_start_date, 'YYYY-MM-DD HH24:MI') AS inicio,
       run_duration, error#, SUBSTR(additional_info, 1, 80) AS info
FROM   dba_scheduler_job_run_details
WHERE  log_date > SYSTIMESTAMP - INTERVAL '1' DAY AND status <> 'SUCCEEDED'
ORDER  BY log_date DESC;
```

### 6.7. Trabajos en ejecución y su sesión

```sql
SELECT r.owner, r.job_name, r.session_id, r.elapsed_time, s.event, s.sql_id
FROM   dba_scheduler_running_jobs r LEFT JOIN v$session s ON s.sid = r.session_id;
```

### 6.8. Ventanas de mantenimiento

```sql
SELECT window_name, repeat_interval, duration, resource_plan, enabled, next_start_date
FROM   dba_scheduler_windows ORDER BY next_start_date;

SELECT client_name, status FROM dba_autotask_client;
```

---

## 7. Enfoque profesional DBA

- **Administrar el Scheduler** como componente: `JOB_QUEUE_PROCESSES`, atributos globales (`LOG_HISTORY`, `DEFAULT_TIMEZONE`), clases, ventanas.
- **Diseñar trabajos robustos**: programas y calendarios reutilizables, clases con grupos de consumidores, zona horaria explícita, duración máxima, eventos y notificaciones, código idempotente e instrumentado.
- **Usar cadenas** para procesos con dependencias en lugar de horarios encadenados "a ojo".
- **Controlar la seguridad**: `CREATE EXTERNAL JOB`, `CREATE ANY JOB` y credenciales.
- **Monitorear** fallos, trabajos deshabilitados, duraciones y ausencia de ejecuciones.
- **Considerar RAC, Data Guard y CDB** (servicios, roles, PDB) y **desactivar los trabajos** en clones de producción.
- **Migrar** los trabajos de `DBMS_JOB` a `DBMS_SCHEDULER`.
- **Ajustar las ventanas de mantenimiento** al horario del negocio (Semana 25).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Trabajo creado sin `enabled => TRUE` | Nunca se ejecuta | Comprobar el estado |
| `AUTO_DROP` en trabajos de una ejecución | El trabajo y su definición desaparecen | Saberlo; revisar el historial |
| `START_DATE` sin zona horaria | Desplazamientos en los cambios de horario | Zona horaria explícita |
| Clon de producción con trabajos activos | Correos, integraciones o purgas en el entorno equivocado | `JOB_QUEUE_PROCESSES = 0` antes de abrir |
| `CREATE ANY JOB` concedido | Ejecución de código como cualquier usuario | Restringir |
| Trabajos externos sin control | Ejecución de comandos del SO | `CREATE EXTERNAL JOB` muy restringido; credenciales mínimas |
| Ventanas de mantenimiento en horario de negocio | Recopilación de estadísticas y asesores durante la carga | Ajustar ventanas |
| Asesor de SQL automático sin Tuning Pack | Uso no licenciado | Desactivar la tarea |
| Historial sin purga o con retención excesiva | Crecimiento de `SYSAUX` | `LOG_HISTORY` |
| Confiar en la transaccionalidad de `DBMS_JOB` al migrar | `DBMS_SCHEDULER` confirma implícitamente | Revisar la lógica |

---

## 9. Resumen conceptual

- El **Oracle Scheduler** (`DBMS_SCHEDULER`) es un planificador integrado: el coordinador **CJQ0** asigna los trabajos a esclavos **Jnnn**, limitados por **`JOB_QUEUE_PROCESSES`** (`0` desactiva la ejecución).
- Sus objetos son **trabajos**, **programas**, **calendarios**, **clases** (grupo de consumidores, servicio, registro), **ventanas** (planes de Resource Manager), **cadenas**, **credenciales**, **destinos** y **observadores de archivos**.
- Ejecuta **PL/SQL**, **procedimientos**, **ejecutables y *scripts* del SO**, *scripts* SQL y de RMAN, y **cadenas**, con una **sintaxis de calendario** expresiva (`FREQ=...;BY...`) y zona horaria explícita.
- El historial (`DBA_SCHEDULER_JOB_RUN_DETAILS`, retención `LOG_HISTORY`), los **eventos** y la duración máxima permiten monitorear y alertar.
- En RAC se asocian trabajos a servicios; en Data Guard, a roles; en CDB, a cada PDB; en los clones se desactivan.
- Oracle ejecuta sus **tareas automáticas de mantenimiento** en las ventanas de mantenimiento (Semana 25); **`DBMS_JOB`** está desaconsejado.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Oracle Scheduler Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/oracle-scheduler-concepts.html)
- [Oracle Database 19c — Administrator's Guide: Scheduling Jobs with Oracle Scheduler](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/scheduling-jobs-with-oracle-scheduler.html)
- [Oracle Database 19c — Administrator's Guide: Administering Oracle Scheduler](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/administering-oracle-scheduler.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_SCHEDULER](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SCHEDULER.html) y [DBMS_CREDENTIAL](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_CREDENTIAL.html)
- [Oracle Database 19c — Administrator's Guide: Managing Automated Database Maintenance Tasks](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-automated-database-maintenance-tasks.html)
- [Oracle Database 19c — Upgrade Guide: DBMS_JOB jobs converted to DBMS_SCHEDULER jobs](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)

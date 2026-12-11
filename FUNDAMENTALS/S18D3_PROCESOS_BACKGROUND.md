# Procesos en segundo plano de Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** la lista de los principales procesos de Oracle (PMON, SMON, DBWn, LGWR, CKPT, ARCn...) con su función general, la diferencia entre servidores dedicados y compartidos, y la observación básica de procesos se presentaron en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.2) y [S3D4](S3D4_PROCESOS_MEMORIA.md). Este documento estudia los procesos de Oracle **en profundidad**: la clasificación (procesos **obligatorios**, **opcionales**, **esclavos**; procesos de servidor y de cliente), cada proceso principal con sus **disparadores** y su relación con los demás (DBWn y los *checkpoints*, LGWR y los procesos LGnn, CKPT, SMON, PMON y LREG, CLMN, MMON y MMNL, RECO, VKTM, DIAG y DIA0, GEN0, MMAN, ARCn, CJQ0 y Jnnn, procesos de paralelismo, de Data Guard, de ASM y de RAC); la **ejecución multihilo** (`THREADED_EXECUTION`); los procesos de **servidor** (dedicados, compartidos, DRCP) y los límites `PROCESSES` y `SESSIONS`; qué ocurre cuando **muere** un proceso; y la **observación** desde el sistema operativo y desde las vistas `V$`. La memoria se estudió en [S18D2](S18D2_SGA_PGA.md); los archivos que escriben estos procesos, en [S18D4](S18D4_ARCHIVOS_FISICOS.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai** en Linux.

---

## 1. Introducción

Una instancia de Oracle es, además de la SGA, un **conjunto de procesos** del sistema operativo (o de hilos, con la ejecución multihilo) que colaboran:

- Los **procesos de servidor** ejecutan el trabajo de las sesiones de los usuarios: analizan y ejecutan SQL, leen bloques, generan *redo* y *undo*.
- Los **procesos en segundo plano** (*background processes*) realizan tareas comunes y asíncronas: escribir bloques modificados, escribir el *redo*, realizar *checkpoints*, recuperar la instancia, limpiar procesos muertos, archivar, registrar servicios, recopilar estadísticas de rendimiento, ejecutar trabajos.

Una versión de 19c puede ejecutar decenas de procesos de fondo distintos, muchos de ellos creados bajo demanda. El DBA necesita conocerlos porque:

- Muchos eventos de espera se explican por la interacción con un proceso de fondo (`log file sync` espera a LGWR; `free buffer waits` espera a DBWn).
- La **muerte** de ciertos procesos detiene la instancia, mientras que otros se reinician solos.
- Sus **trazas** y su presencia en el sistema operativo son la primera fuente de diagnóstico de muchos incidentes.
- Algunos parámetros controlan su número y comportamiento (`DB_WRITER_PROCESSES`, `JOB_QUEUE_PROCESSES`, `PARALLEL_MAX_SERVERS`, `LOG_ARCHIVE_MAX_PROCESSES`).

---

## 2. Fundamentos y conceptos

### 2.1. Clasificación

| Categoría | Descripción | Ejemplos |
| --- | --- | --- |
| **Obligatorios** | Presentes en toda instancia; la muerte de la mayoría provoca la caída de la instancia | PMON, LREG, SMON, DBWn, LGWR, CKPT, MMON, MMNL, RECO, VKTM, DIAG, DIA0, GEN0, PSP0, CLMN, MMAN |
| **Opcionales** | Se inician según la configuración o la funcionalidad | ARCn, CJQ0, RVWR, CTWR, procesos de Data Guard, ASM, RAC |
| **Esclavos** (*slaves*) | Ayudan a un proceso principal, creados bajo demanda | Jnnn (trabajos), Mnnn (MMON), Pnnn (paralelismo), Wnnn (espacio), CLnn (limpieza), LGnn (escritura de *redo*) |
| **De servidor** | Atienden sesiones | Dedicados (`oracle<SID> (LOCAL=NO)`), compartidos (Snnn), *pool* DRCP (Lnnn) |

`V$BGPROCESS` lista todos los procesos de fondo posibles con su descripción; los que están en ejecución tienen una dirección de proceso (`PADDR`) distinta de `00`.

### 2.2. Escritura de bloques: DBWn

| Aspecto | Detalle |
| --- | --- |
| Función | Escribir los **bloques sucios** de la *buffer cache* en los archivos de datos |
| Número | `DB_WRITER_PROCESSES` (DBW0–DBW9, DBWa–DBWz, BW36–BW99); por defecto según el número de CPU |
| Cuándo escribe | Cuando un proceso de servidor no encuentra búferes libres tras recorrer parte de la LRU; para avanzar el ***checkpoint* incremental** (según `FAST_START_MTTR_TARGET`); en los *checkpoints* completos (parada, cambio de tablespace a solo lectura o sin conexión, copia en caliente manual); periódicamente |
| Regla de escritura anticipada | Antes de escribir un bloque, DBWn verifica que el *redo* que describe sus cambios ya está escrito por LGWR (y, si no, se lo pide) |
| E/S asíncrona | Con E/S asíncrona (`FILESYSTEMIO_OPTIONS = SETALL` o ASM), un solo DBWn puede mantener muchas escrituras en curso; `DBWR_IO_SLAVES` simula asincronía en sistemas sin ella |
| Esperas relacionadas | `free buffer waits` (las sesiones esperan búferes libres: DBWn no da abasto o almacenamiento lento), `db file parallel write` (escrituras de DBWn) |

DBWn escribe de forma **perezosa**: un `COMMIT` no implica que DBWn escriba nada; la durabilidad la garantiza el *redo* ([S11D2](S11D2_ACID.md)).

### 2.3. Escritura del *redo*: LGWR y LGnn

| Aspecto | Detalle |
| --- | --- |
| Función | Escribir las entradas del ***redo log buffer*** en el grupo de *redo* en línea actual (en todos sus miembros) |
| Cuándo escribe | Cuando una sesión **confirma** (`COMMIT`); cuando el búfer está lleno en un tercio (o alcanza cierto tamaño); cada tres segundos; antes de que DBWn escriba bloques cuyo *redo* no está escrito |
| **LGWR escalable** (12c+) | LGWR coordina procesos auxiliares **LGnn** que escriben en paralelo en sistemas con mucha carga de *redo*; Oracle alterna automáticamente entre modo serie y paralelo |
| Confirmación agrupada | Una escritura de LGWR sirve a todas las confirmaciones pendientes ([S11D1](S11D1_TRANSACCIONES.md), sección 3.3) |
| Cambio de grupo (*log switch*) | Al llenarse el grupo actual, LGWR pasa al siguiente (que debe estar archivado si la base está en `ARCHIVELOG` y su *checkpoint* completado) |
| Fallo de escritura | Si no puede escribir en **ningún** miembro de un grupo, la instancia se detiene; si falla un miembro, sigue con los demás y lo registra |
| Esperas relacionadas | `log file sync` (las sesiones esperan su confirmación), `log file parallel write` (escritura de LGWR), `log file switch (checkpoint incomplete / archiving needed)` |

### 2.4. CKPT y los *checkpoints*

| Aspecto | Detalle |
| --- | --- |
| Función de CKPT | **No** escribe bloques de datos: registra la información de *checkpoint* en las **cabeceras de los archivos de datos** y en los **archivos de control**, y señala a DBWn |
| ***Checkpoint* incremental** | DBWn escribe continuamente los bloques sucios más antiguos; CKPT registra cada pocos segundos la posición alcanzada (la **posición del *checkpoint***) en el archivo de control. Determina cuánto *redo* hay que aplicar en una recuperación de instancia |
| `FAST_START_MTTR_TARGET` | Tiempo objetivo de recuperación de la instancia; Oracle ajusta la agresividad del *checkpoint* incremental para cumplirlo (`V$INSTANCE_RECOVERY`) |
| *Checkpoint* completo | En la parada normal, `ALTER SYSTEM CHECKPOINT`, ciertos cambios de estado de tablespaces |
| *Log switch* | Desencadena el avance del *checkpoint* hasta cubrir el grupo de *redo* que se va a reutilizar |

### 2.5. SMON, PMON, LREG y CLMN

| Proceso | Función |
| --- | --- |
| **SMON** (*System Monitor*) | **Recuperación de la instancia** al arrancar tras una caída (aplicación del *redo* y coordinación de la reversión de transacciones no confirmadas, con procesos esclavos); limpieza de segmentos temporales; coalescencia de espacio libre en tablespaces gestionados por diccionario; mantenimiento de la tabla de correspondencia SCN-tiempo; en RAC, recuperación de instancias caídas |
| **PMON** (*Process Monitor*) | Detecta la **muerte de procesos de servidor** y coordina su limpieza (que en versiones recientes delega en CLMN): libera bloqueos, revierte la transacción del proceso muerto, libera recursos |
| **LREG** (*Listener Registration*, 12c+) | **Registra** la instancia y sus servicios en los *listeners* (registro dinámico: `LOCAL_LISTENER`, `REMOTE_LISTENER`; [S10D3](S10D3_PUERTOS_SOCKETS.md), sección 3.3); antes de 12c lo hacía PMON |
| **CLMN** (*Cleanup Main*, 12.2+) y CLnn | Limpieza periódica de procesos y sesiones terminados, delegada desde PMON en procesos auxiliares |

### 2.6. Procesos de diagnóstico y gestión

| Proceso | Función |
| --- | --- |
| **MMON** (*Manageability Monitor*) | Tareas de gestión: toma **instantáneas de AWR**, ejecuta ADDM, genera alertas por umbrales (espacio de tablespaces, métricas), recopila estadísticas de uso; usa esclavos **Mnnn** |
| **MMNL** (*Manageability Monitor Lite*) | Escribe en disco las muestras de **ASH** desde la memoria y calcula métricas |
| **DIAG** | Volcados de diagnóstico y gestión del ADR |
| **DIA0** | Detección de bloqueos colgados (*hangs*) y deadlocks, y su resolución |
| **VKTM** (*Virtual Keeper of Time*) | Proporciona una referencia de tiempo de alta precisión y bajo coste a la instancia |
| **GEN0** | Tareas generales en nombre de otros procesos |
| **PSP0** (*Process Spawner*) | Crea procesos de fondo bajo demanda |
| **MMAN** (*Memory Manager*) | Redimensiona los componentes de memoria (ASMM/AMM; [S18D2](S18D2_SGA_PGA.md)) |
| **RECO** (*Recoverer*) | Resuelve automáticamente las **transacciones distribuidas dudosas** ([S13D4](S13D4_TRANSACCIONES_COMPLEJAS.md), sección 3.3) |
| DBRM | Gestor de recursos (Resource Manager) |
| SMCO y Wnnn | Coordinación de tareas de espacio (asignación anticipada de extensiones, limpieza) |
| AQPC, QMNC y Qnnn | Colas de Advanced Queuing ([S12D4](S12D4_PLSQL_AVANZADO.md), sección 3.3) |
| FBDA | Archivo de Flashback Data Archive |

AWR, ASH y ADDM requieren el **Diagnostics Pack**; MMON y MMNL se ejecutan igualmente, y su comportamiento se controla con `CONTROL_MANAGEMENT_PACK_ACCESS` ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 3.2).

### 2.7. Procesos opcionales frecuentes

| Proceso | Función | Se activa con |
| --- | --- | --- |
| **ARCn** | Copia los grupos de *redo* llenos a los **destinos de archivo** (local, FRA, *standby*) | Modo `ARCHIVELOG`; número según `LOG_ARCHIVE_MAX_PROCESSES` |
| **CJQ0** y **Jnnn** | Coordinador y esclavos de los **trabajos** de `DBMS_SCHEDULER` | `JOB_QUEUE_PROCESSES > 0` |
| Pnnn / PPnn | Servidores de **ejecución en paralelo** | Consultas y DML paralelos; `PARALLEL_MAX_SERVERS` |
| **RVWR** | Escribe los **registros de *flashback*** | Flashback Database activado |
| **CTWR** | Mantiene el archivo de **seguimiento de bloques modificados** (copias incrementales rápidas con RMAN) | Block change tracking activado |
| Data Guard: NSS/TTnn, RFS, MRP0, LSP0, DMON | Transporte de *redo*, recepción en la *standby*, aplicación del *redo*, aplicación lógica, *broker* | Configuración de Data Guard |
| ASM: ASMB, RBAL, ARBn | Comunicación con la instancia ASM, rebalanceo | Almacenamiento en ASM |
| RAC: LMON, LMD, LMSn, LCK0, LMHB | Servicios globales de caché y bloqueos (*Cache Fusion*) | RAC |
| Snnn, Dnnn | Servidores compartidos y despachadores | Servidores compartidos (`SHARED_SERVERS`, `DISPATCHERS`) |
| Nnnn (*connection broker*), Lnnn | DRCP | DRCP activado |

### 2.8. Procesos de servidor

| Modelo | Funcionamiento | Uso |
| --- | --- | --- |
| **Servidor dedicado** (por defecto) | Un proceso por sesión (`oracle<SID> (LOCAL=NO)` para conexiones de red) creado por el *listener* | La mayoría de entornos |
| **Servidor compartido** | Las sesiones se conectan a **despachadores** (Dnnn), que encolan las peticiones para un conjunto de **servidores compartidos** (Snnn); la UGA va a la SGA (*large pool*) | Muchas sesiones con poca actividad (menos común hoy, sustituido por *pools* en las aplicaciones) |
| **DRCP** (*Database Resident Connection Pooling*) | Un *pool* de servidores en la base, gestionado por un *connection broker*; las sesiones toman un servidor mientras lo necesitan | Aplicaciones sin *pool* propio (PHP, *scripts*) con muchas conexiones cortas |

| Límite | Significado |
| --- | --- |
| **`PROCESSES`** | Máximo de procesos del sistema operativo de la instancia (de fondo y de servidor); superarlo produce `ORA-00020: maximum number of processes exceeded` |
| `SESSIONS` | Máximo de sesiones (derivado de `PROCESSES` por defecto); `ORA-00018` al superarlo |
| Límites del SO | `nproc` y descriptores del usuario `oracle` deben ser coherentes ([S18D1](S18D1_INSTALACION_INSTANCIAS.md), sección 2.4) |

### 2.9. Ejecución multihilo

Con **`THREADED_EXECUTION = TRUE`** (12c+), muchos procesos de fondo y los procesos de servidor se ejecutan como **hilos** dentro de un número reducido de procesos del sistema operativo:

| Aspecto | Detalle |
| --- | --- |
| Beneficio | Menos procesos del SO, menos memoria por proceso, cambios de contexto más baratos |
| Procesos que siguen siendo procesos | Algunos críticos (como PMON, DBWn, PSP0, VKTM) se mantienen como procesos independientes |
| Conexiones | El *listener* debe configurarse con `DEDICATED_THROUGH_BROKER_<listener> = ON` para crear hilos en lugar de procesos |
| **Autenticación** | La autenticación del sistema operativo (`/ as sysdba`) **no funciona**: hay que conectarse con contraseña (archivo de contraseñas) |
| Observación | `V$PROCESS` muestra el identificador del hilo (`STID`) y el del proceso del SO (`SPID`) |
| Adopción | Poco habitual en la práctica; se evalúa cuando el número de procesos es un problema |

---

## 3. Arquitectura y componentes

### 3.1. Colaboración entre procesos

```text
 Sesión (proceso de servidor)
   │ modifica bloques en la buffer cache ──────────► bloques sucios ──► DBWn escribe (perezosamente) ──► archivos de datos
   │ genera redo en el redo log buffer
   │ COMMIT ──► LGWR (y LGnn) escribe el redo ──► grupo de redo en línea (todos sus miembros)
   │                                                 │ grupo lleno: log switch
   │                                                 └─► ARCn copia el grupo ──► redo archivado / standby
 CKPT registra el avance del checkpoint en archivos de control y cabeceras de archivos de datos
 SMON recupera la instancia al arrancar tras una caída
 PMON/CLMN limpian los procesos que mueren; LREG registra los servicios en los listeners
 MMON/MMNL recogen estadísticas (AWR/ASH); CJQ0/Jnnn ejecutan trabajos; RECO resuelve transacciones distribuidas
```

### 3.2. Vistas de procesos

| Vista | Contenido |
| --- | --- |
| **`V$PROCESS`** | Todos los procesos: `PID` (de Oracle), **`SPID`** (PID del SO), `PNAME` (nombre del proceso de fondo), `PROGRAM`, memoria PGA, `BACKGROUND` |
| **`V$SESSION`** | Sesiones; `TYPE` (`BACKGROUND`, `USER`); `PADDR` enlaza con `V$PROCESS.ADDR` |
| `V$BGPROCESS` | Catálogo de procesos de fondo y sus descripciones |
| `V$SESSION_WAIT`, `V$SESSION_EVENT` | Esperas de cada sesión (incluidos los procesos de fondo) |
| `V$PROCESS_MEMORY` | Memoria por proceso y categoría |
| `V$SYSTEM_EVENT` | Esperas acumuladas (eventos de LGWR, DBWn, ARCn) |

---

## 4. Funcionamiento interno

### 4.1. Arranque de los procesos

Al arrancar la instancia (`STARTUP NOMOUNT`), se reserva la SGA y se lanzan los procesos de fondo obligatorios; al montar y abrir la base, se activan otros (ARCn si la base está en `ARCHIVELOG`, CJQ0, MMON con sus tareas). El registro de alertas lista los procesos iniciados en cada arranque, y los procesos opcionales y esclavos aparecen y desaparecen según la carga.

### 4.2. Qué ocurre cuando muere un proceso

| Proceso que muere | Consecuencia |
| --- | --- |
| Proceso de **servidor** (sesión) | PMON/CLMN lo detectan, revierten su transacción y liberan sus bloqueos y recursos; el resto de la instancia continúa |
| **Procesos de fondo críticos** (PMON, SMON, DBWn, LGWR, CKPT, LREG y otros) | La **instancia termina** (el registro de alertas muestra, por ejemplo, `PMON (ospid: ...): terminating the instance due to ORA error ...`); al arrancar de nuevo, SMON realiza la **recuperación de la instancia** |
| Procesos no críticos (MMON, CJQ0, esclavos Jnnn, Pnnn, ARCn en algunos casos) | Se **reinician** automáticamente o se registra el error, sin detener la instancia |

Por eso **nunca** se debe terminar un proceso de fondo con `kill` sin saber lo que se hace: terminar un proceso de servidor concreto (por ejemplo, de una sesión colgada) es una operación habitual (preferiblemente con `ALTER SYSTEM KILL/DISCONNECT SESSION`), pero terminar `ora_pmon_<SID>` o `ora_lgwr_<SID>` derriba la instancia.

### 4.3. Recuperación de la instancia por SMON

1. Al abrir la base tras una caída, SMON detecta que no se cerró limpiamente (información de los archivos de control y de las cabeceras).
2. **Aplica el *redo*** de los grupos en línea desde la posición del *checkpoint* (*roll forward*), con procesos esclavos en paralelo.
3. La base se **abre**.
4. Las transacciones no confirmadas se **revierten** en segundo plano (*fast-start parallel rollback*) o bajo demanda ([S11D2](S11D2_ACID.md), sección 4.2).

---

## 5. Conceptos técnicos importantes

### 5.1. Esperas relacionadas con procesos de fondo

| Evento de espera | Proceso implicado | Interpretación |
| --- | --- | --- |
| `log file sync` | LGWR | Latencia de confirmación ([S11D1](S11D1_TRANSACCIONES.md)) |
| `log file parallel write` | LGWR | Rendimiento de escritura del *redo* |
| `log file switch (checkpoint incomplete)` | CKPT/DBWn | El grupo siguiente aún no puede reutilizarse: grupos de *redo* pequeños o pocos, DBWn lento |
| `log file switch (archiving needed)` | ARCn | El archivado no ha terminado: destino lento o lleno (FRA llena: la base se **detiene** hasta liberar espacio) |
| `free buffer waits` | DBWn | DBWn no libera búferes a tiempo |
| `db file parallel write` | DBWn | Rendimiento de escritura de datos |
| `enq: CF - contention` | CKPT y otros | Contención en el archivo de control |

### 5.2. Parámetros relacionados con procesos

| Parámetro | Función |
| --- | --- |
| `PROCESSES`, `SESSIONS` | Límites de procesos y sesiones |
| `DB_WRITER_PROCESSES` | Número de DBWn |
| `FAST_START_MTTR_TARGET` | Objetivo de recuperación (agresividad del *checkpoint* incremental) |
| `LOG_ARCHIVE_MAX_PROCESSES` | Procesos de archivado |
| `JOB_QUEUE_PROCESSES` | Esclavos de trabajos (0 desactiva los trabajos) |
| `PARALLEL_MAX_SERVERS`, `PARALLEL_MIN_SERVERS` | Servidores de ejecución paralela |
| `SHARED_SERVERS`, `DISPATCHERS` | Servidores compartidos |
| `THREADED_EXECUTION` | Ejecución multihilo |
| `FILESYSTEMIO_OPTIONS`, `DISK_ASYNCH_IO` | E/S asíncrona y directa |

### 5.3. Procesos: Oracle frente a PostgreSQL

| Función | Oracle | PostgreSQL |
| --- | --- | --- |
| Proceso principal | (No hay uno único: PMON y otros) | *postmaster* |
| Escritura de datos | DBWn | *Background writer* + *checkpointer* + sesiones |
| Escritura del registro | LGWR (+ LGnn) | *WAL writer* + sesiones al confirmar |
| *Checkpoint* | CKPT (registro) + DBWn (escritura) | *Checkpointer* |
| Recuperación tras caída | SMON | Proceso *startup* |
| Limpieza de procesos muertos | PMON/CLMN | *Postmaster* (reinicia todos los procesos) |
| Archivado | ARCn | *Archiver* |
| Mantenimiento de versiones | No hay equivalente a `VACUUM` (el *undo* se reutiliza) | Autovacuum |
| Trabajos programados | CJQ0/Jnnn | Extensiones (`pg_cron`) |
| Registro en el *listener* | LREG | No aplica (el *postmaster* escucha directamente) |
| Estadísticas de rendimiento | MMON/MMNL (AWR/ASH) | Recolección acumulada en memoria compartida |

---

## 6. Ejemplos ilustrativos

### 6.1. Procesos de fondo desde el sistema operativo

```bash
ps -eo pid,user,cmd | grep -E 'ora_[a-z0-9]+_ERP' | head -20
#  2201 oracle ora_pmon_ERP
#  2203 oracle ora_clmn_ERP
#  2205 oracle ora_psp0_ERP
#  2207 oracle ora_vktm_ERP
#  2211 oracle ora_gen0_ERP
#  2213 oracle ora_mman_ERP
#  2219 oracle ora_dbw0_ERP
#  2221 oracle ora_lgwr_ERP
#  2223 oracle ora_ckpt_ERP
#  2225 oracle ora_lg00_ERP
#  2227 oracle ora_smon_ERP
#  2229 oracle ora_reco_ERP
#  2231 oracle ora_lreg_ERP
#  2235 oracle ora_mmon_ERP
#  2237 oracle ora_mmnl_ERP
#  2251 oracle ora_arc0_ERP
#  2266 oracle ora_cjq0_ERP

ps -eo pid,cmd | grep 'oracleERP (LOCAL=NO)' | wc -l     # procesos de servidor dedicados de red
```

### 6.2. Procesos y sesiones desde la base

```sql
SELECT p.pname, p.spid AS pid_so, s.sid, s.serial#, s.program, s.status,
       ROUND(p.pga_alloc_mem / 1024 / 1024, 1) AS pga_mb
FROM   v$process p
LEFT   JOIN v$session s ON s.paddr = p.addr
WHERE  p.background = 1
ORDER  BY p.pname;

-- Catálogo de procesos de fondo en ejecución
SELECT name, description FROM v$bgprocess WHERE paddr <> '00' ORDER BY name;
```

### 6.3. Encontrar el proceso del SO de una sesión problemática

```sql
SELECT s.sid, s.serial#, s.username, s.program, s.event, p.spid AS pid_so
FROM   v$session s JOIN v$process p ON p.addr = s.paddr
WHERE  s.sid = 412;
```

```sql
-- Preferible a kill -9 del proceso: terminar la sesión desde la base
ALTER SYSTEM DISCONNECT SESSION '412,33107' IMMEDIATE;
```

### 6.4. Esperas de los procesos de fondo

```sql
SELECT event, total_waits, ROUND(time_waited_micro / 1e6) AS segundos,
       ROUND(time_waited_micro / NULLIF(total_waits, 0)) AS us_promedio
FROM   v$system_event
WHERE  event IN ('log file sync', 'log file parallel write', 'db file parallel write',
                 'free buffer waits', 'log file switch (checkpoint incomplete)',
                 'log file switch (archiving needed)')
ORDER  BY time_waited_micro DESC;
```

### 6.5. Recuperación de instancia: objetivo y estimación

```sql
SELECT target_mttr, estimated_mttr, recovery_estimated_ios, actual_redo_blks, target_redo_blks
FROM   v$instance_recovery;
```

`ESTIMATED_MTTR` (segundos) es la duración estimada de la recuperación si la instancia cayera ahora.

### 6.6. Límite de procesos

```sql
SELECT resource_name, current_utilization, max_utilization, limit_value
FROM   v$resource_limit
WHERE  resource_name IN ('processes', 'sessions', 'parallel_max_servers');
```

`MAX_UTILIZATION` cercano a `LIMIT_VALUE` anticipa errores `ORA-00020`.

### 6.7. Caída de un proceso crítico en el registro de alertas (ilustrativo)

```text
2026-12-11T14:22:03.118341-05:00
Errors in file /u01/app/oracle/diag/rdbms/erp/ERP/trace/ERP_lgwr_2221.trc:
ORA-00345: redo log write error block 41022 count 8
ORA-00312: online log 2 thread 1: '/u02/oradata/ERP/redo02a.log'
ORA-27072: File I/O error
...
LGWR (ospid: 2221): terminating the instance due to ORA error 340
Instance terminated by LGWR, pid = 2221
```

Si el grupo hubiera tenido un segundo miembro en otro disco operativo, LGWR habría seguido escribiendo en él y solo habría registrado el fallo del miembro dañado: por eso se multiplexan los miembros de *redo* (Semana 20).

---

## 7. Enfoque profesional DBA

- **Conocer cada proceso de fondo** importante, sus disparadores y su relación con los demás, para interpretar las esperas y los incidentes.
- **Relacionar los eventos de espera** con los procesos implicados (LGWR, DBWn, CKPT, ARCn) y actuar sobre la causa (almacenamiento del *redo*, tamaño y número de grupos, destinos de archivo, E/S asíncrona).
- **Configurar los parámetros** de procesos de forma coherente con la carga y con los límites del sistema operativo (`PROCESSES`, `JOB_QUEUE_PROCESSES`, `PARALLEL_MAX_SERVERS`, `DB_WRITER_PROCESSES`).
- **No terminar procesos de fondo** desde el sistema operativo; terminar sesiones desde la base.
- **Ajustar `FAST_START_MTTR_TARGET`** según el objetivo de tiempo de recuperación.
- **Vigilar** la presencia de los procesos críticos (monitoreo del SO), el uso de recursos (`V$RESOURCE_LIMIT`) y las trazas de los procesos de fondo en el ADR.
- **Elegir el modelo de servidor** (dedicado, compartido, DRCP) según el patrón de conexiones de las aplicaciones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `kill -9` a un proceso de fondo | Caída de la instancia | Nunca; `ALTER SYSTEM KILL/DISCONNECT SESSION` para sesiones |
| `PROCESSES` bajo | `ORA-00020`; nuevas conexiones rechazadas | Dimensionar con margen; pools |
| `PROCESSES` muy alto sin límites del SO acordes | Fallos al crear procesos | `nproc`, memoria |
| *Redo* en almacenamiento lento | `log file sync` alto | Almacenamiento de baja latencia |
| Grupos de *redo* pequeños o pocos | `checkpoint incomplete`, cambios de grupo constantes | Más grupos y mayor tamaño (Semana 20) |
| FRA o destino de archivo lleno | La base se detiene (`archiving needed`) | Vigilar la FRA; política de retención |
| Sin E/S asíncrona | DBWn y LGWR lentos | `FILESYSTEMIO_OPTIONS = SETALL` o ASM |
| `JOB_QUEUE_PROCESSES = 0` olvidado | Trabajos del planificador detenidos | Revisar tras mantenimientos |
| Ejecución multihilo sin conocer sus implicaciones | Pérdida de la autenticación del SO | Planificar el acceso administrativo |
| Trazas de procesos de fondo sin revisar | Problemas no detectados | Revisión del ADR y del registro de alertas |

---

## 9. Resumen conceptual

- Una instancia de Oracle combina la SGA con **procesos** (o hilos): **de servidor** (atienden sesiones: dedicados, compartidos o DRCP) y **en segundo plano** (obligatorios, opcionales y esclavos), listados en `V$BGPROCESS` y `V$PROCESS`.
- **DBWn** escribe perezosamente los bloques sucios (por falta de búferes libres y para avanzar el *checkpoint* incremental), respetando la regla de escritura anticipada; **LGWR** (con **LGnn** desde 12c) escribe el *redo* en cada `COMMIT`, cada tres segundos y con el búfer lleno en un tercio; **CKPT** registra el avance del *checkpoint* en los archivos de control y cabeceras.
- **SMON** realiza la **recuperación de la instancia**; **PMON** (con **CLMN** y CLnn) limpia los procesos que mueren; **LREG** registra los servicios en los *listeners*; **MMON/MMNL** recogen AWR y ASH; **RECO** resuelve transacciones distribuidas; **VKTM**, **DIAG**, **DIA0**, **GEN0**, **PSP0** y **MMAN** dan soporte interno.
- Los opcionales incluyen **ARCn** (archivado), **CJQ0/Jnnn** (trabajos), servidores paralelos, **RVWR**, **CTWR** y los de Data Guard, ASM y RAC.
- La muerte de un **proceso de servidor** se limpia sin afectar a la instancia; la de un **proceso de fondo crítico** la **detiene** (y SMON recupera al arrancar).
- `PROCESSES` y `SESSIONS` limitan los procesos y sesiones (`ORA-00020`); la **ejecución multihilo** (`THREADED_EXECUTION`) reduce procesos a cambio de perder la autenticación del sistema operativo.
- Muchos eventos de espera (`log file sync`, `free buffer waits`, `log file switch ...`) se explican por la interacción con estos procesos.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Process Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/process-architecture.html)
- [Oracle Database 19c — Reference: Background Processes](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/background-processes.html)
- [Oracle Database 19c — Reference: `V$PROCESS`, `V$BGPROCESS`, `V$SESSION`, `V$RESOURCE_LIMIT`, `V$INSTANCE_RECOVERY`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Administrator's Guide: Managing Processes (servidores dedicados y compartidos, DRCP, ejecución multihilo)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-processes.html)
- [Oracle Database 19c — Performance Tuning Guide: Instance Tuning Using Performance Views (eventos de espera)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Backup and Recovery User's Guide: Instance Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c — Reference: `THREADED_EXECUTION`, `DB_WRITER_PROCESSES`, `FAST_START_MTTR_TARGET`, `PROCESSES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

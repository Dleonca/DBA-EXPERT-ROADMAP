# Arranque y parada de Oracle (`STARTUP` y `SHUTDOWN`)

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los estados de la instancia (`NOMOUNT`, `MOUNT`, `OPEN`) y una primera descripción del cierre se presentaron en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (secciones 4.8 y 4.9) y [S3D3](S3D3_INSTANCIA_BASEDATOS.md) (sección 4.1). Este documento estudia el arranque y la parada **en profundidad**: qué ocurre y qué archivos se usan en cada **fase** del arranque; las **opciones** de `STARTUP` (`NOMOUNT`, `MOUNT`, `OPEN`, `READ ONLY`, `RESTRICT`, `FORCE`, `UPGRADE`, `PFILE`) y las transiciones con `ALTER DATABASE MOUNT/OPEN` (incluidas `RESETLOGS` y `READ ONLY`); la **recuperación de la instancia** al abrir; los **modos de parada** (`NORMAL`, `TRANSACTIONAL`, `IMMEDIATE`, `ABORT`) y sus consecuencias; las **sesiones restringidas**, la **inmovilización** (`QUIESCE`) y la **suspensión** (`SUSPEND`); el arranque y la parada en una **CDB** (apertura de las PDB, estados guardados); el **arranque automático** (`dbstart`/`dbshut` con `systemd`, Oracle Restart y `srvctl`); y el **diagnóstico** de los errores de arranque y de las paradas que no terminan. El archivo de parámetros se estudió en [S19D3](S19D3_SPFILE_PFILE.md); el registro de alertas, donde queda todo registrado, se estudia en [S19D5](S19D5_ALERT_LOG.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Arrancar y detener una base Oracle son operaciones frecuentes (parches, mantenimientos del sistema operativo, cambios de parámetros estáticos, conmutaciones) y, a la vez, delicadas:

- Una parada **mal elegida** puede esperar indefinidamente (`SHUTDOWN NORMAL` con sesiones conectadas), cortar trabajo de los usuarios sin necesidad o dejar la base en un estado que obligue a una **recuperación** al arrancar (`SHUTDOWN ABORT`).
- Un **arranque fallido** (archivo de control inaccesible, archivo de datos dañado, parámetro erróneo, memoria insuficiente) exige saber en qué fase se detuvo y por qué.
- Muchas tareas de administración solo pueden hacerse en fases intermedias: recrear archivos de control en `NOMOUNT`, renombrar archivos de datos o activar el modo `ARCHIVELOG` en `MOUNT`, actualizar en modo `UPGRADE`.
- En una CDB, abrir la base no abre necesariamente las PDB.

Oracle ofrece un control fino del arranque (por fases) y de la parada (por modos). El DBA debe dominarlo y conocer el diagnóstico de cada fallo.

---

## 2. Fundamentos y conceptos

### 2.1. Fases del arranque

| Fase | Comando | Qué ocurre | Archivos usados | Operaciones posibles en esta fase |
| --- | --- | --- | --- | --- |
| **`SHUTDOWN`** (instancia inactiva) | — | No hay SGA ni procesos | — | `STARTUP`, `CREATE SPFILE/PFILE` |
| **`NOMOUNT`** | `STARTUP NOMOUNT` | Se leen los **parámetros**, se reserva la **SGA**, se arrancan los **procesos de fondo**, se abren el registro de alertas y las trazas | **SPFILE**/PFILE | Crear la base (`CREATE DATABASE`), recrear o restaurar **archivos de control**, crear una *standby* (RMAN `DUPLICATE`) |
| **`MOUNT`** | `STARTUP MOUNT` o `ALTER DATABASE MOUNT` | Se abren y leen los **archivos de control**: la instancia conoce la estructura física de la base | **Archivos de control** | Renombrar o mover archivos de datos y de *redo*, activar o desactivar **`ARCHIVELOG`** y *Flashback Database*, **recuperación de medios** completa o incompleta, restauraciones de RMAN; base *standby* física aplicando *redo* |
| **`OPEN`** | `STARTUP` o `ALTER DATABASE OPEN` | Se abren los **archivos de datos** y los **grupos de *redo* en línea**; si hace falta, **recuperación de la instancia** | Archivos de datos, *redo* en línea | Funcionamiento normal |

### 2.2. Opciones de `STARTUP`

| Opción | Efecto |
| --- | --- |
| `STARTUP` | Hasta `OPEN` |
| `STARTUP NOMOUNT` / `STARTUP MOUNT` | Hasta esa fase |
| `STARTUP PFILE='ruta'` | Con un PFILE concreto ([S19D3](S19D3_SPFILE_PFILE.md)) |
| **`STARTUP RESTRICT`** | Solo pueden conectarse usuarios con `RESTRICTED SESSION`: mantenimiento sin usuarios |
| **`STARTUP FORCE`** | Equivale a `SHUTDOWN ABORT` seguido de `STARTUP`: para una instancia que no se detiene por otros medios |
| `STARTUP OPEN READ ONLY` | Abrir en solo lectura |
| **`STARTUP UPGRADE`** | Modo de actualización de versión o de aplicación de ciertos parches (solo `SYSDBA`, parámetros ajustados para la actualización) |
| `STARTUP OPEN RECOVER` | Recuperación de medios automática antes de abrir |

### 2.3. `ALTER DATABASE` para avanzar fases

| Sentencia | Uso |
| --- | --- |
| `ALTER DATABASE MOUNT` | De `NOMOUNT` a `MOUNT` (también `MOUNT STANDBY DATABASE`) |
| `ALTER DATABASE OPEN` | De `MOUNT` a `OPEN` |
| `ALTER DATABASE OPEN READ ONLY` | Abrir en solo lectura (incluidas *standby* con Active Data Guard) |
| **`ALTER DATABASE OPEN RESETLOGS`** | Tras una **recuperación incompleta** o con un archivo de control recreado o restaurado: reinicia los números de secuencia del *redo* y crea una nueva **encarnación** de la base (las copias anteriores siguen sirviendo con RMAN, pero conviene hacer una copia nueva) |
| `ALTER DATABASE OPEN UPGRADE` | Abrir en modo de actualización |

No es posible volver de `OPEN` a `MOUNT` o de `MOUNT` a `NOMOUNT` sin detener la instancia (salvo casos específicos como cerrar una base para montarla de nuevo en RAC).

### 2.4. Modos de parada

| Modo | Conexiones nuevas | Sesiones existentes | Transacciones en curso | *Checkpoint* | Siguiente arranque |
| --- | --- | --- | --- | --- | --- |
| **`NORMAL`** (por defecto) | No | **Espera** a que todos los usuarios se desconecten | — | Sí | Sin recuperación |
| **`TRANSACTIONAL`** | No | Desconecta cada sesión al terminar su transacción en curso | **Espera** a que terminen | Sí | Sin recuperación |
| **`IMMEDIATE`** | No | Las desconecta | **Revierte** las no confirmadas | Sí | Sin recuperación |
| **`ABORT`** | No | Termina los procesos de inmediato | No se revierten (quedan pendientes) | **No** | **Recuperación de la instancia** (SMON) |

| Variante | Efecto |
| --- | --- |
| `SHUTDOWN TRANSACTIONAL LOCAL` | En RAC: solo las transacciones de la instancia local |
| `SHUTDOWN ABORT` | No pierde transacciones confirmadas (están en el *redo*), pero el siguiente arranque necesita recuperación y la reversión de lo no confirmado |

### 2.5. Restricción, inmovilización y suspensión

| Operación | Efecto | Uso |
| --- | --- | --- |
| `ALTER SYSTEM ENABLE RESTRICTED SESSION` | Solo los usuarios con `RESTRICTED SESSION` pueden **conectarse** (las sesiones existentes siguen) | Preparar un mantenimiento |
| `ALTER SYSTEM DISABLE RESTRICTED SESSION` | Vuelta a la normalidad | — |
| **`ALTER SYSTEM QUIESCE RESTRICTED`** | Las sesiones que no son de administración quedan **en espera** (no pueden iniciar nuevas transacciones ni operaciones); el DBA trabaja sin interferencias | Operaciones que requieren que no haya actividad (requiere Resource Manager activo) |
| `ALTER SYSTEM UNQUIESCE` | Reanudar | — |
| **`ALTER SYSTEM SUSPEND`** | Detiene la **E/S** de la base (archivos de datos y de control) | Instantáneas del almacenamiento coherentes (con la base en modo de copia) |
| `ALTER SYSTEM RESUME` | Reanudar la E/S | — |
| `V$INSTANCE` (`ACTIVE_STATE`, `DATABASE_STATUS`, `LOGINS`) | Estado de inmovilización, suspensión y restricción | — |

### 2.6. Arranque y parada en una CDB

| Operación | Comportamiento |
| --- | --- |
| `STARTUP` de la CDB | Abre `CDB$ROOT`; `PDB$SEED` en solo lectura; las PDB quedan en **`MOUNTED`** salvo las que tienen **estado guardado** (`SAVE STATE`) o servicios gestionados por Clusterware |
| `ALTER PLUGGABLE DATABASE ALL OPEN` | Abre todas las PDB |
| `ALTER PLUGGABLE DATABASE pdb OPEN [READ ONLY | RESTRICTED | UPGRADE]` | Abre una PDB en un modo |
| `ALTER PLUGGABLE DATABASE pdb CLOSE [IMMEDIATE | ABORT]` | Cierra una PDB (con modos equivalentes a los de la parada) |
| `ALTER PLUGGABLE DATABASE ... SAVE STATE` / `DISCARD STATE` | Guardar o descartar el estado de apertura para el siguiente arranque |
| `SHUTDOWN` de la CDB | Cierra todas las PDB y la CDB |
| `STARTUP` / `SHUTDOWN` desde una PDB (como administrador local) | Abre o cierra **esa PDB** |

### 2.7. Arranque automático

| Mecanismo | Funcionamiento |
| --- | --- |
| **`dbstart`** / **`dbshut`** (`$ORACLE_HOME/bin`) | Arrancan y detienen las instancias marcadas con `Y` en `/etc/oratab` (y el *listener* del *home*); `dbshut` usa `SHUTDOWN IMMEDIATE` |
| Unidad de **`systemd`** propia | Llama a `dbstart`/`dbshut` como usuario `oracle` en el arranque y apagado del servidor; necesita tiempos de parada suficientes y dependencias de montajes ([S14D4](S14D4_PG_CTL_SYSTEMD.md), sección 5.4, para el equivalente en PostgreSQL) |
| **Oracle Restart** | Con Grid Infrastructure para servidor independiente: la base, el *listener*, ASM y los servicios son **recursos** que se arrancan y detienen en el orden correcto y se reinician si fallan; se gestionan con **`srvctl`** (`srvctl start database -db ERP`, `srvctl stop database -db ERP -stopoption immediate`) |
| RAC | Oracle Clusterware con `srvctl` |

Cuando una base está registrada en Oracle Restart o Clusterware, se arranca y detiene con **`srvctl`** (para que el gestor conozca el estado y no intente "recuperarla"), igual que una base de PostgreSQL gestionada por `systemd` se controla con `systemctl`.

---

## 3. Arquitectura y componentes

### 3.1. Comprobaciones en cada fase

| Fase | Comprobaciones | Errores típicos |
| --- | --- | --- |
| `NOMOUNT` | Archivo de parámetros encontrado y válido; memoria disponible; recursos del SO (semáforos, memoria compartida, páginas enormes) | `ORA-01078: failure in processing system parameters` + `LRM-00109: could not open parameter file`; `ORA-00845: MEMORY_TARGET not supported on this system` (`/dev/shm` insuficiente con AMM); `ORA-27102: out of memory`; `ORA-00821`/`ORA-00824` (valores de memoria incoherentes) |
| `MOUNT` | Todos los archivos de control de `CONTROL_FILES` accesibles e **idénticos**; nombre de la base coherente; base no montada por otra instancia (sin RAC) | `ORA-00205: error in identifying control file`; `ORA-00202`, `ORA-27037` (archivo inexistente o permisos) |
| `OPEN` | Todos los archivos de datos en línea accesibles y **coherentes** con el archivo de control (SCN de *checkpoint*); grupos de *redo* accesibles | `ORA-01157: cannot identify/lock data file`; `ORA-01110`; **`ORA-01113: file needs media recovery`**; `ORA-00313`/`ORA-00312` (*redo*); `ORA-01589: must use RESETLOGS or NORESETLOGS option` |

### 3.2. Recuperación de la instancia al abrir

Tras un `SHUTDOWN ABORT`, una caída de la instancia o un corte de energía:

1. Al abrir, Oracle detecta que los archivos de datos no se cerraron limpiamente (información del archivo de control y de las cabeceras).
2. **SMON** aplica el *redo* de los grupos en línea desde la posición del *checkpoint* (*roll forward*), incluido el *redo* del *undo* ([S11D2](S11D2_ACID.md), sección 4.2).
3. La base se **abre**.
4. Las transacciones no confirmadas se revierten en segundo plano (*fast-start parallel rollback*).

La duración de la recuperación depende del *redo* que haya que aplicar, controlado por `FAST_START_MTTR_TARGET` ([S18D3](S18D3_PROCESOS_BACKGROUND.md), sección 2.4).

### 3.3. Qué hace una parada `IMMEDIATE`

1. Se impiden las conexiones nuevas.
2. Se interrumpen las sentencias en curso y se **revierten** las transacciones no confirmadas (puede tardar si hay transacciones grandes).
3. Se desconectan las sesiones.
4. Se cierra la base: *checkpoint* completo (DBWn escribe todos los bloques sucios), se cierran los archivos de datos y de *redo*.
5. Se desmonta (se cierran los archivos de control).
6. Se detiene la instancia (procesos y SGA).

El registro de alertas muestra cada paso; si la parada se alarga, indica qué espera (por ejemplo, `SHUTDOWN: waiting for active calls to complete`, o la reversión de una transacción grande).

---

## 4. Funcionamiento interno

### 4.1. Una parada que no termina

| Situación | Causa | Actuación |
| --- | --- | --- |
| `SHUTDOWN NORMAL` no avanza | Sesiones conectadas (pools de las aplicaciones) | Usar `IMMEDIATE` |
| `SHUTDOWN TRANSACTIONAL` no avanza | Transacciones abiertas sin terminar | `IMMEDIATE` |
| `SHUTDOWN IMMEDIATE` tarda mucho | Reversión de transacciones grandes; trabajos del planificador; procesos que no responden | Revisar el registro de alertas y `V$TRANSACTION` (`USED_UREC` decreciente); esperar si es una reversión; si no progresa, `SHUTDOWN ABORT` |
| `SHUTDOWN ABORT` necesario | Instancia colgada | `SHUTDOWN ABORT` seguido de `STARTUP` (recuperación automática) y, si se quiere dejar la base cerrada limpiamente, `STARTUP RESTRICT` + `SHUTDOWN IMMEDIATE` |

Una práctica habitual antes de una parada planificada: avisar a los usuarios, detener los trabajos (`JOB_QUEUE_PROCESSES = 0` o deshabilitar las ventanas), drenar los servicios (en RAC), ejecutar un `ALTER SYSTEM CHECKPOINT` para acortar la parada y usar `SHUTDOWN IMMEDIATE`.

### 4.2. Encarnaciones y `RESETLOGS`

`OPEN RESETLOGS` crea una nueva **encarnación** de la base: la secuencia del *redo* vuelve a 1 y se registra en el archivo de control (`V$DATABASE_INCARNATION`). Es necesario tras una recuperación incompleta (a un punto en el tiempo), tras restaurar un archivo de control de copia de seguridad, o al activar una *standby*. RMAN gestiona las copias de encarnaciones anteriores, pero conviene realizar una copia completa tras un `RESETLOGS`.

---

## 5. Conceptos técnicos importantes

### 5.1. Qué modo de parada usar

| Situación | Modo |
| --- | --- |
| Mantenimiento planificado | **`IMMEDIATE`** (tras avisar y drenar) |
| Esperar a que terminen las transacciones en curso (sistemas sin sesiones persistentes) | `TRANSACTIONAL` |
| Entornos de pruebas sin usuarios | `NORMAL` o `IMMEDIATE` |
| Instancia colgada o `IMMEDIATE` que no progresa | `ABORT` (y arranque con recuperación) |
| Antes de una copia en frío | `IMMEDIATE` (nunca `ABORT`, que deja la base inconsistente) |
| Reinicio rápido de una instancia problemática | `STARTUP FORCE` |

### 5.2. Errores de arranque y su diagnóstico

| Error | Fase | Causa | Primera acción |
| --- | --- | --- | --- |
| `ORA-01078` + `LRM-00109` | `NOMOUNT` | No se encuentra el archivo de parámetros (SID incorrecto, *home* incorrecto, archivo inexistente) | Comprobar `ORACLE_SID`, `ORACLE_HOME`, el directorio de parámetros |
| `ORA-00845` | `NOMOUNT` | `MEMORY_TARGET` con `/dev/shm` insuficiente | Ampliar `/dev/shm` o pasar a ASMM |
| `ORA-27102: out of memory` | `NOMOUNT` | Memoria del SO, límites de memoria compartida o páginas enormes insuficientes (`USE_LARGE_PAGES = ONLY`) | Revisar parámetros del kernel, `nr_hugepages`, memoria |
| `ORA-00205` | `MOUNT` | Archivo de control inaccesible | Registro de alertas (indica cuál); permisos, montajes, multiplexación |
| `ORA-01157`, `ORA-01110` | `OPEN` | Archivo de datos inexistente o inaccesible | Restaurar/recuperar el archivo; o dejarlo fuera de línea si no es crítico |
| `ORA-01113` | `OPEN` | Archivo de datos restaurado que necesita recuperación | `RECOVER DATAFILE` (RMAN) |
| `ORA-00313`, `ORA-00312` | `OPEN` | Miembro de *redo* inaccesible | Si quedan otros miembros, recrear el perdido; si no, procedimientos de recuperación |
| `ORA-01589` | `OPEN` | Tras una recuperación incompleta | `ALTER DATABASE OPEN RESETLOGS` |
| `ORA-01034: ORACLE not available` (en el cliente) | — | La instancia no está arrancada (o el cliente usa otro SID/*home*) | Comprobar la instancia y el entorno |

### 5.3. Arranque y parada: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Fases | `NOMOUNT` → `MOUNT` → `OPEN` (operaciones posibles en cada una) | Arranque único |
| Herramienta | SQL*Plus (`STARTUP`/`SHUTDOWN`), `srvctl` | `pg_ctl`, `systemctl` ([S14D4](S14D4_PG_CTL_SYSTEMD.md)) |
| Modos de parada | `NORMAL`, `TRANSACTIONAL`, `IMMEDIATE`, `ABORT` | *smart*, *fast*, *immediate* |
| Equivalencias | `IMMEDIATE` ≈ *fast*; `ABORT` ≈ *immediate*; `NORMAL` ≈ *smart* | — |
| Recuperación tras caída | SMON (*roll forward* + *roll back*) | Proceso *startup* (solo *redo*) |
| Mantenimiento sin usuarios | `STARTUP RESTRICT`, `RESTRICTED SESSION`, `QUIESCE` | `pg_hba.conf`, límites de conexión |
| "Bases" dentro de la instancia | PDB con apertura independiente | Bases siempre disponibles con el clúster |

---

## 6. Ejemplos ilustrativos

### 6.1. Arranque por fases

```sql
SQL> STARTUP NOMOUNT
ORACLE instance started.
Total System Global Area 1.6106E+11 bytes
Fixed Size                 30144520 bytes
Variable Size            1.6267E+10 bytes
Database Buffers         1.4441E+11 bytes
Redo Buffers              360239104 bytes

SQL> ALTER DATABASE MOUNT;
Database altered.

SQL> SELECT status FROM v$instance;          -- MOUNTED
SQL> ALTER DATABASE ARCHIVELOG;              -- operación que exige MOUNT
SQL> ALTER DATABASE OPEN;
Database altered.

SQL> ALTER PLUGGABLE DATABASE ALL OPEN;
SQL> SHOW PDBS
```

### 6.2. Estado de la instancia y la base

```sql
SELECT instance_name, status, database_status, active_state, logins, startup_time FROM v$instance;
SELECT name, open_mode, database_role, log_mode FROM v$database;
SELECT name, open_mode, restricted FROM v$pdbs;
```

```text
INSTANCE_NAME STATUS DATABASE_STATUS ACTIVE_STATE LOGINS     STARTUP_TIME
------------- ------ --------------- ------------ ---------- -------------------
ERP           OPEN   ACTIVE          NORMAL       ALLOWED    2026-12-11 06:02:14
```

### 6.3. Parada planificada

```sql
-- Preparación
ALTER SYSTEM SET job_queue_processes = 0 SCOPE = MEMORY;     -- sin nuevos trabajos
ALTER SYSTEM CHECKPOINT;                                      -- acortar el checkpoint de cierre
SHUTDOWN IMMEDIATE
```

```text
Database closed.
Database dismounted.
ORACLE instance shut down.
```

### 6.4. Mantenimiento en modo restringido

```sql
STARTUP RESTRICT
-- ... tareas de mantenimiento sin usuarios ...
ALTER SYSTEM DISABLE RESTRICTED SESSION;    -- abrir a los usuarios sin reiniciar

-- O con la base ya abierta:
ALTER SYSTEM ENABLE RESTRICTED SESSION;
SELECT logins FROM v$instance;              -- RESTRICTED
```

### 6.5. Instancia colgada

```sql
SHUTDOWN ABORT
STARTUP                         -- SMON realiza la recuperación de la instancia
-- Opcional, para dejarla cerrada limpiamente antes de una copia en frío:
SHUTDOWN IMMEDIATE
```

```text
# Registro de alertas al arrancar tras ABORT (ilustrativo)
Beginning crash recovery of 1 threads
 parallel recovery started with 16 processes
Started redo scan
Completed redo scan
 read 1203311 KB redo, 412233 data blocks need recovery
...
Completed crash recovery at
 Thread 1: RBA 4522.188211.16, nab 188211, scn 0x0000000123456789
Starting background process SMCO
...
SMON: enabling tx recovery
```

### 6.6. Arranque y parada con Oracle Restart

```bash
srvctl status database -db ERP -verbose
srvctl stop database -db ERP -stopoption immediate
srvctl start database -db ERP -startoption open
srvctl start database -db ERP -startoption "read only"
srvctl config database -db ERP          # SPFILE, home, opciones de arranque, PDB y servicios
```

### 6.7. Unidad de `systemd` con `dbstart`/`dbshut` (esquema)

```ini
# /etc/systemd/system/oracle-db.service
[Unit]
Description=Oracle Database (dbstart/dbshut)
After=network-online.target
RequiresMountsFor=/u01 /u02 /u03

[Service]
Type=forking
User=oracle
Group=oinstall
Environment=ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_19_25
ExecStart=/u01/app/oracle/product/19.0.0/dbhome_19_25/bin/dbstart /u01/app/oracle/product/19.0.0/dbhome_19_25
ExecStop=/u01/app/oracle/product/19.0.0/dbhome_19_25/bin/dbshut /u01/app/oracle/product/19.0.0/dbhome_19_25
RemainAfterExit=yes
TimeoutStopSec=30min
LimitMEMLOCK=infinity
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

Esquema orientativo: `TimeoutStopSec` debe dar tiempo a `SHUTDOWN IMMEDIATE` (reversiones y *checkpoint*), y `LimitMEMLOCK` es necesario para las páginas enormes.

### 6.8. Abrir tras una recuperación incompleta

```text
RMAN> RUN {
        SET UNTIL TIME "TO_DATE('2026-12-11 09:00:00','YYYY-MM-DD HH24:MI:SS')";
        RESTORE DATABASE;
        RECOVER DATABASE;
      }
RMAN> ALTER DATABASE OPEN RESETLOGS;
```

```sql
SELECT incarnation#, resetlogs_change#, resetlogs_time, status FROM v$database_incarnation;
```

---

## 7. Enfoque profesional DBA

- **Conocer las fases** del arranque, qué archivos usa cada una y qué operaciones exige cada fase (`NOMOUNT` para archivos de control y creación, `MOUNT` para archivado, renombrado y recuperación de medios).
- **Elegir el modo de parada**: `IMMEDIATE` como estándar, tras avisar, detener trabajos y ejecutar un *checkpoint*; `ABORT` solo ante instancias colgadas, sabiendo que implica recuperación.
- **Diagnosticar los fallos de arranque** por fase con el registro de alertas y los errores típicos (`ORA-01078`, `ORA-00845`, `ORA-27102`, `ORA-00205`, `ORA-01157`, `ORA-01113`).
- **Gestionar las PDB** en el arranque (estados guardados, servicios) y abrirlas o cerrarlas de forma independiente.
- **Usar el mecanismo de gestión adecuado**: `srvctl` con Oracle Restart y RAC; `dbstart`/`dbshut` con `systemd` en servidores sin Grid Infrastructure.
- **Usar las herramientas de mantenimiento** (`RESTRICT`, `QUIESCE`, `SUSPEND`) cuando la tarea lo requiera.
- **Documentar los procedimientos** de parada y arranque de cada sistema (dependencias con aplicaciones, réplicas, trabajos) y registrar cada intervención.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `SHUTDOWN NORMAL` con pools de conexiones | La parada no termina nunca | `IMMEDIATE` |
| `SHUTDOWN ABORT` como costumbre | Recuperación en cada arranque; riesgo si se combina con copias en frío | Solo en emergencias |
| Copia en frío tras `ABORT` | Copia inconsistente | `IMMEDIATE` antes de la copia |
| Arrancar con `sqlplus` una base gestionada por Oracle Restart | Estado desconocido para el gestor | `srvctl` |
| `TimeoutStopSec` corto en `systemd` | `SIGKILL` durante la parada: recuperación al arrancar | Tiempo suficiente |
| PDB sin estado guardado | PDB en `MOUNTED` tras reiniciar: aplicación sin servicio | `SAVE STATE` o servicios de Clusterware |
| `ORACLE_SID` o `ORACLE_HOME` incorrectos | `ORA-01078`, `ORA-01034`, o arrancar otra instancia | `oraenv` |
| AMM con `/dev/shm` pequeño | `ORA-00845` | ASMM o ampliar `/dev/shm` |
| `OPEN RESETLOGS` sin copia posterior | Ventana sin copia válida de la nueva encarnación | Copia completa tras abrir |
| Trabajos del planificador activos durante la parada | Parada más lenta; trabajos interrumpidos | Detenerlos antes |

---

## 9. Resumen conceptual

- El arranque de Oracle tiene **fases**: **`NOMOUNT`** (parámetros, SGA y procesos), **`MOUNT`** (archivos de control) y **`OPEN`** (archivos de datos y *redo*, con recuperación de la instancia si hace falta); cada fase permite operaciones concretas y tiene errores característicos.
- `STARTUP` admite `NOMOUNT`, `MOUNT`, `RESTRICT`, `FORCE`, `UPGRADE`, `READ ONLY` y `PFILE`; `ALTER DATABASE MOUNT/OPEN` avanza fases, y **`OPEN RESETLOGS`** crea una nueva **encarnación** tras una recuperación incompleta.
- Los **modos de parada** son **`NORMAL`** (espera a las sesiones), **`TRANSACTIONAL`** (espera a las transacciones), **`IMMEDIATE`** (revierte y cierra limpiamente: el estándar) y **`ABORT`** (sin *checkpoint*; recuperación al arrancar).
- **`RESTRICTED SESSION`**, **`QUIESCE`** y **`SUSPEND`** permiten mantenimientos sin usuarios, sin actividad o sin E/S.
- En una **CDB**, las PDB se abren y cierran de forma independiente; `SAVE STATE` conserva su apertura entre reinicios.
- El **arranque automático** se hace con `dbstart`/`dbshut` (con `systemd`) o con **Oracle Restart** y **`srvctl`**, que debe usarse cuando la base está registrada.
- El **registro de alertas** documenta cada fase y es la herramienta principal para diagnosticar arranques fallidos y paradas lentas.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Starting Up and Shutting Down](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/starting-up-and-shutting-down.html)
- [Oracle Database 19c — SQL*Plus User's Guide and Reference: STARTUP y SHUTDOWN](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database 19c — SQL Language Reference: ALTER DATABASE (`MOUNT`, `OPEN`, `RESETLOGS`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-DATABASE.html)
- [Oracle Database 19c — SQL Language Reference: ALTER SYSTEM (`ENABLE RESTRICTED SESSION`, `QUIESCE`, `SUSPEND`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html)
- [Oracle Database 19c — Multitenant Administrator's Guide: Modifying the Open Mode of PDBs](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database 19c — Administrator's Guide: Configuring Automatic Restart of an Oracle Database (Oracle Restart, `srvctl`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/configuring-automatic-restart-of-an-oracle-database.html)
- [Oracle Database 19c — Database Installation Guide for Linux: Automating Shutdown and Startup (`dbstart`, `dbshut`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/)
- [Oracle Database 19c — Error Messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)

# Archivos físicos de Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** una primera descripción de los archivos de datos, de control, de *redo* en línea y archivado, y temporales se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.3). Este documento ofrece el **mapa completo de los archivos** que forman y rodean a una base Oracle, con el criterio de un administrador: los **archivos de la base de datos** (de datos, temporales, de control, *redo* en línea, *redo* archivado) y lo que contiene su cabecera; los **archivos de la instancia y de configuración** (SPFILE y PFILE, archivo de contraseñas, `oratab`, archivos de red); los **archivos de diagnóstico** del **ADR** (registro de alertas, trazas, incidentes) y de **auditoría**; los archivos de **recuperación** (área de recuperación rápida, piezas de copia de RMAN, seguimiento de bloques modificados, registros de *flashback*); los **almacenes de claves** (*wallets*); las **opciones de almacenamiento** (sistema de archivos, **ASM**, **OMF**) y la nomenclatura; las vistas para inventariar los archivos; y qué ocurre si se **pierde** cada tipo de archivo. Los detalles de administración de tablespaces, archivos de datos, archivos de control, *redo* y *undo* se estudian en la Semana 20, y los archivos de parámetros, el arranque y el registro de alertas, en la Semana 19. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai** en Linux.

---

## 1. Introducción

Una base de datos Oracle es, físicamente, un conjunto de **archivos** con funciones muy distintas. Algunos **son** la base de datos (sin ellos no existe), otros **configuran** la instancia que la abre, otros **registran** lo que ocurre (diagnóstico, auditoría) y otros sirven para **recuperarla** (copias, *redo* archivado).

Conocer este mapa es imprescindible para:

- **Proteger** lo crítico: qué archivos deben multiplexarse, copiarse, replicarse o guardarse fuera del servidor.
- **Recuperar**: saber qué hacer si se pierde un archivo de control, un miembro de *redo*, un archivo de datos de `SYSTEM` o de un tablespace de usuario.
- **Diagnosticar**: dónde están el registro de alertas y las trazas de cada proceso.
- **Gestionar el espacio**: archivos de datos que crecen, *redo* archivado que llena el área de recuperación, trazas y auditoría que llenan el disco.
- **Operar con seguridad**: el archivo de contraseñas, los *wallets* y los archivos de red contienen credenciales o configuración de seguridad.

---

## 2. Fundamentos y conceptos

### 2.1. Archivos de la base de datos

| Tipo | Contenido | Imprescindible | Detalle en |
| --- | --- | --- | --- |
| **Archivos de datos** (*data files*) | Bloques de los segmentos (tablas, índices, *undo*, diccionario) de un tablespace | Sí (los de `SYSTEM`, `SYSAUX`, *undo* son críticos; los de tablespaces de usuario, para sus datos) | Semana 20 |
| **Archivos temporales** (*temp files*) | Segmentos temporales de ordenaciones y tablas temporales globales | No contienen datos persistentes: se pueden **recrear** | Semana 20 |
| **Archivos de control** (*control files*) | Estructura física de la base: nombre, `DBID`, ubicación de los archivos de datos y de *redo*, información de *checkpoint*, historial de *redo* archivado, registros de RMAN | **Sí**: sin al menos uno válido, la base no se monta | Semana 20 |
| ***Redo* en línea** (*online redo log*) | Registro circular de todos los cambios, en grupos con uno o varios **miembros** idénticos | **Sí** para la recuperación de la instancia | Semana 20 |
| ***Redo* archivado** (*archived redo log*) | Copias de los grupos de *redo* llenos (modo `ARCHIVELOG`) | Para la recuperación de medios y Data Guard | Semana 20 |

### 2.2. Cabecera de los archivos de datos

Cada archivo de datos tiene una **cabecera** con información que Oracle compara con la del archivo de control:

| Información | Uso |
| --- | --- |
| `DBID` y nombre de la base | Comprobar que el archivo pertenece a esta base |
| Número de archivo (absoluto y relativo) y tablespace | Identificación |
| **SCN del *checkpoint*** del archivo | Saber si el archivo está al día o necesita recuperación |
| Estado (en línea, fuera de línea, en copia en caliente) | — |
| Formato de bloque, tamaño | — |

Al abrir la base, si el SCN de la cabecera de un archivo es anterior al registrado en el archivo de control (porque se restauró de una copia), Oracle exige **recuperación de medios** de ese archivo (`ORA-01113: file needs media recovery`). `V$DATAFILE_HEADER` muestra esta información.

### 2.3. Archivos de la instancia y de configuración

| Archivo | Ubicación habitual | Contenido |
| --- | --- | --- |
| **SPFILE** (`spfile<SID>.ora`) | `$ORACLE_HOME/dbs`, `ORACLE_BASE_CONFIG/dbs` o ASM | Parámetros de inicialización en formato binario, modificables con `ALTER SYSTEM` (Semana 19) |
| PFILE (`init<SID>.ora`) | Igual | Parámetros en texto; uso puntual (creación, recuperación) |
| **Archivo de contraseñas** (`orapw<SID>`) | Igual o ASM | Verificadores de contraseña de los usuarios con privilegios administrativos ([S18D1](S18D1_INSTALACION_INSTANCIAS.md), sección 4.3) |
| `/etc/oratab` | Sistema | SID → *home* y arranque automático |
| `/etc/oraInst.loc` | Sistema | Ubicación del inventario central |
| **Archivos de red** (`listener.ora`, `sqlnet.ora`, `tnsnames.ora`) | `$ORACLE_HOME/network/admin`, `ORACLE_BASE_HOME/network/admin` o `TNS_ADMIN` | Configuración del *listener*, del cliente y de la seguridad de red ([S10D3](S10D3_PUERTOS_SOCKETS.md), [S10D5](S10D5_TLS_CERTIFICADOS.md)) |
| Archivo de bloqueo de la instancia (`lk<DB_NAME>`) | `$ORACLE_HOME/dbs` | Evita que dos instancias monten la misma base (sin RAC) |
| `hc_<SID>.dat` | `$ORACLE_HOME/dbs` | Datos de comprobación de salud |

### 2.4. Archivos de diagnóstico: el ADR

El **ADR** (*Automatic Diagnostic Repository*) es la estructura de directorios donde Oracle guarda toda la información de diagnóstico, bajo **`DIAGNOSTIC_DEST`** (por defecto `ORACLE_BASE`):

```text
$ORACLE_BASE/diag/
└── rdbms/
    └── <db_unique_name>/            (en minúsculas)
        └── <instance_name>/         (ADR home de la instancia)
            ├── alert/               log.xml: registro de alertas en XML
            ├── trace/               alert_<SID>.log (texto) y trazas de procesos: <SID>_<proceso>_<pid>.trc
            ├── incident/            un directorio por incidente crítico (volcados, trazas)
            ├── cdump/               volcados de núcleo
            ├── hm/                  informes del Health Monitor
            ├── incpkg/, sweep/, stage/, metadata/, lck/
            └── ...
    tnslsnr/<host>/<listener>/       ADR del listener (registro y trazas)
    asm/, crs/, clients/ ...
```

| Elemento | Contenido |
| --- | --- |
| **Registro de alertas** (`alert_<SID>.log`) | Cronología de la instancia: arranques y paradas, cambios de parámetros, cambios de grupo de *redo*, errores internos (`ORA-00600`, `ORA-07445`), problemas de espacio, operaciones administrativas (Semana 19) |
| **Trazas** (`.trc`, `.trm`) | Archivos por proceso: errores, volcados, trazas de sesiones (10046, [S13D1](S13D1_SQL_TUNING_BASICO.md)) |
| **Incidentes** | Ante un error crítico, Oracle crea un incidente con toda la información y lo agrupa por **problema** |
| **`adrci`** | Utilidad para consultar el ADR (`show alert`, `show incident`), empaquetar incidentes para Soporte (`ips pack`) y **purgar** información antigua (políticas de retención `SHORTP_POLICY`, `LONGP_POLICY`) |
| `V$DIAG_INFO` | Rutas del ADR de la instancia actual (incluido el archivo de traza de la sesión) |

### 2.5. Archivos de auditoría

| Tipo | Ubicación | Contenido |
| --- | --- | --- |
| Auditoría **obligatoria** del SO | `AUDIT_FILE_DEST` (por defecto `$ORACLE_BASE/admin/<db_unique_name>/adump`) | Conexiones con privilegios administrativos (`SYSDBA`, `SYSOPER`...), arranques y paradas: se escribe **siempre**, incluso con la base cerrada |
| **Auditoría unificada** | Tabla interna en `SYSAUX` (`UNIFIED_AUDIT_TRAIL`); en caso de no poder escribir en la base, archivos de respaldo (`.bin`) en el directorio de auditoría | Políticas de auditoría (Semana 21) |

Los archivos de `adump` pueden acumularse en grandes cantidades (cada conexión `SYSDBA`, incluidas las de herramientas de monitoreo, genera uno): requieren limpieza periódica (`DBMS_AUDIT_MGMT` o tareas del sistema).

### 2.6. Archivos de recuperación

| Archivo | Ubicación | Función |
| --- | --- | --- |
| **Área de recuperación rápida** (FRA) | `DB_RECOVERY_FILE_DEST` con un tamaño máximo `DB_RECOVERY_FILE_DEST_SIZE` | Ubicación gestionada por Oracle para *redo* archivado, copias de RMAN, copias de archivos de control, registros de *flashback*, miembros multiplexados; Oracle elimina los archivos que ya no necesita según la política de retención |
| **Piezas de copia de RMAN** (*backup pieces*) y copias de imagen | FRA, disco o cinta (mediante una capa de gestión de medios) | Copias de seguridad |
| **Archivo de seguimiento de bloques modificados** (*block change tracking*) | `DB_CREATE_FILE_DEST` o ruta indicada | Registra qué bloques cambiaron para acelerar las copias incrementales (CTWR; [S18D3](S18D3_PROCESOS_BACKGROUND.md)) |
| **Registros de *flashback*** | FRA | Imágenes anteriores de bloques para *Flashback Database* (RVWR) |
| Copia automática del archivo de control y del SPFILE | FRA o ruta configurada en RMAN | Recuperación del archivo de control |

Si la FRA se **llena** y no hay archivos eliminables, el archivado se detiene y la base deja de aceptar cambios hasta que se libere espacio ([S18D3](S18D3_PROCESOS_BACKGROUND.md), sección 5.1).

### 2.7. Almacenes de claves (*wallets*)

| Almacén | Contenido |
| --- | --- |
| Almacén de claves de **TDE** | Claves maestras del cifrado transparente de datos (`WALLET_ROOT/tde`) |
| *Wallet* de TLS | Certificados del servidor y CA de confianza ([S10D5](S10D5_TLS_CERTIFICADOS.md)) |
| Almacén de credenciales externas | Credenciales para conexiones sin contraseña en *scripts* (`mkstore`, *Secure External Password Store*) |

Perder el almacén de claves de TDE significa **perder el acceso a los datos cifrados**, incluso con copias de seguridad: debe protegerse y copiarse por separado.

### 2.8. Opciones de almacenamiento

| Opción | Descripción |
| --- | --- |
| **Sistema de archivos** | Archivos en XFS/ext4 (o NFS con Direct NFS), con E/S asíncrona y directa (`FILESYSTEMIO_OPTIONS = SETALL`) |
| **ASM** (*Automatic Storage Management*) | Gestor de volúmenes y sistema de archivos de Oracle (con Grid Infrastructure): **grupos de discos** (`+DATA`, `+FRA`, `+RECO`) que reparten los datos entre discos (*striping*) y opcionalmente los replican (*mirroring*: redundancia normal o alta); los archivos tienen nombres como `+DATA/ERP/DATAFILE/users.271.1150123456`; se administran con `asmcmd` y la instancia ASM |
| **OMF** (*Oracle Managed Files*) | Oracle crea, nombra y elimina los archivos automáticamente en los destinos configurados: `DB_CREATE_FILE_DEST` (archivos de datos, temporales, control y *redo*), `DB_CREATE_ONLINE_LOG_DEST_n` (control y *redo* multiplexados), `DB_RECOVERY_FILE_DEST` |
| Exadata, almacenamiento en la nube | Variantes especializadas (celdas de almacenamiento, servicios gestionados) |

Con OMF (habitual con ASM), los comandos no indican nombres de archivo (`CREATE TABLESPACE ventas;`, `ALTER TABLESPACE ventas ADD DATAFILE;`), y al eliminar un tablespace sus archivos se borran automáticamente.

---

## 3. Arquitectura y componentes

### 3.1. Mapa de archivos de una base en sistema de archivos (OFA)

```text
/u01/app/oracle/                                    ORACLE_BASE
├── product/19.0.0/dbhome_19_25/                    ORACLE_HOME (binarios)
│   ├── dbs/                                        spfileERP.ora, orapwERP, lkERP (si el home no es de solo lectura)
│   └── network/admin/                              listener.ora, sqlnet.ora, tnsnames.ora
├── dbs/                                            ORACLE_BASE_CONFIG (homes de solo lectura)
├── homes/<home>/network/admin/                     ORACLE_BASE_HOME (homes de solo lectura)
├── admin/ERP/adump/                                auditoría del SO
├── diag/rdbms/erp/ERP/{alert,trace,incident,...}   ADR
└── admin/tde/ o wallet/                            almacenes de claves (WALLET_ROOT)
/u02/oradata/ERP/                                   archivos de datos, temporales, control01, redo (miembros a)
│   ├── system01.dbf, sysaux01.dbf, undotbs01.dbf, users01.dbf, temp01.dbf
│   ├── control01.ctl
│   ├── redo01a.log, redo02a.log, redo03a.log
│   └── ERPPDB/ system01.dbf, sysaux01.dbf, users01.dbf ...       (archivos de cada PDB)
/u03/fra/ERP/                                       FRA: archivelog/, backupset/, autobackup/, flashback/, control02.ctl, redo (miembros b)
```

### 3.2. Vistas para inventariar los archivos

| Vista | Contenido |
| --- | --- |
| `DBA_DATA_FILES` / **`V$DATAFILE`** | Archivos de datos: nombre, tablespace, tamaño, crecimiento automático, estado |
| `DBA_TEMP_FILES` / `V$TEMPFILE` | Archivos temporales |
| **`V$CONTROLFILE`** | Archivos de control |
| **`V$LOG`**, **`V$LOGFILE`** | Grupos de *redo* y sus miembros |
| **`V$ARCHIVED_LOG`** | *Redo* archivado (según el archivo de control) |
| `V$DATAFILE_HEADER` | Información de las cabeceras |
| **`V$RECOVERY_FILE_DEST`**, `V$RECOVERY_AREA_USAGE` | Uso de la FRA por tipo de archivo |
| `V$BACKUP_PIECE`, `V$RMAN_BACKUP_JOB_DETAILS` | Copias de RMAN |
| `V$BLOCK_CHANGE_TRACKING` | Archivo de seguimiento de bloques |
| `V$FLASHBACK_DATABASE_LOG` | Registros de *flashback* |
| `V$PARAMETER` (`spfile`, `control_files`, `diagnostic_dest`, `audit_file_dest`, `db_create_file_dest`, `db_recovery_file_dest`, `wallet_root`) | Ubicaciones configuradas |
| **`V$DIAG_INFO`** | Rutas del ADR |
| `V$PWFILE_USERS` | Usuarios del archivo de contraseñas |
| `CDB_DATA_FILES` | Archivos de datos de todos los contenedores (desde la raíz) |

---

## 4. Funcionamiento interno

### 4.1. Qué archivos se usan en cada fase del arranque

| Fase | Archivos que se leen o abren |
| --- | --- |
| `STARTUP NOMOUNT` | **SPFILE** (o PFILE); archivo de contraseñas (para conexiones remotas administrativas); se crean o abren el registro de alertas y las trazas |
| `MOUNT` | **Archivos de control** (todos los indicados en `CONTROL_FILES`; deben ser idénticos) |
| `OPEN` | **Archivos de datos** y **grupos de *redo* en línea** (se verifican las cabeceras; si hace falta, recuperación de instancia o de medios) |

### 4.2. Consecuencias de la pérdida de cada archivo

| Archivo perdido | Consecuencia | Recuperación |
| --- | --- | --- |
| **Una copia** de un archivo de control multiplexado | La instancia **se detiene** (todas las copias se escriben a la vez) | Copiar una copia válida sobre la perdida (o quitarla de `CONTROL_FILES`) y arrancar |
| **Todos** los archivos de control | La base no se monta | Restaurar desde la copia automática con RMAN o recrearlo con `CREATE CONTROLFILE`, y abrir con `RESETLOGS` en algunos casos |
| Un **miembro** de un grupo de *redo* con otros miembros | La instancia sigue; se registra el error | Eliminar y volver a crear el miembro |
| **Todos** los miembros del grupo **actual** | Caída de la instancia; pérdida potencial de transacciones | Recuperación incompleta hasta el último *redo* disponible y `RESETLOGS` |
| Archivo de datos de **`SYSTEM`** o de ***undo*** activo | La instancia se detiene | Restaurar y recuperar con la base montada |
| Archivo de datos de un **tablespace de usuario** | Ese tablespace queda inaccesible; el resto sigue | Restaurar y recuperar el archivo con la base abierta |
| **Archivo temporal** | Errores en operaciones que usan temporales | Recrearlo (no necesita recuperación) |
| ***Redo* archivado** necesario | No se puede recuperar más allá del hueco | Copias más recientes; Data Guard |
| **SPFILE** | La instancia no arranca con él | Desde la copia automática de RMAN, desde un PFILE o reconstruyéndolo desde el registro de alertas (que lista los parámetros no por defecto en cada arranque) |
| **Archivo de contraseñas** | Sin conexiones administrativas remotas | Recrearlo con `orapwd` |
| **Almacén de claves de TDE** | **Datos cifrados irrecuperables** | Copia del almacén |
| Registro de alertas o trazas | Pérdida de información de diagnóstico | Se recrean automáticamente |

---

## 5. Conceptos técnicos importantes

### 5.1. Protección de los archivos críticos

| Archivo | Protección |
| --- | --- |
| Archivos de control | **Multiplexar** en al menos dos ubicaciones independientes (o grupos de discos ASM distintos); copia automática de RMAN (`CONFIGURE CONTROLFILE AUTOBACKUP ON`) |
| *Redo* en línea | **Varios miembros por grupo** en discos o grupos ASM distintos |
| Archivos de datos | Copias de RMAN, `ARCHIVELOG`, Data Guard; redundancia del almacenamiento |
| *Redo* archivado | Varios destinos (FRA y *standby*), copias de RMAN de los archivados |
| SPFILE y archivo de contraseñas | Copia automática (SPFILE), copias del sistema, en ASM para RAC y Data Guard |
| Almacén de claves de TDE | Copias independientes y seguras |
| Archivos de red | Gestión de configuración (versionados) |

### 5.2. Gestión del espacio de los archivos auxiliares

| Elemento | Riesgo | Gestión |
| --- | --- | --- |
| FRA | Llena → base detenida | Tamaño adecuado, política de retención de RMAN, alertas |
| ADR (trazas, incidentes) | Disco lleno | Políticas de purga de `adrci` |
| `adump` | Millones de archivos pequeños | `DBMS_AUDIT_MGMT` o tareas de limpieza |
| Registro de alertas | Crecimiento continuo | Rotación (el texto se puede archivar; Oracle crea uno nuevo) |
| Archivos de datos con crecimiento automático | Disco lleno | `MAXSIZE`, vigilancia del espacio (Semana 20) |

### 5.3. Archivos de Oracle frente a PostgreSQL

| Función | Oracle | PostgreSQL |
| --- | --- | --- |
| Datos | Archivos de datos compartidos por muchos segmentos de un tablespace | Un archivo (por segmentos de 1 GB) por relación ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)) |
| Estructura de la base | **Archivo de control** | `pg_control` + catálogo |
| Registro de transacciones | Grupos de *redo* en línea (circulares, multiplexables) + archivados | Segmentos de WAL en `pg_wal` + archivados |
| Estado de las transacciones | Tabla de transacciones en el *undo* | `pg_xact` |
| Parámetros | SPFILE (binario) / PFILE | `postgresql.conf` + `postgresql.auto.conf` |
| Diagnóstico | ADR (registro de alertas, trazas, incidentes) | Registro del servidor ([S15D4](S15D4_LOGS.md)) |
| Almacenamiento gestionado | ASM, OMF | No (sistema de archivos del SO) |
| Área de recuperación | FRA gestionada | Herramientas externas (pgBackRest, Barman) |

---

## 6. Ejemplos ilustrativos

### 6.1. Inventario de los archivos de la base

```sql
SELECT 'DATA' AS tipo, name, ROUND(bytes / 1024 / 1024 / 1024, 1) AS gb FROM v$datafile
UNION ALL
SELECT 'TEMP', name, ROUND(bytes / 1024 / 1024 / 1024, 1) FROM v$tempfile
UNION ALL
SELECT 'CONTROL', name, ROUND(block_size * file_size_blks / 1024 / 1024 / 1024, 3) FROM v$controlfile
UNION ALL
SELECT 'REDO', lf.member, ROUND(l.bytes / 1024 / 1024 / 1024, 1)
FROM   v$logfile lf JOIN v$log l ON l.group# = lf.group#
ORDER  BY 1, 2;
```

### 6.2. Ubicaciones configuradas

```sql
SELECT name, value FROM v$parameter
WHERE  name IN ('spfile', 'control_files', 'db_create_file_dest', 'db_create_online_log_dest_1',
                'db_recovery_file_dest', 'db_recovery_file_dest_size', 'diagnostic_dest',
                'audit_file_dest', 'wallet_root')
ORDER  BY name;

SELECT name, value FROM v$diag_info;
--  Diag Trace            /u01/app/oracle/diag/rdbms/erp/ERP/trace
--  Diag Alert            /u01/app/oracle/diag/rdbms/erp/ERP/alert
--  Default Trace File    /u01/app/oracle/diag/rdbms/erp/ERP/trace/ERP_ora_41822.trc
```

### 6.3. Uso del área de recuperación rápida

```sql
SELECT name, ROUND(space_limit / 1024 / 1024 / 1024) AS limite_gb,
       ROUND(space_used / 1024 / 1024 / 1024) AS usado_gb,
       ROUND(space_reclaimable / 1024 / 1024 / 1024) AS recuperable_gb, number_of_files
FROM   v$recovery_file_dest;

SELECT file_type, percent_space_used, percent_space_reclaimable, number_of_files
FROM   v$recovery_area_usage
ORDER  BY percent_space_used DESC;
```

```text
 FILE_TYPE          PERCENT_SPACE_USED  PERCENT_SPACE_RECLAIMABLE  NUMBER_OF_FILES
 -----------------  ------------------  -------------------------  ---------------
 ARCHIVED LOG                     61.2                       48.0             4120
 BACKUP PIECE                     22.4                        9.1               83
 FLASHBACK LOG                     6.0                        0.0               41
 CONTROL FILE                      0.1                        0.0                1
```

Resultado ilustrativo: el espacio "recuperable" es el que Oracle puede liberar automáticamente según la política de retención (por ejemplo, *redo* archivado ya copiado).

### 6.4. Cabeceras de los archivos de datos

```sql
SELECT file#, name, status, checkpoint_change#, checkpoint_time, recover, fuzzy
FROM   v$datafile_header
ORDER  BY file#;
```

Tras restaurar un archivo, su `CHECKPOINT_CHANGE#` será anterior al de los demás y `RECOVER = YES`.

### 6.5. Registro de alertas con `adrci`

```bash
adrci
adrci> show homes
#   diag/rdbms/erp/ERP
#   diag/tnslsnr/dbsrv01/listener
adrci> set home diag/rdbms/erp/ERP
adrci> show alert -tail 50
adrci> show incident
adrci> show control                     # políticas de retención
adrci> purge -age 43200 -type trace     # purgar trazas de más de 30 días (minutos)
```

### 6.6. Almacenamiento con ASM y OMF

```sql
ALTER SYSTEM SET db_create_file_dest = '+DATA' SCOPE = BOTH;
ALTER SYSTEM SET db_create_online_log_dest_1 = '+DATA' SCOPE = BOTH;
ALTER SYSTEM SET db_create_online_log_dest_2 = '+FRA'  SCOPE = BOTH;

CREATE TABLESPACE ventas DATAFILE SIZE 10G AUTOEXTEND ON NEXT 1G MAXSIZE 200G;
ALTER DATABASE ADD LOGFILE GROUP 4 SIZE 2G;            -- un miembro en +DATA y otro en +FRA

SELECT name FROM v$datafile WHERE name LIKE '+DATA/ERP/%VENTAS%';
--  +DATA/ERP/DATAFILE/ventas.281.1186452231
```

```bash
asmcmd lsdg                     # grupos de discos: tamaño, libre, redundancia
asmcmd ls +DATA/ERP/DATAFILE
```

### 6.7. Recuperar una copia perdida del archivo de control multiplexado (esquema)

```text
# Registro de alertas
ORA-00210: cannot open the specified control file
ORA-00202: control file: '/u03/fra/ERP/control02.ctl'
ORA-27041: unable to open file
```

```bash
# Con la instancia detenida: copiar la copia válida sobre la perdida
cp /u02/oradata/ERP/control01.ctl /u03/fra/ERP/control02.ctl
sqlplus / as sysdba <<< "STARTUP"
```

Esquema ilustrativo: el procedimiento exacto depende de la causa (disco perdido, permisos) y se estudia con los archivos de control (Semana 20) y con RMAN.

---

## 7. Enfoque profesional DBA

- **Conocer el mapa completo** de archivos de cada base: de datos, temporales, control, *redo* en línea y archivado, parámetros, contraseñas, red, diagnóstico, auditoría, recuperación y *wallets*.
- **Proteger lo crítico**: archivos de control y miembros de *redo* multiplexados en ubicaciones independientes, copias automáticas, *redo* archivado en varios destinos, copias independientes del almacén de claves de TDE.
- **Saber qué hacer** ante la pérdida de cada tipo de archivo, y practicar los procedimientos.
- **Gestionar el espacio** de la FRA, el ADR y la auditoría con políticas de retención y alertas.
- **Usar OMF y ASM** cuando simplifican la gestión, conociendo su nomenclatura y herramientas.
- **Localizar el diagnóstico** con `V$DIAG_INFO` y `adrci`, y revisar el registro de alertas sistemáticamente.
- **Mantener en control de configuración** los archivos de red y de parámetros, y protegidos el archivo de contraseñas y los *wallets*.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Un solo archivo de control | Pérdida de la estructura de la base | Multiplexar |
| Grupos de *redo* con un solo miembro | Caída y pérdida de transacciones | Varios miembros en discos distintos |
| Copias multiplexadas en el mismo disco | La multiplexación no protege | Ubicaciones independientes |
| FRA infradimensionada | Base detenida por archivado | Tamaño y retención adecuados |
| ADR y `adump` sin purga | Disco lleno | Políticas de retención |
| Almacén de claves de TDE sin copia | Datos cifrados irrecuperables | Copias seguras e independientes |
| Archivo de contraseñas distinto entre primario y *standby* | Fallos de transporte | Sincronizarlo |
| Borrar archivos a mano en ASM o con OMF | Inconsistencia con el archivo de control | Usar las herramientas de Oracle |
| Archivos de red modificados sin control | Conexiones rotas | Versionado y validación |
| Desconocer la ubicación real de los archivos (*homes* de solo lectura) | Errores de configuración | `orabaseconfig`, `orabasehome`, `V$PARAMETER` |

---

## 9. Resumen conceptual

- Los **archivos de la base** son los **de datos** (con una **cabecera** que incluye el SCN de *checkpoint*), los **temporales** (recreables), los **de control** (estructura física y metadatos de recuperación), los **grupos de *redo* en línea** y el ***redo* archivado**.
- La **instancia** se configura con el **SPFILE**/PFILE, el **archivo de contraseñas** (conexiones administrativas remotas), `oratab` y los **archivos de red**.
- El **ADR** (`DIAGNOSTIC_DEST/diag/rdbms/<db_unique_name>/<instancia>`) contiene el **registro de alertas**, las **trazas** de los procesos y los **incidentes**, y se gestiona con **`adrci`**; la **auditoría obligatoria** escribe en `adump` y la unificada en la base.
- La **FRA** concentra *redo* archivado, copias de RMAN, registros de *flashback* y copias automáticas, con un tamaño máximo cuyo agotamiento detiene la base; existen además el archivo de **seguimiento de bloques** y los **almacenes de claves** (cuya pérdida hace irrecuperables los datos cifrados).
- Los archivos pueden residir en el **sistema de archivos**, en **ASM** (grupos de discos con reparto y réplica) y ser gestionados por **OMF**.
- El arranque usa el SPFILE (`NOMOUNT`), los archivos de control (`MOUNT`) y los de datos y *redo* (`OPEN`); la pérdida de cada tipo de archivo tiene consecuencias y procedimientos de recuperación distintos, por lo que se **multiplexan** los archivos de control y los miembros de *redo* y se protegen copias y *redo* archivado.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Physical Storage Structures](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/physical-storage-structures.html)
- [Oracle Database 19c — Administrator's Guide: Managing Control Files, Managing the Redo Log, Managing Archived Redo Log Files, Managing Data Files and Temp Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — Administrator's Guide: Using Oracle Managed Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/using-oracle-managed-files.html)
- [Oracle Database 19c — Administrator's Guide: Diagnosing and Resolving Problems (ADR)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Database 19c — Utilities: ADRCI](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-adr-command-interpreter-adrci.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Configuring the Fast Recovery Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Automatic Storage Management Administrator's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle Database 19c — Advanced Security Guide: Managing the Keystore (TDE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/)
- [Oracle Database 19c — Reference: `V$DATAFILE`, `V$DATAFILE_HEADER`, `V$CONTROLFILE`, `V$LOG`, `V$LOGFILE`, `V$RECOVERY_FILE_DEST`, `V$DIAG_INFO`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

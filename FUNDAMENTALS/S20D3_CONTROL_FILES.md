# Archivos de control (*control files*) en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** el papel general del archivo de control y su lectura en la fase `MOUNT` se presentaron en [S18D4](S18D4_ARCHIVOS_FISICOS.md) (sección 2.1) y [S19D4](S19D4_STARTUP_SHUTDOWN.md). Este documento estudia el **archivo de control** en profundidad: su **contenido** (identidad de la base, estructura física, información de *checkpoint*, historial de *redo* y archivado, registros de RMAN); su **organización en secciones** reutilizables y no reutilizables, y el parámetro `CONTROL_FILE_RECORD_KEEP_TIME`; su **multiplexación** (`CONTROL_FILES`) y la forma en que Oracle escribe en las copias; los procesos y bloqueos que lo actualizan; su **copia de seguridad** (a traza, binaria, copia automática de RMAN, archivo de control *snapshot*); su **recreación** con `CREATE CONTROLFILE` (`NORESETLOGS`/`RESETLOGS`); su **restauración**; los escenarios de **pérdida** y su tratamiento; y los archivos de control de **standby**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El **archivo de control** es un pequeño archivo binario (normalmente de decenas de MB) que describe la **estructura física** y el **estado** de la base de datos. Sin él, la instancia no puede montar la base: no sabe qué archivos de datos y de *redo* la componen, ni en qué punto se hizo el último *checkpoint*, ni qué *redo* se ha archivado.

Su importancia contrasta con su tamaño:

- Es **imprescindible** para montar y abrir la base.
- Se **actualiza continuamente**: en cada cambio de grupo de *redo*, en cada *checkpoint*, en cada archivado, en cada operación de RMAN y en cada cambio estructural.
- Es el **repositorio de RMAN** cuando no se usa catálogo.
- Su pérdida sin copias exige **recrearlo** con procedimientos delicados.

Por eso se **multiplexa** siempre (varias copias idénticas en ubicaciones independientes) y se protege con copias automáticas.

---

## 2. Fundamentos y conceptos

### 2.1. Contenido

| Categoría | Información |
| --- | --- |
| **Identidad** | Nombre de la base (`DB_NAME`), **`DBID`**, fecha de creación, encarnación actual y anteriores, juego de caracteres |
| **Estructura física** | Tablespaces, nombres y estado de los **archivos de datos** y temporales, grupos y miembros de ***redo* en línea** y *standby* |
| ***Checkpoint*** | SCN y posición del último *checkpoint*; SCN de *checkpoint* y de parada de cada archivo; posición del *checkpoint* incremental |
| ***Redo*** | Secuencia actual, hilos (*threads*), historial de grupos (`V$LOG_HISTORY`) |
| **Archivado** | Registros de los *redo* archivados (`V$ARCHIVED_LOG`) |
| **RMAN** | Copias de seguridad, conjuntos, piezas, copias de archivos, configuración (`CONFIGURE`) |
| Otros | Información de Data Guard, *Flashback Database*, puntos de restauración, corrupción de bloques detectada, tablespaces transportados |

### 2.2. Secciones y registros

El archivo de control se organiza en **secciones** de registros de tamaño fijo (`V$CONTROLFILE_RECORD_SECTION`):

| Tipo de sección | Ejemplos | Comportamiento |
| --- | --- | --- |
| **No reutilizables** | Archivos de datos, *redo* en línea, tablespaces | Los registros solo se liberan al eliminar el objeto; si la sección se llena, se **amplía** (el archivo crece) |
| **Reutilizables** (circulares) | *Redo* archivado, historial de *redo*, copias de RMAN | Los registros más antiguos que **`CONTROL_FILE_RECORD_KEEP_TIME`** (por defecto **7 días**) pueden sobrescribirse; si todos son más recientes, la sección se amplía |

Consecuencia importante: si se usa RMAN **sin catálogo** con una retención de copias mayor que `CONTROL_FILE_RECORD_KEEP_TIME`, los registros de copias antiguas pueden sobrescribirse y RMAN "olvida" copias que todavía existen (pueden volver a catalogarse con `CATALOG`). Por eso se ajusta el parámetro por encima de la ventana de recuperación, o se usa un catálogo de RMAN.

Los valores `MAXDATAFILES`, `MAXLOGFILES`, `MAXLOGMEMBERS`, `MAXINSTANCES` y `MAXLOGHISTORY` de `CREATE DATABASE`/`CREATE CONTROLFILE` fijan el tamaño inicial de las secciones; desde hace muchas versiones, las secciones crecen automáticamente cuando hace falta (salvo `MAXLOGFILES`, `MAXLOGMEMBERS` y `MAXINSTANCES`, que siguen siendo límites).

### 2.3. Multiplexación

| Aspecto | Detalle |
| --- | --- |
| Parámetro | **`CONTROL_FILES`**: lista de rutas (hasta 8 copias) |
| Escritura | La instancia escribe **en todas** las copias; las lee de la **primera** de la lista |
| Fallo de una copia | Si una copia no se puede escribir, la **instancia se detiene** (no continúa con una copia menos) |
| Al montar | Todas las copias deben existir y ser **idénticas**; si no, `ORA-00205` / `ORA-00214` |
| Ubicación recomendada | Al menos **dos** copias en almacenamiento independiente (por ejemplo, grupo de datos y FRA en ASM, o discos distintos) |
| Con ASM y redundancia | Aun así, se multiplexa entre grupos de discos distintos (`+DATA` y `+FRA`) |

### 2.4. Copias de seguridad del archivo de control

| Método | Resultado | Uso |
| --- | --- | --- |
| **Copia automática de RMAN** (`CONFIGURE CONTROLFILE AUTOBACKUP ON`) | Copia binaria del archivo de control **y del SPFILE** tras cada copia y cada cambio estructural (desde 11gR2, agrupando los cambios en un breve intervalo) | Método principal |
| `BACKUP CURRENT CONTROLFILE` (RMAN) | Copia binaria | Copias explícitas |
| **`ALTER DATABASE BACKUP CONTROLFILE TO TRACE`** | *Script* SQL con la sentencia `CREATE CONTROLFILE` (dos variantes: `NORESETLOGS` y `RESETLOGS`) en un archivo de traza o en la ruta indicada (`AS '/ruta'`) | Documentación de la estructura; base para recrear |
| `ALTER DATABASE BACKUP CONTROLFILE TO '/ruta'` | Copia binaria | Copias puntuales |
| **Archivo de control *snapshot*** | Copia temporal que RMAN crea para leer una versión coherente durante las operaciones de sincronización y copia | En RAC debe estar en almacenamiento **compartido** |

---

## 3. Arquitectura y componentes

### 3.1. Quién escribe en el archivo de control

| Proceso | Escrituras |
| --- | --- |
| **CKPT** | Posición del *checkpoint* incremental (cada pocos segundos) y *checkpoints* completos |
| **LGWR** | Cambios de grupo de *redo* (secuencia, estado de los grupos) |
| **ARCn** | Registros de *redo* archivado |
| Sesiones con operaciones estructurales | `CREATE TABLESPACE`, `ADD DATAFILE`, `ALTER DATABASE ...` |
| RMAN | Registros de copias, configuración |

Las escrituras se serializan con el *enqueue* **`CF`** (*control file*). En sistemas con muchos cambios de grupo, archivado intenso o muchas operaciones de RMAN, pueden aparecer esperas como `enq: CF - contention` y `control file parallel write`/`control file sequential read`.

### 3.2. Vistas relacionadas

| Vista | Contenido |
| --- | --- |
| `V$CONTROLFILE` | Copias en uso, estado, tamaño en bloques |
| `V$CONTROLFILE_RECORD_SECTION` | Secciones: tamaño de registro, registros totales y usados, primer y último índice |
| `V$DATABASE` | `CONTROLFILE_TYPE` (`CURRENT`, `BACKUP`, `STANDBY`, `CREATED`), `CONTROLFILE_SEQUENCE#`, `CONTROLFILE_CHANGE#`, `CONTROLFILE_TIME` |
| `V$DATABASE_INCARNATION` | Encarnaciones |
| `V$BACKUP_*`, `V$ARCHIVED_LOG`, `V$LOG_HISTORY`, `V$RMAN_CONFIGURATION` | Información cuyo origen es el archivo de control |

### 3.3. Archivos de control especiales

| Tipo | Uso |
| --- | --- |
| **Archivo de control de *standby*** | Base *standby* física; se crea con `ALTER DATABASE CREATE STANDBY CONTROLFILE AS '...'` o lo genera RMAN `DUPLICATE ... FOR STANDBY` |
| **Archivo de control de copia** (`BACKUP`) | Restaurado de una copia: no refleja el estado actual; exige `OPEN RESETLOGS` tras la recuperación |
| **Archivo de control creado** (`CREATED`) | Generado con `CREATE CONTROLFILE` |

---

## 4. Funcionamiento interno

### 4.1. Pérdida de copias del archivo de control

| Escenario | Efecto | Tratamiento |
| --- | --- | --- |
| **Se pierde una copia** de varias multiplexadas | La instancia se detiene (al escribir) o no monta (`ORA-00205`) | Copiar una copia sana sobre la perdida (con la instancia detenida) o eliminarla temporalmente de `CONTROL_FILES`; montar y abrir. **Sin pérdida de datos ni recuperación** |
| **Se pierden todas**, con copia automática de RMAN | La base no monta | `STARTUP NOMOUNT` → `RESTORE CONTROLFILE FROM AUTOBACKUP` → `ALTER DATABASE MOUNT` → `RECOVER DATABASE` → **`ALTER DATABASE OPEN RESETLOGS`** |
| **Se pierden todas, sin copias**, con los archivos de datos y *redo* intactos | La base no monta | **`CREATE CONTROLFILE ... NORESETLOGS`** (con el *script* de traza o escribiéndolo) → `RECOVER DATABASE` si hace falta → `ALTER DATABASE OPEN`; añadir los archivos temporales; recatalogar las copias de RMAN |
| Se pierden también los *redo* en línea | — | `CREATE CONTROLFILE ... RESETLOGS` y recuperación incompleta |

El procedimiento con `CREATE CONTROLFILE` exige conocer **todos** los archivos de datos y de *redo*, el juego de caracteres y el modo de archivado: por eso la traza de `BACKUP CONTROLFILE TO TRACE` es documentación valiosa, y conviene regenerarla tras cambios estructurales.

### 4.2. Qué contiene la traza de `BACKUP CONTROLFILE TO TRACE`

```sql
-- Extracto ilustrativo (variante NORESETLOGS)
STARTUP NOMOUNT
CREATE CONTROLFILE REUSE DATABASE "ERP" NORESETLOGS  ARCHIVELOG
    MAXLOGFILES 16
    MAXLOGMEMBERS 3
    MAXDATAFILES 1024
    MAXINSTANCES 8
    MAXLOGHISTORY 2920
LOGFILE
  GROUP 1 ('/u02/oradata/ERP/redo01a.log', '/u03/oradata/ERP/redo01b.log') SIZE 4G BLOCKSIZE 512,
  GROUP 2 ('/u02/oradata/ERP/redo02a.log', '/u03/oradata/ERP/redo02b.log') SIZE 4G BLOCKSIZE 512,
  GROUP 3 ('/u02/oradata/ERP/redo03a.log', '/u03/oradata/ERP/redo03b.log') SIZE 4G BLOCKSIZE 512,
  GROUP 4 ('/u02/oradata/ERP/redo04a.log', '/u03/oradata/ERP/redo04b.log') SIZE 4G BLOCKSIZE 512
DATAFILE
  '/u02/oradata/ERP/system01.dbf',
  '/u02/oradata/ERP/sysaux01.dbf',
  '/u02/oradata/ERP/undotbs01.dbf',
  '/u02/oradata/ERP/users01.dbf',
  ...
CHARACTER SET AL32UTF8
;
-- Configuración de RMAN, recuperación, apertura y archivos temporales:
RECOVER DATABASE
ALTER SYSTEM ARCHIVE LOG ALL;
ALTER DATABASE OPEN;
ALTER TABLESPACE TEMP ADD TEMPFILE '/u02/oradata/ERP/temp01.dbf' REUSE;
```

En una CDB, la sentencia incluye los archivos de datos de **todas** las PDB.

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Al menos **dos copias** en almacenamiento independiente | Una sola copia es un punto único de fallo |
| `CONTROLFILE AUTOBACKUP ON` | Restauración sencilla del archivo de control y del SPFILE |
| `CONTROL_FILE_RECORD_KEEP_TIME` mayor que la ventana de recuperación de RMAN (sin catálogo) | Conservar los registros de copias |
| Regenerar la traza `BACKUP CONTROLFILE TO TRACE` tras cambios estructurales y guardarla fuera del servidor | Base para recrear |
| Documentar el **`DBID`** | Restauración del archivo de control sin catálogo |
| Archivo *snapshot* en almacenamiento compartido en RAC | Evitar errores de RMAN |
| No editar `CONTROL_FILES` sin copiar antes las copias | Una copia ausente impide montar |

### 5.2. Archivo de control de Oracle frente a `pg_control`

| Aspecto | Oracle (archivo de control) | PostgreSQL (`global/pg_control`) |
| --- | --- | --- |
| Tamaño | Decenas de MB, crece | 8 KB fijo |
| Contenido | Estructura física completa, historial, archivado, RMAN | Estado del clúster, último *checkpoint*, parámetros de compilación |
| Lista de archivos | Sí (todos los archivos de datos y *redo*) | No (los archivos se derivan del catálogo y del directorio) |
| Multiplexación | Nativa (`CONTROL_FILES`) | No (se protege con las copias del directorio de datos) |
| Recreación | `CREATE CONTROLFILE` | `pg_resetwal` en situaciones extremas (con pérdida potencial) |
| Consulta | `V$CONTROLFILE*`, `V$DATABASE` | `pg_controldata`, `pg_control_checkpoint()` ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)) |

---

## 6. Ejemplos ilustrativos

### 6.1. Copias en uso y tipo de archivo de control

```sql
SELECT name, status, block_size, file_size_blks FROM v$controlfile;
SELECT controlfile_type, controlfile_sequence#, controlfile_created, dbid FROM v$database;
SHOW PARAMETER control_file
```

```text
NAME                                          STATUS BLOCK_SIZE FILE_SIZE_BLKS
--------------------------------------------- ------ ---------- --------------
+DATA/ERP/CONTROLFILE/current.261.1186451993           16384           2304
+FRA/ERP/CONTROLFILE/current.256.1186451993            16384           2304
```

### 6.2. Ocupación de las secciones

```sql
SELECT type, record_size, records_total, records_used
FROM   v$controlfile_record_section
WHERE  type IN ('DATAFILE', 'REDO LOG', 'ARCHIVED LOG', 'LOG HISTORY', 'BACKUP SET', 'BACKUP PIECE');
```

### 6.3. Configurar la copia automática y la retención

```text
RMAN> CONFIGURE CONTROLFILE AUTOBACKUP ON;
RMAN> CONFIGURE CONTROLFILE AUTOBACKUP FORMAT FOR DEVICE TYPE DISK TO '+FRA';
RMAN> CONFIGURE SNAPSHOT CONTROLFILE NAME TO '+DATA/ERP/snapcf_ERP.f';
```

```sql
ALTER SYSTEM SET control_file_record_keep_time = 45 SCOPE = BOTH;   -- retención de copias de 30 días + margen
```

### 6.4. Generar la traza de recreación

```sql
ALTER DATABASE BACKUP CONTROLFILE TO TRACE AS '/u01/app/oracle/admin/ERP/doc/create_controlfile_2026-12-11.sql' REUSE;
```

### 6.5. Añadir una tercera copia

```sql
ALTER SYSTEM SET control_files =
  '+DATA/ERP/CONTROLFILE/current.261.1186451993',
  '+FRA/ERP/CONTROLFILE/current.256.1186451993',
  '+REDO2' SCOPE = SPFILE;
SHUTDOWN IMMEDIATE
STARTUP NOMOUNT
```

```text
RMAN> RESTORE CONTROLFILE FROM '+DATA/ERP/CONTROLFILE/current.261.1186451993';
RMAN> ALTER DATABASE MOUNT;
RMAN> ALTER DATABASE OPEN;
```

`RESTORE CONTROLFILE` escribe la copia en **todas** las ubicaciones de `CONTROL_FILES`; cuando una entrada es solo un grupo de discos (`+REDO2`), RMAN crea un archivo OMF y actualiza el parámetro en el SPFILE con el nombre generado (comprobarlo después con `SHOW PARAMETER control_files`).

En un sistema de archivos, el procedimiento equivalente es: actualizar `CONTROL_FILES`, detener la instancia, copiar una copia existente a la nueva ruta con el SO y arrancar.

### 6.6. Restaurar tras perder todas las copias

```text
$ rman target /
RMAN> STARTUP NOMOUNT;
RMAN> RESTORE CONTROLFILE FROM AUTOBACKUP;
RMAN> ALTER DATABASE MOUNT;
RMAN> RECOVER DATABASE;                 -- aplica el redo archivado y en línea
RMAN> ALTER DATABASE OPEN RESETLOGS;    -- obligatorio con un archivo de control de copia
```

Si el *redo* en línea está intacto, la recuperación llega hasta el último cambio confirmado: no hay pérdida de datos, aunque se abra con `RESETLOGS`.

### 6.7. Mensaje del registro de alertas al perder una copia

```text
ORA-00210: cannot open the specified control file
ORA-00202: control file: '/u03/oradata/ERP/control02.ctl'
ORA-27037: unable to obtain file status
Linux-x86_64 Error: 2: No such file or directory
```

---

## 7. Enfoque profesional DBA

- **Multiplexar** siempre el archivo de control en almacenamiento independiente.
- **Activar la copia automática** de RMAN, configurar el archivo *snapshot* y ajustar `CONTROL_FILE_RECORD_KEEP_TIME` (o usar catálogo).
- **Documentar** la estructura (traza de `CREATE CONTROLFILE`) y el `DBID`, y mantener esa documentación fuera del servidor.
- **Dominar los procedimientos** de pérdida de una copia, de todas con copia y de todas sin copia, practicándolos en entornos de prueba.
- **Interpretar** `ORA-00205`, `ORA-00210`, `ORA-00214` y las esperas `enq: CF - contention`.
- **Distinguir** archivos de control actuales, de copia, creados y de *standby*, y sus implicaciones (`RESETLOGS`).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Una sola copia | Pérdida de la base montable ante un fallo de disco | Multiplexar |
| Copias en el mismo disco o grupo | Pérdida simultánea | Ubicaciones independientes |
| `CONTROL_FILE_RECORD_KEEP_TIME` corto sin catálogo | RMAN olvida copias | Aumentarlo o usar catálogo |
| Sin copia automática | Restauración compleja | `AUTOBACKUP ON` |
| `DBID` desconocido | Dificultad para restaurar el archivo de control sin catálogo | Documentarlo |
| Recrear con datos de traza obsoletos | Archivos omitidos: quedan fuera de la base | Regenerar la traza tras cambios |
| Archivo *snapshot* local en RAC | `ORA-00245` en las copias | Almacenamiento compartido |
| Copias del archivo de control con el SO en caliente | Copia inconsistente | RMAN o `BACKUP CONTROLFILE` |
| Olvidar los archivos temporales tras recrear | Errores en operaciones con `TEMP` | Añadirlos |
| Muchos cambios de grupo de *redo* | Contención en el archivo de control | Dimensionar el *redo* ([S20D4](S20D4_REDO_LOGS.md)) |

---

## 9. Resumen conceptual

- El **archivo de control** contiene la identidad de la base (nombre, **`DBID`**, encarnaciones), su **estructura física** (archivos de datos y *redo*), la información de ***checkpoint***, el historial de *redo* y archivado y los **registros de RMAN**.
- Se organiza en **secciones** reutilizables (circulares, sujetas a **`CONTROL_FILE_RECORD_KEEP_TIME`**, 7 días por defecto) y no reutilizables.
- Se **multiplexa** con **`CONTROL_FILES`** (hasta 8 copias); la instancia escribe en todas y se detiene si falla una; al montar, todas deben ser idénticas.
- Lo actualizan CKPT, LGWR, ARCn, las operaciones estructurales y RMAN, serializados por el *enqueue* `CF`.
- Se protege con la **copia automática de RMAN**, copias explícitas y la traza **`BACKUP CONTROLFILE TO TRACE`**.
- Ante la pérdida de **una copia**: se sustituye por otra sana; de **todas** con copia: `RESTORE CONTROLFILE FROM AUTOBACKUP`, recuperación y **`OPEN RESETLOGS`**; sin copias: **`CREATE CONTROLFILE`**.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Control Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-control-files.html)
- [Oracle Database 19c — Concepts: Control Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/physical-storage-structures.html)
- [Oracle Database 19c — SQL Language Reference: CREATE CONTROLFILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-CONTROLFILE.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Configuring Control File and Server Parameter File Autobackup; Restoring the Control File](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c — Reference: `CONTROL_FILES`, `CONTROL_FILE_RECORD_KEEP_TIME`, `V$CONTROLFILE`, `V$CONTROLFILE_RECORD_SECTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

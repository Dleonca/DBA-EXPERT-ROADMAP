# Semana 47 · Día 2 — Replicación y alta disponibilidad: Physical standby

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Physical standby (base de datos standby física)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Una **standby física** (*physical standby*) es una copia de la base de datos primaria **idéntica bloque a bloque**, con el mismo `DB_NAME` y DBID, que se mantiene sincronizada **aplicando el redo** de la primaria mediante **Redo Apply** (el mismo mecanismo de recuperación de medios estudiado en la semana 43, ejecutado de forma continua).

### 1.2 Propósito

- Ser el **destino de failover y switchover** de la primaria.
- Servir como copia de **recuperación ante desastres**.
- Ejecutar **backups RMAN** para descargar a la primaria (los backups de la standby son válidos para la primaria, especialmente con catálogo de recuperación, S42D5).
- Atender **consultas de solo lectura** (con Active Data Guard).
- Convertirse temporalmente en **snapshot standby** para pruebas con datos reales.
- Permitir **parches y cambios de infraestructura** primero en la standby (*Standby-First*).

### 1.3 Importancia y contexto

La standby física es el tipo de standby más usado (la lógica tiene casos de uso más específicos y más restricciones). Este tema cubre cómo se **crea**, cómo se **configura**, en qué **modos** puede operar y cómo se **mantiene** a lo largo del tiempo. Los mecanismos de transporte (día 3) y aplicación (día 4) se detallan después.

---

## 2. Fundamentos y conceptos

### 2.1 Características

| Característica | Standby física |
|---|---|
| Contenido | Copia exacta de todos los datafiles del CDB/base de datos |
| Estructura | Idéntica (mismos tablespaces, objetos, usuarios); no se pueden crear objetos propios |
| Mecanismo de sincronización | Redo Apply (recuperación de medios continua) |
| Tipos de datos / operaciones soportadas | Todas (es una copia física) |
| Estado normal | **MOUNTED** aplicando redo, o **READ ONLY WITH APPLY** (Active Data Guard) |
| Capacidad de sustituir a la primaria | Completa: mismo contenido y estructura |

### 2.2 Modos de apertura

| Modo | Aplicación de redo | Consultas | Licencia |
|---|---|---|---|
| **MOUNTED** | Sí | No | EE |
| **READ ONLY** (aplicación detenida) | No (el redo se recibe pero se acumula) | Sí | EE |
| **READ ONLY WITH APPLY** | Sí | Sí, con datos actualizados en tiempo real | **Active Data Guard** |
| **Snapshot standby** (READ WRITE) | No (se recibe y se acumula) | Lectura y escritura locales | EE |

### 2.3 Snapshot standby

Permite usar la standby como base de datos **de pruebas** con datos reales:

1. `ALTER DATABASE CONVERT TO SNAPSHOT STANDBY;` → Oracle crea internamente un **restore point garantizado** (requiere FRA) y abre la base de datos en lectura/escritura.
2. Durante las pruebas, la base de datos **sigue recibiendo** redo de la primaria (protección mantenida), pero **no lo aplica**.
3. `ALTER DATABASE CONVERT TO PHYSICAL STANDBY;` → Oracle hace **flashback** al restore point (descartando los cambios de prueba) y reanuda la aplicación del redo acumulado.

Mientras es snapshot standby, un failover a ella tardaría más (debe volver a física y aplicar todo el redo acumulado).

### 2.4 Standby redo logs

Requisitos y recomendaciones:

- **Tamaño:** igual al de los online redo logs de la primaria (como mínimo, el mayor de ellos).
- **Número:** un grupo más que los grupos de online redo logs **por thread** (en RAC, por cada thread de la primaria).
- Crearlos **también en la primaria**, para que tras un switchover la antigua primaria (nueva standby) los tenga.
- Sin standby redo logs, la standby solo recibe archived logs completos (sin aplicación en tiempo real).

---

## 3. Arquitectura: creación de una standby física

### 3.1 Métodos de creación

| Método | Descripción | Cuándo usarlo |
|---|---|---|
| **`RMAN DUPLICATE ... FOR STANDBY FROM ACTIVE DATABASE`** | Copia la base de datos por la red directamente desde la primaria en funcionamiento | El más habitual; sin necesidad de backups intermedios |
| **`DUPLICATE ... FOR STANDBY` desde backups** | Usa backups existentes (disco compartido, SBT) | Bases de datos muy grandes o red limitada |
| **Restauración manual** (`RESTORE STANDBY CONTROLFILE`, `RESTORE DATABASE`) | Paso a paso con RMAN | Control total, escenarios especiales |
| **`RESTORE ... FROM SERVICE`** (12c+) | Restaura datafiles desde la primaria por la red | Complemento o reconstrucción parcial |
| **Broker / Enterprise Manager / herramientas de automatización** | Asistentes que automatizan los pasos | Entornos gestionados |

### 3.2 Preparación de la primaria

| Paso | Detalle |
|---|---|
| ARCHIVELOG y FORCE LOGGING | `ALTER DATABASE FORCE LOGGING;` |
| Standby redo logs | `ALTER DATABASE ADD STANDBY LOGFILE ...` |
| Flashback Database (recomendado) | Para reinstate tras failover y snapshot standby |
| Parámetros | `DB_UNIQUE_NAME`, `LOG_ARCHIVE_CONFIG`, `LOG_ARCHIVE_DEST_n`, `FAL_SERVER`, `STANDBY_FILE_MANAGEMENT=AUTO`, conversión de rutas si procede |
| Password file | Copiar a la standby (el transporte de redo se autentica con él) |
| Red | Entradas en `tnsnames.ora` para ambos `DB_UNIQUE_NAME`; registro **estático** en el listener de la standby (necesario para conectar a una instancia en NOMOUNT durante la creación y para que el Broker la reinicie) |

### 3.3 Preparación de la standby

| Paso | Detalle |
|---|---|
| Software | Misma versión y parches de Oracle Database |
| Estructura de directorios | Para datafiles, FRA, logs de diagnóstico (o ASM con grupos de discos) |
| Password file | Copia del de la primaria |
| Parámetros mínimos | Un pfile con `DB_NAME` (y `DB_UNIQUE_NAME`) para arrancar en NOMOUNT; `DUPLICATE` puede generar el spfile completo con `SPFILE SET ...` |
| Listener | Registro estático del servicio de la standby |
| Arranque | `STARTUP NOMOUNT` |

---

## 4. Funcionamiento interno

### 4.1 Creación con `DUPLICATE FROM ACTIVE DATABASE` paso a paso

1. En la standby, la instancia está en **NOMOUNT** con un pfile mínimo.
2. Desde un cliente RMAN se conecta a la primaria (`TARGET`) y a la standby (`AUXILIARY`), ambas por Oracle Net.
3. `DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE` con las opciones de spfile:
   - RMAN crea el **spfile** de la standby (copiando el de la primaria y aplicando los `SET` indicados).
   - Reinicia la standby en NOMOUNT con ese spfile.
   - Crea un **control file de standby** a partir de la primaria y monta la base de datos.
   - **Copia los datafiles** por la red (con `USING BACKUPSET` y `SECTION SIZE`, la primaria envía backup sets que la standby restaura en paralelo, 12c+).
   - Copia los archived logs necesarios y recupera la standby hasta un punto consistente.
4. Al terminar, la standby está montada como **physical standby**.
5. Se crean los standby redo logs (si no se copiaron) y se configuran los destinos de transporte.
6. Se inicia la aplicación del redo (`RECOVER MANAGED STANDBY DATABASE DISCONNECT`).

### 4.2 Datafiles nuevos

Con **`STANDBY_FILE_MANAGEMENT=AUTO`**, cuando la primaria añade un datafile (`ALTER TABLESPACE ... ADD DATAFILE` o `CREATE TABLESPACE`), el redo contiene esa operación y la standby **crea el datafile** automáticamente (aplicando `DB_FILE_NAME_CONVERT` u OMF).

Con `MANUAL`, la standby crea un archivo con nombre `UNNAMEDnnnnn` y la aplicación del redo **se detiene** con error hasta que el DBA lo cree correctamente (`ALTER DATABASE CREATE DATAFILE ... AS ...`).

### 4.3 Operaciones que requieren atención en la standby

| Operación en la primaria | Efecto en la standby | Acción |
|---|---|---|
| Añadir datafile/tablespace | Automático con `AUTO` | Verificar espacio en la standby |
| Operaciones **NOLOGGING** sin FORCE LOGGING | Bloques marcados como irrecuperables | Activar FORCE LOGGING; recuperar los datafiles afectados desde la primaria |
| Añadir/eliminar **online redo logs** | No se replica automáticamente | Ajustar los standby redo logs y los online redo logs de la standby |
| Cambiar **parámetros** de la primaria | No se replica | Mantener los parámetros equivalentes en la standby |
| Cambiar el **password file** (por ejemplo, contraseña de `SYS`) | Desde 12.2, el password file puede propagarse mediante el redo en ciertas configuraciones; en otras, debe copiarse | Verificar según la versión |
| Crear o enchufar **PDBs** | Se propaga; puede requerir copiar los datafiles de la PDB enchufada | Revisar el procedimiento de la versión |
| **Tempfiles** | No se crean automáticamente en todas las situaciones | Crear tempfiles en la standby para consultas (y antes de un switchover) |

### 4.4 Operación de la standby a lo largo del tiempo

- **Supervisión** continua de transporte y aplicación (días 3 y 4).
- **Backups RMAN** en la standby (si es el diseño elegido), con el catálogo para que sean utilizables en la primaria.
- **Mantenimiento de la FRA** de la standby: los archived logs aplicados se eliminan según la política (`ARCHIVELOG DELETION POLICY TO APPLIED ON ALL STANDBY` en la primaria, y políticas equivalentes en la standby).
- **Parches**: se pueden aplicar primero en la standby (*Standby-First Patch Apply*, para parches certificados para ello), luego switchover y parcheo de la antigua primaria.

---

## 5. Conceptos técnicos importantes

### 5.1 Validación de la standby

| Comprobación | Cómo |
|---|---|
| Rol y modo | `V$DATABASE` |
| Recepción de redo | `V$ARCHIVE_DEST_STATUS` en la primaria, `V$DATAGUARD_PROCESS` (RFS) en la standby |
| Aplicación | MRP activo, `apply lag` en `V$DATAGUARD_STATS` |
| Huecos | `V$ARCHIVE_GAP` |
| Datafiles | Sin `UNNAMED`, sin errores en `V$RECOVER_FILE` |
| Bloques NOLOGGING | `V$DATAFILE.UNRECOVERABLE_CHANGE#`, `V$NONLOGGED_BLOCK` (12.2+) |
| Preparación para switchover | `ALTER DATABASE SWITCHOVER TO ... VERIFY` (12c+) en la primaria, sin ejecutarlo (día 5) |
| Integridad física | `RMAN VALIDATE` en la standby |

### 5.2 Rendimiento de la standby

La standby debe:

- **Recibir** el redo al ritmo de su generación en la primaria (red y E/S de los standby redo logs).
- **Aplicarlo** al mismo ritmo (E/S de datafiles, CPU de los procesos de recuperación).
- **Absorber** la carga adicional de consultas (Active Data Guard) y backups sin retrasarse.

Una standby con menos recursos que la primaria acumula retraso en los picos y, tras un failover, no podría sostener la carga de producción.

### 5.3 Standby física y backups

- Los backups RMAN hechos en la standby física son **intercambiables** con la primaria (misma base de datos, mismo DBID), lo que permite descargar completamente los backups de la primaria.
- Para que RMAN los use al restaurar la primaria, es recomendable un **catálogo de recuperación** compartido (S42D5), donde cada miembro se identifica por su `DB_UNIQUE_NAME`.
- Block Change Tracking en la standby requiere Active Data Guard.

### 5.4 Standbys en cascada

Una standby física puede reenviar el redo a otras standbys (*cascaded redo transport*), reduciendo la carga y el tráfico de la primaria hacia sitios remotos. La standby en cascada recibe el redo con un pequeño retraso adicional (el reenvío se hace en tiempo real desde los standby redo logs, con Active Data Guard, o al archivarlos).

---

## 6. Ejemplos ilustrativos

### 6.1 Preparar la primaria

```sql
-- Primaria ORCL_MAD
ALTER DATABASE FORCE LOGGING;
ALTER DATABASE FLASHBACK ON;

-- 3 grupos de online redo de 2 GB → 4 grupos de standby redo logs de 2 GB
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 11 ('+RECO') SIZE 2G;
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 12 ('+RECO') SIZE 2G;
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 13 ('+RECO') SIZE 2G;
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 14 ('+RECO') SIZE 2G;

ALTER SYSTEM SET log_archive_config = 'DG_CONFIG=(ORCL_MAD,ORCL_BCN)' SCOPE = BOTH;
ALTER SYSTEM SET log_archive_dest_2 =
  'SERVICE=ORCL_BCN ASYNC NOAFFIRM VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_BCN'
  SCOPE = BOTH;
ALTER SYSTEM SET log_archive_dest_state_2 = 'DEFER' SCOPE = BOTH;   -- se habilita al terminar la creación
ALTER SYSTEM SET fal_server = 'ORCL_BCN' SCOPE = BOTH;
ALTER SYSTEM SET standby_file_management = 'AUTO' SCOPE = BOTH;
```

**Qué representa:** la primaria queda preparada para enviar redo a `ORCL_BCN` (diferido hasta que la standby exista) y para actuar como standby en el futuro.

### 6.2 Red: `tnsnames.ora` y listener estático

```text
# tnsnames.ora (en ambos servidores)
ORCL_MAD =
  (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = db-mad.example.local)(PORT = 1521))
    (CONNECT_DATA = (SERVER = DEDICATED)(SERVICE_NAME = ORCL_MAD)))
ORCL_BCN =
  (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = db-bcn.example.local)(PORT = 1521))
    (CONNECT_DATA = (SERVER = DEDICATED)(SERVICE_NAME = ORCL_BCN)))
```

```text
# listener.ora de la standby: registro estático para conectar en NOMOUNT
SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = ORCL_BCN)
      (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
      (SID_NAME = ORCL)))
```

**Qué representa:** la resolución de nombres para ambos miembros y el registro estático que permite a RMAN conectarse a la instancia de la standby antes de que exista la base de datos (el registro dinámico solo funciona con la base de datos montada o abierta). Con el Broker se usa además un servicio estático específico (`<db_unique_name>_DGMGRL`) en algunas versiones.

### 6.3 Arrancar la instancia de la standby

```bash
# En db-bcn: password file copiado de la primaria
scp db-mad:$ORACLE_HOME/dbs/orapwORCL $ORACLE_HOME/dbs/orapwORCL
echo "db_name=ORCL" > /tmp/initORCL_aux.ora
sqlplus / as sysdba <<'EOF'
STARTUP NOMOUNT PFILE='/tmp/initORCL_aux.ora';
EOF
```

**Qué representa:** una instancia "vacía" que RMAN usará como auxiliar para la duplicación.

### 6.4 Duplicación desde la base de datos activa

```text
rman target sys@ORCL_MAD auxiliary sys@ORCL_BCN

RUN {
  ALLOCATE CHANNEL p1 TYPE DISK;
  ALLOCATE CHANNEL p2 TYPE DISK;
  ALLOCATE AUXILIARY CHANNEL s1 TYPE DISK;
  ALLOCATE AUXILIARY CHANNEL s2 TYPE DISK;
  DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
    USING COMPRESSED BACKUPSET SECTION SIZE 16G
    SPFILE
      SET db_unique_name='ORCL_BCN'
      SET log_archive_dest_2='SERVICE=ORCL_MAD ASYNC NOAFFIRM VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=ORCL_MAD'
      SET fal_server='ORCL_MAD'
      SET control_files='+DATA','+RECO'
      SET db_create_file_dest='+DATA'
      SET db_recovery_file_dest='+RECO'
    NOFILENAMECHECK;
}
```

**Qué representa:** RMAN crea el spfile de la standby con los ajustes indicados, el control file de standby y copia todos los datafiles en paralelo como backup sets comprimidos por secciones. `NOFILENAMECHECK` permite que las rutas coincidan con las de la primaria (en otro servidor). La compresión del transporte de RMAN puede tener implicaciones de licencia según el algoritmo.

### 6.5 Iniciar la aplicación y habilitar el transporte

```sql
-- En la standby
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;

-- En la primaria
ALTER SYSTEM SET log_archive_dest_state_2 = 'ENABLE' SCOPE = BOTH;
ALTER SYSTEM ARCHIVE LOG CURRENT;
```

```sql
-- En la standby: comprobar la aplicación
SELECT process, status, thread#, sequence# FROM v$managed_standby WHERE process LIKE 'MRP%';  -- vista desaprobada
SELECT name, action, sequence# FROM v$dataguard_process WHERE name LIKE 'MRP%' OR name LIKE 'PR%';
```

**Qué representa:** la standby empieza a aplicar en segundo plano (en tiempo real, al existir standby redo logs) y la primaria comienza a enviarle redo.

### 6.6 Abrir en solo lectura con aplicación (Active Data Guard)

```sql
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
ALTER DATABASE OPEN READ ONLY;
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;

SELECT open_mode FROM v$database;   -- READ ONLY WITH APPLY
```

**Qué representa:** la standby atiende consultas con datos actualizados en tiempo real. Este modo **requiere licencia de Active Data Guard**; abrirla en solo lectura y reanudar la aplicación activa automáticamente la funcionalidad, por lo que debe controlarse en entornos sin la licencia.

### 6.7 Snapshot standby para pruebas

```sql
-- En la standby
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
ALTER DATABASE CONVERT TO SNAPSHOT STANDBY;
ALTER DATABASE OPEN;
-- ... pruebas de la aplicación con datos reales (lectura/escritura) ...
SHUTDOWN IMMEDIATE
STARTUP MOUNT
ALTER DATABASE CONVERT TO PHYSICAL STANDBY;
-- reiniciar en MOUNT y reanudar la aplicación
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

**Qué representa:** pruebas sobre una copia real de producción sin perder la protección (el redo se sigue recibiendo). Al volver, los cambios de prueba se descartan y se aplica todo el redo acumulado.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle standby física | PostgreSQL standby física |
|---|---|---|
| Creación | `RMAN DUPLICATE ... FOR STANDBY FROM ACTIVE DATABASE` | `pg_basebackup -R` |
| Identificación | Mismo DBID, distinto `DB_UNIQUE_NAME` | Mismo `system_identifier`, distinto `application_name` |
| Archivos de log en la standby | Standby redo logs (recepción) + archived logs | `pg_wal` |
| Datafiles nuevos | Automático con `STANDBY_FILE_MANAGEMENT=AUTO` | Automático (forma parte del WAL); tablespaces requieren rutas existentes |
| Lectura con aplicación | Active Data Guard (licencia) | Hot standby (incluido) |
| Standby temporalmente escribible | Snapshot standby | No nativo |
| Parámetros | Deben mantenerse en ambos lados | Deben mantenerse en ambos lados (o gestionarlos con Patroni) |

---

## 8. Enfoque profesional DBA

- **Preparar la primaria** completa antes de crear la standby: FORCE LOGGING, Flashback, SRLs, parámetros, password file, red.
- **Crear la standby con RMAN** (`DUPLICATE FROM ACTIVE DATABASE`, con secciones y paralelismo para bases de datos grandes).
- **Usar `STANDBY_FILE_MANAGEMENT=AUTO`** y verificar el espacio en la standby.
- **Dimensionar la standby** como la primaria y supervisar su capacidad de aplicación.
- **Controlar el uso de Active Data Guard** según las licencias.
- **Mantener los parámetros, tempfiles y redo logs** coherentes entre miembros.
- **Aprovechar la standby** para backups, validación de parches y pruebas (snapshot standby).
- **Documentar** la configuración y los procedimientos de creación y reconstrucción.

---

## 9. Consideraciones técnicas

- **Misma versión de software** en primaria y standby (salvo procedimientos de actualización específicos).
- **El listener estático** es necesario para la creación y para que el Broker gestione reinicios.
- **Sin standby redo logs**, no hay aplicación en tiempo real.
- **`STANDBY_FILE_MANAGEMENT=MANUAL`** detiene la aplicación al añadir datafiles.
- **Abrir la standby con aplicación** activa Active Data Guard (licencia).
- **La snapshot standby** requiere FRA y no puede ser destino de failover inmediato.
- **Operaciones NOLOGGING** sin FORCE LOGGING corrompen la standby.
- **Multitenant:** la standby contiene todo el CDB; las PDBs enchufadas pueden requerir pasos adicionales.

---

## 10. Resumen conceptual

- Una **standby física** es una copia **bloque a bloque** de la primaria, con el mismo DBID y distinto `DB_UNIQUE_NAME`, sincronizada con **Redo Apply**.
- Modos: **MOUNTED** (aplicando), **READ ONLY** (sin aplicar), **READ ONLY WITH APPLY** (Active Data Guard) y **snapshot standby** (lectura/escritura temporal).
- **Standby redo logs** (mismo tamaño, un grupo más por thread) habilitan la aplicación en tiempo real.
- Se crea normalmente con **`RMAN DUPLICATE ... FOR STANDBY FROM ACTIVE DATABASE`**, tras preparar la primaria, la red (listener estático), el password file y una instancia en NOMOUNT.
- **`STANDBY_FILE_MANAGEMENT=AUTO`** y **FORCE LOGGING** son esenciales para su mantenimiento.
- Sirve para **failover/switchover**, **DR**, **backups**, **consultas** (ADG) y **pruebas** (snapshot standby).

---

## 11. Referencias y documentación

- [Oracle Data Guard Concepts and Administration 19c — Creating a Physical Standby Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Data Guard Concepts and Administration — Managing Physical and Snapshot Standby Databases](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database Backup and Recovery Reference — DUPLICATE](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
- [Oracle Database Net Services Administrator's Guide — Static service registration](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Data Guard Concepts and Administration 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/sbydb/)
- [Oracle Database 19c Licensing Information User Manual (Active Data Guard)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

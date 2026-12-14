# Semana 42 · Día 5 — Backup y recuperación avanzada: Recovery catalog

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Recovery catalog (catálogo de recuperación de RMAN)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

El **catálogo de recuperación** (*recovery catalog*) es un **esquema de base de datos**, ubicado en una base de datos distinta de las que se respaldan, en el que RMAN almacena una copia ampliada de sus **metadatos**: estructura de las bases de datos objetivo, backups, copias, archived logs, configuración, historial de trabajos y scripts almacenados.

Complementa al **control file** de cada base de datos objetivo, que es siempre la fuente primaria del repositorio de RMAN (S42D1).

### 1.2 Propósito

- **Conservar el historial** de backups más allá del límite del control file (`CONTROL_FILE_RECORD_KEEP_TIME`).
- **Centralizar** los metadatos de muchas bases de datos en un solo lugar.
- Almacenar **scripts RMAN** reutilizables, locales o globales.
- Permitir funciones que lo **requieren**: backups `KEEP FOREVER`, uso de backups entre primario y standbys de Data Guard, ciertos informes históricos.
- Facilitar la **recuperación** cuando se pierden todos los control files.
- Ofrecer **informes** consolidados mediante vistas SQL.

### 1.3 Importancia y contexto

En organizaciones con decenas o cientos de bases de datos Oracle, el catálogo es una pieza central de la gestión de backups: un único lugar donde consultar qué se respaldó, cuándo, dónde y con qué resultado. En entornos con Data Guard, es prácticamente imprescindible.

No es obligatorio: muchas bases de datos funcionan sin catálogo, solo con el control file. La decisión depende de la escala, de la retención requerida y de las funciones necesarias.

---

## 2. Fundamentos y conceptos

### 2.1 Repositorio en el control file frente a catálogo

| Aspecto | Solo control file | Control file + catálogo |
|---|---|---|
| Ubicación de los metadatos | En cada base de datos objetivo | Además, en una base de datos central |
| Retención del historial | Limitada: registros reutilizables se pueden sobrescribir tras `CONTROL_FILE_RECORD_KEEP_TIME` días (por defecto 7) | Tanto como se quiera |
| Scripts almacenados | No | Sí (locales y globales) |
| `KEEP FOREVER` | No | Sí |
| Data Guard: usar backups de un standby en el primario | Limitado | Sí |
| Informes centralizados de muchas bases de datos | No | Sí (vistas `RC_*`) |
| Dependencias | Ninguna adicional | Otra base de datos que hay que mantener, respaldar y proteger |

### 2.2 Registros reutilizables del control file

El control file tiene secciones de registros:

- **No reutilizables:** estructura de la base de datos (datafiles, tablespaces, redo logs). Se conservan siempre.
- **Reutilizables (circulares):** backups, copias, archived logs, historial de logs. Tras `CONTROL_FILE_RECORD_KEEP_TIME` días, sus entradas pueden sobrescribirse cuando se necesita espacio (o el control file crece para alojarlas).

Si un registro de backup se sobrescribe, RMAN "olvida" ese backup aunque siga existiendo físicamente. Con un catálogo, el registro **persiste** en el catálogo (siempre que se resincronice antes de que se sobrescriba). Sin catálogo, hay que configurar `CONTROL_FILE_RECORD_KEEP_TIME` mayor que la ventana de retención.

### 2.3 Sincronización

La información fluye del control file al catálogo mediante **resincronización**:

- **Automática:** RMAN resincroniza cuando se conecta al objetivo y al catálogo y ejecuta comandos como `BACKUP`, `DELETE`, `CROSSCHECK`, entre otros.
- **Manual:** `RESYNC CATALOG;` (por ejemplo, tras operaciones hechas sin conexión al catálogo).
- **Parcial vs completa:** la parcial transfiere información de backups y archived logs; la completa incluye además cambios estructurales (nuevos datafiles, tablespaces). RMAN hace resincronizaciones completas usando un **snapshot control file** (copia temporal coherente del control file, cuya ubicación se configura con `CONFIGURE SNAPSHOT CONTROLFILE NAME`).

Si las operaciones de backup se ejecutan **sin conectar al catálogo**, se registran solo en el control file y llegarán al catálogo en la siguiente resincronización (siempre que no se hayan sobrescrito antes).

### 2.4 DBID

Cada base de datos se identifica en el catálogo por su **DBID** (identificador numérico único generado al crearla) y, en Data Guard, por su **`DB_UNIQUE_NAME`**. El DBID también es necesario para restaurar el control file desde un autobackup cuando no hay ni control file ni catálogo disponibles (`SET DBID`). Conviene **registrar el DBID** de cada base de datos en la documentación.

---

## 3. Arquitectura y componentes

### 3.1 Esquema general

```text
┌───────────────────────┐    ┌───────────────────────┐    ┌───────────────────────┐
│ BD objetivo PROD1     │    │ BD objetivo PROD2     │    │ Standby PROD1_DR      │
│ control file          │    │ control file          │    │ control file          │
└──────────┬────────────┘    └──────────┬────────────┘    └──────────┬────────────┘
           │   rman target ... catalog rco@CATDB                     │
           └──────────────────────────────┼──────────────────────────┘
                                          ▼
                         ┌────────────────────────────────────┐
                         │ Base de datos del catálogo (CATDB) │
                         │  Esquema RCO (propietario)         │
                         │   tablas internas + vistas RC_*    │
                         │   scripts almacenados              │
                         │  (opcional) catálogos virtuales    │
                         └────────────────────────────────────┘
```

### 3.2 Componentes

| Componente | Función |
|---|---|
| **Base de datos del catálogo** | Base de datos Oracle dedicada (o compartida con otras funciones de gestión) que aloja el catálogo |
| **Propietario del catálogo** | Usuario con el rol **`RECOVERY_CATALOG_OWNER`** y cuota en su tablespace; dueño de las tablas del catálogo |
| **Tablas y paquetes del catálogo** | Creados con `CREATE CATALOG`; su versión debe ser compatible con los clientes RMAN que se conecten |
| **Vistas `RC_*`** | Vistas de consulta: `RC_DATABASE`, `RC_DATABASE_INCARNATION`, `RC_BACKUP_SET`, `RC_BACKUP_PIECE`, `RC_DATAFILE_COPY`, `RC_ARCHIVED_LOG`, `RC_RMAN_BACKUP_JOB_DETAILS`, `RC_RMAN_STATUS`, `RC_STORED_SCRIPT`... |
| **Scripts almacenados** | Scripts RMAN guardados en el catálogo, **locales** (de una base de datos) o **globales** (para cualquiera) |
| **Catálogo virtual privado** (VPC) | Subconjunto del catálogo visible para un usuario, limitado a ciertas bases de datos; permite delegar sin dar acceso a todo |

### 3.3 Compatibilidad de versiones

- La **versión del esquema del catálogo** debe ser **igual o superior** a la del cliente RMAN que se conecta.
- Tras actualizar los clientes RMAN a una versión nueva, hay que ejecutar **`UPGRADE CATALOG`**.
- Un mismo catálogo puede dar servicio a bases de datos de versiones distintas, siempre que su versión sea igual o superior a la del cliente RMAN más reciente.
- La matriz exacta de compatibilidad está en la documentación (*RMAN Compatibility Matrix*).

### 3.4 Licencia

La documentación de licencias de Oracle contempla condiciones específicas para el uso de una base de datos como repositorio del catálogo de RMAN. Deben consultarse en el *Database Licensing Information User Manual* de la versión correspondiente antes de dimensionar la base de datos del catálogo.

---

## 4. Funcionamiento interno

### 4.1 Creación y registro paso a paso

1. **Preparar la base de datos del catálogo** (preferiblemente en un servidor distinto de las bases de datos productivas).
2. **Crear un tablespace** y el **usuario propietario**, con el rol `RECOVERY_CATALOG_OWNER`.
3. Conectar RMAN **solo al catálogo** y ejecutar **`CREATE CATALOG;`**.
4. Para cada base de datos objetivo, conectar RMAN a la base de datos **y** al catálogo y ejecutar **`REGISTER DATABASE;`**: RMAN realiza una resincronización completa y copia al catálogo los metadatos existentes en el control file.
5. Desde ese momento, ejecutar los backups conectando también al catálogo.

### 4.2 Qué ocurre al ejecutar un backup con catálogo

1. RMAN se conecta al objetivo y al catálogo.
2. Comprueba que la base de datos está registrada (por DBID) y en qué incarnation.
3. Si es necesario, **resincroniza** (incluido cualquier backup registrado solo en el control file).
4. Realiza el backup; la información se escribe en el control file.
5. Al terminar, resincroniza el catálogo con los nuevos registros.

Si el catálogo no está disponible, el backup puede ejecutarse **solo con el control file** (conectando sin `CATALOG`, o con `NOCATALOG`) y resincronizarse después. Por eso **el catálogo no debe ser un punto único de fallo** de la estrategia de backup.

### 4.3 Incarnations

Cada vez que una base de datos se abre con `RESETLOGS`, se crea una nueva **incarnation**. El catálogo registra todas las incarnations (`RC_DATABASE_INCARNATION`, `LIST INCARNATION`), lo que permite:

- Saber a qué incarnation pertenece cada backup y archived log.
- Recuperar a un punto de una incarnation anterior (`RESET DATABASE TO INCARNATION n`), situación que se estudiará en la semana 43.

### 4.4 Data Guard y el catálogo

En una configuración Data Guard, todas las bases de datos (primaria y standbys) comparten el **DBID** y se distinguen por `DB_UNIQUE_NAME`. Con catálogo:

- Los backups realizados en un **standby físico** (por ejemplo, para descargar al primario) son **utilizables para restaurar el primario** y viceversa, porque el catálogo los conoce todos y los asocia a la misma base de datos.
- La configuración RMAN puede definirse por `DB_UNIQUE_NAME` (`CONFIGURE ... FOR DB_UNIQUE_NAME`).
- Sin catálogo, cada control file solo conoce sus propios backups.

### 4.5 Scripts almacenados

```text
CREATE [GLOBAL] SCRIPT nombre { ...comandos RMAN... }
EXECUTE [GLOBAL] SCRIPT nombre [USING argumentos];
PRINT SCRIPT, LIST SCRIPT NAMES, REPLACE SCRIPT, DELETE SCRIPT
```

- Los scripts **locales** se asocian a la base de datos objetivo conectada.
- Los scripts **globales** pueden ejecutarse contra cualquier base de datos registrada.
- Admiten **sustitución de variables** (`&1`, `&2`) pasadas con `USING`.
- Centralizan la lógica de backup: un cambio en el script global afecta a todas las bases de datos que lo usan.

### 4.6 Catálogos virtuales privados

Permiten que distintos equipos usen el **mismo** catálogo físico viendo solo **sus** bases de datos:

1. El propietario del catálogo base concede permisos sobre bases de datos concretas (`GRANT CATALOG FOR DATABASE ... TO usuario`), y opcionalmente el derecho a registrar bases de datos nuevas (`GRANT REGISTER DATABASE TO usuario`).
2. El usuario se conecta como su propio catálogo virtual y solo ve y modifica los metadatos autorizados.

El mecanismo de implementación cambió en versiones recientes (basado en Virtual Private Database desde 12.1.0.2); los pasos exactos de creación dependen de la versión y deben consultarse en la documentación.

---

## 5. Conceptos técnicos importantes

### 5.1 Protección del catálogo

El catálogo es, a su vez, una base de datos que debe protegerse:

- Ejecutarla en **ARCHIVELOG**, con **backups RMAN propios** (usando su control file como repositorio, **no** el propio catálogo).
- Ubicarla **fuera** de los servidores y del almacenamiento de las bases de datos que cataloga: si un desastre destruye el entorno productivo, el catálogo debe sobrevivir.
- Considerar su **alta disponibilidad** (Data Guard) en entornos grandes.
- Si se pierde el catálogo, los control files de cada base de datos conservan la información reciente; con `RESYNC CATALOG` tras recrearlo/restaurarlo, se recupera lo que los control files aún tengan (el historial antiguo, más allá de `CONTROL_FILE_RECORD_KEEP_TIME`, se perdería).

### 5.2 `CONTROL_FILE_RECORD_KEEP_TIME` con catálogo

Incluso con catálogo, conviene que `CONTROL_FILE_RECORD_KEEP_TIME` sea **mayor que el intervalo entre resincronizaciones**: si un registro se sobrescribe en el control file antes de llegar al catálogo, se pierde. Un valor de varios días por encima de la frecuencia de backup es lo habitual.

### 5.3 Mantenimiento del catálogo

| Tarea | Comando |
|---|---|
| Crear | `CREATE CATALOG` |
| Registrar una base de datos | `REGISTER DATABASE` |
| Eliminar una base de datos del catálogo | `UNREGISTER DATABASE` |
| Actualizar el esquema a una nueva versión de RMAN | `UPGRADE CATALOG` (pide confirmación) |
| Fusionar otro catálogo en este | `IMPORT CATALOG usuario@origen` |
| Resincronizar | `RESYNC CATALOG` |
| Eliminar el catálogo | `DROP CATALOG` (destructivo, pide confirmación) |
| Limpiar backups obsoletos/caducados | `DELETE OBSOLETE`, `CROSSCHECK` + `DELETE EXPIRED` por base de datos |

### 5.4 Informes consolidados

Las vistas `RC_*` permiten construir informes de cumplimiento para todas las bases de datos registradas: último backup por base de datos y tipo, trabajos fallidos, tamaño respaldado, archived logs sin respaldar. Ventaja clave frente a consultar `V$` en cada base de datos por separado.

### 5.5 Recuperación del control file con y sin catálogo

| Situación | Procedimiento |
|---|---|
| Con catálogo | `STARTUP NOMOUNT` + `RESTORE CONTROLFILE;` (RMAN sabe en qué backup está) |
| Sin catálogo, con autobackup | `STARTUP NOMOUNT` + `SET DBID n;` + `RESTORE CONTROLFILE FROM AUTOBACKUP;` (RMAN busca el autobackup por su formato de nombre en la FRA o en la ubicación configurada) |
| Sin catálogo y sin autobackup | Localizar manualmente la pieza que contiene el control file (`RESTORE CONTROLFILE FROM '/ruta/pieza'`), o recrear el control file con `CREATE CONTROLFILE` |

El autobackup de control file (S42D1) y el registro del DBID son las salvaguardas cuando no hay catálogo.

---

## 6. Ejemplos ilustrativos

### 6.1 Crear el catálogo

```sql
-- En la base de datos del catálogo (CATDB)
CREATE TABLESPACE rman_cat DATAFILE SIZE 2G AUTOEXTEND ON NEXT 512M MAXSIZE 32G;

CREATE USER rco IDENTIFIED BY "********"
       DEFAULT TABLESPACE rman_cat
       QUOTA UNLIMITED ON rman_cat;

GRANT RECOVERY_CATALOG_OWNER TO rco;
```

```text
$ rman catalog rco@CATDB
RMAN> CREATE CATALOG;
recovery catalog created
```

**Qué representa:** un esquema dedicado con su propio tablespace y el rol que permite poseer las estructuras del catálogo. `CREATE CATALOG` crea las tablas, vistas y paquetes en la versión del cliente RMAN utilizado.

### 6.2 Registrar una base de datos

```text
$ rman target / catalog rco@CATDB
connected to target database: PROD1 (DBID=2847561930)
connected to recovery catalog database

RMAN> REGISTER DATABASE;
database registered in recovery catalog
starting full resync of recovery catalog
full resync complete
```

**Qué representa:** la base de datos PROD1 (identificada por su DBID) queda registrada y sus metadatos actuales se copian al catálogo.

### 6.3 Script global almacenado

```text
RMAN> CREATE GLOBAL SCRIPT backup_diario
      COMMENT 'Nivel &1 + archivelogs + limpieza'
      {
        BACKUP INCREMENTAL LEVEL &1 DATABASE TAG 'L&1_DIARIO' PLUS ARCHIVELOG;
        DELETE NOPROMPT OBSOLETE;
      }

RMAN> RUN { EXECUTE GLOBAL SCRIPT backup_diario USING 1; }
```

**Qué representa:** un único script mantenido en el catálogo, parametrizado con el nivel incremental, que puede ejecutarse contra cualquier base de datos registrada. Cambiarlo una vez afecta a todas.

### 6.4 Informe del último backup por base de datos

```sql
-- Conectado como RCO en CATDB
SELECT d.name                                    AS base_datos,
       j.input_type,
       MAX(j.end_time)                           AS ultimo_fin,
       MAX(j.status) KEEP (DENSE_RANK LAST ORDER BY j.end_time) AS ultimo_estado
FROM   rc_rman_backup_job_details j
JOIN   rc_database d ON d.db_key = j.db_key
WHERE  j.input_type IN ('DB INCR', 'DB FULL', 'ARCHIVELOG')
GROUP  BY d.name, j.input_type
ORDER  BY d.name, j.input_type;
```

```text
BASE_DATOS INPUT_TYPE ULTIMO_FIN           ULTIMO_ESTADO
---------- ---------- -------------------- -------------
PROD1      ARCHIVELOG 18-DEC-26 07:04      COMPLETED
PROD1      DB INCR    18-DEC-26 01:22      COMPLETED
PROD2      ARCHIVELOG 17-DEC-26 23:05      FAILED
PROD2      DB INCR    16-DEC-26 01:40      COMPLETED
```

**Interpretación:** en una sola consulta se ve que PROD2 lleva dos días sin backup incremental y que su último backup de archived logs falló: alerta inmediata. Sin catálogo, habría que consultar cada base de datos por separado.

### 6.5 Retención a largo plazo con `KEEP FOREVER`

```text
RMAN> BACKUP DATABASE
        TAG 'CIERRE_ANUAL_2026'
        KEEP FOREVER
        RESTORE POINT cierre_2026;
```

**Qué representa:** un backup de archivado (para requisitos legales o de auditoría) que la política de retención nunca marcará como obsoleto. `KEEP FOREVER` **requiere** catálogo. RMAN crea un punto de restauración y respalda los archived logs necesarios para que el backup sea consistente por sí mismo.

### 6.6 Actualización del catálogo tras actualizar RMAN

```text
$ rman catalog rco@CATDB
RMAN> UPGRADE CATALOG;
recovery catalog owner is RCO
enter UPGRADE CATALOG command again to confirm catalog upgrade

RMAN> UPGRADE CATALOG;
recovery catalog upgraded to version 19.24.00.00.00
```

**Qué representa:** el esquema se adapta a la versión del cliente RMAN; la confirmación doble evita actualizaciones accidentales. La versión mostrada es ilustrativa.

### 6.7 Recuperar un control file sin catálogo (contraste)

```text
RMAN> STARTUP NOMOUNT;
RMAN> SET DBID 2847561930;
RMAN> RESTORE CONTROLFILE FROM AUTOBACKUP;
RMAN> ALTER DATABASE MOUNT;
```

**Qué representa:** sin catálogo y sin control file, RMAN necesita el DBID para buscar el autobackup; con catálogo bastaría `RESTORE CONTROLFILE;`. Este contraste muestra el valor del catálogo y la importancia de documentar el DBID.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle recovery catalog | PostgreSQL |
|---|---|---|
| Catálogo nativo de backups | Sí, en una base de datos central | No: cada `pg_basebackup` tiene su manifiesto; sin registro centralizado |
| Historial y retención | Control file + catálogo | Gestionado por herramientas de terceros (pgBackRest, Barman mantienen su propio repositorio/catálogo) |
| Scripts centralizados | Scripts almacenados en el catálogo | Scripts externos, orquestadores |
| Informes multi-base de datos | Vistas `RC_*` | Herramientas de monitorización externas |

---

## 8. Enfoque profesional DBA

- **Usar un catálogo** cuando haya muchas bases de datos, retenciones largas, Data Guard o necesidad de `KEEP FOREVER` y scripts centralizados.
- **Ubicar la base de datos del catálogo** en infraestructura separada de las bases de datos productivas, en ARCHIVELOG y con su propia estrategia de backup (sin catalogarse a sí misma).
- **No convertir el catálogo en un punto único de fallo:** los backups deben poder ejecutarse y restaurarse con el control file si el catálogo no está disponible.
- **Mantener `CONTROL_FILE_RECORD_KEEP_TIME`** por encima del intervalo de resincronización.
- **Actualizar el catálogo** (`UPGRADE CATALOG`) al actualizar los clientes RMAN.
- **Registrar y documentar el DBID** de cada base de datos.
- **Usar catálogos virtuales** para delegar con mínimo privilegio cuando varios equipos comparten el catálogo.
- **Explotar las vistas `RC_*`** para informes de cumplimiento y alertas centralizadas.
- **Revisar las condiciones de licencia** de la base de datos del catálogo.

---

## 9. Consideraciones técnicas

- **El control file es siempre la fuente primaria**; el catálogo es una copia ampliada que depende de la resincronización.
- **Versión del catálogo ≥ versión del cliente RMAN.**
- **`KEEP FOREVER`** y el uso cruzado de backups entre primario y standby requieren catálogo.
- **Perder el catálogo** no impide restaurar (con control file o autobackup + DBID), pero puede perder historial antiguo y scripts.
- **`DROP CATALOG`** y `UNREGISTER DATABASE` eliminan metadatos; usar con precaución.
- **Seguridad:** el catálogo contiene información sensible sobre la infraestructura (rutas, nombres, estructura); protegerlo con permisos y cifrado de red.
- **Multitenant:** se registra el CDB; los backups de PDBs se registran bajo él.

---

## 10. Resumen conceptual

- El **recovery catalog** es un esquema en una base de datos separada que almacena los metadatos de RMAN de una o varias bases de datos.
- Complementa al **control file** (fuente primaria) y supera su límite de retención (`CONTROL_FILE_RECORD_KEEP_TIME`).
- Se crea con **`CREATE CATALOG`** (propietario con `RECOVERY_CATALOG_OWNER`), se registran bases de datos con **`REGISTER DATABASE`** y se mantiene actualizado mediante **resincronización**.
- Aporta **scripts almacenados**, **`KEEP FOREVER`**, uso de backups entre **primario y standbys**, **informes centralizados** (`RC_*`) y **catálogos virtuales**.
- Debe protegerse como cualquier base de datos crítica y **no** ser un punto único de fallo.
- Sin catálogo, el **autobackup de control file** y el **DBID** documentado son imprescindibles.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Managing a Recovery Catalog* y *Managing Recovery Catalog Access with Virtual Private Catalogs*
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entradas *CREATE CATALOG*, *REGISTER DATABASE*, *RESYNC CATALOG*, *UPGRADE CATALOG*, *CREATE SCRIPT*, *IMPORT CATALOG*, y la sección *Recovery Catalog Views* (`RC_*`)
- [Oracle Database 19c Reference — CONTROL_FILE_RECORD_KEEP_TIME](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/CONTROL_FILE_RECORD_KEEP_TIME.html)
- [Oracle Data Guard Concepts and Administration — Using RMAN to Back Up and Restore Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

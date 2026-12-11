# CDB y PDB: arquitectura multitenant

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los conceptos básicos de la arquitectura multitenant (CDB, `CDB$ROOT`, `PDB$SEED`, PDB, usuarios comunes y locales, servicios) se presentaron en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.5), y una comparación con los clústeres de PostgreSQL en [S14D2](S14D2_CLUSTERS.md) (sección 3.5). Este documento estudia la arquitectura multitenant **en profundidad**: la organización del **diccionario** (objetos comunes, enlaces de metadatos y de datos), los **contenedores de aplicación**; los **usuarios, roles y privilegios comunes y locales** y la cláusula `CONTAINER`; la **conexión** a una PDB (servicios, `ALTER SESSION SET CONTAINER`); el **ciclo de vida** de las PDB (creación desde la semilla, **clonación** local y remota, clonación en caliente, **clones actualizables**, **desconexión y conexión** con manifiesto XML o archivo `.pdb`, **reubicación**, eliminación); los **modos de apertura** y la conservación del estado; los **parámetros** por PDB; el ***undo* local**; la **gestión de recursos** (planes de la CDB, límites de memoria, E/S y CPU por PDB); el **aislamiento** con perfiles de bloqueo (*lockdown profiles*); las **copias y la recuperación** por PDB; el **parcheo y las actualizaciones** con PDB; la **conversión** de una no-CDB en PDB; las **vistas** `CDB_*` y `CON_ID`; y las consideraciones de **licencia**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

La **arquitectura multitenant** (introducida en 12c) divide una base de datos Oracle en:

- Una **base de datos contenedora** (**CDB**, *container database*): la base física completa, con su instancia, sus archivos de control, su *redo* y su diccionario común.
- Una o varias **bases de datos conectables** (**PDB**, *pluggable databases*): colecciones portátiles de esquemas, objetos y datos que **las aplicaciones ven como bases independientes**.

Desde **21c**, la arquitectura no-CDB ya no está soportada, y en 19c está **obsoleta**: toda base nueva es una CDB con al menos una PDB. Para el DBA de Oracle, multitenant no es una opción avanzada, sino el **modelo de administración estándar**.

Sus objetivos son:

| Objetivo | Cómo lo consigue |
| --- | --- |
| **Consolidación** | Varias bases (PDB) comparten una instancia: una SGA, un conjunto de procesos, un *redo* |
| **Aprovisionamiento rápido** | Crear o clonar una PDB en segundos o minutos |
| **Movilidad** | Desconectar una PDB de una CDB y conectarla a otra (otra máquina, otra versión) |
| **Gestión de "muchos como uno"** | Copias, parches, actualizaciones y Data Guard a nivel de CDB para todas sus PDB |
| **Separación de responsabilidades** | Administradores de la CDB frente a administradores de cada PDB |

El DBA debe dominar el ciclo de vida de las PDB, la seguridad común y local, la gestión de recursos entre PDB y las implicaciones operativas (recuperación, parcheo, licencias).

---

## 2. Fundamentos y conceptos

### 2.1. Contenedores

| Contenedor | `CON_ID` | Contenido |
| --- | --- | --- |
| CDB completa | 0 (en vistas: dato de toda la CDB) | — |
| **`CDB$ROOT`** | 1 | Metadatos y objetos **comunes** suministrados por Oracle (diccionario, paquetes `DBMS_*`), usuarios comunes; **no** debe contener datos de aplicación |
| **`PDB$SEED`** | 2 | Plantilla de solo lectura para crear PDB nuevas |
| **PDB** | 3 en adelante | Esquemas, datos y metadatos de una aplicación o cliente |
| Contenedor raíz de aplicación (opcional) | — | Raíz de un **contenedor de aplicación**: objetos comunes de una aplicación compartidos por varias PDB de aplicación |

Cada contenedor tiene sus propios **tablespaces** `SYSTEM` y `SYSAUX` (y, con *undo* local, su *undo*), y sus archivos de datos; los **archivos de control** y el ***redo*** son de la CDB.

### 2.2. El diccionario en una CDB

| Elemento | Funcionamiento |
| --- | --- |
| Objetos de Oracle | Sus **metadatos** se guardan en `CDB$ROOT`; cada PDB contiene **enlaces de metadatos** (*metadata links*) a ellos, en lugar de copias completas |
| Enlaces de datos (*data links*, antes *object links*) | Algunos objetos comunes comparten también los **datos** desde la raíz (por ejemplo, ciertos repositorios de AWR) |
| Objetos locales | Los objetos de usuario de una PDB están solo en ella |
| Consecuencia | Una PDB contiene únicamente sus objetos propios y los "huecos" del diccionario que apuntan a la raíz: eso permite **desconectarla** y **conectarla** en otra CDB (de la misma versión, o actualizándola) |

### 2.3. Usuarios, roles y privilegios comunes y locales

| Concepto | Descripción |
| --- | --- |
| **Usuario común** | Existe en la raíz y en **todas** las PDB (actuales y futuras) con la misma identidad; su nombre debe empezar por el prefijo **`C##`** (`COMMON_USER_PREFIX`) salvo los de Oracle (`SYS`, `SYSTEM`) |
| **Usuario local** | Existe solo en **una** PDB; nombre sin prefijo |
| **Rol común** / local | Igual que los usuarios (`C##` para los comunes) |
| **Privilegio concedido en común** (`CONTAINER = ALL`) | El privilegio se aplica en todos los contenedores |
| **Privilegio concedido localmente** (`CONTAINER = CURRENT`) | Solo en el contenedor actual |
| **Administrador de la PDB** | Usuario local con el rol `PDB_DBA` creado al crear la PDB desde la semilla |

Un usuario común no tiene acceso a una PDB salvo que tenga `CREATE SESSION` (o `SET CONTAINER`) **en ella**, concedido en común o localmente. Los usuarios comunes son para la **administración de la CDB** (DBA, monitoreo, copias); los usuarios de las aplicaciones son **locales** de su PDB.

### 2.4. Conexión a una PDB

| Mecanismo | Detalle |
| --- | --- |
| **Servicio por defecto** | Cada PDB registra en el *listener* un servicio con su nombre (por ejemplo, `erppdb.empresa.local`) |
| **Servicios propios** | Se crean servicios adicionales por PDB (con `DBMS_SERVICE` o, en RAC y Oracle Restart, `srvctl`) para las aplicaciones: separar cargas, Application Continuity ([S11D1](S11D1_TRANSACCIONES.md)), *failover* |
| `ALTER SESSION SET CONTAINER = pdb` | Un usuario común con el privilegio `SET CONTAINER` cambia de contenedor dentro de la sesión (habitual para el DBA desde `CDB$ROOT`) |
| Conexión local `/ as sysdba` | Se conecta a `CDB$ROOT`; la variable de entorno **`ORACLE_PDB_SID`** (19c+, con un disparador de inicio de sesión) permite conectarse directamente a una PDB |

Las aplicaciones deben conectarse siempre a un **servicio** de su PDB, nunca a la raíz ni mediante el SID.

### 2.5. Modos de apertura

| Modo | Uso |
| --- | --- |
| `MOUNTED` | Cerrada (la CDB puede estar abierta) |
| **`READ WRITE`** | Normal |
| `READ ONLY` | Solo lectura (por ejemplo, fuente de clones) |
| `MIGRATE` | Actualización de versión |
| `RESTRICTED` | Solo usuarios con `RESTRICTED SESSION` (por ejemplo, tras conectar una PDB con violaciones pendientes) |

Al arrancar la CDB, las PDB quedan en `MOUNTED` salvo que se haya **guardado su estado** (`ALTER PLUGGABLE DATABASE ... SAVE STATE`), en cuyo caso se abren automáticamente en el modo guardado; en RAC y Oracle Restart, los servicios gestionados por Clusterware abren las PDB.

### 2.6. *Undo* local y compartido

| Modo | Funcionamiento | Versión |
| --- | --- | --- |
| *Undo* **compartido** | Un tablespace de *undo* en la raíz para todas las PDB | 12.1 (y opción en versiones posteriores) |
| ***Undo* local** | Cada PDB tiene su propio tablespace de *undo* | Por defecto en CDB nuevas desde 12.2 |

El *undo* local es necesario para la **clonación en caliente**, la **reubicación** en línea, los **clones actualizables** y la recuperación a un punto en el tiempo de una PDB con mayor flexibilidad. Se consulta en `DATABASE_PROPERTIES` (`LOCAL_UNDO_ENABLED`).

### 2.7. Parámetros por PDB

| Aspecto | Detalle |
| --- | --- |
| Parámetros modificables en una PDB | Los que tienen `ISPDB_MODIFIABLE = TRUE` en `V$PARAMETER` (por ejemplo, `OPEN_CURSORS`, `CURSOR_SHARING`, `SGA_TARGET`, `PGA_AGGREGATE_LIMIT`, parámetros del optimizador) |
| Almacenamiento | En el diccionario de la CDB (`PDB_SPFILE$`), no en el SPFILE |
| Herencia | Si la PDB no fija un parámetro, hereda el valor de la raíz |
| Movilidad | Los parámetros de la PDB viajan con ella al desconectarla y conectarla |

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida de una PDB

| Operación | Descripción |
| --- | --- |
| **Crear desde la semilla** | `CREATE PLUGGABLE DATABASE ... ADMIN USER ...`: copia `PDB$SEED` (segundos) y crea el administrador local |
| **Clonar localmente** | `CREATE PLUGGABLE DATABASE nueva FROM origen`: copia de una PDB de la misma CDB; con *undo* local, el origen puede seguir **abierto en lectura y escritura** (*hot clone*) |
| **Clonar de forma remota** | `FROM origen@enlace`: clonación desde otra CDB a través de un enlace de base de datos |
| **Clon actualizable** (*refreshable clone*) | Clon de solo lectura que se **actualiza** periódicamente (manual o automáticamente) aplicando el *redo* del origen; útil para informes, pruebas o como base de migraciones |
| **Copia instantánea** (*snapshot copy*) | Clon que comparte bloques con el origen gracias a funcionalidades del sistema de archivos o del almacenamiento (copia en escritura), muy rápido y con poco espacio |
| **Desconectar** (*unplug*) | `ALTER PLUGGABLE DATABASE ... UNPLUG INTO 'archivo.xml'` (manifiesto con la descripción de la PDB y sus archivos) o `'archivo.pdb'` (archivo comprimido con manifiesto y archivos de datos) |
| **Conectar** (*plug*) | `CREATE PLUGGABLE DATABASE ... USING 'archivo.xml'` con `NOCOPY`, `COPY` o `MOVE` de los archivos; antes, **`DBMS_PDB.CHECK_PLUG_COMPATIBILITY`** comprueba la compatibilidad (versión, opciones, juego de caracteres, parches) |
| **Reubicar** (*relocate*) | `CREATE PLUGGABLE DATABASE ... FROM origen@enlace RELOCATE`: traslada una PDB a otra CDB con una interrupción mínima |
| **Eliminar** | `DROP PLUGGABLE DATABASE ... INCLUDING DATAFILES` (o `KEEP DATAFILES` tras desconectarla) |
| Proxy PDB | PDB local que reenvía las sentencias a una PDB remota (transparencia de ubicación) |

### 3.2. Contenedores de aplicación

Un **contenedor de aplicación** (12.2+) es una raíz de aplicación con sus PDB de aplicación: los objetos **comunes de la aplicación** (tablas de referencia, código, metadatos) se instalan una vez en la raíz de la aplicación y se comparten con todas sus PDB (por ejemplo, una PDB por cliente en una aplicación SaaS), con instalación, actualización y parcheo de la aplicación **centralizados** (`ALTER PLUGGABLE DATABASE APPLICATION ... BEGIN INSTALL / END INSTALL`, sincronización de las PDB). Es un uso más especializado del modelo multitenant.

### 3.3. Gestión de recursos entre PDB

| Mecanismo | Funcionamiento |
| --- | --- |
| **Plan de recursos de la CDB** | Directivas por PDB: **`SHARES`** (proporción de CPU y de servidores paralelos), **`UTILIZATION_LIMIT`** (máximo de CPU), `PARALLEL_SERVER_LIMIT` |
| **Perfiles de rendimiento** (12.2+) | Directivas aplicadas a grupos de PDB por perfil (`DB_PERFORMANCE_PROFILE`) |
| **Memoria por PDB** | `SGA_TARGET`, `SGA_MIN_SIZE`, `DB_CACHE_SIZE`, `SHARED_POOL_SIZE`, `PGA_AGGREGATE_TARGET`, `PGA_AGGREGATE_LIMIT` a nivel de PDB ([S18D2](S18D2_SGA_PGA.md), sección 2.8) |
| **E/S por PDB** | `MAX_IOPS`, `MAX_MBPS` (en algunas plataformas) |
| CPU por PDB (12.2+) | `CPU_COUNT` a nivel de PDB |
| Sesiones | `SESSIONS` a nivel de PDB |
| Planes dentro de la PDB | Cada PDB puede tener su propio plan de Resource Manager para sus usuarios |

Sin gestión de recursos, una PDB con una carga intensa (un proceso por lotes, una consulta desbocada) degrada a todas las demás: el **vecino ruidoso**.

### 3.4. Aislamiento y seguridad

| Mecanismo | Función |
| --- | --- |
| **Perfiles de bloqueo** (*PDB lockdown profiles*, 12.2+) | Restringen lo que se puede hacer dentro de una PDB: sentencias (`ALTER SYSTEM`), opciones, funcionalidades (acceso a la red con `UTL_HTTP`, acceso al sistema operativo, `JAVA`), parámetros modificables; se asignan con `PDB_LOCKDOWN` |
| `PATH_PREFIX` | Limita los directorios del sistema de archivos que pueden usar los objetos `DIRECTORY` de la PDB |
| `CREATE_FILE_DEST` | Ubicación de los archivos de la PDB |
| `PDB_OS_CREDENTIAL` | Usuario del sistema operativo con el que se ejecutan las operaciones externas de la PDB |
| Cifrado (TDE) por PDB | Claves maestras por PDB; modo unido o aislado del almacén de claves |
| Auditoría | Políticas comunes y locales |

### 3.5. Copias, recuperación y alta disponibilidad

| Operación | Ámbito |
| --- | --- |
| Copia de seguridad (RMAN) | De la **CDB completa** (incluidas todas las PDB) o de **PDB concretas** (`BACKUP PLUGGABLE DATABASE`) |
| Restauración y recuperación | De la CDB, de una PDB o de archivos de datos concretos |
| **Recuperación a un punto en el tiempo de una PDB** (PDB PITR) | Una PDB vuelve a un momento anterior sin afectar a las demás (con *undo* local es más directo) |
| *Flashback* de una PDB | `FLASHBACK PLUGGABLE DATABASE` a un SCN, momento o punto de restauración (12.2+) |
| **Data Guard** | Se configura para la **CDB**: todas las PDB se replican juntas; las conmutaciones son de toda la CDB (con matices en versiones recientes para PDB individuales) |
| RAC | La CDB se ejecuta en varias instancias; los servicios de cada PDB pueden asignarse a instancias concretas |

### 3.6. Parcheo y actualizaciones

| Operación | Comportamiento |
| --- | --- |
| Parcheo (RU) | El *home* se parchea una vez; **`datapatch`** aplica los cambios de SQL en **cada contenedor** abierto (y queda pendiente para las PDB cerradas, que lo detectan al abrirse) |
| Actualización de versión de la CDB completa | Todas las PDB se actualizan con la CDB (AutoUpgrade, en paralelo por PDB) |
| **Actualizar desconectando** | Desconectar una PDB de la CDB antigua, conectarla en una CDB de la versión nueva y actualizar **solo esa PDB** (abrirla en modo `MIGRATE` y ejecutar la actualización): permite actualizar PDB de forma escalonada |
| Violaciones al conectar | `PDB_PLUG_IN_VIOLATIONS` muestra las incompatibilidades (parches, opciones, parámetros) que deben resolverse; la PDB puede quedar en `RESTRICTED` hasta corregirlas |

### 3.7. Licencias

| Versión | Consideración (a confirmar con los términos vigentes de Oracle) |
| --- | --- |
| 19c y posteriores | Hasta **3 PDB de usuario** por CDB sin la opción **Multitenant** (en Enterprise Edition) |
| Más PDB de usuario | Requiere la opción Multitenant (en Enterprise Edition) |
| Standard Edition 2 | Número limitado de PDB por CDB |

El parámetro `MAX_PDBS` permite limitar en la CDB el número de PDB de usuario y evitar superar inadvertidamente el umbral de licencia.

---

## 4. Funcionamiento interno

### 4.1. Creación de una PDB desde la semilla

1. Se copian los archivos de datos de `PDB$SEED` (`SYSTEM`, `SYSAUX`, *undo* local, temporales) a la ubicación de la nueva PDB (según `FILE_NAME_CONVERT`, `CREATE_FILE_DEST` u OMF).
2. Se registra la PDB en el diccionario de la CDB y en el archivo de control, con un nuevo `CON_ID`, `DBID` de PDB y GUID.
3. Se crea el **usuario administrador local** con el rol `PDB_DBA`.
4. La PDB queda en `MOUNTED`; al abrirla, se completa su configuración y registra su servicio en el *listener*.

### 4.2. Clonación en caliente

1. Con *undo* local, la PDB de origen sigue abierta en lectura y escritura.
2. Se copian sus archivos de datos (en paralelo); como cambian durante la copia, la copia es "difusa".
3. Se aplica el *redo* generado durante la copia para llevar los archivos a un punto coherente.
4. Se usa el *undo* local de la copia para **revertir** las transacciones que estaban en curso en el origen en ese punto.
5. La nueva PDB queda coherente y se abre.

### 4.3. Desconexión y conexión

```text
 CDB origen                                         CDB destino
 ALTER PLUGGABLE DATABASE erppdb CLOSE;
 ALTER PLUGGABLE DATABASE erppdb UNPLUG INTO '/xfer/erppdb.xml';
   (manifiesto: nombre, GUID, DBID, versión, parches, opciones, parámetros, archivos de datos)
 [archivos de datos en almacenamiento compartido o copiados]
                                                    DBMS_PDB.CHECK_PLUG_COMPATIBILITY('/xfer/erppdb.xml')
                                                    CREATE PLUGGABLE DATABASE erppdb USING '/xfer/erppdb.xml' NOCOPY;
                                                    ALTER PLUGGABLE DATABASE erppdb OPEN;
                                                    (datapatch o actualización si las versiones difieren)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Vistas de una CDB

| Tipo de vista | Ámbito |
| --- | --- |
| `USER_*`, `ALL_*`, `DBA_*` | Contenedor actual |
| **`CDB_*`** | Todos los contenedores, con columna **`CON_ID`** (desde la raíz, para usuarios comunes con privilegios) |
| `V$*` | En la raíz, información de toda la CDB con `CON_ID`; en una PDB, filtrada a esa PDB |
| **`V$CONTAINERS`**, **`V$PDBS`**, `DBA_PDBS`, `CDB_PDBS` | Contenedores, estado y modo de apertura |
| `PDB_PLUG_IN_VIOLATIONS` | Incompatibilidades al conectar o abrir |
| `DBA_PDB_SAVED_STATES` | Estados guardados |
| `CDB_SERVICES` / `V$SERVICES` | Servicios por PDB |
| `SYS_CONTEXT('USERENV', 'CON_NAME')`, `'CON_ID'` | Contenedor actual de la sesión |

### 5.2. Diseño de la consolidación

| Decisión | Criterio |
| --- | --- |
| Qué PDB comparten CDB | Mismos requisitos de versión y parches, de disponibilidad (Data Guard es de la CDB), de ventana de mantenimiento y de rendimiento compatibles |
| Número de PDB | Licencias, recursos de la instancia, impacto de una caída de la CDB (afecta a todas) |
| Gestión de recursos | Plan de la CDB y límites de memoria por PDB desde el principio |
| Seguridad | Usuarios de aplicación locales; administradores comunes con privilegios mínimos; perfiles de bloqueo |
| Servicios | Un servicio por aplicación (o por tipo de carga) en cada PDB |
| Almacenamiento | Ubicaciones por PDB (OMF, `CREATE_FILE_DEST`) |

### 5.3. Multitenant frente a los clústeres de PostgreSQL

| Aspecto | Oracle multitenant | PostgreSQL |
| --- | --- | --- |
| Unidad de instancia | CDB | Clúster |
| Unidad de aplicación | PDB | Base de datos |
| Movilidad física de una unidad | Desconectar / conectar, reubicar, clonar | No (volcado o replicación lógica) |
| Recuperación de una unidad a un punto en el tiempo | PDB PITR, *flashback* de PDB | No (se restaura el clúster) |
| Usuarios | Comunes y locales | Roles globales del clúster |
| Límites de recursos por unidad | Memoria, CPU, E/S, sesiones por PDB | Límites de conexiones por base y rol |
| Diccionario | Común en la raíz con enlaces | Catálogo por base + catálogos compartidos |

---

## 6. Ejemplos ilustrativos

### 6.1. Contenedores y su estado

```sql
-- Desde CDB$ROOT
SHOW CON_NAME
SHOW PDBS

SELECT con_id, name, open_mode, restricted, total_size / 1024 / 1024 / 1024 AS gb
FROM   v$pdbs
ORDER  BY con_id;

SELECT property_value FROM database_properties WHERE property_name = 'LOCAL_UNDO_ENABLED';
```

```text
    CON_ID CON_NAME                       OPEN MODE  RESTRICTED
---------- ------------------------------ ---------- ----------
         2 PDB$SEED                       READ ONLY  NO
         3 ERPPDB                         READ WRITE NO
         4 CRMPDB                         READ WRITE NO
         5 PRUEBAS                        MOUNTED
```

### 6.2. Crear una PDB desde la semilla y guardar su estado

```sql
CREATE PLUGGABLE DATABASE ventaspdb
  ADMIN USER ventas_admin IDENTIFIED BY "&pwd"
  CREATE_FILE_DEST = '+DATA'
  STORAGE (MAXSIZE 500G);

ALTER PLUGGABLE DATABASE ventaspdb OPEN;
ALTER PLUGGABLE DATABASE ventaspdb SAVE STATE;       -- se abrirá automáticamente al arrancar la CDB
```

### 6.3. Usuarios comunes y locales

```sql
-- En CDB$ROOT: usuario común para monitoreo de toda la CDB
CREATE USER c##monitoreo IDENTIFIED BY "&pwd" CONTAINER = ALL;
GRANT CREATE SESSION, SELECT ANY DICTIONARY, SET CONTAINER TO c##monitoreo CONTAINER = ALL;

-- En la PDB: usuario local de la aplicación
ALTER SESSION SET CONTAINER = ventaspdb;
CREATE USER app_ventas IDENTIFIED BY "&pwd" DEFAULT TABLESPACE users QUOTA 50G ON users;
GRANT CREATE SESSION TO app_ventas;

SELECT username, common, con_id FROM cdb_users WHERE username IN ('C##MONITOREO', 'APP_VENTAS');
```

### 6.4. Servicio para una aplicación

```sql
ALTER SESSION SET CONTAINER = ventaspdb;
BEGIN
    DBMS_SERVICE.CREATE_SERVICE(service_name => 'ventas_app', network_name => 'ventas_app.empresa.local');
    DBMS_SERVICE.START_SERVICE('ventas_app');
END;
/
```

```text
# tnsnames.ora o cadena EZConnect del cliente
VENTAS = (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = db-erp.empresa.local)(PORT = 1521))
                        (CONNECT_DATA = (SERVICE_NAME = ventas_app.empresa.local)))
```

En RAC u Oracle Restart, los servicios se crean con `srvctl add service -db ERP -pdb VENTASPDB -service ventas_app ...` para que Clusterware los gestione.

### 6.5. Clonación en caliente y clon actualizable

```sql
-- Clon local de una PDB abierta (con undo local)
CREATE PLUGGABLE DATABASE ventas_qa FROM ventaspdb CREATE_FILE_DEST = '+DATA';
ALTER PLUGGABLE DATABASE ventas_qa OPEN;

-- Clon actualizable desde otra CDB, refrescado cada 60 minutos
CREATE PLUGGABLE DATABASE ventas_rpt FROM ventaspdb@cdb_prod_link REFRESH MODE EVERY 60 MINUTES;
ALTER PLUGGABLE DATABASE ventas_rpt OPEN READ ONLY;
```

### 6.6. Desconectar y conectar con comprobación de compatibilidad

```sql
-- En la CDB de origen
ALTER PLUGGABLE DATABASE crmpdb CLOSE IMMEDIATE;
ALTER PLUGGABLE DATABASE crmpdb UNPLUG INTO '/xfer/crmpdb.pdb';      -- archivo con manifiesto y archivos de datos

-- En la CDB de destino
SET SERVEROUTPUT ON
DECLARE
    compatible BOOLEAN;
BEGIN
    compatible := DBMS_PDB.CHECK_PLUG_COMPATIBILITY(pdb_descr_file => '/xfer/crmpdb.pdb', pdb_name => 'CRMPDB');
    DBMS_OUTPUT.PUT_LINE(CASE WHEN compatible THEN 'Compatible' ELSE 'Revisar PDB_PLUG_IN_VIOLATIONS' END);
END;
/
SELECT name, cause, type, message, status FROM pdb_plug_in_violations WHERE name = 'CRMPDB';

CREATE PLUGGABLE DATABASE crmpdb USING '/xfer/crmpdb.pdb' CREATE_FILE_DEST = '+DATA';
ALTER PLUGGABLE DATABASE crmpdb OPEN;
```

### 6.7. Plan de recursos de la CDB

```sql
BEGIN
    DBMS_RESOURCE_MANAGER.CREATE_PENDING_AREA;
    DBMS_RESOURCE_MANAGER.CREATE_CDB_PLAN(plan => 'plan_consolidacion', comment => 'Reparto entre PDB');
    DBMS_RESOURCE_MANAGER.CREATE_CDB_PLAN_DIRECTIVE(plan => 'plan_consolidacion', pluggable_database => 'ERPPDB',
        shares => 4, utilization_limit => 100);
    DBMS_RESOURCE_MANAGER.CREATE_CDB_PLAN_DIRECTIVE(plan => 'plan_consolidacion', pluggable_database => 'CRMPDB',
        shares => 2, utilization_limit => 60);
    DBMS_RESOURCE_MANAGER.CREATE_CDB_PLAN_DIRECTIVE(plan => 'plan_consolidacion', pluggable_database => 'VENTAS_QA',
        shares => 1, utilization_limit => 30);
    DBMS_RESOURCE_MANAGER.VALIDATE_PENDING_AREA;
    DBMS_RESOURCE_MANAGER.SUBMIT_PENDING_AREA;
END;
/
ALTER SYSTEM SET resource_manager_plan = 'plan_consolidacion' SCOPE = BOTH;
```

### 6.8. Perfil de bloqueo

```sql
CREATE LOCKDOWN PROFILE pdb_aplicaciones;
ALTER LOCKDOWN PROFILE pdb_aplicaciones DISABLE STATEMENT = ('ALTER SYSTEM')
    CLAUSE = ('SET') OPTION ALL EXCEPT = ('cursor_sharing', 'optimizer_mode');
ALTER LOCKDOWN PROFILE pdb_aplicaciones DISABLE FEATURE = ('NETWORK_ACCESS', 'OS_ACCESS');

ALTER SESSION SET CONTAINER = ventaspdb;
ALTER SYSTEM SET pdb_lockdown = 'PDB_APLICACIONES' SCOPE = BOTH;
```

Ejemplo ilustrativo: la sintaxis exacta de las cláusulas y los nombres de las funcionalidades deben comprobarse en la documentación de la versión.

### 6.9. Recuperación a un punto en el tiempo de una PDB

```bash
rman target /
```

```text
RMAN> ALTER PLUGGABLE DATABASE crmpdb CLOSE;
RMAN> RUN {
        SET UNTIL TIME "TO_DATE('2026-12-11 09:00:00','YYYY-MM-DD HH24:MI:SS')";
        RESTORE PLUGGABLE DATABASE crmpdb;
        RECOVER PLUGGABLE DATABASE crmpdb;
      }
RMAN> ALTER PLUGGABLE DATABASE crmpdb OPEN RESETLOGS;
```

Las demás PDB siguen funcionando durante la operación. Las copias y la recuperación se estudiarán en profundidad en su módulo.

---

## 7. Enfoque profesional DBA

- **Administrar con el modelo multitenant** como estándar: CDB con PDB, aplicaciones conectadas a servicios de su PDB, nada de datos de aplicación en la raíz.
- **Separar usuarios comunes** (administración, monitoreo, copias, con el prefijo `C##` y privilegios mínimos) de **usuarios locales** (aplicaciones).
- **Dominar el ciclo de vida** de las PDB: creación, clonación en caliente, clones actualizables, desconexión y conexión con comprobación de compatibilidad, reubicación, eliminación.
- **Asegurar el *undo* local** y guardar el estado de apertura de las PDB.
- **Gestionar los recursos** entre PDB (planes de la CDB, límites de memoria, CPU, E/S) y **aislar** con perfiles de bloqueo y restricciones de rutas.
- **Planificar copias, recuperación y Data Guard** sabiendo qué se hace por CDB y qué por PDB.
- **Coordinar parches y actualizaciones** (`datapatch` en todos los contenedores, actualización por desconexión, violaciones al conectar).
- **Controlar las licencias** (número de PDB por CDB, `MAX_PDBS`).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Datos de aplicación en `CDB$ROOT` | Problemas de movilidad y de actualización | Siempre en PDB |
| Usuarios de aplicación comunes | Acceso a todas las PDB | Usuarios locales |
| Aplicaciones conectadas con el SID o a la raíz | Sin aislamiento ni movilidad | Servicios de la PDB |
| PDB que no abren tras reiniciar la CDB | Indisponibilidad | `SAVE STATE` o servicios de Clusterware |
| *Undo* compartido | Sin clonación en caliente ni reubicación en línea | *Undo* local |
| Consolidación sin plan de recursos | Vecinos ruidosos | Plan de la CDB y límites por PDB |
| Conectar PDB sin comprobar la compatibilidad | Violaciones y PDB en modo restringido | `CHECK_PLUG_COMPATIBILITY` |
| `datapatch` no aplicado en PDB cerradas | Diccionarios desalineados | Ejecutarlo al abrirlas |
| Superar el número de PDB permitido por la licencia | Incumplimiento | `MAX_PDBS` |
| CDB con PDB de requisitos de disponibilidad muy distintos | Una caída o parada afecta a todas | Agrupar por requisitos |
| Copias solo de la CDB sin saber recuperar una PDB | Recuperaciones más largas de lo necesario | Procedimientos de PDB PITR y *flashback* de PDB |

---

## 9. Resumen conceptual

- La arquitectura **multitenant** divide la base en una **CDB** (instancia, archivos de control, *redo*, diccionario común en **`CDB$ROOT`**, semilla **`PDB$SEED`**) y **PDB** que las aplicaciones ven como bases independientes; desde 21c, toda base es una CDB.
- El **diccionario** se guarda en la raíz y las PDB contienen **enlaces de metadatos**, lo que permite **desconectarlas y conectarlas**; los **contenedores de aplicación** comparten objetos comunes de una aplicación entre varias PDB.
- Hay **usuarios y roles comunes** (prefijo `C##`, en todos los contenedores, para administración) y **locales** (de una PDB, para aplicaciones); los privilegios se conceden con `CONTAINER = ALL` o `CURRENT`.
- Las aplicaciones se conectan a **servicios** de su PDB; el DBA cambia de contenedor con `ALTER SESSION SET CONTAINER`.
- El **ciclo de vida** de una PDB incluye la creación desde la semilla, la **clonación** (en caliente con *undo* local), los **clones actualizables**, las copias instantáneas, la **desconexión y conexión** (manifiesto XML o archivo `.pdb`, con comprobación de compatibilidad), la **reubicación** y la eliminación; los modos de apertura se conservan con `SAVE STATE`.
- Los **parámetros** pueden fijarse por PDB (`ISPDB_MODIFIABLE`); los **recursos** se reparten con planes de la CDB y límites de memoria, CPU y E/S por PDB; los **perfiles de bloqueo** aíslan las PDB.
- Las copias, la recuperación (incluida la **recuperación a un punto en el tiempo de una PDB** y el *flashback* de PDB), el parcheo (`datapatch` por contenedor) y las actualizaciones (también por desconexión) tienen ámbito de CDB o de PDB; Data Guard es de la CDB.
- Las vistas **`CDB_*`** y la columna **`CON_ID`** dan la visión de todos los contenedores; las **licencias** limitan el número de PDB por CDB sin la opción Multitenant.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Multitenant Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database 19c — Concepts: Multitenant Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- [Oracle Database 19c — Multitenant Administrator's Guide: Creating and Removing PDBs (clonación, desconexión, reubicación, clones actualizables)](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/creating-and-removing-pdbs-and-application-containers.html)
- [Oracle Database 19c — Multitenant Administrator's Guide: Managing Security for a Multitenant Environment (usuarios comunes y locales, perfiles de bloqueo)](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database 19c — Administrator's Guide: Managing Resources with Oracle Database Resource Manager (planes de la CDB)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — Backup and Recovery User's Guide: Performing PDB Point-in-Time Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_PDB`, `DBMS_SERVICE`, `DBMS_RESOURCE_MANAGER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database 19c — Reference: `V$PDBS`, `V$CONTAINERS`, `PDB_PLUG_IN_VIOLATIONS`, `MAX_PDBS`, `PDB_LOCKDOWN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database — Licensing Information User Manual (Multitenant)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

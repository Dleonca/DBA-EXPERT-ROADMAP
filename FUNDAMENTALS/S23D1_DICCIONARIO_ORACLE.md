# Diccionario de datos de Oracle

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** el diccionario de datos y los prefijos `USER_`/`ALL_`/`DBA_` se presentaron de forma general en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 5.1), y la organización del diccionario en una CDB (enlaces de metadatos y de datos) en [S18D5](S18D5_CDB_PDB.md) (sección 2.2). Este documento estudia el **diccionario de datos** como herramienta de administración: las **tablas base** del esquema `SYS` y su creación; las **familias de vistas** (`USER_`, `ALL_`, `DBA_`, `CDB_`) y su semántica de visibilidad; las vistas `DICTIONARY` y `DICT_COLUMNS` para orientarse; las vistas más usadas por área (objetos, tablas y columnas, índices, restricciones, almacenamiento, código, dependencias, privilegios, estadísticas, componentes y parches); la **caché del diccionario** en la *shared pool*; la **validez** de los objetos y su recompilación; la generación de DDL con **`DBMS_METADATA`**; las **estadísticas del diccionario** y de los objetos fijos; y la protección del diccionario. Las vistas dinámicas `V$` se estudian en [S23D2](S23D2_VISTAS_DINAMICAS.md); el equivalente de PostgreSQL, en [S22D1](S22D1_CATALOGOS_POSTGRESQL.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El **diccionario de datos** es el conjunto de tablas y vistas de solo lectura (para los usuarios) en las que Oracle describe la base de datos: usuarios, objetos, columnas, restricciones, privilegios, almacenamiento, código, estadísticas, auditoría, componentes instalados. Oracle lo consulta continuamente para analizar sentencias, comprobar privilegios y ejecutar DDL; los administradores, las herramientas y las aplicaciones lo consultan para conocer la estructura y el estado de la base.

Para el DBA es la fuente principal de **inventario**, **diagnóstico** y **automatización**:

- ¿Qué objetos hay, de quién son, cuánto ocupan, cuáles son inválidos?
- ¿Qué depende de esta tabla antes de modificarla?
- ¿Qué privilegios tiene este usuario?
- ¿Qué componentes y parches están instalados?
- ¿Cuál es el DDL exacto de este objeto?

El diccionario es **estático** en el sentido de que describe la estructura persistente (cambia solo con DDL y operaciones administrativas), frente a las vistas **dinámicas** `V$`, que describen el estado en memoria de la instancia ([S23D2](S23D2_VISTAS_DINAMICAS.md)).

---

## 2. Fundamentos y conceptos

### 2.1. Tablas base

| Aspecto | Detalle |
| --- | --- |
| Propietario | **`SYS`** |
| Ubicación | Tablespace `SYSTEM` |
| Creación | Al crear la base, con el *script* interno `sql.bsq` (tablas base); las vistas, con `catalog.sql`, y los paquetes, con `catproc.sql` (DBCA lo hace automáticamente) |
| Ejemplos | `OBJ$` (objetos), `TAB$` (tablas), `COL$` (columnas), `IND$` (índices), `CDEF$`/`CCOL$` (restricciones), `USER$` (usuarios y roles), `TS$` (tablespaces), `SEG$` (segmentos), `SOURCE$` (código), `DEPENDENCY$` |
| Formato | Normalizado y críptico (números de tipo, banderas en bits); no está pensado para consultas directas |
| Modificación | **Nunca** directamente: solo mediante SQL (DDL) y paquetes suministrados por Oracle; hacerlo puede corromper la base y deja la instalación sin soporte |

### 2.2. Familias de vistas

| Prefijo | Contenido | Quién la consulta |
| --- | --- | --- |
| **`USER_`** | Objetos **propiedad** del usuario actual (sin columna `OWNER`) | Cualquier usuario |
| **`ALL_`** | Objetos a los que el usuario **tiene acceso** (propios y con privilegios) | Cualquier usuario; el resultado depende de sus privilegios |
| **`DBA_`** | **Todos** los objetos de la base (o de la PDB actual) | Usuarios con `SELECT ANY DICTIONARY` o `SELECT_CATALOG_ROLE` |
| **`CDB_`** (12c+) | Como `DBA_`, para **todos los contenedores**, con columna `CON_ID` | Desde la raíz, usuarios comunes con privilegios; desde una PDB, solo muestra esa PDB |

Consecuencia práctica: una aplicación que consulta `ALL_TABLES` puede obtener resultados distintos según el usuario con el que se conecte; los *scripts* de administración usan `DBA_` (o `CDB_` en la raíz).

### 2.3. Orientarse en el diccionario

| Vista | Uso |
| --- | --- |
| **`DICTIONARY`** (sinónimo `DICT`) | Lista de todas las vistas del diccionario con su descripción |
| **`DICT_COLUMNS`** | Columnas de cada vista con su descripción |
| `DBA_VIEWS` | Definición SQL de las vistas (incluidas las del diccionario) |
| *Oracle Database Reference* | Documentación de cada vista y columna |

```sql
SELECT table_name, comments FROM dictionary WHERE table_name LIKE 'DBA%SEGMENT%';
```

### 2.4. Vistas principales por área

| Área | Vistas |
| --- | --- |
| **Objetos** | `DBA_OBJECTS` (tipo, estado `VALID`/`INVALID`, fechas de creación y último DDL, `ORACLE_MAINTAINED`, `EDITIONABLE`) |
| **Tablas y columnas** | `DBA_TABLES`, `DBA_TAB_COLUMNS` (`DBA_TAB_COLS` incluye las ocultas), `DBA_TAB_COMMENTS`, `DBA_COL_COMMENTS`, `DBA_PART_TABLES`, `DBA_TAB_PARTITIONS`, `DBA_LOBS` |
| **Índices** | `DBA_INDEXES` (`STATUS`, `VISIBILITY`, `UNIQUENESS`), `DBA_IND_COLUMNS`, `DBA_IND_EXPRESSIONS`, `DBA_IND_PARTITIONS` |
| **Restricciones** | `DBA_CONSTRAINTS` (`CONSTRAINT_TYPE` `P`, `U`, `R`, `C`; `STATUS`, `VALIDATED`, `R_CONSTRAINT_NAME`), `DBA_CONS_COLUMNS` |
| **Vistas y sinónimos** | `DBA_VIEWS`, `DBA_MVIEWS`, `DBA_SYNONYMS` |
| **Secuencias** | `DBA_SEQUENCES` |
| **Código** | `DBA_SOURCE` (texto), `DBA_PROCEDURES`, `DBA_ARGUMENTS`, `DBA_TRIGGERS`, `DBA_ERRORS` (errores de compilación), `DBA_PLSQL_OBJECT_SETTINGS` |
| **Dependencias** | **`DBA_DEPENDENCIES`** |
| **Almacenamiento** | `DBA_SEGMENTS`, `DBA_EXTENTS`, `DBA_TABLESPACES`, `DBA_DATA_FILES`, `DBA_FREE_SPACE` ([S20D1](S20D1_TABLESPACES_ORACLE.md)) |
| **Seguridad** | `DBA_USERS`, `DBA_ROLES`, `DBA_ROLE_PRIVS`, `DBA_SYS_PRIVS`, `DBA_TAB_PRIVS`, `DBA_PROFILES` ([S21D1](S21D1_USUARIOS.md)–[S21D4](S21D4_PROFILES.md)) |
| **Estadísticas** | `DBA_TAB_STATISTICS`, `DBA_TAB_COL_STATISTICS`, `DBA_IND_STATISTICS`, `DBA_TAB_MODIFICATIONS`, `DBA_TAB_STATS_HISTORY` ([S13D2](S13D2_ESTADISTICAS.md)) |
| **Enlaces** | `DBA_DB_LINKS` |
| **Directorios** | `DBA_DIRECTORIES` |
| **Planificador** | `DBA_SCHEDULER_*` ([S23D5](S23D5_SCHEDULER.md)) |
| **Componentes y parches** | **`DBA_REGISTRY`** (componentes instalados y su estado), **`DBA_REGISTRY_SQLPATCH`** (parches aplicados con `datapatch`), `DBA_REGISTRY_HISTORY` |
| **Funcionalidades usadas** | `DBA_FEATURE_USAGE_STATISTICS` (relevante para licencias) |
| **Auditoría** | `UNIFIED_AUDIT_TRAIL`, `AUDIT_UNIFIED_POLICIES` ([S21D5](S21D5_AUDITORIA.md)) |
| **Historial de AWR** | `DBA_HIST_*` ([S23D3](S23D3_AWR.md)) |

### 2.5. El diccionario en una CDB

| Concepto | Detalle |
| --- | --- |
| **Enlaces de metadatos** (*metadata links*) | Los objetos suministrados por Oracle (por ejemplo, el código de `DBMS_STATS`) se guardan una sola vez en la raíz; las PDB tienen enlaces |
| **Enlaces de datos** (*data links*, antes *object links*) | Algunas vistas muestran datos de la raíz desde las PDB |
| Diccionario propio de cada PDB | Los objetos de usuario y sus metadatos están en el diccionario de la PDB |
| Vistas `CDB_` | Se construyen consultando las vistas `DBA_` de cada contenedor (cláusula `CONTAINERS`) |
| Columna `ORACLE_MAINTAINED` | Distingue objetos de Oracle de los de aplicación |

---

## 3. Arquitectura y componentes

### 3.1. Caché del diccionario

| Elemento | Detalle |
| --- | --- |
| **Caché de filas del diccionario** (*row cache*, *dictionary cache*) | Área de la *shared pool* que guarda filas del diccionario usadas recientemente (usuarios, objetos, columnas, secuencias, privilegios...) ([S18D2](S18D2_SGA_PGA.md)) |
| Uso | Cada análisis de una sentencia consulta el diccionario: sin caché, cada análisis provocaría lecturas recursivas |
| Vista | `V$ROWCACHE` (por tipo: `dc_objects`, `dc_users`, `dc_sequences`, `dc_histogram_defs`...) |
| **SQL recursivo** | Las consultas internas que Oracle hace al diccionario (visibles en trazas como `depth > 0`) |
| Problemas típicos | Contención en `dc_sequences` con secuencias sin `CACHE` muy usadas; esperas `row cache lock` con DDL frecuente o usuarios que se crean y eliminan masivamente |

### 3.2. Validez de los objetos

| Situación | Efecto |
| --- | --- |
| Un objeto referenciado cambia (por ejemplo, se añade una columna a una tabla usada por un paquete) | Los dependientes pueden pasar a **`INVALID`** |
| Dependencias de grano fino (11g+) | Solo se invalidan los dependientes afectados por el cambio concreto (por ejemplo, añadir una columna no invalida un procedimiento que no la usa en ciertos casos) |
| Recompilación automática | Un objeto inválido se recompila al usarse; si falla, error para quien lo usa (`ORA-04063`, `ORA-06508`) |
| Recompilación masiva | **`utlrp.sql`** (`@?/rdbms/admin/utlrp.sql`) o `UTL_RECOMP.RECOMP_PARALLEL`, habituales tras parches y actualizaciones |
| Errores | `DBA_ERRORS` |
| *Edition-Based Redefinition* | Varias versiones del código coexistiendo (vistas `_AE`) para despliegues sin interrupción |

Un aumento repentino de objetos inválidos tras un despliegue o un parche es una señal que el DBA debe vigilar.

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre en el diccionario con un `CREATE TABLE`

1. Oracle comprueba los privilegios (`CREATE TABLE`, cuota) consultando el diccionario (en la caché).
2. Inserta filas en `OBJ$` (objeto), `TAB$` (tabla), `COL$` (columnas), `SEG$` (segmento, salvo creación diferida), `CDEF$`/`CCOL$` (restricciones), `IND$` (índices de las restricciones), `DEPENDENCY$`...
3. Todo dentro de una **transacción recursiva** con *redo* y *undo* propios.
4. Invalida las entradas afectadas de la caché del diccionario y de la *library cache*.
5. Confirma: el DDL tiene un `COMMIT` implícito antes y después.

### 4.2. `DBMS_METADATA`

| Función | Uso |
| --- | --- |
| **`GET_DDL(tipo, nombre, esquema)`** | DDL completo de un objeto (`TABLE`, `INDEX`, `VIEW`, `PACKAGE`, `USER`, `TABLESPACE`, `SYNONYM`...) |
| `GET_DEPENDENT_DDL` | DDL de objetos dependientes (índices, disparadores, comentarios, privilegios concedidos sobre el objeto) |
| `GET_GRANTED_DDL` | Privilegios y roles concedidos a un usuario |
| `SET_TRANSFORM_PARAM` | Controlar el resultado (sin atributos de almacenamiento, sin `SEGMENT_CREATION`, con terminador `;`...) |

Data Pump usa internamente la misma API. Es la forma fiable de documentar objetos o reproducirlos en otro entorno.

### 4.3. Estadísticas del diccionario y de objetos fijos

| Tipo | Procedimiento | Cuándo |
| --- | --- | --- |
| **Estadísticas del diccionario** (tablas de `SYS` y otros esquemas de Oracle) | `DBMS_STATS.GATHER_DICTIONARY_STATS` | Las recoge la tarea automática; manualmente tras cambios grandes (actualizaciones, creación masiva de objetos) |
| **Estadísticas de objetos fijos** (tablas `X$` que sustentan las vistas `V$`) | `DBMS_STATS.GATHER_FIXED_OBJECTS_STATS` | Con una **carga representativa** en ejecución, tras actualizaciones y cambios importantes de configuración; mejora consultas lentas sobre `V$` |

Consultas lentas sobre `DBA_` o `V$` (por ejemplo, de las herramientas de monitoreo) suelen deberse a estadísticas ausentes u obsoletas del diccionario o de los objetos fijos.

---

## 5. Conceptos técnicos importantes

### 5.1. Consultas de inventario y revisión

| Pregunta | Vistas |
| --- | --- |
| Objetos inválidos | `DBA_OBJECTS WHERE status = 'INVALID'` + `DBA_ERRORS` |
| Tablas sin clave primaria | `DBA_TABLES` + `DBA_CONSTRAINTS` |
| Claves foráneas sin índice ([S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 3.4) | `DBA_CONSTRAINTS` (`R`) + `DBA_CONS_COLUMNS` + `DBA_IND_COLUMNS` |
| Índices inutilizables | `DBA_INDEXES.STATUS = 'UNUSABLE'` (y particiones) |
| Restricciones deshabilitadas o no validadas | `DBA_CONSTRAINTS.STATUS`, `VALIDATED` |
| Segmentos más grandes | `DBA_SEGMENTS` |
| Objetos modificados recientemente | `DBA_OBJECTS.LAST_DDL_TIME` |
| Componentes con problemas | `DBA_REGISTRY.STATUS <> 'VALID'` |
| Parches aplicados | `DBA_REGISTRY_SQLPATCH` |
| Enlaces de base de datos y sus destinos | `DBA_DB_LINKS` |

### 5.2. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Usar `DBA_`/`CDB_` en administración, conociendo la diferencia con `ALL_`/`USER_` | Resultados completos |
| Filtrar `ORACLE_MAINTAINED = 'N'` en inventarios de aplicación | Excluir objetos de Oracle |
| Conceder `SELECT_CATALOG_ROLE` o `SELECT ANY DICTIONARY` a cuentas de monitoreo, no `DBA` | Mínimo privilegio |
| Recompilar con `utlrp.sql` tras parches y revisar los inválidos | Estabilidad |
| Mantener las estadísticas del diccionario y de los objetos fijos | Rendimiento de las consultas de administración |
| Generar DDL con `DBMS_METADATA` | Documentación fiable |
| No consultar ni modificar las tablas base `$` salvo indicación de Soporte | Formato interno y riesgos |

### 5.3. Diccionario de Oracle frente a catálogos de PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Tablas base | `SYS.OBJ$`, `TAB$`... (internas) | `pg_class`, `pg_attribute`... (documentadas y consultables) |
| Interfaz | Vistas `USER_`/`ALL_`/`DBA_`/`CDB_` | Catálogos y vistas `pg_*`, `information_schema` |
| Visibilidad | Filtrada por la familia de vistas y los privilegios | Casi todo visible para todos |
| Generación de DDL | `DBMS_METADATA` | `pg_dump --schema-only`, funciones `pg_get_*def` |
| Objetos inválidos | Sí (`STATUS`), recompilación | No existe el concepto: las dependencias impiden el cambio o se resuelven en tiempo de ejecución |
| Componentes y parches | `DBA_REGISTRY`, `DBA_REGISTRY_SQLPATCH` | `version()`, `pg_extension` |

---

## 6. Ejemplos ilustrativos

### 6.1. Objetos inválidos y sus errores

```sql
SELECT owner, object_type, object_name, last_ddl_time
FROM   dba_objects
WHERE  status = 'INVALID' AND oracle_maintained = 'N'
ORDER  BY owner, object_type, object_name;

SELECT name, type, line, position, text FROM dba_errors WHERE owner = 'APP_OWNER' ORDER BY name, sequence;
```

```sql
@?/rdbms/admin/utlrp.sql          -- recompilación en paralelo de los objetos inválidos
```

### 6.2. Estructura de una tabla con sus restricciones

```sql
SELECT c.column_id, c.column_name, c.data_type, c.data_length, c.data_precision, c.data_scale, c.nullable,
       cm.comments
FROM   dba_tab_columns c
LEFT   JOIN dba_col_comments cm ON cm.owner = c.owner AND cm.table_name = c.table_name AND cm.column_name = c.column_name
WHERE  c.owner = 'APP_OWNER' AND c.table_name = 'PEDIDOS'
ORDER  BY c.column_id;

SELECT k.constraint_name, k.constraint_type, k.status, k.validated, k.r_constraint_name,
       LISTAGG(cc.column_name, ', ') WITHIN GROUP (ORDER BY cc.position) AS columnas
FROM   dba_constraints k JOIN dba_cons_columns cc ON cc.owner = k.owner AND cc.constraint_name = k.constraint_name
WHERE  k.owner = 'APP_OWNER' AND k.table_name = 'PEDIDOS'
GROUP  BY k.constraint_name, k.constraint_type, k.status, k.validated, k.r_constraint_name;
```

### 6.3. Qué depende de una tabla

```sql
SELECT owner, name, type, dependency_type
FROM   dba_dependencies
WHERE  referenced_owner = 'APP_OWNER' AND referenced_name = 'CLIENTES' AND referenced_type = 'TABLE'
ORDER  BY owner, type, name;
```

### 6.4. Generar el DDL de una tabla y sus índices

```sql
SET LONG 100000 PAGESIZE 0 LINESIZE 200
BEGIN
  DBMS_METADATA.SET_TRANSFORM_PARAM(DBMS_METADATA.SESSION_TRANSFORM, 'STORAGE', FALSE);
  DBMS_METADATA.SET_TRANSFORM_PARAM(DBMS_METADATA.SESSION_TRANSFORM, 'SQLTERMINATOR', TRUE);
END;
/
SELECT DBMS_METADATA.GET_DDL('TABLE', 'PEDIDOS', 'APP_OWNER') FROM dual;
SELECT DBMS_METADATA.GET_DEPENDENT_DDL('INDEX', 'PEDIDOS', 'APP_OWNER') FROM dual;
SELECT DBMS_METADATA.GET_GRANTED_DDL('OBJECT_GRANT', 'APP_USER') FROM dual;
```

### 6.5. Componentes y parches

```sql
SELECT comp_id, comp_name, version_full, status FROM dba_registry ORDER BY comp_id;

SELECT patch_id, patch_type, action, status, action_time, description
FROM   dba_registry_sqlpatch ORDER BY action_time DESC FETCH FIRST 5 ROWS ONLY;
```

### 6.6. Inventario desde la raíz de una CDB

```sql
SELECT c.name AS pdb, o.owner, COUNT(*) AS objetos,
       SUM(CASE WHEN o.status = 'INVALID' THEN 1 ELSE 0 END) AS invalidos
FROM   cdb_objects o JOIN v$containers c ON c.con_id = o.con_id
WHERE  o.oracle_maintained = 'N'
GROUP  BY c.name, o.owner ORDER BY 1, 2;
```

### 6.7. Estadísticas del diccionario y de objetos fijos

```sql
SELECT owner, table_name, last_analyzed FROM dba_tab_statistics
WHERE  owner = 'SYS' AND table_name IN ('OBJ$', 'TAB$', 'COL$') ;

SELECT MAX(last_analyzed) AS ultimas_fixed_stats FROM dba_tab_statistics WHERE object_type = 'FIXED TABLE';

EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
EXEC DBMS_STATS.GATHER_FIXED_OBJECTS_STATS;     -- con carga representativa
```

### 6.8. Buscar vistas del diccionario por tema

```sql
SELECT table_name, comments FROM dictionary WHERE UPPER(comments) LIKE '%PARTITION%' AND table_name LIKE 'DBA%';
```

---

## 7. Enfoque profesional DBA

- **Conocer las familias de vistas** y su visibilidad, y usar `DBA_`/`CDB_` en administración.
- **Mantener una biblioteca de consultas** de inventario y revisión (inválidos, restricciones, índices, almacenamiento, componentes, parches).
- **Revisar las dependencias** antes de cambios estructurales y los objetos inválidos después.
- **Documentar y reproducir** objetos con `DBMS_METADATA`.
- **Mantener las estadísticas** del diccionario y de los objetos fijos.
- **Vigilar** `DBA_REGISTRY` y `DBA_REGISTRY_SQLPATCH` tras parches y actualizaciones.
- **Dar acceso al diccionario** a las cuentas técnicas con roles de catálogo, no con `DBA`.
- **No tocar** las tablas base de `SYS`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Usar `ALL_` en *scripts* de administración | Resultados incompletos según el usuario | `DBA_`/`CDB_` |
| Consultar `CDB_` desde una PDB esperando todas | Solo se ve la PDB actual | Consultar desde la raíz |
| Modificar tablas base `$` | Corrupción y pérdida de soporte | Nunca |
| Objetos inválidos ignorados tras un parche | Errores en la aplicación | `utlrp.sql` y revisión |
| Estadísticas de objetos fijos ausentes | Consultas de monitoreo lentas | `GATHER_FIXED_OBJECTS_STATS` |
| Consultas de diccionario muy frecuentes desde aplicaciones | Contención en la caché del diccionario | Cachear en la aplicación |
| DDL frecuente en producción (tablas creadas y eliminadas) | Invalidaciones, `row cache lock`, *library cache* | Tablas temporales globales, diseño |
| Secuencias muy usadas sin `CACHE` | Contención en `dc_sequences` | `CACHE` adecuada |
| Generar DDL a mano | Omisiones | `DBMS_METADATA` |
| Conceder `DBA` para leer el diccionario | Privilegios excesivos | `SELECT_CATALOG_ROLE` |

---

## 9. Resumen conceptual

- El **diccionario de datos** son las **tablas base** de `SYS` (en `SYSTEM`, creadas con `sql.bsq`) y las **vistas** que las presentan; describe la estructura persistente de la base y **nunca** se modifica directamente.
- Las vistas se organizan en familias: **`USER_`** (lo propio), **`ALL_`** (lo accesible), **`DBA_`** (todo) y **`CDB_`** (todos los contenedores); `DICTIONARY` y `DICT_COLUMNS` ayudan a orientarse.
- Las vistas más usadas cubren objetos, tablas, columnas, índices, restricciones, código, **dependencias**, almacenamiento, seguridad, estadísticas, **componentes** (`DBA_REGISTRY`) y **parches** (`DBA_REGISTRY_SQLPATCH`).
- La **caché del diccionario** en la *shared pool* evita lecturas recursivas; su contención aparece con DDL frecuente o secuencias sin caché.
- Los objetos pueden quedar **inválidos** cuando cambian sus dependencias; se recompilan automáticamente o con `utlrp.sql`.
- **`DBMS_METADATA`** genera el DDL de los objetos; las **estadísticas del diccionario** y de los **objetos fijos** mantienen el rendimiento de las consultas de administración.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Data Dictionary and Dynamic Performance Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-dictionary-and-dynamic-performance-views.html)
- [Oracle Database 19c — Reference: Static Data Dictionary Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/about-static-data-dictionary-views.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_METADATA](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_METADATA.html)
- [Oracle Database 19c — SQL Tuning Guide: Gathering Optimizer Statistics for Fixed Objects and the Dictionary](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — Development Guide: Schema Object Dependencies](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/schema-object-dependency.html)
- [Oracle Database 19c — Multitenant Administrator's Guide: Data Dictionary Architecture in a CDB](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)

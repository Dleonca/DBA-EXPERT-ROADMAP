# Catálogos del sistema en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** el directorio `global` y los archivos de los catálogos se presentaron en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md); las estadísticas del optimizador (`pg_statistic`, `pg_stats`), en [S13D2](S13D2_ESTADISTICAS.md). Este documento estudia los **catálogos del sistema** como herramienta de administración: qué son y dónde se guardan; los catálogos **compartidos** y **por base**; los **OID** y los tipos de identificadores de objeto (`regclass`, `regproc`...); los catálogos principales (`pg_class`, `pg_namespace`, `pg_attribute`, `pg_type`, `pg_index`, `pg_constraint`, `pg_proc`, `pg_depend`, `pg_database`, `pg_authid`/`pg_roles`, `pg_tablespace`, `pg_extension`, `pg_description`...); las **vistas del sistema** (`pg_tables`, `pg_indexes`, `pg_settings`, `pg_locks`, `pg_stats`...); el esquema estándar **`information_schema`**; las **funciones de información** (tamaños, definiciones, privilegios); las **cachés** de catálogo; los catálogos y la **seguridad**; y su evolución entre versiones. Las vistas de estadísticas acumuladas se estudian en [S22D2](S22D2_VISTAS_ESTADISTICAS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL guarda **toda la descripción de la base** —tablas, columnas, tipos, índices, funciones, roles, privilegios, dependencias— en **tablas normales** dentro del esquema `pg_catalog`. Esas tablas son los **catálogos del sistema**. Las consultas del optimizador, la ejecución de DDL, las herramientas como `psql` y `pg_dump`, y cualquier interfaz gráfica leen de ellos.

Para el DBA, conocer los catálogos es imprescindible:

- **Inventarios**: tablas sin clave primaria, índices duplicados o no usados, objetos por esquema, tamaños.
- **Diagnóstico**: qué objetos dependen de otro antes de modificarlo, qué privilegios tiene un rol, qué extensiones están instaladas.
- **Automatización**: *scripts* que generan DDL o revisan configuraciones.
- **Comprensión** del comportamiento interno (por ejemplo, por qué las tablas temporales masivas hinchan `pg_attribute`).

Los catálogos son específicos de PostgreSQL y cambian entre versiones mayores; el estándar SQL ofrece `information_schema` como alternativa portable, pero incompleta. El equivalente en Oracle es el **diccionario de datos** (Semana 23).

---

## 2. Fundamentos y conceptos

### 2.1. Catálogos compartidos y por base

| Tipo | Ubicación | Contenido | Ejemplos |
| --- | --- | --- | --- |
| **Compartidos** | `PGDATA/global` | Objetos de todo el **clúster** | `pg_database`, `pg_authid`, `pg_auth_members`, `pg_tablespace`, `pg_shdepend`, `pg_shdescription`, `pg_db_role_setting`, `pg_parameter_acl` (15+) |
| **Por base de datos** | `PGDATA/base/<oid>` | Objetos de **cada base** | `pg_class`, `pg_attribute`, `pg_namespace`, `pg_proc`, `pg_type`, `pg_index`, `pg_constraint`, `pg_depend`, `pg_extension` |

Consecuencia práctica: desde una conexión a la base `ventas` **no** se ven las tablas de la base `rrhh` (sus catálogos están en otra base), pero sí todos los roles y bases del clúster.

### 2.2. OID e identificadores de objeto

| Concepto | Detalle |
| --- | --- |
| **OID** | Identificador numérico de 32 bits de cada fila de la mayoría de catálogos (columna `oid`) |
| Referencias | Los catálogos se relacionan por OID: `pg_class.relnamespace` → `pg_namespace.oid` |
| **Tipos alias de OID** | `regclass`, `regtype`, `regproc`, `regprocedure`, `regnamespace`, `regrole`, `regoper`, `regconfig`, `regcollation` |
| Conversión | `'app.pedidos'::regclass` devuelve el OID; `16391::regclass` muestra el nombre (con el esquema si no está en el `search_path`) |
| `to_regclass('x')` | Como `::regclass`, pero devuelve `NULL` si no existe en lugar de error |
| `relfilenode` | Nombre del **archivo** de la relación; distinto del OID tras reescrituras (`VACUUM FULL`, `TRUNCATE`, `CLUSTER`) ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md), sección 4.1) |

### 2.3. Catálogos principales

| Catálogo | Contenido | Columnas clave |
| --- | --- | --- |
| **`pg_class`** | Relaciones: tablas, índices, secuencias, vistas, vistas materializadas, tipos compuestos, tablas TOAST, tablas foráneas, tablas e índices particionados | `relname`, `relnamespace`, **`relkind`** (`r`, `i`, `S`, `v`, `m`, `c`, `t`, `f`, `p`, `I`), `relowner`, `relpersistence`, `reltuples`, `relpages`, `relfilenode`, `reltoastrelid`, `relacl`, `relfrozenxid`, `relispartition` |
| **`pg_namespace`** | Esquemas | `nspname`, `nspowner`, `nspacl` |
| **`pg_attribute`** | Columnas de todas las relaciones (incluidas las columnas de sistema con `attnum` negativo) | `attrelid`, `attname`, `atttypid`, `attnum`, `attnotnull`, `attisdropped`, `atthasdef` |
| `pg_attrdef` | Valores por defecto de las columnas | `adrelid`, `adnum`, `adbin` |
| **`pg_type`** | Tipos de datos | `typname`, `typlen`, `typtype`, `typcategory` |
| **`pg_index`** | Detalle de los índices | `indexrelid`, `indrelid`, `indisunique`, `indisprimary`, **`indisvalid`**, `indkey`, `indpred` |
| **`pg_constraint`** | Restricciones: `p` (PK), `f` (FK), `u` (única), `c` (*check*), `x` (exclusión), `n` (NOT NULL, 18) | `conrelid`, `contype`, `confrelid`, `conkey`, `confkey`, `convalidated` |
| **`pg_proc`** | Funciones y procedimientos | `proname`, `prokind` (`f`, `p`, `a`, `w`), `prosecdef` (`SECURITY DEFINER`), `provolatile`, `prolang` |
| `pg_trigger` | Disparadores | `tgrelid`, `tgname`, `tgenabled` |
| **`pg_depend`** / `pg_shdepend` | **Dependencias** entre objetos (y con objetos compartidos como roles) | `classid`, `objid`, `refclassid`, `refobjid`, `deptype` |
| **`pg_database`** | Bases de datos | `datname`, `datdba`, `encoding`, `datcollate`, `datlocprovider`, `datfrozenxid`, `datallowconn`, `datconnlimit` |
| **`pg_authid`** | Roles (con el *hash* de la contraseña; solo superusuarios) | `rolname`, `rolsuper`, `rolcanlogin`, `rolpassword` |
| `pg_roles` (vista) | `pg_authid` sin la contraseña | Accesible a todos |
| `pg_auth_members` | Pertenencia a roles | `roleid`, `member`, `admin_option`, `inherit_option`, `set_option` (16+) |
| `pg_tablespace` | Tablespaces | `spcname`, `spcowner` |
| **`pg_extension`** | Extensiones instaladas | `extname`, `extversion`, `extnamespace` |
| `pg_inherits` | Herencia y particionado | `inhrelid`, `inhparent` |
| `pg_partitioned_table` | Definición de las tablas particionadas | `partstrat`, `partattrs` |
| `pg_statistic` / `pg_statistic_ext` | Estadísticas del optimizador (acceso restringido) | [S13D2](S13D2_ESTADISTICAS.md) |
| `pg_description` | Comentarios (`COMMENT ON`) | `objoid`, `classoid`, `description` |
| `pg_default_acl` | Privilegios por defecto (`ALTER DEFAULT PRIVILEGES`) | [S16D3](S16D3_GRANT_REVOKE.md) |
| `pg_publication`, `pg_subscription` | Replicación lógica | — |
| `pg_event_trigger` | Disparadores de eventos (DDL) | — |

### 2.4. Vistas del sistema

| Vista | Contenido |
| --- | --- |
| `pg_tables`, `pg_views`, `pg_matviews`, `pg_indexes`, `pg_sequences` | Presentación legible de objetos |
| **`pg_settings`** | Parámetros de configuración ([S15D1](S15D1_POSTGRESQL_CONF.md)) |
| `pg_file_settings`, `pg_hba_file_rules`, `pg_ident_file_mappings` | Contenido de los archivos de configuración |
| **`pg_locks`** | Bloqueos ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **`pg_stats`**, `pg_stats_ext` | Estadísticas del optimizador, filtradas según privilegios |
| `pg_roles`, `pg_user`, `pg_group` | Roles |
| `pg_available_extensions`, `pg_available_extension_versions` | Extensiones disponibles en el servidor |
| `pg_prepared_xacts`, `pg_prepared_statements` | Transacciones preparadas (2PC), sentencias preparadas de la sesión |
| `pg_replication_slots` | *Slots* de replicación |
| `pg_policies` | Políticas de seguridad por filas |
| `pg_config` | Opciones de compilación |
| `pg_backend_memory_contexts` | Memoria de la sesión actual ([S15D2](S15D2_MEMORIA.md)) |
| `pg_stat_*` | Estadísticas acumuladas y actividad ([S22D2](S22D2_VISTAS_ESTADISTICAS.md), [S22D3](S22D3_SESIONES.md)) |
| `pg_wait_events` (17+) | Catálogo de eventos de espera con descripción |

### 2.5. `information_schema`

| Aspecto | Detalle |
| --- | --- |
| Qué es | Esquema de vistas definidas por el **estándar SQL** (`tables`, `columns`, `table_constraints`, `key_column_usage`, `routines`, `role_table_grants`...) |
| Ventaja | Portable entre motores; estable entre versiones |
| Inconvenientes | No incluye conceptos propios de PostgreSQL (índices, `relkind`, TOAST, extensiones, almacenamiento); filtra según privilegios; algunas vistas son **lentas** en bases con muchos objetos (se construyen sobre los catálogos con muchas uniones) |
| Uso | Herramientas multiplataforma; para administración, los catálogos `pg_*` son más completos y rápidos |

### 2.6. Funciones de información

| Grupo | Funciones |
| --- | --- |
| **Tamaños** | `pg_relation_size(rel, fork)`, `pg_table_size`, `pg_indexes_size`, `pg_total_relation_size`, `pg_database_size`, `pg_tablespace_size`, `pg_size_pretty` |
| **Definiciones** | `pg_get_viewdef`, `pg_get_indexdef`, `pg_get_constraintdef`, `pg_get_functiondef`, `pg_get_triggerdef`, `pg_get_expr`, `pg_get_partkeydef`, `pg_get_ruledef` |
| **Identificación** | `pg_describe_object`, `pg_identify_object`, `format_type`, `pg_relation_filepath`, `pg_relation_filenode` |
| **Privilegios** | `has_table_privilege`, `has_schema_privilege`, `has_database_privilege`, `has_function_privilege`, `has_column_privilege`, `pg_has_role`, `aclexplode` |
| **Visibilidad** | `pg_table_is_visible` (según el `search_path`) |
| **Comentarios** | `obj_description`, `col_description`, `shobj_description` |
| **Sesión** | `current_database()`, `current_user`, `session_user`, `current_schemas(true)`, `pg_backend_pid()`, `version()` |

---

## 3. Arquitectura y componentes

### 3.1. Cachés de catálogo

| Caché | Función |
| --- | --- |
| **`syscache` / `catcache`** | Copias en memoria de filas de catálogos, por proceso, para búsquedas frecuentes (por OID o por nombre) |
| **`relcache`** | Descriptores completos de relaciones (columnas, índices, reglas, disparadores) por proceso |
| Invalidación | Un DDL envía **mensajes de invalidación** a través de la memoria compartida; cada proceso los procesa en su siguiente transacción o comando |

Consecuencias: cada conexión mantiene sus propias cachés (memoria por conexión que crece con el número de objetos accedidos); bases con **cientos de miles** de tablas o particiones aumentan el consumo de memoria por conexión y el coste de la planificación.

### 3.2. `psql` como explorador de catálogos

| Metacomando | Muestra |
| --- | --- |
| `\l`, `\dn`, `\dt`, `\di`, `\dv`, `\dm`, `\ds`, `\df` | Bases, esquemas, tablas, índices, vistas, vistas materializadas, secuencias, funciones |
| `\d tabla`, `\d+ tabla` | Estructura detallada |
| `\du` / `\dg` | Roles |
| `\dp` / `\z` | Privilegios |
| `\dx` | Extensiones |
| `\dconfig` (15+) | Parámetros no por defecto |
| **`\set ECHO_HIDDEN on`** (o `psql -E`) | Muestra las **consultas a los catálogos** que ejecuta cada metacomando: excelente para aprender los catálogos |

### 3.3. Catálogos y seguridad

| Aspecto | Comportamiento |
| --- | --- |
| Lectura | Casi todos los catálogos son legibles por **cualquier usuario** (incluidas definiciones de objetos que no puede usar) |
| Excepciones | `pg_authid` (contraseñas), `pg_statistic` (valores de datos), `pg_user_mapping` (credenciales de FDW): restringidos |
| Vistas filtradas | `pg_stats`, `pg_roles`, `information_schema` filtran o enmascaran según privilegios |
| Escritura | Solo superusuarios, y **nunca** debe hacerse directamente (`allow_system_table_mods` está desactivado por defecto) |
| Código fuente de funciones | `pg_proc.prosrc` es visible para todos: no deben incluirse secretos en el código |

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre en los catálogos con un `CREATE TABLE`

```sql
CREATE TABLE app.pedidos (id bigint PRIMARY KEY, cliente_id bigint REFERENCES app.clientes, total numeric(12,2));
```

| Catálogo | Filas insertadas |
| --- | --- |
| `pg_class` | La tabla, su índice de clave primaria y, si hay columnas que lo requieran, la tabla TOAST y su índice |
| `pg_type` | El tipo compuesto de la fila (y el de su *array*) |
| `pg_attribute` | Las columnas de usuario **y las columnas de sistema** (`ctid`, `xmin`, `xmax`, `cmin`, `cmax`, `tableoid`) de cada relación |
| `pg_index` | El índice de la clave primaria |
| `pg_constraint` | La clave primaria y la clave foránea |
| `pg_trigger` | Los disparadores internos que implementan la clave foránea |
| `pg_depend` / `pg_shdepend` | Dependencias con el esquema, los tipos, la tabla referenciada, el propietario |

Por eso las aplicaciones que crean y eliminan **tablas temporales** a gran ritmo generan mucha actividad e **hinchazón** en `pg_class`, `pg_attribute` y `pg_type`, que también necesitan *vacuum* (autovacuum las trata como cualquier tabla).

### 4.2. Dependencias y `DROP`

`pg_depend` registra el tipo de dependencia (`deptype`):

| Tipo | Significado |
| --- | --- |
| `n` (normal) | `DROP ... CASCADE` elimina el dependiente; sin `CASCADE`, error |
| `a` (automática) | El dependiente se elimina con el objeto (por ejemplo, un índice con su tabla) |
| `i` (interna) | Parte de la implementación del objeto |
| `e` (extensión) | Miembro de una extensión |
| `P`, `S` (partición) | Particiones y sus índices |

`DROP` sin `CASCADE` falla si hay dependencias normales y muestra la lista; consultarlas antes evita sorpresas.

---

## 5. Conceptos técnicos importantes

### 5.1. Consultas de inventario habituales

| Pregunta | Catálogos |
| --- | --- |
| Tablas sin clave primaria | `pg_class` + `pg_constraint` |
| Claves foráneas sin índice ([S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 3.4) | `pg_constraint` + `pg_index` |
| Índices inválidos (de un `CREATE INDEX CONCURRENTLY` fallido) | `pg_index.indisvalid = false` |
| Índices duplicados | `pg_index` agrupando por `indrelid`, `indkey`, `indclass`, predicado |
| Funciones `SECURITY DEFINER` sin `search_path` fijado | `pg_proc.prosecdef` + `proconfig` |
| Objetos por propietario | `pg_class.relowner`, `pg_proc.proowner` |
| Extensiones y versiones | `pg_extension` frente a `pg_available_extensions` |
| Edad de las transacciones congeladas | `pg_database.datfrozenxid`, `pg_class.relfrozenxid` ([S17D4](S17D4_VACUUM.md)) |

### 5.2. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Usar los catálogos `pg_*` para administración e `information_schema` para portabilidad | Completitud frente a estándar |
| Usar `regclass` y `to_regclass` en lugar de unir por nombre | Resolución correcta de esquemas y comillas |
| Filtrar `pg_catalog`, `information_schema` y `pg_toast` en los inventarios | Excluir objetos del sistema |
| Revisar las consultas de los catálogos al cambiar de versión mayor | Columnas renombradas o eliminadas |
| No modificar los catálogos directamente | Corrupción lógica |
| Vigilar la hinchazón de los catálogos en cargas con muchas tablas temporales | Rendimiento de la planificación y del DDL |

### 5.3. Catálogos de PostgreSQL frente al diccionario de Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Almacenamiento | Tablas normales en `pg_catalog`, por base y compartidas | Tablas base en `SYS` (`OBJ$`, `TAB$`, `COL$`...) |
| Interfaz recomendada | Catálogos y vistas `pg_*` | Vistas `DBA_`, `ALL_`, `USER_` (y `CDB_`) |
| Estándar | `information_schema` | No |
| Visibilidad | Casi todo visible para todos | `ALL_*` filtra por privilegios; `DBA_*` requiere privilegios |
| Identificadores | OID, `regclass` | `OBJECT_ID`, `DATA_OBJECT_ID` |
| Rendimiento dinámico | `pg_stat_*` | `V$` |

---

## 6. Ejemplos ilustrativos

### 6.1. Inventario de relaciones por tipo y tamaño

```sql
SELECT n.nspname AS esquema, c.relkind, COUNT(*) AS objetos,
       pg_size_pretty(SUM(pg_total_relation_size(c.oid)) FILTER (WHERE c.relkind IN ('r','m','p'))) AS tamano_total
FROM   pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE  n.nspname NOT IN ('pg_catalog', 'information_schema') AND n.nspname NOT LIKE 'pg_toast%'
GROUP  BY n.nspname, c.relkind
ORDER  BY 1, 2;
```

### 6.2. Tablas sin clave primaria

```sql
SELECT c.oid::regclass AS tabla, pg_size_pretty(pg_total_relation_size(c.oid)) AS tamano
FROM   pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE  c.relkind IN ('r', 'p')
AND    NOT c.relispartition
AND    n.nspname NOT IN ('pg_catalog', 'information_schema')
AND    NOT EXISTS (SELECT 1 FROM pg_constraint k WHERE k.conrelid = c.oid AND k.contype = 'p')
ORDER  BY pg_total_relation_size(c.oid) DESC;
```

### 6.3. Columnas de una tabla con tipos y valores por defecto

```sql
SELECT a.attnum, a.attname, format_type(a.atttypid, a.atttypmod) AS tipo,
       a.attnotnull AS not_null, pg_get_expr(d.adbin, d.adrelid) AS por_defecto,
       col_description(a.attrelid, a.attnum) AS comentario
FROM   pg_attribute a
LEFT   JOIN pg_attrdef d ON d.adrelid = a.attrelid AND d.adnum = a.attnum
WHERE  a.attrelid = 'app.pedidos'::regclass AND a.attnum > 0 AND NOT a.attisdropped
ORDER  BY a.attnum;
```

### 6.4. Índices inválidos y duplicados

```sql
-- Inválidos
SELECT indexrelid::regclass AS indice, indrelid::regclass AS tabla
FROM   pg_index WHERE NOT indisvalid;

-- Duplicados exactos (mismas columnas, clases de operadores y predicado)
SELECT indrelid::regclass AS tabla, array_agg(indexrelid::regclass) AS indices
FROM   pg_index
GROUP  BY indrelid, indkey, indclass, indcollation, COALESCE(pg_get_expr(indexprs, indrelid), ''),
          COALESCE(pg_get_expr(indpred, indrelid), '')
HAVING COUNT(*) > 1;
```

### 6.5. Qué depende de una tabla antes de modificarla

```sql
SELECT pg_describe_object(d.classid, d.objid, d.objsubid) AS objeto_dependiente, d.deptype
FROM   pg_depend d
WHERE  d.refclassid = 'pg_class'::regclass AND d.refobjid = 'app.clientes'::regclass
AND    d.deptype = 'n';
```

```text
OBJETO_DEPENDIENTE                                   DEPTYPE
---------------------------------------------------- -------
vista app.v_clientes_activos                         n
restricción pedidos_cliente_id_fkey en tabla app.pedidos n
```

Las vistas dependen a través de su regla de reescritura (`pg_rewrite`); la consulta anterior las muestra porque `pg_describe_object` resuelve la regla como la vista.

### 6.6. Funciones `SECURITY DEFINER` sin `search_path` fijado

```sql
SELECT p.oid::regprocedure AS funcion, pg_get_userbyid(p.proowner) AS propietario
FROM   pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE  p.prosecdef
AND    n.nspname NOT IN ('pg_catalog', 'information_schema')
AND    NOT EXISTS (SELECT 1 FROM unnest(p.proconfig) c WHERE c LIKE 'search_path=%');
```

### 6.7. Ver las consultas de `psql`

```text
app=# \set ECHO_HIDDEN on
app=# \di app.*
********* QUERY **********
SELECT n.nspname as "Schema",
  c.relname as "Name",
  ...
FROM pg_catalog.pg_class c
     LEFT JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
     ...
```

### 6.8. Hinchazón de los catálogos

```sql
SELECT relname, n_live_tup, n_dead_tup, pg_size_pretty(pg_total_relation_size(relid)) AS tamano
FROM   pg_stat_sys_tables
WHERE  relname IN ('pg_class', 'pg_attribute', 'pg_type', 'pg_depend')
ORDER  BY pg_total_relation_size(relid) DESC;
```

---

## 7. Enfoque profesional DBA

- **Dominar los catálogos principales** (`pg_class`, `pg_namespace`, `pg_attribute`, `pg_index`, `pg_constraint`, `pg_proc`, `pg_depend`, `pg_database`, `pg_roles`) y sus relaciones por OID.
- **Mantener una biblioteca de consultas** de inventario y revisión (tablas sin PK, FK sin índice, índices inválidos o duplicados, funciones inseguras), versionada y revisada en cada versión mayor.
- **Consultar las dependencias** antes de cambios estructurales.
- **Usar las funciones de información** para tamaños y definiciones en lugar de reconstruirlas.
- **Distinguir** catálogos compartidos y por base, y la visibilidad según privilegios.
- **Vigilar la hinchazón** de los catálogos en aplicaciones con mucho DDL o tablas temporales.
- **No modificar** los catálogos directamente.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Consultas de catálogo escritas para una versión | Fallan o dan resultados erróneos en otra | Revisarlas al actualizar |
| Unir por nombre de objeto sin esquema | Confusión entre objetos homónimos | `regclass`, OID |
| `information_schema` en bases con muchos objetos | Lentitud | Catálogos `pg_*` |
| Modificar catálogos con `allow_system_table_mods` | Corrupción | Nunca, salvo indicación experta |
| Secretos en el código de funciones | Visibles para todos en `pg_proc` | Gestión de secretos externa |
| Muchas tablas temporales por sesión | Hinchazón de `pg_attribute`, `pg_class` | Reutilizar tablas, `ON COMMIT DELETE ROWS`, revisar el diseño |
| Cientos de miles de relaciones | Memoria de cachés por conexión y planificación lenta | Revisar el particionado y el diseño |
| `reltuples`/`relpages` como recuento exacto | Son estimaciones | `count(*)` cuando haga falta exactitud |
| Ignorar `attisdropped` | Columnas eliminadas en los inventarios | Filtrarlas |
| Asumir que un usuario no ve definiciones de objetos ajenos | Los catálogos son legibles | No confiar en la ocultación |

---

## 9. Resumen conceptual

- Los **catálogos del sistema** son tablas del esquema `pg_catalog` que describen todos los objetos; unos son **compartidos** por el clúster (`pg_database`, `pg_authid`, `pg_tablespace`) y otros **propios de cada base** (`pg_class`, `pg_attribute`, `pg_proc`...).
- Los objetos se identifican por **OID**, con tipos alias (`regclass`, `regproc`, `regrole`...) que facilitan las conversiones entre nombres y OID.
- `pg_class` (con `relkind`), `pg_namespace`, `pg_attribute`, `pg_type`, `pg_index`, `pg_constraint`, `pg_proc`, `pg_depend` y `pg_extension` son los catálogos más usados en administración.
- Las **vistas del sistema** (`pg_tables`, `pg_indexes`, `pg_settings`, `pg_locks`, `pg_stats`, `pg_roles`...) y las **funciones de información** (tamaños, definiciones, privilegios) facilitan las consultas; **`information_schema`** ofrece una vista estándar pero incompleta y a veces lenta.
- Cada proceso mantiene **cachés** de catálogo que se invalidan con el DDL; los catálogos también sufren **hinchazón** y necesitan *vacuum*.
- Casi todos los catálogos son legibles por cualquier usuario y **nunca** deben modificarse directamente; `psql -E` es la mejor herramienta para aprenderlos.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — System Catalogs](https://www.postgresql.org/docs/17/catalogs.html)
- [PostgreSQL 17 — System Views](https://www.postgresql.org/docs/17/views.html)
- [PostgreSQL 17 — The Information Schema](https://www.postgresql.org/docs/17/information-schema.html)
- [PostgreSQL 17 — System Information Functions and Operators](https://www.postgresql.org/docs/17/functions-info.html)
- [PostgreSQL 17 — Database Object Management Functions (tamaños)](https://www.postgresql.org/docs/17/functions-admin.html)
- [PostgreSQL 17 — Object Identifier Types](https://www.postgresql.org/docs/17/datatype-oid.html)
- [PostgreSQL 18 — System Catalogs (cambios de la versión)](https://www.postgresql.org/docs/18/catalogs.html)

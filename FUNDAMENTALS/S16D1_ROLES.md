# Roles en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia el **sistema de roles** de PostgreSQL, base de toda su seguridad: el concepto unificado de **rol** (usuario y grupo son lo mismo), los **atributos** de los roles (`LOGIN`, `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `REPLICATION`, `BYPASSRLS`, `INHERIT`, límites y validez), la **pertenencia** entre roles con sus opciones `ADMIN`, `INHERIT` y `SET` (reforzadas en la versión 16), la **herencia de privilegios** y `SET ROLE`, la diferencia entre `session_user` y `current_user`, los **roles predefinidos** (`pg_read_all_data`, `pg_write_all_data`, `pg_monitor`, `pg_signal_backend`, `pg_checkpoint`, `pg_maintain`, `pg_use_reserved_connections`, `pg_database_owner`...), el pseudorrol **`PUBLIC`**, la **propiedad** de los objetos y la eliminación de roles, los cambios de **`CREATEROLE`** en la versión 16, y los **patrones de diseño** de roles en entornos profesionales. Los usuarios (roles con `LOGIN`) y su ciclo de vida se estudian en [S16D2](S16D2_USUARIOS.md), los privilegios sobre objetos en [S16D3](S16D3_GRANT_REVOKE.md), y la autenticación en [S16D4](S16D4_PG_HBA_CONF.md) y [S16D5](S16D5_AUTENTICACION_SSL.md). Los roles son objetos globales del clúster ([S14D2](S14D2_CLUSTERS.md), sección 2.2). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

En PostgreSQL, toda la seguridad se articula alrededor de un único concepto: el **rol**. Un rol puede representar a una persona, a una aplicación, a un servicio o a un **grupo** de otros roles; puede **poseer** objetos, **recibir privilegios** sobre ellos y **conceder** su pertenencia a otros roles. No existen objetos "usuario" y "grupo" distintos: desde la versión 8.1, `CREATE USER` y `CREATE GROUP` son variantes de `CREATE ROLE`.

Un buen diseño de roles es la base de:

- El **principio de mínimo privilegio**: cada persona y cada aplicación tiene exactamente los permisos que necesita.
- La **trazabilidad**: cada acción se puede atribuir a una identidad concreta.
- La **administración sostenible**: los privilegios se conceden a roles de grupo, no a cientos de usuarios individualmente.
- La **separación de funciones**: administradores, desarrolladores, aplicaciones, monitoreo, copias y auditoría tienen roles distintos.

Los errores en este diseño (aplicaciones que se conectan como superusuario, privilegios concedidos a `PUBLIC`, roles personales que poseen los objetos de producción) son de los riesgos de seguridad más frecuentes en bases de datos reales.

---

## 2. Fundamentos y conceptos

### 2.1. El rol como entidad única

| Concepto tradicional | En PostgreSQL |
| --- | --- |
| Usuario | Rol con el atributo **`LOGIN`** (`CREATE USER` = `CREATE ROLE ... LOGIN`) |
| Grupo | Rol (normalmente sin `LOGIN`) del que otros roles son **miembros** |
| Propietario de objetos | Cualquier rol |
| Destinatario de privilegios | Cualquier rol (o `PUBLIC`) |

Los roles son **globales del clúster**: existen en todas sus bases de datos (aunque sus privilegios sobre objetos son de cada base). Los nombres de rol deben ser únicos en el clúster.

### 2.2. Atributos de un rol

| Atributo | Significado | Por defecto |
| --- | --- | --- |
| **`LOGIN`** / `NOLOGIN` | Puede iniciar sesión | `NOLOGIN` en `CREATE ROLE`; `LOGIN` en `CREATE USER` |
| **`SUPERUSER`** | Omite **todas** las comprobaciones de permisos (salvo el inicio de sesión) | No |
| `CREATEDB` | Puede crear bases de datos | No |
| **`CREATEROLE`** | Puede crear roles y gestionar los roles sobre los que tiene `ADMIN` (sección 2.6) | No |
| **`REPLICATION`** | Puede iniciar conexiones de replicación y crear o eliminar ranuras de replicación | No |
| **`BYPASSRLS`** | Omite las políticas de seguridad por filas | No |
| **`INHERIT`** / `NOINHERIT` | Valor por defecto de la herencia de privilegios en las pertenencias que se le concedan (desde la 16) | `INHERIT` |
| `CONNECTION LIMIT n` | Máximo de conexiones simultáneas | -1 (sin límite) |
| `PASSWORD '...'` / `PASSWORD NULL` | Contraseña (guardada como verificador SCRAM) | Sin contraseña |
| `VALID UNTIL 'fecha'` | Caducidad de la **contraseña** (no del rol: otros métodos de autenticación siguen funcionando) | Sin caducidad |

Los atributos se consultan en `pg_roles` (vista pública, sin contraseñas) o en `pg_authid` (catálogo, solo para superusuarios).

### 2.3. Pertenencia a roles

Un rol puede ser **miembro** de otro rol:

```sql
GRANT ventas_lectura TO ana;                 -- ana es miembro de ventas_lectura
```

Desde PostgreSQL 16, cada pertenencia tiene **tres opciones** independientes:

| Opción | Significado |
| --- | --- |
| **`INHERIT`** | El miembro dispone **automáticamente** de los privilegios del rol (sin hacer nada) |
| **`SET`** | El miembro puede **convertirse** en ese rol con `SET ROLE` (y, por ejemplo, crear objetos que pertenezcan a él) |
| **`ADMIN`** | El miembro puede **conceder y revocar** la pertenencia a ese rol a otros |

```sql
GRANT ventas_lectura TO ana   WITH INHERIT TRUE, SET FALSE;           -- usa los privilegios, no puede asumir el rol
GRANT ventas_owner   TO deploy WITH INHERIT FALSE, SET TRUE;          -- solo puede asumirlo explícitamente
GRANT soporte        TO jefe_soporte WITH ADMIN OPTION;               -- puede gestionar quién es miembro de soporte
```

Antes de la 16, la herencia era un atributo del rol miembro (`INHERIT`/`NOINHERIT`) y la capacidad de `SET ROLE` era implícita en toda pertenencia; desde la 16 se controla por pertenencia, lo que permite diseños más precisos.

Las pertenencias forman un **grafo** (un rol puede ser miembro de varios, y los roles de grupo pueden ser miembros de otros): los privilegios se heredan transitivamente a través de las pertenencias con `INHERIT`. No se permiten ciclos.

### 2.4. `SET ROLE` y las identidades de una sesión

| Identidad | Función | Cambia con |
| --- | --- | --- |
| **`session_user`** | El rol con el que se **inició la sesión** (autenticado) | `SET SESSION AUTHORIZATION` (solo superusuarios) |
| **`current_user`** | El rol con el que se **comprueban los privilegios** en este momento | `SET ROLE`, funciones `SECURITY DEFINER` |

```sql
SELECT session_user, current_user;      -- ana | ana
SET ROLE ventas_owner;                  -- requiere pertenencia con SET
SELECT session_user, current_user;      -- ana | ventas_owner
CREATE TABLE ventas.nueva (...);        -- la tabla pertenece a ventas_owner, no a ana
RESET ROLE;
```

`SET ROLE` es la base de un patrón muy útil: los objetos de producción pertenecen a un **rol propietario** sin `LOGIN`, y las personas autorizadas lo asumen temporalmente para desplegar cambios, de modo que nadie inicia sesión directamente como propietario.

### 2.5. Roles predefinidos

PostgreSQL incluye **roles predefinidos** que otorgan capacidades administrativas concretas sin necesidad de `SUPERUSER`:

| Rol predefinido | Capacidad | Versión |
| --- | --- | --- |
| **`pg_read_all_data`** | `SELECT` en todas las tablas, vistas y secuencias, y `USAGE` en todos los esquemas | 14 |
| **`pg_write_all_data`** | `INSERT`, `UPDATE`, `DELETE` en todas las tablas y `USAGE` en todos los esquemas | 14 |
| **`pg_monitor`** | Agrupa `pg_read_all_settings`, `pg_read_all_stats` y `pg_stat_scan_tables`: lo necesario para herramientas de monitoreo | 10 |
| `pg_read_all_settings` | Ver todos los parámetros (incluidos los reservados a superusuarios) | 10 |
| `pg_read_all_stats` | Ver todas las vistas `pg_stat_*` con información de todas las sesiones | 10 |
| `pg_stat_scan_tables` | Ejecutar funciones de monitoreo que pueden bloquear tablas | 10 |
| **`pg_signal_backend`** | Cancelar o terminar sesiones de otros roles (no de superusuarios) | 9.6 |
| `pg_checkpoint` | Ejecutar `CHECKPOINT` | 15 |
| **`pg_maintain`** | `VACUUM`, `ANALYZE`, `CLUSTER`, `REFRESH MATERIALIZED VIEW`, `REINDEX` y `LOCK TABLE` en todas las relaciones | 17 |
| `pg_create_subscription` | Crear suscripciones de replicación lógica | 16 |
| `pg_use_reserved_connections` | Usar las conexiones de `reserved_connections` | 16 |
| `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program` | `COPY` desde o hacia archivos y programas del servidor | 11 |
| **`pg_database_owner`** | Rol implícito cuyo único miembro es el **propietario de la base actual**; propietario del esquema `public` en las bases nuevas | 14 |

Los roles `pg_read_server_files`, `pg_write_server_files` y `pg_execute_server_program` dan acceso al sistema de archivos o a la ejecución de programas como el usuario del sistema operativo `postgres`: son prácticamente equivalentes a superusuario y deben concederse con extremo cuidado.

### 2.6. `CREATEROLE` desde la versión 16

| Versión | Alcance de `CREATEROLE` |
| --- | --- |
| Hasta la 15 | Podía crear, modificar y eliminar **cualquier** rol no superusuario, y concederse a sí mismo la pertenencia a cualquier rol: en la práctica, casi equivalente a superusuario |
| **Desde la 16** | Puede crear roles, pero solo **gestionar** (modificar, eliminar, conceder) los roles sobre los que tiene **`ADMIN OPTION`**; al crear un rol, recibe automáticamente `ADMIN` sobre él (y, según `createrole_self_grant`, también `INHERIT`/`SET`). No puede conceder atributos que no tiene (`REPLICATION`, `BYPASSRLS`) |

Esto permite delegar la gestión de usuarios (por ejemplo, a un equipo de soporte) sin conceder superusuario.

### 2.7. El pseudorrol `PUBLIC`

`PUBLIC` representa a **todos los roles**, presentes y futuros. Un privilegio concedido a `PUBLIC` lo tiene cualquiera que pueda conectarse. Por defecto, PostgreSQL concede a `PUBLIC`:

| Objeto | Privilegios por defecto a `PUBLIC` |
| --- | --- |
| Bases de datos | `CONNECT`, `TEMPORARY` |
| Funciones y procedimientos | **`EXECUTE`** |
| Lenguajes | `USAGE` |
| Tipos y dominios | `USAGE` |
| Esquema `public` (bases creadas en la 15+) | `USAGE` (ya **no** `CREATE`) |

Endurecer estos valores por defecto (por ejemplo, revocar `CONNECT` a `PUBLIC` en cada base y `EXECUTE` en las funciones sensibles) es parte de la configuración segura ([S16D3](S16D3_GRANT_REVOKE.md)).

### 2.8. Propiedad de los objetos

| Regla | Consecuencia |
| --- | --- |
| Todo objeto tiene un **propietario** (el rol que lo creó o el asignado con `ALTER ... OWNER TO`) | El propietario tiene todos los privilegios sobre él, puede concederlos y es el único (con los superusuarios) que puede modificarlo o eliminarlo |
| Los privilegios del propietario son **implícitos** | No se pueden revocar de forma efectiva para `ALTER`/`DROP` |
| Un rol **no puede eliminarse** mientras posea objetos o tenga privilegios concedidos en alguna base | Antes hay que usar `REASSIGN OWNED BY` y `DROP OWNED BY` en **cada** base del clúster |

---

## 3. Arquitectura y componentes

### 3.1. Catálogos

| Catálogo o vista | Contenido |
| --- | --- |
| `pg_authid` | Roles con todos sus atributos y verificadores de contraseña (solo superusuarios) |
| **`pg_roles`** | Vista pública de `pg_authid` sin contraseñas |
| `pg_user`, `pg_group` | Vistas de compatibilidad |
| **`pg_auth_members`** | Pertenencias: `roleid`, `member`, `grantor`, `admin_option`, `inherit_option` (16+), `set_option` (16+) |
| `pg_shdepend` | Dependencias de roles: objetos que poseen y privilegios concedidos en cada base |
| `pg_db_role_setting` | Parámetros fijados por rol ([S15D1](S15D1_POSTGRESQL_CONF.md)) |

### 3.2. Comprobación de privilegios

Cuando una sesión accede a un objeto:

1. Se toma el **`current_user`**.
2. Si es **superusuario**, se permite.
3. Si es el **propietario** del objeto (o miembro con herencia del propietario), se permite.
4. Si el privilegio está concedido a `current_user`, a algún rol del que es miembro **con `INHERIT`** (transitivamente), o a `PUBLIC`, se permite.
5. Si no, error `permission denied`.

Las funciones de `has_*_privilege` (`has_table_privilege`, `has_schema_privilege`...) y `pg_has_role` permiten comprobarlo sin intentar la operación.

### 3.3. Funciones `SECURITY DEFINER`

Una función `SECURITY DEFINER` se ejecuta con el `current_user` igual a su **propietario** ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.3). Es el mecanismo para conceder una **capacidad controlada** (por ejemplo, "cerrar el día") sin conceder los privilegios subyacentes: el rol que ejecuta la función no necesita acceso a las tablas. Exige fijar `search_path` y revisar el código ([S12D3](S12D3_SQL_DINAMICO.md), sección 3.4).

---

## 4. Funcionamiento interno

### 4.1. Herencia paso a paso

```text
 ana ──(INHERIT)──► ventas_rw ──(INHERIT)──► ventas_ro
                                              └─ SELECT ON ALL TABLES IN SCHEMA ventas
 ana ──(SET, sin INHERIT)──► ventas_owner (propietario de las tablas de ventas)
```

| Acción de `ana` | Resultado |
| --- | --- |
| `SELECT * FROM ventas.pedido` | Permitido: hereda `SELECT` de `ventas_ro` a través de `ventas_rw` |
| `INSERT INTO ventas.pedido ...` | Permitido si `ventas_rw` tiene `INSERT` |
| `ALTER TABLE ventas.pedido ...` | Denegado: no hereda la propiedad (pertenencia sin `INHERIT`) |
| `SET ROLE ventas_owner; ALTER TABLE ...` | Permitido: asume el rol propietario de forma explícita (y queda registrado) |

### 4.2. Eliminar un rol que posee objetos

```text
 1. En cada base del clúster:
      REASSIGN OWNED BY ex_empleado TO nuevo_propietario;   -- transfiere los objetos
      DROP OWNED BY ex_empleado;                            -- elimina los privilegios concedidos y objetos restantes
 2. DROP ROLE ex_empleado;                                  -- ahora no tiene dependencias
```

`DROP OWNED BY` elimina los objetos que aún posea ese rol en la base actual: por eso va **después** de `REASSIGN OWNED`. Si el rol tiene dependencias en otra base, `DROP ROLE` falla e indica cuáles.

---

## 5. Conceptos técnicos importantes

### 5.1. Patrón de roles recomendado

| Capa | Rol | Características |
| --- | --- | --- |
| **Propietario** | `erp_owner` | `NOLOGIN`; posee esquemas y objetos de la aplicación; solo se asume con `SET ROLE` para desplegar |
| **Funcionales (grupos)** | `erp_ro`, `erp_rw`, `erp_exec` | `NOLOGIN`; reciben los privilegios sobre los objetos (lectura, escritura, ejecución de funciones) |
| **Aplicaciones** | `app_erp`, `app_informes` | `LOGIN`; miembros de los roles funcionales que necesitan |
| **Personas** | `ana`, `jlopez` | `LOGIN`; miembros de roles funcionales según su puesto; con `SET` sobre el propietario solo quienes despliegan |
| **Administración** | `dba` (grupo) | Miembros con capacidades administrativas mediante roles predefinidos (`pg_monitor`, `pg_signal_backend`, `pg_maintain`, `CREATEROLE`) y superusuario solo para quien lo necesite realmente |
| **Servicios** | `monitoreo`, `replicador`, `copias` | `LOGIN` con capacidades mínimas (`pg_monitor`; `REPLICATION`; los necesarios para la herramienta de copias) |

Ventajas: los privilegios se gestionan en pocos roles de grupo; las altas y bajas de personas solo cambian pertenencias; nadie inicia sesión como propietario ni como superusuario para el trabajo diario.

### 5.2. Minimizar `SUPERUSER`

| Necesidad | Alternativa a `SUPERUSER` |
| --- | --- |
| Monitoreo | `pg_monitor` |
| Cancelar sesiones de otros | `pg_signal_backend` |
| Mantenimiento (`VACUUM`, `ANALYZE`, `REINDEX`) | `pg_maintain` (17+) o privilegio `MAINTAIN` por tabla |
| Leer o escribir todos los datos | `pg_read_all_data`, `pg_write_all_data` |
| Gestionar usuarios | `CREATEROLE` (16+, con su alcance limitado) |
| Cambiar parámetros concretos | `GRANT SET` / `GRANT ALTER SYSTEM ON PARAMETER` (15+) |
| `CHECKPOINT` | `pg_checkpoint` |
| Replicación | Atributo `REPLICATION` |
| Crear extensiones | Extensiones marcadas como `trusted` pueden crearlas los propietarios de la base con `CREATE` |

Siguen requiriendo superusuario algunas operaciones (crear extensiones no confiables, cargar bibliotecas, ciertos parámetros, `ALTER SYSTEM` sin privilegios concedidos), por lo que se mantiene una cuenta de superusuario protegida (normalmente `postgres`, accesible solo localmente con `peer`) para esas tareas.

### 5.3. Roles en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Usuarios y roles | Un único concepto (rol), con o sin `LOGIN` | Usuarios y roles son objetos distintos |
| Usuario y esquema | Independientes: un rol puede poseer varios esquemas | Cada usuario **es** un esquema |
| Ámbito | Global del clúster | Por base (o comunes y locales en una CDB) |
| Privilegios del sistema | Atributos de rol y roles predefinidos | Cientos de privilegios de sistema (`CREATE TABLE`, `SELECT ANY TABLE`...) |
| Roles activos | Herencia automática (`INHERIT`) o `SET ROLE` | Roles por defecto y `SET ROLE`; roles deshabilitados en unidades con derechos del propietario ([S12D3](S12D3_SQL_DINAMICO.md)) |
| Superusuario | `SUPERUSER` | `SYSDBA` y privilegios administrativos (`SYSOPER`, `SYSBACKUP`, `SYSDG`, `SYSKM`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Estructura de roles de una aplicación

```sql
-- Propietario de los objetos: no inicia sesión
CREATE ROLE erp_owner NOLOGIN;
CREATE SCHEMA ventas AUTHORIZATION erp_owner;

-- Roles funcionales
CREATE ROLE erp_ro NOLOGIN;
CREATE ROLE erp_rw NOLOGIN;
GRANT erp_ro TO erp_rw;                          -- quien escribe también lee

-- Aplicación y personas
CREATE ROLE app_erp LOGIN PASSWORD 'xxxxxxxx' CONNECTION LIMIT 60;
GRANT erp_rw TO app_erp;

CREATE ROLE ana LOGIN;                           -- autenticación externa (Kerberos/LDAP; S16D4)
GRANT erp_ro TO ana;
GRANT erp_owner TO ana WITH INHERIT FALSE, SET TRUE;   -- puede desplegar asumiendo el rol propietario
```

Los privilegios sobre los objetos se conceden a `erp_ro` y `erp_rw` ([S16D3](S16D3_GRANT_REVOKE.md)).

### 6.2. Consultar roles y pertenencias

```sql
SELECT rolname, rolcanlogin, rolsuper, rolcreatedb, rolcreaterole, rolreplication,
       rolbypassrls, rolconnlimit, rolvaliduntil
FROM   pg_roles
WHERE  rolname !~ '^pg_'
ORDER  BY rolname;

SELECT r.rolname AS rol, m.rolname AS miembro, g.rolname AS concedido_por,
       am.admin_option, am.inherit_option, am.set_option
FROM   pg_auth_members am
JOIN   pg_roles r ON r.oid = am.roleid
JOIN   pg_roles m ON m.oid = am.member
JOIN   pg_roles g ON g.oid = am.grantor
ORDER  BY r.rolname, m.rolname;
```

```text
-- En psql
\du+
\drg          -- pertenencias con sus opciones (16+)
```

### 6.3. Roles predefinidos para servicios

```sql
CREATE ROLE monitoreo LOGIN PASSWORD 'xxxxxxxx';
GRANT pg_monitor, pg_use_reserved_connections TO monitoreo;

CREATE ROLE soporte_n2 LOGIN;
GRANT pg_signal_backend, pg_maintain TO soporte_n2;        -- pg_maintain en 17+

CREATE ROLE replicador LOGIN REPLICATION PASSWORD 'xxxxxxxx';
```

### 6.4. Delegar la gestión de usuarios (16+)

```sql
CREATE ROLE gestor_usuarios LOGIN CREATEROLE;
-- gestor_usuarios crea un rol: recibe ADMIN sobre él automáticamente
SET ROLE gestor_usuarios;
CREATE ROLE nuevo_analista LOGIN;
GRANT erp_ro TO nuevo_analista;      -- solo si gestor_usuarios tiene ADMIN sobre erp_ro
RESET ROLE;

GRANT erp_ro TO gestor_usuarios WITH ADMIN OPTION, INHERIT FALSE, SET FALSE;
-- Puede dar acceso de lectura a otros sin poder leer él mismo los datos
```

### 6.5. Comprobar privilegios efectivos

```sql
SELECT pg_has_role('ana', 'erp_ro', 'USAGE')    AS hereda_erp_ro,     -- privilegios utilizables
       pg_has_role('ana', 'erp_owner', 'SET')    AS puede_asumir_owner,
       pg_has_role('ana', 'erp_owner', 'USAGE')  AS hereda_owner,
       has_table_privilege('ana', 'ventas.pedido', 'SELECT') AS lee_pedido,
       has_table_privilege('ana', 'ventas.pedido', 'INSERT') AS inserta_pedido;
```

### 6.6. Baja de un rol con objetos

```sql
-- Ejecutar en cada base del clúster donde el rol tenga objetos o privilegios
\c erp
REASSIGN OWNED BY ex_consultor TO erp_owner;
DROP OWNED BY ex_consultor;
\c informes
REASSIGN OWNED BY ex_consultor TO informes_owner;
DROP OWNED BY ex_consultor;

DROP ROLE ex_consultor;
-- ERROR si quedan dependencias en otra base:
-- role "ex_consultor" cannot be dropped because some objects depend on it
-- DETAIL:  privileges for table historico.ventas in database dw
```

### 6.7. Roles con capacidades peligrosas

```sql
-- Inventario de roles con atributos o pertenencias de alto riesgo
SELECT rolname, rolsuper, rolcreaterole, rolreplication, rolbypassrls
FROM   pg_roles
WHERE  rolsuper OR rolcreaterole OR rolreplication OR rolbypassrls;

SELECT m.rolname AS miembro, r.rolname AS rol_peligroso
FROM   pg_auth_members am
JOIN   pg_roles r ON r.oid = am.roleid
JOIN   pg_roles m ON m.oid = am.member
WHERE  r.rolname IN ('pg_read_server_files', 'pg_write_server_files', 'pg_execute_server_program',
                     'pg_write_all_data', 'pg_read_all_data');
```

---

## 7. Enfoque profesional DBA

- **Diseñar una jerarquía de roles**: propietarios sin `LOGIN`, roles funcionales que reciben los privilegios, roles de aplicación y de personas que son miembros, roles de servicio con capacidades mínimas.
- **Minimizar `SUPERUSER`** usando roles predefinidos (`pg_monitor`, `pg_signal_backend`, `pg_maintain`, `pg_read_all_data`...), atributos concretos y privilegios sobre parámetros.
- **Aprovechar las opciones de pertenencia** (16+): `INHERIT` para el uso diario, `SET` sin `INHERIT` para asumir el rol propietario de forma explícita, `ADMIN` para delegar la gestión.
- **Usar `CREATEROLE`** (16+) para delegar la administración de usuarios con alcance limitado.
- **Controlar `PUBLIC`**: revisar y endurecer los privilegios por defecto.
- **Gestionar la propiedad**: objetos de producción propiedad de roles sin `LOGIN`; procedimiento de baja con `REASSIGN OWNED` y `DROP OWNED` en todas las bases.
- **Auditar periódicamente** roles con atributos o pertenencias de alto riesgo y pertenencias innecesarias.
- **No trasladar** el modelo de usuarios y esquemas de Oracle a PostgreSQL sin adaptarlo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aplicaciones conectadas como `postgres` o superusuario | Cualquier fallo o inyección tiene control total | Roles de aplicación con privilegios mínimos |
| Objetos de producción propiedad de personas | Bajas imposibles sin reasignar; privilegios implícitos amplios | Rol propietario sin `LOGIN` |
| Privilegios concedidos a usuarios individuales | Administración inmanejable | Roles de grupo |
| Pertenencia con `INHERIT` al rol propietario | Las personas modifican estructuras sin darse cuenta | `SET` sin `INHERIT` |
| `CREATEROLE` en versiones anteriores a la 16 | Casi equivalente a superusuario | Restringirlo; actualizar |
| Roles `pg_*_server_files`/`pg_execute_server_program` concedidos | Acceso al sistema operativo | Solo cuando sea imprescindible |
| `BYPASSRLS` innecesario | Anula la seguridad por filas | Solo para roles de servicio concretos |
| `VALID UNTIL` como "caducidad de la cuenta" | Solo afecta a la contraseña | Gestionar el ciclo de vida de la cuenta ([S16D2](S16D2_USUARIOS.md)) |
| `DROP ROLE` sin limpiar todas las bases | Error por dependencias | `REASSIGN OWNED` y `DROP OWNED` en cada base |
| Ciclo de pertenencias | No permitido | Diseño jerárquico |
| Privilegios por defecto de `PUBLIC` sin revisar | Acceso más amplio del previsto | Endurecimiento ([S16D3](S16D3_GRANT_REVOKE.md)) |

---

## 9. Resumen conceptual

- En PostgreSQL, **usuario y grupo son lo mismo**: un **rol**, global del clúster; un usuario es un rol con `LOGIN`.
- Los **atributos** (`LOGIN`, `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `REPLICATION`, `BYPASSRLS`, `INHERIT`, `CONNECTION LIMIT`, `PASSWORD`, `VALID UNTIL`) definen las capacidades globales; `VALID UNTIL` solo caduca la contraseña.
- La **pertenencia** entre roles tiene desde la 16 tres opciones: **`INHERIT`** (usar los privilegios automáticamente), **`SET`** (poder asumir el rol con `SET ROLE`) y **`ADMIN`** (gestionar la pertenencia); los privilegios se heredan transitivamente.
- **`session_user`** es quien se autenticó; **`current_user`** es con quien se comprueban los privilegios (cambia con `SET ROLE` y con funciones `SECURITY DEFINER`).
- Los **roles predefinidos** (`pg_read_all_data`, `pg_write_all_data`, `pg_monitor`, `pg_signal_backend`, `pg_checkpoint`, `pg_maintain`, `pg_use_reserved_connections`, `pg_database_owner`...) permiten delegar sin `SUPERUSER`; los de acceso a archivos y programas del servidor son casi equivalentes a superusuario.
- Desde la 16, **`CREATEROLE`** solo gestiona los roles sobre los que tiene `ADMIN`.
- **`PUBLIC`** representa a todos los roles y recibe privilegios por defecto (`CONNECT`, `TEMPORARY`, `EXECUTE` de funciones...) que deben revisarse.
- Todo objeto tiene un **propietario** con privilegios implícitos; un rol con objetos o privilegios no se elimina sin `REASSIGN OWNED` y `DROP OWNED` en cada base.
- El patrón profesional separa **propietarios** sin `LOGIN`, **roles funcionales**, **aplicaciones**, **personas**, **administración** y **servicios**.

---

## Referencias y documentación oficial

- [PostgreSQL — Database Roles (visión general)](https://www.postgresql.org/docs/current/user-manag.html)
- [PostgreSQL — Role Attributes](https://www.postgresql.org/docs/current/role-attributes.html)
- [PostgreSQL — Role Membership](https://www.postgresql.org/docs/current/role-membership.html)
- [PostgreSQL — Dropping Roles](https://www.postgresql.org/docs/current/role-removal.html)
- [PostgreSQL — Predefined Roles](https://www.postgresql.org/docs/current/predefined-roles.html)
- [PostgreSQL — CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html) y [ALTER ROLE](https://www.postgresql.org/docs/current/sql-alterrole.html)
- [PostgreSQL — GRANT (pertenencia y opciones `ADMIN`, `INHERIT`, `SET`)](https://www.postgresql.org/docs/current/sql-grant.html)
- [PostgreSQL — SET ROLE](https://www.postgresql.org/docs/current/sql-set-role.html)
- [PostgreSQL — REASSIGN OWNED](https://www.postgresql.org/docs/current/sql-reassign-owned.html) y [DROP OWNED](https://www.postgresql.org/docs/current/sql-drop-owned.html)
- [PostgreSQL — `pg_roles`](https://www.postgresql.org/docs/current/view-pg-roles.html) y [`pg_auth_members`](https://www.postgresql.org/docs/current/catalog-pg-auth-members.html)
- [PostgreSQL — Access Privilege Inquiry Functions (`has_*_privilege`, `pg_has_role`)](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-INFO-ACCESS)
- [PostgreSQL 16 — Release Notes (cambios en `CREATEROLE` y en las pertenencias)](https://www.postgresql.org/docs/release/16.0/)

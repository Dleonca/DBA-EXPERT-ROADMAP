# Privilegios en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los usuarios y los roles se estudiaron en [S21D1](S21D1_USUARIOS.md) y [S21D2](S21D2_ROLES.md); la comparación con `GRANT`/`REVOKE` de PostgreSQL, en [S16D3](S16D3_GRANT_REVOKE.md) (sección 5.4). Este documento estudia los **privilegios de Oracle**: los **privilegios de sistema** (incluidos los peligrosos **`ANY`**) y los **de objeto** (por tipo de objeto, por columna, `READ` frente a `SELECT`); los **privilegios de esquema** de 23ai; `WITH ADMIN OPTION` y `WITH GRANT OPTION` y sus diferencias en la **revocación**; los privilegios concedidos a **`PUBLIC`**; el acceso al **diccionario** (`SELECT ANY DICTIONARY`, `O7_DICTIONARY_ACCESSIBILITY`); los privilegios en **PL/SQL** (derechos del definidor e invocador, `INHERIT PRIVILEGES`); los **objetos directorio** y las ACL de red; el **análisis de privilegios** (`DBMS_PRIVILEGE_CAPTURE`); la aplicación del **mínimo privilegio**; y una visión general de los controles complementarios (VPD, Database Vault). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un **privilegio** es el derecho a ejecutar una sentencia SQL concreta o a acceder a un objeto concreto. Oracle tiene un sistema de privilegios muy granular: más de 200 privilegios de sistema y privilegios de objeto para cada tipo de objeto.

El principio rector es el de **mínimo privilegio**: cada cuenta debe tener exactamente lo necesario para su función. Su incumplimiento es una de las causas más frecuentes de incidentes de seguridad en bases de datos:

- Cuentas de aplicación con privilegios **`ANY`** o con el rol `DBA`, que convierten una inyección SQL en un compromiso total.
- Privilegios concedidos a **`PUBLIC`** que cualquier usuario puede aprovechar.
- Paquetes del sistema potencialmente peligrosos (`UTL_FILE`, `UTL_HTTP`, `DBMS_SQL`...) accesibles sin necesidad.
- Acumulación de privilegios a lo largo de los años sin revisión.

El DBA debe saber conceder, revocar, **analizar** qué se usa realmente y reducir lo que sobra.

---

## 2. Fundamentos y conceptos

### 2.1. Privilegios de sistema

| Categoría | Ejemplos |
| --- | --- |
| Sesión | `CREATE SESSION`, `ALTER SESSION`, `RESTRICTED SESSION`, `SET CONTAINER` |
| Objetos propios | `CREATE TABLE`, `CREATE VIEW`, `CREATE PROCEDURE`, `CREATE SEQUENCE`, `CREATE SYNONYM`, `CREATE TRIGGER`, `CREATE TYPE`, `CREATE MATERIALIZED VIEW`, `CREATE JOB` |
| **Objetos de cualquier esquema (`ANY`)** | `SELECT ANY TABLE`, `INSERT/UPDATE/DELETE ANY TABLE`, `CREATE ANY TABLE`, `DROP ANY TABLE`, `ALTER ANY TABLE`, **`EXECUTE ANY PROCEDURE`**, **`CREATE ANY PROCEDURE`**, `GRANT ANY OBJECT PRIVILEGE`, `CREATE ANY DIRECTORY`, `CREATE ANY TRIGGER` |
| Administración | `CREATE USER`, `ALTER USER`, `DROP USER`, `GRANT ANY ROLE`, `GRANT ANY PRIVILEGE`, **`ALTER SYSTEM`**, `ALTER DATABASE`, `CREATE TABLESPACE`, `AUDIT SYSTEM`, `BECOME USER` |
| Diccionario | `SELECT ANY DICTIONARY`, `ANALYZE ANY DICTIONARY` |
| Espacio | `UNLIMITED TABLESPACE` |
| Otros | `EXEMPT ACCESS POLICY` (ignora VPD), `EXEMPT REDACTION POLICY`, `ADMINISTER DATABASE TRIGGER`, `LOGMINING`, `ADMINISTER KEY MANAGEMENT` |

Los privilegios **`ANY`** actúan sobre los objetos de **todos** los esquemas (excepto `SYS`, salvo configuraciones heredadas). Varios permiten **escalar privilegios** hasta `DBA` o `SYS`: por ejemplo, `CREATE ANY PROCEDURE` + `EXECUTE ANY PROCEDURE`, `CREATE ANY TRIGGER`, `ALTER USER`, `GRANT ANY PRIVILEGE`, `BECOME USER`, `CREATE ANY DIRECTORY`. Deben tratarse como privilegios de administración.

### 2.2. Privilegios de objeto

| Objeto | Privilegios |
| --- | --- |
| Tabla | `SELECT`, **`READ`**, `INSERT`, `UPDATE`, `DELETE`, `ALTER`, `INDEX`, `REFERENCES`, `DEBUG`, `FLASHBACK`, `ON COMMIT REFRESH`, `QUERY REWRITE` |
| Vista | `SELECT`, `READ`, `INSERT`, `UPDATE`, `DELETE`, `MERGE VIEW`, `UNDER`, `REFERENCES` |
| Secuencia | `SELECT`, `ALTER` |
| Procedimiento, función, paquete | `EXECUTE`, `DEBUG` |
| Tipo | `EXECUTE`, `UNDER`, `DEBUG` |
| Directorio | `READ`, `WRITE`, `EXECUTE` |
| Vista materializada | `SELECT`, `READ`, `QUERY REWRITE`... |

| Matiz | Detalle |
| --- | --- |
| **`READ`** (12.1.0.2+) | Permite consultar pero **no** `SELECT ... FOR UPDATE` ni `LOCK TABLE`: preferible para cuentas de solo lectura (no pueden bloquear filas) |
| Privilegios por **columna** | `INSERT`, `UPDATE` y `REFERENCES` pueden concederse sobre columnas concretas: `GRANT UPDATE (estado) ON app_owner.pedidos TO app_user` (para `SELECT` por columnas se usan vistas) |
| Propietario | Tiene todos los privilegios sobre sus objetos; no necesita concesiones |

### 2.3. Privilegios de esquema (23ai)

Desde 23ai existen **privilegios de esquema**: `GRANT SELECT ANY TABLE ON SCHEMA app_owner TO app_ro`. Conceden el privilegio sobre **todos los objetos actuales y futuros** de un esquema concreto, sin el alcance global de los privilegios `ANY` ni la necesidad de conceder objeto a objeto. Vistas: `DBA_SCHEMA_PRIVS`. (Confirmar la lista de privilegios admitidos en la documentación de la versión.)

### 2.4. Opciones de concesión y revocación

| Opción | Se aplica a | Permite | Revocación |
| --- | --- | --- | --- |
| **`WITH ADMIN OPTION`** | Privilegios de **sistema** y **roles** | Conceder y revocar el privilegio/rol a otros | **No en cascada**: si se revoca a A, lo que A concedió a B **permanece** |
| **`WITH GRANT OPTION`** | Privilegios de **objeto** (a usuarios, no a roles) | Conceder el privilegio sobre el objeto a otros | **En cascada**: si se revoca a A, se revoca también lo que A concedió |

`DBA_TAB_PRIVS.GRANTOR` permite saber quién concedió cada privilegio de objeto.

### 2.5. `PUBLIC`

Todo lo concedido a `PUBLIC` lo tiene cualquier usuario de la base. Por defecto, `PUBLIC` tiene `EXECUTE` sobre muchos paquetes del sistema, entre ellos algunos que las guías de seguridad recomiendan revisar: `UTL_FILE`, `UTL_TCP`, `UTL_SMTP`, `UTL_HTTP`, `UTL_INADDR`, `DBMS_RANDOM`, `DBMS_LOB`, `DBMS_SQL`, `DBMS_XMLGEN`, `DBMS_JOB`... Revocar esos privilegios puede romper componentes que los usan, por lo que se hace tras analizar las dependencias (y conceder explícitamente a quien los necesite). Los *benchmarks* CIS listan los paquetes concretos.

### 2.6. Acceso al diccionario

| Mecanismo | Efecto |
| --- | --- |
| `SELECT ANY TABLE` | **No** da acceso a los objetos de `SYS` (con `O7_DICTIONARY_ACCESSIBILITY = FALSE`, el valor por defecto; el parámetro desaparece en 21c) |
| **`SELECT ANY DICTIONARY`** | Lectura de los objetos del diccionario (desde 12c excluye tablas sensibles como `USER$` con los *hashes*, `ENC$`, `DEFAULT_PWD$`, `LINK$`...) |
| `SELECT_CATALOG_ROLE` | Lectura de las vistas del diccionario (no de las tablas base) |
| Vistas `USER_*`, `ALL_*` | Accesibles a todos: muestran lo propio y lo accesible |

### 2.7. Privilegios y PL/SQL

| Concepto | Detalle |
| --- | --- |
| **Derechos del definidor** (`AUTHID DEFINER`) | El código se ejecuta con los privilegios **directos** del propietario: quien tiene `EXECUTE` puede hacer lo que el código hace, aunque no tenga privilegios sobre las tablas (encapsulación) |
| **Derechos del invocador** (`AUTHID CURRENT_USER`) | El código se ejecuta con los privilegios del invocador |
| **`INHERIT PRIVILEGES`** (12c+) | Para que un procedimiento con derechos del invocador propiedad de A se ejecute con los privilegios de B cuando B lo invoca, A necesita `INHERIT PRIVILEGES ON USER B` (al crear un usuario, Oracle concede por defecto `INHERIT PRIVILEGES ON USER` de ese usuario a `PUBLIC`; para usuarios privilegiados conviene revocarlo y concederlo solo a los propietarios de código de confianza); protege contra código malicioso que aprovecha los privilegios de usuarios con más poder |
| Inyección SQL | En código de derechos del definidor con SQL dinámico, una inyección se ejecuta con los privilegios del propietario ([S12D3](S12D3_SQL_DINAMICO.md)) |

### 2.8. Directorios y acceso a la red

| Recurso | Control |
| --- | --- |
| **Objetos directorio** (`CREATE DIRECTORY`) | Mapean una ruta del servidor; `READ`/`WRITE` sobre el directorio controlan el acceso desde `UTL_FILE`, Data Pump, tablas externas; `CREATE ANY DIRECTORY` es peligroso (permite leer o escribir archivos del servidor con los permisos del usuario `oracle`) |
| **ACL de red** (`DBMS_NETWORK_ACL_ADMIN`, en 12c+ `DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE`) | `UTL_HTTP`, `UTL_SMTP`, `UTL_TCP` solo acceden a los destinos y puertos permitidos para cada usuario; vistas `DBA_HOST_ACES`, `DBA_HOST_ACLS` |

---

## 3. Arquitectura y componentes

### 3.1. Vistas de privilegios

| Vista | Contenido |
| --- | --- |
| **`DBA_SYS_PRIVS`** | Privilegios de sistema por usuario o rol (`ADMIN_OPTION`, `COMMON`, `INHERITED`) |
| **`DBA_TAB_PRIVS`** | Privilegios de objeto (todos los tipos, no solo tablas): `GRANTEE`, `OWNER`, `TABLE_NAME`, `GRANTOR`, `PRIVILEGE`, `GRANTABLE`, `TYPE` |
| `DBA_COL_PRIVS` | Privilegios por columna |
| `DBA_SCHEMA_PRIVS` (23ai) | Privilegios de esquema |
| `SESSION_PRIVS` | Privilegios efectivos de la sesión actual |
| `SYSTEM_PRIVILEGE_MAP`, `TABLE_PRIVILEGE_MAP` | Catálogo de privilegios |
| `DBA_DIRECTORIES` | Directorios |
| `DBA_HOST_ACES` | ACL de red |

### 3.2. Análisis de privilegios (*Privilege Analysis*)

El paquete **`DBMS_PRIVILEGE_CAPTURE`** registra **qué privilegios y roles se usan realmente** durante un periodo:

| Tipo de captura | Alcance |
| --- | --- |
| `G_DATABASE` | Toda la base (excepto `SYS`) |
| `G_ROLE` | Uso de ciertos roles |
| `G_CONTEXT` | Sesiones que cumplen una condición (por ejemplo, un módulo o un usuario) |
| `G_ROLE_AND_CONTEXT` | Combinación |

| Paso | Procedimiento |
| --- | --- |
| 1 | `CREATE_CAPTURE` |
| 2 | `ENABLE_CAPTURE` durante un periodo representativo (incluido el cierre de mes, procesos anuales...) |
| 3 | `DISABLE_CAPTURE` y `GENERATE_RESULT` |
| 4 | Consultar `DBA_USED_PRIVS`, `DBA_UNUSED_PRIVS`, `DBA_USED_SYSPRIVS`, `DBA_UNUSED_SYSPRIVS`, `DBA_USED_OBJPRIVS`... |
| 5 | Revocar lo no usado (con pruebas) |

Requiere el rol `CAPTURE_ADMIN`. Originalmente formaba parte de Database Vault; desde finales de 2018 Oracle lo incluye en Enterprise Edition sin licencia adicional (confirmar con las condiciones de licencia vigentes).

### 3.3. Controles complementarios

| Control | Función |
| --- | --- |
| **Virtual Private Database** (`DBMS_RLS`) | Predicados añadidos automáticamente a las consultas: seguridad por filas (incluido en EE) |
| **Oracle Label Security** | Seguridad por etiquetas (opción) |
| **Data Redaction** | Enmascarado dinámico de columnas en los resultados (Advanced Security) |
| **Database Vault** | Reinos (*realms*) que impiden incluso a los DBA con privilegios `ANY` acceder a los datos de aplicación; reglas de comandos; separación de funciones (opción con licencia) |
| **Real Application Security** | Modelo de seguridad para aplicaciones con usuarios ligeros |

Estos controles se estudian más adelante; aquí basta saber que los privilegios del modelo estándar no son el único nivel de control disponible.

---

## 4. Funcionamiento interno

### 4.1. Comprobación de privilegios

1. Al **analizar** una sentencia, Oracle resuelve los nombres y comprueba que la sesión tiene los privilegios necesarios sobre cada objeto (directos, por roles habilitados, por `PUBLIC`, por privilegios `ANY` o de esquema).
2. Si el objeto existe pero no hay privilegio, el error suele ser **`ORA-00942: table or view does not exist`** (para no revelar su existencia) u **`ORA-01031: insufficient privileges`** (cuando el objeto es visible).
3. Los cursores compartidos guardan la información de autorización; un cambio de privilegios invalida lo necesario.
4. En PL/SQL de derechos del definidor, la comprobación se hace con los privilegios directos del propietario, en la **compilación** para el SQL estático.

### 4.2. Revocación y dependencias

| Revocación | Efecto en los objetos |
| --- | --- |
| Privilegio de objeto usado por una vista o procedimiento de otro usuario | El objeto dependiente pasa a **inválido** y falla al recompilar |
| Privilegio con `GRANT OPTION` | Revocación en cascada a las concesiones derivadas |
| Privilegio de sistema con `ADMIN OPTION` | Sin cascada |
| `REFERENCES` usado por claves foráneas | Requiere `CASCADE CONSTRAINTS` para revocar (elimina las restricciones) |

---

## 5. Conceptos técnicos importantes

### 5.1. Aplicación del mínimo privilegio

| Práctica | Detalle |
| --- | --- |
| Sin privilegios `ANY` en cuentas de aplicación | Privilegios de objeto (o de esquema en 23ai) |
| Encapsular el acceso en una API PL/SQL | `EXECUTE` sobre paquetes en lugar de DML sobre tablas |
| `READ` en lugar de `SELECT` para solo lectura | Sin bloqueos de filas |
| Revisar `PUBLIC` según la guía CIS/STIG | Paquetes de red y de archivos |
| ACL de red y directorios mínimos | Exfiltración |
| Análisis de privilegios periódico | Eliminar lo no usado |
| `WITH GRANT OPTION` y `WITH ADMIN OPTION` solo a administradores | Control de la difusión |
| Conceder a roles, no a usuarios | Mantenimiento |
| Documentar y revisar | Evidencias de auditoría |

### 5.2. Privilegios de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Privilegios de sistema | Muy granulares (`CREATE TABLE`, `ANY`...) | Atributos de rol (`CREATEDB`, `CREATEROLE`) y privilegios sobre bases/esquemas |
| Sobre todos los objetos de un esquema | Privilegios de esquema (23ai) o `ANY` | `GRANT ... ON ALL TABLES IN SCHEMA`, `ALTER DEFAULT PRIVILEGES` |
| Privilegios por defecto para objetos futuros | Privilegios de esquema (23ai) | `ALTER DEFAULT PRIVILEGES` |
| `CREATE` en un esquema | Solo el propietario (o `CREATE ANY`) | Privilegio `CREATE ON SCHEMA` |
| Revocación de `ADMIN`/`GRANT OPTION` | Sin cascada / en cascada | `CASCADE` explícito |
| Análisis del uso | `DBMS_PRIVILEGE_CAPTURE` | No nativo |

---

## 6. Ejemplos ilustrativos

### 6.1. Cuentas con privilegios `ANY` o administrativos

```sql
SELECT p.grantee, p.privilege, p.admin_option
FROM   dba_sys_privs p
WHERE  (p.privilege LIKE '%ANY%' OR p.privilege IN ('ALTER SYSTEM', 'ALTER DATABASE', 'ALTER USER',
        'GRANT ANY PRIVILEGE', 'GRANT ANY ROLE', 'BECOME USER', 'EXEMPT ACCESS POLICY'))
AND    p.grantee NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
AND    p.grantee NOT IN (SELECT role FROM dba_roles WHERE oracle_maintained = 'Y')
ORDER  BY p.grantee, p.privilege;
```

### 6.2. Privilegios efectivos de un usuario (directos y por roles)

```sql
WITH roles_usuario AS (
  SELECT granted_role FROM dba_role_privs
  START WITH grantee = 'APP_USER' CONNECT BY PRIOR granted_role = grantee
)
SELECT 'SISTEMA' AS tipo, privilege, NULL AS objeto, grantee AS via
FROM   dba_sys_privs WHERE grantee = 'APP_USER' OR grantee IN (SELECT granted_role FROM roles_usuario)
UNION ALL
SELECT 'OBJETO', privilege, owner || '.' || table_name, grantee
FROM   dba_tab_privs WHERE grantee = 'APP_USER' OR grantee IN (SELECT granted_role FROM roles_usuario)
ORDER  BY 1, 3, 2;
```

### 6.3. Lo concedido a `PUBLIC` sobre paquetes sensibles

```sql
SELECT table_name, privilege
FROM   dba_tab_privs
WHERE  grantee = 'PUBLIC'
AND    table_name IN ('UTL_FILE', 'UTL_TCP', 'UTL_SMTP', 'UTL_HTTP', 'UTL_INADDR',
                      'DBMS_LOB', 'DBMS_SQL', 'DBMS_XMLGEN', 'DBMS_JOB', 'DBMS_RANDOM');
```

### 6.4. Cuenta de solo lectura con `READ`

```sql
GRANT READ ON app_owner.clientes TO app_ro;
GRANT READ ON app_owner.pedidos  TO app_ro;
-- Con 23ai, alternativa a nivel de esquema:
-- GRANT READ ANY TABLE ON SCHEMA app_owner TO app_ro;
```

### 6.5. Revocación en cascada de `GRANT OPTION`

```sql
-- APP_OWNER concede a A con GRANT OPTION; A concede a B
GRANT SELECT ON app_owner.pedidos TO a WITH GRANT OPTION;       -- como APP_OWNER
GRANT SELECT ON app_owner.pedidos TO b;                          -- como A
REVOKE SELECT ON app_owner.pedidos FROM a;                       -- como APP_OWNER
-- B pierde también el privilegio (cascada)
```

### 6.6. Análisis de privilegios de una aplicación

```sql
BEGIN
  DBMS_PRIVILEGE_CAPTURE.CREATE_CAPTURE(
    name        => 'CAP_APP_USER',
    type        => DBMS_PRIVILEGE_CAPTURE.G_CONTEXT,
    condition   => q'[SYS_CONTEXT('USERENV', 'SESSION_USER') = 'APP_USER']');
  DBMS_PRIVILEGE_CAPTURE.ENABLE_CAPTURE('CAP_APP_USER');
END;
/
-- ... periodo representativo (semanas, incluido un cierre) ...
BEGIN
  DBMS_PRIVILEGE_CAPTURE.DISABLE_CAPTURE('CAP_APP_USER');
  DBMS_PRIVILEGE_CAPTURE.GENERATE_RESULT('CAP_APP_USER');
END;
/
SELECT rolename, sys_priv, obj_priv, object_owner, object_name
FROM   dba_unused_privs WHERE capture = 'CAP_APP_USER';
```

### 6.7. Directorio y ACL de red mínimos

```sql
CREATE DIRECTORY dir_cargas AS '/u05/cargas/entrada';
GRANT READ ON DIRECTORY dir_cargas TO app_etl;

BEGIN
  DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
    host => 'api.proveedor.example', lower_port => 443, upper_port => 443,
    ace  => xs$ace_type(privilege_list => xs$name_list('http'),
                        principal_name => 'APP_INTEGRACION',
                        principal_type => xs_acl.ptype_db));
END;
/
```

---

## 7. Enfoque profesional DBA

- **Aplicar el mínimo privilegio** desde el diseño: privilegios de objeto (o de esquema) a roles, API PL/SQL, `READ` para lectura.
- **Identificar y eliminar** privilegios `ANY`, administrativos y de escalada en cuentas que no los necesitan.
- **Revisar `PUBLIC`**, los directorios y las ACL de red según las guías de endurecimiento.
- **Usar el análisis de privilegios** para reducir con datos lo concedido.
- **Entender la revocación** (cascada o no) y las dependencias de los objetos antes de revocar.
- **Conocer el modelo de derechos** del definidor y del invocador, `INHERIT PRIVILEGES` y los riesgos de inyección en código privilegiado.
- **Documentar** el modelo de privilegios y generar evidencias periódicas para las auditorías.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `SELECT ANY TABLE` para "facilitar" informes | Acceso a todos los datos | Privilegios de objeto o de esquema |
| `CREATE ANY PROCEDURE` / `EXECUTE ANY PROCEDURE` | Escalada a `DBA` | Solo administradores |
| `CREATE ANY DIRECTORY` | Lectura/escritura de archivos del servidor | Directorios creados por el DBA |
| `EXECUTE` en `UTL_FILE`/`UTL_HTTP` para `PUBLIC` | Exfiltración de datos | Revocar tras analizar |
| Revocar sin analizar dependencias | Objetos inválidos, aplicaciones rotas | `DBA_DEPENDENCIES`, pruebas |
| `WITH GRANT OPTION` repartido | Difusión incontrolada | Restringir |
| Código de definidor con SQL dinámico concatenado | Inyección con privilegios del propietario | Variables de enlace, `DBMS_ASSERT` |
| Análisis de privilegios en un periodo corto | Revocar privilegios de procesos poco frecuentes | Periodos representativos |
| Confiar solo en los privilegios para proteger datos de los DBA | Los DBA pueden leerlo todo | Database Vault si es un requisito |
| `READ` frente a `SELECT` no considerado | Cuentas de lectura que bloquean filas | `READ` |

---

## 9. Resumen conceptual

- Oracle distingue **privilegios de sistema** (sentencias, incluidos los **`ANY`** sobre todos los esquemas) y **privilegios de objeto** (por objeto y, en algunos casos, por columna); 23ai añade los **privilegios de esquema**.
- **`WITH ADMIN OPTION`** (sistema y roles) no revoca en cascada; **`WITH GRANT OPTION`** (objeto) sí.
- **`READ`** permite consultar sin bloquear filas; **`PUBLIC`** concede a todos, y sus privilegios sobre paquetes sensibles deben revisarse.
- El diccionario se protege: `SELECT ANY TABLE` no lo incluye; **`SELECT ANY DICTIONARY`** excluye las tablas más sensibles.
- En PL/SQL, los **derechos del definidor** encapsulan el acceso y los **del invocador** usan los privilegios de quien llama, protegidos por **`INHERIT PRIVILEGES`**.
- Los **directorios** y las **ACL de red** controlan el acceso a archivos y a la red.
- **`DBMS_PRIVILEGE_CAPTURE`** muestra qué privilegios se usan realmente y permite aplicar el **mínimo privilegio** con datos; VPD, Data Redaction y Database Vault complementan el modelo.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Security Guide: Configuring Privilege and Role Authorization](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-privilege-and-role-authorization.html)
- [Oracle Database 19c — Security Guide: Performing Privilege Analysis to Find Privilege Use](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/performing-privilege-analysis-find-privilege-use.html)
- [Oracle Database 19c — Security Guide: Managing Fine-Grained Access in PL/SQL Packages and Types (ACL de red)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-fine-grained-access-in-pl-sql-packages-and-types.html)
- [Oracle Database 19c — SQL Language Reference: GRANT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/GRANT.html) y [REVOKE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/REVOKE.html)
- [Oracle Database 19c — Security Guide: Keeping Your Oracle Database Secure (guía de endurecimiento)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/keeping-your-oracle-database-secure.html)
- [Oracle Database 23ai — Security Guide: Schema Privileges](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
- [CIS Oracle Database Benchmarks](https://www.cisecurity.org/benchmark/oracle_database)

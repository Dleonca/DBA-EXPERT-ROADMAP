# Roles en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los usuarios se estudiaron en [S21D1](S21D1_USUARIOS.md), y la comparación con el modelo de roles de PostgreSQL en [S16D1](S16D1_ROLES.md) (sección 5.3). Este documento estudia los **roles de Oracle**: su naturaleza (conjuntos de privilegios con nombre, distintos de los usuarios); los **roles predefinidos** (`CONNECT`, `RESOURCE`, `DBA`, `SELECT_CATALOG_ROLE`, de Data Pump, de auditoría, de multitenant, `DB_DEVELOPER_ROLE` en 23ai) y sus riesgos; los **roles definidos por el usuario** y su **jerarquía**; los **roles por defecto** y la activación con `SET ROLE`; los roles **protegidos** (por contraseña, **roles de aplicación seguros**, externos y globales); la relación entre roles y **PL/SQL** (procedimientos con derechos del definidor, **control de acceso basado en código**); los **roles comunes y locales** en CDB; y las vistas para analizar qué privilegios llegan a cada usuario. Los privilegios en sí se estudian en [S21D3](S21D3_PRIVILEGIOS.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Conceder privilegios directamente a cada usuario no escala: una aplicación con cientos de tablas y decenas de usuarios produciría miles de concesiones difíciles de mantener y auditar. Los **roles** agrupan privilegios bajo un nombre que se concede a los usuarios (o a otros roles).

En Oracle, a diferencia de PostgreSQL ([S16D1](S16D1_ROLES.md)), **usuarios y roles son objetos distintos**: un rol no puede iniciar sesión ni poseer objetos, y un usuario no puede concederse como si fuera un rol. Los roles tienen además características propias:

- pueden estar **habilitados o deshabilitados** en una sesión;
- pueden **protegerse** para que solo se activen bajo ciertas condiciones (contraseña, un paquete de la aplicación);
- **no se aplican** dentro de los procedimientos PL/SQL con derechos del definidor, lo que sorprende con frecuencia a los desarrolladores.

El diseño de roles es una de las piezas centrales del principio de **mínimo privilegio**.

---

## 2. Fundamentos y conceptos

### 2.1. Qué contiene un rol

| Elemento | Ejemplo |
| --- | --- |
| Privilegios de sistema | `CREATE SESSION`, `CREATE TABLE` |
| Privilegios de objeto | `SELECT ON app_owner.pedidos` |
| Otros roles | `GRANT app_ro TO app_rw` (jerarquía) |

Un rol **no** puede contener: cuotas de tablespace, privilegios administrativos (`SYSDBA`...) ni el privilegio de objeto con `GRANT OPTION` (los privilegios de objeto se conceden a roles sin `WITH GRANT OPTION`).

### 2.2. Roles predefinidos importantes

| Rol | Contenido | Observaciones |
| --- | --- | --- |
| **`CONNECT`** | Solo `CREATE SESSION` (desde 10gR2) | Históricamente incluía más privilegios |
| **`RESOURCE`** | `CREATE TABLE`, `CREATE PROCEDURE`, `CREATE SEQUENCE`, `CREATE TRIGGER`, `CREATE TYPE`... | Desde 12c **ya no** concede `UNLIMITED TABLESPACE` implícitamente |
| **`DBA`** | Casi todos los privilegios de sistema con `ADMIN OPTION` | **No** conceder a aplicaciones; incluso para DBA, valorar roles más acotados |
| `SELECT_CATALOG_ROLE` | Lectura de las vistas del diccionario (`DBA_*`, `V$*`) | Monitoreo |
| `EXECUTE_CATALOG_ROLE` | Ejecución de paquetes del diccionario | — |
| `DATAPUMP_EXP_FULL_DATABASE`, `DATAPUMP_IMP_FULL_DATABASE` | Exportaciones e importaciones completas | Muy poderosos (permiten leer y escribir cualquier dato) |
| **`AUDIT_ADMIN`**, **`AUDIT_VIEWER`** | Configurar la auditoría unificada / consultarla | [S21D5](S21D5_AUDITORIA.md) |
| `PDB_DBA` | Rol concedido al administrador al crear una PDB | Su contenido es reducido por defecto |
| `CDB_DBA` | Administración de la CDB | — |
| `CAPTURE_ADMIN` | Análisis de privilegios | [S21D3](S21D3_PRIVILEGIOS.md) |
| **`DB_DEVELOPER_ROLE`** (23ai) | Privilegios habituales de un desarrollador de aplicaciones, más acotado que `DBA` y más completo que `CONNECT` + `RESOURCE` | Confirmar su contenido en la versión |
| `PUBLIC` | Pseudorrol concedido a **todos** | Lo que se concede a `PUBLIC` lo tiene cualquiera |

`DBA_ROLES.ORACLE_MAINTAINED = 'Y'` identifica los roles de Oracle. Su contenido puede cambiar entre versiones: no conviene depender de ellos para aplicaciones; es mejor crear roles propios con los privilegios exactos.

### 2.3. Roles por defecto y activación

| Concepto | Detalle |
| --- | --- |
| **Roles por defecto** | Se habilitan automáticamente al iniciar sesión; por defecto, **todos** los roles concedidos lo son |
| `ALTER USER u DEFAULT ROLE ALL EXCEPT r` / `DEFAULT ROLE r1, r2` / `DEFAULT ROLE NONE` | Modificar qué se habilita al conectar |
| **`SET ROLE`** | Habilita roles en la sesión actual (y deshabilita los no listados) |
| `SET ROLE ALL EXCEPT r` / `SET ROLE NONE` | Variantes |
| `SESSION_ROLES` | Roles habilitados en la sesión |
| Límite | Máximo de 150 roles habilitados simultáneamente (antiguo `MAX_ENABLED_ROLES`, obsoleto) |

Un rol **no predeterminado** permite conceder privilegios que solo se usan en momentos concretos (por ejemplo, un rol de mantenimiento que el usuario activa explícitamente).

### 2.4. Roles protegidos

| Tipo | Activación | Uso |
| --- | --- | --- |
| **Protegido por contraseña** (`IDENTIFIED BY`) | `SET ROLE r IDENTIFIED BY ...`; no puede ser rol por defecto | Uso limitado: la contraseña suele acabar en el código de la aplicación |
| **Rol de aplicación seguro** (`IDENTIFIED USING esquema.paquete`) | Solo puede habilitarlo el **paquete** indicado (con derechos del invocador), que comprueba condiciones: dirección IP, programa, hora, contexto de aplicación | Privilegios disponibles solo desde la aplicación legítima, no desde herramientas como SQL*Plus |
| **Externo** (`IDENTIFIED EXTERNALLY`) | Concedido por el sistema operativo | Poco habitual |
| **Global** (`IDENTIFIED GLOBALLY`) | Concedido por el directorio (Active Directory con CMU, OUD) según la pertenencia a grupos | Gestión centralizada de permisos |

### 2.5. Roles y PL/SQL

| Situación | Comportamiento |
| --- | --- |
| Procedimiento con **derechos del definidor** (`AUTHID DEFINER`, por defecto) | Se ejecuta con los privilegios **concedidos directamente** al propietario; los **roles no se tienen en cuenta** (están deshabilitados) |
| Procedimiento con **derechos del invocador** (`AUTHID CURRENT_USER`) | Usa los privilegios del invocador, **incluidos sus roles habilitados** |
| Vistas | El propietario necesita privilegios directos sobre las tablas base (no vía roles) para crear la vista; y `WITH GRANT OPTION` para concederla a otros |
| **Control de acceso basado en código** (CBAC, 12c+) | Se conceden **roles a unidades PL/SQL** (`GRANT app_role TO PROCEDURE app_owner.p`): el código obtiene esos privilegios al ejecutarse, sin dárselos al usuario |

Esta regla explica el error clásico: un procedimiento que compila con `ORA-00942: table or view does not exist` aunque el usuario "puede" consultar la tabla en SQL*Plus (porque el privilegio le llega por un rol).

### 2.6. Roles en una CDB

| Tipo | Detalle |
| --- | --- |
| **Rol común** | Creado en la raíz con `CONTAINER = ALL`, prefijo `C##`; existe en todas las PDB |
| **Rol local** | Creado en una PDB; solo existe en ella |
| Concesión común | `GRANT ... TO c##rol CONTAINER = ALL`: el privilegio se aplica en todos los contenedores |
| Concesión local | `CONTAINER = CURRENT`: solo en el contenedor actual (un rol común puede tener privilegios distintos en cada PDB) |
| Vistas | `DBA_ROLE_PRIVS.COMMON`, `INHERITED`; `CDB_ROLE_PRIVS` |

---

## 3. Arquitectura y componentes

### 3.1. Vistas de roles

| Vista | Contenido |
| --- | --- |
| `DBA_ROLES` | Roles: `AUTHENTICATION_TYPE` (`NONE`, `PASSWORD`, `APPLICATION`, `EXTERNAL`, `GLOBAL`), `COMMON`, `ORACLE_MAINTAINED` |
| **`DBA_ROLE_PRIVS`** | Qué roles tiene cada usuario o rol (`GRANTEE`, `GRANTED_ROLE`, `ADMIN_OPTION`, `DEFAULT_ROLE`) |
| `ROLE_SYS_PRIVS` / `DBA_SYS_PRIVS` | Privilegios de sistema de los roles |
| `ROLE_TAB_PRIVS` / `DBA_TAB_PRIVS` | Privilegios de objeto de los roles |
| `ROLE_ROLE_PRIVS` | Roles concedidos a roles |
| `SESSION_ROLES`, `SESSION_PRIVS` | Roles y privilegios efectivos en la sesión actual |
| `DBA_CODE_ROLE_PRIVS` | Roles concedidos a unidades PL/SQL (CBAC) |

### 3.2. `ADMIN OPTION` sobre roles

`GRANT r TO u WITH ADMIN OPTION` permite a `u` conceder y revocar `r` a otros, **modificar** el rol y eliminarlo. Es un privilegio delicado: debe reservarse a los administradores de seguridad. La revocación de un rol con `ADMIN OPTION` **no** se propaga a quienes lo recibieron de ese usuario.

---

## 4. Funcionamiento interno

### 4.1. Cálculo de los privilegios de una sesión

1. Al iniciar sesión, Oracle carga los **privilegios directos** del usuario.
2. Habilita los **roles por defecto** (y, recursivamente, los roles que estos contienen), salvo los protegidos.
3. Añade los privilegios de **`PUBLIC`**.
4. El conjunto se usa para comprobar cada operación (en el análisis y en la ejecución).
5. `SET ROLE` recalcula el conjunto de roles habilitados.
6. Al entrar en una unidad PL/SQL con derechos del definidor, el dominio de privilegios pasa a ser el del propietario sin roles (más los roles concedidos al código con CBAC).

Los cambios en los privilegios de un rol se aplican **inmediatamente** a las sesiones que lo tienen habilitado; la concesión de un rol nuevo a un usuario conectado no lo habilita en sus sesiones existentes hasta un `SET ROLE` o una nueva conexión.

### 4.2. Rol de aplicación seguro: funcionamiento

```sql
CREATE ROLE app_rw_secure IDENTIFIED USING sec_admin.pkg_activar_rol;

CREATE OR REPLACE PACKAGE sec_admin.pkg_activar_rol AUTHID CURRENT_USER AS
  PROCEDURE activar;
END;
/
CREATE OR REPLACE PACKAGE BODY sec_admin.pkg_activar_rol AS
  PROCEDURE activar IS
  BEGIN
    IF SYS_CONTEXT('USERENV', 'IP_ADDRESS') LIKE '10.20.30.%'
       AND SYS_CONTEXT('USERENV', 'MODULE') = 'ERP-APP' THEN
      DBMS_SESSION.SET_ROLE('APP_RW_SECURE');
    END IF;
  END;
END;
/
```

La aplicación llama a `sec_admin.pkg_activar_rol.activar` tras conectarse. Una herramienta que se conecte con las mismas credenciales desde otra máquina no obtiene los privilegios. Las condiciones deben basarse en información difícil de falsificar (`MODULE` la fija el cliente, por lo que es una condición débil por sí sola; la dirección IP o un contexto establecido por un mecanismo de confianza son más robustos).

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de roles

| Práctica | Detalle |
| --- | --- |
| Roles **funcionales** por aplicación | `APP_RO` (lectura), `APP_RW` (lectura y escritura), `APP_EXEC` (ejecución de la API PL/SQL), `APP_ADMIN` |
| Jerarquía | `APP_RW` incluye `APP_RO` |
| Privilegios sobre una **API** en lugar de sobre las tablas | La aplicación ejecuta paquetes del propietario; las tablas no se exponen |
| No usar `DBA`, `RESOURCE` ni `CONNECT` para aplicaciones | Contenido amplio y cambiante |
| Roles administrativos acotados para el personal | Monitoreo (`SELECT_CATALOG_ROLE` + privilegios concretos), operación, seguridad |
| Revisar lo concedido a `PUBLIC` | Cualquier usuario lo tiene |
| Nombres coherentes y documentados | `<APP>_<FUNCIÓN>` |
| Revisiones periódicas de pertenencia | Altas y bajas |

### 5.2. Roles de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Usuarios y roles | Objetos distintos | Todo es rol |
| Activación | Roles por defecto, `SET ROLE` | `INHERIT`/`NOINHERIT`, `SET ROLE` |
| Roles protegidos | Contraseña, aplicación segura, externos, globales | No |
| Roles en código del definidor | No se aplican (salvo CBAC) | `SECURITY DEFINER` usa todos los privilegios del propietario, incluidos los heredados |
| Roles predefinidos | `DBA`, `CONNECT`, `RESOURCE`, `SELECT_CATALOG_ROLE`... | `pg_read_all_data`, `pg_monitor`... |
| Ámbito | Base (o CDB/PDB) | Clúster |

---

## 6. Ejemplos ilustrativos

### 6.1. Roles funcionales de una aplicación

```sql
CREATE ROLE app_ro;
CREATE ROLE app_rw;
CREATE ROLE app_exec;

GRANT SELECT ON app_owner.clientes TO app_ro;
GRANT SELECT ON app_owner.pedidos  TO app_ro;
GRANT app_ro TO app_rw;
GRANT INSERT, UPDATE, DELETE ON app_owner.pedidos TO app_rw;
GRANT EXECUTE ON app_owner.pkg_pedidos TO app_exec;

GRANT app_exec TO app_user;
GRANT app_ro   TO analista_ventas;
```

### 6.2. Qué roles tiene un usuario (recursivamente)

```sql
SELECT LPAD(' ', 2 * (LEVEL - 1)) || granted_role AS rol, admin_option, default_role
FROM   dba_role_privs
START  WITH grantee = 'APP_USER'
CONNECT BY PRIOR granted_role = grantee;
```

```text
ROL                  ADMIN_OPTION DEFAULT_ROLE
-------------------- ------------ ------------
APP_EXEC             NO           YES
APP_RW               NO           YES
  APP_RO             NO           YES
```

### 6.3. Quién tiene el rol `DBA`

```sql
SELECT grantee, admin_option, default_role, common
FROM   dba_role_privs
WHERE  granted_role = 'DBA'
AND    grantee NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y');
```

### 6.4. Rol no predeterminado para mantenimiento

```sql
CREATE ROLE app_mantenimiento;
GRANT ALTER ANY TABLE TO app_mantenimiento;            -- ejemplo de privilegio poderoso
GRANT app_mantenimiento TO jperez;
ALTER USER jperez DEFAULT ROLE ALL EXCEPT app_mantenimiento;

-- Cuando lo necesite:
SET ROLE ALL;              -- o SET ROLE app_mantenimiento, ...
SELECT role FROM session_roles;
```

### 6.5. Roles y procedimientos del definidor

```sql
-- APP_REPORTS tiene SELECT sobre APP_OWNER.PEDIDOS solo a través del rol APP_RO
CREATE OR REPLACE PROCEDURE app_reports.total_pedidos IS
  v NUMBER;
BEGIN
  SELECT COUNT(*) INTO v FROM app_owner.pedidos;     -- PL/SQL: ORA-00942 al compilar
END;
/
-- Solución habitual para un procedimiento de derechos del definidor: concesión directa al propietario
GRANT SELECT ON app_owner.pedidos TO app_reports;
```

Alternativas: declarar el procedimiento `AUTHID CURRENT_USER` (se ejecuta con los privilegios y roles de quien lo invoca), o, en procedimientos de derechos del invocador que deben tener **más** privilegios que su invocador, conceder un rol al código con CBAC (`GRANT app_ro TO PROCEDURE app_reports.total_pedidos`; el propietario debe tener concedido ese rol). Los requisitos concretos de CBAC (quién puede concederlo, cómo afecta a la compilación del SQL estático) conviene revisarlos en la *Security Guide* antes de usarlo.

### 6.6. Rol común en una CDB

```sql
-- En CDB$ROOT
CREATE ROLE c##monitor CONTAINER = ALL;
GRANT CREATE SESSION, SELECT ANY DICTIONARY TO c##monitor CONTAINER = ALL;
GRANT c##monitor TO c##zabbix CONTAINER = ALL;
```

---

## 7. Enfoque profesional DBA

- **Diseñar roles funcionales** por aplicación y por función administrativa, con jerarquías simples y privilegios exactos.
- **Evitar los roles predefinidos amplios** (`DBA`, `RESOURCE`) para aplicaciones y revisar quién los tiene.
- **Controlar `ADMIN OPTION`** y lo concedido a `PUBLIC`.
- **Usar roles no predeterminados** y **roles de aplicación seguros** para privilegios que solo deben activarse en contextos concretos.
- **Explicar y resolver** el comportamiento de los roles en PL/SQL (derechos del definidor, CBAC).
- **Usar roles comunes** para la administración de la CDB y roles locales para las aplicaciones de cada PDB.
- **Revisar periódicamente** las pertenencias y documentar el modelo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `DBA` concedido a cuentas de aplicación | Compromiso total si la aplicación es vulnerable | Roles mínimos |
| `RESOURCE` + `UNLIMITED TABLESPACE` heredado de versiones antiguas | Usuarios que llenan cualquier tablespace | Revocar y usar cuotas |
| Privilegios concedidos a `PUBLIC` | Todos los usuarios los tienen | Revisar `DBA_TAB_PRIVS WHERE grantee = 'PUBLIC'` |
| Roles con contraseña embebida en la aplicación | Contraseña expuesta | Roles de aplicación seguros |
| Condiciones débiles en roles seguros (`MODULE`) | Suplantación trivial | Condiciones robustas |
| Esperar que los roles funcionen en procedimientos del definidor | `ORA-00942`/`ORA-01031` | Concesión directa o derechos del invocador |
| `ADMIN OPTION` repartida | Pérdida de control sobre las concesiones | Solo administradores de seguridad |
| Jerarquías profundas | Difícil saber qué tiene cada usuario | Jerarquías simples y consultas recursivas |
| Roles de Oracle modificados | Comportamiento inesperado tras actualizaciones | No modificar roles predefinidos |
| Más de 150 roles habilitados | Error al conectar | Simplificar |

---

## 9. Resumen conceptual

- Un **rol** agrupa privilegios de sistema, de objeto y otros roles; en Oracle, **roles y usuarios son objetos distintos**.
- Los **roles predefinidos** (`CONNECT`, `RESOURCE`, `DBA`, `SELECT_CATALOG_ROLE`, `DATAPUMP_*`, `AUDIT_ADMIN`/`AUDIT_VIEWER`, `PDB_DBA`, `DB_DEVELOPER_ROLE` en 23ai) deben usarse con cuidado; para aplicaciones se crean **roles propios**.
- Los **roles por defecto** se habilitan al conectar; **`SET ROLE`** habilita los demás; los roles pueden protegerse con **contraseña**, con un **paquete** (roles de aplicación seguros), o asignarse **externa** o **globalmente**.
- Los roles **no se aplican** en el código PL/SQL con **derechos del definidor**; el **control de acceso basado en código** concede roles a unidades de programa.
- En una CDB existen **roles comunes** (`C##`, `CONTAINER = ALL`) y **locales**, con concesiones comunes o locales.
- `DBA_ROLE_PRIVS`, `ROLE_SYS_PRIVS`, `ROLE_TAB_PRIVS`, `SESSION_ROLES` y las consultas recursivas permiten saber qué recibe cada usuario.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Security Guide: Configuring Privilege and Role Authorization](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-privilege-and-role-authorization.html)
- [Oracle Database 19c — Security Guide: Managing Security for Definer's Rights and Invoker's Rights (Code Based Access Control)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-security-for-definers-rights-and-invokers-rights.html)
- [Oracle Database 19c — SQL Language Reference: CREATE ROLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-ROLE.html), [SET ROLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SET-ROLE.html)
- [Oracle Database 19c — Security Guide: Predefined Roles](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database 23ai — Security Guide: DB_DEVELOPER_ROLE](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
- [Oracle Database 19c — Reference: `DBA_ROLES`, `DBA_ROLE_PRIVS`, `ROLE_SYS_PRIVS`, `ROLE_TAB_PRIVS`, `SESSION_ROLES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

# Usuarios en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los usuarios comunes y locales de una CDB se presentaron en [S18D5](S18D5_CDB_PDB.md) (sección 2.3), y la comparación con los usuarios de PostgreSQL en [S16D2](S16D2_USUARIOS.md) (sección 5.3). Este documento estudia los **usuarios de Oracle** desde la administración de la seguridad: la relación **usuario = esquema**; los **tipos de cuenta** (mantenidas por Oracle, administrativas, propietarias de esquemas, de aplicación, personales, cuentas **solo esquema**); los **métodos de autenticación** (contraseña, sistema operativo, autenticación global y usuarios gestionados centralmente, **usuarios *proxy***); los **verificadores de contraseña** y la versión del protocolo; los **privilegios administrativos** (`SYSDBA`, `SYSOPER`, `SYSBACKUP`, `SYSDG`, `SYSKM`, `SYSRAC`) y el **archivo de contraseñas**; los **estados de la cuenta**; la creación, modificación y eliminación de usuarios; los atributos (tablespaces, cuotas, perfil); y la revisión de cuentas (contraseñas por defecto, inactividad). Los roles, privilegios y perfiles se estudian en [S21D2](S21D2_ROLES.md), [S21D3](S21D3_PRIVILEGIOS.md) y [S21D4](S21D4_PROFILES.md); la auditoría, en [S21D5](S21D5_AUDITORIA.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

En Oracle, un **usuario** es a la vez una **identidad** que puede autenticarse y un **esquema**: el espacio de nombres que contiene sus objetos. Esta dualidad es una de las diferencias fundamentales con PostgreSQL, donde roles y esquemas son independientes ([S16D2](S16D2_USUARIOS.md)).

La gestión de usuarios es la base de la seguridad de la base de datos:

- ¿**Quién** puede conectarse y **cómo** se verifica su identidad?
- ¿Qué cuentas **poseen** los objetos de las aplicaciones y quién puede iniciar sesión con ellas?
- ¿Qué cuentas tienen **privilegios administrativos** y cómo se controla su uso?
- ¿Hay cuentas **por defecto**, sin uso o con contraseñas débiles?

Las auditorías de seguridad (internas, regulatorias, *benchmarks* como CIS o STIG) revisan precisamente estos aspectos, y el DBA debe poder responder con datos.

---

## 2. Fundamentos y conceptos

### 2.1. Usuario y esquema

| Aspecto | Detalle |
| --- | --- |
| Correspondencia | Cada usuario tiene **un** esquema con su mismo nombre; no hay esquemas sin usuario |
| Objetos | Los objetos creados por un usuario pertenecen a su esquema; otro usuario accede con `esquema.objeto` (o sinónimos) y los privilegios necesarios |
| Esquema por defecto de la sesión | `ALTER SESSION SET CURRENT_SCHEMA = app` cambia la resolución de nombres, **no** los privilegios |
| Eliminación | `DROP USER app CASCADE` elimina el usuario **y todos sus objetos** |

### 2.2. Tipos de cuenta

| Tipo | Descripción | Buenas prácticas |
| --- | --- | --- |
| **Mantenidas por Oracle** (`ORACLE_MAINTAINED = 'Y'`) | `SYS`, `SYSTEM`, `AUDSYS`, `DBSNMP`, `XDB`, `OUTLN`, `GSMADMIN_INTERNAL`... | No usarlas para aplicaciones; la mayoría están bloqueadas y sin autenticación |
| **Administrativas** | `SYS` (propietario del diccionario), `SYSTEM` | `SYS` solo para tareas que lo exigen; administradores con **cuentas personales** y privilegios administrativos |
| **Propietarias de esquema** | Poseen las tablas y el código de una aplicación (`APP_OWNER`) | **No** se usan para conectarse en el día a día; idealmente, **cuentas solo esquema** |
| **De conexión de aplicación** | Las que usa el servidor de aplicaciones (`APP_USER`) | Solo los privilegios necesarios sobre los objetos del propietario |
| **Personales** | DBA, desarrolladores, analistas | Una por persona; trazabilidad |
| **Técnicas** | Monitoreo, copias, integraciones | Privilegios mínimos; credenciales en almacenes seguros |

### 2.3. Cuentas solo esquema (*schema-only accounts*)

Desde 18c, un usuario puede crearse **sin autenticación**:

```sql
CREATE USER app_owner NO AUTHENTICATION DEFAULT TABLESPACE app_data QUOTA UNLIMITED ON app_data;
```

| Característica | Efecto |
| --- | --- |
| Sin contraseña | No es posible iniciar sesión directamente con la cuenta |
| Administración | Los DBA trabajan en el esquema mediante **autenticación *proxy*** o privilegios sobre él |
| Uso | Propietarios de esquemas de aplicación: elimina el riesgo de credenciales compartidas del propietario |
| Vista | `DBA_USERS.AUTHENTICATION_TYPE = 'NONE'` |

Desde 19c, casi todas las cuentas mantenidas por Oracle son cuentas solo esquema.

### 2.4. Métodos de autenticación

| Método | Funcionamiento | Sentencia |
| --- | --- | --- |
| **Contraseña** | Verificador almacenado en la base (`SYS.USER$`) | `IDENTIFIED BY "..."` |
| **Externa (SO)** | El sistema operativo autentica; el usuario de la base se llama con el prefijo `OS_AUTHENT_PREFIX` (por defecto `OPS$`) | `IDENTIFIED EXTERNALLY` |
| **Global** | Un servicio de directorio o Kerberos/certificados autentica | `IDENTIFIED GLOBALLY AS '...'` |
| **Usuarios gestionados centralmente** (CMU, 18c+) | Integración directa con **Active Directory**: usuarios y grupos de AD asignados a usuarios compartidos y roles globales | `IDENTIFIED GLOBALLY AS 'CN=...'` |
| **Kerberos / certificados (TLS)** | Autenticación fuerte en la red | Configuración de Oracle Net |
| **Proveedores en la nube** (OCI IAM, Microsoft Entra ID) | Tokens del proveedor de identidad (19c en versiones recientes, 23ai) | Confirmar soporte en la versión |
| **Ninguna** | Cuentas solo esquema | `NO AUTHENTICATION` |

### 2.5. Verificadores de contraseña

| Verificador | Algoritmo | Situación |
| --- | --- | --- |
| `10G` | DES, sin distinguir mayúsculas | Obsoleto e inseguro |
| `11G` | SHA-1 | Débil |
| **`12C`** | PBKDF2 con SHA-2 y *salt* | El recomendado |

| Parámetro (`sqlnet.ora` del servidor) | Efecto |
| --- | --- |
| **`SQLNET.ALLOWED_LOGON_VERSION_SERVER`** | Versión mínima del protocolo de autenticación aceptada: **`12a`** solo permite verificadores 12C (y clientes que los soportan); valores bajos (8, 11) mantienen verificadores débiles |
| `DBA_USERS.PASSWORD_VERSIONS` | Verificadores que tiene cada usuario (`11G 12C`, `12C`...) |

Al endurecer `ALLOWED_LOGON_VERSION_SERVER`, los usuarios que solo tienen verificadores antiguos deben **cambiar la contraseña** para generar el de 12C, y los clientes muy antiguos dejan de poder conectarse (`ORA-28040`).

### 2.6. Privilegios administrativos

| Privilegio | Uso | Usuario en la sesión |
| --- | --- | --- |
| **`SYSDBA`** | Control total (arranque, parada, recuperación, creación) | `SYS` |
| `SYSOPER` | Arranque, parada, copias, sin ver datos de usuario | `PUBLIC` |
| **`SYSBACKUP`** (12c+) | Copias y recuperación con RMAN | `SYSBACKUP` |
| **`SYSDG`** (12c+) | Administración de Data Guard | `SYSDG` |
| **`SYSKM`** (12c+) | Gestión de claves TDE | `SYSKM` |
| `SYSRAC` (12.2+) | Operaciones de Clusterware sobre la base | `SYSRAC` |

| Mecanismo de autenticación | Funcionamiento |
| --- | --- |
| **Grupos del SO** | Miembros de `dba`, `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba` se conectan con `/ AS SYSDBA` (y equivalentes) localmente ([S18D1](S18D1_INSTALACION_INSTANCIAS.md)) |
| **Archivo de contraseñas** (`orapw<SID>`) | Usuarios con privilegios administrativos que se conectan por red; `REMOTE_LOGIN_PASSWORDFILE = EXCLUSIVE`; vista `V$PWFILE_USERS`; se gestiona con `orapwd` y con `GRANT SYSDBA TO ...` |

La **separación de funciones** consiste en usar `SYSBACKUP`, `SYSDG` y `SYSKM` en lugar de `SYSDBA` para las personas o herramientas que solo necesitan esas tareas.

### 2.7. Estados de la cuenta (`DBA_USERS.ACCOUNT_STATUS`)

| Estado | Causa |
| --- | --- |
| **`OPEN`** | Normal |
| **`LOCKED`** | Bloqueada por el DBA (`ACCOUNT LOCK`) |
| `LOCKED(TIMED)` | Bloqueada por intentos fallidos (`FAILED_LOGIN_ATTEMPTS`) durante `PASSWORD_LOCK_TIME` |
| **`EXPIRED`** | Contraseña caducada: hay que cambiarla al conectarse |
| `EXPIRED(GRACE)` | En periodo de gracia |
| Combinaciones | `EXPIRED & LOCKED`, `EXPIRED(GRACE) & LOCKED(TIMED)`... |
| `IN ROLLOVER` (21c y 19c con RU recientes) | Periodo de transición con dos contraseñas válidas (*gradual password rollover*) |

---

## 3. Arquitectura y componentes

### 3.1. Atributos de un usuario

| Atributo | Cláusula | Detalle |
| --- | --- | --- |
| Autenticación | `IDENTIFIED BY / EXTERNALLY / GLOBALLY`, `NO AUTHENTICATION` | §2.4 |
| Tablespace por defecto | `DEFAULT TABLESPACE` | Si se omite, el de la base ([S20D1](S20D1_TABLESPACES_ORACLE.md)) |
| Tablespace temporal | `TEMPORARY TABLESPACE` | Tablespace o grupo |
| **Cuotas** | `QUOTA n ON ts` / `QUOTA UNLIMITED ON ts` | Necesarias para crear segmentos |
| **Perfil** | `PROFILE` | Límites de contraseña y recursos ([S21D4](S21D4_PROFILES.md)) |
| Estado | `ACCOUNT LOCK / UNLOCK`, `PASSWORD EXPIRE` | — |
| Roles por defecto | `ALTER USER ... DEFAULT ROLE` | [S21D2](S21D2_ROLES.md) |
| Ámbito (CDB) | `CONTAINER = ALL / CURRENT` | Común o local ([S18D5](S18D5_CDB_PDB.md)) |

### 3.2. Autenticación *proxy*

Un usuario (`JPEREZ`) se conecta **en nombre de** otro (`APP_OWNER`) usando sus propias credenciales:

```sql
ALTER USER app_owner GRANT CONNECT THROUGH jperez;
```

```bash
sqlplus jperez[app_owner]@ERPPDB        # pide la contraseña de JPEREZ
```

| Ventaja | Detalle |
| --- | --- |
| Sin contraseña del propietario | Compatible con cuentas solo esquema |
| Trazabilidad | `SYS_CONTEXT('USERENV', 'PROXY_USER')` = `JPEREZ`; la auditoría registra el usuario *proxy* |
| Restricción de roles | `GRANT CONNECT THROUGH ... WITH ROLE ...` limita los roles disponibles en la sesión *proxy* |
| Aplicaciones | Los servidores de aplicaciones pueden usar *proxy* para propagar la identidad del usuario final |

### 3.3. Vistas

| Vista | Contenido |
| --- | --- |
| **`DBA_USERS`** | `ACCOUNT_STATUS`, `LOCK_DATE`, `EXPIRY_DATE`, `PROFILE`, `AUTHENTICATION_TYPE`, `PASSWORD_VERSIONS`, `ORACLE_MAINTAINED`, `COMMON`, **`LAST_LOGIN`**, `PASSWORD_CHANGE_DATE` (versiones recientes), `DEFAULT_TABLESPACE` |
| `CDB_USERS` | Lo mismo para todos los contenedores |
| **`DBA_USERS_WITH_DEFPWD`** | Usuarios que aún tienen la **contraseña por defecto** conocida |
| `PROXY_USERS` | Relaciones *proxy* |
| `V$PWFILE_USERS` | Usuarios del archivo de contraseñas y sus privilegios administrativos |
| `DBA_TS_QUOTAS` | Cuotas |
| `V$SESSION` | Sesiones: `USERNAME`, `OSUSER`, `MACHINE`, `PROGRAM`, `SERVICE_NAME` |

---

## 4. Funcionamiento interno

### 4.1. Proceso de autenticación por contraseña

1. El cliente se conecta al *listener*, que le pasa al proceso servidor.
2. Cliente y servidor negocian la **versión del protocolo** de autenticación (limitada por `ALLOWED_LOGON_VERSION_SERVER/CLIENT`).
3. El servidor envía un desafío derivado del **verificador** almacenado (con su *salt*); el cliente responde demostrando que conoce la contraseña **sin enviarla** en claro (O5LOGON).
4. El servidor verifica la respuesta, comprueba el estado de la cuenta y los límites del perfil (intentos fallidos, caducidad).
5. Si el usuario tiene `CREATE SESSION` (directamente o por un rol), se crea la sesión; se ejecutan los disparadores `AFTER LOGON`.
6. Se registran los eventos de auditoría configurados (inicio de sesión, fallos) ([S21D5](S21D5_AUDITORIA.md)).

### 4.2. Errores típicos de conexión

| Error | Causa |
| --- | --- |
| `ORA-01017: invalid username/password; logon denied` | Credenciales incorrectas (o mayúsculas/minúsculas, o verificador ausente) |
| `ORA-28000: the account is locked` | Cuenta bloqueada |
| `ORA-28001: the password has expired` | Contraseña caducada |
| `ORA-28002: the password will expire within N days` | Periodo de gracia |
| `ORA-01045: user lacks CREATE SESSION privilege` | Sin privilegio de conexión |
| `ORA-28040: No matching authentication protocol` | Cliente antiguo frente a `ALLOWED_LOGON_VERSION_SERVER` alto |
| `ORA-01031: insufficient privileges` (con `AS SYSDBA`) | Sin el grupo del SO o sin entrada en el archivo de contraseñas |

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Propietarios de esquema como **cuentas solo esquema** | Sin credenciales compartidas de alto privilegio |
| Cuentas de aplicación separadas del propietario, con privilegios mínimos | Limitar el impacto de una aplicación comprometida |
| **Cuentas personales** para DBA (con *proxy* o privilegios administrativos), no `SYS`/`SYSTEM` compartidos | Trazabilidad |
| Revisar `DBA_USERS_WITH_DEFPWD` | Contraseñas por defecto |
| Bloquear cuentas no usadas (`LAST_LOGIN`, `INACTIVE_ACCOUNT_TIME`) | Superficie de ataque |
| Solo verificadores 12C y `ALLOWED_LOGON_VERSION_SERVER = 12a` (tras comprobar los clientes) | Resistencia a ataques de fuerza bruta |
| Separación de funciones con `SYSBACKUP`, `SYSDG`, `SYSKM` | Mínimo privilegio administrativo |
| Credenciales técnicas en *wallets*, no en *scripts* ([S19D1](S19D1_SQLPLUS.md)) | Exposición de contraseñas |
| Autenticación centralizada (CMU, Kerberos) en organizaciones grandes | Altas y bajas gestionadas en un solo lugar |
| Procedimiento de altas, bajas y revisiones periódicas | Cumplimiento |

### 5.2. Usuarios de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Usuario y esquema | Inseparables | Independientes |
| Usuario y rol | Conceptos distintos | Ambos son roles (`LOGIN`) ([S16D1](S16D1_ROLES.md)) |
| Cuentas sin acceso directo | `NO AUTHENTICATION` | Rol sin `LOGIN` |
| Suplantación | Autenticación *proxy* | `SET ROLE`/`SET SESSION AUTHORIZATION` |
| Políticas de contraseña | Perfiles | Extensiones (`passwordcheck`) o externas |
| Autenticación por red | `sqlnet.ora`, *listener* | `pg_hba.conf` ([S16D4](S16D4_PG_HBA_CONF.md)) |
| Administración privilegiada | `SYSDBA` y privilegios separados | Superusuario y roles predefinidos (`pg_*`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Modelo de cuentas de una aplicación

```sql
-- Propietario de los objetos, sin posibilidad de conexión directa
CREATE USER app_owner NO AUTHENTICATION
  DEFAULT TABLESPACE app_data TEMPORARY TABLESPACE temp
  QUOTA UNLIMITED ON app_data QUOTA UNLIMITED ON app_idx;

-- Cuenta de conexión del servidor de aplicaciones
CREATE USER app_user IDENTIFIED BY "<contraseña generada>"
  DEFAULT TABLESPACE app_data QUOTA 0 ON app_data
  PROFILE app_service_profile;
GRANT CREATE SESSION TO app_user;
GRANT app_rw_role TO app_user;                 -- privilegios sobre los objetos de APP_OWNER (S21D2)

-- DBA que despliega cambios en el esquema mediante proxy
ALTER USER app_owner GRANT CONNECT THROUGH jperez;
```

La contraseña se muestra como marcador: en la práctica se genera y se guarda en un almacén de secretos, y no queda en *scripts* ni en el historial.

### 6.2. Inventario de cuentas

```sql
SELECT username, account_status, authentication_type, profile, password_versions,
       TO_CHAR(last_login, 'YYYY-MM-DD') AS ultimo_acceso, created
FROM   dba_users
WHERE  oracle_maintained = 'N'
ORDER  BY last_login NULLS FIRST;
```

### 6.3. Cuentas con contraseña por defecto y verificadores antiguos

```sql
SELECT d.username, u.account_status FROM dba_users_with_defpwd d JOIN dba_users u USING (username);

SELECT username, password_versions FROM dba_users
WHERE  authentication_type = 'PASSWORD'
AND    (password_versions LIKE '%10G%' OR password_versions NOT LIKE '%12C%');
```

### 6.4. Usuarios con privilegios administrativos

```sql
SELECT username, sysdba, sysoper, sysbackup, sysdg, syskm, account_status FROM v$pwfile_users;
GRANT SYSBACKUP TO c##backup_admin CONTAINER = ALL;     -- operador de copias sin SYSDBA
```

### 6.5. Bloquear y caducar

```sql
ALTER USER exempleado ACCOUNT LOCK;
ALTER USER nuevo_analista PASSWORD EXPIRE;      -- deberá cambiarla en el primer acceso
ALTER USER app_user ACCOUNT UNLOCK;
```

### 6.6. Identidad real en una sesión *proxy*

```sql
SELECT SYS_CONTEXT('USERENV', 'SESSION_USER')    AS usuario_sesion,
       SYS_CONTEXT('USERENV', 'PROXY_USER')      AS usuario_proxy,
       SYS_CONTEXT('USERENV', 'AUTHENTICATION_METHOD') AS metodo,
       SYS_CONTEXT('USERENV', 'OS_USER')         AS usuario_so
FROM dual;
```

```text
USUARIO_SESION  USUARIO_PROXY  METODO    USUARIO_SO
--------------- -------------- --------- ----------
APP_OWNER       JPEREZ         PASSWORD  jperez
```

### 6.7. Eliminar un usuario y sus objetos

```sql
-- Comprobar antes qué contiene y quién depende de él
SELECT object_type, COUNT(*) FROM dba_objects WHERE owner = 'APP_OLD' GROUP BY object_type;
SELECT owner, name, type FROM dba_dependencies WHERE referenced_owner = 'APP_OLD' AND owner <> 'APP_OLD';
DROP USER app_old CASCADE;
```

---

## 7. Enfoque profesional DBA

- **Diseñar el modelo de cuentas** de cada aplicación: propietario solo esquema, cuentas de conexión con privilegios mínimos, acceso administrativo por *proxy*.
- **Usar cuentas personales** para las personas y privilegios administrativos separados (`SYSBACKUP`, `SYSDG`, `SYSKM`).
- **Endurecer la autenticación**: verificadores 12C, `ALLOWED_LOGON_VERSION_SERVER` alto, autenticación centralizada donde sea posible.
- **Revisar periódicamente** las cuentas: contraseñas por defecto, inactividad, estados, verificadores, archivo de contraseñas.
- **Gestionar el ciclo de vida** (altas, cambios, bajas) con procedimientos y evidencias.
- **En CDB**, reservar los usuarios comunes a la administración y crear los de aplicación como locales.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aplicación conectada como propietario del esquema | Una inyección SQL puede modificar o borrar la estructura | Cuenta de conexión separada |
| `SYS`/`SYSTEM` compartidos entre DBA | Sin trazabilidad | Cuentas personales |
| Contraseñas por defecto | Acceso trivial | `DBA_USERS_WITH_DEFPWD` |
| Verificadores 10G/11G | Fuerza bruta sobre los *hashes* | Solo 12C |
| Endurecer `ALLOWED_LOGON_VERSION_SERVER` sin inventario de clientes | Aplicaciones que dejan de conectarse | Comprobar antes |
| Autenticación externa con `REMOTE_OS_AUTHENT` (eliminado) | Suplantación desde cualquier máquina | No usar |
| Cuentas de servicio con caducidad de contraseña | Caída de la aplicación | Perfil específico y rotación controlada ([S21D4](S21D4_PROFILES.md)) |
| `DROP USER ... CASCADE` sin revisión | Pérdida de objetos y dependencias rotas | Inventario previo y copia |
| Usuarios con cuota ilimitada en `SYSTEM` | Objetos de aplicación en el diccionario | Cuotas explícitas |
| Archivo de contraseñas no sincronizado en Data Guard | Fallos de transporte del *redo* | Copiarlo tras cambios (o gestión automática en 12.2+) |

---

## 9. Resumen conceptual

- En Oracle, **usuario y esquema** son inseparables: cada usuario es una identidad y el espacio de nombres de sus objetos.
- Existen cuentas **mantenidas por Oracle**, **administrativas**, **propietarias de esquema**, **de aplicación**, **personales** y **técnicas**; desde 18c, las **cuentas solo esquema** (`NO AUTHENTICATION`) permiten propietarios sin credenciales.
- La autenticación puede ser por **contraseña**, **externa**, **global**, **CMU** con Active Directory, Kerberos o certificados; la **autenticación *proxy*** permite trabajar en un esquema con credenciales propias y trazabilidad.
- Los **verificadores 12C** y `SQLNET.ALLOWED_LOGON_VERSION_SERVER` determinan la robustez de las contraseñas almacenadas.
- Los **privilegios administrativos** (`SYSDBA`, `SYSOPER`, `SYSBACKUP`, `SYSDG`, `SYSKM`, `SYSRAC`) se autentican por grupos del SO o por el **archivo de contraseñas**, y permiten la separación de funciones.
- Las cuentas tienen **estados** (`OPEN`, `LOCKED`, `EXPIRED`...) y atributos (tablespaces, **cuotas**, **perfil**, roles por defecto).
- La revisión periódica (`DBA_USERS`, `DBA_USERS_WITH_DEFPWD`, `V$PWFILE_USERS`, `LAST_LOGIN`) es parte esencial de la administración de la seguridad.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Security Guide: Managing Security for Oracle Database Users](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-security-for-oracle-database-users.html)
- [Oracle Database 19c — Security Guide: Configuring Authentication](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-authentication.html)
- [Oracle Database 19c — Security Guide: Integrating Oracle Database with Microsoft Active Directory (CMU)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/integrating_mads_with_oracle_database.html)
- [Oracle Database 19c — SQL Language Reference: CREATE USER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-USER.html) y [ALTER USER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-USER.html)
- [Oracle Database 19c — Administrator's Guide: Creating and Maintaining a Password File](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/getting-started-with-database-administration.html)
- [Oracle Database 19c — Net Services Reference: `SQLNET.ALLOWED_LOGON_VERSION_SERVER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/)
- [Oracle Database 19c — Reference: `DBA_USERS`, `DBA_USERS_WITH_DEFPWD`, `V$PWFILE_USERS`, `PROXY_USERS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

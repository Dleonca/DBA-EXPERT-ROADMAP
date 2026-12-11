# Perfiles (*profiles*) en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** los usuarios y sus estados de cuenta se estudiaron en [S21D1](S21D1_USUARIOS.md). Este documento estudia los **perfiles** de Oracle: su función (conjuntos con nombre de **límites de contraseña** y **límites de recursos** asignados a usuarios); el perfil **`DEFAULT`** y la herencia de valores; los **parámetros de contraseña** (`FAILED_LOGIN_ATTEMPTS`, `PASSWORD_LOCK_TIME`, `PASSWORD_LIFE_TIME`, `PASSWORD_GRACE_TIME`, `PASSWORD_REUSE_TIME`/`MAX`, `PASSWORD_VERIFY_FUNCTION`, `PASSWORD_ROLLOVER_TIME`, `INACTIVE_ACCOUNT_TIME`); las **funciones de verificación** de complejidad; los **parámetros de recursos** (`SESSIONS_PER_USER`, `IDLE_TIME`, `CONNECT_TIME`, CPU, lecturas lógicas, `PRIVATE_SGA`, `COMPOSITE_LIMIT`) y `RESOURCE_LIMIT`; los perfiles predefinidos (`ORA_STIG_PROFILE`); los perfiles en **CDB** y el perfil obligatorio; el diseño de perfiles por **tipo de cuenta** (personas, servicios, administradores); y la relación con **Resource Manager**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un **perfil** es un conjunto de límites con nombre que se asigna a usuarios. Cada usuario tiene exactamente **un** perfil (si no se indica, el perfil `DEFAULT`). Los perfiles controlan dos ámbitos:

| Ámbito | Ejemplos |
| --- | --- |
| **Contraseñas** | Intentos fallidos antes del bloqueo, caducidad, reutilización, complejidad, bloqueo por inactividad |
| **Recursos** | Sesiones simultáneas, tiempo inactivo, tiempo de conexión, CPU y lecturas por sesión o llamada |

Los perfiles son el mecanismo nativo para aplicar las **políticas de contraseñas** de la organización (que suelen exigir las auditorías y los *benchmarks* CIS/STIG) y unos límites básicos de recursos. Un error frecuente es aplicar a las **cuentas de servicio** de las aplicaciones las mismas reglas que a las personas: una contraseña que caduca o una cuenta que se bloquea por intentos fallidos puede detener una aplicación de producción.

---

## 2. Fundamentos y conceptos

### 2.1. El perfil `DEFAULT` y la herencia

| Concepto | Detalle |
| --- | --- |
| Perfil `DEFAULT` | Existe siempre; lo tienen los usuarios sin perfil explícito |
| Valor `DEFAULT` en un parámetro | El perfil toma ese parámetro **del perfil `DEFAULT`** |
| Valor `UNLIMITED` | Sin límite |
| Cambio de perfil | `ALTER USER u PROFILE p`; los límites de contraseña se aplican en la siguiente autenticación o cambio, los de recursos en las sesiones nuevas |
| Eliminación | `DROP PROFILE p CASCADE` asigna `DEFAULT` a sus usuarios |

### 2.2. Parámetros de contraseña

| Parámetro | Significado | Valor por defecto en `DEFAULT` (19c) |
| --- | --- | --- |
| **`FAILED_LOGIN_ATTEMPTS`** | Intentos fallidos consecutivos antes de bloquear la cuenta | 10 |
| **`PASSWORD_LOCK_TIME`** | Días de bloqueo tras superar los intentos (admite fracciones: `1/24` = 1 hora) | 1 |
| **`PASSWORD_LIFE_TIME`** | Días de validez de la contraseña | 180 |
| **`PASSWORD_GRACE_TIME`** | Días de gracia tras la caducidad, con aviso (`ORA-28002`) | 7 |
| `PASSWORD_REUSE_TIME` | Días antes de poder reutilizar una contraseña | `UNLIMITED` |
| `PASSWORD_REUSE_MAX` | Cambios necesarios antes de reutilizar una contraseña | `UNLIMITED` |
| **`PASSWORD_VERIFY_FUNCTION`** | Función PL/SQL que valida la complejidad de las contraseñas nuevas | `NULL` |
| **`PASSWORD_ROLLOVER_TIME`** (21c; 19c desde la RU 19.12) | Días durante los cuales la contraseña **antigua y la nueva** son válidas tras un cambio (*gradual password rollover*) | 0 (desactivado) |
| **`INACTIVE_ACCOUNT_TIME`** (12.2+) | Días sin iniciar sesión tras los cuales la cuenta se **bloquea** | `UNLIMITED` |

Reglas de combinación de `PASSWORD_REUSE_TIME` y `PASSWORD_REUSE_MAX`: si ambos tienen valor, la contraseña solo puede reutilizarse cuando se cumplen **las dos** condiciones; si uno es `UNLIMITED` y el otro tiene valor, la reutilización **nunca** se permite (comportamiento documentado que conviene revisar en la versión usada).

Los valores por defecto pueden cambiar entre versiones; se consultan en `DBA_PROFILES`.

### 2.3. Funciones de verificación de contraseña

| Función (creadas por `utlpwdmg.sql`) | Requisitos (resumen) |
| --- | --- |
| `ORA12C_VERIFY_FUNCTION` | Longitud mínima 8, al menos una letra y un dígito, distinta del nombre de usuario y del de la base, diferencias con la anterior |
| **`ORA12C_STRONG_VERIFY_FUNCTION`** | Longitud mínima 9, mayúsculas, minúsculas, dígitos y caracteres especiales en mayor número |
| `ORA12C_STIG_VERIFY_FUNCTION` (12.2+) | Requisitos de la guía STIG (longitud 15 y combinación de tipos) |
| Función propia | Implementa la política de la organización; recibe usuario, contraseña nueva y antigua; devuelve `TRUE` o lanza un error |

La función se ejecuta como `SYS` en cada `CREATE USER ... IDENTIFIED BY` y `ALTER USER ... IDENTIFIED BY` de usuarios con ese perfil. La contraseña antigua solo se recibe cuando el propio usuario la cambia con `PASSWORD` o `ALTER USER ... REPLACE`.

### 2.4. Parámetros de recursos

| Parámetro | Unidad | Efecto al superarlo |
| --- | --- | --- |
| **`SESSIONS_PER_USER`** | Sesiones simultáneas | Rechaza la nueva conexión (`ORA-02391`) |
| **`IDLE_TIME`** | Minutos de inactividad | La sesión se marca como terminada; el cliente recibe `ORA-02396` en su siguiente llamada |
| `CONNECT_TIME` | Minutos de conexión total | Se revierte la transacción y se termina la sesión (`ORA-02399`) |
| `CPU_PER_SESSION` | Centésimas de segundo | Error y fin de la sesión |
| `CPU_PER_CALL` | Centésimas de segundo por llamada | Error en la llamada (`ORA-02393`) |
| `LOGICAL_READS_PER_SESSION` | Bloques | Error |
| `LOGICAL_READS_PER_CALL` | Bloques por llamada | Error en la llamada |
| `PRIVATE_SGA` | Bytes (servidor compartido) | Error |
| `COMPOSITE_LIMIT` | Unidades de servicio ponderadas (`ALTER RESOURCE COST`) | Error |

| Aspecto | Detalle |
| --- | --- |
| **`RESOURCE_LIMIT`** | Parámetro de inicialización que activa la aplicación de los límites de recursos (por defecto **`TRUE`** desde 12.1.0.2); no afecta a los límites de contraseña, que siempre se aplican |
| Granularidad | Los límites por sesión y por llamada son toscos: no hay degradación gradual, solo error |

### 2.5. Perfiles predefinidos y endurecimiento

| Perfil | Descripción |
| --- | --- |
| `DEFAULT` | Perfil base |
| `ORA_STIG_PROFILE` (12.2+) | Valores alineados con la guía STIG del Departamento de Defensa de EE. UU. (intentos, caducidad, reutilización, inactividad, función de verificación STIG) |
| `ORA_CIS_PROFILE` (versiones recientes) | Alineado con CIS (confirmar disponibilidad en la versión) |

### 2.6. Perfiles en una CDB

| Concepto | Detalle |
| --- | --- |
| Perfiles comunes | Creados en la raíz con `CONTAINER = ALL` y prefijo `C##` |
| Perfiles locales | Creados en una PDB |
| **Perfil obligatorio** (`MANDATORY_USER_PROFILE`, 18c+) | Perfil común con una función de verificación que se aplica a **todos** los usuarios de una PDB (o de todas), además de su perfil: permite imponer requisitos mínimos de contraseña que los administradores de la PDB no pueden relajar |

---

## 3. Arquitectura y componentes

### 3.1. Vistas

| Vista | Contenido |
| --- | --- |
| **`DBA_PROFILES`** | Parámetros de cada perfil (`RESOURCE_NAME`, `RESOURCE_TYPE` = `PASSWORD`/`KERNEL`, `LIMIT`, `COMMON`, `INHERITED`) |
| `DBA_USERS` | `PROFILE`, `ACCOUNT_STATUS`, `LOCK_DATE`, `EXPIRY_DATE`, `LAST_LOGIN` |
| `USER_PASSWORD_LIMITS`, `USER_RESOURCE_LIMITS` | Límites del usuario actual |
| `RESOURCE_COST` | Pesos de `COMPOSITE_LIMIT` |
| `V$SESSION.STATUS = 'SNIPED'` | Sesiones terminadas por `IDLE_TIME` que aún no han recibido el error |

### 3.2. Perfiles frente a Resource Manager

| Aspecto | Límites de recursos del perfil | Resource Manager (`DBMS_RESOURCE_MANAGER`) |
| --- | --- | --- |
| Asignación | Por usuario | Por grupo de consumidores (por usuario, servicio, módulo, programa...) |
| Reparto de CPU | No (solo límite con error) | Proporcional, con prioridades |
| Paralelismo | No | Límites de grado y colas |
| Consultas largas | `CPU_PER_CALL` (error) | Cambio de grupo, cancelación, límites de tiempo de ejecución estimado |
| Sesiones activas | `SESSIONS_PER_USER` (total) | *Active session pool* |
| Inactividad | `IDLE_TIME` | `MAX_IDLE_TIME`, `MAX_IDLE_BLOCKER_TIME` |
| En CDB | Por usuario | Entre PDB y dentro de cada PDB ([S18D5](S18D5_CDB_PDB.md)) |

Para el control de recursos, **Resource Manager** es la herramienta adecuada; de los límites de recursos de los perfiles, los más útiles en la práctica son `SESSIONS_PER_USER` e `IDLE_TIME`.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de una contraseña con perfil

```text
Creación/cambio ──► función de verificación (complejidad, reutilización)
       │
       ▼
   OPEN ──(PASSWORD_LIFE_TIME)──► EXPIRED(GRACE) ──(PASSWORD_GRACE_TIME)──► EXPIRED
     │                                 │ aviso ORA-28002                     │ cambio obligatorio al conectar
     │                                                                        ▼
     ├──(FAILED_LOGIN_ATTEMPTS fallos)──► LOCKED(TIMED) ──(PASSWORD_LOCK_TIME)──► OPEN
     │
     └──(INACTIVE_ACCOUNT_TIME sin conexión)──► LOCKED
```

### 4.2. Rotación gradual de contraseñas

Con `PASSWORD_ROLLOVER_TIME`, al cambiar la contraseña de una cuenta de servicio:

1. Se ejecuta `ALTER USER app_user IDENTIFIED BY "<nueva>"`.
2. Durante el periodo de transición, la cuenta acepta **ambas** contraseñas (estado `IN ROLLOVER`).
3. Los servidores de aplicaciones se actualizan uno a uno sin interrupción.
4. Al terminar el periodo (o con `ALTER USER ... EXPIRE PASSWORD ROLLOVER PERIOD`), solo la nueva es válida.

Resuelve el problema clásico de cambiar la contraseña de una cuenta usada por muchos servidores a la vez.

### 4.3. Bloqueo por intentos fallidos como riesgo de disponibilidad

Una cuenta de servicio con `FAILED_LOGIN_ATTEMPTS = 10`:

- un servidor de aplicaciones mal configurado (contraseña antigua tras una rotación) agota los intentos en segundos;
- la cuenta queda bloqueada y **todos** los servidores de la aplicación dejan de conectarse;
- un atacante también puede provocarlo deliberadamente (**denegación de servicio**).

Por eso las cuentas de servicio suelen tener un perfil con `FAILED_LOGIN_ATTEMPTS` alto o `UNLIMITED` (compensado con contraseñas largas aleatorias, restricciones de red y auditoría de los fallos), mientras que las cuentas personales sí se bloquean.

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de perfiles por tipo de cuenta

| Perfil | Tipo de cuenta | Configuración orientativa |
| --- | --- | --- |
| `PRF_PERSONAS` | Personas (desarrolladores, analistas) | Intentos limitados (5–10), bloqueo temporal, caducidad según política, reutilización restringida, función de verificación fuerte, `INACTIVE_ACCOUNT_TIME` (por ejemplo 90 días), `IDLE_TIME` |
| `PRF_ADMIN` | DBA y administradores | Como personas, con requisitos más estrictos de complejidad |
| `PRF_SERVICIO` | Cuentas de aplicaciones | Sin caducidad automática (rotación controlada con `PASSWORD_ROLLOVER_TIME`), `FAILED_LOGIN_ATTEMPTS` alto o ilimitado, función de verificación, `SESSIONS_PER_USER` acorde con los *pools* |
| `PRF_TECNICAS` | Monitoreo, copias | Similar a servicio |
| `DEFAULT` | — | Endurecido, para que las cuentas nuevas no queden sin política |

Las organizaciones con requisitos regulatorios deben ajustar estos valores a su política escrita: el perfil es la implementación técnica de esa política.

### 5.2. Perfiles de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Políticas de contraseña | Perfiles nativos | `VALID UNTIL`, extensión `passwordcheck`, o autenticación externa (LDAP, Kerberos) ([S16D2](S16D2_USUARIOS.md)) |
| Bloqueo por intentos | `FAILED_LOGIN_ATTEMPTS` | No nativo (módulos externos, `fail2ban`) |
| Sesiones por usuario | `SESSIONS_PER_USER` | `CONNECTION LIMIT` del rol |
| Inactividad de la sesión | `IDLE_TIME` | `idle_session_timeout`, `idle_in_transaction_session_timeout` ([S15D3](S15D3_CONEXIONES.md)) |
| Límites de CPU | Perfiles / Resource Manager | No nativos (SO, `statement_timeout`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Consultar un perfil

```sql
SELECT resource_name, resource_type, limit
FROM   dba_profiles WHERE profile = 'DEFAULT' ORDER BY resource_type, resource_name;
```

```text
RESOURCE_NAME              RESOURCE LIMIT
-------------------------- -------- ----------------
COMPOSITE_LIMIT            KERNEL   UNLIMITED
CONNECT_TIME               KERNEL   UNLIMITED
IDLE_TIME                  KERNEL   UNLIMITED
SESSIONS_PER_USER          KERNEL   UNLIMITED
...
FAILED_LOGIN_ATTEMPTS      PASSWORD 10
INACTIVE_ACCOUNT_TIME      PASSWORD UNLIMITED
PASSWORD_GRACE_TIME        PASSWORD 7
PASSWORD_LIFE_TIME         PASSWORD 180
PASSWORD_LOCK_TIME         PASSWORD 1
PASSWORD_REUSE_MAX         PASSWORD UNLIMITED
PASSWORD_REUSE_TIME        PASSWORD UNLIMITED
PASSWORD_VERIFY_FUNCTION   PASSWORD NULL
```

### 6.2. Perfil para personas

```sql
CREATE PROFILE prf_personas LIMIT
  FAILED_LOGIN_ATTEMPTS     5
  PASSWORD_LOCK_TIME        1/24          -- 1 hora
  PASSWORD_LIFE_TIME        90
  PASSWORD_GRACE_TIME       7
  PASSWORD_REUSE_TIME       365
  PASSWORD_REUSE_MAX        12
  PASSWORD_VERIFY_FUNCTION  ora12c_strong_verify_function
  INACTIVE_ACCOUNT_TIME     90
  IDLE_TIME                 60
  SESSIONS_PER_USER         5;

ALTER USER jperez PROFILE prf_personas;
```

### 6.3. Perfil para cuentas de servicio

```sql
CREATE PROFILE prf_servicio LIMIT
  FAILED_LOGIN_ATTEMPTS     UNLIMITED
  PASSWORD_LIFE_TIME        UNLIMITED
  PASSWORD_ROLLOVER_TIME    3              -- 19.12+ / 21c+
  PASSWORD_REUSE_TIME       365
  PASSWORD_REUSE_MAX        5
  PASSWORD_VERIFY_FUNCTION  ora12c_strong_verify_function
  SESSIONS_PER_USER         400;           -- acorde con la suma de los pools

ALTER USER app_user PROFILE prf_servicio;
```

La ausencia de caducidad automática se compensa con una **rotación planificada** (por ejemplo, anual o tras cambios de personal), contraseñas largas aleatorias en un almacén de secretos y auditoría de los inicios de sesión fallidos ([S21D5](S21D5_AUDITORIA.md)).

### 6.4. Función de verificación propia (esquema)

```sql
CREATE OR REPLACE FUNCTION sys.verifica_politica_org (
  username VARCHAR2, password VARCHAR2, old_password VARCHAR2) RETURN BOOLEAN IS
BEGIN
  IF LENGTH(password) < 14 THEN
    RAISE_APPLICATION_ERROR(-20001, 'La contraseña debe tener al menos 14 caracteres');
  END IF;
  IF NOT ora_complexity_check(password, letter => 1, uppercase => 1, digit => 1, special => 1) THEN
    RETURN FALSE;
  END IF;
  IF UPPER(password) LIKE '%' || UPPER(username) || '%' THEN
    RAISE_APPLICATION_ERROR(-20002, 'La contraseña no puede contener el nombre de usuario');
  END IF;
  RETURN TRUE;
END;
/
ALTER PROFILE prf_personas LIMIT PASSWORD_VERIFY_FUNCTION verifica_politica_org;
```

`ORA_COMPLEXITY_CHECK` es una función auxiliar que crea `utlpwdmg.sql`. Esquema ilustrativo: la política real la define la organización.

### 6.5. Cuentas bloqueadas o a punto de caducar

```sql
SELECT username, account_status, lock_date, expiry_date, profile
FROM   dba_users
WHERE  oracle_maintained = 'N'
AND    (account_status <> 'OPEN' OR expiry_date < SYSDATE + 14)
ORDER  BY expiry_date;
```

### 6.6. Rotación gradual de la contraseña de una cuenta de servicio

```sql
ALTER USER app_user IDENTIFIED BY "<nueva contraseña>";
SELECT username, account_status FROM dba_users WHERE username = 'APP_USER';   -- OPEN & IN ROLLOVER
-- Tras actualizar todos los servidores de aplicaciones:
ALTER USER app_user EXPIRE PASSWORD ROLLOVER PERIOD;
```

### 6.7. Perfil obligatorio en una CDB

```sql
-- En CDB$ROOT
CREATE PROFILE c##prf_minimo LIMIT PASSWORD_VERIFY_FUNCTION ora12c_strong_verify_function CONTAINER = ALL;
ALTER SYSTEM SET mandatory_user_profile = c##prf_minimo SCOPE = BOTH;   -- en la raíz o por PDB
```

---

## 7. Enfoque profesional DBA

- **Traducir la política de contraseñas** de la organización a perfiles concretos y documentados.
- **Diferenciar perfiles** por tipo de cuenta: personas, administradores, servicios, técnicas; endurecer `DEFAULT`.
- **Proteger la disponibilidad** de las cuentas de servicio (sin caducidad ni bloqueo automáticos) compensándolo con rotación controlada, contraseñas fuertes y auditoría.
- **Usar la rotación gradual** (`PASSWORD_ROLLOVER_TIME`) para cambiar contraseñas de servicio sin interrupción.
- **Aplicar funciones de verificación** fuertes y, en CDB, el **perfil obligatorio**.
- **Bloquear cuentas inactivas** con `INACTIVE_ACCOUNT_TIME`.
- **Usar Resource Manager** para el control de recursos, y de los perfiles solo `SESSIONS_PER_USER` e `IDLE_TIME` cuando aporten.
- **Vigilar** cuentas bloqueadas, caducadas y próximas a caducar.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Cuenta de servicio con `PASSWORD_LIFE_TIME` limitado | La aplicación deja de conectarse al caducar | Perfil de servicio y rotación planificada |
| Cuenta de servicio con `FAILED_LOGIN_ATTEMPTS` bajo | Bloqueo por un servidor mal configurado o por un atacante | Valor alto + auditoría |
| `DEFAULT` sin endurecer | Cuentas nuevas sin política | Endurecerlo |
| Sin función de verificación | Contraseñas triviales | Función fuerte |
| `SESSIONS_PER_USER` inferior al tamaño de los *pools* | Errores de conexión en picos | Dimensionar con los *pools* |
| `IDLE_TIME` con *pools* de conexiones | Conexiones del *pool* terminadas | Validación de conexiones en el *pool* o no aplicar a cuentas de servicio |
| Límites de CPU por llamada en procesos de lotes | Procesos que fallan a mitad | Resource Manager |
| `RESOURCE_LIMIT = FALSE` | Límites de recursos sin efecto | Comprobar el parámetro |
| Cambiar el perfil de muchas cuentas a la vez | Caducidades o bloqueos masivos inesperados | Revisar el impacto antes |
| Contraseña cambiada sin rotación gradual | Interrupción en todos los servidores | `PASSWORD_ROLLOVER_TIME` |

---

## 9. Resumen conceptual

- Un **perfil** agrupa **límites de contraseña** y **de recursos**; cada usuario tiene uno (por defecto, **`DEFAULT`**), y el valor `DEFAULT` de un parámetro remite al perfil `DEFAULT`.
- Los **parámetros de contraseña** controlan los intentos fallidos y el bloqueo, la caducidad y la gracia, la reutilización, la **complejidad** (`PASSWORD_VERIFY_FUNCTION`), la **rotación gradual** (`PASSWORD_ROLLOVER_TIME`) y el bloqueo por **inactividad** (`INACTIVE_ACCOUNT_TIME`).
- Las **funciones de verificación** (`ORA12C_STRONG_VERIFY_FUNCTION`, STIG o propias) imponen la política de complejidad.
- Los **parámetros de recursos** (sesiones, inactividad, tiempo de conexión, CPU, lecturas) se aplican con `RESOURCE_LIMIT = TRUE`, pero **Resource Manager** es la herramienta adecuada para el control de recursos.
- En CDB hay perfiles comunes y locales, y un **perfil obligatorio** que impone mínimos en las PDB.
- El diseño debe distinguir **personas** (bloqueos y caducidad) de **cuentas de servicio** (disponibilidad, rotación controlada y auditoría).

---

## Referencias y documentación oficial

- [Oracle Database 19c — Security Guide: Managing Passwords and Profiles (Configuring Password Protection)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-authentication.html)
- [Oracle Database 19c — SQL Language Reference: CREATE PROFILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-PROFILE.html) y [ALTER PROFILE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-PROFILE.html)
- [Oracle Database 19c — Security Guide: Managing Gradual Database Password Rollover for Applications](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle Database 19c — Reference: `RESOURCE_LIMIT`, `MANDATORY_USER_PROFILE`, `DBA_PROFILES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Administrator's Guide: Managing Resources with Oracle Database Resource Manager](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-resources-with-oracle-database-resource-manager.html)

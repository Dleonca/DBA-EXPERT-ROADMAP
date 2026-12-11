# Usuarios en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** sobre el sistema de roles estudiado en [S16D1](S16D1_ROLES.md), este documento trata los **usuarios** (roles con `LOGIN`) desde el punto de vista de su **gestión y su ciclo de vida**: los **tipos de cuentas** (personales, de aplicación, de servicio, administrativas), las **convenciones** de nombres, la **creación** y la configuración por usuario, las **contraseñas** (almacenamiento SCRAM, limitaciones de PostgreSQL en políticas de complejidad, caducidad y bloqueo, módulo `passwordcheck`, autenticación externa como alternativa), la **gestión de credenciales** de las aplicaciones (`.pgpass`, archivo de servicios, gestores de secretos, credenciales dinámicas), los usuarios y los **esquemas** (`search_path`, esquemas por usuario, el esquema `public`), la **baja** de usuarios, la **identificación** de las sesiones y la **revisión periódica** de las cuentas. Los privilegios sobre objetos se estudian en [S16D3](S16D3_GRANT_REVOKE.md), y la autenticación en [S16D4](S16D4_PG_HBA_CONF.md) y [S16D5](S16D5_AUTENTICACION_SSL.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Para PostgreSQL, un **usuario** es simplemente un rol que puede iniciar sesión ([S16D1](S16D1_ROLES.md), sección 2.1). Para una organización, en cambio, cada usuario es una **identidad** con un propósito, un responsable y un ciclo de vida: se crea cuando alguien se incorpora o se despliega una aplicación, cambia de permisos cuando cambian sus funciones, y debe desactivarse cuando ya no se necesita.

La gestión de usuarios plantea problemas que el motor no resuelve por sí solo:

- PostgreSQL **no** tiene políticas integradas de complejidad de contraseñas, historial, bloqueo tras intentos fallidos ni caducidad de cuentas: esas funciones se obtienen de módulos, de la autenticación externa (LDAP, Kerberos) o de procesos de la organización.
- Las **credenciales** de las aplicaciones deben guardarse y rotarse de forma segura, fuera del código fuente.
- Las cuentas **compartidas** (varias personas usando el mismo usuario) destruyen la trazabilidad.
- Las cuentas **huérfanas** (de personas que ya no están o aplicaciones retiradas) son una puerta de entrada.

El DBA define, junto con el área de seguridad, cómo se crean, autentican, revisan y eliminan los usuarios de las bases de datos.

---

## 2. Fundamentos y conceptos

### 2.1. Tipos de cuentas

| Tipo | Uso | Características recomendadas |
| --- | --- | --- |
| **Personal** | Una persona (DBA, analista, desarrollador con acceso a entornos) | Una cuenta por persona; autenticación fuerte (preferiblemente externa: Kerberos, LDAP, certificados, OAuth en la 18); privilegios por pertenencia a roles funcionales |
| **De aplicación** | Un sistema que se conecta para operar (API, ERP, aplicación web) | Una cuenta por aplicación (y por entorno); contraseña larga generada o certificado; gestionada en un almacén de secretos; privilegios mínimos; límite de conexiones |
| **De servicio** | Herramientas de operación: monitoreo, copias, replicación, ETL, gestor de alta disponibilidad | Capacidades mínimas (roles predefinidos, `REPLICATION`); acceso restringido por origen en `pg_hba.conf` |
| **Administrativa privilegiada** | Superusuario (`postgres`) | Solo acceso local (`peer`) o mediante procedimientos controlados; uso excepcional y registrado |
| Compartida | Varias personas con la misma cuenta | **A evitar**: impide la trazabilidad |

### 2.2. Convenciones de nombres

| Elemento | Ejemplo de convención |
| --- | --- |
| Personas | Identificador corporativo (`mgarcia`), igual al del directorio (facilita LDAP/Kerberos y `pg_ident.conf`) |
| Aplicaciones | `app_<sistema>[_<entorno>]` (`app_erp`, `app_portal`) |
| Servicios | `svc_<función>` (`svc_monitoreo`, `svc_backup`, `svc_replicacion`) |
| Roles funcionales y propietarios | `<sistema>_ro`, `<sistema>_rw`, `<sistema>_owner` ([S16D1](S16D1_ROLES.md), sección 5.1) |
| Mayúsculas | Nombres en minúsculas (los identificadores sin comillas se convierten a minúsculas; mezclar exige comillas dobles siempre) |

### 2.3. Configuración por usuario

Además de los atributos y pertenencias, cada usuario puede tener parámetros propios ([S15D1](S15D1_POSTGRESQL_CONF.md), sección 2.5):

| Parámetro por usuario | Uso |
| --- | --- |
| `statement_timeout` | Limitar consultas de usuarios interactivos o de informes |
| `idle_in_transaction_session_timeout` | Evitar sesiones abandonadas de herramientas gráficas |
| `search_path` | Esquemas de la aplicación |
| `work_mem` | Más memoria para procesos por lotes o informes |
| `default_transaction_read_only` | Usuarios que solo deben consultar |
| `log_statement`, `log_min_duration_statement` | Registro específico de ciertos usuarios |
| `CONNECTION LIMIT` | Evitar que una aplicación agote las conexiones |

### 2.4. Contraseñas en PostgreSQL

| Aspecto | Comportamiento |
| --- | --- |
| **Almacenamiento** | Como **verificador SCRAM-SHA-256** (sal, iteraciones y claves derivadas), no en claro ni como hash reversible; `password_encryption = scram-sha-256` (por defecto desde la 14) |
| MD5 | Formato heredado, débil y **obsoleto** desde la 18 ([S15D3](S15D3_CONEXIONES.md), sección 2.7) |
| **Caducidad** | `VALID UNTIL`: la contraseña deja de servir en esa fecha (no se bloquea la cuenta; otros métodos de autenticación siguen funcionando) |
| Complejidad | **No integrada**; el módulo **`passwordcheck`** (contrib) rechaza contraseñas débiles enviadas en claro al servidor (no puede comprobar las que llegan ya cifradas como verificador), y existen extensiones de terceros más completas |
| Historial y reutilización | No integrado |
| **Bloqueo tras intentos fallidos** | No integrado; se obtiene con herramientas externas (por ejemplo, `fail2ban` sobre los registros), extensiones o la autenticación externa |
| Cambio de contraseña | `ALTER ROLE ... PASSWORD` (cuidado con el registro de la sentencia; [S15D4](S15D4_LOGS.md), sección 6.8) o `\password` en `psql`, que envía el verificador ya calculado |

Por estas limitaciones, en organizaciones con requisitos de cumplimiento (complejidad, caducidad, bloqueo, autenticación multifactor), las **cuentas personales** suelen autenticarse contra el **directorio corporativo** (Kerberos/GSSAPI, LDAP) o con certificados, y las contraseñas locales de PostgreSQL quedan solo para cuentas de aplicación y servicio, gestionadas por un almacén de secretos.

### 2.5. Credenciales de las aplicaciones

| Mecanismo | Funcionamiento | Valoración |
| --- | --- | --- |
| Contraseña en el código o en archivos de configuración versionados | — | **Inaceptable** |
| Variables de entorno (`PGPASSWORD`) | La biblioteca cliente la lee del entorno | Visible para otros procesos en algunos sistemas; desaconsejado |
| **Archivo `.pgpass`** | `host:puerto:base:usuario:contraseña` en `~/.pgpass` (permisos `0600`) del usuario del sistema que ejecuta el cliente | Adecuado para scripts y herramientas en servidores controlados |
| **Archivo de servicios** (`pg_service.conf`) | Define conexiones con nombre (`service=erp_prod`) con host, puerto, base, TLS...; combinable con `.pgpass` | Centraliza parámetros de conexión; no debe contener contraseñas si es compartido |
| **Gestor de secretos** (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault...) | La aplicación obtiene la credencial en tiempo de ejecución | Recomendado: rotación, auditoría de accesos |
| **Credenciales dinámicas** | El gestor crea un usuario temporal por aplicación o despliegue, con caducidad, y lo elimina después | Reduce el impacto de una credencial filtrada |
| Certificados de cliente / autenticación integrada en la nube (IAM) | Sin contraseñas estáticas | Recomendado donde sea viable ([S16D5](S16D5_AUTENTICACION_SSL.md)) |

### 2.6. Usuarios y esquemas

En PostgreSQL, usuarios y esquemas son **independientes** (a diferencia de Oracle):

| Aspecto | Detalle |
| --- | --- |
| `search_path` por defecto | `"$user", public`: primero un esquema con el nombre del usuario (si existe), después `public` |
| **Esquema `public`** | Desde la 15, en las bases nuevas, `PUBLIC` ya no puede crear objetos en él (solo `USAGE`) y su propietario es `pg_database_owner` |
| Esquema por usuario | Patrón útil para espacios de trabajo personales: `CREATE SCHEMA ana AUTHORIZATION ana` |
| Esquemas de la aplicación | Propiedad del rol propietario; el `search_path` de los usuarios de la aplicación los incluye explícitamente |
| Riesgo de `search_path` | Si un usuario puede crear objetos en un esquema que aparece **antes** en el `search_path` de otro, puede suplantar funciones u operadores (por eso se restringió `public` en la 15 y se fija `search_path` en las funciones `SECURITY DEFINER`) |

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida de un usuario

```text
 Solicitud ─► Aprobación ─► Alta (rol LOGIN + pertenencias + parámetros + regla en pg_hba.conf)
                                  │
                                  ├─► Uso (autenticación, sesiones, auditoría)
                                  ├─► Cambios de funciones (pertenencias)
                                  ├─► Revisión periódica (¿sigue necesitándolo?)
                                  └─► Baja (NOLOGIN inmediato → reasignación de objetos → DROP ROLE)
```

| Fase | Responsable | Mecanismos |
| --- | --- | --- |
| Alta | DBA (o gestor delegado con `CREATEROLE`, 16+) | `CREATE ROLE ... LOGIN`, `GRANT`, `ALTER ROLE ... SET`, `pg_hba.conf` |
| Autenticación | Configuración del servidor o directorio corporativo | `pg_hba.conf`, LDAP/Kerberos/certificados |
| Cambios | DBA o gestor delegado | `GRANT`/`REVOKE` de pertenencias |
| Revisión | DBA con responsables de negocio y seguridad | Consultas de inventario, último acceso (registros), pertenencias |
| Baja | DBA | `ALTER ROLE ... NOLOGIN`, terminar sesiones, `REASSIGN OWNED`, `DROP OWNED`, `DROP ROLE` |

### 3.2. Automatización

En organizaciones con muchos usuarios y servidores, el alta y la baja se automatizan:

| Enfoque | Descripción |
| --- | --- |
| Gestión de configuración (Ansible, Terraform con el proveedor de PostgreSQL) | Roles, pertenencias y privilegios declarados como código |
| Sincronización con el directorio | Herramientas como `pg-ldap-sync` o `ldap2pg` crean y eliminan roles y pertenencias según los grupos del directorio |
| Gestor de secretos | Rotación automática de contraseñas de aplicación y credenciales dinámicas |
| Procesos de identidad corporativos (IAM) | Solicitud, aprobación y baja integradas con recursos humanos |

### 3.3. Identificación de las sesiones

| Información | Dónde | Uso |
| --- | --- | --- |
| Usuario autenticado | `session_user`, `pg_stat_activity.usename` | Quién está conectado |
| Aplicación | `application_name` (fijado por el cliente) | Qué programa |
| Origen | `client_addr`, `client_hostname` | Desde dónde |
| Usuario final de la aplicación | Variables de sesión (`set_config('app.usuario', ...)`; [S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 2.6) | Trazabilidad cuando muchas personas usan la misma cuenta de aplicación |
| Registro | `log_connections`, prefijo con `%u`, `%a`, `%h` ([S15D4](S15D4_LOGS.md)) | Historial |

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre al crear un usuario y fijar su contraseña

1. `CREATE ROLE ... LOGIN PASSWORD 'texto'`: el servidor recibe la contraseña **en claro** dentro de la sentencia (salvo que el cliente la envíe ya cifrada), calcula el verificador SCRAM con una sal aleatoria y `scram_iterations` iteraciones, y lo guarda en `pg_authid.rolpassword`.
2. El texto de la sentencia puede quedar en el registro del servidor, en `pg_stat_statements` (normalizado, sin el literal) o en el historial del cliente (`~/.psql_history`).
3. Con `\password` (o las funciones equivalentes de los controladores), el **cliente** calcula el verificador y envía `ALTER ROLE ... PASSWORD 'SCRAM-SHA-256$...'`: la contraseña nunca viaja ni se registra en claro (pero entonces `passwordcheck` no puede evaluar su complejidad).

### 4.2. Autenticación SCRAM

1. El cliente envía el nombre de usuario y un valor aleatorio (*nonce*).
2. El servidor responde con la sal, las iteraciones y su propio valor aleatorio.
3. El cliente demuestra que conoce la contraseña calculando una prueba a partir de ella, la sal y los valores aleatorios; la contraseña no se transmite.
4. El servidor verifica la prueba con el verificador guardado y envía su propia prueba, que el cliente verifica: **autenticación mutua** (el cliente sabe que el servidor conoce el verificador).
5. Con TLS, la variante `SCRAM-SHA-256-PLUS` liga la autenticación al canal TLS (*channel binding*), protegiendo frente a intermediarios ([S16D5](S16D5_AUTENTICACION_SSL.md)).

### 4.3. Baja segura de un usuario

| Paso | Acción | Motivo |
| --- | --- | --- |
| 1 | `ALTER ROLE ... NOLOGIN` | Impide nuevas conexiones de inmediato, sin depender de la limpieza de objetos |
| 2 | Terminar sus sesiones (`pg_terminate_backend`) | Las sesiones abiertas no se cortan al quitar `LOGIN` |
| 3 | Eliminar sus reglas específicas en `pg_hba.conf` y sus credenciales en los gestores de secretos | Coherencia |
| 4 | `REASSIGN OWNED BY ... TO ...` y `DROP OWNED BY ...` en **cada** base | Transferir objetos y quitar privilegios |
| 5 | `DROP ROLE` | Eliminación definitiva |
| 6 | Registrar la baja | Auditoría |

Si el usuario se autentica externamente (LDAP, Kerberos), deshabilitarlo en el directorio también impide el acceso, pero el rol en PostgreSQL debe eliminarse igualmente para no dejar cuentas huérfanas.

---

## 5. Conceptos técnicos importantes

### 5.1. Políticas de cuentas: qué aporta cada mecanismo

| Requisito | PostgreSQL nativo | Complemento |
| --- | --- | --- |
| Complejidad de contraseñas | No | `passwordcheck` (contrib), extensiones de terceros, directorio corporativo |
| Caducidad de contraseñas | `VALID UNTIL` | Procesos de rotación; directorio |
| Bloqueo por intentos fallidos | No | Directorio (LDAP/AD), herramientas sobre los registros, extensiones |
| Autenticación multifactor | No directamente | Kerberos/AD, PAM, certificados + contraseña, OAuth (18+) con proveedores de identidad |
| Inactividad (cuentas sin uso) | No registra el último acceso | Registros de conexión analizados periódicamente; extensiones |
| Trazabilidad de personas | Cuentas personales | `application_name`, variables de sesión, pgAudit |

### 5.2. Revisión periódica de cuentas

| Revisión | Pregunta |
| --- | --- |
| Cuentas con `LOGIN` | ¿Cada una tiene un responsable y un propósito vigente? |
| Superusuarios y atributos críticos | ¿Son los mínimos imprescindibles? |
| Pertenencias | ¿Corresponden a las funciones actuales de cada persona? |
| Último uso | ¿Hay cuentas sin conexiones en los últimos N días? (a partir de los registros) |
| Contraseñas | ¿Hay contraseñas MD5? ¿Contraseñas sin caducidad en cuentas personales locales? |
| Cuentas compartidas | ¿Hay usuarios usados por varias personas? |
| Reglas de `pg_hba.conf` | ¿Corresponden a usuarios existentes y a orígenes válidos? |

### 5.3. Usuarios en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Usuario y esquema | Independientes | Un usuario es un esquema |
| Políticas de contraseñas | No integradas (salvo `VALID UNTIL`) | **Perfiles** (`PROFILE`): complejidad (`PASSWORD_VERIFY_FUNCTION`), caducidad, historial, bloqueo (`FAILED_LOGIN_ATTEMPTS`), inactividad (`INACTIVE_ACCOUNT_TIME`) |
| Bloqueo de cuentas | No (`NOLOGIN` manual) | `ACCOUNT LOCK` / `UNLOCK` |
| Cuentas de esquema sin contraseña | Rol `NOLOGIN` | Usuarios *schema-only* (`NO AUTHENTICATION`, 18c+) |
| Autenticación externa | `pg_hba.conf` (LDAP, Kerberos, certificados, OAuth en la 18) | Usuarios `IDENTIFIED EXTERNALLY`/`GLOBALLY`, integración con directorios |

---

## 6. Ejemplos ilustrativos

### 6.1. Alta de distintos tipos de usuarios

```sql
-- Persona (autenticación por Kerberos o LDAP en pg_hba.conf; sin contraseña local)
CREATE ROLE mgarcia LOGIN;
GRANT erp_ro TO mgarcia;
ALTER ROLE mgarcia SET statement_timeout = '15min';
ALTER ROLE mgarcia SET idle_in_transaction_session_timeout = '10min';
COMMENT ON ROLE mgarcia IS 'María García - Analista de Ventas - Ticket ALTA-2291';

-- Aplicación (contraseña generada y guardada en el gestor de secretos)
CREATE ROLE app_portal LOGIN CONNECTION LIMIT 40;
\password app_portal
GRANT erp_rw TO app_portal;
ALTER ROLE app_portal SET search_path = ventas, catalogo;

-- Servicio de monitoreo
CREATE ROLE svc_monitoreo LOGIN CONNECTION LIMIT 5;
GRANT pg_monitor TO svc_monitoreo;
ALTER ROLE svc_monitoreo SET default_transaction_read_only = on;
```

### 6.2. Inventario de usuarios

```sql
SELECT r.rolname,
       r.rolsuper, r.rolreplication, r.rolconnlimit, r.rolvaliduntil,
       left(a.rolpassword, 14)                       AS tipo_password,     -- solo superusuarios (pg_authid)
       array(SELECT g.rolname FROM pg_auth_members m JOIN pg_roles g ON g.oid = m.roleid
             WHERE m.member = r.oid ORDER BY 1)        AS miembro_de,
       shobj_description(r.oid, 'pg_authid')          AS comentario
FROM   pg_roles r
JOIN   pg_authid a ON a.oid = r.oid
WHERE  r.rolcanlogin
ORDER  BY r.rolname;
```

```text
   rolname    | rolsuper | rolconnlimit | tipo_password  |     miembro_de      |        comentario
--------------+----------+--------------+----------------+---------------------+-----------------------------
 app_portal   | f        |           40 | SCRAM-SHA-256$ | {erp_rw}            | Portal web de clientes
 legado_bi    | f        |           -1 | md5a1b2c3d4e5f | {erp_ro}            |                             ← MD5 y sin responsable
 mgarcia      | f        |           -1 |                | {erp_ro}            | María García - Analista ...
 postgres     | t        |           -1 |                | {}                  |
 svc_monitoreo| f        |            5 | SCRAM-SHA-256$ | {pg_monitor}        | Monitoreo
```

Resultado ilustrativo: `legado_bi` tiene contraseña MD5 y ningún responsable documentado.

### 6.3. Archivo de servicios y `.pgpass`

```ini
# ~/.pg_service.conf (o /etc/pg_service.conf)
[erp_prod]
host=db-erp.empresa.local
port=5432
dbname=erp
user=svc_etl
sslmode=verify-full
sslrootcert=/etc/pki/ca-trust/source/anchors/empresa-root.crt
application_name=etl_nocturno
```

```text
# ~/.pgpass (permisos 0600; libpq lo ignora si son más abiertos)
db-erp.empresa.local:5432:erp:svc_etl:Xk7#...generada...
```

```bash
psql "service=erp_prod" -c "SELECT current_user, inet_server_addr();"
```

### 6.4. `passwordcheck`

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,passwordcheck'
passwordcheck.min_password_length = 14      # parámetro disponible en versiones recientes (18)
```

```sql
CREATE ROLE prueba LOGIN PASSWORD 'abc123';
-- ERROR:  password is too short
```

`passwordcheck` solo puede evaluar contraseñas recibidas en claro; las enviadas como verificador (`\password`) no se pueden comprobar. Los parámetros configurables del módulo dependen de la versión.

### 6.5. Caducidad de la contraseña de una cuenta local

```sql
ALTER ROLE contratista_ext LOGIN PASSWORD 'xxxxxxxx' VALID UNTIL '2027-03-31';
SELECT rolname, rolvaliduntil FROM pg_roles WHERE rolvaliduntil < now() + interval '30 days';
```

Tras esa fecha, la autenticación por contraseña de `contratista_ext` falla; la cuenta sigue existiendo y debe darse de baja formalmente.

### 6.6. Baja completa

```sql
ALTER ROLE ex_analista NOLOGIN;
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE usename = 'ex_analista';

-- En cada base donde tenga objetos o privilegios
\c erp
REASSIGN OWNED BY ex_analista TO erp_owner;
DROP OWNED BY ex_analista;
\c dw
REASSIGN OWNED BY ex_analista TO dw_owner;
DROP OWNED BY ex_analista;

DROP ROLE ex_analista;
```

### 6.7. Espacio de trabajo personal sin riesgos en `public`

```sql
CREATE SCHEMA mgarcia AUTHORIZATION mgarcia;     -- "$user" en el search_path lo encuentra primero
REVOKE CREATE ON SCHEMA public FROM PUBLIC;      -- bases anteriores a la 15 (en las nuevas ya está así)
```

### 6.8. Cuentas sin uso reciente (a partir de los registros)

```text
# Con log_connections = on y un prefijo que incluya %u, las líneas "connection authorized: user=..."
# permiten obtener la última conexión de cada usuario (por ejemplo, con pgBadger o en la plataforma de registros)
2026-12-11 08:14:02 UTC [3311] LOG:  connection authorized: user=mgarcia database=erp application_name=psql SSL enabled ...
```

Comparar la lista de usuarios con `LOGIN` con las últimas conexiones registradas (por ejemplo, de los últimos 90 días) identifica las cuentas candidatas a baja.

---

## 7. Enfoque profesional DBA

- **Distinguir los tipos de cuentas** (personales, de aplicación, de servicio, administrativas) y aplicar a cada uno su modelo de autenticación y privilegios; eliminar las cuentas compartidas.
- **Definir convenciones** de nombres y documentar cada cuenta (responsable, propósito, solicitud).
- **Compensar las limitaciones** de PostgreSQL en políticas de contraseñas con autenticación externa para personas, `passwordcheck` o extensiones, y procesos de rotación.
- **Proteger las credenciales** de las aplicaciones con gestores de secretos, `.pgpass` con permisos estrictos y, donde sea posible, certificados o credenciales dinámicas.
- **Cambiar contraseñas sin exponerlas** (`\password`) y migrar las MD5 a SCRAM.
- **Gestionar los esquemas** de usuarios y el `search_path` sin dejar vías de suplantación.
- **Ejecutar bajas completas y rápidas** (`NOLOGIN` inmediato, terminación de sesiones, reasignación y eliminación en todas las bases).
- **Revisar periódicamente** las cuentas, sus privilegios y su último uso, y automatizar altas y bajas integradas con el directorio y los procesos de identidad.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Cuentas compartidas entre personas | Sin trazabilidad | Cuentas personales |
| Contraseñas en código o repositorios | Filtración | Gestores de secretos |
| `PGPASSWORD` en scripts | Exposición en el entorno de procesos | `.pgpass` o archivo de servicios |
| `.pgpass` con permisos abiertos | libpq lo ignora; o exposición | `0600` |
| `ALTER ROLE ... PASSWORD 'texto'` con registro de DDL | Contraseña en los registros y el historial | `\password` |
| Contraseñas MD5 | Autenticación débil; obsoleta en la 18 | Migrar a SCRAM |
| Confiar en `VALID UNTIL` como desactivación de cuentas | Otros métodos siguen funcionando | Bajas formales |
| Sin bloqueo por intentos fallidos | Fuerza bruta | Autenticación externa, filtrado de red, herramientas sobre registros |
| Bajas que solo quitan `LOGIN` | Cuentas huérfanas con objetos y privilegios | Procedimiento completo |
| Usuarios que crean objetos en `public` (bases anteriores a la 15) | Suplantación vía `search_path` | Revocar `CREATE` en `public` |
| Mayúsculas en nombres de usuario | Comillas obligatorias, errores | Minúsculas |
| Superusuario usado para el trabajo diario | Riesgo y falta de trazabilidad | Cuentas personales con roles predefinidos |

---

## 9. Resumen conceptual

- Un **usuario** es un rol con `LOGIN`; la organización distingue cuentas **personales**, de **aplicación**, de **servicio** y **administrativas**, y evita las **compartidas**.
- Cada usuario puede tener **parámetros propios** (tiempos máximos, `search_path`, memoria, solo lectura) y **límite de conexiones**.
- Las contraseñas se guardan como **verificadores SCRAM-SHA-256**; PostgreSQL solo ofrece **`VALID UNTIL`** (caducidad de la contraseña): complejidad (`passwordcheck`), historial, bloqueo y multifactor se obtienen de módulos, extensiones o de la **autenticación externa** (Kerberos, LDAP, certificados, OAuth en la 18).
- Las **credenciales de las aplicaciones** se gestionan con **gestores de secretos**, `.pgpass` (`0600`), archivos de servicios o credenciales dinámicas, nunca en el código; las contraseñas se cambian con `\password` para no exponerlas.
- Usuarios y **esquemas** son independientes; el `search_path` (`"$user", public`) y la restricción de `CREATE` en `public` (por defecto desde la 15) evitan suplantaciones.
- La **baja** es un procedimiento: `NOLOGIN`, terminar sesiones, limpiar `pg_hba.conf` y secretos, `REASSIGN OWNED` y `DROP OWNED` en cada base, `DROP ROLE`.
- Las cuentas se **revisan periódicamente** (responsable, privilegios, último uso, tipo de contraseña) y su ciclo de vida se **automatiza** e integra con el directorio corporativo.

---

## Referencias y documentación oficial

- [PostgreSQL — Database Roles y Role Attributes (`LOGIN`, `PASSWORD`, `VALID UNTIL`, `CONNECTION LIMIT`)](https://www.postgresql.org/docs/current/role-attributes.html)
- [PostgreSQL — CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html)
- [PostgreSQL — Password Authentication (SCRAM, MD5)](https://www.postgresql.org/docs/current/auth-password.html)
- [PostgreSQL — passwordcheck](https://www.postgresql.org/docs/current/passwordcheck.html)
- [PostgreSQL — The Password File (`.pgpass`)](https://www.postgresql.org/docs/current/libpq-pgpass.html)
- [PostgreSQL — The Connection Service File (`pg_service.conf`)](https://www.postgresql.org/docs/current/libpq-pgservice.html)
- [PostgreSQL — Schemas: The Public Schema y Usage Patterns](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [PostgreSQL — psql: `\password`](https://www.postgresql.org/docs/current/app-psql.html)
- [PostgreSQL — Dropping Roles](https://www.postgresql.org/docs/current/role-removal.html)
- [HashiCorp Vault — PostgreSQL Database Secrets Engine (credenciales dinámicas)](https://developer.hashicorp.com/vault/docs/secrets/databases/postgresql)
- [ldap2pg — Sincronización de roles con LDAP](https://ldap2pg.readthedocs.io/)
- [Oracle Database 19c — Security Guide: Managing Passwords and Profiles (para la comparación)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)

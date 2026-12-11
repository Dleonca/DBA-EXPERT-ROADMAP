# `pg_hba.conf` en profundidad

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** la estructura básica de `pg_hba.conf` (campos, métodos principales, evaluación en orden, regla de rechazo final, validación con `pg_hba_file_rules`) se presentó en [S15D3](S15D3_CONEXIONES.md), sección 2.6. Este documento profundiza en el **control de acceso basado en el origen**: todas las **formas de expresar** bases, usuarios y direcciones (listas, `+grupo`, `@archivo`, `sameuser`, `samerole`, `replication`, expresiones regulares (16+), CIDR, nombres de host, `samehost`, `samenet`), los **métodos de autenticación** con sus **opciones** (SCRAM, `peer`/`ident` con mapas, `cert`, `gss`/`sspi` con Kerberos, `ldap` en modo enlace simple y búsqueda+enlace, `radius`, `pam`, `oauth` en la 18), las **correspondencias de nombres** de `pg_ident.conf` (incluidas expresiones regulares y sustituciones), las **inclusiones** (16+), la interacción con **poolers** (autenticación en PgBouncer), el **diseño por entornos**, el **ciclo de cambios** y el **diagnóstico** de fallos de autenticación. La autenticación mediante certificados TLS se desarrolla en [S16D5](S16D5_AUTENTICACION_SSL.md); los roles y usuarios en [S16D1](S16D1_ROLES.md) y [S16D2](S16D2_USUARIOS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

`pg_hba.conf` (*host-based authentication*) es la **puerta de entrada** de un clúster: para cada intento de conexión decide si se rechaza o qué método de autenticación se exige, en función de **cómo** llega la conexión (*socket* local o TCP, con o sin cifrado), **a qué base** quiere acceder, **con qué rol** y **desde dónde**.

Es una pieza de seguridad crítica por varias razones:

- Una regla demasiado amplia (`host all all 0.0.0.0/0 trust`) anula todo el resto de la seguridad.
- El **orden** de las reglas determina el resultado: una regla general colocada antes que una específica cambia el método de autenticación de forma inadvertida.
- Integra la base de datos con la **infraestructura de identidad** de la organización (directorio, Kerberos, certificados, proveedores de identidad), que es donde se aplican las políticas de contraseñas, bloqueo y multifactor que PostgreSQL no tiene ([S16D2](S16D2_USUARIOS.md), sección 5.1).
- Un error en el archivo puede **bloquear** el acceso de las aplicaciones (o del propio DBA).

Diseñar, mantener y diagnosticar `pg_hba.conf` con precisión es una competencia esencial del DBA de PostgreSQL.

---

## 2. Fundamentos y conceptos

### 2.1. Formato de una regla

```text
TIPO  BASE  USUARIO  [DIRECCIÓN]  MÉTODO  [opción=valor ...]
```

| Tipo | Coincide con |
| --- | --- |
| `local` | Conexiones por *socket* Unix |
| `host` | Conexiones TCP/IP, con o sin TLS (y con o sin cifrado GSSAPI) |
| `hostssl` | Conexiones TCP **con TLS** |
| `hostnossl` | Conexiones TCP **sin TLS** |
| `hostgssenc` | Conexiones TCP con **cifrado GSSAPI** |
| `hostnogssenc` | Conexiones TCP sin cifrado GSSAPI |

### 2.2. El campo de base de datos

| Valor | Coincide con |
| --- | --- |
| `nombre` | Esa base |
| `a,b,c` | Cualquiera de la lista |
| `all` | Todas las bases |
| `sameuser` | La base con el mismo nombre que el usuario |
| `samerole` | Bases con el nombre de un rol del que el usuario es miembro |
| **`replication`** | Conexiones de **replicación física** (`pg_basebackup`, réplicas); **no** coincide con `all` |
| `@archivo` | Nombres listados en un archivo (relativo al directorio de `pg_hba.conf`) |
| `/expresión` (16+) | Bases cuyo nombre coincide con la expresión regular |

Las conexiones de **replicación lógica** se tratan como conexiones normales a la base indicada.

### 2.3. El campo de usuario

| Valor | Coincide con |
| --- | --- |
| `rol` | Ese rol |
| `a,b` | Cualquiera de la lista |
| `all` | Todos |
| **`+grupo`** | Cualquier rol **miembro** (directo o indirecto) de `grupo` |
| `@archivo` | Roles listados en un archivo |
| `/expresión` (16+) | Roles cuyo nombre coincide con la expresión regular |

`+grupo` permite que las reglas sigan siendo válidas al añadir o quitar personas: basta cambiar la pertenencia al rol ([S16D1](S16D1_ROLES.md)).

### 2.4. El campo de dirección

| Forma | Ejemplo | Observaciones |
| --- | --- | --- |
| CIDR IPv4 | `10.0.4.0/24`, `10.0.9.5/32` | La forma recomendada |
| CIDR IPv6 | `fd00:10::/64`, `::1/128` | Las conexiones IPv6 no coinciden con reglas IPv4 |
| Dirección + máscara | `10.0.4.0  255.255.255.0` | Forma alternativa en dos columnas |
| `0.0.0.0/0`, `::/0` | Cualquier dirección | Solo en reglas `reject` o muy controladas |
| `samehost` | Cualquier dirección IP del propio servidor | — |
| `samenet` | Cualquier dirección de las subredes a las que está conectado el servidor | Puede ser más amplia de lo esperado |
| **Nombre de host** | `app01.empresa.local`, `.empresa.local` (sufijo) | PostgreSQL hace una resolución **inversa** de la IP del cliente y comprueba que el nombre resultante coincide **y** que resuelve de vuelta a esa IP; depende del DNS y añade latencia ([S10D2](S10D2_DNS.md)) |

### 2.5. Métodos de autenticación y sus opciones

| Método | Opciones principales | Comentario |
| --- | --- | --- |
| **`scram-sha-256`** | — | Contraseña con desafío-respuesta; con TLS, *channel binding* posible ([S16D5](S16D5_AUTENTICACION_SSL.md)) |
| `md5` | — | Heredado y obsoleto (18) |
| `password` | — | Contraseña en claro: solo sobre TLS y casi nunca |
| **`peer`** | `map` | Solo `local`: el usuario del SO (obtenido del kernel) debe coincidir con el rol o con el mapa |
| `ident` | `map` | TCP: consulta un servidor *ident* en el cliente (poco fiable; en desuso) |
| **`cert`** | `map`, `clientname=CN\|DN` | Certificado de cliente TLS como única credencial (solo `hostssl`) |
| **`gss`** | `include_realm`, `krb_realm`, `map` | Kerberos (GSSAPI); integración con Active Directory/MIT Kerberos |
| `sspi` | `include_realm`, `krb_realm`, `map`, `compat_realm`, `upn_username` | Kerberos en servidores Windows |
| **`ldap`** | `ldapserver`, `ldapport`, `ldapscheme`, `ldaptls`, **modo enlace simple**: `ldapprefix`, `ldapsuffix`; **modo búsqueda+enlace**: `ldapbasedn`, `ldapbinddn`, `ldapbindpasswd`, `ldapsearchattribute`, `ldapsearchfilter`, `ldapurl` | Valida la contraseña contra el directorio |
| `radius` | `radiusservers`, `radiussecrets`, `radiusports`, `radiusidentifiers` | Servidores RADIUS (a veces para segundo factor) |
| `pam` | `pamservice`, `pam_use_hostname` | Módulos PAM del SO |
| `bsd` | — | Autenticación BSD (OpenBSD) |
| **`oauth`** (18+) | `issuer`, `scope`, `validator`, `map`, `delegate_ident_mapping` | Tokens OAuth 2.0 / OpenID Connect de un proveedor de identidad, validados por un módulo validador configurado en el servidor (`oauth_validator_libraries`) |
| `trust` | — | Sin autenticación |
| **`reject`** | — | Rechazo |

Además, cualquier regla puede llevar **`clientcert=verify-ca`** o **`clientcert=verify-full`** (en reglas `hostssl`) para exigir un certificado de cliente **además** del método indicado ([S16D5](S16D5_AUTENTICACION_SSL.md)).

### 2.6. Correspondencias de nombres: `pg_ident.conf`

Con los métodos que obtienen una identidad **externa** (`peer`, `ident`, `cert`, `gss`, `sspi`, `oauth`), la opción `map=nombre` permite relacionar esa identidad con uno o varios roles mediante `pg_ident.conf`:

```text
# MAPA        IDENTIDAD_EXTERNA        ROL_POSTGRESQL
admins        mgarcia                  mgarcia
admins        mgarcia                  postgres           ← mgarcia puede entrar también como postgres
kerberos      /^(.*)@EMPRESA\.LOCAL$   \1                 ← expresión regular: usuario@REINO → usuario
certs         "CN=app-portal,O=Empresa" app_portal
```

| Característica | Detalle |
| --- | --- |
| Una línea por correspondencia permitida | Una identidad externa puede corresponder a varios roles y viceversa |
| **Expresiones regulares** | Si la identidad externa empieza por `/`, es una expresión regular; `\1` en el rol sustituye el primer grupo capturado |
| Roles por grupo y `all` (16+) | El campo de rol admite `+grupo` y `all` en versiones recientes |
| Validación | `pg_ident_file_mappings` (16+) |
| Sin mapa | La identidad externa debe coincidir **exactamente** con el nombre del rol |

### 2.7. Inclusiones (16+)

| Directiva | Efecto |
| --- | --- |
| `include archivo` | Incluye otro archivo de reglas |
| `include_if_exists archivo` | Igual, sin error si no existe |
| `include_dir directorio` | Incluye los archivos `.conf` en orden alfabético |

Las reglas incluidas se insertan en la posición de la directiva: el **orden** global sigue siendo determinante. `pg_hba_file_rules` muestra el archivo y la línea de origen de cada regla.

---

## 3. Arquitectura y componentes

### 3.1. Carga y aplicación

| Aspecto | Detalle |
| --- | --- |
| Lectura | Al arrancar y en cada **recarga** (`SIGHUP`, `pg_reload_conf()`) |
| Errores | Si el archivo tiene errores al recargar, se **mantiene la versión anterior** y se registra el error; al **arrancar**, un archivo inválido impide el inicio |
| Ámbito | Solo afecta a las conexiones **nuevas** |
| Ubicación | `hba_file` (por defecto en el directorio de datos; en Debian, en `/etc/postgresql/...`) |
| Validación | `pg_hba_file_rules` muestra cómo se interpreta cada línea **del archivo actual en disco**, con la columna `error` |

### 3.2. Información que usa la evaluación

| Dato | Origen |
| --- | --- |
| Tipo de conexión | *Socket* Unix o TCP; si se negoció TLS o cifrado GSSAPI |
| Base solicitada | Mensaje de inicio (o `replication` para replicación física) |
| Rol solicitado | Mensaje de inicio |
| Dirección del cliente | Socket TCP (ojo con los **proxies**: la base ve la dirección del pooler o del balanceador, no la del cliente final) |

### 3.3. Poolers y autenticación

Con un pooler intermedio (PgBouncer), hay **dos autenticaciones**:

| Tramo | Configuración |
| --- | --- |
| Cliente → PgBouncer | `auth_type` de PgBouncer (`scram-sha-256`, `cert`, `hba` con su propio archivo de reglas); las credenciales se obtienen de `auth_file` o consultando la base con **`auth_query`** mediante un usuario de servicio (`auth_user`) |
| PgBouncer → PostgreSQL | Regla de `pg_hba.conf` para la dirección del pooler (a menudo `127.0.0.1` o la IP del servidor del pooler), con el rol del cliente o un rol de servicio |

Consecuencia: en `pg_hba.conf`, las conexiones llegan **desde el pooler**; el control por dirección del cliente final debe hacerse en el pooler (o en el cortafuegos). Con SCRAM, PgBouncer necesita el verificador (o la contraseña) para autenticarse en nombre del cliente frente al servidor.

---

## 4. Funcionamiento interno

### 4.1. Evaluación paso a paso

1. Llega una conexión; se determina su tipo (y, si aplica, se completa el saludo TLS o GSSAPI).
2. Se recorren las reglas **en orden**:
   - ¿El tipo coincide? (`local`, `host*` según cifrado)
   - ¿La base coincide? (incluido `replication`, listas, `+`, `@`, expresiones regulares)
   - ¿El usuario coincide? (incluida la pertenencia `+grupo`)
   - ¿La dirección coincide? (CIDR, `samehost`, `samenet`, nombre de host con doble resolución)
3. La **primera** regla que coincide en todo determina el método; las siguientes **no se consideran**, aunque la autenticación falle.
4. Si ninguna coincide: `no pg_hba.conf entry for host ...`.
5. Se ejecuta el método; si hay `map`, se comprueba la correspondencia en `pg_ident.conf`; si hay `clientcert`, se verifica el certificado.
6. Si la autenticación tiene éxito, se continúa con las comprobaciones de `CONNECT`, `LOGIN` y límites de conexión ([S15D3](S15D3_CONEXIONES.md), sección 3.1).

### 4.2. Autenticación LDAP en sus dos modos

| Modo | Funcionamiento | Cuándo |
| --- | --- | --- |
| **Enlace simple** (*simple bind*) | El servidor construye el nombre distinguido como `ldapprefix + usuario + ldapsuffix` (por ejemplo, `uid=ana,ou=personas,dc=empresa,dc=local`) e intenta un enlace con la contraseña proporcionada | Directorios con DN predecibles |
| **Búsqueda + enlace** (*search+bind*) | El servidor se enlaza con una cuenta de servicio (`ldapbinddn`/`ldapbindpasswd`), **busca** el DN del usuario (`ldapsearchattribute`, por ejemplo `sAMAccountName` en Active Directory, o `ldapsearchfilter`), y después se enlaza con ese DN y la contraseña del usuario | Active Directory y directorios con estructura variable |

Consideraciones: el **rol debe existir** en PostgreSQL (LDAP solo valida la contraseña; no crea roles ni pertenencias); la contraseña del usuario viaja del cliente a PostgreSQL y de PostgreSQL al directorio, por lo que ambos tramos deben ir **cifrados** (`hostssl` y `ldapscheme=ldaps` o `ldaptls=1`); y la disponibilidad del directorio condiciona los inicios de sesión.

### 4.3. Kerberos (GSSAPI)

1. El cliente obtiene un tique de Kerberos (inicio de sesión en el dominio o `kinit`).
2. Al conectarse, presenta un tique de servicio para `postgres/servidor.dominio@REINO`.
3. El servidor lo valida con su **keytab** (`krb_server_keyfile`).
4. La identidad (`usuario@REINO`) se relaciona con un rol: con `include_realm=1` (por defecto) y un mapa que elimine o valide el reino, o con `include_realm=0` (desaconsejado en entornos con varios reinos).

Ventajas: sin contraseñas que viajen, inicio de sesión único, políticas del dominio (bloqueo, caducidad, multifactor en el inicio de sesión del dominio). Requiere DNS y relojes sincronizados ([S10D2](S10D2_DNS.md)).

### 4.4. `peer` y la administración local

`peer` obtiene del kernel el usuario del sistema operativo del otro extremo del *socket* Unix: no puede falsificarse desde el cliente. Es el método idóneo para el acceso administrativo **local** (`postgres` en el servidor, scripts de operación ejecutados por cuentas del sistema), combinado con mapas para que los administradores, con sus cuentas personales del SO, puedan entrar como su rol personal o, si se permite explícitamente, como `postgres`.

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de `pg_hba.conf` por bloques

| Bloque (en este orden) | Contenido |
| --- | --- |
| 1. Administración local | `local` con `peer` (y mapas) para `postgres` y DBA |
| 2. Rechazos explícitos prioritarios | Bloquear combinaciones que nunca deben permitirse (por ejemplo, `postgres` por red) |
| 3. Replicación | `hostssl replication` desde las réplicas concretas, con certificados o SCRAM |
| 4. Poolers | Conexiones desde las direcciones de los poolers |
| 5. Aplicaciones | `hostssl` por base, rol (o grupo) y red de cada aplicación |
| 6. Personas | `hostssl` con Kerberos, LDAP o certificados desde las redes de administración |
| 7. Servicios | Monitoreo, copias, ETL desde sus servidores |
| 8. Rechazo final | `host all all 0.0.0.0/0 reject` y `::/0 reject` |

### 5.2. Diferencias por entorno

| Entorno | Características |
| --- | --- |
| Desarrollo local | Puede usar `peer` o SCRAM local; nunca `trust` en equipos compartidos |
| Pruebas / preproducción | Igual que producción en estructura (para detectar problemas antes), con sus propias redes y credenciales |
| **Producción** | TLS obligatorio, métodos fuertes, reglas mínimas, rechazos explícitos, cambios controlados |

Mantener la **misma estructura** del archivo en todos los entornos, cambiando solo direcciones y credenciales, evita sorpresas al promover cambios.

### 5.3. Ciclo de cambios

| Paso | Acción |
| --- | --- |
| 1 | Modificar el archivo en el repositorio de configuración (revisión por pares) |
| 2 | Desplegarlo en el servidor |
| 3 | **Validar** con `pg_hba_file_rules` (y `pg_ident_file_mappings`): ningún `error` |
| 4 | Recargar |
| 5 | Probar la conexión afectada (y que una conexión no autorizada sigue rechazada) |
| 6 | Mantener una sesión administrativa abierta durante el cambio por si hay que revertir |

### 5.4. Diagnóstico de fallos de autenticación

| Mensaje en el cliente / registro | Significado | Comprobar |
| --- | --- | --- |
| `no pg_hba.conf entry for host "X", user "U", database "D", SSL off` | Ninguna regla coincide (el detalle indica si había cifrado) | Tipo (`hostssl` frente a `host`), base, usuario, dirección real vista por el servidor (¿pooler? ¿NAT? ¿IPv6?) |
| `pg_hba.conf rejects connection for ...` | Coincide una regla `reject` | Orden de las reglas |
| `password authentication failed for user "U"` | Regla con contraseña; contraseña incorrecta, rol inexistente, verificador MD5 con método SCRAM, o contraseña caducada (`VALID UNTIL`) | En el **registro del servidor**, el `DETAIL` indica la causa concreta (por ejemplo, `Role "U" does not exist` o `User "U" has an expired password`), que no se muestra al cliente por seguridad |
| `Peer authentication failed for user "U"` | El usuario del SO no corresponde | Mapa en `pg_ident.conf`; ¿la conexión es realmente local? |
| `LDAP authentication failed` / errores de LDAP | Problemas con el directorio | Registro del servidor; conectividad y TLS con el directorio; modo de enlace |
| `GSSAPI authentication failed` | Problema de Kerberos | Keytab, nombre del servicio, DNS, reloj, reino |
| `certificate authentication failed for user "U"` | El CN/DN del certificado no corresponde al rol | `clientname`, mapa ([S16D5](S16D5_AUTENTICACION_SSL.md)) |

El registro del servidor (con `log_connections`) contiene más detalle que el mensaje enviado al cliente: es la primera fuente de diagnóstico ([S15D4](S15D4_LOGS.md)).

---

## 6. Ejemplos ilustrativos

### 6.1. `pg_hba.conf` de producción por bloques

```text
# ===== 1. Administración local =====
local   all           postgres                                  peer   map=admins
local   all           +dba                                      peer   map=admins

# ===== 2. Rechazos prioritarios =====
host    all           postgres         0.0.0.0/0                reject
host    all           postgres         ::/0                     reject

# ===== 3. Replicación =====
hostssl replication   svc_replicacion  10.20.0.31/32            cert   map=certs
hostssl replication   svc_replicacion  10.20.0.32/32            cert   map=certs

# ===== 4. Pooler en el mismo servidor =====
host    erp           +erp_rw          127.0.0.1/32             scram-sha-256

# ===== 5. Aplicaciones =====
hostssl erp           app_portal       10.0.4.0/24              scram-sha-256
hostssl dw            +bi_lectura      10.0.6.0/24              scram-sha-256  clientcert=verify-full

# ===== 6. Personas (Kerberos desde la red de administración) =====
hostssl all           +personas        10.0.9.0/24              gss    include_realm=1  map=kerberos

# ===== 7. Servicios =====
hostssl postgres      svc_monitoreo    10.0.9.10/32             scram-sha-256
hostssl all           svc_backup       10.0.9.20/32             cert   map=certs

# ===== 8. Rechazo final =====
host    all           all              0.0.0.0/0                reject
host    all           all              ::/0                     reject
```

### 6.2. `pg_ident.conf` correspondiente

```text
# MAPA      IDENTIDAD EXTERNA                   ROL
admins      postgres                            postgres          # el usuario del SO postgres sigue entrando como postgres
admins      mgarcia                             mgarcia
admins      jlopez                              jlopez
admins      jlopez                              postgres          # jlopez (DBA responsable) puede entrar como postgres localmente

kerberos    /^([a-z0-9_.]+)@EMPRESA\.LOCAL$     \1                # solo del reino corporativo

certs       "CN=replica1.empresa.local"         svc_replicacion
certs       "CN=replica2.empresa.local"         svc_replicacion
certs       "CN=backup01.empresa.local"         svc_backup
```

La primera regla del bloque de administración (`postgres` con `map=admins`) es la que permite a `jlopez` entrar como `postgres`: como decide la primera regla que coincide, si esa regla usara `peer` sin mapa, la conexión de `jlopez` como `postgres` fallaría sin llegar a evaluar la siguiente. Con `map=certs`, el CN del certificado (opción `clientname=CN`, por defecto) se compara con la columna de identidad externa.

### 6.3. Validación antes de recargar

```sql
SELECT rule_number, file_name, line_number, type, database, user_name, address, netmask,
       auth_method, options, error
FROM   pg_hba_file_rules
ORDER  BY rule_number;

SELECT map_number, file_name, line_number, map_name, sys_name, pg_username, error
FROM   pg_ident_file_mappings;           -- 16+

SELECT pg_reload_conf();
```

### 6.4. LDAP en modo búsqueda + enlace (Active Directory)

```text
hostssl  all  +personas  10.0.9.0/24  ldap  ldapurl="ldaps://dc01.empresa.local/DC=empresa,DC=local?sAMAccountName?sub" ldapbinddn="CN=svc_pg_ldap,OU=Servicios,DC=empresa,DC=local" ldapbindpasswd="xxxxxxxx"
```

```text
# Equivalente con opciones separadas
hostssl  all  +personas  10.0.9.0/24  ldap  ldapserver=dc01.empresa.local ldapscheme=ldaps ldapbasedn="DC=empresa,DC=local" ldapsearchattribute=sAMAccountName ldapbinddn="CN=svc_pg_ldap,OU=Servicios,DC=empresa,DC=local" ldapbindpasswd="xxxxxxxx"
```

La contraseña de la cuenta de servicio queda en `pg_hba.conf`: el archivo debe tener permisos restrictivos y, si se versiona, el secreto debe inyectarse desde el gestor de secretos al desplegar.

### 6.5. Kerberos: configuración del servidor

```ini
# postgresql.conf
krb_server_keyfile = '/etc/postgresql/krb5.keytab'      # contiene la clave de postgres/db-erp.empresa.local@EMPRESA.LOCAL
```

```bash
# Cliente
kinit mgarcia@EMPRESA.LOCAL
psql "host=db-erp.empresa.local dbname=erp user=mgarcia sslmode=verify-full gssencmode=disable"
```

### 6.6. Expresiones regulares en las reglas (16+)

```text
# Todas las bases cuyo nombre empieza por "tenant_" para el rol de la plataforma multiinquilino
hostssl  /^tenant_.*$   app_saas   10.0.5.0/24   scram-sha-256
```

### 6.7. Inclusiones por responsabilidad (16+)

```text
# pg_hba.conf
include_dir 'hba.d'
host  all  all  0.0.0.0/0  reject
host  all  all  ::/0       reject
```

```text
hba.d/
├── 10-local.conf
├── 20-replicacion.conf
├── 30-aplicaciones.conf
└── 40-personas.conf
```

### 6.8. Autenticación en PgBouncer con `auth_query`

```ini
; pgbouncer.ini
auth_type = scram-sha-256
auth_user = svc_pgbouncer
auth_query = SELECT usename, passwd FROM pgbouncer.get_auth($1)
```

```sql
-- Función SECURITY DEFINER que solo devuelve el verificador del usuario solicitado
CREATE SCHEMA pgbouncer AUTHORIZATION postgres;
CREATE FUNCTION pgbouncer.get_auth(p_usename text)
RETURNS TABLE (usename name, passwd text)
LANGUAGE sql SECURITY DEFINER SET search_path = pg_catalog AS
$$ SELECT rolname, rolpassword FROM pg_authid WHERE rolname = p_usename AND rolcanlogin $$;
REVOKE ALL ON FUNCTION pgbouncer.get_auth(text) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION pgbouncer.get_auth(text) TO svc_pgbouncer;
```

PgBouncer obtiene el verificador SCRAM del usuario para autenticarlo y, después, autenticarse en su nombre frente al servidor, sin mantener una copia de las contraseñas en su propio archivo.

### 6.9. OAuth (18+, esquema)

```text
hostssl  erp  +personas  10.0.9.0/24  oauth  issuer="https://login.empresa.com/realms/corp" scope="openid postgres" map=oauth
```

```ini
# postgresql.conf
oauth_validator_libraries = 'validador_corp'    # módulo validador del proveedor o de la organización
```

Esquema ilustrativo: el cliente obtiene un token del proveedor de identidad (por ejemplo, con el flujo de dispositivo que implementa libpq) y el servidor lo valida mediante el módulo configurado. Es una funcionalidad nueva cuya configuración exacta conviene revisar en la documentación de la versión.

---

## 7. Enfoque profesional DBA

- **Diseñar `pg_hba.conf` por bloques** ordenados de lo específico a lo general, con rechazos explícitos prioritarios y un rechazo final.
- **Usar grupos (`+rol`), archivos (`@lista`) e inclusiones** (16+) para mantener reglas estables mientras cambian las personas.
- **Elegir el método según el tipo de cuenta**: `peer` local para administración, Kerberos/LDAP/OAuth (18+) o certificados para personas, SCRAM o certificados para aplicaciones y servicios; nunca `trust`.
- **Exigir TLS** (`hostssl`) en todas las conexiones remotas y cifrar también los tramos hacia directorios LDAP.
- **Usar `pg_ident.conf`** para relacionar identidades externas con roles, con expresiones regulares cuando proceda, y controlar quién puede entrar como `postgres`.
- **Considerar los intermediarios**: con poolers o balanceadores, la dirección vista por el servidor es la del intermediario; configurar la autenticación del pooler (`auth_query`).
- **Seguir un ciclo de cambios** con revisión, validación (`pg_hba_file_rules`, `pg_ident_file_mappings`), recarga y pruebas.
- **Diagnosticar** los fallos con el registro del servidor, que da la causa exacta.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Reglas generales antes que las específicas | Método de autenticación no previsto | Orden de lo específico a lo general |
| `trust` en cualquier regla de red | Acceso sin credenciales | Nunca |
| `host` en lugar de `hostssl` para conexiones remotas | Conexiones sin cifrar aceptadas | `hostssl` y rechazo de lo no cifrado |
| `all` creyendo que incluye la replicación | Réplicas rechazadas | `replication` explícito |
| Nombres de host en las reglas | Dependencia del DNS y latencia | CIDR |
| `samenet` | Más redes de las previstas | Direcciones explícitas |
| Reglas IPv4 sin equivalentes IPv6 | Conexiones IPv6 sin regla o con otra | Reglas para ambas familias |
| LDAP sin TLS hacia el directorio | Contraseñas en claro en la red | `ldaps` o `ldaptls` |
| Contraseña de la cuenta de enlace LDAP en un archivo versionado | Filtración | Inyectarla en el despliegue; permisos estrictos |
| `include_realm=0` con Kerberos | Suplantación entre reinos | Mapas con el reino validado |
| Pooler intermedio y reglas por dirección del cliente | Las reglas no se aplican como se espera | Control en el pooler y el cortafuegos |
| Recargar sin validar | Reglas ignoradas o bloqueo de accesos | `pg_hba_file_rules` |
| Arrancar con un archivo inválido | El servidor no inicia | Validar antes de reiniciar |
| `postgres` accesible por red | Objetivo de ataques | Rechazo explícito y `peer` local |

---

## 9. Resumen conceptual

- **`pg_hba.conf`** decide, para cada conexión nueva, si se **rechaza** o qué **método** se exige, según el **tipo** (`local`, `host`, `hostssl`, `hostnossl`, `hostgssenc`...), la **base**, el **usuario** y la **dirección**; se evalúa en orden y decide la **primera regla que coincide**.
- Las bases se expresan con nombres, listas, `all`, `sameuser`, `samerole`, **`replication`** (que `all` no incluye), `@archivo` y expresiones regulares (16+); los usuarios, con nombres, `all`, **`+grupo`**, `@archivo` y expresiones regulares; las direcciones, preferiblemente con **CIDR** (los nombres de host exigen doble resolución DNS).
- Los **métodos** incluyen `scram-sha-256`, `peer`, `cert`, `gss`/`sspi` (Kerberos), `ldap` (enlace simple o búsqueda + enlace), `radius`, `pam`, **`oauth`** (18+), `reject` y `trust` (nunca en producción); `clientcert` añade la exigencia de certificado a cualquier método en reglas `hostssl`.
- **`pg_ident.conf`** relaciona identidades externas (SO, Kerberos, certificados, OAuth) con roles mediante mapas, con expresiones regulares y sustituciones.
- Desde la 16, `pg_hba.conf` admite **inclusiones** y `pg_ident_file_mappings` valida los mapas; `pg_hba_file_rules` valida las reglas antes de recargar.
- Con **poolers**, el servidor ve la dirección del pooler y el pooler realiza su propia autenticación (por ejemplo, `auth_query` en PgBouncer).
- El diseño profesional organiza el archivo **por bloques**, usa grupos y métodos fuertes, exige TLS, controla el acceso de `postgres`, termina con un **rechazo** explícito, se gestiona con un **ciclo de cambios** validado y se diagnostica con el **registro del servidor**.

---

## Referencias y documentación oficial

- [PostgreSQL — The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — User Name Maps](https://www.postgresql.org/docs/current/auth-username-maps.html)
- [PostgreSQL — Authentication Methods](https://www.postgresql.org/docs/current/auth-methods.html)
- [PostgreSQL — Peer Authentication](https://www.postgresql.org/docs/current/auth-peer.html)
- [PostgreSQL — GSSAPI Authentication](https://www.postgresql.org/docs/current/gssapi-auth.html)
- [PostgreSQL — LDAP Authentication](https://www.postgresql.org/docs/current/auth-ldap.html)
- [PostgreSQL — RADIUS Authentication](https://www.postgresql.org/docs/current/auth-radius.html) y [PAM Authentication](https://www.postgresql.org/docs/current/auth-pam.html)
- [PostgreSQL — Certificate Authentication](https://www.postgresql.org/docs/current/auth-cert.html)
- [PostgreSQL 18 — OAuth Authorization/Authentication](https://www.postgresql.org/docs/18/auth-oauth.html)
- [PostgreSQL — Authentication Problems](https://www.postgresql.org/docs/current/client-authentication-problems.html)
- [PostgreSQL — `pg_hba_file_rules`](https://www.postgresql.org/docs/current/view-pg-hba-file-rules.html) y [`pg_ident_file_mappings`](https://www.postgresql.org/docs/current/view-pg-ident-file-mappings.html)
- [PgBouncer — Configuration: authentication settings (`auth_type`, `auth_user`, `auth_query`)](https://www.pgbouncer.org/config.html#authentication-settings)

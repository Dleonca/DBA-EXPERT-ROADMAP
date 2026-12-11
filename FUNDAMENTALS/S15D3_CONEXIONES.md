# Conexiones en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia la configuración y gestión de las **conexiones** de PostgreSQL: el **modelo de un proceso por conexión** y su coste; los parámetros de **escucha** (`listen_addresses`, `port`, `unix_socket_directories` y sus permisos); el **número de conexiones** (`max_connections`, conexiones reservadas para superusuarios y para roles con `pg_use_reserved_connections`, límites por base y rol); los **tiempos y la detección de conexiones muertas** (`authentication_timeout`, *keepalives* TCP, `client_connection_check_interval`, `idle_session_timeout`, `idle_in_transaction_session_timeout`); la **autenticación** (`pg_hba.conf` a fondo: tipos, bases, usuarios, direcciones, métodos, opciones, orden de evaluación, inclusiones; `pg_ident.conf`; `password_encryption`); el **ciclo de vida** de una conexión; los **pools de conexiones** (en la aplicación y externos como PgBouncer, con sus modos); y el **monitoreo** de las conexiones. Los fundamentos de red se estudiaron en la Semana 10 ([S10D1](S10D1_TCP_IP.md) a [S10D5](S10D5_TLS_CERTIFICADOS.md)): puertos y *sockets* en [S10D3](S10D3_PUERTOS_SOCKETS.md) y TLS en [S10D5](S10D5_TLS_CERTIFICADOS.md); la memoria por conexión en [S15D2](S15D2_MEMORIA.md); el registro de conexiones en [S15D4](S15D4_LOGS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Toda la actividad de una base de datos llega a través de **conexiones**. Su configuración determina:

- **Quién** puede conectarse, **desde dónde** y **cómo** se autentica (seguridad).
- **Cuántas** conexiones puede haber y cuánto cuestan (memoria, CPU, contención).
- **Qué ocurre** con las conexiones abandonadas, las sesiones inactivas con transacciones abiertas o los clientes que desaparecen sin cerrar.
- Si el servidor **sigue siendo accesible** para el DBA cuando las aplicaciones han agotado las conexiones.

En PostgreSQL, el modelo de conexiones tiene una consecuencia de arquitectura decisiva: cada conexión es un **proceso del sistema operativo**. Esto hace que las conexiones sean relativamente **caras** y que el número de conexiones simultáneas útiles esté limitado, por lo que los **pools de conexiones** son parte esencial de casi cualquier despliegue profesional.

---

## 2. Fundamentos y conceptos

### 2.1. Un proceso por conexión

```text
 Cliente ── TCP/socket ──► postmaster (escucha) ──fork()──► proceso de servidor dedicado a esa conexión
```

| Característica | Consecuencia |
| --- | --- |
| Cada conexión es un proceso | Aislamiento (un fallo afecta a un proceso, aunque fuerza el reinicio de todos; [S14D4](S14D4_PG_CTL_SYSTEMD.md), sección 4.4); coste de crear el proceso en cada conexión |
| Memoria privada por proceso | Unos MB por conexión inactiva, más cachés de catálogo y memoria de trabajo ([S15D2](S15D2_MEMORIA.md), sección 3.2) |
| Estructuras compartidas por conexión | Cada conexión ocupa una entrada en la lista de procesos (*ProcArray*) que se recorre al tomar instantáneas, en las tablas de bloqueos, etc. |
| Cambios de contexto del SO | Con cientos de procesos activos y pocos núcleos, la CPU se reparte con sobrecarga |

El coste de **crear** una conexión (proceso, autenticación, TLS, carga del catálogo) es de milisegundos: insignificante para conexiones de larga duración, pero muy relevante para aplicaciones que abren y cierran una conexión por petición.

### 2.2. Cuántas conexiones son útiles

El rendimiento total de un servidor **no** aumenta indefinidamente con el número de conexiones **activas**: a partir de cierto punto (del orden de unas pocas veces el número de núcleos de CPU, dependiendo de cuánto esperan las consultas en E/S), más conexiones activas solo añaden contención (bloqueos ligeros, cambios de contexto, memoria) y aumentan la latencia de todas.

| Tipo de conexión | Coste |
| --- | --- |
| **Activa** (ejecutando una consulta) | CPU, memoria de trabajo, E/S, bloqueos |
| **Inactiva** (`idle`) | Memoria del proceso; entrada en estructuras compartidas (con un coste mucho menor desde PostgreSQL 14, que mejoró la escalabilidad de las instantáneas con muchas conexiones) |
| **Inactiva en transacción** (`idle in transaction`) | Todo lo anterior **más** bloqueos retenidos y horizonte de `VACUUM` retenido ([S11D3](S11D3_MVCC.md)) |

La estrategia habitual es mantener **pocas conexiones al servidor** (decenas o pocos cientos) y **muchos clientes** compartiéndolas a través de un **pool**.

### 2.3. Parámetros de escucha

| Parámetro | Función | Valor habitual |
| --- | --- | --- |
| **`listen_addresses`** | Direcciones IP en las que escucha el servidor | `localhost` por defecto; en servidores accesibles por red, las direcciones concretas o `'*'` (todas) junto con un cortafuegos ([S10D4](S10D4_SSH_FIREWALL.md)) |
| **`port`** | Puerto TCP (y sufijo del *socket* Unix) | 5432 |
| `unix_socket_directories` | Directorios del *socket* Unix | `/run/postgresql` (paquetes) |
| `unix_socket_group`, `unix_socket_permissions` | Grupo y permisos del *socket* | `0777` por defecto (el control real lo hace `pg_hba.conf`); se restringe en entornos compartidos |
| `listen_addresses = ''` | Sin TCP: solo *socket* Unix | Servidores accesibles solo localmente |

Todos son de contexto `postmaster`: cambiarlos requiere reinicio.

### 2.4. Número de conexiones

| Parámetro | Función |
| --- | --- |
| **`max_connections`** | Máximo de conexiones simultáneas (100 por defecto); determina el tamaño de varias estructuras en memoria compartida; contexto `postmaster` |
| `superuser_reserved_connections` | Conexiones reservadas para superusuarios (3 por defecto): el DBA puede entrar aunque las aplicaciones hayan agotado el resto |
| `reserved_connections` (16+) | Conexiones reservadas para roles con el rol predefinido **`pg_use_reserved_connections`** (por ejemplo, el usuario del monitoreo o de los DBA sin superusuario) |
| Límites por base | `ALTER DATABASE ... CONNECTION LIMIT n` |
| Límites por rol | `ALTER ROLE ... CONNECTION LIMIT n` |
| `max_wal_senders` | Conexiones de replicación (cuentan aparte de `max_connections` en las versiones actuales) |

Al superar el límite, el cliente recibe `FATAL: sorry, too many clients already` (o `remaining connection slots are reserved for ...`).

### 2.5. Tiempos y detección de conexiones muertas

| Parámetro | Función |
| --- | --- |
| `authentication_timeout` | Tiempo máximo para completar la autenticación (1 min) |
| **`tcp_keepalives_idle`**, `tcp_keepalives_interval`, `tcp_keepalives_count` | *Keepalive* TCP del lado del servidor: detectar clientes que desaparecieron sin cerrar (equipos apagados, cortes de red) y mantener las conexiones a través de cortafuegos con tiempo de inactividad ([S10D1](S10D1_TCP_IP.md), sección 5.2); 0 = valor del sistema operativo |
| `tcp_user_timeout` | Tiempo máximo con datos sin confirmar antes de cerrar la conexión |
| **`client_connection_check_interval`** (14+) | Durante consultas largas, comprobar periódicamente si el cliente sigue conectado y cancelar la consulta si se ha ido (por defecto 0, desactivado) |
| **`idle_in_transaction_session_timeout`** | Termina las sesiones que permanecen inactivas **dentro** de una transacción más de este tiempo |
| **`idle_session_timeout`** (14+) | Termina las sesiones inactivas **fuera** de transacción más de este tiempo (con cuidado: los pools mantienen conexiones inactivas deliberadamente) |
| `transaction_timeout` (17+) | Duración máxima de una transacción |
| `statement_timeout`, `lock_timeout` | Duración máxima de una sentencia y de una espera de bloqueo ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |

### 2.6. Autenticación: `pg_hba.conf`

`pg_hba.conf` (*host-based authentication*) decide, para cada intento de conexión, **qué método de autenticación** se aplica o si se rechaza. Cada línea es una regla:

```text
# TIPO      BASE        USUARIO        DIRECCIÓN          MÉTODO           [OPCIONES]
local       all         postgres                          peer
local       all         all                               peer
hostssl     erp         app_erp        10.0.4.0/24        scram-sha-256
hostssl     replication replicador     10.20.0.31/32      scram-sha-256
host        all         all            0.0.0.0/0          reject
```

| Campo | Valores |
| --- | --- |
| **Tipo** | `local` (*socket* Unix), `host` (TCP con o sin TLS), `hostssl` (solo TLS), `hostnossl` (solo sin TLS), `hostgssenc`/`hostnogssenc` (cifrado GSSAPI) |
| **Base** | Nombre, lista separada por comas, `all`, `sameuser`, `samerole`, `replication` (conexiones de replicación física), `@archivo` (lista en un archivo); expresiones regulares con `/` (16+) |
| **Usuario** | Nombre, lista, `all`, `+grupo` (miembros de un rol), `@archivo`; expresiones regulares (16+) |
| **Dirección** | CIDR (`10.0.4.0/24`), dirección y máscara, nombre de host (resuelto con DNS directo e inverso; [S10D2](S10D2_DNS.md)), `samehost`, `samenet`; no aplica a `local` |
| **Método** | Ver tabla siguiente |
| **Opciones** | Dependientes del método: `clientcert`, `map` (correspondencia de `pg_ident.conf`), `ldapserver`... |

| Método | Funcionamiento | Uso |
| --- | --- | --- |
| **`scram-sha-256`** | Desafío-respuesta con contraseña guardada como verificador SCRAM; no viaja la contraseña | **Recomendado** para conexiones con contraseña |
| `md5` | Desafío-respuesta con hash MD5 (más débil); si la contraseña está guardada en SCRAM, usa SCRAM | Heredado; migrar a SCRAM (MD5 queda **obsoleto** en la versión 18, que emite advertencias) |
| `password` | Contraseña en claro | Solo sobre TLS y casi nunca |
| **`peer`** | El usuario del SO de la conexión local debe coincidir con el rol (o con una correspondencia de `pg_ident.conf`) | Conexiones locales administrativas |
| `ident` | Igual sobre TCP, mediante un servidor *ident* del cliente | Raro |
| **`cert`** | Certificado de cliente TLS ([S10D5](S10D5_TLS_CERTIFICADOS.md)) | Replicación, servicios |
| `gss`, `sspi` | Kerberos / Active Directory | Integración corporativa |
| `ldap`, `radius`, `pam` | Delegación en servicios externos | Integración corporativa |
| `trust` | **Sin autenticación** | Nunca en producción |
| **`reject`** | Rechaza la conexión | Cerrar explícitamente lo no permitido |

Reglas de evaluación:

- Las reglas se evalúan **en orden** y se aplica la **primera** que coincide en tipo, base, usuario y dirección; si la autenticación de esa regla falla, **no** se prueban las siguientes.
- Si ninguna coincide, la conexión se rechaza.
- Por eso las reglas **específicas** van antes que las **generales**, y es buena práctica terminar con reglas `reject` explícitas.
- Los cambios se aplican con una **recarga**, a las conexiones nuevas; `pg_hba_file_rules` muestra las reglas leídas y sus errores ([S14D4](S14D4_PG_CTL_SYSTEMD.md), sección 6.6). Desde la 16, `pg_hba.conf` admite `include` y la vista `pg_ident_file_mappings` muestra las correspondencias.

### 2.7. Contraseñas

| Parámetro | Función |
| --- | --- |
| `password_encryption` | Algoritmo con que se guardan las contraseñas nuevas: `scram-sha-256` (por defecto desde la 14) |
| `scram_iterations` (16+) | Iteraciones del verificador SCRAM (4096 por defecto) |
| `md5_password_warnings` (18+) | Advertencias al usar contraseñas MD5 |

Las contraseñas no se guardan en claro: `pg_authid.rolpassword` contiene el verificador SCRAM. Pasar un rol de MD5 a SCRAM requiere **volver a fijar** su contraseña con `password_encryption = scram-sha-256`.

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida de una conexión

1. El cliente abre la conexión TCP (o al *socket*) y puede negociar **TLS** ([S10D5](S10D5_TLS_CERTIFICADOS.md), sección 4.1) o cifrado GSSAPI.
2. El *postmaster* acepta y crea un **proceso** de servidor (si se ha alcanzado `max_connections`, el proceso rechaza la conexión tras crearse).
3. El cliente envía el **mensaje de inicio**: usuario, base, opciones (`application_name`, parámetros).
4. Se evalúa **`pg_hba.conf`** y se ejecuta el **método de autenticación**.
5. Se comprueban el privilegio `CONNECT`, los límites de conexión de la base y del rol, y `rolcanlogin`.
6. Se aplican los parámetros de base y rol ([S15D1](S15D1_POSTGRESQL_CONF.md), sección 2.5) y se cargan las cachés del catálogo.
7. El servidor envía `ReadyForQuery`: la sesión está lista.
8. Al cerrar (o al terminar por un tiempo máximo o una orden del DBA), el proceso termina y libera sus recursos.

Con `log_connections` y `log_disconnections` estos eventos quedan en el registro ([S15D4](S15D4_LOGS.md)).

### 3.2. Pools de conexiones

Un **pool** mantiene un conjunto de conexiones abiertas al servidor y las presta a los clientes:

| Tipo | Ejemplos | Características |
| --- | --- | --- |
| **Pool en la aplicación** | HikariCP (Java), pools de los controladores .NET, SQLAlchemy, pools de los ORM | Cada instancia de la aplicación tiene su pool; el total al servidor es la suma de todos (con muchas instancias o microservicios, puede ser grande) |
| **Pool externo** (*proxy*) | **PgBouncer**, Pgpool-II, Odyssey, PgCat; proxies gestionados en la nube | Un punto central entre muchos clientes y el servidor; controla el total de conexiones al servidor |

Modos de PgBouncer (ya introducidos en [S11D1](S11D1_TRANSACCIONES.md), sección 3.4):

| Modo | Una conexión del servidor se asigna... | Compatibilidad |
| --- | --- | --- |
| `session` | Durante toda la conexión del cliente | Total; ahorra solo el coste de crear conexiones |
| **`transaction`** | Durante cada **transacción** | Máxima eficiencia; sin estado de sesión entre transacciones (`SET`, tablas temporales, bloqueos de asesoramiento de sesión, `LISTEN`; sentencias preparadas con soporte desde 1.21) |
| `statement` | Durante cada sentencia | Sin transacciones de varias sentencias |

Parámetros clave de PgBouncer: `max_client_conn` (clientes admitidos), `default_pool_size` (conexiones al servidor por pareja base-usuario), `reserve_pool_size`, `server_idle_timeout`, `server_lifetime` (reciclar conexiones del servidor, útil frente a cachés de catálogo crecientes), `query_wait_timeout`.

### 3.3. Dimensionamiento

```text
 1 000 clientes ──► PgBouncer (max_client_conn = 2000) ──► 40 conexiones al servidor (pool_size)
                                                            max_connections = 150
                                                            (40 del pool + monitoreo + DBA + réplicas + reserva)
```

| Elemento | Criterio |
| --- | --- |
| Conexiones activas útiles | Del orden de 2–4 × núcleos de CPU para cargas OLTP intensivas en CPU (más si hay mucha espera de E/S); se determina midiendo |
| `max_connections` | Suma de los pools + herramientas (monitoreo, copias, réplicas lógicas) + DBA + margen, sin sobredimensionarlo "por si acaso" |
| Pools de las aplicaciones | Su suma no debe superar lo que el servidor admite; con muchas instancias, un pool externo centraliza el control |

---

## 4. Funcionamiento interno

### 4.1. Evaluación de `pg_hba.conf` paso a paso

Para una conexión TCP con TLS desde `10.0.4.21`, usuario `app_erp`, base `erp`, con las reglas de la sección 2.6:

1. Regla 1 (`local`): el tipo no coincide (es TCP).
2. Regla 2 (`local`): no coincide.
3. Regla 3 (`hostssl erp app_erp 10.0.4.0/24`): tipo, base, usuario y dirección coinciden → método **`scram-sha-256`**.
4. Si la contraseña es incorrecta, la conexión falla con `password authentication failed for user "app_erp"`; **no** se evalúan las reglas siguientes.

Para la misma conexión **sin TLS**, la regla 3 (`hostssl`) no coincide; la regla 5 (`host all all 0.0.0.0/0 reject`) sí: `pg_hba.conf rejects connection for host "10.0.4.21", user "app_erp", database "erp", no encryption`.

### 4.2. Qué hacen los tiempos máximos

| Parámetro | Al cumplirse | Efecto en el cliente |
| --- | --- | --- |
| `statement_timeout` | Cancela la sentencia | Error en la sentencia; la sesión sigue |
| `lock_timeout` | Cancela la espera del bloqueo | Error; la sesión sigue |
| `idle_in_transaction_session_timeout` | **Termina la sesión** (revierte la transacción) | Conexión cerrada |
| `idle_session_timeout` | Termina la sesión | Conexión cerrada (los pools deben tolerarlo y reconectar) |
| `transaction_timeout` (17+) | Termina la sesión | Conexión cerrada |
| `client_connection_check_interval` | Cancela la consulta si el cliente se fue | — |
| *Keepalives* TCP | Cierra la conexión TCP si el cliente no responde | — |

### 4.3. Conexiones y contención

Con muchos procesos **activos** a la vez:

- Compiten por los **bloqueos ligeros** (búferes, WAL, gestor de bloqueos) y por la CPU.
- Cada toma de instantánea recorre las entradas de las transacciones activas (más barato desde la 14, pero no gratuito).
- Las esperas aumentan y el rendimiento total se estanca o disminuye.

Un pool en modo transacción que limita las conexiones activas suele **aumentar** el rendimiento total y reducir la latencia media, porque las peticiones esperan brevemente en la cola del pool en lugar de competir dentro del servidor.

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de `pg_hba.conf` seguro

| Práctica | Motivo |
| --- | --- |
| Reglas **específicas** por base, usuario y red | Mínimo privilegio |
| **`hostssl`** para conexiones remotas y regla final de rechazo para las que no usan TLS | Cifrado obligatorio ([S10D5](S10D5_TLS_CERTIFICADOS.md)) |
| `scram-sha-256` (o certificados, Kerberos) | Autenticación fuerte |
| `peer` para el acceso local administrativo | Sin contraseñas para `postgres` en el servidor |
| Sin `trust` | Evitar accesos sin autenticación |
| Reglas `reject` explícitas al final | Lo no previsto queda cerrado y documentado |
| Evitar nombres de host | Dependencia del DNS y lentitud; preferir CIDR |
| Usar grupos (`+rol`) y archivos (`@lista`) | Mantener las reglas manejables |
| Versionado y validación (`pg_hba_file_rules`) | Cambios revisados y sin errores |
| Defensa en profundidad | `listen_addresses`, cortafuegos y `pg_hba.conf` coherentes ([S10D4](S10D4_SSH_FIREWALL.md), sección 3.6) |

### 5.2. Errores de conexión frecuentes y su causa

| Mensaje | Causa |
| --- | --- |
| `Connection refused` | El servidor no escucha en esa dirección o puerto (`listen_addresses`, `port`), o un cortafuegos rechaza ([S10D3](S10D3_PUERTOS_SOCKETS.md)) |
| `Connection timed out` | Un cortafuegos descarta los paquetes, o problemas de ruta ([S10D4](S10D4_SSH_FIREWALL.md)) |
| `no pg_hba.conf entry for host ...` | Ninguna regla coincide |
| `pg_hba.conf rejects connection ...` | Coincide una regla `reject` |
| `password authentication failed` | Contraseña incorrecta, rol inexistente, o contraseña guardada en MD5 con regla que exige SCRAM |
| `Peer authentication failed` | El usuario del SO no coincide con el rol y no hay correspondencia en `pg_ident.conf` |
| `sorry, too many clients already` | `max_connections` agotado |
| `remaining connection slots are reserved ...` | Solo quedan conexiones reservadas |
| `too many connections for role/database` | Límite por rol o base |
| `permission denied for database` | Falta el privilegio `CONNECT` |
| `role ... is not permitted to log in` | El rol no tiene `LOGIN` |
| `terminating connection due to idle-in-transaction timeout` | `idle_in_transaction_session_timeout` |

### 5.3. Monitoreo de conexiones

| Pregunta | Fuente |
| --- | --- |
| ¿Cuántas conexiones hay y en qué estado? | `pg_stat_activity` (`state`: `active`, `idle`, `idle in transaction`, `idle in transaction (aborted)`) |
| ¿Quién está conectado y desde dónde? | `usename`, `datname`, `client_addr`, `application_name`, `backend_start` |
| ¿Cuánto falta para el límite? | Recuento frente a `max_connections` menos las reservadas |
| ¿Conexiones TLS? | `pg_stat_ssl` |
| ¿Conexiones de replicación? | `pg_stat_replication` |
| ¿Fallos de autenticación? | Registro con `log_connections` ([S15D4](S15D4_LOGS.md)) |
| ¿Estado del pool? | `SHOW POOLS`, `SHOW STATS` en la consola de administración de PgBouncer |

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración de conexiones (orientativa)

```ini
# conf.d/10-conexiones.conf — servidor con PgBouncer delante
listen_addresses = '10.0.2.15'          # solo la interfaz de la red de bases de datos (y el socket local)
port = 5432
unix_socket_directories = '/run/postgresql'
max_connections = 200
superuser_reserved_connections = 3
reserved_connections = 5                # monitoreo y soporte (16+), con pg_use_reserved_connections

authentication_timeout = 30s
password_encryption = scram-sha-256

tcp_keepalives_idle = 300
tcp_keepalives_interval = 30
tcp_keepalives_count = 4
client_connection_check_interval = 10s

idle_in_transaction_session_timeout = 5min
# idle_session_timeout se deja en 0: el pool mantiene conexiones inactivas deliberadamente

ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'
ssl_min_protocol_version = 'TLSv1.2'
```

```sql
GRANT pg_use_reserved_connections TO monitoreo;
```

### 6.2. `pg_hba.conf` de producción (orientativo)

```text
# TIPO      BASE         USUARIO          DIRECCIÓN           MÉTODO          OPCIONES
# Acceso local administrativo
local       all          postgres                             peer
local       all          +dba                                 peer            map=admins
# Pooler (PgBouncer en el mismo servidor)
host        erp          app_erp          127.0.0.1/32        scram-sha-256
# Aplicaciones e informes desde sus redes, solo con TLS
hostssl     erp          app_erp          10.0.4.0/24         scram-sha-256
hostssl     erp          +informes        10.0.6.0/24         scram-sha-256   clientcert=verify-full
# Monitoreo
hostssl     all          monitoreo        10.0.9.10/32        scram-sha-256
# Replicación física desde las réplicas, con certificado de cliente
hostssl     replication  replicador       10.20.0.31/32       cert
# Todo lo demás, rechazado explícitamente
host        all          all              0.0.0.0/0           reject
host        all          all              ::/0                reject
```

```text
# pg_ident.conf: usuarios del SO que pueden entrar como el rol 'dba' con peer
# MAPA      USUARIO_SO   ROL
admins      mgarcia      mgarcia
admins      jlopez       jlopez
```

### 6.3. Validar `pg_hba.conf` antes de recargar

```sql
SELECT line_number, type, database, user_name, address, netmask, auth_method, options, error
FROM   pg_hba_file_rules
ORDER  BY line_number;

SELECT * FROM pg_ident_file_mappings;     -- 16+
SELECT pg_reload_conf();
```

### 6.4. Estado de las conexiones

```sql
SELECT state, count(*) AS conexiones,
       max(now() - state_change) AS mayor_tiempo_en_estado
FROM   pg_stat_activity
WHERE  backend_type = 'client backend'
GROUP  BY state
ORDER  BY conexiones DESC;
```

```text
            state              | conexiones | mayor_tiempo_en_estado
-------------------------------+------------+------------------------
 idle                          |        128 | 02:41:10
 active                        |         14 | 00:00:03.2
 idle in transaction           |          3 | 00:12:40      ← retienen bloqueos y el horizonte de VACUUM
```

```sql
-- Margen hasta el límite
SELECT current_setting('max_connections')::int AS maximo,
       current_setting('superuser_reserved_connections')::int
         + current_setting('reserved_connections')::int AS reservadas,
       count(*) AS en_uso
FROM   pg_stat_activity;
```

### 6.5. Conexiones por aplicación, usuario y origen

```sql
SELECT application_name, usename, datname, client_addr, count(*) AS conexiones,
       min(backend_start) AS mas_antigua
FROM   pg_stat_activity
WHERE  backend_type = 'client backend'
GROUP  BY application_name, usename, datname, client_addr
ORDER  BY conexiones DESC;
```

Pedir a las aplicaciones que fijen `application_name` en su cadena de conexión hace este diagnóstico inmediato.

### 6.6. Migrar un rol de MD5 a SCRAM

```sql
-- Roles con contraseñas MD5
SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';

SET password_encryption = 'scram-sha-256';
\password app_erp            -- en psql: pide la contraseña y la envía ya cifrada como verificador SCRAM
```

Una vez migrados todos los roles, las reglas `md5` de `pg_hba.conf` se cambian a `scram-sha-256`.

### 6.7. PgBouncer en modo transacción (fragmento)

```ini
; /etc/pgbouncer/pgbouncer.ini
[databases]
erp = host=127.0.0.1 port=5432 dbname=erp

[pgbouncer]
listen_addr = 10.0.2.15
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 2000
default_pool_size = 40
reserve_pool_size = 5
server_lifetime = 3600
server_idle_timeout = 600
max_prepared_statements = 200      ; sentencias preparadas del protocolo en modo transacción (1.21+)
client_tls_sslmode = require
```

Las aplicaciones se conectan al puerto 6432; PgBouncer mantiene como máximo 45 conexiones al servidor para la base `erp`.

### 6.8. Terminar sesiones problemáticas

```sql
-- Sesiones inactivas en transacción desde hace más de 30 minutos
SELECT pid, usename, application_name, client_addr, now() - state_change AS inactiva, left(query, 60)
FROM   pg_stat_activity
WHERE  state = 'idle in transaction' AND now() - state_change > interval '30 minutes';

SELECT pg_terminate_backend(pid)
FROM   pg_stat_activity
WHERE  state = 'idle in transaction' AND now() - state_change > interval '30 minutes';
```

Con `idle_in_transaction_session_timeout` configurado, este paso manual se vuelve innecesario.

---

## 7. Enfoque profesional DBA

- **Entender el coste del modelo de procesos** y diseñar en consecuencia: pocas conexiones al servidor, muchos clientes a través de **pools** (externos o en las aplicaciones, coordinados).
- **Dimensionar `max_connections`** a partir de los pools y las herramientas, con conexiones **reservadas** para superusuarios y, desde la 16, para el monitoreo y el soporte.
- **Limitar la escucha** (`listen_addresses`) y coordinarla con el cortafuegos.
- **Diseñar `pg_hba.conf`** con reglas específicas, TLS obligatorio para conexiones remotas, SCRAM o certificados, `peer` para el acceso local, reglas de rechazo finales y validación antes de recargar.
- **Configurar los tiempos máximos** (`idle_in_transaction_session_timeout`, `statement_timeout` por rol, `transaction_timeout`) y la detección de clientes perdidos (*keepalives*, `client_connection_check_interval`).
- **Migrar contraseñas MD5 a SCRAM** (MD5 obsoleto en la 18).
- **Monitorear** las conexiones por estado, aplicación, usuario y origen, el margen hasta el límite y el estado de los pools.
- **Diagnosticar los errores de conexión** relacionando cada mensaje con su capa (red, escucha, `pg_hba.conf`, autenticación, límites, privilegios).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `max_connections` muy alto "por si acaso" | Memoria y contención; picos que saturan el servidor | Pools y dimensionamiento medido |
| Aplicaciones que abren una conexión por petición | Coste de creación de procesos y TLS | Pools |
| Muchas instancias de aplicación con pools propios | Suma de conexiones mayor que el límite | Pool externo o límites coordinados |
| `listen_addresses = '*'` sin cortafuegos | Exposición del puerto | Direcciones concretas y cortafuegos |
| Reglas generales antes que las específicas en `pg_hba.conf` | Métodos de autenticación no previstos | Orden de lo específico a lo general |
| `trust` en reglas de red | Acceso sin autenticación | Nunca |
| `md5` | Autenticación débil; obsoleta en la 18 | SCRAM |
| Nombres de host en `pg_hba.conf` | Dependencia del DNS, conexiones lentas | CIDR |
| Sin conexiones reservadas | El DBA no puede entrar con el servidor saturado | `superuser_reserved_connections`, `reserved_connections` |
| Sesiones `idle in transaction` sin límite | Bloqueos y hinchazón | `idle_in_transaction_session_timeout` |
| `idle_session_timeout` con pools | Conexiones del pool cerradas constantemente | Dejarlo desactivado o mayor que el tiempo de inactividad del pool |
| Clientes que desaparecen sin cerrar | Conexiones fantasma y consultas que siguen ejecutándose | *Keepalives*, `client_connection_check_interval` |
| PgBouncer en modo transacción con estado de sesión | Errores o comportamientos extraños | Revisar compatibilidad de la aplicación |
| Cambios en `listen_addresses`, `port` o `max_connections` | Requieren reinicio | Planificarlos |
| Cambios en `pg_hba.conf` sin validar | Rechazo de conexiones legítimas o reglas ignoradas | `pg_hba_file_rules` antes de recargar |

---

## 9. Resumen conceptual

- PostgreSQL crea **un proceso por conexión**: las conexiones son caras en memoria y creación, y las **activas** compiten por CPU y estructuras compartidas; el rendimiento no crece indefinidamente con su número.
- La escucha se configura con **`listen_addresses`**, **`port`** y **`unix_socket_directories`** (contexto `postmaster`).
- **`max_connections`** fija el máximo, con conexiones **reservadas** para superusuarios y, desde la 16, para roles con `pg_use_reserved_connections`; hay límites adicionales por base y rol.
- Los **tiempos máximos** (`idle_in_transaction_session_timeout`, `idle_session_timeout`, `transaction_timeout`, `statement_timeout`, `lock_timeout`) y la detección de clientes perdidos (*keepalives*, `client_connection_check_interval`) protegen el servidor de sesiones abandonadas.
- **`pg_hba.conf`** asigna un método de autenticación por tipo de conexión, base, usuario y dirección, evaluando las reglas **en orden** (la primera que coincide decide); se recomiendan `hostssl` con **SCRAM** o certificados, `peer` local, reglas `reject` finales y validación con `pg_hba_file_rules`. **MD5** está obsoleto en la 18.
- Los **pools de conexiones** (en las aplicaciones y externos como **PgBouncer**, con modos sesión, **transacción** y sentencia) permiten muchos clientes con pocas conexiones al servidor; el modo transacción no conserva el estado de sesión.
- El DBA dimensiona las conexiones, diseña la autenticación, configura los tiempos máximos, monitorea por estado y origen, y diagnostica los errores de conexión por capas.

---

## Referencias y documentación oficial

- [PostgreSQL — Connections and Authentication (parámetros de conexión, tiempos, TLS)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL — Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
- [PostgreSQL — The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — User Name Maps (`pg_ident.conf`)](https://www.postgresql.org/docs/current/auth-username-maps.html)
- [PostgreSQL — Authentication Methods (SCRAM, peer, cert, LDAP, GSSAPI...)](https://www.postgresql.org/docs/current/auth-methods.html)
- [PostgreSQL — Authentication Problems](https://www.postgresql.org/docs/current/client-authentication-problems.html)
- [PostgreSQL — Client Connection Defaults (`idle_session_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`)](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — Predefined Roles (`pg_use_reserved_connections`)](https://www.postgresql.org/docs/current/predefined-roles.html)
- [PostgreSQL — `pg_stat_activity`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW) y [`pg_hba_file_rules`](https://www.postgresql.org/docs/current/view-pg-hba-file-rules.html)
- [PostgreSQL — How Connections Are Established](https://www.postgresql.org/docs/current/connect-estab.html)
- [PgBouncer — Configuration](https://www.pgbouncer.org/config.html) y [Usage (consola de administración)](https://www.pgbouncer.org/usage.html)

# Semana 50 · Día 3 — Alta disponibilidad empresarial: PgBouncer

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 12 — Alta disponibilidad empresarial y recuperación
> **Tema:** PgBouncer (pooler de conexiones)
> **Tecnologías:** PgBouncer 1.2x (proyecto de código abierto) con PostgreSQL 16/17/18. Sus parámetros deben contrastarse con la documentación de la versión instalada.

---

## 1. Introducción

### 1.1 Definición

**PgBouncer** es un **pooler de conexiones** ligero para PostgreSQL. Se sitúa entre los clientes y el servidor: los clientes se conectan a PgBouncer como si fuera PostgreSQL, y PgBouncer mantiene un **conjunto reducido de conexiones reales** (*server connections*) al servidor, que **reutiliza** para atender a muchos clientes.

### 1.2 Propósito

- Permitir **miles de conexiones de clientes** con **decenas o cientos** de conexiones reales al servidor.
- Reducir el **coste de establecer conexiones** (autenticación, creación de proceso, inicialización de cachés).
- **Proteger** al servidor de picos y tormentas de conexiones (por ejemplo, tras un failover).
- Facilitar **operaciones de mantenimiento** (pausar el tráfico durante un switchover, redirigir conexiones).

### 1.3 Importancia y contexto

PostgreSQL usa **un proceso por conexión** (S39D2, S39D3): cada conexión consume memoria (cachés de catálogo, `work_mem` cuando ejecuta), participa en la toma de snapshots y compite por CPU. Con muchas conexiones activas, el rendimiento **empeora** (contención, cambios de contexto, memoria). Las aplicaciones modernas (microservicios, funciones serverless, muchos servidores de aplicación con su propio pool) tienden a abrir muchas conexiones. PgBouncer es la solución más extendida para este problema y una pieza habitual de las arquitecturas de alta disponibilidad (día 1).

---

## 2. Fundamentos y conceptos

### 2.1 Por qué hace falta un pooler

| Problema sin pooler | Efecto |
|---|---|
| Cada conexión es un proceso | Memoria por conexión (varios MB, más con muchas tablas/particiones) |
| Muchas conexiones inactivas | Recursos consumidos sin trabajo; límite `max_connections` |
| Muchas conexiones **activas** simultáneas | Contención de CPU, LWLocks, peor throughput (S39D5) |
| Coste de conexión | Autenticación SCRAM, TLS, creación de proceso: milisegundos por conexión |
| Tormentas de reconexión | Tras un failover, todos los clientes reconectan a la vez |

El número óptimo de conexiones **activas** al servidor suele ser del orden de unas pocas veces el número de núcleos; el número de **clientes** puede ser mucho mayor si la mayor parte del tiempo están inactivos.

### 2.2 Modos de pooling

| Modo | La conexión de servidor se asigna al cliente... | Compatibilidad | Eficiencia |
|---|---|---|---|
| **session** | Durante **toda la sesión** del cliente | Total (como una conexión directa) | Baja: solo reduce el coste de conexión |
| **transaction** | Durante **cada transacción**; al terminarla, vuelve al pool | Limitada: el estado de sesión no se conserva entre transacciones | **Alta**: el modo más usado |
| **statement** | Durante **cada sentencia**; no permite transacciones de varias sentencias | Muy limitada | Máxima; uso muy específico |

### 2.3 Limitaciones del modo transacción

Como un cliente puede usar conexiones de servidor distintas en transacciones sucesivas, no funciona correctamente lo que depende del **estado de la sesión**:

| Funcionalidad | Problema | Alternativa |
|---|---|---|
| `SET` de parámetros de sesión | Se aplican a una conexión de servidor que luego usa otro cliente | `SET LOCAL` dentro de la transacción; parámetros por rol/base de datos; parámetros de inicio que PgBouncer gestiona (`track_extra_parameters` en versiones recientes) |
| **Sentencias preparadas** a nivel de protocolo | La sentencia preparada existe solo en una conexión de servidor | PgBouncer **1.21+** soporta sentencias preparadas a nivel de protocolo con `max_prepared_statements` (las rastrea y las prepara en cada conexión de servidor); `PREPARE` SQL explícito sigue sin estar soportado |
| Tablas temporales | Pertenecen a una conexión de servidor | Crear y usar dentro de la misma transacción (`ON COMMIT DROP`) |
| `LISTEN`/`NOTIFY` | `LISTEN` es de sesión | Usar una conexión directa o modo session para los oyentes |
| *Advisory locks* de sesión | Se quedan en la conexión de servidor | Advisory locks de transacción (`pg_advisory_xact_lock`) |
| Cursores `WITH HOLD` | Sobreviven a la transacción | Evitarlos |
| Variables de sesión, `search_path` cambiado con `SET` | Como `SET` | Configurar por rol o por base de datos |

### 2.4 Conexiones de cliente y de servidor

| Concepto | Descripción |
|---|---|
| **Cliente** | Conexión desde la aplicación a PgBouncer (barata: un descriptor de archivo y algo de memoria) |
| **Servidor** | Conexión de PgBouncer a PostgreSQL (un proceso backend) |
| **Pool** | Conjunto de conexiones de servidor para un par **(base de datos, usuario)** |
| Estados de cliente | `active` (con servidor asignado o pudiendo usarlo), `waiting` (esperando una conexión de servidor libre) |
| Estados de servidor | `active` (en uso), `idle` (libre en el pool), `used` (pendiente de comprobación), `tested`, `login` |

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura del proceso

- PgBouncer es un proceso **monohilo** basado en eventos (*libevent*): muy eficiente, pero usa **un solo núcleo**.
- Para aprovechar varios núcleos se ejecutan **varias instancias** en el mismo puerto con **`so_reuseport`** (1.12+), y desde la 1.19 pueden coordinarse con **peers** para enrutar correctamente las solicitudes de cancelación entre instancias.
- Consumo de memoria muy bajo (kilobytes por conexión de cliente).

### 3.2 Archivo de configuración (`pgbouncer.ini`)

**Sección `[databases]`**: define las bases de datos lógicas que ven los clientes y a qué servidor real apuntan.

**Sección `[pgbouncer]`**: parámetros principales:

| Parámetro | Función |
|---|---|
| `listen_addr`, `listen_port` | Dirección y puerto (habitualmente 6432) |
| **`pool_mode`** | `session`, `transaction`, `statement` (global o por base de datos/usuario) |
| **`max_client_conn`** | Máximo de conexiones de clientes |
| **`default_pool_size`** | Conexiones de servidor por pool (base de datos + usuario) |
| `min_pool_size` | Conexiones de servidor que se mantienen abiertas |
| `reserve_pool_size`, `reserve_pool_timeout` | Conexiones adicionales si los clientes esperan más de cierto tiempo |
| **`max_db_connections`**, `max_user_connections` | Límite total de conexiones de servidor por base de datos/usuario (protege a PostgreSQL) |
| `server_lifetime` | Tiempo máximo de vida de una conexión de servidor (se renueva periódicamente) |
| `server_idle_timeout` | Cierre de conexiones de servidor inactivas |
| `query_wait_timeout` | Tiempo máximo que un cliente espera una conexión de servidor |
| `client_idle_timeout` | Cierre de clientes inactivos |
| `server_reset_query` | Sentencia para limpiar la conexión al devolverla al pool (por defecto `DISCARD ALL`; en modo transacción normalmente no se usa) |
| `server_check_query`, `server_check_delay` | Comprobación de conexiones de servidor antes de reutilizarlas |
| **`auth_type`** | `scram-sha-256` (recomendado), `md5`, `cert`, `hba`... |
| `auth_file` | Archivo con usuarios y verificadores de contraseña |
| **`auth_user`** + **`auth_query`** | Obtener las credenciales de los usuarios consultando PostgreSQL (evita mantener `auth_file` sincronizado) |
| `client_tls_*`, `server_tls_*` | TLS hacia clientes y hacia PostgreSQL |
| `max_prepared_statements` (1.21+) | Soporte de sentencias preparadas de protocolo en modo transacción |
| `admin_users`, `stats_users` | Usuarios con acceso a la consola de administración |
| `so_reuseport`, `peer_id` y sección `[peers]` | Varias instancias en el mismo puerto |

### 3.3 Consola de administración

Conectando a la base de datos especial **`pgbouncer`** con un usuario administrador:

| Comando | Función |
|---|---|
| `SHOW POOLS` | Por pool: clientes activos y en espera, servidores activos e inactivos, tiempo máximo de espera |
| `SHOW STATS` | Transacciones, consultas, bytes, tiempos medios por base de datos |
| `SHOW CLIENTS`, `SHOW SERVERS` | Conexiones individuales |
| `SHOW DATABASES`, `SHOW CONFIG` | Configuración efectiva |
| **`PAUSE [db]`** | Esperar a que terminen las transacciones en curso y no asignar más conexiones de servidor (los clientes quedan en espera) |
| **`RESUME [db]`** | Reanudar |
| `RECONNECT [db]` | Cerrar las conexiones de servidor de forma ordenada al quedar libres (por ejemplo, tras cambiar el destino) |
| `RELOAD` | Releer la configuración |
| `DISABLE`/`ENABLE [db]` | Rechazar/aceptar nuevas conexiones de clientes |
| `KILL [db]` | Cerrar inmediatamente todas las conexiones de un pool |
| `SHUTDOWN` | Detener PgBouncer |

### 3.4 Ubicación en la arquitectura

| Ubicación | Ventajas | Inconvenientes |
|---|---|---|
| **En cada servidor de aplicación** | Sin punto único central; menos saltos; reduce conexiones TCP a la red de base de datos | Muchas instancias; el total de conexiones de servidor = suma de todos los PgBouncer |
| **En cada nodo de base de datos** (delante de su PostgreSQL) | Pocas instancias; control centralizado del número de conexiones al servidor | El balanceador debe enrutar al PgBouncer del nodo correcto (chequeando Patroni) |
| **Capa central dedicada** (varios PgBouncer detrás de un balanceador) | Escalable, independiente | Saltos adicionales; requiere HA propia |
| **HAProxy → PgBouncer → PostgreSQL** | HAProxy elige el nodo; PgBouncer agrupa en cada nodo | Más componentes |
| **PgBouncer → HAProxy → PostgreSQL** | PgBouncer apunta a un endpoint estable | Las conexiones de servidor deben reciclarse tras un failover |

---

## 4. Funcionamiento interno

### 4.1 Ciclo de una transacción en modo transaction

```text
1. El cliente C1 está conectado a PgBouncer (sin conexión de servidor asignada).
2. C1 envía BEGIN / primera sentencia.
3. PgBouncer toma una conexión de servidor libre del pool (db=erp, user=app):
     - si no hay libres y no se alcanzó default_pool_size → abre una nueva;
     - si se alcanzó el límite → C1 espera (waiting) hasta query_wait_timeout.
4. Las sentencias de la transacción se reenvían por esa conexión.
5. COMMIT/ROLLBACK: la conexión de servidor vuelve al pool (idle).
6. La siguiente transacción de C1 puede usar otra conexión de servidor.
```

### 4.2 Autenticación con `auth_query`

1. El cliente se conecta a PgBouncer con usuario y contraseña (SCRAM).
2. Si el usuario no está en `auth_file`, PgBouncer se conecta a PostgreSQL con `auth_user` y ejecuta `auth_query` (normalmente una función `SECURITY DEFINER` que devuelve el verificador de la contraseña desde `pg_shadow`/`pg_authid`).
3. Valida al cliente con ese verificador.
4. Para abrir conexiones de servidor como ese usuario, usa las credenciales derivadas del intercambio SCRAM (en modos compatibles) o las del `auth_file`.

Evita duplicar la gestión de contraseñas en PgBouncer.

### 4.3 PgBouncer durante un switchover o failover

| Situación | Comportamiento / técnica |
|---|---|
| **Switchover planificado** con PgBouncer apuntando a un endpoint (HAProxy/VIP) | `PAUSE` antes del switchover (las transacciones en curso terminan, nuevas quedan en espera) → switchover → `RECONNECT` (si las conexiones de servidor apuntaban al antiguo primario) → `RESUME`. Los clientes solo perciben una pausa breve, sin errores |
| **Failover no planificado** | Las conexiones de servidor al antiguo primario fallan; PgBouncer las cierra y abre nuevas (al endpoint, que ya apunta al nuevo primario); las transacciones en curso fallan y la aplicación reintenta |
| PgBouncer en cada nodo de base de datos | El balanceador deja de enviar tráfico al PgBouncer del nodo que ya no es primario (chequeo a Patroni); conviene que ese PgBouncer cierre sus conexiones (por ejemplo, con un *callback* de Patroni que ejecute `RECONNECT`/`KILL`) |

Patroni permite ejecutar scripts en los cambios de rol (`on_role_change`), útiles para coordinar PgBouncer (día 4).

### 4.4 Cancelación de consultas

Una solicitud de cancelación de PostgreSQL llega por una conexión nueva. PgBouncer debe saber a qué conexión de servidor corresponde: con una sola instancia lo sabe; con varias instancias (`so_reuseport`), la cancelación puede llegar a otra instancia, que la reenvía a la correcta gracias a la configuración de **peers** (1.19+).

---

## 5. Conceptos técnicos importantes

### 5.1 Dimensionamiento

```text
Conexiones de servidor activas útiles ≈ (núcleos × 2..4)   (punto de partida, ajustar con pruebas)
default_pool_size por (db, usuario) × número de pools  ≤ max_db_connections ≤ max_connections de PostgreSQL − reservas
max_client_conn  = número de clientes esperados (puede ser miles)
```

- Si varias instancias de PgBouncer (por ejemplo, una por servidor de aplicación) apuntan al mismo PostgreSQL, **la suma** de sus pools no debe superar la capacidad del servidor.
- Reservar conexiones en PostgreSQL para administración, replicación, backups y monitorización (`superuser_reserved_connections`, `reserved_connections` en PG 16+).
- Vigilar `cl_waiting` y `maxwait` en `SHOW POOLS`: si los clientes esperan, el pool es pequeño **o** las transacciones son lentas (la solución no siempre es ampliar el pool).

### 5.2 Transacciones largas e inactivas

En modo transacción, un cliente con una transacción abierta e inactiva (`idle in transaction`) **retiene** una conexión de servidor, reduciendo el pool para los demás. Usar `idle_in_transaction_session_timeout` en PostgreSQL y revisar el código de la aplicación.

### 5.3 Pools de la aplicación y PgBouncer

| Combinación | Comentario |
|---|---|
| Pool de la aplicación + PgBouncer en modo transacción | Habitual; los pools de la aplicación pueden ser pequeños o grandes sin afectar al servidor |
| Solo pool de la aplicación | Suficiente con pocos servidores de aplicación; con muchos, el total de conexiones crece |
| Serverless / funciones efímeras | PgBouncer (o un pooler gestionado) es casi imprescindible |

### 5.4 Seguridad

- `auth_type = scram-sha-256` y TLS hacia clientes (`client_tls_sslmode`) y hacia el servidor (`server_tls_sslmode`).
- La función de `auth_query` con privilegios mínimos (`SECURITY DEFINER`, acceso solo a lo necesario).
- Acceso a la consola de administración restringido (`admin_users`, `stats_users`).
- PostgreSQL ve la **IP de PgBouncer** como origen: el control de acceso por IP de cliente debe hacerse en PgBouncer (`auth_type = hba` con `auth_hba_file`) o en la red.

### 5.5 Supervisión

| Métrica (`SHOW POOLS` / `SHOW STATS`) | Interpretación |
|---|---|
| `cl_active`, `cl_waiting` | Clientes con o esperando conexión |
| `sv_active`, `sv_idle`, `sv_used` | Conexiones de servidor por estado |
| `maxwait`, `maxwait_us` | Mayor espera de un cliente (alerta si crece) |
| `avg_xact_time`, `avg_query_time`, `avg_wait_time` | Tiempos medios |
| `total_xact_count`, `total_query_count` | Throughput |

Existen exportadores de Prometheus para PgBouncer.

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de PgBouncer en modo transacción

```ini
; /etc/pgbouncer/pgbouncer.ini
[databases]
; base lógica "erp" → endpoint de escritura (HAProxy :5000)
erp     = host=haproxy-vip port=5000 dbname=erp
; base lógica "erp_ro" → endpoint de lectura (HAProxy :5001)
erp_ro  = host=haproxy-vip port=5001 dbname=erp pool_size=40

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
pool_mode = transaction
max_client_conn = 5000
default_pool_size = 30
min_pool_size = 5
reserve_pool_size = 5
reserve_pool_timeout = 3
max_db_connections = 80
server_lifetime = 1800
server_idle_timeout = 300
query_wait_timeout = 30
max_prepared_statements = 200

auth_type = scram-sha-256
auth_user = pgbouncer_auth
auth_query = SELECT usename, passwd FROM pgbouncer.get_auth($1)

client_tls_sslmode = require
client_tls_key_file = /etc/pgbouncer/tls/server.key
client_tls_cert_file = /etc/pgbouncer/tls/server.crt
server_tls_sslmode = verify-full
server_tls_ca_file = /etc/pgbouncer/tls/ca.crt

admin_users = pgbouncer_admin
stats_users = monitor
```

**Qué representa:** hasta 5.000 clientes comparten como máximo 80 conexiones de servidor por base de datos; las lecturas usan un pool mayor sobre el endpoint de réplicas. Autenticación SCRAM obtenida de PostgreSQL, TLS en ambos lados y soporte de sentencias preparadas de protocolo (1.21+).

### 6.2 Función de autenticación en PostgreSQL

```sql
CREATE ROLE pgbouncer_auth LOGIN PASSWORD '********';
CREATE SCHEMA pgbouncer AUTHORIZATION postgres;

CREATE OR REPLACE FUNCTION pgbouncer.get_auth(p_usename text)
RETURNS TABLE (usename name, passwd text)
LANGUAGE sql SECURITY DEFINER SET search_path = pg_catalog AS $$
  SELECT usename, passwd FROM pg_catalog.pg_shadow WHERE usename = p_usename;
$$;

REVOKE ALL ON FUNCTION pgbouncer.get_auth(text) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION pgbouncer.get_auth(text) TO pgbouncer_auth;
```

**Qué representa:** PgBouncer puede validar a cualquier usuario consultando su verificador SCRAM a través de una función con privilegios controlados, sin mantener una copia de las contraseñas. Debe existir en cada base de datos a la que PgBouncer se conecte con `auth_user` (o configurarse `auth_dbname` en versiones recientes).

### 6.3 Estado de los pools

```text
$ psql -h localhost -p 6432 -U pgbouncer_admin pgbouncer -c "SHOW POOLS;"

 database | user | cl_active | cl_waiting | sv_active | sv_idle | sv_used | maxwait | maxwait_us | pool_mode
----------+------+-----------+------------+-----------+---------+---------+---------+------------+-------------
 erp      | app  |      1840 |         62 |        30 |       0 |       0 |       2 |     310442 | transaction
 erp_ro   | app  |       950 |          0 |        12 |      28 |       0 |       0 |          0 | transaction
```

**Interpretación:** en `erp`, las 30 conexiones de servidor están ocupadas y 62 clientes esperan (hasta 2,3 s): el pool está saturado. Antes de ampliarlo, comprobar si las transacciones son lentas (`SHOW STATS`, `pg_stat_activity`) o si hay `idle in transaction`; ampliar el pool sin capacidad en el servidor solo traslada la cola.

### 6.4 Switchover sin errores para la aplicación

```bash
# 1. Pausar: las transacciones en curso terminan; las nuevas esperan
psql -h pgb1 -p 6432 -U pgbouncer_admin pgbouncer -c "PAUSE erp;"

# 2. Switchover con Patroni
patronictl -c /etc/patroni/patroni.yml switchover pg-erp --leader pg1 --candidate pg2 --force

# 3. Renovar conexiones de servidor (HAProxy ya apunta a pg2) y reanudar
psql -h pgb1 -p 6432 -U pgbouncer_admin pgbouncer -c "RECONNECT erp;"
psql -h pgb1 -p 6432 -U pgbouncer_admin pgbouncer -c "RESUME erp;"
```

**Qué representa:** los clientes perciben una espera de unos segundos en lugar de errores de conexión. `PAUSE` debe tener en cuenta `query_wait_timeout`: si la pausa dura más, los clientes en espera reciben error. Con varias instancias de PgBouncer, la operación se realiza en todas.

### 6.5 Varias instancias en el mismo puerto

```ini
; pgbouncer-1.ini (y pgbouncer-2.ini con peer_id = 2)
[pgbouncer]
so_reuseport = 1
peer_id = 1
unix_socket_dir = /run/pgbouncer-1

[peers]
1 = host=/run/pgbouncer-1
2 = host=/run/pgbouncer-2
```

**Qué representa:** dos procesos PgBouncer escuchan en el mismo puerto (el kernel reparte las conexiones) para usar dos núcleos; los peers permiten que las cancelaciones lleguen a la instancia correcta (1.19+). La configuración exacta de peers y sockets depende de la versión.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL + PgBouncer | Oracle |
|---|---|---|
| Modelo de procesos | Proceso por conexión | Proceso por conexión (dedicated server) u opción de **shared server** |
| Pooling en el servidor | Externo (PgBouncer) | **DRCP** (*Database Resident Connection Pooling*), integrado |
| Pooling en el cliente | Pools de la aplicación | UCP, OCI session pool, ODP.NET |
| Modo de multiplexación | session / transaction / statement | DRCP: sesiones asignadas por petición; *shared server*: despachadores |
| Coordinación con HA | `PAUSE`/`RESUME`, callbacks de Patroni | FAN + pools, drenaje de servicios |

---

## 8. Enfoque profesional DBA

- **Usar PgBouncer** (u otro pooler) cuando el número de clientes supere lo que PostgreSQL gestiona eficientemente.
- **Elegir el modo de pooling** según la aplicación; para modo transacción, revisar el uso de estado de sesión (`SET`, tablas temporales, advisory locks, `LISTEN`) y las sentencias preparadas.
- **Dimensionar pools** según la capacidad del servidor (núcleos, memoria), no según el número de clientes; controlar el total entre instancias.
- **Ubicar PgBouncer** sin crear un punto único de fallo y coherentemente con el enrutamiento (HAProxy/Patroni).
- **Integrarlo en los procedimientos** de switchover (`PAUSE`/`RECONNECT`/`RESUME`) y de failover (callbacks).
- **Asegurar** la autenticación (SCRAM, `auth_query`) y el cifrado.
- **Supervisar** esperas, saturación de pools y tiempos de transacción.

---

## 9. Consideraciones técnicas

- **El modo transacción** rompe funcionalidades basadas en el estado de sesión.
- **PgBouncer es monohilo**: con mucha carga, varias instancias (`so_reuseport`).
- **Ampliar pools** no soluciona transacciones lentas o bloqueadas.
- **`idle in transaction`** retiene conexiones de servidor.
- **Varias instancias** multiplican el total de conexiones al servidor.
- **PostgreSQL ve la IP de PgBouncer**, no la del cliente.
- **Las funcionalidades** (sentencias preparadas de protocolo, peers, nuevos parámetros de autenticación) dependen de la versión de PgBouncer.

---

## 10. Resumen conceptual

- **PgBouncer** es un pooler ligero que reutiliza un número reducido de **conexiones de servidor** para muchos **clientes**, mitigando el coste del modelo de un proceso por conexión.
- Modos: **session** (compatible, poco ahorro), **transaction** (el más usado, con limitaciones de estado de sesión) y **statement**.
- Parámetros clave: `pool_mode`, `max_client_conn`, `default_pool_size`, `max_db_connections`, `server_lifetime`, `query_wait_timeout`, `auth_type`/`auth_query`, TLS, `max_prepared_statements`.
- **Consola de administración**: `SHOW POOLS/STATS/CLIENTS/SERVERS`, **`PAUSE`/`RESUME`/`RECONNECT`**, `RELOAD`.
- Monohilo: escalar con **varias instancias** y `so_reuseport` (+ peers).
- Se integra en la HA mediante su ubicación, los procedimientos de switchover y los callbacks de failover.

---

## 11. Referencias y documentación

- [PgBouncer — Documentación oficial](https://www.pgbouncer.org/)
- [PgBouncer — Configuration (pgbouncer.ini)](https://www.pgbouncer.org/config.html)
- [PgBouncer — Usage (consola de administración)](https://www.pgbouncer.org/usage.html)
- [PgBouncer — Features (compatibilidad de los modos de pooling)](https://www.pgbouncer.org/features.html)
- [PgBouncer — Changelog](https://www.pgbouncer.org/changelog.html)
- [PostgreSQL — Connections and Authentication (max_connections, reserved_connections)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [Patroni — Callbacks](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- [Oracle Database Administrator's Guide — Database Resident Connection Pooling](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/) (referencia comparativa)

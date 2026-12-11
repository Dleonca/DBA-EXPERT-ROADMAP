# Gestión operativa de conexiones en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** los fundamentos de las conexiones —un proceso por conexión, parámetros de escucha, `max_connections`, ciclo de vida, `pg_hba.conf`, *pools* y sus modos, dimensionamiento inicial y errores frecuentes— se estudiaron en [S15D3](S15D3_CONEXIONES.md); la autenticación, en [S16D4](S16D4_PG_HBA_CONF.md) y [S16D5](S16D5_AUTENTICACION_SSL.md); las sesiones, en [S22D3](S22D3_SESIONES.md). Este documento trata las conexiones como **recurso operativo**: el **coste** real de cada conexión; las **conexiones reservadas** (`superuser_reserved_connections`, `reserved_connections` y `pg_use_reserved_connections`); los **límites por base y rol**; la **saturación** y las **tormentas de conexiones**; el **comportamiento de los clientes** (reintentos, validación, vida máxima, *pools* de aplicación); la **operación de PgBouncer** (consola de administración, métricas, `PAUSE`/`RESUME`, recarga y reinicio sin cortes); las **conexiones muertas** y los *keepalives* TCP; las cadenas de conexión con **varios servidores** (`target_session_attrs`, `load_balance_hosts`); el **drenaje** de conexiones para mantenimientos; y el **monitoreo** y la planificación de capacidad. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**; **PgBouncer** 1.2x.

---

## 1. Introducción

En producción, las conexiones son un recurso **limitado y costoso** que se agota de formas bruscas:

- Una aplicación que se despliega con más instancias multiplica sus *pools* y supera `max_connections`.
- Una ralentización de la base hace que las consultas tarden más, los *pools* abren más conexiones, la carga aumenta y la base se ralentiza aún más (**efecto en cascada**).
- Tras un reinicio o una conmutación, todos los clientes se reconectan a la vez (**tormenta de conexiones**).
- Un cortafuegos corta silenciosamente las conexiones inactivas y las aplicaciones descubren el problema al usarlas.
- El DBA no puede entrar a diagnosticar porque no quedan conexiones libres.

La gestión operativa de las conexiones consiste en **controlar el total** que llega al servidor, **reservar** acceso para la administración, **detectar** a tiempo la saturación y **coordinar** con los equipos de aplicaciones el comportamiento de sus *pools*.

---

## 2. Fundamentos y conceptos

### 2.1. Coste de una conexión

| Recurso | Coste |
| --- | --- |
| Creación | `fork()` del proceso, autenticación (SCRAM es deliberadamente costoso), negociación TLS, carga de cachés del catálogo: del orden de milisegundos a decenas de milisegundos |
| **Memoria** | Memoria privada del proceso (cachés de catálogo y de planes, contextos de memoria) que crece con el número de objetos usados: desde unos pocos MB hasta decenas o cientos en bases con muchos objetos; más `work_mem` durante las consultas |
| **Memoria compartida** | Estructuras por conexión dimensionadas con `max_connections` (bloqueos, estado de procesos) |
| CPU | Cambios de contexto entre procesos; las instantáneas de MVCC recorren el estado de todas las conexiones (muy optimizado desde PostgreSQL 14, pero no gratuito) |
| Contención | Muchas sesiones **activas** compiten por CPU, `LWLock` y E/S: el rendimiento total cae a partir de cierto número ([S15D3](S15D3_CONEXIONES.md), sección 2.2) |

La conclusión operativa es doble: **reutilizar** conexiones (*pools*) y **limitar** las activas simultáneas.

### 2.2. Conexiones reservadas

| Parámetro | Reserva para | Versión |
| --- | --- | --- |
| **`superuser_reserved_connections`** (por defecto 3) | Superusuarios | — |
| **`reserved_connections`** (por defecto 0) | Roles miembros de **`pg_use_reserved_connections`** | 16+ |

| Situación | Conexiones disponibles para usuarios normales |
| --- | --- |
| `max_connections = 200`, `superuser_reserved_connections = 3`, `reserved_connections = 5` | 192 |
| Al llegar a 192 | Mensaje `remaining connection slots are reserved for roles with privileges of the "pg_use_reserved_connections" role` |

`reserved_connections` permite que el **monitoreo** y los **operadores** (sin ser superusuarios) puedan conectarse cuando el servidor está saturado, que es precisamente cuando más se necesitan.

### 2.3. Límites por base y por rol

| Límite | Sentencia | Vista |
| --- | --- | --- |
| Por base | `ALTER DATABASE ventas CONNECTION LIMIT 150` | `pg_database.datconnlimit` |
| Por rol | `ALTER ROLE informes CONNECTION LIMIT 20` | `pg_roles.rolconnlimit` |
| Impedir conexiones a una base | `ALTER DATABASE ventas ALLOW_CONNECTIONS false` | `pg_database.datallowconn` |

Los límites por rol **protegen** al resto de usuarios de una aplicación o un usuario de informes que abre conexiones sin control. No se aplican a los superusuarios.

### 2.4. Comportamiento de los *pools* de la aplicación

| Parámetro (nombres genéricos; varían por biblioteca) | Recomendación |
| --- | --- |
| **Tamaño máximo** | Basado en la concurrencia útil, no en el número de usuarios; la suma de todas las instancias debe caber en el servidor |
| Tamaño mínimo / inactivas | Moderado: conexiones inactivas permanentes consumen memoria |
| **Tiempo de espera para obtener una conexión** | Finito: mejor fallar rápido que acumular peticiones |
| **Vida máxima** (`maxLifetime`) | Reciclar conexiones periódicamente (por ejemplo, 30–60 min), por debajo de cualquier corte de red intermedio |
| **Validación** | Comprobar la conexión antes de usarla o periódicamente (`isValid`, consulta ligera) |
| Tiempo de inactividad | Por debajo de `idle_session_timeout` si este se usa |
| **Reintentos con espera exponencial y aleatoria** (*backoff* con *jitter*) | Evitar tormentas de reconexión tras un reinicio o una conmutación |
| `application_name` | Siempre ([S22D3](S22D3_SESIONES.md)) |

En arquitecturas con muchas instancias (microservicios, contenedores con autoescalado), los *pools* de la aplicación no bastan: hace falta un ***pool* central** (PgBouncer u otro) o límites por rol.

### 2.5. Conexiones muertas y *keepalives*

| Problema | Mecanismo |
| --- | --- |
| Cliente desaparecido (caída, red) con la sesión del servidor abierta | **`tcp_keepalives_idle`**, `tcp_keepalives_interval`, `tcp_keepalives_count` (servidor): el SO detecta la conexión muerta y PostgreSQL termina la sesión |
| Envío de datos a un cliente que no responde | `tcp_user_timeout` (servidor y cliente) |
| Cliente desaparecido durante una consulta larga | `client_connection_check_interval` (14+) ([S22D3](S22D3_SESIONES.md)) |
| Cortafuegos o balanceadores que cortan conexiones inactivas | *Keepalives* con intervalo inferior a su tiempo de inactividad, o vida máxima de las conexiones en el *pool* |
| Lado cliente (libpq) | Parámetros `keepalives`, `keepalives_idle`, `keepalives_interval`, `keepalives_count`, `tcp_user_timeout`, `connect_timeout` |

Sin *keepalives*, una sesión huérfana puede permanecer días ocupando una conexión y, si estaba en una transacción, reteniendo bloqueos y el horizonte de *vacuum*.

### 2.6. Cadenas de conexión con varios servidores

| Parámetro de libpq | Efecto | Versión |
| --- | --- | --- |
| `host=db1,db2,db3` | Prueba los servidores en orden hasta conectar | 10+ |
| **`target_session_attrs`** | `read-write` (solo el primario), `read-only`, `primary`, `standby`, `prefer-standby`, `any` | 14+ (valores ampliados) |
| **`load_balance_hosts=random`** | Reparte las conexiones entre los servidores de la lista | 16+ |
| `connect_timeout` | Tiempo por intento | — |

Permite a las aplicaciones encontrar el **primario** tras una conmutación sin cambiar la configuración; otros controladores (JDBC: `targetServerType`) ofrecen opciones equivalentes. Alternativas: una dirección IP virtual, un registro DNS gestionado, un *proxy* (HAProxy con comprobaciones, PgBouncer) o el servicio de la plataforma en la nube.

---

## 3. Arquitectura y componentes

### 3.1. Operación de PgBouncer

| Comando de la consola de administración (`psql -p 6432 pgbouncer`) | Uso |
| --- | --- |
| **`SHOW POOLS`** | Por base y usuario: `cl_active` (clientes con conexión del servidor asignada), **`cl_waiting`** (clientes esperando una), `sv_active`, `sv_idle`, `sv_used`, **`maxwait`** (espera más larga) |
| **`SHOW STATS`** / `SHOW STATS_TOTALS` | Transacciones, consultas, bytes, tiempos medios de transacción, consulta y **espera** |
| `SHOW CLIENTS`, `SHOW SERVERS` | Conexiones individuales |
| `SHOW DATABASES`, `SHOW CONFIG` | Configuración |
| **`PAUSE [db]`** | Espera a que terminen las transacciones en curso y deja de asignar conexiones (los clientes esperan): mantenimiento breve, conmutación |
| `RESUME [db]` | Reanuda |
| `DISABLE db` / `ENABLE db` | Rechaza nuevas conexiones de clientes |
| `RECONNECT [db]` | Recicla las conexiones del servidor (por ejemplo, tras cambiar el destino) |
| `KILL db` | Corta inmediatamente |
| **`RELOAD`** | Relee la configuración |
| `SHUTDOWN` | Detiene PgBouncer (con variantes de espera en versiones recientes) |

| Indicador | Interpretación |
| --- | --- |
| `cl_waiting` > 0 de forma sostenida y `maxwait` creciente | El *pool* es pequeño **o** la base está lenta (las transacciones tardan más y retienen las conexiones) |
| `sv_active` = `pool_size` | El *pool* está agotado |
| Tiempo medio de transacción creciente | Problema en la base o transacciones largas de la aplicación |
| Muchos `sv_idle` | *Pool* sobredimensionado |

Reinicio sin cortes: PgBouncer admite **reinicio en línea** (`-R`, desaconsejado en versiones recientes) y, desde 1.19, varios procesos escuchando en el mismo puerto con `so_reuseport`, lo que permite reemplazar procesos de forma escalonada (confirmar en la versión instalada).

### 3.2. Métricas de conexiones para el monitoreo

| Métrica | Fuente | Umbral orientativo |
| --- | --- | --- |
| Conexiones totales frente a disponibles | `count(*)` en `pg_stat_activity` (clientes) frente a `max_connections − reservadas` | Advertencia al 80 %, crítico al 90 % |
| Conexiones por estado | `pg_stat_activity.state` | Crecimiento de `active` o de `idle in transaction` |
| Conexiones por aplicación, rol y origen | `application_name`, `usename`, `client_addr` | Cambios bruscos |
| Tasa de nuevas conexiones | `pg_stat_database.sessions` (14+) como diferencia; registros con `log_connections` | Picos (tormentas, aplicaciones sin *pool*) |
| Sesiones abandonadas, terminadas, fallidas | `sessions_abandoned`, `sessions_killed`, `sessions_fatal` (14+) | Aumentos |
| Rechazos | Registro (`too many clients`, `remaining connection slots`) | Cualquiera |
| Espera en el *pool* | PgBouncer `cl_waiting`, `maxwait`; métricas de la aplicación | Sostenida |
| Antigüedad de las conexiones | `now() - backend_start` | Conexiones de días: falta de vida máxima en el *pool* |

---

## 4. Funcionamiento interno

### 4.1. Anatomía de un efecto en cascada

```text
1. Una consulta empieza a ir lenta (plan cambiado, bloqueo, E/S saturada)
2. Las transacciones tardan más ──► el pool de la aplicación necesita más conexiones a la vez
3. El pool abre conexiones nuevas (hasta su máximo; en todas las instancias)
4. Más sesiones activas ──► más contención de CPU, LWLock, E/S ──► todo va más lento
5. Se alcanza max_connections ──► errores de conexión en todas las aplicaciones
6. Las aplicaciones reintentan sin espera ──► tormenta de conexiones
```

Mitigaciones en cada punto: *pool* central con un número fijo de conexiones al servidor (el exceso **espera** en el *pool* en lugar de entrar en la base), `statement_timeout` por rol, límites por rol, reintentos con espera exponencial, conexiones reservadas para el diagnóstico.

### 4.2. Tormenta de reconexión tras un reinicio

Al reiniciar el servidor (o conmutar a una réplica), cientos de clientes se conectan simultáneamente: cada conexión cuesta un proceso, una autenticación SCRAM y una negociación TLS, y las cachés están frías. Con un *pool* central, el servidor solo recibe las conexiones del *pool*, que se abren de forma controlada; sin él, conviene que los clientes reintenten con *jitter* y que el servidor tenga margen de CPU.

---

## 5. Conceptos técnicos importantes

### 5.1. Drenaje de conexiones para mantenimientos

| Objetivo | Técnica |
| --- | --- |
| Impedir conexiones nuevas a una base | `ALTER DATABASE ventas ALLOW_CONNECTIONS false` (y terminar las existentes) |
| Impedir conexiones de ciertos usuarios u orígenes | Regla `reject` en `pg_hba.conf` + `pg_reload_conf()` ([S16D4](S16D4_PG_HBA_CONF.md)) |
| Mantenimiento breve sin errores en las aplicaciones | PgBouncer `PAUSE` → operación → `RESUME` |
| Cambiar el servidor de destino | PgBouncer: modificar `[databases]`, `RELOAD`, `RECONNECT` (o `PAUSE`/`RESUME`) |
| Terminar las sesiones restantes | `pg_terminate_backend` por base o aplicación ([S22D3](S22D3_SESIONES.md)) |
| Parada del servidor | Modo *fast* de `pg_ctl` ([S14D4](S14D4_PG_CTL_SYSTEMD.md)) |

### 5.2. Planificación de capacidad

| Paso | Detalle |
| --- | --- |
| Inventario de consumidores | Aplicaciones (instancias × tamaño de *pool*), *pools* centrales, monitoreo, copias, replicación, DBA |
| Concurrencia activa real | Muestreo de `state = 'active'` en las horas punta |
| Margen | Para despliegues (instancias nuevas antes de retirar las antiguas), conmutaciones y diagnóstico |
| Memoria | Memoria por conexión × conexiones + `shared_buffers` + `work_mem` en el peor caso ([S15D2](S15D2_MEMORIA.md)) |
| Revisión | Ante cada cambio de arquitectura de las aplicaciones (autoescalado, nuevos servicios) |

### 5.3. Conexiones en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Modelo | Un proceso por conexión | Servidor dedicado (proceso o hilo) o compartido (*shared server*) |
| *Pool* en el servidor | No nativo (PgBouncer externo) | **DRCP** (*Database Resident Connection Pooling*), *shared server* |
| Límite | `max_connections` | `PROCESSES`, `SESSIONS` ([S19D2](S19D2_PARAMETROS.md)) |
| Reservas para administración | `superuser_reserved_connections`, `reserved_connections` | Conexión `SYSDBA` (y *listener* con límites de tasa) |
| Límite por usuario | `CONNECTION LIMIT` | `SESSIONS_PER_USER` del perfil ([S21D4](S21D4_PROFILES.md)) |
| Conmutación transparente | `target_session_attrs`, *proxies* | Servicios, FAN, Application Continuity |
| Detección de conexiones muertas | *Keepalives* TCP | `SQLNET.EXPIRE_TIME` (DCD) |

---

## 6. Ejemplos ilustrativos

### 6.1. Uso de conexiones frente al límite

```sql
SELECT current_setting('max_connections')::int                       AS max_conexiones,
       current_setting('superuser_reserved_connections')::int        AS reserva_super,
       current_setting('reserved_connections')::int                  AS reserva_roles,
       COUNT(*) FILTER (WHERE backend_type = 'client backend')       AS conexiones_cliente,
       ROUND(100.0 * COUNT(*) FILTER (WHERE backend_type = 'client backend')
             / (current_setting('max_connections')::int
                - current_setting('superuser_reserved_connections')::int
                - current_setting('reserved_connections')::int), 1)  AS pct_usado
FROM   pg_stat_activity;
```

### 6.2. Conexiones por aplicación, rol y estado

```sql
SELECT application_name, usename, client_addr, state, COUNT(*) AS conexiones,
       MAX(now() - backend_start) AS conexion_mas_antigua
FROM   pg_stat_activity
WHERE  backend_type = 'client backend'
GROUP  BY 1, 2, 3, 4
ORDER  BY conexiones DESC;
```

### 6.3. Reserva para el monitoreo y límites por rol

```sql
ALTER SYSTEM SET reserved_connections = 5;          -- requiere reinicio
GRANT pg_use_reserved_connections TO monitor;
GRANT pg_use_reserved_connections TO operador_dba;

ALTER ROLE informes  CONNECTION LIMIT 20;
ALTER ROLE app_batch CONNECTION LIMIT 10;
```

### 6.4. *Keepalives* en el servidor

```ini
# postgresql.conf (orientativo)
tcp_keepalives_idle = 300          # primer sondeo tras 5 min de inactividad
tcp_keepalives_interval = 30
tcp_keepalives_count = 4           # conexión muerta tras unos 7 min sin respuesta
tcp_user_timeout = 60000           # ms
client_connection_check_interval = 10s
```

### 6.5. Cadena de conexión que busca el primario

```text
postgresql://app_user@db1.interno:5432,db2.interno:5432,db3.interno:5432/erp?target_session_attrs=read-write&connect_timeout=5&application_name=erp-api
```

Para lecturas que pueden ir a las réplicas:

```text
postgresql://informes@db1.interno,db2.interno,db3.interno/erp?target_session_attrs=prefer-standby&load_balance_hosts=random
```

Las credenciales no van en la cadena: se obtienen de `.pgpass`, de variables de entorno gestionadas o de un almacén de secretos.

### 6.6. Estado de PgBouncer

```text
$ psql -h 10.0.2.15 -p 6432 -U pgbouncer_admin pgbouncer -c "SHOW POOLS;"
 database |   user   | cl_active | cl_waiting | sv_active | sv_idle | sv_used | maxwait | pool_mode
----------+----------+-----------+------------+-----------+---------+---------+---------+-------------
 erp      | app_user |       312 |         48 |        40 |       0 |       0 |       3 | transaction
```

Lectura: el *pool* de 40 conexiones está agotado (`sv_active = 40`) y 48 clientes esperan hasta 3 segundos. Antes de ampliar el *pool*, se comprueba en la base por qué las transacciones tardan (sesiones activas, esperas, consultas en `pg_stat_statements`): ampliar el *pool* ante una base lenta agrava el problema.

### 6.7. Mantenimiento breve con `PAUSE`

```text
pgbouncer=# PAUSE erp;        -- espera a que terminen las transacciones en curso
-- ... operación breve en el servidor (por ejemplo, reinicio para cambiar un parámetro) ...
pgbouncer=# RESUME erp;
```

Los clientes ven una pausa, no errores, siempre que la operación dure menos que sus tiempos de espera.

### 6.8. Tasa de conexiones nuevas (14+)

```sql
SELECT datname, sessions, sessions_abandoned, sessions_fatal, sessions_killed,
       ROUND(session_time / 1000 / NULLIF(sessions, 0), 1) AS duracion_media_s
FROM   pg_stat_database WHERE datname IS NOT NULL;
```

Una duración media de sesión de pocos segundos con muchas sesiones indica clientes que **no usan *pool*** (se conectan por cada operación).

---

## 7. Enfoque profesional DBA

- **Controlar el total de conexiones** que llegan al servidor con *pools* centrales y límites por rol, en lugar de aumentar `max_connections`.
- **Reservar conexiones** para el monitoreo y los operadores (`reserved_connections`, `pg_use_reserved_connections`).
- **Acordar con los equipos de aplicaciones** el comportamiento de sus *pools*: tamaño, vida máxima, validación, reintentos con *jitter*, `application_name`.
- **Configurar *keepalives*** y tiempos de usuario TCP para eliminar conexiones huérfanas.
- **Operar PgBouncer**: interpretar `SHOW POOLS`/`SHOW STATS`, usar `PAUSE`/`RESUME`, `RELOAD` y `RECONNECT` en mantenimientos y conmutaciones.
- **Usar cadenas de conexión con varios servidores** o *proxies* para las conmutaciones.
- **Vigilar** el uso frente al límite, la tasa de conexiones nuevas, las esperas en el *pool* y los rechazos.
- **Planificar la capacidad** de conexiones con cada cambio de arquitectura.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aumentar `max_connections` ante errores de conexión | Más contención y memoria; el problema real persiste | *Pool* central, límites, análisis de la lentitud |
| Ampliar el *pool* cuando la base está lenta | Efecto en cascada | Diagnosticar primero |
| Sin conexiones reservadas para el monitoreo | Ceguera en el peor momento | `reserved_connections` |
| Clientes sin *pool* (una conexión por operación) | Coste de creación, SCRAM y TLS continuo | *Pool* en la aplicación o PgBouncer |
| Reintentos inmediatos e ilimitados | Tormentas de conexión | Espera exponencial con *jitter* |
| Cortafuegos que cortan conexiones inactivas | Errores intermitentes en la aplicación | *Keepalives*, vida máxima, validación |
| Autoescalado de la aplicación sin límite | Agotamiento del servidor | Límites por rol, *pool* central |
| `PAUSE` con transacciones largas en curso | La pausa no se completa | Revisar antes las sesiones activas |
| Conexiones de días en el *pool* | Memoria de cachés creciente | Vida máxima (`server_lifetime`, `maxLifetime`) |
| Credenciales en las cadenas de conexión | Exposición | `.pgpass`, secretos gestionados |

---

## 9. Resumen conceptual

- Cada conexión cuesta **creación** (proceso, autenticación, TLS), **memoria** privada y compartida, y **contención** cuando está activa: hay que reutilizarlas y limitar las simultáneas.
- **`superuser_reserved_connections`** y **`reserved_connections`** (16+, con **`pg_use_reserved_connections`**) garantizan acceso de administración y monitoreo con el servidor saturado; **`CONNECTION LIMIT`** por base y rol protege de consumidores descontrolados.
- Los *pools* de las aplicaciones deben tener tamaño acotado, **vida máxima**, **validación** y **reintentos con espera exponencial**; con muchas instancias, un ***pool* central** controla el total.
- PgBouncer se opera con su consola: **`SHOW POOLS`** (`cl_waiting`, `maxwait`), `SHOW STATS`, **`PAUSE`/`RESUME`**, `RELOAD`, `RECONNECT`.
- Los ***keepalives*** TCP, `tcp_user_timeout` y `client_connection_check_interval` eliminan conexiones huérfanas; las cadenas con varios servidores (**`target_session_attrs`**, `load_balance_hosts`) facilitan las conmutaciones.
- La saturación suele ser un **efecto en cascada** de una base lenta: se combate limitando la entrada y diagnosticando la lentitud, no aumentando `max_connections`.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Connections and Authentication (`max_connections`, `reserved_connections`, *keepalives*)](https://www.postgresql.org/docs/17/runtime-config-connection.html)
- [PostgreSQL 17 — Predefined Roles (`pg_use_reserved_connections`)](https://www.postgresql.org/docs/17/predefined-roles.html)
- [PostgreSQL 17 — libpq: Connection Strings (`target_session_attrs`, `load_balance_hosts`, *keepalives*)](https://www.postgresql.org/docs/17/libpq-connect.html)
- [PostgreSQL 17 — ALTER DATABASE](https://www.postgresql.org/docs/17/sql-alterdatabase.html) y [ALTER ROLE](https://www.postgresql.org/docs/17/sql-alterrole.html)
- [PgBouncer — Usage (consola de administración)](https://www.pgbouncer.org/usage.html) y [Configuration](https://www.pgbouncer.org/config.html)

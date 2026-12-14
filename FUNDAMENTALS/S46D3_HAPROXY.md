# Semana 46 · Día 3 — Replicación y alta disponibilidad: HAProxy

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** HAProxy como punto de acceso a un clúster PostgreSQL con Patroni
> **Tecnologías:** HAProxy 2.x/3.x (proyecto de código abierto) con Patroni y PostgreSQL 16/17/18. No forma parte de PostgreSQL: sus directivas deben contrastarse con la documentación de la versión instalada.

---

## 1. Introducción

### 1.1 Definición

**HAProxy** (*High Availability Proxy*) es un **balanceador de carga y proxy** de alto rendimiento para TCP y HTTP. En una arquitectura PostgreSQL con Patroni se utiliza en **modo TCP** como **punto de acceso único** para las aplicaciones: recibe las conexiones y las reenvía al nodo PostgreSQL adecuado (el primario para escrituras, réplicas para lecturas), decidiendo cuál es cuál mediante **chequeos de salud** contra la **API REST de Patroni**.

### 1.2 Propósito

- **Ocultar la topología** a las aplicaciones: se conectan siempre a la misma dirección, sin saber qué nodo es el primario.
- **Redirigir automáticamente** el tráfico tras un failover o switchover.
- **Separar** tráfico de escritura (primario) y de lectura (réplicas).
- **Repartir** las lecturas entre réplicas.
- **Aislar** nodos degradados (por ejemplo, réplicas con mucho retraso).

### 1.3 Importancia y contexto

El failover automático (Patroni, día 1) es inútil si las aplicaciones siguen conectándose al servidor caído. El mecanismo de **enrutamiento** es la pieza que completa la alta disponibilidad desde el punto de vista del cliente. HAProxy es la opción más extendida junto a Patroni, aunque no la única (cadenas de conexión multi-host, IP virtuales, PgBouncer, servicios de Kubernetes). Esta lección estudia su funcionamiento, configuración y riesgos, incluido el de que el propio HAProxy sea un punto único de fallo.

---

## 2. Fundamentos y conceptos

### 2.1 Proxy TCP (capa 4)

PostgreSQL usa su propio protocolo sobre TCP. En **modo TCP**, HAProxy:

- Acepta la conexión del cliente.
- Elige un servidor del *backend* según el algoritmo y los chequeos de salud.
- Abre una conexión al servidor elegido y **retransmite los bytes** en ambos sentidos, sin interpretar el protocolo PostgreSQL.

Consecuencias:

- HAProxy **no sabe** si una consulta es de lectura o escritura: la separación se hace por **puerto** (un puerto para escrituras, otro para lecturas) y es la aplicación la que elige a cuál conectarse.
- La **autenticación** y el **cifrado TLS** de PostgreSQL pasan de extremo a extremo (cliente ↔ PostgreSQL).
- PostgreSQL ve como dirección del cliente la **IP de HAProxy** (salvo configuraciones con *PROXY protocol*, que PostgreSQL no soporta de forma nativa).

### 2.2 Chequeos de salud contra Patroni

En lugar de comprobar solo si el puerto 5432 responde (lo que haría que el antiguo primario o una réplica parecieran válidos), HAProxy consulta la **API REST de Patroni** (puerto 8008):

| Backend | Chequeo | Servidores "UP" |
|---|---|---|
| Escrituras | `GET /primary` → 200 | Solo el nodo con la **clave de líder** en el DCS |
| Lecturas | `GET /replica` → 200 | Réplicas sanas (sin `noloadbalance`) |
| Lecturas con frescura | `GET /replica?lag=16MB` → 200 | Réplicas con retraso inferior |
| Lecturas (incluyendo primario) | `GET /read-only` → 200 | Primario y réplicas |

Así, la decisión de enrutamiento se basa en **la misma fuente de verdad** que usa Patroni (el DCS), lo que reduce el riesgo de enviar escrituras a un nodo que ya no es primario.

### 2.3 Estructura de la configuración

| Sección | Función |
|---|---|
| `global` | Parámetros del proceso (máximo de conexiones, logs, usuario) |
| `defaults` | Valores por defecto (modo, timeouts, reintentos) |
| `frontend` | Dónde escucha (dirección/puerto) |
| `backend` | Conjunto de servidores y cómo se eligen y comprueban |
| `listen` | Combinación de frontend + backend en un bloque |
| Página de **estadísticas** | Estado de servidores y conexiones (HTTP) |

### 2.4 Algoritmos de balanceo

| Algoritmo | Comportamiento | Uso típico |
|---|---|---|
| `roundrobin` | Rotación entre servidores (con pesos) | Lecturas |
| `leastconn` | Al servidor con menos conexiones activas | Lecturas con conexiones de duración variable (recomendado para bases de datos) |
| `first` | Al primer servidor disponible | Escrituras (solo hay uno disponible) |
| `source` | Por hash de la IP del cliente | Afinidad de sesión |

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura típica

```text
                Aplicaciones
          escrituras │     │ lecturas
             :5000   ▼     ▼  :5001
        ┌──────────────────────────────┐
        │ HAProxy (x2) + VIP keepalived│
        │   listen primary  → /primary │
        │   listen replicas → /replica │
        └──────┬─────────┬─────────┬───┘
     chequeos  │ :8008   │ :8008   │ :8008
     conexión  │ :5432   │ :5432   │ :5432
               ▼         ▼         ▼
            pg1 (L)    pg2 (R)   pg3 (R)
             Patroni + PostgreSQL en cada nodo
```

### 3.2 Parámetros de chequeo y comportamiento ante cambios

| Directiva | Función |
|---|---|
| `option httpchk` + `http-check send meth GET uri /primary` (o la sintaxis `option httpchk GET /primary` de versiones anteriores) | Chequeo HTTP |
| `http-check expect status 200` | Respuesta esperada |
| `default-server inter 3s fall 3 rise 2` | Chequear cada 3 s; marcar caído tras 3 fallos, activo tras 2 éxitos |
| `port 8008` / `check port 8008` | Puerto del chequeo distinto del de tráfico |
| **`on-marked-down shutdown-sessions`** | Al marcar un servidor como caído, **cerrar** sus conexiones existentes |
| `timeout connect`, `timeout client`, `timeout server` | Tiempos de conexión e inactividad |
| `timeout check` | Tiempo máximo de cada chequeo |

**`on-marked-down shutdown-sessions`** es esencial en el backend de escrituras: sin él, las conexiones ya abiertas al antiguo primario **permanecen** tras un switchover, y la aplicación seguiría enviando escrituras a un nodo que ya es réplica (recibiría errores de solo lectura) o, en el peor caso, a un primario aislado.

### 3.3 Timeouts y conexiones de larga duración

Las conexiones a bases de datos suelen ser **persistentes** (pools de conexiones de la aplicación) y pueden estar **inactivas** largos periodos. Si `timeout client`/`timeout server` son cortos, HAProxy cortará conexiones inactivas, generando errores en la aplicación. Se fijan valores acordes al comportamiento del pool (por ejemplo, 30 min) o se usan *keepalives* TCP.

### 3.4 Alta disponibilidad del propio HAProxy

Un único HAProxy es un **punto único de fallo**. Alternativas:

| Patrón | Funcionamiento |
|---|---|
| **Dos HAProxy + keepalived (VRRP)** | Una **IP virtual** (VIP) flota entre dos instancias; si una cae, la otra asume la VIP |
| **HAProxy en cada servidor de aplicación** | Cada aplicación usa su HAProxy local (`localhost`); no hay punto único central |
| **Balanceador de la plataforma** (nube, F5...) | El balanceador gestionado reenvía a varias instancias de HAProxy o directamente a los nodos con chequeos HTTP a Patroni |

### 3.5 Alternativas a HAProxy

| Alternativa | Funcionamiento | Consideraciones |
|---|---|---|
| **Cadenas multi-host de libpq** | `host=pg1,pg2,pg3 target_session_attrs=read-write` (PG 10+); `prefer-standby`, `standby`, `read-only` (PG 14+); `load_balance_hosts=random` (PG 16+) | Sin componente adicional; el cliente prueba los hosts hasta encontrar uno que cumpla; requiere drivers basados en libpq o con soporte equivalente (JDBC tiene `targetServerType`) |
| **IP virtual gestionada** (por ejemplo, `vip-manager` leyendo el DCS) | La VIP se asigna al nodo líder | Solo un endpoint de escritura; requiere red que permita VIPs |
| **PgBouncer** | Pooler de conexiones; puede combinarse con HAProxy | Semana 50 |
| **DNS / Consul** | Nombre que resuelve al líder | TTL de DNS y cachés de clientes |
| **Servicios de Kubernetes** | Operadores (Patroni-based u otros) gestionan los endpoints | Entornos K8s |

---

## 4. Funcionamiento interno

### 4.1 Qué ocurre durante un failover

```text
t0   pg1 (primario) cae.
t0+  HAProxy: chequeos a pg1:8008 fallan; tras "fall" × "inter" (p. ej. 3 × 3 s = 9 s) marca pg1 DOWN.
     Ningún servidor responde 200 en /primary todavía (pg2 y pg3 son réplicas) → backend de
     escritura sin servidores: las conexiones nuevas fallan.
t1   Patroni: la clave de líder expira (ttl ≈ 30 s) → pg2 adquiere el liderazgo y se promueve.
t1+  HAProxy: pg2:8008/primary devuelve 200; tras "rise" × "inter" (2 × 3 s) marca pg2 UP.
     Las conexiones nuevas de escritura van a pg2.
```

La interrupción de escrituras, vista desde la aplicación, es aproximadamente: tiempo de failover de Patroni + tiempo de detección de HAProxy (`rise × inter`). Las aplicaciones deben **reintentar** conexiones y transacciones fallidas.

### 4.2 Qué ocurre durante un switchover

1. Patroni degrada pg1: su `/primary` pasa a devolver 503.
2. HAProxy lo marca DOWN y, con `on-marked-down shutdown-sessions`, **cierra** las conexiones existentes.
3. Patroni promueve pg2; HAProxy lo marca UP.
4. La aplicación reconecta (a través de su pool) y llega a pg2.

### 4.3 Lecturas y retraso

- Con `GET /replica`, una réplica con mucho retraso sigue recibiendo lecturas (devuelve 200 mientras esté en streaming).
- Con `GET /replica?lag=...`, se excluyen las réplicas que superan el umbral; si todas lo superan, el backend de lectura queda vacío: conviene un servidor de respaldo (`backup`), por ejemplo el primario, para no dejar sin servicio a las lecturas.

### 4.4 Límite de conexiones

HAProxy puede limitar las conexiones por servidor (`maxconn`) y encolar el exceso. Esto protege a PostgreSQL de tormentas de conexiones (por ejemplo, tras un failover, cuando todos los pools reconectan a la vez), pero no sustituye a un pooler de conexiones (PgBouncer) para reducir el número de procesos backend.

---

## 5. Conceptos técnicos importantes

### 5.1 Separación lectura/escritura en la aplicación

Como HAProxy en modo TCP no inspecciona las consultas, la aplicación debe:

- Usar la **conexión de escritura** (puerto 5000) para transacciones que escriben y para lecturas que necesitan ver sus propias escrituras inmediatamente.
- Usar la **conexión de lectura** (puerto 5001) para consultas que toleran cierto retraso (informes, búsquedas).

Los frameworks suelen permitir configurar *datasources* de lectura y de escritura.

### 5.2 Chequeos y autenticación de la API de Patroni

- Los endpoints `GET` de estado (`/primary`, `/replica`, `/health`) normalmente no requieren autenticación; los de operaciones (`POST`) sí.
- Si la API usa **TLS**, HAProxy debe chequear con `check-ssl` y validar el certificado (`verify required ca-file ...`).
- El puerto 8008 debe ser accesible desde HAProxy pero no desde redes no autorizadas.

### 5.3 Supervisión

| Fuente | Información |
|---|---|
| Página de estadísticas / socket de administración | Estado UP/DOWN de cada servidor, conexiones actuales, errores, últimos cambios de estado |
| Logs de HAProxy | Conexiones, tiempos, servidores elegidos, cambios de estado |
| Métricas (exportador Prometheus integrado en versiones recientes) | Series temporales para alertas |
| Alertas clave | Backend de escritura sin servidores UP; más de un servidor UP en el backend de escritura (indicio de split-brain, día 5); réplicas DOWN |

### 5.4 Riesgos

| Riesgo | Mitigación |
|---|---|
| HAProxy como punto único de fallo | VIP con keepalived o HAProxy por servidor de aplicación |
| Conexiones persistentes al antiguo primario | `on-marked-down shutdown-sessions` |
| Chequeos solo TCP al 5432 | Chequear siempre la API de Patroni |
| Timeouts cortos que cortan conexiones inactivas | Ajustar timeouts y keepalives |
| Tormenta de reconexiones tras failover | `maxconn`, colas, pooler, reintentos con espera exponencial en la aplicación |
| Sin servidores en lectura por retraso | Servidor `backup` en el backend de lectura |

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración completa (ilustrativa)

```text
# /etc/haproxy/haproxy.cfg
global
    maxconn 2000
    log /dev/log local0

defaults
    log global
    mode tcp
    retries 2
    timeout connect 4s
    timeout client 30m
    timeout server 30m
    timeout check 3s

listen stats
    mode http
    bind *:7000
    stats enable
    stats uri /

listen pg_primary
    bind *:5000
    option httpchk
    http-check send meth GET uri /primary
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server pg1 10.0.4.11:5432 maxconn 500 check port 8008
    server pg2 10.0.4.12:5432 maxconn 500 check port 8008
    server pg3 10.0.4.13:5432 maxconn 500 check port 8008

listen pg_replicas
    bind *:5001
    balance leastconn
    option httpchk
    http-check send meth GET uri /replica?lag=16MB
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server pg1 10.0.4.11:5432 maxconn 500 check port 8008
    server pg2 10.0.4.12:5432 maxconn 500 check port 8008
    server pg3 10.0.4.13:5432 maxconn 500 check port 8008
```

**Qué representa:** dos puntos de acceso: el puerto 5000 envía conexiones solo al nodo que Patroni reconoce como primario; el puerto 5001 reparte las lecturas entre réplicas con menos de 16 MB de retraso, eligiendo la de menos conexiones. Los tres nodos aparecen en ambos bloques porque sus roles cambian con los failovers; los chequeos determinan cuáles están activos en cada momento.

### 6.2 Cadena de conexión de la aplicación

```text
# Escrituras
postgresql://app_erp@haproxy-vip.example.local:5000/erp?sslmode=verify-full
# Lecturas
postgresql://app_erp_ro@haproxy-vip.example.local:5001/erp?sslmode=verify-full
```

**Qué representa:** la aplicación conoce solo la VIP de HAProxy y dos puertos; la topología interna (qué nodo es primario) le es transparente.

### 6.3 Estado de los servidores por el socket de administración

```text
# haproxy.cfg (global): stats socket /run/haproxy/admin.sock mode 660 level admin
echo "show servers state" | socat stdio /run/haproxy/admin.sock
```

```text
# be_name   srv_name srv_addr   srv_op_state ...
pg_primary  pg1      10.0.4.11  2           ← UP
pg_primary  pg2      10.0.4.12  0           ← DOWN
pg_primary  pg3      10.0.4.13  0           ← DOWN
pg_replicas pg1      10.0.4.11  0
pg_replicas pg2      10.0.4.12  2
pg_replicas pg3      10.0.4.13  2
```

**Interpretación:** en el backend de escritura solo pg1 está UP (es el primario); en el de lectura, pg2 y pg3. Una alerta debe saltar si el backend `pg_primary` tiene **cero** o **más de un** servidor UP.

### 6.4 Alta disponibilidad de HAProxy con keepalived

```text
# /etc/keepalived/keepalived.conf (HAProxy A; en B, state BACKUP y priority menor)
vrrp_script chk_haproxy {
    script "/usr/bin/pidof haproxy"
    interval 2
}

vrrp_instance VI_PG {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 101
    advert_int 1
    virtual_ipaddress {
        10.0.4.100/24
    }
    track_script {
        chk_haproxy
    }
}
```

**Qué representa:** la VIP `10.0.4.100` reside en el HAProxy A; si HAProxy A cae (o su proceso se detiene), el B asume la VIP en pocos segundos. Las aplicaciones se conectan a la VIP.

### 6.5 Alternativa sin HAProxy: cadena multi-host

```text
postgresql://app_erp@pg1:5432,pg2:5432,pg3:5432/erp?target_session_attrs=read-write&connect_timeout=3&sslmode=verify-full
postgresql://app_erp_ro@pg1:5432,pg2:5432,pg3:5432/erp?target_session_attrs=prefer-standby&load_balance_hosts=random
```

**Qué representa:** el propio cliente libpq prueba los hosts hasta encontrar uno que acepte escrituras (para la primera cadena) o prefiere réplicas repartiendo aleatoriamente (segunda, PG 16+ en el cliente para `load_balance_hosts`). Limitación: `read-write` comprueba que el servidor **acepta escrituras**, no que tenga la clave de líder en el DCS; un primario aislado que aún no se ha degradado podría ser elegido.

### 6.6 Comprobar desde HAProxy qué ve cada chequeo

```bash
for n in 10.0.4.11 10.0.4.12 10.0.4.13; do
  printf "%s primary=%s replica=%s\n" "$n" \
    "$(curl -s -o /dev/null -w '%{http_code}' http://$n:8008/primary)" \
    "$(curl -s -o /dev/null -w '%{http_code}' 'http://'$n':8008/replica?lag=16MB')"
done
```

```text
10.0.4.11 primary=200 replica=503
10.0.4.12 primary=503 replica=200
10.0.4.13 primary=503 replica=503
```

**Interpretación:** pg3 no es elegible para lecturas (probablemente su retraso supera 16 MB o no está en streaming). Este diagnóstico rápido reproduce exactamente lo que HAProxy evalúa.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL + Patroni + HAProxy | Oracle |
|---|---|---|
| Enrutamiento al primario | HAProxy (chequeo a la API de Patroni), multi-host, VIP | **Servicios de base de datos** basados en rol (`srvctl add service -role PRIMARY`) con Oracle Restart/Clusterware |
| Conexión de clientes | Dirección de HAProxy o lista de hosts | Lista de direcciones en el descriptor Oracle Net (`ADDRESS_LIST`, `FAILOVER=ON`) o SCAN en RAC |
| Notificación a clientes | Cierre de conexiones; reintento en la aplicación | **FAN** (*Fast Application Notification*) / ONS, **TAF**, **Application Continuity** (repetición transparente de transacciones) |
| Lecturas en réplicas | Backend de lectura | Servicios con rol `PHYSICAL_STANDBY` en Active Data Guard |

Oracle integra el enrutamiento y la notificación en Oracle Net y Clusterware; en PostgreSQL, esa capa la componen herramientas externas y la lógica de reconexión de la aplicación.

---

## 8. Enfoque profesional DBA

- **Chequear siempre la API de Patroni**, nunca solo el puerto de PostgreSQL.
- **Separar puertos** de escritura y lectura y acordar con los desarrolladores su uso.
- **Activar `on-marked-down shutdown-sessions`** para no dejar conexiones en nodos que cambiaron de rol.
- **Eliminar el punto único de fallo** del propio HAProxy (VIP con keepalived o HAProxy local por aplicación).
- **Ajustar tiempos**: chequeos (`inter`, `fall`, `rise`) coherentes con los de Patroni; timeouts de inactividad acordes a los pools.
- **Limitar conexiones** y considerar un pooler para evitar tormentas de conexiones.
- **Supervisar** el número de servidores UP por backend (cero o más de uno en escritura es crítico).
- **Probar** failover y switchover midiendo la interrupción real vista por la aplicación.
- **Exigir reintentos** en la aplicación ante errores de conexión y transacciones abortadas.

---

## 9. Consideraciones técnicas

- **Modo TCP**: HAProxy no distingue lecturas de escrituras; la aplicación elige el puerto.
- **La IP de origen** vista por PostgreSQL es la de HAProxy (afecta a `pg_hba.conf` y auditoría).
- **Sin `shutdown-sessions`**, las conexiones persisten en el antiguo primario.
- **Timeouts cortos** cortan conexiones inactivas de los pools.
- **El backend de lectura puede quedar vacío** con filtros de retraso estrictos.
- **La sintaxis** de los chequeos HTTP cambió entre versiones de HAProxy (`http-check send` en 2.2+).
- **Las cadenas multi-host** no consultan el DCS: son más simples pero menos estrictas frente a primarios aislados.
- **HAProxy añade un salto de red** (latencia mínima, pero existente) y un componente que mantener y asegurar.

---

## 10. Resumen conceptual

- **HAProxy** en **modo TCP** es el punto de acceso estable de las aplicaciones a un clúster Patroni.
- Decide el destino con **chequeos HTTP a la API de Patroni**: `/primary` para escrituras, `/replica` (opcionalmente con `?lag=`) para lecturas.
- La separación lectura/escritura se hace por **puertos**; la aplicación elige.
- **`on-marked-down shutdown-sessions`**, chequeos bien ajustados y timeouts adecuados son esenciales.
- El propio HAProxy debe ser **redundante** (VIP con keepalived o instancia por servidor de aplicación).
- Alternativas: **cadenas multi-host de libpq** (`target_session_attrs`, `load_balance_hosts`), **VIP** gestionada por el DCS, **PgBouncer**, DNS o servicios de Kubernetes.
- La interrupción percibida en un failover es la suma del failover de Patroni y la detección de HAProxy: las aplicaciones deben **reintentar**.

---

## 11. Referencias y documentación

- [HAProxy — Documentación oficial (Configuration Manual)](https://docs.haproxy.org/)
- HAProxy Configuration Manual — secciones *option httpchk*, *http-check send*, *http-check expect* y *server / default-server options* (`check`, `inter`, `fall`, `rise`, `on-marked-down`)
- [Patroni — HAProxy y REST API (endpoints de salud)](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [Patroni — Ejemplo de configuración de HAProxy (repositorio)](https://github.com/patroni/patroni/blob/master/haproxy.cfg)
- [keepalived — Documentación](https://keepalived.readthedocs.io/)
- [PostgreSQL — libpq Connection Strings (multiple hosts, target_session_attrs, load_balance_hosts)](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-MULTIPLE-HOSTS)
- [vip-manager (gestión de VIP basada en el DCS)](https://github.com/cybertec-postgresql/vip-manager)
- [Oracle Database 19c High Availability Overview — Client Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/haovw/) (referencia comparativa)

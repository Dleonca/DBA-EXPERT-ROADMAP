# Puertos y sockets

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia cómo los procesos se comunican por la red a través de **puertos** y **sockets**: qué es un puerto y sus rangos, la identificación de una conexión por su **cuádrupla**, la **API de sockets** (`socket`, `bind`, `listen`, `accept`, `connect`), los sockets de escucha y las **colas de conexiones pendientes**, los **estados TCP** de los sockets (`LISTEN`, `ESTABLISHED`, `TIME_WAIT`, `CLOSE_WAIT`...), los **puertos efímeros** y su agotamiento, los **sockets de dominio Unix**, la relación entre sockets y **descriptores de archivo**, y su aplicación a PostgreSQL (puerto, direcciones de escucha, socket Unix) y a Oracle (listener, registro dinámico de servicios, traspaso de conexiones, puertos habituales del ecosistema). Se cubren las herramientas de observación (`ss`, `lsof`) y de comprobación de conectividad. La pila TCP/IP se estudió en [S10D1](S10D1_TCP_IP.md) y la resolución de nombres en [S10D2](S10D2_DNS.md); el filtrado de puertos con cortafuegos se estudia en [S10D4](S10D4_SSH_FIREWALL.md). La arquitectura cliente-servidor y el listener de Oracle se presentaron en [S1D3](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md); los procesos por conexión, en [S9D2](S9D2_PROCESOS_SERVICIOS.md). Versiones de referencia: kernels Linux 5.x/6.x, PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Una dirección IP identifica un **equipo** en la red; pero en un equipo se ejecutan muchos programas que se comunican a la vez: el servidor de bases de datos, el servidor SSH, el agente de monitoreo, los clientes. Para que el sistema operativo sepa a **qué proceso** entregar cada dato que llega, TCP y UDP usan **puertos**: números que identifican los extremos de una comunicación dentro de cada equipo.

Un **socket** es el objeto del sistema operativo que un programa usa para comunicarse por la red (o con otro proceso local): un **extremo** de una comunicación, asociado a una dirección, un puerto y un protocolo, que el programa lee y escribe como si fuera un archivo.

Para un DBA, los puertos y los sockets son la "puerta de entrada" de la base de datos:

- La base **escucha** en un puerto conocido (5432 en PostgreSQL; 1521 en el listener de Oracle) y en unas direcciones concretas: si escucha en la dirección o el puerto equivocados, nadie puede conectarse.
- Cada **conexión** es un socket con su descriptor de archivo y su proceso servidor: su número está limitado por la base, por el sistema operativo y por la cola de conexiones pendientes.
- Los **estados** de los sockets revelan problemas: conexiones que no se cierran (`CLOSE_WAIT`), conexiones cortas en exceso (`TIME_WAIT`), colas de escucha desbordadas, puertos efímeros agotados.
- Los **cortafuegos** filtran por puertos: hay que saber exactamente qué puertos usa cada componente del ecosistema de la base de datos.
- El primer paso de casi todo diagnóstico de conexión es comprobar si hay **un proceso escuchando** en el puerto y si el puerto es **alcanzable** desde el cliente.

---

## 2. Fundamentos y conceptos

### 2.1. Puertos

Un **puerto** es un número de **16 bits** (0 a 65 535) que identifica un extremo de comunicación de TCP o de UDP dentro de un equipo. TCP y UDP tienen espacios de puertos **independientes**: el puerto TCP 5432 y el UDP 5432 son distintos.

| Rango | Nombre | Uso |
| --- | --- | --- |
| 0–1023 | **Puertos bien conocidos** (*well-known*) | Servicios estándar (22 SSH, 53 DNS, 80 HTTP, 443 HTTPS). En Linux, solo `root` (o un proceso con la capacidad `CAP_NET_BIND_SERVICE`) puede escuchar en ellos: son **puertos privilegiados** |
| 1024–49151 | **Puertos registrados** | Asignados por la IANA a aplicaciones (1521 Oracle, 5432 PostgreSQL, 3306 MySQL, 1433 SQL Server) |
| 49152–65535 | **Puertos dinámicos o privados** | Uso temporal; en Linux, el rango de **puertos efímeros** es configurable (`net.ipv4.ip_local_port_range`, por defecto `32768 60999`) |

Las bases de datos usan puertos **no privilegiados**, porque sus procesos no se ejecutan como `root` ([S9D3](S9D3_USUARIOS_PERMISOS.md)).

### 2.2. La cuádrupla de una conexión TCP

Una conexión TCP se identifica de forma única por **cuatro valores** (más el protocolo):

```text
(dirección IP local, puerto local, dirección IP remota, puerto remoto)

Ejemplo, visto desde el servidor:
(10.0.4.10, 5432, 10.0.4.21, 51234)   ← conexión del cliente 10.0.4.21 desde su puerto 51234
(10.0.4.10, 5432, 10.0.4.21, 51236)   ← otra conexión del mismo cliente
(10.0.4.10, 5432, 10.0.4.22, 40110)   ← conexión de otro cliente
```

Consecuencias:

- **Un mismo puerto del servidor** (5432) atiende a **miles** de conexiones simultáneas: lo que las distingue es la dirección y el puerto del **cliente**.
- Un **cliente** necesita un puerto local distinto para cada conexión simultánea hacia el mismo destino (dirección y puerto del servidor). Ese puerto lo elige normalmente el sistema operativo del cliente entre los **puertos efímeros**.

### 2.3. Sockets y la API de sockets

En Linux, un programa crea y usa sockets con llamadas al sistema ([S9D1](S9D1_LINUX_KERNEL.md), sección 2.3):

**Lado del servidor:**

| Llamada | Función |
| --- | --- |
| `socket()` | Crea un socket (familia: IPv4, IPv6 o Unix; tipo: flujo para TCP o datagrama para UDP) |
| `bind()` | Lo asocia a una **dirección local** y un **puerto** (por ejemplo, `0.0.0.0:5432`) |
| `listen()` | Lo convierte en un **socket de escucha**, con una **cola** de conexiones pendientes (*backlog*) |
| `accept()` | Extrae una conexión ya establecida de la cola y devuelve un **socket nuevo** para esa conexión concreta |

**Lado del cliente:**

| Llamada | Función |
| --- | --- |
| `socket()` | Crea un socket |
| `connect()` | Inicia la conexión con la dirección y el puerto del servidor; el sistema asigna un puerto efímero local (salvo un `bind()` previo) |

**Ambos lados**, una vez conectados: `send`/`write` y `recv`/`read` para transmitir datos, y `close` (o `shutdown`) para cerrar.

Es importante distinguir:

- El **socket de escucha** (`LISTEN`): uno por dirección y puerto en los que escucha el servidor; no transporta datos, solo acepta conexiones.
- Los **sockets conectados** (`ESTABLISHED`): uno por cada conexión aceptada.

### 2.4. Sockets como descriptores de archivo

Para el proceso, cada socket es un **descriptor de archivo** (un número entero, como los de los archivos abiertos):

- Cuenta para el límite **`nofile`** del proceso ([S9D1](S9D1_LINUX_KERNEL.md), sección 2.8): un proceso que atiende muchas conexiones en un solo proceso (por ejemplo, **PgBouncer**, el listener de Oracle o los *dispatchers* de servidor compartido) necesita un límite de descriptores alto.
- Se puede ver en `/proc/<PID>/fd/` (como `socket:[inodo]`).
- Puede **heredarse** o **pasarse** entre procesos: es el mecanismo que usa Oracle para que el listener entregue una conexión al proceso servidor (sección 3.3).

### 2.5. Dirección de escucha

Al hacer `bind()`, el servidor elige en qué **dirección local** escucha:

| Dirección de escucha | Significado |
| --- | --- |
| `127.0.0.1` / `::1` | Solo conexiones desde el **propio equipo** |
| Una dirección concreta (`10.0.4.10`) | Solo conexiones que lleguen por esa dirección (por ejemplo, la red de clientes y no la de copias de seguridad) |
| `0.0.0.0` / `::` (**comodín**) | Conexiones por **cualquier** dirección del equipo, incluidas las que se añadan después |

En PostgreSQL, `listen_addresses = 'localhost'` (valor por defecto) solo acepta conexiones locales por TCP; es la causa más habitual de "no puedo conectarme desde otro equipo" tras una instalación nueva. `listen_addresses = '*'` escucha en todas las direcciones IPv4 e IPv6; una lista (`'10.0.4.10,localhost'`) limita la escucha a interfaces concretas.

### 2.6. Estados de los sockets TCP

| Estado | Significado | Relevancia |
| --- | --- | --- |
| **`LISTEN`** | Socket de escucha esperando conexiones | Debe existir en el puerto de la base |
| `SYN-SENT` | El cliente envió `SYN` y espera respuesta | Muchos en el cliente: el servidor no responde (cortafuegos que descarta, servidor caído) |
| `SYN-RECV` | El servidor recibió `SYN` y respondió; espera el `ACK` final | Muchos en el servidor: clientes que no completan el saludo, o un ataque de inundación de `SYN` |
| **`ESTABLISHED`** | Conexión activa | Una por conexión de cliente |
| `FIN-WAIT-1`, `FIN-WAIT-2` | Este lado inició el cierre | Transitorios |
| **`CLOSE-WAIT`** | El **otro lado** cerró; **este lado aún no ha cerrado** su socket | Acumulación: el programa **no está cerrando** las conexiones (fuga de conexiones en una aplicación o en un pool) |
| `LAST-ACK` | Este lado cerró tras el otro; espera el último `ACK` | Transitorio |
| **`TIME-WAIT`** | Este lado cerró primero; espera para absorber paquetes retrasados (60 s en Linux) | Muchos: conexiones de corta duración en exceso ([S10D1](S10D1_TCP_IP.md), sección 2.6) |
| `CLOSED` | Sin conexión | — |

Las acumulaciones anómalas en `CLOSE-WAIT` (en el lado que no cierra) y en `TIME-WAIT` (en el lado que cierra primero) son síntomas habituales de aplicaciones o pools mal configurados.

### 2.7. Sockets de dominio Unix

Un **socket de dominio Unix** (*Unix domain socket*) comunica procesos del **mismo equipo** sin pasar por la pila TCP/IP:

- Se identifica por una **ruta** en el sistema de archivos (por ejemplo, `/run/postgresql/.s.PGSQL.5432`) en lugar de por una dirección y un puerto.
- Es más **eficiente** que TCP sobre el bucle local (sin cabeceras, sumas de verificación ni control de congestión).
- Su acceso se controla con los **permisos** del archivo del socket y de su directorio.
- Permite al servidor conocer de forma fiable la **identidad** (UID) del proceso cliente, lo que hace posible la autenticación **`peer`** de PostgreSQL ([S9D3](S9D3_USUARIOS_PERMISOS.md), sección 4.3).

---

## 3. Arquitectura y componentes

### 3.1. Colas de conexiones pendientes

Cuando llegan conexiones a un socket de escucha, el kernel las gestiona con dos colas:

```text
 Cliente ── SYN ──►  [cola de SYN]          conexiones a medio establecer (SYN-RECV)
                           │  ACK final
                           ▼
                     [cola de aceptación]   conexiones ESTABLISHED esperando accept()
                           │  accept()
                           ▼
                     Proceso servidor (postmaster, listener)
```

| Cola | Tamaño | Qué ocurre si se llena |
| --- | --- | --- |
| **Cola de SYN** | `net.ipv4.tcp_max_syn_backlog`; con *SYN cookies* activadas, puede desbordarse sin perder conexiones legítimas | Los nuevos `SYN` se descartan o se gestionan con *SYN cookies* |
| **Cola de aceptación** | El *backlog* indicado por el programa en `listen()`, **limitado** por `net.core.somaxconn` (4096 por defecto en kernels recientes; 128 en versiones antiguas) | El kernel **descarta** el `ACK` final del cliente (o responde con `RST` si `tcp_abort_on_overflow = 1`); el cliente reintenta, con retrasos de uno o varios segundos |

La cola de aceptación se llena cuando llegan conexiones **más rápido** de lo que el proceso servidor las acepta. Ocurre en ráfagas de conexiones (por ejemplo, al reiniciar un pool de aplicaciones con cientos de conexiones a la vez) o cuando el proceso que acepta está saturado. Los síntomas son conexiones que tardan exactamente 1, 3 o 7 segundos (los reintentos de TCP) y los contadores `ListenOverflows` y `ListenDrops` del kernel.

En PostgreSQL, el postmaster es un único proceso que acepta todas las conexiones y crea un proceso hijo para cada una ([S9D2](S9D2_PROCESOS_SERVICIOS.md), sección 2.2); el *backlog* que solicita depende de `max_connections`, limitado por `somaxconn`. En Oracle, el listener acepta las conexiones y las entrega a los procesos servidores; la cola se configura con el parámetro `QUEUESIZE` en `listener.ora`.

### 3.2. Puertos y sockets de PostgreSQL

| Elemento | Valor por defecto | Parámetro |
| --- | --- | --- |
| Puerto TCP | **5432** | `port` |
| Direcciones de escucha | `localhost` | `listen_addresses` |
| Directorio del socket Unix | `/run/postgresql` o `/var/run/postgresql` (según el paquete), y en algunos casos también `/tmp` | `unix_socket_directories` |
| Nombre del socket Unix | `.s.PGSQL.<puerto>` (más un archivo de bloqueo `.s.PGSQL.<puerto>.lock`) | Derivado del puerto |
| Permisos y grupo del socket Unix | `0777`, grupo del usuario `postgres` | `unix_socket_permissions`, `unix_socket_group` |
| Conexiones máximas | 100 | `max_connections` (más `superuser_reserved_connections` y `reserved_connections`) |

Puntos importantes:

- **Un puerto por instancia:** varias instancias (clústeres) de PostgreSQL en el mismo servidor usan puertos distintos (5432, 5433...). El puerto forma parte también del nombre del socket Unix.
- La **replicación en streaming** usa la **misma** conexión del protocolo de PostgreSQL al mismo puerto (con el parámetro de conexión `replication`): no hace falta abrir otro puerto, pero sí una regla específica en `pg_hba.conf`.
- Si el cliente no indica `host`, **libpq** usa el **socket Unix** del directorio por defecto con el que fue compilado; si el servidor usa otro directorio, la conexión falla con un error del tipo `could not connect to server: No such file or directory ... "/tmp/.s.PGSQL.5432"`. Indicar `host=/run/postgresql` o `host=localhost` lo resuelve.

Componentes habituales del ecosistema y sus puertos por defecto:

| Componente | Puerto habitual |
| --- | --- |
| PostgreSQL | 5432/tcp |
| **PgBouncer** | 6432/tcp |
| Pgpool-II | 9999/tcp |
| **Patroni** (API REST) | 8008/tcp |
| etcd (almacén de configuración distribuida de Patroni) | 2379/tcp (clientes), 2380/tcp (entre nodos) |
| Consul | 8500/tcp (HTTP), 8300–8302 (cluster) |
| HAProxy | Configurable (por ejemplo, 5000 primario, 5001 réplicas) |
| postgres_exporter (Prometheus) | 9187/tcp |

### 3.3. El listener de Oracle

El **listener** es un proceso independiente (`tnslsnr`) que escucha en uno o varios puertos (1521 por defecto) y recibe las peticiones de conexión de los clientes ([S1D3](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md), sección 4.2). Su funcionamiento:

1. El cliente se conecta al puerto del listener y envía un **paquete de conexión** que indica el **servicio** solicitado (`SERVICE_NAME`).
2. El listener comprueba si conoce ese servicio (sección 3.4); si no, responde con `ORA-12514: TNS:listener does not currently know of service requested in connect descriptor`.
3. Si lo conoce, en modo de **servidor dedicado**:
   - Crea un **proceso servidor** para la sesión (o toma uno precreado) y le **traspasa el socket** de la conexión ya establecida (en Linux, mediante el paso de descriptores de archivo entre procesos: *bequeath*/*handoff*). El cliente sigue hablando por la **misma** conexión TCP, ahora atendida por el proceso servidor.
   - A partir de ese momento, el listener ya **no** participa en la sesión: si el listener se detiene, las sesiones existentes **siguen funcionando**; solo las nuevas conexiones fallan.
4. En modo de **servidor compartido**, el listener entrega la conexión a un **dispatcher** (proceso que escucha en sus propios puertos), o redirige al cliente hacia él.

Comandos de administración: `lsnrctl start | stop | status | services | reload`. `lsnrctl status` muestra en qué direcciones y puertos escucha y qué servicios conoce; `lsnrctl services` muestra además los manejadores (*handlers*) de cada servicio y cuántas conexiones han aceptado o rechazado.

### 3.4. Registro de servicios en el listener

El listener conoce los servicios de dos formas:

| Forma | Funcionamiento |
| --- | --- |
| **Registro dinámico** (recomendado) | El proceso **LREG** de la instancia (PMON en versiones anteriores a 12c) se conecta al listener y **registra** sus servicios, su carga y sus manejadores, actualizándolos periódicamente. La instancia busca el listener en la dirección indicada por **`LOCAL_LISTENER`** (por defecto, el puerto **1521** del propio equipo) y, en RAC, también en **`REMOTE_LISTENER`** (los listeners SCAN) |
| **Registro estático** | El servicio se declara en `listener.ora` (`SID_LIST_LISTENER`). Necesario para conectarse a una instancia **detenida** (por ejemplo, para arrancarla remotamente o para ciertas operaciones de Data Guard y RMAN), porque una instancia detenida no puede registrarse |

Consecuencia importante: si el listener escucha en un puerto **distinto de 1521** y `LOCAL_LISTENER` no se ha configurado, la instancia **no se registra** en él, y las conexiones fallan con `ORA-12514`. Tras arrancar el listener, la instancia se registra en el siguiente ciclo (o inmediatamente con `ALTER SYSTEM REGISTER`).

Un `lsnrctl status` muestra los servicios con su estado:

- `status READY`: registrado dinámicamente por una instancia en funcionamiento.
- `status UNKNOWN`: registrado de forma estática (el listener no sabe si la instancia está levantada).
- `status BLOCKED`: la instancia está registrada pero no acepta conexiones (por ejemplo, en modo `MOUNT` o en un arranque restringido).

### 3.5. Puertos del ecosistema Oracle

| Componente | Puerto por defecto |
| --- | --- |
| **Listener** (TCP) | **1521** |
| Listener con **TCPS** (TLS) | 2484 (convención habitual) |
| **Listeners SCAN** (RAC) | 1521 en las direcciones SCAN |
| Listeners locales en RAC | 1521 en las direcciones VIP de cada nodo |
| **Enterprise Manager Express** (12c+) | 5500 (HTTPS) |
| Enterprise Manager Cloud Control (agente) | 3872 (agente), 4903/1159/7802 (OMS, según la instalación) |
| **ONS** (*Oracle Notification Service*, eventos FAN de RAC y Data Guard) | 6200 (remoto) |
| Data Guard (transporte de redo) | El listener de la base standby (1521 o el configurado) |
| Interconexión de RAC (Cache Fusion) | Puertos dinámicos UDP en la red privada |
| Oracle Restart / Grid Infrastructure | Varios puertos internos en la red privada y local |

En entornos con cortafuegos entre la aplicación y la base, es imprescindible conocer **todos** los puertos que usan los clientes (listener, SCAN, ONS para la notificación rápida de fallos) y no solo el 1521.

### 3.6. Herramientas de observación de sockets

| Herramienta | Uso |
| --- | --- |
| **`ss -ltnp`** | Sockets TCP en escucha (`-l`), numéricos (`-n`), con el proceso (`-p`, requiere privilegios para ver procesos de otros usuarios) |
| `ss -lxp` | Sockets Unix en escucha |
| **`ss -tanp`** | Todos los sockets TCP con su estado |
| `ss -tan state time-wait \| wc -l` | Contar sockets en un estado |
| `ss -tno` / `ss -ti` | Temporizadores (*keepalive*, retransmisión) e información interna (RTT, ventana, retransmisiones) por conexión |
| `ss -s` | Resumen por estados |
| `lsof -i :5432`, `lsof -p PID -a -i` | Procesos y sockets por puerto o por proceso |
| `netstat -tlnp` | Herramienta antigua (paquete `net-tools`), sustituida por `ss` |
| `/proc/net/tcp`, `/proc/net/tcp6`, `/proc/net/unix` | Tablas de sockets del kernel |
| `nstat -az TcpExtListenOverflows TcpExtListenDrops` | Desbordamientos de la cola de aceptación |

---

## 4. Funcionamiento interno

### 4.1. De `listen` a una sesión de PostgreSQL

1. Al arrancar, el **postmaster** crea un socket de escucha por cada dirección de `listen_addresses` en el puerto `port` (por ejemplo, `0.0.0.0:5432` y `[::]:5432`) y el socket Unix `.s.PGSQL.5432`.
2. Un cliente se conecta: el kernel completa el saludo de TCP y deja la conexión en la **cola de aceptación**.
3. El postmaster, que espera eventos en todos sus sockets de escucha, llama a `accept()` y obtiene el socket de la conexión.
4. Crea un proceso hijo con `fork()`; el hijo **hereda** el socket conectado y el postmaster cierra su copia.
5. El proceso hijo (el *backend*) negocia, si se solicita, el cifrado TLS o GSSAPI, autentica al cliente según `pg_hba.conf` y queda atendiendo la sesión por ese socket.
6. Al terminar la sesión, el backend cierra el socket y termina.

Si `max_connections` (descontando las reservadas) ya está agotado, el backend rechaza la conexión **después** de aceptarla, con el error `FATAL: sorry, too many clients already` (o `remaining connection slots are reserved...`). Es distinto de un rechazo de TCP: la conexión TCP se estableció, pero la base no admitió la sesión.

### 4.2. De `listen` a una sesión de Oracle

1. El **listener** crea sockets de escucha en las direcciones de `listener.ora` (por ejemplo, `0.0.0.0:1521`), y también un *endpoint* IPC local.
2. Las instancias registran sus servicios en él (sección 3.4).
3. Un cliente se conecta al puerto 1521 y envía el paquete `CONNECT` con el `SERVICE_NAME`.
4. El listener busca el servicio; elige una instancia y un manejador (en RAC, el listener SCAN redirige primero al listener local del nodo adecuado, enviando al cliente un mensaje de redirección con la dirección VIP de ese nodo).
5. En modo dedicado, el listener crea el proceso servidor y le traspasa el socket; el cliente continúa en la misma conexión.
6. El proceso servidor autentica la sesión y la atiende.

La redirección de SCAN explica un requisito frecuentemente olvidado: los clientes deben poder alcanzar **también** las direcciones **VIP** de los nodos (no solo las del SCAN), y resolver sus nombres si el listener local se registra con nombres.

### 4.3. Puertos efímeros y su agotamiento

Cada conexión saliente de un equipo hacia el **mismo destino** (IP y puerto) necesita un **puerto local distinto**. Con el rango por defecto (`32768–60999`), hay unos **28 000** puertos disponibles por destino. Además, las conexiones cerradas por el cliente quedan en `TIME_WAIT` durante 60 segundos, **ocupando** su puerto.

Un cliente que abre y cierra conexiones a un ritmo alto hacia el mismo servidor de base de datos puede **agotar** los puertos efímeros:

```text
28 000 puertos / 60 s en TIME_WAIT ≈ 466 conexiones nuevas por segundo como máximo sostenido
```

Síntomas en el cliente: errores `Cannot assign requested address` (`EADDRNOTAVAIL`) al conectar. Afecta típicamente a servidores de aplicaciones sin pool de conexiones, a proxies (que abren conexiones hacia la base en nombre de muchos clientes) y a procesos por lotes que abren una conexión por operación.

Mitigaciones:

- **Pools de conexiones** (la solución de fondo).
- Ampliar `net.ipv4.ip_local_port_range` (Oracle recomienda `9000 65500` en sus servidores, que también abren conexiones salientes: enlaces de base de datos, Data Guard, RMAN).
- `net.ipv4.tcp_tw_reuse = 1` en el **cliente**, que permite reutilizar puertos en `TIME_WAIT` para conexiones salientes nuevas de forma segura.
- Varias direcciones de destino o de origen (la cuádrupla cambia).

### 4.4. `CLOSE_WAIT`: conexiones que nadie cierra

Si el **servidor** cierra una conexión (por ejemplo, PostgreSQL termina una sesión por `idle_session_timeout`, o un administrador la mata) y la **aplicación** no se da cuenta ni cierra su socket, la conexión queda en `CLOSE_WAIT` en el **lado de la aplicación** indefinidamente. Un pool con cientos de conexiones en `CLOSE_WAIT`:

- Tiene "conexiones" que en realidad están muertas; al usarlas, la aplicación recibirá un error.
- Consume descriptores de archivo, hasta que el proceso alcanza su límite (`Too many open files`).

La solución está en la aplicación o el pool: validar las conexiones antes de usarlas, cerrar las que dan error y configurar tiempos de vida máximos.

### 4.5. Varias interfaces y dirección de origen

En servidores con varias interfaces ([S10D1](S10D1_TCP_IP.md), sección 6.1), la **dirección de origen** de las conexiones salientes la decide la tabla de rutas. Esto importa cuando el destino filtra por dirección de origen: por ejemplo, la réplica de PostgreSQL solo acepta en `pg_hba.conf` conexiones de replicación desde `10.20.0.0/24` (la red de replicación), pero el primario se conecta desde su dirección de la red de clientes porque la ruta no está bien definida. Los clientes pueden forzar la dirección de origen en algunos casos (en Oracle Net, `HOSTNAME`/`LOCAL` en ciertos parámetros; en general, con la tabla de rutas).

---

## 5. Conceptos técnicos importantes

### 5.1. Comprobar la conectividad a un puerto

| Herramienta | Qué comprueba |
| --- | --- |
| `nc -vz servidor 5432` (*netcat*) | Si se puede establecer una conexión TCP al puerto |
| `timeout 3 bash -c '</dev/tcp/servidor/5432'` | Lo mismo, sin herramientas adicionales (función de `bash`) |
| `telnet servidor 1521` | Lo mismo (herramienta antigua, a menudo no instalada) |
| **`pg_isready -h servidor -p 5432`** | Si el servidor PostgreSQL acepta conexiones (`accepting connections`, `rejecting connections`, `no response`) |
| **`tnsping alias`** | Si el **listener** responde en la dirección del alias; **no** comprueba que el servicio exista ni que la base esté abierta |
| `lsnrctl status` / `lsnrctl services` (en el servidor) | Qué escucha el listener y qué servicios conoce |
| `sqlplus usuario@//servidor:1521/servicio` | Conexión completa, incluido el servicio y la autenticación |

El orden lógico de comprobación es: ¿resuelve el nombre? ([S10D2](S10D2_DNS.md)) → ¿hay ruta y llega el paquete? → ¿el puerto responde (o hay un cortafuegos)? → ¿hay un proceso escuchando en la dirección correcta? → ¿el servicio o la base aceptan la sesión? → ¿la autenticación es correcta? Se desarrolla en el diagnóstico de conexiones ([S10D6](S10D6_DIAGNOSTICO_CONEXIONES.md)).

### 5.2. Errores de conexión y su capa

| Error | Capa | Significado |
| --- | --- | --- |
| `could not translate host name` / `ORA-12545` | Nombres (DNS) | El nombre no resuelve |
| `No route to host` / `Network is unreachable` | Red | No hay ruta, o un enrutador o cortafuegos responde con ICMP |
| `Connection timed out` / `ORA-12170` | Red o cortafuegos | Los paquetes se descartan en silencio |
| **`Connection refused`** / **`ORA-12541: TNS:no listener`** | Transporte | El equipo responde, pero **nadie escucha** en ese puerto y dirección |
| `ORA-12514: listener does not currently know of service` | Aplicación (listener) | El listener escucha, pero el servicio no está registrado |
| `ORA-12528: listener: all appropriate instances are blocking new connections` | Aplicación | Servicio registrado pero la instancia no admite conexiones (por ejemplo, en `MOUNT`) |
| `FATAL: sorry, too many clients already` / `ORA-00020: maximum number of processes exceeded` | Aplicación (base) | Límite de conexiones o procesos de la base |
| `FATAL: no pg_hba.conf entry for host ...` | Aplicación (base) | Regla de acceso inexistente para ese origen, usuario y base |
| `password authentication failed` / `ORA-01017` | Aplicación (autenticación) | Credenciales incorrectas |
| `Cannot assign requested address` (cliente) | Transporte (cliente) | Puertos efímeros agotados |
| `Too many open files` | Sistema operativo | Límite de descriptores (`nofile`) |

### 5.3. Puertos no estándar

Cambiar el puerto por defecto de la base (por ejemplo, PostgreSQL al 6543 u Oracle al 1531) es una práctica que algunas organizaciones adoptan como medida de **reducción de ruido** (menos intentos automatizados de conexión). Consideraciones:

- **No** es una medida de seguridad real (un escaneo de puertos lo encuentra en segundos); la seguridad la dan el cortafuegos, la autenticación y el cifrado.
- Hay que configurarlo de forma coherente: en PostgreSQL, `port` (que también cambia el nombre del socket Unix y el de las cadenas de conexión); en Oracle, `listener.ora` y **`LOCAL_LISTENER`** para el registro dinámico.
- En la familia Red Hat con SELinux, el nuevo puerto debe etiquetarse (`semanage port -a -t postgresql_port_t -p tcp 6543`).
- El cortafuegos y la documentación deben actualizarse.

### 5.4. Múltiples instancias y listeners en un servidor

| Motor | Práctica |
| --- | --- |
| PostgreSQL | Cada clúster con su puerto (5432, 5433...) y su directorio de datos; en Debian/Ubuntu, `pg_lsclusters` los muestra con su puerto |
| Oracle | Habitualmente **un listener** por servidor (o por `ORACLE_HOME` de Grid Infrastructure) que atiende a **todas** las instancias, cada una registrando sus servicios. Se pueden tener varios listeners en puertos distintos (por ejemplo, uno TCP y otro TCPS, o uno por red) |

### 5.5. Puertos y seguridad

- Exponer el puerto de la base solo a las redes y equipos que lo necesitan (cortafuegos, [S10D4](S10D4_SSH_FIREWALL.md); `listen_addresses` acotado; reglas de `pg_hba.conf`).
- En Oracle, la **comprobación de nodos válidos** (`TCP.VALIDNODE_CHECKING`, `TCP.INVITED_NODES` en `sqlnet.ora`) permite al listener aceptar conexiones solo de direcciones autorizadas, como capa adicional al cortafuegos.
- **Administración del listener:** desde 12c, el listener solo se administra localmente (por el usuario propietario del software) salvo configuración explícita (`ADMIN_RESTRICTIONS_LISTENER`, `VALID_NODE_CHECKING_REGISTRATION_LISTENER` para restringir qué instancias pueden registrar servicios), lo que evita ataques de registro remoto de servicios.
- Los servicios auxiliares (API REST de Patroni, etcd, agentes de monitoreo, EM Express) también exponen puertos que deben protegerse.
- **Cifrado** en los puertos de la base (TLS; [S10D5](S10D5_TLS_CERTIFICADOS.md)).

---

## 6. Ejemplos ilustrativos

### 6.1. ¿En qué puertos y direcciones escucha la base?

```bash
sudo ss -ltnp | grep -E ':5432|:6432|:1521'
# LISTEN 0 4096   127.0.0.1:5432   0.0.0.0:*   users:(("postgres",pid=2210,fd=6))
# LISTEN 0 4096       [::1]:5432      [::]:*   users:(("postgres",pid=2210,fd=5))
# LISTEN 0 128      0.0.0.0:1521   0.0.0.0:*   users:(("tnslsnr",pid=3301,fd=9))

sudo ss -lxp | grep PGSQL
# u_str LISTEN 0 4096 /run/postgresql/.s.PGSQL.5432 ... users:(("postgres",pid=2210,fd=7))
```

PostgreSQL solo escucha en `127.0.0.1` y `::1`: acepta conexiones locales, pero no remotas. La columna `Send-Q` de un socket `LISTEN` (4096, 128) muestra el tamaño máximo de su cola de aceptación; `Recv-Q`, cuántas conexiones están esperando `accept()` en ese momento.

```ini
# postgresql.conf: escuchar también en la interfaz de la red de clientes
listen_addresses = 'localhost,10.0.4.10'
port = 5432
```

`listen_addresses` y `port` requieren **reiniciar** PostgreSQL (no basta con recargar).

### 6.2. Estado de las conexiones de la base

```bash
ss -tan '( sport = :5432 )' | awk 'NR>1 {print $1}' | sort | uniq -c
#   1 LISTEN
# 212 ESTAB
#   3 TIME-WAIT

ss -tan '( dport = :5432 )' | awk 'NR>1 {print $1}' | sort | uniq -c     # en un servidor de aplicaciones
#  48 ESTAB
# 310 CLOSE-WAIT          ← la aplicación no cierra conexiones que el servidor ya cerró
```

En el servidor de aplicaciones, 310 sockets en `CLOSE-WAIT` hacia el puerto 5432 indican que el pool no detecta ni cierra las conexiones terminadas por la base: hay que revisar su validación de conexiones y sus tiempos de vida.

### 6.3. Desbordamiento de la cola de aceptación

```bash
nstat -az TcpExtListenOverflows TcpExtListenDrops
# TcpExtListenOverflows   1834   0.0
# TcpExtListenDrops       1834   0.0

sysctl net.core.somaxconn
# net.core.somaxconn = 128
```

Si los contadores crecen durante las ráfagas de conexión (por ejemplo, al arrancar todas las instancias de una aplicación a la vez), la cola de aceptación se desborda. Con un `somaxconn` antiguo de 128, conviene aumentarlo (y el *backlog* del servicio, como `QUEUESIZE` del listener de Oracle), pero la causa de fondo suele ser abrir demasiadas conexiones a la vez: un pool con arranque progresivo o un *pooler* intermedio la resuelve.

### 6.4. El listener de Oracle y los servicios registrados

```bash
lsnrctl status
```

```text
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=dbsrv01.empresa.local)(PORT=1521)))
  (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC1521)))
Services Summary...
Service "erp.empresa.local" has 1 instance(s).
  Instance "ORCL", status READY, has 1 handler(s) for this service...
Service "ORCLXDB.empresa.local" has 1 instance(s).
  Instance "ORCL", status READY, has 1 handler(s) for this service...
```

```sql
-- Si el servicio no aparece: comprobar dónde busca la instancia al listener
SHOW PARAMETER local_listener
ALTER SYSTEM SET local_listener = '(ADDRESS=(PROTOCOL=TCP)(HOST=dbsrv01.empresa.local)(PORT=1531))' SCOPE=BOTH;
ALTER SYSTEM REGISTER;
```

Si el listener escucha en el puerto 1531 y `LOCAL_LISTENER` está vacío, la instancia intenta registrarse en el 1521 y el servicio `erp.empresa.local` no aparece: los clientes reciben `ORA-12514`. Configurar `LOCAL_LISTENER` y forzar el registro lo corrige.

### 6.5. Registro estático para operaciones con la instancia detenida

```text
# listener.ora
SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = ORCL_DGMGRL.empresa.local)
      (ORACLE_HOME = /u01/app/oracle/product/19.0.0/dbhome_1)
      (SID_NAME = ORCL)))
```

El registro estático permite conectarse remotamente a la instancia aunque esté detenida (aparece como `status UNKNOWN`), lo que necesitan, por ejemplo, el *broker* de Data Guard para reiniciar instancias durante una conmutación, o RMAN para duplicar una base sobre una instancia auxiliar en `NOMOUNT`.

### 6.6. Comprobar la conectividad desde el cliente

```bash
nc -vz db01.empresa.local 5432
# Connection to db01.empresa.local 5432 port [tcp/postgresql] succeeded!

pg_isready -h db01.empresa.local -p 5432
# db01.empresa.local:5432 - accepting connections

nc -vz db02.empresa.local 1521
# nc: connect to db02.empresa.local port 1521 (tcp) failed: Connection refused     ← nadie escucha
nc -w 5 -vz db03.empresa.local 1521
# nc: connect to db03.empresa.local port 1521 (tcp) timed out                     ← paquetes descartados (cortafuegos)

tnsping ERP
# OK (10 msec)        ← el listener responde; no garantiza que el servicio exista
```

Las tres respuestas distintas orientan el diagnóstico: éxito, rechazo (proceso o dirección de escucha) o *timeout* (red o cortafuegos).

### 6.7. Agotamiento de puertos efímeros en un cliente

```bash
# En el servidor de aplicaciones
ss -tan state time-wait '( dport = :5432 )' | wc -l
# 27840
sysctl net.ipv4.ip_local_port_range
# net.ipv4.ip_local_port_range = 32768 60999
```

Casi 28 000 sockets en `TIME_WAIT` hacia el puerto de la base, con un rango de unos 28 000 puertos efímeros: el cliente está a punto de agotarlos y empezará a fallar con `Cannot assign requested address`. La aplicación abre y cierra una conexión por petición; la solución es un pool de conexiones. Como medidas complementarias: ampliar el rango de puertos y activar `tcp_tw_reuse` en el cliente.

### 6.8. Socket Unix de PostgreSQL en un directorio distinto

```bash
psql -U postgres
# psql: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: No such file or directory

sudo ss -lxp | grep PGSQL
# ... /run/postgresql/.s.PGSQL.5432 ...

psql -h /run/postgresql -U postgres        # indicar el directorio del socket
export PGHOST=/run/postgresql              # o fijarlo en el entorno
```

El cliente (compilado con `/tmp` como directorio por defecto) busca el socket en un lugar distinto del que usa el servidor (`/run/postgresql`). Ocurre al combinar clientes y servidores de distintos paquetes o compilaciones.

---

## 7. Enfoque profesional DBA

- **Documentar los puertos** de cada componente de la plataforma de bases de datos (base, listener, SCAN, ONS, EM, pools, orquestadores de alta disponibilidad, exportadores de métricas) y comunicarlos al equipo de redes para los cortafuegos.
- **Configurar las direcciones de escucha** de forma deliberada: `listen_addresses` acotado a las redes necesarias; listeners de Oracle en las direcciones correctas; puertos no estándar solo con su configuración completa (registro, SELinux, cortafuegos, documentación).
- **Dominar el listener de Oracle:** registro dinámico (`LOCAL_LISTENER`, `REMOTE_LISTENER`), registro estático cuando se necesita, `lsnrctl status/services`, comprobación de nodos válidos y restricciones de administración y registro.
- **Vigilar los estados de los sockets** y las colas: conexiones `ESTABLISHED` frente a límites de la base, `CLOSE-WAIT` en los clientes, `TIME-WAIT` excesivo, desbordamientos de la cola de aceptación.
- **Promover los pools de conexiones** para evitar el agotamiento de puertos efímeros, las ráfagas de conexión y el costo de crear procesos por conexión; dimensionar `nofile` en los procesos que atienden muchas conexiones (poolers, listener).
- **Diagnosticar por capas** con las herramientas adecuadas (`nc`, `pg_isready`, `tnsping`, `ss`, `lsnrctl`) e interpretar los errores según su capa.
- **Revisar la dirección de origen** de las conexiones salientes de los servidores de bases de datos (replicación, enlaces) en servidores con varias interfaces.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `listen_addresses = 'localhost'` en un servidor que debe aceptar conexiones remotas | `Connection refused` desde los clientes | Configurar las direcciones necesarias y reiniciar |
| `listen_addresses = '*'` sin otras restricciones | Exposición en todas las interfaces | Acotar direcciones; cortafuegos; `pg_hba.conf` |
| Listener en un puerto distinto de 1521 sin `LOCAL_LISTENER` | `ORA-12514` (servicio no registrado) | Configurar `LOCAL_LISTENER` y `ALTER SYSTEM REGISTER` |
| Instancia detenida sin registro estático | Imposible conectarse remotamente para arrancarla o para Data Guard/RMAN | `SID_LIST_LISTENER` cuando se necesite |
| Clientes que alcanzan el SCAN pero no las VIP | Fallos tras la redirección del SCAN | Permitir el acceso a las VIP y resolver sus nombres |
| `tnsping` correcto interpretado como "la base funciona" | Diagnóstico erróneo | Probar la conexión completa al servicio |
| Cola de aceptación pequeña ante ráfagas de conexiones | Conexiones lentas (reintentos de 1–3 s) | `somaxconn`, `QUEUESIZE`; arranque progresivo de pools |
| Conexiones de corta duración en exceso | `TIME_WAIT` masivo, agotamiento de puertos efímeros | Pools de conexiones; `ip_local_port_range`; `tcp_tw_reuse` en clientes |
| `CLOSE_WAIT` acumulado en aplicaciones | Conexiones inservibles, agotamiento de descriptores | Validación y tiempos de vida en los pools |
| Límite `nofile` bajo en poolers o listener | `Too many open files` | Límites adecuados en la unidad de `systemd` |
| Puerto no estándar sin etiqueta de SELinux | El servicio no puede escuchar | `semanage port` |
| Socket Unix en un directorio distinto del esperado por el cliente | Fallo de conexión local | `host=/ruta`, `PGHOST`, `unix_socket_directories` coherente |
| Puertos auxiliares sin proteger (Patroni, etcd, EM, exportadores) | Superficie de ataque adicional | Cortafuegos y autenticación en todos ellos |
| Dirección de origen incorrecta en servidores con varias redes | Rechazos por reglas de acceso del destino | Rutas correctas; reglas acordes |
| Puerto no estándar como única medida de seguridad | Falsa sensación de seguridad | Cortafuegos, autenticación y cifrado |

---

## 9. Resumen conceptual

- Un **puerto** (16 bits) identifica un extremo de comunicación TCP o UDP dentro de un equipo. Los puertos inferiores a 1024 son **privilegiados**; las bases usan puertos registrados (5432 PostgreSQL, 1521 listener de Oracle); los clientes usan **puertos efímeros** (`ip_local_port_range`).
- Una conexión TCP se identifica por la **cuádrupla** (IP y puerto local, IP y puerto remoto): un mismo puerto del servidor atiende miles de conexiones.
- Un **socket** es un descriptor de archivo para comunicarse. El servidor crea un **socket de escucha** (`socket`, `bind`, `listen`) y obtiene un **socket conectado** por cada conexión con `accept`; el cliente usa `connect`.
- El kernel mantiene una **cola de SYN** y una **cola de aceptación** por socket de escucha (limitada por `somaxconn`); su desbordamiento provoca conexiones lentas en ráfagas.
- Los **estados** `LISTEN`, `ESTABLISHED`, `TIME-WAIT` y `CLOSE-WAIT` revelan problemas: `TIME-WAIT` excesivo por conexiones cortas, `CLOSE-WAIT` acumulado por aplicaciones que no cierran.
- Los **sockets Unix** comunican procesos locales sin TCP, son más eficientes y permiten la autenticación `peer` de PostgreSQL.
- **PostgreSQL** escucha en `port` y `listen_addresses` (por defecto solo `localhost`) y en un socket Unix `.s.PGSQL.<puerto>`; el postmaster acepta las conexiones y crea un proceso por conexión; la replicación usa el mismo puerto.
- El **listener de Oracle** escucha en el 1521, conoce los servicios por **registro dinámico** (LREG, `LOCAL_LISTENER`, `REMOTE_LISTENER`) o **estático** (`SID_LIST`), y traspasa la conexión al proceso servidor; detener el listener no afecta a las sesiones existentes. En RAC, el SCAN redirige a las VIP de los nodos.
- El agotamiento de **puertos efímeros** y los desbordamientos de colas se resuelven, en el fondo, con **pools de conexiones**.
- Las herramientas clave son **`ss`**, `lsof`, `nc`, **`pg_isready`**, `tnsping` (que solo comprueba el listener) y **`lsnrctl`**; los errores de conexión se interpretan según su **capa**.

---

## Referencias y documentación oficial

### Redes y Linux

- [IANA — Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- [RFC 6335 — IANA Procedures for the Management of the Service Name and Transport Protocol Port Number Registry (rangos de puertos)](https://www.rfc-editor.org/rfc/rfc6335)
- [Linux man-pages — socket(2), bind(2), listen(2), accept(2), connect(2), socket(7), tcp(7), unix(7), ip(7)](https://man7.org/linux/man-pages/)
- [Linux man-pages — ss(8), lsof(8), nc(1)](https://man7.org/linux/man-pages/)
- [Linux Kernel — IP Sysctl (`somaxconn`, `tcp_max_syn_backlog`, `ip_local_port_range`, `tcp_tw_reuse`)](https://docs.kernel.org/networking/ip-sysctl.html)

### PostgreSQL

- [PostgreSQL — Connections and Authentication (`listen_addresses`, `port`, `max_connections`, `unix_socket_*`)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL — Starting the Database Server: Server Start-up Failures y Client Connection Problems](https://www.postgresql.org/docs/current/server-start.html)
- [PostgreSQL — pg_isready](https://www.postgresql.org/docs/current/app-pg-isready.html)
- [PostgreSQL — libpq: Parameter Key Words (`host`, `port`, sockets Unix)](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-PARAMKEYWORDS)
- [PgBouncer — Configuration](https://www.pgbouncer.org/config.html)
- [Patroni — YAML Configuration Settings (API REST)](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)

### Oracle Database

- [Oracle Database 19c — Net Services Administrator's Guide: Configuring and Administering Oracle Net Listener](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html)
- [Oracle Database 19c — Net Services Reference: Oracle Net Listener Parameters in listener.ora (`QUEUESIZE`, `SID_LIST`, `VALID_NODE_CHECKING_REGISTRATION`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/oracle-net-listener-parameters-in-listener-ora-file.html)
- [Oracle Database 19c — Net Services Reference: Listener Control Utility (`lsnrctl`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/listener-control-utility.html)
- [Oracle Database 19c — Reference: `LOCAL_LISTENER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/LOCAL_LISTENER.html), [`REMOTE_LISTENER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/REMOTE_LISTENER.html)
- [Oracle Database 19c — Net Services Reference: `TCP.VALIDNODE_CHECKING`, `TCP.INVITED_NODES` (sqlnet.ora)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)
- [Oracle Database 19c — Installation Guide for Linux: Port Numbers and Protocols of Oracle Components](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/managing-oracle-database-port-numbers.html)
- [Oracle Real Application Clusters 19c — Administration and Deployment Guide: SCAN y listeners](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)

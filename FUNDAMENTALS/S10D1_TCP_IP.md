# TCP/IP

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia la **pila TCP/IP** desde el punto de vista de un servidor de bases de datos: el modelo de capas, el direccionamiento **IP** (IPv4, IPv6, subredes, enrutamiento), el funcionamiento de **TCP** (establecimiento y cierre de conexiones, fiabilidad, control de flujo y de congestión, temporizadores, *keepalive*), **UDP**, la **MTU**, y el impacto de la red en las bases de datos: **latencia y viajes de ida y vuelta**, conexiones caídas silenciosamente por cortafuegos, replicación, interconexión de clústeres. Se cubren los parámetros de red del kernel, los parámetros de red de PostgreSQL y Oracle Net, y las herramientas de diagnóstico básicas. Los temas siguientes de la semana desarrollan la resolución de nombres (**DNS**, [S10D2](S10D2_DNS.md)), los **puertos y sockets** ([S10D3](S10D3_PUERTOS_SOCKETS.md)), **SSH y cortafuegos** ([S10D4](S10D4_SSH_FIREWALL.md)) y **TLS y certificados** ([S10D5](S10D5_TLS_CERTIFICADOS.md)). La arquitectura cliente-servidor y los protocolos de conexión de cada motor se presentaron en [S1D3](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md); el kernel de Linux y sus parámetros, en [S9D1](S9D1_LINUX_KERNEL.md). Versiones de referencia: kernels 5.x/6.x, PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

**TCP/IP** es el conjunto de protocolos sobre el que funcionan Internet y prácticamente todas las redes corporativas. Su nombre proviene de sus dos protocolos centrales: **IP** (*Internet Protocol*), que lleva paquetes de un equipo a otro a través de redes interconectadas, y **TCP** (*Transmission Control Protocol*), que construye sobre IP un canal **fiable y ordenado** entre dos programas.

Toda comunicación con una base de datos cliente-servidor viaja sobre TCP/IP:

- Las **aplicaciones** se conectan a PostgreSQL (puerto 5432 por defecto) o al listener de Oracle (puerto 1521 por defecto) mediante conexiones TCP ([S1D3](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md)).
- La **replicación** (*streaming* de PostgreSQL, Data Guard de Oracle) envía el registro de transacciones a otros servidores por TCP.
- Las **copias de seguridad** y restauraciones a almacenamiento remoto, la monitorización y la administración remota (SSH) también usan TCP/IP.
- En **Oracle RAC**, la interconexión privada entre nodos (*Cache Fusion*) usa normalmente **UDP** sobre IP (o RDS en sistemas integrados), y su latencia es crítica.

Para un DBA, entender TCP/IP es necesario porque muchos problemas "de la base de datos" son en realidad **problemas de red**:

- **Lentitud** por latencia: una aplicación que hace miles de consultas pequeñas por operación es lenta aunque cada consulta tarde microsegundos, porque cada una paga un **viaje de ida y vuelta** por la red.
- **Conexiones que se cuelgan o se cortan**: cortafuegos y balanceadores que eliminan conexiones inactivas sin avisar, dejando sesiones "fantasma" en el servidor y errores en la aplicación.
- **Errores de conexión**: rutas, subredes, puertos, resolución de nombres o cortafuegos mal configurados.
- **Replicación con retraso** por ancho de banda o latencia insuficientes.
- **Inestabilidad de clústeres** (RAC) por problemas de la interconexión.

---

## 2. Fundamentos y conceptos

### 2.1. El modelo de capas

Las redes se describen en **capas**, cada una con una función y apoyándose en la inferior. Se usan dos modelos de referencia:

| Modelo OSI (7 capas) | Modelo TCP/IP (4 capas) | Función | Ejemplos |
| --- | --- | --- | --- |
| 7. Aplicación, 6. Presentación, 5. Sesión | **Aplicación** | Protocolos de los programas | Protocolo *frontend/backend* de PostgreSQL, Oracle Net (TNS), SSH, DNS, HTTP, TLS (entre transporte y aplicación) |
| 4. Transporte | **Transporte** | Comunicación entre **procesos** (puertos); fiabilidad | **TCP**, **UDP** |
| 3. Red | **Internet** | Comunicación entre **equipos** a través de redes; direccionamiento y enrutamiento | **IP** (IPv4, IPv6), ICMP |
| 2. Enlace de datos, 1. Física | **Acceso a la red** | Transmisión en un medio local | Ethernet, Wi-Fi, direcciones MAC, ARP |

Cada capa **encapsula** los datos de la superior añadiendo su propia cabecera:

```text
 Datos de la aplicación (por ejemplo, un mensaje 'Query' de PostgreSQL)
 [Cabecera TCP | datos]                                    → segmento TCP
 [Cabecera IP | cabecera TCP | datos]                      → paquete IP
 [Cabecera Ethernet | cabecera IP | cabecera TCP | datos | cola Ethernet] → trama
```

El modelo ayuda a **localizar** problemas: un fallo de cable o de interfaz (capa física/enlace), una ruta incorrecta (red), un puerto cerrado o un cortafuegos (transporte), una autenticación o un protocolo incorrectos (aplicación).

### 2.2. Direcciones IPv4

Una dirección **IPv4** es un número de 32 bits, escrito como cuatro números de 0 a 255 (`10.0.4.21`). Se divide en una parte de **red** y una parte de **equipo**, según la **máscara de subred**:

| Notación | Ejemplo | Significado |
| --- | --- | --- |
| Máscara decimal | `255.255.255.0` | Los primeros 24 bits identifican la red |
| **CIDR** | `10.0.4.0/24` | Red `10.0.4.0` con prefijo de 24 bits: 256 direcciones (254 utilizables) |

| Prefijo | Direcciones | Uso típico |
| --- | --- | --- |
| `/32` | 1 | Un único equipo (reglas de acceso en `pg_hba.conf`, cortafuegos) |
| `/30`, `/31` | 4, 2 | Enlaces punto a punto |
| `/24` | 256 | Una subred de servidores |
| `/16` | 65 536 | Una red corporativa grande |
| `/0` | Todas | "Cualquier dirección" (`0.0.0.0/0`): peligroso en reglas de acceso |

Rangos especiales:

| Rango | Uso |
| --- | --- |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | **Direcciones privadas** (RFC 1918): redes internas, no enrutables en Internet |
| `127.0.0.0/8` (`127.0.0.1`, *localhost*) | **Bucle local** (*loopback*): el propio equipo, sin pasar por ninguna interfaz física |
| `169.254.0.0/16` | Enlace local (direcciones automáticas; también usadas por Oracle Grid Infrastructure para la interconexión con HAIP) |
| `0.0.0.0` | En un servidor, "todas las interfaces locales" (`listen_addresses = '*'` escucha en `0.0.0.0`) |
| `100.64.0.0/10` | Espacio compartido de NAT de operadores |

### 2.3. IPv6

**IPv6** usa direcciones de **128 bits**, escritas en hexadecimal en grupos de 16 bits separados por dos puntos (`2001:db8:4::21`; `::` sustituye una secuencia de grupos a cero). Características relevantes:

- Espacio de direcciones prácticamente ilimitado: no necesita NAT.
- `::1` es el bucle local (equivalente a `127.0.0.1`).
- Direcciones de enlace local (`fe80::/10`), presentes en todas las interfaces.
- Los servidores suelen tener **doble pila** (*dual stack*): direcciones IPv4 e IPv6 a la vez.

Para el DBA, IPv6 aparece en situaciones como estas: un cliente que se conecta a `localhost` resuelve primero `::1` y la regla de `pg_hba.conf` solo contempla `127.0.0.1/32`; o un servicio que escucha solo en IPv4 mientras el nombre del servidor resuelve a una dirección IPv6. PostgreSQL y Oracle Net admiten IPv6, y las reglas de acceso deben contemplar ambas familias cuando corresponda.

### 2.4. Enrutamiento, puerta de enlace y ARP

- Dos equipos en la **misma subred** se comunican directamente en la capa de enlace: el emisor averigua la **dirección MAC** del destino con **ARP** (*Address Resolution Protocol*; en IPv6, *Neighbor Discovery*) y envía la trama.
- Para llegar a **otra subred**, el emisor envía los paquetes a un **enrutador** (*router*), normalmente la **puerta de enlace predeterminada** (*default gateway*), que los reenvía hacia el destino.
- La **tabla de rutas** del servidor (`ip route`) indica, para cada red de destino, por qué interfaz y a través de qué enrutador se envían los paquetes. El destino `default` cubre lo que no tiene una ruta más específica.

En servidores de bases de datos con **varias interfaces** (red pública para clientes, red de copias de seguridad, red de replicación, interconexión de RAC), la tabla de rutas determina por qué red sale cada tráfico: una ruta mal definida puede enviar la replicación o las copias por la red de clientes.

### 2.5. TCP: un canal fiable sobre una red no fiable

IP entrega paquetes **sin garantías**: pueden perderse, duplicarse, llegar desordenados o corruptos. **TCP** ofrece a las aplicaciones un **flujo de bytes fiable, ordenado y bidireccional** entre dos procesos, identificado por la combinación (IP origen, puerto origen, IP destino, puerto destino). Para ello:

| Mecanismo | Función |
| --- | --- |
| **Conexión** | Se establece antes de enviar datos y se cierra al terminar (sección 2.6) |
| **Números de secuencia** | Cada byte enviado se numera; el receptor reordena y detecta duplicados |
| **Confirmaciones** (ACK) | El receptor confirma lo recibido |
| **Retransmisión** | Lo no confirmado a tiempo se reenvía (con un temporizador que se duplica en cada intento: *backoff* exponencial) |
| **Suma de verificación** | Detecta segmentos corruptos |
| **Control de flujo** (ventana) | El receptor indica cuántos bytes puede aceptar; el emisor no lo supera |
| **Control de congestión** | El emisor ajusta su ritmo según las pérdidas o el retardo observado en la red (algoritmos como CUBIC, predeterminado en Linux, o BBR) |

### 2.6. Establecimiento y cierre de una conexión TCP

**Establecimiento (*three-way handshake*):**

```text
 Cliente                                   Servidor (en escucha, puerto 5432)
    │ ── SYN (seq=x) ──────────────────────────►│
    │ ◄──────────────────── SYN+ACK (seq=y, ack=x+1)
    │ ── ACK (ack=y+1) ────────────────────────►│
    │        conexión ESTABLISHED en ambos lados
```

Cuesta **un viaje de ida y vuelta** (RTT) antes de que el cliente pueda enviar datos. Después, cada protocolo de base de datos añade sus propios intercambios (negociación de TLS, autenticación, parámetros de sesión), por lo que abrir una conexión de base de datos cuesta **varios** viajes de ida y vuelta además del trabajo del servidor (crear el proceso: [S9D2](S9D2_PROCESOS_SERVICIOS.md)). Es otra razón para usar **pools de conexiones**.

Respuestas posibles a un intento de conexión:

| Respuesta | Significado | Error típico en el cliente |
| --- | --- | --- |
| `SYN+ACK` | Hay un proceso escuchando en ese puerto | Conexión establecida |
| **`RST`** (*reset*) | El equipo existe, pero **nadie escucha** en ese puerto (o un cortafuegos rechaza activamente) | *Connection refused* (`ECONNREFUSED`) |
| **Sin respuesta** | El paquete se pierde o un cortafuegos lo **descarta** en silencio, o el equipo no existe o está apagado | *Connection timed out* tras varios reintentos de `SYN` (decenas de segundos o más) |
| ICMP *unreachable* | Un enrutador indica que no hay ruta | *No route to host*, *Network is unreachable* |

Distinguir *refused* de *timed out* es el primer paso del diagnóstico de conexiones ([S10D6](S10D6_DIAGNOSTICO_CONEXIONES.md)).

**Cierre:** cada lado envía `FIN` y recibe su `ACK` (cuatro mensajes, a veces combinados). El lado que cierra **primero** queda en el estado **`TIME_WAIT`** durante un tiempo (en Linux, 60 segundos), para absorber paquetes retrasados de esa conexión. Un servidor o cliente que abre y cierra **miles** de conexiones por segundo acumula miles de conexiones en `TIME_WAIT`, que consumen puertos locales; es un síntoma más de falta de pool de conexiones.

Una conexión también puede terminar **abruptamente** con un `RST` (por ejemplo, cuando un proceso muere o un cortafuegos la elimina), o **quedar a medias** sin que ningún lado lo sepa (sección 2.8).

### 2.7. UDP

**UDP** (*User Datagram Protocol*) envía **datagramas** independientes, sin conexión, sin confirmaciones ni retransmisiones, sin orden garantizado. Es más ligero que TCP y la aplicación se encarga de la fiabilidad si la necesita. Usos relevantes para el DBA:

- **DNS** (consultas normales; [S10D2](S10D2_DNS.md)).
- **NTP**, sincronización de hora (crítica en clústeres y réplicas).
- **Interconexión de Oracle RAC**: *Cache Fusion* transfiere bloques entre las instancias por UDP (con su propio mecanismo de fiabilidad), sobre una red privada dedicada de baja latencia; las pérdidas de paquetes en esa red provocan esperas (`gc ... lost blocks`) e inestabilidad del clúster.
- Algunos protocolos de monitorización (SNMP, syslog tradicional).

### 2.8. Conexiones "medio abiertas" y *keepalive*

TCP no envía nada mientras ninguno de los lados tenga datos que transmitir. Si una conexión está **inactiva** y algo la interrumpe sin avisar (un cortafuegos que elimina su estado por inactividad, un balanceador, una red que se cae, un cliente que se apaga bruscamente), ninguno de los dos extremos lo sabe hasta que intenta enviar algo:

- El **servidor** mantiene una sesión "fantasma": un proceso servidor en espera, con su memoria, y quizás con **transacciones abiertas y bloqueos** retenidos indefinidamente.
- El **cliente** (por ejemplo, un pool de conexiones) cree tener una conexión válida; la siguiente consulta se queda esperando hasta que TCP agota los reintentos (en Linux, del orden de **15 minutos** con `tcp_retries2 = 15`) o falla con un error.

El **keepalive de TCP** resuelve parte del problema: tras un tiempo de inactividad, el sistema envía pequeñas sondas; si el otro lado no responde a varias, la conexión se da por muerta. Los valores por defecto de Linux son muy conservadores:

| Parámetro del kernel | Valor por defecto | Significado |
| --- | --- | --- |
| `net.ipv4.tcp_keepalive_time` | **7200 s** (2 horas) | Inactividad antes de la primera sonda |
| `net.ipv4.tcp_keepalive_intvl` | 75 s | Intervalo entre sondas |
| `net.ipv4.tcp_keepalive_probes` | 9 | Sondas sin respuesta antes de cerrar |

Con estos valores, una conexión muerta tarda más de **2 horas** en detectarse, y las sondas llegan **después** de que muchos cortafuegos (con tiempos de inactividad típicos de 30–60 minutos, o menos en la nube) hayan eliminado la conexión. Por eso, las bases de datos permiten configurar el *keepalive* **por conexión** con valores más cortos (sección 3.3), y además las sondas mantienen "viva" la conexión a ojos del cortafuegos.

### 2.9. MTU y fragmentación

La **MTU** (*Maximum Transmission Unit*) es el tamaño máximo de un paquete que puede atravesar un enlace (1 500 bytes en Ethernet estándar). Un paquete mayor debe **fragmentarse** o, si lleva la marca de "no fragmentar", es rechazado con un mensaje ICMP para que el emisor reduzca el tamaño (*Path MTU Discovery*).

- Las **tramas jumbo** (MTU de 9 000 bytes) reducen la sobrecarga en redes de alto caudal: se usan en redes de **almacenamiento** (iSCSI, NFS), de **copias de seguridad** y en la **interconexión de Oracle RAC**, donde Oracle las recomienda. Deben configurarse **igual en todos los elementos** del camino (interfaces, conmutadores); una MTU inconsistente produce síntomas desconcertantes: las conexiones se establecen (paquetes pequeños) pero se cuelgan al transferir datos (paquetes grandes).
- Los **túneles y VPN** reducen la MTU efectiva (añaden cabeceras); si los mensajes ICMP necesarios están bloqueados por un cortafuegos, aparecen los mismos cuelgues.

---

## 3. Arquitectura y componentes

### 3.1. La pila de red en Linux

```text
 Proceso (postgres, oracle, cliente)
    │  socket(), connect(), send(), recv()              ← API de sockets (S10D3)
 ─────────────────────────────── kernel ──────────────────────────────
 Capa de sockets: búferes de envío y recepción por conexión
 TCP / UDP: secuencias, ventanas, retransmisión, congestión, keepalive
 IP: enrutamiento (tabla de rutas), filtrado (netfilter/nftables: cortafuegos, S10D4)
 Capa de enlace: ARP/vecinos, colas de la interfaz, VLAN, bonding
 Controlador de la tarjeta de red (NIC): descargas (checksum, TSO/GRO), colas, interrupciones
    │
 Red física: conmutadores, enrutadores, cortafuegos, balanceadores
```

| Componente | Herramienta de consulta |
| --- | --- |
| Interfaces y direcciones | `ip addr`, `ip link` |
| Rutas | `ip route`, `ip route get <destino>` (qué ruta usaría un destino concreto) |
| Vecinos (ARP) | `ip neigh` |
| Conexiones y sockets | `ss -tanp` ([S10D3](S10D3_PUERTOS_SOCKETS.md)) |
| Estadísticas de protocolos | `nstat`, `netstat -s`, `/proc/net/snmp` |
| Estadísticas de interfaces | `ip -s link`, `ethtool -S`, `sar -n DEV,EDEV` |
| Configuración de la tarjeta | `ethtool` (velocidad, dúplex, descargas, anillos) |
| Gestión de la red | NetworkManager (`nmcli`) en las distribuciones de la familia Red Hat; `netplan` en Ubuntu |

### 3.2. Elementos de red entre el cliente y la base

En una red corporativa, entre la aplicación y la base de datos puede haber muchos elementos, cada uno con su comportamiento:

| Elemento | Función | Efecto sobre las conexiones de base de datos |
| --- | --- | --- |
| Conmutadores (*switches*) | Reenvío en la capa de enlace; VLAN | MTU, errores de enlace |
| Enrutadores | Reenvío entre redes | Latencia, rutas |
| **Cortafuegos** (*stateful*) | Filtrado y seguimiento del estado de las conexiones | **Eliminan conexiones inactivas** tras un tiempo; descartan o rechazan conexiones no permitidas |
| **NAT** | Traducción de direcciones | El servidor ve la dirección traducida, no la del cliente (afecta a reglas de acceso y auditoría); tabla de estados con tiempos de inactividad |
| **Balanceadores de carga** | Reparto de conexiones entre servidores | Tiempos de inactividad, comprobaciones de salud, afinidad; los de capa 4 reenvían TCP, los de capa 7 entienden el protocolo |
| **Proxies de base de datos** | PgBouncer, HAProxy, Oracle Connection Manager | Agrupación de conexiones, enrutamiento, terminación de conexiones |
| VPN y túneles | Conexión entre sedes o con la nube | Latencia, MTU reducida |
| Agregación de enlaces (*bonding*, *teaming*) | Varias interfaces como una sola, para redundancia o caudal | Alta disponibilidad de la red del servidor |

### 3.3. Parámetros de red de PostgreSQL

| Parámetro | Función |
| --- | --- |
| `listen_addresses` | Direcciones IP locales en las que escucha (`localhost` por defecto; `'*'` para todas) |
| `port` | Puerto TCP (5432 por defecto) |
| `max_connections` | Máximo de conexiones simultáneas |
| **`tcp_keepalives_idle`**, `tcp_keepalives_interval`, `tcp_keepalives_count` | *Keepalive* para las conexiones de los clientes, con valores propios (0 = usar los del sistema) |
| **`tcp_user_timeout`** (12+) | Tiempo máximo que los datos enviados pueden quedar sin confirmar antes de cerrar la conexión (detecta redes caídas durante una transmisión, no solo en inactividad) |
| **`client_connection_check_interval`** (14+) | Durante una consulta larga, comprueba periódicamente si el cliente sigue conectado, para cancelar consultas cuyo cliente desapareció |
| `idle_session_timeout` (14+), `idle_in_transaction_session_timeout` | Cierran sesiones inactivas desde el servidor ([S4D5](S4D5_TRANSACCIONES_BASICAS.md)) |
| `authentication_timeout` | Tiempo máximo para completar la autenticación |

En el lado del **cliente** (libpq y controladores), existen equivalentes: `keepalives`, `keepalives_idle`, `keepalives_interval`, `keepalives_count`, `tcp_user_timeout`, `connect_timeout`. PostgreSQL activa además **`TCP_NODELAY`** en sus sockets (desactiva el algoritmo de Nagle, que retrasa el envío de segmentos pequeños), porque su protocolo es de mensajes cortos de petición y respuesta.

En la **replicación**, los parámetros `wal_sender_timeout` y `wal_receiver_timeout` detectan conexiones de replicación caídas, y `wal_receiver_status_interval` controla la frecuencia de los mensajes de estado de la réplica.

### 3.4. Parámetros de red de Oracle Net

| Parámetro | Archivo | Función |
| --- | --- | --- |
| **`SQLNET.EXPIRE_TIME`** | `sqlnet.ora` (servidor) | **Detección de conexiones muertas** (*Dead Connection Detection*, DCD): envía sondas cada *n* minutos a los clientes conectados; desde 12c usa el *keepalive* de TCP del sistema con el intervalo indicado. También mantiene activas las conexiones a través de cortafuegos |
| `SQLNET.RECV_TIMEOUT`, `SQLNET.SEND_TIMEOUT` | `sqlnet.ora` | Tiempos máximos de espera al recibir o enviar datos |
| `SQLNET.INBOUND_CONNECT_TIMEOUT` | `sqlnet.ora` (servidor) | Tiempo máximo para que un cliente complete la conexión y autenticación (protección contra ataques y clientes defectuosos) |
| `INBOUND_CONNECT_TIMEOUT_<listener>` | `listener.ora` | Igual, a nivel del listener |
| **`SDU`** (*Session Data Unit*) | `sqlnet.ora`, descriptores de conexión | Tamaño de las unidades de datos de Oracle Net (8 KB por defecto en versiones recientes; hasta 2 MB); valores mayores benefician transferencias grandes y Data Guard |
| `RECV_BUF_SIZE`, `SEND_BUF_SIZE` | `sqlnet.ora`, descriptores | Tamaño de los búferes de socket; importantes en Data Guard sobre redes de gran latencia |
| `TCP.NODELAY` | `sqlnet.ora` | Desactiva Nagle (activado por defecto en Oracle Net) |
| `TCP.CONNECT_TIMEOUT` | `sqlnet.ora` (cliente) | Tiempo máximo para establecer la conexión TCP |
| `(ENABLE=BROKEN)` | Descriptor de conexión del cliente | Activa el *keepalive* de TCP en la conexión del cliente |

### 3.5. Redes de Oracle RAC y Data Guard

| Red | Función | Requisitos |
| --- | --- | --- |
| **Red pública** | Conexiones de los clientes; direcciones **VIP** de cada nodo y direcciones **SCAN** (*Single Client Access Name*) del clúster | Las VIP se trasladan a otro nodo si uno falla, para que los clientes reciban un error rápido en lugar de un *timeout* de TCP |
| **Interconexión privada** | *Cache Fusion* (transferencia de bloques entre instancias por UDP) y latidos del clúster | Red dedicada, de baja latencia, sin enrutar, preferiblemente redundante (HAIP); tramas jumbo recomendadas; las pérdidas o retrasos provocan esperas `gc` y expulsión de nodos |
| Red de almacenamiento | iSCSI, NFS, FC | Dedicada |
| **Red de Data Guard** | Transporte de redo al standby | Ancho de banda suficiente para el volumen de redo; la **latencia** limita el rendimiento en modo síncrono |

---

## 4. Funcionamiento interno

### 4.1. Latencia, viajes de ida y vuelta y rendimiento

El tiempo de una operación de base de datos visto por la aplicación incluye el tiempo de **red**:

```text
tiempo total ≈ (número de viajes de ida y vuelta × RTT) + tiempo de transferencia + tiempo en el servidor
```

| Entorno | RTT típico |
| --- | --- |
| Mismo servidor (bucle local o socket Unix) | Decenas de microsegundos |
| Misma subred de un centro de datos | 0,1–0,5 ms |
| Distintas zonas de disponibilidad de una región en la nube | 0,5–2 ms |
| Distintas ciudades | 5–30 ms |
| Distintos continentes | 70–250 ms |

Ejemplo: una pantalla de una aplicación que hace **500 consultas** (patrón "N+1" de un ORM; [S5D5](S5D5_CONSULTAS_COMPLEJAS.md), sección 5.4), cada una de 0,2 ms en el servidor:

- Con la aplicación en la misma subred (RTT 0,3 ms): 500 × (0,3 + 0,2) ≈ **250 ms**.
- Con la aplicación en otra región (RTT 30 ms): 500 × (30 + 0,2) ≈ **15 segundos**.

El servidor de base de datos es igual de rápido en ambos casos; la diferencia es solo red. Por eso:

- La **ubicación** de la aplicación respecto a la base de datos es una decisión de arquitectura de primer orden (especialmente en migraciones a la nube, donde es habitual que una parte quede "lejos" de la otra).
- Reducir el **número de viajes** es la optimización principal: consultas por conjuntos, procedimientos almacenados, operaciones por lotes (*batch*), y recuperar varias filas por viaje.

### 4.2. Recuperación de filas por lotes (*fetch size*)

Cuando una consulta devuelve muchas filas, el número de viajes depende de cuántas filas se transfieren en cada uno:

| Cliente | Comportamiento por defecto | Ajuste |
| --- | --- | --- |
| **Oracle** (OCI, JDBC) | JDBC: 10 filas por viaje (*default row prefetch*); SQL\*Plus: `ARRAYSIZE` 15 | `setFetchSize()`, `defaultRowPrefetch`, `ARRAYSIZE`, `prefetchrows` y `arraysize` en python-oracledb |
| **PostgreSQL** (libpq) | El resultado **completo** se envía y se guarda en la memoria del cliente de una vez | Cursores (`DECLARE ... FETCH n`), modo fila a fila o por bloques de libpq; en JDBC, `setFetchSize()` **con autocommit desactivado** para usar un cursor |

Con 10 filas por viaje, recuperar 100 000 filas desde una aplicación a 30 ms de distancia supone 10 000 viajes, es decir, **5 minutos** solo de latencia; con 1 000 filas por viaje, 100 viajes, 3 segundos. En PostgreSQL, el problema contrario es la **memoria del cliente**: sin cursor, una consulta de millones de filas se carga entera en la aplicación.

### 4.3. Caudal, ventana de TCP y latencia

El **caudal** máximo de una sola conexión TCP está limitado por el tamaño de la **ventana** (cuántos bytes pueden estar enviados y sin confirmar) y por el RTT:

```text
caudal máximo por conexión ≈ ventana / RTT
```

Para aprovechar un enlace de 1 Gb/s con un RTT de 40 ms, hace falta una ventana de unos **5 MB** (el **producto ancho de banda × retardo**, *bandwidth-delay product*). Linux ajusta automáticamente los búferes (*autotuning*) dentro de los límites de `net.ipv4.tcp_rmem` y `tcp_wmem`; si estos límites son pequeños, o la aplicación fija búferes pequeños en el socket, una transferencia por una red de gran latencia (replicación a un centro de datos remoto, copias de seguridad a la nube) no llega a usar el ancho de banda disponible.

Esto afecta especialmente a:

- **Data Guard** y la replicación de PostgreSQL entre centros de datos: el transporte del redo o del WAL puede quedarse atrás respecto a su generación.
- **Copias de seguridad** y restauraciones remotas.
- **Exportaciones e importaciones** a través de la red.

### 4.4. Replicación síncrona y latencia

En la **replicación síncrona** (`synchronous_commit = on` con `synchronous_standby_names` en PostgreSQL; `SYNC AFFIRM` en Data Guard), el `COMMIT` espera la confirmación de la réplica. Cada transacción paga, como mínimo, **un viaje de ida y vuelta** hasta la réplica más la escritura en su disco:

| RTT hasta la réplica | Efecto en una sesión que confirma transacciones una tras otra |
| --- | --- |
| 0,3 ms (mismo centro de datos) | Impacto pequeño |
| 2 ms (zonas de disponibilidad cercanas) | Apreciable en cargas de alta frecuencia |
| 30 ms (otra ciudad) | Una sesión no puede superar unas 30 transacciones por segundo |

Por eso la replicación síncrona se usa entre ubicaciones **cercanas**, y la asíncrona (o modos intermedios: `remote_write`, `FAR SYNC` en Oracle) para la distancia.

### 4.5. Pérdidas y retransmisiones

Cuando un segmento se pierde, TCP lo retransmite tras detectarlo (por confirmaciones duplicadas o al vencer un temporizador). Cada retransmisión por temporizador añade, como mínimo, **200 ms** (el temporizador mínimo de retransmisión de Linux) a la operación afectada. Una red con un 1 % de pérdidas no "pierde" datos (TCP los recupera), pero produce **picos de latencia** y reduce drásticamente el caudal (el control de congestión interpreta las pérdidas como congestión y reduce el ritmo).

Las retransmisiones se observan con:

```bash
nstat -az TcpRetransSegs TcpExtTCPTimeouts
ss -ti dst 10.0.4.30          # por conexión: rtt, retrans, cwnd, rcv_space...
sar -n ETCP 5                 # retransmisiones por segundo
```

Un aumento de las retransmisiones coincidente con quejas de lentitud apunta a la red (cables o puertos defectuosos, congestión, MTU inconsistente, tarjeta de red con errores en `ethtool -S`).

---

## 5. Conceptos técnicos importantes

### 5.1. Parámetros de red del kernel relevantes

| Parámetro | Función | Consideración |
| --- | --- | --- |
| `net.ipv4.tcp_keepalive_time`, `_intvl`, `_probes` | *Keepalive* global | Valores por defecto muy altos; mejor ajustar por conexión desde la base o el cliente |
| `net.ipv4.ip_local_port_range` | Puertos efímeros para conexiones salientes | Ampliado en servidores con muchas conexiones salientes (Oracle recomienda `9000 65500`) |
| `net.core.somaxconn` | Longitud máxima de la cola de conexiones pendientes de aceptar | Ampliar en servidores con ráfagas de conexiones ([S10D3](S10D3_PUERTOS_SOCKETS.md)) |
| `net.core.rmem_max`, `wmem_max`, `net.ipv4.tcp_rmem`, `tcp_wmem` | Límites de los búferes de socket | Ampliar para replicación y transferencias en redes con gran latencia |
| `net.ipv4.tcp_retries2` | Reintentos antes de abandonar una conexión con datos sin confirmar | Por defecto ~15 minutos; `tcp_user_timeout` permite acotarlo por conexión |
| `net.ipv4.tcp_fin_timeout` | Tiempo en `FIN_WAIT_2` | — |
| `net.ipv4.tcp_tw_reuse` | Reutilizar conexiones en `TIME_WAIT` para conexiones salientes | Puede ayudar en clientes con muchas conexiones cortas; la solución de fondo es el pool |
| `net.ipv4.tcp_congestion_control` | Algoritmo de congestión (`cubic`, `bbr`) | BBR puede mejorar el caudal en redes de gran latencia con pérdidas |

Los cambios se aplican como cualquier parámetro de `sysctl` ([S9D1](S9D1_LINUX_KERNEL.md), sección 2.7).

### 5.2. Tiempos de inactividad de cortafuegos y balanceadores

Es una de las causas más frecuentes de incidentes "misteriosos":

```text
1. Un pool de conexiones mantiene 50 conexiones abiertas con la base.
2. Durante la noche no hay actividad: las conexiones están inactivas más de 60 minutos.
3. El cortafuegos entre la aplicación y la base elimina su estado de esas conexiones (sin avisar a nadie).
4. Por la mañana, la aplicación usa una conexión del pool: el cortafuegos descarta los paquetes
   (no conoce la conexión) → la consulta se queda colgada varios minutos hasta que TCP se rinde.
5. En el servidor, las sesiones siguen "conectadas" (inactivas) hasta que algo las detecta.
```

Soluciones combinadas:

- **Keepalive** con un intervalo **menor** que el tiempo de inactividad del cortafuegos (`tcp_keepalives_idle` en PostgreSQL; `SQLNET.EXPIRE_TIME` en Oracle; opciones del controlador en el cliente).
- **Validación de conexiones** en el pool antes de entregarlas (consulta de prueba o comprobación del controlador) y un **tiempo máximo de vida** o de inactividad de las conexiones del pool inferior al del cortafuegos.
- Ajustar el tiempo de inactividad del cortafuegos para los puertos de la base, cuando la política lo permite.
- `idle_session_timeout` (PostgreSQL) o perfiles con `IDLE_TIME` (Oracle) para que el servidor cierre sesiones inactivas.

### 5.3. NAT y la identidad del cliente

Con **NAT**, el servidor ve como origen la dirección del dispositivo de traducción, no la del cliente real:

- Las reglas de acceso por dirección (`pg_hba.conf`, `TCP.INVITED_NODES` de Oracle, cortafuegos) deben contemplar las direcciones traducidas.
- La auditoría y los registros (`client_addr` en `pg_stat_activity`, `V$SESSION.MACHINE` y la dirección del cliente) muestran la dirección del NAT.
- Varios clientes comparten la misma dirección de origen, y el dispositivo NAT tiene su propia tabla de estados con tiempos de inactividad (sección 5.2).

Los balanceadores y proxies tienen el mismo efecto; algunos permiten transmitir la dirección original (por ejemplo, el protocolo PROXY de HAProxy, que PgBouncer admite).

### 5.4. Socket Unix frente a TCP en el propio servidor

Cuando el cliente está en el **mismo servidor** que la base:

- **PostgreSQL** puede usar un **socket Unix** (`/run/postgresql/.s.PGSQL.5432`), que evita toda la pila TCP/IP: menor latencia y sobrecarga, y permite la autenticación `peer` ([S9D3](S9D3_USUARIOS_PERMISOS.md)). Conectarse a `localhost` en cambio usa TCP sobre el bucle local.
- **Oracle** usa conexiones *bequeath* (sin listener) para `sqlplus / as sysdba` locales, o el protocolo **IPC** configurado en el listener, además de TCP sobre el bucle local.

Las reglas de acceso son distintas para cada vía (`local` frente a `host` en `pg_hba.conf`), una causa frecuente de "funciona con `psql` sin `-h` pero no con `-h localhost`".

### 5.5. Responsabilidades compartidas

| Ámbito | Equipo de redes | DBA |
| --- | --- | --- |
| Direccionamiento, VLAN, rutas | Responsable | Define necesidades (redes de clientes, replicación, copias, interconexión) |
| Cortafuegos y balanceadores | Responsable | Define puertos, orígenes y tiempos de inactividad necesarios |
| Latencia y ancho de banda | Responsable de la infraestructura | Mide el impacto en la base y define requisitos (replicación síncrona, Data Guard) |
| Parámetros de red del servidor | Con administración de sistemas | Define valores para *keepalive*, búferes, puertos |
| Parámetros de red de la base y de los clientes | Asesora | Responsable |
| Diagnóstico de conexiones | Colabora | Colabora; aporta la vista desde la base |

---

## 6. Ejemplos ilustrativos

### 6.1. Interfaces, direcciones y rutas del servidor

```bash
ip -br addr
# lo        UNKNOWN  127.0.0.1/8 ::1/128
# ens192    UP       10.0.4.10/24 fe80::250:56ff:fe8a:1b2c/64        ← red de clientes
# ens224    UP       10.20.0.10/24                                  ← red de replicación y copias
# ens256    UP       192.168.100.10/24                              ← interconexión (RAC)

ip route
# default via 10.0.4.1 dev ens192
# 10.0.4.0/24 dev ens192 proto kernel scope link src 10.0.4.10
# 10.20.0.0/24 dev ens224 proto kernel scope link src 10.20.0.10
# 192.168.100.0/24 dev ens256 proto kernel scope link src 192.168.100.10

ip route get 10.20.0.30        # ¿por qué interfaz sale el tráfico hacia la réplica?
# 10.20.0.30 dev ens224 src 10.20.0.10
```

Comprobar que el tráfico de replicación hacia `10.20.0.30` sale por la red dedicada (`ens224`) y no por la de clientes.

### 6.2. Medir la latencia y el camino

```bash
ping -c 20 10.20.0.30                  # RTT mínimo, medio y máximo; pérdidas
mtr -rw -c 100 db-standby.empresa.local   # latencia y pérdidas en cada salto del camino
tracepath -n db-standby.empresa.local     # camino y MTU del camino
```

```text
--- 10.20.0.30 ping statistics ---
20 packets transmitted, 20 received, 0% packet loss, time 19027ms
rtt min/avg/max/mdev = 0.182/0.231/0.412/0.051 ms
```

Un RTT medio de 0,23 ms y sin pérdidas es adecuado para replicación síncrona. Algunos entornos bloquean ICMP; en ese caso se mide con herramientas que usan TCP o con los tiempos que reporta la propia base.

### 6.3. Keepalive en PostgreSQL

```ini
# postgresql.conf
tcp_keepalives_idle = 300            # primera sonda tras 5 minutos de inactividad
tcp_keepalives_interval = 30
tcp_keepalives_count = 4             # conexión muerta detectada en ~7 minutos
tcp_user_timeout = 60000             # 60 s máximo con datos sin confirmar
client_connection_check_interval = 10s
```

```text
# Cadena de conexión del cliente (libpq)
host=db01.empresa.local dbname=erp user=app connect_timeout=5 keepalives=1 keepalives_idle=300 keepalives_interval=30 keepalives_count=4
```

Con un cortafuegos que elimina las conexiones tras 30 minutos de inactividad, las sondas cada 5 minutos mantienen la conexión activa para el cortafuegos; si la red o el cliente desaparecen, el servidor cierra la sesión en pocos minutos, liberando su proceso y sus bloqueos.

### 6.4. Detección de conexiones muertas en Oracle

```ini
# $ORACLE_HOME/network/admin/sqlnet.ora (servidor)
SQLNET.EXPIRE_TIME = 5
SQLNET.INBOUND_CONNECT_TIMEOUT = 60
```

```text
# Descriptor de conexión del cliente con keepalive y tiempos de conexión
ERP =
  (DESCRIPTION =
    (CONNECT_TIMEOUT = 5)(TRANSPORT_CONNECT_TIMEOUT = 3)(RETRY_COUNT = 2)
    (ENABLE = BROKEN)
    (ADDRESS = (PROTOCOL = TCP)(HOST = db01.empresa.local)(PORT = 1521))
    (CONNECT_DATA = (SERVICE_NAME = erp.empresa.local)))
```

`SQLNET.EXPIRE_TIME = 5` hace que el servidor sondee cada 5 minutos las conexiones de los clientes; `ENABLE = BROKEN` activa el *keepalive* en el lado del cliente; `CONNECT_TIMEOUT` y `TRANSPORT_CONNECT_TIMEOUT` evitan que un intento de conexión a un servidor caído espere el *timeout* completo de TCP.

### 6.5. Detectar sesiones fantasma

```sql
-- PostgreSQL: sesiones inactivas desde hace mucho, con su dirección de origen
SELECT pid, usename, client_addr, client_port, state,
       now() - state_change AS inactiva_desde, now() - xact_start AS transaccion
FROM   pg_stat_activity
WHERE  backend_type = 'client backend'
AND    state IN ('idle', 'idle in transaction')
AND    now() - state_change > interval '1 hour'
ORDER  BY state_change;
```

```bash
# ¿La conexión TCP sigue existiendo en el servidor y cómo está su keepalive?
ss -tno state established '( sport = :5432 )' | grep 10.0.4.21
# ESTAB 0 0 10.0.4.10:5432 10.0.4.21:51234 timer:(keepalive,4min12sec,0)
```

Una sesión `idle in transaction` desde hace horas cuyo cliente ya no existe es la combinación más dañina: retiene bloqueos e impide la limpieza de `VACUUM` ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.2). El temporizador `keepalive` de `ss` muestra cuándo se enviará la siguiente sonda.

### 6.6. Comparar latencia de red y tiempo del servidor

```bash
# Tiempo de una consulta trivial medido desde el cliente (incluye red)
psql "host=db01.empresa.local dbname=erp" -c '\timing on' -c 'SELECT 1;' -c 'SELECT 1;'
# Time: 31.402 ms     ← desde una aplicación en otra región
```

```sql
-- Tiempo de la misma consulta en el servidor
EXPLAIN ANALYZE SELECT 1;
-- Execution Time: 0.012 ms
```

Si una consulta trivial tarda 31 ms desde el cliente y 0,01 ms en el servidor, casi todo el tiempo es **red** (y protocolo). Ninguna optimización de la base reducirá ese tiempo: hay que reducir el número de viajes o acercar la aplicación.

### 6.7. Captura de tráfico para diagnóstico

```bash
# Capturar el inicio de conexiones al puerto de PostgreSQL desde un cliente concreto
sudo tcpdump -i ens192 -nn 'tcp port 5432 and host 10.0.4.21 and (tcp[tcpflags] & (tcp-syn|tcp-rst) != 0)'

# Capturar todo el tráfico de una conexión a un archivo para analizarlo con Wireshark
sudo tcpdump -i ens192 -nn -s 0 -w /tmp/pg_conexion.pcap 'host 10.0.4.21 and port 5432'
```

`tcpdump` muestra si los `SYN` llegan al servidor, si este responde con `SYN+ACK` o `RST`, y si hay retransmisiones. Wireshark decodifica los protocolos de PostgreSQL y de Oracle Net (TNS). Las capturas pueden contener **datos sensibles** (consultas, resultados y, sin TLS, credenciales): deben tratarse como información confidencial y eliminarse tras el análisis.

---

## 7. Enfoque profesional DBA

- **Conocer la topología de red** de cada base: redes de clientes, de replicación, de copias de seguridad y de interconexión, cortafuegos, NAT, balanceadores y proxies en el camino, y sus tiempos de inactividad.
- **Medir la latencia** entre las aplicaciones, la base y las réplicas, y considerarla en las decisiones de arquitectura (ubicación de la aplicación, replicación síncrona o asíncrona, migraciones a la nube).
- **Reducir los viajes de ida y vuelta**: identificar patrones N+1, promover el trabajo por conjuntos y por lotes, ajustar el tamaño de recuperación de filas y usar pools de conexiones.
- **Configurar la detección de conexiones muertas** en el servidor (`tcp_keepalives_*`, `tcp_user_timeout`, `client_connection_check_interval`, `SQLNET.EXPIRE_TIME`) y en los clientes y pools, con intervalos menores que los tiempos de inactividad de los cortafuegos.
- **Dimensionar la red de replicación** (ancho de banda para el volumen de WAL o redo, latencia para el modo síncrono, búferes de socket y SDU en redes de gran latencia).
- **Asegurar la red de interconexión de RAC**: dedicada, redundante, de baja latencia, con MTU coherente, y vigilar las pérdidas de bloques.
- **Diagnosticar por capas**: interfaz y enlace, rutas, conectividad (`refused` frente a `timed out`), retransmisiones, MTU, y finalmente el protocolo de la base.
- **Coordinarse con el equipo de redes** con información concreta: direcciones, puertos, latencias medidas, capturas, momentos de los incidentes.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aplicación lejos de la base (otra región, otra sede) | Lentitud proporcional al número de viajes | Acercar la aplicación; reducir viajes |
| Patrón N+1 o consultas fila a fila | Cientos o miles de viajes por operación | Consultas por conjuntos, lotes, procedimientos |
| Tamaño de recuperación pequeño (Oracle) | Miles de viajes en consultas con muchas filas | Ajustar *fetch size*, `ARRAYSIZE`, prefetch |
| Resultado completo cargado en el cliente (PostgreSQL) | Memoria excesiva en la aplicación | Cursores o recuperación por bloques |
| Cortafuegos con tiempos de inactividad cortos | Conexiones colgadas y sesiones fantasma | *Keepalive* más corto; validación y tiempos de vida en el pool |
| *Keepalive* del sistema por defecto (2 horas) | Conexiones muertas detectadas muy tarde | Valores por conexión en la base y en el cliente |
| Sesiones `idle in transaction` de clientes desaparecidos | Bloqueos e hinchazón | *Keepalive*, `idle_in_transaction_session_timeout` |
| Replicación síncrona a larga distancia | Transacciones lentas | Replicación síncrona solo entre ubicaciones cercanas |
| Búferes de socket pequeños en redes de gran latencia | Replicación o copias que no aprovechan el ancho de banda | `tcp_rmem`/`tcp_wmem`, `RECV_BUF_SIZE`/`SEND_BUF_SIZE`, SDU |
| MTU inconsistente o ICMP bloqueado | Conexiones que se establecen y se cuelgan al transferir | MTU coherente en todo el camino; permitir ICMP necesario |
| Pérdidas de paquetes | Picos de latencia, caudal reducido | Revisar errores de interfaz y enlaces; `nstat`, `ethtool -S` |
| Muchas conexiones cortas | `TIME_WAIT` masivo, agotamiento de puertos | Pools de conexiones |
| Reglas de acceso solo para IPv4 | Rechazo de conexiones por `::1` u otras direcciones IPv6 | Contemplar ambas familias |
| NAT y balanceadores | Dirección del cliente ocultada; tiempos de inactividad adicionales | Reglas y auditoría acordes; protocolo PROXY si aplica |
| Interconexión de RAC compartida o con pérdidas | Esperas `gc`, expulsión de nodos | Red dedicada y redundante, MTU jumbo coherente |
| Capturas de tráfico sin control | Exposición de datos sensibles | Capturas acotadas, tratadas como confidenciales |

---

## 9. Resumen conceptual

- **TCP/IP** organiza la comunicación en capas: **acceso a la red** (Ethernet, MAC, ARP), **Internet** (IP, enrutamiento), **transporte** (TCP, UDP, puertos) y **aplicación** (protocolos de PostgreSQL, Oracle Net, SSH, DNS). Cada capa encapsula a la superior, y el diagnóstico se hace por capas.
- Las direcciones **IPv4** se agrupan en redes con notación **CIDR**; existen rangos **privados**, el **bucle local** (`127.0.0.1`) y la dirección "todas las interfaces" (`0.0.0.0`). **IPv6** usa direcciones de 128 bits y suele convivir con IPv4.
- La **tabla de rutas** decide por qué interfaz y enrutador sale cada tráfico; en servidores con varias redes, separa clientes, replicación, copias e interconexión.
- **TCP** ofrece un canal fiable y ordenado con conexiones (**three-way handshake**), números de secuencia, confirmaciones, retransmisión, control de flujo y de congestión. Un intento de conexión puede ser aceptado, **rechazado** (`RST`, *refused*) o **descartado** (*timed out*). El cierre deja conexiones en **`TIME_WAIT`**.
- **UDP** es ligero y sin garantías: DNS, NTP y la interconexión de **Oracle RAC**.
- Las conexiones inactivas cortadas por **cortafuegos** o redes quedan "medio abiertas"; el **keepalive** las detecta y las mantiene activas, pero sus valores del sistema (2 horas) son demasiado altos: se ajustan por conexión (`tcp_keepalives_*`, `tcp_user_timeout`, `SQLNET.EXPIRE_TIME`, `ENABLE=BROKEN`).
- La **latencia** (RTT) multiplica el tiempo de cada **viaje de ida y vuelta**: el número de viajes (patrones N+1, tamaño de recuperación de filas) y la ubicación de la aplicación determinan gran parte del rendimiento percibido.
- El **caudal** de una conexión está limitado por **ventana / RTT**: la replicación y las copias a distancia necesitan búferes adecuados. La **replicación síncrona** añade al menos un RTT a cada `COMMIT`.
- Las **pérdidas** de paquetes provocan retransmisiones y picos de latencia; la **MTU** inconsistente provoca conexiones que se cuelgan al transferir datos.
- El DBA conoce la topología, mide la latencia, configura la detección de conexiones muertas, dimensiona las redes de replicación e interconexión y diagnostica por capas en coordinación con el equipo de redes.

---

## Referencias y documentación oficial

### Redes y Linux

- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 9293 — Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 8200 — Internet Protocol, Version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 1122 — Requirements for Internet Hosts (keepalive)](https://www.rfc-editor.org/rfc/rfc1122)
- [Linux Kernel — IP Sysctl (`/proc/sys/net/ipv4/*`)](https://docs.kernel.org/networking/ip-sysctl.html)
- [Linux man-pages — tcp(7), ip(7), ipv6(7), udp(7), ip(8), ss(8), tcpdump(8)](https://man7.org/linux/man-pages/)
- [Red Hat Enterprise Linux 9 — Configuring and managing networking](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/)
- [Red Hat Enterprise Linux 9 — Monitoring and managing system status and performance: Tuning the network performance](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/)

### PostgreSQL

- [PostgreSQL — Connections and Authentication (`listen_addresses`, `tcp_keepalives_*`, `tcp_user_timeout`, `client_connection_check_interval`)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL — libpq: Parameter Key Words (`keepalives`, `connect_timeout`, `tcp_user_timeout`)](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-PARAMKEYWORDS)
- [PostgreSQL — Frontend/Backend Protocol](https://www.postgresql.org/docs/current/protocol.html)
- [PostgreSQL — Replication configuration (`wal_sender_timeout`, `wal_receiver_timeout`)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [PostgreSQL — libpq: Retrieving Query Results in Chunks / Single-Row Mode](https://www.postgresql.org/docs/current/libpq-single-row-mode.html)

### Oracle Database

- [Oracle Database 19c — Net Services Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/index.html)
- [Oracle Database 19c — Net Services Reference: Parameters for the sqlnet.ora File (`SQLNET.EXPIRE_TIME`, timeouts, SDU)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)
- [Oracle Database 19c — Net Services Reference: Local Naming Parameters (`ENABLE=BROKEN`, `CONNECT_TIMEOUT`, `SDU`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/local-naming-parameters-in-tnsnames-ora-file.html)
- [Oracle Database 19c — Net Services Administrator's Guide: Optimizing Performance (SDU, búferes)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/optimizing-performance.html)
- [Oracle Grid Infrastructure 19c — Installation Guide for Linux: Network Requirements (interconexión, SCAN, VIP)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Data Guard 19c — Concepts and Administration: Redo Transport Services](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/oracle-data-guard-redo-transport-services.html)

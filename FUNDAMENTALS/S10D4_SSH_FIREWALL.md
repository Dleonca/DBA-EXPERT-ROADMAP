# SSH y firewall

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudian dos herramientas esenciales para operar y proteger servidores de bases de datos. **SSH**: el protocolo de acceso remoto seguro, sus claves de equipo y de usuario, la autenticación por clave pública, el agente de SSH, la configuración del servidor (`sshd_config`) y del cliente, los equipos de salto (*bastion*), los **túneles** (reenvío de puertos) y la transferencia de archivos, con sus usos en bases de datos (Oracle RAC, Data Guard, copias, acceso a puertos de la base a través de un bastión). **Cortafuegos**: el filtrado de paquetes del kernel (**netfilter**, `nftables`, `iptables`), el **seguimiento de conexiones**, `firewalld` y `ufw`, las diferencias entre descartar y rechazar, los cortafuegos de red y los grupos de seguridad de la nube, y las reglas necesarias para PostgreSQL y Oracle dentro de una estrategia de **defensa en profundidad**. TCP/IP se estudió en [S10D1](S10D1_TCP_IP.md), DNS en [S10D2](S10D2_DNS.md) y los puertos de cada componente en [S10D3](S10D3_PUERTOS_SOCKETS.md); el cifrado con TLS de las conexiones a la base se estudia en [S10D5](S10D5_TLS_CERTIFICADOS.md). Las cuentas, permisos, `sudo` y SELinux se vieron en [S9D3](S9D3_USUARIOS_PERMISOS.md). Versiones de referencia: OpenSSH 8.x/9.x, distribuciones Linux actuales con `nftables`/`firewalld`, PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Los servidores de bases de datos se administran en remoto y están conectados a redes donde no todos los equipos son de confianza. Dos mecanismos son la base de su operación segura:

- **SSH** (*Secure Shell*) es el protocolo estándar para **acceder** de forma remota y cifrada a un servidor, **ejecutar** comandos, **transferir** archivos y crear **túneles** cifrados hacia otros puertos. Es la puerta de entrada del DBA al sistema operativo del servidor.
- Un **cortafuegos** (*firewall*) **filtra** el tráfico de red según reglas (origen, destino, puerto, protocolo, estado de la conexión), dejando pasar solo lo autorizado. Es la primera barrera que debe atravesar cualquier conexión a la base de datos.

Para un DBA, ambos tienen un doble papel:

- **Herramientas de trabajo:** SSH para administrar, copiar copias de seguridad, preparar clústeres (Oracle RAC requiere SSH sin contraseña entre nodos durante la instalación) o llegar a la base a través de un equipo de salto; el cortafuegos debe permitir exactamente el tráfico que la plataforma necesita (clientes, replicación, monitoreo, clúster).
- **Controles de seguridad:** un acceso SSH mal protegido da a un atacante el control del servidor (y, con la cuenta `oracle` o `postgres`, de la base de datos sin contraseña; [S9D3](S9D3_USUARIOS_PERMISOS.md)); un puerto de base de datos expuesto sin filtrar es uno de los vectores de ataque más frecuentes contra bases de datos.

Además, muchos problemas de conexión se deben a reglas de cortafuegos (conexiones que expiran por inactividad, puertos olvidados como los de ONS o de las VIP de RAC), por lo que el DBA debe entender cómo funcionan para diagnosticarlos ([S10D6](S10D6_DIAGNOSTICO_CONEXIONES.md)).

---

## 2. Fundamentos y conceptos: SSH

### 2.1. El protocolo SSH

**SSH versión 2** (la única que debe usarse; la versión 1 es insegura y obsoleta) establece un **canal cifrado y autenticado** sobre TCP (puerto **22** por defecto) en tres capas:

| Capa | Función |
| --- | --- |
| **Transporte** | Negocia algoritmos, intercambia claves (por ejemplo, curva 25519 o algoritmos híbridos poscuánticos en versiones recientes de OpenSSH), **autentica al servidor** con su clave de equipo, y cifra y protege la integridad de todo el tráfico |
| **Autenticación del usuario** | El cliente demuestra su identidad: clave pública, contraseña, certificados, Kerberos (GSSAPI), segundo factor |
| **Conexión** | Multiplexa varios **canales** sobre la misma conexión: sesiones interactivas, ejecución de comandos, transferencia de archivos (SFTP), reenvío de puertos |

La implementación habitual en Linux es **OpenSSH**: el servidor `sshd` (servicio `sshd.service`) y los clientes `ssh`, `scp`, `sftp`, `ssh-keygen`, `ssh-agent`, `ssh-copy-id`.

### 2.2. Claves de equipo y `known_hosts`

Cada servidor SSH tiene **claves de equipo** (*host keys*) en `/etc/ssh/ssh_host_*_key`, que identifican al servidor. La primera vez que un cliente se conecta, muestra la **huella** (*fingerprint*) de la clave y pide confirmarla; si se acepta, la guarda en `~/.ssh/known_hosts`. En las conexiones siguientes, comprueba que la clave coincide.

Este modelo se llama **confianza en el primer uso** (*TOFU*, *Trust On First Use*):

- Protege contra la **suplantación** del servidor en conexiones posteriores (un atacante que intercepte la conexión no tendrá la clave privada del servidor).
- Si la clave **cambia**, el cliente muestra la advertencia `REMOTE HOST IDENTIFICATION HAS CHANGED` y se niega a conectar. Puede ser legítimo (servidor reinstalado o reemplazado) o un **ataque**; nunca debe ignorarse sin verificar.
- En organizaciones grandes, las claves de equipo se distribuyen de forma centralizada o se usan **certificados de equipo** firmados por una autoridad interna, evitando la verificación manual.

### 2.3. Autenticación de usuarios

| Método | Funcionamiento | Valoración |
| --- | --- | --- |
| **Contraseña** | El usuario envía su contraseña (cifrada por el canal) | Vulnerable a ataques de fuerza bruta y a contraseñas reutilizadas; desaconsejado en servidores expuestos |
| **Clave pública** | El usuario tiene un **par de claves**; la **pública** se instala en el servidor (`~/.ssh/authorized_keys`) y la **privada** permanece en su equipo, protegida con una frase de paso. El cliente demuestra que posee la clave privada firmando un desafío, sin enviarla | **Recomendado** |
| **Certificados de usuario** | Una autoridad de certificación de SSH firma las claves de los usuarios con validez temporal y principales autorizados | Escala bien en organizaciones grandes; acceso temporal |
| **Kerberos / GSSAPI** | Usa los tiques de Kerberos del dominio | Integración con Active Directory |
| **Segundo factor** | Claves de seguridad FIDO2 (`ed25519-sk`), códigos temporales mediante PAM | Refuerzo para cuentas administrativas |

### 2.4. Pares de claves

```bash
ssh-keygen -t ed25519 -C "mgarcia@portatil"      # genera ~/.ssh/id_ed25519 y ~/.ssh/id_ed25519.pub
ssh-copy-id -i ~/.ssh/id_ed25519.pub mgarcia@dbsrv01   # instala la clave pública en el servidor
```

| Tipo de clave | Recomendación |
| --- | --- |
| **Ed25519** | Recomendado: clave corta, rápida y segura |
| RSA | Aceptable con 3072 bits o más; las claves RSA de 1024 bits y las firmas con SHA-1 (`ssh-rsa`) están obsoletas y deshabilitadas en OpenSSH moderno |
| ECDSA | Aceptable |
| DSA | Obsoleto; no usar |

La **clave privada** debe:

- Protegerse con una **frase de paso**.
- Tener permisos `0600` (OpenSSH se niega a usar claves privadas legibles por otros).
- Permanecer en el equipo del usuario, **no** copiarse a servidores.

### 2.5. `authorized_keys` y sus restricciones

Cada línea de `~/.ssh/authorized_keys` en el servidor es una clave pública autorizada para esa cuenta, que puede ir precedida de **opciones** que restringen su uso:

```text
from="10.0.9.0/24",no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty,command="/usr/local/bin/recibir_backup.sh" ssh-ed25519 AAAAC3Nz... backup@srv-backup
```

| Opción | Efecto |
| --- | --- |
| `from="..."` | Solo se acepta desde esas direcciones o nombres |
| `command="..."` | Fuerza la ejecución de un comando concreto, sea cual sea el que pida el cliente |
| `no-pty` | Sin terminal interactivo |
| `no-port-forwarding`, `no-agent-forwarding`, `no-X11-forwarding` | Sin túneles ni reenvío del agente |
| `restrict` | Activa todas las restricciones anteriores (y las futuras) de una vez |
| `expiry-time="AAAAMMDD"` | Fecha de caducidad de la clave |

Las claves usadas por **procesos automáticos** (copias de seguridad, sincronización entre servidores) deben restringirse así: si alguien roba la clave, solo podrá hacer lo que permite el comando forzado y desde las direcciones permitidas.

`sshd` exige permisos estrictos (opción `StrictModes`, activada por defecto): el directorio personal no debe ser escribible por otros, `~/.ssh` debe ser `0700` y `authorized_keys` `0600` (o al menos no escribible por otros). Si no, la autenticación por clave **falla en silencio** (el motivo aparece en el registro del servidor).

### 2.6. El agente de SSH y el reenvío del agente

- **`ssh-agent`** guarda en memoria las claves privadas descifradas durante la sesión del usuario, para no tener que escribir la frase de paso en cada conexión.
- El **reenvío del agente** (`ssh -A`, `ForwardAgent yes`) permite usar, desde un servidor intermedio, las claves del agente del equipo local (por ejemplo, para saltar de un servidor a otro). Es **peligroso**: cualquier usuario con privilegios en el servidor intermedio puede usar el agente reenviado mientras la sesión está abierta para autenticarse como el usuario en otros servidores.
- La alternativa segura para atravesar equipos intermedios es **`ProxyJump`** (sección 2.8), que no expone el agente en el servidor intermedio.

### 2.7. Configuración del servidor: `sshd_config`

Directivas relevantes para endurecer el acceso a servidores de bases de datos (`/etc/ssh/sshd_config` y fragmentos en `/etc/ssh/sshd_config.d/`):

| Directiva | Valor recomendado | Efecto |
| --- | --- | --- |
| `PermitRootLogin` | `no` (o `prohibit-password` si se necesita root con clave) | Sin acceso directo como `root` |
| `PasswordAuthentication` | `no` | Solo autenticación por clave (u otros métodos fuertes) |
| `KbdInteractiveAuthentication` | `no` salvo para segundo factor | — |
| `PubkeyAuthentication` | `yes` | Claves públicas |
| `AllowGroups` / `AllowUsers` | Grupos autorizados (por ejemplo, `sshusers dbadmins`) | Solo esas cuentas pueden acceder |
| `MaxAuthTries` | 3–4 | Intentos por conexión |
| `LoginGraceTime` | 30–60 s | Tiempo para completar la autenticación |
| `ClientAliveInterval`, `ClientAliveCountMax` | Por ejemplo, 300 y 2 | Detectar y cerrar sesiones muertas (y mantener vivas las activas a través de cortafuegos) |
| `X11Forwarding` | `no` | Sin reenvío gráfico |
| `AllowTcpForwarding` | `no`, o `local` en bastiones que lo necesiten | Controla los túneles |
| `AllowAgentForwarding` | `no` | Evita el reenvío del agente |
| `UseDNS` | `no` (por defecto en versiones recientes) | Evita búsquedas inversas lentas ([S10D2](S10D2_DNS.md)) |
| `Banner` | Archivo con aviso legal | Requisito habitual de seguridad |
| `LogLevel` | `VERBOSE` | Registra las huellas de las claves usadas (auditoría) |

Tras modificar la configuración, se valida con `sshd -t` **antes** de recargar el servicio (`systemctl reload sshd`), y se mantiene abierta una sesión existente mientras se prueba una nueva conexión: un error en `sshd_config` puede dejar el servidor **sin acceso remoto**.

### 2.8. Equipos de salto y configuración del cliente

En entornos seguros, los servidores de bases de datos **no** aceptan SSH desde cualquier equipo de la red, sino solo desde un **equipo de salto** (*bastion*, *jump host*) controlado y auditado. El cliente atraviesa el bastión con **`ProxyJump`**:

```bash
ssh -J mgarcia@bastion.empresa.local mgarcia@dbsrv01.empresa.local
```

O de forma permanente en `~/.ssh/config`:

```text
Host bastion
    HostName bastion.empresa.local
    User mgarcia
    IdentityFile ~/.ssh/id_ed25519

Host db-*
    User mgarcia
    ProxyJump bastion
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
```

Con `ProxyJump`, la conexión cifrada se establece **de extremo a extremo** entre el equipo del usuario y el servidor final; el bastión solo reenvía el tráfico y no ve las claves ni el contenido.

### 2.9. Túneles: reenvío de puertos

SSH puede **reenviar puertos** a través de la conexión cifrada:

| Tipo | Opción | Funcionamiento | Uso típico del DBA |
| --- | --- | --- | --- |
| **Local** | `-L puerto_local:destino:puerto_destino` | Un puerto del **equipo local** se conecta, a través del servidor SSH, a un destino accesible **desde** ese servidor | Llegar al puerto 5432 o 1521 de una base que solo es accesible desde el bastión, con una herramienta gráfica local |
| **Remoto** | `-R puerto_remoto:destino:puerto_destino` | Un puerto del **servidor SSH** se conecta, a través del cliente, a un destino accesible desde el cliente | Exponer temporalmente un servicio local en el servidor (poco habitual; riesgos de seguridad) |
| **Dinámico** | `-D puerto` | Un proxy SOCKS local que enruta conexiones a cualquier destino a través del servidor | Navegación o acceso a varias herramientas a través del bastión |

```bash
# Acceder a PostgreSQL de db01 (solo accesible desde el bastión) desde el equipo local
ssh -N -L 15432:db01.empresa.local:5432 mgarcia@bastion.empresa.local
psql "host=localhost port=15432 dbname=erp user=mgarcia sslmode=verify-full sslrootcert=..."
```

Consideraciones:

- Un túnel **cifra el tramo** hasta el servidor SSH, pero entre el servidor SSH y la base el tráfico viaja como siempre (cifrado solo si la conexión a la base usa TLS).
- Para la base de datos, las conexiones llegan desde la **dirección del servidor SSH** (el bastión), no desde el equipo del usuario: las reglas de `pg_hba.conf` y de cortafuegos deben contemplarlo, y la auditoría verá esa dirección.
- Los túneles son también una forma de **eludir** controles de red: las políticas de seguridad suelen restringirlos (`AllowTcpForwarding`, `PermitOpen`) y solo permitirlos en bastiones.

### 2.10. Transferencia de archivos

| Herramienta | Características |
| --- | --- |
| `scp` | Copia sencilla; en OpenSSH 9 usa internamente el protocolo SFTP por defecto |
| `sftp` | Transferencia interactiva o por lotes; subsistema de `sshd` |
| **`rsync -e ssh`** | Sincronización incremental, reanudación, conservación de permisos y atributos (`-aAX`); la opción habitual para copiar copias de seguridad y archivos de datos entre servidores |

---

## 3. Fundamentos y conceptos: cortafuegos

### 3.1. Filtrado de paquetes en el kernel: netfilter

El cortafuegos de Linux está implementado en el kernel por **netfilter**, un conjunto de puntos de enganche (*hooks*) en el recorrido de los paquetes por la pila de red, donde se evalúan **reglas**:

```text
 Paquete entrante ─► [PREROUTING] ─► ¿es para este equipo?
                                        ├─ sí ─► [INPUT] ─► proceso local (postgres, tnslsnr, sshd)
                                        └─ no ─► [FORWARD] ─► [POSTROUTING] ─► salida (si el equipo enruta)
 Proceso local ─► [OUTPUT] ─► [POSTROUTING] ─► paquete saliente
```

Para un servidor de bases de datos, la cadena relevante es sobre todo **`INPUT`** (tráfico que llega a sus servicios) y, en entornos estrictos, **`OUTPUT`** (tráfico que el servidor inicia).

Interfaces de configuración:

| Herramienta | Descripción |
| --- | --- |
| **`nftables`** (`nft`) | Interfaz moderna de netfilter (sustituta de `iptables`), con una sintaxis unificada para IPv4, IPv6 y otros protocolos; predeterminada en las distribuciones actuales |
| `iptables`, `ip6tables` | Interfaz clásica; en las distribuciones actuales suele ser `iptables-nft`, que traduce sus reglas a nftables |
| **`firewalld`** | Servicio de gestión de alto nivel (familia Red Hat, SUSE) basado en **zonas** y **servicios**, que genera reglas de nftables |
| **`ufw`** (*Uncomplicated Firewall*) | Gestor sencillo, habitual en Ubuntu |

En un servidor, debe usarse **una sola** herramienta de gestión: mezclar reglas de `iptables` escritas a mano con `firewalld` produce configuraciones incoherentes y difíciles de diagnosticar.

### 3.2. Filtrado con estado y seguimiento de conexiones

Los cortafuegos modernos son **con estado** (*stateful*): el módulo de **seguimiento de conexiones** (*conntrack*) del kernel registra cada conexión y clasifica cada paquete:

| Estado | Significado |
| --- | --- |
| `NEW` | Primer paquete de una conexión nueva (un `SYN` en TCP) |
| `ESTABLISHED` | Paquete de una conexión ya conocida |
| `RELATED` | Paquete relacionado con una conexión existente (por ejemplo, mensajes ICMP de error) |
| `INVALID` | Paquete que no encaja con ninguna conexión conocida |

Esto permite reglas simples y seguras: "aceptar todo lo `ESTABLISHED,RELATED`" y "aceptar `NEW` solo hacia los puertos autorizados desde los orígenes autorizados". Las respuestas de las conexiones permitidas pasan automáticamente.

La tabla de seguimiento tiene:

- Un **tamaño máximo** (`net.netfilter.nf_conntrack_max`): si se llena (por ejemplo, en un servidor con muchísimas conexiones, o en un proxy), el kernel **descarta** los paquetes de conexiones nuevas y registra `nf_conntrack: table full, dropping packet`.
- **Tiempos de expiración** por estado: una conexión TCP establecida e inactiva se mantiene en la tabla del kernel de Linux durante mucho tiempo por defecto (`nf_conntrack_tcp_timeout_established`, 5 días), pero los **cortafuegos de red** y los **grupos de seguridad de la nube** suelen tener tiempos mucho más cortos (minutos u horas), causa de las conexiones "medio abiertas" estudiadas en [S10D1](S10D1_TCP_IP.md), sección 5.2.

### 3.3. Descartar frente a rechazar

| Acción | Qué ve el cliente | Consecuencia |
| --- | --- | --- |
| **`DROP`** (descartar) | Nada: el paquete desaparece | El cliente reintenta hasta agotar el tiempo: **`Connection timed out`** (decenas de segundos o más) |
| **`REJECT`** (rechazar) | Un `RST` de TCP o un mensaje ICMP de "puerto inalcanzable" o "prohibido administrativamente" | El cliente falla **inmediatamente**: **`Connection refused`** o `No route to host` |

`DROP` revela menos información a un atacante (el equipo parece inexistente), pero hace los diagnósticos más lentos y confusos; `REJECT` es más claro para clientes legítimos de la red interna. Esto explica por qué un mismo problema ("el cortafuegos bloquea el puerto") puede manifestarse como *timeout* o como *refused* ([S10D3](S10D3_PUERTOS_SOCKETS.md), sección 5.2).

### 3.4. `firewalld`: zonas y servicios

`firewalld` organiza las reglas en **zonas**, cada una con un nivel de confianza, y asigna a cada zona **interfaces** o **direcciones de origen**:

| Concepto | Descripción |
| --- | --- |
| **Zona** | Conjunto de reglas (`public`, `internal`, `trusted`, `drop`...); cada interfaz pertenece a una zona, y una conexión se evalúa según la zona de su origen o de su interfaz |
| **Servicio** | Definición con nombre de uno o varios puertos (`ssh`, `postgresql` → 5432/tcp; se pueden definir servicios propios, por ejemplo `oracle-listener`) |
| **Puerto** | Apertura directa de un puerto/protocolo |
| **Origen** (*source*) | Dirección o red asignada a una zona: el tráfico desde ese origen usa las reglas de esa zona |
| **Regla enriquecida** (*rich rule*) | Regla detallada: origen concreto + servicio o puerto + acción + registro |
| Configuración **en ejecución** frente a **permanente** | Los cambios sin `--permanent` se pierden al recargar; con `--permanent` se guardan pero no se aplican hasta `firewall-cmd --reload` |

### 3.5. Cortafuegos de red y de la nube

Además del cortafuegos del propio servidor (*host firewall*), el tráfico suele atravesar:

| Tipo | Ejemplos | Gestión |
| --- | --- | --- |
| **Cortafuegos perimetrales y de segmento** | Dispositivos de red entre zonas (DMZ, aplicaciones, bases de datos) | Equipo de redes o seguridad |
| **Grupos de seguridad** de la nube | *Security Groups* (AWS), *Network Security Groups* (Azure), reglas de cortafuegos de VPC (Google Cloud), listas de seguridad (OCI) | Equipo de nube, a menudo mediante infraestructura como código |
| **Segmentación** de redes | VLAN, subredes privadas sin acceso a Internet | Equipo de redes |

Un problema de conexión puede estar en **cualquiera** de esos niveles: que el cortafuegos del servidor permita el puerto no garantiza que el tráfico llegue.

### 3.6. Defensa en profundidad

El acceso a la base de datos debe estar controlado por **varias capas independientes**, de modo que el fallo o el error de configuración de una no deje la base expuesta:

| Capa | PostgreSQL | Oracle |
| --- | --- | --- |
| Segmentación de red | Subred de bases de datos sin acceso directo desde usuarios ni Internet | Igual |
| Cortafuegos de red / grupos de seguridad | Solo orígenes autorizados al puerto | Igual |
| Cortafuegos del servidor | Solo orígenes autorizados al puerto | Igual |
| Escucha del servicio | `listen_addresses` acotado | Direcciones del listener |
| Control de acceso del motor | **`pg_hba.conf`** por origen, base, usuario y método | **Comprobación de nodos válidos** (`TCP.VALIDNODE_CHECKING`, `TCP.INVITED_NODES`) |
| Autenticación | SCRAM, certificados, Kerberos | Contraseñas seguras, Kerberos, certificados |
| Cifrado | TLS ([S10D5](S10D5_TLS_CERTIFICADOS.md)) | TLS o cifrado nativo de Oracle Net |
| Privilegios | Roles y privilegios mínimos | Roles y privilegios mínimos |

---

## 4. Funcionamiento interno

### 4.1. Establecimiento de una sesión SSH

1. El cliente abre una conexión TCP al puerto 22 del servidor.
2. Ambos intercambian sus versiones y negocian los algoritmos (intercambio de claves, cifrado, integridad).
3. Se realiza el **intercambio de claves**: ambos derivan claves de sesión sin transmitirlas; el servidor **firma** el intercambio con su **clave de equipo**, y el cliente verifica la firma con la clave guardada en `known_hosts` (o pide confirmación la primera vez).
4. Desde ese momento, todo el tráfico va **cifrado**.
5. El cliente se **autentica**: con clave pública, envía la clave pública que desea usar; si está en `authorized_keys` (y se cumplen sus restricciones), el cliente firma un dato de la sesión con su clave privada y el servidor verifica la firma.
6. `sshd` crea la sesión del usuario (PAM, límites, variables de entorno) y abre los **canales** solicitados (intérprete de comandos, comando, SFTP, túneles).

### 4.2. SSH en entornos Oracle

| Uso | Detalle |
| --- | --- |
| **Instalación de Grid Infrastructure y RAC** | El instalador necesita **equivalencia de usuarios** por SSH (conexión sin contraseña, con claves) entre todos los nodos para las cuentas `grid` y `oracle`, para copiar el software y ejecutar comandos en todos los nodos. El instalador puede configurarla automáticamente. Tras la instalación, algunas herramientas de parcheo y de gestión del clúster también la usan |
| **Data Guard** | Copia del **archivo de contraseñas** y de otros archivos al standby (`scp`); la duplicación de la base con RMAN (`DUPLICATE ... FROM ACTIVE DATABASE`) usa Oracle Net, no SSH |
| **Copias de seguridad** | Transferencia de piezas de copia entre servidores con `scp`/`rsync` |

Las claves usadas para la equivalencia de usuarios de RAC deben protegerse como credenciales privilegiadas: dan acceso a las cuentas `oracle`/`grid` de todos los nodos.

### 4.3. SSH en entornos PostgreSQL

| Uso | Detalle |
| --- | --- |
| Construcción de réplicas | `pg_basebackup` usa el **protocolo de replicación de PostgreSQL** (puerto 5432), no SSH |
| Archivado del WAL | Algunos `archive_command` o `restore_command` copian archivos por SSH (`rsync`, `scp`) a un servidor de archivo |
| Herramientas de copia | **pgBackRest** puede usar SSH (o su propio protocolo con TLS) entre el servidor de base de datos y el repositorio; **Barman** usa SSH para `rsync` y para el archivado tradicional |
| `pg_rewind` / recuperación de nodos | Puede requerir copiar archivos entre nodos |
| Orquestadores (Patroni) | No requieren SSH entre nodos para su funcionamiento normal |

### 4.4. Evaluación de un paquete en el cortafuegos

Para un `SYN` que llega al puerto 5432 de un servidor con `firewalld` y nftables:

1. El paquete entra por la interfaz `ens192` y pasa por el enganche de **entrada**.
2. Se consulta el seguimiento de conexiones: es una conexión **nueva**.
3. `firewalld` determina la **zona**: primero por la **dirección de origen** (si `10.0.4.0/24` está asignada a la zona `dbclients`), y si no, por la **interfaz** (`ens192` en la zona `public`).
4. Se evalúan las reglas de la zona: ¿está permitido el servicio `postgresql` o el puerto `5432/tcp`? ¿Hay una regla enriquecida para ese origen?
5. Si se permite, se registra la conexión en la tabla de seguimiento y el paquete continúa hacia el socket de escucha de PostgreSQL. Los paquetes posteriores de la conexión pasan como `ESTABLISHED`.
6. Si no, se aplica la acción por defecto de la zona (por ejemplo, rechazar con ICMP en `public`, descartar en `drop`).

### 4.5. Reglas necesarias para cada plataforma

**PostgreSQL** (servidor de base de datos):

| Origen | Puerto | Motivo |
| --- | --- | --- |
| Red de las aplicaciones (o los poolers) | 5432/tcp | Clientes |
| Réplicas | 5432/tcp | Replicación en streaming (las réplicas se conectan al primario) |
| Bastión / red de administración | 22/tcp | SSH |
| Servidores de copia (pgBackRest, Barman) | 22/tcp o el puerto de su protocolo | Copias y archivado |
| Monitoreo | 9187/tcp (exportador) o 5432/tcp | Métricas |
| Otros nodos del clúster de alta disponibilidad | 8008/tcp (Patroni), 2379–2380/tcp (etcd) | Coordinación |

**Oracle** (servidor de base de datos o nodo RAC):

| Origen | Puerto | Motivo |
| --- | --- | --- |
| Aplicaciones | 1521/tcp en las direcciones **SCAN** y **VIP** | Clientes (incluida la redirección del SCAN a las VIP) |
| Aplicaciones (con FAN) | 6200/tcp (ONS) | Notificación rápida de fallos a los pools |
| Standby y primario de Data Guard | 1521/tcp (listener) en ambos sentidos | Transporte de redo y conmutaciones |
| Bastión / administración | 22/tcp, 5500/tcp (EM Express) | Administración |
| Servidores de Enterprise Manager | 3872/tcp (agente) y los del OMS | Gestión |
| **Interconexión privada de RAC** | Todos los puertos entre nodos | Oracle indica que **no** debe haber cortafuegos en la interconexión privada (o, si se exige, que no filtre el tráfico entre los nodos), porque Cache Fusion y los servicios del clúster usan puertos dinámicos |

---

## 5. Conceptos técnicos importantes

### 5.1. Endurecimiento del acceso SSH a servidores de bases de datos

| Medida | Motivo |
| --- | --- |
| Acceso solo desde bastiones o redes de administración | Reducir la superficie de ataque |
| Claves públicas (o certificados) con frase de paso; contraseñas desactivadas | Evitar fuerza bruta y contraseñas reutilizadas |
| Sin `root` remoto; cuentas personales + `sudo` | Trazabilidad ([S9D3](S9D3_USUARIOS_PERMISOS.md)) |
| Sin acceso SSH directo a `oracle`/`postgres` para personas | Trazabilidad; las cuentas de servicio solo con claves restringidas para procesos automáticos |
| `AllowGroups` limitado | Solo los equipos autorizados |
| Túneles y reenvío del agente desactivados salvo donde se necesiten | Evitar elusión de controles y robo de credenciales |
| Segundo factor para administradores | Proteger frente a robo de claves |
| Registro detallado (`LogLevel VERBOSE`) y envío centralizado de registros | Auditoría |
| Protección contra fuerza bruta (por ejemplo, `fail2ban`) donde haya exposición | Bloquear orígenes con fallos repetidos |
| Revisión periódica de `authorized_keys` | Eliminar claves de personas que ya no deben tener acceso |

### 5.2. Gestión de cambios en el cortafuegos

- Toda regla debe responder a una **necesidad documentada** (qué origen, qué destino, qué puerto, para qué).
- Reglas **lo más específicas posible**: orígenes concretos o subredes acotadas, nunca `0.0.0.0/0` hacia el puerto de la base.
- **Revisión periódica** de las reglas para eliminar las que ya no se usan (servidores retirados, aplicaciones migradas).
- Cambios aplicados primero en **ejecución** y, tras verificarlos, en la configuración **permanente** (`firewalld`), o con mecanismos que reviertan automáticamente si se pierde el acceso.
- Coordinación entre los niveles (servidor, red, nube) para que la configuración sea coherente.

### 5.3. Cortafuegos y tiempos de inactividad

Los cortafuegos con estado (de red y de la nube) eliminan las conexiones inactivas tras un tiempo. Afecta a:

- **Sesiones SSH** interactivas que se cortan tras un periodo sin actividad: se mitiga con `ServerAliveInterval` (cliente) o `ClientAliveInterval` (servidor).
- **Conexiones de base de datos** en pools: se mitiga con *keepalive* configurado por la base o el cliente ([S10D1](S10D1_TCP_IP.md), sección 5.2).
- **Replicación** en periodos sin actividad: `wal_sender_timeout`/`wal_receiver_status_interval` en PostgreSQL; mecanismos del transporte de redo en Oracle.

### 5.4. Registro de paquetes rechazados

Activar el **registro** de los paquetes denegados facilita el diagnóstico ("¿está el cortafuegos rechazando las conexiones de la nueva aplicación?"):

- En `firewalld`: `firewall-cmd --set-log-denied=all` (registra en el log del kernel) o reglas enriquecidas con `log`.
- En nftables: reglas con `log prefix "..."`.

Debe usarse con mesura: en servidores expuestos, el volumen de registros puede ser enorme.

### 5.5. SELinux y puertos

Además del cortafuegos, en la familia Red Hat, **SELinux** controla en qué puertos pueden **escuchar** los servicios ([S9D3](S9D3_USUARIOS_PERMISOS.md), sección 3.6): si PostgreSQL se configura en un puerto no estándar, hay que añadirlo al tipo `postgresql_port_t` (`semanage port -a -t postgresql_port_t -p tcp 6543`), o el servicio no podrá abrirlo aunque el cortafuegos lo permita. Lo mismo ocurre con `sshd` en un puerto distinto del 22 (`ssh_port_t`).

---

## 6. Ejemplos ilustrativos

### 6.1. Endurecimiento de `sshd` con un fragmento de configuración

```text
# /etc/ssh/sshd_config.d/50-endurecimiento.conf
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowGroups sshusers dbadmins
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
LogLevel VERBOSE
Banner /etc/issue.net
```

```bash
sudo sshd -t && sudo systemctl reload sshd     # validar antes de recargar
# Probar una conexión NUEVA desde otra terminal antes de cerrar la sesión actual
```

### 6.2. Clave restringida para un proceso de copia

```text
# ~/.ssh/authorized_keys de la cuenta 'backup' en el servidor de copias
restrict,from="10.0.4.10,10.0.4.11",command="/usr/local/bin/recibir_wal.sh" ssh-ed25519 AAAAC3Nz... postgres@pgsrv03
```

La cuenta `postgres` de los servidores de base de datos puede enviar archivos del WAL al servidor de copias, pero solo ejecutando el script previsto, solo desde los dos servidores autorizados, sin terminal, túneles ni reenvío del agente.

### 6.3. Túnel a través del bastión para una herramienta gráfica

```bash
# Puerto local 11521 → listener de Oracle en db-erp, a través del bastión
ssh -N -L 11521:db-erp.empresa.local:1521 mgarcia@bastion.empresa.local
```

```text
# En la herramienta gráfica local (SQL Developer, DBeaver):
Host: localhost   Puerto: 11521   Servicio: erp.empresa.local
```

El listener ve la conexión procedente del **bastión**. Con Oracle, si el servicio está en un RAC, el SCAN puede **redirigir** la conexión a la VIP de un nodo, que no está tunelizada: los túneles funcionan mejor contra el listener local de un nodo o con Oracle Connection Manager. El bastión debe permitir el reenvío local (`AllowTcpForwarding local`, idealmente limitado con `PermitOpen`).

### 6.4. Reglas de `firewalld` para un servidor PostgreSQL

```bash
# Zona propia para las redes autorizadas
sudo firewall-cmd --permanent --new-zone=dbclients
sudo firewall-cmd --permanent --zone=dbclients --add-source=10.0.4.0/24      # aplicaciones
sudo firewall-cmd --permanent --zone=dbclients --add-source=10.20.0.31/32    # réplica
sudo firewall-cmd --permanent --zone=dbclients --add-service=postgresql

# SSH solo desde el bastión
sudo firewall-cmd --permanent --zone=public --remove-service=ssh
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="10.0.9.5/32" service name="ssh" accept'

sudo firewall-cmd --reload
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=dbclients --list-all
```

Las conexiones desde las redes asignadas a la zona `dbclients` pueden llegar al puerto 5432; el resto usa la zona `public`, que ya no permite SSH salvo desde el bastión. Antes de quitar el servicio `ssh` de la zona pública hay que asegurarse de que la regla del bastión funciona, para no perder el acceso.

### 6.5. Servicio propio para Oracle en `firewalld`

```xml
<!-- /etc/firewalld/services/oracle-db.xml -->
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>oracle-db</short>
  <description>Oracle listener (TCP y TCPS) y ONS</description>
  <port protocol="tcp" port="1521"/>
  <port protocol="tcp" port="2484"/>
  <port protocol="tcp" port="6200"/>
</service>
```

```bash
sudo firewall-cmd --reload
sudo firewall-cmd --permanent --zone=dbclients --add-service=oracle-db
sudo firewall-cmd --permanent --zone=trusted --add-interface=ens256    # interconexión privada de RAC sin filtrar
sudo firewall-cmd --reload
```

Definir un servicio con nombre documenta qué puertos necesita la plataforma Oracle y permite reutilizarlo en todos los nodos. La interfaz de la interconexión privada se asigna a la zona `trusted`, siguiendo la recomendación de no filtrar el tráfico entre los nodos.

### 6.6. Reglas equivalentes con `nftables`

```text
# /etc/nftables/db.nft (orientativo; en sistemas con firewalld, usar firewalld)
table inet filtro {
    chain entrada {
        type filter hook input priority 0; policy drop;

        ct state established,related accept
        ct state invalid drop
        iifname "lo" accept
        ip protocol icmp accept
        ip6 nexthdr icmpv6 accept

        ip saddr 10.0.9.5 tcp dport 22 accept                              # SSH desde el bastión
        ip saddr { 10.0.4.0/24, 10.20.0.31 } tcp dport 5432 accept         # aplicaciones y réplica
        tcp dport 5432 log prefix "pg-rechazado: " reject with tcp reset   # registro y rechazo claro
    }
}
```

Política por defecto **descartar**, aceptación del tráfico de conexiones ya establecidas, ICMP permitido (necesario para el descubrimiento de la MTU del camino; [S10D1](S10D1_TCP_IP.md), sección 2.9), y para el puerto de la base, aceptación desde los orígenes autorizados y **rechazo registrado** del resto (fallo inmediato y diagnosticable para clientes internos no autorizados).

### 6.7. Diagnosticar si el cortafuegos bloquea una conexión

```bash
# En el servidor: ¿llegan los SYN del cliente?
sudo tcpdump -i ens192 -nn 'tcp port 5432 and src host 10.0.6.40 and tcp[tcpflags] & tcp-syn != 0'

# ¿Qué zona y reglas se aplican a ese origen?
sudo firewall-cmd --get-zone-of-source=10.0.6.40/32    # ninguna → se aplica la zona de la interfaz
sudo firewall-cmd --zone=public --list-all

# Paquetes rechazados registrados
sudo journalctl -k --since "-10min" | grep -E "REJECT|pg-rechazado"

# Ocupación de la tabla de seguimiento de conexiones
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
```

Si los `SYN` llegan al servidor y no hay respuesta o se registra un rechazo, el problema está en el cortafuegos del servidor; si **no** llegan, está antes (cortafuegos de red, grupo de seguridad, rutas).

---

## 7. Enfoque profesional DBA

- **Usar SSH de forma segura:** claves Ed25519 con frase de paso, acceso a través de bastiones con `ProxyJump`, sin reenvío del agente, cuentas personales con `sudo` para pasar a `oracle`/`postgres`.
- **Proteger las claves de procesos automáticos** (copias, archivado, equivalencia de RAC) con restricciones en `authorized_keys` y revisarlas periódicamente.
- **Participar en el endurecimiento de `sshd`** de los servidores de bases de datos y verificar los cambios sin perder el acceso.
- **Usar túneles con conocimiento** de sus implicaciones (dirección de origen vista por la base, tramo no cifrado sin TLS, redirecciones del SCAN), y solo donde la política lo permite.
- **Definir los requisitos de cortafuegos** de cada plataforma: puertos, orígenes y sentidos (clientes, réplicas, Data Guard, ONS, VIP y SCAN, monitoreo, alta disponibilidad, copias), incluida la exclusión de la interconexión de RAC.
- **Aplicar la defensa en profundidad:** cortafuegos de red y del servidor, direcciones de escucha acotadas, `pg_hba.conf` o comprobación de nodos válidos de Oracle, autenticación fuerte, TLS y privilegios mínimos.
- **Diagnosticar problemas de conectividad** considerando todos los niveles de filtrado y la diferencia entre descartar y rechazar; usar capturas y registros de paquetes rechazados.
- **Considerar los tiempos de inactividad** de los cortafuegos en las sesiones SSH, las conexiones de los pools y la replicación.
- **Mantener la configuración bajo control de cambios:** reglas documentadas, revisadas y coherentes entre servidor, red y nube; una sola herramienta de gestión por servidor.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Autenticación SSH por contraseña en servidores accesibles | Ataques de fuerza bruta | Solo claves o certificados; `fail2ban` si hay exposición |
| `PermitRootLogin yes` | Acceso total sin trazabilidad | `no`; cuentas personales y `sudo` |
| Claves privadas sin frase de paso o copiadas a servidores | Robo de credenciales | Frase de paso; claves solo en el equipo del usuario |
| Reenvío del agente (`-A`) | Uso de las claves por terceros en el servidor intermedio | `ProxyJump` |
| Ignorar el aviso de cambio de clave del servidor | Ataque de intermediario | Verificar antes de aceptar |
| Permisos incorrectos en `~/.ssh` o `authorized_keys` | Fallo silencioso de la autenticación por clave | `0700` / `0600`; revisar el registro de `sshd` |
| Error en `sshd_config` | Pérdida del acceso remoto | `sshd -t` y prueba con una sesión abierta |
| Claves de procesos automáticos sin restricciones | Acceso completo si se roban | `restrict`, `from=`, `command=` |
| Túneles SSH libres en todos los servidores | Elusión de los controles de red | `AllowTcpForwarding no` salvo en bastiones |
| Puerto de la base abierto a `0.0.0.0/0` | Exposición a ataques | Orígenes concretos |
| Mezclar `iptables` manual y `firewalld` | Reglas incoherentes | Una sola herramienta |
| Cambios de `firewalld` sin `--permanent` | Se pierden al recargar o reiniciar | Aplicar en ejecución, verificar, y luego permanente |
| `DROP` en redes internas | Diagnósticos lentos por *timeouts* | `REJECT` para clientes internos, según la política |
| Bloquear todo ICMP | Problemas de MTU y diagnóstico | Permitir los tipos ICMP necesarios |
| Tabla de seguimiento de conexiones llena | Descarte de conexiones nuevas | `nf_conntrack_max` acorde; vigilar `nf_conntrack_count` |
| Cortafuegos en la interconexión de RAC | Fallos de Cache Fusion e inestabilidad del clúster | Sin filtrado en la red privada |
| Olvidar ONS, VIP o SCAN en las reglas de Oracle | FAN que no funciona, conexiones que fallan tras la redirección | Incluir todos los puertos y direcciones |
| Puerto no estándar sin SELinux | El servicio no puede escuchar | `semanage port` |
| Tiempos de inactividad cortos en cortafuegos | Sesiones SSH y conexiones de base cortadas | *Keepalive* (`ClientAliveInterval`, `tcp_keepalives_*`, `SQLNET.EXPIRE_TIME`) |

---

## 9. Resumen conceptual

- **SSH** (versión 2, puerto 22) establece un canal **cifrado** sobre TCP, **autentica al servidor** con su clave de equipo (verificada con `known_hosts`) y al **usuario** (preferiblemente con **clave pública**, certificados o Kerberos), y multiplexa sesiones, comandos, transferencias y túneles.
- Las claves de usuario (preferiblemente **Ed25519**) tienen una parte **privada** (protegida con frase de paso, `0600`, en el equipo del usuario) y una **pública** (en `authorized_keys`, que admite restricciones como `from=`, `command=` y `restrict`).
- `sshd_config` se endurece: sin `root` remoto, sin contraseñas, grupos permitidos, sin reenvío del agente ni túneles salvo necesidad, registro detallado; los cambios se validan con `sshd -t`.
- Los **bastiones** con **`ProxyJump`** centralizan el acceso; los **túneles** (`-L`, `-R`, `-D`) permiten llegar a puertos internos, pero la base ve la dirección del servidor SSH y el último tramo no va cifrado sin TLS.
- Oracle RAC necesita **equivalencia de usuarios** por SSH entre nodos para la instalación; Data Guard y las copias usan `scp`/`rsync`; en PostgreSQL, la replicación no usa SSH, pero algunas herramientas de copia y archivado sí.
- El cortafuegos de Linux es **netfilter**, configurado con **nftables** (o `iptables` heredado) y gestionado con **`firewalld`** (zonas, servicios, reglas enriquecidas, configuración en ejecución y permanente) o **`ufw`**.
- El filtrado es **con estado**: el **seguimiento de conexiones** acepta las respuestas de las conexiones permitidas y tiene un tamaño y tiempos de expiración propios.
- **`DROP`** provoca *timeouts* en el cliente; **`REJECT`**, fallos inmediatos (*refused*).
- El tráfico puede atravesar cortafuegos del **servidor**, de **red** y **grupos de seguridad** de la nube: todos deben ser coherentes.
- Las reglas de la base deben cubrir clientes, réplicas, Data Guard, ONS, SCAN y VIP, monitoreo y alta disponibilidad, y **excluir** la interconexión de RAC del filtrado.
- La seguridad de la base se basa en la **defensa en profundidad**: segmentación, cortafuegos, escucha acotada, `pg_hba.conf` o nodos válidos, autenticación fuerte, TLS y privilegios mínimos.

---

## Referencias y documentación oficial

### SSH

- [OpenSSH — Manuales (`ssh`, `sshd`, `sshd_config`, `ssh_config`, `ssh-keygen`, `ssh-agent`)](https://www.openssh.com/manual.html)
- [OpenBSD — sshd(8): formato de `authorized_keys` y opciones](https://man.openbsd.org/sshd.8#AUTHORIZED_KEYS_FILE_FORMAT)
- [OpenBSD — sshd_config(5)](https://man.openbsd.org/sshd_config.5)
- [OpenBSD — ssh_config(5) (`ProxyJump`, `ServerAliveInterval`)](https://man.openbsd.org/ssh_config.5)
- [RFC 4251 — The Secure Shell (SSH) Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251)
- [Red Hat Enterprise Linux 9 — Securing networks: Using secure communications between two systems with OpenSSH](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/securing_networks/)

### Cortafuegos

- [nftables wiki — Documentación](https://wiki.nftables.org/)
- [firewalld — Documentación](https://firewalld.org/documentation/)
- [Red Hat Enterprise Linux 9 — Configuring firewalls and packet filters](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/)
- [Linux Kernel — Netfilter Conntrack Sysfs variables (`nf_conntrack_*`)](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
- [Ubuntu — Firewall (ufw)](https://documentation.ubuntu.com/server/how-to/security/firewalls/)

### PostgreSQL

- [PostgreSQL — Secure TCP/IP Connections with SSH Tunnels](https://www.postgresql.org/docs/current/ssh-tunnels.html)
- [PostgreSQL — Client Authentication (`pg_hba.conf`)](https://www.postgresql.org/docs/current/client-authentication.html)
- [PostgreSQL — Preventing Server Spoofing](https://www.postgresql.org/docs/current/preventing-server-spoofing.html)
- [pgBackRest — User Guide (SSH y TLS)](https://pgbackrest.org/user-guide.html)

### Oracle Database

- [Oracle Grid Infrastructure 19c — Installation Guide for Linux: Configuring SSH Manually on All Cluster Nodes](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Grid Infrastructure 19c — Installation Guide for Linux: Network Interface Hardware Requirements (interconexión sin cortafuegos)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Database 19c — Net Services Administrator's Guide: Configuring Oracle Connection Manager](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Database 19c — Net Services Reference: `TCP.VALIDNODE_CHECKING`, `TCP.INVITED_NODES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)
- [Oracle Database 19c — Security Guide: Securing the Network](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)

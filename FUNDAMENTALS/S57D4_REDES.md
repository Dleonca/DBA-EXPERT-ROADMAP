# Semana 57 · Día 4 — Contenedores, orquestación y monitoreo: Redes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Redes de contenedores: modelos, resolución de nombres, publicación de puertos y seguridad para bases de datos
> **Tecnologías:** Docker Engine 24+ (controladores `bridge`, `host`, `none`, `macvlan`, `ipvlan`, `overlay`), iptables/nftables, Podman (netavark/aardvark-dns). El comportamiento con cortafuegos del anfitrión depende de la distribución y la versión.

---

## 1. Introducción

### 1.1 Definición

La **red de contenedores** es el conjunto de mecanismos que permiten a los contenedores comunicarse **entre sí**, con el **anfitrión** y con el **exterior**. Cada contenedor tiene, normalmente, su propio **namespace de red** (interfaces, direcciones IP, tabla de rutas, puertos), y Docker lo conecta a **redes** virtuales mediante **controladores** (*drivers*), proporciona **resolución de nombres** entre contenedores y **publica puertos** del contenedor en el anfitrión.

### 1.2 Propósito

Para el DBA:

- Que las aplicaciones, herramientas (PgBouncer, pgBackRest, exporters) y réplicas **alcancen** la base de datos por nombre.
- Que la base de datos **no quede expuesta** más allá de lo necesario.
- Montar **laboratorios** de replicación y alta disponibilidad (primario, réplicas, etcd, HAProxy) con topologías realistas.
- Entender los problemas de conectividad típicos (escucha en `localhost`, `pg_hba.conf`, puertos, DNS).

### 1.3 Importancia y contexto

Las bases de datos son servicios de red (PostgreSQL en 5432, Oracle en 1521). Un puerto publicado sin restricción en un anfitrión con IP pública es una de las causas más frecuentes de exposición de bases de datos; Docker además **modifica las reglas del cortafuegos** del anfitrión, lo que puede anular controles que el administrador cree activos. Esta lección se apoya en los días 1–3 y prepara Compose (día 5) y las redes de Kubernetes (semana 58).

---

## 2. Fundamentos y conceptos

### 2.1 Controladores de red

| Controlador | Descripción | Uso DBA |
|---|---|---|
| **bridge** (por defecto) | Red virtual privada en el anfitrión (puente Linux); los contenedores obtienen IP en una subred interna y salen por NAT | Laboratorios, desarrollo |
| **bridge definida por el usuario** | Como bridge, con **DNS interno** por nombre de contenedor y aislamiento entre redes | **Recomendada** para conectar varios contenedores |
| **host** | El contenedor comparte la red del anfitrión (sin aislamiento ni NAT) | Rendimiento de red máximo; herramientas de diagnóstico; cuidado con conflictos de puertos |
| **none** | Sin red | Tareas aisladas (por ejemplo, procesar archivos) |
| **macvlan / ipvlan** | El contenedor obtiene una IP de la red física | Integración directa en la LAN (requiere soporte de red) |
| **overlay** | Red entre varios anfitriones (Docker Swarm) | Clústeres multinodo (en la práctica, Kubernetes, semana 58) |

### 2.2 La red bridge por defecto frente a una red definida por el usuario

| Aspecto | `bridge` por defecto | Red bridge definida por el usuario |
|---|---|---|
| Resolución de nombres entre contenedores | **No** (solo por IP; el antiguo `--link` está obsoleto) | **Sí**: el nombre del contenedor (y alias) resuelve a su IP |
| Aislamiento | Todos los contenedores sin red explícita comparten la red | Solo se comunican los conectados a la misma red |
| Conexión/desconexión en caliente | No | `docker network connect/disconnect` |
| Recomendación | Evitar para aplicaciones | **Usar** |

### 2.3 Publicación de puertos

| Opción | Efecto |
|---|---|
| `-p 5432:5432` | Publica el puerto 5432 del contenedor en el 5432 de **todas** las interfaces del anfitrión (`0.0.0.0` y `::`) |
| `-p 127.0.0.1:5432:5432` | Solo en la interfaz local del anfitrión |
| `-p 10.20.1.11:5432:5432` | Solo en una interfaz concreta |
| `-p 55432:5432` | Puerto distinto en el anfitrión |
| `-P` | Publica los puertos `EXPOSE` de la imagen en puertos aleatorios |
| Sin `-p` | El puerto solo es accesible desde los contenedores de la misma red |

`EXPOSE` en la imagen **solo documenta**; no publica nada.

### 2.4 Comandos de red

| Comando | Función |
|---|---|
| `docker network create [--driver bridge] [--subnet ...] [--internal] <red>` | Crear |
| `docker network ls` / `inspect <red>` | Listar / detalle (subred, contenedores conectados) |
| `docker network connect <red> <c> [--alias nombre]` | Conectar un contenedor (con alias DNS) |
| `docker network disconnect <red> <c>` | Desconectar |
| `docker run --network <red> --network-alias <alias>` | Conectar al crear |
| `docker port <c>` | Puertos publicados |

---

## 3. Arquitectura

### 3.1 Topología de un laboratorio de alta disponibilidad

```text
 Anfitrión
 ├── Red "frontend"  (bridge)                      ← publicada: 127.0.0.1:5000 (HAProxy), 127.0.0.1:6432 (PgBouncer)
 │     ├── haproxy  ────────────┐
 │     └── pgbouncer            │
 ├── Red "backend"  (bridge, --internal)          ← sin acceso al exterior ni puertos publicados
 │     ├── pg1, pg2, pg3 (Patroni + PostgreSQL)
 │     ├── etcd1, etcd2, etcd3
 │     ├── haproxy (también conectado aquí)
 │     └── pgbouncer (también conectado aquí)
 └── Red "admin"  (bridge)
       └── herramientas / monitorización
```

| Principio | Implementación |
|---|---|
| **Segmentación** | Redes separadas por función; un contenedor puede estar en varias |
| **Mínima exposición** | Solo los puntos de entrada (HAProxy/PgBouncer) publican puertos, en `127.0.0.1` o la interfaz necesaria |
| **Red interna** para datos y DCS | `--internal`: sin salida a Internet ni publicación |
| **Nombres estables** | Resolución DNS por nombre de contenedor/alias, nunca IP fijas en la configuración |

### 3.2 DNS interno

- En redes definidas por el usuario, Docker proporciona un **servidor DNS embebido** (`127.0.0.11` dentro del contenedor) que resuelve nombres de contenedor y alias.
- Los nombres de servicio de **Compose** (día 5) también se resuelven.
- Un alias compartido por varios contenedores (`--network-alias db`) devuelve varias IP (DNS round-robin): **no** es un balanceador consciente del rol de la base de datos (un cliente podría conectar a una réplica para escribir). Para HA se usa HAProxy con comprobaciones de la API de Patroni o una cadena de conexión multihost con `target_session_attrs` (S50).

### 3.3 Docker y el cortafuegos del anfitrión

Docker gestiona reglas **iptables/nftables** propias para el NAT y la publicación de puertos. Consecuencia crítica:

- Un puerto publicado con `-p 5432:5432` puede ser **accesible desde la red aunque** el cortafuegos del anfitrión (por ejemplo, reglas de `ufw` o de la cadena INPUT) parezca bloquearlo, porque el tráfico publicado se procesa en cadenas de **reenvío/NAT** que Docker gestiona antes.
- Controles correctos: **publicar solo en `127.0.0.1`** o en la interfaz interna, usar la cadena **`DOCKER-USER`** para reglas propias (Docker no la sobrescribe), o la integración con `firewalld` en las versiones que la soportan.
- Verificar desde **otro equipo** (no desde el anfitrión) qué puertos son realmente accesibles.

### 3.4 Modo `host` para bases de datos

| Ventajas | Inconvenientes |
|---|---|
| Sin NAT ni proxy: latencia y rendimiento de red nativos | Sin aislamiento de red: el puerto de la base de datos se abre directamente en el anfitrión |
| Las IP reales de los clientes llegan a la base de datos (útil para `pg_hba.conf`, auditoría) | Conflictos de puertos con otros servicios |
| Configuración de red sencilla en un anfitrión dedicado | No disponible igual en Docker Desktop |

En redes bridge con puertos publicados, PostgreSQL ve como origen la **IP de la puerta de enlace** del bridge (o la del proxy de Docker) para conexiones desde el exterior en algunas configuraciones: las reglas de `pg_hba.conf` por IP de cliente y la auditoría pueden perder precisión.

---

## 4. Funcionamiento interno

### 4.1 Conexión de un contenedor a una red bridge

1. Docker crea un par de interfaces virtuales (**veth**): un extremo dentro del namespace del contenedor (`eth0`), el otro conectado al puente del anfitrión (`docker0` o `br-<id>`).
2. Asigna una IP de la subred de la red (IPAM) y configura la ruta por defecto hacia la puerta de enlace del puente.
3. Configura el DNS embebido (redes definidas por el usuario).
4. Para el tráfico saliente aplica **NAT** (masquerade) con la IP del anfitrión.
5. Para los puertos publicados crea reglas **DNAT** (y, según configuración, un proceso `docker-proxy`).

### 4.2 PostgreSQL dentro de una red de contenedores

| Ajuste | Motivo |
|---|---|
| `listen_addresses = '*'` | Escuchar en la interfaz del contenedor (la imagen oficial ya lo configura así); con `localhost` solo sería accesible desde dentro del propio contenedor |
| `pg_hba.conf` | La imagen oficial añade una regla `host all all all <método>` (con contraseña `scram-sha-256` por defecto en versiones recientes); en entornos más allá del laboratorio, sustituirla por reglas por subred y usuario, con `hostssl` |
| Nombres en lugar de IP | Las IP de los contenedores cambian al recrearlos; usar nombres en `primary_conninfo`, configuración de Patroni, PgBouncer |
| `POSTGRES_HOST_AUTH_METHOD=trust` | Desactiva las contraseñas para todas las conexiones: **nunca** fuera de pruebas locales aisladas |

### 4.3 Oracle dentro de una red de contenedores

- El **listener** escucha en el puerto 1521 del contenedor; los clientes usan `host:puerto/servicio` (Easy Connect, S54D3).
- Cuando el cliente está fuera del contenedor, el nombre o la IP que se usa es la **del anfitrión** y el puerto publicado; si el listener devuelve direcciones internas (por ejemplo, en redirecciones de servicios o con `LOCAL_LISTENER`), la conexión puede fallar: puede ser necesario ajustar el registro de servicios o usar el modo `host`.
- El puerto de Enterprise Manager Express (5500) y otros solo deben publicarse si se necesitan.

### 4.4 Diagnóstico de conectividad

| Problema | Comprobación |
|---|---|
| "Connection refused" desde otro contenedor | ¿Están en la **misma red**? ¿La base de datos escucha (`ss -ltnp` dentro)? ¿`listen_addresses`? |
| "could not translate host name" | ¿Red **definida por el usuario**? ¿Nombre correcto? (`getent hosts pg1` dentro) |
| "no pg_hba.conf entry for host" | Regla para la subred del contenedor de origen |
| Acceso desde el anfitrión pero no desde fuera | Publicado en `127.0.0.1`; cortafuegos (`DOCKER-USER`) |
| Acceso desde fuera **no deseado** | Publicado en `0.0.0.0`; reglas de Docker por delante del cortafuegos |
| Latencia elevada | NAT/proxy; considerar modo `host` o red macvlan para cargas exigentes |

Herramientas: un contenedor auxiliar con utilidades de red conectado a la misma red (`docker run --rm -it --network backend nicolaka/netshoot`, o una imagen con `psql`/`pg_isready`).

---

## 5. Conceptos técnicos importantes

### 5.1 Seguridad de red para bases de datos en contenedores

| Control | Implementación |
|---|---|
| No publicar la base de datos si no es necesario | Acceso solo desde la red de contenedores |
| Publicar en interfaces concretas | `127.0.0.1:` o IP interna |
| Redes internas | `--internal` para datos y DCS |
| Cifrado | TLS en PostgreSQL (`hostssl`, certificados montados) y en Oracle (TCPS / cifrado nativo) |
| Autenticación | `scram-sha-256`; nunca `trust` |
| Reglas de cortafuegos que funcionen con Docker | `DOCKER-USER`, integración con firewalld; verificación externa |
| Mínimo privilegio entre servicios | Redes separadas por función; usuarios de base de datos distintos por cliente |

### 5.2 Rendimiento

- El bridge con NAT añade una pequeña latencia; para la mayoría de usos de desarrollo y laboratorio es despreciable.
- Para pruebas de rendimiento o cargas con muchas conexiones cortas, la latencia de red influye: medir con la topología real o usar `host`.
- El **MTU** de las redes overlay o de entornos con túneles puede provocar fragmentación y bloqueos de conexiones con paquetes grandes.

### 5.3 IPv6 y direccionamiento

- Las redes de Docker pueden tener subredes IPv4 e IPv6; publicar en `0.0.0.0` puede implicar también `::` según la configuración.
- Definir subredes explícitas (`--subnet`) evita **conflictos** con las redes corporativas (por ejemplo, si la subred por defecto de Docker coincide con la de una oficina o VPN, se pierde conectividad con ella).

---

## 6. Ejemplos ilustrativos

### 6.1 Primario y réplica en una red definida por el usuario

```bash
docker network create --driver bridge --subnet 172.30.10.0/24 --internal pg_backend
docker network create --driver bridge --subnet 172.30.20.0/24 pg_frontend

docker run -d --name pg1 --network pg_backend \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
  -v "$PWD/secretos/pg_password:/run/secrets/pg_password:ro" \
  -v pgdata_pg1:/var/lib/postgresql/data \
  postgres:17.2 -c wal_level=replica -c max_wal_senders=5

# Desde la réplica se conecta por nombre ("pg1"), no por IP
docker run --rm --network pg_backend postgres:17.2 pg_isready -h pg1 -p 5432
# pg1:5432 - accepting connections
```

**Qué representa:** la base de datos solo es alcanzable desde la red interna `pg_backend` (sin salida a Internet ni puertos publicados), y los demás contenedores la localizan por su nombre. La réplica se inicializaría con `pg_basebackup -h pg1 ...` (S44).

### 6.2 Publicación segura del punto de entrada

```bash
docker run -d --name pgbouncer \
  --network pg_frontend \
  -p 127.0.0.1:6432:6432 \
  -v "$PWD/pgbouncer:/etc/pgbouncer:ro" \
  registro.interno.example.com/dba/pgbouncer:1.23.1

docker network connect pg_backend pgbouncer        # también en la red de datos
```

**Qué representa:** solo PgBouncer publica un puerto, y únicamente en la interfaz local del anfitrión; está conectado a la red de clientes y a la red interna donde vive la base de datos (la imagen de PgBouncer es ilustrativa).

### 6.3 Regla en `DOCKER-USER` para restringir el acceso a un puerto publicado

```bash
# Permitir el puerto publicado 5432 solo desde la red de administración 10.50.0.0/24
iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 5432 ! -s 10.50.0.0/24 -j DROP
```

**Qué representa:** las reglas del administrador en la cadena `DOCKER-USER` se evalúan antes que las de Docker para el tráfico reenviado a contenedores, a diferencia de las reglas en INPUT. (La sintaxis exacta depende de iptables/nftables y de la versión de Docker; la integración con firewalld es una alternativa en las distribuciones que la usan.)

### 6.4 Reglas de `pg_hba.conf` para una red de contenedores

```text
# pg_hba.conf montado (en lugar de la regla genérica de la imagen)
local    all          postgres                              peer
hostssl  all          all            172.30.10.0/24         scram-sha-256   # red backend
hostssl  replication  replicador     172.30.10.0/24         scram-sha-256
hostssl  erp          app_erp        172.30.20.0/24         scram-sha-256   # red frontend (vía PgBouncer)
host     all          all            0.0.0.0/0              reject
```

**Qué representa:** acceso restringido por subred de contenedores, usuario y base de datos, con TLS obligatorio y rechazo explícito del resto; requiere subredes fijas definidas al crear las redes.

### 6.5 Diagnóstico con un contenedor auxiliar

```bash
docker run --rm -it --network pg_backend nicolaka/netshoot bash
# dig pg1                       → IP del contenedor pg1
# nc -zv pg1 5432               → puerto abierto
# exit
docker network inspect pg_backend -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
```

**Qué representa:** comprobación de DNS y conectividad desde dentro de la misma red, y listado de los contenedores conectados con sus direcciones.

### 6.6 Conexión a Oracle publicada solo localmente

```bash
docker run -d --name ora-free -p 127.0.0.1:1521:1521 -v oradata_free:/opt/oracle/oradata \
  container-registry.oracle.com/database/free:23.6.0.0
sqlplus system@//127.0.0.1:1521/FREEPDB1
```

**Qué representa:** el listener accesible solo desde el anfitrión, con conexión Easy Connect al servicio de la PDB (nombres de servicio y etiquetas según la imagen y versión).

---

## 7. Redes en PostgreSQL y Oracle en contenedores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Puerto | 5432 | 1521 (listener), 5500 (EM Express), 2484 (TCPS) según configuración |
| Escucha | `listen_addresses='*'` (imagen oficial) | Listener en todas las interfaces del contenedor |
| Control de acceso | `pg_hba.conf` por subred/usuario/BD | `sqlnet.ora` (`TCP.INVITED_NODES`), usuarios, Database Vault |
| Nombres | Nombres de contenedor/servicio en `conninfo`, Patroni, PgBouncer | Nombres de host y servicios; cuidado con direcciones internas devueltas por el listener |
| Balanceo con conciencia de rol | HAProxy + API de Patroni; `target_session_attrs` | Servicios basados en rol (Data Guard), SCAN en RAC |

---

## 8. Enfoque profesional DBA

- **Usar redes definidas por el usuario**, segmentadas por función y con subredes explícitas.
- **No publicar la base de datos** salvo necesidad; publicar puntos de entrada en `127.0.0.1` o interfaces internas.
- **Redes `--internal`** para datos y DCS en laboratorios de HA.
- **Conectar por nombre**, nunca por IP de contenedor.
- **Restringir `pg_hba.conf`** a las subredes de contenedores; nunca `trust`; TLS.
- **Tener en cuenta que Docker altera el cortafuegos**: `DOCKER-USER`, verificación externa.
- **Diagnosticar** con contenedores auxiliares en la misma red.

---

## 9. Consideraciones técnicas

- **La red bridge por defecto** no resuelve nombres.
- **`-p` sin IP** publica en todas las interfaces, incluidas las públicas.
- **Las reglas de Docker** pueden saltarse el cortafuegos del anfitrión.
- **Las IP de los contenedores** cambian al recrearlos.
- **El DNS round-robin** no distingue entre primario y réplica.
- **Las subredes por defecto** pueden coincidir con redes corporativas.
- **NAT** puede ocultar la IP real del cliente a la base de datos.
- **Oracle** puede devolver direcciones internas del contenedor en redirecciones del listener.

---

## 10. Resumen conceptual

- Cada contenedor tiene su **namespace de red**; Docker lo conecta mediante **controladores**: `bridge`, **bridge definida por el usuario** (con DNS interno), `host`, `none`, `macvlan`/`ipvlan`, `overlay`.
- **Publicación de puertos** (`-p`), preferiblemente en **`127.0.0.1`** o interfaces internas; `EXPOSE` solo documenta.
- **Segmentación**: redes por función, `--internal` para datos y DCS, puntos de entrada controlados (HAProxy, PgBouncer).
- **Seguridad**: Docker modifica iptables (usar `DOCKER-USER`), `pg_hba.conf` por subred, TLS, nada de `trust`.
- **Nombres** en lugar de IP; el DNS no reemplaza al balanceo consciente del rol.

---

## 11. Referencias y documentación

- [Docker — Networking overview](https://docs.docker.com/engine/network/)
- [Docker — Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker — Host network driver](https://docs.docker.com/engine/network/drivers/host/)
- [Docker — Packet filtering and firewalls (DOCKER-USER)](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Docker Hub — postgres (POSTGRES_HOST_AUTH_METHOD, pg_hba)](https://hub.docker.com/_/postgres)
- [PostgreSQL — The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — Connection Settings (listen_addresses)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [Oracle Database Net Services Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)

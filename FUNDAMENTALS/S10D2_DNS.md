# DNS

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia el **Sistema de Nombres de Dominio** (DNS) y la **resolución de nombres** en Linux, desde el punto de vista de un DBA: la jerarquía de DNS, los servidores autoritativos y recursivos, los tipos de registro, el **TTL** y la caché, la resolución en Linux (`/etc/hosts`, `/etc/resolv.conf`, NSS, `systemd-resolved`, `getaddrinfo`), y la relación de DNS con las bases de datos: el nombre del servidor en la instalación de Oracle, los nombres **SCAN** y **VIP** de Oracle RAC, los métodos de nombres de Oracle Net, las cadenas de conexión con varios equipos de PostgreSQL, los nombres en `pg_hba.conf` y `log_hostname`, la **conmutación por error basada en DNS** y la caché de DNS en los clientes, y los problemas de lentitud y de conexión causados por DNS. La pila TCP/IP se estudió en [S10D1](S10D1_TCP_IP.md); los puertos y sockets se estudian en [S10D3](S10D3_PUERTOS_SOCKETS.md), y la verificación de nombres en los certificados, en [S10D5](S10D5_TLS_CERTIFICADOS.md). Los métodos de conexión de cada motor se presentaron en [S1D3](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md). Versiones de referencia: distribuciones Linux actuales, PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Las redes funcionan con **direcciones IP** ([S10D1](S10D1_TCP_IP.md)), pero las personas y las configuraciones usan **nombres**: `db-ventas.empresa.local`, `erp-scan.empresa.local`, `standby01.empresa.local`. El **DNS** (*Domain Name System*) es el sistema distribuido que traduce nombres a direcciones (y viceversa).

Usar nombres en lugar de direcciones tiene ventajas claras: las direcciones pueden cambiar (migración de servidor, conmutación a un standby, cambio de red) sin modificar las cadenas de conexión de todas las aplicaciones. Pero introduce una **dependencia**: si el DNS falla, es lento o devuelve una respuesta incorrecta, las conexiones fallan, se ralentizan o van al servidor equivocado.

Para un DBA, DNS aparece constantemente:

- **Instalación de Oracle:** el nombre del servidor debe resolverse correctamente; Oracle RAC exige nombres **SCAN** resueltos por DNS (o por GNS) y nombres **VIP** por nodo.
- **Cadenas de conexión:** los clientes de PostgreSQL y Oracle se conectan habitualmente por nombre, y los nombres pueden apuntar a varias direcciones (varios nodos, primario y réplicas).
- **Alta disponibilidad:** muchas soluciones de conmutación por error (incluidos los servicios gestionados en la nube) cambian el registro DNS para que el nombre apunte al nuevo primario; su eficacia depende del **TTL** y de las **cachés** de los clientes.
- **Seguridad y control de acceso:** las reglas por nombre en `pg_hba.conf`, la autenticación Kerberos y la verificación de certificados TLS dependen de nombres correctamente resueltos.
- **Diagnóstico:** un DNS lento hace lentas las conexiones (por ejemplo, por búsquedas inversas), y un DNS mal configurado produce errores que parecen de la base o de la red.

---

## 2. Fundamentos y conceptos

### 2.1. Nombres de dominio y jerarquía

El espacio de nombres de DNS es un **árbol jerárquico**:

```text
                          . (raíz)
            ┌─────────────┼──────────────┐
           com           org            local / interno (dominios privados)
            │                              │
         empresa                        empresa
            │                              │
     www, mail, ...          db-ventas, erp-scan, standby01, ...
```

- Un **nombre de dominio completamente calificado** (**FQDN**, *Fully Qualified Domain Name*) incluye todos los niveles hasta la raíz: `db-ventas.empresa.local.` (el punto final, normalmente omitido, representa la raíz).
- Cada nivel es una **etiqueta**; el conjunto de nombres gestionados por una misma autoridad es una **zona** (por ejemplo, la zona `empresa.local`).
- Las organizaciones suelen tener un **DNS interno** (con nombres solo resolubles dentro de la red corporativa) y un **DNS externo** (público). Cuando el mismo nombre se resuelve de forma distinta desde dentro y desde fuera, se habla de **DNS de horizonte dividido** (*split-horizon*).

### 2.2. Tipos de servidores DNS

| Tipo | Función |
| --- | --- |
| **Servidor autoritativo** | Contiene los datos de una **zona** y responde con autoridad sobre ella (por ejemplo, los servidores DNS de la empresa para `empresa.local`) |
| **Resolvedor recursivo** (*recursive resolver*) | Recibe la consulta del cliente, la resuelve preguntando a la raíz, a los servidores del dominio de nivel superior y a los autoritativos, y **guarda en caché** las respuestas. En una empresa, suelen ser los servidores DNS internos o los del controlador de dominio |
| **Resolvedor del cliente** (*stub resolver*) | La parte del sistema operativo del cliente que envía las consultas al resolvedor recursivo configurado (en Linux, las funciones de `glibc` o `systemd-resolved`) |
| Servidor de caché local | Cachés en el propio equipo (`systemd-resolved`, `nscd`, `dnsmasq`) que evitan repetir consultas |

### 2.3. Tipos de registro

| Registro | Contenido | Uso relevante |
| --- | --- | --- |
| **A** | Nombre → dirección **IPv4** | Nombre del servidor de base de datos |
| **AAAA** | Nombre → dirección **IPv6** | Servidores con IPv6 |
| **CNAME** | Nombre → **otro nombre** (alias) | Alias de servicio (`db-ventas` → `pgsrv03`), puntos de conexión de servicios en la nube |
| **PTR** | Dirección → nombre (**resolución inversa**) | Registros, autenticación, reglas por nombre |
| **SRV** | Servicio → equipo y puerto, con prioridad y peso | Descubrimiento de servicios (Kerberos, LDAP, Active Directory) |
| **NS** | Servidores autoritativos de una zona | Delegación |
| **SOA** | Datos de la zona (número de serie, tiempos de refresco, TTL negativo) | Administración de la zona |
| **TXT** | Texto libre | Verificaciones, políticas de correo |
| MX | Servidores de correo | Notificaciones por correo desde la base |

Un nombre puede tener **varios registros A** (o AAAA): el servidor devuelve todas las direcciones, a menudo rotando su orden en cada respuesta (*round-robin*). Es el mecanismo de los nombres **SCAN** de Oracle RAC (sección 3.4).

### 2.4. Resolución directa e inversa

- **Resolución directa:** nombre → dirección (registros A/AAAA).
- **Resolución inversa:** dirección → nombre, mediante registros **PTR** en zonas especiales (`in-addr.arpa` para IPv4: la dirección `10.0.4.21` se busca como `21.4.0.10.in-addr.arpa`; `ip6.arpa` para IPv6).

La resolución inversa no está garantizada: muchas direcciones no tienen PTR, o tienen uno que no coincide con el nombre directo. Las comprobaciones de seguridad que usan nombres a partir de direcciones hacen una **resolución inversa confirmada** (*forward-confirmed reverse DNS*): obtener el nombre por PTR y comprobar que ese nombre resuelve, a su vez, a la misma dirección.

### 2.5. TTL y caché

Cada registro tiene un **TTL** (*Time To Live*): el tiempo, en segundos, que los resolvedores y clientes pueden **guardar en caché** la respuesta antes de volver a consultarla.

- **TTL largo** (horas, días): menos consultas, más rápidas; pero un cambio de dirección tarda en propagarse a todos los clientes.
- **TTL corto** (segundos o pocos minutos): cambios rápidos (útil para conmutaciones por error); más consultas y más dependencia de la disponibilidad del DNS.
- Las **respuestas negativas** ("ese nombre no existe", *NXDOMAIN*) también se guardan en caché durante el TTL negativo de la zona: un nombre consultado antes de crearse puede seguir "sin existir" un tiempo después de crearlo.

El TTL que fija el servidor autoritativo es un **máximo**; pero algunos componentes **ignoran** el TTL y guardan las respuestas más tiempo (sección 4.3), lo cual es crítico para la conmutación por error basada en DNS.

### 2.6. Nombre del equipo

Cada servidor tiene un **nombre de equipo** (*hostname*), configurado con `hostnamectl set-hostname` (y guardado en `/etc/hostname`). Puede ser un nombre corto (`dbsrv01`) o un FQDN (`dbsrv01.empresa.local`), según la convención de la organización.

Es importante que:

- El nombre del equipo **se resuelva** a la dirección correcta del propio servidor (por DNS o en `/etc/hosts`), y no a `127.0.0.1` u otra dirección de bucle local (algunas distribuciones añaden por defecto una línea así en `/etc/hosts`, que confunde a software como Oracle).
- La resolución **directa e inversa** sean coherentes.
- El nombre **no cambie** después de instalar software que lo registra (Oracle lo guarda en `listener.ora`, en la configuración de Grid Infrastructure, en el inventario y en los registros de diagnóstico; cambiarlo después exige procedimientos específicos).

---

## 3. Arquitectura y componentes

### 3.1. La resolución de nombres en Linux

Cuando un programa (un cliente de base de datos, el listener, `ssh`) necesita la dirección de un nombre, llama a la función **`getaddrinfo()`** de `glibc`, que sigue la configuración del **NSS** (*Name Service Switch*):

```text
 Programa → getaddrinfo("db-ventas.empresa.local")
              │
              ▼
 /etc/nsswitch.conf    →   hosts: files dns myhostname
              │
     ┌────────┴──────────────────┐
     ▼                           ▼
 "files": /etc/hosts      "dns": resolvedor (según /etc/resolv.conf o systemd-resolved)
                                  │
                                  ▼
                     Resolvedor recursivo de la empresa → servidores autoritativos
```

| Archivo o componente | Función |
| --- | --- |
| **`/etc/nsswitch.conf`** | Orden de las fuentes para cada tipo de información; para nombres de equipos, habitualmente `hosts: files dns` (primero `/etc/hosts`, luego DNS) |
| **`/etc/hosts`** | Tabla local de nombres y direcciones; tiene prioridad sobre DNS con la configuración habitual |
| **`/etc/resolv.conf`** | Servidores DNS (`nameserver`), dominios de búsqueda (`search`), opciones (`timeout`, `attempts`, `rotate`, `ndots`) |
| **`systemd-resolved`** | Servicio de resolución con caché local; en las distribuciones que lo usan, `/etc/resolv.conf` apunta al servidor local `127.0.0.53` y la configuración real se consulta con `resolvectl status` |
| `nscd` / `sssd` | Cachés de servicios de nombres (en entornos con directorios corporativos) |
| `/etc/gai.conf` | Preferencias de orden entre direcciones IPv6 e IPv4 devueltas por `getaddrinfo` |

### 3.2. `/etc/resolv.conf`

```ini
# /etc/resolv.conf
search empresa.local dc.empresa.local
nameserver 10.0.1.10
nameserver 10.0.1.11
options timeout:2 attempts:2 rotate
```

| Directiva | Efecto |
| --- | --- |
| `nameserver` | Resolvedores recursivos a consultar (hasta 3), en orden |
| **`search`** | Dominios que se **añaden** a los nombres que no tienen suficientes puntos: `db-ventas` se busca como `db-ventas.empresa.local`, luego `db-ventas.dc.empresa.local` |
| `options ndots:n` | Número de puntos a partir del cual un nombre se considera completo y se busca primero tal cual (por defecto 1) |
| **`options timeout:n`** | Tiempo de espera por consulta a cada servidor (por defecto **5 segundos**) |
| **`options attempts:n`** | Número de rondas de intentos por todos los servidores (por defecto 2) |
| `options rotate` | Repartir las consultas entre los servidores en lugar de usar siempre el primero |

Con los valores por defecto, si el **primer** servidor DNS está caído, **cada** resolución tarda al menos 5 segundos antes de pasar al segundo. Con varios dominios de búsqueda y nombres cortos, una resolución puede multiplicar ese retraso. Es una causa clásica de **conexiones lentas** "a veces".

### 3.3. Herramientas de consulta

| Herramienta | Funcionamiento | Uso |
| --- | --- | --- |
| **`getent hosts nombre`** / `getent ahosts nombre` | Resuelve **igual que las aplicaciones** (NSS: `/etc/hosts`, DNS, cachés) | Comprobar qué dirección obtendrá realmente un cliente o la base |
| **`dig nombre [tipo] [@servidor]`** | Consulta **DNS directamente** (no lee `/etc/hosts`), con todos los detalles: registros, TTL, servidor que respondió, tiempo de respuesta | Diagnóstico de DNS, TTL, registros múltiples |
| `host nombre`, `nslookup nombre` | Consultas DNS sencillas | Comprobaciones rápidas |
| `dig -x dirección` | Resolución inversa | Comprobar PTR |
| `resolvectl query nombre`, `resolvectl status` | Consultas y estado de `systemd-resolved` | Sistemas con `systemd-resolved` |

Una diferencia importante: `dig` y `nslookup` **no** consultan `/etc/hosts`, mientras que las aplicaciones sí. Si `dig` devuelve una dirección y la aplicación se conecta a otra, la causa suele ser una entrada en `/etc/hosts` (o una caché local). **`getent`** es la herramienta que reproduce lo que ve la aplicación.

### 3.4. DNS en Oracle

#### Nombre del servidor e instalación

El instalador de Oracle comprueba que el nombre del equipo se resuelve correctamente. En **Grid Infrastructure** y **RAC**, la configuración de nombres es un requisito previo estricto:

| Nombre | Por nodo o por clúster | Resolución |
| --- | --- | --- |
| Nombre público del nodo | Uno por nodo | DNS (y `/etc/hosts`) |
| **Nombre VIP** del nodo | Uno por nodo | DNS (y `/etc/hosts`) |
| Nombres de la interconexión privada | Uno por nodo y red privada | `/etc/hosts` habitualmente (red no enrutada) |
| **Nombre SCAN** | Uno por clúster, con **tres direcciones** | **DNS** con tres registros A en *round-robin* (o **GNS**, *Grid Naming Service*, que delega una subzona al clúster); **no** se recomienda en `/etc/hosts`, porque solo admitiría una dirección |

El **SCAN** (*Single Client Access Name*) permite a los clientes conectarse a un **único nombre** para todo el clúster, independientemente de cuántos nodos tenga o de cuáles estén activos: el cliente resuelve el SCAN a sus tres direcciones, se conecta a uno de los **listeners SCAN**, y este redirige la conexión al listener local del nodo menos cargado que ofrece el servicio solicitado. Así, añadir o quitar nodos no obliga a cambiar las cadenas de conexión.

#### Métodos de nombres de Oracle Net

Oracle Net traduce un **identificador de conexión** (por ejemplo, `ERP`) a un **descriptor** con equipo, puerto y servicio, mediante los **métodos de nombres** (*naming methods*), configurados en el orden de `NAMES.DIRECTORY_PATH` de `sqlnet.ora`:

| Método | Funcionamiento |
| --- | --- |
| **`TNSNAMES`** (nombres locales) | Archivo `tnsnames.ora` en cada cliente |
| **`EZCONNECT`** | El propio texto de conexión contiene equipo, puerto y servicio: `db-ventas.empresa.local:1521/erp.empresa.local`; desde 19c, *EZConnect Plus* admite además parámetros |
| `LDAP` (nombres de directorio) | Descriptores centralizados en un directorio (Oracle Internet Directory, Active Directory) |
| `HOSTNAME` (obsoleto) | El nombre del equipo como identificador |

En todos ellos, el **equipo** de destino se escribe normalmente como un **nombre DNS**, que se resuelve en cada conexión (sujeto a las cachés del cliente). Centralizar las cadenas de conexión (LDAP, archivos `tnsnames.ora` gestionados centralmente, o nombres DNS estables por servicio) reduce el trabajo de cambiar de servidor.

### 3.5. DNS en PostgreSQL

| Aspecto | Comportamiento |
| --- | --- |
| **Cadenas de conexión** (libpq) | `host` puede ser un nombre; si se resuelve a **varias direcciones**, libpq intenta conectarse a cada una en orden hasta lograrlo. Además, `host` admite una **lista** de equipos (`host=db1,db2,db3`) |
| **`target_session_attrs`** | Con varios equipos, elige el adecuado según su estado: `read-write` (el primario), `read-only`, `primary`, `standby`, `prefer-standby` (14+) |
| **`load_balance_hosts=random`** (16+) | Reparte las conexiones entre los equipos y direcciones de forma aleatoria |
| **`listen_addresses`** | Puede contener nombres, que se resuelven al arrancar |
| **Nombres en `pg_hba.conf`** | Se puede indicar un nombre de equipo como dirección de origen; PostgreSQL hace una **resolución inversa** de la dirección del cliente y comprueba que coincide con el nombre, y después una **resolución directa** de confirmación (sección 4.2) |
| **`log_hostname`** | Si está activo, PostgreSQL hace una resolución inversa de la dirección de cada cliente para registrar su nombre; **desactivado por defecto** por el costo que añade a cada conexión |

### 3.6. DNS en entornos de alta disponibilidad y nube

Muchas soluciones de alta disponibilidad usan DNS para dirigir a los clientes al primario:

| Solución | Uso de DNS |
| --- | --- |
| Servicios gestionados en la nube (por ejemplo, Amazon RDS/Aurora, Azure Database, Cloud SQL) | Un **punto de conexión** (*endpoint*) con nombre DNS, a menudo un **CNAME**, que se actualiza para apuntar al nuevo primario tras una conmutación por error |
| Patroni y otros orquestadores de PostgreSQL | Pueden integrarse con DNS (o con Consul, que ofrece DNS), aunque es más habitual usar una **IP virtual** o un **proxy** (HAProxy, PgBouncer) |
| Oracle RAC | SCAN y VIP (las VIP se mueven entre nodos; el DNS no cambia) |
| Oracle Data Guard | Habitualmente, **listas de direcciones** en los descriptores de conexión y servicios por rol, en lugar de cambiar el DNS |

Ventajas y limitaciones de la conmutación por DNS frente a otras técnicas:

| Técnica | Velocidad de la conmutación para los clientes | Limitaciones |
| --- | --- | --- |
| **Cambio de DNS** | Depende del **TTL** y de las **cachés** de cada cliente | Clientes que ignoran el TTL; conexiones ya abiertas en los pools siguen en el servidor antiguo |
| **IP virtual** (VIP) que se mueve al nuevo primario | Inmediata en la misma red | Requiere que los servidores estén en la misma subred (o soporte del proveedor) |
| **Proxy o balanceador** | Inmediata | Un componente más que debe ser redundante |
| **Lista de equipos en el cliente** (libpq, descriptores de Oracle) | Inmediata en nuevas conexiones | Configuración en cada cliente |

---

## 4. Funcionamiento interno

### 4.1. Resolución de un nombre paso a paso

Para `psql "host=db-ventas dbname=erp"` en un cliente Linux:

1. libpq llama a `getaddrinfo("db-ventas", "5432", ...)`.
2. NSS consulta `/etc/hosts`: no hay entrada.
3. NSS pasa al resolvedor DNS. Como `db-ventas` tiene menos puntos que `ndots`, el resolvedor prueba los **dominios de búsqueda**: consulta `db-ventas.empresa.local` (registros A y AAAA) al primer `nameserver`.
4. El resolvedor recursivo de la empresa busca en su caché; si no lo tiene, consulta al servidor autoritativo de `empresa.local`, obtiene la respuesta con su TTL y la guarda en caché.
5. `getaddrinfo` devuelve la lista de direcciones (IPv6 e IPv4, ordenadas según `gai.conf`).
6. libpq intenta conectar con la primera; si falla, con la siguiente.

Si el primer `nameserver` no responde, el paso 3 espera `timeout` segundos antes de probar el siguiente; si hay varios dominios de búsqueda y el nombre no existe en el primero, se repite para cada uno. Todo esto ocurre **antes** de que el cliente envíe el primer paquete a la base de datos.

### 4.2. Resolución inversa en el servidor y su costo

Algunas funciones del servidor resuelven la **dirección del cliente** a un nombre:

| Situación | Motor o servicio |
| --- | --- |
| `log_hostname = on` | PostgreSQL: en cada conexión |
| Reglas con nombres de equipo en `pg_hba.conf` | PostgreSQL: en cada conexión que evalúa esas reglas (resolución inversa y luego directa de confirmación) |
| `UseDNS yes` en SSH | `sshd`: en cada conexión (desactivado por defecto en versiones recientes de OpenSSH) |
| Registro de conexiones en Oracle | El listener registra la dirección; algunas funciones de auditoría y `TCP.INVITED_NODES` con nombres requieren resolución |

Si el DNS es lento o la dirección no tiene registro PTR (y el servidor DNS tarda en responder negativamente), **cada conexión** se retrasa. El síntoma típico: conexiones que tardan varios segundos en establecerse, mientras la base de datos está ociosa. Por eso:

- `log_hostname` se mantiene **desactivado** salvo necesidad.
- En `pg_hba.conf` se prefieren **direcciones o rangos CIDR** a nombres de equipo.
- Si se usan nombres, la resolución inversa debe ser **rápida y coherente** (registros PTR correctos).

### 4.3. Cachés de DNS en los clientes

El TTL del registro solo se respeta si todos los niveles de caché lo respetan. Niveles típicos:

| Nivel | Comportamiento |
| --- | --- |
| Resolvedor recursivo corporativo | Respeta el TTL (puede tener un mínimo y un máximo configurados) |
| `systemd-resolved`, `nscd`, `dnsmasq` en el equipo cliente | Respetan el TTL en general (configurable) |
| **Máquina virtual de Java** (JVM) | Guarda en caché las resoluciones con éxito según la propiedad de seguridad **`networkaddress.cache.ttl`**: en versiones modernas sin gestor de seguridad, 30 segundos por defecto; históricamente, con gestor de seguridad, **indefinidamente**. Muchas aplicaciones Java no "ven" un cambio de DNS hasta reiniciarse |
| Otros entornos de ejecución y bibliotecas | Comportamientos variables; algunas cachés propias ignoran el TTL |
| **Pools de conexiones** | Las conexiones **ya abiertas** siguen conectadas a la dirección antigua independientemente del DNS: tras una conmutación, hay que **renovarlas** (validación, tiempo máximo de vida, reinicio del pool) |

Consecuencia: en una conmutación por error basada en DNS, un TTL de 30 segundos en el registro no garantiza que todas las aplicaciones apunten al nuevo primario en 30 segundos. Hay que verificar el comportamiento de **cada** tipo de cliente y de pool.

### 4.4. Orden de direcciones: IPv6 frente a IPv4

Si un nombre tiene registros A y AAAA, `getaddrinfo` ordena las direcciones según las reglas de selección de direcciones (RFC 6724, ajustables en `/etc/gai.conf`), que normalmente **prefieren IPv6**. Si el servidor tiene dirección IPv6 en el DNS pero la base **no escucha** en IPv6 (o un cortafuegos la bloquea), el cliente intenta primero la dirección IPv6:

- Con un rechazo rápido (`RST`), pasa enseguida a IPv4: solo un pequeño retraso.
- Con un descarte silencioso, espera el *timeout* de conexión antes de probar IPv4: conexiones lentas o fallidas según el `connect_timeout` del cliente.

La solución es la coherencia: si el DNS publica una dirección IPv6, la base y los cortafuegos deben aceptarla; si no, no publicarla.

### 4.5. Fallos de DNS y su impacto en la base de datos

| Fallo | Efecto |
| --- | --- |
| DNS caído | Nuevas conexiones por nombre fallan (`could not translate host name`, `ORA-12545`/`ORA-12154`); las conexiones abiertas no se ven afectadas |
| Primer servidor DNS caído, segundo funcionando | Retraso de `timeout` segundos en cada resolución |
| Nombre que resuelve a una dirección antigua (caché, `/etc/hosts` olvidado) | Conexiones al servidor equivocado (riesgo grave tras una conmutación: escribir en el antiguo primario si sigue aceptando escrituras) |
| Resolución inversa lenta | Conexiones lentas cuando el servidor hace búsquedas inversas |
| Nombre del servidor resuelto a `127.0.0.1` | Software que publica una dirección inaccesible para otros (por ejemplo, registros de servicios del listener), fallos en la instalación de Oracle |
| SCAN con una sola dirección (`/etc/hosts`) | Sin reparto de carga ni redundancia del SCAN |

---

## 5. Conceptos técnicos importantes

### 5.1. `/etc/hosts` en servidores de bases de datos

`/etc/hosts` tiene prioridad sobre DNS con la configuración habitual de NSS. Es útil para:

- Resolver el **propio nombre** del servidor de forma independiente del DNS.
- Nombres de la **interconexión privada** de RAC (red no presente en el DNS).
- Entornos de laboratorio sin DNS.

Pero es peligroso como sustituto del DNS en producción:

- Una entrada olvidada **anula** los cambios de DNS (por ejemplo, tras una migración o una conmutación).
- Debe mantenerse sincronizada a mano en todos los servidores.
- No admite varias direcciones por nombre con el reparto que hace DNS (necesario para SCAN).

La práctica recomendada es documentar cada entrada de `/etc/hosts` de los servidores de bases de datos y revisarla en las migraciones y conmutaciones.

### 5.2. Nombres de servicio estables

Una buena práctica de arquitectura es que las aplicaciones se conecten a **nombres de servicio** (alias) y no a nombres de servidores físicos:

| Nombre | Apunta a | Ventaja |
| --- | --- | --- |
| `pgsrv03.empresa.local` | El servidor físico | Identifica la máquina |
| **`db-ventas.empresa.local`** (CNAME o A) | El servidor que hoy ofrece la base de ventas | Migrar la base a otro servidor solo requiere cambiar el alias |
| **`db-ventas-ro.empresa.local`** | Las réplicas de lectura | Separar el tráfico de lectura |

En Oracle, el concepto equivalente es el **nombre del servicio** (`SERVICE_NAME`): las aplicaciones se conectan a un servicio (`erp.empresa.local`), no a una instancia, y el servicio puede moverse entre instancias o entre primario y standby (servicios basados en el rol de Data Guard).

### 5.3. DNS y TLS

La **verificación del certificado** de un servidor en TLS ([S10D5](S10D5_TLS_CERTIFICADOS.md)) comprueba que el **nombre** con el que el cliente se conecta figura en el certificado. Por eso:

- Si las aplicaciones se conectan por un alias (`db-ventas.empresa.local`), el certificado del servidor debe incluir ese alias (en sus **nombres alternativos**, *Subject Alternative Names*), además del nombre físico.
- Conectarse por dirección IP hace fallar la verificación estricta (`sslmode=verify-full` en PostgreSQL; `SSL_SERVER_DN_MATCH` en Oracle), salvo que la IP figure en el certificado.
- Un DNS manipulado no permite suplantar a un servidor cuyo certificado se verifica correctamente: TLS con verificación de nombre es la protección práctica contra la **suplantación de DNS**.

### 5.4. Seguridad de DNS

- **Suplantación y envenenamiento de caché** (*spoofing*, *cache poisoning*): un atacante hace que un resolvedor devuelva una dirección falsa, dirigiendo las conexiones a un servidor bajo su control. Para una base de datos, el riesgo es entregar credenciales o datos a un impostor; la protección efectiva es **TLS con verificación del nombre** y autenticación que no exponga contraseñas (SCRAM en PostgreSQL).
- **DNSSEC** añade firmas criptográficas a las respuestas de DNS; su uso en redes corporativas internas es variable.
- Los servidores de bases de datos deben usar **resolvedores corporativos** controlados, no resolvedores públicos arbitrarios.

### 5.5. Kerberos y directorios

La autenticación **Kerberos** (GSSAPI en PostgreSQL; Kerberos en Oracle) y la integración con **Active Directory** dependen estrictamente de DNS:

- Los clientes localizan los servidores de Kerberos y LDAP mediante registros **SRV**.
- Los **principales de servicio** (`postgres/dbsrv01.empresa.local@EMPRESA.LOCAL`) incluyen el FQDN del servidor: el nombre con el que se conecta el cliente, su resolución directa y, a menudo, la inversa deben ser coherentes con el principal registrado.
- Desajustes de nombres o de hora (la hora debe estar sincronizada con NTP) son las causas más frecuentes de fallos de autenticación Kerberos.

---

## 6. Ejemplos ilustrativos

### 6.1. Comprobar la resolución como la verá la aplicación

```bash
getent ahosts db-ventas
# 10.0.4.10       STREAM db-ventas.empresa.local
# 10.0.4.10       DGRAM
# 10.0.4.10       RAW

dig +noall +answer db-ventas.empresa.local
# db-ventas.empresa.local. 300 IN CNAME pgsrv03.empresa.local.
# pgsrv03.empresa.local.   300 IN A     10.0.4.10

dig -x 10.0.4.10 +short
# pgsrv03.empresa.local.
```

`getent` muestra lo que obtendrá cualquier aplicación del servidor; `dig` muestra la cadena de DNS (un CNAME que apunta al servidor físico) y el **TTL** (300 segundos); `dig -x` confirma que la resolución inversa es coherente.

### 6.2. Diagnosticar diferencias entre `dig` y la aplicación

```bash
dig +short db-ventas.empresa.local
# 10.0.4.20                 ← DNS: el nuevo servidor tras la migración
getent hosts db-ventas.empresa.local
# 10.0.4.10 db-ventas.empresa.local     ← lo que usa la aplicación
grep db-ventas /etc/hosts
# 10.0.4.10   db-ventas.empresa.local db-ventas      ← entrada olvidada que anula el DNS
```

La entrada de `/etc/hosts` hace que la aplicación siga conectándose al servidor antiguo, aunque el DNS ya apunte al nuevo. Es uno de los fallos más habituales tras una migración.

### 6.3. Configuración del resolvedor en un servidor de base de datos

```ini
# /etc/resolv.conf (o la configuración equivalente de NetworkManager/systemd-resolved)
search empresa.local
nameserver 10.0.1.10
nameserver 10.0.1.11
options timeout:1 attempts:2 rotate
```

```text
# /etc/hosts
127.0.0.1   localhost localhost.localdomain
::1         localhost localhost.localdomain
10.0.4.10   pgsrv03.empresa.local pgsrv03        # el propio servidor, con su dirección real
```

Un `timeout` de 1 segundo reduce el retraso si un servidor DNS falla, y `rotate` reparte la carga. La línea del propio servidor garantiza que su nombre se resuelva a la dirección real (no a `127.0.0.1`) aunque el DNS falle. En sistemas gestionados por NetworkManager o `systemd-resolved`, `/etc/resolv.conf` se genera automáticamente: los cambios se hacen en su configuración (`nmcli`, `resolved.conf`), no editando el archivo.

### 6.4. SCAN de Oracle RAC

```bash
dig +noall +answer erp-scan.empresa.local
# erp-scan.empresa.local. 60 IN A 10.0.4.51
# erp-scan.empresa.local. 60 IN A 10.0.4.52
# erp-scan.empresa.local. 60 IN A 10.0.4.53
```

```bash
# Verificación de la configuración de SCAN desde Grid Infrastructure
srvctl config scan
cluvfy comp scan -verbose
```

```text
# Cadena de conexión de las aplicaciones: un solo nombre para todo el clúster
jdbc:oracle:thin:@//erp-scan.empresa.local:1521/erp.empresa.local
```

Las tres direcciones permiten repartir las conexiones entre los listeners SCAN y mantener el acceso si uno de ellos (o su nodo) falla. `cluvfy` comprueba que el SCAN se resuelve correctamente desde todos los nodos.

### 6.5. Cadena de conexión de PostgreSQL con varios equipos

```text
postgresql://app@db-node1.empresa.local:5432,db-node2.empresa.local:5432,db-node3.empresa.local:5432/erp?target_session_attrs=read-write&connect_timeout=3

postgresql://informes@db-node1.empresa.local,db-node2.empresa.local,db-node3.empresa.local/erp?target_session_attrs=prefer-standby&load_balance_hosts=random
```

La primera conexión prueba los nodos en orden y se queda con el que acepta escrituras (el primario), sin depender de que el DNS se actualice tras una conmutación. La segunda reparte las conexiones de informes entre los nodos, prefiriendo las réplicas. `connect_timeout` evita esperas largas en nodos caídos.

### 6.6. Evitar búsquedas inversas en PostgreSQL

```ini
# postgresql.conf
log_hostname = off                  # valor por defecto: no resolver la dirección de cada cliente
```

```text
# pg_hba.conf: preferir rangos de direcciones a nombres de equipo
# TIPO  BASE  USUARIO  DIRECCIÓN          MÉTODO
host    erp   app      10.0.4.0/24        scram-sha-256      # recomendado
host    erp   informes reportes01.empresa.local scram-sha-256  # requiere resolución inversa y directa en cada conexión
```

La segunda regla obliga a PostgreSQL a hacer una búsqueda inversa de la dirección del cliente y una directa de confirmación cada vez que evalúa esa línea: si el DNS es lento o el registro PTR falta, las conexiones se retrasan o la regla no coincide.

### 6.7. Caché de DNS en aplicaciones Java

```text
# $JAVA_HOME/conf/security/java.security (o propiedad de sistema de la JVM)
networkaddress.cache.ttl=30
networkaddress.cache.negative.ttl=10
```

Fijar explícitamente un TTL bajo en la JVM hace que las aplicaciones Java vuelvan a resolver los nombres periódicamente, condición necesaria (pero no suficiente: el pool también debe renovar sus conexiones) para que una conmutación por DNS llegue a las aplicaciones.

---

## 7. Enfoque profesional DBA

- **Verificar la resolución del nombre del servidor** antes de instalar: nombre configurado, resolución directa e inversa coherentes, sin asociación a `127.0.0.1`; no cambiar el nombre después de instalar Oracle sin el procedimiento documentado.
- **Definir los nombres de Oracle RAC** (públicos, VIP, privados, SCAN con tres direcciones en DNS o GNS) con el equipo de redes y verificarlos con `cluvfy`.
- **Promover nombres de servicio estables** (alias DNS, servicios de Oracle) en las cadenas de conexión, para que las migraciones y conmutaciones no exijan cambiar las aplicaciones.
- **Diseñar la estrategia de conmutación por error** considerando el TTL, las cachés de cada tipo de cliente y los pools de conexiones; preferir, cuando sea posible, listas de equipos en el cliente, IP virtuales o proxies, y verificar el comportamiento real en pruebas.
- **Evitar dependencias innecesarias del DNS en el servidor:** `log_hostname` desactivado, reglas de acceso por direcciones, `UseDNS no` en SSH.
- **Configurar resolvedores corporativos fiables** con tiempos de espera razonables, y una entrada del propio servidor en `/etc/hosts`.
- **Controlar `/etc/hosts`**: documentar sus entradas y revisarlas en migraciones y conmutaciones.
- **Usar `getent`** para ver lo que ve la aplicación, y `dig` para diagnosticar el DNS.
- **Asegurar la coherencia entre DNS, certificados TLS y Kerberos**: alias en los certificados, principales con el FQDN correcto, hora sincronizada.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Nombre del servidor resuelto a `127.0.0.1` | Fallos de instalación y servicios publicados con dirección inaccesible | Entrada correcta en `/etc/hosts` y DNS |
| Cambiar el nombre del servidor tras instalar Oracle | Configuraciones con el nombre antiguo | Procedimientos documentados; evitarlo |
| SCAN en `/etc/hosts` | Una sola dirección, sin reparto ni redundancia | DNS con tres registros A o GNS |
| Entradas olvidadas en `/etc/hosts` | Conexiones al servidor equivocado tras migraciones o conmutaciones | Inventario y revisión |
| Primer `nameserver` caído con `timeout` por defecto | Retraso de 5 s en cada resolución | `timeout` bajo, `rotate`, resolvedores redundantes |
| `log_hostname = on` o reglas por nombre en `pg_hba.conf` con DNS lento | Conexiones lentas | `log_hostname = off`; reglas por direcciones |
| Falta de registros PTR | Fallos en reglas por nombre, Kerberos, registros sin nombre | Zonas inversas mantenidas |
| Registros AAAA sin servicio IPv6 | Conexiones lentas o fallidas | Coherencia entre DNS, escucha y cortafuegos |
| Conmutación por DNS con TTL alto | Clientes conectados al servidor antiguo durante mucho tiempo | TTL bajo en los nombres de conmutación |
| Clientes que ignoran el TTL (JVM, bibliotecas) | Conmutación que no llega a las aplicaciones | Configurar la caché del entorno; reiniciar o renovar pools |
| Pools con conexiones abiertas tras la conmutación | Conexiones al antiguo primario | Validación y tiempo de vida máximo de las conexiones |
| Antiguo primario que sigue aceptando escrituras tras una conmutación | Escrituras perdidas o divergencia (*split brain*) | Aislar el antiguo primario (*fencing*); no confiar solo en el DNS |
| Conectar por IP con verificación TLS estricta | Fallo de la verificación del certificado | Conectar por el nombre incluido en el certificado |
| Respuestas negativas en caché | Nombres recién creados que "no existen" durante un tiempo | Crear los registros antes de usarlos; considerar el TTL negativo |
| Editar `/etc/resolv.conf` gestionado por NetworkManager o `systemd-resolved` | Cambios sobrescritos | Configurar en la herramienta que lo gestiona |

---

## 9. Resumen conceptual

- El **DNS** traduce **nombres** a **direcciones** (y viceversa) mediante un sistema jerárquico y distribuido de **zonas**, con servidores **autoritativos** y **resolvedores recursivos** que guardan las respuestas en **caché** durante su **TTL**.
- Los registros principales son **A** e **AAAA** (direcciones), **CNAME** (alias), **PTR** (resolución inversa), **SRV** (servicios) y **NS/SOA** (zonas). Un nombre puede tener varias direcciones, que se devuelven rotando (*round-robin*).
- En Linux, las aplicaciones resuelven con **`getaddrinfo`** según **`/etc/nsswitch.conf`**: normalmente **`/etc/hosts`** primero y después **DNS**, configurado en **`/etc/resolv.conf`** (o `systemd-resolved`), con dominios de búsqueda y tiempos de espera (5 s por defecto por servidor).
- **`getent`** muestra lo que ve la aplicación; **`dig`** consulta el DNS directamente (sin `/etc/hosts`).
- Oracle exige un nombre de servidor correctamente resuelto; **RAC** usa nombres **VIP** por nodo y un **SCAN** con **tres direcciones** en DNS (o GNS). Oracle Net resuelve identificadores con **tnsnames**, **EZConnect** o **LDAP**, y los equipos de destino suelen ser nombres DNS.
- **libpq** prueba todas las direcciones de un nombre y admite **listas de equipos** con **`target_session_attrs`** y **`load_balance_hosts`**. Las **reglas por nombre** en `pg_hba.conf` y **`log_hostname`** requieren búsquedas inversas en cada conexión.
- La **conmutación por error basada en DNS** depende del **TTL** y de las **cachés** de cada cliente (JVM, bibliotecas) y no afecta a las conexiones ya abiertas en los **pools**; las listas de equipos, las IP virtuales y los proxies ofrecen conmutaciones más rápidas.
- Un DNS lento o mal configurado provoca **conexiones lentas**, conexiones al **servidor equivocado** o **fallos de conexión**; las entradas olvidadas en `/etc/hosts` anulan los cambios de DNS.
- **TLS** con verificación del nombre protege contra la suplantación de DNS y exige que los certificados incluyan los nombres usados en las conexiones; **Kerberos** exige nombres y resolución inversa coherentes.
- El DBA verifica la resolución de nombres de sus servidores, promueve nombres de servicio estables, diseña la conmutación considerando las cachés, evita dependencias innecesarias del DNS en el servidor y coordina DNS, certificados y Kerberos.

---

## Referencias y documentación oficial

### DNS y Linux

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2782 — A DNS RR for specifying the location of services (SRV)](https://www.rfc-editor.org/rfc/rfc2782)
- [RFC 6724 — Default Address Selection for IPv6](https://www.rfc-editor.org/rfc/rfc6724)
- [Linux man-pages — resolv.conf(5), nsswitch.conf(5), hosts(5), getaddrinfo(3), gai.conf(5), getent(1)](https://man7.org/linux/man-pages/)
- [systemd — systemd-resolved, resolvectl, resolved.conf](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- [ISC — BIND 9 Administrator Reference Manual (`dig`)](https://bind9.readthedocs.io/)
- [Red Hat Enterprise Linux 9 — Configuring and managing networking: Configuring DNS](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/)
- [Oracle Java SE — Networking Properties (`networkaddress.cache.ttl`)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/doc-files/net-properties.html)

### PostgreSQL

- [PostgreSQL — libpq: Connection Strings (múltiples equipos, `target_session_attrs`, `load_balance_hosts`)](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING)
- [PostgreSQL — The pg_hba.conf File (nombres de equipo y resolución inversa)](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — Error Reporting and Logging (`log_hostname`)](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [PostgreSQL — Connections and Authentication (`listen_addresses`)](https://www.postgresql.org/docs/current/runtime-config-connection.html)

### Oracle Database

- [Oracle Database 19c — Net Services Administrator's Guide: Configuring Naming Methods](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-naming-methods.html)
- [Oracle Database 19c — Net Services Reference: `NAMES.DIRECTORY_PATH`, EZConnect](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/index.html)
- [Oracle Grid Infrastructure 19c — Installation Guide for Linux: Network Configuration Requirements (SCAN, VIP, GNS)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Real Application Clusters 19c — Administration and Deployment Guide: Single Client Access Name (SCAN)](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Database 19c — Installation Guide for Linux: Checking the Network Setup](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)

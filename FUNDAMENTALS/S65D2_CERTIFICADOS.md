# Semana 65 · Día 2 — Cloud, migraciones y seguridad empresarial: Certificados

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Certificados X.509 y PKI para bases de datos: TLS de servidor, verificación por los clientes, autenticación mutua con certificados de cliente, renovación y automatización
> **Tecnologías:** OpenSSL, PostgreSQL 14–18 (`sslnegotiation=direct` desde 17), libpq, Oracle Database 19c/23ai (wallets, `orapki`, TCPS; simplificaciones de TLS en 23ai), cert-manager, HashiCorp Vault PKI, CA de los proveedores cloud. Opciones exactas dependen de las versiones.

---

## 1. Introducción

### 1.1 Definición

Un **certificado X.509** es un documento digital, firmado por una **autoridad de certificación (CA)**, que vincula una **clave pública** con una **identidad** (por ejemplo, el nombre DNS de un servidor de base de datos o el nombre de un usuario/servicio). Junto con su **clave privada**, permite a un servidor demostrar su identidad y establecer conexiones **TLS** cifradas, y a un cliente autenticarse sin contraseña. La **PKI** (*Public Key Infrastructure*) es el conjunto de CAs, políticas y procesos que emiten, renuevan y revocan certificados.

### 1.2 Propósito

En bases de datos, los certificados sirven para:

- **Cifrar** las conexiones (cliente–servidor, replicación, herramientas) (S65D1).
- **Autenticar al servidor**: que el cliente compruebe que se conecta a la base de datos legítima y no a un impostor (*man-in-the-middle*).
- **Autenticar al cliente** (TLS mutuo, mTLS): usuarios, aplicaciones y réplicas que se identifican con certificado en lugar de contraseña.

### 1.3 Importancia y contexto

Activar TLS sin **verificar** el certificado del servidor solo protege frente a escuchas pasivas, no frente a suplantaciones. Y los certificados **caducan**: un certificado vencido puede dejar sin servicio a todas las aplicaciones o a la replicación. Esta lección convierte el "TLS activado" del día 1 en una configuración **verificada, automatizada y supervisada**, y enlaza con cert-manager (S58D5) y la gestión de secretos (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Contenido de un certificado

| Campo | Ejemplo / significado |
|---|---|
| **Subject** | `CN=pg-erp-rw.bases-datos.svc, O=Empresa` (identidad) |
| **Subject Alternative Name (SAN)** | `DNS:pg-erp-rw.bases-datos.svc, DNS:pg-erp.example.com, IP:10.40.64.10` — **los clientes verifican el nombre contra el SAN** |
| **Issuer** | CA que lo firmó |
| **Validez** | `notBefore` / `notAfter` |
| **Clave pública** | RSA (2048/3072/4096) o ECDSA (P-256/P-384) |
| **Usos** (*Key Usage*, *Extended Key Usage*) | `serverAuth` (servidor), `clientAuth` (cliente) |
| **Número de serie** | Identificador (para revocación) |
| **Firma** | De la CA emisora |

### 2.2 Cadena de confianza

```text
 CA raíz (autofirmada, offline, larga duración)
   └── CA intermedia "BD-interna" (firma los certificados de bases de datos)
         ├── Certificado de servidor: pg-erp-rw.example.com (serverAuth)
         ├── Certificado de servidor: scan-fact.example.com (Oracle)
         └── Certificado de cliente: CN=app_erp (clientAuth) / CN=replicador
```

- El cliente confía en la **CA raíz** (almacén de confianza) y valida la cadena: certificado del servidor → intermedia → raíz.
- El servidor debe presentar su certificado **y** las intermedias necesarias.
- CA **pública** (certificados para Internet) frente a CA **privada/interna** (lo habitual para bases de datos internas).

### 2.3 Verificación por el cliente

| Comprobación | Qué evita |
|---|---|
| Firma y cadena hasta una CA de confianza | Certificados falsificados o autofirmados por un atacante |
| **Nombre del servidor** (SAN) coincide con el host al que se conecta | Suplantación con un certificado válido de otro servidor |
| Validez temporal | Certificados caducados |
| Revocación (CRL/OCSP, si se usa) | Certificados comprometidos antes de caducar |

### 2.4 Modos de verificación en PostgreSQL (`sslmode`)

| `sslmode` | Cifra | Verifica la CA | Verifica el nombre | Protección |
|---|---|---|---|---|
| `disable` | No | — | — | Ninguna |
| `allow` / `prefer` (por defecto en libpq) | Si el servidor lo admite | No | No | Solo frente a escucha pasiva, y degradable por un atacante |
| `require` | Sí | No (salvo que haya `sslrootcert`) | No | Frente a escucha pasiva |
| `verify-ca` | Sí | **Sí** | No | Frente a servidores no emitidos por la CA |
| **`verify-full`** | Sí | **Sí** | **Sí** | **Frente a suplantación (recomendado)** |

En Oracle, la verificación del servidor se controla con `SSL_SERVER_DN_MATCH` (y el certificado de la CA en el wallet o almacén de confianza del cliente).

---

## 3. Arquitectura

### 3.1 PostgreSQL: TLS de servidor y certificados de cliente

```text
 Servidor PostgreSQL
   ssl = on
   ssl_cert_file = servidor.crt        (certificado + intermedias)
   ssl_key_file  = servidor.key        (permisos 0600, propietario postgres; o 0640 con grupo root si es de root)
   ssl_ca_file   = ca-clientes.crt     (CA en la que confía para certificados de CLIENTE)
   ssl_crl_file / ssl_crl_dir          (revocación de certificados de cliente, opcional)
 pg_hba.conf
   hostssl erp app_erp 10.0.0.0/8 scram-sha-256 clientcert=verify-full    ← contraseña + certificado
   hostssl erp app_erp_cert 10.0.0.0/8 cert                              ← solo certificado (CN = usuario o mapa pg_ident)
   hostssl replication replicador 10.40.64.0/20 cert map=replicacion
 Cliente (libpq)
   sslmode=verify-full sslrootcert=ca.crt [sslcert=cliente.crt sslkey=cliente.key]
```

| Método de autenticación | Funcionamiento |
|---|---|
| `scram-sha-256` + `clientcert=verify-full` | Exige contraseña **y** certificado de cliente válido cuyo CN coincida con el usuario |
| **`cert`** | Autenticación solo con certificado: el CN (o un mapeo en `pg_ident.conf`) determina el usuario |
| `clientcert=verify-ca` | Exige un certificado de la CA sin comprobar el CN |

### 3.2 Oracle: wallets y TCPS

```text
 Servidor Oracle
   Wallet del servidor (orapki / mkstore): certificado del servidor + clave privada + CA de confianza
   listener.ora:  (ADDRESS = (PROTOCOL = TCPS)(HOST = dbora01)(PORT = 2484)) + WALLET_LOCATION
   sqlnet.ora:    WALLET_LOCATION, SSL_CLIENT_AUTHENTICATION = FALSE|TRUE, SSL_VERSION = 1.2
 Cliente
   Wallet o almacén de confianza con la CA (en 23ai y clientes recientes: también el almacén del sistema operativo)
   Cadena de conexión: tcps://dbora01.example.com:2484/fact_rw?ssl_server_dn_match=true
   (mTLS: wallet del cliente con su certificado; autenticación con certificado mapeada a usuarios externos/globales)
```

| Elemento | Uso |
|---|---|
| **`orapki`** | Crear wallets, generar solicitudes de certificado (CSR), importar certificados de usuario y de CA |
| **Wallet de auto-login** (`cwallet.sso`) | Permite abrir el wallet sin contraseña (proteger el archivo) |
| `SSL_CLIENT_AUTHENTICATION` | `TRUE` exige certificados de cliente (mTLS) |
| `SSL_SERVER_DN_MATCH` / `SSL_SERVER_CERT_DN` | Verificación del nombre del servidor por el cliente |
| Autonomous Database | mTLS con wallet descargable o TLS de un solo sentido con ACL/private endpoint (S62D2) |

### 3.3 Fuentes de certificados

| Fuente | Uso |
|---|---|
| **CA interna corporativa** (Microsoft AD CS, EJBCA...) | Servidores y clientes internos |
| **HashiCorp Vault PKI** | Emisión automatizada de certificados de corta duración por API |
| **cert-manager** (Kubernetes) | Emisión y renovación automática para bases de datos en Kubernetes (S58D5) |
| **Operadores** (CloudNativePG) | CA propia por clúster o integración con cert-manager (S59D2) |
| **CA de los servicios gestionados** | RDS/Aurora, Azure, Cloud SQL, OCI: el proveedor emite el certificado del servidor; el cliente instala el paquete de CA del proveedor |
| **Autofirmados** | Solo laboratorio (no permiten verificación real sin distribuir cada certificado) |

---

## 4. Funcionamiento interno

### 4.1 Negociación TLS (simplificada)

1. El cliente se conecta y solicita TLS (en PostgreSQL, mediante el mensaje `SSLRequest` dentro del protocolo; desde PostgreSQL 17, opcionalmente con **negociación TLS directa**, `sslnegotiation=direct`, útil con proxies que terminan TLS).
2. El servidor presenta su certificado (y la cadena).
3. El cliente valida la cadena, la validez y el nombre (según `sslmode`).
4. (mTLS) El servidor pide el certificado del cliente y lo valida contra su CA de clientes.
5. Se acuerdan claves de sesión; el tráfico va cifrado.
6. La base de datos aplica la autenticación configurada (`pg_hba.conf`, usuarios externos en Oracle).

### 4.2 Recarga de certificados

| Motor | Comportamiento |
|---|---|
| PostgreSQL | Los archivos SSL se releen con **`pg_reload_conf()`** (desde PostgreSQL 10): renovar el certificado sin reiniciar; las conexiones existentes mantienen su sesión TLS |
| Oracle | Cambios en el wallet del listener/servidor: recargar el listener (`lsnrctl reload`) o reiniciarlo según la configuración; las conexiones existentes continúan |
| Kubernetes | cert-manager renueva el Secret; el operador o un proceso debe recargar la base de datos (S58D5) |
| Servicios gestionados | El proveedor rota sus certificados de servidor y CA según su calendario: las aplicaciones deben confiar en el paquete de CA vigente (rotaciones de CA anunciadas, como las de RDS) |

### 4.3 Caducidad y renovación

- Un certificado de servidor caducado provoca **fallos de conexión** en todos los clientes que verifican (`verify-ca`/`verify-full`): incidente de disponibilidad.
- Un certificado de **CA** caducado invalida todos los certificados que dependen de ella.
- Tendencia: certificados de **corta duración** (días o semanas) con renovación **automática**, en lugar de certificados de años renovados a mano (que acaban olvidándose).
- Supervisión: métrica de días hasta la caducidad (`blackbox_exporter` con sondas TLS, `x509-certificate-exporter`, métricas de cert-manager) y alertas con antelación (S60D4).

### 4.4 Revocación

- Las **CRL** (listas de revocación) y **OCSP** permiten invalidar certificados antes de caducar (clave comprometida, baja de un servicio).
- PostgreSQL admite CRL para certificados de **cliente** (`ssl_crl_file`/`ssl_crl_dir`); libpq admite CRL para el servidor (`sslcrl`).
- En la práctica, con certificados de corta duración la revocación pierde importancia (caducan pronto); con certificados largos, hay que mantener las CRL actualizadas.

---

## 5. Conceptos técnicos importantes

### 5.1 Nombres en los certificados y alta disponibilidad

| Situación | Requisito del SAN |
|---|---|
| Conexión por nombre de servicio (`pg-erp-rw`, endpoint RDS, SCAN de RAC) | El certificado de **cada** instancia que pueda recibir la conexión debe incluir ese nombre |
| Failover (el nombre apunta a otra instancia) | Todas las instancias del clúster con certificados que incluyan los nombres de servicio |
| Conexiones directas a una instancia concreta (administración, replicación) | También el nombre propio de la instancia |
| Kubernetes | Nombres cortos y completos de los Services (`pg-erp-rw`, `pg-erp-rw.bases-datos.svc`, `...svc.cluster.local`) y del Service headless con comodín |
| Proxies (PgBouncer, HAProxy) | Si terminan TLS: certificado en el proxy con su nombre; TLS de nuevo hacia la base de datos (PgBouncer admite `server_tls_*` y `client_tls_*`) |

### 5.2 Autenticación con certificados: ventajas y precauciones

| Ventajas | Precauciones |
|---|---|
| Sin contraseñas compartidas ni almacenadas | Proteger la **clave privada** del cliente como un secreto (permisos, gestor de secretos, montaje como archivo) |
| Credenciales de corta duración renovadas automáticamente | Infraestructura de emisión y renovación fiable |
| Identidad fuerte para réplicas y servicios | Mapeo CN → usuario controlado (`pg_ident.conf`) |
| Integración con mTLS de la plataforma (service mesh) | Revocación o duración corta para bajas |

### 5.3 Algoritmos y protocolos

- **TLS 1.2 como mínimo** (TLS 1.3 preferible donde esté soportado); deshabilitar SSLv3, TLS 1.0 y 1.1 (`ssl_min_protocol_version` en PostgreSQL, `SSL_VERSION`/`SSL_CIPHER_SUITES` en Oracle).
- Claves RSA de 2048 bits como mínimo (3072 para larga duración) o ECDSA P-256/P-384.
- Firmas SHA-256 o superiores.
- Conjuntos de cifrado modernos (los valores por defecto recientes de OpenSSL y Oracle suelen ser adecuados; revisar según las políticas de la organización).

### 5.4 Errores frecuentes

| Síntoma | Causa |
|---|---|
| `server certificate for "X" does not match host name "Y"` | El SAN no incluye el nombre usado por el cliente (por ejemplo, conexión por IP o por un alias) |
| `certificate verify failed` / `self-signed certificate in certificate chain` | El cliente no confía en la CA, o el servidor no envía la intermedia |
| `private key file has group or world access` | Permisos de la clave demasiado abiertos (PostgreSQL no arranca con SSL) |
| `certificate has expired` | Renovación no realizada |
| `ORA-29024: Certificate validation failure` / `ORA-28860` | Cadena o wallet incorrectos en Oracle |
| `ORA-29003` (y similares) | Errores de configuración SSL/wallet; revisar trazas de Oracle Net |
| Conexiones de aplicaciones aceptadas sin verificar | `sslmode=require`/`prefer` en lugar de `verify-full` |

---

## 6. Ejemplos ilustrativos

### 6.1 CA interna y certificado de servidor con OpenSSL (laboratorio)

```bash
# CA (en producción: CA corporativa o Vault PKI, con la clave de la CA protegida)
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes \
  -keyout ca-bd.key -out ca-bd.crt -subj "/CN=CA Bases de Datos Lab"

# Clave y solicitud del servidor
openssl req -newkey rsa:3072 -nodes -keyout servidor.key -out servidor.csr \
  -subj "/CN=pg-erp.example.com"

# Extensiones: SAN y uso de servidor
cat > servidor.ext <<'EOF'
subjectAltName = DNS:pg-erp.example.com, DNS:pg-erp-rw.example.com, DNS:db01.example.com
extendedKeyUsage = serverAuth
keyUsage = digitalSignature, keyEncipherment
EOF

openssl x509 -req -in servidor.csr -CA ca-bd.crt -CAkey ca-bd.key -CAcreateserial \
  -out servidor.crt -days 90 -sha256 -extfile servidor.ext

openssl x509 -in servidor.crt -noout -subject -enddate -ext subjectAltName
install -o postgres -g postgres -m 0600 servidor.key /etc/postgresql/tls/servidor.key
install -o postgres -g postgres -m 0644 servidor.crt /etc/postgresql/tls/servidor.crt
```

**Qué representa:** la anatomía de un certificado de servidor correcto: incluye en el SAN todos los nombres por los que se conectarán los clientes (servicio, alias, nombre del nodo), uso `serverAuth`, validez corta y la clave privada con permisos restrictivos. En producción, la CA y la emisión los gestiona la PKI corporativa o Vault, no comandos manuales.

### 6.2 PostgreSQL con mTLS para la replicación y verificación completa en los clientes

```ini
# postgresql.conf
ssl = on
ssl_cert_file = '/etc/postgresql/tls/servidor.crt'
ssl_key_file  = '/etc/postgresql/tls/servidor.key'
ssl_ca_file   = '/etc/postgresql/tls/ca-bd.crt'
ssl_min_protocol_version = 'TLSv1.2'
```

```text
# pg_hba.conf
hostssl  replication  replicador  10.40.64.0/20  cert  map=replicacion
hostssl  erp          app_erp     10.40.16.0/20  scram-sha-256  clientcert=verify-full

# pg_ident.conf
replicacion   replica-db02.example.com   replicador
replicacion   replica-db03.example.com   replicador
```

```text
# primary_conninfo en las réplicas
host=db01.example.com port=5432 user=replicador sslmode=verify-full
sslrootcert=/etc/postgresql/tls/ca-bd.crt sslcert=/etc/postgresql/tls/replica.crt sslkey=/etc/postgresql/tls/replica.key
```

```bash
# app_erp presenta también su certificado de cliente (CN=app_erp): lo exige clientcert=verify-full
psql "host=pg-erp-rw.example.com dbname=erp user=app_erp sslmode=verify-full sslrootcert=/etc/ssl/ca-bd.crt sslcert=/etc/app_erp/tls/app_erp.crt sslkey=/etc/app_erp/tls/app_erp.key" \
  -c "SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid()"
```

**Qué representa:** las réplicas se autentican solo con certificado (el CN de cada réplica se mapea al usuario `replicador`), la aplicación necesita contraseña **y** certificado de cliente, y todos verifican el certificado del servidor con `verify-full`. `pg_stat_ssl` confirma el cifrado y la versión de TLS de cada sesión.

### 6.3 Oracle: wallet del servidor y listener TCPS

```bash
orapki wallet create -wallet /u01/app/oracle/admin/FACT/tls -auto_login -pwd "<contraseña-wallet>"
orapki wallet add -wallet /u01/app/oracle/admin/FACT/tls -dn "CN=dbora01.example.com" \
  -keysize 3072 -sign_alg sha256 -addext_san DNS:dbora01.example.com,DNS:fact.example.com -pwd "<contraseña-wallet>"
orapki wallet export -wallet /u01/app/oracle/admin/FACT/tls -dn "CN=dbora01.example.com" \
  -request /tmp/dbora01.csr -pwd "<contraseña-wallet>"
# (la CA firma la solicitud) → importar CA y certificado firmado
orapki wallet add -wallet /u01/app/oracle/admin/FACT/tls -trusted_cert -cert ca-bd.crt -pwd "<contraseña-wallet>"
orapki wallet add -wallet /u01/app/oracle/admin/FACT/tls -user_cert -cert dbora01.crt -pwd "<contraseña-wallet>"
orapki wallet display -wallet /u01/app/oracle/admin/FACT/tls
```

```text
# listener.ora
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = dbora01.example.com)(PORT = 1521)))
    (DESCRIPTION = (ADDRESS = (PROTOCOL = TCPS)(HOST = dbora01.example.com)(PORT = 2484))))
WALLET_LOCATION = (SOURCE = (METHOD = FILE)(METHOD_DATA = (DIRECTORY = /u01/app/oracle/admin/FACT/tls)))

# sqlnet.ora (servidor)
WALLET_LOCATION = (SOURCE = (METHOD = FILE)(METHOD_DATA = (DIRECTORY = /u01/app/oracle/admin/FACT/tls)))
SSL_CLIENT_AUTHENTICATION = FALSE
SSL_VERSION = 1.2
```

```bash
sqlplus app_fact@"tcps://dbora01.example.com:2484/fact_rw?ssl_server_dn_match=true&wallet_location=/etc/oracle/wallet-cliente"
```

**Qué representa:** un wallet con el certificado del servidor (con SAN) firmado por la CA interna, el listener escuchando también en TCPS y una conexión de cliente con verificación del nombre del servidor. Las opciones de `orapki` (por ejemplo, `-addext_san`) y la sintaxis de Easy Connect Plus dependen de la versión; en 23ai el cliente puede usar el almacén de certificados del sistema operativo. El puerto TCP sin cifrar debería retirarse cuando todos los clientes usen TCPS.

### 6.4 Certificados de corta duración con Vault PKI

```bash
vault secrets enable -path=pki_bd pki
vault write pki_bd/roles/postgresql-servidor \
  allowed_domains="example.com" allow_subdomains=true \
  server_flag=true client_flag=false max_ttl="720h" key_type="ec" key_bits=256

vault write -format=json pki_bd/issue/postgresql-servidor \
  common_name="pg-erp.example.com" alt_names="pg-erp-rw.example.com,db01.example.com" ttl="168h" \
  > emision.json
jq -r .data.certificate emision.json > servidor.crt
jq -r .data.ca_chain[] emision.json >> servidor.crt
jq -r .data.private_key emision.json > servidor.key && chmod 600 servidor.key
psql -XAtc "SELECT pg_reload_conf()"
```

**Qué representa:** la emisión automática de un certificado de servidor de 7 días desde Vault (por ejemplo, con un agente o un timer, S53D5), con la cadena completa y recarga de PostgreSQL sin reinicio; la renovación frecuente elimina el riesgo de caducidades olvidadas. En Kubernetes, cert-manager cumple la misma función (S58D5).

### 6.5 Supervisión de caducidad

```promql
# blackbox_exporter con módulo TLS contra el puerto de la base de datos (o x509-certificate-exporter sobre los archivos)
(probe_ssl_earliest_cert_expiry{job="tls_bd"} - time()) / 86400 < 21
```

```bash
# Comprobación manual del certificado presentado por PostgreSQL (STARTTLS del protocolo PostgreSQL, OpenSSL 3+)
openssl s_client -starttls postgres -connect pg-erp.example.com:5432 -servername pg-erp.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -enddate -ext subjectAltName
```

**Qué representa:** una alerta cuando un certificado presentado por una base de datos caduque en menos de 21 días (S60D4), y la comprobación manual del certificado real servido por PostgreSQL (OpenSSL admite el modo `postgres` de STARTTLS en versiones recientes). Para Oracle TCPS, `openssl s_client -connect host:2484` sin STARTTLS.

---

## 7. Certificados en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Almacén de certificados | Archivos PEM (`ssl_cert_file`, `ssl_key_file`, `ssl_ca_file`) | **Wallet** (PKCS#12, auto-login) gestionado con `orapki` |
| Puerto | El mismo (5432) con negociación TLS; directa en PG 17+ | Puerto TCPS separado (habitualmente 2484) |
| Verificación del servidor | `sslmode=verify-full` + `sslrootcert` | `SSL_SERVER_DN_MATCH` + CA en el wallet/almacén |
| Autenticación con certificado | `cert`, `clientcert=verify-full`, `pg_ident.conf` | `SSL_CLIENT_AUTHENTICATION=TRUE`, usuarios externos/globales |
| Recarga | `pg_reload_conf()` | Recarga/reinicio del listener |
| Revocación | CRL (servidor para clientes; libpq para servidor) | CRL en el wallet / OCSP según configuración |

---

## 8. Enfoque profesional DBA

- **TLS con verificación completa** (`verify-full`, `SSL_SERVER_DN_MATCH`) en todas las aplicaciones y herramientas; TLS 1.2+.
- **Certificados con SAN** que cubran todos los nombres de servicio y de instancia (incluidos failovers y proxies).
- **CA interna** gestionada (o Vault/cert-manager) en lugar de autofirmados; distribuir la CA a los clientes.
- **mTLS / autenticación con certificado** para réplicas y servicios cuando aporte valor.
- **Proteger las claves privadas** (permisos, gestión como secretos).
- **Automatizar la emisión y renovación** con certificados de corta duración y recargas sin reinicio.
- **Supervisar la caducidad** con alertas anticipadas; planificar las rotaciones de CA de los servicios gestionados.

---

## 9. Consideraciones técnicas

- **`sslmode=require`** no protege frente a suplantación.
- **Los certificados caducados** provocan incidentes de disponibilidad.
- **El SAN** debe incluir todos los nombres usados por los clientes.
- **Las claves privadas** con permisos abiertos impiden arrancar PostgreSQL con SSL.
- **Los wallets de auto-login** deben protegerse como claves.
- **Los proveedores cloud** rotan sus CA: actualizar los paquetes de confianza de los clientes.
- **Las opciones** (`sslnegotiation`, simplificaciones de 23ai, `orapki`) dependen de la versión.

---

## 10. Resumen conceptual

- Un **certificado X.509** vincula una clave pública con una identidad (SAN) y está firmado por una **CA**; la **cadena de confianza** llega hasta una raíz en la que confía el cliente.
- TLS en bases de datos: **cifrado** + **autenticación del servidor** (verificación de CA y nombre: **`verify-full`**) + opcional **autenticación del cliente** (**mTLS**, método `cert`).
- **PostgreSQL**: archivos PEM, `pg_hba.conf` (`hostssl`, `cert`, `clientcert`), `pg_ident.conf`, recarga sin reinicio. **Oracle**: **wallets** (`orapki`), **TCPS**, `sqlnet.ora`/`listener.ora`.
- **Ciclo de vida**: emisión (CA interna, Vault PKI, cert-manager, proveedores cloud), **renovación automática**, **revocación**, **supervisión de caducidad**.
- Buenas prácticas: SAN completos, TLS 1.2+, claves protegidas, certificados de corta duración.

---

## 11. Referencias y documentación

- [PostgreSQL — Secure TCP/IP Connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html)
- [PostgreSQL — libpq SSL Support (sslmode)](https://www.postgresql.org/docs/current/libpq-ssl.html)
- [PostgreSQL — Certificate Authentication](https://www.postgresql.org/docs/current/auth-cert.html)
- [PostgreSQL — pg_stat_ssl](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-SSL-VIEW)
- [Oracle Database Security Guide — Configuring Transport Layer Security Authentication](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- Oracle — *orapki Utility* (apéndice "Using the orapki Utility to Manage PKI Elements" de la Security Guide anterior)
- [HashiCorp Vault — PKI secrets engine](https://developer.hashicorp.com/vault/docs/secrets/pki)
- [cert-manager](https://cert-manager.io/docs/)
- [Amazon RDS — Using SSL/TLS and rotating your SSL/TLS certificate](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)

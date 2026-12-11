# TLS y certificados

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia **TLS** (*Transport Layer Security*), el protocolo que cifra y autentica las conexiones de red, y los **certificados X.509** sobre los que se apoya: los objetivos de TLS, sus versiones, el saludo (*handshake*) y el intercambio de claves, los conjuntos de cifrado, la estructura de un certificado, las **autoridades de certificación** y las cadenas de confianza, los almacenes de confianza, los formatos de archivo, la revocación y la **renovación**, y la **autenticación mutua** con certificados de cliente. Se aplica a **PostgreSQL** (configuración del servidor, `hostssl` y `clientcert` en `pg_hba.conf`, modos `sslmode` del cliente, autenticación por certificado) y a **Oracle** (TLS en Oracle Net con **wallets**, `orapki`, protocolo TCPS, verificación del nombre del servidor, autenticación por certificado, relación con el cifrado nativo de Oracle Net), y se cubren la operación (inventario, caducidad, rotación) y el diagnóstico. TCP/IP, DNS, puertos y SSH se estudiaron en [S10D1](S10D1_TCP_IP.md), [S10D2](S10D2_DNS.md), [S10D3](S10D3_PUERTOS_SOCKETS.md) y [S10D4](S10D4_SSH_FIREWALL.md); los permisos de los archivos de claves, en [S9D3](S9D3_USUARIOS_PERMISOS.md). El cifrado de los **datos almacenados** (TDE) es un tema distinto que se estudiará en el módulo de seguridad. Versiones de referencia: TLS 1.2 y 1.3, OpenSSL 3.x, PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Por defecto, el tráfico entre una aplicación y una base de datos viaja por la red **en claro**: cualquiera que pueda observar la red (un equipo comprometido en el mismo segmento, un dispositivo intermedio, un proveedor de red) puede leer las consultas, los resultados y, en algunos métodos de autenticación, las credenciales; y un atacante en posición de intermediario puede **modificar** el tráfico o **suplantar** al servidor.

**TLS** (*Transport Layer Security*, sucesor de SSL) es el protocolo estándar que protege una conexión TCP con tres garantías:

| Garantía | Significado |
| --- | --- |
| **Confidencialidad** | El tráfico está cifrado: un observador no puede leerlo |
| **Integridad** | Cualquier modificación del tráfico se detecta |
| **Autenticación** | El cliente comprueba que habla con el **servidor legítimo** (mediante su **certificado**); opcionalmente, el servidor comprueba también la identidad del cliente (**TLS mutuo**) |

Para un DBA, TLS ha pasado de ser opcional a ser un **requisito** en la mayoría de los entornos:

- Las normativas y estándares de seguridad (protección de datos personales, PCI DSS para datos de tarjetas, políticas internas) exigen cifrar en tránsito los datos sensibles.
- En la **nube** y en redes compartidas, la red no puede considerarse de confianza.
- La **replicación**, las copias y los enlaces entre bases también transportan datos que deben protegerse.
- TLS con **verificación del certificado** es la protección eficaz contra la suplantación del servidor, incluida la que provocaría una manipulación del DNS ([S10D2](S10D2_DNS.md), sección 5.3).

Y es también una fuente frecuente de **incidentes operativos**: certificados que **caducan** sin que nadie lo haya previsto (y todas las conexiones fallan a la vez), cadenas incompletas, nombres que no coinciden, configuraciones de cliente que creen cifrar pero no verifican nada.

---

## 2. Fundamentos y conceptos

### 2.1. Criptografía en la que se basa TLS

| Concepto | Descripción | Uso en TLS |
| --- | --- | --- |
| **Cifrado simétrico** | La misma clave cifra y descifra; muy rápido (AES, ChaCha20) | Cifrar los **datos** de la sesión |
| **Criptografía asimétrica** | Un par de claves: **pública** (se comparte) y **privada** (secreta) (RSA, ECDSA, Ed25519) | **Autenticación** (firmas) e intercambio de claves |
| **Intercambio de claves Diffie-Hellman** (ECDHE) | Dos partes acuerdan una clave secreta a través de un canal observado sin transmitirla | Derivar las claves de sesión con **secreto hacia adelante** |
| **Firma digital** | Se firma con la clave privada; cualquiera verifica con la pública | El servidor demuestra que posee la clave privada de su certificado; las autoridades firman certificados |
| **Función resumen** (*hash*: SHA-256) | Huella de longitud fija de unos datos | Integridad, firmas |
| **Cifrado autenticado** (AEAD: AES-GCM, ChaCha20-Poly1305) | Cifrado e integridad en una sola operación | Protección de los registros de TLS |

**Secreto hacia adelante** (*forward secrecy*): con el intercambio efímero (ECDHE), cada sesión usa claves que se descartan al terminar; aunque un atacante robara más tarde la clave privada del servidor, **no** podría descifrar el tráfico grabado de sesiones anteriores. TLS 1.3 lo exige siempre.

### 2.2. Versiones de TLS

| Versión | Estado |
| --- | --- |
| SSL 2.0, SSL 3.0 | **Inseguras**, prohibidas |
| TLS 1.0, TLS 1.1 | **Obsoletas** (RFC 8996); deben desactivarse |
| **TLS 1.2** | Vigente y ampliamente soportada; segura con conjuntos de cifrado modernos (ECDHE + AES-GCM) |
| **TLS 1.3** | Versión actual: saludo más rápido (un viaje de ida y vuelta), solo algoritmos seguros, secreto hacia adelante obligatorio, cifrado de gran parte del saludo |

La práctica recomendada es aceptar **TLS 1.2 como mínimo** y preferir **TLS 1.3**.

### 2.3. El saludo de TLS 1.3

```text
 Cliente                                              Servidor
   │ ── ClientHello: versiones, cifrados, clave efímera ──►│
   │                                                       │  elige parámetros
   │ ◄── ServerHello: cifrado elegido, clave efímera ──────│
   │       {Certificado del servidor}                      │  (cifrado a partir de aquí)
   │       {CertificateVerify: firma con su clave privada} │
   │       {Finished}                                      │
   │  verifica el certificado (cadena, nombre, validez)    │
   │ ── {Finished} ───────────────────────────────────────►│
   │ ◄═════════════ datos de la aplicación cifrados ══════►│
```

1. El cliente propone versiones, conjuntos de cifrado y su parte del intercambio de claves.
2. El servidor responde con los parámetros elegidos y su parte del intercambio; ambos derivan las claves de sesión.
3. El servidor envía su **certificado** y una **firma** que demuestra que posee la clave privada correspondiente.
4. El cliente **verifica el certificado**: que lo emitió una autoridad de confianza (cadena válida), que está vigente, que no está revocado (si se comprueba) y que el **nombre** del servidor coincide con el certificado.
5. Ambos confirman el saludo (*Finished*) y empiezan a intercambiar datos cifrados.

Si el servidor pide un **certificado de cliente**, el cliente envía el suyo y una firma, y el servidor lo verifica igual.

El saludo tiene un **costo**: al menos un viaje de ida y vuelta adicional (dos en TLS 1.2) y operaciones criptográficas asimétricas. Para las conexiones de bases de datos, que se mantienen abiertas en **pools**, el costo del saludo se paga una vez por conexión; el cifrado de los datos es barato en procesadores con instrucciones AES (AES-NI). Sin pools, el costo del saludo en cada conexión es apreciable.

### 2.4. Certificados X.509

Un **certificado** es un documento firmado digitalmente que **asocia una clave pública a una identidad**. El formato estándar es **X.509 v3**:

| Campo | Contenido | Importancia |
| --- | --- | --- |
| **Sujeto** (*Subject*) | Nombre distintivo del titular (`CN=db01.empresa.local, O=Empresa, C=CO`) | Identidad (en certificados de cliente, a menudo el usuario) |
| **Nombres alternativos del sujeto** (**SAN**, *Subject Alternative Name*) | Lista de nombres DNS (y, opcionalmente, direcciones IP) para los que es válido | **Lo que se compara** con el nombre del servidor en la verificación moderna (el CN ya no se usa para esto en la mayoría de los clientes) |
| **Emisor** (*Issuer*) | Autoridad que firmó el certificado | Cadena de confianza |
| **Validez** | Fechas *notBefore* y *notAfter* | **Caducidad** |
| **Clave pública** | RSA (2048 bits o más), ECDSA (P-256, P-384) | La clave del titular |
| **Número de serie** | Único por emisor | Revocación |
| **Uso de la clave** y **uso extendido** (*Key Usage*, *Extended Key Usage*) | Para qué puede usarse (firma, cifrado; autenticación de servidor `serverAuth`, de cliente `clientAuth`) | Algunos clientes rechazan certificados sin el uso adecuado |
| **Restricciones básicas** (*Basic Constraints*) | Si es una autoridad de certificación (`CA:TRUE`) o un certificado final | Construcción de cadenas |
| Puntos de distribución de CRL y acceso a OCSP | Dónde consultar la revocación | Revocación |
| **Firma** del emisor | Firma digital sobre todo lo anterior | Integridad y autenticidad del certificado |

### 2.5. Autoridades de certificación y cadenas de confianza

Una **autoridad de certificación** (**CA**, *Certificate Authority*) es una entidad que **firma** certificados tras verificar la identidad del solicitante. Las CA se organizan en una **jerarquía**:

```text
 CA raíz (autofirmada, muy protegida, a menudo fuera de línea)
    └── CA intermedia (firmada por la raíz; emite los certificados del día a día)
            ├── Certificado de servidor: db01.empresa.local
            ├── Certificado de servidor: db-ventas.empresa.local
            └── Certificado de cliente: CN=app_ventas
```

- Para confiar en un certificado, el cliente construye la **cadena** desde ese certificado hasta una **raíz** que tenga en su **almacén de confianza** (*trust store*), comprobando cada firma.
- El servidor debe enviar su certificado **y los intermedios** (la cadena completa salvo la raíz). Si falta un intermedio, muchos clientes no podrán construir la cadena y la verificación fallará (aunque otros, que tengan el intermedio en caché, funcionen: un fallo desconcertante).
- Tipos de CA:
  - **CA públicas** (reconocidas por los navegadores y sistemas operativos): para servicios expuestos a Internet.
  - **CA internas** (PKI corporativa, Active Directory Certificate Services, HashiCorp Vault, autoridades de la nube): lo habitual para bases de datos internas. Su raíz debe distribuirse a los almacenes de confianza de los clientes.
  - **Certificados autofirmados**: el certificado es su propia raíz. Útiles en laboratorio; en producción obligan a distribuir cada certificado como "raíz" a los clientes y suelen acabar con clientes configurados para **no verificar**.

### 2.6. Almacenes de confianza y formatos

| Almacén | Ubicación / uso |
| --- | --- |
| Sistema operativo (familia Red Hat) | `/etc/pki/ca-trust/source/anchors/` + `update-ca-trust` → `/etc/pki/tls/certs/ca-bundle.crt` |
| Sistema operativo (Debian/Ubuntu) | `/usr/local/share/ca-certificates/` + `update-ca-certificates` → `/etc/ssl/certs/ca-certificates.crt` |
| **Java** | `cacerts` del JDK o un *truststore* propio (`keytool`) |
| **Oracle** | **Wallets** (sección 3.4) |
| libpq (PostgreSQL) | Archivo indicado en `sslrootcert` (por defecto `~/.postgresql/root.crt`), o el almacén del sistema con `sslrootcert=system` (16+) |
| Windows | Almacén de certificados del sistema |

| Formato | Contenido | Extensiones típicas |
| --- | --- | --- |
| **PEM** | Base64 con cabeceras `-----BEGIN CERTIFICATE-----`; puede contener varios certificados (cadenas) o claves | `.pem`, `.crt`, `.key` |
| DER | Binario | `.der`, `.cer` |
| **PKCS#12** | Contenedor binario con certificado, cadena y clave privada, protegido con contraseña | `.p12`, `.pfx` (las wallets de Oracle son PKCS#12) |
| JKS | Almacén propietario de Java (sustituido por PKCS#12 como formato por defecto) | `.jks` |

La herramienta universal para inspeccionarlos y convertirlos es **`openssl`** (`openssl x509`, `openssl pkcs12`, `openssl req`, `openssl s_client`).

### 2.7. Revocación, caducidad y renovación

- **Revocación:** invalidar un certificado antes de su caducidad (por ejemplo, si se comprometió la clave privada). Se publica en **listas de revocación** (CRL) o se consulta en línea (**OCSP**). En bases de datos internas, la comprobación de revocación se configura explícitamente (por ejemplo, `ssl_crl_file` en PostgreSQL), y a menudo no se hace; por eso la **caducidad corta** y la protección de las claves son importantes.
- **Caducidad:** todo certificado tiene fecha de fin. La tendencia del sector es reducir la validez máxima (los certificados públicos han pasado de varios años a 398 días, con planes de reducción progresiva a muchos menos), lo que obliga a **automatizar** la renovación.
- **Renovación:** emitir un certificado nuevo (normalmente con una clave nueva), desplegarlo y hacer que el servicio lo cargue, **antes** de la caducidad del anterior. Si la CA raíz o intermedia también caduca o cambia, hay que distribuir la nueva a los clientes **antes** de usar certificados emitidos por ella.

### 2.8. TLS mutuo y autenticación por certificado

En el **TLS mutuo** (mTLS), el cliente también presenta un certificado. Usos:

- **Autenticación sin contraseña:** la identidad del usuario de la base se deriva del certificado (su CN o su DN). En PostgreSQL, el método `cert` de `pg_hba.conf`; en Oracle, usuarios `IDENTIFIED EXTERNALLY AS 'CN=...'`.
- **Factor adicional:** exigir un certificado válido **además** de la contraseña (en PostgreSQL, `clientcert=verify-full` en una regla con `scram-sha-256`).
- **Replicación y servicios entre servidores** autenticados por certificado.

---

## 3. Arquitectura y componentes

### 3.1. TLS en PostgreSQL: servidor

| Parámetro (`postgresql.conf`) | Función |
| --- | --- |
| **`ssl`** | Activa TLS (`on`) |
| **`ssl_cert_file`** | Certificado del servidor (PEM), **con la cadena de intermedios** concatenada |
| **`ssl_key_file`** | Clave privada; permisos `0600` propiedad de `postgres` (o `0640` propiedad de `root` con grupo `postgres`), o el servidor no arranca con TLS ([S9D3](S9D3_USUARIOS_PERMISOS.md)) |
| `ssl_ca_file` | CA de confianza para verificar los **certificados de cliente** |
| `ssl_crl_file`, `ssl_crl_dir` | Listas de revocación de certificados de cliente |
| **`ssl_min_protocol_version`** | Versión mínima (por defecto **TLSv1.2**); `TLSv1.3` para exigir la más reciente |
| `ssl_max_protocol_version` | Versión máxima |
| `ssl_ciphers` | Conjuntos de cifrado permitidos en TLS 1.2 (por defecto, una lista segura de OpenSSL) |
| `ssl_tls13_ciphers` (18+) | Conjuntos de cifrado de TLS 1.3 |
| `ssl_groups` / `ssl_ecdh_curve` | Grupos o curvas del intercambio de claves |
| `ssl_prefer_server_ciphers` | Preferir el orden del servidor |
| `ssl_passphrase_command` | Comando que proporciona la frase de paso si la clave privada está cifrada |

Desde PostgreSQL 10, la configuración TLS (incluidos los archivos de certificado y clave) se **vuelve a cargar con una recarga** (`pg_ctl reload`, `SELECT pg_reload_conf()`), sin reiniciar el servidor: la rotación de certificados no requiere interrupción del servicio.

### 3.2. TLS en PostgreSQL: control de acceso en `pg_hba.conf`

| Tipo de regla | Se aplica a |
| --- | --- |
| `host` | Conexiones TCP con o sin TLS |
| **`hostssl`** | Solo conexiones TCP **con TLS** |
| `hostnossl` | Solo conexiones TCP **sin** TLS |
| `hostgssenc` / `hostnogssenc` | Conexiones con o sin cifrado GSSAPI (Kerberos) |

Opciones relacionadas con certificados:

| Opción | Efecto |
| --- | --- |
| Método **`cert`** | Autenticación **solo** por certificado de cliente: el CN (o el DN completo con `clientname=DN`) debe coincidir con el rol de la base (o con un mapa de `pg_ident.conf`) |
| **`clientcert=verify-ca`** | Exige un certificado de cliente firmado por una CA de confianza, **además** del método de autenticación de la regla |
| **`clientcert=verify-full`** | Igual, y además el CN debe coincidir con el usuario de la base |

Para **exigir** TLS a los clientes, las reglas para conexiones remotas deben ser `hostssl` (y no existir reglas `host` que las admitan sin cifrar).

### 3.3. TLS en PostgreSQL: cliente y `sslmode`

El parámetro **`sslmode`** de libpq (y de los controladores basados en ella; JDBC tiene un equivalente `sslmode`) determina qué hace el cliente:

| `sslmode` | Cifra | Verifica la CA | Verifica el nombre | Protege contra |
| --- | --- | --- | --- | --- |
| `disable` | No | — | — | Nada |
| `allow` | Solo si el servidor lo exige | No | No | Casi nada |
| **`prefer`** (**valor por defecto**) | Si el servidor lo admite | No | No | Observación pasiva, **no** contra un intermediario activo (que puede ofrecer una conexión sin TLS o con un certificado falso) |
| `require` | Sí | No (salvo que exista el archivo raíz, por compatibilidad) | No | Observación pasiva |
| **`verify-ca`** | Sí | **Sí** | No | Servidores con certificados no emitidos por la CA de confianza |
| **`verify-full`** | Sí | **Sí** | **Sí** | **Suplantación del servidor**: la configuración recomendada |

Parámetros asociados: **`sslrootcert`** (CA de confianza; `system` para usar el almacén del sistema, 16+, que implica `verify-full`), `sslcert` y `sslkey` (certificado y clave del cliente para mTLS), `sslcrl`, `ssl_min_protocol_version`, y **`sslnegotiation`** (17+: `postgres`, la negociación tradicional con una petición previa en el protocolo de PostgreSQL, o `direct`, que inicia TLS directamente con ALPN, ahorrando un viaje de ida y vuelta y permitiendo pasar por proxies de TLS genéricos).

El valor por defecto `prefer` es cómodo pero **inseguro** frente a ataques activos: un intermediario puede presentarse como servidor sin TLS o con cualquier certificado, y el cliente aceptará. En producción, los clientes deben usar `verify-full` (o como mínimo `verify-ca`).

La vista **`pg_stat_ssl`** muestra, por conexión, si usa TLS, la versión, el conjunto de cifrado y los datos del certificado del cliente.

### 3.4. TLS en Oracle Net: wallets y TCPS

Oracle Net implementa TLS con el protocolo **TCPS** (TCP con TLS) y guarda los certificados y claves en **wallets**:

| Elemento | Descripción |
| --- | --- |
| **Wallet** | Contenedor PKCS#12 (`ewallet.p12`) con la clave privada, el certificado del titular, los **certificados de confianza** (raíces e intermedios) y, opcionalmente, credenciales. Puede tener un **inicio de sesión automático** (`cwallet.sso`) para que el servicio lo abra sin contraseña (opción *auto-login*, opcionalmente *local auto-login*, que solo funciona en el equipo donde se creó) |
| **`orapki`** | Herramienta para crear wallets, generar solicitudes de certificado, importar certificados de confianza y de usuario, y mostrar su contenido (la antigua `mkstore` y Oracle Wallet Manager están obsoletos o limitados en versiones recientes) |
| Listener con TCPS | Dirección adicional en `listener.ora`: `(ADDRESS=(PROTOCOL=TCPS)(HOST=...)(PORT=2484))`, con la ubicación del wallet |
| `sqlnet.ora` (servidor y cliente) | `WALLET_LOCATION` (en 23ai, se recomienda `WALLET_ROOT`/`TNS_ADMIN` y la configuración por descriptor), **`SSL_CLIENT_AUTHENTICATION`** (TRUE para exigir certificado de cliente; FALSE para TLS solo con autenticación del servidor), **`SSL_VERSION`**, `SSL_CIPHER_SUITES` |
| Descriptor del cliente | `(PROTOCOL=TCPS)` y el puerto TCPS; `(SECURITY=(SSL_SERVER_DN_MATCH=TRUE)(SSL_SERVER_CERT_DN="..."))` para verificar el **nombre** o el DN del servidor |

Novedades relevantes de **Oracle 23ai**:

- Soporte de **TLS 1.3**.
- **TLS sin wallet en el cliente**: el cliente puede usar el **almacén de certificados del sistema operativo** para verificar al servidor, sin distribuir wallets a cada cliente.
- La verificación del nombre del servidor (`SSL_SERVER_DN_MATCH`) pasa a estar **activada por defecto**.
- Configuración simplificada de TLS en el servidor y en la cadena de conexión (EZConnect con parámetros de seguridad).

### 3.5. Cifrado nativo de Oracle Net frente a TLS

Oracle Net ofrece, además de TLS, un mecanismo propio: el **cifrado nativo de red** (*Native Network Encryption*, NNE), configurado con `SQLNET.ENCRYPTION_SERVER`/`_CLIENT` y `SQLNET.CRYPTO_CHECKSUM_*` en `sqlnet.ora`.

| Aspecto | Cifrado nativo (NNE) | TLS (TCPS) |
| --- | --- | --- |
| Configuración | Sencilla: parámetros en `sqlnet.ora`, sin certificados | Certificados, wallets, puerto TCPS |
| Autenticación del servidor | **No** (no protege contra un intermediario que se haga pasar por el servidor) | **Sí**, con certificados |
| Estándar | Propietario de Oracle | Estándar abierto, auditado ampliamente |
| Puertos | El mismo puerto TCP | Puerto TCPS separado (o el mismo en configuraciones recientes) |
| Dirección de Oracle | Oracle recomienda **TLS** para nuevas configuraciones; en las versiones recientes el cifrado nativo tradicional se ha marcado como **obsoleto** (conviene comprobar el estado exacto en la documentación de la versión en uso) | Opción recomendada |

Las organizaciones que usaban NNE por su sencillez deben planificar la migración a TLS, especialmente en entornos con requisitos de cumplimiento.

### 3.6. Componentes de la operación de certificados

| Componente | Función |
| --- | --- |
| **PKI interna** | Emite los certificados de servidores y clientes (Active Directory Certificate Services, HashiCorp Vault, EJBCA, autoridades de la nube) |
| **Protocolos de automatización** | **ACME** (el protocolo de Let's Encrypt, también disponible en PKI internas), SCEP, EST, APIs de Vault |
| Gestores de certificados | `certmonger` (familia Red Hat), `cert-manager` (Kubernetes), agentes de la nube |
| **Inventario y vigilancia** | Lista de certificados con su ubicación, servicio, titular y fecha de caducidad; alertas con antelación |
| **Protección de claves** | Permisos estrictos, wallets con contraseña o *auto-login* local, módulos de seguridad hardware (HSM) en entornos exigentes |

---

## 4. Funcionamiento interno

### 4.1. Conexión TLS a PostgreSQL paso a paso

Con la negociación tradicional (`sslnegotiation=postgres`):

1. El cliente abre la conexión TCP al puerto 5432.
2. Envía un mensaje especial **`SSLRequest`** del protocolo de PostgreSQL.
3. El servidor responde con un byte: **`S`** (acepta TLS) o **`N`** (no tiene TLS activo).
4. Si es `S`, se realiza el **saludo de TLS** completo; el cliente verifica el certificado según su `sslmode`.
5. Sobre el canal cifrado, el cliente envía el mensaje de inicio (usuario, base) y se evalúa `pg_hba.conf` (una regla `hostssl` puede coincidir).
6. Se ejecuta la autenticación (por ejemplo, SCRAM, o el método `cert`).

Si la respuesta es `N` y el cliente usa `prefer`, continúa **sin cifrar** (paso 5 en claro); con `require` o superior, falla. Un intermediario puede responder `N` en nombre del servidor: de ahí la debilidad de `prefer`.

Con `sslnegotiation=direct` (PostgreSQL 17+), el cliente inicia directamente el saludo de TLS (con el identificador de protocolo ALPN `postgresql`), evitando los pasos 2 y 3.

### 4.2. Conexión TCPS a Oracle paso a paso

1. El cliente resuelve el descriptor y se conecta al puerto **TCPS** del listener (por ejemplo, 2484).
2. Se realiza el **saludo de TLS**: el listener presenta el certificado de su wallet; el cliente lo verifica con los certificados de confianza de su wallet (o del sistema en 23ai) y, si está configurado, comprueba el nombre o el DN del servidor.
3. Si `SSL_CLIENT_AUTHENTICATION = TRUE`, el cliente presenta su certificado y el listener lo verifica.
4. El listener traspasa la conexión cifrada al proceso servidor, que continúa la sesión TLS ([S10D3](S10D3_PUERTOS_SOCKETS.md), sección 3.3).
5. Se realiza la autenticación de la base (contraseña, o el propio certificado si el usuario está definido como `IDENTIFIED EXTERNALLY AS 'CN=...'`).

### 4.3. Verificación del nombre del servidor

La verificación del nombre compara el **nombre con el que el cliente se conectó** (el `host` de la cadena de conexión, tal como se escribió, no la dirección a la que resolvió) con los **SAN** del certificado:

- Si las aplicaciones se conectan a `db-ventas.empresa.local` (un alias) y el certificado solo contiene `pgsrv03.empresa.local`, la verificación falla.
- Si se conectan por **dirección IP**, la verificación falla salvo que la IP figure en el SAN (tipo `IP Address`).
- Los **comodines** (`*.empresa.local`) cubren un solo nivel de subdominio; su uso amplía el impacto si la clave se compromete.
- En Oracle RAC, los clientes se conectan al **SCAN** y son **redirigidos** a las **VIP** de los nodos: los certificados deben contemplar los nombres que realmente verá el cliente en cada tramo (o usarse la verificación por DN del servidor).

Por eso, el diseño de los certificados debe partir de la lista de **nombres de conexión** reales (nombres de servicio, alias, SCAN, VIP, nombres de las réplicas).

### 4.4. Rotación de certificados sin interrupción

**PostgreSQL:**

1. Generar la nueva clave y el certificado (con los mismos nombres SAN y la cadena completa).
2. Sustituir los archivos (o cambiar `ssl_cert_file`/`ssl_key_file` a los nuevos).
3. **Recargar** la configuración: las **nuevas** conexiones usan el nuevo certificado; las existentes continúan con el anterior hasta que se cierren.
4. Verificar con un cliente (`openssl s_client` o `psql` con `verify-full`).

**Oracle:**

1. Importar el nuevo certificado (y, si cambia, la cadena de confianza) en el wallet del servidor con `orapki`.
2. Aplicar el cambio en el listener (`lsnrctl reload` o reinicio del listener, según la versión y la configuración) y en la instancia si el wallet también se usa en ella; las sesiones existentes no se interrumpen al reiniciar el listener.
3. Verificar con un cliente.

En ambos casos, si cambia la **CA** que emite los certificados, la nueva CA debe estar en los **almacenes de confianza de todos los clientes antes** de que el servidor empiece a presentar certificados firmados por ella.

### 4.5. Qué protege y qué no protege TLS

| Protege | No protege |
| --- | --- |
| La confidencialidad e integridad del tráfico **en tránsito** entre el cliente y el servidor | Los datos **almacenados** en los archivos de la base, las copias de seguridad o los registros (eso es TDE, cifrado de copias, permisos) |
| Contra la suplantación del servidor (si el cliente **verifica** el certificado y el nombre) | Si el cliente no verifica (`prefer`, `require`), contra un intermediario activo |
| Contra el robo de credenciales en la red | Contra credenciales débiles o robadas por otras vías |
| La identidad del cliente (con mTLS) | El acceso desde un cliente legítimo comprometido |
| El tramo cifrado | Los tramos donde un proxy o balanceador **termina** TLS y reenvía en claro |

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de los certificados de las bases de datos

| Decisión | Recomendación |
| --- | --- |
| Emisor | **CA interna** de la organización (o CA de la nube) con su raíz distribuida a los clientes; evitar autofirmados en producción |
| Nombres (SAN) | Todos los nombres de conexión: FQDN del servidor, alias de servicio, nombres de réplicas, SCAN y VIP en RAC |
| Tipo de clave | ECDSA P-256 o RSA 2048/3072 |
| Validez | Acotada (meses a un año) con **renovación automatizada** |
| Cadena | Certificado + intermedios en el archivo o wallet del servidor |
| Uso extendido | `serverAuth` en servidores, `clientAuth` en clientes |
| Clave privada | Generada en el propio servidor, nunca enviada por correo; permisos estrictos |

### 5.2. Cifrar también la replicación y los enlaces

TLS no solo afecta a las aplicaciones:

- **Replicación de PostgreSQL:** la réplica se conecta al primario con libpq; su `primary_conninfo` debe incluir `sslmode=verify-full` (y `sslrootcert`), y `pg_hba.conf` del primario debe usar `hostssl` para las conexiones de replicación. Con autenticación por certificado, la réplica presenta su propio certificado de cliente.
- **Data Guard:** el transporte de redo puede ir por TCPS (destinos `LOG_ARCHIVE_DEST_n` con un servicio que use TCPS), o protegerse con el cifrado nativo; la configuración debe probarse con el *broker* y en conmutaciones.
- **Enlaces de base de datos** (*database links* de Oracle, `postgres_fdw`/`dblink` de PostgreSQL): las conexiones salientes de la base usan la configuración de cliente correspondiente.
- **Herramientas de copia** y monitoreo que se conectan a la base.

### 5.3. Proxies, balanceadores y terminación de TLS

Cuando hay un componente intermedio (PgBouncer, HAProxy, Oracle Connection Manager, balanceadores de la nube):

| Modelo | Funcionamiento | Consideración |
| --- | --- | --- |
| **Paso directo** (*passthrough*) | El intermediario reenvía el TCP sin descifrar | El cliente verifica el certificado del servidor de base de datos; el intermediario no ve el contenido |
| **Terminación** | El intermediario descifra y reenvía a la base (en claro o con otra conexión TLS) | El certificado que ve el cliente es el del intermediario; el tramo intermediario–base debe cifrarse también si la red no es de confianza |

PgBouncer, por ejemplo, termina TLS con los clientes (`client_tls_*`) y abre conexiones propias hacia PostgreSQL (`server_tls_*`), cada una con su configuración y sus certificados.

### 5.4. Errores habituales y su causa

| Error | Causa habitual |
| --- | --- |
| PostgreSQL: `certificate verify failed` / `SSL error: certificate verify failed` | La CA del servidor no está en el `sslrootcert` del cliente, o falta un intermedio en la cadena del servidor |
| PostgreSQL: `server certificate for "X" does not match host name "Y"` | El nombre de conexión no figura en los SAN |
| PostgreSQL: `no pg_hba.conf entry ... SSL off` | El cliente no usó TLS y solo hay reglas `hostssl` |
| PostgreSQL: el servidor no arranca o desactiva TLS: `private key file ... has group or world access` | Permisos de la clave privada |
| PostgreSQL: `certificate has expired` | Certificado caducado (del servidor o del cliente) |
| Oracle: `ORA-29024: Certificate validation failure` | Cadena de confianza incompleta en el wallet del cliente |
| Oracle: `ORA-28759: failure to open file` / errores de apertura del wallet | Ruta o permisos del wallet, *auto-login* ausente |
| Oracle: `ORA-28860: Fatal SSL error` | Incompatibilidad de versiones o cifrados, certificado inválido |
| Oracle: `ORA-29106` / errores de coincidencia de DN | El DN o el nombre del servidor no coinciden con lo esperado (`SSL_SERVER_DN_MATCH`) |
| Cualquier cliente: fallo solo en algunos clientes | Cadena incompleta (algunos clientes tienen el intermedio en caché), almacenes de confianza distintos, versiones de TLS no soportadas por clientes antiguos |

### 5.5. Inventario y caducidad

La caducidad de un certificado de servidor de base de datos provoca la **caída simultánea de todas las nuevas conexiones** de los clientes que verifican (y de la replicación, si usa TLS con verificación). Prácticas mínimas:

- **Inventario** de todos los certificados (servidores, listeners, poolers, réplicas, certificados de cliente de aplicaciones, CA intermedias y raíz) con su caducidad.
- **Alertas** con antelación suficiente (por ejemplo, 30 y 7 días), comprobando el certificado que **realmente presenta** el servicio (no solo el archivo en disco).
- **Automatización** de la renovación y del despliegue (recarga del servicio).
- Atención especial a la caducidad de las **CA intermedias y raíz**, que afecta a todos los certificados emitidos por ellas.

---

## 6. Ejemplos ilustrativos

### 6.1. Inspeccionar un certificado

```bash
openssl x509 -in /var/lib/pgsql/17/data/server.crt -noout -subject -issuer -dates -ext subjectAltName
# subject=CN = pgsrv03.empresa.local
# issuer=CN = Empresa Issuing CA 01, O = Empresa
# notBefore=Jun  1 00:00:00 2026 GMT
# notAfter=May 31 23:59:59 2027 GMT
# X509v3 Subject Alternative Name:
#     DNS:pgsrv03.empresa.local, DNS:db-ventas.empresa.local, DNS:db-ventas-ro.empresa.local

openssl x509 -in server.crt -noout -checkend $((30*24*3600)) && echo "Válido más de 30 días" || echo "Caduca en menos de 30 días"
```

El certificado cubre el nombre del servidor y los alias de servicio que usan las aplicaciones; `-checkend` permite automatizar la alerta de caducidad.

### 6.2. Comprobar el certificado que presenta realmente el servicio

```bash
# PostgreSQL (OpenSSL 1.1.1+ admite la negociación previa de PostgreSQL)
openssl s_client -connect db-ventas.empresa.local:5432 -starttls postgres \
        -servername db-ventas.empresa.local -verify_hostname db-ventas.empresa.local \
        -CAfile /etc/pki/ca-trust/source/anchors/empresa-root.crt </dev/null 2>/dev/null \
  | grep -E "subject=|issuer=|Verify return code|Protocol|Cipher"

# Oracle TCPS (TLS directo en el puerto del listener)
openssl s_client -connect db-erp.empresa.local:2484 -CAfile empresa-root.crt </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -dates
```

`Verify return code: 0 (ok)` indica que la cadena es válida para la CA indicada. Comprobar el servicio en ejecución (y no solo el archivo) detecta casos como un certificado renovado en disco pero no recargado.

### 6.3. Configuración TLS de un servidor PostgreSQL

```bash
# Archivos (cadena = certificado del servidor + intermedio)
sudo install -o postgres -g postgres -m 0644 pgsrv03-fullchain.crt /var/lib/pgsql/17/data/server.crt
sudo install -o postgres -g postgres -m 0600 pgsrv03.key           /var/lib/pgsql/17/data/server.key
sudo install -o postgres -g postgres -m 0644 empresa-root.crt      /var/lib/pgsql/17/data/root.crt
```

```ini
# postgresql.conf
ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'
ssl_ca_file = 'root.crt'                 # para verificar certificados de cliente
ssl_min_protocol_version = 'TLSv1.2'
```

```text
# pg_hba.conf
# TIPO      BASE         USUARIO     DIRECCIÓN       MÉTODO          OPCIONES
local       all          all                         peer
hostssl     erp          app_ventas  10.0.4.0/24     scram-sha-256
hostssl     replication  replicador  10.20.0.31/32   cert
hostssl     erp          informes    10.0.6.0/24     scram-sha-256   clientcert=verify-full
hostnossl   all          all         0.0.0.0/0       reject
```

```sql
SELECT pg_reload_conf();
SELECT pid, usename, client_addr, ssl, version, cipher, client_dn
FROM   pg_stat_ssl JOIN pg_stat_activity USING (pid)
WHERE  backend_type = 'client backend';
```

Las aplicaciones solo pueden conectarse con TLS (y la última regla rechaza explícitamente cualquier intento sin cifrar); la réplica se autentica con su certificado de cliente; los usuarios de informes necesitan contraseña **y** un certificado de cliente cuyo CN coincida con su usuario. `pg_stat_ssl` permite verificar qué conexiones están cifradas y con qué versión.

### 6.4. Cadena de conexión segura del cliente PostgreSQL

```text
postgresql://app_ventas@db-ventas.empresa.local:5432/erp?sslmode=verify-full&sslrootcert=/etc/pki/ca-trust/source/anchors/empresa-root.crt

# PostgreSQL 16+: usar el almacén de confianza del sistema (implica verify-full)
postgresql://app_ventas@db-ventas.empresa.local:5432/erp?sslrootcert=system

# Réplica (primary_conninfo) con certificado de cliente
host=pgsrv03.empresa.local port=5432 user=replicador sslmode=verify-full
  sslrootcert=/var/lib/pgsql/.postgresql/root.crt
  sslcert=/var/lib/pgsql/.postgresql/replicador.crt sslkey=/var/lib/pgsql/.postgresql/replicador.key
```

La conexión se hace por el alias `db-ventas.empresa.local`, que figura en el SAN del certificado: `verify-full` verificará la CA y el nombre.

### 6.5. Wallet y listener TCPS en Oracle

```bash
# Crear el wallet del servidor con inicio de sesión automático
orapki wallet create -wallet /u01/app/oracle/wallet/srv -pwd '<contraseña>' -auto_login

# Generar la clave y la solicitud de certificado
orapki wallet add -wallet /u01/app/oracle/wallet/srv -pwd '<contraseña>' \
       -dn "CN=db-erp.empresa.local,O=Empresa,C=CO" -keysize 2048 \
       -addext_san DNS:db-erp.empresa.local -addext_san DNS:dbsrv01.empresa.local
orapki wallet export -wallet /u01/app/oracle/wallet/srv -pwd '<contraseña>' \
       -dn "CN=db-erp.empresa.local,O=Empresa,C=CO" -request /tmp/db-erp.csr

# (La PKI interna firma la solicitud.) Importar la cadena de confianza y el certificado firmado
orapki wallet add -wallet /u01/app/oracle/wallet/srv -pwd '<contraseña>' -trusted_cert -cert empresa-root.crt
orapki wallet add -wallet /u01/app/oracle/wallet/srv -pwd '<contraseña>' -trusted_cert -cert empresa-issuing.crt
orapki wallet add -wallet /u01/app/oracle/wallet/srv -pwd '<contraseña>' -user_cert -cert db-erp.crt

orapki wallet display -wallet /u01/app/oracle/wallet/srv
```

```text
# listener.ora
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = dbsrv01.empresa.local)(PORT = 1521)))
    (DESCRIPTION = (ADDRESS = (PROTOCOL = TCPS)(HOST = dbsrv01.empresa.local)(PORT = 2484))))
WALLET_LOCATION = (SOURCE = (METHOD = FILE)(METHOD_DATA = (DIRECTORY = /u01/app/oracle/wallet/srv)))
SSL_CLIENT_AUTHENTICATION = FALSE

# sqlnet.ora (servidor)
WALLET_LOCATION = (SOURCE = (METHOD = FILE)(METHOD_DATA = (DIRECTORY = /u01/app/oracle/wallet/srv)))
SSL_CLIENT_AUTHENTICATION = FALSE
SSL_VERSION = 1.2
```

```text
# tnsnames.ora del cliente
ERP_TLS =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCPS)(HOST = db-erp.empresa.local)(PORT = 2484))
    (CONNECT_DATA = (SERVICE_NAME = erp.empresa.local))
    (SECURITY = (SSL_SERVER_DN_MATCH = TRUE)))
```

Ejemplo orientativo: la sintaxis exacta de `orapki` (en particular las extensiones SAN) y los parámetros de ubicación del wallet varían entre versiones; en 23ai, además, el cliente puede verificar al servidor con el almacén de certificados del sistema sin wallet propio. `SSL_CLIENT_AUTHENTICATION = FALSE` configura TLS con autenticación solo del servidor (los usuarios se autentican con contraseña).

### 6.6. Comprobar el cifrado de las sesiones de Oracle

```sql
SELECT sid, username, network_service_banner
FROM   v$session_connect_info
WHERE  sid = SYS_CONTEXT('USERENV', 'SID');

SELECT SYS_CONTEXT('USERENV', 'NETWORK_PROTOCOL') AS protocolo FROM dual;   -- 'tcps' si la sesión usa TLS
```

`NETWORK_PROTOCOL = tcps` confirma que la sesión actual usa TLS; `V$SESSION_CONNECT_INFO` muestra los servicios de red usados (incluidos el cifrado nativo y el control de integridad si están activos).

### 6.7. Vigilar la caducidad de los certificados de los servicios

```bash
#!/bin/bash
# Comprobación de caducidad de los certificados presentados por los servicios de base de datos
for destino in "db-ventas.empresa.local:5432:postgres" "db-erp.empresa.local:2484:"; do
    IFS=: read -r host puerto starttls <<< "$destino"
    opcion=${starttls:+-starttls $starttls}
    fin=$(openssl s_client -connect "$host:$puerto" $opcion -servername "$host" </dev/null 2>/dev/null \
          | openssl x509 -noout -enddate | cut -d= -f2)
    dias=$(( ( $(date -d "$fin" +%s) - $(date +%s) ) / 86400 ))
    echo "$host:$puerto caduca el $fin ($dias días)"
done
```

Un script como este (o, mejor, la función equivalente de la plataforma de monitoreo) comprueba lo que los clientes realmente ven y permite alertar con antelación.

---

## 7. Enfoque profesional DBA

- **Exigir TLS** en las conexiones remotas a las bases de datos de producción (`hostssl` + regla de rechazo para conexiones sin cifrar en PostgreSQL; TCPS en Oracle), incluida la **replicación**, Data Guard, los enlaces entre bases y los poolers.
- **Exigir la verificación** en los clientes: `sslmode=verify-full` (o `sslrootcert=system`) en PostgreSQL; verificación del nombre o del DN del servidor en Oracle. Detectar y corregir los clientes en `prefer` o `require`.
- **Diseñar los certificados** con la PKI interna, con todos los nombres de conexión en el SAN (alias, réplicas, SCAN, VIP), cadenas completas y validez acotada.
- **Proteger las claves privadas** y los wallets: permisos estrictos, *auto-login* local cuando proceda, sin copiarlas entre servidores ni enviarlas por canales inseguros.
- **Configurar versiones y cifrados** acordes con la política de seguridad: TLS 1.2 como mínimo, TLS 1.3 preferido, sin conjuntos de cifrado débiles.
- **Planificar la migración** del cifrado nativo de Oracle Net a TLS donde se use.
- **Mantener el inventario** de certificados y **alertas de caducidad** basadas en lo que presentan los servicios; **automatizar** renovaciones y recargas; planificar con tiempo los cambios de CA.
- **Usar mTLS y la autenticación por certificado** donde aporte (replicación, servicios entre servidores, usuarios privilegiados como segundo factor).
- **Verificar** el estado real del cifrado (`pg_stat_ssl`, `NETWORK_PROTOCOL`, `V$SESSION_CONNECT_INFO`) y diagnosticar los errores de TLS con `openssl s_client`.
- **Coordinarse** con los equipos de seguridad (PKI, políticas criptográficas) y de aplicaciones (configuración de los controladores y almacenes de confianza).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Clientes PostgreSQL con `sslmode=prefer` (por defecto) | Conexiones sin cifrar o con un servidor suplantado ante un intermediario activo | `verify-full` y CA de confianza |
| `require` interpretado como "seguro" | Sin verificación del servidor | `verify-full` |
| Reglas `host` que admiten conexiones sin TLS | Tráfico en claro | `hostssl` + rechazo explícito de `hostnossl` |
| Certificados autofirmados en producción | Clientes configurados sin verificación | CA interna |
| SAN sin los alias de conexión | Fallos de verificación del nombre | Incluir todos los nombres de conexión |
| Conexión por dirección IP con verificación estricta | Fallo de verificación | Conectar por nombre o incluir la IP en el SAN |
| Cadena sin intermedios en el servidor | Fallos en algunos clientes | Certificado + intermedios |
| Clave privada con permisos abiertos | PostgreSQL rechaza la clave; exposición del secreto | `0600` (o `0640` con `root`) |
| Certificado caducado | Caída de todas las conexiones verificadas | Inventario, alertas, automatización |
| Renovación en disco sin recarga | El servicio sigue presentando el certificado antiguo | Recargar y verificar lo que presenta el servicio |
| Cambio de CA sin distribuir la nueva raíz | Fallos de verificación masivos | Distribuir la nueva CA antes de usarla |
| TLS 1.0/1.1 o cifrados débiles permitidos | Vulnerabilidades y no cumplimiento | Mínimo TLS 1.2; listas de cifrado seguras |
| Clientes antiguos sin soporte de TLS 1.2/1.3 | No pueden conectarse tras endurecer | Inventario de clientes antes del cambio |
| Cifrado nativo de Oracle Net como única protección | Sin autenticación del servidor; mecanismo en obsolescencia | Migrar a TLS |
| Replicación o Data Guard sin cifrar | Datos en claro entre centros de datos | TLS o cifrado en el transporte de redo y del WAL |
| Proxies que terminan TLS y reenvían en claro | Tramo sin protección | Cifrar también el tramo hasta la base |
| Pools ausentes con TLS | Costo del saludo en cada conexión | Pools de conexiones |
| Confundir TLS con el cifrado de los datos almacenados | Datos en disco y copias sin proteger | TDE, cifrado de copias y permisos |
| Wallets de Oracle con *auto-login* copiados a otros equipos | Uso de las credenciales fuera del servidor | *Auto-login* local; permisos estrictos |

---

## 9. Resumen conceptual

- **TLS** protege las conexiones TCP con **confidencialidad**, **integridad** y **autenticación** del servidor (y, con **TLS mutuo**, del cliente). Combina cifrado simétrico para los datos, intercambio de claves efímero (**secreto hacia adelante**) y firmas con criptografía asimétrica.
- Las versiones vigentes son **TLS 1.2** (mínimo recomendado) y **TLS 1.3** (preferida); SSL y TLS 1.0/1.1 deben estar desactivados.
- En el **saludo**, el servidor presenta su **certificado X.509** y demuestra que posee su clave privada; el cliente verifica la **cadena** hasta una **CA raíz** de su **almacén de confianza**, la **vigencia** y el **nombre** (contra los **SAN** del certificado).
- Los certificados se emiten preferiblemente por una **CA interna**, deben incluir todos los **nombres de conexión** (alias, réplicas, SCAN, VIP), presentarse con la **cadena completa** y **renovarse** antes de su **caducidad**, con inventario, alertas y automatización.
- **PostgreSQL**: `ssl = on`, certificado y clave (con permisos estrictos), recarga sin reinicio; `hostssl`, `clientcert` y el método `cert` en `pg_hba.conf`; en el cliente, **`sslmode`** (el valor por defecto `prefer` no protege contra intermediarios; usar **`verify-full`**), `sslrootcert` (incluido `system` en 16+) y `sslnegotiation=direct` (17+). `pg_stat_ssl` muestra el estado de cada conexión.
- **Oracle**: TLS mediante **TCPS** y **wallets** gestionados con **`orapki`**; parámetros `SSL_CLIENT_AUTHENTICATION`, `SSL_VERSION`, `SSL_SERVER_DN_MATCH`; usuarios autenticados por certificado; en **23ai**, TLS 1.3, TLS sin wallet en el cliente y verificación del nombre por defecto. El **cifrado nativo** de Oracle Net no autentica al servidor y Oracle recomienda TLS.
- La **replicación**, Data Guard, los enlaces entre bases y los poolers también deben cifrarse; los proxies que **terminan** TLS dejan un tramo que debe protegerse.
- TLS protege los datos **en tránsito**, no los **almacenados** (TDE, cifrado de copias).
- El DBA exige TLS y verificación, diseña los certificados, protege las claves, vigila la caducidad, verifica el estado real del cifrado y diagnostica los errores con `openssl s_client`.

---

## Referencias y documentación oficial

### TLS y certificados

- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 5246 — The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246)
- [RFC 8996 — Deprecating TLS 1.0 and TLS 1.1](https://www.rfc-editor.org/rfc/rfc8996)
- [RFC 5280 — Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280)
- [RFC 6125 — Representation and Verification of Domain-Based Application Service Identity (verificación del nombre)](https://www.rfc-editor.org/rfc/rfc6125)
- [RFC 8555 — Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555)
- [OpenSSL — Documentación (`x509`, `req`, `s_client`, `pkcs12`)](https://docs.openssl.org/master/man1/)
- [Mozilla — Server Side TLS (recomendaciones de configuración)](https://wiki.mozilla.org/Security/Server_Side_TLS)
- [Red Hat Enterprise Linux 9 — Securing networks: Using shared system certificates](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/securing_networks/)

### PostgreSQL

- [PostgreSQL — Secure TCP/IP Connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html)
- [PostgreSQL — Connections and Authentication: SSL (`ssl_*`)](https://www.postgresql.org/docs/current/runtime-config-connection.html#RUNTIME-CONFIG-CONNECTION-SSL)
- [PostgreSQL — The pg_hba.conf File (`hostssl`, `clientcert`)](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — Certificate Authentication](https://www.postgresql.org/docs/current/auth-cert.html)
- [PostgreSQL — libpq: SSL Support (`sslmode`, `sslrootcert`, `sslnegotiation`)](https://www.postgresql.org/docs/current/libpq-ssl.html)
- [PostgreSQL — `pg_stat_ssl`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-SSL-VIEW)
- [PostgreSQL — Preventing Server Spoofing](https://www.postgresql.org/docs/current/preventing-server-spoofing.html)
- [PgBouncer — Configuration: TLS settings](https://www.pgbouncer.org/config.html#tls-settings)

### Oracle Database

- [Oracle Database 19c — Security Guide: Configuring Transport Layer Security Authentication](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-secure-sockets-layer-authentication.html)
- [Oracle Database 19c — Security Guide: Using the orapki Utility to Manage PKI Elements](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/using-the-orapki-utility-to-manage-pki-elements.html)
- [Oracle Database 19c — Security Guide: Configuring Oracle Database Native Network Encryption and Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/configuring-network-data-encryption-and-integrity.html)
- [Oracle Database 19c — Net Services Reference: SSL/TLS parameters in sqlnet.ora and listener.ora](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/parameters-for-the-sqlnet.ora.html)
- [Oracle Database 23ai — Security Guide: Transport Layer Security (TLS 1.3, configuración sin wallet en el cliente)](https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/)
- [Oracle Data Guard 19c — Concepts and Administration: Redo Transport Services (seguridad del transporte)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/oracle-data-guard-redo-transport-services.html)

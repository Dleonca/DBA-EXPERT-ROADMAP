# Autenticación SSL/TLS en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** los fundamentos de TLS y de los certificados X.509, la configuración TLS del servidor PostgreSQL (`ssl`, `ssl_cert_file`, `ssl_key_file`, `ssl_ca_file`, versiones), las reglas `hostssl`, la opción `clientcert`, el método `cert`, los modos `sslmode` del cliente, `pg_stat_ssl` y la rotación de certificados del servidor se estudiaron en [S10D5](S10D5_TLS_CERTIFICADOS.md). Este documento se centra en la **autenticación** apoyada en TLS: la diferencia entre **cifrar el canal**, **autenticar al servidor** y **autenticar al cliente**; la **autenticación por certificado de cliente** de principio a fin (diseño de la PKI para clientes, emisión, correspondencia del CN o del DN con los roles mediante `clientname` y `pg_ident.conf`, revocación con CRL, rotación y distribución de las claves de cliente); la **combinación** de certificado y contraseña (`clientcert=verify-full` con SCRAM); el ***channel binding*** de SCRAM (`SCRAM-SHA-256-PLUS`, `channel_binding` en el cliente); las opciones recientes del cliente (`sslcertmode` en la 16, `sslnegotiation=direct` en la 17, `sslrootcert=system` en la 16); la protección de la clave del servidor (`ssl_passphrase_command`); los certificados en **replicación**, **poolers** y **controladores** (JDBC, formatos de clave); y el **monitoreo y diagnóstico**. La configuración de `pg_hba.conf` se estudió en [S16D4](S16D4_PG_HBA_CONF.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

TLS aporta a una conexión de PostgreSQL tres protecciones distintas, que conviene no confundir:

| Protección | Qué garantiza | Cómo se obtiene en PostgreSQL |
| --- | --- | --- |
| **Cifrado del canal** | Nadie puede leer ni modificar el tráfico | `ssl = on` en el servidor y TLS negociado (`sslmode=require` o superior) |
| **Autenticación del servidor** | El cliente habla con el servidor legítimo, no con un impostor | El cliente **verifica** el certificado del servidor (`sslmode=verify-full` con la CA de confianza) |
| **Autenticación del cliente** | El servidor sabe **quién** es el cliente | Certificado de cliente (`cert`, `clientcert`) o contraseña SCRAM (idealmente ligada al canal con *channel binding*) |

Muchas instalaciones activan TLS y creen estar protegidas, cuando solo tienen la primera protección: con `sslmode=require`, un intermediario puede presentar su propio certificado; y con una contraseña como única credencial, quien la robe puede conectarse desde cualquier equipo. La **autenticación por certificado de cliente** y el ***channel binding*** cierran esos huecos.

La autenticación por certificado es especialmente valiosa para:

- **Cuentas de servicio** (replicación, copias, monitoreo, aplicaciones): sin contraseñas estáticas que rotar o filtrar.
- **Accesos privilegiados**: certificado **y** contraseña como dos factores.
- Entornos con requisitos de **cumplimiento** que exigen autenticación mutua.

---

## 2. Fundamentos y conceptos

### 2.1. Qué protege cada configuración

| Servidor | Cliente | Cifrado | Servidor autenticado | Cliente autenticado por |
| --- | --- | --- | --- | --- |
| `host ... scram-sha-256` | `sslmode=prefer` | Si se negocia | No | Contraseña (expuesta a un intermediario que se haga pasar por servidor: con SCRAM, no obtiene la contraseña, pero sí acceso a la sesión que retransmite) |
| `hostssl ... scram-sha-256` | `sslmode=require` | Sí | No | Contraseña |
| `hostssl ... scram-sha-256` | **`sslmode=verify-full`** | Sí | **Sí** | Contraseña |
| `hostssl ... scram-sha-256` | `verify-full` + **`channel_binding=require`** | Sí | Sí | Contraseña **ligada al canal**: un intermediario no puede retransmitir la autenticación |
| **`hostssl ... cert`** | `verify-full` + certificado de cliente | Sí | Sí | **Certificado** |
| `hostssl ... scram-sha-256 clientcert=verify-full` | `verify-full` + certificado de cliente | Sí | Sí | **Certificado y contraseña** (dos factores) |

### 2.2. Autenticación por certificado de cliente

En el saludo TLS, si el servidor lo solicita, el cliente presenta su **certificado** y demuestra que posee la **clave privada** correspondiente ([S10D5](S10D5_TLS_CERTIFICADOS.md), sección 2.3). El servidor:

1. Verifica la **cadena** del certificado hasta una CA de su `ssl_ca_file`.
2. Comprueba, si hay listas de revocación (`ssl_crl_file`, `ssl_crl_dir`), que no esté **revocado**.
3. Comprueba la **vigencia**.
4. Según la regla de `pg_hba.conf`, relaciona la identidad del certificado con el **rol** solicitado.

| Opción en `pg_hba.conf` | Comportamiento |
| --- | --- |
| Método **`cert`** | El certificado es la **credencial**: su identidad (CN o DN) debe corresponder al rol (directamente o mediante `map`) |
| `clientcert=verify-ca` | Además del método de la regla (por ejemplo, SCRAM), exige un certificado válido firmado por la CA de confianza, sin comprobar su identidad |
| `clientcert=verify-full` | Igual, y además la identidad del certificado debe corresponder al rol |
| **`clientname=CN`** (por defecto) / `clientname=DN` (14+) | Qué identidad del certificado se usa: el **nombre común** o el **nombre distinguido completo** (`CN=...,OU=...,O=...`, en el formato RFC 2253) |
| `map=nombre` | Correspondencia en `pg_ident.conf` (por ejemplo, de un DN a un rol) |

Usar el **DN completo** evita que un certificado emitido por la misma CA para otra unidad u organización con el mismo CN sea aceptado como el mismo rol: es preferible cuando la CA emite certificados para muchos fines.

### 2.3. Certificados del cliente: ubicación y parámetros de libpq

| Parámetro | Función | Valor por defecto |
| --- | --- | --- |
| `sslcert` | Certificado del cliente | `~/.postgresql/postgresql.crt` |
| `sslkey` | Clave privada del cliente (permisos `0600`, o `0640` con propietario `root`) | `~/.postgresql/postgresql.key` |
| `sslpassword` | Frase de paso de una clave cifrada | — |
| `sslrootcert` | CA para verificar al servidor (`system` = almacén del SO, 16+) | `~/.postgresql/root.crt` |
| `sslcrl`, `sslcrldir` | Listas de revocación para el certificado del servidor | — |
| **`sslcertmode`** (16+) | `disable` (no enviar nunca certificado), `allow` (enviarlo si el servidor lo pide; por defecto), `require` (fallar si el servidor no lo pide) | `allow` |
| **`channel_binding`** | `disable`, `prefer` (por defecto), `require` | `prefer` |
| `sslnegotiation` (17+) | `postgres` (petición previa en el protocolo) o `direct` (TLS directo con ALPN) | `postgres` |
| `ssl_min_protocol_version` | Versión mínima de TLS aceptada por el cliente | `TLSv1.2` |

### 2.4. *Channel binding* en SCRAM

En el método SCRAM normal, la autenticación demuestra que el cliente conoce la contraseña, pero **no está ligada** a la conexión TLS concreta. Si el cliente no verifica el certificado del servidor, un intermediario que termine el TLS por su cuenta puede **retransmitir** el intercambio SCRAM al servidor real y quedarse con una sesión autenticada.

Con ***channel binding*** (**`SCRAM-SHA-256-PLUS`**, disponible cuando la conexión usa TLS), el cliente incluye en la prueba SCRAM un valor derivado del **certificado del servidor** que ve en su conexión TLS (`tls-server-end-point`). Si hay un intermediario, el certificado que ve el cliente no es el del servidor real, la prueba no coincide y la autenticación falla.

| Configuración | Resultado |
| --- | --- |
| Servidor con TLS y método `scram-sha-256`; cliente con `channel_binding=prefer` (por defecto) | Se usa *channel binding* si es posible; si no, SCRAM normal |
| Cliente con **`channel_binding=require`** | El cliente **exige** *channel binding*: protege aunque el cliente no verifique el certificado (aunque lo recomendable es verificarlo también) |
| Usuario con contraseña MD5 | No hay SCRAM ni *channel binding* |

### 2.5. Protección de la clave privada del servidor

| Opción | Funcionamiento | Consideración |
| --- | --- | --- |
| Clave sin cifrar con permisos `0600` | El servidor la lee directamente | Habitual; la protección es el control de acceso al sistema |
| Clave cifrada con frase de paso + **`ssl_passphrase_command`** | El servidor ejecuta un comando que devuelve la frase de paso (por ejemplo, obteniéndola de un gestor de secretos) | Con `ssl_passphrase_command_supports_reload = off` (por defecto), la clave cifrada **no se puede recargar** sin reinicio |
| Módulos de seguridad hardware | Mediante el motor de OpenSSL correspondiente | Entornos muy exigentes |

---

## 3. Arquitectura y componentes

### 3.1. PKI para certificados de cliente

```text
 CA raíz corporativa
   ├── CA intermedia de servidores ──► certificados de los servidores PostgreSQL (S10D5)
   └── CA intermedia de clientes PostgreSQL ──► certificados de:
            ├── servicios: svc_replicacion, svc_backup, svc_monitoreo
            ├── aplicaciones: app_portal, app_erp
            └── personas (opcional): mgarcia, jlopez
```

| Decisión | Recomendación |
| --- | --- |
| CA para clientes | Una **CA intermedia específica** para clientes de bases de datos; `ssl_ca_file` del servidor confía en ella (y no en toda la PKI corporativa), para que no se acepten certificados emitidos para otros fines |
| Identidad en el certificado | CN igual al rol (o a un identificador que el mapa traduce); con DN completo si la CA es compartida |
| Uso extendido | `clientAuth` |
| Validez | Corta (meses), con **renovación automatizada** (ACME, Vault PKI, certmonger) |
| Revocación | CRL publicada y cargada en el servidor (`ssl_crl_file`/`ssl_crl_dir`), actualizada periódicamente (con recarga) |
| Claves privadas | Generadas en el equipo del cliente; nunca enviadas por correo; permisos estrictos |

### 3.2. Dónde se usa la autenticación por certificado

| Caso | Configuración |
| --- | --- |
| **Replicación física** | Regla `hostssl replication svc_replicacion ... cert`; en la réplica, `primary_conninfo` con `sslcert`, `sslkey`, `sslrootcert` y `sslmode=verify-full` |
| **Herramientas de copia** (pgBackRest, Barman) | Conexiones a la base con certificado; las propias herramientas pueden usar TLS con certificados entre sus componentes |
| **Aplicaciones** | Certificado de la aplicación en el almacén del servidor de aplicaciones o en el gestor de secretos; controlador configurado con certificado y clave |
| **Poolers** | PgBouncer: `client_tls_*` (hacia los clientes, puede exigir certificados) y `server_tls_*` (hacia PostgreSQL, puede presentar su propio certificado); con `auth_type = cert`, PgBouncer autentica a los clientes por certificado |
| **Personas** | Certificados en tarjetas inteligentes o gestionados por la organización; combinados con contraseña (`clientcert=verify-full`) |

### 3.3. Controladores y formatos

| Cliente | Consideración |
| --- | --- |
| libpq (`psql`, la mayoría de controladores nativos) | Certificado y clave en PEM; clave con permisos `0600` |
| **JDBC de PostgreSQL** | Parámetros `sslcert`, `sslkey`, `sslrootcert`, `sslmode`; la clave se ha requerido tradicionalmente en formato **PKCS#8 DER** (`.pk8`); versiones recientes admiten otros formatos y almacenes PKCS#12; alternativa con `sslfactory` personalizada |
| .NET (Npgsql) | Certificado del cliente en PEM o PKCS#12 |
| Python (psycopg) | Usa libpq: mismos parámetros |
| Contenedores y Kubernetes | Certificados montados como secretos; renovación con cert-manager |

---

## 4. Funcionamiento interno

### 4.1. Conexión con certificado de cliente paso a paso

1. El cliente abre la conexión y negocia TLS (con la petición previa del protocolo o, con `sslnegotiation=direct` en la 17+, directamente con ALPN).
2. El servidor envía su certificado y **solicita** un certificado de cliente (si `ssl_ca_file` está configurado).
3. El cliente verifica el certificado del servidor (`verify-full`) y envía el suyo con la prueba de posesión de la clave.
4. El servidor verifica la cadena del certificado del cliente contra `ssl_ca_file`, la revocación (CRL) y la vigencia. Si el certificado no es válido, el saludo TLS **falla**; si el cliente no envió certificado, la conexión TLS se establece igualmente (la exigencia depende de la regla de `pg_hba.conf`).
5. El cliente envía el mensaje de inicio (rol, base).
6. Se evalúa `pg_hba.conf`: por ejemplo, `hostssl replication svc_replicacion 10.20.0.31/32 cert map=certs`.
7. El servidor extrae el CN (o DN, con `clientname=DN`) del certificado, consulta el mapa `certs` y comprueba que corresponde a `svc_replicacion`.
8. Si corresponde, la autenticación se completa sin contraseña.

### 4.2. Certificado y contraseña

Con `hostssl erp +admins 10.0.9.0/24 scram-sha-256 clientcert=verify-full`:

1. El cliente debe presentar un certificado válido cuyo CN corresponda al rol (paso del certificado).
2. Además, debe superar la autenticación SCRAM con la contraseña del rol.
3. Un atacante necesita **robar ambos**: la clave privada del certificado (en el equipo o la tarjeta del usuario) y la contraseña.

### 4.3. Revocación

| Aspecto | Detalle |
| --- | --- |
| Formato | CRL en PEM, en `ssl_crl_file` (un archivo) o `ssl_crl_dir` (directorio con archivos nombrados por *hash*, 14+) |
| Actualización | La CA publica una nueva CRL periódicamente; un proceso la descarga y **recarga** el servidor |
| Caducidad de la CRL | Si la CRL caduca (`nextUpdate` vencido), la verificación puede fallar para todos los certificados: el proceso de actualización debe ser fiable y vigilado |
| OCSP | PostgreSQL no consulta OCSP para los certificados de cliente |
| Alternativa | Certificados de **vida corta** (horas o días) que hacen menos crítica la revocación |

### 4.4. Rotación de certificados de cliente

| Paso | Acción |
| --- | --- |
| 1 | Emitir un certificado nuevo (normalmente con clave nueva) antes de la caducidad del actual |
| 2 | Desplegarlo en el cliente (archivo, almacén, secreto) |
| 3 | El cliente lo usa en las **conexiones nuevas** (los pools deben reciclar sus conexiones para recogerlo) |
| 4 | Revocar el anterior si procede |

Si la **CA de clientes** cambia, el servidor debe confiar en la nueva **antes** de que los clientes presenten certificados emitidos por ella (`ssl_ca_file` con ambas CA durante la transición).

---

## 5. Conceptos técnicos importantes

### 5.1. Configuración del servidor para autenticación por certificado

| Parámetro | Valor | Motivo |
| --- | --- | --- |
| `ssl` | `on` | — |
| `ssl_cert_file`, `ssl_key_file` | Certificado con la cadena completa y clave protegida | [S10D5](S10D5_TLS_CERTIFICADOS.md) |
| **`ssl_ca_file`** | **Solo** la(s) CA que emiten certificados de **cliente** | Sin este parámetro, el servidor no solicita certificados de cliente; con una CA demasiado amplia, acepta certificados emitidos para otros fines |
| `ssl_crl_file` / `ssl_crl_dir` | CRL de la CA de clientes | Revocación |
| `ssl_min_protocol_version` | `TLSv1.2` o `TLSv1.3` | — |
| `ssl_ciphers`, `ssl_tls13_ciphers` (18+), `ssl_groups`/`ssl_ecdh_curve` | Según la política criptográfica | — |
| `ssl_passphrase_command` | Si la clave está cifrada | — |
| `password_encryption` | `scram-sha-256` | Necesario para el *channel binding* |

### 5.2. Configuración del cliente recomendada

| Tipo de cliente | Parámetros |
| --- | --- |
| Aplicación con contraseña | `sslmode=verify-full`, `sslrootcert`, `channel_binding=require` |
| Aplicación o servicio con certificado | `sslmode=verify-full`, `sslrootcert`, `sslcert`, `sslkey`, `sslcertmode=require` (16+) |
| Persona con dos factores | `sslmode=verify-full`, certificado y clave, contraseña (o Kerberos) |

### 5.3. Monitoreo

| Pregunta | Fuente |
| --- | --- |
| ¿Qué conexiones usan TLS, con qué versión y cifrado? | `pg_stat_ssl` (`ssl`, `version`, `cipher`, `bits`) |
| ¿Quién se conectó con certificado y cuál? | `pg_stat_ssl` (`client_dn`, `client_serial`, `issuer_dn`) |
| ¿Hay conexiones sin TLS? | `pg_stat_ssl.ssl = false` para conexiones TCP |
| ¿Cuándo caducan los certificados? | Del servidor: con `openssl s_client` ([S10D5](S10D5_TLS_CERTIFICADOS.md), sección 6.7); de los clientes: inventario de la PKI |
| ¿Fallos de autenticación por certificado? | Registro del servidor con `log_connections` |
| ¿La CRL está vigente? | `openssl crl -nextupdate` en un proceso vigilado |

### 5.4. Errores frecuentes

| Mensaje | Causa |
| --- | --- |
| `connection requires a valid client certificate` | La regla exige certificado (`cert`, `clientcert`) y el cliente no lo envió (rutas, permisos, `sslcertmode=disable`) |
| `certificate authentication failed for user "U"` | El CN/DN no corresponde al rol ni al mapa |
| `SSL error: certificate verify failed` (en el cliente) | El cliente no confía en la CA del servidor, o falta un intermedio |
| `SSL error: tlsv1 alert unknown ca` / `certificate unknown` | El servidor no confía en la CA del certificado del cliente (`ssl_ca_file`) |
| `SSL error: sslv3 alert certificate revoked` | Certificado del cliente revocado |
| `private key file "..." has group or world access` | Permisos de la clave del cliente demasiado abiertos |
| `channel binding required, but server authenticated client without channel binding` | El cliente exige *channel binding* y el servidor no lo usó (contraseña MD5, método distinto de SCRAM, o sin TLS) |
| `server does not support SSL, but SSL was required` | `ssl = off` en el servidor o un pooler sin TLS |

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración del servidor

```ini
# conf.d/15-tls.conf
ssl = on
ssl_cert_file = '/pgconf/tls/server-fullchain.crt'
ssl_key_file  = '/pgconf/tls/server.key'
ssl_ca_file   = '/pgconf/tls/ca-clientes-pg.crt'       # solo la CA intermedia que emite certificados de cliente
ssl_crl_dir   = '/pgconf/tls/crl'                      # CRL actualizadas por un proceso programado
ssl_min_protocol_version = 'TLSv1.2'
password_encryption = 'scram-sha-256'
```

```text
# pg_hba.conf (fragmento)
hostssl replication svc_replicacion 10.20.0.0/24  cert           clientname=DN map=certs_dn
hostssl erp         app_portal      10.0.4.0/24   cert           map=certs
hostssl all         +dba            10.0.9.0/24   scram-sha-256  clientcert=verify-full
hostssl erp         app_legado      10.0.4.50/32  scram-sha-256
```

```text
# pg_ident.conf
certs_dn   "CN=replica1.empresa.local,OU=BD,O=Empresa,C=CO"   svc_replicacion
certs_dn   "CN=replica2.empresa.local,OU=BD,O=Empresa,C=CO"   svc_replicacion
certs      app-portal-prod                                   app_portal
```

### 6.2. Emisión de un certificado de cliente (esquema con OpenSSL)

```bash
# En el equipo del cliente: clave y solicitud (la clave no sale del equipo)
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
        -keyout svc_backup.key -out svc_backup.csr \
        -subj "/C=CO/O=Empresa/OU=BD/CN=svc_backup"
chmod 600 svc_backup.key

# En la CA de clientes (o en la PKI corporativa): firma con uso extendido clientAuth y validez corta
openssl x509 -req -in svc_backup.csr -CA ca-clientes-pg.crt -CAkey ca-clientes-pg.key \
        -CAcreateserial -days 90 -extfile <(printf "extendedKeyUsage=clientAuth") -out svc_backup.crt

openssl x509 -in svc_backup.crt -noout -subject -issuer -enddate -ext extendedKeyUsage
```

Esquema ilustrativo: en una organización, la emisión la realiza la PKI (Vault, ADCS, ACME interno) con automatización de la renovación.

### 6.3. Conexión del cliente con certificado

```bash
psql "host=db-erp.empresa.local dbname=postgres user=svc_backup \
      sslmode=verify-full sslrootcert=/etc/pki/empresa-root.crt \
      sslcert=/etc/pgbackup/svc_backup.crt sslkey=/etc/pgbackup/svc_backup.key sslcertmode=require"
```

```text
# primary_conninfo de una réplica
primary_conninfo = 'host=pg-primario.empresa.local user=svc_replicacion sslmode=verify-full
                    sslrootcert=/pgconf/tls/empresa-root.crt
                    sslcert=/pgconf/tls/replica1.crt sslkey=/pgconf/tls/replica1.key
                    application_name=replica1'
```

### 6.4. *Channel binding* obligatorio

```bash
psql "host=db-erp.empresa.local dbname=erp user=app_legado sslmode=verify-full \
      sslrootcert=/etc/pki/empresa-root.crt channel_binding=require"
```

```text
-- Si el rol tuviera contraseña MD5:
psql: error: connection to server ... failed: channel binding required, but server authenticated client without channel binding
```

### 6.5. Comprobar quién está conectado y cómo

```sql
SELECT a.pid, a.usename, a.application_name, a.client_addr,
       s.ssl, s.version, s.cipher, s.client_dn, s.client_serial, s.issuer_dn
FROM   pg_stat_activity a
JOIN   pg_stat_ssl s USING (pid)
WHERE  a.backend_type IN ('client backend', 'walsender')
ORDER  BY s.ssl, a.usename;
```

```text
  usename        | ssl | version |         cipher         |                     client_dn
-----------------+-----+---------+------------------------+------------------------------------------------
 app_legado      | f   |         |                        |                                                ← sin TLS: ¿por qué?
 app_portal      | t   | TLSv1.3 | TLS_AES_256_GCM_SHA384 | /CN=app-portal-prod
 svc_replicacion | t   | TLSv1.3 | TLS_AES_256_GCM_SHA384 | /C=CO/O=Empresa/OU=BD/CN=replica1.empresa.local
```

Resultado ilustrativo: una conexión de `app_legado` llega sin TLS; con las reglas del ejemplo 6.1 solo sería posible a través de otra regla `host` (por ejemplo, desde un pooler local), lo que conviene investigar.

### 6.6. Clave del servidor cifrada con frase de paso obtenida de un gestor de secretos

```ini
ssl_key_file = '/pgconf/tls/server.key.enc'
ssl_passphrase_command = '/usr/local/bin/obtener_frase_tls.sh'      # devuelve la frase por la salida estándar
ssl_passphrase_command_supports_reload = on                        # solo si el comando funciona sin interacción
```

### 6.7. Actualización programada de la CRL

```bash
#!/bin/bash
# Descargar la CRL de la CA de clientes, comprobar su vigencia e instalarla
set -euo pipefail
curl -fsS https://pki.empresa.local/crl/ca-clientes-pg.crl -o /tmp/ca-clientes-pg.crl
openssl crl -in /tmp/ca-clientes-pg.crl -inform DER -out /tmp/ca-clientes-pg.pem
openssl crl -in /tmp/ca-clientes-pg.pem -noout -nextupdate
install -o postgres -g postgres -m 0644 /tmp/ca-clientes-pg.pem /pgconf/tls/crl/ca-clientes-pg.pem
# ssl_crl_dir requiere los archivos nombrados por hash: openssl rehash /pgconf/tls/crl
openssl rehash /pgconf/tls/crl
psql -X -c "SELECT pg_reload_conf();"
```

### 6.8. Certificado de cliente para JDBC

```bash
# Convertir la clave PEM a PKCS#8 DER (formato tradicionalmente requerido por el controlador JDBC de PostgreSQL)
openssl pkcs8 -topk8 -inform PEM -outform DER -in app_portal.key -out app_portal.pk8 -nocrypt
```

```text
jdbc:postgresql://db-erp.empresa.local:5432/erp?sslmode=verify-full
    &sslrootcert=/etc/app/tls/empresa-root.crt
    &sslcert=/etc/app/tls/app_portal.crt
    &sslkey=/etc/app/tls/app_portal.pk8
```

La clave sin cifrar (`-nocrypt`) debe protegerse con permisos del sistema y, preferiblemente, entregarse desde un gestor de secretos.

---

## 7. Enfoque profesional DBA

- **Distinguir** cifrado, autenticación del servidor y autenticación del cliente, y exigir las tres en producción: `hostssl`, `sslmode=verify-full` en los clientes y un método fuerte de autenticación del cliente.
- **Usar certificados de cliente** para cuentas de servicio (replicación, copias, monitoreo, aplicaciones) y **certificado más contraseña** (`clientcert=verify-full`) para accesos privilegiados.
- **Diseñar la PKI de clientes** con una CA específica en `ssl_ca_file`, identidades claras (CN o DN con `clientname=DN`), validez corta y renovación automatizada.
- **Gestionar la revocación** con CRL actualizadas y vigiladas (o certificados de vida corta).
- **Activar el *channel binding*** (`channel_binding=require`) en los clientes que se autentican con contraseña, tras migrar todas las contraseñas a SCRAM.
- **Proteger las claves privadas** del servidor y de los clientes (permisos, gestores de secretos, `ssl_passphrase_command`).
- **Configurar los controladores** (formatos de clave, almacenes) y los **poolers** (TLS en ambos tramos) de forma coherente.
- **Vigilar** con `pg_stat_ssl` las conexiones sin TLS y las identidades de los certificados usados, y diagnosticar los fallos con el registro del servidor.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| TLS activo pero clientes con `require` | Sin autenticación del servidor | `verify-full` |
| Contraseña como única credencial en cuentas de servicio | Robo y reutilización | Certificados de cliente |
| `ssl_ca_file` con la raíz corporativa completa | Se aceptan certificados emitidos para cualquier fin | CA intermedia específica |
| Mapear solo por CN con una CA compartida | Suplantación entre certificados con el mismo CN | `clientname=DN` |
| Sin CRL o CRL caducada | Certificados robados siguen siendo válidos; o fallos masivos | Proceso de actualización vigilado; vida corta |
| Claves privadas de clientes con permisos abiertos | libpq las rechaza; exposición | `0600` |
| Certificados de cliente sin renovación automatizada | Caída de servicios (replicación, copias) al caducar | Automatización y alertas |
| Cambio de CA de clientes sin transición | Rechazo de todos los clientes | Confiar en ambas CA durante el cambio |
| `channel_binding=require` con contraseñas MD5 | Fallos de conexión | Migrar a SCRAM antes |
| Pooler sin TLS hacia el servidor o hacia los clientes | Tramo sin cifrar o sin autenticar | `client_tls_*` y `server_tls_*` |
| Clave del servidor cifrada sin `ssl_passphrase_command` | El servidor no arranca sin intervención | Comando no interactivo |
| JDBC con la clave en formato no admitido | Errores de carga de la clave | PKCS#8 DER u otros formatos admitidos por la versión del controlador |

---

## 9. Resumen conceptual

- TLS ofrece tres protecciones distintas: **cifrado** del canal, **autenticación del servidor** (solo si el cliente usa `verify-full`) y **autenticación del cliente** (certificado o contraseña SCRAM).
- La **autenticación por certificado de cliente** usa el método **`cert`** (el certificado es la credencial) o **`clientcert=verify-ca|verify-full`** junto a otro método (certificado más contraseña, dos factores); la identidad es el **CN** o el **DN** completo (`clientname=DN`, 14+), relacionada con los roles directamente o mediante **`pg_ident.conf`**.
- El servidor solo solicita certificados de cliente si tiene **`ssl_ca_file`**, que debe contener únicamente la CA de clientes; la revocación se gestiona con **CRL** (`ssl_crl_file`, `ssl_crl_dir`) actualizadas, o con certificados de vida corta.
- En el cliente (libpq): `sslcert`, `sslkey` (`0600`), `sslrootcert` (o `system`, 16+), **`sslcertmode`** (16+), **`channel_binding`** y `sslnegotiation=direct` (17+).
- El ***channel binding*** (`SCRAM-SHA-256-PLUS`, `channel_binding=require`) liga la autenticación por contraseña al canal TLS e impide que un intermediario la retransmita; requiere contraseñas SCRAM.
- La clave del servidor puede protegerse con **`ssl_passphrase_command`**; las de los clientes, con permisos y gestores de secretos.
- Los certificados de cliente se usan especialmente en **replicación**, **copias**, **monitoreo**, **aplicaciones** y **poolers**; los controladores pueden exigir formatos concretos (PKCS#8 DER en JDBC).
- La PKI de clientes requiere **diseño** (CA específica, identidades, validez), **automatización** (emisión y renovación), **transiciones planificadas** de CA y **monitoreo** (`pg_stat_ssl`, registros).

---

## Referencias y documentación oficial

- [PostgreSQL — Secure TCP/IP Connections with SSL (configuración del servidor, certificados de cliente, CRL)](https://www.postgresql.org/docs/current/ssl-tcp.html)
- [PostgreSQL — Certificate Authentication (`cert`, `clientname`, mapas)](https://www.postgresql.org/docs/current/auth-cert.html)
- [PostgreSQL — The pg_hba.conf File (`hostssl`, `clientcert`)](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — Password Authentication (SCRAM y *channel binding*)](https://www.postgresql.org/docs/current/auth-password.html)
- [PostgreSQL — libpq: SSL Support (`sslcert`, `sslkey`, `sslcertmode`, `sslnegotiation`, archivos por defecto)](https://www.postgresql.org/docs/current/libpq-ssl.html)
- [PostgreSQL — libpq: Parameter Key Words (`channel_binding`)](https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-PARAMKEYWORDS)
- [PostgreSQL — Connections and Authentication: SSL (`ssl_ca_file`, `ssl_crl_dir`, `ssl_passphrase_command`)](https://www.postgresql.org/docs/current/runtime-config-connection.html#RUNTIME-CONFIG-CONNECTION-SSL)
- [PostgreSQL — `pg_stat_ssl`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-SSL-VIEW)
- [RFC 5802 — SCRAM](https://www.rfc-editor.org/rfc/rfc5802) y [RFC 5929 — Channel Bindings for TLS (`tls-server-end-point`)](https://www.rfc-editor.org/rfc/rfc5929)
- [PostgreSQL JDBC Driver — Using SSL (certificados de cliente y formatos de clave)](https://jdbc.postgresql.org/documentation/ssl/)
- [PgBouncer — TLS settings](https://www.pgbouncer.org/config.html#tls-settings)
- [OpenSSL — Documentación (`req`, `x509`, `crl`, `pkcs8`, `rehash`)](https://docs.openssl.org/master/man1/)

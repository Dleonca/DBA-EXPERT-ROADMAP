# Examen diario — Semana 16, Día 5: Autenticación SSL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 16, Día 5: *Autenticación SSL*), `FUNDAMENTALS/S16D5_AUTENTICACION_SSL.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Qué protege cada combinación de regla del servidor y `sslmode` del cliente.
  - Autenticación por certificado de cliente (método `cert`, `clientcert=verify-ca/verify-full`, `clientname=CN/DN`, `map`).
  - Parámetros de libpq (`sslcert`, `sslkey`, `sslrootcert`, `sslcertmode`, `channel_binding`, `sslnegotiation`).
  - *Channel binding* (`SCRAM-SHA-256-PLUS`).
  - Protección de la clave privada del servidor (`ssl_passphrase_command`).
  - PKI para certificados de cliente; usos (replicación, copias, aplicaciones, poolers, personas); controladores y formatos.
  - Conexión con certificado paso a paso; certificado y contraseña; revocación (CRL); rotación.
  - Configuración recomendada de servidor y cliente; monitoreo con `pg_stat_ssl`; errores frecuentes.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Fundamentos de TLS y certificados de servidor (ya evaluados en la Semana 10, Día 5).
  - Tablespaces y almacenamiento → Semana 17.
  - TLS en Oracle (wallets) → Semana 21.
  - Copias con pgBackRest/Barman → Semanas 40 y 41; replicación física → Semana 44; PgBouncer → Semana 50.
  - Kubernetes y cert-manager → Semana 58; cifrado y seguridad avanzada → Semanas 65 y 72.

---

## Sección teórica

1. Compara la protección que ofrecen: `host` + `sslmode=prefer`, `hostssl` + `require`, `hostssl` + `verify-full`, y `verify-full` + `channel_binding=require`. ¿Qué gana un intermediario en el primer caso si el método es SCRAM?

2. Explica qué verifica el servidor en un certificado de cliente. Distingue el método `cert` de `clientcert=verify-ca` y `clientcert=verify-full`.

3. ¿Por qué es preferible `clientname=DN` cuando la CA emite certificados para muchos fines?

4. Explica el *channel binding*: qué problema resuelve y cómo funciona. ¿Cuándo no puede usarse?

5. ¿Por qué `ssl_ca_file` debe contener solo las CA que emiten certificados de cliente? ¿Qué ocurre si no se configura?

6. Describe la PKI recomendada para certificados de cliente: CA, identidad, uso extendido, validez, revocación y claves privadas.

7. Describe la conexión con certificado de cliente paso a paso hasta la autenticación sin contraseña.

8. Explica la revocación con CRL en PostgreSQL. ¿Qué riesgo tiene una CRL caducada? ¿Qué alternativa reduce la dependencia de la revocación?

9. Describe la rotación de certificados de cliente y el cambio de la CA de clientes. ¿Qué deben hacer los pools para recoger el certificado nuevo?

---

## Sección práctica

**Ejercicio 1. Diseño.** Configura la autenticación de:

a) La réplica física: regla de `pg_hba.conf` y `primary_conninfo` de la réplica.
b) Una aplicación que usa contraseña: parámetros de conexión recomendados.
c) Una aplicación sin contraseña estática, con certificado: parámetros del cliente y regla.
d) Los administradores con dos factores (certificado y contraseña).
e) Los parámetros del servidor necesarios (`ssl`, CA, CRL, protocolo mínimo, cifrado de contraseñas).
f) Un mapa de `pg_ident.conf` para un certificado con DN `CN=app-portal,O=Empresa` que debe entrar como `app_portal`.

**Ejercicio 2. Errores.** Indica la causa y la corrección:

a) `connection requires a valid client certificate`.
b) `certificate authentication failed for user "app_portal"`.
c) En el cliente: `SSL error: certificate verify failed`.
d) `SSL error: tlsv1 alert unknown ca`.
e) `private key file has group or world access`.
f) `channel binding required, but server authenticated client without channel binding`.
g) `server does not support SSL, but SSL was required`.

**Ejercicio 3. PKI y operación.** Analiza:

a) ¿Por qué usar una CA intermedia específica para clientes de bases de datos?
b) ¿Cómo automatizarías la renovación de certificados de vida corta?
c) ¿Cómo se actualiza la CRL en el servidor y cómo vigilarías su vigencia?
d) ¿Por qué no se deben enviar claves privadas por correo y dónde deben generarse?
e) La CA de clientes va a cambiar. Describe la transición sin cortes.

**Ejercicio 4. Clientes y poolers.** Analiza:

a) ¿Qué formato de clave ha requerido tradicionalmente el JDBC de PostgreSQL y qué hay que tener en cuenta?
b) ¿Qué hace `sslcertmode=require` y cuándo conviene?
c) ¿Cómo se configura TLS en PgBouncer hacia los clientes y hacia PostgreSQL? ¿Puede autenticar clientes por certificado?
d) ¿Cómo se gestionan los certificados en contenedores?
e) ¿Qué aporta `sslnegotiation=direct` (17+)?

**Ejercicio 5. Monitoreo y auditoría.** Analiza:

a) ¿Cómo comprobarías qué conexiones usan TLS, con qué versión y cifrado?
b) ¿Cómo identificarías qué certificado usó cada conexión?
c) ¿Cómo detectarías conexiones TCP sin TLS?
d) ¿Cómo vigilarías la caducidad de los certificados del servidor y de los clientes?
e) ¿Qué ventaja de seguridad tiene combinar certificado y contraseña?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | prefer: cifrado si se negocia, sin autenticar al servidor; require: cifrado sin autenticar al servidor; verify-full: autentica al servidor; + channel binding: la autenticación queda ligada al canal. Con SCRAM el intermediario no obtiene la contraseña, pero sí la sesión que retransmite. |
| T2 | Cadena hasta ssl_ca_file, CRL y vigencia. cert: el certificado es la credencial (CN/DN = rol); verify-ca: certificado válido además del método; verify-full: además, la identidad corresponde al rol. |
| T3 | Evita aceptar un certificado con el mismo CN emitido para otra unidad u organización. |
| T4 | Sin verificar al servidor, un intermediario puede retransmitir SCRAM; PLUS incluye en la prueba un valor del certificado del servidor visto por el cliente. No sirve con MD5, sin TLS ni con métodos distintos de SCRAM. |
| T5 | Si es más amplia, acepta certificados emitidos para otros fines; sin ella el servidor no solicita certificados de cliente. |
| T6 | CA intermedia específica; CN = rol (o DN); clientAuth; validez corta con renovación automática; CRL cargada y actualizada; claves generadas en el cliente con permisos estrictos. |
| T7 | TLS → certificado del servidor y solicitud del de cliente → el cliente verifica y envía el suyo con prueba de posesión → el servidor verifica cadena, CRL y vigencia → mensaje de inicio → pg_hba (cert map) → CN/DN según el mapa → autenticado. |
| T8 | ssl_crl_file/dir, actualizados con recarga; caducada (nextUpdate) puede fallar para todos. No hay OCSP: certificados de vida corta. |
| T9 | Emitir antes de caducar → desplegar → conexiones nuevas → revocar el anterior. Al cambiar de CA, ssl_ca_file con ambas durante la transición. Los pools deben reciclar sus conexiones. |
| P1 | a) `hostssl replication svc_replicacion IP/32 cert map=certs`; primary_conninfo con sslcert, sslkey, sslrootcert y sslmode=verify-full. b) verify-full, sslrootcert, channel_binding=require. c) verify-full, sslrootcert, sslcert, sslkey, sslcertmode=require; regla cert. d) `scram-sha-256 clientcert=verify-full`. e) ssl on, ssl_ca_file (CA de clientes), CRL, TLSv1.2/1.3, password_encryption scram. f) `certs "CN=app-portal,O=Empresa" app_portal` con clientname=DN. |
| P2 | a) No envió certificado (rutas, permisos, sslcertmode). b) CN/DN no corresponde: mapa o clientname. c) El cliente no confía en la CA del servidor o falta un intermedio. d) El servidor no confía en la CA del cliente: ssl_ca_file. e) chmod 0600. f) MD5, método distinto o sin TLS: SCRAM y hostssl. g) ssl off o pooler sin TLS. |
| P3 | a) Que no se acepten certificados emitidos para otros fines. b) ACME, Vault PKI o certmonger. c) Proceso que descarga la CRL y recarga; `openssl crl -nextupdate` vigilado. d) Riesgo de robo: se generan en el equipo del cliente. e) Confiar en ambas CA, emitir con la nueva, retirar la antigua. |
| P4 | a) PKCS#8 DER (.pk8); las recientes admiten otros formatos y PKCS#12. b) Falla si el servidor no pide certificado: servicios con certificado. c) client_tls_* y server_tls_*; sí, con auth_type=cert. d) Secretos montados y renovación con cert-manager. e) TLS directo con ALPN sin la petición previa del protocolo. |
| P5 | a) pg_stat_ssl (ssl, version, cipher, bits). b) client_dn, client_serial, issuer_dn. c) pg_stat_ssl.ssl = false en conexiones TCP. d) `openssl s_client` para el servidor e inventario de la PKI para los clientes. e) El atacante necesita robar la clave privada y la contraseña. |

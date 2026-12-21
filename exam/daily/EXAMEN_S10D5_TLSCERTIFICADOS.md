# Examen diario — Semana 10, Día 5: TLS y certificados

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 10, Día 5: *TLS y certificados*), `FUNDAMENTALS/S10D5_TLS_CERTIFICADOS.md`.
- **Motores involucrados:** TLS y PKI, con su configuración en PostgreSQL y en Oracle Net.
- **Temas incluidos (nivel conceptual y operativo):**
  - Fundamentos criptográficos (simétrica, asimétrica, ECDHE, firmas, hash, AEAD) y secreto hacia adelante.
  - Versiones de TLS (mínimo 1.2, preferir 1.3); saludo de TLS 1.3 y su coste.
  - Certificados X.509 (SAN, emisor, validez, usos); CA raíz e intermedias, cadenas y certificados autofirmados.
  - Almacenes de confianza y formatos (PEM, DER, PKCS#12); `openssl`; revocación, caducidad y renovación.
  - TLS mutuo y autenticación por certificado.
  - PostgreSQL: parámetros `ssl_*` y recarga; `hostssl`, método `cert`, `clientcert`; `sslmode` y su tabla de protección; `pg_stat_ssl`.
  - Oracle: wallets, `orapki`, TCPS, `SSL_SERVER_DN_MATCH`, `SSL_CLIENT_AUTHENTICATION`, novedades de 23ai; cifrado nativo (NNE) frente a TLS.
  - Operación de certificados (PKI, ACME, inventario).
  - Conexión TLS paso a paso en cada motor (`SSLRequest`, `sslnegotiation=direct`); verificación del nombre; rotación sin interrupción.
  - Qué protege y qué no protege TLS; diseño de certificados; cifrado de la replicación y de los enlaces; proxies y terminación de TLS; errores habituales; inventario y caducidad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diagnóstico de conexiones como laboratorio → Semana 10, Día 6.
  - Roles, `pg_hba.conf`, autenticación SCRAM y SSL en detalle → Semana 16.
  - Usuarios y autenticación en Oracle → Semana 21.
  - Replicación → Semanas 44 y 45; Data Guard y broker → Semanas 47 y 48; RAC → Semana 49; PgBouncer → Semana 50.
  - TDE y cifrado en reposo → Semana 65; seguridad avanzada y cumplimiento → Semana 72.
  - No se pide generar certificados ni ejecutar comandos.

---

## Sección teórica

1. Explica el papel del cifrado simétrico, la criptografía asimétrica y el intercambio ECDHE en TLS. ¿Qué es el secreto hacia adelante y por qué importa si se roba la clave privada del servidor?

2. ¿Qué versiones de TLS deben aceptarse? Describe el saludo de TLS 1.3 y qué verifica el cliente del certificado. ¿Por qué el coste del saludo importa menos con pools de conexiones?

3. Explica los campos clave de un certificado X.509, en especial los SAN, la validez y el uso extendido. ¿Qué se compara con el nombre del servidor?

4. Explica la cadena de confianza (raíz, intermedia, certificado final). ¿Por qué el servidor debe enviar los intermedios? Compara CA públicas, internas y certificados autofirmados.

5. Explica los valores de `sslmode` (`prefer`, `require`, `verify-ca`, `verify-full`) y contra qué protege cada uno. ¿Por qué el valor por defecto `prefer` es inseguro frente a un intermediario activo?

6. Explica `hostssl`, el método `cert` y `clientcert=verify-ca`/`verify-full` en `pg_hba.conf`. ¿Cómo se exige TLS a todos los clientes remotos?

7. Explica qué es un wallet de Oracle, qué contiene y para qué sirve `orapki`. ¿Qué novedades trae Oracle 23ai respecto a TLS?

8. Compara el cifrado nativo de Oracle Net (NNE) con TLS. ¿Por qué NNE no protege contra un intermediario y qué recomienda Oracle?

9. ¿Qué protege TLS y qué no? Menciona los datos en reposo, la verificación del cliente y los tramos donde un proxy termina TLS.

---

## Sección práctica

**Ejercicio 1. Diseñar los certificados.** Una empresa tiene un primario PostgreSQL `pgsrv03`, al que las aplicaciones se conectan por el alias `db-ventas`, dos réplicas accesibles por `db-ventas-ro`, y un clúster Oracle RAC con SCAN y VIP.

a) ¿Qué nombres SAN debe incluir el certificado del primario PostgreSQL?
b) ¿Qué emisor, tipo de clave, validez y uso extendido recomendarías?
c) ¿Qué nombres debe contemplar el certificado en RAC y por qué (redirección SCAN–VIP)?
d) ¿Por qué la clave privada debe generarse en el propio servidor y qué permisos exige PostgreSQL?
e) ¿Qué falla si un cliente se conecta por dirección IP con `sslmode=verify-full`?

**Ejercicio 2. Configurar PostgreSQL para exigir TLS verificado.** Analiza:

a) Enumera los parámetros del servidor que configurarías, incluida la versión mínima.
b) ¿Cómo deben quedar las reglas de `pg_hba.conf` para que ninguna conexión remota viaje sin cifrar?
c) ¿Qué parámetros de conexión debe usar el cliente? ¿Qué aporta `sslrootcert=system` (16+)?
d) Exige además un certificado de cliente junto con la contraseña SCRAM. ¿Qué opción usarías?
e) ¿Cómo verificarías desde la base qué conexiones usan TLS y con qué versión?
f) ¿Qué debe incluir `primary_conninfo` en las réplicas?

**Ejercicio 3. Diagnosticar errores.** Indica la causa y la solución:

a) `server certificate for "pgsrv03.empresa.local" does not match host name "db-ventas.empresa.local"`.
b) `certificate verify failed` solo en algunos clientes; otros se conectan sin problema.
c) `no pg_hba.conf entry for host ... SSL off`.
d) PostgreSQL arranca sin TLS: `private key file ... has group or world access`.
e) `ORA-29024: Certificate validation failure` en un cliente Oracle.
f) `ORA-28759: failure to open file` al usar el wallet.
g) Un lunes, todas las nuevas conexiones y la replicación fallan a la vez con `certificate has expired`.

**Ejercicio 4. Conexión paso a paso y rotación.** Analiza:

a) Describe la negociación tradicional de TLS en PostgreSQL (`SSLRequest`, `S`/`N`). ¿Cómo explota un intermediario el valor `prefer`?
b) ¿Qué cambia con `sslnegotiation=direct` en PostgreSQL 17?
c) Describe los pasos para rotar el certificado de PostgreSQL sin interrupción. ¿Qué ocurre con las conexiones existentes?
d) Describe la rotación en Oracle con `orapki` y el listener.
e) Si cambia la CA emisora, ¿qué debe hacerse antes de que el servidor presente el nuevo certificado y por qué?

**Ejercicio 5. Arquitectura y operación.** Analiza:

a) Compara los modelos de paso directo y terminación de TLS en un proxy. ¿Cómo gestiona PgBouncer los dos tramos?
b) ¿Qué conexiones, además de las aplicaciones, deben cifrarse (replicación, Data Guard, enlaces, herramientas)?
c) Diseña un proceso de inventario y vigilancia de caducidades. ¿Por qué debe comprobarse el certificado que realmente presenta el servicio y no solo el archivo en disco?
d) Una organización usa NNE por su sencillez y debe cumplir una auditoría. ¿Qué recomendarías?
e) ¿Qué formatos de archivo esperarías para un certificado PEM con su cadena, para un wallet de Oracle y para un truststore Java moderno?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Simétrico para los datos; asimétrico para la autenticación; ECDHE deriva claves de sesión sin transmitirlas. Las claves efímeras se descartan: robar la privada después no descifra el tráfico pasado. |
| T2 | Mínimo 1.2, preferir 1.3. ClientHello, ServerHello, certificado + CertificateVerify + Finished; el cliente verifica cadena, vigencia, revocación y nombre. El saludo se paga al abrir la conexión y el pool la reutiliza. |
| T3 | Subject, SAN, emisor, validez, clave, serie, KU/EKU (serverAuth/clientAuth), basic constraints, firma. El nombre de conexión se compara con los SAN. |
| T4 | Se valida cada firma hasta una raíz del almacén. Sin intermedio, muchos clientes no construyen la cadena. Públicas para Internet; internas habituales para bases de datos; autofirmados para laboratorio (en producción llevan a desactivar la verificación). |
| T5 | prefer cifra si puede sin verificar; require cifra sin verificar; verify-ca verifica la CA; verify-full verifica CA y nombre. Con prefer, un intermediario responde sin TLS o con un certificado falso y el cliente acepta. |
| T6 | `hostssl` solo admite TLS; `cert` autentica por CN; `clientcert` exige certificado además del método (full: el CN debe coincidir). Usar reglas remotas `hostssl` sin `host` que admitan conexiones sin cifrar. |
| T7 | PKCS#12 con clave, certificado, confianza y credenciales (auto-login); `orapki` crea, importa y muestra. 23ai: TLS 1.3, TLS sin wallet en el cliente (almacén del SO), DN match por defecto, configuración simplificada. |
| T8 | NNE: sencillo y propietario, sin autenticación del servidor. TLS: estándar con certificados. Oracle recomienda TLS; el NNE tradicional está marcado como obsoleto en versiones recientes. |
| T9 | Protege los datos en tránsito y contra suplantación si se verifica; no protege datos en reposo, copias ni logs (TDE), ni sin verificación, ni credenciales débiles, ni tramos en claro tras terminación. |
| P1 | a) `pgsrv03` FQDN y `db-ventas` (más los nombres que usen los clientes). b) CA interna, ECDSA P-256 o RSA 2048/3072, validez acotada con renovación automatizada, serverAuth. c) SCAN y VIP, porque el cliente es redirigido. d) No transmitir la clave; 0600 de postgres o 0640 de root con grupo postgres. e) La verificación del nombre, salvo IP en el SAN. |
| P2 | a) `ssl=on`, `ssl_cert_file` con cadena, `ssl_key_file`, `ssl_min_protocol_version=TLSv1.2/1.3`. b) Solo `hostssl` para remotas. c) `sslmode=verify-full` + `sslrootcert`; `system` usa el almacén del SO e implica verify-full. d) `clientcert=verify-full` (o verify-ca) en una regla scram. e) `pg_stat_ssl`. f) `sslmode=verify-full` y `sslrootcert`, con `hostssl` replication en el primario. |
| P3 | a) Alias fuera del SAN: reemitir. b) Falta el intermedio en la cadena del servidor (algunos lo tienen en caché) o almacenes distintos. c) El cliente no usó TLS: configurar `sslmode`. d) Permisos de la clave. e) Cadena incompleta en el wallet del cliente. f) Ruta o permisos del wallet, auto-login ausente. g) Caducidad sin inventario: renovar, alertas y automatización. |
| P4 | a) SSLRequest → S o N; con N continúa en claro si prefer; un intermediario responde N o presenta un certificado falso. b) Inicia TLS directamente con ALPN, sin SSLRequest. c) Nueva clave y certificado con la cadena, sustituir, `pg_reload_conf`, verificar; las existentes siguen con el anterior. d) Importar en el wallet, recargar o reiniciar el listener (y la instancia si aplica), verificar. e) Distribuir la nueva CA a todos los clientes antes, o fallará su verificación. |
| P5 | a) Paso directo: el cliente verifica el certificado de la base. Terminación: ve el del proxy y el tramo proxy–base debe cifrarse. PgBouncer: `client_tls_*` y `server_tls_*`. b) Replicación, Data Guard por TCPS, enlaces (dblink, fdw), herramientas de copia y monitoreo. c) Inventario de todos los certificados y CA, alertas a 30 y 7 días, automatización; se comprueba lo que presenta el servicio porque puede no haberse recargado. d) Migrar a TLS. e) PEM `.crt`/`.pem`, PKCS#12 `ewallet.p12`, PKCS#12. |

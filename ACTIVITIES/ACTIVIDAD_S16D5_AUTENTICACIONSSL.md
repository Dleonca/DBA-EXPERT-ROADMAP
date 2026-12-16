# Actividad práctica — Semana 16, Día 5: Autenticación SSL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S16D5_AUTENTICACION_SSL.md`).

1. **Qué protege cada configuración.** Construye una tabla que indique, para cada combinación, si protege la confidencialidad del tráfico, si autentica al servidor, si autentica al cliente y si resiste un intermediario:
   - a) `hostssl` con `scram-sha-256` y cliente con `sslmode=require`.
   - b) Lo mismo con `sslmode=verify-full`.
   - c) `hostssl` con método `cert` y cliente con `verify-full`.
   - d) `hostssl` con `scram-sha-256` y la opción `clientcert=verify-full`.
   - e) SCRAM con *channel binding* obligatorio.

   Explica qué añade el *channel binding* a SCRAM y cuándo es útil aunque el cliente no use `verify-full`.

2. **Diseñar la PKI de clientes.** Una empresa quiere que sus procesos automáticos (ETL, copias, monitoreo) se autentiquen con certificado de cliente en lugar de contraseña. Diseña: la autoridad de certificación que emite los certificados de cliente, qué valor debe tener el nombre común del certificado y cómo se relaciona con el rol (incluido el uso de mapas en `pg_ident.conf`), dónde guarda cada cliente su certificado y su clave y con qué permisos, y qué parámetros de libpq usaría. Indica qué particularidades tiene un cliente JDBC con el formato de la clave.

3. **Revocación y rotación.** Un servidor de ETL fue comprometido y su certificado de cliente debe dejar de funcionar de inmediato, aunque no ha caducado. Explica cómo funciona la revocación con una lista de revocación (CRL) en PostgreSQL, cómo la mantendrías actualizada de forma programada y qué ocurre si la CRL caduca. Después describe cómo rotarías los certificados de 50 clientes sin cortar el servicio.

4. **Operación y errores frecuentes.** Analiza y propone acción:
   - a) Describe la consulta que mostraría quién está conectado, con qué versión de TLS y con qué certificado de cliente.
   - b) La clave privada del servidor debe estar cifrada con una frase de paso: explica qué problema crea al arrancar y recargar, y cómo la obtendrías desde un gestor de secretos.
   - c) Un cliente recibe un error de certificado porque se conecta por dirección IP y el certificado tiene un nombre DNS.
   - d) Un cliente se conecta con certificado pero el servidor no lo exige: explica qué regla de `pg_hba.conf` falta.

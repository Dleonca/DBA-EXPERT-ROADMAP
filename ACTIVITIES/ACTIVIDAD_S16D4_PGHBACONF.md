# Actividad práctica — Semana 16, Día 4: pg_hba.conf

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S16D4_PG_HBA_CONF.md`).

1. **Evaluar reglas paso a paso.** Dado este fragmento de `pg_hba.conf`, indica qué regla se aplica a cada intento de conexión y si tiene éxito:

   ```text
   local   all        postgres                       peer
   hostssl ventas     +app_ventas  10.20.0.0/24      scram-sha-256
   host    all        all          10.20.0.0/24      reject
   hostssl reportes   @analistas   10.30.0.0/16      ldap ...
   host    all        all          0.0.0.0/0         reject
   ```

   - a) El usuario `api_ventas` (miembro de `app_ventas`) desde 10.20.0.15 con TLS a la base `ventas`.
   - b) El mismo usuario y origen, pero sin TLS.
   - c) La analista `marta` (incluida en el archivo de nombres `analistas`, referenciado con `@`) desde 10.30.4.2 con TLS a la base `reportes`.
   - d) El usuario del sistema `postgres` por socket local.
   - e) `api_ventas` desde 10.20.0.15 con TLS a la base `reportes`.

   Explica qué pasaría con b) si se moviera la tercera línea al principio.

2. **Diseñar por bloques.** Diseña un `pg_hba.conf` organizado en bloques (administración local, replicación, aplicaciones, personas, rechazo final) para un entorno de producción y otro para desarrollo. Indica qué diferencias tendría cada entorno y por qué. Explica cómo usarías `pg_ident.conf` para que los administradores del sistema operativo entren con su usuario personal mapeado a un rol de la base, y cómo te ayudarían las inclusiones y las expresiones regulares de la versión 16 a mantener el archivo.

3. **Autenticación centralizada.** Compara LDAP en modo enlace simple frente a búsqueda más enlace, y Kerberos (GSSAPI), para autenticar a 200 empleados contra el directorio corporativo. Indica para cada método qué viaja por la red, qué requisitos tiene en el servidor y qué ocurre si el directorio no está disponible. Explica por qué es importante combinar LDAP con TLS y por qué el rol debe seguir existiendo en PostgreSQL aunque la contraseña esté en el directorio.

4. **Poolers, cambios y diagnóstico.** Analiza y propone acción:
   - a) Con PgBouncer delante, todas las conexiones llegan desde la IP del pooler: explica qué implica para las reglas por dirección y cómo autenticaría PgBouncer a los usuarios con `auth_query`.
   - b) Describe el ciclo de cambios de `pg_hba.conf` en producción: revisión, validación con la vista de reglas, recarga y verificación.
   - c) Un usuario no puede conectarse y el mensaje que recibe es genérico: explica dónde encontrarías la causa real del fallo y por qué el cliente no la recibe completa.

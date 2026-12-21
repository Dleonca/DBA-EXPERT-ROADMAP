# Examen diario — Semana 15, Día 3: Conexiones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 15, Día 3: *Conexiones*), `FUNDAMENTALS/S15D3_CONEXIONES.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Un proceso por conexión y sus consecuencias; conexiones activas, inactivas e inactivas en transacción; cuántas conexiones son útiles.
  - Parámetros de escucha (`listen_addresses`, `port`, sockets Unix).
  - Número de conexiones (`max_connections`, conexiones reservadas, límites por base y rol).
  - Tiempos máximos y detección de conexiones muertas (*keepalives*, `client_connection_check_interval`, `idle_in_transaction_session_timeout`, `idle_session_timeout`, `transaction_timeout`).
  - `pg_hba.conf` como introducción: campos, métodos, orden de evaluación; contraseñas SCRAM.
  - Ciclo de vida de una conexión; pools en la aplicación y externos; modos de PgBouncer; dimensionamiento.
  - Evaluación de `pg_hba.conf` paso a paso; efecto de cada tiempo máximo; conexiones y contención.
  - Diseño seguro de `pg_hba.conf`; mensajes de error frecuentes; monitoreo de conexiones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Registro de conexiones en detalle → Semana 15, Día 4.
  - Roles, privilegios, `pg_hba.conf` avanzado, `pg_ident.conf`, LDAP/Kerberos y TLS en PostgreSQL → Semana 16.
  - Monitoreo de sesiones con vistas de estadísticas → Semana 22.
  - Internals de procesos de servidor → Semana 27.
  - Pruebas de carga con `pgbench` → Semana 38.
  - PgBouncer en alta disponibilidad → Semana 50; seguridad avanzada → Semanas 65 y 72.

---

## Sección teórica

1. Explica las consecuencias del modelo de un proceso por conexión en memoria, estructuras compartidas y CPU. ¿Cuándo es relevante el coste de crear conexiones?

2. ¿Por qué el rendimiento no crece indefinidamente con el número de conexiones activas? Compara el coste de las conexiones activas, inactivas e inactivas en transacción.

3. Explica `listen_addresses`, `port` y `unix_socket_directories`. ¿Qué contexto tienen y qué implica?

4. Explica `max_connections`, `superuser_reserved_connections` y `reserved_connections`. ¿Qué error recibe un cliente al superar el límite?

5. Compara `idle_in_transaction_session_timeout`, `idle_session_timeout`, `transaction_timeout` y `statement_timeout`: qué cancelan o terminan y qué efecto tienen en el cliente. ¿Por qué hay que usar `idle_session_timeout` con cuidado?

6. ¿Para qué sirven los *keepalives* TCP y `client_connection_check_interval`?

7. Explica los campos de una regla de `pg_hba.conf` y las reglas de evaluación. ¿Qué ocurre si la autenticación de la primera regla que coincide falla?

8. Compara los métodos `scram-sha-256`, `md5`, `peer`, `cert`, `trust` y `reject`. ¿Qué hay que hacer para pasar un rol de MD5 a SCRAM?

9. Compara los pools en la aplicación y los externos. Explica los modos `session`, `transaction` y `statement` de PgBouncer y sus restricciones.

---

## Sección práctica

**Ejercicio 1. Evaluar `pg_hba.conf`.** Con estas reglas:

```text
local    all          postgres                     peer
local    all          all                          peer
hostssl  erp          app_erp     10.0.4.0/24      scram-sha-256
hostssl  replication  replicador  10.20.0.31/32    scram-sha-256
host     all          all         0.0.0.0/0        reject
```

Indica qué regla se aplica y el resultado:

a) `app_erp` a `erp` desde `10.0.4.21` con TLS y contraseña correcta.
b) Lo mismo sin TLS.
c) `app_erp` a `informes` desde `10.0.4.21` con TLS.
d) El usuario del SO `juan` conectando localmente como rol `postgres`.
e) `replicador` desde `10.20.0.32` con TLS.
f) Propón dos mejoras de seguridad o mantenimiento para estas reglas.

**Ejercicio 2. Mensajes de error.** Indica la causa y la acción:

a) `Connection refused`.
b) `Connection timed out`.
c) `no pg_hba.conf entry for host "10.0.9.5"`.
d) `password authentication failed` tras cambiar la regla a `scram-sha-256`, con la contraseña correcta.
e) `sorry, too many clients already`.
f) `terminating connection due to idle-in-transaction timeout`.
g) `role "informes" is not permitted to log in`.

**Ejercicio 3. Dimensionamiento.** Un servidor tiene 16 núcleos. Hay 12 instancias de una aplicación, cada una con un pool de 50 conexiones, más monitoreo, copias y 2 réplicas lógicas.

a) ¿Cuántas conexiones intentan abrir las aplicaciones en total? ¿Qué problema ves?
b) ¿Cuántas conexiones activas útiles estimarías y por qué?
c) Propón una arquitectura con PgBouncer y valores de `max_client_conn`, `default_pool_size` y `max_connections`.
d) ¿Qué modo de PgBouncer elegirías y qué funcionalidades de la aplicación debes revisar?
e) ¿Por qué un pool que limita las conexiones activas puede aumentar el rendimiento total?

**Ejercicio 4. Tiempos máximos.** Configura y justifica:

a) Evitar que transacciones abandonadas retengan bloqueos y el horizonte de `VACUUM`.
b) Cancelar consultas de informes cuyo cliente se ha desconectado.
c) Detectar clientes que desaparecieron sin cerrar a través de un cortafuegos con estado.
d) Limitar a 10 minutos las sentencias del rol de informes.
e) ¿Qué precaución hay con `idle_session_timeout` y los pools?

**Ejercicio 5. Diseño seguro y monitoreo.** Analiza:

a) Enumera las prácticas de diseño seguro de `pg_hba.conf` del material.
b) ¿Por qué evitar nombres de host en las reglas?
c) ¿Cómo validarías los cambios antes de recargar y cuándo se aplican?
d) ¿Qué consultarías para conocer el número de conexiones por estado, quién está conectado y cuánto falta para el límite?
e) ¿Cómo comprobarías qué conexiones usan TLS y el estado del pool de PgBouncer?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Memoria privada por proceso, entradas en ProcArray y bloqueos, cambios de contexto. Crear una conexión cuesta milisegundos: importa cuando se abre una por petición. |
| T2 | Contención (CPU, bloqueos ligeros, instantáneas) más allá de unas pocas veces los núcleos. Activa: CPU, memoria, E/S; inactiva: memoria; idle in transaction: además bloqueos y horizonte. |
| T3 | Direcciones IP de escucha (localhost por defecto; '*' con firewall), puerto, directorios del socket. Contexto postmaster: requieren reinicio. |
| T4 | Máximo de conexiones (dimensiona la memoria compartida); reservadas para superusuario y para `pg_use_reserved_connections`. `sorry, too many clients already` / `remaining connection slots are reserved`. |
| T5 | statement: cancela la sentencia (la sesión sigue); idle in transaction, idle session y transaction: terminan la sesión. Los pools mantienen conexiones inactivas a propósito. |
| T6 | Detectar clientes desaparecidos y mantener las conexiones a través de firewalls; cancelar las consultas largas de clientes que se fueron. |
| T7 | Tipo, base, usuario, dirección, método y opciones. En orden, gana la primera coincidencia; si ninguna coincide se rechaza; si la autenticación falla no se prueban las siguientes. |
| T8 | SCRAM recomendado; md5 heredado (obsoleto en la 18); peer: usuario del SO local; cert: certificado; trust: nunca; reject: cerrar. Volver a fijar la contraseña con `password_encryption=scram-sha-256`. |
| T9 | Aplicación: un pool por instancia y la suma crece; externo: control central. session: toda la conexión; transaction: por transacción, sin estado de sesión (SET, temporales, advisory, LISTEN); statement: sin transacciones multisentencia. |
| P1 | a) Regla 3, SCRAM correcto. b) Regla 5: reject. c) Regla 5: reject. d) Regla 1, peer: falla (juan ≠ postgres) sin probar más reglas. e) Regla 5: reject. f) Grupos `+rol` o `@archivo`, regla final reject documentada, reject explícito para el tráfico sin TLS, revisar la regla local all. |
| P2 | a) No escucha (listen_addresses o port) o el firewall rechaza. b) El firewall descarta o hay problemas de ruta. c) Ninguna regla coincide: añadir una específica. d) Contraseña guardada en MD5: volver a fijarla con SCRAM. e) max_connections agotado: pool, límites. f) Transacción abandonada: corregir la aplicación. g) Falta LOGIN. |
| P3 | a) 600: supera lo útil y la memoria. b) Del orden de 32–64 (2–4 × núcleos), medido. c) Las apps a PgBouncer (max_client_conn ≥ 600) con pool_size ≈ 40; max_connections ≈ 40 + monitoreo + copias + réplicas + DBA + margen (~100–150). d) Transaction: revisar SET, temporales, advisory, LISTEN y preparadas. e) La cola del pool sustituye a la contención dentro del servidor. |
| P4 | a) idle_in_transaction_session_timeout. b) client_connection_check_interval. c) tcp_keepalives_*. d) ALTER ROLE informes SET statement_timeout='10min'. e) El pool debe tolerar el cierre y reconectar, o no usarlo. |
| P5 | a) Reglas específicas, hostssl con rechazo sin TLS, SCRAM, peer local, sin trust, reject final, CIDR, grupos y archivos, versionado y validación, coherencia con listen_addresses y el firewall. b) Dependencia del DNS y lentitud. c) `pg_hba_file_rules`; con una recarga, a las conexiones nuevas. d) `pg_stat_activity` (state, usename, client_addr, application_name) frente a max_connections menos las reservadas. e) `pg_stat_ssl`; `SHOW POOLS`/`SHOW STATS`. |

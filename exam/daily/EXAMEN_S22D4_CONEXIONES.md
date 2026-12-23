# Examen diario — Semana 22, Día 4: Conexiones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 22, Día 4: *Conexiones*), `FUNDAMENTALS/S22D4_CONEXIONES.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de monitoreo, operación y capacidad):**
  - Coste de una conexión (creación, memoria, memoria compartida, CPU, contención).
  - Conexiones reservadas (`superuser_reserved_connections`, `reserved_connections`); límites por base y rol; `ALLOW_CONNECTIONS`.
  - Comportamiento de los pools de la aplicación (tamaño, espera, vida máxima, validación, *backoff* con *jitter*).
  - Conexiones muertas y *keepalives* (servidor y cliente).
  - Cadenas con varios servidores (`target_session_attrs`, `load_balance_hosts`).
  - Operación de PgBouncer (consola, `SHOW POOLS`/`STATS`, `PAUSE`/`RESUME`, `RECONNECT`) e indicadores.
  - Métricas de conexiones para el monitoreo.
  - Efecto en cascada; tormenta de reconexión.
  - Drenaje para mantenimientos; planificación de capacidad; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Jobs y programación → Semana 22, Día 5.
  - DRCP y sesiones de Oracle → Semana 23.
  - Replicación y conmutación → Semanas 44 a 46; PgBouncer en alta disponibilidad y balanceo → Semana 50.
  - Pruebas de carga y *capacity planning* en profundidad → Semanas 38 y 39.
  - Kubernetes y autoescalado → Semanas 58 y 59.

---

## Sección teórica

1. Describe los costes de una conexión. ¿Qué conclusión operativa doble se extrae?

2. Explica `superuser_reserved_connections` y `reserved_connections`. ¿Por qué `reserved_connections` es valiosa para el monitoreo?

3. Explica los límites por base y por rol y `ALLOW_CONNECTIONS`. ¿Se aplican a los superusuarios?

4. Explica las recomendaciones para los pools de aplicación: tamaño máximo, tiempo de espera, vida máxima, validación y reintentos. ¿Por qué no bastan en arquitecturas con muchas instancias?

5. ¿Qué problema resuelven los *keepalives* TCP y `client_connection_check_interval`? ¿Qué ocurre sin ellos con una sesión huérfana en transacción?

6. Explica `host=db1,db2,db3`, `target_session_attrs` y `load_balance_hosts`.

7. Explica `SHOW POOLS` de PgBouncer y sus indicadores `cl_waiting`, `sv_active` y `maxwait`.

8. Describe el efecto en cascada que termina en una tormenta de conexiones y las mitigaciones en cada punto.

9. ¿Por qué un reinicio o una conmutación provoca una tormenta de reconexión y cómo se mitiga?

---

## Sección práctica

**Ejercicio 1. Configuración.** Un servidor con `max_connections = 300` atiende 8 instancias de una aplicación, informes, monitoreo, copias y DBA.

a) Propón las conexiones reservadas y a quién darías `pg_use_reserved_connections`.
b) ¿Qué límites por rol aplicarías a informes?
c) Propón la configuración de los pools de las instancias (tamaño, vida máxima, espera, validación).
d) ¿Cómo detectarías y cerrarías sesiones huérfanas tras cortes de red?
e) ¿Introducirías PgBouncer? Justifica.
f) ¿Cómo configurarías la cadena de conexión para que la aplicación encuentre el primario tras una conmutación?

**Ejercicio 2. Diagnóstico con PgBouncer.** Indica la interpretación y la acción:

a) `cl_waiting` sostenido y `maxwait` creciente, con la base sin carga.
b) `cl_waiting` sostenido y el tiempo medio de transacción creciendo.
c) `sv_active` igual a `pool_size` de forma permanente.
d) Muchos `sv_idle`.
e) Hay que cambiar el servidor de destino sin errores en las aplicaciones.

**Ejercicio 3. Incidente.** A las 10:00 una consulta cambia de plan y empieza a tardar 5 s; a las 10:15 todas las aplicaciones fallan con `too many clients`.

a) Explica la secuencia de la cascada.
b) ¿Qué harías de inmediato?
c) ¿Qué mitigaciones estructurales propondrías?
d) ¿Qué métricas habrían alertado antes?
e) Tras reiniciar, cientos de clientes reconectan a la vez. ¿Qué medidas aplicarías?

**Ejercicio 4. Mantenimiento.** Describe cómo:

a) Impedir conexiones nuevas a una base y terminar las existentes.
b) Impedir conexiones de un usuario concreto.
c) Hacer un mantenimiento breve sin errores en las aplicaciones.
d) Planificar la capacidad de conexiones (pasos).
e) Detectar conexiones de días por falta de vida máxima en el pool.

**Ejercicio 5. Comparación.** Compara PostgreSQL y Oracle en:

a) Modelo de conexión y pool en el servidor.
b) Límites y reservas para administración.
c) Límite por usuario.
d) Conmutación transparente.
e) Detección de conexiones muertas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | fork, autenticación (SCRAM costoso), TLS, cachés; memoria privada creciente; estructuras compartidas por max_connections; cambios de contexto e instantáneas; contención. Reutilizar (pools) y limitar las activas. |
| T2 | Reservas para superusuarios y para pg_use_reserved_connections (16+). El monitoreo y los operadores pueden entrar con el servidor saturado. |
| T3 | ALTER DATABASE/ROLE … CONNECTION LIMIT; ALLOW_CONNECTIONS false impide conectar. No a superusuarios. |
| T4 | Según la concurrencia útil (la suma cabe), espera finita, reciclar (30–60 min), validar, backoff con jitter, application_name. La suma de muchas instancias desborda: pool central o límites por rol. |
| T5 | Detectan clientes desaparecidos y cortes; cancelan consultas de clientes ausentes. Sin ellos la sesión ocupa conexión, bloqueos y horizonte durante días. |
| T6 | Prueba los servidores en orden; elige primario/standby/read-write…; reparte aleatoriamente (16+). |
| T7 | Por base y usuario: cl_active, cl_waiting, sv_active/idle/used, maxwait. cl_waiting y maxwait sostenidos: pool pequeño o base lenta; sv_active=pool_size: agotado. |
| T8 | Consulta lenta → transacciones más largas → más conexiones → más contención → max_connections → reintentos. Pool central fijo, statement_timeout y límites por rol, backoff, monitoreo. |
| T9 | Muchas conexiones simultáneas con fork, SCRAM, TLS y cachés frías. Backoff con jitter, pool central, conexiones graduales. |
| P1 | a) superuser_reserved 3 y reserved 5–10 para monitoreo y operadores. b) CONNECTION LIMIT al rol de informes (y statement_timeout). c) Tamaño según concurrencia útil y suma < disponibles, maxLifetime 30–60 min, espera finita, validación. d) tcp_keepalives_*, idle_in_transaction_session_timeout, client_connection_check_interval. e) Sí, con 8 instancias: controla el total y absorbe picos. f) host=db1,db2 target_session_attrs=read-write. |
| P2 | a) Pool pequeño: subir pool_size. b) La base está lenta: investigar la causa (subir el pool empeora). c) Agotado: investigar transacciones largas o dimensionar. d) Sobredimensionado. e) Modificar [databases], RELOAD y RECONNECT o PAUSE/RESUME. |
| P3 | a) Plan cambiado → transacciones de 5 s → pools crecen → contención → límite → reintentos. b) Cancelar o terminar las consultas problemáticas y corregir el plan; reservar acceso con reserved_connections. c) Pool central, statement_timeout por rol, límites por rol, backoff. d) Conexiones activas y por estado, tasa de nuevas conexiones, cl_waiting, latencia. e) Backoff con jitter y pool central. |
| P4 | a) ALLOW_CONNECTIONS false + pg_terminate_backend. b) reject en pg_hba y recarga (o CONNECTION LIMIT 0). c) PgBouncer PAUSE/RESUME. d) Inventario de consumidores, concurrencia real, margen, memoria, revisión. e) now()-backend_start. |
| P5 | a) Proceso por conexión sin pool nativo frente a dedicado/compartido y DRCP. b) max_connections con reservas frente a PROCESSES/SESSIONS y SYSDBA. c) CONNECTION LIMIT frente a SESSIONS_PER_USER. d) target_session_attrs/proxies frente a servicios, FAN, Application Continuity. e) Keepalives frente a SQLNET.EXPIRE_TIME (DCD). |

# Examen diario — Semana 50, Día 3: PgBouncer

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 50, Día 3: *PgBouncer*), `FUNDAMENTALS/S50D3_PGBOUNCER.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Necesidad de agrupar conexiones.
  - Modos `session`, `transaction` y `statement`, y sus límites.
  - Parámetros, autenticación y TLS.
  - Dimensionamiento de *pools*.
  - Consola: `SHOW POOLS`, `PAUSE`, `RECONNECT` y `RESUME`.
  - Ubicación, varias instancias y cambio de primario.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cadena completa de *failover* → Semana 50, Día 4; replicación geográfica → Día 5.
  - Paneles de supervisión → Semana 60.
  - Balanceo (Semana 50, Día 2), HAProxy (Semana 46) y contención (Semana 39) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué son costosas miles de conexiones directas en PostgreSQL?

2. Diferencia conexión de cliente y conexión de servidor.

3. ¿Cuándo devuelve cada modo la conexión de servidor al *pool*?

4. ¿Por qué un `SET` de sesión es peligroso en modo `transaction`?

5. ¿Qué cambió con las sentencias preparadas en la versión 1.21? ¿Qué sigue sin funcionar?

6. ¿Por qué ampliar el *pool* no siempre reduce la espera?

7. ¿Qué ventaja ofrece `auth_query` frente a `auth_file`?

8. ¿Por qué se ejecutan varias instancias en el mismo puerto?

9. ¿Qué cambia en el control por IP cuando se añade PgBouncer?

---

## Sección práctica

**Ejercicio 1. Comprobar la compatibilidad.** La aplicación pasará a modo `transaction`. Indica si funciona y la alternativa:

a) `SET search_path = ventas` al conectar.
b) `SELECT pg_advisory_lock(42)` durante varias transacciones.
c) `LISTEN avisos`.
d) Tabla temporal creada y usada en la misma transacción.
e) Transacción de cinco sentencias.
f) `PREPARE consulta AS …` escrito en SQL.

**Ejercicio 2. Dimensionar.** PostgreSQL tiene 16 núcleos y `max_connections = 200`. Hay 6 servidores de aplicación, cada uno con su PgBouncer y `default_pool_size = 30`, para una base y un usuario.

a) ¿Cuántas conexiones de servidor puede haber en total?
b) Calcula el intervalo orientativo de conexiones activas útiles (núcleos × 2 a 4).
c) Propón un valor por PgBouncer y calcula el nuevo total.
d) Se añade un segundo usuario de aplicación. ¿Qué ocurre con el total? ¿Qué parámetro lo limita?
e) ¿Para qué hay que reservar conexiones?

**Ejercicio 3. Interpretar.**

```text
database | cl_active | cl_waiting | sv_active | sv_idle | maxwait
erp      |      1840 |         62 |        30 |       0 |       2
erp_ro   |       950 |          0 |        12 |      28 |       0
```

a) ¿Qué *pool* está saturado?
b) Con 30 conexiones y transacciones de 15 ms, ¿cuántas transacciones por segundo puede atender como máximo?
c) Si pasan a durar 40 ms, ¿cuál es el nuevo máximo?
d) Escribe la consulta en PostgreSQL que busca transacciones abiertas e inactivas.
e) ¿Qué pruebas antes de ampliar el *pool*? Da tres comprobaciones.

**Ejercicio 4. Configurar.**

a) Escribe las entradas `erp` y `erp_ro`, hacia los puertos 5000 y 5001 de `haproxy-vip`.
b) Escribe los parámetros: modo `transaction`, 5.000 clientes, *pool* de 30, máximo de 80 por base y espera máxima de 30 s.
c) Añade SCRAM, autenticación por consulta y TLS en ambos lados.
d) ¿Por qué la función de `auth_query` usa `SECURITY DEFINER` y un `search_path` fijo?
e) ¿A quién se le concede `EXECUTE`?

**Ejercicio 5. Cambiar de primario sin errores.** Dos PgBouncer apuntan a un HAProxy.

a) Escribe la secuencia completa.
b) ¿Qué ocurre con las transacciones en curso y con las nuevas durante `PAUSE`?
c) Una transacción lleva 20 minutos abierta. ¿Qué ocurre con `PAUSE`?
d) El *switchover* falla tras la pausa. ¿Qué debe hacer siempre el procedimiento?
e) La pausa dura 45 s y `query_wait_timeout` es de 30 s. ¿Qué ven los usuarios?
f) ¿En qué se diferencia de un *failover* no planificado?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Un proceso por conexión: memoria, contención y coste de abrirla. |
| T2 | Aplicación a PgBouncer, barata; PgBouncer a PostgreSQL, un proceso. |
| T3 | Al terminar la sesión, la transacción o la sentencia. |
| T4 | Queda en una conexión que luego usa otro cliente. |
| T5 | Admite las del protocolo con `max_prepared_statements`; no `PREPARE` en SQL. |
| T6 | Si el servidor está saturado o las transacciones son lentas, traslada la cola. |
| T7 | No hay que mantener una copia de las credenciales. |
| T8 | Cada proceso usa un solo núcleo. |
| T9 | PostgreSQL ve la IP de PgBouncer; se controla en este o en la red. |
| P1 | a) No: configurarlo por rol o base. b) No: bloqueo de transacción o conexión directa. c) No: conexión directa o modo `session`. d) Sí, con `ON COMMIT DROP`. e) Sí. f) No: preparadas del protocolo. |
| P2 | a) 180. b) De 32 a 64. c) Unas 8 a 10: 48 a 60. d) Se duplica: un *pool* por base y usuario; `max_db_connections`. e) Administración, replicación, copias y supervisión. |
| P3 | a) `erp`. b) 30 / 0,015 = 2.000. c) 750. d) `pg_stat_activity` con `state = 'idle in transaction'`. e) Transacciones lentas, inactivas, bloqueos y capacidad del servidor. |
| P4 | a) `host=haproxy-vip port=5000` y `5001`, `dbname=erp`. b) `pool_mode`, `max_client_conn`, `default_pool_size`, `max_db_connections` y `query_wait_timeout`. c) `auth_type`, `auth_user`, `auth_query`, `client_tls_sslmode` y `server_tls_sslmode`. d) Lee datos protegidos con privilegio limitado y evita objetos suplantados. e) Solo al usuario de autenticación. |
| P5 | a) `PAUSE` en ambos, *switchover*, `RECONNECT` y `RESUME` en ambos. b) Terminan; esperan. c) `PAUSE` espera hasta que acabe. d) Ejecutar `RESUME`. e) Errores en los que esperan más de 30 s. f) Se cortan transacciones: la aplicación debe reintentar. |

# Examen diario — Semana 22, Día 3: Sesiones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 22, Día 3: *Sesiones*), `FUNDAMENTALS/S22D3_SESIONES.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de monitoreo y actuación):**
  - Ciclo de vida de una sesión; estados (`active`, `idle`, `idle in transaction`, `aborted`).
  - `pg_stat_activity` (identidad, tiempos, estado, `backend_xmin`, `query_id`, `leader_pid`) y `backend_type`.
  - Eventos de espera (`Lock`, `LWLock`, `IO`, `Client`, `IPC`, `Timeout`, CPU) y su carácter instantáneo.
  - Tiempos máximos (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `idle_session_timeout`, `transaction_timeout`).
  - Cancelar y terminar (`pg_cancel_backend`, `pg_terminate_backend`, por qué no `kill -9`).
  - Estado de una sesión (parámetros, temporales, preparadas, cursores, bloqueos de asesoramiento, memoria).
  - Sesiones y horizonte de limpieza; sesiones en los registros.
  - Qué ocurre al cancelar; sesiones paralelas.
  - Sesiones problemáticas y actuación; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Conexiones y pools → Semana 22, Día 4; jobs → Día 5.
  - Sesiones de Oracle (`V$SESSION`, ASH) → Semana 23.
  - MVCC profundo y horizonte → Semana 28; internals de procesos → Semana 27.
  - Replicación y `walsender` → Semana 44; PgBouncer → Semana 50.

---

## Sección teórica

1. Describe el ciclo de vida de una sesión. ¿Qué libera el proceso al desconectarse?

2. Explica los estados de `pg_stat_activity`. ¿Por qué `idle in transaction` es problemático y `idle` no lo es tanto?

3. Explica las columnas `xact_start`, `query_start`, `state_change`, `backend_xmin` y `leader_pid`. ¿Qué muestra `query` en una sesión `idle`?

4. Explica los tipos de evento de espera. ¿Qué significa `wait_event` nulo con `state = active`? ¿Qué indica `ClientWrite`?

5. ¿Por qué los eventos de espera son instantáneos y cómo se obtiene su distribución en el tiempo?

6. Compara `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `idle_session_timeout` y `transaction_timeout`.

7. Compara `pg_cancel_backend` y `pg_terminate_backend`. ¿Quién puede usarlos? ¿Por qué no debe usarse `kill -9`?

8. Explica la relación entre `backend_xmin` y el horizonte de *vacuum* en función del nivel de aislamiento y del estado de la sesión.

9. ¿Qué ocurre al cancelar una sentencia y por qué a veces tarda? ¿Qué ocurre con los trabajadores paralelos al cancelar el líder?

---

## Sección práctica

**Ejercicio 1. Detectar sesiones problemáticas.** Indica la consulta o el criterio y la actuación:

a) Sentencias activas desde hace más de 10 minutos.
b) Sesiones `idle in transaction` desde hace más de 5 minutos.
c) Transacciones abiertas desde hace más de una hora.
d) La sesión que más retiene el horizonte de limpieza.
e) Cadenas de bloqueo y la sesión cabecera.
f) Muchas sesiones en la misma espera `LWLock`.

**Ejercicio 2. Escenario.** Las tablas de una base se hinchan desde ayer y `pg_stat_activity` muestra una sesión de la aplicación de informes en `idle in transaction` desde hace 20 horas.

a) ¿Por qué esa sesión explica la hinchazón?
b) ¿Qué información recogerías antes de actuar?
c) ¿Cancelarías o terminarías la sesión? Justifica.
d) ¿Qué configuración evitaría que se repita y a qué ámbito la aplicarías?
e) ¿Qué harías después respecto a las tablas hinchadas?

**Ejercicio 3. Interpretar esperas.** Interpreta:

a) `Lock / transactionid`.
b) `LWLock / LockManager` en muchas sesiones de una base con miles de particiones.
c) `LWLock / SubtransSLRU`.
d) `IO / DataFileRead` en la mayoría de sesiones activas.
e) `IPC / SyncRep`.
f) `Client / ClientRead` en sesiones `idle`.

**Ejercicio 4. Estado de sesión y tiempos máximos.** Analiza:

a) ¿Qué elementos de estado de una sesión se pierden si se reutiliza la conexión entre clientes?
b) ¿Cómo investigarías la memoria de una sesión ajena?
c) ¿Qué tiempo máximo aplicarías a una sesión que ejecuta DDL en producción?
d) ¿Por qué hay que tener cuidado con `idle_session_timeout` y los pools?
e) ¿Qué aporta `client_connection_check_interval`?
f) ¿Qué parámetros de registro ayudan a correlacionar sesiones?

**Ejercicio 5. Comparación.** Compara PostgreSQL y Oracle en:

a) Vista principal e identificadores de sesión.
b) Estados y transacción.
c) Eventos de espera (instantáneos, acumulados, historial).
d) Detección de bloqueadores.
e) Cancelar y terminar.
f) Impacto de una transacción abierta inactiva.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Conexión y backend → parámetros → alterna ejecutar/esperar → al desconectar revierte, elimina temporales y libera bloqueos y advisory locks. |
| T2 | active, idle, idle in transaction, aborted. idle in transaction retiene bloqueos y horizonte; idle solo ocupa conexión y memoria. |
| T3 | Inicio de transacción, de sentencia, último cambio de estado, horizonte de la instantánea, líder de paralelos. En idle muestra la última sentencia. |
| T4 | Bloqueos pesados, ligeros, E/S, cliente, actividad, IPC, timeout, buffer pin, extensión. Nulo con active = en CPU. ClientWrite: el cliente no consume los resultados. |
| T5 | Se ve el estado actual: muestreo periódico de pg_stat_activity o extensiones (pg_wait_sampling). |
| T6 | Cancela sentencias; cancela esperas de bloqueo; termina idle in transaction; termina idle; termina transacciones largas (17+). |
| T7 | Cancel: SIGINT, cancela la sentencia (sesión viva, transacción abortada); terminate: SIGTERM, revierte y cierra. Propio usuario, pg_signal_backend, superusuarios. kill -9 provoca el reinicio de todos los procesos. |
| T8 | Vacuum no elimina más allá del mínimo backend_xmin. RR/SER: toda la transacción; RC: la sentencia; idle in transaction con instantánea: indefinidamente; idle: nada. |
| T9 | SIGINT → marca → error en el siguiente CHECK_FOR_INTERRUPTS → transacción abortada. Tarda en código sin puntos de comprobación (extensiones C): terminate. Los trabajadores se detienen con el líder. |
| P1 | a) state='active' y now()-query_start > 10 min. b) state='idle in transaction' y now()-state_change > 5 min. c) now()-xact_start > 1 h. d) Mayor age(backend_xmin). e) pg_blocking_pids. f) Agrupar por wait_event. Actuaciones: analizar, cancelar o terminar, timeouts. |
| P2 | a) Retiene el horizonte y vacuum no limpia. b) Aplicación, usuario, origen, qué hizo, coste de revertir. c) Terminarla (cancelar no sirve: no hay sentencia en curso). d) idle_in_transaction_session_timeout por rol o global. e) VACUUM y, si hace falta, recuperar espacio. |
| P3 | a) Espera a que termine otra transacción (conflicto de fila). b) Contención en el gestor de bloqueos por muchas particiones. c) Muchos savepoints/subtransacciones. d) Lecturas de disco: caché o SQL. e) Espera a la réplica síncrona. f) Normal: esperando al cliente. |
| P4 | a) SET, temporales, preparadas, cursores, advisory locks, search_path, rol. b) pg_log_backend_memory_contexts(pid). c) lock_timeout. d) Los pools mantienen conexiones inactivas a propósito. e) Cancela consultas de clientes desaparecidos. f) log_line_prefix (%p, %u, %d, %a, %h, %c, %x, %Q), log_connections/disconnections, log_lock_waits. |
| P5 | a) pg_stat_activity/pid frente a V$SESSION/SID,SERIAL#/SPID. b) active/idle/idle in transaction frente a ACTIVE/INACTIVE + V$TRANSACTION. c) Instantáneos frente a instantáneos + acumulados + ASH. d) pg_blocking_pids frente a BLOCKING/FINAL_BLOCKING_SESSION. e) cancel/terminate frente a CANCEL SQL/KILL/DISCONNECT. f) Horizonte de vacuum frente a undo ACTIVE y bloqueos. |

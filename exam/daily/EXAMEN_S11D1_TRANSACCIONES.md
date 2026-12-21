# Examen diario — Semana 11, Día 1: Transacciones

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 11, Día 1: *Transacciones*), `FUNDAMENTALS/S11D1_TRANSACCIONES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel operativo y de arquitectura transaccional):**
  - Transacción de base de datos frente a transacción de negocio.
  - Identidad de las transacciones (XID virtual, XID, `xid8`, LSN; XID de Oracle, SCN, LTXID); ciclo de vida, *hint bits* y limpieza diferida.
  - Estructuras de estado (`pg_xact`, `pg_subtrans`, `pg_multixact`, ProcArray; tabla de transacciones, ITL, `V$TRANSACTION`).
  - Camino crítico del `COMMIT`; confirmación agrupada (*group commit*).
  - Transacciones y pools (modos sesión, transacción y sentencia; estado de sesión en modo transacción).
  - XA y transacciones preparadas o dudosas.
  - Métricas de actividad transaccional; coste de confirmar fila a fila.
  - Ambigüedad del `COMMIT` e idempotencia; `pg_xact_status`; Transaction Guard y Application Continuity.
  - Lectura en réplicas (retraso, espera por LSN, `remote_apply`); efecto de las transacciones en replicación lógica y CDC.
  - Límites de transacción en frameworks; concurrencia optimista; sagas; patrón *outbox*; tamaño de las transacciones; parámetros por transacción (`SET LOCAL`).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Propiedades ACID en profundidad → Semana 11, Día 2; MVCC y visibilidad → Semana 11, Día 3; niveles de aislamiento → Semana 11, Día 4; locks y deadlocks → Semana 11, Día 5.
  - PL/pgSQL y PL/SQL avanzados → Semana 12.
  - Transacciones complejas → Semana 13, Día 4.
  - Monitoreo de sesiones → Semana 22; AWR → Semana 23.
  - Internals de MVCC y XID → Semana 28; WAL → Semana 29; undo y redo → Semana 33.
  - Replicación física y lógica → Semanas 44 y 45; Data Guard → Semanas 47 y 48; PgBouncer → Semana 50.
  - CDC y sistemas distribuidos → Semana 67.
  - No se pide escribir código de aplicación.

---

## Sección teórica

1. Distingue la transacción de base de datos de la transacción de negocio. ¿Cuándo coinciden y qué ocurre cuando no?

2. ¿Por qué en PostgreSQL las transacciones de solo lectura no consumen XID y qué ventaja tiene? Compara los identificadores de transacción de cada motor.

3. Describe el ciclo de vida de una transacción en cada motor, incluidas las tareas diferidas después del `COMMIT` (*hint bits* y limpieza diferida de bloques).

4. Describe el camino crítico del `COMMIT` y qué componentes dominan su latencia. ¿Cómo se diagnostica en cada motor?

5. Explica la confirmación agrupada. ¿Por qué las transacciones por segundo escalan con la concurrencia y una sola sesión secuencial no?

6. Explica los modos de pool sesión, transacción y sentencia. ¿Qué elementos del estado de sesión dejan de funcionar en modo transacción y qué alternativas existen?

7. Explica XA y el riesgo operativo de las transacciones preparadas o dudosas en cada motor.

8. Explica la ambigüedad del `COMMIT` y por qué no se resuelve solo con el protocolo de red. Describe tres enfoques de solución.

9. ¿Qué problema de consistencia aparece al leer de réplicas justo después de escribir en el primario? Describe las soluciones del material.

---

## Sección práctica

**Ejercicio 1. Cálculo de rendimiento.** Una carga inserta 100.000 filas con una latencia de `fsync` de 0,5 ms, un viaje de red de 0,3 ms y 0,05 ms de trabajo por fila.

a) Calcula el tiempo confirmando fila a fila y en lotes de 1.000.
b) ¿Por qué más CPU o memoria no mejorarían el primer caso?
c) Con una latencia de sincronización de 2 ms y sin confirmación agrupada, ¿cuál sería el máximo de transacciones por segundo de una sesión?
d) ¿Qué soluciones propone el material?
e) ¿Qué indica una tasa alta de `xact_rollback`?

**Ejercicio 2. Ambigüedad y reintentos.** Una aplicación de pagos recibe un error de red tras enviar el `COMMIT`.

a) Explica los dos riesgos de reintentar y de no reintentar.
b) Diseña una solución idempotente con un identificador de petición.
c) Describe cómo resolvería la duda una aplicación PostgreSQL con `pg_current_xact_id()` y `pg_xact_status()`.
d) Describe el funcionamiento de Transaction Guard y qué garantiza `COMMITTED = FALSE`.
e) ¿Qué añade Application Continuity y qué requisitos tiene?

**Ejercicio 3. Pools y estado de sesión.** Una aplicación pasa a usar PgBouncer en `pool_mode=transaction`. Analiza los problemas de cada práctica y su alternativa:

a) `SET search_path = ventas` al abrir la conexión.
b) Uso de tablas temporales entre transacciones.
c) `pg_advisory_lock` para coordinar procesos.
d) `LISTEN`/`NOTIFY`.
e) Sentencias preparadas con nombre.
f) ¿Qué ocurre con las variables de paquete de Oracle bajo DRCP?

**Ejercicio 4. Diagnóstico de transacciones.** Indica la causa probable y la acción:

a) Muchas sesiones en `idle in transaction` con transacciones de varios minutos y poca actividad.
b) `pg_prepared_xacts` muestra una transacción de hace tres días y el `VACUUM` no limpia filas.
c) En Oracle, `DBA_2PC_PENDING` muestra transacciones dudosas que retienen bloqueos.
d) Un usuario crea un pedido y no lo ve al recargar la página, que lee de una réplica.
e) Un proceso por lotes confirma 50 millones de filas en una sola transacción y la decodificación lógica dispara el uso de disco y el retraso del CDC.
f) Una petición con `REQUIRES_NEW` queda bloqueada indefinidamente.

**Ejercicio 5. Patrones de diseño.** Analiza:

a) Describe la concurrencia optimista para una edición de varios minutos de un usuario. ¿Cuánto dura la transacción de base de datos?
b) Describe una saga para pedido, pago e inventario cuando falla la reserva de inventario. ¿Qué no ofrece una saga?
c) Explica el patrón *outbox* y qué debe vigilar el DBA en esa tabla.
d) ¿Por qué las arquitecturas modernas evitan XA?
e) ¿Cómo relajarías la durabilidad solo para una transacción en cada motor? ¿Por qué `SET LOCAL` es compatible con pools en modo transacción?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | BD: atómica en un motor. Negocio: operación con sentido, de milisegundos a días. Coinciden si es corta y en una sola BD; si no, hacen falta patrones de aplicación. |
| T2 | Solo XID virtual: no avanza el contador (wraparound) ni escribe en `pg_xact`. PG: vxid, xid, xid8, LSN. Oracle: XID (undo, ranura, secuencia), SCN, LTXID. |
| T3 | PG: XID en la primera escritura, versiones nuevas, commit en WAL y `pg_xact`; hint bits en lecturas posteriores. Oracle: undo, ranura e ITL, cambios en el lugar, SCN de confirmación; limpieza diferida del ITL. |
| T4 | Registro → escritura → sync (almacenamiento) → réplica síncrona → liberar → responder (red). `pg_stat_wal`/`pg_stat_io`, `log file sync`, retrasos de réplica. |
| T5 | Una escritura sincroniza los commits de varias sesiones (LGWR, sync hasta un LSN). Más sesiones = más commits por escritura; una sesión secuencial queda limitada por la latencia. |
| T6 | Sesión: como conexión directa. Transacción: conexión solo durante la transacción. Sentencia: sin transacciones multi-sentencia. Fallan `SET`, preparadas con nombre (salvo PgBouncer 1.21+), temporales, advisory de sesión, LISTEN, WITH HOLD. Usar `SET LOCAL`, `pg_advisory_xact_lock`. |
| T7 | 2PC coordinado por un gestor de transacciones. Las preparadas o dudosas retienen bloqueos y el horizonte de VACUUM o el freeze (PG) y bloqueos (Oracle) hasta que alguien las resuelve. |
| T8 | La conexión se corta tras confirmar: duplicar o perder. Idempotencia con ID único, `pg_xact_status`, Transaction Guard / Application Continuity. |
| T9 | La réplica aplica con retraso. Leer del primario tras escribir, esperar por LSN, `remote_apply`, consistencia de sesión en ADG. |
| P1 | a) ≈ 85 s frente a ≈ 5 s. b) El límite es la latencia secuencial del commit. c) ≈ 500 tps. d) Agrupar trabajo, concurrencia, carga masiva, relajar la durabilidad conscientemente. e) Errores, reintentos por serialización o deadlock, o frameworks que hacen rollback por defecto. |
| P2 | a) Reintentar puede duplicar; no reintentar puede perder. b) UUID de petición con `UNIQUE`: el segundo intento falla o se detecta. c) Obtener el XID antes del COMMIT y consultar `pg_xact_status` tras reconectar. d) LTXID con el resultado registrado en la misma transacción; `GET_LTXID_OUTCOME`; FALSE impide que se confirme después y hace seguro reintentar. e) Reproducción automática; servicios con `COMMIT_OUTCOME`, `FAILOVER_TYPE` y drivers compatibles. |
| P3 | a) Afecta a otra conexión: `SET LOCAL` o configuración por rol o base. b) Desaparecen o las ve otro cliente. c) Queda en la conexión del servidor: `pg_advisory_xact_lock`. d) No fiable. e) Incompatibles salvo `max_prepared_statements`. f) Se pierden o se comparten. |
| P4 | a) Transacciones que abarcan llamadas externas o el usuario: rediseñar y usar timeouts. b) Preparada olvidada: `COMMIT`/`ROLLBACK PREPARED`. c) Coordinar la resolución con la aplicación. d) Retraso de la réplica: leer del primario o esperar por LSN. e) Acumulación hasta el COMMIT y WAL retenido por la ranura: lotes moderados o streaming. f) La transacción interna espera a la externa. |
| P5 | a) Versión en la lectura y `UPDATE … WHERE version = :v`; 0 filas = conflicto; dura milisegundos. b) Pasos locales con compensación (reembolso, cancelar); sin aislamiento. c) Evento en la misma transacción y lector o CDC que publica; vigilar bloat/VACUUM y usar `SKIP LOCKED`. d) Transacciones dudosas, complejidad y bloqueos. e) `SET LOCAL synchronous_commit = off` / `COMMIT WRITE BATCH NOWAIT`; se restablece al terminar la transacción. |

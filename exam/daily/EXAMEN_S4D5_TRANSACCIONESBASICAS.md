# Examen diario — Semana 4, Día 5: Transacciones básicas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 4, Día 5: *Transacciones básicas*), `FUNDAMENTALS/S4D5_TRANSACCIONES_BASICAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel básico-operativo):**
  - Propiedades ACID y qué las rompe.
  - Inicio y fin de una transacción en cada motor; autocommit como propiedad del cliente; sentencias TCL.
  - Anomalías de concurrencia; niveles de aislamiento estándar frente a implementación real en cada motor.
  - Identificación y orden temporal: XID, `pg_xact` e instantáneas frente a SCN, tabla de transacciones e ITL.
  - Savepoints: subtransacciones en PostgreSQL frente a marcas en el undo en Oracle.
  - Qué ocurre en `COMMIT` (`fsync`, `log file sync`) y en `ROLLBACK`.
  - Visibilidad y conflictos de escritura (errores `40001` y `ORA-08177`); SSI a nivel conceptual.
  - Bloqueos de fila explícitos (`FOR UPDATE`, `NOWAIT`, `SKIP LOCKED`); deadlocks.
  - Wraparound de XID, 2PC y transacciones autónomas, solo a nivel conceptual.
  - Durabilidad configurable; transacciones largas e inactivas y sus protecciones; reintentos; actualización perdida; transacciones de solo lectura.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SQL avanzado → Semana 5.
  - Manejo de excepciones en PL/pgSQL y PL/SQL, y procedimientos con `COMMIT` → Semanas 7 y 8.
  - Transacciones, ACID, MVCC, aislamiento, locks y deadlocks en profundidad → Semana 11.
  - Transacciones complejas → Semana 13, Día 4.
  - Parámetros del servidor y perfiles o Resource Manager en la práctica → Semanas 15 y 21.
  - Monitoreo de sesiones y transacciones → Semanas 22 y 23.
  - Internals de MVCC, XID y wraparound → Semana 28; WAL y checkpoints → Semana 29; undo, redo, locks, latches y waits → Semana 33.
  - Replicación síncrona y RPO → Semanas 44 y 51.
  - No se pide escribir código de aplicación ni sentencias.

---

## Sección teórica

1. Explica las cuatro propiedades ACID, el mecanismo principal de cada una y qué la puede romper. ¿Por qué la consistencia depende en gran parte de quien diseña?

2. Compara el inicio y el fin de una transacción en PostgreSQL y en Oracle, incluido el comportamiento ante un error dentro de la transacción.

3. ¿Por qué el autocommit es casi siempre una propiedad del cliente o del controlador? Explica los dos errores frecuentes asociados.

4. Explica las anomalías lectura sucia, lectura no repetible, lectura fantasma, actualización perdida y sesgo de escritura.

5. Compara los niveles de aislamiento que ofrecen PostgreSQL y Oracle. ¿Por qué el `SERIALIZABLE` de Oracle no es serializable en sentido estricto? ¿Por qué ninguno de los dos motores ofrece lecturas sucias?

6. Explica qué ocurre en un `COMMIT` en cada motor. ¿Por qué su coste es dominado por una escritura síncrona, independientemente del tamaño de la transacción? ¿Qué es `log file sync`?

7. Compara el coste de un `ROLLBACK` en PostgreSQL y en Oracle, y explica por qué es tan diferente.

8. Explica cómo detecta y resuelve cada motor un deadlock. ¿Qué diferencia hay en lo que se revierte? ¿Cómo se previenen?

9. ¿Por qué una transacción larga o `idle in transaction` es tan dañina? Enumera sus efectos en cada motor y los mecanismos de protección disponibles.

---

## Sección práctica

**Ejercicio 1. Transferencia y errores.** Una transferencia debita la cuenta A y acredita la cuenta B.

a) Explica qué garantiza la atomicidad si el servidor cae entre ambas sentencias.
b) La aplicación usa JDBC con autocommit activado y sin control explícito. ¿Qué riesgo existe?
c) Dentro de la transacción, el segundo `UPDATE` viola una restricción. Describe qué ocurre en cada motor y qué debe hacer la aplicación.
d) Explica cómo un savepoint permitiría, en un lote de 1.000 registros, revertir solo el registro fallido, y cómo se implementa internamente en cada motor.

**Ejercicio 2. Identificar anomalías y niveles.** Identifica la anomalía y el nivel mínimo que la evitaría en cada motor:

a) Un informe suma los saldos al inicio y vuelve a leerlos al final de la misma transacción, y obtiene valores distintos.
b) Dos vendedores leen un stock de 5, cada uno resta 1 en la aplicación y escriben 4.
c) Dos médicos de guardia se dan de baja a la vez, cada uno creyendo que el otro sigue de guardia.
d) Un recuento de pedidos cambia entre dos consultas de la misma transacción porque se insertaron pedidos nuevos.

**Ejercicio 3. Prevenir la actualización perdida.** Para el caso b) del ejercicio anterior:

a) Describe las cuatro soluciones del material, de más simple a más compleja.
b) Explica el bloqueo optimista con columna de versión y qué indica que no se actualice ninguna fila.
c) Una cola de trabajos con varios procesos consumidores debe evitar que dos procesos tomen la misma tarea sin esperarse. ¿Qué cláusula usarías?
d) ¿Qué errores son reintentables en cada motor y cómo debe hacerse el reintento?

**Ejercicio 4. Diagnóstico de producción.** Indica la causa probable y la acción según el material:

a) PostgreSQL: varias tablas se hinchan y `pg_stat_activity` muestra una sesión `idle in transaction` desde hace 6 horas.
b) Oracle: el evento de espera dominante es `log file sync` en una carga que confirma cada fila.
c) Oracle: una sesión ejecutó `SELECT ... FOR UPDATE` en una herramienta y se fue a almorzar; otras sesiones están bloqueadas.
d) PostgreSQL: el log advierte sobre la edad de los XID y existe una transacción preparada olvidada.
e) Oracle: aparece `ORA-00060` en el alert log de forma recurrente entre dos procesos batch.

**Ejercicio 5. Durabilidad y solo lectura.** Analiza cada decisión:

a) Usar `synchronous_commit = off` solo para las transacciones que registran clics de navegación. ¿Qué se arriesga y qué no?
b) Usar `fsync = off` en producción para acelerar.
c) Configurar `COMMIT_WAIT = NOWAIT` en Oracle para todo el sistema financiero. ¿Qué impacto tiene sobre el RPO?
d) Un informe financiero de varias consultas que deben cuadrar entre sí. ¿Qué tipo de transacción usarías en cada motor?
e) Un backup lógico largo en PostgreSQL. ¿Qué ventaja ofrece `SERIALIZABLE READ ONLY DEFERRABLE`?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | A: todo o nada, con undo o versiones y registro; la rompen `NOLOGGING`/`UNLOGGED`. C: restricciones y lógica; la rompen reglas no declaradas. I: MVCC y bloqueos; la rompen niveles débiles. D: forzar el registro a disco; la rompen `fsync = off`, commits asíncronos o un almacenamiento que miente. El motor solo garantiza las reglas declaradas. |
| T2 | PG: inicio explícito con `BEGIN`, o cada sentencia es su propia transacción; un error aborta la transacción. Oracle: inicio implícito con el primer DML, COMMIT implícito en DDL; un error revierte solo la sentencia. |
| T3 | Lo controlan el cliente o el driver (`psql` activado, SQL*Plus desactivado, JDBC activado). Con autocommit, las operaciones de varias sentencias no son atómicas; sin `COMMIT`, quedan transacciones abiertas con bloqueos. |
| T4 | Definiciones correctas con su ejemplo. |
| T5 | PG: `READ UNCOMMITTED` se comporta como `READ COMMITTED`; `REPEATABLE READ` = instantánea sin fantasmas; `SERIALIZABLE` = SSI. Oracle: `READ COMMITTED` y `SERIALIZABLE` = instantánea que permite el *write skew*. MVCC siempre ofrece la última versión confirmada. |
| T6 | PG: registro de commit en el WAL, `fsync`, `pg_xact`, liberar bloqueos. Oracle: SCN, tabla de transacciones del undo, LGWR (`log file sync`). Las páginas se escriben después; un solo `fsync` por commit. |
| T7 | PG: marca el XID como abortado (casi instantáneo) y VACUUM limpia después. Oracle: aplica el undo en orden inverso, proporcional al trabajo hecho. |
| T8 | PG: `deadlock_timeout`, aborta una transacción (`40P01`). Oracle: falla la sentencia (`ORA-00060`), con traza y alert log, y la aplicación decide. Prevención: mismo orden de acceso, transacciones cortas, FK indexadas. |
| T9 | Bloqueos retenidos. PG: bloquea VACUUM en toda la base, riesgo de wraparound y colas de DDL. Oracle: retiene undo, `ORA-01555` en otros, `ORA-00054` en DDL, reversión lenta. Protecciones PG: `idle_in_transaction_session_timeout`, `statement_timeout`, `transaction_timeout`, `lock_timeout`. Oracle: `IDLE_TIME`, Resource Manager, transacciones prioritarias (23ai). |
| P1 | a) Registro y recuperación: ambos cambios o ninguno. b) El débito puede quedar confirmado sin el crédito. c) PG aborta (hace falta `ROLLBACK`); Oracle revierte la sentencia y la aplicación decide revertir todo. d) `SAVEPOINT` por registro y `ROLLBACK TO`; PG usa subtransacción (subXID), Oracle una marca en el undo. |
| P2 | a) Lectura no repetible: `REPEATABLE READ` en PG, `SERIALIZABLE` o `READ ONLY` en Oracle. b) Actualización perdida: actualización atómica o bloqueo. c) *Write skew*: `SERIALIZABLE` en PG; en Oracle, bloqueos explícitos. d) Fantasma: `REPEATABLE READ` en PG; `SERIALIZABLE` en Oracle. |
| P3 | a) `UPDATE` atómico, `FOR UPDATE`, versión optimista, aislamiento alto con reintentos. b) Si se actualizan 0 filas, otro proceso modificó el dato: reintentar. c) `FOR UPDATE SKIP LOCKED`. d) `40001`, `40P01`, `ORA-08177`, `ORA-00060`: repetir la transacción completa, con límite y espaciado. |
| P4 | a) Transacción inactiva que retiene el xmin: cerrarla y configurar el timeout. b) Commit por fila: agrupar en lotes. c) Bloqueos hasta `COMMIT`: cerrar la sesión y usar perfiles o Resource Manager. d) La transacción preparada impide congelar: resolverla (`COMMIT` o `ROLLBACK PREPARED`). e) Orden de acceso distinto o FK sin índice. |
| P5 | a) Pueden perderse los últimos commits, sin corrupción; aceptable para esos datos. b) Corrupción: nunca. c) Pérdida de transacciones confirmadas: empeora el RPO. d) `READ ONLY` en Oracle; `REPEATABLE READ` o `READ ONLY` en PG. e) No falla por serialización y no tiene sobrecarga SSI. |

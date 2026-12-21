# Examen diario — Semana 11, Día 5: Locks y deadlocks

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 11, Día 5: *Locks y deadlocks*), `FUNDAMENTALS/S11D5_LOCKS_DEADLOCKS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel operativo y de diagnóstico):**
  - Granularidad, modo, compatibilidad, duración, cola de espera, escalado (ninguno de los dos motores escala) y deadlock.
  - Niveles de sincronización (bloqueos pesados/enqueues, bloqueos de fila, LWLocks/latches).
  - Modos de bloqueo de tabla y de fila en PostgreSQL (`FOR KEY SHARE` frente a `FOR NO KEY UPDATE`; MultiXact).
  - Enqueues TX y TM de Oracle y sus modos; bloqueo de fila en el bloque (ITL, `enq: TX - allocate ITL entry`); `SELECT` sin TM.
  - Bloqueos de asesoramiento (sesión frente a transacción) y `DBMS_LOCK`.
  - Gestor de bloqueos de PostgreSQL (`max_locks_per_transaction`, *fast-path*, `log_lock_waits`).
  - Cola de espera y efecto en cadena del DDL (`lock_timeout`, `ORA-00054`, `DDL_LOCK_TIMEOUT`).
  - Detección de deadlocks (`40P01` frente a `ORA-00060`); claves foráneas sin índice; novedades de 23ai (reservas sin bloqueo, prioridad), a nivel de identificación.
  - Espera por una fila en cada motor; anatomía y causas de deadlocks; bloqueos y particiones.
  - Diagnóstico (`pg_blocking_pids`, `FINAL_BLOCKING_SESSION`); actuar sobre el bloqueo; tiempos máximos; prevención; filas calientes; cambios de esquema seguros.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - PL avanzado y `DBMS_LOCK` en profundidad → Semana 12.
  - Parámetros del servidor → Semanas 15 y 19.
  - Profiles y Resource Manager → Semanas 21 y 26.
  - Sesiones y monitoreo → Semanas 22 y 23; ASH → Semana 23.
  - Reindex, vacuum y mantenimiento → Semana 24; `DBMS_REDEFINITION` → Semana 25 y 71.
  - Latches, waits y locks internos de Oracle → Semana 33.
  - Índices → Semana 35; particionamiento → Semana 68; RAC → Semana 49; PgBouncer → Semana 50.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Define granularidad, modo, compatibilidad, duración y escalado de bloqueos. ¿Escalan PostgreSQL u Oracle los bloqueos de fila a tabla? ¿Por qué no lo necesitan?

2. Distingue los bloqueos de datos de los mecanismos ligeros (LWLocks, latches, mutex). ¿Qué indican las esperas en estos últimos?

3. Explica por qué los nombres de los modos de tabla de PostgreSQL son engañosos (`ROW EXCLUSIVE`). ¿Qué operaciones toman `ACCESS EXCLUSIVE` y por qué es el modo más peligroso?

4. Explica los cuatro modos de bloqueo de fila de PostgreSQL y por qué la separación entre `FOR KEY SHARE` y `FOR NO KEY UPDATE` reduce conflictos con claves foráneas. ¿Dónde se guardan los bloqueos de fila?

5. Explica los enqueues TX y TM de Oracle. ¿Por qué un `SELECT` nunca bloquea ni es bloqueado por el DML? ¿Por qué bloquear un millón de filas no consume memoria del gestor de bloqueos?

6. Explica el efecto en cadena de un `ALTER TABLE` en la cola de bloqueos de PostgreSQL. ¿Cómo se protege? ¿Cómo se comporta Oracle?

7. Compara la detección de deadlocks en ambos motores: momento, víctima, efecto y diagnóstico. ¿Qué ocurre en Oracle si la aplicación captura `ORA-00060` y continúa sin `ROLLBACK`?

8. Explica el efecto de una clave foránea sin índice en cada motor.

9. Explica la diferencia entre bloqueos de asesoramiento de sesión y de transacción. ¿Por qué con pools en modo transacción solo deben usarse los de transacción?

---

## Sección práctica

**Ejercicio 1. Anatomía de esperas.** Analiza:

a) Describe paso a paso qué ocurre cuando la transacción T2 intenta actualizar una fila que T1 (XID 1000) modificó y no confirmó, en PostgreSQL. ¿Cómo aparece en `pg_locks`?
b) Describe lo mismo en Oracle. ¿Qué evento de espera aparece y qué columnas de `V$SESSION` identifican la fila exacta?
c) ¿Qué ocurre con T2 cuando T1 confirma y cuando revierte?
d) Una transacción espera con `enq: TX - allocate ITL entry`. ¿Qué indica y cómo se corrige?

**Ejercicio 2. Deadlocks.** Analiza:

a) Describe la secuencia de un deadlock entre dos transferencias que actualizan las cuentas 1 y 2 en orden inverso.
b) Indica el error y el efecto sobre la víctima en cada motor.
c) Enumera cuatro causas habituales de deadlocks además del orden de acceso distinto.
d) Propón cuatro técnicas de prevención.
e) ¿Se pueden eliminar los deadlocks por completo? ¿Qué debe hacer la aplicación?

**Ejercicio 3. Incidente de bloqueos.** Cientos de sesiones de la aplicación están bloqueadas.

a) ¿Cómo encontrarías la raíz de la cadena en cada motor?
b) La raíz es una sesión `idle in transaction` de un usuario de informes. ¿Basta con cancelar su sentencia? ¿Por qué?
c) ¿Qué tienes en cuenta antes de terminar la sesión y qué diferencia hay entre ambos motores al revertir una transacción grande?
d) ¿Qué tiempos máximos configurarías para que no se repita, en cada motor?
e) ¿Qué registrarías después del incidente?

**Ejercicio 4. Cambios de esquema en producción.** Propón la alternativa más segura en cada caso:

a) `ALTER TABLE pedido ADD COLUMN ...` en una tabla muy consultada de PostgreSQL.
b) Crear un índice en una tabla de PostgreSQL con escritura continua. ¿Qué ocurre si falla?
c) `REINDEX` de un índice hinchado.
d) Añadir una clave foránea a una tabla grande sin bloquear largamente, en cada motor.
e) Cambiar el tipo de una columna.
f) Reconstruir un índice en Oracle sin bloquear el DML.
g) Recuperar espacio de una tabla hinchada sin `VACUUM FULL`.

**Ejercicio 5. Diseño frente a contención.** Analiza:

a) Un contador global de pedidos en una fila de una tabla se actualiza en cada inserción y serializa la aplicación. Propón tres técnicas del material.
b) Un proceso por lotes no debe ejecutarse dos veces a la vez. ¿Cómo lo garantizarías en cada motor?
c) Un `UPDATE` masivo sin `ORDER BY` provoca deadlocks con otro proceso. ¿Por qué y cómo se corrige?
d) Una consulta sin poda sobre una tabla con 500 particiones provoca `out of shared memory` con la sugerencia de aumentar `max_locks_per_transaction`. Explica la causa.
e) ¿Qué permiten las reservas sin bloqueo de Oracle 23ai?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Qué protege, qué acceso permite, qué coexiste, cuánto dura, convertir finos en gruesos. Ninguno escala: los bloqueos de fila se guardan en la tupla o el bloque, sin coste de memoria. |
| T2 | Bloqueos de datos hasta el final de la transacción con detección de deadlocks; los ligeros duran microsegundos y protegen estructuras internas. Sus esperas indican contención interna (cache, catálogo, registro). |
| T3 | `ROW EXCLUSIVE` es un bloqueo de tabla tomado por cualquier DML. `ACCESS EXCLUSIVE`: DROP, TRUNCATE, VACUUM FULL, CLUSTER, REINDEX, REFRESH MV y la mayoría de ALTER TABLE; entra en conflicto incluso con SELECT. |
| T4 | KEY SHARE (comprobación de FK), SHARE, NO KEY UPDATE (UPDATE sin columnas de clave), UPDATE. Insertar hijos no choca con actualizar columnas del padre que no son clave. Se guardan en la tupla (xmax o MultiXact), no en memoria compartida. |
| T5 | TX: uno por transacción, y quien espera una fila espera sobre el TX del dueño. TM: protege la tabla (RX para DML). SELECT no toma TM gracias a la lectura consistente. Bloqueo por ITL y byte de bloqueo en el bloque. |
| T6 | Cola FIFO: el `ACCESS EXCLUSIVE` en espera bloquea a los SELECT posteriores durante toda la consulta larga. `lock_timeout` corto con reintentos. Oracle falla con `ORA-00054` o espera según `DDL_LOCK_TIMEOUT`. |
| T7 | PG: tras `deadlock_timeout`, la víctima es quien detecta, aborta la transacción (`40P01`), en el log. Oracle: pronto, revierte solo la sentencia (`ORA-00060`), alert log y traza con el grafo. Sin ROLLBACK, conserva los bloqueos y la otra sesión sigue bloqueada. |
| T8 | Oracle: TM S sobre la tabla hija al borrar o actualizar la clave del padre: bloqueos y deadlocks. PG: exploración secuencial de la hija con bloqueos más largos. Indexar las FK. |
| T9 | Los de sesión sobreviven al COMMIT y hay que liberarlos; los de transacción se liberan al terminar. En modo transacción, el de sesión queda en la conexión del servidor que luego usa otro cliente. |
| P1 | a) T2 toma `tuple` y espera ShareLock sobre `transactionid 1000`; aparece como espera de transactionid. b) Pide el TX de T1 en modo 6: `enq: TX - row lock contention`; `ROW_WAIT_OBJ#/FILE#/BLOCK#/ROW#` y `BLOCKING_SESSION`. c) Si confirma: revalúa (PG) o reinicia (Oracle); si revierte: actualiza la versión original. d) Bloque sin hueco en la ITL: aumentar `INITRANS` o espacio libre. |
| P2 | a) T1 bloquea 1, T2 bloquea 2, T1 espera 2, T2 espera 1: ciclo. b) `40P01` aborta la transacción; `ORA-00060` revierte la sentencia. c) UPDATE masivo sin orden, FK sin índice, misma clave única, promoción de compartido a exclusivo, triggers sobre tablas compartidas, ITL, `REQUIRES_NEW`. d) Orden consistente, `FOR UPDATE … ORDER BY` por adelantado, transacciones cortas, indexar FK, lotes ordenados. e) No: reintentar como error recuperable. |
| P3 | a) `pg_blocking_pids` / `FINAL_BLOCKING_SESSION`: la sesión que bloquea sin esperar. b) No: cancelar no libera los bloqueos de la transacción; hay que terminarla. c) Identificar y contactar al responsable; PG revierte de inmediato, Oracle puede tardar con los bloqueos retenidos. d) `idle_in_transaction_session_timeout`, `lock_timeout`, `statement_timeout`, `transaction_timeout` / `IDLE_TIME`, `MAX_IDLE_BLOCKER_TIME`, `WAIT n`. e) Documentar la acción y la causa. |
| P4 | a) `SET lock_timeout` corto y reintentos. b) `CREATE INDEX CONCURRENTLY`; si falla deja un índice INVALID que hay que eliminar. c) `REINDEX CONCURRENTLY`. d) `NOT VALID` + `VALIDATE` / `ENABLE NOVALIDATE` + `VALIDATE`. e) Columna nueva, copia por lotes y renombrar; `DBMS_REDEFINITION`. f) `ONLINE`. g) `pg_repack`. |
| P5 | a) Secuencias, repartir el contador en N filas, agregación asíncrona (y actualizar al final de la transacción). b) `pg_try_advisory_lock` / `DBMS_LOCK.REQUEST` con timeout 0. c) Bloquea en el orden del plan: lotes ordenados u orden consistente. d) Sin poda bloquea todas las particiones y sus índices: agota fast-path y la tabla de bloqueos. e) Actualizaciones incrementales de columnas `RESERVABLE` sin bloquear la fila durante la transacción. |

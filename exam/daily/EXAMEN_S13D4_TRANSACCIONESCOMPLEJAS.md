# Examen diario — Semana 13, Día 4: Transacciones complejas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 13, Día 4: *Transacciones complejas*), `FUNDAMENTALS/S13D4_TRANSACCIONES_COMPLEJAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Anatomía de una transacción compleja; el hueco entre lectura y escritura y tres formas de cerrarlo (pesimista, escritura condicional, optimista).
  - Invariantes y dónde protegerlos ("lo que se puede declarar, se declara").
  - Unidad de trabajo y límites de la transacción; idempotencia y clave de idempotencia; trabajo oculto (disparadores, cascadas, claves foráneas, índices, CDC).
  - Dónde reside la lógica (aplicación, lotes, procedimiento, sentencias compuestas) y el coste de los viajes de red.
  - Savepoints y subtransacciones; desbordamiento de subtransacciones en PostgreSQL (64).
  - Transacciones distribuidas en Oracle (2PC, *commit point site*, transacciones dudosas, RECO, `ORA-01591`, `DISTRIBUTED_LOCK_TIMEOUT`).
  - `postgres_fdw` y `dblink`: falta de atomicidad entre bases.
  - Orden de las sentencias y tiempo de bloqueo; numeraciones sin huecos; tiempo de respuesta de una transacción compuesta; aislamiento.
  - Patrones seguros; pruebas bajo concurrencia; monitoreo; lista de comprobación de diseño.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Repaso general → Semana 13, Día 5.
  - Monitoreo en profundidad (vistas de sesiones, AWR) → Semanas 22 y 23.
  - Internals de MVCC, SLRU y XID wraparound → Semanas 27 a 30; undo y enqueues de Oracle → Semanas 31 a 33.
  - Benchmarking con `pgbench` y Swingbench → Semana 38.
  - PgBouncer → Semana 50; sistemas distribuidos, sagas y CDC → Semana 67.
  - No se pide escribir código completo.

---

## Sección teórica

1. ¿Dónde está el riesgo de concurrencia en una transacción con fases de lectura, decisión y escritura? Compara las tres estrategias para cerrar el hueco y su coste.

2. Explica el principio "lo que se puede declarar, se declara". Indica la mejor protección para unicidad, límites de valor, integridad referencial y reglas entre filas.

3. Enumera las reglas de diseño de los límites de una transacción y su motivo. ¿Por qué los efectos externos van después del `COMMIT`?

4. ¿Por qué una transacción compleja debe ser idempotente? Explica la técnica de la clave de idempotencia.

5. ¿Qué trabajo oculto puede desencadenar una sentencia simple dentro de una transacción? ¿Por qué hay que inventariarlo al analizar una transacción lenta?

6. Compara el coste de un savepoint en Oracle y en PostgreSQL. Explica el desbordamiento de subtransacciones en PostgreSQL y su síntoma.

7. Explica la confirmación en dos fases de Oracle con enlaces de base de datos: coordinador, *commit point site*, fases y transacciones dudosas. ¿Qué hace RECO?

8. Explica el comportamiento transaccional de `postgres_fdw` y de `dblink`. ¿Son atómicas las escrituras en varias bases en PostgreSQL? ¿Qué alternativas hay?

9. ¿Por qué las secuencias no sirven para numeraciones sin huecos? Explica la implementación habitual y su efecto en el rendimiento.

---

## Sección práctica

**Ejercicio 1. Reordenar una transacción.** Una transacción de facturación ejecuta, en este orden:
1. `UPDATE serie_factura SET ultimo = ultimo + 1` (contador de la serie)
2. Validar cliente y crédito (tres consultas lentas)
3. `INSERT` factura
4. `INSERT` 30 líneas, una por sentencia desde la aplicación
5. `UPDATE` existencias de cada producto
6. `COMMIT`

a) ¿Cuánto tiempo retiene el bloqueo del contador? ¿Qué limita?
b) Propón el nuevo orden y justifícalo.
c) ¿Cómo reducirías los viajes de red? Calcula la espera mínima de red con 1 ms de latencia y 35 sentencias.
d) ¿Qué conflicto puede haber entre "lo caliente al final" y el orden global para evitar deadlocks? ¿Qué prioriza el material?
e) ¿Cómo descontarías las existencias sin hueco de carrera?

**Ejercicio 2. Patrones seguros.** Reescribe cada patrón inseguro y justifícalo:

a) `SELECT existencias` y, si hay, `UPDATE ... SET existencias = :nuevo`.
b) `SELECT` y, si no existe, `INSERT`.
c) `SELECT estado` y, si es `PENDIENTE`, `UPDATE estado = 'APROBADO'`.
d) Comprobar si una plaza está libre en una franja y después insertar la reserva.
e) Un cliente pulsa dos veces "pagar".
f) Una transferencia bloquea las cuentas en el orden de la petición.

**Ejercicio 3. Diagnóstico en PostgreSQL.** Indica la causa probable y la acción:

a) Un proceso con un bucle de 10.000 iteraciones y `BEGIN ... EXCEPTION` en cada una provoca esperas `SubtransSLRU` en todo el sistema.
b) Una transacción que borra un cliente tarda minutos y bloquea muchas filas.
c) Una transacción escribe en una base local y en otra remota con `dblink`; tras un fallo, la remota tiene datos y la local no.
d) Una transacción `SERIALIZABLE` larga, que lee mucho, falla con frecuencia con SQLSTATE 40001.
e) ¿Qué vistas o señales usarías para vigilar transacciones largas, esperas de bloqueo, deadlocks y la proporción de reversiones?

**Ejercicio 4. Transacción distribuida en Oracle.** Una transacción actualiza una tabla local y otra remota mediante un enlace de base de datos. Durante el `COMMIT` cae la red.

a) Describe qué puede quedar en cada base.
b) Otras sesiones reciben `ORA-01591`. ¿Qué significa?
c) Describe la resolución automática y la manual (vistas y comandos).
d) ¿Qué indica `ORA-02049`?
e) ¿Qué inconvenientes tienen las transacciones distribuidas y qué alternativa recomendarías?

**Ejercicio 5. Revisión de diseño y pruebas.** Analiza:

a) Aplica la lista de comprobación del material a una transacción "reservar vuelo": cita seis preguntas clave y el riesgo de cada una.
b) ¿Por qué las carreras y los deadlocks no aparecen en pruebas con un solo usuario? Describe tres técnicas de prueba bajo concurrencia.
c) ¿Cómo verificarías los invariantes tras una prueba de carga?
d) ¿Cómo instrumentarías la transacción para medir su tiempo total en producción?
e) Descompón el tiempo de respuesta de una transacción compuesta y asocia a cada componente su diagnóstico.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | En el hueco entre leer y escribir. Pesimista: FOR UPDATE (esperas). Condicional: la condición va en el UPDATE (sin coste; comprobar filas). Optimista: versión o aislamiento con reintento (reintentos). |
| T2 | Las restricciones no tienen carreras y protegen aunque el código falle. UNIQUE/EXCLUDE; CHECK + escritura condicional; FK; SERIALIZABLE, materializar el conflicto o advisory locks. |
| T3 | Una unidad de negocio; la controla quien llama; sin esperas externas; validaciones antes; efectos externos después o con outbox. Así no se repiten en los reintentos ni ocurren si se revierte. |
| T4 | Los reintentos (serialización, deadlock, fallo en el COMMIT, doble clic) duplicarían la operación. UUID por operación con UNIQUE: el reintento detecta que ya existe. |
| T5 | Disparadores, cascadas, bloqueos y búsquedas por FK (sin índice), mantenimiento de índices, MV on commit, CDC. Suele ser la causa principal. |
| T6 | Oracle: una marca en el undo (ligero). PG: una subtransacción con XID propio si escribe. Más de 64 activas desbordan la caché y causan esperas SubtransSLRU en todas las sesiones. |
| T7 | Coordinador = donde se hace el COMMIT; el commit point site (mayor `COMMIT_POINT_STRENGTH`) no se prepara y decide; los demás se preparan y después confirman. Un fallo deja transacciones dudosas con bloqueos. RECO las resuelve al volver la red. |
| T8 | fdw: transacción remota en REPEATABLE READ, confirmada al confirmar la local, sin 2PC. dblink: conexiones independientes (autocommit). No son atómicas: outbox, colas, replicación lógica o 2PC manual. |
| T9 | No son transaccionales (los rollbacks y la caché dejan huecos). Una fila contador bloqueada con UPDATE … RETURNING serializa la serie: va lo más tarde posible. |
| P1 | a) Del paso 1 al 6: limita el rendimiento de toda la serie. b) Validaciones → inserts → existencias → contador → COMMIT. c) Inserción multifila, procedimiento o sentencia compuesta; ≥ 35 ms (+BEGIN/COMMIT). d) El orden consistente puede chocar con dejar lo caliente al final: prima evitar deadlocks. e) UPDATE condicional `existencias >= n` y comprobar las filas afectadas. |
| P2 | a) UPDATE condicional. b) ON CONFLICT / MERGE con UNIQUE. c) UPDATE … WHERE estado='PENDIENTE'. d) UNIQUE/EXCLUDE e insertar directamente. e) Clave de idempotencia. f) Orden por identificador. |
| P3 | a) Desbordamiento de subtransacciones: validar antes y quitar el bloque del bucle. b) Cascadas o FK sin índice: indexar y revisar el trabajo oculto. c) dblink no es atómico: outbox o diseño asíncrono. d) Conflictos de serialización: transacciones más cortas, reintento. e) `xact_start`, `wait_event_type='Lock'`/`log_lock_waits`, `pg_stat_database.deadlocks`, `xact_rollback/xact_commit`. |
| P4 | a) Preparada en una base y confirmada o no en el punto de confirmación: dudosa con bloqueos. b) Datos bloqueados por una transacción dudosa. c) RECO; `DBA_2PC_PENDING`/`NEIGHBORS`, `COMMIT/ROLLBACK FORCE` según la decisión del commit point site, `PURGE_LOST_DB_ENTRY`. d) Se superó `DISTRIBUTED_LOCK_TIMEOUT`. e) Lentas, frágiles, bloqueos dudosos: patrones asíncronos. |
| P5 | a) Invariantes declarados, viajes, orden de bloqueo, filas calientes, esperas externas, idempotencia, trabajo oculto, savepoints, otras bases, aislamiento, pruebas. b) Requieren intercalación: sesiones manuales, pgbench/JMeter, retardos con `pg_sleep`/`DBMS_SESSION.SLEEP`, isolation tester. c) Consultas de saldos negativos, duplicados y sumas. d) `application_name`; MODULE/ACTION. e) Sentencias (planes), red (ClientRead / SQL*Net), bloqueos (Lock / enq TX), COMMIT (WALSync / log file sync). |

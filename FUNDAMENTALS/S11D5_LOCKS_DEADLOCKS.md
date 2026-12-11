# Bloqueos (*locks*) y deadlocks

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** los bloqueos de fila explícitos (`SELECT ... FOR UPDATE`, `NOWAIT`, `SKIP LOCKED`) y la definición básica de deadlock se presentaron en [S4D5](S4D5_TRANSACCIONES_BASICAS.md), secciones 4.5 y 4.6. Aquí se estudia el sistema de bloqueos de cada motor en profundidad: los **niveles** de sincronización (bloqueos pesados, bloqueos ligeros, *latches* y *mutex*); en **PostgreSQL**, los ocho **modos de bloqueo de tabla** y su matriz de conflictos, los cuatro **modos de bloqueo de fila** guardados en las propias tuplas, el gestor de bloqueos y los bloqueos *fast-path*, las **colas de espera** y el efecto en cadena de un DDL que espera, los bloqueos de asesoramiento y la detección de deadlocks; en **Oracle**, los ***enqueues*** **TX** y **TM** y sus modos, el bloqueo de fila mediante la ITL, el problema de las **claves foráneas sin índice**, los bloqueos de DDL, la detección de deadlocks y el gráfico del archivo de traza, y novedades de 23ai. Después se cubren el **diagnóstico** (quién bloquea a quién, árboles de bloqueo, eventos de espera), la **prevención** de deadlocks, los **tiempos máximos de espera**, los cambios de esquema seguros en producción y la actuación ante bloqueos. MVCC y el aislamiento se estudiaron en [S11D3](S11D3_MVCC.md) y [S11D4](S11D4_AISLAMIENTO.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

MVCC elimina los conflictos entre lecturas y escrituras ([S11D3](S11D3_MVCC.md)), pero no todos los conflictos: dos transacciones que modifican **la misma fila**, un `ALTER TABLE` que necesita que nadie use la tabla, o una operación que no debe ejecutarse dos veces a la vez necesitan **bloqueos**. Los bloqueos son el mecanismo con el que la base de datos **ordena** el acceso concurrente a los recursos compartidos.

Los problemas de bloqueos son de los más visibles en producción:

- **Esperas en cadena:** una sesión que retiene un bloqueo (a menudo por una transacción abandonada) detiene a decenas o cientos de sesiones; el pool de conexiones se agota y la aplicación deja de responder.
- **Un cambio de esquema** inocente (añadir una columna) que, al esperar a una consulta larga, **bloquea todas las lecturas** de la tabla.
- **Deadlocks** intermitentes que hacen fallar transacciones bajo carga.
- **Contención** en filas "calientes" (contadores, saldos de una cuenta muy usada, la última página de un índice).

El DBA debe saber **qué bloqueos toma cada operación**, **diagnosticar** rápidamente quién bloquea a quién, **actuar** (y saber cuándo terminar una sesión) y, sobre todo, **prevenir**: diseñar transacciones, índices y cambios de esquema que minimicen la contención.

---

## 2. Fundamentos y conceptos

### 2.1. Conceptos generales

| Concepto | Descripción |
| --- | --- |
| **Granularidad** | Qué protege el bloqueo: base de datos, tabla, página, fila, clave, recurso lógico |
| **Modo** | Tipo de acceso que permite y excluye (compartido, exclusivo y modos intermedios) |
| **Compatibilidad** | Qué modos pueden coexistir sobre el mismo recurso; si son incompatibles, el segundo **espera** |
| **Duración** | Normalmente hasta el final de la transacción (bloqueos de transacción); algunos, hasta el final de la sentencia o de la sesión |
| **Cola de espera** | Orden en que se conceden los bloqueos a las sesiones que esperan |
| **Escalado de bloqueos** | Convertir muchos bloqueos finos (filas) en uno grueso (tabla) para ahorrar memoria. **Ni PostgreSQL ni Oracle escalan** los bloqueos de fila a tabla (a diferencia de otros motores, como SQL Server) |
| **Deadlock** | Ciclo de esperas: cada transacción espera un recurso que retiene otra del ciclo; ninguna puede avanzar sin intervención |

### 2.2. Niveles de sincronización

Además de los bloqueos que protegen los **datos** durante una transacción, los motores usan mecanismos ligeros para proteger sus **estructuras internas** en memoria durante microsegundos:

| Nivel | PostgreSQL | Oracle | Duración | Detección de deadlocks |
| --- | --- | --- | --- | --- |
| Bloqueos de datos (transaccionales) | **Bloqueos pesados** (*heavyweight locks*): tablas, transacciones, objetos, bloqueos de asesoramiento | ***Enqueues***: TX, TM, UL y muchos internos | Hasta el final de la transacción (en general) | **Sí** |
| Bloqueos de fila | En la **tupla** (`xmax` + bits), con espera sobre el bloqueo de la transacción | En el **bloque** (byte de bloqueo + ITL), con espera sobre el *enqueue* TX | Hasta el final de la transacción | Sí (a través de la espera de transacción) |
| Protección de estructuras internas | **LWLocks** (*lightweight locks*) y *spinlocks* | ***Latches*** y ***mutex*** | Microsegundos | No (se evitan por diseño) |

Las esperas por los mecanismos ligeros (`LWLock` en PostgreSQL; `latch: ...`, `cursor: pin S`, `library cache: mutex X` en Oracle) indican **contención interna** (caché, catálogo, registro de transacciones), no conflictos entre transacciones sobre los mismos datos. Este documento se centra en los bloqueos de datos.

### 2.3. PostgreSQL: modos de bloqueo de tabla

| Modo | Lo toman habitualmente | Entra en conflicto con |
| --- | --- | --- |
| `ACCESS SHARE` | `SELECT` | `ACCESS EXCLUSIVE` |
| `ROW SHARE` | `SELECT ... FOR UPDATE/SHARE` | `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `ROW EXCLUSIVE` | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE UPDATE EXCLUSIVE` | `VACUUM` (no `FULL`), `ANALYZE`, `CREATE INDEX CONCURRENTLY`, `ALTER TABLE ... VALIDATE CONSTRAINT`, algunos `ALTER TABLE ... SET` | `SHARE UPDATE EXCLUSIVE` y superiores |
| `SHARE` | `CREATE INDEX` (sin `CONCURRENTLY`) | `ROW EXCLUSIVE` y superiores (bloquea las escrituras, no las lecturas) |
| `SHARE ROW EXCLUSIVE` | `CREATE TRIGGER`, algunas formas de `ALTER TABLE` (por ejemplo, añadir una clave foránea, en ambas tablas) | `ROW EXCLUSIVE` y superiores, y `SHARE` |
| `EXCLUSIVE` | `REFRESH MATERIALIZED VIEW CONCURRENTLY` | Todos salvo `ACCESS SHARE` |
| **`ACCESS EXCLUSIVE`** | `DROP TABLE`, `TRUNCATE`, `VACUUM FULL`, `CLUSTER`, `REINDEX` (sin `CONCURRENTLY`), `REFRESH MATERIALIZED VIEW`, **la mayoría de `ALTER TABLE`**, `LOCK TABLE` sin modo | **Todos**, incluido `ACCESS SHARE` (bloquea incluso los `SELECT`) |

Los nombres son históricos y engañosos: `ROW EXCLUSIVE` es un bloqueo **de tabla** (lo toma cualquier DML) y no bloquea filas. Todos estos bloqueos se mantienen **hasta el final de la transacción**.

### 2.4. PostgreSQL: modos de bloqueo de fila

| Modo | Lo toman | Bloquea a |
| --- | --- | --- |
| `FOR KEY SHARE` | Comprobación de **claves foráneas** en la tabla referenciada (al insertar o actualizar la tabla hija) | `FOR UPDATE` (`DELETE`, `UPDATE` de la clave) |
| `FOR SHARE` | `SELECT ... FOR SHARE` | `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `FOR NO KEY UPDATE` | `UPDATE` que **no** modifica columnas de clave única usadas por claves foráneas; `SELECT ... FOR NO KEY UPDATE` | `FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `FOR UPDATE` | `DELETE`, `UPDATE` de columnas de clave; `SELECT ... FOR UPDATE` | Todos |

La separación entre `FOR KEY SHARE` y `FOR NO KEY UPDATE` (desde 9.3) permite que insertar filas hijas (que bloquean al padre en `FOR KEY SHARE`) no entre en conflicto con actualizaciones del padre que no tocan su clave.

**Dónde se guardan:** los bloqueos de fila **no** ocupan memoria compartida: se registran en la propia tupla (el XID en `xmax` con bits que indican el modo; si varias transacciones comparten el bloqueo, un **MultiXact** en `pg_multixact`). Por eso no hay límite al número de filas bloqueadas, pero **bloquear filas escribe** en las páginas (y genera WAL). Cuando una transacción quiere una fila bloqueada, espera sobre el **bloqueo del identificador de transacción** (`transactionid`) de quien la retiene, y luego toma un bloqueo de tipo `tuple` para mantener su turno.

### 2.5. Oracle: *enqueues* TX y TM

| *Enqueue* | Protege | Modos relevantes |
| --- | --- | --- |
| **TX** (transacción) | Cada transacción activa tiene un TX en modo exclusivo (6). Quien necesita una fila bloqueada por esa transacción **espera sobre su TX** | 6 al esperar una fila; 4 en esperas por falta de entradas en la ITL, por conflictos de clave única pendientes o por transacciones distribuidas |
| **TM** (DML de tabla) | La tabla frente a cambios de estructura mientras hay DML | 2 = *row share* (RS), **3 = *row exclusive* (RX), el que toma el DML**, 4 = *share* (S), 5 = *share row exclusive* (SRX), 6 = *exclusive* (X) |
| UL | Bloqueos de usuario (`DBMS_LOCK`) | Según la petición |
| Otros | HW (marca de agua alta), SQ (secuencias), CF (controlfile), TX/TM internos, etc. | — |

| Modo TM | Lo toman | Incompatible con |
| --- | --- | --- |
| RS (2) | `LOCK TABLE ... IN ROW SHARE MODE` | X |
| **RX (3)** | `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `SELECT ... FOR UPDATE` | S, SRX, X |
| S (4) | `LOCK TABLE ... IN SHARE MODE`; ciertas operaciones sobre la tabla hija con **claves foráneas sin índice** | RX, SRX, X |
| SRX (5) | `LOCK TABLE ... IN SHARE ROW EXCLUSIVE MODE` | RX, S, SRX, X |
| X (6) | DDL que modifica la tabla, `LOCK TABLE ... IN EXCLUSIVE MODE` | Todos |

**Los `SELECT` no toman ningún bloqueo TM** en Oracle: una consulta nunca bloquea ni es bloqueada por DML o (en general) DDL, gracias a la lectura consistente.

### 2.6. Oracle: bloqueo de fila en el bloque

Cuando una transacción modifica o bloquea una fila, Oracle:

1. Obtiene (o reutiliza) una entrada en la **ITL** del bloque para su transacción.
2. Marca el **byte de bloqueo** de la fila con el número de esa entrada.

No hay ninguna estructura en memoria por fila bloqueada: bloquear un millón de filas no consume memoria del gestor de bloqueos. Otra transacción que encuentra la fila bloqueada consulta la ITL, comprueba que la transacción sigue activa y **espera sobre su *enqueue* TX** (evento **`enq: TX - row lock contention`**).

Si el bloque no tiene espacio para una nueva entrada en la ITL (bloques muy llenos, con muchas transacciones concurrentes sobre filas distintas del mismo bloque), la transacción espera con **`enq: TX - allocate ITL entry`**; se previene con `INITRANS` mayor o `PCTFREE` mayor en esos segmentos.

### 2.7. Bloqueos de asesoramiento y de usuario

Bloqueos sobre **recursos lógicos** definidos por la aplicación, que la base gestiona pero no asocia a ningún dato:

| PostgreSQL | Oracle |
| --- | --- |
| `pg_advisory_lock(clave)` / `pg_advisory_unlock(clave)`: nivel de **sesión** (sobreviven al `COMMIT`; hay que liberarlos) | `DBMS_LOCK.ALLOCATE_UNIQUE` + `DBMS_LOCK.REQUEST` / `RELEASE`, con opción `release_on_commit` |
| `pg_advisory_xact_lock(clave)`: nivel de **transacción** (se liberan al terminar) | Igual con `release_on_commit => TRUE` |
| `pg_try_advisory_lock(...)`: sin esperar | `REQUEST` con `timeout => 0` |

Usos: evitar que un proceso por lotes se ejecute dos veces a la vez, serializar operaciones sobre un recurso de negocio (materializar el conflicto; [S11D4](S11D4_AISLAMIENTO.md), sección 5.1). Con pools en modo transacción, solo los de **nivel de transacción** son seguros ([S11D1](S11D1_TRANSACCIONES.md), sección 3.4).

---

## 3. Arquitectura y componentes

### 3.1. Gestor de bloqueos de PostgreSQL

| Elemento | Descripción |
| --- | --- |
| Tabla de bloqueos compartida | Tabla *hash* en memoria compartida con los bloqueos pesados de todas las sesiones; su tamaño se dimensiona con **`max_locks_per_transaction`** (64 por defecto) × (`max_connections` + `max_prepared_transactions`): es un límite **medio** por transacción, no estricto por transacción |
| **Bloqueos *fast-path*** | Los bloqueos débiles (`ACCESS SHARE`, `ROW SHARE`, `ROW EXCLUSIVE`) sobre relaciones sin bloqueos fuertes se registran en una pequeña zona privada de cada proceso, sin pasar por la tabla compartida, lo que evita contención. Históricamente eran 16 por proceso; PostgreSQL 18 los hace escalables según `max_locks_per_transaction`. Consultas que tocan muchas particiones o índices agotan los *fast-path* y pasan a la tabla compartida (espera `LWLock:LockManager`) |
| `pg_locks` | Vista de todos los bloqueos pesados: concedidos (`granted = true`) y en espera |
| Detección de deadlocks | Al esperar más de **`deadlock_timeout`** (1 s por defecto), el proceso examina el grafo de esperas |
| `log_lock_waits` | Registra las esperas de bloqueo que superan `deadlock_timeout` (en PostgreSQL 18 pasa a estar activado por defecto; en versiones anteriores, desactivado) |

Si la tabla de bloqueos se agota (transacciones que tocan miles de tablas o particiones), aparece `out of shared memory` con la sugerencia `You might need to increase max_locks_per_transaction`.

### 3.2. Colas de espera y el efecto en cadena del DDL

En PostgreSQL, los bloqueos de una relación se conceden en **orden de llegada**: una petición nueva **no adelanta** a una petición incompatible que ya está esperando, aunque sea compatible con los bloqueos concedidos. Esto produce un efecto en cadena muy frecuente:

```text
 10:00:00  Sesión A: SELECT largo sobre pedido           → ACCESS SHARE concedido (dura 10 min)
 10:00:05  Sesión B: ALTER TABLE pedido ADD COLUMN ...    → pide ACCESS EXCLUSIVE: ESPERA a A
 10:00:06  Sesiones C, D, E...: SELECT sobre pedido       → piden ACCESS SHARE: compatible con A,
                                                            pero ESPERAN detrás de B en la cola
 Resultado: la tabla queda inaccesible para todos durante los 10 minutos de la consulta de A
```

Un `ALTER TABLE` que por sí mismo tardaría milisegundos deja la tabla **totalmente bloqueada** mientras espera. La protección es **`lock_timeout`**: el DDL desiste si no obtiene el bloqueo en poco tiempo (por ejemplo, 2–5 s), liberando la cola, y se reintenta más tarde (sección 6.6).

En Oracle, el DDL que no obtiene inmediatamente su bloqueo falla con **`ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired`**, salvo que se configure **`DDL_LOCK_TIMEOUT`** (segundos de espera). Como los `SELECT` no toman bloqueos TM, una consulta larga no impide el DDL; lo impide una transacción con **DML pendiente** sobre la tabla.

### 3.3. Detección de deadlocks

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Momento | Tras esperar `deadlock_timeout` (1 s) | En cuanto se detecta (unos segundos como mucho en una instancia; más en RAC, donde la detección es global) |
| Víctima | La transacción que **ejecuta la comprobación** y encuentra el ciclo | La sesión que **detecta** el ciclo |
| Efecto sobre la víctima | Error **`40P01 deadlock detected`**: se **aborta la transacción** entera | **`ORA-00060: deadlock detected while waiting for resource`**: se **revierte solo la sentencia**; la transacción sigue activa con sus bloqueos y **la aplicación debe revertir** (si no, el otro participante sigue esperando) |
| Información | Registro del servidor con los procesos, los bloqueos y las sentencias implicadas | Mensaje en el `alert.log` y un **archivo de traza** con el **gráfico de deadlock** (*deadlock graph*) |

El matiz de Oracle es importante: si la aplicación captura `ORA-00060` y continúa sin `ROLLBACK`, retiene los bloqueos y la otra sesión del ciclo **sigue bloqueada**.

### 3.4. Claves foráneas sin índice

| Motor | Efecto de no indexar la columna de una clave foránea en la tabla hija |
| --- | --- |
| **Oracle** | Al hacer `DELETE` o `UPDATE` de la clave en la tabla **padre** (o `MERGE` que lo haga), Oracle necesita un bloqueo TM en modo **S (4)** sobre la tabla **hija** (de forma breve en versiones actuales, pero incompatible con cualquier DML en curso sobre la hija). Resultado: el borrado del padre **espera** a cualquier transacción con DML en la hija, y bloquea nuevo DML en la hija mientras espera; es una fuente clásica de **bloqueos en cadena y deadlocks**. Además, cada borrado del padre explora la tabla hija completa |
| **PostgreSQL** | No hay bloqueo de tabla adicional, pero cada `DELETE`/`UPDATE` de la clave del padre ejecuta la comprobación con una **exploración secuencial** de la tabla hija, manteniendo bloqueos de fila más tiempo y con un coste enorme en tablas grandes |

En ambos motores, la recomendación es **indexar las columnas de las claves foráneas** salvo que la tabla padre nunca se borre ni cambie sus claves.

### 3.5. Novedades de Oracle 23ai relacionadas con bloqueos

| Funcionalidad | Descripción |
| --- | --- |
| **Reservas sin bloqueo** (*lock-free reservations*) | Columnas numéricas declaradas `RESERVABLE` (por ejemplo, existencias o saldos) admiten actualizaciones incrementales (`SET existencias = existencias - 1`) de muchas transacciones concurrentes **sin bloquear la fila**: se registran como reservas y se aplican al confirmar, comprobando las restricciones. Reduce la contención en filas calientes |
| **Transacciones con prioridad** | Las transacciones pueden tener prioridad (`TXN_PRIORITY` baja, media, alta); una transacción de alta prioridad bloqueada durante más de un tiempo configurado por una de menor prioridad puede provocar que esta se **revierta automáticamente** (`PRIORITY_TXNS_HIGH_WAIT_TARGET`, `PRIORITY_TXNS_MODE`) |

Conviene confirmar los detalles de licencia, sintaxis y parámetros en la documentación de la versión concreta antes de usarlas.

---

## 4. Funcionamiento interno

### 4.1. Espera por una fila en PostgreSQL

1. La transacción T1 (XID 1000) actualiza la fila; la tupla queda con `xmax = 1000`. T1 tiene un bloqueo exclusivo sobre su propio `transactionid 1000`.
2. T2 intenta actualizar la misma fila; ve `xmax = 1000` en curso.
3. T2 toma un bloqueo de tipo **`tuple`** sobre la fila (para guardar su turno frente a otras que lleguen después) y pide un bloqueo **compartido sobre `transactionid 1000`**, que es incompatible con el de T1: **espera** (`wait_event_type = 'Lock'`, `wait_event = 'transactionid'`).
4. Cuando T1 termina, T2 se despierta: si T1 confirmó, en lectura confirmada sigue la versión nueva y revalúa ([S11D3](S11D3_MVCC.md), sección 4.4); si T1 revirtió, actualiza la versión original.

Por eso, en `pg_locks`, una espera por fila aparece como una espera de **`transactionid`** (y, a veces, de `tuple`), no como un bloqueo sobre la fila.

### 4.2. Espera por una fila en Oracle

1. T1 actualiza la fila: entrada en la ITL del bloque, byte de bloqueo en la fila, *enqueue* TX exclusivo sobre su transacción, TM en modo RX sobre la tabla.
2. T2 intenta actualizar la fila: también toma TM RX (compatible), lee la ITL, ve la transacción de T1 activa y pide el **TX de T1 en modo 6**: espera con `enq: TX - row lock contention`.
3. `V$SESSION` de T2 muestra `BLOCKING_SESSION` (la sesión de T1), `ROW_WAIT_OBJ#`, `ROW_WAIT_FILE#`, `ROW_WAIT_BLOCK#` y `ROW_WAIT_ROW#` (la fila exacta).
4. Al terminar T1, T2 continúa (con el reinicio de sentencia si procede).

### 4.3. Anatomía de un deadlock

El caso más común: dos transacciones que bloquean las **mismas filas en orden distinto**.

```text
 T1: UPDATE cuenta SET saldo = saldo - 100 WHERE id = 1;   -- bloquea la fila 1
                                  T2: UPDATE cuenta SET saldo = saldo - 50 WHERE id = 2;   -- bloquea la fila 2
 T1: UPDATE cuenta SET saldo = saldo + 100 WHERE id = 2;   -- espera a T2
                                  T2: UPDATE cuenta SET saldo = saldo + 50 WHERE id = 1;   -- espera a T1 → ciclo
```

Otras causas habituales:

| Causa | Mecanismo |
| --- | --- |
| Orden de acceso distinto en distintas rutas del código | El caso anterior con tablas o filas distintas |
| `UPDATE` masivos sin `ORDER BY` | Cada sentencia bloquea las filas en el orden en que las encuentra (que depende del plan) |
| **Claves foráneas sin índice** (Oracle) | Bloqueos TM S sobre la tabla hija combinados con DML |
| Inserciones concurrentes con la **misma clave única** | La segunda espera a la primera (no sabe si confirmará); combinadas con otros bloqueos, forman ciclos |
| Bloqueos de lectura que se convierten en escritura | Dos transacciones con `FOR SHARE` sobre la misma fila que luego intentan actualizarla |
| Disparadores que actualizan tablas compartidas (resúmenes, contadores) | Orden de bloqueo oculto e impredecible |
| Falta de entradas en la ITL (Oracle) | Esperas por TX en modo 4 que participan en ciclos |
| Transacciones anidadas de la aplicación (propagación `REQUIRES_NEW`) | La transacción interna espera a la externa de la misma petición (un "autodeadlock" que la base solo detecta si ambas son transacciones de base de datos) |

### 4.4. Bloqueos y particiones

Las operaciones sobre tablas particionadas toman bloqueos sobre la tabla **y** sobre cada partición (y sus índices) que tocan. En PostgreSQL:

- Una consulta sin **poda de particiones** bloquea todas las particiones: con cientos de particiones, consume muchos bloqueos (agotando los *fast-path*) y aumenta la contención en el gestor de bloqueos.
- `ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` (14+) y `ATTACH PARTITION` (con `SHARE UPDATE EXCLUSIVE` sobre la tabla padre, desde 12) permiten gestionar particiones con bloqueos más débiles.

En Oracle, las operaciones de mantenimiento de particiones admiten variantes `ONLINE` en versiones recientes (`MOVE PARTITION ... ONLINE`, `SPLIT PARTITION ... ONLINE` en 19c para ciertos casos, `DROP PARTITION ... UPDATE INDEXES`).

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico: quién bloquea a quién

| Necesidad | PostgreSQL | Oracle |
| --- | --- | --- |
| Sesiones esperando bloqueos | `pg_stat_activity` con `wait_event_type = 'Lock'` | `V$SESSION` con `BLOCKING_SESSION IS NOT NULL` o eventos `enq: ...` |
| Quién bloquea a cada sesión | **`pg_blocking_pids(pid)`** | `V$SESSION.BLOCKING_SESSION`, **`FINAL_BLOCKING_SESSION`** (la raíz de la cadena) |
| Detalle de los bloqueos | `pg_locks` | `V$LOCK`, `V$LOCKED_OBJECT`, `DBA_DML_LOCKS`, `DBA_BLOCKERS`, `DBA_WAITERS` |
| Fila exacta | No directamente (se deduce del bloqueo `tuple` o de la sentencia) | `ROW_WAIT_OBJ#`, `ROW_WAIT_FILE#`, `ROW_WAIT_BLOCK#`, `ROW_WAIT_ROW#` → `DBMS_ROWID.ROWID_CREATE` |
| Historial | `log_lock_waits`, registro de deadlocks | ASH (`V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_ACTIVE_SESS_HISTORY`; requiere Diagnostics Pack), `alert.log` y trazas de deadlock |
| Estadísticas acumuladas | `pg_stat_database.deadlocks` | `V$SYSSTAT 'enqueue deadlocks'`, `V$ENQUEUE_STAT` |

Lo más importante en un incidente es encontrar la **raíz** de la cadena: la sesión que bloquea y **no** está esperando a nadie. Con frecuencia es una sesión **inactiva con una transacción abierta** (`idle in transaction` en PostgreSQL; `STATUS = 'INACTIVE'` con transacción en `V$TRANSACTION` en Oracle): una aplicación que olvidó confirmar, una herramienta gráfica con autocommit desactivado o una conexión de un usuario que se fue a comer.

### 5.2. Actuar sobre el bloqueo

| Acción | PostgreSQL | Oracle |
| --- | --- | --- |
| Cancelar la sentencia en curso | `pg_cancel_backend(pid)` | `ALTER SYSTEM CANCEL SQL 'sid, serial#'` (18c+) |
| Terminar la sesión (revierte su transacción) | `pg_terminate_backend(pid)` | `ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE`; `ALTER SYSTEM DISCONNECT SESSION ... IMMEDIATE`; en RAC, `'sid,serial#,@inst_id'` |

Consideraciones antes de terminar una sesión:

- **Identificar** qué es (aplicación, usuario, proceso por lotes) y, si es posible, contactar con su responsable.
- Cancelar la sentencia **no libera** los bloqueos de la transacción: si la sesión está `idle in transaction`, hay que **terminarla**.
- Terminar una sesión **revierte** su transacción: en PostgreSQL es inmediato; en Oracle, la reversión de una transacción grande puede durar mucho y los bloqueos se mantienen hasta que termina (`V$TRANSACTION.USED_UREC` decreciente, `V$FAST_START_TRANSACTIONS` para la recuperación de transacciones de procesos muertos).
- Documentar la acción y la causa para corregirla (tiempos máximos, corrección de la aplicación).

### 5.3. Tiempos máximos de espera

| Parámetro | PostgreSQL | Oracle |
| --- | --- | --- |
| Tiempo máximo de espera de un bloqueo | **`lock_timeout`** (por sesión, rol o transacción con `SET LOCAL`) | `SELECT ... FOR UPDATE WAIT n` / `NOWAIT`; `DDL_LOCK_TIMEOUT` para DDL; las esperas de DML no tienen límite general |
| Tiempo máximo de una sentencia | `statement_timeout` | Resource Manager (`MAX_EST_EXEC_TIME`, `SWITCH_TIME` con acción `CANCEL_SQL`) |
| Transacciones inactivas | `idle_in_transaction_session_timeout` | Perfiles (`IDLE_TIME`), Resource Manager (`MAX_IDLE_BLOCKER_TIME`: termina las sesiones inactivas **que bloquean** a otras) |
| Tiempo máximo de una transacción | `transaction_timeout` (17+) | — |

Los tiempos máximos convierten **esperas indefinidas** en **errores controlados** que la aplicación puede gestionar (reintentar, informar), y evitan que una sola sesión detenga el sistema.

### 5.4. Prevención de deadlocks

| Técnica | Detalle |
| --- | --- |
| **Orden de bloqueo consistente** | Todas las transacciones bloquean los recursos en el mismo orden (por ejemplo, por identificador ascendente): con un orden total, no puede haber ciclos |
| Bloquear por adelantado | `SELECT ... FOR UPDATE ... ORDER BY id` de todas las filas que se van a modificar al inicio de la transacción |
| Transacciones **cortas** | Menos tiempo con bloqueos retenidos, menos probabilidad de solapamiento |
| **Indexar las claves foráneas** | Elimina los bloqueos de tabla de Oracle y las exploraciones largas de PostgreSQL |
| `UPDATE`/`DELETE` masivos por lotes ordenados | Bloquear un subconjunto en orden en cada lote |
| Evitar la promoción de bloqueos compartidos a exclusivos | Usar directamente `FOR UPDATE` (o `FOR NO KEY UPDATE`) si se va a modificar |
| Revisar los disparadores que actualizan tablas compartidas | Mover los agregados a procesos asíncronos o diseños sin filas calientes |
| **Reintentar** la transacción tras un deadlock | Los deadlocks pueden reducirse, no eliminarse del todo: la aplicación debe tratarlos como un error recuperable ([S11D4](S11D4_AISLAMIENTO.md), sección 5.2) |

### 5.5. Filas calientes

Una **fila caliente** es una fila que muchas transacciones modifican (el contador de pedidos, el saldo de la cuenta de la empresa, la fila de existencias de un producto en promoción). Todas las actualizaciones se **serializan** sobre su bloqueo, y el rendimiento queda limitado por `1 / duración de la transacción`:

| Técnica | Funcionamiento |
| --- | --- |
| Transacciones lo más cortas posible | Actualizar la fila caliente **al final** de la transacción, justo antes del `COMMIT` |
| **Secuencias** en lugar de contadores en tablas | Las secuencias no son transaccionales y no bloquean |
| **Repartir** la fila en varias (contadores por segmentos) | N filas con una parte del total; se suman al leer |
| Agregación asíncrona | Insertar movimientos y calcular el total periódicamente |
| Reservas sin bloqueo (Oracle 23ai) | Columnas `RESERVABLE` (sección 3.5) |

### 5.6. Cambios de esquema seguros en producción

| Operación | Riesgo | Alternativa más segura |
| --- | --- | --- |
| Cualquier `ALTER TABLE` en PostgreSQL | Cola de `ACCESS EXCLUSIVE` que bloquea las lecturas | `SET lock_timeout` corto + reintentos |
| `CREATE INDEX` (PostgreSQL) | `SHARE`: bloquea las escrituras durante toda la creación | **`CREATE INDEX CONCURRENTLY`** (más lento, sin bloquear escrituras; si falla deja un índice `INVALID` que hay que eliminar) |
| `REINDEX` (PostgreSQL) | `ACCESS EXCLUSIVE` | `REINDEX ... CONCURRENTLY` (12+) |
| Añadir columna con valor por defecto | Antes reescribía la tabla | En PostgreSQL 11+ es instantáneo con valores por defecto no volátiles; en Oracle 11g+/12c+, también con metadatos |
| Añadir restricciones (`CHECK`, FK) | Validación con bloqueo prolongado | `NOT VALID` + `VALIDATE CONSTRAINT` (PostgreSQL); `ENABLE NOVALIDATE` + `VALIDATE` (Oracle) ([S11D2](S11D2_ACID.md), sección 6.4) |
| Cambiar el tipo de una columna | Reescritura de la tabla con bloqueo exclusivo | Columna nueva + copia por lotes + cambio de nombre; `DBMS_REDEFINITION` en Oracle |
| `CREATE INDEX` / `ALTER INDEX REBUILD` (Oracle) | Bloqueo de DML durante la operación | Cláusula **`ONLINE`** |
| `VACUUM FULL` | `ACCESS EXCLUSIVE` durante toda la reescritura | `pg_repack` |

---

## 6. Ejemplos ilustrativos

### 6.1. Árbol de bloqueos en PostgreSQL

```sql
SELECT a.pid,
       pg_blocking_pids(a.pid)               AS bloqueado_por,
       a.usename, a.application_name, a.state,
       a.wait_event_type, a.wait_event,
       now() - a.xact_start                  AS duracion_tx,
       now() - a.state_change                AS en_este_estado,
       left(a.query, 80)                     AS consulta
FROM   pg_stat_activity a
WHERE  a.pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity)   -- bloqueadores
   OR  cardinality(pg_blocking_pids(a.pid)) > 0                                -- bloqueados
ORDER  BY a.xact_start;
```

```text
  pid  | bloqueado_por | state               | wait_event    | duracion_tx | consulta
 ------+---------------+---------------------+---------------+-------------+-----------------------------------
 18211 | {}            | idle in transaction |               | 00:47:12    | UPDATE pedido SET estado = 'ENV...
 18302 | {18211}       | active              | transactionid | 00:03:40    | UPDATE pedido SET estado = 'FAC...
 18355 | {18302}       | active              | tuple         | 00:03:10    | UPDATE pedido SET estado = 'FAC...
 18390 | {18211}       | active              | relation      | 00:02:05    | ALTER TABLE pedido ADD COLUMN ...
 18401 | {18390}       | active              | relation      | 00:01:58    | SELECT * FROM pedido WHERE ...
```

Resultado ilustrativo: la raíz es el proceso 18211, una transacción abandonada hace 47 minutos; el `ALTER TABLE` en espera bloquea además las lecturas (18401). La acción es terminar 18211 (`pg_terminate_backend(18211)`) tras identificar su origen, y cancelar el `ALTER TABLE` si no puede esperar.

### 6.2. Bloqueos concedidos y en espera sobre una tabla

```sql
SELECT l.pid, l.locktype, l.mode, l.granted, l.relation::regclass AS relacion,
       l.transactionid, a.state, left(a.query, 60) AS consulta
FROM   pg_locks l
JOIN   pg_stat_activity a USING (pid)
WHERE  l.relation = 'pedido'::regclass
   OR  l.locktype = 'transactionid'
ORDER  BY l.granted DESC, l.pid;
```

Las filas con `granted = false` son las peticiones en espera; su modo, comparado con la matriz de conflictos, explica la espera.

### 6.3. Cadena de bloqueos en Oracle

```sql
SELECT s.sid, s.serial#, s.username, s.program, s.status,
       s.event, s.seconds_in_wait,
       s.blocking_session, s.final_blocking_session,
       s.sql_id, o.object_name,
       DBMS_ROWID.ROWID_CREATE(1, s.row_wait_obj#, s.row_wait_file#,
                               s.row_wait_block#, s.row_wait_row#) AS fila_esperada
FROM   v$session s
LEFT   JOIN dba_objects o ON o.object_id = s.row_wait_obj#
WHERE  s.blocking_session IS NOT NULL
   OR  s.sid IN (SELECT final_blocking_session FROM v$session WHERE final_blocking_session IS NOT NULL)
ORDER  BY s.final_blocking_session NULLS FIRST, s.seconds_in_wait DESC;
```

```sql
-- ¿El bloqueador raíz tiene una transacción abierta y cuánto ha modificado?
SELECT s.sid, s.status, s.last_call_et AS seg_inactiva, t.start_time, t.used_urec
FROM   v$session s JOIN v$transaction t ON t.addr = s.taddr
WHERE  s.sid = :sid_raiz;
```

`FINAL_BLOCKING_SESSION` identifica la raíz directamente. Si está `INACTIVE` con una transacción abierta desde hace tiempo y `LAST_CALL_ET` alto, es una transacción abandonada; `USED_UREC` indica cuánto tardaría en revertirse si se termina la sesión.

### 6.4. Deadlock: registro y corrección

```text
-- Registro de PostgreSQL
ERROR:  deadlock detected
DETAIL:  Process 20511 waits for ShareLock on transaction 734600120; blocked by process 20514.
         Process 20514 waits for ShareLock on transaction 734600118; blocked by process 20511.
         Process 20511: UPDATE cuenta SET saldo = saldo + 100 WHERE id = 2
         Process 20514: UPDATE cuenta SET saldo = saldo + 50 WHERE id = 1
HINT:  See server log for query details.
```

```text
-- Traza de Oracle (extracto ilustrativo del gráfico de deadlock)
Deadlock graph:
                                          ------------Blocker(s)-----------  ------------Waiter(s)------------
Resource Name                             process session holds waits serial  process session holds waits serial
TX-0009001A-00012F3C-00000000-00000000         45     212     X        4410       48     387           X  52211
TX-000A0007-0000B201-00000000-00000000         48     387     X       52211       45     212           X   4410
```

Ambos muestran el patrón de dos transacciones esperándose mutuamente sobre bloqueos de fila (`ShareLock on transaction` en PostgreSQL; dos TX en modo X en Oracle). La corrección más robusta es bloquear las filas en un **orden consistente**:

```sql
-- Transferencia: bloquear ambas cuentas en orden ascendente de id antes de modificarlas
BEGIN;
SELECT id FROM cuenta WHERE id IN (:origen, :destino) ORDER BY id FOR UPDATE;
UPDATE cuenta SET saldo = saldo - :importe WHERE id = :origen;
UPDATE cuenta SET saldo = saldo + :importe WHERE id = :destino;
COMMIT;
```

### 6.5. Claves foráneas sin índice

```sql
-- PostgreSQL: claves foráneas cuya primera columna no encabeza ningún índice de la tabla hija
SELECT c.conrelid::regclass AS tabla_hija, c.conname, a.attname AS columna
FROM   pg_constraint c
JOIN   pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = c.conkey[1]
WHERE  c.contype = 'f'
AND    NOT EXISTS (SELECT 1 FROM pg_index i
                   WHERE  i.indrelid = c.conrelid AND i.indkey[0] = c.conkey[1]);
```

```sql
-- Oracle: claves foráneas (de una columna) sin índice que comience por esa columna
SELECT c.owner, c.table_name, c.constraint_name, cc.column_name
FROM   dba_constraints c
JOIN   dba_cons_columns cc ON cc.owner = c.owner AND cc.constraint_name = c.constraint_name
WHERE  c.constraint_type = 'R'
AND    c.owner = 'ERP'
AND    NOT EXISTS (SELECT 1 FROM dba_ind_columns ic
                   WHERE  ic.table_owner = c.owner AND ic.table_name = c.table_name
                   AND    ic.column_name = cc.column_name AND ic.column_position = 1);
```

Consultas simplificadas para claves de una columna; las claves compuestas requieren comparar todas las columnas en orden.

### 6.6. DDL con tiempo máximo y reintentos

```sql
-- PostgreSQL
SET lock_timeout = '3s';
ALTER TABLE pedido ADD COLUMN canal text;
-- ERROR: canceling statement due to lock timeout   → reintentar más tarde (la cola nunca quedó bloqueada más de 3 s)
```

```sql
-- Oracle
ALTER SESSION SET DDL_LOCK_TIMEOUT = 30;
ALTER TABLE pedido ADD (canal VARCHAR2(20));
-- ORA-00054 si en 30 s no se obtiene el bloqueo
```

```bash
# Reintentos automáticos en un script de despliegue (PostgreSQL)
for i in 1 2 3 4 5; do
  psql -v ON_ERROR_STOP=1 -c "SET lock_timeout='3s'; ALTER TABLE pedido ADD COLUMN canal text;" erp && break
  sleep $((i * 10))
done
```

### 6.7. Bloqueo de asesoramiento para un proceso que no debe solaparse

```sql
-- PostgreSQL
SELECT pg_try_advisory_lock(hashtext('cierre_diario')) AS obtenido;
-- false → otra instancia del proceso está en ejecución: terminar sin hacer nada
-- true  → ejecutar el proceso y, al final:
SELECT pg_advisory_unlock(hashtext('cierre_diario'));
```

```sql
-- Oracle
DECLARE
    v_handle VARCHAR2(128);
    v_res    INTEGER;
BEGIN
    DBMS_LOCK.ALLOCATE_UNIQUE('CIERRE_DIARIO', v_handle);
    v_res := DBMS_LOCK.REQUEST(v_handle, DBMS_LOCK.X_MODE, timeout => 0, release_on_commit => FALSE);
    IF v_res <> 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'El cierre diario ya está en ejecución');
    END IF;
    -- ... proceso ...
    v_res := DBMS_LOCK.RELEASE(v_handle);
END;
/
```

### 6.8. Reserva sin bloqueo en Oracle 23ai (ilustrativo)

```sql
CREATE TABLE producto (
    producto_id  NUMBER PRIMARY KEY,
    existencias  NUMBER RESERVABLE CONSTRAINT existencias_no_neg CHECK (existencias >= 0)
);

-- Muchas sesiones concurrentes pueden ejecutar esto sin esperar al bloqueo de la fila:
UPDATE producto SET existencias = existencias - 1 WHERE producto_id = 501;
COMMIT;   -- la reserva se aplica al confirmar, comprobando que existencias no sea negativa
```

Las columnas reservables solo admiten actualizaciones incrementales (`+`/`-`) identificando la fila por su clave primaria; la sintaxis y las restricciones exactas deben comprobarse en la documentación de 23ai.

---

## 7. Enfoque profesional DBA

- **Conocer qué bloqueos toma cada operación** en cada motor, en especial los DDL (`ACCESS EXCLUSIVE` en PostgreSQL; TM X en Oracle) y las operaciones con variantes en línea.
- **Diagnosticar con rapidez** las cadenas de bloqueos: encontrar la raíz (`pg_blocking_pids`, `FINAL_BLOCKING_SESSION`), identificar su origen y decidir entre esperar, cancelar o terminar, considerando el coste de la reversión.
- **Configurar tiempos máximos** (`lock_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`; `DDL_LOCK_TIMEOUT`, `MAX_IDLE_BLOCKER_TIME`) para que una sesión no pueda detener el sistema.
- **Activar el registro** de esperas largas y deadlocks (`log_lock_waits`, revisión del `alert.log` y de las trazas) y vigilar su frecuencia.
- **Prevenir deadlocks** con orden de bloqueo consistente, transacciones cortas, **índices en las claves foráneas** y revisión de los disparadores; exigir que las aplicaciones reintenten tras un deadlock.
- **Aplicar cambios de esquema seguros**: `lock_timeout` con reintentos, `CONCURRENTLY`, `ONLINE`, restricciones sin validar y validación posterior, en ventanas adecuadas.
- **Identificar filas calientes** y proponer diseños que reduzcan la contención (secuencias, contadores repartidos, agregación asíncrona, reservas sin bloqueo en 23ai).
- **Distinguir** las esperas por bloqueos de datos de la contención interna (LWLocks, *latches*, *mutex*), que requiere otro tipo de análisis.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Transacción abandonada con filas o tablas bloqueadas | Bloqueo en cadena; pool de conexiones agotado | `idle_in_transaction_session_timeout`; `MAX_IDLE_BLOCKER_TIME`; corregir la aplicación |
| `ALTER TABLE` en PostgreSQL sin `lock_timeout` | La tabla queda bloqueada para todos mientras espera | `lock_timeout` corto y reintentos |
| `CREATE INDEX` sin `CONCURRENTLY` en una tabla activa | Escrituras bloqueadas durante la creación | `CONCURRENTLY` (PostgreSQL), `ONLINE` (Oracle) |
| Índice `INVALID` tras un `CREATE INDEX CONCURRENTLY` fallido | Mantenimiento inútil en cada escritura | Eliminarlo y volver a crearlo |
| Claves foráneas sin índice | Bloqueos de tabla y deadlocks (Oracle); exploraciones lentas (PostgreSQL) | Indexarlas |
| Orden de actualización distinto entre procesos | Deadlocks | Orden consistente; `FOR UPDATE ... ORDER BY` |
| Capturar `ORA-00060` sin `ROLLBACK` | La otra sesión sigue bloqueada | Revertir y reintentar |
| Reintentar solo la sentencia tras un deadlock en PostgreSQL | La transacción ya está abortada | Reintentar la transacción completa |
| Terminar una sesión con una transacción enorme en Oracle | Reversión larga con bloqueos retenidos | Evaluar `USED_UREC`; a veces es mejor esperar |
| `pg_cancel_backend` sobre una sesión `idle in transaction` | No libera los bloqueos | `pg_terminate_backend` |
| Bloqueos de asesoramiento de sesión con pools en modo transacción | Bloqueos que quedan en conexiones compartidas | Bloqueos de transacción |
| Consultas sin poda sobre tablas con cientos de particiones | Agotamiento de *fast-path*, contención en el gestor de bloqueos, `out of shared memory` | Poda de particiones; `max_locks_per_transaction` |
| Bloques llenos con muchas transacciones concurrentes (Oracle) | `enq: TX - allocate ITL entry` | `INITRANS`/`PCTFREE` mayores |
| Filas calientes | Serialización de las transacciones | Transacciones cortas, secuencias, contadores repartidos, reservas sin bloqueo |
| Disparadores que actualizan tablas de resumen | Contención y deadlocks ocultos | Agregación asíncrona |
| Herramientas gráficas con autocommit desactivado | Transacciones olvidadas abiertas | Configurar autocommit para usuarios interactivos; tiempos máximos |

---

## 9. Resumen conceptual

- Los **bloqueos** ordenan el acceso concurrente a los recursos que MVCC no resuelve: escrituras sobre la misma fila, cambios de estructura y recursos lógicos. Ni PostgreSQL ni Oracle **escalan** bloqueos de fila a tabla.
- Hay que distinguir los **bloqueos de datos** (bloqueos pesados de PostgreSQL, *enqueues* de Oracle), con detección de deadlocks, de los mecanismos ligeros internos (**LWLocks**, *latches*, *mutex*).
- **PostgreSQL** tiene **ocho modos de bloqueo de tabla** (de `ACCESS SHARE`, que toma `SELECT`, a `ACCESS EXCLUSIVE`, que toman la mayoría de los `ALTER TABLE` y bloquea incluso las lecturas) y **cuatro modos de bloqueo de fila** guardados en las tuplas; la espera por una fila es una espera sobre el **`transactionid`** de quien la retiene.
- **Oracle** usa el *enqueue* **TM** (el DML toma modo RX; el DDL, X; **los `SELECT` no bloquean**) y el **TX** de cada transacción; las filas se bloquean con la **ITL** y el byte de bloqueo, sin memoria por fila; la espera es `enq: TX - row lock contention`.
- Las **colas** de PostgreSQL son en orden de llegada: un DDL que espera **bloquea a todos los que llegan después**; se previene con **`lock_timeout`**. En Oracle, el DDL falla con `ORA-00054` salvo `DDL_LOCK_TIMEOUT`.
- Los **deadlocks** se detectan automáticamente: PostgreSQL tras `deadlock_timeout` aborta **la transacción** (40P01); Oracle revierte **solo la sentencia** (`ORA-00060`) y la aplicación debe hacer `ROLLBACK`. Se previenen con **orden de bloqueo consistente**, transacciones cortas e **índices en las claves foráneas**, y se gestionan con **reintentos**.
- El diagnóstico busca la **raíz** de la cadena (`pg_blocking_pids`, `FINAL_BLOCKING_SESSION`), a menudo una **transacción abandonada**; terminarla revierte su transacción (rápido en PostgreSQL, proporcional al trabajo en Oracle).
- Los **tiempos máximos** (`lock_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`, `DDL_LOCK_TIMEOUT`, `MAX_IDLE_BLOCKER_TIME`) convierten esperas indefinidas en errores controlados.
- Los cambios de esquema en producción usan variantes **`CONCURRENTLY`/`ONLINE`**, restricciones sin validar y reintentos; las **filas calientes** se mitigan con secuencias, contadores repartidos o las **reservas sin bloqueo** de Oracle 23ai.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Explicit Locking (modos de tabla y de fila, deadlocks, bloqueos de asesoramiento)](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL — `pg_locks`](https://www.postgresql.org/docs/current/view-pg-locks.html)
- [PostgreSQL — System Information Functions (`pg_blocking_pids`)](https://www.postgresql.org/docs/current/functions-info.html)
- [PostgreSQL — Server Signaling Functions (`pg_cancel_backend`, `pg_terminate_backend`)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [PostgreSQL — Advisory Lock Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
- [PostgreSQL — Lock Management (`deadlock_timeout`, `max_locks_per_transaction`)](https://www.postgresql.org/docs/current/runtime-config-locks.html)
- [PostgreSQL — Client Connection Defaults (`lock_timeout`, `statement_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`)](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — Wait Events (`Lock`, `LWLock`)](https://www.postgresql.org/docs/current/monitoring-stats.html#WAIT-EVENT-TABLE)
- [PostgreSQL — CREATE INDEX: Building Indexes Concurrently](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [PostgreSQL — ALTER TABLE (nivel de bloqueo de cada subcomando)](https://www.postgresql.org/docs/current/sql-altertable.html)

### Oracle Database

- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (mecanismos de bloqueo, deadlocks)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — SQL Language Reference: LOCK TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/LOCK-TABLE.html)
- [Oracle Database 19c — Reference: `V$LOCK`, `V$SESSION` (`BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION`), `DBA_BLOCKERS`, `DBA_WAITERS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: `DDL_LOCK_TIMEOUT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DDL_LOCK_TIMEOUT.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_LOCK`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_LOCK.html)
- [Oracle Database 19c — Administrator's Guide: Terminating Sessions / Managing Resources with Oracle Database Resource Manager (`MAX_IDLE_BLOCKER_TIME`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — Development Guide: Indexes on Foreign Keys y bloqueos](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/)
- [Oracle Database 23ai — Development Guide: Using Lock-Free Reservation](https://docs.oracle.com/en/database/oracle/oracle-database/23/adfns/)
- [Oracle Database 23ai — Administrator's Guide: Managing Transactions with Priority](https://docs.oracle.com/en/database/oracle/oracle-database/23/admin/)

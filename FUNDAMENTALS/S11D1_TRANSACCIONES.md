# Transacciones en sistemas de producción

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** los fundamentos de las transacciones (propiedades ACID, sentencias de control, autocommit, comportamiento ante errores, `COMMIT` y `ROLLBACK` por dentro, savepoints, niveles de aislamiento, bloqueos explícitos, deadlocks, transacciones distribuidas y autónomas, transacciones largas, reintentos) se estudiaron en [S4D5](S4D5_TRANSACCIONES_BASICAS.md). Esta semana los profundiza en días específicos: **ACID** ([S11D2](S11D2_ACID.md)), **MVCC** ([S11D3](S11D3_MVCC.md)), **aislamiento** ([S11D4](S11D4_AISLAMIENTO.md)) y **bloqueos y deadlocks** ([S11D5](S11D5_LOCKS_DEADLOCKS.md)). Este primer documento aborda la transacción como **unidad de operación en sistemas reales**: su identidad y su ciclo de vida interno en cada motor, el **rendimiento del `COMMIT`** (confirmación agrupada, latencia del registro de transacciones, replicación síncrona), la **ambigüedad del resultado** cuando se pierde la conexión durante el `COMMIT` (y los mecanismos para resolverla: `pg_xact_status` en PostgreSQL, *Transaction Guard* y *Application Continuity* en Oracle), los **límites de las transacciones** en las aplicaciones y en los pools de conexiones, las transacciones de negocio que no caben en una transacción de base de datos (concurrencia optimista, sagas, patrón *outbox*), las transacciones distribuidas con XA, las transacciones y las réplicas de lectura, la relación con la replicación lógica y la captura de cambios, y la **medición** de la actividad transaccional. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

En [S4D5](S4D5_TRANSACCIONES_BASICAS.md) se estudió qué es una transacción y cómo se controla. En producción, las preguntas que se plantea un DBA sobre las transacciones son de otra naturaleza:

- ¿Cuántas transacciones por segundo soporta el sistema y qué limita esa cifra?
- ¿Por qué el `COMMIT` tarda 5 ms en este servidor y 0,2 ms en otro?
- Si la aplicación pierde la conexión justo después de enviar `COMMIT`, ¿se confirmó el pedido o no? ¿Debe reintentarlo?
- ¿Dónde empieza y dónde termina realmente cada transacción en la aplicación? ¿Qué ocurre con ellas en un pool de conexiones en modo transacción?
- ¿Cómo se hace una operación de negocio que dura minutos, que atraviesa varios servicios o que necesita la confirmación de un usuario, sin mantener una transacción abierta todo ese tiempo?
- ¿Por qué un usuario no ve en la réplica de lectura el pedido que acaba de crear?
- ¿Por qué la replicación lógica o el sistema de captura de cambios se retrasa justo cuando se ejecuta un proceso por lotes?

Todas ellas tienen que ver con el **ciclo de vida** de las transacciones y con cómo interactúan con el registro de transacciones, la red, la replicación y las aplicaciones. Responderlas exige conocer la mecánica interna de cada motor y los patrones de diseño que se usan en sistemas reales.

---

## 2. Fundamentos y conceptos

### 2.1. Transacción de base de datos frente a transacción de negocio

| Concepto | Descripción | Duración típica |
| --- | --- | --- |
| **Transacción de base de datos** | Unidad atómica en un **único** motor, entre `BEGIN` (o el primer DML en Oracle) y `COMMIT`/`ROLLBACK` | Milisegundos a segundos (idealmente) |
| **Transacción de negocio** (o de aplicación) | Operación con sentido para el negocio: "realizar un pedido", "aprobar una solicitud", "transferir entre bancos" | Desde milisegundos hasta días (pasos del usuario, aprobaciones, integraciones) |

Cuando la transacción de negocio es **corta** y afecta a **una sola** base de datos, coincide con una transacción de base de datos. Cuando no es así (implica esperas del usuario, varios servicios o varias bases de datos), **no debe** implementarse con una transacción de base de datos abierta todo el tiempo ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.2): se necesitan otros patrones (sección 5).

### 2.2. Identidad de una transacción

#### PostgreSQL

| Identificador | Descripción |
| --- | --- |
| **XID virtual** (`virtualxid`) | Identificador local, sin costo, asignado a **toda** transacción; visible en `pg_locks` |
| **XID** (`xid`, 32 bits) | Se asigna **solo cuando la transacción escribe** por primera vez; se graba en las filas (`xmin`, `xmax`) y su estado se guarda en `pg_xact` |
| **`xid8`** / `FullTransactionId` (64 bits) | Época + XID; no se repite. Funciones `pg_current_xact_id()` (asigna un XID si no lo tiene), `pg_current_xact_id_if_assigned()`, `pg_xact_status()` |
| Sub-XID | Identificadores de las subtransacciones (savepoints, bloques `EXCEPTION`; [S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 3.4) |
| **LSN** (*Log Sequence Number*) | Posición en el WAL; el registro de confirmación de cada transacción tiene su LSN |

Que las transacciones de solo lectura **no consuman XID** es una optimización importante: no avanzan el contador de XID (no contribuyen al riesgo de reinicio circular) ni requieren escribir en `pg_xact`.

#### Oracle Database

| Identificador | Descripción |
| --- | --- |
| **XID** | `XIDUSN.XIDSLOT.XIDSQN`: número del **segmento de undo**, **ranura** de su tabla de transacciones y **número de secuencia** de esa ranura. Se asigna al iniciar la transacción (primer DML) |
| **SCN** | Número de cambio del sistema: el `START_SCN` de la transacción y el **SCN de confirmación** asignado al hacer `COMMIT` |
| **LTXID** (*Logical Transaction ID*, 12c+) | Identificador lógico de la transacción desde el punto de vista del **cliente**, usado por *Transaction Guard* (sección 4.4) |
| ID de rama global (XA) | En transacciones distribuidas, el identificador global y de rama |

### 2.3. Ciclo de vida de una transacción

```text
 Inicio  ──►  Activa (lecturas)  ──►  Activa con escritura  ──►  COMMIT / ROLLBACK
                │                        │ (asigna XID en PostgreSQL;      │
                │                        │  ranura de undo y XID en Oracle) │
                │                        │                                  ▼
                │                        │                       Registro de confirmación
                │                        │                       en WAL / redo + sync
                │                        │                                  ▼
                └──── solo lectura: termina sin escribir nada en el registro   Visible para otros
```

| Fase | PostgreSQL | Oracle |
| --- | --- | --- |
| Inicio | `BEGIN` explícito o sentencia en autocommit; se asigna un XID virtual | Implícito con el primer DML (o `SET TRANSACTION`) |
| Primera escritura | Se asigna XID; las filas nuevas llevan ese XID | Se asigna un segmento de undo y una ranura de su tabla de transacciones (XID); se registra la transacción en el ITL de los bloques que modifica |
| Escrituras | Nuevas versiones de fila, registros de WAL | Modificación en el lugar, registros de undo y de redo |
| `COMMIT` | Registro de confirmación en el WAL, `fsync` (según `synchronous_commit`), `pg_xact` marcado como confirmado, liberación de bloqueos | SCN de confirmación, ranura de la tabla de transacciones marcada como confirmada, escritura del redo por LGWR (`log file sync`), liberación de bloqueos |
| Después del `COMMIT` | Los **bits de pista** (*hint bits*) se fijan en las filas la próxima vez que alguien las lee | La **limpieza diferida** de bloques (*delayed block cleanout*) actualiza los ITL la próxima vez que se leen |

El detalle de cómo cada motor decide la visibilidad de las versiones de fila se estudia en [S11D3](S11D3_MVCC.md).

---

## 3. Arquitectura y componentes

### 3.1. Estructuras de estado de las transacciones

#### PostgreSQL

| Estructura | Contenido | Ubicación |
| --- | --- | --- |
| **`pg_xact`** (antes `pg_clog`) | Estado de cada XID: en curso, confirmado, abortado, subconfirmado (2 bits por XID) | Archivos en `PGDATA/pg_xact` + caché SLRU en memoria compartida |
| `pg_subtrans` | Padre de cada sub-XID | `PGDATA/pg_subtrans` + caché SLRU |
| **`pg_multixact`** | Grupos de transacciones que comparten un bloqueo sobre una fila (*MultiXact*) | `PGDATA/pg_multixact` |
| **ProcArray** | Lista de los procesos y sus XID activos, usada para tomar las **instantáneas** | Memoria compartida |
| Bits de pista en las filas | Marca en la cabecera de la tupla de que su `xmin`/`xmax` está confirmado o abortado, para no consultar `pg_xact` cada vez | Páginas de datos |

#### Oracle Database

| Estructura | Contenido | Ubicación |
| --- | --- | --- |
| **Tabla de transacciones** (*transaction table*) | Una ranura por transacción, en la **cabecera de cada segmento de undo**: estado, SCN de confirmación, puntero al último registro de undo | Segmentos de undo (en el tablespace de undo) |
| **ITL** (*Interested Transaction List*) | En cada bloque de datos, la lista de transacciones que tienen filas bloqueadas o modificadas en él | Bloques de datos |
| **Registros de undo** | Imagen anterior de los cambios | Segmentos de undo |
| `V$TRANSACTION` | Transacciones activas: XID, `START_SCN`, `USED_UBLK`, `USED_UREC`, estado | Vista dinámica |

### 3.2. El camino crítico del `COMMIT`

El `COMMIT` de una transacción que escribió datos tiene un **camino crítico** cuya latencia determina el rendimiento de las aplicaciones OLTP:

```text
 COMMIT
   ├─ Generar el registro de confirmación (WAL / redo)                      microsegundos
   ├─ Escribir el WAL/redo pendiente en el archivo                          microsegundos
   ├─ Sincronizar con el disco (fdatasync / escritura de LGWR)               ← latencia del almacenamiento
   ├─ [Replicación síncrona] esperar la confirmación de la réplica           ← latencia de red + disco remoto
   ├─ Marcar la transacción como confirmada y liberar bloqueos              microsegundos
   └─ Responder al cliente                                                   ← latencia de red al cliente
```

| Componente de la latencia | PostgreSQL | Oracle | Diagnóstico |
| --- | --- | --- | --- |
| Sincronización con el disco | `fdatasync` del WAL (proceso de la sesión o WAL writer) | Escritura de LGWR | `pg_stat_wal` (`wal_sync_time` con `track_wal_io_timing`), `pg_stat_io`; eventos `log file sync` y `log file parallel write` |
| Replicación síncrona | `synchronous_commit` y `synchronous_standby_names` | Data Guard `SYNC AFFIRM` | `pg_stat_replication` (`write_lag`, `flush_lag`, `replay_lag`); `V$DATAGUARD_STATS`, eventos de transporte |
| Red con el cliente | Viaje de ida y vuelta | Viaje de ida y vuelta | [S10D1](S10D1_TCP_IP.md) |

### 3.3. Confirmación agrupada (*group commit*)

Si cada transacción necesitara su propia escritura sincronizada al disco, el número máximo de transacciones por segundo estaría limitado por la latencia de `fsync` (por ejemplo, con 2 ms por sincronización, 500 confirmaciones por segundo). Los motores **agrupan** las confirmaciones concurrentes en una sola escritura:

| Motor | Mecanismo |
| --- | --- |
| **Oracle** | **LGWR** escribe en una sola operación todo el redo pendiente de **todas** las transacciones que han pedido confirmar mientras se completaba la escritura anterior (*piggybacking*). Con muchas sesiones confirmando a la vez, una escritura sirve a decenas de confirmaciones |
| **PostgreSQL** | Cuando un proceso sincroniza el WAL hasta una posición, **todas** las transacciones cuyo registro de confirmación está antes de esa posición quedan sincronizadas; las que esperan se benefician. Además, **`commit_delay`** (microsegundos, por defecto 0) y **`commit_siblings`** (por defecto 5) permiten esperar un poco antes de sincronizar si hay suficientes transacciones activas, para agrupar más confirmaciones |

Por eso el rendimiento en transacciones por segundo **escala con la concurrencia** (más sesiones confirmando a la vez → más confirmaciones por escritura), mientras que una **sola sesión** que confirma secuencialmente nunca supera `1 / latencia de fsync` confirmaciones por segundo. Esta diferencia explica por qué un proceso por lotes de una sola sesión que confirma cada fila es tan lento, aunque el servidor esté ocioso.

### 3.4. Transacciones y pools de conexiones

Los **pools** de conexiones pueden asignar una conexión del servidor a un cliente con distinta granularidad:

| Modo | Asignación | Ejemplos | Implicaciones para las transacciones |
| --- | --- | --- | --- |
| **Sesión** | Una conexión del servidor por conexión del cliente, mientras esta dure | Pools de las aplicaciones (HikariCP, UCP), PgBouncer en `pool_mode=session` | Comportamiento idéntico a una conexión directa |
| **Transacción** | Una conexión del servidor **solo durante cada transacción** | **PgBouncer en `pool_mode=transaction`**, Oracle **DRCP** (con matices) | Muchos clientes comparten pocas conexiones del servidor; pero el **estado de sesión** no se conserva entre transacciones |
| Sentencia | Una conexión por sentencia | PgBouncer `pool_mode=statement` | Sin transacciones de varias sentencias |

En **modo transacción** (el más eficiente para muchas conexiones de clientes), no puede confiarse en nada que dure más que una transacción:

| Elemento de estado de sesión | Problema en modo transacción |
| --- | --- |
| `SET` de parámetros de sesión | Se aplican a una conexión del servidor que luego usará otro cliente (usar `SET LOCAL` dentro de la transacción) |
| Sentencias preparadas con nombre | Históricamente no compatibles; PgBouncer 1.21+ admite sentencias preparadas del protocolo con `max_prepared_statements` |
| Tablas temporales | Desaparecen o las ve otro cliente |
| Bloqueos de asesoramiento de sesión (`pg_advisory_lock`) | Quedan en la conexión del servidor (usar los de transacción, `pg_advisory_xact_lock`) |
| `LISTEN`/`NOTIFY` | No funcionan de forma fiable |
| Cursores `WITH HOLD` | No se conservan |
| Variables de paquete de Oracle (con DRCP) | Se pierden o se comparten ([S8D4](S8D4_PACKAGES.md), sección 4.4) |

### 3.5. Transacciones distribuidas con XA

Cuando una operación debe ser atómica en **varios recursos** (dos bases de datos, una base de datos y una cola de mensajes), los servidores de aplicaciones usan el estándar **XA** (de X/Open) con un **gestor de transacciones** (JTA en Java, MSDTC en Windows) que coordina la **confirmación en dos fases** ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 4.8):

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Soporte | `PREPARE TRANSACTION` / `COMMIT PREPARED`, usado por los controladores XA (JDBC) | XA nativo en el motor y en los controladores |
| Requisito de configuración | `max_prepared_transactions` > 0 (desactivado por defecto) | Disponible por defecto; privilegios específicos para recuperación (`DBA_PENDING_TRANSACTIONS`) |
| Transacciones preparadas pendientes | `pg_prepared_xacts` | `DBA_2PC_PENDING`, `DBA_PENDING_TRANSACTIONS` |
| Riesgo principal | Una transacción preparada olvidada **retiene bloqueos** y el **horizonte de limpieza de `VACUUM`**, y bloquea el congelamiento de XID | Transacciones dudosas (*in-doubt*) que retienen bloqueos hasta su resolución |

El problema operativo de XA es que, si el **gestor de transacciones** falla entre la preparación y la confirmación, la transacción queda **dudosa** en la base de datos, con sus bloqueos, hasta que el gestor se recupera y la resuelve (o hasta que el DBA la resuelve manualmente, con el riesgo de tomar una decisión distinta de la que tomó el gestor en los demás recursos). Por eso:

- Las arquitecturas modernas **evitan XA** cuando pueden, sustituyéndolo por patrones como el *outbox* y las sagas (sección 5).
- Donde se usa, el DBA **vigila** las transacciones preparadas o dudosas y conoce el procedimiento de resolución acordado con el equipo de la aplicación.

---

## 4. Funcionamiento interno

### 4.1. Medir la actividad transaccional

| Métrica | PostgreSQL | Oracle |
| --- | --- | --- |
| Confirmaciones | `pg_stat_database.xact_commit` | `V$SYSSTAT 'user commits'` |
| Reversiones | `pg_stat_database.xact_rollback` | `V$SYSSTAT 'user rollbacks'` |
| Transacciones por segundo | Diferencia entre muestras / tiempo ([S6D2](S6D2_FUNCIONES_ANALITICAS.md), sección 4.6) | Igual; AWR "Load Profile" (con licencia) |
| Transacciones activas y su antigüedad | `pg_stat_activity` (`xact_start`, `backend_xid`, `backend_xmin`) | `V$TRANSACTION` (`START_TIME`, `START_SCN`) |
| Tamaño de las transacciones | WAL generado (`pg_stat_wal`, LSN) | `USED_UBLK`, `USED_UREC` en `V$TRANSACTION`; redo generado |
| Consumo de identificadores | Edad de `datfrozenxid`, velocidad de avance del XID | Ritmo de avance del SCN |
| Latencia del `COMMIT` | Tiempo de sincronización del WAL, eventos de espera `WALSync`/`WALWrite` | `log file sync` (promedio y histograma en `V$EVENT_HISTOGRAM`) |

La proporción de reversiones también es significativa: una tasa alta de `xact_rollback` puede indicar errores frecuentes en las aplicaciones, reintentos por conflictos de serialización o deadlocks, o frameworks que revierten por defecto las transacciones de solo lectura (algo inofensivo pero que conviene conocer para interpretar la métrica).

### 4.2. Por qué una sesión que confirma fila a fila es lenta

Una sesión que inserta 100 000 filas confirmando cada una:

```text
100 000 confirmaciones × (latencia de fsync 0,5 ms + viaje de red 0,3 ms + trabajo 0,05 ms) ≈ 85 segundos
```

La misma carga en lotes de 1 000 filas por transacción:

```text
100 confirmaciones × 0,8 ms + 100 000 × 0,05 ms ≈ 5 segundos (y aún menos con inserciones masivas)
```

Ni más CPU ni más memoria cambian el primer caso: el límite es la **latencia del camino crítico del `COMMIT`** multiplicada por el número de confirmaciones **secuenciales**. Las soluciones son agrupar el trabajo en transacciones de tamaño razonable, usar inserciones masivas (`COPY`, *array binding*, `FORALL`) o, si los datos lo permiten, relajar la durabilidad de esa carga concreta (`SET LOCAL synchronous_commit = off`; `COMMIT WRITE NOWAIT`; [S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.1).

### 4.3. La ambigüedad del `COMMIT`

Considérese esta secuencia:

```text
 Aplicación                         Base de datos
   │ ── COMMIT ─────────────────────►│
   │                                  │ confirma la transacción (registro en el WAL/redo, sync)
   │      ✖ la conexión se corta antes de que llegue la respuesta
   │ ◄─ error de red ─
```

La aplicación recibe un **error de red**, pero **no sabe** si la transacción se confirmó:

- Si **reintenta** la operación completa y la transacción sí se confirmó, el pedido se registra **dos veces** (o el pago se cobra dos veces).
- Si **no reintenta** y la transacción no se confirmó, el pedido se **pierde**.

Este problema es inherente a cualquier sistema distribuido (no se puede resolver solo con el protocolo de red) y se agrava con las conmutaciones por error: si el primario cae durante el `COMMIT`, la aplicación se reconecta a un nuevo primario sin saber si la transacción llegó a replicarse.

Soluciones:

| Enfoque | Funcionamiento |
| --- | --- |
| **Operaciones idempotentes** | Cada operación lleva un **identificador único** generado por la aplicación (por ejemplo, un UUID de petición) guardado con una restricción `UNIQUE`; al reintentar, el segundo intento falla por duplicado (o se detecta y se devuelve el resultado anterior). Funciona en cualquier motor |
| **Consultar el estado de la transacción** (PostgreSQL) | La aplicación obtiene el identificador de la transacción **antes** de confirmar (`pg_current_xact_id()`); tras un error, se reconecta y consulta **`pg_xact_status(xid)`**, que devuelve `committed`, `aborted` o `in progress`. Útil mientras ese XID no sea tan antiguo que su estado se haya eliminado de `pg_xact` |
| **Transaction Guard** (Oracle 12c+) | El cliente obtiene el **LTXID** de la sesión; tras un error recuperable, llama a **`DBMS_APP_CONT.GET_LTXID_OUTCOME`** desde una sesión nueva: Oracle informa de forma **fiable** si la transacción se confirmó y, si no, **bloquea** ese LTXID para que una confirmación retrasada no pueda producirse después |
| **Application Continuity** (Oracle 12c+) y **Transparent Application Continuity** (18c+) | Basados en Transaction Guard: ante un fallo recuperable (caída de instancia, conmutación), el controlador **reproduce automáticamente** la transacción en curso en otra instancia si no se confirmó, de forma transparente para la aplicación |

### 4.4. Transaction Guard y Application Continuity en detalle

1. Al iniciar la sesión, el servidor asigna un **LTXID** que el controlador (JDBC, OCI, ODP.NET) mantiene en el cliente.
2. Cada `COMMIT` registra de forma persistente el resultado asociado al LTXID (en la tabla `LTXID_TRANS`, en el tablespace `SYSAUX`), **dentro de la misma transacción**, de modo que el registro del resultado y la confirmación son atómicos.
3. Si la conexión se pierde, el cliente abre una sesión nueva y consulta el resultado del LTXID con `GET_LTXID_OUTCOME`:
   - `COMMITTED = TRUE`: la transacción se confirmó; no se debe reintentar.
   - `COMMITTED = FALSE`: no se confirmó; Oracle **impide** que se confirme después (si estaba "en vuelo"), por lo que es seguro reintentarla.
4. Con **Application Continuity**, el controlador hace todo esto automáticamente: registra las llamadas de la transacción en curso y, si es seguro, las **reproduce** en la nueva sesión.

Requisitos: servicios configurados con `COMMIT_OUTCOME = TRUE` (Transaction Guard) y `FAILOVER_TYPE = TRANSACTION` o `AUTO` (Application Continuity / TAC), controladores compatibles y pools de conexiones que lo soporten (UCP, por ejemplo). Son funcionalidades de **Enterprise Edition** (en RAC, Data Guard o Autonomous Database, según la configuración).

PostgreSQL no tiene un mecanismo equivalente integrado en los controladores; la resolución se diseña en la aplicación (idempotencia, `pg_xact_status`).

### 4.5. Transacciones y réplicas de lectura

Cuando las lecturas se envían a **réplicas** para descargar el primario:

- La réplica aplica los cambios con **retraso** (milisegundos a segundos, más durante cargas pesadas). Un usuario que crea un pedido en el primario y lo consulta inmediatamente en la réplica puede **no verlo**: se rompe la propiedad de **"leer lo que yo escribí"** (*read-your-writes*).
- Soluciones:
  - Leer del **primario** las operaciones inmediatamente posteriores a una escritura del mismo usuario (enrutamiento en la aplicación).
  - **Esperar** a que la réplica alcance la posición de la escritura: la aplicación guarda el LSN de su `COMMIT` (`pg_current_wal_lsn()` tras confirmar) y, en la réplica, espera hasta que `pg_last_wal_replay_lsn()` lo alcance.
  - En PostgreSQL, **`synchronous_commit = remote_apply`** en las transacciones que lo necesitan: el `COMMIT` espera a que la réplica síncrona haya **aplicado** el cambio (no solo recibido), garantizando que sea visible en ella.
  - En Oracle, Active Data Guard ofrece la opción de **consistencia de sesión** en los servicios de lectura de la standby (`STANDBY_MAX_DATA_DELAY`, y en versiones recientes reglas para que la sesión vea sus propios cambios).
- Las réplicas solo admiten **transacciones de solo lectura**. Una transacción larga en la réplica puede **entrar en conflicto** con la aplicación de los cambios del primario (cancelación de consultas en la *hot standby* de PostgreSQL, o retraso de la aplicación); se estudia en [S11D3](S11D3_MVCC.md).

### 4.6. Transacciones, replicación lógica y captura de cambios

La **replicación lógica** y las herramientas de **captura de cambios** (CDC: *logical decoding* de PostgreSQL con Debezium; GoldenGate o LogMiner en Oracle) envían los cambios **por transacciones**, en el orden de sus **confirmaciones**:

- Los cambios de una transacción se envían cuando la transacción **confirma**; hasta entonces, el sistema de decodificación debe **acumularlos** (en memoria y, si exceden `logical_decoding_work_mem` en PostgreSQL, en disco). Una transacción enorme (un `UPDATE` de millones de filas) se envía como un bloque al final, con un pico de retraso en el destino.
- PostgreSQL 14+ puede **transmitir** transacciones grandes en curso a los suscriptores (`streaming = on` en la suscripción) y PostgreSQL 16+ aplicarlas en paralelo, reduciendo ese pico.
- Una transacción **muy larga** en el origen retrasa la liberación del WAL que la decodificación necesita (la ranura de replicación retiene el WAL desde su inicio), con riesgo de llenado de `pg_wal` ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md), sección 4.3).
- Las transacciones **revertidas** no se envían (salvo en el *streaming* de transacciones en curso, donde el destino descarta lo recibido).

Consecuencia práctica: los procesos por lotes que alimentan sistemas de replicación lógica o CDC deben confirmar en **lotes de tamaño moderado**, no en una transacción gigantesca.

---

## 5. Conceptos técnicos importantes

### 5.1. Límites de las transacciones en las aplicaciones

En las aplicaciones, los límites de las transacciones suelen definirlos los **frameworks**:

| Entorno | Mecanismo |
| --- | --- |
| JDBC | `setAutoCommit(false)`, `commit()`, `rollback()` |
| Spring | Anotación `@Transactional` (con propagación, aislamiento, solo lectura, tiempo máximo) |
| Jakarta EE | JTA, transacciones gestionadas por el contenedor |
| Python (SQLAlchemy, Django) | Sesiones y bloques `transaction.atomic()` |
| .NET | `TransactionScope`, `DbTransaction` |

Problemas frecuentes que el DBA detecta desde la base de datos:

| Problema | Síntoma en la base |
| --- | --- |
| Transacciones que abarcan **llamadas externas** (servicios web, colas) o interacción del usuario | Sesiones `idle in transaction` / transacciones con mucha antigüedad y poca actividad |
| Transacciones abiertas **por defecto** en cada petición aunque solo se lea | Muchas transacciones cortas de solo lectura (inofensivo) o mantenidas durante toda la petición (no inofensivo si la petición es larga) |
| **Autocommit** en operaciones de varias sentencias | Datos parcialmente aplicados tras errores |
| Transacciones anidadas mal entendidas (propagación `REQUIRES_NEW`) | Varias transacciones por petición; bloqueos entre ellas (una transacción interna espera a la externa, que espera a la interna) |
| Reintentos automáticos del framework sobre operaciones no idempotentes | Duplicados |

### 5.2. Concurrencia optimista para transacciones de negocio largas

Cuando un usuario lee un registro, lo edita durante minutos y luego lo guarda, **no** se mantiene una transacción ni un bloqueo durante la edición. Se usa **concurrencia optimista** ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.4):

1. Al leer, la aplicación guarda la **versión** del registro (columna `version` o marca de tiempo de modificación).
2. Al guardar, ejecuta en una transacción corta: `UPDATE ... SET ..., version = version + 1 WHERE id = :id AND version = :version_leida`.
3. Si se actualizó una fila, nadie lo modificó entretanto; si se actualizaron **cero**, otro usuario lo cambió: se informa del conflicto.

La transacción de base de datos dura milisegundos; la transacción de negocio dura lo que el usuario necesite, sin bloquear a nadie.

### 5.3. Sagas: transacciones de negocio en varios servicios

En arquitecturas de **microservicios**, una operación de negocio afecta a varias bases de datos de distintos servicios (pedidos, pagos, inventario), sin una transacción común. El patrón **saga** la divide en una secuencia de **transacciones locales**, cada una confirmada en su servicio, con **acciones compensatorias** que deshacen los pasos ya realizados si uno posterior falla:

```text
 1. Pedidos: crear pedido (PENDIENTE)      ─► ok
 2. Pagos: cobrar                           ─► ok
 3. Inventario: reservar existencias        ─► FALLA
 Compensación: Pagos: reembolsar ; Pedidos: marcar pedido como CANCELADO
```

Las sagas no ofrecen aislamiento (otros procesos ven los estados intermedios, como el pedido `PENDIENTE`), por lo que el diseño de los estados y de las compensaciones es responsabilidad de la aplicación. Para el DBA, implican estados intermedios visibles en los datos y tablas de seguimiento del progreso de cada saga.

### 5.4. Patrón *outbox*: publicar eventos de forma atómica

Un problema frecuente: al confirmar un cambio en la base, la aplicación debe **publicar un evento** en un sistema de mensajería (Kafka, una cola). Si confirma y luego publica, un fallo entre ambos pasos pierde el evento; si publica y luego confirma, un fallo publica un evento de algo que no ocurrió. Sin XA, la solución habitual es el patrón ***transactional outbox***:

1. En la **misma transacción** que el cambio de negocio, la aplicación inserta el evento en una tabla **`outbox`** de la propia base de datos.
2. Un proceso independiente (o un sistema de CDC que lee la tabla a través de la replicación lógica, como Debezium) lee los eventos confirmados y los **publica** en la mensajería, marcándolos como enviados.
3. Como la inserción en `outbox` es atómica con el cambio de negocio, el evento existe si y solo si el cambio se confirmó.

Consideraciones para el DBA: la tabla `outbox` tiene inserciones y borrados constantes (vigilar su hinchazón y el `VACUUM` en PostgreSQL), el proceso lector debe usar `SKIP LOCKED` si hay varios ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 6.6), y la entrega es "al menos una vez" (los consumidores deben ser idempotentes).

### 5.5. Tamaño de las transacciones

| Transacciones demasiado pequeñas | Transacciones demasiado grandes |
| --- | --- |
| Un `COMMIT` por fila: límite por latencia del camino crítico | Bloqueos retenidos mucho tiempo |
| Más registros de confirmación en el WAL/redo | Horizonte de limpieza retenido (`VACUUM`), mucho undo (Oracle) |
| Más viajes de red | Reversión costosa (Oracle) y mucho trabajo perdido si fallan |
| Operaciones de negocio no atómicas si se parten sin cuidado | Picos en la replicación lógica y CDC; retraso de réplicas |

El tamaño adecuado depende de la carga: para procesos por lotes, transacciones que duran del orden de **segundos** (cientos a miles de filas) suelen equilibrar ambos extremos ([S7D3](S7D3_PROCEDIMIENTOS.md), sección 5.1).

### 5.6. Parámetros de transacción por sesión y por transacción

| Necesidad | PostgreSQL | Oracle |
| --- | --- | --- |
| Cambiar un parámetro solo para la transacción actual | `SET LOCAL parametro = valor` (se restablece al terminar la transacción; compatible con pools en modo transacción) | Limitado; `ALTER SESSION` afecta a la sesión |
| Durabilidad relajada para una transacción | `SET LOCAL synchronous_commit = off` | `COMMIT WRITE BATCH NOWAIT` |
| Tiempo máximo de una transacción | `transaction_timeout` (17+), `idle_in_transaction_session_timeout` | Perfiles (`IDLE_TIME`), Resource Manager |
| Nivel de aislamiento | `BEGIN ISOLATION LEVEL ...`, `SET TRANSACTION` | `SET TRANSACTION ISOLATION LEVEL ...` |
| Solo lectura | `SET TRANSACTION READ ONLY`, `default_transaction_read_only` | `SET TRANSACTION READ ONLY` |
| Nombre o etiqueta para el diagnóstico | `SET LOCAL application_name` (visible en `pg_stat_activity`) | `SET TRANSACTION NAME 'etiqueta'` (visible en `V$TRANSACTION`), `DBMS_APPLICATION_INFO` |

---

## 6. Ejemplos ilustrativos

### 6.1. Transacciones por segundo y proporción de reversiones (PostgreSQL)

```sql
-- Instantánea de los contadores; repetir tras un intervalo y calcular la diferencia
SELECT now() AS momento, datname, xact_commit, xact_rollback
FROM   pg_stat_database
WHERE  datname = 'erp';
```

```sql
-- Con dos instantáneas guardadas en una tabla de muestras (S6D2, sección 6.7)
SELECT momento,
       (xact_commit   - LAG(xact_commit)   OVER w) / EXTRACT(EPOCH FROM momento - LAG(momento) OVER w) AS commits_por_seg,
       (xact_rollback - LAG(xact_rollback) OVER w) / EXTRACT(EPOCH FROM momento - LAG(momento) OVER w) AS rollbacks_por_seg
FROM   muestra_bd
WHERE  datname = 'erp'
WINDOW w AS (ORDER BY momento);
```

### 6.2. Latencia del `COMMIT` en Oracle

```sql
SELECT event, total_waits, ROUND(time_waited_micro / NULLIF(total_waits, 0)) AS us_promedio
FROM   v$system_event
WHERE  event IN ('log file sync', 'log file parallel write');

SELECT event, wait_time_milli, wait_count
FROM   v$event_histogram
WHERE  event = 'log file sync'
ORDER  BY wait_time_milli;
```

Si `log file sync` (lo que espera la sesión al confirmar) es mucho mayor que `log file parallel write` (lo que tarda LGWR en escribir), el problema no es solo el disco: puede ser CPU saturada (LGWR no obtiene CPU), un número excesivo de confirmaciones o la espera de la replicación síncrona. El histograma muestra si hay colas largas de latencias altas.

### 6.3. Efecto de la confirmación agrupada

```bash
# PostgreSQL: misma carga de inserciones con 1 y con 32 clientes (pgbench con un script propio)
pgbench -n -c 1  -j 1 -T 60 -f insertar_pedido.sql erp   # tps ≈ 1 800
pgbench -n -c 32 -j 8 -T 60 -f insertar_pedido.sql erp   # tps ≈ 21 000
```

Resultados ilustrativos: con un solo cliente, cada `COMMIT` espera su propia sincronización (≈ 0,55 ms); con 32, muchas confirmaciones comparten cada sincronización y el rendimiento total se multiplica, aunque la latencia de cada `COMMIT` individual apenas cambia.

### 6.4. Resolver la ambigüedad del `COMMIT` en PostgreSQL

```sql
BEGIN;
INSERT INTO pedido (pedido_id, cliente_id, total) VALUES (991234, 4711, 250);
SELECT pg_current_xact_id();          -- la aplicación guarda este valor (por ejemplo, 734512903)
COMMIT;                               -- la conexión se pierde aquí: ¿se confirmó?
```

```sql
-- En una conexión nueva
SELECT pg_xact_status('734512903'::xid8);
-- committed    → no reintentar
-- aborted      → reintentar
-- in progress  → la transacción original sigue en curso (la conexión aún no se ha cerrado en el servidor): esperar y volver a consultar
-- NULL         → el XID es demasiado antiguo y su estado ya no está disponible
```

En la práctica, el mecanismo más robusto es combinarlo con un **identificador de operación único** (restricción `UNIQUE` sobre un UUID de la petición), de modo que un reintento indebido nunca produzca un duplicado.

### 6.5. Transaction Guard en Oracle

```sql
-- Servicio con Transaction Guard y Application Continuity
BEGIN
    DBMS_SERVICE.MODIFY_SERVICE(
        service_name   => 'erp.empresa.local',
        commit_outcome => TRUE,              -- Transaction Guard
        failover_type  => 'AUTO');           -- Transparent Application Continuity (18c+)
END;
/
-- (En RAC o con Oracle Restart, los servicios se configuran con srvctl:
--  srvctl modify service -db ORCL -service erp -commit_outcome TRUE -failovertype AUTO)
```

```sql
-- Consulta del resultado de una transacción tras un error recuperable (la hace el controlador o la aplicación)
DECLARE
    v_confirmada  BOOLEAN;
    v_completa    BOOLEAN;
BEGIN
    DBMS_APP_CONT.GET_LTXID_OUTCOME(
        client_ltxid        => :ltxid_de_la_sesion_perdida,
        committed           => v_confirmada,
        user_call_completed => v_completa);
    -- v_confirmada = TRUE  → no reintentar
    -- v_confirmada = FALSE → seguro reintentar (Oracle impide que la original se confirme después)
END;
/
```

Para el DBA, el trabajo está en configurar los servicios, conceder `EXECUTE` sobre `DBMS_APP_CONT` a las cuentas de las aplicaciones que lo usen y verificar con el equipo de desarrollo que los controladores y pools lo aprovechan.

### 6.6. Pool en modo transacción: estado de sesión correcto

```sql
-- Incorrecto con PgBouncer en pool_mode=transaction: el SET queda en la conexión del servidor
SET statement_timeout = '30s';
BEGIN; ... ; COMMIT;

-- Correcto: el parámetro solo dura la transacción
BEGIN;
SET LOCAL statement_timeout = '30s';
SET LOCAL application_name = 'cierre_diario';
...
COMMIT;
```

```sql
-- Bloqueo de asesoramiento compatible con el modo transacción (se libera al terminar la transacción)
BEGIN;
SELECT pg_advisory_xact_lock(hashtext('cierre_diario'));
...
COMMIT;
```

### 6.7. Concurrencia optimista

```sql
-- Al cargar el formulario
SELECT cliente_id, nombre, limite_credito, version FROM cliente WHERE cliente_id = 4711;
-- version = 17

-- Minutos después, al guardar (transacción corta)
UPDATE cliente
SET    limite_credito = 50000, version = version + 1
WHERE  cliente_id = 4711 AND version = 17;
-- 1 fila  → guardado
-- 0 filas → otro usuario lo modificó: mostrar el conflicto y recargar
```

### 6.8. Patrón *outbox*

```sql
-- En la misma transacción que el cambio de negocio
BEGIN;
INSERT INTO pedido (pedido_id, cliente_id, total, estado) VALUES (991234, 4711, 250, 'NUEVO');
INSERT INTO outbox (evento_id, agregado, tipo, carga, creado)
VALUES (gen_random_uuid(), 'pedido', 'PedidoCreado',
        jsonb_build_object('pedido_id', 991234, 'cliente_id', 4711, 'total', 250), now());
COMMIT;
```

```sql
-- Proceso publicador (varios en paralelo sin bloquearse entre sí)
BEGIN;
SELECT evento_id, tipo, carga
FROM   outbox
ORDER  BY creado
LIMIT  100
FOR UPDATE SKIP LOCKED;
-- ...publicar en la mensajería...
DELETE FROM outbox WHERE evento_id = ANY (:ids_publicados);
COMMIT;
```

El evento existe si y solo si el pedido se confirmó. Si el publicador falla después de publicar y antes de borrar, el evento se publicará de nuevo: los consumidores deben ser idempotentes (por `evento_id`).

### 6.9. Leer lo que uno escribió en una réplica (PostgreSQL)

```sql
-- En el primario, tras confirmar la escritura
SELECT pg_current_wal_lsn();          -- la aplicación guarda, por ejemplo, 'A2B/4100F8E0'

-- En la réplica, antes de leer
SELECT pg_last_wal_replay_lsn() >= 'A2B/4100F8E0'::pg_lsn AS al_dia;
-- false → esperar unos milisegundos y repetir, o leer del primario
```

```sql
-- Alternativa para transacciones concretas: esperar a que la réplica síncrona aplique el cambio
BEGIN;
SET LOCAL synchronous_commit = remote_apply;
UPDATE ...;
COMMIT;      -- vuelve cuando el cambio ya es visible en la réplica síncrona
```

---

## 7. Enfoque profesional DBA

- **Medir la actividad transaccional:** transacciones por segundo, proporción de reversiones, antigüedad y tamaño de las transacciones activas, latencia del `COMMIT`, consumo de identificadores; mantener un histórico para detectar cambios.
- **Diagnosticar la latencia del `COMMIT`** separando sus componentes (almacenamiento del registro de transacciones, replicación síncrona, CPU, red) y conocer el efecto de la confirmación agrupada en la escalabilidad.
- **Identificar patrones de confirmación ineficientes** (fila a fila, una sesión secuencial) y proponer lotes, inserciones masivas o durabilidad relajada donde el negocio lo permita.
- **Asesorar sobre los límites de las transacciones** en las aplicaciones: transacciones cortas, sin llamadas externas ni esperas del usuario, concurrencia optimista para las transacciones de negocio largas.
- **Abordar la ambigüedad del `COMMIT`**: promover operaciones idempotentes; en PostgreSQL, el uso de `pg_xact_status` donde convenga; en Oracle, configurar **Transaction Guard** y **Application Continuity** en los servicios críticos.
- **Configurar los pools** en el modo adecuado y comunicar las limitaciones del modo transacción (parámetros con `SET LOCAL`, bloqueos de asesoramiento de transacción, sentencias preparadas).
- **Vigilar las transacciones distribuidas** (preparadas, dudosas) y conocer el procedimiento de resolución; desaconsejar XA cuando existan alternativas como *outbox* y sagas.
- **Diseñar el uso de las réplicas de lectura** considerando el retraso y la propiedad de leer las propias escrituras.
- **Coordinar los procesos por lotes con la replicación lógica y CDC**, limitando el tamaño de las transacciones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Confirmación fila a fila en una sola sesión | Rendimiento limitado por la latencia del `COMMIT` | Lotes, inserciones masivas, durabilidad relajada si procede |
| Almacenamiento lento para el WAL/redo | Latencia alta de cada `COMMIT` | Almacenamiento de baja latencia dedicado ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md)) |
| `log file sync` muy superior a `log file parallel write` | Causa distinta del disco (CPU, replicación síncrona, exceso de confirmaciones) | Analizar los componentes del camino crítico |
| Pérdida de la conexión durante el `COMMIT` | Duplicados o pérdidas al reintentar | Idempotencia; `pg_xact_status`; Transaction Guard |
| Reintentos automáticos sobre operaciones no idempotentes | Duplicados | Identificadores de operación únicos |
| Transacciones que incluyen llamadas externas o esperas del usuario | Bloqueos y horizonte de limpieza retenidos | Transacciones cortas; concurrencia optimista; sagas |
| `SET` de sesión con pools en modo transacción | Parámetros que afectan a otros clientes | `SET LOCAL` |
| Bloqueos de asesoramiento de sesión en modo transacción | Bloqueos que quedan en conexiones compartidas | `pg_advisory_xact_lock` |
| Transacciones XA preparadas o dudosas sin resolver | Bloqueos permanentes, `VACUUM` y congelamiento bloqueados | Vigilancia de `pg_prepared_xacts` / `DBA_2PC_PENDING`; procedimiento acordado |
| `max_prepared_transactions` activado sin usarse | Recursos reservados y riesgo de transacciones olvidadas | Mantenerlo a 0 salvo que se use XA |
| Lecturas en réplicas justo después de escribir | El usuario no ve sus propios cambios | Leer del primario, esperar el LSN, `remote_apply`, consistencia de sesión |
| Transacciones enormes con replicación lógica o CDC | Picos de retraso, consumo de disco en la decodificación, WAL retenido | Lotes moderados; *streaming* de transacciones en curso (14+) |
| Tabla *outbox* sin mantenimiento | Hinchazón y lentitud del publicador | `VACUUM` adecuado, índices, borrado por lotes |
| Propagación `REQUIRES_NEW` mal usada | Deadlocks entre transacciones de la misma petición | Revisar el diseño de las transacciones del framework |

---

## 9. Resumen conceptual

- La **transacción de base de datos** es atómica en un solo motor y debe ser corta; la **transacción de negocio** puede durar mucho o abarcar varios sistemas, y se implementa con patrones (concurrencia optimista, sagas, *outbox*), no con una transacción abierta.
- Cada transacción tiene una **identidad**: en PostgreSQL, XID virtual siempre y **XID solo al escribir** (`xid8` de 64 bits para funciones como `pg_xact_status`); en Oracle, **XID** ligado a una ranura de la **tabla de transacciones** de un segmento de undo, **SCN** de confirmación y **LTXID** para Transaction Guard.
- El **camino crítico del `COMMIT`** incluye la escritura sincronizada del registro de transacciones, la replicación síncrona y la red; su latencia limita el rendimiento de las sesiones que confirman de forma secuencial.
- La **confirmación agrupada** (LGWR en Oracle; sincronizaciones compartidas, `commit_delay` y `commit_siblings` en PostgreSQL) hace que el rendimiento total escale con la concurrencia.
- Si la conexión se pierde durante el `COMMIT`, el resultado es **ambiguo**: se resuelve con **operaciones idempotentes**, con **`pg_xact_status`** en PostgreSQL o con **Transaction Guard** y **Application Continuity** en Oracle.
- Los **pools en modo transacción** no conservan el estado de sesión: parámetros con `SET LOCAL`, bloqueos de asesoramiento de transacción y precauciones con las sentencias preparadas.
- **XA** coordina transacciones entre varios recursos con confirmación en dos fases, pero deja transacciones **dudosas** si falla el coordinador; el patrón **outbox** y las **sagas** son alternativas habituales.
- Las **réplicas de lectura** tienen retraso: para **leer las propias escrituras** se lee del primario, se espera el LSN o se usa `remote_apply` (PostgreSQL) o la consistencia de sesión (Oracle).
- La **replicación lógica y CDC** transmiten los cambios por transacción al confirmarse: las transacciones enormes provocan picos de retraso y retención del registro de transacciones.
- El DBA mide la actividad transaccional, diagnostica la latencia del `COMMIT`, asesora sobre los límites de las transacciones y configura los mecanismos para la ambigüedad del `COMMIT`, los pools y las réplicas.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Transaction Processing (identificadores de transacción, subtransacciones, 2PC)](https://www.postgresql.org/docs/current/transactions.html)
- [PostgreSQL — Transaction ID and Snapshot Information Functions (`pg_current_xact_id`, `pg_xact_status`)](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-PG-SNAPSHOT)
- [PostgreSQL — WAL Configuration (`commit_delay`, `commit_siblings`, `synchronous_commit`)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL — WAL Internals y Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
- [PostgreSQL — The Cumulative Statistics System (`pg_stat_database`, `pg_stat_wal`)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [PostgreSQL — Logical Decoding: Streaming of Large Transactions](https://www.postgresql.org/docs/current/logicaldecoding-streaming.html)
- [PostgreSQL — Hot Standby](https://www.postgresql.org/docs/current/hot-standby.html)
- [PgBouncer — Features: SQL feature map for pooling modes](https://www.pgbouncer.org/features.html)
- [pgbench](https://www.postgresql.org/docs/current/pgbench.html)

### Oracle Database

- [Oracle Database 19c — Concepts: Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Development Guide: Using Transaction Guard](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/transaction-guard.html)
- [Oracle Database 19c — Real Application Clusters Administration and Deployment Guide: Application Continuity](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/ensuring-application-continuity.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_APP_CONT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_APP_CONT.html)
- [Oracle Database 19c — Administrator's Guide: Managing Distributed Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-distributed-transactions.html)
- [Oracle Database 19c — Development Guide: Developing Applications with Oracle XA](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/xa.html)
- [Oracle Database 19c — Reference: `V$TRANSACTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-TRANSACTION.html)
- [Oracle Database 19c — Administrator's Guide: Database Resident Connection Pooling](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/database-resident-connection-pooling.html)
- [Oracle Active Data Guard 19c — Concepts and Administration: Session consistency y servicios de solo lectura](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)

### Patrones de diseño

- [Chris Richardson — Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Chris Richardson — Pattern: Saga](https://microservices.io/patterns/data/saga.html)

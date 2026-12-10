# Transacciones básicas

> **Alcance de este documento:** se estudian las transacciones como unidad de trabajo de una base de datos: las propiedades ACID, las sentencias de control de transacciones, los niveles de aislamiento y sus anomalías, qué hace internamente cada motor al confirmar o revertir, y cómo supervisa el DBA las transacciones en producción. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Este documento se apoya en temas anteriores sin repetirlos: el registro de transacciones (WAL / redo) y el undo en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y [S3D2](S3D2_ORACLE_ARQUITECTURA.md); la recuperación tras una caída y las condiciones de carrera en [S4D2](S4D2_INTEGRIDAD.md); la relación entre DDL y transacciones y el funcionamiento interno de `UPDATE` y `DELETE` en [S4D3](S4D3_DDL_DML.md); las restricciones diferibles en [S4D4](S4D4_RESTRICCIONES.md). El ajuste avanzado de concurrencia y bloqueos se estudiará más adelante en el plan.

---

## 1. Introducción

Una **transacción** es una secuencia de una o más operaciones sobre la base de datos que el motor trata como una **unidad lógica de trabajo indivisible**: o se aplican todas sus modificaciones, o no se aplica ninguna. Termina de una de dos formas:

- **Confirmación** (`COMMIT`): los cambios se vuelven permanentes y visibles para las demás sesiones.
- **Reversión** (`ROLLBACK`): los cambios se descartan y la base queda como si la transacción nunca hubiera existido.

El ejemplo clásico es una transferencia bancaria: debitar 100 de la cuenta A y acreditar 100 en la cuenta B son dos sentencias `UPDATE`, pero para el negocio son **una sola operación**. Si el sistema falla entre ambas, el dinero no puede desaparecer ni duplicarse.

Las transacciones son el mecanismo que permite que **muchas sesiones** trabajen **al mismo tiempo** sobre **los mismos datos**, en presencia de **fallos**, sin que los datos queden incoherentes. Para un DBA son centrales porque:

- Casi todos los problemas de **bloqueos**, esperas y *deadlocks* que se investigan en producción son problemas de transacciones (demasiado largas, abiertas sin actividad, en orden incorrecto).
- El **costo del `COMMIT`** (escritura forzada del registro de transacciones a disco) limita el rendimiento de los sistemas OLTP.
- Las transacciones largas tienen efectos sistémicos: hinchazón de tablas en PostgreSQL, crecimiento del undo y errores `ORA-01555` en Oracle, retraso de réplicas.
- Configuraciones como `synchronous_commit` o `COMMIT_WAIT` intercambian **durabilidad por velocidad**, una decisión que afecta al RPO estudiado en [S1D1](S1D1_ROLDBA.md).
- Los **niveles de aislamiento** determinan qué anomalías pueden aparecer en los datos; elegirlos mal produce errores de negocio difíciles de reproducir.

---

## 2. Fundamentos y conceptos

### 2.1. Las propiedades ACID

**ACID** resume las cuatro garantías que un RDBMS ofrece sobre cada transacción:

| Propiedad | Garantía | Mecanismo principal | Qué la rompe |
| --- | --- | --- | --- |
| **Atomicidad** (*Atomicity*) | Todo o nada | Información de deshacer (versiones de fila / undo) y registro de transacciones | Desactivar el registro (`NOLOGGING`, tablas `UNLOGGED`) en ciertos escenarios de recuperación |
| **Consistencia** (*Consistency*) | La transacción lleva la base de un estado válido a otro válido | Restricciones, triggers, lógica de la aplicación | Reglas de negocio no declaradas ni programadas |
| **Aislamiento** (*Isolation*) | Las transacciones concurrentes no interfieren entre sí de forma visible, según el nivel elegido | MVCC, bloqueos, detección de conflictos | Niveles de aislamiento débiles para la carga dada |
| **Durabilidad** (*Durability*) | Lo confirmado sobrevive a una caída | Escritura forzada del registro de transacciones en el `COMMIT` | `fsync = off`, commits asíncronos, almacenamiento que miente sobre sus escrituras |

Matices importantes:

- La **consistencia** es la única propiedad que depende en gran parte de quien diseña: el motor solo garantiza las reglas declaradas (ver [S4D2](S4D2_INTEGRIDAD.md), sección 2.6).
- El **aislamiento** no es absoluto: es un **espectro** configurable, y el aislamiento total (serializable) tiene un costo.
- La **durabilidad** depende de toda la pila: motor, sistema operativo, controladora y discos.

### 2.2. Inicio y fin de una transacción: modelos distintos

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Inicio | **Explícito** con `BEGIN` o `START TRANSACTION`. Sin él, cada sentencia es su propia transacción (*autocommit* implícito del servidor) | **Implícito**: la transacción empieza con la primera sentencia DML (o `SELECT ... FOR UPDATE`) tras el fin de la anterior. No existe `BEGIN` en SQL (sí en bloques PL/SQL, con otro significado) |
| Fin normal | `COMMIT` / `END`, o `ROLLBACK` / `ABORT` | `COMMIT` o `ROLLBACK` |
| Fin implícito | Al terminar la sentencia, si no había `BEGIN` | Antes y después de cada DDL (`COMMIT` implícito); al salir normalmente de algunas herramientas (`COMMIT` en SQL\*Plus por defecto); al perder la conexión (`ROLLBACK`) |
| Error durante la transacción | La transacción queda **abortada**: todo lo siguiente falla hasta `ROLLBACK` | Solo se revierte la sentencia fallida; la transacción continúa |

### 2.3. Autocommit: una propiedad del cliente

El **autocommit** es el modo en que cada sentencia se confirma automáticamente al terminar. Es importante entender que **casi siempre lo controla el cliente o el controlador** (*driver*), no el servidor:

| Cliente | Autocommit por defecto |
| --- | --- |
| `psql` (PostgreSQL) | Activado (`\set AUTOCOMMIT on`) |
| SQL\*Plus / SQLcl (Oracle) | Desactivado (`SET AUTOCOMMIT OFF`) |
| JDBC (cualquier motor) | Activado (`Connection.setAutoCommit(true)`) |
| Python `psycopg` | Desactivado: abre una transacción implícita con la primera sentencia |
| Python `python-oracledb` | Desactivado |

La misma aplicación puede comportarse de forma muy distinta según el controlador. Dos errores frecuentes:

- Con autocommit **activado**, una operación de varias sentencias **no es atómica**: si falla la segunda, la primera ya está confirmada.
- Con autocommit **desactivado** y sin `COMMIT` explícito, la sesión deja una **transacción abierta** que mantiene bloqueos y recursos indefinidamente.

### 2.4. Sentencias de control de transacciones (TCL)

| Sentencia | Función | PostgreSQL | Oracle |
| --- | --- | --- | --- |
| `BEGIN` / `START TRANSACTION` | Inicia una transacción explícita | Sí | No (inicio implícito) |
| `COMMIT` | Confirma | Sí | Sí |
| `ROLLBACK` | Revierte toda la transacción | Sí | Sí |
| `SAVEPOINT nombre` | Marca un punto intermedio | Sí | Sí |
| `ROLLBACK TO [SAVEPOINT] nombre` | Revierte hasta el punto, sin terminar la transacción | Sí | Sí |
| `RELEASE SAVEPOINT nombre` | Elimina el punto (sus cambios permanecen) | Sí | No (los savepoints se liberan al terminar la transacción) |
| `SET TRANSACTION` | Fija propiedades (aislamiento, solo lectura) | Sí, tras `BEGIN` | Sí, como primera sentencia de la transacción |

### 2.5. Concurrencia y anomalías

Cuando varias transacciones se ejecutan simultáneamente, pueden aparecer **anomalías**: resultados que no podrían producirse si las transacciones se ejecutaran una tras otra (en serie). El estándar SQL define tres, y la práctica añade otras:

| Anomalía | Descripción | Ejemplo |
| --- | --- | --- |
| **Lectura sucia** (*dirty read*) | Leer datos modificados por otra transacción **aún no confirmada** | T1 lee un saldo que T2 cambió y luego revirtió |
| **Lectura no repetible** (*non-repeatable read*) | Leer la misma fila dos veces y obtener valores distintos porque otra transacción la modificó y confirmó entre ambas lecturas | Un informe ve un precio al inicio y otro al final |
| **Lectura fantasma** (*phantom read*) | Repetir una consulta con condición y obtener **filas nuevas o desaparecidas** | Un recuento de pedidos cambia dentro de la misma transacción |
| **Actualización perdida** (*lost update*) | Dos transacciones leen un valor, lo modifican en la aplicación y escriben; la segunda sobrescribe la primera | Dos vendedores restan stock al mismo tiempo y solo se registra una venta |
| **Sesgo de escritura** (*write skew*) | Dos transacciones leen datos que se solapan, toman decisiones basadas en ellos y escriben filas **distintas**, rompiendo una regla que involucra a ambas | Dos médicos de guardia se dan de baja a la vez, cada uno creyendo que el otro sigue de guardia |
| **Anomalía de serialización** | Cualquier resultado que no corresponde a ningún orden en serie posible | Generalización de las anteriores |

### 2.6. Niveles de aislamiento

El estándar SQL define cuatro **niveles de aislamiento**, por las anomalías que **prohíben**:

| Nivel estándar | Lectura sucia | Lectura no repetible | Lectura fantasma |
| --- | --- | --- | --- |
| `READ UNCOMMITTED` | Permitida | Permitida | Permitida |
| `READ COMMITTED` | **No** | Permitida | Permitida |
| `REPEATABLE READ` | **No** | **No** | Permitida |
| `SERIALIZABLE` | **No** | **No** | **No** (y ninguna otra anomalía de serialización) |

El estándar define los **mínimos**: un motor puede ofrecer más garantías que las exigidas. Las implementaciones reales difieren:

| Nivel solicitado | PostgreSQL | Oracle Database |
| --- | --- | --- |
| `READ UNCOMMITTED` | Se acepta, pero se comporta como `READ COMMITTED` (nunca hay lecturas sucias) | No existe |
| `READ COMMITTED` | **Predeterminado.** Cada **sentencia** ve una instantánea al inicio de esa sentencia | **Predeterminado.** Igual: consistencia de lectura a nivel de sentencia |
| `REPEATABLE READ` | Aislamiento de instantánea (*snapshot isolation*): toda la transacción ve la instantánea de su primera sentencia. **No permite fantasmas** (más estricto que el estándar) | No existe con ese nombre |
| `SERIALIZABLE` | **Serializable real** mediante *Serializable Snapshot Isolation* (SSI, desde 9.1): detecta las dependencias peligrosas y aborta una transacción | Aislamiento de instantánea: toda la transacción ve una sola instantánea, pero **permite el sesgo de escritura**; no es serializable en sentido estricto |
| `READ ONLY` | `SET TRANSACTION READ ONLY` (combinable con cualquier nivel) | `SET TRANSACTION READ ONLY`: instantánea de transacción, sin escrituras |

Ninguno de los dos motores ofrece lecturas sucias: gracias a **MVCC** (*Multi-Version Concurrency Control*, control de concurrencia multiversión), un lector siempre puede obtener la última versión confirmada de una fila sin esperar al escritor.

---

## 3. Arquitectura y componentes

### 3.1. Identificación de transacciones y orden temporal

Cada motor necesita **identificar** cada transacción y **ordenar** los cambios en el tiempo:

#### PostgreSQL

- **XID** (*transaction ID*): entero de 32 bits asignado a una transacción **solo cuando escribe por primera vez**. Las transacciones de solo lectura usan un identificador virtual (*virtual XID*) y no consumen XID.
- Cada versión de fila guarda en su cabecera `xmin` (XID que la creó) y `xmax` (XID que la borró o bloqueó); ver [S4D3](S4D3_DDL_DML.md), sección 4.7.
- **`pg_xact`** (antes `pg_clog`): estructura en disco que registra, con 2 bits por XID, el estado de cada transacción: en progreso, confirmada, abortada o subconfirmada.
- **Instantánea** (*snapshot*): descripción de qué transacciones estaban confirmadas en un momento dado (XID mínimo activo, XID máximo y lista de XID en curso). Con ella, cada sesión decide qué versión de cada fila le es visible.

#### Oracle Database

- **SCN** (*System Change Number*): contador lógico creciente de toda la base de datos que marca cada confirmación. Es el "reloj" de Oracle: cada bloque, cada entrada de redo y cada confirmación llevan un SCN.
- **ID de transacción** (`XID`): formado por el número de segmento de undo, la ranura (*slot*) y un número de secuencia, que localiza la entrada de la transacción en la **tabla de transacciones** de la cabecera del segmento de undo.
- **ITL** (*Interested Transaction List*): lista en la cabecera de cada bloque de datos con las transacciones que tienen filas bloqueadas en él (ver [S4D3](S4D3_DDL_DML.md)).
- **Lectura consistente:** una consulta registra el SCN de su inicio y reconstruye, aplicando undo, cualquier bloque modificado después de ese SCN.

### 3.2. Componentes que intervienen en una transacción

| Componente | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Registro de cambios para rehacer | WAL (`pg_wal`), escrito por los backends y el *WAL writer* | Redo log buffer en la SGA, escrito a los redo logs por **LGWR** |
| Información para deshacer y leer versiones anteriores | Versiones antiguas de fila en la propia tabla | Segmentos de undo en el tablespace de undo |
| Estado de cada transacción | `pg_xact`, tabla de procesos en memoria compartida (`PGPROC`) | Tabla de transacciones en la cabecera de los segmentos de undo |
| Bloqueos de fila | En la propia tupla (`xmax` e indicadores), con estructuras auxiliares (*multixacts*) para bloqueos compartidos | Byte de bloqueo en la fila que apunta a la ITL del bloque |
| Bloqueos de objeto | Tabla de bloqueos en memoria compartida (`pg_locks`) | *Enqueues* (TM para tablas, TX para transacciones) |
| Limpieza de versiones | `VACUUM` / `autovacuum` | Automática, según `UNDO_RETENTION` |

### 3.3. Puntos de guardado (*savepoints*)

Un **savepoint** divide una transacción en partes que pueden revertirse por separado:

- **PostgreSQL:** cada savepoint crea una **subtransacción** con su propio XID (*subXID*), registrada en `pg_subtrans`. `ROLLBACK TO` marca la subtransacción como abortada. Es el mismo mecanismo que usan los bloques `EXCEPTION` de PL/pgSQL: cada bloque con manejador de excepciones abre una subtransacción implícita.
- **Oracle Database:** un savepoint es simplemente una **marca de posición en el undo** de la transacción. `ROLLBACK TO` aplica el undo generado después de esa marca y libera los bloqueos de fila adquiridos desde entonces.

Uso típico: procesar un lote de registros y, si uno falla, revertir solo ese registro sin perder el resto del trabajo de la transacción.

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre en un `COMMIT`

#### PostgreSQL

1. Si la transacción no escribió nada (sin XID), el `COMMIT` es prácticamente gratuito.
2. Se escribe en el WAL un **registro de confirmación** (*commit record*) con el XID.
3. Con `synchronous_commit = on` (predeterminado), el backend **espera** a que el WAL hasta ese registro esté **en disco** (`fsync`). Si hay réplicas síncronas configuradas, también espera su confirmación.
4. Se marca el XID como confirmado en `pg_xact`.
5. Se liberan los bloqueos y la transacción desaparece de la lista de transacciones activas: las nuevas instantáneas ya la ven como confirmada.
6. Se informa éxito al cliente.

Las páginas de datos modificadas **no** se escriben en el `COMMIT`: lo harán el *checkpointer* y el *background writer* más tarde. La durabilidad está garantizada por el WAL.

#### Oracle Database

1. Se asigna un **SCN de confirmación**.
2. Se actualiza la entrada de la transacción en la tabla de transacciones del segmento de undo, marcándola como confirmada.
3. El proceso **LGWR** escribe en los redo logs en línea el contenido del redo log buffer, incluido el registro de confirmación. La sesión espera esta escritura: es el evento de espera **`log file sync`**, el más característico del `COMMIT` en Oracle.
4. Se liberan los bloqueos de fila y de tabla.
5. Se informa éxito al cliente.
6. Los bloques modificados pueden conservar en su ITL la transacción sin marcar como confirmada; la siguiente sesión que lea el bloque lo "limpia" consultando la tabla de transacciones (**limpieza diferida**, *delayed block cleanout*).

En ambos motores, el costo del `COMMIT` es dominado por **una escritura síncrona al registro de transacciones**, independientemente del tamaño de la transacción. Por eso confirmar fila por fila en una carga masiva es muy lento, y por eso la latencia del almacenamiento del registro de transacciones es crítica en OLTP.

### 4.2. Qué ocurre en un `ROLLBACK`

- **PostgreSQL:** se marca el XID como **abortado** en `pg_xact` y se liberan los bloqueos. **No se deshace nada físicamente**: las versiones de fila creadas por la transacción quedan en la tabla, invisibles para todos porque su `xmin` está abortado, y `VACUUM` las eliminará. Por eso un `ROLLBACK` es casi instantáneo, sea cual sea el tamaño de la transacción, pero deja trabajo de limpieza.
- **Oracle Database:** se **aplica el undo** en orden inverso, restaurando cada fila y cada entrada de índice a su valor anterior (generando, a su vez, redo). Un `ROLLBACK` de una transacción que modificó millones de filas puede tardar **tanto o más** que la transacción original. Si la instancia cae durante una transacción grande, la reversión forma parte de la recuperación (el proceso **SMON** y la recuperación paralela de transacciones la completan con la base ya abierta).

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Costo del `COMMIT` | Escritura forzada del WAL | Escritura forzada del redo (`log file sync`) |
| Costo del `ROLLBACK` | Casi nulo en el momento; limpieza posterior por `VACUUM` | Proporcional al trabajo realizado; aplica undo |
| Diseño optimizado para | Ambos casos son baratos en el momento | Las confirmaciones (el caso habitual) |

### 4.3. Visibilidad: cómo se decide qué ve cada sentencia

En **`READ COMMITTED`**, en ambos motores:

1. Al comenzar **cada sentencia**, se toma una instantánea (PostgreSQL) o se registra el SCN actual (Oracle).
2. La sentencia ve todas las filas confirmadas antes de ese momento y **sus propios cambios** no confirmados.
3. No ve los cambios confirmados por otras transacciones **durante** su ejecución: una consulta que dura diez minutos devuelve un resultado consistente con su instante de inicio.

En **`REPEATABLE READ`** (PostgreSQL) o **`SERIALIZABLE`** (ambos), la instantánea se toma con la **primera sentencia de la transacción** y se usa en todas las siguientes.

Qué ocurre cuando una sentencia quiere **modificar** una fila que otra transacción modificó y confirmó después de su instantánea:

- **`READ COMMITTED`:** la sentencia espera (si la otra no ha terminado) y luego **vuelve a evaluar** la condición sobre la versión más reciente de la fila (PostgreSQL) o **reinicia** la sentencia completa con una instantánea nueva (Oracle, *write consistency*). El cambio se aplica sobre los datos actuales.
- **`REPEATABLE READ` / `SERIALIZABLE`:** la transacción **no puede** modificar una fila cuya versión actual no es la que ve; falla con un error de serialización (`could not serialize access due to concurrent update` en PostgreSQL, SQLSTATE `40001`; `ORA-08177: can't serialize access for this transaction` en Oracle). La aplicación debe **reintentar** la transacción completa.

### 4.4. Serializable en PostgreSQL: SSI

El nivel `SERIALIZABLE` de PostgreSQL añade al aislamiento de instantánea un mecanismo de **detección de conflictos de lectura-escritura**:

1. Cada transacción serializable registra qué datos **leyó**, mediante **bloqueos de predicado** (*SIRead locks*), que no bloquean a nadie: solo dejan constancia (visibles en `pg_locks` con modo `SIReadLock`).
2. Cuando una transacción escribe datos que otra serializable leyó, se registra una **dependencia** entre ambas.
3. Si se forma un patrón de dependencias que podría producir un resultado no serializable (dos dependencias consecutivas, la estructura "peligrosa" de SSI), el motor **aborta** una de las transacciones con SQLSTATE `40001`.

Resultado: con `SERIALIZABLE`, PostgreSQL garantiza que el resultado equivale a **alguna ejecución en serie**, incluido el caso del sesgo de escritura. El costo es memoria para los bloqueos de predicado, algunos falsos positivos (abortos innecesarios) y la obligación de **reintentar** en la aplicación.

### 4.5. Bloqueos de fila explícitos

Cuando la aplicación lee un dato para modificarlo después (el patrón que produce la **actualización perdida**), puede bloquear las filas al leerlas:

| Cláusula | PostgreSQL | Oracle Database |
| --- | --- | --- |
| `SELECT ... FOR UPDATE` | Bloqueo exclusivo de las filas leídas | Igual |
| `FOR NO KEY UPDATE` | Más débil: no impide insertar hijos que referencian la fila | No existe |
| `FOR SHARE` / `FOR KEY SHARE` | Bloqueos compartidos (impiden modificar, permiten otros compartidos) | No existe en `SELECT` |
| `NOWAIT` | Falla de inmediato si la fila está bloqueada | Igual (`ORA-00054`) |
| `SKIP LOCKED` | Omite las filas bloqueadas (útil para colas de trabajo); desde 9.5 | Igual; documentado desde 11g |
| `WAIT n` | No existe (se usa `lock_timeout`) | Espera hasta `n` segundos |

En Oracle, `SELECT ... FOR UPDATE` **inicia una transacción** (aunque no modifique nada) y los bloqueos se mantienen hasta el `COMMIT` o `ROLLBACK`.

### 4.6. Bloqueos mutuos (*deadlocks*)

Un **deadlock** ocurre cuando dos o más transacciones esperan recursos que tiene la otra, formando un ciclo:

```text
T1: bloquea la fila A          T2: bloquea la fila B
T1: pide la fila B -> espera   T2: pide la fila A -> espera   (ciclo)
```

Ninguna puede avanzar. Ambos motores lo detectan automáticamente:

- **PostgreSQL:** cuando una espera supera `deadlock_timeout` (1 segundo por defecto), el backend comprueba si hay un ciclo; si lo hay, **aborta una de las transacciones** con SQLSTATE `40P01` (`deadlock detected`). El log incluye las sentencias implicadas.
- **Oracle Database:** detecta el ciclo en pocos segundos y hace fallar **la sentencia** de una de las sesiones con `ORA-00060: deadlock detected while waiting for resource`. La transacción **no** se revierte completa: la aplicación debe decidir si revierte. Oracle escribe un **archivo de traza** con el grafo de esperas y lo anota en el *alert log*.

La prevención es responsabilidad del diseño de la aplicación: acceder a los recursos **siempre en el mismo orden**, mantener las transacciones cortas e indexar las claves foráneas (en Oracle, las claves foráneas sin índice son una causa clásica de deadlocks; ver [S4D2](S4D2_INTEGRIDAD.md)).

### 4.7. Agotamiento de identificadores de transacción (PostgreSQL)

El XID de PostgreSQL es de **32 bits** y se compara de forma **circular**: para cada transacción, unos 2 000 millones de XID están "en el pasado" y otros 2 000 millones "en el futuro". Si un XID antiguo quedara a más de esa distancia, las filas que creó parecerían pertenecer al futuro y **desaparecerían** de la vista: es el problema del **reinicio circular de XID** (*transaction ID wraparound*).

Para evitarlo, `VACUUM` **congela** (*freeze*) las filas antiguas, marcándolas como visibles para todos con independencia de su XID. `autovacuum` ejecuta un vacuum obligatorio de prevención cuando la edad de los XID de una tabla supera `autovacuum_freeze_max_age` (200 millones por defecto). Si nada lo impide y la edad sigue creciendo, PostgreSQL deja de asignar XID nuevos (rechaza escrituras) para proteger los datos.

Las causas típicas de que el congelamiento no avance son las **transacciones muy largas**, los **slots de replicación abandonados** y las **transacciones preparadas olvidadas**, porque impiden que `VACUUM` congele filas que todavía podrían necesitar. Oracle no tiene este problema: su SCN es de 48 bits (64 bits en versiones recientes) y crece sin reinicio circular, aunque existe un límite de crecimiento máximo del SCN por segundo que el DBA debe conocer en entornos con enlaces entre bases de datos.

### 4.8. Transacciones distribuidas y confirmación en dos fases

Cuando una transacción modifica datos en **varias bases de datos**, la atomicidad requiere un protocolo de **confirmación en dos fases** (*two-phase commit*, 2PC):

1. **Fase de preparación:** el coordinador pide a cada participante que se prepare; cada uno escribe en disco todo lo necesario para confirmar y responde que está listo.
2. **Fase de confirmación:** si todos están listos, el coordinador ordena confirmar; si alguno falla, ordena revertir.

- **PostgreSQL:** `PREPARE TRANSACTION 'id'` y `COMMIT PREPARED 'id'` / `ROLLBACK PREPARED 'id'`, usados por gestores de transacciones externos. Requiere `max_prepared_transactions > 0` (desactivado por defecto). Una transacción preparada **sobrevive a reinicios** y mantiene sus bloqueos hasta que alguien la resuelve; se consultan en `pg_prepared_xacts`.
- **Oracle Database:** las transacciones que modifican datos a través de **enlaces de base de datos** (*database links*) usan 2PC automáticamente. Si un participante falla entre fases, la transacción queda **dudosa** (*in-doubt*), visible en `DBA_2PC_PENDING`; el proceso **RECO** intenta resolverla automáticamente, y el DBA puede forzarla con `COMMIT FORCE` o `ROLLBACK FORCE`.

### 4.9. Transacciones autónomas

Una **transacción autónoma** es una transacción independiente que se inicia desde dentro de otra, se confirma o revierte por su cuenta y no se ve afectada por el resultado de la transacción que la llamó. Su uso clásico es el **registro de auditoría o de errores**: el registro debe quedar guardado aunque la operación principal se revierta.

- **Oracle Database:** `PRAGMA AUTONOMOUS_TRANSACTION` en un procedimiento, función o trigger PL/SQL.
- **PostgreSQL:** no tiene transacciones autónomas nativas. Se simulan abriendo una conexión separada (extensiones `dblink` o `pg_background`) o resolviendo el problema en la aplicación.

Desde PostgreSQL 11, los **procedimientos** (`CREATE PROCEDURE`, invocados con `CALL`) pueden ejecutar `COMMIT` y `ROLLBACK` internamente, lo que permite procesar por lotes dentro del servidor (ver [S4D3](S4D3_DDL_DML.md), sección 6.8). Las funciones no pueden hacerlo.

---

## 5. Conceptos técnicos importantes

### 5.1. Durabilidad configurable

Ambos motores permiten **relajar la durabilidad** del `COMMIT` para ganar rendimiento:

| Mecanismo | Efecto | Riesgo |
| --- | --- | --- |
| PostgreSQL `synchronous_commit = off` | El `COMMIT` responde sin esperar a que el WAL llegue al disco | Tras una caída pueden perderse las transacciones confirmadas en los últimos instantes (hasta unas 3 × `wal_writer_delay`); **no** corrompe la base |
| PostgreSQL `synchronous_commit` = `remote_apply`, `on`, `remote_write`, `local` | Distintos grados de espera a réplicas síncronas | Más espera a cambio de más garantías en la réplica |
| PostgreSQL `fsync = off` | Nunca fuerza escrituras a disco | **Corrupción** tras una caída; nunca en producción |
| Oracle `COMMIT WRITE NOWAIT` / parámetro `COMMIT_WAIT = NOWAIT` | No espera la escritura de LGWR | Pérdida de las últimas transacciones confirmadas tras una caída |
| Oracle `COMMIT WRITE BATCH` / `COMMIT_LOGGING = BATCH` | Agrupa escrituras de redo | Igual |

`synchronous_commit` puede fijarse **por transacción**: es razonable relajarlo para datos que pueden perderse (por ejemplo, registros de actividad web) y mantenerlo para transacciones de negocio. Esta decisión afecta directamente al **RPO**.

### 5.2. Transacciones largas e inactivas

Una transacción **larga** o **abierta sin actividad** es uno de los problemas más dañinos y comunes en producción:

| Efecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Bloqueos retenidos | Sí: filas y objetos bloqueados hasta el fin | Sí |
| Limpieza de versiones | **Bloquea `VACUUM`** en toda la base (su instantánea retiene el *xmin* global): hinchazón generalizada | Retiene su undo; otras consultas largas pueden sufrir `ORA-01555` si el undo es insuficiente |
| Congelamiento de XID | Lo impide (riesgo de *wraparound*) | No aplica |
| DDL | Las sentencias DDL sobre los objetos que usó quedan esperando, y con ellas la cola de bloqueos (ver [S4D3](S4D3_DDL_DML.md)) | El DDL falla con `ORA-00054` |
| Reversión | Instantánea | Lenta si hizo mucho trabajo |

Estado típico en PostgreSQL: **`idle in transaction`**, una sesión que ejecutó `BEGIN` (explícito o implícito por el controlador) y luego no hizo nada más, a menudo porque la aplicación espera una acción del usuario o un servicio externo **con la transacción abierta**.

Mecanismos de protección:

- **PostgreSQL:** `idle_in_transaction_session_timeout` (cierra sesiones inactivas dentro de una transacción), `statement_timeout` (limita cada sentencia), `transaction_timeout` (limita la transacción completa, desde la versión 17), `lock_timeout` (limita las esperas de bloqueo).
- **Oracle Database:** perfiles de usuario (`IDLE_TIME`), **Resource Manager** con directivas como `MAX_IDLE_BLOCKER_TIME` (desconecta sesiones inactivas que bloquean a otras). Oracle 23ai incorpora la **reversión automática de transacciones de baja prioridad** que bloquean a otras de mayor prioridad (*priority transactions*); su disponibilidad depende de la versión.

### 5.3. Reintentos: parte del diseño, no un caso raro

Con niveles de aislamiento altos y con deadlocks, **que una transacción falle no es un error del sistema**: es el mecanismo de seguridad funcionando. La aplicación debe:

- Reconocer los errores **reintentables**: SQLSTATE `40001` (fallo de serialización) y `40P01` (deadlock) en PostgreSQL; `ORA-08177` y `ORA-00060` en Oracle.
- **Repetir la transacción completa** desde el principio (no solo la sentencia fallida), porque las lecturas anteriores pueden ya no ser válidas.
- Limitar el número de reintentos y espaciar los intentos.

### 5.4. Prevenir la actualización perdida

El patrón "leer, calcular en la aplicación, escribir" pierde actualizaciones en `READ COMMITTED`. Soluciones, de más simple a más compleja:

1. **Actualización atómica en SQL:** `UPDATE producto SET stock = stock - 1 WHERE id = 7` en lugar de leer el stock y escribir el resultado. El motor serializa las actualizaciones de la misma fila.
2. **Bloqueo pesimista:** `SELECT ... FOR UPDATE` al leer.
3. **Bloqueo optimista:** una columna de **versión** que se comprueba al escribir (`UPDATE ... SET version = version + 1 WHERE id = 7 AND version = 12`); si no se actualiza ninguna fila, otro proceso modificó el dato y hay que reintentar. Muy usado por los ORM.
4. **Aislamiento más alto:** `REPEATABLE READ` o `SERIALIZABLE` con reintentos.

### 5.5. Transacciones de solo lectura

Declarar una transacción como **`READ ONLY`**:

- Impide modificaciones accidentales.
- En **Oracle**, ofrece una instantánea consistente de toda la transacción (útil para informes de varias consultas que deben cuadrar entre sí).
- En **PostgreSQL**, con `SERIALIZABLE READ ONLY DEFERRABLE`, la transacción espera un momento seguro para empezar y después **no puede fallar** por serialización ni genera sobrecarga SSI: ideal para informes y backups lógicos largos.
- Es obligatorio en **réplicas de solo lectura** (*hot standby* en PostgreSQL, Active Data Guard en Oracle).

---

## 6. Ejemplos ilustrativos

### 6.1. Una transferencia atómica

```sql
-- PostgreSQL
BEGIN;
UPDATE cuenta SET saldo = saldo - 100 WHERE cuenta_id = 'A' AND saldo >= 100;
UPDATE cuenta SET saldo = saldo + 100 WHERE cuenta_id = 'B';
COMMIT;
```

```sql
-- Oracle: la transacción empieza implícitamente con el primer UPDATE
UPDATE cuenta SET saldo = saldo - 100 WHERE cuenta_id = 'A' AND saldo >= 100;
UPDATE cuenta SET saldo = saldo + 100 WHERE cuenta_id = 'B';
COMMIT;
```

La condición `saldo >= 100` dentro del `UPDATE` evita el patrón leer-y-escribir; la aplicación debe comprobar que el primer `UPDATE` afectó a **una fila** antes de continuar, y revertir si no fue así.

### 6.2. Comportamiento ante un error dentro de la transacción

```sql
-- PostgreSQL
BEGIN;
INSERT INTO pedido (pedido_id, estado) VALUES (1, 'NUEVO');
INSERT INTO pedido (pedido_id, estado) VALUES (1, 'NUEVO');  -- ERROR: duplicate key
INSERT INTO pedido (pedido_id, estado) VALUES (2, 'NUEVO');
-- ERROR: current transaction is aborted, commands ignored until end of transaction block
COMMIT;   -- responde ROLLBACK: no se guarda nada
```

```sql
-- Oracle
INSERT INTO pedido (pedido_id, estado) VALUES (1, 'NUEVO');
INSERT INTO pedido (pedido_id, estado) VALUES (1, 'NUEVO');  -- ORA-00001
INSERT INTO pedido (pedido_id, estado) VALUES (2, 'NUEVO');  -- se ejecuta
COMMIT;   -- se guardan los pedidos 1 y 2
```

La misma secuencia produce resultados distintos. Es una de las diferencias que más afecta a la migración de código entre motores.

### 6.3. Savepoints para aislar un error

```sql
-- PostgreSQL
BEGIN;
INSERT INTO pedido (pedido_id, estado) VALUES (1, 'NUEVO');
SAVEPOINT antes_del_2;
INSERT INTO pedido (pedido_id, estado) VALUES (1, 'NUEVO');  -- falla
ROLLBACK TO SAVEPOINT antes_del_2;                           -- la transacción vuelve a ser utilizable
INSERT INTO pedido (pedido_id, estado) VALUES (2, 'NUEVO');
COMMIT;   -- se guardan los pedidos 1 y 2
```

Muchos controladores y herramientas de PostgreSQL (por ejemplo, `psql` con `ON_ERROR_ROLLBACK`) crean automáticamente un savepoint antes de cada sentencia para imitar el comportamiento de Oracle. Cada savepoint es una subtransacción: abusar de ellos en transacciones con miles de sentencias tiene costo de rendimiento (cuando una sesión supera **64 subtransacciones** abiertas, la información se desborda de la memoria compartida a `pg_subtrans`, con un impacto que se nota especialmente en las réplicas).

### 6.4. Fijar el nivel de aislamiento

```sql
-- PostgreSQL
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- ...
COMMIT;

-- Nivel predeterminado de la sesión o de un usuario
SET default_transaction_isolation = 'repeatable read';
ALTER ROLE informes SET default_transaction_isolation = 'repeatable read';
```

```sql
-- Oracle: primera sentencia de la transacción
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- Para toda la sesión
ALTER SESSION SET ISOLATION_LEVEL = SERIALIZABLE;

-- Instantánea de solo lectura para un informe de varias consultas
SET TRANSACTION READ ONLY;
```

### 6.5. Sesgo de escritura y la diferencia entre `SERIALIZABLE` de cada motor

Regla de negocio: siempre debe haber al menos un médico de guardia. Hay dos de guardia.

```sql
-- Sesión 1 y Sesión 2, simultáneamente, en nivel SERIALIZABLE
SELECT count(*) FROM guardia WHERE turno = 'noche' AND activo;  -- ambas ven 2
UPDATE guardia SET activo = false WHERE medico = 'Ana';    -- Sesión 1
UPDATE guardia SET activo = false WHERE medico = 'Luis';   -- Sesión 2
COMMIT;                                                     -- ambas
```

- **Oracle `SERIALIZABLE`:** ambas confirman (modificaron filas distintas, sin conflicto de escritura). Resultado: **nadie de guardia**.
- **PostgreSQL `SERIALIZABLE`:** SSI detecta que cada transacción leyó lo que la otra escribió; una confirma y la otra falla con SQLSTATE `40001`. Al reintentar, ve 1 médico y la aplicación puede rechazar la baja.

En Oracle, o en PostgreSQL con niveles inferiores, la solución es bloquear explícitamente las filas leídas (`SELECT ... FOR UPDATE`) o materializar el conflicto en una fila común.

### 6.6. Cola de trabajo con `SKIP LOCKED`

```sql
-- Válido conceptualmente en PostgreSQL y en Oracle
-- Varios procesos trabajadores toman tareas pendientes sin bloquearse entre sí
SELECT tarea_id, payload
FROM   tarea
WHERE  estado = 'PENDIENTE'
ORDER  BY tarea_id
FETCH FIRST 10 ROWS ONLY
FOR UPDATE SKIP LOCKED;
```

Cada trabajador obtiene un lote distinto: las filas ya bloqueadas por otro trabajador se omiten en lugar de provocar una espera. (En Oracle, la combinación de `FETCH FIRST` con `FOR UPDATE` tiene restricciones según la versión; la forma clásica usa un cursor PL/SQL que procesa las filas con `SKIP LOCKED`.)

### 6.7. Supervisar transacciones en curso

```sql
-- PostgreSQL: transacciones abiertas, ordenadas por antigüedad
SELECT pid, usename, application_name, state,
       now() - xact_start  AS duracion_transaccion,
       now() - state_change AS tiempo_en_estado,
       backend_xid, backend_xmin,
       left(query, 60)      AS ultima_sentencia
FROM   pg_stat_activity
WHERE  xact_start IS NOT NULL
ORDER  BY xact_start;

-- Quién bloquea a quién
SELECT pid, pg_blocking_pids(pid) AS bloqueado_por, wait_event_type, left(query, 60)
FROM   pg_stat_activity
WHERE  cardinality(pg_blocking_pids(pid)) > 0;
```

```sql
-- Oracle: transacciones activas con su sesión y volumen de undo
SELECT s.sid, s.serial#, s.username, s.status, s.program,
       t.start_time, t.used_ublk AS bloques_undo, t.used_urec AS registros_undo
FROM   v$transaction t
JOIN   v$session     s ON s.saddr = t.ses_addr
ORDER  BY t.start_time;

-- Sesiones bloqueadas y su bloqueador
SELECT sid, serial#, username, blocking_session, event, seconds_in_wait
FROM   v$session
WHERE  blocking_session IS NOT NULL;
```

En PostgreSQL, `backend_xmin` antiguo identifica la sesión que impide a `VACUUM` limpiar; en Oracle, `used_urec` permite estimar cuánto tardaría en revertirse una transacción antes de decidir terminarla.

### 6.8. Protección contra transacciones abandonadas (PostgreSQL)

```ini
# postgresql.conf (o ALTER ROLE ... SET para usuarios concretos)
idle_in_transaction_session_timeout = '5min'
statement_timeout = '0'            # sin límite global; se fija por rol o por aplicación
transaction_timeout = '0'          # PostgreSQL 17+
lock_timeout = '0'
deadlock_timeout = '1s'
```

Los límites globales demasiado agresivos pueden cortar procesos legítimos (backups lógicos, mantenimiento); lo habitual es fijarlos **por rol** según el tipo de carga.

### 6.9. Edad de los XID (PostgreSQL)

```sql
SELECT datname, age(datfrozenxid) AS edad_xid,
       round(100.0 * age(datfrozenxid) / 2000000000, 1) AS porcentaje_hacia_limite
FROM   pg_database
ORDER  BY 2 DESC;
```

Es una de las métricas que todo monitoreo de PostgreSQL debe alertar mucho antes de acercarse al límite.

---

## 7. Enfoque profesional DBA

- **Conocer el modelo transaccional de cada motor y de cada cliente:** inicio implícito en Oracle frente a `BEGIN` en PostgreSQL, autocommit del controlador, comportamiento ante errores. Muchos incidentes de "datos que no se guardaron" o "datos que no deberían estar" nacen aquí.
- **Supervisar transacciones largas e inactivas:** alertas sobre `xact_start` antiguo, sesiones `idle in transaction`, `backend_xmin` retenido (PostgreSQL) y transacciones con mucho undo (Oracle). Definir con desarrollo cuánto puede durar una transacción en cada sistema.
- **Configurar límites de tiempo** por rol o por servicio (`idle_in_transaction_session_timeout`, `statement_timeout`, `transaction_timeout`, `lock_timeout`; perfiles y Resource Manager en Oracle).
- **Diagnosticar bloqueos y deadlocks:** identificar la sesión bloqueadora raíz, su sentencia y su aplicación antes de terminarla; analizar las trazas de deadlock (Oracle) o el log (PostgreSQL) para corregir el **orden de acceso** en la aplicación, no solo el síntoma.
- **Decidir antes de terminar una sesión:** en Oracle, terminar una transacción enorme provoca una reversión que puede durar horas y mantiene sus bloqueos mientras tanto; en PostgreSQL la reversión es instantánea.
- **Vigilar la edad de los XID** en PostgreSQL y las causas que impiden el congelamiento (transacciones largas, slots de replicación, transacciones preparadas).
- **Gobernar las transacciones distribuidas:** activar `max_prepared_transactions` solo si se usa un gestor de transacciones, y vigilar `pg_prepared_xacts`; en Oracle, resolver las transacciones dudosas de `DBA_2PC_PENDING`.
- **Acordar la durabilidad con negocio:** documentar dónde se usa `synchronous_commit = off` o `COMMIT WRITE NOWAIT`, y su efecto en el RPO.
- **Medir el costo del `COMMIT`:** la latencia del almacenamiento del WAL o del redo (evento `log file sync` en Oracle; esperas de `WALSync`/`WALWrite` en PostgreSQL) es un indicador clave del rendimiento OLTP.
- **Asesorar a desarrollo:** transacciones cortas, sin esperas externas dentro de ellas, actualizaciones atómicas en SQL, bloqueos explícitos o versiones para evitar actualizaciones perdidas, y lógica de reintento para los errores de serialización y deadlock.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Autocommit activado en operaciones de varias sentencias | Operaciones parcialmente aplicadas | Transacciones explícitas en la aplicación |
| Autocommit desactivado sin `COMMIT` | Transacciones abiertas indefinidamente | Gestión de transacciones en el código; límites de inactividad |
| Sesiones `idle in transaction` (PostgreSQL) | Hinchazón generalizada, bloqueos, riesgo de *wraparound* | `idle_in_transaction_session_timeout` y monitoreo |
| Transacción esperando a un usuario o a un servicio externo | Bloqueos retenidos durante segundos o minutos | Nunca mantener la transacción abierta durante esperas externas |
| `COMMIT` fila a fila en cargas masivas | Una escritura síncrona por fila: carga muy lenta | Confirmar por lotes |
| Transacción única para millones de filas | Undo enorme (Oracle), bloqueo de `VACUUM` (PostgreSQL), reversión larga | Lotes con confirmación intermedia y reanudación |
| Código migrado de Oracle a PostgreSQL | Errores que abortan toda la transacción | Savepoints o rediseño del manejo de errores |
| Muchos savepoints o bloques `EXCEPTION` (PostgreSQL) | Desbordamiento de subtransacciones y degradación, sobre todo en réplicas | Limitar subtransacciones por transacción |
| `SERIALIZABLE` de Oracle considerado serializable estricto | Sesgo de escritura no detectado | Bloqueos explícitos para reglas entre filas |
| `SERIALIZABLE` / `REPEATABLE READ` sin reintentos en la aplicación | Errores visibles al usuario | Reintento de la transacción completa |
| Patrón leer-calcular-escribir en `READ COMMITTED` | Actualizaciones perdidas | Actualización atómica, `FOR UPDATE` o versión optimista |
| Acceso a recursos en orden distinto | Deadlocks | Orden de acceso consistente; claves foráneas indexadas |
| Terminar una transacción grande en Oracle | Reversión larga con bloqueos retenidos | Estimar con `used_urec` antes de terminar |
| `synchronous_commit = off` / `COMMIT WRITE NOWAIT` | Pérdida de transacciones confirmadas tras una caída | Solo para datos cuyo RPO lo permita |
| Transacciones preparadas olvidadas (PostgreSQL) o dudosas (Oracle) | Bloqueos permanentes; en PostgreSQL, bloqueo del congelamiento de XID | Monitoreo de `pg_prepared_xacts` y `DBA_2PC_PENDING` |
| Edad de XID creciente (PostgreSQL) | Parada de escrituras por protección ante *wraparound* | Alertas y eliminación de las causas |
| Necesidad de transacciones autónomas en PostgreSQL | No existen de forma nativa | Conexión separada o rediseño |

---

## 9. Resumen conceptual

- Una **transacción** es una unidad de trabajo indivisible que termina en `COMMIT` (cambios permanentes) o `ROLLBACK` (cambios descartados).
- **ACID:** atomicidad (todo o nada), consistencia (de un estado válido a otro, según las reglas declaradas), aislamiento (configurable por niveles) y durabilidad (lo confirmado sobrevive a una caída).
- **Oracle** inicia las transacciones implícitamente con el primer DML y confirma implícitamente con cada DDL; **PostgreSQL** necesita `BEGIN` para agrupar sentencias y, sin él, confirma cada sentencia.
- El **autocommit** lo decide normalmente el **cliente o el controlador**, no el servidor.
- Ante un error, **Oracle** revierte solo la sentencia; **PostgreSQL** aborta la transacción completa, salvo que se use un **savepoint**.
- Anomalías: lectura sucia, no repetible, fantasma, actualización perdida, sesgo de escritura. Los **niveles de aislamiento** definen cuáles se permiten.
- Ambos motores usan **`READ COMMITTED`** por defecto, con consistencia a nivel de sentencia, y **nunca** permiten lecturas sucias.
- El `SERIALIZABLE` de **PostgreSQL** (SSI) es serializable real; el de **Oracle** es aislamiento de instantánea y permite el sesgo de escritura.
- El costo del **`COMMIT`** es una escritura síncrona al registro de transacciones; el `ROLLBACK` es casi instantáneo en PostgreSQL y proporcional al trabajo en Oracle.
- PostgreSQL identifica transacciones con **XID de 32 bits** que deben congelarse para evitar el *wraparound*; Oracle ordena los cambios con el **SCN**.
- Los **deadlocks** se detectan automáticamente; se previenen con un orden de acceso consistente y transacciones cortas.
- Las **transacciones largas o inactivas** son una de las causas más frecuentes de problemas en producción; el DBA las monitorea y limita.
- Los errores de serialización y deadlock son **reintentables**: la aplicación debe repetir la transacción completa.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Transactions (tutorial)](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL — Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)
- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL — Transaction Processing (internals: XID, subtransacciones, 2PC)](https://www.postgresql.org/docs/current/transactions.html)
- [PostgreSQL — BEGIN](https://www.postgresql.org/docs/current/sql-begin.html), [COMMIT](https://www.postgresql.org/docs/current/sql-commit.html), [ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html), [SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html), [SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- [PostgreSQL — SELECT: The Locking Clause](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [PostgreSQL — PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [PostgreSQL — Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
- [PostgreSQL — Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [PostgreSQL — Client Connection Defaults (timeouts, aislamiento por defecto)](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — Monitoring: `pg_stat_activity`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)
- [Ports, D. R. K. y Grittner, K. — Serializable Snapshot Isolation in PostgreSQL (VLDB 2012)](https://vldb.org/pvldb/vol5/p1850_danrkports_vldb2012.pdf)

### Oracle Database

- [Oracle Database 19c — Concepts: Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Concepts: Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — SQL Language Reference: COMMIT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/COMMIT.html)
- [Oracle Database 19c — SQL Language Reference: SET TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SET-TRANSACTION.html)
- [Oracle Database 19c — SQL Language Reference: SAVEPOINT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SAVEPOINT.html)
- [Oracle Database 19c — SQL Language Reference: SELECT (`for_update_clause`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
- [Oracle Database 19c — Development Guide: SQL Processing for Application Developers (control de transacciones)](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/sql-processing-for-application-developers.html)
- [Oracle Database 19c — PL/SQL Language Reference: AUTONOMOUS_TRANSACTION Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/AUTONOMOUS_TRANSACTION-pragma.html)
- [Oracle Database 19c — Administrator's Guide: Managing Distributed Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-distributed-transactions.html)
- [Oracle Database 19c — Reference: `V$TRANSACTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-TRANSACTION.html)
- [Oracle Database 19c — Reference: `COMMIT_WAIT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/COMMIT_WAIT.html)
- [Oracle Database 23ai — Administrator's Guide: Managing Transactions (priority transactions)](https://docs.oracle.com/en/database/oracle/oracle-database/23/admin/)

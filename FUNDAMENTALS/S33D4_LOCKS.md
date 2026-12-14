# Bloqueos (*enqueues*) en Oracle por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** los conceptos de bloqueo y deadlock, los *enqueues* `TX` y `TM`, el bloqueo de fila en el bloque, las claves foráneas sin índice, el diagnóstico de cadenas de bloqueo y las novedades de 23ai se estudiaron en [S11D5](S11D5_LOCKS_DEADLOCKS.md); la ITL y el byte de bloqueo, en [S33D1](S33D1_UNDO_INTERNALS.md) (sección 2.4); los bloqueos y *pins* de la *library cache*, en [S31D3](S31D3_SHARED_POOL.md) (sección 3.3). Este documento estudia el **gestor de *enqueues*** como mecanismo: los **recursos** (tipo, ID1, ID2) y su tabla *hash*; las estructuras de **bloqueo** y las colas de **propietarios**, **convertidores** y **esperas**; los **modos** (de 1 a 6) y su matriz de compatibilidad; los **tipos de *enqueue*** más relevantes y su significado; los **submodos** de `TX` que aparecen en los eventos de espera; la **decodificación** de los parámetros de espera; los **bloqueos DDL** frente a los DML; la **detección de deadlocks** y la lectura del **grafo** en la traza; las vistas `V$LOCK`, `V$ENQUEUE_STATISTICS` y `DBA_DML/DDL_LOCKS`; y los *enqueues* **globales** en RAC. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Oracle tiene varios mecanismos de sincronización con propósitos distintos ([S31D1](S31D1_SGA_PROFUNDA.md), sección 3.1):

| Mecanismo | Duración | Ordenado (cola) | Uso |
| --- | --- | --- | --- |
| *Latch*, *mutex* | Microsegundos | No | Estructuras de memoria ([S33D5](S33D5_LATCHES_WAITS.md)) |
| ***Enqueue*** | De milisegundos a horas | **Sí** (FIFO con conversión) | Objetos de la base: filas, tablas, secuencias, archivo de control, espacio... |
| Bloqueos de la *library cache* | Mientras se usa el objeto | — | Cursores y objetos compilados |

Los ***enqueues*** son los bloqueos "de verdad" de la base: protegen recursos durante el tiempo que haga falta (por ejemplo, hasta el fin de una transacción) y **ordenan** a los que esperan. La mayoría de las esperas de aplicación (`enq: TX - row lock contention`, `enq: TM - contention`) y muchas de configuración (`enq: HW`, `enq: SQ`, `enq: CF`) son *enqueues*. Interpretarlos bien exige conocer su estructura, sus modos y sus tipos.

---

## 2. Fundamentos y conceptos

### 2.1. Recursos y estructuras

| Elemento | Detalle |
| --- | --- |
| **Recurso** | Identificado por **tipo** (dos letras: `TX`, `TM`, `HW`...) e identificadores **ID1** e **ID2** cuyo significado depende del tipo (por ejemplo, para `TM`: ID1 = número de objeto) |
| Tabla *hash* de recursos | Localiza el recurso; protegida por *latches* (`enqueue hash chains`) |
| **Bloqueo** (*lock*) | Estructura que asocia una sesión a un recurso con un **modo** |
| Colas del recurso | **Propietarios** (*owners*): tienen el bloqueo; **convertidores** (*converters*): lo tienen en un modo y piden uno más fuerte (tienen prioridad); **esperas** (*waiters*): lo piden por primera vez |
| Orden | Las peticiones se atienden en orden FIFO (primero convertidores): una petición compatible con el propietario **puede tener que esperar** si hay otra incompatible esperando delante |
| Límites | `DML_LOCKS` (bloqueos `TM`), `ENQUEUE_RESOURCES` (histórico), dimensionados automáticamente |

### 2.2. Modos y compatibilidad

| Modo | Nombre | Abreviatura | Uso típico |
| --- | --- | --- | --- |
| 0 | — | — | Ninguno |
| 1 | Nulo | NL | Mantener una referencia |
| **2** | Fila compartida / subcompartido | **RS / SS** | `SELECT ... FOR UPDATE` (versiones antiguas), bloqueos sobre tablas padre por claves foráneas |
| **3** | Fila exclusiva / subexclusivo | **RX / SX** | **DML** (`INSERT`, `UPDATE`, `DELETE`, `MERGE`) y `SELECT FOR UPDATE` |
| **4** | Compartido | **S** | `LOCK TABLE ... IN SHARE MODE`; tabla hija sin índice en la clave foránea (versiones antiguas) |
| 5 | Compartido fila exclusiva | SRX / SSX | `LOCK TABLE ... IN SHARE ROW EXCLUSIVE MODE`; claves foráneas sin índice al borrar del padre |
| **6** | Exclusivo | **X** | `TX` del propietario de una transacción; DDL (`TM` en modo 6) |

| Pedido \ Tenido | RS (2) | RX (3) | S (4) | SRX (5) | X (6) |
| --- | --- | --- | --- | --- | --- |
| **RS (2)** | ✓ | ✓ | ✓ | ✓ | ✗ |
| **RX (3)** | ✓ | ✓ | ✗ | ✗ | ✗ |
| **S (4)** | ✓ | ✗ | ✓ | ✗ | ✗ |
| **SRX (5)** | ✓ | ✗ | ✗ | ✗ | ✗ |
| **X (6)** | ✗ | ✗ | ✗ | ✗ | ✗ |

### 2.3. `TX` y `TM` en detalle

| *Enqueue* | Recurso | Quién lo toma | Esperas |
| --- | --- | --- | --- |
| **`TX`** (transacción) | ID1 = segmento de *undo* (USN) × 2¹⁶ + *slot*; ID2 = secuencia: es decir, el **XID** | La transacción, en **modo 6**, desde su primer cambio hasta el fin | Otra sesión que necesita esperar a esa transacción pide `TX` en **modo 6** (fila bloqueada, entrada de índice en conflicto) o **modo 4** (ITL, índice único con inserción concurrente del mismo valor, transacción preparada...) |
| **`TM`** (DML sobre tabla) | ID1 = número de **objeto** (tabla o partición) | Cada DML toma `TM` en modo 3 sobre la tabla (y particiones afectadas); DDL en modo 6 | DDL que espera a DML en curso; DML que espera a DDL; claves foráneas sin índice |

No existe un *enqueue* por fila: el bloqueo de fila está en el **bloque** (byte de bloqueo + ITL); quien espera una fila espera al **`TX` de la transacción** que la tiene ([S33D1](S33D1_UNDO_INTERNALS.md)).

### 2.4. Submodos de `TX` en los eventos de espera

| Evento | Significado | Causa típica |
| --- | --- | --- |
| **`enq: TX - row lock contention`** | Esperar a que termine la transacción que tiene la **fila** (modo 6), o, con modo 4, inserción del **mismo valor** en un índice único por otra transacción en curso | Concurrencia sobre las mismas filas; transacciones largas; filas calientes |
| **`enq: TX - index contention`** | Esperar a que otra transacción termine una **división de bloque** de índice | Inserciones muy concurrentes en índices con claves crecientes ([S31D2](S31D2_BUFFER_CACHE.md), sección 4.1) |
| **`enq: TX - allocate ITL entry`** | No hay entrada de ITL libre en el bloque ni espacio para crearla | `INITRANS` bajo con bloques llenos y mucha concurrencia por bloque |
| `enq: TX - contention` | Otras esperas sobre `TX` (por ejemplo, transacciones distribuidas o preparadas, ciertos casos de `SELECT FOR UPDATE`) | Diversas |

### 2.5. Otros tipos de *enqueue* importantes

| Tipo | Recurso | Espera típica | Causa / acción |
| --- | --- | --- | --- |
| **`HW`** | *High-water mark* de un segmento | `enq: HW - contention` | Inserciones concurrentes que amplían el mismo segmento (especialmente LOB): extensiones mayores, particionado |
| **`SQ`** | Secuencia | `enq: SQ - contention` | Secuencia con `CACHE` pequeño y mucho uso: aumentar `CACHE` |
| **`CF`** | Archivo de control | `enq: CF - contention` | Muchas operaciones que escriben en el archivo de control ([S20D3](S20D3_CONTROL_FILES.md), sección 3.1) |
| **`KO`** | *Checkpoint* rápido de objeto | `enq: KO - fast object checkpoint` | Lecturas directas y `TRUNCATE`/`DROP` que necesitan escribir los bloques sucios del objeto ([S31D2](S31D2_BUFFER_CACHE.md), sección 3.4) |
| `RO` | Reutilización de objetos | `enq: RO - fast object reuse` | `TRUNCATE`/`DROP` (invalidar búferes) |
| **`US`** | Segmento de *undo* | `enq: US - contention` | Puesta en línea de segmentos ([S33D1](S33D1_UNDO_INTERNALS.md), sección 4.2) |
| `TS` | Segmento temporal / tablespace | `enq: TS - contention` | Asignación de temporal |
| `UL` | Bloqueos de usuario | `enq: UL - contention` | `DBMS_LOCK` (bloqueos de aplicación) |
| `JQ` | Cola de trabajos | — | Scheduler |
| `CI` | Invocación entre instancias | `enq: CI - contention` | Coordinación de procesos de fondo |
| `FB` | Formateo de bloques | `enq: FB - contention` | Inserciones concurrentes que formatean bloques nuevos |
| `TT`, `ST` (histórico) | Tablespaces, transacciones de espacio | — | — |

`V$LOCK_TYPE` describe todos los tipos y el significado de ID1 e ID2.

### 2.6. Bloqueos DDL (de diccionario)

| Tipo | Detalle |
| --- | --- |
| Bloqueo DDL exclusivo | Durante un DDL sobre un objeto (impide otros DDL y el uso que requiera estructura estable) |
| Bloqueo DDL compartido | Mientras se compila un objeto que depende de otros |
| Bloqueos de análisis (*breakable parse locks*) | Referencias de cursores a objetos: se "rompen" con DDL (invalidando los cursores) |
| Implementación | Mediante bloqueos y *pins* de la *library cache* ([S31D3](S31D3_SHARED_POOL.md)) más `TM` |
| `DDL_LOCK_TIMEOUT` | Cuántos segundos espera un DDL antes de `ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired` ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| Vistas | `DBA_DDL_LOCKS`, `DBA_DML_LOCKS` (creadas por `catblock.sql`) |

---

## 3. Arquitectura y componentes

### 3.1. Vistas de bloqueos

| Vista | Contenido |
| --- | --- |
| **`V$LOCK`** | Bloqueos tenidos y pedidos: `SID`, `TYPE`, `ID1`, `ID2`, **`LMODE`** (modo tenido), **`REQUEST`** (modo pedido), `CTIME` (segundos en el modo actual), **`BLOCK`** (1 si bloquea a otro) |
| `V$LOCKED_OBJECT` | Objetos con bloqueos `TM` y la sesión |
| `V$SESSION` | `BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION`, `EVENT`, `ROW_WAIT_OBJ#`, `ROW_WAIT_FILE#`, `ROW_WAIT_BLOCK#`, `ROW_WAIT_ROW#` (la fila esperada) |
| `V$ENQUEUE_STATISTICS` | Por tipo y motivo (`REQ_REASON`): peticiones, esperas, tiempo |
| `V$ENQUEUE_STAT` | Resumen por tipo |
| `V$LOCK_TYPE` | Descripción de los tipos |
| `DBA_BLOCKERS`, `DBA_WAITERS` | Bloqueadores y esperas (vistas de `catblock.sql`) |
| `V$WAIT_CHAINS` | Cadenas de espera detectadas por el *hang manager* |

### 3.2. Decodificación de los parámetros de espera

Para los eventos `enq: XX - ...`:

| Parámetro | Contenido |
| --- | --- |
| **`P1`** | `name|mode`: las dos letras del tipo codificadas y el **modo** pedido en los bits bajos (`BITAND(P1, 65535)`) |
| `P2` | ID1 del recurso |
| `P3` | ID2 del recurso |

```sql
SELECT sid, event,
       CHR(BITAND(p1, -16777216) / 16777215) || CHR(BITAND(p1, 16711680) / 65535) AS tipo,
       BITAND(p1, 65535) AS modo_pedido, p2 AS id1, p3 AS id2
FROM   v$session WHERE event LIKE 'enq:%';
```

Para `TX`, ID1 e ID2 identifican el XID de la transacción esperada; para `TM`, ID1 es el número de objeto.

### 3.3. Detección de deadlocks

| Aspecto | Detalle |
| --- | --- |
| Detección | Al esperar un *enqueue* más de unos 3 segundos, la sesión comprueba si forma un ciclo de esperas |
| Resolución | Una de las sesiones recibe **`ORA-00060: deadlock detected while waiting for resource`**: se revierte **su sentencia** (no la transacción); la aplicación decide qué hacer |
| Traza | Se escribe en un archivo de traza con el **grafo de deadlock** (*Deadlock graph*) y se avisa en el registro de alertas ([S19D5](S19D5_ALERT_LOG.md)) |
| Lectura del grafo | Por cada recurso: sesiones que lo **tienen** (*holds*) y que lo **esperan** (*waits*) con su modo; más las filas (`Rows waited on`) y las sentencias de cada sesión |
| Pistas del grafo | `TX` con esperas en modo **X** (6) en ambos lados: deadlock de **filas** (orden de acceso distinto en la aplicación); `TX` en modo **S** (4): ITL, índice único o bitmap; `TM` en modo SX/SSX: claves foráneas sin índice |
| RAC | Detección global por LMD (*Global Enqueue Service Deadlock*), con su propia traza |

---

## 4. Funcionamiento interno

### 4.1. Cola de un `TM` con un DDL en medio

```text
t0  S1: UPDATE pedidos ...   → TM(pedidos) modo 3 (propietario), transacción abierta
t1  S2: ALTER TABLE pedidos ADD (nota VARCHAR2(100));   → pide TM modo 6 → espera (DDL_LOCK_TIMEOUT)
t2  S3: SELECT ... FROM pedidos               → las consultas no toman TM: no esperan
t3  S4: UPDATE pedidos ...                    → pide TM modo 3: compatible con S1, pero hay una petición
                                                 incompatible (S2) delante en la cola → ESPERA (enq: TM - contention)
Resultado: un DDL que espera a una transacción abierta bloquea a todos los DML posteriores sobre la tabla
Mitigación: DDL_LOCK_TIMEOUT corto, DDL en ventanas, operaciones ONLINE
```

### 4.2. Grafo de un deadlock de filas

```text
Deadlock graph:
                       ------------Blocker(s)-----------  ------------Waiter(s)------------
Resource Name          process session holds waits serial  process session holds waits serial
TX-0005000C-00000FB5-...     45     412     X        2201       47     418           X   8811
TX-0004000A-00000F9C-...     47     418     X        8811       45     412           X   2201

Rows waited on:
  Session 412: obj - rowid = 000158A3 - AAAViaAAHAAABG/AAH   (dictionary objn - 88211, file - 7, block - 4542, slot - 7)
  Session 418: obj - rowid = 000158A3 - AAAViaAAHAAABG/AAC
----- Information for waiting sessions -----
Session 412: ... current SQL: UPDATE cuentas SET saldo = saldo + :b1 WHERE id = :b2
Session 418: ... current SQL: UPDATE cuentas SET saldo = saldo - :b1 WHERE id = :b2
```

Lectura: dos sesiones con `TX` en modo X esperándose mutuamente sobre filas de la misma tabla: cada una actualiza dos cuentas en orden distinto. Solución en la aplicación: ordenar las actualizaciones (por ejemplo, por `id`).

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico por tipo de *enqueue*

| Espera | Primera pregunta | Acción típica |
| --- | --- | --- |
| `enq: TX - row lock contention` | ¿Quién bloquea (`FINAL_BLOCKING_SESSION`) y qué hace? ¿Qué fila (`ROW_WAIT_*`)? | Transacciones más cortas, orden de acceso, fila caliente |
| `enq: TX - index contention` | ¿Qué índice? | Claves no secuenciales, particionado *hash* |
| `enq: TX - allocate ITL entry` | ¿Qué segmento? (`V$SEGMENT_STATISTICS`: `ITL waits`) | `INITRANS`, `PCTFREE`, reorganizar |
| `enq: TM - contention` | ¿DDL o claves foráneas sin índice? | Índices en las claves foráneas, DDL en ventanas |
| `enq: HW - contention` | ¿Qué segmento (LOB)? | Extensiones mayores, particionado |
| `enq: SQ - contention` | ¿Qué secuencia? | `CACHE` |
| `enq: KO` | Lecturas directas tras escrituras | Esperable; revisar patrones |

### 5.2. Bloqueos: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S11D5](S11D5_LOCKS_DEADLOCKS.md), [S28D2](S28D2_TUPLAS.md)) |
| --- | --- | --- |
| Bloqueos de fila | En el bloque (ITL + byte), sin memoria por fila | En la tupla (`xmax` + bits), sin memoria por fila |
| Esperar una fila | `TX` sobre el XID del bloqueador | Bloqueo sobre el XID (`Lock:transactionid`) + `Lock:tuple` |
| Bloqueos de tabla | `TM` (modos 2–6) | 8 modos de bloqueo de relación |
| Lecturas | No toman `TM` | Toman `ACCESS SHARE` (bloqueadas por `ACCESS EXCLUSIVE`) |
| Deadlock | Se revierte la **sentencia** de una sesión (`ORA-00060`) | Se aborta la **transacción** de una sesión |
| Detección | ~3 s | `deadlock_timeout` (1 s) |
| Escalado de bloqueos | Nunca | Nunca |

---

## 6. Ejemplos ilustrativos

### 6.1. Bloqueos tenidos y pedidos

```sql
SELECT l.sid, s.username, l.type, l.id1, l.id2,
       DECODE(l.lmode, 0, '-', 1, 'NL', 2, 'RS', 3, 'RX', 4, 'S', 5, 'SRX', 6, 'X') AS tenido,
       DECODE(l.request, 0, '-', 1, 'NL', 2, 'RS', 3, 'RX', 4, 'S', 5, 'SRX', 6, 'X') AS pedido,
       l.ctime AS segundos, l.block
FROM   v$lock l JOIN v$session s ON s.sid = l.sid
WHERE  l.type IN ('TX', 'TM') AND (l.block = 1 OR l.request > 0)
ORDER  BY l.id1, l.id2, l.request;
```

### 6.2. Fila esperada

```sql
SELECT s.sid, s.blocking_session, s.event, o.object_name,
       DBMS_ROWID.ROWID_CREATE(1, s.row_wait_obj#, s.row_wait_file#, s.row_wait_block#, s.row_wait_row#) AS rowid_esperado
FROM   v$session s JOIN dba_objects o ON o.object_id = s.row_wait_obj#
WHERE  s.event = 'enq: TX - row lock contention';
```

(`ROWID_CREATE` usa el número de objeto de datos; en tablas reorganizadas puede diferir del `OBJECT_ID`.)

### 6.3. Estadísticas por tipo y motivo

```sql
SELECT eq_type, req_reason, total_req#, total_wait#, ROUND(cum_wait_time / 1000) AS espera_s
FROM   v$enqueue_statistics WHERE total_wait# > 0 ORDER BY cum_wait_time DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.4. Segmentos con esperas de ITL y de bloqueo de filas

```sql
SELECT owner, object_name, statistic_name, value
FROM   v$segment_statistics
WHERE  statistic_name IN ('ITL waits', 'row lock waits') AND value > 0
ORDER  BY value DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.5. Cadenas de espera

```sql
SELECT chain_id, sid, blocker_sid, wait_event_text, in_wait_secs, num_waiters
FROM   v$wait_chains ORDER BY chain_id, num_waiters DESC;
```

---

## 7. Enfoque profesional DBA

- **Conocer el gestor de *enqueues***: recursos, colas FIFO con convertidores, modos y compatibilidad.
- **Interpretar cada tipo** de *enqueue* y los submodos de `TX`; decodificar `P1`/`P2`/`P3`.
- **Entender el efecto cola**: un DDL en espera bloquea a los DML posteriores.
- **Leer los grafos de deadlock** y traducirlos en cambios de la aplicación (orden de acceso, índices en claves foráneas, ITL).
- **Usar las vistas** (`V$LOCK`, `V$SESSION`, `V$ENQUEUE_STATISTICS`, `V$SEGMENT_STATISTICS`, `V$WAIT_CHAINS`) para localizar recursos, filas y segmentos.
- **Diferenciar** *enqueues*, *latches*/*mutex* y bloqueos de la *library cache*.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| DDL en horas de actividad sin `DDL_LOCK_TIMEOUT` | Cola de DML detrás del DDL | Tiempo máximo corto, reintentos |
| Claves foráneas sin índice | `TM` en modos fuertes, deadlocks | Indexarlas |
| `INITRANS` bajo en tablas calientes | Esperas de ITL | Ajustar y reorganizar |
| Secuencias con `CACHE` pequeño | `enq: SQ` | `CACHE` alto |
| `LOCK TABLE` en la aplicación | Bloqueos amplios | Evitarlo |
| Reintentar automáticamente tras `ORA-00060` sin cambiar el orden | Deadlocks repetidos | Corregir el orden de acceso |

---

## 9. Resumen conceptual

- Los ***enqueues*** son bloqueos **ordenados** sobre **recursos** (tipo, ID1, ID2), con colas de **propietarios**, **convertidores** y **esperas**, y **modos** del 1 al 6 con una matriz de compatibilidad.
- **`TX`** protege una transacción (XID) y se toma en modo exclusivo durante toda ella; esperar una fila es esperar su `TX`; **`TM`** protege tablas frente a DDL (DML en modo 3, DDL en modo 6).
- Los submodos de `TX` (**row lock**, **index contention**, **allocate ITL**) y los tipos `HW`, `SQ`, `CF`, `KO`, `US`... indican causas concretas; `P1`/`P2`/`P3` identifican tipo, modo y recurso.
- El orden FIFO hace que un **DDL en espera** bloquee los DML posteriores; los **bloqueos DDL** se apoyan en la *library cache* y `DDL_LOCK_TIMEOUT`.
- Los **deadlocks** se detectan en unos 3 segundos, revierten la **sentencia** de una sesión (`ORA-00060`) y dejan un **grafo** en la traza que revela su causa.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (Overview of Locking Mechanisms, Automatic Locks, DML Locks, DDL Locks)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Reference: `V$LOCK`, `V$LOCK_TYPE`, `V$ENQUEUE_STATISTICS`, `V$WAIT_CHAINS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: Wait Events (`enq: TX`, `enq: TM`, `enq: HW`, `enq: SQ`...)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)
- [Oracle Database 19c — Development Guide: Using Locks (`DBMS_LOCK`) y deadlocks](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/)

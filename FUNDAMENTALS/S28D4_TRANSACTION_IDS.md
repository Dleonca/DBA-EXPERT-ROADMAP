# Identificadores de transacción (XID) en PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el papel de los XID en las tuplas y las instantáneas se estudió en [S11D3](S11D3_MVCC.md) y [S28D1](S28D1_MVCC_PROFUNDO.md); el sistema transaccional y las SLRU, en [S27D1](S27D1_ARQUITECTURA_INTERNA.md) (sección 3.4); el congelamiento, en [S17D4](S17D4_VACUUM.md). Este documento estudia los **identificadores de transacción** en sí: el **XID de 32 bits** y la **aritmética circular** con que se comparan; los **XID especiales**; la **asignación perezosa** (solo al escribir) y los **XID virtuales**; los **XID de 64 bits** con época (`FullTransactionId`, tipo `xid8`, funciones `pg_current_xact_id`); el **CLOG** (`pg_xact`) y su estructura; `pg_subtrans` y las subtransacciones; los **MultiXactId** y su almacenamiento; los **identificadores de comando** (CID) y su límite; las **marcas de tiempo de confirmación**; las transacciones **preparadas** (2PC); el **ritmo de consumo** de XID y cómo medirlo; y las **funciones** de consulta del estado de las transacciones. El reinicio circular y su prevención se estudian en [S28D5](S28D5_WRAPAROUND.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Cada transacción que modifica datos en PostgreSQL recibe un **identificador de transacción** (XID): un número que se graba en las tuplas que crea (`xmin`) o borra/bloquea (`xmax`), y cuyo estado (en curso, confirmada, abortada) determina la visibilidad de esas tuplas para el resto de transacciones.

El XID tiene 32 bits, lo que tiene consecuencias de gran alcance:

- se comparan de forma **circular**, y por eso las tuplas deben **congelarse** antes de que su XID "dé la vuelta";
- su **ritmo de consumo** determina cada cuánto tiempo hay que congelar toda la base;
- el estado de cada XID se guarda en estructuras compactas (**CLOG**) que se consultan con muchísima frecuencia.

El DBA debe saber cuándo se asignan XID (no todas las transacciones lo hacen), cómo medir su consumo, qué otros identificadores existen (subtransacciones, MultiXact, comandos) y cómo consultar el estado de una transacción.

---

## 2. Fundamentos y conceptos

### 2.1. XID de 32 bits y aritmética circular

| Aspecto | Detalle |
| --- | --- |
| Tamaño | 32 bits: unos 4 200 millones de valores |
| Comparación | **Módulo 2³²**: para cualquier XID, los ~2 100 millones anteriores son "pasado" y los ~2 100 millones siguientes, "futuro" (`TransactionIdPrecedes` compara la diferencia como entero con signo) |
| Consecuencia | Un `xmin` que quede a más de 2³¹ de distancia del XID actual parecería "del futuro" y su tupla se volvería **invisible** (pérdida de datos aparente) |
| Defensa | **Congelamiento**: las tuplas suficientemente antiguas se marcan como congeladas y se consideran anteriores a cualquier XID ([S28D5](S28D5_WRAPAROUND.md)) |

### 2.2. XID especiales

| Valor | Nombre | Uso |
| --- | --- | --- |
| 0 | `InvalidTransactionId` | "Sin XID" (por ejemplo, `xmax = 0`) |
| 1 | `BootstrapTransactionId` | Objetos creados por `initdb` |
| 2 | `FrozenTransactionId` | Representación antigua (anterior a la 9.4) de tupla congelada |
| 3 | `FirstNormalTransactionId` | Primer XID normal; los especiales no participan en la aritmética circular (siempre "pasado") |

### 2.3. Asignación perezosa y XID virtuales

| Concepto | Detalle |
| --- | --- |
| **Asignación perezosa** | Una transacción recibe un XID **solo cuando escribe por primera vez** (inserción, actualización, borrado, bloqueo de fila, DDL); las transacciones de solo lectura **no consumen XID** |
| **XID virtual** (*vxid*) | Toda transacción tiene un identificador local `número_de_proceso/contador_local` (`virtualtransaction` en `pg_locks`), sin coste global; sirve para bloqueos y para identificar la transacción mientras no escribe |
| Bloqueo sobre el propio XID | Al asignarse un XID, la transacción toma un bloqueo exclusivo sobre él; quien quiera esperarla (por ejemplo, para modificar una fila que ella modificó) pide un bloqueo compartido sobre ese XID (`Lock:transactionid`) |
| `backend_xid` en `pg_stat_activity` | XID asignado (nulo si la transacción no ha escrito) |
| `backend_xmin` | `xmin` de la instantánea de la sesión (no confundir con su XID) |

### 2.4. XID de 64 bits con época

| Elemento | Detalle |
| --- | --- |
| `FullTransactionId` | XID de 64 bits: **época** (número de vueltas del contador de 32 bits) + XID de 32 bits; se usa internamente donde interesa evitar ambigüedad (contador global, algunas estructuras) |
| Tipo **`xid8`** (13+) | Tipo SQL de 64 bits que no da la vuelta |
| **`pg_current_xact_id()`** (13+) | XID de 64 bits de la transacción actual (lo **asigna** si no tenía) |
| `pg_current_xact_id_if_assigned()` | Igual sin asignarlo (nulo si no hay) |
| **`pg_xact_status(xid8)`** | `in progress`, `committed`, `aborted` (o nulo si es demasiado antiguo para conocerse) |
| `pg_current_snapshot()`, `pg_snapshot_xmin/xmax/xip` | Instantánea con XID de 64 bits |
| `txid_*` | Funciones antiguas equivalentes (desaconsejadas) |
| En las tuplas | **Siguen siendo de 32 bits**: el congelamiento sigue siendo necesario |

### 2.5. CLOG (`pg_xact`)

| Aspecto | Detalle |
| --- | --- |
| Contenido | **2 bits por XID**: en curso, confirmado, abortado, subconfirmado (estado intermedio para confirmar atómicamente una transacción con subtransacciones) |
| Densidad | Una página de 8 KB guarda el estado de **32 768** XID; un archivo de segmento (32 páginas) cubre ~1 millón de XID |
| Ubicación | `PGDATA/pg_xact/` (antes de la 10, `pg_clog`) |
| Caché | SLRU en memoria compartida (`transaction_buffers` configurable en la 17; antes fijo y pequeño) |
| Truncado | Tras avanzar `datfrozenxid` de todas las bases, los segmentos anteriores ya no se necesitan y se eliminan |
| Coste | Consultado en cada comprobación de visibilidad sin bits de pista; con XID dispersos y caché pequeña → esperas `LWLock:XactSLRU` e `IO:SLRURead` |

### 2.6. `pg_subtrans` y subtransacciones

| Aspecto | Detalle |
| --- | --- |
| XID de subtransacción | Las subtransacciones que escriben reciben XID propios (consumen XID como cualquier transacción) |
| `pg_subtrans` | Para cada XID, el XID de su **padre**; 4 bytes por XID |
| Persistencia | No sobrevive a un reinicio (solo se necesita para transacciones en curso) |
| Coste | Consultado cuando una instantánea está desbordada ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 2.4) |
| Consumo de XID | Un bucle con un bloque `EXCEPTION` que escribe en cada iteración consume **un XID por iteración**: un proceso de un millón de filas puede consumir un millón de XID |

### 2.7. MultiXactId

| Aspecto | Detalle |
| --- | --- |
| Uso | `xmax` de tuplas bloqueadas por varias transacciones, o bloqueadas por una y actualizadas por otra ([S28D2](S28D2_TUPLAS.md), sección 2.6) |
| Contador | Propio, de **32 bits**, con su propia aritmética circular y congelamiento (`relminmxid`, `datminmxid`) |
| Almacenamiento | `pg_multixact/offsets` (desplazamiento de cada MultiXact en la lista de miembros) y `pg_multixact/members` (XID y modo de cada miembro) |
| Espacio de miembros | Limitado también a 2³² entradas: con MultiXact de muchos miembros, el espacio de miembros puede agotarse **antes** que el contador |
| Consulta | `mxid_age()`, `pg_get_multixact_members()` |

### 2.8. Identificadores de comando (CID)

| Aspecto | Detalle |
| --- | --- |
| Función | Numerar los comandos dentro de una transacción para que cada uno vea los cambios de los anteriores y no los propios a medias |
| Tamaño | 32 bits **por transacción** |
| Límite | 2³² − 1 comandos que modifican datos en una sola transacción: error `cannot have more than 2^32-2 commands in a transaction` (muy raro, pero posible en procesos que ejecutan millones de sentencias en una única transacción) |
| Consumo | Solo los comandos que **modifican** incrementan el CID |

### 2.9. Marcas de tiempo de confirmación

| Aspecto | Detalle |
| --- | --- |
| `track_commit_timestamp` | Registra la hora de confirmación de cada XID (`pg_commit_ts`); requiere reinicio |
| Funciones | `pg_xact_commit_timestamp(xid)`, `pg_last_committed_xact()` |
| Uso | Resolución de conflictos en replicación lógica, auditoría aproximada, diagnóstico |
| Coste | Espacio y escrituras adicionales (SLRU propia) |

### 2.10. Transacciones preparadas (2PC)

| Aspecto | Detalle |
| --- | --- |
| `PREPARE TRANSACTION 'id'` | La transacción se guarda en disco con su XID y sus bloqueos, a la espera de `COMMIT PREPARED`/`ROLLBACK PREPARED` |
| Riesgo | Una transacción preparada **olvidada** mantiene su XID en curso indefinidamente: retiene el horizonte de limpieza y el avance de `datfrozenxid`, y sus bloqueos |
| `max_prepared_transactions` | 0 por defecto (desactivado); activarlo solo si se usa |
| Vista | `pg_prepared_xacts` (con `prepared`: hora de preparación) |

---

## 3. Arquitectura y componentes

### 3.1. Ritmo de consumo de XID

| Factor | Consumo |
| --- | --- |
| Transacciones de escritura | 1 XID por transacción (más los de sus subtransacciones que escriben) |
| Transacciones de solo lectura | 0 |
| Autocommit con una sentencia de escritura por fila | 1 XID por fila |
| Bloques `EXCEPTION` en bucles | 1 XID por iteración que escribe |
| `SELECT ... FOR UPDATE` | 1 XID (bloquear es escribir) |
| `VACUUM` | No consume XID para la limpieza (puede asignarlo en algunas operaciones de truncado) |
| Secuencias (`nextval`) | Las operaciones de secuencias no asignan XID a la transacción por sí solas |

| Medida | Cálculo |
| --- | --- |
| XID por segundo | Diferencia de `pg_current_xact_id()` (o de `age(datfrozenxid)` si no cambia `datfrozenxid`) entre dos instantes |
| Tiempo hasta el vacío anti-reinicio | `(autovacuum_freeze_max_age − age(relfrozenxid)) / XID por segundo` |
| Tiempo hasta el límite de seguridad | `(2 000 000 000 − age(datfrozenxid)) / XID por segundo` |

Una base que consume 5 000 XID por segundo agota 200 millones (el valor por defecto de `autovacuum_freeze_max_age`) en unas **11 horas**: en esos sistemas, el congelamiento es una actividad continua.

### 3.2. Ciclo de vida de un XID

```text
1. La transacción escribe por primera vez → GetNewTransactionId():
     - incrementa el contador global (con XidGenLock)
     - si cruza a una página nueva de pg_xact/pg_subtrans/pg_commit_ts, la inicializa (ExtendCLOG)
     - comprueba los límites de seguridad (xidWarnLimit, xidStopLimit) → advertencias o error  [S28D5]
     - publica el XID en ProcArray
2. Las tuplas que crea/borra/bloquea llevan ese XID en xmin/xmax
3. COMMIT: registro de confirmación en el WAL (XLogFlush) → estado "confirmado" en pg_xact
   (con subtransacciones: primero "subconfirmado" y luego "confirmado", de forma atómica)
4. Se retira de ProcArray; las instantáneas nuevas ya no lo ven "en curso"
5. Las lecturas posteriores ponen bits de pista en las tuplas
6. VACUUM congela las tuplas con ese xmin cuando es suficientemente antiguo
7. Cuando datfrozenxid de todas las bases lo supera, su segmento de pg_xact puede truncarse
```

---

## 4. Funcionamiento interno

### 4.1. Por qué la confirmación es barata y la reversión instantánea

| Operación | Trabajo |
| --- | --- |
| `COMMIT` | Escribir el registro de confirmación en el WAL y **2 bits** en `pg_xact`; las tuplas no se tocan |
| `ROLLBACK` | Escribir el estado "abortado" en `pg_xact`; las tuplas creadas quedan muertas y los `xmax` puestos se ignoran; tampoco se tocan las tuplas |
| Coste diferido | Las lecturas posteriores ponen los bits de pista; `VACUUM` elimina las versiones muertas |

Este diseño hace que en PostgreSQL un `ROLLBACK` de una transacción enorme sea **inmediato** (a diferencia de Oracle, donde aplicar el *undo* puede durar tanto como el trabajo original, [S20D5](S20D5_UNDO.md)), pero deja el trabajo de limpieza para después.

### 4.2. XID y réplicas

| Aspecto | Detalle |
| --- | --- |
| Asignación | Solo el primario asigna XID; las réplicas no pueden (son de solo lectura) |
| Estado | Las réplicas reconstruyen `pg_xact` aplicando el WAL |
| Consultas en réplicas | Usan instantáneas basadas en `KnownAssignedXids` ([S28D1](S28D1_MVCC_PROFUNDO.md), sección 3.2) |
| `hot_standby_feedback` | La réplica comunica su `xmin`, que retiene la limpieza **y** el avance del congelamiento en el primario |

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico relacionado con los XID

| Pregunta | Fuente |
| --- | --- |
| ¿Cuántos XID consumimos? | Diferencias de `pg_current_xact_id()` |
| ¿Qué sesiones tienen XID asignado y desde cuándo? | `pg_stat_activity.backend_xid`, `xact_start` |
| ¿Qué retiene el horizonte? | `backend_xmin`, `pg_replication_slots.xmin`/`catalog_xmin`, `pg_prepared_xacts` |
| ¿Estado de una transacción concreta? | `pg_xact_status(xid8)` |
| ¿Contención en `pg_xact`/`pg_subtrans`/MultiXact? | `pg_stat_slru`, esperas `*SLRU` |
| ¿Cuándo se confirmó una transacción? | `pg_xact_commit_timestamp` (con `track_commit_timestamp`) |

### 5.2. Identificadores de transacción: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 33) |
| --- | --- | --- |
| Identificador de transacción | XID de 32 bits (64 con época internamente) | XID = segmento de *undo* + *slot* + secuencia |
| Orden temporal global | XID (aproximado) y LSN del WAL | **SCN** de 48 bits |
| Estado de la transacción | CLOG (`pg_xact`) | Tabla de transacciones en la cabecera del segmento de *undo* |
| Riesgo de agotamiento | Sí: reinicio circular, congelamiento | Prácticamente no (SCN de 48 bits; límites de ritmo de SCN) |
| Transacciones de solo lectura | Sin XID | Sin entrada en la tabla de transacciones |
| Reversión | Inmediata | Proporcional al trabajo |

---

## 6. Ejemplos ilustrativos

### 6.1. Asignación perezosa

```sql
BEGIN;
SELECT pg_current_xact_id_if_assigned();     -- NULL: aún no ha escrito
SELECT count(*) FROM app.pedidos;
SELECT pg_current_xact_id_if_assigned();     -- NULL
UPDATE app.pedidos SET estado = estado WHERE id = 1;
SELECT pg_current_xact_id_if_assigned();     -- 88123150  (xid8: época × 2^32 + XID de 32 bits; aquí, época 0)
COMMIT;
```

### 6.2. Ritmo de consumo de XID

```sql
CREATE TEMP TABLE m AS SELECT now() AS t, pg_current_xact_id()::text::bigint AS x;
-- ... esperar 60 s (en otra transacción) ...
SELECT ROUND((pg_current_xact_id()::text::bigint - x) / EXTRACT(EPOCH FROM now() - t)) AS xid_por_segundo FROM m;
```

(Medir así consume un XID por llamada; en monitoreo se suele usar la diferencia de `age(datfrozenxid)` entre muestras o el contador `pg_control_checkpoint().next_xid`.)

### 6.3. Sesiones con XID asignado y su antigüedad

```sql
SELECT pid, usename, application_name, backend_xid, age(backend_xid) AS edad_xid,
       backend_xmin, age(backend_xmin) AS edad_xmin, now() - xact_start AS duracion, state
FROM   pg_stat_activity
WHERE  backend_xid IS NOT NULL OR backend_xmin IS NOT NULL
ORDER  BY GREATEST(age(backend_xid), age(backend_xmin)) DESC NULLS LAST;
```

### 6.4. Estado de una transacción

```sql
SELECT pg_xact_status('88123150'::xid8);               -- committed / aborted / in progress
```

### 6.5. Transacciones preparadas olvidadas

```sql
SELECT gid, prepared, owner, database, transaction AS xid, age(transaction) AS edad
FROM   pg_prepared_xacts ORDER BY prepared;

ROLLBACK PREPARED 'pago-88213';     -- tras confirmar con el responsable de la aplicación
```

### 6.6. Consumo de XID por subtransacciones

```sql
SELECT pg_current_xact_id();                        -- antes
DO $$
BEGIN
  FOR i IN 1..10000 LOOP
    BEGIN
      INSERT INTO app.log_pruebas VALUES (i);
    EXCEPTION WHEN others THEN NULL;
    END;
  END LOOP;
END $$;
SELECT pg_current_xact_id();                        -- ~10 000 XID más
```

### 6.7. Contador global sin consumir XID

```sql
SELECT next_xid, oldest_xid, oldest_xid_dbid, oldest_active_xid, next_multixact_id, oldest_multi_xid
FROM   pg_control_checkpoint();
```

(Valores del último *checkpoint*: útiles para el monitoreo sin asignar XID.)

---

## 7. Enfoque profesional DBA

- **Entender la aritmética circular** de los XID y por qué obliga a congelar.
- **Distinguir** XID, XID virtual, `FullTransactionId`, XID de subtransacción, MultiXactId y CID.
- **Medir el ritmo de consumo** de XID y estimar el tiempo hasta los umbrales de congelamiento.
- **Identificar los patrones** que consumen XID en exceso (autocommit por fila, bloques `EXCEPTION` en bucles) y los que generan MultiXact.
- **Vigilar** las transacciones preparadas, las sesiones con XID antiguos y la contención en las SLRU.
- **Usar las funciones de 64 bits** (`pg_current_xact_id`, `pg_xact_status`) en lugar de las antiguas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Cargas fila a fila en autocommit | Consumo masivo de XID | Lotes en transacciones |
| Bloques `EXCEPTION` por fila | Un XID por fila, subtransacciones | SQL por conjuntos |
| `max_prepared_transactions > 0` sin necesidad | Transacciones preparadas olvidadas | 0 si no se usa 2PC |
| `track_commit_timestamp` activado sin uso | Coste adicional | Activarlo solo si se necesita |
| Medir XID con `pg_current_xact_id()` en bucles de monitoreo | Consumir XID para medir | `pg_control_checkpoint()` o `age()` |
| Muchas filas hijas concurrentes del mismo padre | Consumo de MultiXact | Vigilar `mxid_age` |
| Procesos con millones de sentencias en una transacción | Límite de CID | Dividir en transacciones |

---

## 9. Resumen conceptual

- El **XID** tiene **32 bits** y se compara de forma **circular** (módulo 2³²); los XID 0–2 son especiales y el primero normal es el 3.
- Los XID se asignan **solo al escribir** (las lecturas usan **XID virtuales**); internamente existe un **XID de 64 bits** con época (`FullTransactionId`, tipo `xid8`, `pg_current_xact_id`), pero las tuplas guardan 32 bits.
- El **CLOG** (`pg_xact`) guarda 2 bits por XID en una SLRU; `pg_subtrans` guarda el padre de cada subtransacción; los **MultiXact** tienen su propio contador y espacio de miembros.
- Los **CID** numeran los comandos de una transacción (límite de 2³²); `track_commit_timestamp` registra la hora de confirmación; las **transacciones preparadas** olvidadas retienen XID y horizonte.
- `COMMIT` y `ROLLBACK` solo escriben el estado en `pg_xact` (reversión **inmediata**), dejando la limpieza para después.
- El **ritmo de consumo** de XID determina la frecuencia necesaria de congelamiento; se reduce evitando escrituras fila a fila y subtransacciones innecesarias.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Transaction Processing: Transactions and Identifiers](https://www.postgresql.org/docs/17/transaction-id.html)
- [PostgreSQL 17 — Subtransactions](https://www.postgresql.org/docs/17/subxacts.html)
- [PostgreSQL 17 — Two-Phase Transactions](https://www.postgresql.org/docs/17/two-phase.html)
- [PostgreSQL 17 — Transaction ID and Snapshot Information Functions](https://www.postgresql.org/docs/17/functions-info.html#FUNCTIONS-PG-SNAPSHOT)
- [PostgreSQL 17 — Routine Vacuuming: Preventing Transaction ID Wraparound Failures](https://www.postgresql.org/docs/17/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
- [PostgreSQL — código fuente: `src/backend/access/transam/README`, `varsup.c`, `clog.c`, `multixact.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/access/transam)

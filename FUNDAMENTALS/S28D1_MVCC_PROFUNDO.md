# MVCC en profundidad: instantáneas y visibilidad en PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el modelo MVCC de PostgreSQL (instantánea con `xmin`/`xmax`/`xip`, cabecera de tupla, operaciones, reglas de visibilidad simplificadas, bits de pista, horizonte de limpieza, HOT, congelamiento) y su comparación con Oracle se estudiaron en [S11D3](S11D3_MVCC.md); los niveles de aislamiento, en [S11D4](S11D4_AISLAMIENTO.md); ProcArray, en [S27D5](S27D5_BACKEND_PROCESSES.md) (sección 3.3). Este documento estudia MVCC **a nivel de implementación**: cómo se **construye** una instantánea a partir de ProcArray y cómo se **cachea** (mejoras de la versión 14); los **tipos de instantánea** internos (MVCC, *Self*, *Dirty*, *Any*, *catálogo*, *históricas*); el algoritmo de **visibilidad** completo (`HeapTupleSatisfiesMVCC`), incluidos los identificadores de comando combinados y las subtransacciones; el **desbordamiento de subtransacciones** y su coste; los **horizontes** de limpieza diferenciados (catálogos compartidos, catálogos, datos, temporales); las **instantáneas exportadas**; los **conflictos de escritura** (`EvalPlanQual` en lectura confirmada, fallos de serialización); MVCC en las **réplicas** (`KnownAssignedXids`); y la eliminación de `old_snapshot_threshold` en la 17. Los documentos siguientes tratan las tuplas ([S28D2](S28D2_TUPLAS.md)), el mapa de visibilidad ([S28D3](S28D3_VISIBILITY_MAP.md)), los identificadores de transacción ([S28D4](S28D4_TRANSACTION_IDS.md)) y el reinicio circular ([S28D5](S28D5_WRAPAROUND.md)). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

En [S11D3](S11D3_MVCC.md) se estudió **qué** hace MVCC: cada sentencia o transacción ve una instantánea coherente, las escrituras crean versiones nuevas y `VACUUM` elimina las que nadie puede ver. Para resolver problemas complejos de rendimiento hace falta saber **cómo** lo hace:

- ¿Por qué con miles de conexiones el simple hecho de **tomar una instantánea** podía consumir CPU (y por qué mejoró en la 14)?
- ¿Por qué una aplicación que usa muchos `SAVEPOINT` o bloques `EXCEPTION` de PL/pgSQL degrada **todo** el servidor con esperas `SubtransSLRU`?
- ¿Por qué una transacción larga en una base retiene la limpieza de los **catálogos compartidos** del clúster pero no de las tablas de otra base?
- ¿Qué hace exactamente un `UPDATE` en lectura confirmada cuando la fila que quiere modificar cambió mientras esperaba?
- ¿Cómo sabe una réplica qué transacciones del primario están en curso?

Este documento responde siguiendo el código (`procarray.c`, `snapmgr.c`, `heapam_visibility.c`).

---

## 2. Fundamentos y conceptos

### 2.1. Construcción de una instantánea MVCC (`GetSnapshotData`)

| Paso | Detalle |
| --- | --- |
| 1 | Tomar el *LWLock* `ProcArrayLock` en modo compartido |
| 2 | Leer `latestCompletedXid` → **`xmax`** de la instantánea = siguiente XID (todo lo ≥ `xmax` es invisible) |
| 3 | Recorrer los XID de las transacciones en curso (array denso de XID, separado de las PGPROC desde la 14) y añadirlos a **`xip`** |
| 4 | Añadir los XID de subtransacciones en curso a **`subxip`** (o marcar el desbordamiento, §2.4) |
| 5 | **`xmin`** de la instantánea = el menor XID en curso (o `xmax` si no hay ninguno) |
| 6 | Publicar el `xmin` de la sesión en su entrada de ProcArray (`MyProc->xmin`): esto es lo que **retiene el horizonte** |
| 7 | Liberar el *LWLock* |

| Mejora de la 14 | Efecto |
| --- | --- |
| Array denso de XID en curso | Recorrido mucho más rápido (sin saltar por PGPROC dispersas) |
| **Caché de instantáneas** (`xactCompletionCount`) | Si ninguna transacción ha terminado desde la última instantánea de la sesión, se **reutiliza** sin recorrer nada |
| Horizonte calculado de forma perezosa (`GlobalVisState`) | Ya no se calcula el horizonte global en cada instantánea, sino cuando hace falta para limpiar |

Antes de la 14, con miles de conexiones (incluso inactivas), tomar cada instantánea recorría todas las PGPROC: una causa clásica de CPU alta con muchas conexiones.

### 2.2. Tipos de instantánea internos

| Tipo | Ve | Uso |
| --- | --- | --- |
| **MVCC** | Lo confirmado antes de la instantánea + lo propio | Consultas normales |
| **Catálogo** (*catalog snapshot*) | MVCC, renovada cuando cambia el catálogo | Lecturas de los catálogos del sistema (mantenida entre sentencias mientras no haya invalidaciones) |
| ***Self*** | Lo confirmado **ahora** + lo propio | Comprobaciones internas |
| ***Dirty*** | También lo **no confirmado** de otras transacciones (indicando quién lo tiene) | Comprobación de **unicidad** (esperar a la transacción que insertó un duplicado potencial), claves foráneas |
| ***Any*** | Todas las versiones | `VACUUM`, herramientas de inspección |
| **Tostable** | Para leer valores TOAST de una tupla ya considerada visible | TOAST |
| **Histórica** | El catálogo **tal como era** en un punto del WAL | Decodificación lógica |
| `NonVacuumable` | Lo que aún no puede eliminarse | Ciertas comprobaciones de índices |

### 2.3. Visibilidad completa (`HeapTupleSatisfiesMVCC`)

```text
Paso 1 — xmin (creador):
  ¿bit de pista XMIN_INVALID?          → invisible (creador abortado)
  ¿tupla congelada?                     → creador visible
  ¿xmin es la transacción actual?       → visible si cmin < comando actual (y comprobar xmax con cmax)
  ¿xmin en curso según la instantánea?  → invisible
  ¿bit XMIN_COMMITTED?                  → creador visible
  si no: consultar pg_xact (TransactionIdDidCommit)
         → confirmado: poner bit XMIN_COMMITTED (ensucia la página); abortado: poner XMIN_INVALID → invisible
Paso 2 — xmax (borrador / bloqueador):
  ¿xmax inválido (0) o XMAX_INVALID?    → visible
  ¿xmax es solo un bloqueo (LOCK_ONLY)? → visible
  ¿xmax es un MultiXact?                → obtener el miembro actualizador y repetir con él
  ¿xmax es la transacción actual?       → invisible si cmax < comando actual
  ¿xmax en curso según la instantánea?  → visible (el borrado aún no cuenta)
  ¿XMAX_COMMITTED o pg_xact confirma?   → invisible (borrada antes de la instantánea)
  abortado                              → visible (poner XMAX_INVALID)
```

| Detalle | Explicación |
| --- | --- |
| "En curso según la instantánea" | `XID ≥ xmax` de la instantánea, o presente en `xip`/`subxip` (con desbordamiento: consultar `pg_subtrans` para obtener el padre de nivel superior) |
| El orden importa | Primero se comprueba la instantánea y **después** `pg_xact`: una transacción puede haber confirmado justo después de tomar la instantánea; para esta instantánea sigue "en curso" |
| **Identificadores de comando combinados** (*combo CID*) | Si la misma transacción crea y borra una tupla, `t_cid` no puede guardar `cmin` y `cmax` a la vez: se guarda un identificador combinado y la correspondencia en memoria de la sesión |
| Bits de pista y sumas de verificación | Poner un bit de pista modifica la página: con sumas de verificación, puede generar una imagen completa en el WAL ([S27D3](S27D3_BUFFER_MANAGER.md), sección 3.1) |
| Páginas *all-visible* | Si la página está marcada *all-visible*, los recorridos secuenciales pueden omitir la comprobación tupla a tupla ([S28D3](S28D3_VISIBILITY_MAP.md)) |

### 2.4. Subtransacciones y su desbordamiento

| Elemento | Detalle |
| --- | --- |
| Origen | `SAVEPOINT`, bloques `EXCEPTION` de PL/pgSQL (cada entrada al bloque crea una subtransacción), algunos controladores que usan *savepoints* automáticos por sentencia |
| XID propio | Una subtransacción que escribe recibe su propio XID, hijo del de la transacción principal |
| Caché por proceso | Cada PGPROC guarda hasta **64** XID de subtransacciones (`PGPROC_MAX_CACHED_SUBXIDS`) |
| **Desbordamiento** | Si una transacción tiene más de 64 subtransacciones con XID activos, su caché se marca **desbordada** (*overflowed*) |
| Consecuencia | Las instantáneas tomadas por **cualquier** sesión mientras exista una transacción desbordada marcan `suboverflowed`; para comprobar la visibilidad de cualquier XID entre `xmin` y `xmax` hay que consultar **`pg_subtrans`** (SLRU) para encontrar su padre |
| Síntoma | Esperas **`LWLock:SubtransSLRU`** (antes `SubtransControlLock`) en muchas sesiones, CPU alta, degradación general |
| Agravante | Una transacción larga **cualquiera** (que mantiene `xmin` bajo) amplía el rango de XID que hay que consultar |
| Diagnóstico | `pg_stat_slru` (lecturas de `Subtrans`), `pg_stat_get_backend_subxact()` (16+: número de subtransacciones y si hay desbordamiento por sesión) |
| Prevención | Evitar `SAVEPOINT` por fila y bloques `EXCEPTION` en bucles de muchas iteraciones; desactivar los *savepoints* automáticos del controlador; en la 17, `subtransaction_buffers` permite agrandar la caché SLRU |

### 2.5. Horizontes de limpieza diferenciados

Desde la 14, el horizonte (`xmin` más antiguo relevante) se calcula por **tipo de relación**:

| Horizonte | Aplica a | Lo retienen |
| --- | --- | --- |
| **Catálogos compartidos** (`pg_database`, `pg_authid`...) | Todo el clúster | Transacciones de **cualquier** base, *slots* |
| **Catálogos** de una base | Esa base | Transacciones de esa base + `catalog_xmin` de los *slots* lógicos |
| **Datos** de una base | Tablas de usuario de esa base | Transacciones de esa base, *slots* físicos con `xmin`, réplicas con `hot_standby_feedback` |
| **Tablas temporales** | La propia sesión | Solo la sesión propietaria |

Consecuencia: una transacción larga en la base `informes` **no** impide limpiar las tablas de la base `erp` (sí los catálogos compartidos). Un *slot* lógico abandonado retiene especialmente los **catálogos**, que crecen con el DDL.

### 2.6. Instantáneas exportadas

| Mecanismo | Uso |
| --- | --- |
| `pg_export_snapshot()` | Exporta la instantánea de la transacción actual con un identificador |
| `SET TRANSACTION SNAPSHOT 'id'` | Otra sesión adopta exactamente la misma instantánea |
| Usos | `pg_dump --jobs` (todos los procesos ven los mismos datos), creación de *slots* lógicos con su instantánea inicial, herramientas de copia coherente |
| Coste | Mientras la transacción exportadora sigue abierta, retiene el horizonte |

---

## 3. Arquitectura y componentes

### 3.1. Conflictos de escritura

| Nivel | Situación | Comportamiento |
| --- | --- | --- |
| **Lectura confirmada** | Un `UPDATE`/`DELETE` encuentra una fila cuya versión visible fue modificada por una transacción **en curso** | Espera a que termine (bloqueo de la tupla / del XID) |
| | La otra transacción **confirma** | **`EvalPlanQual`**: se toma la **versión más reciente** de la fila (siguiendo `t_ctid`), se **vuelven a evaluar** las condiciones `WHERE` sobre ella; si sigue cumpliéndolas, se actualiza esa versión; si no, se omite |
| | La otra transacción **aborta** | Se actualiza la versión original |
| **Lectura repetible** / **serializable** | Igual, pero la otra transacción **confirma** | Error **`could not serialize access due to concurrent update`** (SQLSTATE `40001`): la aplicación debe reintentar |
| **Serializable** (SSI) | Dependencias peligrosas entre transacciones sin conflicto de escritura directo | Bloqueos de predicado (SIREAD) y detección de ciclos; error `40001` |

`EvalPlanQual` explica resultados que sorprenden en lectura confirmada: una sentencia puede ver la instantánea de su inicio para las filas que no tocó y la versión **más reciente** de las filas que actualiza ([S11D4](S11D4_AISLAMIENTO.md)).

### 3.2. MVCC en las réplicas

| Elemento | Detalle |
| --- | --- |
| Problema | La réplica no tiene las PGPROC del primario: no sabe qué transacciones están en curso allí |
| **`KnownAssignedXids`** | El proceso *startup* mantiene, a partir del WAL, la lista de XID del primario asignados y aún no terminados |
| Registros `RUNNING_XACTS` | El primario escribe periódicamente en el WAL la lista de transacciones en curso (en cada *checkpoint* y por el *bgwriter*), para que la réplica pueda empezar a aceptar consultas (estado *consistente*) |
| Instantáneas en la réplica | Se construyen con `KnownAssignedXids` |
| Subtransacciones | Si el primario desborda subtransacciones, la réplica también tiene que consultar `pg_subtrans`, con el mismo problema de rendimiento |
| Conflictos | La limpieza del primario puede eliminar versiones que una consulta de la réplica necesita ([S24D3](S24D3_VACUUM_AVANZADO.md), sección 2.3) |

### 3.3. `old_snapshot_threshold` (eliminado en la 17)

Hasta la 16, `old_snapshot_threshold` permitía a `VACUUM` eliminar versiones aún necesarias para instantáneas muy antiguas, a cambio de que esas consultas fallaran con `snapshot too old` (similar al `ORA-01555` de Oracle). Tenía problemas de corrección y de rendimiento y se **eliminó en la 17**: la protección frente a transacciones largas se hace con tiempos máximos (`transaction_timeout`, `idle_in_transaction_session_timeout`) ([S22D3](S22D3_SESIONES.md)).

---

## 4. Funcionamiento interno

### 4.1. Un `UPDATE` concurrente en lectura confirmada

```text
T1 (XID 1000): UPDATE cuentas SET saldo = saldo - 100 WHERE id = 7;   -- crea versión v2, v1.xmax = 1000
T2 (XID 1001): UPDATE cuentas SET saldo = saldo - 50  WHERE id = 7 AND saldo >= 50;
               → encuentra v1 (visible en su instantánea) con xmax = 1000 en curso → espera (Lock:transactionid)
T1: COMMIT
T2: despierta; v1 tiene xmax confirmado → sigue t_ctid hasta v2
    EvalPlanQual: reevalúa "id = 7 AND saldo >= 50" sobre v2
      ├─ se cumple → crea v3 a partir de v2 (saldo - 50), v2.xmax = 1001
      └─ no se cumple → la fila se omite (0 filas actualizadas)
```

### 4.2. El coste de tomar instantáneas con muchas conexiones

| Situación | Coste por instantánea |
| --- | --- |
| Hasta la 13, 3 000 conexiones (mayoría inactivas) | Recorrer 3 000 PGPROC con `ProcArrayLock` compartido en cada sentencia |
| 14+, mismas conexiones, pocas transacciones terminando | Reutilizar la instantánea en caché o recorrer el array denso de XID en curso |
| Cualquier versión, transacción desbordada de subtransacciones | Consultas a `pg_subtrans` en cada comprobación de visibilidad de XID recientes |

---

## 5. Conceptos técnicos importantes

### 5.1. Síntomas de MVCC y su origen interno

| Síntoma | Origen | Referencia |
| --- | --- | --- |
| `LWLock:SubtransSLRU` en muchas sesiones | Desbordamiento de subtransacciones | §2.4 |
| `LWLock:ProcArray` con muchas conexiones | Instantáneas y finalización de transacciones (sobre todo hasta la 13) | §2.1 |
| `LWLock:XactSLRU` | Consultas a `pg_xact` (tuplas sin bits de pista, XID dispersos) | [S28D4](S28D4_TRANSACTION_IDS.md) |
| `Lock:transactionid` | Esperar a que termine la transacción que modificó la fila | §3.1 |
| Escrituras en consultas de lectura | Bits de pista | §2.3 |
| Errores `40001` | Conflictos en lectura repetible o serializable | §3.1 |
| Hinchazón de catálogos | *Slot* lógico con `catalog_xmin` antiguo | §2.5 |

### 5.2. MVCC de PostgreSQL frente a Oracle (implementación)

| Aspecto | PostgreSQL | Oracle (Semana 33) |
| --- | --- | --- |
| Instantánea | `xmin`, `xmax`, `xip`, `subxip` (lista de XID) | Un SCN |
| Coste de la instantánea | Proporcional a las transacciones en curso (con caché desde la 14) | Constante (leer el SCN) |
| Coste de la visibilidad | Por tupla: cabecera, bits de pista, `pg_xact` | Por bloque: ITL y, si hace falta, bloque CR con *undo* |
| Subtransacciones | XID propios; desbordamiento a partir de 64 | *Savepoints* sin coste comparable |
| Conflicto de escritura en lectura confirmada | `EvalPlanQual` | Reinicio de la sentencia (*restart*) |
| Instantáneas compartidas | `pg_export_snapshot` | Consultas *flashback* con un SCN |

---

## 6. Ejemplos ilustrativos

### 6.1. La instantánea actual

```sql
SELECT pg_current_snapshot();                 -- formato xmin:xmax:xip_list
SELECT pg_snapshot_xmin(pg_current_snapshot()), pg_snapshot_xmax(pg_current_snapshot());
```

```text
 pg_current_snapshot
---------------------
 88123004:88123118:88123004,88123050,88123101
```

### 6.2. Sesiones con subtransacciones desbordadas (16+)

```sql
SELECT a.pid, a.usename, a.application_name, s.subxact_count, s.subxact_overflowed,
       now() - a.xact_start AS duracion_tx
FROM   pg_stat_activity a,
       LATERAL pg_stat_get_backend_subxact(a.pid) s           -- en la 17+, por número de proceso según la versión
WHERE  a.backend_type = 'client backend' AND s.subxact_count > 0
ORDER  BY s.subxact_count DESC;
```

(La firma de `pg_stat_get_backend_subxact` cambió de argumento entre versiones: comprobar la documentación de la versión instalada.)

### 6.3. Actividad de `pg_subtrans` y `pg_xact`

```sql
SELECT name, blks_hit, blks_read, blks_zeroed, flushes, truncates
FROM   pg_stat_slru WHERE name IN ('Subtrans', 'Xact', 'MultiXactOffset', 'MultiXactMember');
```

Un aumento fuerte de `blks_read` en `Subtrans` coincidiendo con esperas `SubtransSLRU` confirma el desbordamiento.

### 6.4. PL/pgSQL que crea una subtransacción por fila

```sql
-- Cada iteración entra en un bloque con EXCEPTION: una subtransacción (y un XID) por fila
FOR r IN SELECT * FROM staging.importacion LOOP
  BEGIN
    INSERT INTO app.clientes VALUES (r.*);
  EXCEPTION WHEN unique_violation THEN
    UPDATE app.clientes SET ... WHERE id = r.id;
  END;
END LOOP;

-- Alternativa sin subtransacciones
INSERT INTO app.clientes SELECT * FROM staging.importacion
ON CONFLICT (id) DO UPDATE SET nombre = EXCLUDED.nombre, ...;
```

### 6.5. Instantánea exportada

```sql
-- Sesión 1
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT pg_export_snapshot();                  -- '00000004-0000012A-1'
-- Sesión 2
BEGIN ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION SNAPSHOT '00000004-0000012A-1';
-- Ambas ven exactamente los mismos datos
```

### 6.6. `EvalPlanQual` visible en los resultados

```sql
-- T1
BEGIN; UPDATE app.stock SET cantidad = 0 WHERE producto = 'A'; -- (sin confirmar)
-- T2 (lectura confirmada)
UPDATE app.stock SET cantidad = cantidad - 1 WHERE producto = 'A' AND cantidad > 0;   -- espera
-- T1
COMMIT;
-- T2: UPDATE 0   ← reevaluó "cantidad > 0" sobre la versión nueva (0) y omitió la fila
```

---

## 7. Enfoque profesional DBA

- **Conocer cómo se construyen las instantáneas** y por qué el número de conexiones y de transacciones en curso influye en su coste.
- **Detectar y prevenir el desbordamiento de subtransacciones** (bloques `EXCEPTION` en bucles, *savepoints* automáticos) por su impacto en todo el servidor.
- **Interpretar los horizontes** por tipo de relación para encontrar qué retiene la limpieza de cada cosa.
- **Explicar los conflictos de escritura** (`EvalPlanQual`, `40001`) a los desarrolladores y exigir reintentos en los niveles altos de aislamiento.
- **Entender MVCC en las réplicas** (`KnownAssignedXids`, conflictos).
- **Usar tiempos máximos** en lugar de `old_snapshot_threshold` (eliminado en la 17).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Bloques `EXCEPTION` en bucles de millones de filas | Desbordamiento de subtransacciones, `SubtransSLRU` | SQL por conjuntos, `ON CONFLICT` |
| Controladores con *savepoint* automático por sentencia | Igual | Desactivarlo si no se necesita |
| Miles de conexiones en versiones anteriores a la 14 | CPU en instantáneas | *Pool*, actualizar |
| *Slots* lógicos abandonados | Hinchazón de catálogos | Vigilar `catalog_xmin` |
| Lectura repetible sin reintentos | Errores `40001` sin tratar | Lógica de reintento |
| Suponer que lectura confirmada da una instantánea única para un `UPDATE` | Resultados inesperados | Conocer `EvalPlanQual` |
| `pg_dump` paralelo de horas | Horizonte retenido | Ventanas o copia desde réplica |
| Confiar en `old_snapshot_threshold` tras actualizar a la 17 | Parámetro inexistente: el servidor no arranca con él en la configuración | Eliminarlo y usar tiempos máximos |

---

## 9. Resumen conceptual

- Una instantánea MVCC se construye desde **ProcArray** (`xmin`, `xmax`, `xip`, `subxip`); desde la 14 se **cachea** y el horizonte se calcula de forma perezosa, lo que reduce mucho su coste con muchas conexiones.
- Existen **tipos de instantánea** internos (MVCC, catálogo, *Self*, *Dirty*, *Any*, histórica) para distintos fines.
- La **visibilidad** comprueba `xmin` y `xmax` contra la instantánea y luego contra `pg_xact`, poniendo **bits de pista**; los **combo CID** resuelven creaciones y borrados en la misma transacción.
- Más de **64 subtransacciones** activas en una transacción **desbordan** su caché y obligan a todas las sesiones a consultar `pg_subtrans` (`SubtransSLRU`).
- Los **horizontes** de limpieza se calculan por tipo de relación (catálogos compartidos, catálogos, datos, temporales).
- En lectura confirmada, los conflictos de escritura se resuelven con **`EvalPlanQual`**; en lectura repetible y serializable, con errores **`40001`**.
- Las réplicas reconstruyen las transacciones en curso con **`KnownAssignedXids`**; `old_snapshot_threshold` se eliminó en la 17.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Concurrency Control](https://www.postgresql.org/docs/17/mvcc.html)
- [PostgreSQL 17 — Transaction Isolation (`EvalPlanQual` en lectura confirmada)](https://www.postgresql.org/docs/17/transaction-iso.html)
- [PostgreSQL 17 — Subtransactions](https://www.postgresql.org/docs/17/subxacts.html)
- [PostgreSQL 17 — Snapshot Synchronization Functions](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-SNAPSHOT-SYNCHRONIZATION)
- [PostgreSQL 17 — Release Notes (eliminación de `old_snapshot_threshold`)](https://www.postgresql.org/docs/17/release-17.html)
- [PostgreSQL — código fuente: `src/backend/storage/ipc/procarray.c`, `src/backend/access/heap/heapam_visibility.c`, `src/backend/access/transam/README`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)

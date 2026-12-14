# Tuplas del *heap*: ciclo de vida, bloqueos y cadenas de versiones

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la disposición de la página y la **estructura de la tupla** a nivel de bytes (cabecera, mapa de nulos, alineación, *varlena*, punteros TOAST, límites), la poda y `pageinspect` se estudiaron en [S17D3](S17D3_PAGINAS_TUPLAS.md); las operaciones MVCC básicas y HOT, en [S11D3](S11D3_MVCC.md); la visibilidad, en [S28D1](S28D1_MVCC_PROFUNDO.md). Este documento estudia la tupla **en movimiento**: las **decisiones internas** de `heap_insert`, `heap_update` y `heap_delete` (elección de página, HOT o no HOT, columnas clave modificadas); las **cadenas de versiones** (`t_ctid`) y las **cadenas HOT** con sus punteros redirigidos; los **bloqueos de fila** almacenados en la propia tupla (`FOR KEY SHARE`, `FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE`) y su relación con las claves foráneas; los **MultiXact** como mecanismo de bloqueo compartido; el **coste de leer columnas** (deformación de tuplas, desplazamientos cacheados, orden de las columnas); la representación del **congelamiento**; y la **inspección** detallada de las banderas. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Una fila de PostgreSQL no es un objeto estable en un lugar fijo: es una **cadena de versiones** (tuplas) repartidas por las páginas de la tabla, cada una con su cabecera que indica quién la creó, quién la borró o la bloqueó y dónde está la siguiente. Las operaciones de escritura no "modifican la fila", sino que **añaden versiones**, **marcan** las antiguas y, a veces, **reorganizan** la página.

Comprender este ciclo explica fenómenos de rendimiento concretos:

- Por qué un `UPDATE` que modifica una columna indexada es mucho más caro que uno que no.
- Por qué `SELECT ... FOR UPDATE` **escribe** en la tabla (y genera WAL).
- Por qué las claves foráneas usan `FOR KEY SHARE` y cómo eso evita bloqueos innecesarios.
- Por qué el orden de las columnas afecta al rendimiento de las consultas, no solo al espacio.
- Por qué una tabla muy actualizada se beneficia de un `fillfactor` menor.

---

## 2. Fundamentos y conceptos

### 2.1. `heap_insert`

| Paso | Detalle |
| --- | --- |
| 1. Preparar la tupla | Formar la tupla (y trasladar valores grandes a TOAST si la tupla supera unos 2 KB, `TOAST_TUPLE_THRESHOLD`) |
| 2. Elegir página | **Última página** en la que se insertó (caché de la relación), luego el **FSM** ([S27D1](S27D1_ARQUITECTURA_INTERNA.md)), y si no hay espacio, **ampliar** la relación (con varias páginas a la vez en cargas concurrentes) |
| 3. Insertar | `xmin` = XID actual, `cmin` = comando actual, `xmax` = 0 (con `XMAX_INVALID`), `t_ctid` = su propio TID |
| 4. Mapa de visibilidad | Si la página estaba *all-visible*, **borrar** el bit ([S28D3](S28D3_VISIBILITY_MAP.md)) |
| 5. WAL | Registro `INSERT` (con imagen completa si es la primera modificación tras el *checkpoint*) |
| 6. Índices | El ejecutor inserta una entrada en cada índice |

`COPY ... FREEZE` en una tabla creada o vaciada en la misma transacción inserta tuplas **ya congeladas** y marca las páginas *all-visible* y *all-frozen*, evitando trabajo posterior de `VACUUM` ([S24D3](S24D3_VACUUM_AVANZADO.md)).

### 2.2. `heap_update`: decisiones

| Decisión | Criterio | Efecto |
| --- | --- | --- |
| **¿Qué columnas cambiaron?** | Comparación de los valores antiguos y nuevos de las columnas **indexadas** | Determina si puede ser HOT y el modo de bloqueo |
| **¿Cambió alguna columna clave?** (columnas de índices únicos o de claves primarias referenciables) | `HEAP_KEYS_UPDATED` | Si no cambió, el bloqueo es `FOR NO KEY UPDATE` (compatible con `FOR KEY SHARE` de las claves foráneas) |
| **¿Cabe en la misma página?** | Espacio libre en la página (más de lo que deja `fillfactor` como reserva) | Si cabe y no cambia ninguna columna indexada (salvo de índices de resumen, 16+) → **HOT** |
| **¿HOT?** | Las dos condiciones anteriores | Nueva versión en la misma página, marcada `HEAP_ONLY_TUPLE`; la antigua, `HEAP_HOT_UPDATED`; **sin** entradas nuevas en los índices |
| **¿No HOT?** | Cualquiera de las dos falla | Nueva versión en otra página (o en la misma, pero con entradas en **todos** los índices) |
| **TOAST** | Valores grandes **no modificados** se reutilizan (el puntero TOAST se copia); los modificados se reescriben | Actualizar una columna pequeña de una fila con un `jsonb` enorme no reescribe el `jsonb` |
| Versión antigua | `xmax` = XID actual, `cmax`, `t_ctid` → nueva versión, bits de bloqueo según el modo | — |

### 2.3. `heap_delete`

| Paso | Detalle |
| --- | --- |
| Marcar | `xmax` = XID actual, `t_ctid` sin cambios; los valores TOAST se marcan para su eliminación |
| No elimina físicamente | La tupla sigue ocupando espacio hasta la poda o `VACUUM` |
| Mapa de visibilidad | Borra el bit *all-visible* de la página |
| Índices | **No** se tocan en el borrado: las entradas se eliminan después (limpieza oportunista o `VACUUM`) |

### 2.4. Cadenas de versiones y cadenas HOT

```text
Cadena no HOT (versiones en páginas distintas; cada una con sus entradas de índice):
   índice ──► (p.10, lp 3) v1  xmax=1000  t_ctid=(p.57, lp 8)
   índice ──► (p.57, lp 8) v2  xmax=0     t_ctid=(p.57, lp 8)

Cadena HOT (misma página; el índice apunta a la raíz):
   índice ──► lp 3 ──► v1 HEAP_HOT_UPDATED  t_ctid=(p.10, lp 6)
                      lp 6 ──► v2 HEAP_ONLY_TUPLE, HEAP_HOT_UPDATED  t_ctid=(p.10, lp 9)
                      lp 9 ──► v3 HEAP_ONLY_TUPLE  t_ctid=(p.10, lp 9)
   Tras la poda (v1 y v2 muertas para todos):
   índice ──► lp 3 = LP_REDIRECT → lp 9 ;  lp 6 = LP_UNUSED ;  lp 9 ──► v3
```

| Concepto | Detalle |
| --- | --- |
| Raíz de la cadena HOT | El puntero de línea al que apuntan los índices; tras la poda se convierte en **`LP_REDIRECT`** hacia la versión viva |
| Recorrido | Un acceso por índice llega a la raíz y **sigue la cadena** dentro de la página hasta la versión visible |
| Poda (*pruning*) | Elimina versiones muertas de la cadena y desfragmenta la página **sin** `VACUUM` ni tocar índices; se dispara al acceder a una página con poco espacio libre ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 4.3) |
| Límite | Las cadenas no cruzan páginas: si no hay espacio en la página, la cadena se rompe (actualización no HOT) |

### 2.5. Bloqueos de fila

PostgreSQL **no** tiene una tabla de bloqueos de fila en memoria: el bloqueo se guarda **en la tupla** (`xmax` + bits de `t_infomask`).

| Modo | Lo toma | Bloquea | Compatible con |
| --- | --- | --- | --- |
| **`FOR KEY SHARE`** | Comprobación de **claves foráneas** al insertar o actualizar filas hijas | Que se borre la fila o cambien sus **columnas clave** | `FOR KEY SHARE`, `FOR SHARE`, `FOR NO KEY UPDATE` |
| **`FOR SHARE`** | `SELECT ... FOR SHARE` | Cualquier modificación | `FOR KEY SHARE`, `FOR SHARE` |
| **`FOR NO KEY UPDATE`** | `UPDATE` que no cambia columnas clave; `SELECT ... FOR NO KEY UPDATE` | Otras modificaciones y `FOR SHARE` | `FOR KEY SHARE` |
| **`FOR UPDATE`** | `DELETE`, `UPDATE` de columnas clave, `SELECT ... FOR UPDATE` | Todo | Ninguno |

| Consecuencia | Detalle |
| --- | --- |
| **Bloquear escribe** | `SELECT ... FOR UPDATE` modifica `xmax` y la cabecera de las tuplas: ensucia páginas, genera WAL, borra bits del mapa de visibilidad (*all-frozen*) |
| Esperar un bloqueo de fila | Se espera al **XID** que lo tiene (`Lock:transactionid`) y se registra un bloqueo de tupla breve (`Lock:tuple`) para ordenar a los que esperan ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| Claves foráneas y concurrencia | Gracias a `FOR KEY SHARE` + `FOR NO KEY UPDATE` (9.3+), actualizar columnas no clave del padre no bloquea las inserciones de hijos |
| `SKIP LOCKED`, `NOWAIT` | Saltar filas bloqueadas o fallar inmediatamente: colas de trabajo sobre tablas |

### 2.6. MultiXact

| Aspecto | Detalle |
| --- | --- |
| Problema | `xmax` solo admite **un** XID, pero varias transacciones pueden bloquear la misma fila a la vez (`FOR KEY SHARE` de muchas inserciones de hijos concurrentes) o una puede bloquearla y otra actualizarla |
| Solución | `xmax` guarda un **MultiXactId** (bandera `HEAP_XMAX_IS_MULTI`) que remite a una lista de miembros (XID + modo) en `pg_multixact/offsets` y `pg_multixact/members` |
| Coste | Crear y consultar MultiXact usa las SLRU `MultiXactOffset`/`MultiXactMember` (esperas `LWLock:MultiXact*SLRU`) |
| Riesgo | Contador propio de 32 bits y espacio de miembros limitado: también necesitan congelamiento ([S28D5](S28D5_WRAPAROUND.md)) |
| Origen típico de mucho consumo | Muchas inserciones concurrentes de filas hijas que referencian el **mismo** padre; `SELECT ... FOR SHARE` masivos |

---

## 3. Arquitectura y componentes

### 3.1. Coste de leer columnas: la deformación

Para leer las columnas de una tupla, PostgreSQL la **deforma** (*deform*): recorre los atributos desde el primero, calculando el desplazamiento de cada uno.

| Factor | Efecto |
| --- | --- |
| **Desplazamientos cacheados** (`attcacheoff`) | Si todas las columnas anteriores son de **longitud fija** y **no nulas**, el desplazamiento de una columna es constante y se calcula una vez |
| Columnas de longitud variable o nulas antes | Obligan a recorrer las anteriores en cada tupla para llegar a la columna buscada |
| Columnas leídas | Solo se deforman hasta la última columna necesaria |
| JIT | La compilación JIT puede generar código de deformación específico para la tabla (consultas grandes) |

Consecuencias prácticas sobre el **orden de las columnas**:

| Orden | Efecto |
| --- | --- |
| Columnas de longitud fija y `NOT NULL` primero | Desplazamientos cacheados: acceso más barato |
| Columnas muy consultadas antes que las grandes de longitud variable | Menos recorrido |
| Columnas de 8 bytes antes que las de 4, 2 y 1 | Menos relleno por alineación ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 5.2) |

En tablas enormes con recorridos frecuentes, el orden de las columnas tiene un efecto medible en la CPU, no solo en el espacio.

### 3.2. Representación del congelamiento

| Versión | Representación |
| --- | --- |
| Antes de la 9.4 | `xmin` se **sobrescribía** con `FrozenTransactionId` (2): se perdía el XID original |
| **9.4+** | Se ponen **a la vez** los bits `HEAP_XMIN_COMMITTED` y `HEAP_XMIN_INVALID` (combinación `HEAP_XMIN_FROZEN`); el `xmin` original se **conserva** para diagnóstico |
| `xmax` | Al congelar, los `xmax` de transacciones antiguas abortadas o de bloqueos ya irrelevantes se limpian; los MultiXact antiguos se sustituyen |
| Página | Si todas sus tuplas quedan congeladas, se marca *all-frozen* en el mapa de visibilidad |

### 3.3. Inspección de las banderas

| Función de `pageinspect` | Uso |
| --- | --- |
| `heap_page_items(get_raw_page(rel, n))` | Punteros de línea, cabeceras y datos de todas las tuplas de una página |
| **`heap_tuple_infomask_flags(t_infomask, t_infomask2)`** (13+) | Traduce las máscaras a nombres de banderas (`HEAP_XMIN_COMMITTED`, `HEAP_HOT_UPDATED`, `HEAP_XMAX_LOCK_ONLY`, `HEAP_XMAX_KEYSHR_LOCK`...) y combinadas (`HEAP_XMIN_FROZEN`) |
| `heap_page_item_attrs` | Valores de los atributos en bruto |
| `pgrowlocks` (extensión) | Bloqueos de fila de una tabla (lee la tabla: costoso) |
| `pg_get_multixact_members(mxid)` | Miembros de un MultiXact |

---

## 4. Funcionamiento interno

### 4.1. El mismo `UPDATE`, HOT y no HOT

| Paso | HOT (`UPDATE` de `estado`, no indexada, con espacio en la página) | No HOT (`UPDATE` de `cliente_id`, indexada) |
| --- | --- | --- |
| Nueva versión | Misma página, `HEAP_ONLY_TUPLE` | Misma u otra página |
| Índices | **Ninguna** entrada nueva | Una entrada nueva en **cada** índice de la tabla |
| WAL | Registro `HOT_UPDATE` (pequeño) | Registro `UPDATE` + registros de cada índice |
| Limpieza de la versión antigua | Poda en la página, sin `VACUUM` | `VACUUM` (tabla e índices) |
| Mapa de visibilidad | Borra el bit de la página | Borra el bit de una o dos páginas |
| Estadística | `n_tup_hot_upd` | `n_tup_upd` (y `n_tup_newpage_upd` si va a otra página, 16+) |

### 4.2. Una cola de trabajos con `SKIP LOCKED`

```sql
-- Cada trabajador toma una tarea pendiente sin esperar a las bloqueadas por otros
UPDATE app.cola_tareas SET estado = 'en_proceso', tomado_por = $1, tomado_en = now()
WHERE  id = (SELECT id FROM app.cola_tareas
             WHERE estado = 'pendiente'
             ORDER BY prioridad, id
             FOR UPDATE SKIP LOCKED
             LIMIT 1)
RETURNING *;
```

Cada fila tomada recibe un bloqueo en su `xmax`; los demás trabajadores la saltan. Al ser una tabla con muchísimas actualizaciones, conviene `fillfactor` bajo, índices mínimos (para favorecer HOT) y un autovacuum agresivo.

---

## 5. Conceptos técnicos importantes

### 5.1. Cómo favorecer las actualizaciones HOT

| Medida | Efecto |
| --- | --- |
| `fillfactor` 70–90 en tablas muy actualizadas | Espacio en la página para la nueva versión |
| No indexar columnas que cambian constantemente (si no se buscan por ellas) | Las actualizaciones de esas columnas pueden ser HOT |
| Índices BRIN para columnas monótonas actualizadas (16+) | No impiden HOT |
| Autovacuum y poda al día | Liberan espacio en las páginas |
| Medir | `n_tup_hot_upd / n_tup_upd` por tabla ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) |

### 5.2. Tuplas en PostgreSQL frente a filas en Oracle

| Aspecto | PostgreSQL | Oracle (Semana 33) |
| --- | --- | --- |
| Actualización | Nueva versión completa de la fila | Cambio en el lugar + *undo* de las columnas modificadas |
| Índices en una actualización | Entradas nuevas en todos salvo HOT | Solo los índices de las columnas modificadas |
| Bloqueo de fila | En la tupla (`xmax` + bits) | En el bloque (ITL + byte de bloqueo) |
| Varios bloqueadores | MultiXact | Varias entradas en la ITL |
| Bloquear escribe | Sí (cabecera, WAL) | Sí (ITL, *redo*) |
| Identificador físico | TID (página, puntero) que **cambia** en cada actualización no HOT | `ROWID` estable salvo movimiento de fila |
| Reserva de espacio | `fillfactor` | `PCTFREE` |

---

## 6. Ejemplos ilustrativos

### 6.1. Banderas de las tuplas de una página

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT lp, lp_flags, t_xmin, t_xmax, t_ctid,
       (heap_tuple_infomask_flags(t_infomask, t_infomask2)).raw_flags AS banderas
FROM   heap_page_items(get_raw_page('app.stock', 0))
LIMIT  6;
```

```text
 lp | lp_flags | t_xmin | t_xmax | t_ctid |                 banderas
----+----------+--------+--------+--------+-------------------------------------------------------------
  1 |        1 |  88101 |      0 | (0,1)  | {HEAP_XMIN_COMMITTED,HEAP_XMIN_INVALID,HEAP_XMAX_INVALID}   ← congelada
  2 |        2 |        |        |        |                                                             ← LP_REDIRECT
  3 |        1 |  88120 |  88131 | (0,5)  | {HEAP_XMIN_COMMITTED,HEAP_XMAX_COMMITTED,HEAP_HOT_UPDATED}
  4 |        1 |  88125 |  88140 | (0,4)  | {HEAP_XMIN_COMMITTED,HEAP_XMAX_LOCK_ONLY,HEAP_XMAX_EXCL_LOCK}  ← FOR UPDATE
  5 |        1 |  88131 |      0 | (0,5)  | {HEAP_XMIN_COMMITTED,HEAP_XMAX_INVALID,HEAP_UPDATED,HEAP_ONLY_TUPLE}
  6 |        0 |        |        |        |                                                             ← LP_UNUSED
```

### 6.2. `SELECT ... FOR UPDATE` escribe

```sql
EXPLAIN (ANALYZE, BUFFERS, WAL) SELECT * FROM app.stock WHERE almacen = 3 FOR UPDATE;
--   Buffers: shared hit=1201 dirtied=1180
--   WAL: records=12044 bytes=708211
```

### 6.3. Claves foráneas y modos de bloqueo

```sql
-- Sesión 1: inserta un hijo (toma FOR KEY SHARE sobre el padre 7)
BEGIN; INSERT INTO app.pedidos (cliente_id, total) VALUES (7, 100);
-- Sesión 2: actualiza una columna no clave del padre → FOR NO KEY UPDATE: NO espera
UPDATE app.clientes SET telefono = '...' WHERE id = 7;
-- Sesión 2: borra el padre o cambia su clave → FOR UPDATE: espera a la sesión 1
DELETE FROM app.clientes WHERE id = 7;
```

### 6.4. MultiXact por inserciones concurrentes de hijos

```sql
SELECT t_xmax, (heap_tuple_infomask_flags(t_infomask, t_infomask2)).raw_flags
FROM   heap_page_items(get_raw_page('app.clientes', 0)) WHERE lp = 7;
--  t_xmax = 4012  {HEAP_XMAX_KEYSHR_LOCK, HEAP_XMAX_LOCK_ONLY, HEAP_XMAX_IS_MULTI}

SELECT * FROM pg_get_multixact_members('4012');
--  xid  | mode
-- 88201 | keysh
-- 88203 | keysh
-- 88207 | keysh
```

### 6.5. Proporción HOT y `fillfactor`

```sql
SELECT relname, n_tup_upd, n_tup_hot_upd, n_tup_newpage_upd,
       ROUND(100.0 * n_tup_hot_upd / NULLIF(n_tup_upd, 0), 1) AS pct_hot
FROM   pg_stat_user_tables WHERE n_tup_upd > 100000 ORDER BY n_tup_upd DESC;

ALTER TABLE app.cola_tareas SET (fillfactor = 70);   -- afecta a las páginas nuevas; reescribir para aplicarlo a las existentes
```

### 6.6. Efecto del orden de las columnas en la CPU (prueba)

```sql
CREATE TABLE t_mala  (nota text, extra jsonb, id bigint NOT NULL, importe numeric, flag boolean NOT NULL);
CREATE TABLE t_buena (id bigint NOT NULL, flag boolean NOT NULL, importe numeric, nota text, extra jsonb);
-- Cargar los mismos 10 millones de filas en ambas y comparar:
EXPLAIN (ANALYZE) SELECT sum(id) FROM t_mala;    -- debe deformar nota y extra antes de llegar a id
EXPLAIN (ANALYZE) SELECT sum(id) FROM t_buena;   -- id en desplazamiento fijo
```

---

## 7. Enfoque profesional DBA

- **Entender las decisiones de `heap_update`** (columnas clave, columnas indexadas, espacio en la página) y su coste en índices, WAL y limpieza.
- **Favorecer HOT** con `fillfactor`, índices mínimos y autovacuum al día, midiendo la proporción.
- **Conocer los modos de bloqueo de fila** almacenados en la tupla, su relación con las claves foráneas y que **bloquear escribe**.
- **Vigilar los MultiXact** en patrones de muchas inserciones concurrentes de hijos.
- **Diseñar el orden de las columnas** en tablas grandes pensando en la deformación y el relleno.
- **Inspeccionar** tuplas y banderas con `pageinspect` para confirmar hipótesis en entornos de prueba.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Índices sobre columnas actualizadas constantemente | Sin HOT, hinchazón de índices | Revisar la necesidad |
| `fillfactor` 100 en tablas de colas o estados | Actualizaciones no HOT | 70–90 |
| `SELECT ... FOR UPDATE` masivo | WAL, páginas sucias, pérdida de *all-frozen* | Bloquear solo lo necesario |
| Muchos hijos concurrentes del mismo padre | MultiXact intensivo | Vigilar `mxid_age`, diseño |
| Columnas de longitud variable al principio de tablas enormes | Más CPU en recorridos | Orden adecuado en el diseño |
| `pgrowlocks` sobre tablas grandes | Lectura completa | Solo en diagnóstico puntual |
| `pageinspect` en producción | Requiere superusuario y lee páginas | Entornos de prueba o copias |

---

## 9. Resumen conceptual

- **`heap_insert`** elige página (última usada, FSM, ampliación), crea la tupla con `xmin` y borra el bit *all-visible*; `COPY FREEZE` inserta tuplas ya congeladas.
- **`heap_update`** decide según las **columnas clave** (modo de bloqueo) y las **columnas indexadas** y el **espacio en la página** (HOT); las actualizaciones no HOT añaden entradas en todos los índices; los valores TOAST no modificados se reutilizan.
- Las versiones forman **cadenas** por `t_ctid`; las **cadenas HOT** permanecen en la página, con la raíz convertida en `LP_REDIRECT` tras la **poda**.
- Los **bloqueos de fila** se guardan en la tupla (`FOR KEY SHARE`, `FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE`): bloquear escribe, y las claves foráneas usan el modo más débil; varios bloqueadores requieren **MultiXact**.
- La **deformación** de las tuplas hace que el **orden de las columnas** afecte a la CPU; desde la 9.4, el **congelamiento** se representa con bits que conservan el `xmin` original.
- `pageinspect` (`heap_tuple_infomask_flags`) y `pg_get_multixact_members` permiten inspeccionar todo ello.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Database Page Layout](https://www.postgresql.org/docs/17/storage-page-layout.html)
- [PostgreSQL 17 — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/17/storage-hot.html)
- [PostgreSQL 17 — Explicit Locking: Row-Level Locks](https://www.postgresql.org/docs/17/explicit-locking.html#LOCKING-ROWS)
- [PostgreSQL 17 — pageinspect](https://www.postgresql.org/docs/17/pageinspect.html) y [pgrowlocks](https://www.postgresql.org/docs/17/pgrowlocks.html)
- [PostgreSQL — código fuente: `src/backend/access/heap/README.HOT`, `README.tuplock`, `heapam.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/access/heap)

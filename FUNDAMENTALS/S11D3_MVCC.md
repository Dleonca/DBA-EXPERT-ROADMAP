# MVCC: control de concurrencia multiversión

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia el **control de concurrencia multiversión** (MVCC), el mecanismo con el que PostgreSQL y Oracle permiten que las lecturas no bloqueen a las escrituras ni las escrituras a las lecturas. Se compara en profundidad su implementación, radicalmente distinta en cada motor: en **PostgreSQL**, **versiones de fila en la propia tabla** (cabecera de tupla con `xmin`/`xmax`, instantáneas, reglas de visibilidad, bits de pista, actualizaciones HOT, filas muertas, `VACUUM` y *autovacuum*, mapa de visibilidad, congelamiento y horizonte de limpieza); en **Oracle**, **modificación en el lugar con undo** (SCN, lecturas consistentes y bloques CR, ITL y byte de bloqueo, limpieza diferida de bloques, retención de undo, `ORA-01555`, Flashback Query). Se cubren también la **coherencia de escritura** (qué pasa cuando un `UPDATE` encuentra una fila modificada por otra transacción), MVCC en las **réplicas de lectura** y los problemas operativos típicos (hinchazón, transacciones largas, falta de undo). Las propiedades ACID se vieron en [S11D2](S11D2_ACID.md) y el ciclo de vida de las transacciones en [S11D1](S11D1_TRANSACCIONES.md); los **niveles de aislamiento** y sus anomalías se estudian en [S11D4](S11D4_AISLAMIENTO.md), y los **bloqueos y deadlocks** en [S11D5](S11D5_LOCKS_DEADLOCKS.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Sin MVCC, la forma clásica de aislar transacciones es con **bloqueos de lectura y escritura**: quien lee una fila bloquea su modificación, y quien la modifica bloquea su lectura hasta confirmar. Funciona, pero en un sistema con muchas lecturas y escrituras concurrentes produce **esperas** constantes: un informe que lee millones de filas bloquearía las actualizaciones, y una actualización pendiente bloquearía a los lectores.

El **control de concurrencia multiversión** resuelve el problema manteniendo **varias versiones** de los datos:

- Quien **escribe** crea una versión nueva (o guarda la anterior).
- Quien **lee** ve la versión que corresponde a su **instantánea** (*snapshot*): el estado de los datos confirmado en un momento concreto.
- Por tanto, **las lecturas no bloquean a las escrituras y las escrituras no bloquean a las lecturas**. Solo las escrituras sobre la misma fila se bloquean entre sí ([S11D5](S11D5_LOCKS_DEADLOCKS.md)).

PostgreSQL y Oracle usan MVCC, pero con diseños opuestos que determinan buena parte de su operación diaria:

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Dónde viven las versiones antiguas | En la **propia tabla**, junto a las actuales | En el **undo**, separado de la tabla |
| Cómo se reconstruye una versión antigua | Ya existe: basta con elegir la versión visible | Se **reconstruye** aplicando undo a una copia del bloque |
| Limpieza | **`VACUUM`** elimina las versiones muertas | El undo **caduca** y se reutiliza automáticamente |
| Problema típico | **Hinchazón** (*bloat*) de tablas e índices | **`ORA-01555: snapshot too old`** |
| Lo que agrava el problema | Transacciones largas que impiden la limpieza | Consultas largas cuyo undo ya se reutilizó |

Para un DBA, entender MVCC es imprescindible para explicar por qué una tabla de PostgreSQL ocupa el triple de lo esperado, por qué una consulta de Oracle falla tras dos horas, por qué una transacción abandonada degrada todo el servidor o por qué una réplica cancela consultas.

---

## 2. Fundamentos y conceptos

### 2.1. Instantánea (*snapshot*)

Una **instantánea** define qué cambios son visibles para una sentencia o transacción: todos los confirmados **antes** de tomarla y ninguno posterior ni de transacciones aún en curso (salvo los de la propia transacción).

| Motor | Representación de la instantánea |
| --- | --- |
| **PostgreSQL** | Tres elementos: `xmin` (el XID más antiguo aún en curso; todo lo anterior está terminado), `xmax` (el primer XID todavía no asignado; todo lo posterior es invisible) y la lista **`xip`** de XID en curso entre ambos. Se obtiene recorriendo el *ProcArray* ([S11D1](S11D1_TRANSACCIONES.md), sección 3.1) |
| **Oracle** | Un único **SCN**: son visibles los cambios confirmados con un SCN de confirmación menor o igual que el SCN de la instantánea |

**Cuándo** se toma la instantánea depende del nivel de aislamiento:

| Nivel | Instantánea |
| --- | --- |
| Lectura confirmada (por defecto en ambos) | **Por sentencia**: cada sentencia ve lo confirmado al empezar **esa sentencia** |
| Lectura repetible (PostgreSQL) / `SERIALIZABLE` (ambos) / `READ ONLY` (Oracle) | **Por transacción**: todas las sentencias ven lo confirmado al empezar la **primera sentencia** de la transacción |

En ambos casos, una sentencia **nunca** ve un estado a medias: todas sus filas se leen con la misma instantánea (**lectura consistente a nivel de sentencia**), aunque la consulta dure horas y otras transacciones modifiquen los datos mientras tanto.

### 2.2. Versión de fila en PostgreSQL: la cabecera de tupla

Cada versión de fila (**tupla**) del *heap* tiene una cabecera de 23 bytes (más alineación) con:

| Campo | Significado |
| --- | --- |
| **`t_xmin`** | XID de la transacción que **creó** esta versión (`INSERT`, o `UPDATE` que la generó) |
| **`t_xmax`** | XID de la transacción que la **borró** o **reemplazó** (`DELETE`, `UPDATE`), o que la **bloqueó** (`SELECT ... FOR UPDATE`); 0 si ninguna |
| `t_cid` | Identificador de **comando** dentro de la transacción (`cmin`/`cmax`), para que una sentencia no vea sus propios cambios a medias |
| **`t_ctid`** | Puntero (página, posición) a **la versión siguiente** de la fila; apunta a sí misma si es la última |
| `t_infomask`, `t_infomask2` | Indicadores: **bits de pista** (`xmin` confirmado/abortado, `xmax` confirmado/abortado), tupla congelada, `xmax` es solo un bloqueo, `xmax` es un *MultiXact*, actualización HOT... |
| `t_hoff` | Desplazamiento hasta los datos (tras el mapa de nulos) |

Estos campos son visibles como **columnas de sistema** (`xmin`, `xmax`, `ctid`, `cmin`, `cmax`) en cualquier consulta, y la extensión `pageinspect` permite ver todas las versiones de una página, incluidas las invisibles.

### 2.3. Operaciones en PostgreSQL

| Operación | Efecto en el *heap* |
| --- | --- |
| `INSERT` | Nueva tupla con `xmin = XID actual`, `xmax = 0` |
| `DELETE` | Fija `xmax = XID actual` en la tupla; **no** la elimina físicamente |
| `UPDATE` | Fija `xmax` en la versión antigua y crea una **versión nueva** completa (con todas sus columnas) con `xmin = XID actual`; el `ctid` de la antigua apunta a la nueva |
| `ROLLBACK` | Nada en el *heap*: el XID se marca abortado en `pg_xact`; sus tuplas nuevas quedan muertas y sus `xmax` se ignoran |

Por tanto, **un `UPDATE` en PostgreSQL es, físicamente, un `INSERT` más un `DELETE` lógico**: escribe la fila entera, deja una versión muerta y, salvo que sea una actualización HOT (sección 3.3), añade entradas en **todos** los índices de la tabla.

### 2.4. Reglas de visibilidad en PostgreSQL (simplificadas)

Una tupla es visible para una instantánea si:

1. Su **`xmin`** está **confirmado** y es "anterior" a la instantánea (no está en curso según ella), **o** es la propia transacción y el comando que la creó es anterior al actual; **y**
2. Su **`xmax`** es 0, **o** corresponde a una transacción **abortada**, **o** a una transacción **en curso o posterior** según la instantánea, **o** es solo un bloqueo de fila (no un borrado).

Para saber si un XID está confirmado o abortado, se consulta `pg_xact`; para evitar esa consulta repetida, la primera lectura que lo averigua fija un **bit de pista** en la cabecera de la tupla. Consecuencia práctica: **la primera lectura de filas recién cargadas escribe** (fija los bits de pista y ensucia las páginas), lo que explica escrituras inesperadas en consultas de solo lectura tras una carga masiva.

### 2.5. Versión de fila en Oracle: cambio en el lugar y undo

Oracle mantiene **una sola versión actual** de cada fila en el bloque de datos y guarda las anteriores, de forma indirecta, en el **undo**:

| Operación | Efecto |
| --- | --- |
| `INSERT` | Fila nueva en el bloque; el undo registra "borrar esta fila" |
| `DELETE` | La fila se marca como borrada; el undo guarda la fila completa |
| `UPDATE` | Las columnas se modifican **en el lugar**; el undo guarda los **valores anteriores** de las columnas cambiadas |
| `ROLLBACK` | Se aplica el undo para restaurar los valores ([S11D2](S11D2_ACID.md), sección 3.2) |

Cada bloque de datos tiene en su cabecera la **ITL** (*Interested Transaction List*), con una entrada por transacción que tiene filas modificadas o bloqueadas en él: el XID, la **dirección del undo** (UBA) de su último cambio en el bloque, el número de filas bloqueadas y, tras confirmar, el SCN de confirmación (o una cota superior). Cada fila tiene un **byte de bloqueo** que apunta a la entrada de la ITL de la transacción que la modificó.

### 2.6. Lectura consistente en Oracle

Cuando una sentencia con SCN de instantánea `S` lee un bloque:

1. Si ninguna transacción del ITL está activa y todos los cambios del bloque están confirmados con SCN ≤ `S`, lee el bloque **tal cual** (*current* o consistente directamente).
2. Si hay cambios **posteriores** a `S` o **no confirmados**, crea una **copia del bloque** en la *buffer cache* (un **bloque CR**, *consistent read*) y le **aplica el undo** (siguiendo los punteros de la ITL) hasta reconstruir el estado del bloque en el SCN `S`.
3. Lee las filas de esa copia.

Esto tiene coste: cada bloque CR exige leer bloques de undo (posiblemente del disco) y CPU. Estadísticas como `consistent gets` y `data blocks consistent reads - undo records applied` en `V$SYSSTAT`/`V$SESSTAT` lo reflejan. Una consulta que lee una tabla muy modificada mientras se ejecuta puede hacer mucho más trabajo que la misma consulta sobre datos estables.

### 2.7. Lectura consistente frente a lectura actual

Ambos motores distinguen entre:

- **Lectura consistente**: la versión según la instantánea (lo que usan las consultas).
- **Lectura actual** (*current mode*): la versión **más reciente** de la fila, confirmada o no, que es la que hay que modificar. Un `UPDATE` localiza las filas con una lectura consistente, pero las modifica en su versión actual.

Cuando ambas difieren (otra transacción modificó la fila después de la instantánea), entra en juego la **coherencia de escritura** (sección 4.4).

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: componentes de MVCC

| Componente | Función |
| --- | --- |
| Cabeceras de tupla | `xmin`, `xmax`, `ctid`, bits de pista |
| `pg_xact`, `pg_subtrans`, `pg_multixact` | Estado de las transacciones, subtransacciones y bloqueos compartidos |
| ProcArray | Transacciones en curso para construir instantáneas |
| **`VACUUM`** / **autovacuum** | Elimina versiones muertas, actualiza el mapa de visibilidad y de espacio libre, congela XID antiguos |
| **Mapa de visibilidad** (`_vm`) | 2 bits por página: *all-visible* (todas las tuplas visibles para todos) y *all-frozen* (todas congeladas) |
| **Mapa de espacio libre** (`_fsm`) | Espacio reutilizable en cada página |
| Poda de página (*page pruning*) | Limpieza oportunista de versiones muertas dentro de una página durante lecturas y escrituras normales |

### 3.2. Filas muertas, horizonte y `VACUUM`

Una versión es **muerta** cuando ninguna instantánea, presente o futura, puede verla: su `xmax` está confirmado y es anterior al **horizonte** (*xmin horizon*), es decir, al XID más antiguo que alguna instantánea todavía puede necesitar.

`VACUUM` (manual o por autovacuum):

1. Recorre las páginas de la tabla (saltando las marcadas *all-visible* en el mapa de visibilidad, salvo cuando debe congelar).
2. Elimina las tuplas muertas cuyo `xmax` es anterior al horizonte y libera su espacio para **reutilizarlo** (no lo devuelve al sistema operativo, salvo las páginas vacías al final de la tabla).
3. Elimina las entradas de índice que apuntaban a ellas.
4. Actualiza el mapa de visibilidad, el de espacio libre y las estadísticas (`n_dead_tup`).
5. **Congela** las tuplas suficientemente antiguas (sección 3.4).

`VACUUM FULL` (o herramientas como `pg_repack`) reescribe la tabla completa compactándola: sí devuelve el espacio, pero `VACUUM FULL` toma un **bloqueo exclusivo** que impide incluso las lecturas.

**Qué retiene el horizonte** (y, por tanto, impide limpiar):

| Causa | Dónde se ve |
| --- | --- |
| Transacciones largas o **abandonadas** (`idle in transaction`) | `pg_stat_activity.backend_xmin`, `xact_start` |
| Consultas largas en lectura repetible o serializable | Igual |
| **Ranuras de replicación** sin consumir | `pg_replication_slots.xmin`, `catalog_xmin` |
| Réplicas con **`hot_standby_feedback = on`** que ejecutan consultas largas | `pg_stat_replication.backend_xmin` |
| **Transacciones preparadas** olvidadas | `pg_prepared_xacts` |

Una sola transacción abierta durante horas en un sistema muy activo hace que las filas muertas de **todas** las tablas de la base (y, para los catálogos compartidos, del clúster) se acumulen, con hinchazón y degradación generalizadas.

### 3.3. Actualizaciones HOT

Una **actualización HOT** (*Heap-Only Tuple*) se produce cuando:

- **No** se modifica ninguna columna indexada (desde PostgreSQL 16, se admite si solo cambian columnas cubiertas por índices de resumen como BRIN), **y**
- Hay **espacio libre en la misma página** para la nueva versión.

En ese caso, la nueva versión se coloca en la misma página, **no se crean entradas nuevas en los índices** (los índices siguen apuntando a la versión raíz, y se sigue la cadena HOT dentro de la página) y la versión antigua puede eliminarse por **poda de página** sin esperar a `VACUUM`.

Las actualizaciones HOT reducen mucho el coste de los `UPDATE` y la hinchazón de los índices. Se favorecen:

- Dejando espacio libre en las páginas con **`fillfactor`** < 100 en tablas muy actualizadas (por ejemplo, 80–90).
- Evitando índices innecesarios sobre columnas que se actualizan con frecuencia.

`pg_stat_user_tables.n_tup_hot_upd` frente a `n_tup_upd` mide la proporción.

### 3.4. Congelamiento y reinicio circular de XID

Los XID tienen 32 bits y se comparan de forma **circular** (cada XID ve unos 2 000 millones de XID como "pasados" y otros tantos como "futuros"). Una tupla con un `xmin` muy antiguo podría pasar a parecer "del futuro" y volverse invisible. Para evitarlo, `VACUUM` **congela** las tuplas antiguas (marca que su `xmin` es anterior a todo, con un bit en `t_infomask`), y la base registra el XID congelado más antiguo de cada tabla (`pg_class.relfrozenxid`) y base de datos (`pg_database.datfrozenxid`).

| Parámetro | Por defecto | Efecto |
| --- | --- | --- |
| `vacuum_freeze_min_age` | 50 millones | Edad mínima para congelar una tupla en un `VACUUM` normal |
| `vacuum_freeze_table_age` | 150 millones | Edad de la tabla a partir de la cual `VACUUM` recorre todas las páginas no congeladas (vacío "agresivo") |
| `autovacuum_freeze_max_age` | 200 millones | Edad a partir de la cual se lanza un autovacuum **forzado** para evitar el reinicio circular, aunque autovacuum esté desactivado en la tabla |
| `vacuum_failsafe_age` | 1 600 millones | Modo de emergencia: `VACUUM` omite tareas no esenciales para congelar lo antes posible |

Si la edad se acerca al límite (unos 2 000 millones), PostgreSQL emite advertencias y, finalmente, **deja de asignar XID** (rechaza las escrituras) para proteger los datos, hasta que se ejecute `VACUUM`. Los `MultiXact` tienen un mecanismo análogo. Ya se introdujo en [S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 4.7; aquí importa su relación con MVCC: **el congelamiento es parte del mantenimiento de las versiones**, y lo que retiene el horizonte también impide congelar.

### 3.5. Autovacuum

Autovacuum lanza `VACUUM` y `ANALYZE` automáticamente en cada tabla cuando:

```text
filas muertas > autovacuum_vacuum_threshold (50) + autovacuum_vacuum_scale_factor (0,2) × filas de la tabla
```

y también por inserciones (`autovacuum_vacuum_insert_threshold`/`_scale_factor`, para mantener el mapa de visibilidad de tablas que solo reciben inserciones) y por edad de congelamiento. PostgreSQL 18 añade un tope absoluto al umbral por filas muertas (`autovacuum_vacuum_max_threshold`), útil en tablas enormes donde el 20 % es demasiado.

| Parámetro | Ajuste habitual |
| --- | --- |
| `autovacuum_vacuum_scale_factor` | Reducirlo (por tabla) en tablas grandes y muy actualizadas (0,01–0,05) |
| `autovacuum_vacuum_cost_limit` / `_cost_delay` | Aumentar el límite para que autovacuum trabaje más rápido en hardware moderno |
| `autovacuum_max_workers` | Más trabajadores si hay muchas tablas activas |
| `maintenance_work_mem` / `autovacuum_work_mem` | Memoria para los identificadores de tuplas muertas (más memoria, menos pasadas por los índices) |

Desactivar autovacuum (global o por tabla) es casi siempre un error: la hinchazón y el riesgo de reinicio circular llegan inevitablemente.

### 3.6. Oracle: componentes de MVCC

| Componente | Función |
| --- | --- |
| **Tablespace de undo** y segmentos de undo | Imágenes anteriores de los cambios; tabla de transacciones en la cabecera de cada segmento |
| **ITL** de cada bloque | Transacciones con filas modificadas o bloqueadas en el bloque; puntero al undo |
| Byte de bloqueo de cada fila | Entrada de la ITL que la bloquea |
| Bloques **CR** en la *buffer cache* | Versiones reconstruidas de bloques para lecturas consistentes |
| **`UNDO_RETENTION`** | Tiempo objetivo (segundos, por defecto 900) durante el cual conservar el undo confirmado |
| Ajuste automático de la retención | Con undo de tamaño fijo, Oracle ajusta la retención al máximo que permite el espacio (`TUNED_UNDORETENTION`) |
| **`RETENTION GUARANTEE`** | Garantiza la retención aunque las transacciones nuevas fallen por falta de espacio |

### 3.7. Estados del undo y `ORA-01555`

| Estado de una extensión de undo | Significado |
| --- | --- |
| `ACTIVE` | Pertenece a una transacción en curso: **nunca** se sobrescribe |
| `UNEXPIRED` | De una transacción confirmada, dentro del periodo de retención: se intenta conservar |
| `EXPIRED` | Confirmada y fuera de la retención: reutilizable |

Si una consulta necesita reconstruir un bloque en un SCN cuyo undo **ya se reutilizó**, falla con **`ORA-01555: snapshot too old`**. Causas habituales:

- Consultas **más largas** que la retención efectiva del undo.
- Undo **demasiado pequeño** para el volumen de cambios, que obliga a reutilizar undo `UNEXPIRED`.
- Procesos que **confirman con frecuencia mientras recorren un cursor abierto** sobre la misma tabla que modifican (*fetch across commit*): el propio proceso genera y libera undo que su cursor necesitará.
- **Limpieza diferida** de bloques (sección 4.3) que necesita consultar tablas de transacciones ya sobrescritas.

Lo contrario, un undo insuficiente para las **transacciones activas**, produce `ORA-30036: unable to extend segment ... in undo tablespace`.

### 3.8. Flashback Query: MVCC al servicio del usuario

Como el undo conserva el pasado reciente, Oracle permite **consultar datos en un momento anterior**:

| Funcionalidad | Uso |
| --- | --- |
| `SELECT ... AS OF TIMESTAMP` / `AS OF SCN` | Ver una tabla tal como estaba (recuperar filas borradas por error) |
| `VERSIONS BETWEEN` | Historial de versiones de las filas en un intervalo |
| `FLASHBACK TABLE ... TO TIMESTAMP` | Devolver la tabla a un estado anterior (requiere `ROW MOVEMENT`) |
| Flashback Transaction Query | Ver los cambios de una transacción y el SQL para deshacerlos |
| `ORA_ROWSCN` | Pseudocolumna con un SCN aproximado (por bloque, o por fila con `ROWDEPENDENCIES`) del último cambio |

Todas dependen de que el undo siga disponible. PostgreSQL no ofrece un equivalente integrado: las versiones antiguas no son accesibles con SQL normal y `VACUUM` las elimina; la recuperación de datos borrados requiere recuperación a un punto en el tiempo o réplicas con retraso.

---

## 4. Funcionamiento interno

### 4.1. Una actualización paso a paso en PostgreSQL

Tabla `cuenta`, fila `(id = 7, saldo = 100)` creada por el XID 900 (confirmado). La transacción 1000 ejecuta `UPDATE cuenta SET saldo = 80 WHERE id = 7`:

```text
Página 12 antes:
  (12,3)  xmin=900  xmax=0     ctid=(12,3)  saldo=100

Página 12 después del UPDATE (HOT, mismo bloque):
  (12,3)  xmin=900  xmax=1000  ctid=(12,5)  saldo=100   ← versión antigua
  (12,5)  xmin=1000 xmax=0     ctid=(12,5)  saldo=80    ← versión nueva
```

| Lector | Instantánea | Ve |
| --- | --- | --- |
| La propia transacción 1000 | — | `saldo = 80` |
| Otra sesión, antes del `COMMIT` de 1000 | 1000 en curso | `saldo = 100` (`xmax` en curso → la antigua sigue visible; `xmin` de la nueva en curso → invisible) |
| Otra sesión, después del `COMMIT`, en lectura confirmada | 1000 terminado | `saldo = 80` |
| Una transacción en lectura repetible iniciada antes del `COMMIT` | 1000 en curso en su instantánea | `saldo = 100` hasta que termine |

Cuando ninguna instantánea pueda ver la versión `(12,3)`, la poda de página o `VACUUM` la eliminarán.

### 4.2. La misma actualización en Oracle

```text
Bloque antes:     ITL: (vacía)            Fila 7: lock=0  saldo=100
Bloque después:   ITL1: XID=5.12.3301, UBA→undo, activa   Fila 7: lock=ITL1  saldo=80
Undo:             "fila 7: saldo era 100"
```

| Lector | Ve |
| --- | --- |
| La propia transacción | `saldo = 80` (lectura actual) |
| Otra sesión, antes del `COMMIT` | Encuentra la ITL activa → crea un bloque CR y aplica el undo → `saldo = 100` |
| Otra sesión, después del `COMMIT`, con instantánea posterior | `saldo = 80` |
| Una consulta iniciada antes del `COMMIT` y aún en curso | Reconstruye el bloque en su SCN → `saldo = 100`, mientras el undo exista |

### 4.3. Limpieza diferida de bloques en Oracle

Al confirmar, Oracle marca la transacción como confirmada en la **tabla de transacciones** del segmento de undo, pero **no** visita todos los bloques modificados para limpiar sus ITL (podrían ser millones y estar ya fuera de la caché). Solo limpia rápidamente los que siguen en la caché (*fast commit cleanout*), y deja los demás para la **siguiente lectura**:

- La primera sesión que lee un bloque con una ITL "aparentemente activa" consulta la tabla de transacciones, comprueba que está confirmada y **limpia** la ITL y los bytes de bloqueo: una lectura que **genera redo** y ensucia el bloque.
- Es el análogo de los bits de pista de PostgreSQL: en ambos motores, la primera lectura tras una gran carga o actualización hace trabajo de escritura.
- Si la ranura de la tabla de transacciones ya se reutilizó, Oracle necesita deducir una cota del SCN de confirmación; si no puede, se produce `ORA-01555` (variante por limpieza diferida).

### 4.4. Coherencia de escritura: actualizar una fila que cambió

Una sentencia `UPDATE ... WHERE estado = 'PENDIENTE'` en lectura confirmada encuentra una fila que otra transacción **ha modificado y confirmado** después de su instantánea (o que está modificando: en ese caso, primero **espera** a que la otra termine).

| Motor | Comportamiento en lectura confirmada |
| --- | --- |
| **PostgreSQL** | Si la otra transacción confirmó un `UPDATE`, sigue la cadena de `ctid` hasta la versión **más reciente**, **vuelve a evaluar** la condición `WHERE` sobre ella (mecanismo *EvalPlanQual*) y la actualiza solo si sigue cumpliéndola. Si la borró, la omite. El resto de filas de la sentencia se siguen leyendo con la instantánea original |
| **Oracle** | Compara la versión de lectura consistente con la versión actual. Si las columnas usadas para localizar la fila han cambiado y ya no cumplen la condición, Oracle **reinicia la sentencia completa** (*write consistency restart*): deshace lo hecho por ella, toma una **nueva instantánea**, y la vuelve a ejecutar, esta vez bloqueando las filas para evitar más reinicios |

| Motor | Comportamiento en lectura repetible / serializable |
| --- | --- |
| **PostgreSQL** | Error **`could not serialize access due to concurrent update`** (SQLSTATE `40001`): la transacción debe reintentarse |
| **Oracle** (`SERIALIZABLE`) | Error **`ORA-08177: can't serialize access for this transaction`** |

Consecuencias: en lectura confirmada, PostgreSQL puede producir resultados que no corresponden a ninguna instantánea única (unas filas evaluadas con la instantánea original y otras con su versión más reciente); Oracle evita esa mezcla a costa de reejecutar la sentencia (con efectos visibles si la sentencia dispara disparadores, que se ejecutan de nuevo). Las anomalías resultantes se estudian en [S11D4](S11D4_AISLAMIENTO.md).

### 4.5. MVCC en las réplicas de lectura

**PostgreSQL (*hot standby*):** la réplica aplica el WAL del primario, incluida la **limpieza** que hizo `VACUUM` allí. Si una consulta en la réplica necesita versiones que el WAL va a eliminar, hay un **conflicto de recuperación**:

| Opción | Efecto |
| --- | --- |
| `max_standby_streaming_delay` (30 s por defecto) | La réplica **retrasa** la aplicación del WAL hasta ese tiempo; después **cancela** la consulta: `canceling statement due to conflict with recovery` |
| `hot_standby_feedback = on` | La réplica informa al primario de su `xmin` y el primario **no limpia** esas versiones: sin cancelaciones, pero las consultas largas de la réplica causan **hinchazón en el primario** |
| `pg_stat_database_conflicts` | Estadísticas de cancelaciones por tipo de conflicto |

**Oracle (Active Data Guard):** la standby usa el **undo** replicado para las lecturas consistentes en el SCN aplicado (*query SCN*). Las consultas largas pueden recibir `ORA-01555` si el undo necesario se reutilizó en el primario; la retención de undo debe dimensionarse también pensando en las consultas de la standby.

### 4.6. MVCC e índices

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Información de visibilidad en el índice | **No**: las entradas no tienen `xmin`/`xmax`; hay que visitar el *heap* para saber si la fila es visible | Los bloques de índice también tienen ITL y se reconstruyen con undo para lecturas consistentes |
| Exploraciones solo de índice | Posibles **solo** para páginas marcadas *all-visible* en el mapa de visibilidad; si no, se visita el *heap* (`Heap Fetches` en `EXPLAIN ANALYZE`) | Habituales (*index fast full scan*, índices de cobertura) |
| Entradas obsoletas | Cada versión no HOT añade entradas; `VACUUM` y la **eliminación ascendente** (*bottom-up deletion*, 14+) las limpian | Las entradas se marcan borradas y el espacio se reutiliza en el bloque |

En PostgreSQL, las exploraciones solo de índice dependen de que `VACUUM` mantenga al día el mapa de visibilidad, otro motivo para un autovacuum bien ajustado.

---

## 5. Conceptos técnicos importantes

### 5.1. Hinchazón (*bloat*) en PostgreSQL

La **hinchazón** es el espacio ocupado por versiones muertas o por huecos que aún no se han reutilizado:

| Causa | Remedio |
| --- | --- |
| Autovacuum que no da abasto (umbral demasiado alto, límite de coste bajo) | Ajuste por tabla y global |
| Horizonte retenido (transacciones largas, ranuras, réplicas con *feedback*, transacciones preparadas) | Eliminar la causa; `idle_in_transaction_session_timeout`, `transaction_timeout` (17+) |
| `UPDATE` masivos de toda la tabla | Lotes con `VACUUM` entre ellos, o recrear la tabla |
| Pocas actualizaciones HOT | `fillfactor`, revisar índices |

Una vez que la tabla está hinchada, `VACUUM` normal libera el espacio para reutilizarlo pero **no reduce** el tamaño del archivo; para recuperarlo se usa `pg_repack` (en línea), `VACUUM FULL` o `CLUSTER` (con bloqueo exclusivo). La hinchazón se estima con `pgstattuple` (exacto, pero lee la tabla) o con consultas de estimación basadas en las estadísticas.

### 5.2. Dimensionamiento del undo en Oracle

El tamaño del undo necesario depende del **ritmo de generación de undo** y de la **consulta más larga** que deba soportar (incluidas las de la standby y las de Flashback Query):

```text
espacio de undo ≈ bloques de undo por segundo × retención necesaria (segundos) × tamaño de bloque
```

`V$UNDOSTAT` (una fila cada 10 minutos) proporciona los datos:

| Columna | Significado |
| --- | --- |
| `UNDOBLKS` | Bloques de undo consumidos en el intervalo |
| `MAXQUERYLEN` | Duración de la consulta más larga (segundos) |
| `TUNED_UNDORETENTION` | Retención efectiva calculada por Oracle |
| `SSOLDERRCNT` | Errores `ORA-01555` en el intervalo |
| `NOSPACEERRCNT` | Errores por falta de espacio de undo |
| `ACTIVEBLKS`, `UNEXPIREDBLKS`, `EXPIREDBLKS` | Distribución del undo por estado |

### 5.3. Transacciones largas: el enemigo común

En ambos motores, una transacción o consulta muy larga tiene un coste que va más allá de sí misma:

| Efecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Sobre el mantenimiento | Impide a `VACUUM` limpiar en **toda** la base; hinchazón global | Retiene undo `ACTIVE` (si escribe) o exige retener `UNEXPIRED` (si lee) |
| Sobre otras consultas | Más versiones que examinar; índices y tablas más grandes | Más reconstrucciones CR para las lecturas que tocan bloques modificados |
| Sobre sí misma | — | `ORA-01555` si el undo se reutiliza |
| Sobre los identificadores | Impide congelar: riesgo de reinicio circular | — |

### 5.4. Elegir el patrón de escritura según el motor

| Patrón | PostgreSQL | Oracle |
| --- | --- | --- |
| Actualizar con frecuencia una columna de una fila "caliente" (contadores) | Cada actualización crea una versión; con HOT y poda de página es asumible, pero muchas versiones por segundo de una fila generan contención y cadenas largas | Cambio en el lugar, undo pequeño; la contención es por el bloqueo de la fila |
| `UPDATE` masivo de toda una tabla | Duplica el tamaño de la tabla hasta `VACUUM` (y los índices, sin HOT); suele ser mejor crear una tabla nueva o hacerlo por lotes | Genera undo proporcional a los cambios; riesgo de `ORA-30036` y de `ORA-01555` en otras consultas |
| `DELETE` masivo | Deja todas las versiones muertas hasta `VACUUM`; mejor particionar y eliminar particiones | Genera undo con las filas completas; mejor particionar |
| Tablas de cola (inserción y borrado constantes) | Requieren autovacuum agresivo | Funcionan bien; vigilar la fragmentación de índices |

### 5.5. Comparación de conjunto

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Almacenamiento de versiones | En la tabla | En el undo |
| `UPDATE` | Escribe la fila completa nueva | Escribe solo las columnas cambiadas + undo |
| `ROLLBACK` | Instantáneo | Proporcional al trabajo |
| Lectura de datos antiguos | Elegir la versión visible | Reconstruir con undo |
| Mantenimiento | `VACUUM` (autovacuum) imprescindible | Undo autogestionado; dimensionar el tablespace |
| Error característico | Hinchazón, riesgo de reinicio circular de XID | `ORA-01555`, `ORA-30036` |
| Acceso a datos pasados con SQL | No | Flashback Query |
| Coherencia de escritura en lectura confirmada | Revaluación de la fila (*EvalPlanQual*) | Reinicio de la sentencia |
| Réplicas de lectura | Conflictos de recuperación o *feedback* con hinchazón | `ORA-01555` según el undo |

---

## 6. Ejemplos ilustrativos

### 6.1. Ver las versiones con las columnas de sistema (PostgreSQL)

```sql
CREATE TABLE cuenta (id int PRIMARY KEY, saldo numeric);
INSERT INTO cuenta VALUES (7, 100);
SELECT ctid, xmin, xmax, * FROM cuenta;
--  ctid  | xmin | xmax | id | saldo
--  (0,1) | 901  | 0    |  7 |   100

BEGIN;
UPDATE cuenta SET saldo = 80 WHERE id = 7;
SELECT ctid, xmin, xmax, * FROM cuenta;
--  (0,2) | 902  | 0    |  7 |    80      ← la transacción ve su nueva versión

-- En otra sesión, antes del COMMIT:
SELECT ctid, xmin, xmax, * FROM cuenta;
--  (0,1) | 901  | 902  |  7 |   100      ← versión antigua, con xmax de la transacción en curso
```

La otra sesión ve la versión antigua con `xmax = 902`: está "siendo reemplazada" por una transacción aún no confirmada.

### 6.2. Todas las versiones de una página con `pageinspect`

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;

SELECT lp, t_xmin, t_xmax, t_ctid,
       (t_infomask & 256) > 0  AS xmin_confirmado,     -- HEAP_XMIN_COMMITTED
       (t_infomask & 2048) > 0 AS xmax_invalido         -- HEAP_XMAX_INVALID
FROM   heap_page_items(get_raw_page('cuenta', 0));
--  lp | t_xmin | t_xmax | t_ctid | xmin_confirmado | xmax_invalido
--   1 |    901 |    902 | (0,2)  | t               | f
--   2 |    902 |      0 | (0,2)  | f               | t
```

Se ven ambas versiones, el encadenamiento por `t_ctid` y los bits de pista (resultados ilustrativos; dependen de si alguna lectura ya fijó los bits).

### 6.3. La instantánea actual (PostgreSQL)

```sql
SELECT pg_current_snapshot();
-- 734512890:734512912:734512895,734512901
--  xmin       xmax      XID en curso entre ambos
```

Las transacciones 734512895 y 734512901 estaban en curso al tomar la instantánea: sus cambios son invisibles aunque confirmen más tarde, hasta que se tome una nueva instantánea.

### 6.4. Qué retiene el horizonte de limpieza

```sql
-- Sesiones con instantánea o XID antiguos
SELECT pid, usename, state, now() - xact_start AS duracion,
       backend_xid, backend_xmin, left(query, 60) AS consulta
FROM   pg_stat_activity
WHERE  backend_xmin IS NOT NULL
ORDER  BY age(backend_xmin) DESC
LIMIT  5;

-- Ranuras de replicación que retienen el horizonte
SELECT slot_name, active, xmin, catalog_xmin, age(xmin) AS edad_xmin
FROM   pg_replication_slots;

-- Transacciones preparadas
SELECT gid, prepared, owner FROM pg_prepared_xacts;
```

La sesión con mayor `age(backend_xmin)` es la que más limita lo que `VACUUM` puede limpiar. Una sesión `idle in transaction` desde hace horas es la causa más frecuente.

### 6.5. Filas muertas, autovacuum y actualizaciones HOT

```sql
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 1) AS pct_muertas,
       n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / NULLIF(n_tup_upd, 0), 1) AS pct_hot,
       last_autovacuum, autovacuum_count
FROM   pg_stat_user_tables
ORDER  BY n_dead_tup DESC
LIMIT  10;
```

```sql
-- Ajuste por tabla para una tabla grande y muy actualizada
ALTER TABLE pedido SET (autovacuum_vacuum_scale_factor = 0.02, fillfactor = 85);
```

Un `fillfactor` menor solo afecta a las páginas que se escriban a partir de ahora (o tras reescribir la tabla).

### 6.6. Conflictos en una réplica (PostgreSQL)

```text
ERROR:  canceling statement due to conflict with recovery
DETAIL:  User query might have needed to see row versions that must be removed.
```

```sql
-- En la réplica
SELECT datname, confl_snapshot, confl_lock, confl_bufferpin
FROM   pg_stat_database_conflicts;
```

La decisión entre aumentar `max_standby_streaming_delay` (réplica más retrasada), activar `hot_standby_feedback` (hinchazón en el primario) o dedicar una réplica distinta a las consultas largas depende del uso de cada réplica.

### 6.7. Flashback Query y versiones de fila (Oracle)

```sql
-- Recuperar filas borradas por error hace 20 minutos
INSERT INTO cliente
SELECT * FROM cliente AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '20' MINUTE)
WHERE  region = 'NORTE'
MINUS
SELECT * FROM cliente WHERE region = 'NORTE';

-- Historial de cambios de una fila en la última hora
SELECT versions_startscn, versions_endscn, versions_xid, versions_operation, saldo
FROM   cuenta VERSIONS BETWEEN TIMESTAMP SYSTIMESTAMP - INTERVAL '1' HOUR AND SYSTIMESTAMP
WHERE  id = 7
ORDER  BY versions_startscn NULLS FIRST;
```

Ambas consultas funcionan mientras el undo de ese periodo exista; si no, fallan con `ORA-01555` (o `ORA-08180` si el tiempo pedido es demasiado antiguo).

### 6.8. Retención del undo y `ORA-01555` (Oracle)

```sql
SELECT begin_time, end_time, undoblks, maxquerylen, tuned_undoretention,
       ssolderrcnt, nospaceerrcnt
FROM   v$undostat
WHERE  begin_time > SYSDATE - 1
ORDER  BY begin_time;

SELECT status, ROUND(SUM(bytes) / 1024 / 1024) AS mb
FROM   dba_undo_extents
GROUP  BY status;

SELECT tablespace_name, retention FROM dba_tablespaces WHERE contents = 'UNDO';
```

Si `MAXQUERYLEN` supera habitualmente a `TUNED_UNDORETENTION` y aparecen errores en `SSOLDERRCNT`, el undo es insuficiente para las consultas más largas (o estas deben acortarse).

### 6.9. Coste de las lecturas consistentes (Oracle)

```sql
-- Estadísticas de la sesión actual tras ejecutar una consulta sobre una tabla muy modificada
SELECT n.name, s.value
FROM   v$mystat s JOIN v$statname n ON n.statistic# = s.statistic#
WHERE  n.name IN ('consistent gets',
                  'consistent changes',
                  'data blocks consistent reads - undo records applied',
                  'cleanouts only - consistent read gets');

-- Copias CR de bloques en la caché
SELECT status, COUNT(*) FROM v$bh GROUP BY status;     -- 'cr' = bloques de lectura consistente
```

Un número alto de `undo records applied` indica que la consulta pasó mucho tiempo reconstruyendo versiones antiguas, típicamente porque otra transacción modificaba (o acababa de modificar) los mismos bloques.

---

## 7. Enfoque profesional DBA

- **Explicar MVCC** a los equipos de desarrollo y arquitectura: las lecturas no bloquean, las instantáneas son por sentencia o por transacción, y el coste de las transacciones largas.
- **En PostgreSQL, gestionar el ciclo de vida de las versiones:** autovacuum ajustado (umbrales por tabla, límite de coste, trabajadores), `fillfactor` y revisión de índices para favorecer HOT, vigilancia de `n_dead_tup`, de la hinchazón y de la edad de `datfrozenxid`.
- **Vigilar el horizonte de limpieza:** sesiones `idle in transaction`, transacciones largas, ranuras de replicación, réplicas con `hot_standby_feedback` y transacciones preparadas; aplicar tiempos máximos (`idle_in_transaction_session_timeout`, `transaction_timeout`).
- **En Oracle, dimensionar el undo** según el ritmo de cambios y la consulta más larga (incluidas las de la standby y Flashback), y diagnosticar `ORA-01555` y `ORA-30036` con `V$UNDOSTAT`.
- **Adaptar los patrones de escritura al motor:** cargas y borrados masivos por lotes o con particiones; evitar `UPDATE` de toda la tabla en PostgreSQL; evitar *fetch across commit* en Oracle.
- **Configurar las réplicas de lectura** según su uso: tolerancia a cancelaciones frente a hinchazón en PostgreSQL; retención de undo en Active Data Guard.
- **Aprovechar Flashback Query** en Oracle para la recuperación rápida de errores lógicos, y planificar alternativas en PostgreSQL (recuperación a un punto en el tiempo, réplicas con retraso).
- **Entender la coherencia de escritura** de cada motor para explicar comportamientos como los reinicios de sentencias en Oracle o los errores de serialización en PostgreSQL ([S11D4](S11D4_AISLAMIENTO.md)).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Sesiones `idle in transaction` durante horas (PostgreSQL) | Hinchazón generalizada; congelamiento bloqueado | Tiempos máximos; corregir la aplicación |
| Ranura de replicación abandonada | Horizonte y WAL retenidos indefinidamente | Vigilar y eliminar ranuras inactivas; `max_slot_wal_keep_size` |
| `hot_standby_feedback = on` con informes largos en la réplica | Hinchazón en el primario | Réplica dedicada para consultas largas; tiempos máximos en la réplica |
| Autovacuum desactivado o con parámetros por defecto en tablas enormes | Hinchazón, consultas lentas, autovacuum forzado por congelamiento | Ajuste por tabla; nunca desactivarlo |
| `UPDATE` de toda una tabla grande en PostgreSQL | Tabla e índices duplicados | Lotes con `VACUUM`, o crear una tabla nueva |
| Muchos índices sobre columnas actualizadas | Sin HOT; hinchazón de índices | Revisar índices; `fillfactor` |
| Edad de `datfrozenxid` creciente | Parada de escrituras por reinicio circular | Vigilancia y `VACUUM` a tiempo; eliminar lo que retiene el horizonte |
| Exploraciones solo de índice con muchos `Heap Fetches` | Rendimiento peor del esperado | Mapa de visibilidad al día (autovacuum por inserciones) |
| `VACUUM FULL` en horario de servicio | Bloqueo exclusivo de la tabla | `pg_repack` o ventana de mantenimiento |
| Undo pequeño en Oracle con consultas largas | `ORA-01555` | Dimensionar por `MAXQUERYLEN`; `RETENTION GUARANTEE` si se exige |
| `RETENTION GUARANTEE` con undo justo | Transacciones que fallan por falta de undo (`ORA-30036`) | Dimensionar con margen |
| *Fetch across commit* en Oracle | `ORA-01555` en el propio proceso | Procesar por lotes con cursores nuevos ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)) |
| Consultas largas en Active Data Guard | `ORA-01555` en la standby | Retención de undo dimensionada también para la standby |
| Primera lectura tras una carga masiva | Escrituras inesperadas (bits de pista / limpieza diferida) | `VACUUM` (PostgreSQL) o lectura previa tras la carga; tenerlo en cuenta en las pruebas de rendimiento |
| Disparadores con efectos externos en Oracle | Se ejecutan de nuevo en un reinicio de sentencia | Evitar efectos no transaccionales en disparadores |

---

## 9. Resumen conceptual

- **MVCC** mantiene varias versiones de los datos para que **las lecturas no bloqueen a las escrituras ni las escrituras a las lecturas**; cada sentencia lee con una **instantánea** (por sentencia en lectura confirmada; por transacción en niveles superiores) y nunca ve estados a medias.
- **PostgreSQL** guarda las versiones **en la propia tabla**: cada tupla tiene `xmin`, `xmax` y `ctid`; un `UPDATE` crea una versión nueva completa; las instantáneas son `xmin:xmax:xip`; la visibilidad se decide con `pg_xact` y los **bits de pista**.
- Las versiones muertas las elimina **`VACUUM`/autovacuum**, que también mantiene el **mapa de visibilidad** (exploraciones solo de índice) y **congela** los XID antiguos para evitar el **reinicio circular**. Todo lo que retiene el **horizonte** (transacciones largas o abandonadas, ranuras, *feedback* de réplicas, transacciones preparadas) causa **hinchazón**.
- Las **actualizaciones HOT** (sin cambios en columnas indexadas y con espacio en la página, favorecidas por `fillfactor`) evitan nuevas entradas de índice y permiten la poda de página.
- **Oracle** modifica las filas **en el lugar** y guarda los valores anteriores en el **undo**; cada bloque tiene una **ITL** y cada fila un byte de bloqueo; las lecturas consistentes **reconstruyen bloques CR** aplicando undo hasta el **SCN** de la instantánea.
- El undo confirmado se conserva según **`UNDO_RETENTION`** (ajustada automáticamente); si una consulta necesita undo ya reutilizado, falla con **`ORA-01555`**. El undo permite **Flashback Query**. La **limpieza diferida** de bloques es el análogo de los bits de pista.
- Ante filas modificadas por otra transacción, en lectura confirmada PostgreSQL **revalúa** la fila más reciente y Oracle **reinicia la sentencia**; en niveles superiores, ambos dan **errores de serialización**.
- En las **réplicas de lectura**, PostgreSQL tiene **conflictos de recuperación** (o hinchazón en el primario con `hot_standby_feedback`) y Oracle depende de la retención de undo.
- Las **transacciones largas** son el enemigo común de ambos diseños.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Concurrency Control: Introduction (MVCC)](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [PostgreSQL — Transaction Isolation (comportamiento de `UPDATE` en lectura confirmada)](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Routine Vacuuming (recuperación de espacio, mapa de visibilidad, congelamiento)](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL — Automatic Vacuuming (parámetros de autovacuum)](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html)
- [PostgreSQL — Database Page Layout (cabecera de tupla)](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL — Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html)
- [PostgreSQL — System Columns (`xmin`, `xmax`, `ctid`)](https://www.postgresql.org/docs/current/ddl-system-columns.html)
- [PostgreSQL — Transaction ID and Snapshot Information Functions](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-PG-SNAPSHOT)
- [PostgreSQL — Hot Standby: Handling Query Conflicts](https://www.postgresql.org/docs/current/hot-standby.html#HOT-STANDBY-CONFLICT)
- [PostgreSQL — pageinspect](https://www.postgresql.org/docs/current/pageinspect.html)
- [PostgreSQL — pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html)
- [PostgreSQL — README de MVCC y HOT en el código fuente (`src/backend/access/heap/README.HOT`)](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/README.HOT)

### Oracle Database

- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (lecturas consistentes, multiversión)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Concepts: Undo Segments](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
- [Oracle Database 19c — Administrator's Guide: Managing Undo](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html)
- [Oracle Database 19c — Development Guide: Using Oracle Flashback Technology](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/flashback.html)
- [Oracle Database 19c — Reference: `V$UNDOSTAT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-UNDOSTAT.html)
- [Oracle Database 19c — Reference: `UNDO_RETENTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/UNDO_RETENTION.html)
- [Oracle Database 19c — SQL Language Reference: `ORA_ROWSCN` y Flashback Query (`AS OF`, `VERSIONS BETWEEN`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
- [Oracle Active Data Guard 19c — Concepts and Administration: Opening a Standby Database in Read-Only Mode](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)

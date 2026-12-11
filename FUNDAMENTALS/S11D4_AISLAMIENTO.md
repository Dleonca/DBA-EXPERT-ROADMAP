# Aislamiento de transacciones

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** las anomalías clásicas (lectura sucia, no repetible, fantasma), los cuatro niveles del estándar SQL, cómo fijarlos y un primer ejemplo de sesgo de escritura se presentaron en [S4D5](S4D5_TRANSACCIONES_BASICAS.md), secciones 2.5, 2.6, 4.4 y 6.5. Aquí se profundiza: el **catálogo completo de anomalías** (escritura sucia, actualización perdida, sesgo de lectura, sesgo de escritura, anomalía de solo lectura) y la crítica al estándar ANSI; el **aislamiento de instantánea** (*snapshot isolation*) y por qué no es serializable; **qué garantiza realmente cada nivel en cada motor** (PostgreSQL: `READ COMMITTED`, `REPEATABLE READ` como aislamiento de instantánea y `SERIALIZABLE` con **SSI**; Oracle: `READ COMMITTED`, `SERIALIZABLE` como aislamiento de instantánea y `READ ONLY`); el **funcionamiento interno de SSI** (bloqueos de predicado `SIRead`, antidependencias, estructura peligrosa, falsos positivos, transacciones `READ ONLY DEFERRABLE`); la consistencia de las instantáneas dentro de funciones; las **técnicas para evitar anomalías** en lectura confirmada; la **lógica de reintento**; y los criterios para elegir el nivel. MVCC e instantáneas se estudiaron en [S11D3](S11D3_MVCC.md); los bloqueos y deadlocks se estudian en [S11D5](S11D5_LOCKS_DEADLOCKS.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

El **aislamiento** es la "I" de ACID: la garantía de que las transacciones concurrentes no interfieren entre sí. El ideal es la **serializabilidad**: el resultado de ejecutar transacciones a la vez es el mismo que si se hubieran ejecutado **una detrás de otra**, en algún orden. Con serializabilidad, cada transacción puede razonarse como si estuviera sola en el sistema.

Pero la serializabilidad tiene un coste (esperas, errores de serialización que obligan a reintentar), y por eso los motores ofrecen **niveles más débiles**, que permiten ciertas **anomalías** a cambio de más concurrencia. El nivel **por defecto** en PostgreSQL y en Oracle es **lectura confirmada** (`READ COMMITTED`), que **no** es serializable.

Para un DBA y para los equipos de desarrollo, esto implica que:

- La mayoría de las aplicaciones se ejecutan en un nivel que **permite anomalías**, y muchas no lo saben.
- Los nombres de los niveles **no significan lo mismo** en todos los motores: el `SERIALIZABLE` de Oracle no es serializable en sentido estricto; el `REPEATABLE READ` de PostgreSQL es más fuerte de lo que exige el estándar.
- Las anomalías de concurrencia son **intermitentes** y difíciles de reproducir: aparecen bajo carga, en producción, como "datos que no cuadran" (saldos negativos, reservas duplicadas, límites superados).
- Los niveles altos requieren que la aplicación sepa **reintentar** las transacciones.

---

## 2. Fundamentos y conceptos

### 2.1. Serializabilidad

Una ejecución concurrente es **serializable** si es equivalente a alguna ejecución en serie de las mismas transacciones. No exige un orden concreto (el que habría resultado del tiempo de llegada), solo que exista **alguno**.

Formas de lograrla:

| Técnica | Funcionamiento | Coste |
| --- | --- | --- |
| **Bloqueo en dos fases estricto** (S2PL) | Bloqueos de lectura y escritura retenidos hasta el final de la transacción, incluidos bloqueos de rango para evitar fantasmas | Las lecturas bloquean a las escrituras; deadlocks frecuentes |
| **Ejecución en serie** real | Una transacción a la vez (algunos motores en memoria) | Sin concurrencia; transacciones muy cortas |
| **Aislamiento de instantánea serializable** (SSI) | MVCC + detección de patrones peligrosos de dependencias; aborta una transacción cuando aparece uno | Errores de serialización (con algunos falsos positivos) que obligan a reintentar |

PostgreSQL usa **SSI** en su nivel `SERIALIZABLE` (desde la versión 9.1). Oracle no ofrece serializabilidad estricta de forma declarativa.

### 2.2. Catálogo de anomalías

El estándar SQL definió los niveles por tres fenómenos; el artículo *A Critique of ANSI SQL Isolation Levels* (Berenson, Bernstein, Gray y otros, 1995) mostró que eran ambiguos e incompletos y propuso un catálogo más preciso:

| Código | Anomalía | Descripción |
| --- | --- | --- |
| P0 | **Escritura sucia** | T2 sobrescribe un dato escrito por T1 antes de que T1 termine; si T1 revierte, no está claro qué valor restaurar |
| P1 | **Lectura sucia** | T2 lee un dato escrito por T1 no confirmado |
| P4 | **Actualización perdida** | T1 y T2 leen el mismo valor, ambas lo modifican basándose en lo leído, y la segunda escritura **borra** el efecto de la primera |
| P2 | **Lectura no repetible** | T1 lee una fila; T2 la modifica y confirma; T1 vuelve a leerla y obtiene otro valor |
| A5A | **Sesgo de lectura** (*read skew*) | T1 lee el dato X; T2 modifica X e Y y confirma; T1 lee Y: ve X antiguo e Y nuevo, un estado que nunca existió |
| P3 | **Fantasma** | T1 lee las filas que cumplen un predicado; T2 inserta o borra filas que lo cumplen y confirma; T1 repite la consulta y obtiene otro conjunto |
| A5B | **Sesgo de escritura** (*write skew*) | T1 y T2 leen un conjunto de datos solapado, comprueban una regla, y cada una modifica una parte **distinta**; ninguna ve el cambio de la otra y, juntas, violan la regla |
| — | **Anomalía de solo lectura** | Una transacción de solo lectura observa un estado incompatible con cualquier orden en serie de dos transacciones de escritura que, por sí solas, no presentan anomalía (descrita por Fekete, O'Neil y O'Neil, 2004) |

### 2.3. Aislamiento de instantánea (*snapshot isolation*)

El **aislamiento de instantánea** (SI), descrito en el mismo artículo de 1995, es el nivel que ofrecen de forma natural los motores con MVCC:

1. Cada transacción lee de una **instantánea** tomada al comienzo (su primera sentencia).
2. Las escrituras de la transacción solo son visibles para ella hasta que confirma.
3. Regla del **"primer confirmador gana"** (*first-committer-wins*, o en la práctica *first-updater-wins*): si dos transacciones concurrentes modifican la **misma fila**, la segunda falla (o espera y luego falla si la primera confirma).

Previene: escritura sucia, lectura sucia, lectura no repetible, sesgo de lectura, fantasmas (en lecturas: la instantánea no cambia) y actualización perdida (por la regla del primer confirmador).

**No previene** el **sesgo de escritura** ni la **anomalía de solo lectura**, porque ambos implican transacciones que modifican filas **distintas**: no hay conflicto de escritura que detectar. Por eso SI **no es serializable**.

### 2.4. Niveles del estándar y de cada motor

| Nivel solicitado | Estándar SQL (mínimo exigido) | PostgreSQL (lo que ofrece) | Oracle (lo que ofrece) |
| --- | --- | --- | --- |
| `READ UNCOMMITTED` | Puede leer datos sucios | Se trata como **`READ COMMITTED`** (nunca hay lecturas sucias) | No disponible |
| **`READ COMMITTED`** | Sin lecturas sucias | Instantánea **por sentencia** (**por defecto**) | Instantánea **por sentencia** (**por defecto**) |
| `REPEATABLE READ` | Sin lecturas no repetibles | **Aislamiento de instantánea**: instantánea por transacción; **sin fantasmas** (más fuerte que el mínimo) | No disponible (error) |
| `SERIALIZABLE` | Sin fantasmas (en la redacción del estándar) | **Serializable de verdad** mediante **SSI** | **Aislamiento de instantánea** (instantánea por transacción, `ORA-08177` ante conflictos de escritura); **permite sesgo de escritura** |
| `READ ONLY` (Oracle) | — | `SET TRANSACTION READ ONLY` (modo de acceso, combinable con cualquier nivel) | Instantánea por transacción sin escrituras |

Matriz de anomalías por motor y nivel:

| Anomalía | PG `READ COMMITTED` | PG `REPEATABLE READ` | PG `SERIALIZABLE` | Oracle `READ COMMITTED` | Oracle `SERIALIZABLE` |
| --- | --- | --- | --- | --- | --- |
| Escritura sucia | No | No | No | No | No |
| Lectura sucia | No | No | No | No | No |
| Actualización perdida (leer-modificar-escribir en la aplicación) | **Sí** | No (error 40001) | No | **Sí** | No (`ORA-08177`) |
| Lectura no repetible | **Sí** | No | No | **Sí** | No |
| Sesgo de lectura | **Sí** | No | No | **Sí** | No |
| Fantasma | **Sí** | No | No | **Sí** | No |
| Sesgo de escritura | **Sí** | **Sí** | No | **Sí** | **Sí** |
| Anomalía de solo lectura | **Sí** | **Sí** | No | **Sí** | **Sí** |

### 2.5. Instantánea por sentencia y sus consecuencias

En **lectura confirmada**, cada sentencia ve un estado consistente, pero **dos sentencias de la misma transacción** pueden ver estados distintos. Esto es la raíz de la mayoría de los errores de concurrencia en las aplicaciones:

```text
 T1: SELECT saldo FROM cuenta WHERE id = 1;     -- 100
 T2: UPDATE cuenta SET saldo = saldo - 30 WHERE id = 1; COMMIT;
 T1: (la aplicación calcula 100 - 50 = 50)
 T1: UPDATE cuenta SET saldo = 50 WHERE id = 1; COMMIT;    -- el cargo de T2 se ha perdido
```

La anomalía no la produce la base de datos: la produce el patrón **leer en una sentencia, calcular en la aplicación y escribir en otra**, que en lectura confirmada no es seguro.

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: implementación de cada nivel

| Nivel | Instantánea | Ante un conflicto de escritura (fila modificada por una transacción concurrente ya confirmada) | Mecanismo adicional |
| --- | --- | --- | --- |
| `READ COMMITTED` | Nueva por sentencia | Espera a la otra transacción y **revalúa** la versión más reciente de la fila (*EvalPlanQual*; [S11D3](S11D3_MVCC.md), sección 4.4) | — |
| `REPEATABLE READ` | Una por transacción | Error **`could not serialize access due to concurrent update`** (SQLSTATE **40001**) | — |
| `SERIALIZABLE` | Una por transacción | Igual que `REPEATABLE READ` | **SSI**: bloqueos de predicado `SIRead` y detección de estructuras peligrosas; error 40001 con el detalle `Reason code: Canceled on identification as a pivot...` |

En PostgreSQL, el nivel solo puede fijarse **antes** de la primera consulta o modificación de la transacción (`BEGIN ISOLATION LEVEL ...` o `SET TRANSACTION` como primera sentencia), o como valor por defecto (`default_transaction_isolation`, por sesión, rol, base o servidor).

### 3.2. Oracle: implementación de cada nivel

| Nivel | Instantánea | Ante un conflicto de escritura |
| --- | --- | --- |
| `READ COMMITTED` | Nueva por sentencia (SCN de inicio de la sentencia) | Espera y, si la fila ya no cumple la condición, **reinicia la sentencia** ([S11D3](S11D3_MVCC.md), sección 4.4) |
| `SERIALIZABLE` | SCN de inicio de la transacción | **`ORA-08177: can't serialize access for this transaction`** si intenta modificar una fila modificada y confirmada por otra transacción después de su instantánea |
| `READ ONLY` | SCN de inicio de la transacción | No admite DML (salvo en tablas temporales en algunas versiones) |

Se fija con `SET TRANSACTION ISOLATION LEVEL ...` como primera sentencia de la transacción, o para la sesión con `ALTER SESSION SET ISOLATION_LEVEL = SERIALIZABLE`.

Para detectar el conflicto, Oracle necesita saber si la fila fue modificada después de la instantánea; usa la información de la ITL del bloque. La documentación de Oracle recomienda, para tablas con muchas transacciones serializables concurrentes, crear los bloques con **`INITRANS`** suficiente (al menos 3) para que las entradas de la ITL no se reutilicen prematuramente, lo que podría producir `ORA-08177` innecesarios.

### 3.3. SSI en PostgreSQL: componentes

| Componente | Función |
| --- | --- |
| **Bloqueos de predicado `SIRead`** | Registran **qué ha leído** cada transacción serializable: tuplas, páginas o relaciones completas (o rangos de índice). **No bloquean** a nadie: solo sirven para detectar dependencias. Visibles en `pg_locks` con `mode = 'SIReadLock'` |
| **Antidependencias lectura-escritura** (rw) | Arista T1 →rw T2 cuando T1 leyó una versión de un dato que T2 modificó de forma concurrente (T1 no vio el cambio de T2) |
| Detección de la **estructura peligrosa** | Si existe una transacción "pivote" T2 con T1 →rw T2 →rw T3, y T3 confirmó primero, puede haber un ciclo no serializable: se aborta una de las transacciones |
| Promoción de granularidad | Si una transacción acumula demasiados bloqueos de predicado, se promocionan de tupla a página y de página a relación (`max_pred_locks_per_transaction`, `max_pred_locks_per_relation`, `max_pred_locks_per_page`), lo que aumenta los **falsos positivos** |
| Retención tras el `COMMIT` | Los bloqueos `SIRead` y la información de conflictos se mantienen **después** de confirmar, hasta que terminan todas las transacciones concurrentes con ella |

### 3.4. Transacciones de solo lectura en SSI

Las transacciones de solo lectura participan en SSI (pueden ser víctimas de la anomalía de solo lectura). PostgreSQL ofrece optimizaciones:

| Modo | Comportamiento |
| --- | --- |
| `SERIALIZABLE READ ONLY` | Si PostgreSQL determina que su instantánea es **segura** (ninguna transacción concurrente puede producir una anomalía con ella), libera sus bloqueos de predicado y deja de participar en la detección |
| **`SERIALIZABLE READ ONLY DEFERRABLE`** | La transacción **espera** al principio hasta obtener una instantánea **garantizadamente segura**; después se ejecuta sin bloqueos de predicado y **sin riesgo de error de serialización**. Ideal para informes y copias lógicas largas (`pg_dump --serializable-deferrable`) |

### 3.5. Instantáneas en funciones y procedimientos

La instantánea con la que se ejecuta el SQL **dentro** de una función tiene matices importantes:

| Motor | Comportamiento en lectura confirmada |
| --- | --- |
| **PostgreSQL** | Una función **`VOLATILE`** toma una **instantánea nueva** en cada sentencia que ejecuta (ve los cambios confirmados mientras tanto). Las funciones **`STABLE`** e **`IMMUTABLE`** usan la instantánea de la **consulta que las llama** ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md)) |
| **Oracle** | Cada sentencia SQL dentro de una función PL/SQL obtiene su **propia** instantánea (SCN), distinta de la de la consulta que llama a la función. Una consulta que invoca una función con SQL para cada fila puede ver, a través de la función, datos **más recientes** que los que ve la consulta principal: la consulta en conjunto **no es consistente** |

Por eso, en Oracle, una consulta que llama a funciones PL/SQL que leen otras tablas no tiene garantizada la lectura consistente a nivel de sentencia sobre esas tablas; para lograrla, se usa `SERIALIZABLE`/`READ ONLY` en la transacción, o se reescribe la función como una unión en SQL ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 5.3).

### 3.6. Aislamiento en las réplicas

| Motor | Comportamiento |
| --- | --- |
| **PostgreSQL (*hot standby*)** | Las consultas pueden usar `READ COMMITTED` y `REPEATABLE READ`; **`SERIALIZABLE` no está disponible** en una réplica (error `cannot use serializable mode in a hot standby`): SSI necesita conocer las transacciones de escritura, que solo existen en el primario. Una transacción de solo lectura en la réplica ve el estado del primario en un punto aplicado, pero sin garantías de serializabilidad respecto a las transacciones del primario |
| **Oracle (Active Data Guard)** | Las consultas ven el estado en el *query SCN* de la standby; mismas consideraciones sobre la lectura de datos no actualizados ([S11D1](S11D1_TRANSACCIONES.md), sección 4.5) |

---

## 4. Funcionamiento interno

### 4.1. Sesgo de escritura paso a paso

Regla de negocio: en todo momento debe haber **al menos un médico de guardia**. Hay dos médicos de guardia; ambos solicitan la baja a la vez:

```text
 T1 (Alicia)                                        T2 (Bruno)
 BEGIN (aislamiento de instantánea)                 BEGIN (aislamiento de instantánea)
 SELECT count(*) FROM guardia WHERE activo;  → 2
                                                    SELECT count(*) FROM guardia WHERE activo;  → 2
 (2 > 1: puedo darme de baja)
 UPDATE guardia SET activo = false
   WHERE medico = 'Alicia';
                                                    (2 > 1: puedo darme de baja)
                                                    UPDATE guardia SET activo = false
                                                      WHERE medico = 'Bruno';
 COMMIT
                                                    COMMIT
 Resultado: 0 médicos de guardia → regla violada
```

- Cada transacción leyó el mismo conjunto y modificó una fila **distinta**: no hay conflicto de escritura.
- En aislamiento de instantánea (PostgreSQL `REPEATABLE READ`, Oracle `SERIALIZABLE`) ambas confirman.
- En PostgreSQL `SERIALIZABLE`, SSI detecta las antidependencias: T1 leyó la fila de Bruno, que T2 modificó (T1 →rw T2), y T2 leyó la fila de Alicia, que T1 modificó (T2 →rw T1). Hay un ciclo: una de las dos recibe el error 40001 y debe reintentarse; al reintentarla, verá un solo médico de guardia y no se dará de baja.

### 4.2. Cómo detecta SSI la estructura peligrosa

1. Cada lectura de una transacción serializable registra un bloqueo `SIRead` sobre lo leído (tupla, página de índice o relación, según el plan).
2. Cuando otra transacción serializable **escribe** algo cubierto por un bloqueo `SIRead` de una transacción concurrente, se registra una arista rw (el lector no vio la escritura).
3. Cuando una transacción **lee** una versión cuya versión más reciente fue escrita por una transacción concurrente (invisible para ella), también se registra una arista rw.
4. Si una transacción acumula una arista rw **entrante** y otra **saliente** (es un **pivote**), y la transacción del extremo final confirmó primero, la combinación **puede** formar parte de un ciclo: PostgreSQL aborta una de las transacciones implicadas, prefiriendo una que aún no haya confirmado y cuyo reintento probablemente no vuelva a fallar.

SSI es **conservador**: detecta estructuras que **podrían** formar un ciclo, sin comprobar que el ciclo se cierre. Por eso hay **falsos positivos** (transacciones abortadas que no habrían causado anomalía), más frecuentes cuando:

- Los bloqueos de predicado se promocionan a página o relación (exploraciones secuenciales, transacciones que leen mucho).
- Las consultas no usan índices: una exploración secuencial bloquea **toda la relación** para la detección.
- Las transacciones son largas (más solapamiento con otras).

### 4.3. Actualización perdida en cada nivel

| Patrón | PG `READ COMMITTED` | PG `REPEATABLE READ`/`SERIALIZABLE` | Oracle `READ COMMITTED` | Oracle `SERIALIZABLE` |
| --- | --- | --- | --- | --- |
| `UPDATE ... SET saldo = saldo - 30` (cálculo en la sentencia) | Correcto: espera y aplica sobre el valor confirmado más reciente | Error 40001 si otra transacción modificó la fila tras su instantánea | Correcto | `ORA-08177` en el mismo caso |
| `SELECT saldo` → cálculo en la aplicación → `UPDATE ... SET saldo = :valor` | **Actualización perdida** | Error 40001 (se reintenta) | **Actualización perdida** | `ORA-08177` |
| `SELECT ... FOR UPDATE` → cálculo → `UPDATE` | Correcto: el segundo lector espera | Error 40001 si la fila cambió tras la instantánea | Correcto | `ORA-08177` en el mismo caso |
| `UPDATE ... WHERE id = :id AND version = :v` (concurrencia optimista) | Correcto: detecta el conflicto (0 filas) | Correcto | Correcto | Correcto |

### 4.4. Fantasmas en lectura confirmada y el reinicio de Oracle

Una sentencia en lectura confirmada que **modifica** filas según un predicado puede comportarse de forma distinta en cada motor cuando otra transacción cambia los datos durante su ejecución:

- **PostgreSQL** revalúa las filas que ya había encontrado y que otra transacción modificó, pero **no** encuentra filas **nuevas** que empezaron a cumplir el predicado después de su instantánea (no las ve) ni reconsidera filas que antes no cumplían el predicado. El resultado puede no corresponder a ningún estado único de la base.
- **Oracle**, al detectar que una fila cambió de forma que afecta al predicado, **reinicia** la sentencia con una nueva instantánea, de modo que el resultado corresponde a un estado único, a costa de repetir trabajo (y de volver a ejecutar disparadores de fila, salvo los `AFTER` ya diferidos).

Esto no cambia la clasificación de los niveles, pero explica diferencias sutiles en el comportamiento de sentencias como `UPDATE ... WHERE estado = 'PENDIENTE'` bajo carga concurrente.

---

## 5. Conceptos técnicos importantes

### 5.1. Técnicas para evitar anomalías en lectura confirmada

La mayoría de las aplicaciones permanecen en lectura confirmada y evitan las anomalías con técnicas específicas:

| Técnica | Previene | Ejemplo |
| --- | --- | --- |
| **Actualización atómica** en una sola sentencia | Actualización perdida | `UPDATE cuenta SET saldo = saldo - :importe WHERE id = :id AND saldo >= :importe` |
| **`SELECT ... FOR UPDATE`** | Actualización perdida, sesgo de lectura sobre las filas bloqueadas | Bloquear las filas antes de leerlas para modificarlas |
| **Concurrencia optimista** (versión) | Actualización perdida en transacciones de negocio largas | [S11D1](S11D1_TRANSACCIONES.md), sección 5.2 |
| **Restricciones** declarativas | Sesgo de escritura sobre reglas expresables (unicidad, exclusión, claves foráneas) | `UNIQUE`, `EXCLUDE USING gist` (PostgreSQL) para reservas que no se solapan |
| **Materializar el conflicto** | Sesgo de escritura | Crear una fila que represente el recurso compartido (por ejemplo, una fila por turno de guardia) y bloquearla (`FOR UPDATE`) en todas las transacciones que comprueban la regla |
| **Bloqueos de asesoramiento** (PostgreSQL) / `DBMS_LOCK` (Oracle) | Sesgo de escritura, operaciones de negocio que no deben solaparse | `pg_advisory_xact_lock(hashtext('guardia:2026-12-24'))` |
| **`LOCK TABLE`** en el modo adecuado | Fantasmas y sesgo de escritura sobre una tabla | Solución de último recurso: limita la concurrencia |

Cada técnica exige que **todas** las transacciones que pueden entrar en conflicto la apliquen: basta con que una ruta de código lea sin `FOR UPDATE` para que la protección falle. Esa fragilidad es el argumento a favor de `SERIALIZABLE` en PostgreSQL: protege sin depender de que cada desarrollador identifique cada conflicto.

### 5.2. Lógica de reintento

En los niveles con detección de conflictos, ciertos errores **no son fallos**: indican que la transacción debe **repetirse desde el principio**:

| Error | Motor | Acción |
| --- | --- | --- |
| SQLSTATE **40001** (`serialization_failure`) | PostgreSQL | Reintentar la transacción completa |
| SQLSTATE **40P01** (`deadlock_detected`) | PostgreSQL | Reintentar ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **`ORA-08177`** | Oracle | Reintentar la transacción completa |
| `ORA-00060` (deadlock) | Oracle | Revertir y reintentar |

Requisitos de una lógica de reintento correcta:

- Repetir **toda** la transacción, incluidas las **lecturas** (los valores leídos en el intento fallido no sirven) y la lógica de la aplicación que dependía de ellas.
- **Número máximo** de intentos y espera con **retroceso exponencial y aleatoriedad** (*jitter*), para no repetir la colisión.
- No repetir **efectos externos** (correos, llamadas a otros servicios) realizados durante el intento fallido; mejor realizarlos después del `COMMIT` o mediante el patrón *outbox* ([S11D1](S11D1_TRANSACCIONES.md), sección 5.4).
- Registrar la tasa de reintentos: un aumento indica más contención.

Una propiedad importante de SSI en PostgreSQL: si una transacción se reintenta después de un error 40001, **no fallará de nuevo por el mismo conflicto** (las transacciones con las que colisionó ya han terminado), aunque puede colisionar con otras.

### 5.3. Coste de cada nivel

| Nivel | Coste |
| --- | --- |
| `READ COMMITTED` | El menor; una instantánea por sentencia |
| PG `REPEATABLE READ` / Oracle `SERIALIZABLE` | Una instantánea por transacción (más barata en PostgreSQL que una por sentencia); errores por conflictos de escritura; instantáneas antiguas retenidas durante toda la transacción (horizonte de `VACUUM`, retención de undo; [S11D3](S11D3_MVCC.md)) |
| PG `SERIALIZABLE` | Lo anterior + gestión de bloqueos de predicado (memoria compartida, CPU) + errores por estructuras peligrosas, incluidos falsos positivos; menos paralelismo en algunos casos |

En cargas OLTP bien diseñadas (transacciones cortas, acceso por índices), el coste de `SERIALIZABLE` en PostgreSQL suele ser moderado; en transacciones largas o con exploraciones secuenciales, la tasa de errores crece.

### 5.4. Elegir el nivel de aislamiento

| Situación | Nivel recomendado |
| --- | --- |
| OLTP general con actualizaciones atómicas, `FOR UPDATE` y restricciones bien diseñadas | `READ COMMITTED` |
| Informe que debe ver un estado coherente de varias tablas | PG `REPEATABLE READ` o `SERIALIZABLE READ ONLY DEFERRABLE`; Oracle `READ ONLY` o `SERIALIZABLE` |
| Lógica con reglas entre filas difíciles de proteger con bloqueos (sesgo de escritura) | PG **`SERIALIZABLE`** con reintentos; en Oracle, materializar el conflicto o bloqueos explícitos (su `SERIALIZABLE` no lo evita) |
| Exportaciones lógicas consistentes | `pg_dump` (usa `REPEATABLE READ`; `--serializable-deferrable` para la máxima garantía); Data Pump con `FLASHBACK_SCN`/`FLASHBACK_TIME` o `CONSISTENT=Y` en modo heredado |
| Procesos por lotes muy largos | `READ COMMITTED` (evitar retener instantáneas durante horas) |

Mezclar niveles es posible: las garantías de `SERIALIZABLE` en PostgreSQL solo se aplican **entre transacciones serializables**; una transacción en un nivel inferior que modifique los mismos datos puede producir anomalías que SSI no detecta. Si se adopta `SERIALIZABLE` para proteger una regla, **todas** las transacciones que la afectan deben usarlo.

### 5.5. Aislamiento y bloqueos: relación con el día siguiente

MVCC resuelve los conflictos **lectura-escritura**; los conflictos **escritura-escritura** sobre la misma fila se resuelven con **bloqueos de fila** en todos los niveles: la segunda transacción que intenta modificar una fila **espera** a que la primera termine, y luego (según el nivel) continúa, revalúa o falla. La espera, los modos de bloqueo, las colas y los deadlocks se estudian en [S11D5](S11D5_LOCKS_DEADLOCKS.md).

---

## 6. Ejemplos ilustrativos

### 6.1. Lectura no repetible y sesgo de lectura en `READ COMMITTED`

```sql
-- Tablas: cuenta(id, saldo). Saldos iniciales: id 1 = 500, id 2 = 500 (total 1 000)

-- Sesión A (READ COMMITTED)
BEGIN;
SELECT saldo FROM cuenta WHERE id = 1;            -- 500

-- Sesión B: transferencia de 100 de la cuenta 1 a la 2
BEGIN;
UPDATE cuenta SET saldo = saldo - 100 WHERE id = 1;
UPDATE cuenta SET saldo = saldo + 100 WHERE id = 2;
COMMIT;

-- Sesión A
SELECT saldo FROM cuenta WHERE id = 2;            -- 600
-- La sesión A "ve" 500 + 600 = 1 100: un total que nunca existió (sesgo de lectura)
COMMIT;
```

En PostgreSQL `REPEATABLE READ`, en Oracle `SERIALIZABLE`/`READ ONLY`, o con **una sola sentencia** (`SELECT sum(saldo) FROM cuenta`), la sesión A vería un total consistente de 1 000.

### 6.2. Actualización perdida y sus remedios

```sql
-- Patrón vulnerable en READ COMMITTED (ambos motores)
SELECT saldo FROM cuenta WHERE id = 1;                    -- la aplicación lee 500
-- ... otra transacción descuenta 100 y confirma ...
UPDATE cuenta SET saldo = 450 WHERE id = 1;               -- 500 - 50: el descuento de 100 se pierde

-- Remedio 1: cálculo en la sentencia
UPDATE cuenta SET saldo = saldo - 50 WHERE id = 1 AND saldo >= 50;

-- Remedio 2: bloquear antes de leer
SELECT saldo FROM cuenta WHERE id = 1 FOR UPDATE;
UPDATE cuenta SET saldo = :saldo_calculado WHERE id = 1;

-- Remedio 3: nivel de aislamiento superior (PostgreSQL)
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT saldo FROM cuenta WHERE id = 1;
UPDATE cuenta SET saldo = :saldo_calculado WHERE id = 1;  -- ERROR 40001 si otra transacción la modificó → reintentar
COMMIT;
```

### 6.3. Sesgo de escritura: guardias médicas

```sql
CREATE TABLE guardia (medico text PRIMARY KEY, turno date NOT NULL, activo boolean NOT NULL);
INSERT INTO guardia VALUES ('Alicia', '2026-12-24', true), ('Bruno', '2026-12-24', true);
```

```sql
-- PostgreSQL REPEATABLE READ (aislamiento de instantánea) — sesiones A y B intercaladas
-- A:
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM guardia WHERE turno = '2026-12-24' AND activo;   -- 2
-- B:
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM guardia WHERE turno = '2026-12-24' AND activo;   -- 2
-- A:
UPDATE guardia SET activo = false WHERE medico = 'Alicia';
COMMIT;                                                                 -- correcto
-- B:
UPDATE guardia SET activo = false WHERE medico = 'Bruno';
COMMIT;                                                                 -- correcto → 0 médicos de guardia
```

```sql
-- La misma secuencia en PostgreSQL SERIALIZABLE
-- ...
-- B: COMMIT;
-- ERROR:  could not serialize access due to read/write dependencies among transactions
-- DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
-- HINT:  The transaction might succeed if retried.
```

En Oracle `SERIALIZABLE` ambas transacciones confirmarían (aislamiento de instantánea). Alternativa en cualquier motor y nivel, **materializando el conflicto**:

```sql
-- Tabla con una fila por turno, bloqueada por todas las transacciones que modifican sus guardias
SELECT 1 FROM turno WHERE fecha = DATE '2026-12-24' FOR UPDATE;
SELECT COUNT(*) FROM guardia WHERE turno = DATE '2026-12-24' AND activo = 1;
-- ... comprobar la regla y actualizar ...
COMMIT;
```

### 6.4. `ORA-08177` en Oracle

```sql
-- Sesión A
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT saldo FROM cuenta WHERE id = 1;                -- 500

-- Sesión B
UPDATE cuenta SET saldo = saldo - 100 WHERE id = 1;
COMMIT;

-- Sesión A
UPDATE cuenta SET saldo = saldo - 50 WHERE id = 1;
-- ORA-08177: can't serialize access for this transaction
ROLLBACK;     -- y reintentar
```

### 6.5. Bloqueos de predicado de SSI

```sql
-- Durante una transacción SERIALIZABLE
SELECT locktype, relation::regclass AS relacion, page, tuple, mode, pid
FROM   pg_locks
WHERE  mode = 'SIReadLock';
--  locktype | relacion      | page | tuple | mode
--  page     | guardia_pkey  |    1 |       | SIReadLock
--  tuple    | guardia       |    0 |     1 | SIReadLock
--  relation | guardia       |      |       | SIReadLock     ← exploración secuencial: toda la tabla
```

Un bloqueo a nivel de **relación** indica una exploración secuencial (o promoción de granularidad): cualquier escritura concurrente en la tabla creará una dependencia, aumentando los falsos positivos. Un índice adecuado reduce el alcance a páginas y tuplas.

### 6.6. Informe largo sin riesgo de error de serialización

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE;
-- Puede esperar un momento al principio hasta obtener una instantánea segura
SELECT region, sum(total) FROM pedido GROUP BY region;
SELECT region, sum(importe) FROM pago GROUP BY region;
COMMIT;
```

```bash
pg_dump --serializable-deferrable -Fc -f erp.dump erp
```

### 6.7. Bucle de reintento (pseudocódigo)

```text
para intento en 1..5:
    try:
        BEGIN ISOLATION LEVEL SERIALIZABLE
        leer los datos necesarios
        aplicar la lógica de negocio
        escribir los cambios
        COMMIT
        salir del bucle (éxito)
    catch error con SQLSTATE 40001 o 40P01 (u ORA-08177 / ORA-00060):
        ROLLBACK
        esperar aleatorio(0, base × 2^intento) milisegundos
        continuar
    catch otro error:
        ROLLBACK
        propagar el error
si se agotaron los intentos: informar del fallo
```

Los efectos externos (notificaciones, llamadas a otros servicios) se ejecutan **después** del bucle, cuando el `COMMIT` ha tenido éxito.

### 6.8. Inconsistencia de instantáneas con funciones PL/SQL (Oracle)

```sql
CREATE OR REPLACE FUNCTION saldo_cuenta(p_id NUMBER) RETURN NUMBER IS
    v NUMBER;
BEGIN
    SELECT saldo INTO v FROM cuenta WHERE id = p_id;   -- instantánea propia, en cada llamada
    RETURN v;
END;
/

-- Consulta larga que llama a la función por cada cliente
SELECT c.cliente_id, c.cuenta_id, saldo_cuenta(c.cuenta_id) AS saldo
FROM   cliente c;
-- Si otra transacción hace transferencias mientras se ejecuta, la suma de los saldos
-- devueltos puede no corresponder a ningún estado real de la tabla CUENTA.

-- Alternativa consistente: una unión en una sola sentencia
SELECT c.cliente_id, c.cuenta_id, cu.saldo
FROM   cliente c JOIN cuenta cu ON cu.id = c.cuenta_id;
```

En PostgreSQL, si la función se declara `STABLE`, usa la instantánea de la consulta que la llama y el resultado es consistente; declarada `VOLATILE` (por defecto), tendría un comportamiento análogo al de Oracle.

---

## 7. Enfoque profesional DBA

- **Conocer y explicar** el nivel por defecto de cada motor (lectura confirmada) y las anomalías que permite, con ejemplos concretos, a los equipos de desarrollo.
- **No dar por equivalentes los nombres de los niveles**: el `SERIALIZABLE` de Oracle es aislamiento de instantánea (permite sesgo de escritura); el `REPEATABLE READ` de PostgreSQL es aislamiento de instantánea; solo el `SERIALIZABLE` de PostgreSQL es serializable.
- **Revisar los patrones de acceso** de las aplicaciones: leer-calcular-escribir sin bloqueos ni versiones, reglas entre filas comprobadas con consultas previas, y proponer las técnicas adecuadas (actualizaciones atómicas, `FOR UPDATE`, restricciones, materialización del conflicto, concurrencia optimista).
- **Recomendar `SERIALIZABLE` en PostgreSQL** cuando las reglas de negocio sean complejas, exigiendo a cambio **lógica de reintento** correcta y transacciones cortas con acceso por índices.
- **Configurar los informes y exportaciones** para que vean estados consistentes (`REPEATABLE READ`, `READ ONLY DEFERRABLE`, `READ ONLY` u opciones de Flashback de Data Pump), vigilando el coste de retener instantáneas largas.
- **Medir** los errores de serialización y deadlocks (registros, `pg_stat_database.conflicts`/`deadlocks`, métricas de la aplicación) y su evolución.
- **Ajustar SSI** cuando haya muchos falsos positivos: índices para evitar bloqueos de relación, parámetros `max_pred_locks_*`, transacciones más cortas, transacciones de solo lectura declaradas como tales.
- **Señalar las inconsistencias** que introducen las funciones con SQL en Oracle y las funciones `VOLATILE` en PostgreSQL dentro de consultas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Patrón leer-calcular-escribir en `READ COMMITTED` | Actualización perdida | Cálculo en la sentencia, `FOR UPDATE` o concurrencia optimista |
| Reglas entre filas comprobadas con un `SELECT` previo | Sesgo de escritura en cualquier nivel salvo PG `SERIALIZABLE` | `SERIALIZABLE` (PostgreSQL), materializar el conflicto, restricciones, bloqueos de asesoramiento |
| Asumir que el `SERIALIZABLE` de Oracle es serializable | Sesgo de escritura no detectado | Técnicas explícitas de bloqueo |
| `SERIALIZABLE` sin lógica de reintento | Errores visibles para el usuario | Reintento de la transacción completa con retroceso |
| Reintentar solo la última sentencia | Datos inconsistentes | Repetir la transacción desde el principio |
| Efectos externos dentro de la transacción reintentada | Efectos duplicados | Ejecutarlos tras el `COMMIT` o con *outbox* |
| Mezclar transacciones serializables y de nivel inferior sobre los mismos datos | Anomalías no detectadas por SSI | Todas las transacciones afectadas en `SERIALIZABLE` |
| Exploraciones secuenciales en transacciones serializables | Bloqueos de predicado de relación; falsos positivos | Índices adecuados |
| Transacciones serializables largas | Más conflictos, más memoria de bloqueos de predicado | Transacciones cortas |
| `SERIALIZABLE` en una réplica de PostgreSQL | Error | `REPEATABLE READ` en la réplica |
| Informes largos en `REPEATABLE READ` | Horizonte de `VACUUM` retenido; `ORA-01555` en Oracle | Ejecutarlos en réplicas o fuera de las horas punta |
| Muchos `ORA-08177` en tablas con muchas transacciones serializables | Reintentos innecesarios | `INITRANS` suficiente; revisar el diseño |
| Consultas que llaman a funciones con SQL (Oracle) | Resultados no consistentes | Uniones en SQL, o nivel `READ ONLY`/`SERIALIZABLE` |
| `READ UNCOMMITTED` en PostgreSQL esperando lecturas sucias | Comportamiento distinto del esperado | Es lectura confirmada |

---

## 9. Resumen conceptual

- El ideal de aislamiento es la **serializabilidad**: el resultado equivale a alguna ejecución en serie. Los niveles inferiores permiten **anomalías** a cambio de concurrencia; el nivel por defecto de PostgreSQL y Oracle es **lectura confirmada**.
- El catálogo de anomalías va más allá del estándar: **escritura sucia**, **lectura sucia**, **actualización perdida**, **lectura no repetible**, **sesgo de lectura**, **fantasma**, **sesgo de escritura** y **anomalía de solo lectura**.
- El **aislamiento de instantánea** (instantánea por transacción + "el primer confirmador gana") evita todas salvo el **sesgo de escritura** y la anomalía de solo lectura: **no es serializable**.
- **PostgreSQL**: `READ UNCOMMITTED` = `READ COMMITTED` (instantánea por sentencia, revaluación de filas modificadas); `REPEATABLE READ` = aislamiento de instantánea (error 40001 ante conflictos de escritura); `SERIALIZABLE` = **SSI**, serializable de verdad.
- **Oracle**: `READ COMMITTED` (instantánea por sentencia, reinicio de sentencias); `SERIALIZABLE` = aislamiento de instantánea (`ORA-08177`), que **permite sesgo de escritura**; `READ ONLY` para informes consistentes.
- **SSI** registra lo leído con bloqueos de predicado **`SIRead`** (que no bloquean), detecta antidependencias rw y aborta una transacción cuando aparece un **pivote** en una estructura peligrosa; es conservador y produce **falsos positivos**, más con exploraciones secuenciales y transacciones largas. `READ ONLY DEFERRABLE` ofrece instantáneas seguras sin riesgo de error.
- En **lectura confirmada**, las anomalías se evitan con actualizaciones atómicas, `SELECT ... FOR UPDATE`, concurrencia optimista, restricciones, **materialización del conflicto** y bloqueos de asesoramiento; todas las rutas de código deben aplicarlas.
- Los errores de serialización (**40001**, **`ORA-08177`**) y los deadlocks exigen **reintentar la transacción completa**, con límite, retroceso y sin repetir efectos externos.
- Las funciones con SQL en Oracle (y las `VOLATILE` en PostgreSQL) toman **instantáneas propias**, lo que puede romper la consistencia de la consulta que las llama.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Serializable Isolation Level](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-SERIALIZABLE)
- [PostgreSQL — Data Consistency Checks at the Application Level](https://www.postgresql.org/docs/current/applevel-consistency.html)
- [PostgreSQL — Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html)
- [PostgreSQL — SET TRANSACTION (`DEFERRABLE`)](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- [PostgreSQL — Lock Management (`max_pred_locks_per_transaction` y relacionados)](https://www.postgresql.org/docs/current/runtime-config-locks.html)
- [PostgreSQL — Function Volatility Categories (instantáneas en funciones)](https://www.postgresql.org/docs/current/xfunc-volatility.html)
- [PostgreSQL Wiki — SSI (ejemplos de anomalías y funcionamiento)](https://wiki.postgresql.org/wiki/SSI)
- [Dan R. K. Ports y Kevin Grittner — *Serializable Snapshot Isolation in PostgreSQL* (VLDB 2012)](https://vldb.org/pvldb/vol5/p1850_danrkports_vldb2012.pdf)

### Oracle Database

- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (niveles de aislamiento)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Development Guide: Using Serializable Transactions for Concurrency Control](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/sql-processing-for-application-developers.html)
- [Oracle Database 19c — SQL Language Reference: SET TRANSACTION](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SET-TRANSACTION.html)
- [Oracle Database 19c — Error Messages: ORA-08177](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)
- [Oracle Database 19c — Utilities: Data Pump Export `FLASHBACK_SCN` / `FLASHBACK_TIME`](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)

### Fundamentos teóricos

- [Hal Berenson, Phil Bernstein, Jim Gray y otros — *A Critique of ANSI SQL Isolation Levels* (SIGMOD 1995)](https://www.microsoft.com/en-us/research/publication/a-critique-of-ansi-sql-isolation-levels/)
- [Alan Fekete, Elizabeth O'Neil y Patrick O'Neil — *A Read-Only Transaction Anomaly Under Snapshot Isolation* (SIGMOD Record, 2004)](https://dl.acm.org/doi/10.1145/1031570.1031573)
- [Michael J. Cahill, Uwe Röhm y Alan Fekete — *Serializable Isolation for Snapshot Databases* (SIGMOD 2008)](https://dl.acm.org/doi/10.1145/1376616.1376690)

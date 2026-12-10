# Restricciones

> **Alcance de este documento:** el concepto de restricción, la diferencia entre `PRIMARY KEY` y `UNIQUE`, la relación entre `CHECK` y `NOT NULL`, el comportamiento de `NULL` en `UNIQUE`, los estados de restricción en Oracle y las restricciones diferibles se presentaron a nivel de diseño en [S2D4](S2D4_CLAVES_RESTRICCIONES.md). La integridad como objetivo global (niveles lógico, transaccional y físico, concurrencia, mecanismos de las claves foráneas frente a bloqueos) se estudió en [S4D2](S4D2_INTEGRIDAD.md), y el costo del DDL en [S4D3](S4D3_DDL_DML.md). Este documento se centra en la **implementación**: cómo representa y hace cumplir cada motor cada tipo de restricción, qué estructuras crea, qué limitaciones tiene, cómo se añaden y modifican restricciones en tablas de producción y cómo las administra un DBA. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Una **restricción** (*constraint*) es una regla declarada sobre una tabla (o, en algunos casos, sobre un dominio o una vista) que el motor hace cumplir **automáticamente** en cada operación de escritura. Si una sentencia `INSERT`, `UPDATE`, `DELETE` o `MERGE` dejaría datos que violan la regla, el motor **rechaza la sentencia completa** con un error que identifica la restricción.

El estándar SQL define cinco tipos de restricciones de tabla, implementados por ambos motores:

| Restricción | Regla que impone |
| --- | --- |
| `NOT NULL` | La columna debe tener valor |
| `CHECK` | Cada fila debe cumplir una condición booleana |
| `UNIQUE` | No puede haber dos filas con los mismos valores (no nulos) en las columnas indicadas |
| `PRIMARY KEY` | `UNIQUE` + `NOT NULL`; identifica la fila, una por tabla |
| `FOREIGN KEY` | Los valores deben existir en una clave `PRIMARY KEY` o `UNIQUE` de otra tabla (o de la misma) |

A estas se suman restricciones propias de cada motor: las **restricciones de exclusión** de PostgreSQL, las restricciones sobre **vistas** de Oracle, y, en versiones recientes, las restricciones **temporales** de PostgreSQL 18 y los **dominios de uso** de Oracle 23ai.

Para el DBA, conocer las restricciones a nivel de implementación es necesario porque:

- Cada restricción crea o usa **estructuras físicas** (índices, triggers internos, entradas en el diccionario) que ocupan espacio y tienen costo en cada escritura.
- **Añadir** una restricción a una tabla grande es una operación DDL con bloqueos y validaciones que puede afectar a la disponibilidad.
- Los **errores de restricción** son uno de los mensajes más frecuentes en producción; interpretarlos rápido exige conocer sus códigos y nombres.
- Las restricciones condicionan las **cargas masivas**, el **particionamiento**, la **replicación** y las **migraciones** entre motores.

---

## 2. Fundamentos y conceptos

### 2.1. Anatomía de una restricción

Toda restricción tiene, en ambos motores:

- **Nombre:** identificador único dentro del esquema (Oracle) o de la tabla (PostgreSQL, salvo las que crean índices, cuyo nombre debe ser único en el esquema). Si no se indica, el motor lo genera.
- **Tipo:** `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` u otros específicos.
- **Columnas** afectadas y, según el tipo, una **expresión** (`CHECK`) o una **tabla y columnas referenciadas** (`FOREIGN KEY`).
- **Momento de verificación:** inmediato o diferible (`DEFERRABLE`).
- **Estado:** en Oracle, `ENABLE`/`DISABLE` y `VALIDATE`/`NOVALIDATE`, además de `RELY`/`NORELY`; en PostgreSQL, validada o `NOT VALID` y, desde la versión 18, `ENFORCED`/`NOT ENFORCED` para `CHECK` y `FOREIGN KEY`.

### 2.2. Nombres generados frente a nombres explícitos

| Motor | Nombre generado por defecto | Longitud máxima de identificadores |
| --- | --- | --- |
| PostgreSQL | `<tabla>_pkey`, `<tabla>_<columna>_key`, `<tabla>_<columna>_check`, `<tabla>_<columna>_fkey`, `<tabla>_<columna>_not_null` (18+) | 63 bytes (se truncan los nombres más largos) |
| Oracle Database | `SYS_C` seguido de un número (`SYS_C0012345`) | 128 bytes desde 12.2 (30 bytes en versiones anteriores) |

Un error `ORA-02291: integrity constraint (VENTAS.SYS_C0012345) violated` no dice nada a quien lo lee; `FK_PEDIDO_CLIENTE` dice exactamente qué relación falló. Además, los nombres generados por Oracle **difieren entre entornos** (desarrollo, pruebas, producción), lo que complica los scripts de migración que hacen referencia a una restricción por su nombre. Por eso las organizaciones definen una **convención de nombres**, por ejemplo:

| Prefijo | Tipo |
| --- | --- |
| `PK_<tabla>` | Clave primaria |
| `UK_<tabla>_<columnas>` | Única |
| `FK_<hija>_<padre>` | Clave foránea |
| `CK_<tabla>_<regla>` | Check |
| `NN_<tabla>_<columna>` | Not null (en Oracle, cuando se nombra) |

### 2.3. Restricciones y valores NULL: lógica de tres valores

SQL usa una **lógica de tres valores**: una condición puede ser **verdadera**, **falsa** o **desconocida** (cuando interviene un NULL). Las restricciones se comportan así:

- `CHECK` **rechaza solo si la condición es falsa**; si es desconocida, la fila se acepta (ver [S2D4](S2D4_CLAVES_RESTRICCIONES.md), sección 5.2).
- `UNIQUE` **no compara NULL con NULL**: varias filas con NULL no violan la unicidad (salvo `NULLS NOT DISTINCT` en PostgreSQL 15+).
- `FOREIGN KEY` con **algún valor NULL** en la columna hija **no se verifica** con la regla de coincidencia por defecto (`MATCH SIMPLE`; ver sección 3.5).

Las tres reglas tienen la misma raíz: un NULL no viola nada porque su valor es desconocido. El DBA debe decidir en cada caso si eso es lo que el negocio quiere y, si no, añadir `NOT NULL`.

### 2.4. Restricciones de columna, de tabla y de dominio

- **De columna** y **de tabla:** formas de declaración (ver [S2D4](S2D4_CLAVES_RESTRICCIONES.md), sección 3.2). Internamente ambos motores las almacenan igual.
- **De dominio:** la restricción pertenece a un tipo reutilizable, no a una tabla. En PostgreSQL, `CREATE DOMAIN ... CHECK (...)`; en Oracle 23ai, `CREATE DOMAIN` con restricciones asociadas (dominios de uso, *usecase domains*). Cambiar la regla del dominio afecta a todas las columnas que lo usan.

---

## 3. Arquitectura y componentes: cada restricción en cada motor

### 3.1. `NOT NULL`

#### PostgreSQL

- Hasta la versión 17, `NOT NULL` **no es una fila del catálogo de restricciones**: es un indicador en la definición de la columna (`pg_attribute.attnotnull`). Por eso no tiene nombre propio ni aparece en `pg_constraint`.
- **Desde la versión 18**, las restricciones `NOT NULL` se registran también en `pg_constraint` (tipo `n`), con nombre, y admiten `NOT VALID` y herencia controlada.
- Es la verificación más barata: se comprueba con el mapa de bits de nulos de la fila.

#### Oracle Database

- `NOT NULL` **es una restricción** del diccionario, de tipo `C` (*check*) en `DBA_CONSTRAINTS`, con condición `"COLUMNA" IS NOT NULL` en `SEARCH_CONDITION`. Tiene nombre (generado `SYS_C...` si no se indica) y estado.
- Puede declararse `ENABLE NOVALIDATE` y deshabilitarse, como cualquier otra restricción.
- Un `CHECK (col IS NOT NULL)` escrito a mano **no es equivalente** para el optimizador: solo la restricción `NOT NULL` nativa (en estado validado) permite ciertas optimizaciones, como usar un índice B-tree para responder `COUNT(*)` (los índices B-tree de Oracle no guardan entradas cuyas columnas sean todas NULL, por lo que sin `NOT NULL` el índice no puede representar todas las filas).

### 3.2. `CHECK`

Restricciones comunes a ambos motores:

- La expresión se evalúa **sobre la fila que se inserta o modifica**, sin acceso a otras filas ni a otras tablas.
- **No admite subconsultas** (`SELECT` dentro del `CHECK`).
- La expresión debe ser **determinista**: el mismo valor de fila debe dar siempre el mismo resultado.

Diferencias entre motores:

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Funciones no deterministas (`now()`, `SYSDATE`, `CURRENT_USER`) | No se prohíben explícitamente, pero la documentación advierte que el motor **asume** que el `CHECK` es inmutable; usarlas produce datos que después incumplen la regla sin que nadie lo detecte | **Prohibidas**: `SYSDATE`, `CURRENT_DATE`, `USER`, `UID`, `USERENV`, secuencias y pseudocolumnas (`ROWNUM`, `LEVEL`) generan error al crear la restricción |
| Funciones definidas por el usuario | Se permiten (se asume que son inmutables) | No se permiten llamadas a funciones PL/SQL de usuario |
| Referencia a otras columnas de la misma fila | Sí | Sí |
| Herencia en tablas heredadas | Se hereda, salvo `NO INHERIT` | No aplica |
| Uso por el optimizador | *Constraint exclusion* para descartar particiones o tablas heredadas | Transformaciones de consulta con restricciones validadas |

Que una regla dependa de la fecha actual ("la fecha de nacimiento no puede ser futura") **no puede** implementarse correctamente como `CHECK`: lo que hoy es válido seguirá almacenado mañana, pero un `CHECK` con `now()` reevaluado sobre los mismos datos podría dar otro resultado. Estas reglas se implementan con triggers o en la aplicación.

### 3.3. `UNIQUE`

- **PostgreSQL:** cada restricción `UNIQUE` **crea siempre un índice único B-tree** con el mismo nombre que la restricción. La unicidad la hace cumplir el propio índice al insertar la entrada. No puede usarse un índice no único para respaldarla.
- **Oracle Database:** la restricción se apoya en un índice, pero la relación es más flexible:
  - Si ya existe un índice adecuado sobre las columnas (cuyas columnas iniciales coinciden), Oracle **lo reutiliza**, aunque **no sea único**.
  - Si no existe, crea un índice único (con el nombre de la restricción, salvo que se indique otro con `USING INDEX`).
  - Si la restricción es `DEFERRABLE`, el índice **debe ser no único**, porque durante la transacción pueden existir duplicados temporales.
  - Al deshabilitar o eliminar la restricción, Oracle **elimina el índice que creó** para ella, salvo `KEEP INDEX`; si el índice existía antes, lo conserva.

Variantes en PostgreSQL:

- **`NULLS NOT DISTINCT`** (15+): trata los NULL como iguales (ver [S2D4](S2D4_CLAVES_RESTRICCIONES.md)).
- **Índices únicos parciales** (`CREATE UNIQUE INDEX ... WHERE condición`): garantizan unicidad solo para un subconjunto de filas, por ejemplo "un solo registro activo por cliente". **No son restricciones** (no aparecen en `pg_constraint` ni pueden ser referenciados por claves foráneas), pero hacen cumplir la regla igual.
- **Índices únicos de expresión** (`CREATE UNIQUE INDEX ... (lower(correo))`): unicidad sin distinguir mayúsculas; tampoco son restricciones formales.

En Oracle, el equivalente a la unicidad parcial o por expresión se consigue con **índices únicos basados en funciones** (por ejemplo, `CASE WHEN activo = 'S' THEN cliente_id END`, aprovechando que las entradas totalmente NULL no se indexan).

### 3.4. `PRIMARY KEY`

Combina `UNIQUE` y `NOT NULL`, con las implicaciones de índice descritas para `UNIQUE`. Particularidades:

- **PostgreSQL:** al declarar la clave primaria, las columnas pasan a ser `NOT NULL` automáticamente. El índice se llama `<tabla>_pkey` por defecto.
- **Oracle Database:** igual que `UNIQUE`, puede apoyarse en un índice no único preexistente. En **tablas organizadas por índice** (*IOT, Index-Organized Tables*), la clave primaria **es** la estructura de almacenamiento de la tabla: las filas se guardan ordenadas dentro del propio índice B-tree.
- **Columnas identidad:** en ambos motores, `GENERATED ... AS IDENTITY` genera los valores, pero **no crea** por sí sola una clave primaria ni una restricción de unicidad; hay que declararla. Con `GENERATED BY DEFAULT`, se pueden insertar valores manuales que colisionen con los generados.

### 3.5. `FOREIGN KEY`

Requisitos y opciones comunes:

- Las columnas referenciadas deben tener una restricción **`PRIMARY KEY` o `UNIQUE`** (en Oracle, en estado habilitado). No basta con un índice único que no sea restricción.
- Tipos de datos **compatibles** entre las columnas hija y padre.
- Puede ser **compuesta** (varias columnas) y **autorreferencial** (la tabla se referencia a sí misma, como en `empleado.jefe_id`).
- **Las columnas de la tabla hija no reciben índice automáticamente** en ninguno de los dos motores; las consecuencias se analizaron en [S4D2](S4D2_INTEGRIDAD.md), sección 4.2.

Reglas de coincidencia (*match*) para claves compuestas con NULL:

| Regla | Comportamiento | Soporte |
| --- | --- | --- |
| `MATCH SIMPLE` (por defecto) | Si **alguna** columna es NULL, la fila no se verifica | PostgreSQL y Oracle (único comportamiento en Oracle) |
| `MATCH FULL` | Todas las columnas NULL, o ninguna; si ninguna, debe existir el padre | Solo PostgreSQL |
| `MATCH PARTIAL` | Definida por el estándar | No implementada en ninguno de los dos |

Con `MATCH SIMPLE`, una clave foránea compuesta `(pais, ciudad)` con valores `('CO', NULL)` se acepta aunque `'CO'` no exista en el padre. Es una fuente de datos inconsistentes poco conocida.

Implementación:

- **PostgreSQL:** triggers internos (`RI_FKey_*`), descritos en [S4D2](S4D2_INTEGRIDAD.md). Desde la versión 12 se admiten claves foráneas **que referencian tablas particionadas**.
- **Oracle Database:** verificación integrada en el motor. Además, el **particionamiento por referencia** (*reference partitioning*) usa una clave foránea `NOT NULL` para que la tabla hija herede el esquema de particiones de la padre.

### 3.6. Restricciones de exclusión (PostgreSQL)

`EXCLUDE USING método (columna WITH operador, ...)` garantiza que **ningún par de filas** cumpla a la vez todas las comparaciones indicadas. `UNIQUE` es el caso particular en que todos los operadores son `=`. Requieren un índice que soporte los operadores (habitualmente **GiST**). Se presentaron con un ejemplo en [S4D2](S4D2_INTEGRIDAD.md), sección 6.4. Oracle no tiene un equivalente declarativo.

### 3.7. Restricciones temporales (PostgreSQL 18)

PostgreSQL 18 incorpora restricciones con **semántica de periodo**:

- `PRIMARY KEY (id, vigencia WITHOUT OVERLAPS)` y `UNIQUE (..., periodo WITHOUT OVERLAPS)`: para un mismo `id`, los rangos de vigencia no pueden solaparse. Internamente se implementan con un índice GiST, como una restricción de exclusión.
- `FOREIGN KEY (id, PERIOD vigencia) REFERENCES padre (id, PERIOD vigencia)`: el periodo del hijo debe estar cubierto por los periodos del padre.

Son útiles para tablas con historial de versiones (precios vigentes, contratos). Al ser recientes, hay que verificar su soporte en herramientas y versiones antes de usarlas.

### 3.8. Restricciones sobre vistas (Oracle)

Oracle permite declarar `PRIMARY KEY`, `UNIQUE` y `FOREIGN KEY` sobre **vistas**, solo en estado `DISABLE NOVALIDATE` (y opcionalmente `RELY`). **No se hacen cumplir**: sirven como **metadatos** para el optimizador (reescritura de consultas sobre vistas materializadas) y para herramientas de modelado. PostgreSQL no admite restricciones sobre vistas.

### 3.9. Dónde se registran: el diccionario de datos

| Información | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Restricciones | `pg_constraint` (`contype`: `p`, `u`, `f`, `c`, `x`, `n` en 18+; `t` para triggers de restricción) | `DBA_CONSTRAINTS` (`CONSTRAINT_TYPE`: `P`, `U`, `R`, `C`, `V`, `O`) |
| Columnas de cada restricción | `pg_constraint.conkey` y `confkey` (arreglos de números de columna) | `DBA_CONS_COLUMNS` |
| Definición legible | `pg_get_constraintdef(oid)` | `SEARCH_CONDITION` (o `SEARCH_CONDITION_VC`), `DBMS_METADATA.GET_DDL('CONSTRAINT', ...)` |
| Índice asociado | `pg_constraint.conindid` | `DBA_CONSTRAINTS.INDEX_NAME` |
| Estado | `convalidated`, `condeferrable`, `condeferred`, `conenforced` (18+) | `STATUS`, `VALIDATED`, `DEFERRABLE`, `DEFERRED`, `RELY` |
| Vista estándar | `information_schema.table_constraints` y relacionadas | No ofrece `information_schema` |

Los tipos `V` y `O` de Oracle corresponden a `WITH CHECK OPTION` y `WITH READ ONLY` en vistas.

---

## 4. Funcionamiento interno

### 4.1. Momento de verificación de cada tipo

| Restricción | PostgreSQL | Oracle Database |
| --- | --- | --- |
| `NOT NULL`, `CHECK` | Al construir cada fila, antes de escribirla | Al procesar cada fila |
| `UNIQUE` / `PRIMARY KEY` no diferibles | Al insertar la entrada en el índice, fila a fila | Al final de la sentencia (semántica de sentencia) |
| `UNIQUE` / `PRIMARY KEY` diferibles | Fila a fila con verificación tentativa; recheck al final de la sentencia o al `COMMIT` | Al `COMMIT` (o al cambiar a `IMMEDIATE`) |
| `FOREIGN KEY` | Triggers internos al final de la sentencia (o al `COMMIT` si es diferida) | Al final de la sentencia (o al `COMMIT` si es diferida) |
| Exclusión | Al insertar en el índice GiST | No aplica |

Este detalle explica un comportamiento que sorprende en PostgreSQL:

```sql
-- Tabla con PRIMARY KEY (id) y valores 1, 2, 3
UPDATE t SET id = id + 1;
```

- En **Oracle** funciona: la unicidad se verifica al final de la sentencia, cuando los valores ya son 2, 3, 4.
- En **PostgreSQL** puede fallar con `duplicate key value violates unique constraint`: al actualizar la fila con `id = 1` a `2`, el índice todavía contiene el `2` original. Depende del orden físico en que se procesen las filas. La solución es declarar la restricción `DEFERRABLE` (aunque sea `INITIALLY IMMEDIATE`), lo que hace que la verificación sea al final de la sentencia.

### 4.2. Cómo un índice hace cumplir la unicidad

Al insertar una entrada en un índice único B-tree:

1. El motor busca en el índice la posición que corresponde a la clave.
2. Si encuentra entradas con la misma clave, comprueba si las filas a las que apuntan están **vivas** o pertenecen a transacciones **no confirmadas**.
3. Si otra transacción no confirmada insertó la misma clave, la sesión actual **espera** a que esa transacción termine: si confirma, se produce el error de duplicado; si revierte, la inserción continúa.
4. Si no hay conflicto, se inserta la entrada.

Este paso 3 es la razón por la que `UNIQUE` es seguro bajo concurrencia (ver [S4D2](S4D2_INTEGRIDAD.md), sección 5.3), y también la razón por la que dos sesiones que insertan la misma clave se **bloquean** entre sí. En PostgreSQL, `INSERT ... ON CONFLICT` aprovecha este mecanismo para resolver el conflicto sin error.

### 4.3. Añadir una restricción a una tabla con datos

Añadir una restricción implica dos trabajos distintos: **registrarla** (instantáneo) y **validar** las filas existentes (proporcional al tamaño de la tabla). El problema operativo es qué bloqueo se mantiene durante la validación.

#### PostgreSQL

| Operación | Bloqueo en la tabla | Lectura de la tabla |
| --- | --- | --- |
| `ADD CONSTRAINT ... CHECK` | `ACCESS EXCLUSIVE` | Completa, con el bloqueo tomado |
| `ADD CONSTRAINT ... CHECK ... NOT VALID` | `ACCESS EXCLUSIVE` (breve) | Ninguna |
| `VALIDATE CONSTRAINT` | `SHARE UPDATE EXCLUSIVE` (permite lecturas y escrituras) | Completa |
| `ADD CONSTRAINT ... FOREIGN KEY` | `SHARE ROW EXCLUSIVE` en ambas tablas (bloquea escrituras) | Completa de la hija |
| `ADD CONSTRAINT ... FOREIGN KEY ... NOT VALID` + `VALIDATE` | Breve + `SHARE UPDATE EXCLUSIVE` en la hija y `ROW SHARE` en la padre | Completa durante `VALIDATE` |
| `ALTER COLUMN ... SET NOT NULL` | `ACCESS EXCLUSIVE` | Completa, **salvo** que exista un `CHECK (col IS NOT NULL)` validado (12+) |
| `ADD PRIMARY KEY` / `UNIQUE` | `ACCESS EXCLUSIVE` + construcción del índice | Completa |
| `CREATE UNIQUE INDEX CONCURRENTLY` + `ADD CONSTRAINT ... USING INDEX` | Índice sin bloquear escrituras; luego `ACCESS EXCLUSIVE` breve | Completa durante el índice |

La técnica en dos fases (`NOT VALID` + `VALIDATE`, o índice concurrente + `USING INDEX`) convierte una operación que detiene la aplicación en una que solo la frena brevemente.

#### Oracle Database

- `ADD CONSTRAINT ... ENABLE VALIDATE` (comportamiento por defecto) bloquea la tabla para DML durante la validación.
- `ADD CONSTRAINT ... ENABLE NOVALIDATE` registra la restricción y la aplica a las filas nuevas sin leer las existentes.
- Pasar después de `ENABLE NOVALIDATE` a `ENABLE VALIDATE` **no bloquea el DML** concurrente durante la validación: es la técnica en dos fases equivalente a la de PostgreSQL.
- Para `PRIMARY KEY` y `UNIQUE`, el índice puede crearse antes con `CREATE INDEX ... ONLINE` y la restricción asociarse con `USING INDEX`.
- Añadir `NOT NULL` a una columna con datos requiere validarla; una alternativa es `ENABLE NOVALIDATE` y validar después.

### 4.4. Restricciones diferibles por dentro

Una restricción diferible permite estados intermedios inválidos dentro de la transacción:

- **PostgreSQL:** para `UNIQUE` y `PRIMARY KEY` diferibles, el índice sigue siendo único, pero la inserción de un posible duplicado no falla de inmediato: se registra como pendiente y se **vuelve a comprobar** al final. Las claves foráneas diferibles encolan los eventos de sus triggers internos hasta el `COMMIT`. Solo `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` y `EXCLUDE` pueden ser diferibles; `NOT NULL` y `CHECK` no.
- **Oracle Database:** cualquier restricción puede ser diferible, incluidas `NOT NULL` y `CHECK`. `UNIQUE` y `PRIMARY KEY` diferibles **exigen un índice no único**. Si la verificación al `COMMIT` falla, la transacción **completa se revierte** (`ORA-02091: transaction rolled back`).

Las restricciones diferibles tienen costo: en PostgreSQL, una clave primaria diferible **no puede** usarse como árbitro de `INSERT ... ON CONFLICT`; en Oracle, el índice no único puede ser menos eficiente para el optimizador.

### 4.5. Errores de restricción

Cada motor identifica con un código el tipo de violación. Reconocerlos permite diagnosticar en segundos:

| Violación | PostgreSQL (SQLSTATE) | Oracle Database |
| --- | --- | --- |
| `NOT NULL` | `23502` `not_null_violation` | `ORA-01400: cannot insert NULL` / `ORA-01407: cannot update to NULL` |
| `CHECK` | `23514` `check_violation` | `ORA-02290: check constraint violated` |
| `UNIQUE` / `PRIMARY KEY` | `23505` `unique_violation` | `ORA-00001: unique constraint violated` |
| `FOREIGN KEY`: no existe el padre | `23503` `foreign_key_violation` | `ORA-02291: integrity constraint violated - parent key not found` |
| `FOREIGN KEY`: existen hijos | `23503` `foreign_key_violation` | `ORA-02292: integrity constraint violated - child record found` |
| Exclusión | `23P01` `exclusion_violation` | No aplica |
| Fallo al validar una restricción nueva | `23514` / `23503` con el detalle de la fila | `ORA-02293: cannot validate - check constraint violated` / `ORA-02298: cannot validate - parent keys not found` |
| Restricción diferida falla en el `COMMIT` | Error del tipo correspondiente en el `COMMIT` | `ORA-02091` + error del tipo |

En PostgreSQL, todos los códigos de violación de integridad empiezan por la clase **`23`** (*integrity constraint violation*), lo que permite a las aplicaciones tratarlos de forma genérica.

### 4.6. Manejo de filas que violan restricciones

Cuando una carga o una validación encuentra filas inválidas, el DBA necesita saber **cuáles** son:

- **Oracle — tabla de excepciones:** `ALTER TABLE ... ENABLE VALIDATE CONSTRAINT ... EXCEPTIONS INTO exceptions` guarda el `ROWID` de cada fila que viola la restricción (la tabla se crea con el script `utlexcpt.sql`).
- **Oracle — registro de errores DML** (*DML error logging*): `INSERT ... LOG ERRORS INTO err$_tabla REJECT LIMIT UNLIMITED` continúa la carga y registra cada fila rechazada con el error. La tabla de errores se crea con `DBMS_ERRLOG.CREATE_ERROR_LOG`.
- **PostgreSQL:** no tiene un mecanismo equivalente de registro de filas rechazadas por restricciones en `INSERT`. Las alternativas son localizar las filas con consultas antes de validar, `INSERT ... ON CONFLICT DO NOTHING` para ignorar duplicados, o cargar en una tabla intermedia sin restricciones y depurar desde allí. `COPY ... ON_ERROR ignore` (17+) solo omite errores de **conversión de tipo**, no violaciones de restricciones.

---

## 5. Conceptos técnicos importantes

### 5.1. Costo de cada restricción en las escrituras

| Restricción | Costo por fila escrita |
| --- | --- |
| `NOT NULL` | Mínimo |
| `CHECK` | Evaluar la expresión (bajo, salvo expresiones complejas) |
| `UNIQUE` / `PRIMARY KEY` | Mantener el índice: búsqueda e inserción en el B-tree, más espacio y registro de transacciones |
| `FOREIGN KEY` en la hija | Búsqueda en el índice de la clave de la tabla padre + bloqueo de la fila padre (PostgreSQL) |
| `FOREIGN KEY` en el padre (al borrar o cambiar la clave) | Búsqueda de hijos: barata con índice en la hija, recorrido completo sin él |
| Exclusión | Búsqueda en índice GiST, más costosa que un B-tree |

El costo es casi siempre aceptable frente al riesgo de datos inválidos, pero en tablas de altísima tasa de inserción el DBA debe conocerlo y medirlo, no suponerlo.

### 5.2. Restricciones y particionamiento

- **PostgreSQL:** en una tabla particionada, una restricción `UNIQUE` o `PRIMARY KEY` **debe incluir todas las columnas de la clave de partición**, porque cada partición tiene su propio índice y no existe un índice global que compruebe la unicidad entre particiones.
- **Oracle Database:** la unicidad sobre columnas que no incluyen la clave de partición se consigue con un **índice global**; incluir la clave de partición permite un **índice local** (uno por partición), más fácil de mantener al añadir o eliminar particiones.

El particionamiento se estudiará en detalle más adelante; aquí basta saber que **condiciona el diseño de las claves**.

### 5.3. Restricciones y replicación lógica

- En **PostgreSQL**, la replicación lógica necesita identificar las filas que se actualizan o borran mediante una **identidad de réplica** (`REPLICA IDENTITY`), que por defecto es la **clave primaria**. Una tabla sin clave primaria no puede replicar `UPDATE` ni `DELETE`, salvo configurando otra identidad.
- En el lado del suscriptor, los **triggers y las claves foráneas** se ejecutan con `session_replication_role = replica`: las claves foráneas **no se verifican** en los cambios replicados.
- En **Oracle**, herramientas como GoldenGate también dependen de claves primarias o únicas para identificar filas; sin ellas usan todas las columnas, con peor rendimiento.

### 5.4. `NOT ENFORCED`, `RELY` y restricciones informativas

A veces se quiere **declarar** una relación sin que el motor la haga cumplir, por ejemplo en un data warehouse donde la integridad ya se garantiza en el proceso ETL y el costo de verificar sería alto:

- **Oracle:** `DISABLE NOVALIDATE RELY` declara la restricción como **informativa**: no se verifica, pero el optimizador puede confiar en ella (con `QUERY_REWRITE_INTEGRITY = TRUSTED`).
- **PostgreSQL 18:** `NOT ENFORCED` para `CHECK` y `FOREIGN KEY`: la restricción queda registrada pero no se verifica. Al contrario que `RELY` en Oracle, el optimizador de PostgreSQL **no** la usa para optimizar.

En ambos casos, si los datos no cumplen la regla declarada, el error lo cometió quien la declaró, no el motor.

### 5.5. Restricciones frente a triggers

| Criterio | Restricción declarativa | Trigger |
| --- | --- | --- |
| Expresividad | Limitada a los tipos de restricción | Cualquier lógica |
| Seguridad bajo concurrencia | Garantizada por el motor | Responsabilidad de quien lo programa |
| Rendimiento | Optimizado internamente | Ejecuta código por fila o sentencia |
| Visibilidad | En el diccionario, documentación automática | Hay que leer el código |
| Uso por el optimizador | Sí | No |
| Desactivación accidental | Requiere DDL explícito | También, y en PostgreSQL `session_replication_role` los omite |

PostgreSQL ofrece un tipo intermedio: el **trigger de restricción** (`CREATE CONSTRAINT TRIGGER`), un trigger `AFTER ... FOR EACH ROW` que puede ser **diferible** y aparece en `pg_constraint` (tipo `t`). Es el mecanismo que usan internamente las claves foráneas.

### 5.6. Aserciones

El estándar SQL define **`CREATE ASSERTION`**, una restricción de nivel de base de datos que puede consultar varias tablas ("el total de cada factura coincide con la suma de sus líneas"). PostgreSQL no la implementa. Las versiones recientes de Oracle AI Database 26ai la incorporan; su disponibilidad debe comprobarse en la versión concreta (ver [S4D2](S4D2_INTEGRIDAD.md), sección 5.4).

---

## 6. Ejemplos ilustrativos

### 6.1. Tabla con restricciones nombradas según una convención

```sql
-- Oracle Database
CREATE TABLE pedido (
    pedido_id    NUMBER(19)        CONSTRAINT nn_pedido_id       NOT NULL,
    cliente_id   NUMBER(19)        CONSTRAINT nn_pedido_cliente  NOT NULL,
    numero       VARCHAR2(20 CHAR) CONSTRAINT nn_pedido_numero   NOT NULL,
    estado       VARCHAR2(12 CHAR) CONSTRAINT nn_pedido_estado   NOT NULL,
    fecha_pedido DATE              CONSTRAINT nn_pedido_fecha    NOT NULL,
    fecha_envio  DATE,
    CONSTRAINT pk_pedido          PRIMARY KEY (pedido_id),
    CONSTRAINT uk_pedido_numero   UNIQUE (numero),
    CONSTRAINT fk_pedido_cliente  FOREIGN KEY (cliente_id) REFERENCES cliente (cliente_id),
    CONSTRAINT ck_pedido_estado   CHECK (estado IN ('NUEVO','PAGADO','ENVIADO','ANULADO')),
    CONSTRAINT ck_pedido_fechas   CHECK (fecha_envio IS NULL OR fecha_envio >= fecha_pedido)
);

CREATE INDEX ix_pedido_cliente ON pedido (cliente_id);   -- índice de la clave foránea
```

Cada restricción, incluidas las `NOT NULL`, tiene un nombre que identifica la tabla y la regla. El índice sobre `cliente_id` se crea explícitamente, porque ninguna clave foránea lo crea por sí sola.

### 6.2. Inventario de restricciones desde el diccionario

```sql
-- PostgreSQL
SELECT conrelid::regclass             AS tabla,
       conname                        AS restriccion,
       contype                        AS tipo,
       pg_get_constraintdef(oid)      AS definicion,
       convalidated                   AS validada,
       condeferrable                  AS diferible
FROM   pg_constraint
WHERE  connamespace = 'ventas'::regnamespace
ORDER  BY 1, 3;
```

```sql
-- Oracle Database
SELECT c.table_name, c.constraint_name, c.constraint_type,
       c.search_condition_vc, c.r_constraint_name,
       c.status, c.validated, c.deferrable, c.index_name
FROM   dba_constraints c
WHERE  c.owner = 'VENTAS'
ORDER  BY c.table_name, c.constraint_type;
```

Son las consultas base para documentar un esquema, revisar el cumplimiento de la convención de nombres y detectar restricciones deshabilitadas o no validadas.

### 6.3. Añadir una clave foránea en dos fases

```sql
-- PostgreSQL: fase 1, registro instantáneo; las filas nuevas ya se verifican
ALTER TABLE pedido
    ADD CONSTRAINT fk_pedido_cliente FOREIGN KEY (cliente_id)
    REFERENCES cliente (cliente_id) NOT VALID;

-- Fase 2, validación de las filas existentes sin bloquear lecturas ni escrituras
ALTER TABLE pedido VALIDATE CONSTRAINT fk_pedido_cliente;
```

```sql
-- Oracle: fase 1
ALTER TABLE pedido
    ADD CONSTRAINT fk_pedido_cliente FOREIGN KEY (cliente_id)
    REFERENCES cliente (cliente_id) ENABLE NOVALIDATE;

-- Fase 2, validación sin bloquear el DML concurrente
ALTER TABLE pedido MODIFY CONSTRAINT fk_pedido_cliente VALIDATE;
```

### 6.4. Clave primaria a partir de un índice construido sin bloqueo (PostgreSQL)

```sql
CREATE UNIQUE INDEX CONCURRENTLY pk_pedido_idx ON pedido (pedido_id);

ALTER TABLE pedido
    ADD CONSTRAINT pk_pedido PRIMARY KEY USING INDEX pk_pedido_idx;
-- El índice pasa a llamarse como la restricción (pk_pedido)
```

Si la columna admitía NULL, el `ADD PRIMARY KEY` tendrá que comprobar que no hay NULL antes de marcarla `NOT NULL`, con `ACCESS EXCLUSIVE`; la sección 4.3 describe cómo evitar ese recorrido.

### 6.5. Unicidad condicional

```sql
-- PostgreSQL: una sola dirección principal por cliente (índice único parcial)
CREATE UNIQUE INDEX ux_direccion_principal
    ON direccion (cliente_id)
    WHERE es_principal;
```

```sql
-- Oracle: mismo efecto con un índice único basado en función
CREATE UNIQUE INDEX ux_direccion_principal
    ON direccion (CASE WHEN es_principal = 'S' THEN cliente_id END);
-- Las filas no principales producen NULL y no entran en el índice
```

Ninguno de los dos es una restricción formal (no aparece en el catálogo de restricciones ni puede referenciarse desde una clave foránea), pero ambos hacen cumplir la regla de forma declarativa y segura bajo concurrencia.

### 6.6. Clave foránea compuesta y `MATCH FULL`

```sql
-- PostgreSQL
CREATE TABLE sucursal (
    pais    CHAR(2),
    ciudad  VARCHAR(40),
    nombre  VARCHAR(80),
    CONSTRAINT fk_sucursal_ciudad FOREIGN KEY (pais, ciudad)
        REFERENCES ciudad (pais, ciudad) MATCH FULL
);
-- ('CO', NULL) es rechazada: o ambas columnas son NULL o ninguna
-- Con MATCH SIMPLE (por defecto, y único comportamiento en Oracle) sería aceptada
```

### 6.7. Restricción diferible para intercambiar valores únicos

```sql
-- PostgreSQL
ALTER TABLE ranking
    ADD CONSTRAINT uk_ranking_posicion UNIQUE (posicion)
    DEFERRABLE INITIALLY IMMEDIATE;

BEGIN;
SET CONSTRAINTS uk_ranking_posicion DEFERRED;
UPDATE ranking SET posicion = 2 WHERE equipo = 'A';   -- temporalmente duplicada
UPDATE ranking SET posicion = 1 WHERE equipo = 'B';
COMMIT;                                              -- se verifica aquí
```

Sin `DEFERRABLE`, el primer `UPDATE` fallaría al duplicar la posición 2.

### 6.8. Registrar las filas que violan una restricción (Oracle)

```sql
-- Tabla de errores para la carga
EXEC DBMS_ERRLOG.CREATE_ERROR_LOG('PEDIDO');

INSERT INTO pedido
SELECT * FROM pedido_staging
LOG ERRORS INTO err$_pedido ('carga_2026_12_10') REJECT LIMIT UNLIMITED;

SELECT ora_err_number$, ora_err_mesg$, numero
FROM   err$_pedido
WHERE  ora_err_tag$ = 'carga_2026_12_10';
```

La carga inserta las filas válidas y deja las rechazadas, con su error, en la tabla `err$_pedido`, en lugar de abortar por la primera violación.

---

## 7. Enfoque profesional DBA

- **Definir y hacer cumplir una convención de nombres** para todas las restricciones, incluida `NOT NULL` en Oracle, y revisarla en cada despliegue con consultas al diccionario.
- **Exigir clave primaria en todas las tablas:** es requisito de la integridad de entidad, de la replicación lógica y de muchas herramientas de migración y sincronización.
- **Indexar las claves foráneas** según el patrón de uso, y revisar periódicamente las que no tienen índice.
- **Planificar la incorporación de restricciones en producción** con la técnica en dos fases (`NOT VALID`/`VALIDATE`, `ENABLE NOVALIDATE`/`VALIDATE`, índice concurrente u online + `USING INDEX`), estimando la duración de la validación con el volumen real.
- **Mantener un inventario de restricciones no validadas, deshabilitadas, `RELY` o `NOT ENFORCED`**, con su justificación y fecha prevista de validación.
- **Conocer los códigos de error** de cada motor para diagnosticar rápidamente fallos de aplicaciones y cargas.
- **Diseñar las cargas masivas** con mecanismos de rechazo controlado (registro de errores DML en Oracle, tablas intermedias en PostgreSQL) en lugar de deshabilitar restricciones sin verificar después.
- **Revisar las restricciones `CHECK`** en busca de funciones no deterministas (en PostgreSQL, donde el motor no las prohíbe) y de reglas que deberían ser `NOT NULL`.
- **Considerar las restricciones al diseñar el particionamiento**, porque la clave de partición limita las claves únicas posibles en PostgreSQL y determina el tipo de índice en Oracle.
- **En migraciones entre motores**, revisar las diferencias: `NOT NULL` como restricción con nombre (Oracle) o indicador de columna (PostgreSQL < 18), momento de verificación de `UNIQUE`, `MATCH FULL`, restricciones diferibles sobre `CHECK`, índices parciales frente a índices basados en funciones, y nombres `SYS_C...` que no deben trasladarse.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Restricciones sin nombre explícito | Errores ilegibles y nombres distintos entre entornos (Oracle `SYS_C...`) | Convención de nombres obligatoria |
| `CHECK` con funciones no deterministas (PostgreSQL) | Datos que dejan de cumplir la regla sin detección; fallos al restaurar con `pg_dump` | Triggers o validación en la aplicación |
| Funciones de usuario en `CHECK` (PostgreSQL) | Si la función cambia o consulta otras tablas, la restricción deja de ser fiable | Expresiones autocontenidas |
| `UPDATE` masivo de una clave única en PostgreSQL | Fallos de duplicado según el orden físico | `DEFERRABLE INITIALLY IMMEDIATE` |
| Restricción única diferible en PostgreSQL | No sirve como árbitro de `ON CONFLICT` | No hacerla diferible si se usa *upsert* |
| Clave foránea compuesta con columnas nullable | `MATCH SIMPLE` acepta referencias parciales inexistentes | `NOT NULL` en todas las columnas o `MATCH FULL` (PostgreSQL) |
| Clave foránea sin índice | Bloqueos (Oracle) y recorridos completos (ambos) | Índice en las columnas hijas |
| `ADD CONSTRAINT` directo en tabla grande | Bloqueo prolongado de lecturas o escrituras | Técnica en dos fases |
| `DISABLE` sin `VALIDATE` posterior | Datos inválidos permanentes | Inventario y validación programada |
| `RELY` / `NOT ENFORCED` sobre datos que no cumplen | Resultados de consulta incorrectos (Oracle con `RELY`) | Solo con integridad garantizada por el proceso de carga |
| Tabla sin clave primaria en replicación lógica (PostgreSQL) | No se replican `UPDATE` ni `DELETE` | Clave primaria o `REPLICA IDENTITY` |
| Claves foráneas en el suscriptor de replicación lógica | No se verifican en los cambios replicados | Garantizar la integridad en el origen |
| `UNIQUE`/`PRIMARY KEY` en tabla particionada (PostgreSQL) | Debe incluir la clave de partición | Considerarlo al elegir la clave de partición |
| Índice único parcial o de expresión tomado como restricción | No puede ser referenciado por claves foráneas ni aparece en el catálogo de restricciones | Documentarlo como regla de integridad |
| Restricciones temporales (PostgreSQL 18), `NOT ENFORCED` (18), aserciones (Oracle 26ai) | No disponibles en versiones anteriores | Verificar la versión de producción |

---

## 9. Resumen conceptual

- Una **restricción** es una regla declarada que el motor hace cumplir en cada escritura, rechazando la sentencia completa si se viola.
- Los cinco tipos estándar son `NOT NULL`, `CHECK`, `UNIQUE`, `PRIMARY KEY` y `FOREIGN KEY`; PostgreSQL añade **exclusión** y, en la versión 18, restricciones **temporales**; Oracle admite restricciones **informativas sobre vistas**.
- **Nombrar** las restricciones con una convención hace legibles los errores y estables los scripts entre entornos.
- Los NULL no violan `CHECK`, `UNIQUE` ni `FOREIGN KEY` con `MATCH SIMPLE`: la obligatoriedad se exige con `NOT NULL`.
- En **Oracle**, `NOT NULL` es una restricción `CHECK` con nombre y estado; en **PostgreSQL** es un indicador de columna hasta la versión 17 y una restricción del catálogo desde la 18.
- `CHECK` solo ve la fila actual, sin subconsultas; Oracle **prohíbe** funciones no deterministas y PostgreSQL **supone** que no se usan.
- `UNIQUE` y `PRIMARY KEY` se apoyan en **índices**: PostgreSQL crea siempre un índice único; Oracle puede reutilizar uno existente, incluso no único, y lo exige no único si la restricción es diferible.
- PostgreSQL verifica la unicidad **fila a fila** y Oracle **al final de la sentencia**, lo que cambia el resultado de ciertos `UPDATE` masivos.
- Las claves foráneas requieren una clave `PRIMARY KEY` o `UNIQUE` en el padre y **no crean índice** en la hija.
- Las restricciones se añaden en producción con la **técnica en dos fases**: registrar sin validar y validar después con bloqueos que no detienen el DML.
- Cada violación tiene un **código de error** reconocible (clase `23` en PostgreSQL; `ORA-00001`, `ORA-01400`, `ORA-02290`, `ORA-02291`, `ORA-02292` en Oracle).
- Las restricciones condicionan el **particionamiento**, la **replicación lógica** y las **cargas masivas**, y su inventario y estado son responsabilidad del DBA.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL — CREATE TABLE (cláusulas de restricción)](https://www.postgresql.org/docs/current/sql-createtable.html)
- [PostgreSQL — ALTER TABLE (`NOT VALID`, `VALIDATE CONSTRAINT`, `USING INDEX`)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — `pg_constraint` catalog](https://www.postgresql.org/docs/current/catalog-pg-constraint.html)
- [PostgreSQL — SET CONSTRAINTS](https://www.postgresql.org/docs/current/sql-set-constraints.html)
- [PostgreSQL — Unique Indexes y Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [PostgreSQL — CREATE CONSTRAINT TRIGGER](https://www.postgresql.org/docs/current/sql-createtrigger.html)
- [PostgreSQL — Table Partitioning (limitaciones de restricciones únicas)](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [PostgreSQL — Logical Replication: Replica Identity](https://www.postgresql.org/docs/current/logical-replication-publication.html)
- [PostgreSQL — Error Codes (Appendix A)](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [PostgreSQL 18 — Release Notes](https://www.postgresql.org/docs/18/release-18.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: constraint](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/constraint.html)
- [Oracle Database 19c — Concepts: Data Integrity](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-integrity.html)
- [Oracle Database 19c — Development Guide: Maintaining Data Integrity in Database Applications](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/constraints.html)
- [Oracle Database 19c — Administrator's Guide: Managing Integrity Constraints](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-schema-objects.html)
- [Oracle Database 19c — Reference: `ALL_CONSTRAINTS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_CONSTRAINTS.html)
- [Oracle Database 19c — SQL Language Reference: INSERT (`error_logging_clause`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/INSERT.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_ERRLOG`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_ERRLOG.html)
- [Oracle Database 19c — Error Messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/index.html)
- [Oracle Database 23ai — Usecase Domains](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/create-domain.html)

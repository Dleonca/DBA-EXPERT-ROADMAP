# EXISTS y operadores

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian los **operadores de subconsulta** (`EXISTS`, `NOT EXISTS`, `IN`, `NOT IN`, `ANY`/`SOME`, `ALL`), los **operadores de conjunto** (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`/`MINUS`) y los operadores de comparación **seguros ante NULL**, con su semántica exacta en la lógica de tres valores de SQL y su implementación interna en cada motor: semi-joins, anti-joins, anti-joins conscientes de NULL, listas `IN` y operaciones de conjunto. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Los algoritmos de join y la idea de semi-join y anti-join se introdujeron en [S5D1](S5D1_JOIN_AVANZADOS.md); la clasificación y evaluación de subconsultas (`InitPlan`, `SubPlan`, desanidado, caché de subconsultas) en [S5D2](S5D2_SUBCONSULTAS.md). Las CTE se estudian en [S5D4](S5D4_CTE.md).

---

## 1. Introducción

Una subconsulta devuelve un conjunto de filas; para usarla en una condición, hace falta un **operador** que convierta ese conjunto en un valor de verdad. SQL ofrece varios, que responden a preguntas distintas:

| Pregunta | Operador |
| --- | --- |
| ¿Existe al menos una fila que cumpla la condición? | `EXISTS` |
| ¿No existe ninguna? | `NOT EXISTS` |
| ¿El valor está en esta lista? | `IN` |
| ¿El valor no está en esta lista? | `NOT IN` |
| ¿El valor cumple la comparación con **alguno** de la lista? | `ANY` / `SOME` |
| ¿El valor cumple la comparación con **todos** los de la lista? | `ALL` |

Por otra parte, los **operadores de conjunto** combinan los resultados completos de dos consultas: unirlos (`UNION`), quedarse con lo común (`INTERSECT`) o con la diferencia (`EXCEPT` / `MINUS`).

Parecen operadores sencillos, pero concentran algunos de los errores más peligrosos de SQL, porque interactúan con **NULL** de formas poco intuitivas:

- `NOT IN` con un solo NULL en la subconsulta devuelve **cero filas**, sin error.
- `ALL` sobre un conjunto vacío es **verdadero** para cualquier valor.
- `IN` y `=` consideran que dos NULL **no son iguales**, pero `UNION`, `INTERSECT` y `EXCEPT` consideran que **sí lo son**.

Para un DBA, dominar estos operadores es importante porque:

- Son la forma estándar de expresar **semi-joins y anti-joins**, presentes en casi todas las consultas de negocio ("clientes con pedidos", "productos sin ventas", "registros sin conciliar").
- La elección entre `NOT EXISTS`, `NOT IN`, `LEFT JOIN ... IS NULL` o `EXCEPT` cambia **el resultado** en presencia de NULL y **el plan** en cada motor.
- Las **listas `IN` largas** generadas por aplicaciones y ORM tienen límites (Oracle admite como máximo 1 000 expresiones) y afectan al análisis y a la caché de sentencias.
- `UNION` en lugar de `UNION ALL` añade una eliminación de duplicados (ordenación o hash) que puede ser la parte más costosa de una consulta.

---

## 2. Fundamentos y conceptos

### 2.1. La lógica de tres valores

En SQL, una condición puede ser **verdadera** (`TRUE`), **falsa** (`FALSE`) o **desconocida** (`UNKNOWN`). Cualquier comparación con NULL mediante `=`, `<>`, `<`, `>` da **desconocido**: no se sabe si un valor desconocido es igual a 5.

Las tablas de verdad de los conectores lógicos con desconocido son:

| `AND` | TRUE | FALSE | UNKNOWN |
| --- | --- | --- | --- |
| **TRUE** | TRUE | FALSE | UNKNOWN |
| **FALSE** | FALSE | FALSE | FALSE |
| **UNKNOWN** | UNKNOWN | FALSE | UNKNOWN |

| `OR` | TRUE | FALSE | UNKNOWN |
| --- | --- | --- | --- |
| **TRUE** | TRUE | TRUE | TRUE |
| **FALSE** | TRUE | FALSE | UNKNOWN |
| **UNKNOWN** | TRUE | UNKNOWN | UNKNOWN |

| `NOT` | Resultado |
| --- | --- |
| TRUE | FALSE |
| FALSE | TRUE |
| UNKNOWN | **UNKNOWN** |

Dos reglas finales completan el cuadro:

- **`WHERE` y `HAVING` solo conservan las filas cuya condición es `TRUE`**: tanto `FALSE` como `UNKNOWN` descartan la fila.
- **`CHECK` solo rechaza las filas cuya condición es `FALSE`** (ver [S4D4](S4D4_RESTRICCIONES.md)).

La clave para entender los operadores de este documento es que `NOT UNKNOWN` sigue siendo `UNKNOWN`: negar una condición desconocida **no** la convierte en verdadera.

### 2.2. `EXISTS`

`EXISTS (subconsulta)` es **verdadero** si la subconsulta devuelve **al menos una fila** y **falso** si no devuelve ninguna.

Propiedades fundamentales:

- **Nunca devuelve desconocido.** Solo importa si hay filas, no qué contienen: una fila con todas sus columnas a NULL cuenta como una fila.
- **La lista del `SELECT` de la subconsulta es irrelevante.** `EXISTS (SELECT 1 ...)`, `EXISTS (SELECT * ...)` y `EXISTS (SELECT NULL ...)` son equivalentes y producen el mismo plan. La convención `SELECT 1` deja claro que no interesan las columnas.
- **Casi siempre es correlacionado:** la subconsulta referencia la fila externa (`WHERE p.cliente_id = c.cliente_id`). Un `EXISTS` no correlacionado es verdadero o falso para todas las filas por igual.
- **Permite parar en la primera coincidencia:** no hace falta leer todas las filas de la subconsulta.

`NOT EXISTS` es su negación exacta y, como `EXISTS` nunca es desconocido, `NOT EXISTS` tampoco: es **seguro ante NULL**.

### 2.3. `IN` y `NOT IN`

`valor IN (subconsulta)` es equivalente a `valor = ANY (subconsulta)`: verdadero si el valor es **igual a alguno** de los valores devueltos.

Se evalúa como una cadena de `OR`:

```text
x IN (1, 2, NULL)   ≡   x = 1 OR x = 2 OR x = NULL
```

- Si `x = 1`: `TRUE OR ... ` → **TRUE**.
- Si `x = 5`: `FALSE OR FALSE OR UNKNOWN` → **UNKNOWN** (la fila no pasa el `WHERE`, igual que si fuera `FALSE`).
- Si `x` es NULL: todas las comparaciones son desconocidas → **UNKNOWN**.

Para `IN`, el NULL dentro de la lista no causa problemas en el `WHERE`, porque `UNKNOWN` y `FALSE` descartan la fila por igual.

`valor NOT IN (subconsulta)` es equivalente a `valor <> ALL (subconsulta)`, es decir, una cadena de `AND`:

```text
x NOT IN (1, 2, NULL)   ≡   x <> 1 AND x <> 2 AND x <> NULL
```

- Si `x = 1`: `FALSE AND ...` → **FALSE**.
- Si `x = 5`: `TRUE AND TRUE AND UNKNOWN` → **UNKNOWN**.

Para **ningún** valor de `x` el resultado es `TRUE`. Conclusión: **si la subconsulta de un `NOT IN` devuelve al menos un NULL, la condición nunca es verdadera y la consulta no devuelve ninguna fila.** Además, si el propio `x` es NULL y la subconsulta no está vacía, el resultado también es desconocido.

### 2.4. `ANY` / `SOME` y `ALL`

Generalizan `IN` y `NOT IN` a cualquier operador de comparación (`=`, `<>`, `<`, `<=`, `>`, `>=`). `SOME` es un sinónimo exacto de `ANY`.

| Expresión | Significado | Con conjunto vacío |
| --- | --- | --- |
| `x op ANY (S)` | La comparación es verdadera para **al menos un** elemento de S | **FALSE** |
| `x op ALL (S)` | La comparación es verdadera para **todos** los elementos de S | **TRUE** |

Equivalencias útiles:

| Expresión | Equivale a | Observación |
| --- | --- | --- |
| `x = ANY (S)` | `x IN (S)` | Idénticos |
| `x <> ALL (S)` | `x NOT IN (S)` | Idénticos, incluida la trampa del NULL |
| `x > ANY (S)` | `x > MIN(S)` | Salvo NULL y conjunto vacío |
| `x > ALL (S)` | `x > MAX(S)` | Salvo NULL y conjunto vacío |
| `x <> ANY (S)` | "x es distinto de **algún** elemento" | Casi siempre verdadero: **no** significa "x no está en S" |

Dos trampas frecuentes:

- **`ALL` con conjunto vacío es verdadero.** `WHERE precio > ALL (SELECT precio FROM producto WHERE categoria = 'X')` devuelve **todos** los productos si la categoría X no tiene productos. Su equivalente con `MAX` (`precio > (SELECT MAX(...))`) devuelve **ninguno**, porque el máximo de un conjunto vacío es NULL. Las dos formas "equivalentes" difieren justo en el caso límite.
- **`<> ANY` no es `NOT IN`.** `x <> ANY (1, 2)` es verdadero para cualquier `x`, porque siempre es distinto de al menos uno de los dos.

### 2.5. Operadores de conjunto

Combinan los resultados de dos consultas **compatibles**: mismo número de columnas y tipos compatibles en cada posición. Los nombres de columna del resultado son los de la **primera** consulta.

| Operador | Resultado | Duplicados |
| --- | --- | --- |
| `UNION` | Filas de cualquiera de las dos | Eliminados |
| `UNION ALL` | Filas de cualquiera de las dos | Conservados (simple concatenación) |
| `INTERSECT` | Filas presentes en ambas | Eliminados |
| `INTERSECT ALL` | Filas presentes en ambas, con multiplicidad mínima | Conservados según multiplicidad |
| `EXCEPT` (estándar) / `MINUS` (Oracle) | Filas de la primera que no están en la segunda | Eliminados |
| `EXCEPT ALL` / `MINUS ALL` | Diferencia respetando multiplicidad | Conservados según multiplicidad |

Soporte por motor:

| Operador | PostgreSQL | Oracle Database |
| --- | --- | --- |
| `UNION`, `UNION ALL`, `INTERSECT` | Sí | Sí |
| `EXCEPT` | Sí | Desde 21c (antes solo `MINUS`) |
| `MINUS` | No | Sí |
| `INTERSECT ALL`, `EXCEPT ALL` | Sí | Desde 21c (`INTERSECT ALL`, `MINUS ALL`, `EXCEPT ALL`) |

**Comparación de filas en los operadores de conjunto:** a diferencia de `=` y de `IN`, los operadores de conjunto (y también `DISTINCT` y `GROUP BY`) tratan **dos NULL como iguales**. Para ellos, la fila `(1, NULL)` es duplicada de otra `(1, NULL)`. Es la semántica de "**no distinto**" (*not distinct*), no la de igualdad.

### 2.6. Comparación segura ante NULL

Para comparar valores tratando NULL como un valor más:

| Motor | Operador | `NULL` frente a `NULL` | `NULL` frente a `1` |
| --- | --- | --- | --- |
| Estándar, PostgreSQL | `a IS NOT DISTINCT FROM b` | TRUE | FALSE |
| Estándar, PostgreSQL | `a IS DISTINCT FROM b` | FALSE | TRUE |
| Oracle 23ai | `a IS NOT DISTINCT FROM b` / `IS DISTINCT FROM` (si la versión lo admite; comprobar en la documentación de la versión concreta) | TRUE | FALSE |
| Oracle (todas las versiones) | `DECODE(a, b, 1, 0) = 1` | TRUE (DECODE trata dos NULL como iguales) | FALSE |
| Oracle / ambos | `(a = b OR (a IS NULL AND b IS NULL))` | TRUE | FALSE |

Estas formas **nunca** devuelven desconocido. Son la base para detectar cambios entre dos versiones de una fila ("¿cambió algún campo?") sin que los NULL oculten diferencias.

---

## 3. Arquitectura y componentes

### 3.1. Cómo traduce el optimizador cada operador

Ambos motores **no** ejecutan los operadores de subconsulta literalmente "por cada fila, recorrer la subconsulta". Los transforman en operaciones de join (ver [S5D1](S5D1_JOIN_AVANZADOS.md) y [S5D2](S5D2_SUBCONSULTAS.md)):

| Operador | Transformación habitual | PostgreSQL | Oracle Database |
| --- | --- | --- | --- |
| `EXISTS` | **Semi-join** | `Hash Semi Join`, `Nested Loop Semi Join`, `Merge Semi Join` | `HASH JOIN SEMI`, `NESTED LOOPS SEMI`, `MERGE JOIN SEMI` |
| `IN (subconsulta)` | **Semi-join** (o join + eliminación de duplicados en la entrada interna) | Ídem; o `Hash Join` con la subconsulta agrupada (`HashAggregate`) | Ídem; o *semi-join to inner join* con `SORT UNIQUE` / `HASH UNIQUE` |
| `NOT EXISTS` | **Anti-join** | `Hash Anti Join`, `Nested Loop Anti Join`, `Merge Anti Join` | `HASH JOIN ANTI`, `NESTED LOOPS ANTI` |
| `NOT IN (subconsulta)` | **Anti-join consciente de NULL** (si el motor lo soporta) | **No** se convierte en anti-join: `SubPlan` o `hashed SubPlan` | `HASH JOIN ANTI NA` / `ANTI SNA` (*null-aware*, desde 11g) |
| `ANY` / `ALL` con `<`, `>` | Semi/anti-join con condición de desigualdad, o agregado (`MIN`/`MAX`) | Normalmente `SubPlan` | Puede transformarse a `MIN`/`MAX` o a semi/anti-join |
| `IN (lista de valores)` | Comparación con un arreglo o expansión en `OR` | `= ANY ('{...}'::tipo[])` | `INLIST ITERATOR` o expansión `OR` |

### 3.2. Semi-join: por qué no multiplica filas

Un semi-join devuelve cada fila de la entrada externa **como máximo una vez**, independientemente de cuántas coincidencias tenga. Cada algoritmo lo implementa con un cambio mínimo:

- **Nested Loop Semi Join:** para cada fila externa, recorre la interna y **se detiene en la primera coincidencia**.
- **Hash Semi Join:** construye la tabla hash con la entrada interna y, al sondear con cada fila externa, devuelve la fila **en cuanto encuentra una coincidencia**, sin seguir buscando.
- **Variante "unique-ificada":** el optimizador elimina duplicados de la entrada interna (con un agregado o ordenación) y hace un join **normal**; esto le permite elegir libremente qué tabla va primero. En PostgreSQL aparece como `HashAggregate` o `Unique` sobre la subconsulta; en Oracle, como `SORT UNIQUE` o `HASH UNIQUE`.

### 3.3. Anti-join y anti-join consciente de NULL

Un **anti-join** devuelve las filas externas que **no** tienen ninguna coincidencia. Implementar `NOT EXISTS` como anti-join es directo, porque `NOT EXISTS` no tiene en cuenta los NULL.

`NOT IN` es más difícil, por la semántica de la sección 2.3. Un anti-join correcto para `x NOT IN (S)` debe:

1. Si `S` está **vacío**: devolver todas las filas externas (incluidas las que tienen `x` NULL).
2. Si `S` contiene **algún NULL**: no devolver **ninguna** fila.
3. Si `x` es **NULL** y `S` no está vacío: descartar esa fila.
4. En otro caso: devolver las filas cuyo `x` no esté en `S`.

- **Oracle** implementa estas reglas con el **anti-join consciente de NULL** (*null-aware anti-join*, `ANTI NA`) y su variante para el caso en que solo un lado puede tener NULL (*single null-aware*, `ANTI SNA`). Si las columnas son `NOT NULL` en ambos lados (por restricción), el optimizador usa un anti-join normal.
- **PostgreSQL** no implementa un anti-join consciente de NULL y **no transforma** `NOT IN (subconsulta)` en anti-join. Lo evalúa como:
  - **`hashed SubPlan`:** ejecuta la subconsulta una vez y guarda sus valores en una tabla hash; eficiente **si cabe en `work_mem`**.
  - **`SubPlan`** normal: si el resultado estimado no cabe en memoria, **ejecuta la subconsulta para cada fila externa**, con un costo que puede ser catastrófico en tablas grandes.

Esta asimetría es la razón principal por la que en PostgreSQL se recomienda **siempre** `NOT EXISTS` para anti-joins.

### 3.4. Listas `IN` de valores literales

Cuando `IN` recibe una lista de valores (no una subconsulta), cada motor la representa así:

#### PostgreSQL

- `col IN (1, 2, 3)` se convierte en `col = ANY ('{1,2,3}'::integer[])`: una comparación con un **arreglo** (internamente, un `ScalarArrayOpExpr`).
- Con un índice B-tree sobre `col`, se ejecuta como un recorrido de índice con la condición `Index Cond: (col = ANY (...))`. Desde la versión 17, el recorrido B-tree con `= ANY` es más eficiente: busca varios valores en una sola pasada por el índice en lugar de una búsqueda independiente por valor.
- Las listas grandes de constantes se evalúan con una **tabla hash** (desde la versión 14) en lugar de comparar con cada elemento.
- Desde la aplicación, en lugar de construir una lista con N marcadores de parámetro, puede pasarse **un único parámetro de tipo arreglo**: `WHERE col = ANY ($1)`. La sentencia es siempre la misma, sin importar cuántos valores tenga la lista.

#### Oracle Database

- Una lista `IN` puede ejecutarse con un **`INLIST ITERATOR`**: un recorrido de índice repetido para cada valor de la lista.
- Alternativamente, el optimizador puede **expandirla** en una consulta por cada valor unida con `UNION ALL` (*OR expansion*, `CONCATENATION` en el plan).
- Una lista literal admite como máximo **1 000 expresiones**; superar ese límite produce `ORA-01795: maximum number of expressions in a list is 1000`. Las alternativas son dividir la lista, cargar los valores en una tabla temporal global o una colección y hacer un join, o usar listas de tuplas (`(col, 0) IN ((1,0), (2,0), ...)`, que no tienen el mismo límite, aunque es un recurso poco legible).

En ambos motores, las listas de tamaño variable generadas por una aplicación producen **una sentencia SQL distinta por cada tamaño de lista**, lo que reduce la reutilización de planes y, en Oracle, llena la *shared pool* de cursores casi idénticos.

### 3.5. Operadores de conjunto en el plan

| Operación | PostgreSQL | Oracle Database |
| --- | --- | --- |
| `UNION ALL` | `Append` (concatena las salidas de cada rama) | `UNION-ALL` |
| `UNION` | `Append` + `HashAggregate` (o `Sort` + `Unique`) | `UNION-ALL` + `SORT UNIQUE` o `HASH UNIQUE` (o `SORT UNIQUE` sobre `UNION`) |
| `INTERSECT` | `HashSetOp Intersect` o `SetOp Intersect` sobre entrada ordenada | `INTERSECTION` sobre entradas ordenadas, o transformación a semi-join |
| `EXCEPT` / `MINUS` | `HashSetOp Except` o `SetOp Except` | `MINUS` sobre entradas ordenadas, o transformación a anti-join |

Oracle puede transformar `INTERSECT` en un semi-join y `MINUS` en un anti-join (*set to join conversion*, controlada por el parámetro oculto correspondiente y por hints), lo que permite usar índices. PostgreSQL ejecuta los operadores de conjunto como operaciones independientes y no los reescribe como joins; las mejoras de planificación de estas operaciones varían entre versiones, por lo que conviene revisar las notas de la versión en uso.

---

## 4. Funcionamiento interno

### 4.1. Evaluación de `EXISTS` paso a paso

```sql
SELECT c.cliente_id, c.nombre
FROM   cliente c
WHERE  EXISTS (SELECT 1
               FROM   pedido p
               WHERE  p.cliente_id = c.cliente_id
               AND    p.estado = 'PAGADO');
```

El optimizador considera, por costo, al menos estas estrategias:

**A. Nested Loop Semi Join (pocos clientes, índice en `pedido`):**

1. Leer un cliente.
2. Buscar en el índice `pedido (cliente_id)` la primera fila con ese cliente y estado `PAGADO`.
3. Si la encuentra, devolver el cliente y **pasar al siguiente** sin leer más pedidos.

**B. Hash Semi Join (muchos clientes y pedidos):**

1. Leer los pedidos pagados y construir una tabla hash por `cliente_id` (o, al revés, construirla con los clientes).
2. Recorrer la otra entrada y devolver cada cliente que tenga **alguna** entrada en la tabla hash.

**C. Unicidad + join normal:**

1. Obtener los `cliente_id` distintos de los pedidos pagados (`HashAggregate`).
2. Hacer un join normal con `cliente`, que ahora no puede multiplicar filas.

La consulta escrita es la misma; el motor elige la estrategia según las estadísticas. Por eso `EXISTS` e `IN (subconsulta)` suelen producir **el mismo plan**: ambos son semi-joins para el optimizador.

### 4.2. `IN` frente a `EXISTS`: ¿cuál es más rápido?

Una recomendación clásica dice que "`EXISTS` es más rápido que `IN`" (o al revés). En los optimizadores modernos de **ambos** motores, `IN (subconsulta)` y `EXISTS` correlacionado se transforman en **semi-joins equivalentes** y su rendimiento es el mismo. La regla antigua venía de versiones que no realizaban esta transformación.

Diferencias reales que sí importan:

- **Semántica con varias columnas:** `EXISTS` permite condiciones arbitrarias (desigualdades, varias columnas, expresiones); `IN` compara valores o tuplas por igualdad.
- **Legibilidad:** `IN` es más directo para "pertenece a la lista"; `EXISTS` para "existe una fila relacionada que cumple...".
- **Negación:** aquí la diferencia es enorme. `NOT EXISTS` y `NOT IN` **no** son equivalentes en presencia de NULL, y en PostgreSQL tampoco en rendimiento.

### 4.3. Las cuatro formas de un anti-join

"Clientes que no tienen pedidos":

```sql
-- 1. NOT EXISTS
SELECT c.* FROM cliente c
WHERE  NOT EXISTS (SELECT 1 FROM pedido p WHERE p.cliente_id = c.cliente_id);

-- 2. LEFT JOIN + IS NULL
SELECT c.* FROM cliente c
LEFT JOIN pedido p ON p.cliente_id = c.cliente_id
WHERE  p.pedido_id IS NULL;            -- columna NOT NULL de pedido (p. ej. su clave primaria)

-- 3. NOT IN
SELECT c.* FROM cliente c
WHERE  c.cliente_id NOT IN (SELECT p.cliente_id FROM pedido p);

-- 4. EXCEPT / MINUS (solo para comparar las claves)
SELECT cliente_id FROM cliente
EXCEPT                                  -- MINUS en Oracle anterior a 21c
SELECT cliente_id FROM pedido;
```

| Forma | Resultado si `pedido.cliente_id` tiene NULL | PostgreSQL | Oracle Database | Observaciones |
| --- | --- | --- | --- | --- |
| `NOT EXISTS` | Correcto | Anti-join | Anti-join | **Recomendada** en ambos motores |
| `LEFT JOIN ... IS NULL` | Correcto | Anti-join (lo reconoce) | Anti-join (lo reconoce) | Comprobar `IS NULL` sobre una columna **NOT NULL** de la tabla derecha; si no, se confunden las filas sin correspondencia con filas cuya columna es NULL |
| `NOT IN` | **Vacío** | `SubPlan` / `hashed SubPlan`; muy lento si no cabe en memoria | Anti-join consciente de NULL | Solo seguro si ambas columnas son `NOT NULL` |
| `EXCEPT` / `MINUS` | Correcto para las claves; trata NULL como igual a NULL | `HashSetOp Except` | `MINUS` o anti-join | Solo devuelve las columnas comparadas; elimina duplicados |

### 4.4. Evaluación de `ALL` y `ANY` con desigualdad

```sql
-- Productos más caros que todos los de la categoría 'Accesorios'
SELECT nombre, precio
FROM   producto
WHERE  precio > ALL (SELECT precio FROM producto WHERE categoria = 'Accesorios');
```

Estrategias posibles:

- **Conversión a agregado:** si la subconsulta no puede devolver NULL y no está vacía, `> ALL` equivale a `> MAX(...)`: se calcula el máximo una vez y se compara. Oracle aplica esta transformación cuando puede garantizar la equivalencia; en otro caso, puede usar un anti-join con la condición negada (`precio <= precio_accesorio`).
- **Evaluación como subplan:** PostgreSQL normalmente evalúa la subconsulta una vez (si no es correlacionada) y compara cada fila con el conjunto de valores, siguiendo la semántica de tres valores.

Las diferencias semánticas con el conjunto vacío y con NULL (sección 2.4) hacen que reescribir a mano `> ALL` como `> (SELECT MAX(...))` **no sea siempre equivalente**. Si se reescribe, hay que decidir explícitamente qué hacer en esos casos.

### 4.5. Eliminación de duplicados en `UNION`, `INTERSECT` y `EXCEPT`

Las variantes sin `ALL` deben eliminar duplicados, lo que requiere comparar filas completas:

1. **Por hash:** se construye una tabla hash con las filas (todas las columnas como clave); cada fila nueva se busca en ella. Necesita memoria de trabajo (`work_mem` en PostgreSQL; PGA en Oracle) y puede desbordarse al espacio temporal.
2. **Por ordenación:** se ordenan las filas por todas las columnas y se descartan las consecutivas iguales. También usa memoria de trabajo y espacio temporal si no cabe.

Para `INTERSECT` y `EXCEPT`, la operación lleva además un **contador por fila** que indica de qué rama viene, para saber si una fila aparece en ambas (intersección) o solo en la primera (diferencia).

El costo de `UNION` frente a `UNION ALL` puede ser considerable: con dos ramas de 10 millones de filas cada una, `UNION ALL` es una simple concatenación, mientras que `UNION` debe ordenar o agrupar 20 millones de filas. **Si se sabe que no puede haber duplicados** (por ejemplo, las ramas filtran por valores excluyentes) o no importan, `UNION ALL` es la elección correcta.

### 4.6. Precedencia y orden en los operadores de conjunto

- **Estándar SQL y PostgreSQL:** `INTERSECT` tiene **mayor precedencia** que `UNION` y `EXCEPT`. `A UNION B INTERSECT C` se evalúa como `A UNION (B INTERSECT C)`.
- **Oracle Database:** todos los operadores de conjunto tienen **la misma precedencia** y se evalúan **de izquierda a derecha**: `A UNION B INTERSECT C` se evalúa como `(A UNION B) INTERSECT C`. La documentación indica que esto podría cambiar para seguir el estándar.

La misma consulta puede dar **resultados distintos** en cada motor. La práctica profesional es usar **paréntesis** siempre que se combinen operadores de conjunto distintos.

Otras reglas comunes:

- `ORDER BY` solo puede aparecer **una vez, al final**, y se aplica al resultado completo. Para ordenar dentro de una rama (por ejemplo, con un límite), la rama debe ir entre paréntesis (PostgreSQL) o en una vista en línea (Oracle).
- En el `ORDER BY` final se pueden usar los **nombres de columna de la primera consulta** o la **posición** (`ORDER BY 2`).
- Los **tipos** de cada columna deben ser compatibles; el tipo del resultado se determina con las reglas de conversión de cada motor. En Oracle, mezclar `CHAR` y `VARCHAR2`, o `NUMBER` y `BINARY_DOUBLE`, produce un tipo resultado según la precedencia de tipos; en PostgreSQL, tipos incompatibles producen un error (`UNION types text and integer cannot be matched`).

---

## 5. Conceptos técnicos importantes

### 5.1. Cuándo `NOT IN` es seguro

`NOT IN` con subconsulta solo es semánticamente seguro si:

- La columna devuelta por la subconsulta es **`NOT NULL`** (por restricción, no solo "en la práctica"), o la subconsulta filtra explícitamente `WHERE col IS NOT NULL`, **y**
- La expresión de la izquierda no puede ser NULL, o se acepta que esas filas queden fuera.

Aun así, en PostgreSQL el problema de rendimiento persiste. Con listas de **constantes** (`NOT IN (1, 2, 3)`) no hay problema de rendimiento, pero sigue aplicándose la regla: un `NULL` literal en la lista anula el resultado.

### 5.2. `EXISTS` y la cláusula `LIMIT`

Como `EXISTS` se detiene en la primera fila, añadir `LIMIT 1` o `FETCH FIRST 1 ROW ONLY` dentro de la subconsulta **no aporta nada** y, en PostgreSQL, puede **perjudicar**: un `LIMIT` dentro de la subconsulta impide su conversión a semi-join (ver [S5D2](S5D2_SUBCONSULTAS.md), sección 3.3) y obliga a evaluarla como `SubPlan` fila a fila. Lo mismo ocurre con agregados innecesarios (`EXISTS (SELECT COUNT(*) ...)` es **siempre** verdadero, porque `COUNT(*)` siempre devuelve una fila).

### 5.3. `COUNT(*) > 0` frente a `EXISTS`

```sql
-- Menos eficiente: cuenta todas las filas para luego comparar con 0
WHERE (SELECT COUNT(*) FROM pedido p WHERE p.cliente_id = c.cliente_id) > 0

-- Correcto: se detiene en la primera
WHERE EXISTS (SELECT 1 FROM pedido p WHERE p.cliente_id = c.cliente_id)
```

El mismo principio se aplica en el código de aplicación y en PL/SQL o PL/pgSQL: para saber si algo existe, no hay que contarlo.

### 5.4. Índices que apoyan a `EXISTS` y `NOT EXISTS`

- Para un **nested loop semi/anti-join**, la columna de correlación de la tabla interna debe estar **indexada** (normalmente, la clave foránea: `pedido (cliente_id)`). Si la subconsulta tiene filtros adicionales, un índice compuesto (`pedido (cliente_id, estado)`) permite resolver la existencia **solo con el índice**, sin leer la tabla.
- Para un **hash semi/anti-join**, los índices no son necesarios; importa la memoria de trabajo.
- El optimizador elige entre ambos según cuántas filas externas haya: pocas filas externas favorecen el nested loop con índice; muchas, el hash.

### 5.5. Valores NULL en la parte izquierda

La trampa de NULL no está solo en la subconsulta. Con `x IN (S)` o `x NOT IN (S)`, si `x` es NULL:

- `NULL IN (S)` es desconocido (salvo `S` vacío, que da falso).
- `NULL NOT IN (S)` es desconocido (salvo `S` vacío, que da verdadero).

En `EXISTS`, en cambio, la condición de correlación `p.cliente_id = c.cliente_id` con `c.cliente_id` NULL nunca encuentra filas: `EXISTS` da **falso** y `NOT EXISTS` da **verdadero**. Así, para una fila externa con NULL, `NOT EXISTS` la **incluye** y `NOT IN` la **excluye**. Es otra razón por la que las dos formas no son intercambiables.

### 5.6. Operadores de conjunto frente a joins

| Necesidad | Operador de conjunto | Alternativa con join/subconsulta |
| --- | --- | --- |
| Combinar filas de dos orígenes con la misma estructura | `UNION ALL` | No hay alternativa natural |
| Filas comunes a dos conjuntos completos | `INTERSECT` | `EXISTS` con todas las columnas (cuidado con NULL) |
| Filas de A que no están en B | `EXCEPT` / `MINUS` | `NOT EXISTS` con todas las columnas |
| Comparar dos tablas completas | `(A EXCEPT B) UNION ALL (B EXCEPT A)` | `FULL OUTER JOIN` (ver [S5D1](S5D1_JOIN_AVANZADOS.md), sección 6.5) |

Ventajas de los operadores de conjunto: comparan **todas las columnas** de forma concisa y tratan NULL como igual a NULL (lo que suele ser lo deseado al comparar datos). Desventajas: eliminan duplicados (salvo `ALL`), solo devuelven las columnas comparadas, y en PostgreSQL no aprovechan índices como un anti-join.

### 5.7. Parámetros de tipo arreglo y `ANY` en PostgreSQL

En PostgreSQL, `ANY` y `ALL` aceptan, además de subconsultas, **arreglos**:

```sql
WHERE cliente_id = ANY ($1)          -- $1: bigint[]
WHERE estado <> ALL (ARRAY['ANULADO','RECHAZADO'])
```

Es la forma recomendada de pasar listas de longitud variable desde una aplicación: una sola sentencia preparada, un solo plan en caché y sin límite práctico de elementos. En Oracle, el equivalente es pasar una **colección** (por ejemplo, de un tipo `TABLE OF NUMBER`) y usar `WHERE cliente_id IN (SELECT column_value FROM TABLE(:lista))`, o funciones del controlador para *array binding*.

---

## 6. Ejemplos ilustrativos

### 6.1. La trampa de `NOT IN` con NULL

```sql
-- Datos: departamento tiene ids 10, 20, 30.
-- empleado.departamento_id tiene los valores 10, 10, 20 y un empleado con NULL.

-- Pregunta: departamentos sin empleados (se espera el 30)
SELECT d.departamento_id
FROM   departamento d
WHERE  d.departamento_id NOT IN (SELECT e.departamento_id FROM empleado e);
-- Resultado: ninguna fila

SELECT d.departamento_id
FROM   departamento d
WHERE  NOT EXISTS (SELECT 1 FROM empleado e
                   WHERE  e.departamento_id = d.departamento_id);
-- Resultado: 30
```

Para el departamento 30, `NOT IN` evalúa `30 <> 10 AND 30 <> 10 AND 30 <> 20 AND 30 <> NULL` = `TRUE AND TRUE AND TRUE AND UNKNOWN` = `UNKNOWN`. El empleado sin departamento hace desaparecer el resultado. `NOT EXISTS` no tiene este problema.

### 6.2. Plan de `NOT IN` frente a `NOT EXISTS` en PostgreSQL

```text
-- NOT IN con subconsulta grande
Seq Scan on cliente c  (actual rows=1520 loops=1)
  Filter: (NOT (hashed SubPlan 1))
  SubPlan 1
    ->  Seq Scan on pedido p  (actual rows=1000000 loops=1)

-- Si la subconsulta no cabe en work_mem:
Seq Scan on cliente c
  Filter: (NOT (SubPlan 1))
  SubPlan 1
    ->  Materialize
          ->  Seq Scan on pedido p      -- recorrido repetido para cada cliente

-- NOT EXISTS
Hash Anti Join  (actual rows=1520 loops=1)
  Hash Cond: (c.cliente_id = p.cliente_id)
  ->  Seq Scan on cliente c
  ->  Hash
        ->  Seq Scan on pedido p
```

Planes ilustrativos. La forma `NOT EXISTS` se ejecuta como `Hash Anti Join`, que puede desbordarse a disco por lotes de forma controlada; la forma `NOT IN` depende de que la tabla hash del `hashed SubPlan` quepa en memoria, y si no cabe pasa a un `SubPlan` que se reevalúa por fila.

### 6.3. Anti-join consciente de NULL en Oracle

```text
---------------------------------------------------
| Id  | Operation             | Name     | Rows  |
---------------------------------------------------
|   0 | SELECT STATEMENT      |          |       |
|*  1 |  HASH JOIN ANTI NA    |          |  1520 |
|   2 |   TABLE ACCESS FULL   | CLIENTE  | 50000 |
|   3 |   TABLE ACCESS FULL   | PEDIDO   |  1M   |
---------------------------------------------------
Predicate Information:
   1 - access("C"."CLIENTE_ID"="P"."CLIENTE_ID")
```

Plan ilustrativo de `NOT IN` en Oracle. `ANTI NA` indica que el anti-join aplica las reglas de NULL de `NOT IN`: si encuentra algún NULL en `PEDIDO.CLIENTE_ID`, devuelve cero filas. Con `PEDIDO.CLIENTE_ID` declarada `NOT NULL` y `CLIENTE.CLIENTE_ID` como clave primaria, aparecería un `HASH JOIN ANTI` normal. En ambos casos el rendimiento es bueno; lo que cambia es el resultado si hay NULL.

### 6.4. `ALL` con conjunto vacío

```sql
-- Categoría 'Drones' sin productos todavía
SELECT nombre FROM producto
WHERE  precio > ALL (SELECT precio FROM producto WHERE categoria = 'Drones');
-- Devuelve TODOS los productos: "mayor que todos los elementos de un conjunto vacío" es verdadero

SELECT nombre FROM producto
WHERE  precio > (SELECT MAX(precio) FROM producto WHERE categoria = 'Drones');
-- No devuelve ninguno: MAX de un conjunto vacío es NULL y la comparación es desconocida
```

Dos consultas que suelen presentarse como equivalentes producen resultados opuestos en el caso límite. La correcta depende de la regla de negocio.

### 6.5. `UNION` frente a `UNION ALL`

```sql
-- Movimientos de dos tablas históricas que no se solapan por fecha
SELECT fecha, cuenta_id, monto FROM movimiento_2025
UNION ALL
SELECT fecha, cuenta_id, monto FROM movimiento_2026;
```

Con `UNION`, el motor eliminaría duplicados sobre todas las filas, y además **eliminaría movimientos legítimos** idénticos (misma fecha, cuenta y monto) dentro de una misma tabla. `UNION ALL` es más rápido y, en este caso, **más correcto**.

### 6.6. Precedencia de operadores de conjunto

```sql
SELECT id FROM a
UNION
SELECT id FROM b
INTERSECT
SELECT id FROM c;
-- PostgreSQL (estándar): a UNION (b INTERSECT c)
-- Oracle:                (a UNION b) INTERSECT c

-- Forma portable y explícita
(SELECT id FROM a
 UNION
 SELECT id FROM b)
INTERSECT
SELECT id FROM c;
```

### 6.7. Comparar dos tablas completas

```sql
-- Filas que difieren entre producción y la copia de pruebas (mismas columnas)
(SELECT * FROM tarifa_prod
 EXCEPT                       -- MINUS en Oracle anterior a 21c
 SELECT * FROM tarifa_test)
UNION ALL
(SELECT * FROM tarifa_test
 EXCEPT
 SELECT * FROM tarifa_prod);
```

Devuelve las filas que están en un lado y no en el otro, comparando todas las columnas y tratando NULL como igual a NULL. Es una técnica habitual del DBA para verificar copias, migraciones y sincronizaciones en tablas pequeñas y medianas.

### 6.8. Detectar cambios con comparación segura ante NULL

```sql
-- PostgreSQL: clientes cuyos datos cambiaron respecto a la carga anterior
SELECT n.cliente_id
FROM   cliente_nuevo n
JOIN   cliente_anterior a ON a.cliente_id = n.cliente_id
WHERE  n.correo   IS DISTINCT FROM a.correo
   OR  n.telefono IS DISTINCT FROM a.telefono;
```

```sql
-- Oracle: forma compatible con todas las versiones
SELECT n.cliente_id
FROM   cliente_nuevo n
JOIN   cliente_anterior a ON a.cliente_id = n.cliente_id
WHERE  DECODE(n.correo,   a.correo,   0, 1) = 1
   OR  DECODE(n.telefono, a.telefono, 0, 1) = 1;
```

Con `n.correo <> a.correo`, un cambio de NULL a un valor (o al revés) daría desconocido y **no se detectaría**.

### 6.9. Lista de valores como parámetro único

```sql
-- PostgreSQL: un único parámetro de tipo arreglo, cualquier cantidad de valores
PREPARE buscar_pedidos(bigint[]) AS
SELECT * FROM pedido WHERE pedido_id = ANY ($1);

EXECUTE buscar_pedidos('{1001,1002,1003}');
```

```sql
-- Oracle: colección SQL como origen de la lista
CREATE TYPE t_lista_numeros AS TABLE OF NUMBER;

SELECT * FROM pedido
WHERE  pedido_id IN (SELECT column_value FROM TABLE(:lista));   -- :lista de tipo t_lista_numeros
```

Ambas formas evitan construir sentencias distintas para cada tamaño de lista y, en Oracle, el límite de 1 000 expresiones.

---

## 7. Enfoque profesional DBA

- **Estandarizar `NOT EXISTS`** para anti-joins en las guías de desarrollo de la organización, y revisar los `NOT IN` con subconsulta en el código existente: son un riesgo de resultado (NULL) en ambos motores y de rendimiento en PostgreSQL.
- **Declarar `NOT NULL`** en las columnas que nunca deben ser NULL, en particular las claves foráneas obligatorias: además de la integridad, permite al optimizador de Oracle usar anti-joins normales y elimina la trampa de `NOT IN`.
- **Indexar las columnas de correlación** de los `EXISTS` y `NOT EXISTS` frecuentes, considerando índices compuestos que incluyan las columnas de filtro de la subconsulta.
- **Revisar `UNION` frente a `UNION ALL`** en las consultas costosas: un `SORT UNIQUE` o `HashAggregate` sobre millones de filas que no son duplicadas es trabajo desperdiciado (y a veces un error funcional).
- **Exigir paréntesis** al combinar operadores de conjunto distintos, sobre todo en código que debe ejecutarse en ambos motores o que se migrará.
- **Vigilar las listas `IN` generadas dinámicamente:** en Oracle, el límite de 1 000 expresiones y la proliferación de cursores en la *shared pool* (`V$SQL` con muchas versiones de la misma sentencia); en PostgreSQL, el costo de planificar sentencias con miles de constantes. Proponer arreglos (PostgreSQL), colecciones o tablas temporales (Oracle).
- **Reconocer en los planes** los semi-joins, anti-joins, `hashed SubPlan`, `ANTI NA`/`ANTI SNA`, `INLIST ITERATOR` y las operaciones de conjunto, y relacionarlos con la forma en que se escribió la consulta.
- **Usar operadores de conjunto y comparaciones seguras ante NULL** en las tareas propias del DBA: verificación de migraciones, comparación de entornos, conciliación de réplicas y detección de cambios en cargas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `NOT IN` con subconsulta que puede devolver NULL | Resultado vacío sin error | `NOT EXISTS` o filtrar `IS NOT NULL` en la subconsulta |
| `NOT IN` con subconsulta grande en PostgreSQL | `SubPlan` por fila si no cabe en `work_mem` | `NOT EXISTS` |
| `NOT IN` frente a `NOT EXISTS` con NULL en la parte izquierda | Resultados distintos para esas filas | Decidir la semántica deseada explícitamente |
| `LEFT JOIN ... IS NULL` sobre una columna nullable | Filas con NULL legítimo confundidas con "sin correspondencia" | Comprobar `IS NULL` sobre una columna `NOT NULL` (la clave primaria) |
| `ALL` con conjunto vacío | Verdadero para todas las filas | Tratar el caso vacío de forma explícita |
| Reescritura de `> ALL` como `> MAX` | Comportamiento distinto con vacío y NULL | Verificar equivalencia antes de reescribir |
| `<> ANY` usado como "no está en" | Casi siempre verdadero | `NOT IN` / `<> ALL` / `NOT EXISTS` |
| `LIMIT` o `COUNT(*)` dentro de `EXISTS` | Impide el semi-join (PostgreSQL); `EXISTS (SELECT COUNT(*))` siempre verdadero | `EXISTS (SELECT 1 ...)` sin límite ni agregado |
| `COUNT(*) > 0` para comprobar existencia | Cuenta todas las filas innecesariamente | `EXISTS` |
| `UNION` donde no hay duplicados posibles | Ordenación o hash innecesario | `UNION ALL` |
| `UNION` que elimina filas legítimamente repetidas | Pérdida de datos en el resultado | `UNION ALL` |
| Combinar `UNION`, `INTERSECT` y `EXCEPT` sin paréntesis | Resultados distintos en Oracle y PostgreSQL | Paréntesis explícitos |
| `MINUS` en código portable | No existe en PostgreSQL | `EXCEPT` (Oracle 21c+ también lo admite) |
| Lista `IN` de más de 1 000 valores (Oracle) | `ORA-01795` | Colección, tabla temporal o división de la lista |
| Listas `IN` de longitud variable | Muchas sentencias distintas, poca reutilización de planes | Parámetro de tipo arreglo o colección |
| Comparación de cambios con `<>` | Los cambios desde o hacia NULL no se detectan | `IS DISTINCT FROM` o `DECODE` |
| Operadores de conjunto con tipos distintos | Errores (PostgreSQL) o conversiones implícitas (Oracle) | Tipos idénticos o conversiones explícitas |

---

## 9. Resumen conceptual

- SQL usa una **lógica de tres valores** (verdadero, falso, desconocido); `WHERE` solo conserva las filas con condición **verdadera**, y `NOT` de desconocido sigue siendo desconocido.
- **`EXISTS`** es verdadero si la subconsulta devuelve al menos una fila; **nunca** es desconocido, ignora la lista del `SELECT` y se detiene en la primera coincidencia. `NOT EXISTS` es seguro ante NULL.
- **`IN`** equivale a `= ANY`; **`NOT IN`** equivale a `<> ALL`. Si la subconsulta de un `NOT IN` contiene **un solo NULL**, la consulta no devuelve filas.
- **`ANY`** con conjunto vacío es falso; **`ALL`** con conjunto vacío es **verdadero**. `<> ANY` no significa "no está en".
- Los optimizadores convierten `EXISTS` e `IN` en **semi-joins** y `NOT EXISTS` en **anti-joins**; por eso `IN` y `EXISTS` rinden igual en los motores modernos.
- **Oracle** ejecuta `NOT IN` con un **anti-join consciente de NULL** (`ANTI NA`); **PostgreSQL** no lo convierte en anti-join y lo evalúa como `hashed SubPlan` o `SubPlan`, con riesgo de lentitud extrema. **`NOT EXISTS`** es la forma recomendada en ambos.
- Las listas `IN` de valores se convierten en `= ANY (arreglo)` en PostgreSQL y en `INLIST ITERATOR` u *OR expansion* en Oracle, donde el máximo es de **1 000 expresiones**.
- **`UNION ALL`** concatena; **`UNION`**, **`INTERSECT`** y **`EXCEPT`/`MINUS`** eliminan duplicados con hash u ordenación, y tratan **NULL como igual a NULL**.
- En **Oracle** todos los operadores de conjunto tienen la **misma precedencia** (izquierda a derecha); en el estándar y PostgreSQL, `INTERSECT` precede. Usar paréntesis.
- `IS [NOT] DISTINCT FROM` (o `DECODE` en Oracle) permite comparar tratando NULL como un valor, imprescindible para detectar cambios.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Subquery Expressions (`EXISTS`, `IN`, `NOT IN`, `ANY`/`SOME`, `ALL`)](https://www.postgresql.org/docs/current/functions-subquery.html)
- [PostgreSQL — Row and Array Comparisons](https://www.postgresql.org/docs/current/functions-comparisons.html)
- [PostgreSQL — Comparison Functions and Operators (`IS DISTINCT FROM`)](https://www.postgresql.org/docs/current/functions-comparison.html)
- [PostgreSQL — Logical Operators (lógica de tres valores)](https://www.postgresql.org/docs/current/functions-logical.html)
- [PostgreSQL — Combining Queries (`UNION`, `INTERSECT`, `EXCEPT`)](https://www.postgresql.org/docs/current/queries-union.html)
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — Resource Consumption (`work_mem`, `hash_mem_multiplier`)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL 17 — Release Notes (búsquedas B-tree con `= ANY`)](https://www.postgresql.org/docs/17/release-17.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Comparison Conditions (`ANY`, `SOME`, `ALL`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Comparison-Conditions.html)
- [Oracle Database 19c — SQL Language Reference: IN Condition](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/IN-Condition.html)
- [Oracle Database 19c — SQL Language Reference: EXISTS Condition](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/EXISTS-Condition.html)
- [Oracle Database 19c — SQL Language Reference: Logical Conditions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Logical-Conditions.html)
- [Oracle Database 19c — SQL Language Reference: The UNION [ALL], INTERSECT, MINUS Operators](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html)
- [Oracle Database 21c — SQL Language Reference: Set Operators (`EXCEPT`, `ALL`)](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/The-UNION-ALL-INTERSECT-MINUS-Operators.html)
- [Oracle Database 19c — SQL Language Reference: DECODE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/DECODE.html)
- [Oracle Database 19c — SQL Tuning Guide: Joins (semijoins, antijoins, null-aware antijoins)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/joins.html)
- [Oracle Database 19c — SQL Tuning Guide: Query Transformations](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html)
- [Oracle Database 19c — Error Messages: ORA-01795](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/ORA-01500.html)

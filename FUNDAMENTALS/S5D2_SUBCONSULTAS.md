# Subconsultas

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian las subconsultas como construcción del lenguaje (dónde pueden aparecer, qué forma tiene su resultado, cuándo están correlacionadas) y, sobre todo, **cómo las evalúa internamente cada motor**: ejecución única o por fila, conversión en joins, fusión de vistas, caché de resultados, y los efectos de cada estrategia en el rendimiento. También se tratan las subconsultas dentro de sentencias DML. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Los joins, sus algoritmos y las transformaciones del optimizador se vieron en [S5D1](S5D1_JOIN_AVANZADOS.md); los operadores `EXISTS`, `IN`, `ANY`, `ALL` y la trampa de `NOT IN` con NULL se desarrollan en [S5D3](S5D3_EXISTS_OPERADORES.md); las expresiones de tabla comunes (`WITH`) en [S5D4](S5D4_CTE.md); las funciones de ventana en la Semana 6.

---

## 1. Introducción

Una **subconsulta** (*subquery*) es una sentencia `SELECT` escrita **dentro** de otra sentencia SQL. La sentencia que la contiene se llama **consulta externa** o **consulta principal**; la subconsulta también se denomina **consulta interna** o **consulta anidada**.

Las subconsultas permiten expresar preguntas que dependen del resultado de otra pregunta:

- "Los productos cuyo precio es mayor que el **precio promedio**" (primero hay que calcular el promedio).
- "Los clientes que **han hecho al menos un pedido** este año."
- "Para cada pedido, el **nombre del vendedor** que lo registró."
- "Las ventas totales **por región**, tomando como base un resultado ya agregado por tienda."

SQL es un lenguaje **composicional**: el resultado de una consulta es una tabla (una relación), y una tabla puede usarse donde se espera una tabla o, si tiene una sola fila y columna, donde se espera un valor. Las subconsultas son la aplicación directa de ese principio.

Para un DBA, las subconsultas importan porque:

- Una misma pregunta puede escribirse con subconsultas, con joins o con CTE, y **el rendimiento puede variar en órdenes de magnitud** según cómo el optimizador la transforme.
- Una subconsulta **correlacionada** que el optimizador no logra transformar se ejecuta **una vez por cada fila** de la consulta externa: es una causa clásica de consultas que funcionan bien en desarrollo y colapsan en producción.
- Las subconsultas en sentencias `UPDATE` y `DELETE` tienen errores semánticos típicos que **modifican filas que no debían modificarse** (por ejemplo, poner a NULL una columna en toda la tabla).
- Reconocer en un plan de ejecución si una subconsulta se ejecutó una vez, se convirtió en join o se ejecutó fila a fila es parte del diagnóstico diario de rendimiento.

---

## 2. Fundamentos y conceptos

### 2.1. Clasificación por la forma del resultado

| Tipo | Resultado | Dónde puede usarse | Ejemplo |
| --- | --- | --- | --- |
| **Escalar** | Una fila, una columna (un valor) | Donde se espera un valor: lista del `SELECT`, `WHERE`, `SET`, `VALUES`, `ORDER BY` | `(SELECT AVG(precio) FROM producto)` |
| **De fila** | Una fila, varias columnas | Comparaciones de varias columnas | `(SELECT ciudad, pais FROM sede WHERE sede_id = 1)` |
| **De columna** (lista) | Varias filas, una columna | Con `IN`, `ANY`, `ALL` | `(SELECT cliente_id FROM pedido WHERE estado = 'PAGADO')` |
| **De tabla** | Varias filas, varias columnas | En el `FROM`, como una tabla | `(SELECT region, SUM(total) ... GROUP BY region)` |

Una subconsulta usada como escalar **debe** devolver como máximo una fila:

- Si devuelve **cero filas**, su valor es **NULL**.
- Si devuelve **más de una fila**, la sentencia falla en tiempo de ejecución: `more than one row returned by a subquery used as an expression` en PostgreSQL, `ORA-01427: single-row subquery returns more than one row` en Oracle.

Este error aparece **solo cuando los datos lo provocan**: una consulta puede funcionar durante meses y fallar el día en que aparece un dato duplicado. La forma robusta es garantizar la unicidad con la condición (por ejemplo, por clave primaria) o con una restricción, no confiar en que "normalmente hay una sola fila".

### 2.2. Clasificación por la ubicación

| Ubicación | Nombre habitual | Función |
| --- | --- | --- |
| Lista del `SELECT` | **Subconsulta escalar** en la proyección | Calcula un valor por cada fila del resultado |
| `FROM` | **Tabla derivada** (estándar SQL, PostgreSQL) o **vista en línea** (*inline view*, terminología de Oracle) | Actúa como una tabla temporal con nombre |
| `WHERE` | Subconsulta de **filtro** | Compara con un valor, una lista o comprueba existencia |
| `HAVING` | Subconsulta de filtro sobre grupos | Compara agregados con otro valor calculado |
| `ORDER BY` | Subconsulta de ordenación | Ordena por un valor calculado (poco frecuente) |
| Sentencias DML | Origen o filtro de `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Ver sección 5.4 |
| DDL | `CREATE TABLE ... AS SELECT`, `CREATE VIEW ... AS SELECT` | Crear objetos a partir de una consulta |

### 2.3. Subconsultas correlacionadas y no correlacionadas

Esta es la distinción más importante desde el punto de vista del rendimiento.

- **No correlacionada** (*uncorrelated*, independiente): la subconsulta **no referencia** columnas de la consulta externa. Su resultado es el mismo para todas las filas externas, por lo que basta con **calcularla una vez**.

```sql
SELECT nombre, precio
FROM   producto
WHERE  precio > (SELECT AVG(precio) FROM producto);   -- se calcula una vez
```

- **Correlacionada** (*correlated*): la subconsulta **referencia** columnas de la consulta externa. Su resultado depende de cada fila externa, por lo que, conceptualmente, **se evalúa una vez por fila**.

```sql
SELECT p.nombre, p.precio, p.categoria
FROM   producto p
WHERE  p.precio > (SELECT AVG(p2.precio)
                   FROM   producto p2
                   WHERE  p2.categoria = p.categoria);   -- depende de p.categoria
```

La referencia a `p.categoria` desde dentro de la subconsulta se llama **referencia externa** (*outer reference*) o **parámetro de correlación**.

"Conceptualmente una vez por fila" no significa que el motor la ejecute así: el optimizador puede **transformar** una subconsulta correlacionada en un join o en una agregación previa (sección 4), y ahí está la diferencia entre una consulta de un segundo y una de una hora.

### 2.4. Alcance de los nombres

Dentro de una subconsulta son visibles:

- Las tablas de su propio `FROM`.
- Las tablas de **todas** las consultas que la contienen (hacia afuera).

Al resolver un nombre de columna **sin calificar**, el motor lo busca primero en el nivel más interno y, si no lo encuentra, en los niveles externos. Esto produce un error silencioso clásico:

```sql
-- La tabla "pedido" NO tiene columna "producto_id"; la tabla "producto" sí
SELECT * FROM producto
WHERE  producto_id IN (SELECT producto_id FROM pedido);
```

Esta consulta **no falla**: como `pedido` no tiene `producto_id`, el nombre se resuelve hacia afuera, a `producto.producto_id`. La subconsulta se convierte en `SELECT producto.producto_id FROM pedido`, que devuelve el mismo valor por cada fila de `pedido`, y la condición es verdadera para **todos** los productos (si `pedido` tiene filas). En un `DELETE ... WHERE ... IN (subconsulta)` con este error se borra la tabla completa.

**Regla profesional:** calificar **siempre** las columnas con el alias de su tabla dentro de las subconsultas. Así, un error de nombre produce un error de compilación en lugar de un resultado equivocado.

### 2.5. Subconsultas frente a joins: equivalencias

Muchas preguntas pueden escribirse de varias formas:

| Pregunta | Con subconsulta | Con join |
| --- | --- | --- |
| Pedidos con el nombre del cliente | Subconsulta escalar en el `SELECT` | `JOIN cliente` |
| Clientes con al menos un pedido | `WHERE cliente_id IN (SELECT ...)` o `EXISTS` | `JOIN` + `DISTINCT` (peor: multiplica y luego elimina) |
| Productos por encima del promedio de su categoría | Subconsulta correlacionada | `JOIN` con una tabla derivada agregada por categoría |

Las formas no son siempre **semánticamente idénticas**:

- Una subconsulta escalar en el `SELECT` se comporta como un **join externo** (si no hay correspondencia, da NULL) y **falla** si hay más de una correspondencia; un `JOIN` interno elimina las filas sin correspondencia y **multiplica** las filas con varias.
- `IN` / `EXISTS` no multiplican filas; un `JOIN` sí (ver [S5D1](S5D1_JOIN_AVANZADOS.md), sección 4.5).

Elegir la forma correcta depende primero de la **semántica** que se necesita, y después del rendimiento.

---

## 3. Arquitectura y componentes

### 3.1. Cómo representa cada motor una subconsulta

#### PostgreSQL

En el árbol de la consulta, cada subconsulta es un nodo de tipo **sublink** (`SubLink`) que el planificador procesa en este orden:

1. **Pull-up** (aplanado): intenta integrar la subconsulta en la consulta externa:
   - Las subconsultas del `FROM` simples se **fusionan** con la consulta superior.
   - Las subconsultas `EXISTS` / `IN` del `WHERE` se convierten en **semi-joins** o **anti-joins**.
2. Si no puede aplanarla, la planifica por separado como un **subplan**, de uno de estos tipos:
   - **`InitPlan`**: subconsulta no correlacionada; se ejecuta **una sola vez**, la primera vez que se necesita su valor, y el resultado se reutiliza.
   - **`SubPlan`**: subconsulta correlacionada; se ejecuta **por cada fila** de la consulta externa, con los valores de correlación como parámetros.
   - **`hashed SubPlan`**: variante para `IN` / `NOT IN` no correlacionados: se ejecuta una vez, se cargan los resultados en una **tabla hash** en memoria y cada fila externa se busca en ella. Solo se usa si se estima que el resultado cabe en `work_mem`.
3. Las subconsultas del `FROM` que no se fusionan aparecen en el plan como **`Subquery Scan`**.

#### Oracle Database

El componente **Query Transformer** del optimizador aplica transformaciones antes de calcular costos:

- **Subquery unnesting** (desanidado): convierte subconsultas del `WHERE` en joins, semi-joins, anti-joins o joins con vistas en línea agregadas.
- **View merging** (fusión de vistas): integra las vistas en línea en la consulta externa. Distingue entre **fusión simple** (vistas sin agregación ni `DISTINCT`) y **fusión compleja** (vistas con `GROUP BY` o `DISTINCT`, que solo se fusiona si el costo resulta menor).
- **Predicate pushing** (inserción de predicados): si una vista no puede fusionarse, intenta llevar dentro de ella los filtros y, en algunos casos, las condiciones de join (*join predicate pushdown*).

Si una subconsulta del `WHERE` no se desanida, aparece en el plan bajo una operación **`FILTER`**, que la ejecuta por cada fila (con la caché descrita en 4.3). Las vistas en línea no fusionadas aparecen como **`VIEW`**.

### 3.2. Nombres en los planes de ejecución

| Situación | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Subconsulta no correlacionada ejecutada una vez | `InitPlan` | Subconsulta bajo el padre, con `Starts = 1`; a veces bajo `FILTER` |
| Subconsulta correlacionada ejecutada por fila | `SubPlan` (con `loops=N` en `EXPLAIN ANALYZE`) | `FILTER` con la subconsulta como hijo (`Starts = N`) |
| `IN` evaluado con tabla hash | `hashed SubPlan` | Normalmente desanidado a `HASH JOIN SEMI` |
| Subconsulta convertida en semi-join / anti-join | `Hash Semi Join`, `Nested Loop Anti Join`, etc. | `HASH JOIN SEMI`, `NESTED LOOPS ANTI`, etc. |
| Tabla derivada / vista en línea no fusionada | `Subquery Scan` | `VIEW` |
| Tabla derivada fusionada | Desaparece: sus tablas se unen directamente | Desaparece: `VIEW` no aparece |

### 3.3. Factores que impiden las transformaciones

El optimizador solo transforma una subconsulta si puede **garantizar** que el resultado no cambia. Lo impiden, entre otros:

| Elemento de la subconsulta | Efecto | Motor |
| --- | --- | --- |
| `LIMIT` / `OFFSET` / `FETCH FIRST`, `ROWNUM` | Impide fusionarla: el resultado depende de cuántas filas devuelva antes del límite | Ambos |
| Agregados, `GROUP BY`, `DISTINCT` en tabla derivada | PostgreSQL: no se fusiona (sí puede recibir predicados). Oracle: solo fusión compleja si es más barata | Ambos |
| Funciones **volátiles** (`random()`, `nextval()`, `clock_timestamp()`) | Impide fusionar e insertar predicados (cambiaría cuántas veces se evalúa la función) | PostgreSQL |
| Funciones de ventana | Limita la inserción de predicados | Ambos |
| Operadores de conjunto (`UNION`, etc.) | Limita la fusión; los predicados pueden insertarse en cada rama | Ambos |
| Subconsulta escalar en el `SELECT` | PostgreSQL: se evalúa como `SubPlan`/`InitPlan` (no se convierte en join). Oracle 12c+: puede desanidarla a un join externo (*scalar subquery unnesting*) | Diferente |
| Hints `NO_UNNEST`, `NO_MERGE` | Prohíben explícitamente la transformación | Oracle |
| `OFFSET 0` en la subconsulta | "Barrera" clásica que impide fusionarla | PostgreSQL |
| Correlación en una subconsulta del `FROM` | No es válida salvo `LATERAL` | Ambos |

---

## 4. Funcionamiento interno

### 4.1. Evaluación de una subconsulta no correlacionada

```sql
SELECT nombre, precio
FROM   producto
WHERE  precio > (SELECT AVG(precio) FROM producto);
```

1. El optimizador detecta que la subconsulta no tiene referencias externas.
2. La planifica como una consulta independiente (`InitPlan` en PostgreSQL).
3. En la ejecución, se calcula **una vez** el promedio.
4. El valor se usa como una **constante** al filtrar cada fila de `producto`.

El costo total es el de calcular el promedio más el de recorrer la tabla filtrando: dos recorridos, no N.

Particularidad de PostgreSQL: como el valor no se conoce al planificar, el optimizador **no puede usar estadísticas** para estimar cuántas filas cumplen `precio > (valor)`, y usa una selectividad por defecto (un tercio de las filas para una desigualdad). Si la estimación es muy mala, puede elegir un plan inadecuado para las operaciones siguientes.

### 4.2. Evaluación de una subconsulta correlacionada sin transformar

```sql
SELECT p.nombre, p.precio
FROM   producto p
WHERE  p.precio > (SELECT AVG(p2.precio)
                   FROM   producto p2
                   WHERE  p2.categoria = p.categoria);
```

Si el optimizador no la transforma:

1. Lee la primera fila de `p`.
2. Pasa `p.categoria` como **parámetro** a la subconsulta.
3. Ejecuta la subconsulta: recorre `p2` (o su índice por categoría) y calcula el promedio.
4. Compara y, si se cumple, devuelve la fila.
5. Repite con la siguiente fila de `p`.

Con 100 000 productos y sin índice en `categoria`, son 100 000 recorridos de una tabla de 100 000 filas: **10 000 millones** de filas leídas. Con un índice, son 100 000 búsquedas por índice, cada una leyendo los productos de una categoría. En ambos casos, el promedio de cada categoría se calcula **muchas veces** (una por cada producto de esa categoría).

### 4.3. Caché de subconsultas en Oracle

Oracle reduce el costo de las subconsultas correlacionadas que no puede desanidar con una **caché de subconsultas** (*subquery caching*, especialmente conocida para las **subconsultas escalares**, *scalar subquery caching*):

- Guarda en memoria una pequeña tabla hash con los **valores de entrada** (los parámetros de correlación) y su **resultado**.
- Si la siguiente fila externa tiene un valor de correlación ya visto, reutiliza el resultado sin ejecutar la subconsulta.
- La caché tiene un **tamaño limitado** y puede sufrir colisiones de hash, por lo que su eficacia depende del **número de valores distintos** y del **orden** en que llegan.

En el ejemplo anterior, con 30 categorías distintas, la subconsulta se ejecutaría unas 30 veces en lugar de 100 000. Es una optimización eficaz pero **no garantizada**, por lo que no conviene diseñar consultas críticas que dependan de ella.

En PostgreSQL, un `SubPlan` **no** tiene una caché equivalente en general: se ejecuta en cada fila (el nodo **Memoize** de PostgreSQL 14+, visto en [S5D1](S5D1_JOIN_AVANZADOS.md), cachea la entrada interna de nested loops con parámetros, no los `SubPlan`). Esto hace que transformar la subconsulta sea todavía más importante en PostgreSQL.

### 4.4. Transformación de una subconsulta correlacionada en join

La transformación más valiosa convierte el cálculo **por fila** en un cálculo **por grupo**, hecho una sola vez:

```sql
-- Forma equivalente que el optimizador puede generar (o que se puede escribir a mano)
SELECT p.nombre, p.precio
FROM   producto p
JOIN  (SELECT categoria, AVG(precio) AS promedio
       FROM   producto
       GROUP  BY categoria) a
      ON a.categoria = p.categoria
WHERE  p.precio > a.promedio;
```

Ahora el promedio de cada categoría se calcula **una vez** (un recorrido con agregación) y se une con los productos (un hash join). El costo pasa de "filas × costo de la subconsulta" a "dos recorridos más un join".

- **Oracle** aplica esta transformación automáticamente en muchos casos (*subquery unnesting* hacia una vista agregada), y la decide por costo.
- **PostgreSQL** **no** desanida automáticamente subconsultas **escalares** correlacionadas con agregados en el `WHERE`: se ejecutan como `SubPlan`. Desanida las subconsultas `EXISTS` y `IN` (convirtiéndolas en semi-joins), y desde la versión 17 también puede convertir en joins ciertas subconsultas `IN` **correlacionadas**. Para el caso de agregados, la reescritura con tabla derivada, CTE o funciones de ventana es responsabilidad de quien escribe la consulta.

### 4.5. Evaluación de tablas derivadas (subconsultas en el `FROM`)

Para una subconsulta en el `FROM`, el optimizador tiene dos opciones:

**Fusionarla** (*pull-up* / *view merging*): la subconsulta desaparece y sus tablas se integran en la consulta externa. Ventajas: el optimizador puede reordenar todos los joins libremente, aplicar los filtros externos sobre las tablas base y usar sus índices.

```sql
SELECT v.nombre
FROM  (SELECT c.cliente_id, c.nombre, c.ciudad FROM cliente c WHERE c.activo) v
WHERE  v.ciudad = 'Cali';
-- Tras fusionar: SELECT c.nombre FROM cliente c WHERE c.activo AND c.ciudad = 'Cali'
```

**Materializarla o evaluarla por separado:** si no puede fusionarse (por agregados, `DISTINCT`, `LIMIT`, funciones volátiles), se calcula como un bloque y su resultado se usa como entrada. Aun así, el optimizador intenta **insertar predicados** dentro de ella:

```sql
SELECT t.region, t.total
FROM  (SELECT region, SUM(total) AS total
       FROM   venta
       GROUP  BY region) t
WHERE  t.region = 'Norte';
-- Con inserción de predicados: se filtra region = 'Norte' ANTES de agrupar,
-- en lugar de agrupar todas las regiones y luego descartar
```

La inserción de predicados funciona en este caso porque `region` es columna de agrupación; un filtro sobre `t.total` (un agregado) no puede insertarse, porque el valor solo existe después de agrupar.

### 4.6. Subconsultas escalares en la lista del `SELECT`

```sql
SELECT p.pedido_id,
       p.total,
       (SELECT c.nombre FROM cliente c WHERE c.cliente_id = p.cliente_id) AS cliente
FROM   pedido p
WHERE  p.fecha >= DATE '2026-12-01';
```

- Se evalúa **por cada fila del resultado** (después de los filtros del `WHERE`), no por cada fila de la tabla.
- **Oracle:** aplica la caché de subconsultas escalares y, desde 12c, puede **desanidarla** convirtiéndola en un join externo (*scalar subquery unnesting*) si el costo es menor.
- **PostgreSQL:** se ejecuta como `SubPlan` por fila. Con un índice sobre `cliente.cliente_id` (la clave primaria), cada ejecución es una búsqueda rápida, y el costo es razonable para resultados pequeños; para millones de filas, un `LEFT JOIN` permite al optimizador usar un hash join.

Varias subconsultas escalares en la misma lista, contra la misma tabla (`(SELECT nombre ...)`, `(SELECT ciudad ...)`, `(SELECT segmento ...)`), multiplican el trabajo: cada una es una búsqueda independiente. Un solo join obtiene todas las columnas de una vez.

### 4.7. Subconsultas de fila y comparaciones de varias columnas

El estándar SQL permite comparar **varias columnas a la vez** con un constructor de fila:

```sql
-- Pedidos cuyo par (cliente, fecha) coincide con el último pedido de algún cliente VIP
SELECT *
FROM   pedido
WHERE  (cliente_id, fecha) IN (SELECT cliente_id, MAX(fecha)
                               FROM   pedido
                               WHERE  cliente_id IN (SELECT cliente_id FROM cliente WHERE segmento = 'VIP')
                               GROUP  BY cliente_id);
```

Ambos motores admiten comparaciones de varias columnas con `IN` y con `=` frente a una subconsulta de una fila. Oracle exige que la lista de la izquierda vaya entre paréntesis y que las columnas coincidan en número y tipo; PostgreSQL además admite comparaciones de fila con `<`, `>` (orden lexicográfico), útiles para la **paginación por clave** (*keyset pagination*): `WHERE (fecha, pedido_id) > (:ultima_fecha, :ultimo_id)`.

---

## 5. Conceptos técnicos importantes

### 5.1. Tablas derivadas: alias y columnas

- **PostgreSQL:** hasta la versión 15, toda subconsulta en el `FROM` **debía** tener alias (`subquery in FROM must have an alias`). Desde la versión **16**, el alias es **opcional**. Por portabilidad y legibilidad, se recomienda ponerlo siempre.
- **Oracle:** el alias de una vista en línea es opcional; `AS` **no se admite** delante del alias de una tabla o vista en línea (`FROM (SELECT ...) AS t` falla en Oracle), mientras que en PostgreSQL es opcional.
- Las columnas calculadas de una tabla derivada deben tener **alias de columna** para poder referenciarlas desde fuera (`SUM(total) AS total`).

### 5.2. Top-N con subconsultas

Obtener "los N primeros" según un orden es un uso clásico de las tablas derivadas:

- **Estándar SQL y ambos motores modernos:** `ORDER BY ... FETCH FIRST n ROWS ONLY` (Oracle 12c+, PostgreSQL 8.4+), o `LIMIT n` en PostgreSQL.
- **Oracle, forma clásica (anterior a 12c, muy frecuente en código heredado):** la pseudocolumna `ROWNUM` se asigna **antes** del `ORDER BY`, por lo que el orden debe hacerse en una vista en línea y el filtro fuera:

```sql
-- Correcto: ordenar dentro, limitar fuera
SELECT *
FROM  (SELECT pedido_id, total FROM pedido ORDER BY total DESC)
WHERE  ROWNUM <= 10;

-- Incorrecto: toma 10 filas cualesquiera y luego las ordena
SELECT pedido_id, total FROM pedido WHERE ROWNUM <= 10 ORDER BY total DESC;
```

Este patrón es la razón por la que en Oracle es tan frecuente ver vistas en línea anidadas; al migrar a PostgreSQL se reemplaza por `ORDER BY ... LIMIT`.

El **Top-N por grupo** ("los 3 pedidos más grandes de cada cliente") se resuelve con joins laterales ([S5D1](S5D1_JOIN_AVANZADOS.md), sección 6.4) o con funciones de ventana (Semana 6), más eficientes que las subconsultas correlacionadas que cuentan filas.

### 5.3. Subconsultas y valores NULL

- Una subconsulta escalar sin filas devuelve **NULL**, y cualquier comparación con NULL es **desconocida**: `WHERE precio > (subconsulta vacía)` no devuelve ninguna fila, sin error.
- Los agregados se comportan de forma distinta ante una subconsulta sin filas: `COUNT(*)` devuelve **0**, mientras que `SUM`, `AVG`, `MAX` y `MIN` devuelven **NULL**. `COALESCE((SELECT SUM(...) ...), 0)` es el patrón habitual.
- Los efectos de NULL en `IN`, `NOT IN`, `ANY` y `ALL` se desarrollan en [S5D3](S5D3_EXISTS_OPERADORES.md).

### 5.4. Subconsultas en sentencias DML

#### `INSERT ... SELECT`

Inserta el resultado de una consulta. Es la forma eficiente de copiar o transformar datos entre tablas (una sola sentencia en lugar de un bucle fila a fila). En Oracle, admite la inserción de ruta directa con `/*+ APPEND */` (ver [S4D3](S4D3_DDL_DML.md), sección 4.9).

#### `UPDATE` con subconsulta correlacionada en el `SET`

```sql
-- Actualizar el segmento de cada cliente según la tabla de clasificación
UPDATE cliente c
SET    segmento = (SELECT k.segmento
                   FROM   clasificacion k
                   WHERE  k.cliente_id = c.cliente_id);
```

**Error clásico:** la sentencia no tiene `WHERE`, así que actualiza **todos** los clientes. Para los que **no** están en `clasificacion`, la subconsulta devuelve **NULL** y su segmento queda borrado. La forma correcta limita el `UPDATE` a las filas que tienen correspondencia:

```sql
UPDATE cliente c
SET    segmento = (SELECT k.segmento FROM clasificacion k WHERE k.cliente_id = c.cliente_id)
WHERE  EXISTS (SELECT 1 FROM clasificacion k WHERE k.cliente_id = c.cliente_id);
```

Esta forma, válida en ambos motores, ejecuta conceptualmente dos subconsultas por fila. Cada motor ofrece alternativas más directas:

| Motor | Alternativa |
| --- | --- |
| PostgreSQL | `UPDATE cliente c SET segmento = k.segmento FROM clasificacion k WHERE k.cliente_id = c.cliente_id` (join en el `UPDATE`, extensión de PostgreSQL) |
| Oracle (todas las versiones) | `MERGE INTO cliente c USING clasificacion k ON (...) WHEN MATCHED THEN UPDATE SET ...` |
| Oracle (todas las versiones) | **Vista en línea actualizable**: `UPDATE (SELECT c.segmento AS seg_actual, k.segmento AS seg_nuevo FROM cliente c JOIN clasificacion k ON ...) SET seg_actual = seg_nuevo`, que exige que `cliente` sea una tabla **con clave preservada** (*key-preserved*: cada fila de `cliente` aparece como máximo una vez en el join, lo que Oracle comprueba mediante la clave primaria o única de `clasificacion`) |
| Oracle 23ai | `UPDATE ... SET ... FROM ...` (joins directos en `UPDATE` y `DELETE`) |

En el `UPDATE ... FROM` de PostgreSQL, si una fila destino tiene **varias** correspondencias en la tabla de origen, se actualiza con **una de ellas, elegida de forma impredecible**, sin error. La subconsulta escalar, en cambio, fallaría con un error de más de una fila. Hay que garantizar la unicidad del origen.

#### `DELETE` con subconsulta

```sql
DELETE FROM pedido p
WHERE  p.cliente_id IN (SELECT c.cliente_id FROM cliente c WHERE c.estado = 'BAJA');
```

El riesgo principal es el de la sección 2.4: una columna sin calificar que se resuelve hacia afuera convierte la condición en siempre verdadera. Antes de ejecutar un `DELETE` con subconsulta en producción, se ejecuta el **mismo `WHERE` en un `SELECT COUNT(*)`** para confirmar cuántas filas se afectarán.

### 5.5. Restricción de lectura y escritura de la misma tabla

Una subconsulta puede leer la **misma tabla** que la sentencia DML está modificando:

```sql
DELETE FROM empleado
WHERE  salario > (SELECT AVG(salario) FROM empleado);
```

En ambos motores la subconsulta ve los datos **como estaban al inicio de la sentencia** (consistencia de lectura a nivel de sentencia, ver [S4D5](S4D5_TRANSACCIONES_BASICAS.md)): el promedio no cambia a medida que se borran filas. Otros motores (por ejemplo, MySQL) históricamente rechazan esta construcción; en PostgreSQL y Oracle es válida y determinista.

### 5.6. Subconsultas, vistas y seguridad

Las **vistas** son subconsultas con nombre guardadas en el diccionario. Cuando una consulta usa una vista, el optimizador la trata como una tabla derivada: puede fusionarla e insertar predicados en ella. Esto tiene una consecuencia de seguridad: si la vista se usa para **ocultar filas** a ciertos usuarios, insertar en ella un predicado con una función que filtre información (por ejemplo, una función que registre los valores que recibe) podría exponer filas ocultas.

- **PostgreSQL:** las vistas creadas con `WITH (security_barrier)` impiden que se inserten dentro de ellas funciones no marcadas como `LEAKPROOF` antes de aplicar el filtro de la vista.
- **Oracle:** este riesgo se aborda con mecanismos como **Virtual Private Database** (VPD), y la fusión de vistas respeta los privilegios.

Las vistas se estudiarán en detalle en la Semana 6.

### 5.7. Cuándo usar cada forma

| Necesidad | Forma recomendada | Motivo |
| --- | --- | --- |
| Comparar con un valor calculado una vez (promedio global, máximo) | Subconsulta no correlacionada | Se ejecuta una vez |
| Filtrar por existencia de filas relacionadas | `EXISTS` / `IN` (semi-join) | No multiplica filas; ambos motores lo transforman bien |
| Comparar cada fila con un agregado de su grupo | Join con tabla derivada agregada, o funciones de ventana | Evita ejecutar el agregado por fila (crítico en PostgreSQL) |
| Traer una columna de otra tabla para pocas filas | Subconsulta escalar o join | Equivalentes en costo para resultados pequeños |
| Traer columnas de otra tabla para muchas filas | `JOIN` / `LEFT JOIN` | Permite hash joins y obtener varias columnas a la vez |
| Reutilizar un resultado intermedio varias veces o dar legibilidad | CTE ([S5D4](S5D4_CTE.md)) | Nombre propio; puede materializarse |
| Para cada fila, los N primeros relacionados | `LATERAL` / `CROSS APPLY` | Diseñado para ese caso |

---

## 6. Ejemplos ilustrativos

### 6.1. Las cuatro formas de resultado

```sql
-- Escalar: un valor
SELECT nombre FROM producto
WHERE  precio = (SELECT MAX(precio) FROM producto);

-- De fila: una fila con varias columnas
SELECT * FROM sucursal
WHERE  (ciudad, pais) = (SELECT ciudad, pais FROM sede_central WHERE sede_id = 1);

-- De columna: una lista de valores
SELECT * FROM cliente
WHERE  cliente_id IN (SELECT p.cliente_id FROM pedido p WHERE p.estado = 'PAGADO');

-- De tabla: actúa como tabla en el FROM
SELECT r.region, r.total
FROM  (SELECT v.region, SUM(v.total) AS total
       FROM   venta v
       GROUP  BY v.region) r
WHERE  r.total > 1000000;
```

En el primer ejemplo, si varios productos comparten el precio máximo, se devuelven todos: la subconsulta devuelve un solo valor (el máximo), aunque coincida con varias filas externas.

### 6.2. `InitPlan` frente a `SubPlan` en PostgreSQL

```sql
EXPLAIN ANALYZE
SELECT p.nombre, p.precio
FROM   producto p
WHERE  p.precio > (SELECT AVG(p2.precio)
                   FROM   producto p2
                   WHERE  p2.categoria = p.categoria);
```

```text
Seq Scan on producto p  (actual time=0.05..41250.30 rows=48211 loops=1)
  Filter: (precio > (SubPlan 1))
  Rows Removed by Filter: 51789
  SubPlan 1
    ->  Aggregate  (actual time=0.41..0.41 rows=1 loops=100000)
          ->  Index Scan using ix_producto_categoria on producto p2
                (actual time=0.01..0.33 rows=3333 loops=100000)
                Index Cond: (categoria = p.categoria)
```

Plan ilustrativo. `loops=100000` en el `SubPlan` muestra que el promedio se calculó **cien mil veces**, una por producto, aunque solo hay 30 categorías. La reescritura con tabla derivada:

```sql
EXPLAIN ANALYZE
SELECT p.nombre, p.precio
FROM   producto p
JOIN  (SELECT categoria, AVG(precio) AS promedio
       FROM   producto GROUP BY categoria) a
      ON a.categoria = p.categoria
WHERE  p.precio > a.promedio;
```

```text
Hash Join  (actual time=38.2..95.7 rows=48211 loops=1)
  Hash Cond: (p.categoria = a.categoria)
  Join Filter: (p.precio > a.promedio)
  ->  Seq Scan on producto p  (actual time=0.01..12.4 rows=100000 loops=1)
  ->  Hash  (actual time=38.1..38.1 rows=30 loops=1)
        ->  Subquery Scan on a  (actual time=38.0..38.1 rows=30 loops=1)
              ->  HashAggregate  (actual time=38.0..38.0 rows=30 loops=1)
                    ->  Seq Scan on producto  (actual time=0.01..11.8 rows=100000 loops=1)
```

Mismo resultado; el agregado se calcula una vez por categoría (30 filas) y el tiempo pasa de unos 41 segundos a menos de 0,1 segundos (valores ilustrativos).

### 6.3. Subconsulta bajo `FILTER` en Oracle

```text
-------------------------------------------------------------------------
| Id  | Operation              | Name                 | Starts | A-Rows |
-------------------------------------------------------------------------
|   0 | SELECT STATEMENT       |                      |      1 |  48211 |
|*  1 |  FILTER                |                      |      1 |  48211 |
|   2 |   TABLE ACCESS FULL    | PRODUCTO             |      1 |   100K |
|   3 |   SORT AGGREGATE       |                      |     30 |     30 |
|*  4 |    INDEX RANGE SCAN    | IX_PRODUCTO_CATEG    |     30 |   100K |
-------------------------------------------------------------------------
```

Plan ilustrativo de la misma consulta correlacionada en Oracle, con el desanidado **impedido** (por ejemplo, con el hint `NO_UNNEST`). La subconsulta está bajo `FILTER`, pero `Starts = 30`, no 100 000: la **caché de subconsultas** evitó repetir el cálculo para categorías ya vistas. Sin el hint, Oracle normalmente la desanidaría a un join con una vista agregada (`VIEW` + `HASH JOIN`), como en la reescritura manual de PostgreSQL.

### 6.4. Fusión de vista e inserción de predicados

```sql
-- Vista con agregación
CREATE VIEW ventas_por_tienda AS
SELECT tienda_id, region, SUM(total) AS total
FROM   venta
GROUP  BY tienda_id, region;

-- Consulta sobre la vista
SELECT * FROM ventas_por_tienda WHERE region = 'Norte';
```

El filtro `region = 'Norte'` se refiere a una columna de agrupación, por lo que ambos motores lo **insertan** dentro de la vista y agrupan solo las ventas del Norte. En el plan, el filtro aparece aplicado sobre la tabla `venta`, no sobre el resultado agregado. Si la consulta fuera `WHERE total > 1000`, el filtro solo podría aplicarse **después** de agregar todas las tiendas.

### 6.5. Barreras de optimización

```sql
-- PostgreSQL: OFFSET 0 impide que la subconsulta se fusione con la consulta externa
SELECT *
FROM  (SELECT * FROM pedido WHERE estado = 'PAGADO' OFFSET 0) p
JOIN   cliente c ON c.cliente_id = p.cliente_id;
```

```sql
-- Oracle: hints equivalentes
SELECT /*+ NO_MERGE(p) */ *
FROM  (SELECT * FROM pedido WHERE estado = 'PAGADO') p
JOIN   cliente c ON c.cliente_id = p.cliente_id;

SELECT *
FROM   producto p
WHERE  p.precio > (SELECT /*+ NO_UNNEST */ AVG(p2.precio)
                   FROM producto p2 WHERE p2.categoria = p.categoria);
```

Estas técnicas **impiden** transformaciones. Se usan para diagnosticar o, excepcionalmente, cuando el optimizador elige mal y la alternativa ha sido medida; dejadas en el código, pueden perjudicar cuando los datos cambian. En PostgreSQL, las CTE con `MATERIALIZED` ([S5D4](S5D4_CTE.md)) son una barrera explícita y documentada, preferible al truco de `OFFSET 0`.

### 6.6. `UPDATE` correlacionado: forma incorrecta y formas correctas

```sql
-- Incorrecto: pone NULL en los clientes sin clasificación
UPDATE cliente c
SET    segmento = (SELECT k.segmento FROM clasificacion k WHERE k.cliente_id = c.cliente_id);
```

```sql
-- PostgreSQL: join en el UPDATE
UPDATE cliente c
SET    segmento = k.segmento
FROM   clasificacion k
WHERE  k.cliente_id = c.cliente_id;
```

```sql
-- Oracle: MERGE
MERGE INTO cliente c
USING clasificacion k
   ON (k.cliente_id = c.cliente_id)
WHEN MATCHED THEN
     UPDATE SET c.segmento = k.segmento;
```

En las formas correctas, solo se modifican los clientes que tienen clasificación. En Oracle, si `clasificacion` tuviera dos filas para el mismo cliente, el `MERGE` fallaría con `ORA-30926: unable to get a stable set of rows in the source tables`, protegiendo contra actualizaciones ambiguas.

### 6.7. Resolución de nombres hacia afuera

```sql
-- "pedido" no tiene columna "producto_id"
DELETE FROM producto
WHERE  producto_id IN (SELECT producto_id FROM pedido);   -- borra TODOS los productos

-- Calificada: produce un error en lugar de borrar
DELETE FROM producto pr
WHERE  pr.producto_id IN (SELECT pe.producto_id FROM pedido pe);
-- PostgreSQL: column pe.producto_id does not exist
-- Oracle:     ORA-00904: "PE"."PRODUCTO_ID": invalid identifier
```

Es uno de los incidentes de producción más citados en revisiones de SQL: el alias en cada columna convierte un desastre silencioso en un error inofensivo.

---

## 7. Enfoque profesional DBA

- **Reconocer en el plan cómo se evaluó cada subconsulta:** `InitPlan`, `SubPlan` (con su número de `loops`), `hashed SubPlan`, semi/anti-join y `Subquery Scan` en PostgreSQL; `FILTER` (con `Starts`), `VIEW`, joins semi/anti en Oracle. Un `SubPlan` con cientos de miles de bucles o un `FILTER` con muchas ejecuciones es una señal inmediata de reescritura.
- **Conocer qué transforma cada optimizador:** Oracle desanida y fusiona de forma más agresiva (incluidas subconsultas escalares y vistas con agregación); PostgreSQL convierte `EXISTS`/`IN` en semi-joins y fusiona tablas derivadas simples, pero ejecuta por fila las subconsultas escalares correlacionadas. La misma consulta puede ser rápida en un motor y lenta en otro: es un punto crítico en migraciones.
- **Revisar las sentencias DML con subconsultas antes de producción:** `UPDATE` sin `WHERE` que asigna una subconsulta, columnas sin calificar en `IN`, `UPDATE ... FROM` con orígenes no únicos. Exigir que se ejecute antes un `SELECT` con el mismo filtro.
- **Promover las buenas prácticas de escritura:** alias en todas las columnas de las subconsultas, garantía de unicidad para las subconsultas escalares, `COALESCE` para agregados que pueden no tener filas.
- **Mantener índices que apoyen las subconsultas correlacionadas** que no pueden evitarse: la columna de correlación de la tabla interna debe estar indexada.
- **Usar las barreras de optimización con criterio**, documentando por qué se impide una transformación y revisándolo cuando cambien los datos o la versión del motor.
- **Vigilar las estimaciones:** en PostgreSQL, las comparaciones con el resultado de un `InitPlan` usan selectividades por defecto; si eso desvía el plan, puede convenir obtener primero el valor y pasarlo como parámetro, o reestructurar la consulta.
- **Revisar las vistas y su uso:** una vista compleja usada dentro de otras consultas puede impedir transformaciones; el DBA debe saber cuándo se fusiona y cuándo se materializa.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Subconsulta escalar que puede devolver varias filas | Error en tiempo de ejecución el día que aparezca un duplicado | Garantizar unicidad por clave o restricción |
| Subconsulta escalar sin filas | NULL silencioso; filtros que no devuelven nada | `COALESCE` o lógica explícita |
| Columnas sin calificar en subconsultas | Resolución hacia afuera; condiciones siempre verdaderas | Alias en todas las columnas |
| `UPDATE ... SET col = (subconsulta)` sin `WHERE` | Valores borrados (NULL) en filas sin correspondencia | `WHERE EXISTS`, `UPDATE ... FROM` o `MERGE` |
| `UPDATE ... FROM` con origen no único (PostgreSQL) | Actualización con una fila elegida al azar, sin error | Garantizar unicidad del origen |
| Subconsulta correlacionada con agregado en PostgreSQL | `SubPlan` por fila: costo cuadrático | Tabla derivada agregada, CTE o funciones de ventana |
| Varias subconsultas escalares contra la misma tabla | Trabajo multiplicado | Un solo join |
| Dependencia de la caché de subconsultas (Oracle) | Rendimiento variable según datos y orden | No confiar en ella para consultas críticas |
| `LIMIT`, `ROWNUM`, funciones volátiles en tablas derivadas | Impiden la fusión y la inserción de predicados | Ubicarlos en el nivel más externo posible |
| `ROWNUM` con `ORDER BY` en el mismo nivel (Oracle) | Top-N incorrecto | Ordenar en vista en línea o `FETCH FIRST` |
| `AS` delante del alias de una vista en línea (Oracle) | Error de sintaxis al portar desde PostgreSQL | Omitir `AS` en alias de tabla |
| Comparación con un `InitPlan` (PostgreSQL) | Selectividad por defecto y planes desviados | Revisar estimaciones; parametrizar si es necesario |
| `OFFSET 0`, `NO_MERGE`, `NO_UNNEST` olvidados en el código | Planes rígidos y subóptimos con el tiempo | Documentar y revisar periódicamente |
| Consulta que depende de transformaciones de un motor | Lentitud tras migrar a otro motor | Revisar planes de las consultas críticas en la migración |
| Vistas para seguridad de filas | Filtración de datos mediante funciones insertadas en la vista | `security_barrier` (PostgreSQL), VPD (Oracle) |

---

## 9. Resumen conceptual

- Una **subconsulta** es un `SELECT` dentro de otra sentencia; su resultado puede ser **escalar**, **de fila**, **de columna** o **de tabla**, y eso determina dónde puede usarse.
- Una subconsulta escalar con **cero filas** vale NULL; con **más de una**, la sentencia falla en tiempo de ejecución.
- **No correlacionada:** se calcula una vez. **Correlacionada:** depende de cada fila externa y, si no se transforma, se ejecuta una vez por fila.
- Los nombres no calificados se resuelven **hacia afuera**: calificar siempre las columnas evita condiciones silenciosamente verdaderas.
- **PostgreSQL** evalúa subconsultas como `InitPlan` (una vez), `SubPlan` (por fila) o `hashed SubPlan`, y aplana `EXISTS`/`IN` en semi-joins; no desanida automáticamente las subconsultas escalares correlacionadas con agregados.
- **Oracle** aplica *subquery unnesting*, *view merging* (simple y compleja) e inserción de predicados; lo que no desanida lo ejecuta bajo `FILTER`, con una **caché de subconsultas** que reduce ejecuciones repetidas.
- Las **tablas derivadas / vistas en línea** se fusionan con la consulta externa si es seguro; si no, se evalúan por separado, intentando insertar en ellas los filtros externos.
- `LIMIT`/`ROWNUM`, agregados, `DISTINCT` y funciones volátiles **limitan** las transformaciones.
- En DML, `UPDATE ... SET = (subconsulta)` sin `WHERE` pone NULL en las filas sin correspondencia; las alternativas son `WHERE EXISTS`, `UPDATE ... FROM` (PostgreSQL, Oracle 23ai) y `MERGE`.
- La elección entre subconsulta, join o CTE se basa primero en la **semántica** (multiplicación de filas, NULL, unicidad) y después en el **plan** que produce cada motor.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Scalar Subqueries](https://www.postgresql.org/docs/current/sql-expressions.html#SQL-SYNTAX-SCALAR-SUBQUERIES)
- [PostgreSQL — Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
- [PostgreSQL — Table Expressions: Subqueries in FROM](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-SUBQUERIES)
- [PostgreSQL — Row Constructor Comparison](https://www.postgresql.org/docs/current/functions-comparisons.html#ROW-WISE-COMPARISON)
- [PostgreSQL — Using EXPLAIN (InitPlan, SubPlan)](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — UPDATE (`FROM` clause)](https://www.postgresql.org/docs/current/sql-update.html)
- [PostgreSQL — Rules and Privileges (`security_barrier`)](https://www.postgresql.org/docs/current/rules-privileges.html)
- [PostgreSQL 16 — Release Notes (alias opcional en subconsultas del FROM)](https://www.postgresql.org/docs/16/release-16.html)
- [PostgreSQL 17 — Release Notes (transformación de subconsultas IN correlacionadas)](https://www.postgresql.org/docs/17/release-17.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Using Subqueries](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Using-Subqueries.html)
- [Oracle Database 19c — SQL Language Reference: Scalar Subquery Expressions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Scalar-Subquery-Expressions.html)
- [Oracle Database 19c — SQL Tuning Guide: Query Transformations (unnesting, view merging, predicate pushing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html)
- [Oracle Database 19c — SQL Language Reference: UPDATE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/UPDATE.html)
- [Oracle Database 19c — SQL Language Reference: MERGE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/MERGE.html)
- [Oracle Database 19c — Administrator's Guide: Updating a Join View (key-preserved tables)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-views-sequences-and-synonyms.html)
- [Oracle Database 19c — SQL Language Reference: ROWNUM Pseudocolumn](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ROWNUM-Pseudocolumn.html)
- [Oracle Database 19c — SQL Language Reference: Comments and Hints (`NO_UNNEST`, `NO_MERGE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Comments.html)
- [Oracle Database 23ai — SQL Language Reference: UPDATE (direct joins)](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/UPDATE.html)

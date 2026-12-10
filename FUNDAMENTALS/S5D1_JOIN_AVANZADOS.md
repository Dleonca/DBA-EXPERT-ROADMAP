# JOIN avanzados

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian las operaciones de combinación de tablas (*joins*) más allá de la sintaxis básica: su semántica exacta (incluido el tratamiento de NULL y la diferencia entre `ON` y `WHERE`), los tipos de join avanzados (externos completos, *self-joins*, *non-equi joins*, semi-joins, anti-joins, `LATERAL`), y sobre todo **cómo los ejecuta internamente cada motor**: algoritmos de join, orden de join, transformaciones del optimizador y consumo de memoria. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Las subconsultas, `EXISTS` y las CTE se desarrollan en los días siguientes ([S5D2](S5D2_SUBCONSULTAS.md), [S5D3](S5D3_EXISTS_OPERADORES.md), [S5D4](S5D4_CTE.md)); aquí solo se mencionan cuando el optimizador las convierte en joins. El modelo relacional, las claves y la cardinalidad se vieron en la [Semana 2](S2D3_CARDINALIDAD_RELACIONES.md); los tipos de datos en [S4D1](S4D1_TIPOS_DATOS.md).

---

## 1. Introducción

Un **join** es la operación que combina filas de dos o más tablas (o de una tabla consigo misma) según una **condición de unión**, produciendo un único conjunto de resultados. Es la consecuencia directa de la **normalización** estudiada en [S2D5](S2D5_NORMALIZACION_1FN_2FN_3FN_BCNF.md): el diseño relacional reparte la información en muchas tablas para evitar redundancia, y el join la vuelve a reunir en el momento de consultarla.

En términos del álgebra relacional, un join es un **producto cartesiano** (todas las combinaciones posibles de filas) seguido de una **selección** (quedarse con las combinaciones que cumplen la condición). Ningún motor lo ejecuta literalmente así, porque el producto cartesiano de dos tablas de un millón de filas tendría un billón de combinaciones: el trabajo del motor es **obtener el mismo resultado** por caminos mucho más eficientes.

Para un DBA, los joins son importantes por razones que van más allá de escribir consultas:

- La mayoría de las **consultas lentas** en producción son consultas con joins mal resueltos: un orden de join equivocado, un algoritmo inadecuado o una estimación de filas errónea.
- Los joins consumen **memoria de trabajo** y, si no les alcanza, **espacio temporal en disco**; un solo join mal planificado puede llenar el tablespace temporal o el disco de archivos temporales.
- Un join mal escrito puede devolver **resultados incorrectos sin dar error**: filas duplicadas, filas perdidas en un join externo, totales inflados.
- Leer un **plan de ejecución** es, en gran parte, leer cómo se resolvieron los joins.
- Las decisiones de diseño físico del DBA (índices, estadísticas, particionamiento, memoria) influyen directamente en qué algoritmo de join puede usar el optimizador.

---

## 2. Fundamentos y conceptos

### 2.1. Terminología

- **Condición de join** (*join predicate*): la expresión que relaciona las tablas, por ejemplo `p.cliente_id = c.cliente_id`.
- **Equi-join:** join cuya condición usa igualdad. Es el caso más frecuente (clave foránea contra clave primaria).
- **Non-equi join** (*theta join*): join cuya condición usa otros operadores (`<`, `BETWEEN`, `>=`).
- **Tabla preservada** (*preserved table*): en un join externo, la tabla cuyas filas aparecen **siempre** en el resultado, tengan o no correspondencia.
- **Tabla que aporta NULL** (*null-supplying table*): en un join externo, la tabla cuyas columnas se rellenan con NULL cuando no hay correspondencia.
- **Entrada externa e interna** (*outer / inner input*, también llamadas *driving* y *driven* o *probe*): en un algoritmo de join, la tabla que se recorre primero y la que se busca para cada fila de la primera. No confundir con join externo e interno.
- **Cardinalidad** (en el contexto del optimizador): número **estimado** de filas que produce una operación. No confundir con la cardinalidad del modelo ER (1:1, 1:N), aunque están relacionadas.

### 2.2. Sintaxis ANSI frente a sintaxis tradicional

Existen dos formas de escribir un join:

```sql
-- Sintaxis ANSI (SQL-92): el join y su condición se escriben juntos
SELECT p.pedido_id, c.nombre
FROM   pedido p
JOIN   cliente c ON c.cliente_id = p.cliente_id
WHERE  p.estado = 'PAGADO';

-- Sintaxis tradicional: tablas separadas por comas, condición en el WHERE
SELECT p.pedido_id, c.nombre
FROM   pedido p, cliente c
WHERE  c.cliente_id = p.cliente_id
AND    p.estado = 'PAGADO';
```

Para un join interno, ambas son **semánticamente equivalentes** y el optimizador produce el mismo plan. La sintaxis ANSI es la recomendada porque separa la condición de unión de los filtros, hace evidente cuándo falta una condición (lo que produciría un producto cartesiano) y es la única forma portable de expresar joins externos.

**Oracle** tiene además una sintaxis **propietaria** para joins externos, el operador `(+)`, que se coloca junto a las columnas de la tabla que aporta NULL:

```sql
-- Oracle, sintaxis heredada: LEFT JOIN de pedido hacia cliente
SELECT p.pedido_id, c.nombre
FROM   pedido p, cliente c
WHERE  c.cliente_id (+) = p.cliente_id;
```

Oracle recomienda la sintaxis ANSI. El operador `(+)` tiene limitaciones (no permite `FULL OUTER JOIN`, y en versiones anteriores a 12c no permitía que una tabla fuera la tabla que aporta NULL frente a varias tablas a la vez) y es una fuente frecuente de errores, porque olvidar el `(+)` en uno de los predicados convierte silenciosamente el join externo en interno. Es habitual encontrarlo en código heredado y en migraciones de Oracle a PostgreSQL, donde **no existe**.

### 2.3. Los tipos de join

| Tipo | Resultado | Sintaxis |
| --- | --- | --- |
| **Interno** | Solo las combinaciones que cumplen la condición | `[INNER] JOIN ... ON` |
| **Externo izquierdo** | Todas las filas de la izquierda; columnas de la derecha a NULL si no hay correspondencia | `LEFT [OUTER] JOIN` |
| **Externo derecho** | Simétrico del anterior | `RIGHT [OUTER] JOIN` |
| **Externo completo** | Todas las filas de ambas tablas, emparejadas cuando es posible | `FULL [OUTER] JOIN` |
| **Cruzado** | Producto cartesiano: todas las combinaciones | `CROSS JOIN` |
| **Natural** | Join interno por **todas** las columnas con el mismo nombre | `NATURAL JOIN` |
| **Con `USING`** | Join por las columnas indicadas, que tienen el mismo nombre en ambas tablas | `JOIN ... USING (col)` |
| **Semi-join** | Filas de la izquierda que tienen **al menos una** correspondencia, sin duplicarlas | Se expresa con `EXISTS` o `IN` |
| **Anti-join** | Filas de la izquierda que **no tienen** correspondencia | Se expresa con `NOT EXISTS`, `LEFT JOIN ... IS NULL` o `NOT IN` |
| **Lateral** | La parte derecha puede referenciar columnas de la izquierda, evaluándose por cada fila | `LATERAL`, `CROSS APPLY`, `OUTER APPLY` |

`RIGHT JOIN` siempre puede reescribirse como `LEFT JOIN` intercambiando las tablas; la mayoría de los equipos estandarizan en `LEFT JOIN` por legibilidad.

### 2.4. Semántica exacta de un join externo

Un `LEFT JOIN` se evalúa conceptualmente así:

1. Para cada fila de la tabla izquierda, se buscan las filas de la derecha que cumplen la condición del `ON`.
2. Si hay una o más, se produce una fila de resultado **por cada correspondencia** (la fila izquierda puede repetirse).
3. Si no hay ninguna, se produce **una** fila con las columnas de la derecha a NULL.
4. **Después**, se aplica el `WHERE` sobre el resultado.

El paso 4 explica la confusión más frecuente con los joins externos.

### 2.5. `ON` frente a `WHERE` en un join externo

En un join **interno** da igual poner un filtro en el `ON` o en el `WHERE`. En un join **externo**, no:

```sql
-- A: el filtro sobre la tabla derecha va en el ON
SELECT c.nombre, p.pedido_id
FROM   cliente c
LEFT JOIN pedido p
       ON p.cliente_id = c.cliente_id
      AND p.estado = 'PAGADO';
-- Todos los clientes; para cada uno, solo sus pedidos pagados (o NULL si no tiene)

-- B: el mismo filtro en el WHERE
SELECT c.nombre, p.pedido_id
FROM   cliente c
LEFT JOIN pedido p
       ON p.cliente_id = c.cliente_id
WHERE  p.estado = 'PAGADO';
-- Solo los clientes con pedidos pagados: el LEFT JOIN se comporta como INNER JOIN
```

En B, las filas de clientes sin pedidos tienen `p.estado = NULL`; la condición `NULL = 'PAGADO'` es **desconocida**, por lo que el `WHERE` las descarta. El optimizador de ambos motores **detecta** esta situación y convierte el join externo en interno (ver sección 4.6), lo que confirma que el resultado ya no es el de un join externo.

Regla práctica: en un join externo, los filtros sobre la **tabla preservada** van en el `WHERE`; los filtros sobre la **tabla que aporta NULL** van en el `ON` (salvo que se quiera precisamente eliminar las filas sin correspondencia).

### 2.6. NULL en las columnas de join

Una condición de igualdad con NULL nunca es verdadera (`NULL = NULL` es desconocido). Por eso:

- Las filas con NULL en la columna de join **nunca se emparejan** en un join interno.
- En un join externo, aparecen como filas sin correspondencia.

Si el negocio necesita que NULL empareje con NULL, hay que expresarlo:

- **Estándar SQL y PostgreSQL:** `a.col IS NOT DISTINCT FROM b.col`. PostgreSQL no puede usar un índice B-tree normal ni un hash join con este operador, por lo que suele ser lento en tablas grandes.
- **Oracle:** `(a.col = b.col OR (a.col IS NULL AND b.col IS NULL))`, o la función `DECODE(a.col, b.col, 1, 0) = 1`, que trata dos NULL como iguales.

### 2.7. Multiplicación de filas (*fan-out*)

Cuando se une una tabla con otra por una relación **uno a muchos**, cada fila del lado "uno" se repite tantas veces como correspondencias tenga en el lado "muchos". Esto es correcto, pero produce errores al **agregar**:

```sql
-- Error típico: unir un cliente con sus pedidos Y con sus pagos a la vez
SELECT c.cliente_id,
       SUM(p.total)  AS total_pedidos,   -- inflado
       SUM(g.monto)  AS total_pagos      -- inflado
FROM   cliente c
JOIN   pedido  p ON p.cliente_id = c.cliente_id
JOIN   pago    g ON g.cliente_id = c.cliente_id
GROUP  BY c.cliente_id;
```

Si un cliente tiene 3 pedidos y 4 pagos, el join produce 3 × 4 = 12 filas, y cada pedido se suma 4 veces y cada pago 3 veces. Es la llamada **trampa del abismo** (*chasm trap*): dos relaciones uno a muchos independientes desde la misma tabla. La solución es **agregar cada relación por separado** (en subconsultas o CTE) y unir después los resultados ya agregados, uno a uno.

Usar `DISTINCT` para "arreglar" duplicados inesperados casi siempre **oculta** un error de join en lugar de corregirlo, y añade una operación costosa de ordenación o hash.

---

## 3. Arquitectura y componentes

### 3.1. Dónde se procesa un join

El procesamiento de una consulta con joins atraviesa los componentes del motor estudiados en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y [S3D2](S3D2_ORACLE_ARQUITECTURA.md):

| Fase | Qué decide sobre los joins | PostgreSQL | Oracle Database |
| --- | --- | --- | --- |
| **Análisis** (*parsing*) | Sintaxis y semántica; resuelve nombres de tablas y columnas | *Parser* y *analyzer* | *Parser* (análisis sintáctico y semántico) |
| **Reescritura / transformación** | Convierte subconsultas en joins, elimina joins innecesarios, convierte joins externos en internos, expande vistas | *Rewriter* (reglas, vistas) + transformaciones del *planner* | *Query Transformer* |
| **Optimización** | Elige el **orden** de los joins, el **algoritmo** de cada uno y el **método de acceso** a cada tabla | *Planner/optimizer* basado en costos | *Optimizer* basado en costos (CBO) |
| **Ejecución** | Ejecuta el árbol de operadores, consumiendo memoria y, si hace falta, espacio temporal | *Executor* | Motor de ejecución SQL; *row source generator* |

### 3.2. El plan de ejecución como árbol de operadores

Un plan de ejecución es un **árbol** en el que:

- Las **hojas** son accesos a tablas o índices (recorrido completo, recorrido por índice).
- Los **nodos internos** son operadores: joins, ordenaciones, agregaciones, filtros.
- Cada nodo de join tiene **exactamente dos entradas**: un join de cinco tablas se ejecuta como cuatro joins de dos entradas encadenados.
- Los datos fluyen de las hojas hacia la raíz, normalmente **fila a fila** (modelo *iterator* o *Volcano*): cada operador pide la siguiente fila a sus hijos.

La **forma** del árbol importa:

- **Árbol profundo a la izquierda** (*left-deep*): cada join tiene como entrada el resultado del join anterior y una tabla base. Es la forma preferida por ambos optimizadores.
- **Árbol tupido** (*bushy*): dos resultados intermedios se unen entre sí. PostgreSQL los considera en su búsqueda; Oracle los considera de forma limitada (en versiones recientes, con transformaciones específicas).

### 3.3. Componentes de los que depende la decisión del optimizador

| Componente | Papel en los joins | PostgreSQL | Oracle Database |
| --- | --- | --- | --- |
| **Estadísticas de tabla** | Número de filas y bloques | `pg_class.reltuples`, `relpages` | `DBA_TAB_STATISTICS` |
| **Estadísticas de columna** | Valores distintos, nulos, valores frecuentes, histogramas | `pg_stats` | `DBA_TAB_COL_STATISTICS`, histogramas |
| **Estadísticas extendidas** | Correlación entre columnas, útil en joins de varias columnas | `CREATE STATISTICS` | Grupos de columnas (`DBMS_STATS.CREATE_EXTENDED_STATS`) |
| **Índices** | Permiten nested loops eficientes y merge joins sin ordenar | Índices B-tree, hash, etc. | Índices B-tree, bitmap, etc. |
| **Restricciones** | Permiten eliminar joins y deducir cardinalidades | `PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY` | Ídem, más `RELY` |
| **Memoria de trabajo** | Tamaño de las tablas hash y de las ordenaciones | `work_mem`, `hash_mem_multiplier` | PGA: `PGA_AGGREGATE_TARGET`, `PGA_AGGREGATE_LIMIT` |
| **Espacio temporal** | Donde se escriben las operaciones que no caben en memoria | `temp_tablespaces`, `base/pgsql_tmp` | Tablespace temporal |
| **Parámetros del optimizador** | Restringen la búsqueda o los algoritmos | `join_collapse_limit`, `enable_hashjoin`, etc. | `OPTIMIZER_*`, *hints* |

---

## 4. Funcionamiento interno

### 4.1. Los tres algoritmos fundamentales de join

Todos los RDBMS implementan, con variantes, tres algoritmos físicos. El optimizador elige uno para **cada** join de la consulta.

#### Nested Loop Join (bucles anidados)

```text
para cada fila R de la entrada externa:
    buscar en la entrada interna las filas que cumplen la condición con R
    devolver cada combinación
```

- **Costo:** filas de la externa × costo de cada búsqueda en la interna.
- **Eficiente cuando:** la entrada externa es **pequeña** y la interna tiene un **índice** sobre la columna de join (cada búsqueda es un acceso por índice). Es el algoritmo típico de las consultas OLTP: "este pedido y sus líneas".
- **Desastroso cuando:** la entrada externa es grande y la interna no tiene índice, porque se recorre la tabla interna completa una vez por cada fila externa.
- **Único algoritmo** que admite **cualquier condición** (incluidos los non-equi joins sin índice adecuado) y el único que empieza a devolver filas inmediatamente (útil con `LIMIT` / `FETCH FIRST`).

#### Hash Join

```text
fase de construcción: leer la entrada más pequeña y construir una tabla hash en memoria
                      con la clave de join
fase de sondeo:       leer la otra entrada y, para cada fila, buscar en la tabla hash
```

- **Costo:** aproximadamente una lectura de cada entrada, más la construcción de la tabla hash.
- **Eficiente cuando:** ambas entradas son grandes, no hay índices útiles o no compensa usarlos, y la entrada de construcción cabe en memoria. Es el algoritmo típico de las consultas analíticas (OLAP) y de informes.
- **Limitaciones:** solo sirve para **equi-joins**. No devuelve filas hasta haber construido la tabla hash completa.
- **Si no cabe en memoria:** ambos motores dividen las entradas en **lotes** (*batches* en PostgreSQL; *partitions* en Oracle) que se escriben en el espacio temporal y se procesan por partes. Funciona, pero con mucha más E/S.

#### Merge Join (Sort-Merge Join)

```text
ordenar ambas entradas por la clave de join (si no lo están ya)
recorrer ambas en paralelo, avanzando la que tenga el valor menor y emparejando los iguales
```

- **Costo:** dominado por la **ordenación**, salvo que las entradas ya lleguen ordenadas (por ejemplo, leídas desde un índice).
- **Eficiente cuando:** las entradas ya están ordenadas por la clave de join, o el resultado debe salir ordenado por ella.
- **Admite** equi-joins y, en Oracle, también condiciones de desigualdad (`<`, `>`) en el sort-merge.

| Algoritmo | Condición de join | Memoria | Mejor caso | Peor caso |
| --- | --- | --- | --- | --- |
| Nested Loop | Cualquiera | Mínima | Externa pequeña + índice en la interna | Externa grande sin índice en la interna |
| Hash Join | Solo igualdad | Tabla hash de la entrada pequeña | Entradas grandes, la pequeña cabe en memoria | Entrada de construcción enorme: lotes en disco |
| Merge Join | Igualdad (Oracle: también desigualdad) | Ordenaciones | Entradas ya ordenadas | Ordenaciones grandes en disco |

### 4.2. Variantes propias de cada motor

#### PostgreSQL

- **Memoize** (desde la versión 14): un nodo que se coloca encima de la entrada interna de un nested loop y **guarda en caché** los resultados de búsquedas ya hechas. Si la tabla externa tiene muchas filas con el mismo valor de join, solo se busca una vez por valor distinto. Se controla con `enable_memoize`.
- **Parallel Hash Join** (desde la versión 11): varios procesos trabajadores construyen **una tabla hash compartida** en memoria compartida dinámica.
- **Partitionwise join**: cuando dos tablas están particionadas de la misma forma, el join se hace partición contra partición. Está **desactivado por defecto** (`enable_partitionwise_join = off`) por su costo de planificación.
- **Variantes semánticas** de cada algoritmo: `Hash Semi Join`, `Hash Anti Join`, `Nested Loop Left Join`, `Merge Full Join`, etc., visibles en `EXPLAIN`.
- PostgreSQL **no tiene hints** nativos para forzar un algoritmo o un orden; los parámetros `enable_nestloop`, `enable_hashjoin` y `enable_mergejoin` se usan **solo para diagnóstico** (desincentivan un algoritmo asignándole un costo enorme). La extensión externa `pg_hint_plan` añade hints.

#### Oracle Database

- **Nested loops por lotes** (*batched nested loops*, desde 12c): agrupa los accesos a la tabla interna para reducir E/S aleatoria; en el plan aparecen dos operaciones `NESTED LOOPS` anidadas.
- **Planes adaptativos** (*adaptive plans*, desde 12c): para algunos joins, el optimizador prepara **dos alternativas** (nested loop y hash join) y decide **durante la ejecución**, cuando ya conoce el número real de filas, mediante un **collector de estadísticas** (*statistics collector*). En el plan aparecen marcados con `-` las operaciones descartadas (visibles con `DBMS_XPLAN.DISPLAY_CURSOR(format => '+ADAPTIVE')`).
- **Filtros Bloom** (*Bloom filters*): en hash joins, especialmente paralelos y sobre tablas particionadas, se construye una estructura compacta con los valores de la entrada pequeña para **descartar** filas de la grande antes de enviarlas al join.
- **Partition-wise joins**, completos o parciales, sobre tablas particionadas por la clave de join.
- **Hints** (*sugerencias* en comentarios `/*+ ... */`): `LEADING` (orden), `USE_NL`, `USE_HASH`, `USE_MERGE` (algoritmo), `SWAP_JOIN_INPUTS` (entrada de construcción), `NO_ADAPTIVE_PLAN`. Son herramientas de diagnóstico y de último recurso; la forma preferida de fijar un plan en producción son las **SQL Plan Baselines** (*SQL Plan Management*).

### 4.3. Elección del orden de los joins

Un join de *n* tablas puede ejecutarse en muchos órdenes distintos: para 5 tablas hay 120 permutaciones solo en árboles profundos a la izquierda, y para 10 tablas, más de 3,6 millones. El resultado es el mismo en todos los órdenes (para joins internos, la operación es **conmutativa y asociativa**), pero el costo puede variar en varios órdenes de magnitud.

Principio general: **reducir lo antes posible** el número de filas intermedias, empezando por las tablas o combinaciones más selectivas.

#### PostgreSQL

- Usa **programación dinámica**: calcula el mejor plan para cada subconjunto de tablas, de 2 en 2, de 3 en 3, etc., reutilizando los resultados.
- `join_collapse_limit` (por defecto **8**): número máximo de elementos de `FROM` / `JOIN` explícitos que el planificador reordena libremente. Por encima de ese número, respeta parcialmente el orden escrito en la consulta. Con `join_collapse_limit = 1`, respeta **exactamente** el orden de los `JOIN` explícitos.
- `from_collapse_limit` (por defecto **8**): equivalente para subconsultas que se integran en el `FROM` superior.
- `geqo_threshold` (por defecto **12**): a partir de ese número de elementos, en lugar de la búsqueda exhaustiva usa el **optimizador genético** (*GEQO*), una búsqueda heurística con aleatoriedad controlada. Es más rápido de planificar, pero puede elegir planes peores y no deterministas entre ejecuciones (salvo `geqo_seed` fija).
- Los **joins externos** restringen el reordenamiento: no se puede mover libremente una tabla a través de un join externo sin cambiar el resultado, aunque el planificador aplica las identidades válidas.

#### Oracle Database

- El optimizador basado en costos evalúa permutaciones del orden de join, empezando por órdenes heurísticos y descartando las ramas cuyo costo parcial ya supera el mejor encontrado.
- Limita la búsqueda con un número máximo de permutaciones (parámetro oculto, ajustable solo con soporte de Oracle) y con heurísticas.
- El orden elegido se ve en el plan y puede forzarse con el hint `LEADING(t1 t2 t3)`.

En ambos motores, la calidad del orden depende de la **estimación de cardinalidad** de cada paso.

### 4.4. Estimación de cardinalidad de un join

Para elegir el orden y el algoritmo, el optimizador estima cuántas filas producirá cada join. La fórmula base para un equi-join `A.x = B.y`, sin más información, es:

```text
filas(A ⋈ B) ≈ filas(A) × filas(B) / max(distintos(A.x), distintos(B.y))
```

Ejemplo: `pedido` tiene 1 000 000 de filas con 50 000 valores distintos de `cliente_id`; `cliente` tiene 50 000 filas con `cliente_id` único. La estimación es 1 000 000 × 50 000 / 50 000 = 1 000 000: cada pedido encuentra su cliente, como era de esperar.

Las estimaciones fallan cuando:

- Las **estadísticas** están desactualizadas (tablas que crecieron, cargas recientes).
- Hay **correlación** entre columnas que el optimizador supone independientes (por ejemplo, `ciudad` y `codigo_postal`), o entre los filtros de una tabla y la columna de join.
- Los datos están **sesgados** (unos pocos clientes concentran la mayoría de los pedidos) y no hay histogramas.
- La condición de join usa **expresiones o funciones** sobre las columnas, para las que no hay estadísticas.
- Hay **muchos joins encadenados**: los errores de estimación se **multiplican** en cada nivel.

El síntoma típico es un plan con **nested loop** porque el optimizador esperaba pocas filas (por ejemplo, 1) y en realidad recorre cientos de miles. Comparar **filas estimadas** con **filas reales** en el plan (sección 6.6) es la técnica de diagnóstico más importante.

### 4.5. Semi-joins y anti-joins

Un **semi-join** devuelve las filas de la tabla izquierda que tienen **al menos una** correspondencia, **sin multiplicarlas**. Se expresa con `EXISTS` o `IN`:

```sql
-- Clientes con al menos un pedido pagado
SELECT c.*
FROM   cliente c
WHERE  EXISTS (SELECT 1 FROM pedido p
               WHERE p.cliente_id = c.cliente_id AND p.estado = 'PAGADO');
```

Escrito con un `JOIN` normal, un cliente con 10 pedidos pagados aparecería 10 veces. Internamente, ambos motores ejecutan el semi-join con los **mismos algoritmos** (nested loop, hash, merge), pero **paran de buscar** en cuanto encuentran la primera correspondencia (`Hash Semi Join` en PostgreSQL; `HASH JOIN SEMI` o `NESTED LOOPS SEMI` en Oracle).

Un **anti-join** devuelve las filas **sin** correspondencia:

```sql
-- Forma 1: NOT EXISTS (recomendada)
SELECT c.* FROM cliente c
WHERE  NOT EXISTS (SELECT 1 FROM pedido p WHERE p.cliente_id = c.cliente_id);

-- Forma 2: LEFT JOIN + IS NULL
SELECT c.* FROM cliente c
LEFT JOIN pedido p ON p.cliente_id = c.cliente_id
WHERE  p.cliente_id IS NULL;

-- Forma 3: NOT IN (peligrosa si la subconsulta puede devolver NULL)
SELECT c.* FROM cliente c
WHERE  c.cliente_id NOT IN (SELECT p.cliente_id FROM pedido p);
```

Las formas 1 y 2 son equivalentes y ambos optimizadores las convierten en un anti-join. La forma 3 tiene una trampa semántica: si la subconsulta devuelve **algún NULL**, `NOT IN` devuelve **ninguna fila**, porque `x NOT IN (1, 2, NULL)` es desconocido para cualquier `x`. Además, en PostgreSQL `NOT IN` con subconsulta **no se convierte** en anti-join y puede ser muy lento en tablas grandes; Oracle sí dispone de un anti-join consciente de NULL (*null-aware anti-join*). El detalle de `EXISTS` y estos operadores se desarrolla en [S5D3](S5D3_EXISTS_OPERADORES.md).

### 4.6. Transformaciones del optimizador sobre los joins

Antes de elegir algoritmos, ambos optimizadores **reescriben** la consulta:

| Transformación | Qué hace | PostgreSQL | Oracle Database |
| --- | --- | --- | --- |
| **Conversión de join externo a interno** | Si un filtro rechaza las filas con NULL de la tabla que aporta NULL, el join externo se trata como interno (sección 2.5) | Sí | Sí (*outer join simplification*) |
| **Eliminación de joins** | Quita un join cuyo resultado no aporta columnas ni cambia el número de filas | Solo `LEFT JOIN` hacia una tabla con clave única por la columna de join, sin columnas usadas. PostgreSQL 18 añade la eliminación de *self-joins* innecesarios | `INNER JOIN` por clave foránea validada (o `RELY`) y `NOT NULL`, y `LEFT JOIN` hacia clave única (*join elimination*) |
| **Desanidado de subconsultas** | Convierte `IN` / `EXISTS` en semi-joins o anti-joins | *Pull-up* de subconsultas y conversión a semi/anti-join | *Subquery unnesting* |
| **Fusión de vistas** | Integra una vista o subconsulta del `FROM` en la consulta principal para reordenar libremente sus tablas | *Subquery pull-up* (limitado por `from_collapse_limit`) | *View merging* |
| **Inserción de predicados** | Lleva los filtros al nivel más bajo posible, incluso dentro de vistas | *Predicate pushdown* | *Predicate pushing*, *join predicate pushdown* |
| **Transitividad** | De `a.x = b.x AND a.x = 5` deduce `b.x = 5` y la aplica también a `b` | Clases de equivalencia | *Transitive predicate generation* |

La eliminación de joins explica por qué las **claves foráneas validadas** ayudan al rendimiento: sin ellas, el optimizador no puede asegurar que el join no cambia el número de filas (ver [S4D2](S4D2_INTEGRIDAD.md), sección 5.2).

### 4.7. Memoria y espacio temporal

Hash joins y merge joins (por sus ordenaciones) necesitan memoria de trabajo:

#### PostgreSQL

- Cada operación de hash o de ordenación puede usar hasta `work_mem` (por defecto 4 MB); las tablas hash, hasta `work_mem × hash_mem_multiplier` (multiplicador 2.0 por defecto desde la versión 15).
- El límite es **por operación y por proceso**: una consulta con cinco hash joins, ejecutada por cuatro trabajadores paralelos, puede usar muchas veces `work_mem`. Subir `work_mem` globalmente en un servidor con cientos de conexiones puede agotar la memoria del sistema operativo.
- Cuando no cabe, el hash join divide el trabajo en **lotes** escritos en archivos temporales. `EXPLAIN ANALYZE` muestra `Batches: N`; con `Batches: 1`, todo cupo en memoria.
- El parámetro `log_temp_files` registra en el log cada archivo temporal mayor del tamaño indicado; `temp_file_limit` limita el espacio temporal por proceso.

#### Oracle Database

- Las **áreas de trabajo** (*work areas*) de hash y ordenación se asignan en la **PGA** de cada sesión, gestionada automáticamente dentro de `PGA_AGGREGATE_TARGET`, con un tope estricto en `PGA_AGGREGATE_LIMIT`.
- Según cuánta memoria obtiene, una operación se ejecuta en modo **óptimo** (todo en memoria), **one-pass** (una pasada por disco) o **multi-pass** (varias pasadas, muy costoso). La distribución se observa en `V$SQL_WORKAREA` y `V$SQL_WORKAREA_HISTOGRAM`.
- Los datos que no caben se escriben en el **tablespace temporal**; su uso por sesión se ve en `V$TEMPSEG_USAGE`. Un join descontrolado termina con `ORA-01652: unable to extend temp segment`.

---

## 5. Conceptos técnicos importantes

### 5.1. Joins laterales

Un join normal evalúa cada lado **de forma independiente**. Un **join lateral** permite que la parte derecha **haga referencia a columnas de la izquierda**, evaluándose una vez por cada fila izquierda. Es la forma natural de expresar "para cada X, los N primeros Y":

| Motor | Sintaxis |
| --- | --- |
| PostgreSQL (9.3+) | `CROSS JOIN LATERAL (subconsulta)`, `LEFT JOIN LATERAL (subconsulta) ON true` |
| Oracle (12c+) | `CROSS JOIN LATERAL (...)`, `CROSS APPLY (...)`, `OUTER APPLY (...)` |

`CROSS APPLY` y `OUTER APPLY` provienen de SQL Server y equivalen a `CROSS JOIN LATERAL` y `LEFT JOIN LATERAL ... ON true`. Internamente, un join lateral suele ejecutarse como un **nested loop** con la subconsulta reevaluada para cada fila externa, por lo que su eficiencia depende de que esa subconsulta sea rápida (normalmente, con un índice).

En PostgreSQL, las **funciones que devuelven conjuntos** en el `FROM` (por ejemplo `unnest(arreglo)` o `jsonb_array_elements(doc)`) son implícitamente laterales.

### 5.2. Self-joins y jerarquías

Un **self-join** une una tabla consigo misma usando **alias distintos**. Usos típicos:

- Relaciones jerárquicas de un solo nivel: empleado y su jefe (`empleado.jefe_id → empleado.empleado_id`).
- Comparar filas de la misma tabla: precios de un producto en dos fechas, sesiones que se solapan.

Un self-join recorre **un nivel** de una jerarquía por cada join. Para jerarquías de profundidad variable se usan **consultas recursivas** (`WITH RECURSIVE` en ambos motores, y `CONNECT BY` en Oracle), que se estudiarán en la Semana 6.

### 5.3. Non-equi joins

Los joins por **rango** son comunes en datos de negocio:

```sql
-- Asignar a cada venta la tarifa de comisión vigente según su monto
SELECT v.venta_id, v.monto, t.porcentaje
FROM   venta v
JOIN   tramo_comision t
       ON v.monto >= t.monto_desde AND v.monto < t.monto_hasta;
```

Al no haber igualdad, **no puede usarse un hash join**. Las alternativas son un nested loop (eficiente si la tabla de tramos es pequeña o hay un índice por rango) o, en Oracle, un sort-merge con desigualdad. En PostgreSQL, los rangos pueden modelarse con **tipos de rango** e índices **GiST**, y unirse con el operador de contención `@>`, mucho más eficiente en tablas grandes.

### 5.4. `NATURAL JOIN` y `USING`

- **`NATURAL JOIN`** une por **todas** las columnas que tengan el mismo nombre en ambas tablas. Es frágil: si alguien añade una columna `fecha_creacion` a ambas tablas, el join cambia de significado **sin que la consulta cambie**. No se recomienda en código de producción.
- **`USING (col)`** es explícito sobre las columnas, y la columna aparece **una sola vez** en el resultado. Es seguro, pero exige que las columnas se llamen igual. En Oracle, la columna de `USING` **no puede** calificarse con alias de tabla en el resto de la consulta (`p.cliente_id` produce `ORA-25154`).

### 5.5. `FULL OUTER JOIN`

Devuelve todas las filas de ambas tablas. Es la herramienta habitual para **comparar dos conjuntos** (conciliaciones, comparación de entornos, sincronizaciones):

- Filas solo a la izquierda: la columna clave de la derecha es NULL.
- Filas solo a la derecha: la clave de la izquierda es NULL.
- Filas en ambos lados: se pueden comparar sus valores.

Restricciones de implementación: en PostgreSQL, `FULL JOIN` solo admite condiciones que puedan resolverse con **merge join o hash join** (condiciones de igualdad combinables); en Oracle, la sintaxis `(+)` no puede expresarlo y se usa siempre la sintaxis ANSI. Oracle ejecuta los full joins con un hash join nativo (`HASH JOIN FULL OUTER`) desde 11g.

### 5.6. Joins con tablas particionadas y joins paralelos

- Cuando ambas tablas están particionadas **por la clave de join** con el mismo esquema, el join puede hacerse partición contra partición (**partition-wise join**): menos memoria por operación y paralelismo natural.
- En **consultas paralelas**, ambos motores reparten las filas entre procesos trabajadores. En Oracle, el plan muestra cómo se **redistribuyen** las filas entre los procesos (`PX SEND HASH`, `PX SEND BROADCAST`); elegir mal la distribución es una causa clásica de lentitud en data warehouses. En PostgreSQL, el reparto lo gestionan los nodos `Gather` y el hash join paralelo.

El particionamiento y el paralelismo se estudiarán en profundidad más adelante en el plan.

### 5.7. Tipos de datos y conversiones en las columnas de join

Unir columnas de **tipos distintos** obliga a convertir una de ellas en cada comparación:

- En **Oracle**, unir un `VARCHAR2` con un `NUMBER` aplica `TO_NUMBER` a la columna de caracteres, lo que impide usar su índice y puede fallar con `ORA-01722` (ver [S4D1](S4D1_TIPOS_DATOS.md), sección 4.6).
- En **PostgreSQL**, muchas combinaciones fallan directamente por falta de conversión implícita; otras (por ejemplo, `integer` con `bigint`) funcionan, pero tipos dispares pueden impedir algunas estrategias de join.
- Unir columnas de texto con **collations** distintas puede impedir el uso de índices o producir errores de collation.

La causa de fondo suele ser un **diseño inconsistente**: la clave foránea debe tener **exactamente el mismo tipo** que la clave a la que referencia.

---

## 6. Ejemplos ilustrativos

### 6.1. Esquema de referencia

Los ejemplos usan un esquema de ventas simplificado:

```text
cliente (cliente_id PK, nombre, ciudad, segmento)
pedido  (pedido_id PK, cliente_id FK -> cliente, fecha, estado, total)
linea   (pedido_id FK -> pedido, linea_no, producto_id FK -> producto, cantidad, precio)
producto(producto_id PK, nombre, categoria)
```

### 6.2. Join externo con varias tablas

```sql
-- Todos los clientes del segmento 'PYME', con sus pedidos de 2026 y las líneas de esos pedidos
SELECT c.nombre, p.pedido_id, l.producto_id, l.cantidad
FROM   cliente c
LEFT JOIN pedido p
       ON  p.cliente_id = c.cliente_id
       AND p.fecha >= DATE '2026-01-01'
LEFT JOIN linea l
       ON  l.pedido_id = p.pedido_id
WHERE  c.segmento = 'PYME';
```

Qué ilustra:

- El filtro sobre la tabla preservada (`c.segmento`) va en el `WHERE`.
- El filtro sobre la tabla que aporta NULL (`p.fecha`) va en el `ON`, para no eliminar a los clientes sin pedidos en 2026.
- El segundo join también es `LEFT`: si fuera `INNER JOIN linea`, los clientes sin pedidos (con `p.pedido_id` NULL) desaparecerían, porque NULL no empareja con ninguna línea. Un join interno **después** de un join externo sobre la tabla que aporta NULL anula el join externo anterior.

### 6.3. Agregación correcta frente a la trampa del abismo

```sql
-- Agregar cada relación por separado y unir resultados ya agregados (uno a uno)
WITH pedidos AS (
    SELECT cliente_id, SUM(total) AS total_pedidos
    FROM   pedido
    GROUP  BY cliente_id
),
pagos AS (
    SELECT cliente_id, SUM(monto) AS total_pagos
    FROM   pago
    GROUP  BY cliente_id
)
SELECT c.cliente_id, c.nombre,
       COALESCE(pe.total_pedidos, 0) AS total_pedidos,
       COALESCE(pa.total_pagos,   0) AS total_pagos
FROM   cliente c
LEFT JOIN pedidos pe ON pe.cliente_id = c.cliente_id
LEFT JOIN pagos   pa ON pa.cliente_id = c.cliente_id;
```

Corrige el ejemplo de la sección 2.7. Cada CTE (que se estudiarán en [S5D4](S5D4_CTE.md)) produce una fila por cliente, por lo que los joins finales son uno a uno y no multiplican filas.

### 6.4. Los N últimos pedidos de cada cliente con `LATERAL`

```sql
-- PostgreSQL
SELECT c.cliente_id, c.nombre, ult.pedido_id, ult.fecha
FROM   cliente c
CROSS JOIN LATERAL (
    SELECT p.pedido_id, p.fecha
    FROM   pedido p
    WHERE  p.cliente_id = c.cliente_id
    ORDER  BY p.fecha DESC
    LIMIT  3
) ult;
```

```sql
-- Oracle 12c+
SELECT c.cliente_id, c.nombre, ult.pedido_id, ult.fecha
FROM   cliente c
CROSS APPLY (
    SELECT p.pedido_id, p.fecha
    FROM   pedido p
    WHERE  p.cliente_id = c.cliente_id
    ORDER  BY p.fecha DESC
    FETCH FIRST 3 ROWS ONLY
) ult;
```

Con un índice sobre `pedido (cliente_id, fecha DESC)`, cada evaluación de la subconsulta lee solo 3 entradas del índice. Sin ese índice, se ordenarían todos los pedidos de cada cliente. Con `LEFT JOIN LATERAL ... ON true` (PostgreSQL) u `OUTER APPLY` (Oracle) aparecerían también los clientes sin pedidos.

### 6.5. Conciliación con `FULL OUTER JOIN`

```sql
-- Comparar el inventario del sistema con un conteo físico
SELECT COALESCE(s.producto_id, f.producto_id) AS producto_id,
       s.cantidad AS en_sistema,
       f.cantidad AS en_fisico,
       CASE
         WHEN s.producto_id IS NULL THEN 'Solo en conteo físico'
         WHEN f.producto_id IS NULL THEN 'Solo en sistema'
         WHEN s.cantidad <> f.cantidad THEN 'Diferencia'
         ELSE 'Coincide'
       END AS resultado
FROM   inventario_sistema s
FULL OUTER JOIN conteo_fisico f
       ON f.producto_id = s.producto_id;
```

`COALESCE` toma la clave del lado que exista. Es el patrón estándar para comparar dos fuentes de datos.

### 6.6. Leer un join en un plan de ejecución (PostgreSQL)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT c.nombre, p.pedido_id, p.total
FROM   cliente c
JOIN   pedido  p ON p.cliente_id = c.cliente_id
WHERE  c.ciudad = 'Cali';
```

```text
Hash Join  (cost=1250.40..48210.75 rows=19850 width=40) (actual time=12.1..310.4 rows=20312 loops=1)
  Hash Cond: (p.cliente_id = c.cliente_id)
  Buffers: shared hit=9120 read=12004
  ->  Seq Scan on pedido p  (cost=0.00..42850.00 rows=1000000 width=24) (actual time=0.02..150.7 rows=1000000 loops=1)
  ->  Hash  (cost=1240.00..1240.00 rows=832 width=24) (actual time=11.8..11.8 rows=1015 loops=1)
        Buckets: 1024  Batches: 1  Memory Usage: 66kB
        ->  Seq Scan on cliente c  (cost=0.00..1240.00 rows=832 width=24) (actual time=0.01..11.5 rows=1015 loops=1)
              Filter: ((ciudad)::text = 'Cali'::text)
```

Plan ilustrativo. Cómo se lee:

- El nodo raíz es un **Hash Join**. La entrada que aparece **bajo el nodo `Hash`** (clientes de Cali) es la de **construcción**; la otra (pedidos) es la de **sondeo**.
- `rows=832` (estimadas) frente a `rows=1015` (reales) en `cliente`: estimación razonable.
- `Batches: 1` y `Memory Usage: 66kB`: la tabla hash cupo en memoria (`work_mem`).
- `loops=1`: cada nodo se ejecutó una vez. En un nested loop, la entrada interna muestra `loops=N` y las filas reales son **por bucle**: hay que multiplicar.
- Se leyó la tabla `pedido` completa (1 000 000 de filas) para devolver 20 312. Si esta consulta fuera frecuente, un índice sobre `pedido (cliente_id)` permitiría al optimizador considerar un nested loop desde los 1015 clientes.

### 6.7. Leer un join en un plan de ejecución (Oracle)

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ c.nombre, p.pedido_id, p.total
FROM   cliente c
JOIN   pedido  p ON p.cliente_id = c.cliente_id
WHERE  c.ciudad = 'Cali';

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(format => 'ALLSTATS LAST'));
```

```text
-------------------------------------------------------------------------------------------
| Id  | Operation                    | Name           | Starts | E-Rows | A-Rows | Buffers |
-------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT             |                |      1 |        |  20312 |   15130 |
|   1 |  NESTED LOOPS                |                |      1 |  19850 |  20312 |   15130 |
|   2 |   NESTED LOOPS               |                |      1 |  19850 |  20312 |    3221 |
|*  3 |    TABLE ACCESS FULL         | CLIENTE        |      1 |    832 |   1015 |     410 |
|*  4 |    INDEX RANGE SCAN          | IX_PEDIDO_CLI  |   1015 |     24 |  20312 |    2811 |
|   5 |   TABLE ACCESS BY INDEX ROWID| PEDIDO         |  20312 |     24 |  20312 |   11909 |
-------------------------------------------------------------------------------------------
Predicate Information:
   3 - filter("C"."CIUDAD"='Cali')
   4 - access("P"."CLIENTE_ID"="C"."CLIENTE_ID")
```

Plan ilustrativo. Cómo se lee:

- Dos `NESTED LOOPS` anidados: es la forma de los **nested loops por lotes** de Oracle 12c+.
- `CLIENTE` es la entrada externa (se ejecuta una vez, `Starts = 1`); el índice `IX_PEDIDO_CLI` se recorre **una vez por cliente** (`Starts = 1015`).
- `E-Rows` es la estimación **por ejecución**; `A-Rows` es el total real. Por eso en el paso 4, 24 filas estimadas × 1015 ejecuciones ≈ 24 360 es coherente con 20 312 reales.
- Con el índice disponible, el optimizador eligió nested loops en lugar del hash join del ejemplo anterior: la existencia de índices cambia el algoritmo.

### 6.8. Forzar un algoritmo solo para diagnosticar

```sql
-- PostgreSQL: desincentivar hash joins en la sesión para comparar el costo del plan alternativo
SET enable_hashjoin = off;
EXPLAIN ANALYZE SELECT ...;
RESET enable_hashjoin;
```

```sql
-- Oracle: sugerir el orden y el algoritmo
SELECT /*+ LEADING(c p) USE_HASH(p) */ c.nombre, p.pedido_id
FROM   cliente c JOIN pedido p ON p.cliente_id = c.cliente_id
WHERE  c.ciudad = 'Cali';
```

Sirven para **comprobar** si el optimizador eligió mal (comparando tiempos reales de ambos planes) y para entender por qué. La corrección duradera suele estar en las estadísticas, los índices o el diseño de la consulta, no en dejar fijado el algoritmo.

### 6.9. Producto cartesiano accidental

```sql
-- Falta la condición entre pedido y linea
SELECT p.pedido_id, l.producto_id
FROM   pedido p, linea l, producto pr
WHERE  l.producto_id = pr.producto_id
AND    p.estado = 'PAGADO';
```

Cada pedido pagado se combina con **todas** las líneas de la base. En el plan aparece un `MERGE JOIN CARTESIAN` (Oracle) o un `Nested Loop` sin condición de join (PostgreSQL), con un número de filas desproporcionado. La sintaxis ANSI hace este error mucho más visible, porque cada `JOIN` exige su `ON`.

---

## 7. Enfoque profesional DBA

- **Leer planes de ejecución con soltura:** identificar el orden de join, el algoritmo de cada join, cuál es la entrada externa o de construcción, y comparar filas **estimadas** con **reales** en cada paso. Es la habilidad central de la optimización de consultas.
- **Mantener las estadísticas:** asegurar que `autovacuum`/`ANALYZE` (PostgreSQL) y las tareas automáticas de estadísticas (Oracle) están activos y cubren las tablas que crecen rápido; añadir **estadísticas extendidas** o histogramas cuando los errores de estimación en joins se deben a correlación o sesgo.
- **Diseñar índices pensando en los joins:** índices en las **claves foráneas**, índices compuestos que sirvan a joins con filtros (`(cliente_id, fecha)`), y evaluar si un índice cambia un hash join por un nested loop eficiente.
- **Dimensionar la memoria de trabajo:** `work_mem` y `hash_mem_multiplier` en PostgreSQL considerando el número de conexiones y de operaciones por consulta; `PGA_AGGREGATE_TARGET` y `PGA_AGGREGATE_LIMIT` en Oracle. Vigilar los **spills** a disco (`log_temp_files`, `temp_files` en `pg_stat_database`, `V$SQL_WORKAREA`, `V$TEMPSEG_USAGE`).
- **Proteger el espacio temporal:** límites (`temp_file_limit`), tablespaces temporales dimensionados y monitoreados, y alertas ante `ORA-01652` o archivos temporales enormes.
- **Detectar errores de join en el código:** productos cartesianos, joins externos anulados por filtros en el `WHERE`, `NOT IN` con NULL, `DISTINCT` usado para ocultar duplicados, joins entre columnas de tipos distintos.
- **Revisar el impacto de los límites de búsqueda** en consultas con muchas tablas (`join_collapse_limit`, `geqo_threshold` en PostgreSQL), típicas de ORM y de herramientas de reporting, donde el plan puede cambiar entre ejecuciones.
- **Estabilizar planes críticos** con los mecanismos adecuados de cada motor (SQL Plan Baselines en Oracle; en PostgreSQL, diseño de consulta, estadísticas y, si la organización lo acepta, `pg_hint_plan`), documentando el motivo.
- **Asesorar en migraciones:** traducir la sintaxis `(+)` de Oracle a ANSI, revisar `CROSS APPLY` / `OUTER APPLY` frente a `LATERAL`, y validar que los resultados de los joins externos son idénticos tras la migración.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Filtro sobre la tabla que aporta NULL en el `WHERE` | El join externo se convierte en interno; filas perdidas | Mover el filtro al `ON` |
| `INNER JOIN` después de un `LEFT JOIN` sobre la tabla que aporta NULL | Anula el join externo anterior | Mantener la cadena de joins externos o reestructurar |
| Varias relaciones uno a muchos en la misma consulta agregada | Totales inflados (trampa del abismo) | Agregar por separado y unir los resultados |
| `DISTINCT` para eliminar duplicados de un join | Oculta errores de join; costo extra de ordenación o hash | Corregir la condición o usar semi-join (`EXISTS`) |
| `NOT IN` con subconsulta que puede devolver NULL | Resultado vacío | `NOT EXISTS` |
| `NOT IN` con subconsulta grande en PostgreSQL | No se convierte en anti-join; lentitud extrema | `NOT EXISTS` |
| Columnas de join de tipos distintos | Conversiones implícitas, índices no usados, errores | Mismo tipo en clave foránea y clave referenciada |
| Sintaxis `(+)` de Oracle | Joins externos convertidos en internos por omisión; no portable | Sintaxis ANSI |
| `NATURAL JOIN` | El join cambia al añadir columnas con el mismo nombre | `JOIN ... ON` o `USING` |
| Condición de join ausente | Producto cartesiano, consumo enorme de recursos | Sintaxis ANSI y revisión de planes |
| Estadísticas desactualizadas | Órdenes y algoritmos de join equivocados | Mantenimiento de estadísticas |
| Nested loop con estimación de 1 fila y miles reales | Consultas que pasan de milisegundos a horas | Comparar estimadas y reales; estadísticas extendidas |
| Hash join sin memoria suficiente | Lotes o pasadas a disco, uso de espacio temporal | Ajustar memoria de trabajo de forma controlada |
| `work_mem` alto global con muchas conexiones (PostgreSQL) | Agotamiento de memoria del servidor | Ajustarlo por rol o por sesión para cargas analíticas |
| Consultas con más de 8 o 12 tablas (PostgreSQL) | Planes subóptimos o variables (límites de reordenamiento, GEQO) | Revisar el orden escrito, CTE materializadas o ajuste de límites |
| `IS NOT DISTINCT FROM` en joins grandes (PostgreSQL) | Sin hash join ni índice B-tree | Evitar NULL en claves de join o usar valores centinela |
| Hints fijados en el código (Oracle) | Planes rígidos que empeoran cuando cambian los datos | SQL Plan Management y revisión periódica |
| Partitionwise join desactivado (PostgreSQL) | Joins entre tablas particionadas menos eficientes | Evaluar `enable_partitionwise_join` para cargas analíticas |

---

## 9. Resumen conceptual

- Un **join** combina filas de varias tablas según una condición; conceptualmente es un producto cartesiano filtrado, pero ningún motor lo ejecuta así.
- La **sintaxis ANSI** es la recomendada; el operador `(+)` de Oracle es heredado, propenso a errores y no existe en PostgreSQL.
- En un **join externo**, el `WHERE` se aplica **después** del join: un filtro sobre la tabla que aporta NULL en el `WHERE` lo convierte en interno.
- **NULL nunca empareja** en una condición de igualdad.
- Unir relaciones uno a muchos **multiplica filas**; agregar sobre varias relaciones de este tipo a la vez infla los totales.
- **Semi-join** (`EXISTS`, `IN`) y **anti-join** (`NOT EXISTS`) devuelven filas de un lado según la existencia de correspondencias, sin multiplicarlas; `NOT IN` es peligroso con NULL.
- Los tres algoritmos físicos son **Nested Loop** (pocas filas externas + índice), **Hash Join** (entradas grandes, solo igualdad, necesita memoria) y **Merge Join** (entradas ordenadas).
- PostgreSQL añade **Memoize**, **Parallel Hash Join** y partitionwise join; Oracle añade **nested loops por lotes**, **planes adaptativos**, **filtros Bloom** y **hints**.
- El **orden de los joins** lo decide el optimizador según costos; en PostgreSQL lo limitan `join_collapse_limit` y `geqo_threshold`.
- Todo depende de la **estimación de cardinalidad**: comparar filas estimadas con reales es la técnica de diagnóstico principal.
- El optimizador **reescribe** los joins: convierte externos en internos, elimina joins innecesarios (gracias a las restricciones), desanida subconsultas e inserta predicados.
- Hash joins y ordenaciones consumen **memoria de trabajo** (`work_mem` / PGA) y, si no alcanza, **espacio temporal**.
- `LATERAL` / `CROSS APPLY` permiten que la parte derecha del join dependa de cada fila izquierda ("los N primeros por grupo").
- El DBA lee planes, mantiene estadísticas, diseña índices para los joins, dimensiona memoria y espacio temporal y detecta errores semánticos de join.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Joins Between Tables (tutorial)](https://www.postgresql.org/docs/current/tutorial-join.html)
- [PostgreSQL — Table Expressions: Joined Tables y LATERAL](https://www.postgresql.org/docs/current/queries-table-expressions.html)
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — Controlling the Planner with Explicit JOIN Clauses](https://www.postgresql.org/docs/current/explicit-joins.html)
- [PostgreSQL — Planner/Optimizer (internals)](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [PostgreSQL — Genetic Query Optimizer](https://www.postgresql.org/docs/current/geqo.html)
- [PostgreSQL — Query Planning configuration (`enable_*`, `join_collapse_limit`, `geqo_threshold`)](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — Resource Consumption (`work_mem`, `hash_mem_multiplier`, `temp_file_limit`)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Row Estimation Examples](https://www.postgresql.org/docs/current/row-estimation-examples.html)
- [PostgreSQL — Extended Statistics](https://www.postgresql.org/docs/current/planner-stats.html#PLANNER-STATS-EXTENDED)
- [PostgreSQL — Parallel Joins](https://www.postgresql.org/docs/current/parallel-plans.html#PARALLEL-JOINS)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Joins](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Joins.html)
- [Oracle Database 19c — SQL Language Reference: SELECT (`join_clause`, `cross_outer_apply_clause`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
- [Oracle Database 19c — SQL Tuning Guide: Joins](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/joins.html)
- [Oracle Database 19c — SQL Tuning Guide: Query Transformations](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html)
- [Oracle Database 19c — SQL Tuning Guide: Adaptive Query Optimization](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-optimizer-concepts.html)
- [Oracle Database 19c — SQL Tuning Guide: Reading Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/reading-execution-plans.html)
- [Oracle Database 19c — SQL Tuning Guide: Influencing the Optimizer (hints)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/influencing-the-optimizer.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing SQL Plan Baselines](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-sql-plan-baselines.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning the Program Global Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-program-global-area.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_XPLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html)

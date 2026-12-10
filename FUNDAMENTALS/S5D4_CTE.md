# CTE (Common Table Expressions)

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian las **expresiones de tabla comunes** (*Common Table Expressions*, CTE), introducidas con la cláusula `WITH`: su sintaxis y reglas de alcance, cómo las evalúa cada motor (integración en la consulta frente a materialización), su impacto en los planes de ejecución, la memoria y el espacio temporal, y las capacidades propias de cada motor (CTE que modifican datos en PostgreSQL, funciones PL/SQL en la cláusula `WITH` de Oracle). Las **CTE recursivas** se presentan aquí solo en su estructura básica; su desarrollo completo corresponde a la Semana 6 (consultas recursivas). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Se apoya en [S5D1](S5D1_JOIN_AVANZADOS.md) (joins), [S5D2](S5D2_SUBCONSULTAS.md) (subconsultas, fusión de vistas e inserción de predicados) y [S5D3](S5D3_EXISTS_OPERADORES.md) (operadores).

---

## 1. Introducción

Una **CTE** es una **consulta con nombre**, definida al principio de una sentencia mediante la cláusula `WITH`, que puede usarse como si fuera una tabla en el resto de esa sentencia:

```sql
WITH ventas_por_region AS (
    SELECT region, SUM(total) AS total
    FROM   venta
    GROUP  BY region
)
SELECT region, total
FROM   ventas_por_region
WHERE  total > 1000000;
```

La CTE `ventas_por_region` existe **solo durante la ejecución de esa sentencia**: no se guarda en el diccionario de datos (a diferencia de una vista) ni ocupa espacio permanente (a diferencia de una tabla temporal).

El estándar SQL incorporó la cláusula `WITH` en SQL:1999. **Oracle** la admite desde la versión 9i con el nombre de **cláusula de factorización de subconsultas** (*subquery factoring clause*), y las formas recursivas desde 11g Release 2. **PostgreSQL** la admite desde la versión 8.4, incluidas las recursivas.

Las CTE resuelven tres problemas:

- **Legibilidad:** una consulta compleja con varias subconsultas anidadas se convierte en una secuencia de pasos con nombre, que se leen de arriba abajo.
- **Reutilización dentro de la sentencia:** un mismo resultado intermedio puede referenciarse varias veces sin repetir su definición.
- **Recursión:** las CTE recursivas permiten recorrer jerarquías y grafos (Semana 6).

Para un DBA, las CTE son importantes porque su **forma de evaluación** cambia el rendimiento de manera radical:

- Durante muchos años, en PostgreSQL toda CTE era una **barrera de optimización** (se calculaba completa por separado); desde la versión 12, se integra en la consulta en la mayoría de los casos. El mismo código puede tener planes muy distintos según la versión del motor.
- Una CTE **materializada** se guarda en memoria o en **espacio temporal** y no lleva índices, lo que puede ser una gran mejora o un gran problema según el caso.
- Las CTE son la construcción preferida de muchos desarrolladores y herramientas para escribir SQL complejo, por lo que aparecen constantemente en las consultas que el DBA debe diagnosticar.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis general

```sql
WITH
    nombre_1 [(columna_a, columna_b, ...)] AS ( consulta_1 ),
    nombre_2 [(columna_c, ...)]            AS ( consulta_2 )
SELECT ...
FROM   nombre_1
JOIN   nombre_2 ON ...;
```

Elementos:

- **Nombre:** identificador de la CTE dentro de la sentencia.
- **Lista de columnas** (opcional): renombra las columnas de la consulta interna. Si se omite, se usan los nombres (o alias) de la lista del `SELECT` interno; las expresiones calculadas deben tener alias.
- **Consulta interna:** cualquier `SELECT` válido (y, en PostgreSQL, también `INSERT`, `UPDATE`, `DELETE` o `MERGE` con `RETURNING`; ver sección 5.1).
- **Consulta principal:** la sentencia que sigue a la lista de CTE y que las utiliza.

Varias CTE se separan con **comas**, con una sola palabra `WITH` al principio.

### 2.2. Reglas de alcance

- Una CTE es visible para la **consulta principal** y para las **CTE definidas después** de ella en la misma cláusula `WITH`. Así se construyen cadenas de pasos:

```sql
WITH
  pedidos_2026 AS (SELECT * FROM pedido WHERE fecha >= DATE '2026-01-01'),
  por_cliente  AS (SELECT cliente_id, SUM(total) AS total FROM pedidos_2026 GROUP BY cliente_id),
  top_clientes AS (SELECT * FROM por_cliente WHERE total > 50000)
SELECT c.nombre, t.total
FROM   top_clientes t
JOIN   cliente c ON c.cliente_id = t.cliente_id;
```

- Una CTE **no** puede referenciar a otra definida **después** de ella (salvo en las CTE recursivas, que se referencian a sí mismas).
- Una CTE puede **ocultar** una tabla real con el mismo nombre: si se define `WITH pedido AS (...)`, dentro de la sentencia `pedido` se refiere a la CTE, no a la tabla. Conviene evitar nombres que coincidan con tablas existentes.
- Las CTE pueden aparecer también **dentro de subconsultas**; en ese caso solo son visibles dentro de esa subconsulta.

### 2.3. CTE frente a otras construcciones

| Construcción | Vida | Dónde se define | Estadísticas e índices | Uso típico |
| --- | --- | --- | --- | --- |
| **Tabla derivada** / vista en línea | Una sentencia | En el `FROM`, en el lugar donde se usa | No (salvo las de las tablas base) | Resultado intermedio usado una vez |
| **CTE** | Una sentencia | Al principio, con nombre | No propias; puede materializarse | Resultados intermedios con nombre, reutilizados o encadenados |
| **Vista** | Permanente (diccionario) | `CREATE VIEW` | No (salvo las de las tablas base) | Lógica reutilizable entre muchas consultas y usuarios; seguridad |
| **Vista materializada** | Permanente, con datos | `CREATE MATERIALIZED VIEW` | Sí (es una tabla) | Resultados costosos consultados con frecuencia (Semana 6) |
| **Tabla temporal** | Sesión o transacción | `CREATE TEMPORARY TABLE` (PostgreSQL), `CREATE GLOBAL/PRIVATE TEMPORARY TABLE` (Oracle) | Sí: admite índices y estadísticas | Resultados intermedios grandes reutilizados en **varias** sentencias |

Una CTE no materializada es, para el optimizador, prácticamente lo mismo que una **tabla derivada**: la diferencia es de escritura. Una CTE materializada se parece a una **tabla temporal sin índices** que solo vive durante la sentencia.

### 2.4. Integración frente a materialización: la decisión central

Ante cada CTE, el motor tiene dos estrategias:

- **Integrarla** (*inline*, *merge*): sustituir cada referencia a la CTE por su definición, como si se hubiera escrito una tabla derivada, y optimizar la consulta completa. El optimizador puede reordenar joins, insertar filtros de la consulta principal dentro de la CTE y usar los índices de las tablas base.
- **Materializarla** (*materialize*): calcular la CTE **una vez**, guardar su resultado en una estructura temporal y leer ese resultado en cada referencia.

| Aspecto | Integrada | Materializada |
| --- | --- | --- |
| Cuántas veces se calcula | Una por cada referencia | Una sola vez |
| Filtros de la consulta principal | Pueden insertarse dentro y usar índices | Se aplican **después**, sobre el resultado completo |
| Índices | Los de las tablas base | **Ninguno** sobre el resultado materializado |
| Estadísticas | Las de las tablas base | Estimaciones derivadas de la consulta interna |
| Memoria / espacio temporal | El de la consulta normal | El resultado completo debe guardarse |
| Funciones volátiles | Pueden evaluarse más o menos veces de lo previsto | Se evalúan exactamente una vez por fila |
| Adecuada cuando | Se referencia una vez, o los filtros externos son muy selectivos | Se referencia varias veces y es costosa, o se quiere aislar su optimización |

Ninguna estrategia es siempre mejor. Ambos motores deciden automáticamente, y ambos ofrecen formas de forzar una u otra.

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL

#### Evolución del comportamiento

- **Hasta la versión 11:** **todas** las CTE se materializaban. Eran una **barrera de optimización** (*optimization fence*): los filtros de la consulta principal nunca entraban en la CTE. Muchos desarrolladores las usaban deliberadamente para controlar el plan.
- **Desde la versión 12:** una CTE se **integra automáticamente** si cumple todas estas condiciones:
  - No es recursiva.
  - Es un `SELECT` sin efectos secundarios (no contiene funciones **volátiles** ni es una sentencia que modifica datos).
  - Se referencia **una sola vez** en la consulta.
  
  En caso contrario, se materializa.
- Se puede forzar la decisión con las palabras clave del estándar extendido por PostgreSQL:
  - `WITH nombre AS MATERIALIZED (...)`: siempre materializar.
  - `WITH nombre AS NOT MATERIALIZED (...)`: integrar aunque se referencie varias veces (cada referencia se calcula por separado). No se puede integrar una CTE recursiva ni una que modifique datos.

#### Componentes de ejecución

- Una CTE materializada se planifica como un **subplan** independiente y aparece en el plan como `CTE nombre`, y cada lectura de ella como un nodo **`CTE Scan on nombre`**.
- El resultado se guarda en un **tuplestore**: una estructura en memoria que, si supera `work_mem`, se **desborda a archivos temporales** en disco.
- La CTE se calcula **bajo demanda**: las filas se producen a medida que la consulta principal las pide. Si la consulta principal solo necesita las primeras filas (por ejemplo, con `LIMIT`), la CTE puede no calcularse completa.
- Las CTE de tipo `SELECT` **no referenciadas** en la consulta principal **no se ejecutan**.
- Las estimaciones sobre una CTE materializada se derivan de la consulta interna; desde la versión 17, el planificador aprovecha además las **estadísticas de columna** y el **orden** de las filas de las CTE materializadas para mejorar las estimaciones de la consulta principal.

### 3.2. Oracle Database

#### Decisión del optimizador

- Oracle llama a las CTE **subconsultas factorizadas** (*factored subqueries*).
- Por defecto, una CTE referenciada **una vez** se trata como una **vista en línea** y se integra con las transformaciones habituales (fusión de vistas, inserción de predicados; ver [S5D2](S5D2_SUBCONSULTAS.md)).
- Una CTE referenciada **más de una vez** puede **materializarse** en una **tabla temporal de duración de cursor** (*cursor-duration temporary table*): una tabla temporal interna, creada automáticamente en el tablespace temporal, que existe solo mientras se ejecuta la sentencia. La decisión se toma por costo.
- Los hints **`MATERIALIZE`** e **`INLINE`**, colocados dentro de la CTE, fuerzan una u otra estrategia. Son de uso muy extendido, aunque históricamente **no figuran en la documentación oficial** de hints; su uso en producción debe documentarse como tal.

#### Componentes de ejecución

En el plan, una CTE materializada aparece como:

```text
TEMP TABLE TRANSFORMATION
  LOAD AS SELECT (CURSOR DURATION MEMORY)   SYS_TEMP_0FD9D6612_xxxxxx
    ...consulta de la CTE...
  ...consulta principal...
    TABLE ACCESS FULL   SYS_TEMP_0FD9D6612_xxxxxx
```

- **`TEMP TABLE TRANSFORMATION`**: indica que la sentencia usa una o más CTE materializadas.
- **`LOAD AS SELECT`**: carga el resultado de la CTE en la tabla temporal interna (`SYS_TEMP_...`), con una inserción de ruta directa. Desde 12c, `CURSOR DURATION MEMORY` indica que se intenta mantener en memoria y solo se escribe en el tablespace temporal si no cabe.
- Las lecturas posteriores aparecen como `TABLE ACCESS FULL` sobre esa tabla temporal: **no tiene índices**.

### 3.3. Diferencias de sintaxis y capacidades

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Nombre en la documentación | *WITH Queries (Common Table Expressions)* | *Subquery factoring clause* |
| Lista de columnas `nombre (c1, c2)` | Sí | Sí (desde 11g R2) |
| Control de materialización | `MATERIALIZED` / `NOT MATERIALIZED` (estándar de la sintaxis de PostgreSQL) | Hints `MATERIALIZE` / `INLINE` (no documentados oficialmente) |
| CTE recursivas | `WITH RECURSIVE` (palabra obligatoria) | `WITH` sin `RECURSIVE`; detectadas por la autorreferencia (desde 11g R2). Además, `CONNECT BY` propietario |
| `SEARCH` / `CYCLE` del estándar (recursivas) | Desde la versión 14 | Sí, desde 11g R2 |
| CTE que modifican datos | **Sí**: `INSERT`, `UPDATE`, `DELETE` (y `MERGE` desde la 17) con `RETURNING` dentro de `WITH` | **No** |
| `WITH` antes de `INSERT`/`UPDATE`/`DELETE` | Sí: `WITH ... INSERT INTO ...` | `INSERT INTO t WITH ... SELECT ...` (el `WITH` va en el `SELECT`); en `UPDATE` y `DELETE`, dentro de subconsultas |
| Funciones definidas en la cláusula `WITH` | No | **Sí**: `WITH FUNCTION` / `WITH PROCEDURE` en PL/SQL (desde 12c) |

---

## 4. Funcionamiento interno

### 4.1. Una CTE referenciada una vez

```sql
WITH pedidos_pagados AS (
    SELECT pedido_id, cliente_id, total
    FROM   pedido
    WHERE  estado = 'PAGADO'
)
SELECT *
FROM   pedidos_pagados
WHERE  cliente_id = 4711;
```

**PostgreSQL 12+ y Oracle:** la CTE se integra. El optimizador trabaja sobre la consulta equivalente:

```sql
SELECT pedido_id, cliente_id, total
FROM   pedido
WHERE  estado = 'PAGADO' AND cliente_id = 4711;
```

y puede usar un índice sobre `pedido (cliente_id)`, leyendo solo los pedidos de ese cliente.

**PostgreSQL 11 o anterior (o con `MATERIALIZED`):**

1. Se calculan **todos** los pedidos pagados de la tabla (quizás millones) y se guardan en el tuplestore.
2. Se recorre ese resultado buscando los del cliente 4711, sin índice.

El resultado es el mismo; el trabajo puede ser miles de veces mayor. Este es el caso típico de **regresión o mejora de rendimiento al actualizar** de PostgreSQL 11 a 12 o superior.

### 4.2. Una CTE referenciada varias veces

```sql
WITH resumen AS (
    SELECT cliente_id, SUM(total) AS total
    FROM   pedido
    GROUP  BY cliente_id
)
SELECT r.cliente_id, r.total
FROM   resumen r
WHERE  r.total > (SELECT AVG(total) FROM resumen);
```

`resumen` se usa dos veces: en el `FROM` y en la subconsulta.

- **PostgreSQL:** la materializa (más de una referencia). Calcula el agregado **una vez**, lo guarda y lo lee dos veces (dos `CTE Scan`). Con `NOT MATERIALIZED`, calcularía el agregado **dos veces**, recorriendo la tabla `pedido` en cada una.
- **Oracle:** decide por costo; si materializa, aparece `TEMP TABLE TRANSFORMATION` con un `LOAD AS SELECT` y dos lecturas de la tabla temporal.

Materializar es ventajoso aquí: el agregado es costoso y el resultado (una fila por cliente) es mucho más pequeño que la tabla base.

### 4.3. El costo de materializar

Materializar una CTE implica:

1. **Ejecutar** su consulta completa (o hasta donde la consulta principal lo pida, en PostgreSQL).
2. **Escribir** cada fila en la estructura temporal: memoria y, si no cabe, disco (archivos temporales en PostgreSQL; tablespace temporal en Oracle).
3. **Leer** esas filas en cada referencia, siempre con un recorrido completo, sin índices.
4. **Estimar** las filas que salen de la CTE sin estadísticas propias, lo que puede desviar el plan de la consulta principal.

Materializar es perjudicial cuando la CTE es **grande** y la consulta principal solo necesita **una pequeña parte** de ella (que un índice habría encontrado directamente), o cuando se une con otras tablas por columnas que, en la tabla base, sí tenían índice.

### 4.4. Inserción de predicados en una CTE integrada

Cuando una CTE se integra, los filtros de la consulta principal se tratan como en cualquier tabla derivada (ver [S5D2](S5D2_SUBCONSULTAS.md), sección 4.5):

- Los filtros sobre columnas que existen en las tablas base se **insertan** dentro de la CTE.
- Los filtros sobre columnas de **agrupación** pueden insertarse antes del `GROUP BY`.
- Los filtros sobre **agregados** o sobre resultados de **funciones de ventana** no pueden insertarse: solo existen después de calcularse.

Una CTE integrada que contiene `LIMIT`, `DISTINCT`, agregados o funciones de ventana sigue teniendo las mismas limitaciones que una tabla derivada con esos elementos: no se fusiona completamente, aunque puede recibir algunos predicados.

### 4.5. CTE y funciones volátiles (PostgreSQL)

Una función **volátil** puede devolver un resultado distinto en cada llamada o tener efectos secundarios (`random()`, `nextval()`, `clock_timestamp()`, funciones de usuario declaradas `VOLATILE`, que es el valor por defecto). PostgreSQL **no integra** una CTE que contenga funciones volátiles, para garantizar que se evalúen **una vez por fila de la CTE**:

```sql
WITH muestra AS (
    SELECT cliente_id, random() AS r FROM cliente
)
SELECT * FROM muestra WHERE r < 0.01;
```

Si se integrara, el optimizador podría evaluar `random()` en un orden o un número de veces distintos. Al materializarse, cada fila recibe un único valor aleatorio, y el filtro se aplica sobre ese valor.

Consecuencia práctica: una función de usuario que **realmente** es inmutable o estable, pero no se declaró como tal (`IMMUTABLE` / `STABLE`), **impide** la integración de las CTE que la usan y otras optimizaciones. Declarar correctamente la volatilidad de las funciones es responsabilidad del desarrollo, y el DBA debe verificarlo.

### 4.6. Orden de evaluación

Una CTE **no garantiza** el orden en que se calculan sus filas ni el orden del resultado:

- Un `ORDER BY` dentro de una CTE **no** garantiza el orden de la consulta principal. El único `ORDER BY` que determina el orden del resultado es el de la consulta principal.
- En PostgreSQL, si la CTE materializada tiene `ORDER BY`, el resultado materializado sí está ordenado, y desde la versión 17 el planificador puede aprovechar ese orden; pero depender de ello para el resultado final es incorrecto.
- Las CTE no se ejecutan necesariamente en el orden en que se escriben; se calculan cuando la consulta principal las necesita (salvo las que modifican datos en PostgreSQL, que se ejecutan siempre; ver 5.1).

### 4.7. Estructura de una CTE recursiva

Una **CTE recursiva** se referencia a sí misma. Tiene dos partes unidas por `UNION ALL` (o `UNION`):

```sql
WITH RECURSIVE subordinados (empleado_id, jefe_id, nivel) AS (   -- Oracle: WITH sin RECURSIVE
    -- Miembro ancla: punto de partida
    SELECT empleado_id, jefe_id, 1
    FROM   empleado
    WHERE  empleado_id = 100
    UNION ALL
    -- Miembro recursivo: se une con el resultado de la iteración anterior
    SELECT e.empleado_id, e.jefe_id, s.nivel + 1
    FROM   empleado e
    JOIN   subordinados s ON e.jefe_id = s.empleado_id
)
SELECT * FROM subordinados;
```

Evaluación conceptual (iterativa, no realmente recursiva):

1. Se ejecuta el **miembro ancla**; sus filas forman el resultado inicial y la **tabla de trabajo**.
2. Se ejecuta el **miembro recursivo** usando **solo** las filas de la tabla de trabajo (las de la iteración anterior).
3. Las filas nuevas se añaden al resultado y pasan a ser la nueva tabla de trabajo.
4. Se repite hasta que una iteración no produce filas.

Diferencias de sintaxis: PostgreSQL exige `WITH RECURSIVE`; Oracle usa `WITH` y exige la **lista de columnas**. Los ciclos (datos que se referencian circularmente), el control de profundidad, las cláusulas `SEARCH` y `CYCLE` y la alternativa `CONNECT BY` de Oracle se desarrollan en la Semana 6. Una CTE recursiva **siempre se materializa** en ambos motores (en PostgreSQL, en el plan aparece como `Recursive Union` con un `WorkTable Scan`).

---

## 5. Conceptos técnicos importantes

### 5.1. CTE que modifican datos (PostgreSQL)

PostgreSQL permite usar sentencias `INSERT`, `UPDATE`, `DELETE` y, desde la versión 17, `MERGE` **dentro** de la cláusula `WITH`, normalmente con `RETURNING` para pasar las filas afectadas a la consulta siguiente:

```sql
WITH movidos AS (
    DELETE FROM pedido
    WHERE  fecha < DATE '2020-01-01'
    RETURNING *
)
INSERT INTO pedido_historico
SELECT * FROM movidos;
```

Mueve los pedidos antiguos a la tabla histórica en **una sola sentencia atómica**: o se mueven todos, o ninguno.

Reglas de ejecución que el DBA debe conocer:

- Las CTE que modifican datos se ejecutan **siempre y exactamente una vez**, aunque la consulta principal no las use o no lea todas sus filas.
- **Todas** las partes de la sentencia (las CTE y la consulta principal) trabajan con la **misma instantánea** de los datos: **no ven** los cambios que hacen las otras partes. La única forma de comunicar resultados entre ellas es `RETURNING`.
- El orden en que se aplican las modificaciones entre las distintas CTE **no está definido**. Modificar la **misma fila** en dos partes de la misma sentencia produce resultados impredecibles y debe evitarse.
- Una CTE que modifica datos solo puede estar en el nivel superior de la sentencia, no dentro de una subconsulta.

Oracle **no** admite DML dentro de `WITH`. Los patrones equivalentes se implementan con varias sentencias en una transacción, con `MERGE`, con `INSERT ALL` (inserción multitabla) o con PL/SQL (`RETURNING ... BULK COLLECT INTO`).

### 5.2. Funciones PL/SQL en la cláusula `WITH` (Oracle)

Desde Oracle 12c, la cláusula `WITH` puede declarar **funciones y procedimientos PL/SQL** que solo existen durante la sentencia:

```sql
WITH
  FUNCTION enmascarar(p_texto VARCHAR2) RETURN VARCHAR2 IS
  BEGIN
    RETURN SUBSTR(p_texto, 1, 2) || RPAD('*', LENGTH(p_texto) - 2, '*');
  END;
SELECT cliente_id, enmascarar(documento) AS documento
FROM   cliente;
/
```

Ventajas: no requiere crear un objeto permanente ni privilegios de `CREATE PROCEDURE`, y reduce el costo de los cambios de contexto entre los motores SQL y PL/SQL respecto a una función almacenada normal (para funciones almacenadas existe además `PRAGMA UDF`). En SQL\*Plus y SQLcl, la sentencia debe terminar con `/`, porque el punto y coma pertenece al bloque PL/SQL. PostgreSQL no tiene un equivalente; se usan funciones normales o expresiones en línea.

### 5.3. Estimaciones de cardinalidad y CTE materializadas

Una CTE materializada se comporta para el optimizador como una tabla **sin estadísticas recogidas**: estima cuántas filas tendrá a partir de la consulta interna. Si esa estimación es mala (por ejemplo, un `GROUP BY` sobre columnas correlacionadas), el error se **propaga** a todos los joins de la consulta principal que usan la CTE (ver [S5D1](S5D1_JOIN_AVANZADOS.md), sección 4.4).

- **Oracle** puede aplicar **muestreo dinámico** (*dynamic sampling* / *dynamic statistics*) sobre la tabla temporal o reutilizar información de ejecuciones anteriores (*statistics feedback*), lo que mitiga parcialmente el problema.
- **PostgreSQL** 17 aprovecha las estadísticas de columna de la consulta interna; en versiones anteriores, las estimaciones sobre columnas de una CTE materializada son muy aproximadas.

Si una CTE materializada produce planes malos de forma sistemática, las alternativas son integrarla (para que el optimizador vea las tablas base) o usar una **tabla temporal** con estadísticas recogidas (`ANALYZE` en PostgreSQL; `DBMS_STATS` u *online statistics gathering* en Oracle) cuando el resultado se usa en varias sentencias.

### 5.4. CTE en sentencias DML

| Uso | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Origen de un `INSERT` | `WITH x AS (...) INSERT INTO t SELECT * FROM x;` | `INSERT INTO t WITH x AS (...) SELECT * FROM x;` |
| Filtro de un `UPDATE` / `DELETE` | `WITH x AS (...) UPDATE t SET ... FROM x WHERE ...;` | `WITH` dentro de la subconsulta: `UPDATE t SET ... WHERE id IN (WITH x AS (...) SELECT id FROM x);` |
| `CREATE TABLE ... AS` | `CREATE TABLE t AS WITH x AS (...) SELECT * FROM x;` | Igual |
| Vistas | `CREATE VIEW v AS WITH x AS (...) SELECT ...;` | Igual |

### 5.5. Legibilidad frente a rendimiento

Las CTE se recomiendan a menudo **por legibilidad**, y en los motores modernos esa recomendación es válida porque, si la CTE se integra, el plan es el mismo que el de la consulta escrita sin ella. Pero hay que recordar:

- Que la CTE se integre depende del **número de referencias**, de las **funciones** usadas y de la **versión** del motor.
- Una consulta dividida en diez CTE encadenadas **no** se ejecuta "paso a paso": el optimizador la ve como una sola consulta (si integra) o como varios bloques materializados (si no).
- Las CTE **no** son una herramienta de **depuración** dentro de la ejecución: no se puede inspeccionar el resultado intermedio sin ejecutar la CTE por separado.

### 5.6. CTE frente a tablas temporales para procesos de varios pasos

| Criterio | CTE | Tabla temporal |
| --- | --- | --- |
| Alcance | Una sentencia | Varias sentencias de la sesión o transacción |
| Índices | No | Sí |
| Estadísticas | No propias | Sí (recogiéndolas) |
| Costo de DDL | Ninguno | Creación (en PostgreSQL, entradas en el catálogo en cada creación; en Oracle, las tablas temporales globales se crean una vez) |
| Visibilidad para el optimizador | Total si se integra | Solo como una tabla más |
| Uso típico | Consultas complejas, informes, transformaciones de una sentencia | Procesos ETL, cargas por etapas, resultados reutilizados muchas veces |

En PostgreSQL, crear y eliminar tablas temporales con mucha frecuencia (por ejemplo, en cada llamada de una función) **hincha los catálogos del sistema** (`pg_class`, `pg_attribute`); para resultados de una sola sentencia, una CTE es preferible. En Oracle, las **tablas temporales globales** se crean una vez y cada sesión ve solo sus propios datos; desde 18c existen también las **tablas temporales privadas**, que se crean en memoria para la sesión.

---

## 6. Ejemplos ilustrativos

### 6.1. Consulta en pasos con nombre

```sql
-- Clientes cuyo gasto de 2026 supera en un 50 % su gasto de 2025
WITH
  gasto_anual AS (
      SELECT cliente_id,
             EXTRACT(YEAR FROM fecha) AS anio,
             SUM(total)               AS gasto
      FROM   pedido
      WHERE  fecha >= DATE '2025-01-01' AND fecha < DATE '2027-01-01'
      GROUP  BY cliente_id, EXTRACT(YEAR FROM fecha)
  ),
  comparacion AS (
      SELECT a.cliente_id,
             a.gasto AS gasto_2025,
             b.gasto AS gasto_2026
      FROM   gasto_anual a
      JOIN   gasto_anual b ON b.cliente_id = a.cliente_id
      WHERE  a.anio = 2025 AND b.anio = 2026
  )
SELECT c.nombre, x.gasto_2025, x.gasto_2026
FROM   comparacion x
JOIN   cliente c ON c.cliente_id = x.cliente_id
WHERE  x.gasto_2026 > x.gasto_2025 * 1.5
ORDER  BY x.gasto_2026 DESC;
```

`gasto_anual` se referencia **dos veces** en `comparacion`: en PostgreSQL se materializa (un solo recorrido de `pedido`); en Oracle, el optimizador decide por costo. La misma consulta con subconsultas anidadas repetiría la definición del agregado y sería mucho menos legible.

### 6.2. Plan con CTE integrada frente a materializada (PostgreSQL)

```sql
EXPLAIN ANALYZE
WITH pagados AS (SELECT * FROM pedido WHERE estado = 'PAGADO')
SELECT * FROM pagados WHERE cliente_id = 4711;
```

```text
-- PostgreSQL 12+ (integrada)
Index Scan using ix_pedido_cliente on pedido  (actual rows=12 loops=1)
  Index Cond: (cliente_id = 4711)
  Filter: (estado = 'PAGADO')
```

```sql
EXPLAIN ANALYZE
WITH pagados AS MATERIALIZED (SELECT * FROM pedido WHERE estado = 'PAGADO')
SELECT * FROM pagados WHERE cliente_id = 4711;
```

```text
-- Materializada (o PostgreSQL 11 y anteriores)
CTE Scan on pagados  (actual rows=12 loops=1)
  Filter: (cliente_id = 4711)
  Rows Removed by Filter: 612388
  CTE pagados
    ->  Seq Scan on pedido  (actual rows=612400 loops=1)
          Filter: (estado = 'PAGADO')
```

Planes ilustrativos. En el segundo, se calcularon y guardaron 612 400 filas para devolver 12. La diferencia la decide una sola palabra o la versión del motor.

### 6.3. Materialización intencionada (PostgreSQL)

```sql
-- Una CTE costosa que se usa tres veces
WITH metricas AS MATERIALIZED (
    SELECT producto_id,
           SUM(cantidad)              AS unidades,
           SUM(cantidad * precio)     AS ingresos
    FROM   linea
    GROUP  BY producto_id
)
SELECT 'Top unidades' AS criterio, producto_id FROM (SELECT producto_id FROM metricas ORDER BY unidades DESC LIMIT 10) a
UNION ALL
SELECT 'Top ingresos', producto_id FROM (SELECT producto_id FROM metricas ORDER BY ingresos DESC LIMIT 10) b
UNION ALL
SELECT 'Sin ventas',   p.producto_id FROM producto p
WHERE  NOT EXISTS (SELECT 1 FROM metricas m WHERE m.producto_id = p.producto_id);
```

Aquí `MATERIALIZED` documenta la intención y coincide con la decisión automática (más de una referencia). El agregado sobre `linea` se calcula una vez.

### 6.4. CTE materializada en Oracle

```sql
WITH resumen AS (
    SELECT /*+ MATERIALIZE */ cliente_id, SUM(total) AS total
    FROM   pedido
    GROUP  BY cliente_id
)
SELECT r.cliente_id, r.total
FROM   resumen r
WHERE  r.total > (SELECT AVG(total) FROM resumen);
```

```text
--------------------------------------------------------------------------------
| Id | Operation                                | Name                        |
--------------------------------------------------------------------------------
|  0 | SELECT STATEMENT                         |                             |
|  1 |  TEMP TABLE TRANSFORMATION               |                             |
|  2 |   LOAD AS SELECT (CURSOR DURATION MEMORY)| SYS_TEMP_0FD9D6620_3A1B2C   |
|  3 |    HASH GROUP BY                         |                             |
|  4 |     TABLE ACCESS FULL                    | PEDIDO                      |
|* 5 |   VIEW                                   |                             |
|  6 |    TABLE ACCESS FULL                     | SYS_TEMP_0FD9D6620_3A1B2C   |
|  7 |     SORT AGGREGATE                       |                             |
|  8 |      VIEW                                |                             |
|  9 |       TABLE ACCESS FULL                  | SYS_TEMP_0FD9D6620_3A1B2C   |
--------------------------------------------------------------------------------
```

Plan ilustrativo. `PEDIDO` se lee una vez (paso 4); el resultado agregado se carga en la tabla temporal `SYS_TEMP_...` (paso 2) y se lee dos veces (pasos 6 y 9). Con el hint `INLINE`, no aparecería `TEMP TABLE TRANSFORMATION` y el agregado se calcularía dos veces.

### 6.5. Archivado atómico con CTE que modifican datos (PostgreSQL)

```sql
WITH
  archivados AS (
      DELETE FROM sesion_web
      WHERE  fin < now() - INTERVAL '90 days'
      RETURNING *
  ),
  insertados AS (
      INSERT INTO sesion_web_historico
      SELECT * FROM archivados
      RETURNING 1
  )
SELECT count(*) AS filas_archivadas FROM insertados;
```

Una sola sentencia borra las sesiones antiguas, las inserta en el histórico y devuelve cuántas se movieron. Si falla la inserción (por ejemplo, por una restricción), el borrado también se revierte. Para volúmenes grandes, sigue siendo recomendable hacerlo **por lotes** (ver [S4D3](S4D3_DDL_DML.md), sección 6.8), limitando el `DELETE` con una subconsulta sobre los `ctid` o las claves.

### 6.6. `INSERT` con CTE en ambos motores

```sql
-- PostgreSQL: WITH antes del INSERT
WITH nuevos AS (
    SELECT cliente_id, SUM(total) AS total
    FROM   pedido
    WHERE  fecha >= DATE '2026-12-01'
    GROUP  BY cliente_id
)
INSERT INTO resumen_mensual (cliente_id, mes, total)
SELECT cliente_id, DATE '2026-12-01', total FROM nuevos;
```

```sql
-- Oracle: WITH dentro del SELECT del INSERT
INSERT INTO resumen_mensual (cliente_id, mes, total)
WITH nuevos AS (
    SELECT cliente_id, SUM(total) AS total
    FROM   pedido
    WHERE  fecha >= DATE '2026-12-01'
    GROUP  BY cliente_id
)
SELECT cliente_id, DATE '2026-12-01', total FROM nuevos;
```

La posición de la cláusula `WITH` es una de las diferencias de sintaxis que más fallos produce al portar scripts entre motores.

### 6.7. Vista previa de una CTE recursiva: serie de fechas

```sql
-- Oracle: generar los días de diciembre de 2026 (sin la palabra RECURSIVE)
WITH dias (dia) AS (
    SELECT DATE '2026-12-01' FROM dual
    UNION ALL
    SELECT dia + 1 FROM dias WHERE dia < DATE '2026-12-31'
)
SELECT dia FROM dias;
```

```sql
-- PostgreSQL: con WITH RECURSIVE (aunque aquí lo idiomático es generate_series)
WITH RECURSIVE dias (dia) AS (
    SELECT DATE '2026-12-01'
    UNION ALL
    SELECT (dia + 1)::date FROM dias WHERE dia < DATE '2026-12-31'
)
SELECT dia FROM dias;

SELECT generate_series(DATE '2026-12-01', DATE '2026-12-31', INTERVAL '1 day')::date AS dia;
```

La condición `WHERE dia < ...` del miembro recursivo es la que **termina** la recursión: sin ella, la consulta no acabaría nunca (o hasta agotar recursos). Las consultas recursivas sobre jerarquías y grafos se estudian en la Semana 6.

---

## 7. Enfoque profesional DBA

- **Saber cómo evalúa cada versión del motor las CTE:** en PostgreSQL, la diferencia entre versiones anteriores y posteriores a la 12 es una causa conocida de cambios de rendimiento en actualizaciones; antes de actualizar, conviene identificar las consultas críticas con CTE y comparar sus planes.
- **Reconocer la materialización en los planes:** `CTE Scan` y `CTE nombre` en PostgreSQL; `TEMP TABLE TRANSFORMATION`, `LOAD AS SELECT` y tablas `SYS_TEMP_...` en Oracle. Comparar las filas producidas por la CTE con las que finalmente usa la consulta principal.
- **Usar `MATERIALIZED` / `NOT MATERIALIZED` (PostgreSQL) y los hints `MATERIALIZE` / `INLINE` (Oracle)** solo tras medir, documentando el motivo, porque una decisión correcta hoy puede dejar de serlo cuando cambien los volúmenes.
- **Vigilar el espacio temporal:** las CTE materializadas grandes generan archivos temporales (`log_temp_files`, `temp_files` y `temp_bytes` en `pg_stat_database`) y uso del tablespace temporal en Oracle (`V$TEMPSEG_USAGE`).
- **Revisar la volatilidad de las funciones** en PostgreSQL: funciones de usuario que deberían ser `STABLE` o `IMMUTABLE` y quedaron como `VOLATILE` impiden integrar las CTE y otras optimizaciones.
- **Gobernar las CTE que modifican datos** en PostgreSQL: son potentes para movimientos atómicos, pero ejecutan siempre, comparten instantánea y no deben modificar la misma fila dos veces. Revisarlas como cualquier DML masivo (volumen, bloqueos, WAL generado).
- **Elegir la herramienta adecuada para procesos de varios pasos:** CTE para una sentencia; tablas temporales (con índices y estadísticas) para resultados reutilizados en varias sentencias; vistas materializadas para resultados costosos consultados a menudo.
- **Asesorar en migraciones:** posición del `WITH` en el DML, ausencia de DML en `WITH` en Oracle, palabra `RECURSIVE`, hints frente a `MATERIALIZED`, y funciones `WITH FUNCTION` de Oracle sin equivalente en PostgreSQL.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Código escrito para PostgreSQL 11 o anterior que usa CTE como barrera | Al actualizar, la CTE se integra y el plan cambia | Revisar planes; usar `MATERIALIZED` si la barrera era intencionada |
| CTE grande materializada y filtrada después | Cálculo y almacenamiento de millones de filas innecesarias | Integrarla para que los filtros entren y usen índices |
| `NOT MATERIALIZED` en una CTE referenciada varias veces | El cálculo costoso se repite en cada referencia | Medir; materializar si la CTE es costosa |
| CTE materializada unida a tablas grandes | Sin índices ni estadísticas: joins por hash o nested loops mal estimados | Integrar, o usar tabla temporal indexada si se reutiliza en varias sentencias |
| Funciones de usuario `VOLATILE` por omisión (PostgreSQL) | Impiden la integración y otras optimizaciones | Declarar `STABLE` / `IMMUTABLE` cuando corresponda |
| `ORDER BY` dentro de una CTE | Falsa suposición de que el resultado final sale ordenado | `ORDER BY` en la consulta principal |
| CTE con el mismo nombre que una tabla | Se consulta la CTE en lugar de la tabla | Nombres distintos de los objetos existentes |
| CTE de DML no referenciadas (PostgreSQL) | Se ejecutan igualmente | Tenerlo en cuenta al construir sentencias dinámicas |
| Dos CTE que modifican la misma fila (PostgreSQL) | Resultado impredecible | Una sola modificación por fila y sentencia |
| Suponer que una CTE ve los cambios de otra CTE de DML | No los ve: misma instantánea | Pasar los datos con `RETURNING` |
| Hints `MATERIALIZE` / `INLINE` (Oracle) | No documentados oficialmente; comportamiento puede variar entre versiones | Documentar su uso; considerar SQL Plan Baselines |
| Posición del `WITH` en `INSERT` | Errores de sintaxis al portar scripts | `WITH ... INSERT` (PostgreSQL) frente a `INSERT ... WITH` (Oracle) |
| CTE recursiva sin condición de terminación | Ejecución indefinida o agotamiento de recursos | Condición de parada, límite de profundidad, cláusula `CYCLE` (Semana 6) |
| Uso de CTE para resultados reutilizados en muchas sentencias | Se recalculan en cada sentencia | Tabla temporal o vista materializada |
| Creación frecuente de tablas temporales en PostgreSQL | Hinchazón de los catálogos | CTE para resultados de una sola sentencia |

---

## 9. Resumen conceptual

- Una **CTE** es una consulta con nombre definida con `WITH` que existe solo durante una sentencia; mejora la legibilidad, permite reutilizar resultados intermedios y habilita la recursión.
- Varias CTE se encadenan separadas por comas; cada una puede usar las definidas **antes** que ella.
- Cada motor decide entre **integrar** la CTE (como una tabla derivada, con filtros insertados e índices de las tablas base) o **materializarla** (calcularla una vez y guardarla sin índices ni estadísticas propias).
- **PostgreSQL** materializó siempre hasta la versión 11 (barrera de optimización); desde la **12**, integra las CTE no recursivas, sin efectos secundarios y referenciadas **una vez**. `MATERIALIZED` y `NOT MATERIALIZED` fuerzan la decisión.
- **Oracle** integra normalmente las CTE referenciadas una vez y puede materializar las referenciadas varias veces en una **tabla temporal de duración de cursor** (`TEMP TABLE TRANSFORMATION`, `SYS_TEMP_...`); los hints `MATERIALIZE` e `INLINE` influyen en la decisión.
- Materializar conviene cuando la CTE es costosa y se usa varias veces; perjudica cuando es grande y la consulta principal solo necesita una parte que un índice encontraría directamente.
- Las funciones **volátiles** impiden integrar una CTE en PostgreSQL; las funciones mal declaradas como volátiles también.
- **PostgreSQL** permite **CTE que modifican datos** (`INSERT`, `UPDATE`, `DELETE`, `MERGE` con `RETURNING`): se ejecutan siempre, una vez, con la misma instantánea para todas las partes. **Oracle** no lo permite, pero admite **funciones PL/SQL en la cláusula `WITH`**.
- Las **CTE recursivas** (`WITH RECURSIVE` en PostgreSQL, `WITH` con lista de columnas en Oracle) combinan un miembro ancla y uno recursivo hasta que no se producen filas nuevas; se estudian en la Semana 6.
- Para resultados reutilizados en **varias sentencias**, una **tabla temporal** con índices y estadísticas es más adecuada que una CTE.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/current/queries-with.html)
- [PostgreSQL — SELECT: WITH Clause](https://www.postgresql.org/docs/current/sql-select.html#SQL-WITH)
- [PostgreSQL — Data-Modifying Statements in WITH](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-MODIFYING)
- [PostgreSQL — Function Volatility Categories](https://www.postgresql.org/docs/current/xfunc-volatility.html)
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — Resource Consumption (`work_mem`, `temp_file_limit`)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL 12 — Release Notes (integración automática de CTE)](https://www.postgresql.org/docs/12/release-12.html)
- [PostgreSQL 17 — Release Notes (estadísticas y orden de CTE materializadas; `MERGE` en `WITH`)](https://www.postgresql.org/docs/17/release-17.html)
- [PostgreSQL — CREATE TABLE (tablas temporales)](https://www.postgresql.org/docs/current/sql-createtable.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: SELECT (`subquery_factoring_clause`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
- [Oracle Database 19c — SQL Language Reference: Recursive Subquery Factoring](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html#GUID-CFA006CA-6FF1-4972-821E-6996142A51C6)
- [Oracle Database 19c — SQL Tuning Guide: Query Transformations](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html)
- [Oracle Database 19c — SQL Tuning Guide: Cursor-Duration Temporary Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-optimizer-concepts.html)
- [Oracle Database 19c — PL/SQL Language Reference: Subprograms in the WITH Clause / `PRAGMA UDF`](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/UDF-pragma.html)
- [Oracle Database 19c — Administrator's Guide: Creating a Temporary Table (global y privada)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Oracle Database 19c — SQL Language Reference: INSERT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/INSERT.html)

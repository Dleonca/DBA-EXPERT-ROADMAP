# Consultas complejas

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** este tema integra lo visto en la semana ([S5D1](S5D1_JOIN_AVANZADOS.md) joins, [S5D2](S5D2_SUBCONSULTAS.md) subconsultas, [S5D3](S5D3_EXISTS_OPERADORES.md) operadores, [S5D4](S5D4_CTE.md) CTE) y añade los elementos que completan una consulta compleja: el **orden lógico de procesamiento** de una sentencia `SELECT`, la **agregación** avanzada (`GROUP BY`, `HAVING`, agregación condicional, `GROUPING SETS`, `ROLLUP`, `CUBE`), las expresiones `CASE`, el **pivotado** de filas a columnas, la **paginación**, y los factores que determinan el rendimiento de una consulta compleja en producción: predicados aprovechables por índices, variables de enlace y caché de planes, límites del optimizador y herramientas de diagnóstico. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Las funciones de ventana y analíticas se estudian en la Semana 6.

---

## 1. Introducción

Una **consulta compleja** no es simplemente una consulta larga. Es una consulta que combina varias de estas características:

- Muchas tablas unidas, a menudo con joins externos.
- Subconsultas, CTE y operadores de conjunto anidados.
- Agregaciones a distintos niveles de detalle (por día, por cliente, por región y total general).
- Lógica condicional (`CASE`) y transformaciones de forma (filas a columnas).
- Filtros dinámicos, paginación y ordenaciones que dependen de parámetros.

Son las consultas que sostienen los **informes de negocio**, los **paneles de indicadores**, las **conciliaciones** y los **procesos de carga** (ETL). También son las que generan las **herramientas de reporting** y los **ORM** (*Object-Relational Mappers*, bibliotecas que traducen objetos de la aplicación a SQL) sin que nadie las haya escrito a mano.

Para un DBA, las consultas complejas son el terreno principal del trabajo de rendimiento y de calidad de datos:

- Concentran la mayor parte del **consumo de CPU, memoria y E/S** de muchos sistemas: unas pocas consultas suelen generar la mayoría de la carga.
- Sus errores son **silenciosos**: un total inflado por un join, un grupo que desaparece por un NULL o un subtotal mal calculado no producen ningún mensaje.
- Su rendimiento depende de **muchas decisiones del optimizador encadenadas**, y un error de estimación al principio del plan se amplifica en cada paso.
- Son las más sensibles a cambios de **volumen de datos**, de **estadísticas** y de **versión del motor**.

El objetivo de este documento es que el DBA pueda **leer**, **razonar sobre la corrección** y **diagnosticar el rendimiento** de una consulta compleja, sabiendo qué hace internamente cada motor con ella.

---

## 2. Fundamentos y conceptos

### 2.1. Orden lógico de procesamiento de un `SELECT`

Una sentencia `SELECT` se **escribe** en un orden, pero se **evalúa lógicamente** en otro. Este orden lógico (definido por el estándar SQL, no necesariamente el orden físico que elige el motor) explica qué se puede referenciar en cada cláusula:

| Paso lógico | Cláusula | Qué hace |
| --- | --- | --- |
| 1 | `WITH` | Define las CTE |
| 2 | `FROM` / `JOIN` | Construye el conjunto de filas combinando las tablas |
| 3 | `WHERE` | Filtra filas individuales |
| 4 | `GROUP BY` | Agrupa las filas |
| 5 | `HAVING` | Filtra grupos |
| 6 | Funciones de ventana | Calcula valores sobre conjuntos de filas (Semana 6) |
| 7 | `SELECT` | Calcula las expresiones de la lista y asigna alias |
| 8 | `DISTINCT` | Elimina filas duplicadas del resultado |
| 9 | Operadores de conjunto | `UNION`, `INTERSECT`, `EXCEPT`/`MINUS` |
| 10 | `ORDER BY` | Ordena el resultado |
| 11 | `OFFSET` / `LIMIT` / `FETCH FIRST` | Recorta el resultado |

Consecuencias prácticas:

- **Un alias definido en el `SELECT` no puede usarse en el `WHERE`**, porque el `WHERE` se evalúa antes (paso 3 frente a 7). Esto falla en ambos motores:

```sql
SELECT precio * cantidad AS importe FROM linea WHERE importe > 100;   -- error
```

- **El `WHERE` no puede contener agregados** (`WHERE SUM(total) > 100` es un error): los grupos todavía no existen. Ese filtro va en el `HAVING`.
- **El `ORDER BY` sí puede usar alias** del `SELECT`, porque se evalúa después.
- **Uso de alias en `GROUP BY`:** el estándar no lo permite, pero **PostgreSQL** acepta alias y posiciones (`GROUP BY 1`); **Oracle** no lo admitía hasta **23ai**, que permite agrupar por alias y, con el parámetro `group_by_position_enabled`, por posición.

El optimizador puede **ejecutar físicamente** las operaciones en otro orden (por ejemplo, aplicar un filtro antes de un join, o agrupar antes de unir) siempre que el resultado sea el mismo que el del orden lógico.

### 2.2. Granularidad

La **granularidad** (o *grano*) de un resultado es lo que representa **cada fila**: "una fila por pedido", "una fila por cliente y mes", "una fila por línea de pedido". Es el concepto más importante para escribir consultas complejas correctas:

- Un **join** puede **aumentar** el grano (de pedido a línea de pedido: cada pedido se repite por cada línea).
- Un **`GROUP BY`** lo **reduce** (de línea a cliente).
- Mezclar granos sin darse cuenta es la causa de los totales inflados (la trampa del abismo, [S5D1](S5D1_JOIN_AVANZADOS.md), sección 2.7) y de los promedios incorrectos.

Antes de escribir una consulta compleja, conviene responder: **¿qué representa cada fila del resultado final?** y, para cada paso intermedio, **¿cuál es su grano?**

### 2.3. Reglas de `GROUP BY`

En una consulta agregada, cada expresión del `SELECT`, del `HAVING` y del `ORDER BY` debe ser:

- Una **columna o expresión del `GROUP BY`**, o
- Un **agregado** (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`, etc.), o
- Una **constante** o una expresión construida solo con lo anterior.

Diferencia entre motores:

- **PostgreSQL** (desde la versión 9.1) reconoce la **dependencia funcional**: si se agrupa por la **clave primaria** de una tabla, se pueden seleccionar las demás columnas de esa tabla sin incluirlas en el `GROUP BY`, porque cada clave determina un único valor de esas columnas.
- **Oracle** exige que todas las columnas no agregadas estén en el `GROUP BY` (`ORA-00979: not a GROUP BY expression`).

```sql
-- Válido en PostgreSQL (c.cliente_id es la clave primaria de cliente); error en Oracle
SELECT c.cliente_id, c.nombre, c.ciudad, SUM(p.total)
FROM   cliente c JOIN pedido p ON p.cliente_id = c.cliente_id
GROUP  BY c.cliente_id;
```

### 2.4. Agregados y NULL

- Todas las funciones de agregado **ignoran los NULL**, excepto `COUNT(*)`, que cuenta filas.
- `COUNT(columna)` cuenta los valores **no nulos**; `COUNT(DISTINCT columna)`, los valores distintos no nulos.
- `AVG(columna)` divide entre el número de valores **no nulos**, no entre el número de filas. Si los NULL representan "cero", el promedio será incorrecto salvo que se use `AVG(COALESCE(columna, 0))`.
- Sobre un conjunto **vacío**, `COUNT` devuelve 0 y los demás agregados devuelven **NULL**.
- En el `GROUP BY`, todos los NULL de una columna forman **un único grupo** (para agrupar, NULL se trata como igual a NULL, igual que en los operadores de conjunto; ver [S5D3](S5D3_EXISTS_OPERADORES.md)).

### 2.5. Expresiones `CASE`

`CASE` es la expresión condicional del estándar SQL, disponible en ambos motores:

```sql
-- CASE con búsqueda: cada WHEN es una condición
CASE
  WHEN total >= 1000 THEN 'ALTO'
  WHEN total >= 100  THEN 'MEDIO'
  ELSE 'BAJO'
END

-- CASE simple: compara una expresión con valores
CASE estado
  WHEN 'P' THEN 'Pagado'
  WHEN 'A' THEN 'Anulado'
END
```

Reglas:

- Las ramas se evalúan **en orden** y se devuelve la **primera** que cumple.
- Sin `ELSE`, si ninguna rama se cumple, el resultado es **NULL**.
- El `CASE` simple compara con `=`, por lo que **`CASE x WHEN NULL`** nunca se cumple; para NULL se usa `CASE WHEN x IS NULL THEN ...`.
- Todas las ramas deben devolver tipos **compatibles**.
- Oracle tiene además la función propietaria **`DECODE`**, que trata dos NULL como iguales (ver [S5D3](S5D3_EXISTS_OPERADORES.md), sección 2.6). PostgreSQL no la incluye.

### 2.6. Predicados aprovechables por índices (*sargable*)

Un predicado es **aprovechable por índices** (en la jerga, *sargable*, de *Search ARGument ABLE*) cuando el motor puede usar un índice para evaluarlo, normalmente porque compara **la columna tal cual** con un valor. Muchas consultas complejas son lentas porque sus filtros, aunque correctos, no lo son:

| Predicado no aprovechable | Por qué | Alternativa aprovechable |
| --- | --- | --- |
| `WHERE EXTRACT(YEAR FROM fecha) = 2026` / `TRUNC(fecha) = ...` | Función aplicada a la columna | `WHERE fecha >= DATE '2026-01-01' AND fecha < DATE '2027-01-01'` |
| `WHERE UPPER(correo) = 'X@Y.COM'` | Función sobre la columna | Índice sobre la expresión (`UPPER(correo)`) o collation insensible a mayúsculas |
| `WHERE precio * 1.19 > 100` | Operación sobre la columna | `WHERE precio > 100 / 1.19` |
| `WHERE documento = 12345678` (columna de texto, Oracle) | Conversión implícita de la columna | Literal del mismo tipo: `'12345678'` |
| `WHERE nombre LIKE '%perez'` | Comodín al principio | Índices de trigramas (`pg_trgm`, PostgreSQL) u Oracle Text |
| `WHERE COALESCE(fecha_baja, DATE '9999-12-31') > SYSDATE` | Función sobre la columna | `WHERE (fecha_baja IS NULL OR fecha_baja > SYSDATE)` |
| `WHERE a = :x OR b = :y` | Un índice no sirve para ambas ramas | Ambos motores pueden combinar índices (*BitmapOr* en PostgreSQL; *OR expansion* o *bitmap* en Oracle), o `UNION ALL` |

Ambos motores admiten **índices basados en expresiones** (*expression indexes* en PostgreSQL, *function-based indexes* en Oracle) para los casos en que la función sobre la columna es inevitable. Los índices se estudiarán en detalle más adelante en el plan.

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida de una consulta compleja en el motor

| Fase | Qué ocurre | Costo relevante en consultas complejas | PostgreSQL | Oracle Database |
| --- | --- | --- | --- | --- |
| **Análisis** | Sintaxis, semántica, permisos | Bajo | Parser y analyzer | Análisis sintáctico y semántico |
| **Búsqueda en caché** | ¿Existe ya un plan para esta sentencia? | Evita la optimización | Solo sentencias preparadas (por sesión) | **Shared pool / library cache**, compartida por todas las sesiones |
| **Transformación** | Desanidado, fusión de vistas e integración de CTE, inserción de predicados | Crece con el número de bloques de consulta | Rewriter + planner | Query Transformer |
| **Optimización** | Orden de joins, algoritmos, métodos de acceso | **Exponencial** en el número de tablas | Programación dinámica / GEQO | CBO con límite de permutaciones |
| **Ejecución** | Árbol de operadores, memoria de trabajo, espacio temporal | Dominante en consultas analíticas | Executor | Motor de ejecución SQL |

En consultas de muchas tablas, la **fase de optimización** puede tardar más que la ejecución misma (decenas o cientos de milisegundos), algo irrelevante para un informe nocturno pero crítico para una consulta OLTP que se ejecuta miles de veces por minuto. Por eso es importante la **reutilización de planes** (sección 3.2).

### 3.2. Variables de enlace y caché de planes

Una **variable de enlace** (*bind variable*, también **parámetro** o **marcador de posición**) es un valor que se pasa a la sentencia por separado del texto SQL:

```sql
-- Con literales: cada valor produce un texto de sentencia distinto
SELECT * FROM pedido WHERE cliente_id = 4711;
SELECT * FROM pedido WHERE cliente_id = 4712;

-- Con variable de enlace: un único texto de sentencia
SELECT * FROM pedido WHERE cliente_id = :id;      -- Oracle
SELECT * FROM pedido WHERE cliente_id = $1;       -- PostgreSQL (protocolo extendido / PREPARE)
```

Ventajas: el plan puede **reutilizarse**, y se elimina el riesgo de **inyección SQL** (el valor nunca se interpreta como código).

#### Oracle Database

- Los planes se guardan como **cursores compartidos** en la *library cache* de la *shared pool*, accesibles por **todas las sesiones**. Una sentencia con el mismo texto (y el mismo entorno) reutiliza el cursor: es un **soft parse**; si no existe, se hace un **hard parse** (optimización completa).
- Usar literales en lugar de variables de enlace provoca miles de *hard parses*, contención en la shared pool (esperas de *latches* y *mutexes*) y una caché llena de sentencias casi idénticas. El parámetro `CURSOR_SHARING = FORCE` sustituye automáticamente los literales por variables, como medida de contención en aplicaciones que no se pueden modificar.
- **Bind peeking:** en el primer *hard parse*, el optimizador **mira el valor** de la variable para estimar la selectividad.
- **Adaptive Cursor Sharing** (desde 11g): si detecta que valores distintos necesitan planes distintos (por ejemplo, un cliente con 10 pedidos y otro con 10 millones), crea **varios cursores hijos** para la misma sentencia, cada uno con su plan.

#### PostgreSQL

- No hay una caché de planes **compartida** entre sesiones. Los planes se guardan **por sesión** cuando la aplicación usa **sentencias preparadas** (`PREPARE` o el protocolo extendido de los controladores), y dentro de las funciones PL/pgSQL.
- Para cada sentencia preparada, las **primeras cinco ejecuciones** usan **planes personalizados** (*custom plans*), optimizados con los valores concretos. Después, PostgreSQL calcula un **plan genérico** (*generic plan*, sin conocer los valores) y lo usa si su costo estimado no es mucho peor que el promedio de los personalizados.
- El parámetro `plan_cache_mode` (`auto`, `force_custom_plan`, `force_generic_plan`) controla esta decisión.
- Con *poolers* de conexiones en modo transacción (por ejemplo, PgBouncer), las sentencias preparadas requieren soporte específico del pooler; es un punto habitual de configuración.

El problema común a ambos motores es la **sensibilidad a los parámetros** (*parameter sensitivity*): un plan óptimo para un valor puede ser pésimo para otro. Es especialmente frecuente en consultas complejas con datos **sesgados**.

### 3.3. Componentes de diagnóstico

| Necesidad | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Plan estimado | `EXPLAIN` | `EXPLAIN PLAN` + `DBMS_XPLAN.DISPLAY` |
| Plan real con tiempos y filas | `EXPLAIN (ANALYZE, BUFFERS)` | `DBMS_XPLAN.DISPLAY_CURSOR` con `GATHER_PLAN_STATISTICS` o `STATISTICS_LEVEL = ALL` |
| Estadísticas acumuladas por sentencia | Extensión **`pg_stat_statements`** | `V$SQL`, `V$SQLAREA`, `V$SQLSTATS` |
| Captura automática de planes lentos | Extensión **`auto_explain`** | **AWR**, **ASH** (requieren *Diagnostics Pack*) |
| Monitorización de consultas largas en curso | `pg_stat_activity` (+ `pg_stat_progress_*` para algunas operaciones) | **Real-Time SQL Monitoring** (`V$SQL_MONITOR`, `DBMS_SQL_MONITOR`; requiere *Tuning Pack*) |
| Estabilización de planes | Estadísticas, reescritura, `pg_hint_plan` (extensión externa) | **SQL Plan Baselines**, *SQL Profiles* (Tuning Pack), hints |

En Oracle, varias de estas herramientas forman parte de **opciones con licencia** (*Diagnostics Pack* y *Tuning Pack*, sobre Enterprise Edition). Usarlas sin licencia es un incumplimiento contractual, aunque estén técnicamente disponibles: el DBA debe conocer qué tiene licenciado su organización.

---

## 4. Funcionamiento interno

### 4.1. Ejecución de `GROUP BY`

Ambos motores implementan la agregación con dos estrategias principales:

| Estrategia | Funcionamiento | PostgreSQL | Oracle Database |
| --- | --- | --- | --- |
| **Por hash** | Tabla hash con una entrada por grupo; cada fila actualiza el acumulador de su grupo | `HashAggregate` | `HASH GROUP BY` |
| **Por ordenación** | Ordena las filas por las columnas de agrupación y acumula los grupos consecutivos | `Sort` + `GroupAggregate` | `SORT GROUP BY` |
| **Sobre entrada ya ordenada** | Si las filas llegan ordenadas (desde un índice), agrupa sin ordenar | `GroupAggregate` sobre `Index Scan` | `SORT GROUP BY NOSORT` |
| **Agregación paralela** | Cada trabajador agrega parcialmente; luego se combinan los parciales | `Partial HashAggregate` + `Gather` + `Finalize HashAggregate` | Agregación en dos fases con procesos PX |

Consideraciones:

- La agregación por hash necesita memoria proporcional al **número de grupos**, no al de filas. Si no cabe en `work_mem × hash_mem_multiplier`, PostgreSQL (desde la versión 13) **desborda a disco** por lotes; Oracle usa la PGA y el tablespace temporal.
- `COUNT(DISTINCT ...)` y otros agregados con `DISTINCT` requieren eliminar duplicados **dentro de cada grupo**, lo que en PostgreSQL implica normalmente una ordenación; en consultas grandes es una de las operaciones más costosas.
- El optimizador puede **agrupar antes de unir** (*eager aggregation* / *group-by placement* en Oracle) cuando reduce mucho el volumen que llega al join.

### 4.2. `GROUPING SETS`, `ROLLUP` y `CUBE`

Permiten calcular **varios niveles de agregación en una sola consulta**:

| Construcción | Grupos que genera | Ejemplo con `(region, producto)` |
| --- | --- | --- |
| `GROUP BY GROUPING SETS ((a, b), (a), ())` | Exactamente los indicados | Por región y producto, por región, total |
| `GROUP BY ROLLUP (a, b)` | Jerárquicos, de detalle a total | `(region, producto)`, `(region)`, `()` |
| `GROUP BY CUBE (a, b)` | Todas las combinaciones | `(region, producto)`, `(region)`, `(producto)`, `()` |

- Ambos motores los admiten (Oracle desde hace muchas versiones; PostgreSQL desde la 9.5).
- En las filas de subtotales, las columnas que no participan en el grupo aparecen como **NULL**. Para distinguir un NULL de subtotal de un NULL real de los datos, se usa la función **`GROUPING(columna)`** (1 si la columna fue "agregada" en esa fila, 0 si no). Oracle ofrece además `GROUPING_ID` y `GROUP_ID`.
- Internamente, PostgreSQL ejecuta los conjuntos con `MixedAggregate` o con varias ordenaciones (`GroupAggregate` con múltiples claves); Oracle con `SORT GROUP BY ROLLUP`, `GENERATE CUBE` o transformaciones con tablas temporales para conjuntos complejos.

La alternativa sin estas construcciones es un `UNION ALL` de varias consultas agregadas, que **lee la tabla varias veces**.

### 4.3. Agregación condicional

Para calcular varios agregados con condiciones distintas **en un solo recorrido**:

```sql
-- Estándar SQL:2003, admitido por PostgreSQL (9.4+); NO por Oracle
SELECT cliente_id,
       COUNT(*)                                        AS pedidos,
       COUNT(*)   FILTER (WHERE estado = 'ANULADO')    AS anulados,
       SUM(total) FILTER (WHERE fecha >= DATE '2026-01-01') AS total_2026
FROM   pedido
GROUP  BY cliente_id;

-- Forma portable con CASE (ambos motores)
SELECT cliente_id,
       COUNT(*)                                                   AS pedidos,
       COUNT(CASE WHEN estado = 'ANULADO' THEN 1 END)             AS anulados,
       SUM(CASE WHEN fecha >= DATE '2026-01-01' THEN total END)   AS total_2026
FROM   pedido
GROUP  BY cliente_id;
```

En la forma con `CASE`, la ausencia de `ELSE` produce NULL, que `COUNT` y `SUM` ignoran: es exactamente lo que se busca. Usar `ELSE 0` dentro de un `COUNT` sería un error (contaría todas las filas, porque 0 no es NULL).

Esta técnica sustituye a varias subconsultas o a un `UNION ALL` de consultas filtradas, reduciendo varios recorridos de la tabla a uno.

### 4.4. Pivotado: de filas a columnas

**Pivotar** es convertir valores de filas en columnas (por ejemplo, una fila por mes → una columna por mes).

| Motor | Mecanismo |
| --- | --- |
| **Oracle** (11g+) | Cláusulas nativas **`PIVOT`** y **`UNPIVOT`** |
| **PostgreSQL** | Agregación condicional con `FILTER` o `CASE`; la extensión **`tablefunc`** ofrece la función `crosstab` |

Limitación fundamental en **ambos** motores: SQL necesita conocer **el número y los nombres de las columnas** al analizar la consulta. Un pivot cuyas columnas dependen de los datos (por ejemplo, "una columna por cada producto que exista") requiere **SQL dinámico**: construir el texto de la consulta en la aplicación o en PL/SQL / PL/pgSQL. Oracle admite `PIVOT XML`, que devuelve un documento XML con columnas dinámicas, para algunos de estos casos.

`UNPIVOT` hace la operación contraria (columnas → filas). En PostgreSQL se implementa con un join lateral sobre una lista de valores (`CROSS JOIN LATERAL (VALUES ...)`).

### 4.5. Paginación

Mostrar resultados por páginas es un requisito habitual de las aplicaciones. Hay dos técnicas:

#### Paginación por desplazamiento (*offset pagination*)

```sql
SELECT * FROM pedido ORDER BY fecha DESC, pedido_id DESC
OFFSET 100000 ROWS FETCH NEXT 20 ROWS ONLY;      -- PostgreSQL también: LIMIT 20 OFFSET 100000
```

- El motor debe **generar y descartar** las 100 000 primeras filas para devolver 20: el costo crece con el número de página.
- Si se insertan o borran filas entre peticiones, las páginas se **desplazan**: aparecen filas repetidas o saltadas.

#### Paginación por clave (*keyset pagination*, *seek method*)

```sql
-- Siguiente página después del último registro mostrado (fecha y pedido_id de la última fila)
SELECT * FROM pedido
WHERE  (fecha, pedido_id) < (:ultima_fecha, :ultimo_id)           -- PostgreSQL: comparación de filas
ORDER  BY fecha DESC, pedido_id DESC
FETCH FIRST 20 ROWS ONLY;

-- Forma equivalente para Oracle (sin comparación de filas con <)
WHERE  fecha < :ultima_fecha
   OR (fecha = :ultima_fecha AND pedido_id < :ultimo_id)
```

- Con un índice sobre `(fecha, pedido_id)`, cada página cuesta lo mismo, sea la primera o la diezmilésima.
- Es estable ante inserciones.
- Requiere un **orden único y determinista** (por eso se añade `pedido_id` como desempate) y no permite saltar directamente a una página arbitraria.

En ambos casos, **sin un `ORDER BY` completo y determinista, el orden de las páginas no está garantizado**: el motor puede devolver las filas en cualquier orden, y dos ejecuciones pueden diferir.

### 4.6. Límites del optimizador en consultas muy grandes

| Situación | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Más de 8 elementos de `FROM`/`JOIN` | Se dejan de reordenar libremente (`join_collapse_limit`, `from_collapse_limit`) | Búsqueda limitada por permutaciones y heurísticas |
| 12 o más elementos | Optimizador genético (**GEQO**): planes no deterministas entre ejecuciones | — |
| Muchos bloques de consulta (subconsultas, CTE, vistas anidadas) | Cada bloque se optimiza con sus propios límites | Más transformaciones posibles; tiempo de *hard parse* elevado |
| Vistas que llaman a otras vistas | Se expanden todas; la consulta final puede tener decenas de tablas | Igual; además, `VIEW` no fusionadas |
| Listas `IN` enormes, cientos de `OR` | Tiempo de planificación alto | Tiempo de *hard parse* alto; límite de 1 000 expresiones |

Un síntoma típico es una consulta cuyo **tiempo de planificación** (`Planning Time` en `EXPLAIN ANALYZE` de PostgreSQL; tiempo de *parse* en `V$SQL` de Oracle) es comparable o mayor que su tiempo de ejecución.

### 4.7. Cómo se propagan los errores de estimación

En un plan de muchos pasos, cada operación recibe como entrada la **estimación** de filas del paso anterior. Si el primer join se estima en 100 filas y produce 100 000:

1. El siguiente join elige **nested loop** pensando que se ejecutará 100 veces: se ejecuta 100 000.
2. La agregación posterior reserva memoria para pocos grupos y **desborda a disco**.
3. La ordenación final se hace en disco.

Un error de un orden de magnitud al principio puede convertirse en varios órdenes de magnitud al final. Por eso, al diagnosticar una consulta compleja, se busca **el primer paso** (desde las hojas) donde las filas reales se separan mucho de las estimadas: ahí está la causa; lo demás son consecuencias.

Causas frecuentes en consultas complejas: estadísticas desactualizadas, **correlación** entre filtros (ciudad y código postal), predicados no aprovechables (con estimaciones por defecto), funciones sobre columnas, comparaciones con resultados de subconsultas (`InitPlan` en PostgreSQL) y CTE materializadas.

---

## 5. Conceptos técnicos importantes

### 5.1. Metodología para construir una consulta compleja

1. **Definir el grano del resultado:** qué representa cada fila.
2. **Identificar las fuentes y sus granos:** qué tablas aportan qué, y cuál es la cardinalidad de cada relación.
3. **Construir por pasos** (con CTE si mejora la legibilidad): primero filtrar y reducir, después agregar cada relación uno-a-muchos **por separado**, y al final unir resultados del mismo grano.
4. **Verificar cada paso por separado:** número de filas, unicidad de la clave esperada (`COUNT(*)` frente a `COUNT(DISTINCT clave)`), totales de control comparados con una fuente independiente.
5. **Revisar los casos límite:** NULL, conjuntos vacíos, valores duplicados, joins externos sin correspondencia.
6. **Revisar el plan** con datos de volumen realista, comparando filas estimadas y reales.
7. **Documentar** la intención: qué responde la consulta y qué supuestos hace sobre los datos.

### 5.2. `DISTINCT` como síntoma

Un `SELECT DISTINCT` en una consulta compleja suele indicar que algún join **multiplicó filas** sin intención. Antes de aceptarlo, hay que preguntarse **por qué** hay duplicados:

- Si se buscaba "las filas de A que tienen alguna B", lo correcto es un **semi-join** (`EXISTS`), no un join + `DISTINCT`.
- Si los duplicados vienen de una relación uno-a-muchos que no se necesita, sobra el join.
- `DISTINCT` aplicado después de agregados puede ocultar errores de grano.

PostgreSQL ofrece además **`DISTINCT ON (expresión)`**, que conserva **la primera fila de cada grupo** según el `ORDER BY` (por ejemplo, el último pedido de cada cliente). Es una extensión propia, sin equivalente directo en Oracle, donde se usan funciones de ventana (Semana 6) o `KEEP (DENSE_RANK FIRST ...)`.

### 5.3. Determinismo del resultado

Una consulta compleja debe devolver el **mismo resultado** para los mismos datos. Fuentes de no determinismo:

- **`ORDER BY` incompleto** combinado con `LIMIT`/`FETCH FIRST`/`ROWNUM`: si hay empates, el motor elige cualquiera.
- **`DISTINCT ON`** (PostgreSQL) sin `ORDER BY` que defina cuál es la "primera" fila.
- **`UPDATE ... FROM`** con orígenes no únicos ([S5D2](S5D2_SUBCONSULTAS.md), sección 5.4).
- **Funciones volátiles** (`random()`, `now()` en distintas sentencias, `SYSDATE` en Oracle evaluado en momentos distintos).
- **Paralelismo:** el orden de llegada de las filas no está garantizado sin `ORDER BY`.

En informes regulatorios, financieros o de auditoría, el determinismo es un requisito, no una preferencia.

### 5.4. Consultas generadas por ORM y herramientas de informes

Los ORM y las herramientas de reporting generan SQL automáticamente. Patrones problemáticos que el DBA identifica con frecuencia:

| Patrón | Efecto | Corrección habitual |
| --- | --- | --- |
| **N+1 consultas**: una consulta para la lista y otra por cada elemento | Miles de consultas pequeñas, latencia de red multiplicada | Carga anticipada (*eager loading*) con un join o un `IN` |
| Selección de todas las columnas (`SELECT *`) | Lectura de columnas grandes innecesarias, impide planes que solo leen índices | Proyección de las columnas necesarias |
| Listas `IN` con miles de identificadores | Tiempo de análisis alto, límite de 1 000 en Oracle | Parámetro de arreglo (PostgreSQL), colección o tabla temporal (Oracle) |
| Filtros opcionales del tipo `(:p IS NULL OR col = :p)` | Un solo plan genérico que no puede usar índices de forma óptima | SQL dinámico que incluya solo los filtros presentes |
| Joins externos generados "por si acaso" | Impiden reordenar y eliminar joins | Joins internos cuando la relación es obligatoria |
| Paginación por `OFFSET` sobre tablas grandes | Páginas profundas muy lentas | Paginación por clave |

El patrón de **filtros opcionales** es especialmente importante: `WHERE (:cliente IS NULL OR cliente_id = :cliente) AND (:fecha IS NULL OR fecha >= :fecha)` obliga a un plan que sirva para todas las combinaciones. Con variables de enlace y plan reutilizado, el resultado suele ser un recorrido completo en todos los casos.

### 5.5. Consultas complejas en sistemas OLTP

Lo que se acepta en un informe nocturno (OLAP; ver [S1D4](S1D4_OLTP_OLAP.md)) puede ser inaceptable en un sistema transaccional:

- Una consulta analítica larga en PostgreSQL mantiene una **instantánea antigua** que impide a `VACUUM` limpiar en toda la base (ver [S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.2).
- En Oracle, consultas largas sobre datos muy modificados necesitan **undo** para reconstruir versiones antiguas, con riesgo de `ORA-01555`.
- Compiten por **CPU, memoria de trabajo y E/S** con las transacciones cortas.

Las soluciones habituales son ejecutarlas en **réplicas de lectura** (*hot standby* en PostgreSQL, Active Data Guard en Oracle), en ventanas de baja actividad, en un **almacén de datos** separado, o limitar sus recursos (`statement_timeout` y `work_mem` por rol en PostgreSQL; **Resource Manager** en Oracle).

### 5.6. Funciones de agregado útiles en consultas complejas

| Necesidad | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Concatenar valores de un grupo | `string_agg(col, ', ' ORDER BY col)` | `LISTAGG(col, ', ') WITHIN GROUP (ORDER BY col)`; desde 19c, `LISTAGG(DISTINCT ...)`; `ON OVERFLOW TRUNCATE` para evitar `ORA-01489` |
| Agregar en arreglo / colección | `array_agg(col ORDER BY col)` | `COLLECT`, `JSON_ARRAYAGG` |
| Agregar en JSON | `json_agg`, `jsonb_object_agg` | `JSON_ARRAYAGG`, `JSON_OBJECTAGG` |
| Valor de la fila con el máximo de otra columna | `DISTINCT ON`, funciones de ventana | `MAX(col) KEEP (DENSE_RANK LAST ORDER BY otra)` |
| Percentiles y mediana | `percentile_cont(0.5) WITHIN GROUP (ORDER BY col)` | `PERCENTILE_CONT`, `MEDIAN` |
| Condición booleana sobre el grupo | `bool_and`, `bool_or` | `MIN`/`MAX` sobre `CASE`; `BOOLEAN` nativo en 23ai |

---

## 6. Ejemplos ilustrativos

### 6.1. Esquema de referencia

```text
cliente  (cliente_id PK, nombre, segmento, region)
pedido   (pedido_id PK, cliente_id FK, fecha, estado, total)
linea    (pedido_id FK, linea_no, producto_id FK, cantidad, precio)
producto (producto_id PK, nombre, categoria)
pago     (pago_id PK, pedido_id FK, fecha, monto)
```

### 6.2. Consulta compleja construida por pasos

Pregunta de negocio: *para cada región y categoría de producto, en 2026, el importe vendido, el número de clientes distintos, el porcentaje de pedidos anulados y el importe cobrado; con subtotales por región y un total general.*

```sql
WITH
  -- Paso 1: líneas de pedidos de 2026 (grano: línea de pedido)
  lineas_2026 AS (
      SELECT p.pedido_id, l.linea_no, p.cliente_id, p.estado, c.region, pr.categoria,
             l.cantidad * l.precio AS importe
      FROM   pedido   p
      JOIN   cliente  c  ON c.cliente_id  = p.cliente_id
      JOIN   linea    l  ON l.pedido_id   = p.pedido_id
      JOIN   producto pr ON pr.producto_id = l.producto_id
      WHERE  p.fecha >= DATE '2026-01-01'
      AND    p.fecha <  DATE '2027-01-01'
  ),
  -- Paso 2: cobros por pedido (grano: pedido), agregados ANTES de unir con las líneas
  cobros AS (
      SELECT g.pedido_id, SUM(g.monto) AS cobrado
      FROM   pago g
      GROUP  BY g.pedido_id
  ),
  -- Paso 3: repartir el cobro de cada pedido entre sus líneas, en proporción al importe
  --         de cada línea, para que la suma por categoría no lo cuente varias veces
  lineas_con_cobro AS (
      SELECT l.*,
             COALESCE(cb.cobrado, 0)
               * l.importe / NULLIF(SUM(l.importe) OVER (PARTITION BY l.pedido_id), 0)
               AS cobrado_asignado
      FROM   lineas_2026 l
      LEFT JOIN cobros cb ON cb.pedido_id = l.pedido_id
  )
SELECT
    CASE WHEN GROUPING(region)    = 1 THEN 'TOTAL'     ELSE region    END AS region,
    CASE WHEN GROUPING(categoria) = 1 THEN 'Subtotal'  ELSE categoria END AS categoria,
    SUM(CASE WHEN estado <> 'ANULADO' THEN importe END)                AS importe_vendido,
    COUNT(DISTINCT cliente_id)                                          AS clientes,
    ROUND(100.0 * COUNT(DISTINCT CASE WHEN estado = 'ANULADO' THEN pedido_id END)
                / NULLIF(COUNT(DISTINCT pedido_id), 0), 2)              AS pct_anulados,
    SUM(cobrado_asignado)                                               AS importe_cobrado
FROM   lineas_con_cobro
GROUP  BY ROLLUP (region, categoria)
ORDER  BY GROUPING(region), region, GROUPING(categoria), categoria;
```

Qué ilustra:

- **Granos explícitos:** el paso 1 está a nivel de línea; los cobros (relación uno-a-muchos independiente desde el pedido) se agregan **por separado** a nivel de pedido en el paso 2 para no inflar los importes.
- El paso 3 resuelve cómo asignar un dato de nivel pedido (cobro) a un resultado de nivel línea sin duplicarlo. Usa una **función de ventana** (`SUM(...) OVER (PARTITION BY ...)`), que se estudiará en la Semana 6; aquí solo se muestra como herramienta para conservar el grano.
- **Agregación condicional** con `CASE` y `COUNT(DISTINCT CASE ...)`.
- **`NULLIF(..., 0)`** evita la división por cero (devuelve NULL en lugar de error).
- **`ROLLUP`** produce los subtotales por región y el total general; **`GROUPING()`** distingue las filas de subtotal de las regiones o categorías NULL reales.
- El `ORDER BY` con `GROUPING()` coloca los subtotales después del detalle de cada región y el total al final.

Es una consulta válida conceptualmente en ambos motores (PostgreSQL 9.5+ y Oracle).

### 6.3. Comprobación de grano durante la construcción

```sql
-- ¿lineas_2026 tiene realmente una fila por línea de pedido?
SELECT COUNT(*) AS filas,
       COUNT(DISTINCT pedido_id || '-' || linea_no) AS claves_distintas
FROM   lineas_2026;   -- ejecutado con la definición de la CTE del ejemplo anterior
-- Si filas > claves_distintas, algún join está multiplicando filas
```

Este tipo de comprobación se ejecuta mientras se desarrolla la consulta, no en producción. Es la forma más rápida de detectar un join que cambia el grano.

### 6.4. `PIVOT` en Oracle y equivalente en PostgreSQL

```sql
-- Oracle: importe por región, con una columna por trimestre
SELECT *
FROM  (SELECT c.region,
              TO_CHAR(p.fecha, 'Q') AS trimestre,
              p.total
       FROM   pedido p JOIN cliente c ON c.cliente_id = p.cliente_id
       WHERE  p.fecha >= DATE '2026-01-01' AND p.fecha < DATE '2027-01-01')
PIVOT (SUM(total) FOR trimestre IN ('1' AS t1, '2' AS t2, '3' AS t3, '4' AS t4));
```

```sql
-- PostgreSQL: agregación condicional con FILTER
SELECT c.region,
       SUM(p.total) FILTER (WHERE EXTRACT(QUARTER FROM p.fecha) = 1) AS t1,
       SUM(p.total) FILTER (WHERE EXTRACT(QUARTER FROM p.fecha) = 2) AS t2,
       SUM(p.total) FILTER (WHERE EXTRACT(QUARTER FROM p.fecha) = 3) AS t3,
       SUM(p.total) FILTER (WHERE EXTRACT(QUARTER FROM p.fecha) = 4) AS t4
FROM   pedido p JOIN cliente c ON c.cliente_id = p.cliente_id
WHERE  p.fecha >= DATE '2026-01-01' AND p.fecha < DATE '2027-01-01'
GROUP  BY c.region;
```

En ambos, las columnas resultantes (`t1` a `t4`) están **fijadas en el texto de la consulta**. El filtro por fecha en el `WHERE` es aprovechable por índices; la función `EXTRACT` solo se aplica dentro de los agregados, a filas ya filtradas.

### 6.5. `GROUPING SETS` frente a `UNION ALL`

```sql
-- Una lectura de la tabla
SELECT region, segmento, SUM(total) AS total
FROM   pedido p JOIN cliente c ON c.cliente_id = p.cliente_id
GROUP  BY GROUPING SETS ((region), (segmento), ());

-- Equivalente con tres lecturas
SELECT region, NULL AS segmento, SUM(total) FROM ... GROUP BY region
UNION ALL
SELECT NULL, segmento, SUM(total) FROM ... GROUP BY segmento
UNION ALL
SELECT NULL, NULL, SUM(total) FROM ...;
```

La primera forma recorre los datos una vez y deja al motor calcular los tres niveles.

### 6.6. Filtros opcionales: forma problemática y alternativa

```sql
-- Problemática: un único plan para todas las combinaciones de parámetros
SELECT * FROM pedido
WHERE  (:cliente IS NULL OR cliente_id = :cliente)
AND    (:desde   IS NULL OR fecha >= :desde)
AND    (:estado  IS NULL OR estado = :estado);
```

```sql
-- Alternativa: la aplicación (o PL/SQL / PL/pgSQL) construye solo los filtros presentes,
-- siempre con variables de enlace. Por ejemplo, si solo se informa el cliente:
SELECT * FROM pedido WHERE cliente_id = :cliente;
-- Si se informan cliente y fecha:
SELECT * FROM pedido WHERE cliente_id = :cliente AND fecha >= :desde;
```

Cada combinación de filtros es una sentencia distinta, con su propio plan óptimo, y el número de combinaciones es limitado. Construir el SQL **concatenando valores** en lugar de variables de enlace reintroduciría el riesgo de inyección SQL y el problema de la caché de planes.

### 6.7. Diagnóstico de la primera estimación errónea

```text
-- Fragmento ilustrativo de EXPLAIN ANALYZE (PostgreSQL), leído de abajo arriba
Sort  (rows=500 → actual rows=1840022)                          ← consecuencia: ordenación en disco
  Sort Method: external merge  Disk: 412000kB
  ->  Nested Loop  (rows=500 → actual rows=1840022)             ← consecuencia: nested loop inadecuado
        ->  Hash Join  (rows=50 → actual rows=184002)           ← PRIMER desvío importante (×3680)
              Hash Cond: (p.cliente_id = c.cliente_id)
              ->  Seq Scan on pedido p
                    Filter: (fecha >= '2026-01-01' AND region_envio = 'NORTE')
              ->  Hash
                    ->  Seq Scan on cliente c
                          Filter: (region = 'NORTE')
        ->  Index Scan using ix_linea_pedido on linea l  (loops=184002)
```

Plan simplificado e ilustrativo. El primer desvío aparece en el `Hash Join`: el optimizador supone que los filtros `region_envio = 'NORTE'` (en pedido) y `region = 'NORTE'` (en cliente) son **independientes**, cuando en realidad están fuertemente correlacionados (los pedidos del norte son de clientes del norte). La estimación de 50 filas lleva a elegir un nested loop con 184 002 iteraciones y a una ordenación en disco. La corrección se dirige a la causa (estadísticas extendidas, revisión del modelo o de la consulta), no a los síntomas (aumentar `work_mem`).

### 6.8. Identificar las consultas que más consumen

```sql
-- PostgreSQL (requiere la extensión pg_stat_statements)
SELECT queryid,
       calls,
       round(total_exec_time)              AS ms_total,
       round(mean_exec_time, 1)            AS ms_promedio,
       rows,
       shared_blks_read + shared_blks_hit  AS bloques,
       temp_blks_written,
       left(query, 80)                     AS consulta
FROM   pg_stat_statements
ORDER  BY total_exec_time DESC
LIMIT  10;
```

```sql
-- Oracle: sentencias en la shared pool ordenadas por tiempo total
SELECT sql_id, executions,
       ROUND(elapsed_time / 1e6)                              AS seg_total,
       ROUND(elapsed_time / NULLIF(executions, 0) / 1e3, 1)   AS ms_promedio,
       buffer_gets, disk_reads,
       SUBSTR(sql_text, 1, 80)                                AS consulta
FROM   v$sqlstats
ORDER  BY elapsed_time DESC
FETCH FIRST 10 ROWS ONLY;
```

El punto de partida del trabajo de rendimiento es esta lista: no la consulta más lenta en una ejecución, sino la que **más recursos consume en total** (tiempo medio × número de ejecuciones).

---

## 7. Enfoque profesional DBA

- **Pensar en granos:** al revisar una consulta compleja, identificar el grano de cada paso y de cada join antes de mirar el rendimiento. Muchos problemas de "rendimiento" son en realidad errores de grano que producen millones de filas innecesarias.
- **Diagnosticar por el primer desvío de estimación:** leer el plan real desde las hojas, localizar el primer paso donde las filas reales se separan de las estimadas y actuar sobre esa causa (estadísticas, estadísticas extendidas, predicados aprovechables, reescritura).
- **Priorizar por consumo total:** usar `pg_stat_statements` y `auto_explain` en PostgreSQL; `V$SQLSTATS`, AWR/ASH y SQL Monitor en Oracle **según el licenciamiento disponible**.
- **Promover variables de enlace** en todas las aplicaciones, y conocer sus efectos: caché de cursores y *Adaptive Cursor Sharing* en Oracle; planes personalizados frente a genéricos y `plan_cache_mode` en PostgreSQL.
- **Revisar los predicados no aprovechables** y proponer reescrituras o índices basados en expresiones.
- **Detectar patrones de ORM** problemáticos (N+1, filtros opcionales, `SELECT *`, `OFFSET` profundo) y acordar con desarrollo las correcciones.
- **Separar cargas analíticas de transaccionales:** réplicas de lectura, ventanas de ejecución, límites de recursos por rol o por grupo de consumo, y vigilancia de consultas largas que retienen instantáneas.
- **Vigilar el tiempo de planificación** de las consultas con muchas tablas y vistas anidadas, y los límites (`join_collapse_limit`, GEQO) que pueden hacer que el plan cambie entre ejecuciones.
- **Exigir determinismo** en consultas de informes oficiales: `ORDER BY` completos, desempates explícitos y ausencia de funciones volátiles no controladas.
- **Estabilizar los planes críticos** con los mecanismos de cada motor, documentados y revisados periódicamente.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Alias del `SELECT` usado en el `WHERE` | Error de compilación | Repetir la expresión o usar una tabla derivada / CTE |
| `GROUP BY` por alias o posición | Funciona en PostgreSQL; error en Oracle anterior a 23ai | Agrupar por la expresión completa en código portable |
| Columnas no agrupadas por dependencia funcional | Válido en PostgreSQL, `ORA-00979` en Oracle | Incluirlas en el `GROUP BY` en código portable |
| `AVG` sobre columnas con NULL | Promedio sobre menos valores de los esperados | `COALESCE` si NULL significa cero |
| `CASE x WHEN NULL` | Nunca se cumple | `CASE WHEN x IS NULL` |
| `COUNT(CASE ... ELSE 0 END)` | Cuenta todas las filas | Omitir `ELSE` o usar `SUM(CASE ... THEN 1 ELSE 0 END)` |
| `FILTER` en código para Oracle | No admitido | `CASE` dentro del agregado |
| Subtotales de `ROLLUP` confundidos con NULL reales | Informes erróneos | `GROUPING()` |
| Varias relaciones uno-a-muchos unidas antes de agregar | Totales inflados | Agregar cada relación por separado |
| `DISTINCT` para corregir duplicados | Oculta errores de join; costo adicional | Revisar joins; usar `EXISTS` |
| Funciones sobre columnas en filtros | Índices no utilizados, estimaciones pobres | Reescribir por rangos o índices basados en expresiones |
| Literales en lugar de variables de enlace | *Hard parses* masivos (Oracle), riesgo de inyección | Variables de enlace; `CURSOR_SHARING = FORCE` solo como contención |
| Plan reutilizado con datos sesgados | Plan pésimo para algunos valores | *Adaptive Cursor Sharing* (Oracle), `plan_cache_mode` (PostgreSQL), SQL dinámico |
| Filtros opcionales `(:p IS NULL OR col = :p)` | Plan único ineficiente | SQL dinámico con solo los filtros presentes |
| Paginación con `OFFSET` profundo | Costo creciente y páginas inestables | Paginación por clave con índice |
| `LIMIT`/`FETCH FIRST`/`ROWNUM` sin `ORDER BY` determinista | Resultados distintos entre ejecuciones | Orden completo con desempate por clave |
| Pivot con columnas dependientes de los datos | Imposible en SQL estático | SQL dinámico controlado |
| `LISTAGG` con resultados largos (Oracle) | `ORA-01489` | `ON OVERFLOW TRUNCATE` o `CLOB` vía `XMLAGG`/`JSON_ARRAYAGG` |
| Consultas analíticas largas en el primario OLTP | Bloqueo de `VACUUM`, `ORA-01555`, competencia por recursos | Réplicas de lectura o ventanas dedicadas |
| Herramientas de diagnóstico de Oracle sin licencia | Incumplimiento contractual | Verificar Diagnostics y Tuning Pack antes de usar AWR, ASH, SQL Monitor |

---

## 9. Resumen conceptual

- Una **consulta compleja** combina muchas tablas, subconsultas, CTE, agregaciones a varios niveles y lógica condicional; concentra buena parte del consumo de recursos y de los errores silenciosos de un sistema.
- El **orden lógico** de evaluación (`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → límite) explica qué puede referenciarse en cada cláusula.
- El **grano** (qué representa cada fila) es la clave de la corrección: los joins lo aumentan, el `GROUP BY` lo reduce, y mezclar granos produce totales erróneos.
- Los agregados **ignoran NULL** (salvo `COUNT(*)`); sobre conjuntos vacíos devuelven NULL (salvo `COUNT`).
- **PostgreSQL** admite dependencia funcional en `GROUP BY`, alias y posiciones, `FILTER` y `DISTINCT ON`; **Oracle** ofrece `PIVOT`/`UNPIVOT`, `DECODE`, `KEEP` y, desde 23ai, `GROUP BY` por alias.
- **`GROUPING SETS`, `ROLLUP` y `CUBE`** calculan varios niveles de agregación en un recorrido; **`GROUPING()`** distingue los subtotales.
- La **agregación condicional** (`CASE` o `FILTER`) sustituye varios recorridos por uno.
- Los predicados deben ser **aprovechables por índices**: sin funciones ni conversiones sobre las columnas filtradas.
- La **paginación por clave** tiene costo constante; la paginación por `OFFSET` empeora con cada página.
- Las **variables de enlace** permiten reutilizar planes y evitan la inyección SQL; Oracle comparte cursores entre sesiones (con *bind peeking* y *Adaptive Cursor Sharing*), PostgreSQL cachea planes por sesión (personalizados frente a genéricos).
- En planes largos, los **errores de estimación se amplifican**: se diagnostica por el primer desvío desde las hojas.
- El DBA prioriza por **consumo total** (`pg_stat_statements`, `V$SQLSTATS`, AWR según licencia), corrige causas en lugar de síntomas y separa las cargas analíticas de las transaccionales.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Queries (capítulo completo: tablas, `GROUP BY`, `HAVING`, `GROUPING SETS`, ordenación, `LIMIT`)](https://www.postgresql.org/docs/current/queries.html)
- [PostgreSQL — GROUPING SETS, CUBE, and ROLLUP](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUPING-SETS)
- [PostgreSQL — Aggregate Expressions (`FILTER`, `ORDER BY` en agregados)](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-AGGREGATES)
- [PostgreSQL — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [PostgreSQL — Conditional Expressions (`CASE`, `COALESCE`, `NULLIF`)](https://www.postgresql.org/docs/current/functions-conditional.html)
- [PostgreSQL — SELECT (`DISTINCT ON`, `LIMIT`, `FETCH`)](https://www.postgresql.org/docs/current/sql-select.html)
- [PostgreSQL — `tablefunc` (`crosstab`)](https://www.postgresql.org/docs/current/tablefunc.html)
- [PostgreSQL — PREPARE (planes personalizados y genéricos)](https://www.postgresql.org/docs/current/sql-prepare.html)
- [PostgreSQL — `plan_cache_mode` y parámetros del planificador](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — `pg_stat_statements`](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [PostgreSQL — `auto_explain`](https://www.postgresql.org/docs/current/auto-explain.html)
- [PostgreSQL — Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html)
- [PostgreSQL — Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: SELECT (`group_by_clause`, `pivot_clause`, `row_limiting_clause`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
- [Oracle Database 19c — Data Warehousing Guide: SQL for Aggregation in Data Warehouses (`ROLLUP`, `CUBE`, `GROUPING SETS`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-aggregation-data-warehouses.html)
- [Oracle Database 19c — Data Warehousing Guide: SQL for Analysis and Reporting (`PIVOT`, `UNPIVOT`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-analysis-reporting-data-warehouses.html)
- [Oracle Database 19c — SQL Language Reference: Aggregate Functions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Aggregate-Functions.html)
- [Oracle Database 19c — SQL Language Reference: LISTAGG](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/LISTAGG.html)
- [Oracle Database 19c — SQL Language Reference: CASE Expressions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CASE-Expressions.html)
- [Oracle Database 19c — SQL Tuning Guide: Improving Real-World Performance Through Cursor Sharing](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/improving-rwp-cursor-sharing.html)
- [Oracle Database 19c — SQL Tuning Guide: Monitoring Database Operations (SQL Monitor)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/monitoring-database-operations.html)
- [Oracle Database 19c — SQL Tuning Guide: Query Transformations (group-by placement)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html)
- [Oracle Database 19c — Reference: `V$SQLSTATS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQLSTATS.html)
- [Oracle Database 19c — Licensing Information: Diagnostics Pack y Tuning Pack](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/Licensing-Information.html)
- [Oracle Database 23ai — New Features: GROUP BY column alias or position](https://docs.oracle.com/en/database/oracle/oracle-database/23/nfcoa/)

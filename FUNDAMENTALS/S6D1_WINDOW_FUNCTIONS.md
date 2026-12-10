# Window Functions (funciones de ventana)

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudia el **mecanismo** de las funciones de ventana: la cláusula `OVER`, la partición (`PARTITION BY`), el orden dentro de la ventana (`ORDER BY`), el **marco** (*frame*: `ROWS`, `RANGE`, `GROUPS`, `EXCLUDE`), las ventanas con nombre, las funciones de agregado usadas como funciones de ventana y las funciones de **numeración y ranking** (`ROW_NUMBER`, `RANK`, `DENSE_RANK`), junto con su **ejecución interna** en cada motor (ordenaciones, memoria, optimizaciones de top-N). Las demás funciones analíticas (`LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`, `NTILE`, `PERCENT_RANK`, `CUME_DIST`, `RATIO_TO_REPORT` y funciones estadísticas) y sus patrones de uso se desarrollan en [S6D2](S6D2_FUNCIONES_ANALITICAS.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Se apoya en el orden lógico de procesamiento y en la agregación vistos en [S5D5](S5D5_CONSULTAS_COMPLEJAS.md).

---

## 1. Introducción

Una **función de ventana** (*window function*) calcula un valor para **cada fila** a partir de un **conjunto de filas relacionadas con ella**, llamado **ventana**, **sin agrupar** las filas en una sola.

La diferencia con un agregado normal es fundamental:

```sql
-- Agregado con GROUP BY: una fila por cliente; el detalle de cada pedido desaparece
SELECT cliente_id, SUM(total) AS total_cliente
FROM   pedido
GROUP  BY cliente_id;

-- Función de ventana: todas las filas de pedido se conservan, y cada una lleva el total de su cliente
SELECT pedido_id, cliente_id, total,
       SUM(total) OVER (PARTITION BY cliente_id) AS total_cliente
FROM   pedido;
```

En la segunda consulta, cada pedido "ve" a los demás pedidos de su cliente (su ventana) y calcula sobre ellos, pero el resultado conserva **una fila por pedido**. Esto permite combinar en la misma fila el **detalle** y el **contexto**: el importe de un pedido y el total del cliente, su posición en un ranking, el acumulado hasta la fecha o la diferencia con el pedido anterior.

El estándar SQL introdujo las funciones de ventana en SQL:2003 (con ampliaciones en SQL:2011). **Oracle** las implementó antes del estándar, en la versión 8i, con el nombre de **funciones analíticas** (*analytic functions*), término que sigue usando su documentación. **PostgreSQL** las admite desde la versión 8.4, y amplió las opciones de marco en la 11.

Para un DBA, las funciones de ventana son importantes porque:

- Sustituyen **autouniones y subconsultas correlacionadas** costosas (acumulados, rankings, comparaciones con la fila anterior) por una sola pasada ordenada sobre los datos.
- Son la forma estándar de resolver problemas habituales del trabajo del DBA: **eliminar duplicados** conservando una fila, obtener **los N primeros por grupo**, calcular **crecimientos** y **acumulados** en datos de monitoreo.
- Su costo está dominado por **ordenaciones**, que consumen memoria de trabajo y espacio temporal; entender cuándo pueden evitarse o compartirse es parte del diagnóstico de rendimiento.
- Una ventana mal definida (marco por defecto, empates, orden incompleto) produce **resultados incorrectos o no deterministas** sin ningún error.

---

## 2. Fundamentos y conceptos

### 2.1. Anatomía de una función de ventana

```sql
funcion(argumentos) OVER (
    [PARTITION BY expresion, ...]
    [ORDER BY expresion [ASC | DESC] [NULLS FIRST | NULLS LAST], ...]
    [cláusula_de_marco]
)
```

| Elemento | Función | Si se omite |
| --- | --- | --- |
| **Función** | Qué se calcula: un agregado (`SUM`, `AVG`, `COUNT`...) o una función de ventana propiamente dicha (`ROW_NUMBER`, `RANK`, `LAG`...) | Obligatoria |
| **`OVER`** | Indica que la función se evalúa como función de ventana | Sin `OVER`, un agregado es un agregado normal |
| **`PARTITION BY`** | Divide las filas en grupos independientes (particiones); la ventana de una fila nunca sale de su partición | Toda la consulta es una única partición |
| **`ORDER BY`** | Ordena las filas **dentro** de cada partición; define "anterior", "siguiente" y "hasta aquí" | Las filas de la partición no tienen orden; todas son "pares" entre sí |
| **Marco** (*frame*) | Subconjunto de la partición, relativo a la fila actual, sobre el que se calcula | Marco por defecto (sección 2.4) |

Términos clave:

- **Fila actual** (*current row*): la fila para la que se está calculando el valor.
- **Partición:** el conjunto de filas con los mismos valores de `PARTITION BY` que la fila actual. No tiene relación con el particionamiento de tablas.
- **Pares** (*peers*): filas de la partición con el **mismo valor** en todas las expresiones del `ORDER BY` de la ventana. Son importantes para `RANK` y para el marco `RANGE`.
- **Marco:** las filas, dentro de la partición, que intervienen en el cálculo para la fila actual.

### 2.2. Dónde se evalúan: el orden lógico

Las funciones de ventana se evalúan **después** de `WHERE`, `GROUP BY` y `HAVING`, y **antes** de `DISTINCT`, `ORDER BY` final y `LIMIT` (ver [S5D5](S5D5_CONSULTAS_COMPLEJAS.md), sección 2.1). Consecuencias:

- **Solo pueden aparecer en la lista del `SELECT` y en el `ORDER BY`** final. No pueden usarse en `WHERE`, `GROUP BY` ni `HAVING`.
- Para **filtrar por el resultado** de una función de ventana ("solo la fila con `ROW_NUMBER` = 1"), hay que calcularla en una **tabla derivada o CTE** y filtrar en la consulta externa. Ni PostgreSQL ni Oracle admiten la cláusula `QUALIFY` de otros motores.
- Ven las filas **ya filtradas** por el `WHERE`: un ranking calculado tras filtrar "solo 2026" es un ranking dentro de 2026.
- En una consulta con `GROUP BY`, operan sobre las **filas agrupadas**, y pueden contener agregados como argumento:

```sql
-- Porcentaje de cada región sobre el total: un agregado dentro de una función de ventana
SELECT region,
       SUM(total)                                   AS total_region,
       100 * SUM(total) / SUM(SUM(total)) OVER ()   AS porcentaje
FROM   venta
GROUP  BY region;
```

`SUM(SUM(total)) OVER ()` se lee de dentro hacia fuera: `SUM(total)` es el agregado por región del `GROUP BY`; el `SUM(...) OVER ()` externo suma esos totales sobre todas las filas agrupadas.

### 2.3. Tipos de funciones que pueden usarse con `OVER`

| Categoría | Ejemplos | ¿Usa el marco? | Tema |
| --- | --- | --- | --- |
| **Agregados como funciones de ventana** | `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`, `string_agg` / `LISTAGG`... | **Sí** | Este documento |
| **Numeración y ranking** | `ROW_NUMBER`, `RANK`, `DENSE_RANK` | No (usan la partición y el orden) | Este documento |
| **Distribución** | `NTILE`, `PERCENT_RANK`, `CUME_DIST` | No | [S6D2](S6D2_FUNCIONES_ANALITICAS.md) |
| **Desplazamiento** | `LAG`, `LEAD` | No (posición relativa en la partición) | [S6D2](S6D2_FUNCIONES_ANALITICAS.md) |
| **Valor dentro del marco** | `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE` | **Sí** | [S6D2](S6D2_FUNCIONES_ANALITICAS.md) |

Distinguir qué funciones usan el marco es importante: el marco solo afecta a los agregados y a las funciones de "valor dentro del marco". `ROW_NUMBER` o `LAG` dan el mismo resultado con cualquier marco.

### 2.4. El marco por defecto

El marco que se usa cuando **no se escribe** una cláusula de marco depende de si hay `ORDER BY` en la ventana:

| `ORDER BY` en la ventana | Marco por defecto | Efecto sobre `SUM(...) OVER (...)` |
| --- | --- | --- |
| **No** | Toda la partición | Total de la partición, igual en todas sus filas |
| **Sí** | `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | **Acumulado** desde el inicio de la partición hasta la fila actual **y sus pares** |

Este comportamiento, definido por el estándar y común a ambos motores, produce dos sorpresas frecuentes:

1. **Añadir un `ORDER BY` cambia el significado del agregado:** `SUM(total) OVER (PARTITION BY cliente_id)` es el total del cliente; `SUM(total) OVER (PARTITION BY cliente_id ORDER BY fecha)` es el **acumulado** hasta esa fecha.
2. **El marco por defecto es `RANGE`, no `ROWS`:** todas las filas **pares** (con la misma fecha) se incluyen a la vez. Si un cliente tiene dos pedidos el mismo día, **ambos** muestran el acumulado que incluye a los dos, en lugar de un acumulado fila a fila.

```text
cliente  fecha       total   SUM OVER (ORDER BY fecha)      SUM OVER (ORDER BY fecha ROWS ...)
-------  ----------  -----   -------------------------      -----------------------------------
  7      2026-03-01   100              100                               100
  7      2026-03-05    50              250   ← par                       150
  7      2026-03-05   100              250   ← par                       250
  7      2026-03-09    20              270                               270
```

Con `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, el acumulado avanza fila a fila, aunque el orden entre las dos filas del 5 de marzo **no está definido** (ver 5.3).

### 2.5. Modos de marco: `ROWS`, `RANGE` y `GROUPS`

El marco se define con un **modo** y unos **límites**:

```sql
{ ROWS | RANGE | GROUPS } BETWEEN inicio AND fin [EXCLUDE ...]
```

| Modo | Qué cuenta | Ejemplo `BETWEEN 2 PRECEDING AND CURRENT ROW` |
| --- | --- | --- |
| **`ROWS`** | Filas físicas | La fila actual y las 2 filas anteriores |
| **`RANGE`** | Valores de la expresión de orden | Las filas cuyo valor de orden está entre (valor actual − 2) y el valor actual, más todos los pares |
| **`GROUPS`** | Grupos de pares | El grupo de pares actual y los 2 grupos de pares anteriores |

Límites posibles:

| Límite | Significado |
| --- | --- |
| `UNBOUNDED PRECEDING` | Inicio de la partición |
| `n PRECEDING` | n filas / unidades de valor / grupos antes de la fila actual |
| `CURRENT ROW` | La fila actual (en `RANGE` y `GROUPS`: el inicio o el fin de su grupo de pares) |
| `n FOLLOWING` | n filas / unidades / grupos después |
| `UNBOUNDED FOLLOWING` | Fin de la partición |

Con **`RANGE` y un desplazamiento numérico o temporal** (por ejemplo, `RANGE BETWEEN INTERVAL '7' DAY PRECEDING AND CURRENT ROW`), la ventana se define **por valores**: "los pedidos de los últimos 7 días", con independencia de cuántas filas haya. Requiere una **única** expresión en el `ORDER BY`, de tipo numérico o de fecha/hora.

### 2.6. Exclusión de filas del marco

La cláusula **`EXCLUDE`** quita filas del marco ya definido:

| Opción | Excluye |
| --- | --- |
| `EXCLUDE NO OTHERS` | Nada (por defecto) |
| `EXCLUDE CURRENT ROW` | La fila actual |
| `EXCLUDE GROUP` | La fila actual y sus pares |
| `EXCLUDE TIES` | Los pares de la fila actual, pero no la propia fila |

Uso típico: comparar una fila con el promedio **de las demás** (`AVG(...) OVER (... EXCLUDE CURRENT ROW)`).

### 2.7. Soporte por motor y versión

| Característica | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Funciones de ventana básicas, `PARTITION BY`, `ORDER BY` | 8.4+ | 8i+ |
| Marco `ROWS` | 8.4+ | 8i+ |
| Marco `RANGE` con `UNBOUNDED`/`CURRENT ROW` | 8.4+ | 8i+ |
| Marco `RANGE` con desplazamiento (`n PRECEDING`, intervalos) | **11+** | Sí (desde sus primeras versiones de funciones analíticas) |
| Marco `GROUPS` | **11+** | **21c+** |
| `EXCLUDE` | **11+** | **21c+** |
| Ventanas con nombre (cláusula `WINDOW`) | 8.4+ | **21c+** |
| `FILTER (WHERE ...)` en agregados de ventana | 9.4+ | No |
| `DISTINCT` en agregados de ventana (`COUNT(DISTINCT x) OVER (...)`) | **No** | Sí, solo sin `ORDER BY` en la ventana |
| `IGNORE NULLS` / `RESPECT NULLS` (en funciones como `LAG`, `FIRST_VALUE`) | No admitido en las versiones de referencia; se resuelve con otras técnicas | Sí |

Las diferencias de versión importan especialmente en Oracle: código que use `GROUPS`, `EXCLUDE` o la cláusula `WINDOW` no funciona en **19c**, que sigue siendo una versión de soporte extendido muy extendida en producción.

---

## 3. Arquitectura y componentes

### 3.1. Operadores de ventana en los planes

| Concepto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Operador que calcula las funciones de ventana | **`WindowAgg`** | **`WINDOW SORT`**, **`WINDOW BUFFER`**, **`WINDOW NOSORT`** |
| Ordenación previa por `PARTITION BY` + `ORDER BY` | `Sort` (o `Incremental Sort`) bajo el `WindowAgg` | Incluida en `WINDOW SORT` |
| Sin ordenación (entrada ya ordenada por un índice) | `WindowAgg` directamente sobre `Index Scan` | `WINDOW NOSORT` |
| Ventana sin `ORDER BY` ni `PARTITION BY` (toda la consulta) | `WindowAgg` sin ordenación | `WINDOW BUFFER` |
| Optimización de top-N por ranking | `Run Condition` en el `WindowAgg` (15+) | `WINDOW SORT PUSHED RANK`, `WINDOW NOSORT STOPKEY` |
| Almacenamiento intermedio de la partición | **tuplestore** (memoria hasta `work_mem`, luego disco) | Área de trabajo en la **PGA**, luego tablespace temporal |

### 3.2. Ventanas distintas en la misma consulta

Cada **especificación de ventana distinta** (combinación de `PARTITION BY`, `ORDER BY` y marco) se calcula con su propio operador:

- Si dos ventanas tienen **el mismo `PARTITION BY` y `ORDER BY`** (aunque distinto marco), pueden compartir la ordenación y, a menudo, el mismo operador.
- Si una ventana tiene un orden **compatible** con otra (por ejemplo, `PARTITION BY a ORDER BY b` y `PARTITION BY a`), el motor puede ordenar una vez por `(a, b)` y calcular ambas.
- Si las ventanas son **incompatibles** (`PARTITION BY cliente` y `PARTITION BY producto`), hace falta **una ordenación por cada una**: el plan muestra varios `WindowAgg` encadenados, cada uno con su `Sort` (PostgreSQL), o varias operaciones `WINDOW SORT` (Oracle).

PostgreSQL ordena las ventanas para minimizar el número de ordenaciones (agrupando las que comparten prefijo de orden); Oracle hace lo propio con sus **grupos de ordenación**. Aun así, una consulta con cinco ventanas distintas sobre millones de filas puede implicar cinco ordenaciones completas.

### 3.3. Ventanas con nombre

La cláusula **`WINDOW`** define una ventana una vez y permite reutilizarla:

```sql
SELECT pedido_id, cliente_id, fecha, total,
       SUM(total)   OVER w AS acumulado,
       COUNT(*)     OVER w AS numero_pedido,
       ROW_NUMBER() OVER w AS fila
FROM   pedido
WINDOW w AS (PARTITION BY cliente_id ORDER BY fecha, pedido_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW);
```

- Mejora la legibilidad y garantiza que todas las funciones usan **exactamente** la misma ventana (lo que facilita compartir la ordenación).
- Una ventana con nombre puede servir de base para otra que añade elementos: `OVER (w ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` toma la partición y el orden de `w`, siempre que `w` no defina ya un marco.
- **PostgreSQL** la admite desde la 8.4; **Oracle** desde **21c**.

---

## 4. Funcionamiento interno

### 4.1. Ejecución paso a paso

Para una consulta con `SUM(total) OVER (PARTITION BY cliente_id ORDER BY fecha ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`:

1. **Obtención de filas:** se ejecutan `FROM`, `WHERE`, `GROUP BY` y `HAVING`.
2. **Ordenación:** las filas se ordenan por `(cliente_id, fecha)`: primero las columnas de `PARTITION BY`, después las de `ORDER BY`. Si llegan ya ordenadas (desde un índice adecuado), este paso se omite.
3. **Recorrido por particiones:** el operador de ventana lee las filas en orden; cuando cambia `cliente_id`, empieza una partición nueva y **reinicia** los acumuladores.
4. **Cálculo por fila:** para cada fila, determina su marco y calcula el valor. En un acumulado con `ROWS ... CURRENT ROW`, basta con **sumar la fila actual al acumulado anterior**: una operación por fila.
5. **Almacenamiento de la partición:** si el marco necesita filas **posteriores** a la actual (por ejemplo, `FOLLOWING`, o el total de la partición), el operador guarda la partición (o la parte necesaria) en el almacenamiento intermedio antes de producir resultados.
6. **Salida:** cada fila sale con las columnas originales y los valores calculados.

El costo total suele ser **una ordenación + un recorrido lineal**, frente al costo de las alternativas sin funciones de ventana (sección 4.4).

### 4.2. Agregados con marco móvil

Para un marco que **se desplaza** (por ejemplo, `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`, una media móvil de 7 filas), recalcular el agregado desde cero en cada fila costaría `n × tamaño del marco`. Los motores lo optimizan:

- **Agregados invertibles** (`SUM`, `COUNT`, `AVG`): al avanzar una fila, se **suma** la que entra y se **resta** la que sale. PostgreSQL implementa esto con las **funciones de transición inversa** (*moving-aggregate mode*) que declaran los agregados que lo admiten; Oracle aplica optimizaciones equivalentes.
- **Agregados no invertibles** (`MIN`, `MAX`): no se puede "quitar" un valor de un máximo sin conocer el resto; el motor debe **recalcular** sobre el marco cuando sale el valor extremo, con un costo mayor.
- **Agregados de usuario** (PostgreSQL): solo se benefician si se definen con función de transición inversa (`MSFUNC`/`MINVFUNC` en `CREATE AGGREGATE`).

En **PostgreSQL**, un marco cuyo inicio **no** es `UNBOUNDED PRECEDING` y cuyo agregado no tiene transición inversa obliga a recalcular el agregado para cada fila, lo que puede ser muy costoso con marcos grandes.

### 4.3. Optimización de top-N por grupo

El patrón "las N primeras filas de cada grupo" se escribe así:

```sql
SELECT *
FROM  (SELECT p.*,
              ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY fecha DESC) AS rn
       FROM   pedido p) t
WHERE  rn <= 3;
```

Sin optimización, el motor numeraría **todas** las filas y descartaría después las que tienen `rn > 3`. Ambos motores pueden hacerlo mejor:

- **Oracle — `WINDOW SORT PUSHED RANK`:** el filtro `rn <= 3` se "empuja" dentro de la ordenación; durante la ordenación de cada partición, solo se conservan las **3 primeras filas**, lo que reduce mucho la memoria y el trabajo. Con un índice adecuado, puede aparecer `WINDOW NOSORT STOPKEY`, que detiene la lectura en cuanto tiene las filas necesarias.
- **PostgreSQL 15+ — condición de ejecución (*run condition*):** para `ROW_NUMBER`, `RANK`, `DENSE_RANK` y `COUNT(*)` (funciones **monótonas**: su valor solo crece dentro de la partición), el planificador traslada filtros como `rn <= 3` al `WindowAgg`. Cuando la condición deja de cumplirse dentro de una partición, el operador **deja de calcular** para esa partición (con `PARTITION BY`, sigue leyendo las filas de la partición pero sin evaluarlas; sin `PARTITION BY`, termina la ejecución). En el plan aparece `Run Condition: (row_number() OVER (...) <= 3)`. La ordenación completa, sin embargo, sigue siendo necesaria si no la proporciona un índice.

Para obtener los N primeros por grupo cuando hay **pocos grupos con muchas filas** y un índice sobre `(cliente_id, fecha)`, un join lateral ([S5D1](S5D1_JOIN_AVANZADOS.md), sección 6.4) puede ser aún más eficiente, porque lee solo N entradas del índice por grupo en lugar de ordenar todo.

### 4.4. Comparación con las alternativas sin funciones de ventana

Un **acumulado** sin funciones de ventana se escribe con una subconsulta correlacionada o una autounión:

```sql
-- Acumulado con subconsulta correlacionada
SELECT p.pedido_id, p.cliente_id, p.fecha, p.total,
       (SELECT SUM(p2.total)
        FROM   pedido p2
        WHERE  p2.cliente_id = p.cliente_id
        AND   (p2.fecha < p.fecha OR (p2.fecha = p.fecha AND p2.pedido_id <= p.pedido_id))) AS acumulado
FROM   pedido p;
```

Para un cliente con *k* pedidos, la subconsulta suma 1, 2, 3, ..., *k* filas: en total, del orden de *k²/2* lecturas. Con 10 000 pedidos por cliente, son unos 50 millones de lecturas **por cliente**. La función de ventana equivalente hace **una ordenación y una pasada**:

```sql
SELECT pedido_id, cliente_id, fecha, total,
       SUM(total) OVER (PARTITION BY cliente_id ORDER BY fecha, pedido_id
                        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS acumulado
FROM   pedido;
```

Además de más rápida, es más legible y menos propensa a errores en la condición de desempate.

### 4.5. Memoria y espacio temporal

- La **ordenación** previa usa memoria de trabajo (`work_mem` en PostgreSQL; PGA en Oracle) y, si no cabe, espacio temporal en disco, igual que un `ORDER BY` o un merge join ([S5D1](S5D1_JOIN_AVANZADOS.md), sección 4.7).
- El **almacenamiento de la partición** solo es necesario cuando el marco incluye filas posteriores o toda la partición. Una partición enorme (por ejemplo, `OVER ()` sobre toda una tabla de cientos de millones de filas con un marco que llega hasta el final) puede escribirse completa en disco.
- En **PostgreSQL**, `EXPLAIN (ANALYZE)` muestra el método de ordenación (`quicksort` en memoria, `external merge` en disco); las versiones recientes muestran además el uso de almacenamiento del propio `WindowAgg` (memoria o disco), según la versión.
- En **Oracle**, el uso de memoria y disco de `WINDOW SORT` se observa en `V$SQL_WORKAREA` y en las estadísticas de ejecución del plan (`OMem`, `1Mem`, `Used-Mem`, `Used-Tmp` con `DBMS_XPLAN.DISPLAY_CURSOR(format => 'ALLSTATS LAST')`).

---

## 5. Conceptos técnicos importantes

### 5.1. Funciones de numeración y ranking

Las tres funciones básicas asignan un número a cada fila según el `ORDER BY` de la ventana. Se diferencian en el tratamiento de los **empates** (filas pares):

| Función | Empates | Ejemplo con valores 100, 90, 90, 80 |
| --- | --- | --- |
| `ROW_NUMBER()` | Números distintos; el orden entre empatados es **arbitrario** | 1, 2, 3, 4 |
| `RANK()` | Mismo número; **salta** posiciones después del empate | 1, 2, 2, 4 |
| `DENSE_RANK()` | Mismo número; **no salta** posiciones | 1, 2, 2, 3 |

Elección según la pregunta:

- "La fila más reciente de cada cliente, exactamente una" → `ROW_NUMBER` con un orden **desempatado** por una clave.
- "Los productos en el podio, incluidos los empates" → `RANK` (o `DENSE_RANK`) `<= 3`.
- "Las 3 primeras **puntuaciones distintas**" → `DENSE_RANK <= 3`.

Las funciones de ranking **ignoran el marco**, pero necesitan `ORDER BY` en la ventana para tener sentido. En **Oracle**, las tres lo exigen sintácticamente (`ORA-30485: missing ORDER BY expression in the window specification`). En **PostgreSQL** pueden escribirse sin él: `ROW_NUMBER() OVER ()` asigna números en un orden arbitrario, y `RANK()` sin orden devuelve 1 para todas las filas, porque todas son pares.

### 5.2. NULL en el orden de la ventana

Las reglas de ordenación de NULL de cada motor se aplican también dentro de las ventanas:

- **PostgreSQL** y **Oracle** consideran NULL **mayor** que cualquier valor por defecto: en orden ascendente, los NULL van **al final**; en descendente, **al principio**.
- Un ranking `ORDER BY ventas DESC` pone en primer lugar a las filas con ventas **NULL**, lo que rara vez es lo deseado. Se corrige con `NULLS LAST` (admitido por ambos motores).
- Los NULL de las columnas de `PARTITION BY` forman **una única partición**.
- Los agregados de ventana ignoran los NULL igual que los agregados normales: un `AVG` móvil sobre un marco con NULL divide entre los valores no nulos.

### 5.3. Determinismo

Una función de ventana es **determinista** solo si el `ORDER BY` de la ventana define un **orden total** dentro de cada partición (sin empates), o si la función trata los empates de forma determinista (`RANK`, `DENSE_RANK`, marco `RANGE`/`GROUPS`).

Situaciones no deterministas:

- `ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY fecha)` con dos pedidos el mismo día: cuál recibe el 1 depende del orden físico de lectura, que puede cambiar entre ejecuciones, tras un `VACUUM FULL`, una reorganización o en ejecución paralela.
- Acumulados con `ROWS` sobre un orden con empates.
- Eliminación de duplicados con `ROW_NUMBER() = 1` sin criterio de desempate: la fila que "sobrevive" puede variar.

La solución es añadir al `ORDER BY` de la ventana una **columna única** como último criterio (normalmente la clave primaria): `ORDER BY fecha, pedido_id`.

### 5.4. Relación entre el `ORDER BY` de la ventana y el de la consulta

El `ORDER BY` dentro de `OVER (...)` **solo** define el orden para el cálculo de la ventana. **No garantiza** el orden del resultado final:

- Aunque en la práctica el resultado suela salir en el orden de la última ventana calculada, depende del plan y puede cambiar.
- Si el resultado debe salir ordenado, hace falta un `ORDER BY` en la consulta. Si coincide con el de la ventana, el motor puede **reutilizar** la ordenación y no ordenar dos veces.

### 5.5. Funciones de ventana y paralelismo

- **Oracle** paraleliza las funciones de ventana distribuyendo las filas entre los procesos según las columnas de `PARTITION BY` (cada proceso calcula particiones completas). Las ventanas **sin** `PARTITION BY` limitan el paralelismo de ese paso.
- **PostgreSQL** puede ejecutar en paralelo la parte de la consulta que está por debajo del `WindowAgg` (lecturas, joins, agregaciones), pero el **`WindowAgg` se ejecuta en un solo proceso**, después de reunir las filas (`Gather Merge`). En consultas analíticas muy grandes, puede convertirse en el cuello de botella.

### 5.6. Índices que ayudan a las funciones de ventana

Un índice cuyas columnas coinciden con `PARTITION BY` + `ORDER BY` de la ventana (en ese orden y con el mismo sentido) permite al motor **leer las filas ya ordenadas** y evitar la ordenación:

- Índice `pedido (cliente_id, fecha)` para `OVER (PARTITION BY cliente_id ORDER BY fecha)`.
- Es especialmente útil cuando la consulta además limita el número de filas (top-N), porque permite detener la lectura pronto (`WINDOW NOSORT STOPKEY` en Oracle).
- Para lecturas masivas de toda la tabla, recorrer un índice y acceder a la tabla fila a fila puede ser **más lento** que leer la tabla completa y ordenarla; el optimizador decide por costo.

### 5.7. Funciones de ventana frente a otras técnicas

| Problema | Técnica tradicional | Con funciones de ventana |
| --- | --- | --- |
| Total del grupo junto al detalle | Join con tabla derivada agregada | `SUM(...) OVER (PARTITION BY ...)` |
| Acumulado | Subconsulta correlacionada o autounión (costo cuadrático) | `SUM(...) OVER (... ORDER BY ... ROWS ...)` |
| Ranking | Subconsulta que cuenta cuántos son mayores | `RANK()`, `DENSE_RANK()` |
| Primeras N filas por grupo | Subconsulta correlacionada con conteo, o `LATERAL` | `ROW_NUMBER()` + filtro; o `LATERAL` |
| Eliminar duplicados conservando una fila | `DISTINCT ON` (PostgreSQL), autounión con `MIN(id)` | `ROW_NUMBER()` + filtro |
| Porcentaje sobre el total | Subconsulta escalar con el total | `x / SUM(x) OVER ()` |

---

## 6. Ejemplos ilustrativos

### 6.1. Detalle y contexto en la misma fila

```sql
SELECT pedido_id,
       cliente_id,
       fecha,
       total,
       SUM(total)  OVER (PARTITION BY cliente_id)                 AS total_cliente,
       ROUND(100 * total / SUM(total) OVER (PARTITION BY cliente_id), 2) AS pct_del_cliente,
       AVG(total)  OVER ()                                        AS promedio_general,
       COUNT(*)    OVER (PARTITION BY cliente_id)                 AS pedidos_del_cliente
FROM   pedido
WHERE  fecha >= DATE '2026-01-01';
```

Cada fila conserva su pedido y añade: el total de su cliente, el peso del pedido en ese total, el promedio de todos los pedidos filtrados y el número de pedidos de su cliente. `OVER ()` (ventana vacía) significa "todas las filas del resultado".

### 6.2. Acumulado y media móvil

```sql
SELECT fecha,
       ventas_dia,
       SUM(ventas_dia) OVER (ORDER BY fecha
                             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS acumulado_anual,
       AVG(ventas_dia) OVER (ORDER BY fecha
                             ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)         AS media_movil_7_filas,
       AVG(ventas_dia) OVER (ORDER BY fecha
                             RANGE BETWEEN INTERVAL '6' DAY PRECEDING AND CURRENT ROW) AS media_movil_7_dias
FROM   ventas_diarias
WHERE  fecha >= DATE '2026-01-01';
```

- `media_movil_7_filas` promedia las 7 últimas **filas**: si faltan días (sin ventas, sin fila), abarca más de 7 días de calendario.
- `media_movil_7_dias` promedia las filas de los últimos 7 **días** de calendario, haya las filas que haya. Es la forma correcta cuando la serie tiene huecos. En PostgreSQL requiere la versión 11+.
- Las primeras filas del año tienen marcos incompletos (menos de 7 filas): el promedio se calcula sobre las disponibles.

### 6.3. Comparación de `ROW_NUMBER`, `RANK` y `DENSE_RANK`

```sql
SELECT vendedor, ventas,
       ROW_NUMBER() OVER (ORDER BY ventas DESC NULLS LAST, vendedor) AS row_number,
       RANK()       OVER (ORDER BY ventas DESC NULLS LAST)           AS rank,
       DENSE_RANK() OVER (ORDER BY ventas DESC NULLS LAST)           AS dense_rank
FROM   resumen_vendedor;
```

```text
vendedor  ventas  row_number  rank  dense_rank
--------  ------  ----------  ----  ----------
Ana        900        1         1       1
Luis       750        2         2       2
Marta      750        3         2       2
Pedro      600        4         4       3
Sofía     NULL        5         5       4
```

`ROW_NUMBER` desempata por `vendedor` para ser determinista; `NULLS LAST` evita que Sofía, sin ventas registradas, encabece el ranking.

### 6.4. Eliminar duplicados conservando la fila más reciente

```sql
-- Identificar duplicados de cliente por documento, conservando el registro más reciente
WITH numerados AS (
    SELECT cliente_id,
           documento,
           fecha_alta,
           ROW_NUMBER() OVER (PARTITION BY documento
                              ORDER BY fecha_alta DESC, cliente_id DESC) AS rn
    FROM   cliente
)
SELECT cliente_id, documento, fecha_alta
FROM   numerados
WHERE  rn > 1;            -- filas que sobran: candidatas a eliminar o fusionar
```

```sql
-- PostgreSQL: eliminación de los duplicados identificados
DELETE FROM cliente c
USING (SELECT cliente_id,
              ROW_NUMBER() OVER (PARTITION BY documento
                                 ORDER BY fecha_alta DESC, cliente_id DESC) AS rn
       FROM   cliente) d
WHERE  c.cliente_id = d.cliente_id
AND    d.rn > 1;
```

```sql
-- Oracle: eliminación por ROWID
DELETE FROM cliente
WHERE  ROWID IN (SELECT rid
                 FROM  (SELECT ROWID AS rid,
                               ROW_NUMBER() OVER (PARTITION BY documento
                                                  ORDER BY fecha_alta DESC, cliente_id DESC) AS rn
                        FROM   cliente)
                 WHERE  rn > 1);
```

Es una de las tareas más frecuentes del DBA antes de crear una restricción `UNIQUE` sobre datos existentes ([S4D4](S4D4_RESTRICCIONES.md)). Siempre se ejecuta primero la consulta de identificación y, en producción, con respaldo previo de las filas afectadas y teniendo en cuenta las claves foráneas que las referencian.

### 6.5. Top-N por grupo y su plan

```sql
SELECT *
FROM  (SELECT p.pedido_id, p.cliente_id, p.fecha, p.total,
              ROW_NUMBER() OVER (PARTITION BY p.cliente_id
                                 ORDER BY p.total DESC, p.pedido_id) AS rn
       FROM   pedido p) t
WHERE  t.rn <= 3;
```

```text
-- PostgreSQL 15+ (ilustrativo)
Subquery Scan on t  (actual rows=150000 loops=1)
  Filter: (t.rn <= 3)
  ->  WindowAgg  (actual rows=150000 loops=1)
        Run Condition: (row_number() OVER (?) <= 3)
        ->  Sort  (actual rows=1000000 loops=1)
              Sort Key: p.cliente_id, p.total DESC, p.pedido_id
              Sort Method: external merge  Disk: 41200kB
              ->  Seq Scan on pedido p  (actual rows=1000000 loops=1)
```

```text
-- Oracle (ilustrativo)
-----------------------------------------------------------------
| Id | Operation                 | Name   | A-Rows | Used-Mem |
-----------------------------------------------------------------
|  0 | SELECT STATEMENT          |        |   150K |          |
|* 1 |  VIEW                     |        |   150K |          |
|* 2 |   WINDOW SORT PUSHED RANK |        |   150K |  9216K   |
|  3 |    TABLE ACCESS FULL      | PEDIDO |  1000K |          |
-----------------------------------------------------------------
Predicate Information:
   1 - filter("RN"<=3)
   2 - filter(ROW_NUMBER() OVER (PARTITION BY "P"."CLIENTE_ID" ORDER BY ...) <= 3)
```

Planes ilustrativos con 50 000 clientes y un millón de pedidos. En PostgreSQL, la condición de ejecución evita calcular más allá de la tercera fila de cada cliente, pero la ordenación del millón de filas sigue siendo necesaria (y en este caso se desborda a disco). En Oracle, `PUSHED RANK` conserva solo 3 filas por cliente durante la ordenación, por lo que la memoria usada es mucho menor.

### 6.6. Ventanas incompatibles en la misma consulta

```sql
SELECT pedido_id, cliente_id, producto_id, total,
       SUM(total) OVER (PARTITION BY cliente_id)  AS total_cliente,
       SUM(total) OVER (PARTITION BY producto_id) AS total_producto
FROM   linea_resumen;
```

```text
-- PostgreSQL (ilustrativo)
WindowAgg                                   ← ventana por producto
  ->  Sort  (Sort Key: producto_id)
        ->  WindowAgg                       ← ventana por cliente
              ->  Sort  (Sort Key: cliente_id)
                    ->  Seq Scan on linea_resumen
```

Dos particiones distintas exigen **dos ordenaciones** completas. Si el cálculo por producto solo se necesita como referencia, puede resultar más barato calcularlo con un `GROUP BY` en una CTE y unirlo (un hash join suele ser más barato que una segunda ordenación de todas las filas).

### 6.7. Marcos `GROUPS` y `EXCLUDE`

```sql
-- PostgreSQL 11+ / Oracle 21c+
-- Para cada día, compararlo con el promedio de los otros pedidos del mismo cliente
SELECT cliente_id, fecha, total,
       AVG(total) OVER (PARTITION BY cliente_id
                        ORDER BY fecha
                        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
                        EXCLUDE CURRENT ROW) AS promedio_resto,
       SUM(total) OVER (PARTITION BY cliente_id
                        ORDER BY fecha
                        GROUPS BETWEEN 1 PRECEDING AND CURRENT ROW) AS total_ultimos_2_dias_con_pedidos
FROM   pedido;
```

- `EXCLUDE CURRENT ROW` calcula el promedio de los **demás** pedidos del cliente, útil para detectar valores atípicos.
- `GROUPS BETWEEN 1 PRECEDING AND CURRENT ROW` suma los pedidos del **grupo de fecha actual y del anterior con pedidos**: si el cliente compró tres veces un día y dos el día anterior con pedidos, suma las cinco, independientemente de cuántos días de calendario haya entre ambos.

---

## 7. Enfoque profesional DBA

- **Proponer funciones de ventana** en lugar de subconsultas correlacionadas y autouniones para acumulados, rankings y totales por grupo: es una de las reescrituras con mayor impacto en rendimiento.
- **Revisar los marcos implícitos:** en cada agregado de ventana con `ORDER BY`, comprobar si el marco por defecto (`RANGE ... CURRENT ROW`, con pares) es realmente el deseado o si debe ser `ROWS` explícito.
- **Exigir determinismo:** desempates por clave en los `ORDER BY` de las ventanas, sobre todo en procesos de deduplicación y en informes oficiales.
- **Leer los operadores de ventana en los planes:** número de `WindowAgg` / `WINDOW SORT`, ordenaciones asociadas, uso de disco, `Run Condition` (PostgreSQL 15+) y `PUSHED RANK` / `NOSORT` (Oracle).
- **Dimensionar memoria de trabajo** para consultas analíticas con ventanas sobre grandes volúmenes, preferiblemente por rol o por sesión, y vigilar los desbordamientos a disco.
- **Considerar índices** alineados con `PARTITION BY` + `ORDER BY` para consultas de top-N frecuentes, y el join lateral como alternativa cuando hay pocos grupos con muchas filas.
- **Conocer el soporte por versión:** `GROUPS`, `EXCLUDE` y la cláusula `WINDOW` no existen en Oracle 19c; `RANGE` con desplazamientos requiere PostgreSQL 11+. Es un punto de revisión en código que se comparte entre entornos o se migra.
- **Usarlas en las tareas propias del DBA:** deduplicación antes de crear restricciones únicas, análisis de crecimiento de tablas y tablespaces a partir de históricos, detección de picos en métricas de monitoreo, y ranking de consultas por consumo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Añadir `ORDER BY` a una ventana de agregado | El total se convierte en acumulado | Ser consciente del marco por defecto |
| Marco por defecto `RANGE` con empates | Acumulados que avanzan por grupos de pares, no por filas | `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` explícito |
| `ROWS` con orden no único | Resultado no determinista | Desempate por clave en el `ORDER BY` |
| `ROW_NUMBER` sin desempate en deduplicación | Fila conservada distinta entre ejecuciones | Desempate por clave |
| Función de ventana en el `WHERE` | Error de compilación | Calcular en tabla derivada o CTE y filtrar fuera |
| Ranking descendente con NULL | Filas sin valor encabezan el ranking | `NULLS LAST` |
| Varias ventanas con particiones distintas | Una ordenación completa por ventana | Unificar ventanas, o calcular algunas con `GROUP BY` + join |
| Marco móvil con `MIN`/`MAX` o agregados sin transición inversa | Recalcular en cada fila, costo elevado | Evaluar tamaño del marco y alternativas |
| `OVER ()` con marco hasta el final sobre tablas enormes | Almacenamiento completo de la partición en disco | Calcular el total por separado |
| Media móvil por filas en series con huecos | Abarca más tiempo del esperado | `RANGE` con intervalo, o completar la serie |
| `GROUPS`, `EXCLUDE`, `WINDOW` en Oracle 19c | Error de sintaxis | Requieren 21c+; reescribir para 19c |
| `COUNT(DISTINCT ...) OVER (...)` en PostgreSQL | No admitido | Subconsulta con `DISTINCT` o combinaciones de `DENSE_RANK` |
| `IGNORE NULLS` en PostgreSQL | No admitido | Técnicas alternativas (ver [S6D2](S6D2_FUNCIONES_ANALITICAS.md)) |
| Suponer que el resultado sale en el orden de la ventana | Orden no garantizado | `ORDER BY` en la consulta |
| `WindowAgg` en PostgreSQL con grandes volúmenes | Paso no paralelizado | Reducir filas antes de la ventana; considerar preagregación |
| Top-N por grupo con pocos grupos y muchas filas | Ordenación de toda la tabla | Join lateral con índice |

---

## 9. Resumen conceptual

- Una **función de ventana** calcula un valor para cada fila a partir de un conjunto de filas relacionadas (su **ventana**), **sin colapsar** las filas como hace `GROUP BY`.
- Su sintaxis es `funcion(...) OVER (PARTITION BY ... ORDER BY ... marco)`: la **partición** delimita grupos independientes, el **orden** define la secuencia dentro de cada partición y el **marco** el subconjunto de filas que interviene en el cálculo.
- Se evalúan **después** de `WHERE`, `GROUP BY` y `HAVING`: solo pueden aparecer en el `SELECT` y en el `ORDER BY`; para filtrar por ellas se usa una tabla derivada o CTE.
- **Marco por defecto:** sin `ORDER BY`, toda la partición; con `ORDER BY`, `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, que incluye a los **pares** de la fila actual.
- **`ROWS`** cuenta filas, **`RANGE`** valores (permite ventanas temporales) y **`GROUPS`** grupos de pares; **`EXCLUDE`** quita filas del marco. `GROUPS`, `EXCLUDE` y la cláusula `WINDOW` requieren **Oracle 21c+** y **PostgreSQL 11+** (la cláusula `WINDOW`, PostgreSQL 8.4+).
- `ROW_NUMBER` numera sin repetir; `RANK` repite y salta; `DENSE_RANK` repite sin saltar.
- Internamente, el motor **ordena** por `PARTITION BY` + `ORDER BY` y recorre las filas una vez (`WindowAgg` en PostgreSQL; `WINDOW SORT` / `WINDOW NOSORT` / `WINDOW BUFFER` en Oracle). Cada ventana incompatible añade una ordenación.
- Los acumulados y agregados móviles invertibles cuestan **una operación por fila**, frente al costo cuadrático de las subconsultas correlacionadas equivalentes.
- El **top-N por grupo** se optimiza con `WINDOW SORT PUSHED RANK` (Oracle) y con la **condición de ejecución** del `WindowAgg` (PostgreSQL 15+).
- El resultado es **determinista** solo si el orden de la ventana no tiene empates o la función los trata de forma determinista: desempatar siempre por una clave.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Window Functions (tutorial)](https://www.postgresql.org/docs/current/tutorial-window.html)
- [PostgreSQL — Window Function Calls (sintaxis, marcos, `EXCLUDE`)](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
- [PostgreSQL — Window Functions (lista de funciones)](https://www.postgresql.org/docs/current/functions-window.html)
- [PostgreSQL — SELECT: WINDOW Clause](https://www.postgresql.org/docs/current/sql-select.html#SQL-WINDOW)
- [PostgreSQL — Window Function Processing (orden lógico)](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-WINDOW)
- [PostgreSQL — CREATE AGGREGATE (moving-aggregate mode)](https://www.postgresql.org/docs/current/sql-createaggregate.html)
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL 11 — Release Notes (`RANGE` con desplazamiento, `GROUPS`, `EXCLUDE`)](https://www.postgresql.org/docs/11/release-11.html)
- [PostgreSQL 15 — Release Notes (condiciones de ejecución en `WindowAgg`)](https://www.postgresql.org/docs/15/release-15.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Analytic Functions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Analytic-Functions.html)
- [Oracle Database 19c — Data Warehousing Guide: SQL for Analysis and Reporting](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-analysis-reporting-data-warehouses.html)
- [Oracle Database 21c — SQL Language Reference: Analytic Functions (`GROUPS`, `EXCLUDE`, cláusula `WINDOW`)](https://docs.oracle.com/en/database/oracle/oracle-database/21/sqlrf/Analytic-Functions.html)
- [Oracle Database 19c — SQL Language Reference: ROW_NUMBER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ROW_NUMBER.html)
- [Oracle Database 19c — SQL Language Reference: RANK](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/RANK.html)
- [Oracle Database 19c — SQL Language Reference: DENSE_RANK](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/DENSE_RANK.html)
- [Oracle Database 19c — SQL Tuning Guide: Reading Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/reading-execution-plans.html)
- [Oracle Database 19c — VLDB and Partitioning Guide: Parallel Execution (distribución de filas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/parallel-exec-intro.html)

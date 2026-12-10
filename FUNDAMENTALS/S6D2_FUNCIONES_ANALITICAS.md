# Funciones analíticas

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** el mecanismo de las funciones de ventana (`OVER`, `PARTITION BY`, `ORDER BY`, marcos `ROWS`/`RANGE`/`GROUPS`, `EXCLUDE`), los agregados como funciones de ventana y las funciones de numeración (`ROW_NUMBER`, `RANK`, `DENSE_RANK`) se estudiaron en [S6D1](S6D1_WINDOW_FUNCTIONS.md). Este documento desarrolla el resto de las **funciones analíticas**: de **desplazamiento** (`LAG`, `LEAD`), de **valor dentro del marco** (`FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`), de **distribución** (`NTILE`, `PERCENT_RANK`, `CUME_DIST`, `RATIO_TO_REPORT`), **estadísticas** y de **percentiles**, el tratamiento de NULL (`IGNORE NULLS`), y los **patrones de análisis** que resuelven: variaciones entre periodos, huecos e islas, sesiones, relleno de valores, deltas de contadores acumulados y análisis de Pareto. También se presenta `MATCH_RECOGNIZE`, propio de Oracle. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Las **funciones analíticas** son funciones de ventana que, en lugar de sumar o contar, **relacionan cada fila con otras filas concretas de su partición** o **sitúan la fila dentro de la distribución** de su partición:

- ¿Cuál era el valor **en la fila anterior**? ¿Y en la siguiente? → desplazamiento.
- ¿Cuál fue el **primer** o el **último** valor del periodo? → valor dentro del marco.
- ¿En qué **cuartil**, **percentil** o **posición relativa** está esta fila? → distribución.
- ¿Qué **porcentaje** del total representa? → proporción.

"Funciones analíticas" es el término con el que **Oracle** denomina a todas sus funciones de ventana desde la versión 8i; el estándar SQL y **PostgreSQL** hablan de *window functions*. En este documento se usa "analíticas" para el grupo de funciones que no se estudiaron en [S6D1](S6D1_WINDOW_FUNCTIONS.md).

Antes de estas funciones, preguntas como "variación respecto al mes anterior" exigían **autouniones** (unir la tabla consigo misma desplazando una fecha) o subconsultas correlacionadas, con un costo alto y lógica frágil ante huecos en los datos. Con las funciones analíticas, la misma pregunta se resuelve con **una ordenación y una pasada**.

Para un DBA, estas funciones no son solo una herramienta para analistas de negocio:

- Gran parte de los **datos de monitoreo** de una base de datos son **contadores acumulados** (lecturas, transacciones, bytes de WAL o redo) que solo tienen sentido como **diferencias entre muestras**: `LAG` es la herramienta natural.
- El análisis de **crecimiento** (tablas, tablespaces, archivos WAL), la detección de **huecos** (en secuencias, en copias de seguridad, en series de muestras), la identificación de **picos** y la agrupación de eventos en **sesiones** son problemas de funciones analíticas.
- Su rendimiento depende de cuántas filas deba **retener** el operador de ventana, lo que varía según la función.

---

## 2. Fundamentos y conceptos

### 2.1. Funciones de desplazamiento: `LAG` y `LEAD`

```sql
LAG  (expresion [, desplazamiento [, valor_por_defecto]]) OVER ([PARTITION BY ...] ORDER BY ...)
LEAD (expresion [, desplazamiento [, valor_por_defecto]]) OVER ([PARTITION BY ...] ORDER BY ...)
```

- **`LAG`** devuelve el valor de la expresión en la fila situada `desplazamiento` posiciones **antes** de la actual dentro de la partición (por defecto, 1).
- **`LEAD`** devuelve el valor de la fila situada `desplazamiento` posiciones **después**.
- Si esa fila no existe (primera o última fila de la partición), devuelven `valor_por_defecto` o, si no se indica, **NULL**.
- **Ignoran el marco**: la posición es relativa a la partición ordenada, no al marco.
- Requieren `ORDER BY` en la ventana para tener sentido (Oracle lo exige).

```text
mes      ventas   LAG(ventas)   LEAD(ventas)   LAG(ventas, 12)
-------  ------   -----------   ------------   ---------------
2026-01    100        NULL           120            (enero 2025)
2026-02    120         100           90             (febrero 2025)
2026-03     90         120          NULL            (marzo 2025)
```

**Importante:** `LAG` devuelve la fila **anterior en el orden**, no "el periodo anterior en el calendario". Si falta un mes en los datos, `LAG` devuelve el último mes existente. Para comparar con el periodo calendario exacto, hay que **completar la serie** (sección 5.3) o usar un marco `RANGE` con intervalo.

### 2.2. Funciones de valor dentro del marco

| Función | Devuelve | Soporte |
| --- | --- | --- |
| `FIRST_VALUE(expr)` | El valor en la **primera** fila del marco | Ambos |
| `LAST_VALUE(expr)` | El valor en la **última** fila del marco | Ambos |
| `NTH_VALUE(expr, n)` | El valor en la fila **n** del marco | PostgreSQL; Oracle 11g R2+ (con `FROM FIRST` / `FROM LAST`) |

A diferencia de `LAG` y `LEAD`, estas funciones **sí dependen del marco**, y aquí aparece la trampa más conocida de las funciones analíticas.

#### La trampa de `LAST_VALUE`

Con `ORDER BY` en la ventana y sin marco explícito, el marco por defecto es `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` ([S6D1](S6D1_WINDOW_FUNCTIONS.md), sección 2.4). Por eso:

```sql
LAST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha)
```

**no** devuelve el último precio del producto, sino el de la **fila actual** (o de su último par): el marco termina en la fila actual, y su última fila es ella misma. La forma correcta especifica el marco completo:

```sql
LAST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha
                         ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

Alternativa equivalente y más robusta: `FIRST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha DESC)`, que no depende del final del marco.

### 2.3. Funciones de distribución

Sitúan cada fila dentro de la distribución ordenada de su partición:

| Función | Fórmula | Rango | Uso |
| --- | --- | --- | --- |
| `NTILE(n)` | Divide la partición en *n* grupos de tamaño lo más parecido posible y devuelve el número de grupo | 1 a *n* | Cuartiles (`NTILE(4)`), deciles, reparto de trabajo en lotes |
| `PERCENT_RANK()` | (rank − 1) / (filas de la partición − 1) | 0 a 1 | Posición relativa: 0 = primero, 1 = último |
| `CUME_DIST()` | (filas con valor ≤ al actual) / (filas de la partición) | > 0 a 1 | Proporción de filas por debajo o igual |
| `RATIO_TO_REPORT(expr)` | expr / SUM(expr) de la partición | 0 a 1 | Proporción sobre el total (solo **Oracle**) |

Observaciones:

- `NTILE` reparte el resto **en los primeros grupos**: 10 filas en `NTILE(4)` dan grupos de 3, 3, 2 y 2. Las filas empatadas pueden quedar en **grupos distintos**: `NTILE` no respeta empates, por lo que no es una forma exacta de calcular cuartiles estadísticos.
- `PERCENT_RANK` y `CUME_DIST` sí respetan los empates (filas pares obtienen el mismo valor).
- `RATIO_TO_REPORT(x) OVER (PARTITION BY g)` equivale, en ambos motores, a `x / SUM(x) OVER (PARTITION BY g)`; en PostgreSQL se usa esta segunda forma.

### 2.4. Percentiles y mediana

Los **percentiles** responden a "¿qué valor deja por debajo el X % de las filas?". Hay dos variantes estándar:

- **`PERCENTILE_CONT(p)`** (continuo): **interpola** entre los dos valores más cercanos. La mediana de (10, 20, 30, 40) es 25.
- **`PERCENTILE_DISC(p)`** (discreto): devuelve un **valor existente**, el primero cuya distribución acumulada alcanza `p`. La mediana discreta de (10, 20, 30, 40) es 20.

Se escriben como **agregados de conjunto ordenado** (*ordered-set aggregates*):

```sql
PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY tiempo_respuesta)
```

Diferencia importante entre motores:

| Uso | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Como agregado con `GROUP BY` | Sí | Sí |
| **Como función de ventana** (`... OVER (PARTITION BY ...)`) | **No**: los agregados de conjunto ordenado no admiten `OVER` | **Sí**: `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x) OVER (PARTITION BY g)` (el `OVER` solo admite `PARTITION BY`) |
| `MEDIAN(x)` | No existe (se usa `PERCENTILE_CONT(0.5)`) | Sí, como agregado y como analítica |
| Percentiles aproximados para grandes volúmenes | Extensiones externas | `APPROX_PERCENTILE`, `APPROX_MEDIAN` (12c R2+) |

En PostgreSQL, para tener el percentil de cada grupo junto al detalle, se calcula con `GROUP BY` en una CTE y se une con las filas.

### 2.5. Funciones estadísticas como funciones analíticas

Los agregados estadísticos pueden usarse con `OVER` en ambos motores:

| Función | Calcula |
| --- | --- |
| `STDDEV`, `STDDEV_SAMP`, `STDDEV_POP` | Desviación típica (muestral / poblacional) |
| `VARIANCE`, `VAR_SAMP`, `VAR_POP` | Varianza |
| `CORR(y, x)` | Coeficiente de correlación |
| `COVAR_SAMP`, `COVAR_POP` | Covarianza |
| `REGR_SLOPE`, `REGR_INTERCEPT`, `REGR_R2`, ... | Regresión lineal por mínimos cuadrados |

Combinadas con marcos móviles permiten, por ejemplo, detectar **valores atípicos** en métricas: una muestra que se aleja más de tres desviaciones típicas de la media de la última hora.

### 2.6. Tratamiento de NULL: `IGNORE NULLS`

Por defecto (`RESPECT NULLS`), las funciones de desplazamiento y de valor devuelven el valor de la fila indicada **aunque sea NULL**. Con **`IGNORE NULLS`**, saltan las filas con NULL:

- `LAG(x IGNORE NULLS)`: el último valor **no nulo** anterior.
- `LAST_VALUE(x IGNORE NULLS) OVER (... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`: el último valor no nulo hasta la fila actual, que es la técnica de **relleno hacia delante** (*forward fill*, *last observation carried forward*).

| Motor | Soporte |
| --- | --- |
| **Oracle** | Sí: `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`, `LAG`, `LEAD` (sintaxis `LAG(x) IGNORE NULLS OVER (...)` o `LAG(x IGNORE NULLS) OVER (...)` según la función y la versión) |
| **PostgreSQL** | No admitido en las versiones de referencia. Se resuelve con la técnica de **grupos por conteo** (sección 4.4) |

### 2.7. Funciones `KEEP (DENSE_RANK FIRST | LAST)` de Oracle

Oracle ofrece una forma compacta de obtener "el valor de una columna en la fila con el máximo (o mínimo) de otra":

```sql
MAX(precio) KEEP (DENSE_RANK LAST ORDER BY fecha) OVER (PARTITION BY producto_id)
```

"De las filas con la **última** fecha del producto, el precio máximo". Funciona como agregado y como función analítica. En PostgreSQL, el equivalente es `FIRST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha DESC, precio DESC)` o `DISTINCT ON`.

---

## 3. Arquitectura y componentes

### 3.1. Qué necesita retener el operador de ventana

Todas las funciones analíticas se calculan en el mismo operador de ventana que se describió en [S6D1](S6D1_WINDOW_FUNCTIONS.md), sección 3.1 (`WindowAgg` en PostgreSQL; `WINDOW SORT` / `WINDOW BUFFER` en Oracle), tras ordenar por `PARTITION BY` + `ORDER BY`. Lo que cambia es **cuántas filas** debe tener disponibles para producir el resultado de la fila actual:

| Función | Filas que necesita | Efecto |
| --- | --- | --- |
| `ROW_NUMBER`, `RANK`, `DENSE_RANK` | Solo la fila actual y el estado anterior | Puede producir filas inmediatamente (en *streaming*) |
| `LAG(x, k)` | Las *k* filas anteriores | Memoria pequeña y constante |
| `LEAD(x, k)` | Las *k* filas **siguientes** | Debe leer por delante antes de emitir la fila |
| Agregados con marco hasta `CURRENT ROW` | El estado acumulado | *Streaming* |
| `FIRST_VALUE` con marco que empieza en `UNBOUNDED PRECEDING` | La primera fila de la partición | Memoria constante |
| `LAST_VALUE`, agregados o `NTH_VALUE` con marco hasta `UNBOUNDED FOLLOWING` | **Toda la partición** | Debe almacenar la partición completa |
| `NTILE`, `PERCENT_RANK`, `CUME_DIST`, `RATIO_TO_REPORT` | El **número total de filas** (o el total) de la partición | Debe leer la partición completa antes de emitir su primera fila |

Las funciones que necesitan **toda la partición** almacenan sus filas en el almacenamiento intermedio (tuplestore en PostgreSQL; área de trabajo de la PGA en Oracle), que se desborda a disco si no cabe en la memoria de trabajo. Con particiones de millones de filas, esto puede ser costoso, aunque la ordenación previa ya se haya hecho.

### 3.2. Combinación de funciones en una misma ventana

Varias funciones analíticas con la **misma** especificación de ventana se calculan en **un único** operador y con **una única** ordenación. Es habitual calcular a la vez `LAG`, `LEAD`, `ROW_NUMBER` y un acumulado sobre la misma partición y el mismo orden, con un costo apenas superior al de una sola función. Usar una ventana con nombre (cláusula `WINDOW`: PostgreSQL, Oracle 21c+) ayuda a garantizar que la especificación es idéntica.

### 3.3. Componentes específicos de Oracle

Oracle añade dos construcciones analíticas que no tienen equivalente en PostgreSQL:

- **`MATCH_RECOGNIZE`** (desde 12c): **reconocimiento de patrones en filas** (*row pattern recognition*), definido en el estándar SQL:2016. Permite describir con una expresión regular secuencias de filas (por ejemplo, "una caída seguida de dos o más subidas") y obtener información de cada coincidencia. Internamente es un operador propio (`MATCH RECOGNIZE SORT` en el plan) que recorre las filas ordenadas aplicando un autómata.
- **Cláusula `MODEL`** (desde 10g): trata el resultado de una consulta como una **hoja de cálculo multidimensional** con reglas de cálculo entre celdas. Es potente pero de uso poco frecuente y difícil de mantener; las funciones analíticas y las CTE resuelven la mayoría de sus casos.

---

## 4. Funcionamiento interno

### 4.1. `LAG` y `LEAD` paso a paso

Para `LAG(ventas, 1) OVER (PARTITION BY tienda ORDER BY mes)`:

1. Las filas llegan ordenadas por `(tienda, mes)`.
2. Al comenzar una partición (nueva tienda), el operador vacía su memoria de filas anteriores.
3. Para cada fila: devuelve el valor guardado de la fila anterior (o NULL / el valor por defecto si es la primera), y guarda la fila actual para la siguiente.

Para `LEAD(ventas, 1)`, el operador debe haber leído **la fila siguiente** antes de poder emitir la actual: necesita mirar hacia delante. En PostgreSQL esto se resuelve guardando filas en el tuplestore y leyendo con un puntero adelantado; en Oracle, con el buffer de la ventana.

### 4.2. Por qué `LAG` sustituye a una autounión

Calcular la variación mensual sin funciones analíticas:

```sql
SELECT a.tienda, a.mes, a.ventas, a.ventas - b.ventas AS variacion
FROM   ventas_mes a
LEFT JOIN ventas_mes b
       ON  b.tienda = a.tienda
       AND b.mes    = a.mes - INTERVAL '1' MONTH;     -- Oracle: ADD_MONTHS(a.mes, -1)
```

- Requiere **leer la tabla dos veces** y unirla consigo misma (normalmente con un hash join).
- La condición de desplazamiento debe calcularse explícitamente, lo que es fácil para meses pero difícil para "la muestra anterior" en series irregulares (habría que buscar el máximo anterior con una subconsulta correlacionada).

Con `LAG`, la tabla se lee **una vez**, se ordena y se recorre. La autounión tiene una ventaja: compara con el **periodo calendario exacto** (si falta un mes, devuelve NULL), mientras que `LAG` compara con la **fila anterior existente**. Elegir entre ambas depende de la pregunta.

### 4.3. Huecos e islas (*gaps and islands*)

Un problema clásico: dada una secuencia (números, fechas), identificar los **tramos consecutivos** (islas) y los **saltos** (huecos). La técnica estándar usa la **diferencia entre el valor y su número de fila**:

```text
dia          ROW_NUMBER()   dia - ROW_NUMBER() (como fecha base)
----------   ------------   ------------------------------------
2026-03-01        1              2026-02-28      ← isla A
2026-03-02        2              2026-02-28      ← isla A
2026-03-03        3              2026-02-28      ← isla A
2026-03-07        4              2026-03-03      ← isla B
2026-03-08        5              2026-03-03      ← isla B
2026-03-12        6              2026-03-06      ← isla C
```

Dentro de una racha consecutiva, el valor y el número de fila crecen al mismo ritmo, por lo que su **diferencia es constante**; cada vez que hay un hueco, la diferencia cambia. Agrupando por esa diferencia se obtiene una fila por isla, con su inicio, su fin y su longitud. Los **huecos** se obtienen con `LEAD`: si el siguiente valor no es el actual + 1, entre ambos hay un hueco.

La técnica requiere valores **únicos** dentro de la partición (si puede haber repetidos, se usa `DENSE_RANK` en lugar de `ROW_NUMBER`).

### 4.4. Relleno hacia delante sin `IGNORE NULLS` (PostgreSQL)

Para propagar el último valor no nulo en PostgreSQL, se usa la técnica de **grupos por conteo**:

1. `COUNT(x) OVER (ORDER BY t)` cuenta los valores **no nulos** acumulados: cada vez que aparece un valor no nulo, el contador sube; en las filas con NULL, se mantiene. Así, cada valor no nulo y los NULL que lo siguen comparten el mismo número de grupo.
2. Dentro de cada grupo, `FIRST_VALUE(x)` (o `MAX(x)`) devuelve el valor no nulo que lo inició.

```text
t    x      COUNT(x) OVER (ORDER BY t) = grupo     valor rellenado
--   ----   ----------------------------------     ---------------
1    10                  1                              10
2    NULL                1                              10
3    NULL                1                              10
4    25                  2                              25
5    NULL                2                              25
```

Son dos funciones de ventana anidadas (la segunda sobre el resultado de la primera, en una CTE o tabla derivada), y por tanto dos ordenaciones si las particiones u órdenes difieren. En Oracle, `LAST_VALUE(x IGNORE NULLS) OVER (ORDER BY t)` lo resuelve con una sola función.

### 4.5. Sesionización

**Sesionizar** es agrupar eventos en **sesiones**: una sesión termina cuando pasa más de cierto tiempo sin actividad. Es un patrón frecuente en análisis de registros (*logs*) de aplicación y de auditoría:

1. Con `LAG(momento) OVER (PARTITION BY usuario ORDER BY momento)`, calcular el tiempo desde el evento anterior del mismo usuario.
2. Marcar con 1 los eventos que **inician** una sesión (sin evento anterior, o con un intervalo mayor que el umbral) y con 0 los demás.
3. Con un **acumulado** de esa marca (`SUM(marca) OVER (PARTITION BY usuario ORDER BY momento ROWS UNBOUNDED PRECEDING)`), asignar un número de sesión a cada evento.
4. Agrupar por usuario y número de sesión para obtener inicio, fin, duración y número de eventos.

El mismo patrón "marcar el inicio de grupo + acumulado" sirve para cualquier agrupación por **cambio de estado** (por ejemplo, tramos en los que un servidor estuvo en un mismo estado).

### 4.6. Deltas de contadores acumulados

Muchas estadísticas de los motores son **contadores acumulados desde el arranque** (o desde el último reinicio de estadísticas):

- **PostgreSQL:** `pg_stat_database` (`xact_commit`, `blks_read`, `tup_inserted`...), `pg_stat_user_tables`, `pg_stat_statements`, `pg_stat_wal`, `pg_stat_bgwriter` / `pg_stat_checkpointer` (17+), `pg_stat_io` (16+).
- **Oracle:** `V$SYSSTAT`, `V$SYSTEM_EVENT`, `V$SQLSTATS`; AWR guarda instantáneas de estos contadores, y sus informes muestran precisamente las **diferencias** entre dos instantáneas.

Si el DBA guarda **muestras periódicas** de esos contadores en una tabla propia, la actividad de cada intervalo es la **diferencia** con la muestra anterior: `valor − LAG(valor)`. Hay que tratar los **reinicios**: si el motor se reinicia o se reinician las estadísticas, el contador vuelve a empezar y la diferencia sale **negativa**. En ese caso, la actividad del intervalo es el valor actual (o se descarta el intervalo). Además, dividir la diferencia entre el tiempo transcurrido (`momento − LAG(momento)`) da una **tasa por segundo**, independiente de que las muestras sean irregulares.

---

## 5. Conceptos técnicos importantes

### 5.1. Variaciones entre periodos

Los cálculos de variación más comunes:

| Medida | Expresión |
| --- | --- |
| Variación absoluta | `x - LAG(x) OVER (...)` |
| Variación relativa (%) | `100 * (x - LAG(x) OVER (...)) / NULLIF(LAG(x) OVER (...), 0)` |
| Mismo periodo del año anterior (datos mensuales completos) | `LAG(x, 12) OVER (PARTITION BY ... ORDER BY mes)` |
| Variación respecto al inicio del periodo | `x - FIRST_VALUE(x) OVER (PARTITION BY anio ORDER BY mes)` |
| Participación en el total | `x / SUM(x) OVER (PARTITION BY ...)` o `RATIO_TO_REPORT` (Oracle) |

`NULLIF(..., 0)` evita la división por cero cuando el valor anterior es 0: el resultado será NULL en lugar de un error.

`LAG(x, 12)` solo equivale a "el mismo mes del año anterior" si **no faltan meses** en la serie de cada partición.

### 5.2. Análisis de Pareto (regla 80/20)

El **análisis de Pareto** identifica qué elementos concentran la mayor parte de un total (por ejemplo, qué clientes generan el 80 % de las ventas, o qué consultas consumen el 80 % del tiempo de CPU):

1. Ordenar los elementos de mayor a menor.
2. Calcular el **acumulado** de su valor (`SUM ... OVER (ORDER BY valor DESC ROWS UNBOUNDED PRECEDING)`).
3. Dividirlo entre el **total** (`SUM ... OVER ()`) para obtener el porcentaje acumulado.
4. Quedarse con los elementos cuyo porcentaje acumulado **anterior** es menor que el 80 %.

Es una técnica muy útil para el DBA al priorizar consultas a optimizar a partir de `pg_stat_statements` o `V$SQLSTATS` ([S5D5](S5D5_CONSULTAS_COMPLEJAS.md), sección 6.8).

### 5.3. Series incompletas

Muchas funciones analíticas suponen implícitamente que la serie está **completa**. Cuando faltan periodos (días sin ventas, muestras perdidas), hay tres opciones:

1. **Completar la serie** generando todos los periodos y uniéndolos con los datos mediante un join externo: `generate_series` en PostgreSQL; una CTE recursiva o `CONNECT BY LEVEL` en Oracle (Semana 6, Día 3). En Oracle, el **join externo particionado** (`... PARTITION BY (tienda) RIGHT OUTER JOIN calendario ...`) completa la serie **para cada partición** en una sola operación, una técnica conocida como **densificación de datos**.
2. **Usar marcos `RANGE` con intervalos** ([S6D1](S6D1_WINDOW_FUNCTIONS.md), sección 2.5), que se definen por valores de tiempo, no por filas.
3. **Usar una autounión** con el periodo calendario exacto (sección 4.2).

### 5.4. Funciones analíticas y `DISTINCT`

Un error frecuente es usar funciones analíticas para calcular un valor por grupo y luego aplicar `DISTINCT` para quedarse con una fila por grupo:

```sql
SELECT DISTINCT cliente_id,
       SUM(total) OVER (PARTITION BY cliente_id) AS total
FROM   pedido;
```

Funciona, pero hace trabajo innecesario: calcula la ventana para **todas** las filas y después elimina duplicados (otra ordenación o hash). Un `GROUP BY cliente_id` es más directo y eficiente. Las funciones analíticas están pensadas para cuando se necesita **conservar el detalle**.

### 5.5. Filtrar por el resultado de una función analítica

Como cualquier función de ventana, las funciones analíticas no pueden usarse en el `WHERE` ([S6D1](S6D1_WINDOW_FUNCTIONS.md), sección 2.2). Patrón habitual:

```sql
WITH variaciones AS (
    SELECT tienda, mes, ventas,
           ventas - LAG(ventas) OVER (PARTITION BY tienda ORDER BY mes) AS variacion
    FROM   ventas_mes
)
SELECT * FROM variaciones WHERE variacion < -10000;
```

Un detalle importante: si el filtro sobre las **filas de entrada** se pone en el `WHERE` de la consulta interna, cambia lo que la función analítica "ve". Por ejemplo, filtrar `WHERE mes >= DATE '2026-01-01'` **antes** del `LAG` hace que el `LAG` de enero de 2026 sea NULL (no ve diciembre de 2025). Si se quiere el `LAG` correcto, hay que filtrar **después**, en la consulta externa. Por la misma razón, los optimizadores **no** insertan en la tabla derivada los filtros sobre columnas que no son de `PARTITION BY`: cambiarían el resultado de la función.

### 5.6. Reconocimiento de patrones con `MATCH_RECOGNIZE` (Oracle)

```sql
SELECT *
FROM   cotizacion
MATCH_RECOGNIZE (
    PARTITION BY simbolo
    ORDER BY fecha
    MEASURES  FIRST(baja.fecha) AS inicio_caida,
              LAST(sube.fecha)  AS fin_recuperacion,
              COUNT(baja.*)     AS dias_bajando
    ONE ROW PER MATCH
    PATTERN (baja{2,} sube+)
    DEFINE  baja AS baja.precio < PREV(baja.precio),
            sube AS sube.precio > PREV(sube.precio)
);
```

Encuentra, para cada símbolo, las secuencias de **dos o más días de bajada seguidos de uno o más de subida**. `PATTERN` usa sintaxis de expresiones regulares sobre "variables de fila" definidas en `DEFINE`; `PREV` hace referencia a la fila anterior. Resolver este problema con `LAG` y marcas de grupo es posible, pero mucho más complejo. PostgreSQL no tiene un equivalente; se resuelve con combinaciones de funciones de ventana o con lógica procedural.

---

## 6. Ejemplos ilustrativos

### 6.1. Variación mensual y comparación interanual

```sql
SELECT tienda,
       mes,
       ventas,
       LAG(ventas)     OVER w                                     AS mes_anterior,
       ventas - LAG(ventas) OVER w                                AS variacion,
       ROUND(100 * (ventas - LAG(ventas) OVER w)
                 / NULLIF(LAG(ventas) OVER w, 0), 1)              AS variacion_pct,
       LAG(ventas, 12) OVER w                                     AS mismo_mes_anio_anterior,
       FIRST_VALUE(ventas) OVER (PARTITION BY tienda, EXTRACT(YEAR FROM mes)
                                 ORDER BY mes)                    AS ventas_enero
FROM   ventas_mes
WINDOW w AS (PARTITION BY tienda ORDER BY mes);     -- Oracle 21c+; en 19c, repetir la ventana
```

Todas las funciones con la ventana `w` se calculan con una sola ordenación. `FIRST_VALUE` usa otra partición (por tienda y año), lo que añade una ordenación; su marco por defecto (desde el inicio hasta la fila actual) es correcto para `FIRST_VALUE`, porque la primera fila del marco es siempre enero.

### 6.2. `LAST_VALUE`: forma incorrecta y correcta

```sql
SELECT producto_id, fecha, precio,
       LAST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha)        AS incorrecto,
       LAST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha
                                ROWS BETWEEN UNBOUNDED PRECEDING
                                         AND UNBOUNDED FOLLOWING)                AS precio_actual,
       FIRST_VALUE(precio) OVER (PARTITION BY producto_id ORDER BY fecha DESC)  AS precio_actual_2
FROM   historial_precio;
```

```text
producto  fecha       precio  incorrecto  precio_actual  precio_actual_2
--------  ----------  ------  ----------  -------------  ---------------
   1      2026-01-01    10        10            14              14
   1      2026-06-01    12        12            14              14
   1      2026-11-01    14        14            14              14
```

La columna `incorrecto` repite el precio de cada fila. Las dos formas correctas devuelven el último precio conocido en todas las filas.

### 6.3. Huecos e islas: días consecutivos con copia de seguridad correcta

```sql
-- PostgreSQL
WITH dias_ok AS (
    SELECT DISTINCT fecha_backup::date AS dia
    FROM   registro_backup
    WHERE  estado = 'OK'
),
marcados AS (
    SELECT dia,
           dia - (ROW_NUMBER() OVER (ORDER BY dia))::int AS grupo   -- date - integer = date
    FROM   dias_ok
)
SELECT MIN(dia) AS desde, MAX(dia) AS hasta, COUNT(*) AS dias_consecutivos
FROM   marcados
GROUP  BY grupo
ORDER  BY desde;
```

```sql
-- Oracle: restar un número a un DATE resta días
WITH dias_ok AS (
    SELECT DISTINCT TRUNC(fecha_backup) AS dia
    FROM   registro_backup
    WHERE  estado = 'OK'
),
marcados AS (
    SELECT dia, dia - ROW_NUMBER() OVER (ORDER BY dia) AS grupo
    FROM   dias_ok
)
SELECT MIN(dia) AS desde, MAX(dia) AS hasta, COUNT(*) AS dias_consecutivos
FROM   marcados
GROUP  BY grupo
ORDER  BY desde;
```

Cada fila del resultado es una racha de días consecutivos con copia correcta; los saltos entre una racha y la siguiente son los días **sin** copia válida, un dato crítico para verificar el cumplimiento del RPO ([S1D1](S1D1_ROLDBA.md)).

### 6.4. Detección directa de huecos con `LEAD`

```sql
-- Huecos en una secuencia de números de factura
SELECT numero + 1                       AS hueco_desde,
       siguiente - 1                    AS hueco_hasta,
       siguiente - numero - 1           AS numeros_faltantes
FROM  (SELECT numero,
              LEAD(numero) OVER (ORDER BY numero) AS siguiente
       FROM   factura) t
WHERE  siguiente - numero > 1;
```

Una sola pasada ordenada sobre las facturas. Recuerde que las **secuencias** de los motores no garantizan valores sin huecos (las transacciones revertidas y la caché de secuencias los producen); si el negocio exige numeración sin huecos, esta consulta sirve para auditarla.

### 6.5. Relleno hacia delante

```sql
-- Oracle: última lectura de temperatura conocida para cada minuto
SELECT minuto,
       temperatura,
       LAST_VALUE(temperatura IGNORE NULLS)
           OVER (PARTITION BY sensor_id ORDER BY minuto
                 ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS temperatura_rellenada
FROM   lectura_sensor;
```

```sql
-- PostgreSQL: técnica de grupos por conteo
WITH agrupado AS (
    SELECT sensor_id, minuto, temperatura,
           COUNT(temperatura) OVER (PARTITION BY sensor_id ORDER BY minuto
                                    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS grp
    FROM   lectura_sensor
)
SELECT sensor_id, minuto, temperatura,
       FIRST_VALUE(temperatura) OVER (PARTITION BY sensor_id, grp ORDER BY minuto) AS temperatura_rellenada
FROM   agrupado;
```

Ambas devuelven, para cada minuto sin lectura, el último valor registrado del sensor. Las filas anteriores a la primera lectura quedan en NULL.

### 6.6. Sesionización de eventos de auditoría

```sql
WITH con_intervalo AS (
    SELECT usuario, momento, accion,
           CASE
             WHEN LAG(momento) OVER (PARTITION BY usuario ORDER BY momento) IS NULL
               OR momento - LAG(momento) OVER (PARTITION BY usuario ORDER BY momento)
                  > INTERVAL '30' MINUTE
             THEN 1 ELSE 0
           END AS inicia_sesion
    FROM   auditoria
),
numerado AS (
    SELECT c.*,
           SUM(inicia_sesion) OVER (PARTITION BY usuario ORDER BY momento
                                    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS sesion
    FROM   con_intervalo c
)
SELECT usuario, sesion,
       MIN(momento) AS inicio,
       MAX(momento) AS fin,
       COUNT(*)     AS acciones
FROM   numerado
GROUP  BY usuario, sesion
ORDER  BY usuario, sesion;
```

Válido conceptualmente en ambos motores cuando `momento` es un `TIMESTAMP` (la resta de dos `TIMESTAMP` da un `INTERVAL` en ambos; en Oracle, si `momento` fuera `DATE`, la resta daría un número de días y la comparación debería hacerse con `30/1440`).

### 6.7. Tasas a partir de contadores acumulados

```sql
-- PostgreSQL: muestras periódicas de pg_stat_database guardadas por el DBA
-- tabla muestra_bd(momento timestamptz, datname name, xact_commit bigint, blks_read bigint)
WITH deltas AS (
    SELECT datname,
           momento,
           xact_commit - LAG(xact_commit) OVER w                         AS commits,
           blks_read   - LAG(blks_read)   OVER w                         AS lecturas,
           EXTRACT(EPOCH FROM momento - LAG(momento) OVER w)             AS segundos
    FROM   muestra_bd
    WINDOW w AS (PARTITION BY datname ORDER BY momento)
)
SELECT datname, momento,
       ROUND(commits  / NULLIF(segundos, 0), 1) AS commits_por_seg,
       ROUND(lecturas / NULLIF(segundos, 0), 1) AS lecturas_por_seg
FROM   deltas
WHERE  commits >= 0 AND lecturas >= 0       -- descarta intervalos con reinicio de contadores
ORDER  BY datname, momento;
```

La misma técnica se aplica en Oracle a muestras de `V$SYSSTAT` o `V$SYSTEM_EVENT`. Es, en esencia, lo que hacen los informes de AWR o de herramientas de monitorización: restar instantáneas y dividir por el tiempo.

### 6.8. Pareto de consultas por consumo

```sql
-- PostgreSQL: consultas que acumulan el 80 % del tiempo de ejecución
WITH ranking AS (
    SELECT queryid, calls, total_exec_time, left(query, 60) AS consulta,
           SUM(total_exec_time) OVER (ORDER BY total_exec_time DESC
                                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
             / SUM(total_exec_time) OVER () AS pct_acumulado
    FROM   pg_stat_statements
)
SELECT *
FROM  (SELECT r.*, LAG(pct_acumulado, 1, 0) OVER (ORDER BY total_exec_time DESC) AS pct_previo
       FROM   ranking r) t
WHERE  pct_previo < 0.80
ORDER  BY total_exec_time DESC;
```

Devuelve el conjunto mínimo de consultas que explica el 80 % del tiempo total: la lista de trabajo para optimización. Normalmente son unas pocas consultas de cientos o miles.

### 6.9. Cuartiles y percentiles de tiempos de respuesta

```sql
-- Oracle: percentil 95 por servicio junto al detalle
SELECT servicio, momento, ms,
       PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY ms)
           OVER (PARTITION BY servicio)                     AS p95_servicio,
       NTILE(4) OVER (PARTITION BY servicio ORDER BY ms)    AS cuartil
FROM   tiempo_respuesta;
```

```sql
-- PostgreSQL: el percentil se calcula con GROUP BY y se une al detalle
WITH p AS (
    SELECT servicio,
           percentile_cont(0.95) WITHIN GROUP (ORDER BY ms) AS p95_servicio
    FROM   tiempo_respuesta
    GROUP  BY servicio
)
SELECT t.servicio, t.momento, t.ms, p.p95_servicio,
       NTILE(4) OVER (PARTITION BY t.servicio ORDER BY t.ms) AS cuartil
FROM   tiempo_respuesta t
JOIN   p ON p.servicio = t.servicio;
```

Los percentiles (p95, p99) describen la experiencia de los usuarios mucho mejor que el promedio, que oculta los casos lentos.

---

## 7. Enfoque profesional DBA

- **Usar funciones analíticas para el análisis operativo:** deltas y tasas de contadores de rendimiento, crecimiento de objetos y tablespaces a partir de históricos, rachas y huecos en copias de seguridad, sesionización de auditoría, Pareto de consultas por consumo, percentiles de tiempos de respuesta.
- **Revisar los marcos de `LAST_VALUE`, `NTH_VALUE` y agregados con `ORDER BY`** en el código: la trampa del marco por defecto produce resultados plausibles pero incorrectos.
- **Verificar el tratamiento de series incompletas:** `LAG(x, 12)` o medias móviles por filas sobre series con huecos dan resultados engañosos; completar la serie o usar marcos `RANGE`.
- **Gestionar los reinicios de contadores** al calcular deltas: descartar o tratar los intervalos con diferencias negativas.
- **Conocer el costo de cada función:** las de distribución (`NTILE`, `PERCENT_RANK`, `CUME_DIST`) y las de marco completo almacenan particiones enteras; con particiones grandes, vigilar la memoria de trabajo y los desbordamientos a disco.
- **Agrupar funciones en la misma ventana** para compartir la ordenación, y evitar `DISTINCT` sobre resultados analíticos cuando un `GROUP BY` basta.
- **Conocer las diferencias entre motores** para portar consultas: `IGNORE NULLS`, `RATIO_TO_REPORT`, `MEDIAN`, `KEEP`, percentiles como función de ventana y `MATCH_RECOGNIZE` existen en Oracle y no en PostgreSQL; la cláusula `WINDOW` no existe en Oracle 19c.
- **Ubicar correctamente los filtros:** filtrar antes de la función analítica cambia su resultado; filtrar después requiere una tabla derivada o CTE.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `LAST_VALUE` con `ORDER BY` y marco por defecto | Devuelve el valor de la fila actual | Marco hasta `UNBOUNDED FOLLOWING` o `FIRST_VALUE` con orden inverso |
| `LAG` en series con periodos faltantes | Compara con la fila anterior, no con el periodo anterior | Completar la serie o autounión por periodo |
| `LAG(x, 12)` como "año anterior" | Incorrecto si faltan meses | Completar la serie o usar fechas explícitas |
| División por el valor anterior | Error de división por cero | `NULLIF(..., 0)` |
| `NTILE` para cuartiles estadísticos | Reparte empates entre grupos distintos | `PERCENTILE_CONT` / `PERCENTILE_DISC` |
| Percentil como función de ventana en PostgreSQL | No admitido | `GROUP BY` en CTE y join |
| `IGNORE NULLS` en PostgreSQL | No admitido | Técnica de grupos por conteo |
| `RATIO_TO_REPORT`, `MEDIAN`, `KEEP` en PostgreSQL | No existen | `x / SUM(x) OVER (...)`, `percentile_cont(0.5)`, `FIRST_VALUE` |
| `MATCH_RECOGNIZE` en código portable | Solo Oracle 12c+ | Funciones de ventana combinadas o lógica procedural |
| Filtro sobre fechas antes del `LAG` | Primeras filas sin valor anterior | Filtrar en la consulta externa |
| Deltas de contadores con reinicios | Valores negativos o picos falsos | Descartar o tratar diferencias negativas |
| Muestras a intervalos irregulares | Comparaciones de deltas engañosas | Dividir por el tiempo transcurrido (tasas) |
| `DISTINCT` sobre resultados analíticos para agrupar | Trabajo innecesario | `GROUP BY` |
| Funciones de distribución o marco completo con particiones enormes | Almacenamiento de la partición completa en disco | Reducir filas antes; vigilar memoria de trabajo |
| Varias ventanas con órdenes distintos | Una ordenación por ventana | Unificar especificaciones donde sea posible |
| Huecos e islas con valores repetidos | Grupos incorrectos con `ROW_NUMBER` | `DENSE_RANK` o eliminar duplicados antes |

---

## 9. Resumen conceptual

- Las **funciones analíticas** relacionan cada fila con otras filas concretas de su partición o la sitúan dentro de la distribución, conservando el detalle.
- **`LAG`** y **`LEAD`** devuelven el valor de una fila anterior o posterior en el orden de la partición; **ignoran el marco** y no conocen el calendario: comparan con la fila anterior **existente**.
- **`FIRST_VALUE`**, **`LAST_VALUE`** y **`NTH_VALUE`** dependen del **marco**: con `ORDER BY` y marco por defecto, `LAST_VALUE` devuelve la fila actual. Hay que especificar el marco o invertir el orden.
- **`NTILE`**, **`PERCENT_RANK`** y **`CUME_DIST`** sitúan cada fila en la distribución; `NTILE` no respeta empates. **`RATIO_TO_REPORT`** (Oracle) equivale a dividir entre `SUM(...) OVER (...)`.
- **`PERCENTILE_CONT`** interpola y **`PERCENTILE_DISC`** devuelve un valor existente; Oracle los admite como funciones de ventana y PostgreSQL solo como agregados.
- **`IGNORE NULLS`** (solo Oracle) permite saltar los NULL; en PostgreSQL se resuelve con **grupos por conteo**.
- Los patrones clásicos son: **variación entre periodos**, **huecos e islas** (valor − número de fila), **sesionización** (marca de inicio + acumulado), **relleno hacia delante**, **Pareto** (acumulado / total) y **deltas de contadores** (valor − `LAG`, con tratamiento de reinicios).
- El costo depende de **cuántas filas** debe retener el operador: `LAG` pocas; las funciones de distribución y de marco completo, la **partición entera**.
- Oracle añade **`MATCH_RECOGNIZE`** (patrones sobre secuencias de filas), **`KEEP`** y la cláusula **`MODEL`**, sin equivalente en PostgreSQL.
- Para el DBA, son la herramienta natural para analizar **datos de monitoreo**: contadores, crecimiento, huecos en procesos y priorización de consultas.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Window Functions (lista: `lag`, `lead`, `first_value`, `last_value`, `nth_value`, `ntile`, `percent_rank`, `cume_dist`)](https://www.postgresql.org/docs/current/functions-window.html)
- [PostgreSQL — Window Function Calls (marcos)](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
- [PostgreSQL — Aggregate Functions (estadísticas y agregados de conjunto ordenado: `percentile_cont`, `percentile_disc`, `mode`)](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [PostgreSQL — Set Returning Functions (`generate_series`)](https://www.postgresql.org/docs/current/functions-srf.html)
- [PostgreSQL — The Cumulative Statistics System (`pg_stat_*`)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — `pg_stat_statements`](https://www.postgresql.org/docs/current/pgstatstatements.html)

### Oracle Database

- [Oracle Database 19c — SQL Language Reference: Analytic Functions](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Analytic-Functions.html)
- [Oracle Database 19c — SQL Language Reference: LAG](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/LAG.html), [LEAD](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/LEAD.html)
- [Oracle Database 19c — SQL Language Reference: FIRST_VALUE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/FIRST_VALUE.html), [LAST_VALUE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/LAST_VALUE.html), [NTH_VALUE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/NTH_VALUE.html)
- [Oracle Database 19c — SQL Language Reference: RATIO_TO_REPORT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/RATIO_TO_REPORT.html)
- [Oracle Database 19c — SQL Language Reference: PERCENTILE_CONT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/PERCENTILE_CONT.html), [MEDIAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/MEDIAN.html)
- [Oracle Database 19c — SQL Language Reference: FIRST / LAST (`KEEP`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/FIRST.html)
- [Oracle Database 19c — Data Warehousing Guide: SQL for Analysis and Reporting (densificación con join externo particionado)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-analysis-reporting-data-warehouses.html)
- [Oracle Database 19c — Data Warehousing Guide: SQL for Pattern Matching (`MATCH_RECOGNIZE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-pattern-matching-data-warehouses.html)
- [Oracle Database 19c — Data Warehousing Guide: SQL for Modeling (cláusula `MODEL`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-modeling-data-warehouses.html)
- [Oracle Database 19c — Reference: `V$SYSSTAT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SYSSTAT.html)

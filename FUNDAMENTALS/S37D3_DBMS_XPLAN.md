# `DBMS_XPLAN`: referencia completa

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** las funciones principales de `DBMS_XPLAN`, los formatos básicos de `DISPLAY_CURSOR` (`ALLSTATS LAST`, `+PEEKED_BINDS`, `+OUTLINE`, `+ADAPTIVE`) y la anatomía del plan (`Starts`, `E-Rows`, `A-Rows`, `access`/`filter`, `Note`) se estudiaron en [S13D3](S13D3_PLANES_EJECUCION.md) (secciones 3.3 y 3.4); `COMPARE_PLANS`, `DISPLAY_SQL_PLAN_BASELINE` y SQL Monitor, en [S32D5](S32D5_EXECUTION_PLANS.md); el informe de indicaciones y el *outline*, en [S32D3](S32D3_CBO.md) (ejemplos 6.1 y 6.2); `EXPLAIN PLAN` y la tabla de planes, en [S37D2](S37D2_EXPLAIN_PLAN.md). Este documento es la **referencia de trabajo** de `DBMS_XPLAN`: todas sus **funciones** con sus parámetros y fuentes; el **sistema de formatos** (niveles y modificadores `+`/`-`); cómo obtener **estadísticas de ejecución** por operación y su coste; cada **sección** de la salida (bloques de consulta y alias, *outline*, enlaces espiados, predicados, proyección, informe de indicaciones, notas, informe de análisis SQL en 23ai) y qué preguntas responde; la lectura de las columnas de **memoria**, **E/S**, **paralelismo** y **particiones**; los **privilegios** necesarios; y los **errores** habituales al usarlo. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

`DBMS_XPLAN` es el paquete con el que se mira cualquier plan en Oracle:

- el explicado (`PLAN_TABLE`);
- el de un cursor en memoria;
- el histórico de AWR;
- el de un conjunto de ajuste;
- el de una línea base.

Su potencia está en los **formatos**: con la combinación adecuada, un único informe muestra el plan real, las filas reales por operación, los valores espiados, las indicaciones que reproducen el plan, la memoria usada y las notas del optimizador.

La mayor parte del diagnóstico de SQL en Oracle consiste en leer bien una salida de `DISPLAY_CURSOR`. Este documento recoge todo lo necesario para hacerlo con soltura.

---

## 2. Fundamentos y conceptos

### 2.1. Funciones

| Función | Fuente | Parámetros principales | Uso |
| --- | --- | --- | --- |
| **`DISPLAY`** | `PLAN_TABLE` (u otra) | `table_name`, `statement_id`, `format`, `filter_preds` | Plan explicado |
| **`DISPLAY_CURSOR`** | `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL` | `sql_id`, `cursor_child_no` (NULL = todos los hijos), `format` | Plan real en memoria; sin argumentos, la **última sentencia** de la sesión |
| `DISPLAY_WORKLOAD_REPOSITORY` (12.2+) / `DISPLAY_AWR` (anterior, obsoleta) | `DBA_HIST_SQL_PLAN` | `sql_id`, `plan_hash_value` (NULL = todos), `dbid`/`con_dbid`, `format`, `awr_location` | Planes históricos (Diagnostics Pack) |
| `DISPLAY_SQLSET` | Conjunto de ajuste (STS) | `sqlset_name`, `sql_id`, `plan_hash_value`, `format`, `sqlset_owner` | Planes guardados en un STS ([S37D4](S37D4_SQL_TUNING_ADVISOR.md)) |
| `DISPLAY_SQL_PLAN_BASELINE` | SQL Plan Management | `sql_handle`, `plan_name`, `format` | Planes de una línea base |
| `DISPLAY_PLAN` | `PLAN_TABLE` | `type => 'TEXT' \| 'HTML' \| 'XML' \| 'ACTIVE'` | Salida en otros formatos (el informe activo es interactivo) |
| **`COMPARE_PLANS`** (19c) | Varias fuentes (`CURSOR_CACHE_OBJECT`, `AWR_OBJECT`, `PLAN_TABLE_OBJECT`, `SPM_OBJECT`, `SQLSET_OBJECT`) | Plan de referencia y lista de planes | Informe de diferencias ([S32D5](S32D5_EXECUTION_PLANS.md), ejemplo 6.3) |

### 2.2. Formatos

| Nivel | Contenido |
| --- | --- |
| `BASIC` | Solo operaciones y objetos |
| `TYPICAL` (por defecto) | + filas, bytes, coste, tiempo, particiones, paralelismo, predicados, notas |
| `SERIAL` | Como `TYPICAL` sin información de paralelismo |
| `ALL` | + proyección de columnas, alias y bloques de consulta |
| `ADVANCED` | `ALL` + *outline*, enlaces espiados y más |

| Modificador (`+x` añade, `-x` quita) | Contenido |
| --- | --- |
| `ROWS`, `BYTES`, `COST`, `PARTITION`, `PARALLEL` | Columnas correspondientes |
| `PREDICATE` | Sección de predicados |
| `PROJECTION` | Columnas producidas por cada operación |
| `ALIAS` | Bloques de consulta y alias de objetos |
| `REMOTE` | SQL enviado a bases remotas (enlaces de base de datos) |
| `NOTE` | Sección de notas |
| `OUTLINE` | Indicaciones que reproducen el plan |
| `PEEKED_BINDS` | Valores espiados al optimizar (solo planes de cursores) |
| **`IOSTATS`** | `Buffers`, `Reads`, `Writes` por operación |
| **`MEMSTATS`** | `OMem`, `1Mem`, `Used-Mem`, `Used-Tmp`, `Max-Tmp` de las áreas de trabajo |
| **`ALLSTATS`** | `IOSTATS` + `MEMSTATS` (y `Starts`, `A-Rows`, `A-Time`) |
| **`LAST`** | Solo la última ejecución (por defecto: acumulado de todas) |
| `ADAPTIVE` | Todas las líneas de un plan adaptativo, marcando las inactivas con `-` |
| `HINT_REPORT` (19c) | Indicaciones usadas, no usadas y erróneas (incluido por defecto en `TYPICAL` si hay indicaciones) |
| `REPORT` | Informe de reoptimización (versiones recientes) |

Combinación típica para diagnóstico: `'ALLSTATS LAST +PEEKED_BINDS +ALIAS +OUTLINE +ADAPTIVE'`.

### 2.3. Estadísticas de ejecución por operación

| Forma | Alcance | Coste |
| --- | --- | --- |
| Indicación `/*+ GATHER_PLAN_STATISTICS */` | Una sentencia | Medición por fila de cada operación (puede encarecer mucho sentencias con millones de filas) |
| `ALTER SESSION SET STATISTICS_LEVEL = ALL` | Todas las sentencias de la sesión | Igual |
| Sin ninguna de las dos | Solo estimaciones (`E-Rows`) y, con `ALLSTATS`, avisos de que faltan estadísticas | — |
| SQL Monitor | Sentencias monitorizadas (largas o paralelas): estadísticas reales por operación sin cambiar la sentencia | Tuning Pack |

Sin estadísticas de ejecución, `ALLSTATS LAST` muestra la advertencia `- Warning: basic plan statistics not available`.

---

## 3. Arquitectura y componentes

### 3.1. Secciones de la salida y qué responden

| Sección | Pregunta que responde |
| --- | --- |
| Cabecera: `SQL_ID`, `child number`, texto, `Plan hash value` | ¿Qué cursor y qué plan son? |
| Tabla del plan | ¿Qué hace, cuánto estimaba y cuánto ocurrió realmente? |
| **`Query Block Name / Object Alias`** (`+ALIAS`) | ¿Qué bloque de consulta (tras las transformaciones) produce cada operación? Imprescindible para escribir indicaciones con el alias correcto (`@SEL$...`) |
| **`Outline Data`** (`+OUTLINE`) | ¿Qué indicaciones reproducirían exactamente este plan? (base de líneas base, perfiles manuales y parches) |
| **`Peeked Binds`** (`+PEEKED_BINDS`) | ¿Con qué valores se optimizó el cursor? |
| **`Predicate Information`** | ¿Qué condiciones se usan para acceder (`access`) y cuáles para filtrar (`filter`)? ¿Hay conversiones implícitas (`INTERNAL_FUNCTION`, `TO_NUMBER`)? |
| `Column Projection Information` (`+PROJECTION`) | ¿Qué columnas fluyen por cada operación? (anchura de las filas, columnas innecesarias) |
| **`Hint Report`** (19c) | ¿Se usaron las indicaciones? ¿Cuáles fallaron y por qué (`U - Unused`, `E - Syntax error`)? |
| **`Note`** | ¿Intervinieron estadísticas dinámicas, retroalimentación, directivas, línea base, perfil, parche, plan adaptativo, paralelismo automático? |
| Informe de análisis SQL (23ai) | Advertencias sobre construcciones que limitan el plan (por ejemplo, funciones sobre columnas indexadas, uniones cartesianas, conversiones) |

### 3.2. Columnas de ejecución

| Columna | Significado | Cuidado |
| --- | --- | --- |
| `Starts` | Veces que se ejecutó la operación | `E-Rows` es por ejecución: comparar `E-Rows × Starts` con `A-Rows` |
| `E-Rows` | Filas estimadas por ejecución | — |
| `A-Rows` | Filas reales totales | — |
| `A-Time` | Tiempo real acumulado, incluidos los hijos | Con muestreo de tiempo, pequeñas imprecisiones; en planes paralelos, suma de servidores |
| `Buffers` | Lecturas lógicas acumuladas (incluidos los hijos) | — |
| `Reads`, `Writes` | Lecturas físicas y escrituras (temporales) | — |
| `OMem` | Memoria estimada para ejecución óptima (en memoria) | — |
| `1Mem` | Memoria para una pasada (*one-pass*) | — |
| `Used-Mem` | Memoria usada, con `(0)` óptima, `(1)` una pasada, `(n)` varias pasadas | Pasadas múltiples = área de trabajo muy insuficiente |
| `Used-Tmp`, `Max-Tmp` | Espacio temporal | — |
| `Pstart`, `Pstop` | Particiones | `KEY`: determinadas en ejecución; `KEY(SQ)`/`KEY(AP)`: por subconsulta o filtro de unión |
| `TQ`, `IN-OUT`, `PQ Distrib` | Paralelismo | [S32D5](S32D5_EXECUTION_PLANS.md), sección 2.3 |

### 3.3. Privilegios

| Función | Necesita |
| --- | --- |
| `DISPLAY` | Acceso a la tabla de planes |
| `DISPLAY_CURSOR` | `SELECT` sobre `V$SQL_PLAN_STATISTICS_ALL`, `V$SQL`, `V$SQL_PLAN` (y `V$SESSION` para la última sentencia), o el rol `SELECT_CATALOG_ROLE` |
| `DISPLAY_WORKLOAD_REPOSITORY` | Acceso a `DBA_HIST_*` y licencia de Diagnostics Pack |
| `DISPLAY_SQLSET` | Acceso al STS |
| `DISPLAY_SQL_PLAN_BASELINE` | Acceso a las vistas de SPM |

---

## 4. Funcionamiento interno

### 4.1. Lectura guiada de una salida completa

```text
SQL_ID  3fz8m2kq9wx7b, child number 1
-------------------------------------
SELECT c.nombre, SUM(p.total) FROM clientes c JOIN pedidos p ON p.cliente_id = c.id
WHERE c.region = :reg AND p.fecha >= :desde GROUP BY c.nombre

Plan hash value: 1877564110

---------------------------------------------------------------------------------------------------------------------
| Id  | Operation                      | Name             | Starts | E-Rows | A-Rows |   A-Time   | Buffers | Reads  | Used-Mem |
---------------------------------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT               |                  |      1 |        |    850 |00:00:41.20 |    2.1M |   1.4M |          |
|   1 |  HASH GROUP BY                 |                  |      1 |     40 |    850 |00:00:41.20 |    2.1M |   1.4M | 1450K (0)|
|   2 |   NESTED LOOPS                 |                  |      1 |     40 |   410K |00:00:40.90 |    2.1M |   1.4M |          |
|*  3 |    TABLE ACCESS FULL           | CLIENTES         |      1 |      4 |    900 |00:00:00.05 |    1210 |      0 |          |
|*  4 |    TABLE ACCESS BY INDEX ROWID | PEDIDOS          |    900 |     10 |   410K |00:00:40.80 |    2.1M |   1.4M |          |
|*  5 |     INDEX RANGE SCAN           | PEDIDOS_CLI_IX   |    900 |    120 |   2.9M |00:00:02.10 |    9800 |   4100 |          |
---------------------------------------------------------------------------------------------------------------------

Peeked Binds (identified by position):
   1 - :REG (VARCHAR2(30), CSID=873): 'SUR'
   2 - :DESDE (DATE): 12/01/2026 00:00:00

Predicate Information (identified by operation id):
   3 - filter("C"."REGION"=:REG)
   4 - filter("P"."FECHA">=:DESDE)
   5 - access("P"."CLIENTE_ID"="C"."ID")

Note
-----
   - this is an adaptive plan (rows marked '-' are inactive)
```

| Observación | Conclusión |
| --- | --- |
| Id 3: `E-Rows` 4, `A-Rows` 900 | El error empieza aquí: el cursor se optimizó con `'SUR'` (pocos clientes) y se ejecuta con otra región |
| Id 4: 900 inicios, 1,4 M lecturas físicas, 40 s | El bucle anidado multiplica el error; el filtro por fecha se aplica tras leer la tabla |
| Id 5: 2,9 M entradas para 410 K filas | El índice por cliente no incluye la fecha: lecturas de tabla inútiles |
| Plan adaptativo pero sigue en bucles anidados | El colector de estadísticas no cambió de método (umbral no alcanzado en la primera ejecución) |
| Acciones | Compartición adaptativa o histograma de `REGION` revisado; índice `(CLIENTE_ID, FECHA)`; `+ADAPTIVE` para ver la alternativa |

---

## 5. Conceptos técnicos importantes

### 5.1. Errores habituales al usar `DBMS_XPLAN`

| Error | Causa | Solución |
| --- | --- | --- |
| `DISPLAY_CURSOR()` muestra una llamada a `DBMS_OUTPUT` | `SERVEROUTPUT ON` en SQL*Plus: la última sentencia de la sesión es `BEGIN DBMS_OUTPUT.GET_LINES...` | `SET SERVEROUTPUT OFF` o indicar el `SQL_ID` |
| `cannot fetch plan for SQL_ID` | El cursor ya no está en la caché, o el hijo indicado no existe | Hijo `NULL`; AWR |
| Sin `A-Rows` | Sin estadísticas de ejecución | `GATHER_PLAN_STATISTICS` o `STATISTICS_LEVEL = ALL` |
| Valores enormes en `ALLSTATS` | Acumulado de todas las ejecuciones | Añadir `LAST` |
| Varios planes para un `SQL_ID` | Varios hijos | Revisar `child number` y `V$SQL_SHARED_CURSOR` ([S32D4](S32D4_CURSOR_SHARING.md)) |
| Plan de `DISPLAY` distinto del real | Es el plan explicado | `DISPLAY_CURSOR` ([S37D2](S37D2_EXPLAIN_PLAN.md)) |
| `A-Time` incoherente en paralelo | Suma de procesos | SQL Monitor para paralelismo |

### 5.2. `DBMS_XPLAN` frente a `EXPLAIN` de PostgreSQL

| Necesidad | Oracle | PostgreSQL ([S36D2](S36D2_EXPLAIN_ANALYZE.md)) |
| --- | --- | --- |
| Plan real con estadísticas | `DISPLAY_CURSOR` + `ALLSTATS LAST` | `EXPLAIN (ANALYZE, BUFFERS)` |
| Valores de los parámetros | `+PEEKED_BINDS` | Parámetros registrados por `auto_explain` |
| Indicaciones que reproducen el plan | `+OUTLINE` | No existe (salvo `pg_hint_plan`) |
| Planes históricos | AWR, STS, SPM | No nativo |
| Memoria por operación | `MEMSTATS` | `Sort`, `Hash`, `Memoize` |
| Comparación de planes | `COMPARE_PLANS` | Herramientas externas |

---

## 6. Ejemplos ilustrativos

### 6.1. Última sentencia de la sesión con estadísticas reales

```sql
SET SERVEROUTPUT OFF
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*) FROM ventas.pedidos WHERE estado = 'PENDIENTE';
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST'));
```

### 6.2. Todos los hijos de un `SQL_ID` con enlaces y *outline*

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('3fz8m2kq9wx7b', NULL, 'TYPICAL +PEEKED_BINDS +OUTLINE'));
```

### 6.3. Plan adaptativo completo

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('3fz8m2kq9wx7b', 1, 'ALLSTATS LAST +ADAPTIVE'));
```

### 6.4. Planes históricos de una sentencia (Diagnostics Pack)

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_WORKLOAD_REPOSITORY(sql_id => '3fz8m2kq9wx7b', format => 'TYPICAL'));
```

### 6.5. Alias para escribir indicaciones correctas

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('3fz8m2kq9wx7b', 1, 'BASIC +ALIAS'));
-- 3 - SEL$58A6D7F6 / "C"@"SEL$1"
-- Indicación válida tras la transformación: /*+ LEADING(@"SEL$58A6D7F6" "P"@"SEL$1" "C"@"SEL$1") */
```

### 6.6. Informe de indicaciones (19c)

```sql
SELECT /*+ INDEX(p pedidos_fecha_ix) FULL(c) USE_HASH(x) */ ...;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'TYPICAL'));
-- Hint Report (identified by operation id / Query Block Name / Object Alias):
-- Total hints for statement: 3 (U - Unused (1))
--    1 -  SEL$1 / "X"@"SEL$1"   U -  USE_HASH(x)   ← alias inexistente
```

### 6.7. Salida en HTML de un plan explicado

```sql
EXPLAIN PLAN FOR SELECT ...;
SELECT DBMS_XPLAN.DISPLAY_PLAN(format => 'ALL', type => 'HTML') FROM dual;
```

---

## 7. Enfoque profesional DBA

- **Conocer todas las funciones** y su fuente (tabla de planes, cursor, AWR, STS, línea base).
- **Dominar los formatos** y la combinación de diagnóstico (`ALLSTATS LAST +PEEKED_BINDS +ALIAS +OUTLINE +ADAPTIVE`).
- **Obtener estadísticas de ejecución** con el coste adecuado (indicación por sentencia, no `STATISTICS_LEVEL = ALL` global).
- **Leer cada sección** con su pregunta: predicados, valores espiados, alias, *outline*, indicaciones, notas.
- **Comparar `E-Rows × Starts` con `A-Rows`** y localizar el primer error.
- **Evitar los errores clásicos** (`SERVEROUTPUT`, `LAST`, hijos).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `STATISTICS_LEVEL = ALL` en todo el sistema | Sobrecarga en todas las sentencias | Por sesión o indicación |
| `GATHER_PLAN_STATISTICS` en sentencias enormes | Ejecución mucho más lenta | SQL Monitor |
| `DISPLAY_WORKLOAD_REPOSITORY` sin licencia | Incumplimiento | Diagnostics Pack |
| Compartir salidas con `Peeked Binds` | Exposición de datos | Anonimizar |
| Usar el *outline* completo como parche permanente | Plan rígido frente a cambios de datos | Líneas base con evolución |

---

## 9. Resumen conceptual

- `DBMS_XPLAN` muestra planes de todas las fuentes. Sus funciones son `DISPLAY`, `DISPLAY_CURSOR`, `DISPLAY_WORKLOAD_REPOSITORY`, `DISPLAY_SQLSET`, `DISPLAY_SQL_PLAN_BASELINE`, `DISPLAY_PLAN` y `COMPARE_PLANS`.
- Los **formatos** combinan un nivel (`BASIC` a `ADVANCED`) con **modificadores**: `ALLSTATS`, `LAST`, `PEEKED_BINDS`, `ALIAS`, `OUTLINE`, `ADAPTIVE`, `HINT_REPORT`...
- Las **estadísticas de ejecución** requieren `GATHER_PLAN_STATISTICS` o `STATISTICS_LEVEL = ALL`, o bien SQL Monitor.
- Cada **sección** responde a una pregunta: alias para las indicaciones, *outline* para reproducir el plan, valores espiados, predicados de acceso y filtro, uso de indicaciones, notas del optimizador y, en 23ai, el informe de análisis SQL.
- Las columnas **`Starts`, `E-Rows`, `A-Rows`, `Buffers`, `Reads`, `Used-Mem`** localizan el primer error de estimación y el coste real.

---

## Referencias y documentación oficial

- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_XPLAN`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html)
- [Oracle Database 19c — SQL Tuning Guide: Generating and Displaying Execution Plans; Reading Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — SQL Tuning Guide: Monitoring Database Operations (SQL Monitor)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — Reference: `V$SQL_PLAN_STATISTICS_ALL`, `STATISTICS_LEVEL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 23ai — SQL Tuning Guide (SQL Analysis Report)](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)

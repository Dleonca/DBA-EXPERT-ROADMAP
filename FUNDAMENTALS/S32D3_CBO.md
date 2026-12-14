# El optimizador basado en costes (CBO) de Oracle

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** el funcionamiento general del optimizador basado en costes se presentó en [S13D1](S13D1_SQL_TUNING_BASICO.md) (sección 2.4); las **estadísticas** (selectividad, cardinalidad, histogramas, estadísticas extendidas, muestreo dinámico, mecanismos adaptativos en su visión general) en [S13D2](S13D2_ESTADISTICAS.md) y su operación en [S25D4](S25D4_ESTADISTICAS_ORACLE.md); los planes, en [S13D3](S13D3_PLANES_EJECUCION.md). Este documento estudia **la arquitectura interna** del CBO: sus tres componentes (**transformador de consultas**, **estimador**, **generador de planes**); las **transformaciones** principales (fusión de vistas, desanidamiento de subconsultas, empuje de predicados, expansión de `OR`, eliminación de uniones, transformación en estrella, colocación de agrupaciones) y su naturaleza heurística o basada en costes; el **modelo de coste** (E/S, CPU, estadísticas del sistema, unidades de coste); la **búsqueda de órdenes de unión** y sus límites; los **objetivos** (`ALL_ROWS`, `FIRST_ROWS_n`); las **características adaptativas** (planes adaptativos, retroalimentación de estadísticas, estadísticas dinámicas, directivas de plan SQL) y su control; `OPTIMIZER_FEATURES_ENABLE`; las **indicaciones** (*hints*) como instrucciones al optimizador; y la **traza 10053** para ver sus decisiones. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El optimizador decide **cómo** ejecutar cada sentencia: en qué orden unir las tablas, con qué método, por qué índices acceder, si reescribir la consulta. De esa decisión depende que una sentencia tarde milisegundos u horas.

El CBO de Oracle es uno de los más sofisticados que existen. Su complejidad tiene dos caras: es capaz de encontrar planes excelentes para consultas muy complejas y, a la vez, sus decisiones pueden cambiar por motivos sutiles (una estadística, un valor de enlace, una versión nueva). Para diagnosticar regresiones y planes inesperados, el DBA necesita conocer:

- qué **reescrituras** hace antes de costear;
- cómo **estima** filas y coste, y dónde suelen fallar las estimaciones;
- cómo **busca** el plan y qué limita esa búsqueda;
- qué mecanismos **adaptativos** pueden cambiar el plan durante o después de la ejecución;
- cómo **ver** su razonamiento (traza 10053) e **influir** en él (estadísticas, indicaciones, gestión de planes).

---

## 2. Fundamentos y conceptos

### 2.1. Componentes

```text
Sentencia analizada (árbol de bloques de consulta)
   │
   ▼
TRANSFORMADOR DE CONSULTAS ── reescrituras equivalentes (heurísticas o costeadas)
   │
   ▼
ESTIMADOR ── selectividad → cardinalidad → coste de cada alternativa (estadísticas, modelo de coste)
   │
   ▼
GENERADOR DE PLANES ── explora órdenes de unión, métodos de acceso y de unión; elige el de menor coste
   │
   ▼
Plan (row sources) → library cache
```

| Concepto | Detalle |
| --- | --- |
| **Bloque de consulta** (*query block*) | Cada `SELECT` (consulta principal, subconsultas, vistas en línea) se optimiza como un bloque; tienen nombres (`SEL$1`, `SEL$2`...) visibles con `+ALIAS` en `DBMS_XPLAN` |
| Transformaciones | Pueden fusionar, dividir o crear bloques |
| Optimización por bloques | Cada bloque se optimiza y su coste se usa en el bloque que lo contiene |

### 2.2. Transformaciones principales

| Transformación | Qué hace | Tipo |
| --- | --- | --- |
| **Fusión de vistas** (*view merging*) | Integra una vista o vista en línea en la consulta exterior para optimizar todo junto | Simple: heurística; compleja (con `GROUP BY`, `DISTINCT`): costeada |
| **Desanidamiento de subconsultas** (*subquery unnesting*) | Convierte `IN`/`EXISTS`/`NOT IN`/`NOT EXISTS` en uniones (semi-uniones, anti-uniones) | Costeado en general |
| **Empuje de predicados** (*predicate pushing*) | Lleva condiciones de la consulta exterior al interior de una vista no fusionable | Heurístico/costeado |
| **Empuje de predicados de unión** (*join predicate pushdown*) | Permite acceder a una vista por índice con el valor de la fila exterior | Costeado |
| **Expansión de `OR`** (*OR expansion*) | Divide una condición `OR` en ramas `UNION ALL` (cada una con su índice) | Costeado (nueva implementación en 12.2+) |
| **Eliminación de uniones** (*join elimination*) | Quita tablas cuya unión no aporta columnas ni filtra (por ejemplo, una clave foránea validada hacia el padre) | Heurístico |
| **Transformación en estrella** | Consultas sobre esquemas en estrella con índices *bitmap* | Costeado (`STAR_TRANSFORMATION_ENABLED`) |
| **Colocación de agrupaciones** (*group-by placement*) | Agrupar antes de unir | Costeado |
| Transformación de tablas temporales (*CTE materialization*) | Materializar o fusionar cláusulas `WITH` | Heurístico + indicaciones (`MATERIALIZE`, `INLINE`) |
| Paso de predicados transitivos | Si `a = b` y `a = 5`, deducir `b = 5` | Heurístico |
| Eliminación de ordenaciones redundantes, simplificación de expresiones | — | Heurístico |

La transformación más influyente en la práctica suele ser el **desanidamiento**: convertir una subconsulta correlacionada ejecutada por fila en una semi-unión *hash* puede reducir el tiempo de horas a segundos (y lo contrario, si la estimación es mala).

### 2.3. El estimador

| Medida | Cálculo |
| --- | --- |
| **Selectividad** | Fracción de filas que cumplen un predicado: a partir de `NUM_DISTINCT`, **histogramas**, mínimos y máximos, nulos, estadísticas extendidas ([S13D2](S13D2_ESTADISTICAS.md), sección 4.2) |
| **Cardinalidad** | Filas estimadas = filas de entrada × selectividad |
| Uniones | Cardinalidad = filas(A) × filas(B) × selectividad de la condición de unión (≈ 1 / máx(NDV)) |
| **Coste** | Estimación del trabajo: E/S de un bloque (lecturas monobloque y multibloque) + CPU, expresado en **unidades** equivalentes a lecturas de un bloque |
| Estadísticas del sistema | Velocidades de E/S y CPU (`DBMS_STATS.GATHER_SYSTEM_STATS`; por defecto, valores sin carga: `NOWORKLOAD`) |
| `DB_FILE_MULTIBLOCK_READ_COUNT` | Interviene en el coste de los recorridos completos (mejor dejarlo sin fijar) |
| Coste ≠ tiempo | Comparar costes solo tiene sentido entre planes de la **misma** sentencia ([S13D3](S13D3_PLANES_EJECUCION.md), sección 4.3) |

Fuentes clásicas de error de estimación:

| Fuente | Efecto |
| --- | --- |
| Columnas **correlacionadas** sin estadísticas extendidas | Subestimación al multiplicar selectividades |
| Valores **fuera de rango** (claves crecientes) | Subestimación para los datos recientes |
| Funciones sobre columnas, expresiones complejas | Selectividades por defecto (1 %, 5 %) |
| Variables de enlace con distribución sesgada | El plan del valor espiado se usa para todos ([S32D4](S32D4_CURSOR_SHARING.md)) |
| Uniones de muchas tablas | Errores que se **multiplican** a lo largo del árbol |
| Tablas temporales sin estadísticas | Muestreo dinámico o estimaciones por defecto |

### 2.4. El generador de planes

| Aspecto | Detalle |
| --- | --- |
| Espacio de búsqueda | Órdenes de unión × métodos de unión (bucles anidados, *hash*, *merge*) × métodos de acceso |
| Permutaciones | Con N tablas, N! órdenes; el optimizador **limita** las permutaciones exploradas por bloque y usa heurísticas para el orden inicial (tablas con menor cardinalidad primero) |
| Poda | Abandona órdenes cuyo coste parcial ya supera el mejor encontrado |
| Consecuencia | Con muchas tablas, el plan elegido puede no ser el óptimo global; reescribir en bloques o usar indicaciones de orden (`LEADING`) ayuda |
| **Objetivo** (`OPTIMIZER_MODE`) | `ALL_ROWS` (por defecto: menor coste total), `FIRST_ROWS_n` (menor coste para las primeras *n* filas: favorece bucles anidados e índices); `FETCH FIRST n ROWS` activa un objetivo similar en la sentencia |

### 2.5. Características adaptativas

| Mecanismo | Cuándo actúa | Efecto | Control |
| --- | --- | --- | --- |
| **Planes adaptativos** | **Durante la primera ejecución** | Para una unión, el plan incluye alternativas (bucles anidados y *hash*); un **colector de estadísticas** cuenta filas reales y, si superan un umbral, se cambia de método; también distribución adaptativa en paralelo | `OPTIMIZER_ADAPTIVE_PLANS` (`TRUE` por defecto) |
| **Retroalimentación de estadísticas** (*statistics feedback*) | **Tras** una ejecución con estimaciones muy erróneas | La siguiente ejecución se reoptimiza con las cardinalidades reales (nuevo hijo, `IS_REOPTIMIZABLE`) | Parte de `OPTIMIZER_ADAPTIVE_STATISTICS` (según versión) |
| **Estadísticas dinámicas** | En el análisis | Muestreo de bloques para estimar (nivel por defecto 2: tablas sin estadísticas; nivel 11: automático) | `OPTIMIZER_DYNAMIC_SAMPLING` |
| **Directivas de plan SQL** | Persistentes, tras errores de estimación | Ordenan usar estadísticas dinámicas para ciertas combinaciones de predicados y sugieren grupos de columnas | Parte de `OPTIMIZER_ADAPTIVE_STATISTICS` (`FALSE` por defecto desde 12.2/19c) |
| Compartición adaptativa de cursores | Con variables de enlace y datos sesgados | Hijos distintos según los valores ([S32D4](S32D4_CURSOR_SHARING.md)) | Automático |

Desde 12.2, las **estadísticas adaptativas** (directivas, retroalimentación de cardinalidad en ciertos casos) están **desactivadas** por defecto (`OPTIMIZER_ADAPTIVE_STATISTICS = FALSE`) porque en 12.1 provocaban demasiadas variaciones de plan y análisis costosos; los **planes adaptativos** siguen activos.

---

## 3. Arquitectura y componentes

### 3.1. Parámetros que influyen en el CBO

| Parámetro | Efecto | Recomendación |
| --- | --- | --- |
| `OPTIMIZER_MODE` | Objetivo | `ALL_ROWS` en general; `FIRST_ROWS_n` por sesión o sentencia |
| **`OPTIMIZER_FEATURES_ENABLE`** | Comportamiento del optimizador de una versión concreta | Mantener el de la versión actual; bajarlo es un recurso temporal tras actualizar |
| `OPTIMIZER_ADAPTIVE_PLANS` / `_STATISTICS` | Características adaptativas | Valores por defecto |
| `OPTIMIZER_DYNAMIC_SAMPLING` | Muestreo | 2 por defecto |
| `OPTIMIZER_INDEX_COST_ADJ`, `OPTIMIZER_INDEX_CACHING` | Sesgos a favor de los índices | **No** modificar (herencia de versiones antiguas) |
| `DB_FILE_MULTIBLOCK_READ_COUNT` | Coste de recorridos completos | Sin fijar |
| `CURSOR_SHARING` | Sustitución de literales | `EXACT` ([S32D4](S32D4_CURSOR_SHARING.md)) |
| `STAR_TRANSFORMATION_ENABLED` | Transformación en estrella | Según el esquema |
| `OPTIMIZER_USE_SQL_PLAN_BASELINES`, `OPTIMIZER_CAPTURE_SQL_PLAN_BASELINES` | Gestión de planes ([S32D5](S32D5_EXECUTION_PLANS.md)) | Uso por defecto; captura según la estrategia |

### 3.2. Indicaciones (*hints*)

| Tipo | Ejemplos |
| --- | --- |
| Objetivo | `ALL_ROWS`, `FIRST_ROWS(10)` |
| Acceso | `FULL(t)`, `INDEX(t idx)`, `INDEX_FFS`, `NO_INDEX` |
| Orden y método de unión | `LEADING(a b c)`, `USE_NL(b)`, `USE_HASH(c)`, `SWAP_JOIN_INPUTS` |
| Transformaciones | `MERGE`/`NO_MERGE`, `UNNEST`/`NO_UNNEST`, `PUSH_PRED`, `MATERIALIZE`/`INLINE`, `OR_EXPAND` |
| Paralelismo | `PARALLEL(t 8)`, `PQ_DISTRIBUTE` |
| Estadísticas | `CARDINALITY` (no documentada oficialmente), `OPT_ESTIMATE` (interna), `DYNAMIC_SAMPLING(t 4)` |
| Otros | `GATHER_PLAN_STATISTICS`, `RESULT_CACHE`, `OPT_PARAM('parametro' valor)` |

| Reglas | Detalle |
| --- | --- |
| Sintaxis | `/*+ ... */` justo tras la palabra clave (`SELECT`, `UPDATE`...); un error de sintaxis hace que se **ignoren** sin aviso |
| Alias | Deben usar los alias de la consulta y, en vistas, el bloque de consulta (`@SEL$2`) |
| Naturaleza | Restringen el espacio de búsqueda; no son "sugerencias" opcionales cuando son válidos y aplicables |
| Riesgo | Planes fijados a mano que dejan de ser buenos cuando cambian los datos |
| Informe de uso (19c+) | `DBMS_XPLAN` con `+HINT_REPORT` indica qué indicaciones se usaron y cuáles no (y por qué) |

### 3.3. Traza 10053

| Aspecto | Detalle |
| --- | --- |
| Qué es | Traza del optimizador: parámetros, transformaciones consideradas y su resultado, estadísticas usadas, estimaciones por tabla y unión, órdenes de unión explorados con sus costes, plan final y su *outline* |
| Activación | `ALTER SESSION SET EVENTS '10053 trace name context forever, level 1'` antes de un **análisis duro** de la sentencia; o `DBMS_SQLDIAG.DUMP_TRACE(p_sql_id => ..., p_component => 'Optimizer')` para un cursor existente |
| Uso | Entender por qué no se eligió un índice o una transformación, de dónde sale una cardinalidad |
| Volumen | Grande (miles de líneas por sentencia compleja): leer por secciones (`BASE STATISTICAL INFORMATION`, `SINGLE TABLE ACCESS PATH`, `OPTIMIZER STATISTICS AND COMPUTATIONS`, `Join order[n]`, `Final cost for query block`) |

---

## 4. Funcionamiento interno

### 4.1. Desanidamiento de una subconsulta

```sql
SELECT c.* FROM clientes c
WHERE  EXISTS (SELECT 1 FROM pedidos p WHERE p.cliente_id = c.id AND p.estado = 'PENDIENTE');
```

| Sin desanidar | Desanidada |
| --- | --- |
| `FILTER`: para cada cliente, ejecutar la subconsulta (por índice) | `HASH JOIN SEMI` (o `NESTED LOOPS SEMI`) entre clientes y pedidos pendientes |
| Coste ∝ número de clientes × coste de la subconsulta | Coste ∝ un recorrido de cada lado |
| Bueno si hay pocos clientes | Bueno si hay muchos |

El optimizador costea ambas alternativas; si la estimación de filas es errónea, puede elegir la incorrecta. `/*+ UNNEST */` o `/*+ NO_UNNEST */` en la subconsulta fuerzan una u otra para probar.

### 4.2. Un plan adaptativo en acción

```text
Plan inicial (estimación: 10 filas de A)          Colector de estadísticas
  HASH JOIN                     (inactivo)    ┐
    NESTED LOOPS                (activo)      │  si A devuelve > umbral (p. ej. 120 filas) →
      STATISTICS COLLECTOR                    │  se desactiva NESTED LOOPS y se activa HASH JOIN
        TABLE ACCESS FULL A                   │
      TABLE ACCESS BY INDEX ROWID B           │
        INDEX RANGE SCAN B_IX                 │
    TABLE ACCESS FULL B         (inactivo)    ┘
Nota del plan: "this is an adaptive plan (rows marked '-' are inactive)"
```

El plan final queda fijado para las siguientes ejecuciones del mismo hijo.

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de decisiones del CBO

| Pregunta | Herramienta |
| --- | --- |
| ¿Qué transformaciones se aplicaron? | `DBMS_XPLAN` con `+ALIAS +OUTLINE` (bloques y transformaciones en el *outline*); traza 10053 |
| ¿De dónde sale esta cardinalidad? | `E-Rows` frente a `A-Rows` ([S13D3](S13D3_PLANES_EJECUCION.md)); estadísticas de las columnas; 10053 |
| ¿Por qué no usa el índice? | Coste estimado de las alternativas (10053), selectividad, *clustering factor*, tipo de datos, función sobre la columna |
| ¿Se usaron estadísticas dinámicas o directivas? | Sección `Note` del plan |
| ¿Es un plan adaptativo o reoptimizado? | `Note`, `V$SQL.IS_RESOLVED_ADAPTIVE_PLAN`, `IS_REOPTIMIZABLE` |
| ¿Se aplicaron las indicaciones? | `+HINT_REPORT` (19c+) |

### 5.2. Optimizador de Oracle frente al de PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Transformaciones | Muy amplias (costeadas y heurísticas) | Más limitadas (*pull-up* de subconsultas y uniones, aplanado) |
| Búsqueda de órdenes de unión | Permutaciones limitadas + heurísticas | Programación dinámica hasta `join_collapse_limit`/`geqo_threshold`, algoritmo genético por encima |
| Adaptación en ejecución | Planes adaptativos | No |
| Retroalimentación | Estadísticas, directivas | No |
| Indicaciones | Nativas | No en el núcleo (`pg_hint_plan`) |
| Traza de decisiones | 10053 | `debug_print_plan`, sin traza de alternativas |
| Modelo de coste | Unidades de lectura de un bloque, CPU, estadísticas del sistema | `seq_page_cost`, `random_page_cost`, `cpu_*_cost` |

---

## 6. Ejemplos ilustrativos

### 6.1. Bloques de consulta y *outline*

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('8w3k2t9q1xvzn', 0, 'TYPICAL +ALIAS +OUTLINE'));
```

```text
Query Block Name / Object Alias (identified by operation id):
   1 - SEL$5DA710D3
   2 - SEL$5DA710D3 / C@SEL$1
   3 - SEL$5DA710D3 / P@SEL$2

Outline Data
  /*+
      BEGIN_OUTLINE_DATA
      UNNEST(@"SEL$2")
      OUTLINE_LEAF(@"SEL$5DA710D3")
      FULL(@"SEL$5DA710D3" "C"@"SEL$1")
      INDEX_RS_ASC(@"SEL$5DA710D3" "P"@"SEL$2" ("PEDIDOS"."CLIENTE_ID" "PEDIDOS"."ESTADO"))
      LEADING(@"SEL$5DA710D3" "C"@"SEL$1" "P"@"SEL$2")
      USE_HASH(@"SEL$5DA710D3" "P"@"SEL$2")
      ...
      END_OUTLINE_DATA
  */
```

El nombre `SEL$5DA710D3` indica un bloque resultante de una transformación (aquí, el desanidamiento de `SEL$2` en `SEL$1`).

### 6.2. Informe de indicaciones (19c+)

```sql
SELECT /*+ INDEX(p pedidos_fecha_ix) USE_NL(c) */ ...
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'TYPICAL +HINT_REPORT'));
```

```text
Hint Report (identified by operation id / Query Block Name / Object Alias):
Total hints for statement: 2 (U - Unused (1))
   3 -  SEL$1 / P@SEL$1
           -  INDEX(p pedidos_fecha_ix)
   2 -  SEL$1 / C@SEL$1
         U -  USE_NL(c)
```

### 6.3. Traza 10053 de un cursor existente

```sql
EXEC DBMS_SQLDIAG.DUMP_TRACE(p_sql_id => '8w3k2t9q1xvzn', p_child_number => 0, p_component => 'Optimizer', p_file_id => 'cbo_8w3k');
SELECT value FROM v$diag_info WHERE name = 'Default Trace File';
```

### 6.4. Probar el efecto de una transformación

```sql
SELECT /*+ NO_UNNEST */ ... ;      -- forzar el FILTER para comparar
SELECT /*+ OPT_PARAM('optimizer_adaptive_plans' 'false') */ ... ;   -- parámetro documentado, solo para pruebas
```

### 6.5. Estado adaptativo de los cursores

```sql
SELECT sql_id, child_number, plan_hash_value, is_resolved_adaptive_plan, is_reoptimizable, executions
FROM   v$sql WHERE sql_id = '8w3k2t9q1xvzn';

SELECT directive_id, type, state, reason FROM dba_sql_plan_directives WHERE ROWNUM <= 10;
```

---

## 7. Enfoque profesional DBA

- **Conocer los tres componentes** del CBO y en cuál de ellos se origina un plan inesperado.
- **Identificar las transformaciones** aplicadas (bloques de consulta, *outline*) y saber probar alternativas con indicaciones.
- **Diagnosticar las estimaciones**: comparar estimado y real, localizar la fuente del error (correlaciones, rangos, enlaces, funciones).
- **Entender las características adaptativas** y su configuración por defecto en 19c+.
- **Usar las indicaciones con prudencia**: como herramienta de diagnóstico y, en producción, preferiblemente mediante gestión de planes ([S32D5](S32D5_EXECUTION_PLANS.md)).
- **Usar la traza 10053** para los casos difíciles.
- **No tocar** parámetros que sesgan el modelo (`OPTIMIZER_INDEX_COST_ADJ`) ni parámetros ocultos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Indicaciones con alias incorrectos | Ignoradas sin aviso | `+HINT_REPORT` |
| Bajar `OPTIMIZER_FEATURES_ENABLE` globalmente tras actualizar | Se pierden mejoras; deuda permanente | Resolver las regresiones concretas |
| `OPTIMIZER_ADAPTIVE_STATISTICS = TRUE` sin pruebas | Inestabilidad y análisis costosos | Valor por defecto |
| Estadísticas del sistema recopiladas en un momento atípico | Sesgo en todos los planes | Valores por defecto salvo motivo |
| Uniones de decenas de tablas | Búsqueda limitada, estimaciones multiplicadas | Reescribir, estadísticas extendidas |
| Traza 10053 en producción en bucle | Volumen | Puntual |

---

## 9. Resumen conceptual

- El CBO tiene tres componentes: el **transformador** (reescrituras equivalentes, heurísticas o costeadas), el **estimador** (selectividad → cardinalidad → **coste** en unidades de lectura de un bloque, con E/S y CPU) y el **generador de planes** (órdenes de unión, métodos, búsqueda limitada con poda).
- Las transformaciones clave son la **fusión de vistas**, el **desanidamiento de subconsultas**, el **empuje de predicados**, la **expansión de `OR`**, la **eliminación de uniones** y la **transformación en estrella**; los bloques resultantes aparecen en el *outline*.
- Los errores de estimación (correlaciones, rangos, enlaces sesgados, funciones, uniones largas) son la causa más común de planes malos.
- Las características adaptativas incluyen **planes adaptativos** (activos por defecto), **retroalimentación**, **estadísticas dinámicas** y **directivas** (desactivadas por defecto desde 12.2).
- Las **indicaciones** restringen el espacio de búsqueda (comprobables con `+HINT_REPORT`) y la **traza 10053** muestra todo el razonamiento del optimizador.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Query Optimizer Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-optimizer-concepts.html)
- [Oracle Database 19c — SQL Tuning Guide: Query Transformations](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html)
- [Oracle Database 19c — SQL Tuning Guide: Adaptive Query Optimization (en Query Optimizer Concepts)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-optimizer-concepts.html)
- [Oracle Database 19c — SQL Tuning Guide: Influencing the Optimizer (hints, `+HINT_REPORT`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/influencing-the-optimizer.html)
- [Oracle Database 19c — SQL Language Reference: Hints](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Comments.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_SQLDIAG (`DUMP_TRACE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SQLDIAG.html)

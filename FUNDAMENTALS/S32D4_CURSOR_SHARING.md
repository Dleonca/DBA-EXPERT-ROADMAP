# Compartición de cursores en Oracle

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la *library cache* con sus cursores padre e hijo, los motivos de no compartición (`V$SQL_SHARED_CURSOR`) y la inundación por literales se estudiaron en [S31D3](S31D3_SHARED_POOL.md); el análisis y sus cachés, en [S32D2](S32D2_PARSING.md); el optimizador y el *bind peeking* en su contexto, en [S32D3](S32D3_CBO.md). Este documento estudia el **equilibrio** que gobierna la compartición de cursores: compartir **demasiado poco** (un cursor por literal: análisis duros, *shared pool* inundada) frente a compartir **demasiado** (un único plan para valores con distribuciones muy distintas). Trata el parámetro **`CURSOR_SHARING`** (`EXACT`, `FORCE`; `SIMILAR` obsoleto) y la sustitución de literales; el ***bind peeking***; la **compartición adaptativa de cursores** (cursores sensibles y conscientes de los enlaces, histogramas de ejecución, rangos de selectividad); los **cursores hijo** que se multiplican (por tipos y longitudes de los enlaces, entornos, idioma) y el límite de hijos; la relación con los **histogramas**; y la **monitorización** y corrección. La fijación de planes (líneas base, perfiles, parches) se estudia en [S32D5](S32D5_EXECUTION_PLANS.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Compartir cursores es lo que permite a Oracle atender miles de ejecuciones por segundo sin optimizar cada una. Pero un cursor compartido tiene **un plan** (por hijo), y un plan óptimo para un valor puede ser pésimo para otro:

```sql
SELECT * FROM pedidos WHERE estado = :b1;
--  :b1 = 'ANULADO'   → 0,01 % de las filas → índice
--  :b1 = 'CERRADO'   → 95 % de las filas   → recorrido completo
```

Si el primer valor espiado fue `'ANULADO'`, todas las ejecuciones con `'CERRADO'` usarán el índice (millones de accesos por fila). Si fue `'CERRADO'`, las consultas de `'ANULADO'` recorrerán toda la tabla.

Oracle resuelve este dilema con varios mecanismos, cada uno con sus efectos secundarios. Entenderlos explica por qué una misma sentencia "a veces va bien y a veces no", por qué hay sentencias con cientos de cursores hijo y cuándo usar `CURSOR_SHARING = FORCE`.

---

## 2. Fundamentos y conceptos

### 2.1. Dos extremos

| Extremo | Mecanismo | Ventaja | Problema |
| --- | --- | --- | --- |
| **No compartir** | Literales (un padre por valor) | Cada plan es óptimo para su valor | Análisis duros, CPU, *shared pool* inundada, `ORA-04031` ([S31D3](S31D3_SHARED_POOL.md), sección 4.2) |
| **Compartir siempre** | Variables de enlace con un plan único | Sin análisis duros | Un plan para todos los valores |
| Equilibrio | Variables de enlace + **compartición adaptativa** (varios hijos según el rango de valores) | Pocos planes, adaptados a grupos de valores | Complejidad, algunos hijos adicionales |

### 2.2. `CURSOR_SHARING`

| Valor | Comportamiento |
| --- | --- |
| **`EXACT`** (por defecto) | Solo comparten cursores las sentencias con **texto idéntico** |
| **`FORCE`** | Oracle **sustituye los literales** por variables de enlace generadas por el sistema (`:"SYS_B_0"`, `:"SYS_B_1"`...) antes de buscar en la *library cache* |
| `SIMILAR` | Obsoleto (desaconsejado desde 11g, sin efecto en versiones actuales: se comporta como `FORCE`) |

| Consideraciones de `FORCE` | Detalle |
| --- | --- |
| Uso | **Paliativo** para aplicaciones con literales que no pueden modificarse a corto plazo |
| Alcance | Por instancia, por sesión (`ALTER SESSION`) o por sentencia (`/*+ CURSOR_SHARING_EXACT */` para excluirla) |
| Efectos | Los literales que importan al optimizador (distribuciones sesgadas) se convierten en enlaces: depende de *bind peeking* y de la compartición adaptativa |
| No sustituye | Literales en ciertas posiciones (por ejemplo, en algunas cláusulas o cuando cambiarían la semántica) |
| Coste | Algo de CPU para normalizar cada sentencia |

### 2.3. *Bind peeking*

| Aspecto | Detalle |
| --- | --- |
| Qué es | En el **análisis duro**, el optimizador **espía** el valor de las variables de enlace y lo usa para estimar la selectividad (con histogramas si existen) |
| Consecuencia | El plan del cursor hijo se optimiza para el **primer** valor visto; las ejecuciones siguientes lo reutilizan |
| Riesgo | El plan depende del valor de la primera ejecución tras cada análisis duro (tras reinicios, invalidaciones, expulsión de la *shared pool*): planes "aleatorios" |
| Ver los valores espiados | `DBMS_XPLAN.DISPLAY_CURSOR(..., '+PEEKED_BINDS')`, `V$SQL_BIND_CAPTURE` |

### 2.4. Compartición adaptativa de cursores (ACS, 11g+)

| Estado del cursor (`V$SQL`) | Significado |
| --- | --- |
| **`IS_BIND_SENSITIVE = Y`** | El optimizador detectó que el plan **podría** depender del valor (hay histograma en la columna, o predicado de rango con enlaces) |
| **`IS_BIND_AWARE = Y`** | Oracle ya observó ejecuciones con rendimientos muy distintos y ha decidido **elegir el hijo según el valor** |
| `IS_SHAREABLE = N` | Hijo retirado (sustituido por otro) |

| Mecanismo | Detalle |
| --- | --- |
| Monitorización | Para un cursor sensible, Oracle registra el número de filas procesadas por ejecución en un **histograma de ejecución** (`V$SQL_CS_HISTOGRAM`, cubetas por orden de magnitud) |
| Transición a consciente | Si las ejecuciones caen en cubetas muy distintas, el cursor pasa a ser consciente de los enlaces en el siguiente análisis |
| Selección del hijo | Para cada ejecución, calcula la **selectividad** del valor y busca un hijo cuyo **rango de selectividades** (`V$SQL_CS_SELECTIVITY`) lo incluya; si no hay, análisis duro y nuevo hijo (o ampliación del rango de uno con el mismo plan) |
| Limitaciones | Necesita **varias ejecuciones** "malas" antes de reaccionar; aplica a predicados con histogramas o rangos; no se aplica a todos los casos (por ejemplo, con más de un número de enlaces muy alto) |
| Indicación | `/*+ BIND_AWARE */` hace que el cursor sea consciente desde el principio (evita las ejecuciones "malas" iniciales) |

### 2.5. Por qué se multiplican los hijos

| Motivo (`V$SQL_SHARED_CURSOR`) | Situación típica |
| --- | --- |
| **`BIND_LENGTH_UPGRADEABLE`** / `BIND_MISMATCH` | El controlador envía cadenas con longitudes distintas: Oracle agrupa las longitudes de enlace en **cubetas** (hasta 32, 128, 2000, 4000 bytes...) y crea un hijo por cubeta; o tipos distintos (`NUMBER` frente a `VARCHAR2`, `DATE` frente a `TIMESTAMP`) |
| `BIND_EQUIV_FAILURE` | Compartición adaptativa: hijos por rangos de selectividad |
| `USE_FEEDBACK_STATS` | Retroalimentación de estadísticas: reoptimización ([S32D3](S32D3_CBO.md)) |
| `OPTIMIZER_MISMATCH` | Sesiones con parámetros del optimizador distintos |
| `LANGUAGE_MISMATCH` | Idioma o NLS distintos |
| `AUTH_CHECK_MISMATCH`, `TRANSLATION_MISMATCH` | Mismo texto con objetos o esquemas distintos |
| `ROLL_INVALID_MISMATCH` | Invalidación escalonada tras estadísticas ([S25D4](S25D4_ESTADISTICAS_ORACLE.md)) |
| `PQ_SLAVE_MISMATCH`, `TOP_LEVEL_RPI_CURSOR` | Paralelismo, cursores de SQL recursivo |

| Límite de hijos | Detalle |
| --- | --- |
| Umbral de obsolescencia | Cuando un padre acumula demasiados hijos (8 192 en 19c, controlado internamente), Oracle marca el padre como **obsoleto** y crea uno nuevo, para que las búsquedas no recorran listas interminables |
| Síntomas antes del límite | `cursor: mutex S`, `cursor: mutex X`, `library cache: mutex X` en la búsqueda; mucha memoria en la *shared pool* |

---

## 3. Arquitectura y componentes

### 3.1. Vistas de compartición

| Vista | Contenido |
| --- | --- |
| `V$SQLAREA` | `VERSION_COUNT` por padre |
| `V$SQL` | Hijos: `CHILD_NUMBER`, `PLAN_HASH_VALUE`, `IS_BIND_SENSITIVE`, `IS_BIND_AWARE`, `IS_SHAREABLE`, `IS_OBSOLETE`, ejecuciones, lecturas |
| **`V$SQL_SHARED_CURSOR`** | Motivos de no compartición por hijo |
| `V$SQL_CS_HISTOGRAM` | Histograma de ejecuciones (filas procesadas) por hijo |
| `V$SQL_CS_SELECTIVITY` | Rangos de selectividad por hijo y predicado (cursores conscientes) |
| `V$SQL_CS_STATISTICS` | Estadísticas de ejecución usadas para decidir |
| `V$SQL_BIND_CAPTURE` | Valores de enlace capturados (muestreados) |
| `V$SQL_BIND_METADATA` | Tipos y longitudes máximas de los enlaces por hijo |

### 3.2. Histogramas y compartición

| Situación | Efecto |
| --- | --- |
| Columna sin histograma | Selectividad uniforme: el valor espiado no cambia la estimación → un plan para todos (estable) |
| Columna con histograma | El valor espiado importa → cursor sensible → posible ACS |
| Histogramas creados "por accidente" (`SIZE AUTO` sobre columnas usadas en predicados con algo de sesgo) | Inestabilidad de planes en sentencias con enlaces |
| Decisión de diseño | Histogramas donde el sesgo justifica planes distintos; no donde un plan único es aceptable ([S13D2](S13D2_ESTADISTICAS.md)) |

---

## 4. Funcionamiento interno

### 4.1. Evolución de un cursor con ACS

```text
Ejecución 1: :b1 = 'ANULADO' → análisis duro, bind peeking → plan con índice (hijo 0, sensible)
Ejecuciones 2..4: :b1 = 'CERRADO' → reutiliza el hijo 0 (índice) → millones de filas: lento
              → el histograma de ejecución del hijo 0 registra cubetas muy distintas
Ejecución 5: :b1 = 'CERRADO' → el cursor pasa a ser consciente (bind aware) → análisis duro
              → selectividad de 'CERRADO' = 0,95 → plan con recorrido completo (hijo 1)
              → hijo 1 guarda su rango de selectividad [0,86 .. 1,0]
Ejecución 6: :b1 = 'ANULADO' → selectividad 0,0001 → no entra en el rango del hijo 1
              → análisis duro → plan con índice (hijo 2) con rango [0,00009 .. 0,00011]
...
Ejecuciones siguientes: cada valor elige el hijo cuyo rango lo contiene (análisis blando)
```

### 4.2. Explosión de hijos por longitudes de cadena

```text
Aplicación .NET/Java que enlaza cadenas con la longitud real del valor:
  :nombre = 'Ana' (3)        → hijo con cubeta ≤ 32
  :nombre = 'Fernández ...' (40) → BIND_LENGTH_UPGRADEABLE → hijo con cubeta ≤ 128
  combinaciones de varias variables de cadena × cubetas → decenas o cientos de hijos
Corrección: que el controlador declare un tamaño fijo para los parámetros de cadena
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de problemas de compartición

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| Muchos análisis duros, muchos `SQL_ID` parecidos | `FORCE_MATCHING_SIGNATURE` | Variables de enlace; `FORCE` como paliativo |
| `VERSION_COUNT` alto | `V$SQL_SHARED_CURSOR` | Corregir la causa (tipos y longitudes de enlace, entornos) |
| Rendimiento errático de una sentencia con enlaces | `V$SQL` (varios `PLAN_HASH_VALUE`, sensibles/conscientes), `+PEEKED_BINDS` | Histogramas, ACS, indicación `BIND_AWARE`, o plan fijo aceptable para todos ([S32D5](S32D5_EXECUTION_PLANS.md)) |
| Plan malo tras un reinicio o una invalidación | Valor espiado en el nuevo análisis duro | Líneas base de planes |
| `cursor: mutex S/X` | Hijos numerosos | Reducir hijos |

### 5.2. Compartición: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Ámbito | Cursores compartidos entre sesiones | Sentencias preparadas por sesión |
| Literales | Inundación de la *shared pool*; `CURSOR_SHARING = FORCE` | Sin memoria compartida afectada; `pg_stat_statements` normaliza para medir |
| Plan según el valor | *Bind peeking* + compartición adaptativa | Planes **a medida** (con el valor) durante las primeras ejecuciones y luego **genérico** si no es peor (`plan_cache_mode = auto`) |
| Forzar comportamiento | `CURSOR_SHARING`, `BIND_AWARE`, líneas base | `plan_cache_mode = force_custom_plan / force_generic_plan` |

---

## 6. Ejemplos ilustrativos

### 6.1. Sentencias con muchos hijos y sus motivos

```sql
SELECT sql_id, version_count, executions, SUBSTR(sql_text, 1, 60) AS texto
FROM   v$sqlarea WHERE version_count > 20 ORDER BY version_count DESC FETCH FIRST 10 ROWS ONLY;

-- Recuento de motivos para un SQL_ID (columnas con 'Y')
SELECT SUM(DECODE(bind_mismatch, 'Y', 1, 0))            AS bind_mismatch,
       SUM(DECODE(bind_length_upgradeable, 'Y', 1, 0))  AS bind_length,
       SUM(DECODE(bind_equiv_failure, 'Y', 1, 0))       AS acs,
       SUM(DECODE(optimizer_mismatch, 'Y', 1, 0))       AS optimizer,
       SUM(DECODE(language_mismatch, 'Y', 1, 0))        AS idioma,
       SUM(DECODE(use_feedback_stats, 'Y', 1, 0))       AS feedback
FROM   v$sql_shared_cursor WHERE sql_id = '8w3k2t9q1xvzn';
```

### 6.2. Estado ACS de una sentencia

```sql
SELECT child_number, plan_hash_value, executions, is_bind_sensitive, is_bind_aware, is_shareable,
       ROUND(buffer_gets / NULLIF(executions, 0)) AS gets_por_ejec
FROM   v$sql WHERE sql_id = '8w3k2t9q1xvzn' ORDER BY child_number;

SELECT child_number, predicate, range_id, low, high FROM v$sql_cs_selectivity WHERE sql_id = '8w3k2t9q1xvzn';
SELECT child_number, bucket_id, count FROM v$sql_cs_histogram WHERE sql_id = '8w3k2t9q1xvzn';
```

### 6.3. Valores espiados

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('8w3k2t9q1xvzn', 0, 'TYPICAL +PEEKED_BINDS'));
--  Peeked Binds (identified by position):
--     1 - :B1 (VARCHAR2(30), CSID=873): 'ANULADO'
```

### 6.4. `CURSOR_SHARING = FORCE` en una sesión

```sql
ALTER SESSION SET cursor_sharing = FORCE;
SELECT * FROM app.pedidos WHERE id = 81233;
SELECT sql_text FROM v$sql WHERE sql_text LIKE 'SELECT * FROM app.pedidos WHERE id =%';
--  SELECT * FROM app.pedidos WHERE id = :"SYS_B_0"
```

### 6.5. Cursor consciente desde el principio

```sql
SELECT /*+ BIND_AWARE */ * FROM app.pedidos WHERE estado = :b1;
```

### 6.6. Tipos y longitudes de los enlaces por hijo

```sql
SELECT child_number, position, datatype, max_length FROM v$sql_bind_metadata
WHERE  address IN (SELECT child_address FROM v$sql WHERE sql_id = '8w3k2t9q1xvzn')
ORDER  BY child_number, position;
```

---

## 7. Enfoque profesional DBA

- **Entender el equilibrio** entre compartir poco (literales) y compartir demasiado (un plan para valores muy distintos).
- **Usar `CURSOR_SHARING = FORCE`** solo como paliativo temporal y acotado.
- **Conocer *bind peeking* y ACS** (sensible, consciente, histogramas de ejecución, rangos de selectividad) para explicar planes "aleatorios".
- **Diagnosticar la multiplicación de hijos** con `V$SQL_SHARED_CURSOR` y corregir su causa (controladores, tipos, entornos).
- **Decidir los histogramas** pensando en sus efectos sobre los cursores con enlaces.
- **Estabilizar** con planes gestionados cuando un único plan es aceptable ([S32D5](S32D5_EXECUTION_PLANS.md)).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `CURSOR_SHARING = FORCE` global permanente | Planes únicos para datos sesgados; deuda técnica | Corregir la aplicación |
| Controladores con longitudes de enlace variables | Explosión de hijos | Tamaños fijos |
| Histogramas innecesarios | Inestabilidad | Revisar `METHOD_OPT` |
| Confiar en ACS para valores extremos raros | Ejecuciones lentas antes de adaptarse | `BIND_AWARE` o líneas base |
| Muchas versiones por sesiones con parámetros distintos | Hijos y planes distintos | Homogeneizar entornos |
| Vaciar la *shared pool* para "resolver" planes | Análisis duros masivos con valores espiados al azar | Líneas base |

---

## 9. Resumen conceptual

- La compartición de cursores equilibra **compartir poco** (literales: análisis duros, inundación) y **compartir demasiado** (un plan para valores con distribuciones distintas).
- **`CURSOR_SHARING = FORCE`** sustituye literales por enlaces del sistema (`SYS_B_n`) y es un paliativo; `EXACT` es el valor por defecto; `SIMILAR` está obsoleto.
- El ***bind peeking*** optimiza con el valor del primer análisis duro; la **compartición adaptativa** marca cursores **sensibles**, observa sus ejecuciones y los hace **conscientes**, con hijos por **rangos de selectividad**.
- Los hijos se multiplican por **tipos y longitudes de enlace**, entornos del optimizador, idioma, ACS y retroalimentación; un número excesivo provoca contención de *mutex* y obsolescencia del padre.
- Los **histogramas** determinan si un cursor es sensible; `V$SQL_SHARED_CURSOR`, `V$SQL_CS_*` y `+PEEKED_BINDS` permiten diagnosticar.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Improving Real-World Performance Through Cursor Sharing](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/improving-rwp-cursor-sharing.html)
- [Oracle Database 19c — SQL Tuning Guide: Adaptive Cursor Sharing](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/improving-rwp-cursor-sharing.html)
- [Oracle Database 19c — Reference: `CURSOR_SHARING`, `V$SQL_SHARED_CURSOR`, `V$SQL_CS_HISTOGRAM`, `V$SQL_CS_SELECTIVITY`, `V$SQL_BIND_CAPTURE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — SQL Tuning Guide: Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/histograms.html)

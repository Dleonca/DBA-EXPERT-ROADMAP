# El CBO de Oracle: costes y cardinalidades

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** la arquitectura interna del CBO (transformador, estimador, generador de planes), las transformaciones, la búsqueda de órdenes de unión, los objetivos, las características adaptativas, las indicaciones y la traza 10053 se estudiaron en [S32D3](S32D3_CBO.md); las estadísticas de Oracle y la estimación de una igualdad (incluidos los valores fuera de rango), en [S13D2](S13D2_ESTADISTICAS.md) (sección 4.2) y [S25D4](S25D4_ESTADISTICAS_ORACLE.md); el *bind peeking* y la compartición adaptativa, en [S32D4](S32D4_CURSOR_SHARING.md); los índices y el *clustering factor*, en [S35D4](S35D4_INDICES_ORACLE.md). Este documento abre la semana de optimización de Oracle con los **números** del CBO, como contraparte de lo estudiado para PostgreSQL en [S36D1](S36D1_QUERY_PLANNER.md) y [S36D4](S36D4_CARDINALIDAD.md): la **unidad de coste** y las **estadísticas del sistema**; las **fórmulas** de coste de un recorrido completo y de un acceso por índice; los **histogramas** (frecuencia, *top-frequency*, híbrido, de altura equilibrada) y cómo se usan, incluida la **densidad** de los valores no populares; las **selectividades por defecto**; la **cardinalidad de las uniones**; la estimación con **varias columnas** (grupos de columnas, comprobación de índices compuestos); el papel de las **estadísticas dinámicas**, la **retroalimentación** y las **directivas**; los parámetros heredados que distorsionan el coste; y un método para **reproducir** el cálculo del CBO. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El CBO convierte estadísticas en **cardinalidades** y cardinalidades en **costes**. Casi todos los planes malos de Oracle se explican por una cardinalidad mal estimada o, más raramente, por un modelo de costes que no refleja el hardware.

Conocer las fórmulas tiene tres utilidades prácticas:

- explicar por qué el CBO prefiere un recorrido completo a un índice que "obviamente" es mejor (o al revés);
- reconocer en `E-Rows` la huella de una selectividad por defecto o de un histograma mal construido;
- elegir la corrección adecuada: estadísticas, histogramas, grupos de columnas, estadísticas dinámicas o reescritura.

Las fórmulas que siguen son las del modelo clásico y bien documentado. Las versiones modernas añaden ajustes, pero la estructura se mantiene.

---

## 2. Fundamentos y conceptos

### 2.1. Unidad de coste y estadísticas del sistema

| Concepto | Detalle |
| --- | --- |
| **Unidad de coste** | El tiempo de una **lectura de un solo bloque**: coste 100 ≈ el tiempo de 100 lecturas monobloque |
| Modelo | Coste = E/S (monobloque y multibloque, expresadas en unidades de monobloque) + CPU (convertida a unidades de monobloque) |
| **Estadísticas del sistema** (`SYS.AUX_STATS$`) | `IOSEEKTIM` (10 ms), `IOTFRSPEED` (4 096 bytes/ms), `CPUSPEEDNW`; con estadísticas de carga: `SREADTIM`, `MREADTIM`, `MBRC`, `CPUSPEED` |
| Por defecto (*noworkload*) | `sreadtim = ioseektim + block_size / iotfrspeed` = 10 + 8 192 / 4 096 = **12 ms**; `mreadtim = ioseektim + MBRC × block_size / iotfrspeed` = 10 + 8 × 8 192 / 4 096 = **26 ms** (con MBRC de cálculo 8) |
| `DB_FILE_MULTIBLOCK_READ_COUNT` | Sin fijar: Oracle usa el máximo para la E/S real y un valor de 8 para el **cálculo** del coste; fijarlo cambia los costes de todos los recorridos completos |
| Recomendación actual | Estadísticas *noworkload* por defecto; recopilar estadísticas de carga solo con motivo; modo `EXADATA` en Exadata |

### 2.2. Coste de un recorrido completo

```text
Coste E/S ≈ (bloques bajo la HWM / MBRC) × (mreadtim / sreadtim)  (+1 por la cabecera del segmento)
Con valores por defecto: bloques / 8 × 26 / 12 ≈ bloques / 3,7
Coste CPU: filas × coste de evaluar predicados, convertido a unidades de E/S
Ejemplo: tabla de 100 000 bloques → coste de E/S ≈ 27 000
```

| Consecuencia | Detalle |
| --- | --- |
| Depende de la **HWM** | Una tabla vaciada con `DELETE` cuesta lo mismo que llena ([S34D1](S34D1_SEGMENTOS.md)) |
| Independiente de la selectividad | Se leen todos los bloques sea cual sea el filtro |
| Paralelismo | El coste se divide (aproximadamente) por el grado |

### 2.3. Coste de un acceso por índice

```text
Coste ≈ BLEVEL
      + ceil(LEAF_BLOCKS × selectividad_del_índice)
      + ceil(CLUSTERING_FACTOR × selectividad_de_la_tabla)
(+ CPU)
selectividad_del_índice: la de los predicados de acceso al índice
selectividad_de_la_tabla: la de los predicados resueltos en el índice (acceso + filtro en el índice)
```

| Ejemplo | Valor |
| --- | --- |
| `BLEVEL` 2, `LEAF_BLOCKS` 25 000, `CLUSTERING_FACTOR` 4 000 000, selectividad 0,001 | 2 + 25 + 4 000 = **4 027** |
| Misma consulta con `CLUSTERING_FACTOR` 120 000 (tabla bien ordenada) | 2 + 25 + 120 = **147** |
| Recorrido completo de una tabla de 100 000 bloques | ≈ 27 000 |
| Lectura | Con mal *clustering factor*, el índice sigue siendo más barato aquí, pero con selectividad 0,01 costaría 40 252 > 27 000 → recorrido completo |

El tercer término domina casi siempre: por eso el ***clustering factor*** decide entre índice y recorrido completo ([S35D4](S35D4_INDICES_ORACLE.md), sección 2.4).

### 2.4. Histogramas y selectividad

| Tipo (12c+) | Cuándo se crea | Cómo estima |
| --- | --- | --- |
| **Frecuencia** | `NUM_DISTINCT` ≤ número de cubetas (254 por defecto, hasta 2 048) | Frecuencia exacta de cada valor |
| ***Top-frequency*** | Los n valores más frecuentes cubren casi todas las filas (≥ (1 − 1/n)) | Frecuencia exacta de los populares; los raros, con densidad baja |
| **Híbrido** | Muchos valores distintos con sesgo; con `AUTO_SAMPLE_SIZE` | Cubetas con punto final y **número de repeticiones del punto final**: los valores populares se estiman con su frecuencia |
| De altura equilibrada | Heredado (o con muestreo no automático) | Valores populares (punto final de varias cubetas) frente al resto |
| Sin histograma | — | Uniformidad: `1 / NUM_DISTINCT` |

| Concepto | Detalle |
| --- | --- |
| Valor **popular** | Su frecuencia está registrada en el histograma (o abarca varias cubetas) |
| **Densidad** de los no populares | Selectividad usada para valores no populares: con histogramas modernos, derivada de las filas y distintos **no populares** ("*NewDensity*") |
| Valor ausente en un histograma de frecuencia | La mitad de la frecuencia del valor menos frecuente |
| Valores fuera de `[LOW_VALUE, HIGH_VALUE]` | Decrecimiento **lineal** con la distancia ([S13D2](S13D2_ESTADISTICAS.md)) |
| Creación | `METHOD_OPT => 'FOR ALL COLUMNS SIZE AUTO'`: solo en columnas **usadas** en predicados (`SYS.COL_USAGE$`) y con sesgo |

### 2.5. Selectividades por defecto

| Situación | Selectividad |
| --- | --- |
| `función(col) = valor` sin estadísticas de la expresión | **1 %** |
| Rango sobre una expresión o con variable de enlace no espiada (`col > :b`) | **5 %** |
| `col BETWEEN :b1 AND :b2` sin valores | 0,25 % (5 % × 5 %) |
| `col LIKE :b` | 5 % |
| Tabla sin estadísticas y sin estadísticas dinámicas | Tamaño según bloques y filas supuestas |

Como en PostgreSQL ([S36D4](S36D4_CARDINALIDAD.md)), una `E-Rows` igual al 1 % o al 5 % exacto de la tabla delata que el CBO no sabía.

---

## 3. Arquitectura y componentes

### 3.1. Cardinalidad de las uniones

```text
Card(A ⋈ B) = Card(A) × Card(B) × sel_unión
sel_unión ≈ (1 / máx(NDV(A.x), NDV(B.y))) × (1 − nulos_A) × (1 − nulos_B)
```

| Matiz | Detalle |
| --- | --- |
| Filtros previos | Card(A) y Card(B) ya incluyen los filtros de cada tabla; se supone que no cambian la distribución de la clave |
| Histogramas en ambas columnas de unión | El CBO puede usar los histogramas de frecuencia para calcular la coincidencia de valores (más preciso) |
| Claves únicas | Si un lado es único, cardinalidad ≤ filas del otro lado |
| Rangos en uniones | Selectividades por defecto |

### 3.2. Varias columnas

| Mecanismo | Uso |
| --- | --- |
| Independencia | Por defecto, selectividades multiplicadas |
| **Grupos de columnas** (`DBMS_STATS.CREATE_EXTENDED_STATS(..., '(col1, col2)')`) | `NUM_DISTINCT` de la combinación (con histograma si procede): corrige igualdades combinadas |
| **Comprobación con índices compuestos** | Si existe un índice sobre exactamente esas columnas, su `DISTINCT_KEYS` limita la estimación de igualdad en todas ellas |
| Expresiones | Estadísticas sobre expresiones (`'(UPPER(email))'`) o columnas virtuales |
| Semillas desde el uso | `DBMS_STATS.SEED_COL_USAGE` y `REPORT_COL_USAGE` para descubrir grupos ([S13D2](S13D2_ESTADISTICAS.md), ejemplo 6.8) |
| Limitaciones | Los grupos de columnas no sirven para rangos sobre una de las columnas ni para combinaciones de valores fuera del histograma |

### 3.3. Estadísticas dinámicas, retroalimentación y directivas

| Mecanismo | Funcionamiento | Control |
| --- | --- | --- |
| **Estadísticas dinámicas** (muestreo dinámico) | Consultas recursivas de muestreo durante el análisis para estimar predicados complejos o tablas sin estadísticas | `OPTIMIZER_DYNAMIC_SAMPLING` (2 por defecto: solo tablas sin estadísticas; **11**: automático); indicación `DYNAMIC_SAMPLING` |
| **Retroalimentación de estadísticas** | Si en la primera ejecución las cardinalidades reales difieren mucho de las estimadas, el cursor se marca como reoptimizable y la siguiente ejecución usa las reales | `V$SQL.IS_REOPTIMIZABLE`; nota *statistics feedback used* |
| **Directivas de plan SQL** | Registro persistente de "aquí la estimación falla": provoca estadísticas dinámicas o la creación de grupos de columnas | `DBA_SQL_PLAN_DIRECTIVES`; activas con `OPTIMIZER_ADAPTIVE_STATISTICS` (FALSE por defecto desde 12.2) |
| Planes adaptativos | Decisión del método de unión en ejecución | `OPTIMIZER_ADAPTIVE_PLANS` (TRUE) ([S32D3](S32D3_CBO.md)) |

### 3.4. Parámetros heredados que distorsionan el coste

| Parámetro | Efecto | Recomendación |
| --- | --- | --- |
| `OPTIMIZER_INDEX_COST_ADJ` (100) | Multiplica el coste de los accesos por índice por x/100 | Dejar en 100; valores bajos favorecen índices de forma indiscriminada |
| `OPTIMIZER_INDEX_CACHING` (0) | Supone que un porcentaje de los bloques de índice están en caché en bucles anidados | Dejar en 0 |
| `DB_FILE_MULTIBLOCK_READ_COUNT` fijado | Cambia el coste de los recorridos completos | Sin fijar |
| Estadísticas del sistema de carga antiguas | Costes de E/S irreales | Borrar (`DELETE_SYSTEM_STATS`) y usar *noworkload* salvo motivo |
| `OPTIMIZER_FEATURES_ENABLE` de versiones antiguas | Desactiva mejoras del CBO | Solo transitoriamente tras actualizaciones |
| `OPTIMIZER_MODE = FIRST_ROWS` (sin n) | Heurísticas antiguas | `ALL_ROWS` o `FIRST_ROWS_n` |

---

## 4. Funcionamiento interno

### 4.1. Reproducir el cálculo de una cardinalidad

```text
Consulta: WHERE estado = 'PENDIENTE' AND region = 'NORTE'   (tabla PEDIDOS, 12 000 000 filas)
DBA_TAB_COL_STATISTICS:
  ESTADO: histograma de frecuencia; 'PENDIENTE' = 0,2 % → 24 000
  REGION: sin histograma, NUM_DISTINCT 5 → 1/5 = 20 %
E-Rows = 12 000 000 × 0,002 × 0,2 = 4 800
A-Rows real = 21 000 (los pendientes se concentran en el norte)
Corrección: grupo de columnas (ESTADO, REGION) con histograma → E-Rows ≈ 21 000
```

### 4.2. Índice frente a recorrido completo según el *clustering factor*

```text
Tabla PEDIDOS: 100 000 bloques bajo la HWM; índice por CLIENTE_ID: BLEVEL 2, LEAF_BLOCKS 25 000
Consulta: WHERE cliente_id BETWEEN :a AND :b → selectividad estimada 0,5 %
  Coste FTS ≈ 27 000
  CF = 9 000 000 (inserciones de ASSM dispersas): 2 + 125 + 45 000 = 45 127 → FTS
  CF tras TABLE_CACHED_BLOCKS = 16: 400 000 → 2 + 125 + 2 000 = 2 127 → índice
La preferencia TABLE_CACHED_BLOCKS cambia la decisión sin tocar los datos (S35D4, ejemplo 6.2)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Método para un error de cardinalidad en Oracle

| Paso | Acción |
| --- | --- |
| 1 | `DISPLAY_CURSOR` con `ALLSTATS LAST`: comparar `E-Rows × Starts` con `A-Rows` ([S37D3](S37D3_DBMS_XPLAN.md)) |
| 2 | Localizar la operación **más profunda** con error grande |
| 3 | Leer sus predicados (`access`/`filter`) y la sección `Note` (estadísticas dinámicas, retroalimentación, directivas) |
| 4 | Revisar estadísticas: `NUM_DISTINCT`, `DENSITY`, histograma (`USER_TAB_HISTOGRAMS`), `LOW_VALUE`/`HIGH_VALUE`, `LAST_ANALYZED` |
| 5 | Reproducir el cálculo (secciones 2.4–3.2) o leer la traza **10053** |
| 6 | Corregir: estadísticas frescas, histograma, grupo de columnas, estadísticas de expresión, `TABLE_CACHED_BLOCKS`, estadísticas dinámicas para la sentencia, reescritura |
| 7 | Si no es posible corregir la causa: perfil SQL ([S37D5](S37D5_SQL_PROFILES.md)) o línea base ([S32D5](S32D5_EXECUTION_PLANS.md)) |

### 5.2. CBO de Oracle frente al planificador de PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Unidad de coste | Lectura monobloque (tiempo) | Página secuencial (`seq_page_cost = 1`) |
| Modelo de E/S | Estadísticas del sistema (tiempos medidos o supuestos) | Parámetros de coste configurados |
| Coste de índice | `BLEVEL` + hojas + *clustering factor* | Páginas de índice + páginas de *heap* según correlación |
| Histogramas | Frecuencia, *top-frequency*, híbrido | MCV + equiprofundidad |
| Por defecto | 1 % / 5 % | 0,5 % / 33 % |
| Varias columnas | Grupos de columnas, índices compuestos | Estadísticas extendidas |
| Corrección en ejecución | Retroalimentación, planes adaptativos, directivas | No |

---

## 6. Ejemplos ilustrativos

### 6.1. Estadísticas del sistema

```sql
SELECT pname, pval1 FROM sys.aux_stats$ WHERE sname = 'SYSSTATS_MAIN';
-- IOSEEKTIM 10, IOTFRSPEED 4096, CPUSPEEDNW ..., SREADTIM/MREADTIM/MBRC nulos = noworkload
```

### 6.2. Coste de los caminos de una tabla

```sql
EXPLAIN PLAN FOR SELECT /*+ FULL(p) */ * FROM ventas.pedidos p WHERE cliente_id BETWEEN 1000 AND 1100;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(format => 'BASIC +COST +ROWS'));
EXPLAIN PLAN FOR SELECT /*+ INDEX(p pedidos_cliente_ix) */ * FROM ventas.pedidos p WHERE cliente_id BETWEEN 1000 AND 1100;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(format => 'BASIC +COST +ROWS'));
```

### 6.3. Datos para reproducir el coste del índice

```sql
SELECT i.blevel, i.leaf_blocks, i.clustering_factor, t.blocks, t.num_rows
FROM   dba_indexes i JOIN dba_tables t ON t.owner = i.table_owner AND t.table_name = i.table_name
WHERE  i.owner = 'VENTAS' AND i.index_name = 'PEDIDOS_CLIENTE_IX';
```

### 6.4. Histograma de una columna

```sql
SELECT column_name, num_distinct, density, num_buckets, histogram, sample_size, last_analyzed
FROM   dba_tab_col_statistics WHERE owner = 'VENTAS' AND table_name = 'PEDIDOS' AND column_name = 'ESTADO';
SELECT endpoint_number, endpoint_actual_value, endpoint_repeat_count
FROM   dba_tab_histograms WHERE owner = 'VENTAS' AND table_name = 'PEDIDOS' AND column_name = 'ESTADO'
ORDER  BY endpoint_number;
```

### 6.5. Grupo de columnas

```sql
SELECT DBMS_STATS.CREATE_EXTENDED_STATS('VENTAS', 'PEDIDOS', '(ESTADO, REGION)') FROM dual;
EXEC DBMS_STATS.GATHER_TABLE_STATS('VENTAS', 'PEDIDOS', method_opt => 'FOR COLUMNS (ESTADO, REGION) SIZE AUTO');
SELECT extension_name, extension FROM dba_stat_extensions WHERE owner = 'VENTAS' AND table_name = 'PEDIDOS';
```

### 6.6. Directivas y cursores reoptimizables

```sql
SELECT d.directive_id, d.type, d.state, d.reason, o.owner, o.object_name, o.subobject_name
FROM   dba_sql_plan_directives d JOIN dba_sql_plan_dir_objects o ON o.directive_id = d.directive_id
WHERE  o.owner = 'VENTAS';
SELECT sql_id, child_number, is_reoptimizable, is_resolved_adaptive_plan FROM v$sql WHERE sql_id = '8w3k2t9q1xvzn';
```

### 6.7. Estadísticas dinámicas para una sentencia

```sql
SELECT /*+ DYNAMIC_SAMPLING(4) */ * FROM ventas.pedidos WHERE UPPER(referencia) LIKE 'ABC%';
```

---

## 7. Enfoque profesional DBA

- **Conocer la unidad de coste** y las estadísticas del sistema, y mantenerlas en valores razonables.
- **Saber calcular** el coste de un recorrido completo y de un acceso por índice, y el papel decisivo del *clustering factor*.
- **Interpretar los histogramas** modernos y la densidad de los valores no populares.
- **Reconocer selectividades por defecto** en `E-Rows`.
- **Corregir estimaciones** con grupos de columnas, estadísticas de expresiones y estadísticas dinámicas.
- **Eliminar parámetros heredados** que distorsionan el coste.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `OPTIMIZER_INDEX_COST_ADJ` bajo | Índices elegidos indiscriminadamente | 100 |
| Estadísticas del sistema de carga antiguas | Costes irreales | *Noworkload* |
| Histogramas en columnas sin sesgo o no usadas | Inestabilidad con *bind peeking* | `SIZE AUTO` |
| Estadísticas dinámicas de nivel 11 en OLTP intenso | Sobrecarga de análisis | Evaluar; nivel por sentencia |
| `OPTIMIZER_ADAPTIVE_STATISTICS = TRUE` sin análisis | Directivas y muestreos inesperados | Valor por defecto (FALSE) salvo motivo |
| Fórmulas como verdad absoluta | Ajustes internos de cada versión | Verificar con la traza 10053 |

---

## 9. Resumen conceptual

- La **unidad de coste** es una lectura monobloque. Las **estadísticas del sistema** (por defecto 12 ms monobloque y 26 ms multibloque) convierten E/S y CPU a esa unidad.
- Un **recorrido completo** cuesta aproximadamente bloques / 3,7 con los valores por defecto, y depende de la HWM.
- Un **acceso por índice** cuesta `BLEVEL` + hojas × selectividad + ***clustering factor*** × selectividad. El último término suele decidir.
- Los **histogramas** (frecuencia, *top-frequency*, híbrido) estiman los valores populares con exactitud y los demás con la **densidad**. Sin información se usan el **1 %** y el **5 %**.
- Las **uniones** se estiman con `1 / máx(NDV)`. La correlación entre columnas se corrige con **grupos de columnas** o índices compuestos.
- Las **estadísticas dinámicas**, la **retroalimentación** y las **directivas** corrigen estimaciones. Los parámetros heredados (`OPTIMIZER_INDEX_COST_ADJ`...) las distorsionan.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Query Optimizer Concepts; Optimizer Statistics Concepts; Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — SQL Tuning Guide: Gathering Optimizer Statistics (System Statistics); Managing Extended Statistics](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — SQL Tuning Guide: Supplemental Dynamic Statistics; Adaptive Query Optimization; SQL Plan Directives](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_STATS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_STATS.html)
- [Oracle Database 19c — Reference: `OPTIMIZER_DYNAMIC_SAMPLING`, `OPTIMIZER_INDEX_COST_ADJ`, `DB_FILE_MULTIBLOCK_READ_COUNT`, `DBA_TAB_HISTOGRAMS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- Jonathan Lewis, *Cost-Based Oracle Fundamentals* (Apress, 2006): referencia clásica de las fórmulas del modelo de costes (anterior a los histogramas híbridos)

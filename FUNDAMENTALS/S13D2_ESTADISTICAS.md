# Estadísticas del optimizador

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudian las **estadísticas del optimizador**, la información sobre los datos con la que el optimizador basado en costes ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 2.4) estima cuántas filas producirá cada operación. Se cubren: **qué se guarda** en cada motor (en PostgreSQL, `pg_class` y `pg_statistic`/`pg_stats`: fracción de nulos, número de valores distintos, valores más comunes, histogramas, correlación, y las **estadísticas extendidas** de `CREATE STATISTICS`; en Oracle, estadísticas de tabla, columna e índice, los **tipos de histograma**, el *clustering factor* y los **grupos de columnas**); **cómo las usa** el optimizador para estimar la selectividad y sus supuestos (independencia de columnas, uniformidad, valores por defecto); **cómo se recopilan** (`ANALYZE` y autovacuum; `DBMS_STATS` y la tarea automática de mantenimiento; muestreo, objetivos de estadísticas, preferencias); y su **gestión en producción**: estadísticas obsoletas, valores fuera de rango, columnas correlacionadas, datos sesgados, tablas particionadas (estadísticas incrementales), tablas temporales y volátiles, cargas masivas, bloqueo, estadísticas pendientes, historial y restauración, exportación entre entornos, estadísticas del diccionario y del sistema, muestreo dinámico y mecanismos adaptativos. La lectura de los planes de ejecución, donde se comparan las estimaciones con la realidad, se estudia en [S13D3](S13D3_PLANES_EJECUCION.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

El optimizador elige un plan comparando costes, y los costes dependen sobre todo de una cifra: **cuántas filas** saldrán de cada paso (la **cardinalidad**). Para estimarla, el optimizador no puede leer los datos (eso costaría más que ejecutar la consulta); consulta un **resumen** precalculado de los datos: las **estadísticas**.

```text
 Datos de la tabla ──(muestreo y cálculo: ANALYZE / DBMS_STATS)──► Estadísticas (catálogo / diccionario)
                                                                        │
 Consulta ──► Optimizador: selectividad de cada predicado × filas de la tabla = cardinalidad estimada
                           ──► coste de cada alternativa ──► plan elegido
```

Cuando las estadísticas representan bien los datos, el optimizador suele acertar. Cuando no:

- Una tabla cargada con 10 millones de filas cuyas estadísticas aún dicen "0 filas" se recorre con bucles anidados que tardan horas.
- Una consulta por "pedidos de hoy" estima 1 fila porque la fecha de hoy es posterior al máximo registrado en las estadísticas, y elige un plan desastroso para los 50 000 pedidos reales.
- Una consulta con `ciudad = 'Bogotá' AND pais = 'CO'` estima 100 veces menos filas de las reales porque el optimizador supone que ambas condiciones son independientes.
- Un cliente con millones de pedidos y otro con tres comparten el mismo plan porque no hay histograma.

Una gran parte de los problemas de rendimiento "inexplicables" son, en realidad, problemas de **estadísticas**. Gestionarlas es una responsabilidad central del DBA.

---

## 2. Fundamentos y conceptos

### 2.1. Selectividad y cardinalidad

| Concepto | Definición |
| --- | --- |
| **Selectividad** | Fracción de las filas que cumplen un predicado (entre 0 y 1) |
| **Cardinalidad** | Número estimado de filas: `filas de la entrada × selectividad` |
| Cardinalidad de una unión | Depende de las cardinalidades de las entradas y de la selectividad de la condición de unión (estimada con el número de valores distintos de las columnas unidas) |

Los errores de estimación se **propagan y multiplican**: una cardinalidad 100 veces menor en el primer paso de un plan con cinco uniones puede convertirse en errores de varios órdenes de magnitud en los pasos finales, y llevar a elegir bucles anidados donde convenía *hash join*, o un orden de unión absurdo.

### 2.2. Qué describen las estadísticas

| Nivel | Información | Para estimar |
| --- | --- | --- |
| **Tabla** | Número de filas, número de páginas o bloques, longitud media de fila | Coste de recorrerla; cardinalidad base |
| **Columna** | Número de valores distintos, fracción de nulos, valores mínimo y máximo, valores más frecuentes, histograma, anchura media | Selectividad de los predicados sobre la columna |
| **Índice** | Altura, número de hojas, número de claves distintas, **correlación con el orden de la tabla** (*clustering factor*) | Coste de usar el índice |
| **Grupos de columnas / expresiones** | Valores distintos combinados, dependencias funcionales, valores frecuentes combinados | Predicados sobre columnas correlacionadas o sobre expresiones |
| **Sistema** (Oracle) | Velocidad de la CPU y de la E/S | Traducción de operaciones a coste |

### 2.3. Distribuciones: valores frecuentes e histogramas

Con solo el número de valores distintos, el optimizador supone una **distribución uniforme**: en una columna `estado` con 5 valores distintos, cada valor tendría el 20 % de las filas. Si en realidad `CERRADO` tiene el 97 % y `PENDIENTE` el 0,1 %, las estimaciones serán muy erróneas.

Para representar distribuciones **sesgadas**, los motores guardan:

| Estructura | PostgreSQL | Oracle |
| --- | --- | --- |
| Lista de **valores más comunes** con su frecuencia | `most_common_vals` y `most_common_freqs` (hasta `statistics_target` valores) | Histograma de **frecuencia** (todos los valores, si caben en el número de cubetas) o de **frecuencia superior** (*top-frequency*, 12c+: los N más frecuentes cuando representan casi todas las filas) |
| Distribución del **resto** de valores | `histogram_bounds`: límites de cubetas de **igual altura** sobre los valores que no están en la lista anterior | Histograma **híbrido** (12c+, combina altura y frecuencia de los valores extremos de cada cubeta); el antiguo histograma *height-balanced* queda para compatibilidad |
| Número de cubetas | `default_statistics_target` (100 por defecto; hasta 10 000 por columna) | Hasta 2 048 (por defecto 254) con `METHOD_OPT ... SIZE n` |

### 2.4. Supuestos del optimizador

| Supuesto | Consecuencia cuando no se cumple |
| --- | --- |
| **Independencia** de las columnas: la selectividad de `A AND B` es `sel(A) × sel(B)` | Columnas correlacionadas (ciudad y país, modelo y marca, código postal y ciudad) producen **subestimaciones** enormes |
| **Uniformidad** dentro de cada cubeta o entre valores no frecuentes | Errores con datos sesgados sin histograma |
| **Contención** en las uniones: los valores de la columna con menos valores distintos están contenidos en la otra | Errores en uniones entre conjuntos con poco solapamiento |
| **Valores por defecto** cuando no hay información (predicados sobre expresiones, funciones, variables sin valor conocido) | Selectividades fijas arbitrarias (por ejemplo, en PostgreSQL 0,5 % para igualdades sobre expresiones sin estadísticas y un tercio para desigualdades) |
| Las estadísticas **representan el estado actual** de los datos | Estadísticas obsoletas tras cargas, borrados o crecimiento |

Las **estadísticas extendidas** (sección 3.3) y los **histogramas** existen precisamente para corregir los dos primeros supuestos.

### 2.5. Muestreo

Recopilar estadísticas leyendo **todas** las filas de tablas de cientos de millones de filas sería muy costoso. Ambos motores **muestrean**:

| Motor | Muestreo |
| --- | --- |
| **PostgreSQL** | `ANALYZE` lee una muestra aleatoria de **300 × `statistics_target`** filas (30 000 con el objetivo por defecto), independientemente del tamaño de la tabla |
| **Oracle** | Con **`AUTO_SAMPLE_SIZE`** (por defecto y recomendado desde 11g), recorre la tabla completa con un algoritmo de una sola pasada que calcula el **número de valores distintos** de forma aproximada pero muy precisa (*approximate NDV*), y muestrea solo para construir los histogramas |

El muestreo tiene un punto débil conocido: el **número de valores distintos** de columnas grandes con distribuciones irregulares puede subestimarse mucho con una muestra pequeña (PostgreSQL); para esos casos se aumenta el objetivo de la columna o se fija el valor manualmente (sección 3.2).

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: dónde están las estadísticas

| Ubicación | Contenido |
| --- | --- |
| `pg_class.reltuples`, `relpages` | Filas y páginas estimadas de la tabla o índice; `relallvisible` (páginas visibles para todos, para estimar exploraciones solo de índice) |
| `pg_statistic` (legible a través de la vista **`pg_stats`**) | Una fila por columna: `null_frac`, `avg_width`, **`n_distinct`** (positivo = número; negativo = fracción de filas, por ejemplo −1 = todos distintos), **`most_common_vals`/`most_common_freqs`**, **`histogram_bounds`**, **`correlation`** (orden físico frente a orden de la columna, de −1 a 1), `most_common_elems` (arreglos y `tsvector`), estadísticas de rangos |
| `pg_statistic_ext` / `pg_statistic_ext_data` (vista **`pg_stats_ext`**, `pg_stats_ext_exprs`) | Estadísticas extendidas |
| Índices de expresión | `ANALYZE` recopila estadísticas de las **expresiones indexadas** (aparecen en `pg_stats` con el nombre del índice) |

Un detalle importante: el optimizador **no confía ciegamente** en `reltuples`. Calcula la densidad (`reltuples / relpages`) y la multiplica por el número **actual** de páginas de la tabla (que obtiene del tamaño del archivo). Así, si la tabla crece al doble tras el último `ANALYZE`, la estimación de filas también se duplica aproximadamente. Las distribuciones de las columnas, en cambio, sí siguen siendo las del último `ANALYZE`.

Otra particularidad: cuando un valor de una comparación cae **más allá** del último límite del histograma y existe un índice sobre la columna, PostgreSQL consulta el **valor real mínimo o máximo en el índice** para no estimar cero filas con valores recientes (como fechas de hoy). Esto mitiga el problema de los valores fuera de rango.

### 3.2. PostgreSQL: recopilación

| Mecanismo | Funcionamiento |
| --- | --- |
| **`ANALYZE [tabla [(columnas)]]`** | Recopila estadísticas (con un bloqueo `SHARE UPDATE EXCLUSIVE`, compatible con lecturas y escrituras); `VACUUM ANALYZE` hace ambas cosas |
| **Autovacuum (*autoanalyze*)** | Lanza `ANALYZE` cuando las filas modificadas desde el último análisis (`n_mod_since_analyze`) superan `autovacuum_analyze_threshold` (50) + `autovacuum_analyze_scale_factor` (0,1) × filas de la tabla; ajustable por tabla |
| `default_statistics_target` | Número de valores frecuentes y de cubetas del histograma (100); ajustable por columna con `ALTER TABLE ... ALTER COLUMN ... SET STATISTICS n` |
| `ALTER TABLE ... ALTER COLUMN ... SET (n_distinct = x)` | Fija manualmente el número (o fracción negativa) de valores distintos cuando el muestreo lo estima mal; `n_distinct_inherited` para la jerarquía |
| `vacuumdb --analyze-in-stages` | Tras restaurar o actualizar, recopila primero estadísticas mínimas (objetivo 1, luego 10) y después completas, para que el sistema pueda funcionar cuanto antes |
| Funciones de restauración (18+) | `pg_restore_relation_stats()`, `pg_restore_attribute_stats()` y `pg_clear_*`: permiten **importar o fijar** estadísticas; `pg_upgrade` y `pg_dump` en la versión 18 pueden **conservar** las estadísticas del optimizador |

Casos que autovacuum **no** cubre:

| Caso | Motivo | Acción |
| --- | --- | --- |
| **Tablas particionadas** (la tabla padre) | Autovacuum analiza cada partición, pero **no** la tabla particionada, cuyas estadísticas (de toda la jerarquía) usa el optimizador en algunas consultas | `ANALYZE` periódico de la tabla padre |
| **Tablas temporales** | Autovacuum no puede acceder a ellas | `ANALYZE` explícito tras cargarlas |
| Tablas cargadas y consultadas **en el mismo proceso** | Autovacuum no ha tenido tiempo de actuar | `ANALYZE` explícito tras la carga |
| Tablas enormes con cambios de pocas filas relevantes (fechas recientes) | El 10 % de modificaciones tarda mucho en alcanzarse | Bajar `autovacuum_analyze_scale_factor` por tabla o `ANALYZE` programado |

### 3.3. PostgreSQL: estadísticas extendidas

`CREATE STATISTICS` define estadísticas sobre **combinaciones de columnas** (o expresiones, desde 14):

| Tipo | Corrige |
| --- | --- |
| **`ndistinct`** | Número de combinaciones distintas: mejora las estimaciones de `GROUP BY a, b` |
| **`dependencies`** | Dependencias funcionales (`codigo_postal` determina `ciudad`): mejora `WHERE a = x AND b = y` |
| **`mcv`** (12+) | Lista de combinaciones más frecuentes con sus frecuencias: mejora predicados combinados con datos sesgados, incluidas desigualdades y `OR` |
| Sobre expresiones (14+) | Estadísticas de expresiones sin necesidad de crear un índice de expresión |

Se recopilan con `ANALYZE` y se consultan en `pg_stats_ext`. Se crean para los pares (o grupos) de columnas que aparecen juntas en los predicados y están correlacionadas.

### 3.4. Oracle: dónde están las estadísticas

| Vista | Contenido |
| --- | --- |
| `DBA_TAB_STATISTICS` / `DBA_TABLES` | `NUM_ROWS`, `BLOCKS`, `AVG_ROW_LEN`, `LAST_ANALYZED`, **`STALE_STATS`**, `STATTYPE_LOCKED`, `SAMPLE_SIZE` |
| `DBA_TAB_COL_STATISTICS` | `NUM_DISTINCT`, `NUM_NULLS`, `LOW_VALUE`, `HIGH_VALUE` (en formato interno), `DENSITY`, **`HISTOGRAM`** (`NONE`, `FREQUENCY`, `TOP-FREQUENCY`, `HEIGHT BALANCED`, `HYBRID`), `NUM_BUCKETS` |
| `DBA_TAB_HISTOGRAMS` | Puntos finales de cada histograma (`ENDPOINT_VALUE`, `ENDPOINT_NUMBER`, `ENDPOINT_REPEAT_COUNT` en los híbridos) |
| `DBA_IND_STATISTICS` | `BLEVEL`, `LEAF_BLOCKS`, `DISTINCT_KEYS`, **`CLUSTERING_FACTOR`**, `NUM_ROWS` |
| `DBA_STAT_EXTENSIONS` | Estadísticas extendidas (grupos de columnas y expresiones) |
| `DBA_TAB_MODIFICATIONS` | Inserciones, actualizaciones y borrados desde la última recopilación (se vuelca periódicamente; `DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO` fuerza el volcado) |
| `DBA_TAB_STATS_HISTORY` | Historial de recopilaciones |
| `DBA_TAB_PENDING_STATS` | Estadísticas pendientes de publicar |

El **clustering factor** de un índice cuenta cuántas veces cambia el bloque de la tabla al recorrer el índice en orden: cercano al número de bloques de la tabla, el orden de la tabla coincide con el del índice (acceso eficiente a rangos); cercano al número de filas, las filas consecutivas del índice están dispersas (cada fila, un bloque distinto). Es el equivalente de la `correlation` de PostgreSQL y explica por qué el optimizador rechaza a veces un índice aparentemente selectivo.

### 3.5. Oracle: `DBMS_STATS`

| Procedimiento | Uso |
| --- | --- |
| `GATHER_TABLE_STATS`, `GATHER_SCHEMA_STATS`, `GATHER_DATABASE_STATS` | Recopilar (tabla, índices y columnas) |
| `GATHER_INDEX_STATS` | Solo índices (la creación y reconstrucción de índices ya recopila sus estadísticas) |
| **`GATHER_DICTIONARY_STATS`**, **`GATHER_FIXED_OBJECTS_STATS`** | Estadísticas del diccionario (`SYS`) y de las tablas fijas (`X$`, base de las vistas `V$`): necesarias para que las consultas al diccionario y a las vistas dinámicas tengan buenos planes; las fijas se recopilan con carga representativa |
| `GATHER_SYSTEM_STATS` | Estadísticas del sistema (CPU, E/S); en general se recomienda mantener los valores por defecto salvo motivos concretos |
| **`SET_TABLE_PREFS`**, `SET_SCHEMA_PREFS`, `SET_GLOBAL_PREFS` | **Preferencias** que usan todas las recopilaciones (incluida la automática): `STALE_PERCENT`, `METHOD_OPT`, `ESTIMATE_PERCENT`, `INCREMENTAL`, `PUBLISH`, `DEGREE`, `NO_INVALIDATE`... |
| `LOCK_TABLE_STATS` / `UNLOCK_TABLE_STATS` | Impedir que se recopilen (tablas volátiles con estadísticas representativas fijadas) |
| `CREATE_EXTENDED_STATS` | Grupos de columnas y expresiones |
| `SEED_COL_USAGE`, `REPORT_COL_USAGE` | Registrar y mostrar qué columnas y combinaciones usan los predicados de la carga (base para decidir histogramas y grupos de columnas) |
| `RESTORE_TABLE_STATS` | Volver a las estadísticas de un momento anterior (historial de `STATS_HISTORY_RETENTION` días, 31 por defecto) |
| `CREATE_STAT_TABLE`, `EXPORT_*_STATS`, `IMPORT_*_STATS` | Copiar estadísticas entre bases (por ejemplo, de producción a pruebas) |
| `SET_TABLE_STATS`, `SET_COLUMN_STATS` | Fijar estadísticas manualmente |
| `DELETE_TABLE_STATS` | Eliminar (el optimizador usará muestreo dinámico) |

Opciones principales de la recopilación:

| Opción | Valor habitual | Efecto |
| --- | --- | --- |
| `ESTIMATE_PERCENT` | **`DBMS_STATS.AUTO_SAMPLE_SIZE`** | Algoritmo de una pasada con NDV aproximado (preciso y eficiente) |
| `METHOD_OPT` | **`'FOR ALL COLUMNS SIZE AUTO'`** | Histogramas solo en columnas **con sesgo** y **usadas en predicados** (según el registro de uso de columnas) |
| `CASCADE` | `AUTO_CASCADE` | Incluir los índices |
| `NO_INVALIDATE` | `AUTO_INVALIDATE` | Invalidación **escalonada** de los cursores dependientes (no todos a la vez) para evitar tormentas de análisis |
| `DEGREE` | Según el volumen | Recopilación en paralelo |
| `GRANULARITY` | `AUTO` | Niveles de partición a recopilar |

### 3.6. Oracle: recopilación automática y estadísticas obsoletas

| Mecanismo | Funcionamiento |
| --- | --- |
| **Tarea automática de estadísticas** (*auto optimizer stats collection*) | Se ejecuta en las **ventanas de mantenimiento** (por defecto, noches y fines de semana); recopila los objetos **sin estadísticas** o **obsoletos**, priorizando los más necesitados, con las preferencias definidas |
| **Estadísticas obsoletas** | Un objeto se considera obsoleto cuando las modificaciones (según `DBA_TAB_MODIFICATIONS`) superan **`STALE_PERCENT`** (10 % por defecto) de las filas |
| **Estadísticas en línea en cargas masivas** (12c+) | `CREATE TABLE AS SELECT` e `INSERT /*+ APPEND */` en una tabla **vacía** recopilan estadísticas de tabla y columnas durante la carga (sin histogramas) |
| Estadísticas en tiempo real y de alta frecuencia (19c+) | Mantienen estadísticas básicas durante el DML convencional o recopilan con más frecuencia que la ventana de mantenimiento; disponibles solo en determinadas plataformas (sistemas de ingeniería, Autonomous Database), según la documentación de la versión |
| Estadísticas privadas de sesión en **tablas temporales globales** (12c+) | Cada sesión puede tener sus propias estadísticas de una tabla temporal (`GLOBAL_TEMP_TABLE_STATS = SESSION`) |

### 3.7. Oracle: estadísticas de tablas particionadas

Las consultas usan estadísticas de **partición** (cuando la poda deja una sola partición) o **globales** (de toda la tabla). Recalcular las globales leyendo la tabla completa tras cada carga de una partición nueva es muy costoso. Las **estadísticas incrementales** (`INCREMENTAL = TRUE`) guardan una **sinopsis** por partición, y las globales (incluido el número de valores distintos) se derivan de las sinopsis, de modo que solo hay que analizar las particiones que cambiaron.

En PostgreSQL, cada partición tiene sus propias estadísticas (recopiladas por autovacuum) y la tabla particionada tiene estadísticas de la jerarquía completa, que solo se recopilan con un `ANALYZE` explícito de la tabla padre.

### 3.8. Oracle: muestreo dinámico y mecanismos adaptativos

| Mecanismo | Funcionamiento |
| --- | --- |
| **Estadísticas dinámicas** (*dynamic sampling*) | En el análisis de la sentencia, el optimizador lee una muestra pequeña de bloques para estimar la cardinalidad. Con `OPTIMIZER_DYNAMIC_SAMPLING = 2` (por defecto), se usa para tablas **sin estadísticas**; niveles mayores lo amplían (y el nivel 11 deja que el optimizador decida) |
| **Retroalimentación de estadísticas** (*statistics feedback*) | Si la cardinalidad real de una ejecución difiere mucho de la estimada, la siguiente ejecución se reoptimiza con las cifras reales |
| **Planes adaptativos** | El plan puede cambiar el método de unión durante la ejecución según las filas reales |
| **Directivas de plan SQL** | Registran persistentemente que una estimación fue errónea para cierta combinación de predicados, de modo que se usen estadísticas dinámicas o se creen grupos de columnas en futuras recopilaciones |

PostgreSQL no tiene mecanismos adaptativos de este tipo en el núcleo: la estimación depende solo de las estadísticas y de las reglas del optimizador.

---

## 4. Funcionamiento interno

### 4.1. Cómo estima PostgreSQL una igualdad

Para `WHERE estado = 'PENDIENTE'`:

1. Si `'PENDIENTE'` está en `most_common_vals`, la selectividad es su frecuencia en `most_common_freqs`.
2. Si no, se supone que el valor es uno de los **restantes**, y se reparte uniformemente la frecuencia restante:

```text
selectividad = (1 − null_frac − Σ most_common_freqs) / (n_distinct − número de valores comunes)
```

3. Con un valor desconocido en el momento de planificar (parámetro de un plan genérico), se usa una estimación media basada en `n_distinct`.

Para un rango (`fecha >= :d`), se interpola en `histogram_bounds` (fracción de cubetas que quedan por encima del valor), combinada con los valores frecuentes que cumplen la condición.

### 4.2. Cómo estima Oracle una igualdad

| Situación | Estimación |
| --- | --- |
| Sin histograma | `1 / NUM_DISTINCT` (uniformidad), ajustada por los nulos |
| Histograma de frecuencia, valor presente | Frecuencia exacta del valor en el histograma |
| Histograma de frecuencia, valor ausente | Una estimación baja derivada de la frecuencia más pequeña registrada |
| Histograma híbrido o de frecuencia superior | Frecuencia del valor si es un punto final "popular"; si no, densidad de los valores no populares |
| **Valor fuera del rango** `[LOW_VALUE, HIGH_VALUE]` | La selectividad **decrece linealmente** con la distancia al rango: valores mucho más allá del máximo estiman casi cero filas |
| Variable de enlace | Valor observado en el análisis completo (*bind peeking*); con histograma, la compartición adaptativa de cursores puede generar planes distintos para valores con selectividades muy diferentes |

### 4.3. El problema de las claves crecientes

Columnas como fechas de alta, identificadores secuenciales o marcas de tiempo **crecen** continuamente. Las filas de hoy no existían en el último análisis:

```text
 Estadísticas recopiladas el día 1: HIGH_VALUE (máximo de fecha) = día 1
 Consulta el día 6:  WHERE fecha >= día 6
   Oracle: valor fuera del rango → selectividad casi nula → "1 fila"
   Realidad: 250 000 filas (cinco días de pedidos)
```

Efectos típicos: bucles anidados sobre un resultado que se cree pequeño, orden de unión incorrecto, consultas de "los datos recientes" (las más frecuentes en OLTP e informes diarios) degradadas hasta el siguiente análisis.

| Remedio | PostgreSQL | Oracle |
| --- | --- | --- |
| Recopilar con más frecuencia las tablas afectadas | `autovacuum_analyze_scale_factor` bajo por tabla, `ANALYZE` programado | Preferencia `STALE_PERCENT` menor, recopilación tras las cargas |
| Mecanismo del motor | Consulta del mínimo/máximo real en el índice para valores en los extremos | Estadísticas dinámicas, retroalimentación |
| Ajuste manual | — | `SET_COLUMN_STATS` para ampliar `HIGH_VALUE`; copiar estadísticas de la partición anterior a la nueva (`COPY_TABLE_STATS`) |

### 4.4. Columnas correlacionadas

```text
 Tabla CLIENTE: 1 000 000 filas
   ciudad = 'Medellín'   → 5 % de las filas
   pais   = 'CO'         → 60 % de las filas
 Estimación con independencia: 1 000 000 × 0,05 × 0,60 = 30 000 filas
 Realidad (todos los de Medellín son de CO): 50 000 filas
```

En este caso, la subestimación es moderada; con columnas más fuertemente dependientes (código postal y ciudad, modelo y marca, tres o cuatro predicados correlacionados) el error puede ser de varios órdenes de magnitud. Las **estadísticas extendidas** (`CREATE STATISTICS ... (dependencies, mcv)` en PostgreSQL; grupos de columnas con `CREATE_EXTENDED_STATS` en Oracle) permiten al optimizador conocer la relación.

### 4.5. Efecto de recopilar estadísticas sobre los planes en uso

| Motor | Efecto |
| --- | --- |
| PostgreSQL | Las sentencias planificadas después de `ANALYZE` usan las nuevas estadísticas; los planes en caché de sentencias preparadas y de PL/pgSQL se **invalidan** y se replanifican en la siguiente ejecución |
| Oracle | Con `NO_INVALIDATE = AUTO_INVALIDATE`, los cursores dependientes se marcan para invalidación **escalonada** (en una ventana de tiempo, por defecto hasta 5 horas, controlada por un parámetro oculto) para evitar que todas las sesiones vuelvan a analizar a la vez; con `FALSE`, se invalidan inmediatamente |

Por eso un cambio de estadísticas puede cambiar los planes **gradualmente** a lo largo de horas, y una regresión puede aparecer mucho después de la recopilación.

---

## 5. Conceptos técnicos importantes

### 5.1. Estrategia de estadísticas en producción

| Elemento | PostgreSQL | Oracle |
| --- | --- | --- |
| Base | Autovacuum activo y ajustado | Tarea automática activa, con preferencias definidas |
| Tablas grandes de crecimiento continuo | `autovacuum_analyze_scale_factor` por tabla | `STALE_PERCENT` por tabla; recopilación tras las cargas |
| Columnas sesgadas usadas en predicados | Objetivo de estadísticas mayor por columna | `METHOD_OPT ... SIZE AUTO` (o histogramas explícitos) |
| Columnas correlacionadas | `CREATE STATISTICS` | Grupos de columnas (`CREATE_EXTENDED_STATS`, guiados por `REPORT_COL_USAGE` y las directivas de plan) |
| Tablas particionadas | `ANALYZE` periódico de la tabla padre | Estadísticas incrementales |
| Procesos por lotes | `ANALYZE` explícito tras cargar tablas intermedias | `GATHER_TABLE_STATS` tras las cargas (o estadísticas en línea) |
| Tablas volátiles (colas, tablas de trabajo) | `ANALYZE` en el estado representativo y autovacuum ajustado | Estadísticas representativas **bloqueadas**, o sin estadísticas con muestreo dinámico |
| Tras restaurar o actualizar | `vacuumdb --analyze-in-stages` (o conservación de estadísticas en la 18) | Importar estadísticas o recopilar; estadísticas del diccionario y fijas |
| Pruebas antes de publicar | — (no hay estadísticas pendientes) | **Estadísticas pendientes** (`PUBLISH = FALSE`) probadas con `OPTIMIZER_USE_PENDING_STATISTICS` |
| Vuelta atrás | No hay historial integrado (en la 18, exportar y restaurar con las funciones de estadísticas) | `RESTORE_TABLE_STATS` |

### 5.2. Diagnóstico de problemas de estadísticas

| Señal | Posible causa |
| --- | --- |
| En el plan real, **filas estimadas muy distintas de las reales** (factor 10 o más) en el primer paso | Estadísticas obsoletas, ausentes, sin histograma o predicado no estimable |
| Error de estimación que aparece al combinar predicados | Columnas correlacionadas |
| Error solo para valores recientes | Clave creciente / valor fuera de rango |
| Error solo para ciertos valores | Sesgo sin histograma, o un plan compartido para valores distintos (variables de enlace, plan genérico) |
| Error en una unión | Valores distintos mal estimados, poco solapamiento entre las columnas |
| `LAST_ANALYZED` / `last_analyze` muy antiguo o vacío | Tabla nunca analizada o excluida de la recopilación |
| El plan cambió tras la ventana de mantenimiento | Nuevas estadísticas (comparar con el historial; restaurar si es necesario) |

### 5.3. Consideraciones del muestreo y del objetivo

| Situación | Acción |
| --- | --- |
| Columna con muchos valores distintos y distribución irregular cuyo `n_distinct` está muy subestimado (PostgreSQL) | `SET STATISTICS` mayor o `SET (n_distinct = ...)` |
| Columna con más valores frecuentes relevantes de los que caben en la lista | Aumentar el objetivo (PostgreSQL) o el número de cubetas (Oracle) |
| Objetivo global muy alto | `ANALYZE` más lento, catálogo mayor, planificación algo más costosa: preferir ajustes por columna |
| Histogramas en columnas que no se usan en predicados (Oracle con `SIZE` fijo en todas) | Coste y posibles efectos con variables de enlace; usar `SIZE AUTO` |
| Histogramas en columnas únicas | Innecesarios |

### 5.4. Estadísticas fijas y bloqueadas: cuándo

Fijar o bloquear estadísticas está justificado cuando la **recopilación automática produce estadísticas peores** que unas representativas:

- Tablas de trabajo o colas que en el momento de la recopilación nocturna están **vacías**, pero durante el día tienen millones de filas.
- Tablas de partición nueva al inicio del día (sin filas aún), que se llenarán.
- Entornos de prueba que deben reproducir los planes de producción (estadísticas importadas).

El riesgo es olvidarlas: unas estadísticas bloqueadas de hace dos años no representan los datos actuales. Deben documentarse y revisarse.

### 5.5. Estadísticas: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Recopilación automática | Autovacuum por umbral de filas modificadas | Tarea en ventanas de mantenimiento por porcentaje obsoleto |
| Muestreo | Muestra fija de 300 × objetivo filas | Recorrido completo con NDV aproximado (`AUTO_SAMPLE_SIZE`) |
| Histogramas | Valores comunes + cubetas de igual altura en todas las columnas analizadas | Frecuencia, frecuencia superior, híbridos; solo en columnas sesgadas y usadas (`SIZE AUTO`) |
| Estadísticas de varias columnas | `CREATE STATISTICS` (ndistinct, dependencias, MCV) | Grupos de columnas, extensiones de expresiones |
| Historial y restauración | No integrado (funciones de restauración en 18) | Historial de 31 días, `RESTORE_*` |
| Pendientes y bloqueadas | No | Sí |
| Exportar/importar | `pg_dump --statistics` y funciones de restauración (18) | `EXPORT_*`/`IMPORT_*` |
| Adaptativo | No | Estadísticas dinámicas, retroalimentación, planes adaptativos, directivas |
| Particiones | Por partición + `ANALYZE` del padre | Incrementales con sinopsis |

---

## 6. Ejemplos ilustrativos

### 6.1. Estadísticas de una columna en PostgreSQL

```sql
SELECT attname, null_frac, n_distinct, most_common_vals, most_common_freqs,
       array_length(histogram_bounds, 1) AS cubetas, correlation
FROM   pg_stats
WHERE  schemaname = 'ventas' AND tablename = 'pedido' AND attname IN ('estado', 'cliente_id', 'fecha');
```

```text
  attname   | null_frac | n_distinct | most_common_vals             | most_common_freqs        | cubetas | correlation
------------+-----------+------------+------------------------------+--------------------------+---------+------------
 estado     |         0 |          5 | {CERRADO,ENVIADO,PENDIENTE…} | {0.962,0.031,0.004,…}    |         |   0.41
 cliente_id |         0 |     -0.052 | {1,77,4711,…}                | {0.084,0.011,0.009,…}    |     101 |   0.02
 fecha      |         0 |  -0.31     |                              |                          |     101 |   0.998
```

Resultado ilustrativo: `estado` está muy sesgado (96 % cerrados); `cliente_id` tiene un cliente con el 8,4 % de los pedidos; `n_distinct = -0.052` indica que el número de valores distintos es el 5,2 % del número de filas; `fecha` tiene correlación casi perfecta con el orden físico (se inserta en orden), por lo que los rangos de fechas por índice son muy eficientes.

### 6.2. Estado de las estadísticas y del análisis automático (PostgreSQL)

```sql
SELECT relname,
       n_live_tup,
       n_mod_since_analyze,
       round(100.0 * n_mod_since_analyze / NULLIF(n_live_tup, 0), 1) AS pct_modificado,
       last_analyze, last_autoanalyze, autoanalyze_count
FROM   pg_stat_user_tables
ORDER  BY n_mod_since_analyze DESC
LIMIT  10;

-- Ajuste por tabla: analizar tras un 1 % de modificaciones
ALTER TABLE ventas.pedido SET (autovacuum_analyze_scale_factor = 0.01);
```

### 6.3. Objetivo de estadísticas y `n_distinct` por columna (PostgreSQL)

```sql
-- Más valores frecuentes y cubetas para una columna muy sesgada
ALTER TABLE ventas.pedido ALTER COLUMN cliente_id SET STATISTICS 1000;

-- Número de valores distintos subestimado por el muestreo: fijarlo (fracción negativa = proporción de filas)
ALTER TABLE ventas.evento ALTER COLUMN sesion_id SET (n_distinct = -0.25);

ANALYZE ventas.pedido (cliente_id);
ANALYZE ventas.evento (sesion_id);
```

### 6.4. Estadísticas extendidas (PostgreSQL)

```sql
EXPLAIN ANALYZE SELECT * FROM cliente WHERE ciudad = 'Medellín' AND departamento = 'Antioquia';
--  Seq Scan on cliente  (rows=2510 ...) (actual rows=50122 ...)       ← subestimación por independencia

CREATE STATISTICS cliente_ciudad_depto (dependencies, mcv) ON ciudad, departamento FROM cliente;
ANALYZE cliente;

EXPLAIN ANALYZE SELECT * FROM cliente WHERE ciudad = 'Medellín' AND departamento = 'Antioquia';
--  Seq Scan on cliente  (rows=49870 ...) (actual rows=50122 ...)      ← estimación corregida

SELECT statistics_name, attnames, dependencies FROM pg_stats_ext WHERE statistics_name = 'cliente_ciudad_depto';
```

Cifras ilustrativas. Con la estimación corregida, las uniones posteriores con esta tabla se planifican con la cardinalidad correcta.

### 6.5. Tabla particionada y tablas intermedias (PostgreSQL)

```sql
-- Autovacuum analiza las particiones, pero no la tabla particionada
ANALYZE ventas.movimiento;          -- estadísticas de toda la jerarquía (programarlo periódicamente)

-- Proceso por lotes: analizar la tabla intermedia antes de usarla en uniones
CREATE TEMP TABLE tmp_clientes_afectados AS SELECT ... ;
ANALYZE tmp_clientes_afectados;
UPDATE ventas.cliente c SET ... FROM tmp_clientes_afectados t WHERE c.cliente_id = t.cliente_id;
```

### 6.6. Estadísticas obsoletas y su recopilación (Oracle)

```sql
EXEC DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO;

SELECT owner, table_name, num_rows, last_analyzed, stale_stats, stattype_locked
FROM   dba_tab_statistics
WHERE  owner = 'VENTAS' AND object_type = 'TABLE'
AND    (stale_stats = 'YES' OR last_analyzed IS NULL)
ORDER  BY num_rows DESC NULLS FIRST;

SELECT table_name, inserts, updates, deletes, timestamp
FROM   dba_tab_modifications
WHERE  table_owner = 'VENTAS'
ORDER  BY inserts + updates + deletes DESC;
```

```sql
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(
        ownname          => 'VENTAS',
        tabname          => 'PEDIDO',
        estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
        method_opt       => 'FOR ALL COLUMNS SIZE AUTO',
        cascade          => DBMS_STATS.AUTO_CASCADE,
        degree           => 4,
        no_invalidate    => DBMS_STATS.AUTO_INVALIDATE);
END;
/
```

### 6.7. Histogramas en Oracle

```sql
SELECT column_name, num_distinct, num_nulls, histogram, num_buckets, last_analyzed
FROM   dba_tab_col_statistics
WHERE  owner = 'VENTAS' AND table_name = 'PEDIDO'
ORDER  BY column_name;

SELECT endpoint_number, endpoint_actual_value, endpoint_repeat_count
FROM   dba_tab_histograms
WHERE  owner = 'VENTAS' AND table_name = 'PEDIDO' AND column_name = 'ESTADO'
ORDER  BY endpoint_number;
```

```text
COLUMN_NAME  NUM_DISTINCT  HISTOGRAM        NUM_BUCKETS
-----------  ------------  ---------------  -----------
CLIENTE_ID         412000  HYBRID                   254
ESTADO                  5  FREQUENCY                  5
FECHA             3600000  NONE                       1
PEDIDO_ID        48000000  NONE                       1
```

Resultado ilustrativo: `SIZE AUTO` creó histogramas solo para las columnas sesgadas usadas en predicados (`ESTADO`, `CLIENTE_ID`).

### 6.8. Grupos de columnas guiados por el uso (Oracle)

```sql
-- Registrar el uso de columnas durante 30 minutos de carga representativa
EXEC DBMS_STATS.SEED_COL_USAGE(NULL, NULL, 1800);

-- Ver los grupos de columnas usados juntos en predicados
SELECT DBMS_STATS.REPORT_COL_USAGE('VENTAS', 'CLIENTE') FROM dual;

-- Crear el grupo y recopilar
SELECT DBMS_STATS.CREATE_EXTENDED_STATS('VENTAS', 'CLIENTE', '(CIUDAD, DEPARTAMENTO)') FROM dual;
EXEC DBMS_STATS.GATHER_TABLE_STATS('VENTAS', 'CLIENTE', method_opt => 'FOR ALL COLUMNS SIZE AUTO');

SELECT extension_name, extension FROM dba_stat_extensions WHERE owner = 'VENTAS' AND table_name = 'CLIENTE';
```

### 6.9. Preferencias por tabla y estadísticas incrementales (Oracle)

```sql
BEGIN
    -- Tabla de pedidos: considerar obsoletas con un 2 % de cambios
    DBMS_STATS.SET_TABLE_PREFS('VENTAS', 'PEDIDO', 'STALE_PERCENT', '2');
    -- Tabla particionada por mes: estadísticas globales derivadas de sinopsis
    DBMS_STATS.SET_TABLE_PREFS('VENTAS', 'MOVIMIENTO', 'INCREMENTAL', 'TRUE');
END;
/
SELECT DBMS_STATS.GET_PREFS('STALE_PERCENT', 'VENTAS', 'PEDIDO') FROM dual;
```

Las preferencias se aplican también a la recopilación automática, por lo que son preferibles a llamadas manuales con parámetros que la tarea nocturna no conocería.

### 6.10. Probar estadísticas antes de publicarlas y restaurar las anteriores (Oracle)

```sql
-- Recopilar sin publicar
EXEC DBMS_STATS.SET_TABLE_PREFS('VENTAS', 'PEDIDO', 'PUBLISH', 'FALSE');
EXEC DBMS_STATS.GATHER_TABLE_STATS('VENTAS', 'PEDIDO');

-- Probar en una sesión con las estadísticas pendientes
ALTER SESSION SET OPTIMIZER_USE_PENDING_STATISTICS = TRUE;
-- ... ejecutar las consultas críticas y comparar planes y tiempos ...

-- Publicar (o descartar con DELETE_PENDING_STATS)
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('VENTAS', 'PEDIDO');
EXEC DBMS_STATS.SET_TABLE_PREFS('VENTAS', 'PEDIDO', 'PUBLISH', 'TRUE');
```

```sql
-- Si unas estadísticas nuevas provocan regresiones: volver a las de ayer
SELECT table_name, stats_update_time FROM dba_tab_stats_history
WHERE  owner = 'VENTAS' AND table_name = 'PEDIDO' ORDER BY stats_update_time DESC;

EXEC DBMS_STATS.RESTORE_TABLE_STATS('VENTAS', 'PEDIDO', SYSTIMESTAMP - INTERVAL '1' DAY);
```

### 6.11. Tabla volátil con estadísticas bloqueadas (Oracle)

```sql
-- Con la tabla en su estado de trabajo típico (por ejemplo, a media mañana)
EXEC DBMS_STATS.GATHER_TABLE_STATS('APP', 'COLA_TRABAJO');
EXEC DBMS_STATS.LOCK_TABLE_STATS('APP', 'COLA_TRABAJO');
-- La recopilación nocturna (con la tabla vacía) ya no las sobrescribe
```

### 6.12. Valores fuera de rango (Oracle)

```sql
-- Estadísticas recopiladas hace 5 días; consulta de los pedidos de hoy
EXPLAIN PLAN FOR SELECT * FROM ventas.pedido WHERE fecha >= TRUNC(SYSDATE);
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
-- | INDEX RANGE SCAN | PEDIDO_FECHA_IX | Rows: 1 |      ← fuera del HIGH_VALUE registrado

-- Con estadísticas actualizadas, la estimación refleja los ~50 000 pedidos diarios
```

Plan ilustrativo. Recopilar con más frecuencia las tablas con claves crecientes (preferencia `STALE_PERCENT`, recopilación tras las cargas) evita estimaciones de "1 fila" para los datos más consultados.

### 6.13. Estadísticas del diccionario y de objetos fijos (Oracle)

```sql
EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;
EXEC DBMS_STATS.GATHER_FIXED_OBJECTS_STATS;     -- con carga representativa, tras actualizaciones o cambios importantes

SELECT MAX(last_analyzed) FROM dba_tab_statistics WHERE object_type = 'FIXED TABLE';
```

Sin estas estadísticas, las consultas de monitoreo sobre vistas `V$` y `DBA_` (incluidas las de las herramientas de gestión) pueden ser muy lentas.

---

## 7. Enfoque profesional DBA

- **Mantener la recopilación automática** activa y ajustada (autovacuum en PostgreSQL; tarea de mantenimiento en Oracle) y **verificar** que funciona: tablas sin estadísticas, obsoletas o con análisis muy antiguo.
- **Ajustar por tabla y por columna** en lugar de globalmente: umbrales de análisis de tablas grandes y con claves crecientes, objetivos de estadísticas y histogramas en columnas sesgadas, `n_distinct` corregido.
- **Crear estadísticas extendidas** para columnas correlacionadas que aparecen juntas en los predicados, guiándose por los errores de estimación observados en los planes (y por `REPORT_COL_USAGE` y las directivas de plan en Oracle).
- **Cubrir los huecos** de la recopilación automática: tablas particionadas (padre en PostgreSQL; incrementales en Oracle), tablas temporales e intermedias de procesos por lotes, tablas recién cargadas.
- **Gestionar las tablas volátiles** con estadísticas representativas (y bloqueadas en Oracle) o muestreo dinámico.
- **Controlar el riesgo de los cambios de estadísticas**: estadísticas pendientes y restauración en Oracle; en PostgreSQL, vigilancia de planes tras los análisis; invalidación escalonada.
- **Tras restauraciones y actualizaciones**, recopilar o conservar estadísticas (`vacuumdb --analyze-in-stages`, estadísticas del diccionario y fijas en Oracle) antes de abrir el sistema a la carga.
- **Diagnosticar** los problemas de plan empezando por la comparación entre filas estimadas y reales ([S13D3](S13D3_PLANES_EJECUCION.md)) y relacionarlos con las estadísticas.
- **Reproducir entornos**: exportar estadísticas de producción a pruebas para obtener planes comparables.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Tabla cargada y consultada sin analizar | Estimaciones de "0 filas" y planes desastrosos | `ANALYZE`/`GATHER_TABLE_STATS` tras la carga (o estadísticas en línea en Oracle) |
| Tablas grandes con umbral de análisis del 10 % | Estadísticas obsoletas durante días | Umbrales por tabla |
| Claves crecientes (fechas, secuencias) | Estimaciones casi nulas para datos recientes | Recopilación frecuente; mecanismos del motor |
| Columnas correlacionadas | Subestimaciones multiplicativas | Estadísticas extendidas / grupos de columnas |
| Datos sesgados sin histograma o con pocos valores frecuentes | Estimaciones uniformes erróneas | Objetivo mayor / `SIZE AUTO` |
| `n_distinct` subestimado por el muestreo (PostgreSQL) | Errores en uniones y agrupaciones | `SET STATISTICS` mayor o `n_distinct` fijado |
| Tabla particionada sin `ANALYZE` del padre (PostgreSQL) | Estimaciones pobres en consultas sobre la jerarquía | `ANALYZE` periódico de la tabla padre |
| Estadísticas globales recalculadas por completo tras cada carga de partición (Oracle) | Recopilaciones muy largas | Estadísticas incrementales |
| Tablas temporales sin analizar | Estimaciones por defecto | `ANALYZE` explícito; estadísticas de sesión en Oracle |
| Tabla de trabajo vacía en la recopilación nocturna | Estadísticas de "0 filas" durante el día | Estadísticas representativas bloqueadas |
| Estadísticas bloqueadas olvidadas | Estadísticas que ya no representan los datos | Documentarlas y revisarlas |
| Objetivo de estadísticas global muy alto | `ANALYZE` lento, planificación más costosa | Ajuste por columna |
| `METHOD_OPT` con `SIZE` fijo en todas las columnas (Oracle) | Histogramas innecesarios; efectos con variables de enlace | `SIZE AUTO` |
| Recopilaciones manuales con parámetros distintos a la automática | La tarea nocturna "deshace" el ajuste | Preferencias por tabla |
| Restauración o actualización sin estadísticas | Rendimiento muy degradado al abrir | Análisis por etapas; conservación o importación de estadísticas |
| Sin estadísticas del diccionario y de objetos fijos (Oracle) | Consultas lentas al diccionario y a `V$` | Recopilarlas tras cambios importantes |
| Regresión tras la recopilación nocturna | Planes peores en sentencias críticas | Estadísticas pendientes, `RESTORE_TABLE_STATS`, líneas base de planes |

---

## 9. Resumen conceptual

- Las **estadísticas** resumen los datos (filas, páginas, valores distintos, nulos, valores frecuentes, histogramas, correlación con el orden físico) para que el optimizador estime la **selectividad** y la **cardinalidad** de cada paso; los errores de estimación se **propagan** por el plan.
- El optimizador supone **independencia** entre columnas, **uniformidad** sin histogramas y que las estadísticas están **al día**; cuando no se cumple, las estimaciones fallan.
- **PostgreSQL** guarda las estadísticas en `pg_class` y `pg_statistic` (`pg_stats`): `n_distinct`, **valores más comunes**, **histograma** de igual altura y `correlation`; escala las filas por el tamaño **actual** de la tabla y consulta el índice para los valores extremos. Las recopila `ANALYZE` (muestra de 300 × objetivo filas) y **autovacuum** según las filas modificadas; las **estadísticas extendidas** (`CREATE STATISTICS`: `ndistinct`, `dependencies`, `mcv`, expresiones) corrigen las correlaciones. Autovacuum no analiza las tablas **particionadas** (padre) ni las **temporales**. La versión 18 permite conservar e importar estadísticas.
- **Oracle** guarda estadísticas de tabla, columna (con histogramas de **frecuencia**, **frecuencia superior** e **híbridos**) e índice (incluido el **clustering factor**); `DBMS_STATS` las recopila con `AUTO_SAMPLE_SIZE` y `METHOD_OPT ... SIZE AUTO`, y la **tarea automática** recopila los objetos sin estadísticas u **obsoletos** (`STALE_PERCENT`). Ofrece **preferencias**, **grupos de columnas**, estadísticas **incrementales**, **pendientes**, **bloqueadas**, **historial y restauración**, exportación, estadísticas en línea en cargas, del **diccionario** y **fijas**, y mecanismos adaptativos (estadísticas dinámicas, retroalimentación, directivas de plan).
- Problemas típicos: estadísticas **obsoletas** tras cargas, **claves crecientes** fuera de rango, columnas **correlacionadas**, datos **sesgados**, `n_distinct` mal muestreado, tablas **volátiles** y **temporales**, particiones.
- Recopilar estadísticas **cambia planes** (invalidación inmediata o escalonada): es una operación con riesgo que se gestiona con preferencias, pruebas y capacidad de vuelta atrás.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Statistics Used by the Planner (estadísticas de una columna y extendidas)](https://www.postgresql.org/docs/current/planner-stats.html)
- [PostgreSQL — Row Estimation Examples](https://www.postgresql.org/docs/current/row-estimation-examples.html)
- [PostgreSQL — Multivariate Statistics Examples](https://www.postgresql.org/docs/current/multivariate-statistics-examples.html)
- [PostgreSQL — `pg_stats`](https://www.postgresql.org/docs/current/view-pg-stats.html) y [`pg_stats_ext`](https://www.postgresql.org/docs/current/view-pg-stats-ext.html)
- [PostgreSQL — ANALYZE](https://www.postgresql.org/docs/current/sql-analyze.html)
- [PostgreSQL — CREATE STATISTICS](https://www.postgresql.org/docs/current/sql-createstatistics.html)
- [PostgreSQL — Routine Vacuuming: Updating Planner Statistics](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-STATISTICS)
- [PostgreSQL — ALTER TABLE (`SET STATISTICS`, `n_distinct`)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — vacuumdb (`--analyze-in-stages`)](https://www.postgresql.org/docs/current/app-vacuumdb.html)
- [PostgreSQL 18 — Statistics Manipulation Functions (`pg_restore_relation_stats`, `pg_restore_attribute_stats`)](https://www.postgresql.org/docs/18/functions-admin.html)

### Oracle Database

- [Oracle Database 19c — SQL Tuning Guide: Optimizer Statistics Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-statistics-concepts.html)
- [Oracle Database 19c — SQL Tuning Guide: Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/histograms.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing Extended Statistics](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-extended-statistics.html)
- [Oracle Database 19c — SQL Tuning Guide: Gathering Optimizer Statistics (preferencias, incrementales, en línea)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/gathering-optimizer-statistics.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing Optimizer Statistics: Advanced Topics (pendientes, bloqueo, restauración, exportación)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-optimizer-statistics-advanced-topics.html)
- [Oracle Database 19c — SQL Tuning Guide: Optimizer Statistics Configuration (tarea automática, estadísticas en tiempo real)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — SQL Tuning Guide: Query Optimizer Concepts (estadísticas dinámicas, planes adaptativos, directivas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-optimizer-concepts.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_STATS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_STATS.html)
- [Oracle Database 19c — Reference: `DBA_TAB_STATISTICS`, `DBA_TAB_COL_STATISTICS`, `DBA_TAB_HISTOGRAMS`, `DBA_TAB_MODIFICATIONS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

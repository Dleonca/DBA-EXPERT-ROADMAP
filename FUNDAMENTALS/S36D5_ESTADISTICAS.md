# Estadísticas del planificador de PostgreSQL por dentro

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** qué describen las estadísticas, dónde se guardan (`pg_class`, `pg_statistic`/`pg_stats`, `pg_stats_ext`), su recopilación (`ANALYZE`, *autoanalyze*, `default_statistics_target`, `n_distinct` fijado, `--analyze-in-stages`, funciones de restauración de la 18), los casos que autovacuum no cubre y las estadísticas extendidas se estudiaron en [S13D2](S13D2_ESTADISTICAS.md) (secciones 3.1 a 3.3 y ejemplos 6.1 a 6.5); las estadísticas de actividad (`pg_stat_*`), en [S22D2](S22D2_VISTAS_ESTADISTICAS.md); cómo se usan en las estimaciones, en [S36D4](S36D4_CARDINALIDAD.md). Este documento cierra la semana estudiando **cómo se producen** las estadísticas del planificador y **qué limitaciones** tienen: el **algoritmo de muestreo** de `ANALYZE` (dos etapas, tamaño de la muestra según el objetivo); el **estimador de valores distintos**; los **criterios** para elegir los valores frecuentes y construir el **histograma**; el cálculo de la **correlación**; las **ranuras** de `pg_statistic` y las estadísticas especiales (arreglos, `tsvector`, rangos); las estadísticas de **jerarquías** (herencia y particiones); los **internals** de las estadísticas extendidas y sus límites; la **visibilidad** y la seguridad de `pg_stats`; la diferencia con las **estadísticas acumuladas**; y la **gestión** de estadísticas en producción (objetivos, coste, estabilidad, actualizaciones de versión). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Las estadísticas del planificador son una **muestra resumida** de los datos. No son exactas ni pretenden serlo: el objetivo es que `ANALYZE` sea barato y que las estimaciones sean lo bastante buenas para elegir planes razonables. Que el resumen sea bueno depende de:

- el tamaño de la **muestra**;
- la capacidad del **estimador** de valores distintos;
- cuántos **valores frecuentes** y **cubetas** se guardan;
- la forma de los datos: sesgo, correlación, valores nuevos.

Conocer cómo se construye cada estadística explica fenómenos que de otro modo parecen aleatorios. Por ejemplo:

- planes que cambian tras un `ANALYZE` sin que los datos hayan cambiado;
- un `n_distinct` que sale 50 000 cuando son 5 millones;
- un valor frecuente que no aparece en la lista;
- un histograma inútil para la consulta más importante.

También explica cuándo aumentar el objetivo de estadísticas resuelve el problema y cuándo no.

---

## 2. Fundamentos y conceptos

### 2.1. Muestreo de `ANALYZE`

| Aspecto | Detalle |
| --- | --- |
| **Tamaño de la muestra** | **300 × objetivo de estadísticas** filas (con el objetivo 100 por defecto: 30 000 filas), tomando el mayor objetivo entre las columnas analizadas |
| **Etapa 1: bloques** | Selección aleatoria de hasta ese número de **bloques** de la tabla |
| **Etapa 2: filas** | Muestreo por **reservorio** (algoritmo de Vitter) de las filas vivas de esos bloques |
| Independiente del tamaño | La muestra es la misma para 1 millón o 1 000 millones de filas: en tablas enormes, la fracción muestreada es diminuta |
| Filas muertas | Se cuentan para estimar la proporción de vivas y muertas, no entran en la muestra |
| Valores grandes | Los valores muy anchos (más de ~1 kB) se excluyen de las estadísticas de valores y se cuentan solo para la anchura y los `NULL` |
| Coste | Lecturas aleatorias de bloques + CPU de ordenación por columna; crece linealmente con el objetivo |
| Aleatoriedad | Cada `ANALYZE` toma una muestra distinta: las estadísticas (y los planes) pueden variar entre análisis |

### 2.2. Estimación de valores distintos

| Aspecto | Detalle |
| --- | --- |
| Estimador | **Haas y Stokes (Duj1)**: `n × d / (n − f1 + f1 × n / N)`, donde n = filas de la muestra, N = filas de la tabla, d = distintos en la muestra, f1 = valores vistos **una sola vez** |
| Casos fáciles | Todos los valores repetidos en la muestra (pocos distintos): estimación exacta. Todos distintos en la muestra: se supone columna única (`n_distinct = −1`) |
| Caso difícil | Muchos valores con pocas repeticiones y distribución sesgada: el estimador puede **subestimar** mucho en tablas grandes |
| Almacenamiento | Si se estima que los distintos crecen con la tabla (más del 10 % de las filas), se guarda como **fracción negativa** (−0,5 = la mitad de las filas): así escala con la tabla |
| Corrección manual | `ALTER TABLE ... ALTER COLUMN ... SET (n_distinct = …)` ([S13D2](S13D2_ESTADISTICAS.md)) |

### 2.3. Valores frecuentes (MCV) e histograma

| Estadística | Construcción |
| --- | --- |
| **MCV** | Candidatos: valores repetidos en la muestra. Se incluyen los que tienen una frecuencia **significativamente mayor** que la media de los no incluidos (criterio basado en el error relativo de la estimación, 11+), hasta el objetivo de estadísticas |
| Sin MCV | Si todos los valores tienen frecuencias parecidas (distribución uniforme), la lista puede quedar vacía: correcto |
| **Histograma** | Con los valores **no incluidos** en los MCV: límites de cubetas de **igual número de valores** (equiprofundidad), con `objetivo + 1` límites como máximo |
| Consecuencia | Un valor frecuente que no entra en la lista se trata como "uno más del resto"; un objetivo mayor permite más MCV y cubetas más finas |
| Tipos sin orden | Sin histograma (por ejemplo, tipos sin operador `<`) |

### 2.4. Correlación

| Aspecto | Detalle |
| --- | --- |
| Qué mide | Correlación entre el **orden de los valores** y el **orden físico** de las filas en la muestra (de −1 a 1) |
| Uso | Coste del acceso al *heap* en recorridos por índice ([S35D1](S35D1_BTREE_AVANZADO.md), sección 3.5) y valoración de BRIN |
| Limitación | Es una medida **global**: una tabla con orden por bloques (por ejemplo, inserción por fecha pero con actualizaciones dispersas) puede tener una correlación engañosa |

### 2.5. Ranuras de `pg_statistic` y estadísticas especiales

| Ranura (`stakind`) | Contenido | Tipos |
| --- | --- | --- |
| MCV | Valores y frecuencias | Escalares |
| Histograma | Límites | Tipos ordenables |
| Correlación | Un número | Tipos ordenables |
| **MCELEM** | Elementos más frecuentes y sus frecuencias | Arreglos, `tsvector` (para `@>`, `&&`, `@@`) |
| **DECHIST** | Histograma del número de elementos distintos por valor | Arreglos |
| Histogramas de **rangos** | Límites inferiores y superiores; histograma de longitudes | Tipos de rango (13+ multirango) |
| Personalizadas | Funciones `ANALYZE` propias de un tipo | PostGIS, otros |

`pg_stats` presenta estas ranuras en columnas legibles (`most_common_elems`, `elem_count_histogram`, `range_length_histogram`, `range_bounds_histogram`).

---

## 3. Arquitectura y componentes

### 3.1. Jerarquías: herencia y particiones

| Estadística | Contenido | Uso |
| --- | --- | --- |
| Por partición (`inherited = false`) | De cada partición | Consultas que acceden a particiones concretas |
| De la tabla **padre** (`inherited = true`) | Muestra de **toda** la jerarquía | Consultas sobre la tabla particionada cuando se estima el conjunto (uniones, agregaciones sobre todo) |
| Recopilación | `ANALYZE tabla_padre` recorre la jerarquía; **autovacuum no** analiza la tabla particionada ([S13D2](S13D2_ESTADISTICAS.md)) | `ANALYZE` programado |
| Herencia clásica | Las mismas dos variantes | — |
| `ANALYZE ONLY` (18) | Analizar solo la tabla padre sin las particiones (o solo una tabla sin descendientes) | Reducir el coste |

### 3.2. Estadísticas extendidas por dentro

| Tipo | Contenido | Usado para | Límites |
| --- | --- | --- | --- |
| `ndistinct` | Número de distintos de cada **combinación** de columnas | `GROUP BY`, `DISTINCT` | Crece combinatoriamente con el número de columnas |
| `dependencies` | Grado de dependencia funcional entre columnas (0–1) | Condiciones de **igualdad** combinadas | No sirve para desigualdades; supone que los valores buscados son "compatibles" |
| `mcv` | Lista de combinaciones frecuentes con frecuencias | Igualdades, desigualdades, `OR`, `IS NULL` combinados | Limitada por el objetivo; combinaciones fuera de la lista se estiman como antes |
| Expresiones (14+) | Estadísticas de una expresión como si fuera una columna | Condiciones sobre expresiones | — |

| Límite general | Detalle |
| --- | --- |
| Columnas | Entre 2 y 8 columnas (o expresiones) |
| Ámbito | Una sola tabla; **no** se usan para estimar uniones |
| Recogida | Con `ANALYZE` de la tabla (misma muestra) |
| Objetivo | `ALTER STATISTICS ... SET STATISTICS n` |
| Particionadas | Se pueden crear sobre la tabla padre (estadísticas de toda la jerarquía) y sobre particiones |
| Conservación en actualizaciones | `pg_upgrade` de la 18 conserva las estadísticas de columnas, **no** las extendidas: recopilarlas tras la actualización |

### 3.3. Visibilidad y seguridad

| Aspecto | Detalle |
| --- | --- |
| `pg_statistic` | Solo superusuarios (contiene valores reales de los datos) |
| **`pg_stats`** | Muestra solo las columnas que el usuario puede **leer** |
| `pg_stats_ext`, `pg_stats_ext_exprs` | Solo para tablas que el usuario posee o puede leer |
| Riesgo | Los MCV y los histogramas exponen **valores reales** (por ejemplo, correos o importes frecuentes): tenerlo en cuenta en entornos con datos sensibles |
| Operadores no *leakproof* | El planificador no evalúa funciones no seguras sobre las estadísticas de tablas con seguridad de filas para usuarios sin acceso |

### 3.4. Estadísticas del planificador frente a estadísticas acumuladas

| Aspecto | Estadísticas del planificador | Estadísticas acumuladas (`pg_stat_*`) |
| --- | --- | --- |
| Qué describen | **Datos**: distribución de valores | **Actividad**: lecturas, escrituras, recorridos, filas modificadas |
| Dónde | `pg_class`, `pg_statistic`, `pg_statistic_ext_data` (catálogo, en disco, replicado) | Memoria compartida (persistida al apagar limpiamente) ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) |
| Quién las produce | `ANALYZE` (manual o autovacuum) | El propio servidor de forma continua |
| Réplicas | Las mismas que el primario (vienen por el WAL) | Propias de cada réplica |
| Relación | `n_mod_since_analyze` y `last_autoanalyze` (acumuladas) indican cuándo hacen falta nuevas estadísticas del planificador | — |
| `pg_stat_reset()` | No borra las del planificador | Las reinicia (y puede retrasar el *autoanalyze*) |

---

## 4. Funcionamiento interno

### 4.1. Por qué `n_distinct` sale mal en una tabla grande

```text
Tabla de 500 M filas; columna cliente_id con 20 M valores; distribución sesgada:
  1 000 clientes grandes concentran el 40 % de las filas
Muestra de 30 000 filas:
  ~12 000 filas son de clientes grandes (muy repetidos en la muestra)
  ~18 000 filas de clientes pequeños: casi todos vistos una sola vez (f1 ≈ 17 000)
Duj1 con n = 30 000, N = 500 M, d ≈ 18 600, f1 ≈ 17 000:
  30 000 × 18 600 / (30 000 − 17 000 + 17 000 × 30 000 / 500 M) ≈ 43 000 valores distintos,
  frente a los 20 M reales
Efecto: igualdades sobre un cliente_id pequeño sobreestimadas cientos de veces; GROUP BY cliente_id subestimado
Corrección: SET (n_distinct = -0.04) (fracción ≈ 20 M / 500 M) y ANALYZE; un objetivo mayor mejora poco
```

### 4.2. Valor frecuente que no entra en la lista

```text
Columna codigo_error con 50 000 valores distintos; el código 'E-500' supone el 0,08 % de las filas
Con el objetivo 100, la lista MCV admite como máximo 100 valores; hay más de 100 códigos más frecuentes,
  así que 'E-500' (~24 apariciones en la muestra de 30 000 filas) queda fuera
Si los 100 MCV suman el 30 % de las filas: resto uniforme = 0,70 / (50 000 − 100) ≈ 0,0014 %
Estimación de codigo_error = 'E-500': 0,0014 % frente al 0,08 % real (subestimación de unas 57 veces)
Corrección: SET STATISTICS 1000 en la columna → muestra de 300 000 filas y hasta 1 000 valores en la lista
```

---

## 5. Conceptos técnicos importantes

### 5.1. Gestión de estadísticas en producción

| Práctica | Detalle |
| --- | --- |
| Objetivo por columna, no global | Subir `default_statistics_target` encarece todos los `ANALYZE` y la planificación (más valores que examinar); subirlo en las columnas que lo necesitan |
| Rango del objetivo | 1–10 000; valores de 500–1 000 en columnas clave de tablas grandes y sesgadas |
| `n_distinct` fijado | Para columnas cuya estimación es mala de forma persistente |
| Estadísticas extendidas | Para pares de columnas correlacionadas usadas juntas en predicados |
| *Autoanalyze* por tabla | Bajar `autovacuum_analyze_scale_factor` en tablas grandes con datos recientes consultados |
| `ANALYZE` explícito | Tras cargas masivas, en tablas temporales, en tablas particionadas (padre) |
| Tras actualizaciones de versión | `vacuumdb --analyze-in-stages`; en la 18, estadísticas de columnas conservadas, extendidas no |
| Estabilidad | Si un plan crítico cambia tras cada `ANALYZE`, revisar el objetivo (muestras mayores = menos variabilidad) o la robustez de la consulta |
| Inventario | Tablas sin estadísticas (`pg_stats` vacío, `last_analyze` y `last_autoanalyze` nulos) |

### 5.2. Estadísticas: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Muestra | Filas fijas (300 × objetivo) | `AUTO_SAMPLE_SIZE`: lectura completa con algoritmos aproximados (*HyperLogLog* para `NDV`) |
| Valores distintos | Estimador Duj1 sobre la muestra | Aproximación sobre todos los datos: mucho más precisa en tablas grandes |
| Histogramas | MCV + equiprofundidad | Frecuencia, *top-frequency*, híbrido, altura equilibrada; creados según el uso (`SIZE AUTO`) |
| Estadísticas incrementales de particiones | No | Sí (sinopsis) |
| Historial y restauración | Funciones de la 18 para importar o fijar | `DBMS_STATS` con historial, exportación, publicación pendiente |
| Correlación entre columnas | Extendidas (manual) | Grupos de columnas (manual o guiado por el uso) |

---

## 6. Ejemplos ilustrativos

### 6.1. Tamaño de la muestra y cobertura

```sql
SELECT relname, reltuples::bigint, relpages,
       300 * current_setting('default_statistics_target')::int AS filas_muestra,
       round(100.0 * 300 * current_setting('default_statistics_target')::int / NULLIF(reltuples, 0), 4) AS pct_muestra
FROM   pg_class WHERE relname IN ('pedido', 'linea', 'evento');
```

### 6.2. Comparar `n_distinct` estimado con el real (en una ventana tranquila)

```sql
SELECT n_distinct FROM pg_stats WHERE schemaname = 'ventas' AND tablename = 'linea' AND attname = 'cliente_id';
SELECT count(DISTINCT cliente_id) FROM ventas.linea;            -- costoso: hacerlo una vez
ALTER TABLE ventas.linea ALTER COLUMN cliente_id SET (n_distinct = -0.04);
ANALYZE ventas.linea (cliente_id);
```

### 6.3. Objetivo por columna

```sql
ALTER TABLE ventas.pedido ALTER COLUMN estado SET STATISTICS 500;
ANALYZE ventas.pedido (estado);
SELECT array_length(most_common_vals::text::text[], 1) AS n_mcv
FROM   pg_stats WHERE schemaname = 'ventas' AND tablename = 'pedido' AND attname = 'estado';
```

### 6.4. Estadísticas de arreglos

```sql
SELECT most_common_elems[1:5], most_common_elem_freqs[1:5]
FROM   pg_stats WHERE schemaname = 'catalogo' AND tablename = 'producto' AND attname = 'etiquetas';
```

### 6.5. Estadísticas de la jerarquía particionada

```sql
SELECT tablename, inherited, n_distinct FROM pg_stats
WHERE  schemaname = 'ventas' AND tablename = 'pedido_part' AND attname = 'cliente_id';
-- inherited = t solo aparece tras un ANALYZE de la tabla padre
ANALYZE ventas.pedido_part;
```

### 6.6. Tablas sin estadísticas o con estadísticas antiguas

```sql
SELECT schemaname, relname, n_live_tup, n_mod_since_analyze, last_analyze, last_autoanalyze
FROM   pg_stat_user_tables
WHERE  last_analyze IS NULL AND last_autoanalyze IS NULL
   OR  n_mod_since_analyze > 0.2 * GREATEST(n_live_tup, 1)
ORDER  BY n_live_tup DESC;
```

### 6.7. Objetivo de una estadística extendida

```sql
ALTER STATISTICS ventas.pedido_estado_fecha_st SET STATISTICS 1000;
ANALYZE ventas.pedido;
SELECT statistics_name, most_common_vals IS NOT NULL AS tiene_mcv FROM pg_stats_ext
WHERE  statistics_name = 'pedido_estado_fecha_st';
```

---

## 7. Enfoque profesional DBA

- **Conocer el muestreo** (300 × objetivo, dos etapas) y su consecuencia en tablas grandes.
- **Entender el estimador de distintos** y corregirlo con `n_distinct` cuando falla de forma persistente.
- **Saber cómo se eligen los MCV** y se construye el histograma, y subir el objetivo **por columna**.
- **Usar las estadísticas especiales** (arreglos, rangos) y las **extendidas**, conociendo sus límites.
- **Gestionar las jerarquías** particionadas con `ANALYZE` de la tabla padre.
- **Proteger** la información sensible que exponen las estadísticas.
- **Distinguir** estadísticas del planificador y acumuladas, y planificar las estadísticas tras actualizaciones de versión.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `default_statistics_target` muy alto global | `ANALYZE` y planificación más lentos | Por columna |
| Tablas enormes con `n_distinct` mal estimado | Estimaciones de igualdad y agrupación erróneas | `n_distinct` fijado |
| Tablas particionadas sin `ANALYZE` de la padre | Estimaciones de la jerarquía con valores por defecto | `ANALYZE` programado |
| Estadísticas extendidas tras `pg_upgrade` (18) | No se conservan | `ANALYZE` posterior |
| Datos sensibles en MCV | Exposición a usuarios con lectura de columnas | Permisos de columna |
| Planes que cambian tras cada `ANALYZE` | Inestabilidad | Objetivo mayor; consultas robustas |

---

## 9. Resumen conceptual

- `ANALYZE` toma una **muestra fija de 300 × objetivo filas**: primero elige bloques al azar y después filas por reservorio. La muestra es independiente del tamaño de la tabla, de ahí su limitación en tablas enormes.
- Los **valores distintos** se estiman con **Haas–Stokes (Duj1)**, que puede subestimar mucho con distribuciones sesgadas. Se guardan como fracción negativa si escalan con la tabla.
- Los **MCV** se eligen por destacar significativamente sobre la media. El **histograma** cubre el resto con cubetas de igual número de valores. La **correlación** mide el orden físico.
- `pg_statistic` tiene **ranuras** para MCV, histogramas, correlación, elementos de arreglos y `tsvector`, y rangos.
- Las jerarquías tienen estadísticas **por partición** y **heredadas** (estas solo con `ANALYZE` de la tabla padre).
- Las **extendidas** (`ndistinct`, `dependencies`, `mcv`, expresiones) cubren de 2 a 8 columnas de **una** tabla y no se usan en uniones.
- `pg_stats` expone valores reales y filtra por permisos.
- Las estadísticas del planificador describen **datos**; las acumuladas, **actividad**. Su gestión pide objetivos por columna, `n_distinct` fijado, `ANALYZE` explícito donde autovacuum no llega y atención tras las actualizaciones de versión.

---

## Referencias y documentación oficial

- [PostgreSQL — Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html)
- [PostgreSQL — ANALYZE (muestreo, `ONLY` en la 18)](https://www.postgresql.org/docs/current/sql-analyze.html)
- [PostgreSQL — pg_statistic](https://www.postgresql.org/docs/current/catalog-pg-statistic.html) y [pg_stats](https://www.postgresql.org/docs/current/view-pg-stats.html)
- [PostgreSQL — pg_stats_ext](https://www.postgresql.org/docs/current/view-pg-stats-ext.html) y [CREATE STATISTICS](https://www.postgresql.org/docs/current/sql-createstatistics.html)
- [PostgreSQL — Updating Planner Statistics (Routine Vacuuming)](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-STATISTICS)
- [PostgreSQL — `src/backend/commands/analyze.c` (muestreo y estimador de distintos)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/commands/analyze.c)
- [PostgreSQL 18 — Release Notes (conservación de estadísticas en `pg_upgrade`, `ANALYZE ONLY`)](https://www.postgresql.org/docs/18/release-18.html)

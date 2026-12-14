# Estimación de cardinalidad en PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** selectividad y cardinalidad como conceptos, los supuestos del optimizador, la estimación de una igualdad (valores frecuentes y fórmula del resto), los rangos con histogramas, las claves crecientes y las columnas correlacionadas se estudiaron en [S13D2](S13D2_ESTADISTICAS.md) (secciones 2.1, 2.4, 4.1, 4.3 y 4.4); el planificador, en [S36D1](S36D1_QUERY_PLANNER.md); el efecto de las estimaciones en las uniones, en [S36D3](S36D3_JOIN_STRATEGIES.md). Este documento estudia **cómo calcula PostgreSQL el número de filas** de cada nodo y **dónde se equivoca**: las estimaciones de cada **tipo de predicado** (igualdad, desigualdad, rangos combinados, `LIKE`, `IN`, `IS NULL`, expresiones, funciones) y las **selectividades por defecto** cuando no hay estadísticas; la combinación de condiciones (`AND`, `OR`) bajo **independencia** y cuándo intervienen las estadísticas extendidas; la **selectividad de las uniones** (`eqjoinsel` con y sin valores frecuentes) y de las semi y anti uniones; la estimación de **`GROUP BY` y `DISTINCT`**; las funciones que devuelven conjuntos y las **funciones de soporte**; la **propagación del error** a través de los niveles del plan; y un **método** para localizar y corregir errores de cardinalidad. Las estadísticas que alimentan estas estimaciones se estudian en [S36D5](S36D5_ESTADISTICAS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El coste de cada camino depende del número de filas que el planificador **cree** que procesará. Casi todos los planes malos tienen la misma causa: una **estimación de cardinalidad equivocada** en algún punto del árbol, que se propaga hacia arriba. El resultado es un método de unión inadecuado, un orden de uniones invertido, una tabla *hash* que no cabe o un paralelismo innecesario.

La estimación es un cálculo deliberadamente barato. Usa pocas estadísticas por columna, combina selectividades con supuestos simples y, cuando no sabe, aplica **constantes por defecto**. Saber exactamente qué cálculo hace en cada caso permite:

- prever cuándo fallará;
- interpretar la diferencia entre `rows` estimadas y reales;
- elegir la corrección adecuada: estadísticas, extendidas, reescritura o información sobre funciones.

---

## 2. Fundamentos y conceptos

### 2.1. Cardinalidad de una relación base

```text
filas estimadas = filas de la tabla × selectividad de las condiciones sobre ella
filas de la tabla = (reltuples / relpages) × páginas actuales del archivo
```

| Detalle | Consecuencia |
| --- | --- |
| Densidad × páginas actuales | La estimación sigue el crecimiento de la tabla sin `ANALYZE` (no así las distribuciones) |
| Tabla nunca analizada ni aspirada | Se supone un tamaño mínimo y densidades por defecto: estimaciones arbitrarias |
| Particiones | Suma de las particiones no podadas |

### 2.2. Selectividad por tipo de predicado

| Predicado | Cálculo (simplificado) |
| --- | --- |
| `col = const` | Frecuencia en `most_common_freqs` si está entre los MCV; si no, `(1 − null_frac − Σ MCV) / (n_distinct − nº MCV)` ([S13D2](S13D2_ESTADISTICAS.md), sección 4.1) |
| `col = $1` (plan genérico) | `1 / n_distinct` aproximadamente (ajustado por `NULL`) |
| `col < const`, `col > const` | Suma de las frecuencias de los MCV que cumplen + fracción del **histograma** por interpolación lineal dentro de la cubeta |
| `col BETWEEN a AND b` / `col > a AND col < b` | Se reconocen como **rango** sobre la misma columna: `sel(<b) + sel(>a) − 1` (no se multiplican) |
| `col IS NULL` | `null_frac` |
| `col IN (v1, …, vn)` | Suma de las selectividades de cada igualdad (acotada a 1) |
| `col LIKE 'abc%'` | Rango de prefijo `[abc, abd)` con el histograma × selectividad del resto del patrón |
| `col LIKE '%abc%'` | Heurística basada en la longitud y caracteres fijos del patrón; a menudo muy imprecisa |
| `col <> const` | `1 − sel(=) − null_frac` |
| Booleano `col` | Frecuencia de `true` |
| Expresión `f(col) = const` | Con un **índice de expresión** o **estadísticas de expresión** (14+): como una columna; si no, selectividad **por defecto** |

### 2.3. Selectividades por defecto

| Situación | Constante |
| --- | --- |
| Igualdad sin estadísticas útiles (`DEFAULT_EQ_SEL`) | 0,005 |
| Desigualdad (`<`, `>`) sin estadísticas (`DEFAULT_INEQ_SEL`) | 0,3333 |
| Rango acotado sin estadísticas (`DEFAULT_RANGE_INEQ_SEL`) | 0,005 |
| Coincidencia de patrón (`DEFAULT_MATCH_SEL`) | 0,005 |
| Número de valores distintos desconocido (`DEFAULT_NUM_DISTINCT`) | 200 |
| Filas de una función que devuelve conjuntos | `ROWS` de la función (1000 por defecto) |
| Coste de una función | `COST` (1 para C/internas, 100 para el resto, en unidades de `cpu_operator_cost`) |

Ver una estimación de **exactamente** el 0,5 % o el 33 % de las filas de una tabla es la huella de una selectividad por defecto: el planificador no sabía.

### 2.4. Combinación de condiciones

| Combinación | Cálculo |
| --- | --- |
| `A AND B` (columnas distintas) | `sel(A) × sel(B)` — **supuesto de independencia** |
| `A OR B` | `sel(A) + sel(B) − sel(A) × sel(B)` |
| `NOT A` | `1 − sel(A)` (con ajustes por `NULL`) |
| Con **estadísticas extendidas** | `dependencies` corrige igualdades correlacionadas; `mcv` multicolumna corrige combinaciones (incluidos `OR` y desigualdades) sobre columnas de una **misma tabla** |

```text
Ejemplo: ciudad = 'Bogotá' (sel 0,10) AND pais = 'Colombia' (sel 0,12) en una tabla de 1 M filas
  Independencia: 1 000 000 × 0,10 × 0,12 = 12 000 filas
  Realidad (Bogotá implica Colombia): 100 000 filas → error de ×8
  Con CREATE STATISTICS (dependencies) ON ciudad, pais: ≈ 100 000
```

### 2.5. Selectividad de las uniones

| Caso | Cálculo |
| --- | --- |
| `a.x = b.y` con **MCV en ambos lados** | Se emparejan las listas de MCV para calcular la fracción exacta de coincidencias entre valores frecuentes; el resto se reparte entre los valores no frecuentes |
| Sin MCV | `sel ≈ (1 − null_frac_a) × (1 − null_frac_b) / max(n_distinct_a, n_distinct_b)` |
| Filas resultantes | `filas_a × filas_b × sel` (las condiciones sobre cada tabla ya han reducido sus filas, pero se supone que **no alteran la distribución** de la clave de unión) |
| Semi unión | Fracción de filas exteriores con alguna coincidencia (según `n_distinct` del interior) |
| Anti unión | Complemento |
| Unión con clave única | Si un lado es único, como máximo filas del otro lado |
| Estadísticas extendidas | **No** se usan para estimar uniones entre tablas distintas |

| Fuente típica de error en uniones | Ejemplo |
| --- | --- |
| Filtro en una tabla correlacionado con la clave de unión | `WHERE c.region = 'NORTE'` y los clientes del norte tienen muchos más pedidos que la media |
| Claves de unión con distribución muy sesgada fuera de los MCV | Valores frecuentes no capturados por el muestreo |
| Uniones por expresiones o conversiones de tipo | Sin estadísticas de la expresión: valores por defecto |

### 2.6. `GROUP BY` y `DISTINCT`

| Caso | Estimación |
| --- | --- |
| Una columna | `n_distinct` (limitado por las filas de entrada) |
| Varias columnas | **Producto** de los `n_distinct` (limitado por las filas de entrada), corregido por las filas tras filtros |
| Con estadísticas extendidas `ndistinct` | Número de combinaciones observado |
| Consecuencia del error | Elegir `HashAggregate` cuando no cabe, o `GroupAggregate` con ordenación cuando no hacía falta; estimaciones erróneas en los niveles superiores |

---

## 3. Arquitectura y componentes

### 3.1. Funciones y cardinalidad

| Mecanismo | Uso |
| --- | --- |
| `ROWS n` en `CREATE FUNCTION` | Filas que devuelve una función de conjuntos (por defecto 1000) |
| `COST n` | Coste de cada llamada (afecta al orden de evaluación de filtros y al JIT) |
| **Funciones de soporte** (`SUPPORT`) | Funciones en C que informan al planificador de selectividad, filas o transformaciones (por ejemplo, `generate_series` con argumentos constantes estima las filas exactas; operadores de PostGIS) |
| `LEAKPROOF`, volatilidad | Permiten o impiden optimizaciones (empuje de condiciones, *inlining*) |
| Funciones SQL "inlinables" | Su cuerpo se integra y se estima como SQL normal |
| PL/pgSQL que devuelve tablas | Caja negra: `ROWS` declarado o 1000 |

### 3.2. CTE, subconsultas y tablas temporales

| Caso | Estimación |
| --- | --- |
| CTE integrada (12+) | Como una subconsulta normal |
| CTE `MATERIALIZED` | Estimación de su consulta, pero **sin estadísticas de columnas** del resultado para los niveles superiores (se usan valores por defecto) |
| Subconsulta no aplanable (`GROUP BY`, `LIMIT`) | Igual: distribuciones de columnas del resultado poco conocidas |
| Tablas temporales | Sin `ANALYZE` explícito, sin estadísticas: valores por defecto |
| `VALUES` | Filas exactas, distribuciones por defecto |

### 3.3. Propagación del error

| Nivel del plan | Efecto |
| --- | --- |
| Hojas | Error inicial de una condición (×8 en el ejemplo de 2.4) |
| Cada unión | Multiplica los errores de sus entradas y añade el suyo |
| Varias uniones | Errores de órdenes de magnitud (×1 000) son comunes en consultas con 5–6 tablas |
| Consecuencias | Bucles anidados sobre entradas enormes, tablas *hash* derramadas, órdenes invertidos, `LIMIT` que no corta |

El error **más bajo** en el árbol es el que más importa: corrigiéndolo se corrigen muchos de los superiores.

---

## 4. Funcionamiento interno

### 4.1. Seguimiento de una estimación

```sql
EXPLAIN SELECT * FROM ventas.pedido WHERE estado = 'PENDIENTE' AND fecha >= DATE '2026-12-01';
-- rows=830
```

```text
pg_class: reltuples = 12 000 000, relpages = 150 000; páginas actuales = 156 000 → filas ≈ 12 480 000
estado = 'PENDIENTE': en MCV con frecuencia 0,0021                      → sel1 = 0,0021
fecha >= '2026-12-01': interpolación en el histograma → 3,2 % de las cubetas → sel2 = 0,032
Independencia: 12 480 000 × 0,0021 × 0,032 ≈ 839 filas (≈ 830 tras redondeos)
Realidad: los pedidos pendientes son casi todos recientes → 24 000 filas (correlación estado–fecha)
Corrección: CREATE STATISTICS (mcv) ON estado, fecha ayuda solo si las combinaciones relevantes entran en
            la lista MCV; con una fecha de alta cardinalidad la mejora es limitada. Alternativas: estadísticas
            sobre una expresión de menor cardinalidad (date_trunc('month', fecha)) usada también en la consulta,
            o aceptar el error y asegurar un plan robusto. Un índice parcial no cambia la estimación.
```

### 4.2. Unión con filtro correlacionado

```text
SELECT ... FROM cliente c JOIN pedido p ON p.cliente_id = c.id WHERE c.segmento = 'MAYORISTA'
Planificador: 2 % de clientes son mayoristas → 2 % de los pedidos (12 M × 0,02 = 240 000)
Realidad: los mayoristas tienen el 40 % de los pedidos → 4,8 M filas
Las estadísticas por tabla no pueden expresarlo (no hay estadísticas entre tablas)
Opciones: aceptar y elegir un plan robusto (hash join, que tolera el error); desnormalizar el segmento
          en pedido y crear estadísticas allí; separar la consulta para mayoristas
```

---

## 5. Conceptos técnicos importantes

### 5.1. Método para errores de cardinalidad

| Paso | Acción |
| --- | --- |
| 1 | `EXPLAIN (ANALYZE)`: comparar `rows` estimadas con reales × `loops` en cada nodo |
| 2 | Localizar el nodo **más profundo** con error significativo (más de un orden de magnitud) |
| 3 | Identificar su condición y el tipo de estimación (MCV, histograma, por defecto, unión, agregación) |
| 4 | Revisar `pg_stats` de las columnas (¿valor en MCV? ¿histograma suficiente? ¿`n_distinct` correcto?) |
| 5 | Elegir la corrección: `ANALYZE`; mayor objetivo de estadísticas; `n_distinct` fijado; estadísticas extendidas; estadísticas o índice de expresión; `ROWS` de funciones; reescritura (rangos en lugar de funciones, `ANALYZE` de temporales) |
| 6 | Verificar que la estimación y el plan cambian, y medir el tiempo real |

### 5.2. Estimación: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle ([S32D3](S32D3_CBO.md)) |
| --- | --- | --- |
| Igualdad | MCV + resto uniforme | Histogramas de frecuencia, *top-frequency*, híbridos; densidad |
| Correlación entre columnas | Estadísticas extendidas (`dependencies`, `mcv`) | Grupos de columnas (estadísticas extendidas), muestreo dinámico |
| Expresiones | Estadísticas de expresión (14+), índices de expresión | Estadísticas de expresión, columnas virtuales |
| Corrección en ejecución | No (salvo ajustes de *hash*) | Planes adaptativos, reoptimización estadística, directivas de plan SQL |
| Muestreo en planificación | No | Muestreo dinámico |
| Uniones correlacionadas entre tablas | Sin mecanismo | Muestreo dinámico; algunas estadísticas de uniones (índices *bitmap join*) |

---

## 6. Ejemplos ilustrativos

### 6.1. Estadísticas que explican una estimación

```sql
SELECT null_frac, n_distinct, most_common_vals, most_common_freqs, histogram_bounds
FROM   pg_stats WHERE schemaname = 'ventas' AND tablename = 'pedido' AND attname = 'estado';
```

### 6.2. Huella de una selectividad por defecto

```sql
EXPLAIN SELECT * FROM ventas.pedido WHERE lower(referencia) = 'abc-123';
-- rows=62400   ← 0,5 % de 12,48 M: DEFAULT_EQ_SEL (no hay estadísticas de lower(referencia))
CREATE STATISTICS pedido_ref_lower_st ON (lower(referencia)) FROM ventas.pedido;   -- 14+
ANALYZE ventas.pedido;
EXPLAIN SELECT * FROM ventas.pedido WHERE lower(referencia) = 'abc-123';
-- rows=1
```

### 6.3. Columnas correlacionadas

```sql
CREATE STATISTICS pedido_estado_fecha_st (mcv, dependencies) ON estado, fecha FROM ventas.pedido;
ANALYZE ventas.pedido;
SELECT statistics_name, dependencies FROM pg_stats_ext WHERE statistics_name = 'pedido_estado_fecha_st';
```

### 6.4. Agrupación por varias columnas

```sql
EXPLAIN SELECT ciudad, pais, count(*) FROM ventas.cliente GROUP BY ciudad, pais;
-- rows = n_distinct(ciudad) × n_distinct(pais) (acotado) → sobreestimación
CREATE STATISTICS cliente_ciudad_pais_nd (ndistinct) ON ciudad, pais FROM ventas.cliente;
ANALYZE ventas.cliente;
```

### 6.5. Función que devuelve un conjunto

```sql
CREATE OR REPLACE FUNCTION app.pedidos_de(p_cliente bigint)
RETURNS SETOF ventas.pedido LANGUAGE plpgsql STABLE ROWS 20 AS $$
BEGIN RETURN QUERY SELECT * FROM ventas.pedido WHERE cliente_id = p_cliente; END $$;
-- Sin ROWS 20, el planificador supondría 1000 filas en cada llamada
```

### 6.6. Tabla temporal sin estadísticas

```sql
CREATE TEMP TABLE ids_carga AS SELECT id FROM staging.carga WHERE lote = 812;
ANALYZE ids_carga;          -- sin esto, la unión posterior se estima con valores por defecto
SELECT ... FROM ventas.pedido p JOIN ids_carga i ON i.id = p.id;
```

---

## 7. Enfoque profesional DBA

- **Conocer el cálculo** de cada tipo de predicado y reconocer las **selectividades por defecto**.
- **Entender el supuesto de independencia** y corregirlo con estadísticas extendidas cuando las columnas están correlacionadas.
- **Saber cómo se estiman las uniones** y aceptar que los filtros correlacionados entre tablas no tienen corrección estadística.
- **Informar al planificador** sobre funciones (`ROWS`, `COST`, funciones de soporte) y analizar las tablas temporales.
- **Diagnosticar** desde el nodo más profundo con error, no desde el nodo más lento.
- **Diseñar planes robustos** cuando la estimación no puede ser precisa (métodos tolerantes, consultas separadas).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Funciones sobre columnas en `WHERE` | Selectividad por defecto | Rangos o estadísticas de expresión |
| Tablas temporales y de *staging* sin `ANALYZE` | Estimaciones arbitrarias | `ANALYZE` tras cargarlas |
| Estadísticas extendidas para todo | Más tiempo de `ANALYZE` y de planificación | Solo para correlaciones que causan errores reales |
| CTE materializadas en consultas grandes | Distribuciones desconocidas arriba | Integrarlas si no hay motivo para materializar |
| Errores entre tablas | Sin solución estadística | Desnormalizar, separar consultas, planes robustos |
| Corregir el síntoma (fijar métodos) | El error de estimación sigue ahí | Corregir la estimación |

---

## 9. Resumen conceptual

- Las filas de una relación base son las **filas de la tabla × la selectividad** de sus condiciones. Las filas de la tabla se escalan con las páginas actuales.
- Cada predicado tiene su **cálculo**: MCV y resto uniforme para igualdades, histograma para rangos, prefijos para `LIKE`. Sin información se aplican **constantes por defecto** (0,005; 0,3333; 200; 1000 filas por función).
- Las condiciones se combinan suponiendo **independencia**. Las **estadísticas extendidas** corrigen las correlaciones dentro de una tabla, pero no entre tablas.
- Las **uniones** se estiman emparejando MCV o con `1 / max(n_distinct)`. `GROUP BY` multiplica los `n_distinct` salvo que haya estadísticas `ndistinct`.
- Las funciones informan con `ROWS`, `COST` y **funciones de soporte**. Las CTE materializadas y las tablas temporales sin analizar pierden información.
- El error se **propaga** y se multiplica hacia arriba. Se corrige desde el **nodo más profundo** donde aparece.

---

## Referencias y documentación oficial

- [PostgreSQL — How the Planner Uses Statistics: Row Estimation Examples](https://www.postgresql.org/docs/current/row-estimation-examples.html)
- [PostgreSQL — Multivariate Statistics Examples](https://www.postgresql.org/docs/current/multivariate-statistics-examples.html)
- [PostgreSQL — Statistics Used by the Planner (extended statistics)](https://www.postgresql.org/docs/current/planner-stats.html)
- [PostgreSQL — CREATE STATISTICS](https://www.postgresql.org/docs/current/sql-createstatistics.html)
- [PostgreSQL — CREATE FUNCTION (`ROWS`, `COST`, `SUPPORT`) y Function Optimization Information](https://www.postgresql.org/docs/current/xfunc-optimization.html)
- [PostgreSQL — `src/include/utils/selfuncs.h` (selectividades por defecto)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/include/utils/selfuncs.h)

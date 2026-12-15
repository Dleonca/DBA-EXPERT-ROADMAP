# Semana 66 · Día 2 — Arquitectura avanzada y sistemas distribuidos: OLAP

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** OLAP: características de las cargas analíticas, técnicas de procesamiento (paralelismo, almacenamiento columnar, particionado, vistas materializadas, índices analíticos), funciones SQL analíticas y su aplicación en PostgreSQL y Oracle
> **Tecnologías:** PostgreSQL 15–18 (consultas paralelas, BRIN, particionado declarativo, `MERGE`, extensiones analíticas como Citus columnar, TimescaleDB, pg_duckdb), Oracle Database 19c/23ai (Parallel Execution, Partitioning, Database In-Memory, compresión híbrida en columnas en Exadata, vistas materializadas con *query rewrite*, índices bitmap). Varias funciones de Oracle requieren opciones con licencia.

---

## 1. Introducción

### 1.1 Definición

**OLAP** (*Online Analytical Processing*) designa el procesamiento de consultas **analíticas**: agregaciones, comparaciones, tendencias y exploración sobre **grandes volúmenes de datos históricos**, normalmente con pocas consultas concurrentes pero **muy costosas** (recorren millones o miles de millones de filas), y con datos que se cargan por lotes o de forma continua en lugar de modificarse fila a fila. El término incluye tanto las técnicas de **motor** (cómo ejecutar eficientemente esas consultas) como los **modelos** de análisis (cubos, dimensiones, jerarquías, días 3–5).

### 1.2 Propósito

- Responder preguntas de negocio: ventas por región y mes, evolución interanual, rentabilidad por producto, comportamiento de clientes.
- Dar soporte a **informes**, **cuadros de mando**, **análisis ad hoc** y **ciencia de datos**.
- Hacerlo con tiempos de respuesta aceptables (segundos) sobre volúmenes grandes, sin afectar a los sistemas transaccionales.

### 1.3 Importancia y contexto

El día 1 trató el OLTP; hoy se estudia el otro extremo. Muchos problemas de rendimiento en producción nacen de **mezclar** ambas cargas en el mismo sistema. El DBA debe conocer las técnicas analíticas de cada motor para diseñar dónde y cómo se ejecuta la analítica, y prepara el Data Warehouse (día 3), los Data Marts (día 4) y el modelado dimensional (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 OLTP frente a OLAP

| Aspecto | OLTP | OLAP |
|---|---|---|
| Objetivo | Registrar operaciones | Analizar y decidir |
| Consultas | Muchas, cortas, por clave | Pocas, largas, recorren muchos datos |
| Filas por consulta | Pocas | Millones |
| Escrituras | Continuas, fila a fila | Cargas por lotes / micro-lotes / CDC |
| Modelo | Normalizado (3FN) | Dimensional (estrella), desnormalizado |
| Datos | Actuales | Históricos (años) |
| Optimización | Latencia de cada transacción, concurrencia | Rendimiento de recorridos, agregaciones y uniones grandes |
| Índices | B-tree selectivos | Particionado, columnar, bitmap/BRIN, vistas materializadas |
| Usuarios | Aplicaciones | Analistas, herramientas de BI, procesos |

### 2.2 Operaciones analíticas típicas

| Operación | Descripción | Ejemplo |
|---|---|---|
| **Agregación** | Sumas, recuentos, medias por grupos | Ventas por mes y región |
| **Drill-down / roll-up** | Bajar o subir de nivel en una jerarquía | Año → trimestre → mes → día |
| **Slice / dice** | Filtrar por una o varias dimensiones | Solo la región Norte, solo 2026 |
| **Pivot** | Cambiar filas por columnas | Meses como columnas |
| **Comparaciones temporales** | Interanual, acumulados, medias móviles | Ventas frente al mismo mes del año anterior |
| **Rankings y percentiles** | Top N, cuartiles | 10 productos más vendidos por categoría |

### 2.3 Modelos OLAP

| Modelo | Almacenamiento | Características |
|---|---|---|
| **MOLAP** | Cubos multidimensionales precalculados (motores OLAP específicos) | Muy rápido para consultas previstas; procesamiento del cubo costoso |
| **ROLAP** | Tablas relacionales (esquemas en estrella) consultadas con SQL | Flexible, escalable; depende del rendimiento del motor relacional |
| **HOLAP** | Combinación (agregados en cubo, detalle en relacional) | Equilibrio |
| **Motores columnares / MPP modernos** | Almacenamiento columnar + procesamiento paralelo (DW en la nube, Exadata, Autonomous DW) | ROLAP con rendimiento cercano a MOLAP; dominante hoy |
| **HTAP** | Mismo sistema para OLTP y analítica (Oracle Database In-Memory sobre la base de datos transaccional, motores híbridos) | Analítica sobre datos actuales sin ETL, con recursos separados |

---

## 3. Arquitectura: técnicas de procesamiento analítico

### 3.1 Almacenamiento por filas frente a columnar

```text
 Por filas (heap PostgreSQL, bloques Oracle por defecto)
   [id, fecha, cliente, producto, importe, ...] [id, fecha, cliente, ...] ...
   → leer "SUM(importe)" obliga a leer todas las columnas de cada fila

 Columnar
   id:       [1, 2, 3, ...]
   fecha:    [2026-01-01, 2026-01-01, ...]        ← muy comprimible (valores repetidos/ordenados)
   importe:  [12.5, 30.0, 7.2, ...]
   → "SUM(importe)" lee solo la columna importe, comprimida; procesamiento vectorizado
```

| Ventaja del columnar | Efecto |
|---|---|
| Leer solo las columnas necesarias | Menos E/S |
| Compresión alta (valores homogéneos) | Menos almacenamiento y E/S |
| Procesamiento vectorizado (SIMD) | Más filas procesadas por ciclo |
| Metadatos por bloque (mín/máx) | Saltar bloques irrelevantes |

Inconveniente: actualizaciones fila a fila costosas → adecuado para datos que se cargan por lotes.

| Motor | Opciones columnares |
|---|---|
| Oracle | **Database In-Memory** (formato columnar en memoria, dual con el formato por filas en disco, opción con licencia; incluida una "base" gratuita de tamaño limitado en versiones recientes), **Hybrid Columnar Compression** (Exadata, almacenamiento de Oracle y Autonomous), Autonomous Data Warehouse |
| PostgreSQL | No nativo; extensiones: **Citus columnar**, **TimescaleDB** (compresión columnar de *hypertables*), **pg_duckdb**/integraciones con DuckDB, Hydra; o un motor analítico separado alimentado por CDC |

### 3.2 Paralelismo

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Mecanismo | **Consultas paralelas**: el líder lanza *workers* para escaneos, uniones hash, agregaciones y ordenaciones | **Parallel Execution (PX)**: coordinador + servidores PX productores/consumidores, redistribución de filas |
| Control | `max_parallel_workers_per_gather`, `max_parallel_workers`, `max_worker_processes`, `parallel_setup_cost`, `min_parallel_table_scan_size`, `parallel_workers` por tabla | `PARALLEL_DEGREE_POLICY` (MANUAL, LIMITED, **AUTO** con *statement queuing*), `PARALLEL` de tabla, sugerencias `PARALLEL`, Resource Manager |
| Alcance | Una consulta usa varios núcleos de un servidor | Ídem; en RAC, entre nodos; en Exadata, más descarga al almacenamiento |
| DML/DDL paralelos | `CREATE INDEX` paralelo, `CREATE TABLE AS` | `ALTER SESSION ENABLE PARALLEL DML`, carga directa paralela, DDL paralelo |

### 3.3 Particionado y poda

- Las tablas de hechos analíticas se particionan casi siempre por **fecha** (rango o intervalo), a veces con subparticiones (lista por región, hash por cliente).
- **Poda de particiones** (*partition pruning*): las consultas que filtran por fecha solo leen las particiones necesarias.
- **Uniones por particiones** (*partition-wise joins*): uniones entre tablas particionadas igual, partición a partición (en paralelo).
- **Gestión**: cargar en una tabla y **intercambiarla** por una partición (Oracle `EXCHANGE PARTITION`, PostgreSQL `ATTACH PARTITION`), eliminar historia antigua con `DROP`/`DETACH`, comprimir particiones antiguas, mover particiones a almacenamiento más barato.

### 3.4 Vistas materializadas y agregados

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Creación | `CREATE MATERIALIZED VIEW ... AS SELECT ...` | `CREATE MATERIALIZED VIEW ... BUILD ... REFRESH ... ENABLE QUERY REWRITE AS SELECT ...` |
| Refresco | Completo (`REFRESH MATERIALIZED VIEW`, con `CONCURRENTLY` si hay índice único) | Completo, **rápido (incremental)** con *materialized view logs* o *partition change tracking*, **en el commit** o a demanda, *out-of-place* |
| Reescritura de consultas | **No** (las consultas deben referirse explícitamente a la vista) | **Query rewrite**: el optimizador usa la vista materializada aunque la consulta se escriba contra las tablas base |
| Alternativas | Tablas de agregados mantenidas por procesos; *continuous aggregates* de TimescaleDB | Dimensiones (`CREATE DIMENSION`) para reescrituras en jerarquías |

### 3.5 Índices para analítica

| Índice | Motor | Uso |
|---|---|---|
| **Bitmap** | Oracle | Columnas de baja cardinalidad en tablas de hechos; combinación eficiente de varios predicados (AND/OR); base de la **star transformation**; no aptos para tablas con DML concurrente |
| **BRIN** | PostgreSQL | Resúmenes por rangos de bloques (mín/máx): muy pequeños y eficaces para columnas correlacionadas con el orden físico (fechas en tablas de solo inserción) |
| **Bitmap scans** | PostgreSQL | Combinación en tiempo de ejecución de varios índices B-tree (no hay índices bitmap persistentes) |
| **Zone maps / storage indexes** | Oracle (Exadata, Autonomous, zone maps con Partitioning en algunas ediciones) | Saltar regiones del almacenamiento por mín/máx |
| B-tree compuestos y de cobertura (`INCLUDE`) | Ambos | Consultas analíticas selectivas |

---

## 4. Funcionamiento interno

### 4.1 Funciones SQL analíticas

| Función | Uso |
|---|---|
| `GROUP BY ROLLUP (a, b)` | Subtotales jerárquicos (a,b), (a), total |
| `GROUP BY CUBE (a, b)` | Todas las combinaciones de subtotales |
| `GROUP BY GROUPING SETS (...)` | Conjuntos de agrupación concretos en una sola consulta |
| `GROUPING()` | Distinguir filas de subtotal |
| **Funciones de ventana** (`OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE ...)`) | Acumulados, medias móviles, rankings (`RANK`, `DENSE_RANK`, `ROW_NUMBER`), comparaciones (`LAG`, `LEAD`), percentiles (`PERCENTILE_CONT`) |
| `FILTER (WHERE ...)` (PostgreSQL) | Agregados condicionales |
| `PIVOT` / `UNPIVOT` (Oracle) | Filas ↔ columnas (en PostgreSQL, `crosstab` de `tablefunc` o agregados condicionales) |
| `MATCH_RECOGNIZE` (Oracle) | Detección de patrones en secuencias de filas |
| Funciones aproximadas (`APPROX_COUNT_DISTINCT` en Oracle; extensiones HyperLogLog en PostgreSQL) | Recuentos distintos rápidos y aproximados |

### 4.2 Estrategias de ejecución en consultas analíticas

| Estrategia | Descripción |
|---|---|
| **Hash join** | Uniones de grandes conjuntos (la tabla de dimensión, pequeña, se construye en memoria) |
| **Hash aggregate** | Agregación con tabla hash (memoria: `work_mem`/`hash_mem_multiplier` en PG; PGA en Oracle) |
| **Star transformation** (Oracle) | Con índices bitmap en las claves ajenas de la tabla de hechos: primero filtra las dimensiones, combina los bitmaps de los hechos y solo después accede a las filas |
| **Bloom filters / join filters** (Oracle PX, Exadata) | Filtrar filas de hechos antes de la unión |
| **Agregación parcial en paralelo** | Cada worker agrega su parte y el líder combina |
| **In-Memory aggregation / vector transformation** (Oracle In-Memory) | Agregaciones sobre datos columnares en memoria |

Requisitos: **estadísticas** actualizadas (incluidas las de columnas correlacionadas: estadísticas extendidas en ambos motores), memoria de trabajo suficiente y evitar *spills* a disco masivos.

### 4.3 Gestión de recursos de cargas mixtas

| Técnica | PostgreSQL | Oracle |
|---|---|---|
| Separar físicamente | **Réplica** dedicada a analítica (con `hot_standby_feedback` y conflictos de consulta considerados, S44) o DW separado alimentado por CDC | Standby de **Active Data Guard** (licencia), DW separado |
| Limitar en el mismo sistema | Roles con `work_mem`, `statement_timeout`, `max_parallel_workers_per_gather` específicos; pooler separado | **Resource Manager** (grupos de consumidores, límites de CPU, paralelismo, cola de sentencias), servicios dedicados en RAC |
| HTAP | Limitado (extensiones) | **Database In-Memory** sobre el OLTP (columnar en memoria, sin índices analíticos en la tabla transaccional) |

### 4.4 Memoria en consultas analíticas

- PostgreSQL: `work_mem` es **por operación** (cada hash/sort de cada worker puede usarla): en consultas paralelas complejas el consumo total puede multiplicarse; se ajusta por rol/sesión para usuarios analíticos, no globalmente (S39D3).
- Oracle: `PGA_AGGREGATE_TARGET`/`PGA_AGGREGATE_LIMIT` con gestión automática; operaciones grandes pueden usar *spill* al tablespace temporal.
- Vigilar los archivos/segmentos temporales (`log_temp_files` en PG, `V$TEMPSEG_USAGE` en Oracle).

---

## 5. Conceptos técnicos importantes

### 5.1 PostgreSQL como motor analítico: alcance

| Fortalezas | Límites |
|---|---|
| SQL analítico completo (ventanas, GROUPING SETS, CTE), consultas paralelas, particionado, BRIN | Almacenamiento por filas (sin columnar nativo) |
| Buen rendimiento hasta cientos de GB / algunos TB con buen diseño | Sin reescritura automática con vistas materializadas; refresco completo |
| Extensiones (Citus distribuido y columnar, TimescaleDB, pg_duckdb) | Paralelismo limitado a un servidor (salvo Citus) |
| Coste | Para decenas de TB con muchas consultas concurrentes, un motor columnar/MPP suele ser más adecuado |

### 5.2 Oracle como motor analítico

- Funciones maduras para DW: Partitioning, Parallel Execution, vistas materializadas con reescritura, índices bitmap, star transformation, compresión (Advanced/HCC), Database In-Memory, Resource Manager, análisis SQL avanzado.
- Muchas requieren **Enterprise Edition** y opciones con licencia (Partitioning, In-Memory, Advanced Compression); Exadata y Autonomous Data Warehouse añaden descarga al almacenamiento y gestión automática.

### 5.3 Motores analíticos especializados

| Tipo | Ejemplos | Uso con PostgreSQL/Oracle como origen |
|---|---|---|
| DW en la nube | Redshift, BigQuery, Snowflake, Synapse/Fabric, Autonomous Data Warehouse | Alimentados por CDC/ETL (día 3) |
| Motores columnares embebidos/servidor | DuckDB, ClickHouse | Analítica rápida sobre extractos o réplicas |
| Lakehouse | Archivos Parquet/Iceberg/Delta en almacenamiento de objetos + motores de consulta | Historia masiva y ciencia de datos |

El DBA participa en elegir **dónde** se ejecuta cada carga y en el **flujo de datos** desde los sistemas OLTP.

### 5.4 Rendimiento analítico: lista de comprobación

| Área | Comprobación |
|---|---|
| Modelo | Esquema en estrella con hechos particionados por fecha (día 5) |
| Estadísticas | Actualizadas tras cada carga; extendidas para columnas correlacionadas |
| Poda | Consultas filtran por la clave de partición |
| Paralelismo | Configurado y disponible (no saturado por cargas OLTP) |
| Memoria | `work_mem`/PGA adecuados para los usuarios analíticos |
| Agregados | Vistas materializadas o tablas de agregados para consultas frecuentes |
| Almacenamiento | Columnar/compresión cuando el volumen lo justifica |
| Planes | `EXPLAIN (ANALYZE, BUFFERS)` / SQL Monitor para detectar *spills*, uniones incorrectas y estimaciones erróneas |

---

## 6. Ejemplos ilustrativos

### 6.1 Subtotales y comparaciones temporales

```sql
-- Ventas por año, región y total general (ambos motores)
SELECT EXTRACT(YEAR FROM f.fecha) AS anio,
       r.region,
       SUM(f.importe)             AS ventas,
       GROUPING(r.region)         AS es_subtotal
FROM   ventas f JOIN tiendas t ON t.id = f.tienda_id JOIN regiones r ON r.id = t.region_id
GROUP  BY ROLLUP (EXTRACT(YEAR FROM f.fecha), r.region)
ORDER  BY 1, 2;

-- Crecimiento mensual frente al mismo mes del año anterior y media móvil de 3 meses
SELECT mes, ventas,
       LAG(ventas, 12) OVER (ORDER BY mes)                                       AS ventas_anio_anterior,
       ROUND(100 * (ventas / NULLIF(LAG(ventas, 12) OVER (ORDER BY mes), 0) - 1), 1) AS crecimiento_pct,
       AVG(ventas) OVER (ORDER BY mes ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)  AS media_movil_3m
FROM  (SELECT date_trunc('month', fecha) AS mes, SUM(importe) AS ventas FROM ventas GROUP BY 1) m
ORDER  BY mes;
```

**Qué representa:** las operaciones analíticas habituales en SQL estándar: subtotales jerárquicos (`ROLLUP`) y comparaciones temporales con funciones de ventana. `date_trunc` es de PostgreSQL; en Oracle se usa `TRUNC(fecha, 'MM')`.

### 6.2 Tabla de hechos particionada con BRIN y paralelismo (PostgreSQL)

```sql
CREATE TABLE ventas (
  fecha       date          NOT NULL,
  tienda_id   int           NOT NULL,
  producto_id int           NOT NULL,
  cliente_id  bigint,
  unidades    int           NOT NULL,
  importe     numeric(12,2) NOT NULL
) PARTITION BY RANGE (fecha);

CREATE TABLE ventas_2026_12 PARTITION OF ventas FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
CREATE INDEX ON ventas USING brin (fecha);
CREATE INDEX ON ventas (producto_id);
ALTER TABLE ventas_2026_12 SET (parallel_workers = 8);

-- Usuario analítico con recursos propios
ALTER ROLE analista SET work_mem = '256MB';
ALTER ROLE analista SET max_parallel_workers_per_gather = 8;
ALTER ROLE analista SET statement_timeout = '15min';

EXPLAIN (ANALYZE, BUFFERS)
SELECT producto_id, SUM(importe) FROM ventas
WHERE  fecha >= '2026-12-01' AND fecha < '2026-12-16'
GROUP  BY producto_id ORDER BY 2 DESC LIMIT 20;
```

**Qué representa:** hechos particionados por mes (poda por fecha), un índice BRIN diminuto sobre la fecha (eficaz porque los datos se insertan en orden), paralelismo configurado y recursos específicos para el rol analítico, verificados con el plan real (particiones leídas, workers lanzados, *spills*).

### 6.3 Vista materializada con reescritura de consultas (Oracle)

```sql
CREATE MATERIALIZED VIEW LOG ON ventas WITH ROWID, SEQUENCE (fecha, producto_id, importe) INCLUDING NEW VALUES;

CREATE MATERIALIZED VIEW mv_ventas_mes_producto
  BUILD IMMEDIATE
  REFRESH FAST ON DEMAND
  ENABLE QUERY REWRITE
AS
SELECT TRUNC(fecha, 'MM') AS mes, producto_id,
       SUM(importe) AS importe, COUNT(importe) AS n_importe, COUNT(*) AS n
FROM   ventas
GROUP  BY TRUNC(fecha, 'MM'), producto_id;

-- Consulta escrita contra la tabla base: el optimizador puede usar la vista materializada
SELECT TRUNC(fecha, 'MM'), SUM(importe) FROM ventas GROUP BY TRUNC(fecha, 'MM');

EXEC DBMS_MVIEW.REFRESH('MV_VENTAS_MES_PRODUCTO', method => 'F');
```

**Qué representa:** un agregado mantenido incrementalmente (refresco rápido gracias al log de la vista materializada) que el optimizador usa de forma transparente para consultas que agregan a ese nivel o superior (reescritura). Los `COUNT` adicionales son necesarios para el refresco rápido de agregados. Requiere `QUERY_REWRITE_ENABLED = TRUE` (valor por defecto) y es una función de Enterprise Edition.

### 6.4 Índices bitmap y star transformation (Oracle)

```sql
CREATE BITMAP INDEX ventas_tienda_bix   ON ventas (tienda_id)   LOCAL;
CREATE BITMAP INDEX ventas_producto_bix ON ventas (producto_id) LOCAL;
CREATE BITMAP INDEX ventas_cliente_bix  ON ventas (cliente_id)  LOCAL;
ALTER SESSION SET star_transformation_enabled = TRUE;

SELECT p.categoria, t.region, SUM(v.importe)
FROM   ventas v
JOIN   productos p ON p.id = v.producto_id
JOIN   tiendas   t ON t.id = v.tienda_id
WHERE  p.categoria = 'Electrónica' AND t.region = 'Norte'
AND    v.fecha >= DATE '2026-01-01'
GROUP  BY p.categoria, t.region;
```

**Qué representa:** en una tabla de hechos de solo carga por lotes, los índices bitmap locales (por partición) sobre las claves ajenas permiten al optimizador filtrar primero las dimensiones y combinar los bitmaps de hechos antes de acceder a las filas (star transformation). No usar índices bitmap en tablas con DML concurrente (OLTP).

### 6.5 Database In-Memory (Oracle)

```sql
ALTER SYSTEM SET inmemory_size = 32G SCOPE = SPFILE;      -- requiere reinicio; opción con licencia
-- (tras reiniciar)
ALTER TABLE ventas INMEMORY MEMCOMPRESS FOR QUERY LOW PRIORITY HIGH;
ALTER TABLE ventas NO INMEMORY (cliente_id);               -- excluir columnas no analíticas

SELECT segment_name, populate_status, bytes_not_populated FROM v$im_segments;
```

**Qué representa:** la tabla se mantiene, además, en formato columnar comprimido en memoria, de modo que las consultas analíticas recorren columnas vectorizadas mientras el OLTP sigue usando el formato por filas (HTAP). Requiere la opción Database In-Memory (salvo el nivel base gratuito de tamaño limitado, según versión).

---

## 7. OLAP en PostgreSQL y Oracle

| Técnica | PostgreSQL | Oracle |
|---|---|---|
| Paralelismo | Consultas paralelas (un servidor) | Parallel Execution (incluido RAC, cola de sentencias) |
| Particionado | Declarativo (rango, lista, hash) | Partitioning (opción): rango, intervalo, lista, hash, compuesto, referencia |
| Columnar | Extensiones (Citus, TimescaleDB, pg_duckdb) | Database In-Memory, HCC (Exadata/Autonomous) |
| Vistas materializadas | Refresco completo, sin reescritura | Refresco rápido/incremental, **query rewrite** |
| Índices analíticos | BRIN, bitmap scans | Índices bitmap, star transformation, zone maps |
| Gestión de recursos | Parámetros por rol, réplicas | Resource Manager |
| Funciones SQL | Ventanas, GROUPING SETS, FILTER | Ventanas, ROLLUP/CUBE, PIVOT, MATCH_RECOGNIZE, funciones aproximadas |

---

## 8. Enfoque profesional DBA

- **Separar** las cargas analíticas de las transaccionales (réplicas, DW, recursos limitados).
- **Diseñar para el recorrido eficiente**: particionado por fecha, poda, paralelismo, compresión/columnar.
- **Agregados** precalculados para consultas frecuentes (vistas materializadas, tablas de agregados).
- **Índices adecuados** a la analítica (BRIN, bitmap) y no a la transaccional.
- **Estadísticas** tras cada carga; revisar planes reales.
- **Gestionar memoria y temporales** por usuario/rol analítico.
- **Conocer cuándo** PostgreSQL u Oracle son adecuados y cuándo conviene un motor analítico especializado.
- **Tener en cuenta las licencias** de las opciones analíticas de Oracle.

---

## 9. Consideraciones técnicas

- **`work_mem`** es por operación y por worker: riesgo de consumo excesivo de memoria.
- **Los índices bitmap** de Oracle no son aptos para DML concurrente.
- **Las vistas materializadas de PostgreSQL** se refrescan completas y no se usan automáticamente.
- **Las consultas analíticas en réplicas** pueden cancelarse por conflictos o retrasar la limpieza en el primario.
- **El paralelismo** compite con otras cargas por CPU y E/S.
- **Partitioning, In-Memory, Advanced Compression** son opciones de Oracle con licencia.
- **Las extensiones analíticas** de PostgreSQL tienen madurez y disponibilidad variables (especialmente en servicios gestionados).

---

## 10. Resumen conceptual

- **OLAP**: consultas analíticas sobre grandes volúmenes históricos (agregaciones, drill-down, slice/dice, comparaciones temporales), frente al OLTP transaccional.
- Modelos: **MOLAP**, **ROLAP**, **HOLAP**, motores **columnares/MPP**, **HTAP**.
- Técnicas: **almacenamiento columnar** y compresión, **paralelismo**, **particionado y poda**, **vistas materializadas** (con reescritura en Oracle), **índices bitmap/BRIN**, **star transformation**.
- SQL analítico: **ROLLUP/CUBE/GROUPING SETS**, **funciones de ventana**, PIVOT, funciones aproximadas.
- Operación: separación de cargas, memoria por rol, estadísticas tras cargas, planes reales, licencias.

---

## 11. Referencias y documentación

- [PostgreSQL — Parallel Query](https://www.postgresql.org/docs/current/parallel-query.html)
- [PostgreSQL — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [PostgreSQL — BRIN Indexes](https://www.postgresql.org/docs/current/brin.html)
- [PostgreSQL — Window Functions y GROUPING SETS](https://www.postgresql.org/docs/current/queries-table-expressions.html)
- [Oracle Database Data Warehousing Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/)
- [Oracle Database VLDB and Partitioning Guide 19c (Parallel Execution)](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database In-Memory Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/inmem/)
- [Citus — Columnar storage](https://docs.citusdata.com/)
- Kimball, R. y Ross, M. *The Data Warehouse Toolkit* (Wiley), 3.ª ed.

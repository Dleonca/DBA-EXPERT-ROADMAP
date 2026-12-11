# SQL tuning básico

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se presentan los fundamentos de la **optimización de sentencias SQL** (*SQL tuning*) como disciplina: el **método** (definir el problema, medir, localizar las sentencias que más consumen, entender por qué, corregir, verificar y prevenir regresiones); las **métricas** que importan (tiempo total frente a tiempo por ejecución, lecturas lógicas por fila, esperas); las **fuentes de información** de cada motor (en PostgreSQL, `pg_stat_statements`, `auto_explain`, `log_min_duration_statement`, `pg_stat_activity`; en Oracle, `V$SQL`/`V$SQLSTATS`, el modelo de tiempo, ASH, AWR y Statspack, SQL Monitor, trazas 10046 y `tkprof`, con atención a las **licencias**); el funcionamiento básico del **optimizador basado en costes**; los **índices** como herramienta principal de optimización (B-tree, índices compuestos y orden de columnas, índices de cobertura, parciales y de expresiones, y diferencias importantes entre motores como el tratamiento de los NULL); las **condiciones que impiden usar índices** (funciones sobre columnas, conversiones implícitas, comodines iniciales, intercalaciones); los **antipatrones** más frecuentes en el SQL de las aplicaciones (N+1, `SELECT *`, `OFFSET` grandes, `DISTINCT` para ocultar duplicados, funciones por fila); y las primeras nociones de **estabilidad de planes**. Las **estadísticas** del optimizador se estudian en [S13D2](S13D2_ESTADISTICAS.md) y la lectura detallada de los **planes de ejecución** en [S13D3](S13D3_PLANES_EJECUCION.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

La mayor parte de los problemas de rendimiento de una base de datos tienen su origen en **unas pocas sentencias SQL**: una consulta sin el índice adecuado que se ejecuta miles de veces por minuto, un informe que recorre una tabla de cientos de millones de filas, una pantalla que ejecuta 200 consultas donde bastaría una. Mejorar esas sentencias suele tener un efecto mucho mayor (y más barato) que añadir hardware o ajustar parámetros del servidor.

La **optimización de SQL** consiste en conseguir que una sentencia produzca el **mismo resultado** con **menos recursos** (CPU, lecturas, memoria, red, esperas) y, por tanto, en menos tiempo. Sus herramientas son:

- **Crear o modificar estructuras de acceso**: índices, particiones, vistas materializadas.
- **Proporcionar al optimizador información correcta**: estadísticas ([S13D2](S13D2_ESTADISTICAS.md)).
- **Reescribir la sentencia** para que el optimizador pueda usar mejores estrategias, o para que haga menos trabajo.
- **Cambiar la forma en que la aplicación usa la base**: menos llamadas, lotes, paginación eficiente ([S12D2](S12D2_CURSORES.md), [S12D5](S12D5_BULK_PROCESSING.md)).
- En último término, **influir en el plan** (indicaciones, perfiles, líneas base de planes).

Para el DBA, la optimización de SQL es una de las tareas más frecuentes y con más impacto. Exige método: actuar sin medir lleva a crear índices innecesarios, cambiar parámetros al azar y "arreglar" sentencias que no eran el problema.

---

## 2. Fundamentos y conceptos

### 2.1. El método

| Paso | Contenido |
| --- | --- |
| **1. Definir el problema** | ¿Qué es lento, para quién y desde cuándo? ¿Tiempo de respuesta de una operación, rendimiento global (transacciones por segundo), consumo de recursos? ¿Cuál es el objetivo? |
| **2. Medir** | Recoger datos objetivos: tiempos, ejecuciones, lecturas, esperas, antes de cambiar nada |
| **3. Localizar** | Identificar las sentencias que más contribuyen al problema (no las que "parecen" peores) |
| **4. Entender** | Analizar el plan de ejecución, las estimaciones frente a la realidad, las esperas; formular una hipótesis de la causa |
| **5. Corregir** | Aplicar el cambio de menor riesgo que ataque la causa (índice, estadísticas, reescritura, cambio en la aplicación) |
| **6. Verificar** | Medir de nuevo con el mismo criterio; comprobar que el resultado es idéntico y que no se perjudica a otras sentencias |
| **7. Prevenir** | Vigilancia continua, líneas base, pruebas de rendimiento, revisión del SQL nuevo |

Un principio esencial: **el objetivo se fija antes de empezar**. Optimizar sin un objetivo ("que vaya más rápido") no tiene final; con un objetivo ("el informe debe terminar en menos de 30 s", "la pantalla debe responder en 200 ms") se sabe cuándo parar.

### 2.2. Tiempo total frente a tiempo por ejecución

| Sentencia | Ejecuciones/hora | Tiempo medio | Tiempo total/hora |
| --- | --- | --- | --- |
| A: informe mensual | 1 | 40 s | 40 s |
| B: búsqueda de cliente | 180 000 | 15 ms | **2 700 s** |

La sentencia B parece rápida, pero consume **67 veces más** recursos que A. Las listas de "sentencias más lentas" (por tiempo medio) llevan a optimizar A; las listas por **tiempo total** (o por CPU, o por lecturas totales) señalan B, cuya mejora (por ejemplo, de 15 ms a 1 ms) libera mucha más capacidad del servidor.

Ambas perspectivas son válidas para problemas distintos:

- **Capacidad del sistema** (CPU saturada, demasiadas lecturas): ordenar por **total**.
- **Tiempo de respuesta** de una operación concreta (una pantalla, un proceso): analizar las sentencias de **esa** operación.

### 2.3. Métricas de una sentencia

| Métrica | Qué indica |
| --- | --- |
| Tiempo transcurrido (*elapsed*) | Lo que percibe el usuario |
| Tiempo de CPU | Trabajo de procesamiento; si es casi igual al transcurrido, la sentencia no espera, "trabaja" |
| Tiempo de espera (E/S, bloqueos, red) | Diferencia entre transcurrido y CPU; indica en qué se espera |
| **Lecturas lógicas** (bloques/páginas leídos, de caché o disco) | Cantidad de trabajo, independiente de la caché; la métrica más estable para comparar versiones de una sentencia |
| Lecturas físicas | Lecturas que fueron al disco (dependen del estado de la caché) |
| Filas devueltas o procesadas | Para calcular **lecturas por fila** |
| Ejecuciones | Frecuencia |
| Archivos temporales / *spill* | Ordenaciones o *hash* que no cupieron en memoria |
| Análisis (Oracle) | Coste de *parse* ([S12D2](S12D2_CURSORES.md), sección 3.4) |

La relación **lecturas lógicas por fila devuelta** es un indicador muy útil: una búsqueda por clave que devuelve una fila debería leer unas pocas páginas o bloques (3–5); si lee 50 000, hay un problema de acceso, aunque el tiempo actual sea aceptable porque los datos están en caché.

### 2.4. El optimizador basado en costes

Ambos motores usan un **optimizador basado en costes** (CBO):

1. Genera planes alternativos: métodos de acceso (recorrido completo, índice), órdenes de unión, métodos de unión (bucles anidados, *hash*, *merge*), transformaciones de la consulta.
2. Estima, para cada operación, el **número de filas** (cardinalidad) a partir de las **estadísticas** y de supuestos.
3. Calcula un **coste** (unidades abstractas que modelan E/S y CPU) para cada plan.
4. Elige el plan de **menor coste estimado**.

Consecuencia fundamental: el optimizador es tan bueno como sus **estimaciones de cardinalidad**. La mayoría de los planes malos se deben a estimaciones erróneas (estadísticas ausentes u obsoletas, columnas correlacionadas, datos sesgados, predicados que el optimizador no puede estimar), no a defectos del optimizador. Por eso la comparación entre **filas estimadas y filas reales** en el plan es la herramienta de diagnóstico central ([S13D3](S13D3_PLANES_EJECUCION.md)).

### 2.5. Índices B-tree: lo esencial para optimizar

El **índice B-tree** es la estructura de acceso por defecto en ambos motores: un árbol ordenado por la clave que permite localizar un valor o un **rango** leyendo unas pocas páginas, y devolver filas **en el orden** de la clave.

| Concepto | Detalle |
| --- | --- |
| **Selectividad** | Fracción de filas que cumplen el predicado. Un índice es útil cuando el predicado selecciona **pocas** filas (o cuando se necesita el orden, o cuando el índice cubre la consulta). Para predicados poco selectivos, el recorrido completo de la tabla suele ser más barato que miles de accesos aleatorios |
| **Índice compuesto** | Varias columnas: el orden importa. El índice `(a, b, c)` sirve para predicados sobre `a`, `a y b`, `a, b y c`; **no** (eficientemente) para `b` o `c` solos (Oracle puede usar un *index skip scan* si `a` tiene pocos valores distintos; PostgreSQL 18 introduce también el *skip scan* en B-tree) |
| Orden de las columnas | Primero las columnas con predicados de **igualdad**, después la de **rango** (`fecha >= ...`) o de ordenación; las columnas tras un rango no acotan la búsqueda |
| **Índice de cobertura** | Contiene todas las columnas que necesita la consulta: se responde **sin acceder a la tabla** (*index-only scan* en PostgreSQL, que además requiere el mapa de visibilidad al día; [S11D3](S11D3_MVCC.md), sección 4.6). En PostgreSQL, `INCLUDE (col)` añade columnas que no forman parte de la clave (11+) |
| **Índice de expresión / basado en funciones** | Indexa el resultado de una expresión (`lower(email)`, `trunc(fecha)`); la consulta debe usar **la misma expresión** |
| **Índice parcial** (PostgreSQL) | Indexa solo las filas que cumplen una condición (`WHERE estado = 'PENDIENTE'`): pequeño y muy eficaz para subconjuntos consultados con frecuencia |
| Coste de los índices | Cada índice ralentiza `INSERT`, `UPDATE` (salvo HOT en PostgreSQL) y `DELETE`, ocupa espacio, y se debe mantener; los índices **no usados** son coste sin beneficio |

### 2.6. Diferencias de índices entre motores relevantes para la optimización

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| **Valores NULL** en B-tree | **Se indexan**: `WHERE col IS NULL` puede usar el índice | Las entradas cuyas columnas de clave son **todas NULL no se indexan**: `WHERE col IS NULL` no puede usar un índice de una sola columna (técnica: índice compuesto con una constante, `(col, 0)`) |
| Índices parciales | Nativos (`WHERE`) | No nativos; se emulan con índices basados en funciones que devuelven NULL para las filas excluidas (`CASE WHEN estado = 'P' THEN id END`) |
| Columnas incluidas | `INCLUDE` | No hay `INCLUDE`; se añaden columnas a la clave |
| Tabla organizada por índice | No (las tablas son *heap*; `CLUSTER` reordena una vez) | **IOT** (*index-organized tables*) |
| Otros tipos | GIN (arreglos, JSON, texto completo), GiST, SP-GiST, BRIN (rangos de bloques), *hash* | Bitmap (almacenes de datos, poca concurrencia de escritura), dominio (Oracle Text), índices de *hash* de clúster, índices de JSON y búsqueda |
| Búsqueda por prefijo con `LIKE 'abc%'` | Con intercalaciones distintas de `C`, requiere un índice con `text_pattern_ops`/`varchar_pattern_ops` (o intercalación `C`) | Usa el índice normal (según la configuración lingüística `NLS_SORT`/`NLS_COMP`) |
| Creación sin bloquear escrituras | `CREATE INDEX CONCURRENTLY` | `CREATE INDEX ... ONLINE` |
| Índices invisibles | No nativo (extensión `hypopg` para índices hipotéticos) | `INVISIBLE`: el optimizador lo ignora salvo `OPTIMIZER_USE_INVISIBLE_INDEXES`; útil para probar el efecto de eliminarlo |

### 2.7. Predicados que impiden usar índices (*sargabilidad*)

Un predicado es **sargable** (*Search ARGument-able*) si el optimizador puede usarlo para acotar un recorrido de índice. Casos frecuentes que lo impiden:

| Patrón | Ejemplo | Alternativa |
| --- | --- | --- |
| **Función sobre la columna** | `WHERE upper(email) = 'X'`, `WHERE trunc(fecha) = DATE '2026-12-11'`, `WHERE date_trunc('day', fecha) = ...` | Índice de expresión, o reescribir como rango: `fecha >= DATE '2026-12-11' AND fecha < DATE '2026-12-12'` |
| **Operación aritmética sobre la columna** | `WHERE total * 1.19 > 1000` | `WHERE total > 1000 / 1.19` |
| **Conversión implícita de la columna** | Oracle: columna `VARCHAR2` comparada con un número (`WHERE codigo = 12345` → `TO_NUMBER(codigo) = 12345`); PostgreSQL: columna `integer` comparada con un parámetro `numeric` (la columna se convierte a `numeric`) | Comparar con el **mismo tipo**; revisar los tipos de los parámetros enviados por la aplicación |
| **Comodín inicial** | `WHERE nombre LIKE '%perez%'` | Índices de trigramas (`pg_trgm` con GIN/GiST) en PostgreSQL; Oracle Text; diseño de la búsqueda |
| **`OR` entre columnas distintas** | `WHERE cliente_id = :x OR vendedor_id = :x` | Índices en ambas columnas (combinación por *bitmap* en PostgreSQL; *OR expansion* en Oracle) o `UNION ALL` |
| **Negaciones** | `WHERE estado <> 'CERRADO'` | Suelen ser poco selectivas; si el complemento es pequeño, predicado positivo (`estado IN ('ABIERTO','PENDIENTE')`) o índice parcial |
| **Columna dentro de una expresión con otras columnas** | `WHERE fecha_fin - fecha_inicio > 30` | Columna calculada indexada o índice de expresión |
| **Intercalación o tipo de comparación distintos** | Comparaciones lingüísticas en Oracle (`NLS_COMP=LINGUISTIC`) o intercalaciones distintas en PostgreSQL | Índices creados con la misma intercalación |

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: fuentes de información

| Fuente | Contenido | Configuración |
| --- | --- | --- |
| **`pg_stat_statements`** | Estadísticas **acumuladas por sentencia normalizada** (constantes sustituidas por `$n`): llamadas, tiempo total/medio/máximo de ejecución y de planificación, filas, bloques compartidos leídos en caché y en disco, bloques temporales, WAL generado, tiempos de E/S (con `track_io_timing`) | Extensión; `shared_preload_libraries = 'pg_stat_statements'`, `CREATE EXTENSION`; `pg_stat_statements.track = top` o `all` |
| **`auto_explain`** | Registra en el log el **plan** de las sentencias que superan un tiempo, opcionalmente con tiempos reales y búferes | `auto_explain.log_min_duration`, `log_analyze`, `log_buffers`, `log_nested_statements` (el análisis tiene coste: usar con medida) |
| `log_min_duration_statement` | Registra el texto y la duración de las sentencias lentas | Parámetro del servidor (por ejemplo, 500 ms) |
| `pg_stat_activity` | Sentencias en curso, estado y **eventos de espera** | — |
| `EXPLAIN (ANALYZE, BUFFERS)` | Plan con tiempos y filas reales y bloques leídos de una ejecución | Manual ([S13D3](S13D3_PLANES_EJECUCION.md)) |
| `pg_stat_user_tables`, `pg_stat_user_indexes` | Recorridos secuenciales frente a por índice por tabla; uso de cada índice | — |
| `pg_stat_io` (16+), `pg_statio_*` | E/S por tipo de proceso y objeto | — |
| Extensiones de muestreo | `pg_wait_sampling`, `pg_stat_kcache`, `pg_qualstats` (predicados usados), `hypopg` (índices hipotéticos) | Instalación adicional |

PostgreSQL no tiene un repositorio histórico integrado: las estadísticas de `pg_stat_statements` son acumuladas desde el último reinicio de contadores, y el histórico se construye **tomando instantáneas** periódicas (con herramientas de monitoreo o tablas propias; [S6D2](S6D2_FUNCIONES_ANALITICAS.md)).

### 3.2. Oracle: fuentes de información

| Fuente | Contenido | Licencia |
| --- | --- | --- |
| **`V$SQL`**, `V$SQLAREA`, **`V$SQLSTATS`** | Estadísticas por cursor en memoria: ejecuciones, tiempo transcurrido y de CPU (microsegundos), `BUFFER_GETS`, `DISK_READS`, `ROWS_PROCESSED`, tiempos de espera por clase (`USER_IO_WAIT_TIME`, `CONCURRENCY_WAIT_TIME`...) | Incluido |
| **Modelo de tiempo** (`V$SYS_TIME_MODEL`, `V$SESS_TIME_MODEL`) | *DB time* (tiempo total de las sesiones en la base) y su desglose: CPU de base de datos, ejecución de SQL, análisis, PL/SQL | Incluido |
| Eventos de espera (`V$SYSTEM_EVENT`, `V$SESSION_EVENT`, `V$SESSION`) | En qué esperan las sesiones | Incluido |
| **ASH** (`V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_ACTIVE_SESS_HISTORY`) | Muestra cada segundo de las sesiones activas: sentencia, línea del plan, espera, objeto | **Diagnostics Pack** |
| **AWR** (`DBA_HIST_*`, informes `awrrpt.sql`, ADDM) | Instantáneas periódicas (por defecto cada hora, 8 días de retención) de las estadísticas del sistema y del SQL | **Diagnostics Pack** |
| **Statspack** | Alternativa gratuita a AWR (instantáneas e informes) | Incluido |
| **SQL Monitor** (`V$SQL_MONITOR`, `DBMS_SQL_MONITOR`/`DBMS_SQLTUNE.REPORT_SQL_MONITOR`) | Seguimiento en tiempo real de sentencias largas (por defecto, las que consumen más de 5 segundos de CPU o E/S, y todas las paralelas): tiempo y filas por línea del plan | **Tuning Pack** |
| `DBMS_XPLAN.DISPLAY_CURSOR` con `ALLSTATS LAST` | Plan con filas y lecturas reales por operación, si se recogieron estadísticas de ejecución (indicación `GATHER_PLAN_STATISTICS` o `STATISTICS_LEVEL = ALL`) | Incluido |
| **Traza 10046** + `tkprof` | Traza detallada de una sesión: cada análisis, ejecución, obtención y espera, con variables de enlace | Incluido |
| SQL Tuning Advisor, SQL Access Advisor | Recomendaciones automáticas (perfiles, índices, reescrituras) | **Tuning Pack** |

Las vistas `DBA_HIST_*`, ASH, ADDM, SQL Monitor y los asesores están sujetos a licencias adicionales de Enterprise Edition; consultarlas sin licencia constituye uso. El DBA debe conocer qué tiene licenciado su organización (el parámetro `CONTROL_MANAGEMENT_PACK_ACCESS` refleja la configuración) y, en su ausencia, trabajar con las vistas `V$`, Statspack y las trazas.

### 3.3. El análisis basado en el tiempo y las esperas

Ambos motores permiten un enfoque de **análisis del tiempo de respuesta**: el tiempo de una sentencia (o de la base) se descompone en **CPU** y **esperas**, y se actúa sobre el componente dominante:

| Componente dominante | Posible causa | Línea de acción |
| --- | --- | --- |
| CPU | Muchas lecturas lógicas (planes ineficientes), funciones costosas, análisis excesivos | Mejorar el plan (índices, estadísticas), reducir ejecuciones |
| E/S de lectura (`DataFileRead` en PostgreSQL; `db file sequential read` / `db file scattered read` en Oracle) | Lecturas físicas por recorridos grandes o índices poco eficientes | Mejorar el acceso; memoria de caché; almacenamiento |
| E/S temporal | Ordenaciones o *hash* que no caben en memoria | `work_mem` (PostgreSQL), PGA (Oracle), reducir las filas antes de ordenar |
| Bloqueos | Contención entre transacciones ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) | Diseño de transacciones |
| Red / cliente (`ClientRead`; `SQL*Net message from client`) | Viajes de ida y vuelta, aplicación lenta procesando | Lotes, tamaño de *fetch*, menos llamadas |
| Confirmaciones (`WALSync`; `log file sync`) | Latencia del registro de transacciones ([S11D1](S11D1_TRANSACCIONES.md)) | Agrupar confirmaciones, almacenamiento |

### 3.4. Estabilidad de los planes

El plan de una sentencia puede **cambiar** sin que cambie la sentencia: nuevas estadísticas, otros valores de los parámetros, actualización de versión, cambios de parámetros del optimizador, nuevos índices. Un cambio a peor es una **regresión de plan**, una de las causas más frecuentes de incidentes "repentinos".

| Mecanismo | PostgreSQL | Oracle |
| --- | --- | --- |
| Fijar o guiar el plan | No hay indicaciones en el núcleo; extensión `pg_hint_plan`; parámetros de sesión `enable_*` (para diagnóstico) | **Indicaciones** (*hints*) en la sentencia; **SQL Plan Management** (líneas base de planes: solo se usan planes aceptados); **perfiles SQL** (Tuning Pack); **parches SQL** (`DBMS_SQLDIAG`) para añadir indicaciones sin cambiar la aplicación |
| Planes en caché y valores de los parámetros | Planes personalizados frente a genéricos (`plan_cache_mode`; [S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 3.3) | *Bind peeking*, compartición adaptativa de cursores |
| Regresiones por actualización | Probar con la carga real antes de actualizar | SQL Performance Analyzer (Real Application Testing), líneas base capturadas antes de la actualización |

Estos mecanismos son remedios; la base de la estabilidad son **estadísticas representativas** y sentencias bien escritas que no dependan de un equilibrio frágil del optimizador.

---

## 4. Funcionamiento interno

### 4.1. Por qué un índice no siempre se usa

El optimizador compara el coste estimado del acceso por índice con el del recorrido completo:

```text
coste por índice   ≈ niveles del árbol + hojas leídas + (filas seleccionadas × coste de ir a la tabla)
coste del recorrido ≈ páginas de la tabla × coste de lectura secuencial (más barata por página que la aleatoria)
```

- Si el predicado selecciona el 30 % de las filas, ir a la tabla por cada fila (accesos **aleatorios**) puede costar más que leer la tabla entera **secuencialmente**. El recorrido completo es entonces la elección **correcta**, no un fallo.
- La **correlación** entre el orden del índice y el orden físico de la tabla (`correlation` en `pg_stats`; *clustering factor* en Oracle) determina cuántas páginas distintas de la tabla hay que visitar: con buena correlación, las filas consecutivas del índice están en las mismas páginas.
- Si la estimación de filas es **errónea** (el optimizador cree que el predicado selecciona 10 filas y en realidad son 2 millones, o al revés), la elección será errónea: el problema está en las estadísticas o en el predicado, no en el índice.
- Si el predicado no es **sargable** (sección 2.7), el índice no es utilizable aunque exista.

### 4.2. Del síntoma a la causa: casos típicos

| Síntoma | Causa frecuente | Comprobación |
| --- | --- | --- |
| Una sentencia frecuente con muchas lecturas por fila | Falta un índice o no es utilizable (función, conversión) | Plan: recorrido completo o índice con filtro posterior que descarta muchas filas |
| Sentencia que antes iba bien y de repente va mal | Cambio de plan (estadísticas nuevas, valores sesgados, plan genérico) | Comparar planes antiguos y actuales (AWR `DBA_HIST_SQL_PLAN`; `auto_explain` en los logs) |
| Tiempo alto con pocas lecturas | Esperas: bloqueos, red, confirmaciones | Eventos de espera |
| Ordenaciones o *hash* en disco | Memoria de trabajo insuficiente para el volumen, o volumen innecesario | Bloques temporales en `pg_stat_statements`; *spill* en SQL Monitor/`V$SQL_WORKAREA` |
| Muchas ejecuciones de la misma sentencia por petición | Patrón N+1 en la aplicación | `pg_stat_statements.calls` frente a peticiones de la aplicación; trazas |
| Planificación costosa | Sentencias muy complejas o sin reutilización (literales) | `total_plan_time` (con `pg_stat_statements.track_planning`); análisis completos en Oracle |

### 4.3. El patrón N+1

Una aplicación (a menudo a través de un ORM) carga una lista y, para **cada** elemento, ejecuta otra consulta:

```text
SELECT * FROM pedido WHERE cliente_id = 4711;              -- 1 consulta: 200 pedidos
SELECT * FROM linea_pedido WHERE pedido_id = 1001;         -- 200 consultas, una por pedido
SELECT * FROM linea_pedido WHERE pedido_id = 1002;
...
```

Cada consulta individual es rápida (milisegundos) y ninguna aparece como "lenta", pero la pantalla tarda segundos por la suma de viajes de red y ejecuciones. Se detecta por la **frecuencia** (`calls` desproporcionado) y se corrige con una unión o una consulta con `IN`/`= ANY` que traiga todas las líneas de una vez (las opciones de carga anticipada de los ORM: *eager loading*, *batch fetching*).

---

## 5. Conceptos técnicos importantes

### 5.1. Antipatrones frecuentes en el SQL de las aplicaciones

| Antipatrón | Problema | Alternativa |
| --- | --- | --- |
| `SELECT *` | Transfiere columnas innecesarias (incluidos LOB), impide índices de cobertura, rompe con cambios de esquema | Solo las columnas necesarias |
| N+1 | Miles de ejecuciones y viajes | Uniones, `IN`, carga anticipada |
| `OFFSET` grandes para paginar | Coste creciente por página | Paginación por clave ([S12D2](S12D2_CURSORES.md), sección 4.4) |
| `DISTINCT` para eliminar duplicados de una unión mal planteada | Trabajo de ordenación o *hash* sobre resultados inflados | Corregir la unión (`EXISTS` en lugar de `JOIN` cuando solo se comprueba la existencia; [S5D3](S5D3_EXISTS_OPERADORES.md)) |
| `UNION` cuando basta `UNION ALL` | Eliminación de duplicados innecesaria | `UNION ALL` |
| `COUNT(*)` para comprobar si existe algo | Cuenta todas las filas | `EXISTS` o `LIMIT 1` / `FETCH FIRST 1 ROW ONLY` |
| Funciones definidas por el usuario por fila en consultas grandes | Cambios de contexto, caja negra para el optimizador | Expresiones SQL, funciones integrables ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), [S8D3](S8D3_PROCEDURES_FUNCTIONS.md)) |
| Subconsultas escalares correlacionadas en `SELECT` sobre muchas filas | Una ejecución por fila (si el optimizador no las transforma) | Uniones o agregaciones previas |
| `NOT IN` con subconsultas que pueden devolver NULL | Resultados incorrectos y planes peores | `NOT EXISTS` ([S5D3](S5D3_EXISTS_OPERADORES.md)) |
| Tipos de los parámetros distintos de los de las columnas | Conversiones implícitas que anulan índices | Tipos coherentes en la aplicación |
| Literales en lugar de parámetros | Análisis repetidos (Oracle), planes no reutilizados | Variables de enlace ([S12D3](S12D3_SQL_DINAMICO.md)) |
| Filtrar en la aplicación lo que podría filtrar la base | Transferencia de datos innecesaria | Predicados en SQL |
| Ordenar en la base lo que no se necesita ordenado | Ordenaciones costosas | `ORDER BY` solo si es necesario |

### 5.2. Diseño de índices: criterios

| Criterio | Aplicación |
| --- | --- |
| Partir de las **consultas**, no de las tablas | Un índice se justifica por las sentencias que lo usan y su frecuencia |
| Cubrir varias consultas con un índice compuesto | `(cliente_id, fecha)` sirve a "pedidos del cliente" y a "pedidos del cliente por fecha" |
| Columnas de igualdad primero, rango después | `(estado, fecha)` para `estado = 'P' AND fecha > ...` |
| Indexar las **claves foráneas** usadas en uniones y borrados | [S11D5](S11D5_LOCKS_DEADLOCKS.md), sección 3.4 |
| Evitar índices redundantes | `(a)` es redundante si existe `(a, b)` (salvo casos de tamaño o unicidad) |
| Eliminar índices no usados | Revisar `pg_stat_user_indexes.idx_scan` (tras un periodo representativo, incluido el cierre de mes); en Oracle, `DBA_INDEX_USAGE` (12.2+) o la monitorización de uso; hacer el índice **invisible** antes de eliminarlo |
| Considerar el coste en escrituras | Tablas con muchas inserciones o actualizaciones: pocos índices bien elegidos |
| Índices parciales y de expresión | Para subconjuntos y predicados con expresiones |

### 5.3. Herramientas para probar hipótesis

| Herramienta | Uso |
| --- | --- |
| `EXPLAIN` (sin ejecutar) | Ver qué plan elegiría el optimizador |
| `EXPLAIN (ANALYZE, BUFFERS)` / `DISPLAY_CURSOR` con `ALLSTATS LAST` | Comparar estimaciones con la realidad en una ejecución |
| Índices hipotéticos (`hypopg`) / índices invisibles (Oracle) | Comprobar si un índice se usaría antes de crearlo, o el efecto de quitarlo |
| Parámetros de sesión de diagnóstico (`SET enable_seqscan = off`, `SET enable_nestloop = off`) | Forzar otra estrategia para comparar costes y tiempos (nunca como solución permanente en el servidor) |
| Indicaciones en Oracle (`/*+ INDEX(t idx) */`, `/*+ FULL(t) */`, `/*+ LEADING(...) */`) | Comparar planes alternativos |
| Entornos de prueba con datos representativos | Los planes dependen del volumen y la distribución: probar con datos "de juguete" no sirve |

Importante: en las pruebas, la **caché** distorsiona los tiempos (la segunda ejecución es más rápida porque los datos ya están en memoria). Comparar **lecturas lógicas** y ejecutar varias veces, o considerar explícitamente el escenario de caché fría.

### 5.4. Lo que no es optimización de SQL

| Medida | Por qué no sustituye a la optimización |
| --- | --- |
| Aumentar la memoria de caché | Esconde lecturas lógicas excesivas: la CPU sigue gastándose |
| Más CPU o discos más rápidos | Escala linealmente un problema que suele ser de órdenes de magnitud |
| Cambiar parámetros globales del optimizador | Afecta a **todas** las sentencias; arregla una y estropea otras |
| Indicaciones en todas partes | Planes congelados que no se adaptan a la evolución de los datos |
| Crear un índice por cada consulta lenta | Sobrecarga en las escrituras, índices redundantes |

---

## 6. Ejemplos ilustrativos

### 6.1. Sentencias que más tiempo consumen (PostgreSQL)

```sql
SELECT queryid,
       calls,
       round(total_exec_time::numeric / 1000, 1)                   AS total_s,
       round(mean_exec_time::numeric, 2)                           AS media_ms,
       round(100 * total_exec_time / sum(total_exec_time) OVER (), 1) AS pct_total,
       rows,
       round((shared_blks_hit + shared_blks_read)::numeric / NULLIF(rows, 0), 1) AS bloques_por_fila,
       temp_blks_written,
       left(query, 80)                                             AS consulta
FROM   pg_stat_statements
WHERE  dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER  BY total_exec_time DESC
LIMIT  10;
```

```text
 queryid  | calls   | total_s | media_ms | pct_total | rows    | bloques_por_fila | temp | consulta
----------+---------+---------+----------+-----------+---------+------------------+------+----------------------------------
 -7215... | 2104332 |  3150.2 |     1.50 |      38.4 | 2104332 |            412.7 |    0 | SELECT ... FROM cliente WHERE lower(email) = $1
  4410... |     184 |   920.6 |  5003.10 |      11.2 |    1840 |          95211.0 | 8412 | SELECT ... FROM pedido p JOIN ... ORDER BY ...
```

Resultado ilustrativo: la primera sentencia, con una media de 1,5 ms, es la que más tiempo total consume y lee unos 400 bloques por fila para devolver una sola fila: probablemente un predicado con `lower(email)` sin índice de expresión. La segunda es lenta por ejecución y usa disco temporal.

### 6.2. Sentencias que más tiempo consumen (Oracle)

```sql
SELECT sql_id,
       executions,
       ROUND(elapsed_time / 1e6, 1)                         AS total_s,
       ROUND(elapsed_time / NULLIF(executions, 0) / 1000, 2) AS media_ms,
       ROUND(cpu_time / NULLIF(elapsed_time, 0) * 100)       AS pct_cpu,
       buffer_gets,
       ROUND(buffer_gets / NULLIF(rows_processed, 0), 1)     AS lecturas_por_fila,
       SUBSTR(sql_text, 1, 80)                               AS texto
FROM   v$sqlstats
ORDER  BY elapsed_time DESC
FETCH FIRST 10 ROWS ONLY;
```

```sql
-- Plan real de la última ejecución, con filas estimadas y reales por operación
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('&sql_id', NULL, 'ALLSTATS LAST'));
```

`V$SQLSTATS` refleja las sentencias en memoria (shared pool); para periodos pasados se usa AWR (con licencia) o Statspack.

### 6.3. Función sobre la columna e índice de expresión

```sql
-- Antes: recorrido de toda la tabla por cada búsqueda
EXPLAIN SELECT cliente_id, nombre FROM cliente WHERE lower(email) = 'ana@ejemplo.com';
--  Seq Scan on cliente  (cost=0.00..48211.00 rows=12000 width=40)
--    Filter: (lower((email)::text) = 'ana@ejemplo.com'::text)

CREATE INDEX CONCURRENTLY cliente_email_lower_idx ON cliente (lower(email));
ANALYZE cliente;      -- recopila estadísticas de la expresión indexada

EXPLAIN SELECT cliente_id, nombre FROM cliente WHERE lower(email) = 'ana@ejemplo.com';
--  Index Scan using cliente_email_lower_idx on cliente  (cost=0.43..8.45 rows=1 width=40)
--    Index Cond: (lower((email)::text) = 'ana@ejemplo.com'::text)
```

```sql
-- Oracle: índice basado en funciones con la misma expresión
CREATE INDEX cliente_email_upper_ix ON cliente (UPPER(email)) ONLINE;
SELECT cliente_id, nombre FROM cliente WHERE UPPER(email) = 'ANA@EJEMPLO.COM';
```

Planes ilustrativos. Tras crear un índice de expresión en PostgreSQL, `ANALYZE` recopila estadísticas sobre la expresión, lo que también mejora la estimación de filas (de 12 000 a 1 en el ejemplo).

### 6.4. Rango en lugar de función sobre fechas

```sql
-- No sargable: la función sobre la columna impide usar el índice de fecha
SELECT count(*) FROM pedido WHERE date_trunc('day', fecha) = DATE '2026-12-11';   -- PostgreSQL
SELECT COUNT(*) FROM pedido WHERE TRUNC(fecha) = DATE '2026-12-11';                -- Oracle

-- Sargable: rango semiabierto sobre la columna
SELECT count(*) FROM pedido WHERE fecha >= DATE '2026-12-11' AND fecha < DATE '2026-12-12';
```

El rango semiabierto (`>=` inicio, `<` día siguiente) es correcto para columnas con hora, sin depender de la precisión de las fracciones de segundo.

### 6.5. Conversión implícita

```sql
-- Oracle: CODIGO es VARCHAR2 e indexado; la aplicación envía un número
SELECT * FROM producto WHERE codigo = 501344;
-- Plan: TABLE ACCESS FULL; filtro: TO_NUMBER("CODIGO")=501344   ← la columna se convierte; además puede fallar con ORA-01722
SELECT * FROM producto WHERE codigo = '501344';
-- Plan: INDEX UNIQUE SCAN
```

```sql
-- PostgreSQL: cantidad es integer e indexada; el parámetro llega como numeric
EXPLAIN SELECT * FROM stock WHERE cantidad = 10::numeric;
--  Seq Scan on stock   Filter: ((cantidad)::numeric = '10'::numeric)
EXPLAIN SELECT * FROM stock WHERE cantidad = 10;
--  Index Scan using stock_cantidad_idx on stock   Index Cond: (cantidad = 10)
```

La sección de predicados del plan revela las conversiones (`TO_NUMBER(...)`, `::numeric`) aplicadas a la **columna**.

### 6.6. Orden de las columnas de un índice compuesto

```sql
-- Consulta frecuente
SELECT pedido_id, total FROM pedido
WHERE  cliente_id = :c AND estado = 'PENDIENTE' AND fecha >= :desde
ORDER  BY fecha;

-- Índice adecuado: igualdades primero, rango y orden después; total incluido para cubrir la consulta
CREATE INDEX pedido_cli_est_fecha_idx ON pedido (cliente_id, estado, fecha) INCLUDE (total);   -- PostgreSQL
CREATE INDEX pedido_cli_est_fecha_ix  ON pedido (cliente_id, estado, fecha, total);            -- Oracle
```

Con `(fecha, cliente_id, estado)`, el índice tendría que recorrer todas las entradas desde `:desde` para todos los clientes; con el orden propuesto, salta directamente a las entradas del cliente y estado, ya ordenadas por fecha (sin ordenación adicional).

### 6.7. `IS NULL` e índices en Oracle

```sql
-- Oracle no indexa las entradas con todas las columnas de clave a NULL
CREATE INDEX pedido_fecha_envio_ix ON pedido (fecha_envio);
SELECT * FROM pedido WHERE fecha_envio IS NULL;          -- no puede usar el índice: TABLE ACCESS FULL

-- Alternativas
CREATE INDEX pedido_fecha_envio_ix2 ON pedido (fecha_envio, 0);                                 -- todas las filas indexadas
CREATE INDEX pedido_pend_envio_ix   ON pedido (CASE WHEN fecha_envio IS NULL THEN pedido_id END); -- "índice parcial"
SELECT * FROM pedido WHERE (CASE WHEN fecha_envio IS NULL THEN pedido_id END) IS NOT NULL;
```

```sql
-- PostgreSQL: los NULL se indexan; y un índice parcial es aún mejor si los pendientes son pocos
CREATE INDEX pedido_pend_envio_idx ON pedido (pedido_id) WHERE fecha_envio IS NULL;
SELECT * FROM pedido WHERE fecha_envio IS NULL;
```

### 6.8. Índices no usados

```sql
-- PostgreSQL: índices sin recorridos desde el último reinicio de estadísticas (excluye únicos y de clave primaria)
SELECT s.schemaname, s.relname AS tabla, s.indexrelname AS indice,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS tamano, s.idx_scan
FROM   pg_stat_user_indexes s
JOIN   pg_index i ON i.indexrelid = s.indexrelid
WHERE  s.idx_scan = 0 AND NOT i.indisunique
ORDER  BY pg_relation_size(s.indexrelid) DESC;
```

```sql
-- Oracle 12.2+: uso de índices registrado por la base
SELECT owner, name AS indice, total_access_count, total_exec_count, last_used
FROM   dba_index_usage
WHERE  owner = 'VENTAS'
ORDER  BY total_access_count;

-- Probar la eliminación sin eliminar: hacerlo invisible y observar
ALTER INDEX ventas.pedido_obsoleto_ix INVISIBLE;
```

Antes de eliminar un índice "no usado", comprobar que el periodo observado incluye todos los procesos (cierres mensuales, informes anuales) y que no se usa en réplicas (en PostgreSQL, las estadísticas de uso de las réplicas son locales a cada réplica).

### 6.9. Patrón N+1 y su corrección

```sql
-- N+1: una consulta por pedido
SELECT * FROM linea_pedido WHERE pedido_id = $1;       -- ejecutada 200 veces por pantalla

-- Corrección: todas las líneas de los pedidos en una consulta
SELECT * FROM linea_pedido WHERE pedido_id = ANY ($1::bigint[]);              -- PostgreSQL, un arreglo de ids
SELECT l.* FROM linea_pedido l JOIN pedido p ON p.pedido_id = l.pedido_id
WHERE  p.cliente_id = :cliente AND p.fecha >= :desde;                         -- o una unión
```

### 6.10. Traza de una sesión en Oracle

```sql
-- Activar la traza con esperas y variables de enlace para una sesión concreta
EXEC DBMS_MONITOR.SESSION_TRACE_ENABLE(session_id => 412, serial_num => 33107, waits => TRUE, binds => TRUE);
-- ... la aplicación ejecuta la operación lenta ...
EXEC DBMS_MONITOR.SESSION_TRACE_DISABLE(session_id => 412, serial_num => 33107);
```

```bash
# Localizar el archivo de traza (V$DIAG_INFO, 'Default Trace File' de la sesión) y resumirlo
tkprof ERP_ora_18233.trc informe.txt sort=exeela,fchela sys=no
```

`tkprof` agrupa por sentencia el número de análisis, ejecuciones y obtenciones, la CPU, el tiempo transcurrido, las lecturas y las esperas, y muestra el plan con las filas reales: una visión completa de lo que hizo la sesión, sin licencias adicionales.

### 6.11. Registro automático de planes lentos (PostgreSQL)

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,auto_explain'
pg_stat_statements.track = top
track_io_timing = on
log_min_duration_statement = 1000          # registrar sentencias de más de 1 s
auto_explain.log_min_duration = 2000       # y el plan de las de más de 2 s
auto_explain.log_analyze = on              # tiempos y filas reales (coste adicional en todas las sentencias)
auto_explain.log_buffers = on
auto_explain.log_timing = off              # reduce el coste de log_analyze
auto_explain.sample_rate = 0.1             # solo el 10 % de las sentencias, para limitar la sobrecarga
```

Con esta configuración, cuando una sentencia "de repente" va mal, su plan real queda en el log para compararlo con el de antes.

---

## 7. Enfoque profesional DBA

- **Trabajar con método**: objetivo definido, medición antes y después, hipótesis basadas en datos, un cambio cada vez, verificación del resultado y del impacto en otras sentencias.
- **Mantener la instrumentación activa**: `pg_stat_statements`, `log_min_duration_statement`, `auto_explain` con muestreo y `track_io_timing` en PostgreSQL; vistas `V$`, AWR/ASH (si hay licencia) o Statspack, y trazas en Oracle; instantáneas periódicas para tener histórico.
- **Priorizar por tiempo total** para la capacidad del sistema y por operación para los tiempos de respuesta; usar las lecturas por fila como indicador de eficiencia.
- **Diseñar índices a partir de las consultas**: compuestos en el orden correcto, de cobertura, parciales y de expresión; indexar las claves foráneas; eliminar los redundantes y no usados (tras un periodo representativo y con índices invisibles en Oracle).
- **Detectar predicados no sargables y conversiones implícitas** en los planes y corregirlos en el SQL o en la aplicación.
- **Identificar antipatrones de la aplicación** (N+1, `SELECT *`, `OFFSET`, literales) y colaborar con los equipos de desarrollo para corregirlos.
- **Gestionar la estabilidad de los planes**: estadísticas representativas, vigilancia de regresiones, y en Oracle, SQL Plan Management o parches SQL cuando proceda.
- **Respetar las licencias** de Oracle (Diagnostics y Tuning Packs) al usar AWR, ASH, SQL Monitor y los asesores.
- **No sustituir la optimización por hardware** ni por cambios globales de parámetros.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Optimizar las sentencias "más lentas" por tiempo medio | Ignorar las que más consumen en total | Ordenar por tiempo total para la capacidad |
| Comparar tiempos con distinta caché | Conclusiones falsas | Comparar lecturas lógicas; repetir ejecuciones |
| Probar con datos de volumen o distribución distintos | Planes distintos a los de producción | Datos representativos |
| Funciones sobre columnas en `WHERE` | Índices inutilizables | Índices de expresión o reescritura como rango |
| Tipos de parámetros distintos de los de las columnas | Conversiones implícitas, recorridos completos | Tipos coherentes |
| `LIKE '%texto%'` | Recorridos completos | Trigramas (`pg_trgm`), Oracle Text |
| `LIKE 'abc%'` en PostgreSQL con intercalación no `C` | Índice normal no utilizable | `text_pattern_ops` |
| `IS NULL` con índices de una columna en Oracle | Índice no utilizable | Índice compuesto con constante o basado en funciones |
| Índice compuesto con el orden de columnas incorrecto | Recorridos amplios del índice | Igualdades primero, rango después |
| Índices redundantes o no usados | Escrituras más lentas, espacio | Revisión periódica; invisibles antes de eliminar (Oracle) |
| Índices creados sin `CONCURRENTLY`/`ONLINE` en producción | Bloqueo de escrituras | Creación en línea ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| `auto_explain.log_analyze` sin muestreo | Sobrecarga en todas las sentencias | `sample_rate`, `log_timing = off` |
| Uso de AWR/ASH/SQL Monitor sin licencia | Incumplimiento de licencia | Statspack, vistas `V$`, trazas 10046 |
| Indicaciones como primera solución | Planes rígidos | Corregir estadísticas y SQL antes; indicaciones como último recurso y documentadas |
| Parámetros del optimizador cambiados globalmente | Regresiones en otras sentencias | Cambios por sesión o por sentencia para diagnóstico |
| N+1 desde ORM | Miles de consultas por operación | Carga anticipada, uniones, `IN`/`ANY` |

---

## 9. Resumen conceptual

- La **optimización de SQL** busca el mismo resultado con menos recursos; suele ser la mejora de rendimiento más eficaz y barata. Requiere **método**: definir el problema y el objetivo, medir, localizar, entender, corregir, verificar y prevenir.
- Para la capacidad del sistema se prioriza por **tiempo total**; para una operación, por sus sentencias. Las **lecturas lógicas por fila** indican la eficiencia del acceso con independencia de la caché; el tiempo se descompone en **CPU y esperas**.
- **PostgreSQL** ofrece `pg_stat_statements`, `auto_explain`, `log_min_duration_statement`, `pg_stat_activity` y `EXPLAIN (ANALYZE, BUFFERS)`; el histórico se construye con instantáneas. **Oracle** ofrece `V$SQL`/`V$SQLSTATS`, el modelo de tiempo, eventos de espera, `DBMS_XPLAN`, trazas 10046 con `tkprof` y Statspack, y, con licencias adicionales, AWR, ASH, SQL Monitor y los asesores.
- El **optimizador basado en costes** elige el plan de menor coste **estimado**; la calidad del plan depende de las **estimaciones de cardinalidad** y, por tanto, de las **estadísticas** (siguiente día).
- Los **índices B-tree** son la herramienta principal: selectividad, índices **compuestos** (igualdades primero, rango después), de **cobertura** (`INCLUDE` en PostgreSQL), de **expresión**, **parciales** (nativos en PostgreSQL, emulados en Oracle); Oracle **no indexa** las claves totalmente NULL; cada índice tiene un coste en escrituras.
- Un índice no se usa si el predicado **no es sargable** (funciones u operaciones sobre la columna, **conversiones implícitas**, comodines iniciales, intercalaciones), o si el recorrido completo es realmente más barato.
- Los **antipatrones** de las aplicaciones (N+1, `SELECT *`, `OFFSET` grandes, `DISTINCT` para ocultar duplicados, literales, funciones por fila) son fuentes frecuentes de problemas.
- Los planes pueden **cambiar** sin que cambie la sentencia (regresiones); la estabilidad se basa en estadísticas representativas y, como remedio, en indicaciones, `pg_hint_plan`, SQL Plan Management, perfiles o parches SQL.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL — pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [PostgreSQL — auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)
- [PostgreSQL — Indexes (tipos, índices compuestos, de expresión, parciales, solo de índice y de cobertura)](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL — Operator Classes and Operator Families (`text_pattern_ops`)](https://www.postgresql.org/docs/current/indexes-opclass.html)
- [PostgreSQL — Error Reporting and Logging (`log_min_duration_statement`)](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [PostgreSQL — Planner Method Configuration (`enable_*`)](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
- [HypoPG — índices hipotéticos](https://hypopg.readthedocs.io/)

### Oracle Database

- [Oracle Database 19c — SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — Performance Tuning Guide (modelo de tiempo, AWR, ASH, ADDM)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — SQL Tuning Guide: Performing Application Tracing (10046, `DBMS_MONITOR`, TKPROF)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/performing-application-tracing.html)
- [Oracle Database 19c — SQL Tuning Guide: Monitoring Database Operations (SQL Monitor)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/monitoring-database-operations.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing SQL Plan Baselines](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-sql-plan-baselines.html)
- [Oracle Database 19c — Administrator's Guide: Managing Indexes (índices invisibles, basados en funciones, `DBA_INDEX_USAGE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-indexes.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_XPLAN`, `DBMS_MONITOR`, `DBMS_SQLDIAG`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database — Licensing Information User Manual (Diagnostics Pack, Tuning Pack)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

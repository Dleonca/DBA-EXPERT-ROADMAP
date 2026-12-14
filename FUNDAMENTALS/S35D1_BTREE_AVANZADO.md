# B-tree avanzado en PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** lo esencial de los índices B-tree para optimizar (selectividad, índices compuestos, cobertura, expresión, parciales, coste) y las diferencias entre motores se estudiaron en [S13D1](S13D1_SQL_TUNING_BASICO.md) (secciones 2.5 a 2.7); los métodos de acceso en los planes, en [S13D3](S13D3_PLANES_EJECUCION.md); el almacenamiento del B-tree, la deduplicación y la eliminación ascendente, en [S17D2](S17D2_ALMACENAMIENTO_FISICO.md) (sección 2.6); el formato de página, en [S17D3](S17D3_PAGINAS_TUPLAS.md) (sección 3.1); la degradación y la reconstrucción, en [S24D2](S24D2_REINDEX.md); el borrado de páginas y la hinchazón, en [S30D1](S30D1_VACUUM_INTERNO.md) y [S30D3](S30D3_BLOAT.md). Este documento abre el mes de rendimiento con el **B-tree de PostgreSQL como algoritmo**: la **búsqueda concurrente** sin bloquear niveles (Lehman–Yao, enlaces a la derecha, *high key*); el **TID como columna de desempate** y el **truncado de sufijos** de las claves separadoras (formato v4); la **inserción** (camino rápido por la derecha, elección del punto de división); la **comprobación de unicidad** y su interacción con MVCC; las **clases y familias de operadores** que definen el orden y lo que el índice puede responder; la ejecución de **`= ANY`** (17+) y el ***skip scan*** (18); el orden, `NULLS FIRST/LAST` y los recorridos hacia atrás; los límites de **`INCLUDE`** y de la deduplicación; el **coste** que asigna el planificador; y la **inspección** con `pageinspect` y `amcheck`. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El B-tree es el índice por defecto de PostgreSQL y el que resuelve la mayoría de las consultas OLTP. Usarlo bien a nivel básico (columnas correctas, orden correcto) se estudió en la Etapa I. Para resolver problemas de rendimiento difíciles hace falta saber más:

- por qué una búsqueda concurrente nunca se pierde aunque la página se divida en ese instante;
- por qué un índice con muchos duplicados ocupa poco desde la versión 13, salvo en ciertos tipos;
- por qué `WHERE id = ANY($1)` mejoró mucho en la 17, y qué cambia el *skip scan* de la 18;
- por qué un índice no se usa para `LIKE 'abc%'` con cierta intercalación;
- cómo comprobar que un índice está sano.

---

## 2. Fundamentos y conceptos

### 2.1. Búsqueda concurrente: Lehman–Yao

| Elemento | Detalle |
| --- | --- |
| Algoritmo base | Variante de **Lehman y Yao**: cada página tiene un **enlace a su hermana derecha** y una ***high key*** (límite superior de sus claves) |
| Descenso | Se bloquea **una página a la vez** (bloqueo de búfer compartido); no se mantienen bloqueos de los padres mientras se baja |
| División concurrente | Si al llegar a una página la clave buscada es mayor que su *high key*, la página se dividió después de leer el padre: se **sigue el enlace a la derecha** ("*move right*") |
| Consecuencia | Lecturas y escrituras concurrentes sin bloqueos de árbol completos: alta concurrencia |
| Borrado de páginas | Algoritmo de **Lanin y Shasha** adaptado: página semiborrada, borrada y reciclada cuando nadie puede estar "en vuelo" ([S30D1](S30D1_VACUUM_INTERNO.md), sección 3.2) |
| Recorridos | Las hojas están doblemente enlazadas: los recorridos de rango avanzan por la hoja sin volver a subir |

### 2.2. Formato v4: TID como desempate y truncado de sufijos (12+)

| Mejora | Detalle |
| --- | --- |
| **TID como columna de clave** | El TID de la fila del *heap* actúa como **última columna implícita** de la clave: todas las entradas son únicas y están ordenadas también por TID |
| Efecto | Los duplicados de una clave se guardan en orden físico del *heap*; las búsquedas para eliminar o comprobar entradas concretas van directas a su posición |
| **Truncado de sufijos** | Las claves separadoras de las páginas internas (*pivot tuples*) se recortan a las columnas mínimas que distinguen las dos mitades de una división |
| Efecto | Páginas internas con más entradas: árboles más bajos y anchos |
| Versión del índice | `bt_metap()` muestra `version = 4` en índices creados con 12+; los índices de versiones anteriores conservan su formato hasta un `REINDEX` |

### 2.3. Inserción y punto de división

| Aspecto | Detalle |
| --- | --- |
| Camino rápido por la derecha (11+) | Si la sesión insertó la última vez en la **hoja más a la derecha** y la nueva clave sigue siendo la mayor, se inserta directamente sin descender: claves crecientes (secuencias, fechas) más baratas |
| División normal | Busca un punto que equilibre el espacio, teniendo en cuenta el `fillfactor` (90 por defecto en hojas) |
| División de la hoja más a la derecha | Deja la página izquierda llena según el `fillfactor` (no al 50 %): las claves crecientes producen índices compactos |
| Muchos duplicados | Estrategia que intenta no partir grupos de una misma clave, combinada con la **deduplicación** |
| Antes de dividir | Se intenta liberar espacio: entradas marcadas como muertas, eliminación ascendente (14+), deduplicación (13+) ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md), sección 2.6) |
| Tamaño máximo de entrada | Aproximadamente un tercio de página (~2 700 bytes con 8 kB): valores más largos producen error al insertar (para textos largos: índice de *hash* o de expresión sobre `md5(...)`) |

### 2.4. Unicidad y MVCC

| Situación al insertar en un índice único | Comportamiento |
| --- | --- |
| No hay entradas con la misma clave | Inserción |
| Existe una entrada cuya fila es **visible y viva** | Error `duplicate key value violates unique constraint` |
| La fila de la entrada existente fue insertada o borrada por una transacción **en curso** | **Esperar** a que termine (espera `Lock: transactionid`) y volver a comprobar |
| La fila de la entrada existente está **muerta** | Se ignora (la entrada se limpiará) |
| Restricción `DEFERRABLE` | La comprobación se pospone hasta el final de la sentencia o la transacción; un índice único no diferible comprueba fila a fila |
| `NULLS NOT DISTINCT` (15+) | Los `NULL` se consideran iguales entre sí (por defecto, distintos: varias filas con `NULL` permitidas) |

Por eso las inserciones concurrentes del mismo valor en un índice único se **serializan**: la segunda espera a la primera.

### 2.5. Clases y familias de operadores

| Concepto | Detalle |
| --- | --- |
| **Clase de operadores** (*operator class*) | Define, para un tipo, los operadores que el índice soporta (`<`, `<=`, `=`, `>=`, `>`) y sus **funciones de apoyo** |
| Funciones de apoyo del B-tree | Comparación (obligatoria); *sortsupport* (comparación rápida); `in_range` (marcos de ventana `RANGE`); `equalimage` (indica si la **deduplicación** es segura); opciones; en la 18, *skip support* |
| **Familia de operadores** | Agrupa clases de tipos compatibles (por ejemplo, `integer`, `bigint`, `smallint`) para que el índice sirva en comparaciones entre tipos de la familia |
| Clases alternativas | `text_pattern_ops`, `varchar_pattern_ops`, `bpchar_pattern_ops`: comparación byte a byte, para `LIKE 'abc%'` con intercalaciones distintas de `C` |
| Intercalación | El índice se construye con una intercalación; una consulta con otra intercalación no puede usarlo; cambios de la biblioteca de intercalación pueden **corromper** el orden ([S24D2](S24D2_REINDEX.md), sección 6.5) |
| Requisito para usar el índice | El operador de la consulta debe pertenecer a la familia del índice y la expresión de la columna debe coincidir exactamente |

---

## 3. Arquitectura y componentes

### 3.1. Recorridos y su ejecución

| Recorrido | Detalle |
| --- | --- |
| **Index Scan** | Descender a la primera clave, avanzar por las hojas, visitar el *heap* por cada TID (comprobando visibilidad) |
| **Index Only Scan** | Igual, pero sin visitar el *heap* si la página está *all-visible* en el mapa de visibilidad (`Heap Fetches` cuenta las visitas que sí fueron necesarias) |
| **Bitmap Index Scan** | Recoger TID en un mapa de bits ordenado por página y leer el *heap* en orden físico |
| Hacia atrás | Recorrido en sentido inverso por las hojas: sirve para `ORDER BY ... DESC` sin un índice `DESC` |
| `ORDER BY ... LIMIT` | El índice aporta el orden y el recorrido se detiene en cuanto se obtienen las filas |
| Claves de búsqueda y de filtro | Las condiciones sobre columnas iniciales acotan el descenso; las condiciones sobre columnas posteriores a un rango se evalúan dentro del índice como **filtro** (`Index Cond` frente a `Filter` en `EXPLAIN`) |

### 3.2. `= ANY` (17+) y *skip scan* (18)

| Mejora | Detalle |
| --- | --- |
| **`col = ANY(array)` en la 17** | El B-tree procesa la lista de valores **en un solo recorrido** ordenado, avanzando por las hojas cuando los valores siguientes están en la misma página o cerca, en lugar de un descenso completo por valor; también mejora con varias columnas con listas |
| Efecto | Consultas `IN (...)` con muchos valores, más rápidas y con menos búferes |
| ***Skip scan* en la 18** | Para un índice `(a, b)` y una consulta solo sobre `b`, el B-tree puede "saltar" por los valores distintos de `a` y buscar `b` dentro de cada uno |
| Cuándo compensa | Cuando `a` tiene **pocos** valores distintos; con muchos, el recorrido completo o un índice sobre `b` son mejores (decide el coste) |
| Consecuencia de diseño | Reduce la necesidad de índices duplicados en otro orden de columnas, pero no la elimina |

### 3.3. Orden y valores `NULL`

| Opción | Detalle |
| --- | --- |
| `ASC` / `DESC` | Orden de cada columna; un índice `(a ASC, b DESC)` sirve para `ORDER BY a, b DESC` y su inverso `ORDER BY a DESC, b` |
| `NULLS FIRST` / `NULLS LAST` | Por defecto, `NULL` al final en `ASC` y al principio en `DESC`; el índice debe coincidir con el `ORDER BY` para evitar la ordenación |
| `IS NULL` | Se resuelve con el índice (los `NULL` se indexan en PostgreSQL) |

### 3.4. Límites de `INCLUDE` y de la deduplicación

| Elemento | Límite |
| --- | --- |
| Columnas `INCLUDE` (11+) | Se guardan solo en las hojas; **no** se usan para buscar, ni para ordenar, ni cuentan para la unicidad; se truncan en las páginas internas |
| Uso | Convertir un índice en **de cobertura** sin ensanchar la clave (por ejemplo, `UNIQUE (id) INCLUDE (estado)`) |
| **Deduplicación no aplicable** | Índices con `INCLUDE`; tipos sin igualdad "de imagen" (`numeric`, `jsonb`, `float4`/`float8`, tipos contenedores); intercalaciones **no deterministas** |
| Desactivarla | `WITH (deduplicate_items = off)` |
| Índices únicos | Se deduplican de forma perezosa solo para absorber **versiones** de una misma clave (actualizaciones no HOT) |

### 3.5. Coste en el planificador

| Componente | Detalle |
| --- | --- |
| Páginas del índice | Proporcionales a la selectividad estimada × hojas, con `random_page_cost` |
| Páginas del *heap* | Dependen de la **correlación** (`pg_stats.correlation`) entre el orden del índice y el orden físico: con correlación ±1, lecturas casi secuenciales; con 0, una página aleatoria por fila (interpolación entre ambos extremos) |
| CPU | `cpu_index_tuple_cost` por entrada, `cpu_tuple_cost` y operadores por fila |
| *Index Only Scan* | Reduce el coste del *heap* según la fracción de páginas *all-visible* (`pg_class.relallvisible`) |
| Consecuencia | Un índice correcto puede no usarse si la correlación es baja y la selectividad moderada: el *bitmap* o el recorrido secuencial salen más baratos |

---

## 4. Funcionamiento interno

### 4.1. Búsqueda que se cruza con una división

```text
t0  Sesión A desciende buscando la clave 5 000: lee la página interna P → hijo: hoja H (claves 4 000–6 000)
t1  Sesión B inserta en H, que está llena: H se divide en H (4 000–4 999, high key 4 999) y H' (5 000–6 000);
    el padre P se actualiza después
t2  Sesión A llega a H: 5 000 > high key 4 999 → sigue el enlace a la derecha → H' → encuentra la clave
Sin bloqueos sobre P mientras A bajaba; la corrección la garantizan el high key y el enlace a la derecha.
```

### 4.2. Dos inserciones concurrentes del mismo valor único

```text
T1: INSERT INTO usuarios(email) VALUES ('ana@x');      -- inserta la fila y la entrada de índice; no confirma
T2: INSERT INTO usuarios(email) VALUES ('ana@x');      -- encuentra la entrada de T1; T1 en curso → espera
T1: COMMIT;   → T2 despierta, vuelve a comprobar: fila viva → ERROR duplicate key
(Si T1 hubiera hecho ROLLBACK, T2 continuaría e insertaría.)
Con INSERT ... ON CONFLICT DO NOTHING/UPDATE: la misma espera, pero T2 resuelve el conflicto sin error.
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de índices B-tree

| Pregunta | Herramienta |
| --- | --- |
| ¿Se usa? ¿Cuándo fue la última vez? | `pg_stat_user_indexes` (`idx_scan`, `last_idx_scan` en 16+, `idx_tup_read`, `idx_tup_fetch`) |
| ¿Cuánto lee de disco? | `pg_statio_user_indexes` (`idx_blks_read`, `idx_blks_hit`) |
| ¿Estructura y altura? | `pageinspect`: `bt_metap`, `bt_page_stats`, `bt_multi_page_stats` (16+), `bt_page_items` |
| ¿Densidad y fragmentación? | `pgstatindex` (`avg_leaf_density`, `leaf_fragmentation`) ([S30D3](S30D3_BLOAT.md)) |
| ¿Está corrupto? | `amcheck`: `bt_index_check` (bloqueo ligero), `bt_index_parent_check` (más completo, bloqueo mayor), opción `heapallindexed` |
| ¿Por qué no se usa? | `EXPLAIN` con alternativas desactivadas en una sesión de prueba (`enable_seqscan = off`), comparación de costes; tipos, intercalación, expresión exacta |

### 5.2. B-tree de PostgreSQL frente a B*-tree de Oracle

| Aspecto | PostgreSQL | Oracle ([S35D4](S35D4_INDICES_ORACLE.md)) |
| --- | --- | --- |
| Concurrencia | Lehman–Yao (enlaces a la derecha, *high key*) | Bloqueos de búfer y divisiones con transacciones recursivas |
| Desempate de duplicados | TID como columna de clave (v4) | `ROWID` como parte de la clave en índices no únicos |
| Duplicados | Deduplicación en listas de TID | Compresión de prefijos opcional |
| `NULL` | Se indexan | Claves totalmente `NULL` no se indexan |
| Visibilidad | No (visita el *heap* o el mapa de visibilidad) | No en el índice; lectura consistente de bloques de índice con *undo* |
| Columnas no clave | `INCLUDE` | No existe (se añaden a la clave) |
| Saltos por la primera columna | *Skip scan* (18) | `INDEX SKIP SCAN` desde hace muchas versiones |

---

## 6. Ejemplos ilustrativos

### 6.1. Metapágina y altura del índice

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT version, root, level, fastroot, fastlevel, allequalimage
FROM   bt_metap('ventas.pedido_cliente_idx');
--  version | root | level | ... | allequalimage
--        4 |  412 |     2 | ... | t            ← formato v4, 3 niveles, deduplicación segura
```

### 6.2. Estadísticas de hojas

```sql
SELECT blkno, type, live_items, dead_items, avg_item_size, free_size, btpo_prev, btpo_next
FROM   bt_multi_page_stats('ventas.pedido_cliente_idx', 1, 10);     -- 16+
```

### 6.3. Entradas deduplicadas de una hoja

```sql
SELECT itemoffset, ctid, itemlen, nulls, vars, htid, tids[1:3] AS primeros_tids
FROM   bt_page_items('ventas.pedido_cliente_idx', 5) LIMIT 5;
-- Entradas con lista de TID (tids no nulo) = posting lists de la deduplicación
```

### 6.4. Comprobación de integridad

```sql
CREATE EXTENSION IF NOT EXISTS amcheck;
SELECT bt_index_check('ventas.pedido_cliente_idx', heapallindexed => true);
```

```text
$ pg_amcheck -d erp --heapallindexed --jobs 4      # toda la base, en paralelo (14+)
```

### 6.5. `LIKE` por prefijo con intercalación no `C`

```sql
CREATE INDEX cliente_nombre_pattern_ix ON ventas.cliente (nombre text_pattern_ops);
EXPLAIN SELECT * FROM ventas.cliente WHERE nombre LIKE 'GARC%';
-- Index Scan using cliente_nombre_pattern_ix  Index Cond: ((nombre ~>=~ 'GARC') AND (nombre ~<~ 'GARD'))
```

### 6.6. `= ANY` con muchos valores (17+)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM ventas.pedido WHERE id = ANY ('{1001,1002,1003,1500,1501,9000}'::bigint[]);
-- Index Scan ... Index Searches: N (18 muestra cuántos descensos hizo) — menos descensos que valores
```

### 6.7. Índice ordenado para `ORDER BY ... LIMIT`

```sql
CREATE INDEX pedido_cliente_fecha_ix ON ventas.pedido (cliente_id, fecha DESC);
EXPLAIN SELECT * FROM ventas.pedido WHERE cliente_id = 42 ORDER BY fecha DESC LIMIT 10;
-- Limit → Index Scan using pedido_cliente_fecha_ix (sin Sort)
```

---

## 7. Enfoque profesional DBA

- **Conocer el algoritmo** (Lehman–Yao, *high key*, enlaces a la derecha) para entender la concurrencia del B-tree.
- **Aprovechar el formato v4** y saber que los índices antiguos necesitan `REINDEX` para obtenerlo tras una actualización con `pg_upgrade`.
- **Entender la comprobación de unicidad** y sus esperas.
- **Elegir clases de operadores e intercalaciones** acordes con las consultas.
- **Conocer las mejoras por versión** (`= ANY` en la 17, *skip scan* en la 18) y su efecto en el diseño.
- **Diagnosticar** con `pg_stat_user_indexes`, `pageinspect`, `pgstatindex` y `amcheck`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Índices creados antes de la 12 tras `pg_upgrade` | Sin formato v4 ni deduplicación | `REINDEX CONCURRENTLY` planificado |
| Claves de texto muy largas | Error al superar el tamaño máximo | Índice de *hash* o de expresión |
| Índices `numeric` o `jsonb` con muchos duplicados | Sin deduplicación | Considerar el tipo o el diseño |
| Cambio de biblioteca de intercalación | Índices con orden inválido | `REINDEX` de los afectados |
| `bt_index_parent_check` en producción | Bloqueo que impide escrituras | `bt_index_check` o en una réplica |
| Confiar en el *skip scan* en lugar de diseñar | Planes inestables según los datos | Diseño explícito ([S35D5](S35D5_INDEX_DESIGN.md)) |

---

## 9. Resumen conceptual

- El B-tree de PostgreSQL usa **Lehman–Yao**: *high key* y enlaces a la derecha permiten descender bloqueando una página a la vez y recuperarse de divisiones concurrentes.
- Desde la 12 (**formato v4**), el **TID es una columna de clave implícita** y las claves separadoras se **truncan**, lo que reduce la altura del árbol.
- La inserción tiene un **camino rápido** por la derecha y elige el punto de división según el `fillfactor` y los duplicados.
- En índices **únicos**, una inserción que choca con una transacción en curso **espera** su resultado.
- Las **clases y familias de operadores** y la **intercalación** determinan qué consultas puede responder el índice.
- La 17 ejecuta **`= ANY`** en un solo recorrido y la 18 añade el ***skip scan***.
- `INCLUDE` y la deduplicación tienen **límites** concretos.
- El coste del índice depende de la selectividad y de la **correlación** física.
- `pageinspect`, `pgstatindex` y `amcheck` permiten inspeccionar y validar los índices.

---

## Referencias y documentación oficial

- [PostgreSQL — B-Tree Indexes (Behavior of B-Tree Operator Classes, Support Functions, Implementation)](https://www.postgresql.org/docs/current/btree.html)
- [PostgreSQL — Index Types; Multicolumn Indexes; Indexes and ORDER BY; Index-Only Scans and Covering Indexes; Operator Classes and Operator Families](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL — Unique Indexes; CREATE INDEX (`INCLUDE`, `NULLS NOT DISTINCT`, `deduplicate_items`)](https://www.postgresql.org/docs/current/sql-createindex.html)
- [PostgreSQL — pageinspect: B-Tree Functions](https://www.postgresql.org/docs/current/pageinspect.html) y [amcheck](https://www.postgresql.org/docs/current/amcheck.html)
- [PostgreSQL — `src/backend/access/nbtree/README` (algoritmo Lehman–Yao y detalles de implementación)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/access/nbtree/README)
- [PostgreSQL 17 y 18 — Release Notes (mejoras de `= ANY` y *skip scan*)](https://www.postgresql.org/docs/release/)

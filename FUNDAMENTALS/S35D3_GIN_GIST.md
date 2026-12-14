# GIN y GiST (y los demás métodos de acceso de PostgreSQL)

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** la lista de métodos de acceso y una descripción en una línea de GIN, GiST, SP-GiST y BRIN se dieron en [S17D2](S17D2_ALMACENAMIENTO_FISICO.md) (sección 2.6 y ejemplo 6.7, BRIN); `JSONB` indexable con GIN, en [S4D1](S4D1_TIPOS_DATOS.md); las restricciones de exclusión con GiST, en [S4D4](S4D4_RESTRICCIONES.md); los trigramas como solución al comodín inicial, en [S13D1](S13D1_SQL_TUNING_BASICO.md) (sección 2.7); el B-tree, en [S35D1](S35D1_BTREE_AVANZADO.md). Este documento estudia los **índices no B-tree** de PostgreSQL: la **interfaz de métodos de acceso** y qué capacidades declara cada uno; **GIN** por dentro (árbol de entradas, listas y árboles de publicaciones, **lista pendiente** y `fastupdate`), sus **clases de operadores** (arreglos, `jsonb_ops` frente a `jsonb_path_ops`, `tsvector`, trigramas) y sus limitaciones (solo *bitmap*, reverificación); **GiST** por dentro (árbol equilibrado de predicados, funciones `consistent`, `union`, `penalty`, `picksplit`, `distance`), la búsqueda por **vecinos más próximos** (KNN), los rangos, la geometría y las **restricciones de exclusión**; **SP-GiST** (particionado del espacio); **BRIN** en profundidad (clases `minmax`, `minmax-multi`, `bloom`, `inclusion`, resumen de rangos); el índice ***hash***; y **cómo elegir** entre ellos. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El B-tree responde a preguntas de **orden**: igualdad, rangos, ordenación. Muchas consultas modernas no son de orden:

- ¿qué documentos JSON **contienen** este par clave-valor?
- ¿qué filas tienen un arreglo que **incluye** esta etiqueta?
- ¿qué textos **coinciden** con esta búsqueda de texto completo, o se **parecen** a esta cadena?
- ¿qué periodos se **solapan** con este?
- ¿qué puntos están **más cerca** de este?
- ¿en qué bloques **puede** haber fechas de ayer, en una tabla de 5 TB?

PostgreSQL resuelve estas preguntas con métodos de acceso **extensibles**: GIN, GiST, SP-GiST y BRIN, cada uno con su estructura, sus costes de escritura y sus limitaciones. Elegir el adecuado, con la clase de operadores adecuada, es una decisión de rendimiento de primer orden.

---

## 2. Fundamentos y conceptos

### 2.1. La interfaz de métodos de acceso

| Capacidad (`pg_indexam_has_property`, `pg_index_column_has_property`) | B-tree | Hash | GiST | SP-GiST | GIN | BRIN |
| --- | --- | --- | --- | --- | --- | --- |
| Index Scan (devolver filas una a una) | Sí | Sí | Sí | Sí | **No** | **No** |
| Bitmap Scan | Sí | Sí | Sí | Sí | Sí | Sí (siempre con pérdida) |
| Orden (`ORDER BY col`) | Sí | No | No | No | No | No |
| Orden por distancia (KNN, `ORDER BY col <-> x`) | No | No | Sí | Sí | No | No |
| Index Only Scan | Sí | No | Según la clase | Según la clase | No | No |
| Único | Sí | No | No | No | No | No |
| Multicolumna | Sí | No | Sí | No | Sí | Sí |
| Restricciones de exclusión | Sí | Sí | Sí | Sí | No | No |

Cada método define **qué** sabe hacer; cada **clase de operadores** define **para qué tipos y operadores** lo hace.

### 2.2. GIN: índice invertido

| Elemento | Detalle |
| --- | --- |
| Idea | Para cada **elemento** (clave) extraído de los valores indexados (palabras de un `tsvector`, elementos de un arreglo, claves y valores de un `jsonb`, trigramas), guardar la lista de filas que lo contienen |
| **Árbol de entradas** | B-tree de las claves extraídas |
| **Lista de publicaciones** (*posting list*) | Lista comprimida de TID dentro de la hoja del árbol de entradas, para claves con pocas filas |
| **Árbol de publicaciones** (*posting tree*) | B-tree de TID para claves con muchas filas |
| Búsqueda | Extraer las claves de la consulta, leer sus listas y combinarlas (intersección, unión) según el operador |
| Coste de escritura | Una fila puede generar **decenas o cientos** de claves: insertar o actualizar es caro |
| **Lista pendiente** (`fastupdate = on`, por defecto) | Las inserciones se acumulan en una lista sin ordenar y se integran en el árbol más tarde en bloque |
| Vaciado de la lista pendiente | Por `VACUUM`/autovacuum (y `ANALYZE` de autovacuum), al superar `gin_pending_list_limit` (4 MB por defecto; la inserción que lo supera paga el vaciado) o con `gin_clean_pending_list()` |
| Coste de la lista pendiente | Las búsquedas deben recorrerla entera: una lista grande degrada las lecturas; la inserción que la vacía sufre una latencia alta puntual |

| Limitaciones de GIN | Detalle |
| --- | --- |
| Solo *bitmap* | No devuelve filas en orden ni sirve para `LIMIT` sin leer todo el resultado |
| Reverificación | Algunas clases son **con pérdida** (trigramas, ciertos operadores de texto): el *heap* vuelve a comprobar la condición (`Recheck Cond`) |
| Consultas muy poco selectivas | Leer listas enormes: el recorrido secuencial puede ser mejor; `gin_fuzzy_search_limit` permite limitar resultados aproximados |
| Construcción | Costosa; en paralelo desde la **18** |

### 2.3. Clases de operadores GIN habituales

| Clase | Tipo | Operadores | Notas |
| --- | --- | --- | --- |
| `array_ops` | Arreglos | `&&`, `@>`, `<@`, `=` | Etiquetas, listas de identificadores |
| **`jsonb_ops`** (por defecto) | `jsonb` | `?`, `?|`, `?&`, `@>`, `@?`, `@@` | Indexa claves **y** valores por separado: sirve para preguntar por la existencia de claves; índice mayor |
| **`jsonb_path_ops`** | `jsonb` | `@>`, `@?`, `@@` | Indexa *hash* de rutas completas: índice **más pequeño y rápido** para contención; no sirve para `?` |
| `tsvector_ops` | `tsvector` | `@@` | Búsqueda de texto completo |
| `gin_trgm_ops` (`pg_trgm`) | `text` | `LIKE`, `ILIKE`, `~`, `~*`, `%` (similitud), `=` (14+) | Comodines en cualquier posición; requiere cadenas de al menos 3 caracteres útiles |
| `btree_gin` (extensión) | Escalares | `=`, `<`, `>`... | Combinar escalares y arreglos/JSON en un GIN multicolumna |

### 2.4. GiST: árbol de búsqueda generalizado

| Elemento | Detalle |
| --- | --- |
| Estructura | Árbol **equilibrado** donde cada entrada interna es un **predicado** (por ejemplo, un rectángulo envolvente o un rango que abarca a todos sus hijos) |
| Solapamiento | Los predicados de hermanos **pueden solaparse**: una búsqueda puede descender por varias ramas |
| Funciones de la clase | `consistent` (¿puede este subárbol contener resultados?), `union` (predicado que abarca un conjunto), `penalty` (coste de insertar en un subárbol), `picksplit` (cómo dividir una página), `same`, `compress`/`decompress`, `distance` (KNN), `fetch` (*index-only*), `sortsupport` (construcción ordenada, 14+) |
| Calidad del índice | Depende de cómo `penalty` y `picksplit` minimizan el solapamiento: los datos muy entremezclados producen búsquedas que visitan muchas ramas |
| Con pérdida | Muchas clases guardan aproximaciones (rectángulos envolventes, firmas): reverificación en el *heap* |
| **KNN** | `ORDER BY geom <-> punto LIMIT 10`: recorrido en orden de distancia con una cola de prioridad, sin calcular la distancia a todas las filas |
| Construcción | Por inserciones sucesivas, en modo con búferes (`buffering`), u **ordenada** (14+) si la clase tiene `sortsupport` (mucho más rápida, a veces con peor calidad) |

| Clases y usos GiST | Operadores típicos |
| --- | --- |
| Rangos (`range_ops`, `multirange`) | `&&` (solapa), `@>`, `<@`, `-|-` (adyacente) |
| Geometría (`point`, `box`, `polygon`, `circle`) y **PostGIS** | `&&`, `@>`, `<->` |
| `inet`/`cidr` (`inet_ops`) | `<<`, `>>`, `&&` |
| `tsvector` (GiST) | `@@`, con firmas con pérdida: más rápido de actualizar que GIN, más lento de consultar |
| `gist_trgm_ops` | Similitud y `LIKE`, con **orden por similitud** (`<->`) |
| `btree_gist` (extensión) | Escalares: necesario para **restricciones de exclusión** que combinan igualdad escalar y solapamiento de rangos |

### 2.5. SP-GiST: particionado del espacio

| Aspecto | Detalle |
| --- | --- |
| Estructura | Árbol **no equilibrado** que divide el espacio en regiones **sin solapamiento**: *quad-tree*, *k-d tree*, árbol de **prefijos** (*radix*) |
| Ventaja | Búsquedas que siguen un solo camino; bueno para datos con distribución irregular |
| Clases | `quad_point_ops`, `kd_point_ops`, `text_ops` (prefijos: `^@` "empieza por"), `inet_ops`, `range_ops`, `box_ops` |
| KNN | Sí (12+) para clases con `distance` |

### 2.6. BRIN: resumen por rangos de bloques

| Elemento | Detalle |
| --- | --- |
| Estructura | Para cada **rango** de `pages_per_range` páginas (128 por defecto), un **resumen** de los valores; un mapa de rangos permite localizar el resumen de cada rango |
| Búsqueda | Devuelve los rangos que **pueden** contener coincidencias; el *heap* se lee completo en esos rangos (siempre con pérdida) |
| Tamaño | Diminuto: unos pocos KB u MB para tablas de TB |
| Requisito | **Correlación física**: los valores de cada rango deben estar acotados (fechas de inserción, identificadores crecientes) |
| Clases | **`minmax`** (mínimo y máximo); **`minmax-multi`** (14+, varios intervalos por rango: tolera valores atípicos); **`bloom`** (14+, filtro de Bloom: igualdad sobre valores sin orden útil); **`inclusion`** (rangos, `inet`, `box`: el valor que lo abarca todo) |
| Resumen de rangos nuevos | Los rangos llenados tras la creación **no se resumen** hasta un `VACUUM`, una llamada a `brin_summarize_new_values()` o, con `autosummarize = on`, una petición automática a autovacuum; mientras, se leen siempre |
| Actualizaciones | No impiden HOT en la 16+ ([S28D2](S28D2_TUPLAS.md)); los resúmenes solo se amplían, nunca se reducen (hay `brin_desummarize_range()` para recalcular) |
| Construcción | En paralelo desde la 17 |

### 2.7. Hash

| Aspecto | Detalle |
| --- | --- |
| Uso | Solo igualdad (`=`) |
| Estado | Registrado en el WAL y seguro ante caídas desde la 10 |
| Ventaja | Tamaño independiente de la longitud de la clave (guarda el *hash* de 4 bytes): útil para claves largas (URL, textos) |
| Limitaciones | No único, no multicolumna, sin orden, sin *index-only* |

---

## 3. Arquitectura y componentes

### 3.1. Elección del método

| Necesidad | Método y clase |
| --- | --- |
| Contención en JSON (`@>`) | GIN `jsonb_path_ops` |
| Existencia de claves JSON (`?`) | GIN `jsonb_ops` |
| Una ruta concreta de JSON con igualdad o rango | **B-tree de expresión** (`(doc->>'cliente')`) |
| Arreglos (`@>`, `&&`) | GIN `array_ops` |
| Texto completo | GIN sobre `tsvector` (columna generada) |
| `LIKE '%x%'`, similitud | GIN `gin_trgm_ops` (búsqueda) o GiST `gist_trgm_ops` (orden por similitud) |
| Prefijos de texto | B-tree `text_pattern_ops` o SP-GiST `text_ops` |
| Solapamiento de rangos, exclusión | GiST (`btree_gist` si hay columnas escalares) |
| Vecinos más próximos | GiST o SP-GiST con `<->` |
| Tablas enormes de inserción cronológica | BRIN `minmax` (o `minmax-multi`) |
| Igualdad sobre claves muy largas | Hash |

### 3.2. Coste de escritura y mantenimiento

| Método | Escritura | Mantenimiento |
| --- | --- | --- |
| B-tree | Baja | `VACUUM` |
| GIN | **Alta** (muchas claves por fila) | Lista pendiente, `VACUUM` frecuente; vigilar `gin_pending_list_limit` |
| GiST | Media | Calidad dependiente del orden de inserción |
| SP-GiST | Media | — |
| BRIN | **Mínima** | Resumen de rangos nuevos |
| Hash | Baja | Divisiones de cubos |

---

## 4. Funcionamiento interno

### 4.1. Búsqueda GIN de contención en JSON

```text
Consulta: SELECT * FROM producto WHERE atributos @> '{"color":"rojo","talla":"M"}';
Índice: GIN (atributos jsonb_path_ops)
1. extractQuery: hashes de las rutas  color→"rojo"  y  talla→"M"
2. Leer las listas de publicaciones de ambos hashes en el árbol de entradas (y recorrer la lista pendiente)
3. Intersecar las listas → TID candidatos → bitmap
4. Bitmap Heap Scan: leer las filas y reverificar @> (los hashes pueden colisionar)
```

### 4.2. Restricción de exclusión con GiST

```text
CREATE EXTENSION btree_gist;
ALTER TABLE reserva ADD CONSTRAINT reserva_sin_solape
  EXCLUDE USING gist (sala_id WITH =, periodo WITH &&);
Inserción de (sala 3, [10:00, 11:00)):
  búsqueda GiST de filas con sala_id = 3 y periodo && [10:00, 11:00)
  si existe una fila visible → error de exclusión; si existe una en curso → esperar su resultado (como unicidad)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico

| Síntoma | Causa probable | Acción |
| --- | --- | --- |
| Búsquedas GIN lentas a ratos | Lista pendiente grande | `gin_pending_list_limit` menor, autovacuum más frecuente, `gin_clean_pending_list()` |
| Picos de latencia en inserciones | Una inserción vacía la lista pendiente | `fastupdate = off` (inserciones más caras pero estables) o vaciado por autovacuum |
| GIN no usado para `LIMIT` | Solo *bitmap* | Índice B-tree complementario, o aceptar el coste |
| `Rows Removed by Index Recheck` alto | Clase con pérdida, consultas poco selectivas | Clase más precisa, consultas más selectivas |
| BRIN que lee casi toda la tabla | Sin correlación o rangos sin resumir | Comprobar `correlation`; `autosummarize`; `minmax-multi` |
| GiST lento | Mucho solapamiento | Reconstruir (construcción ordenada o por búferes), revisar los datos |

### 5.2. PostgreSQL frente a Oracle

| Necesidad | PostgreSQL | Oracle ([S35D4](S35D4_INDICES_ORACLE.md)) |
| --- | --- | --- |
| Texto completo | GIN/GiST sobre `tsvector` | Oracle Text (`CONTEXT`, índices de dominio) |
| JSON | GIN (`jsonb_ops`, `jsonb_path_ops`), B-tree de expresión | Índice de búsqueda JSON, índices basados en funciones (`JSON_VALUE`), índices multivalor (21c+) |
| Arreglos | GIN | Colecciones anidadas; sin equivalente directo |
| Rangos y exclusión | GiST + restricciones de exclusión | Sin equivalente declarativo |
| Geometría | GiST/SP-GiST (PostGIS) | Oracle Spatial (índices R-tree de dominio) |
| Resumen por bloques | BRIN | *Zone maps* (Exadata/Autonomous) y *storage indexes* de Exadata |
| Igualdad sobre claves largas | Hash | Clúster *hash*, índice basado en función (`STANDARD_HASH`) |

---

## 6. Ejemplos ilustrativos

### 6.1. GIN para JSON: dos clases

```sql
CREATE INDEX producto_attr_path_ix ON catalogo.producto USING gin (atributos jsonb_path_ops);
CREATE INDEX producto_attr_ops_ix  ON catalogo.producto USING gin (atributos);           -- jsonb_ops
SELECT indexrelid::regclass, pg_size_pretty(pg_relation_size(indexrelid))
FROM   pg_index WHERE indrelid = 'catalogo.producto'::regclass;
EXPLAIN SELECT id FROM catalogo.producto WHERE atributos @> '{"color":"rojo"}';
```

### 6.2. Estado de la lista pendiente de un GIN

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT pending_head, pending_tail, n_pending_pages, n_pending_tuples
FROM   gin_metapage_info(get_raw_page('catalogo.producto_attr_path_ix', 0));
SELECT gin_clean_pending_list('catalogo.producto_attr_path_ix');
ALTER INDEX catalogo.producto_attr_path_ix SET (gin_pending_list_limit = 1024);   -- en KB
```

### 6.3. Trigramas para búsquedas con comodín

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX cliente_nombre_trgm_ix ON ventas.cliente USING gin (nombre gin_trgm_ops);
EXPLAIN SELECT * FROM ventas.cliente WHERE nombre ILIKE '%garc%';
-- Bitmap Heap Scan  Recheck Cond: (nombre ~~* '%garc%')  → Bitmap Index Scan on cliente_nombre_trgm_ix
```

### 6.4. Texto completo con columna generada

```sql
ALTER TABLE docs.articulo ADD COLUMN busqueda tsvector
  GENERATED ALWAYS AS (to_tsvector('spanish', coalesce(titulo,'') || ' ' || coalesce(cuerpo,''))) STORED;
CREATE INDEX articulo_busqueda_ix ON docs.articulo USING gin (busqueda);
SELECT id, titulo FROM docs.articulo WHERE busqueda @@ websearch_to_tsquery('spanish', 'índices parciales');
```

### 6.5. Vecinos más próximos con GiST

```sql
CREATE INDEX tienda_ubicacion_ix ON red.tienda USING gist (ubicacion);     -- tipo point
SELECT id, nombre, ubicacion <-> point(-74.08, 4.60) AS distancia
FROM   red.tienda ORDER BY ubicacion <-> point(-74.08, 4.60) LIMIT 5;
-- Limit → Index Scan using tienda_ubicacion_ix  Order By: (ubicacion <-> '(-74.08,4.6)'::point)
```

### 6.6. BRIN `minmax-multi` y resumen automático

```sql
CREATE INDEX evento_creado_brin ON app.evento
  USING brin (creado timestamptz_minmax_multi_ops) WITH (pages_per_range = 32, autosummarize = on);
SELECT brin_summarize_new_values('app.evento_creado_brin');
SELECT attname, correlation FROM pg_stats WHERE schemaname = 'app' AND tablename = 'evento' AND attname = 'creado';
```

### 6.7. Capacidades de un método

```sql
SELECT a.amname, p.name, pg_indexam_has_property(a.oid, p.name) AS soporta
FROM   pg_am a, unnest(ARRAY['can_order','can_unique','can_multi_col','can_exclude','can_include']) AS p(name)
WHERE  a.amtype = 'i' ORDER BY a.amname, p.name;
```

---

## 7. Enfoque profesional DBA

- **Conocer las capacidades** de cada método (orden, *index-only*, KNN, unicidad, exclusión).
- **Elegir la clase de operadores** adecuada (`jsonb_path_ops` frente a `jsonb_ops`, trigramas GIN frente a GiST).
- **Gestionar la lista pendiente** de GIN según el equilibrio entre escrituras y lecturas.
- **Usar GiST** para rangos, geometría, KNN y restricciones de exclusión.
- **Aplicar BRIN** solo con correlación física y vigilar el resumen de rangos nuevos.
- **Medir el coste de escritura** de los índices especializados antes de crearlos en tablas muy activas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| GIN en tablas con muchas actualizaciones | Escrituras lentas, hinchazón | Medir; `fastupdate`; indexar solo lo necesario (parcial, `jsonb_path_ops`) |
| GIN genérico sobre todo el JSON | Índice enorme | B-tree de expresión para rutas concretas |
| Trigramas con búsquedas de 1–2 caracteres | Índice inútil, recorrido completo | Longitud mínima en la aplicación |
| BRIN tras reordenar la tabla o con actualizaciones dispersas | Pérdida de correlación | Comprobar `correlation` |
| Restricciones de exclusión sin `btree_gist` | No se pueden combinar escalares | Instalar la extensión |
| Confiar en el *hash* para unicidad | No soporta `UNIQUE` | B-tree |

---

## 9. Resumen conceptual

- PostgreSQL tiene métodos de acceso **extensibles**; cada uno declara capacidades y cada **clase de operadores** define tipos y operadores.
- **GIN** es un índice **invertido**: árbol de entradas con **listas o árboles de publicaciones**. Es ideal para JSON, arreglos, texto completo y trigramas, pero solo admite recorridos ***bitmap***, es caro de escribir y usa una **lista pendiente** que hay que vigilar.
- **GiST** es un árbol equilibrado de **predicados** que pueden solaparse. Soporta rangos, geometría, **KNN** y **restricciones de exclusión**; su calidad depende de `penalty` y `picksplit`.
- **SP-GiST** particiona el espacio **sin solapamiento**: *quad-tree*, *k-d tree* y prefijos.
- **BRIN** resume rangos de bloques (`minmax`, `minmax-multi`, `bloom`, `inclusion`). Es diminuto, pero solo sirve con **correlación física** y con los rangos resumidos.
- **Hash** resuelve igualdades sobre claves largas.
- La **elección** depende del operador de la consulta, de la carga de escritura y de los datos.

---

## Referencias y documentación oficial

- [PostgreSQL — Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
- [PostgreSQL — GIN Indexes (Implementation, GIN Tips and Tricks, `fastupdate`, `gin_pending_list_limit`)](https://www.postgresql.org/docs/current/gin.html)
- [PostgreSQL — GiST Indexes](https://www.postgresql.org/docs/current/gist.html), [SP-GiST Indexes](https://www.postgresql.org/docs/current/spgist.html), [BRIN Indexes](https://www.postgresql.org/docs/current/brin.html), [Hash Indexes](https://www.postgresql.org/docs/current/hash-index.html)
- [PostgreSQL — jsonb Indexing](https://www.postgresql.org/docs/current/datatype-json.html#JSON-INDEXING) y [Text Search: Preferred Index Types](https://www.postgresql.org/docs/current/textsearch-indexes.html)
- [PostgreSQL — pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html), [btree_gist](https://www.postgresql.org/docs/current/btree-gist.html), [btree_gin](https://www.postgresql.org/docs/current/btree-gin.html)
- [PostgreSQL — Index Access Method Interface Definition; `pg_indexam_has_property`](https://www.postgresql.org/docs/current/indexam.html)
- [PostgreSQL 18 — Release Notes (construcción paralela de GIN)](https://www.postgresql.org/docs/18/release-18.html)

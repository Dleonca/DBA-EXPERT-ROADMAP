# Semana 69 · Día 1 — Arquitectura avanzada y sistemas distribuidos: JSONB en PostgreSQL

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** El tipo JSONB de PostgreSQL: representación interna, operadores y funciones, SQL/JSON path y funciones estándar SQL/JSON, indexación (GIN, expresiones), almacenamiento (TOAST), estadísticas, validación y criterios de diseño de modelos híbridos relacional–documento
> **Tecnologías:** PostgreSQL 14–18 (subíndices `jsonb['clave']` desde 14; predicado `IS JSON` y constructores SQL/JSON desde 16; `JSON_TABLE`, `JSON_EXISTS`, `JSON_QUERY`, `JSON_VALUE` desde 17). Comparación con el soporte JSON de Oracle Database 19c/21c/23ai (tipo `JSON` nativo desde 21c; vistas de dualidad relacional–JSON en 23ai).

---

## 1. Introducción

### 1.1 Definición

**JSONB** es un tipo de datos de PostgreSQL que almacena documentos JSON en un **formato binario descompuesto**: al insertar, el texto JSON se analiza y se guarda como una estructura ya procesada (claves ordenadas, valores tipados), lo que permite acceder a sus elementos sin volver a analizar el texto, compararlos e **indexarlos**. Coexiste con el tipo **`json`**, que guarda el texto tal cual.

### 1.2 Propósito

- **Almacenar datos semiestructurados** cuyo esquema varía entre filas o cambia con frecuencia (atributos de producto, configuraciones, cargas de eventos, respuestas de API).
- **Combinar** en una sola base de datos el modelo relacional (integridad, transacciones, uniones) con la flexibilidad del modelo de documentos.
- **Consultar e indexar** el contenido del documento con operadores y SQL/JSON path.
- **Intercambiar datos** con aplicaciones y servicios que trabajan con JSON.

### 1.3 Importancia y contexto

JSONB es una de las razones de la adopción de PostgreSQL como base de datos "multimodelo": evita en muchos casos desplegar una base de datos documental aparte. Para el DBA plantea retos específicos: **diseño** (qué va en columnas y qué en el documento), **índices** adecuados, **tamaño** y actualizaciones (TOAST), **estimaciones** del optimizador y **validación** de datos sin esquema. Esta semana inicia el bloque de capacidades avanzadas: JSONB, búsqueda de texto completo (día 2), extensiones (día 3), FDW (día 4) y datos externos (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 `json` frente a `jsonb`

| Aspecto | `json` | `jsonb` |
|---|---|---|
| Almacenamiento | Texto original | Binario descompuesto |
| Coste de inserción | Bajo (solo valida) | Mayor (analiza y convierte) |
| Coste de consulta | Analiza el texto en cada acceso | Acceso directo a elementos |
| Espacios y orden de claves | Conservados | **No** se conservan (claves reordenadas) |
| Claves duplicadas | Conservadas | Se conserva **la última** |
| Igualdad y contención (`=`, `@>`) | No (sin operador de igualdad) | Sí |
| Indexación GIN | No | Sí |
| Uso típico | Conservar el texto exacto (auditoría, firma) | Prácticamente todo lo demás |

Recomendación general: **`jsonb`**, salvo que se necesite reproducir el documento exactamente como llegó.

### 2.2 Tipos de valores JSON y su correspondencia

| JSON | Tipo interno en jsonb | Observación |
|---|---|---|
| `string` | `text` | Unicode; `\u0000` no admitido |
| `number` | `numeric` | Sin pérdida de precisión (a diferencia de muchos lenguajes que usan doble precisión) |
| `true`/`false` | `boolean` | — |
| `null` | (null JSON) | Distinto del `NULL` de SQL |
| `object`, `array` | Contenedores | Anidables |

`jsonb_typeof()` devuelve el tipo de un valor (`object`, `array`, `string`, `number`, `boolean`, `null`).

### 2.3 Operadores principales

| Operador | Significado | Ejemplo | Resultado |
|---|---|---|---|
| `->` | Elemento (devuelve jsonb) | `datos -> 'cliente'` | `{"id": 7, ...}` |
| `->>` | Elemento como texto | `datos ->> 'estado'` | `PAGADO` |
| `#>` / `#>>` | Por ruta (jsonb / texto) | `datos #>> '{cliente,pais}'` | `ES` |
| `jsonb['clave']` (PG 14+) | Subíndice, también en `UPDATE ... SET` | `datos['cliente']['pais']` | `"ES"` |
| `@>` | Contiene | `datos @> '{"estado":"PAGADO"}'` | booleano |
| `<@` | Está contenido en | — | booleano |
| `?` / `?\|` / `?&` | Existe clave (alguna / todas) en el nivel superior | `datos ? 'cupon'` | booleano |
| `\|\|` | Concatenar/fusionar (nivel superior) | `datos \|\| '{"revisado":true}'` | jsonb |
| `-` / `#-` | Eliminar clave/elemento / por ruta | `datos - 'temporal'` | jsonb |
| `@?` / `@@` | Existe resultado de jsonpath / predicado jsonpath | `datos @? '$.lineas[*] ? (@.importe > 100)'` | booleano |

### 2.4 Funciones de construcción y descomposición

| Grupo | Funciones |
|---|---|
| Construcción | `jsonb_build_object`, `jsonb_build_array`, `to_jsonb`, `jsonb_agg`, `jsonb_object_agg`; estándar (PG 16+): `JSON_OBJECT`, `JSON_ARRAY`, `JSON_OBJECTAGG`, `JSON_ARRAYAGG` |
| Modificación | `jsonb_set`, `jsonb_set_lax`, `jsonb_insert`, `jsonb_strip_nulls` |
| Descomposición en filas | `jsonb_each`, `jsonb_each_text`, `jsonb_object_keys`, `jsonb_array_elements`, `jsonb_to_record(set)`, `jsonb_populate_record(set)`, `JSON_TABLE` (PG 17+) |
| SQL/JSON path | `jsonb_path_query`, `jsonb_path_query_array`, `jsonb_path_query_first`, `jsonb_path_exists`, `jsonb_path_match` |
| Estándar SQL/JSON (PG 17+) | `JSON_EXISTS`, `JSON_VALUE`, `JSON_QUERY`, `JSON_TABLE` |
| Validación | `IS JSON [OBJECT\|ARRAY\|SCALAR] [WITH UNIQUE KEYS]` (PG 16+), `jsonb_typeof` |
| Presentación | `jsonb_pretty` |

### 2.5 SQL/JSON path

Lenguaje de rutas del estándar SQL:2016 (PostgreSQL 12+):

```text
 $                       documento raíz
 $.cliente.pais          miembro anidado
 $.lineas[*]             todos los elementos del array
 $.lineas[0 to 2]        rango de elementos
 ? (@.importe > 100)     filtro sobre el elemento actual (@)
 .type(), .size(), .double(), .datetime(), .keyvalue()   métodos
 lax / strict            modo permisivo (por defecto) o estricto ante rutas inexistentes
```

---

## 3. Arquitectura

### 3.1 Representación interna

```text
 Valor jsonb (varlena)
 ├── cabecera: número de elementos y tipo de contenedor (objeto/array/escalar)
 ├── JEntry[]: por cada elemento, tipo y longitud/desplazamiento
 │      (en los objetos, las claves van ordenadas por longitud y luego por bytes → búsqueda binaria)
 └── datos: claves y valores (los contenedores anidados se repiten recursivamente)
```

- La búsqueda de una clave en un objeto es **logarítmica** (claves ordenadas).
- Leer un elemento requiere **descomprimir/destostar el valor completo** si está en TOAST.
- Modificar un elemento implica **reescribir el valor completo** (no hay actualización parcial en disco).

### 3.2 Almacenamiento y TOAST

| Situación | Comportamiento |
|---|---|
| Documento pequeño (< ~2 KB por fila) | En la página de la tabla (en línea) |
| Documento grande | **TOAST**: comprimido (`pglz` o `lz4`, `default_toast_compression`, PG 14+) y/o fuera de línea en la tabla TOAST, troceado |
| Lectura de una clave de un documento TOAST | Recuperar y descomprimir todo el valor |
| `UPDATE` de una clave | Nueva versión de la fila con el documento completo (más WAL, más bloat, sin HOT si cambia una columna indexada) |

Consecuencias de diseño: evitar documentos muy grandes que se actualizan con frecuencia; separar las partes "calientes" (estado, contadores) en columnas normales.

### 3.3 Índices para JSONB

| Índice | Operadores soportados | Tamaño / rendimiento | Uso |
|---|---|---|---|
| **GIN `jsonb_ops`** (por defecto) | `@>`, `?`, `?\|`, `?&`, `@?`, `@@` | Mayor (indexa claves y valores por separado) | Consultas variadas, existencia de claves |
| **GIN `jsonb_path_ops`** | `@>`, `@?`, `@@` | Más pequeño y más rápido para contención (hash de rutas completas) | Búsquedas por contención |
| **B-tree sobre expresión** | `=`, `<`, `>`, `BETWEEN`, `ORDER BY` sobre `(datos->>'campo')` o su conversión | Pequeño, selectivo | Una clave concreta muy consultada, rangos, ordenación |
| **GIN sobre expresión** | Contención sobre un subdocumento | — | Indexar solo una parte del documento |
| **Índice parcial** | Cualquiera, con `WHERE` | Reducido | Subconjunto de filas (`WHERE datos ? 'cupon'`) |
| **Columna generada + índice** | Operadores normales | — | Exponer una clave como columna (`GENERATED ALWAYS AS (...) STORED`) |

Los índices GIN tienen **coste de mantenimiento** en escrituras (lista de pendientes, `fastupdate`, `gin_pending_list_limit`) y no sirven para rangos ni ordenación.

### 3.4 Soporte JSON en Oracle (comparación)

| Aspecto | Oracle |
|---|---|
| Almacenamiento | 12c–19c: `VARCHAR2`/`CLOB`/`BLOB` con restricción `IS JSON`; **21c+: tipo `JSON` nativo** en formato binario **OSON** |
| Consulta | Notación de puntos (`p.datos.cliente.pais`), `JSON_VALUE`, `JSON_QUERY`, `JSON_EXISTS`, `JSON_TABLE` (desde 12c) |
| Índices | Índices de función sobre `JSON_VALUE`; **JSON search index** (índice de búsqueda sobre todo el documento); índices multivalor (21c+) |
| Actualización parcial | `JSON_TRANSFORM` (19c+/21c), actualizaciones parciales en OSON |
| Esquema | Validación con JSON Schema (23ai) |
| Modelo dual | **JSON Relational Duality Views** (23ai): documentos JSON actualizables sobre tablas relacionales |
| API documental | SODA, API compatible con MongoDB (Autonomous/ORDS) |

Los conceptos son paralelos, pero la sintaxis y la implementación difieren: no deben mezclarse.

---

## 4. Funcionamiento interno

### 4.1 Cómo usa el planificador los índices JSONB

| Predicado | ¿Usa índice? |
|---|---|
| `datos @> '{"estado":"PAGADO"}'` | GIN (`jsonb_ops` o `jsonb_path_ops`) |
| `datos ? 'cupon'` | GIN `jsonb_ops` (no `jsonb_path_ops`) |
| `datos ->> 'estado' = 'PAGADO'` | Solo un **B-tree sobre la expresión `(datos->>'estado')`**; el GIN no sirve para este operador |
| `(datos ->> 'total')::numeric > 100` | B-tree sobre la expresión exacta `((datos->>'total')::numeric)` |
| `datos @? '$.lineas[*] ? (@.sku == "A1")'` | GIN (con limitaciones: los filtros de igualdad se aprovechan mejor que los de rango) |
| `datos['estado'] = '"PAGADO"'` | Como `->`: requiere índice de expresión equivalente |

Error clásico: crear un GIN y consultar con `->>` y `=`: el índice no se usa. O se reescribe la consulta como contención, o se crea el índice de expresión.

### 4.2 Estadísticas y estimaciones

- El optimizador **no tiene estadísticas** de las claves internas del documento: para `datos->>'estado' = 'X'` usa una selectividad por defecto (habitualmente 0,5 % para igualdad), lo que produce planes malos con distribuciones sesgadas.
- Soluciones:
  - Un **índice de expresión** genera estadísticas sobre esa expresión (tras `ANALYZE`).
  - `CREATE STATISTICS ... ON (expresión)` (PG 14+) recoge estadísticas sobre expresiones sin crear índice.
  - Exponer las claves importantes como columnas (generadas o normales).

### 4.3 Actualizaciones de documentos

```text
 UPDATE pedidos SET datos = jsonb_set(datos, '{estado}', '"ENVIADO"') WHERE id = 42;
   → lee el documento completo (detoast + descompresión)
   → construye un documento nuevo completo
   → nueva versión de la fila (MVCC), nuevo valor TOAST si es grande, WAL del valor entero
   → actualización de todos los índices GIN afectados
```

Muchas actualizaciones pequeñas sobre documentos grandes son caras: es una señal para normalizar esas claves.

### 4.4 Concurrencia

- El documento es **un único valor**: dos transacciones que modifican claves distintas del mismo documento compiten por la misma fila (bloqueo de fila; la segunda espera y, en `REPEATABLE READ`, puede fallar por serialización).
- Usar operaciones atómicas en el servidor (`jsonb_set`, `||`) en lugar de leer–modificar–escribir desde la aplicación, que pierde actualizaciones concurrentes.

---

## 5. Conceptos técnicos importantes

### 5.1 Cuándo usar JSONB y cuándo columnas

| Columnas relacionales | JSONB |
|---|---|
| Atributos conocidos y estables | Atributos variables, opcionales o muy numerosos |
| Claves ajenas, restricciones, unicidad | Datos sin relaciones con otras tablas |
| Filtros, uniones y agregaciones frecuentes | Consultas ocasionales o por contención |
| Actualizaciones frecuentes de un campo | Documentos que se escriben y se leen enteros |
| Estadísticas precisas necesarias | — |

**Modelo híbrido** recomendado: claves de negocio, campos de filtrado y relaciones en columnas; atributos variables en una columna `jsonb`.

### 5.2 Validación sin esquema rígido

| Técnica | Ejemplo |
|---|---|
| Restricción `CHECK` con tipo | `CHECK (jsonb_typeof(datos) = 'object')` |
| Claves obligatorias | `CHECK (datos ?& ARRAY['tipo','version'])` |
| Tipos de claves | `CHECK (jsonb_typeof(datos->'precio') = 'number')` |
| JSON Schema | Extensiones como `pg_jsonschema` (de terceros): `CHECK (jsonb_matches_schema(esquema, datos))` |
| Versionado del documento | Clave `version` y migraciones por lotes |

### 5.3 Antipatrones

| Antipatrón | Problema |
|---|---|
| "Todo en un JSONB" (tabla con `id` + `datos`) | Sin integridad, sin estadísticas, índices enormes, actualizaciones caras |
| Modelo EAV migrado a JSONB sin revisar las consultas | Consultas lentas sin índices adecuados |
| GIN `jsonb_ops` sobre documentos grandes sin necesidad | Índices mayores que la tabla, escrituras lentas |
| Claves que cambian de tipo entre filas (`"precio": "10"` y `"precio": 10`) | Comparaciones y conversiones fallidas |
| Arrays crecientes dentro de un documento (historial de eventos) | Documento cada vez mayor reescrito en cada `UPDATE` |
| Leer–modificar–escribir desde la aplicación | Actualizaciones perdidas |

### 5.4 Rendimiento: lista de comprobación

- ¿Las consultas usan operadores compatibles con el índice creado? (`EXPLAIN`)
- ¿Las claves más filtradas tienen índice de expresión o columna propia?
- ¿Hay estadísticas sobre las expresiones críticas?
- ¿Qué tamaño medio tienen los documentos? (`pg_column_size(datos)`)
- ¿Se actualizan con frecuencia documentos grandes?
- ¿El índice GIN tiene una lista de pendientes grande? (`pgstatginindex` de la extensión `pgstattuple`)

---

## 6. Ejemplos ilustrativos

### 6.1 Modelo híbrido con validación

```sql
CREATE TABLE productos (
  producto_id  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  sku          text NOT NULL UNIQUE,
  categoria    text NOT NULL,
  precio       numeric(12,2) NOT NULL,
  atributos    jsonb NOT NULL DEFAULT '{}',
  CONSTRAINT atributos_es_objeto CHECK (jsonb_typeof(atributos) = 'object'),
  CONSTRAINT peso_numerico CHECK (NOT atributos ? 'peso_kg' OR jsonb_typeof(atributos->'peso_kg') = 'number')
);

INSERT INTO productos (sku, categoria, precio, atributos) VALUES
 ('TV-55-OLED', 'televisores', 1299.00, '{"pulgadas": 55, "panel": "OLED", "hdmi": 4, "peso_kg": 18.5}'),
 ('ZAP-RUN-42', 'calzado',       89.90, '{"talla": 42, "color": "azul", "uso": ["running", "trail"]}');
```

**Qué representa:** las columnas relacionales llevan la identidad, la categoría y el precio (filtros, unicidad, agregaciones); los atributos que dependen de la categoría van en `jsonb`, con restricciones mínimas que evitan documentos mal formados o tipos incoherentes.

### 6.2 Consultas con operadores, jsonpath y SQL/JSON

```sql
-- Contención (aprovecha GIN)
SELECT sku FROM productos WHERE atributos @> '{"panel": "OLED"}';

-- Clave como texto y conversión
SELECT sku, (atributos->>'pulgadas')::int AS pulgadas
FROM   productos WHERE categoria = 'televisores' AND (atributos->>'pulgadas')::int >= 55;

-- jsonpath: productos con algún uso "trail"
SELECT sku FROM productos WHERE atributos @? '$.uso[*] ? (@ == "trail")';

-- Estándar SQL/JSON (PostgreSQL 17+)
SELECT sku, JSON_VALUE(atributos, '$.peso_kg' RETURNING numeric DEFAULT 0 ON EMPTY) AS peso
FROM   productos;

-- Subíndices (PostgreSQL 14+), también para actualizar
UPDATE productos SET atributos['color'] = '"negro"' WHERE sku = 'ZAP-RUN-42';
```

**Qué representa:** las tres familias de acceso: operadores nativos (contención, extracción), SQL/JSON path y funciones del estándar SQL/JSON; la elección afecta a qué índices se pueden usar.

### 6.3 Indexación adecuada a cada consulta

```sql
-- Contención general: GIN compacto
CREATE INDEX productos_atrib_gin ON productos USING gin (atributos jsonb_path_ops);

-- Clave muy filtrada por rango: B-tree sobre la expresión exacta usada en las consultas
CREATE INDEX productos_pulgadas_idx ON productos (((atributos->>'pulgadas')::int))
  WHERE categoria = 'televisores';

-- Estadísticas sobre una expresión sin índice (PostgreSQL 14+)
CREATE STATISTICS productos_color_st ON (atributos->>'color') FROM productos;
ANALYZE productos;

EXPLAIN (COSTS OFF) SELECT sku FROM productos WHERE atributos @> '{"color": "azul"}';
-- Bitmap Index Scan on productos_atrib_gin
EXPLAIN (COSTS OFF) SELECT sku FROM productos WHERE atributos->>'color' = 'azul';
-- Seq Scan: el GIN no admite ->> con =  (reescribir como @> o crear índice de expresión)
```

**Qué representa:** cada patrón de consulta necesita su índice; el plan revela si el operador usado es compatible. Las estadísticas sobre expresiones mejoran las estimaciones de cardinalidad aunque no haya índice.

### 6.4 Descomponer documentos en filas: `JSON_TABLE` (PostgreSQL 17+)

```sql
SELECT p.pedido_id, l.*
FROM   pedidos p,
       JSON_TABLE(p.datos, '$.lineas[*]'
         COLUMNS (
           n        FOR ORDINALITY,
           sku      text          PATH '$.sku',
           cantidad int           PATH '$.cantidad',
           importe  numeric(12,2) PATH '$.importe' DEFAULT 0 ON EMPTY
         )) AS l
WHERE  p.fecha >= DATE '2026-12-01';

-- Equivalente en versiones anteriores
SELECT p.pedido_id, l.*
FROM   pedidos p
CROSS  JOIN LATERAL jsonb_to_recordset(p.datos->'lineas') AS l(sku text, cantidad int, importe numeric(12,2));
```

**Qué representa:** convertir arrays de un documento en filas relacionales para agregarlos o unirlos con otras tablas; `JSON_TABLE` es la forma estándar (también existe en Oracle con sintaxis muy similar), `jsonb_to_recordset` la alternativa en versiones anteriores.

### 6.5 Diagnóstico de tamaño y actualizaciones

```sql
SELECT count(*)                                         AS filas,
       pg_size_pretty(avg(pg_column_size(atributos))::bigint) AS tam_medio_jsonb,
       pg_size_pretty(max(pg_column_size(atributos))::bigint) AS tam_max_jsonb,
       pg_size_pretty(pg_total_relation_size('productos'))    AS tam_total
FROM   productos;

SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS pct_hot
FROM   pg_stat_user_tables WHERE relname = 'productos';

-- Compresión LZ4 para nuevos valores de la columna (PostgreSQL 14+, si el servidor se compiló con lz4)
ALTER TABLE productos ALTER COLUMN atributos SET COMPRESSION lz4;
```

**Qué representa:** el tamaño almacenado (comprimido) de los documentos y el porcentaje de actualizaciones HOT indican si el diseño JSONB está provocando reescrituras costosas; LZ4 suele comprimir y descomprimir más rápido que pglz (solo afecta a valores nuevos o reescritos).

---

## 7. JSON en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Tipo binario | `jsonb` (desde 9.4) | `JSON` nativo con OSON (21c+); antes texto/LOB con `IS JSON` |
| Acceso | Operadores `->`, `->>`, `@>`, subíndices; jsonpath; SQL/JSON (16–17) | Notación de puntos; `JSON_VALUE`/`QUERY`/`EXISTS`/`TABLE` |
| Índices | GIN (`jsonb_ops`, `jsonb_path_ops`), B-tree de expresión | Índices de función, JSON search index, índices multivalor |
| Actualización parcial | Reescritura del valor (`jsonb_set`, `\|\|`, subíndices) | `JSON_TRANSFORM`, actualización parcial en OSON |
| Validación | `CHECK`, `IS JSON`, extensiones de JSON Schema | `IS JSON`, JSON Schema (23ai) |
| Documento sobre tablas | Vistas con `jsonb_build_object` (solo lectura salvo disparadores) | **Duality Views** actualizables (23ai) |

---

## 8. Enfoque profesional DBA

- **Usar `jsonb`** (no `json`) salvo necesidad de conservar el texto.
- **Diseñar modelos híbridos**: claves, relaciones y filtros frecuentes en columnas; lo variable en JSONB.
- **Crear el índice adecuado al operador** (GIN para contención/existencia, B-tree de expresión para igualdad/rangos/orden) y verificarlo con `EXPLAIN`.
- **Proporcionar estadísticas** (índices o `CREATE STATISTICS` sobre expresiones) para las claves críticas.
- **Controlar el tamaño** de los documentos y evitar actualizaciones frecuentes de documentos grandes.
- **Validar** la estructura con restricciones o JSON Schema y versionar los documentos.
- **Aprovechar SQL/JSON estándar** en versiones recientes para consultas portables.

---

## 9. Consideraciones técnicas

- **`jsonb` no conserva** orden de claves, espacios ni claves duplicadas.
- **El GIN no sirve** para `->>` con `=`, rangos ni ordenación.
- **Las claves internas no tienen estadísticas** sin índices de expresión o estadísticas extendidas.
- **Cada `UPDATE` reescribe** el documento completo.
- **Los documentos grandes** se almacenan en TOAST y se leen enteros.
- **Las funciones SQL/JSON estándar** dependen de la versión (16–17).

---

## 10. Resumen conceptual

- **JSONB**: JSON binario descompuesto, indexable y comparable; `json` conserva el texto.
- **Acceso**: operadores (`->`, `->>`, `#>`, `@>`, `?`, `||`, `-`), subíndices (14+), **SQL/JSON path** y funciones estándar (`JSON_VALUE`, `JSON_TABLE`… 17+).
- **Índices**: GIN `jsonb_ops` / `jsonb_path_ops`, B-tree de expresión, parciales, columnas generadas.
- **Internos**: claves ordenadas, **TOAST** y compresión, reescritura completa en cada actualización, sin estadísticas internas.
- **Diseño**: modelo **híbrido**, validación, evitar antipatrones ("todo en JSONB", arrays crecientes, leer–modificar–escribir).
- Oracle ofrece capacidades equivalentes (tipo `JSON`/OSON, `JSON_TABLE`, search index, Duality Views) con implementación propia.

---

## 11. Referencias y documentación

- [PostgreSQL — JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [PostgreSQL — JSON Functions and Operators](https://www.postgresql.org/docs/current/functions-json.html)
- [PostgreSQL — GIN Indexes (jsonb operator classes)](https://www.postgresql.org/docs/current/gin.html)
- [PostgreSQL — TOAST](https://www.postgresql.org/docs/current/storage-toast.html)
- [PostgreSQL — CREATE STATISTICS](https://www.postgresql.org/docs/current/sql-createstatistics.html)
- [Oracle Database JSON Developer's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/adjsn/)
- [Oracle Database 23ai — JSON-Relational Duality Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/jsnvu/)

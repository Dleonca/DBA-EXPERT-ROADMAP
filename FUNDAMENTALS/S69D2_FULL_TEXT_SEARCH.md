# Semana 69 · Día 2 — Arquitectura avanzada y sistemas distribuidos: Búsqueda de texto completo (Full-text search)

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Búsqueda de texto completo dentro de la base de datos: análisis léxico, normalización, diccionarios, consultas, relevancia, resaltado e indexación en PostgreSQL (`tsvector`/`tsquery`, GIN/GiST, `pg_trgm`, `unaccent`) y en Oracle (Oracle Text: índices CONTEXT, CTXCAT, CTXRULE), y criterios frente a motores de búsqueda externos
> **Tecnologías:** PostgreSQL 14–18 (`websearch_to_tsquery` desde 11; extensiones `pg_trgm`, `unaccent`, `fuzzystrmatch`), Oracle Database 19c/23ai (Oracle Text, incluido en todas las ediciones). Motores externos (Elasticsearch/OpenSearch) solo como referencia.

---

## 1. Introducción

### 1.1 Definición

La **búsqueda de texto completo** (*full-text search*, FTS) localiza documentos que contienen ciertas **palabras o conceptos**, tolerando variaciones lingüísticas (plurales, conjugaciones, mayúsculas, acentos), ignorando palabras sin significado (artículos, preposiciones) y **ordenando por relevancia**. Se diferencia de la búsqueda por patrones (`LIKE '%texto%'`, expresiones regulares), que compara cadenas de caracteres sin comprender el lenguaje y no puede indexarse eficientemente para subcadenas arbitrarias.

### 1.2 Propósito

- **Buscar en texto libre**: descripciones de productos, incidencias, artículos, correos, contratos, historias clínicas.
- **Obtener resultados relevantes** ordenados, con fragmentos resaltados.
- **Evitar un sistema externo** cuando los requisitos de búsqueda son moderados, manteniendo consistencia transaccional con los datos.
- **Complementar** con búsqueda difusa (errores tipográficos, similitud) y por prefijos (autocompletado).

### 1.3 Importancia y contexto

Muchas aplicaciones necesitan un buscador. La pregunta de arquitectura es si basta con las capacidades del motor (PostgreSQL FTS, Oracle Text) o se necesita un motor de búsqueda dedicado. El DBA debe conocer cómo funcionan, cómo indexarlas, su coste de mantenimiento y sus límites. Continúa el bloque de capacidades avanzadas iniciado con JSONB (día 1).

---

## 2. Fundamentos y conceptos

### 2.1 Del texto a los términos indexables

```text
 Texto original:   "Los Clientes reclamaron por las devoluciones tardías"
 1. Análisis léxico (parser):  tokens → Los | Clientes | reclamaron | por | las | devoluciones | tardías
 2. Normalización:             minúsculas, (opcional) eliminación de acentos
 3. Palabras vacías:           se descartan "los", "por", "las"
 4. Lematización/stemming:     clientes → client ; reclamaron → reclam ; devoluciones → devolu ; tardías → tardi
 5. Posiciones:                client:2 reclam:3 devolu:6 tardi:7
```

| Concepto | Descripción |
|---|---|
| **Token** | Fragmento reconocido por el analizador (palabra, número, correo, URL) |
| **Lexema / término** | Forma normalizada que se indexa |
| **Palabras vacías** (*stop words*) | Muy frecuentes y sin valor discriminante |
| **Stemming** | Reducción algorítmica a una raíz (Snowball); rápida, imperfecta |
| **Lematización / diccionarios** | Reducción a la forma canónica con un diccionario (Ispell/Hunspell) |
| **Sinónimos y tesauro** | Equivalencias entre términos y frases |
| **Posiciones** | Permiten búsquedas de frases y proximidad |

### 2.2 Tipos de búsqueda

| Tipo | Ejemplo | PostgreSQL | Oracle Text |
|---|---|---|---|
| Términos con operadores booleanos | devolución Y tardía, NO reembolso | `&`, `\|`, `!` | `AND`, `OR`, `NOT` |
| Frase / proximidad | "devolución tardía" | `<->`, `<N>` | Frase entre llaves, `NEAR` |
| Prefijo | client* | `client:*` | `client%` |
| Estilo buscador web | `devolución -reembolso "plazo legal"` | `websearch_to_tsquery` | Sintaxis de consulta / plantillas |
| Difusa (errores tipográficos) | "devolucion" ~ "devoluzion" | `pg_trgm` (similitud), `fuzzystrmatch` | `FUZZY` |
| Fonética | Suena parecido | `fuzzystrmatch` (soundex, metaphone) | `SOUNDEX` (`!`) |
| Subcadena | `%ucion%` | `pg_trgm` con GIN/GiST | Índice con `SUBSTRING_INDEX` (wordlist) |
| Temática / clasificación | Documentos sobre "finanzas" | — | `ABOUT` (base de conocimiento, solo algunos idiomas), CTXRULE |

### 2.3 Relevancia

| Factor | Descripción |
|---|---|
| Frecuencia del término en el documento | Más apariciones → más relevante |
| Rareza del término en la colección (IDF) | Términos raros discriminan más |
| Proximidad | Términos cercanos entre sí |
| Peso del campo | Coincidencias en el título valen más que en el cuerpo |
| Longitud del documento | Normalización para no favorecer documentos largos |

PostgreSQL (`ts_rank`, `ts_rank_cd`) **no usa estadísticas globales de la colección** (no hay IDF ni BM25 nativos): pondera frecuencia, proximidad, pesos y longitud. Oracle Text calcula `SCORE` con un algoritmo basado en la frecuencia inversa (variante de Salton). Los motores dedicados usan BM25 y permiten ajustes avanzados.

---

## 3. Arquitectura

### 3.1 PostgreSQL: componentes

| Componente | Función |
|---|---|
| `tsvector` | Documento procesado: lexemas ordenados con posiciones y pesos (A, B, C, D) |
| `tsquery` | Consulta procesada: lexemas con operadores `&`, `\|`, `!`, `<->`, prefijos `:*` y pesos |
| `@@` | Operador de coincidencia `tsvector @@ tsquery` |
| Configuraciones de búsqueda (`regconfig`) | `spanish`, `english`, `simple`…: qué analizador y qué diccionarios se aplican a cada tipo de token; `default_text_search_config` |
| Analizador (*parser*) | Divide el texto en tokens tipados (palabra, número, email, url…) |
| Diccionarios | `simple`, `snowball` (stemming), `ispell` (Hunspell), `synonym`, `thesaurus`; en cadena: el primero que reconoce el token decide |
| Funciones | `to_tsvector`, `to_tsquery`, `plainto_tsquery`, `phraseto_tsquery`, `websearch_to_tsquery`, `setweight`, `ts_rank`, `ts_rank_cd`, `ts_headline`, `ts_stat`, `ts_debug` |
| Índices | **GIN** (preferido: búsquedas rápidas, actualización más costosa) o **GiST** (más pequeño, con falsos positivos que se comprueban; útil con muchas actualizaciones) |
| Extensiones | `unaccent` (diccionario que elimina acentos), `pg_trgm` (trigramas: similitud, `LIKE`/`ILIKE`/regex indexados), `fuzzystrmatch`, `dict_xsyn`; de terceros: RUM (ranking y orden por distancia en el índice), extensiones BM25 |

### 3.2 Oracle Text: componentes

| Componente | Función |
|---|---|
| Índice **CONTEXT** | Documentos grandes (texto, LOB, archivos, URL, XML/JSON); consultas con `CONTAINS` y `SCORE`; **mantenimiento asíncrono** por defecto (`SYNC` manual, `ON COMMIT` o `EVERY` intervalo) |
| Índice **CTXCAT** | Textos cortos (títulos, descripciones) combinados con columnas estructuradas; operador `CATSEARCH`; transaccional |
| Índice **CTXRULE** | Clasificación de documentos con reglas (`MATCHES`) |
| Preferencias | *Datastore* (de dónde se lee: columna, varias columnas `MULTI_COLUMN_DATASTORE`, archivos, URL), *filter* (formatos binarios: PDF, Office con `AUTO_FILTER`), *lexer* (`BASIC_LEXER`, `AUTO_LEXER`, `WORLD_LEXER`; acentos `base_letter`), *wordlist* (stemming, fuzzy, prefijos, subcadenas), *stoplist*, *section group* (secciones en HTML/XML/JSON) |
| Paquetes | `CTX_DDL` (preferencias, `SYNC_INDEX`, `OPTIMIZE_INDEX`), `CTX_DOC` (resaltado: `SNIPPET`, `MARKUP`), `CTX_QUERY`, `CTX_REPORT` |
| Tablas internas | `DR$<índice>$I` (términos), `$K`, `$N`, `$R`… |
| Licencia | Incluido en todas las ediciones |

### 3.3 Dentro de la base de datos frente a motor externo

| Criterio | FTS en la base de datos | Motor externo (Elasticsearch/OpenSearch, Solr) |
|---|---|---|
| Consistencia | Transaccional (PostgreSQL; Oracle CTXCAT/`SYNC ON COMMIT`) | Eventual (sincronización por CDC o colas) |
| Operación | Sin componentes adicionales | Otro clúster que operar, sincronizar y asegurar |
| Relevancia | Básica (PostgreSQL sin IDF/BM25) | BM25, ajuste fino, *learning to rank* |
| Funciones | Básicas–intermedias | Facetas, agregaciones, autocompletado avanzado, multilingüe, vectores |
| Escala | Limitada por el servidor | Distribuida |
| Combinación con datos relacionales | Natural (uniones, filtros, permisos/RLS) | Desnormalización necesaria |

Regla práctica: empezar en la base de datos; pasar a un motor dedicado cuando la relevancia, las facetas o el volumen de búsquedas lo exijan.

---

## 4. Funcionamiento interno

### 4.1 Índice invertido

```text
 Término   → lista de documentos (y posiciones)
 client    → {12, 57, 103, 980, ...}
 devolu    → {57, 211, 980, ...}
 tardi     → {57, 4001}
 Consulta "devolu & tardi" → intersección de listas → {57}
```

El GIN de PostgreSQL y las tablas `$I` de Oracle Text son índices invertidos. El GIN de `tsvector` **no almacena posiciones**: las búsquedas de frase (`<->`) recuperan candidatos por el índice y comprueban las posiciones en la fila (*recheck*), lo que lee las filas.

### 4.2 Coste de mantenimiento

| Motor | Comportamiento |
|---|---|
| PostgreSQL GIN | Inserciones en una **lista de pendientes** (`fastupdate`, `gin_pending_list_limit`) que se integra en el índice por vacuum, por exceder el límite o con `gin_clean_pending_list()`; búsquedas más lentas si la lista crece |
| PostgreSQL GiST | Actualización más barata; búsquedas con comprobación |
| Oracle CONTEXT | Cambios encolados (`DR$PENDING`) hasta `SYNC`; el índice se **fragmenta** con sincronizaciones frecuentes → `CTX_DDL.OPTIMIZE_INDEX` (FAST, FULL, REBUILD) periódico |
| Oracle CTXCAT | Mantenimiento transaccional (más coste en DML) |

### 4.3 Configuración de idioma y consistencia

- El `tsvector` y la `tsquery` deben construirse **con la misma configuración**: si los documentos se indexan con `spanish` y la consulta usa `english`, las raíces no coinciden.
- Un índice de expresión debe usar la configuración **explícita** (`to_tsvector('spanish', texto)`): la versión de un argumento depende de `default_text_search_config` y no es inmutable, por lo que no puede indexarse.
- Contenido multilingüe: columna con el idioma y configuración por fila (`to_tsvector(idioma::regconfig, texto)`) o un `tsvector` por idioma.

### 4.4 Ranking y rendimiento

- El ranking (`ts_rank`) se calcula **por fila coincidente** leyendo el `tsvector`: ordenar por relevancia millones de coincidencias es costoso (el índice GIN no ordena).
- Estrategias: limitar los candidatos con filtros selectivos, almacenar el `tsvector` en una columna (evita recalcularlo), RUM (orden en el índice), o un motor dedicado para búsquedas masivas ordenadas.
- `ts_headline` es caro (procesa el documento original): aplicarlo solo a las filas finales (`LIMIT` antes del resaltado).

---

## 5. Conceptos técnicos importantes

### 5.1 Diseño en PostgreSQL

| Decisión | Recomendación |
|---|---|
| ¿Columna `tsvector` o índice de expresión? | Columna generada `STORED` cuando se combinan varios campos con pesos o se necesita ranking (evita recalcular); índice de expresión para casos simples |
| Pesos | Título A, resumen B, cuerpo C/D con `setweight` |
| Acentos | Configuración propia con `unaccent` antes del stemming |
| Consultas de usuarios | `websearch_to_tsquery` (tolera la sintaxis libre sin errores de sintaxis) |
| Errores tipográficos | `pg_trgm` (`similarity`, `%`, `word_similarity`) como complemento o sugerencia "¿quiso decir…?" |
| Autocompletado | Prefijos (`:*`) o trigramas |

### 5.2 Diseño en Oracle Text

| Decisión | Recomendación |
|---|---|
| Tipo de índice | CONTEXT para documentos; CTXCAT para textos cortos con filtros estructurados (o CONTEXT con *filter by*/*order by*) |
| Sincronización | `SYNC (ON COMMIT)` si se necesita inmediatez (más fragmentación); `SYNC (EVERY ...)` o manual para cargas masivas |
| Optimización | `OPTIMIZE_INDEX` programado; supervisar fragmentación (`CTX_REPORT.INDEX_STATS`) |
| Varias columnas | `MULTI_COLUMN_DATASTORE` o `USER_DATASTORE` |
| Documentos binarios | `AUTO_FILTER` |
| Acentos y mayúsculas | Atributos del `BASIC_LEXER` (`base_letter`, `mixed_case`) |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| `LIKE '%palabra%'` sobre texto largo sin índice | Recorridos completos; sin lingüística |
| `to_tsvector(texto)` sin configuración en el índice | Índice no creable o no usado |
| Configuración distinta en documentos y consultas | Resultados vacíos o incompletos |
| `to_tsquery` con texto del usuario | Errores de sintaxis por caracteres especiales (usar `websearch_to_tsquery`/`plainto_tsquery`) |
| Ordenar por `ts_rank` todas las coincidencias | Consultas lentas con términos frecuentes |
| `ts_headline` sobre todas las filas | CPU desperdiciada |
| Oracle CONTEXT sin `SYNC` | Documentos nuevos invisibles para la búsqueda |
| Oracle CONTEXT sin optimizar | Índice fragmentado y lento |

### 5.4 Búsqueda léxica y búsqueda semántica

La FTS clásica es **léxica** (coincidencia de términos). La búsqueda **semántica** con vectores de *embeddings* (pgvector en PostgreSQL, AI Vector Search en Oracle 23ai) encuentra significado parecido aunque no coincidan las palabras. Las arquitecturas modernas combinan ambas (**búsqueda híbrida**: unir y reordenar resultados léxicos y vectoriales). Se verá con las extensiones (día 3).

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración en español sin acentos (PostgreSQL)

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;

CREATE TEXT SEARCH CONFIGURATION es_sin_acentos (COPY = spanish);
ALTER TEXT SEARCH CONFIGURATION es_sin_acentos
  ALTER MAPPING FOR hword, hword_part, word WITH unaccent, spanish_stem;

SELECT to_tsvector('es_sin_acentos', 'Las devoluciones tardías generaron reclamaciones');
-- 'devolu':2 'gener':4 'reclam':5 'tardi':3

-- Limitación: algunas reglas del stemmer español necesitan el acento
SELECT to_tsvector('es_sin_acentos', 'devolución devoluciones');    -- 'devolu':2 'devolucion':1  (no coinciden)
SELECT to_tsvector('spanish',        'devolución devoluciones');    -- 'devolu':1,2

SELECT * FROM ts_debug('es_sin_acentos', 'devoluciones tardías');   -- diccionario aplicado a cada token
```

**Qué representa:** una configuración propia que elimina acentos antes del stemming en español, de modo que "tardía" y "tardia" coinciden; `ts_debug` muestra cómo se procesa cada token. Quitar el acento antes del stemming tiene un precio: «devolución» y «devoluciones» dejan de compartir raíz. Por eso los ejemplos siguientes indexan y consultan con **las dos** configuraciones: `spanish` (singular y plural con acentos) y `es_sin_acentos` (textos o búsquedas sin acentos).

### 6.2 Columna generada con pesos e índice GIN

```sql
CREATE TABLE incidencias (
  incidencia_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  titulo        text NOT NULL,
  descripcion   text,
  creada        timestamptz NOT NULL DEFAULT now(),
  busqueda      tsvector GENERATED ALWAYS AS (
                  setweight(to_tsvector('spanish',        coalesce(titulo, '')), 'A') ||
                  setweight(to_tsvector('es_sin_acentos', coalesce(titulo, '')), 'A') ||
                  setweight(to_tsvector('spanish',        coalesce(descripcion, '')), 'C') ||
                  setweight(to_tsvector('es_sin_acentos', coalesce(descripcion, '')), 'C')
                ) STORED
);
CREATE INDEX incidencias_busqueda_gin ON incidencias USING gin (busqueda);
```

**Qué representa:** el `tsvector` se calcula una vez al escribir, con más peso para el título; el índice GIN acelera la coincidencia. La configuración personalizada se usa en una expresión generada porque `to_tsvector` con configuración explícita es inmutable.

### 6.3 Búsqueda estilo buscador con ranking y resaltado

```sql
WITH q AS (SELECT websearch_to_tsquery('spanish',        'devolución tardía -reembolso')
               || websearch_to_tsquery('es_sin_acentos', 'devolución tardía -reembolso') AS consulta),
candidatos AS (
  SELECT i.incidencia_id, i.titulo, i.descripcion,
         ts_rank_cd(i.busqueda, q.consulta) AS relevancia
  FROM   incidencias i, q
  WHERE  i.busqueda @@ q.consulta
    AND  i.creada >= now() - interval '1 year'
  ORDER  BY relevancia DESC
  LIMIT  20)
SELECT c.incidencia_id, c.titulo, round(c.relevancia::numeric, 3) AS relevancia,
       ts_headline('spanish', c.descripcion, q.consulta,
                   'StartSel=<b>, StopSel=</b>, MaxFragments=2, MaxWords=20') AS fragmento
FROM   candidatos c, q
ORDER  BY c.relevancia DESC;
```

**Qué representa:** la consulta procesada con las dos configuraciones y unida con `||` (basta que coincida una), la consulta del usuario en sintaxis libre (términos, exclusión con `-`, frases entre comillas), el ranking por densidad de cobertura, un filtro relacional que reduce candidatos y el resaltado aplicado solo a los 20 resultados finales.

### 6.4 Búsqueda difusa y por subcadena con trigramas

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX clientes_nombre_trgm ON clientes USING gin (nombre gin_trgm_ops);

-- Tolerante a errores tipográficos
SELECT nombre, similarity(nombre, 'Fernandes Lopez') AS sim
FROM   clientes WHERE nombre % 'Fernandes Lopez'
ORDER  BY sim DESC LIMIT 10;

-- LIKE/ILIKE con comodín inicial, ahora indexable
SELECT nombre FROM clientes WHERE nombre ILIKE '%ández%';
```

**Qué representa:** los trigramas complementan la FTS: encuentran nombres con errores ortográficos y permiten indexar búsquedas de subcadenas que un B-tree no puede atender. El umbral de `%` se ajusta con `pg_trgm.similarity_threshold`.

### 6.5 Oracle Text: índice CONTEXT sobre varias columnas

```sql
BEGIN
  CTX_DDL.CREATE_PREFERENCE('inc_ds', 'MULTI_COLUMN_DATASTORE');
  CTX_DDL.SET_ATTRIBUTE('inc_ds', 'COLUMNS', 'titulo, descripcion');
  CTX_DDL.CREATE_PREFERENCE('inc_lexer', 'BASIC_LEXER');
  CTX_DDL.SET_ATTRIBUTE('inc_lexer', 'BASE_LETTER', 'YES');          -- ignorar acentos
  CTX_DDL.CREATE_PREFERENCE('inc_wl', 'BASIC_WORDLIST');
  CTX_DDL.SET_ATTRIBUTE('inc_wl', 'STEMMER', 'SPANISH');
  CTX_DDL.SET_ATTRIBUTE('inc_wl', 'PREFIX_INDEX', 'TRUE');
END;
/

CREATE INDEX incidencias_ctx ON incidencias (descripcion)
  INDEXTYPE IS CTXSYS.CONTEXT
  PARAMETERS ('DATASTORE inc_ds LEXER inc_lexer WORDLIST inc_wl STOPLIST CTXSYS.DEFAULT_STOPLIST
               SYNC (EVERY "SYSDATE + 5/1440")');

SELECT incidencia_id, titulo, SCORE(1) AS relevancia
FROM   incidencias
WHERE  CONTAINS(descripcion, '$devolucion AND tardia NOT reembolso', 1) > 0
ORDER  BY SCORE(1) DESC
FETCH  FIRST 20 ROWS ONLY;

-- Mantenimiento programado
EXEC CTX_DDL.OPTIMIZE_INDEX('incidencias_ctx', 'FULL', maxtime => 60);
```

**Qué representa:** el equivalente en Oracle: datastore de varias columnas, lexer sin acentos, stemming en español (`$` aplica el stemming al término), sincronización cada 5 minutos (los cambios son visibles para la búsqueda con ese retraso) y optimización periódica para reducir la fragmentación. La sincronización `EVERY` requiere el privilegio `CREATE JOB`.

---

## 7. Búsqueda de texto completo en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle Text |
|---|---|---|
| Tipos/índices | `tsvector` + GIN/GiST; `pg_trgm` | CONTEXT, CTXCAT, CTXRULE |
| Consulta | `@@` con `tsquery`; `websearch_to_tsquery` | `CONTAINS`, `CATSEARCH`, `MATCHES` |
| Relevancia | `ts_rank`, `ts_rank_cd` (sin IDF) | `SCORE` (con frecuencia inversa) |
| Resaltado | `ts_headline` | `CTX_DOC.SNIPPET`/`MARKUP` |
| Lingüística | Configuraciones, Snowball, Ispell, sinónimos, tesauro, `unaccent` | Lexers, stemmers, fuzzy, soundex, tesauro, `ABOUT` |
| Documentos binarios | No (extraer el texto fuera) | `AUTO_FILTER` (PDF, Office…) |
| Consistencia | Transaccional | CONTEXT asíncrono (`SYNC`); CTXCAT transaccional |
| Mantenimiento | Vacuum/lista de pendientes GIN | `SYNC_INDEX`, `OPTIMIZE_INDEX` |

---

## 8. Enfoque profesional DBA

- **Elegir FTS en la base de datos** cuando los requisitos sean moderados; documentar los criterios para pasar a un motor dedicado.
- **Definir la configuración lingüística** (idioma, acentos, sinónimos) y usarla de forma coherente en índices y consultas.
- **Almacenar el `tsvector`** (columna generada) cuando haya varios campos, pesos o ranking.
- **Indexar** con GIN (o GiST con muchas escrituras) y complementar con `pg_trgm`.
- **Controlar el coste** del ranking y del resaltado (filtros selectivos, `LIMIT` antes de `ts_headline`).
- **En Oracle Text**, planificar sincronización y optimización, y supervisar la fragmentación.
- **Valorar la búsqueda híbrida** (léxica + vectorial) para casos semánticos.

---

## 9. Consideraciones técnicas

- **La configuración de búsqueda** debe ser explícita en índices de expresión.
- **El ranking de PostgreSQL** no usa estadísticas globales (sin IDF/BM25 nativos).
- **El GIN de `tsvector`** no almacena posiciones: las frases requieren comprobación en la fila.
- **Los índices CONTEXT** son asíncronos por defecto y se fragmentan.
- **`LIKE '%...%'`** solo se indexa con trigramas (`pg_trgm`) o índices de subcadenas.
- **Los diccionarios Ispell/Hunspell** deben instalarse en el servidor (archivos en `tsearch_data`).

---

## 10. Resumen conceptual

- **FTS**: búsqueda lingüística de términos con relevancia, frente a la comparación de cadenas de `LIKE`.
- **Proceso**: análisis léxico → normalización → palabras vacías → stemming/diccionarios → lexemas con posiciones → **índice invertido**.
- **PostgreSQL**: `tsvector`, `tsquery`, `@@`, configuraciones y diccionarios, `websearch_to_tsquery`, `setweight`, `ts_rank(_cd)`, `ts_headline`, GIN/GiST, `unaccent`, `pg_trgm`.
- **Oracle Text**: CONTEXT (asíncrono, `SYNC`/`OPTIMIZE`), CTXCAT, CTXRULE, preferencias (datastore, filter, lexer, wordlist, stoplist), `CONTAINS`/`SCORE`.
- **Arquitectura**: en la base de datos para requisitos moderados y consistencia transaccional; motor dedicado para relevancia avanzada, facetas y escala; búsqueda **híbrida** con vectores.

---

## 11. Referencias y documentación

- [PostgreSQL — Full Text Search](https://www.postgresql.org/docs/current/textsearch.html)
- [PostgreSQL — Text Search Functions and Operators](https://www.postgresql.org/docs/current/functions-textsearch.html)
- [PostgreSQL — pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
- [PostgreSQL — unaccent](https://www.postgresql.org/docs/current/unaccent.html)
- [Oracle Text Application Developer's Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/ccapp/)
- [Oracle Text Reference 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/ccref/)
- Manning, C.; Raghavan, P.; Schütze, H. *Introduction to Information Retrieval* (Cambridge University Press, 2008)

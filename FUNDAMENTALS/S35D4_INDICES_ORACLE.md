# Índices en Oracle

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** lo esencial de los índices y las diferencias con PostgreSQL (claves `NULL`, índices invisibles, `ONLINE`) se estudiaron en [S13D1](S13D1_SQL_TUNING_BASICO.md) (secciones 2.5 y 2.6); los métodos de acceso en los planes, en [S13D3](S13D3_PLANES_EJECUCION.md); el *clustering factor* en el coste, en [S32D3](S32D3_CBO.md); el mantenimiento (`REBUILD`, `COALESCE`, `SHRINK`, `UNUSABLE`), en [S25D2](S25D2_SEGMENTOS.md) (secciones 3.3 y 6.7); las divisiones 50/50 y 90/10, en [S34D4](S34D4_ESPACIO.md) (sección 3.3); el bloque de índice, en [S34D3](S34D3_BLOQUES.md) (sección 3.1); las claves foráneas sin índice, en [S11D5](S11D5_LOCKS_DEADLOCKS.md). Este documento recorre el **catálogo de índices de Oracle** desde dentro: la **estructura del B*-tree** (raíz, ramas, hojas, `BLEVEL`) y el formato de sus entradas (índices **únicos** frente a **no únicos**, `ROWID` restringido y extendido); los **recorridos** que permite cada estructura; las **estadísticas** del índice y el ***clustering factor***; los índices de **clave inversa**, **descendentes** y **basados en funciones**; la **compresión** (de prefijos y avanzada); los índices ***bitmap*** y ***bitmap join***; las **tablas organizadas por índice** (IOT); los índices **particionados** (locales, globales, mantenimiento asíncrono, indexación parcial); los índices **invisibles**, varios índices sobre las mismas columnas; los índices de **dominio**, **JSON** multivalor y **vectoriales** (23ai); la **indexación automática**; y el **seguimiento de uso**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Oracle ofrece una familia de índices más amplia que la de casi cualquier otro motor relacional, y cada tipo tiene un perfil de uso preciso:

- el B*-tree para OLTP;
- el *bitmap* para almacenes de datos;
- la IOT para tablas que se leen siempre por clave;
- los índices locales y globales para tablas particionadas;
- los índices de dominio para texto, espacial y vectores.

Elegir mal tiene consecuencias serias. Un índice *bitmap* en una tabla OLTP provoca **bloqueos masivos**. Un índice global en una tabla particionada encarece cada operación de partición. Un índice de clave inversa elimina la contención, pero también los recorridos por rango. Este documento estudia la estructura y el comportamiento de cada tipo para decidir con fundamento.

---

## 2. Fundamentos y conceptos

### 2.1. Estructura del B*-tree

| Nivel | Contenido |
| --- | --- |
| **Raíz** | Bloque superior; en índices pequeños, la raíz es también la única hoja |
| **Ramas** (*branch*) | Entradas con un **prefijo mínimo** de la clave que separa los hijos y la dirección del bloque hijo |
| **Hojas** (*leaf*) | Entradas completas (clave + `ROWID`), ordenadas, en una **lista doblemente enlazada** |
| **`BLEVEL`** | Niveles de ramas por encima de las hojas (`BLEVEL = 0`: solo una hoja); altura = `BLEVEL + 1`; rara vez supera 3 o 4 |
| Equilibrio | Todas las hojas a la misma profundidad; el árbol crece por la raíz al dividirse |
| Claves totalmente `NULL` | **No se indexan** ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 2.6) |

### 2.2. Entradas: índices únicos frente a no únicos

| Tipo | Formato de la entrada de hoja |
| --- | --- |
| **Único** | Cabecera (indicadores, byte de bloqueo) + **clave** + `ROWID` como **dato** asociado |
| **No único** | El **`ROWID` forma parte de la clave**: las entradas duplicadas se ordenan por `ROWID` (todas las entradas son únicas internamente) |
| `ROWID` restringido (6 bytes) | En índices de tablas no particionadas y en índices **locales** (el objeto está implícito) |
| `ROWID` extendido (10 bytes) | En índices **globales** de tablas particionadas (debe indicar la partición) |
| Restricciones y su índice | Una `PRIMARY KEY` o `UNIQUE` puede apoyarse en un índice **no único** (obligatorio si la restricción es `DEFERRABLE`) |

### 2.3. Recorridos (rutas de acceso)

| Recorrido | Descripción | Cuándo |
| --- | --- | --- |
| `INDEX UNIQUE SCAN` | Descenso hasta una entrada | Igualdad sobre todas las columnas de un índice único |
| `INDEX RANGE SCAN` (`DESCENDING`) | Descenso y avance por las hojas | Rangos, igualdad en índices no únicos, prefijos |
| `INDEX FULL SCAN` | Recorre todas las hojas **en orden**, bloque a bloque | Cuando el orden evita una ordenación |
| `INDEX FAST FULL SCAN` | Lee **todos los bloques** del índice con lecturas multibloque, sin orden (puede ser paralelo) | El índice cubre la consulta y es menor que la tabla |
| `INDEX SKIP SCAN` | Divide el índice en subíndices por los valores de la primera columna | Primera columna con pocos valores y sin predicado |
| `INDEX FULL SCAN (MIN/MAX)` | Solo el extremo del índice | `MIN`/`MAX` de la columna indexada |
| ***Index join*** | Unión *hash* de varios índices de la misma tabla | Entre todos cubren la consulta |
| `TABLE ACCESS BY INDEX ROWID BATCHED` | Acceso a la tabla agrupando `ROWID` por bloque | Reduce lecturas aleatorias (12c+) |

### 2.4. Estadísticas del índice

| Estadística (`DBA_INDEXES`) | Significado |
| --- | --- |
| `BLEVEL` | Niveles de ramas |
| `LEAF_BLOCKS` | Bloques hoja |
| `DISTINCT_KEYS` | Claves distintas |
| `AVG_LEAF_BLOCKS_PER_KEY` | Hojas por valor de clave |
| `AVG_DATA_BLOCKS_PER_KEY` | Bloques de tabla por valor de clave |
| **`CLUSTERING_FACTOR`** | Número de veces que, al recorrer el índice en orden, cambia el bloque de tabla: entre el número de **bloques** de la tabla (ideal) y el número de **filas** (peor caso) |
| `NUM_ROWS`, `LAST_ANALYZED` | Filas y fecha de las estadísticas |

| *Clustering factor* | Detalle |
| --- | --- |
| Uso en el coste | El coste de acceso a la tabla por un rango ≈ `CLUSTERING_FACTOR × selectividad` ([S32D3](S32D3_CBO.md)) |
| Por qué puede ser engañoso | Con ASSM, las inserciones concurrentes reparten filas consecutivas entre bloques distintos ([S34D4](S34D4_ESPACIO.md), sección 2.2): el *clustering factor* parece malo aunque las filas estén en un puñado de bloques que estarán en la caché |
| Corrección | Preferencia de estadísticas **`TABLE_CACHED_BLOCKS`** (12c+): cuenta un bloque como "ya visitado" si aparece entre los últimos N bloques |
| Mejorarlo de verdad | Reorganizar la tabla en el orden del índice (`MOVE` con `ORDER BY` vía CTAS, *attribute clustering* 12c+), o usar una IOT; solo puede ser bueno para **un** orden |

---

## 3. Arquitectura y componentes

### 3.1. Variantes de B*-tree

| Variante | Detalle | Uso / precaución |
| --- | --- | --- |
| **Clave inversa** (`REVERSE`) | Invierte los bytes de la clave: valores consecutivos van a hojas distintas | Elimina la **hoja caliente** de claves crecientes (`buffer busy waits`, `enq: TX - index contention`, `gc buffer busy` en RAC); **impide los recorridos por rango** |
| **Descendente** (`DESC`) | Implementado como índice basado en función (`SYS_OP_DESCEND`) | Índices compuestos con órdenes mixtos (`a ASC, b DESC`); para un solo sentido no hace falta (recorrido descendente) |
| **Basado en funciones** | Indexa una expresión; crea una **columna virtual oculta** (`SYS_NC...$`) | La consulta debe usar la misma expresión; funciones `DETERMINISTIC`; recoger estadísticas de la columna oculta (`METHOD_OPT ... FOR ALL HIDDEN COLUMNS`) |
| Sobre **columna virtual** | Igual, pero con una columna con nombre | Más legible y con estadísticas propias |
| **Compresión de prefijos** (`COMPRESS n`) | Las primeras n columnas repetidas se guardan una vez por bloque | Índices compuestos con columnas iniciales repetitivas; sin licencia adicional |
| **Compresión avanzada** (`COMPRESS ADVANCED LOW/HIGH`) | Compresión automática por bloque (LOW, 12.1) o más agresiva (HIGH, 12.2) | Requiere la opción **Advanced Compression** |

### 3.2. Índices *bitmap*

| Aspecto | Detalle |
| --- | --- |
| Estructura | B-tree cuyas entradas son **clave + `ROWID` inicial + `ROWID` final + mapa de bits comprimido** (un bit por fila posible del rango) |
| Ventaja | Muy compactos para columnas con pocos valores distintos (y no solo esas); combinación eficiente de condiciones (`BITMAP AND`, `OR`, `MINUS`), recuentos sin tocar la tabla |
| **Bloqueo** | Modificar una fila bloquea la **entrada de bitmap completa** (miles de filas): DML concurrente se serializa y produce deadlocks |
| Uso | **Almacenes de datos** con cargas por lotes; nunca en tablas OLTP con DML concurrente |
| Transformación en estrella | Usa índices *bitmap* en las claves foráneas de la tabla de hechos ([S32D3](S32D3_CBO.md)) |
| ***Bitmap join index*** | Índice *bitmap* sobre la tabla de hechos con columnas de una **dimensión** (precalcula la unión) |
| Edición | Solo **Enterprise Edition** |
| Conversión | El optimizador puede convertir `ROWID` de índices B-tree a *bitmap* (`BITMAP CONVERSION FROM ROWIDS`) para combinarlos |

### 3.3. Tablas organizadas por índice (IOT)

| Aspecto | Detalle |
| --- | --- |
| Estructura | La tabla **es** el índice de clave primaria: las filas completas están en las hojas, ordenadas por la clave |
| Ventajas | Acceso por clave sin lectura adicional de tabla; datos **agrupados** por la clave (rangos de la misma clave en pocos bloques); sin duplicar la clave en tabla e índice |
| Desbordamiento | `PCTTHRESHOLD` e `INCLUDING`: columnas que no caben o poco usadas van a un **segmento de desbordamiento** |
| Índices secundarios | Usan **`ROWID` lógicos** (clave primaria + una "suposición" del bloque físico); si la fila se movió por divisiones, la suposición falla y se busca por clave (`PCT_DIRECT_ACCESS` en `DBA_INDEXES`) |
| Inconvenientes | Inserciones en orden aleatorio de clave → divisiones; claves grandes encarecen los índices secundarios |
| Uso | Tablas de búsqueda, tablas de relación, datos que se leen por prefijo de clave |

### 3.4. Índices de tablas particionadas

| Tipo | Detalle | Mantenimiento ante operaciones de partición |
| --- | --- | --- |
| **Local** | Particionado igual que la tabla (una partición de índice por partición de tabla) | Afecta solo a la partición implicada: preferido |
| Local **con prefijo** | La clave de partición es la primera columna del índice | — |
| Local **sin prefijo** | No empieza por la clave de partición: las búsquedas sin la clave de partición recorren todas las particiones del índice | — |
| **Global particionado** | Particionado de forma independiente (por rango o *hash*) | Afectado por `DROP`/`TRUNCATE`/`SPLIT` de particiones de la tabla |
| **Global no particionado** | Un solo índice para toda la tabla | Igual |
| `UPDATE INDEXES` / `UPDATE GLOBAL INDEXES` | Mantiene los índices durante la operación (más lenta, pero sin `UNUSABLE`) | — |
| **Mantenimiento asíncrono de índices globales** (12c+) | `DROP`/`TRUNCATE PARTITION ... UPDATE GLOBAL INDEXES` solo cambia metadatos; las entradas huérfanas se limpian después (trabajo `SYS.PMO_DEFERRED_GIDX_MAINT_JOB` o `DBMS_PART.CLEANUP_GIDX`) | `ORPHANED_ENTRIES` en `DBA_INDEXES` |
| Índices únicos | Locales solo si incluyen la clave de partición; si no, deben ser globales | — |
| **Indexación parcial** (12c+) | Particiones con `INDEXING OFF`; `CREATE INDEX ... INDEXING PARTIAL` indexa solo las particiones con `INDEXING ON` | Por ejemplo, indexar solo los datos recientes ([S35D2](S35D2_INDICES_PARCIALES.md)) |

### 3.5. Otros tipos y funciones

| Tipo / función | Detalle |
| --- | --- |
| **Invisible** | Se mantiene pero el optimizador lo ignora (salvo `OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE` en la sesión) |
| **Varios índices sobre las mismas columnas** (12c+) | Permitidos si difieren en tipo, unicidad o particionado y solo uno es visible: cambiar de tipo de índice sin quedarse sin índice |
| **`UNUSABLE`** | No se mantiene; su segmento se libera (11gR2+); el optimizador lo ignora |
| **Dominio** | Implementados por *cartuchos*: **Oracle Text** (`CONTEXT`, `CTXCAT`, `CTXRULE`), **Spatial** (R-tree), definidos por el usuario |
| **JSON** | Índices basados en funciones sobre `JSON_VALUE`; **índice de búsqueda JSON** (`CREATE SEARCH INDEX ... FOR JSON`); **índices multivalor** sobre arreglos JSON (21c+) |
| **Vectoriales** (23ai+) | Para **AI Vector Search** sobre el tipo `VECTOR`: índice en memoria de **grafo de vecinos** (HNSW) o de **particiones de vecinos** (IVF), aproximados, con una precisión objetivo |
| **Indexación automática** (19c+) | `DBMS_AUTO_INDEX`: crea índices candidatos invisibles, los verifica con la carga real y los hace visibles o los descarta; disponibilidad según plataforma y licencia (en 19c, Exadata y Autonomous; consultar la guía de licencias de la versión) |
| **Seguimiento de uso** (12.2+) | `DBA_INDEX_USAGE` y `V$INDEX_USAGE_INFO`: accesos, filas devueltas por rangos, último uso; el seguimiento por defecto es **muestreado** |

---

## 4. Funcionamiento interno

### 4.1. Bitmap en OLTP: el bloqueo que no se ve

```text
Tabla pedidos con índice bitmap sobre estado (3 valores); 10 M filas
Sesión A: UPDATE pedidos SET estado = 'ENVIADO' WHERE id = 100;
  → bloquea la fila 100 Y la entrada de bitmap de 'PENDIENTE' que cubre el rango de ROWID de la fila 100
    Y la de 'ENVIADO' de ese rango (pueden ser miles de filas)
Sesión B: UPDATE pedidos SET estado = 'ENVIADO' WHERE id = 101;   (otra fila, mismo rango)
  → espera a A: enq: TX - row lock contention, aunque las filas son distintas
Con cientos de sesiones: colas y deadlocks (ORA-00060 con grafo en modo S/X sobre TX)
Solución: B-tree (o ningún índice) sobre columnas de baja cardinalidad en OLTP
```

### 4.2. Hoja caliente y clave inversa

```text
Clave = secuencia; 300 sesiones insertando: todas van a la hoja más a la derecha
→ buffer busy waits / enq: TX - index contention (divisiones 90/10 en el extremo) / gc buffer busy en RAC
Opciones:
  REVERSE        → reparte las inserciones; pierde rangos (WHERE id BETWEEN ... ya no usa el índice)
  Índice particionado global por hash (p. ej. 16 particiones) → 16 puntos de inserción; conserva igualdad
  Secuencias escalables (18c+, SCALE): prefijo por instancia y sesión → claves no consecutivas entre sesiones
```

---

## 5. Conceptos técnicos importantes

### 5.1. Elegir el tipo de índice

| Situación | Elección |
| --- | --- |
| OLTP, igualdad y rangos | B*-tree (compuesto, con compresión de prefijos si procede) |
| Expresión en el predicado | Basado en funciones o sobre columna virtual |
| Inserciones masivas concurrentes por clave creciente | Particionado *hash* global, secuencias escalables o clave inversa (si no hay rangos) |
| Almacén de datos, filtros combinados, poca concurrencia de DML | *Bitmap* (y *bitmap join*) |
| Tabla leída siempre por clave primaria o por prefijo | IOT |
| Tabla particionada | Local siempre que sea posible; global solo si las consultas no incluyen la clave de partición y la unicidad lo exige |
| Solo datos recientes indexados | Indexación parcial por particiones |
| Texto, espacial, JSON, vectores | Índices de dominio, JSON o vectoriales |
| Probar quitar un índice | Invisible antes de eliminarlo |

### 5.2. Oracle frente a PostgreSQL

| Necesidad | Oracle | PostgreSQL |
| --- | --- | --- |
| Índice estándar | B*-tree | B-tree ([S35D1](S35D1_BTREE_AVANZADO.md)) |
| Combinar condiciones en almacén | *Bitmap* (estructura persistente) | Combinación de *bitmaps* en memoria a partir de cualquier índice |
| Tabla agrupada por clave | IOT | `CLUSTER` puntual; sin mantenimiento del orden |
| Índice con predicado | Emulación ([S35D2](S35D2_INDICES_PARCIALES.md)) | Nativo |
| Columnas no clave | — | `INCLUDE` |
| Índices invertidos y de geometría | Dominio (Text, Spatial) | GIN, GiST ([S35D3](S35D3_GIN_GIST.md)) |
| Índices de tablas particionadas | Locales, globales, indexación parcial | Solo "locales" (un índice por partición) |
| Probar sin el índice | Invisible | `hypopg` o eliminar en una transacción de prueba |

---

## 6. Ejemplos ilustrativos

### 6.1. Estadísticas de los índices de una tabla

```sql
SELECT index_name, index_type, uniqueness, blevel, leaf_blocks, distinct_keys, clustering_factor,
       num_rows, compression, visibility, status, partitioned
FROM   dba_indexes WHERE owner = 'VENTAS' AND table_name = 'PEDIDOS';
SELECT blocks, num_rows FROM dba_tables WHERE owner = 'VENTAS' AND table_name = 'PEDIDOS';
-- CLUSTERING_FACTOR cerca de BLOCKS = buen agrupamiento; cerca de NUM_ROWS = malo
```

### 6.2. *Clustering factor* realista con `TABLE_CACHED_BLOCKS`

```sql
EXEC DBMS_STATS.SET_TABLE_PREFS('VENTAS', 'PEDIDOS', 'TABLE_CACHED_BLOCKS', '16');
EXEC DBMS_STATS.GATHER_INDEX_STATS('VENTAS', 'PEDIDOS_CLIENTE_IX');
```

### 6.3. Índice basado en funciones y columna oculta

```sql
CREATE INDEX ventas.cliente_email_ix ON ventas.clientes (LOWER(email));
SELECT column_name, hidden_column, virtual_column, data_default
FROM   dba_tab_cols WHERE owner = 'VENTAS' AND table_name = 'CLIENTES' AND hidden_column = 'YES';
EXEC DBMS_STATS.GATHER_TABLE_STATS('VENTAS', 'CLIENTES', method_opt => 'FOR ALL HIDDEN COLUMNS SIZE AUTO');
```

### 6.4. Compresión de prefijos: cuánto conviene

```sql
ANALYZE INDEX ventas.pedidos_estado_fecha_ix VALIDATE STRUCTURE;   -- bloquea la tabla: en pruebas
SELECT opt_cmpr_count, opt_cmpr_pctsave FROM index_stats;
ALTER INDEX ventas.pedidos_estado_fecha_ix REBUILD COMPRESS 1 ONLINE;
```

### 6.5. IOT con desbordamiento

```sql
CREATE TABLE ventas.tarifa_producto (
  producto_id NUMBER, vigencia DATE, precio NUMBER(12,2), notas VARCHAR2(2000),
  CONSTRAINT tarifa_producto_pk PRIMARY KEY (producto_id, vigencia))
ORGANIZATION INDEX PCTTHRESHOLD 20 INCLUDING precio OVERFLOW;
```

### 6.6. Índice global con mantenimiento asíncrono e indexación parcial

```sql
ALTER TABLE ventas.hist_pedidos DROP PARTITION p2019 UPDATE GLOBAL INDEXES;   -- inmediato (12c+)
SELECT index_name, orphaned_entries FROM dba_indexes WHERE owner = 'VENTAS' AND table_name = 'HIST_PEDIDOS';
EXEC DBMS_PART.CLEANUP_GIDX('VENTAS', 'HIST_PEDIDOS');

ALTER TABLE ventas.hist_pedidos MODIFY PARTITION p2023 INDEXING OFF;
CREATE INDEX ventas.hist_pedidos_cliente_ix ON ventas.hist_pedidos (cliente_id) LOCAL INDEXING PARTIAL;
```

### 6.7. Uso de índices

```sql
SELECT name, total_access_count, total_exec_count, total_rows_returned, last_used
FROM   dba_index_usage WHERE owner = 'VENTAS' ORDER BY total_access_count;
-- Índices ausentes de la vista no se han usado desde que se registra (con la salvedad del muestreo)
```

---

## 7. Enfoque profesional DBA

- **Conocer la estructura** del B*-tree y la diferencia entre índices únicos y no únicos.
- **Interpretar las estadísticas**, en especial el *clustering factor*, y corregirlo con `TABLE_CACHED_BLOCKS` cuando ASSM lo distorsiona.
- **Elegir la variante adecuada**: clave inversa, descendente, basado en funciones, compresión.
- **Reservar los *bitmap*** para almacenes de datos y explicar por qué rompen el OLTP.
- **Usar IOT** cuando el acceso es siempre por clave.
- **Diseñar índices de tablas particionadas** (locales, globales, mantenimiento asíncrono, indexación parcial).
- **Gobernar el inventario** con índices invisibles, `DBA_INDEX_USAGE` y, si se dispone, indexación automática.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| *Bitmap* en tablas OLTP | Bloqueos y deadlocks | B*-tree |
| Clave inversa en columnas consultadas por rango | Índice inutilizable para rangos | Particionado *hash* o secuencias escalables |
| Índices globales en tablas con mantenimiento de particiones frecuente | `UNUSABLE` o operaciones lentas | Índices locales; `UPDATE GLOBAL INDEXES` |
| Basado en funciones sin estadísticas de la columna oculta | Estimaciones erróneas | `FOR ALL HIDDEN COLUMNS` |
| Compresión avanzada sin licencia | Incumplimiento | Advanced Compression |
| `ANALYZE ... VALIDATE STRUCTURE` en producción | Bloqueo | Copia o `ONLINE` |
| Eliminar índices "no usados" por el muestreo | Romper un uso poco frecuente | Periodo representativo e invisibilidad previa |

---

## 9. Resumen conceptual

- El **B*-tree** de Oracle tiene raíz, ramas con prefijos mínimos y hojas doblemente enlazadas. En los índices **no únicos**, el `ROWID` forma parte de la clave. Las claves totalmente `NULL` no se indexan.
- Los recorridos posibles son: único, por rango, completo, rápido completo, *skip scan*, MIN/MAX y uniones de índices.
- El **_clustering factor_** domina el coste del acceso a la tabla. ASSM puede distorsionarlo, y `TABLE_CACHED_BLOCKS` lo corrige.
- Las **variantes** del B*-tree son: clave inversa (sin rangos), descendente, basado en funciones (con columna oculta), y compresión de prefijos o avanzada (con licencia).
- Los ***bitmap*** son ideales en almacenes de datos y desastrosos con DML concurrente.
- Las **IOT** guardan la tabla dentro del índice de clave primaria.
- En tablas **particionadas** se prefieren los índices **locales**. Los globales admiten **mantenimiento asíncrono**, y las tablas admiten **indexación parcial**.
- Otras opciones: índices **invisibles**, varios índices sobre las mismas columnas, y los índices **de dominio**, **JSON**, **vectoriales** (23ai) y **automáticos**. El **uso** se sigue con `DBA_INDEX_USAGE`.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Indexes and Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html)
- [Oracle Database 19c — Administrator's Guide: Managing Indexes; Managing Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-indexes.html)
- [Oracle Database 19c — SQL Tuning Guide: Optimizer Access Paths (B-Tree, Bitmap, Index Scans)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html)
- [Oracle Database 19c — VLDB and Partitioning Guide: Partitioned Indexes; Asynchronous Global Index Maintenance; Partial Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 19c — Data Warehousing Guide: Bitmap Indexes and Bitmap Join Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_AUTO_INDEX`, `DBMS_STATS` (`TABLE_CACHED_BLOCKS`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database 23ai — AI Vector Search User's Guide: Vector Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/23/vecse/)
- [Oracle Database 19c — Database Licensing Information User Manual (Advanced Compression, Automatic Indexing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

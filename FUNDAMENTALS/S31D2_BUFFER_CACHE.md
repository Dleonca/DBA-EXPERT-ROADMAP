# La *buffer cache* por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la *buffer cache* (estados de los búferes, LRU con *touch count*, lecturas directas, *pools* `KEEP`/`RECYCLE`, cachés no estándar, *Flash Cache*, asesor) se describió en [S18D2](S18D2_SGA_PGA.md) (sección 2.4); DBWn y los *checkpoints* incrementales, en [S18D3](S18D3_PROCESOS_BACKGROUND.md); la lectura consistente con bloques CR, en [S11D3](S11D3_MVCC.md); la SGA en general, en [S31D1](S31D1_SGA_PROFUNDA.md). Este documento estudia la *buffer cache* **como estructura y algoritmos**: las **cabeceras de búfer** y su relación con los bloques; la **tabla *hash*** de cabeceras con sus **cadenas** y el *latch* `cache buffers chains`; los **conjuntos de trabajo** (*working sets*) con sus listas **LRU** y de escritura y el *latch* `cache buffers lru chain`; el **algoritmo de *touch count*** (inserción en el punto medio, umbrales, enfriamiento); los **estados** de un búfer (`free`, `xcur`, `scur`, `cr`, `read`, `pi`) y los **clones CR**; los ***pins*** de búfer y las esperas `buffer busy waits` y `read by other session`; la búsqueda de **búferes libres** y `free buffer waits`; la **cola de *checkpoint*** y la escritura de DBWn; la decisión de **lectura directa** en serie; y el diagnóstico de **bloques calientes**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

La *buffer cache* es, con diferencia, el mayor componente de la SGA, y por ella pasan casi todas las lecturas y escrituras de bloques (salvo las lecturas y escrituras directas). Su diseño resuelve tres problemas a la vez:

- **localizar** rápidamente si un bloque está en memoria (tabla *hash*);
- **decidir** qué bloques conservar y cuáles reutilizar (LRU con *touch count*);
- **coordinar** lecturas y modificaciones concurrentes del mismo bloque, incluidas las **versiones de lectura consistente** (clones CR) que necesita MVCC.

Las esperas más características de Oracle bajo carga —`latch: cache buffers chains`, `buffer busy waits`, `read by other session`, `free buffer waits`, `db file sequential read`— son la cara visible de estos algoritmos. Entenderlos permite pasar de "hay contención en la caché" a "este bloque concreto es caliente por este patrón de acceso".

---

## 2. Fundamentos y conceptos

### 2.1. Cabeceras de búfer

| Elemento | Detalle |
| --- | --- |
| **Cabecera** (*buffer header*) | Estructura de la SGA (reservada junto a los búferes de cada gránulo de la caché) que describe un búfer: dirección del bloque (archivo y bloque, DBA), objeto (`OBJ`), **estado**, contadores (*touch count*), punteros a la cadena *hash*, a la LRU y a la cola de *checkpoint*, *pins* de los usuarios, SCN de los cambios |
| **Búfer** | La copia del bloque (8 KB) en la memoria de la caché |
| Vista | **`X$BH`** (interna, con `TCH` = *touch count*, `HLADDR` = dirección del *latch* de su cadena) y **`V$BH`** (documentada: archivo, bloque, objeto, estado, sucio) |

### 2.2. Tabla *hash* y cadenas

```text
DBA (archivo#, bloque#) ──hash──► bucket k ──► cadena: [cabecera A] ⇄ [cabecera B (cr)] ⇄ [cabecera C]
                                     │
                                     └── protegido por un latch "cache buffers chains" (cada latch cubre varios buckets)
```

| Elemento | Detalle |
| --- | --- |
| *Buckets* | Muchos (del orden de los búferes o más), con una cadena de cabeceras cada uno |
| **`latch: cache buffers chains`** (CBC) | Cada *latch* protege un grupo de *buckets*; se toma (normalmente compartido para leer en versiones modernas, exclusivo para modificar la cadena) para recorrer la cadena |
| Cadena | Contiene todas las versiones del bloque presentes en la caché: la **actual** (`xcur`) y los **clones CR** |
| Coste | Cadenas largas (muchos clones CR de un bloque) alargan la retención del *latch* |

### 2.3. Conjuntos de trabajo, LRU y listas de escritura

| Estructura | Detalle |
| --- | --- |
| **Conjunto de trabajo** (*working set*) | División de la caché (varios por *pool*, según CPU y DBWn) para repartir la contención |
| **LRU** | Lista de búferes de cada conjunto, con un extremo **caliente** y uno **frío**, y un **punto medio** |
| **Lista de escritura** (LRU-W / *write list*) | Búferes sucios movidos para que DBWn los escriba |
| **`latch: cache buffers lru chain`** | Protege las listas de un conjunto de trabajo |
| Cola de *checkpoint* | Búferes sucios ordenados por el **SCN/RBA de su primera modificación** (*low RBA*): base del *checkpoint* incremental ([S18D3](S18D3_PROCESOS_BACKGROUND.md)) |

### 2.4. Algoritmo de *touch count*

| Regla | Detalle |
| --- | --- |
| **Inserción** | Un bloque leído del disco se inserta en el **punto medio** de la LRU (no en el extremo caliente): un bloque leído una sola vez no desplaza a los calientes |
| **Toque** | Al acceder a un búfer, su contador (`TCH`) se incrementa **como mucho una vez cada ~3 segundos** (evita que ráfagas de accesos de una misma operación lo "calienten" artificialmente) |
| **No se mueve al acceder** | Acceder a un búfer **no** lo mueve en la lista (ahorra trabajo con *latch*); solo cambia el contador |
| **Búsqueda de víctima** | Al buscar un búfer libre desde el extremo frío: si su contador supera un **umbral** (2), se **mueve al extremo caliente** y su contador se **reduce** (enfriamiento); si no, puede reutilizarse |
| Recorridos completos con caché | Los bloques de recorridos completos de tablas medianas se colocan hacia el extremo frío |
| Recorridos completos grandes | **Lectura directa** a la PGA (§3.4): no usan la caché |
| `KEEP`/`RECYCLE` | Conjuntos separados con su propia LRU ([S18D2](S18D2_SGA_PGA.md), sección 2.4) |

### 2.5. Estados de un búfer

| Estado (`V$BH.STATUS`) | Significado |
| --- | --- |
| `free` | Disponible (nunca usado o invalidado) |
| **`xcur`** | Versión **actual** exclusiva del bloque (la que se modifica) |
| `scur` | Actual compartida (RAC) |
| **`cr`** | **Clon de lectura consistente**: una versión del bloque reconstruida a un SCN anterior aplicando *undo* |
| `read` | Lectura del disco en curso |
| `pi` | Imagen pasada (*past image*, RAC) |
| `mrec`, `irec` | Estados de recuperación |

| Clones CR | Detalle |
| --- | --- |
| Creación | Una consulta necesita el bloque a un SCN anterior a sus últimos cambios: copia el búfer actual y le aplica *undo* ([S11D3](S11D3_MVCC.md), sección 2.6) |
| Límite | Un número máximo de clones por bloque (6 por defecto, controlado internamente) |
| Coste | CPU (aplicar *undo*), lecturas de *undo*, más búferes y cadenas más largas |
| Estadísticas | `consistent gets`, `CR blocks created`, `data blocks consistent reads - undo records applied` |

---

## 3. Arquitectura y componentes

### 3.1. Obtener un bloque: lecturas lógicas

```text
"consistent get" / "db block get" de un bloque:
 1. hash(DBA) → bucket; tomar el latch CBC
 2. recorrer la cadena buscando una versión adecuada:
      - lectura consistente: un búfer actual sin cambios posteriores al SCN de la consulta, o un clon CR válido
      - lectura actual (para modificar): el búfer xcur
 3. Si lo encuentra: fijarlo (pin) en modo compartido o exclusivo, liberar el latch, usar el bloque, quitar el pin
    (algunas lecturas consistentes rápidas examinan el bloque bajo el propio latch sin fijarlo)
 4. Si no lo encuentra: buscar un búfer libre (§3.2), leer el bloque (db file sequential/scattered read),
    insertarlo en la cadena; si otra sesión ya lo está leyendo → esperar "read by other session"
 5. Si hace falta una versión CR: clonar y aplicar undo
```

| Estadística | Significado |
| --- | --- |
| `session logical reads` = `db block gets` + `consistent gets` | Lecturas lógicas (búferes visitados) |
| `physical reads` | Bloques leídos del disco (incluidas lecturas directas) |
| `consistent gets - examination` | Lecturas consistentes "rápidas" (bajo el *latch*, típicas de índices y *undo*) |

### 3.2. Búferes libres y `free buffer waits`

| Paso | Detalle |
| --- | --- |
| Búsqueda | La sesión recorre la LRU desde el extremo frío buscando un búfer no fijado, no sucio y con contador bajo |
| Búferes sucios encontrados | Se pasan a la lista de escritura para DBWn |
| Límite de búsqueda | Si recorre demasiados sin éxito, **avisa a DBWn** y espera: **`free buffer waits`** |
| Causas | DBWn no escribe lo bastante rápido (E/S lenta, pocos escritores, sin E/S asíncrona) o la caché es pequeña para la carga de modificaciones |
| Acción | E/S asíncrona, `DB_WRITER_PROCESSES`, almacenamiento más rápido, caché mayor |

### 3.3. *Pins* y esperas por un búfer concreto

| Espera | Significado | Causas típicas |
| --- | --- | --- |
| **`buffer busy waits`** | El búfer está fijado en un modo incompatible por otra sesión (por ejemplo, otra lo está modificando) | **Bloques calientes**: muchas sesiones modificando el mismo bloque (inserciones concurrentes en el último bloque de una tabla o de un índice con claves crecientes, cabeceras de segmento, bloques de *undo*) |
| **`read by other session`** | Otra sesión está leyendo ese bloque del disco | Muchas sesiones necesitando los mismos bloques no cacheados (recorridos concurrentes) |
| `latch: cache buffers chains` | Contención en el *latch* de la cadena | Bloques **muy** consultados (lecturas lógicas intensivas sobre pocos bloques: bucles anidados sobre un índice pequeño, raíz de índices, tablas de búsqueda pequeñas) o cadenas largas de clones CR |
| `write complete waits` | Esperando a que DBWn termine de escribir el búfer para modificarlo | Escrituras lentas |
| `gc buffer busy acquire/release` | Equivalentes en RAC | Bloques calientes entre instancias |

`P1`, `P2`, `P3` de `buffer busy waits` indican archivo, bloque y clase de bloque (`V$WAITSTAT`: *data block*, *segment header*, *undo header*, *undo block*...), lo que permite identificar el objeto ([S23D2](S23D2_VISTAS_DINAMICAS.md)).

### 3.4. Lecturas directas en serie

| Aspecto | Detalle |
| --- | --- |
| Decisión | Para un recorrido completo en **serie**, Oracle decide en ejecución si leer a la PGA (directa) o a la caché, según el tamaño del segmento respecto a la caché (umbral de "tabla pequeña" ligado a un porcentaje de la caché), cuántos bloques ya están en la caché y cuántos están sucios |
| Requisito | Un ***checkpoint* del objeto** previo: los bloques sucios del segmento en la caché deben escribirse antes (`enq: KO - fast object checkpoint`) |
| Espera | `direct path read` (y `direct path read temp` para temporales) |
| Ventaja | No expulsa la caché; E/S grandes y asíncronas |
| Inconveniente | Cada ejecución lee del disco (no se beneficia de la caché); con muchas ejecuciones concurrentes de recorridos completos, más E/S |
| Consecuencia práctica | Un mismo SQL puede cambiar de `db file scattered read` a `direct path read` al crecer la tabla, con cambios grandes de rendimiento |

---

## 4. Funcionamiento interno

### 4.1. Un bloque caliente de índice con claves secuenciales

```text
500 sesiones insertan pedidos con id = secuencia.NEXTVAL
 → todas las nuevas entradas van al bloque hoja MÁS A LA DERECHA del índice de la clave primaria
 → cada inserción necesita ese búfer en modo exclusivo:
      - buffer busy waits (clase "data block") sobre el mismo archivo/bloque
      - enq: TX - index contention cuando el bloque se divide
      - en RAC: gc buffer busy
Mitigaciones: secuencias con CACHE alto y, en RAC, ORDER evitado; índices hash-particionados;
              secuencias escalables (18c+, prefijo por instancia/sesión); índices de clave invertida (con sus costes)
```

### 4.2. Contención `cache buffers chains` por lecturas

```text
Un bucle anidado ejecutado millones de veces por segundo sobre una tabla pequeña de códigos (10 bloques)
 → millones de "consistent gets" de esos 10 bloques → mismo latch CBC una y otra vez
 → latch: cache buffers chains en el top de esperas; CPU alta
Diagnóstico: X$BH.TCH muy alto en esos bloques; V$LATCH_CHILDREN con muchas "sleeps" en los hijos que los protegen
Solución: reducir las lecturas lógicas (plan, caché de resultados, consulta reescrita), no "más caché"
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de la *buffer cache*

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| `db file sequential read` dominante con latencia buena | Muchas lecturas de un bloque (índices): SQL principal por lecturas físicas | Optimizar el SQL; caché mayor si el asesor lo justifica |
| `free buffer waits` | DBWn, E/S de escritura | E/S asíncrona, escritores, almacenamiento |
| `buffer busy waits` | Clase y objeto (`P1`/`P2`/`P3`, ASH `CURRENT_OBJ#`) | Diseño del punto caliente |
| `read by other session` | Objetos leídos concurrentemente | Plan, caché, paralelismo |
| `latch: cache buffers chains` | Hijo del *latch* y bloques con `TCH` alto | Reducir lecturas lógicas |
| Muchos clones CR | `CR blocks created` alto, bloques muy modificados y leídos a la vez | Transacciones más cortas, separar lecturas de los bloques calientes |
| Cambio brusco a `direct path read` | Crecimiento del segmento | Esperable; revisar si la consulta debe leer toda la tabla |

### 5.2. *Buffer cache* de Oracle frente a `shared_buffers` de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S27D2](S27D2_SHARED_BUFFERS.md), [S27D3](S27D3_BUFFER_MANAGER.md)) |
| --- | --- | --- |
| Localización | Tabla *hash* con cadenas y *latches* CBC | Tabla *hash* particionada (128) con *LWLocks* |
| Reemplazo | LRU por conjuntos de trabajo con *touch count* e inserción en el punto medio | Reloj con contador de uso (0–5) |
| Versiones | Varias por bloque (actual + clones CR) | Una por página (las versiones están en las tuplas) |
| Lecturas grandes | Lectura directa a la PGA | Anillos de búferes |
| Escritura | DBWn (cola de *checkpoint*, listas de escritura) | *Checkpointer*, *bgwriter*, procesos cliente |
| Bloque caliente | `buffer busy waits`, CBC | `LWLock:BufferContent`, `BufferMapping` |

---

## 6. Ejemplos ilustrativos

### 6.1. Objetos que ocupan la caché

```sql
SELECT o.owner, o.object_name, o.object_type, COUNT(*) AS buferes,
       ROUND(COUNT(*) * 8 / 1024) AS mb,
       SUM(CASE WHEN b.dirty = 'Y' THEN 1 ELSE 0 END) AS sucios,
       SUM(CASE WHEN b.status = 'cr' THEN 1 ELSE 0 END) AS clones_cr
FROM   v$bh b JOIN dba_objects o ON o.data_object_id = b.objd
GROUP  BY o.owner, o.object_name, o.object_type
ORDER  BY buferes DESC FETCH FIRST 15 ROWS ONLY;
```

### 6.2. Bloques calientes (como `SYS`, diagnóstico puntual)

```sql
SELECT * FROM (
  SELECT b.hladdr, b.file#, b.dbablk, b.tch, o.object_name
  FROM   x$bh b LEFT JOIN dba_objects o ON o.data_object_id = b.obj
  ORDER  BY b.tch DESC)
WHERE ROWNUM <= 10;
```

### 6.3. Clase de bloque en `buffer busy waits`

```sql
SELECT class, count, time FROM v$waitstat WHERE count > 0 ORDER BY time DESC;

-- Con ASH (licencia): objeto y bloque de las esperas
SELECT current_obj#, current_file#, current_block#, COUNT(*) AS muestras
FROM   v$active_session_history
WHERE  event = 'buffer busy waits' AND sample_time > SYSDATE - 1/24
GROUP  BY current_obj#, current_file#, current_block# ORDER BY muestras DESC FETCH FIRST 5 ROWS ONLY;
```

### 6.4. Lecturas consistentes y clones CR

```sql
SELECT name, value FROM v$sysstat
WHERE  name IN ('session logical reads', 'consistent gets', 'consistent gets - examination', 'db block gets',
                'physical reads', 'physical reads direct', 'CR blocks created',
                'data blocks consistent reads - undo records applied', 'free buffer requested', 'dirty buffers inspected');
```

### 6.5. *Latches* `cache buffers chains` más disputados

```sql
SELECT addr, gets, misses, sleeps
FROM   v$latch_children WHERE name = 'cache buffers chains'
ORDER  BY sleeps DESC FETCH FIRST 5 ROWS ONLY;
-- Cruzar ADDR con X$BH.HLADDR para identificar los bloques bajo ese latch
```

### 6.6. Asesor de la caché

```sql
SELECT size_for_estimate AS mb, size_factor, estd_physical_read_factor, estd_physical_reads
FROM   v$db_cache_advice
WHERE  name = 'DEFAULT' AND advice_status = 'ON' ORDER BY size_for_estimate;
```

---

## 7. Enfoque profesional DBA

- **Conocer las estructuras** (cabeceras, cadenas *hash*, conjuntos de trabajo, LRU, listas de escritura, cola de *checkpoint*) para interpretar cada espera.
- **Entender el *touch count*** y la inserción en el punto medio, y por qué "más caché" no resuelve la contención.
- **Distinguir** `buffer busy waits` (modificaciones concurrentes), `read by other session` (lecturas concurrentes), CBC (lecturas lógicas intensivas) y `free buffer waits` (escritura insuficiente).
- **Identificar bloques y objetos calientes** con los parámetros de espera, ASH y `X$BH`, y corregir el **patrón** (diseño, SQL).
- **Comprender los clones CR** y su coste con transacciones largas.
- **Conocer la decisión de lectura directa** y su efecto en el rendimiento de los recorridos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aumentar la caché ante CBC | Sin efecto | Reducir lecturas lógicas |
| Índices sobre claves secuenciales con mucha concurrencia | Bloques calientes | Particionado *hash*, secuencias escalables |
| Consultas frecuentes a `X$BH` | Coste (recorre toda la caché) | Diagnóstico puntual |
| `KEEP` mal dimensionado | Objetos que no caben y rotan | Dimensionar con el tamaño de los objetos |
| E/S síncrona en DBWn | `free buffer waits` | E/S asíncrona |
| Recorridos completos repetidos con lectura directa | E/S constante | Revisar el diseño de la consulta |
| Transacciones largas sobre bloques muy leídos | Muchos clones CR | Transacciones cortas |

---

## 9. Resumen conceptual

- La *buffer cache* se organiza en **cabeceras** localizadas por una **tabla *hash*** con **cadenas** protegidas por *latches* `cache buffers chains`, y en **conjuntos de trabajo** con listas **LRU**, de **escritura** y la **cola de *checkpoint***.
- El reemplazo usa **_touch count_**: inserción en el **punto medio**, incremento como mucho cada pocos segundos, promoción al extremo caliente al buscar víctima si supera el umbral; los recorridos grandes usan **lectura directa**.
- Un bloque puede tener una versión **actual** (`xcur`) y varios **clones CR** reconstruidos con *undo*.
- Las esperas reflejan los algoritmos: **`buffer busy waits`** (modificaciones concurrentes de un bloque caliente), **`read by other session`**, **`latch: cache buffers chains`** (lecturas lógicas intensivas), **`free buffer waits`** (DBWn insuficiente), **`direct path read`**.
- El diagnóstico identifica **bloques y objetos calientes** y corrige el **patrón de acceso**, no solo el tamaño de la caché.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Database Buffer Cache](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning the Database Buffer Cache](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-database-buffer-cache.html)
- [Oracle Database 19c — Reference: Wait Events (`buffer busy waits`, `read by other session`, `free buffer waits`, `latch: cache buffers chains`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)
- [Oracle Database 19c — Reference: `V$BH`, `V$WAITSTAT`, `V$DB_CACHE_ADVICE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

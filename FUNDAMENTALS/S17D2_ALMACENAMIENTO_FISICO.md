# Almacenamiento físico en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** la disposición de archivos del directorio de datos (bases, *forks*, segmentos de 1 GB, `relfilenode`, TOAST como concepto) se estudió en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md), y los tablespaces en [S17D1](S17D1_TABLESPACES.md). Este documento estudia **cómo almacena PostgreSQL los datos físicamente** y cómo se comporta ese almacenamiento en el tiempo: la **cadena de E/S** (gestor de búferes, gestor de almacenamiento, sistema de archivos, dispositivo); la organización **heap** de las tablas (sin orden, `CLUSTER`, `fillfactor`); el **crecimiento** de las relaciones (extensión de archivos, bloqueo de extensión, extensión por lotes) y su **reducción** (truncado del final por `VACUUM`); la mecánica de **TOAST** a fondo (umbrales, estrategias por columna, compresión `pglz`/`lz4`, tabla e índice TOAST); el **mapa de espacio libre** y el **mapa de visibilidad** como estructuras; el almacenamiento de los **índices** B-tree (metapágina, páginas internas y hojas, deduplicación, eliminación ascendente) y de otros métodos de acceso; la **hinchazón** como fenómeno físico; la relación con el **sistema de archivos** y el **dispositivo**; y la **medición** del espacio (`pgstattuple`, `pg_freespacemap`). La estructura interna de las páginas y las tuplas se estudia en [S17D3](S17D3_PAGINAS_TUPLAS.md); la limpieza con `VACUUM`, en [S17D4](S17D4_VACUUM.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El rendimiento, el consumo de espacio y el comportamiento a largo plazo de una base de datos dependen de cómo se organizan físicamente sus datos: cuántas páginas ocupa una tabla, cuánto espacio libre o muerto contiene, dónde se guardan los valores grandes, cuánto ocupan los índices y cómo interactúa todo ello con la caché y el sistema de archivos.

PostgreSQL tiene un modelo de almacenamiento con rasgos propios:

- Las tablas son **heaps**: las filas no se guardan en ningún orden y las versiones nuevas se colocan donde haya espacio.
- MVCC mantiene versiones antiguas **en la propia tabla** ([S11D3](S11D3_MVCC.md)), por lo que el espacio físico depende del ritmo de `VACUUM`.
- Los valores grandes se **comprimen** y se trasladan a tablas **TOAST** de forma transparente.
- PostgreSQL delega en el **sistema de archivos** del sistema operativo (y su caché) la gestión del espacio en disco.

Comprender estas piezas permite explicar por qué una tabla ocupa el triple de lo esperado, por qué un `UPDATE` masivo duplica su tamaño, por qué `VACUUM` libera espacio pero el archivo no se reduce, o por qué una columna `jsonb` grande hace lenta una consulta que no la usa.

---

## 2. Fundamentos y conceptos

### 2.1. La cadena de E/S

```text
 Ejecutor (consulta)
   └─► Gestor de búferes (shared_buffers): busca la página; si no está, la pide
         └─► Gestor de almacenamiento (smgr / md): traduce (relación, fork, bloque) → (archivo de segmento, desplazamiento)
               └─► Llamadas al sistema (pread/pwrite; E/S asíncrona en la 18)
                     └─► Sistema de archivos + caché de páginas del SO
                           └─► Gestor de volúmenes / RAID / almacenamiento en red
                                 └─► Dispositivo (SSD/NVMe/disco)
```

| Capa | Unidad | Observación |
| --- | --- | --- |
| PostgreSQL | **Página/bloque** de 8 kB | Fijado al compilar |
| Archivo de segmento | 1 GB | El bloque *n* está en el segmento `n / 131072` |
| Sistema de archivos | Bloque de 4 kB (habitual) | Una página de PostgreSQL ocupa dos bloques del sistema de archivos: de ahí el riesgo de páginas rotas y `full_page_writes` ([S11D2](S11D2_ACID.md), sección 4.3) |
| Dispositivo | Sectores de 512 B o 4 kB | — |

### 2.2. Organización *heap* de las tablas

| Característica | Consecuencia |
| --- | --- |
| Las filas se insertan donde el **mapa de espacio libre** indica que hay espacio (o al final) | No hay orden físico garantizado; `SELECT` sin `ORDER BY` no devuelve un orden definido |
| Un `UPDATE` crea una **versión nueva** (en la misma página si cabe y es HOT; si no, en otra) | El orden físico se degrada con el tiempo; la fila "se mueve" (su `ctid` cambia) |
| Las versiones muertas ocupan espacio hasta `VACUUM` | El tamaño depende del equilibrio entre actualizaciones y limpieza |
| **`CLUSTER`** | Reescribe la tabla ordenada según un índice (una sola vez; el orden no se mantiene); bloqueo exclusivo |
| **`fillfactor`** | Porcentaje de cada página que se llena en las inserciones (100 por defecto en tablas); dejar espacio libre favorece las actualizaciones HOT ([S11D3](S11D3_MVCC.md), sección 3.3) |

La **correlación** entre el orden físico y el de una columna (`pg_stats.correlation`) influye en el coste de los recorridos por índice ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 4.1): una tabla en la que se inserta en orden de fecha tiene correlación alta para la fecha, y se pierde si las actualizaciones mueven filas.

### 2.3. Crecimiento y reducción de las relaciones

| Proceso | Funcionamiento |
| --- | --- |
| **Extensión** | Cuando no hay página con espacio suficiente, se **añaden páginas** al final del archivo (o se crea un nuevo segmento al llegar a 1 GB). La extensión está protegida por un **bloqueo de extensión** de la relación, que puede ser un punto de contención con muchas inserciones concurrentes; desde la versión 16, PostgreSQL extiende varias páginas a la vez para reducirla |
| **Reutilización** | `VACUUM` registra en el mapa de espacio libre el espacio de las versiones eliminadas, que se reutiliza en inserciones y actualizaciones posteriores |
| **Truncado del final** | Si las últimas páginas del archivo quedan **completamente vacías**, `VACUUM` puede truncar el archivo (requiere un bloqueo `ACCESS EXCLUSIVE` breve; se puede desactivar con la opción de tabla `vacuum_truncate = false` o con `VACUUM (TRUNCATE false)`) |
| **Compactación** | El espacio libre en medio del archivo no se devuelve al sistema operativo salvo con una reescritura (`VACUUM FULL`, `CLUSTER`, `pg_repack`) |

Por eso, tras borrar la mitad de una tabla, `VACUUM` deja la mitad de las páginas con espacio libre reutilizable, pero el archivo conserva su tamaño (salvo que las páginas vacías estén al final).

### 2.4. TOAST a fondo

Una fila debe caber en una página. Cuando una fila supera aproximadamente **2 kB** (`TOAST_TUPLE_THRESHOLD`, unos 2 032 bytes con páginas de 8 kB), PostgreSQL intenta reducirla aplicando, columna por columna (empezando por las mayores), la **estrategia** de almacenamiento de cada columna:

| Estrategia | Compresión | Fuera de línea | Por defecto en |
| --- | --- | --- | --- |
| `PLAIN` | No | No | Tipos de longitud fija (`integer`, `timestamp`...) |
| **`EXTENDED`** | Sí | Sí | La mayoría de tipos de longitud variable (`text`, `bytea`, `jsonb`) |
| `EXTERNAL` | No | Sí | — (útil para valores que se leen por trozos, como `substring` de textos o `bytea` grandes ya comprimidos) |
| `MAIN` | Sí | Solo como último recurso | `numeric` |

El proceso:

1. Se **comprime** el valor (`pglz` o `lz4`, según `default_toast_compression` o la compresión de la columna, 14+) si la estrategia lo permite y la compresión reduce lo suficiente.
2. Si la fila sigue siendo demasiado grande, el valor se **traslada fuera de línea** a la tabla TOAST: se divide en **fragmentos** (*chunks*) de unos 2 kB, cada uno una fila de la tabla TOAST (`chunk_id`, `chunk_seq`, `chunk_data`), con un índice sobre `(chunk_id, chunk_seq)`.
3. En la fila principal queda un **puntero TOAST** de 18 bytes.

Consecuencias prácticas:

| Efecto | Detalle |
| --- | --- |
| Consultas que no usan la columna grande | **No leen** la tabla TOAST: muy eficientes |
| `SELECT *` con columnas grandes | Lee y descomprime todos los valores TOAST: muy costoso |
| `UPDATE` de otra columna | Si el valor TOAST no cambia, el puntero se copia sin reescribir el valor |
| Valores grandes modificados con frecuencia | Generan versiones muertas en la tabla TOAST, que también necesita `VACUUM` |
| Tamaño máximo de un valor | 1 GB |
| `toast_tuple_target` (opción de tabla, 11+) | Ajusta el umbral a partir del cual se intenta reducir la fila |
| Coste de CPU | Compresión y descompresión; `lz4` es más rápido que `pglz` |

### 2.5. Mapa de espacio libre y mapa de visibilidad

| Estructura | Archivo | Contenido | Uso |
| --- | --- | --- | --- |
| **Mapa de espacio libre** (FSM) | `<relfilenode>_fsm` | Un byte por página con el espacio libre aproximado (en fracciones de 1/256 de página), organizado en un árbol de tres niveles para encontrar rápidamente una página con espacio suficiente | Inserciones y versiones nuevas; lo actualiza `VACUUM` (y algunas operaciones) |
| **Mapa de visibilidad** (VM) | `<relfilenode>_vm` | Dos bits por página: *all-visible* y *all-frozen* | `VACUUM` omite las páginas marcadas; las **exploraciones solo de índice** evitan visitar la tabla en ellas ([S11D3](S11D3_MVCC.md), sección 4.6) |

Ambos son pequeños (el VM ocupa unos 32 kB por cada GB de tabla) y no se registran todos sus cambios en el WAL del mismo modo que los datos: se reconstruyen o corrigen con `VACUUM` si quedan desactualizados.

### 2.6. Almacenamiento de los índices B-tree

| Componente | Contenido |
| --- | --- |
| **Metapágina** (bloque 0) | Puntero a la raíz y metadatos |
| Página **raíz** e **internas** | Claves separadoras y punteros a páginas hijas |
| Páginas **hoja** | Entradas `(clave, TID)` en orden, enlazadas con sus vecinas (izquierda y derecha) para recorrer rangos |
| ***High key*** | Límite superior de las claves de cada página |
| **Deduplicación** (13+) | Las entradas con la **misma clave** se agrupan en una sola con una lista de TID (*posting list*), reduciendo mucho el tamaño de índices con valores repetidos |
| **Eliminación ascendente** (*bottom-up deletion*, 14+) | Cuando una página hoja se va a dividir por acumular versiones de filas actualizadas (no HOT), se intenta antes eliminar las entradas que apuntan a versiones muertas, evitando divisiones y la hinchazón del índice |
| `fillfactor` de índices | 90 por defecto en B-tree (deja espacio para inserciones en medio) |

Los índices no tienen información de visibilidad ([S11D3](S11D3_MVCC.md), sección 4.6): sus entradas obsoletas se eliminan con `VACUUM` (o con la eliminación ascendente y la poda de entradas marcadas como muertas por las propias búsquedas, *kill bits*).

Otros métodos de acceso tienen estructuras físicas distintas: **GIN** (índice invertido con árboles de entradas y listas de publicaciones, y una **lista pendiente** de inserciones rápidas que se vacía periódicamente), **GiST** y **SP-GiST** (árboles de búsqueda generalizados), **BRIN** (un resumen por rango de bloques: muy pequeño y útil cuando hay correlación física, como en tablas que crecen por fecha), ***hash***.

---

## 3. Arquitectura y componentes

### 3.1. Relación entre una tabla y sus archivos

```text
 Tabla ventas.pedido (con columna jsonb "detalle")
 ├── base/16384/24611          fork principal (heap), segmentos .1, .2 ...
 ├── base/16384/24611_fsm      mapa de espacio libre
 ├── base/16384/24611_vm       mapa de visibilidad
 ├── Tabla TOAST pg_toast.pg_toast_24611
 │     ├── base/16384/24614      (y sus _fsm, _vm)
 │     └── Índice pg_toast.pg_toast_24611_index  →  base/16384/24616
 └── Índices de la tabla
       ├── pedido_pkey            →  base/16384/24617
       └── pedido_cliente_idx     →  base/16384/24620
```

| Función | Mide |
| --- | --- |
| `pg_relation_size(rel, 'main' \| 'fsm' \| 'vm' \| 'init')` | Un *fork* concreto |
| `pg_table_size(rel)` | Tabla + TOAST + FSM + VM (sin índices) |
| `pg_indexes_size(rel)` | Todos los índices |
| `pg_total_relation_size(rel)` | Todo |

### 3.2. Almacenamiento y sistema operativo

| Aspecto | Relación con PostgreSQL |
| --- | --- |
| **Caché de páginas del SO** | Segundo nivel de caché ([S15D2](S15D2_MEMORIA.md)); las lecturas de PostgreSQL pueden servirse desde ella |
| **Lectura anticipada** (*read-ahead*) del SO | Beneficia los recorridos secuenciales; PostgreSQL usa además sus propias peticiones de precarga (`effective_io_concurrency`) y, en la 18, E/S asíncrona |
| Sistema de archivos | **XFS** y **ext4** son las opciones habituales en Linux; ZFS o btrfs tienen copia en escritura (con implicaciones para `full_page_writes` y el rendimiento) |
| Opciones de montaje | `noatime` (evita escrituras de metadatos en cada lectura) |
| Archivos dispersos | PostgreSQL rellena con ceros los bloques nuevos; no se basa en archivos dispersos |
| Compresión a nivel de almacenamiento | PostgreSQL no comprime las páginas (salvo TOAST); la compresión puede venir del sistema de archivos (ZFS) o del almacenamiento |

---

## 4. Funcionamiento interno

### 4.1. Inserción de una fila

1. Se calcula el tamaño de la fila; si supera el umbral TOAST, se comprimen o trasladan los valores grandes (sección 2.4).
2. Se busca una página con espacio suficiente: primero la última página usada por la sesión (si tiene espacio), después el **mapa de espacio libre**.
3. Si no hay ninguna, se **extiende** la relación (con el bloqueo de extensión).
4. Se coloca la tupla en la página (en la memoria compartida), se genera el registro de WAL y la página queda sucia.
5. Se insertan las entradas en **todos los índices**.

### 4.2. Un `UPDATE` masivo y el tamaño de la tabla

```text
 Antes: 10 GB de tabla, 0 % de espacio libre
 UPDATE de todas las filas (no HOT, por ejemplo porque cambia una columna indexada)
   → cada fila genera una versión nueva; casi no hay espacio libre en las páginas existentes
   → las versiones nuevas van a páginas nuevas al final: la tabla pasa a ~20 GB
   → los índices reciben entradas nuevas para cada fila: también crecen
 VACUUM posterior
   → marca como reutilizable el espacio de las versiones antiguas (~10 GB libres dentro del archivo)
   → el archivo sigue ocupando ~20 GB (las páginas libres no están al final)
 Actualizaciones futuras reutilizan ese espacio; para devolverlo al SO: VACUUM FULL / pg_repack
```

Este mecanismo explica la recomendación de hacer modificaciones masivas por lotes con `VACUUM` entre ellos o con la técnica de crear y sustituir ([S12D5](S12D5_BULK_PROCESSING.md), sección 4.2).

### 4.3. Lectura de un valor TOAST

1. La consulta necesita la columna `detalle` de una fila.
2. La fila contiene un puntero TOAST (identificador del valor y de la tabla TOAST).
3. Se busca en el índice TOAST `(chunk_id, chunk_seq)` y se leen los fragmentos de la tabla TOAST.
4. Se reensambla el valor y, si estaba comprimido, se descomprime.

Cada valor TOAST leído implica accesos adicionales por índice: una consulta que devuelve muchas filas con valores grandes puede pasar la mayor parte del tiempo en TOAST, aunque el plan solo muestre un recorrido de la tabla principal.

---

## 5. Conceptos técnicos importantes

### 5.1. Hinchazón física

La **hinchazón** (*bloat*) es el espacio ocupado por una relación por encima de lo que necesitan sus datos vivos ([S11D3](S11D3_MVCC.md), sección 5.1):

| Tipo | Origen |
| --- | --- |
| Versiones muertas aún no limpiadas | Horizonte retenido, autovacuum lento |
| Espacio libre disperso tras limpiar | Borrados y actualizaciones masivos |
| Índices con páginas medio vacías | Divisiones de páginas, borrados, actualizaciones no HOT |
| Tabla TOAST con fragmentos muertos | Valores grandes modificados con frecuencia |

| Medición | Herramienta |
| --- | --- |
| Exacta (lee toda la relación) | **`pgstattuple`** (`tuple_percent`, `dead_tuple_percent`, `free_percent`), `pgstatindex` (para B-tree: `avg_leaf_density`, `leaf_fragmentation`) |
| Aproximada y barata | `pgstattuple_approx` (usa el mapa de visibilidad); consultas de estimación basadas en `pg_stats` |
| Espacio libre por página | `pg_freespacemap` (extensión) |

### 5.2. Decisiones de diseño físico

| Decisión | Efecto |
| --- | --- |
| `fillfactor` 80–90 en tablas muy actualizadas | Más actualizaciones HOT, menos hinchazón de índices; algo más de espacio |
| Columnas grandes poco consultadas en una tabla aparte | Filas principales más pequeñas; recorridos más rápidos |
| `lz4` como compresión TOAST | Menos CPU en compresión y descompresión |
| Estrategia `EXTERNAL` para valores que se leen parcialmente | `substring` de textos o `bytea` sin descomprimir todo |
| Particionamiento por tiempo | Purgas sin hinchazón (eliminar particiones) y mantenimiento más acotado |
| BRIN para columnas con correlación física (fechas de inserción) | Índices diminutos frente a B-tree |
| Orden de las columnas | Influye en el relleno por alineación ([S17D3](S17D3_PAGINAS_TUPLAS.md)) |
| Evitar `SELECT *` | No leer TOAST innecesariamente |

### 5.3. Recuperar espacio

| Técnica | Devuelve espacio al SO | Bloqueo | Uso |
| --- | --- | --- | --- |
| `VACUUM` | Solo páginas vacías al final | Compatible con lecturas y escrituras | Mantenimiento normal |
| **`VACUUM FULL`** | Sí (reescribe la tabla compacta) | `ACCESS EXCLUSIVE` durante toda la reescritura | Ventanas de mantenimiento |
| `CLUSTER` | Sí, y ordena | `ACCESS EXCLUSIVE` | Igual |
| **`pg_repack`**, `pg_squeeze` (extensiones) | Sí | Breves, al principio y al final | Producción sin ventana larga |
| `REINDEX CONCURRENTLY` | Sí, para índices | Breves | Índices hinchados |
| Eliminar particiones | Sí | Breve | Datos por tiempo |

Todas las técnicas de reescritura necesitan espacio libre adicional equivalente al tamaño final de la relación durante la operación.

---

## 6. Ejemplos ilustrativos

### 6.1. Tamaño de una tabla por componentes

```sql
SELECT pg_size_pretty(pg_relation_size('ventas.pedido', 'main')) AS heap,
       pg_size_pretty(pg_relation_size('ventas.pedido', 'fsm'))  AS fsm,
       pg_size_pretty(pg_relation_size('ventas.pedido', 'vm'))   AS vm,
       pg_size_pretty(pg_table_size('ventas.pedido') - pg_relation_size('ventas.pedido', 'main')
                      - pg_relation_size('ventas.pedido', 'fsm') - pg_relation_size('ventas.pedido', 'vm')) AS toast,
       pg_size_pretty(pg_indexes_size('ventas.pedido'))          AS indices,
       pg_size_pretty(pg_total_relation_size('ventas.pedido'))   AS total;
```

```text
  heap  | fsm    | vm     | toast  | indices | total
--------+--------+--------+--------+---------+-------
 18 GB  | 4.6 MB | 584 kB | 3.1 GB | 9.2 GB  | 30 GB
```

### 6.2. Hinchazón exacta y aproximada

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;

SELECT table_len, tuple_count, tuple_percent, dead_tuple_count, dead_tuple_percent, free_space, free_percent
FROM   pgstattuple('ventas.pedido');          -- lee toda la tabla: cuidado en tablas grandes

SELECT * FROM pgstattuple_approx('ventas.pedido');   -- usa el mapa de visibilidad: mucho más barato

SELECT version, tree_level, index_size, leaf_pages, avg_leaf_density, leaf_fragmentation
FROM   pgstatindex('ventas.pedido_cliente_idx');
```

```text
 table_len   | tuple_percent | dead_tuple_percent | free_percent
-------------+---------------+--------------------+--------------
 19327352832 |          48.2 |                3.1 |         44.9      ← casi la mitad del archivo es espacio libre reutilizable
```

### 6.3. Estrategia de almacenamiento y compresión por columna

```sql
SELECT attname, atttypid::regtype, attstorage, attcompression
FROM   pg_attribute
WHERE  attrelid = 'ventas.pedido'::regclass AND attnum > 0 AND NOT attisdropped;
-- attstorage: p = plain, e = external, x = extended, m = main

ALTER TABLE ventas.documento ALTER COLUMN contenido SET STORAGE EXTERNAL;   -- PDF ya comprimidos
ALTER TABLE ventas.pedido    ALTER COLUMN detalle   SET COMPRESSION lz4;    -- afecta a los valores nuevos
```

### 6.4. Tabla TOAST de una tabla

```sql
SELECT c.relname, t.relname AS tabla_toast,
       pg_size_pretty(pg_relation_size(t.oid)) AS tamano_toast
FROM   pg_class c
JOIN   pg_class t ON t.oid = c.reltoastrelid
WHERE  c.oid = 'ventas.pedido'::regclass;
--   relname | tabla_toast     | tamano_toast
--   pedido  | pg_toast_24611  | 3.1 GB
```

### 6.5. Espacio libre por página

```sql
CREATE EXTENSION IF NOT EXISTS pg_freespacemap;

SELECT count(*) AS paginas, pg_size_pretty(sum(avail)) AS libre_total,
       count(*) FILTER (WHERE avail > 4000) AS paginas_mas_de_media_vacias
FROM   pg_freespace('ventas.pedido');
```

### 6.6. `fillfactor` en una tabla muy actualizada

```sql
ALTER TABLE ventas.cuenta SET (fillfactor = 85);
-- Afecta a las páginas que se llenen a partir de ahora; para aplicarlo a toda la tabla, reescribirla
-- (VACUUM FULL / pg_repack) en una ventana adecuada.
SELECT relname, reloptions FROM pg_class WHERE relname = 'cuenta';
```

### 6.7. Índice BRIN para una tabla que crece por fecha

```sql
CREATE INDEX evento_fecha_brin ON app.evento USING brin (creado) WITH (pages_per_range = 64);

SELECT pg_size_pretty(pg_relation_size('app.evento_fecha_brin'))  AS brin,
       pg_size_pretty(pg_relation_size('app.evento_creado_btree')) AS btree;
--  brin   | btree
--  96 kB  | 4.2 GB
```

Tamaños ilustrativos: el BRIN guarda un resumen (mínimo y máximo) por cada 64 páginas; es eficaz solo si `creado` está correlacionado con el orden físico.

---

## 7. Enfoque profesional DBA

- **Comprender la cadena de E/S** y la relación entre las páginas de PostgreSQL, el sistema de archivos y el dispositivo.
- **Medir el espacio por componentes** (heap, TOAST, FSM, VM, índices) y la **hinchazón** con `pgstattuple` (o su versión aproximada) y `pgstatindex`.
- **Diseñar físicamente** las tablas: `fillfactor` para tablas muy actualizadas, separación de columnas grandes, compresión `lz4`, estrategias TOAST adecuadas, BRIN cuando hay correlación, particionamiento por tiempo.
- **Prever el crecimiento** por modificaciones masivas y planificarlas por lotes o con creación y sustitución.
- **Recuperar espacio** con la técnica adecuada (VACUUM, `pg_repack`, `REINDEX CONCURRENTLY`, eliminación de particiones), reservando `VACUUM FULL` para ventanas de mantenimiento.
- **Evitar patrones costosos** como `SELECT *` sobre tablas con columnas TOAST grandes.
- **Considerar el sistema de archivos** (XFS/ext4, `noatime`) y sus características (copia en escritura) en el diseño del almacenamiento.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `UPDATE`/`DELETE` masivos | Tabla e índices duplicados; espacio no devuelto | Lotes con `VACUUM`; crear y sustituir; particiones |
| Esperar que `VACUUM` reduzca el archivo | Solo trunca páginas vacías del final | Reescritura si hace falta |
| `VACUUM FULL` en producción | Bloqueo exclusivo largo | `pg_repack` |
| Reescrituras sin espacio libre suficiente | Fallo por disco lleno a mitad | Reservar el espacio de la copia |
| `SELECT *` con columnas TOAST grandes | Lecturas y descompresión innecesarias | Seleccionar columnas |
| Valores grandes actualizados a menudo | Hinchazón de la tabla TOAST | `VACUUM` adecuado; diseño |
| `fillfactor` 100 en tablas muy actualizadas | Pocas actualizaciones HOT | 80–90 |
| Contención en la extensión con muchas inserciones concurrentes | Esperas por el bloqueo de extensión | Versiones recientes (16+); particionamiento |
| Truncado del final bloqueado por lecturas largas | `VACUUM` espera o desiste del truncado; en réplicas, conflictos | `vacuum_truncate = false` en tablas afectadas |
| BRIN sin correlación física | Índice inútil | Comprobar `correlation` |
| `pgstattuple` sobre tablas enormes en producción | Lectura completa y carga de E/S | `pgstattuple_approx` |

---

## 9. Resumen conceptual

- Los datos recorren una **cadena de E/S**: gestor de búferes, gestor de almacenamiento (relación, *fork*, bloque → segmento de 1 GB y desplazamiento), llamadas al sistema, caché y sistema de archivos del SO, y dispositivo; la página de 8 kB ocupa varios bloques del sistema de archivos.
- Las tablas son **heaps** sin orden; las versiones nuevas van donde hay espacio según el **mapa de espacio libre**; `CLUSTER` ordena una vez y `fillfactor` deja espacio para actualizaciones HOT.
- Las relaciones **crecen** por extensión (con un bloqueo de extensión, por lotes desde la 16) y solo **se reducen** por truncado de páginas vacías del final (`VACUUM`) o por reescritura (`VACUUM FULL`, `CLUSTER`, `pg_repack`).
- **TOAST** comprime (`pglz`/`lz4`) y traslada fuera de línea, en fragmentos de unos 2 kB, los valores que hacen que la fila supere unos 2 kB, según la **estrategia** de cada columna (`PLAIN`, `EXTENDED`, `EXTERNAL`, `MAIN`); las consultas que no usan esas columnas no leen la tabla TOAST.
- El **mapa de espacio libre** (`_fsm`) y el **mapa de visibilidad** (`_vm`, *all-visible*/*all-frozen*) son estructuras auxiliares mantenidas por `VACUUM`.
- Los **índices B-tree** tienen metapágina, páginas internas y hojas enlazadas; la **deduplicación** (13+) y la **eliminación ascendente** (14+) reducen su tamaño y su hinchazón; **BRIN** resume rangos de bloques.
- La **hinchazón** se mide con `pgstattuple`/`pgstatindex` y se combate con diseño físico, `VACUUM` adecuado y reescrituras en línea.

---

## Referencias y documentación oficial

- [PostgreSQL — Database Physical Storage (visión general)](https://www.postgresql.org/docs/current/storage.html)
- [PostgreSQL — Database File Layout](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [PostgreSQL — TOAST](https://www.postgresql.org/docs/current/storage-toast.html)
- [PostgreSQL — Free Space Map](https://www.postgresql.org/docs/current/storage-fsm.html) y [Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html)
- [PostgreSQL — ALTER TABLE (`SET STORAGE`, `SET COMPRESSION`, `fillfactor`, `toast_tuple_target`, `vacuum_truncate`)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — CREATE TABLE: Storage Parameters](https://www.postgresql.org/docs/current/sql-createtable.html#SQL-CREATETABLE-STORAGE-PARAMETERS)
- [PostgreSQL — B-Tree Indexes: Implementation (deduplicación, eliminación ascendente)](https://www.postgresql.org/docs/current/btree.html)
- [PostgreSQL — BRIN Indexes](https://www.postgresql.org/docs/current/brin.html), [GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
- [PostgreSQL — pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html) y [pg_freespacemap](https://www.postgresql.org/docs/current/pgfreespacemap.html)
- [PostgreSQL — CLUSTER](https://www.postgresql.org/docs/current/sql-cluster.html) y [VACUUM (`FULL`, `TRUNCATE`)](https://www.postgresql.org/docs/current/sql-vacuum.html)
- [pg_repack — Reorganize tables in PostgreSQL databases with minimal locks](https://reorg.github.io/pg_repack/)

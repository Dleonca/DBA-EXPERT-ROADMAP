# Páginas y tuplas

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia la **estructura interna de una página** de PostgreSQL y de las **tuplas** (versiones de fila) que contiene, a nivel de bytes: la **cabecera de página** (`pd_lsn`, `pd_checksum`, `pd_flags`, `pd_lower`, `pd_upper`, `pd_special`, `pd_pagesize_version`, `pd_prune_xid`), los **punteros de línea** (*line pointers*) y sus estados (`LP_UNUSED`, `LP_NORMAL`, `LP_REDIRECT`, `LP_DEAD`), el espacio libre y el **espacio especial** de los índices; la **cabecera de tupla** (`t_xmin`, `t_xmax`, `t_cid`, `t_ctid`, `t_infomask2`, `t_infomask`, `t_hoff`), el **mapa de nulos**, la **alineación** y el relleno, la representación de los valores de longitud variable (cabeceras *varlena*, punteros TOAST); el **ciclo de vida** de las tuplas dentro de la página (inserción, actualización, cadenas HOT, **poda** y desfragmentación de la página, punteros muertos hasta `VACUUM`); los **límites** (tuplas por página, columnas por tabla, tamaño de fila); el efecto del **orden de las columnas**; la estructura de las páginas de **índices B-tree**; y la inspección con **`pageinspect`**. Los campos de la cabecera de tupla desde el punto de vista de la visibilidad se estudiaron en [S11D3](S11D3_MVCC.md) (secciones 2.2 a 2.4 y 3.3); el almacenamiento de las relaciones en archivos, en [S17D2](S17D2_ALMACENAMIENTO_FISICO.md). Versiones de referencia: **PostgreSQL 17** (con páginas de 8 kB y arquitectura de 64 bits).

---

## 1. Introducción

La **página** (o bloque) de 8 kB es la unidad fundamental de almacenamiento y de E/S de PostgreSQL: todas las tablas, índices, mapas y la mayoría de las estructuras se dividen en páginas, que se leen y escriben enteras, se cachean en `shared_buffers`, se protegen con sumas de verificación y se registran en el WAL. Dentro de cada página de una tabla viven las **tuplas**: las versiones de las filas con su cabecera de visibilidad.

Conocer la estructura de páginas y tuplas permite al DBA:

- **Calcular** cuánto ocupa realmente una fila y cuántas caben en una página, y por qué el orden de las columnas cambia el tamaño de una tabla.
- **Entender** mecanismos como las actualizaciones HOT, la poda de páginas, los punteros redirigidos y los punteros muertos, que determinan el comportamiento de `VACUUM` y de los índices.
- **Diagnosticar** corrupciones (errores de suma de verificación, punteros inválidos) y comportamientos extraños con `pageinspect`.
- **Interpretar** el `ctid` de las filas y su relación con los índices.

---

## 2. Fundamentos y conceptos

### 2.1. Disposición de una página

```text
 Byte 0                                                                          Byte 8191
 ┌──────────────┬───────────────────────┬──────────────────────┬──────────────────┬──────────┐
 │ Cabecera     │ Punteros de línea     │                      │ Tuplas           │ Espacio  │
 │ (24 bytes)   │ (4 bytes cada uno) →  │   Espacio libre      │ ← (desde el final)│ especial │
 └──────────────┴───────────────────────┴──────────────────────┴──────────────────┴──────────┘
                                        ↑ pd_lower             ↑ pd_upper        ↑ pd_special
```

- Los **punteros de línea** crecen desde el principio (tras la cabecera) hacia el final.
- Las **tuplas** se colocan desde el final hacia el principio.
- El **espacio libre** es el hueco entre ambos (`pd_upper − pd_lower`).
- El **espacio especial** está al final: vacío en las páginas de tablas; con datos propios del método de acceso en las páginas de índices.

Este diseño permite que los punteros sean estables (su número identifica la tupla dentro de la página) mientras las tuplas se pueden **mover** dentro de la página al compactarla.

### 2.2. Cabecera de página (`PageHeaderData`, 24 bytes)

| Campo | Tamaño | Contenido |
| --- | --- | --- |
| **`pd_lsn`** | 8 | LSN del último registro de WAL que modificó la página: la regla de escritura anticipada exige que el WAL hasta este LSN esté en disco antes de escribir la página ([S11D2](S11D2_ACID.md), sección 2.6) |
| **`pd_checksum`** | 2 | Suma de verificación de la página (si `data_checksums` está activo) |
| `pd_flags` | 2 | Indicadores: hay punteros libres (`PD_HAS_FREE_LINES`), la página está llena (`PD_PAGE_FULL`), todas las tuplas son visibles para todos (`PD_ALL_VISIBLE`) |
| **`pd_lower`** | 2 | Desplazamiento del inicio del espacio libre (final de los punteros) |
| **`pd_upper`** | 2 | Desplazamiento del final del espacio libre (inicio de las tuplas) |
| `pd_special` | 2 | Desplazamiento del espacio especial |
| `pd_pagesize_version` | 2 | Tamaño de página y versión del formato de página |
| `pd_prune_xid` | 4 | XID más antiguo de un `xmax` sin podar en la página: indica si merece la pena intentar una **poda** |

### 2.3. Punteros de línea (`ItemIdData`, 4 bytes)

Cada puntero ocupa 32 bits:

| Campo | Bits | Contenido |
| --- | --- | --- |
| `lp_off` | 15 | Desplazamiento de la tupla dentro de la página |
| `lp_flags` | 2 | Estado |
| `lp_len` | 15 | Longitud de la tupla |

| Estado (`lp_flags`) | Significado |
| --- | --- |
| **`LP_UNUSED`** (0) | Libre: puede reutilizarse para una tupla nueva |
| **`LP_NORMAL`** (1) | Apunta a una tupla con almacenamiento |
| **`LP_REDIRECT`** (2) | **Redirige** a otro puntero de la misma página (raíz de una cadena HOT cuya tupla original ya se eliminó); no tiene almacenamiento |
| **`LP_DEAD`** (3) | Tupla muerta cuyo espacio se liberó, pero el puntero se conserva porque **los índices aún pueden apuntar a él**; `VACUUM` lo convierte en `LP_UNUSED` tras limpiar los índices |

El **`ctid`** de una tupla es `(número de página, número de puntero)`: por ejemplo, `(1523, 7)` es el séptimo puntero de la página 1523. Los índices guardan `ctid` (llamados TID) para apuntar a las filas.

### 2.4. Tupla del *heap*

```text
 ┌───────────────────────────┬──────────────┬─────────┬─────────────────────────────────┐
 │ Cabecera (23 bytes)       │ Mapa de nulos│ Relleno │ Datos de usuario (columnas)     │
 │                           │ (opcional)   │         │ con alineación por tipo         │
 └───────────────────────────┴──────────────┴─────────┴─────────────────────────────────┘
 ←────────────────────── t_hoff (múltiplo de 8) ──────→
```

| Campo de la cabecera | Tamaño | Contenido |
| --- | --- | --- |
| `t_xmin` | 4 | XID que insertó la versión |
| `t_xmax` | 4 | XID que la borró, la sustituyó o la bloqueó |
| `t_cid` / `t_xvac` | 4 | Identificador de comando (o, históricamente, XID de `VACUUM FULL` antiguo) |
| **`t_ctid`** | 6 | TID de esta versión o de la **siguiente** versión de la fila |
| `t_infomask2` | 2 | Número de atributos (11 bits) e indicadores (`HEAP_HOT_UPDATED`, `HEAP_ONLY_TUPLE`, `HEAP_KEYS_UPDATED`) |
| `t_infomask` | 2 | Indicadores: hay nulos (`HEAP_HASNULL`), hay columnas de longitud variable, **bits de pista** (`XMIN_COMMITTED`, `XMIN_INVALID`, `XMAX_COMMITTED`, `XMAX_INVALID`), congelada, `xmax` es solo un bloqueo, `xmax` es un MultiXact... |
| `t_hoff` | 1 | Desplazamiento hasta los datos (cabecera + mapa de nulos + relleno) |

| Elemento | Detalle |
| --- | --- |
| **Mapa de nulos** | Solo existe si alguna columna de la tupla es nula (`HEAP_HASNULL`): un bit por columna. Las columnas nulas **no ocupan** espacio de datos |
| Relleno de la cabecera | `t_hoff` se alinea a 8 bytes (`MAXALIGN`): la cabecera ocupa en la práctica **24 bytes** sin nulos (23 + 1 de relleno) |
| Alineación de los datos | Cada columna se alinea según su tipo (`typalign`): `c` (1 byte), `s` (2), `i` (4), `d` (8) |
| Longitud total | La tupla completa se alinea a 8 bytes |

### 2.5. Representación de los valores

| Tipo de valor | Representación |
| --- | --- |
| Longitud fija (`integer` 4, `bigint` 8, `timestamp` 8, `boolean` 1, `uuid` 16...) | Bytes del valor, con su alineación |
| **Longitud variable** (*varlena*: `text`, `varchar`, `bytea`, `numeric`, `jsonb`...) | Cabecera de **1 byte** para valores de hasta 126 bytes (sin alineación) o de **4 bytes** para valores mayores; los valores comprimidos o fuera de línea tienen formatos de cabecera especiales |
| **Puntero TOAST** | 18 bytes (cabecera, tamaños original y almacenado, identificador del valor y de la tabla TOAST) ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md), sección 2.4) |
| `NULL` | Solo un bit en el mapa de nulos |

### 2.6. Límites

| Límite | Valor con páginas de 8 kB |
| --- | --- |
| Tuplas por página del *heap* | Hasta **291** (`MaxHeapTuplesPerPage`): limitado por el tamaño mínimo de tupla y puntero |
| Columnas por tabla | **1 600** (y menos si las columnas son anchas y no pueden trasladarse a TOAST) |
| Tamaño de un valor | 1 GB |
| Tamaño de fila en la página | Debe caber en una página; los valores grandes se trasladan a TOAST |
| Tamaño de una tabla | 32 TB (con bloques de 8 kB: 2³² bloques) |

---

## 3. Arquitectura y componentes

### 3.1. Páginas de índices B-tree

| Elemento | Contenido |
| --- | --- |
| Cabecera de página | La misma estructura que en las tablas |
| Punteros de línea | Apuntan a las **tuplas de índice** |
| **Tupla de índice** (`IndexTupleData`) | TID de la fila (6 bytes) + información de tamaño e indicadores (2 bytes) + valores de la clave; en índices deduplicados, una lista de TID (*posting list*) |
| ***High key*** | Primer elemento de las páginas que no son la más a la derecha de su nivel: el límite superior de las claves de la página |
| **Espacio especial** (`BTPageOpaqueData`) | Enlaces a las páginas hermanas izquierda y derecha (`btpo_prev`, `btpo_next`), nivel en el árbol, indicadores (hoja, raíz, página eliminada, semimuerta) |
| Metapágina (bloque 0) | Raíz, nivel, versión del formato B-tree |

Las entradas de índice **no** tienen información de visibilidad: para saber si la fila es visible, hay que visitar la tupla del *heap* (salvo en las exploraciones solo de índice sobre páginas *all-visible*).

### 3.2. Herramienta de inspección: `pageinspect`

| Función | Uso |
| --- | --- |
| `get_raw_page(relación, [fork,] bloque)` | Copia en bruto de una página |
| `page_header(página)` | Cabecera de página |
| `heap_page_items(página)` | Punteros y tuplas del *heap*, con todos los campos de cabecera |
| `heap_tuple_infomask_flags(t_infomask, t_infomask2)` | Decodifica los indicadores en texto |
| `bt_metap(índice)`, `bt_page_stats(índice, bloque)`, `bt_page_items(índice, bloque)` | Metapágina, estadísticas y entradas de un B-tree |
| `page_checksum(página, bloque)` | Calcula la suma de verificación |
| `fsm_page_contents`, funciones para GIN, GiST, BRIN, *hash* | Otras estructuras |

`pageinspect` requiere superusuario (lee páginas en bruto) y se usa con fines de diagnóstico y aprendizaje.

---

## 4. Funcionamiento interno

### 4.1. Inserción en una página

1. Se comprueba que el espacio libre (`pd_upper − pd_lower`) admite la tupla más un puntero (salvo que haya un puntero `LP_UNUSED` reutilizable).
2. La tupla se escribe justo antes de `pd_upper`, que se reduce en su longitud alineada.
3. Se añade (o reutiliza) un puntero de línea `LP_NORMAL` con el desplazamiento y la longitud; `pd_lower` aumenta en 4 bytes si el puntero es nuevo.
4. Se fija `pd_lsn` con el LSN del registro de WAL de la inserción.

### 4.2. Actualización HOT y cadena de versiones

Una actualización **HOT** (sin cambios en columnas indexadas y con espacio en la misma página; [S11D3](S11D3_MVCC.md), sección 3.3):

```text
 Antes:       puntero 3 (NORMAL) → tupla v1 (xmax=0)
 UPDATE HOT:  puntero 3 (NORMAL) → tupla v1 (xmax=1000, HEAP_HOT_UPDATED, t_ctid=(p,5))
              puntero 5 (NORMAL) → tupla v2 (xmin=1000, HEAP_ONLY_TUPLE)
 Índices:     siguen apuntando a (p,3); la búsqueda sigue la cadena 3 → 5 dentro de la página
```

Una actualización **no HOT** coloca la nueva versión donde haya espacio (posiblemente en otra página), con `t_ctid` de la antigua apuntando a ella, y añade entradas nuevas en **todos** los índices.

### 4.3. Poda y desfragmentación de la página

La **poda** (*pruning*) es una limpieza **oportunista** de una sola página que puede realizar cualquier proceso que la lea, sin esperar a `VACUUM`, cuando `pd_prune_xid` indica que puede haber tuplas muertas y la página está casi llena:

1. Las tuplas muertas (invisibles para todos según el horizonte) se eliminan:
   - Si son versiones antiguas de una **cadena HOT**, el puntero raíz pasa a **`LP_REDIRECT`** hacia la versión viva y los punteros intermedios pasan a **`LP_UNUSED`** (los índices siguen apuntando a la raíz, que redirige).
   - Si son tuplas muertas apuntadas desde índices (fin de una cadena no HOT, o filas borradas), el puntero pasa a **`LP_DEAD`** (el espacio se libera, pero el puntero queda hasta que `VACUUM` limpie los índices).
2. La página se **desfragmenta**: las tuplas vivas se desplazan para que el espacio libre quede contiguo (los punteros cambian de desplazamiento, pero conservan su número, por lo que los TID siguen siendo válidos).

La poda explica por qué las tablas con actualizaciones HOT pueden mantenerse estables sin `VACUUM` frecuente, mientras que las tablas con actualizaciones no HOT acumulan punteros `LP_DEAD` y entradas de índice obsoletas que solo `VACUUM` resuelve.

### 4.4. `VACUUM` a nivel de página

1. Primera pasada sobre el *heap*: poda las páginas y recoge los TID de los punteros `LP_DEAD`.
2. Pasada sobre los **índices**: elimina las entradas que apuntan a esos TID.
3. Segunda pasada sobre el *heap*: convierte esos punteros en **`LP_UNUSED`** (ya ningún índice los referencia), actualiza el mapa de espacio libre y el de visibilidad.

Esta secuencia se estudia con detalle en [S17D4](S17D4_VACUUM.md).

---

## 5. Conceptos técnicos importantes

### 5.1. Cálculo del tamaño de una fila

Para una tabla `(id bigint, activo boolean, cantidad integer, creado timestamptz, nota text)` sin nulos y con `nota` de 20 caracteres:

| Elemento | Bytes |
| --- | --- |
| Cabecera de tupla (23, alineada a 24) | 24 |
| `id bigint` (alineación 8) | 8 |
| `activo boolean` | 1 |
| Relleno hasta alineación 4 | 3 |
| `cantidad integer` | 4 |
| `creado timestamptz` (alineación 8; ya alineado) | 8 |
| `nota text` (cabecera de 1 byte + 20) | 21 |
| Relleno final hasta múltiplo de 8 | 3 |
| **Tupla** | **72** |
| Puntero de línea | 4 |
| **Total por fila** | **76** |

Con unos 8 168 bytes útiles por página (8 192 − 24 de cabecera), caben unas **107 filas** por página.

### 5.2. El orden de las columnas y el relleno

El relleno por alineación depende del **orden** de las columnas:

| Orden | Disposición | Tamaño de datos |
| --- | --- | --- |
| `(activo boolean, id bigint, flag boolean, creado timestamptz, cantidad integer)` | 1 + 7 relleno + 8 + 1 + 7 relleno + 8 + 4 (+ 4 final) | 40 bytes |
| `(id bigint, creado timestamptz, cantidad integer, activo boolean, flag boolean)` | 8 + 8 + 4 + 1 + 1 (+ 2 final) | 24 bytes |

Ordenar las columnas de **mayor a menor alineación** (8, 4, 2, 1 bytes, y al final las de longitud variable) puede reducir el tamaño de tablas con muchas columnas de tipos fijos en un porcentaje apreciable, con el consiguiente ahorro en caché, E/S y copias. El orden de las columnas no puede cambiarse después sin recrear la tabla, por lo que es una decisión de diseño inicial (con un beneficio que debe sopesarse frente a la legibilidad).

### 5.3. Punteros de línea y TID

| Aspecto | Consecuencia |
| --- | --- |
| Los TID son **estables dentro de la página** mientras la tupla viva | Los índices apuntan a TID; la desfragmentación no los invalida |
| Un `UPDATE` cambia el TID de la fila (salvo que los índices sigan la cadena HOT) | No usar `ctid` como identificador persistente en aplicaciones |
| Los punteros no se eliminan (solo pasan a `LP_UNUSED`) | Una página con muchos punteros sin uso conserva sus 4 bytes cada uno |
| `VACUUM FULL`, `CLUSTER` y reescrituras cambian todos los TID | — |

### 5.4. Corrupción a nivel de página

| Mensaje | Significado |
| --- | --- |
| `invalid page in block N of relation ...` | Cabecera de página inválida |
| `page verification failed, calculated checksum X but expected Y` | La suma de verificación no coincide: la página cambió en el almacenamiento ([S11D2](S11D2_ACID.md), sección 5.3) |
| `could not access status of transaction ...` | El `xmin`/`xmax` de una tupla referencia un XID cuyo estado ya no existe en `pg_xact` |
| `invalid line pointer` / `unexpected zero page` | Punteros o páginas dañadas |

Ante estos errores, el primer paso es **no empeorar** la situación: identificar los objetos afectados (con `amcheck` y `pageinspect`), preservar copias del estado actual y recuperar desde copias o réplicas. Opciones como `zero_damaged_pages` o `ignore_checksum_failure` descartan datos y solo se usan como último recurso, de forma consciente ([S15D5](S15D5_PARAMETROS_SERVIDOR.md), sección 5.2).

---

## 6. Ejemplos ilustrativos

### 6.1. Cabecera de una página

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;

SELECT * FROM page_header(get_raw_page('ventas.cuenta', 0));
```

```text
    lsn     | checksum | flags | lower | upper | special | pagesize | version | prune_xid
------------+----------+-------+-------+-------+---------+----------+---------+-----------
 3A/9E4F1B20|   -18233 |     0 |   452 |  1184 |    8192 |     8192 |       4 |    734512
```

Resultado ilustrativo: 452 − 24 = 428 bytes de punteros (107 punteros), espacio libre de 1 184 − 452 = 732 bytes, sin espacio especial (es una tabla), y un `prune_xid` que indica que puede haber versiones que podar.

### 6.2. Punteros y tuplas de una página

```sql
SELECT lp, lp_off, lp_flags, lp_len, t_xmin, t_xmax, t_ctid, t_hoff,
       t_infomask2 & 2047 AS natts,
       (heap_tuple_infomask_flags(t_infomask, t_infomask2)).combined_flags AS indicadores
FROM   heap_page_items(get_raw_page('ventas.cuenta', 0))
LIMIT  6;
```

```text
 lp | lp_off | lp_flags | lp_len | t_xmin | t_xmax | t_ctid | t_hoff | natts |            indicadores
----+--------+----------+--------+--------+--------+--------+--------+-------+-----------------------------------
  1 |   8120 |        1 |     72 |    901 |      0 | (0,1)  |     24 |     5 | {HEAP_XMIN_COMMITTED,HEAP_XMAX_INVALID}
  2 |      5 |        2 |      0 |        |        |        |        |       |                                    ← REDIRECT al puntero 5
  3 |      0 |        0 |      0 |        |        |        |        |       |                                    ← UNUSED
  4 |      0 |        3 |      0 |        |        |        |        |       |                                    ← DEAD (esperando a VACUUM)
  5 |   7976 |        1 |     72 |   1020 |      0 | (0,5)  |     24 |     5 | {HEAP_XMIN_COMMITTED,HEAP_ONLY_TUPLE}
  6 |   7904 |        1 |     72 |    905 |   1031 | (0,7)  |     24 |     5 | {HEAP_XMIN_COMMITTED,HEAP_HOT_UPDATED}
```

Resultado ilustrativo que muestra todos los estados: una tupla normal, un puntero redirigido (raíz de una cadena HOT podada), uno libre, uno muerto, una tupla HOT y una tupla actualizada en HOT cuya nueva versión está en el puntero 7.

### 6.3. Efecto del mapa de nulos y de la alineación

```sql
CREATE TABLE prueba_nulos (a bigint, b bigint, c bigint, d text);
INSERT INTO prueba_nulos VALUES (1, 2, 3, 'x'), (1, NULL, NULL, NULL);

SELECT lp, lp_len, t_hoff, t_bits
FROM   heap_page_items(get_raw_page('prueba_nulos', 0));
--  lp | lp_len | t_hoff |  t_bits
--   1 |     50 |     24 |
--   2 |     32 |     24 | 10000000     ← mapa de nulos: solo la columna a tiene valor
```

La segunda fila ocupa menos: las columnas nulas no tienen datos, solo un bit en el mapa (que, para pocas columnas, cabe en el byte de relleno de la cabecera).

### 6.4. Comparar órdenes de columnas

```sql
CREATE TABLE orden_malo  (f1 boolean, n1 bigint, f2 boolean, t1 timestamptz, i1 integer);
CREATE TABLE orden_bueno (n1 bigint, t1 timestamptz, i1 integer, f1 boolean, f2 boolean);
INSERT INTO orden_malo  SELECT true, g, false, now(), g FROM generate_series(1, 1000000) g;
INSERT INTO orden_bueno SELECT g, now(), g, true, false FROM generate_series(1, 1000000) g;

SELECT pg_size_pretty(pg_relation_size('orden_malo'))  AS malo,
       pg_size_pretty(pg_relation_size('orden_bueno')) AS bueno;
--  malo  | bueno
--  65 MB | 50 MB
```

Tamaños ilustrativos del orden de magnitud de la diferencia (cabecera de 24 bytes + datos de 40 frente a 24 bytes, más el puntero).

### 6.5. Página de un índice B-tree

```sql
SELECT * FROM bt_metap('ventas.cuenta_pkey');
--  magic | version | root | level | fastroot | fastlevel | ... | allequalimage
--  340322|       4 |  412 |     2 |      412 |         2 | ... | t

SELECT * FROM bt_page_stats('ventas.cuenta_pkey', 1);
--  blkno | type | live_items | dead_items | avg_item_size | page_size | free_size | btpo_prev | btpo_next | btpo_level
--      1 | l    |        367 |          0 |            16 |      8192 |       808 |         0 |         2 |          0

SELECT itemoffset, ctid, itemlen, data FROM bt_page_items('ventas.cuenta_pkey', 1) LIMIT 3;
--  itemoffset |  ctid  | itemlen |          data
--           1 | (3,1)  |      16 | 6f 01 00 00 00 00 00 00      ← high key
--           2 | (0,1)  |      16 | 01 00 00 00 00 00 00 00
--           3 | (0,5)  |      16 | 02 00 00 00 00 00 00 00
```

Página hoja (`type = l`) con 367 entradas de 16 bytes (8 de cabecera de tupla de índice + 8 de clave `bigint`), enlazada con la página 2 a su derecha.

### 6.6. Verificar la integridad estructural

```sql
CREATE EXTENSION IF NOT EXISTS amcheck;

SELECT bt_index_check('ventas.cuenta_pkey', heapallindexed => true);   -- índice y su correspondencia con la tabla
SELECT * FROM verify_heapam('ventas.cuenta');                          -- tuplas del heap (14+)
```

`amcheck` detecta inconsistencias lógicas (orden de claves, tuplas con XID imposibles) que las sumas de verificación no detectan.

---

## 7. Enfoque profesional DBA

- **Conocer la estructura** de página (cabecera, punteros, tuplas, espacio especial) y de tupla (cabecera, mapa de nulos, alineación, *varlena*, punteros TOAST) para razonar sobre tamaños y comportamientos.
- **Estimar el tamaño** de las filas y de las tablas en la fase de diseño, y **ordenar las columnas** por alineación cuando el volumen lo justifique.
- **Comprender** las cadenas HOT, la poda, los punteros redirigidos y muertos, y su relación con `VACUUM` y los índices.
- **No usar `ctid`** como identificador persistente en aplicaciones.
- **Usar `pageinspect` y `amcheck`** para diagnosticar problemas de almacenamiento y verificar la integridad, con cuidado (privilegios de superusuario, lectura de datos en bruto).
- **Actuar con prudencia ante errores de corrupción**: preservar evidencias, identificar el alcance, recuperar desde copias o réplicas y solo como último recurso usar las opciones que descartan datos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Columnas con mal orden de alineación en tablas enormes | Espacio, caché y E/S desperdiciados | Diseñar el orden inicial |
| Usar `ctid` como clave en aplicaciones | Cambia con actualizaciones y reescrituras | Claves primarias |
| Muchas actualizaciones no HOT | Punteros `LP_DEAD` e índices que crecen hasta `VACUUM` | `fillfactor`, revisar índices |
| Tablas con más de cientos de columnas | Límite de 1 600 y filas que no caben | Normalizar o usar `jsonb` |
| Filas cercanas al umbral TOAST | Comportamiento variable entre filas | `toast_tuple_target`, diseño |
| `pageinspect` en producción por usuarios no administradores | Exposición de datos en bruto | Solo superusuarios y con propósito |
| Errores de suma de verificación | Corrupción del almacenamiento | Investigar el hardware; recuperar desde copias |
| `zero_damaged_pages` como "solución" | Pérdida silenciosa de filas | Solo como último recurso, documentado |

---

## 9. Resumen conceptual

- La **página** de 8 kB tiene una **cabecera** de 24 bytes (`pd_lsn` para la regla de escritura anticipada, `pd_checksum`, `pd_lower`/`pd_upper` que delimitan el espacio libre, `pd_special`, `pd_prune_xid`), **punteros de línea** de 4 bytes que crecen desde el principio, **tuplas** que se colocan desde el final y un **espacio especial** usado por los índices.
- Los **punteros de línea** (`lp_off`, `lp_flags`, `lp_len`) tienen cuatro estados: **`LP_UNUSED`**, **`LP_NORMAL`**, **`LP_REDIRECT`** (raíz de una cadena HOT podada) y **`LP_DEAD`** (espacio liberado, puntero conservado hasta limpiar los índices); el **`ctid`** es (página, puntero).
- La **tupla** tiene una cabecera de 23 bytes (24 con relleno) con `t_xmin`, `t_xmax`, `t_cid`, `t_ctid`, `t_infomask2`, `t_infomask` y `t_hoff`, un **mapa de nulos** opcional (los nulos no ocupan datos) y datos alineados según el tipo; los valores de longitud variable llevan cabecera de 1 o 4 bytes y los fuera de línea, un puntero TOAST de 18 bytes.
- La **alineación** hace que el **orden de las columnas** influya en el tamaño de las filas; ordenarlas de mayor a menor alineación reduce el relleno.
- Las **actualizaciones HOT** crean cadenas dentro de la página; la **poda** oportunista elimina versiones muertas y **desfragmenta** la página sin cambiar los TID; `VACUUM` convierte los punteros `LP_DEAD` en `LP_UNUSED` tras limpiar los índices.
- Las páginas de **índices B-tree** contienen tuplas de índice (TID + clave), la *high key* y enlaces a las hermanas en el espacio especial; no tienen información de visibilidad.
- **`pageinspect`** y **`amcheck`** permiten inspeccionar y verificar páginas, tuplas e índices.

---

## Referencias y documentación oficial

- [PostgreSQL — Database Page Layout (cabecera de página, punteros, tuplas, alineación)](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL — pageinspect](https://www.postgresql.org/docs/current/pageinspect.html)
- [PostgreSQL — amcheck](https://www.postgresql.org/docs/current/amcheck.html)
- [PostgreSQL — `pg_type` (`typalign`, `typlen`, `typstorage`)](https://www.postgresql.org/docs/current/catalog-pg-type.html)
- [PostgreSQL — Appendix K: PostgreSQL Limits](https://www.postgresql.org/docs/current/limits.html)
- [PostgreSQL — TOAST](https://www.postgresql.org/docs/current/storage-toast.html)
- [PostgreSQL — B-Tree Indexes: Implementation](https://www.postgresql.org/docs/current/btree.html)
- [Código fuente de PostgreSQL — `src/include/storage/bufpage.h`, `src/include/access/htup_details.h`, `src/include/storage/itemid.h`](https://github.com/postgres/postgres/tree/master/src/include)
- [Código fuente de PostgreSQL — README de HOT y de la poda (`src/backend/access/heap/README.HOT`)](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/README.HOT)

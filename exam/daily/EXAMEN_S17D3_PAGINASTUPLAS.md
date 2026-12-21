# Examen diario — Semana 17, Día 3: Páginas y tuplas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 17, Día 3: *Páginas y tuplas*), `FUNDAMENTALS/S17D3_PAGINAS_TUPLAS.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de estructura e interpretación):**
  - Disposición de una página (cabecera, punteros, espacio libre, tuplas, espacio especial) y cabecera de página (`pd_lsn`, `pd_checksum`, `pd_lower`, `pd_upper`, `pd_prune_xid`).
  - Punteros de línea y sus estados (`LP_UNUSED`, `LP_NORMAL`, `LP_REDIRECT`, `LP_DEAD`); `ctid`.
  - Tupla del *heap* (cabecera, `t_xmin`, `t_xmax`, `t_ctid`, `t_infomask`, bits de pista, mapa de nulos, alineación).
  - Representación de los valores (fijos, *varlena*, puntero TOAST, `NULL`); límites.
  - Páginas de índices B-tree; inspección con `pageinspect`.
  - Inserción en una página; actualización HOT y cadena de versiones; poda y desfragmentación; VACUUM a nivel de página.
  - Cálculo del tamaño de una fila; orden de las columnas y relleno; estabilidad de los TID; corrupción a nivel de página.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - VACUUM en detalle → Semana 17, Día 4; autovacuum → Semana 17, Día 5.
  - Reindexación y `amcheck` en mantenimiento → Semana 24.
  - MVCC profundo, visibilidad, XID y *wraparound* → Semana 28; WAL interno → Semana 29.
  - Índices avanzados → Semana 35.
  - Recuperación de corrupción desde copias → Semanas 41 y 43.

---

## Sección teórica

1. Describe la disposición de una página. ¿Por qué los punteros crecen desde el principio y las tuplas desde el final? ¿Qué ventaja da para mover tuplas?

2. Explica `pd_lsn`, `pd_checksum`, `pd_lower`, `pd_upper` y `pd_prune_xid`. ¿Qué relación tiene `pd_lsn` con la escritura anticipada?

3. Explica los cuatro estados de un puntero de línea. ¿Por qué un puntero `LP_DEAD` no puede pasar directamente a `LP_UNUSED`?

4. Explica los campos `t_xmin`, `t_xmax` y `t_ctid` de la cabecera de una tupla. ¿Qué son los bits de pista?

5. ¿Cómo se representan los valores nulos y los de longitud variable? ¿Por qué la cabecera ocupa en la práctica 24 bytes?

6. Describe una página de índice B-tree. ¿Por qué las entradas de índice no permiten saber si una fila es visible?

7. Explica la actualización HOT a nivel de página y la cadena de versiones. ¿Qué diferencia hay con una actualización no HOT respecto a los índices?

8. Explica la poda oportunista y la desfragmentación. ¿Por qué las tablas con actualizaciones HOT se mantienen estables sin VACUUM frecuente?

9. Describe las tres pasadas de VACUUM a nivel de página.

---

## Sección práctica

**Ejercicio 1. Tamaño de fila.** Una tabla tiene `(activo boolean, id bigint, cantidad integer, flag boolean, creado timestamptz, nota text)`, sin nulos, con `nota` de 30 caracteres.

a) Calcula el tamaño de la tupla con este orden de columnas (cabecera, datos, relleno).
b) Propón un orden mejor y calcula el nuevo tamaño.
c) Calcula cuántas filas caben por página en cada caso.
d) ¿Qué ahorro supondría en una tabla de 500 millones de filas?
e) Si `nota` fuera nula en una fila, ¿cómo cambiaría su tamaño?
f) ¿Qué inconveniente tiene reordenar las columnas de una tabla existente?

**Ejercicio 2. Seguir una actualización.** La fila con `ctid (10,3)` se actualiza dos veces cambiando una columna no indexada, con espacio en la página.

a) Describe el estado de los punteros y tuplas tras cada actualización (`xmin`, `xmax`, `t_ctid`, indicadores).
b) ¿A qué TID apuntan los índices y cómo encuentran la versión viva?
c) Tras la poda, cuando las versiones antiguas son invisibles para todos, ¿qué estado tienen los punteros?
d) Si la segunda actualización cambiara una columna indexada y no hubiera espacio, ¿qué cambiaría?
e) ¿Por qué no se debe usar `ctid` como identificador persistente?

**Ejercicio 3. Inspección.** Con `pageinspect`:

a) ¿Qué funciones usarías para ver la cabecera de la página 0 de una tabla y sus tuplas?
b) ¿Cómo decodificarías `t_infomask`?
c) ¿Cómo verías las entradas de una página hoja de un índice?
d) ¿Qué requiere `pageinspect` y para qué se usa?
e) ¿Qué indica una página con `pd_lower` y `pd_upper` muy próximos?

**Ejercicio 4. Corrupción.** Indica qué significa cada mensaje y la primera acción:

a) `page verification failed, calculated checksum X but expected Y`.
b) `invalid page in block N of relation ...`.
c) `could not access status of transaction ...`.
d) `unexpected zero page`.
e) ¿Qué principio debe guiar la respuesta y qué herramientas ayudan a identificar los objetos afectados?
f) ¿Por qué `zero_damaged_pages` es un último recurso?

**Ejercicio 5. Límites y consecuencias.** Analiza:

a) ¿Cuántas tuplas caben como máximo en una página y por qué?
b) ¿Cuántas columnas admite una tabla y qué lo reduce?
c) ¿Cuál es el tamaño máximo de una tabla con páginas de 8 kB?
d) ¿Por qué una página con muchos punteros `LP_UNUSED` sigue ocupando espacio en ellos?
e) ¿Qué operaciones cambian todos los TID de una tabla?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cabecera, punteros →, espacio libre, ← tuplas, especial. Los números de puntero son estables mientras las tuplas se compactan dentro de la página. |
| T2 | LSN de la última modificación (el WAL hasta él debe estar en disco antes de escribir la página); suma de verificación; inicio y fin del espacio libre; XID más antiguo para decidir la poda. |
| T3 | UNUSED libre; NORMAL con tupla; REDIRECT raíz HOT; DEAD espacio liberado pero puntero conservado. Los índices aún pueden apuntar a él: solo se libera tras limpiarlos. |
| T4 | XID que la insertó, XID que la borró, sustituyó o bloqueó, TID propio o de la siguiente versión. Bits de pista: guardan el estado confirmado o abortado de xmin y xmax para no consultar pg_xact. |
| T5 | Nulos: un bit en el mapa, sin datos. Varlena: cabecera de 1 byte (≤126) o de 4. Cabecera de 23 bytes alineada a 8. |
| T6 | Misma cabecera, tuplas de índice con TID y clave (o posting list), high key, especial con hermanas y nivel. No guardan xmin/xmax. |
| T7 | Nueva versión en la misma página: HEAP_HOT_UPDATED / HEAP_ONLY_TUPLE y t_ctid encadenado; los índices apuntan a la raíz. No HOT: entradas nuevas en todos los índices. |
| T8 | Cualquier proceso limpia una página según pd_prune_xid: REDIRECT para la raíz HOT, UNUSED para los intermedios, DEAD para tuplas con índice; compacta el espacio sin cambiar los TID. |
| T9 | Poda y recogida de los TID DEAD → limpieza de índices → DEAD pasan a UNUSED, FSM y VM. |
| P1 | a) 24 + 1 + 7 + 8 + 4 + 1 + 3 + 8 + 31 = 87 → 88 alineado (la guía admite el cálculo razonado). b) (id, creado, cantidad, activo, flag, nota): 24 + 8 + 8 + 4 + 1 + 1 + 31 = 77 → 80. c) 8168 / (88+4) ≈ 88 filas frente a 8168 / 84 ≈ 97. d) ~9 % menos páginas (decenas de GB). e) Mapa de nulos (la cabecera puede crecer por alineación) y sin bytes de nota. f) Requiere reescribir la tabla. |
| P2 | a) Tras la 1.ª: (10,3) xmax=A, HOT_UPDATED, t_ctid=(10,x); (10,x) xmin=A, HEAP_ONLY. La 2.ª encadena (10,x)→(10,y). b) A (10,3), siguiendo la cadena. c) (10,3) REDIRECT → (10,y); los intermedios UNUSED. d) No HOT: versión en otra página y entradas nuevas en todos los índices. e) Cambia con los UPDATE y las reescrituras. |
| P3 | a) `page_header(get_raw_page('t',0))`, `heap_page_items(...)`. b) `heap_tuple_infomask_flags`. c) `bt_page_items`, `bt_page_stats`, `bt_metap`. d) Superusuario; diagnóstico y aprendizaje. e) La página está casi llena. |
| P4 | a) Página cambiada en el almacenamiento. b) Cabecera inválida. c) Un XID sin estado en pg_xact. d) Página a ceros. e) No empeorar: amcheck y pageinspect, preservar el estado actual y recuperar desde copias o réplicas. f) Destruye datos. |
| P5 | a) 291, por el tamaño mínimo de tupla más puntero. b) 1.600; menos si las columnas son anchas y no van a TOAST. c) 32 TB. d) Los punteros no se eliminan: 4 bytes cada uno. e) VACUUM FULL, CLUSTER y reescrituras. |

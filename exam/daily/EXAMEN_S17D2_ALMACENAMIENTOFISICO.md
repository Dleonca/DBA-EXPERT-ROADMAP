# Examen diario — Semana 17, Día 2: Almacenamiento físico

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 17, Día 2: *Almacenamiento físico*), `FUNDAMENTALS/S17D2_ALMACENAMIENTO_FISICO.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de funcionamiento y diseño físico):**
  - Cadena de E/S y unidades de cada capa (página de 8 kB, segmento de 1 GB, bloque del sistema de archivos).
  - Organización *heap*, `CLUSTER`, `fillfactor` y correlación física.
  - Crecimiento (extensión), reutilización, truncado del final y compactación.
  - TOAST (umbral, estrategias, compresión, fragmentos, puntero) y sus consecuencias.
  - Mapa de espacio libre y mapa de visibilidad.
  - Almacenamiento de los índices B-tree (metapágina, hojas, deduplicación, eliminación ascendente, `fillfactor`).
  - Relación entre una tabla y sus archivos; funciones de tamaño; almacenamiento y SO (XFS/ext4, `noatime`, copia en escritura).
  - Inserción de una fila; efecto de un `UPDATE` masivo en el tamaño; lectura de un valor TOAST.
  - Hinchazón y su medición; decisiones de diseño físico; técnicas para recuperar espacio.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estructura interna de páginas y tuplas → Semana 17, Día 3; VACUUM → Semana 17, Día 4; autovacuum → Semana 17, Día 5.
  - Reindexación y bloat en mantenimiento → Semana 24.
  - Buffer manager interno → Semana 27; MVCC, visibility map y XID en profundidad → Semana 28.
  - Índices GIN, GiST y BRIN en detalle → Semana 35.
  - Particionamiento → Semana 68; `pg_repack` y operaciones en línea → Semana 71.

---

## Sección teórica

1. Describe la cadena de E/S desde el ejecutor hasta el dispositivo. ¿Por qué el tamaño de página de 8 kB frente a bloques de 4 kB del sistema de archivos crea el riesgo de páginas rotas?

2. ¿Qué implica la organización *heap* para el orden de las filas? ¿Qué hace `CLUSTER` y por qué su efecto no es permanente?

3. Explica la extensión de una relación, la reutilización del espacio y el truncado del final. ¿Por qué el archivo no se reduce tras borrar la mitad de la tabla?

4. ¿Cuándo actúa TOAST? Compara las estrategias `PLAIN`, `EXTENDED`, `EXTERNAL` y `MAIN`.

5. Describe el proceso de TOAST: compresión, traslado fuera de línea, fragmentos y puntero. ¿Qué consecuencias tiene para `SELECT *` y para un `UPDATE` de otra columna?

6. Explica el mapa de espacio libre y el mapa de visibilidad: contenido y uso.

7. Describe la estructura de un índice B-tree. ¿Qué aportan la deduplicación y la eliminación ascendente?

8. Compara `pg_relation_size`, `pg_table_size`, `pg_indexes_size` y `pg_total_relation_size`.

9. ¿Qué es la hinchazón física, cuáles son sus orígenes y cómo se mide de forma exacta y aproximada?

---

## Sección práctica

**Ejercicio 1. Un UPDATE masivo.** Una tabla de 10 GB, sin espacio libre, recibe un `UPDATE` de todas sus filas que cambia una columna indexada.

a) Explica qué ocurre con el tamaño de la tabla y por qué.
b) ¿Qué ocurre con los índices?
c) ¿Qué hace el `VACUUM` posterior y cuánto ocupa el archivo después?
d) ¿Cómo devolverías el espacio al SO? Compara las técnicas por bloqueo.
e) ¿Cómo habrías planteado la operación para evitar este efecto?
f) ¿Qué espacio adicional necesitan las técnicas de reescritura?

**Ejercicio 2. TOAST.** Una tabla `documento` tiene una columna `contenido jsonb` de 50 kB por fila de media.

a) ¿Qué ocurre al insertar una fila?
b) Una consulta lista 10.000 documentos con `SELECT *`. ¿Por qué es lenta, aunque el plan solo muestra un recorrido de la tabla?
c) ¿Qué propondrías para mejorarla?
d) ¿Qué compresión elegirías y por qué?
e) ¿Cuándo usarías la estrategia `EXTERNAL`?
f) Los documentos se modifican con frecuencia. ¿Qué otra tabla necesitará VACUUM?

**Ejercicio 3. Diseño físico.** Indica la decisión adecuada y su efecto:

a) Una tabla de sesiones con actualizaciones constantes de una columna no indexada.
b) Una tabla de eventos con fechas de inserción crecientes consultada por rango de fechas.
c) Una tabla con una columna de texto largo que casi nunca se consulta.
d) Purgar mensualmente datos antiguos sin hinchazón.
e) Una tabla con columnas en un orden que provoca mucho relleno por alineación.
f) Un sistema de archivos para el directorio de datos y sus opciones de montaje.

**Ejercicio 4. Medición.** Analiza:

a) ¿Cómo medirías con exactitud el porcentaje de tuplas muertas y espacio libre de una tabla?
b) ¿Qué alternativa más barata usarías en una tabla de 2 TB?
c) ¿Qué indicadores de `pgstatindex` revelan un índice hinchado?
d) ¿Cómo verías el espacio libre por página?
e) ¿Cómo calcularías cuánto ocupa la parte TOAST de una tabla?

**Ejercicio 5. Inserción e índices.** Analiza:

a) Describe los pasos de la inserción de una fila.
b) ¿Qué es el bloqueo de extensión y cuándo puede ser un cuello de botella?
c) ¿Por qué los índices necesitan VACUUM?
d) ¿Por qué el `fillfactor` por defecto de los B-tree es 90 y el de las tablas 100?
e) ¿Cómo afecta la correlación física al coste de los recorridos por índice?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Ejecutor → buffer manager → smgr (relación, fork, bloque → segmento y desplazamiento) → syscalls → FS y caché → volúmenes → dispositivo. Una página ocupa dos bloques del FS: una caída puede escribir solo uno (full_page_writes). |
| T2 | Sin orden garantizado: las filas van donde indica el FSM y los UPDATE las mueven. CLUSTER reescribe una vez según un índice (bloqueo exclusivo) y el orden se degrada después. |
| T3 | Extensión al final con bloqueo de extensión; VACUUM registra el espacio en el FSM; trunca solo las páginas vacías del final. El espacio intermedio queda dentro del archivo. |
| T4 | Filas de más de ~2 kB. PLAIN: nada; EXTENDED: comprime y saca fuera de línea; EXTERNAL: fuera de línea sin comprimir; MAIN: comprime y saca solo como último recurso. |
| T5 | Comprimir (pglz/lz4); si sigue siendo grande, fragmentos de ~2 kB en la tabla TOAST con índice; puntero de 18 bytes. SELECT * lee y descomprime todo; un UPDATE de otra columna copia el puntero. |
| T6 | FSM: espacio libre aproximado por página, en árbol (inserciones). VM: bits all-visible/all-frozen (VACUUM omite páginas y permite index-only scans). |
| T7 | Metapágina, raíz e internas, hojas enlazadas con high key. Deduplicación: posting lists para claves repetidas; eliminación ascendente: limpia versiones antes de dividir la página. |
| T8 | Un fork; tabla + TOAST + FSM + VM; índices; todo. |
| T9 | Espacio por encima de lo que necesitan los datos vivos: versiones muertas, espacio disperso, índices medio vacíos, TOAST muerto. pgstattuple/pgstatindex (exacto); pgstattuple_approx o estimaciones con pg_stats. |
| P1 | a) ~20 GB: las versiones nuevas van al final. b) Entradas nuevas para cada fila: crecen. c) Marca ~10 GB como reutilizables; el archivo sigue en ~20 GB. d) VACUUM FULL/CLUSTER (ACCESS EXCLUSIVE) frente a pg_repack/pg_squeeze (bloqueos breves). e) Lotes con VACUUM o crear y sustituir; fillfactor para HOT. f) El tamaño final de la relación. |
| P2 | a) Se comprime y se traslada a TOAST en fragmentos; queda un puntero. b) Lee y descomprime los valores TOAST mediante accesos por índice no visibles en el plan. c) Seleccionar solo las columnas necesarias o una tabla aparte. d) lz4 (menos CPU). e) Valores leídos por trozos (substring) o ya comprimidos. f) La tabla TOAST. |
| P3 | a) fillfactor 80–90 para HOT. b) BRIN. c) Tabla aparte. d) Particionamiento por tiempo y eliminar particiones. e) Reordenar las columnas por alineación. f) XFS o ext4 con noatime. |
| P4 | a) pgstattuple (tuple, dead_tuple y free_percent). b) pgstattuple_approx. c) avg_leaf_density baja, leaf_fragmentation alta. d) pg_freespacemap. e) pg_table_size − pg_relation_size('main') − fsm − vm, o el tamaño de la tabla pg_toast asociada. |
| P5 | a) TOAST si procede → página (la última de la sesión o FSM) → extender → tupla, WAL y página sucia → entradas en todos los índices. b) Protege la extensión del archivo; con inserciones concurrentes intensas. c) No tienen visibilidad: sus entradas obsoletas se limpian con VACUUM. d) Espacio para inserciones en medio del índice; las tablas se llenan al final. e) Con buena correlación se visitan menos páginas distintas. |

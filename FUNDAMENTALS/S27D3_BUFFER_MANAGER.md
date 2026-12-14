# El gestor de búferes de PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la estructura del *buffer pool* (descriptores, etiquetas, tabla de correspondencia, estado, anillos) se estudió en [S27D2](S27D2_SHARED_BUFFERS.md); las capas de acceso a datos, en [S27D1](S27D1_ARQUITECTURA_INTERNA.md) (sección 2.3). Este documento estudia los **algoritmos** del gestor de búferes (`src/backend/storage/buffer`): la **lectura** de una página (`ReadBuffer`: búsqueda, *pin*, acierto, fallo, elección de víctima, lectura); las reglas de ***pins*** y **bloqueos de contenido**; el **barrido del reloj** en detalle; el **desalojo** de búferes sucios y la regla de **escritura anticipada** (WAL antes que datos); las **tres vías de escritura** (*checkpointer*, *background writer*, procesos cliente) y su ajuste; el control de la ***writeback*** del SO; las **escrituras provocadas por lecturas** (bits de pista, poda); las **imágenes de página completa** y las páginas rotas; las **sumas de verificación**; las **lecturas en flujo** (17) y la **E/S asíncrona** (18); y los **eventos de espera** y métricas asociados. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El gestor de búferes es el intermediario entre los métodos de acceso (que piensan en páginas y tuplas) y el almacenamiento (que piensa en bloques de archivos). Garantiza tres cosas a la vez:

- que varios procesos puedan leer y modificar páginas compartidas **sin corromperlas** (*pins* y bloqueos de contenido);
- que una página modificada nunca llegue al disco **antes que su WAL** (escritura anticipada, base de la recuperación);
- que la caché se reutilice de forma razonable (**reemplazo**) y que las escrituras se repartan entre procesos auxiliares para no penalizar a las sesiones.

Muchos síntomas de rendimiento se explican aquí: sesiones que esperan `BufferPin`, contención en `BufferContent`, consultas de solo lectura que **escriben**, *checkpoints* que saturan el almacenamiento, procesos cliente que escriben páginas sucias por falta de búferes limpios.

---

## 2. Fundamentos y conceptos

### 2.1. *Pins* y bloqueos de contenido

| Mecanismo | Qué protege | Duración | Reglas |
| --- | --- | --- | --- |
| ***Pin*** (fijación) | Que el búfer **no se desaloje** ni cambie de página mientras se usa | Mientras el proceso use la página (por ejemplo, durante un recorrido, entre la obtención de tuplas) | Incrementa el `refcount`; varios procesos pueden fijar el mismo búfer; un proceso puede leer tuplas de un búfer fijado sin bloqueo de contenido si ya comprobó su visibilidad |
| **Bloqueo de contenido** (*LWLock* compartido o exclusivo) | El **contenido** de la página | Corta: mientras se examina o modifica la página | Compartido para leer; exclusivo para modificar; requiere *pin* previo |
| **Bloqueo de limpieza** (*cleanup lock*) | Bloqueo exclusivo + ser **el único** con el búfer fijado | Corta | Necesario para eliminar tuplas o reorganizar la página (`VACUUM`, poda); si otro proceso mantiene un *pin*, se espera (`BufferPin`) o se omite la página |

Un recorrido o un cursor que mantiene un *pin* durante mucho tiempo (por ejemplo, un cursor abierto en una sesión inactiva sobre una página) puede impedir que `VACUUM` limpie esa página, y en las réplicas provocar conflictos `confl_bufferpin` ([S24D3](S24D3_VACUUM_AVANZADO.md), ejemplo 6.5).

### 2.2. Lectura de una página: `ReadBuffer`

```text
ReadBuffer(relación, fork, bloque)
 1. Calcular la BufferTag y su hash → partición de la tabla de correspondencia
 2. LWLock BufferMapping (compartido) de la partición; buscar la etiqueta
    ├─ ACIERTO: fijar el búfer (refcount++, usage_count++ hasta 5); liberar el LWLock; devolver
    └─ FALLO:  liberar; obtener una víctima (StrategyGetBuffer, §2.3)
 3. Si la víctima está sucia: asegurar el WAL hasta su LSN (XLogFlush) y escribirla (FlushBuffer)
 4. LWLock BufferMapping (exclusivo) de la partición nueva (y de la antigua): insertar la nueva etiqueta,
    eliminar la antigua (si otro proceso cargó la misma página entretanto, usar la suya)
 5. Marcar BM_IO_IN_PROGRESS; leer el bloque mediante smgr (pread); verificar la suma de verificación
 6. Marcar BM_VALID; despertar a quien esperase esa E/S; devolver el búfer fijado
```

Si dos procesos piden la misma página no cacheada a la vez, solo uno la lee: el otro espera en la variable de condición de E/S (`IO:BufferIO` / `BufferIO`, según la versión).

### 2.3. Barrido del reloj (*clock sweep*) en detalle

| Paso | Detalle |
| --- | --- |
| Lista de libres | Primero se intenta un búfer de la **lista de libres** (búferes nunca usados o invalidados por `DROP`/`TRUNCATE`); tras el arranque, se agota pronto |
| Puntero compartido | `nextVictimBuffer` avanza atómicamente por todos los búferes en círculo |
| En cada búfer | Si `refcount > 0` (fijado): saltar; si `usage_count > 0`: decrementarlo y saltar; si ambos 0: **víctima** |
| Coste | En el peor caso, varias vueltas completas para bajar los contadores; en cachés grandes con todo "caliente", el barrido puede ser largo |
| Estrategias de anillo | Antes de recurrir al reloj, las estrategias reutilizan los búferes de su anillo ([S27D2](S27D2_SHARED_BUFFERS.md), sección 2.6) |
| Contadores para el *bgwriter* | El número de búferes asignados y el avance del reloj alimentan la estimación del *background writer* |

### 2.4. Escritura anticipada (WAL antes que datos)

| Regla | Mecanismo |
| --- | --- |
| Cada página guarda en su cabecera el **LSN** del último registro de WAL que la modificó (`pd_lsn`) ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 2.2) | Al modificar, el método de acceso escribe el registro de WAL y actualiza `pd_lsn` |
| Antes de escribir una página sucia al archivo | El gestor de búferes llama a **`XLogFlush(pd_lsn)`**: si el WAL hasta ese punto no está en disco, lo fuerza |
| Consecuencia | Un proceso que desaloja una página sucia puede tener que **esperar la escritura del WAL** (`LWLock:WALWrite`, `IO:WALSync`) además de la de la página |

### 2.5. Las tres vías de escritura

| Vía | Cuándo escribe | Objetivo | Ajuste |
| --- | --- | --- | --- |
| ***Checkpointer*** | En cada *checkpoint*: **todas** las páginas sucias existentes al inicio, **ordenadas** por archivo y bloque, repartidas en el tiempo | Limitar la recuperación y permitir reciclar el WAL | `checkpoint_timeout`, `max_wal_size`, `checkpoint_completion_target` (Semana 29) |
| ***Background writer*** | Continuamente: escribe búferes sucios **por delante del reloj** para que haya víctimas limpias | Que los procesos cliente no tengan que escribir | `bgwriter_delay` (200 ms), `bgwriter_lru_maxpages` (100), `bgwriter_lru_multiplier` (2.0) |
| **Procesos cliente** (y autovacuum) | Cuando la víctima elegida está sucia | Último recurso | Indicador de que las otras vías no bastan |

| Métrica | Fuente |
| --- | --- |
| Escrituras por vía | `pg_stat_io` (`backend_type` = `checkpointer`, `background writer`, `client backend`, `autovacuum worker`; contexto `normal`) |
| *Background writer* limitado por `lru_maxpages` | `pg_stat_bgwriter.maxwritten_clean` creciente |
| Búferes asignados | `pg_stat_bgwriter.buffers_alloc` |

### 2.6. Control de la *writeback* del sistema operativo

Las escrituras de PostgreSQL van a la caché del SO; el núcleo decide cuándo enviarlas al disco. Si acumula muchas páginas sucias, el `fsync` del *checkpoint* puede provocar **picos de E/S** que bloquean otras operaciones.

| Parámetro | Efecto (Linux) |
| --- | --- |
| `checkpoint_flush_after` (256 KB) | Pide al SO que envíe al disco las escrituras del *checkpointer* tras ese volumen (`sync_file_range`) |
| `bgwriter_flush_after` (512 KB) | Igual para el *background writer* |
| `backend_flush_after` (0, desactivado) | Igual para los procesos cliente |
| `wal_writer_flush_after` | Para el WAL |
| Parámetros del núcleo | `vm.dirty_background_bytes`, `vm.dirty_bytes` ([S9D5](S9D5_MEMORIA_CPU.md)) |

---

## 3. Arquitectura y componentes

### 3.1. Lecturas que escriben

| Fenómeno | Mecanismo | Consecuencia |
| --- | --- | --- |
| **Bits de pista** (*hint bits*) | La primera lectura de una tupla tras confirmarse su transacción consulta el CLOG y marca en la tupla "confirmada" o "abortada" para no volver a consultarlo; la página queda **sucia** | Un `SELECT` tras una carga masiva genera escrituras (y, con sumas de verificación o `wal_log_hints`, puede generar WAL de imagen completa) |
| **Poda de página** (*page pruning*) | Al leer una página con suficientes tuplas muertas y poco espacio libre, se eliminan las cadenas HOT muertas ([S17D3](S17D3_PAGINAS_TUPLAS.md), sección 4.3) | Escrituras y WAL durante consultas |
| Marcado de entradas de índice muertas | Los recorridos de índice marcan como muertas las entradas que apuntan a tuplas invisibles para todos | Páginas de índice sucias |

Por eso, tras una carga masiva, conviene un `VACUUM` (que pone los bits de pista y el mapa de visibilidad) antes de que las consultas lo hagan de forma dispersa ([S24D3](S24D3_VACUUM_AVANZADO.md)).

### 3.2. Imágenes de página completa y páginas rotas

| Concepto | Detalle |
| --- | --- |
| **Página rota** (*torn page*) | Una página de 8 KB escrita solo en parte (el SO y el disco escriben en unidades de 4 KB o 512 bytes) por una caída a mitad de escritura |
| **Imágenes de página completa** (*full page writes*, FPW) | La primera modificación de cada página tras un *checkpoint* escribe en el WAL la página **entera**; en la recuperación, se restaura la imagen y se aplican los cambios posteriores |
| `full_page_writes` | `on` por defecto; desactivarlo solo es seguro con almacenamiento que garantice escrituras atómicas de 8 KB |
| Coste | Volumen de WAL elevado justo después de cada *checkpoint* (*checkpoints* más espaciados → menos FPW) |
| `wal_compression` | Comprime las imágenes (`pglz`, `lz4`, `zstd`) |

### 3.3. Sumas de verificación de datos

| Aspecto | Detalle |
| --- | --- |
| Activación | En `initdb` (`--data-checksums`; por defecto desde la 18) o con `pg_checksums` con el servidor detenido ([S14D3](S14D3_INITDB.md)) |
| Cálculo | Al escribir la página al SO (en el gestor de búferes); verificación al leerla |
| Fallo | `page verification failed, calculated checksum X but expected Y` ([S24D5](S24D5_LOGS.md)); `ignore_checksum_failure` solo para rescates |
| Relación con los bits de pista | Con sumas de verificación, poner un bit de pista exige WAL de imagen completa (la página cambia y su suma también); `wal_log_hints` hace lo mismo sin sumas (necesario para `pg_rewind`) |

### 3.4. Lecturas en flujo (17) y E/S asíncrona (18)

| Mecanismo | Versión | Funcionamiento |
| --- | --- | --- |
| ***Read streams*** | 17 | Interfaz con la que los recorridos secuenciales, `ANALYZE` y otras operaciones piden bloques por adelantado; el gestor de búferes **combina** lecturas contiguas en una sola llamada de hasta `io_combine_limit` (128 KB por defecto) |
| **E/S asíncrona** (AIO) | 18 | Las lecturas se emiten sin bloquear al proceso: `io_method = worker` (procesos `io worker`, por defecto), `io_uring` (Linux) o `sync` (comportamiento anterior); `io_workers`, `effective_io_concurrency` y `maintenance_io_concurrency` controlan la profundidad |
| Efecto | Mejor aprovechamiento de almacenamiento con mucho paralelismo interno (NVMe, almacenamiento en red) en recorridos y `VACUUM` |
| Observación | `pg_aios` (18) muestra las operaciones asíncronas en curso; `pg_stat_io` refleja las lecturas |

---

## 4. Funcionamiento interno

### 4.1. Una modificación de una tupla, paso a paso

1. `ReadBuffer` del bloque del *heap* (con *pin*).
2. Bloqueo de contenido **exclusivo**.
3. Sección crítica: modificar la tupla (y la nueva versión), escribir el **registro de WAL** (`XLogInsert`) con, si es la primera modificación tras el *checkpoint*, la **imagen completa**; poner el `pd_lsn` de la página; marcar el búfer **sucio**.
4. Liberar el bloqueo de contenido; más tarde, liberar el *pin*.
5. Al confirmar la transacción, `XLogFlush` del registro de confirmación (la página **no** se escribe en la confirmación).
6. Más tarde, el *bgwriter*, el *checkpointer* o un proceso que necesite el búfer escribe la página, tras asegurar el WAL hasta su `pd_lsn`.

### 4.2. Eventos de espera del gestor de búferes

| Evento | Significado | Causas típicas |
| --- | --- | --- |
| `IO:DataFileRead` | Lectura de un bloque | Datos fuera de la caché; recorridos grandes; almacenamiento lento |
| `IO:DataFileWrite`, `IO:DataFileFlush` | Escritura de un bloque (por un proceso cliente) | Víctimas sucias; *bgwriter* insuficiente |
| `LWLock:BufferMapping` | Contención en la tabla de correspondencia | Mucha carga y desalojo de páginas simultáneos |
| `LWLock:BufferContent` | Contención en el contenido de una página | **Páginas calientes**: muchas sesiones modificando la misma página (inserciones en el extremo derecho de un índice secuencial, una fila de contador actualizada constantemente) |
| `BufferPin` | Esperando que otros liberen sus *pins* | `VACUUM` o la réplica necesitan un bloqueo de limpieza |
| `IO:BufferIO` / variable de condición de E/S | Otra sesión está leyendo o escribiendo ese búfer | Lecturas concurrentes de la misma página |
| `LWLock:WALWrite`, `IO:WALSync` | Asegurar el WAL antes de escribir una página o al confirmar | WAL lento, confirmaciones muy frecuentes |

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico del gestor de búferes

| Síntoma | Comprobación | Actuación |
| --- | --- | --- |
| Procesos cliente escribiendo muchos búferes | `pg_stat_io` (`client backend`, `normal`, `writes`) | `bgwriter_lru_maxpages`/`lru_multiplier` mayores, `bgwriter_delay` menor; revisar `shared_buffers` |
| `maxwritten_clean` creciente | `pg_stat_bgwriter` | Aumentar `bgwriter_lru_maxpages` |
| Picos de latencia en los *checkpoints* | `log_checkpoints` (`sync` alto), `iostat` | `checkpoint_completion_target`, `*_flush_after`, parámetros del núcleo |
| `LWLock:BufferContent` sobre una relación | Identificar la página caliente (`pg_locks` no lo muestra; análisis del patrón de la aplicación) | Rediseñar el punto caliente (claves no secuenciales en índices muy concurrentes, contadores repartidos) |
| `LWLock:BufferMapping` | Carga con mucho desalojo | Más `shared_buffers` si el conjunto de trabajo cabe en la RAM |
| Escrituras durante consultas de lectura | WAL o páginas sucias tras cargas | `VACUUM` tras las cargas |
| `BufferPin` en `VACUUM` o réplicas | Cursores o sesiones que mantienen *pins* | Cerrar cursores, tiempos máximos |

### 5.2. Gestor de búferes de PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 31) |
| --- | --- | --- |
| Protección de uso | *Pins* | *Pins* de búfer (*buffer pins*) |
| Contenido | Bloqueos de contenido (*LWLock*) | *Buffer locks*; *latches* de las cadenas de *hash* (`cache buffers chains`) |
| Reemplazo | Reloj | LRU con conteo de toques |
| Escritores | *Checkpointer*, *bgwriter*, procesos cliente | DBWn (y los procesos solo excepcionalmente) |
| Versiones de lectura | En el *heap* (sin copias de búfer) | Bloques **CR** (copias del búfer reconstruidas con *undo*) |
| Escrituras por lecturas | Bits de pista, poda | Limpieza diferida de bloques (*delayed block cleanout*) |
| Páginas rotas | Imágenes completas en el WAL | Comprobaciones de bloque; recuperación de bloques con RMAN |

---

## 6. Ejemplos ilustrativos

### 6.1. ¿Quién escribe los búferes?

```sql
SELECT backend_type, context, writes, write_time, evictions, reuses, fsyncs
FROM   pg_stat_io
WHERE  object = 'relation' AND writes > 0
ORDER  BY writes DESC;
```

```text
   backend_type    | context  |  writes  | write_time | evictions | reuses
-------------------+----------+----------+------------+-----------+--------
 checkpointer      | normal   | 41203311 |   812331.2 |           |
 client backend    | normal   |  9022110 |   402221.8 |  31220444 |
 background writer | normal   |  3102200 |    61022.1 |           |
 autovacuum worker | vacuum   |  2201033 |    90331.4 |         0 | 8122012
 client backend    | bulkwrite|  1022004 |    22110.0 |         0 | 2210331
```

Lectura: los procesos cliente escriben tres veces más que el *background writer* en contexto normal: el *bgwriter* no va por delante del reloj; revisar su configuración y el tamaño de `shared_buffers`.

### 6.2. Configuración del *background writer* más agresiva (orientativa)

```ini
bgwriter_delay = 50ms
bgwriter_lru_maxpages = 1000
bgwriter_lru_multiplier = 4.0
```

Se ajusta midiendo de nuevo `pg_stat_io`: el objetivo es reducir las escrituras de los procesos cliente sin generar escrituras innecesarias de páginas que se volverán a modificar.

### 6.3. Lecturas que escriben: `EXPLAIN` tras una carga

```sql
EXPLAIN (ANALYZE, BUFFERS, WAL) SELECT count(*) FROM app.carga_dia;
```

```text
 Aggregate (actual time=1832.110..1832.111 rows=1 loops=1)
   Buffers: shared hit=1203 read=410221 dirtied=410221 written=81022
   WAL: records=410221 fpi=410221 bytes=3361022110
   ->  Seq Scan on carga_dia ...
```

Primera lectura tras la carga: pone los bits de pista (`dirtied`), con sumas de verificación genera imágenes completas (`fpi`) y obliga a escribir búferes (`written`). Un `VACUUM` tras la carga habría hecho ese trabajo de una vez y además marcado el mapa de visibilidad.

### 6.4. Página caliente en un índice

```sql
SELECT wait_event_type, wait_event, count(*)
FROM   pg_stat_activity WHERE state = 'active' GROUP BY 1, 2 ORDER BY 3 DESC;
--  LWLock | BufferContent | 87
```

Con inserciones muy concurrentes en una tabla con clave `bigint` secuencial, todas las sesiones modifican la **última hoja** del índice de la clave primaria. Mitigaciones: particionado *hash*, claves con prefijo distribuido, agrupar inserciones, revisar índices sobre columnas monótonas (fechas).

### 6.5. Lecturas combinadas en la 17

```sql
SHOW io_combine_limit;           -- 128kB
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM app.historico;
-- Con read streams, las lecturas de un recorrido secuencial frío se emiten en bloques de hasta 128 KB
```

### 6.6. E/S asíncrona en la 18

```sql
SHOW io_method;                  -- worker (por defecto)
SHOW io_workers;                 -- 3 (por defecto)
SELECT pid, backend_type FROM pg_stat_activity WHERE backend_type = 'io worker';
SELECT * FROM pg_aios;           -- operaciones de E/S asíncrona en curso
```

---

## 7. Enfoque profesional DBA

- **Conocer el algoritmo de lectura** (búsqueda, *pin*, víctima, escritura, lectura) para interpretar las esperas de E/S y de *LWLock*.
- **Distinguir *pins*, bloqueos de contenido y bloqueos de limpieza**, y su efecto en `VACUUM` y en las réplicas.
- **Equilibrar las tres vías de escritura**, procurando que los procesos cliente no escriban, y controlar la *writeback* del SO.
- **Recordar la escritura anticipada**: desalojar una página sucia puede esperar al WAL.
- **Anticipar las lecturas que escriben** tras las cargas (bits de pista, imágenes completas) con `VACUUM`.
- **Identificar páginas calientes** por `LWLock:BufferContent` y resolverlas en el diseño.
- **Aprovechar las lecturas en flujo y la E/S asíncrona** de las versiones recientes, midiendo su efecto.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `bgwriter` por defecto con cargas de escritura intensas | Procesos cliente escribiendo | Ajustar y medir |
| *Checkpoints* frecuentes | Más imágenes completas y WAL | `max_wal_size` adecuado (Semana 29) |
| `full_page_writes = off` sin garantías del almacenamiento | Corrupción tras una caída | Mantenerlo activado |
| Sumas de verificación activadas sin prever el WAL extra | Más WAL tras cargas | `VACUUM` tras cargas, `wal_compression` |
| Cursores abiertos mucho tiempo | *Pins* que bloquean la limpieza | Cerrarlos; tiempos máximos |
| Índices sobre claves secuenciales con mucha concurrencia | Contención de página caliente | Diseño |
| `io_method = io_uring` sin soporte del núcleo o con restricciones de seguridad | Fallo al arrancar o comportamiento inesperado | `worker` por defecto; probar |
| `vm.dirty_*` por defecto con mucha RAM | Picos de *writeback* | Ajustar el núcleo |

---

## 9. Resumen conceptual

- El gestor de búferes protege las páginas con ***pins*** (no desalojar), **bloqueos de contenido** (leer o modificar) y **bloqueos de limpieza** (reorganizar la página, que esperan a que no haya otros *pins*).
- **`ReadBuffer`** busca la página en la tabla particionada; si falla, obtiene una víctima con el **barrido del reloj**, la escribe si está sucia (tras asegurar su WAL) y lee el bloque.
- La **escritura anticipada** obliga a que el WAL hasta el `pd_lsn` de una página esté en disco antes de escribirla.
- Escriben páginas el ***checkpointer***, el ***background writer*** y, como último recurso, los **procesos cliente**; los parámetros `*_flush_after` y del núcleo controlan la *writeback* del SO.
- Las lecturas pueden **escribir** (bits de pista, poda); las **imágenes de página completa** protegen frente a páginas rotas; las **sumas de verificación** detectan corrupción.
- La 17 combina lecturas con ***read streams*** y la 18 añade la **E/S asíncrona**; las esperas `IO:DataFileRead`, `LWLock:BufferMapping`, `LWLock:BufferContent` y `BufferPin` señalan cada punto de contención.

---

## Referencias y documentación oficial

- [PostgreSQL — código fuente: `src/backend/storage/buffer/README` y `bufmgr.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/storage/buffer)
- [PostgreSQL 17 — Resource Consumption: Background Writer y Asynchronous Behavior](https://www.postgresql.org/docs/17/runtime-config-resource.html)
- [PostgreSQL 17 — Write Ahead Log: Settings (`full_page_writes`, `wal_compression`, `wal_log_hints`)](https://www.postgresql.org/docs/17/runtime-config-wal.html)
- [PostgreSQL 17 — Data Checksums](https://www.postgresql.org/docs/17/checksums.html)
- [PostgreSQL 17 — `pg_stat_io` y `pg_stat_bgwriter`](https://www.postgresql.org/docs/17/monitoring-stats.html)
- [PostgreSQL 18 — Release Notes (E/S asíncrona, `pg_aios`)](https://www.postgresql.org/docs/18/release-18.html)

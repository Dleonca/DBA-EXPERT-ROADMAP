# `shared_buffers` por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el parámetro `shared_buffers` (función, valor de partida, doble caché con el SO), el algoritmo de reloj y los anillos de búferes en su versión resumida, las páginas enormes y las consultas básicas de `pg_buffercache` se estudiaron en [S15D2](S15D2_MEMORIA.md) (secciones 2.2, 2.3, 3.3 y ejemplo 6.3). Este documento estudia el *buffer pool* **como estructura interna**: su **disposición en memoria** (descriptores, bloques, tabla de correspondencia particionada, estado atómico de cada búfer); la **etiqueta** que identifica una página; los **búferes locales** de las tablas temporales; las **estrategias de acceso** y sus anillos con sus tamaños; el **dimensionamiento** basado en medidas (conjunto de trabajo, proporción de lecturas servidas por la caché del SO, efecto en los *checkpoints*); las operaciones que **recorren todo el *pool***; el **precalentamiento** (`pg_prewarm`, `autoprewarm`); el desalojo manual para pruebas; y el análisis avanzado con `pg_buffercache`. Los algoritmos de lectura, *pins*, bloqueos, reemplazo y escritura se estudian en [S27D3](S27D3_BUFFER_MANAGER.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

`shared_buffers` es la estructura de memoria más importante de PostgreSQL: **todas** las lecturas y escrituras de páginas de tablas e índices pasan por ella. Su tamaño se configura con una regla de partida (el 25 % de la memoria) que funciona razonablemente en muchos casos, pero que no explica **por qué** a veces aumentarla no mejora nada, a veces empeora los *checkpoints*, o por qué una base con un 99 % de aciertos de caché sigue limitada por la E/S.

Para razonar sobre esas situaciones hay que conocer cómo está organizado el *buffer pool*: qué ocupa cada búfer además de sus 8 KB, cómo se localiza una página, qué significa el estado de un búfer, qué operaciones recorren todo el *pool* y cómo se relaciona con la caché del sistema operativo.

---

## 2. Fundamentos y conceptos

### 2.1. Disposición en memoria compartida

| Estructura | Tamaño por búfer | Contenido |
| --- | --- | --- |
| **Bloques** (*Buffer Blocks*) | 8 KB (`BLCKSZ`) | La copia en memoria de la página |
| **Descriptores** (*Buffer Descriptors*) | 64 bytes (alineados a la línea de caché) | Etiqueta de la página, **estado** (atómico), identificador del búfer, información de espera, siguiente libre, *LWLock* de contenido |
| Variables de condición de E/S | Pequeño | Espera de procesos mientras otra lee o escribe el búfer |
| **Tabla de correspondencia** (*buffer mapping table*) | Entrada de tabla *hash* | `BufferTag` → número de búfer |
| Estado de la estrategia | Global | Puntero del reloj (`nextVictimBuffer`), lista de libres, contadores para el *bgwriter* |
| Datos del *checkpointer* | Proporcional | Cola de peticiones de sincronización |

Con `shared_buffers = 16GB` hay 2 097 152 búferes: unos 128 MB de descriptores y la tabla de correspondencia, además de los 16 GB de bloques ([S27D1](S27D1_ARQUITECTURA_INTERNA.md), ejemplo 6.1).

### 2.2. La etiqueta de un búfer (`BufferTag`)

| Campo | Significado |
| --- | --- |
| Tablespace, base de datos, `relfilenumber` | Identifican el **archivo** de la relación (no su OID: tras una reescritura cambia el `relfilenode`) ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md), sección 2.2) |
| *Fork* | Principal (`main`), mapa de espacio libre (`fsm`), mapa de visibilidad (`vm`), inicialización (`init`) |
| Número de bloque | Posición dentro del *fork* |

Esta etiqueta es lo que muestra `pg_buffercache` (`reltablespace`, `reldatabase`, `relfilenode`, `relforknumber`, `relblocknumber`).

### 2.3. Tabla de correspondencia particionada

| Aspecto | Detalle |
| --- | --- |
| Estructura | Tabla *hash* compartida `BufferTag → buffer_id` |
| **Particiones** | 128 (`NUM_BUFFER_PARTITIONS`), cada una protegida por un *LWLock* (`BufferMapping`) |
| Búsqueda | *LWLock* de la partición en modo compartido |
| Inserción y borrado (cargar o desalojar una página) | *LWLock* de la partición en modo exclusivo |
| Contención | Muchas sesiones cargando páginas nuevas a la vez (cachés que no caben, recorridos masivos concurrentes) → esperas `LWLock:BufferMapping` |

### 2.4. Estado de un búfer

Desde la 9.6, el estado se guarda en una única variable **atómica** de 32 bits:

| Parte | Significado |
| --- | --- |
| **Contador de referencias** (*refcount*) | Número de procesos que tienen el búfer **fijado** (*pinned*): no puede desalojarse mientras sea > 0 |
| **Contador de uso** (*usage_count*) | 0 a **5** (`BM_MAX_USAGE_COUNT`): aumenta al acceder; lo decrementa el barrido del reloj |
| `BM_VALID` | El contenido es válido |
| **`BM_DIRTY`** | Modificado desde la última escritura |
| `BM_IO_IN_PROGRESS` | Una lectura o escritura en curso |
| `BM_IO_ERROR` | La última E/S falló |
| `BM_TAG_VALID` | La etiqueta está asignada |
| `BM_JUST_DIRTIED`, `BM_CHECKPOINT_NEEDED`, `BM_PERMANENT` | Coordinación con escrituras y *checkpoints*; distingue tablas sin registro |
| Bit de bloqueo de la cabecera | Sustituye al antiguo *spinlock* para cambios que afectan a varios campos |

### 2.5. Búferes locales

| Aspecto | Detalle |
| --- | --- |
| Uso | Páginas de **tablas temporales** (privadas de la sesión) |
| Ubicación | Memoria **privada** del proceso, no compartida |
| Tamaño | `temp_buffers` (8 MB por defecto), por sesión; se reserva según el uso |
| Consecuencias | Sin bloqueos compartidos ni WAL para los datos; no se ven en `pg_buffercache`; las tablas temporales grandes con `temp_buffers` pequeño generan mucha E/S (visible como `local read`/`local written` en `EXPLAIN (BUFFERS)` y en `pg_stat_io` con el objeto `temp relation`) |

### 2.6. Estrategias de acceso y anillos

| Estrategia | Usada por | Tamaño del anillo |
| --- | --- | --- |
| **Normal** | Accesos ordinarios | Todo el *pool* (barrido del reloj) |
| **`BULKREAD`** | Recorridos secuenciales de tablas mayores que una cuarta parte de `shared_buffers` | 256 KB (32 búferes) |
| **`BULKWRITE`** | `COPY FROM`, `CREATE TABLE AS`, `ALTER TABLE` que reescribe | 16 MB |
| **`VACUUM`** | `VACUUM` y autovacuum | `vacuum_buffer_usage_limit` (16+; por defecto 256 KB en la 16 y 2 MB desde la 17, según la documentación de cada versión) |

| Consecuencia | Detalle |
| --- | --- |
| Protección de la caché | Un recorrido de 500 GB no expulsa el conjunto de trabajo |
| Escrituras propias | En `BULKWRITE` y `VACUUM`, si el búfer del anillo que toca reutilizar está sucio, el proceso debe **escribirlo** (y antes asegurar su WAL): ralentiza la operación pero no contamina la caché; visible en `pg_stat_io` como `reuses`/`writes` en esos contextos |
| Recorridos sincronizados | Varios recorridos secuenciales simultáneos de la misma tabla grande se sincronizan para compartir las lecturas (`synchronize_seqscans`) |

---

## 3. Arquitectura y componentes

### 3.1. `shared_buffers` y la caché del sistema operativo

```text
            Lectura de una página
                    │
          ┌─────────▼─────────┐  acierto ──► "shared hit" (EXPLAIN BUFFERS, blks_hit)
          │  shared_buffers   │
          └─────────┬─────────┘  fallo ──► "shared read" (blks_read)
                    │ pread()
          ┌─────────▼─────────┐  acierto ──► lectura rápida (microsegundos), contada como "read"
          │ caché de páginas  │
          │      del SO       │
          └─────────┬─────────┘  fallo ──► E/S real del almacenamiento (milisegundos)
                    ▼
               almacenamiento
```

| Hecho | Consecuencia |
| --- | --- |
| PostgreSQL no distingue si un `read` lo sirvió la caché del SO o el disco | `blks_read` no equivale a E/S física; con `track_io_timing`, el **tiempo** de lectura revela cuál fue (microsegundos frente a milisegundos) |
| Una página leída suele quedar en **ambas** cachés | La memoria efectiva para datos es menor que la suma |
| La caché del SO es más flexible (se adapta a todos los procesos y archivos) | Por eso no conviene dar casi toda la memoria a `shared_buffers` |
| Las escrituras pasan por la caché del SO y se sincronizan en los *checkpoints* | La escritura real a disco la decide el SO salvo en `fsync` y `*_flush_after` |

### 3.2. Dimensionamiento basado en medidas

| Medida | Cómo obtenerla | Interpretación |
| --- | --- | --- |
| **Conjunto de trabajo** | `pg_buffercache` repetido en el tiempo: qué relaciones ocupan la caché y con qué contador de uso | Si cabe holgadamente, aumentar `shared_buffers` no aporta |
| Distribución del contador de uso | `pg_buffercache_usage_counts()` (16+) | Muchos búferes con contador alto y ninguno libre: la caché está "caliente"; muchos con 0–1: rotación alta |
| Latencia de las lecturas | `pg_stat_io` (`read_time / reads`), `blk_read_time` en `pg_stat_statements` | Microsegundos: las sirve la caché del SO; milisegundos: disco |
| Desalojos | `pg_stat_io.evictions` en contexto `normal` | Alto y creciente: el conjunto de trabajo no cabe |
| Escrituras de los procesos cliente | `pg_stat_io.writes` de `client backend` en contexto `normal` | Las sesiones escriben ellas mismas búferes sucios para obtener sitio: *bgwriter* o tamaño insuficientes ([S27D3](S27D3_BUFFER_MANAGER.md)) |
| Coste de los *checkpoints* | `pg_stat_checkpointer` (búferes escritos, duración) | Un *pool* mayor puede acumular más páginas sucias por *checkpoint* |
| Memoria disponible para el SO | `free`, `vmstat` | Debe quedar caché del SO y margen para `work_mem` × sesiones |

Procedimiento: partir del 25 %, medir con carga real y ajustar en pasos (por ejemplo, ±25 %), observando desalojos, latencia de lectura, *checkpoints* y memoria libre.

### 3.3. Operaciones que recorren todo el *pool*

| Operación | Motivo | Mejora |
| --- | --- | --- |
| `DROP TABLE`, `TRUNCATE`, `DROP DATABASE` | Invalidar los búferes de la relación eliminada | Desde la 13–14, para relaciones pequeñas se buscan los bloques concretos en la tabla de correspondencia en lugar de recorrer todo el *pool*; en relaciones grandes sigue siendo un recorrido |
| *Checkpoint* | Recorrer los descriptores para encontrar páginas sucias (y ordenarlas) | Escritura repartida (`checkpoint_completion_target`) |
| Réplicas: reproducción de `DROP`/`TRUNCATE` | Mismo recorrido en el proceso de recuperación | Puede retrasar la aplicación del WAL |
| `pg_buffercache` completo | Lee todos los descriptores | `pg_buffercache_summary()` es más barata |

Con `shared_buffers` de decenas o cientos de GB y aplicaciones que crean y eliminan tablas con frecuencia, estos recorridos pueden ser apreciables.

### 3.4. Precalentamiento

| Herramienta | Funcionamiento |
| --- | --- |
| **`pg_prewarm(relación, modo)`** | Carga una relación en `shared_buffers` (`buffer`), en la caché del SO (`read`, `prefetch`) |
| **`autoprewarm`** (`shared_preload_libraries = 'pg_prewarm'`) | Un trabajador en segundo plano guarda periódicamente la lista de bloques en caché (`autoprewarm.blocks`) y, tras un reinicio, la vuelve a cargar |
| Uso | Reducir el periodo de "caché fría" tras reinicios, conmutaciones o parches |

### 3.5. Desalojo para pruebas

`pg_buffercache_evict(buffer)` (17+) desaloja un búfer concreto (si no está fijado ni sucio): útil en **pruebas** para medir el comportamiento con la caché fría sin reiniciar. La 18 añade funciones para desalojar todos los búferes de una relación o de todo el *pool* (confirmar en la versión). No se usa en producción.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de vida de un búfer

```text
libre (sin etiqueta) ──asignado a una página──► válido, refcount>0 (fijado), usage_count=1
      ▲                                              │ accesos: usage_count↑ (máx. 5)
      │                                              │ modificación: BM_DIRTY
      │                                              ▼
      │                                   no fijado (refcount=0)
      │                                              │ barrido del reloj: usage_count↓
      │                                              ▼
      └──── desalojo (si sucio: escribir antes, con su WAL) ◄── usage_count=0 y refcount=0
```

### 4.2. Por qué aumentar `shared_buffers` no siempre mejora

| Situación | Explicación |
| --- | --- |
| El conjunto de trabajo ya cabe | No hay desalojos que evitar |
| La caché del SO ya servía las lecturas | Se pasa de lecturas de microsegundos (SO) a aciertos de nanosegundos (`shared_buffers`): mejora pequeña |
| Menos memoria para el SO y para `work_mem` | Más lecturas reales al disco y más archivos temporales |
| *Checkpoints* más pesados | Más páginas sucias acumuladas por ciclo |
| Recorridos de todo el *pool* | `DROP`/`TRUNCATE` de relaciones grandes más lentos |
| Tablas de páginas del SO | Sin páginas enormes, gran consumo por proceso ([S15D2](S15D2_MEMORIA.md), sección 3.3) |

Por el contrario, cuando el conjunto de trabajo **no cabe** en `shared_buffers` pero sí en la RAM total, aumentarlo reduce desalojos, escrituras de los procesos cliente y contención en `BufferMapping`.

---

## 5. Conceptos técnicos importantes

### 5.1. Indicadores del *buffer pool*

| Indicador | Fuente |
| --- | --- |
| Ocupación, sucios, fijados, contador medio | `pg_buffercache_summary()` |
| Distribución del contador de uso | `pg_buffercache_usage_counts()` |
| Relaciones en caché | `pg_buffercache` + `pg_class` |
| Aciertos y lecturas por consulta | `EXPLAIN (ANALYZE, BUFFERS)`, `pg_stat_statements.shared_blks_*` |
| Desalojos, reutilizaciones, escrituras por tipo de proceso | `pg_stat_io` |
| Esperas | `LWLock:BufferMapping`, `LWLock:BufferContent`, `BufferPin`, `IO:DataFileRead` |

### 5.2. `shared_buffers` frente a la *buffer cache* de Oracle

| Aspecto | PostgreSQL | Oracle (Semana 31) |
| --- | --- | --- |
| Caché del SO | Usada (doble caché) | Normalmente evitada (E/S directa) |
| Tamaño habitual | ~25 % de la RAM | La mayor parte de la SGA |
| Pools múltiples | Uno (más búferes locales para temporales) | *Default*, *Keep*, *Recycle*, tamaños de bloque no estándar |
| Reemplazo | Reloj con contador de uso | LRU con conteo de toques y listas |
| Protección frente a recorridos masivos | Anillos | Lecturas directas a la PGA, colocación en el extremo frío de la LRU |
| Precalentamiento | `pg_prewarm`/`autoprewarm` | No suele necesitarse (o *Keep pool*) |
| Redimensionamiento | Reinicio | Dinámico (ASMM) |

---

## 6. Ejemplos ilustrativos

### 6.1. Estado general y distribución del contador de uso (16+)

```sql
CREATE EXTENSION IF NOT EXISTS pg_buffercache;
SELECT * FROM pg_buffercache_summary();
SELECT * FROM pg_buffercache_usage_counts();
```

```text
 buffers_used | buffers_unused | buffers_dirty | buffers_pinned | usagecount_avg
--------------+----------------+---------------+----------------+----------------
      2097152 |              0 |         41022 |             37 |           3.12

 usage_count | buffers | dirty | pinned
-------------+---------+-------+--------
           0 |  210331 |  1203 |      0
           1 |  301442 |  8012 |      2
           2 |  188003 |  6109 |      1
           3 |  140221 |  4410 |      0
           4 |  122001 |  3998 |      4
           5 | 1135154 | 17290 |     30
```

Lectura: caché llena, más de la mitad de los búferes con contador máximo (conjunto de trabajo estable) y un 10 % con contador 0 (candidatos a desalojo).

### 6.2. Relaciones en caché y su "calor"

```sql
SELECT c.oid::regclass AS relacion, b.relforknumber AS fork, count(*) AS buferes,
       round(avg(b.usagecount), 2) AS uso_medio,
       sum(CASE WHEN b.isdirty THEN 1 ELSE 0 END) AS sucios
FROM   pg_buffercache b
JOIN   pg_class c ON b.relfilenode = pg_relation_filenode(c.oid)
WHERE  b.reldatabase = (SELECT oid FROM pg_database WHERE datname = current_database())
GROUP  BY c.oid, b.relforknumber
ORDER  BY buferes DESC LIMIT 15;
```

### 6.3. ¿Las lecturas las sirve el SO o el disco?

```sql
SELECT backend_type, context, reads,
       round(read_time::numeric / NULLIF(reads, 0), 3) AS ms_por_lectura,
       evictions, writes
FROM   pg_stat_io
WHERE  object = 'relation' AND reads > 0
ORDER  BY reads DESC;
```

Con `track_io_timing = on`: lecturas medias de 0,01–0,05 ms indican aciertos en la caché del SO; de 0,5–10 ms, E/S real.

### 6.4. Precalentar tras un reinicio

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,pg_prewarm'
pg_prewarm.autoprewarm = on
pg_prewarm.autoprewarm_interval = 300s
```

```sql
-- Carga manual de una tabla y su índice principal
SELECT pg_prewarm('app.pedidos'), pg_prewarm('app.pedidos_pkey');
```

### 6.5. Búferes locales de tablas temporales

```sql
SET temp_buffers = '256MB';          -- antes de usar tablas temporales en la sesión
CREATE TEMP TABLE tmp_calculo AS SELECT ... ;
EXPLAIN (ANALYZE, BUFFERS) SELECT ... FROM tmp_calculo ...;
--   Buffers: local hit=31022 read=0      ← todo en búferes locales
```

### 6.6. Medir con caché fría en pruebas (17+)

```sql
-- Desalojar los búferes de una tabla (no sucios ni fijados) en un entorno de pruebas
SELECT count(*) FILTER (WHERE pg_buffercache_evict(b.bufferid))
FROM   pg_buffercache b
WHERE  b.relfilenode = pg_relation_filenode('app.pedidos');
```

---

## 7. Enfoque profesional DBA

- **Conocer la estructura** del *buffer pool* (bloques, descriptores, tabla particionada, estado atómico) para interpretar esperas y comportamientos.
- **Dimensionar `shared_buffers` con medidas**: conjunto de trabajo, contador de uso, desalojos, latencia de lectura, coste de *checkpoints*, memoria disponible para el SO.
- **Tener en cuenta la caché del SO** al interpretar `blks_read` y aciertos.
- **Entender las estrategias de anillo** y su efecto en `VACUUM`, `COPY` y recorridos grandes.
- **Usar `pg_prewarm`/`autoprewarm`** para reducir el impacto de reinicios y conmutaciones.
- **Dimensionar `temp_buffers`** en aplicaciones que usan mucho las tablas temporales.
- **Usar las herramientas de desalojo** solo en pruebas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `shared_buffers` enorme sin páginas enormes | Tablas de páginas de GB, rendimiento de CPU | `huge_pages` |
| Aumentar `shared_buffers` sin medir | Peor rendimiento por menos caché del SO | Medidas antes y después |
| Interpretar `blks_read` como lecturas de disco | Diagnóstico de E/S erróneo | `track_io_timing` |
| Consultar `pg_buffercache` completo frecuentemente | Coste en *pools* grandes | `pg_buffercache_summary()` |
| Aplicaciones que crean y eliminan muchas tablas con *pools* grandes | Recorridos del *pool* | Revisar el diseño |
| `temp_buffers` por defecto con tablas temporales grandes | E/S local intensa | Ajustar por sesión |
| Caché fría tras un reinicio en horario punta | Degradación temporal | `autoprewarm` |
| Funciones de desalojo en producción | Degradación | Solo pruebas |

---

## 9. Resumen conceptual

- El *buffer pool* consta de **bloques** de 8 KB, **descriptores** de 64 bytes con la **etiqueta** y el **estado atómico** de cada búfer, y una **tabla de correspondencia** *hash* con **128 particiones** protegidas por *LWLocks* `BufferMapping`.
- El estado de un búfer incluye el **contador de referencias** (*pins*), el **contador de uso** (0–5) y las marcas de válido, **sucio** y E/S en curso.
- Las **tablas temporales** usan **búferes locales** privados (`temp_buffers`).
- Las **estrategias** `BULKREAD`, `BULKWRITE` y `VACUUM` usan **anillos** pequeños que protegen la caché a costa de que esas operaciones escriban sus propios búferes sucios.
- PostgreSQL usa la **caché del SO** además de `shared_buffers`: `blks_read` no equivale a E/S física, y el tamaño se decide **midiendo** el conjunto de trabajo, los desalojos, la latencia de lectura y el coste de los *checkpoints*.
- Algunas operaciones **recorren todo el *pool*** (`DROP`/`TRUNCATE` de relaciones grandes); **`pg_prewarm`/`autoprewarm`** reducen la caché fría tras reinicios.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Resource Consumption: Memory (`shared_buffers`, `temp_buffers`, `vacuum_buffer_usage_limit`)](https://www.postgresql.org/docs/17/runtime-config-resource.html)
- [PostgreSQL 17 — pg_buffercache](https://www.postgresql.org/docs/17/pgbuffercache.html)
- [PostgreSQL 17 — pg_prewarm](https://www.postgresql.org/docs/17/pgprewarm.html)
- [PostgreSQL 17 — `pg_stat_io`](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)
- [PostgreSQL — código fuente: `src/backend/storage/buffer/README`, `buf_init.c`, `freelist.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend/storage/buffer)

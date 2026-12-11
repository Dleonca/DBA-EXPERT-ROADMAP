# Memoria en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia cómo usa PostgreSQL la memoria y cómo se configura: la **memoria compartida** (`shared_buffers`, el algoritmo de reemplazo de búferes, el **doble almacenamiento en caché** con el sistema operativo, `wal_buffers`, estructuras de bloqueos y procesos), la **memoria privada** de cada proceso (`work_mem` y su multiplicación por operaciones, trabajadores y conexiones, `hash_mem_multiplier`, `maintenance_work_mem`, `autovacuum_work_mem`, `temp_buffers`, `logical_decoding_work_mem`, contextos de memoria), la **memoria compartida dinámica**, el parámetro de planificación **`effective_cache_size`**, las **páginas enormes**, la estimación del **consumo total** y los riesgos de quedarse sin memoria, y las herramientas de **diagnóstico** (`pg_buffercache`, `pg_shmem_allocations`, `pg_backend_memory_contexts`, archivos temporales). La memoria del sistema operativo se estudió en [S9D5](S9D5_MEMORIA_CPU.md); el *overcommit*, las páginas enormes y el OOM killer desde el punto de vista de la instalación en [S14D1](S14D1_INSTALACION_AVANZADA.md) (sección 4.5) y [S14D4](S14D4_PG_CTL_SYSTEMD.md) (sección 4.4); la arquitectura de procesos y memoria en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y [S3D4](S3D4_PROCESOS_MEMORIA.md). El sistema de configuración se estudió en [S15D1](S15D1_POSTGRESQL_CONF.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

La memoria es el recurso que más influye en el rendimiento de una base de datos: leer una página de la memoria cuesta microsegundos; leerla del disco, de cientos de microsegundos a milisegundos. Pero también es el recurso cuyo mal uso causa los incidentes más graves: si PostgreSQL y el sistema operativo piden más memoria de la que existe, el kernel empieza a usar *swap* (y todo se ralentiza) o el **OOM killer** termina un proceso de la base, lo que provoca el reinicio de **todas** las sesiones ([S14D4](S14D4_PG_CTL_SYSTEMD.md), sección 4.4).

PostgreSQL tiene un modelo de memoria con dos características que lo distinguen de otros motores:

- Usa una **caché propia moderada** (`shared_buffers`) y **confía en la caché de páginas del sistema operativo** para el resto: la memoria que no se asigna a PostgreSQL no se desperdicia, sino que sirve de caché de segundo nivel.
- La memoria de trabajo de las consultas (`work_mem`) se asigna **por operación**, no por sesión ni por servidor: una sola consulta compleja puede usar `work_mem` muchas veces, y cientos de conexiones pueden multiplicarla.

Configurar la memoria es, por tanto, un ejercicio de **reparto**: entre la caché de PostgreSQL y la del sistema operativo, entre memoria compartida y memoria por conexión, y entre las necesidades de las consultas y el riesgo de agotar el servidor.

---

## 2. Fundamentos y conceptos

### 2.1. Mapa de la memoria

```text
 Memoria física del servidor
 ├── Memoria compartida de PostgreSQL (reservada al arrancar)
 │     ├── shared_buffers            caché de páginas de datos e índices
 │     ├── wal_buffers               búfer del WAL
 │     ├── tablas de bloqueos, ProcArray, cachés SLRU (pg_xact, subtransacciones...)
 │     └── otras estructuras (estadísticas acumuladas, pg_stat_statements...)
 ├── Memoria compartida dinámica (/dev/shm)     consultas paralelas, entre otros usos
 ├── Memoria privada de cada proceso de servidor (una por conexión y por proceso de fondo)
 │     ├── work_mem × operaciones de ordenación/hash activas
 │     ├── maintenance_work_mem (VACUUM, CREATE INDEX...)
 │     ├── temp_buffers (tablas temporales)
 │     ├── cachés del catálogo y de planes, contextos de memoria
 │     └── pila del proceso
 ├── Caché de páginas del sistema operativo     archivos de datos, WAL (segundo nivel de caché)
 └── Resto del sistema operativo y otros procesos
```

### 2.2. `shared_buffers`

| Aspecto | Detalle |
| --- | --- |
| Función | Caché de **páginas** (8 kB) de tablas e índices compartida por todos los procesos; todas las lecturas y escrituras de datos pasan por ella |
| Valor por defecto | 128 MB |
| Contexto | `postmaster` (requiere reinicio) |
| Punto de partida habitual | **25 % de la memoria** del servidor dedicado (con un máximo práctico que depende de la carga; valores muy altos no siempre mejoran) |
| Escrituras | Las páginas modificadas (*sucias*) se escriben al disco por el *checkpointer*, el *background writer* o, si hace falta espacio, por el propio proceso de la sesión |

Por qué no el 80 %, como en otros motores: PostgreSQL lee y escribe a través del **sistema de archivos** (sin E/S directa, salvo en casos específicos), de modo que las páginas suelen estar **dos veces** en memoria: en `shared_buffers` y en la caché del sistema operativo (*doble almacenamiento en caché*). Con un `shared_buffers` muy grande, la caché del SO pierde espacio y la duplicación aumenta; además, un `shared_buffers` enorme hace más costosos los *checkpoints* (más páginas sucias que escribir) y ciertas operaciones que recorren todos los búferes (por ejemplo, `DROP TABLE` o `TRUNCATE` de relaciones, en algunas versiones). El 25 % es un compromiso de partida que se ajusta midiendo.

### 2.3. Reemplazo de búferes: el algoritmo de reloj

Cuando un proceso necesita una página que no está en `shared_buffers`, debe elegir un búfer que reutilizar. PostgreSQL usa un algoritmo de **barrido de reloj** (*clock sweep*):

1. Cada búfer tiene un **contador de uso** (0 a 5) que aumenta cada vez que se accede a la página.
2. Un puntero recorre los búferes en círculo; en cada búfer, si el contador es mayor que 0, lo **decrementa** y pasa al siguiente; si es 0 y el búfer no está en uso, lo **reutiliza** (escribiéndolo antes al disco si está sucio).
3. Así, las páginas usadas con frecuencia permanecen; las de un solo uso se expulsan pronto.

Para que una operación que recorre una tabla enorme una sola vez (un recorrido secuencial grande, `VACUUM`, `COPY`) no expulse toda la caché útil, PostgreSQL usa **anillos de búferes** (*buffer ring*): esas operaciones reutilizan un pequeño conjunto de búferes propio en lugar de toda la caché.

### 2.4. `effective_cache_size`

| Aspecto | Detalle |
| --- | --- |
| Función | **Estimación** para el optimizador de cuánta memoria hay disponible para cachear datos (`shared_buffers` + caché del SO que se espera disponible) |
| Efecto | **No reserva memoria**: solo influye en el coste estimado de los recorridos por índice (con más caché supuesta, los accesos repetidos a las mismas páginas se consideran más baratos) |
| Valor habitual | 50–75 % de la memoria del servidor dedicado |
| Contexto | `user` |

Un valor demasiado bajo hace que el optimizador infravalore los índices; uno exagerado, que los sobrevalore. No tiene riesgo de agotar la memoria.

### 2.5. `work_mem`

| Aspecto | Detalle |
| --- | --- |
| Función | Memoria máxima de **cada operación** de ordenación (`Sort`) o tabla *hash* (*hash joins*, `HashAggregate`, recorridos de *bitmap*, `Memoize`...) **antes de usar archivos temporales** |
| Valor por defecto | 4 MB |
| Contexto | `user` (se puede ajustar por rol, base, sesión o transacción) |
| Multiplicadores | Una consulta puede tener **varias** operaciones de este tipo a la vez; cada **trabajador paralelo** tiene las suyas; cada **conexión** activa ejecuta sus propias consultas |
| `hash_mem_multiplier` | Las operaciones *hash* pueden usar `work_mem × hash_mem_multiplier` (2,0 por defecto desde la versión 15) |

El consumo potencial es multiplicativo:

```text
memoria de trabajo ≈ conexiones activas × operaciones por consulta × (1 + trabajadores paralelos) × work_mem (× 2 en las de hash)
```

Con 200 conexiones activas, 3 operaciones por consulta y `work_mem = 64MB`, el peor caso teórico supera los 38 GB (más el doble en las operaciones *hash*). En la práctica, no todas las conexiones ejecutan a la vez consultas con varias operaciones grandes, pero el **riesgo existe**, y por eso `work_mem` global se mantiene moderado y se aumenta para las sesiones o roles que lo necesitan (informes, procesos por lotes).

Cuando una operación supera `work_mem`, no falla: **vuelca a disco** (archivos temporales; [S13D3](S13D3_PLANES_EJECUCION.md), sección 6.5), con la consiguiente E/S. El objetivo es que las operaciones habituales quepan en memoria sin arriesgar el total.

### 2.6. Memoria de mantenimiento

| Parámetro | Función | Valor habitual |
| --- | --- | --- |
| **`maintenance_work_mem`** | Memoria de `VACUUM` (identificadores de filas muertas), `CREATE INDEX`, `ALTER TABLE ADD FOREIGN KEY`, `CLUSTER`, restauraciones | 64 MB por defecto; 512 MB–2 GB en servidores con memoria suficiente (pocas operaciones de este tipo se ejecutan a la vez) |
| **`autovacuum_work_mem`** | Memoria de cada trabajador de autovacuum (por defecto, `-1` = usa `maintenance_work_mem`) | Fijarlo explícitamente: con `autovacuum_max_workers` trabajadores, el total es `trabajadores × autovacuum_work_mem` |
| `max_parallel_maintenance_workers` | Paralelismo de `CREATE INDEX` y `VACUUM` de índices; cada trabajador comparte el presupuesto de `maintenance_work_mem` de la operación | — |

Hasta la versión 16, `VACUUM` no aprovechaba más de 1 GB para los identificadores de filas muertas, independientemente del valor; desde la **17**, usa una estructura más compacta (*TidStore*) sin ese límite y con mucho menos consumo por fila, por lo que necesita menos pasadas por los índices en tablas grandes.

### 2.7. Otros parámetros de memoria

| Parámetro | Función | Notas |
| --- | --- | --- |
| `wal_buffers` | Búfer del WAL en memoria compartida | `-1` (por defecto) = 1/32 de `shared_buffers`, entre 64 kB y el tamaño de un segmento de WAL (16 MB); rara vez hay que cambiarlo |
| `temp_buffers` | Búferes locales de cada sesión para **tablas temporales** | 8 MB; se reservan solo si la sesión usa tablas temporales |
| `logical_decoding_work_mem` | Memoria de la decodificación lógica antes de volcar a disco | 64 MB ([S11D1](S11D1_TRANSACCIONES.md), sección 4.6) |
| `max_stack_depth` | Profundidad máxima de pila de cada proceso | 2 MB; no superar el `ulimit -s` del SO |
| `max_locks_per_transaction`, `max_pred_locks_per_transaction` | Tamaño de las tablas de bloqueos en memoria compartida | [S11D5](S11D5_LOCKS_DEADLOCKS.md), [S11D4](S11D4_AISLAMIENTO.md) |
| Cachés SLRU (17+): `transaction_buffers`, `subtransaction_buffers`, `multixact_*_buffers`... | Tamaño de las cachés del estado de las transacciones | Ajustables para cargas con contención en ellas ([S13D4](S13D4_TRANSACCIONES_COMPLEJAS.md), sección 3.2) |
| `huge_pages` | `try` (por defecto), `on`, `off` | Sección 3.3 |
| `shared_memory_type` | `mmap` (por defecto en Linux), `sysv` | — |
| `dynamic_shared_memory_type` | `posix` (por defecto en Linux: `/dev/shm`), `sysv`, `mmap` | En contenedores, `/dev/shm` debe ser suficiente ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 5.5) |
| `min_dynamic_shared_memory` | Memoria compartida dinámica reservada al arrancar (y que puede usar páginas enormes) | Para consultas paralelas frecuentes |

---

## 3. Arquitectura y componentes

### 3.1. Contextos de memoria

Dentro de cada proceso, PostgreSQL no gestiona la memoria con `malloc`/`free` individuales, sino con **contextos de memoria** jerárquicos (*memory contexts*): cada consulta, cada operación, cada caché tiene su contexto, y al terminar se libera el contexto completo. Esto evita fugas y permite **diagnosticar** el uso:

| Herramienta | Uso |
| --- | --- |
| `pg_backend_memory_contexts` (14+) | Contextos de memoria de la **propia** sesión, con tamaño total, usado y libre |
| `pg_log_backend_memory_contexts(pid)` (14+) | Escribe en el log los contextos de **otra** sesión (para investigar un proceso que consume mucha memoria) |
| `pg_shmem_allocations` (13+) | Reparto de la memoria compartida por estructura |

### 3.2. Memoria por conexión

Cada conexión es un proceso con su propia memoria privada, incluso cuando está inactiva:

| Componente | Tamaño orientativo |
| --- | --- |
| Proceso inactivo con cachés de catálogo pequeñas | Unos pocos MB |
| Cachés de catálogo y de planes en bases con muchos objetos (miles de tablas, particiones, funciones) | Decenas o cientos de MB por conexión de larga duración |
| Consultas en ejecución | `work_mem` por operación, más estructuras de ejecución |

Por eso, cientos o miles de conexiones directas consumen mucha memoria aunque estén ociosas, y los **pools de conexiones** son una medida de ahorro de memoria además de rendimiento ([S15D3](S15D3_CONEXIONES.md)).

### 3.3. Páginas enormes

Con `shared_buffers` grandes, las **tablas de páginas** del sistema operativo (la traducción de direcciones virtuales a físicas, por proceso) crecen mucho: cada proceso que accede a la memoria compartida mantiene sus propias entradas. Las **páginas enormes** (2 MB en lugar de 4 kB) reducen el número de entradas y la presión sobre la TLB:

| Aspecto | Detalle |
| --- | --- |
| Activación | `huge_pages = try` (las usa si hay suficientes reservadas) u `on` (no arranca si no las hay) |
| Reserva en el SO | `vm.nr_hugepages`, calculado con `postgres -C shared_memory_size_in_huge_pages` (15+) |
| Comprobación | `huge_pages_status` (17+) indica si realmente se están usando |
| Páginas enormes transparentes (THP) | Desaconsejadas: se recomienda desactivarlas ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 4.5) |
| Beneficio | Menos memoria en tablas de páginas (que con muchas conexiones y `shared_buffers` grande pueden ocupar gigabytes) y mejor rendimiento de CPU |

---

## 4. Funcionamiento interno

### 4.1. Lectura de una página

1. Un proceso necesita la página *n* de una tabla.
2. Busca en la **tabla *hash*** de búferes (con su bloqueo ligero de partición).
3. **Acierto** (*hit*): la página está en `shared_buffers`; incrementa su contador de uso y la "fija" (*pin*) mientras la usa.
4. **Fallo** (*miss*): elige un búfer víctima con el barrido de reloj (escribiéndolo antes si está sucio), y lee la página del archivo con una llamada al sistema. El sistema operativo puede servirla desde su **caché de páginas** (rápido) o desde el disco (lento). Desde PostgreSQL 18, la lectura puede realizarse con **E/S asíncrona** (`io_method`), solapando varias lecturas.
5. En los planes, `Buffers: shared hit=…` son aciertos en `shared_buffers` y `read=…` lecturas del SO (que pueden haber sido aciertos en su caché; [S13D3](S13D3_PLANES_EJECUCION.md), sección 3.2).

### 4.2. Escritura de páginas modificadas

| Proceso | Cuándo escribe |
| --- | --- |
| **Checkpointer** | En cada punto de control, todas las páginas sucias (repartidas en el tiempo según `checkpoint_completion_target`; [S15D5](S15D5_PARAMETROS_SERVIDOR.md)) |
| **Background writer** | Continuamente, algunas páginas sucias que pronto serán víctimas del barrido, para que las sesiones encuentren búferes limpios (`bgwriter_delay`, `bgwriter_lru_maxpages`, `bgwriter_lru_multiplier`) |
| Procesos de las sesiones | Si encuentran un búfer víctima sucio, lo escriben ellos mismos (indicador de presión: el *background writer* no da abasto o `shared_buffers` es pequeño) |

`pg_stat_io` (16+) muestra estas escrituras por tipo de proceso y contexto (`writes` de *client backend* en contexto `normal` altas indican el problema).

### 4.3. Cómo se calcula el uso total

Una estimación prudente del uso de memoria de un servidor dedicado:

```text
total ≈ memoria compartida (shared_buffers + wal_buffers + estructuras; ver shared_memory_size)
      + conexiones × memoria base por conexión
      + operaciones de consultas concurrentes × work_mem (× hash_mem_multiplier en las de hash)
      + autovacuum_max_workers × autovacuum_work_mem
      + operaciones de mantenimiento manuales × maintenance_work_mem
      + memoria compartida dinámica de consultas paralelas
      + sistema operativo y otros procesos
      + caché de páginas del SO (lo que quede: no debe ser cero)
```

El parámetro calculado `shared_memory_size` (15+) muestra el tamaño real del segmento de memoria compartida principal.

---

## 5. Conceptos técnicos importantes

### 5.1. Puntos de partida para un servidor dedicado

| Parámetro | Punto de partida | Ajuste posterior según |
| --- | --- | --- |
| `shared_buffers` | 25 % de la RAM | Proporción de aciertos, `pg_buffercache`, escrituras de las sesiones, tamaño del conjunto de datos activo |
| `effective_cache_size` | 50–75 % de la RAM | Comportamiento de los planes |
| `work_mem` | Conservador (16–64 MB) según conexiones y RAM | Archivos temporales (`log_temp_files`, `temp_bytes`), planes con `external merge`; aumentos por rol o sesión |
| `maintenance_work_mem` | 512 MB–2 GB | Duración de `VACUUM` y creación de índices |
| `autovacuum_work_mem` | Explícito (por ejemplo, 256 MB–1 GB) | Número de trabajadores y tamaño de las tablas |
| `huge_pages` | `try` con páginas reservadas (u `on` si se quiere garantizar) | `huge_pages_status` |

Son **puntos de partida**: el ajuste se hace midiendo con la carga real (Día 6).

### 5.2. Proporción de aciertos de caché: una métrica con matices

```text
aciertos = blks_hit / (blks_hit + blks_read)        (pg_stat_database)
```

| Interpretación | Matiz |
| --- | --- |
| Proporciones altas (99 % en OLTP) son habituales | Una proporción alta no garantiza buen rendimiento: una consulta ineficiente que lee millones de páginas en caché tiene 100 % de aciertos y es lenta ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 2.3) |
| Las "lecturas" (`blks_read`) pueden ser aciertos en la caché del SO | La proporción no distingue lecturas de disco reales; `track_io_timing` y `pg_stat_io` ayudan |
| En almacenes de datos, proporciones bajas son normales | Recorridos de tablas mayores que la memoria |

### 5.3. Riesgos de memoria

| Riesgo | Causa | Prevención |
| --- | --- | --- |
| **OOM killer** | Suma de memoria por encima de la física con *overcommit* permisivo | `vm.overcommit_memory = 2`, `work_mem` moderado, pools de conexiones, protección del *postmaster* ([S14D1](S14D1_INSTALACION_AVANZADA.md)) |
| ***Swap*** | Memoria comprometida mayor que la física | Dimensionar; `vm.swappiness` bajo; vigilar |
| Errores `out of memory` en consultas | Con `overcommit_memory = 2`, una consulta que pide más memoria de la disponible falla (en lugar de que el kernel mate procesos) | Es el comportamiento preferible; revisar la consulta y `work_mem` |
| Caché del SO sin espacio | `shared_buffers` y memoria de conexiones excesivos | Dejar margen |
| Conexiones con cachés enormes | Muchas particiones o tablas y conexiones de larga duración | Pools con reciclado de conexiones; diseño de particiones |
| `/dev/shm` insuficiente | Memoria compartida dinámica en contenedores | `--shm-size` |

### 5.4. Memoria: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Caché de datos | `shared_buffers` moderado + caché del SO | *Buffer cache* grande en la SGA, normalmente con E/S directa (sin doble caché) |
| Memoria de trabajo | `work_mem` por operación, sin límite global | PGA con objetivo global (`PGA_AGGREGATE_TARGET`) y límite duro (`PGA_AGGREGATE_LIMIT`) |
| Gestión automática | No (valores fijos) | Gestión automática de memoria (SGA/PGA, AMM/ASMM) |
| Planificación | `effective_cache_size` | Estadísticas del sistema y de objetos |

La ausencia de un límite global de memoria de trabajo en PostgreSQL es la razón por la que el control de `work_mem` y del número de conexiones es tan importante.

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración de memoria para un servidor dedicado de 64 GB (orientativa)

```ini
# conf.d/20-memoria.conf — servidor OLTP dedicado, 64 GB de RAM, ~200 conexiones a través de pool
shared_buffers = 16GB             # 25 % de la RAM
effective_cache_size = 44GB       # shared_buffers + caché esperada del SO
work_mem = 32MB                   # conservador; los roles de informes tienen más (ALTER ROLE)
hash_mem_multiplier = 2.0         # por defecto desde la 15
maintenance_work_mem = 1GB
autovacuum_work_mem = 512MB       # × autovacuum_max_workers
huge_pages = try                  # con vm.nr_hugepages reservado según shared_memory_size_in_huge_pages
```

```sql
ALTER ROLE informes SET work_mem = '256MB';
ALTER ROLE etl SET work_mem = '512MB';
```

Valores orientativos de partida, que se validan con la carga real.

### 6.2. Tamaño real de la memoria compartida y páginas enormes

```sql
SHOW shared_memory_size;                     -- 16 GB + estructuras: por ejemplo, 16.6GB
SHOW shared_memory_size_in_huge_pages;       -- páginas de 2 MB necesarias
SHOW huge_pages_status;                       -- on / off / unknown (17+)
```

```sql
SELECT name, pg_size_pretty(allocated_size) AS tamano
FROM   pg_shmem_allocations
ORDER  BY allocated_size DESC
LIMIT  8;
```

```text
          name          |  tamano
------------------------+---------
 Buffer Blocks          | 16 GB
 Buffer Descriptors     | 128 MB
 XLOG Ctl               | 16 MB
 Checkpointer Data      | 64 MB
 ...
```

### 6.3. Qué hay en `shared_buffers`

```sql
CREATE EXTENSION IF NOT EXISTS pg_buffercache;

-- Resumen (16+)
SELECT * FROM pg_buffercache_summary();
-- buffers_used | buffers_unused | buffers_dirty | buffers_pinned | usagecount_avg

-- Relaciones que más búferes ocupan en la base actual
SELECT c.relname, count(*) AS buferes,
       pg_size_pretty(count(*) * 8192) AS en_cache,
       round(100.0 * count(*) * 8192 / pg_relation_size(c.oid), 1) AS pct_de_la_relacion
FROM   pg_buffercache b
JOIN   pg_class c ON b.relfilenode = pg_relation_filenode(c.oid)
WHERE  b.reldatabase = (SELECT oid FROM pg_database WHERE datname = current_database())
GROUP  BY c.oid, c.relname
ORDER  BY buferes DESC
LIMIT  10;
```

Indica qué tablas e índices forman el **conjunto de trabajo** en memoria. Consultar `pg_buffercache` completo tiene un coste en servidores con cachés muy grandes.

### 6.4. Archivos temporales: señal de `work_mem` insuficiente

```sql
SELECT datname, temp_files, pg_size_pretty(temp_bytes) AS temp_total
FROM   pg_stat_database
WHERE  datname IS NOT NULL
ORDER  BY temp_bytes DESC;

-- Sentencias que más escriben en temporales (pg_stat_statements)
SELECT queryid, calls, temp_blks_written, left(query, 60) AS consulta
FROM   pg_stat_statements
ORDER  BY temp_blks_written DESC
LIMIT  5;
```

```ini
# Registrar cada archivo temporal mayor de 64 MB (S15D4)
log_temp_files = 64MB
```

Antes de aumentar `work_mem` globalmente, conviene ver si las sentencias que usan disco pueden mejorarse o si basta con aumentar la memoria del rol que las ejecuta.

### 6.5. Escrituras de búferes por tipo de proceso (16+)

```sql
SELECT backend_type, context, writes, write_time, evictions
FROM   pg_stat_io
WHERE  object = 'relation' AND writes > 0
ORDER  BY writes DESC;
```

```text
   backend_type    | context  | writes  | evictions
-------------------+----------+---------+----------
 checkpointer      | normal   | 9821044 |
 client backend    | normal   |  412300 |  5022110
 background writer | normal   |  288120 |
 autovacuum worker | vacuum   |   91022 |
```

Resultado ilustrativo: las sesiones (`client backend`) escriben una parte apreciable de las páginas y desalojan muchos búferes: posible señal de `shared_buffers` pequeño para el conjunto de trabajo o de un *background writer* poco activo.

### 6.6. Investigar la memoria de una sesión concreta

```sql
-- Escribe en el log los contextos de memoria del proceso 41822 (14+)
SELECT pg_log_backend_memory_contexts(41822);

-- En la propia sesión
SELECT name, ident, level, pg_size_pretty(total_bytes) AS total, pg_size_pretty(used_bytes) AS usado
FROM   pg_backend_memory_contexts
ORDER  BY total_bytes DESC
LIMIT  10;
```

```text
LOG:  logging memory contexts of PID 41822
LOG:  level: 0; TopMemoryContext: 2104320 total in 10 blocks; ...
LOG:  level: 1; CacheMemoryContext: 52428800 total in 15 blocks; ...     ← cachés del catálogo
LOG:  level: 2; ExecutorState: 1048576000 total in 140 blocks; ...       ← ejecución de una consulta
```

### 6.7. Estimación del peor caso de memoria de trabajo

```text
max_connections activas reales (pool):    150
operaciones sort/hash por consulta típica:  2
work_mem:                                   32 MB   (hash × 2)
trabajadores paralelos por consulta:        2       (se multiplican las operaciones)

peor caso aproximado ≈ 150 × 2 × 3 × 32 MB × 2 ≈ 57 GB    ← supera la RAM: improbable pero posible
caso realista (10 % de conexiones con consultas pesadas a la vez) ≈ 6 GB
```

Cálculo ilustrativo: el peor caso orienta sobre el riesgo; la medición real (temporales, picos de memoria) determina el valor.

---

## 7. Enfoque profesional DBA

- **Entender el modelo de memoria** de PostgreSQL: caché propia moderada más caché del SO, memoria de trabajo por operación y por conexión, memoria de mantenimiento.
- **Partir de valores razonables** (`shared_buffers` ≈ 25 %, `effective_cache_size` 50–75 %, `work_mem` conservador, memoria de mantenimiento generosa) y **ajustar midiendo**.
- **Controlar el multiplicador de `work_mem`**: valores globales moderados y valores mayores por rol, sesión o transacción para las cargas que lo necesitan; vigilar los archivos temporales.
- **Fijar explícitamente `autovacuum_work_mem`** teniendo en cuenta el número de trabajadores.
- **Configurar páginas enormes** en servidores con `shared_buffers` grandes y verificar que se usan; desactivar THP.
- **Prevenir el agotamiento de memoria**: *overcommit* estricto, protección del *postmaster*, pools de conexiones, margen para la caché del SO; vigilar *swap* y errores `out of memory`.
- **Diagnosticar** con `pg_buffercache`, `pg_stat_io`, `pg_shmem_allocations`, contextos de memoria y estadísticas de temporales.
- **No trasladar** criterios de memoria de Oracle (SGA grande, límites globales de PGA) a PostgreSQL.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `shared_buffers` por defecto (128 MB) en producción | Lecturas constantes del SO, escrituras de las sesiones | Ajustar al ~25 % |
| `shared_buffers` muy grande (70–80 %) | Poca caché del SO, doble caché, *checkpoints* pesados | Valores moderados y medición |
| `work_mem` alto global con muchas conexiones | OOM o *swap* en picos | Valores por rol/sesión; pools |
| `work_mem` bajo para informes | Ordenaciones y *hash* en disco | `SET LOCAL` o `ALTER ROLE` |
| `autovacuum_work_mem = -1` con `maintenance_work_mem` muy alto | Varios trabajadores × mucha memoria | Fijarlo explícitamente |
| Interpretar `effective_cache_size` como reserva | Malentendidos de dimensionamiento | Es solo una estimación para el optimizador |
| `huge_pages = try` sin páginas reservadas | No se usan, sin aviso | Reservar y comprobar `huge_pages_status` |
| `huge_pages = on` sin páginas suficientes | El servidor no arranca | Calcular con `shared_memory_size_in_huge_pages` |
| THP activadas | Latencias irregulares | Desactivarlas |
| Miles de conexiones directas | Memoria por conexión y cachés de catálogo | Pools de conexiones |
| Proporción de aciertos como única métrica | Ocultar consultas ineficientes | Lecturas por fila, tiempos de E/S |
| Contenedores con `/dev/shm` pequeño | Fallos en consultas paralelas | Ampliar `/dev/shm` |
| Varios clústeres en un servidor | Suma de memorias compartidas y de conexiones | Planificación conjunta ([S14D2](S14D2_CLUSTERS.md)) |

---

## 9. Resumen conceptual

- PostgreSQL usa **memoria compartida** reservada al arrancar (`shared_buffers`, `wal_buffers`, bloqueos, cachés del estado de transacciones), **memoria compartida dinámica** (consultas paralelas) y **memoria privada** por proceso (memoria de trabajo, mantenimiento, tablas temporales, cachés de catálogo y planes), y confía en la **caché de páginas del SO** como segundo nivel.
- **`shared_buffers`** (punto de partida ≈ 25 % de la RAM) es la caché de páginas compartida, gestionada con un **barrido de reloj** y anillos de búferes para operaciones masivas; valores excesivos reducen la caché del SO y aumentan la doble caché.
- **`effective_cache_size`** no reserva memoria: orienta al optimizador sobre la caché disponible.
- **`work_mem`** se aplica **por operación** de ordenación o *hash* (×`hash_mem_multiplier` en las de *hash*), por trabajador paralelo y por conexión: su consumo es multiplicativo, por lo que se mantiene moderado globalmente y se aumenta por rol, sesión o transacción; al superarlo se usan archivos temporales.
- **`maintenance_work_mem`** y **`autovacuum_work_mem`** dimensionan `VACUUM` y la creación de índices (sin el límite de 1 GB en `VACUUM` desde la 17).
- Las **páginas enormes** reducen las tablas de páginas con `shared_buffers` grandes; las THP deben desactivarse.
- El uso total debe estimarse (memoria compartida + conexiones + memoria de trabajo + mantenimiento + SO) dejando margen para la caché del SO, y protegerse frente al **OOM killer** y el *swap*.
- El diagnóstico usa `pg_buffercache`, `pg_stat_io`, `pg_shmem_allocations`, contextos de memoria, estadísticas de temporales y proporciones de aciertos interpretadas con cuidado.

---

## Referencias y documentación oficial

- [PostgreSQL — Resource Consumption: Memory (`shared_buffers`, `work_mem`, `hash_mem_multiplier`, `maintenance_work_mem`, `huge_pages`...)](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-MEMORY)
- [PostgreSQL — Query Planning: `effective_cache_size`](https://www.postgresql.org/docs/current/runtime-config-query.html#GUC-EFFECTIVE-CACHE-SIZE)
- [PostgreSQL — Write Ahead Log: `wal_buffers`](https://www.postgresql.org/docs/current/runtime-config-wal.html#GUC-WAL-BUFFERS)
- [PostgreSQL — Managing Kernel Resources: Huge Pages y Linux Memory Overcommit](https://www.postgresql.org/docs/current/kernel-resources.html)
- [PostgreSQL — pg_buffercache](https://www.postgresql.org/docs/current/pgbuffercache.html)
- [PostgreSQL — `pg_shmem_allocations`](https://www.postgresql.org/docs/current/view-pg-shmem-allocations.html) y [`pg_backend_memory_contexts`](https://www.postgresql.org/docs/current/view-pg-backend-memory-contexts.html)
- [PostgreSQL — Server Signaling Functions: `pg_log_backend_memory_contexts`](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [PostgreSQL — The Cumulative Statistics System: `pg_stat_io`, `pg_stat_database`](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — Preset Options (`shared_memory_size`, `shared_memory_size_in_huge_pages`, `huge_pages_status`)](https://www.postgresql.org/docs/current/runtime-config-preset.html)
- [PostgreSQL — README del gestor de búferes (`src/backend/storage/buffer/README`)](https://github.com/postgres/postgres/blob/master/src/backend/storage/buffer/README)
- [PostgreSQL Wiki — Tuning Your PostgreSQL Server](https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server)

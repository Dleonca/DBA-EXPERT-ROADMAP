# La SGA en profundidad

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** los componentes de la SGA y su función se presentaron en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.1); los modos de gestión (AMM, ASMM, manual), los gránulos, las páginas enormes, los componentes con sus parámetros, los asesores, la memoria por PDB y el diagnóstico de `ORA-04031`, en [S18D2](S18D2_SGA_PGA.md). Este documento abre el Mes 8 estudiando la SGA **como estructura del sistema operativo y del núcleo de Oracle**: cómo se **crea** y cómo la **mapean** los procesos (segmentos de memoria compartida, `shmget`/`mmap`, `/dev/shm` con AMM, NUMA); la **SGA fija** y su contenido (estado de procesos y sesiones, *latches*); la SGA **variable** como conjunto de gránulos y su **contabilidad interna**; la **mecánica** del redimensionamiento con MMAN (inmediato y diferido, "gránulos en tránsito", oscilaciones entre componentes y cómo estabilizarlas); la **protección** de las estructuras de la SGA (*latches* y *mutex*, introducción para la Semana 33); las **tablas fijas `X$`** que exponen la SGA; la SGA en **CDB** y **RAC**; y las herramientas del SO para observarla (`ipcs`, `sysresv`, `pmap`, `/proc`). Los componentes se profundizan en los documentos siguientes: *buffer cache* ([S31D2](S31D2_BUFFER_CACHE.md)), *shared pool* ([S31D3](S31D3_SHARED_POOL.md)), *redo buffer* ([S31D4](S31D4_REDO_BUFFER.md)) y PGA ([S31D5](S31D5_PGA.md)). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai** en Linux.

---

## 1. Introducción

El Mes 7 estudió los *internals* de PostgreSQL. El Mes 8 hace lo mismo con Oracle, con un objetivo práctico: entender **por qué** Oracle se comporta como lo hace bajo carga, para diagnosticar problemas de rendimiento con fundamento.

La **SGA** (*System Global Area*) es la memoria compartida de la instancia. A diferencia de PostgreSQL, que delega en la caché del sistema operativo ([S27D2](S27D2_SHARED_BUFFERS.md)), Oracle concentra en la SGA casi todo: la caché de bloques, los planes compartidos, el diccionario, el *redo* pendiente, el estado de procesos y sesiones. Por eso su tamaño suele ser la mayor parte de la memoria del servidor, y sus estructuras internas son el escenario de la mayoría de las esperas de concurrencia (`latch: cache buffers chains`, `library cache: mutex X`, `buffer busy waits`).

Para el DBA de rendimiento, conocer la SGA "por dentro" significa saber:

- cómo está físicamente en la memoria del servidor (y por qué las páginas enormes son casi obligatorias);
- cómo se reparte y se mueve entre componentes, y cuándo ese movimiento es un síntoma;
- qué estructuras la protegen y cómo se manifiesta la contención sobre ellas;
- cómo observarla desde Oracle y desde el sistema operativo.

---

## 2. Fundamentos y conceptos

### 2.1. Creación y mapeo de la SGA

| Fase | Detalle |
| --- | --- |
| Arranque (`NOMOUNT`) | El primer proceso de la instancia calcula el tamaño (parámetros de memoria) y crea la SGA ([S19D4](S19D4_STARTUP_SHUTDOWN.md)) |
| Mecanismo con ASMM o manual | **Memoria compartida System V** (`shmget`): uno o varios segmentos; con páginas enormes (`SHM_HUGETLB`) si `USE_LARGE_PAGES` lo permite |
| Mecanismo con AMM (`MEMORY_TARGET`) | Archivos en **`/dev/shm`** (tmpfs) mapeados con `mmap`, uno por gránulo: **incompatible** con páginas enormes |
| Procesos de fondo y servidores | Se **adjuntan** (*attach*) a los segmentos al arrancar; cada proceso mapea la SGA completa en su espacio de direcciones |
| Tablas de páginas | Sin páginas enormes, cada proceso mantiene entradas para toda la SGA: con cientos de procesos y una SGA de 100 GB, las tablas de páginas del núcleo pueden ocupar **decenas de GB** ([S18D2](S18D2_SGA_PGA.md), sección 2.3) |
| `LOCK_SGA` | Bloquear la SGA en memoria física (`mlock`); con páginas enormes, ya no es paginable |
| `PRE_PAGE_SGA` | Tocar todas las páginas al arrancar (o al adjuntarse, según versión) para que estén asignadas desde el principio |

### 2.2. NUMA

| Aspecto | Detalle |
| --- | --- |
| Servidores NUMA | La memoria está repartida entre nodos de CPU; acceder a memoria de otro nodo es más lento |
| Oracle | Puede crear la SGA con segmentos por nodo y asociar procesos a nodos (soporte NUMA, controlado por parámetros ocultos y activado según la plataforma); en la mayoría de instalaciones se deja el comportamiento por defecto |
| SO | `numactl --hardware`, política de memoria; el desequilibrio entre nodos puede provocar intercambio en un nodo con memoria libre en otro |
| Recomendación | Seguir las notas de soporte de la plataforma; no activar ni desactivar NUMA en Oracle sin pruebas |

### 2.3. SGA fija y SGA variable

| Parte | Contenido |
| --- | --- |
| **SGA fija** (*fixed SGA*) | Estructuras de tamaño fijo calculadas al arrancar: estado general de la instancia, **arrays de procesos y sesiones** (`X$KSUPR`, `X$KSUSE` → `V$PROCESS`, `V$SESSION`), muchos ***latches*** fijos, información para los procesos de fondo; tamaño de pocos MB |
| **SGA variable** | Gránulos asignados a componentes: *shared pool*, *large pool*, *Java pool*, *Streams pool*, *buffer cache* (y cachés no estándar), *In-Memory*, *memoptimize pool* |
| ***Redo buffer*** | Zona separada, de tamaño fijo durante la vida de la instancia ([S31D4](S31D4_REDO_BUFFER.md)) |
| Tamaño total | `V$SGA` (`Fixed Size`, `Variable Size`, `Database Buffers`, `Redo Buffers`), mostrado también al arrancar |

### 2.4. Contabilidad interna de gránulos

| Vista | Contenido |
| --- | --- |
| `V$SGAINFO` | Tamaños de componentes, tamaño del gránulo, memoria libre de la SGA, si es redimensionable |
| **`V$SGA_DYNAMIC_COMPONENTS`** | Tamaño actual, mínimo, máximo, especificado por el usuario, número y tipo de la última operación |
| `V$SGA_CURRENT_RESIZE_OPS` | Redimensionamientos **en curso** |
| **`V$SGA_RESIZE_OPS`** | Historial (unas 800 operaciones): componente, tipo (`GROW`/`SHRINK`), modo (`IMMEDIATE`/`DEFERRED`/`MANUAL`), tamaños inicial, objetivo y final, estado |
| `V$MEMORY_DYNAMIC_COMPONENTS`, `V$MEMORY_RESIZE_OPS` | Equivalentes con AMM (incluyen la PGA) |
| `V$SGA_TARGET_ADVICE` | Asesor de la SGA total |
| `X$KSMGE`, `X$KSMSS` (internas) | Gránulos y reparto detallado de los *pools* (con `SYS`, solo diagnóstico) |

### 2.5. Mecánica del redimensionamiento (MMAN)

| Tipo | Origen | Funcionamiento |
| --- | --- | --- |
| **Diferido** (*deferred*) | Periódico, guiado por los **asesores** internos (beneficio estimado de mover memoria) | MMAN decide mover gránulos entre la *buffer cache* y los *pools*; se hace de forma gradual |
| **Inmediato** (*immediate*) | Una asignación **falla** por falta de memoria en un *pool* (por ejemplo, la *shared pool* necesita memoria) | MMAN toma gránulos de otro componente (normalmente la *buffer cache*) en el momento, para evitar `ORA-04031` |
| **Manual** | `ALTER SYSTEM SET db_cache_size = ...` | El DBA fija un tamaño mínimo |

| Mecánica de un traspaso de la *buffer cache* a la *shared pool* | Detalle |
| --- | --- |
| 1 | Elegir gránulos de la *buffer cache* |
| 2 | Vaciar los búferes de esos gránulos: escribir los sucios (DBWn), invalidar los limpios; los búferes fijados retrasan la operación |
| 3 | Los gránulos quedan en tránsito (en `X$KSMSS` aparecen como "KGH: NO ACCESS" dentro de la *shared pool* mientras la caché aún los referencia) |
| 4 | Entregar los gránulos al nuevo componente |

| Síntoma | Interpretación |
| --- | --- |
| Muchas operaciones `GROW`/`SHRINK` alternadas entre la *shared pool* y la *buffer cache* | **Oscilación**: la carga genera demanda de *shared pool* (SQL con literales, muchos cursores hijos) que se devuelve después |
| Esperas `SGA: allocation forcing component growth`, `latch: shared pool` en los momentos de redimensionamiento | Redimensionamientos inmediatos bajo presión |
| La *shared pool* crece sin parar | Fuga de la carga (SQL sin variables de enlace, cursores con versiones múltiples) |
| Corrección | Atacar la causa en la carga; fijar **mínimos** (`SHARED_POOL_SIZE`, `DB_CACHE_SIZE` con ASMM actúan como mínimos) para estabilizar |

---

## 3. Arquitectura y componentes

### 3.1. Protección de las estructuras de la SGA

| Mecanismo | Uso | Esperas típicas |
| --- | --- | --- |
| ***Latch*** | Exclusión mutua de corta duración sobre estructuras de la SGA: cadenas de *hash* de la *buffer cache*, listas LRU, asignación de la *shared pool*, asignación de *redo* | `latch: cache buffers chains`, `latch: cache buffers lru chain`, `latch: shared pool`, `latch: redo allocation` |
| ***Mutex*** (10g+) | Exclusión más ligera, embebida en los objetos (sobre todo de la *library cache*) | `cursor: pin S`, `cursor: pin S wait on X`, `library cache: mutex X` |
| ***Enqueue*** (bloqueo) | Colas ordenadas para recursos de mayor duración (filas, tablas, archivo de control) | `enq: TX - row lock contention`, `enq: CF - contention` |
| *Pins* de búfer y de la *library cache* | Mantener un objeto en uso | `buffer busy waits`, `library cache pin` |

El estudio detallado de *latches*, *mutex* y esperas corresponde a la Semana 33; aquí basta con saber que **cada componente de la SGA tiene sus mecanismos de protección**, y que la contención sobre ellos es la forma en que la SGA "se queja" bajo carga.

### 3.2. Tablas fijas `X$` sobre la SGA

| Tabla fija (interna) | Vista documentada | Contenido |
| --- | --- | --- |
| `X$KSMSS` | `V$SGASTAT` | Reparto de los *pools* por componente |
| `X$BH` | `V$BH` | Cabeceras de búfer de la *buffer cache* ([S31D2](S31D2_BUFFER_CACHE.md)) |
| `X$KGLOB` | `V$DB_OBJECT_CACHE`, `V$SQL` (parcialmente) | Objetos de la *library cache* ([S31D3](S31D3_SHARED_POOL.md)) |
| `X$KQRST` | `V$ROWCACHE` | *Dictionary cache* |
| `X$KSLLT` | `V$LATCH` | Estadísticas de *latches* |
| `X$KSUSE`, `X$KSUPR` | `V$SESSION`, `V$PROCESS` | Sesiones y procesos (SGA fija) |

Las `X$` solo se consultan como `SYS` y para diagnóstico; su formato no está documentado y cambia entre versiones ([S23D2](S23D2_VISTAS_DINAMICAS.md), sección 2.1).

### 3.3. La SGA en CDB y RAC

| Entorno | Detalle |
| --- | --- |
| **CDB** | Una SGA para toda la instancia, compartida por la raíz y las PDB; desde 12.2, límites y garantías por PDB (`SGA_TARGET`, `SGA_MIN_SIZE`, `DB_CACHE_SIZE`, `SHARED_POOL_SIZE` en la PDB) ([S18D2](S18D2_SGA_PGA.md), sección 2.8); los objetos de la *library cache* y los búferes llevan el `CON_ID` |
| **RAC** | Una SGA por instancia; la *buffer cache* participa en **Cache Fusion** (los bloques viajan entre instancias); estructuras adicionales (GRD, *Global Resource Directory*) en la SGA |

### 3.4. Observación desde el sistema operativo

| Herramienta | Uso |
| --- | --- |
| `ipcs -m` | Segmentos de memoria compartida System V (tamaño, número de procesos adjuntos) |
| **`sysresv`** (`$ORACLE_HOME/bin`) | Recursos IPC (segmentos, semáforos) de una instancia concreta: útil para limpiar recursos huérfanos tras una caída |
| `grep Huge /proc/meminfo` | Páginas enormes totales, libres y reservadas |
| `pmap -x <pid>` / `/proc/<pid>/smaps_rollup` | Mapeo de un proceso (la SGA aparece como segmentos compartidos) |
| `ls -l /dev/shm` | Archivos de gránulos con AMM |
| Registro de alertas al arrancar | Tamaño de página y SGA en páginas enormes ([S19D5](S19D5_ALERT_LOG.md), sección 4.1) |

---

## 4. Funcionamiento interno

### 4.1. Arranque de la SGA paso a paso

```text
STARTUP NOMOUNT
 1. Leer el SPFILE; calcular SGA_TARGET/SGA_MAX_SIZE, tamaños mínimos, gránulo (según SGA_MAX_SIZE)
 2. Comprobar páginas enormes disponibles (USE_LARGE_PAGES); con ONLY, abortar si no bastan (ORA-27106/27102)
 3. Crear los segmentos de memoria compartida (shmget, SHM_HUGETLB) y adjuntarlos
 4. Inicializar la SGA fija (arrays de procesos y sesiones, latches)
 5. Repartir los gránulos de la SGA variable entre componentes (mínimos + reparto inicial)
 6. Inicializar el redo buffer
 7. Arrancar los procesos de fondo, que se adjuntan a la SGA
 8. Registro de alertas: "Supported system pagesize(s)...", "Total System Global Area ...", "SGA: ... allocated in large pages"
```

### 4.2. Por qué AMM y páginas enormes no son compatibles

Las páginas enormes de Linux (`HugeTLB`) se reservan en el núcleo y se asignan a segmentos System V o a mapeos explícitos; los archivos de `/dev/shm` (tmpfs) que usa AMM para poder mover memoria entre la SGA y la PGA **no** pueden respaldarse con esas páginas. Por eso, en servidores con SGA grandes, la recomendación habitual es **ASMM + páginas enormes** con `USE_LARGE_PAGES = ONLY` ([S18D2](S18D2_SGA_PGA.md), sección 2.1).

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de la SGA

| Pregunta | Fuente |
| --- | --- |
| ¿Está la SGA en páginas enormes? | Registro de alertas al arrancar; `/proc/meminfo` (`HugePages_Rsvd`, `HugePages_Free`) |
| ¿Oscilan los componentes? | `V$SGA_RESIZE_OPS` (frecuencia y alternancia) |
| ¿Hay presión en la *shared pool*? | `V$SGASTAT` (`free memory`), redimensionamientos inmediatos, `ORA-04031` |
| ¿Qué estructuras están en contención? | Eventos `latch:`, `cursor:`, `library cache:`, `buffer busy waits` ([S23D2](S23D2_VISTAS_DINAMICAS.md)) |
| ¿Tablas de páginas grandes? | `grep PageTables /proc/meminfo` |
| ¿Recursos IPC huérfanos tras una caída? | `sysresv`, `ipcs` |

### 5.2. La SGA de Oracle frente a la memoria compartida de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S27D1](S27D1_ARQUITECTURA_INTERNA.md)) |
| --- | --- | --- |
| Peso en la memoria del servidor | Mayoritario (caché propia, E/S directa) | ~25 % (más la caché del SO) |
| Redimensionamiento en caliente | Sí (ASMM, gránulos, MMAN) | No (reinicio) |
| Caché de planes | Compartida en la SGA (*library cache*) | Privada por sesión |
| Caché del diccionario | Compartida (*row cache*) | Privada por sesión (`catcache`, `relcache`) |
| Protección | *Latches*, *mutex* | *Spinlocks*, *LWLocks* |
| Estado de procesos y sesiones | SGA fija | ProcArray / PGPROC |
| Observación interna | `X$` (no documentadas) y `V$` | `pg_shmem_allocations`, extensiones |

---

## 6. Ejemplos ilustrativos

### 6.1. Composición de la SGA

```sql
SELECT name, ROUND(bytes / 1024 / 1024) AS mb, resizeable FROM v$sgainfo ORDER BY bytes DESC;
SELECT * FROM v$sga;
```

```text
NAME                                MB RES
---------------------------------- ---------- ---
Maximum SGA Size                       163840 No
Buffer Cache Size                      135168 Yes
Shared Pool Size                        24576 Yes
Streams Pool Size                         512 Yes
Large Pool Size                           768 Yes
Java Pool Size                            256 Yes
Redo Buffers                              361 No
Granule Size                              512 No
Fixed SGA Size                             29 No
Free SGA Memory Available                   0
```

### 6.2. Oscilación entre componentes

```sql
SELECT TO_CHAR(start_time, 'MM-DD HH24:MI') AS inicio, component, oper_type, oper_mode,
       ROUND(initial_size / 1048576) AS ini_mb, ROUND(final_size / 1048576) AS fin_mb, status
FROM   v$sga_resize_ops
WHERE  start_time > SYSDATE - 1
ORDER  BY start_time;
```

```text
INICIO      COMPONENT             OPER_TYPE OPER_MODE ini_mb  fin_mb STATUS
----------- --------------------- --------- --------- ------- ------ --------
12-14 10:02 shared pool           GROW      IMMEDIATE  24064  24576 COMPLETE
12-14 10:02 DEFAULT buffer cache  SHRINK    IMMEDIATE 135680 135168 COMPLETE
12-14 10:31 shared pool           GROW      IMMEDIATE  24576  25088 COMPLETE
12-14 10:31 DEFAULT buffer cache  SHRINK    IMMEDIATE 135168 134656 COMPLETE
...
```

Crecimientos **inmediatos** repetidos de la *shared pool*: presión por la carga; revisar SQL con literales y cursores hijos ([S31D3](S31D3_SHARED_POOL.md)) y fijar un mínimo.

### 6.3. Fijar mínimos con ASMM

```sql
ALTER SYSTEM SET shared_pool_size = 26G SCOPE = BOTH;    -- mínimo garantizado de la shared pool
ALTER SYSTEM SET db_cache_size    = 120G SCOPE = BOTH;   -- mínimo garantizado de la buffer cache
```

### 6.4. Recursos IPC de la instancia

```bash
sysresv -l ERP
```

```text
IPC Resources for ORACLE_SID "ERP" :
Maximum shared memory segment size (shmmax): 274877906944 bytes
Total system shared memory (shmall): 274877906944 bytes
Shared Memory:
ID              KEY
98310           0x00000000
98311           0x00000000
98312           0x8a2f1c04
Semaphores:
ID              KEY
1310727         0x1f8e2a10
Oracle Instance alive for sid "ERP"
```

### 6.5. Páginas enormes y tablas de páginas

```bash
grep -E 'HugePages_(Total|Free|Rsvd)|Hugepagesize|PageTables' /proc/meminfo
```

---

## 7. Enfoque profesional DBA

- **Conocer cómo se crea y se mapea la SGA** y por qué las páginas enormes (con ASMM) son la configuración recomendada en servidores con SGA grandes.
- **Distinguir SGA fija, variable y *redo buffer***, y leer la contabilidad de gránulos.
- **Interpretar los redimensionamientos** de MMAN: los inmediatos y las oscilaciones son síntomas de la carga; estabilizar con mínimos y corregir la causa.
- **Relacionar las esperas de concurrencia** con las estructuras de la SGA que protegen.
- **Observar la SGA desde el SO** (`sysresv`, `ipcs`, `/proc/meminfo`) y saber limpiar recursos huérfanos.
- **Considerar NUMA, CDB y RAC** cuando apliquen.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| SGA grande sin páginas enormes | Tablas de páginas enormes, presión de memoria, intercambio | ASMM + `USE_LARGE_PAGES = ONLY` |
| AMM en servidores grandes | Sin páginas enormes; `/dev/shm` insuficiente (`ORA-00845`) | ASMM |
| Oscilaciones de MMAN | Esperas en los redimensionamientos, caché inestable | Mínimos y corrección de la carga |
| `SGA_MAX_SIZE` mucho mayor que `SGA_TARGET` | Gránulos mayores y memoria reservada sin uso (según plataforma) | Coherencia |
| Recursos IPC huérfanos tras una caída | La instancia no arranca | `sysresv` y limpieza cuidadosa |
| Consultar `X$` en producción con frecuencia | Coste y contención | Solo diagnóstico puntual |
| Cambiar parámetros ocultos de NUMA o de memoria | Comportamiento imprevisible | Solo con Soporte |

---

## 9. Resumen conceptual

- La SGA se crea en `NOMOUNT` como **memoria compartida System V** (con páginas enormes si es posible) o, con AMM, como archivos en **`/dev/shm`**; todos los procesos la **mapean** completa.
- Consta de una **SGA fija** (estado de procesos y sesiones, *latches*), una **SGA variable** de **gránulos** repartidos entre componentes y el ***redo buffer***.
- **MMAN** redimensiona los componentes de forma **diferida** (asesores) o **inmediata** (para evitar `ORA-04031`); las **oscilaciones** son síntomas de la carga y se estabilizan con **mínimos**.
- Las estructuras se protegen con ***latches***, ***mutex***, *enqueues* y *pins*, cuya contención aparece como eventos de espera.
- Las tablas **`X$`** exponen la SGA (con sus vistas `V$`); en CDB la SGA es común con límites por PDB, y en RAC cada instancia tiene la suya con Cache Fusion.
- Desde el SO se observa con `ipcs`, `sysresv`, `/proc/meminfo` y `pmap`.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — Administrator's Guide: Managing Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-memory.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning Database Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/database-memory-allocation.html)
- [Oracle Database 19c — Administrator's Reference for Linux and UNIX: Configuring HugePages](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/administering-oracle-database-on-linux.html)
- [Oracle Database 19c — Reference: `V$SGAINFO`, `V$SGA_DYNAMIC_COMPONENTS`, `V$SGA_RESIZE_OPS`, `V$SGASTAT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

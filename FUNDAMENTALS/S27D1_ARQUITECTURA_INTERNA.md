# Arquitectura interna de PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la arquitectura de PostgreSQL vista desde la administración (procesos, memoria, almacenamiento, flujo de una consulta) se presentó en [S3D1](S3D1_PostgreSQL_Arquitectura.md), y la estructura del directorio de datos en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md). Este documento abre la etapa de *internals* estudiando la arquitectura **desde dentro del código**: la organización del **código fuente** en subsistemas; el **recorrido de una consulta** por los módulos (`tcop`, *parser*, analizador, reescritor, planificador, ejecutor, *portals*); las **capas de acceso a datos** (métodos de acceso de tabla e índice, gestor de búferes, gestor de almacenamiento, gestión de descriptores de archivo); los mecanismos de **comunicación entre procesos** (memoria compartida y su inicialización, *latches*, señales, cola de invalidación); la **jerarquía de bloqueos** (*spinlocks*, *LWLocks*, bloqueos pesados, bloqueos de predicado); el **sistema transaccional** (estado de transacciones, SLRU); los **puntos de extensión** (*hooks*, métodos de acceso, trabajadores en segundo plano); y las **herramientas** para observar los *internals* desde un servidor en funcionamiento. Los documentos siguientes de la semana profundizan en la memoria compartida ([S27D2](S27D2_SHARED_BUFFERS.md)), el gestor de búferes ([S27D3](S27D3_BUFFER_MANAGER.md)), los contextos de memoria ([S27D4](S27D4_MEMORY_CONTEXTS.md)) y los procesos ([S27D5](S27D5_BACKEND_PROCESSES.md)). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

La Etapa II ha formado a un administrador capaz de configurar, asegurar, mantener y observar PostgreSQL. La Etapa III tiene otro objetivo: **comprender y resolver problemas complejos de rendimiento**. Para eso no basta con conocer los parámetros y las vistas: hay que entender **qué hace el servidor por dentro** cuando un parámetro cambia o cuando una vista muestra una espera.

Algunos ejemplos de preguntas que exigen conocer los *internals*:

- ¿Por qué muchas sesiones esperan en `LWLock:BufferMapping` o `LWLock:LockManager`?
- ¿Por qué una consulta lee bloques "de la caché" (`shared hit`) y aun así es lenta?
- ¿Por qué un proceso servidor ocupa 3 GB de memoria aunque `work_mem` sea 64 MB?
- ¿Por qué una sola sesión muerta por el *OOM killer* reinicia todas las demás?
- ¿Por qué una lectura puede **escribir** en disco (bits de pista, desalojo de búferes sucios)?

PostgreSQL es de código abierto: su arquitectura interna está **documentada en el propio código** (comentarios extensos y archivos `README` en cada subsistema) y en la documentación de desarrolladores. Este documento ofrece el mapa para orientarse; el DBA no necesita programar en C, pero sí saber **qué subsistema** está implicado en cada síntoma.

---

## 2. Fundamentos y conceptos

### 2.1. Organización del código fuente

| Directorio (`src/backend/...`) | Subsistema |
| --- | --- |
| `postmaster/` | Proceso supervisor, arranque de procesos auxiliares, *checkpointer*, *bgwriter*, *walwriter*, autovacuum, archivador, *syslogger* |
| `tcop/` | *Traffic cop*: bucle principal del proceso servidor (`postgres.c`), despacho de mensajes del protocolo, ejecución de sentencias de utilidad |
| `parser/` | Análisis léxico y sintáctico (Bison/Flex) y **análisis semántico** (resolución de nombres y tipos) |
| `rewrite/` | Sistema de reglas: expansión de vistas, reglas, políticas de seguridad por filas |
| `optimizer/` | **Planificador**: generación de rutas (*paths*), estimación de costes, elección del plan |
| `executor/` | **Ejecutor**: nodos del plan (`nodeSeqscan.c`, `nodeHashjoin.c`...), modelo iterativo |
| `access/` | **Métodos de acceso**: *heap* (`heap/`), índices (`nbtree/`, `gin/`, `gist/`, `brin/`, `hash/`, `spgist/`), transacciones (`transam/`: `xact.c`, `xlog.c`, CLOG, subtransacciones, MultiXact), TOAST, WAL |
| `storage/` | Gestor de **búferes** (`buffer/`), **almacenamiento** (`smgr/`), archivos (`file/`), memoria compartida e IPC (`ipc/`), **bloqueos** (`lmgr/`), páginas (`page/`), mapa de espacio libre (`freespace/`), E/S asíncrona (`aio/`, 18) |
| `catalog/` | Definición y manipulación de los catálogos |
| `commands/` | Implementación de las órdenes SQL (DDL, `VACUUM`, `COPY`, `ANALYZE`...) |
| `utils/` | Infraestructura: **contextos de memoria** (`mmgr/`), cachés de catálogo (`cache/`), configuración (`misc/guc.c`), errores (`error/`), tipos de datos (`adt/`), estadísticas acumuladas (`activity/`) |
| `replication/` | Envío y recepción de WAL, *slots*, decodificación lógica |
| `libpq/` | Lado servidor del protocolo y la autenticación (`hba.c`) |
| `statistics/` | Estadísticas extendidas |

### 2.2. Recorrido de una consulta por el código

```text
Cliente ──(mensaje Query)──► tcop/postgres.c: PostgresMain() → exec_simple_query()
   │
   ├─ parser:     pg_parse_query()        texto → árbol sintáctico (raw parse tree)
   ├─ analyzer:   parse_analyze()         árbol → Query (nombres y tipos resueltos, catálogos consultados)
   ├─ rewriter:   pg_rewrite_query()      expansión de vistas y reglas, RLS
   ├─ planner:    pg_plan_queries()       Query → PlannedStmt (rutas, costes, plan elegido)
   ├─ portal:     CreatePortal / PortalRun   contexto de ejecución, cursores
   └─ executor:   ExecutorStart → ExecutorRun → ExecutorEnd
                      └─ nodos del plan ──► métodos de acceso (heap, índices)
                                              └─ gestor de búferes ──► gestor de almacenamiento ──► SO
```

| Fase | Contexto de memoria donde vive el resultado ([S27D4](S27D4_MEMORY_CONTEXTS.md)) |
| --- | --- |
| Texto y árbol sintáctico | `MessageContext` (se libera al terminar el mensaje) |
| Plan | `MessageContext` o el contexto de la sentencia preparada / caché de planes |
| Estado de ejecución | `ExecutorState` y contextos por tupla |

Con el **protocolo extendido** (sentencias preparadas, `Parse`/`Bind`/`Execute`), las fases se separan: el análisis ocurre en `Parse`, la planificación puede reutilizar un **plan genérico** o generar un **plan a medida** en cada `Bind` (`plan_cache_mode`).

### 2.3. Capas de acceso a los datos

| Capa | Función | Código |
| --- | --- | --- |
| **Método de acceso de tabla** (*Table AM*, 12+) | Interfaz para leer, insertar, actualizar y borrar tuplas; `heap` es la implementación estándar; permite almacenamientos alternativos (extensiones columnares) | `access/table/`, `access/heap/` |
| **Método de acceso de índice** (*Index AM*) | Interfaz común para B-tree, hash, GiST, SP-GiST, GIN, BRIN y extensiones | `access/index/`, `access/nbtree/`... |
| **Gestor de búferes** | Caché de páginas en memoria compartida, *pins*, bloqueos de contenido, reemplazo ([S27D3](S27D3_BUFFER_MANAGER.md)) | `storage/buffer/` |
| **Gestor de almacenamiento** (*smgr*) | Abstracción de la relación como conjunto de bloques en *forks* (principal, FSM, VM, *init*) | `storage/smgr/` (`md.c`: segmentos de 1 GB) |
| **Archivos virtuales** (VFD) | Multiplexa muchos archivos lógicos sobre un número limitado de descriptores del SO (`max_files_per_process`) | `storage/file/fd.c` |
| **Sistema operativo** | `read`/`write`/`pread`/`fsync`; caché de páginas del SO | — |

PostgreSQL usa **E/S con búfer del sistema operativo** (no E/S directa): las páginas pueden estar a la vez en `shared_buffers` y en la caché del SO (doble almacenamiento en memoria), lo que explica las recomendaciones de tamaño de `shared_buffers` ([S27D2](S27D2_SHARED_BUFFERS.md)). La versión 17 introduce las **lecturas en flujo** (*read streams*) que combinan lecturas contiguas (`io_combine_limit`) y la 18, la **E/S asíncrona** (`io_method`: `worker`, `io_uring`, `sync`).

---

## 3. Arquitectura y componentes

### 3.1. Memoria compartida

| Elemento | Detalle |
| --- | --- |
| Creación | El *postmaster* crea la memoria compartida al arrancar (`CreateSharedMemoryAndSemaphores`) y los procesos hijos la heredan al hacer `fork()` |
| Mecanismo | Desde la 9.3, memoria anónima `mmap` (con un pequeño segmento System V para detectar procesos huérfanos); páginas enormes según `huge_pages` |
| Tamaño fijo | Se calcula al arrancar a partir de los parámetros (`shared_buffers`, `max_connections`, `max_locks_per_transaction`, `wal_buffers`...): por eso esos parámetros requieren **reinicio** |
| Índice | `ShmemIndex`: tabla de las estructuras con nombre |
| Observación | **`pg_shmem_allocations`** (13+): nombre, tamaño y desplazamiento de cada estructura; `shared_memory_size` y `shared_memory_size_in_huge_pages` (15+) |
| Memoria compartida **dinámica** (DSM) | Segmentos creados durante el funcionamiento (consultas paralelas, algunas estructuras de estadísticas); `dynamic_shared_memory_type`, `min_dynamic_shared_memory` (14+) |

Estructuras principales de la memoria compartida:

| Estructura | Contenido |
| --- | --- |
| *Buffer pool* | Descriptores y bloques de `shared_buffers` + tabla de correspondencia ([S27D2](S27D2_SHARED_BUFFERS.md)) |
| **ProcArray / PGPROC** | Una entrada por proceso: XID, `xmin`, estado de espera, *latch*; base de las instantáneas de MVCC |
| Tabla de bloqueos | Bloqueos pesados (dimensionada con `max_locks_per_transaction × (max_connections + max_prepared_transactions)`) y bloqueos de predicado |
| Búferes de WAL | `wal_buffers` |
| Búferes SLRU | Estado de transacciones (`pg_xact`), subtransacciones, MultiXact, notificaciones, *commit timestamps* (tamaños configurables en la 17) |
| Cola de invalidación compartida | Mensajes de invalidación de cachés de catálogo |
| Estadísticas acumuladas | Desde la 15 ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) |
| Estado de replicación, *slots*, autovacuum, *checkpointer* | Estructuras de control |

### 3.2. Comunicación entre procesos

| Mecanismo | Uso |
| --- | --- |
| **Memoria compartida** | Datos comunes (búferes, ProcArray, bloqueos) |
| **Latches** | Despertar a un proceso que espera (por ejemplo, el *walwriter* o una sesión que espera un bloqueo); integrados con `WaitEventSet` (los **eventos de espera** de `pg_stat_activity` se registran aquí) |
| **Señales** | `SIGHUP` (recargar configuración), `SIGINT` (cancelar), `SIGTERM` (terminar), `SIGQUIT` (salida inmediata), `SIGUSR1` (multiplexada mediante *procsignal* para avisos internos) ([S27D5](S27D5_BACKEND_PROCESSES.md)) |
| **Cola de invalidación** (*sinval*) | Tras un DDL, los procesos leen los mensajes y descartan entradas obsoletas de sus cachés |
| Colas de mensajes en DSM (`shm_mq`) | Comunicación líder–trabajadores en consultas paralelas |

### 3.3. Jerarquía de mecanismos de sincronización

| Mecanismo | Duración | Uso | Visible como |
| --- | --- | --- | --- |
| **Spinlock** | Nanosegundos | Proteger campos muy pequeños; espera activa | Raramente visible (`SpinDelay` en casos extremos) |
| Operaciones **atómicas** | Instrucción | Contadores, estado de búferes | — |
| **LWLock** (*lightweight lock*) | Microsegundos | Estructuras compartidas: particiones de la tabla de búferes, contenido de una página, WAL, ProcArray, SLRU | `wait_event_type = 'LWLock'` |
| **Bloqueo pesado** (*heavyweight lock*, gestor de bloqueos) | Hasta el fin de la transacción | Objetos de usuario: relaciones, tuplas, transacciones; detección de deadlocks | `wait_event_type = 'Lock'`, `pg_locks` ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **Bloqueo de predicado** (SIREAD) | Más allá de la transacción | Aislamiento serializable (SSI) | `pg_locks` (`mode = 'SIReadLock'`) |
| *Fast-path* de bloqueos | — | Bloqueos débiles de relación sin pasar por la tabla compartida (16 por proceso; en la 18, configurable según `max_locks_per_transaction`) | `pg_locks.fastpath` |

Un síntoma típico de los *internals*: con consultas que tocan **muchas particiones** o índices, los bloqueos de relación exceden los *slots fast-path* y pasan a la tabla compartida, provocando esperas en `LWLock:LockManager`.

### 3.4. Sistema transaccional

| Componente | Función |
| --- | --- |
| `xact.c` | Ciclo de vida de transacciones y subtransacciones |
| **XID** de 32 bits | Asignado solo a transacciones que escriben; los de lectura usan XID virtuales (Semana 28) |
| **CLOG** (`pg_xact`) | Estado de cada XID (en curso, confirmado, abortado, subconfirmado): 2 bits por transacción, en páginas SLRU |
| `pg_subtrans` | Padre de cada subtransacción |
| **MultiXact** | Conjuntos de transacciones que bloquean una misma fila |
| **SLRU** | Caché sencilla (LRU) de páginas para esas estructuras; contención visible como `LWLock:*SLRU` |
| **Instantáneas** | Construidas a partir de ProcArray (`xmin`, `xmax`, lista de XID en curso) |
| WAL (`xlog.c`) | Registro de cambios (Semana 29) |

### 3.5. Puntos de extensión

| Mecanismo | Ejemplos |
| --- | --- |
| **Hooks** | Funciones que las extensiones instalan en puntos del código: planificador (`planner_hook`), ejecutor (`ExecutorRun_hook`: `pg_stat_statements`, `auto_explain`), autenticación (`ClientAuthentication_hook`), utilidades (`ProcessUtility_hook`: pgAudit) |
| `shared_preload_libraries` | Bibliotecas cargadas en el *postmaster* para reservar memoria compartida e instalar *hooks* antes de crear los procesos |
| Métodos de acceso | Tablas e índices definidos por extensiones |
| Trabajadores en segundo plano | Procesos propios (`pg_cron`, `pg_prewarm`) ([S27D5](S27D5_BACKEND_PROCESSES.md)) |
| Tipos, operadores, funciones, lenguajes | Extensibilidad clásica de PostgreSQL |
| Proveedores de *Foreign Data Wrappers* | Acceso a datos externos |

---

## 4. Funcionamiento interno

### 4.1. Una lectura de una fila por índice, capa a capa

1. El ejecutor (`nodeIndexscan.c`) pide la siguiente tupla al método de acceso del índice (`nbtree`).
2. `nbtree` desciende por el árbol: para cada página, pide al **gestor de búferes** el bloque (`ReadBuffer`): búsqueda en la tabla de correspondencia (*LWLock* de partición), *pin*, bloqueo de contenido compartido.
3. Si el bloque no está en `shared_buffers`, el gestor de búferes elige una víctima, la escribe si está sucia y lee el bloque mediante el **smgr** → **VFD** → `pread()` del SO (que puede servirlo desde su caché o desde el disco).
4. En la hoja, obtiene el TID; el ejecutor pide la tupla al **método de acceso de tabla** (`heap`), que lee la página del *heap* de la misma forma.
5. El *heap* comprueba la **visibilidad** de la tupla con la instantánea (consultando el CLOG si los bits de pista no están puestos y, si los pone, **ensucia** la página) (Semana 28).
6. Se liberan bloqueos de contenido; los *pins* se mantienen mientras el ejecutor usa la página.

Cada paso tiene su punto de contención y su evento de espera: `LWLock:BufferMapping`, `LWLock:BufferContent`, `IO:DataFileRead`, `LWLock:XactSLRU`.

### 4.2. Por qué ciertos parámetros exigen reinicio

La memoria compartida se reserva **una sola vez** al arrancar, con un tamaño calculado a partir de los parámetros; los procesos la heredan con `fork()`. Cambiar `shared_buffers`, `max_connections`, `max_locks_per_transaction`, `max_worker_processes` o `wal_buffers` cambiaría el tamaño o la disposición de esas estructuras, lo que no es posible sin recrearlas: de ahí su contexto `postmaster`.

---

## 5. Conceptos técnicos importantes

### 5.1. Herramientas para observar los *internals*

| Herramienta | Qué muestra |
| --- | --- |
| `pg_shmem_allocations` | Reparto de la memoria compartida |
| `pg_stat_activity` (`backend_type`, eventos de espera) | Procesos y en qué esperan ([S22D3](S22D3_SESIONES.md)) |
| `pg_wait_events` (17+) | Catálogo de eventos con descripción |
| `pg_locks` | Bloqueos pesados y de predicado |
| `pg_stat_slru` | Actividad de las cachés SLRU |
| `pg_stat_io` | E/S por tipo de proceso y contexto |
| **`pg_buffercache`** | Contenido de `shared_buffers` ([S27D2](S27D2_SHARED_BUFFERS.md)) |
| **`pageinspect`** | Páginas de tablas e índices a nivel de bytes ([S17D3](S17D3_PAGINAS_TUPLAS.md)) |
| `pg_visibility` | Mapa de visibilidad |
| `pg_backend_memory_contexts`, `pg_log_backend_memory_contexts` | Contextos de memoria ([S27D4](S27D4_MEMORY_CONTEXTS.md)) |
| `EXPLAIN (ANALYZE, BUFFERS, WAL, SETTINGS)` | Trabajo del ejecutor y de los búferes ([S13D3](S13D3_PLANES_EJECUCION.md)) |
| `debug_print_parse`, `debug_print_rewritten`, `debug_print_plan` | Árboles internos en el registro (solo en pruebas) |
| `perf`, `gdb`, `strace`, eBPF | Perfilado y depuración a nivel de SO (con símbolos de depuración; solo con cuidado en producción) |
| Código fuente y `README` de cada directorio | La documentación de referencia de los *internals* |

### 5.2. Arquitectura interna de PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Mes 8) |
| --- | --- | --- |
| Modelo de procesos | Un proceso por conexión, `fork()` del *postmaster* | Procesos o hilos (`THREADED_EXECUTION`), servidor dedicado o compartido |
| E/S | Con búfer del SO (asíncrona desde la 18) | Directa y asíncrona |
| Caché de páginas | `shared_buffers` + caché del SO | *Buffer cache* de la SGA (sin depender del SO) |
| Caché de planes | Por sesión (sentencias preparadas) | Compartida (*library cache*) |
| Sincronización ligera | *Spinlocks* y *LWLocks* | *Latches* y *mutex* |
| Versiones de filas | En el *heap* | En el *undo* |
| Código | Abierto y documentado | Cerrado; documentación y notas de soporte |

---

## 6. Ejemplos ilustrativos

### 6.1. Reparto de la memoria compartida

```sql
SELECT name, pg_size_pretty(allocated_size) AS tamano
FROM   pg_shmem_allocations
ORDER  BY allocated_size DESC LIMIT 12;
```

```text
          name           |  tamano
-------------------------+----------
 Buffer Blocks           | 16 GB
 Buffer Descriptors      | 128 MB
 <anonymous>             | 84 MB
 Buffer IO Condition Variables | 32 MB
 Checkpointer Data       | 24 MB
 XLOG Ctl                | 16 MB
 Buffer Strategy Status  | 8192 bytes
 ...
```

```sql
SHOW shared_memory_size;
SHOW shared_memory_size_in_huge_pages;
```

### 6.2. Ver los árboles internos de una consulta (entorno de pruebas)

```sql
SET client_min_messages = log;
SET debug_print_plan = on;
SET debug_pretty_print = on;
SELECT * FROM app.pedidos WHERE id = 42;
```

```text
LOG:  plan:
   {PLANNEDSTMT
   :commandType 1
   :planTree
      {INDEXSCAN
      :scan.scanrelid 1
      :indexid 16412
      :indexqual (
         {OPEXPR :opno 410 ... }
      )
   ...
```

### 6.3. Muchas particiones y el gestor de bloqueos

```sql
-- Bloqueos de una sesión que consulta una tabla con 400 particiones sin poda
SELECT fastpath, count(*) FROM pg_locks WHERE pid = 48211 GROUP BY fastpath;
```

```text
 fastpath | count
----------+-------
 t        |    16
 f        |   790
```

Los bloqueos que no caben en los *slots fast-path* van a la tabla compartida: con muchas sesiones así, aparecen esperas `LWLock:LockManager`. Las soluciones están en el diseño (poda de particiones en la planificación) y, en la 18, en la ampliación de los *slots* según `max_locks_per_transaction`.

### 6.4. Leer el código para entender un comportamiento

```text
src/backend/storage/buffer/README     ← reglas de pins, bloqueos de contenido y reemplazo
src/backend/access/heap/README.HOT    ← actualizaciones HOT
src/backend/access/transam/README     ← transacciones, subtransacciones, WAL
src/backend/storage/lmgr/README       ← gestor de bloqueos, fast-path, deadlocks
src/backend/utils/mmgr/README         ← contextos de memoria
```

### 6.5. Perfilado con `perf` de un proceso servidor (entorno controlado)

```bash
perf top -p 48211 --call-graph dwarf
# Funciones típicas: hash_search_with_hash_value (tablas hash internas), LWLockAcquire,
# heap_hot_search_buffer, ExecInterpExpr (evaluación de expresiones), pglz_decompress (TOAST)
```

---

## 7. Enfoque profesional DBA

- **Conocer el mapa de subsistemas** para relacionar cada síntoma (espera, consumo, error) con el componente implicado.
- **Seguir el recorrido de una consulta** por las capas y saber en qué memoria vive cada fase.
- **Entender la jerarquía de sincronización** para interpretar las esperas `LWLock` frente a `Lock`.
- **Usar las herramientas de observación** de los *internals* (`pg_shmem_allocations`, `pg_buffercache`, `pageinspect`, contextos de memoria, `perf`) con criterio y preferentemente en entornos de prueba.
- **Leer la documentación del código** (`README` de los subsistemas) cuando la documentación de usuario no basta.
- **Conocer los puntos de extensión** que usan las extensiones instaladas y su impacto.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Herramientas de depuración en producción (`gdb`, `debug_print_*`) | Pausas del proceso, registros enormes | Entornos de prueba o ventanas controladas |
| `perf`/eBPF sin símbolos | Resultados ilegibles | Paquetes de símbolos de depuración |
| Muchas extensiones con *hooks* | Coste en cada consulta, interacciones | Inventario y medición |
| Interpretar eventos `LWLock` sin conocer la estructura | Diagnósticos erróneos | Documentación de eventos y código |
| Suponer que la caché del SO no cuenta | Dimensionamiento erróneo de la memoria | Tener en cuenta la doble caché |
| Cambios de *internals* entre versiones (AIO en 18, SLRU configurables en 17) | Conocimiento desactualizado | Revisar las notas de cada versión |

---

## 9. Resumen conceptual

- El código de PostgreSQL se organiza en **subsistemas**: `postmaster`, `tcop`, *parser*, *rewriter*, *optimizer*, *executor*, métodos de acceso, almacenamiento (búferes, smgr, archivos, IPC, bloqueos), catálogos, utilidades (memoria, cachés, configuración) y replicación.
- Una consulta recorre `tcop` → análisis → reescritura → planificación → *portal* → ejecución, y el ejecutor llega a los datos a través de los **métodos de acceso**, el **gestor de búferes**, el **smgr**, los **VFD** y el SO, con **E/S con búfer del SO** (en flujo en la 17, asíncrona en la 18).
- La **memoria compartida**, de tamaño fijo y creada por el *postmaster*, contiene el *buffer pool*, ProcArray, la tabla de bloqueos, los búferes de WAL y SLRU y otras estructuras (`pg_shmem_allocations`).
- La sincronización se jerarquiza en **spinlocks**, **atómicos**, **LWLocks**, **bloqueos pesados** y **de predicado**; las esperas `LWLock` y `Lock` corresponden a niveles distintos.
- El sistema transaccional usa XID, **CLOG**, subtransacciones y MultiXact en cachés **SLRU**; las extensiones se integran mediante ***hooks***, métodos de acceso y trabajadores.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Overview of PostgreSQL Internals](https://www.postgresql.org/docs/17/overview.html)
- [PostgreSQL 17 — System Catalogs y Views (`pg_shmem_allocations`)](https://www.postgresql.org/docs/17/view-pg-shmem-allocations.html)
- [PostgreSQL 17 — Table Access Method Interface](https://www.postgresql.org/docs/17/tableam.html) e [Index Access Method Interface](https://www.postgresql.org/docs/17/indexam.html)
- [PostgreSQL 17 — Wait Events](https://www.postgresql.org/docs/17/monitoring-stats.html#WAIT-EVENT-TABLE)
- [PostgreSQL — código fuente (directorio `src/backend` y sus `README`)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)
- [PostgreSQL Wiki — Developer FAQ](https://wiki.postgresql.org/wiki/Developer_FAQ)
- [PostgreSQL 18 — Release Notes (E/S asíncrona)](https://www.postgresql.org/docs/18/release-18.html)

# Contextos de memoria en PostgreSQL

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la memoria por conexión, `work_mem` y la existencia de los contextos de memoria con sus vistas se presentaron en [S15D2](S15D2_MEMORIA.md) (secciones 2.5, 3.1 y 3.2, ejemplos 6.6 y 6.7); la memoria compartida, en [S27D1](S27D1_ARQUITECTURA_INTERNA.md) y [S27D2](S27D2_SHARED_BUFFERS.md). Este documento estudia la **gestión de la memoria privada** de cada proceso: el modelo de **contextos de memoria** (`palloc`/`pfree`, árbol de contextos, liberación por contexto); los **contextos principales** y su vida (`TopMemoryContext`, `CacheMemoryContext`, `MessageContext`, contextos de transacción, `PortalContext`, `ExecutorState`, contextos por tupla, `ErrorContext`); los **tipos de asignador** (`AllocSet`, `Generation`, `Slab`, `Bump`); la relación entre los contextos y **`work_mem`**/`hash_mem_multiplier`; la **memoria compartida dinámica** de las consultas paralelas; la **observación** (`pg_backend_memory_contexts`, `pg_log_backend_memory_contexts`, mensajes de falta de memoria); la medición de la memoria de los procesos en el **sistema operativo** (RSS, PSS, memoria compartida); los patrones de **consumo excesivo**; y la protección frente al ***OOM killer***. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Un proceso servidor de PostgreSQL asigna y libera memoria constantemente: árboles de análisis, planes, tuplas intermedias, tablas *hash*, ordenaciones, cachés del catálogo. Gestionar todo eso con `malloc`/`free` individuales sería propenso a **fugas** (memoria que nunca se libera) y muy costoso de depurar, sobre todo porque un error puede interrumpir la ejecución en cualquier punto.

PostgreSQL resuelve el problema con los **contextos de memoria**: toda asignación pertenece a un contexto, los contextos forman un **árbol**, y cuando termina la tarea asociada (una tupla, una consulta, una transacción) se **libera el contexto entero** de una vez. Este diseño:

- elimina la mayoría de las fugas (lo que no se libera explícitamente se libera con su contexto);
- hace que la gestión de errores sea sencilla (al abortar, se liberan los contextos de la transacción);
- permite **ver** en qué se usa la memoria de un proceso, contexto a contexto.

Para el DBA, entender los contextos es la clave para diagnosticar procesos que consumen mucha más memoria de la esperada.

---

## 2. Fundamentos y conceptos

### 2.1. El modelo

| Concepto | Detalle |
| --- | --- |
| **`palloc(tamaño)`** | Asigna memoria en el **contexto actual** (`CurrentMemoryContext`) |
| `pfree(ptr)` | Libera una asignación concreta (opcional en la mayoría del código) |
| `MemoryContextSwitchTo(ctx)` | Cambia el contexto actual |
| **`MemoryContextReset(ctx)`** | Libera todo lo asignado en el contexto (y elimina sus hijos), conservándolo para reutilizarlo |
| **`MemoryContextDelete(ctx)`** | Libera y elimina el contexto y sus descendientes |
| Árbol | Cada contexto tiene un padre; borrar o reiniciar un contexto afecta a todos sus descendientes |
| Bloques | Cada contexto obtiene memoria del SO en **bloques** (con `malloc`) y reparte **trozos** (*chunks*) dentro de ellos |

### 2.2. Contextos principales

| Contexto | Vida | Contenido |
| --- | --- | --- |
| **`TopMemoryContext`** | Todo el proceso | Raíz del árbol; estructuras permanentes |
| **`CacheMemoryContext`** | Todo el proceso | **Cachés del catálogo** (`relcache`, `catcache`), planes cacheados; crece con el número de objetos accedidos |
| `MessageContext` | Un mensaje del protocolo | Texto de la consulta, árbol de análisis, plan (en el protocolo simple) |
| **`TopTransactionContext`** | Transacción de nivel superior | Estado de la transacción |
| `CurTransactionContext` | Transacción o subtransacción actual | Datos de la (sub)transacción |
| `PortalContext` / contextos de *portal* | Un *portal* (consulta o cursor) | Estado del *portal*; los cursores `WITH HOLD` sobreviven a la transacción |
| **`ExecutorState`** | Una ejecución | Estado de los nodos del plan, tablas *hash*, ordenaciones, tuplas intermedias |
| `ExprContext` (por tupla) | Una tupla | Resultados de expresiones; se reinicia en cada tupla |
| `ErrorContext` | Permanente, reservado | Memoria para poder informar de errores incluso sin memoria disponible |
| `CachedPlan`, `CachedPlanSource` | Mientras exista la sentencia preparada | Planes de sentencias preparadas y de PL/pgSQL |
| Contextos de PL/pgSQL | Función | Estado de las funciones compiladas (cacheadas por sesión) |
| `TupleSort`, `HashTableContext`, `HashBatchContext`... | Operación | Ordenaciones y *hash* |

### 2.3. Tipos de asignador

| Asignador | Diseño | Uso |
| --- | --- | --- |
| **`AllocSet`** | Trozos de tamaños potencia de dos con listas de libres por tamaño; trozos grandes en bloques propios | Uso general (la mayoría de contextos) |
| **`Generation`** (11+) | Trozos asignados y liberados aproximadamente en orden (FIFO) | Búferes de reordenación de la decodificación lógica, tuplas de ciertos nodos |
| **`Slab`** (10+) | Trozos de tamaño fijo | Estructuras de tamaño constante |
| **`Bump`** (17+) | Solo asigna (sin `pfree` individual ni cabecera por trozo), liberación por reinicio | Ordenaciones (*tuplesort*): menos sobrecoste por tupla |

### 2.4. Contextos y `work_mem`

| Aspecto | Detalle |
| --- | --- |
| `work_mem` | Límite que cada **nodo** de ordenación o *hash* respeta **controlando su propio uso**: al superarlo, vuelca a disco (archivos temporales) ([S15D2](S15D2_MEMORIA.md), sección 2.5) |
| `hash_mem_multiplier` (13+, 2.0 por defecto) | Las operaciones *hash* pueden usar `work_mem × hash_mem_multiplier` |
| No es un límite del proceso | Una consulta con 10 nodos de ordenación/*hash* y 4 trabajadores paralelos puede usar 10 × 5 × `work_mem` (o más con *hash*) |
| Lo que `work_mem` **no** limita | Cachés del catálogo, planes cacheados, estado de PL/pgSQL, listas enormes de valores en la consulta, expresiones que construyen valores grandes, la propia tabla *hash* en ciertas situaciones (estimaciones erróneas en versiones antiguas) |
| `maintenance_work_mem`, `autovacuum_work_mem` | `CREATE INDEX`, `VACUUM`, `ALTER TABLE ADD FOREIGN KEY` |
| `logical_decoding_work_mem` | Decodificación lógica antes de volcar a disco |

### 2.5. Memoria compartida dinámica (DSM y DSA)

| Mecanismo | Uso |
| --- | --- |
| **DSM** (*dynamic shared memory*) | Segmentos creados durante la ejecución para compartir datos entre el líder y los trabajadores de una consulta paralela (estado, colas de tuplas, tablas *hash* paralelas) |
| **DSA** (*dynamic shared areas*) | Asignador sobre DSM (usado, por ejemplo, por el *hash join* paralelo y por las estadísticas acumuladas) |
| Parámetros | `dynamic_shared_memory_type` (`posix` en Linux, en `/dev/shm`), `min_dynamic_shared_memory` (reserva al arrancar) |
| Problema típico | `/dev/shm` pequeño (contenedores Docker con 64 MB por defecto) → `could not resize shared memory segment ... No space left on device` en consultas paralelas |

---

## 3. Arquitectura y componentes

### 3.1. Observación

| Herramienta | Alcance | Columnas / contenido |
| --- | --- | --- |
| **`pg_backend_memory_contexts`** (14+) | Contextos de la **propia** sesión | `name`, `ident`, `parent`, `level`, `total_bytes`, `total_nblocks`, `free_bytes`, `free_chunks`, `used_bytes`; en la 18 se añaden el **tipo** de contexto y la **ruta** en el árbol (y cambian algunas columnas: confirmar en la versión) |
| **`pg_log_backend_memory_contexts(pid)`** (14+) | **Otro** proceso (servidor o auxiliar) | Escribe el árbol en el registro del servidor con nivel `LOG`; requiere superusuario o permiso concedido sobre la función |
| Mensaje de falta de memoria | Automático | Al fallar una asignación, PostgreSQL escribe en el registro el árbol de contextos y el error `out of memory` con `DETAIL: Failed on request of size N in memory context "X"` |

### 3.2. Memoria del proceso vista desde el sistema operativo

| Medida | Significado | Trampa |
| --- | --- | --- |
| **RSS** (*Resident Set Size*) | Páginas residentes del proceso, **incluidas** las de memoria compartida que ha tocado | Sumar el RSS de todos los procesos cuenta `shared_buffers` muchas veces |
| **PSS** (*Proportional Set Size*) | Reparte la memoria compartida entre los procesos que la usan | Más realista para sumar (`/proc/<pid>/smaps_rollup`, `smem`) |
| Memoria privada (anónima) | Lo asignado por `malloc` (contextos) | La que importa para el consumo propio del proceso |
| `VmSwap` | Memoria del proceso en el intercambio | Señal de presión de memoria |
| Memoria liberada por los contextos | Puede quedar en el asignador de la biblioteca C (`glibc`) sin devolverse al SO | El RSS no baja aunque PostgreSQL haya liberado los contextos; termina al cerrar la conexión |

Por eso, un proceso de larga duración que en algún momento usó mucha memoria puede mantener un RSS alto: los *pools* con **vida máxima** de las conexiones ([S22D4](S22D4_CONEXIONES.md)) lo mitigan.

### 3.3. Patrones de consumo excesivo

| Patrón | Contexto implicado | Causa | Solución |
| --- | --- | --- | --- |
| Conexiones de larga duración en bases con muchísimos objetos | `CacheMemoryContext` | Cachés de catálogo de miles de tablas/particiones/funciones | Vida máxima en el *pool*; revisar el número de particiones |
| Muchas sentencias preparadas por conexión | `CachedPlan*` | ORM que prepara miles de sentencias distintas | Limitar la caché de sentencias del controlador |
| PL/pgSQL con muchas funciones | Contextos de PL/pgSQL | Funciones compiladas por sesión | Normal; considerar la vida de las conexiones |
| Consulta con muchos nodos *hash*/ordenación y paralelismo | `ExecutorState`, `HashTableContext` | `work_mem` × nodos × procesos | Revisar `work_mem` por rol, el plan |
| Estimaciones muy bajas en un *hash* | `HashTableContext` | Más filas de las previstas | Estadísticas; en versiones recientes, el *hash* respeta mejor el límite |
| Listas enormes en `IN (...)` o arrays | `MessageContext`, `ExecutorState` | Consultas generadas con decenas de miles de valores | Tablas temporales o arrays con `= ANY` en lotes |
| Funciones que acumulan resultados (`array_agg`, `string_agg`) sobre millones de filas | `ExecutorState` | Valores enormes en memoria | Revisar la consulta |
| Fuga real (error de una extensión o de PostgreSQL) | Un contexto que crece sin parar | Defecto del código | Volcar los contextos, identificar la extensión, actualizar |

---

## 4. Funcionamiento interno

### 4.1. Ciclo de contextos durante una consulta

```text
TopMemoryContext
 ├─ CacheMemoryContext (permanente: relcache, catcache)
 ├─ MessageContext ──── reiniciado al recibir cada mensaje (texto, árbol, plan)
 ├─ TopTransactionContext ── creado/reiniciado por transacción
 │    └─ CurTransactionContext
 └─ PortalContext
      └─ ExecutorState ── creado en ExecutorStart, eliminado en ExecutorEnd
           ├─ ExprContext ── reiniciado en cada tupla
           ├─ HashTableContext / HashBatchContext ── por nodo hash
           └─ TupleSort main ── por nodo de ordenación
```

Al terminar la consulta se elimina `ExecutorState` con todo lo que contiene; al terminar la transacción, sus contextos; al llegar el siguiente mensaje, `MessageContext` se reinicia. Lo que **permanece** entre consultas son las cachés (`CacheMemoryContext`), los planes preparados y el estado de las funciones: esa es la memoria que crece en las conexiones largas.

### 4.2. Qué ocurre cuando falta memoria

| Situación | Comportamiento |
| --- | --- |
| `malloc` falla (con `vm.overcommit_memory = 2` o límites del contenedor) | PostgreSQL lanza un **error** (`out of memory`): se aborta la transacción de esa sesión, se vuelcan los contextos en el registro y la sesión sigue viva |
| El núcleo concede memoria que no tiene (sobrecompromiso, `overcommit_memory = 0`) y luego se agota | El ***OOM killer*** mata un proceso (normalmente el que más usa): si es un proceso servidor, el *postmaster* lo interpreta como una caída y **reinicia todas las sesiones** con recuperación ([S27D5](S27D5_BACKEND_PROCESSES.md)) |
| Recomendación en servidores dedicados | `vm.overcommit_memory = 2` con `vm.overcommit_ratio` adecuado (o `vm.overcommit_kbytes`), y proteger al *postmaster* (`oom_score_adj = -1000` mediante el servicio de `systemd`, con los hijos restaurando el valor normal mediante `PG_OOM_ADJUST_FILE`/`PG_OOM_ADJUST_VALUE`) ([S24D5](S24D5_LOGS.md), ejemplo 6.6) |
| Contenedores (cgroups) | El límite de memoria del contenedor actúa como un *OOM killer* propio: dimensionar `shared_buffers` + `work_mem` × concurrencia + cachés por debajo del límite |

---

## 5. Conceptos técnicos importantes

### 5.1. Método para investigar un proceso con mucha memoria

| Paso | Herramienta |
| --- | --- |
| 1. Identificar el proceso | `top`/`ps` (RSS), mejor PSS o memoria anónima (`/proc/<pid>/smaps_rollup`) |
| 2. Relacionarlo con la sesión | `pg_stat_activity` (`pid`, usuario, aplicación, consulta, duración de la conexión) |
| 3. Volcar sus contextos | `pg_log_backend_memory_contexts(pid)` |
| 4. Localizar el contexto grande | En el registro: `CacheMemoryContext` (cachés), `ExecutorState`/`HashTableContext` (consulta en curso), `CachedPlan` (sentencias preparadas), contextos de extensiones |
| 5. Actuar | Según el patrón (§3.3): consulta, configuración por rol, vida de las conexiones, extensión |

### 5.2. Gestión de memoria privada: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 31) |
| --- | --- | --- |
| Estructura | Contextos jerárquicos por proceso | PGA con *heaps* y subheaps por proceso |
| Límite de operaciones | `work_mem` por nodo | Áreas de trabajo gestionadas por `PGA_AGGREGATE_TARGET` (automático global) |
| Límite total | No nativo por proceso (SO, cgroups) | `PGA_AGGREGATE_LIMIT` (termina o aborta sesiones al superarlo) |
| Observación | `pg_backend_memory_contexts`, volcado al registro | `V$PROCESS_MEMORY`, `V$PROCESS_MEMORY_DETAIL`, `V$PGASTAT` |
| Planes cacheados | En la memoria privada de cada sesión | En la *library cache* compartida |

---

## 6. Ejemplos ilustrativos

### 6.1. Contextos de la propia sesión

```sql
SELECT name, ident, level, pg_size_pretty(total_bytes) AS total, pg_size_pretty(used_bytes) AS usado
FROM   pg_backend_memory_contexts
ORDER  BY total_bytes DESC LIMIT 10;
```

```text
          name           |      ident        | level |  total  | usado
-------------------------+-------------------+-------+---------+--------
 CacheMemoryContext      |                   |     1 | 8192 kB | 7010 kB
 TopMemoryContext        |                   |     0 | 144 kB  | 120 kB
 index info              | pedidos_pkey      |     2 | 2048 bytes | 1424 bytes
 MessageContext          |                   |     1 | 64 kB   | 21 kB
 ...
```

### 6.2. Volcar los contextos de otra sesión

```sql
SELECT pid, usename, application_name, now() - backend_start AS conectada_desde
FROM   pg_stat_activity WHERE backend_type = 'client backend' ORDER BY backend_start LIMIT 5;

SELECT pg_log_backend_memory_contexts(48211);
```

```text
LOG:  logging memory contexts of PID 48211
LOG:  level: 0; TopMemoryContext: 1201776 total in 9 blocks; 30344 free (14 chunks); 1171432 used
LOG:  level: 1; CacheMemoryContext: 412090368 total in 62 blocks; 2103112 free (2 chunks); 409987256 used
LOG:  level: 2; index info: 3072 total in 2 blocks; 1056 free (1 chunks); 2016 used: eventos_2024_03_pkey
...
LOG:  Grand total: 431220736 bytes in 51022 blocks; 4120330 free (8012 chunks); 427100406 used
```

Lectura: 410 MB en `CacheMemoryContext` en una conexión de varios días que ha accedido a miles de particiones: las cachés del catálogo. Solución: vida máxima de las conexiones en el *pool* y revisar si tantas particiones son necesarias.

### 6.3. Error de falta de memoria en el registro

```text
TopMemoryContext: 97664 total in 5 blocks; ...
  ExecutorState: 3221225472 total in 410 blocks; ...
    HashTableContext: 3112004216 total in 380 blocks; ...
ERROR:  out of memory
DETAIL:  Failed on request of size 8388608 in memory context "HashBatchContext".
STATEMENT:  SELECT ... FROM pedidos p JOIN lineas l ON ...
```

Una tabla *hash* de 3 GB: estimación de filas muy inferior a la real o `work_mem × hash_mem_multiplier` elevado para esa sesión.

### 6.4. PSS frente a RSS

```bash
# RSS (cuenta la memoria compartida tocada) frente a PSS (la reparte)
for p in $(pgrep -u postgres postgres | head -5); do
  printf "%s " "$p"; grep -E '^(Rss|Pss|Anonymous):' /proc/$p/smaps_rollup | awk '{printf "%s %s kB  ", $1, $2}'; echo
done
```

### 6.5. `/dev/shm` en contenedores

```bash
df -h /dev/shm        # 64M en un contenedor por defecto
# docker run --shm-size=1g ...   o en Kubernetes un volumen emptyDir con medium: Memory
```

### 6.6. Protección frente al *OOM killer* con `systemd`

```ini
# /etc/systemd/system/postgresql-17.service.d/oom.conf
[Service]
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0
```

El *postmaster* queda protegido; sus hijos restauran el valor normal, de modo que, si el núcleo debe matar algo, mate un proceso servidor (que provoca un reinicio de sesiones) en lugar del *postmaster* (que dejaría el clúster detenido). Lo preferible es evitar el sobrecompromiso con `vm.overcommit_memory = 2`.

---

## 7. Enfoque profesional DBA

- **Entender el árbol de contextos** y qué memoria permanece entre consultas (cachés, planes, funciones) y cuál se libera.
- **Interpretar `work_mem`** como límite por nodo y no por proceso, y estimar el peor caso con el paralelismo.
- **Investigar los procesos con mucha memoria** con un método: PSS, sesión, volcado de contextos, patrón, acción.
- **Medir la memoria correctamente** en el SO (PSS, memoria anónima) sin contar la compartida varias veces.
- **Proteger el servidor** del *OOM killer* (sobrecompromiso, `oom_score_adj`) y dimensionar `/dev/shm` y los límites de los contenedores.
- **Limitar la vida** de las conexiones para contener el crecimiento de las cachés.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Sumar RSS de todos los procesos | Sobrestimar el consumo | PSS |
| `work_mem` alto global | Picos de memoria con concurrencia | Por rol u operación |
| `vm.overcommit_memory = 0` en servidores dedicados | *OOM killer* y reinicio de todas las sesiones | Modo 2 y protección del *postmaster* |
| Contenedores con límites estrictos | Terminación del contenedor | Dimensionar con margen |
| `/dev/shm` pequeño | Fallos en consultas paralelas | Ampliarlo |
| Conexiones permanentes con miles de particiones | Cachés de cientos de MB por conexión | Vida máxima, diseño |
| Extensiones con fugas | Crecimiento continuo de un contexto | Volcar, identificar y actualizar |
| `pg_log_backend_memory_contexts` en bucle | Registro voluminoso | Uso puntual |

---

## 9. Resumen conceptual

- Cada proceso gestiona su memoria privada con **contextos** jerárquicos: `palloc` asigna en el contexto actual y el contexto se **reinicia o elimina** entero al terminar su tarea, lo que evita fugas y simplifica los errores.
- Los contextos principales son `TopMemoryContext`, **`CacheMemoryContext`** (cachés de catálogo, permanentes), `MessageContext`, los **de transacción**, los de ***portal***, **`ExecutorState`** (ejecución, *hash*, ordenaciones) y los **por tupla**.
- Los asignadores **`AllocSet`**, **`Generation`**, **`Slab`** y **`Bump`** (17) se adaptan a distintos patrones de uso.
- **`work_mem`** limita cada nodo, no el proceso; las cachés, los planes preparados y ciertas construcciones no están limitados.
- Las consultas paralelas usan **memoria compartida dinámica** (DSM/DSA, `/dev/shm`).
- Se observa con **`pg_backend_memory_contexts`**, **`pg_log_backend_memory_contexts`** y los volcados por falta de memoria; en el SO, con **PSS** y memoria anónima.
- El sobrecompromiso del núcleo puede provocar el ***OOM killer*** y el reinicio de todas las sesiones: se previene con `vm.overcommit_memory = 2` y protegiendo al *postmaster*.

---

## Referencias y documentación oficial

- [PostgreSQL — código fuente: `src/backend/utils/mmgr/README` (contextos de memoria)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/utils/mmgr/README)
- [PostgreSQL 17 — `pg_backend_memory_contexts`](https://www.postgresql.org/docs/17/view-pg-backend-memory-contexts.html)
- [PostgreSQL 17 — Server Signaling Functions (`pg_log_backend_memory_contexts`)](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [PostgreSQL 17 — Resource Consumption: Memory (`work_mem`, `hash_mem_multiplier`, `dynamic_shared_memory_type`)](https://www.postgresql.org/docs/17/runtime-config-resource.html)
- [PostgreSQL 17 — Managing Kernel Resources: Linux Memory Overcommit](https://www.postgresql.org/docs/17/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT)

# Memoria y CPU en Linux

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia cómo Linux gestiona la **memoria** y la **CPU** y cómo dimensionar, configurar y observar ambos recursos en un servidor de bases de datos. En memoria: memoria virtual y física, cómo interpretar `free` y `/proc/meminfo`, la contabilidad de la memoria compartida por proceso (RSS, PSS), la caché de páginas y su recuperación, el **intercambio** (*swap*), la sobreasignación y el OOM killer, las **páginas enormes** (cálculo y configuración para PostgreSQL y Oracle), **NUMA**, y el **presupuesto de memoria** de cada motor. En CPU: núcleos, hilos y sockets, el planificador, la carga, los componentes del uso de CPU (`us`, `sy`, `wa`, `st`), la cola de ejecución, los cambios de contexto, la frecuencia y los estados de energía, la virtualización, el paralelismo de las bases de datos y las implicaciones de **licenciamiento** en Oracle. Termina con una metodología para distinguir problemas de CPU, memoria y E/S. Los fundamentos del kernel, la sobreasignación, el OOM killer y las páginas enormes se introdujeron en [S9D1](S9D1_LINUX_KERNEL.md); los procesos y cgroups, en [S9D2](S9D2_PROCESOS_SERVICIOS.md); la E/S, en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md). Las estructuras de memoria de cada motor (shared buffers, SGA, PGA) se estudiaron en [S3D4](S3D4_PROCESOS_MEMORIA.md). Versiones de referencia: kernels 5.x/6.x de las distribuciones empresariales actuales, PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

La **memoria** y la **CPU** son, junto con la E/S, los recursos que determinan el rendimiento de una base de datos:

- La **memoria** decide cuántos datos pueden servirse sin ir al disco (cachés de la base y del sistema operativo), cuánta memoria de trabajo tienen las ordenaciones y los joins, y cuántas conexiones pueden atenderse a la vez. Una mala configuración de memoria produce lentitud (lecturas de disco, operaciones que se desbordan a archivos temporales, intercambio) o caídas (OOM killer).
- La **CPU** ejecuta todo el trabajo de la base: análisis y optimización de sentencias, evaluación de expresiones, comparación y ordenación de filas, compresión, cifrado, gestión de bloqueos. Cuando se satura, todas las operaciones se ralentizan; cuando una parte significativa se gasta en el kernel, hay un problema de configuración o de diseño.

Para un DBA, entender cómo Linux gestiona estos recursos es necesario para:

- **Dimensionar** correctamente la memoria de la base (shared buffers, SGA, PGA, memoria de trabajo) sin quitársela al sistema operativo ni provocar el OOM killer.
- **Configurar** páginas enormes, desactivar las transparentes, decidir sobre NUMA y el intercambio.
- **Interpretar** correctamente las métricas: un servidor con "poca memoria libre" puede estar perfectamente sano, y una "carga alta" puede ser un problema de disco y no de CPU.
- **Diagnosticar** rápidamente si un problema de rendimiento es de CPU, de memoria o de E/S, antes de buscar su causa en la base.
- En Oracle, entender cómo el número de CPU afecta al **licenciamiento**, que es uno de los mayores costos del sistema.

---

## 2. Fundamentos y conceptos: memoria

### 2.1. Memoria virtual y memoria física

Cada proceso ve un **espacio de direcciones virtual** propio. El kernel traduce las direcciones virtuales a **memoria física** (RAM) mediante las **tablas de páginas**, en unidades llamadas **páginas** (4 KB por defecto en x86-64).

- La memoria virtual de un proceso incluye su código, sus bibliotecas, su pila, su memoria dinámica (*heap*), los archivos mapeados y la memoria compartida que mapea.
- Las páginas se asignan físicamente **cuando se usan por primera vez** (*demand paging*), no cuando se reservan: un proceso puede reservar 10 GB y usar físicamente solo 100 MB.
- Varias páginas virtuales de distintos procesos pueden corresponder a la **misma página física**: así funcionan la memoria compartida, las bibliotecas compartidas y la copia en escritura tras `fork`.

### 2.2. Tipos de uso de la memoria física

| Categoría | Contenido | Se puede recuperar |
| --- | --- | --- |
| **Memoria anónima** (*anonymous*) | Memoria de los procesos que no corresponde a archivos: *heap*, pila, memoria de trabajo de la base | Solo enviándola al **intercambio** |
| **Memoria compartida** (*shmem*) | Segmentos de memoria compartida (`shared_buffers`, SGA) y `tmpfs` | Solo enviándola al intercambio (o bloqueada en páginas enormes) |
| **Caché de páginas** (*page cache*) | Contenido de archivos leídos o escritos | **Sí**: las páginas limpias se descartan; las sucias se escriben primero |
| **Búferes** | Metadatos de los sistemas de archivos y bloques | Sí |
| **Memoria del kernel** | Estructuras del kernel (*slab*), tablas de páginas, pilas del kernel | Parcialmente (cachés del *slab*) |
| **Páginas enormes reservadas** | Reservadas con `vm.nr_hugepages` | No: quedan reservadas aunque no se usen |

### 2.3. Interpretar `free` y `/proc/meminfo`

```text
$ free -g
               total        used        free      shared  buff/cache   available
Mem:             251          86           4          48          160         112
Swap:              7            0            7
```

| Columna | Significado |
| --- | --- |
| `total` | RAM física |
| `used` | Memoria usada (calculada como total − free − buff/cache) |
| **`free`** | Memoria **completamente sin usar** |
| `shared` | Memoria compartida (`Shmem`: incluye la memoria compartida de la base y `tmpfs`) |
| `buff/cache` | Búferes y **caché de páginas** (incluye la memoria compartida) |
| **`available`** | **Estimación** de la memoria disponible para nuevas cargas sin intercambiar: memoria libre + la parte recuperable de la caché |

El error más frecuente es mirar `free`: en un servidor sano, la memoria libre es **baja**, porque Linux usa toda la memoria que no necesitan los procesos como **caché de archivos**. La métrica relevante es **`available`**. "Linux se come mi memoria" es, en la mayoría de los casos, la caché de páginas haciendo su trabajo.

Campos útiles de `/proc/meminfo`:

| Campo | Significado |
| --- | --- |
| `MemAvailable` | La misma estimación que `available` |
| `Cached` | Caché de páginas (incluye `Shmem`) |
| **`Shmem`** | Memoria compartida (incluye la de la base si usa `mmap` o `/dev/shm`) |
| `AnonPages` | Memoria anónima de los procesos |
| **`Dirty`**, `Writeback` | Páginas modificadas pendientes de escribir y en escritura |
| **`PageTables`** | Memoria ocupada por las tablas de páginas (crece mucho con muchos procesos que mapean memoria compartida grande sin páginas enormes) |
| **`HugePages_Total`**, `HugePages_Free`, `HugePages_Rsvd`, `Hugepagesize` | Páginas enormes reservadas, libres, comprometidas y su tamaño |
| `AnonHugePages` | Memoria en páginas enormes **transparentes** (debería ser 0 si THP está desactivado) |
| **`Committed_AS`**, **`CommitLimit`** | Memoria comprometida por todos los procesos y límite (relevante con `vm.overcommit_memory = 2`) |
| `SwapTotal`, `SwapFree`, `SwapCached` | Intercambio |

### 2.4. Memoria por proceso: VSZ, RSS y PSS

| Medida | Significado | Problema para las bases de datos |
| --- | --- | --- |
| **VSZ** (*virtual size*) | Tamaño del espacio virtual del proceso | Incluye toda la memoria compartida mapeada, aunque no se use: no indica consumo real |
| **RSS** (*resident set size*) | Páginas del proceso que están en RAM | **Cuenta la memoria compartida que el proceso ha tocado**: cada backend de PostgreSQL o proceso de Oracle que ha leído muchos bloques de la caché compartida aparece con un RSS enorme, aunque esa memoria es **la misma** para todos |
| **PSS** (*proportional set size*) | RSS con la memoria compartida **repartida** entre los procesos que la usan | Medida más fiel del consumo de cada proceso (`smem`, `/proc/<PID>/smaps_rollup`) |
| **USS** (*unique set size*) | Memoria exclusiva del proceso | Lo que se liberaría al terminar el proceso |

Sumar el RSS de todos los procesos de la base **sobrestima** enormemente su consumo: con 300 backends que han tocado 30 GB de `shared_buffers`, la suma de RSS puede superar 9 TB en un servidor de 256 GB. Para saber cuánto consume realmente la memoria **privada** de cada proceso (memoria de trabajo, cachés locales), se usan USS o PSS, o la memoria anónima del proceso (`RssAnon` en `/proc/<PID>/status`).

### 2.5. Recuperación de memoria e intercambio

Cuando la memoria libre baja de ciertos umbrales (*watermarks*), el kernel **recupera** memoria:

1. El hilo del kernel **`kswapd`** recupera memoria en segundo plano: descarta páginas limpias de la caché, escribe páginas sucias, y envía memoria anónima al **intercambio**.
2. Si la presión es alta y `kswapd` no llega a tiempo, los procesos que piden memoria hacen **recuperación directa** (*direct reclaim*): se detienen hasta liberar memoria, lo que provoca **picos de latencia** en la base.
3. Si no queda nada recuperable, interviene el **OOM killer** ([S9D1](S9D1_LINUX_KERNEL.md), sección 3.4).

El **intercambio** (*swap*) es espacio en disco donde el kernel guarda páginas anónimas poco usadas para liberar RAM. Para una base de datos:

- Que la memoria de la base (cachés, memoria de trabajo) se intercambie es **muy perjudicial**: un acceso a un bloque "en memoria" se convierte en una lectura de disco, impredecible y lenta.
- Tener **algo** de intercambio puede evitar caídas por el OOM killer ante picos puntuales, a costa de lentitud.
- El parámetro **`vm.swappiness`** (0–200; 60 por defecto) indica la preferencia del kernel por intercambiar memoria anónima frente a descartar caché de páginas. En servidores de bases de datos se usan valores **bajos** (1–10).
- La actividad de intercambio se observa en `vmstat` (columnas **`si`** y **`so`**, páginas que entran y salen del intercambio por segundo): valores sostenidos distintos de cero indican **falta de memoria**.

### 2.6. Páginas enormes: cálculo y configuración

Las **páginas enormes** ([S9D1](S9D1_LINUX_KERNEL.md), sección 4.5) reducen el tamaño de las tablas de páginas y los fallos del TLB, y además **no se intercambian**. Son especialmente importantes cuando hay una memoria compartida grande y muchos procesos.

Ejemplo del efecto en las tablas de páginas (cálculo aproximado, sin páginas enormes):

```text
SGA de 64 GB en páginas de 4 KB  → 16 777 216 páginas
Cada entrada de tabla de páginas ≈ 8 bytes → 128 MB de tablas de páginas por proceso que mapee toda la SGA
500 procesos que han tocado toda la SGA → hasta ~64 GB de tablas de páginas
```

Con páginas de 2 MB, la misma SGA son 32 768 páginas: unos 256 KB de tablas por proceso.

Cálculo del número de páginas enormes necesarias:

| Motor | Cálculo |
| --- | --- |
| **PostgreSQL** (15+) | `SHOW shared_memory_size_in_huge_pages;` (o `postgres -D ... -C shared_memory_size_in_huge_pages` con la instancia detenida) da el número exacto para la configuración actual |
| **Oracle** | Suma del tamaño de las SGA de todas las instancias del servidor dividida por el tamaño de página (2 MB), más un pequeño margen. Oracle Support proporciona un script (`hugepages_settings.sh`) que lo calcula a partir de los segmentos de memoria compartida de las instancias en ejecución. Desde 19c, el *alert log* informa al arrancar de las páginas enormes necesarias y usadas |

Configuración:

| Elemento | PostgreSQL | Oracle |
| --- | --- | --- |
| Reserva en el kernel | `vm.nr_hugepages` | `vm.nr_hugepages` |
| Límite de memoria bloqueada | No necesario (usa `mmap` con `MAP_HUGETLB`) | `memlock` en `limits.conf` y `LimitMEMLOCK` en `systemd` ([S9D1](S9D1_LINUX_KERNEL.md), sección 2.8) |
| Parámetro de la base | `huge_pages = try` (por defecto) \| `on` \| `off` | `USE_LARGE_PAGES = TRUE` (por defecto) \| `ONLY` \| `FALSE` \| `AUTO` |
| Comportamiento si no hay suficientes | `try`: arranca sin páginas enormes (con un mensaje); `on`: **no arranca** | `TRUE`: usa las disponibles y el resto en páginas normales; `ONLY`: **no arranca** |
| Incompatibilidades | — | **AMM** (`MEMORY_TARGET`) no puede usar páginas enormes |

Usar `on` (PostgreSQL) u `ONLY` (Oracle) en producción garantiza que la instancia **no** arranque silenciosamente sin páginas enormes tras un cambio de configuración: es preferible un fallo visible a un rendimiento degradado sin aviso.

Las páginas enormes reservadas quedan **inutilizables para cualquier otra cosa** aunque la base no las use: reservar de más desperdicia memoria. Y deben recalcularse al cambiar el tamaño de la memoria compartida de la base.

### 2.7. NUMA

En servidores con **varios sockets** (y en algunos procesadores modernos con varios nodos por socket), la memoria está dividida en **nodos NUMA**: cada procesador accede más rápido a "su" memoria local que a la de otro nodo.

- `numactl --hardware` y `lscpu` muestran los nodos, sus CPU y su memoria.
- El kernel intenta asignar la memoria de un proceso en el nodo donde se ejecuta y, con el **balanceo NUMA automático** (`kernel.numa_balancing = 1`), mueve páginas y procesos para mejorar la localidad.
- Para bases de datos con una **memoria compartida grande** usada por procesos que se ejecutan en todos los nodos, la "localidad" no tiene sentido (todos acceden a toda la memoria), y el balanceo automático puede generar trabajo extra.
- **`vm.zone_reclaim_mode`** debe ser **0** en servidores de bases de datos: con valores distintos, el kernel prefiere recuperar memoria (descartar caché) en el nodo local antes que usar memoria libre de otro nodo, lo que provoca lecturas de disco innecesarias.

Prácticas habituales: dejar la memoria compartida **repartida** entre nodos (*interleave*), mantener `zone_reclaim_mode = 0`, y en algunos casos desactivar el balanceo automático tras medir. Oracle tiene soporte NUMA interno que normalmente no se activa salvo recomendación específica; PostgreSQL 18 añade vistas para observar la distribución NUMA de su memoria compartida (`pg_shmem_allocations_numa`) y funciones relacionadas.

---

## 3. Fundamentos y conceptos: CPU

### 3.1. Sockets, núcleos e hilos

| Concepto | Significado |
| --- | --- |
| **Socket** | Un procesador físico en la placa base |
| **Núcleo** (*core*) | Unidad de ejecución independiente dentro del procesador |
| **Hilo de hardware** (*hardware thread*, SMT, *Hyper-Threading*) | Cada núcleo puede ejecutar dos (o más) hilos, que comparten sus unidades de cálculo |
| **CPU lógica** | Lo que ve el sistema operativo: sockets × núcleos × hilos por núcleo |

```text
$ lscpu
CPU(s):                  64
Thread(s) per core:      2
Core(s) per socket:      16
Socket(s):               2
NUMA node(s):            2
Model name:              Intel(R) Xeon(R) Gold 6338 CPU @ 2.00GHz
```

64 CPU lógicas = 2 sockets × 16 núcleos × 2 hilos. Las dos CPU lógicas de un mismo núcleo **no** valen el doble que un núcleo: comparten recursos, y el beneficio del SMT depende de la carga (típicamente, del orden del 10–30 % más de rendimiento total, no del 100 %).

### 3.2. Componentes del uso de la CPU

Herramientas como `top`, `mpstat` y `vmstat` descomponen el tiempo de CPU en:

| Componente | Significado | Interpretación en un servidor de bases de datos |
| --- | --- | --- |
| **`us`** (*user*) | Ejecución en espacio de usuario | Trabajo de la base: consultas, ordenaciones, expresiones. Alto con consultas pesadas o mal optimizadas |
| `ni` (*nice*) | Usuario con prioridad reducida | Tareas de baja prioridad |
| **`sy`** (*system*) | Ejecución en el kernel | Llamadas al sistema, gestión de memoria, red. Valores altos sostenidos (por ejemplo, > 20–30 %) sugieren problemas: demasiados procesos o conexiones, contención en la gestión de memoria (THP, tablas de páginas), muchas llamadas al sistema |
| **`wa`** (*iowait*) | CPU **ociosa** mientras hay E/S pendiente | **No** es uso de CPU: indica que los procesos esperan al disco. Alto con almacenamiento lento ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md)) |
| `hi`, `si` | Interrupciones de hardware y software | Altos con mucha red o E/S en pocas CPU |
| **`st`** (*steal*) | Tiempo que el **hipervisor** dio a otras máquinas virtuales mientras esta quería CPU | En máquinas virtuales: la máquina virtual no recibe la CPU que tiene asignada. Valores sostenidos indican **sobreasignación** de CPU en el host |
| `id` (*idle*) | CPU sin trabajo | — |

### 3.3. Carga, cola de ejecución y saturación

- La **cola de ejecución** (*run queue*) es el número de tareas listas para ejecutarse (estado `R`) esperando CPU. Se ve en la columna **`r`** de `vmstat`.
- Si la cola es **mayor que el número de CPU** de forma sostenida, hay **saturación**: los procesos esperan CPU.
- La **carga del sistema** (*load average*) en Linux incluye las tareas en `R` **y** en `D` (esperando E/S; [S9D2](S9D2_PROCESOS_SERVICIOS.md), sección 3.3): una carga alta con CPU ociosa y mucho `wa` es un problema de E/S, no de CPU.

| Situación | Síntomas | Problema |
| --- | --- | --- |
| `us` alto, `r` > número de CPU | CPU saturada por trabajo de usuario | Consultas costosas, falta de índices, demasiada concurrencia |
| `sy` alto | Mucho tiempo en el kernel | Demasiados procesos o conexiones, THP, falta de páginas enormes, llamadas al sistema excesivas |
| `wa` alto, carga alta, `id` alto | CPU esperando E/S | Almacenamiento lento o saturado |
| `st` alto | CPU robada por el hipervisor | Sobreasignación en la virtualización |
| `si`/`so` > 0 sostenido | Intercambio activo | Falta de memoria |

### 3.4. Cambios de contexto e interrupciones

Un **cambio de contexto** (*context switch*) ocurre cuando el planificador saca un proceso de la CPU para ejecutar otro. Tiene un costo (guardar y restaurar el estado, pérdida de eficacia de las cachés de la CPU).

- **Voluntarios:** el proceso se bloquea (espera E/S, un bloqueo, la red). Normales en una base de datos.
- **Involuntarios:** el planificador lo interrumpe porque agotó su tiempo o porque hay otro proceso con más prioridad. Muchos involuntarios indican **competencia por la CPU**.

`vmstat` (columna `cs`) muestra los cambios de contexto por segundo del sistema; `pidstat -w` los muestra por proceso (`cswch/s` voluntarios, `nvcswch/s` involuntarios). Cientos de miles por segundo con miles de conexiones activas son una señal clásica de **demasiados procesos** para las CPU disponibles: la solución es un **pool de conexiones**, no más CPU.

### 3.5. El planificador y la afinidad

- El planificador de Linux (**CFS**, y **EEVDF** desde el kernel 6.6; [S9D1](S9D1_LINUX_KERNEL.md), sección 5.2) reparte la CPU entre las tareas de forma proporcional a su peso (valor *nice*) e intenta mantener a cada tarea en la misma CPU (afinidad de caché) y en el mismo nodo NUMA.
- La **afinidad de CPU** (`taskset`, `CPUAffinity=` en `systemd`, cgroups `cpuset`) permite restringir los procesos a ciertas CPU. Se usa para aislar cargas o, en Oracle, en combinación con mecanismos de licenciamiento; en general, no se recomienda fijar manualmente la afinidad de los procesos de una base de datos sin una razón medida.
- Los **cgroups** permiten limitar la CPU de un servicio (`CPUQuota=`, `CPUWeight=`): con un límite estricto, los procesos de la base pueden ser **estrangulados** (*throttled*) aunque el servidor tenga CPU libre.

### 3.6. Frecuencia y estados de energía

Los procesadores modernos ajustan su **frecuencia** y entran en **estados de ahorro de energía** (*C-states*) cuando están ociosos:

- Con perfiles de ahorro de energía, una CPU puede tardar en "despertar" y en subir su frecuencia ante una petición, añadiendo **latencia** a operaciones cortas (por ejemplo, una transacción OLTP).
- En servidores de bases de datos se suelen usar perfiles de **rendimiento**: el gobernador de frecuencia `performance` y la limitación de los estados profundos.
- La herramienta **`tuned`** aplica perfiles completos (`throughput-performance`, `latency-performance`, y perfiles específicos de bases de datos u Oracle) que ajustan frecuencia, estados de energía, parámetros de memoria y de E/S. `tuned-adm active` muestra el perfil vigente.
- La configuración de energía de la **BIOS/UEFI** del servidor (modo "máximo rendimiento") también influye y debe revisarse con el equipo de infraestructura.

---

## 4. Funcionamiento interno

### 4.1. El presupuesto de memoria de PostgreSQL

La memoria que usa PostgreSQL se compone de:

| Componente | Parámetro | Ámbito | Consideraciones |
| --- | --- | --- | --- |
| **Caché compartida** | `shared_buffers` | Una vez, compartida | Habitualmente ~25 % de la RAM como punto de partida (más alto en algunos casos, raramente más del 40 %), porque el resto sirve como caché de páginas del kernel (doble almacenamiento; [S9D1](S9D1_LINUX_KERNEL.md), sección 3.2) |
| Otras estructuras compartidas | `wal_buffers`, bloqueos, procesos | Una vez | Pequeñas, incluidas en `shared_memory_size` |
| **Memoria de trabajo** | `work_mem` (y `hash_mem_multiplier`) | **Por operación** de ordenación o hash, **por proceso** | Una consulta puede usar varias veces `work_mem` (varias operaciones, procesos paralelos) |
| Mantenimiento | `maintenance_work_mem`, `autovacuum_work_mem` | Por operación de mantenimiento | `VACUUM`, `CREATE INDEX`; multiplicado por los trabajadores de autovacuum |
| Memoria local de cada backend | — | Por conexión | Cachés de catálogo y de planes, del orden de varios MB por conexión, más con muchas tablas o planes |
| **Caché de páginas** del kernel | — (estimada con `effective_cache_size`) | Sistema | La memoria que queda |

Un presupuesto razonable debe cumplir, de forma aproximada:

```text
shared_buffers
+ (conexiones activas × memoria local por conexión)
+ (operaciones simultáneas de ordenación/hash × work_mem × hash_mem_multiplier)
+ (trabajadores de mantenimiento × maintenance_work_mem)
+ memoria del sistema operativo y otros servicios
< RAM total, dejando margen para la caché de páginas
```

El término peligroso es **`work_mem`**: un valor de 256 MB parece razonable para una consulta, pero con 200 conexiones ejecutando consultas con tres operaciones de hash cada una, el máximo teórico supera los 150 GB. Por eso se mantiene un `work_mem` global moderado y se aumenta **por rol o por sesión** para las cargas que lo necesitan ([S5D1](S5D1_JOIN_AVANZADOS.md), sección 4.7).

### 4.2. El presupuesto de memoria de Oracle

| Componente | Parámetros | Consideraciones |
| --- | --- | --- |
| **SGA** | `SGA_TARGET` (ASMM) y `SGA_MAX_SIZE`, o componentes manuales (`DB_CACHE_SIZE`, `SHARED_POOL_SIZE`...) | Compartida; con E/S directa es la caché principal, por lo que suele ser una fracción grande de la RAM. Con páginas enormes |
| **PGA** | `PGA_AGGREGATE_TARGET` (objetivo) y **`PGA_AGGREGATE_LIMIT`** (límite estricto, 12c+) | Memoria privada de los procesos: áreas de trabajo, colecciones PL/SQL, estado de sesión. Si se supera `PGA_AGGREGATE_LIMIT`, Oracle **termina** las sesiones que más consumen (`ORA-04036`) |
| AMM | `MEMORY_TARGET`, `MEMORY_MAX_TARGET` | Gestión automática conjunta de SGA y PGA; **incompatible con las páginas enormes** en Linux, por lo que no se recomienda con SGA grandes |
| Sistema operativo | — | Procesos, caché de páginas (menos relevante con E/S directa), otros servicios |

Una distribución orientativa para un servidor dedicado con E/S directa: SGA en torno al 50–70 % de la RAM, objetivo de PGA en torno al 10–20 %, y el resto para el sistema operativo y márgenes, ajustando según la carga (OLTP con muchas sesiones, o analítica con grandes áreas de trabajo). Los **asesores** de memoria de Oracle (`V$SGA_TARGET_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$MEMORY_TARGET_ADVICE`) estiman el efecto de cambiar cada tamaño.

### 4.3. El OOM killer y la memoria de la base

Las situaciones típicas que acaban en el OOM killer en un servidor de bases de datos:

- **Memoria de trabajo sin control** (`work_mem` alto con muchas conexiones; colecciones PL/SQL enormes con `BULK COLLECT` sin `LIMIT`; [S8D1](S8D1_PLSQL_ORACLE.md)).
- **Demasiadas conexiones**, cada una con su memoria privada.
- **Páginas enormes mal dimensionadas**: reservadas de más (la RAM reservada no está disponible para los procesos) o de menos (la memoria compartida va a páginas normales, aumentando las tablas de páginas).
- Otros procesos en el servidor (agentes de monitoreo, copias de seguridad, aplicaciones) que no se tuvieron en cuenta.
- Límites de memoria de **cgroups** o de contenedores más bajos que la configuración de la base.

Las protecciones ([S9D1](S9D1_LINUX_KERNEL.md), sección 3.4) son el dimensionamiento correcto, `vm.overcommit_memory = 2` en servidores PostgreSQL dedicados, la protección del proceso principal con `oom_score_adj`, `PGA_AGGREGATE_LIMIT` en Oracle, y la vigilancia de `MemAvailable` y del intercambio.

### 4.4. Cómo usa la CPU una base de datos

| Fuente de consumo | Ejemplos | Mitigación |
| --- | --- | --- |
| Ejecución de consultas | Recorridos completos, joins con hash, ordenaciones, agregaciones, funciones por fila | Optimización de consultas, índices, estadísticas |
| Análisis y optimización | *Hard parses* por literales (Oracle), planificación de consultas complejas | Variables de enlace, sentencias preparadas |
| Lógica en el servidor | PL/SQL y PL/pgSQL con bucles, cambios de contexto SQL/PL | SQL por conjuntos, operaciones masivas |
| Concurrencia | Esperas activas en *latches* y *spinlocks*, cambios de contexto con miles de conexiones | Pools de conexiones, reducir la contención |
| Mantenimiento | `VACUUM`, recopilación de estadísticas, reconstrucción de índices | Programación en ventanas, límites de costo |
| Compresión y cifrado | TDE, compresión de tablas, copias comprimidas, TLS | Hardware con aceleración (AES-NI), planificación |
| Kernel | Gestión de memoria sin páginas enormes, THP, muchas llamadas al sistema | Páginas enormes, THP desactivado, pools |

### 4.5. Paralelismo de la base y número de CPU

El número de CPU influye en la configuración del paralelismo de cada motor:

| Motor | Parámetros relacionados con las CPU |
| --- | --- |
| **PostgreSQL** | `max_worker_processes`, `max_parallel_workers` (total de trabajadores paralelos), `max_parallel_workers_per_gather` (por nodo de la consulta), `max_parallel_maintenance_workers`; `autovacuum_max_workers`. Valores coherentes con el número de núcleos y con la concurrencia esperada |
| **Oracle** | **`CPU_COUNT`** (número de CPU que Oracle considera, detectado automáticamente), `PARALLEL_THREADS_PER_CPU`, `PARALLEL_MAX_SERVERS`, `PARALLEL_DEGREE_POLICY`; el **Resource Manager** limita el uso de CPU por grupo de consumidores |

Un paralelismo excesivo en un servidor con muchas sesiones concurrentes **satura** la CPU: diez consultas con ocho trabajadores cada una son ochenta procesos compitiendo por las CPU.

### 4.6. CPU y licenciamiento de Oracle

En Oracle Database Enterprise Edition, la licencia por **procesador** se calcula a partir del número de **núcleos** físicos multiplicado por un **factor de núcleo** (*core factor*) que depende del tipo de procesador (por ejemplo, 0,5 para la mayoría de los procesadores x86). Las consecuencias para el DBA y la organización:

- **Añadir CPU** a un servidor (o mover la base a un servidor con más núcleos) puede aumentar el **costo de las licencias** de forma muy significativa.
- En **virtualización**, Oracle solo reconoce ciertas tecnologías como **particionamiento duro** (*hard partitioning*: por ejemplo, Oracle VM/OLVM con afinidad configurada, o determinadas particiones de hardware). Con otras (como VMware en la política general de Oracle), puede exigirse licenciar **todos los núcleos** del host o del clúster en el que la máquina virtual **podría** ejecutarse. Las condiciones exactas dependen del contrato y de las políticas vigentes, y deben consultarse con el área de licenciamiento.
- **Instance caging** (fijar `CPU_COUNT` y activar un plan del Resource Manager) **limita** cuánta CPU usa una instancia, pero **no** reduce las licencias necesarias: no es particionamiento duro.
- Las **opciones** y *packs* (Diagnostics, Tuning, Partitioning, Advanced Compression...) también se licencian por procesador.
- En **Standard Edition 2**, existen límites de sockets por servidor y de hilos de CPU usados por la instancia.

El DBA debe conocer estas reglas porque las decisiones técnicas (consolidar, virtualizar, añadir núcleos, activar una opción) tienen consecuencias económicas y contractuales. PostgreSQL no tiene costos de licencia, aunque sí puede tenerlos el soporte comercial o los servicios gestionados.

### 4.7. Máquinas virtuales y nube

En entornos virtualizados o en la nube:

- Las **vCPU** suelen corresponder a **hilos** de hardware, no a núcleos completos.
- La **sobreasignación** de CPU en el host (más vCPU asignadas que CPU físicas) aparece en la máquina virtual como tiempo **`st`** (*steal*).
- La **memoria** puede estar sobreasignada en el host (con *ballooning* o intercambio del hipervisor), causando lentitud que la máquina virtual no ve directamente; para bases de datos se recomienda **reservar** la memoria de la máquina virtual.
- Las instancias de la nube tienen tipos con relaciones distintas de CPU, memoria y rendimiento de red y de disco; algunos tipos usan CPU con "créditos" (*burstable*) que, al agotarse, limitan la CPU disponible, lo que los hace inadecuados para bases de datos de producción.
- Las páginas enormes y la configuración del kernel siguen siendo responsabilidad del sistema operativo invitado; en los servicios gestionados (RDS, Cloud SQL, Autonomous Database), las gestiona el proveedor.

---

## 5. Conceptos técnicos importantes

### 5.1. Metodología de diagnóstico: utilización, saturación, errores

Una metodología sencilla y sistemática para no saltar a conclusiones es la **USE** (*Utilization, Saturation, Errors*): para cada recurso, comprobar su utilización, su saturación y sus errores.

| Recurso | Utilización | Saturación | Errores |
| --- | --- | --- | --- |
| **CPU** | `us + sy` en `mpstat`, `top` | Cola de ejecución (`vmstat r` > CPU), cambios de contexto involuntarios, `st` en VM | Errores de hardware en el log del kernel |
| **Memoria** | `MemAvailable`, uso de la caché de páginas | Intercambio (`si`/`so`), recuperación directa, presión (`/proc/pressure/memory`) | OOM killer en el log del kernel; `ORA-04030`/`ORA-04031`/`ORA-04036`; `out of memory` en PostgreSQL |
| **Disco** | Caudal e IOPS (`iostat`) | Latencia (`await`), longitud de cola, procesos en `D`, `wa` | Errores de E/S en el log del kernel |
| **Red** | Caudal (`sar -n DEV`) | Retransmisiones, colas | Errores de interfaz (Semana 10) |

Los kernels modernos ofrecen además **PSI** (*Pressure Stall Information*) en `/proc/pressure/cpu`, `/proc/pressure/memory` y `/proc/pressure/io`: el porcentaje de tiempo en que alguna (o todas) las tareas estuvieron **detenidas** esperando ese recurso. Es una medida directa de saturación.

### 5.2. Herramientas de observación

| Herramienta | Información |
| --- | --- |
| **`vmstat 5`** | Visión general: cola (`r`), bloqueados (`b`), memoria libre y caché, intercambio (`si`, `so`), E/S (`bi`, `bo`), interrupciones y cambios de contexto (`in`, `cs`), CPU (`us`, `sy`, `id`, `wa`, `st`) |
| **`mpstat -P ALL 5`** | Uso por CPU: detecta CPU individuales saturadas (por ejemplo, por interrupciones concentradas) |
| `top` / `htop` | Procesos y uso global; en `top`, la tecla `1` muestra cada CPU |
| **`pidstat -u -r -w 5`** | CPU, memoria y cambios de contexto por proceso |
| `free -h`, `/proc/meminfo` | Memoria |
| `smem`, `/proc/<PID>/smaps_rollup` | PSS y USS por proceso |
| **`sar`** (paquete `sysstat`) | **Histórico** de CPU, memoria, intercambio, E/S y red: imprescindible para saber qué pasó ayer a las 3:00 |
| `numastat`, `numactl --hardware` | Uso de memoria por nodo NUMA |
| `perf top`, `perf record` | Funciones (de la base y del kernel) que consumen CPU |
| `/proc/pressure/*` | Presión de CPU, memoria y E/S |

### 5.3. Señales en la base que apuntan al sistema operativo

| Señal en la base | Posible causa en el sistema |
| --- | --- |
| Todas las esperas crecen a la vez, sin un evento dominante | Saturación de CPU (los procesos esperan CPU, no recursos de la base) |
| En Oracle, el tiempo de CPU de las sesiones es menor que el tiempo transcurrido sin esperas que lo expliquen | Cola de CPU, `st` en virtualización |
| Latencias de `log file sync` o de `fsync` del WAL que se disparan | E/S, pero también CPU saturada (LGWR o el WAL writer no obtienen CPU) |
| Consultas que se desbordan a disco (archivos temporales) | Memoria de trabajo insuficiente |
| Errores de memoria de la base (`ORA-04030`, `out of memory`) | Límites de memoria, sobreasignación estricta, cgroups |
| Reinicio de todas las conexiones en PostgreSQL | OOM killer sobre un backend |
| Rendimiento variable a lo largo del día sin cambios de carga | Otras máquinas virtuales en el mismo host, gestión de energía, intercambio |

### 5.4. Ajustes recomendados de memoria y CPU (resumen)

| Ajuste | Recomendación general |
| --- | --- |
| Páginas enormes | Configuradas para la memoria compartida de la base; `huge_pages = on` / `USE_LARGE_PAGES = ONLY` en producción |
| Páginas enormes transparentes | Desactivadas |
| `vm.swappiness` | Bajo (1–10) |
| Intercambio | Algo de intercambio como colchón, pero sin actividad sostenida |
| `vm.overcommit_memory` | 2 en servidores PostgreSQL dedicados (con `overcommit_ratio` calculado) |
| `vm.zone_reclaim_mode` | 0 |
| Balanceo NUMA | Evaluar; en grandes servidores de bases de datos, a menudo desactivado tras medir |
| Gobernador de frecuencia y estados de energía | Perfil de rendimiento (`tuned`, BIOS) |
| Memoria de la base | Presupuesto calculado: caché compartida + memoria privada × conexiones + margen para el sistema |
| Conexiones | Pools de conexiones; límites coherentes con CPU y memoria |
| Paralelismo | Coherente con el número de núcleos y la concurrencia |

Los valores concretos dependen del hardware, de la carga y de la versión: deben medirse y validarse, no copiarse.

---

## 6. Ejemplos ilustrativos

### 6.1. Visión general con `vmstat`

```text
$ vmstat 5
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 3  0      0 4120320 102400 167772160 0    0   820  4200 9100 18200 22  4 72  2  0
48  0      0 3980100 102400 167700000 0    0   900  4100 15200 410000 61 33  6  0  0
 2 31      0 3900200 102400 167650000 0    0 92000 61000 8800 12400  8  3 41 48  0
 4  0 820000  80200  10200  12000000 6200 9800  400  1200 7000 14000 15 12 38 35  0
```

Interpretación de cada línea (ilustrativa, en un servidor de 32 CPU):

1. **Normal:** cola baja, CPU ociosa al 72 %, poca espera de E/S, sin intercambio.
2. **Saturación de CPU con exceso de procesos:** `r = 48` con 32 CPU, `sy = 33 %` y **410 000** cambios de contexto por segundo: demasiadas conexiones activas compitiendo; síntoma típico de falta de un pool de conexiones.
3. **Cuello de botella de E/S:** 31 procesos bloqueados (`b`), `wa = 48 %`, lecturas y escrituras altas: el almacenamiento no da abasto.
4. **Falta de memoria:** se usa intercambio (`swpd`), con entrada y salida activas (`si`, `so`) y caché de páginas reducida: la memoria de los procesos no cabe en la RAM.

### 6.2. Memoria real de los procesos de PostgreSQL

```bash
# RSS (engañoso: incluye shared_buffers tocados) frente a memoria anónima privada
for pid in $(pgrep -u postgres -f "postgres: "); do
    awk -v p=$pid '/^Name|^RssAnon|^RssShmem/ {printf "%s %s ", $2, $3} END {print "pid=" p}' /proc/$pid/status
done | sort -k4 -n -r | head

# PSS total de todos los procesos de PostgreSQL (con smem instalado)
sudo smem -u -k | grep postgres
```

`RssShmem` es la parte de la memoria compartida que el proceso ha tocado (la misma para todos); `RssAnon` es su memoria privada (memoria de trabajo, cachés locales). Para decidir si el servidor tiene memoria suficiente, lo que importa es la suma de `RssAnon` más el tamaño de la memoria compartida (una vez), no la suma de los RSS.

### 6.3. Configurar páginas enormes para PostgreSQL

```bash
# 1. Calcular con la configuración actual (shared_buffers = 64GB, por ejemplo)
sudo -u postgres /usr/pgsql-17/bin/postgres -D /var/lib/pgsql/17/data -C shared_memory_size_in_huge_pages
# 33200

# 2. Reservar (con un pequeño margen) y persistir
echo 'vm.nr_hugepages = 33500' | sudo tee /etc/sysctl.d/91-pg-hugepages.conf
sudo sysctl --system
grep -E 'HugePages_(Total|Free)' /proc/meminfo

# 3. En postgresql.conf: huge_pages = on   (no arrancar sin ellas)
sudo systemctl restart postgresql-17
grep -E 'HugePages_(Total|Free|Rsvd)' /proc/meminfo     # Free baja / Rsvd sube al arrancar la instancia
```

Si el sistema lleva tiempo en ejecución, la memoria puede estar fragmentada y el kernel puede no conseguir todas las páginas enormes en caliente; reservarlas en el arranque (configuración persistida y reinicio, o parámetro de arranque del kernel `hugepages=`) es lo más fiable.

### 6.4. Páginas enormes en Oracle

```sql
-- Tamaño de la SGA de la instancia
SELECT ROUND(SUM(value)/1024/1024/1024, 1) AS sga_gb FROM v$sga;
```

```text
-- Mensajes del alert log al arrancar (19c), ilustrativos:
Supported system pagesize(s):
  PAGESIZE  AVAILABLE_PAGES  EXPECTED_PAGES  ALLOCATED_PAGES  ERROR(s)
        4K       Configured              12              12        NONE
     2048K            24600           24577           24577        NONE
```

```text
# init.ora / spfile
USE_LARGE_PAGES = ONLY
```

El *alert log* confirma que las 24 577 páginas de 2 MB esperadas para la SGA se asignaron. Con `ONLY`, si en el futuro alguien aumenta `SGA_TARGET` sin ampliar `vm.nr_hugepages`, la instancia no arrancará y el problema será evidente, en lugar de arrancar con parte de la SGA en páginas normales.

### 6.5. Presupuesto de memoria de un servidor PostgreSQL

```text
Servidor: 128 GB de RAM, carga OLTP con picos analíticos, pool de conexiones con 150 conexiones al servidor

shared_buffers              = 32 GB     (25 %)
Memoria local por conexión  ≈ 10 MB × 150             ≈  1,5 GB
work_mem                    = 32 MB global; 512 MB para el rol de informes (máx. 5 sesiones)
  OLTP:      150 × 2 operaciones × 32 MB × 2 (hash_mem_multiplier) ≈ 19 GB (peor caso teórico)
  Informes:    5 × 3 operaciones × 512 MB × 2                     ≈ 15 GB
maintenance_work_mem        = 2 GB; autovacuum_max_workers = 5, autovacuum_work_mem = 1 GB ≈ 7 GB
Sistema operativo, agentes  ≈ 4 GB
Total de peor caso          ≈ 79 GB  → quedan ~49 GB como caché de páginas en el peor caso
effective_cache_size        = 96 GB
```

El peor caso teórico raramente ocurre, pero el cálculo permite comprobar que, incluso así, no se llega al OOM killer y queda caché del sistema. Aumentar `work_mem` globalmente a 256 MB haría que el peor caso OLTP pasara a unos 150 GB, por encima de la RAM.

### 6.6. Diagnóstico de CPU en una máquina virtual

```bash
mpstat -P ALL 5 1 | tail -n +4 | head -6
```

```text
CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %idle
all   41.20    0.00    6.10    0.80    0.00    0.40   24.60   26.90
  0   44.00    0.00    6.20    0.60    0.00    1.20   25.10   22.90
  1   39.80    0.00    5.90    1.00    0.00    0.20   24.40   28.70
```

Un `%steal` del 25 % sostenido significa que, de cada segundo que la máquina virtual quería ejecutar, una cuarta parte la CPU física estaba ocupada por otras máquinas virtuales del mismo host. Optimizar las consultas no resolverá el problema: hay que actuar sobre la sobreasignación de CPU del entorno de virtualización (reservas, afinidad, mover la máquina virtual).

### 6.7. Consumo de CPU por proceso y por función

```bash
# Procesos de la base con más CPU, a intervalos
pidstat -u -p $(pgrep -d, -u postgres) 5 3

# Funciones que más CPU consumen en todo el sistema (incluido el kernel)
sudo perf top -g --sort comm,dso,symbol
```

`perf` puede mostrar, por ejemplo, que el tiempo se va en funciones de comparación de cadenas con una collation compleja, en funciones de compresión, en la gestión de páginas del kernel (indicio de THP o falta de páginas enormes), o en funciones de esperas activas (*spinlocks*), lo que orienta el diagnóstico hacia la consulta, la configuración del sistema o la contención.

### 6.8. Presión de recursos (PSI)

```bash
cat /proc/pressure/memory
# some avg10=12.40 avg60=8.10 avg300=3.20 total=...
# full avg10=4.80  avg60=2.90 avg300=1.10 total=...

cat /proc/pressure/cpu
cat /proc/pressure/io
```

`some avg10=12.40` en memoria significa que, en los últimos 10 segundos, durante el 12,4 % del tiempo al menos una tarea estuvo detenida esperando memoria (recuperación o intercambio); `full` indica el porcentaje en que **todas** las tareas activas estaban detenidas. Valores sostenidos distintos de cero señalan saturación aunque otras métricas parezcan normales.

---

## 7. Enfoque profesional DBA

- **Interpretar correctamente las métricas de memoria:** `available` y no `free`; PSS/USS o memoria anónima y no la suma de RSS; actividad de intercambio y presión.
- **Calcular y documentar el presupuesto de memoria** de cada instancia (caché compartida, memoria privada por conexión, memoria de trabajo en el peor caso, mantenimiento, sistema operativo), y revisarlo al cambiar conexiones, parámetros o hardware.
- **Configurar páginas enormes** con el número exacto (`shared_memory_size_in_huge_pages`, *alert log* de Oracle), en modo estricto (`on`/`ONLY`), con THP desactivadas, y recalcularlas al cambiar el tamaño de la memoria compartida.
- **Prevenir el OOM killer:** memoria de trabajo controlada por rol, pools de conexiones, `PGA_AGGREGATE_LIMIT`, sobreasignación estricta en PostgreSQL dedicado, `oom_score_adj` para el proceso principal, límites de cgroups coherentes.
- **Diagnosticar con método** (utilización, saturación, errores) antes de atribuir un problema a la base o al sistema: distinguir saturación de CPU, presión de memoria, E/S lenta y CPU robada en virtualización.
- **Ajustar el paralelismo y las conexiones** al número de núcleos reales, considerando la concurrencia.
- **Revisar la configuración de energía y NUMA** con el equipo de infraestructura (perfiles de `tuned`, BIOS, `zone_reclaim_mode`, balanceo NUMA), y la reserva de CPU y memoria en entornos virtualizados.
- **Mantener el histórico** de métricas del sistema (`sar`, plataforma de monitoreo) para poder correlacionar incidentes pasados.
- **Conocer las implicaciones de licenciamiento** de Oracle de cualquier cambio de CPU, de virtualización o de consolidación, y consultarlas con el área responsable antes de aplicarlo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Interpretar `free` bajo como falta de memoria | Diagnósticos y ampliaciones innecesarias | Mirar `available` y la actividad de intercambio |
| Sumar RSS de los procesos de la base | Sobrestimación enorme del consumo | PSS, USS o `RssAnon` + memoria compartida |
| `work_mem` global alto | Peor caso por encima de la RAM; OOM killer | Valor moderado; aumentos por rol o sesión |
| Muchas conexiones sin pool | Memoria privada multiplicada, cambios de contexto, `sy` alto | Pools de conexiones |
| Sin páginas enormes con memoria compartida grande | Tablas de páginas de decenas de GB; `sy` alto | Páginas enormes |
| Páginas enormes reservadas de más | Memoria inutilizable para los procesos | Cálculo exacto con pequeño margen |
| `huge_pages = try` / `USE_LARGE_PAGES = TRUE` | Arranque silencioso sin páginas enormes | `on` / `ONLY` en producción |
| AMM en Linux con SGA grande | Sin páginas enormes | ASMM |
| THP activadas | Latencias y `sy` alto por compactación | Desactivarlas |
| `vm.swappiness` alto | Intercambio de memoria de la base | Valores bajos |
| `vm.zone_reclaim_mode` distinto de 0 en NUMA | Descarte de caché y lecturas de disco innecesarias | 0 |
| `PGA_AGGREGATE_LIMIT` demasiado bajo | Sesiones terminadas (`ORA-04036`) | Dimensionar según la carga |
| Gestión de energía de ahorro | Latencia añadida en operaciones cortas | Perfil de rendimiento |
| `%steal` alto | CPU insuficiente aunque la máquina virtual tenga vCPU | Reservas y sobreasignación del host |
| Instancias en la nube con CPU por créditos | CPU limitada al agotar los créditos | Tipos de instancia sin créditos para producción |
| Paralelismo alto con mucha concurrencia | Saturación de CPU | Paralelismo acorde a núcleos y carga |
| Cambios de CPU o de virtualización en Oracle | Aumento del costo de licencias o incumplimiento contractual | Consultar las políticas de licenciamiento antes del cambio |
| Límites de cgroups o contenedores inferiores a la configuración de la base | OOM del cgroup o CPU estrangulada | Coherencia entre límites y configuración |

---

## 9. Resumen conceptual

- Linux gestiona la **memoria virtual** por **páginas**; la memoria física se reparte entre memoria anónima de los procesos, memoria compartida, **caché de páginas** y memoria del kernel. La caché de páginas se libera bajo demanda, por lo que la métrica relevante es **`MemAvailable`**, no la memoria libre.
- El **RSS** de los procesos de la base incluye la memoria compartida que han tocado y sobrestima su consumo; **PSS**, **USS** o la memoria anónima reflejan el consumo real.
- Bajo presión, el kernel recupera memoria con `kswapd`, recuperación directa, **intercambio** y, en último término, el **OOM killer**. En servidores de bases de datos se usa `vm.swappiness` bajo y se vigila la actividad de intercambio (`si`/`so`).
- Las **páginas enormes** reducen las tablas de páginas y no se intercambian: se calculan con exactitud (`shared_memory_size_in_huge_pages`, *alert log*), se configuran en modo estricto (`huge_pages = on`, `USE_LARGE_PAGES = ONLY`), y son incompatibles con AMM en Oracle. Las **transparentes** se desactivan.
- En servidores **NUMA**, `vm.zone_reclaim_mode = 0` y la distribución de la memoria compartida entre nodos evitan penalizaciones.
- El **presupuesto de memoria** de PostgreSQL (`shared_buffers`, memoria por conexión, `work_mem` por operación, mantenimiento, caché del sistema) y de Oracle (SGA, PGA con `PGA_AGGREGATE_LIMIT`) debe calcularse para el peor caso razonable.
- La CPU se organiza en **sockets**, **núcleos** e **hilos**. Su uso se descompone en `us`, `sy`, `wa` (que no es uso de CPU), `st` (CPU robada en virtualización) e interrupciones. La **cola de ejecución** mayor que el número de CPU indica saturación; la **carga** incluye procesos esperando E/S.
- Muchos **cambios de contexto** y `sy` alto suelen indicar demasiados procesos (falta de pools); la gestión de energía y la virtualización añaden latencia o limitan la CPU disponible.
- El paralelismo de la base debe ajustarse a los núcleos y a la concurrencia; en Oracle, el número de núcleos y la tecnología de virtualización determinan el **licenciamiento**.
- La metodología **USE** (utilización, saturación, errores) y herramientas como `vmstat`, `mpstat`, `pidstat`, `sar`, `perf` y **PSI** permiten distinguir problemas de CPU, memoria y E/S antes de buscar la causa en la base.

---

## Referencias y documentación oficial

### Linux

- [Linux Kernel — Memory Management documentation](https://docs.kernel.org/admin-guide/mm/index.html)
- [Linux Kernel — The /proc Filesystem (`meminfo`, `smaps`)](https://docs.kernel.org/filesystems/proc.html)
- [Linux Kernel — Documentation for /proc/sys/vm (`swappiness`, `overcommit_*`, `zone_reclaim_mode`, `nr_hugepages`)](https://docs.kernel.org/admin-guide/sysctl/vm.html)
- [Linux Kernel — HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
- [Linux Kernel — PSI: Pressure Stall Information](https://docs.kernel.org/accounting/psi.html)
- [Linux Kernel — NUMA memory policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
- [Linux man-pages — vmstat(8), free(1), numactl(8), taskset(1), perf(1)](https://man7.org/linux/man-pages/)
- [sysstat — mpstat, pidstat, sar](https://sysstat.github.io/)
- [Red Hat Enterprise Linux 9 — Monitoring and managing system status and performance (tuned, CPU, memoria)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/)
- [Brendan Gregg — The USE Method](https://www.brendangregg.com/usemethod.html)

### PostgreSQL

- [PostgreSQL — Resource Consumption: Memory (`shared_buffers`, `work_mem`, `huge_pages`...)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Managing Kernel Resources: Huge Pages y Linux Memory Overcommit](https://www.postgresql.org/docs/current/kernel-resources.html)
- [PostgreSQL — Query Planning: `effective_cache_size`](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — Parallel Query configuration](https://www.postgresql.org/docs/current/how-parallel-query-works.html)
- [PostgreSQL 18 — `pg_shmem_allocations_numa`](https://www.postgresql.org/docs/18/view-pg-shmem-allocations-numa.html)

### Oracle Database

- [Oracle Database 19c — Database Performance Tuning Guide: Managing Memory (SGA, PGA, AMM, ASMM)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/database-memory-allocation.html)
- [Oracle Database 19c — Administrator's Guide: Managing Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-memory.html)
- [Oracle Database 19c — Administrator's Reference for Linux and UNIX: Configuring HugePages](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/administering-oracle-database-on-linux.html)
- [Oracle Database 19c — Reference: `USE_LARGE_PAGES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/USE_LARGE_PAGES.html), [`PGA_AGGREGATE_LIMIT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/PGA_AGGREGATE_LIMIT.html), [`CPU_COUNT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/CPU_COUNT.html)
- [Oracle Database 19c — Administrator's Guide: Managing Resources with Oracle Database Resource Manager (instance caging)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-resources-with-oracle-database-resource-manager.html)
- [Oracle — Processor Core Factor Table (licenciamiento)](https://www.oracle.com/assets/processor-core-factor-table-070634.pdf)
- [Oracle — Partitioning: Server/Hardware Partitioning (licenciamiento)](https://www.oracle.com/assets/partitioning-070609.pdf)

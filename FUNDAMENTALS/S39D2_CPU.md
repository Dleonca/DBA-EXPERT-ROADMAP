# Semana 39 · Día 2 — Performance Engineering: CPU

> **Módulo:** Performance Engineering
> **Tema:** CPU (procesador) como recurso de rendimiento en bases de datos
> **Motores de referencia:** PostgreSQL 16/17/18 y Oracle Database 19c / 23ai (las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **CPU** (*Central Processing Unit*) es el recurso que ejecuta las instrucciones de los procesos de la base de datos: analizar sentencias SQL, construir planes de ejecución, recorrer bloques en memoria, evaluar predicados, ordenar, agregar, combinar filas, comprimir, cifrar y coordinar la concurrencia.

En **Performance Engineering**, estudiar la CPU significa entender:

- **Cuánta CPU consume** la carga de trabajo y qué parte de ella.
- **Cuándo la CPU se convierte en el límite** del sistema (saturación).
- **Por qué una consulta o un sistema consume CPU**, y si ese consumo es útil o es desperdicio.
- **Cómo cada motor** usa los procesadores disponibles y qué mecanismos ofrece para medirlos y controlarlos.

### 1.2 Importancia

- En sistemas modernos con mucha memoria y almacenamiento flash, gran parte de los datos se sirve desde caché: **la CPU pasa a ser el recurso dominante** en muchas cargas OLTP.
- Una lectura lógica de un bloque en memoria es rápida, pero millones de ellas por segundo consumen núcleos enteros. Muchas consultas "lentas sin E/S" son en realidad **consultas que queman CPU**.
- Cuando la CPU se satura, **todas las sesiones se ralentizan a la vez**, incluidos los procesos de fondo críticos (escritor de log, checkpointer, autovacuum), lo que puede desencadenar problemas secundarios.
- En Oracle, la CPU es además el recurso que determina el **coste de licencias**: usar mejor cada núcleo tiene impacto económico directo.

### 1.3 Contexto

Este tema continúa el día 1 (Capacity Planning), donde se presentaron la utilización, las colas y las leyes operacionales. Aquí se aplican a la CPU concreta: cómo la usa el sistema operativo, cómo la usan PostgreSQL y Oracle, cómo se mide y cómo se interpreta su consumo.

---

## 2. Fundamentos y conceptos

### 2.1 Del hardware al sistema operativo

| Concepto | Explicación |
|---|---|
| **Socket** | Zócalo físico en la placa base que aloja un procesador. Un servidor puede tener 1, 2, 4 o más sockets. |
| **Núcleo (core)** | Unidad de ejecución independiente dentro de un procesador. Cada núcleo puede ejecutar un flujo de instrucciones a la vez. |
| **Hilo de hardware / SMT** | *Simultaneous Multithreading* (Hyper-Threading en Intel): un núcleo expone dos (o más) "CPU lógicas" que comparten sus unidades de ejecución. Aporta típicamente una ganancia parcial de throughput, **no el doble**. |
| **CPU lógica / vCPU** | Lo que el sistema operativo ve como una CPU. En la nube, una vCPU suele ser un hilo de hardware, no un núcleo completo. |
| **Frecuencia** | Ciclos por segundo (GHz). Varía dinámicamente por gestión de energía (*frequency scaling*) y modos turbo. |
| **Cachés L1/L2/L3** | Memorias pequeñas y muy rápidas dentro del procesador. Un acceso a L1 cuesta ~1 ns; a RAM, ~80–100 ns. Las estructuras de datos que caben en caché se procesan mucho más rápido. |
| **NUMA** | *Non-Uniform Memory Access*: en servidores multisocket, cada socket tiene "su" memoria local; acceder a la memoria de otro socket es más lento. |

**Consecuencia práctica:** "64 CPU" puede significar 64 núcleos físicos o 32 núcleos con SMT. La capacidad real de procesamiento es distinta en cada caso, y conviene conocer la topología exacta del servidor (`lscpu` en Linux).

### 2.2 El planificador del sistema operativo

El **scheduler** del kernel decide qué proceso se ejecuta en cada CPU lógica y durante cuánto tiempo.

- Un proceso **en ejecución** (*running*) está usando una CPU.
- Un proceso **ejecutable** (*runnable*) está listo para usar CPU pero espera a que haya una libre: está en la **cola de ejecución** (*run queue*).
- Un proceso **bloqueado** (*sleeping*) espera algo que no es CPU: E/S, red, un lock, un temporizador.

El **cambio de contexto** (*context switch*) ocurre cuando el kernel quita un proceso de una CPU y pone otro. Tiene un coste (guardar registros, perder datos en cachés del procesador), que se vuelve relevante cuando hay muchos procesos activos compitiendo.

### 2.3 Cómo se reparte el tiempo de CPU

| Categoría | Significado |
|---|---|
| **user (us)** | Tiempo ejecutando código del propio proceso (por ejemplo, el código del motor de base de datos evaluando una consulta). |
| **system (sy)** | Tiempo ejecutando código del kernel en nombre del proceso: llamadas al sistema, gestión de memoria, red, E/S. |
| **idle (id)** | CPU sin trabajo. |
| **iowait (wa)** | CPU ociosa **mientras hay E/S pendiente**. No es consumo de CPU: es tiempo ocioso etiquetado. Un iowait alto indica que el sistema espera al disco, no que la CPU esté ocupada. |
| **steal (st)** | En máquinas virtuales: tiempo en el que la VM quería CPU pero el hipervisor se la dio a otra VM. Es capacidad contratada pero no recibida. |
| **irq / softirq** | Atención a interrupciones de hardware y software (red, disco). |

Un patrón sano en un servidor de base de datos tiene mayoría de **user**, un **system** moderado (por debajo de ~20–30 % del total ocupado) y **steal** cercano a cero.

### 2.4 Utilización vs saturación

- **Utilización:** porcentaje del tiempo que las CPU están ocupadas.
- **Saturación:** existencia de trabajo **esperando** CPU. Se mide con la longitud de la run queue (columna `r` de `vmstat`) o con el tiempo que los procesos pasan esperando CPU.

Una CPU al 100 % con run queue igual al número de CPU está plenamente aprovechada; una CPU al 100 % con run queue de tres veces el número de CPU está **saturada**: cada proceso pasa más tiempo esperando turno que ejecutando.

> **Load average en Linux:** promedio de procesos en run queue **más** procesos en espera no interrumpible (estado `D`, típicamente esperando E/S de disco). Por eso un load average alto no implica necesariamente CPU saturada. Se interpreta junto con `vmstat` y la utilización.

### 2.5 CPU time vs tiempo transcurrido

- **Tiempo transcurrido** (*elapsed time*, *wall-clock*): lo que tarda una operación de principio a fin.
- **Tiempo de CPU**: la parte de ese tiempo en la que el proceso estuvo ejecutándose en una CPU.

```text
Tiempo transcurrido = Tiempo de CPU + Tiempo de espera (E/S, locks, red, cola de CPU, ...)
```

Si una consulta tarda 10 s y consume 9,5 s de CPU, es **CPU-bound** (limitada por CPU): mejorarla exige hacer menos trabajo, no acelerar discos. Si consume 0,3 s de CPU, el problema está en las esperas.

Un detalle importante: **el tiempo en la run queue no es tiempo de CPU** para el sistema operativo, pero desde dentro de la base de datos a menudo es indistinguible del tiempo "en CPU". Esto genera discrepancias entre métricas que se explican más adelante.

---

## 3. Arquitectura: cómo consume CPU una base de datos

### 3.1 Qué operaciones consumen CPU

| Operación | Por qué consume CPU |
|---|---|
| **Lecturas lógicas** | Localizar un bloque en la caché (hash, pin, latch/lock ligero), leer sus filas, comprobar visibilidad. Es el consumidor número uno en OLTP. |
| **Parsing y planificación** | Análisis sintáctico y semántico, consulta del diccionario, generación y costeo de planes alternativos. |
| **Evaluación de expresiones** | Predicados `WHERE`, funciones, conversiones de tipo, expresiones en el `SELECT`. |
| **Ordenamientos y hashes** | `ORDER BY`, `GROUP BY`, `DISTINCT`, hash joins, construcción de tablas hash. |
| **Joins de bucles anidados** | Cada fila externa dispara accesos a la tabla interna: millones de lecturas lógicas. |
| **Compresión / descompresión** | Datos comprimidos (TOAST en PostgreSQL, compresión de tablas en Oracle), compresión de backups y de WAL/redo. |
| **Cifrado** | TLS en conexiones, cifrado de datos en reposo (TDE en Oracle), cálculo de checksums. |
| **Lógica procedimental** | PL/pgSQL, PL/SQL, funciones definidas por el usuario, triggers. |
| **Gestión de concurrencia** | Adquisición de locks y latches; **spinning** (esperar activamente en un bucle consultando si un lock se liberó) consume CPU sin trabajo útil. |
| **Procesos de fondo** | Autovacuum, checkpoints, escritura de logs, recolección de estadísticas, replicación. |
| **Red** | Procesamiento de paquetes en el kernel (tiempo `system`), especialmente con muchas idas y vueltas pequeñas. |

### 3.2 Modelo de procesos y uso de núcleos

Tanto PostgreSQL como Oracle (en Linux/UNIX) usan un modelo de **procesos**: cada sesión de usuario es atendida por un proceso del sistema operativo.

- **Una consulta serial solo puede usar un núcleo.** Si una consulta analítica tarda 40 minutos al 100 % de un núcleo, un servidor con 64 núcleos libres no la acelera, salvo que se use **ejecución en paralelo**.
- El throughput global sí escala con los núcleos, mientras haya sesiones concurrentes y no haya contención serializante.
- La **velocidad por núcleo** (frecuencia, arquitectura, cachés) determina la latencia de cada consulta individual; el **número de núcleos** determina cuántas pueden ejecutarse a la vez.

### 3.3 Ejecución en paralelo

Ambos motores pueden dividir una consulta entre varios procesos:

- Un proceso **coordinador** reparte el trabajo y combina los resultados.
- Varios **procesos trabajadores** (*workers* / *parallel execution servers*) procesan porciones de datos.

El paralelismo **reduce el tiempo transcurrido** de una consulta grande a costa de **consumir más CPU total** (más el coste de coordinación). En un sistema OLTP con muchas sesiones, un paralelismo excesivo puede robar CPU a las transacciones cortas.

### 3.4 Contención: CPU que no produce trabajo

Cuando muchas sesiones intentan acceder a la misma estructura compartida (un bloque muy popular, una entrada del caché de sentencias, el contador de un lock), aparecen mecanismos de exclusión mutua:

- **Spinlock:** el proceso consulta repetidamente un indicador hasta que se libera. Barato si la espera es de nanosegundos; muy costoso si se prolonga, porque consume CPU sin progresar.
- **Lock ligero con espera pasiva:** tras un breve spin, el proceso se duerme y es despertado cuando el recurso se libera.

Un síntoma clásico: **CPU alta, throughput que no crece o cae al aumentar sesiones**. La CPU está ocupada coordinando, no procesando.

---

## 4. Funcionamiento interno

### 4.1 Recorrido de una consulta por la CPU (visión general)

1. **Recepción:** el proceso servidor recibe el texto SQL por la red (CPU de kernel y de usuario).
2. **Parsing:** análisis sintáctico y semántico, resolución de nombres contra el diccionario de datos.
3. **Optimización / planificación:** se generan y costean planes. En consultas complejas con muchos joins puede ser costoso.
4. **Ejecución:** el árbol de operadores pide filas a sus hijos; cada fila implica lecturas lógicas, evaluación de expresiones y, potencialmente, inserciones en estructuras de sort/hash.
5. **Envío de resultados:** serialización y envío por red.

Reutilizar planes (sentencias preparadas, variables bind) elimina los pasos 2–3 en ejecuciones repetidas. En cargas OLTP con miles de ejecuciones por segundo de las mismas sentencias, esto marca una diferencia sustancial de CPU.

### 4.2 Por qué una lectura lógica cuesta CPU

Para leer una fila desde la caché del motor:

1. Se calcula el identificador del bloque y su posición en la tabla hash de la caché.
2. Se adquiere un mecanismo de protección (LWLock de partición en PostgreSQL, latch *cache buffers chains* en Oracle) para buscar en la cadena hash.
3. Se "fija" (*pin*) el buffer para que no sea expulsado mientras se usa.
4. Se lee el bloque y se localizan las filas.
5. Se comprueba la **visibilidad MVCC** (PostgreSQL: comparar `xmin`/`xmax` con el snapshot; Oracle: comparar SCN y, si hace falta, reconstruir una versión consistente con undo, lo que genera más lecturas lógicas).
6. Se libera el pin.

Cada paso es barato, pero una consulta que hace 50 millones de lecturas lógicas consume segundos de CPU aunque no toque el disco. Por eso, **reducir lecturas lógicas** (índices adecuados, planes correctos, filtrar antes) es la principal forma de reducir CPU.

### 4.3 La CPU como cola

Aplicando lo visto en el día 1, la CPU es un sistema de colas con `c` servidores (las CPU lógicas). Cuando la demanda de sesiones activas en CPU supera el número de CPU, se forma cola en el scheduler del sistema operativo. Para la base de datos, ese tiempo en cola se manifiesta como **tiempo de respuesta mayor sin causa aparente en las esperas del motor**, porque el motor no "ve" la run queue.

---

## 5. Conceptos técnicos importantes

### 5.1 CPU-bound vs I/O-bound

| | CPU-bound | I/O-bound |
|---|---|---|
| Tiempo dominante | Ejecución en CPU | Espera de lecturas/escrituras |
| Síntoma del SO | `us` alto, run queue alta | `wa` alto, latencias de disco altas |
| Palanca principal | Hacer menos trabajo (lecturas lógicas, parsing, funciones) o más/mejores núcleos | Reducir E/S física (caché, índices), almacenamiento más rápido |

Una mejora de un tipo puede convertir el sistema en el otro: aumentar la memoria (menos E/S) suele desplazar el cuello hacia la CPU.

### 5.2 Hard parse y reutilización de planes

- **Hard parse (Oracle):** la sentencia no está en el library cache (o no es compartible) y debe analizarse y optimizarse completa. Consume CPU y genera contención en el shared pool.
- **Soft parse (Oracle):** la sentencia se encuentra y se reutiliza su cursor.
- **PostgreSQL:** no tiene un caché de planes global compartido entre sesiones. Cada sesión puede reutilizar planes mediante **sentencias preparadas** (protocolo extendido o `PREPARE`), y la decisión entre plan *custom* y *generic* la controla `plan_cache_mode`.

El uso de literales en lugar de variables bind (`WHERE id = 1234` en vez de `WHERE id = :1`) multiplica el trabajo de parsing.

### 5.3 JIT (PostgreSQL)

Desde PostgreSQL 11, el motor puede compilar a código máquina, mediante **LLVM**, la evaluación de expresiones y la deformación de tuplas (*Just-In-Time compilation*). Habilitado por defecto desde PG 12 (`jit = on`), se activa cuando el coste estimado supera `jit_above_cost`. Beneficia a consultas analíticas largas; en consultas cortas, el coste de compilación puede superar el ahorro. Es un caso real de "más CPU para ahorrar CPU" que hay que evaluar con `EXPLAIN ANALYZE`.

### 5.4 Spinning y CPU "inútil"

Las métricas de CPU no distinguen entre trabajo útil y espera activa en spinlocks. Un aumento de CPU sin aumento proporcional de transacciones procesadas indica contención. Por eso se monitoriza el **coste de CPU por transacción**, no solo la utilización total.

### 5.5 NUMA, huge pages y efectos de memoria sobre la CPU

- En servidores NUMA, un proceso que accede a memoria remota sufre más latencia por acceso: la CPU está "ocupada" pero espera a la memoria (*stall*). No aparece como iowait.
- Las **páginas grandes** (*huge pages*) reducen las entradas en la tabla de páginas y los fallos de TLB (*Translation Lookaside Buffer*, caché de traducciones de direcciones), lo que reduce tiempo de CPU de sistema en bases de datos con mucha memoria compartida y muchos procesos. Se tratará en detalle en el día 3 (RAM).

### 5.6 SMT y capacidad efectiva

Con SMT activo, dos hilos que comparten un núcleo compiten por sus unidades. Una utilización del 50 % de las CPU lógicas puede significar que todos los núcleos físicos están ya razonablemente ocupados. En capacity planning conviene razonar en núcleos físicos y tratar los hilos adicionales como capacidad parcial.

### 5.7 Virtualización y nube

- **Steal time** > unos pocos puntos porcentuales sostenidos indica que la VM no recibe la CPU contratada.
- Las instancias con **CPU por ráfagas** (*burstable*) acumulan créditos en reposo y los gastan en carga; al agotarse, la CPU se limita a un porcentaje base.
- La sobresuscripción de vCPU en el hipervisor puede producir latencias de planificación que el sistema invitado no ve directamente.

---

## 6. CPU en PostgreSQL

### 6.1 Arquitectura relevante

- **Un proceso backend por conexión**, más procesos auxiliares: checkpointer, background writer, walwriter, autovacuum launcher y workers, WAL sender/receiver, logical replication workers, parallel workers y, en PG 18, procesos de I/O cuando `io_method = worker`.
- El **PID** de cada backend coincide con el PID del sistema operativo: lo que `top` muestra consumiendo CPU puede vincularse directamente con `pg_stat_activity.pid`.
- **Contención interna:** spinlocks y **LWLocks** (*lightweight locks*) protegen estructuras de memoria compartida. Las esperas en LWLocks aparecen en `pg_stat_activity.wait_event_type = 'LWLock'`.
- PostgreSQL 14 mejoró significativamente la escalabilidad del cálculo de snapshots con muchas conexiones, reduciendo el coste de CPU de tener muchas sesiones abiertas, aunque las conexiones activas excesivas siguen siendo perjudiciales.

### 6.2 Ejecución en paralelo

Parámetros principales:

```ini
# postgresql.conf — paralelismo (valores ilustrativos)
max_worker_processes             = 16   # procesos de fondo totales (incluye workers paralelos)
max_parallel_workers             = 8    # máximo de workers paralelos simultáneos en toda la instancia
max_parallel_workers_per_gather  = 2    # workers por nodo Gather de una consulta
max_parallel_maintenance_workers = 2    # para CREATE INDEX y VACUUM paralelos
parallel_setup_cost              = 1000
parallel_tuple_cost              = 0.1
min_parallel_table_scan_size     = 8MB
```

**Qué representan:** límites que controlan cuánta CPU puede acaparar el paralelismo. En OLTP se mantienen conservadores para proteger la concurrencia; en sistemas analíticos se elevan. Si no hay workers disponibles en tiempo de ejecución, la consulta se ejecuta con menos workers de los planificados (visible en `EXPLAIN ANALYZE` como *Workers Planned* vs *Workers Launched*).

### 6.3 Cómo identificar consumo de CPU

PostgreSQL **no expone de forma nativa el tiempo de CPU por consulta**. `pg_stat_statements.total_exec_time` es tiempo transcurrido (CPU + esperas). Se trabaja con aproximaciones:

- **Sesiones activas sin evento de espera:** en `pg_stat_activity`, una sesión con `state = 'active'` y `wait_event IS NULL` está ejecutándose o esperando en la run queue del sistema operativo. Muestreando esta vista periódicamente se obtiene un perfil equivalente a "sesiones en CPU".
- **Lecturas lógicas** (`shared_blks_hit`) en `pg_stat_statements`: buen indicador de trabajo en CPU.
- **Extensiones** como `pg_stat_kcache` (de terceros) que obtienen tiempo de CPU de usuario y sistema por consulta a partir de `getrusage()`.
- **Herramientas del SO:** `top`, `pidstat`, `perf` para perfilar funciones internas del motor.

### 6.4 Ejemplos ilustrativos (PostgreSQL)

#### Perfil instantáneo de sesiones

```sql
SELECT COALESCE(wait_event_type, 'CPU*')  AS tipo,
       COALESCE(wait_event, 'en CPU / run queue') AS evento,
       count(*)                            AS sesiones
FROM   pg_stat_activity
WHERE  state = 'active'
  AND  backend_type = 'client backend'
  AND  pid <> pg_backend_pid()
GROUP  BY 1, 2
ORDER  BY 3 DESC;
```

**Qué representa:** cuántas sesiones están trabajando y en qué. La categoría `CPU*` (convención usada por muchas herramientas) agrupa las sesiones sin evento de espera. Si el número de sesiones en `CPU*` supera de forma sostenida el número de núcleos, hay cola de CPU. Una sola muestra es anecdótica; el valor está en muestrear cada pocos segundos y agregar.

#### Vincular un proceso del SO con su consulta

```sql
-- top muestra el PID 48211 al 100 % de una CPU
SELECT pid, usename, datname, state,
       now() - query_start AS duracion,
       left(query, 120)    AS consulta
FROM   pg_stat_activity
WHERE  pid = 48211;
```

**Propósito:** al ser procesos independientes, se puede pasar directamente de la vista del sistema operativo a la sentencia responsable.

#### Consultas con más trabajo en memoria

```sql
SELECT queryid,
       calls,
       round(total_exec_time::numeric, 0)                   AS ms_totales,
       shared_blks_hit                                       AS lecturas_logicas,
       round(shared_blks_hit::numeric / NULLIF(calls, 0), 0) AS lecturas_por_llamada,
       round(total_plan_time::numeric, 0)                   AS ms_planificacion
FROM   pg_stat_statements
ORDER  BY shared_blks_hit DESC
LIMIT  10;
```

**Qué representa:** las sentencias que más bloques recorren en la caché, principal fuente de CPU en OLTP. `total_plan_time` (PG 13+) solo se registra con `pg_stat_statements.track_planning = on` y revela sentencias con planificación costosa y repetida.

#### JIT en un plan de ejecución

```text
EXPLAIN (ANALYZE) SELECT ...;

 ...
 Planning Time: 1.2 ms
 JIT:
   Functions: 18
   Options: Inlining true, Optimization true, Expressions true, Deforming true
   Timing: Generation 3.1 ms, Inlining 41.0 ms, Optimization 210.5 ms,
           Emission 120.4 ms, Total 375.0 ms
 Execution Time: 420.7 ms
```

**Interpretación:** de 420 ms de ejecución, 375 ms se dedicaron a compilar. Para una consulta que se ejecuta con frecuencia, este es un caso donde el JIT perjudica: el coste estimado superó el umbral, pero el trabajo real era pequeño. Se ajusta con `jit_above_cost` y relacionados, o se desactiva a nivel de sesión o de rol para esa carga.

#### Indicadores del sistema operativo

```bash
# Run queue (r), procesos bloqueados (b), reparto de CPU (us, sy, id, wa, st)
vmstat 5

# CPU por proceso, con cambios de contexto voluntarios/involuntarios
pidstat -u -w -p $(pgrep -d, -f "postgres:") 5
```

**Qué representan:** `r` de `vmstat` frente al número de CPU lógicas indica saturación. En `pidstat -w`, muchos cambios de contexto **involuntarios** (`nvcswch/s`) indican procesos expulsados por el scheduler: competencia por CPU.

### 6.5 Causas frecuentes de CPU alta en PostgreSQL

| Causa | Indicio |
|---|---|
| Planes con nested loops sobre muchas filas o seq scans repetidos | `shared_blks_hit` muy alto por llamada |
| Estadísticas desactualizadas → mal plan | Estimación de filas muy distinta de la real en `EXPLAIN ANALYZE` |
| Exceso de conexiones activas | `CPU*` muy superior al número de núcleos; LWLocks crecientes |
| Funciones PL/pgSQL costosas invocadas por fila | Tiempo alto en nodos que evalúan funciones |
| JIT en consultas medianas | Sección `JIT` dominando el tiempo |
| Paralelismo excesivo en OLTP | Muchos `parallel worker` en `pg_stat_activity` |
| Autovacuum agresivo en tablas grandes | Workers de autovacuum consumiendo CPU sostenida |
| Bloat | Más páginas que recorrer por la misma cantidad de filas visibles |

---

## 7. CPU en Oracle Database

### 7.1 Arquitectura relevante

- **Procesos servidores** (dedicated o shared server) y **procesos de fondo** (DBWn, LGWR, CKPT, SMON, PMON, MMON, ARCn, etc.). En Linux, desde 12c, existe la opción de **modelo de hilos** (`THREADED_EXECUTION`), poco habitual.
- **`CPU_COUNT`:** parámetro que indica al motor cuántas CPU puede usar; por defecto refleja las CPU lógicas detectadas. Influye en el paralelismo, en el dimensionamiento interno y en el instance caging.
- **Contención en memoria compartida:** **latches** (*cache buffers chains*, *shared pool*) y **mutexes** (library cache, cursores). Sus esperas aparecen en la clase *Concurrency*.

### 7.2 Modelo de tiempo: DB time y DB CPU

Oracle instrumenta el tiempo de forma muy completa mediante el **Time Model** (`V$SYS_TIME_MODEL`, `V$SESS_TIME_MODEL`):

| Estadística | Significado |
|---|---|
| **DB time** | Tiempo total de sesiones de usuario dentro de llamadas a la base de datos (CPU + esperas no inactivas). |
| **DB CPU** | Parte de DB time consumida en CPU por sesiones de usuario. |
| **background cpu time** | CPU de procesos de fondo. |
| **parse time elapsed / hard parse elapsed time** | Tiempo en parsing y en hard parsing. |
| **sql execute elapsed time** | Tiempo ejecutando SQL. |
| **PL/SQL execution elapsed time** | Tiempo ejecutando PL/SQL. |

Relación clave: si **DB CPU / DB time** es alto (p. ej., > 70 %), la carga es mayoritariamente de CPU. Si **DB CPU / tiempo transcurrido** se acerca a `CPU_COUNT`, la instancia está usando todas sus CPU.

### 7.3 DB CPU vs "CPU + Wait for CPU"

**ASH** (*Active Session History*) muestrea cada segundo las sesiones activas y registra `SESSION_STATE = 'ON CPU'` o `'WAITING'`. Como la base de datos no ve la run queue del sistema operativo, una sesión que espera turno de CPU se registra como `ON CPU`.

- **DB CPU** (time model) mide CPU realmente consumida (proviene del sistema operativo).
- **ASH ON CPU** mide sesiones que "quieren" o "están usando" CPU.

Si ASH `ON CPU` es claramente mayor que DB CPU, la diferencia es **tiempo en cola de CPU**: el sistema está saturado de CPU. Enterprise Manager representa esto como "CPU Wait". Es una técnica de diagnóstico muy útil.

### 7.4 Ejemplos ilustrativos (Oracle)

#### Proporción de CPU en el tiempo de base de datos

```sql
SELECT stat_name,
       ROUND(value / 1e6, 1) AS segundos
FROM   v$sys_time_model
WHERE  stat_name IN ('DB time', 'DB CPU', 'background cpu time',
                     'parse time elapsed', 'hard parse elapsed time',
                     'sql execute elapsed time', 'PL/SQL execution elapsed time')
ORDER  BY value DESC;
```

**Qué representa:** acumulado desde el arranque de la instancia (en microsegundos, convertido a segundos). Para análisis se usan diferencias entre dos momentos, como hacen los informes AWR. Un `hard parse elapsed time` relevante respecto a DB CPU señala falta de variables bind o invalidaciones frecuentes de cursores.

#### Sentencias por consumo de CPU

```sql
SELECT sql_id,
       executions,
       ROUND(cpu_time / 1e6, 1)                                AS cpu_seg,
       ROUND(elapsed_time / 1e6, 1)                            AS elapsed_seg,
       buffer_gets,
       ROUND(buffer_gets / NULLIF(executions, 0))              AS gets_por_ejec,
       ROUND(cpu_time / NULLIF(executions, 0) / 1000, 2)       AS cpu_ms_por_ejec
FROM   v$sqlstats
ORDER  BY cpu_time DESC
FETCH  FIRST 10 ROWS ONLY;
```

**Propósito:** identificar las sentencias que concentran la CPU. `BUFFER_GETS` (lecturas lógicas) suele correlacionar fuertemente con `CPU_TIME`. Si `CPU_TIME ≈ ELAPSED_TIME`, la sentencia es CPU-bound. `V$SQLSTATS` es preferible a `V$SQL` para consultas frecuentes porque su acceso genera menos contención.

#### Perfil de ASH: CPU frente a esperas

```sql
-- Requiere licencia Diagnostics Pack
SELECT NVL(wait_class, 'CPU')       AS clase,
       COUNT(*)                     AS muestras,
       ROUND(100 * RATIO_TO_REPORT(COUNT(*)) OVER (), 1) AS pct
FROM   v$active_session_history
WHERE  sample_time > SYSTIMESTAMP - INTERVAL '30' MINUTE
GROUP  BY NVL(wait_class, 'CPU')
ORDER  BY muestras DESC;
```

**Qué representa:** cada muestra equivale aproximadamente a un segundo de una sesión activa. Dividiendo las muestras `CPU` entre los segundos del intervalo (1.800) se obtienen las sesiones medias en CPU, que se comparan con `CPU_COUNT`.

#### CPU del servidor desde la base de datos

```sql
SELECT stat_name, value
FROM   v$osstat
WHERE  stat_name IN ('NUM_CPUS', 'NUM_CPU_CORES', 'NUM_CPU_SOCKETS',
                     'BUSY_TIME', 'IDLE_TIME', 'USER_TIME', 'SYS_TIME',
                     'IOWAIT_TIME', 'LOAD', 'OS_CPU_WAIT_TIME');
```

**Qué representa:** estadísticas del sistema operativo recogidas por Oracle (tiempos en centésimas de segundo, acumulados). Permite ver la topología (sockets, núcleos, CPU lógicas) y el reparto de CPU sin acceso al servidor. Su histórico está en `DBA_HIST_OSSTAT`.

#### Hard parsing

```sql
SELECT name, value
FROM   v$sysstat
WHERE  name IN ('parse count (total)', 'parse count (hard)',
                'parse count (failures)', 'execute count');
```

**Interpretación:** una proporción alta de `parse count (hard)` respecto a `execute count` en un sistema OLTP indica sentencias con literales que impiden reutilizar cursores. El parámetro `CURSOR_SHARING = FORCE` puede mitigar el síntoma, pero la solución estructural es usar variables bind en la aplicación.

### 7.5 Control de CPU en Oracle

#### Resource Manager

Reparte la CPU entre grupos de consumidores (*consumer groups*) según un **plan de recursos**. Cuando la CPU está saturada, las sesiones de baja prioridad esperan en el evento **`resmgr:cpu quantum`**, que indica que Resource Manager está limitando su uso. Es la forma de proteger la carga crítica cuando no hay CPU para todos.

#### Instance caging

Limita la CPU que una instancia puede usar en un servidor compartido por varias instancias:

```sql
ALTER SYSTEM SET cpu_count = 8 SCOPE = BOTH;
ALTER SYSTEM SET resource_manager_plan = 'DEFAULT_PLAN' SCOPE = BOTH;
```

**Qué representa:** con un plan de recursos activo, la instancia no usará más de 8 CPU aunque el servidor tenga más. Útil en consolidación para evitar que una instancia monopolice el servidor. En multitenant existen además límites de CPU por PDB (`CPU_COUNT` y `CPU_MIN_COUNT` a nivel de PDB en versiones recientes, y directivas de plan de CDB).

#### Ejecución en paralelo

Parámetros como `PARALLEL_MAX_SERVERS`, `PARALLEL_DEGREE_POLICY` (con `AUTO` se habilita el grado automático y el encolado de sentencias paralelas) y `PARALLEL_DEGREE_LIMIT` controlan cuánta CPU puede usar el paralelismo. El encolado (*statement queuing*) evita que muchas consultas paralelas simultáneas saturen la CPU.

### 7.6 Causas frecuentes de CPU alta en Oracle

| Causa | Indicio |
|---|---|
| Sentencias con muchos `buffer_gets` | Top SQL por CPU en AWR; `gets_por_ejec` alto |
| Hard parsing excesivo | `hard parse elapsed time` alto; esperas en library cache |
| Hot blocks | Esperas en `latch: cache buffers chains` con CPU alta |
| Contención de mutex en cursores | `cursor: pin S`, `library cache: mutex X` |
| Lógica PL/SQL fila a fila | `PL/SQL execution elapsed time` alto, cambios de contexto SQL↔PL/SQL |
| Paralelismo descontrolado | Muchos procesos `Pnnn` activos; colas de CPU |
| CPU saturada | ASH ON CPU >> DB CPU; `resmgr:cpu quantum` si hay Resource Manager |

---

## 8. Comparación entre motores

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Tiempo de CPU por sentencia | No nativo; aproximaciones o extensiones | `CPU_TIME` en `V$SQL`/`V$SQLSTATS` |
| Modelo de tiempo | No existe equivalente nativo a DB time | `V$SYS_TIME_MODEL` (DB time, DB CPU) |
| Detección de sesiones en CPU | `state = 'active'` sin `wait_event` | ASH `SESSION_STATE = 'ON CPU'` |
| Caché de planes | Por sesión (sentencias preparadas) | Compartida (library cache) |
| Contención interna | Spinlocks, LWLocks | Latches, mutexes |
| Limitar CPU | Sin gestor nativo; cgroups del SO, pooling, límites de paralelismo | Resource Manager, instance caging, límites por PDB |
| Compilación de expresiones | JIT con LLVM (PG 11+) | Ejecución nativa de PL/SQL (`PLSQL_CODE_TYPE = NATIVE`), no JIT de expresiones SQL |
| Paralelismo | Parallel query, mantenimiento paralelo | Parallel execution con DOP automático y encolado |

---

## 9. Enfoque profesional DBA

- **Conocer la topología:** sockets, núcleos físicos, SMT, NUMA, frecuencia, tipo de instancia cloud. Sin esto, los porcentajes de CPU no se interpretan bien.
- **Distinguir utilización de saturación:** vigilar run queue, ASH ON CPU vs DB CPU, sesiones `CPU*` frente a núcleos.
- **Medir CPU por unidad de trabajo:** CPU por transacción, lecturas lógicas por ejecución. Detectar regresiones antes de que saturen.
- **Atacar la causa antes que el síntoma:** la mayor parte de la CPU excesiva proviene de SQL ineficiente, falta de bind variables o diseño fila a fila. Añadir núcleos solo traslada el problema (y en Oracle encarece las licencias).
- **Proteger los procesos críticos:** cuando la CPU se satura, también se retrasan el escritor de logs, la replicación y el mantenimiento. Controlar el paralelismo y priorizar con Resource Manager (Oracle) o con pooling y límites (PostgreSQL).
- **Gestionar conexiones:** muchas sesiones activas simultáneas no aumentan el throughput más allá de un punto; aumentan la contención y los cambios de contexto.
- **Revisar el entorno virtual:** steal time, créditos de CPU, afinidad NUMA de la VM.
- **Usar las herramientas correctas:** AWR/ASH/ADDM (con licencia) o Statspack en Oracle; muestreo de `pg_stat_activity`, `pg_stat_statements` y herramientas del SO en PostgreSQL.

---

## 10. Consideraciones técnicas

- **iowait no es CPU ocupada.** Confundirlo lleva a comprar CPU cuando el problema es el almacenamiento.
- **El load average de Linux incluye procesos en E/S.** No es una medida pura de CPU.
- **Los porcentajes en VMs y contenedores pueden engañar:** la CPU del contenedor puede estar limitada por cgroups (*CPU throttling*) aunque el host tenga CPU libre.
- **El hyperthreading infla la capacidad aparente.**
- **Más paralelismo no es siempre mejor:** reduce la latencia de una consulta a costa de la capacidad total.
- **El tuning de CPU debe medirse por throughput y latencia**, no por porcentaje de CPU: bajar la CPU de 90 % a 60 % sin mejorar tiempos ni capacidad no es necesariamente un éxito; subirla porque el sistema procesa más trabajo puede serlo.
- **Gestión de energía:** perfiles de ahorro de energía (gobernador `powersave`, estados C profundos) pueden aumentar latencias; en servidores de base de datos suele preferirse un perfil de rendimiento.
- **Licenciamiento Oracle:** la forma de limitar CPU con efecto en licencias depende de la política de *partitioning* de Oracle; limitar `CPU_COUNT` no reduce por sí mismo las licencias necesarias.

---

## 11. Resumen conceptual

- La CPU ejecuta el trabajo de la base de datos: lecturas lógicas, parsing, evaluación de expresiones, sorts, hashes, lógica procedimental y coordinación de concurrencia.
- **Utilización ≠ saturación:** la saturación se ve en la cola de ejecución (run queue), no solo en el porcentaje.
- **Tiempo transcurrido = CPU + esperas.** Si domina la CPU, la mejora pasa por hacer menos trabajo.
- Las **lecturas lógicas** son la principal fuente de CPU en OLTP; reducirlas con buenos planes e índices es la palanca más efectiva.
- Una consulta serial usa **un núcleo**; el paralelismo reduce latencia a cambio de más CPU total.
- La **contención** (spinlocks, latches, LWLocks, mutexes) consume CPU sin trabajo útil: CPU alta con throughput estancado es su firma.
- **PostgreSQL:** proceso por conexión, CPU por consulta no nativa; se infiere con `pg_stat_activity` (sesiones sin wait event), `pg_stat_statements` (lecturas lógicas) y herramientas del SO. Vigilar JIT, paralelismo y número de conexiones activas.
- **Oracle:** time model (DB time, DB CPU), `CPU_TIME` por SQL, ASH ON CPU; comparar ASH CPU con DB CPU revela la cola de CPU. Resource Manager e instance caging controlan el reparto.
- iowait, load average, SMT y steal time son métricas que deben interpretarse con cuidado.

---

## 12. Referencias y documentación

### PostgreSQL

- [Parallel Query](https://www.postgresql.org/docs/current/parallel-query.html)
- [Resource Consumption — Asynchronous Behavior (paralelismo, workers)](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-ASYNC-BEHAVIOR)
- [Just-in-Time Compilation (JIT)](https://www.postgresql.org/docs/current/jit.html)
- [pg_stat_activity y Wait Events](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [PREPARE y plan_cache_mode](https://www.postgresql.org/docs/current/sql-prepare.html)
- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

### Oracle Database

- [Oracle Database 19c Performance Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [V$SYS_TIME_MODEL (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SYS_TIME_MODEL.html)
- [V$ACTIVE_SESSION_HISTORY (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ACTIVE_SESSION_HISTORY.html)
- [V$OSSTAT (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-OSSTAT.html)
- [Managing Resources with Oracle Database Resource Manager (Administrator's Guide)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-resources-with-oracle-database-resource-manager.html)
- [Oracle Database 19c VLDB and Partitioning Guide — Parallel Execution](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 23ai Performance Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/)

### Sistema operativo y metodología

- [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html)
- [Brendan Gregg — The USE Method](https://www.brendangregg.com/usemethod.html)
- [Linux kernel documentation — CFS Scheduler](https://docs.kernel.org/scheduler/sched-design-CFS.html)

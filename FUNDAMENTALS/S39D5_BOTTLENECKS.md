# Semana 39 · Día 5 — Performance Engineering: Bottlenecks

> **Módulo:** Performance Engineering
> **Tema:** Bottlenecks (cuellos de botella): identificación, análisis y resolución
> **Motores de referencia:** PostgreSQL 16/17/18 y Oracle Database 19c / 23ai (las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **cuello de botella** (*bottleneck*) es el recurso o componente que **limita el rendimiento del sistema completo**: el primero que se satura al aumentar la carga y el que determina el throughput máximo y el tiempo de respuesta. Mejorar cualquier otro componente no mejora el sistema mientras ese cuello persista.

El nombre procede de la analogía de la botella: no importa lo ancha que sea la botella, el caudal lo determina el cuello.

### 1.2 Propósito e importancia

Durante esta semana se estudiaron por separado la planificación de capacidad, la CPU, la RAM y la E/S. Este tema los integra: en un sistema real, la pregunta no es "¿cómo está la CPU?" sino **"¿qué está limitando ahora mismo a este sistema o a esta transacción?"**.

- Optimizar lo que no es el cuello de botella **no produce mejora** (y consume tiempo y presupuesto).
- Los cuellos de botella **se desplazan**: al resolver uno, aparece el siguiente.
- No todos los cuellos son recursos físicos: muchos son **lógicos** (locks, serialización, diseño de la aplicación).
- Un DBA profesional se distingue por un **método de diagnóstico** que llega a la causa raíz de forma sistemática, en lugar de probar ajustes al azar.

### 1.3 Contexto

Este tema aplica las leyes operacionales (día 1), y las métricas de CPU (día 2), memoria (día 3) y E/S (día 4) a la tarea de **diagnóstico**. Las herramientas son las mismas; lo nuevo es el **razonamiento** que las conecta.

---

## 2. Fundamentos y conceptos

### 2.1 El cuello de botella en términos de colas

Recordando la ley de demanda de servicio (día 1):

```text
Xmax = 1 / Dmax
```

El throughput máximo del sistema está limitado por el recurso con mayor demanda de servicio por transacción. Si cada transacción necesita 4 ms de un disco y 2 ms de CPU, el disco limita a 250 transacciones/s por mucho que sobre CPU.

Al aumentar la carga:

1. La utilización del recurso cuello de botella se acerca al 100 %.
2. Se forma cola delante de él.
3. El tiempo de respuesta crece de forma no lineal.
4. El throughput deja de crecer (meseta) aunque llegue más carga.
5. Los demás recursos **parecen infrautilizados**, porque el trabajo está esperando en la cola del cuello.

### 2.2 Teoría de las restricciones aplicada

La **teoría de las restricciones** (*Theory of Constraints*, Goldratt) propone un ciclo aplicable al rendimiento:

1. **Identificar** la restricción.
2. **Explotarla:** sacarle el máximo (eliminar trabajo innecesario que la consume).
3. **Subordinar** lo demás a ella (no enviarle más trabajo del que puede procesar: control de admisión, pooling).
4. **Elevarla:** aumentar su capacidad (más recursos, rediseño).
5. **Repetir:** buscar la nueva restricción.

En bases de datos, el paso 2 (reducir el trabajo que llega al recurso limitante, por ejemplo con tuning SQL) suele ser más barato y efectivo que el paso 4 (comprar hardware).

### 2.3 Síntoma frente a causa

| Síntoma observado | Posibles causas reales |
|---|---|
| CPU al 100 % | SQL ineficiente, falta de bind variables, spinning por contención, paralelismo excesivo, carga real legítima |
| E/S de lectura alta | Memoria insuficiente, planes con full scans innecesarios, índices faltantes, estadísticas desactualizadas |
| E/S de escritura alta | Checkpoints frecuentes, sorts desbordados a disco, commits por fila, bloat |
| Muchas sesiones bloqueadas | Una transacción larga que mantiene locks, diseño de aplicación con filas calientes |
| Memoria agotada | Exceso de conexiones, `work_mem`/PGA mal dimensionados, fugas |

El error más común es **actuar sobre el síntoma**: añadir CPU porque está al 100 % cuando la causa es una consulta sin índice que hace 10.000 veces más trabajo del necesario.

### 2.4 Tipos de cuellos de botella

| Tipo | Ejemplos |
|---|---|
| **Recursos físicos** | CPU, memoria, E/S de almacenamiento, red |
| **Recursos lógicos del motor** | Locks de filas/tablas, latches, LWLocks, mutexes, buffers concretos ("bloques calientes"), escritura del log |
| **Límites configurados** | `max_connections`, `PROCESSES`, pools de conexiones, límites de paralelismo, cuotas en la nube |
| **Diseño de aplicación** | Muchas idas y vueltas por transacción (*chatty*), patrón N+1, procesamiento fila a fila, commits por fila, transacciones largas, secuencias o contadores centralizados |
| **Diseño de datos** | Falta de índices, tipos de datos inadecuados, ausencia de particionamiento, filas calientes |
| **Externos** | Red entre aplicación y base de datos, servidor de aplicaciones saturado, almacenamiento compartido con otros sistemas |

### 2.5 Cuellos globales y cuellos locales

- **Global:** afecta a todo el sistema (CPU del servidor saturada, almacenamiento saturado).
- **Local:** afecta a una transacción o funcionalidad concreta (una consulta con mal plan, un lock sobre una fila concreta), mientras el resto del sistema funciona bien.

El diagnóstico debe empezar por **delimitar el alcance**: ¿todo va lento, o solo una funcionalidad, un usuario, una franja horaria?

---

## 3. Metodologías de diagnóstico

### 3.1 Análisis basado en tiempo (*time-based analysis*)

Principio: **el rendimiento se mide en tiempo, y el tiempo se puede descomponer**. Para cualquier operación lenta:

```text
Tiempo de respuesta = Σ (tiempo en CPU) + Σ (tiempo en cada tipo de espera)
```

Se identifica el componente que más tiempo aporta y se actúa sobre él. Es la base del **Oracle Wait Interface**, del método **Method R** (Cary Millsap: optimizar la tarea que importa al negocio, midiendo su perfil de tiempo) y del análisis de **DB time** en Oracle.

Ventaja: evita el "tuning por ratios". Si el 85 % del tiempo de una transacción es `log file sync`, mejorar la caché de datos es irrelevante.

### 3.2 Método USE (Brendan Gregg)

Para cada recurso, revisar:

- **U**tilization: ¿cuánto tiempo está ocupado?
- **S**aturation: ¿hay trabajo en cola?
- **E**rrors: ¿hay errores (de disco, de red, de asignación de memoria)?

Es un método sistemático que **recorre todos los recursos** para no pasar por alto ninguno. Muy útil a nivel de servidor y sistema operativo.

| Recurso | Utilización | Saturación | Errores |
|---|---|---|---|
| CPU | `%usr + %sys` | Run queue (`vmstat r`), ASH CPU > DB CPU | — |
| Memoria | Memoria usada / disponible | Swap, reclamación de páginas, OOM | Fallos de asignación, OOM killer |
| Almacenamiento | IOPS/MB/s frente a límites | Cola (`aqu-sz`), latencia creciente, throttling cloud | Errores de E/S en `dmesg` |
| Red | MB/s frente a capacidad | Retransmisiones, colas de interfaz | Errores y descartes de paquetes |

### 3.3 Método RED (orientado a servicio)

Para cada servicio o funcionalidad:

- **R**ate: peticiones por segundo.
- **E**rrors: peticiones con error.
- **D**uration: distribución del tiempo de respuesta.

Complementa al USE: el USE mira los recursos; el RED, la experiencia del usuario. Un buen diagnóstico conecta ambos.

### 3.4 Enfoque descendente (*top-down*)

```text
1. Experiencia del usuario / SLO        ¿qué está lento, desde cuándo, para quién?
        │
2. Nivel de aplicación                  ¿el tiempo está en la base de datos o fuera?
        │
3. Nivel de base de datos               DB time / sesiones activas: CPU vs esperas
        │
4. Clase de espera / recurso            E/S, concurrencia, commit, red, configuración
        │
5. Sentencia / objeto / sesión          qué SQL, qué tabla, qué bloque, qué sesión
        │
6. Causa raíz                           plan, diseño, configuración, capacidad
```

Cada nivel **acota** el siguiente. Saltarse niveles (ir directamente a cambiar parámetros) suele llevar a conclusiones erróneas.

### 3.5 Comparación con la línea base

Una métrica aislada rara vez dice algo; comparada con un periodo "bueno" es reveladora:

- ¿Qué cambió? (despliegue, volumen de datos, plan de ejecución, configuración, infraestructura).
- ¿Qué sentencias aparecen ahora en el top que antes no estaban?
- ¿Qué tipo de espera ha crecido?

En Oracle, los **informes AWR comparativos** (*AWR Compare Periods*) y las **baselines** facilitan este análisis; en PostgreSQL requiere disponer de histórico propio (instantáneas de `pg_stat_statements`, monitorización externa).

---

## 4. Funcionamiento interno: cómo se manifiestan los cuellos en el motor

### 4.1 Instrumentación de esperas

Ambos motores registran **en qué está esperando** cada sesión cuando no usa CPU. Esta instrumentación es la herramienta principal de diagnóstico.

- Una sesión **activa** está en uno de dos estados: **en CPU** (o en la cola de CPU) o **esperando** un evento concreto.
- Muestreando periódicamente el estado de todas las sesiones activas se obtiene un **perfil de carga**: cuántas sesiones, de media, están en cada estado. Es la base de ASH (Oracle) y de las herramientas de muestreo de `pg_stat_activity` (PostgreSQL).

```text
Sesiones activas medias (AAS) en un intervalo = Σ muestras / número de instantes muestreados

Ejemplo (muestreo cada segundo durante 60 s, 16 CPU):
  CPU                         480 muestras → 8,0 sesiones
  E/S (lectura de datos)      900 muestras → 15,0 sesiones
  Lock de fila                 60 muestras → 1,0 sesiones
  ------------------------------------------------------
  Total                                       24,0 sesiones activas
```

**Interpretación:** con 16 CPU, la CPU no es el límite (8 sesiones de media). El componente dominante son las esperas de lectura: el cuello está en la E/S o en la causa que la genera (memoria, planes).

### 4.2 Esperas inactivas frente a esperas activas

No todas las esperas son problemas:

- **Esperas inactivas** (*idle*): la sesión espera que el cliente envíe trabajo (`SQL*Net message from client` en Oracle; `ClientRead` en PostgreSQL para sesiones `idle`). No forman parte del tiempo de base de datos.
- **Excepción importante:** en PostgreSQL, una sesión **`idle in transaction`** está esperando al cliente **con una transacción abierta**: no consume recursos activamente, pero mantiene locks y snapshots que bloquean a otras sesiones e impiden a VACUUM limpiar filas muertas. Es un cuello de botella frecuente originado en la aplicación.

### 4.3 Cadena de bloqueo

Cuando una sesión A mantiene un lock y otras sesiones lo necesitan, se forma una **cadena**: B espera a A, C espera a B... El tiempo de todas ellas depende de lo que haga A. A menudo **A no está haciendo nada** (está inactiva con la transacción abierta) o está esperando algo externo. El diagnóstico debe llegar hasta la **sesión raíz** del bloqueo.

### 4.4 Efecto cascada

Un cuello en un recurso compartido puede provocar síntomas en otros:

1. El almacenamiento se ralentiza (por ejemplo, un backup).
2. El commit tarda más (`log file sync`, `WALSync`).
3. Las transacciones duran más y mantienen locks más tiempo.
4. Aumentan las esperas por locks y el número de sesiones activas (ley de Little: `N = X × R`).
5. La aplicación abre más conexiones para compensar.
6. Aumentan el consumo de memoria y la contención de CPU.

El síntoma visible (conexiones agotadas, CPU alta) está lejos de la causa (E/S lenta). Por eso se busca **el primer evento en el tiempo** y la **dependencia causal**, no el síntoma más llamativo.

---

## 5. Conceptos técnicos importantes

### 5.1 Contención

Es la competencia de varias sesiones por un mismo recurso lógico. Se manifiesta como esperas en locks, latches o mutexes, y escala mal: duplicar la concurrencia puede más que duplicar el tiempo de espera.

Causas típicas:

- **Filas calientes:** una fila actualizada por muchas transacciones (contador, saldo global, tabla de secuencias propia).
- **Bloques calientes:** muchas sesiones leyendo o modificando el mismo bloque (índice sobre una columna con valores crecientes, donde todas las inserciones van al último bloque hoja).
- **Estructuras compartidas:** caché de sentencias, tablas hash de buffers, gestión de locks.

### 5.2 Serialización

Puntos en los que el trabajo se ejecuta uno a uno por diseño: escritura del log en el commit, ciertas operaciones DDL, secuencias sin caché, tareas batch procesadas en un único hilo. Limitan la escalabilidad según la ley de Amdahl (día 1).

### 5.3 Cuellos de botella de la aplicación

| Patrón | Efecto | Indicio en la base de datos |
|---|---|---|
| **N+1 consultas** | Una consulta por cada elemento de una lista | Muchísimas ejecuciones de una sentencia simple; tiempo dominado por red |
| **Chatty** | Muchas idas y vueltas pequeñas | Esperas de cliente/red altas en sesiones activas; latencia de red multiplicada |
| **Fila a fila** | Bucles en lugar de operaciones de conjunto | Ejecuciones masivas, alto consumo de CPU en parsing/ejecución |
| **Commit por fila** | Un commit por cada registro | Muchas esperas de commit (`log file sync`, `WALSync`) |
| **Transacciones largas** | Locks y snapshots retenidos | Bloqueos, bloat (PostgreSQL), crecimiento de undo y `ORA-01555` (Oracle) |
| **Pools de conexiones mal dimensionados** | Demasiadas sesiones activas | Contención de CPU, LWLocks/latches, presión de memoria |

### 5.4 El cuello de botella "invisible": fuera de la base de datos

Si el tiempo que la base de datos dedica a una petición es pequeño respecto al tiempo de respuesta total que percibe el usuario, el cuello está fuera: aplicación, red, balanceadores, servicios externos. El DBA debe **demostrarlo con datos** (tiempo de base de datos por petición frente a tiempo total) en lugar de suponerlo.

### 5.5 Anti-patrones de diagnóstico

- **Tuning por ratios:** perseguir un buffer cache hit ratio del 99 % sin relacionarlo con el tiempo de respuesta.
- **Cambiar varios parámetros a la vez:** impide saber qué tuvo efecto.
- **Diagnosticar con medias de 24 horas:** diluye el problema de 15 minutos.
- **Confiar en "siempre fue así":** sin línea base no se puede afirmar.
- **Reiniciar como solución:** puede aliviar el síntoma temporalmente (cachés frías, sesiones cerradas) y destruir la evidencia necesaria para encontrar la causa.

---

## 6. Cuellos de botella en PostgreSQL

### 6.1 Instrumentación disponible

| Herramienta | Uso |
|---|---|
| **`pg_stat_activity`** | Estado actual de cada sesión: `state`, `wait_event_type`, `wait_event`, `query`, `xact_start`, `backend_type` |
| **Tipos de wait event** | `Activity`, `BufferPin`, `Client`, `Extension`, `InjectionPoint` (PG 17+), `IO`, `IPC`, `Lock`, `LWLock`, `Timeout` |
| **`pg_locks`** y **`pg_blocking_pids(pid)`** | Locks concedidos y en espera; sesiones bloqueadoras |
| **`pg_stat_statements`** | Consumo acumulado por sentencia normalizada |
| **`pg_stat_io`**, **`pg_stat_wal`**, **`pg_stat_checkpointer`** | E/S, WAL y checkpoints |
| **`pg_stat_user_tables`** | Escaneos secuenciales, tuplas muertas, último (auto)vacuum/analyze |
| **`pg_stat_replication`**, **`pg_stat_progress_*`** | Retraso de réplicas; progreso de VACUUM, CREATE INDEX, ANALYZE, COPY |
| **`auto_explain`** | Registrar planes de sentencias que superan un umbral |
| **Parámetros de log** | `log_min_duration_statement`, `log_lock_waits`, `log_temp_files`, `log_checkpoints`, `log_autovacuum_min_duration` |
| **Extensiones de muestreo** | Por ejemplo `pg_wait_sampling` (terceros) para un perfil histórico de esperas al estilo ASH |

PostgreSQL **no tiene un ASH nativo**: el estado de `pg_stat_activity` es instantáneo. Para perfiles en el tiempo se necesita muestrear (herramientas de monitorización o extensiones).

### 6.2 Cuellos de botella característicos de PostgreSQL

| Cuello | Manifestación | Causas habituales |
|---|---|---|
| **Bloqueos de filas/tablas** | `wait_event_type = 'Lock'` (`transactionid`, `tuple`, `relation`) | Transacciones largas, `idle in transaction`, filas calientes, DDL en horario productivo |
| **Escritura de WAL** | `LWLock:WALWrite`, `IO:WALSync`, `IO:WALWrite` | Almacenamiento de WAL lento, commits muy frecuentes |
| **Lecturas de datos** | `IO:DataFileRead` | Working set mayor que la caché, planes con escaneos innecesarios |
| **Mapeo de buffers** | `LWLock:BufferMapping` | Mucha rotación de buffers con alta concurrencia; caché pequeña |
| **Contención de buffer** | `LWLock:BufferContent`, `BufferPin` | Bloques calientes (p. ej., páginas de índice con muchas inserciones concurrentes) |
| **Gestor de locks** | `LWLock:LockManager` | Muchas particiones o índices tocados por consulta con alta concurrencia (agotamiento de ranuras *fast-path*; PG 18 amplió su capacidad) |
| **Subtransacciones** | `LWLock:SubtransSLRU` / `SubtransBuffer` | Más de 64 subtransacciones (savepoints, bloques `EXCEPTION` en PL/pgSQL) por transacción; afecta especialmente a réplicas |
| **Multixacts** | `LWLock:MultiXact*` | Muchas sesiones bloqueando filas compartidas (`SELECT ... FOR SHARE`, claves foráneas) |
| **Autovacuum insuficiente** | Bloat, crecimiento de `n_dead_tup`, edad de XID creciente | Transacciones largas que impiden limpiar, parámetros conservadores, slots de replicación |
| **Checkpoints** | Picos de E/S periódicos, `num_requested` alto | `max_wal_size` pequeño, almacenamiento insuficiente |
| **Conexiones** | `FATAL: sorry, too many clients already`, muchas sesiones `CPU*` | Falta de pooler, pools de aplicación grandes |
| **Archivos temporales** | `IO:BufFileRead/Write`, `temp_bytes` alto | `work_mem` insuficiente para cargas concretas, consultas que ordenan grandes volúmenes |

### 6.3 Ejemplos ilustrativos (PostgreSQL)

#### Perfil instantáneo de la actividad

```sql
SELECT COALESCE(wait_event_type, 'CPU*')     AS tipo,
       COALESCE(wait_event, '-')             AS evento,
       state,
       count(*)                              AS sesiones
FROM   pg_stat_activity
WHERE  backend_type = 'client backend'
  AND  state <> 'idle'
  AND  pid <> pg_backend_pid()
GROUP  BY 1, 2, 3
ORDER  BY sesiones DESC;
```

**Qué representa:** la "foto" de en qué están las sesiones no inactivas. Incluye `idle in transaction`, que aparece con `wait_event = 'ClientRead'`. Repetida cada pocos segundos durante un incidente, muestra el patrón dominante.

#### Cadena de bloqueos

```sql
SELECT bloqueada.pid                              AS pid_bloqueada,
       left(bloqueada.query, 60)                  AS consulta_bloqueada,
       now() - bloqueada.query_start              AS esperando,
       bloqueadora.pid                            AS pid_bloqueadora,
       bloqueadora.state                          AS estado_bloqueadora,
       now() - bloqueadora.xact_start             AS antiguedad_tx_bloqueadora,
       left(bloqueadora.query, 60)                AS ultima_consulta_bloqueadora
FROM   pg_stat_activity bloqueada
CROSS  JOIN LATERAL unnest(pg_blocking_pids(bloqueada.pid)) AS b(pid)
JOIN   pg_stat_activity bloqueadora ON bloqueadora.pid = b.pid
ORDER  BY esperando DESC;
```

**Interpretación:** si la sesión bloqueadora está en estado `idle in transaction` con una transacción de 40 minutos, la causa es la aplicación (una transacción que no se confirmó), no la base de datos. La columna `query` de una sesión inactiva muestra la **última** sentencia ejecutada, no necesariamente la que tomó el lock. `pg_blocking_pids()` es relativamente costosa; se usa en diagnóstico, no en monitorización de alta frecuencia.

#### Transacciones antiguas

```sql
SELECT pid, usename, application_name, state,
       now() - xact_start  AS duracion_tx,
       backend_xmin,
       left(query, 80)     AS ultima_consulta
FROM   pg_stat_activity
WHERE  xact_start IS NOT NULL
ORDER  BY xact_start
LIMIT  10;
```

**Qué representa:** las transacciones más antiguas. Una transacción larga retiene su **horizonte `xmin`**, lo que impide a VACUUM eliminar filas muertas más recientes en **todas** las tablas: es causa frecuente de bloat y degradación progresiva. Parámetros como `idle_in_transaction_session_timeout` y `transaction_timeout` (PG 17+) limitan este riesgo.

#### Registro automático de esperas y planes lentos

```ini
# postgresql.conf — instrumentación para diagnóstico (valores ilustrativos)
log_min_duration_statement = 1000    # registrar sentencias de más de 1 s
log_lock_waits             = on      # registrar esperas de lock que superan deadlock_timeout
deadlock_timeout           = 1s
log_temp_files             = 10MB
log_checkpoints            = on
log_autovacuum_min_duration = 10s

shared_preload_libraries   = 'pg_stat_statements,auto_explain'
auto_explain.log_min_duration = 2000  # registrar el plan de sentencias de más de 2 s
auto_explain.log_analyze      = on    # incluye tiempos reales (añade sobrecarga)
auto_explain.log_buffers      = on
```

**Propósito:** dejar evidencia para el análisis posterior. Muchos incidentes son breves y no se pueden diagnosticar en vivo; el log es el registro histórico. `auto_explain.log_analyze` tiene coste, porque instrumenta todas las ejecuciones; debe evaluarse antes de activarlo en sistemas de alta carga.

---

## 7. Cuellos de botella en Oracle Database

### 7.1 Instrumentación disponible

| Herramienta | Uso | Licencia |
|---|---|---|
| **Wait interface** (`V$SESSION`, `V$SESSION_WAIT`, `V$SYSTEM_EVENT`, `V$SESSION_EVENT`) | Esperas actuales y acumuladas | Incluida |
| **Time model** (`V$SYS_TIME_MODEL`) | DB time, DB CPU, parse, etc. | Incluida |
| **ASH** (`V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_ACTIVE_SESS_HISTORY`) | Muestreo de sesiones activas cada segundo; histórico cada 10 s | Diagnostics Pack |
| **AWR** e informes AWR / AWR Compare | Instantáneas periódicas, Top Timed Events, Top SQL | Diagnostics Pack |
| **ADDM** | Análisis automático de cada periodo AWR con hallazgos y recomendaciones | Diagnostics Pack |
| **SQL Monitor** | Ejecución detallada en tiempo real de sentencias largas o paralelas | Tuning Pack |
| **Statspack** | Alternativa a AWR sin licencia adicional | Incluida |
| **Trazas SQL extendidas** (evento 10046 / `DBMS_MONITOR`) + `tkprof` | Perfil exacto de tiempo de una sesión | Incluida |
| **`V$SESSION.BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION`** | Cadenas de bloqueo | Incluida |

### 7.2 Clases de espera

Oracle agrupa los eventos en **clases** (`WAIT_CLASS`), que orientan el diagnóstico:

| Clase | Ejemplos de eventos | Dirección del diagnóstico |
|---|---|---|
| **User I/O** | `db file sequential read`, `db file scattered read`, `direct path read` | Planes de ejecución, memoria, almacenamiento |
| **System I/O** | `log file parallel write`, `db file parallel write`, `control file parallel write` | Almacenamiento, procesos de fondo |
| **Commit** | `log file sync` | Latencia de redo, frecuencia de commits |
| **Concurrency** | `buffer busy waits`, `latch: cache buffers chains`, `library cache: mutex X`, `cursor: pin S wait on X` | Bloques calientes, parsing, contención de memoria compartida |
| **Application** | `enq: TX - row lock contention`, `enq: TM - contention` | Diseño de la aplicación, bloqueos, claves foráneas sin índice |
| **Configuration** | `log file switch (...)`, `free buffer waits`, `enq: HW - contention` | Dimensionamiento de redo, caché, espacio |
| **Cluster** | `gc buffer busy acquire/release`, `gc cr request` | Oracle RAC: bloques compartidos entre instancias |
| **Network** | `SQL*Net more data to client` | Volumen de datos transferido, red |
| **Scheduler** | `resmgr:cpu quantum` | Resource Manager limitando CPU |
| **Idle** | `SQL*Net message from client` | No es tiempo de base de datos |

### 7.3 Cuellos de botella característicos de Oracle

| Evento / síntoma | Interpretación | Causas habituales |
|---|---|---|
| **`enq: TX - row lock contention`** | Sesiones esperando una fila bloqueada por otra transacción | Transacciones largas, filas calientes, falta de commit en la aplicación |
| **`enq: TM - contention`** | Lock a nivel de tabla | Típicamente **claves foráneas sin índice** al borrar/actualizar en la tabla padre |
| **`enq: TX - index contention`** | División de bloques de índice con alta concurrencia | Índices sobre secuencias o fechas crecientes con muchas inserciones (bloque "derecho" caliente) |
| **`buffer busy waits`** | Sesiones esperando un buffer que otra está usando | Bloques calientes de tabla, índice o segmento |
| **`latch: cache buffers chains`** | Contención en cadenas hash del buffer cache | Bloques muy leídos por muchas sesiones; SQL con lecturas lógicas excesivas |
| **`library cache: mutex X`, `cursor: pin S wait on X`** | Contención en cursores | Hard parsing, invalidaciones, sentencias extremadamente frecuentes |
| **`log file sync`** | Espera del commit | E/S de redo lenta, commits excesivos, LGWR sin CPU |
| **`free buffer waits`** | No hay buffers libres | DBWn lento (E/S de escritura), caché insuficiente |
| **`enq: HW - contention`** | Contención al mover el High Water Mark | Inserciones masivas concurrentes sobre el mismo segmento |
| **`resmgr:cpu quantum`** | CPU limitada por Resource Manager | CPU saturada o plan de recursos restrictivo |
| **`gc ...` (RAC)** | Transferencias de bloques entre instancias | Afinidad de carga deficiente, bloques calientes compartidos |

### 7.4 Ejemplos ilustrativos (Oracle)

#### Perfil de carga reciente con ASH

```sql
-- Requiere Diagnostics Pack
SELECT NVL(wait_class, 'CPU')                         AS clase,
       NVL(event, 'ON CPU')                           AS evento,
       ROUND(COUNT(*) / 900, 1)                       AS aas,  -- 15 min = 900 s
       ROUND(100 * RATIO_TO_REPORT(COUNT(*)) OVER (), 1) AS pct
FROM   v$active_session_history
WHERE  sample_time > SYSTIMESTAMP - INTERVAL '15' MINUTE
GROUP  BY NVL(wait_class, 'CPU'), NVL(event, 'ON CPU')
ORDER  BY COUNT(*) DESC
FETCH  FIRST 10 ROWS ONLY;
```

**Qué representa:** las sesiones activas medias (AAS) por evento en los últimos 15 minutos. Es la vista equivalente al ejemplo de la sección 4.1: el primer evento de la lista es el principal contribuyente a DB time y, por tanto, el primer candidato a cuello de botella.

#### Del evento a la sentencia y al objeto

```sql
SELECT sql_id,
       current_obj#,
       COUNT(*) AS muestras
FROM   v$active_session_history
WHERE  sample_time > SYSTIMESTAMP - INTERVAL '15' MINUTE
  AND  event = 'db file sequential read'
GROUP  BY sql_id, current_obj#
ORDER  BY muestras DESC
FETCH  FIRST 10 ROWS ONLY;
```

**Propósito:** bajar un nivel en el enfoque descendente: qué sentencias y qué objetos (`CURRENT_OBJ#`, que se cruza con `DBA_OBJECTS.OBJECT_ID`) generan el evento dominante.

#### Cadena de bloqueo y sesión raíz

```sql
SELECT s.sid,
       s.serial#,
       s.username,
       s.event,
       s.seconds_in_wait,
       s.blocking_session,
       s.final_blocking_session,
       s.sql_id
FROM   v$session s
WHERE  s.blocking_session IS NOT NULL
ORDER  BY s.seconds_in_wait DESC;
```

```sql
-- Qué está haciendo la sesión raíz
SELECT sid, username, status, event, state, last_call_et AS seg_desde_ultima_llamada,
       prev_sql_id, program, machine
FROM   v$session
WHERE  sid = :final_blocking_session;
```

**Interpretación:** `FINAL_BLOCKING_SESSION` identifica directamente la raíz de la cadena. Si la raíz está `INACTIVE` con evento `SQL*Net message from client` y un `LAST_CALL_ET` de miles de segundos, la aplicación abrió una transacción y no la terminó.

#### Claves foráneas sin índice (causa típica de `enq: TM - contention`)

```sql
SELECT c.owner, c.table_name, c.constraint_name, cc.column_name
FROM   dba_constraints  c
JOIN   dba_cons_columns cc
       ON cc.owner = c.owner AND cc.constraint_name = c.constraint_name
WHERE  c.constraint_type = 'R'
  AND  c.owner = 'VENTAS'
  AND  NOT EXISTS (
         SELECT 1
         FROM   dba_ind_columns ic
         WHERE  ic.table_owner     = c.owner
           AND  ic.table_name      = c.table_name
           AND  ic.column_name     = cc.column_name
           AND  ic.column_position = cc.position);
```

**Qué representa:** columnas de claves foráneas sin un índice que las tenga en la misma posición inicial. Sin ese índice, al modificar o borrar filas de la tabla padre, Oracle necesita bloquear la tabla hija completa. Es una consulta simplificada (no contempla todas las combinaciones de claves compuestas), suficiente para ilustrar el concepto.

#### ADDM

```sql
-- Informe ADDM del último periodo AWR (Diagnostics Pack); se genera con el script
-- @?/rdbms/admin/addmrpt.sql  o consultando DBA_ADVISOR_FINDINGS
SELECT f.type, f.impact, f.message
FROM   dba_advisor_findings f
JOIN   dba_advisor_tasks    t ON t.task_id = f.task_id
WHERE  t.advisor_name = 'ADDM'
  AND  t.execution_end > SYSDATE - 1/24
ORDER  BY f.impact DESC;
```

**Qué representa:** ADDM aplica automáticamente el análisis basado en tiempo sobre cada intervalo AWR y presenta **hallazgos ordenados por impacto en DB time** (por ejemplo: "SQL statements consuming significant database time", "Wait class Commit was consuming significant database time"). Es un excelente punto de partida, aunque sus recomendaciones deben validarse.

---

## 8. Proceso de diagnóstico paso a paso

### 8.1 Escenario A: "la aplicación va lenta desde las 10:00"

1. **Delimitar:** ¿todas las funcionalidades o una? ¿Todos los usuarios? ¿Desde cuándo exactamente? ¿Qué cambió (despliegue, carga de datos, cambio de infraestructura)?
2. **¿Está el tiempo en la base de datos?** Comparar el tiempo de respuesta en la aplicación con las sesiones activas/DB time. Si la base de datos tiene pocas sesiones activas y estables, el problema está fuera.
3. **Perfil de carga:** sesiones activas por CPU y por clase de espera, comparadas con el mismo intervalo de un día normal.
4. **Dominante = CPU:** comparar con el número de núcleos; buscar las sentencias con más CPU/lecturas lógicas; verificar si cambió algún plan de ejecución.
5. **Dominante = E/S de lectura:** sentencias y objetos con más lecturas físicas; verificar si una consulta cambió a full scan o si el working set superó la caché; revisar latencia del almacenamiento.
6. **Dominante = commit/WAL:** latencia del almacenamiento del log; frecuencia de commits por transacción de negocio.
7. **Dominante = locks:** cadena de bloqueo y sesión raíz.
8. **Dominante = concurrencia (latches, LWLocks, mutexes):** sesiones activas frente a núcleos, objeto caliente, parsing.
9. **Validar la causa** con una predicción ("si es esto, al corregirlo debería desaparecer X") y aplicar **un cambio cada vez**.
10. **Documentar** causa, evidencia y acción para evitar la recurrencia.

### 8.2 Escenario B: throughput que no crece al añadir carga

**Observación:** en una prueba de carga, el sistema alcanza 2.000 transacciones/s con 50 sesiones; con 100 y 200 sesiones el throughput sigue en ~2.000 y el tiempo de respuesta se duplica y cuadruplica.

**Razonamiento:**

- Por la ley de Little, con throughput constante, más sesiones implica más tiempo de respuesta: las sesiones adicionales solo **hacen cola**.
- Se identifica en qué hacen cola: si es CPU, la CPU está saturada; si es un LWLock o latch concreto, hay serialización; si es un lock de fila, hay una fila caliente.
- **Acción típica:** limitar la concurrencia efectiva (pool de 50–60 conexiones activas) mejora el tiempo de respuesta sin perder throughput; después se ataca la restricción (tuning, rediseño de la fila caliente, más capacidad).

### 8.3 Escenario C: degradación progresiva durante semanas

**Observación:** la misma consulta tarda cada semana un poco más, sin cambios de código.

**Hipótesis y comprobaciones:**

| Hipótesis | Comprobación |
|---|---|
| Crecimiento de datos sin índice adecuado | Lecturas por ejecución crecientes en `pg_stat_statements` / AWR |
| Bloat (PostgreSQL) | `n_dead_tup`, tamaño físico frente a filas, transacciones largas que bloquean VACUUM |
| Estadísticas desactualizadas → cambio de plan | Estimaciones frente a filas reales; historial de planes (AWR `DBA_HIST_SQLSTAT` por `PLAN_HASH_VALUE`) |
| Working set mayor que la caché | Aumento de lecturas físicas con carga similar |

Este escenario conecta directamente con el capacity planning: una degradación progresiva es un cuello de botella que **se está formando**.

---

## 9. Comparación entre motores

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Instrumentación de esperas | `wait_event_type` / `wait_event` en `pg_stat_activity` (instantánea) | Wait interface completa, acumulada por sesión y sistema |
| Histórico de sesiones activas | No nativo (muestreo externo o extensiones) | ASH (Diagnostics Pack) |
| Modelo de tiempo | No nativo | DB time / time model |
| Análisis automático | No nativo (herramientas de terceros) | ADDM (Diagnostics Pack) |
| Bloqueos | `pg_locks`, `pg_blocking_pids()` | `V$SESSION.BLOCKING_SESSION`, `FINAL_BLOCKING_SESSION`, `V$LOCK` |
| Planes reales | `EXPLAIN (ANALYZE, BUFFERS)`, `auto_explain` | `DBMS_XPLAN.DISPLAY_CURSOR` con estadísticas de ejecución, SQL Monitor (Tuning Pack) |
| Traza detallada de una sesión | Logs + `auto_explain` | Traza 10046 + `tkprof` |
| Cuellos propios del motor | Vacuum/bloat, subtransacciones, multixacts, conexiones por proceso, slots | Hot blocks (latches), hard parse (mutexes), claves foráneas sin índice (TM), RAC (gc) |

---

## 10. Enfoque profesional DBA

- **Tener un método** y seguirlo: delimitar, medir el tiempo, descender por niveles, validar la hipótesis, cambiar una cosa cada vez.
- **Medir en tiempo, no en ratios.** El tiempo es lo que el usuario percibe y lo que el negocio valora.
- **Preparar la instrumentación antes del incidente:** histórico de sesiones activas, `pg_stat_statements`, logs de sentencias lentas y bloqueos (PostgreSQL); retención de AWR adecuada y licencias en regla (Oracle). Sin datos, el diagnóstico de un problema ya pasado es especulación.
- **Mantener líneas base** para comparar.
- **Encontrar la sesión raíz y el primer evento** en cascadas y cadenas de bloqueo.
- **Distinguir problemas de la base de datos de problemas que se manifiestan en la base de datos**, y comunicarlo con evidencia a los equipos de aplicación e infraestructura.
- **Controlar la concurrencia:** más sesiones activas que la capacidad del recurso limitante solo añade colas.
- **Pensar en el siguiente cuello:** tras resolver uno, prever cuál aparecerá y si el sistema seguirá cumpliendo los SLO.
- **Documentar y prevenir:** cada incidente resuelto debe traducirse en una alerta, un límite (timeouts, límites de PGA, pooling) o un cambio de diseño que evite su repetición.

---

## 11. Consideraciones técnicas

- **Los cuellos se desplazan:** mejorar la E/S puede trasladar el límite a la CPU; aumentar la CPU puede revelar contención de locks.
- **La observación tiene coste:** trazas completas, `auto_explain` con `log_analyze`, consultas frecuentes a `pg_locks` o a vistas `V$` costosas añaden carga; usarlas de forma dirigida.
- **El muestreo tiene límites:** ASH o el muestreo de `pg_stat_activity` capturan bien la actividad sostenida, pero pueden no reflejar eventos muy breves y frecuentes.
- **Esperas inactivas** deben excluirse del análisis, con la excepción de `idle in transaction` en PostgreSQL y de sesiones inactivas que bloquean a otras.
- **Licencias Oracle:** consultar ASH, AWR o ADDM sin el Diagnostics Pack supone un incumplimiento de licencia, aunque las vistas sean accesibles. `CONTROL_MANAGEMENT_PACK_ACCESS` indica qué packs están habilitados.
- **Reiniciar destruye evidencia:** antes de reiniciar en un incidente, capturar el estado (sesiones, bloqueos, perfil de esperas, top SQL).
- **Correlación no es causalidad:** dos métricas que suben juntas pueden tener una causa común; validar con una predicción comprobable.
- **Dependencia de versión:** nombres de wait events, columnas y vistas cambian entre versiones; consultar la documentación de la versión desplegada.

---

## 12. Resumen conceptual

- Un **cuello de botella** es el recurso o componente que limita el rendimiento del sistema completo; mejorar otro componente no produce beneficio mientras persista.
- El throughput máximo lo fija el recurso de mayor demanda (`Xmax = 1/Dmax`); al acercarse a él, el throughput se estanca y el tiempo de respuesta crece.
- Los cuellos pueden ser **físicos** (CPU, memoria, E/S, red), **lógicos** (locks, latches, LWLocks, serialización), **de configuración** o **de diseño de aplicación**.
- El diagnóstico profesional se basa en el **análisis del tiempo** (CPU + esperas), en un enfoque **descendente** y en la **comparación con la línea base**; el método USE asegura revisar todos los recursos.
- **Síntoma ≠ causa:** las cascadas hacen que el síntoma visible esté lejos del origen; hay que buscar el primer evento y la sesión raíz.
- **PostgreSQL:** `pg_stat_activity` (wait events), `pg_blocking_pids()`, `pg_stat_statements`, logs y `auto_explain`; cuellos típicos: locks e `idle in transaction`, WAL, LWLocks, autovacuum/bloat, subtransacciones, conexiones.
- **Oracle:** wait interface, time model, ASH/AWR/ADDM (Diagnostics Pack); clases de espera como guía; cuellos típicos: `enq: TX`, `enq: TM` por claves foráneas sin índice, `log file sync`, `buffer busy waits`, latches y mutexes.
- Los cuellos se desplazan: resolver uno lleva al siguiente; la planificación de capacidad anticipa cuál será.

---

## 13. Referencias y documentación

### PostgreSQL

- [Monitoring Database Activity — The Cumulative Statistics System](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [Wait Event tables (pg_stat_activity)](https://www.postgresql.org/docs/current/monitoring-stats.html#WAIT-EVENT-TABLE)
- [Viewing Locks — pg_locks](https://www.postgresql.org/docs/current/view-pg-locks.html)
- [System Information Functions — pg_blocking_pids](https://www.postgresql.org/docs/current/functions-info.html)
- [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)
- [Error Reporting and Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Progress Reporting](https://www.postgresql.org/docs/current/progress-reporting.html)
- [Client Connection Defaults — timeouts](https://www.postgresql.org/docs/current/runtime-config-client.html)

### Oracle Database

- [Oracle Database 19c Performance Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c Reference — Descriptions of Wait Events](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)
- [Oracle Database 19c Reference — Classes of Wait Events](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/classes-of-wait-events.html)
- [V$SESSION (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SESSION.html)
- [V$ACTIVE_SESSION_HISTORY (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ACTIVE_SESSION_HISTORY.html)
- [Oracle Database 19c SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)
- [Oracle Database 23ai Performance Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/)

### Metodología

- [Brendan Gregg — The USE Method](https://www.brendangregg.com/usemethod.html)
- [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html)
- [Google SRE Book — Monitoring Distributed Systems (señales doradas)](https://sre.google/sre-book/monitoring-distributed-systems/)
- Cary Millsap, Jeff Holt, *Optimizing Oracle Performance* (O'Reilly) — Method R y análisis basado en tiempo.
- Eliyahu M. Goldratt, *The Goal* — Teoría de las restricciones.

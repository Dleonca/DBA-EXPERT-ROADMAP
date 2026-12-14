# *Latches*, *mutex* y la interfaz de esperas

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** el modelo de esperas (eventos, clases, `P1`–`P3`) y el modelo de tiempo se estudiaron en [S23D2](S23D2_VISTAS_DINAMICAS.md); ASH, en [S23D4](S23D4_ASH.md); la protección de las estructuras de la SGA, en [S31D1](S31D1_SGA_PROFUNDA.md) (sección 3.1); los *latches* concretos de la *buffer cache*, la *shared pool* y el *redo*, en [S31D2](S31D2_BUFFER_CACHE.md), [S31D3](S31D3_SHARED_POOL.md) y [S31D4](S31D4_REDO_BUFFER.md); los *enqueues*, en [S33D4](S33D4_LOCKS.md). Este documento cierra la semana con los **mecanismos de sincronización de memoria** y la **instrumentación** que los hace visibles: el ***latch*** (*latches* padre e hijo, obtención inmediata o con espera, giro, sueño, lista de espera y aviso); sus **estadísticas** (`gets`, `misses`, `sleeps`, `spin_gets`, `immediate_*`) y su interpretación; los ***mutex*** (estructura, giro y cesión, esperas `cursor:` y `library cache:`); la **interfaz de esperas** (cómo se instrumenta una espera, eventos, parámetros, historiales, histogramas, temporización); la relación entre **CPU y esperas** (esperas que son en realidad falta de CPU); el **análisis** de contención por *latch* o *mutex* hasta el objeto o la sentencia; y las herramientas para **cuelgues** (*hang analyze*, volcados de estado) bajo indicación de Soporte. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Cuando cientos de sesiones acceden a la SGA a la vez, alguien tiene que garantizar que dos procesos no modifiquen la misma estructura al mismo tiempo. Oracle lo hace con dos mecanismos muy ligeros: los ***latches*** y los ***mutex***. Duran microsegundos y, en condiciones normales, son invisibles. Bajo contención, se convierten en esperas (`latch: cache buffers chains`, `library cache: mutex X`, `cursor: pin S`) que consumen CPU y degradan el rendimiento de todas las sesiones.

La **interfaz de esperas** es la instrumentación que permite ver todo esto: cada vez que una sesión no puede avanzar, Oracle registra qué espera, cuánto y sobre qué recurso. Es la base del método de diagnóstico por tiempo ([S26D3](S26D3_DIAGNOSTICO.md)).

Este documento explica cómo funcionan *latches* y *mutex* por dentro, cómo se interpretan sus estadísticas y cómo se instrumentan las esperas, para poder pasar del evento al **objeto** o la **sentencia** que causa la contención.

---

## 2. Fundamentos y conceptos

### 2.1. El *latch*

| Aspecto | Detalle |
| --- | --- |
| Qué es | Estructura de exclusión mutua de corta duración que protege una estructura de memoria compartida |
| Implementación | Una posición de memoria que se adquiere con una instrucción atómica del procesador (*test-and-set* / *compare-and-swap*) |
| **Padre e hijos** | Muchos *latches* tienen varias copias (**hijos**) que protegen partes distintas de una estructura (por ejemplo, cada `cache buffers chains` hijo protege un grupo de cadenas de la *buffer cache*); el **padre** agrega sus estadísticas |
| Modos | Exclusivo y, en algunos *latches*, **compartido** (por ejemplo, `cache buffers chains` en lecturas) |
| Duración | Microsegundos: el proceso lo suelta en cuanto termina la operación sobre la estructura |
| Sin colas | No hay orden de llegada garantizado (a diferencia de los *enqueues*) |

### 2.2. Obtención de un *latch*

| Tipo de petición | Comportamiento |
| --- | --- |
| **Inmediata** (*no-wait*) | Si está ocupado, el proceso **no espera**: intenta otro hijo o hace otra cosa (estadísticas `immediate_gets`, `immediate_misses`) |
| **Con espera** (*willing-to-wait*) | Si está ocupado: |
| — 1. Giro (*spin*) | El proceso **gira** en un bucle activo (consumiendo CPU) comprobando repetidamente el *latch*, durante un número de iteraciones (`_spin_count`, 2 000 por defecto, interno) — en sistemas multiprocesador, el propietario probablemente lo libere en microsegundos |
| — 2. Sueño | Si no lo consigue girando, el proceso **duerme** y se registra la espera `latch: <nombre>` (o `latch free`); en versiones modernas, la mayoría de *latches* usan una **lista de espera**: el proceso se apunta y el propietario lo **despierta** al liberarlo (*latch wait posting*) |
| — 3. Reintento | Tras despertar, vuelve a intentarlo (y a girar) |

| Estadística (`V$LATCH`, `V$LATCH_CHILDREN`) | Significado |
| --- | --- |
| `gets` | Peticiones con espera |
| **`misses`** | Peticiones con espera que encontraron el *latch* ocupado |
| `spin_gets` | Fallos resueltos **girando** (sin dormir) |
| **`sleeps`** | Fallos que tuvieron que **dormir** (los costosos) |
| `wait_time` | Tiempo dormido (microsegundos) |
| `immediate_gets`, `immediate_misses` | Peticiones inmediatas |

La métrica relevante no es la proporción de fallos sino el **tiempo** perdido (`sleeps`, `wait_time`) y su contribución al DB time; un *latch* con muchos fallos pero sin sueños apenas cuesta.

### 2.3. *Latches* importantes

| *Latch* | Protege | Contención típica ([S31D2](S31D2_BUFFER_CACHE.md), [S31D3](S31D3_SHARED_POOL.md), [S31D4](S31D4_REDO_BUFFER.md)) |
| --- | --- | --- |
| **`cache buffers chains`** | Cadenas *hash* de la *buffer cache* | Bloques muy leídos (lecturas lógicas intensivas) |
| `cache buffers lru chain` | Listas LRU y de escritura | Mucha búsqueda de búferes libres, recorridos con caché |
| **`shared pool`** | Asignación de memoria en la *shared pool* | Análisis duros, fragmentación |
| `row cache objects` | *Row cache* (en versiones recientes, en parte con *mutex*) | DDL, secuencias |
| `redo allocation`, `redo copy`, `redo writing` | *Redo buffer* | Generación intensiva de *redo* |
| `enqueue hash chains` | Tabla de recursos de *enqueues* | Muchas operaciones de bloqueo |
| `session allocation`, `process allocation` | Estructuras de sesiones y procesos | Tormentas de conexiones |
| `Result Cache: RC Latch` | *Result cache* | Uso inadecuado de la *result cache* |
| `object queue header operation` | Colas de objetos de la caché | `TRUNCATE`/`DROP`, *checkpoints* de objeto |

### 2.4. El *mutex*

| Aspecto | Detalle |
| --- | --- |
| Introducción | 10g, para sustituir *latches* en la *library cache* y los cursores |
| Implementación | Un valor atómico **dentro** del objeto protegido (cada objeto o *bucket* tiene el suyo): más granularidad y menos memoria que los *latches* |
| Modos | Compartido (contador de referencias) y exclusivo |
| Comportamiento al fallar | Gira brevemente y luego **cede la CPU** o duerme durante intervalos (el comportamiento exacto depende de la versión y del tipo de *mutex*) |
| Estadísticas | `V$MUTEX_SLEEP` (por tipo y ubicación en el código), `V$MUTEX_SLEEP_HISTORY` (sesiones, objetos — `MUTEX_IDENTIFIER` es el valor *hash* del objeto —, bloqueadores) |

| Espera de *mutex* | Significado |
| --- | --- |
| **`cursor: pin S`** | Muchas sesiones incrementando/decrementando a la vez la referencia compartida del mismo cursor (ejecución extremadamente frecuente de una sentencia) |
| **`cursor: pin S wait on X`** | Una sesión tiene el cursor en exclusivo (lo está **construyendo**: análisis duro) y las demás esperan |
| `cursor: pin X` | Varias sesiones quieren construir el mismo cursor |
| **`library cache: mutex X`** | Contención en un objeto o *bucket* de la *library cache* (análisis, ejecución de objetos muy usados, búsquedas con muchos hijos) |
| `cursor: mutex S/X` | Búsqueda de hijos (muchas versiones de un cursor) |
| `library cache: mutex S` | Acceso compartido en contención |

---

## 3. Arquitectura y componentes

### 3.1. La interfaz de esperas

| Elemento | Detalle |
| --- | --- |
| Instrumentación | El código de Oracle marca el **inicio** y el **fin** de cada espera (llamadas internas): evento, `P1`–`P3`, marca de tiempo |
| Temporización | `TIMED_STATISTICS = TRUE` (por defecto con `STATISTICS_LEVEL = TYPICAL`): tiempos en microsegundos |
| **Espera actual** | `V$SESSION` (`EVENT`, `P1`–`P3`, `STATE`: `WAITING` / `WAITED KNOWN TIME` / `WAITED SHORT TIME`, `WAIT_TIME_MICRO`, `TIME_SINCE_LAST_WAIT_MICRO`) |
| Historial reciente | **`V$SESSION_WAIT_HISTORY`**: las **10** últimas esperas de cada sesión |
| Acumulados | `V$SESSION_EVENT` (por sesión), `V$SYSTEM_EVENT` (instancia), `V$SYSTEM_WAIT_CLASS`, `V$SERVICE_EVENT`, `V$CON_SYSTEM_EVENT` (por PDB) |
| **Histogramas** | `V$EVENT_HISTOGRAM` (cubetas de potencias de 2 en ms), `V$EVENT_HISTOGRAM_MICRO` (en µs): la **distribución** de latencias, no solo la media |
| Muestreo | ASH registra el evento de cada sesión activa cada segundo ([S23D4](S23D4_ASH.md)) |
| Trazas | 10046 nivel 8/12: cada espera con su duración y parámetros ([S32D1](S32D1_PROCESAMIENTO_SQL.md)) |
| Catálogo | `V$EVENT_NAME` (nombre, clase, significado de `P1`–`P3`) |

### 3.2. CPU frente a esperas

| Situación | Cómo se ve | Realidad |
| --- | --- | --- |
| Sesión activa sin evento | `STATE = WAITED ...` (no esperando) → **en CPU** (o en cola de CPU) | En ASH: `SESSION_STATE = 'ON CPU'` |
| **Cola de ejecución del SO** | El tiempo esperando un núcleo libre **no** es un evento: aparece como CPU (o se mezcla en otras esperas) | Comparar `DB CPU` con la CPU del servidor (`V$OSSTAT`, `vmstat`: columna `r`) |
| Falta de CPU que se manifiesta como esperas | Un proceso que tiene un *latch* es desalojado de la CPU → los demás giran y duermen más → aumentan `latch:` y `mutex` | La causa es la **CPU**, no el *latch* |
| Resource Manager | `resmgr:cpu quantum`: la sesión espera su turno de CPU según el plan | Límite deliberado |
| Giro | Consume CPU sin registrarse como espera | `spin_gets` alto con CPU alta |

Regla práctica: antes de atacar una contención de *latches* o *mutex*, comprobar si el servidor tiene **CPU saturada**.

### 3.3. Herramientas para cuelgues

| Herramienta | Uso | Precaución |
| --- | --- | --- |
| `V$WAIT_CHAINS` | Cadenas de espera detectadas por el *hang manager* | Segura |
| ***Hang analyze*** (`ORADEBUG HANGANALYZE`) | Analiza las cadenas de bloqueo y espera de la instancia y escribe una traza | Bajo indicación de Soporte o con experiencia; nivel bajo (3) |
| *System state dump* (`ORADEBUG DUMP SYSTEMSTATE`) | Volcado del estado de todos los procesos | Costoso y voluminoso; solo para Soporte |
| `ashdump` | Volcado del *buffer* de ASH cuando la base no responde a consultas | [S23D4](S23D4_ASH.md) |
| Conexión preliminar | `sqlplus -prelim / as sysdba`: conectarse sin crear una sesión normal cuando la instancia está colgada (para `oradebug`) | Solo diagnóstico |

---

## 4. Funcionamiento interno

### 4.1. Del evento al culpable: `latch: cache buffers chains`

```text
1. Evento dominante en el modelo de tiempo / ASH: latch: cache buffers chains
2. ¿Qué hijo? V$LATCH_CHILDREN ordenado por sleeps → dirección (ADDR) del hijo caliente
   (o P1 del evento en ASH = dirección del latch)
3. ¿Qué bloques protege? X$BH WHERE HLADDR = <ADDR> ORDER BY TCH DESC → archivo, bloque, objeto
4. ¿Qué sentencias? ASH: SQL_ID de las muestras con ese evento (y P1 = esa dirección)
5. ¿Por qué? Plan de la sentencia: millones de lecturas lógicas sobre esos bloques (bucle anidado sobre
   una tabla pequeña, índice muy usado...)
6. Corrección: reducir las lecturas lógicas (plan, reescritura, caché en la aplicación)
```

### 4.2. Del evento al culpable: `library cache: mutex X`

```text
1. ASH: muestras con library cache: mutex X; P1 = valor hash del objeto (idn)
2. V$DB_OBJECT_CACHE / V$SQLAREA WHERE HASH_VALUE = P1 → objeto o cursor implicado
3. V$MUTEX_SLEEP_HISTORY: ubicaciones (LOCATION) y sesiones bloqueadoras
4. Causas típicas: un paquete PL/SQL o cursor ejecutado intensamente por muchas sesiones; muchos hijos;
   análisis duros concurrentes; invalidaciones
5. Corrección: reducir llamadas (lotes), corregir la multiplicación de hijos, evitar DDL en horas punta,
   en casos extremos, copias del objeto caliente (DBMS_SHARED_POOL.MARKHOT, bajo indicación)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Interpretar las esperas con método

| Principio | Detalle |
| --- | --- |
| Priorizar por **tiempo total** | Un evento con muchas esperas cortas puede pesar menos que uno con pocas largas |
| Mirar la **distribución** | Los histogramas revelan colas (pocas esperas muy largas) que la media oculta |
| Diferenciar **síntoma y causa** | `latch:` y `mutex` suelen ser síntomas de la **carga** (lecturas lógicas, análisis) o de la **CPU** |
| Excluir las inactivas | `SQL*Net message from client`, `rdbms ipc message`... |
| Llegar al objeto o la sentencia | `P1`–`P3`, ASH, `V$LATCH_CHILDREN`, `V$MUTEX_SLEEP_HISTORY` |
| Comprobar la CPU | Antes de actuar sobre contenciones de memoria |

### 5.2. Sincronización de memoria: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S27D1](S27D1_ARQUITECTURA_INTERNA.md), sección 3.3) |
| --- | --- | --- |
| Primitivas | *Latches* (padre/hijo), *mutex* | *Spinlocks*, atómicos, *LWLocks* |
| Espera visible | `latch: ...`, `cursor: ...`, `library cache: ...` | `LWLock:<tranche>` |
| Estadísticas acumuladas | `V$LATCH`, `V$LATCH_CHILDREN`, `V$MUTEX_SLEEP` | No acumuladas (solo eventos instantáneos) |
| Historial de esperas | `V$SESSION_WAIT_HISTORY`, `V$EVENT_HISTOGRAM`, ASH | Muestreo externo |
| Herramientas de cuelgue | *Hang analyze*, volcados | `pg_stat_activity`, `pg_locks`, `gdb`/`perf` |

---

## 6. Ejemplos ilustrativos

### 6.1. *Latches* con más tiempo de espera

```sql
SELECT name, gets, misses, spin_gets, sleeps, ROUND(wait_time / 1e6, 1) AS espera_s
FROM   v$latch WHERE sleeps > 0 ORDER BY wait_time DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.2. Hijo caliente de `cache buffers chains` y sus bloques (como `SYS`)

```sql
SELECT * FROM (
  SELECT addr, child#, gets, misses, sleeps FROM v$latch_children
  WHERE  name = 'cache buffers chains' ORDER BY sleeps DESC) WHERE ROWNUM <= 3;

SELECT b.file#, b.dbablk, b.tch, o.owner, o.object_name
FROM   x$bh b LEFT JOIN dba_objects o ON o.data_object_id = b.obj
WHERE  b.hladdr = HEXTORAW('00000000A1B2C3D0')       -- ADDR del hijo anterior
ORDER  BY b.tch DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.3. Contención de *mutex*

```sql
SELECT mutex_type, location, sleeps, wait_time FROM v$mutex_sleep ORDER BY sleeps DESC FETCH FIRST 10 ROWS ONLY;

SELECT sleep_timestamp, mutex_type, mutex_identifier, requesting_session, blocking_session, location
FROM   v$mutex_sleep_history ORDER BY sleep_timestamp DESC FETCH FIRST 20 ROWS ONLY;
```

### 6.4. Distribución de latencias de un evento

```sql
SELECT wait_time_milli AS hasta_ms, wait_count
FROM   v$event_histogram WHERE event = 'db file sequential read' ORDER BY wait_time_milli;
```

```text
HASTA_MS  WAIT_COUNT
-------- -----------
       1    81203311
       2     4120331
       4      812033
       8      120331
      16       41203
      32       12033
      64        4120     ← cola de lecturas lentas: revisar el almacenamiento aunque la media sea buena
```

### 6.5. Últimas esperas de una sesión

```sql
SELECT seq#, event, p1, p2, p3, wait_time_micro FROM v$session_wait_history WHERE sid = 412 ORDER BY seq#;
```

### 6.6. ¿Esperas o falta de CPU?

```sql
SELECT stat_name, value FROM v$osstat WHERE stat_name IN ('NUM_CPUS', 'LOAD', 'BUSY_TIME', 'IDLE_TIME');
SELECT metric_name, ROUND(value, 1) FROM v$sysmetric
WHERE  group_id = 2 AND metric_name IN ('Host CPU Utilization (%)', 'Average Active Sessions', 'CPU Usage Per Sec');
```

Si las sesiones activas medias superan con creces el número de CPU y la CPU del servidor está saturada, las esperas de *latch* y *mutex* son en buena parte consecuencia de la cola de CPU.

### 6.7. Análisis de un cuelgue (con Soporte)

```text
$ sqlplus -prelim / as sysdba
SQL> oradebug setmypid
SQL> oradebug hanganalyze 3
SQL> oradebug tracefile_name
```

---

## 7. Enfoque profesional DBA

- **Conocer cómo funcionan** *latches* (giro, sueño, lista de espera, padres e hijos) y *mutex* (en el objeto, giro y cesión).
- **Interpretar sus estadísticas** por tiempo (`sleeps`, `wait_time`), no por proporciones de fallos.
- **Dominar la interfaz de esperas**: espera actual, historial de 10, acumulados, histogramas, ASH, trazas.
- **Llegar del evento al objeto y a la sentencia** (`P1`–`P3`, `V$LATCH_CHILDREN`, `X$BH`, `V$MUTEX_SLEEP_HISTORY`, ASH).
- **Comprobar la CPU** antes de atribuir el problema a la contención de memoria.
- **Usar las herramientas de cuelgue** con prudencia y bajo indicación de Soporte.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Cambiar `_spin_count` u otros parámetros ocultos | Más CPU sin resolver la causa | Solo con Soporte |
| Mirar proporciones de fallos de *latches* | Diagnósticos erróneos | Tiempo de espera |
| Atacar `latch:` sin revisar la CPU | Tratar el síntoma | `V$OSSTAT`, carga del servidor |
| Consultas frecuentes a `X$BH` | Coste | Diagnóstico puntual |
| *System state dumps* en producción | Pausas y trazas enormes | Solo con Soporte |
| Fijarse solo en la media de latencias | Colas ocultas | Histogramas |

---

## 9. Resumen conceptual

- Los ***latches*** protegen estructuras de la SGA durante microsegundos; tienen **padres e hijos**, se obtienen de forma **inmediata** o **con espera**, y bajo contención **giran** (CPU) y luego **duermen** (espera `latch: ...`) en una lista de espera con aviso.
- Sus estadísticas (`gets`, `misses`, `spin_gets`, **`sleeps`**, `wait_time`) se interpretan por **tiempo**.
- Los ***mutex*** residen en los objetos de la *library cache* y los cursores; sus esperas (`cursor: pin S`, `cursor: pin S wait on X`, `library cache: mutex X`) reflejan ejecuciones muy frecuentes, análisis duros y cursores con muchos hijos.
- La **interfaz de esperas** registra cada espera con evento, parámetros y tiempo, y la expone como espera actual, **historial de 10**, acumulados, **histogramas**, ASH y trazas.
- La **falta de CPU** se disfraza de esperas de *latch* y *mutex*; hay que comprobarla primero.
- Del evento se llega al **objeto** y a la **sentencia** con `P1`–`P3`, los hijos de los *latches* y ASH; los cuelgues se analizan con *hang analyze* y volcados bajo indicación de Soporte.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Database Performance Tuning Guide: Instance Tuning Using Performance Views (Wait Events Statistics, Latches)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/instance-tuning-using-performance-views.html)
- [Oracle Database 19c — Concepts: Latches and Mutexes (Memory Architecture / Concurrency)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Reference: `V$LATCH`, `V$LATCH_CHILDREN`, `V$MUTEX_SLEEP`, `V$MUTEX_SLEEP_HISTORY`, `V$SESSION_WAIT_HISTORY`, `V$EVENT_HISTOGRAM`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: Descriptions of Wait Events](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/descriptions-of-wait-events.html)

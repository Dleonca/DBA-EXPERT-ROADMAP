# Semana 39 · Día 3 — Performance Engineering: RAM

> **Módulo:** Performance Engineering
> **Tema:** RAM (memoria principal) como recurso de rendimiento en bases de datos
> **Motores de referencia:** PostgreSQL 16/17/18 y Oracle Database 19c / 23ai (las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **RAM** (*Random Access Memory*) es la memoria principal del servidor. Para una base de datos cumple tres funciones:

1. **Caché de datos:** mantener en memoria los bloques de tablas e índices usados con frecuencia, para evitar leerlos del disco.
2. **Memoria de trabajo:** espacio para ordenar, agrupar, construir tablas hash, mantener el estado de cursores y sesiones.
3. **Estructuras compartidas de control:** caché de diccionario, caché de sentencias, tablas de locks, buffers del log de transacciones, estado de procesos.

### 1.2 Importancia

- El acceso a RAM se mide en **nanosegundos** (~100 ns); el acceso a un SSD en **decenas o cientos de microsegundos**, y a un disco mecánico en **milisegundos**. La diferencia es de 1.000 a 100.000 veces.
- Cuánto del **working set** (datos accedidos con frecuencia) cabe en memoria determina, en gran medida, si el sistema es rápido o depende del almacenamiento.
- La memoria es un recurso **finito y compartido**: si la base de datos pide más de la que existe, el sistema operativo recurre a swap o termina procesos (OOM killer en Linux), con consecuencias graves como caídas de la instancia.
- Una configuración de memoria incorrecta es una de las causas más frecuentes de rendimiento pobre e inestabilidad.

### 1.3 Contexto

En el día 2 (CPU) se vio que las lecturas lógicas consumen CPU. Hoy se estudia el otro lado: qué determina que una lectura sea **lógica** (en memoria) o **física** (en disco), cómo se reparte la memoria y qué ocurre cuando no alcanza. El día 4 (I/O) tratará lo que sucede cuando el dato no está en memoria.

---

## 2. Fundamentos y conceptos

### 2.1 Jerarquía de memoria

| Nivel | Latencia típica | Tamaño típico |
|---|---|---|
| Registros y caché L1 | ~1 ns | Decenas de KB por núcleo |
| Caché L2 / L3 | ~4–40 ns | MB |
| **RAM** | **~80–120 ns** | **GB a TB** |
| SSD NVMe | ~20–100 µs | TB |
| SSD en red / SAN | ~0,2–1 ms | TB |
| Disco mecánico | ~5–10 ms | TB |

Una base de datos intenta mantener lo más caliente lo más arriba posible en esta jerarquía.

### 2.2 Memoria virtual

Los procesos no acceden directamente a direcciones físicas. El sistema operativo ofrece a cada proceso un **espacio de direcciones virtual** y lo traduce a memoria física mediante **tablas de páginas** (*page tables*).

| Concepto | Explicación |
|---|---|
| **Página** | Unidad de gestión de memoria; en x86-64 normalmente 4 KB. |
| **Huge page** | Página grande (2 MB o 1 GB en x86-64). Reduce el número de entradas en tablas de páginas. |
| **TLB** | *Translation Lookaside Buffer*: caché del procesador con traducciones virtual→física recientes. Un fallo de TLB obliga a recorrer la tabla de páginas. |
| **RSS** | *Resident Set Size*: memoria física que un proceso tiene asignada en un momento dado. En procesos que comparten memoria, la memoria compartida se cuenta en el RSS de cada uno, por lo que **sumar RSS sobreestima** el consumo real. |
| **PSS** | *Proportional Set Size*: reparte la memoria compartida proporcionalmente entre los procesos que la usan; más fiel para estimar consumo. |
| **Memoria compartida** | Región mapeada por varios procesos: así comparten PostgreSQL (`shared_buffers`) y Oracle (SGA) sus estructuras entre procesos. |

### 2.3 Page cache del sistema operativo

Linux usa la memoria libre como **caché de páginas de archivos** (*page cache*): cuando un proceso lee un archivo mediante E/S con buffer, los datos quedan en memoria y lecturas posteriores se sirven sin ir al disco.

- La memoria "usada" por el page cache se libera cuando los procesos la necesitan: por eso en `free` la columna **available** es más significativa que **free**.
- Es especialmente importante en **PostgreSQL**, que usa E/S con buffer del sistema operativo y depende del page cache como segundo nivel de caché.
- **Oracle**, cuando se configura con E/S directa (`FILESYSTEMIO_OPTIONS = SETALL`) o ASM, evita el page cache y gestiona su propia caché en la SGA.

### 2.4 Swap, overcommit y OOM

- **Swap:** área en disco donde el kernel mueve páginas de memoria anónima poco usadas cuando falta RAM. Para una base de datos, que las páginas de su caché o de una sesión activa se lleven a swap es muy perjudicial: un acceso que debía costar nanosegundos pasa a costar milisegundos.
- **`vm.swappiness`:** preferencia del kernel entre recuperar page cache o enviar memoria anónima a swap. En servidores de base de datos suele reducirse (por ejemplo, 1–10) para favorecer recuperar caché.
- **Overcommit:** Linux permite por defecto que los procesos reserven más memoria virtual de la que existe, confiando en que no la usen toda.
- **OOM killer:** cuando la memoria se agota realmente, el kernel elige y termina un proceso. Si termina un backend de PostgreSQL, el postmaster reinicia todos los procesos para proteger la memoria compartida (todas las sesiones se desconectan). Si termina un proceso de fondo crítico de Oracle, la instancia cae.

### 2.5 Working set y la curva de aciertos

El **working set** es el conjunto de bloques accedidos con frecuencia en un periodo. La relación entre tamaño de caché y lecturas físicas sigue una curva:

```text
Lecturas
físicas
   │█
   │█▄
   │ ▀█▄
   │    ▀▀█▄▄
   │        ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
   └──────────────────────────────────►  Tamaño de caché
              ▲
       tamaño del working set
```

- Hasta cubrir el working set, cada GB añadido reduce mucho las lecturas físicas.
- Más allá, añadir memoria apenas mejora: los accesos restantes son a datos fríos.
- Los **advisors** de Oracle estiman esta curva con la carga real; en PostgreSQL debe inferirse con métricas y pruebas.

### 2.6 Memoria compartida vs memoria privada

| Tipo | Contenido | Dimensionamiento |
|---|---|---|
| **Compartida** | Caché de bloques, buffers de log, tablas de locks, caché de sentencias/diccionario | Fija o con límites; reservada al arrancar |
| **Privada (por proceso/sesión)** | Sorts, hashes, estado de cursores, variables de sesión, cachés locales | **Variable**: crece con el número de sesiones y la complejidad de las consultas |

La memoria compartida es predecible. La **privada es la que provoca sorpresas**: se multiplica por el número de sesiones activas y por las operaciones de cada consulta.

---

## 3. Arquitectura de memoria en PostgreSQL

### 3.1 Visión general

```text
┌─────────────────────────────── RAM del servidor ───────────────────────────────┐
│                                                                                │
│  ┌──────────── Memoria compartida de PostgreSQL ────────────┐                  │
│  │ shared_buffers (caché de bloques de 8 kB)                │                  │
│  │ wal_buffers                                              │                  │
│  │ tablas de locks, CLOG/SLRU, estado de procesos, etc.     │                  │
│  └──────────────────────────────────────────────────────────┘                  │
│                                                                                │
│  ┌── Backend 1 ──┐ ┌── Backend 2 ──┐ ... ┌── Autovacuum ──┐                    │
│  │ work_mem × N  │ │ work_mem × N  │     │ maintenance_   │                    │
│  │ temp_buffers  │ │ catcache,     │     │ work_mem       │                    │
│  │ catcache,     │ │ relcache,     │     └────────────────┘                    │
│  │ plancache     │ │ plancache     │                                           │
│  └───────────────┘ └───────────────┘                                           │
│                                                                                │
│  ┌──────────────── Page cache del sistema operativo ─────────────────┐         │
│  │ Copias de archivos de datos, WAL, temporales                      │         │
│  └───────────────────────────────────────────────────────────────────┘         │
└────────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Componentes compartidos

| Componente | Función | Notas |
|---|---|---|
| **`shared_buffers`** | Caché de páginas de datos e índices de 8 kB | Punto de partida habitual: ~25 % de la RAM en servidores dedicados. Valores muy superiores rara vez ayudan, por la doble caché y el coste de checkpoints. |
| **`wal_buffers`** | Buffer del WAL antes de escribirse a disco | Por defecto `-1`: 1/32 de `shared_buffers`, entre 64 kB y el tamaño de un segmento WAL (16 MB habitual). |
| **Tablas de locks** | Locks pesados | Tamaño derivado de `max_locks_per_transaction × (max_connections + max_prepared_transactions)`. |
| **Buffers SLRU** | Estados de transacciones (CLOG), subtransacciones, multixacts, notificaciones | Desde PG 17 son configurables (`transaction_buffers`, `subtransaction_buffers`, `multixact_*_buffers`, etc.). |

### 3.3 Componentes privados por backend

| Parámetro / estructura | Función | Riesgo |
|---|---|---|
| **`work_mem`** | Memoria máxima para **cada** operación de sort o hash antes de usar archivos temporales | Una consulta puede usar varias veces `work_mem`; multiplicado por sesiones y por workers paralelos. |
| **`hash_mem_multiplier`** | Multiplicador de `work_mem` para operaciones hash (PG 13+; valor por defecto 2.0 desde PG 15) | Las operaciones hash pueden usar `work_mem × hash_mem_multiplier`. |
| **`maintenance_work_mem`** | Memoria para `VACUUM`, `CREATE INDEX`, `ALTER TABLE ADD FOREIGN KEY` | Se usa por operación; con varios workers de autovacuum se multiplica. |
| **`autovacuum_work_mem`** | Límite específico para los workers de autovacuum (si es `-1`, usa `maintenance_work_mem`) | Controla el consumo agregado de autovacuum. |
| **`temp_buffers`** | Caché local para tablas temporales | Por sesión, solo si se usan tablas temporales. |
| **`logical_decoding_work_mem`** | Memoria para decodificación lógica antes de volcar a disco | Por proceso de decodificación (walsenders lógicos). |
| **Catcache / relcache / plancache** | Cachés locales de catálogo, descriptores de relaciones y planes | Crecen con el número de objetos accedidos: en bases con decenas de miles de tablas o particiones, cada backend puede ocupar mucha memoria. |

### 3.4 Gestión interna de `shared_buffers`

1. Un backend necesita una página: calcula su etiqueta (*buffer tag*: relación, fork, número de bloque) y busca en la **tabla hash de buffers**, protegida por LWLocks particionados.
2. Si está (acierto), la fija (*pin*), incrementa su **contador de uso** (*usage_count*, máximo 5) y la usa.
3. Si no está (fallo), debe obtener un buffer libre mediante el algoritmo **clock-sweep**: una "manecilla" recorre los buffers; decrementa el `usage_count` de cada uno y elige el primero con `usage_count = 0` que no esté fijado.
4. Si el buffer elegido está **sucio** (modificado y no escrito), hay que escribirlo antes (idealmente ya lo hizo el background writer o el checkpointer).
5. Se lee la página desde el sistema operativo (que puede servirla desde el page cache o desde disco).

**Buffer rings:** para operaciones masivas (seq scans grandes, `VACUUM`, `COPY`, `CREATE TABLE AS`), PostgreSQL usa un pequeño anillo de buffers reutilizados, para que una sola operación no expulse toda la caché. En PG 16 se añadió `vacuum_buffer_usage_limit` para controlar el anillo de VACUUM.

### 3.5 Doble caché

Como PostgreSQL usa E/S con buffer, un bloque puede estar a la vez en `shared_buffers` y en el page cache. Consecuencias:

- Una "lectura física" para PostgreSQL (`blks_read`) puede ser un acierto en el page cache y no tocar el disco.
- Por eso el ratio de aciertos de `shared_buffers` **no indica** cuántas lecturas van realmente al disco.
- `effective_cache_size` informa al planificador de la caché total estimada (`shared_buffers` + page cache disponible) para costear accesos por índice. **No reserva memoria.**

### 3.6 Memoria de trabajo y archivos temporales

Si un sort o hash no cabe en su memoria asignada, PostgreSQL escribe a **archivos temporales**:

- **Sort:** pasa de `quicksort` en memoria a `external merge` en disco.
- **Hash join / hash aggregate:** divide el trabajo en **lotes** (*batches*) y escribe los que no caben.

Esto convierte un problema de memoria en un problema de E/S. Se detecta con `EXPLAIN ANALYZE`, con `temp_files`/`temp_bytes` de `pg_stat_database` y con `log_temp_files`.

### 3.7 Novedades por versión relevantes

- **PG 14:** `pg_backend_memory_contexts` (memoria del backend actual) y `pg_log_backend_memory_contexts(pid)` (vuelca al log la memoria de otro backend).
- **PG 16:** `pg_buffercache_summary()` y `pg_buffercache_usage_counts()`, resúmenes ligeros del estado de `shared_buffers`; `vacuum_buffer_usage_limit`.
- **PG 17:** nueva estructura para almacenar los TIDs de tuplas muertas en `VACUUM` (TidStore): reduce drásticamente la memoria usada y elimina el antiguo límite práctico de 1 GB que tenía `maintenance_work_mem` para VACUUM. Buffers SLRU configurables.

---

## 4. Arquitectura de memoria en Oracle Database

### 4.1 Visión general

```text
┌─────────────────────────────── Instancia Oracle ────────────────────────────────┐
│                                                                                 │
│  ┌──────────────────────────────── SGA ──────────────────────────────────┐      │
│  │ Database Buffer Cache (DEFAULT, KEEP, RECYCLE, nK)                    │      │
│  │ Shared Pool: library cache, data dictionary cache, result cache       │      │
│  │ Redo Log Buffer                                                       │      │
│  │ Large Pool (shared server, RMAN, parallel execution)                  │      │
│  │ Java Pool · Streams Pool · In-Memory Area (opción)                    │      │
│  │ Fixed SGA                                                             │      │
│  └───────────────────────────────────────────────────────────────────────┘      │
│                                                                                 │
│  ┌──── PGA proceso 1 ────┐  ┌──── PGA proceso 2 ────┐  ...                      │
│  │ SQL work areas        │  │ (sort, hash, bitmap)  │                           │
│  │ session memory*       │  │ private SQL area      │                           │
│  └───────────────────────┘  └───────────────────────┘                           │
│   * en shared server, la memoria de sesión (UGA) vive en la SGA (large pool)    │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 SGA (*System Global Area*)

| Componente | Función |
|---|---|
| **Database Buffer Cache** | Caché de bloques de datos. Pools: `DEFAULT`, `KEEP` (objetos que se quieren mantener), `RECYCLE` (objetos de acceso único), y caches para tamaños de bloque no estándar (`DB_nK_CACHE_SIZE`). |
| **Shared Pool** | **Library cache** (cursores, planes, código PL/SQL), **data dictionary cache** (row cache) y **result cache** (resultados de consultas/funciones, si se usa). |
| **Redo Log Buffer** | Buffer circular de entradas de redo antes de que LGWR las escriba. |
| **Large Pool** | Memoria para shared server (UGA), RMAN, mensajes de ejecución paralela. Evita fragmentar el shared pool. |
| **Java Pool / Streams Pool** | Para Java en la base de datos y para colas avanzadas, GoldenGate/Streams, Data Pump. |
| **In-Memory Area** | Almacén en formato columnar (opción **Database In-Memory**, licencia aparte, salvo la modalidad Base Level de hasta 16 GB disponible desde 19.8). |

### 4.3 PGA (*Program Global Area*)

Memoria privada de cada proceso servidor:

- **Private SQL area:** estado de ejecución de cada cursor abierto.
- **SQL work areas:** sorts, hash joins, bitmap merges. Es la parte variable y la que se gestiona automáticamente.
- **Session memory (UGA):** variables de sesión, estado de paquetes PL/SQL. En dedicated server está en la PGA; en shared server, en la SGA.

#### Ejecuciones de work areas

| Modo | Significado |
|---|---|
| **Optimal** | La operación se completa en memoria. |
| **One-pass** | Los datos no caben; se escriben a disco temporal y se releen una vez. |
| **Multi-pass** | Varias pasadas por disco: muy costoso. Indica PGA claramente insuficiente para esa operación. |

### 4.4 Modos de gestión de memoria

| Modo | Parámetros | Comportamiento |
|---|---|---|
| **AMM** (*Automatic Memory Management*) | `MEMORY_TARGET`, `MEMORY_MAX_TARGET` | Oracle reparte dinámicamente entre SGA y PGA. En Linux usa `/dev/shm` y **no es compatible con HugePages**, por lo que no se recomienda para SGAs grandes. |
| **ASMM** (*Automatic Shared Memory Management*) | `SGA_TARGET`, `SGA_MAX_SIZE` + `PGA_AGGREGATE_TARGET` | Oracle redistribuye entre componentes de la SGA; PGA gestionada aparte. Es la configuración más habitual en producción. |
| **Manual** | `DB_CACHE_SIZE`, `SHARED_POOL_SIZE`, etc. | Tamaños fijos por componente. |

Con ASMM, si se fija un valor en un componente (p. ej., `SHARED_POOL_SIZE`), actúa como **mínimo** para ese componente.

#### PGA: objetivo y límite

- **`PGA_AGGREGATE_TARGET`:** objetivo para la PGA total de la instancia; Oracle dimensiona las work areas para intentar respetarlo. **No es un límite estricto.**
- **`PGA_AGGREGATE_LIMIT`** (12c+): límite estricto. Si se supera, Oracle aborta las llamadas o termina las sesiones que más PGA consumen (error **ORA-04036**). Protege al servidor de agotar la RAM por fugas o consultas desproporcionadas.

### 4.5 Gestión interna del Buffer Cache

- Los buffers se localizan mediante cadenas hash protegidas por **latches `cache buffers chains`**.
- La sustitución usa una variante de LRU con **touch count**: los bloques accedidos repetidamente "suben" hacia el extremo caliente; los nuevos se insertan en el punto medio.
- Los **buffers sucios** son escritos por **DBWn** de forma asíncrona. Si un proceso no encuentra buffers libres, espera en **`free buffer waits`**, indicativo de que DBWn no da abasto (problema de E/S de escritura o caché insuficiente).
- Las lecturas de grandes tablas pueden hacerse con **direct path reads** hacia la PGA, evitando el buffer cache (por ejemplo, en *serial direct path reads* de tablas grandes respecto al tamaño de la caché). Así no se expulsa el working set útil.

### 4.6 Errores relacionados con memoria

| Error | Causa típica |
|---|---|
| **ORA-04031** | No se puede asignar memoria contigua en el shared pool o large pool (fragmentación, falta de bind variables, pool insuficiente). |
| **ORA-04030** | El proceso no pudo obtener más memoria del sistema operativo (límites del SO, falta de RAM). |
| **ORA-04036** | La PGA superó `PGA_AGGREGATE_LIMIT`. |
| **ORA-27102 / ORA-27125** | Problemas al crear la memoria compartida al arrancar (parámetros del kernel, HugePages, límites). |

---

## 5. Conceptos técnicos importantes

### 5.1 Huge pages

Con SGAs o `shared_buffers` de decenas o cientos de GB y cientos de procesos que la mapean, las **tablas de páginas** de 4 KB ocupan mucha memoria (cada proceso mantiene sus entradas para la memoria compartida) y generan fallos de TLB.

- Con páginas de 2 MB, el número de entradas se divide por 512.
- **Oracle:** HugePages es práctica recomendada en Linux. El parámetro `USE_LARGE_PAGES` (`TRUE`, `ONLY`, `FALSE`, `AUTO`, `AUTO_ONLY` según versión) controla su uso; `ONLY` impide arrancar si no hay suficientes huge pages, evitando arrancar degradado.
- **PostgreSQL:** parámetro `huge_pages` (`try` por defecto, `on`, `off`). PG 15+ ofrece `shared_memory_size_in_huge_pages` para calcular cuántas reservar.
- **Transparent Huge Pages (THP):** mecanismo automático del kernel. Oracle y la comunidad PostgreSQL recomiendan **desactivarlo** en servidores de base de datos por latencias impredecibles y consumo de CPU en compactación; se usan huge pages explícitas.

### 5.2 Overcommit en PostgreSQL

La documentación de PostgreSQL recomienda en Linux `vm.overcommit_memory = 2` (modo estricto) en servidores dedicados, para que una petición de memoria que no se puede satisfacer falle con un error controlado en lugar de activar el OOM killer más tarde. Requiere ajustar `vm.overcommit_ratio` o `vm.overcommit_kbytes` correctamente, o el sistema puede rechazar asignaciones legítimas.

Alternativa o complemento: ajustar `oom_score_adj` del postmaster para que el OOM killer no lo elija (los backends hijos pueden configurarse con otro valor mediante variables de entorno documentadas).

### 5.3 NUMA

En servidores multisocket, la memoria compartida de la base de datos se reparte entre nodos NUMA. Si un nodo agota su memoria local y la política del kernel prefiere local, puede producirse swap o reclamación de page cache aun con memoria libre en otro nodo. Por eso, con bases de datos grandes, se revisa la política NUMA (`numactl`, *interleave*) y el parámetro `vm.zone_reclaim_mode` (habitualmente 0 en servidores de base de datos).

### 5.4 Ratio de aciertos de caché: útil pero engañoso

```text
hit ratio = lecturas lógicas en caché / lecturas lógicas totales
```

- Un **99 %** puede esconder un problema: si una consulta mal escrita hace mil millones de lecturas lógicas innecesarias, el ratio sube aunque el sistema sea ineficiente.
- Un ratio bajo puede ser normal en cargas analíticas que recorren grandes volúmenes una vez.
- Es un indicador de tendencia, no un objetivo: se interpreta junto con las **lecturas físicas absolutas** y el **tiempo de espera de E/S**.

### 5.5 Presión de memoria: síntomas

| Síntoma | Nivel |
|---|---|
| Actividad de swap (`si`/`so` en `vmstat`) | Sistema operativo |
| Page cache que se reduce constantemente; `available` bajo | Sistema operativo |
| Mensajes del OOM killer en `dmesg`/journal | Sistema operativo |
| Aumento de lecturas físicas para la misma carga | Motor |
| Archivos temporales frecuentes / work areas one-pass y multi-pass | Motor |
| `free buffer waits` (Oracle) | Motor |
| ORA-04031 / ORA-04030 / ORA-04036 | Oracle |
| "out of memory" en el log de PostgreSQL, reinicios por backend terminado | PostgreSQL |

---

## 6. Ejemplos ilustrativos (PostgreSQL)

### 6.1 Presupuesto de memoria de un servidor dedicado

```text
RAM total:                                       256 GB
Sistema operativo y otros procesos:              ~8 GB
shared_buffers (~25 %):                           64 GB
Memoria privada estimada en pico:
  100 conexiones activas (vía pooler)
  × 2 operaciones de sort/hash concurrentes medias
  × work_mem 32 MB (hash: × hash_mem_multiplier 2)  ~6–13 GB
  3 workers de autovacuum × autovacuum_work_mem 1 GB  3 GB
  Cachés locales (catálogo, planes) ~20 MB × 300 conexiones abiertas  ~6 GB
Resto disponible para page cache:               ~160 GB
effective_cache_size ≈ shared_buffers + page cache esperado ≈ 200 GB
```

**Interpretación:** un presupuesto así muestra dónde está el riesgo: `work_mem` y el número de conexiones activas. Subir `work_mem` a 1 GB globalmente "para que no haya temporales" podría, en el peor caso, superar la RAM. Por eso `work_mem` se mantiene moderado globalmente y se eleva **por rol o por sesión** para cargas concretas (informes, batch).

```sql
-- Elevar work_mem solo para el rol de informes
ALTER ROLE reporting SET work_mem = '512MB';

-- O dentro de una transacción concreta
BEGIN;
SET LOCAL work_mem = '1GB';
-- consulta analítica pesada
COMMIT;
```

### 6.2 Detectar operaciones que no caben en memoria

```text
EXPLAIN (ANALYZE, BUFFERS) SELECT cliente_id, sum(importe) FROM ventas GROUP BY cliente_id ORDER BY 2 DESC;

 Sort  (actual time=8120.4..8350.9 rows=2000000 loops=1)
   Sort Key: (sum(importe)) DESC
   Sort Method: external merge  Disk: 98304kB
   ->  HashAggregate  (actual time=4210.2..6950.3 rows=2000000 loops=1)
         Group Key: cliente_id
         Batches: 21  Memory Usage: 65585kB  Disk Usage: 412800kB
         Buffers: shared hit=120034 read=310002, temp read=51600 written=63400
```

**Qué representa:**

- `Sort Method: external merge Disk: 98304kB` → el sort no cupo en `work_mem` y usó ~96 MB de disco.
- `HashAggregate ... Batches: 21 ... Disk Usage` → la agregación hash se dividió en 21 lotes y escribió ~400 MB a disco temporal.
- `temp read/written` → bloques temporales leídos y escritos.

En memoria, la misma consulta podría ejecutarse en una fracción del tiempo. La decisión es si conviene darle más memoria a esa carga concreta o reducir su volumen de trabajo.

### 6.3 Uso de archivos temporales por base de datos

```sql
SELECT datname,
       temp_files,
       pg_size_pretty(temp_bytes) AS temporales,
       stats_reset
FROM   pg_stat_database
WHERE  datname IS NOT NULL
ORDER  BY temp_bytes DESC;
```

```ini
# postgresql.conf — registrar cada archivo temporal mayor de 10 MB
log_temp_files = 10MB
```

**Propósito:** cuantificar cuánto trabajo se está desbordando a disco y, mediante el log, identificar las sentencias responsables.

### 6.4 Qué ocupa `shared_buffers`

```sql
-- Requiere la extensión pg_buffercache
SELECT c.relname,
       count(*)                                  AS buffers,
       pg_size_pretty(count(*) * 8192)           AS en_cache,
       round(100.0 * count(*) /
             (SELECT setting::int FROM pg_settings WHERE name = 'shared_buffers'), 1)
                                                 AS pct_cache,
       round(avg(b.usagecount), 1)               AS usage_medio
FROM   pg_buffercache b
JOIN   pg_class c
       ON b.relfilenode = pg_relation_filenode(c.oid)
WHERE  b.reldatabase = (SELECT oid FROM pg_database WHERE datname = current_database())
GROUP  BY c.relname
ORDER  BY buffers DESC
LIMIT  15;
```

**Qué representa:** los objetos que más espacio ocupan en la caché y su "temperatura" (`usagecount` medio, de 0 a 5). Si un objeto poco importante ocupa gran parte de la caché, puede indicar consultas que lo recorren innecesariamente. Inspeccionar `pg_buffercache` tiene un coste (recorre todos los buffers): se usa puntualmente, no en monitorización de alta frecuencia. Desde PG 16, `pg_buffercache_summary()` y `pg_buffercache_usage_counts()` ofrecen resúmenes más ligeros.

### 6.5 Ratio de aciertos de `shared_buffers`

```sql
SELECT datname,
       blks_hit,
       blks_read,
       round(100.0 * blks_hit / NULLIF(blks_hit + blks_read, 0), 2) AS hit_pct
FROM   pg_stat_database
WHERE  datname IS NOT NULL;
```

**Interpretación:** `blks_read` son lecturas que no estaban en `shared_buffers`, pero pueden haberse servido desde el page cache. Para saber si llegaron al disco hay que combinar con `pg_stat_io` y tiempos de E/S (`track_io_timing`), o con métricas del sistema operativo.

### 6.6 Memoria de un backend (PG 14+)

```sql
-- Memoria del backend actual, por contexto
SELECT name, ident, level,
       pg_size_pretty(total_bytes) AS total,
       pg_size_pretty(used_bytes)  AS usado
FROM   pg_backend_memory_contexts
ORDER  BY total_bytes DESC
LIMIT  10;

-- Volcar al log del servidor los contextos de memoria de otro backend
SELECT pg_log_backend_memory_contexts(48211);
```

**Propósito:** diagnosticar un backend que consume memoria anómala (cachés de catálogo enormes por miles de particiones, fugas en extensiones, planes cacheados grandes).

### 6.7 Configuración del sistema operativo para PostgreSQL

```ini
# /etc/sysctl.d/90-postgresql.conf (valores ilustrativos)
vm.overcommit_memory = 2
vm.overcommit_ratio  = 90
vm.swappiness        = 1
vm.nr_hugepages      = 33000     # calculado con shared_memory_size_in_huge_pages
vm.zone_reclaim_mode = 0
```

```ini
# postgresql.conf
huge_pages = on        # falla al arrancar si no hay huge pages suficientes
```

**Qué representan:** un servidor dedicado con overcommit estricto, preferencia por no usar swap, huge pages reservadas para la memoria compartida y sin reclamación NUMA local agresiva. Los valores exactos dependen de la RAM y de la configuración de PostgreSQL; `overcommit_ratio` debe calcularse para que el límite de compromiso cubra la memoria compartida y la privada esperada.

---

## 7. Ejemplos ilustrativos (Oracle)

### 7.1 Distribución actual de la SGA

```sql
SELECT name,
       ROUND(bytes / 1024 / 1024) AS mb,
       resizeable
FROM   v$sgainfo
ORDER  BY bytes DESC;
```

**Qué representa:** tamaño de cada componente (buffer cache, shared pool, large pool, redo buffer, granule size, memoria libre de la SGA). Con ASMM, `V$SGA_DYNAMIC_COMPONENTS` muestra además los tamaños actuales, mínimos y máximos alcanzados.

### 7.2 Redimensionamientos automáticos

```sql
SELECT component, oper_type, initial_size / 1024 / 1024 AS inicial_mb,
       final_size / 1024 / 1024 AS final_mb, status, start_time
FROM   v$sga_resize_ops
ORDER  BY start_time DESC
FETCH  FIRST 20 ROWS ONLY;
```

**Interpretación:** redimensionamientos frecuentes entre buffer cache y shared pool ("thrashing" de memoria) indican presión en ambos componentes; suele resolverse fijando mínimos razonables o aumentando `SGA_TARGET`, y en el caso del shared pool, revisando el uso de variables bind.

### 7.3 Estado de la PGA

```sql
SELECT name,
       CASE WHEN unit = 'bytes' THEN ROUND(value / 1024 / 1024) ELSE value END AS valor,
       CASE WHEN unit = 'bytes' THEN 'MB' ELSE unit END                    AS unidad
FROM   v$pgastat
WHERE  name IN ('aggregate PGA target parameter',
                'total PGA allocated',
                'maximum PGA allocated',
                'total PGA inuse',
                'over allocation count',
                'cache hit percentage');
```

**Qué representa:**

- `total PGA allocated` vs `aggregate PGA target parameter`: si la PGA asignada supera el objetivo de forma persistente, el objetivo es insuficiente o hay sesiones con mucha memoria no ajustable (PL/SQL con colecciones grandes, cursores abiertos).
- `over allocation count` > 0: Oracle no pudo respetar el objetivo.
- `cache hit percentage`: porcentaje de bytes procesados por work areas en modo óptimo respecto al total procesado.

### 7.4 Histograma de work areas

```sql
SELECT low_optimal_size / 1024          AS desde_kb,
       (high_optimal_size + 1) / 1024   AS hasta_kb,
       optimal_executions,
       onepass_executions,
       multipasses_executions
FROM   v$sql_workarea_histogram
WHERE  total_executions > 0
ORDER  BY low_optimal_size;
```

**Interpretación:** idealmente casi todo es `optimal`; algunos `onepass` en tamaños grandes son aceptables; los `multipass` indican operaciones con memoria muy insuficiente y merecen atención.

### 7.5 Advisors de memoria

```sql
-- ¿Qué pasaría con distintos tamaños de PGA?
SELECT ROUND(pga_target_for_estimate / 1024 / 1024) AS pga_mb,
       pga_target_factor,
       estd_pga_cache_hit_percentage                 AS hit_pct_estimado,
       estd_overalloc_count
FROM   v$pga_target_advice
ORDER  BY pga_target_for_estimate;

-- ¿Qué pasaría con distintos tamaños de SGA?
SELECT sga_size, sga_size_factor, estd_db_time, estd_db_time_factor, estd_physical_reads
FROM   v$sga_target_advice
ORDER  BY sga_size;
```

**Qué representan:** modelos "qué pasaría si" basados en la carga real observada. El factor 1 es la configuración actual. Si duplicar la SGA apenas reduce `estd_db_time`, el working set ya cabe y añadir memoria no es la palanca adecuada. Un `estd_overalloc_count > 0` en la PGA indica que ese tamaño sería insuficiente.

### 7.6 HugePages para la SGA

```ini
# /etc/sysctl.d/97-oracle.conf (valor ilustrativo para una SGA de ~64 GB con páginas de 2 MB)
vm.nr_hugepages = 32800
```

```sql
ALTER SYSTEM SET use_large_pages = 'ONLY' SCOPE = SPFILE;
```

**Qué representa:** se reservan huge pages suficientes para toda la SGA y se obliga a la instancia a usarlas. En el alert log, al arrancar, Oracle informa de cuántas páginas grandes ha usado para la SGA. Este enfoque requiere ASMM (no AMM) y desactivar Transparent Huge Pages.

---

## 8. Comparación entre motores

| Aspecto | PostgreSQL | Oracle Database |
|---|---|---|
| Caché de bloques | `shared_buffers` + page cache del SO (doble caché) | Buffer cache en la SGA; normalmente E/S directa sin page cache |
| Tamaño típico de la caché del motor | ~25 % de la RAM como punto de partida | Gran parte de la RAM disponible para la SGA |
| Algoritmo de sustitución | Clock-sweep con usage_count | LRU con touch count e inserción en punto medio |
| Caché de sentencias | Por backend (plancache) | Compartida (library cache en shared pool) |
| Memoria de trabajo | `work_mem` por operación, sin límite global | Work areas gestionadas por `PGA_AGGREGATE_TARGET`, con límite duro `PGA_AGGREGATE_LIMIT` |
| Límite global de memoria privada | No nativo: depende de configuración y del SO | `PGA_AGGREGATE_LIMIT` |
| Advisors | No nativos | `V$SGA_TARGET_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$DB_CACHE_ADVICE`, `V$SHARED_POOL_ADVICE` |
| Redimensionamiento dinámico | `shared_buffers` requiere reinicio | ASMM/AMM redistribuyen en caliente |
| Huge pages | `huge_pages` | `USE_LARGE_PAGES` |
| Errores de memoria típicos | "out of memory", OOM killer → reinicio de backends | ORA-04031, ORA-04030, ORA-04036 |

---

## 9. Enfoque profesional DBA

- **Hacer un presupuesto de memoria** explícito: memoria compartida + memoria privada en el peor caso razonable + sistema operativo + page cache (PostgreSQL). Revisarlo cuando cambien el número de conexiones, los parámetros o la carga.
- **Controlar el número de sesiones activas:** la memoria privada escala con él. Un pooler (PostgreSQL) o la configuración de pools de la aplicación (Oracle) son controles de memoria tanto como de CPU.
- **Evitar el swap y el OOM killer:** configurar el sistema operativo (overcommit, swappiness, huge pages, THP desactivado) y los límites del motor (`PGA_AGGREGATE_LIMIT` en Oracle).
- **Vigilar el desbordamiento a disco:** archivos temporales (PostgreSQL), work areas one-pass/multi-pass (Oracle). Ajustar memoria de trabajo de forma selectiva por carga.
- **No perseguir ratios:** usar el ratio de aciertos como tendencia; medir lecturas físicas, tiempos de E/S y tiempo de respuesta.
- **Usar los advisors (Oracle) y las pruebas controladas (PostgreSQL)** antes de añadir memoria: si el working set ya cabe, más RAM no mejorará el rendimiento.
- **Considerar el crecimiento del working set** en el capacity planning: la pared de la caché aparece de forma brusca.
- **En consolidación y contenedores:** los límites de memoria de cgroups/Kubernetes deben contemplar memoria compartida y privada; un límite demasiado ajustado provoca terminaciones del contenedor.

---

## 10. Consideraciones técnicas

- **`free` de Linux engaña** si se mira la columna `free`: el page cache es memoria reutilizable. Usar `available`.
- **Sumar RSS de procesos sobreestima** el consumo cuando hay memoria compartida; usar PSS (`smem`, `/proc/<pid>/smaps_rollup`).
- **`shared_buffers` demasiado grande** en PostgreSQL puede empeorar el rendimiento: menos page cache, checkpoints más pesados y doble caché ineficiente. Se ajusta con pruebas.
- **AMM en Oracle e HugePages son incompatibles** en Linux.
- **El cambio de `shared_buffers`** (PostgreSQL) y de `SGA_MAX_SIZE` (Oracle) requieren reinicio; planificar ventanas.
- **Fragmentación del shared pool** (Oracle): suele estar relacionada con sentencias sin bind variables; aumentar el pool solo pospone el problema.
- **Miles de particiones o tablas** aumentan la memoria privada por sesión en PostgreSQL (catcache/relcache) y el tamaño del diccionario en Oracle.
- **Memoria y paralelismo:** cada worker paralelo tiene su propia memoria de trabajo; una consulta con 8 workers puede usar 9 veces su `work_mem` por operación.
- **Variabilidad por versión:** valores por defecto, nombres de parámetros (p. ej., buffers SLRU en PG 17) y vistas cambian; contrastar con la documentación de la versión desplegada.

---

## 11. Resumen conceptual

- La RAM es caché de datos, memoria de trabajo y soporte de estructuras compartidas; su latencia es órdenes de magnitud menor que la del almacenamiento.
- Lo determinante es si el **working set** cabe en memoria: por debajo de ese punto, la memoria es la palanca más eficaz; por encima, añadir memoria aporta poco.
- La memoria **compartida** es predecible; la **privada** escala con sesiones y operaciones y es la fuente de riesgos (swap, OOM, errores).
- **PostgreSQL:** `shared_buffers` (clock-sweep, buffer rings) + page cache del sistema operativo (doble caché); `work_mem` por operación, multiplicado por sesiones y workers; desbordamiento a archivos temporales; huge pages y overcommit estricto recomendados en Linux.
- **Oracle:** SGA (buffer cache, shared pool, redo buffer, large pool) y PGA (work areas optimal/one-pass/multi-pass); ASMM con HugePages como configuración habitual; `PGA_AGGREGATE_LIMIT` como protección; advisors para modelar cambios.
- Los ratios de aciertos son indicadores de tendencia, no objetivos.
- El sistema operativo forma parte de la configuración de memoria: swap, overcommit, huge pages, THP y NUMA.

---

## 12. Referencias y documentación

### PostgreSQL

- [Resource Consumption — Memory](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-MEMORY)
- [Managing Kernel Resources (overcommit, huge pages, OOM)](https://www.postgresql.org/docs/current/kernel-resources.html)
- [pg_buffercache](https://www.postgresql.org/docs/current/pgbuffercache.html)
- [pg_backend_memory_contexts](https://www.postgresql.org/docs/current/view-pg-backend-memory-contexts.html)
- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Monitoring Database Activity — pg_stat_database](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-DATABASE-VIEW)
- [Notas de versión de PostgreSQL](https://www.postgresql.org/docs/release/)

### Oracle Database

- [Oracle Database 19c Concepts — Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c Administrator's Guide — Managing Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-memory.html)
- [Oracle Database 19c Performance Tuning Guide — Tuning Database Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [V$PGASTAT (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-PGASTAT.html)
- [V$SGA_TARGET_ADVICE (Database Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SGA_TARGET_ADVICE.html)
- [Oracle Database 19c Installation Guide for Linux — HugePages](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)
- [Oracle Database 23ai Concepts — Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/memory-architecture.html)

### Sistema operativo

- [Linux kernel documentation — HugeTLB pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
- [Linux kernel documentation — Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html)
- [Linux kernel documentation — Overcommit Accounting](https://docs.kernel.org/mm/overcommit-accounting.html)
- [Linux kernel documentation — /proc/sys/vm](https://docs.kernel.org/admin-guide/sysctl/vm.html)

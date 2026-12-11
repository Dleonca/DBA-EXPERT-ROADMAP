# Parámetros del servidor PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** tras el sistema de configuración ([S15D1](S15D1_POSTGRESQL_CONF.md)), la memoria ([S15D2](S15D2_MEMORIA.md)), las conexiones ([S15D3](S15D3_CONEXIONES.md)) y los registros ([S15D4](S15D4_LOGS.md)), este documento recorre los **demás grupos de parámetros** que un DBA configura en un servidor de producción, explicando qué controla cada uno y cómo se relacionan: **WAL y durabilidad** (`wal_level`, `fsync`, `synchronous_commit`, `full_page_writes`, `wal_compression`), ***checkpoints*** (`checkpoint_timeout`, `max_wal_size`, `min_wal_size`, `checkpoint_completion_target`), **archivado y retención del WAL** (`archive_mode`, `archive_command`/`archive_library`, `wal_keep_size`, `max_slot_wal_keep_size`), **replicación** (parámetros básicos del primario y de las réplicas), **procesos y paralelismo** (`max_worker_processes`, `max_parallel_workers`, `max_parallel_workers_per_gather`), ***background writer***, **E/S** (`effective_io_concurrency`, `io_method` en la 18), **costes del optimizador** (`random_page_cost`, `seq_page_cost`, JIT), **autovacuum**, **estadísticas y monitoreo** (`track_*`, `compute_query_id`, `shared_preload_libraries`), y **valores por defecto de las sesiones** (`search_path`, tiempos máximos, zona horaria, aislamiento). Los mecanismos internos que estos parámetros controlan se estudiaron en semanas anteriores (WAL y durabilidad en [S11D2](S11D2_ACID.md), MVCC y autovacuum en [S11D3](S11D3_MVCC.md), estadísticas en [S13D2](S13D2_ESTADISTICAS.md)); aquí el foco es su **configuración**. El ajuste inicial de un servidor concreto es el objeto del Día 6. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Más allá de la memoria y las conexiones, el comportamiento de un servidor PostgreSQL en producción depende de un conjunto de parámetros que controlan:

- Cuánta **seguridad de los datos** se exige en cada confirmación y qué información contiene el WAL.
- Cada cuánto y con qué intensidad se escriben las páginas modificadas (**checkpoints**), lo que determina picos de E/S, el volumen de WAL y el tiempo de recuperación.
- Si el WAL se **archiva** y cuánto se **retiene**, base de las copias de seguridad y de la replicación.
- Cuántos **procesos** y trabajadores **paralelos** puede usar el servidor.
- Cómo **estima el optimizador** el coste de leer datos según el tipo de almacenamiento.
- Con qué agresividad trabaja **autovacuum**.
- Qué **información de monitoreo** se recopila.
- Qué **comportamiento por defecto** tienen las sesiones.

Los valores por defecto de muchos de estos parámetros son conservadores o están pensados para hardware antiguo (por ejemplo, costes de lectura aleatoria propios de discos mecánicos). Configurarlos bien requiere entender **qué mecanismo** controla cada uno y **qué compromiso** representa.

---

## 2. Fundamentos y conceptos

### 2.1. WAL y durabilidad

| Parámetro | Función | Valor habitual | Contexto |
| --- | --- | --- | --- |
| **`wal_level`** | Información que contiene el WAL: `minimal` (solo recuperación tras caída), **`replica`** (por defecto: archivado y réplicas físicas), `logical` (además, decodificación lógica) | `replica`; `logical` si hay replicación lógica o CDC | `postmaster` |
| **`fsync`** | Sincronizar el WAL y los datos con el disco | **Siempre `on`** en producción ([S11D2](S11D2_ACID.md), sección 4.5) | `sighup` |
| **`synchronous_commit`** | A qué espera el `COMMIT` (`off`, `local`, `remote_write`, `on`, `remote_apply`) | `on`; relajado por transacción o rol donde se acepte | `user` |
| `wal_sync_method` | Método de sincronización del WAL | Por defecto de la plataforma (`fdatasync` en Linux); comprobar con `pg_test_fsync` | `sighup` |
| **`full_page_writes`** | Imágenes completas de página tras cada *checkpoint* (protección frente a páginas rotas) | `on` | `sighup` |
| **`wal_compression`** | Compresión de las imágenes completas de página (`off`, `pglz`, `lz4`, `zstd`) | `lz4` o `zstd` (si se compiló con ellos): menos WAL a cambio de algo de CPU | `superuser` |
| `wal_writer_delay`, `wal_writer_flush_after` | Ritmo del *walwriter* (relevante con `synchronous_commit = off`) | Por defecto | `sighup` |
| `commit_delay`, `commit_siblings` | Confirmación agrupada ([S11D1](S11D1_TRANSACCIONES.md), sección 3.3) | Por defecto (0) salvo pruebas | `superuser` / `user` |
| `wal_log_hints` | Registrar en el WAL los cambios de bits de pista (necesario para `pg_rewind` sin sumas de verificación) | `on` si se usa `pg_rewind` y no hay sumas de verificación | `postmaster` |

### 2.2. *Checkpoints*

Un **checkpoint** escribe al disco todas las páginas modificadas de `shared_buffers` y marca en el WAL un punto desde el que empezaría la recuperación tras una caída ([S11D2](S11D2_ACID.md), sección 4.1). Se produce por **tiempo** o por **volumen de WAL**:

| Parámetro | Función | Por defecto | Valor habitual en producción |
| --- | --- | --- | --- |
| **`checkpoint_timeout`** | Tiempo máximo entre *checkpoints* | 5 min | 15–30 min |
| **`max_wal_size`** | Volumen de WAL que dispara un *checkpoint* (límite "blando" del WAL acumulado) | 1 GB | Varios a decenas de GB, según el volumen de escritura |
| `min_wal_size` | WAL que se conserva para reciclar en lugar de eliminar | 80 MB | 1–4 GB |
| **`checkpoint_completion_target`** | Fracción del intervalo en la que se reparten las escrituras del *checkpoint* | **0,9** (desde la 14) | 0,9 |
| `checkpoint_warning` | Registra un aviso si los *checkpoints* por volumen ocurren con más frecuencia que este tiempo | 30 s | Por defecto |
| `checkpoint_flush_after` | Pide al SO que escriba cada cierto volumen para evitar ráfagas | 256 kB (Linux) | Por defecto |

Compromisos:

| *Checkpoints* frecuentes | *Checkpoints* espaciados |
| --- | --- |
| Más escrituras totales (las páginas modificadas repetidamente se escriben más veces) | Menos escrituras totales |
| **Más WAL** (imágenes completas de página tras cada *checkpoint*) | Menos WAL |
| Recuperación tras caída más corta | Recuperación más larga (más WAL que reproducir) |
| Menos espacio en `pg_wal` | Más espacio en `pg_wal` (hasta `max_wal_size` y algo más) |

El objetivo habitual es que la mayoría de los *checkpoints* se produzcan **por tiempo** (no por volumen), con un `max_wal_size` suficiente para el volumen de escritura del intervalo; `pg_stat_checkpointer` (17+; `pg_stat_bgwriter` en versiones anteriores) y `log_checkpoints` indican la proporción.

### 2.3. Archivado y retención del WAL

| Parámetro | Función | Contexto |
| --- | --- | --- |
| **`archive_mode`** | `on` para archivar los segmentos completados (`always` para archivar también en las réplicas) | `postmaster` |
| **`archive_command`** | Comando que copia cada segmento al almacén de archivo (`%p` ruta, `%f` nombre); debe devolver 0 **solo** si la copia es duradera | `sighup` |
| `archive_library` (15+) | Módulo de archivado cargado en el servidor (alternativa más eficiente a un comando por segmento; lo usan herramientas de copia) | `sighup` |
| `archive_timeout` | Fuerza el cambio de segmento cada cierto tiempo en sistemas con poca escritura (para limitar la pérdida potencial en recuperación) | `sighup` |
| `wal_keep_size` | WAL mínimo que se conserva para réplicas sin ranura | `sighup` |
| **`max_slot_wal_keep_size`** | Límite de WAL que pueden retener las **ranuras de replicación**; al superarlo, la ranura se invalida en lugar de llenar el disco | `sighup` |
| `summarize_wal`, `wal_summary_keep_time` (17+) | Resúmenes del WAL para copias incrementales | `sighup` |

Las herramientas de copia (pgBackRest, Barman, WAL-G) proporcionan sus propios comandos o módulos de archivado; un `archive_command` escrito a mano con `cp` no garantiza la durabilidad ni comprueba que el archivo no exista ya. El archivado se estudiará con las copias de seguridad.

### 2.4. Replicación (parámetros básicos)

| Parámetro | Lado | Función |
| --- | --- | --- |
| `max_wal_senders` | Primario | Conexiones de replicación simultáneas (10 por defecto) |
| `max_replication_slots` | Primario | Ranuras de replicación (10 por defecto) |
| `synchronous_standby_names` | Primario | Réplicas síncronas y su selección (`FIRST n (...)`, `ANY n (...)`) |
| `wal_sender_timeout` | Primario | Corte de conexiones de replicación inactivas |
| `hot_standby` | Réplica | Permitir consultas de lectura en la réplica (`on`) |
| `hot_standby_feedback` | Réplica | Informar al primario del horizonte de la réplica ([S11D3](S11D3_MVCC.md), sección 4.5) |
| `max_standby_streaming_delay`, `max_standby_archive_delay` | Réplica | Tiempo antes de cancelar consultas en conflicto |
| `primary_conninfo`, `primary_slot_name` | Réplica | Conexión al primario y ranura |
| `recovery_min_apply_delay` | Réplica | Réplica con retraso deliberado (protección frente a errores lógicos) |

La replicación se estudiará en detalle en su módulo; aquí basta saber que estos parámetros forman parte de la configuración base de cualquier servidor que vaya a tener réplicas (y que `wal_level`, `max_wal_senders` y `max_replication_slots` requieren reinicio, por lo que conviene fijarlos desde el principio).

### 2.5. Procesos y paralelismo

| Parámetro | Función | Por defecto |
| --- | --- | --- |
| **`max_worker_processes`** | Total de procesos de fondo dinámicos (trabajadores paralelos, replicación lógica, extensiones) | 8 |
| **`max_parallel_workers`** | De ellos, cuántos pueden ser trabajadores paralelos de consultas | 8 |
| **`max_parallel_workers_per_gather`** | Trabajadores paralelos por nodo `Gather` de una consulta | 2 |
| `max_parallel_maintenance_workers` | Trabajadores para `CREATE INDEX` y `VACUUM` de índices | 2 |
| `parallel_setup_cost`, `parallel_tuple_cost`, `min_parallel_table_scan_size`, `min_parallel_index_scan_size` | Cuándo considera el optimizador que el paralelismo compensa | — |
| `parallel_leader_participation` | El proceso líder también procesa filas | `on` |

En OLTP, el paralelismo apenas interviene (consultas cortas); en cargas analíticas, aumentar `max_parallel_workers_per_gather` acelera las consultas grandes, a costa de más CPU y memoria (cada trabajador tiene su `work_mem`; [S15D2](S15D2_MEMORIA.md), sección 2.5). `max_worker_processes` limita el total y debe ser coherente con los demás (y con las extensiones y la replicación lógica).

### 2.6. *Background writer* y E/S

| Parámetro | Función |
| --- | --- |
| `bgwriter_delay`, `bgwriter_lru_maxpages`, `bgwriter_lru_multiplier` | Actividad del *background writer* ([S15D2](S15D2_MEMORIA.md), sección 4.2) |
| `backend_flush_after`, `bgwriter_flush_after` | Escritura forzada al SO cada cierto volumen para evitar ráfagas |
| **`effective_io_concurrency`** | Número de lecturas simultáneas que el sistema de almacenamiento puede atender bien; usado para precarga en recorridos de *bitmap* (y, en la 18, en más operaciones). En SSD/NVMe, valores de cientos son habituales; en la 18 el valor por defecto aumentó |
| `maintenance_io_concurrency` | Igual para operaciones de mantenimiento |
| **`io_method`** (18+) | E/S asíncrona: `worker` (por defecto, con `io_workers` procesos), `io_uring` (Linux, si se compiló con soporte) o `sync` (comportamiento clásico) |

### 2.7. Costes del optimizador

El optimizador traduce las operaciones a un coste usando constantes que modelan el hardware:

| Parámetro | Significado | Por defecto | Ajuste habitual |
| --- | --- | --- | --- |
| `seq_page_cost` | Coste de leer una página secuencialmente | 1,0 | 1,0 |
| **`random_page_cost`** | Coste de leer una página de forma aleatoria | **4,0** (discos mecánicos) | **1,1–1,5** en SSD/NVMe o cuando casi todo está en caché |
| `cpu_tuple_cost`, `cpu_index_tuple_cost`, `cpu_operator_cost` | Coste de procesar filas, entradas de índice y operadores | 0,01 / 0,005 / 0,0025 | Por defecto |
| `effective_cache_size` | Caché disponible estimada | 4 GB | [S15D2](S15D2_MEMORIA.md) |
| `default_statistics_target` | Detalle de las estadísticas | 100 | Por columna ([S13D2](S13D2_ESTADISTICAS.md)) |
| `jit`, `jit_above_cost`, `jit_inline_above_cost`, `jit_optimize_above_cost` | Compilación JIT de expresiones con LLVM para consultas costosas | `on` | En OLTP suele **desactivarse** (`jit = off`) o subir los umbrales: la compilación cuesta milisegundos que no compensan en consultas cortas mal estimadas como costosas |
| `plan_cache_mode` | Planes genéricos o personalizados | `auto` | Por función o rol ([S12D1](S12D1_PLPGSQL_AVANZADO.md)) |
| `enable_*` | Activar o desactivar métodos del optimizador | `on` | Solo para diagnóstico por sesión |

Con `random_page_cost = 4` en almacenamiento SSD, el optimizador sobrevalora el coste de los índices y elige recorridos completos con más frecuencia de la debida.

### 2.8. Autovacuum

| Parámetro | Función | Por defecto | Ajuste habitual |
| --- | --- | --- | --- |
| `autovacuum` | Activar autovacuum | `on` | **Nunca desactivarlo** |
| **`autovacuum_max_workers`** | Trabajadores simultáneos | 3 | 4–10 según el número de tablas activas y la CPU |
| `autovacuum_naptime` | Intervalo entre revisiones de cada base | 1 min | Por defecto o menor con muchas bases |
| `autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_threshold` | Umbral de filas muertas | 0,2 / 50 | Global menor (0,05–0,1) y por tabla para las grandes |
| `autovacuum_vacuum_insert_scale_factor`, `..._insert_threshold` | Umbral por inserciones (mapa de visibilidad) | 0,2 / 1000 | — |
| `autovacuum_analyze_scale_factor`, `..._threshold` | Umbral de análisis | 0,1 / 50 | Por tabla ([S13D2](S13D2_ESTADISTICAS.md)) |
| **`autovacuum_vacuum_cost_limit`** | Trabajo permitido entre pausas (compartido entre los trabajadores) | -1 (= `vacuum_cost_limit`, 200) | 1 000–2 000 o más en almacenamiento moderno |
| `autovacuum_vacuum_cost_delay` | Pausa | 2 ms (desde la 12) | Por defecto o menor |
| `autovacuum_freeze_max_age`, `vacuum_freeze_min_age`, `vacuum_freeze_table_age`, `vacuum_failsafe_age` | Congelamiento ([S11D3](S11D3_MVCC.md), sección 3.4) | — | Por defecto salvo casos concretos |
| `autovacuum_work_mem` | Memoria por trabajador | -1 | [S15D2](S15D2_MEMORIA.md) |

El problema más frecuente es un autovacuum **demasiado lento** para la carga (límite de coste bajo): las filas muertas se acumulan y las tablas se hinchan ([S11D3](S11D3_MVCC.md), sección 5.1). En la 18 se añaden mejoras (por ejemplo, un tope absoluto al umbral de filas muertas y la posibilidad de ajustar el número de trabajadores sin reinicio); conviene revisar las notas de la versión.

### 2.9. Estadísticas y monitoreo

| Parámetro | Función | Valor habitual |
| --- | --- | --- |
| `track_activities` | Sentencia actual de cada sesión en `pg_stat_activity` | `on` |
| `track_activity_query_size` | Longitud máxima del texto guardado | 1 024 bytes por defecto; 4 096–16 384 para ver sentencias completas (requiere reinicio) |
| `track_counts` | Estadísticas de tablas e índices (necesarias para autovacuum) | `on` (nunca desactivar) |
| **`track_io_timing`** | Tiempos de E/S en `EXPLAIN (BUFFERS)`, `pg_stat_statements`, `pg_stat_io` | `on` (comprobar coste con `pg_test_timing`) |
| `track_wal_io_timing` | Tiempos de E/S del WAL | `on` si se necesita |
| `track_functions` | Estadísticas de funciones (`pl`, `all`) | `pl` |
| **`compute_query_id`** | Identificador de consulta (para `pg_stat_statements`, registros y `pg_stat_activity`) | `auto` (se activa con `pg_stat_statements`) u `on` |
| **`shared_preload_libraries`** | Extensiones cargadas al arrancar (requiere reinicio) | `pg_stat_statements`, `auto_explain` y las que necesite la operación (pgAudit, `pg_cron`...) |
| `track_commit_timestamp` | Marca de tiempo de confirmación por transacción | Según necesidad (requiere reinicio) |

### 2.10. Valores por defecto de las sesiones

| Parámetro | Función | Consideración |
| --- | --- | --- |
| `search_path` | Esquemas de búsqueda | `"$user", public` por defecto; fijarlo por rol o base y en las funciones `SECURITY DEFINER` |
| `statement_timeout` | Duración máxima de las sentencias | 0 global; valores por rol |
| `lock_timeout` | Espera máxima de bloqueos | Por rol o sesión, especialmente para DDL ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| `idle_in_transaction_session_timeout`, `transaction_timeout` | Sesiones y transacciones abandonadas | [S15D3](S15D3_CONEXIONES.md) |
| `default_transaction_isolation` | Nivel de aislamiento por defecto | `read committed`; por rol si una aplicación necesita otro ([S11D4](S11D4_AISLAMIENTO.md)) |
| `default_transaction_read_only` | Transacciones de solo lectura por defecto | Por rol (usuarios de consulta) |
| `timezone`, `datestyle`, `lc_messages`, `lc_monetary`, `lc_numeric`, `lc_time` | Formato y zona horaria | Coherentes en la organización |
| `client_encoding` | Codificación del cliente | Normalmente la fija el cliente |
| `default_toast_compression` | `pglz` o `lz4` | `lz4` si está disponible (más rápido) |
| `temp_tablespaces`, `default_tablespace` | Ubicación de temporales y objetos nuevos | [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md) |
| `temp_file_limit` | Espacio temporal máximo por proceso | Protege el disco frente a consultas desbocadas |

---

## 3. Arquitectura y componentes

### 3.1. Parámetros que requieren reinicio

Conviene decidirlos al poner el servidor en producción, porque cambiarlos después exige una parada:

| Grupo | Parámetros |
| --- | --- |
| Memoria | `shared_buffers`, `huge_pages`, `max_locks_per_transaction`, cachés SLRU |
| Conexiones | `listen_addresses`, `port`, `max_connections`, `superuser_reserved_connections`, `reserved_connections` |
| WAL y replicación | `wal_level`, `archive_mode`, `max_wal_senders`, `max_replication_slots`, `wal_log_hints`, `track_commit_timestamp` |
| Procesos | `max_worker_processes`, `autovacuum_max_workers` (hasta la 17), `io_method`, `io_workers` |
| Extensiones | `shared_preload_libraries` |
| Monitoreo | `track_activity_query_size` |
| Registros | `logging_collector` |

### 3.2. Relaciones entre parámetros

| Relación | Consecuencia |
| --- | --- |
| `max_worker_processes` ≥ `max_parallel_workers` + trabajadores de replicación lógica + extensiones | Si no, los trabajadores no se lanzan |
| `max_wal_size` y `checkpoint_timeout` | Juntos determinan la frecuencia de los *checkpoints* y el volumen de WAL |
| `wal_compression` y `full_page_writes` | La compresión reduce el coste de las imágenes completas |
| `archive_mode` y espacio de `pg_wal` | Si el archivado falla, el WAL crece hasta llenar el volumen ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md), sección 2.6) |
| Ranuras y `max_slot_wal_keep_size` | Sin límite, una ranura abandonada llena el disco |
| `autovacuum_max_workers` y `autovacuum_vacuum_cost_limit` | El límite de coste se **reparte** entre los trabajadores activos: más trabajadores sin subir el límite no aceleran el total |
| `hot_standby_feedback` y autovacuum del primario | Las consultas largas de la réplica retienen la limpieza en el primario |
| `random_page_cost` y `effective_cache_size` | Juntos determinan la preferencia del optimizador por los índices |
| `track_io_timing` y `pg_test_timing` | El coste de medir depende de la fuente de reloj del sistema |

---

## 4. Funcionamiento interno

### 4.1. Cómo deciden los parámetros de *checkpoint* el ritmo de escritura

1. Un *checkpoint* comienza cuando pasa `checkpoint_timeout` desde el anterior o cuando el WAL generado se acerca a `max_wal_size` (o por `CHECKPOINT` manual, parada o copia base).
2. El *checkpointer* calcula cuántas páginas sucias hay y reparte su escritura para terminar en `checkpoint_completion_target` × intervalo previsto (por ejemplo, en 27 de los 30 minutos), con pausas.
3. Al terminar, sincroniza los archivos (`fsync`) y escribe el registro de *checkpoint* en el WAL y en `pg_control`.
4. Los segmentos de WAL anteriores al punto de *redo* pasan a ser reciclables (si están archivados y no los retienen ranuras ni `wal_keep_size`).
5. Tras el *checkpoint*, la primera modificación de cada página escribe su imagen completa en el WAL: por eso el volumen de WAL aumenta justo después de cada *checkpoint*.

Si los *checkpoints* se disparan por volumen mucho antes del `checkpoint_timeout`, el sistema escribe más (en datos y en WAL) de lo necesario: es la señal para aumentar `max_wal_size`.

### 4.2. El reparto del trabajo de autovacuum

1. El lanzador de autovacuum revisa cada base cada `autovacuum_naptime` / número de bases.
2. Para cada tabla, compara las filas muertas, insertadas y modificadas con los umbrales (globales o de la tabla) y la edad de congelamiento.
3. Lanza trabajadores (hasta `autovacuum_max_workers`) para las tablas que lo necesitan.
4. Cada trabajador acumula "coste" por las páginas que lee (en caché o no) y ensucia; al alcanzar su parte de `autovacuum_vacuum_cost_limit`, duerme `autovacuum_vacuum_cost_delay`.
5. El límite se reparte entre los trabajadores activos (salvo tablas con valores propios): con 5 trabajadores y un límite de 200, cada uno trabaja muy despacio.

En almacenamiento moderno, el límite por defecto (200) suele ser demasiado bajo; subirlo (y, si hace falta, el número de trabajadores) permite a autovacuum seguir el ritmo de la carga.

---

## 5. Conceptos técnicos importantes

### 5.1. Puntos de partida para un servidor OLTP en SSD/NVMe

| Grupo | Parámetros | Punto de partida orientativo |
| --- | --- | --- |
| WAL | `wal_level`, `wal_compression` | `replica` (o `logical`), `lz4`/`zstd` |
| *Checkpoints* | `checkpoint_timeout`, `max_wal_size`, `min_wal_size`, `checkpoint_completion_target` | 15 min, 8–32 GB, 2–4 GB, 0,9 |
| Archivado | `archive_mode`, `archive_command`/`archive_library` | `on` con la herramienta de copias elegida |
| Ranuras | `max_slot_wal_keep_size` | Límite acorde al volumen de WAL disponible |
| Paralelismo | `max_worker_processes`, `max_parallel_workers`, `max_parallel_workers_per_gather` | Núcleos de CPU, núcleos, 2–4 |
| E/S | `effective_io_concurrency`, `random_page_cost` | 200, 1,1 |
| JIT | `jit` | `off` en OLTP (o umbrales mayores) |
| Autovacuum | `autovacuum_max_workers`, `autovacuum_vacuum_cost_limit`, `autovacuum_vacuum_scale_factor` | 5–6, 2 000, 0,05 |
| Monitoreo | `track_io_timing`, `compute_query_id`, `shared_preload_libraries`, `track_activity_query_size` | `on`, `on`, `pg_stat_statements,auto_explain`, 4 096 |
| Sesiones | `idle_in_transaction_session_timeout`, `temp_file_limit` | 5–15 min, según el disco |

Son valores de partida para un tipo de servidor concreto: el Día 6 aborda cómo adaptarlos y verificarlos con la carga real.

### 5.2. Parámetros que no deben tocarse en producción

| Parámetro | Motivo |
| --- | --- |
| `fsync = off` | Riesgo de corrupción irrecuperable |
| `full_page_writes = off` | Riesgo de páginas rotas (salvo sistemas de archivos con escrituras atómicas garantizadas) |
| `autovacuum = off` | Hinchazón y riesgo de reinicio circular de XID |
| `track_counts = off` | Autovacuum deja de funcionar |
| `zero_damaged_pages`, `ignore_checksum_failure`, `ignore_system_indexes` | Opciones de recuperación de emergencia que pueden ocultar o destruir datos |
| `enable_*` globales | Afectan a todas las consultas |

### 5.3. Cómo verificar el efecto de los cambios

| Parámetro | Indicador |
| --- | --- |
| *Checkpoints* | `pg_stat_checkpointer` (`num_timed` frente a `num_requested`), `log_checkpoints` |
| WAL | `pg_stat_wal` (volumen, imágenes completas de página), crecimiento de `pg_wal` |
| Archivado | `pg_stat_archiver` |
| Autovacuum | `pg_stat_user_tables` (`n_dead_tup`, `last_autovacuum`), `log_autovacuum_min_duration`, `pg_stat_progress_vacuum` |
| Paralelismo | `Workers Launched` en los planes |
| Costes del optimizador | Planes de las consultas críticas antes y después ([S13D3](S13D3_PLANES_EJECUCION.md)) |
| JIT | Sección `JIT` de `EXPLAIN ANALYZE` (tiempo de compilación) |
| E/S | `pg_stat_io`, tiempos de E/S |

---

## 6. Ejemplos ilustrativos

### 6.1. Fragmentos de configuración (orientativos)

```ini
# conf.d/30-wal-checkpoints.conf
wal_level = replica
wal_compression = lz4
checkpoint_timeout = 15min
max_wal_size = 16GB
min_wal_size = 2GB
checkpoint_completion_target = 0.9
archive_mode = on
archive_command = 'pgbackrest --stanza=erp archive-push %p'   # herramienta de copias (se verá en su módulo)
max_wal_senders = 10
max_replication_slots = 10
max_slot_wal_keep_size = 100GB
```

```ini
# conf.d/50-autovacuum.conf
autovacuum_max_workers = 6
autovacuum_naptime = 30s
autovacuum_vacuum_scale_factor = 0.05
autovacuum_analyze_scale_factor = 0.05
autovacuum_vacuum_cost_limit = 2000
autovacuum_vacuum_cost_delay = 2ms
```

```ini
# conf.d/60-optimizador.conf  (almacenamiento NVMe)
random_page_cost = 1.1
effective_io_concurrency = 200
maintenance_io_concurrency = 200
max_worker_processes = 16
max_parallel_workers = 16
max_parallel_workers_per_gather = 2
max_parallel_maintenance_workers = 4
jit = off
```

```ini
# conf.d/70-monitoreo-y-sesiones.conf
shared_preload_libraries = 'pg_stat_statements,auto_explain'
compute_query_id = on
track_io_timing = on
track_functions = pl
track_activity_query_size = 4096
idle_in_transaction_session_timeout = 10min
temp_file_limit = 50GB
default_toast_compression = lz4
```

### 6.2. ¿Los *checkpoints* ocurren por tiempo o por volumen? (17+)

```sql
SELECT num_timed, num_requested,
       round(100.0 * num_requested / NULLIF(num_timed + num_requested, 0), 1) AS pct_por_volumen,
       buffers_written, write_time, sync_time, stats_reset
FROM   pg_stat_checkpointer;
```

```text
 num_timed | num_requested | pct_por_volumen | buffers_written
-----------+---------------+-----------------+-----------------
       412 |          1840 |            81.7 |       904223110
```

Resultado ilustrativo: el 82 % de los *checkpoints* se disparan por volumen de WAL: `max_wal_size` es pequeño para la carga. En versiones anteriores a la 17, la información está en `pg_stat_bgwriter` (`checkpoints_timed`, `checkpoints_req`).

### 6.3. Volumen de WAL e imágenes completas de página

```sql
SELECT wal_records, wal_fpi, pg_size_pretty(wal_bytes) AS wal_total,
       round(100.0 * wal_fpi / NULLIF(wal_records, 0), 1) AS pct_registros_fpi, stats_reset
FROM   pg_stat_wal;
```

Una proporción alta de imágenes completas de página (`wal_fpi`) sugiere *checkpoints* demasiado frecuentes o falta de compresión del WAL.

### 6.4. Autovacuum: ¿da abasto?

```sql
SELECT relname, n_dead_tup, n_live_tup, last_autovacuum, autovacuum_count
FROM   pg_stat_user_tables
WHERE  n_dead_tup > 100000
ORDER  BY n_dead_tup DESC
LIMIT  10;

-- Trabajadores en curso
SELECT pid, datname, relid::regclass AS tabla, phase, heap_blks_scanned, heap_blks_total
FROM   pg_stat_progress_vacuum;
```

Tablas con muchas filas muertas y un `last_autovacuum` antiguo, con todos los trabajadores siempre ocupados, indican que autovacuum necesita más límite de coste o más trabajadores.

### 6.5. Efecto de `random_page_cost` en un plan

```sql
SET random_page_cost = 4;
EXPLAIN SELECT * FROM pedido WHERE cliente_id BETWEEN 1000 AND 3000;
--  Seq Scan on pedido  (cost=0.00..482113.00 rows=410000 ...)

SET random_page_cost = 1.1;
EXPLAIN SELECT * FROM pedido WHERE cliente_id BETWEEN 1000 AND 3000;
--  Bitmap Heap Scan on pedido  (cost=8811.20..231402.55 rows=410000 ...)
--    ->  Bitmap Index Scan on pedido_cliente_idx ...
RESET random_page_cost;
```

Planes ilustrativos: con el coste de lectura aleatoria propio de discos mecánicos, el optimizador prefería recorrer toda la tabla; con el adecuado para NVMe, usa el índice.

### 6.6. JIT en una consulta OLTP

```text
 Planning Time: 0.412 ms
 JIT:
   Functions: 18
   Options: Inlining true, Optimization true, Expressions true, Deforming true
   Timing: Generation 2.1 ms, Inlining 41.0 ms, Optimization 88.3 ms, Emission 51.7 ms, Total 183.1 ms
 Execution Time: 191.882 ms
```

Una consulta que se ejecuta en 9 ms tarda 192 ms porque el optimizador estimó un coste alto (por ejemplo, por estadísticas desactualizadas) y activó JIT: el caso típico en el que se desactiva JIT en sistemas OLTP.

### 6.7. Revisar los parámetros que difieren de los valores por defecto

```sql
SELECT name, setting, unit, source, sourcefile
FROM   pg_settings
WHERE  source NOT IN ('default', 'override')
ORDER  BY category, name;
```

Es la forma más rápida de conocer la configuración real de un servidor heredado.

---

## 7. Enfoque profesional DBA

- **Conocer el mecanismo** que controla cada grupo de parámetros (WAL, *checkpoints*, archivado, replicación, procesos, E/S, optimizador, autovacuum, monitoreo, sesiones) antes de cambiarlos.
- **Fijar desde el principio** los parámetros que requieren reinicio (`wal_level`, `archive_mode`, `max_wal_senders`, `max_replication_slots`, `max_worker_processes`, `shared_preload_libraries`, `track_activity_query_size`, `logging_collector`).
- **Ajustar los *checkpoints*** para que se produzcan por tiempo, con `max_wal_size` suficiente y compresión del WAL; vigilar `pg_stat_checkpointer` y `pg_stat_wal`.
- **Proteger el espacio del WAL**: archivado fiable con una herramienta de copias, límite de retención de las ranuras.
- **Adaptar los costes del optimizador al almacenamiento** (`random_page_cost`, `effective_io_concurrency`) y valorar JIT según la carga.
- **Dar a autovacuum la capacidad necesaria** (trabajadores, límite de coste, umbrales por tabla) y vigilar las filas muertas.
- **Activar el monitoreo** (`pg_stat_statements`, `track_io_timing`, `compute_query_id`) desde la instalación.
- **No tocar nunca** los parámetros que comprometen la integridad (`fsync`, `full_page_writes`, `autovacuum`, `track_counts`) ni dejar opciones de emergencia activadas.
- **Verificar cada cambio** con los indicadores correspondientes y documentarlo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `max_wal_size` por defecto (1 GB) con mucha escritura | *Checkpoints* constantes, más WAL y E/S | Aumentarlo; comprobar `num_requested` |
| `checkpoint_timeout` muy largo | Recuperación tras caída larga | Equilibrar con el RTO |
| `wal_level = minimal` | Sin archivado ni réplicas | `replica` como mínimo |
| `archive_command` casero con `cp` | Archivos no duraderos o sobrescritos; WAL perdido | Herramientas de copia |
| Archivado fallando sin alerta | `pg_wal` lleno y parada del servidor | Vigilar `pg_stat_archiver` |
| Ranuras sin `max_slot_wal_keep_size` | Disco lleno por una réplica abandonada | Fijar el límite y vigilar |
| `random_page_cost = 4` en SSD | Índices infrautilizados | 1,1–1,5 |
| JIT activo en OLTP | Latencias altas en consultas sobreestimadas | `jit = off` o umbrales mayores |
| Autovacuum con el límite de coste por defecto | Hinchazón | Subir el límite y ajustar umbrales |
| Más trabajadores de autovacuum sin subir el límite | Cada uno más lento, sin ganancia total | Ajustar ambos |
| `max_worker_processes` bajo | Trabajadores paralelos o de replicación lógica que no se lanzan | Coherencia entre parámetros |
| `track_activity_query_size` pequeño | Sentencias truncadas en `pg_stat_activity` | Aumentarlo (reinicio) |
| Sin `shared_preload_libraries` de monitoreo | Diagnóstico limitado; añadirlas requiere reinicio | Incluirlas desde el principio |
| `temp_file_limit` sin fijar | Consultas desbocadas que llenan el disco | Límite razonable |
| Opciones de emergencia (`zero_damaged_pages`) olvidadas | Pérdida silenciosa de datos | Desactivarlas tras su uso |

---

## 9. Resumen conceptual

- **WAL y durabilidad**: `wal_level` (`replica` o `logical`), `fsync` y `full_page_writes` siempre activos, `synchronous_commit` ajustable por transacción y `wal_compression` para reducir el volumen.
- **Checkpoints**: `checkpoint_timeout`, `max_wal_size`, `min_wal_size` y `checkpoint_completion_target` (0,9) determinan el ritmo de escritura, el volumen de WAL y el tiempo de recuperación; deben producirse mayoritariamente por tiempo.
- **Archivado y retención**: `archive_mode`, `archive_command`/`archive_library` con herramientas de copia, y `max_slot_wal_keep_size` para que las ranuras no llenen el disco.
- **Replicación**: `max_wal_senders`, `max_replication_slots` y los parámetros de las réplicas se fijan desde el principio (varios requieren reinicio).
- **Procesos y paralelismo**: `max_worker_processes`, `max_parallel_workers`, `max_parallel_workers_per_gather` y `max_parallel_maintenance_workers`, coherentes entre sí y con la CPU.
- **E/S y optimizador**: `effective_io_concurrency`, `io_method` (18+), `random_page_cost` (1,1–1,5 en SSD) y JIT (frecuentemente desactivado en OLTP).
- **Autovacuum**: nunca desactivado; trabajadores, **límite de coste** (compartido entre trabajadores) y umbrales por tabla adecuados a la carga.
- **Monitoreo**: `track_io_timing`, `compute_query_id`, `track_activity_query_size` y `shared_preload_libraries` con `pg_stat_statements` y `auto_explain` desde la instalación.
- **Sesiones**: `search_path`, tiempos máximos, aislamiento, zona horaria y `temp_file_limit` como valores por defecto controlados.
- Cada cambio se verifica con su indicador (`pg_stat_checkpointer`, `pg_stat_wal`, `pg_stat_archiver`, `pg_stat_user_tables`, planes, `pg_stat_io`) y se documenta; los parámetros que comprometen la integridad no se tocan.

---

## Referencias y documentación oficial

- [PostgreSQL — Write Ahead Log (WAL, *checkpoints*, archivado)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL — WAL Configuration (explicación de los *checkpoints*)](https://www.postgresql.org/docs/current/wal-configuration.html)
- [PostgreSQL — Replication (parámetros del primario y de las réplicas)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [PostgreSQL — Resource Consumption (procesos, E/S asíncrona, *background writer*, paralelismo)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Query Planning (costes, JIT, `enable_*`)](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL — Automatic Vacuuming](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html)
- [PostgreSQL — Run-time Statistics (`track_*`, `compute_query_id`)](https://www.postgresql.org/docs/current/runtime-config-statistics.html)
- [PostgreSQL — Client Connection Defaults](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — Developer Options (opciones de emergencia)](https://www.postgresql.org/docs/current/runtime-config-developer.html)
- [PostgreSQL — The Cumulative Statistics System (`pg_stat_checkpointer`, `pg_stat_wal`, `pg_stat_archiver`, `pg_stat_io`)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — Just-in-Time Compilation (JIT)](https://www.postgresql.org/docs/current/jit.html)
- [PostgreSQL 18 — Release Notes (E/S asíncrona, valores por defecto, autovacuum)](https://www.postgresql.org/docs/release/18.0/)

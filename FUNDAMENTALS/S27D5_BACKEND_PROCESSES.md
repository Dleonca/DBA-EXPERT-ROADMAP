# Procesos de PostgreSQL por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la lista de procesos y su función general se presentaron en [S3D1](S3D1_PostgreSQL_Arquitectura.md) (secciones 3.2 a 3.4); el modelo de un proceso por conexión y el ciclo de vida de una conexión, en [S15D3](S15D3_CONEXIONES.md); las sesiones, sus estados y su cancelación, en [S22D3](S22D3_SESIONES.md). Este documento estudia los **procesos desde dentro**: el ***postmaster*** como supervisor (creación de procesos con `fork()`, por qué no toca la memoria compartida, **gestión de caídas** y reinicio); el **ciclo de vida de un proceso servidor** en el código (`BackendStartup`, autenticación, `InitPostgres`, bucle de `PostgresMain`) y el **protocolo** cliente-servidor (simple y extendido); los **procesos auxiliares** y su función interna (incluidos el resumidor de WAL de la 17 y los trabajadores de E/S de la 18); los **trabajadores en segundo plano** y los **trabajadores paralelos** con sus límites; las **entradas PGPROC** y ProcArray; las **señales** y su significado interno; el **título del proceso** y su uso en el diagnóstico; y la observación de los procesos con las herramientas del SO. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL es un sistema **multiproceso**: cada conexión tiene su propio proceso del sistema operativo y cada función auxiliar (escritura de búferes, *checkpoints*, WAL, autovacuum, archivado, replicación) tiene el suyo. Todos son hijos de un único proceso supervisor, el ***postmaster***, y se coordinan a través de la memoria compartida, los *latches* y las señales ([S27D1](S27D1_ARQUITECTURA_INTERNA.md), sección 3.2).

Entender este modelo explica comportamientos que sorprenden en producción:

- Por qué la muerte de **un** proceso servidor (por el *OOM killer* o un fallo) provoca el **reinicio de todas las sesiones**.
- Por qué `kill -9` a un proceso servidor es peligroso y `pg_terminate_backend` no.
- Por qué el número de procesos paralelos de una consulta a veces es menor del planificado.
- Por qué cambiar `max_worker_processes` exige reinicio.
- Cómo identificar en `ps` qué hace cada proceso.

---

## 2. Fundamentos y conceptos

### 2.1. El *postmaster*

| Responsabilidad | Detalle |
| --- | --- |
| Arranque | Lee la configuración, crea la memoria compartida, carga `shared_preload_libraries`, abre los *sockets* de escucha, lanza los procesos auxiliares ([S27D1](S27D1_ARQUITECTURA_INTERNA.md), sección 3.1) |
| Conexiones | Por cada conexión entrante, hace **`fork()`** y el hijo se encarga de todo (autenticación incluida) |
| Supervisión | Recibe `SIGCHLD` cuando un hijo termina y decide qué hacer |
| Señales del administrador | `SIGHUP` (recargar configuración y reenviar a los hijos), `SIGTERM`/`SIGINT`/`SIGQUIT` (modos de parada *smart*, *fast*, *immediate*) ([S14D4](S14D4_PG_CTL_SYSTEMD.md)) |
| Diseño defensivo | **No accede** a las estructuras compartidas que pueden quedar corruptas (no toma *LWLocks*, no lee tablas): así puede sobrevivir a la caída de cualquier hijo y reiniciar el sistema |
| Windows | Sin `fork()`, usa `EXEC_BACKEND`: cada proceso se lanza de nuevo y se reconecta a la memoria compartida (arranque más costoso) |

### 2.2. Gestión de caídas

| Evento | Reacción del *postmaster* |
| --- | --- |
| Un proceso servidor termina **normalmente** (cliente desconectado, `pg_terminate_backend`) | Libera su entrada; nada más |
| Un proceso servidor o auxiliar termina de forma **anormal** (señal `SIGKILL`/`SIGSEGV`, código de salida inesperado) | Supone que la memoria compartida puede estar **inconsistente** (el proceso pudo morir con un *spinlock* o *LWLock* tomado, a mitad de modificar una página): envía `SIGQUIT` a **todos** los procesos, espera a que terminen, **reinicializa la memoria compartida** y lanza la **recuperación** desde el último *checkpoint* |
| `restart_after_crash = on` (por defecto) | Reinicio automático tras la recuperación; con `off` (útil con gestores de alta disponibilidad como Patroni), el clúster queda detenido para que el gestor decida |
| Registro | `server process (PID N) was terminated by signal 9: Killed`, `terminating any other active server processes`, `all server processes terminated; reinitializing`, `database system was interrupted; last known up at ...`, `redo starts at ...` ([S24D5](S24D5_LOGS.md)) |

Este es el precio del modelo multiproceso con memoria compartida: el aislamiento de procesos no protege la memoria común, y PostgreSQL prefiere la **seguridad** (reinicio y recuperación) a arriesgarse a continuar con estructuras corruptas.

### 2.3. Ciclo de vida de un proceso servidor

```text
postmaster: accept() ──► fork() ──► BackendStartup
   hijo:
   1. Leer el paquete de inicio (usuario, base, opciones); negociar TLS/GSS
   2. Evaluar pg_hba.conf y autenticar (ClientAuthentication)           [S16D4]
   3. InitPostgres: registrarse en ProcArray (entrada PGPROC), conectar a la base,
      comprobar CONNECT y límites, cargar cachés básicas del catálogo, aplicar parámetros de base y rol
   4. Enviar ReadyForQuery
   5. PostgresMain: bucle
        ReadCommand (espera ClientRead) ──► procesar el mensaje ──► responder ──► ReadyForQuery
   6. Terminate (o error FATAL, o señal): abortar la transacción abierta, liberar bloqueos,
      eliminar tablas temporales, salir con código 0
```

### 2.4. Protocolo cliente-servidor

| Flujo | Mensajes | Características |
| --- | --- | --- |
| **Simple** | `Query` (texto con una o varias sentencias) → filas → `CommandComplete` → `ReadyForQuery` | Sencillo; los valores van en el texto (riesgo de inyección si se concatenan); análisis y planificación en cada ejecución |
| **Extendido** | `Parse` (sentencia con parámetros `$1`) → `Bind` (valores) → `Describe` → `Execute` → `Sync` | Sentencias preparadas con nombre o sin nombre; parámetros separados del texto; reutilización del análisis y, según `plan_cache_mode`, del plan |
| *Pipelining* | Varios mensajes extendidos sin esperar respuesta (libpq 14+) | Menos viajes de red |
| `COPY` | Subprotocolo de transferencia masiva | Cargas eficientes |
| Cancelación | Conexión **nueva** con un `CancelRequest` (PID + clave secreta) | Por eso cancelar desde el cliente requiere acceso de red al servidor |
| Notificaciones | `NotificationResponse` (`LISTEN`/`NOTIFY`) | Asíncronas |

Esto explica las limitaciones de los *pools* en modo transacción con las sentencias preparadas con nombre (el estado de `Parse` vive en la sesión del servidor) ([S22D4](S22D4_CONEXIONES.md)).

---

## 3. Arquitectura y componentes

### 3.1. Procesos auxiliares

| Proceso (`backend_type`) | Función interna | Configuración relacionada |
| --- | --- | --- |
| `checkpointer` | *Checkpoints*; también recibe y ejecuta las peticiones de `fsync` de otros procesos | `checkpoint_*`, `max_wal_size` |
| `background writer` | Escribe búferes sucios por delante del reloj ([S27D3](S27D3_BUFFER_MANAGER.md)) | `bgwriter_*` |
| `walwriter` | Escribe y sincroniza periódicamente el WAL de transacciones asíncronas y despeja los búferes de WAL | `wal_writer_delay`, `wal_writer_flush_after` |
| `autovacuum launcher` / `autovacuum worker` | Planifica y ejecuta la limpieza ([S17D5](S17D5_AUTOVACUUM.md)) | `autovacuum_*` |
| `archiver` | Ejecuta `archive_command`/`archive_library` por cada segmento listo (`.ready` en `pg_wal/archive_status`) | `archive_*` |
| `logger` (*syslogger*) | Recoge la salida de error de todos los procesos y escribe los archivos de registro | `logging_collector` ([S15D4](S15D4_LOGS.md)) |
| `startup` | Recuperación tras una caída y aplicación continua del WAL en réplicas | — |
| `walsender` | Envía WAL a réplicas o clientes de replicación (uno por conexión) | `max_wal_senders` |
| `walreceiver` | En la réplica, recibe WAL del primario | `primary_conninfo` |
| `walsummarizer` (17+) | Resume el WAL para las **copias incrementales** de `pg_basebackup` | `summarize_wal` |
| `logical replication launcher` / `worker` | Replicación lógica (suscripciones) | `max_logical_replication_workers` |
| `io worker` (18+) | E/S asíncrona con `io_method = worker` ([S27D3](S27D3_BUFFER_MANAGER.md), sección 3.4) | `io_workers` |
| `slotsync worker` (17+) | Sincroniza *slots* lógicos hacia la réplica para la conmutación | `sync_replication_slots` |
| *Stats collector* | **Eliminado en la 15** (estadísticas en memoria compartida) ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) | — |

### 3.2. Trabajadores en segundo plano y paralelos

| Tipo | Detalle |
| --- | --- |
| **Trabajadores en segundo plano** (*background workers*) | Procesos registrados por extensiones (`pg_cron`, `pg_prewarm` *autoprewarm*, `pg_squeeze`) o por el núcleo (replicación lógica, trabajadores paralelos) |
| **`max_worker_processes`** (8 por defecto) | Límite **total** de trabajadores en segundo plano (incluye los paralelos y los de replicación lógica); **estático** (dimensiona la memoria compartida) |
| **`max_parallel_workers`** (8) | Límite de trabajadores paralelos simultáneos (dentro del anterior) |
| `max_parallel_workers_per_gather` (2) | Trabajadores por nodo `Gather` de una consulta |
| `max_parallel_maintenance_workers` (2) | Para `CREATE INDEX` y `VACUUM` paralelos |
| Consecuencia | Si no hay trabajadores libres al ejecutar, la consulta usa **menos** de los planificados (`Workers Planned: 4` / `Workers Launched: 1` en `EXPLAIN ANALYZE`) y puede ser mucho más lenta |

### 3.3. PGPROC y ProcArray

| Estructura | Contenido |
| --- | --- |
| **PGPROC** (una por proceso, en memoria compartida) | PID, base de datos, rol, XID y `xmin`, estado de espera (bloqueo esperado, evento de espera), *latch*, bloqueos *fast-path*, cola de espera de bloqueos |
| **ProcArray** | Lista de las PGPROC activas; base del cálculo de **instantáneas** y del horizonte de limpieza ([S22D3](S22D3_SESIONES.md), sección 3.1) |
| Dimensionamiento | `max_connections + autovacuum_max_workers (+1) + max_worker_processes + max_wal_senders + auxiliares`: todas las estructuras por proceso se reservan al arrancar |
| Contención | `LWLock:ProcArray` con muchísimas conexiones y transacciones cortas (muy mejorado desde la 14 con el rediseño del cálculo de instantáneas) |

### 3.4. Señales

| Señal | Destino | Efecto interno |
| --- | --- | --- |
| `SIGHUP` | *Postmaster* → todos | Releer la configuración en el siguiente punto seguro (`pg_reload_conf()`) |
| `SIGINT` | Proceso servidor | **Cancelar** la sentencia actual (`pg_cancel_backend`) ([S22D3](S22D3_SESIONES.md)) |
| `SIGTERM` | Proceso servidor | **Terminar** la sesión ordenadamente (`pg_terminate_backend`) |
| `SIGQUIT` | *Postmaster* → todos | Salida **inmediata** sin limpieza (parada *immediate* o tras una caída) |
| `SIGUSR1` | Cualquier proceso | Señal multiplexada (*procsignal*): avisos de catálogo (*sinval*), conflictos de recuperación, peticiones de barreras, volcado de contextos de memoria |
| `SIGUSR2` | Algunos auxiliares | Usos específicos (por ejemplo, el *checkpointer* durante la parada) |
| `SIGKILL` (`kill -9`) | — | No se puede capturar: el proceso muere sin limpiar → el *postmaster* lo trata como **caída** (§2.2) |

### 3.5. Título del proceso

Con `update_process_title = on` (por defecto en Linux), cada proceso muestra en `ps` su estado:

```text
postgres: 17/main: app_user erp 10.0.2.40(51234) idle
postgres: 17/main: app_user erp 10.0.2.41(40112) SELECT
postgres: 17/main: informes erp 10.0.2.55(33210) idle in transaction
postgres: 17/main: checkpointer
postgres: 17/main: autovacuum worker erp
postgres: 17/main: walsender replicador 10.0.3.11(41002) streaming 4A/1B2C3D40
```

| Campo | Significado |
| --- | --- |
| `cluster_name` | Identifica el clúster cuando hay varios en el servidor |
| Usuario, base, origen | De la sesión |
| Estado | `idle`, `idle in transaction`, la sentencia en curso (etiqueta del comando), `waiting` en versiones antiguas |

Es una forma rápida de relacionar el consumo de CPU o memoria de `top` con la actividad sin conectarse a la base.

---

## 4. Funcionamiento interno

### 4.1. Secuencia de una caída y su recuperación

```text
1. El núcleo mata con SIGKILL el proceso 48211 (OOM killer)
2. postmaster recibe SIGCHLD; código de salida anormal
3. LOG: server process (PID 48211) was terminated by signal 9: Killed
4. postmaster envía SIGQUIT a todos los procesos; las sesiones reciben:
   "terminating connection because of crash of another server process"
5. Todos terminan; postmaster reinicializa la memoria compartida
6. Lanza el proceso startup: recuperación desde el último checkpoint (redo del WAL)
7. LOG: database system is ready to accept connections
8. Las aplicaciones reconectan (tormenta de reconexión: S22D4)
```

La duración depende del WAL que haya que aplicar (distancia desde el último *checkpoint*: `checkpoint_timeout`, `max_wal_size`).

### 4.2. Por qué `pg_terminate_backend` es seguro y `kill -9` no

| Acción | Señal | Lo que hace el proceso | Efecto global |
| --- | --- | --- | --- |
| `pg_terminate_backend(pid)` | `SIGTERM` | En el siguiente punto de comprobación: aborta la transacción, libera bloqueos y recursos, sale normalmente | Solo esa sesión |
| `kill -9 pid` | `SIGKILL` | Muere al instante, quizá con estructuras compartidas a medio modificar | **Reinicio de todas las sesiones** y recuperación |
| `kill -9` al *postmaster* | `SIGKILL` | Los hijos quedan huérfanos; la memoria compartida sigue en uso | No se puede arrancar un nuevo *postmaster* hasta que terminen los hijos (protección contra dos instancias sobre los mismos datos) |

---

## 5. Conceptos técnicos importantes

### 5.1. Observación de los procesos

| Herramienta | Uso |
| --- | --- |
| `pg_stat_activity` (`backend_type`, `pid`, `leader_pid`) | Todos los procesos, incluidos los auxiliares |
| `ps -ef --forest -u postgres` / `ps -o pid,ppid,rss,pcpu,cmd` | Árbol de procesos y títulos |
| `top`, `pidstat -u -r -d 1` | CPU, memoria y E/S por proceso |
| `/proc/<pid>/status`, `smaps_rollup`, `io` | Memoria, E/S acumulada del proceso |
| `strace -p <pid>` | Llamadas al sistema (diagnóstico puntual) |
| `perf top -p <pid>` | Funciones que consumen CPU ([S27D1](S27D1_ARQUITECTURA_INTERNA.md), ejemplo 6.5) |
| `pg_stat_io` por `backend_type` | E/S por tipo de proceso |
| `pg_postmaster_start_time()` | Último arranque (o reinicio tras una caída) |

### 5.2. Modelo de procesos: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Mes 8) |
| --- | --- | --- |
| Conexiones | Un proceso por conexión (`fork` del *postmaster*) | Proceso dedicado (o hilo con `THREADED_EXECUTION`), o servidores compartidos |
| Supervisor | *Postmaster* | PMON (limpieza de procesos), *listener* para las conexiones |
| Muerte de un proceso de usuario | Reinicio de todas las sesiones y recuperación | PMON limpia el proceso; la instancia sigue |
| Muerte de un proceso de fondo crítico | Reinicio y recuperación | La instancia se detiene |
| Trabajadores paralelos | Trabajadores en segundo plano, `max_worker_processes` | Servidores de ejecución paralela (`PARALLEL_MAX_SERVERS`) |
| Hilos | No (hay debate en la comunidad sobre un modelo multihilo, sin decisión para las versiones estables actuales) | Opción multihilo en Linux |

La diferencia en la gestión de caídas de procesos de usuario es una de las más relevantes operativamente: en PostgreSQL, proteger a los procesos servidor del *OOM killer* y de las señales `SIGKILL` es parte de la estabilidad del servicio ([S27D4](S27D4_MEMORY_CONTEXTS.md), sección 4.2).

---

## 6. Ejemplos ilustrativos

### 6.1. Todos los procesos del clúster

```sql
SELECT pid, backend_type, usename, datname, state, wait_event_type || ':' || wait_event AS espera,
       backend_start
FROM   pg_stat_activity
ORDER  BY backend_type, backend_start;
```

### 6.2. Árbol de procesos en el SO

```bash
ps -ef --forest | grep -E 'postgres|postmaster' | grep -v grep
```

```text
postgres  1201     1  /usr/lib/postgresql/17/bin/postgres -D /var/lib/postgresql/17/main
postgres  1205  1201   \_ postgres: 17/main: checkpointer
postgres  1206  1201   \_ postgres: 17/main: background writer
postgres  1208  1201   \_ postgres: 17/main: walwriter
postgres  1209  1201   \_ postgres: 17/main: autovacuum launcher
postgres  1210  1201   \_ postgres: 17/main: archiver last was 000000010000004A0000001B
postgres  1211  1201   \_ postgres: 17/main: logical replication launcher
postgres 48190  1201   \_ postgres: 17/main: app_user erp 10.0.2.40(51234) idle
postgres 48211  1201   \_ postgres: 17/main: informes erp 10.0.2.55(33210) SELECT
postgres 48230  1201   \_ postgres: 17/main: parallel worker for PID 48211
```

### 6.3. Trabajadores paralelos insuficientes

```sql
EXPLAIN (ANALYZE) SELECT count(*) FROM app.historico WHERE fecha >= '2026-01-01';
```

```text
 Finalize Aggregate (actual time=41022.3..41022.3 rows=1 loops=1)
   ->  Gather (actual time=41020.1..41022.2 rows=2 loops=1)
         Workers Planned: 4
         Workers Launched: 1
```

```sql
SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'parallel worker';
SHOW max_worker_processes; SHOW max_parallel_workers;
```

Solo se lanzó un trabajador de cuatro: el límite global estaba ocupado por otras consultas. Ajustar los límites (respetando la CPU disponible) o reducir el paralelismo de las consultas concurrentes.

### 6.4. Registro de una caída por el *OOM killer*

```text
LOG:  server process (PID 48211) was terminated by signal 9: Killed
DETAIL:  Failed process was running: SELECT ... FROM pedidos p JOIN lineas l ...
LOG:  terminating any other active server processes
LOG:  all server processes terminated; reinitializing
LOG:  database system was interrupted; last known up at 2026-12-11 10:02:14 UTC
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at 4A/0F00A1B8
LOG:  redo done at 4A/1B2C3D40 system usage: CPU: user: 3.10 s, system: 1.22 s, elapsed: 6.41 s
LOG:  database system is ready to accept connections
```

### 6.5. Dimensionar los trabajadores en segundo plano

```ini
# Servidor de 32 núcleos con pg_cron, autoprewarm y 2 suscripciones lógicas (orientativo)
max_worker_processes = 24                 # requiere reinicio
max_parallel_workers = 16
max_parallel_workers_per_gather = 4
max_parallel_maintenance_workers = 4
max_logical_replication_workers = 4
```

### 6.6. Relacionar CPU del SO con la sesión

```bash
top -b -n1 -u postgres | head -15          # proceso 48211 al 100 % de CPU
```

```sql
SELECT pid, usename, application_name, state, now() - query_start AS duracion, LEFT(query, 80)
FROM   pg_stat_activity WHERE pid = 48211;
```

---

## 7. Enfoque profesional DBA

- **Entender el papel del *postmaster*** y por qué la caída de un proceso servidor reinicia todas las sesiones.
- **Proteger los procesos** del *OOM killer* y no usar nunca `kill -9`; usar `pg_cancel_backend`/`pg_terminate_backend`.
- **Conocer el ciclo de vida** del proceso servidor y el **protocolo** para interpretar esperas (`ClientRead`), cancelaciones y limitaciones de los *pools*.
- **Conocer los procesos auxiliares** de cada versión (resumidor de WAL, trabajadores de E/S, sincronización de *slots*) y su configuración.
- **Dimensionar los trabajadores** en segundo plano y paralelos de forma coherente con la CPU y las extensiones.
- **Usar los títulos de proceso** y las herramientas del SO para relacionar consumo y actividad.
- **Configurar `restart_after_crash`** según el gestor de alta disponibilidad.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `kill -9` a un proceso servidor | Reinicio de todas las sesiones | Funciones de señalización |
| `kill -9` al *postmaster* | Clúster bloqueado por procesos huérfanos | Parada controlada |
| *OOM killer* sin protección | Caídas periódicas | Sobrecompromiso y `oom_score_adj` |
| `max_worker_processes` insuficiente | Paralelismo y extensiones limitados | Dimensionar (requiere reinicio) |
| Paralelismo alto con mucha concurrencia | Saturación de CPU | Límites coherentes con los núcleos |
| `restart_after_crash = on` con Patroni | Conflicto con el gestor | Desactivarlo según la documentación del gestor |
| `update_process_title = off` | Diagnóstico desde el SO más difícil | Mantenerlo activado salvo motivo |
| Windows en producción | Arranque de procesos más costoso | Tenerlo en cuenta con muchas conexiones |

---

## 9. Resumen conceptual

- El ***postmaster*** crea la memoria compartida, lanza los auxiliares y hace **`fork()`** por cada conexión; no toca las estructuras compartidas para poder **supervisar** y reiniciar el sistema.
- Si un proceso servidor o auxiliar termina de forma **anormal**, el *postmaster* asume memoria compartida inconsistente: **termina todos los procesos**, reinicializa la memoria y ejecuta la **recuperación** (`restart_after_crash`).
- Un proceso servidor autentica, se registra en **ProcArray** (PGPROC), carga cachés y entra en el bucle de **`PostgresMain`**; el **protocolo** simple y el extendido (sentencias preparadas, *pipelining*, `COPY`, cancelación por conexión aparte) condicionan el rendimiento y los *pools*.
- Los **procesos auxiliares** (*checkpointer*, *bgwriter*, *walwriter*, autovacuum, archivador, *logger*, *startup*, *walsender*/*walreceiver*, resumidor de WAL, trabajadores de E/S, sincronización de *slots*) tienen funciones internas precisas.
- Los **trabajadores en segundo plano** y **paralelos** comparten `max_worker_processes`; si faltan, las consultas lanzan menos trabajadores de los planificados.
- Las **señales** (`SIGHUP`, `SIGINT`, `SIGTERM`, `SIGQUIT`, `SIGUSR1`) tienen significados internos precisos; `SIGKILL` provoca una caída; el **título del proceso** ayuda a diagnosticar desde el SO.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Server Applications: postgres](https://www.postgresql.org/docs/17/app-postgres.html)
- [PostgreSQL 17 — Frontend/Backend Protocol](https://www.postgresql.org/docs/17/protocol.html)
- [PostgreSQL 17 — Background Worker Processes](https://www.postgresql.org/docs/17/bgworker.html)
- [PostgreSQL 17 — Parallel Query](https://www.postgresql.org/docs/17/parallel-query.html)
- [PostgreSQL 17 — Error Handling (`restart_after_crash`)](https://www.postgresql.org/docs/17/runtime-config-error-handling.html)
- [PostgreSQL 17 — Shutting Down the Server (señales)](https://www.postgresql.org/docs/17/server-shutdown.html)
- [PostgreSQL — código fuente: `src/backend/postmaster/postmaster.c`, `src/backend/tcop/postgres.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;f=src/backend)

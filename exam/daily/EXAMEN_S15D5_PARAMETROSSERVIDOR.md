# Examen diario — Semana 15, Día 5: Parámetros de servidor

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 15, Día 5: *Parámetros de servidor*), `FUNDAMENTALS/S15D5_PARAMETROS_SERVIDOR.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de configuración y verificación):**
  - WAL y durabilidad (`wal_level`, `fsync`, `synchronous_commit`, `full_page_writes`, `wal_compression`, `wal_log_hints`).
  - *Checkpoints* (`checkpoint_timeout`, `max_wal_size`, `min_wal_size`, `checkpoint_completion_target`) y sus compromisos.
  - Archivado y retención (`archive_mode`, `archive_command`/`archive_library`, `archive_timeout`, `wal_keep_size`, `max_slot_wal_keep_size`).
  - Parámetros básicos de replicación (como configuración base).
  - Procesos y paralelismo; *background writer* y E/S (`effective_io_concurrency`, `io_method`).
  - Costes del optimizador (`random_page_cost`, JIT, `enable_*`).
  - Autovacuum (trabajadores, umbrales, límite de coste) y estadísticas y monitoreo (`track_*`, `compute_query_id`, `shared_preload_libraries`).
  - Valores por defecto de las sesiones.
  - Parámetros que requieren reinicio; relaciones entre parámetros; ritmo de los checkpoints; reparto del trabajo de autovacuum.
  - Puntos de partida para OLTP en SSD; parámetros que no deben tocarse; verificación del efecto.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Seguridad y autenticación → Semana 16.
  - VACUUM y autovacuum en detalle → Semana 17; internals de vacuum y *freeze* → Semanas 28 y 30.
  - Monitoreo con vistas de estadísticas → Semana 22.
  - Internals de WAL, checkpoints y archivado → Semana 29.
  - Planificador en detalle → Semana 36; benchmarking → Semana 38.
  - Copias y PITR → Semanas 40 y 41; replicación física y lógica → Semanas 44 y 45.

---

## Sección teórica

1. Explica los niveles de `wal_level` y cuándo usar cada uno. ¿Por qué `fsync` y `full_page_writes` deben permanecer activados?

2. ¿Qué es `synchronous_commit` y por qué puede relajarse por transacción o rol? ¿Qué aporta `wal_compression`?

3. ¿Qué dispara un *checkpoint*? Explica los compromisos entre *checkpoints* frecuentes y espaciados. ¿Cuál es el objetivo habitual?

4. Explica `checkpoint_completion_target`. ¿Por qué aumenta el volumen de WAL justo después de cada *checkpoint*?

5. Explica `archive_mode`, `archive_command` y `max_slot_wal_keep_size`. ¿Qué riesgo tiene un `archive_command` escrito a mano con `cp`?

6. ¿Por qué `random_page_cost = 4` es inadecuado en SSD? ¿Por qué suele desactivarse JIT en OLTP?

7. Explica cómo se reparte `autovacuum_vacuum_cost_limit` entre los trabajadores. ¿Por qué aumentar el número de trabajadores sin subir el límite no acelera el total?

8. Enumera los grupos de parámetros que requieren reinicio y por qué conviene decidirlos al poner el servidor en producción.

9. Explica tres relaciones entre parámetros del material y su consecuencia si no se respetan.

---

## Sección práctica

**Ejercicio 1. Configuración de partida.** Un servidor OLTP en NVMe, con 32 núcleos, tendrá una réplica física y una suscripción de replicación lógica, y copias con pgBackRest.

a) Propón `wal_level`, `wal_compression` y los parámetros de *checkpoint*.
b) Propón la configuración de archivado y de retención de WAL por ranuras.
c) Propón los parámetros de paralelismo y comprueba la relación con `max_worker_processes`.
d) Propón `effective_io_concurrency`, `random_page_cost` y `jit`.
e) Propón la configuración de autovacuum.
f) Propón los parámetros de monitoreo y de sesión (`idle_in_transaction_session_timeout`, `temp_file_limit`).

**Ejercicio 2. Checkpoints.** `pg_stat_checkpointer` muestra `num_timed = 20` y `num_requested = 480` en un día, y el log contiene avisos de `checkpoint_warning`.

a) Interpreta estas cifras.
b) ¿Qué efecto tiene en las escrituras y en el WAL?
c) ¿Qué parámetro ajustarías y cómo lo dimensionarías?
d) ¿Qué precio se paga al espaciar los checkpoints?
e) ¿Cómo verificarías el efecto del cambio?

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la corrección:

a) El volumen `pg_wal` se llena; `pg_stat_archiver` muestra fallos continuos.
b) Una ranura de una réplica dada de baja retiene 400 GB de WAL.
c) Las tablas grandes se hinchan; autovacuum tiene 6 trabajadores y `autovacuum_vacuum_cost_limit = 200`.
d) Las consultas OLTP cortas muestran tiempos de compilación JIT en `EXPLAIN ANALYZE`.
e) El optimizador elige recorridos completos en lugar de índices en un servidor NVMe.
f) Los planes paralelos muestran `Workers Launched: 0`.
g) `pg_stat_activity` muestra las sentencias truncadas.

**Ejercicio 4. Parámetros peligrosos.** Explica por qué no deben usarse en producción y en qué caso excepcional se mencionan:

a) `fsync = off`.
b) `full_page_writes = off`.
c) `autovacuum = off`.
d) `track_counts = off`.
e) `zero_damaged_pages` e `ignore_checksum_failure`.
f) `enable_seqscan = off` a nivel global.

**Ejercicio 5. Planificación de reinicios y verificación.** Analiza:

a) Hay que activar `pg_stat_statements`, cambiar `wal_level` a `logical` y aumentar `max_connections`. ¿Qué tienen en común y cómo lo planificarías?
b) ¿Qué parámetros de los anteriores puedes cambiar con una recarga: `max_wal_size`, `archive_command`, `autovacuum_vacuum_cost_limit`, `shared_buffers`?
c) Indica el indicador para verificar el efecto de cambios en checkpoints, WAL, archivado, autovacuum y JIT.
d) ¿Qué efecto tiene `hot_standby_feedback` en el primario?
e) ¿Por qué hay que comprobar `pg_test_timing` antes de activar `track_io_timing`?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | minimal (solo recuperación), replica (archivado y réplicas, por defecto), logical (decodificación). Sin fsync: corrupción irrecuperable; sin full_page_writes: páginas rotas. |
| T2 | A qué espera el COMMIT (off … remote_apply): se relaja donde se acepta perder las últimas confirmaciones. wal_compression reduce el WAL de las imágenes completas a cambio de CPU. |
| T3 | Tiempo (checkpoint_timeout), volumen (max_wal_size), manual, parada o copia base. Frecuentes: más escrituras y WAL, recuperación corta y menos pg_wal; espaciados: lo contrario. Objetivo: que se produzcan por tiempo. |
| T4 | Reparte las escrituras en el 90 % del intervalo. Tras el checkpoint, la primera modificación de cada página escribe su imagen completa. |
| T5 | Archivar los segmentos; comando que debe devolver 0 solo si la copia es duradera; limita lo que retienen las ranuras (las invalida en lugar de llenar el disco). cp no garantiza durabilidad ni evita sobrescribir. |
| T6 | Sobrevalora los índices y elige más recorridos completos: 1,1–1,5. La compilación cuesta más que lo que ahorra en consultas cortas. |
| T7 | El límite es compartido: con más trabajadores, cada uno trabaja más despacio; hay que subir el límite. |
| T8 | Memoria, conexiones, WAL y replicación, procesos, shared_preload_libraries, track_activity_query_size, logging_collector. Cambiarlos después exige una parada. |
| T9 | P. ej.: max_worker_processes ≥ paralelos + lógica + extensiones (si no, no se lanzan); archive_mode con fallos llena pg_wal; ranuras sin max_slot_wal_keep_size llenan el disco; cost_limit repartido; hot_standby_feedback retiene la limpieza; random_page_cost + effective_cache_size. |
| P1 | a) logical (por la suscripción), lz4/zstd, 15 min, 8–32 GB, min 2–4 GB, 0,9. b) archive_mode on con el comando o módulo de pgBackRest; max_slot_wal_keep_size según el espacio. c) max_worker_processes ≈ 32 ≥ max_parallel_workers + lógica; per_gather 2–4. d) 200, 1,1, off. e) 5–6 trabajadores, cost_limit 2000, scale_factor 0,05. f) track_io_timing on, compute_query_id on, pg_stat_statements/auto_explain, query_size 4096; 5–15 min; temp_file_limit según el disco. |
| P2 | a) Casi todos por volumen. b) Más escrituras y más WAL (imágenes completas). c) max_wal_size: WAL generado en el intervalo deseado. d) Recuperación más larga y más espacio en pg_wal. e) num_timed vs num_requested, log_checkpoints, pg_stat_wal. |
| P3 | a) Archivado fallido: corregir el comando o destino. b) Ranura abandonada: eliminarla y fijar max_slot_wal_keep_size. c) Límite de coste bajo repartido: subirlo a 1000–2000. d) JIT: off o umbrales mayores. e) random_page_cost = 4: 1,1. f) max_worker_processes / max_parallel_workers insuficientes. g) track_activity_query_size (reinicio). |
| P4 | a) Corrupción. b) Páginas rotas (salvo FS con escrituras atómicas garantizadas). c) Bloat y wraparound. d) Autovacuum deja de funcionar. e) Recuperación de emergencia: ocultan o destruyen datos. f) Afecta a todas las consultas: solo diagnóstico por sesión. |
| P5 | a) Todos requieren reinicio: agruparlos en una ventana planificada y validarlos antes. b) max_wal_size, archive_command y cost_limit con recarga; shared_buffers requiere reinicio. c) pg_stat_checkpointer, pg_stat_wal, pg_stat_archiver, pg_stat_user_tables/log_autovacuum/progress, sección JIT de EXPLAIN. d) Las consultas largas de la réplica retienen la limpieza del primario. e) El coste de medir depende de la fuente de reloj. |

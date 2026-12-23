# Examen diario — Semana 22, Día 2: Views estadísticas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 22, Día 2: *Views estadísticas*), `FUNDAMENTALS/S22D2_VISTAS_ESTADISTICAS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de monitoreo e interpretación):**
  - Arquitectura de las estadísticas acumuladas (memoria compartida desde 15, persistencia, pérdida tras caída, réplicas).
  - Coherencia de las lecturas (`stats_fetch_consistency`); parámetros `track_*`.
  - `pg_stat_database`; vistas por tabla e índice (`pg_stat_user_tables`, `pg_stat_user_indexes`, `pg_statio_*`, `pg_stat_user_functions`).
  - Vistas de E/S, WAL y auxiliares (`pg_stat_io`, `pg_stat_wal`, `pg_stat_checkpointer`, `pg_stat_bgwriter`, `pg_stat_archiver`, `pg_stat_slru`).
  - Vistas de progreso; `pg_stat_statements`.
  - Reinicio de contadores y sus riesgos; de contadores a métricas.
  - Ciclo de actualización; contadores que se reinician implícitamente.
  - Usos administrativos típicos; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Sesiones (`pg_stat_activity`) → Semana 22, Día 3; conexiones → Día 4; jobs → Día 5.
  - Vistas dinámicas, AWR y ASH de Oracle → Semana 23.
  - Mantenimiento basado en métricas → Semana 24.
  - Replicación (`pg_stat_replication`) → Semanas 44 y 45.
  - Prometheus, exportadores y Grafana → Semana 60.

---

## Sección teórica

1. Describe la arquitectura de las estadísticas acumuladas desde PostgreSQL 15. ¿Cuándo se guardan, cuándo se pierden y qué consecuencia tiene para autovacuum?

2. Explica `stats_fetch_consistency`. ¿Por qué hay que leer en transacciones distintas para medir diferencias?

3. Explica `track_counts`, `track_io_timing`, `track_functions` y `track_activity_query_size`. ¿Por qué `track_counts` nunca debe desactivarse?

4. ¿Qué información aporta `pg_stat_database`? Destaca `temp_files`, `deadlocks`, `conflicts` y `checksum_failures`.

5. ¿Qué aportan `pg_stat_user_tables` y `pg_stat_user_indexes`? ¿Qué indica `n_tup_hot_upd`?

6. Explica `pg_stat_io`: dimensiones y para qué sirve. ¿Qué muestran `pg_stat_wal`, `pg_stat_checkpointer` y `pg_stat_archiver`?

7. Explica `pg_stat_statements`: instalación, identificación, métricas, parámetros y desalojo.

8. ¿Qué riesgo tiene `pg_stat_reset()` para autovacuum? ¿Qué funciones permiten reinicios más acotados?

9. Describe el ciclo de actualización de los contadores. ¿Por qué una transacción larga puede no reflejar su actividad hasta el final?

---

## Sección práctica

**Ejercicio 1. Métricas.** Indica el cálculo y la interpretación:

a) Transacciones por segundo y proporción de *rollback*.
b) Aciertos de caché y su matiz.
c) WAL generado por segundo.
d) *Checkpoints* solicitados frente a programados; ¿qué significa una proporción alta?
e) Proporción de actualizaciones HOT de una tabla.
f) Proporción de filas muertas.

**Ejercicio 2. Preguntas administrativas.** Indica la vista y el criterio:

a) ¿Qué tablas grandes se recorren secuencialmente con frecuencia?
b) ¿Qué índices no se usan? ¿Qué precauciones tomarías antes de eliminarlos?
c) ¿Hay `work_mem` insuficiente y en qué consultas?
d) ¿Falla el archivado de WAL?
e) ¿Qué procesos escriben los bloques: clientes, *checkpointer* o *bgwriter*?
f) ¿Qué consultas consumen más tiempo en la última hora?

**Ejercicio 3. Diagnóstico.** Indica la causa y la acción:

a) Tras un reinicio con `-m immediate`, autovacuum deja de procesar tablas durante horas.
b) Un DBA ejecutó `pg_stat_reset()` para "limpiar" las estadísticas.
c) `pg_stat_statements_info.dealloc` crece continuamente.
d) Las métricas de E/S muestran tiempos a cero.
e) En una réplica, `pg_stat_user_tables` no refleja las escrituras del primario.
f) Un índice aparece con `idx_scan = 0`, pero se usa en el proceso de cierre de mes.

**Ejercicio 4. Progreso y pg_stat_statements.** Analiza:

a) ¿Cómo seguirías el progreso de un `CREATE INDEX CONCURRENTLY`, de un `VACUUM` y de un `COPY`?
b) Describe la instalación de `pg_stat_statements`.
c) ¿Cómo relacionarías una consulta de `pg_stat_statements` con una sesión activa y con los registros?
d) ¿Cómo compararías dos instantáneas para obtener las consultas más costosas de un intervalo?
e) ¿Qué parámetros ajustarías si se desalojan consultas con frecuencia?

**Ejercicio 5. Comparación.** Compara PostgreSQL y Oracle en:

a) Contadores globales y por segmento.
b) Estadísticas por consulta.
c) Historial.
d) Muestreo de sesiones activas.
e) Eventos de espera acumulados.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Memoria compartida con volcado periódico de cada proceso; se guardan en pg_stat/ en una parada limpia y se cargan al arrancar; se pierden tras caída o recuperación. Autovacuum pierde n_dead_tup y n_mod_since_analyze. |
| T2 | none: valores actuales; cache (defecto): por objeto en la transacción; snapshot: todo al primer acceso. Dentro de la transacción no avanzan (o pg_stat_clear_snapshot). |
| T3 | Contadores de tablas e índices (autovacuum); tiempos de E/S; estadísticas de funciones; longitud del texto. Sin track_counts autovacuum no funciona. |
| T4 | Conexiones, commits/rollbacks, bloques, filas, conflictos en réplicas, temporales (work_mem), deadlocks, fallos de checksum, tiempos de E/S, sesiones. |
| T5 | Recorridos seq/idx, inserciones, actualizaciones, borrados, vivas/muertas, últimos vacuum/analyze; uso de índices (idx_scan, last_idx_scan). Actualizaciones HOT (sin tocar índices). |
| T6 | E/S por tipo de proceso, objeto y contexto. WAL: registros, FPI, bytes, buffers_full; checkpointer: timed/requested y tiempos; archiver: archivados y fallos. |
| T7 | shared_preload_libraries + CREATE EXTENSION; queryid; calls, tiempos, filas, bloques, temp, WAL; max, track, track_utility, save; desaloja las menos ejecutadas (dealloc). |
| T8 | Pone a cero n_dead_tup y n_mod_since_analyze: autovacuum tarda en volver a actuar. pg_stat_reset_shared, reset_single_table_counters, pg_stat_statements_reset. |
| T9 | Acumulación local → volcado a memoria compartida al terminar la transacción o periódicamente → lectura → persistencia en parada limpia. La actividad se vuelca al final. |
| P1 | a) Δ(commit+rollback)/Δt; Δrollback/Δtotal. b) Δhit/Δ(hit+read): read incluye la caché del SO. c) Δwal_bytes/Δt. d) requested/(timed+requested): max_wal_size pequeño. e) n_tup_hot_upd/n_tup_upd. f) n_dead_tup/(live+dead). |
| P2 | a) pg_stat_user_tables seq_scan y seq_tup_read altos. b) idx_scan = 0 desde hace tiempo; comprobar stats_reset, réplicas, procesos periódicos y restricciones. c) temp_files/temp_bytes y temp_blks en pg_stat_statements. d) pg_stat_archiver failed_count/last_failed_time. e) pg_stat_io. f) pg_stat_statements comparando instantáneas. |
| P3 | a) Estadísticas perdidas: ANALYZE/VACUUM manual de las tablas clave. b) Retrasa autovacuum: evitarlo, usar reinicios acotados. c) pg_stat_statements.max pequeño: subirlo. d) track_io_timing off: activarlo tras pg_test_timing. e) Contadores propios de la réplica. f) Comprobar procesos periódicos antes de eliminar. |
| P4 | a) pg_stat_progress_create_index, _vacuum, _copy. b) shared_preload_libraries (reinicio) y CREATE EXTENSION. c) query_id en pg_stat_activity y compute_query_id en logs. d) Restar los totales de dos instantáneas y ordenar por total_exec_time. e) pg_stat_statements.max (y track). |
| P5 | a) pg_stat_database/io/wal y user_tables frente a V$SYSSTAT/SYSTEM_EVENT/IOSTAT y V$SEGMENT_STATISTICS. b) pg_stat_statements (extensión) frente a V$SQL/V$SQLSTATS nativas. c) No nativo frente a AWR/Statspack. d) No nativo (pg_wait_sampling) frente a ASH. e) No (solo instantáneos) frente a V$SYSTEM_EVENT/SESSION_EVENT. |

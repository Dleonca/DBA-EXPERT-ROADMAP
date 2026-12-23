# Examen diario — Semana 22, Día 5: Jobs

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 22, Día 5: *Jobs*), `FUNDAMENTALS/S22D5_JOBS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de diseño y operación):**
  - Opciones de programación (`cron`, temporizadores de `systemd`, `pg_cron`, pgAgent, pg_timetable, orquestadores, trabajadores propios).
  - `pg_cron` (instalación, programación, metadatos, ejecución, concurrencia, zona horaria, réplicas, seguridad) y su arquitectura.
  - Requisitos de un trabajo robusto (idempotencia, exclusión mutua, tiempo máximo, lotes, registro, alertas, credenciales, zona horaria, `application_name`, ventanas).
  - Trabajos y alta disponibilidad (`pg_is_in_recovery()`).
  - Temporizadores de `systemd` (`OnCalendar`, `Persistent`, `RandomizedDelaySec`, `OnFailure`).
  - Exclusión mutua con bloqueos de asesoramiento; purga por lotes en un procedimiento.
  - Monitoreo de trabajos; comparación con Oracle Scheduler.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Oracle Scheduler (`DBMS_SCHEDULER`) → Semanas 23 y 25.
  - Mantenimiento programado (vacuum, reindex) → Semana 24.
  - Copias programadas → Semanas 40 y 41; alta disponibilidad con Patroni → Semana 46.
  - Bash avanzado, cron y *timers* en automatización → Semana 53; Python → Semana 54; orquestadores y Kubernetes `CronJob` → Semanas 58 y 59.

---

## Sección teórica

1. Compara `cron`, los temporizadores de `systemd`, `pg_cron` y los orquestadores externos. ¿Qué criterio de elección propone el material?

2. Describe la instalación y la programación de trabajos con `pg_cron`, incluida la ejecución en otra base.

3. ¿Cómo ejecuta `pg_cron` los trabajos (libpq frente a trabajadores en segundo plano)? ¿Qué ocurre si un trabajo sigue en curso cuando le toca de nuevo?

4. ¿Qué particularidades tiene `pg_cron` con la zona horaria, las réplicas y la seguridad?

5. Explica por qué un trabajo debe ser idempotente y tener exclusión mutua. ¿Qué mecanismos de exclusión hay en cada opción?

6. ¿Por qué las purgas masivas deben hacerse por lotes? ¿Por qué un procedimiento con `COMMIT` debe invocarse fuera de un bloque de transacción?

7. ¿Qué ocurre con los trabajos de `cron`/`systemd` y de `pg_cron` tras una conmutación? ¿Cómo se protege un *script* de ejecutarse en una réplica?

8. Explica `OnCalendar`, `Persistent=true`, `RandomizedDelaySec` y `OnFailure` de los temporizadores de `systemd`.

9. ¿Por qué hay que alertar también sobre la ausencia de ejecuciones exitosas y no solo sobre los fallos?

---

## Sección práctica

**Ejercicio 1. Diseño de un trabajo de purga.** Hay que borrar cada noche las sesiones web caducadas hace más de 7 días (unos 5 millones de filas diarias).

a) ¿Con qué herramienta lo programarías y por qué?
b) Describe el procedimiento por lotes y por qué incluye `COMMIT` y una pausa.
c) ¿Cómo garantizarías la exclusión mutua?
d) ¿Qué tiempos máximos fijarías en la sesión del trabajo?
e) ¿Cómo lo identificarías en `pg_stat_activity` y en los registros?
f) ¿Qué ventana horaria y zona horaria elegirías?

**Ejercicio 2. Diseño de un trabajo del SO.** Hay que comprimir y copiar cada noche los registros del servidor a otro almacenamiento.

a) ¿Usarías `pg_cron`, `cron` o `systemd`? Justifica.
b) Describe las unidades `.service` y `.timer` necesarias.
c) ¿Cómo recuperarías una ejecución perdida si el servidor estaba apagado?
d) ¿Cómo notificarías un fallo?
e) ¿Cómo evitarías que se ejecute en el servidor que ya no es primario tras una conmutación?

**Ejercicio 3. Diagnóstico.** Indica la causa y la acción:

a) Un trabajo de `pg_cron` programado a las 02:00 se ejecuta a las 21:00 hora local.
b) Un trabajo se ejecuta dos veces en la noche del cambio de hora.
c) `cron.job_run_details` ocupa varios GB.
d) Tras una conmutación, el trabajo de `cron` del antiguo primario falla cada noche.
e) Un trabajo de refresco se lanzó dos veces simultáneamente y produjo bloqueos.
f) Un trabajo falla desde hace tres meses sin que nadie lo haya notado.

**Ejercicio 4. Monitoreo.** Diseña el monitoreo de los trabajos.

a) ¿Cómo detectarías ejecuciones fallidas en `pg_cron` y en `systemd`?
b) ¿Cómo detectarías la ausencia de ejecuciones exitosas?
c) ¿Cómo detectarías una duración creciente?
d) ¿Cómo verías los trabajos en curso?
e) ¿Cómo evaluarías el efecto de un trabajo en la carga?

**Ejercicio 5. Comparación.** Compara PostgreSQL y Oracle en:

a) Planificador nativo y opción integrada más usada.
b) Tipos de trabajo.
c) Ventanas, recursos, cadenas y eventos.
d) Mantenimiento automático.
e) Historial.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | cron: universal, fuera de la base; systemd: journal, Persistent, sin solapamientos; pg_cron: en la base con SQL e historial, se replica; orquestadores: dependencias y visibilidad. pg_cron para SQL de la base; systemd/cron u orquestadores para el SO. |
| T2 | shared_preload_libraries, cron.database_name, CREATE EXTENSION; cron.schedule(nombre, calendario, SQL); schedule_in_database para otra base. |
| T3 | Conexión libpq como el propietario (o trabajadores con use_background_workers); no se relanza mientras sigue en curso. |
| T4 | Históricamente UTC (cron.timezone en versiones recientes); solo ejecuta en el primario; cada trabajo con los privilegios de su propietario. |
| T5 | Puede ejecutarse dos veces (reintento, manual, recuperación); ejecuciones simultáneas corrompen o bloquean. pg_try_advisory_lock, flock, systemd no solapa. |
| T6 | Una transacción enorme genera bloqueos largos, WAL y filas muertas. El COMMIT del procedimiento solo es válido fuera de un bloque explícito (pg_cron lo ejecuta en su propia transacción). |
| T7 | cron/systemd siguen en el servidor antiguo; pg_cron lo ejecuta el nuevo primario. Comprobar pg_is_in_recovery() y salir si es true. |
| T8 | Calendario; ejecutar al arrancar las perdidas; dispersión aleatoria; unidad de notificación ante fallos. |
| T9 | Un trabajo que no se ejecuta no falla: el fallo silencioso solo se detecta por ausencia. |
| P1 | a) pg_cron (SQL de la base, se replica). b) DELETE por lotes con COMMIT (libera bloqueos y permite a vacuum avanzar) y pg_sleep para ceder recursos. c) pg_try_advisory_lock (y pg_cron no solapa). d) statement_timeout y lock_timeout. e) SET application_name='job:purga_sesiones'. f) Fuera de punta y copias, en UTC. |
| P2 | a) systemd (tarea del SO, journal, Persistent). b) .service (usuario, comando, RuntimeMaxSec) y .timer (OnCalendar, Persistent, RandomizedDelaySec). c) Persistent=true. d) OnFailure. e) Comprobar pg_is_in_recovery() o desplegarlo en todos los nodos con comprobación. |
| P3 | a) pg_cron en UTC: ajustar o usar cron.timezone. b) Cambio de horario: programar en UTC o evitar la franja. c) Crece indefinidamente: trabajo de purga propio. d) Ya no es primario: comprobación de rol. e) Falta exclusión mutua: advisory lock. f) Sin alertas: monitorizar fallos y ausencia de éxitos. |
| P4 | a) job_run_details.status='failed'; código de salida/journal. b) Última ejecución correcta frente a la periodicidad. c) end_time-start_time en el tiempo. d) status='running' y pg_stat_activity por application_name. e) Correlación con pg_stat_statements, E/S y bloqueos en su ventana. |
| P5 | a) No (pg_cron) frente a Scheduler (DBMS_SCHEDULER). b) SQL (SO con externos) frente a PL/SQL, SO, cadenas, remotos. c) No (pg_timetable/orquestadores) frente a ventanas, RM, chains y eventos. d) Autovacuum frente a tareas automáticas en ventanas. e) cron.job_run_details frente a DBA_SCHEDULER_JOB_RUN_DETAILS/LOG. |

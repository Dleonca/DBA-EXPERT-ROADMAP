# Examen diario — Semana 14, Día 4: pg_ctl y systemd

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 14, Día 4: *pg_ctl y systemd*), `FUNDAMENTALS/S14D4_PG_CTL_SYSTEMD.md`.
- **Motores involucrados:** PostgreSQL sobre Linux con `systemd`.
- **Temas incluidos (nivel de operación):**
  - El *postmaster* y las señales (`SIGHUP`, `SIGTERM`, `SIGINT`, `SIGQUIT`; por qué no `SIGKILL`).
  - Modos de parada (smart, fast, immediate) y su efecto en el siguiente arranque.
  - Recarga frente a reinicio: contextos de los parámetros y `pending_restart`.
  - `pg_ctl` (operaciones, espera `-w`/`-t`).
  - `systemd`: principio de control único; unidad PGDG (`Type=notify`, `OOMScoreAdjust`, `KillSignal=SIGINT`, `KillMode=mixed`, tiempos); unidades de Debian; *drop-ins*.
  - Registros (`journald`, `logging_collector`, syslog).
  - Secuencias de arranque (`postmaster.pid`, recuperación), de parada rápida (punto de control de cierre) y de recarga (`pg_file_settings`, `pg_hba_file_rules`).
  - Caída de un proceso de servidor y `restart_after_crash`.
  - Qué operación usar; comprobaciones antes de reiniciar; reinicio automático y alta disponibilidad; parada del SO; `pg_ctl` frente a `systemctl`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estructura de `PGDATA` y archivos de señal en detalle → Semana 14, Día 5.
  - Parámetros de `postgresql.conf` y configuración de logs → Semana 15.
  - `pg_hba.conf` y autenticación → Semana 16.
  - Checkpoints, WAL y recuperación internos → Semana 29.
  - Réplicas y promoción → Semana 44; Patroni → Semana 46.
  - Automatización con `systemd timers` → Semana 53; contenedores y operadores → Semanas 57 a 59.

---

## Sección teórica

1. Explica qué efecto tienen `SIGHUP`, `SIGTERM`, `SIGINT` y `SIGQUIT` sobre el *postmaster*. ¿Por qué no debe enviarse `SIGKILL`?

2. Compara los modos de parada smart, fast e immediate: comportamiento con las sesiones, punto de control y siguiente arranque. ¿Por qué smart casi nunca termina en sistemas con pools?

3. Explica los contextos de los parámetros (`internal`, `postmaster`, `sighup`, `backend`, `superuser`, `user`) con un ejemplo de cada uno. ¿Qué ocurre si se recarga tras cambiar un parámetro `postmaster`?

4. Explica el principio "si un servicio lo gestiona `systemd`, se arranca y se detiene con `systemctl`". ¿Qué problemas causa arrancar con `pg_ctl` un clúster gestionado por `systemd`?

5. Explica las directivas `Type=notify`, `OOMScoreAdjust` con `PG_OOM_ADJUST_*`, `KillSignal=SIGINT`, `KillMode=mixed` y `TimeoutSec=0` de la unidad PGDG.

6. ¿Por qué las personalizaciones de la unidad se hacen con *drop-ins*? Enumera cuatro personalizaciones habituales.

7. Describe la secuencia de arranque, incluida la función de `postmaster.pid` y la decisión de realizar o no la recuperación tras caída.

8. Describe la secuencia de parada rápida. ¿Qué domina su duración y cómo se acorta?

9. ¿Qué hace el *postmaster* cuando un proceso hijo termina de forma anormal y por qué? ¿Qué relación tiene con el OOM killer?

---

## Sección práctica

**Ejercicio 1. Recarga o reinicio.** Indica la operación necesaria y el comando adecuado para cada cambio en un clúster gestionado por `systemd`:

a) Añadir una regla en `pg_hba.conf`.
b) Aumentar `shared_buffers`.
c) Cambiar `log_min_duration_statement`.
d) Añadir `pg_stat_statements` a `shared_preload_libraries`.
e) Cambiar `work_mem` para una sesión.
f) Cambiar `wal_segment_size`.

Para los cambios que requieren reinicio, ¿cómo comprobarías antes qué parámetros están pendientes?

**Ejercicio 2. Diagnóstico de arranque y parada.** Indica la causa probable y la acción:

a) El servidor no arranca y el log indica `lock file "postmaster.pid" already exists`.
b) Tras un `systemctl restart`, el servidor no arranca por un error en `postgresql.conf`.
c) `systemctl start` permanece en estado "activating" durante 20 minutos.
d) `systemctl stop` tarda 15 minutos.
e) El servidor arranca con el sistema antes de que esté montado `/pgdata` y falla.
f) Un DBA arrancó el clúster con `pg_ctl start` y al apagar el sistema el servidor no se detuvo limpiamente.

**Ejercicio 3. Parada planificada.** Hay que reiniciar el primario de producción para aplicar una versión menor.

a) Enumera las comprobaciones previas del material.
b) ¿Qué modo de parada usarías y por qué?
c) ¿Qué harías para acortar la parada?
d) Si la parada rápida no progresa por un proceso bloqueado, ¿qué harías y qué consecuencia tiene?
e) ¿Por qué la parada limpia facilita las conmutaciones planificadas con réplicas?
f) ¿Cómo comprobarías que el servidor vuelve a aceptar conexiones?

**Ejercicio 4. Alta disponibilidad y caídas.** Analiza:

a) Un clúster gestionado por Patroni tiene la unidad `postgresql-17.service` habilitada. ¿Qué riesgo hay?
b) Tras una conmutación, alguien arranca el antiguo primario con `systemctl start`. ¿Qué puede ocurrir?
c) El OOM killer termina una sesión y todas las aplicaciones pierden la conexión. Explica por qué y qué configuraciones lo mitigan.
d) ¿Qué ocurre al apagar el SO si se agota `TimeoutStopSec`?
e) ¿Cuándo es adecuado `Restart=on-failure`?

**Ejercicio 5. Herramientas.** Analiza:

a) Compara `pg_ctl` y `systemctl` en integración, vigilancia, registros y uso recomendado.
b) ¿Para qué casos sigue siendo útil `pg_ctl` aunque haya `systemd`?
c) En Debian, ¿qué unidades existen y qué controla `start.conf`?
d) ¿Dónde consultarías los registros con `logging_collector` activado y desactivado?
e) ¿Cómo validarías `postgresql.conf` y `pg_hba.conf` antes de recargar? ¿Qué ocurre si la recarga encuentra un error de sintaxis?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | HUP: recargar la configuración y propagarla; TERM: smart; INT: fast; QUIT: immediate. Con KILL muere sin avisar a los hijos ni liberar la memoria compartida, y quedan huérfanos. |
| T2 | Smart espera a las sesiones; fast las termina con rollback y hace un checkpoint de cierre; immediate sin checkpoint, con recuperación al arrancar. Los pools no cierran sus conexiones. |
| T3 | internal (block_size), postmaster (shared_buffers), sighup (pg_hba, log_*), backend (log_connections), superuser (log_min_duration_statement), user (work_mem). No se aplica: `pending_restart=true` y aviso en el log. |
| T4 | El proceso queda fuera del control de systemd: no lo detiene al apagar, el estado es incoherente y puede haber dobles arranques. |
| T5 | notify: avisa cuando está listo (recuperación = activating). OOM: protege al postmaster y los hijos vuelven a 0. SIGINT = parada rápida. mixed: la señal va al principal y, al agotar el tiempo, KILL al grupo. Sin límite de arranque. |
| T6 | Las unidades del paquete se sobrescriben al actualizar. PGDATA, RequiresMountsFor, LimitNOFILE, Timeout*, Restart, MemoryMax/CPUQuota. |
| T7 | Lee la configuración → comprueba postmaster.pid (otro servidor vivo = no arranca) → crea pid → memoria compartida → sockets → startup lee pg_control (shut down = nada; in production = recuperación; signal = réplica) → procesos de fondo → ready/notify. |
| T8 | SIGINT → termina las sesiones (rollback) → espera → checkpoint de cierre → walsenders envían el WAL → borra pid y sockets. La domina el checkpoint de cierre: hacer un CHECKPOINT manual antes. |
| T9 | QUIT a todos, recuperación tras caída y reinicio (`restart_after_crash`), porque la memoria compartida puede estar inconsistente. Un OOM sobre una sesión corta todas: proteger el postmaster y usar overcommit. |
| P1 | a) reload. b) restart. c) reload. d) restart. e) SET. f) No se puede (internal; initdb o pg_resetwal). `pg_settings.pending_restart`, `pg_file_settings`. |
| P2 | a) PID vivo (otro servidor) o pid obsoleto: verificar el proceso; no borrarlo a la ligera. b) Validar con `pg_file_settings` / `postgres -C` y corregir. c) Recuperación tras caída larga (notify). d) Checkpoint de cierre grande o sesiones lentas: CHECKPOINT previo. e) `RequiresMountsFor`. f) pg_ctl fuera de systemd: usar systemctl. |
| P3 | a) Validar la configuración, pending_restart, sesiones y transacciones largas, réplicas y copias, CHECKPOINT, espacio, comunicación. b) Fast. c) CHECKPOINT manual. d) Immediate: recuperación al arrancar sin perder confirmados. e) Las réplicas reciben el checkpoint de cierre. f) `pg_isready`, `systemctl status`. |
| P4 | a) systemd podría arrancarlo fuera del control de Patroni: deshabilitarla. b) Dos primarios (split brain). c) restart_after_crash: proteger el postmaster con OOMScoreAdjust y usar overcommit=2. d) KILL y recuperación en el siguiente arranque. e) Servidor independiente, como decisión consciente; no con un gestor de HA. |
| P5 | a) pg_ctl: siempre disponible, basado en pid, log con -l; systemctl: arranque del sistema, cgroup, journald, recomendado para servicios. b) Pruebas, clústeres temporales, promote, logrotate, dentro de herramientas. c) `postgresql.service` (paraguas) y `postgresql@17-main` (plantilla); start.conf auto/manual/disabled. d) Activado: log_directory (journald solo el arranque); desactivado: `journalctl -u`. e) `pg_file_settings`, `pg_hba_file_rules`; mantiene la configuración anterior y registra el error. |

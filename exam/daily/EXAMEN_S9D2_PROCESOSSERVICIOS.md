# Examen diario — Semana 9, Día 2: Procesos y servicios

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 9, Día 2: *Procesos y servicios*), `FUNDAMENTALS/S9D2_PROCESOS_SERVICIOS.md`.
- **Motores involucrados:** Linux, con la gestión de procesos y servicios de PostgreSQL y Oracle Database.
- **Temas incluidos (nivel operativo para el DBA):**
  - Identificación de procesos y `/proc/<PID>/`; `fork` y `exec` (con *copy-on-write*) y su uso en cada motor; árbol de procesos.
  - Estados (`R`, `S`, `D`, `T`, `Z`); señales y sus usos.
  - Modos de parada de PostgreSQL por señal; `pg_cancel_backend`/`pg_terminate_backend`; riesgos de `kill -9`.
  - Terminación de sesiones en Oracle y procesos críticos.
  - Identificación de procesos de cada motor (títulos, `ora_*_SID`, `V$PROCESS.SPID`); herramientas (`ps`, `top`, `pidstat`, `lsof`, `ss`); *load average*; `nice`/`ionice`.
  - `systemd`: unidades, ubicaciones, *drop-ins*, directivas (`Type`, `KillMode`, `KillSignal`, `Timeout*`, `Restart`, `Limit*`, `OOMScoreAdjust`), `systemctl` y `journalctl`.
  - Arranque de PostgreSQL como servicio (`Type=notify`, cgroup; modelo Debian); parada ordenada al apagar.
  - Arranque y parada de Oracle (`dbstart`/`dbshut`, unidad propia, Oracle Restart).
  - Reinicio automático; tareas largas (`tmux`, `nohup`, `systemd-run`); programación (`cron`, temporizadores).
  - Coste de un proceso por conexión y pools; procesos huérfanos; cgroups; servicios relacionados; errores típicos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Usuarios y permisos → Semana 9, Día 3; sistemas de archivos → Semana 9, Día 4; memoria y CPU en detalle → Semana 9, Día 5.
  - Puertos, sockets y firewall → Semana 10.
  - Locks y deadlocks → Semana 11.
  - `pg_ctl` y `systemd` en la instalación de PostgreSQL → Semana 14, Día 4; logs → Semana 15, Día 4.
  - Startup y shutdown de Oracle en la práctica → Semana 19, Día 4.
  - Sesiones y jobs como monitoreo → Semana 22; Scheduler → Semanas 23 y 25.
  - Patroni, HAProxy y PgBouncer → Semanas 46 y 50; Grid Infrastructure y RAC → Semana 49.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica cómo se crean los procesos con `fork` y `exec`, y qué es el *copy-on-write*. ¿Cómo aprovechan `fork` PostgreSQL y Oracle?

2. Describe los estados `R`, `S`, `D`, `T` y `Z`. ¿Por qué un proceso en `D` no puede matarse y qué indica que haya muchos? ¿Consume recursos un zombi?

3. Explica cómo interpreta el postmaster de PostgreSQL `SIGTERM`, `SIGINT`, `SIGQUIT` y `SIGHUP`. ¿Qué diferencia hay entre `pg_cancel_backend` y `pg_terminate_backend`?

4. ¿Por qué no debe enviarse `kill -9` a un proceso de PostgreSQL? ¿Cuándo es habitual usarlo en Oracle y cuándo es catastrófico?

5. ¿Qué información muestra el título de un backend de PostgreSQL? ¿Cómo se relaciona en Oracle una sesión con su proceso del sistema operativo?

6. ¿Qué mide el *load average* en Linux y por qué una carga alta no siempre significa falta de CPU? ¿Para qué sirven `nice` e `ionice` y por qué no se recomienda cambiar la prioridad de procesos de la base?

7. Explica las ubicaciones de los archivos de unidad de `systemd`. ¿Por qué no deben editarse las unidades de `/usr/lib/systemd/system/` y cómo se modifican correctamente?

8. Explica las directivas `Type=notify`, `KillMode=mixed`, `KillSignal=SIGINT`, `TimeoutSec=0` y `OOMScoreAdjust` en la unidad de PostgreSQL. ¿Qué riesgo tiene un `TimeoutStopSec` corto?

9. Explica por qué un proceso por conexión tiene coste y qué soluciones existen en cada motor.

---

## Sección práctica

**Ejercicio 1. Interpretar `ps` y estados.** Explica qué indica cada situación:

a) `postgres: app_ventas erp 10.0.4.22(50118) idle in transaction` desde hace horas.
b) `postgres: reportes erp 10.0.4.50(33010) UPDATE waiting`.
c) Decenas de backends en estado `D` y un *load average* de 60 en un servidor de 16 núcleos con la CPU al 20 %.
d) Varios procesos `Z` cuyo padre es un script de la aplicación.
e) Un proceso `oracleORCL (LOCAL=NO)` consume mucha CPU. ¿Cómo encontrarías la sesión correspondiente?

**Ejercicio 2. Detener y terminar.** Indica la acción adecuada en cada caso y su efecto:

a) Detener PostgreSQL para un mantenimiento planificado sin esperar a que los usuarios se desconecten.
b) Detener PostgreSQL esperando a que todas las sesiones terminen por sí solas.
c) Aplicar un cambio en `pg_hba.conf` sin reiniciar.
d) Cancelar una consulta larga de un analista sin desconectarlo.
e) Una sesión de Oracle no responde a `ALTER SYSTEM KILL SESSION`.
f) Un operador propone `kill -9` al proceso `ora_lgwr_ORCL` para "liberar" un bloqueo.

**Ejercicio 3. Gestión con `systemd`.** Analiza:

a) Necesitas aumentar `LimitNOFILE` del servicio `postgresql-17`. Describe los pasos correctos.
b) Tras modificar la unidad, el cambio no se aplica. ¿Qué paso se olvidó?
c) Un DBA arranca PostgreSQL con `pg_ctl` en un servidor donde lo gestiona `systemd`. ¿Qué problemas puede causar?
d) Tras un reinicio inesperado del servidor, ¿cómo consultarías el registro del arranque anterior y los errores del kernel?
e) Describe qué ocurre con la base al apagar el servidor si está gestionada por `systemd` y si se arrancó a mano.
f) ¿Por qué la base debe declararse con `After=network-online.target remote-fs.target`?

**Ejercicio 4. Oracle y alta disponibilidad.** Analiza:

a) Describe los tres enfoques para arrancar y detener Oracle con el servidor.
b) ¿Qué papel tiene `/etc/oratab` con `dbstart`/`dbshut`?
c) En un entorno con ASM, ¿cómo se arranca la base y por qué no debe hacerse "por fuera"?
d) ¿Es conveniente `Restart=on-failure` en la unidad de una base de datos? ¿Y en un entorno gestionado por Patroni?
e) Tras una caída anómala de Oracle, ¿qué verificarías antes de volver a arrancar?

**Ejercicio 5. Tareas largas y programadas.** Analiza:

a) Un DBA lanza una restauración de seis horas por SSH y la conexión se corta a mitad. ¿Qué ocurre y por qué? ¿Qué herramientas lo habrían evitado?
b) Un script de `cron` que exporta datos de Oracle funciona en la sesión interactiva pero falla en `cron`. ¿Cuál es la causa típica y cómo se corrige?
c) Compara `cron` con los temporizadores de `systemd` (registro, tareas perdidas, dependencias).
d) ¿Cuándo es preferible un planificador interno de la base (Oracle Scheduler, `pg_cron`)?
e) Una tarea de compresión de copias de seguridad afecta al rendimiento de la base. ¿Cómo reducirías su impacto?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `fork` copia el proceso con páginas compartidas que se copian al escribir; `exec` reemplaza el programa. PG hace `fork` sin `exec` por conexión y hereda la memoria compartida; Oracle crea el proceso servidor desde el listener (o compartidos fijos). |
| T2 | R: CPU o cola. S: espera interrumpible. D: E/S del kernel, no responde a señales (almacenamiento lento o bloqueado). T: detenido. Z: terminado sin recoger, solo ocupa una entrada de la tabla de procesos. |
| T3 | TERM = smart (espera), INT = fast (revierte y termina), QUIT = immediate (sin checkpoint, con recuperación), HUP = recarga. Cancel termina la consulta; terminate, la sesión. |
| T4 | Un backend que muere sin limpiar la memoria compartida hace que el postmaster termine todas las conexiones y recupere. En Oracle, `kill -9` al proceso servidor de una sesión es habitual (PMON limpia); a un proceso de segundo plano, tira la instancia. |
| T5 | Usuario, base, IP:puerto y estado o sentencia. Join `V$SESSION`–`V$PROCESS` por `paddr`, con `SPID`. |
| T6 | Media de procesos en R y D; incluye la espera de E/S. `nice`/`ionice` sirven para tareas ajenas; cambiar las prioridades de la base produce efectos imprevisibles. |
| T7 | Las de paquete se sobrescriben al actualizar; las de `/etc/systemd/system` prevalecen. Usar *drop-ins* con `systemctl edit` y `daemon-reload`. |
| T8 | notify: listo cuando acepta conexiones. mixed: señal al principal y SIGKILL al resto solo si hace falta. SIGINT: parada fast. Sin timeout porque la recuperación es larga. OOM: proteger al postmaster. Un timeout corto mata la base durante el checkpoint de parada. |
| T9 | Memoria privada, coste de `fork`, inicialización y autenticación, cambios de contexto, PIDs, descriptores y tablas de páginas. Pools en la aplicación, PgBouncer o Pgpool-II, DRCP o servidor compartido. |
| P1 | a) Transacción abierta inactiva (riesgo de bloqueos y vacuum). b) Espera un bloqueo. c) Espera de E/S: problema de almacenamiento, no de CPU. d) El padre no hace `wait()`: problema del padre. e) `SPID` en `V$PROCESS` con join a `V$SESSION`. |
| P2 | a) Fast (`SIGINT`, `pg_ctl -m fast`, `systemctl stop`). b) Smart. c) Reload (`SIGHUP`). d) `pg_cancel_backend`. e) `kill -9` al SPID del proceso servidor (PMON limpia). f) Error grave: tira la instancia. |
| P3 | a) `systemctl edit` + `LimitNOFILE` + `daemon-reload` + reinicio. b) `daemon-reload`. c) No se detiene limpiamente, no aplica los límites de la unidad y `systemd` la considera detenida. d) `journalctl -b -1`, `journalctl -k -p err`. e) Gestionada: parada ordenada con KillSignal y timeout. A mano: SIGTERM y SIGKILL, con recuperación posterior. f) Detener la base antes que la red y el almacenamiento remoto. |
| P4 | a) `dbstart`/`dbshut` envueltos en una unidad, unidad propia con sqlplus y lsnrctl, Oracle Restart (`ohasd`). b) Marca con `Y` las instancias que se gestionan. c) `srvctl`; Grid Infrastructure gestiona dependencias y estado. d) Discutible: oculta caídas y provoca bucles; con Patroni, la unidad deshabilitada y el orquestador decide. e) Procesos huérfanos, segmentos y semáforos (`ipcs`). |
| P5 | a) SIGHUP termina los procesos de la sesión; `tmux`/`screen`, `nohup`, `setsid`, `systemd-run`. b) Entorno mínimo sin `ORACLE_HOME`, `ORACLE_SID` ni `PATH`: definirlos en el script. c) Timers: journal, `Persistent=true`, dependencias. d) Cuando la tarea es interna, debe replicarse y respaldarse con la base. e) `nice -n 19 ionice -c3`. |

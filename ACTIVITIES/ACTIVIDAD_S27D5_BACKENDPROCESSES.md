# Actividad práctica — Semana 27, Día 5: Backend processes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S27D5_BACKEND_PROCESSES.md`).

## 1. Identificar procesos

En la salida de `ps -ef --forest -u postgres` aparecen el *postmaster*, el *checkpointer*, el *background writer*, el *walwriter*, el lanzador de autovacuum, un trabajador paralelo y varios procesos servidor de clientes. Para cada uno, explica su función y cómo lo identificarías desde `pg_stat_activity` (`backend_type`, `leader_pid`). Indica qué información aporta el título del proceso y qué perderías con `update_process_title = off`.

## 2. Caídas

Explica la secuencia que sigue PostgreSQL cuando un proceso servidor muere por una señal `SIGKILL`: qué hace el *postmaster*, qué les pasa a las demás sesiones y qué recuperación se ejecuta. Compara este comportamiento con el de Oracle ante la muerte de un proceso de usuario. Por último, justifica por qué `pg_terminate_backend` es seguro y `kill -9` no, y qué ocurre si se envía `kill -9` al propio *postmaster*.

## 3. Trabajadores paralelos y en segundo plano

Las consultas de informes muestran en `EXPLAIN ANALYZE` que se planificaron 4 trabajadores, pero solo se lanzaron 0 o 1. Además se instaló `pg_cron` y una extensión de replicación lógica. Diagnostica la causa y diseña el dimensionamiento coherente de `max_worker_processes`, `max_parallel_workers` y `max_parallel_workers_per_gather` para un servidor de 16 núcleos con mucha concurrencia. Indica qué cambio requiere reinicio.

## 4. Decisiones de operación

Justifica la decisión correcta en cada caso:

a) El clúster se gestiona con Patroni: ¿qué valor de `restart_after_crash`?
b) Un proceso consume mucha CPU en el SO: ¿cómo lo relacionas con la sesión y la consulta?
c) Las sesiones esperan en `ClientRead` durante largos periodos: ¿qué indica según el protocolo cliente-servidor?
d) Se quiere saber si el servidor se reinició tras una caída esta madrugada: ¿qué función consultarías?

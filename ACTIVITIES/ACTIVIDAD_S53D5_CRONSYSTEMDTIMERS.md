# Actividad práctica — Semana 53, Día 5: Cron y systemd timers

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S53D5_CRON_Y_SYSTEMD_TIMERS.md`).

## 1. ¿cron o timer?

Compara cron y los timers de systemd en registro, control de solapamientos, ejecución de tareas perdidas, acciones ante fallos y endurecimiento. Elige el mecanismo para cada tarea y justifica:

a) Backup nocturno de PostgreSQL con alerta si falla.
b) Limpieza semanal de archivos temporales en un servidor antiguo sin systemd.
c) Backup RMAN que debe ejecutarse aunque el servidor estuviera apagado a la hora prevista.
d) Una tarea SQL de purga dentro de la base.

## 2. Fallos típicos

Explica por qué falla cada programación y cómo la corregirías:

a) Un script que funciona en la terminal falla en cron con "sqlplus: command not found".
b) La línea de crontab `0 2 * * * /opt/scripts/backup.sh > /logs/backup_$(date +%F).log` no genera el log esperado.
c) `0 3 1 * 1` se ejecuta muchos más días de lo esperado.
d) La tarea de las 02:30 no se ejecutó un domingo de marzo y se ejecutó dos veces en octubre.
e) Dos ejecuciones de un backup largo se solapan.

## 3. Tarea programada profesional

Diseña un backup de PostgreSQL con un timer de systemd: unidades `.service` y `.timer`, entorno explícito, límite de duración y recursos, `OnFailure` para alertar, decisión sobre `Persistent=true` (y su riesgo tras un failover), y comprobación del rol del nodo al inicio del script. Explica cómo verías las próximas ejecuciones.

## 4. HA, código y seguridad

a) Explica cómo debe comportarse una tarea programada en un clúster con failover para ejecutarse solo en el nodo correcto.
b) Explica cómo gestionarías la programación como código y cómo escalonarías tareas entre servidores.
c) Enumera medidas de seguridad de las tareas programadas (usuario, permisos, credenciales).
d) Explica por qué no dependerías del planificador interno de la base para vigilar la propia base.

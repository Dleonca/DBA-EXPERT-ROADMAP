# Actividad práctica — Semana 14, Día 4: pg_ctl y systemd

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S14D4_PG_CTL_SYSTEMD.md`).

1. **Qué operación usar.** Para cada cambio o situación, decide si basta una recarga o hace falta un reinicio, qué modo de parada usarías y con qué herramienta (`systemctl` o `pg_ctl`), justificando:
   - a) Cambiaste una regla de `pg_hba.conf`.
   - b) Aumentaste `shared_buffers`.
   - c) Cambiaste `log_min_duration_statement`.
   - d) Hay que aplicar una actualización menor de los binarios.
   - e) El servidor no responde a una parada rápida.

   Explica cómo comprobarías, después de una recarga, qué parámetros quedaron pendientes de reinicio.

2. **Comprobaciones antes de reiniciar.** Redacta el procedimiento de un reinicio planificado en producción: validación previa de la configuración, revisión de sesiones y transacciones largas, punto de control previo para acortar la parada, notificación, reinicio y verificación posterior. Explica por qué un punto de control manual antes de parar reduce el tiempo de arranque y qué pasaría si la configuración tuviera un error de sintaxis y se reiniciara sin validar.

3. **Secuencias internas.** Describe qué ocurre en el *postmaster* y sus procesos durante: (a) un arranque normal; (b) un arranque después de una caída, con recuperación; (c) una parada rápida; (d) la caída de un solo proceso de servidor por un fallo. Para el caso d), explica por qué el *postmaster* reinicia todos los procesos y cómo se vería en los registros.

4. **`systemd` y alta disponibilidad.** Diseña con un *drop-in* la personalización de la unidad de PostgreSQL (límites, tiempos de parada, dependencia de montaje del volumen de datos) y explica por qué no se edita la unidad del paquete. Después analiza: (a) qué riesgo tiene configurar el reinicio automático de `systemd` en un nodo gestionado por Patroni y quién debe controlar el servicio en ese caso; (b) cómo comprobarías la disponibilidad de la base desde un script con `pg_isready`; (c) qué ocurre con la base si el sistema operativo se apaga sin dar tiempo a una parada ordenada.

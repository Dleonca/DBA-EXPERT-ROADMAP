# Actividad práctica — Semana 9, Día 2: Procesos y servicios

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S9D2_PROCESOS_SERVICIOS.md`).

1. **Elegir la señal o el modo de parada.** Para cada situación, decide qué modo de parada de PostgreSQL (o qué señal) usarías, qué efecto tiene sobre las sesiones conectadas y qué riesgo asumes. Indica el equivalente en Oracle cuando exista:
   - a) Cambiaste `work_mem` en el archivo de configuración y quieres aplicarlo sin cortar a nadie.
   - b) Ventana de mantenimiento programada a las 22:00; quieres esperar a que terminen las transacciones en curso, pero no indefinidamente.
   - c) El servidor está bloqueado y una parada ordenada no responde tras varios minutos.
   - d) Una sola sesión ejecuta una consulta descontrolada y quieres cancelar la consulta sin cerrar la sesión.

   Explica por qué nunca deberías usar `kill -9` sobre un proceso servidor de PostgreSQL para resolver d).

2. **Del proceso a la sesión.** El monitoreo del sistema operativo muestra un proceso con un PID concreto consumiendo el 100 % de una CPU. Describe, para cada motor, cómo identificarías a qué sesión, usuario y sentencia corresponde ese proceso (y el camino inverso: de una sesión sospechosa a su proceso), qué vistas del motor y qué herramientas del sistema usarías. Explica qué información aporta el árbol de procesos y los nombres de los procesos de cada motor.

3. **Diseñar el servicio con `systemd`.** Escribe (o describe sección por sección) cómo adaptarías la unidad de PostgreSQL mediante un fragmento de configuración, sin editar el archivo del paquete, para: aumentar el límite de archivos abiertos, definir la política de reinicio automático y dar tiempo suficiente a una parada ordenada al apagar el servidor. Explica por qué usar un fragmento es mejor que modificar la unidad original y cómo consultarías los registros del servicio en `journald`. Indica qué diferencias tiene el arranque de Oracle como servicio (`dbstart`/`dbshut`).

4. **Tareas largas y programadas.** Analiza cada caso y propone la forma correcta de ejecutarlo según el material:
   - a) Una restauración de 6 horas lanzada desde una sesión SSH que puede cortarse.
   - b) Un script de copia de seguridad de Oracle que funciona a mano pero falla desde `cron` porque no encuentra `sqlplus`.
   - c) Una tarea nocturna de mantenimiento que debe registrar su salida y no ejecutarse dos veces si la anterior sigue en curso: compara un temporizador de `systemd` con `cron`.
   - d) Un proceso de exportación que compite por disco con la base en horario laboral: indica cómo bajarías su prioridad de CPU y de E/S.

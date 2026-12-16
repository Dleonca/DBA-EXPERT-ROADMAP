# Actividad práctica — Semana 19, Día 4: Startup y shutdown

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S19D4_STARTUP_SHUTDOWN.md`).

1. **Fase adecuada para cada tarea.** Indica en qué estado debe estar la instancia o la base (`NOMOUNT`, `MOUNT`, `OPEN`, `OPEN RESTRICT`, solo lectura) para cada tarea y qué comprueba Oracle al pasar a esa fase:
   - a) Crear una base de datos nueva.
   - b) Restaurar los archivos de control.
   - c) Activar el modo `ARCHIVELOG`.
   - d) Renombrar un archivo de datos del tablespace `SYSTEM`.
   - e) Recuperar la base completa desde una copia.
   - f) Hacer una carga de datos con solo los administradores conectados.

   Escribe la secuencia de comandos para arrancar por fases hasta abrir la base.

2. **Elegir el modo de parada.** Para cada situación, decide el modo de parada (`NORMAL`, `TRANSACTIONAL`, `IMMEDIATE`, `ABORT`) y justifica qué ocurre con las sesiones, las transacciones y la recuperación en el siguiente arranque:
   - a) Ventana de mantenimiento planificada con usuarios conectados.
   - b) Hay que esperar a que terminen las transacciones activas pero no admitir nuevas.
   - c) El servidor se apagará por un corte eléctrico en 2 minutos.
   - d) Una parada `IMMEDIATE` lleva 40 minutos sin terminar.

   Explica qué hace por dentro una parada `IMMEDIATE` y por qué puede tardar (reversión de transacciones grandes).

3. **CDB, restricción e inmovilización.** Explica cómo arrancar y parar una CDB y sus PDB, y cómo conseguirías que las PDB se abran solas después de reiniciar la CDB. Compara el modo restringido, la inmovilización (*quiesce*) y la suspensión (*suspend*): qué permite cada uno y para qué tarea de mantenimiento lo usarías.

4. **Errores de arranque y recuperación.** Analiza y propone acción:
   - a) La instancia no pasa de `NOMOUNT` porque no encuentra los archivos de control.
   - b) La base no abre porque un archivo de datos necesita recuperación.
   - c) Tras una recuperación incompleta hay que abrir con `RESETLOGS`: explica qué es una encarnación y por qué las copias anteriores dejan de servir directamente.
   - d) La instancia está colgada y no responde a una parada ordenada: describe qué harías y qué hará Oracle en el siguiente arranque.
   - e) Explica cómo se integraría el arranque automático con `dbstart`/`dbshut` y `systemd`, o con Oracle Restart.

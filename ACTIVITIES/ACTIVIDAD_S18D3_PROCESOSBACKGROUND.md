# Actividad práctica — Semana 18, Día 3: Procesos background

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S18D3_PROCESOS_BACKGROUND.md`).

1. **¿Qué proceso interviene?** Para cada evento, indica qué proceso o procesos de fondo intervienen y qué hacen:
   - a) Una sesión ejecuta `COMMIT`.
   - b) La *buffer cache* necesita bloques libres y hay muchos bloques modificados.
   - c) Se produce un cambio de grupo de *redo* y la base está en `ARCHIVELOG`.
   - d) Un proceso de servidor muere a mitad de una transacción.
   - e) La instancia arranca después de una caída.
   - f) La instancia debe registrar sus servicios en el listener.

2. **Colaboración entre procesos.** Dibuja un diagrama que muestre cómo colaboran DBWn, LGWR, CKPT, ARCn, SMON y PMON alrededor de la *buffer cache*, el *log buffer*, los archivos de datos, los *redo logs* y el archivo de control. Explica la regla que obliga a que LGWR escriba antes que DBWn para los cambios de un bloque, y qué pasa con el tiempo de recuperación de la instancia si los puntos de control son poco frecuentes. Indica cómo fijarías un objetivo de tiempo de recuperación y cómo lo estimarías desde la base.

3. **De la sesión al proceso del sistema operativo.** Una sesión consume mucha CPU. Describe cómo encontrarías su proceso en el sistema operativo y viceversa, con las vistas de procesos y sesiones del material. Explica qué diferencia hay en el sistema operativo entre una instancia con procesos tradicionales y una con ejecución multihilo, y qué complica esta última en el diagnóstico.

4. **Esperas y fallos de procesos.** Analiza y propone acción:
   - a) Las sesiones esperan mucho en `log file sync`: explica qué proceso está implicado y qué causas típicas revisarías.
   - b) Aparecen esperas porque no se puede reutilizar un grupo de *redo* que aún no se ha archivado o cuyo punto de control no ha terminado: explica la causa.
   - c) Se alcanza el límite del parámetro `PROCESSES`: explica qué ocurre con las conexiones nuevas y cómo lo dimensionarías.
   - d) El registro de alertas muestra la caída de un proceso crítico: explica qué hace la instancia y qué harías.
   - e) Compara el modelo de procesos de Oracle con el de PostgreSQL.

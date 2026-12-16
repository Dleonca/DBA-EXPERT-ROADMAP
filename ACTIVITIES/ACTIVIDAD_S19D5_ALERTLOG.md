# Actividad práctica — Semana 19, Día 5: Alert log

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S19D5_ALERT_LOG.md`).

1. **Interpretar el registro de alertas.** Para cada tipo de mensaje que puede aparecer, explica qué significa, su gravedad y qué acción tomarías:
   - a) Mensajes de arranque con los parámetros no por defecto.
   - b) Un `ORA-00600` o `ORA-07445` con la creación de un incidente.
   - c) Mensajes de cambio de grupo de *redo* cada pocos segundos.
   - d) Un aviso de que no se puede reutilizar un grupo de *redo* porque falta el punto de control o el archivado.
   - e) Un `ORA-01555` registrado.
   - f) Un error de espacio al intentar ampliar un tablespace.
   - g) La recuperación de la instancia al abrir tras una caída.

2. **Diseñar el monitoreo automático.** Diseña un script de monitoreo que detecte errores nuevos en el registro de alertas desde la última ejecución, usando `adrci` o la consulta por SQL del registro. Define qué patrones vigilarías, cómo evitarías alertar dos veces del mismo error y a quién y con qué urgencia enviarías cada tipo de alerta. Explica las ventajas de leer el registro en formato XML a través del ADR frente a leer el archivo de texto.

3. **Incidentes y trazas.** Explica la relación entre el registro de alertas, los archivos de traza y los incidentes en el ADR. Describe cómo empaquetarías un incidente para Oracle Support y qué información incluirías. Explica también cómo escribirías una marca en el registro de alertas al iniciar y terminar una intervención de mantenimiento, y por qué es útil.

4. **Retención y comparación.** Analiza y propone acción:
   - a) El directorio del ADR ocupa 40 GB: describe cómo configurarías las políticas de retención y la rotación del archivo de texto.
   - b) Durante un incidente, explica cómo usarías el registro de alertas para reconstruir la línea de tiempo.
   - c) Indica qué otros registros relacionados revisarías (listener, trazas de procesos de fondo).
   - d) Compara el registro de alertas de Oracle con el registro de PostgreSQL estudiado en la semana 15.

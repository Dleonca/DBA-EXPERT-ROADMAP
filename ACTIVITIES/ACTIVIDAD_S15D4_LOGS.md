# Actividad práctica — Semana 15, Día 4: Logs

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S15D4_LOGS.md`).

1. **Configuración base de registros.** Diseña la configuración de registros de un servidor de producción: destino (`stderr` con recolector, `jsonlog`, `journald`), rotación y retención, prefijo de línea y eventos operativos que registrarías (conexiones, desconexiones, puntos de control, esperas de bloqueo, archivos temporales, autovacuum, sentencias lentas). Justifica cada elección y explica qué campos del prefijo necesitarías para correlacionar una línea con una sesión, un usuario, una base y una aplicación.

2. **Registrar sentencias sin hundir el servidor.** Un equipo propone `log_statement = 'all'` para investigar un problema. Explica el costo del registro (volumen, E/S, rendimiento) y propone una alternativa acotada: qué umbral de duración usarías, cómo registrarías solo una muestra, cómo limitarías el registro detallado a un rol o una sesión concreta y durante cuánto tiempo. Indica qué riesgo de privacidad aparece al registrar sentencias y parámetros.

3. **Interpretar líneas de registro.** Para cada mensaje típico, explica qué significa y qué acción tomarías:
   - a) Varias líneas de `log_checkpoints` seguidas, con pocos minutos de diferencia, cuya causa no es el tiempo sino el volumen de WAL.
   - b) Un registro de que una sesión esperó más de un segundo por un bloqueo.
   - c) Un registro de un archivo temporal de 3 GB.
   - d) Un fallo de autenticación repetido desde la misma IP cada pocos segundos.
   - e) Un `ALTER ROLE ... PASSWORD` con la contraseña en texto claro.

   Para la e), explica cómo evitarías que las contraseñas lleguen al registro.

4. **Análisis, centralización y auditoría.** Describe cómo generarías un informe diario con pgBadger y qué preguntas te ayudaría a responder. Explica las ventajas del formato `jsonlog` para centralizar registros en una plataforma de análisis. Por último, explica por qué el registro del servidor no es lo mismo que una auditoría, qué le falta para cumplir requisitos de auditoría y qué protección deben tener los archivos de registro.

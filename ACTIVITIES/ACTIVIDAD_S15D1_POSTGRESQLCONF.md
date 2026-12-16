# Actividad práctica — Semana 15, Día 1: postgresql.conf

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S15D1_POSTGRESQL_CONF.md`).

1. **¿Por qué este parámetro tiene este valor?** En un clúster heredado, `work_mem` vale 4 MB en `postgresql.conf`, pero una sesión del usuario de reportes muestra 256 MB. Enumera, en orden de precedencia, todas las fuentes de las que puede venir el valor de un parámetro (archivo, inclusiones, `postgresql.auto.conf`, base, rol, combinación rol-base, cadena de conexión, sesión, transacción, función) y describe el procedimiento que seguirías con `pg_settings` y los catálogos para encontrar el origen exacto del valor.

2. **Contextos de los parámetros.** Para cada parámetro, indica su contexto (qué hace falta para cambiarlo: reinicio, recarga, superusuario, cualquier usuario en su sesión) y en qué ámbito tendría sentido fijarlo (global, base, rol, sesión, función):
   - a) `shared_buffers`.
   - b) `log_min_duration_statement`.
   - c) `work_mem` para un proceso nocturno de informes.
   - d) `statement_timeout` para el usuario de la aplicación web.
   - e) `search_path` de una función `SECURITY DEFINER`.

3. **Organizar la configuración.** Diseña una configuración modular para una flota de 20 servidores: qué iría en `postgresql.conf`, qué en archivos incluidos por tema o por entorno, y qué papel tendría `ALTER SYSTEM`. Explica el riesgo de que una herramienta de automatización y `ALTER SYSTEM` modifiquen el mismo parámetro, y qué opción ofrece la versión 17 para desactivar `ALTER SYSTEM`. Indica cómo validarías los archivos antes de recargar y qué ocurre si un archivo tiene un error al recargar.

4. **Delegación y errores frecuentes.** Analiza y propone acción:
   - a) Un equipo de soporte necesita cambiar un parámetro concreto sin ser superusuario: explica cómo lo permitirías con los privilegios sobre parámetros de la versión 15.
   - b) Alguien escribe `shared_buffers = 8GB` en `postgresql.conf` y otro valor con `ALTER SYSTEM`: indica cuál gana y por qué.
   - c) Un parámetro con una unidad mal escrita impide arrancar el servidor tras un reinicio.
   - d) Una extensión necesita parámetros propios con un prefijo: explica cómo se definen.

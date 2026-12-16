# Actividad práctica — Semana 21, Día 4: Profiles

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S21D4_PROFILES.md`).

1. **Diseñar perfiles por tipo de cuenta.** Diseña tres perfiles: para personas, para cuentas de servicio de aplicaciones y para cuentas administrativas de emergencia. Para cada uno, define los parámetros de contraseña (intentos fallidos, tiempo de bloqueo, vida y gracia de la contraseña, reutilización, función de verificación) y justifica cada valor. Explica por qué el perfil de las cuentas de servicio no debería caducar ni bloquear la contraseña de la misma forma que el de las personas.

2. **El bloqueo como riesgo de disponibilidad.** Una aplicación se configura con una contraseña antigua tras un despliegue y, en segundos, bloquea la cuenta de servicio, dejando caída la aplicación para todos. Explica según el material por qué el bloqueo por intentos fallidos es un riesgo de disponibilidad para las cuentas de servicio, qué valores de perfil usarías para ellas y qué otros controles compensarían esa decisión (monitoreo, auditoría de fallos, red).

3. **Rotación gradual de contraseñas.** La contraseña de una cuenta de servicio usada por 20 servidores de aplicaciones debe rotarse sin interrupción. Describe cómo usarías la rotación gradual de contraseñas (con un periodo en el que la antigua y la nueva son válidas), en qué orden actualizarías los servidores y cómo comprobarías que ninguno sigue usando la antigua antes de que expire. Explica también el ciclo de una contraseña con perfil (activa, periodo de gracia, caducada, bloqueada).

4. **Recursos, CDB y comparación.** Analiza y propone acción:
   - a) Se quiere limitar con un perfil el tiempo de CPU por llamada de los usuarios de informes: explica qué parámetro de inicialización hace falta para que se apliquen los límites de recursos y por qué el material recomienda Resource Manager para ello.
   - b) Describe la consulta que mostraría las cuentas bloqueadas o cuya contraseña está a punto de caducar.
   - c) Explica cómo impondrías un perfil obligatorio en todas las PDB de una CDB.
   - d) Explica qué cambia el perfil `DEFAULT` y cómo heredan sus valores los demás perfiles.
   - e) Compara los perfiles de Oracle con lo que ofrece PostgreSQL para las políticas de contraseñas.

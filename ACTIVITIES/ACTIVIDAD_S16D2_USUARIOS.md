# Actividad práctica — Semana 16, Día 2: Usuarios

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S16D2_USUARIOS.md`).

1. **Tipos de cuentas y su configuración.** Para cada cuenta de una empresa de seguros, indica su tipo (personal, de aplicación, de servicio, de emergencia), una convención de nombre, cómo se autenticaría y qué configuración por usuario le aplicarías (límite de conexiones, `statement_timeout`, `idle_in_transaction_session_timeout`, `search_path`, caducidad):
   - a) La aplicación web de pólizas.
   - b) Una analista de riesgos que consulta datos.
   - c) El agente de monitoreo.
   - d) Una cuenta de acceso de emergencia del DBA.
   - e) Un proceso ETL nocturno.

2. **Contraseñas y credenciales.** Explica qué guarda PostgreSQL al fijar una contraseña con SCRAM y por qué no puede recuperarse la contraseña original. Para la aplicación web del punto 1, diseña cómo gestionaría su credencial sin escribirla en el código (archivo de servicios, `.pgpass` con permisos correctos, gestor de secretos) y cómo la rotarías sin cortar el servicio. Explica qué aporta y qué no aporta `passwordcheck`, y por qué PostgreSQL no tiene por sí mismo políticas de bloqueo por intentos fallidos como Oracle.

3. **Ciclo de vida y baja segura.** Describe el ciclo de vida completo de una cuenta personal: alta, cambios de privilegios, revisión periódica, suspensión y baja. Para la baja de una analista que sigue conectada y es propietaria de objetos en su esquema personal, enumera los pasos en orden (impedir el inicio de sesión, terminar sesiones, reasignar o eliminar objetos, revocar privilegios en cada base, eliminar el rol) y explica qué ocurriría si los hicieras en otro orden.

4. **Revisión periódica e identificación de sesiones.** Diseña una revisión trimestral de cuentas: qué inventario generarías (rol, atributos, pertenencias, fecha de caducidad), cómo identificarías cuentas sin uso reciente a partir de los registros y qué decidirías con cada hallazgo. Explica también cómo identificarías desde la base qué persona está detrás de una sesión de la aplicación (por ejemplo, con `application_name`), y por qué crear espacios de trabajo personales en el esquema `public` es un riesgo y cómo darías un espacio personal seguro.

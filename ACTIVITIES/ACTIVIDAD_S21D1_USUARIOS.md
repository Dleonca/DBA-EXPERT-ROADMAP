# Actividad práctica — Semana 21, Día 1: Usuarios

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S21D1_USUARIOS.md`).

1. **Modelo de cuentas de una aplicación.** Diseña el modelo de cuentas de la aplicación de nómina en Oracle: el esquema propietario de los objetos, la cuenta con la que se conecta la aplicación, las cuentas personales de los analistas y la cuenta del proceso ETL. Para cada una, decide el tipo de cuenta, el método de autenticación (contraseña, sistema operativo, externa, global) y sus atributos (tablespace por defecto, temporal, cuota, perfil). Explica qué ventaja aporta convertir el esquema propietario en una cuenta solo esquema (*schema-only*) y por qué la aplicación no debería conectarse como propietaria.

2. **Autenticación *proxy*.** Un servidor de aplicaciones se conecta con una cuenta técnica, pero la auditoría exige saber qué persona hizo cada operación. Explica cómo funciona la autenticación *proxy*, qué se concede y a quién, cómo vería el DBA la identidad real del usuario en la sesión y qué ventaja tiene frente a compartir una sola cuenta para todos.

3. **Estados de la cuenta y errores de conexión.** Para cada situación, indica el estado que mostraría `DBA_USERS.ACCOUNT_STATUS` (o el error que recibe el usuario), su causa y la acción correcta:
   - a) Un usuario superó los intentos fallidos permitidos.
   - b) La contraseña de una cuenta de servicio caducó un domingo y la aplicación dejó de funcionar.
   - c) Una cuenta personal que debe darse de baja temporalmente por vacaciones largas.
   - d) Un usuario recibe un error de credenciales no válidas aunque la contraseña es correcta, después de una actualización de versión (verificadores antiguos).

4. **Revisión de seguridad de las cuentas.** Diseña una revisión de cuentas para una base heredada: inventario de todas las cuentas con su estado, perfil y último inicio de sesión; detección de cuentas con contraseña por defecto y con verificadores antiguos; usuarios con privilegios administrativos (`SYSDBA`, `SYSBACKUP` y otros) en el archivo de contraseñas. Indica qué harías con cada hallazgo. Termina explicando cómo eliminarías un usuario que posee objetos y compara usuario y esquema en Oracle con rol y esquema en PostgreSQL.

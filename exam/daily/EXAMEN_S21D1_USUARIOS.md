# Examen diario — Semana 21, Día 1: Usuarios

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 21, Día 1: *Usuarios*), `FUNDAMENTALS/S21D1_USUARIOS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de administración y seguridad):**
  - Usuario y esquema (`CURRENT_SCHEMA`, `DROP USER ... CASCADE`).
  - Tipos de cuenta (mantenidas por Oracle, administrativas, propietarias, de aplicación, personales, técnicas); cuentas solo esquema.
  - Métodos de autenticación (contraseña, externa, global, CMU, Kerberos/TLS, nube, ninguna).
  - Verificadores de contraseña y `SQLNET.ALLOWED_LOGON_VERSION_SERVER`.
  - Privilegios administrativos (`SYSDBA`, `SYSOPER`, `SYSBACKUP`, `SYSDG`, `SYSKM`, `SYSRAC`) y su autenticación.
  - Estados de la cuenta; atributos de un usuario; autenticación *proxy*; vistas.
  - Proceso de autenticación por contraseña; errores típicos de conexión.
  - Buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Roles → Semana 21, Día 2; privilegios de sistema y de objeto → Día 3; perfiles → Día 4; auditoría → Día 5.
  - Monitoreo de sesiones → Semana 23.
  - Data Guard (`SYSDG` en práctica) → Semana 47; RMAN (`SYSBACKUP` en práctica) → Semana 42.
  - IAM en la nube → Semana 62; TDE, VPD y seguridad avanzada → Semanas 65 y 72.

---

## Sección teórica

1. Explica la relación entre usuario y esquema en Oracle. ¿Qué cambia `ALTER SESSION SET CURRENT_SCHEMA` y qué no cambia?

2. Describe los tipos de cuenta y las buenas prácticas de cada uno. ¿Por qué no deben usarse las cuentas propietarias de esquema para conectarse a diario?

3. ¿Qué son las cuentas solo esquema? ¿Cómo se trabaja en su esquema y qué riesgo eliminan?

4. Compara los métodos de autenticación: contraseña, externa, global, CMU y ninguna.

5. Compara los verificadores 10G, 11G y 12C. ¿Qué controla `SQLNET.ALLOWED_LOGON_VERSION_SERVER` y qué hay que hacer antes de subirlo a `12a`?

6. Describe los privilegios administrativos y el usuario que asume la sesión con cada uno. ¿Qué es la separación de funciones?

7. Explica los estados de una cuenta (`OPEN`, `LOCKED`, `LOCKED(TIMED)`, `EXPIRED`, `EXPIRED(GRACE)`, `IN ROLLOVER`).

8. Explica la autenticación *proxy* y sus ventajas de trazabilidad y restricción de roles.

9. Describe el proceso de autenticación por contraseña (O5LOGON). ¿Viaja la contraseña en claro?

---

## Sección práctica

**Ejercicio 1. Diseño de cuentas.** Diseña las cuentas de una aplicación ERP con: propietario del esquema, servidor de aplicaciones, tres DBA, una herramienta de monitoreo, un operador de copias y un administrador de Data Guard.

a) Indica el tipo y el método de autenticación de cada cuenta.
b) ¿Cómo trabajarían los DBA en el esquema del propietario sin conocer su contraseña?
c) ¿Qué privilegio administrativo usarían el operador de copias y el administrador de Data Guard?
d) ¿Qué atributos (tablespaces, cuotas, perfil) asignarías al propietario?
e) ¿Dónde guardarías las credenciales técnicas?
f) ¿Cómo integrarías las cuentas personales con Active Directory?

**Ejercicio 2. Errores de conexión.** Indica la causa y la acción:

a) `ORA-01017` con credenciales que el usuario jura correctas tras endurecer la configuración.
b) `ORA-28000`.
c) `ORA-28001`.
d) `ORA-01045`.
e) `ORA-28040` desde una aplicación antigua.
f) `ORA-01031` al conectarse `AS SYSDBA` por red.

**Ejercicio 3. Auditoría de cuentas.** Analiza:

a) ¿Cómo detectarías usuarios con contraseñas por defecto?
b) ¿Cómo detectarías cuentas sin uso y qué harías con ellas?
c) ¿Cómo verías qué verificadores tiene cada usuario?
d) ¿Cómo verías los usuarios con privilegios administrativos en el archivo de contraseñas?
e) ¿Cómo distinguirías las cuentas mantenidas por Oracle de las de aplicación?
f) En una sesión *proxy*, ¿cómo sabrías qué persona está detrás?

**Ejercicio 4. Endurecimiento.** Describe un plan para pasar a `ALLOWED_LOGON_VERSION_SERVER = 12a`.

a) ¿Qué comprobarías primero en los clientes?
b) ¿Qué harías con los usuarios que solo tienen verificadores antiguos?
c) ¿Qué errores podrían aparecer y cómo los resolverías?
d) ¿Qué otras medidas de buenas prácticas aplicarías a la vez?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Usuario y esquema; usuario y rol.
b) Cuentas sin acceso directo.
c) Suplantación.
d) Políticas de contraseña.
e) Autenticación por red y administración privilegiada.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Un esquema por usuario con el mismo nombre; los objetos pertenecen al esquema. CURRENT_SCHEMA cambia la resolución de nombres, no los privilegios. |
| T2 | Mantenidas por Oracle (bloqueadas), administrativas (SYS solo cuando hace falta), propietarias (sin uso diario, solo esquema), aplicación (mínimos), personales (trazabilidad), técnicas (mínimos y almacenes). El propietario tiene todos los privilegios sobre los objetos: riesgo y falta de trazabilidad. |
| T3 | NO AUTHENTICATION: sin login directo; se trabaja con proxy o privilegios; eliminan credenciales compartidas del propietario. |
| T4 | Verificador en la base; el SO (OPS$); directorio/Kerberos/certificados; CMU con AD (usuarios y roles); sin autenticación. |
| T5 | 10G DES sin mayúsculas (inseguro), 11G SHA-1 (débil), 12C PBKDF2 SHA-2 con salt. Versión mínima del protocolo; comprobar los clientes y regenerar las contraseñas con 12C. |
| T6 | SYSDBA (SYS), SYSOPER (PUBLIC), SYSBACKUP, SYSDG, SYSKM, SYSRAC. Usar el privilegio específico en lugar de SYSDBA. |
| T7 | Normal; bloqueada por el DBA; bloqueada por intentos fallidos durante PASSWORD_LOCK_TIME; caducada; en gracia; dos contraseñas válidas en transición. |
| T8 | Un usuario se conecta en nombre de otro con sus credenciales: sin contraseña del propietario, PROXY_USER en la sesión y la auditoría, WITH ROLE limita los roles. |
| T9 | Listener → negociación de versión → desafío desde el verificador → el cliente demuestra conocerla sin enviarla → estado y perfil → CREATE SESSION → logon triggers → auditoría. No viaja en claro. |
| P1 | a) Propietario solo esquema; aplicación con contraseña en wallet; DBA personales (proxy/privilegios); monitoreo técnica; copias con SYSBACKUP; DG con SYSDG. b) GRANT CONNECT THROUGH. c) SYSBACKUP y SYSDG. d) DEFAULT TABLESPACE de la aplicación, cuota en él, perfil de servicio. e) Wallets. f) CMU o Kerberos. |
| P2 | a) Falta el verificador 12C o mayúsculas/minúsculas: cambiar la contraseña. b) Bloqueada: desbloquear y revisar. c) Caducada: cambiarla. d) Sin CREATE SESSION. e) Cliente antiguo frente a 12a: actualizar el cliente o bajar temporalmente. f) Sin entrada en el archivo de contraseñas (o REMOTE_LOGIN_PASSWORDFILE). |
| P3 | a) DBA_USERS_WITH_DEFPWD. b) LAST_LOGIN: bloquearlas (INACTIVE_ACCOUNT_TIME). c) PASSWORD_VERSIONS. d) V$PWFILE_USERS. e) ORACLE_MAINTAINED. f) SYS_CONTEXT('USERENV','PROXY_USER'). |
| P4 | a) Versión de clientes y controladores. b) Cambiar sus contraseñas para generar 12C. c) ORA-28040 y ORA-01017: actualizar clientes o regenerar verificadores. d) Contraseñas por defecto, cuentas inactivas, separación de funciones, wallets, perfiles. |
| P5 | a) Inseparables frente a independientes; distintos frente a ambos roles. b) NO AUTHENTICATION frente a rol sin LOGIN. c) Proxy frente a SET ROLE/SESSION AUTHORIZATION. d) Perfiles frente a extensiones o externas. e) sqlnet/listener frente a pg_hba; SYSDBA y privilegios separados frente a superusuario y roles pg_*. |

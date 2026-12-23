# Examen diario — Semana 21, Día 4: Profiles

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 21, Día 4: *Profiles*), `FUNDAMENTALS/S21D4_PROFILES.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de diseño de políticas):**
  - Perfil `DEFAULT`, herencia (`DEFAULT`, `UNLIMITED`), cambio y eliminación de perfiles.
  - Parámetros de contraseña (`FAILED_LOGIN_ATTEMPTS`, `PASSWORD_LOCK_TIME`, `PASSWORD_LIFE_TIME`, `PASSWORD_GRACE_TIME`, `PASSWORD_REUSE_*`, `PASSWORD_VERIFY_FUNCTION`, `PASSWORD_ROLLOVER_TIME`, `INACTIVE_ACCOUNT_TIME`).
  - Funciones de verificación (`ORA12C_*`, propia).
  - Parámetros de recursos y `RESOURCE_LIMIT`; perfiles predefinidos (`ORA_STIG_PROFILE`); perfiles en CDB y `MANDATORY_USER_PROFILE`.
  - Vistas; perfiles frente a Resource Manager.
  - Ciclo de una contraseña; rotación gradual; bloqueo por intentos como riesgo de disponibilidad.
  - Diseño de perfiles por tipo de cuenta; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Auditoría → Semana 21, Día 5.
  - Resource Manager en profundidad → Semana 34.
  - Monitoreo de sesiones → Semana 23.
  - Seguridad avanzada y cumplimiento (CIS/STIG en detalle) → Semanas 65 y 72.

---

## Sección teórica

1. Explica el perfil `DEFAULT` y la herencia mediante el valor `DEFAULT`. ¿Cuándo se aplican los cambios de perfil? ¿Qué hace `DROP PROFILE ... CASCADE`?

2. Explica `FAILED_LOGIN_ATTEMPTS`, `PASSWORD_LOCK_TIME`, `PASSWORD_LIFE_TIME` y `PASSWORD_GRACE_TIME`.

3. Explica la combinación de `PASSWORD_REUSE_TIME` y `PASSWORD_REUSE_MAX`.

4. ¿Qué hace una función de verificación? ¿Cuándo y como quién se ejecuta? ¿Cuándo recibe la contraseña antigua?

5. Explica `PASSWORD_ROLLOVER_TIME` e `INACTIVE_ACCOUNT_TIME`.

6. Explica los parámetros de recursos más útiles (`SESSIONS_PER_USER`, `IDLE_TIME`) y el papel de `RESOURCE_LIMIT`. ¿Por qué los límites de CPU y lecturas son toscos?

7. ¿Qué es `MANDATORY_USER_PROFILE` y qué permite imponer en una CDB?

8. Compara los límites de recursos de los perfiles con Resource Manager.

9. ¿Por qué el bloqueo por intentos fallidos es un riesgo de disponibilidad para las cuentas de servicio y cómo se compensa?

---

## Sección práctica

**Ejercicio 1. Diseño de perfiles.** Diseña los perfiles de una organización con personas, administradores, cuentas de aplicación y cuentas técnicas.

a) Propón los valores de contraseña de `PRF_PERSONAS` y justifícalos.
b) ¿En qué se diferencia `PRF_ADMIN`?
c) Propón `PRF_SERVICIO`: caducidad, intentos, verificación, sesiones, rotación.
d) ¿Qué harías con el perfil `DEFAULT`?
e) ¿Qué función de verificación usarías y cuándo una propia?
f) ¿Cómo impondrías la complejidad mínima a todas las PDB?

**Ejercicio 2. Ciclo de una contraseña.** Con `PASSWORD_LIFE_TIME = 90`, `PASSWORD_GRACE_TIME = 7`, `FAILED_LOGIN_ATTEMPTS = 5`, `PASSWORD_LOCK_TIME = 1/24` e `INACTIVE_ACCOUNT_TIME = 60`:

a) ¿Qué estado tiene la cuenta el día 93 tras el cambio de contraseña y qué ve el usuario?
b) ¿Y el día 98?
c) ¿Qué ocurre tras 5 intentos fallidos y durante cuánto tiempo?
d) ¿Qué ocurre si el usuario no se conecta en 60 días?
e) ¿Qué estados de `DBA_USERS` corresponden a cada situación?

**Ejercicio 3. Rotación de una cuenta de servicio.** La cuenta `APP_USER` la usan 12 servidores de aplicaciones.

a) ¿Qué problema clásico tiene cambiar su contraseña?
b) Describe la rotación gradual con `PASSWORD_ROLLOVER_TIME`.
c) ¿Cómo terminarías el periodo de transición antes de tiempo?
d) ¿Qué riesgo tendría `FAILED_LOGIN_ATTEMPTS = 10` en esta cuenta y cómo lo mitigarías?

**Ejercicio 4. Diagnóstico.** Indica la causa y la acción:

a) Las aplicaciones reciben `ORA-02391`.
b) Los usuarios de una herramienta gráfica reciben `ORA-02396` al volver de la comida.
c) Una cuenta de servicio aparece `LOCKED(TIMED)` y la aplicación entera está caída.
d) `V$SESSION` muestra sesiones con `STATUS = 'SNIPED'`.
e) Los límites de CPU de un perfil no tienen efecto.
f) Se necesita repartir CPU entre los usuarios de informes y los de OLTP. ¿Perfil o Resource Manager?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Políticas de contraseña.
b) Bloqueo por intentos fallidos.
c) Sesiones por usuario.
d) Inactividad de la sesión.
e) Límites de CPU.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Perfil de los usuarios sin perfil explícito; DEFAULT toma el valor del perfil DEFAULT. Contraseña: en la siguiente autenticación o cambio; recursos: sesiones nuevas. CASCADE asigna DEFAULT a sus usuarios. |
| T2 | Intentos antes de bloquear; días de bloqueo (fracciones); validez; gracia con aviso ORA-28002. |
| T3 | Con ambos, deben cumplirse las dos condiciones; con uno UNLIMITED y el otro con valor, la reutilización queda impedida (según la regla del material). |
| T4 | Valida la complejidad de las contraseñas nuevas; se ejecuta como SYS en CREATE/ALTER USER IDENTIFIED BY; recibe la antigua solo cuando el usuario cambia la suya indicándola. |
| T5 | Ambas contraseñas válidas durante la transición; bloqueo tras N días sin conexión. |
| T6 | Sesiones simultáneas (ORA-02391) e inactividad (ORA-02396). RESOURCE_LIMIT activa los de recursos (TRUE desde 12.1.0.2). Solo producen error, sin degradación gradual. |
| T7 | Perfil común con función de verificación aplicada a todos los usuarios de la PDB además de su perfil: complejidad mínima obligatoria. |
| T8 | Perfil: por usuario y con error; RM: grupos, reparto proporcional de CPU, paralelismo, cancelación o cambio de grupo, active session pool, idle, entre PDB. |
| T9 | Una contraseña antigua en un servidor agota los intentos y bloquea a todos (o un atacante provoca DoS). FAILED_LOGIN_ATTEMPTS alto o ilimitado con contraseñas largas, restricciones de red y auditoría. |
| P1 | a) 5–10 intentos, bloqueo temporal, caducidad según política, reutilización restringida, verificación fuerte, INACTIVE_ACCOUNT_TIME. b) Complejidad más estricta. c) Sin caducidad automática, rollover, intentos altos/ilimitados, verificación, SESSIONS_PER_USER. d) Endurecerlo. e) ORA12C_STRONG (o STIG); propia para la política de la organización. f) MANDATORY_USER_PROFILE. |
| P2 | a) EXPIRED(GRACE): aviso ORA-28002. b) EXPIRED: cambio obligatorio al conectar. c) LOCKED(TIMED) durante 1 hora. d) LOCKED. e) OPEN → EXPIRED(GRACE) → EXPIRED; LOCKED(TIMED); LOCKED. |
| P3 | a) Hay que cambiarla en todos los servidores a la vez. b) ALTER USER IDENTIFIED BY nueva; ambas válidas (IN ROLLOVER); actualizar los servidores uno a uno; al terminar solo vale la nueva. c) ALTER USER … EXPIRE PASSWORD ROLLOVER PERIOD. d) Bloqueo de toda la aplicación por un servidor mal configurado: intentos altos, restricciones de red y auditoría. |
| P4 | a) SESSIONS_PER_USER superado. b) IDLE_TIME. c) Bloqueo por intentos de un servidor con contraseña antigua: desbloquear, corregir y perfil de servicio. d) Terminadas por IDLE_TIME, pendientes del error. e) RESOURCE_LIMIT = FALSE. f) Resource Manager. |
| P5 | a) Perfiles nativos frente a VALID UNTIL, passwordcheck o externa. b) FAILED_LOGIN_ATTEMPTS frente a no nativo. c) SESSIONS_PER_USER frente a CONNECTION LIMIT. d) IDLE_TIME frente a idle_session_timeout / idle_in_transaction. e) Perfiles/RM frente a no nativo. |

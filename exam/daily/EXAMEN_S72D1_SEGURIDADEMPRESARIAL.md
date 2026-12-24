# Examen diario — Semana 72, Día 1: Seguridad empresarial

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 72, Día 1: *Seguridad empresarial*), `FUNDAMENTALS/S72D1_SEGURIDAD_EMPRESARIAL.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y gobierno):**
  - Principios y responsabilidades de seguridad.
  - Amenazas y capas de defensa.
  - Gobierno de identidades y accesos.
  - Líneas base y parches.
  - Detección, nube y cadena de suministro.
  - Separación de funciones en ambos motores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Auditorías → Semana 72, Día 2; cumplimiento → Día 3; protección de datos → Día 4; gestión de riesgos → Día 5.
  - Migraciones críticas → Semana 73.
  - Roles y permisos, backups inmutables (Semana 51), cifrado, auditoría del motor, hardening y secretos (Semana 65), incidentes (Semana 70) y gestión de cambios (Semana 71) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es el mínimo privilegio?

2. ¿Qué es la defensa en profundidad?

3. ¿Qué significa confianza cero?

4. ¿Por qué quien administra no debería controlar su propia auditoría?

5. ¿Qué hace cada una de las tres líneas de responsabilidad?

6. ¿Qué es el acceso justo a tiempo?

7. ¿Qué es una línea base de seguridad?

8. ¿Para qué sirve enviar la auditoría a un SIEM?

9. ¿Qué parte de la seguridad sigue siendo tuya en la nube?

---

## Sección práctica

**Ejercicio 1. Asociar amenazas y controles.** Para cada caso indica la amenaza y dos controles:

a) La aplicación se conecta como superusuario y tiene una inyección SQL
b) Los backups usan las mismas credenciales que producción
c) Una contraseña aparece en un repositorio
d) Desarrollo tiene una copia real de clientes
e) Un empleado lee miles de nóminas por la noche

**Ejercicio 2. Diseñar roles en PostgreSQL.** El esquema `ventas` lo usan una aplicación, un equipo de informes y dos DBA.

a) Crea roles de lectura, escritura y propietario.
b) Da los permisos sobre las tablas actuales.
c) Haz que las tablas futuras hereden los permisos.
d) Crea la cuenta de la aplicación, con un límite de conexiones y sin DDL.
e) Da a los DBA un rol de operación sin superusuario.
f) ¿Qué privilegio administrativo de Oracle darías a quien solo hace backups? ¿Por qué no `SYSDBA`?

**Ejercicio 3. Gestionar accesos.** Hay 6 personas que usan la cuenta `postgres`, 4 cuentas de exempleados y ninguna revisión.

a) Ordena las acciones de la primera semana.
b) Propón el modelo definitivo de acceso.
c) Describe una revisión trimestral.
d) ¿Cómo funciona el acceso de emergencia y qué se hace después de usarlo?
e) ¿Qué ocurre cuando alguien cambia de puesto?

**Ejercicio 4. Controlar la flota.**

a) Escribe cuatro reglas de línea base que se puedan comprobar.
b) Escribe una consulta de PostgreSQL que muestre los superusuarios que pueden conectarse.
c) De 180 bases, 153 cumplen. Calcula el porcentaje y explica qué haces con el resto.
d) Una vulnerabilidad crítica se publicó el 1 de marzo, el plazo es de 14 días y se corrigió el día 22. ¿Cuántos días de retraso hubo?
e) Un sistema no puede actualizarse hasta dentro de seis meses. ¿Qué propones?

**Ejercicio 5. Detectar y decidir.**

a) Define tres casos de detección, con fuente, condición y respuesta.
b) Se desactiva la auditoría un domingo. ¿Qué gravedad tiene y qué haces?
c) Un DBA dice: «No necesito que me auditen, confían en mí». Responde.
d) Una base en la nube tiene IP pública «porque es más cómodo». ¿Qué riesgo hay y qué alternativa propones?
e) Hay que instalar una extensión desconocida. ¿Qué compruebas?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Solo los permisos necesarios. |
| T2 | Varias capas; si una falla, queda otra. |
| T3 | No confiar por estar dentro de la red: verificar siempre. |
| T4 | Podría ocultar sus acciones. |
| T5 | Opera; define y supervisa; verifica con independencia. |
| T6 | Permiso temporal, aprobado y registrado. |
| T7 | Configuración mínima acordada y comprobable. |
| T8 | Conservar, relacionar y detectar fuera del servidor. |
| T9 | Configuración, identidades, accesos y datos. |
| P1 | a) Robo o control total: consultas con parámetros y menos permisos. b) Ransomware: copia aislada e inmutable. c) Credencial filtrada: rotar y usar gestor. d) Exposición: enmascarar y prohibir copias reales. e) Abuso interno: límites y detección. |
| P2 | a) Roles sin login. b) `USAGE` y permisos adecuados por rol. c) `ALTER DEFAULT PRIVILEGES` para el propietario. d) Login, rol de escritura y `CONNECTION LIMIT`. e) `pg_monitor` y otros roles concretos. f) `SYSBACKUP`; limita el alcance. |
| P3 | a) Cerrar exempleados, rotar la clave y crear cuentas personales sin cortar servicios. b) Identidad central, MFA, PAM y roles. c) Listado, decisión del propietario, retirada y registro. d) Clave sellada, uso auditado, revisión y rotación. e) Se retiran los permisos anteriores. |
| P4 | a) TLS, SCRAM, auditoría y versión, por ejemplo. b) `rolsuper` y `rolcanlogin` en `pg_roles`. c) 85 %; corregir o excepción con caducidad. d) 7. e) Aislar, vigilar, aprobar una excepción y planificar. |
| P5 | a) Casos concretos y accionables. b) Muy alta: avisar a seguridad, conservar pruebas y reactivar. c) Protege a la empresa y también a la persona. d) Exposición a ataques: red privada y acceso controlado. e) Origen, firma, mantenimiento, permisos y vulnerabilidades. |

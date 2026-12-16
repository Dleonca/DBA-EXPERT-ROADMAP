# Actividad práctica — Semana 65, Día 5: Secret management

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S65D5_SECRET_MANAGEMENT.md`).

## 1. Inventario y antipatrones

Elabora el inventario de secretos de una plataforma con PostgreSQL, Oracle, Patroni, pgBackRest, monitorización y aplicaciones (al menos diez secretos, con propietario y uso). Después, identifica los antipatrones del material presentes en esta situación: "la contraseña del superusuario está en un script del repositorio, la de la aplicación en una variable de entorno del contenedor y la del repositorio de backups en una hoja de cálculo compartida; nunca se han rotado".

## 2. Jerarquía de preferencia

Para cada caso, elige la opción más alta de la jerarquía del material (sin secreto con identidad de la carga de trabajo, secreto dinámico, secreto estático gestionado con rotación, secreto estático gestionado sin rotación, archivo local protegido) y justifica:

a) Scripts de mantenimiento locales del servidor PostgreSQL.
b) Una aplicación en Kubernetes que accede a RDS.
c) Usuarios temporales para analistas que consultan producción.
d) Scripts de Oracle que se ejecutan con cron.
e) La clave de cifrado de los backups.

## 3. Rotación sin interrupción

Diseña la rotación sin interrupción para tres casos: credenciales dinámicas de PostgreSQL con Vault (y qué deben hacer los pools y con qué propietario deben estar los objetos), rotación automática del usuario maestro de RDS con lectura en la aplicación, y rollover gradual de contraseñas en Oracle. Explica qué riesgo tiene la cuenta de gestión que usa el gestor en la base.

## 4. Fugas y disponibilidad

a) Diseña la prevención y detección de fugas en el repositorio y en los logs.
b) Redacta el procedimiento de respuesta ante una fuga de la contraseña de la aplicación y explica por qué borrar el secreto sin rotarlo no lo neutraliza.
c) Explica por qué el gestor de secretos es una dependencia crítica y cómo garantizarías su disponibilidad.
d) Diseña los secretos de emergencia (*break-glass*) y la protección de los secretos críticos para la recuperación.
e) Define métricas de madurez de la gestión de secretos.

# Actividad práctica — Semana 61, Día 1: AWS RDS

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S61D1_AWS_RDS.md`).

## 1. Responsabilidad compartida

Clasifica cada tarea como responsabilidad de **AWS**, del **DBA/cliente** o **compartida** en RDS, y justifica:

a) Sustituir el hardware averiado.
b) Aplicar parches menores del motor (y elegir la ventana).
c) Diseñar índices y optimizar consultas.
d) Definir la retención de backups y probar restauraciones.
e) Cifrar los datos en reposo.
f) Controlar quién puede conectarse a la base.
g) Decidir la actualización de versión mayor.

## 2. Instancia de producción

Diseña la creación de una instancia RDS for PostgreSQL de producción y justifica cada decisión: Multi-AZ (instance o cluster), subredes privadas y grupos de seguridad, cifrado KMS desde la creación, TLS obligatorio, credenciales en Secrets Manager o autenticación IAM, parameter group propio, protección contra borrado, retención de backups, almacenamiento y su autoescalado. Explica qué decisiones no se pueden cambiar después.

## 3. Limitaciones para el DBA

Un equipo que viene de PostgreSQL autogestionado quiere migrar a RDS. Explica qué limitaciones encontrará (sin superusuario, extensiones permitidas, acceso a archivos y al WAL, parámetros estáticos y dinámicos, el grupo de parámetros por defecto) y cómo funcionan los privilegios del rol administrador en RDS. Explica también qué cambia para Oracle en RDS (sin SYSDBA, procedimientos administrativos, option groups y opciones permanentes).

## 4. ¿RDS, EC2 o RDS Custom?

Decide la opción de despliegue para cada caso y justifica:

a) Aplicación estándar con PostgreSQL y extensiones comunes.
b) Software que necesita acceso al sistema operativo de la base de datos.
c) Una extensión de PostgreSQL no soportada por RDS.
d) Equipo pequeño sin experiencia en operación de servidores.

Explica qué ocurre con el endpoint y el DNS durante un failover Multi-AZ, y cómo planificarías versiones menores y mayores (incluido Blue/Green). Indica qué factores de coste revisarías.

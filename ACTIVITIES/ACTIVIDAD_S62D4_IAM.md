# Actividad práctica — Semana 62, Día 4: IAM

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S62D4_IAM.md`).

## 1. Plano de control y plano de datos

Explica la diferencia entre el plano de control y el plano de datos de una base administrada, y clasifica cada acción: crear una instancia, conceder `SELECT` a un rol, restaurar una instantánea, cambiar un parameter group, consultar una tabla, eliminar una réplica. Explica por qué un permiso de restauración permite leer datos aunque no se tenga acceso a la base original.

## 2. Permisos peligrosos

Clasifica estos permisos del plano de control según su peligro para las bases de datos y propone cómo restringirlos (roles por función y entorno, MFA, JIT, segregación de funciones):

a) Eliminar instancias y desactivar la protección contra borrado.
b) Compartir instantáneas con otras cuentas.
c) Programar la eliminación de claves KMS.
d) Modificar grupos de seguridad.
e) Ver métricas de rendimiento.

## 3. Barreras organizativas e identidades

a) Diseña barreras organizativas (SCP, Azure Policy o Security Zones) para lo que nunca debe ocurrir: bases públicas, sin cifrar o fuera de regiones permitidas.
b) Diseña el acceso de una aplicación en Kubernetes a RDS sin secretos permanentes (identidades de carga de trabajo y tokens) y explica qué deben hacer los pools con la caducidad de los tokens.
c) Explica cómo integrarías la identidad cloud con los roles del motor sin usuarios compartidos.

## 4. Auditoría y emergencia

a) Diseña la auditoría del plano de control y las alertas sobre acciones críticas.
b) Diseña el acceso de emergencia (*break-glass*) y explica qué ocurre si se pierde el proveedor de identidad.
c) Explica cómo se heredan los permisos en Azure y OCI y qué riesgo supone.
d) Explica por qué prevalece una denegación explícita en AWS y cómo se aprovecha en las barreras.

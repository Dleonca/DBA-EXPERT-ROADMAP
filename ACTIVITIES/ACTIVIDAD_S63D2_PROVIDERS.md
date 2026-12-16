# Actividad práctica — Semana 63, Día 2: Providers

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S63D2_PROVIDERS.md`).

## 1. Declarar y fijar

Diseña la declaración de proveedores de una configuración que crea una base RDS en una región, su réplica de DR en otra región y una bóveda de backups en otra cuenta: `required_providers`, restricciones de versión, archivo de bloqueo y alias. Explica por qué debe confirmarse el archivo de bloqueo en Git y qué riesgo tiene no fijar las versiones.

## 2. Autenticación sin secretos

Diseña la autenticación de Terraform en un pipeline con AWS, Azure y OCI sin secretos permanentes (OIDC/federación, roles, instance principals), con roles distintos para `plan` y `apply`. Explica por qué las credenciales del proveedor determinan lo que Terraform puede hacer y cómo aplicarías el mínimo privilegio.

## 3. Reemplazos y actualizaciones

a) Enumera ejemplos de argumentos que fuerzan el reemplazo de recursos de bases de datos y cómo detectarías un reemplazo antes de aplicarlo.
b) Diseña el procedimiento para actualizar la versión mayor de un proveedor sin reemplazos inesperados en ningún entorno.
c) Explica qué ocurre si los tiempos de espera por defecto son insuficientes para una operación de base de datos.
d) Enumera errores frecuentes con proveedores del material.

## 4. Proveedor de PostgreSQL y entornos cerrados

a) Explica qué gestionarías con el proveedor `postgresql` (roles, privilegios) y por qué lo separarías de la configuración de infraestructura. Indica qué requisitos y riesgos tiene (conectividad, contraseñas en el estado).
b) Explica por qué no gestionarías el mismo objeto desde Terraform y desde otra herramienta.
c) Diseña el uso de espejos de proveedores en una red sin acceso a Internet y las medidas de seguridad de la cadena de suministro.
d) Explica cómo evaluarías un proveedor comunitario antes de adoptarlo.

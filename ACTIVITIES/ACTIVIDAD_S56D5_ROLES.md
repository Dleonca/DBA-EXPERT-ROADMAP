# Actividad práctica — Semana 56, Día 5: Roles

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S56D5_ROLES.md`).

## 1. Descomposición por componente

Descompón la automatización de una plataforma PostgreSQL con Patroni, etcd, HAProxy, PgBouncer y pgBackRest en roles de responsabilidad única. Para cada rol, indica su interfaz (variables principales con prefijo), qué contiene en `defaults/`, `vars/`, `tasks/`, `handlers/`, `templates/` y `meta/`, y si depende de otros roles.

## 2. Configuración frente a operación

Explica por qué se separan los roles de configuración de los playbooks de operación (switchover, actualización, restauración) y por qué una ejecución rutinaria de un rol nunca debe provocar un reinicio inesperado. Diseña cómo usarías el rol `postgresql` en un playbook de clúster completo combinando varios roles.

## 3. Interfaz y pruebas

a) Diseña la especificación de argumentos (`argument_specs`) del rol `pgbackrest`: variables obligatorias, tipos y valores permitidos.
b) Describe un escenario de Molecule para el rol `postgresql`: convergencia, idempotencia y verificación, y explica qué no reproducen fielmente los contenedores.
c) Explica las diferencias entre `import_role` e `include_role` en etiquetas, condiciones y visibilidad de variables y handlers.
d) Explica qué riesgo tienen las dependencias en `meta/`.

## 4. Distribución y terceros

a) Diseña cómo empaquetarías los roles en una colección interna versionada y cómo fijarías las versiones de las colecciones y roles de terceros.
b) El equipo quiere usar un rol público de Oracle encontrado en Internet. Enumera lo que revisarías antes de adoptarlo.
c) Explica qué debe incluir la documentación de un rol.
d) Explica qué ocurre si un rol se incluye dos veces en la misma play con los mismos parámetros.

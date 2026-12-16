# Actividad práctica — Semana 55, Día 1: Git

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S55D1_GIT.md`).

## 1. ¿Qué versionar?

Clasifica cada elemento como **versionar**, **no versionar** o **versionar con precauciones**, y justifica:

a) Scripts Bash y Python del equipo.
b) `postgresql.conf` y `pg_hba.conf` de referencia.
c) Archivo `.pgpass` y wallets de Oracle.
d) Runbooks en Markdown.
e) Dumps de bases de datos.
f) Inventario de servidores y bases.
g) Logs de ejecución de los scripts.

Diseña la estructura de directorios del repositorio del equipo DBA y el contenido de `.gitignore` y `.gitattributes` (incluidos finales de línea y permisos de ejecución).

## 2. Un secreto en el repositorio

Un compañero confirmó y subió al remoto un script con la contraseña del rol de backup de producción. Ordena las acciones correctas y explica por qué **rotar** la credencial va primero, qué implica eliminar el secreto de la historia y qué controles (escáneres, ganchos, revisión) habrían evitado el problema. Explica por qué los ganchos locales no bastan por sí solos.

## 3. Mensajes y deshacer

a) Reescribe estos mensajes de commit para que expliquen el porqué y referencien el cambio: "cambios", "fix", "ajuste pg_hba".
b) Un cambio en `main` ya compartido rompió un script. Explica por qué usarías `git revert` en lugar de `git reset --hard` y `push --force`.
c) Un script falla en Linux con `$'\r': command not found`. Explica la causa y la prevención.

## 4. Git como evidencia

a) Describe cómo investigarías con Git quién cambió un parámetro de configuración, cuándo y por qué.
b) Explica por qué se debe desplegar desde el repositorio y no editar a mano en los servidores.
c) Diseña una configuración de pre-commit para el repositorio y explica qué comprobaría.
d) Decide entre un repositorio único o varios para el equipo y justifica.

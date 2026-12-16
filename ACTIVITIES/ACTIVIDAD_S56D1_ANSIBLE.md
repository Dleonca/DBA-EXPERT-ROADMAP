# Actividad práctica — Semana 56, Día 1: Ansible

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S56D1_ANSIBLE.md`).

## 1. Declarativo e idempotente

Explica qué significa que Ansible sea declarativo e idempotente y qué indican los resultados `ok`, `changed`, `failed` y `skipped`. Para cada tarea, indica si sería idempotente tal como se describe y, si no, cómo la harías idempotente:

a) Instalar el paquete del servidor PostgreSQL con el módulo de paquetes.
b) Añadir una línea a `pg_hba.conf` con `shell: echo ... >> pg_hba.conf`.
c) Crear un rol de base de datos con el módulo específico de la colección.
d) Ejecutar `initdb` con `command` sin condiciones.

## 2. Elegir la herramienta

Compara Ansible con scripts Bash, con Python y con otras opciones del material, y decide qué usarías para:

a) Configurar los parámetros del kernel en 60 servidores de bases de datos.
b) Consultar ad hoc la versión de PostgreSQL de toda la flota.
c) Hacer un switchover de un clúster gestionado por Patroni.
d) Mantener la configuración de PostgreSQL en un servidor sin gestor de HA.

Explica por qué Ansible no debe competir con los gestores de HA.

## 3. Proyecto y ejecución segura

Diseña la estructura de un proyecto Ansible del equipo DBA y su `ansible.cfg` (inventario por defecto de pruebas, `forks`, registro). Describe el procedimiento para aplicar un cambio en producción: revisión con `--check --diff`, comprobación de idempotencia (`changed=0` en la segunda ejecución), selección explícita del inventario de producción y ejecución desde una plataforma controlada. Explica qué limitación tiene el modo comprobación con `command` y `shell`.

## 4. Seguridad y calidad

a) Enumera medidas de seguridad del material (nodo de control, Vault, `no_log`, privilegios).
b) Explica qué aporta AWX / Ansible Automation Platform.
c) Explica qué riesgo tiene un `forks` alto contra servicios compartidos.
d) Indica qué herramientas de calidad usarías y por qué deben fijarse las versiones de las colecciones.

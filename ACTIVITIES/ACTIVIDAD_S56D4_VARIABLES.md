# Actividad práctica — Semana 56, Día 4: Variables

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S56D4_VARIABLES.md`).

## 1. Precedencia

La variable `pg_shared_buffers` está definida en `defaults/` del rol (4GB), en `group_vars/pg_produccion` (16GB), en `host_vars/pg-prod-01` (24GB), en `vars/` del rol (8GB) y se pasa `-e pg_shared_buffers=2GB` en la ejecución. Explica qué valor efectivo tendrá en `pg-prod-01` y en otro nodo del grupo, y qué convenciones del material evitarían esta confusión. Explica por qué no se deben usar `vars/` ni `-e` para valores personalizables.

## 2. Calcular y generar configuración

a) Diseña cómo calcularías `shared_buffers` y `effective_cache_size` a partir de los facts de memoria como valores por defecto sobrescribibles.
b) Explica cómo generarías con una plantilla la lista de miembros de etcd o de réplicas usando `groups` y `hostvars`.
c) Explica cómo fusionarías parámetros base de PostgreSQL con parámetros específicos de un clúster.
d) Diseña las variables por base de datos para varios servidores Oracle.

## 3. Trampas de tipos

Explica el problema en cada caso y cómo evitarlo:

a) `archive_mode: on` en YAML acaba como booleano en la plantilla.
b) Una comparación `{{ max_connections > 500 }}` falla porque el valor llega como cadena.
c) Una tarea registra la salida de un comando que incluye una contraseña y se muestra en modo detallado.
d) Un playbook tarda mucho porque recopila facts que no usa.

## 4. Secretos y validación

a) Diseña la gestión de secretos con Ansible Vault (archivos separados, prefijos, permisos) y compárala con un gestor externo.
b) Enumera las vías por las que pueden filtrarse secretos y cómo las cerrarías.
c) Diseña la validación de variables obligatorias con `assert` o `argument_specs`.
d) Explica cómo depurarías el valor efectivo de una variable antes de ejecutar en producción.

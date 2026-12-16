# Actividad práctica — Semana 56, Día 3: Playbooks

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S56D3_PLAYBOOKS.md`).

## 1. Revisar un playbook

Revisa este playbook (descrito en palabras) y señala al menos seis problemas con su corrección:

"Play contra `hosts: all` del inventario de producción, sin `serial`. Instala `postgresql` con `state: latest`. Copia `postgresql.conf` y, si cambia, reinicia PostgreSQL inmediatamente con un handler. Ejecuta `psql -c 'ALTER SYSTEM SET work_mem ...'` con `shell` en todos los nodos de un clúster Patroni. Todas las tareas tienen `ignore_errors: yes`. La contraseña del superusuario aparece en un parámetro de una tarea."

## 2. Actualización rolling de un clúster Patroni

Diseña los pasos de un playbook de actualización menor *rolling* de un clúster Patroni de tres nodos: descubrimiento de roles en ejecución, `serial: 1`, orden (réplicas primero), verificación de salud y lag entre nodos, switchover con la herramienta de Patroni antes de tocar el primario, `any_errors_fatal` y confirmación en producción. Explica qué ocurre con los handlers cuando se usa `serial`.

## 3. Errores y verificaciones

a) Diseña un cambio de parámetros vía Patroni con `block`/`rescue`/`always`: qué va en cada sección y qué garantiza `always`.
b) Explica cómo esperarías a que un servicio esté disponible antes de continuar.
c) Explica para qué usarías la delegación y las etiquetas en playbooks del DBA.
d) Explica por qué los handlers pueden no ejecutarse si la play falla y qué opción lo cambia.

## 4. Revisión antes de producción

Diseña la lista de revisión de un playbook antes de llevarlo a producción (`--syntax-check`, `ansible-lint`, `--list-hosts`, `--check --diff`, preproducción y PR). Explica también cómo harías idempotente una tarea con `command` para consultar el estado de Oracle (`changed_when`, `creates`) y por qué los resultados del modo comprobación pueden ser incompletos.

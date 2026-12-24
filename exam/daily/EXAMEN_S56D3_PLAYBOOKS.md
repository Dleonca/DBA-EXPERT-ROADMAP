# Examen diario — Semana 56, Día 3: Playbooks

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 56, Día 3: *Playbooks*), `FUNDAMENTALS/S56D3_PLAYBOOKS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de orquestación segura):**
  - Estructura, orden y elementos de una tarea.
  - *Handlers* y plantillas.
  - Idempotencia con comandos.
  - Lotes, límites de fallo y tratamiento de errores.
  - Esperas, delegación y etiquetas.
  - Actualización por nodos y configuración de Patroni.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Precedencia y Vault → Semana 56, Día 4; roles y Molecule → Día 5.
  - Actualización mayor → Semana 64; operaciones en línea → Semana 71.
  - Ansible e inventarios (Semana 56, Días 1 y 2), Patroni y `sqlplus` se dan por conocidos.

---

## Sección teórica

1. ¿Cuándo se ejecuta un *handler* y cuántas veces?

2. ¿Qué ocurre con la recarga si tres tareas la notifican y dos cambian algo?

3. ¿Qué diferencia hay entre `serial` y `forks`?

4. ¿Para qué sirven `block`, `rescue` y `always`?

5. ¿Por qué una consulta debe llevar `changed_when: false`?

6. ¿Qué hace `creates` en una tarea con `command`?

7. ¿Para qué se usan `delegate_to` y `run_once`?

8. ¿Por qué no conviene reiniciar PostgreSQL de forma automática al cambiar un parámetro?

9. ¿Qué diferencia hay entre `import_tasks` e `include_tasks`?

---

## Sección práctica

**Ejercicio 1. Encontrar errores.**

```yaml
- hosts: pg_erp
  become: true
  tasks:
    - shell: /usr/pgsql-17/bin/postgresql-17-setup initdb
    - shell: psql -c "ALTER USER app PASSWORD 'Clave123'"
      ignore_errors: true
    - template: src=postgresql.conf.j2 dest=/var/lib/pgsql/17/data/postgresql.conf
    - service: name=postgresql-17 state=restarted
```

a) Encuentra ocho problemas. `pg_erp` es un clúster Patroni en producción.
b) ¿Qué ocurre con el servicio al ejecutarlo en los tres nodos?
c) ¿Qué muestra la segunda ejecución y por qué es engañoso?
d) Reescribe la inicialización para un servidor independiente.
e) Reescribe el cambio de configuración para ese servidor, con recarga condicionada.

**Ejercicio 2. Escribir una plantilla y sus tareas.** Para un servidor sin Patroni:

a) Escribe una plantilla de `postgresql.conf` con tres parámetros y un bucle de parámetros adicionales.
b) Escribe la tarea, con propietario, permisos y copia anterior.
c) Escribe el *handler*.
d) Escribe la comprobación de parámetros que esperan un reinicio, sin marcar cambios.
e) ¿Qué vista revela un parámetro mal escrito después de recargar?

**Ejercicio 3. Actualizar un clúster.** Hay un primario y dos réplicas, gestionados con Patroni.

a) Ordena: *switchover*, descubrir roles, actualizar réplicas, actualizar el antiguo primario, confirmar, comprobar el clúster.
b) Escribe la cabecera de la *play* de réplicas, que se detenga al primer fallo.
c) Escribe la espera hasta que la réplica esté sana y con menos de 16 MB de retraso.
d) La primera réplica no vuelve en cinco minutos. ¿Qué debe ocurrir?
e) ¿Por qué se confirma antes del *switchover*?
f) Con 12 servidores, `serial: 3` y 8 minutos por lote, ¿cuánto dura?

**Ejercicio 4. Tratar errores.** Hay que sacar un nodo del balanceador, hacer mantenimiento y devolverlo.

a) Escribe el esquema con `block`, `rescue` y `always`.
b) ¿Es correcto devolver siempre el nodo, aunque esté roto? Corrige el diseño.
c) Escribe un `assert` que impida actuar si el nodo es primario.
d) ¿Cómo delegas la tarea del balanceador?
e) Un paso destructivo solo debe ejecutarse si se pide de forma expresa. ¿Cómo lo marcas?

**Ejercicio 5. Trabajar con Patroni y Oracle.**

a) Hay que cambiar `work_mem` en el clúster Patroni. ¿Dónde se aplica y cuántas veces?
b) Escribe la llamada a la API, sin mostrar la credencial.
c) Escribe una tarea que consulte `DATABASE_ROLE` en Oracle, con entorno y detección de errores.
d) ¿Qué ocurre con esa tarea en modo `--check` y cómo afecta a las que usan su resultado?
e) Enumera seis comprobaciones antes de ejecutar un playbook en producción.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Al final de la sección, una vez y solo si hubo cambio. |
| T2 | Una sola recarga. |
| T3 | Lotes que completan la *play*; número máximo en paralelo. |
| T4 | Agrupar, reaccionar al error y ejecutar siempre. |
| T5 | Solo lee: evita informes falsos. |
| T6 | No la ejecuta si el archivo ya existe. |
| T7 | Ejecutar desde otro host; una sola vez. |
| T8 | Corta el servicio y puede afectar a todos los nodos. |
| T9 | Se expande al analizar; se decide durante la ejecución. |
| P1 | a) Sin nombres, `shell`, `initdb` repetido, clave visible, error ignorado, usuario inadecuado, Patroni ignorado, reinicio directo o sin `serial`. b) Pueden reiniciarse a la vez y competir con Patroni. c) Cambios de nuevo, aunque nada deba cambiar, y un fallo oculto. d) `command` con `creates` en `PG_VERSION`. e) `template` con `notify` y *handler*. |
| P2 | a) Expresiones y bucle `items()`. b) `postgres`, `0600` y `backup: true`. c) `state: reloaded`. d) `pg_settings` con `pending_restart` y `changed_when: false`. e) `pg_file_settings`. |
| P3 | a) Roles, réplicas, confirmar, *switchover*, antiguo primario y comprobación. b) `serial: 1` y `max_fail_percentage: 0`. c) `uri` a `/replica?lag=16MB` con `until`, `retries` y `delay`. d) Parar sin tocar las demás ni el primario. e) Interrumpe conexiones. f) 4 lotes, 32 min. |
| P4 | a) Sacar y mantener; avisar; limpiar. b) No: solo si supera la comprobación de salud; si no, dejarlo fuera y avisar. c) Condición sobre el rol leído en ese momento. d) `delegate_to` al balanceador. e) Etiqueta `never` y otra propia. |
| P5 | a) En la configuración dinámica, una vez. b) `uri` con `PATCH`, secreto externo, TLS y `no_log`. c) `environment`, `WHENEVER SQLERROR`, `register` y `changed_when: false`. d) Se omite y faltan datos: `check_mode: false` si solo lee. e) Sintaxis, analizador, alcance, tareas, simulación, preproducción y revisión. |

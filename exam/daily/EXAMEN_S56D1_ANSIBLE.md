# Examen diario — Semana 56, Día 1: Ansible

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 56, Día 1: *Ansible*), `FUNDAMENTALS/S56D1_ANSIBLE.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de fundamentos y criterio):**
  - Nodo de control, nodos gestionados y módulos.
  - Estado deseado e idempotencia.
  - Resultados, simulación y diferencias.
  - `command` y `shell` frente a módulos específicos.
  - Comandos puntuales, configuración y seguridad.
  - Límites de Ansible con Patroni y las migraciones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Inventarios → Semana 56, Día 2; playbooks en detalle → Día 3; variables y Vault → Día 4; roles y Molecule → Día 5.
  - Contenedores → Semana 57; infraestructura en la nube → Semanas 61 y 62.
  - Git (Semana 55), scripts (Semana 53) y Patroni se dan por conocidos.

---

## Sección teórica

1. ¿Qué necesita un servidor para que Ansible lo gestione y qué no necesita?

2. ¿Qué diferencia hay entre describir un estado y escribir un procedimiento?

3. ¿Qué significa idempotencia y cómo la compruebas?

4. Diferencia `ok`, `changed`, `skipped`, `failed` y `unreachable`.

5. ¿Por qué se prefieren los módulos específicos a `shell`?

6. ¿Qué hacen juntos `--check` y `--diff`? Da dos usos.

7. ¿Por qué Ansible no debe editar `postgresql.conf` si Patroni gestiona el clúster?

8. ¿Qué parte del trabajo dejas a Terraform y cuál a Ansible?

9. ¿Por qué el nodo de control es una pieza crítica de seguridad?

---

## Sección práctica

**Ejercicio 1. Interpretar resultados.**

```text
PLAY RECAP
db01 : ok=12 changed=3 unreachable=0 failed=0 skipped=2
db02 : ok=12 changed=0 unreachable=0 failed=0 skipped=2
db03 : ok=5  changed=1 unreachable=0 failed=1 skipped=0
db04 : ok=0  changed=0 unreachable=1 failed=0 skipped=0
```

a) Explica el estado de cada servidor.
b) ¿Cuál puede haber quedado a medias?
c) ¿Qué compruebas en `db04`?
d) Repites la ejecución y `db01` muestra otra vez `changed=3`. ¿Qué indica?
e) Con 20 servidores, `forks` en 5 y una tarea de 30 segundos, ¿cuánto dura aproximadamente esa tarea?

**Ejercicio 2. Convertir a estado deseado.** Indica el módulo o la forma idempotente:

a) `dnf install -y postgresql17-server`
b) `echo "vm.swappiness=1" >> /etc/sysctl.conf`
c) `systemctl start patroni`
d) `psql -c "ALTER SYSTEM SET work_mem='32MB'"`
e) `echo "hostssl erp app 10.0.0.0/24 scram-sha-256" >> pg_hba.conf`
f) ¿Qué ocurre al repetir los originales de b) y e)?

**Ejercicio 3. Escribir comandos puntuales.**

a) Comprobar la conexión con el grupo `postgresql`.
b) Consultar la versión de PostgreSQL como usuario `postgres`.
c) Obtener la memoria total de cada servidor.
d) ¿Cuándo debe convertirse un comando puntual en un playbook?
e) ¿Qué cuidado tienes antes de usar `shell` en todos los servidores?

**Ejercicio 4. Escribir y revisar un playbook sencillo.** Instala PostgreSQL 17, asegura el servicio y ajusta `work_mem`.

a) Escríbelo para un servidor sin Patroni.
b) ¿Qué usuario ejecuta cada tarea?
c) Añade una recarga que solo ocurra si hay cambios.
d) Escribe los tres comandos: simular, aplicar y comprobar la idempotencia.
e) ¿Qué cambia si el servidor pertenece a un clúster Patroni?

**Ejercicio 5. Decidir la forma de trabajo.**

a) Un DBA aplica cambios en producción desde su portátil. Da tres riesgos y una alternativa.
b) `ansible.cfg` apunta por defecto a producción. ¿Qué cambias?
c) Un compañero desactiva `host_key_checking` «porque molesta». Responde.
d) Una simulación muestra que `pg_hba.conf` va a perder una regla. ¿Qué significa y qué haces?
e) Clasifica qué herramienta usarías: crear servidores, configurar pgBackRest, cambiar una tabla, promover una réplica tras un fallo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | SSH y Python; no necesita agente. |
| T2 | El módulo compara y actúa solo si falta algo. |
| T3 | Repetir deja lo mismo; segunda ejecución con `changed=0`. |
| T4 | Ya correcto; modificado; no aplicado; con error; sin conexión. |
| T5 | Conocen el estado, simulan e informan bien de los cambios. |
| T6 | Muestran qué cambiaría; revisión previa y detección de diferencias. |
| T7 | Patroni lo regenera: se configura Patroni. |
| T8 | Crear infraestructura; configurar servidores. |
| T9 | Puede cambiar todos los servidores con privilegios. |
| P1 | a) Cambiado; ya correcto; con fallo; inaccesible. b) `db03`. c) Red, SSH, nombre y clave. d) Tareas no idempotentes o algo que revierte los cambios. e) 4 grupos: unos 2 min. |
| P2 | a) `dnf` con `state: present`. b) `sysctl`. c) `systemd_service` con `started`. d) `postgresql_set`. e) `postgresql_pg_hba`. f) Duplican líneas. |
| P3 | a) `ansible postgresql -m ping`. b) `-b --become-user=postgres` con `command` y `psql`. c) `setup` con filtro. d) Cuando se repite o cambia algo importante. e) Alcance, comillas, efecto y prueba previa. |
| P4 | a) Tareas con módulos y nombres claros. b) `root` y `postgres`. c) `notify` y *handler*. d) `--check --diff`, normal y repetición. e) Cambiar la configuración dinámica de Patroni y no reiniciar todo a la vez. |
| P5 | a) Sin registro, versión no revisada y credenciales expuestas; CI o AWX. b) Usar pruebas por defecto. c) Permite suplantar un servidor: registrar claves válidas. d) Cambio manual o plantilla incompleta: averiguar antes de aplicar. e) Terraform; Ansible; migraciones; Patroni. |

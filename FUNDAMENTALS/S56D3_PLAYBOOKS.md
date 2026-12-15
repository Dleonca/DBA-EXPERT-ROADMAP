# Semana 56 · Día 3 — Automatización e infraestructura como código: Playbooks

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Playbooks de Ansible para la configuración y la operación de plataformas de bases de datos
> **Tecnologías:** ansible-core 2.15+; colecciones `ansible.builtin`, `ansible.posix`, `community.postgresql`. PostgreSQL 16/17 con Patroni 3.x/4.x; Oracle Database 19c. Las opciones de los módulos pueden variar entre versiones.

---

## 1. Introducción

### 1.1 Definición

Un **playbook** es un archivo YAML que describe, en orden, **qué se debe hacer** (tareas) **sobre qué hosts** (grupos del inventario) y **cómo** (privilegios, orden, paralelismo, gestión de errores). Está formado por una o varias **plays**; cada play asocia un conjunto de hosts con una lista de tareas, handlers, variables y roles.

### 1.2 Propósito

- **Configurar** servidores hasta su estado deseado (instalación, parámetros, servicios, archivos).
- **Orquestar procedimientos** en varios servidores con un orden controlado: actualizaciones *rolling*, reinicios coordinados, switchovers planificados.
- Convertir **runbooks** (S52D4) en **procedimientos ejecutables**, repetibles y revisados.

### 1.3 Importancia y contexto

Los inventarios (día 2) definen el alcance; los playbooks definen la acción. Para el DBA, la parte más valiosa no es solo configurar, sino **orquestar con seguridad**: actuar nodo a nodo, verificar antes de continuar, detenerse ante un error y no tocar el primario hasta que las réplicas estén sanas. Esta lección se completa con las variables (día 4) y los roles (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Estructura de un playbook

```yaml
- name: Configurar PostgreSQL                  # play
  hosts: pg_erp                                # a qué hosts
  become: true                                 # escalado de privilegios
  serial: 1                                    # de uno en uno (orquestación)
  vars:                                        # variables de la play
    pg_version: 17
  pre_tasks: []                                # tareas previas (antes de roles)
  roles: []                                    # roles (día 5)
  tasks:                                       # tareas
    - name: Paquete instalado
      ansible.builtin.dnf:
        name: "postgresql{{ pg_version }}-server"
        state: present
  post_tasks: []                               # tareas posteriores
  handlers: []                                 # handlers
```

Orden de ejecución dentro de una play: `pre_tasks` → handlers notificados → `roles` → `tasks` → handlers notificados → `post_tasks` → handlers notificados.

### 2.2 Elementos de una tarea

| Palabra clave | Función |
|---|---|
| `name` | Descripción (obligatoria en la práctica: aparece en la salida y los registros) |
| Módulo (`ansible.builtin.template`, ...) | Acción con sus parámetros |
| `become`, `become_user` | Privilegios de esa tarea (por ejemplo, `postgres`) |
| `when` | Condición |
| `loop` | Repetir sobre una lista |
| `register` | Guardar el resultado en una variable |
| `notify` | Notificar un handler si hay cambio |
| `changed_when`, `failed_when` | Redefinir cuándo hay cambio o fallo |
| `check_mode`, `diff` | Comportamiento en modo comprobación |
| `tags` | Etiquetas para ejecutar o saltar subconjuntos |
| `delegate_to`, `run_once` | Ejecutar en otro host / una sola vez |
| `retries`, `delay`, `until` | Reintentos hasta que se cumpla una condición |
| `no_log` | No mostrar datos sensibles |
| `ignore_errors` | Continuar aunque falle (usar con mucha moderación) |

### 2.3 Handlers

Los **handlers** son tareas que se ejecutan **una sola vez**, al final de la sección, **solo si** alguna tarea los notificó con un cambio:

```yaml
tasks:
  - name: pg_hba.conf desplegado
    ansible.builtin.template:
      src: pg_hba.conf.j2
      dest: /var/lib/pgsql/17/data/pg_hba.conf
    notify: Recargar PostgreSQL
handlers:
  - name: Recargar PostgreSQL
    ansible.builtin.systemd_service:
      name: postgresql-17
      state: reloaded
```

Si se cambian tres archivos que notifican el mismo handler, la recarga se hace una vez. `meta: flush_handlers` fuerza su ejecución en un punto concreto.

### 2.4 Plantillas Jinja2

El módulo `template` genera archivos a partir de plantillas **Jinja2** con variables, condiciones y bucles:

```jinja
# {{ ansible_managed }}
listen_addresses = '{{ pg_listen_addresses | default("*") }}'
shared_buffers = {{ pg_shared_buffers }}
max_connections = {{ pg_max_connections }}
{% for p, v in pg_parametros_extra.items() %}
{{ p }} = {{ v }}
{% endfor %}
```

`ansible_managed` inserta una cabecera indicando que el archivo está gestionado por Ansible (S55D5).

---

## 3. Arquitectura: control de la ejecución

### 3.1 Paralelismo y orden

| Mecanismo | Efecto | Uso DBA |
|---|---|---|
| `forks` (configuración) | Número de hosts en paralelo | Rendimiento general |
| **`serial`** | Procesa los hosts **por lotes** (número, porcentaje o lista: `[1, 2, "50%"]`); cada lote completa toda la play antes del siguiente | **Rolling**: un nodo cada vez |
| **`max_fail_percentage`** | Detiene la play si falla más del porcentaje indicado en un lote | Detener ante el primer fallo (con `0`) |
| **`any_errors_fatal: true`** | Un fallo en cualquier host detiene la play en todos | Operaciones en clúster que no deben quedar a medias |
| `throttle` | Limita la concurrencia de una tarea concreta | Tareas pesadas (descargas, backups) |
| `order` | Orden de los hosts (`inventory`, `sorted`, `shuffle`...) | Determinismo |
| `strategy: free` | Cada host avanza sin esperar a los demás | Tareas independientes |

### 3.2 Gestión de errores: `block`, `rescue`, `always`

```yaml
- block:
    - name: Paso con riesgo
      ...
  rescue:
    - name: Acción correctiva / registro / alerta
      ...
  always:
    - name: Limpieza o reactivación (siempre)
      ...
```

Equivale a `try/except/finally` (S53D3): por ejemplo, reactivar el modo de mantenimiento de Patroni o volver a incluir un nodo en el balanceador pase lo que pase.

### 3.3 Composición de playbooks

| Mecanismo | Tipo | Comportamiento |
|---|---|---|
| `import_playbook` | Estático | Incluye otro playbook al analizar |
| `import_tasks` / `import_role` | Estático | Se expande al analizar: las etiquetas y condiciones se aplican a cada tarea |
| `include_tasks` / `include_role` | Dinámico | Se evalúa en ejecución: permite bucles y nombres de archivo variables |

### 3.4 Playbooks típicos del DBA

| Playbook | Tipo |
|---|---|
| Instalación y configuración base de PostgreSQL / prerrequisitos de Oracle | Configuración (idempotente) |
| Despliegue de configuración (parámetros, `pg_hba`, Patroni, pgBackRest) | Configuración |
| Despliegue de scripts, herramientas y timers | Configuración |
| Actualización menor *rolling* de un clúster | Orquestación |
| Aplicación de Release Updates de Oracle (con Data Guard / RAC) | Orquestación |
| Reinicio coordinado tras un parámetro estático | Orquestación |
| Comprobación de cumplimiento (`--check --diff`) | Auditoría |
| Recogida de información (versiones, parámetros, espacio) | Inventario / informes |

---

## 4. Funcionamiento interno

### 4.1 Idempotencia en tareas con comandos

```yaml
- name: Inicializar el directorio de datos (solo si no existe)
  ansible.builtin.command:
    cmd: /usr/pgsql-17/bin/postgresql-17-setup initdb
    creates: /var/lib/pgsql/17/data/PG_VERSION        # si existe, no se ejecuta

- name: Comprobar si la extensión está instalada
  community.postgresql.postgresql_query:
    db: erp
    query: SELECT 1 FROM pg_extension WHERE extname = 'pg_stat_statements'
  register: ext
  become_user: postgres
  changed_when: false                                 # una consulta nunca "cambia" nada
```

`creates`/`removes`, `changed_when: false` en consultas y comprobaciones previas registradas hacen que las tareas basadas en comandos sean idempotentes y que la salida refleje cambios reales.

### 4.2 Esperas y verificaciones

| Módulo / técnica | Uso |
|---|---|
| `wait_for` | Esperar a que un puerto esté abierto/cerrado o un archivo exista |
| `uri` + `until`/`retries`/`delay` | Esperar un estado en una API (por ejemplo, Patroni `/health` o `/replica` devuelva 200) |
| `postgresql_query` + `until` | Esperar a que el lag sea bajo |
| `assert` | Verificar condiciones y fallar con un mensaje claro |
| `pause` | Pausa o confirmación interactiva (`prompt`) antes de un paso crítico |

### 4.3 Delegación

- `delegate_to: localhost` ejecuta la tarea en el nodo de control (consultas a API, notificaciones).
- `delegate_to: "{{ groups['haproxy'][0] }}"` ejecuta en otro host (por ejemplo, sacar un nodo del balanceador).
- `run_once: true` ejecuta la tarea una vez por play (en el primer host), útil para acciones del clúster (switchover).

### 4.4 Etiquetas

```bash
ansible-playbook site.yml --tags config            # solo tareas de configuración
ansible-playbook site.yml --skip-tags reinicio     # todo menos reinicios
ansible-playbook site.yml --list-tasks             # qué se ejecutaría
```

Las etiquetas permiten reutilizar un playbook completo para cambios parciales; `never` hace que una tarea solo se ejecute si se pide explícitamente su etiqueta (útil para pasos destructivos).

---

## 5. Conceptos técnicos importantes

### 5.1 Orquestación segura en clústeres de bases de datos

| Principio | Implementación |
|---|---|
| **Réplicas primero, primario al final** | Descubrir roles en ejecución (`group_by`, día 2); plays separadas por rol |
| **Un nodo cada vez** | `serial: 1`, `max_fail_percentage: 0` |
| **Verificar antes de continuar** | Esperar a que el nodo vuelva sano y sincronizado (`until`) antes del siguiente |
| **Switchover planificado** antes de tocar el primario | Mínima interrupción; el antiguo primario se actualiza como réplica |
| **Modo de mantenimiento** del gestor de HA cuando corresponda | Patroni `pause` para evitar failovers durante la intervención (con `always` para reactivar) |
| **Detenerse ante cualquier anomalía** | `assert`, `any_errors_fatal` |
| **Confirmación** en producción | `pause` con `prompt` o aprobación en AWX/CI |

### 5.2 Patroni y la configuración de PostgreSQL

- Con Patroni, los parámetros de PostgreSQL se gestionan en la **configuración dinámica** (DCS: `patronictl edit-config`, API `PATCH /config`) o en `patroni.yml` (`postgresql.parameters`), **no** editando `postgresql.conf` directamente (Patroni lo regenera).
- Los parámetros que requieren reinicio quedan marcados como *pending restart*; el reinicio se hace nodo a nodo (`patronictl restart --pending`) o con un playbook orquestado.
- `pg_hba` puede gestionarse desde Patroni (`postgresql.pg_hba`) para que sea coherente en todos los nodos.

### 5.3 Oracle desde playbooks

- Sin colección oficial: se usan `command`/`shell` con `sqlplus -s` (con `WHENEVER SQLERROR EXIT`, S53D1), `srvctl`, `dgmgrl`, `opatch`, siempre con `changed_when` y `failed_when` explícitos.
- El entorno de Oracle debe definirse en la tarea (`environment:` con `ORACLE_HOME`, `ORACLE_SID`, `PATH`).
- Para tareas complejas (instalación, parches), roles comunitarios probados o scripts propios encapsulados en roles (día 5).

### 5.4 Revisión de un playbook antes de producción

| Comprobación | Herramienta |
|---|---|
| Sintaxis | `--syntax-check` |
| Buenas prácticas | `ansible-lint` |
| Alcance | `--list-hosts`, `--list-tasks` |
| Efecto | `--check --diff` en preproducción y producción |
| Funcionamiento | Ejecución en preproducción con la misma topología |
| Revisión por pares | Pull request (S55D3) |

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de un servidor PostgreSQL (sin Patroni)

```yaml
# playbooks/postgresql_configurar.yml
- name: Configuración de PostgreSQL 17
  hosts: pg_standalone
  become: true
  vars:
    pg_data: /var/lib/pgsql/17/data
  tasks:
    - name: Parámetros del kernel
      ansible.posix.sysctl:
        name: "{{ item.key }}"
        value: "{{ item.value }}"
        sysctl_file: /etc/sysctl.d/90-postgresql.conf
      loop: "{{ {'vm.swappiness': 1, 'vm.overcommit_memory': 2} | dict2items }}"

    - name: Inicializar el clúster si no existe
      ansible.builtin.command:
        cmd: /usr/pgsql-17/bin/postgresql-17-setup initdb
        creates: "{{ pg_data }}/PG_VERSION"

    - name: postgresql.conf desde plantilla
      ansible.builtin.template:
        src: templates/postgresql.conf.j2
        dest: "{{ pg_data }}/postgresql.conf"
        owner: postgres
        group: postgres
        mode: "0600"
        backup: true
      notify: Recargar PostgreSQL

    - name: pg_hba.conf desde plantilla
      ansible.builtin.template:
        src: templates/pg_hba.conf.j2
        dest: "{{ pg_data }}/pg_hba.conf"
        owner: postgres
        group: postgres
        mode: "0600"
      notify: Recargar PostgreSQL

    - name: Servicio habilitado y arrancado
      ansible.builtin.systemd_service:
        name: postgresql-17
        enabled: true
        state: started

  handlers:
    - name: Recargar PostgreSQL
      ansible.builtin.systemd_service:
        name: postgresql-17
        state: reloaded            # los parámetros que requieren reinicio quedan pendientes (pg_settings.pending_restart)
```

**Qué representa:** configuración idempotente con plantillas, copia de seguridad del archivo anterior (`backup: true`) y recargas solo cuando algo cambia. Los reinicios no se hacen automáticamente: se detectan (`pending_restart`) y se planifican. Tras la recarga conviene comprobar que la vista `pg_file_settings` no contiene errores (columna `error`), porque un parámetro mal escrito no impide la recarga pero no se aplica.

### 6.2 Actualización menor *rolling* de un clúster Patroni

```yaml
# playbooks/postgresql_actualizar_menor.yml
- name: Descubrir roles del clúster
  hosts: pg_erp
  gather_facts: false
  tasks:
    - name: Estado del nodo según Patroni
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:8008/patroni"
      register: patroni
      delegate_to: localhost
    - name: Agrupar por rol
      ansible.builtin.group_by:
        key: "erp_{{ 'primary' if patroni.json.role in ['master', 'primary'] else 'replica' }}"

- name: Actualizar réplicas (una a una)
  hosts: erp_replica
  become: true
  serial: 1
  max_fail_percentage: 0
  tasks:
    - name: Paquetes actualizados a la última menor
      ansible.builtin.dnf:
        name: ["postgresql17-server", "postgresql17-contrib", "postgresql17-libs"]
        state: latest
      register: paquetes

    - name: Reiniciar PostgreSQL a través de Patroni
      ansible.builtin.command: patronictl -c /etc/patroni/patroni.yml restart {{ patroni_scope }} {{ inventory_hostname_short }} --force
      when: paquetes is changed

    - name: Esperar a que la réplica esté sana y con poco lag
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:8008/replica?lag=16MB"
        status_code: 200
      register: salud
      until: salud.status == 200
      retries: 30
      delay: 10
      delegate_to: localhost

- name: Switchover y actualización del antiguo primario
  hosts: erp_primary
  become: true
  serial: 1
  any_errors_fatal: true
  tasks:
    - name: Confirmación del operador
      ansible.builtin.pause:
        prompt: "Réplicas actualizadas. ¿Switchover de {{ inventory_hostname }} y actualización? (Intro para continuar, Ctrl-C para abortar)"

    - name: Switchover a una réplica sana
      ansible.builtin.command: >
        patronictl -c /etc/patroni/patroni.yml switchover {{ patroni_scope }}
        --leader {{ inventory_hostname_short }} --force
      run_once: true

    - name: Actualizar paquetes en el antiguo primario (ahora réplica)
      ansible.builtin.dnf:
        name: ["postgresql17-server", "postgresql17-contrib", "postgresql17-libs"]
        state: latest
      register: paquetes

    - name: Reiniciar el nodo a través de Patroni
      ansible.builtin.command: patronictl -c /etc/patroni/patroni.yml restart {{ patroni_scope }} {{ inventory_hostname_short }} --force
      when: paquetes is changed

    - name: Esperar a que vuelva como réplica sana
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:8008/replica?lag=16MB"
      register: salud
      until: salud.status == 200
      retries: 30
      delay: 10
      delegate_to: localhost
```

**Qué representa:** un runbook de actualización menor convertido en playbook: roles descubiertos en ejecución, réplicas de una en una con verificación de salud y lag antes de continuar, confirmación humana, switchover planificado y actualización del antiguo primario como réplica. Cualquier fallo detiene la orquestación. (Las opciones de `patronictl` y los campos de la API varían entre versiones de Patroni; antes de la actualización deben leerse las notas de la versión menor por si requieren pasos adicionales.)

### 6.3 Cambio de parámetros vía Patroni con `block`/`rescue`

```yaml
- name: Ajustar parámetros dinámicos del clúster ERP
  hosts: erp_primary
  gather_facts: false
  tasks:
    - block:
        - name: Aplicar parámetros en la configuración dinámica
          ansible.builtin.uri:
            url: "https://{{ ansible_host }}:8008/config"
            method: PATCH
            body_format: json
            body:
              postgresql:
                parameters:
                  work_mem: "32MB"
                  autovacuum_vacuum_cost_limit: 2000
            url_username: "{{ patroni_api_user }}"
            url_password: "{{ patroni_api_password }}"
            force_basic_auth: true
            ca_path: /etc/dba/ca.pem
          delegate_to: localhost
          no_log: true

        - name: Verificar que no hay reinicio pendiente inesperado
          community.postgresql.postgresql_query:
            db: postgres
            query: SELECT name FROM pg_settings WHERE pending_restart
          become: true
          become_user: postgres
          register: pendientes
          changed_when: false
          failed_when: pendientes.rowcount > 0
      rescue:
        - name: Notificar el fallo
          ansible.builtin.debug:
            msg: "Fallo al aplicar parámetros en {{ patroni_scope }}: revisar y notificar a la guardia"
```

**Qué representa:** los parámetros se cambian donde corresponde (configuración dinámica de Patroni, aplicada a todos los nodos), las credenciales no se muestran (`no_log`) y el resultado se verifica; ante un fallo, la sección `rescue` informa en lugar de dejar el error sin tratar.

### 6.4 Consulta del estado de Oracle con `command`

```yaml
- name: Rol y estado de las bases de datos Oracle
  hosts: oracle
  become: true
  become_user: oracle
  tasks:
    - name: Consultar V$DATABASE
      ansible.builtin.shell: |
        sqlplus -s -L / as sysdba <<'SQL'
        WHENEVER SQLERROR EXIT SQL.SQLCODE
        SET HEADING OFF FEEDBACK OFF PAGESIZE 0
        SELECT database_role || '|' || open_mode FROM v$database;
        EXIT
        SQL
      environment:
        ORACLE_HOME: "{{ oracle_home }}"
        ORACLE_SID: "{{ oracle_sid }}"
        PATH: "{{ oracle_home }}/bin:/usr/bin:/bin"
      register: estado
      changed_when: false

    - name: Mostrar el estado
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }}: {{ estado.stdout | trim }}"
```

**Qué representa:** una consulta a Oracle desde Ansible con entorno explícito, salida limpia, fallo ante errores SQL y sin marcar cambios (`changed_when: false`).

---

## 7. Comparación entre motores (orquestación con playbooks)

| Operación | PostgreSQL (Patroni) | Oracle |
|---|---|---|
| Rol del nodo | API de Patroni, `pg_is_in_recovery()` | `V$DATABASE.DATABASE_ROLE`, `dgmgrl` |
| Cambio de parámetros | Configuración dinámica de Patroni | `ALTER SYSTEM ... SCOPE=...` (idempotencia manual) |
| Reinicio controlado | `patronictl restart` | `srvctl stop/start instance` (RAC), `shutdown`/`startup` |
| Switchover | `patronictl switchover` / API | `dgmgrl switchover to ...` |
| Actualización menor / RU | Paquetes + reinicio nodo a nodo | OPatch / imágenes *gold* + `datapatch`; rolling en RAC/Data Guard |
| Módulos | `community.postgresql` | `command`/`shell` + roles |

---

## 8. Enfoque profesional DBA

- **Playbooks idempotentes** para la configuración; `creates`, `changed_when`, comprobaciones previas en tareas con comandos.
- **Handlers** para recargas; **reinicios planificados**, no automáticos.
- **Orquestación segura**: roles descubiertos en ejecución, `serial: 1`, verificación de salud y lag, switchover antes de tocar el primario, `any_errors_fatal`, confirmación en producción.
- **`block`/`rescue`/`always`** para tratar errores y garantizar restauraciones de estado.
- **Respetar a los gestores de HA**: parámetros vía Patroni; switchover con sus herramientas.
- **Revisar** con `--syntax-check`, `ansible-lint`, `--list-hosts`, `--check --diff`, preproducción y PR.
- **Proteger secretos** (`no_log`, Vault).

---

## 9. Consideraciones técnicas

- **`state: latest`** instala lo último disponible en el repositorio: para control estricto de versiones, fijar la versión exacta.
- **Los handlers** se ejecutan al final de la sección: si la play falla antes, no se ejecutan (salvo `--force-handlers`).
- **`ignore_errors`** puede ocultar fallos graves.
- **`serial`** afecta también a los handlers y a `run_once` (se evalúan por lote).
- **El modo comprobación** no ejecuta `command`/`shell` y puede dar resultados incompletos en tareas dependientes.
- **Las API y comandos** de Patroni y Oracle cambian entre versiones: probar los playbooks en preproducción.

---

## 10. Resumen conceptual

- Un **playbook** agrupa **plays** que aplican **tareas** a **hosts**, con **handlers**, **variables**, **roles** y control de ejecución.
- Tareas: módulo + `when`, `loop`, `register`, `notify`, `changed_when`/`failed_when`, `tags`, `delegate_to`, `until`, `no_log`.
- **Plantillas Jinja2** para archivos de configuración; **handlers** para recargas.
- **Orquestación**: `serial`, `max_fail_percentage`, `any_errors_fatal`, `run_once`, `wait_for`/`until`, `pause`, `block`/`rescue`/`always`.
- Para el DBA: configuración idempotente y **runbooks ejecutables** (actualizaciones *rolling* con verificación, switchover, parámetros vía Patroni, consultas a Oracle con entorno explícito).

---

## 11. Referencias y documentación

- [Ansible — Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)
- [Ansible — Handlers: running operations on change](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)
- [Ansible — Controlling playbook execution: strategies and more (serial, throttle)](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html)
- [Ansible — Error handling in playbooks (blocks, any_errors_fatal)](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_error_handling.html)
- [Ansible — Templating (Jinja2)](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_templating.html)
- [community.postgresql collection](https://docs.ansible.com/ansible/latest/collections/community/postgresql/index.html)
- [Patroni — patronictl](https://patroni.readthedocs.io/en/latest/patronictl.html)
- [Patroni — Dynamic configuration settings](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)

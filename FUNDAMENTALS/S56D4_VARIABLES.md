# Semana 56 · Día 4 — Automatización e infraestructura como código: Variables

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Variables en Ansible: definición, precedencia, facts, plantillas y secretos aplicados a bases de datos
> **Tecnologías:** ansible-core 2.15+; Jinja2; Ansible Vault; plugins de búsqueda (`lookup`) para gestores de secretos (por ejemplo, `community.hashi_vault`). El comportamiento detallado puede variar entre versiones.

---

## 1. Introducción

### 1.1 Definición

Las **variables** en Ansible son valores con nombre que **parametrizan** inventarios, playbooks, roles y plantillas: versiones de software, rutas, parámetros de PostgreSQL u Oracle, nombres de clústeres, usuarios, umbrales, contraseñas (cifradas). Permiten que **el mismo código** produzca configuraciones distintas según el entorno, el grupo o el host. Ansible también genera variables automáticamente: los **facts** (información del sistema) y las **variables mágicas** (información del inventario y de la ejecución).

### 1.2 Propósito

- **Separar código y datos**: los playbooks y roles describen *cómo*; las variables, *con qué valores*.
- **Reutilizar**: un rol de PostgreSQL sirve para desarrollo y producción cambiando variables.
- **Adaptar** la configuración al hardware (memoria, CPU) mediante facts.
- **Proteger secretos** con Vault o gestores externos.

### 1.3 Importancia y contexto

En un proyecto Ansible maduro, la mayoría de los cambios de configuración de la plataforma son **cambios de variables** (subir `work_mem` en un clúster, cambiar la retención de pgBackRest en producción). Entender **dónde** se define una variable y **qué valor gana** cuando se define en varios sitios (precedencia) es esencial para evitar sorpresas. Esta lección conecta los inventarios (día 2) y los playbooks (día 3) con los roles (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de valores

| Tipo | YAML | Uso |
|---|---|---|
| Cadena | `pg_version: "17"` | Nombres, versiones, rutas |
| Número | `pg_max_connections: 400` | Parámetros numéricos |
| Booleano | `pg_ssl: true` | Activación de funciones |
| Lista | `pg_extensiones: [pg_stat_statements, pgaudit]` | Colecciones |
| Diccionario | `pg_parametros: {work_mem: 32MB, maintenance_work_mem: 2GB}` | Estructuras |
| Lista de diccionarios | `pg_usuarios: [{nombre: app, rol: app_rw}]` | Objetos complejos |

Cuidado con los tipos en YAML: `yes`/`no`/`on`/`off` se interpretan como booleanos; `017` puede interpretarse de forma inesperada; las versiones deben entrecomillarse (`"17.10"` no es lo mismo que `17.1`).

### 2.2 Dónde se definen

| Ubicación | Alcance típico |
|---|---|
| `defaults/main.yml` de un rol | Valores por defecto del rol (los más fáciles de sobrescribir) |
| Inventario: `group_vars/`, `host_vars/` | Por grupo y por host |
| Play: `vars`, `vars_files`, `vars_prompt` | Para una play |
| `vars/main.yml` de un rol | Constantes internas del rol (difíciles de sobrescribir) |
| Tarea / bloque: `vars` | Locales |
| `register` | Resultado de una tarea |
| `set_fact` | Valor calculado durante la ejecución |
| `include_vars` | Carga dinámica desde archivos |
| Línea de comandos: `-e` / `--extra-vars` | Máxima prioridad |
| Facts (`ansible_facts`) | Descubiertos en cada host |

### 2.3 Facts

Al comienzo de cada play (`gather_facts: true`, por defecto), Ansible ejecuta el módulo `setup` y recoge información de cada host:

| Fact | Ejemplo |
|---|---|
| `ansible_facts['distribution']`, `['distribution_major_version']` | `RedHat`, `9` |
| `ansible_facts['memtotal_mb']` | `257652` |
| `ansible_facts['processor_vcpus']` | `32` |
| `ansible_facts['mounts']` | Puntos de montaje con tamaño y espacio libre |
| `ansible_facts['default_ipv4']['address']` | IP principal |
| `ansible_facts['hostname']`, `['fqdn']` | Nombres |
| `ansible_facts['selinux']` | Estado de SELinux |

- `gather_subset` limita qué se recoge (más rápido).
- Los **facts personalizados** (`/etc/ansible/facts.d/*.fact`) permiten publicar datos propios de cada servidor (por ejemplo, la versión de configuración aplicada).
- La **caché de facts** (`fact_caching`) evita recogerlos en cada ejecución.

### 2.4 Variables mágicas

| Variable | Contenido |
|---|---|
| `inventory_hostname` / `inventory_hostname_short` | Nombre del host en el inventario |
| `group_names` | Grupos a los que pertenece el host actual |
| `groups` | Todos los grupos y sus hosts (`groups['pg_erp']`) |
| `hostvars` | Variables de cualquier host (`hostvars['db01.example.com']['ansible_host']`) |
| `play_hosts` / `ansible_play_hosts` | Hosts activos en la play |
| `ansible_check_mode` | Si se ejecuta en modo comprobación |
| `role_path` | Ruta del rol en ejecución |

`hostvars` y `groups` permiten generar configuraciones que dependen de **otros** hosts: la lista de miembros de etcd en `patroni.yml`, los servidores de backend de HAProxy, las reglas de replicación de `pg_hba.conf`.

---

## 3. Arquitectura: precedencia

### 3.1 Orden de precedencia (de menor a mayor)

```text
 1. Valores de la línea de comandos (p. ej. -u usuario)            ← menor
 2. Defaults de roles (defaults/main.yml)
 3. Variables de grupo del archivo de inventario
 4. group_vars/all del inventario
 5. group_vars/all del playbook
 6. group_vars/<grupo> del inventario
 7. group_vars/<grupo> del playbook
 8. Variables de host del archivo de inventario
 9. host_vars/<host> del inventario
10. host_vars/<host> del playbook
11. Facts del host / set_fact en caché
12. vars de la play
13. vars_prompt de la play
14. vars_files de la play
15. vars de roles (vars/main.yml)
16. vars de bloque
17. vars de tarea
18. include_vars
19. set_fact / register
20. Parámetros de rol (roles: - role: x, vars) e include_role
21. Parámetros de include
22. Extra vars (-e)                                                ← mayor (siempre gana)
```

Entre grupos del mismo nivel, los grupos **hijos** prevalecen sobre los **padres**; a igual profundidad, el orden alfabético (o `ansible_group_priority`) decide.

### 3.2 Convenciones para no perderse

| Convención | Motivo |
|---|---|
| **Valores por defecto razonables en `defaults/`** del rol | Fácil de sobrescribir desde el inventario |
| **Personalización en el inventario** (`group_vars`/`host_vars`) | Un único lugar para los valores de cada entorno, grupo y host |
| **`vars/` del rol solo para constantes internas** | Evita que el inventario "no consiga" sobrescribir un valor |
| **`-e` solo para valores puntuales de ejecución** (versión destino, confirmación) | Gana siempre: usarlo para configuración permanente oculta la verdad del repositorio |
| **Prefijos por rol** (`pg_`, `patroni_`, `pgbackrest_`, `oracle_`) | Evita colisiones de nombres |
| **No definir la misma variable en muchos niveles** | Menos sorpresas |

### 3.3 Jerarquía típica de variables de una plataforma

```text
roles/postgresql/defaults/main.yml      pg_max_connections: 100            (valor genérico)
inventarios/produccion/group_vars/all   pg_ssl: true                       (todo producción)
inventarios/produccion/group_vars/postgresql.yml
                                        pg_version: "17"
inventarios/produccion/group_vars/pg_erp.yml
                                        pg_max_connections: 400            (clúster ERP)
inventarios/produccion/host_vars/db03   pg_parametros_extra: {...}         (excepción documentada)
```

---

## 4. Funcionamiento interno

### 4.1 Evaluación perezosa y plantillas

- Las variables se evalúan con **Jinja2** en el momento de usarse (evaluación perezosa): una variable puede referenciar otras (`pg_data: "/var/lib/pgsql/{{ pg_version }}/data"`).
- Toda expresión `{{ ... }}` en YAML debe ir **entre comillas** si empieza la cadena.
- Los valores resultantes de plantillas son **cadenas** salvo que Ansible detecte otro tipo; usar filtros `| int`, `| bool` para comparaciones numéricas y booleanas.

### 4.2 Filtros útiles

| Filtro | Ejemplo | Resultado |
|---|---|---|
| `default` | `{{ pg_port \| default(5432) }}` | Valor por defecto si no existe |
| `mandatory` | `{{ patroni_scope \| mandatory }}` | Error si no está definida |
| `int`, `float`, `bool` | `{{ (memtotal_mb \| int) // 4 }}` | Conversión de tipo |
| `dict2items`, `items2dict` | Recorrer diccionarios en bucles | — |
| `combine` | `{{ pg_param_base \| combine(pg_param_cluster) }}` | Fusionar diccionarios (el segundo prevalece) |
| `selectattr`, `map`, `join` | `{{ groups['etcd'] \| map('extract', hostvars, 'ansible_host') \| join(',') }}` | Transformar listas |
| `to_nice_yaml`, `to_json` | Generar YAML/JSON | — |
| `regex_replace`, `regex_search` | Manipular cadenas | — |
| `password_hash` | Generar hashes de contraseñas | — |

### 4.3 Cálculo de parámetros a partir de facts

```yaml
pg_shared_buffers_mb: "{{ ((ansible_facts['memtotal_mb'] | int) * 0.25) | int }}"
pg_effective_cache_size_mb: "{{ ((ansible_facts['memtotal_mb'] | int) * 0.70) | int }}"
pg_max_worker_processes: "{{ [ansible_facts['processor_vcpus'] | int, 8] | max }}"
```

Las reglas de dimensionamiento (S39D2–D3) quedan codificadas una vez y se aplican a cada servidor según su hardware real. Conviene que sean **valores por defecto** sobrescribibles y que el resultado se revise (`--check --diff`).

### 4.4 Variables registradas

```yaml
- name: Versión del servidor
  community.postgresql.postgresql_query:
    query: SHOW server_version_num
  register: version
  changed_when: false

- name: Mostrar
  ansible.builtin.debug:
    msg: "Versión numérica: {{ version.query_result[0].server_version_num }}"
```

Cada módulo devuelve una estructura propia (`rc`, `stdout`, `stdout_lines`, `stderr`, `changed`, `failed`, datos específicos); la documentación del módulo describe sus valores de retorno.

---

## 5. Conceptos técnicos importantes

### 5.1 Secretos: Ansible Vault

| Operación | Comando |
|---|---|
| Crear un archivo cifrado | `ansible-vault create group_vars/produccion/vault.yml` |
| Editar | `ansible-vault edit ...` |
| Cifrar un valor individual | `ansible-vault encrypt_string 'valor' --name 'pg_replicador_password'` |
| Ejecutar | `ansible-playbook ... --vault-id prod@prompt` o con un archivo/script de contraseña |
| Varias identidades | `--vault-id dev@...`, `--vault-id prod@...` (claves distintas por entorno) |

Convención habitual: las variables secretas se definen cifradas con prefijo (`vault_pg_replicador_password`) en `vault.yml` y se referencian desde un archivo en claro (`pg_replicador_password: "{{ vault_pg_replicador_password }}"`), de modo que se ve **qué** variables existen sin ver sus valores.

### 5.2 Gestores de secretos externos

En lugar de (o además de) Vault, los secretos pueden obtenerse en ejecución de un gestor centralizado mediante *lookups* (HashiCorp Vault, CyberArk, gestores de las nubes):

```yaml
pg_replicador_password: "{{ lookup('community.hashi_vault.hashi_vault', 'secret=kv/data/pg-erp:replicador') }}"
```

Ventajas: rotación centralizada, auditoría de accesos, sin secretos en el repositorio (ni siquiera cifrados).

### 5.3 Evitar fugas de secretos

| Riesgo | Medida |
|---|---|
| La salida muestra parámetros de la tarea | `no_log: true` en tareas con secretos |
| `-v`/`-vvv` muestran valores | Revisar qué se registra; `no_log` lo impide también en modo detallado |
| Plantillas con contraseñas en archivos legibles | Permisos `0600`, propietario correcto |
| Secretos en `-e` (historial del shell, registros de CI) | Usar Vault/gestor; no pasarlos en la línea de comandos |
| `debug` de variables completas | No depurar estructuras que contienen secretos |

### 5.4 Validación de variables

- `assert` al principio del playbook o rol: comprobar que las variables obligatorias existen y tienen valores válidos.
- `meta/argument_specs.yml` en los roles (día 5): especificación formal de los argumentos (tipo, obligatorios, valores permitidos) que Ansible valida automáticamente.

```yaml
- name: Validar variables
  ansible.builtin.assert:
    that:
      - pg_version in ["16", "17"]
      - pg_max_connections | int <= 2000
      - patroni_scope is match('^[a-z0-9-]+$')
    fail_msg: "Variables de PostgreSQL no válidas para {{ inventory_hostname }}"
```

---

## 6. Ejemplos ilustrativos

### 6.1 Variables de un clúster en el inventario

```yaml
# inventarios/produccion/group_vars/pg_erp/main.yml
patroni_scope: pg-erp
pg_version: "17"
pg_port: 5432
pg_parametros:
  max_connections: 400
  work_mem: 32MB
  maintenance_work_mem: 2GB
  wal_level: replica
  max_wal_senders: 10
  max_replication_slots: 10
  max_slot_wal_keep_size: 100GB
  archive_mode: "on"
  archive_command: "pgbackrest --stanza=pg-erp archive-push %p"
pg_replicador_usuario: replicador
pg_replicador_password: "{{ vault_pg_replicador_password }}"
pgbackrest_stanza: pg-erp
pgbackrest_retencion_full: 4
```

```yaml
# inventarios/produccion/group_vars/pg_erp/vault.yml (cifrado con ansible-vault; contenido en claro mostrado solo como ejemplo)
vault_pg_replicador_password: "..."
vault_patroni_api_password: "..."
```

**Qué representa:** toda la configuración específica del clúster en un único lugar, legible y revisable en PR, con los secretos separados y cifrados.

### 6.2 Plantilla de `patroni.yml` con variables de otros hosts

```jinja
# roles/patroni/templates/patroni.yml.j2
# {{ ansible_managed }}
scope: {{ patroni_scope }}
name: {{ inventory_hostname_short }}

restapi:
  listen: 0.0.0.0:8008
  connect_address: {{ ansible_host }}:8008
  authentication:
    username: {{ patroni_api_usuario }}
    password: {{ patroni_api_password }}

etcd3:
  hosts: {{ groups['etcd'] | map('extract', hostvars, 'ansible_host') | map('regex_replace', '$', ':2379') | join(',') }}

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      parameters:
{% for k, v in pg_parametros.items() %}
        {{ k }}: {{ v | to_json }}
{% endfor %}

postgresql:
  listen: 0.0.0.0:{{ pg_port }}
  connect_address: {{ ansible_host }}:{{ pg_port }}
  data_dir: /var/lib/pgsql/{{ pg_version }}/data
  bin_dir: /usr/pgsql-{{ pg_version }}/bin
  authentication:
    replication:
      username: {{ pg_replicador_usuario }}
      password: {{ pg_replicador_password }}
  pg_hba:
{% for h in groups['pg_erp'] %}
    - hostssl replication {{ pg_replicador_usuario }} {{ hostvars[h]['ansible_host'] }}/32 scram-sha-256
{% endfor %}
```

**Qué representa:** la lista de miembros de etcd y las reglas de replicación se **generan** a partir del inventario (`groups`, `hostvars`): añadir un nodo al inventario actualiza automáticamente la configuración de todos. (Los parámetros de `bootstrap.dcs` solo se aplican al crear el clúster; después, la configuración dinámica se cambia vía API/`patronictl`, día 3. El archivo resultante contiene contraseñas: se despliega con permisos `0600`.)

### 6.3 Fusión de parámetros base y específicos

```yaml
# roles/postgresql/defaults/main.yml
pg_parametros_base:
  shared_buffers: "{{ ((ansible_facts['memtotal_mb'] | int) * 0.25) | int }}MB"
  effective_cache_size: "{{ ((ansible_facts['memtotal_mb'] | int) * 0.70) | int }}MB"
  log_line_prefix: "%m [%p] %q%u@%d app=%a "
  log_min_duration_statement: 1000
pg_parametros: {}

# Resultado efectivo (en la tarea o plantilla):
# {{ pg_parametros_base | combine(pg_parametros) }}
```

**Qué representa:** el rol aporta una base razonable calculada con facts; el inventario añade o sobrescribe solo lo necesario (`combine`: el segundo diccionario prevalece). Así, las excepciones son explícitas y pequeñas.

### 6.4 Variables de Oracle por base de datos

```yaml
# inventarios/produccion/host_vars/dbora01.example.com.yml
oracle_home: /u01/app/oracle/product/19.0.0/dbhome_1
oracle_bases:
  - sid: FACT
    sga_target: 24G
    pga_aggregate_target: 8G
    servicios: [fact_rw, fact_ro]
  - sid: RRHH
    sga_target: 8G
    pga_aggregate_target: 2G
    servicios: [rrhh_rw]
```

```yaml
- name: Comprobar sga_target de cada base de datos
  ansible.builtin.shell: |
    sqlplus -s -L / as sysdba <<'SQL'
    WHENEVER SQLERROR EXIT SQL.SQLCODE
    SET HEADING OFF FEEDBACK OFF PAGESIZE 0
    SELECT value FROM v$parameter WHERE name = 'sga_target';
    EXIT
    SQL
  environment:
    ORACLE_HOME: "{{ oracle_home }}"
    ORACLE_SID: "{{ item.sid }}"
    PATH: "{{ oracle_home }}/bin:/usr/bin:/bin"
  loop: "{{ oracle_bases }}"
  loop_control:
    label: "{{ item.sid }}"
  register: sga
  changed_when: false
  become: true
  become_user: oracle
```

**Qué representa:** varias bases de datos de un mismo servidor modeladas como una lista de diccionarios; el bucle aplica la tarea a cada una con su entorno (`label` evita mostrar el diccionario completo en la salida).

### 6.5 Depurar el valor efectivo de una variable

```bash
ansible-inventory -i inventarios/produccion --host db03.example.com | jq '.pg_parametros'
ansible -i inventarios/produccion db03.example.com -m ansible.builtin.debug -a "var=pg_parametros"
```

**Qué representa:** antes de ejecutar, se comprueba el valor final que tendrá la variable tras aplicar la precedencia (incluidas las excepciones de `host_vars`).

---

## 7. Variables en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Parámetros | Diccionario `pg_parametros` → plantilla / Patroni / `postgresql_set` | Lista/diccionario por `ORACLE_SID` → scripts `ALTER SYSTEM` idempotentes |
| Dimensionamiento con facts | `shared_buffers`, `effective_cache_size`, `max_worker_processes` | `sga_target`, `pga_aggregate_target`, huge pages |
| Secretos | Contraseñas de replicación, superusuario, API de Patroni, repositorio de pgBackRest | Contraseñas de SYS/SYSTEM, wallets, Broker |
| Relaciones entre hosts | etcd, réplicas, HAProxy, PgBouncer (`groups`, `hostvars`) | Nodos RAC, primaria/standby (`tnsnames`, Broker) |

---

## 8. Enfoque profesional DBA

- **Separar código y datos**: roles genéricos, configuración en el inventario.
- **Respetar la precedencia con convenciones**: `defaults` en roles, personalización en `group_vars`/`host_vars`, `-e` solo para ejecución puntual.
- **Prefijos** por rol y nombres descriptivos.
- **Calcular parámetros con facts** como valores por defecto sobrescribibles.
- **Generar configuraciones relacionadas** con `groups` y `hostvars` (etcd, réplicas, balanceadores).
- **Secretos** con Vault (separados y con prefijo) o gestor externo; `no_log`; permisos restrictivos.
- **Validar variables** (`assert`, `argument_specs`) y comprobar valores efectivos antes de ejecutar.

---

## 9. Consideraciones técnicas

- **La precedencia** tiene 22 niveles: definir la misma variable en muchos lugares produce resultados inesperados.
- **`-e` siempre gana**: puede ocultar la configuración del repositorio.
- **Las expresiones Jinja2** producen cadenas: convertir tipos al comparar.
- **YAML** interpreta `yes`/`no`/`on`/`off` como booleanos (relevante en parámetros como `archive_mode: "on"`).
- **Los facts** requieren `gather_facts` (o caché) y aumentan el tiempo de ejecución.
- **Los secretos** pueden filtrarse por la salida, el modo detallado o los archivos generados.
- **`vars/` del rol** tiene más prioridad que el inventario: no usarlo para valores personalizables.

---

## 10. Resumen conceptual

- Las **variables** parametrizan inventarios, playbooks, roles y plantillas; separan **código** y **datos**.
- Fuentes: **defaults** de roles, **inventario** (`group_vars`, `host_vars`), **play**, **vars** de roles, **tarea**, **register**, **set_fact**, **extra vars**; **facts** y **variables mágicas** (`hostvars`, `groups`, `inventory_hostname`).
- **Precedencia**: de los defaults de roles (menor) a `-e` (mayor); convenciones claras para evitar sorpresas.
- **Jinja2** y filtros (`default`, `combine`, `map`, `int`...) para calcular y componer valores.
- **Secretos**: **Ansible Vault**, gestores externos, `no_log`, permisos.
- **Validación**: `assert`, `argument_specs`, comprobación de valores efectivos.

---

## 11. Referencias y documentación

- [Ansible — Using variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html)
- [Ansible — Variable precedence](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence)
- [Ansible — Discovering variables: facts and magic variables](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_vars_facts.html)
- [Ansible — Using filters to manipulate data](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_filters.html)
- [Ansible — Protecting sensitive data with Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [community.hashi_vault collection](https://docs.ansible.com/ansible/latest/collections/community/hashi_vault/index.html)
- [Patroni — YAML Configuration Settings](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)

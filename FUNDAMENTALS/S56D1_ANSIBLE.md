# Semana 56 · Día 1 — Automatización e infraestructura como código: Ansible

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Ansible: fundamentos y arquitectura para la automatización de servidores de bases de datos
> **Tecnologías:** ansible-core 2.15+ (o el paquete `ansible` con colecciones incluidas); colecciones `ansible.builtin`, `ansible.posix`, `community.general`, `community.postgresql`. Los nombres y opciones de los módulos pueden variar entre versiones.

---

## 1. Introducción

### 1.1 Definición

**Ansible** es una herramienta de **automatización y gestión de configuración** de código abierto que permite describir, en archivos **YAML**, el **estado deseado** de un conjunto de servidores (paquetes instalados, archivos de configuración, servicios, usuarios, bases de datos) y aplicarlo de forma **repetible** desde un **nodo de control**, conectándose a los servidores por **SSH** (o WinRM) **sin instalar agentes**.

### 1.2 Propósito

Para el DBA, Ansible permite:

- **Instalar** PostgreSQL, Patroni, etcd, pgBackRest, PgBouncer, HAProxy o los prerrequisitos de Oracle de forma idéntica en todos los servidores.
- **Desplegar configuración** versionada (semana 55): `postgresql.conf`, `pg_hba.conf`, `patroni.yml`, `pgbackrest.conf`, unidades systemd y timers (S53D5), scripts y herramientas (S53–S54).
- **Orquestar operaciones** en varios servidores con orden y control: actualizaciones menores en *rolling*, reinicios coordinados, comprobaciones masivas.
- **Detectar desviaciones** entre el estado real y el definido (modo comprobación).
- **Eliminar el trabajo manual** servidor a servidor y sus errores.

### 1.3 Importancia y contexto

Es la última semana del Mes 13 y aplica todo lo anterior: los scripts (S53), las herramientas Python (S54) y la configuración versionada en Git (S55) se **despliegan** con Ansible. Esta semana cubre Ansible (hoy), inventarios (día 2), playbooks (día 3), variables (día 4) y roles (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Conceptos principales

| Concepto | Descripción |
|---|---|
| **Nodo de control** | Máquina donde está instalado Ansible y desde la que se ejecuta (Linux/macOS; en Windows mediante WSL) |
| **Nodos gestionados** | Servidores administrados; solo requieren SSH y Python |
| **Inventario** | Lista de nodos gestionados y sus grupos (día 2) |
| **Módulo** | Unidad de trabajo reutilizable (instalar un paquete, copiar una plantilla, gestionar un servicio, crear un usuario de PostgreSQL) |
| **Tarea** | Invocación de un módulo con unos parámetros |
| **Playbook** | Archivo YAML con una o varias *plays*: qué tareas aplicar a qué hosts (día 3) |
| **Variables** | Valores que parametrizan las tareas (día 4) |
| **Rol** | Paquete reutilizable de tareas, plantillas, variables y handlers (día 5) |
| **Colección** | Distribución de módulos, roles y plugins (por ejemplo, `community.postgresql`) |
| **Handler** | Tarea que solo se ejecuta si otra la notifica (por ejemplo, recargar PostgreSQL tras cambiar su configuración) |
| **Facts** | Información recogida automáticamente de cada nodo (sistema operativo, memoria, CPU, discos, red) |

### 2.2 Declarativo e idempotente

| Enfoque imperativo (script) | Enfoque declarativo (Ansible) |
|---|---|
| "Ejecuta `dnf install postgresql17-server`" | "El paquete `postgresql17-server` debe estar **presente**" |
| "Añade esta línea a `pg_hba.conf`" | "Esta regla debe **existir** en `pg_hba.conf`" |
| Repetirlo puede duplicar o fallar | Repetirlo no cambia nada si el estado ya es el deseado |

**Idempotencia**: aplicar un playbook varias veces produce el mismo resultado; la segunda ejecución debe informar de **0 cambios**. Los módulos de Ansible comprueban el estado antes de actuar e informan si hubo cambio (`changed`) o no (`ok`).

### 2.3 Resultados de una tarea

| Estado | Significado |
|---|---|
| `ok` | El estado ya era el deseado; no se cambió nada |
| `changed` | Se realizó un cambio |
| `failed` | La tarea falló (por defecto, se detiene la ejecución en ese host) |
| `skipped` | No se ejecutó (condición no cumplida) |
| `unreachable` | No se pudo conectar con el host |

### 2.4 Ansible frente a otras opciones

| Herramienta | Modelo | Comentario |
|---|---|---|
| **Ansible** | Sin agente, *push* por SSH, YAML | Curva de aprendizaje baja; muy usado para bases de datos y operaciones |
| Puppet / Chef | Agente, *pull*, DSL propio | Convergencia continua; más infraestructura |
| Salt | Agente (o SSH), *push/pull* | Rápido a gran escala |
| Terraform | Declarativo para **infraestructura** (VM, redes, servicios cloud) | Complementario: Terraform crea los servidores, Ansible los configura |
| Scripts Bash | Imperativo | Sin idempotencia ni gestión de estado integradas |

---

## 3. Arquitectura

### 3.1 Esquema de funcionamiento

```text
 Nodo de control (Ansible + playbooks/roles en Git)
   │  1. Lee inventario, variables y playbook
   │  2. Para cada tarea y host: genera el código del módulo
   │  3. Lo envía por SSH, lo ejecuta con Python remoto, recoge el resultado JSON
   │  4. Elimina los archivos temporales
   ▼
 ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
 │ db01 (PG)    │  │ db02 (PG)    │  │ dbora01      │   ← sin agente: SSH + Python
 └──────────────┘  └──────────────┘  └──────────────┘
```

- Las tareas se ejecutan **en paralelo** en varios hosts (`forks`, 5 por defecto) y **en orden** dentro de cada host.
- Estrategias: `linear` (por defecto: cada tarea en todos los hosts antes de pasar a la siguiente), `free` (cada host avanza a su ritmo).
- **Privilegios**: se conecta con un usuario y escala con **`become`** (sudo) a `root` o a otro usuario (`postgres`, `oracle`).

### 3.2 Estructura de un proyecto Ansible

```text
ansible-dba/
├── ansible.cfg
├── inventarios/
│   ├── produccion/
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   └── host_vars/
│   └── pruebas/
├── playbooks/
│   ├── postgresql_instalar.yml
│   ├── postgresql_configurar.yml
│   └── postgresql_actualizar_menor.yml
├── roles/
│   ├── postgresql/
│   ├── patroni/
│   └── pgbackrest/
├── collections/requirements.yml
└── README.md
```

### 3.3 Configuración (`ansible.cfg`)

```ini
[defaults]
inventory          = inventarios/pruebas/hosts.yml
remote_user        = ansible
forks              = 10
host_key_checking  = True
retry_files_enabled = False
stdout_callback    = yaml
roles_path         = roles
collections_path   = collections

[privilege_escalation]
become        = False
become_method = sudo

[ssh_connection]
pipelining = True
```

El orden de búsqueda de `ansible.cfg` es: variable `ANSIBLE_CONFIG`, directorio actual, `~/.ansible.cfg`, `/etc/ansible/ansible.cfg`. Por defecto se apunta al inventario de **pruebas**, de modo que actuar sobre producción requiera indicarlo explícitamente (`-i inventarios/produccion`).

### 3.4 Colecciones útiles para el DBA

| Colección | Contenido |
|---|---|
| `ansible.builtin` | Módulos base: `package`, `dnf`, `apt`, `template`, `copy`, `file`, `lineinfile`, `service`, `systemd_service`, `user`, `command`, `shell`, `uri`, `wait_for` |
| `ansible.posix` | `mount`, `sysctl`, `authorized_key`, `selinux`, `firewalld` |
| `community.general` | Gran variedad de módulos (incluidos algunos de sistema y de terceros) |
| `community.postgresql` | `postgresql_db`, `postgresql_user`, `postgresql_privs`, `postgresql_set`, `postgresql_pg_hba`, `postgresql_query`, `postgresql_ext`, `postgresql_slot`, `postgresql_info`... |
| Oracle | No existe una colección oficial equivalente para la base de datos; se usan roles de la comunidad (por ejemplo, *ansible-oracle*) o módulos `command`/`shell` con `sqlplus`/`dbca`; `oracle.oci` para Oracle Cloud |

---

## 4. Funcionamiento interno

### 4.1 Ejecución de un módulo

1. Ansible combina el código del módulo con los argumentos de la tarea.
2. Lo transfiere al nodo (o lo envía por la tubería SSH con `pipelining`).
3. Lo ejecuta con el intérprete de Python remoto (detectado automáticamente o fijado con `ansible_python_interpreter`).
4. El módulo comprueba el estado actual, actúa si es necesario y devuelve un JSON (`changed`, `failed`, datos).
5. Ansible registra el resultado y continúa.

### 4.2 Modo comprobación y diferencias

| Opción | Efecto |
|---|---|
| `--check` | Simula: los módulos que lo soportan informan de lo que **cambiarían** sin hacerlo |
| `--diff` | Muestra las diferencias en archivos y plantillas |
| `--check --diff` | Revisión previa de un cambio de configuración (equivalente al modo simulación de S52D4) y **detección de desviaciones** |

Los módulos `command`/`shell` no pueden saber qué harían: en modo comprobación se omiten (salvo que se indique lo contrario).

### 4.3 `command` y `shell`: el último recurso

| Aspecto | Módulos específicos | `command` / `shell` |
|---|---|---|
| Idempotencia | Integrada | Hay que construirla (`creates`, `removes`, `changed_when`, comprobaciones previas) |
| Modo comprobación | Soportado | No |
| Informe de cambios | Preciso | Siempre `changed` salvo que se indique |
| Seguridad | Parámetros estructurados | `shell` expande variables y metacaracteres: riesgo de inyección |

Usar módulos específicos siempre que existan; `command` antes que `shell`; y controlar `changed_when`/`failed_when`.

### 4.4 Comandos ad hoc

```bash
ansible postgresql -m ansible.builtin.ping
ansible postgresql -m ansible.builtin.command -a "df -h /var/lib/pgsql"
ansible postgresql -b -m ansible.builtin.service -a "name=patroni state=started"
ansible postgresql -m ansible.builtin.setup -a "filter=ansible_memtotal_mb"
```

Útiles para consultas rápidas y operaciones puntuales; lo repetible debe ir en playbooks versionados.

---

## 5. Conceptos técnicos importantes

### 5.1 Seguridad

| Aspecto | Práctica |
|---|---|
| Autenticación SSH | Claves (no contraseñas), usuario dedicado `ansible`, `host_key_checking` activado |
| Escalado de privilegios | `sudo` con reglas acotadas cuando sea posible; `become_user: postgres` para tareas de base de datos |
| Secretos | **Ansible Vault** o gestor de secretos externo (día 4); `no_log: true` en tareas con contraseñas |
| Nodo de control | Acceso restringido; es una pieza crítica (puede cambiar todos los servidores) |
| Ejecución en producción | Desde CI/CD o AWX/Automation Platform con aprobación y registro, no desde el portátil de alguien |

### 5.2 AWX / Ansible Automation Platform

Interfaz web y API sobre Ansible: inventarios, credenciales protegidas, plantillas de trabajo, programación, permisos por rol, **registro de todas las ejecuciones** y aprobaciones. Permite ofrecer operaciones DBA como autoservicio controlado (relacionado con la API de administración, S54D5).

### 5.3 Ansible y las bases de datos: límites

- Ansible es excelente para **configurar servidores** y **orquestar**; no sustituye a las herramientas de **migraciones de esquema** (S55D4) ni a los gestores de **alta disponibilidad** (Patroni, Data Guard Broker), que toman decisiones en tiempo real.
- Ansible **no debe competir** con Patroni: si Patroni gestiona la configuración de PostgreSQL (sección `postgresql.parameters` o configuración dinámica), Ansible debe configurar **Patroni**, no editar `postgresql.conf` directamente.
- Las operaciones peligrosas (reinicializar una réplica, promover) se automatizan con salvaguardas (comprobación de rol, confirmación, `serial`, día 3).

### 5.4 Calidad

| Herramienta | Uso |
|---|---|
| `ansible-lint` | Buenas prácticas y errores comunes |
| `yamllint` | Sintaxis y estilo YAML |
| `ansible-playbook --syntax-check` | Sintaxis del playbook |
| **Molecule** | Pruebas de roles en contenedores o VM (día 5) |
| `--check --diff` en preproducción | Revisión del efecto antes de producción |

---

## 6. Ejemplos ilustrativos

### 6.1 Primer playbook: instalar PostgreSQL desde el repositorio PGDG

```yaml
# playbooks/postgresql_instalar.yml
- name: Instalar PostgreSQL 17 en servidores RHEL/Oracle Linux
  hosts: postgresql
  become: true
  vars:
    pg_version: 17
  tasks:
    - name: Repositorio PGDG presente
      ansible.builtin.dnf:
        name: "https://download.postgresql.org/pub/repos/yum/reporpms/EL-{{ ansible_facts['distribution_major_version'] }}-x86_64/pgdg-redhat-repo-latest.noarch.rpm"
        state: present
        disable_gpg_check: false

    - name: Módulo postgresql de la distribución desactivado (EL8)
      ansible.builtin.command: dnf -qy module disable postgresql
      when: ansible_facts['distribution_major_version'] == '8'
      changed_when: false

    - name: Paquetes de PostgreSQL instalados
      ansible.builtin.dnf:
        name:
          - "postgresql{{ pg_version }}-server"
          - "postgresql{{ pg_version }}-contrib"
        state: present
```

**Qué representa:** la instalación descrita como estado deseado; ejecutarla de nuevo no reinstala nada. La URL del repositorio y los nombres de paquetes son los del repositorio PGDG para distribuciones tipo RHEL (pueden cambiar; la importación de la clave GPG debe gestionarse explícitamente según la política de la organización).

### 6.2 Ejecución con revisión previa

```bash
ansible-playbook -i inventarios/pruebas playbooks/postgresql_instalar.yml --check --diff
ansible-playbook -i inventarios/pruebas playbooks/postgresql_instalar.yml
ansible-playbook -i inventarios/pruebas playbooks/postgresql_instalar.yml   # segunda vez: changed=0
```

```text
PLAY RECAP ********************************************************************
db-pre-01 : ok=4  changed=0  unreachable=0  failed=0  skipped=1  rescued=0  ignored=0
db-pre-02 : ok=4  changed=0  unreachable=0  failed=0  skipped=1  rescued=0  ignored=0
```

**Qué representa:** el ciclo profesional: simular con diferencias, aplicar y comprobar la idempotencia (`changed=0` en la segunda ejecución).

### 6.3 Consultas ad hoc a la flota de bases de datos

```bash
# Versión de PostgreSQL en todos los servidores (como usuario postgres)
ansible postgresql -b --become-user=postgres -m ansible.builtin.command \
  -a "psql -XAtc 'SHOW server_version'"

# Rol de cada nodo según Patroni
ansible postgresql -m ansible.builtin.uri -a "url=http://localhost:8008/patroni return_content=yes"
```

**Qué representa:** inspección rápida de muchos servidores en paralelo; si se convierte en una tarea habitual, debe pasar a un playbook o a una herramienta (S54).

### 6.4 Gestión de configuración de PostgreSQL con `community.postgresql`

```yaml
- name: Parámetros y acceso
  hosts: pg_standalone
  become: true
  become_user: postgres
  tasks:
    - name: work_mem a 32MB
      community.postgresql.postgresql_set:
        name: work_mem
        value: 32MB
      notify: Recargar PostgreSQL

    - name: Regla de pg_hba para la red de aplicaciones
      community.postgresql.postgresql_pg_hba:
        dest: /var/lib/pgsql/17/data/pg_hba.conf
        contype: hostssl
        databases: erp
        users: app_erp
        source: 10.30.0.0/24
        method: scram-sha-256
      notify: Recargar PostgreSQL

  handlers:
    - name: Recargar PostgreSQL
      community.postgresql.postgresql_query:
        query: SELECT pg_reload_conf()
```

**Qué representa:** módulos específicos e idempotentes para parámetros (`ALTER SYSTEM`) y reglas de `pg_hba.conf`, con un *handler* que recarga la configuración solo si algo cambió. Para servidores gestionados por Patroni, la configuración se aplicaría a través de Patroni (día 3).

---

## 7. Ansible con PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Instalación | Paquetes (PGDG o distribución) | Instalación silenciosa (`runInstaller -silent` / *gold images*, RPM de preinstalación `oracle-database-preinstall-19c`) |
| Creación de la base de datos | `initdb` / Patroni | `dbca -silent` con plantilla o archivo de respuesta |
| Módulos específicos | `community.postgresql` (amplia) | Sin colección oficial de base de datos; roles comunitarios y `command` con `sqlplus`/`dbca`/`srvctl` |
| Configuración | `postgresql_set`, plantillas, Patroni | Scripts SQL `ALTER SYSTEM` idempotentes, `srvctl` |
| Prerrequisitos del SO | `sysctl`, límites, huge pages | Igual, más paquetes y parámetros de kernel exigidos por el instalador |

---

## 8. Enfoque profesional DBA

- **Describir el estado deseado** de los servidores de bases de datos en Ansible, versionado en Git y revisado por PR.
- **Preferir módulos específicos**; usar `command`/`shell` con idempotencia y `changed_when` explícitos.
- **Revisar con `--check --diff`** y comprobar la idempotencia (`changed=0`).
- **Inventario de pruebas por defecto**; producción solo explícitamente y desde una plataforma controlada.
- **No competir con los gestores de HA**: configurar a través de Patroni / Broker.
- **Proteger los secretos** (Vault, `no_log`) y el nodo de control.
- **Pasar `ansible-lint`** y probar los roles (Molecule).

---

## 9. Consideraciones técnicas

- **Los nodos gestionados necesitan Python** (versiones compatibles con la de ansible-core).
- **`command`/`shell`** no son idempotentes por sí mismos y no funcionan en modo comprobación.
- **Los nombres de módulos** usan su nombre completo (FQCN: `ansible.builtin.copy`); algunos módulos cambian de colección o de nombre entre versiones.
- **El paralelismo (`forks`)** puede saturar servicios compartidos (repositorios de paquetes, almacenamiento).
- **Ansible no es un sistema de convergencia continua**: el estado solo se corrige cuando se ejecuta.
- **Las versiones de las colecciones** deben fijarse (semana 55).

---

## 10. Resumen conceptual

- **Ansible** automatiza la configuración y la orquestación de servidores **sin agentes**, por **SSH**, con **YAML** declarativo.
- Elementos: **nodo de control**, **inventario**, **módulos**, **tareas**, **playbooks**, **handlers**, **variables**, **roles**, **colecciones**, **facts**.
- Principio clave: **idempotencia** (estado deseado; la segunda ejecución no cambia nada); revisión con **`--check --diff`**.
- Para el DBA: instalación y configuración de PostgreSQL y su ecosistema (`community.postgresql`), prerrequisitos y orquestación en Oracle; despliegue de scripts, herramientas y configuración versionada.
- Buenas prácticas: módulos específicos, `become` acotado, **Vault**, ejecución controlada (AWX/CI), **ansible-lint** y **Molecule**, sin competir con Patroni/Broker.

---

## 11. Referencias y documentación

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible — Getting started](https://docs.ansible.com/ansible/latest/getting_started/index.html)
- [Ansible — Configuration settings (ansible.cfg)](https://docs.ansible.com/ansible/latest/reference_appendices/config.html)
- [Ansible — Validating tasks: check mode and diff mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)
- [community.postgresql collection](https://docs.ansible.com/ansible/latest/collections/community/postgresql/index.html)
- [ansible-lint](https://ansible.readthedocs.io/projects/lint/)
- [AWX Project](https://github.com/ansible/awx)
- [PostgreSQL — Linux downloads (repositorio PGDG)](https://www.postgresql.org/download/linux/redhat/)

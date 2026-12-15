# Semana 56 · Día 5 — Automatización e infraestructura como código: Roles

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Roles de Ansible: diseño, reutilización, pruebas y distribución para plataformas de bases de datos
> **Tecnologías:** ansible-core 2.15+ (`meta/argument_specs.yml` desde 2.11), ansible-galaxy, colecciones, Molecule (con `molecule-plugins` para Docker/Podman), ansible-lint. Los detalles de Molecule cambian con frecuencia entre versiones.

---

## 1. Introducción

### 1.1 Definición

Un **rol** de Ansible es una **unidad reutilizable y autocontenida** de automatización, con una estructura de directorios estándar que agrupa **tareas**, **handlers**, **plantillas**, **archivos**, **variables por defecto**, **variables internas**, **metadatos** (dependencias, plataformas, especificación de argumentos) y **pruebas**. Un rol describe *cómo* configurar un componente (PostgreSQL, Patroni, pgBackRest, los prerrequisitos de Oracle) de forma **genérica**, y se adapta a cada caso mediante **variables** (día 4).

### 1.2 Propósito

- **Reutilizar**: el mismo rol `postgresql` sirve para todos los clústeres y entornos.
- **Encapsular** la complejidad: el playbook dice "este grupo tiene el rol patroni"; el rol sabe cómo.
- **Estandarizar** la plataforma: todos los servidores se configuran igual.
- **Probar** cada componente de forma aislada.
- **Compartir** entre equipos y proyectos (colecciones, repositorios internos, Ansible Galaxy).

### 1.3 Importancia y contexto

Esta lección cierra el Mes 13. Los inventarios (día 2) describen la plataforma, los playbooks (día 3) orquestan, las variables (día 4) parametrizan, y los **roles** son los **bloques de construcción** que hacen que todo sea mantenible. Un proyecto Ansible de una plataforma de bases de datos madura suele componerse de playbooks muy cortos que combinan roles bien diseñados, probados y versionados (semana 55). El día 6 del calendario ("Automatización de servidores") los integra.

---

## 2. Fundamentos y conceptos

### 2.1 Estructura de un rol

```text
roles/postgresql/
├── defaults/main.yml          # variables por defecto (baja precedencia: personalizables)
├── vars/main.yml              # variables internas (alta precedencia: constantes del rol)
├── tasks/
│   ├── main.yml               # punto de entrada
│   ├── instalar.yml
│   ├── configurar.yml
│   └── usuarios.yml
├── handlers/main.yml          # handlers del rol
├── templates/                 # plantillas Jinja2 (.j2)
│   ├── postgresql.conf.j2
│   └── pg_hba.conf.j2
├── files/                     # archivos estáticos
├── meta/
│   ├── main.yml               # metadatos, dependencias, plataformas
│   └── argument_specs.yml     # especificación y validación de argumentos
├── library/                   # módulos propios (opcional)
├── module_utils/              # código compartido por módulos propios (opcional)
├── molecule/default/          # pruebas (sección 4.3)
└── README.md                  # documentación: variables, ejemplos, requisitos
```

`ansible-galaxy role init postgresql` crea el esqueleto. Solo son necesarios los directorios que se usen; Ansible busca automáticamente `main.yml` en cada uno.

### 2.2 Formas de usar un rol

| Forma | Tipo | Características |
|---|---|---|
| `roles:` en la play | Estático | Se ejecuta antes de `tasks`; forma clásica |
| `import_role` | Estático | Se expande al analizar; etiquetas y condiciones se aplican a todas sus tareas; los handlers y variables están disponibles en la play |
| `include_role` | Dinámico | Se evalúa en ejecución; admite `loop` y condiciones evaluadas en ese momento; puede limitarse la visibilidad de sus variables |

```yaml
- hosts: pg_erp
  become: true
  roles:
    - role: postgresql
    - role: patroni
      vars:
        patroni_scope: pg-erp
  tasks:
    - name: pgBackRest solo si el clúster tiene backups configurados
      ansible.builtin.include_role:
        name: pgbackrest
      when: pgbackrest_stanza is defined
```

### 2.3 Dependencias entre roles

`meta/main.yml` puede declarar dependencias que se ejecutan **antes** del rol:

```yaml
dependencies:
  - role: base_so          # parámetros de kernel, límites, usuarios, NTP
```

- Un rol se ejecuta **una vez por play** aunque se incluya varias veces con los mismos parámetros (salvo `allow_duplicates: true`).
- Las dependencias ocultas complican el razonamiento: muchos equipos prefieren listar los roles **explícitamente** en el playbook y limitar las dependencias a lo imprescindible.

### 2.4 Roles y colecciones

| Unidad | Contenido | Distribución |
|---|---|---|
| **Rol** | Tareas, plantillas, variables de un componente | Repositorio Git, Galaxy (formato clásico) |
| **Colección** | Varios roles + módulos + plugins + playbooks, con versión | Galaxy, Automation Hub, repositorio interno, Git |

Para un equipo DBA, una **colección interna** (por ejemplo, `empresa.dba`) con los roles `postgresql`, `patroni`, `etcd`, `pgbackrest`, `pgbouncer`, `haproxy`, `oracle_prereq`, `dba_scripts` permite versionarlos juntos (semana 55) e instalarlos con una versión fija en cada proyecto.

---

## 3. Arquitectura: diseño de roles para una plataforma de bases de datos

### 3.1 Descomposición por componente

```text
 base_so        → kernel (sysctl), límites, huge pages, NTP, usuarios, paquetes comunes
 postgresql     → repositorio, paquetes, directorios, (initdb si no hay Patroni)
 etcd           → clúster DCS
 patroni        → patroni.yml, servicio, configuración dinámica inicial
 pgbackrest     → configuración, stanza, timers de backup
 pgbouncer      → configuración, usuarios, servicio
 haproxy        → backends con comprobaciones a la API de Patroni
 dba_scripts    → biblioteca y scripts (S53), herramientas Python (S54), timers (S53D5)
 monitorizacion → exporters (semana 60)
 oracle_prereq  → paquetes, parámetros de kernel, usuarios y grupos, directorios para Oracle
```

Un playbook de "clúster PostgreSQL de alta disponibilidad" combina `base_so`, `etcd`, `postgresql`, `patroni`, `pgbackrest`, `pgbouncer`, `haproxy`, `dba_scripts` y `monitorizacion` sobre los grupos del inventario correspondientes.

### 3.2 Principios de diseño

| Principio | Aplicación |
|---|---|
| **Responsabilidad única** | Un rol por componente; no un rol "postgresql" que también configure el balanceador |
| **Idempotencia** | Segunda ejecución con `changed=0` (verificado en pruebas) |
| **Valores por defecto sensatos** en `defaults/` | El rol funciona con lo mínimo y se personaliza desde el inventario |
| **Interfaz documentada y validada** | `README.md` + `meta/argument_specs.yml` |
| **Prefijo de variables** con el nombre del rol | `patroni_*`, `pgbackrest_*` |
| **Soporte explícito de plataformas** | `meta/main.yml` (`platforms`) y condiciones por distribución (`ansible_facts['os_family']`) |
| **Sin datos de entorno dentro del rol** | Nada de hosts, contraseñas ni valores de producción en el rol |
| **Operaciones peligrosas fuera de la ejecución normal** | `initdb`, reinicialización de réplicas o cambios con reinicio: protegidos con condiciones, etiquetas `never` o playbooks de operación separados |
| **Modo comprobación funcional** | `check_mode` coherente en tareas con comandos |

### 3.3 Roles de configuración frente a playbooks de operación

| Roles (estado deseado) | Playbooks de operación (procedimientos) |
|---|---|
| Instalar, configurar, desplegar | Actualización *rolling*, switchover, reinicio coordinado, reconstrucción de una réplica |
| Seguros de ejecutar repetidamente | Ejecución deliberada, con confirmación y orden |
| Se aplican a toda la flota con regularidad (incluso para corregir desviaciones) | Se ejecutan bajo un cambio aprobado |

Mezclar ambos (un rol que reinicia el primario cuando cambia un parámetro) convierte una ejecución rutinaria en un riesgo.

### 3.4 Roles de terceros

| Opción | Consideraciones |
|---|---|
| Roles/colecciones de la comunidad (por ejemplo, roles populares de PostgreSQL en Galaxy, proyectos completos de clústeres PostgreSQL con Patroni, *ansible-oracle* para Oracle) | Ahorran trabajo; revisar calidad, mantenimiento, licencias, compatibilidad con las versiones usadas y qué cambian exactamente |
| Roles propios | Control total; coste de mantenimiento |
| Mixto | Roles de terceros **fijados por versión** y envueltos o configurados por variables; roles propios para lo específico de la organización |

Un rol de terceros se trata como **código ajeno que se ejecuta como root en los servidores de bases de datos**: se revisa antes de adoptarlo y en cada actualización.

---

## 4. Funcionamiento interno

### 4.1 Búsqueda de roles y archivos

- Ansible busca roles en `roles/` junto al playbook, en `roles_path` (configuración) y dentro de colecciones (`empresa.dba.postgresql`).
- Dentro de un rol, `template: src=postgresql.conf.j2` busca en `templates/` del propio rol; `copy: src=x` en `files/`. No es necesario indicar rutas completas.

### 4.2 Especificación de argumentos

```yaml
# roles/pgbackrest/meta/argument_specs.yml
argument_specs:
  main:
    short_description: Configura pgBackRest y su stanza
    options:
      pgbackrest_stanza:
        type: str
        required: true
        description: Nombre de la stanza (normalmente el scope del clúster)
      pgbackrest_repo_tipo:
        type: str
        choices: [posix, s3, azure, gcs]
        default: posix
      pgbackrest_retencion_full:
        type: int
        default: 2
      pgbackrest_cifrado:
        type: bool
        default: true
```

Ansible valida estos argumentos **antes** de ejecutar el rol (tipo, obligatoriedad, valores permitidos) y falla con un mensaje claro si no se cumplen; además documenta la interfaz del rol (`ansible-doc -t role`).

### 4.3 Pruebas con Molecule

**Molecule** automatiza el ciclo de pruebas de un rol en instancias efímeras (contenedores o VM):

```text
molecule test:
  dependency → cleanup → destroy → syntax → create → prepare → converge
  → idempotence → side_effect → verify → cleanup → destroy
```

| Fase | Qué comprueba |
|---|---|
| `syntax` | Sintaxis |
| `create` / `prepare` | Crea las instancias de prueba (por ejemplo, contenedores con la distribución objetivo) |
| `converge` | Aplica el rol |
| **`idempotence`** | Lo aplica de nuevo y **falla si hay cambios** |
| `verify` | Ejecuta comprobaciones (playbook de verificación o testinfra): PostgreSQL arranca, escucha en el puerto, los parámetros tienen el valor esperado |
| `destroy` | Elimina las instancias |

Molecule se integra en la CI (S55D3): cada PR que modifica un rol lo prueba automáticamente en las distribuciones soportadas.

### 4.4 Versiones y dependencias de colecciones

```yaml
# collections/requirements.yml
collections:
  - name: community.postgresql
    version: "3.4.1"          # fijada (semana 55)
  - name: ansible.posix
    version: "1.6.2"
  - name: empresa.dba
    source: https://git.interno.example.com/dba/ansible-collection-dba.git
    type: git
    version: v1.8.0           # etiqueta de la colección interna
```

```bash
ansible-galaxy collection install -r collections/requirements.yml -p collections/
```

Las versiones concretas son ilustrativas: se fijan a las validadas por el equipo y se actualizan mediante PR.

---

## 5. Conceptos técnicos importantes

### 5.1 Variables dentro de los roles

| Ubicación | Precedencia | Uso |
|---|---|---|
| `defaults/main.yml` | La más baja | Todo lo que el usuario del rol puede querer cambiar |
| `vars/main.yml` | Alta (por encima del inventario) | Constantes internas: nombres de paquetes por distribución, rutas fijas |
| `vars/<distribucion>.yml` + `include_vars` | Alta | Diferencias por sistema operativo (`RedHat.yml`, `Debian.yml`) |
| Parámetros del rol (`roles: - role: x, vars: ...`) | Muy alta | Valores específicos de esa invocación |

### 5.2 Handlers en roles

- Los handlers del rol están disponibles en toda la play (se pueden notificar desde otras tareas por su nombre o por `listen`).
- Nombrarlos de forma específica (`patroni | recargar`) para evitar colisiones entre roles.
- Un handler de **reinicio** en un rol de base de datos debe ser consciente del rol del nodo y del gestor de HA, o mejor: **no reiniciar** y dejar la necesidad de reinicio indicada para un playbook de operación.

### 5.3 Documentación del rol

El `README.md` debe incluir: propósito, plataformas y versiones soportadas, requisitos (colecciones, acceso), **variables** (con valores por defecto y ejemplos), dependencias, ejemplo de playbook, comportamiento en modo comprobación, operaciones que **no** realiza (por ejemplo, "no reinicia PostgreSQL; ver playbook `reinicio_rolling.yml`"), y licencia/propietario.

### 5.4 Calidad

| Herramienta | Uso |
|---|---|
| `ansible-lint` (perfil `production`) | Buenas prácticas: FQCN, nombres de tareas, `changed_when`, permisos de archivos, uso de `command`/`shell` |
| `yamllint` | Formato YAML |
| Molecule | Convergencia, idempotencia, verificación |
| Revisión por PR + CODEOWNERS | Cambios revisados por el equipo responsable del componente |
| Changelog y versiones semánticas | Comunicar cambios incompatibles en variables o comportamiento |

---

## 6. Ejemplos ilustrativos

### 6.1 Rol `pgbackrest` (extractos)

```yaml
# roles/pgbackrest/defaults/main.yml
pgbackrest_repo_tipo: posix
pgbackrest_repo_path: /var/lib/pgbackrest
pgbackrest_retencion_full: 2
pgbackrest_proceso_max: 4
pgbackrest_compresion: zst
pgbackrest_cifrado: true
pgbackrest_backup_timers:
  full: "Sun *-*-* 01:15:00"
  incr: "Mon..Sat *-*-* 01:15:00"
```

```yaml
# roles/pgbackrest/tasks/main.yml
- name: pgbackrest | paquete instalado
  ansible.builtin.package:
    name: pgbackrest
    state: present

- name: pgbackrest | directorio de logs
  ansible.builtin.file:
    path: /var/log/pgbackrest
    state: directory
    owner: postgres
    group: postgres
    mode: "0750"

- name: pgbackrest | configuración
  ansible.builtin.template:
    src: pgbackrest.conf.j2
    dest: /etc/pgbackrest/pgbackrest.conf
    owner: postgres
    group: postgres
    mode: "0600"                    # contiene la clave de cifrado del repositorio

- name: pgbackrest | stanza creada (solo si no existe)
  ansible.builtin.command:
    cmd: pgbackrest --stanza={{ pgbackrest_stanza }} stanza-create
  become: true
  become_user: postgres
  register: stanza
  changed_when: "'completed successfully' in stanza.stdout and 'already exists' not in stanza.stdout"
  when: pgbackrest_es_primario | default(false)

- name: pgbackrest | unidades y timers de backup
  ansible.builtin.template:
    src: "{{ item.src }}"
    dest: "/etc/systemd/system/{{ item.dest }}"
    mode: "0644"
  loop:
    - { src: backup-pg@.service.j2, dest: "backup-pg@.service" }
    - { src: backup-pg-full.timer.j2, dest: "backup-pg-full.timer" }
    - { src: backup-pg-incr.timer.j2, dest: "backup-pg-incr.timer" }
  notify: pgbackrest | recargar systemd

- name: pgbackrest | timers habilitados
  ansible.builtin.systemd_service:
    name: "{{ item }}"
    enabled: true
    state: started
  loop: [backup-pg-full.timer, backup-pg-incr.timer]
```

```yaml
# roles/pgbackrest/handlers/main.yml
- name: pgbackrest | recargar systemd
  ansible.builtin.systemd_service:
    daemon_reload: true
```

**Qué representa:** un rol de responsabilidad única que instala, configura y programa los backups (S53D5) de un clúster; los nombres de tareas y handlers llevan el prefijo del rol; la creación de la stanza solo informa de cambio cuando realmente se crea. (Los textos exactos de salida de `stanza-create` dependen de la versión; un `check` o `info` previo es una alternativa más robusta.)

### 6.2 Playbook de un clúster completo combinando roles

```yaml
# playbooks/cluster_pg_ha.yml
- name: Base del sistema operativo
  hosts: postgresql:etcd:haproxy
  become: true
  roles:
    - empresa.dba.base_so

- name: DCS
  hosts: etcd
  become: true
  roles:
    - empresa.dba.etcd

- name: Nodos de base de datos
  hosts: pg_erp
  become: true
  roles:
    - empresa.dba.postgresql
    - empresa.dba.patroni
    - empresa.dba.pgbackrest
    - empresa.dba.pgbouncer
    - empresa.dba.dba_scripts
    - empresa.dba.monitorizacion

- name: Balanceadores
  hosts: haproxy
  become: true
  roles:
    - role: empresa.dba.haproxy
      vars:
        haproxy_backends_grupo: pg_erp
```

**Qué representa:** el playbook se lee como la arquitectura del clúster (S46, S50): qué componente va en qué grupo. La lógica vive en los roles y los valores en el inventario.

### 6.3 Escenario de Molecule para el rol `postgresql`

```yaml
# roles/postgresql/molecule/default/molecule.yml
driver:
  name: podman
platforms:
  - name: pg-el9
    image: docker.io/rockylinux/rockylinux:9
    command: /usr/sbin/init
    privileged: true            # necesario para systemd dentro del contenedor (solo en CI de pruebas)
provisioner:
  name: ansible
  inventory:
    group_vars:
      all:
        pg_version: "17"
        pg_parametros:
          max_connections: 50
verifier:
  name: ansible
```

```yaml
# roles/postgresql/molecule/default/verify.yml
- name: Verificar PostgreSQL
  hosts: all
  become: true
  tasks:
    - name: El servicio está activo
      ansible.builtin.command: systemctl is-active postgresql-17
      changed_when: false

    - name: max_connections tiene el valor configurado
      ansible.builtin.command: sudo -u postgres psql -XAtc "SHOW max_connections"
      register: mc
      changed_when: false
      failed_when: mc.stdout != "50"
```

```bash
cd roles/postgresql
molecule test          # crear, aplicar, comprobar idempotencia, verificar, destruir
```

**Qué representa:** el rol se prueba automáticamente en una distribución objetivo: se aplica, se comprueba que una segunda ejecución no cambia nada y se verifica el resultado. (La configuración de Molecule y sus *drivers* cambia entre versiones; revisar la documentación de la versión instalada.)

### 6.4 Rol de prerrequisitos de Oracle (extracto)

```yaml
# roles/oracle_prereq/tasks/main.yml
- name: oracle_prereq | paquete de preinstalación (Oracle Linux)
  ansible.builtin.dnf:
    name: "oracle-database-preinstall-{{ oracle_version_mayor }}"
    state: present
  when: ansible_facts['distribution'] == 'OracleLinux'

- name: oracle_prereq | directorios base
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    owner: oracle
    group: oinstall
    mode: "0775"
  loop:
    - "{{ oracle_base }}"
    - "{{ oracle_inventory }}"

- name: oracle_prereq | huge pages para la SGA
  ansible.posix.sysctl:
    name: vm.nr_hugepages
    value: "{{ oracle_hugepages }}"
    sysctl_file: /etc/sysctl.d/97-oracle-hugepages.conf
  when: oracle_hugepages | int > 0
```

**Qué representa:** un rol que prepara el sistema operativo para Oracle de forma idempotente (el paquete de preinstalación ajusta usuarios, grupos, límites y parámetros de kernel en Oracle Linux); la instalación del software y la creación de bases de datos se hacen con playbooks o roles específicos y archivos de respuesta.

---

## 7. Roles para PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Ecosistema de roles | Amplio: roles de la comunidad para PostgreSQL, Patroni, pgBackRest, PgBouncer, proyectos completos de clústeres HA | Menor: roles comunitarios (*ansible-oracle*), roles propios |
| Módulos de apoyo | `community.postgresql` | `command`/`shell` + scripts idempotentes; `oracle.oci` para la nube |
| Pruebas con contenedores | Sencillas (paquetes ligeros, arranque rápido) | Más pesadas (tamaño del software, recursos); a menudo en VM |
| Instalación del software | Paquetes del sistema | Instalación silenciosa / imágenes *gold* / RPM (según versión) |
| Configuración del motor | Plantillas, Patroni, `postgresql_set` | Scripts SQL idempotentes, `dbca` con plantillas |

---

## 8. Enfoque profesional DBA

- **Un rol por componente** de la plataforma, con responsabilidad única y prefijos en variables, tareas y handlers.
- **Valores por defecto en `defaults/`**, constantes en `vars/`, configuración de entornos en el inventario.
- **Interfaz validada y documentada** (`argument_specs`, README).
- **Separar roles de configuración y playbooks de operación**; ningún reinicio inesperado en ejecuciones rutinarias.
- **Probar con Molecule** (convergencia, idempotencia, verificación) en CI.
- **Empaquetar en una colección interna** versionada; fijar versiones de colecciones y roles de terceros.
- **Revisar los roles de terceros** como código que se ejecuta con privilegios en los servidores de bases de datos.

---

## 9. Consideraciones técnicas

- **Un rol se ejecuta una vez por play** con los mismos parámetros (salvo `allow_duplicates`).
- **`vars/` tiene más precedencia que el inventario**: no usarlo para valores personalizables.
- **`import_role` e `include_role`** difieren en la aplicación de etiquetas, condiciones y visibilidad de variables y handlers.
- **Las dependencias en `meta/`** pueden ejecutar roles de forma poco visible.
- **Los contenedores** no reproducen fielmente servidores reales (systemd, kernel, almacenamiento): complementar con pruebas en VM/preproducción.
- **Molecule, sus drivers y ansible-lint** evolucionan rápidamente: fijar versiones en CI.

---

## 10. Resumen conceptual

- Un **rol** es una unidad **reutilizable** con estructura estándar: `tasks`, `handlers`, `templates`, `files`, `defaults`, `vars`, `meta` (dependencias, `argument_specs`), pruebas.
- Uso: `roles:` (estático), **`import_role`** (estático), **`include_role`** (dinámico); dependencias en `meta/main.yml`.
- **Diseño**: responsabilidad única, idempotencia, `defaults` sensatos, interfaz validada, prefijos, soporte de plataformas, sin datos de entorno, sin operaciones peligrosas en la ejecución normal.
- **Distribución**: colecciones (internas o públicas) con **versiones fijadas**.
- **Calidad**: **Molecule** (convergencia, idempotencia, verificación), **ansible-lint**, PR y CODEOWNERS.
- Con roles, inventarios, playbooks y variables, la plataforma de bases de datos se describe y opera **como código**, cerrando el Mes 13.

---

## 11. Referencias y documentación

- [Ansible — Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Ansible — Re-using Ansible artifacts (import/include)](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse.html)
- [Ansible — Role argument validation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-argument-validation)
- [Ansible — Developing collections](https://docs.ansible.com/ansible/latest/dev_guide/developing_collections.html)
- [Ansible Galaxy — Installing collections and roles](https://docs.ansible.com/ansible/latest/collections_guide/collections_installing.html)
- [Molecule](https://ansible.readthedocs.io/projects/molecule/)
- [ansible-lint](https://ansible.readthedocs.io/projects/lint/)
- [pgBackRest — User Guide](https://pgbackrest.org/user-guide.html)
- [Oracle Database Installation Guide for Linux (Oracle Database Preinstallation RPM)](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)

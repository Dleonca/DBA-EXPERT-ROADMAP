# Semana 75 · Día 5 — Proyecto final: Automatización

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de implementación (PostgreSQL producción → Oracle producción → Usuarios y datos → Rendimiento → **Automatización** → hito de Implementación)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Aplica lo estudiado en Bash y Python (S53–S54), Git (S55), Ansible (S56), Terraform (S63), gestión de cambios (S71D1) y cumplimiento como código (S72D3).

---

## 1. Objetivo de la fase

Convertir en **código versionado, revisado y ejecutable** todo lo construido en los días 1–4, de forma que la plataforma pueda **reconstruirse, ampliarse y modificarse** de manera repetible y auditable:

- **infraestructura** (red, máquinas, volúmenes, almacenamiento de backups) con Terraform;
- **configuración** de servidores y bases de datos (PostgreSQL + Patroni + PgBouncer; Oracle) con Ansible;
- **cambios de esquema y roles** con migraciones en una canalización de CI/CD;
- **políticas y verificaciones** (seguridad, línea base, cumplimiento) como código;
- **tareas operativas recurrentes** (parches, rotación de certificados, comprobaciones) automatizadas.

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E5.1 | **Repositorios y estructura** | Organización del código, ramas, revisiones obligatorias |
| E5.2 | **Módulos de Terraform** | Clúster PostgreSQL por región (VM, volúmenes, red, DNS interno, balanceador de endpoints), repositorios de backup |
| E5.3 | **Roles de Ansible** | Sistema operativo, PostgreSQL, Patroni, DCS, PgBouncer, Oracle (línea base, parches) |
| E5.4 | **Canalizaciones de CI/CD** | Infraestructura (plan, políticas, aplicación), configuración, migraciones de esquema |
| E5.5 | **Políticas y pruebas como código** | Reglas OPA sobre planes de Terraform, controles de línea base, pruebas de roles |
| E5.6 | **Automatización operativa** | Parches *rolling*, rotación de certificados, verificaciones diarias, informes de evidencias |
| E5.7 | **Gestión de secretos en la automatización** | Ninguna credencial en el código; obtención en tiempo de ejecución |
| E5.8 | **Prueba de reconstrucción** | Clúster completo recreado desde cero en preproducción con el código |

---

## 3. Método paso a paso

### Paso 1 — Organizar los repositorios

| Repositorio | Contenido | Revisores obligatorios |
|---|---|---|
| `plataforma-infra` | Terraform: módulos y entornos | Plataforma + seguridad (cambios de red/IAM) |
| `plataforma-config` | Ansible: roles, inventarios, variables por entorno | Plataforma/DBA |
| `bd-<sistema>` (o junto al código de cada aplicación) | Migraciones de esquema y roles | Desarrollo + DBA |
| `plataforma-politicas` | Reglas OPA, controles de línea base | Seguridad |
| `plataforma-docs` | Documentación como código (S71D5) | Plataforma |

Ramas protegidas, revisión por pares obligatoria, historial firmado, sin cambios directos en la rama principal.

### Paso 2 — Infraestructura con Terraform

- **Módulos reutilizables** (un módulo "clúster PostgreSQL" parametrizado por región, tamaño y número de nodos) y **entornos** que los instancian.
- Estado remoto cifrado con bloqueo, por entorno (S63D4).
- Etiquetas obligatorias para costes (S71D4) en todos los recursos.

### Paso 3 — Configuración con Ansible

- Roles idempotentes; variables por entorno y por clúster; plantillas de configuración (Patroni, PgBouncer, `sysctl`).
- La configuración de PostgreSQL se gestiona en un único sitio (configuración dinámica de Patroni) y Ansible la aplica con `patronictl` o la API de Patroni.
- Ejecución en modo comprobación (`--check --diff`) para detectar desviaciones.

### Paso 4 — Canalizaciones de CI/CD

| Canalización | Etapas |
|---|---|
| Infraestructura | `fmt`/`validate` → `plan` → políticas OPA sobre el plan → revisión → `apply` (con aprobación en producción) |
| Configuración | `ansible-lint` → prueba en contenedores/VM efímeras → aplicación en preproducción → producción por lotes (`serial`) |
| Migraciones de esquema | Linting de migraciones (bloqueos peligrosos) → base de datos efímera + pruebas → preproducción → producción (S71D1) |

### Paso 5 — Políticas y verificaciones

- Políticas preventivas en la canalización (sin acceso público, cifrado, etiquetas, retención de backups).
- Controles de línea base ejecutados periódicamente contra los servidores (S72D1 §6.3) con informes archivados como evidencias (S72D2).

### Paso 6 — Automatizar la operación recurrente

Parches con reinicio controlado nodo a nodo y switchover; rotación de certificados; comprobaciones diarias (backups, replicación, espacio, edad de XID, caducidad de certificados); generación de evidencias.

### Paso 7 — Probar la reconstrucción

Recrear un clúster desde cero en preproducción solo con el código y comparar con el original: es la prueba de que la automatización está completa.

---

## 4. Plantillas

### 4.1 Estructura del repositorio de configuración

```text
plataforma-config/
├── inventarios/
│   ├── produccion/{hosts.yml, group_vars/, host_vars/}
│   └── preproduccion/...
├── roles/
│   ├── so_base/            # paquetes, sysctl, THP, huge pages, chrony, cortafuegos
│   ├── etcd/               # DCS con TLS
│   ├── postgresql/         # paquetes PGDG, directorios, extensiones
│   ├── patroni/            # patroni.yml, servicio, watchdog
│   ├── pgbouncer/          # pgbouncer.ini, TLS, auth_query
│   ├── oracle_baseline/    # parámetros, auditoría, perfiles, packs (verificación y corrección)
│   └── oracle_parches/     # RU out-of-place con Standby-First
├── playbooks/
│   ├── cluster_pg.yml
│   ├── parches_pg_rolling.yml
│   ├── rotacion_certificados.yml
│   └── verificacion_diaria.yml
└── molecule/               # pruebas de los roles
```

### 4.2 Definición de terminado de un cambio automatizado

```text
☐ Código en rama con revisión aprobada (2 revisores para producción)
☐ Linting y pruebas superadas
☐ Políticas OPA sin infracciones
☐ Aplicado en preproducción y verificado
☐ Registro de cambio enlazado (S71D1) con plan de vuelta atrás
☐ Documentación actualizada (ficha de servicio / runbook)
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión |
|---|---|
| Herramientas | Terraform (infraestructura en la nube), Ansible (configuración de PostgreSQL y Oracle), canalizaciones de CI/CD corporativas, Flyway (migraciones), OPA (políticas) |
| Oracle en CPD | Ansible para línea base, verificación y parches; la creación de bases de datos y Data Guard se documenta en runbooks y se automatiza progresivamente (bajo número de bases de datos) |
| Secretos | Las canalizaciones y Ansible obtienen credenciales del gestor de secretos con identidades de carga de trabajo; nada en variables cifradas del repositorio |
| Aplicación en producción | Aprobación explícita en las canalizaciones para cambios de producción; ventanas según el calendario de cambios |
| Desviaciones | Ejecución nocturna de Ansible en modo comprobación y `terraform plan` en todos los entornos: cualquier diferencia abre un ticket |

---

## 6. Ejemplo resuelto

### 6.1 Módulo de Terraform para un clúster PostgreSQL (uso)

```hcl
# entornos/produccion/ue-1/catalogo.tf
module "pg_catalogo_eu" {
  source         = "../../../modulos/cluster_postgresql"
  nombre         = "pg-catalogo-eu"
  region         = "ue-1"
  zonas          = ["ue-1a", "ue-1b", "ue-1c"]
  tipo_instancia = "16vcpu-64gb"
  volumen_datos  = { tamano_gb = 50,  iops = 6000 }
  volumen_wal    = { tamano_gb = 100, iops = 6000 }
  subred_datos   = data.terraform_remote_state.red.outputs.subredes_datos["ue-1"]
  grupos_origen_permitidos = [module.poolers_catalogo.grupo_seguridad_id, data.terraform_remote_state.red.outputs.grupo_bastiones]
  clave_kms      = data.terraform_remote_state.seguridad.outputs.kms_bd["ue-1"]
  etiquetas = {
    servicio = "catalogo", equipo = "plataforma-datos", entorno = "prod",
    "centro-coste" = "CC-4410", criticidad = "media-alta"
  }
}
```

```hcl
# modulos/cluster_postgresql/main.tf (fragmento)
resource "nube_instancia" "nodo" {
  for_each        = toset(var.zonas)
  nombre          = "${var.nombre}-${substr(each.key, -1, 1)}"
  zona            = each.key
  tipo            = var.tipo_instancia
  subred          = var.subred_datos
  ip_publica      = false
  disco_raiz      = { cifrado = true, clave_kms = var.clave_kms }
  etiquetas       = merge(var.etiquetas, { rol = "postgresql", cluster = var.nombre })
}
resource "nube_volumen" "datos" {
  for_each  = toset(var.zonas)
  zona      = each.key
  tamano_gb = var.volumen_datos.tamano_gb
  iops      = var.volumen_datos.iops
  cifrado   = true
  clave_kms = var.clave_kms
  etiquetas = var.etiquetas
}
```

**Qué representa:** el clúster de tres nodos en tres zonas descrito en S74D2/S75D1 como código parametrizado: tamaños de S74D3, red privada sin IP pública, cifrado con claves del cliente (S74D5) y etiquetas de coste (S71D4). Los nombres de recursos (`nube_instancia`, `nube_volumen`) son genéricos: en la práctica se usan los del proveedor elegido.

### 6.2 Política OPA sobre el plan de Terraform

```rego
package plataforma.bd

import rego.v1

etiquetas_obligatorias := {"servicio", "equipo", "entorno", "centro-coste", "criticidad"}

deny contains msg if {
  r := input.resource_changes[_]
  r.type in {"nube_instancia", "nube_volumen"}
  faltan := etiquetas_obligatorias - object.keys(r.change.after.etiquetas)
  count(faltan) > 0
  msg := sprintf("%s: faltan etiquetas %v", [r.address, faltan])
}

deny contains msg if {
  r := input.resource_changes[_]
  r.type == "nube_instancia"
  r.change.after.ip_publica == true
  msg := sprintf("%s: las instancias de bases de datos no pueden tener IP pública", [r.address])
}

deny contains msg if {
  r := input.resource_changes[_]
  r.type == "nube_volumen"
  not r.change.after.cifrado
  msg := sprintf("%s: los volúmenes deben estar cifrados", [r.address])
}
```

**Qué representa:** los controles de S74D5 (sin acceso público, cifrado) y de S71D4 (etiquetas) evaluados sobre el plan antes de aplicarlo; un cambio que los incumple no llega a producción, y el historial de evaluaciones es evidencia de cumplimiento (S72D3). Sintaxis de Rego v1 (`import rego.v1`, `contains ... if`).

### 6.3 Rol de Ansible para Patroni (tareas principales)

```yaml
# roles/patroni/tasks/main.yml
- name: Instalar Patroni y dependencias
  ansible.builtin.dnf:
    name: ["patroni", "patroni-etcd"]
    state: present

- name: Directorio de configuración y TLS
  ansible.builtin.file:
    path: /etc/patroni/tls
    state: directory
    owner: postgres
    group: postgres
    mode: "0700"

- name: Plantilla de patroni.yml
  ansible.builtin.template:
    src: patroni.yml.j2
    dest: /etc/patroni/patroni.yml
    owner: postgres
    group: postgres
    mode: "0600"
  notify: recargar patroni

- name: Credenciales desde el gestor de secretos en el entorno del servicio (archivo protegido)
  ansible.builtin.template:
    src: patroni.env.j2
    dest: /etc/patroni/patroni.env
    owner: postgres
    group: postgres
    mode: "0600"
  no_log: true
  vars:
    clave_superusuario: "{{ lookup('gestor_secretos', 'bd/' + cluster + '/postgres') }}"
    clave_replicacion: "{{ lookup('gestor_secretos', 'bd/' + cluster + '/replicador') }}"

- name: Servicio Patroni habilitado
  ansible.builtin.systemd:
    name: patroni
    enabled: true
    state: started
```

**Qué representa:** la construcción manual de S75D1 convertida en un rol idempotente: paquetes, plantilla con los parámetros de cada clúster, credenciales obtenidas en tiempo de ejecución del gestor de secretos y escritas con permisos restrictivos sin aparecer en los registros (`no_log`). El *lookup* `gestor_secretos` es ilustrativo (cada gestor de secretos tiene su complemento para Ansible).

### 6.4 Parches *rolling* de PostgreSQL

```yaml
# playbooks/parches_pg_rolling.yml (lógica principal)
- name: Actualización de versión menor de PostgreSQL, réplica a réplica y switchover al final
  hosts: "{{ cluster }}"
  serial: 1
  order: sorted
  pre_tasks:
    - name: Determinar el rol del nodo según Patroni
      ansible.builtin.uri:
        url: "https://{{ inventory_hostname }}:8008/patroni"
        validate_certs: true
        ca_path: /etc/patroni/tls/ca.crt
      register: estado
    - name: Saltar el líder en esta pasada (se actualiza al final tras un switchover)
      ansible.builtin.meta: end_host
      when: estado.json.role in ['primary', 'master']
  tasks:
    - name: Actualizar los paquetes de PostgreSQL en la réplica
      ansible.builtin.dnf:
        name: ["postgresql18-server", "postgresql18-contrib"]
        state: latest
    - name: Reiniciar PostgreSQL mediante Patroni
      ansible.builtin.command: patronictl -c /etc/patroni/patroni.yml restart {{ cluster }} {{ inventory_hostname_short }} --force
    - name: Esperar a que la réplica vuelva a streaming sin retraso
      ansible.builtin.shell: patronictl -c /etc/patroni/patroni.yml list -f json
      register: lista
      until: >-
        (lista.stdout | from_json | selectattr('Member', 'equalto', inventory_hostname_short) | first).State in ['streaming', 'running']
      retries: 30
      delay: 10
# Después: switchover controlado a una réplica ya actualizada (patronictl switchover) y misma tarea sobre el antiguo líder
```

**Qué representa:** el procedimiento de actualización *rolling* (S56D3) automatizado: una réplica cada vez, reinicio coordinado por Patroni, espera a que se recupere y, al final, switchover para actualizar el antiguo primario con una interrupción de segundos. Los nombres de los campos de la salida JSON de `patronictl` y de los roles dependen de la versión de Patroni y deben comprobarse.

### 6.5 Canalización de migraciones de esquema

```yaml
# .ci/migraciones.yml (conceptual)
etapas: [lint, prueba, preproduccion, produccion]

lint:
  script:
    - squawk db/migrations/*.sql                       # detecta bloqueos peligrosos (S71D1)
    - ./scripts/comprobar_comentarios_clasificacion.sh # tablas nuevas con clasificación (S71D5)

prueba:
  servicios: [postgres:18]
  script:
    - flyway -url=jdbc:postgresql://postgres/prueba migrate
    - ./scripts/pruebas_integracion.sh

preproduccion:
  script:
    - export FLYWAY_PASSWORD=$(gestor-secretos leer bd/preprod/catalogo/despliegue)
    - flyway -url=jdbc:postgresql://pg-catalogo-eu-rw.preprod/catalogo migrate

produccion:
  aprobacion_manual: true
  ventana: calendario_cambios
  script:
    - export FLYWAY_PASSWORD=$(gestor-secretos leer bd/prod/catalogo/despliegue)
    - flyway -url=jdbc:postgresql://pg-catalogo-eu-rw.prod/catalogo migrate
    - ./scripts/registrar_cambio.sh "$CI_PIPELINE_ID"  # enlace con el registro de cambio y la auditoría DDL (S72D2)
```

**Qué representa:** las migraciones de S75D3 pasan siempre por la misma cadena: linting de patrones peligrosos y de clasificación, prueba en una base de datos efímera, preproducción y producción con aprobación y ventana; el registro automático permite conciliar después la auditoría DDL con los cambios aprobados.

### 6.6 Verificación diaria automatizada

| Comprobación | Origen | Umbral / acción |
|---|---|---|
| Último backup correcto y verificado por base de datos | Herramienta de backup / RMAN | > 26 h → ticket SEV3 |
| Retraso de réplicas y del DR | `pg_stat_replication`, `V$DATAGUARD_STATS` | > objetivo → alerta |
| Espacio y días hasta agotamiento | Métricas (S71D3) | < 30 días → ticket |
| Edad de XID y secuencias | Catálogo (S71D3 §6.2) | > 50 % → ticket |
| Caducidad de certificados | Certificados de servidor y pooler | < 30 días → renovación automática; fallo → ticket |
| Conformidad con la línea base | Controles (S72D1) | Desviación → ticket o excepción |
| Informe de evidencias | Todas las anteriores | Archivado diario en el repositorio de evidencias (S72D2) |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Cobertura | Infraestructura, configuración, esquemas, políticas y tareas recurrentes en código |
| Reproducibilidad | Prueba de reconstrucción en preproducción superada (E5.8) |
| Idempotencia | Ejecutar dos veces no produce cambios |
| Seguridad | Sin secretos en repositorios; políticas preventivas activas |
| Control | Revisiones obligatorias, aprobaciones en producción, registro de cambios enlazado |
| Detección de desviaciones | Ejecuciones periódicas en modo comprobación con tickets automáticos |
| Evidencias | Informes generados y archivados automáticamente |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Automatizar solo la creación y hacer los cambios a mano | Desviación entre el código y la realidad |
| Contraseñas en variables o en el estado de Terraform sin cifrar | Exposición de secretos |
| Roles no idempotentes | Ejecuciones con efectos inesperados |
| Aplicar en todos los nodos a la vez | Caída del clúster por un error de configuración |
| Canalizaciones sin políticas ni revisiones | Cambios inseguros automatizados más rápido |
| No probar la reconstrucción | Automatización incompleta descubierta en un desastre |
| Duplicar la configuración de PostgreSQL entre Ansible y Patroni | Valores contradictorios |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S75D6 Implementación | Evidencia de que la plataforma se construyó con código y es reproducible |
| S76 | HA, backups, recuperación y monitorización desplegados con estos roles y módulos |
| S77D3 Auditoría | Evidencias automáticas y registro de cambios |
| S77D5 Documentación | Documentación como código en el mismo flujo |

---

## 10. Referencias

- Bash y Python: S53–S54 · Git: S55 · Ansible: S56 · Terraform: S63 · Gestión de cambios: S71D1 · Cumplimiento como código: S72D3
- [Terraform — Modules](https://developer.hashicorp.com/terraform/language/modules)
- [Ansible — Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Open Policy Agent — Policy Language (Rego)](https://www.openpolicyagent.org/docs/latest/policy-language/)
- [Patroni — patronictl](https://patroni.readthedocs.io/en/latest/patronictl.html)
- [Flyway — documentación](https://documentation.red-gate.com/flyway) · [Squawk — linter de migraciones PostgreSQL](https://squawkhq.com/)

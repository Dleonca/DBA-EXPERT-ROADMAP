# Semana 56 · Día 2 — Automatización e infraestructura como código: Inventarios

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Inventarios de Ansible para plataformas de bases de datos
> **Tecnologías:** ansible-core 2.15+; inventarios estáticos (INI/YAML) y dinámicos (plugins de inventario: `amazon.aws.aws_ec2`, `azure.azcollection.azure_rm`, `google.cloud.gcp_compute`, `oracle.oci.oci`, `constructed`...). Los nombres de los plugins dependen de las colecciones instaladas.

---

## 1. Introducción

### 1.1 Definición

El **inventario** de Ansible es la definición de **qué servidores** se gestionan, **cómo se agrupan** y **qué variables** tiene cada uno o cada grupo. Puede ser **estático** (archivos INI o YAML mantenidos en Git) o **dinámico** (generado en el momento de la ejecución a partir de una fuente externa: nube, CMDB, hipervisor, API).

### 1.2 Propósito

- **Seleccionar** sobre qué servidores actúa cada playbook (todos los PostgreSQL de producción, solo las réplicas de un clúster, un único host).
- **Modelar** la plataforma: entornos, motores, clústeres, roles, centros de datos.
- **Asociar variables** a cada grupo y host (versión de PostgreSQL, tamaño de memoria compartida, nombre del clúster Patroni, `ORACLE_SID`).
- **Separar entornos** para evitar actuar sobre producción por error.

### 1.3 Importancia y contexto

Un playbook correcto aplicado sobre el **grupo equivocado** es un incidente. El inventario es la pieza que decide el alcance de cada acción, y su diseño refleja la arquitectura de la plataforma de bases de datos. Además, para el DBA el inventario de Ansible suele estar estrechamente relacionado con el **inventario de bases de datos** (S54D1, S54D4) y con la CMDB: idealmente, una sola fuente de verdad.

---

## 2. Fundamentos y conceptos

### 2.1 Hosts y grupos

| Concepto | Descripción |
|---|---|
| **Host** | Un nodo gestionado, identificado por nombre (resoluble) o con `ansible_host` |
| **Grupo** | Conjunto de hosts (`postgresql`, `produccion`, `pg_erp`) |
| **Grupo hijo** (`children`) | Grupo contenido en otro: permite jerarquías |
| **`all`** | Grupo implícito con todos los hosts |
| **`ungrouped`** | Hosts sin grupo explícito |
| Un host puede estar en **varios grupos** | Por ejemplo `db01` en `postgresql`, `produccion`, `pg_erp` y `cpd_madrid` |

### 2.2 Formatos estáticos

**INI:**

```ini
[pg_erp]
db01.example.com
db02.example.com
db03.example.com ansible_host=10.20.1.13

[pg_crm]
db11.example.com
db12.example.com

[postgresql:children]
pg_erp
pg_crm

[produccion:children]
postgresql
```

**YAML (equivalente):**

```yaml
all:
  children:
    produccion:
      children:
        postgresql:
          children:
            pg_erp:
              hosts:
                db01.example.com:
                db02.example.com:
                db03.example.com:
                  ansible_host: 10.20.1.13
            pg_crm:
              hosts:
                db11.example.com:
                db12.example.com:
```

YAML es más explícito para estructuras anidadas y variables; INI es más compacto. Ambos son equivalentes.

### 2.3 Variables de conexión

| Variable | Uso |
|---|---|
| `ansible_host` | Dirección real (IP o nombre) si difiere del nombre del inventario |
| `ansible_port` | Puerto SSH |
| `ansible_user` | Usuario de conexión |
| `ansible_become`, `ansible_become_user` | Escalado de privilegios |
| `ansible_python_interpreter` | Intérprete de Python remoto |
| `ansible_connection` | Tipo de conexión (`ssh`, `local`, `community.docker.docker`...) |
| `ansible_ssh_common_args` | Opciones SSH (por ejemplo, salto por un bastión con `ProxyJump`) |

### 2.4 Variables de grupo y de host en archivos

```text
inventarios/produccion/
├── hosts.yml
├── group_vars/
│   ├── all.yml                 # todos los hosts del inventario
│   ├── postgresql.yml          # todos los PostgreSQL
│   ├── pg_erp.yml              # clúster ERP
│   └── produccion/             # un directorio por grupo admite varios archivos
│       ├── main.yml
│       └── vault.yml           # secretos cifrados (día 4)
└── host_vars/
    └── db03.example.com.yml    # particularidades de un host
```

Ansible carga automáticamente `group_vars/<grupo>` y `host_vars/<host>` situados junto al inventario (o junto al playbook). Es preferible a poner variables dentro del archivo de hosts.

---

## 3. Arquitectura: diseño de inventarios para bases de datos

### 3.1 Dimensiones de agrupación

| Dimensión | Grupos de ejemplo | Para qué |
|---|---|---|
| **Entorno** | `desarrollo`, `pruebas`, `preproduccion`, `produccion` | Separar y limitar el alcance |
| **Motor** | `postgresql`, `oracle` | Aplicar roles específicos |
| **Versión** | `pg16`, `pg17`, `ora19`, `ora23` | Actualizaciones y diferencias de configuración |
| **Clúster / sistema** | `pg_erp`, `pg_crm`, `ora_fact` | Operaciones por clúster (rolling, switchover) |
| **Función en la arquitectura** | `etcd`, `haproxy`, `pgbouncer`, `pgbackrest_repo` | Componentes del ecosistema (S46, S50) |
| **Ubicación** | `cpd_madrid`, `cpd_barcelona`, `cloud_eu_west` | DR, red, ventanas |
| **Criticidad (tier)** | `tier0`, `tier1`, `tier2` | Políticas (backups, ventanas, aprobaciones) |

### 3.2 Un inventario por entorno

```text
inventarios/
├── desarrollo/
├── pruebas/
├── preproduccion/
└── produccion/
```

| Ventaja | Explicación |
|---|---|
| **Aislamiento** | Un playbook ejecutado con el inventario de pruebas no puede alcanzar producción |
| **Variables por entorno** | `group_vars/all.yml` de cada entorno define sus valores |
| **Permisos** | El acceso al inventario (y credenciales) de producción puede restringirse |

La alternativa (un solo inventario con grupos por entorno) obliga a usar `--limit` correctamente siempre; un olvido aplica el cambio a todos los entornos.

### 3.3 Roles dinámicos frente a grupos estáticos

En un clúster con failover automático (Patroni, Data Guard), **el primario cambia**. Un grupo estático `pg_erp_primario` queda **obsoleto** tras el primer failover. Opciones:

| Opción | Descripción |
|---|---|
| **No modelar el rol en el inventario** | El inventario define el clúster; el playbook **descubre el rol** en tiempo de ejecución (API de Patroni, `pg_is_in_recovery()`, `V$DATABASE.DATABASE_ROLE`) y crea grupos con `group_by` |
| **Inventario dinámico** | Un plugin o script consulta Patroni/DCS y genera grupos `primario`/`replica` al ejecutar |

El rol se determina **en el momento de actuar**, nunca a partir de un dato escrito a mano.

### 3.4 Inventarios dinámicos

| Fuente | Plugin / mecanismo |
|---|---|
| AWS EC2 | `amazon.aws.aws_ec2` (grupos por etiquetas, región, tipo) |
| Azure | `azure.azcollection.azure_rm` |
| Google Cloud | `google.cloud.gcp_compute` |
| Oracle Cloud | `oracle.oci.oci` |
| VMware | `community.vmware.vmware_vm_inventory` |
| CMDB / API propia | Script de inventario (JSON) o plugin personalizado |
| Composición | `constructed`: crea grupos y variables a partir de otras variables y facts |

Ventaja: el inventario refleja la realidad sin mantenimiento manual. Riesgo: depende de que las **etiquetas/metadatos** de origen sean correctos (un servidor mal etiquetado puede entrar en el grupo equivocado).

---

## 4. Funcionamiento interno

### 4.1 Combinación de fuentes

- Se pueden indicar **varios inventarios** (`-i a -i b` o un directorio): Ansible los combina.
- Un **directorio** de inventario puede contener archivos estáticos, configuraciones de plugins dinámicos y `group_vars`/`host_vars`; se procesan en orden alfabético.
- El plugin `constructed` se aplica después, creando grupos a partir de variables ya cargadas.

### 4.2 Patrones de selección de hosts

| Patrón | Selecciona |
|---|---|
| `postgresql` | Grupo |
| `postgresql:oracle` (o `postgresql,oracle`) | Unión |
| `postgresql:&produccion` | Intersección |
| `postgresql:!pg_crm` | Exclusión |
| `db0*` | Comodín sobre nombres |
| `~db0[1-3]\.example\.com` | Expresión regular |
| `pg_erp[0]` | Primer host del grupo |

Se usan en `hosts:` del playbook y en `--limit` en la línea de comandos. `--limit` **reduce** el alcance de lo que dice el playbook; nunca lo amplía.

### 4.3 Comprobar el inventario antes de actuar

```bash
ansible-inventory -i inventarios/produccion --graph postgresql
ansible-inventory -i inventarios/produccion --host db01.example.com     # variables resultantes
ansible-inventory -i inventarios/produccion --list > /tmp/inventario.json
ansible-playbook -i inventarios/produccion playbooks/x.yml --list-hosts --limit pg_erp
```

`--list-hosts` muestra exactamente sobre qué hosts actuaría un playbook: **comprobación obligatoria** antes de operaciones en producción.

### 4.4 Grupos en tiempo de ejecución: `group_by`

```yaml
- name: Clasificar nodos por rol según Patroni
  hosts: pg_erp
  gather_facts: false
  tasks:
    - name: Consultar el rol del nodo
      ansible.builtin.uri:
        url: "http://{{ ansible_host | default(inventory_hostname) }}:8008/patroni"
        return_content: true
      register: patroni
      delegate_to: localhost

    - name: Crear grupos rol_primary / rol_replica
      ansible.builtin.group_by:
        key: "rol_{{ 'primary' if patroni.json.role in ['master', 'primary'] else 'replica' }}"
```

Las plays posteriores del mismo playbook pueden usar `hosts: rol_replica` o `hosts: rol_primary`. (Los valores exactos del campo `role` dependen de la versión de Patroni.)

---

## 5. Conceptos técnicos importantes

### 5.1 Inventario de Ansible e inventario de bases de datos

| Aspecto | Inventario de Ansible | Inventario DBA / CMDB |
|---|---|---|
| Unidad | Host (servidor) | Instancia / base de datos / servicio |
| Contenido | Cómo conectarse y qué configurar | Propietario, criticidad, RPO/RTO, versión, aplicación |
| Uso | Automatización | Gestión, informes, auditoría |

Mantenerlos por separado y a mano produce **discrepancias** (servidores sin backup porque no estaban en un inventario, S52D1). Opciones: generar el inventario de Ansible desde la CMDB (dinámico), o generar la información de la CMDB desde el inventario versionado; en todo caso, **una fuente de verdad** y conciliación periódica.

### 5.2 Hosts con varias instancias

Un servidor puede alojar **varias instancias** (varios clústeres PostgreSQL en distintos puertos, varias bases de datos Oracle con distintos `ORACLE_SID`). El inventario modela hosts; las instancias se describen como **variables** (listas) del host o del grupo:

```yaml
# host_vars/dbora01.example.com.yml
oracle_bases:
  - sid: FACT
    oracle_home: /u01/app/oracle/product/19.0.0/dbhome_1
    servicio: fact_rw
  - sid: RRHH
    oracle_home: /u01/app/oracle/product/19.0.0/dbhome_1
    servicio: rrhh_rw
```

### 5.3 Seguridad del inventario

- El inventario revela la topología de la plataforma: tratarlo como información **interna**.
- **No** incluir contraseñas en claro (ni en `hosts.yml` ni en `group_vars`): usar Vault o un gestor externo (día 4).
- Restringir quién puede ejecutar con el inventario de producción.

### 5.4 Errores frecuentes

| Error | Consecuencia | Prevención |
|---|---|---|
| Playbook con `hosts: all` | Afecta a todo el inventario | Grupos explícitos; `--list-hosts` |
| Olvidar `--limit` en un inventario compartido entre entornos | Cambio en producción no previsto | Inventario por entorno |
| Grupo estático "primario" | Actuar sobre la réplica pensando que es el primario tras un failover | Descubrir el rol en ejecución |
| Variables duplicadas en varios niveles | Valor efectivo inesperado | `ansible-inventory --host`, convenciones (día 4) |
| Hosts que faltan en el inventario | Servidores sin configurar, sin parches o sin backup | Conciliación con la CMDB y el descubrimiento |

---

## 6. Ejemplos ilustrativos

### 6.1 Inventario de producción para una plataforma mixta

```yaml
# inventarios/produccion/hosts.yml
all:
  vars:
    entorno: produccion
  children:
    postgresql:
      children:
        pg_erp:
          hosts:
            db01.example.com: { ansible_host: 10.20.1.11, cpd: madrid }
            db02.example.com: { ansible_host: 10.20.1.12, cpd: madrid }
            db03.example.com: { ansible_host: 10.40.1.13, cpd: barcelona }
        pg_crm:
          hosts:
            db11.example.com: { ansible_host: 10.20.2.11, cpd: madrid }
            db12.example.com: { ansible_host: 10.40.2.12, cpd: barcelona }
    etcd:
      hosts:
        etcd01.example.com:
        etcd02.example.com:
        etcd03.example.com:
    haproxy:
      hosts:
        lb01.example.com:
        lb02.example.com:
    pgbackrest_repo:
      hosts:
        backup01.example.com:
    oracle:
      children:
        ora_fact:
          hosts:
            dbora01.example.com:
            dbora02.example.com:
```

```yaml
# inventarios/produccion/group_vars/pg_erp.yml
patroni_scope: pg-erp
pg_version: 17
pg_shared_buffers: 32GB
pgbackrest_stanza: pg-erp
tier: 0
```

**Qué representa:** grupos por motor, por clúster y por componente del ecosistema de HA, variables propias de cada clúster en `group_vars`, y la ubicación como variable del host (útil para crear grupos por CPD con `constructed`).

### 6.2 Grupos derivados con el plugin `constructed`

```yaml
# inventarios/produccion/zz_constructed.yml   (se procesa después de hosts.yml)
plugin: ansible.builtin.constructed
strict: false
use_vars_plugins: true          # necesario para ver variables de group_vars/host_vars (tier, pg_version)
keyed_groups:
  - key: cpd
    prefix: cpd                 # → cpd_madrid, cpd_barcelona
  - key: tier
    prefix: tier                # → tier_0, tier_1 ...
groups:
  pg17: pg_version is defined and pg_version | int == 17
```

**Qué representa:** grupos que se derivan automáticamente de variables (CPD, tier, versión), sin mantenerlos a mano; permiten, por ejemplo, aplicar una actualización solo a `pg17:&cpd_barcelona`.

### 6.3 Inventario dinámico en AWS

```yaml
# inventarios/cloud/aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions: [eu-west-1]
filters:
  tag:Plataforma: bases-de-datos
  instance-state-name: running
keyed_groups:
  - key: tags.Motor
    prefix: motor               # → motor_postgresql
  - key: tags.Entorno
    prefix: entorno             # → entorno_produccion
  - key: tags.Cluster
    prefix: cluster
hostnames:
  - private-dns-name
compose:
  ansible_host: private_ip_address
```

**Qué representa:** los servidores se descubren a partir de sus **etiquetas** en la nube; la calidad del inventario depende de la disciplina en el etiquetado (las credenciales de AWS se toman del entorno o del rol de la instancia, nunca del archivo).

### 6.4 Comprobaciones previas a una operación

```bash
ansible-inventory -i inventarios/produccion --graph pg_erp
# @pg_erp:
#   |--db01.example.com
#   |--db02.example.com
#   |--db03.example.com

ansible-playbook -i inventarios/produccion playbooks/postgresql_actualizar_menor.yml \
  --limit 'pg_erp:&cpd_barcelona' --list-hosts
#   playbook: playbooks/postgresql_actualizar_menor.yml
#     play #1 (pg_erp): Actualización menor   TAGS: []
#       pattern: ['pg_erp']
#       hosts (1):
#         db03.example.com
```

**Qué representa:** antes de actuar se verifica exactamente qué hosts quedarán afectados por la combinación del playbook y del `--limit`.

### 6.5 Script de inventario desde una CMDB (esquema)

```python
#!/opt/dba/venv/bin/python
"""Inventario dinámico de Ansible a partir de la CMDB (formato JSON de scripts de inventario)."""
import json
import sys
import httpx

def construir() -> dict:
    r = httpx.get("https://cmdb.interno.example.com/api/v1/servidores?plataforma=bd", timeout=30)
    r.raise_for_status()
    inv = {"_meta": {"hostvars": {}}, "all": {"children": []}}
    for s in r.json():
        for grupo in (s["motor"], f"cluster_{s['cluster']}", f"entorno_{s['entorno']}"):
            inv.setdefault(grupo, {"hosts": []})["hosts"].append(s["fqdn"])
        inv["_meta"]["hostvars"][s["fqdn"]] = {"ansible_host": s["ip"], "tier": s["tier"]}
    return inv

if __name__ == "__main__":
    if "--list" in sys.argv:
        print(json.dumps(construir()))
    else:                      # --host <nombre>: no necesario gracias a _meta
        print(json.dumps({}))
```

**Qué representa:** el inventario se genera desde la fuente de verdad corporativa; Ansible lo ejecuta con `-i cmdb_inventario.py`. (En proyectos nuevos se recomienda escribir un plugin de inventario en lugar de un script.)

---

## 7. Inventarios para PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Unidad típica | Clúster Patroni (3 nodos) + etcd + HAProxy/PgBouncer | Servidor con una o varias bases de datos; RAC (varios nodos por base de datos); Data Guard (primaria + standby) |
| Variables de grupo | `patroni_scope`, `pg_version`, parámetros, stanza de pgBackRest | `oracle_home`, `oracle_sid`/lista de bases de datos, servicios, configuración del Broker |
| Rol dinámico | API de Patroni / `pg_is_in_recovery()` | `V$DATABASE.DATABASE_ROLE`, `dgmgrl show configuration` |
| Varias instancias por host | Varios clústeres (puertos) | Varios `ORACLE_SID` y `ORACLE_HOME` |

---

## 8. Enfoque profesional DBA

- **Un inventario por entorno**; producción explícita y con acceso restringido.
- **Agrupar por** entorno, motor, versión, clúster, función, ubicación y criticidad; derivar grupos con `constructed`.
- **Variables en `group_vars`/`host_vars`**, nunca secretos en claro.
- **No modelar roles dinámicos** (primario/réplica) de forma estática: descubrirlos en ejecución.
- **Una fuente de verdad** con la CMDB / inventario DBA; conciliación periódica.
- **Verificar el alcance** (`--graph`, `--list-hosts`) antes de cada operación en producción.
- **Versionar el inventario** en Git con revisión por PR.

---

## 9. Consideraciones técnicas

- **Los inventarios dinámicos** dependen de la calidad de las etiquetas y de la disponibilidad de la fuente.
- **Las variables definidas en varios lugares** siguen reglas de precedencia (día 4).
- **Los nombres de host** deben ser estables y únicos.
- **El orden de procesamiento** en un directorio de inventario es alfabético (relevante para `constructed`).
- **`hosts: all`** y patrones amplios son peligrosos en inventarios grandes.
- **Los plugins de inventario** requieren sus colecciones y bibliotecas Python (por ejemplo, `boto3` para AWS).

---

## 10. Resumen conceptual

- El **inventario** define **qué hosts** se gestionan, **cómo se agrupan** y **qué variables** tienen; es **estático** (INI/YAML) o **dinámico** (plugins, scripts).
- **Grupos** y **grupos hijos** modelan la plataforma: entorno, motor, versión, clúster, función, ubicación, tier.
- **`group_vars`** y **`host_vars`** asocian variables; **variables de conexión** (`ansible_host`, `ansible_user`...).
- **Patrones** (`:`, `:&`, `:!`) y **`--limit`** seleccionan hosts; **`ansible-inventory --graph`** y **`--list-hosts`** verifican el alcance.
- **Roles dinámicos** (primario/réplica) se descubren en ejecución (`group_by`, inventario dinámico).
- Buenas prácticas: **un inventario por entorno**, **una fuente de verdad**, **sin secretos**, versionado y revisado.

---

## 11. Referencias y documentación

- [Ansible — How to build your inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)
- [Ansible — Working with dynamic inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_dynamic_inventory.html)
- [Ansible — Patterns: targeting hosts and groups](https://docs.ansible.com/ansible/latest/inventory_guide/intro_patterns.html)
- [Ansible — constructed inventory plugin](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/constructed_inventory.html)
- [Ansible — ansible-inventory](https://docs.ansible.com/ansible/latest/cli/ansible-inventory.html)
- [amazon.aws.aws_ec2 inventory plugin](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html)
- [Patroni — REST API](https://patroni.readthedocs.io/en/latest/rest_api.html)

# Semana 63 · Día 1 — Cloud, migraciones y seguridad empresarial: Terraform

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Terraform: infraestructura como código declarativa para plataformas de bases de datos
> **Tecnologías:** Terraform 1.6+ (licencia BUSL desde la 1.6; algunas funciones requieren versiones posteriores, se indica), OpenTofu (bifurcación de código abierto, compatible en gran medida), HCL; proveedores de AWS, Azure, OCI, Kubernetes y PostgreSQL.

---

## 1. Introducción

### 1.1 Definición

**Terraform** es una herramienta de **infraestructura como código** (IaC) que permite describir en archivos de texto (lenguaje **HCL**, *HashiCorp Configuration Language*) el **estado deseado** de la infraestructura —redes, máquinas, bases de datos gestionadas, claves, permisos, alarmas— y **crearla, modificarla y destruirla** a través de las API de los proveedores (AWS, Azure, OCI, Kubernetes, etc.). Calcula un **plan** con las diferencias entre lo declarado y lo existente, y lo aplica respetando las **dependencias** entre recursos. **OpenTofu** es una bifurcación de código abierto mantenida por la Linux Foundation, compatible con la mayoría de configuraciones de Terraform.

### 1.2 Propósito

Para el DBA, Terraform es la forma de gestionar **como código** todo lo que rodea a las bases de datos en la nube:

- Instancias y clústeres gestionados (RDS, Aurora, Flexible Server, Autonomous Database), parámetros, réplicas y configuración de backups.
- Redes, grupos de seguridad, endpoints privados, DNS (S62D5).
- Claves de cifrado, secretos, roles y políticas de IAM (S62D4).
- Monitorización y alarmas (S61D5), copias en AWS Backup (S61D3).
- Incluso objetos dentro de la base de datos (roles, privilegios) con proveedores específicos.

### 1.3 Importancia y contexto

Las semanas 55–56 introdujeron Git y Ansible (configuración de servidores); las semanas 61–62 mostraron los servicios cloud con la CLI. Terraform completa el cuadro: **aprovisionamiento declarativo** de infraestructura cloud, versionado y revisado. Esta semana cubre Terraform (hoy), proveedores (día 2), variables (día 3), estado (día 4) y módulos (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Elementos del lenguaje

| Elemento | Bloque | Función |
|---|---|---|
| **Proveedor** | `provider "aws" {}` | Plugin que traduce la configuración en llamadas a una API (día 2) |
| **Recurso** | `resource "aws_db_instance" "erp" {}` | Objeto gestionado (crear, modificar, destruir) |
| **Fuente de datos** | `data "aws_vpc" "principal" {}` | Lectura de objetos existentes no gestionados por esta configuración |
| **Variable de entrada** | `variable "entorno" {}` | Parámetro de la configuración (día 3) |
| **Valor local** | `locals {}` | Expresiones intermedias con nombre |
| **Salida** | `output "endpoint" {}` | Valor expuesto tras aplicar (para otras configuraciones o personas) |
| **Módulo** | `module "bd_erp" {}` | Agrupación reutilizable de recursos (día 5) |
| **Bloque terraform** | `terraform {}` | Versión requerida, proveedores, backend del estado (día 4) |

### 2.2 Flujo de trabajo

```text
 Escribir (.tf) → terraform fmt / validate
       ▼
 terraform init      descarga proveedores y módulos, configura el backend del estado
       ▼
 terraform plan      lee el estado + consulta las API (refresh) → calcula diferencias
                     + crear   ~ modificar en el sitio   -/+ reemplazar (destruir y crear)   - destruir
       ▼
 Revisión del plan (PR)  ← el paso más importante para bases de datos
       ▼
 terraform apply     ejecuta el plan (idealmente el plan guardado y revisado: terraform apply plan.out)
       ▼
 Estado actualizado (terraform.tfstate en un backend remoto)
```

### 2.3 Declarativo y gráfico de dependencias

- Terraform construye un **grafo** de dependencias a partir de las **referencias** entre recursos (`aws_db_instance.erp.endpoint` usado en otro recurso crea una dependencia implícita); `depends_on` declara dependencias que no se deducen de referencias.
- Los recursos independientes se crean **en paralelo**; los dependientes, en orden.
- El orden de los bloques en los archivos **no** importa.

### 2.4 Comandos principales

| Comando | Función |
|---|---|
| `terraform init` | Inicializar (proveedores, módulos, backend) |
| `terraform fmt` / `validate` | Formato y validación sintáctica/semántica |
| `terraform plan [-out=plan.out]` | Calcular cambios (y guardarlos) |
| `terraform apply [plan.out]` | Aplicar |
| `terraform destroy` | Destruir todo lo gestionado (peligroso) |
| `terraform show` | Mostrar el estado o un plan guardado |
| `terraform output` | Ver salidas |
| `terraform plan -refresh-only` | Detectar desviaciones respecto a la realidad sin proponer cambios de configuración |
| `terraform import` / bloques `import` (1.5+) | Incorporar recursos existentes |
| `terraform state ...` | Operaciones sobre el estado (día 4) |
| `terraform test` (1.6+) | Pruebas de módulos (día 5) |

---

## 3. Arquitectura

### 3.1 Componentes

```text
 Archivos .tf (Git) ──► Terraform CLI (núcleo)
                           ├── Analiza HCL, evalúa expresiones, construye el grafo
                           ├── Proveedores (plugins, binarios separados, versionados)
                           │      └── API de AWS / Azure / OCI / Kubernetes / PostgreSQL
                           └── Estado (backend remoto: S3, Azure Blob, OCI Object Storage, HCP Terraform...)
                                  mapea recursos declarados ↔ objetos reales (IDs, atributos)
```

### 3.2 Terraform frente a otras herramientas

| Herramienta | Enfoque | Uso |
|---|---|---|
| **Terraform / OpenTofu** | Declarativo, multiproveedor, con estado | Aprovisionamiento de infraestructura cloud |
| CloudFormation / CDK (AWS), Bicep/ARM (Azure), Resource Manager (OCI, basado en Terraform) | Declarativo, específico de un proveedor | Equipos centrados en un único proveedor |
| Pulumi / CDKTF | Infraestructura con lenguajes de programación | Equipos de desarrollo |
| **Ansible** (S56) | Configuración de servidores (y orquestación) | Configuración dentro de las máquinas; complemento de Terraform |
| Crossplane / operadores (S59) | Recursos cloud como objetos de Kubernetes (reconciliación continua) | Plataformas basadas en Kubernetes |

Combinación habitual: **Terraform** crea la red, las instancias y los servicios gestionados; **Ansible** configura las máquinas (si las hay); **operadores/GitOps** gestionan lo que vive en Kubernetes.

### 3.3 Organización de un repositorio de infraestructura de bases de datos

```text
infra-bases-datos/
├── modulos/                       # módulos reutilizables (día 5)
│   ├── postgres-rds/
│   ├── postgres-azure-flexible/
│   └── oracle-autonomous/
├── entornos/
│   ├── produccion/
│   │   ├── red/                   # una configuración raíz = un estado (día 4)
│   │   ├── bd-erp/
│   │   └── bd-crm/
│   └── preproduccion/
│       └── ...
└── .github/workflows/terraform.yml   # plan en PR, apply tras aprobación
```

Dividir en **configuraciones raíz** pequeñas (por entorno y componente) limita el **radio de impacto** de un error y acelera los planes.

---

## 4. Funcionamiento interno

### 4.1 Cálculo del plan

1. **Refresh**: Terraform consulta a la API el estado real de cada recurso del estado.
2. **Comparación**: compara la configuración con el estado actualizado.
3. **Acciones** por recurso: crear, actualizar en el sitio, **reemplazar** (si cambia un argumento que la API no permite modificar, como el identificador, la zona o el cifrado de una base de datos) o destruir.
4. Muestra el plan con los atributos afectados; los valores desconocidos hasta aplicar aparecen como `(known after apply)`.

**Para bases de datos, la acción `-/+` (reemplazar) significa destruir la base de datos y crear otra vacía**: es el riesgo principal de gestionar bases de datos con Terraform.

### 4.2 Meta-argumentos de ciclo de vida

| Meta-argumento | Efecto | Uso en bases de datos |
|---|---|---|
| `lifecycle { prevent_destroy = true }` | `plan`/`apply` fallan si el plan destruye el recurso | **Obligatorio** en bases de datos de producción |
| `lifecycle { ignore_changes = [...] }` | Ignora diferencias en ciertos atributos | Atributos cambiados por el servicio o por otros procesos (por ejemplo, `engine_version` con actualizaciones menores automáticas, tamaño de almacenamiento con autoescalado) |
| `lifecycle { create_before_destroy = true }` | Crea el reemplazo antes de destruir | Recursos auxiliares (grupos de parámetros) |
| `count` / `for_each` | Varias instancias de un recurso | Réplicas, varias bases de datos |
| `depends_on` | Dependencia explícita | Orden con recursos sin referencias directas |

### 4.3 Protecciones adicionales para bases de datos

| Protección | Nivel |
|---|---|
| `prevent_destroy` | Terraform |
| `deletion_protection = true` (AWS RDS), bloqueos de recursos (Azure), protecciones del servicio | Proveedor cloud (impide el borrado aunque Terraform lo intente) |
| `skip_final_snapshot = false` + `final_snapshot_identifier` | Instantánea final si llegara a destruirse |
| Revisión obligatoria de planes con destrucciones/reemplazos | Proceso (PR, políticas como código) |
| Estado separado para bases de datos | Organización (un error en la red no afecta al estado de las bases de datos) |
| Backups externos e inmutables (S61D3) | Última línea de defensa |

### 4.4 Desviaciones (*drift*)

- Cambios hechos fuera de Terraform (consola, CLI) aparecen como diferencias en el siguiente `plan`, que propondrá **revertirlos**.
- `terraform plan -refresh-only` muestra las desviaciones sin proponer cambios; permite decidir si incorporar el cambio a la configuración o revertirlo.
- Ejecutar planes periódicos (por ejemplo, diarios) en CI detecta desviaciones (mismo principio que GitOps, S59D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Terraform y el ciclo de vida de las bases de datos

| Operación | Con Terraform |
|---|---|
| Crear instancia/clúster, réplicas, parámetros, red, alarmas | Sí, idóneo |
| Cambiar clase, almacenamiento, parámetros | Sí (revisar si implica reinicio o reemplazo; `apply_immediately` según servicio) |
| Actualizar versión menor | Sí, o dejar que la gestione el servicio e ignorar el atributo |
| Actualizar versión mayor | Con cuidado (parámetros de "permitir actualización mayor", grupos de parámetros nuevos); preferible planificar como cambio específico o Blue/Green |
| Restaurar desde backup / PITR | Puede crearse un recurso nuevo con parámetros de restauración (por ejemplo, `snapshot_identifier`, `restore_to_point_in_time`); en incidentes suele hacerse con la CLI y luego incorporarse al código |
| Failover, switchover, promoción de réplicas | Operaciones imperativas: CLI/runbooks; reflejar después el nuevo estado en el código |
| Esquema de la aplicación | **No**: herramientas de migraciones (S55D4) |
| Roles y privilegios dentro de la base de datos | Posible con el proveedor `postgresql` (día 2), con precauciones |

### 5.2 Licencia: Terraform y OpenTofu

- Desde la versión 1.6 (agosto de 2023), Terraform se distribuye con licencia **Business Source License (BUSL)**, que restringe ofrecerlo como servicio competidor; para el uso interno habitual no suele haber cambios, pero cada organización debe revisarlo.
- **OpenTofu** (licencia MPL 2.0) es la bifurcación comunitaria; mantiene compatibilidad con la mayoría de configuraciones y proveedores y añade funciones propias (por ejemplo, **cifrado del estado en el cliente**).
- Elegir uno y fijar la versión en el proyecto (`required_version`).

### 5.3 Flujo de trabajo en equipo

| Práctica | Implementación |
|---|---|
| Código en Git, cambios por PR | S55 |
| `plan` automático en el PR, visible para el revisor | GitHub Actions/GitLab CI, Atlantis, HCP Terraform |
| Revisión centrada en **destrucciones y reemplazos** | Comprobación automática que bloquea planes con `delete`/`replace` sobre bases de datos sin aprobación especial |
| `apply` del **plan revisado**, tras aprobación, desde el pipeline | No desde portátiles |
| Credenciales del pipeline por **federación OIDC** (sin claves almacenadas) | S62D4 |
| Análisis estático y políticas | `terraform validate`, `tflint`, Checkov/Trivy, OPA/Conftest o Sentinel (día 5) |

### 5.4 Secretos y Terraform

- Los valores de los recursos (incluidas contraseñas generadas o pasadas como argumentos) se guardan en el **estado** (día 4), aunque se marquen como `sensitive` (que solo los oculta en la salida).
- Alternativas: dejar que el servicio gestione la contraseña (por ejemplo, `manage_master_user_password` en RDS con Secrets Manager), usar autenticación con identidad cloud (S62D4), argumentos de **solo escritura** y valores **efímeros** (Terraform 1.10–1.11+: no se persisten en el estado), o leer secretos de un gestor en tiempo de ejecución.
- Proteger el estado como un secreto (cifrado, acceso restringido).

---

## 6. Ejemplos ilustrativos

### 6.1 Primera configuración: una instancia RDS PostgreSQL protegida

```hcl
# versions.tf
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}

provider "aws" {
  region = "eu-west-1"
  default_tags {
    tags = { sistema = "erp", entorno = "produccion", gestionado_por = "terraform" }
  }
}

# main.tf
data "aws_db_subnet_group" "datos" {
  name = "datos-privadas"
}

resource "aws_db_parameter_group" "pg17_erp" {
  name   = "pg17-erp"
  family = "postgres17"

  parameter {
    name         = "shared_preload_libraries"
    value        = "pg_stat_statements,pgaudit"
    apply_method = "pending-reboot"
  }
  parameter {
    name  = "log_min_duration_statement"
    value = "1000"
  }
  parameter {
    name  = "rds.force_ssl"
    value = "1"
  }
}

resource "aws_db_instance" "erp" {
  identifier     = "pg-erp-prod"
  engine         = "postgres"
  engine_version = "17.2"
  instance_class = "db.r7g.2xlarge"

  allocated_storage     = 500
  max_allocated_storage = 2000
  storage_type          = "gp3"
  iops                  = 12000
  storage_encrypted     = true
  kms_key_id            = aws_kms_key.rds_erp.arn

  multi_az               = true
  db_subnet_group_name   = data.aws_db_subnet_group.datos.name
  vpc_security_group_ids = [aws_security_group.bd_erp.id]
  publicly_accessible    = false

  username                    = "dba_admin"
  manage_master_user_password = true          # la contraseña la gestiona RDS en Secrets Manager
  parameter_group_name        = aws_db_parameter_group.pg17_erp.name

  backup_retention_period   = 14
  backup_window             = "01:00-02:00"
  maintenance_window        = "sun:03:00-sun:04:00"
  copy_tags_to_snapshot     = true
  deletion_protection       = true
  skip_final_snapshot       = false
  final_snapshot_identifier = "pg-erp-prod-final"

  performance_insights_enabled    = true
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  auto_minor_version_upgrade      = true

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [engine_version]          # las versiones menores las aplica el servicio
  }
}

output "erp_endpoint" {
  value = aws_db_instance.erp.address
}
```

**Qué representa:** la instancia de producción de S61D1 expresada como código: versionada, revisable y reproducible. Incluye triple protección contra borrado (Terraform, AWS e instantánea final), la contraseña gestionada por el servicio (no queda en el código ni en el estado) y dependencias implícitas (grupo de parámetros, clave KMS, grupo de seguridad definidos en otros recursos). Los argumentos y valores dependen de la versión del proveedor.

### 6.2 Plan y lectura de los símbolos

```text
$ terraform plan -out=plan.out

  # aws_db_parameter_group.pg17_erp will be updated in-place
  ~ resource "aws_db_parameter_group" "pg17_erp" {
      + parameter { name = "log_lock_waits", value = "1" ... }
    }

  # aws_db_instance.erp must be replaced
-/+ resource "aws_db_instance" "erp" {
      ~ availability_zone = "eu-west-1a" -> "eu-west-1b" # forces replacement
      ...
    }

│ Error: Instance cannot be destroyed
│   Resource aws_db_instance.erp has lifecycle.prevent_destroy set...
```

**Qué representa:** el plan distingue cambios en el sitio (`~`) de reemplazos (`-/+`) y señala el atributo que **fuerza** el reemplazo; `prevent_destroy` detiene el plan antes de que alguien pueda aplicar un reemplazo accidental de la base de datos de producción.

### 6.3 Importar una base de datos existente (Terraform 1.5+)

```hcl
import {
  to = aws_db_instance.crm
  id = "pg-crm-prod"
}

resource "aws_db_instance" "crm" {
  identifier     = "pg-crm-prod"
  engine         = "postgres"
  instance_class = "db.r7g.xlarge"
  # ... resto de argumentos ajustados hasta que el plan no muestre cambios
  lifecycle { prevent_destroy = true }
}
```

```bash
terraform plan -generate-config-out=generado.tf     # genera una configuración inicial a partir del recurso real
terraform plan                                       # objetivo: "No changes" antes de aplicar la importación
```

**Qué representa:** incorporar a Terraform una base de datos creada manualmente sin recrearla: se importa al estado y se ajusta la configuración hasta que el plan no proponga cambios. La generación de configuración es un punto de partida que debe revisarse.

### 6.4 Pipeline: plan en el PR y apply tras aprobación (GitHub Actions, extracto)

```yaml
jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    permissions: { id-token: write, contents: read, pull-requests: write }
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with: { role-to-assume: arn:aws:iam::123456789012:role/terraform-plan, aws-region: eu-west-1 }
      - uses: hashicorp/setup-terraform@v3
      - run: terraform -chdir=entornos/produccion/bd-erp init -input=false
      - run: terraform -chdir=entornos/produccion/bd-erp plan -input=false -out=plan.out
      - name: Bloquear destrucciones de bases de datos
        run: |
          terraform -chdir=entornos/produccion/bd-erp show -json plan.out \
          | jq -e '[.resource_changes[] | select(.type|test("db_instance|rds_cluster|postgresql_flexible|autonomous_database"))
                    | select(.change.actions|index("delete"))] | length == 0'
```

**Qué representa:** el plan se calcula en cada PR con credenciales temporales (federación OIDC, rol de solo planificación) y un control automático falla si el plan elimina o reemplaza bases de datos; el `apply` se ejecuta en otro trabajo, tras la aprobación del PR, con un rol distinto (S55D3, S62D4).

---

## 7. Terraform con PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Servicios gestionados | `aws_db_instance`/`aws_rds_cluster`, `azurerm_postgresql_flexible_server`, `oci_psql_db_system`, `google_sql_database_instance` | `aws_db_instance` (engine oracle-*), `oci_database_autonomous_database`, `oci_database_db_system`, recursos de Oracle Database@Azure |
| Objetos dentro de la base de datos | Proveedor `postgresql` (roles, bases de datos, privilegios, extensiones) | Proveedores comunitarios limitados; en general scripts/migraciones |
| En Kubernetes | Proveedores `kubernetes`/`helm` (operador, CR del clúster) | Oracle Database Operator (CR) |
| Herramienta nativa del proveedor | CloudFormation/Bicep | OCI Resource Manager (Terraform gestionado) |

---

## 8. Enfoque profesional DBA

- **Gestionar la infraestructura de bases de datos como código** con Terraform/OpenTofu, versionado y revisado.
- **Proteger las bases de datos** con `prevent_destroy`, protección del proveedor, instantánea final, estado separado y controles automáticos de planes.
- **Revisar cada plan** buscando reemplazos y destrucciones; aplicar solo el plan revisado desde el pipeline.
- **No guardar secretos** en el código ni (en lo posible) en el estado.
- **Detectar desviaciones** con planes periódicos e incorporar o revertir los cambios manuales.
- **Separar responsabilidades**: Terraform para la infraestructura; migraciones para el esquema; runbooks/CLI para operaciones imperativas (failover, PITR).

---

## 9. Consideraciones técnicas

- **Un reemplazo (`-/+`) de una base de datos** implica perder los datos si no hay protecciones.
- **Los valores sensibles** se almacenan en el estado.
- **Las operaciones imperativas** (failover, promoción) cambian el estado real: actualizar el código después.
- **`ignore_changes`** puede ocultar desviaciones relevantes si se usa en exceso.
- **Las versiones de los proveedores** cambian argumentos y comportamientos.
- **La licencia** de Terraform (BUSL) y la alternativa OpenTofu deben evaluarse.
- **`terraform destroy`** en el directorio equivocado puede ser catastrófico: estados separados y permisos.

---

## 10. Resumen conceptual

- **Terraform/OpenTofu** describe la infraestructura en **HCL** de forma **declarativa** y la gestiona mediante **proveedores** y un **estado**.
- Elementos: **recursos**, **fuentes de datos**, **variables**, **locals**, **salidas**, **módulos**, bloque `terraform`.
- Flujo: `init` → `plan` (crear, modificar, **reemplazar**, destruir) → **revisión** → `apply`; grafo de dependencias y paralelismo.
- Bases de datos: **`prevent_destroy`**, protección del proveedor, instantánea final, `ignore_changes` con criterio, contraseñas gestionadas por el servicio, **importación** de recursos existentes, **detección de desviaciones**.
- Trabajo en equipo: Git, PR con plan, controles automáticos de destrucciones, apply desde el pipeline con credenciales federadas.

---

## 11. Referencias y documentación

- [Terraform — Documentación](https://developer.hashicorp.com/terraform/docs)
- [Terraform — Language: Resources y lifecycle](https://developer.hashicorp.com/terraform/language/resources)
- [Terraform — CLI commands](https://developer.hashicorp.com/terraform/cli/commands)
- [Terraform — Import blocks](https://developer.hashicorp.com/terraform/language/import)
- [Terraform Registry — aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)
- [OpenTofu — Documentación](https://opentofu.org/docs/)
- [HashiCorp — Licencia BUSL (anuncio y FAQ)](https://www.hashicorp.com/license-faq)
- [GitHub Actions — Documentación (guía "Configuring OpenID Connect in Amazon Web Services")](https://docs.github.com/en/actions)

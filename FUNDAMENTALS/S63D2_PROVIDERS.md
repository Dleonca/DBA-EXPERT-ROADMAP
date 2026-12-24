# Semana 63 · Día 2 — Cloud, migraciones y seguridad empresarial: Providers

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Proveedores (providers) de Terraform: instalación, versiones, configuración, autenticación, alias y proveedores relevantes para bases de datos
> **Tecnologías:** Terraform 1.6+ / OpenTofu; proveedores `hashicorp/aws`, `hashicorp/azurerm`, `oracle/oci`, `hashicorp/google`, `hashicorp/kubernetes`, `hashicorp/helm`, `cyrilgdn/postgresql`, `hashicorp/random`, `hashicorp/tls`, `hashicorp/vault`. Versiones, recursos y argumentos cambian entre versiones de cada proveedor.

---

## 1. Introducción

### 1.1 Definición

Un **proveedor** (*provider*) de Terraform es un **plugin** (un binario independiente) que sabe comunicarse con una API concreta —un proveedor cloud, Kubernetes, una base de datos, un gestor de secretos— y expone a Terraform un conjunto de **tipos de recurso** y **fuentes de datos** con su esquema (argumentos y atributos). El núcleo de Terraform no sabe nada de RDS ni de Autonomous Database: delega en los proveedores la traducción de la configuración en llamadas a la API (crear, leer, actualizar, eliminar).

### 1.2 Propósito

- **Extender** Terraform a cualquier plataforma con API.
- **Versionar** de forma independiente la integración con cada plataforma.
- **Gestionar en una sola configuración** recursos de varias plataformas (por ejemplo, una base de datos en AWS, su DNS en otro proveedor, sus roles internos con el proveedor de PostgreSQL y su monitorización en Grafana).

### 1.3 Importancia y contexto

El día 1 presentó Terraform; hoy se estudia la pieza que lo conecta con las plataformas de bases de datos. Para el DBA importan tres aspectos: **qué proveedor** gestiona cada objeto (y sus limitaciones), **cómo se fijan versiones** (los cambios de versión pueden alterar planes) y **cómo se autentican** (credenciales del pipeline, multicuenta/multirregión). Los días 3–5 tratan variables, estado y módulos.

---

## 2. Fundamentos y conceptos

### 2.1 Declaración y versiones

```hcl
terraform {
  required_version = ">= 1.6.0, < 2.0.0"
  required_providers {
    aws        = { source = "hashicorp/aws",      version = "~> 5.80" }
    azurerm    = { source = "hashicorp/azurerm",  version = "~> 4.10" }
    oci        = { source = "oracle/oci",         version = "~> 6.0" }
    postgresql = { source = "cyrilgdn/postgresql", version = "~> 1.25" }
    random     = { source = "hashicorp/random",   version = "~> 3.6" }
  }
}
```

| Elemento | Significado |
|---|---|
| `source` | Dirección en el registro: `[host/]espacio/nombre` (por defecto `registry.terraform.io`) |
| `version` | Restricción de versión: `= 5.80.0` (exacta), `>= 5.0`, `~> 5.80` (≥ 5.80 y < 6.0), combinaciones |
| Nombre local | La clave (`aws`) con la que se referencia el proveedor en la configuración |

Las versiones de los ejemplos son ilustrativas; se fijan las validadas por el equipo.

### 2.2 Archivo de bloqueo de dependencias

- `terraform init` resuelve las restricciones y escribe **`.terraform.lock.hcl`** con la versión exacta elegida de cada proveedor y sus **hashes** (verificación de integridad).
- El archivo de bloqueo **se confirma en Git**: garantiza que todos (y el pipeline) usan la misma versión.
- `terraform init -upgrade` actualiza dentro de las restricciones; el cambio del archivo de bloqueo se revisa en un PR como cualquier otro cambio de dependencia (S55D5).
- Para varios sistemas operativos (Linux en CI, macOS/Windows en estaciones), `terraform providers lock -platform=...` registra los hashes de todas las plataformas.

### 2.3 Clasificación de proveedores

| Nivel | Mantenido por | Ejemplos |
|---|---|---|
| **Oficiales** (*official*) | HashiCorp | `hashicorp/aws`, `hashicorp/azurerm`, `hashicorp/google`, `hashicorp/kubernetes` |
| **De socios** (*partner*) | Empresas tecnológicas verificadas | `oracle/oci`, proveedores de bases de datos y SaaS |
| **Comunitarios** | Comunidad | `cyrilgdn/postgresql` (roles y privilegios de PostgreSQL) |

Para los comunitarios: revisar mantenimiento, adopción y calidad antes de usarlos en producción (como con roles de Ansible, S56D5).

### 2.4 Configuración del proveedor

```hcl
provider "aws" {
  region = "eu-west-1"
  assume_role {
    role_arn     = "arn:aws:iam::111111111111:role/terraform-bd"
    session_name = "terraform-bd-erp"
  }
  default_tags {
    tags = { gestionado_por = "terraform", repositorio = "infra-bases-datos" }
  }
}
```

- La configuración define región/ubicación, **autenticación** y comportamientos por defecto (etiquetas, reintentos, endpoints).
- **No** se escriben credenciales en el código: los proveedores las obtienen del entorno (variables de entorno, perfiles, identidad de la máquina o del pipeline, federación OIDC).

---

## 3. Arquitectura

### 3.1 Comunicación núcleo–proveedor

```text
 terraform plan/apply
   │
   ├── Núcleo: lee configuración y estado, construye el grafo
   │      para cada recurso: pide al proveedor  → ValidateConfig, PlanResourceChange,
   │                                              ApplyResourceChange, ReadResource
   ▼  (protocolo gRPC con el plugin)
 Proveedor (binario en .terraform/providers/...)
   │  traduce a llamadas de la API, gestiona reintentos y esperas (por ejemplo, hasta que
   │  la instancia esté "available"), devuelve atributos al núcleo
   ▼
 API de la plataforma (AWS, Azure, OCI, PostgreSQL...)
```

- El **esquema** del proveedor determina qué argumentos existen, cuáles son obligatorios, cuáles **fuerzan reemplazo** (*ForceNew*) y cuáles son calculados.
- Las **esperas** (*timeouts*) de creación/modificación/eliminación pueden ajustarse por recurso (crear una base de datos grande o una réplica puede tardar más que el valor por defecto).

### 3.2 Varias configuraciones de un proveedor: alias

```hcl
provider "aws" {
  region = "eu-west-1"
}

provider "aws" {
  alias  = "dr"
  region = "eu-central-1"
}

provider "aws" {
  alias  = "backup"
  region = "eu-central-1"
  assume_role { role_arn = "arn:aws:iam::999999999999:role/terraform-backup" }   # otra cuenta
}

resource "aws_db_instance" "erp_dr" {
  provider            = aws.dr
  replicate_source_db = aws_db_instance.erp.arn
  # ...
}
```

Los **alias** permiten gestionar en la misma configuración recursos en varias **regiones** (réplica de DR), **cuentas/suscripciones/compartimentos** (bóveda de backup en una cuenta separada, S61D3) o con distintas credenciales. Los módulos reciben proveedores con alias mediante el argumento `providers` (día 5).

### 3.3 Proveedores relevantes para el DBA

| Proveedor | Recursos de interés |
|---|---|
| `hashicorp/aws` | `aws_db_instance`, `aws_rds_cluster`, `aws_rds_cluster_instance`, `aws_db_parameter_group`, `aws_rds_cluster_parameter_group`, `aws_db_option_group`, `aws_db_subnet_group`, `aws_db_proxy`, `aws_rds_global_cluster`, `aws_db_instance_automated_backups_replication`, `aws_backup_plan`/`vault`, `aws_kms_key`, `aws_security_group`, `aws_cloudwatch_metric_alarm`, `aws_secretsmanager_secret` |
| `hashicorp/azurerm` | `azurerm_postgresql_flexible_server`, `..._configuration`, `..._database`, `..._firewall_rule`, `..._active_directory_administrator`, `azurerm_private_dns_zone`, `azurerm_monitor_diagnostic_setting`, `azurerm_monitor_metric_alert` |
| `oracle/oci` | `oci_database_autonomous_database`, `oci_database_db_system`, `oci_database_data_guard_association`, `oci_database_backup`, `oci_psql_db_system`, `oci_core_vcn`, `oci_core_network_security_group`, `oci_identity_policy`, `oci_vault_secret` |
| `hashicorp/google` | `google_sql_database_instance`, `google_alloydb_cluster` |
| `hashicorp/kubernetes`, `hashicorp/helm` | Instalar operadores (S59) y crear los CR de clústeres (`kubernetes_manifest`) |
| `cyrilgdn/postgresql` | `postgresql_role`, `postgresql_database`, `postgresql_grant`, `postgresql_default_privileges`, `postgresql_extension`, `postgresql_schema` |
| `hashicorp/random`, `hashicorp/tls` | Generar contraseñas aleatorias, certificados (con cuidado: quedan en el estado) |
| `hashicorp/vault` | Leer/escribir secretos, configurar el motor de secretos de bases de datos (credenciales dinámicas, S58D5) |
| `grafana/grafana` | Dashboards, alertas, fuentes de datos (S60D3) |

---

## 4. Funcionamiento interno

### 4.1 Autenticación por proveedor (sin secretos en el código)

| Proveedor | Mecanismos recomendados |
|---|---|
| AWS | Rol del pipeline vía **OIDC** (`AssumeRoleWithWebIdentity`), `assume_role` para otras cuentas, perfiles/SSO para personas |
| Azure | **OIDC** / workload identity federation con un *service principal* o identidad administrada (`use_oidc = true`), CLI autenticada para personas |
| OCI | **Instance/resource principal** en OCI, autenticación por token de sesión (`auth = "SecurityToken"`), clave API solo si es imprescindible y almacenada en un gestor |
| PostgreSQL | Credenciales obtenidas en tiempo de ejecución (de Secrets Manager/Vault), autenticación con token cloud (por ejemplo, RDS IAM o Entra ID, según soporte del proveedor) |
| Kubernetes | `kubeconfig` del pipeline o datos del clúster obtenidos de otro recurso (`exec` con el plugin de autenticación del proveedor cloud) |

### 4.2 El proveedor de PostgreSQL: gestionar objetos dentro de la base de datos

```text
 Terraform ──(conexión SQL)──► Instancia PostgreSQL (RDS / Flexible Server / CNPG / autogestionada)
            CREATE ROLE, GRANT, ALTER DEFAULT PRIVILEGES, CREATE EXTENSION...
```

| Ventajas | Riesgos y límites |
|---|---|
| Roles, privilegios y bases de datos declarativos, revisados por PR | Terraform necesita **conectividad de red** con la base de datos (pipeline dentro de la VPC o túnel) |
| Detección de desviaciones en privilegios | Las **contraseñas** de los roles quedan en el estado (usar autenticación IAM/Entra o contraseñas gestionadas fuera) |
| Coherencia entre entornos | Dependencia de que la instancia exista y esté accesible en el momento del plan (problemas al crear todo en una sola aplicación) |
| — | No sustituye a las migraciones de esquema (tablas, índices: S55D4) |

Buena práctica: **separar** la configuración que crea la instancia de la que gestiona sus objetos internos (dos configuraciones raíz, dos estados), y limitar el proveedor `postgresql` a roles, privilegios, bases de datos y extensiones.

### 4.3 Actualización de proveedores

- Las versiones **menores y de parche** añaden recursos/argumentos y corrigen errores; las **mayores** pueden eliminar o renombrar argumentos, cambiar valores por defecto o la forma de algunos recursos (por ejemplo, cambios de nombre de recursos o de comportamiento en proveedores cloud).
- Procedimiento: leer la guía de actualización del proveedor, actualizar el archivo de bloqueo en una rama, ejecutar `plan` en todos los entornos y **verificar que no aparecen cambios inesperados** (especialmente reemplazos de bases de datos), aplicar por entornos.
- Herramientas como Dependabot/Renovate proponen actualizaciones de proveedores como PR.

### 4.4 Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `Error: Failed to query available provider packages` | Restricción de versión imposible o registro inaccesible | Revisar restricciones; espejo de proveedores en redes cerradas |
| Plan con cambios tras actualizar el proveedor | Nuevos valores por defecto o normalización de atributos | Fijar explícitamente los argumentos; `ignore_changes` justificado |
| `timeout while waiting for state to become 'available'` | Operación larga (creación/modificación de la base de datos) | Aumentar `timeouts` del recurso |
| Credenciales no encontradas | Entorno del pipeline sin identidad | Configurar OIDC/roles |
| El proveedor `postgresql` no conecta durante el plan | La instancia no existe aún o no hay red | Separar configuraciones; pipeline con acceso de red |

---

## 5. Conceptos técnicos importantes

### 5.1 Redes cerradas y espejos de proveedores

En entornos sin acceso a Internet (pipelines en redes aisladas), los proveedores se sirven desde un **espejo** (*provider mirror*: `terraform providers mirror`, configuración `provider_installation` en el archivo de configuración de la CLI) o un registro privado; los hashes del archivo de bloqueo siguen verificando la integridad.

### 5.2 Proveedores y seguridad de la cadena de suministro

| Riesgo | Mitigación |
|---|---|
| Proveedor comunitario malicioso o abandonado | Preferir oficiales/de socios; revisar el código y el mantenimiento; fijar versiones |
| Sustitución de binarios | Archivo de bloqueo con hashes; firmas de los proveedores verificadas por Terraform |
| Permisos excesivos de las credenciales del proveedor | Roles de mínimo privilegio para el pipeline (separar plan/apply, S62D4) |

### 5.3 Recursos que fuerzan reemplazo en bases de datos (ejemplos)

| Proveedor/recurso | Argumentos típicos que fuerzan reemplazo |
|---|---|
| `aws_db_instance` | `engine`, `storage_encrypted`, `kms_key_id`, `availability_zone` (sin Multi-AZ), `db_name`, `username` |
| `aws_rds_cluster` | `cluster_identifier`, `engine`, `storage_encrypted`, `database_name` |
| `azurerm_postgresql_flexible_server` | `name`, `location`, configuración de red (subred delegada), algunos parámetros de creación |
| `oci_database_autonomous_database` | `db_name`, `compartment` (según versión), algunas opciones de despliegue |

La lista exacta está en la documentación de cada recurso (marcados como "forces replacement" / "changing this forces a new resource"). El DBA debe conocerlos para el recurso que gestiona.

En `aws_db_instance`, cambiar `identifier` **no** fuerza el reemplazo: el proveedor renombra la instancia. Aun así es un cambio delicado, porque el nombre forma parte del endpoint y las aplicaciones deben apuntar al nuevo.

### 5.4 Proveedores y Kubernetes

Para bases de datos en Kubernetes, Terraform puede instalar el operador (Helm) y crear el recurso del clúster (`kubernetes_manifest`), pero el **estado deseado continuo** lo mantiene el operador (S59D4): conviene decidir si los CR se gestionan con Terraform o con GitOps (Argo CD/Flux), no con ambos a la vez.

---

## 6. Ejemplos ilustrativos

### 6.1 Proveedores para una base de datos con DR y backups en otra cuenta

```hcl
provider "aws" {
  region = "eu-west-1"
}

provider "aws" {
  alias  = "dr"
  region = "eu-central-1"
}

provider "aws" {
  alias  = "boveda"
  region = "eu-central-1"
  assume_role { role_arn = "arn:aws:iam::999999999999:role/terraform-backup" }
}

resource "aws_kms_key" "rds_dr" {
  provider            = aws.dr
  description         = "Cifrado de la réplica de DR de pg-erp"
  enable_key_rotation = true
}

resource "aws_db_instance" "erp_dr" {
  provider               = aws.dr
  identifier             = "pg-erp-dr"
  replicate_source_db    = aws_db_instance.erp.arn
  instance_class         = "db.r7g.2xlarge"
  kms_key_id             = aws_kms_key.rds_dr.arn
  multi_az               = true
  publicly_accessible    = false
  vpc_security_group_ids = [var.sg_bd_dr]
  db_subnet_group_name   = var.subnet_group_dr
  lifecycle { prevent_destroy = true }
}

resource "aws_backup_vault" "aislada" {
  provider    = aws.boveda
  name        = "boveda-aislada-erp"
  kms_key_arn = var.kms_boveda_arn
}
```

**Qué representa:** con alias de proveedor, una misma configuración gestiona la instancia principal, su réplica cifrada en la región de DR y una bóveda de backups en una **cuenta distinta** (asumiendo un rol en ella), reflejando la arquitectura de S61D3–D4.

### 6.2 Azure Flexible Server con el proveedor `azurerm`

```hcl
provider "azurerm" {
  features {}
  use_oidc        = true
  subscription_id = var.subscription_id
}

resource "azurerm_postgresql_flexible_server" "erp" {
  name                          = "pg-erp-prod"
  resource_group_name           = "rg-erp-prod"
  location                      = "westeurope"
  version                       = "17"
  sku_name                      = "MO_Standard_E8ds_v5"
  storage_mb                    = 1048576
  auto_grow_enabled             = true
  zone                          = "1"
  delegated_subnet_id           = var.subnet_pg_id
  private_dns_zone_id           = var.private_dns_zone_id
  public_network_access_enabled = false
  backup_retention_days         = 35
  geo_redundant_backup_enabled  = true

  high_availability {
    mode                      = "ZoneRedundant"
    standby_availability_zone = "2"
  }

  authentication {
    active_directory_auth_enabled = true
    password_auth_enabled         = false
    tenant_id                     = var.tenant_id
  }

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [zone, high_availability[0].standby_availability_zone]   # cambian tras un failover
  }
}

resource "azurerm_postgresql_flexible_server_configuration" "log_min_duration" {
  name      = "log_min_duration_statement"
  server_id = azurerm_postgresql_flexible_server.erp.id
  value     = "1000"
}
```

**Qué representa:** el servidor de S62D1 en código: red privada, HA entre zonas, backups georredundantes y **solo autenticación con Entra ID** (sin contraseña de administrador en el estado). Las zonas se ignoran porque cambian tras un failover (el primario pasa a la zona del standby). Argumentos y valores de SKU dependen de la versión del proveedor.

### 6.3 Autonomous Database con el proveedor `oci`

```hcl
provider "oci" {
  region = "eu-frankfurt-1"
  auth   = "InstancePrincipal"       # el runner de Terraform es una instancia de OCI autorizada
}

resource "oci_database_autonomous_database" "erp" {
  compartment_id              = var.compartment_bd_id
  db_name                     = "ATPERP"
  display_name                = "atp-erp"
  db_workload                 = "OLTP"
  compute_model               = "ECPU"
  compute_count               = 4
  is_auto_scaling_enabled     = true
  data_storage_size_in_tbs    = 1
  subnet_id                   = var.subnet_db_id
  nsg_ids                     = [var.nsg_bd_id]
  is_mtls_connection_required = false
  license_model               = "LICENSE_INCLUDED"
  backup_retention_period_in_days = 60
  is_local_data_guard_enabled = true
  admin_password              = base64decode(data.oci_secrets_secretbundle.admin.secret_bundle_content[0].content)
  lifecycle { prevent_destroy = true }
}
```

**Qué representa:** la Autonomous Database de S62D2 gestionada por Terraform, con autenticación del runner por *instance principal* y la contraseña administrativa leída del servicio de secretos (aunque esa contraseña **quedará en el estado**: alternativa preferible, si la versión del proveedor lo permite, son los argumentos de solo escritura o el acceso con IAM). El contenido del secreto se devuelve codificado en base64, de ahí `base64decode`; los nombres de argumentos dependen de la versión del proveedor.

### 6.4 Roles y privilegios con el proveedor `postgresql`

```hcl
provider "postgresql" {
  host      = var.pg_host
  port      = 5432
  username  = "dba_admin"
  password  = var.pg_admin_password       # inyectada en el pipeline desde Secrets Manager (no en Git)
  sslmode   = "verify-full"
  superuser = false                       # usuario maestro de RDS/Flexible Server (no superusuario)
}

resource "postgresql_role" "app_erp_rw" {
  name  = "app_erp_rw"
  login = false
}

resource "postgresql_role" "app_erp_iam" {
  name  = "app_erp_iam"
  login = true
  roles = ["rds_iam", postgresql_role.app_erp_rw.name]   # autenticación por token IAM, sin contraseña
}

resource "postgresql_grant" "erp_tablas" {
  database    = "erp"
  role        = postgresql_role.app_erp_rw.name
  schema      = "erp"
  object_type = "table"
  privileges  = ["SELECT", "INSERT", "UPDATE", "DELETE"]
}

resource "postgresql_default_privileges" "erp_futuras" {
  database    = "erp"
  role        = postgresql_role.app_erp_rw.name
  schema      = "erp"
  owner       = "erp_owner"
  object_type = "table"
  privileges  = ["SELECT", "INSERT", "UPDATE", "DELETE"]
}
```

**Qué representa:** el modelo de roles de la aplicación (rol de grupo con privilegios + rol de inicio de sesión con autenticación IAM, S62D4) declarado y revisable; los privilegios por defecto cubren las tablas que creen las migraciones futuras. Esta configuración vive separada de la que crea la instancia y se ejecuta desde un pipeline con acceso de red a la base de datos.

---

## 7. Proveedores para PostgreSQL y Oracle

| Necesidad | PostgreSQL | Oracle |
|---|---|---|
| Servicio gestionado en AWS | `aws_db_instance`, `aws_rds_cluster` | `aws_db_instance` (motor Oracle), `aws_db_option_group` |
| Azure | `azurerm_postgresql_flexible_server*` | Recursos de Oracle Database@Azure (`azurerm_oracle_*`, según versión) |
| OCI | `oci_psql_db_system` | `oci_database_*` (Autonomous, DB systems, Data Guard, backups) |
| Objetos internos | `cyrilgdn/postgresql` | Sin proveedor equivalente ampliamente adoptado: scripts/migraciones, Ansible |
| Kubernetes | `helm` + `kubernetes_manifest` (CNPG, etc.) | `helm`/`kubernetes_manifest` (Oracle Database Operator) |

---

## 8. Enfoque profesional DBA

- **Declarar y fijar** los proveedores (`required_providers`, restricciones de versión) y confirmar el **archivo de bloqueo**.
- **Autenticar sin secretos**: OIDC/federación, roles, instance principals; roles distintos para plan y apply.
- **Usar alias** para multirregión y multicuenta (DR, bóvedas de backup).
- **Conocer el esquema del recurso** que se gestiona, en particular los argumentos que **fuerzan reemplazo**.
- **Actualizar proveedores** deliberadamente, con plan en todos los entornos y sin reemplazos inesperados.
- **Separar** infraestructura y objetos internos de la base de datos (proveedor `postgresql`) en configuraciones distintas.
- **Evaluar** los proveedores comunitarios y no gestionar el mismo objeto desde dos herramientas.

---

## 9. Consideraciones técnicas

- **Los proveedores evolucionan** rápidamente: recursos, argumentos y valores por defecto cambian entre versiones.
- **Las versiones mayores** pueden requerir cambios de configuración.
- **Las credenciales del proveedor** determinan qué puede hacer Terraform: mínimo privilegio.
- **El proveedor `postgresql`** requiere conectividad y deja contraseñas en el estado si se gestionan con él.
- **Los tiempos de espera** por defecto pueden ser insuficientes para operaciones de bases de datos.
- **Los proveedores comunitarios** pueden quedar sin mantenimiento.

---

## 10. Resumen conceptual

- Un **proveedor** es un plugin que expone recursos y fuentes de datos de una API; Terraform delega en él las operaciones.
- **`required_providers`** (source + restricción de versión) y **`.terraform.lock.hcl`** (versión exacta + hashes) garantizan reproducibilidad.
- Clasificación: **oficiales**, **de socios**, **comunitarios**.
- **Configuración**: región, autenticación (OIDC, roles, instance principals; nunca secretos en el código), etiquetas por defecto; **alias** para varias regiones/cuentas.
- Proveedores para el DBA: **aws**, **azurerm**, **oci**, **google**, **kubernetes/helm**, **postgresql** (roles y privilegios), **random/tls/vault**, **grafana**.
- Conocer los argumentos que **fuerzan reemplazo** y actualizar proveedores con planes verificados.

---

## 11. Referencias y documentación

- [Terraform — Providers](https://developer.hashicorp.com/terraform/language/providers)
- [Terraform — Provider requirements y version constraints](https://developer.hashicorp.com/terraform/language/providers/requirements)
- [Terraform — Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [Terraform Registry — AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform Registry — AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Terraform Registry — OCI provider](https://registry.terraform.io/providers/oracle/oci/latest/docs)
- [Terraform Registry — PostgreSQL provider (cyrilgdn)](https://registry.terraform.io/providers/cyrilgdn/postgresql/latest/docs)
- [Terraform — CLI configuration (provider installation / mirrors)](https://developer.hashicorp.com/terraform/cli/config/config-file)

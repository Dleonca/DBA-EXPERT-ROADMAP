# Semana 63 · Día 5 — Cloud, migraciones y seguridad empresarial: Modules

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Módulos de Terraform: diseño, interfaz, versionado, composición, pruebas, políticas y módulos estándar de bases de datos
> **Tecnologías:** Terraform 1.6+ / OpenTofu (`terraform test` desde 1.6), registros público y privados, tflint, terraform-docs, Checkov/Trivy, OPA/Conftest, Sentinel, Terratest. Los proveedores usados en los ejemplos son AWS, Azure y OCI.

---

## 1. Introducción

### 1.1 Definición

Un **módulo** de Terraform es un **conjunto de archivos `.tf` en un directorio** que se usa como unidad reutilizable: recibe **variables de entrada**, crea **recursos** y expone **salidas**. Toda configuración es un módulo (el **módulo raíz**, donde se ejecuta `terraform`); los módulos que este invoca con bloques `module` son **módulos hijos**, y pueden proceder de rutas locales, repositorios Git o registros.

### 1.2 Propósito

- **Reutilizar**: una base de datos PostgreSQL estándar se define una vez y se instancia muchas veces.
- **Estandarizar**: los requisitos de la organización (cifrado, HA, retención, monitorización, etiquetas) quedan **incorporados** en el módulo, de modo que no dependen de cada equipo (S62D3).
- **Encapsular** la complejidad (decenas de recursos) tras una interfaz simple.
- **Versionar** las mejoras y propagarlas de forma controlada.

### 1.3 Importancia y contexto

Esta lección cierra la semana de Terraform, igual que los roles cerraron la de Ansible (S56D5). Un buen módulo de base de datos convierte el conocimiento del equipo DBA (Etapas IV y V) en un **producto interno**: los equipos de aplicaciones piden "una base de datos tier 1 para el sistema X" y obtienen, sin conocer los detalles, una instancia con HA, cifrado, backups con copia externa, alarmas, parámetros estándar y red privada. El día 6 del calendario ("Infraestructura declarativa") integra todo ello.

---

## 2. Fundamentos y conceptos

### 2.1 Estructura de un módulo

```text
modulos/postgres-rds/
├── README.md            # propósito, uso, entradas, salidas (generable con terraform-docs)
├── versions.tf          # required_version y required_providers (restricciones amplias)
├── variables.tf         # interfaz de entrada (tipada, validada, documentada)
├── main.tf              # recursos principales
├── seguridad.tf         # grupo de seguridad, KMS
├── monitorizacion.tf    # alarmas, Performance Insights
├── backups.tf           # selección de AWS Backup, réplica de backups
├── outputs.tf           # interfaz de salida
├── examples/
│   └── basico/          # ejemplo de uso (también sirve de prueba)
└── tests/
    └── basico.tftest.hcl   # pruebas con terraform test
```

### 2.2 Uso de un módulo

```hcl
module "bd_erp" {
  source  = "git::https://git.interno.example.com/plataforma/terraform-modulos.git//postgres-rds?ref=v2.4.0"

  sistema          = "erp"
  entorno          = "produccion"
  tier             = 0
  clase_instancia  = "db.r7g.2xlarge"
  almacenamiento_gb = 500
  vpc_id           = data.aws_vpc.principal.id
  subnet_group     = "datos-privadas"
  clientes_sg_ids  = [data.aws_security_group.app_erp.id]

  providers = {
    aws    = aws
    aws.dr = aws.dr          # el módulo crea la réplica de DR con este proveedor
  }
}

output "erp_conexion" {
  value = module.bd_erp.conexion
}
```

### 2.3 Fuentes de módulos

| Fuente | Ejemplo | Versionado |
|---|---|---|
| **Ruta local** | `source = "../../modulos/postgres-rds"` | El del repositorio (sin versión independiente) |
| **Registro público** | `source = "terraform-aws-modules/rds/aws"` + `version = "~> 6.0"` | Restricciones de versión |
| **Registro privado** (HCP Terraform, GitLab, Artifactory...) | `source = "app.terraform.io/empresa/postgres-rds/aws"` + `version` | Restricciones de versión |
| **Git** | `source = "git::https://...//ruta?ref=v2.4.0"` | Etiqueta o commit (`ref`) |
| **Almacenamiento de objetos** | `s3::https://...`, `gcs::...` | Por ruta/objeto |

Las versiones de módulos se fijan como las de los proveedores (S55D5): etiquetas inmutables y actualizaciones deliberadas.

### 2.4 Tipos de módulos

| Tipo | Contenido | Ejemplo |
|---|---|---|
| **Módulo de recurso** | Envoltorio fino de un recurso con valores por defecto | Grupo de parámetros PostgreSQL |
| **Módulo de servicio / componente** | Todo lo necesario para un componente funcional | Base de datos PostgreSQL completa (instancia, parámetros, red, cifrado, backups, alarmas, réplica de DR) |
| **Módulo de composición** | Combina módulos de servicio | "Plataforma de datos del sistema ERP" (BD + pooler + monitorización + DNS) |

---

## 3. Arquitectura

### 3.1 Capas de módulos para una plataforma de bases de datos

```text
 Configuraciones raíz (por entorno y sistema)          entornos/produccion/bd-erp/main.tf
        │  llaman con valores concretos
        ▼
 Módulos de servicio estándar (equipo DBA)              postgres-rds, postgres-aurora,
        │  aplican los estándares (DBA-STD-07)          postgres-azure-flexible, oracle-autonomous
        ▼
 Módulos base / de recurso (equipo de plataforma)       red-datos, kms-clave, alarmas-rds,
        │                                               backup-seleccion, dns-privado
        ▼
 Proveedores (aws, azurerm, oci, postgresql...)
```

### 3.2 Diseño de la interfaz

| Principio | Aplicación |
|---|---|
| **Interfaz pequeña y con significado** | `tier`, `sistema`, `entorno`, tamaño; el módulo deriva el resto (día 3) |
| **Valores seguros no configurables** | Cifrado, `publicly_accessible = false`, `deletion_protection`, TLS obligatorio: sin variable para desactivarlos |
| **Escape controlado** | Variables opcionales (`parametros_adicionales`, `etiquetas_adicionales`) validadas, para casos legítimos |
| **Validaciones** | Rechazar valores fuera del estándar con mensajes claros |
| **Salidas como contrato** | Endpoint, puerto, ARN/ID del secreto, grupo de seguridad de clientes, identificadores para monitorización |
| **Proveedores recibidos, no configurados** | El módulo declara `required_providers` (y `configuration_aliases` si necesita alias) pero **no** contiene bloques `provider`: la configuración raíz decide región y credenciales |
| **Sin estado propio ni backend** | El backend lo define la configuración raíz |
| **Versiones amplias de proveedores** en módulos, estrictas en raíces | Evitar conflictos entre módulos; el archivo de bloqueo de la raíz fija la versión exacta |

### 3.3 Módulos públicos frente a propios

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| Módulos de la comunidad (por ejemplo, `terraform-aws-modules/rds/aws`) | Probados, completos, mantenidos | Interfaz muy amplia (muchas opciones, incluidas las inseguras); dependencias de terceros |
| Módulo propio | Estándares de la organización incorporados; interfaz mínima | Mantenimiento propio |
| **Envoltorio propio sobre un módulo de la comunidad** | Reutiliza lo probado y fija los estándares | Doble capa de versiones |

### 3.4 Políticas como código

Además de las validaciones del módulo, las organizaciones aplican **políticas** sobre los planes de **cualquier** configuración (también las que no usan los módulos estándar):

| Herramienta | Funcionamiento |
|---|---|
| **Checkov**, **Trivy** (antes tfsec), **KICS** | Análisis estático del código con reglas de seguridad (cifrado, acceso público, backups...) |
| **OPA / Conftest** (Rego) | Reglas propias sobre el plan en JSON (`terraform show -json plan.out`) |
| **Sentinel** (HCP Terraform/Enterprise) | Políticas evaluadas entre plan y apply, con niveles (aviso, obligatorio) |
| Barreras del proveedor (SCP, Azure Policy, Security Zones, S62D4) | Última capa: la API rechaza lo no permitido |

---

## 4. Funcionamiento interno

### 4.1 Evaluación de módulos

- `terraform init` descarga los módulos (a `.terraform/modules/`) según su `source` y `version`.
- Los recursos de un módulo se identifican con direcciones como `module.bd_erp.aws_db_instance.this`; con `count`/`for_each` en el bloque `module`, `module.bd["erp"].aws_db_instance.this`.
- Las variables del módulo solo reciben lo que la llamada les pasa; las salidas solo exponen lo declarado.
- Cambiar la versión de un módulo puede modificar muchos recursos: el `plan` es obligatorio y su revisión, crítica (buscar reemplazos de bases de datos).

### 4.2 Módulos con `for_each`

```hcl
module "bd" {
  source   = "../../modulos/postgres-rds"
  for_each = var.bases_datos                  # map(object({...})) del día 3

  sistema          = each.key
  entorno          = var.entorno
  tier             = each.value.tier
  clase_instancia  = each.value.clase
  almacenamiento_gb = each.value.almacenamiento
}
```

Permite gestionar una flota de bases de datos desde un mapa en un `.tfvars`; con claves estables (nombre del sistema), añadir o quitar una base de datos no afecta a las demás. Aun así, para bases de datos críticas se suele preferir **un estado por base de datos** (S63D4) en lugar de muchas en un mismo estado.

### 4.3 Evolución de módulos sin destruir recursos

| Cambio en el módulo | Técnica |
|---|---|
| Renombrar un recurso interno | Bloque `moved` **dentro del módulo** (se aplica a todos sus usuarios) |
| Dejar de gestionar un recurso | `removed` con `destroy = false` |
| Añadir un recurso nuevo (alarma, backup) | Cambio compatible (versión menor) |
| Cambiar un valor por defecto que afecte a recursos existentes | Puede ser incompatible: versión mayor + notas de actualización |
| Cambiar argumentos que fuerzan reemplazo | **Nunca** en bases de datos sin una ruta de migración explícita |

### 4.4 Pruebas

| Tipo | Herramienta | Qué comprueba |
|---|---|---|
| Formato y validación | `terraform fmt -check`, `terraform validate` | Sintaxis y tipos |
| Análisis estático | `tflint` (reglas por proveedor: clases inexistentes, argumentos obsoletos), Checkov/Trivy | Errores y seguridad |
| **Pruebas unitarias / de plan** | **`terraform test`** con `command = plan` | Que, dadas unas entradas, el plan tiene los valores esperados (cifrado, Multi-AZ, retención) |
| Pruebas de integración | `terraform test` con `command = apply` (crea y destruye en una cuenta de pruebas), **Terratest** (Go) | Que los recursos se crean y funcionan (conexión a la BD, alarmas creadas) |
| Documentación | `terraform-docs` | README actualizado con entradas/salidas |

---

## 5. Conceptos técnicos importantes

### 5.1 Módulo estándar de base de datos: contenido recomendado

| Área | Incluye |
|---|---|
| Instancia / clúster | Motor, versión, clase, almacenamiento, HA según tier, protección contra borrado, instantánea final, `prevent_destroy` |
| Configuración | Grupo de parámetros estándar (pg_stat_statements, pgaudit, logs, TLS obligatorio) + parámetros adicionales validados |
| Red | Grupo de seguridad propio con entrada solo desde los grupos de clientes indicados; subredes privadas |
| Cifrado | Clave KMS dedicada (o la de la plataforma) con rotación |
| Credenciales | Contraseña gestionada por el servicio (Secrets Manager) / autenticación IAM; sin contraseñas en el estado |
| Backups | Retención por tier; etiquetas para AWS Backup (copia en cuenta aislada); replicación de backups automáticos a otra región según tier |
| DR | Réplica entre regiones opcional según tier (proveedor con alias) |
| Observabilidad | Performance Insights, Enhanced Monitoring, exportación de logs, alarmas mínimas (S61D5) con el destino de notificación indicado |
| Etiquetas | Obligatorias (`sistema`, `entorno`, `tier`, `propietario`, `coste`) |
| Salidas | Conexión (host, puerto, secreto), grupo de seguridad de clientes, identificadores |

### 5.2 Versionado y publicación

- Versionado semántico (S55D5): **MAYOR** para cambios incompatibles en la interfaz o que modifican recursos existentes de forma significativa; **MENOR** para nuevas capacidades compatibles; **PARCHE** para correcciones.
- **CHANGELOG** con notas de actualización (por ejemplo, "requiere `moved` en la raíz" o "añade alarmas nuevas").
- Publicación desde el repositorio de módulos con etiquetas Git o en un registro privado.
- **Adopción progresiva**: los entornos de desarrollo y preproducción se actualizan antes que producción.

### 5.3 Anti-patrones

| Anti-patrón | Problema |
|---|---|
| Módulo "navaja suiza" con decenas de variables que reproducen todas las opciones del recurso | No estandariza nada; difícil de mantener |
| Módulos que configuran proveedores (`provider` dentro del módulo) | Impiden reutilizarlos en otras regiones/cuentas y complican su eliminación |
| Versiones sin fijar (`ref=main`) | Cambios inesperados en el siguiente `plan` |
| Anidamiento excesivo de módulos | Difícil de entender y depurar |
| Un estado con todas las bases de datos de la organización | Radio de impacto enorme, planes lentos, bloqueos |
| Secretos generados dentro del módulo y expuestos como salidas | Secretos en el estado de la raíz y en salidas |

### 5.4 Terraform, módulos y equipos

- El equipo DBA **mantiene** los módulos de bases de datos y los estándares; los equipos de aplicaciones **los usan** (autoservicio) a través de PR en sus configuraciones raíz, revisados por CODEOWNERS del equipo DBA cuando afectan a bases de datos (S55D3).
- Plataformas de autoservicio (portales internos, catálogos de servicios) pueden generar esas configuraciones a partir de formularios, apoyándose en los mismos módulos.

---

## 6. Ejemplos ilustrativos

### 6.1 Interfaz de un módulo estándar `postgres-rds`

```hcl
# modulos/postgres-rds/versions.tf
terraform {
  required_version = ">= 1.9.0"
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      version               = ">= 5.60, < 7.0"
      configuration_aliases = [aws.dr]
    }
  }
}

# modulos/postgres-rds/variables.tf (extracto)
variable "sistema"           { type = string }
variable "entorno"           { type = string }
variable "tier"              { type = number }
variable "clase_instancia"   { type = string }
variable "almacenamiento_gb" { type = number }
variable "version_motor" {
  type    = string
  default = "17.2"
  validation {
    condition     = can(regex("^(16|17)\\.", var.version_motor))
    error_message = "Versiones soportadas por el estándar: 16.x y 17.x."
  }
}
variable "subnet_group"     { type = string }
variable "vpc_id"           { type = string }
variable "clientes_sg_ids"  { type = list(string) }
variable "sns_alarmas_arn"  { type = string }
variable "parametros_adicionales" {
  type    = map(string)
  default = {}
  validation {
    condition = alltrue([for k in keys(var.parametros_adicionales) :
                 !contains(["rds.force_ssl", "shared_preload_libraries"], k)])
    error_message = "rds.force_ssl y shared_preload_libraries los fija el estándar."
  }
}
```

**Qué representa:** la interfaz mínima del módulo: identidad, criticidad, tamaño, versión soportada, red y destino de alarmas; los parámetros adicionales se permiten salvo los que el estándar fija. El módulo exige un proveedor con alias `aws.dr` para la réplica entre regiones.

### 6.2 Núcleo del módulo con estándares incorporados (extracto)

```hcl
# modulos/postgres-rds/main.tf (extracto)
locals {
  nombre   = "pg-${var.sistema}-${var.entorno}"
  es_prod  = var.entorno == "produccion"
  politica = {
    0 = { retencion = 35, multi_az = true,  replica_dr = true  }
    1 = { retencion = 21, multi_az = true,  replica_dr = true  }
    2 = { retencion = 14, multi_az = true,  replica_dr = false }
    3 = { retencion = 7,  multi_az = false, replica_dr = false }
  }[var.tier]
  parametros = merge(
    { "log_min_duration_statement" = "1000", "log_lock_waits" = "1" },
    var.parametros_adicionales,
    { "rds.force_ssl" = "1" }                                  # siempre gana el estándar
  )
}

resource "aws_db_parameter_group" "this" {
  name_prefix = "${local.nombre}-"
  family      = "postgres${split(".", var.version_motor)[0]}"
  dynamic "parameter" {
    for_each = local.parametros
    content {
      name  = parameter.key
      value = parameter.value
    }
  }
  parameter {
    name         = "shared_preload_libraries"
    value        = "pg_stat_statements,pgaudit"
    apply_method = "pending-reboot"
  }
  lifecycle { create_before_destroy = true }
}

resource "aws_db_instance" "this" {
  identifier                  = local.nombre
  engine                      = "postgres"
  engine_version              = var.version_motor
  instance_class              = var.clase_instancia
  allocated_storage           = var.almacenamiento_gb
  max_allocated_storage       = var.almacenamiento_gb * 4
  storage_type                = "gp3"
  storage_encrypted           = true
  kms_key_id                  = aws_kms_key.this.arn
  multi_az                    = local.politica.multi_az
  db_subnet_group_name        = var.subnet_group
  vpc_security_group_ids      = [aws_security_group.bd.id]
  publicly_accessible         = false
  username                    = "dba_admin"
  manage_master_user_password = true
  iam_database_authentication_enabled = true
  parameter_group_name        = aws_db_parameter_group.this.name
  backup_retention_period     = local.politica.retencion
  copy_tags_to_snapshot       = true
  deletion_protection         = local.es_prod || var.tier <= 1
  skip_final_snapshot         = false
  final_snapshot_identifier   = "${local.nombre}-final"
  performance_insights_enabled    = true
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]
  tags = { sistema = var.sistema, entorno = var.entorno, tier = tostring(var.tier), backup = "tier${var.tier}" }

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [engine_version]
  }
}

resource "aws_db_instance" "replica_dr" {
  count               = local.politica.replica_dr ? 1 : 0
  provider            = aws.dr
  identifier          = "${local.nombre}-dr"
  replicate_source_db = aws_db_instance.this.arn
  instance_class      = var.clase_instancia
  storage_encrypted   = true
  kms_key_id          = aws_kms_key.dr[0].arn
  publicly_accessible = false
  lifecycle { prevent_destroy = true }
}
```

**Qué representa:** el estándar DBA-STD-07 (S62D3) convertido en código: el tier decide HA, retención y réplica de DR; cifrado, red privada, TLS, contraseña gestionada por el servicio, autenticación IAM, protecciones contra borrado y etiquetas para AWS Backup no son opcionales. Los recursos referenciados (`aws_kms_key`, `aws_security_group`) están en otros archivos del módulo. (Nota: `prevent_destroy` no puede depender de variables, por eso es fijo.)

### 6.3 Prueba de plan con `terraform test`

```hcl
# modulos/postgres-rds/tests/estandar.tftest.hcl
mock_provider "aws" {}
mock_provider "aws" { alias = "dr" }

variables {
  sistema           = "prueba"
  entorno           = "produccion"
  tier              = 0
  clase_instancia   = "db.r7g.large"
  almacenamiento_gb = 100
  subnet_group      = "datos"
  vpc_id            = "vpc-123"
  clientes_sg_ids   = ["sg-app"]
  sns_alarmas_arn   = "arn:aws:sns:eu-west-1:123456789012:dba"
}

run "produccion_tier0_cumple_estandar" {
  command = plan

  assert {
    condition     = aws_db_instance.this.storage_encrypted == true
    error_message = "La base de datos debe estar cifrada."
  }
  assert {
    condition     = aws_db_instance.this.multi_az == true && aws_db_instance.this.backup_retention_period == 35
    error_message = "Tier 0 requiere Multi-AZ y 35 días de retención."
  }
  assert {
    condition     = aws_db_instance.this.publicly_accessible == false
    error_message = "La base de datos no puede ser pública."
  }
  assert {
    condition     = length(aws_db_instance.replica_dr) == 1
    error_message = "Tier 0 requiere réplica de DR."
  }
}

run "parametro_prohibido_rechazado" {
  command = plan
  variables { parametros_adicionales = { "rds.force_ssl" = "0" } }
  expect_failures = [var.parametros_adicionales]
}
```

```bash
cd modulos/postgres-rds && terraform init && terraform test
```

**Qué representa:** pruebas automáticas del módulo, sin crear recursos reales (proveedores simulados con `mock_provider`, disponible en versiones recientes de `terraform test`): verifican que el estándar se cumple para un tier 0 y que una entrada que intenta desactivar TLS es rechazada. Se ejecutan en el CI del repositorio de módulos en cada PR.

### 6.4 Política sobre el plan con OPA/Conftest

```rego
# politicas/bases_datos.rego
package terraform.bases_datos

import rego.v1

recursos_bd := [r | some r in input.resource_changes;
                    r.type in {"aws_db_instance", "aws_rds_cluster"};
                    r.change.actions[_] in {"create", "update"}]

deny contains msg if {
  some r in recursos_bd
  r.change.after.storage_encrypted != true
  msg := sprintf("%s: el almacenamiento debe estar cifrado", [r.address])
}

deny contains msg if {
  some r in recursos_bd
  r.change.after.publicly_accessible == true
  msg := sprintf("%s: no se permiten bases de datos públicas", [r.address])
}

deny contains msg if {
  some r in input.resource_changes
  r.type in {"aws_db_instance", "aws_rds_cluster"}
  "delete" in r.change.actions
  msg := sprintf("%s: el plan elimina o reemplaza una base de datos; requiere aprobación especial", [r.address])
}
```

```bash
terraform show -json plan.out > plan.json
# --namespace es necesario: por defecto, Conftest solo evalúa las reglas del paquete "main"
conftest test plan.json --policy politicas/ --namespace terraform.bases_datos
```

**Qué representa:** reglas de la organización aplicadas a **cualquier** plan (use o no los módulos estándar): sin bases de datos sin cifrar o públicas, y alerta bloqueante ante eliminaciones o reemplazos de bases de datos. Se ejecuta en el pipeline entre `plan` y `apply` (S63D1). Sin `--namespace` (o `--all-namespaces`), Conftest no evaluaría estas reglas y el control no bloquearía nada. Por eso conviene probar también la política con un plan que **deba fallar**.

### 6.5 Módulo equivalente para Oracle Autonomous Database (interfaz)

```hcl
module "atp_facturacion" {
  source = "git::https://git.interno.example.com/plataforma/terraform-modulos.git//oracle-autonomous?ref=v1.3.0"

  sistema        = "facturacion"
  entorno        = "produccion"
  tier           = 1
  tipo_carga     = "OLTP"
  ecpu_base      = 4
  almacenamiento_tb = 1
  compartimento_id  = var.compartimento_bd_id
  subnet_id         = var.subnet_db_id
  nsg_clientes_ids  = [var.nsg_app_facturacion_id]
  modelo_licencia   = "BRING_YOUR_OWN_LICENSE"
}
```

**Qué representa:** la misma idea para Oracle en OCI: una interfaz mínima (tipo de carga, capacidad, red, licencia) y un módulo que incorpora el estándar (private endpoint, Autonomous Data Guard según tier, retención de backups, etiquetas, alarmas de OCI Monitoring), de modo que los equipos de aplicaciones obtienen bases de datos Oracle y PostgreSQL homogéneas en su nivel de protección.

---

## 7. Módulos para PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Módulos de la comunidad | `terraform-aws-modules/rds/aws`, `rds-aurora/aws`, módulos de Azure Verified Modules | Módulos de Oracle para OCI (por ejemplo, en GitHub de Oracle) |
| Módulo estándar típico | `postgres-rds`, `postgres-aurora`, `postgres-azure-flexible`, `postgres-cnpg` (CR en Kubernetes) | `oracle-autonomous`, `oracle-base-database`, `oracle-rds` |
| Objetos internos | Módulo separado con el proveedor `postgresql` (roles, privilegios) | Scripts/migraciones |
| Políticas comunes | Cifrado, red privada, retención, HA por tier, etiquetas, sin eliminaciones sin aprobación | Ídem + licencias y edición |

---

## 8. Enfoque profesional DBA

- **Encapsular los estándares** del equipo DBA en **módulos de servicio** con interfaz mínima y valores seguros no desactivables.
- **Versionar** los módulos (SemVer, CHANGELOG), fijar versiones en las raíces y adoptar las nuevas progresivamente.
- **Evolucionar sin destruir** (`moved`, `removed`), y tratar como incompatible todo cambio que afecte a recursos existentes.
- **Probar** los módulos (`terraform test`, tflint, Checkov/Trivy) en CI.
- **Aplicar políticas como código** sobre todos los planes (OPA/Conftest, Sentinel) y barreras del proveedor.
- **Ofrecer autoservicio** a los equipos de aplicaciones con revisión del equipo DBA.
- **Evitar anti-patrones**: módulos navaja suiza, proveedores dentro de módulos, versiones sin fijar, estados gigantes.

---

## 9. Consideraciones técnicas

- **Cambiar la versión de un módulo** puede alterar muchos recursos: revisar el plan.
- **`prevent_destroy`** no admite expresiones con variables.
- **Los módulos con `count`/`for_each`** cambian las direcciones de los recursos.
- **Los módulos de la comunidad** pueden exponer opciones inseguras: envolverlos o restringirlos.
- **Los proveedores con alias** deben pasarse explícitamente (`providers`, `configuration_aliases`).
- **`terraform test`** y sus funciones (proveedores simulados) dependen de la versión de Terraform/OpenTofu.
- **Las políticas** deben mantenerse al día con los recursos y argumentos de los proveedores.

---

## 10. Resumen conceptual

- Un **módulo** es un directorio de `.tf` reutilizable con **entradas**, **recursos** y **salidas**; el **módulo raíz** llama a **módulos hijos** de rutas locales, Git o registros, con **versiones fijadas**.
- Tipos: de **recurso**, de **servicio** (base de datos completa) y de **composición**.
- **Diseño**: interfaz mínima y validada, estándares no desactivables, proveedores recibidos (no configurados), salidas como contrato, sin backend.
- **Evolución**: SemVer, CHANGELOG, `moved`/`removed`, adopción progresiva.
- **Calidad**: `terraform test`, tflint, Checkov/Trivy, terraform-docs; **políticas como código** (OPA/Conftest, Sentinel) y barreras del proveedor.
- Para el DBA: módulos estándar de bases de datos (PostgreSQL y Oracle, en varias nubes) que convierten el conocimiento del equipo en **autoservicio seguro** y homogéneo.

---

## 11. Referencias y documentación

- [Terraform — Modules](https://developer.hashicorp.com/terraform/language/modules)
- [Terraform — Module sources](https://developer.hashicorp.com/terraform/language/modules/sources)
- [Terraform — Module development (composition, providers within modules)](https://developer.hashicorp.com/terraform/language/modules/develop)
- [Terraform — Tests (terraform test, mocks)](https://developer.hashicorp.com/terraform/language/tests)
- [terraform-aws-modules/rds](https://registry.terraform.io/modules/terraform-aws-modules/rds/aws/latest)
- [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/)
- [TFLint](https://github.com/terraform-linters/tflint)
- [Checkov](https://www.checkov.io/)
- [Conftest / Open Policy Agent](https://www.conftest.dev/)
- [terraform-docs](https://terraform-docs.io/)

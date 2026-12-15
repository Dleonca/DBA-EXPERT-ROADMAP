# Semana 63 · Día 3 — Cloud, migraciones y seguridad empresarial: Variables

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Variables de entrada, valores locales y salidas en Terraform: tipos, validación, precedencia, valores sensibles y gestión por entornos
> **Tecnologías:** Terraform 1.6+ / OpenTofu (atributos opcionales con valores por defecto desde 1.3; validaciones que referencian otras variables desde 1.9; variables y valores efímeros desde 1.10; argumentos de solo escritura desde 1.11). Los ejemplos usan los proveedores de AWS, Azure y OCI.

---

## 1. Introducción

### 1.1 Definición

En Terraform:

- Las **variables de entrada** (`variable`) son los **parámetros** de una configuración o módulo: permiten usar el mismo código con valores distintos (entorno, tamaño, región, retención de backups).
- Los **valores locales** (`locals`) son **expresiones con nombre** calculadas a partir de variables, atributos de recursos u otros locales.
- Las **salidas** (`output`) son los **resultados** expuestos por una configuración o módulo (endpoint de la base de datos, ARN de un secreto, identificador de un grupo de seguridad).

### 1.2 Propósito

- **Reutilizar** el mismo código para producción, preproducción y desarrollo con valores distintos.
- **Validar** entradas para impedir configuraciones incorrectas (clases no permitidas, retenciones insuficientes, entornos inexistentes).
- **Proteger** valores sensibles en la salida (y, con mecanismos recientes, también en el estado).
- **Conectar** configuraciones y módulos entre sí a través de salidas.

### 1.3 Importancia y contexto

Igual que en Ansible (S56D4), separar **código** y **datos** es la clave para mantener una plataforma de bases de datos homogénea: los estándares (cifrado, HA, retención) viven en el código y los módulos (día 5); lo que cambia entre bases de datos y entornos (tamaño, nombre, versión) entra por variables, **validadas**. Esta lección se apoya en Terraform y proveedores (días 1–2) y prepara el estado (día 4) y los módulos (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Declaración de variables

```hcl
variable "entorno" {
  description = "Entorno de despliegue"
  type        = string
  validation {
    condition     = contains(["desarrollo", "preproduccion", "produccion"], var.entorno)
    error_message = "El entorno debe ser desarrollo, preproduccion o produccion."
  }
}

variable "clase_instancia" {
  description = "Clase de instancia RDS"
  type        = string
  default     = "db.r7g.large"
}

variable "retencion_backups_dias" {
  type    = number
  default = 14
  validation {
    condition     = var.retencion_backups_dias >= 7 && var.retencion_backups_dias <= 35
    error_message = "La retención de backups debe estar entre 7 y 35 días."
  }
}
```

| Argumento | Función |
|---|---|
| `type` | Tipo esperado (se valida y convierte) |
| `default` | Valor por defecto (sin él, la variable es obligatoria) |
| `description` | Documentación (también para `terraform-docs`) |
| `validation` | Reglas con mensaje de error (varias por variable) |
| `sensitive` | Oculta el valor en la salida del plan y de la CLI |
| `nullable` | Si admite `null` (por defecto, sí) |
| `ephemeral` (1.10+) | Valor que no se guarda en el plan ni en el estado (solo utilizable en contextos efímeros) |

### 2.2 Tipos

| Tipo | Ejemplo |
|---|---|
| `string`, `number`, `bool` | `"17.2"`, `500`, `true` |
| `list(string)` | `["eu-west-1a", "eu-west-1b"]` |
| `set(string)` | Colección sin orden ni duplicados (para `for_each`) |
| `map(string)` | `{ sistema = "erp", tier = "0" }` |
| `object({...})` | Estructura con atributos tipados |
| `tuple([...])` | Lista de tipos distintos por posición |
| `any` | Cualquiera (evitar en interfaces de módulos) |

Objetos con **atributos opcionales** (Terraform 1.3+):

```hcl
variable "bases_datos" {
  type = map(object({
    clase           = string
    almacenamiento  = number
    multi_az        = optional(bool, true)
    version         = optional(string, "17.2")
    retencion_dias  = optional(number, 14)
    parametros      = optional(map(string), {})
  }))
}
```

### 2.3 Formas de asignar valores y precedencia

De **menor** a **mayor** prioridad (la última gana):

```text
 1. Valor por defecto (default) en el bloque variable
 2. Variables de entorno TF_VAR_<nombre>
 3. terraform.tfvars
 4. terraform.tfvars.json
 5. *.auto.tfvars / *.auto.tfvars.json (en orden alfabético)
 6. -var-file=archivo.tfvars y -var nombre=valor en la línea de comandos (en el orden en que aparecen)
```

Si una variable obligatoria no recibe valor, Terraform la pide interactivamente (en pipelines se usa `-input=false` para que falle en su lugar).

### 2.4 Locals y salidas

```hcl
locals {
  nombre_base = "pg-${var.sistema}-${var.entorno}"
  es_prod     = var.entorno == "produccion"
  etiquetas   = merge(var.etiquetas_comunes, { sistema = var.sistema, entorno = var.entorno })
}

output "endpoint" {
  description = "Endpoint de conexión de la base de datos"
  value       = aws_db_instance.this.address
}

output "secreto_admin_arn" {
  value     = aws_db_instance.this.master_user_secret[0].secret_arn
  sensitive = false            # el ARN no es secreto; el valor del secreto no se expone
}
```

---

## 3. Arquitectura

### 3.1 Gestión de entornos: directorios frente a workspaces

| Enfoque | Funcionamiento | Ventajas | Inconvenientes |
|---|---|---|---|
| **Un directorio por entorno** (configuración raíz + `.tfvars` + backend propios) | `entornos/produccion/bd-erp`, `entornos/preproduccion/bd-erp` llaman al mismo módulo con valores distintos | Estados, credenciales y permisos **separados**; diferencias explícitas | Algo de repetición (mitigada con módulos) |
| **Workspaces de Terraform** (`terraform workspace`) | Misma configuración, un estado por workspace | Menos archivos | Mismo código y backend para todos; fácil aplicar en el workspace equivocado; credenciales compartidas |
| **Herramientas de orquestación** (Terragrunt, HCP Terraform workspaces) | Generan configuraciones/estados por entorno | Reducen repetición | Herramienta adicional |

Para bases de datos de producción se recomienda **separación por directorio** (o workspaces de HCP Terraform con permisos distintos), de modo que un plan de preproducción **no pueda** tocar producción.

### 3.2 Flujo de valores

```text
 produccion.tfvars / variables de entorno del pipeline / salidas de otras configuraciones
        │
        ▼
 Variables de la configuración raíz (validadas)
        │
        ▼
 locals (nombres, etiquetas, decisiones según entorno: es_prod → multi_az, retención...)
        │
        ▼
 Argumentos de módulos y recursos
        │
        ▼
 outputs (endpoint, ARN, IDs) ──► otras configuraciones (remote state / data sources), pipelines, personas
```

### 3.3 Compartir valores entre configuraciones

| Mecanismo | Uso |
|---|---|
| **Fuentes de datos** del proveedor (`data "aws_vpc"`, `data "aws_db_subnet_group"`) | Buscar recursos existentes por nombre/etiqueta: desacoplado |
| `terraform_remote_state` | Leer salidas del estado de otra configuración (requiere acceso a ese estado, que contiene todo lo demás) |
| Parámetros publicados (SSM Parameter Store, App Configuration, OCI Vault) | Una configuración escribe identificadores; otras los leen |
| Variables del pipeline | Valores inyectados entre etapas |

Las fuentes de datos o los parámetros publicados son preferibles a `terraform_remote_state` cuando se quiere limitar el acceso al estado (que puede contener secretos).

---

## 4. Funcionamiento interno

### 4.1 Validación

- Las reglas `validation` se evalúan en `plan` antes de calcular cambios; el error muestra el mensaje definido.
- Desde Terraform 1.9, las condiciones pueden referenciar **otras variables** (por ejemplo, exigir Multi-AZ si el entorno es producción).
- Otras comprobaciones:

| Mecanismo | Uso |
|---|---|
| `precondition` / `postcondition` (en `lifecycle` de recursos, data sources y outputs) | Comprobar supuestos (por ejemplo, que la subred tiene al menos dos zonas; que la instancia creada está cifrada) |
| Bloques `check` (1.5+) | Aserciones continuas que avisan sin bloquear (por ejemplo, que el endpoint responde) |

### 4.2 Valores sensibles

| Mecanismo | Efecto | Limitación |
|---|---|---|
| `sensitive = true` en variable o salida | Oculta el valor en la salida de `plan`/`apply`; se propaga a las expresiones que lo usan | **El valor se guarda en el estado y en planes guardados** |
| Funciones `sensitive()` / `nonsensitive()` | Marcar o desmarcar valores | Desmarcar exige criterio |
| **Variables/valores efímeros** (`ephemeral = true`, recursos efímeros, 1.10+) | No se persisten en el plan ni en el estado | Solo utilizables en contextos que los admiten |
| **Argumentos de solo escritura** (*write-only*, 1.11+, por ejemplo `password_wo` en algunos recursos) | El proveedor envía el valor a la API pero no lo guarda en el estado | Requieren soporte del proveedor y del recurso; se cambia con un argumento de versión (`password_wo_version`) |
| Delegar el secreto al servicio | `manage_master_user_password` (RDS), autenticación Entra/IAM | Depende del servicio |

### 4.3 Expresiones útiles

| Expresión | Ejemplo |
|---|---|
| Condicional | `multi_az = local.es_prod ? true : var.multi_az` |
| `for` | `{ for k, v in var.bases_datos : k => v if v.retencion_dias >= 14 }` |
| `merge`, `lookup`, `coalesce`, `try` | Combinar mapas, valores por defecto, tolerancia a atributos ausentes |
| `format`, `lower`, `replace`, `substr` | Construir nombres conformes a las reglas del servicio |
| `cidrsubnet` | Calcular subredes |
| `jsonencode`, `yamlencode`, `templatefile` | Generar políticas JSON, archivos de configuración |

### 4.4 `count` y `for_each` con variables

```hcl
resource "aws_db_instance" "replicas" {
  for_each            = toset(var.zonas_replicas)          # una réplica por zona indicada
  identifier          = "${local.nombre_base}-r-${each.key}"
  replicate_source_db = aws_db_instance.principal.identifier
  availability_zone   = each.key
  instance_class      = var.clase_instancia
}
```

- `for_each` con claves estables (nombres) es preferible a `count` con índices: con `count`, eliminar un elemento intermedio **reindexa** y puede destruir/recrear recursos que no cambiaron (peligroso con bases de datos).

---

## 5. Conceptos técnicos importantes

### 5.1 Diseño de variables para bases de datos

| Principio | Ejemplo |
|---|---|
| **Pocas variables, con significado** | `tier` en lugar de diez booleanos; el código deriva HA, retención y alarmas del tier |
| **Valores por defecto seguros** | `deletion_protection = true`, `publicly_accessible = false`, cifrado activado, sin opción de desactivarlos en módulos estándar |
| **Validaciones con los estándares** | Retención mínima por tier, clases permitidas, versiones soportadas, nombres con formato |
| **Objetos tipados** para estructuras | Una variable `object` con atributos opcionales en lugar de muchas variables sueltas |
| **Sin secretos en `.tfvars`** | Secretos de gestores, identidad cloud, argumentos de solo escritura |
| **Documentación** | `description` en todas las variables y salidas |

### 5.2 Archivos `.tfvars` y Git

| Archivo | ¿En Git? |
|---|---|
| `produccion.tfvars`, `preproduccion.tfvars` (sin secretos) | Sí: son la configuración de cada entorno, revisada por PR |
| `*.auto.tfvars` locales de pruebas personales | No (`.gitignore`) |
| Archivos con secretos | **Nunca** |

### 5.3 Variables de entorno en pipelines

- `TF_VAR_<nombre>` permite inyectar valores desde el pipeline (por ejemplo, desde un gestor de secretos o desde salidas de etapas anteriores).
- Las variables de entorno del pipeline no deben imprimirse en los registros (máscaras de secretos del sistema de CI).
- `TF_INPUT=0` / `-input=false` evita que un pipeline quede esperando una entrada interactiva.

### 5.4 Salidas y contratos

Las salidas forman parte del **contrato** de una configuración o módulo (día 5): otros equipos o pipelines dependen de ellas (endpoint, puerto, ARN del secreto, ID del grupo de seguridad para permitir el acceso). Cambiar o eliminar salidas es un cambio incompatible (S55D5).

---

## 6. Ejemplos ilustrativos

### 6.1 Variables de una configuración raíz para una base de datos

```hcl
# variables.tf
variable "sistema" {
  type        = string
  description = "Nombre corto del sistema (minúsculas, sin espacios)"
  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{1,20}$", var.sistema))
    error_message = "sistema: minúsculas, números y guiones, 2-21 caracteres."
  }
}

variable "entorno" {
  type = string
  validation {
    condition     = contains(["desarrollo", "preproduccion", "produccion"], var.entorno)
    error_message = "Entorno no válido."
  }
}

variable "tier" {
  type        = number
  description = "Criticidad: 0 (máxima) a 3"
  validation {
    condition     = contains([0, 1, 2, 3], var.tier)
    error_message = "tier debe ser 0, 1, 2 o 3."
  }
}

variable "clase_instancia" {
  type = string
  validation {
    condition     = can(regex("^db\\.(r7g|r6g|m7g|m6g|t4g)\\.", var.clase_instancia))
    error_message = "Clase no permitida por el estándar (familias r/m Graviton; t solo en no producción)."
  }
}

variable "almacenamiento_gb" {
  type = number
}

variable "multi_az" {
  type    = bool
  default = true
  validation {
    condition     = var.entorno != "produccion" || var.multi_az     # Terraform 1.9+: referencia a otra variable
    error_message = "En producción Multi-AZ es obligatorio."
  }
}
```

**Qué representa:** entradas con significado y validadas contra los estándares de la organización (formato de nombres, clases permitidas, HA obligatoria en producción). Un PR con un valor no conforme falla en el `plan`, antes de llegar a la revisión humana.

### 6.2 Locals derivados del tier

```hcl
locals {
  es_prod = var.entorno == "produccion"

  politica_por_tier = {
    0 = { retencion = 35, pi_retencion = 731, monitorizacion_s = 15, copia_dr = true }
    1 = { retencion = 21, pi_retencion = 7,   monitorizacion_s = 30, copia_dr = true }
    2 = { retencion = 14, pi_retencion = 7,   monitorizacion_s = 60, copia_dr = false }
    3 = { retencion = 7,  pi_retencion = 7,   monitorizacion_s = 0,  copia_dr = false }
  }
  politica = local.politica_por_tier[var.tier]

  nombre = "pg-${var.sistema}-${var.entorno}"
  etiquetas = {
    sistema = var.sistema
    entorno = var.entorno
    tier    = tostring(var.tier)
    backup  = "tier${var.tier}"           # selección automática en planes de AWS Backup (S61D3)
  }
}
```

**Qué representa:** la política de la organización (S62D3, DBA-STD-07) codificada una vez: el tier determina retención, monitorización y copia a DR, en lugar de depender de que cada equipo elija bien cada valor. Los valores son ilustrativos.

### 6.3 Archivos de valores por entorno

```hcl
# entornos/produccion/bd-erp/produccion.tfvars
sistema           = "erp"
entorno           = "produccion"
tier              = 0
clase_instancia   = "db.r7g.2xlarge"
almacenamiento_gb = 500
```

```hcl
# entornos/preproduccion/bd-erp/preproduccion.tfvars
sistema           = "erp"
entorno           = "preproduccion"
tier              = 2
clase_instancia   = "db.r7g.large"
almacenamiento_gb = 200
multi_az          = false
```

```bash
terraform -chdir=entornos/produccion/bd-erp plan -input=false -var-file=produccion.tfvars -out=plan.out
```

**Qué representa:** el mismo código con valores distintos por entorno, versionados y revisados; las diferencias entre entornos son explícitas y legibles en Git.

### 6.4 Contraseña de solo escritura (Terraform 1.11+ y proveedor compatible)

```hcl
ephemeral "random_password" "admin" {
  length  = 32
  special = true
}

resource "aws_db_instance" "laboratorio" {
  identifier          = "pg-lab"
  engine              = "postgres"
  instance_class      = "db.t4g.medium"
  allocated_storage   = 20
  username            = "dba_admin"
  password_wo         = ephemeral.random_password.admin.result   # no se guarda en el estado
  password_wo_version = 1                                        # incrementar para rotar
  skip_final_snapshot = true
}
```

**Qué representa:** una contraseña generada como valor **efímero** y enviada como argumento de **solo escritura**: llega a la API pero no queda en el plan ni en el estado (la contraseña debe guardarse por otro medio, por ejemplo, escribiéndola en un gestor de secretos con un recurso que también admita valores efímeros/solo escritura). Disponibilidad según las versiones de Terraform y del proveedor; en servicios que lo permiten, delegar la contraseña al servicio (`manage_master_user_password`) es aún más sencillo.

### 6.5 Salidas para otros equipos

```hcl
output "conexion" {
  description = "Datos de conexión para las aplicaciones (sin credenciales)"
  value = {
    host           = aws_db_instance.this.address
    puerto         = aws_db_instance.this.port
    base_datos     = "erp"
    secreto_arn    = aws_db_instance.this.master_user_secret[0].secret_arn
    sg_cliente_id  = aws_security_group.clientes_bd.id     # grupo que deben usar las aplicaciones para acceder
  }
}

resource "aws_ssm_parameter" "endpoint" {
  name  = "/bd/${var.sistema}/${var.entorno}/endpoint"
  type  = "String"
  value = aws_db_instance.this.address
}
```

**Qué representa:** una salida estructurada (contrato) para los equipos de aplicaciones y la publicación del endpoint en Parameter Store, de modo que otras configuraciones lo lean sin acceder al estado de la base de datos.

---

## 7. Variables en configuraciones de PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Variables típicas | Versión, clase, almacenamiento/IOPS, parámetros (`map(string)`), extensiones, HA, réplicas, retención | Edición, versión, licencia (LI/BYOL), shape/ECPU, almacenamiento, juego de caracteres, nombre de CDB/PDB, Data Guard |
| Validaciones útiles | Familia del grupo de parámetros coherente con la versión; extensiones permitidas | Juego de caracteres (`AL32UTF8`), combinaciones edición/licencia válidas |
| Secretos | Contraseña gestionada por el servicio o IAM/Entra | Contraseña administrativa (Vault/secretos, solo escritura si se soporta), wallets |

---

## 8. Enfoque profesional DBA

- **Variables pocas, tipadas, documentadas y validadas** con los estándares de la organización.
- **Derivar decisiones** (HA, retención, monitorización) de atributos de alto nivel (tier, entorno) mediante `locals`.
- **Un directorio (y estado) por entorno** con su `.tfvars` versionado.
- **Nunca secretos en `.tfvars`** ni en Git; preferir secretos gestionados por el servicio, identidad cloud, valores efímeros y argumentos de solo escritura.
- **`for_each` con claves estables** en lugar de `count` para recursos de bases de datos.
- **Salidas como contrato** estable; publicar identificadores para otros equipos sin exponer el estado.

---

## 9. Consideraciones técnicas

- **`sensitive`** solo oculta en la salida: el valor sigue en el estado.
- **La precedencia** de valores puede sorprender: la última asignación gana.
- **`count`** con listas puede provocar reemplazos al reordenar o eliminar elementos.
- **Las validaciones entre variables** requieren Terraform 1.9+.
- **Los valores efímeros y de solo escritura** requieren versiones recientes de Terraform y de los proveedores.
- **Los workspaces** comparten código y backend: riesgo de aplicar en el entorno equivocado.
- **Las variables de entorno** del pipeline pueden filtrarse en los registros si no se enmascaran.

---

## 10. Resumen conceptual

- **Variables** (`variable`): parámetros con `type`, `default`, `description`, `validation`, `sensitive`, `nullable`, `ephemeral`; **locals**: expresiones con nombre; **outputs**: resultados y contratos.
- **Tipos**: primitivos, colecciones, `object` con **atributos opcionales**.
- **Precedencia**: default < `TF_VAR_` < `terraform.tfvars` < `*.auto.tfvars` < `-var-file`/`-var`.
- **Entornos**: preferir **directorios y estados separados** a workspaces compartidos.
- **Validación** (`validation`, precondiciones, `check`) para aplicar los estándares en el `plan`.
- **Secretos**: `sensitive` no los saca del estado; usar secretos gestionados por el servicio, identidad cloud, **valores efímeros** y **argumentos de solo escritura**.

---

## 11. Referencias y documentación

- [Terraform — Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
- [Terraform — Local values](https://developer.hashicorp.com/terraform/language/values/locals)
- [Terraform — Output values](https://developer.hashicorp.com/terraform/language/values/outputs)
- [Terraform — Type constraints (optional attributes)](https://developer.hashicorp.com/terraform/language/expressions/type-constraints)
- [Terraform — Custom conditions (validation, pre/postconditions, check)](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions)
- [Terraform — Ephemeral values y write-only arguments](https://developer.hashicorp.com/terraform/language/resources/ephemeral)
- [Terraform — Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces)
- [Terraform Registry — aws_db_instance (password_wo, manage_master_user_password)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)

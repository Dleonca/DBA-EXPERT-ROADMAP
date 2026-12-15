# Semana 63 · Día 4 — Cloud, migraciones y seguridad empresarial: State

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** El estado de Terraform: función, backends remotos, bloqueo, seguridad, operaciones sobre el estado, desviaciones y organización
> **Tecnologías:** Terraform 1.6+ / OpenTofu (bloques `moved` desde 1.1, `import` desde 1.5, `removed` desde 1.7; bloqueo nativo en S3 con `use_lockfile` desde 1.10; cifrado del estado en el cliente en OpenTofu 1.7+); backends S3, azurerm, oci, gcs, HCP Terraform.

---

## 1. Introducción

### 1.1 Definición

El **estado** (*state*) de Terraform es un documento (JSON) que **asocia cada recurso declarado en la configuración con el objeto real** que gestiona en la plataforma (por ejemplo, `aws_db_instance.erp` ↔ la instancia `pg-erp-prod` con su ID, ARN y todos sus atributos), junto con metadatos (dependencias, versión del proveedor, salidas). Terraform lo usa para saber **qué existe**, **qué le pertenece** y **qué cambiar** en cada `plan`.

### 1.2 Propósito

- **Mapear** configuración y realidad (los nombres de la configuración no bastan para identificar objetos reales).
- **Detectar cambios**: comparar configuración, estado y realidad.
- **Mejorar el rendimiento** (atributos en caché, dependencias registradas).
- **Coordinar el trabajo en equipo**: un estado compartido y bloqueado para evitar modificaciones simultáneas.

### 1.3 Importancia y contexto

El estado es la pieza **más delicada** de Terraform: si se pierde, Terraform "olvida" la base de datos y podría intentar crear otra (o dejar de gestionarla); si se corrompe o se edita mal, un `plan` puede proponer destruir recursos; si se filtra, expone **contraseñas y atributos sensibles**. Para un DBA, que gestiona los recursos más críticos de la plataforma, entender y proteger el estado es tan importante como proteger los backups (S61D3).

---

## 2. Fundamentos y conceptos

### 2.1 Contenido del estado

```json
{
  "version": 4,
  "terraform_version": "1.10.2",
  "serial": 57,
  "lineage": "3f1c2b6e-...",
  "outputs": { "erp_endpoint": { "value": "pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com", "type": "string" } },
  "resources": [
    {
      "mode": "managed",
      "type": "aws_db_instance",
      "name": "erp",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "attributes": {
            "id": "db-ABCDEFGHIJKLMNOPQRSTUVWXYZ",
            "identifier": "pg-erp-prod",
            "engine_version": "17.2",
            "address": "pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com",
            "password": null,
            "...": "..."
          },
          "dependencies": ["aws_db_parameter_group.pg17_erp", "aws_kms_key.rds_erp"]
        }
      ]
    }
  ]
}
```

| Campo | Significado |
|---|---|
| `serial` | Número de versión del estado, incrementado en cada escritura |
| `lineage` | Identificador único del estado (evita mezclar estados distintos) |
| `resources` | Recursos gestionados y fuentes de datos con sus atributos |
| `outputs` | Valores de salida |

Los atributos incluyen **todo** lo que devuelve el proveedor, incluidos valores **sensibles** (contraseñas pasadas como argumentos, claves privadas generadas, cadenas de conexión) salvo que se usen valores efímeros o argumentos de solo escritura (día 3).

### 2.2 Backends

| Backend | Almacenamiento | Bloqueo |
|---|---|---|
| `local` (por defecto) | Archivo `terraform.tfstate` en el directorio | Archivo local (no sirve para equipos) |
| **`s3`** | Bucket S3 (cifrado, versionado) | Archivo de bloqueo en S3 (`use_lockfile`, 1.10+) o tabla DynamoDB (método anterior) |
| **`azurerm`** | Contenedor de Azure Blob Storage | *Lease* del blob |
| **`oci`** (versiones recientes) / `s3` compatible con Object Storage | OCI Object Storage | Según backend |
| **`gcs`** | Google Cloud Storage | Nativo |
| **HCP Terraform / Terraform Enterprise** (`cloud`) | Servicio gestionado | Nativo, con historial, permisos y ejecución remota |
| `pg` | Base de datos PostgreSQL | *Advisory locks* |

### 2.3 Bloqueo del estado

- Antes de cualquier operación que pueda escribir el estado (`plan` con refresco, `apply`, `import`, `state ...`), Terraform adquiere un **bloqueo**; si otro proceso lo tiene, espera o falla.
- Evita que dos `apply` simultáneos corrompan el estado o hagan cambios contradictorios.
- `terraform force-unlock <ID>` libera un bloqueo huérfano (tras un proceso interrumpido): **solo** cuando se está seguro de que no hay otra ejecución en curso.

### 2.4 Comandos sobre el estado

| Comando | Función | Alternativa declarativa preferible |
|---|---|---|
| `terraform state list` | Listar recursos del estado | — |
| `terraform state show <dir>` | Atributos de un recurso | — |
| `terraform state mv <origen> <destino>` | Renombrar o mover un recurso dentro del estado (sin tocar el objeto real) | Bloque **`moved`** (1.1+) |
| `terraform state rm <dir>` | Dejar de gestionar un recurso (sin destruirlo) | Bloque **`removed`** con `destroy = false` (1.7+) |
| `terraform import` | Incorporar un objeto existente | Bloque **`import`** (1.5+) |
| `terraform state pull` / `push` | Descargar / subir el estado completo | Evitar `push` salvo recuperación |
| `terraform plan -refresh-only` / `apply -refresh-only` | Detectar / aceptar en el estado cambios hechos fuera de Terraform | — |

Los bloques declarativos (`moved`, `removed`, `import`) quedan **en el código**, se revisan en un PR y se aplican con el flujo normal de `plan`/`apply`, a diferencia de los comandos imperativos.

---

## 3. Arquitectura

### 3.1 Backend remoto seguro para el estado (AWS)

```text
 Cuenta de "plataforma/estado" (separada de las cargas de trabajo)
 └── Bucket S3 "tfstate-bases-datos"
       ├── Cifrado con clave KMS dedicada (política: solo roles de Terraform y administradores)
       ├── Versionado activado (recuperar versiones anteriores del estado)
       ├── Bloqueo de acceso público; política del bucket que exige TLS
       ├── Object Lock / replicación a otra región (opcional, para DR del estado)
       ├── Registro de accesos (CloudTrail data events / server access logs)
       └── Claves (rutas) por configuración:
             produccion/red/terraform.tfstate
             produccion/bd-erp/terraform.tfstate
             produccion/bd-erp-objetos/terraform.tfstate    (roles y privilegios, S63D2)
             preproduccion/...
 Roles IAM:
   terraform-plan-<entorno>   → leer estado + leer recursos
   terraform-apply-<entorno>  → leer/escribir estado + modificar recursos (solo desde el pipeline)
```

### 3.2 División del estado

| Criterio | Motivo |
|---|---|
| **Por entorno** | Un error en preproducción no afecta a producción; credenciales y permisos distintos |
| **Por componente / ciclo de vida** | Red (cambia poco), bases de datos (críticas), objetos internos de la BD, monitorización (cambia a menudo) |
| **Por equipo / propiedad** | Cada equipo gestiona su parte con sus permisos |
| **Por radio de impacto** | Las bases de datos de producción en estados pequeños y separados, con revisión estricta |

| Estado monolítico | Estados divididos |
|---|---|
| Un `plan` toca todo; lento; bloqueo compartido por todos | Planes rápidos y acotados; bloqueos independientes |
| Un error puede afectar a toda la plataforma | Radio de impacto limitado |
| Dependencias implícitas sencillas | Dependencias entre estados explícitas (data sources, parámetros publicados, día 3) |

### 3.3 HCP Terraform / Terraform Enterprise y alternativas

Ofrecen estado gestionado con cifrado, historial de versiones, bloqueo, **ejecuciones remotas** (plan/apply en el servicio), permisos por workspace, políticas (Sentinel/OPA), integración con VCS y detección de desviaciones. Alternativas: Atlantis, Spacelift, env0, Scalr, o pipelines propios con backend en almacenamiento de objetos.

---

## 4. Funcionamiento interno

### 4.1 Refresco y desviaciones

En cada `plan` (salvo `-refresh=false`), Terraform:

1. Lee el estado.
2. **Refresca**: consulta a la API el estado actual de cada recurso registrado.
3. Compara la configuración con el estado refrescado y propone cambios.

| Situación | Resultado en el plan |
|---|---|
| Alguien cambió un parámetro en la consola | Propone **revertirlo** al valor del código |
| El servicio cambió un atributo (versión menor automática, almacenamiento autoescalado, zona tras failover) | Propone revertirlo, salvo `ignore_changes` |
| Alguien **eliminó** el recurso fuera de Terraform | Propone **crearlo de nuevo** (¡una base de datos vacía!) |
| Recurso creado fuera de Terraform | No aparece (no está en el estado): importarlo si debe gestionarse |

`terraform plan -refresh-only` muestra solo las desviaciones; `terraform apply -refresh-only` las acepta en el estado (sin cambiar la infraestructura), útil tras operaciones legítimas fuera de Terraform (por ejemplo, un failover que cambió la zona del primario) antes de ajustar el código.

### 4.2 Refactorizaciones sin destruir: `moved`

Renombrar un recurso o moverlo a un módulo cambia su **dirección** en el estado (`aws_db_instance.erp` → `module.bd_erp.aws_db_instance.this`). Sin indicarlo, Terraform interpretaría "destruir el antiguo y crear el nuevo". El bloque `moved` declara la equivalencia:

```hcl
moved {
  from = aws_db_instance.erp
  to   = module.bd_erp.aws_db_instance.this
}
```

El `plan` muestra entonces el movimiento sin destruir ni crear.

### 4.3 Dejar de gestionar sin destruir: `removed`

```hcl
removed {
  from = aws_db_instance.legado
  lifecycle {
    destroy = false          # Terraform lo olvida, pero el objeto real sigue existiendo
  }
}
```

Útil para transferir un recurso a otra configuración (que lo importará) o dejarlo fuera de la gestión de Terraform.

### 4.4 Recuperación del estado

| Problema | Recuperación |
|---|---|
| Estado borrado o corrompido | Restaurar una **versión anterior** del objeto en el backend (versionado S3/Blob) |
| Estado de una versión anterior restaurado | Ejecutar `plan`: puede proponer crear recursos creados después; **importarlos** en lugar de crearlos |
| Estado perdido sin versiones | Reconstruir con bloques `import` para cada recurso existente (laborioso: razón para versionar y replicar el estado) |
| Bloqueo huérfano | `force-unlock` tras confirmar que no hay ejecuciones |
| Dos personas aplicaron con estados distintos (estado local) | Evitarlo con backend remoto y bloqueo; reconciliar con `refresh-only` e importaciones |

---

## 5. Conceptos técnicos importantes

### 5.1 El estado como secreto

| Riesgo | Mitigación |
|---|---|
| Contiene contraseñas, claves y cadenas de conexión | Evitar secretos en el estado (servicio gestiona la contraseña, IAM/Entra, valores efímeros, solo escritura); cifrar el backend con clave propia |
| Acceso amplio al bucket | Permisos mínimos por ruta/entorno; roles de plan (lectura) y de apply (escritura) separados |
| Copias del estado en portátiles (`state pull`, backends locales) | Prohibir backends locales en configuraciones compartidas; no descargar estados de producción |
| `terraform_remote_state` da acceso a todo el estado de otra configuración | Preferir data sources o parámetros publicados (día 3) |
| Cifrado solo en reposo del backend | OpenTofu permite además **cifrado en el cliente** del estado y de los planes |
| Registros del pipeline | No imprimir el estado ni salidas sensibles |

### 5.2 Planes guardados

- `terraform plan -out=plan.out` guarda el plan (incluye valores de configuración y del estado, potencialmente sensibles): tratarlo como un secreto y eliminarlo tras aplicarlo.
- Aplicar el **plan guardado** garantiza que se ejecuta exactamente lo revisado; si el estado cambió entre medias, Terraform rechaza el plan obsoleto.

### 5.3 El estado y las operaciones de bases de datos

| Operación fuera de Terraform | Efecto en el estado | Acción |
|---|---|---|
| Failover Multi-AZ / HA | Cambia la zona del primario | `ignore_changes` en la zona o `apply -refresh-only` |
| Promoción de una réplica (DR) | La réplica deja de serlo; el primario original puede no existir | Actualizar el código (la réplica pasa a ser la principal), `moved`/`removed`/`import` según el caso |
| Restauración PITR en una instancia nueva | Nueva instancia no gestionada | Importarla si pasa a ser la de producción; retirar la antigua del estado con `removed` |
| Ampliación de almacenamiento de emergencia en la consola | Desviación | Incorporar el nuevo valor al código |
| Actualización de versión por el proveedor | Desviación | `ignore_changes` en versiones menores o actualizar el código |

Los runbooks de incidentes (S52D4) deben incluir el paso de **reconciliar el código y el estado** tras la emergencia.

### 5.4 Detección periódica de desviaciones

Un trabajo programado (diario) que ejecuta `terraform plan -detailed-exitcode` en cada configuración: el código de salida 2 indica diferencias → alerta al equipo responsable. Es el equivalente a la reconciliación continua de los operadores (S59D4), pero informativo: la corrección pasa por un PR.

---

## 6. Ejemplos ilustrativos

### 6.1 Backend S3 con bloqueo nativo y cifrado

```hcl
terraform {
  backend "s3" {
    bucket       = "tfstate-bases-datos-123456789012"
    key          = "produccion/bd-erp/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    kms_key_id   = "arn:aws:kms:eu-west-1:123456789012:alias/tfstate"
    use_lockfile = true                       # bloqueo con archivo en S3 (Terraform 1.10+)
  }
}
```

```bash
aws s3api put-bucket-versioning --bucket tfstate-bases-datos-123456789012 \
  --versioning-configuration Status=Enabled
aws s3api put-public-access-block --bucket tfstate-bases-datos-123456789012 \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

**Qué representa:** el estado de la base de datos del ERP en un bucket dedicado, cifrado con una clave propia, versionado (recuperable) y sin acceso público, con bloqueo nativo (en versiones anteriores, `dynamodb_table` para el bloqueo). El bucket y la clave se crean en una configuración de "arranque" separada.

### 6.2 Backend en Azure Blob Storage

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate"
    storage_account_name = "sttfstatebd001"
    container_name       = "tfstate"
    key                  = "produccion/bd-erp.tfstate"
    use_azuread_auth     = true          # autenticación con Entra ID, sin claves de la cuenta de almacenamiento
    use_oidc             = true
  }
}
```

**Qué representa:** estado en un contenedor de Blob Storage con bloqueo por *lease* y acceso autenticado con Entra ID (con RBAC sobre la cuenta de almacenamiento), sin claves compartidas en el pipeline.

### 6.3 Refactorización a un módulo sin recrear la base de datos

```hcl
module "bd_erp" {
  source          = "../../../modulos/postgres-rds"
  sistema         = "erp"
  entorno         = "produccion"
  tier            = 0
  clase_instancia = "db.r7g.2xlarge"
}

moved {
  from = aws_db_instance.erp
  to   = module.bd_erp.aws_db_instance.this
}

moved {
  from = aws_db_parameter_group.pg17_erp
  to   = module.bd_erp.aws_db_parameter_group.this
}
```

```text
$ terraform plan
  # aws_db_instance.erp has moved to module.bd_erp.aws_db_instance.this
    resource "aws_db_instance" "this" { ... }
Plan: 0 to add, 0 to change, 0 to destroy.
```

**Qué representa:** al adoptar el módulo estándar (día 5), los recursos existentes **cambian de dirección** en el estado sin destruirse; el objetivo es un plan con 0 cambios (o solo cambios esperados y revisados).

### 6.4 Desviación tras un failover y reconciliación

```bash
terraform plan -refresh-only
#  ~ resource "azurerm_postgresql_flexible_server" "erp" {
#      ~ zone = "1" -> "2"
#      ~ high_availability { ~ standby_availability_zone = "2" -> "1" }
#    }
# Note: Objects have changed outside of Terraform

terraform apply -refresh-only        # registrar en el estado la situación real tras el failover
```

**Qué representa:** tras un failover legítimo, el estado se actualiza con la realidad (sin cambiar la infraestructura); si el código no usara `ignore_changes` para esos atributos, el siguiente `plan` intentaría "devolver" el primario a la zona original, lo que no debe ocurrir sin una decisión explícita.

### 6.5 Detección programada de desviaciones

```bash
#!/usr/bin/env bash
# deteccion_drift.sh — se ejecuta a diario en CI para cada configuración de bases de datos
set -uo pipefail
for dir in entornos/produccion/*/; do
  terraform -chdir="$dir" init -input=false -backend=true >/dev/null
  terraform -chdir="$dir" plan -input=false -lock=false -refresh-only -detailed-exitcode >/tmp/drift.txt 2>&1
  case $? in
    0) echo "OK      $dir" ;;
    2) echo "DRIFT   $dir"; notificar "Desviación en $dir" /tmp/drift.txt ;;
    *) echo "ERROR   $dir"; notificar "Error al planificar $dir" /tmp/drift.txt ;;
  esac
done
```

**Qué representa:** una comprobación diaria con un rol de solo lectura (`-lock=false` porque no escribe el estado) que avisa de cambios hechos fuera de Terraform (`notificar` es una función de la biblioteca común, S53D2). La corrección se hace con un PR, no automáticamente.

---

## 7. Estado de Terraform y bases de datos PostgreSQL/Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Atributos sensibles en el estado | Contraseñas de usuario maestro o de roles (proveedor `postgresql`) si se pasan como argumento | Contraseñas administrativas (`admin_password` en Autonomous/DB systems), wallets |
| Desviaciones frecuentes | Zona tras failover, versión menor, almacenamiento autoescalado | Versión/parches aplicados por el servicio, ECPU con autoescalado, roles de Data Guard tras switchover |
| Operaciones imperativas a reconciliar | Failover, promoción de réplicas, PITR | Switchover/failover de Data Guard, restauraciones |
| Backend en la misma nube | S3, Blob, GCS | OCI Object Storage (backend `oci` o compatible con S3) |

---

## 8. Enfoque profesional DBA

- **Backend remoto** cifrado con clave propia, **versionado**, sin acceso público, con **bloqueo**; nunca estados locales en configuraciones compartidas.
- **Dividir el estado** por entorno y componente; bases de datos de producción en estados propios y pequeños.
- **Tratar el estado y los planes como secretos**; minimizar secretos en ellos.
- **Preferir bloques `moved`, `removed` e `import`** a comandos `state` imperativos.
- **Reconciliar** el código y el estado tras operaciones fuera de Terraform (failover, promoción, PITR) como parte de los runbooks.
- **Detectar desviaciones** periódicamente y corregirlas por PR.
- **Saber recuperar** el estado desde versiones anteriores e importaciones.

---

## 9. Consideraciones técnicas

- **El estado contiene valores sensibles** aunque se marquen como `sensitive`.
- **Perder el estado** hace que Terraform deje de conocer los recursos (y pueda intentar recrearlos).
- **Un recurso eliminado fuera de Terraform** aparece en el plan para recrearse.
- **`force-unlock`** con una ejecución en curso puede corromper el estado.
- **`terraform state push`** puede sobrescribir un estado más reciente.
- **Los planes guardados** contienen datos sensibles y caducan si el estado cambia.
- **Las funciones** (`use_lockfile`, `removed`, cifrado en el cliente) dependen de la versión de Terraform/OpenTofu.

---

## 10. Resumen conceptual

- El **estado** mapea los recursos declarados con los objetos reales (IDs y atributos), incluye salidas y metadatos (`serial`, `lineage`), y **contiene valores sensibles**.
- **Backends remotos** (S3, azurerm, oci, gcs, HCP Terraform) con **cifrado**, **versionado** y **bloqueo**.
- **Organización**: estados separados por entorno y componente para limitar el radio de impacto.
- **Operaciones**: `state list/show`, y preferentemente bloques **`moved`**, **`removed`**, **`import`**; `plan/apply -refresh-only` para desviaciones.
- **Bases de datos**: reconciliar tras failovers, promociones y restauraciones; evitar recreaciones accidentales; detectar desviaciones periódicamente.
- **Recuperación** del estado desde versiones anteriores e importaciones.

---

## 11. Referencias y documentación

- [Terraform — State](https://developer.hashicorp.com/terraform/language/state)
- [Terraform — Backend configuration](https://developer.hashicorp.com/terraform/language/backend)
- [Terraform — Backend S3 (use_lockfile)](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform — Backend azurerm](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Terraform — Refactoring (moved blocks)](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [Terraform — Removing resources (removed blocks)](https://developer.hashicorp.com/terraform/language/resources/syntax#removing-resources)
- [Terraform — Sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data)
- [OpenTofu — State and plan encryption](https://opentofu.org/docs/language/state/encryption/)

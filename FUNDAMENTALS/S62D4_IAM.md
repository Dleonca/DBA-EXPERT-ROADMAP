# Semana 62 · Día 4 — Cloud, migraciones y seguridad empresarial: IAM

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Gestión de identidades y accesos (IAM) en la nube aplicada a bases de datos: AWS IAM, Microsoft Entra ID y Azure RBAC, OCI IAM; integración con la autenticación de PostgreSQL y Oracle
> **Tecnologías:** AWS IAM (políticas, roles, IAM Identity Center), Microsoft Entra ID y Azure RBAC, OCI IAM (compartimentos, políticas, grupos dinámicos), autenticación de bases de datos con identidades cloud (RDS IAM auth, Entra ID para PostgreSQL, IAM DB auth en OCI), identidades de cargas de trabajo en Kubernetes. Las sintaxis y funciones evolucionan; verificar en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

**IAM** (*Identity and Access Management*) es el conjunto de mecanismos que determinan **quién** (identidad: persona, aplicación, servicio) puede hacer **qué** (acciones) sobre **qué recursos**, **en qué condiciones**. En la nube, IAM controla el acceso a la **API del proveedor** (crear, modificar, borrar, leer instancias de bases de datos, backups, claves, redes) y, cada vez más, también la **autenticación en la propia base de datos** (tokens de identidad cloud en lugar de contraseñas).

### 1.2 Propósito

- **Proteger el plano de control**: que solo las identidades autorizadas puedan crear, modificar, restaurar o eliminar bases de datos, backups y claves.
- **Proteger el plano de datos**: que el acceso a los datos esté autenticado de forma fuerte, con privilegios mínimos y trazable.
- **Eliminar secretos de larga duración** (contraseñas, claves de acceso) mediante identidades administradas y credenciales temporales.
- **Cumplir** requisitos de segregación de funciones, auditoría y acceso privilegiado.

### 1.3 Importancia y contexto

En la nube, un error de IAM tiene consecuencias inmediatas: una identidad con permisos excesivos puede borrar una base de datos **y sus backups**, hacer pública una instantánea o descifrar datos. Esta lección conecta la seguridad de bases de datos (usuarios, roles, privilegios de PostgreSQL y Oracle) con el modelo de identidades de cada nube, y prepara las redes cloud (día 5) y la seguridad empresarial de la semana 65.

---

## 2. Fundamentos y conceptos

### 2.1 Plano de control y plano de datos

| Plano | Qué protege | Mecanismo |
|---|---|---|
| **Control** | Operaciones de gestión sobre los recursos cloud: crear/modificar/eliminar instancias, snapshots, réplicas, parámetros, claves KMS, redes | **IAM del proveedor** (políticas, roles, RBAC) |
| **Datos** | Lectura y modificación de los datos dentro de la base de datos | **Usuarios y roles del motor** (PostgreSQL, Oracle), con autenticación por contraseña, certificados, Kerberos o **tokens de identidad cloud** |

Ambos son necesarios: un usuario sin permisos IAM pero con la contraseña de la base de datos puede leer los datos; un usuario sin acceso a los datos pero con permisos IAM puede **restaurar una instantánea** en otra instancia y leerlos allí, o **borrar** la base de datos.

### 2.2 Tipos de identidades

| Tipo | Ejemplos | Credenciales |
|---|---|---|
| **Personas** | DBAs, desarrolladores, auditores | Federación con el proveedor de identidad corporativo (SSO), MFA |
| **Cargas de trabajo** (aplicaciones, scripts, pipelines) | Roles de IAM para EC2/Lambda/ECS, **identidades administradas** de Azure, **grupos dinámicos/principales de recurso** de OCI, identidades de workload en Kubernetes | **Temporales**, obtenidas automáticamente (sin secretos almacenados) |
| **Cuentas de servicio con secretos** | Claves de acceso, *service principals* con secretos | Secretos de larga duración: **evitar** o rotar |
| **Cuenta raíz / administrador global** | Root de AWS, Global Administrator de Entra, administrador del tenancy OCI | Uso excepcional, MFA fuerte, protegidas |

### 2.3 Principios

| Principio | Aplicación |
|---|---|
| **Mínimo privilegio** | Solo las acciones y recursos necesarios; nada de `*` en producción |
| **Segregación de funciones** | Quien administra la base de datos no gestiona las claves de cifrado ni puede borrar los backups inmutables; quien despliega no aprueba |
| **Credenciales temporales** | Roles y tokens en lugar de claves y contraseñas permanentes |
| **Acceso justo a tiempo** (*just-in-time*) | Privilegios elevados solo cuando se necesitan, con aprobación y caducidad |
| **MFA** | Obligatoria para personas, especialmente para acciones privilegiadas |
| **Trazabilidad** | Todas las acciones registradas (CloudTrail, Azure Activity Log, OCI Audit) y auditorías de la base de datos |
| **Revisión periódica** | Recertificación de accesos; eliminar permisos no usados |

### 2.4 Modelos de autorización

| Modelo | Descripción | Ejemplos |
|---|---|---|
| **RBAC** (basado en roles) | Permisos agrupados en roles asignados a identidades sobre un ámbito | Azure RBAC, roles de PostgreSQL/Oracle |
| **Políticas basadas en identidad** | Documentos de permisos asociados a usuarios/grupos/roles | Políticas de AWS IAM |
| **Políticas basadas en recurso** | Permisos definidos en el propio recurso | Políticas de claves KMS, de bóvedas de AWS Backup, de buckets S3 |
| **ABAC** (basado en atributos/etiquetas) | Permisos según etiquetas del recurso y de la identidad | Condiciones `aws:ResourceTag` en AWS, condiciones en Azure, etiquetas en políticas de OCI |
| **Políticas organizativas / barreras** | Límites que ninguna identidad de la cuenta puede superar | AWS SCP, Azure Policy, OCI Security Zones / cuotas |

---

## 3. Arquitectura

### 3.1 IAM en cada proveedor

| Concepto | AWS | Azure | OCI |
|---|---|---|---|
| Directorio de identidades | IAM / IAM Identity Center (federado con el IdP) | **Microsoft Entra ID** | OCI IAM (Identity Domains), federable |
| Organización de recursos | Organizations → cuentas | Management groups → suscripciones → grupos de recursos | Tenancy → **compartimentos** (jerárquicos) |
| Permisos | **Políticas JSON** (Effect, Action, Resource, Condition) asociadas a usuarios, grupos, roles; políticas de recurso | **Azure RBAC**: definiciones de rol asignadas a principales en un ámbito (grupo de administración, suscripción, grupo de recursos, recurso) | **Políticas en lenguaje declarativo**: `Allow group X to <verbo> <recurso> in compartment Y where <condición>` |
| Identidad de cargas de trabajo | **Roles IAM** (perfil de instancia, rol de tarea, IRSA / EKS Pod Identity) | **Identidades administradas** (sistema/usuario), Workload Identity (AKS) | **Grupos dinámicos** e **instance/resource principals**, Workload Identity (OKE) |
| Barreras organizativas | **SCP** (Service Control Policies) | **Azure Policy**, bloqueos de recursos | **Security Zones**, cuotas, políticas a nivel de tenancy |
| Registro de auditoría | **CloudTrail** | **Activity Log** (+ logs de Entra ID) | **Audit** |

### 3.2 Autenticación en la base de datos con identidades cloud

| Servicio | Mecanismo | Funcionamiento |
|---|---|---|
| RDS/Aurora PostgreSQL | **IAM database authentication** | El cliente pide un token firmado (`generate-db-auth-token`, válido 15 min) con su identidad IAM (permiso `rds-db:connect` sobre el usuario de la base de datos); el usuario de PostgreSQL tiene el rol `rds_iam` |
| Azure Flexible Server | **Microsoft Entra ID** | El cliente obtiene un token de acceso de Entra (usuario, grupo o identidad administrada) y lo usa como contraseña; el servidor tiene administradores de Entra y roles asociados a principales |
| OCI Autonomous / Base Database | **IAM database authentication** (tokens de OCI IAM) | Usuarios globales de la base de datos asociados a grupos o usuarios de OCI IAM; el cliente usa un token de base de datos |
| RDS for Oracle / Oracle en general | **Kerberos**, **Microsoft Entra ID** / **OCI IAM** (según versión y servicio), **Active Directory** (CMU) | Integración del directorio con la base de datos |

Ventajas: sin contraseñas almacenadas en las aplicaciones, revocación centralizada (deshabilitar la identidad), MFA para personas, auditoría unificada. La **autorización** dentro de la base de datos sigue siendo con roles y privilegios del motor.

### 3.3 Arquitectura de acceso para una plataforma de bases de datos

```text
 Personas (DBAs)                        IdP corporativo (SSO + MFA)
   │                                          │ federación
   ▼                                          ▼
 Acceso a la consola/API cloud con ROLES por función y entorno
   ├── dba-lectura          (describir, métricas, logs)                    → siempre
   ├── dba-operador         (reiniciar, modificar parámetros, failover,
   │                          crear snapshots)                             → producción: JIT con aprobación
   ├── dba-administrador    (crear/eliminar instancias, cambiar red/cifrado) → excepcional, JIT, MFA
   └── backup-custodio      (gestionar bóvedas de backup) — personas distintas de dba-administrador
 Acceso a los datos
   ├── DBAs: token cloud → rol de base de datos de administración (auditado)
   └── Aplicaciones: identidad de carga de trabajo → token → rol de aplicación (privilegios mínimos)
 Barreras: SCP/Azure Policy impiden desactivar el cifrado, hacer públicas instancias/instantáneas,
           eliminar bóvedas inmutables o actuar fuera de las regiones permitidas
 Registro: CloudTrail / Activity Log / OCI Audit → SIEM; auditoría de la base de datos → SIEM
```

### 3.4 Acceso de emergencia (*break-glass*)

- Cuentas o roles de emergencia con privilegios amplios para cuando falle la federación o el proceso habitual.
- Credenciales custodiadas (por ejemplo, en sobres físicos o en un gestor de secretos con doble control), **MFA**, uso **alertado** y revisado tras cada uso.
- Incluidos en los runbooks de DR (S51D2): si se pierde el IdP, ¿cómo se accede a la consola para promover la base de datos de DR?

---

## 4. Funcionamiento interno

### 4.1 Evaluación de políticas en AWS (simplificado)

1. Por defecto, todo está **denegado**.
2. Una **denegación explícita** (`Deny`) en cualquier política aplicable gana siempre.
3. Las **SCP** de la organización y los **límites de permisos** (*permissions boundaries*) restringen el máximo posible.
4. Se requiere un **permiso explícito** (`Allow`) en una política de identidad o de recurso.
5. Las **condiciones** (etiquetas, origen, MFA, hora) refinan los permisos.

### 4.2 Azure RBAC

- **Asignación de rol** = principal + definición de rol + ámbito; se hereda hacia abajo (de suscripción a grupos de recursos y recursos).
- Roles integrados (Owner, Contributor, Reader, y específicos de servicio) y **roles personalizados** con acciones concretas (`Microsoft.DBforPostgreSQL/flexibleServers/read`, `.../restart/action`...).
- **Asignaciones de denegación** y **bloqueos de recursos** (`CanNotDelete`) protegen recursos críticos.
- **Privileged Identity Management (PIM)**: activación de roles justo a tiempo con aprobación y duración limitada.

### 4.3 Políticas de OCI

```text
Allow group dba-operadores to use database-family in compartment bd-produccion
Allow group dba-administradores to manage database-family in compartment bd-produccion
  where request.user.mfaTotpVerified = 'true'
Allow dynamic-group dg-app-erp to use autonomous-databases in compartment bd-produccion
Allow group backup-custodios to manage recovery-service-family in compartment backups
```

- Verbos de menor a mayor: `inspect`, `read`, `use`, `manage`.
- Familias de recursos (`database-family`, `autonomous-database-family`) agrupan tipos.
- Las políticas se adjuntan a un compartimento y se heredan en los compartimentos hijos.
- **Grupos dinámicos**: instancias o recursos que cumplen reglas (por compartimento, etiquetas) y actúan como principales.

### 4.4 Identidades de cargas de trabajo en Kubernetes

| Proveedor | Mecanismo | Uso con bases de datos |
|---|---|---|
| AWS EKS | IRSA (IAM Roles for Service Accounts) / EKS Pod Identity | El Pod obtiene credenciales temporales de un rol IAM → token de RDS IAM auth, acceso a Secrets Manager, S3 de backups |
| Azure AKS | Microsoft Entra Workload ID | El Pod obtiene un token de Entra → autenticación en Flexible Server, Key Vault |
| OCI OKE | Workload Identity | El Pod actúa como principal de OCI → Vault, Object Storage, IAM DB auth |

Esto permite, por ejemplo, que el operador de PostgreSQL (S59) suba los backups a S3/Blob/Object Storage **sin claves de acceso** almacenadas en Secrets.

---

## 5. Conceptos técnicos importantes

### 5.1 Permisos peligrosos para bases de datos

| Permiso (ejemplos AWS) | Riesgo | Control |
|---|---|---|
| `rds:DeleteDBInstance`, `rds:DeleteDBCluster` | Eliminar bases de datos | Solo administradores con JIT; protección contra borrado; SCP con condición |
| `rds:DeleteDBSnapshot`, `backup:DeleteRecoveryPoint` | Eliminar backups | Separación de funciones; Vault Lock; cuenta de backup separada |
| `rds:ModifyDBSnapshotAttribute` (compartir instantáneas) | Exfiltración de datos (instantánea compartida con otra cuenta o pública) | SCP que lo deniegue o restrinja; alertas |
| `rds:RestoreDBInstanceFromDBSnapshot` / `RestoreDBInstanceToPointInTime` | Restaurar en una instancia accesible y leer los datos | Restringido; restauraciones solo en subredes controladas |
| `rds:ModifyDBInstance` con `PubliclyAccessible` o `MasterUserPassword` | Exposición / toma de control | Permiso restringido; AWS Config; alertas (una SCP no puede filtrar esta acción por `PubliclyAccessible`) |
| `kms:Decrypt`, `kms:ScheduleKeyDeletion`, cambios de política de clave | Acceso a datos cifrados / pérdida irreversible de backups | Custodios separados; política de clave restrictiva |
| `secretsmanager:GetSecretValue` | Leer contraseñas de la base de datos | Solo la carga de trabajo que lo necesita |
| `rds-db:connect` con comodines | Acceso a cualquier usuario de cualquier base de datos | Recursos concretos (`dbuser:<id>/<usuario>`) |

Equivalentes existen en Azure (acciones `Microsoft.DBforPostgreSQL/*`, `Microsoft.KeyVault/*`) y OCI (verbos `manage` sobre `database-family`, `vaults`, `keys`).

### 5.2 Integrar IAM cloud con los roles de la base de datos

| Capa | Ejemplo |
|---|---|
| Identidad cloud | Grupo de Entra `grp-dba-postgres`, rol IAM `app-erp-runtime`, grupo dinámico `dg-app-erp` |
| Usuario de base de datos | Rol PostgreSQL `grp-dba-postgres` (Entra) / `app_erp_iam` con `rds_iam` / usuario global de Oracle mapeado a un grupo de IAM |
| Privilegios en la base de datos | `GRANT app_erp_rw TO app_erp_iam`; los roles de grupo definen los permisos sobre esquemas y tablas (S58D5) |
| Auditoría | Registro de conexiones con la identidad real (no usuarios compartidos) |

Evitar **usuarios compartidos** (varios DBAs con la misma cuenta): se pierde la trazabilidad.

### 5.3 Secretos frente a identidades

| Escenario | Preferencia |
|---|---|
| Aplicación en la misma nube | Identidad de carga de trabajo → token de base de datos (sin contraseña) |
| Aplicación que no admite tokens | Contraseña en un gestor de secretos con **rotación automática**, leída con la identidad de la carga de trabajo |
| Herramientas de terceros fuera de la nube | Federación de identidades de workload (OIDC) o secretos con rotación |
| Acceso humano | SSO + MFA → token; nunca contraseñas compartidas |

### 5.4 Auditoría del plano de control

- Activar y centralizar **CloudTrail** (todas las regiones, organización), **Activity Log** y **OCI Audit**, con retención y protección contra manipulación.
- Alertas sobre eventos críticos: eliminación de instancias o instantáneas, compartición de instantáneas, cambios de acceso público, desactivación de cifrado/registros, cambios en políticas de claves, uso de cuentas de emergencia.
- Correlación con la auditoría de la base de datos (pgAudit, auditoría unificada de Oracle) en el SIEM (S60D5).

---

## 6. Ejemplos ilustrativos

### 6.1 Política AWS para operadores DBA con restricciones

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LecturaGeneral",
      "Effect": "Allow",
      "Action": ["rds:Describe*", "rds:ListTagsForResource", "pi:GetResourceMetrics",
                 "pi:DescribeDimensionKeys", "cloudwatch:GetMetricData", "logs:FilterLogEvents"],
      "Resource": "*"
    },
    {
      "Sid": "OperacionSoloSistemasPropios",
      "Effect": "Allow",
      "Action": ["rds:RebootDBInstance", "rds:CreateDBSnapshot", "rds:ModifyDBParameterGroup",
                 "rds:FailoverDBCluster"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/equipo": "dba" },
        "Bool": { "aws:MultiFactorAuthPresent": "true" }
      }
    },
    {
      "Sid": "NuncaBorrarNiCompartir",
      "Effect": "Deny",
      "Action": ["rds:DeleteDBInstance", "rds:DeleteDBCluster", "rds:DeleteDBSnapshot",
                 "rds:DeleteDBClusterSnapshot", "rds:ModifyDBSnapshotAttribute",
                 "rds:ModifyDBClusterSnapshotAttribute"],
      "Resource": "*"
    }
  ]
}
```

**Qué representa:** el rol de operador puede observar todo y operar (reiniciar, crear instantáneas, cambiar parámetros, failover) solo en recursos etiquetados del equipo y con MFA, pero **nunca** borrar bases de datos o instantáneas ni compartirlas; esas acciones quedan para un rol administrativo excepcional.

### 6.2 SCP de organización: barreras para bases de datos

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SinCrearInstanciasPublicas",
      "Effect": "Deny",
      "Action": ["rds:CreateDBInstance", "rds:CreateDBInstanceReadReplica",
                 "rds:RestoreDBInstanceFromDBSnapshot", "rds:RestoreDBInstanceFromS3",
                 "rds:RestoreDBInstanceToPointInTime"],
      "Resource": "*",
      "Condition": { "Bool": { "rds:PubliclyAccessible": "true" } }
    },
    {
      "Sid": "SinBasesDeDatosSinCifrar",
      "Effect": "Deny",
      "Action": ["rds:CreateDBInstance", "rds:CreateDBCluster"],
      "Resource": "*",
      "Condition": { "Bool": { "rds:StorageEncrypted": "false" } }
    },
    {
      "Sid": "SoloRegionesUE",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*"],
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["eu-west-1", "eu-central-1"] } }
    }
  ]
}
```

**Qué representa:** límites que ninguna identidad de las cuentas de la organización puede saltarse (ni siquiera administradores de la cuenta): no se pueden crear ni restaurar instancias públicas, no se pueden crear bases de datos sin cifrar y los recursos solo se crean en regiones de la UE (residencia de datos).

**Límite de esta política:** no impide hacer pública una instancia **ya existente**. `rds:ModifyDBInstance` no admite la condición `rds:PubliclyAccessible`: si se añade a la regla, la denegación no se aplica y da una seguridad falsa. Ese caso se cubre con otras medidas: conceder `rds:ModifyDBInstance` a pocos roles, usar subredes sin ruta a Internet, detectar el cambio con la regla `rds-instance-public-access-check` de AWS Config y alertar sobre la llamada (ejemplo 6.5). Las claves de condición disponibles deben verificarse para cada acción en la referencia de autorización de AWS.

### 6.3 Rol personalizado de Azure para operadores de PostgreSQL

```json
{
  "Name": "Operador PostgreSQL Flexible",
  "IsCustom": true,
  "Description": "Leer, reiniciar y cambiar parámetros de servidores PostgreSQL Flexible",
  "Actions": [
    "Microsoft.DBforPostgreSQL/flexibleServers/read",
    "Microsoft.DBforPostgreSQL/flexibleServers/restart/action",
    "Microsoft.DBforPostgreSQL/flexibleServers/configurations/*",
    "Microsoft.Insights/metrics/read",
    "Microsoft.Insights/diagnosticSettings/read"
  ],
  "NotActions": [],
  "AssignableScopes": ["/subscriptions/<sub>/resourceGroups/rg-erp-prod"]
}
```

```bash
az role definition create --role-definition @operador-postgresql.json
az role assignment create --assignee-object-id <id-grupo-dba> --assignee-principal-type Group \
  --role "Operador PostgreSQL Flexible" --scope /subscriptions/<sub>/resourceGroups/rg-erp-prod
az lock create --name no-borrar-pg-erp --lock-type CanNotDelete \
  --resource-group rg-erp-prod --resource-name pg-erp-prod \
  --resource-type Microsoft.DBforPostgreSQL/flexibleServers
```

**Qué representa:** permisos operativos acotados al grupo de recursos de producción para el grupo de DBAs de Entra ID (que con PIM podría activarse solo cuando se necesita), y un bloqueo que impide eliminar el servidor incluso a quien tenga permisos de escritura. Los nombres de acciones deben comprobarse en la documentación del proveedor.

### 6.4 Aplicación en EKS con IRSA y RDS IAM auth

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: erp-api
  namespace: erp
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/erp-api-runtime
```

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "rds-db:connect",
    "Resource": "arn:aws:rds-db:eu-west-1:123456789012:dbuser:db-ABCDEFGHIJKLMNOPQRSTUVWXYZ/app_erp_iam"
  }]
}
```

```python
import boto3, psycopg

token = boto3.client("rds").generate_db_auth_token(
    DBHostname="pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com", Port=5432, DBUsername="app_erp_iam")
conn = psycopg.connect(host="pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com", dbname="erp",
                       user="app_erp_iam", password=token, sslmode="verify-full",
                       sslrootcert="/etc/ssl/rds/global-bundle.pem")
```

**Qué representa:** el Pod de la aplicación obtiene credenciales temporales del rol IAM asociado a su ServiceAccount y genera un token de base de datos válido 15 minutos; ninguna contraseña existe en el código, en Secrets de Kubernetes ni en variables de entorno, y el permiso está limitado a un usuario concreto de una instancia concreta (identificada por su `DbiResourceId`).

### 6.5 Alerta de eventos críticos del plano de control (EventBridge sobre CloudTrail)

```json
{
  "source": ["aws.rds"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": ["DeleteDBInstance", "DeleteDBCluster", "DeleteDBSnapshot",
                  "ModifyDBSnapshotAttribute", "ModifyDBInstance"]
  }
}
```

**Qué representa:** cualquier intento de borrar bases de datos o instantáneas, compartirlas o modificar instancias genera un evento enrutado al equipo de seguridad y DBA (con un filtro adicional, por ejemplo, para `ModifyDBInstance` con cambios de acceso público). Equivalentes: alertas sobre el Activity Log en Azure y reglas de eventos sobre OCI Audit.

---

## 7. IAM con PostgreSQL y Oracle en la nube

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Autenticación con identidad cloud | RDS IAM auth, Entra ID (Azure), IAM (OCI PostgreSQL según disponibilidad), IAM DB auth (Cloud SQL) | OCI IAM (Autonomous, Base Database 19c+ según versión), Entra ID (19c+ según RU), Kerberos/AD (RDS for Oracle) |
| Mapeo a roles del motor | Roles de PostgreSQL (`rds_iam`, principales de Entra) | Usuarios globales mapeados a grupos/usuarios del directorio |
| Superusuario en servicios gestionados | No (`rds_superuser`, `azure_pg_admin`) | No SYSDBA (RDS); `ADMIN` (Autonomous) |
| Auditoría de la base de datos | pgAudit | Auditoría unificada |

---

## 8. Enfoque profesional DBA

- **Separar plano de control y plano de datos** y proteger ambos.
- **Roles por función y entorno**, con mínimo privilegio, MFA y **JIT** para operaciones de producción.
- **Segregación de funciones**: administración de bases de datos, custodia de backups y gestión de claves en manos distintas.
- **Barreras organizativas** (SCP, Azure Policy, Security Zones) para lo que nunca debe ocurrir (bases de datos públicas, sin cifrar, fuera de regiones permitidas).
- **Identidades de carga de trabajo y tokens** en lugar de secretos permanentes; si hay secretos, en gestores con rotación.
- **Integrar la identidad cloud con los roles del motor**, sin usuarios compartidos.
- **Auditar y alertar** sobre acciones críticas; planificar el **acceso de emergencia**.
- **Revisar periódicamente** permisos y accesos.

---

## 9. Consideraciones técnicas

- **Los permisos de restauración** permiten leer datos aunque no se tenga acceso a la base de datos original.
- **Una denegación explícita** prevalece sobre cualquier permiso (AWS).
- **Los tokens de base de datos** caducan (RDS: 15 minutos para establecer la conexión): los pools deben renovarlos al abrir conexiones nuevas.
- **La autenticación con identidad cloud** tiene límites de tasa de conexión en algunos servicios.
- **Las asignaciones de rol** se heredan en Azure y las políticas en los compartimentos hijos de OCI.
- **La pérdida del IdP** puede bloquear el acceso: plan de emergencia.
- **Sintaxis y acciones** de las políticas cambian con los servicios.

---

## 10. Resumen conceptual

- **IAM** decide quién puede hacer qué sobre qué recursos: en la nube protege el **plano de control** (API del proveedor) y, con autenticación integrada, el **plano de datos**.
- Proveedores: **AWS IAM** (políticas JSON, roles, SCP, CloudTrail), **Entra ID + Azure RBAC** (asignaciones por ámbito, PIM, Azure Policy, bloqueos), **OCI IAM** (compartimentos, políticas declarativas, grupos dinámicos, Audit).
- Principios: **mínimo privilegio**, **segregación de funciones**, **credenciales temporales**, **JIT**, **MFA**, **trazabilidad**, **revisión**.
- **Autenticación en la base de datos con identidad cloud** (RDS IAM auth, Entra ID, OCI IAM DB auth) y **identidades de workload** (IRSA/Pod Identity, Workload ID) eliminan contraseñas en aplicaciones.
- Riesgos clave: borrado o compartición de backups, restauraciones no autorizadas, claves KMS, bases de datos públicas → **barreras**, **alertas** y **custodia separada**.

---

## 11. Referencias y documentación

- [AWS IAM — User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS — Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS Organizations — Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Amazon RDS — Identity and access management](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAM.html)
- [Azure RBAC — Documentación](https://learn.microsoft.com/azure/role-based-access-control/overview)
- [Microsoft Entra Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
- [OCI IAM — Policies](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policies.htm)
- [Oracle Database Security Guide — Authenticating and Authorizing IAM Users for Oracle DBaaS](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Amazon EKS — IAM roles for service accounts / Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html)

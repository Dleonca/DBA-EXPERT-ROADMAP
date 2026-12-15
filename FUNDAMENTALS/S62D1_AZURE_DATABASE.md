# Semana 62 · Día 1 — Cloud, migraciones y seguridad empresarial: Azure Database

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Azure Database for PostgreSQL – Flexible Server y opciones de Oracle en Azure
> **Tecnologías:** Azure Database for PostgreSQL – Flexible Server (PostgreSQL 13–17 según disponibilidad; el antiguo *Single Server* está retirado), Azure CLI, Azure Monitor, Microsoft Entra ID, Azure Key Vault; Oracle Database@Azure. Funciones, SKU, límites y precios cambian con frecuencia: verificar en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

**Azure Database for PostgreSQL – Flexible Server** es el servicio PaaS de Microsoft Azure para PostgreSQL gestionado: Azure opera la infraestructura, el sistema operativo, la instalación y parcheo del motor, los backups y la alta disponibilidad, y el cliente gestiona la base de datos, su configuración permitida, la seguridad de acceso y el rendimiento. Para Oracle, Azure ofrece principalmente **Oracle Database@Azure** (servicios de Oracle Cloud Infrastructure —Exadata, Autonomous Database— desplegados en centros de datos de Azure) y la opción de instalar Oracle en máquinas virtuales.

### 1.2 Propósito

- Proporcionar PostgreSQL gestionado integrado con el ecosistema de Azure (Entra ID, redes virtuales, Key Vault, Azure Monitor, Defender for Cloud).
- Ofrecer alta disponibilidad entre zonas, backups con PITR, réplicas de lectura y entre regiones, y PgBouncer integrado.
- Permitir a organizaciones con inversión en Microsoft ejecutar PostgreSQL y Oracle en Azure.

### 1.3 Importancia y contexto

Tras AWS (semana 61), esta semana compara otros proveedores y conceptos transversales: Azure (hoy), OCI (día 2), servicios administrados en general (día 3), IAM (día 4) y redes cloud (día 5). El DBA debe ser capaz de trasladar los conceptos (HA, backups, réplicas, seguridad, monitorización) entre proveedores y reconocer **las diferencias** de cada uno.

---

## 2. Fundamentos y conceptos

### 2.1 Componentes de un Flexible Server

| Componente | Descripción |
|---|---|
| **Servidor** (*flexible server*) | Instancia de PostgreSQL con su versión, cómputo, almacenamiento y red |
| **Nivel de cómputo** | **Burstable** (B, cargas ligeras con créditos), **General Purpose** (D) y **Memory Optimized** (E) |
| **Almacenamiento** | Premium SSD (IOPS según tamaño, con opciones de rendimiento adicional) o Premium SSD v2 (IOPS y rendimiento configurables, según disponibilidad); crecimiento automático opcional; no se puede reducir |
| **Parámetros del servidor** | Equivalente a `postgresql.conf` (estáticos requieren reinicio) |
| **Extensiones** | Lista permitida (`azure.extensions`), algunas requieren `shared_preload_libraries` |
| **PgBouncer integrado** | Pooler gestionado en el mismo servidor (puerto 6432) |
| **Red** | Acceso público con reglas de cortafuegos, **acceso privado** (integración con VNet en una subred delegada) o **Private Endpoint** |
| **Autenticación** | PostgreSQL (contraseñas) y/o **Microsoft Entra ID** |
| **Ventana de mantenimiento** | Gestionada por el sistema o personalizada |

### 2.2 Alta disponibilidad

| Modo | Arquitectura | Uso |
|---|---|---|
| Sin HA | Un servidor | Desarrollo/pruebas |
| **HA en la misma zona** | Standby síncrono en la misma zona de disponibilidad | Protección frente a fallos del servidor |
| **HA con redundancia de zona** (*zone-redundant*) | Standby **síncrono** en **otra zona** de la región | Producción (fallo de zona) |

- El standby **no** es legible; el failover es automático (DNS del servidor apunta al nuevo primario) y típicamente de uno a dos minutos.
- La replicación al standby es la replicación en streaming síncrona de PostgreSQL; el almacenamiento de cada nodo es independiente (a diferencia del Multi-AZ instance de RDS, basado en almacenamiento).

### 2.3 Réplicas y recuperación ante desastres

| Opción | Descripción |
|---|---|
| **Réplicas de lectura** | Asíncronas (streaming), en la misma región o en otra (**geo-réplicas**), con su propio endpoint |
| **Promoción** | Convierte la réplica en servidor independiente; con **endpoints virtuales** (*virtual endpoints*) se puede cambiar de primario sin modificar la cadena de conexión de las aplicaciones |
| **Backups georredundantes** | Copia de los backups en la región emparejada; permite **geo-restauración** (RPO de horas) |

### 2.4 Backups

| Aspecto | Comportamiento |
|---|---|
| Automáticos | Instantáneas del almacenamiento + WAL; retención de 7 a 35 días |
| PITR | Restauración a un instante en un **servidor nuevo** |
| Redundancia | Local/zonal o **georredundante** (se elige al crear el servidor) |
| Retención larga | Integración con **Azure Backup** para retención de larga duración (según disponibilidad) o backups lógicos (`pg_dump`) |
| Restauración | Siempre a un servidor nuevo; la geo-restauración restaura en la región emparejada |

---

## 3. Arquitectura

### 3.1 Despliegue típico en producción

```text
 Suscripción / grupo de recursos "rg-erp-prod" (región West Europe)
 ├── VNet "vnet-erp" (10.40.0.0/16)
 │    ├── snet-app   (aplicaciones: AKS, App Service, VMs)
 │    └── snet-pg    (subred DELEGADA a Microsoft.DBforPostgreSQL/flexibleServers)
 │          └── Flexible Server "pg-erp-prod" (acceso privado)
 │                 primario (zona 1) ◄──síncrono──► standby (zona 2)   [HA zone-redundant]
 │                 PgBouncer integrado :6432
 ├── Zona DNS privada "pg-erp-prod.private.postgres.database.azure.com" vinculada a la VNet
 ├── Key Vault (clave gestionada por el cliente para cifrado, secretos)
 ├── Identidad administrada (para acceder a Key Vault)
 ├── Log Analytics (diagnósticos: logs y métricas)
 └── Geo-réplica "pg-erp-dr" en North Europe (DR)
```

### 3.2 Acceso privado frente a Private Endpoint

| Modelo | Características |
|---|---|
| **Acceso público** | Endpoint público con reglas de cortafuegos por IP (y opción de permitir servicios de Azure); solo para casos controlados |
| **Acceso privado (integración con VNet)** | El servidor se despliega **dentro** de una subred delegada; solo accesible desde la VNet (y redes conectadas); requiere zona DNS privada; la elección es en la creación |
| **Private Endpoint** | El servidor tiene acceso público deshabilitado y se expone a través de una IP privada en la subred del cliente (Private Link); facilita el acceso desde varias VNets/suscripciones |

### 3.3 Seguridad

| Capa | Mecanismo |
|---|---|
| Red | Acceso privado / Private Endpoint, NSG en las subredes de clientes |
| Transporte | TLS obligatorio (`require_secure_transport`), versión mínima de TLS |
| Identidad | Microsoft Entra ID (usuarios, grupos, identidades administradas) además de contraseñas; un administrador de Entra para el servidor |
| Cifrado en reposo | Siempre activado; claves de Microsoft o **clave gestionada por el cliente** en Key Vault (CMK, elegida al crear) |
| Auditoría | pgAudit + diagnósticos a Log Analytics; Microsoft Defender for open-source relational databases |
| Privilegios | El administrador del servidor es miembro de `azure_pg_admin` (no superusuario) |

### 3.4 Otras opciones de PostgreSQL y Oracle en Azure

| Opción | Uso |
|---|---|
| **Elastic clusters** en Flexible Server (basados en Citus) / Azure Cosmos DB for PostgreSQL | Escalado horizontal (*sharding*) |
| PostgreSQL en **AKS** con operadores (S59) | Control total en Kubernetes |
| PostgreSQL en **VMs** | Autogestión |
| **Oracle Database@Azure** | Exadata Database Service y Autonomous Database operados por Oracle en centros de datos de Azure, con integración de red y facturación en Azure |
| **Oracle en VMs de Azure** | Autogestión (licencias y soporte según políticas de Oracle para nubes autorizadas) |

---

## 4. Funcionamiento interno

### 4.1 Parámetros y extensiones

- Los parámetros se modifican con el portal, la CLI o IaC; los estáticos requieren reinicio.
- Las extensiones deben estar en la lista permitida (`azure.extensions`) antes de `CREATE EXTENSION`; las que requieren precarga se añaden a `shared_preload_libraries` (reinicio).
- Parámetros específicos del servicio controlan funciones como PgBouncer integrado (`pgbouncer.enabled`), Query Store (`pg_qs.query_capture_mode`) o la versión mínima de TLS.

### 4.2 Failover con HA

1. El servicio detecta el fallo del primario (o se solicita un failover planificado/forzado).
2. Promueve el standby síncrono y actualiza el registro DNS del servidor.
3. Las aplicaciones reconectan (reintentos, TTL corto, no cachear IP).
4. Se reconstruye un nuevo standby.

Con HA, el mantenimiento planificado se aplica primero al standby y luego se hace failover, reduciendo la interrupción.

### 4.3 Actualizaciones

- **Menores**: automáticas en la ventana de mantenimiento.
- **Mayores**: actualización **in situ** gestionada (usa `pg_upgrade`, con parada; se toma un backup previo) o migración a un servidor nuevo (replicación lógica, servicio de migración de Azure).
- Las versiones tienen fechas de fin de soporte; existe soporte extendido según la política vigente.

### 4.4 Monitorización

| Fuente | Contenido |
|---|---|
| **Azure Monitor metrics** | CPU, memoria, IOPS, almacenamiento, conexiones, lag de réplicas, transacciones, métricas de PgBouncer |
| **Métricas mejoradas** (opcionales) | Más detalle del motor (actividad, autovacuum, etc.) |
| **Diagnostic settings** | Logs de PostgreSQL, sesiones, Query Store, autovacuum → Log Analytics / Storage / Event Hubs |
| **Query Store** | Historial de consultas y esperas (similar a `pg_stat_statements` + muestreo) |
| **Query Performance Insight** / **Intelligent Tuning** / recomendaciones de índices | Análisis y sugerencias |
| **Alertas de Azure Monitor** | Reglas de métricas y de logs (KQL) con grupos de acción |
| **Prometheus/Grafana** | postgres_exporter contra el servidor; Azure Monitor managed service for Prometheus y Azure Managed Grafana |

---

## 5. Conceptos técnicos importantes

### 5.1 Comparación con AWS RDS/Aurora

| Aspecto | Azure Flexible Server | AWS RDS for PostgreSQL | Aurora PostgreSQL |
|---|---|---|---|
| HA | Standby síncrono (misma zona o zona distinta), no legible | Multi-AZ instance (standby no legible) / Multi-AZ DB cluster (legibles) | Réplicas sobre almacenamiento compartido |
| Réplicas | Lectura y geo-réplicas; endpoints virtuales | Read replicas (misma/otra región, cascada) | Aurora Replicas, Global Database |
| Backups | 7–35 días, LRS/ZRS/GRS | 0/1–35 días; copias entre regiones; AWS Backup | 1–35 días continuo; AWS Backup |
| Pooler | PgBouncer integrado | RDS Proxy (servicio aparte) | RDS Proxy |
| Red privada | VNet integration / Private Endpoint | VPC (subnet group), PrivateLink para algunos casos | Ídem |
| Identidad | Microsoft Entra ID | IAM auth | IAM auth |
| Superusuario | `azure_pg_admin` | `rds_superuser` | `rds_superuser` |
| Oracle | Oracle Database@Azure / VMs | RDS for Oracle / RDS Custom / Oracle Database@AWS | — |

### 5.2 Limitaciones a tener en cuenta

- Sin superusuario ni acceso al sistema operativo; extensiones solo de la lista permitida.
- Decisiones **en la creación** que no se pueden cambiar después (según la versión del servicio): modelo de red (público/privado con VNet), redundancia de los backups, cifrado con CMK; algunas requieren restaurar en un servidor nuevo para cambiarlas.
- El almacenamiento no se puede reducir.
- Las réplicas de lectura no se pueden encadenar indefinidamente ni ser síncronas.

### 5.3 Oracle Database@Azure

- Servicios de Oracle (Exadata Database Service, Autonomous Database) físicamente en centros de datos de Azure, gestionados por OCI (día 2), conectados a las VNets del cliente con baja latencia.
- Se aprovisionan desde Azure (Marketplace, portal) y se administran con las herramientas de OCI para las funciones específicas de Oracle (Data Guard, parches, backups).
- Útil para aplicaciones en Azure que necesitan Oracle con funciones completas (RAC en Exadata, Data Guard) sin migrar de motor.

### 5.4 Infraestructura como código

Flexible Server se define con **Bicep/ARM**, **Terraform** (proveedor `azurerm`, semana 63) o la CLI; parámetros, reglas de red, configuración de HA, backups, diagnósticos y alertas en Git y revisados por PR.

---

## 6. Ejemplos ilustrativos

### 6.1 Creación de un servidor de producción con Azure CLI

```bash
az postgres flexible-server create \
  --resource-group rg-erp-prod --name pg-erp-prod --location westeurope \
  --version 17 \
  --tier MemoryOptimized --sku-name Standard_E8ds_v5 \
  --storage-size 1024 --storage-auto-grow Enabled \
  --high-availability ZoneRedundant --zone 1 --standby-zone 2 \
  --vnet vnet-erp --subnet snet-pg \
  --private-dns-zone pg-erp-prod.private.postgres.database.azure.com \
  --backup-retention 35 --geo-redundant-backup Enabled \
  --admin-user dba_admin --admin-password "$(az keyvault secret show --vault-name kv-erp \
       --name pg-admin-inicial --query value -o tsv)" \
  --tags sistema=erp entorno=produccion tier=0
```

**Qué representa:** un servidor PostgreSQL 17 en una subred privada delegada, con HA entre zonas, almacenamiento con crecimiento automático, 35 días de PITR y backups georredundantes, y la contraseña inicial leída desde Key Vault (en lugar de escribirla; aun así viaja como argumento del proceso, por lo que en pipelines es preferible IaC con referencia a Key Vault o solo autenticación Entra ID). Los nombres de SKU, opciones y versiones disponibles dependen de la región y de la versión de la CLI; en la práctica se definiría con Terraform/Bicep.

### 6.2 Parámetros, extensiones y PgBouncer integrado

```bash
az postgres flexible-server parameter set -g rg-erp-prod -s pg-erp-prod \
  --name azure.extensions --value "PG_STAT_STATEMENTS,PGAUDIT,PG_TRGM"
az postgres flexible-server parameter set -g rg-erp-prod -s pg-erp-prod \
  --name shared_preload_libraries --value "pg_stat_statements,pgaudit"
az postgres flexible-server parameter set -g rg-erp-prod -s pg-erp-prod \
  --name pgbouncer.enabled --value true
az postgres flexible-server parameter set -g rg-erp-prod -s pg-erp-prod \
  --name log_min_duration_statement --value 1000
az postgres flexible-server restart -g rg-erp-prod -n pg-erp-prod        # aplicar estáticos
```

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE EXTENSION IF NOT EXISTS pgaudit;
```

**Qué representa:** permitir y precargar extensiones, activar el PgBouncer integrado (las aplicaciones se conectan al puerto 6432) y configurar el registro de consultas lentas.

### 6.3 Autenticación con Microsoft Entra ID

```bash
az postgres flexible-server ad-admin create -g rg-erp-prod -s pg-erp-prod \
  --display-name "grp-dba-postgres" --object-id 00000000-0000-0000-0000-000000000000 --type Group
```

```sql
-- Conectado como administrador de Entra: crear un rol para la identidad administrada de la aplicación
SELECT * FROM pgaadauth_create_principal('mi-app-erp', false, false);
GRANT app_erp_rw TO "mi-app-erp";
```

```bash
TOKEN=$(az account get-access-token --resource-type oss-rdbms --query accessToken -o tsv)
psql "host=pg-erp-prod.postgres.database.azure.com dbname=erp user=grp-dba-postgres sslmode=require password=$TOKEN"
```

**Qué representa:** un grupo de Entra ID como administrador del servidor, la identidad administrada de la aplicación como rol de base de datos (sin contraseñas almacenadas) y la conexión con un token de acceso temporal. Los nombres de las funciones y opciones pueden variar entre versiones del servicio.

### 6.4 Geo-réplica y promoción para DR

```bash
az postgres flexible-server replica create \
  --resource-group rg-erp-dr --replica-name pg-erp-dr \
  --source-server /subscriptions/<sub>/resourceGroups/rg-erp-prod/providers/Microsoft.DBforPostgreSQL/flexibleServers/pg-erp-prod \
  --location northeurope

# Desastre en West Europe: promover la réplica a servidor independiente
az postgres flexible-server replica promote -g rg-erp-dr -n pg-erp-dr --promote-mode standalone
```

**Qué representa:** una réplica asíncrona en la región de DR y su promoción (con pérdida de lo no replicado). Con **endpoints virtuales**, el cambio de rol puede hacerse sin modificar las cadenas de conexión. Las opciones de promoción (independiente o *switchover*) dependen de la versión del servicio.

### 6.5 Diagnósticos hacia Log Analytics y alerta

```bash
az monitor diagnostic-settings create --name diag-pg-erp \
  --resource $(az postgres flexible-server show -g rg-erp-prod -n pg-erp-prod --query id -o tsv) \
  --workspace law-plataforma \
  --logs '[{"category":"PostgreSQLLogs","enabled":true},{"category":"PostgreSQLFlexQueryStoreRuntime","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'

az monitor metrics alert create -g rg-erp-prod -n pg-erp-almacenamiento \
  --scopes $(az postgres flexible-server show -g rg-erp-prod -n pg-erp-prod --query id -o tsv) \
  --condition "avg storage_percent > 85" --window-size 15m --evaluation-frequency 5m \
  --action ag-dba-criticas --severity 1
```

```kusto
// Log Analytics: errores de PostgreSQL en la última hora
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.DBFORPOSTGRESQL" and Category == "PostgreSQLLogs"
| where errorLevel_s in ("ERROR", "FATAL", "PANIC")
| summarize count() by errorLevel_s, bin(TimeGenerated, 5m)
```

**Qué representa:** logs y Query Store enviados a Log Analytics para consultas KQL, y una alerta de almacenamiento enviada a un grupo de acción. Los nombres de categorías, tablas y métricas dependen de la versión del servicio y del modo de diagnóstico (tablas específicas del recurso o `AzureDiagnostics`).

---

## 7. PostgreSQL y Oracle en Azure

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Servicio gestionado | Azure Database for PostgreSQL – Flexible Server | Oracle Database@Azure (Exadata, Autonomous) |
| Autogestionado | VMs, AKS con operadores | VMs (licencia según política de nubes autorizadas) |
| HA | Standby síncrono (misma zona / zona distinta) | RAC (Exadata), Data Guard |
| DR | Geo-réplicas, geo-restauración | Data Guard entre regiones/zonas |
| Identidad | Microsoft Entra ID | IAM de OCI / Entra ID según servicio |

---

## 8. Enfoque profesional DBA

- **Elegir en la creación** con cuidado: red privada, redundancia de backups, cifrado con CMK, HA.
- **Producción**: HA con redundancia de zona, acceso privado, TLS, Entra ID, backups de 35 días georredundantes, geo-réplica según RPO/RTO.
- **Gestionar parámetros y extensiones** como código; PgBouncer integrado para las aplicaciones.
- **Monitorizar** con Azure Monitor, diagnósticos en Log Analytics, Query Store y alertas; integrar con la plataforma común.
- **Probar** failovers, restauraciones y promociones de réplicas.
- **Oracle**: evaluar Oracle Database@Azure cuando se necesitan funciones completas de Oracle en Azure.

---

## 9. Consideraciones técnicas

- **Single Server** está retirado: todo debe estar en Flexible Server.
- **Algunas opciones** (red, redundancia de backups, CMK) solo se eligen al crear.
- **El standby de HA** no es legible.
- **El almacenamiento** no se puede reducir.
- **Las extensiones** deben permitirse explícitamente.
- **Los nombres de SKU, métricas, categorías de logs y comandos** cambian con frecuencia.
- **Las licencias de Oracle** en nubes de terceros siguen políticas específicas.

---

## 10. Resumen conceptual

- **Azure Database for PostgreSQL – Flexible Server**: PostgreSQL gestionado con niveles **Burstable / General Purpose / Memory Optimized**, almacenamiento con crecimiento automático, **parámetros** y **extensiones** permitidas, **PgBouncer integrado**.
- **HA**: standby **síncrono** en la misma zona o **en otra zona**, no legible, failover automático.
- **Réplicas** de lectura y **geo-réplicas**, **endpoints virtuales**; **backups** de 7–35 días con PITR y opción **georredundante**.
- **Red**: acceso privado en subred delegada o **Private Endpoint**; **seguridad**: TLS, **Entra ID**, CMK en Key Vault, pgAudit, Defender.
- **Monitorización**: Azure Monitor, diagnósticos en Log Analytics (KQL), Query Store, alertas.
- **Oracle en Azure**: **Oracle Database@Azure** (Exadata/Autonomous operados por OCI) o VMs.

---

## 11. Referencias y documentación

- [Azure Database for PostgreSQL – Flexible Server — Documentación](https://learn.microsoft.com/azure/postgresql/flexible-server/)
- [Flexible Server — High availability concepts](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-high-availability)
- [Flexible Server — Backup and restore](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-backup-restore)
- [Flexible Server — Read replicas](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-read-replicas)
- [Flexible Server — Networking overview](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-networking)
- [Flexible Server — Microsoft Entra authentication](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-azure-ad-authentication)
- [Flexible Server — PgBouncer](https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-pgbouncer)
- [Oracle Database@Azure](https://learn.microsoft.com/azure/oracle/oracle-db/database-overview)
- [Azure CLI — az postgres flexible-server](https://learn.microsoft.com/cli/azure/postgres/flexible-server)

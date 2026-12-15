# Semana 62 · Día 5 — Cloud, migraciones y seguridad empresarial: Redes cloud

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Redes en la nube para bases de datos: redes virtuales, subredes, enrutamiento, cortafuegos, conectividad privada, híbrida y entre regiones, DNS, latencia y costes
> **Tecnologías:** AWS (VPC, Security Groups, NACL, PrivateLink, Transit Gateway, Direct Connect, Route 53), Azure (VNet, NSG, Private Link, Virtual WAN / hub-spoke, ExpressRoute, Private DNS), OCI (VCN, Security Lists, NSG, DRG, FastConnect, Private Endpoints). Nombres y funciones evolucionan; los costes de red varían por proveedor y región.

---

## 1. Introducción

### 1.1 Definición

Las **redes cloud** son las redes virtuales definidas por software que cada proveedor ofrece para conectar recursos (máquinas, bases de datos gestionadas, clústeres de Kubernetes) entre sí, con Internet, con otras redes del cliente en la nube y con sus centros de datos. Para una base de datos, la red determina **quién puede alcanzarla**, **por qué camino**, **con qué latencia** y **a qué coste**.

### 1.2 Propósito

- **Aislar** las bases de datos en redes privadas, sin exposición a Internet.
- **Controlar** qué orígenes pueden conectarse (aplicaciones, herramientas DBA, replicación, backups).
- **Conectar** de forma privada aplicaciones, regiones, cuentas, centros de datos y otros proveedores (replicación, DR, migraciones).
- **Minimizar la latencia** entre aplicación y base de datos y entre primario y réplicas.
- **Controlar costes** de transferencia de datos.

### 1.3 Importancia y contexto

Las semanas 57–58 trataron las redes de contenedores y de Kubernetes; los días 1–4 mencionaron VPC, subredes delegadas, private endpoints y grupos de seguridad. Esta lección da la visión de conjunto de las **redes cloud** desde el punto de vista del DBA: las decisiones de red afectan a la seguridad (S65), a la alta disponibilidad (latencia entre zonas para replicación síncrona), a la DR (conectividad entre regiones) y a las migraciones (semana 64: conectividad híbrida para replicar desde on-premise).

---

## 2. Fundamentos y conceptos

### 2.1 Equivalencias entre proveedores

| Concepto | AWS | Azure | OCI |
|---|---|---|---|
| Red virtual | **VPC** | **VNet** | **VCN** |
| Subred | Subnet (zonal) | Subnet (regional) | Subnet (regional o específica de un AD) |
| Cortafuegos con estado por recurso/interfaz | **Security Group** | **NSG** (en subred o NIC) / ASG | **NSG** |
| Cortafuegos de subred | Network ACL (sin estado) | NSG en subred | **Security List** |
| Tabla de rutas | Route table | Route table (UDR) | Route table |
| Salida a Internet | Internet Gateway | (salida por defecto / NAT Gateway) | Internet Gateway |
| Salida privada a Internet (NAT) | NAT Gateway | NAT Gateway | NAT Gateway |
| Acceso privado a servicios del proveedor | VPC endpoints (gateway/interface), **PrivateLink** | Service Endpoints, **Private Link / Private Endpoint** | **Service Gateway**, Private Endpoints |
| Conexión entre redes | VPC Peering, **Transit Gateway**, Cloud WAN | VNet Peering, **Virtual WAN** / hub-spoke | Local/Remote peering, **DRG** |
| Conexión con on-premise | Site-to-Site VPN, **Direct Connect** | VPN Gateway, **ExpressRoute** | IPSec VPN, **FastConnect** |
| DNS privado | Route 53 private hosted zones, Resolver | Azure Private DNS zones, DNS Private Resolver | Private DNS views/zones, Resolver |
| Registros de flujo | VPC Flow Logs | NSG/VNet flow logs | VCN Flow Logs |

### 2.2 Subredes públicas y privadas

| Tipo | Ruta por defecto | Uso |
|---|---|---|
| **Pública** | Hacia el Internet Gateway (los recursos pueden tener IP pública) | Balanceadores públicos, bastiones (si se usan) |
| **Privada** | Sin ruta directa a Internet (salida, si se necesita, por NAT) | **Aplicaciones** y **bases de datos** |
| **Aislada / de datos** | Sin salida a Internet; solo tráfico interno y endpoints privados de servicios | **Bases de datos** (recomendado) |

### 2.3 Cortafuegos: con estado y sin estado

| Tipo | Comportamiento | Ejemplo de regla para PostgreSQL |
|---|---|---|
| **Con estado** (Security Group, NSG) | Si se permite la entrada, la respuesta sale automáticamente | Entrada TCP 5432 desde el grupo de seguridad de las aplicaciones |
| **Sin estado** (NACL de AWS, Security Lists sin estado en OCI) | Hay que permitir explícitamente el tráfico de vuelta (puertos efímeros) | Entrada 5432 y salida 1024–65535 hacia la subred de aplicaciones |

Las reglas basadas en **grupos** (referenciar el grupo de seguridad de las aplicaciones en lugar de rangos de IP) siguen a los recursos aunque cambien de IP.

### 2.4 Latencia

| Trayecto | Latencia típica (orientativa) | Implicación |
|---|---|---|
| Misma zona de disponibilidad | Submilisegundo | Ideal aplicación ↔ base de datos |
| Entre zonas de la misma región | Del orden de 1 ms (o menos) | Replicación **síncrona** viable (HA Multi-AZ) |
| Entre regiones del mismo continente | Decenas de ms | Replicación **asíncrona** (DR) |
| Entre continentes | Cien ms o más | Asíncrona; lecturas locales |
| On-premise ↔ nube (VPN sobre Internet) | Variable | Migraciones y replicación con atención al ancho de banda |
| On-premise ↔ nube (enlace dedicado) | Estable y menor | Cargas híbridas, replicación continua |

Una aplicación que hace muchas consultas pequeñas (patrón "chatty") multiplica la latencia de red: colocar la aplicación y la base de datos en la misma región (y preferentemente en la misma zona para el primario) es esencial.

---

## 3. Arquitectura

### 3.1 Red de una plataforma de datos en una región (ejemplo AWS)

```text
 VPC "vpc-erp-prod" 10.40.0.0/16 (eu-west-1)
 ├── Subredes públicas (a/b/c) 10.40.0.0/20 ... → ALB público, NAT Gateways
 ├── Subredes de aplicación (a/b/c) 10.40.16.0/20 ... → EKS / EC2 (salida por NAT)
 ├── Subredes de datos (a/b/c) 10.40.64.0/20 ... → RDS/Aurora (DB subnet group), sin ruta a Internet
 │       SG-BD: entrada 5432 SOLO desde SG-APP y SG-DBA-TOOLS; sin otras reglas
 ├── VPC endpoints: S3 (gateway), Secrets Manager, KMS, CloudWatch Logs, STS (interface)
 │       → backups, secretos, claves y logs sin salir a Internet
 ├── Acceso administrativo: AWS Systems Manager Session Manager / bastión en subred privada
 │       → túnel a la base de datos sin abrir puertos a Internet
 ├── Transit Gateway → VPC compartida de herramientas, otras cuentas, Direct Connect a on-premise
 └── Flow Logs → análisis de tráfico y auditoría
```

### 3.2 Hub-and-spoke y conectividad entre cuentas/suscripciones

```text
                    ┌──────────── HUB (cuenta/suscripción de red) ────────────┐
 On-premise ═══════►│ Direct Connect / ExpressRoute / FastConnect + VPN backup │
                    │ Cortafuegos centralizado, DNS resolver, inspección       │
                    └──────┬───────────────┬───────────────┬──────────────────┘
                           │               │               │
                  Spoke producción   Spoke preproducción  Spoke herramientas (monitorización,
                  (apps + BD)        (apps + BD)          bastiones, CI/CD, repositorio DBA)
```

- El tráfico entre *spokes* pasa por el hub (control e inspección) o se permite selectivamente.
- Las herramientas del DBA (monitorización, backups lógicos, pipelines de migraciones) viven en un spoke propio con acceso controlado a los spokes de datos.

### 3.3 Exposición de servicios de bases de datos: endpoints privados

| Necesidad | Solución |
|---|---|
| Las aplicaciones de otra VPC/VNet/cuenta deben acceder a la base de datos | **Private Link / Private Endpoint** (exposición de un servicio en otra red sin unir las redes) o peering/Transit Gateway con reglas estrictas |
| La base de datos gestionada debe accederse solo por IP privada | Acceso privado del servicio (subred delegada en Azure, DB subnet group en AWS, private endpoint en OCI Autonomous) |
| Acceso a servicios del proveedor sin Internet (S3, Blob, Object Storage, KMS, secretos) | Endpoints de servicio privados (gateway/interface endpoints, service gateway) |
| Acceso de administración | Bastión gestionado / Session Manager / Azure Bastion / OCI Bastion, sin puertos públicos |

### 3.4 Conectividad híbrida y multinube

| Opción | Características | Uso DBA |
|---|---|---|
| **VPN site-to-site** | Cifrada sobre Internet; rápida de montar; ancho de banda y latencia variables | Laboratorios, respaldo del enlace dedicado, migraciones pequeñas |
| **Enlace dedicado** (Direct Connect, ExpressRoute, FastConnect) | Ancho de banda y latencia predecibles; no pasa por Internet (cifrado adicional recomendable: MACsec/IPsec/TLS) | Replicación continua on-premise ↔ nube, migraciones grandes, cargas híbridas |
| **Interconexión entre nubes** (por ejemplo, Azure–OCI Interconnect, Oracle Database@Azure con red integrada) | Baja latencia entre proveedores | Aplicación en una nube y base de datos en otra |
| **Transferencia física** (AWS Snowball, Azure Data Box, OCI Data Transfer) | Grandes volúmenes iniciales | Migraciones de muchos TB (semana 64) |

---

## 4. Funcionamiento interno

### 4.1 Resolución DNS de endpoints de bases de datos

- Los endpoints de las bases de datos gestionadas son **nombres DNS** que resuelven a IP privadas dentro de la red (y cambian de destino en un failover).
- Con **endpoints privados** y **zonas DNS privadas**, el mismo nombre debe resolver a la IP privada desde todas las redes que lo usan: en arquitecturas hub-spoke e híbridas se necesitan **resolvers DNS** y reenvío condicional (on-premise → nube para las zonas privadas).
- Un error de DNS (resolver a la IP pública o no resolver) es una causa frecuente de fallos de conexión tras migrar a endpoints privados.
- TTL bajos y clientes que no cachean la IP indefinidamente son necesarios para seguir los failovers (S61D1).

### 4.2 Tráfico de replicación y backups

| Flujo | Consideraciones de red |
|---|---|
| Primario ↔ standby síncrono (entre zonas) | Latencia baja y estable; ancho de banda para el volumen de WAL/redo |
| Primario → réplica asíncrona en otra región | Ancho de banda suficiente para el pico de generación de WAL/redo; coste de transferencia entre regiones; cifrado |
| Backups hacia almacenamiento de objetos | Endpoints privados (sin pasar por NAT, lo que además reduce costes); ancho de banda para la ventana de backup |
| Replicación lógica/DMS desde on-premise | Enlace dedicado o VPN; reglas de cortafuegos en ambos extremos; latencia y estabilidad |
| Monitorización (exporters, Prometheus) | Acceso a los puertos de métricas desde la red de herramientas |

### 4.3 Costes de red

| Tráfico | Coste típico |
|---|---|
| Entrada desde Internet | Normalmente gratuita |
| Dentro de la misma zona | Normalmente gratuito (con IP privada) |
| **Entre zonas** de la misma región | Frecuentemente facturado (por GB, en ambos sentidos en algunos proveedores) |
| **Entre regiones** | Facturado por GB |
| **Salida a Internet** | Facturado por GB (el más caro en general) |
| NAT Gateway | Coste por hora + por GB procesado (backups que salen por NAT pueden costar mucho; usar endpoints privados) |
| Endpoints privados / Private Link | Coste por hora + por GB |
| Enlaces dedicados | Puerto + transferencia (salida con tarifas reducidas) |

La replicación entre regiones, las réplicas en otras zonas, los backups mal enrutados y las aplicaciones en una zona distinta de la base de datos pueden generar costes de red relevantes: incluirlos en el análisis de coste (S62D3).

### 4.4 MTU y rendimiento

- Las redes cloud admiten MTU grandes (*jumbo frames*) dentro de la red virtual, pero menores a través de VPN, enlaces entre regiones o Internet; desajustes de MTU pueden provocar conexiones que se cuelgan con paquetes grandes (replicación, consultas con resultados grandes).
- El ancho de banda de red de una instancia depende de su tamaño (y puede tener ráfagas): las instancias pequeñas pueden limitar la replicación o los backups.

---

## 5. Conceptos técnicos importantes

### 5.1 Principios de diseño de red para bases de datos

| Principio | Implementación |
|---|---|
| **Sin exposición a Internet** | Subredes de datos sin ruta a Internet; bases de datos gestionadas con acceso público deshabilitado |
| **Mínimo acceso** | Reglas por grupo de seguridad de origen y puerto concreto; nada de `0.0.0.0/0` |
| **Defensa en profundidad** | Cortafuegos de red + autenticación fuerte + TLS + `pg_hba.conf`/ACL de la base de datos + auditoría |
| **Acceso administrativo controlado** | Bastiones gestionados con sesiones auditadas; sin SSH/RDP abiertos |
| **Tráfico privado a servicios** | Endpoints privados para almacenamiento, secretos, claves y logs |
| **Planificación de direccionamiento** | Rangos CIDR sin solapamientos entre VPC/VNet/VCN, on-premise y otras nubes (requisito para peering y enlaces) |
| **Redundancia de la conectividad** | Enlaces dedicados redundantes + VPN de respaldo para cargas híbridas críticas |
| **Observabilidad** | Flow Logs, métricas de VPN/enlaces, latencia entre componentes |
| **Red como código** | Terraform (semana 63) con revisión por PR |

### 5.2 Cifrado en tránsito

- **TLS** entre aplicaciones y bases de datos (verificación de certificado: `sslmode=verify-full`), en la replicación y en las herramientas.
- Los enlaces dedicados **no** cifran por defecto: cifrar a nivel de aplicación (TLS), con IPsec sobre el enlace o con MACsec donde esté disponible.
- El tráfico entre zonas/regiones dentro de la red del proveedor puede estar cifrado a nivel físico por el proveedor (según su documentación), pero el cifrado extremo a extremo sigue siendo responsabilidad del cliente.

### 5.3 Diagnóstico de conectividad

| Síntoma | Comprobaciones |
|---|---|
| Tiempo de espera al conectar | Grupo de seguridad / NSG / Security List, NACL, tabla de rutas, el recurso está en la subred esperada |
| Resuelve a IP pública o no resuelve | Zonas DNS privadas, resolvers, reenvío condicional |
| Conexión rechazada (*connection refused*) | El servicio escucha; puerto correcto; `pg_hba.conf`/ACL de la base de datos |
| Conecta pero se corta con resultados grandes | MTU / fragmentación en VPN |
| Latencia alta | Ubicación de aplicación y base de datos (zona/región), ruta por hub/cortafuegos, NAT |
| Coste de red inesperado | Flow Logs + facturación por tipo de tráfico (entre zonas, NAT, regiones) |

Herramientas: analizadores de accesibilidad del proveedor (AWS Reachability Analyzer, Azure Network Watcher, OCI Network Path Analyzer), Flow Logs, pruebas desde un host en la misma subred (`nc -zv`, `pg_isready`, `tnsping`/conexión de prueba).

### 5.4 Bases de datos en Kubernetes y redes cloud

- Los Pods obtienen IP de la red de Pods (según el CNI: IP de la VPC directamente, como en AWS VPC CNI / Azure CNI, o redes superpuestas).
- Las NetworkPolicies (S58D3) complementan a los grupos de seguridad.
- Para que aplicaciones fuera del clúster accedan a una base de datos en Kubernetes: balanceador **interno** o Private Link, nunca exposición pública.

---

## 6. Ejemplos ilustrativos

### 6.1 Grupos de seguridad para una base de datos (AWS CLI)

```bash
SG_BD=$(aws ec2 create-security-group --group-name sg-bd-erp --description "PostgreSQL ERP" \
  --vpc-id vpc-0a1b2c3d4e5f60718 --query GroupId --output text)

# Solo desde las aplicaciones y desde las herramientas DBA, por referencia a sus grupos
aws ec2 authorize-security-group-ingress --group-id "$SG_BD" \
  --ip-permissions "IpProtocol=tcp,FromPort=5432,ToPort=5432,UserIdGroupPairs=[{GroupId=sg-0app000000000erp,Description=app-erp}]"
aws ec2 authorize-security-group-ingress --group-id "$SG_BD" \
  --ip-permissions "IpProtocol=tcp,FromPort=5432,ToPort=5432,UserIdGroupPairs=[{GroupId=sg-0dbatools0000000,Description=herramientas-dba}]"

# Sin reglas de salida innecesarias (una base de datos gestionada no inicia conexiones salvo integraciones)
aws ec2 revoke-security-group-egress --group-id "$SG_BD" \
  --ip-permissions "IpProtocol=-1,IpRanges=[{CidrIp=0.0.0.0/0}]"
```

**Qué representa:** acceso a PostgreSQL solo desde los grupos de seguridad de las aplicaciones del ERP y de las herramientas DBA (no desde rangos de IP amplios), y eliminación de la regla de salida por defecto. Si la base de datos usa integraciones salientes (por ejemplo, exportaciones a S3 o replicación lógica hacia otro destino), habrá que permitir solo esas salidas.

### 6.2 Endpoints privados para backups, secretos y claves

```bash
aws ec2 create-vpc-endpoint --vpc-id vpc-0a1b2c3d4e5f60718 --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.eu-west-1.s3 --route-table-ids rtb-0datos000000000a rtb-0datos000000000b

for svc in secretsmanager kms logs sts; do
  aws ec2 create-vpc-endpoint --vpc-id vpc-0a1b2c3d4e5f60718 --vpc-endpoint-type Interface \
    --service-name "com.amazonaws.eu-west-1.$svc" --private-dns-enabled \
    --subnet-ids subnet-0datosa subnet-0datosb subnet-0datosc --security-group-ids sg-0endpoints000000
done
```

**Qué representa:** las herramientas DBA en las subredes privadas (backups lógicos a S3, lectura de secretos, cifrado, envío de logs) usan endpoints privados: el tráfico no sale a Internet ni pasa por el NAT Gateway (menos riesgo y menos coste).

### 6.3 Acceso administrativo sin puertos públicos (túnel con Session Manager)

```bash
aws ssm start-session --target i-0bastionprivado0001 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'

psql "host=127.0.0.1 port=15432 dbname=erp user=dba_lopez sslmode=require"
```

**Qué representa:** el DBA accede a una base de datos privada a través de un túnel autenticado con IAM y auditado, desde una instancia en una subred privada, sin bastión con SSH abierto a Internet. Equivalentes: Azure Bastion, OCI Bastion (sesiones de reenvío de puertos). Con `sslmode=require` a través del túnel no se verifica el nombre del certificado (el nombre usado es `127.0.0.1`); para verificación completa, configurar la resolución del nombre del endpoint hacia el túnel.

### 6.4 Red en Azure: subred delegada y zona DNS privada para Flexible Server

```bash
az network vnet subnet create -g rg-erp-prod --vnet-name vnet-erp -n snet-pg \
  --address-prefixes 10.40.64.0/24 --delegations Microsoft.DBforPostgreSQL/flexibleServers

az network private-dns zone create -g rg-erp-prod -n pg-erp-prod.private.postgres.database.azure.com
az network private-dns link vnet create -g rg-erp-prod -n link-vnet-erp \
  --zone-name pg-erp-prod.private.postgres.database.azure.com --virtual-network vnet-erp --registration-enabled false
az network private-dns link vnet create -g rg-red-hub -n link-vnet-hub \
  --zone-name pg-erp-prod.private.postgres.database.azure.com --virtual-network vnet-hub --registration-enabled false
```

**Qué representa:** la subred delegada al servicio y una zona DNS privada vinculada tanto a la VNet de la aplicación como a la del hub (donde reside el resolver usado por on-premise), para que el nombre del servidor resuelva a su IP privada desde todas las redes que lo necesitan.

### 6.5 OCI: VCN con subred privada, NSG y service gateway

```bash
oci network vcn create --compartment-id ocid1.compartment.oc1..aaaa... --cidr-blocks '["10.50.0.0/16"]' --display-name vcn-erp
oci network service-gateway create --compartment-id ocid1.compartment.oc1..aaaa... --vcn-id ocid1.vcn.oc1..aaaa... \
  --services '[{"serviceId":"ocid1.service.oc1.eu-frankfurt-1.aaaa..."}]'      # "All Services in Oracle Services Network"
oci network nsg create --compartment-id ocid1.compartment.oc1..aaaa... --vcn-id ocid1.vcn.oc1..aaaa... --display-name nsg-bd
oci network nsg rules add --nsg-id ocid1.networksecuritygroup.oc1..aaaa... --security-rules '[{
  "direction":"INGRESS","protocol":"6","source":"ocid1.networksecuritygroup.oc1..app",
  "sourceType":"NETWORK_SECURITY_GROUP","tcpOptions":{"destinationPortRange":{"min":1521,"max":1522}}}]'
```

**Qué representa:** una VCN con un *service gateway* (acceso privado a Object Storage y otros servicios de Oracle, por ejemplo para backups) y un NSG para la base de datos que solo admite el listener (1521/1522) desde el NSG de las aplicaciones. Los OCID y parámetros son ilustrativos.

---

## 7. Redes para PostgreSQL y Oracle en la nube

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Puertos | 5432 (6432 PgBouncer integrado en Azure) | 1521 (listener), 1522 (TCPS en Autonomous), 2484 (TCPS habitual), 5500 (EM Express) |
| Control de acceso en la BD | `pg_hba.conf` (autogestionado), grupos/roles (gestionados) | `sqlnet.ora` (`TCP.INVITED_NODES`), ACL de Autonomous |
| Particularidades | Endpoints DNS que cambian en failover | Redirecciones del listener y SCAN (RAC): las IP/nombres devueltos deben ser alcanzables desde los clientes |
| Conectividad típica en migraciones | Replicación lógica / DMS sobre VPN o enlace dedicado | Data Guard / GoldenGate / Data Pump sobre enlace dedicado |

---

## 8. Enfoque profesional DBA

- **Colocar las bases de datos en subredes privadas/aisladas** y sin acceso público.
- **Reglas mínimas** por grupo de origen y puerto; revisar periódicamente.
- **Endpoints privados** para servicios del proveedor (backups, secretos, claves, logs).
- **Acceso administrativo** mediante bastiones gestionados y túneles auditados.
- **DNS privado** coherente en todas las redes (hub, spokes, on-premise).
- **Diseñar con la latencia** (aplicación y base de datos cercanas; síncrona solo entre zonas; asíncrona entre regiones).
- **Planificar el ancho de banda y los costes** de replicación, backups y migraciones.
- **Cifrar en tránsito** también sobre enlaces dedicados.
- **Definir la red como código** y coordinar con el equipo de redes.

---

## 9. Consideraciones técnicas

- **Los rangos CIDR solapados** impiden peering y enlaces: planificar el direccionamiento.
- **Las NACL/Security Lists sin estado** requieren reglas para el tráfico de vuelta.
- **El DNS privado** es la causa más frecuente de problemas con endpoints privados.
- **El tráfico entre zonas, regiones y por NAT** tiene coste.
- **Los enlaces dedicados** no cifran por defecto.
- **El MTU** puede causar problemas en VPN y entre regiones.
- **El ancho de banda** depende del tamaño de la instancia.
- **Las funciones de red** y sus precios cambian entre proveedores y en el tiempo.

---

## 10. Resumen conceptual

- **Redes cloud**: **VPC/VNet/VCN**, **subredes** públicas/privadas/aisladas, **tablas de rutas**, **gateways** (Internet, NAT, servicio), **cortafuegos** con estado (SG/NSG) y sin estado (NACL/Security Lists).
- **Conectividad**: **peering**, **hub-and-spoke** (Transit Gateway, Virtual WAN, DRG), **Private Link/Endpoints**, **VPN**, **enlaces dedicados** (Direct Connect, ExpressRoute, FastConnect), interconexión entre nubes.
- **DNS privado** y resolvers para endpoints privados y entornos híbridos; endpoints que cambian en failovers.
- **Latencia** (zona < región < continente) condiciona síncrono/asíncrono y la ubicación de aplicaciones; **costes** de transferencia entre zonas, regiones, NAT e Internet.
- Principios: **sin exposición pública**, **mínimo acceso**, **endpoints privados**, **bastiones auditados**, **cifrado en tránsito**, **direccionamiento planificado**, **red como código**.

---

## 11. Referencias y documentación

- [Amazon VPC — User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Amazon RDS — Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
- [Azure Virtual Network — Documentación](https://learn.microsoft.com/azure/virtual-network/)
- [Azure Private Link](https://learn.microsoft.com/azure/private-link/private-link-overview)
- [Azure — Hub-spoke network topology](https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke)
- [OCI — Networking Overview](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm)
- [OCI — Service Gateway](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/servicegateway.htm)
- [AWS Systems Manager — Session Manager port forwarding](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)

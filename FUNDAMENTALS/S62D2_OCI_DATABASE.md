# Semana 62 · Día 2 — Cloud, migraciones y seguridad empresarial: OCI Database

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Servicios de bases de datos de Oracle Cloud Infrastructure: Base Database Service, Exadata Database Service, Autonomous Database y OCI Database with PostgreSQL
> **Tecnologías:** OCI Base Database Service (Oracle Database 19c/23ai), Exadata Database Service (Dedicated Infrastructure, Cloud@Customer, Exascale), Autonomous Database (Serverless y Dedicated), OCI Database with PostgreSQL, Autonomous Recovery Service, Data Safe, OCI CLI. Nombres de servicios, formas (*shapes*), versiones y precios cambian con frecuencia.

---

## 1. Introducción

### 1.1 Definición

**Oracle Cloud Infrastructure (OCI)** ofrece varios servicios de bases de datos Oracle con distintos niveles de gestión y control:

- **Base Database Service**: bases de datos Oracle en máquinas virtuales (*DB systems*) con acceso al sistema operativo y herramientas de automatización (backups, parches, Data Guard).
- **Exadata Database Service**: bases de datos en infraestructura **Exadata** (RAC, Smart Scan, almacenamiento Exadata), en la nube, en el centro de datos del cliente (Cloud@Customer) o con la arquitectura **Exascale**.
- **Autonomous Database**: base de datos **autogestionada** (parches, ajuste, escalado, backups, seguridad automatizados) sobre Exadata, sin acceso al sistema operativo.
- **OCI Database with PostgreSQL**: PostgreSQL gestionado con almacenamiento optimizado.

Además, los servicios de Oracle se ofrecen dentro de otras nubes (**Oracle Database@Azure**, **@AWS**, **@Google Cloud**).

### 1.2 Propósito

- Ejecutar Oracle Database en la nube con **todas sus funciones** (RAC, Data Guard, opciones), con licencias incluidas o propias (BYOL), y con diferentes grados de automatización.
- Ofrecer Oracle **como servicio autónomo** para reducir al mínimo la administración rutinaria.
- Proporcionar PostgreSQL gestionado en OCI para plataformas mixtas.

### 1.3 Importancia y contexto

Para un DBA de Oracle, OCI es la nube "nativa" del fabricante: los servicios se integran con las herramientas conocidas (RMAN, Data Guard, RAC, `dbaascli`) y con funciones exclusivas (Exadata, Autonomous). Esta lección complementa a Azure (día 1) y AWS (semana 61) y prepara la comparación de servicios administrados (día 3).

---

## 2. Fundamentos y conceptos

### 2.1 Conceptos de OCI relevantes

| Concepto | Descripción |
|---|---|
| **Tenancy** | Cuenta de la organización |
| **Región** | Ubicación geográfica |
| **Availability Domain (AD)** | Centro de datos independiente dentro de una región (una o tres ADs según región) |
| **Fault Domain** | Agrupación de hardware dentro de un AD (tres por AD): anti-afinidad para nodos de RAC o standby en regiones de un solo AD |
| **Compartimento** | Contenedor lógico de recursos para organizar y aplicar políticas de IAM (día 4) |
| **VCN** | Red virtual (día 5) |
| **Shape** | Forma (CPU/memoria) de la máquina o del servicio |
| **OCPU / ECPU** | Unidades de facturación de cómputo (ECPU en Autonomous y en servicios recientes) |

### 2.2 Comparación de los servicios Oracle en OCI

| Aspecto | Base Database Service | Exadata Database Service | Autonomous Database |
|---|---|---|---|
| Infraestructura | VM (almacenamiento en bloques) | Exadata (servidores de base de datos + almacenamiento Exadata) | Exadata (compartida o dedicada) |
| Acceso al SO / SYSDBA | **Sí** | **Sí** (VM clusters) | **No** (usuario `ADMIN`) |
| RAC | Sí en VM de 2 nodos (según edición) | Sí | Integrado y transparente |
| Data Guard | Asociaciones de Data Guard gestionadas | Sí | **Autonomous Data Guard** (local y entre regiones) |
| Backups | Automáticos a Object Storage o Autonomous Recovery Service | Ídem | Automáticos (hasta 60 días), gestionados |
| Parches | Asistidos (consola/`dbaascli`), el cliente decide | Asistidos | **Automáticos** |
| Ajuste y escalado | Manual (cambio de shape, almacenamiento) | Escalado de OCPU/ECPU | **Autoescalado** de CPU; índices y estadísticas automáticos |
| Uso típico | Migración *lift-and-shift*, control total, cargas pequeñas/medias | Cargas críticas y grandes, consolidación | Nuevas aplicaciones, analítica, reducir operación |

### 2.3 Autonomous Database

| Elemento | Descripción |
|---|---|
| **Despliegue** | **Serverless** (infraestructura compartida gestionada por Oracle) o **Dedicated** (infraestructura Exadata dedicada al cliente, en OCI o Cloud@Customer) |
| **Tipos de carga** | Transaction Processing (ATP), Data Warehouse (ADW), JSON Database, APEX Service |
| **Cómputo** | ECPU con **autoescalado** (hasta un múltiplo de la base) |
| **Almacenamiento** | Escalable; en Serverless, autoescalado opcional |
| **Seguridad** | Cifrado siempre activado (TDE), **mTLS** con wallet o TLS, listas de acceso (ACL) o **private endpoint**, Database Vault opcional, auditoría, IAM database authentication |
| **Disponibilidad** | Infraestructura con RAC/redundancia; **Autonomous Data Guard** con standby local (otro AD) y/o entre regiones |
| **Backups** | Automáticos con retención configurable (hasta 60 días), restauración a un instante, backups a largo plazo |
| **Clones** | Completos, solo metadatos, **refrescables** (*refreshable clones*) |
| **Restricciones** | Sin acceso al SO ni SYSDBA; ciertas operaciones (tablespaces, parámetros) gestionadas por el servicio |

### 2.4 OCI Database with PostgreSQL

| Aspecto | Descripción |
|---|---|
| Motor | PostgreSQL gestionado (versiones según disponibilidad) |
| Almacenamiento | Capa de almacenamiento optimizada y replicada entre ADs (*Database Optimized Storage*) |
| HA | Instancias en varios ADs con failover gestionado |
| Réplicas | Réplicas de lectura |
| Backups | Automáticos y manuales a Object Storage |
| Red | Endpoint privado en una subred de la VCN |

---

## 3. Arquitectura

### 3.1 Base Database Service con Data Guard

```text
 Región Frankfurt (3 ADs)
 ├── VCN "vcn-erp" — subred privada "sn-db"
 │    ├── DB system "dbs-fact-prim" (AD-1)   Oracle 19c EE, ASM, Grid Infrastructure
 │    │     CDB FACT  → PDB FACTPDB1
 │    └── DB system "dbs-fact-stby" (AD-2)   standby física (asociación Data Guard)
 │          Data Guard (SYNC/MaxAvailability o ASYNC/MaxPerformance), Broker
 ├── Backups automáticos → Autonomous Recovery Service (protección de redo en tiempo real)
 └── Región Ámsterdam: standby adicional entre regiones (DR)
```

- Las **asociaciones de Data Guard** se crean desde la consola/CLI/API y se gestionan con operaciones de **switchover**, **failover** y **reinstate**, además de con `dgmgrl` (S47–S48).
- El DBA tiene acceso SSH al servidor (usuario `opc`, después `sudo` a `oracle`/`grid`) y puede usar RMAN, SQL*Plus, `srvctl` y las herramientas de automatización (`dbaascli`).

### 3.2 Autonomous Database Serverless

```text
 Tenancy
 ├── Compartimento "bd-produccion"
 │    └── Autonomous Database "atp-erp" (ATP, 4 ECPU base, autoescalado)
 │         ├── Private endpoint en la subred "sn-db" de la VCN (sin acceso público)
 │         ├── Autonomous Data Guard: standby local (otro AD) + standby entre regiones
 │         ├── Backups automáticos (retención 60 días) + backups a largo plazo
 │         └── Usuario ADMIN (no SYSDBA); usuarios de aplicación; IAM DB auth
 └── Data Safe (evaluación de seguridad, auditoría, enmascaramiento)
```

### 3.3 Exadata Database Service

| Variante | Descripción |
|---|---|
| **Dedicated Infrastructure** | Infraestructura Exadata dedicada en OCI; el cliente crea *VM clusters* (RAC) y bases de datos |
| **Exadata Cloud@Customer** | La misma infraestructura instalada en el centro de datos del cliente, gestionada por Oracle (soberanía de datos, latencia) |
| **Exascale** | Arquitectura de almacenamiento y cómputo más elástica y multiinquilino sobre Exadata, con facturación más granular |

Proporciona las funciones completas de Exadata (Smart Scan, Storage Indexes, compresión híbrida en columnas, RAC) para cargas exigentes y consolidación.

### 3.4 Protección de datos: Autonomous Recovery Service

Servicio de backups para bases de datos Oracle en OCI (Base Database, Exadata) que ofrece backups incrementales, retención configurable, **protección de redo en tiempo real** (pérdida de datos mínima o nula en la recuperación) y validación automática de backups, aislado de la base de datos protegida. Es la evolución gestionada de los conceptos de S42–S43 (RMAN + catálogo + Zero Data Loss Recovery Appliance).

---

## 4. Funcionamiento interno

### 4.1 Automatización en Base Database y Exadata

| Herramienta | Función |
|---|---|
| **Consola / CLI / API de OCI** | Crear DB systems y bases de datos, escalar, configurar backups, Data Guard, parches |
| **`dbaascli`** | Herramienta en el servidor para tareas del ciclo de vida: parches, actualización de bases de datos, gestión de PDB, backups, cambio de contraseñas, Data Guard |
| **`dbcli`** | Herramienta anterior en DB systems de VM (en algunos despliegues) |
| **Herramientas estándar de Oracle** | RMAN, SQL*Plus, `srvctl`, `dgmgrl`, `asmcmd`, `opatch`/`datapatch` |

**Precaución**: las operaciones hechas fuera de las herramientas del servicio (por ejemplo, cambiar la configuración de backups con RMAN directamente o aplicar parches manualmente) pueden **desincronizar** la automatización de OCI; se recomienda usar las herramientas del servicio para las tareas que este gestiona.

### 4.2 Parches

| Servicio | Proceso |
|---|---|
| Base Database / Exadata | OCI publica los parches (RU) disponibles; el cliente ejecuta **comprobaciones previas** y aplica (consola/CLI/`dbaascli`), en RAC de forma *rolling*; también imágenes de software personalizadas |
| Autonomous | Parches **automáticos** en una ventana de mantenimiento (Serverless) o en un calendario gestionado (Dedicated) |

### 4.3 Escalado

| Servicio | Escalado |
|---|---|
| Base Database (VM) | Cambio de shape (reinicio), ampliación del almacenamiento (en línea) |
| Exadata | Ajuste de OCPU/ECPU de los VM clusters en línea; ampliación de la infraestructura |
| Autonomous | ECPU y almacenamiento en línea; **autoescalado** automático de CPU según carga |

### 4.4 Monitorización y gestión

| Servicio de OCI | Uso |
|---|---|
| **Monitoring** | Métricas (CPU, almacenamiento, sesiones, ejecuciones) y alarmas |
| **Database Management** | Monitorización y diagnóstico de flotas de bases de datos (rendimiento, AWR —con licencia en no Autonomous—, SQL) |
| **Ops Insights** | Planificación de capacidad y análisis de SQL de flotas |
| **Logging / Logging Analytics** | Logs (alert log, auditoría) |
| **Data Safe** | Evaluación de seguridad y usuarios, auditoría, descubrimiento y enmascaramiento de datos sensibles |
| **Performance Hub** (Autonomous) | ASH, SQL Monitor y análisis de rendimiento integrados |

---

## 5. Conceptos técnicos importantes

### 5.1 Licencias

| Modelo | Descripción |
|---|---|
| **License Included** | La licencia de Oracle va incluida en el precio por hora del servicio |
| **BYOL** (*Bring Your Own License*) | El cliente aplica licencias existentes (con soporte) y paga un precio menor por el servicio |
| Ediciones | SE2, EE, EE High Performance, EE Extreme Performance (con opciones incluidas como RAC, Active Data Guard, In-Memory según edición) |
| Autonomous | Incluye las funciones del servicio; disponible como License Included o BYOL |

Las reglas de conversión de licencias (por ejemplo, de procesadores a OCPU/ECPU) y las ediciones incluidas deben consultarse en la documentación de precios y licencias de Oracle.

### 5.2 Autonomous Database: qué cambia para el DBA

| Tarea | Autonomous |
|---|---|
| Instalación, parches, actualizaciones | Automáticos |
| Backups y recuperación | Automáticos; restauración desde la consola o por API |
| Ajuste | Índices automáticos, estadísticas automáticas, planes gestionados, Resource Manager con servicios predefinidos (`tpurgent`, `tp`, `high`, `medium`, `low`) |
| Seguridad | Cifrado siempre activo; el DBA gestiona usuarios, roles, ACL de red, auditoría |
| Funciones restringidas | Sin SYSDBA, sin acceso al SO, sin algunos parámetros ni tablespaces propios; DDL restringida en ciertos objetos |
| Rol del DBA | Diseño de datos, seguridad, rendimiento de aplicaciones, gestión de costes, integración |

### 5.3 Conexión a Autonomous Database

- **mTLS** con un **wallet** descargado (contiene `tnsnames.ora` con los servicios, certificados) o **TLS** sin wallet cuando se configuran ACL o private endpoint.
- Servicios de conexión predefinidos con distintas prioridades y paralelismo (por ejemplo, `atp_tp`, `atp_tpurgent`, `atp_low`).
- **python-oracledb** en modo Thin admite wallets y TLS (S54D3).

### 5.4 Multicloud

**Oracle Database@Azure**, **Oracle Database@AWS** y **Oracle Database@Google Cloud** colocan Exadata Database Service y Autonomous Database en los centros de datos de esas nubes, gestionados por OCI. Permiten que aplicaciones en otras nubes usen Oracle con todas sus funciones y baja latencia, con integración de facturación y red en la nube anfitriona.

---

## 6. Ejemplos ilustrativos

### 6.1 Creación de un DB system con OCI CLI (Base Database Service)

```bash
oci db system launch \
  --compartment-id ocid1.compartment.oc1..aaaa... \
  --availability-domain "kIdk:EU-FRANKFURT-1-AD-1" \
  --subnet-id ocid1.subnet.oc1.eu-frankfurt-1.aaaa... \
  --shape VM.Standard.E5.Flex --cpu-core-count 4 \
  --database-edition ENTERPRISE_EDITION_HIGH_PERFORMANCE \
  --license-model BRING_YOUR_OWN_LICENSE \
  --db-version 19.0.0.0 \
  --hostname dbfactprim --display-name dbs-fact-prim \
  --initial-data-storage-size-in-gb 512 --storage-management ASM \
  --ssh-authorized-keys-file ~/.ssh/oci_dba.pub \
  --admin-password "$(oci secrets secret-bundle get --secret-id ocid1.vaultsecret.oc1..aaaa... \
        --query 'data."secret-bundle-content".content' --raw-output | base64 -d)" \
  --db-name FACT --pdb-name FACTPDB1 \
  --character-set AL32UTF8 \
  --freeform-tags '{"sistema":"facturacion","entorno":"produccion"}'
```

**Qué representa:** un sistema de base de datos Oracle 19c en VM, en una subred privada, con ASM, licencia propia y la contraseña administrativa obtenida del servicio de secretos de OCI (Vault). Los nombres de parámetros, shapes y versiones disponibles deben verificarse con la versión de la CLI; en la práctica se usa Terraform (proveedor `oci`, semana 63).

### 6.2 Asociación de Data Guard y switchover

```bash
oci db data-guard-association create from-new-db-system \
  --database-id ocid1.database.oc1.eu-frankfurt-1.aaaa... \
  --availability-domain "kIdk:EU-FRANKFURT-1-AD-2" \
  --subnet-id ocid1.subnet.oc1.eu-frankfurt-1.aaaa... \
  --display-name dbs-fact-stby --hostname dbfactstby \
  --protection-mode MAXIMUM_AVAILABILITY --transport-type SYNC \
  --creation-type NewDbSystem --database-admin-password "..."

oci db data-guard-association switchover \
  --database-id ocid1.database.oc1.eu-frankfurt-1.aaaa... \
  --data-guard-association-id ocid1.dgassociation.oc1.eu-frankfurt-1.aaaa... \
  --database-admin-password "..."
```

```sql
-- En el servidor (como oracle), verificación con el Broker
-- DGMGRL> SHOW CONFIGURATION;
-- DGMGRL> SHOW DATABASE 'FACT_stby' 'ApplyLag';
```

**Qué representa:** la standby en otro AD con Data Guard síncrono (MaxAvailability, S48D4) creada y operada desde la API de OCI, verificable con las herramientas estándar (`dgmgrl`). Las contraseñas deberían proceder del servicio de secretos (no escritas en la línea de comandos) y los parámetros exactos dependen de la versión de la CLI.

### 6.3 Tareas en el servidor con `dbaascli`

```bash
sudo dbaascli database getDetails --dbname FACT
sudo dbaascli dbhome patch --oracleHome /u01/app/oracle/product/19.0.0.0/dbhome_1 --targetVersion 19.25.0.0.0 --executePrereqs
sudo dbaascli pdb create --dbname FACT --pdbName FACTPDB2
```

**Qué representa:** las operaciones del ciclo de vida (información, comprobaciones previas y aplicación de parches, creación de PDB) con la herramienta del servicio, que mantiene sincronizada la información de OCI. Las opciones varían entre versiones de `dbaascli`.

### 6.4 Autonomous Database con private endpoint y Data Guard

```bash
oci db autonomous-database create \
  --compartment-id ocid1.compartment.oc1..aaaa... \
  --db-name ATPERP --display-name atp-erp \
  --db-workload OLTP --compute-model ECPU --compute-count 4 --is-auto-scaling-enabled true \
  --data-storage-size-in-tbs 1 \
  --subnet-id ocid1.subnet.oc1.eu-frankfurt-1.aaaa... \
  --nsg-ids '["ocid1.networksecuritygroup.oc1.eu-frankfurt-1.aaaa..."]' \
  --is-mtls-connection-required false \
  --admin-password "..." \
  --backup-retention-period-in-days 60 \
  --license-model LICENSE_INCLUDED

oci db autonomous-database update --autonomous-database-id ocid1.autonomousdatabase.oc1..aaaa... \
  --is-local-data-guard-enabled true
```

```python
import oracledb
conn = oracledb.connect(user="app_erp", password=pwd,
                        dsn="atperp_tp")       # alias del tnsnames.ora del wallet o cadena TLS
```

**Qué representa:** una Autonomous Database de tipo transaccional con autoescalado, accesible solo por un endpoint privado en la VCN (con un grupo de seguridad de red), TLS sin wallet, retención de backups de 60 días y standby local con Autonomous Data Guard; la aplicación se conecta con python-oracledb a uno de los servicios predefinidos. Los parámetros de la CLI y los valores de `db-workload` dependen de la versión.

### 6.5 Clon refrescable para informes o pruebas

```bash
oci db autonomous-database create-refreshable-clone \
  --source-id ocid1.autonomousdatabase.oc1..aaaa... \
  --compartment-id ocid1.compartment.oc1..aaaa... \
  --db-name ATPERPRPT --display-name atp-erp-informes \
  --compute-model ECPU --compute-count 2 --data-storage-size-in-tbs 1 \
  --refreshable-mode MANUAL --admin-password "..."
```

**Qué representa:** un clon de solo lectura que se actualiza desde la base de datos de origen a demanda (o automáticamente), para informes o pruebas sin cargar la base de datos de producción. Las opciones del comando dependen de la versión.

---

## 7. Oracle y PostgreSQL en OCI

| Aspecto | Oracle (Base / Exadata / Autonomous) | PostgreSQL (OCI Database with PostgreSQL) |
|---|---|---|
| Acceso administrativo | SO + SYSDBA (Base/Exadata); `ADMIN` (Autonomous) | Usuario administrador, sin superusuario |
| HA | RAC, Data Guard, Autonomous Data Guard | Instancias en varios ADs |
| Backups | Object Storage / Autonomous Recovery Service; Autonomous automáticos | Automáticos a Object Storage |
| Herramientas | `dbaascli`, RMAN, `dgmgrl`, Database Management, Data Safe | Consola/CLI, cliente estándar |
| Uso típico | Cargas Oracle de cualquier tamaño, consolidación, autonomía | PostgreSQL en plataformas centradas en OCI |

---

## 8. Enfoque profesional DBA

- **Elegir el servicio** según control requerido y esfuerzo operativo: Base Database (control), Exadata (rendimiento y consolidación), Autonomous (automatización máxima).
- **Diseñar la disponibilidad**: RAC, Data Guard (asociaciones gestionadas), Autonomous Data Guard, standbys entre regiones.
- **Proteger los datos** con backups automáticos y Autonomous Recovery Service, y probar restauraciones.
- **Usar las herramientas del servicio** (`dbaascli`, consola/API) para las tareas que este gestiona.
- **Gestionar licencias** (License Included / BYOL) y costes (OCPU/ECPU, autoescalado).
- **Seguridad**: subredes privadas, NSG, private endpoints, Vault, Data Safe, IAM.
- **Considerar el multicloud** (Oracle Database@Azure/AWS/Google) cuando las aplicaciones estén en otras nubes.

---

## 9. Consideraciones técnicas

- **Cambios fuera de las herramientas del servicio** pueden desincronizar la automatización de OCI.
- **Autonomous Database** no permite SYSDBA ni acceso al SO y restringe parámetros y tablespaces.
- **Las licencias** y las ediciones determinan las funciones disponibles (RAC, Active Data Guard, opciones).
- **Las regiones** tienen uno o tres ADs: el diseño de HA varía (fault domains en regiones de un solo AD).
- **Los nombres de shapes, comandos de la CLI y servicios** evolucionan con frecuencia.
- **El autoescalado** de Autonomous tiene impacto en el coste.

---

## 10. Resumen conceptual

- OCI ofrece Oracle Database en tres niveles: **Base Database Service** (VM, acceso al SO, automatización asistida), **Exadata Database Service** (Dedicated, Cloud@Customer, Exascale) y **Autonomous Database** (Serverless/Dedicated, autogestionada); además **OCI Database with PostgreSQL**.
- Conceptos de OCI: **tenancy**, **región**, **AD**, **fault domain**, **compartimento**, **VCN**, **shape**, **OCPU/ECPU**.
- **Disponibilidad**: RAC, **asociaciones de Data Guard**, **Autonomous Data Guard** (local y entre regiones).
- **Protección**: backups automáticos, **Autonomous Recovery Service** (protección de redo en tiempo real), clones (incluidos **refrescables**).
- **Herramientas**: consola/CLI/API, **`dbaascli`**, RMAN, `dgmgrl`, Database Management, Ops Insights, **Data Safe**.
- **Licencias**: License Included / BYOL; **multicloud** con Oracle Database@Azure/AWS/Google.

---

## 11. Referencias y documentación

- [OCI — Base Database Service](https://docs.oracle.com/en-us/iaas/base-database/index.html)
- [OCI — Exadata Database Service](https://docs.oracle.com/en-us/iaas/exadatacloud/index.html)
- [OCI — Autonomous Database Serverless](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/index.html)
- [OCI — Autonomous Recovery Service](https://docs.oracle.com/en-us/iaas/recovery-service/index.html)
- [OCI — Database with PostgreSQL](https://docs.oracle.com/en-us/iaas/Content/postgresql/home.htm)
- [OCI — Data Safe](https://docs.oracle.com/en-us/iaas/data-safe/index.html)
- [OCI CLI — Referencia de comandos `oci db`](https://docs.oracle.com/en-us/iaas/tools/oci-cli/latest/oci_cli_docs/cmdref/db.html)
- [Oracle Database@Azure / @AWS / @Google Cloud](https://www.oracle.com/cloud/multicloud/)
- Oracle — *Licensing Oracle Software in the Cloud Computing Environment* (documento de políticas de licencias en nubes autorizadas, publicado en oracle.com)

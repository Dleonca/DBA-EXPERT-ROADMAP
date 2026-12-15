# Semana 61 · Día 1 — Cloud, migraciones y seguridad empresarial: AWS RDS

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Amazon RDS: arquitectura, configuración y operación de PostgreSQL y Oracle como servicio gestionado
> **Tecnologías:** Amazon RDS for PostgreSQL (versiones 13–17 según disponibilidad), RDS for Oracle (19c, 21c según región y edición), RDS Proxy, AWS CLI. Los servicios cloud cambian con frecuencia: funciones, límites, clases de instancia y precios deben verificarse en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

**Amazon Relational Database Service (RDS)** es el servicio de **bases de datos relacionales gestionadas** de AWS. AWS aprovisiona y opera la infraestructura (servidores, almacenamiento, sistema operativo, instalación y parcheo del motor, backups automáticos, alta disponibilidad, monitorización básica) y el cliente administra **la base de datos** (esquemas, usuarios, parámetros permitidos, rendimiento de las consultas, datos). Soporta, entre otros, **PostgreSQL**, **Oracle**, MySQL, MariaDB, SQL Server y Db2; **Aurora** (día 2) es un motor propio de AWS compatible con PostgreSQL y MySQL.

### 1.2 Propósito

- **Reducir el trabajo operativo** de bajo valor (instalación, parches, backups, sustitución de hardware).
- **Obtener alta disponibilidad, backups y PITR** con configuración en lugar de construcción (frente a lo visto en las Etapas IV y V).
- **Escalar** recursos con rapidez.
- **Integrarse** con el ecosistema AWS (IAM, KMS, CloudWatch, Secrets Manager, VPC).

### 1.3 Importancia y contexto

El Mes 15 trata la nube, las migraciones y la seguridad empresarial. Esta semana se centra en AWS: RDS (hoy), Aurora PostgreSQL (día 2), backups (día 3), réplicas (día 4) y monitorización (día 5). Para el DBA, un servicio gestionado **no elimina** su papel: cambia el foco desde la infraestructura hacia el **diseño, la configuración, el rendimiento, la seguridad, los costes y la recuperación**, con un conjunto de **limitaciones** (sin acceso al sistema operativo, sin superusuario real) que hay que conocer.

---

## 2. Fundamentos y conceptos

### 2.1 Modelo de responsabilidad compartida

| AWS gestiona | El cliente gestiona |
|---|---|
| Hardware, red física, centros de datos | Diseño de la base de datos, esquemas, índices, consultas |
| Sistema operativo e instalación del motor | Elección de versión, clase de instancia, almacenamiento |
| Aplicación de parches (en la ventana de mantenimiento) | Decidir cuándo aplicar versiones menores/mayores |
| Backups automáticos y PITR (según configuración) | Retención, copias adicionales, pruebas de restauración |
| Failover de Multi-AZ | Activar Multi-AZ; aplicaciones que reconecten |
| Cifrado (si se habilita) | Habilitarlo, gestionar claves KMS, TLS en clientes |
| Monitorización de la infraestructura | Alertas, análisis de rendimiento, capacidad |
| — | Usuarios, privilegios, seguridad de red (VPC, grupos de seguridad), auditoría |

### 2.2 Componentes de una instancia RDS

| Componente | Descripción |
|---|---|
| **DB instance** | La instancia de base de datos (motor + versión + clase + almacenamiento) |
| **Clase de instancia** | CPU y memoria: familias de uso general (`db.m*`), memoria optimizada (`db.r*`, `db.x*`), ampliables por créditos (`db.t*`, solo para cargas ligeras); variantes Graviton (`g`) |
| **Almacenamiento** | EBS: **gp3** (IOPS y rendimiento configurables), **io1/io2** (IOPS provisionadas), gp2 (heredado); autoescalado de almacenamiento opcional |
| **DB parameter group** | Parámetros del motor (equivalente a `postgresql.conf` / SPFILE) |
| **Option group** | Funciones adicionales (sobre todo en Oracle: TDE, S3 integration, OEM, timezone...) |
| **DB subnet group** | Subredes (en varias zonas de disponibilidad) donde puede ubicarse la instancia |
| **Security groups** | Cortafuegos de red (puertos y orígenes permitidos) |
| **Endpoint** | Nombre DNS de conexión (no la IP: cambia tras un failover) |
| **Ventanas** | Ventana de backup y ventana de mantenimiento |
| **Usuario maestro** | Usuario administrativo inicial (no es superusuario completo) |

### 2.3 Opciones de despliegue y disponibilidad

| Opción | Arquitectura | Uso |
|---|---|---|
| **Single-AZ** | Una instancia en una zona | Desarrollo/pruebas |
| **Multi-AZ DB instance** | Primario + **standby síncrono** en otra zona (replicación a nivel de almacenamiento/bloque); el standby **no** admite lecturas; failover automático (típicamente 1–2 minutos) | Producción estándar |
| **Multi-AZ DB cluster** (PostgreSQL y MySQL) | Escritor + **dos standbys legibles** en otras zonas, replicación del motor con confirmación de al menos un standby; failover más rápido (habitualmente menos de un minuto); endpoints de escritura y lectura | Producción con lecturas y failover más rápido |
| **Read replicas** | Réplicas asíncronas (día 4) | Escalar lecturas, DR entre regiones |
| **Aurora** | Almacenamiento distribuido compartido (día 2) | Alta disponibilidad y escalado de lecturas avanzados |

### 2.4 RDS frente a autogestión en EC2 y RDS Custom

| Aspecto | RDS | RDS Custom (Oracle, SQL Server) | Autogestionado en EC2 |
|---|---|---|---|
| Acceso al SO | No | Sí (con restricciones) | Total |
| Superusuario / SYSDBA | No (`rds_superuser` / usuario maestro) | Sí | Sí |
| Backups, HA, parches | Gestionados | Parcialmente gestionados | A cargo del cliente |
| Extensiones / funciones | Lista soportada | Amplia | Cualquiera |
| Esfuerzo operativo | Bajo | Medio | Alto |
| Uso | La mayoría de casos | Aplicaciones que requieren personalizaciones del SO o del motor | Requisitos no soportados por RDS |

---

## 3. Arquitectura

### 3.1 Despliegue típico en producción

```text
 VPC (región eu-west-1)
 ├── Subredes privadas de aplicación (AZ a, b, c)  ── aplicaciones (EC2/EKS/ECS)
 │                                                     │ TLS, credenciales de Secrets Manager / IAM
 │                                                     ▼
 │                                          RDS Proxy (opcional: pooling y failover más rápido)
 │                                                     │
 ├── Subredes privadas de datos (DB subnet group: AZ a, b, c)
 │     ├── Primario (AZ a) ◄──síncrono──► Standby (AZ b)        [Multi-AZ DB instance]
 │     └── Read replica (AZ c)  ──asíncrona
 ├── Security group de la BD: solo 5432 desde el security group de las aplicaciones/proxy
 └── Sin acceso público (PubliclyAccessible = false)

 Servicios: KMS (cifrado), Secrets Manager (credenciales), CloudWatch (métricas/logs),
            AWS Backup (copias adicionales), réplica/backups en otra región (DR)
```

### 3.2 Configuración del motor: parameter groups

- Cada instancia usa un **DB parameter group**; el grupo por defecto **no se puede modificar**: se crea uno propio por familia de motor (`postgres17`, `oracle-ee-19`).
- Parámetros **dinámicos** se aplican inmediatamente; **estáticos** quedan `pending-reboot` hasta reiniciar.
- Muchos parámetros admiten fórmulas basadas en la clase de instancia (por ejemplo, `{DBInstanceClassMemory/32768}` para `shared_buffers` en unidades de 8 kB).
- Algunos parámetros no son modificables (los que afectan a la gestión de AWS).
- Para Oracle, las **option groups** añaden funciones (TDE, integración con S3, `Timezone`, OEM Agent, APEX...), algunas permanentes (no se pueden quitar una vez añadidas).

### 3.3 Limitaciones importantes para el DBA

| PostgreSQL en RDS | Oracle en RDS |
|---|---|
| Sin superusuario: el usuario maestro tiene `rds_superuser` | Sin `SYSDBA`/`SYS`: operaciones administrativas mediante el paquete **`rdsadmin`** (por ejemplo, `rdsadmin.rdsadmin_util`) |
| Solo **extensiones soportadas** (lista por versión: `SHOW rds.extensions`) | Funciones a través de **option groups** |
| Sin acceso a archivos del servidor (`COPY ... FROM '/ruta'`, `pg_wal`, logs locales) | Sin acceso al servidor; Data Pump con el directorio `DATA_PUMP_DIR` y transferencia vía S3 |
| Backups físicos propios (pgBackRest) no aplicables: se usan los del servicio | RMAN no accesible directamente; backups del servicio (y tareas RMAN limitadas mediante `rdsadmin`) |
| Replicación lógica: `rds.logical_replication = 1` | Read replicas basadas en Data Guard (lectura requiere licencia de Active Data Guard) |
| `pg_hba.conf` no editable: control por grupos de seguridad, `rds.force_ssl`, roles | Licencias: **License Included** (solo algunas ediciones) o **BYOL** |

### 3.4 Conexión y seguridad

| Mecanismo | Uso |
|---|---|
| **Security groups** | Permitir el puerto solo desde los orígenes necesarios |
| **Sin acceso público** | Instancias en subredes privadas |
| **TLS** | Certificados de la CA de RDS; `rds.force_ssl = 1` (PostgreSQL) para exigirlo |
| **Secrets Manager** | Contraseña del usuario maestro gestionada y rotada por RDS (`ManageMasterUserPassword`); credenciales de aplicación con rotación |
| **IAM database authentication** | Tokens temporales de IAM en lugar de contraseñas (PostgreSQL, MySQL) |
| **Kerberos / AD** | Integración con AWS Managed Microsoft AD (PostgreSQL, Oracle, SQL Server) |
| **Cifrado en reposo** | KMS; **debe habilitarse al crear** la instancia (no se puede activar después sin restaurar desde una instantánea cifrada) |
| **RDS Proxy** | Pool de conexiones gestionado, reduce el tiempo de failover percibido, puede usar IAM y Secrets Manager |

---

## 4. Funcionamiento interno

### 4.1 Mantenimiento y versiones

| Elemento | Funcionamiento |
|---|---|
| **Ventana de mantenimiento** | Franja semanal en la que AWS aplica parches del sistema y, si está activado, **actualizaciones menores automáticas** del motor (reinicio; en Multi-AZ se aplica primero al standby y se hace failover) |
| **Versiones menores** | Automáticas (opcional) o manuales; AWS retira versiones antiguas y fuerza la actualización en una fecha anunciada |
| **Versiones mayores** | Manuales (`pg_upgrade` gestionado por RDS, con parada); probar antes con una instantánea restaurada |
| **Blue/Green Deployments** | Entorno "verde" sincronizado (replicación lógica en PostgreSQL) para actualizaciones mayores o cambios de configuración; *switchover* con parada breve |
| **Fin de soporte** | Las versiones del motor tienen fechas de fin de soporte estándar en RDS; después, soporte extendido con coste adicional o actualización forzada |

### 4.2 Failover en Multi-AZ

1. RDS detecta el fallo (instancia, almacenamiento, zona) o se solicita un reinicio con failover.
2. Promueve el standby y **actualiza el registro DNS** del endpoint para apuntar a él.
3. Las conexiones existentes se cortan; los clientes deben **reconectar** (respetando un TTL de DNS corto y sin cachear la IP).
4. Se crea un nuevo standby en segundo plano.

El tiempo efectivo depende de la recuperación del motor y de la reconexión de los clientes; **RDS Proxy** y los controladores conscientes del failover reducen la interrupción percibida.

### 4.3 Almacenamiento

| Tipo | Características |
|---|---|
| **gp3** | IOPS y rendimiento base configurables independientemente del tamaño (por encima de ciertos tamaños, la base es mayor) |
| **io1 / io2 (Block Express)** | IOPS provisionadas, latencia más baja y consistente, mayor durabilidad (io2) |
| **Autoescalado de almacenamiento** | Crece automáticamente al acercarse al límite (hasta un máximo configurado); **no** se puede reducir el almacenamiento asignado |

Cambios de almacenamiento pueden tardar y aplicar una fase de "optimización"; un nuevo cambio no se permite hasta pasado un tiempo (por ejemplo, 6 horas).

### 4.4 Costes

Componentes del coste: horas de instancia (×2 en Multi-AZ; más en Multi-AZ DB cluster), almacenamiento y IOPS provisionadas, almacenamiento de backups por encima del tamaño de la base de datos, transferencia de datos entre zonas/regiones, instantáneas y copias entre regiones, funciones adicionales (Performance Insights con retención ampliada, RDS Proxy), licencias (Oracle License Included) e **instancias reservadas/planes de ahorro** para reducir el coste de las instancias estables. El DBA participa en el **dimensionamiento** (*right-sizing*) a partir de las métricas (día 5).

---

## 5. Conceptos técnicos importantes

### 5.1 Usuarios y privilegios en RDS for PostgreSQL

| Rol | Descripción |
|---|---|
| Usuario maestro | Miembro de `rds_superuser`: crear roles y bases de datos, instalar extensiones soportadas, ver estadísticas; **no** es superusuario |
| `rds_superuser` | Rol con privilegios administrativos delegados |
| `rds_replication` | Necesario para replicación lógica |
| `rds_iam` | Para autenticación IAM |
| `rdsadmin` | Usuario interno de AWS (no utilizable) |
| Roles predefinidos de PostgreSQL | `pg_monitor`, `pg_read_all_data`, etc., disponibles para delegar |

Buenas prácticas: no usar el usuario maestro en las aplicaciones; roles por aplicación con privilegios mínimos; usuario de monitorización con `pg_monitor` (S60D2).

### 5.2 Operaciones administrativas de Oracle en RDS

| Tarea | Mecanismo |
|---|---|
| Matar sesiones | `rdsadmin.rdsadmin_util.kill` |
| Cambiar tamaño de redo logs, añadir grupos | `rdsadmin.rdsadmin_util.add_logfile`, `drop_logfile` |
| Retención de archived logs | `rdsadmin.rdsadmin_util.set_configuration('archivelog retention hours', ...)` |
| Conceder privilegios sobre objetos de SYS | `rdsadmin.rdsadmin_util.grant_sys_object` |
| Data Pump | `DBMS_DATAPUMP` con `DATA_PUMP_DIR`; transferencias con la integración S3 (option group) o `DBMS_FILE_TRANSFER` |
| Estadísticas, AWR | AWR disponible según edición/licencia (Diagnostics Pack); paquetes `rdsadmin` para informes |

### 5.3 Infraestructura como código

RDS se crea y modifica con **Terraform**, **CloudFormation** o **CDK** (semana 63): instancia, parameter group, subnet group, security groups, opciones de backup, monitorización y alarmas versionados en Git y revisados por PR (S55), igual que el resto de la plataforma.

### 5.4 Cuándo no usar RDS

| Situación | Alternativa |
|---|---|
| Extensiones no soportadas, necesidad de superusuario o acceso al SO | EC2 autogestionado, RDS Custom (Oracle), Kubernetes con operador (S59) |
| Herramientas de backup propias con requisitos específicos | EC2 / Kubernetes |
| Funciones de Oracle no disponibles (RAC, algunas opciones) | EC2, Oracle Database@AWS / OCI (semana 62) |
| Requisitos de soberanía o de plataforma multicloud | Autogestión, otros proveedores |

---

## 6. Ejemplos ilustrativos

### 6.1 Creación de una instancia PostgreSQL de producción con AWS CLI

```bash
aws rds create-db-parameter-group \
  --db-parameter-group-name pg17-erp \
  --db-parameter-group-family postgres17 \
  --description "Parámetros ERP PostgreSQL 17"

aws rds modify-db-parameter-group --db-parameter-group-name pg17-erp --parameters \
  "ParameterName=shared_preload_libraries,ParameterValue='pg_stat_statements,pgaudit',ApplyMethod=pending-reboot" \
  "ParameterName=log_min_duration_statement,ParameterValue=1000,ApplyMethod=immediate" \
  "ParameterName=rds.force_ssl,ParameterValue=1,ApplyMethod=immediate"

aws rds create-db-instance \
  --db-instance-identifier pg-erp-prod \
  --engine postgres --engine-version 17.2 \
  --db-instance-class db.r7g.2xlarge \
  --allocated-storage 500 --max-allocated-storage 2000 \
  --storage-type gp3 --iops 12000 --storage-throughput 500 \
  --multi-az \
  --db-subnet-group-name datos-privadas \
  --vpc-security-group-ids sg-0bd1a3c5e7f9a1b2c \
  --no-publicly-accessible \
  --storage-encrypted --kms-key-id alias/rds-erp \
  --master-username dba_admin --manage-master-user-password \
  --db-parameter-group-name pg17-erp \
  --backup-retention-period 14 --preferred-backup-window 01:00-02:00 \
  --preferred-maintenance-window sun:03:00-sun:04:00 \
  --copy-tags-to-snapshot --deletion-protection \
  --enable-performance-insights \
  --monitoring-interval 15 --monitoring-role-arn arn:aws:iam::123456789012:role/rds-monitoring \
  --enable-cloudwatch-logs-exports postgresql upgrade \
  --tags Key=sistema,Value=erp Key=entorno,Value=produccion Key=tier,Value=0
```

**Qué representa:** una instancia de producción configurada según lo aprendido en el curso:

- **Disponibilidad**: Multi-AZ en subredes privadas, sin acceso público.
- **Seguridad**: cifrado con una clave KMS propia, contraseña del usuario maestro gestionada por Secrets Manager y TLS obligatorio.
- **Rendimiento y capacidad**: almacenamiento gp3 con IOPS definidas y autoescalado.
- **Recuperación**: 14 días de PITR y protección contra borrado.
- **Observabilidad**: Performance Insights, Enhanced Monitoring y exportación de logs.
- **Trazabilidad**: etiquetas de inventario.

Los nombres de clases, versiones y opciones disponibles dependen de la región y del momento. En la práctica se definiría con Terraform (semana 63).

### 6.2 Conexión con TLS y credenciales de Secrets Manager

```bash
SECRETO=$(aws rds describe-db-instances --db-instance-identifier pg-erp-prod \
  --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)

PGPASSWORD=$(aws secretsmanager get-secret-value --secret-id "$SECRETO" \
  --query SecretString --output text | jq -r .password) \
psql "host=pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com port=5432 dbname=postgres \
      user=dba_admin sslmode=verify-full sslrootcert=/etc/ssl/rds/global-bundle.pem"
```

**Qué representa:** la contraseña se obtiene en el momento desde Secrets Manager (sin guardarla en archivos), y la conexión verifica el certificado del servidor con el paquete de CA de RDS. En un script real, la contraseña no debería quedar en el historial del shell.

### 6.3 Autenticación IAM

```sql
-- En la base de datos (como usuario maestro)
CREATE ROLE app_erp_iam LOGIN;
GRANT rds_iam TO app_erp_iam;
GRANT app_erp_rw TO app_erp_iam;
```

```bash
TOKEN=$(aws rds generate-db-auth-token --hostname pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com \
  --port 5432 --username app_erp_iam --region eu-west-1)
psql "host=pg-erp-prod.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com dbname=erp user=app_erp_iam \
      password=$TOKEN sslmode=verify-full sslrootcert=/etc/ssl/rds/global-bundle.pem"
```

**Qué representa:** la aplicación (con un rol IAM que tiene el permiso `rds-db:connect`) obtiene un token temporal (válido 15 minutos) en lugar de una contraseña almacenada; la autorización dentro de la base de datos sigue siendo por roles.

### 6.4 Extensiones y parámetros pendientes

```sql
SHOW rds.extensions;                                  -- extensiones permitidas en esta versión
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT name, setting, pending_restart FROM pg_settings WHERE pending_restart;
```

```bash
aws rds describe-db-instances --db-instance-identifier pg-erp-prod \
  --query 'DBInstances[0].DBParameterGroups'          # ParameterApplyStatus: pending-reboot / in-sync
aws rds reboot-db-instance --db-instance-identifier pg-erp-prod    # en ventana; con --force-failover para probar Multi-AZ
```

**Qué representa:** comprobar qué extensiones admite la versión, qué parámetros requieren reinicio y aplicar el reinicio de forma controlada (en Multi-AZ, `--force-failover` sirve además como prueba de failover, S52D3).

### 6.5 Operación administrativa en RDS for Oracle

```sql
-- Matar una sesión (no hay ALTER SYSTEM KILL SESSION con privilegios de SYS)
BEGIN
  rdsadmin.rdsadmin_util.kill(sid => 123, serial => 4567, method => 'IMMEDIATE');
END;
/

-- Retener archived logs 24 h (por ejemplo, para herramientas de replicación)
BEGIN
  rdsadmin.rdsadmin_util.set_configuration(name => 'archivelog retention hours', value => '24');
END;
/
COMMIT;
```

**Qué representa:** las tareas que en un servidor propio se hacen como SYSDBA se realizan en RDS mediante los procedimientos de `rdsadmin`. La lista de procedimientos y sus parámetros está en la documentación de RDS for Oracle.

---

## 7. RDS for PostgreSQL y RDS for Oracle

| Aspecto | RDS for PostgreSQL | RDS for Oracle |
|---|---|---|
| Privilegios | `rds_superuser` | Usuario maestro con `DBA` limitado; `rdsadmin` |
| Configuración | Parameter groups | Parameter groups + **option groups** |
| HA | Multi-AZ instance / **Multi-AZ DB cluster** | Multi-AZ instance |
| Réplicas | Streaming asíncrono; cross-region; cascada | Data Guard (montadas o de lectura con Active Data Guard) |
| Licencias | No aplica | License Included (algunas ediciones) o BYOL |
| Alternativas con más control | EC2, Kubernetes (S59) | RDS Custom for Oracle, EC2, Oracle Database@AWS, OCI |
| Funciones no disponibles | Extensiones no soportadas, acceso a archivos | RAC, algunas opciones; acceso SYSDBA |

---

## 8. Enfoque profesional DBA

- **Entender la responsabilidad compartida**: AWS opera la infraestructura; el DBA sigue siendo responsable del diseño, el rendimiento, la seguridad, los costes y la recuperación.
- **Configurar producción** con Multi-AZ (instance o cluster), subredes privadas, cifrado KMS desde la creación, TLS obligatorio, Secrets Manager/IAM, protección contra borrado, retención de backups adecuada.
- **Gestionar parámetros** con parameter groups propios versionados (IaC) y conocer los estáticos/dinámicos.
- **Planificar versiones**: menores en ventana, mayores con pruebas o Blue/Green, fechas de fin de soporte.
- **Conocer las limitaciones** (sin superusuario/SYSDBA, extensiones, acceso a archivos) antes de comprometerse.
- **Optimizar costes**: dimensionamiento, almacenamiento, reservas.
- **Todo como código** y revisado.

---

## 9. Consideraciones técnicas

- **El cifrado en reposo** solo se elige al crear.
- **El almacenamiento** no se puede reducir.
- **El grupo de parámetros por defecto** no es modificable.
- **El endpoint** debe usarse siempre (no la IP); el DNS cambia en un failover.
- **Las versiones del motor** tienen fechas de retirada en RDS.
- **Las opciones permanentes** de Oracle no se pueden eliminar del option group.
- **Funciones, clases y precios** varían por región y en el tiempo.

---

## 10. Resumen conceptual

- **Amazon RDS** es un servicio gestionado de bases de datos relacionales (PostgreSQL, Oracle y otros) con **responsabilidad compartida**.
- Componentes: **instancia**, **clase**, **almacenamiento** (gp3, io1/io2), **parameter/option groups**, **subnet group**, **security groups**, **endpoint**, ventanas de **backup** y **mantenimiento**.
- Disponibilidad: **Single-AZ**, **Multi-AZ DB instance** (standby síncrono no legible), **Multi-AZ DB cluster** (dos standbys legibles), **read replicas**, **Aurora**.
- Seguridad: subredes privadas, security groups, **KMS** (al crear), **TLS**, **Secrets Manager**, **IAM auth**, **RDS Proxy**.
- Limitaciones: sin superusuario/SYSDBA (`rds_superuser`, `rdsadmin`), extensiones y opciones soportadas, sin acceso al SO.
- Operación: ventanas, versiones (Blue/Green), costes, **IaC**.

---

## 11. Referencias y documentación

- [Amazon RDS — User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Amazon RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
- [Amazon RDS for Oracle](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Oracle.html)
- [Amazon RDS — Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon RDS — Working with parameter groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.html)
- [Amazon RDS — Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
- [Amazon RDS — IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)
- [Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
- [AWS — Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

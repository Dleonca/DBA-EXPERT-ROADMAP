# Semana 61 · Día 4 — Cloud, migraciones y seguridad empresarial: Réplicas en AWS

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Réplicas en RDS y Aurora: standbys Multi-AZ, read replicas, réplicas entre regiones, Aurora Replicas, Global Database y replicación lógica
> **Tecnologías:** Amazon RDS for PostgreSQL y for Oracle, Amazon Aurora PostgreSQL, AWS DMS. Límites (número de réplicas, regiones, versiones) y comportamientos deben verificarse en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

En AWS, una **réplica** es una copia de una base de datos mantenida automáticamente a partir de otra. Según el servicio y la opción, puede servir para **alta disponibilidad** (standby que asume el servicio si falla el primario), para **escalar lecturas** (réplicas legibles), para **recuperación ante desastres** (réplicas en otra región) o para **migraciones e integraciones** (replicación lógica). Los mecanismos difieren: replicación síncrona a nivel de almacenamiento, replicación física asíncrona del motor, almacenamiento compartido (Aurora) o replicación a nivel de almacenamiento entre regiones (Global Database).

### 1.2 Propósito

- **Disponibilidad**: sobrevivir al fallo de una instancia o de una zona.
- **Rendimiento**: repartir lecturas (informes, consultas analíticas, APIs de solo lectura).
- **DR**: mantener una copia en otra región para desastres regionales (S51).
- **Migraciones y actualizaciones**: replicación lógica para cambios de versión mayor o de plataforma con poca parada.

### 1.3 Importancia y contexto

Las semanas 44–50 explicaron la replicación física y lógica de PostgreSQL y Data Guard en Oracle. En RDS y Aurora, esos mismos conceptos (síncrono/asíncrono, lag, slots, promoción, RPO/RTO) se presentan como **opciones del servicio**. El DBA debe saber **qué mecanismo hay detrás** de cada opción para elegir bien, entender sus límites y diagnosticar problemas (lag, WAL retenido, conflictos de consultas).

---

## 2. Fundamentos y conceptos

### 2.1 Panorama de opciones

| Opción | Mecanismo | Legible | Sincronía | Uso principal |
|---|---|---|---|---|
| **Multi-AZ DB instance** (standby) | Replicación **síncrona a nivel de almacenamiento** en otra AZ | **No** | Síncrona | HA |
| **Multi-AZ DB cluster** (PostgreSQL) | Replicación del motor a **dos standbys** en otras AZ; confirmación de al menos uno | **Sí** | Semisíncrona | HA + lecturas |
| **Read replica** (RDS PostgreSQL) | Replicación física **asíncrona** del motor (streaming) | Sí | Asíncrona | Lecturas, DR |
| **Read replica entre regiones** | Igual, hacia otra región | Sí | Asíncrona | DR, lecturas locales |
| **Read replica** (RDS for Oracle) | **Data Guard** gestionado | Montada o **de lectura** (requiere Active Data Guard) | Asíncrona | DR, lecturas |
| **Aurora Replica** | **Almacenamiento compartido** + flujo de log para cachés | Sí | Datos compartidos (lag de caché en ms) | HA + lecturas |
| **Aurora Global Database** | Replicación **a nivel de almacenamiento** entre regiones | Sí (secundarias) | Asíncrona (típicamente < 1 s) | DR regional, lecturas globales |
| **Replicación lógica** (publicaciones/suscripciones, AWS DMS) | Cambios fila a fila | Sí (destino independiente) | Asíncrona | Migraciones, integraciones, actualizaciones mayores, Blue/Green |

### 2.2 Standby frente a réplica de lectura

| Aspecto | Standby Multi-AZ (instance) | Read replica |
|---|---|---|
| Objetivo | Disponibilidad | Escalar lecturas / DR |
| Acceso | No accesible | Endpoint propio de solo lectura |
| Sincronía | Síncrona (RPO = 0 ante fallo del primario) | Asíncrona (RPO = lag) |
| Failover | Automático, mismo endpoint | **Promoción manual**, endpoint distinto; la réplica pasa a ser independiente (irreversible) |
| Ubicación | Misma región, otra AZ | Misma u otra región |
| Puede ser Multi-AZ | — | Sí (una réplica puede tener su propio standby) |

### 2.3 Lag de replicación

| Servicio | Métrica / consulta |
|---|---|
| RDS PostgreSQL read replica | CloudWatch `ReplicaLag` (segundos); en la réplica, `now() - pg_last_xact_replay_timestamp()`; en el primario, `pg_stat_replication` |
| RDS: WAL retenido | `TransactionLogsDiskUsage`, `OldestReplicationSlotLag` (slots de réplicas o lógicos que retienen WAL) |
| Aurora | `AuroraReplicaLag` (ms), `aurora_replica_status()` |
| Global Database | `AuroraGlobalDBReplicationLag`, `AuroraGlobalDBRPOLag` |
| RDS for Oracle | `ReplicaLag`, `V$DATAGUARD_STATS` (según acceso) |

Recordatorio (S44D5): el lag en tiempo puede ser cero sin actividad; combinar con bytes y con la tasa de cambios.

---

## 3. Arquitectura

### 3.1 Patrones de uso

```text
 Patrón 1 — HA + lecturas en una región (RDS PostgreSQL)
   Multi-AZ DB cluster: escritor (AZ a) + 2 standbys legibles (AZ b, c)
   endpoints: escritura (cluster) / lectura (reader)

 Patrón 2 — HA en región + DR en otra región (RDS)
   Región A: primario Multi-AZ ──asíncrona──► Región B: read replica (Multi-AZ opcional)
   Desastre en A: promover la réplica de B (RPO = lag; RTO = promoción + redirección)

 Patrón 3 — Aurora regional + global
   Región A: escritor + 2 Aurora Replicas (AZ distintas)
   Global Database ──almacenamiento──► Región B: clúster secundario (1–2 instancias)
   Desastre: failover gestionado de la Global Database a B

 Patrón 4 — Lecturas pesadas aisladas
   Read replica dedicada (o custom endpoint de Aurora) para informes/BI, de mayor tamaño

 Patrón 5 — Migración/actualización con replicación lógica
   Origen (PG 13) ──publicación/suscripción o DMS──► Destino (PG 17) → corte con parada mínima
```

### 3.2 Réplicas en cascada y entre regiones (RDS PostgreSQL)

- Una read replica puede tener a su vez réplicas (**cascada**), lo que reduce la carga de envío de WAL del primario y permite topologías entre regiones (por ejemplo, una réplica en la región B y réplicas en cascada locales en B).
- Las réplicas entre regiones transfieren el WAL entre regiones (coste de transferencia, lag mayor por la latencia).
- El número máximo de réplicas y la profundidad de la cascada están limitados por el servicio y la versión.

### 3.3 Replicación lógica en RDS/Aurora

- Requiere `rds.logical_replication = 1` en el parameter group (estático: reinicio) y el rol `rds_replication`.
- Publicaciones y suscripciones nativas (S45) entre instancias RDS/Aurora, o hacia/desde PostgreSQL externo (con conectividad de red).
- **AWS DMS** (Database Migration Service): migraciones homogéneas y heterogéneas (Oracle → PostgreSQL) con carga completa + CDC; usa replicación lógica (PostgreSQL) o LogMiner/Binary Reader (Oracle) en el origen.
- **Riesgo**: los slots lógicos inactivos **retienen WAL** y pueden llenar el almacenamiento (S44D3); en RDS se vigila con `OldestReplicationSlotLag` y `TransactionLogsDiskUsage`.

### 3.4 Blue/Green Deployments

```text
 Azul (producción, PG 16) ──replicación lógica──► Verde (copia, PG 17, nueva configuración)
                                                    │ pruebas
 Switchover: bloquea escrituras en azul, espera a que verde esté al día,
             renombra endpoints (verde toma el nombre de azul), en segundos o minutos
```

Usa replicación (lógica en PostgreSQL para actualizaciones mayores) para preparar un entorno nuevo y cambiar con una parada mínima; tiene limitaciones (por ejemplo, DDL durante la replicación, objetos no replicados por la replicación lógica, secuencias) que deben revisarse en la documentación.

---

## 4. Funcionamiento interno

### 4.1 Creación de una read replica (RDS)

1. RDS toma una instantánea del primario (en Multi-AZ, del standby, para no afectar al primario).
2. Crea la nueva instancia a partir de la instantánea (con carga diferida de bloques desde S3: puede haber lag inicial elevado y rendimiento bajo hasta calentar).
3. Configura la replicación física (streaming con slot) desde el primario.
4. La réplica se pone al día con el WAL generado desde la instantánea.

### 4.2 Promoción de una read replica

- La réplica deja de replicar y se convierte en una **instancia independiente** de lectura-escritura (con su propio endpoint).
- Es **irreversible**: para volver a tener una réplica hay que crear otra.
- Las transacciones confirmadas en el primario y no recibidas por la réplica se **pierden** (RPO = lag en el momento del desastre).
- Tras la promoción hay que: redirigir la aplicación (DNS propio, configuración, secretos), activar Multi-AZ y backups si no lo estaban, y reconstruir la topología de DR.

### 4.3 Conflictos de consultas en réplicas

Igual que en PostgreSQL estándar (*hot standby*): una consulta larga en una réplica puede entrar en conflicto con la limpieza (vacuum) del primario. Parámetros de la réplica:

| Parámetro | Efecto |
|---|---|
| `max_standby_streaming_delay` | Cuánto puede retrasar la réplica la aplicación del WAL para no cancelar consultas (más lag) |
| `hot_standby_feedback` | La réplica informa al primario de sus consultas para que no limpie filas que necesitan (menos cancelaciones, más *bloat* en el primario) |

En réplicas dedicadas a informes se suele aceptar más retraso; en réplicas usadas para failover/DR, priorizar el lag bajo.

### 4.4 Aurora: réplicas y failover

- Las Aurora Replicas no reciben "datos", sino el **flujo de log** para mantener coherente su caché; los datos se leen del volumen compartido.
- Por eso el lag es de milisegundos y añadir una réplica es rápido (no hay que copiar la base de datos).
- El failover promueve la réplica con **mayor prioridad** (tier 0 primero) y, a igual prioridad, la de mayor tamaño.

---

## 5. Conceptos técnicos importantes

### 5.1 Elección según objetivos

| Objetivo | Opción recomendada |
|---|---|
| HA en una región (RPO 0, failover automático) | Multi-AZ DB instance / Multi-AZ DB cluster / Aurora con réplicas |
| Escalar lecturas | Read replicas / standbys legibles del Multi-AZ DB cluster / Aurora Replicas + reader endpoint |
| DR regional con RTO de minutos y RPO de segundos | Aurora Global Database / read replica entre regiones |
| DR regional con RTO de horas | Copias de backups entre regiones (día 3) |
| Actualización mayor con poca parada | Blue/Green, replicación lógica |
| Migración desde Oracle u otra plataforma | AWS DMS (+ SCT) |

### 5.2 Aplicaciones y réplicas

- Las réplicas asíncronas pueden devolver **datos antiguos**: usar el primario para lecturas que requieren ver las últimas escrituras (por ejemplo, justo después de escribir).
- Separar en la aplicación las conexiones de escritura y de lectura (endpoints distintos); poolers (RDS Proxy con endpoints de lectura).
- El **failover a una región secundaria** implica cambiar el endpoint al que se conectan las aplicaciones: planificarlo (DNS propio con Route 53, configuración por entorno, secretos replicados).

### 5.3 Oracle: réplicas en RDS

| Modo | Descripción | Licencia |
|---|---|---|
| **Montada** (*mounted*) | Standby Data Guard no abierta: solo DR | Enterprise Edition |
| **De lectura** (*read-only*) | Standby abierta en solo lectura con aplicación de redo | Requiere **Active Data Guard** |
| Entre regiones | Soportado | Ídem |
| Promoción | Convierte la réplica en instancia independiente | — |
| Switchover | Soportado en algunas versiones/configuraciones (inversión de roles gestionada) | — |

Fuera de RDS (EC2, RDS Custom, Oracle Database@AWS), Data Guard y el Broker se gestionan como en S47–S48.

### 5.4 Pruebas de failover y DR

- Multi-AZ: `reboot-db-instance --force-failover` (RDS), `failover-db-cluster` (Aurora, Multi-AZ DB cluster).
- DR regional: promoción de una réplica de prueba creada para el simulacro, o **switchover** de Aurora Global Database (sin pérdida de datos) en una ventana planificada.
- Medir: tiempo de detección, de promoción, de redirección de la aplicación y datos perdidos (S52D3).

---

## 6. Ejemplos ilustrativos

### 6.1 Read replica en otra región con su propio Multi-AZ

```bash
aws rds create-db-instance-read-replica --region eu-central-1 \
  --db-instance-identifier pg-erp-dr \
  --source-db-instance-identifier arn:aws:rds:eu-west-1:123456789012:db:pg-erp-prod \
  --db-instance-class db.r7g.2xlarge \
  --db-subnet-group-name datos-privadas-dr \
  --vpc-security-group-ids sg-0dr000000000000aa \
  --kms-key-id arn:aws:kms:eu-central-1:123456789012:alias/rds-dr \
  --multi-az --no-publicly-accessible \
  --tags Key=rol,Value=dr Key=sistema,Value=erp
```

**Qué representa:** una réplica asíncrona en la región de DR, cifrada con una clave de esa región y con su propio standby Multi-AZ, preparada para ser promovida en un desastre regional (patrón 2).

### 6.2 Supervisión del lag y del WAL retenido

```bash
aws cloudwatch get-metric-statistics --region eu-central-1 \
  --namespace AWS/RDS --metric-name ReplicaLag \
  --dimensions Name=DBInstanceIdentifier,Value=pg-erp-dr \
  --start-time "$(date -u -d '-1 hour' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
  --period 60 --statistics Maximum
```

```sql
-- En el primario: réplicas y slots
SELECT application_name, client_addr, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS lag_bytes, replay_lag
FROM   pg_stat_replication;

SELECT slot_name, slot_type, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retenido
FROM   pg_replication_slots
ORDER  BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;
```

**Qué representa:** el lag desde CloudWatch y, dentro de PostgreSQL, el detalle de réplicas y slots, incluido el WAL retenido (un slot lógico inactivo de una migración abandonada es una causa clásica de llenado del almacenamiento).

### 6.3 Promoción de la réplica de DR (desastre regional)

```bash
# 1. Declarar el desastre según el plan de DR (S51D2) y registrar la hora
# 2. Promover la réplica (irreversible)
aws rds promote-read-replica --region eu-central-1 \
  --db-instance-identifier pg-erp-dr --backup-retention-period 14
aws rds wait db-instance-available --region eu-central-1 --db-instance-identifier pg-erp-dr

# 3. Redirigir las aplicaciones: registro DNS propio (Route 53) hacia el endpoint de pg-erp-dr
aws route53 change-resource-record-sets --hosted-zone-id Z0123456789ABCDEFGHIJ \
  --change-batch file://cambio-dns-erp-a-dr.json
# 4. Verificar escrituras, backups activos, Multi-AZ, monitorización; planificar nueva réplica de DR
```

**Qué representa:** el runbook de DR regional con RDS: la réplica pasa a ser independiente, se activan sus backups y la aplicación se redirige mediante un nombre DNS propio controlado por la organización (no el endpoint de AWS, que cambia). Los datos aún no replicados en el momento del desastre se pierden (RPO = lag).

### 6.4 Aurora Global Database: switchover planificado

```bash
aws rds create-global-cluster --global-cluster-identifier erp-global \
  --source-db-cluster-identifier arn:aws:rds:eu-west-1:123456789012:cluster:aurora-erp

aws rds create-db-cluster --region eu-central-1 \
  --db-cluster-identifier aurora-erp-sec --global-cluster-identifier erp-global \
  --engine aurora-postgresql --engine-version 16.4 \
  --db-subnet-group-name datos-privadas-dr --kms-key-id arn:aws:kms:eu-central-1:123456789012:alias/rds-dr
aws rds create-db-instance --region eu-central-1 --db-instance-identifier aurora-erp-sec-1 \
  --db-cluster-identifier aurora-erp-sec --engine aurora-postgresql --db-instance-class db.r7g.xlarge

# Simulacro de DR sin pérdida de datos (inversión de regiones)
aws rds switchover-global-cluster --global-cluster-identifier erp-global \
  --target-db-cluster-identifier arn:aws:rds:eu-central-1:123456789012:cluster:aurora-erp-sec
```

**Qué representa:** un clúster secundario en otra región replicado a nivel de almacenamiento, y un **switchover** planificado que permite probar la DR regional sin perder datos (para un desastre real se usa el failover gestionado o manual, con RPO de segundos). Los nombres de los comandos y opciones deben verificarse en la versión de la CLI.

### 6.5 Replicación lógica para una actualización mayor

```sql
-- Origen (RDS PostgreSQL 13, con rds.logical_replication = 1)
CREATE PUBLICATION pub_erp FOR ALL TABLES;

-- Destino (RDS PostgreSQL 17), con el esquema creado previamente (pg_dump --schema-only)
CREATE SUBSCRIPTION sub_erp
  CONNECTION 'host=pg-erp-13.c1a2b3c4d5e6.eu-west-1.rds.amazonaws.com dbname=erp user=repl_logica sslmode=require'
  PUBLICATION pub_erp;

-- Seguimiento
SELECT subname, received_lsn, latest_end_lsn, latest_end_time FROM pg_stat_subscription;
```

**Qué representa:** el procedimiento de S45 aplicado entre instancias RDS para migrar de versión con parada mínima (corte: detener escrituras, esperar a que el destino esté al día, sincronizar secuencias, redirigir). Blue/Green Deployments automatiza este patrón. La contraseña del usuario de replicación no aparece en la cadena de conexión; en una instancia gestionada no hay `.pgpass` en el servidor, así que en la práctica se incluye en la cadena al crear la suscripción (queda guardada en `pg_subscription`, visible solo para roles privilegiados) y se rota al terminar la migración.

---

## 7. Réplicas de PostgreSQL y Oracle en AWS

| Aspecto | RDS/Aurora PostgreSQL | RDS for Oracle |
|---|---|---|
| Mecanismo de read replica | Streaming físico (RDS) / almacenamiento compartido (Aurora) | Data Guard |
| Réplicas legibles | Sí | Con Active Data Guard |
| Entre regiones | Sí (RDS), Global Database (Aurora) | Sí |
| HA en región | Multi-AZ instance / cluster, Aurora Replicas | Multi-AZ instance |
| Replicación lógica | Nativa + DMS | DMS / GoldenGate (fuera del servicio gestionado) |
| Cambio de versión con poca parada | Blue/Green (lógica) | Procedimientos de Oracle / DMS |

---

## 8. Enfoque profesional DBA

- **Distinguir** standby (HA, no legible), réplicas de lectura, Aurora Replicas, Global Database y replicación lógica, y el mecanismo de cada uno.
- **Elegir por objetivo** (HA, lecturas, DR, migración) y por RPO/RTO.
- **Vigilar el lag** y el **WAL retenido** por slots (lógicos y físicos).
- **Gestionar los conflictos** de consultas en réplicas según su uso.
- **Planificar la promoción** y la **redirección** de aplicaciones (DNS propio, secretos, configuración).
- **Probar** failovers y DR (incluidos switchovers de Global Database).
- **Tener en cuenta licencias** (Active Data Guard en Oracle) y costes (instancias, transferencia entre regiones).

---

## 9. Consideraciones técnicas

- **La promoción de una read replica** es irreversible y cambia el endpoint.
- **Las réplicas asíncronas** implican pérdida de datos en un failover (RPO = lag).
- **Las réplicas nuevas** pueden tener lag y bajo rendimiento iniciales (carga diferida).
- **Los slots inactivos** retienen WAL y pueden llenar el almacenamiento.
- **El standby de Multi-AZ instance** no es legible.
- **La transferencia entre regiones** tiene coste.
- **Límites de réplicas**, versiones compatibles y funciones (cascada, switchover) cambian con el tiempo.

---

## 10. Resumen conceptual

- Opciones en AWS: **standby Multi-AZ** (síncrono, no legible), **Multi-AZ DB cluster** (standbys legibles), **read replicas** (asíncronas, misma u otra región, cascada), **Aurora Replicas** (almacenamiento compartido), **Global Database** (almacenamiento entre regiones), **replicación lógica** y **DMS**.
- El mecanismo determina **sincronía, RPO, RTO, legibilidad y coste**.
- Supervisión: **ReplicaLag**, **AuroraReplicaLag**, **WAL retenido** por slots; conflictos de consultas en réplicas.
- **Promoción** y **redirección** de aplicaciones como parte del plan de DR; **Blue/Green** para actualizaciones.
- Oracle en RDS: réplicas basadas en **Data Guard** (lectura con Active Data Guard).

---

## 11. Referencias y documentación

- [Amazon RDS — Working with read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [Amazon RDS for PostgreSQL — Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.html)
- [Amazon RDS — Multi-AZ DB cluster deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
- [Amazon RDS for Oracle — Read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/oracle-read-replicas.html)
- [Amazon Aurora — Replication with Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html)
- [Aurora Global Database — Switchover and failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)
- [Amazon RDS — Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
- [AWS Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [PostgreSQL — Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)

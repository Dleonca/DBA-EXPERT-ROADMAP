# Semana 61 · Día 2 — Cloud, migraciones y seguridad empresarial: Aurora PostgreSQL

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Amazon Aurora PostgreSQL-Compatible Edition: arquitectura de almacenamiento distribuido, réplicas, endpoints, Serverless v2, Global Database y diferencias con PostgreSQL
> **Tecnologías:** Aurora PostgreSQL (versiones compatibles con PostgreSQL 13–17 según disponibilidad), Aurora Serverless v2, Aurora Global Database, Aurora I/O-Optimized. Funciones y límites cambian con frecuencia: verificar en la documentación vigente.

---

## 1. Introducción

### 1.1 Definición

**Amazon Aurora PostgreSQL** es un motor de base de datos de AWS **compatible con PostgreSQL** (usa el código de PostgreSQL para el procesamiento de consultas: SQL, tipos, extensiones, protocolo) pero con una **capa de almacenamiento propia y distribuida**, diseñada para la nube, que sustituye al almacenamiento local, al WAL tradicional en disco, a los checkpoints convencionales y a la replicación física de PostgreSQL.

### 1.2 Propósito

- **Alta disponibilidad y durabilidad** superiores a una instancia con almacenamiento EBS: seis copias de los datos en tres zonas de disponibilidad.
- **Réplicas de lectura** con muy poco retraso que **comparten** el almacenamiento (no necesitan copiar los datos).
- **Failover rápido**, crecimiento automático del almacenamiento, **clonado** instantáneo, replicación **entre regiones** a nivel de almacenamiento.
- **Escalado** flexible del cómputo (Serverless v2).

### 1.3 Importancia y contexto

Aurora es la opción "premium" de PostgreSQL en AWS. Para el DBA es importante entender **qué cambia** respecto a PostgreSQL estándar (S44–S50): la replicación, el WAL, los checkpoints, los backups y algunas métricas funcionan de otra manera; hay funciones adicionales y algunas diferencias de comportamiento y coste. Esta lección se apoya en RDS (día 1) y prepara backups (día 3), réplicas (día 4) y monitorización (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Clúster Aurora

| Elemento | Descripción |
|---|---|
| **DB cluster** | Unidad lógica: un **volumen de clúster** compartido + instancias |
| **Volumen de clúster** | Almacenamiento distribuido (crece automáticamente en segmentos, hasta el límite máximo del servicio) |
| **Instancia escritora** (*writer*) | Única instancia con lectura-escritura |
| **Aurora Replicas** (*readers*) | Hasta 15 instancias de solo lectura que leen del **mismo volumen** |
| **DB cluster parameter group** | Parámetros a nivel de clúster |
| **DB parameter group** | Parámetros por instancia |

### 2.2 Almacenamiento distribuido

```text
                 Instancia escritora                Aurora Replicas (lectura)
                        │ envía solo registros de log     │ leen páginas del volumen
                        ▼ (redo/WAL), no páginas          │ + reciben flujo de log para su caché
 ┌──────────────────────────── Volumen de clúster ───────────────────────────────┐
 │  Segmentos de 10 GiB ("grupos de protección"), cada uno con 6 copias:          │
 │      AZ-a: copia 1, copia 2     AZ-b: copia 3, copia 4     AZ-c: copia 5, copia 6 │
 │  Escritura confirmada con quórum 4/6; lectura de reparación con quórum 3/6     │
 │  Los nodos de almacenamiento aplican el log a las páginas en segundo plano     │
 └───────────────────────────────────────────────────────────────────────────────┘
```

| Principio | Consecuencia |
|---|---|
| **"El log es la base de datos"**: la instancia solo envía registros de log al almacenamiento | Menos E/S de escritura en la red; sin escritura de páginas completas (*full page writes*) ni checkpoints convencionales desde la instancia |
| **Quórum 4/6 de escritura** | Tolera la pérdida de una zona completa (2 copias) sin perder escritura, y de una zona + un nodo adicional sin perder lectura |
| **Reparación automática** de segmentos | Las copias dañadas se reconstruyen desde las demás |
| **Crecimiento automático** | No se aprovisiona tamaño; se paga por el usado (el espacio liberado se recupera dinámicamente en versiones recientes) |

### 2.3 Endpoints

| Endpoint | Apunta a | Uso |
|---|---|---|
| **Cluster endpoint** (escritor) | La instancia escritora actual (cambia tras un failover) | Escrituras y lecturas que requieren consistencia inmediata |
| **Reader endpoint** | Las réplicas (balanceo por DNS entre ellas) | Lecturas escalables |
| **Custom endpoints** | Subconjunto de instancias definido por el usuario | Separar cargas (informes en instancias grandes, por ejemplo) |
| **Instance endpoints** | Una instancia concreta | Diagnóstico, casos especiales |

El balanceo del reader endpoint es **por DNS** (por conexión, no por consulta), como los Services de Kubernetes (S58D3).

### 2.4 Modelos de almacenamiento y cómputo

| Opción | Descripción |
|---|---|
| **Aurora Standard** | Precio por almacenamiento + **por operación de E/S** | Cargas con E/S moderada |
| **Aurora I/O-Optimized** | Sin coste por E/S; instancia y almacenamiento más caros | Cargas con mucha E/S (el ahorro suele empezar cuando la E/S supera aproximadamente una cuarta parte del gasto) |
| **Instancias provisionadas** | Clases `db.r*`, `db.x*`, `db.t*` (pruebas) | Carga estable |
| **Aurora Serverless v2** | Capacidad en **ACU** (unidades de capacidad, ~2 GiB de memoria cada una) que se ajusta en segundos entre un mínimo y un máximo; puede combinarse con instancias provisionadas en el mismo clúster | Cargas variables, entornos de desarrollo (escalado a cero en versiones recientes) |
| **Optimized Reads** | Caché en NVMe local de algunas clases de instancia (`...d`) para lecturas y tablas temporales | Conjuntos de trabajo mayores que la memoria |

---

## 3. Arquitectura

### 3.1 Alta disponibilidad

- **Failover**: si la instancia escritora falla, Aurora promueve una réplica (según su **nivel de prioridad** *tier* 0–15 y tamaño) y el cluster endpoint pasa a apuntar a ella; habitualmente en menos de un minuto (a menudo unos 30 segundos), sin pérdida de datos confirmados (el almacenamiento es el mismo).
- **Sin réplicas**: Aurora crea una nueva instancia escritora sobre el mismo volumen (más lento, varios minutos).
- **Durabilidad** independiente del número de instancias: los datos están en el volumen (6 copias), no en las instancias.
- **Producción**: al menos una réplica en otra zona, preferiblemente del mismo tamaño que el escritor (para soportar la carga tras el failover).

### 3.2 Aurora Global Database

```text
 Región primaria (eu-west-1)                         Región secundaria (eu-central-1)
 Clúster primario: escritor + réplicas               Clúster secundario: solo lectura
 Volumen ──── replicación a nivel de almacenamiento ───► Volumen   (retraso típico < 1 s)
```

| Función | Descripción |
|---|---|
| Hasta varias regiones secundarias | Lecturas locales de baja latencia; DR |
| **Switchover** gestionado (planificado) | Cambio de región primaria sin pérdida de datos |
| **Failover** gestionado / manual (desastre) | Promoción de una región secundaria, con posible pérdida del retraso de replicación (RPO de segundos) |
| Write forwarding (opcional) | Las secundarias reenvían escrituras al primario |

Es el equivalente gestionado de la replicación geográfica (S50D5) y de los planes de DR entre regiones (S51).

### 3.3 Funciones adicionales relevantes

| Función | Descripción |
|---|---|
| **Fast cloning** | Clon del clúster con *copy-on-write* sobre el mismo volumen: segundos, sin copiar datos; ideal para pruebas, análisis, pruebas de restauración (S52D2) |
| **Cluster cache management (CCM)** | La réplica designada como objetivo de failover mantiene su caché "caliente" similar a la del escritor |
| **Query Plan Management** (`apg_plan_mgmt`) | Captura y fijación de planes de ejecución aprobados para evitar regresiones |
| **Babelfish** | Compatibilidad con el protocolo y T-SQL de SQL Server |
| **Aurora Limitless Database** | Escalado horizontal con *sharding* gestionado (función específica) |
| **Zero-ETL** | Replicación hacia Redshift para análisis |
| **Integración con S3** | `aws_s3.table_import_from_s3` / exportación |
| **RDS Data API** | Acceso por HTTP (algunas configuraciones) |

### 3.4 Aurora frente a RDS for PostgreSQL

| Aspecto | RDS for PostgreSQL (Multi-AZ) | Aurora PostgreSQL |
|---|---|---|
| Almacenamiento | EBS por instancia | Volumen distribuido compartido (6 copias, 3 AZ) |
| Réplicas de lectura | Copia completa de los datos; streaming asíncrono | Comparten el volumen; retraso típico de milisegundos |
| Failover | Standby síncrono (instance) o legible (cluster) | Promoción de una réplica; sin copiar datos |
| Crecimiento del almacenamiento | Aprovisionado (+ autoescalado) | Automático |
| Clonado | Restaurar instantánea (lento) | Fast cloning |
| Entre regiones | Réplica de lectura entre regiones | Global Database |
| Compatibilidad | PostgreSQL estándar | Compatible, con diferencias internas (sección 4) |
| Coste | Generalmente menor para cargas pequeñas/medias | Mayor base; modelo de E/S o I/O-Optimized |

---

## 4. Funcionamiento interno

### 4.1 Diferencias con PostgreSQL estándar

| Área | PostgreSQL estándar (S41, S44) | Aurora PostgreSQL |
|---|---|---|
| WAL | En `pg_wal`, archivado, base de la replicación | El log se envía al almacenamiento; no hay `pg_wal` gestionable ni `archive_command` |
| Checkpoints / `full_page_writes` | Necesarios; afectan al rendimiento | No en el sentido tradicional; el almacenamiento aplica el log |
| Recuperación tras caída | Reproducción del WAL desde el último checkpoint | Casi inmediata (el almacenamiento ya aplica el log) |
| Replicación física | `pg_stat_replication`, slots físicos | Réplicas sobre el volumen compartido; funciones propias (`aurora_replica_status()`) |
| Replicación lógica | Estándar | Soportada (`rds.logical_replication`) |
| `shared_buffers` | Típicamente 25 % de la RAM | Valor por defecto mucho mayor (en torno al 75 % de la memoria), al no depender de la caché del SO para el almacenamiento |
| Backups | Físicos (pgBackRest) + WAL | Continuos e incrementales en el almacenamiento (día 3) |
| Versiones | Comunidad | Versiones de Aurora con numeración propia de versiones menores; disponibilidad posterior a la de la comunidad |

### 4.2 Lecturas en réplicas

- Las réplicas leen páginas del volumen y mantienen su propia **caché**; el escritor les envía el flujo de log para **invalidar/actualizar** las páginas en caché.
- El retraso (`AuroraReplicaLag`) suele ser de milisegundos; aun así, una lectura en una réplica justo después de una escritura en el escritor **puede no verla** (consistencia eventual en lecturas).
- Las consultas largas en réplicas pueden verse afectadas por la limpieza en el escritor (conflictos similares a los de *hot standby*); existen parámetros y comportamientos específicos para gestionarlo.

### 4.3 Serverless v2

- Cada instancia Serverless v2 escala su capacidad (ACU) entre un **mínimo** y un **máximo** configurados, en incrementos pequeños y en segundos, según la carga.
- El **mínimo** determina la memoria disponible en reposo (afecta a la caché y a parámetros que dependen de la memoria, como `max_connections`).
- Útil para cargas variables o impredecibles y entornos no productivos; para cargas estables y altas, las instancias provisionadas suelen ser más baratas.

### 4.4 Actualizaciones

- **Menores**: en ventana de mantenimiento o manuales; algunas versiones admiten parcheo con interrupción mínima (*zero-downtime patching*, que preserva conexiones cuando es posible).
- **Mayores**: actualización in situ del clúster (con parada) o **Blue/Green Deployments** para minimizar la interrupción; probar antes en un **clon**.

---

## 5. Conceptos técnicos importantes

### 5.1 Cuándo elegir Aurora

| Escenario | Recomendación |
|---|---|
| Alta disponibilidad con failover rápido y muchas lecturas | Aurora |
| Necesidad de DR entre regiones con RPO de segundos | Aurora Global Database |
| Clonado frecuente para pruebas | Aurora (fast cloning) |
| Carga pequeña o media estable, coste ajustado | RDS for PostgreSQL |
| Máxima compatibilidad con PostgreSQL comunitario y extensiones | RDS / autogestionado |
| Carga muy variable | Aurora Serverless v2 |
| Requisitos de portabilidad entre nubes | PostgreSQL estándar (RDS/autogestionado/Kubernetes) |

### 5.2 Conexiones y failover en las aplicaciones

- Usar el **cluster endpoint** para escrituras y el **reader endpoint** (o custom endpoints) para lecturas.
- Tras un failover, el DNS del cluster endpoint cambia: TTL corto, reconexión y reintentos en la aplicación (S50D4).
- **RDS Proxy** o los **AWS Advanced JDBC/Python Wrappers** (controladores conscientes de la topología de Aurora) reducen el tiempo de failover percibido a segundos.
- Cadenas multihost de libpq con `target_session_attrs=read-write` también pueden ayudar a encontrar el escritor.

### 5.3 Costes y E/S

- En **Aurora Standard**, cada lectura de página que no está en caché y cada escritura al almacenamiento cuentan como operaciones facturables: las consultas ineficientes (escaneos completos) cuestan dinero directamente.
- **I/O-Optimized** elimina ese coste variable a cambio de precios mayores de instancia y almacenamiento: evaluar con los datos de facturación.
- Las réplicas añaden coste de instancia (no de almacenamiento).
- Los clones solo pagan por las páginas que modifican.

### 5.4 Oracle y Aurora

Aurora no ofrece compatibilidad con Oracle. Las migraciones de Oracle a Aurora PostgreSQL son un caso frecuente (semana 64): requieren conversión de esquema y código (AWS Schema Conversion Tool, revisión manual) y migración de datos (AWS DMS), con pruebas exhaustivas de funcionalidad y rendimiento.

---

## 6. Ejemplos ilustrativos

### 6.1 Creación de un clúster Aurora PostgreSQL con una réplica

```bash
aws rds create-db-cluster \
  --db-cluster-identifier aurora-erp \
  --engine aurora-postgresql --engine-version 16.4 \
  --master-username dba_admin --manage-master-user-password \
  --db-subnet-group-name datos-privadas \
  --vpc-security-group-ids sg-0bd1a3c5e7f9a1b2c \
  --storage-encrypted --kms-key-id alias/rds-erp \
  --storage-type aurora-iopt1 \
  --backup-retention-period 14 --preferred-backup-window 01:00-02:00 \
  --db-cluster-parameter-group-name apg16-erp \
  --deletion-protection \
  --enable-cloudwatch-logs-exports postgresql

aws rds create-db-instance --db-instance-identifier aurora-erp-1 \
  --db-cluster-identifier aurora-erp --engine aurora-postgresql \
  --db-instance-class db.r7g.2xlarge --promotion-tier 0 --availability-zone eu-west-1a

aws rds create-db-instance --db-instance-identifier aurora-erp-2 \
  --db-cluster-identifier aurora-erp --engine aurora-postgresql \
  --db-instance-class db.r7g.2xlarge --promotion-tier 0 --availability-zone eu-west-1b
```

**Qué representa:** el clúster (volumen, configuración, backups, cifrado) se crea por separado de las instancias. La primera instancia es la escritora; la segunda, una réplica del mismo tamaño en otra zona y con la misma prioridad de promoción. `aurora-iopt1` selecciona I/O-Optimized. Versiones y clases disponibles varían.

### 6.2 Topología y retraso de las réplicas

```sql
-- Desde cualquier instancia del clúster
SELECT server_id,
       CASE WHEN session_id = 'MASTER_SESSION_ID' THEN 'escritor' ELSE 'réplica' END AS rol,
       replica_lag_in_msec,
       last_update_timestamp
FROM   aurora_replica_status();

SELECT aurora_version();                 -- versión de Aurora
SELECT pg_is_in_recovery();              -- true en las réplicas
```

**Qué representa:** las funciones propias de Aurora sustituyen a `pg_stat_replication` para conocer la topología y el retraso de las réplicas. Las columnas exactas dependen de la versión.

### 6.3 Clon rápido para una prueba

```bash
aws rds restore-db-cluster-to-point-in-time \
  --source-db-cluster-identifier aurora-erp \
  --db-cluster-identifier aurora-erp-clon-prueba \
  --restore-type copy-on-write \
  --use-latest-restorable-time \
  --db-subnet-group-name datos-privadas \
  --vpc-security-group-ids sg-0bd1a3c5e7f9a1b2c

aws rds create-db-instance --db-instance-identifier aurora-erp-clon-prueba-1 \
  --db-cluster-identifier aurora-erp-clon-prueba --engine aurora-postgresql \
  --db-instance-class db.r7g.large
```

**Qué representa:** un clon que comparte las páginas del clúster original (*copy-on-write*) se crea en minutos sin copiar datos; sirve para probar una actualización mayor, un cambio de índices o una migración con datos reales, o como prueba de restauración rápida. Los datos de producción en el clon requieren los mismos controles de seguridad.

### 6.4 Serverless v2 para un entorno de pruebas

```bash
aws rds modify-db-cluster --db-cluster-identifier aurora-pruebas \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=16

aws rds create-db-instance --db-instance-identifier aurora-pruebas-1 \
  --db-cluster-identifier aurora-pruebas --engine aurora-postgresql \
  --db-instance-class db.serverless
```

**Qué representa:** una instancia que escala entre 0,5 y 16 ACU según la carga, adecuada para entornos de pruebas con uso intermitente. Los límites mínimos (incluido el escalado a cero) dependen de la versión del motor.

### 6.5 Failover de prueba

```bash
aws rds failover-db-cluster --db-cluster-identifier aurora-erp --target-db-instance-identifier aurora-erp-2
aws rds describe-events --source-type db-cluster --source-identifier aurora-erp --duration 30
```

**Qué representa:** un simulacro de failover controlado (S52D3) que permite medir el tiempo de interrupción percibido por las aplicaciones (con y sin RDS Proxy o controladores conscientes del failover) y verificar los runbooks.

---

## 7. Aurora PostgreSQL y Oracle

| Aspecto | Aurora PostgreSQL | Oracle en AWS |
|---|---|---|
| Arquitectura | Almacenamiento distribuido compartido | RDS for Oracle (EBS), RDS Custom, EC2, Oracle Database@AWS |
| HA análoga | Réplicas sobre volumen compartido | Multi-AZ (almacenamiento replicado), Data Guard en EC2/Oracle Database@AWS |
| Entre regiones | Global Database | Réplicas entre regiones (RDS for Oracle), Data Guard |
| Clonado rápido | Fast cloning | Instantáneas (RDS), *snapshot clones* en otras plataformas |
| Migraciones típicas | Destino habitual de migraciones desde Oracle (SCT + DMS) | — |

---

## 8. Enfoque profesional DBA

- **Entender la arquitectura**: almacenamiento distribuido, quórum, réplicas compartidas, endpoints.
- **Diseñar la HA**: réplicas en otras zonas del mismo tamaño, niveles de prioridad, reader/custom endpoints, aplicaciones que reconectan (RDS Proxy o controladores conscientes del failover).
- **Conocer las diferencias** con PostgreSQL estándar (WAL, checkpoints, `shared_buffers`, funciones de réplica, versiones).
- **Elegir modelo de coste** (Standard o I/O-Optimized; provisionado o Serverless v2) con datos.
- **Aprovechar el clonado** para pruebas y la **Global Database** para DR entre regiones.
- **Probar** failovers y actualizaciones (clones, Blue/Green).

---

## 9. Consideraciones técnicas

- **No hay acceso al WAL** ni a `archive_command`: herramientas basadas en WAL físico no aplican.
- **Las lecturas en réplicas** pueden no ver escrituras inmediatamente anteriores.
- **El balanceo del reader endpoint** es por DNS y por conexión.
- **El coste de E/S** (Aurora Standard) depende de la eficiencia de las consultas.
- **Las versiones de Aurora** se publican después de las de la comunidad y tienen numeración propia.
- **Algunas funciones** (Backtrack, por ejemplo) existen solo en Aurora MySQL.
- **Límites** (tamaño del volumen, número de réplicas, ACU) cambian con el tiempo.

---

## 10. Resumen conceptual

- **Aurora PostgreSQL** combina el motor de PostgreSQL con un **almacenamiento distribuido** propio: **6 copias en 3 AZ**, **quórum 4/6**, segmentos de 10 GiB, "el log es la base de datos", crecimiento automático.
- **Clúster**: un escritor + hasta 15 **réplicas** que comparten el volumen; endpoints **cluster**, **reader**, **custom** e **instance**.
- **Failover** rápido por promoción de réplicas (prioridades); **Global Database** para DR entre regiones con RPO de segundos.
- Funciones: **fast cloning**, **Serverless v2** (ACU), **I/O-Optimized**, CCM, Query Plan Management, Optimized Reads.
- Diferencias con PostgreSQL estándar: sin WAL gestionable, checkpoints distintos, `shared_buffers` mayor, funciones propias de réplica, versiones propias.

---

## 11. Referencias y documentación

- [Amazon Aurora — User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Aurora — Storage and reliability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)
- [Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.AuroraPostgreSQL.html)
- [Aurora — Connection management (endpoints)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)
- [Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [Aurora — Cloning a volume](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)
- [Aurora — Storage configurations (I/O-Optimized)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html#aurora-storage-type)
- Verbitski et al., *Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases* (SIGMOD 2017)

# Semana 61 · Día 5 — Cloud, migraciones y seguridad empresarial: Monitoring en AWS

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 15 — Cloud, migraciones y seguridad empresarial
> **Tema:** Monitorización de RDS y Aurora: CloudWatch, Enhanced Monitoring, Performance Insights / Database Insights, logs, eventos, alarmas e integración con Prometheus y Grafana
> **Tecnologías:** Amazon CloudWatch (métricas, alarmas, Logs, Logs Insights), Enhanced Monitoring, Performance Insights y CloudWatch Database Insights (AWS está integrando la primera en la segunda: verificar la oferta vigente), Amazon EventBridge, Amazon SNS, exporters de Prometheus (YACE/CloudWatch exporter, postgres_exporter), Amazon Managed Service for Prometheus y Amazon Managed Grafana.

---

## 1. Introducción

### 1.1 Definición

La **monitorización** de bases de datos gestionadas en AWS combina las **métricas del servicio** (CloudWatch), las **métricas del sistema operativo** de la instancia (Enhanced Monitoring), el **análisis de carga y esperas** del motor (Performance Insights / Database Insights), los **logs** del motor exportados a CloudWatch Logs, los **eventos** del servicio (failovers, mantenimientos, backups) y las **métricas internas** del motor obtenidas directamente con SQL o exporters (S60). Sobre todo ello se construyen **alarmas**, **paneles** e **informes**.

### 1.2 Propósito

- Conocer el **estado** y el **rendimiento** sin acceso al sistema operativo.
- **Detectar** a tiempo problemas de capacidad (almacenamiento, IOPS, conexiones, créditos), replicación y disponibilidad.
- **Diagnosticar** el rendimiento (consultas y esperas) con la carga de la base de datos.
- **Dimensionar** y controlar **costes** (*right-sizing*).
- **Integrar** la monitorización de la nube con la de la plataforma (Prometheus, Grafana, Alertmanager, S60).

### 1.3 Importancia y contexto

Esta lección cierra la semana de AWS y conecta con la observabilidad (semana 60). En un servicio gestionado no se puede instalar node_exporter ni leer `/var/log`: las fuentes cambian, pero los principios (USE/RED, alertas por síntomas y riesgo, runbooks, correlación) son los mismos. El DBA debe saber qué ofrece cada herramienta de AWS, qué **no** ofrece y cómo completarlo.

---

## 2. Fundamentos y conceptos

### 2.1 Fuentes de monitorización

| Fuente | Contenido | Granularidad / retención |
|---|---|---|
| **CloudWatch metrics** (`AWS/RDS`) | Métricas del servicio por instancia/clúster: CPU, memoria libre, almacenamiento libre, IOPS, latencia, rendimiento, conexiones, lag, créditos | Normalmente 1 minuto; retención de hasta 15 meses con agregación progresiva |
| **Enhanced Monitoring** | Métricas del **sistema operativo** desde un agente en la instancia: CPU por tipo, memoria detallada, procesos, E/S por dispositivo, sistema de archivos | 1–60 segundos; enviadas a CloudWatch Logs (`RDSOSMetrics`) |
| **Performance Insights / Database Insights** | **Carga de la base de datos** (sesiones activas medias, *AAS*) por esperas, SQL, usuarios, hosts; métricas del motor; en Database Insights, vistas de flota y análisis ampliados según el modo | Segundos; retención según nivel (gratuito limitado, de pago ampliado) |
| **CloudWatch Logs** | Logs del motor exportados (PostgreSQL: `postgresql`, `upgrade`; Oracle: `alert`, `audit`, `listener`, `trace`) | Retención configurable |
| **Eventos de RDS** / **EventBridge** | Failover, reinicio, backup, mantenimiento, cambios de configuración, notificaciones de bajo almacenamiento | Tiempo real |
| **Recomendaciones de RDS**, **Trusted Advisor**, **Compute Optimizer** | Configuración, seguridad, dimensionamiento | Periódico |
| **Vistas del motor** (`pg_stat_*`, `V$`) vía SQL / exporters | Estadísticas internas | Según recolección |
| **AWS Health Dashboard** | Incidencias y mantenimientos programados del proveedor | — |

### 2.2 Métricas clave de CloudWatch para RDS/Aurora

| Área | Métricas | Notas |
|---|---|---|
| CPU | `CPUUtilization`; `CPUCreditBalance` / `CPUSurplusCreditBalance` (clases `db.t*`) | Sin créditos, una instancia `t` se estrangula |
| Memoria | `FreeableMemory`, `SwapUsage` | Swap elevado indica presión de memoria |
| Almacenamiento (RDS) | `FreeStorageSpace`, `TransactionLogsDiskUsage`, `OldestReplicationSlotLag` | WAL retenido por slots, crecimiento |
| E/S (RDS) | `ReadIOPS`, `WriteIOPS`, `ReadLatency`, `WriteLatency`, `ReadThroughput`, `WriteThroughput`, `DiskQueueDepth`, `EBSIOBalance%`, `EBSByteBalance%`, `BurstBalance` (gp2) | Saturación frente a lo aprovisionado |
| Conexiones | `DatabaseConnections` | Comparar con `max_connections` |
| Replicación | `ReplicaLag` (RDS), `AuroraReplicaLag`, `AuroraGlobalDBReplicationLag` | Por réplica |
| Transacciones (PostgreSQL) | `MaximumUsedTransactionIDs` | Riesgo de *wraparound* (S60D4) |
| Aurora | `VolumeBytesUsed`, `VolumeReadIOPs`, `VolumeWriteIOPs` (coste de E/S en Aurora Standard), `BufferCacheHitRatio`, `Deadlocks`, `CommitLatency`, `DBLoad` | |
| Red | `NetworkReceiveThroughput`, `NetworkTransmitThroughput` | |
| Carga | `DBLoad`, `DBLoadCPU`, `DBLoadNonCPU` (con Performance Insights/Database Insights) | Sesiones activas medias frente a vCPU |

### 2.3 Carga de la base de datos (DB Load / AAS)

**Average Active Sessions (AAS)**: número medio de sesiones activas (ejecutando o esperando) en cada instante. Se compara con el número de **vCPU**:

| Situación | Interpretación |
|---|---|
| AAS ≪ vCPU | Capacidad sobrante |
| AAS ≈ vCPU, mayoritariamente CPU | CPU saturándose |
| AAS > vCPU con esperas de E/S (`IO:DataFileRead`), bloqueos (`Lock:transactionid`), LWLocks... | Cuello de botella identificable por el tipo de espera (S39D5) |

Desglosar la carga por **esperas** y por **SQL** identifica qué consultas consumen el tiempo y en qué esperan; es el mismo enfoque que ASH en Oracle (con licencia) o `pg_stat_activity` muestreado en PostgreSQL.

---

## 3. Arquitectura

### 3.1 Arquitectura de monitorización integrada

```text
 RDS / Aurora
  ├── CloudWatch metrics ───────────────┐
  ├── Enhanced Monitoring → CW Logs ────┤
  ├── Performance/Database Insights ────┤──► Consola AWS / CloudWatch dashboards
  ├── Logs del motor → CloudWatch Logs ─┤──► CloudWatch Alarms ──► SNS ──► correo / chat / PagerDuty
  ├── Eventos → EventBridge ────────────┘                     └──► (o) Alertmanager vía webhook
  │
  └── SQL (pg_stat_*, V$) ◄── postgres_exporter / oracledb exporter (en EC2/EKS de la misma VPC)
                                     │
 CloudWatch ◄── YACE / cloudwatch_exporter (métricas AWS → Prometheus)
                                     ▼
                Prometheus / Amazon Managed Service for Prometheus ──► Grafana (Amazon Managed Grafana)
                                     └──► Alertmanager (S60D4)
```

Dos enfoques compatibles:

| Enfoque | Ventajas | Inconvenientes |
|---|---|---|
| **Nativo de AWS** (CloudWatch + alarmas + SNS) | Sin infraestructura adicional; integrado | Paneles y alertas separados del resto de la plataforma; coste por métricas/alarmas/logs |
| **Integrado en Prometheus/Grafana** (exporters + YACE/cloudwatch_exporter) | Una sola plataforma de observabilidad (S60) para nube, Kubernetes y servidores | Mantener exporters; coste de las llamadas a la API de CloudWatch |

En la práctica se combinan: métricas de AWS y del motor en Prometheus/Grafana, más los eventos del servicio (EventBridge) enrutados a las mismas guardias.

### 3.2 Alarmas de CloudWatch

| Elemento | Descripción |
|---|---|
| Métrica y estadística | Por ejemplo, `FreeStorageSpace` mínimo |
| Umbral y periodos | "Por debajo de X durante N de M periodos" (evita falsos positivos) |
| Tratamiento de datos ausentes | `missing`, `breaching`, `notBreaching`, `ignore` (importante para métricas que dejan de llegar) |
| Acciones | SNS (notificaciones), Auto Scaling, Systems Manager |
| Detección de anomalías | Bandas esperadas aprendidas de la historia |
| Alarmas compuestas | Combinación lógica de alarmas (reducir ruido) |

### 3.3 Eventos con EventBridge

Los eventos de RDS (por ejemplo, *failover started/completed*, *DB instance restarted*, *low storage*, *backup completed*, *maintenance scheduled*, *read replica error*) pueden enrutarse con reglas de EventBridge a SNS, colas, funciones Lambda o sistemas de incidencias, y anotarse en Grafana (S60D3) para correlacionarlos con las métricas.

---

## 4. Funcionamiento interno

### 4.1 Memoria en RDS PostgreSQL: interpretar `FreeableMemory`

- `FreeableMemory` incluye memoria libre más cachés que el sistema puede liberar; una caída progresiva no siempre es un problema.
- Combinarla con `SwapUsage`, el número de conexiones (memoria por backend) y `work_mem` (S39D3).
- En Aurora, `shared_buffers` ocupa gran parte de la memoria por diseño (S61D2): `FreeableMemory` baja es normal.

### 4.2 E/S y almacenamiento en RDS

- Comparar `ReadIOPS + WriteIOPS` y el rendimiento con lo **aprovisionado** (gp3/io1/io2) y con los **límites de la clase de instancia** (las instancias tienen un máximo de E/S hacia EBS; algunas usan créditos de ráfaga: `EBSIOBalance%`, `EBSByteBalance%`).
- `DiskQueueDepth` y latencias crecientes indican saturación.
- `FreeStorageSpace` con `predict_linear` (o la detección de anomalías) para anticipar llenados; el autoescalado de almacenamiento ayuda, pero tiene un máximo y pausas entre ampliaciones.

### 4.3 Logs del motor en CloudWatch Logs

- Se configuran los parámetros de log de PostgreSQL en el parameter group (`log_min_duration_statement`, `log_lock_waits`, `log_temp_files`, `log_autovacuum_min_duration`, `auto_explain`, pgAudit, S60D5) y se activa la **exportación** a CloudWatch Logs.
- **CloudWatch Logs Insights** permite consultas sobre los logs (filtrar errores, extraer duraciones, agregar).
- Los **filtros de métricas** convierten patrones de logs en métricas para alarmas (por ejemplo, número de `deadlock detected`).
- También pueden enviarse a otros sistemas (Loki, OpenSearch, SIEM) mediante suscripciones.
- Retención y coste: definir la retención del grupo de logs; los logs detallados (`log_statement = all`) son caros y sensibles.

### 4.4 Performance Insights / Database Insights

| Función | Uso |
|---|---|
| Gráfico de carga (AAS) por esperas | Ver qué tipo de espera domina en cada momento |
| Top SQL (normalizado), top esperas, usuarios, hosts, bases de datos | Identificar qué consultas y clientes generan la carga |
| Métricas del motor (contadores de `pg_stat_*`) | Contexto adicional |
| Análisis de periodos / informes de rendimiento | Comparar un periodo problemático con uno normal |
| Vista de flota (Database Insights) | Varias instancias a la vez |

Requiere `pg_stat_statements` en PostgreSQL para estadísticas por consulta. En **RDS for Oracle**, Performance Insights no sustituye la licencia del **Diagnostics Pack** para usar AWR/ASH directamente.

---

## 5. Conceptos técnicos importantes

### 5.1 Alarmas mínimas para una instancia de producción

| Alarma | Condición orientativa | Severidad |
|---|---|---|
| Almacenamiento libre bajo | `FreeStorageSpace` < 15 % del asignado (o previsión de llenado < 1 día) | Crítica |
| WAL retenido | `TransactionLogsDiskUsage` u `OldestReplicationSlotLag` creciendo / sobre umbral | Crítica |
| CPU sostenida | `CPUUtilization` > 85 % durante 15 min | Aviso |
| Créditos de CPU agotándose (`db.t*`) | `CPUCreditBalance` cerca de 0 | Aviso |
| Memoria / swap | `FreeableMemory` muy baja y `SwapUsage` creciente | Aviso |
| Conexiones | `DatabaseConnections` > 80 % de `max_connections` | Aviso |
| Lag de réplicas | `ReplicaLag` / `AuroraReplicaLag` sobre umbral | Aviso / crítica si es DR |
| Latencia de E/S | `ReadLatency`/`WriteLatency` sostenidas sobre lo normal | Aviso |
| Wraparound | `MaximumUsedTransactionIDs` > 1 000 millones | Crítica |
| Eventos | Failover, reinicio inesperado, error de réplica, fallo de backup | Según evento |
| Backups | Desfase del último instante restaurable / fallos en AWS Backup (S61D3) | Crítica |

### 5.2 Dimensionamiento y costes

- **Sobredimensionamiento**: CPU media baja, AAS muy inferior a vCPU, memoria sobrante → instancia más pequeña o Serverless v2.
- **Infradimensionamiento**: AAS cerca o por encima de vCPU, esperas de E/S, swap → instancia o almacenamiento mayores, o **optimización de consultas** (a menudo más eficaz y barato).
- **Aurora Standard**: `VolumeReadIOPs`/`VolumeWriteIOPs` traducidos a coste; consultas ineficientes = factura alta.
- Etiquetas de coste (`sistema`, `entorno`) y **AWS Cost Explorer** / informes de costes por base de datos; incluirlos en los informes (S54D4).

### 5.3 Monitorización de Oracle en RDS

| Fuente | Contenido |
|---|---|
| CloudWatch | Mismas métricas de instancia y almacenamiento |
| Enhanced Monitoring | Sistema operativo |
| Performance Insights | Carga y esperas (sin sustituir licencias de AWR/ASH) |
| Logs exportados | `alert`, `audit`, `listener`, `trace` |
| SQL / exporter | `V$` con un usuario de monitorización (S60D2) |
| OEM | Agente de OEM mediante option group (si se usa Enterprise Manager) |

### 5.4 Seguridad de la monitorización

- Permisos IAM de solo lectura para los exporters (`cloudwatch:GetMetricData`, `rds:Describe*`, `pi:GetResourceMetrics`...).
- Usuario de base de datos de monitorización con privilegios mínimos (`pg_monitor`).
- Los logs pueden contener datos sensibles: retención y acceso controlados (S60D5).
- Coste: las llamadas a la API de CloudWatch y la ingesta de logs tienen precio; ajustar intervalos y alcance.

---

## 6. Ejemplos ilustrativos

### 6.1 Alarmas esenciales con AWS CLI

```bash
SNS=arn:aws:sns:eu-west-1:123456789012:dba-criticas

aws cloudwatch put-metric-alarm --alarm-name pg-erp-prod-almacenamiento-bajo \
  --namespace AWS/RDS --metric-name FreeStorageSpace \
  --dimensions Name=DBInstanceIdentifier,Value=pg-erp-prod \
  --statistic Minimum --period 300 --evaluation-periods 2 \
  --threshold 75000000000 --comparison-operator LessThanThreshold \
  --treat-missing-data breaching \
  --alarm-actions "$SNS" --ok-actions "$SNS" \
  --alarm-description "Menos de 75 GB libres en pg-erp-prod. Runbook: RB-RDS-03"

aws cloudwatch put-metric-alarm --alarm-name pg-erp-prod-wal-retenido \
  --namespace AWS/RDS --metric-name TransactionLogsDiskUsage \
  --dimensions Name=DBInstanceIdentifier,Value=pg-erp-prod \
  --statistic Maximum --period 300 --evaluation-periods 3 \
  --threshold 50000000000 --comparison-operator GreaterThanThreshold \
  --alarm-actions "$SNS" \
  --alarm-description "WAL retenido > 50 GB (¿slot inactivo?). Runbook: RB-PG-11"

aws cloudwatch put-metric-alarm --alarm-name pg-erp-prod-wraparound \
  --namespace AWS/RDS --metric-name MaximumUsedTransactionIDs \
  --dimensions Name=DBInstanceIdentifier,Value=pg-erp-prod \
  --statistic Maximum --period 900 --evaluation-periods 1 \
  --threshold 1000000000 --comparison-operator GreaterThanThreshold \
  --alarm-actions "$SNS" \
  --alarm-description "XID cerca del límite de wraparound. Runbook: RB-PG-07"
```

**Qué representa:** las alarmas que protegen frente a los incidentes más graves de PostgreSQL en RDS (almacenamiento, WAL retenido, wraparound), con tratamiento de datos ausentes y referencia al runbook. En la práctica se definen con Terraform (semana 63) para todas las instancias.

### 6.2 Regla de EventBridge para eventos críticos de RDS

```json
{
  "source": ["aws.rds"],
  "detail-type": ["RDS DB Instance Event", "RDS DB Cluster Event"],
  "detail": {
    "EventCategories": ["failover", "failure", "low storage", "recovery", "notification"]
  }
}
```

```bash
aws events put-rule --name rds-eventos-criticos --event-pattern file://patron-rds.json
aws events put-targets --rule rds-eventos-criticos \
  --targets "Id"="sns-dba","Arn"="arn:aws:sns:eu-west-1:123456789012:dba-criticas"
```

**Qué representa:** los eventos del servicio (failovers, fallos, almacenamiento bajo) llegan a la guardia sin esperar a que una métrica cruce un umbral. Las categorías y la estructura del evento deben verificarse en la documentación vigente.

### 6.3 Consulta de logs con CloudWatch Logs Insights

```text
fields @timestamp, @message
| filter @logStream like /pg-erp-prod/
| filter @message like /duration: /
| parse @message /duration: (?<ms>[\d\.]+) ms/
| filter ms > 5000
| stats count(*) as consultas_lentas, max(ms) as max_ms by bin(15m)
| sort @timestamp desc
```

**Qué representa:** a partir de los logs de PostgreSQL exportados (con `log_min_duration_statement`), número de consultas de más de 5 s y duración máxima cada 15 minutos; útil para correlacionar con el gráfico de carga.

### 6.4 Métricas de CloudWatch en Prometheus con YACE

```yaml
# yace-config.yml (YACE — Yet Another CloudWatch Exporter)
apiVersion: v1alpha1
discovery:
  jobs:
    - type: AWS/RDS
      regions: [eu-west-1]
      searchTags:
        - key: entorno
          value: produccion
      period: 60
      length: 300
      metrics:
        - { name: CPUUtilization,           statistics: [Average] }
        - { name: FreeStorageSpace,         statistics: [Minimum] }
        - { name: FreeableMemory,           statistics: [Minimum] }
        - { name: DatabaseConnections,      statistics: [Maximum] }
        - { name: ReplicaLag,               statistics: [Maximum] }
        - { name: TransactionLogsDiskUsage, statistics: [Maximum] }
        - { name: ReadLatency,              statistics: [Average] }
        - { name: WriteLatency,             statistics: [Average] }
```

**Qué representa:** las métricas de AWS de las instancias etiquetadas como producción se publican en Prometheus (con las etiquetas de AWS como etiquetas de métricas), de modo que los paneles de Grafana y las alertas de Alertmanager (S60) cubren también las bases de datos gestionadas. Las métricas internas del motor se completan con postgres_exporter conectado a la instancia (con un usuario `pg_monitor` y TLS). El formato de configuración depende de la versión de YACE.

### 6.5 Diagnóstico de un pico de carga con Performance Insights (CLI)

```bash
aws pi get-resource-metrics --service-type RDS \
  --identifier db-ABCDEFGHIJKLMNOPQRSTUVWXYZ \
  --start-time 2026-12-15T09:00:00Z --end-time 2026-12-15T10:00:00Z \
  --period-in-seconds 60 \
  --metric-queries '[{"Metric":"db.load.avg","GroupBy":{"Group":"db.wait_event","Limit":5}}]'

aws pi describe-dimension-keys --service-type RDS \
  --identifier db-ABCDEFGHIJKLMNOPQRSTUVWXYZ \
  --start-time 2026-12-15T09:20:00Z --end-time 2026-12-15T09:40:00Z \
  --metric db.load.avg --group-by '{"Group":"db.sql_tokenized","Limit":10}'
```

**Qué representa:** en el periodo del incidente, qué esperas dominaban la carga y qué 10 consultas normalizadas la generaban: el punto de partida del análisis de rendimiento (S39), sin acceso al servidor. El identificador es el `DbiResourceId` de la instancia. La disponibilidad de la API puede cambiar con la integración en Database Insights.

---

## 7. Monitorización de PostgreSQL y Oracle en AWS

| Aspecto | RDS/Aurora PostgreSQL | RDS for Oracle |
|---|---|---|
| Métricas del servicio | CloudWatch (incl. `MaximumUsedTransactionIDs`, `OldestReplicationSlotLag`, métricas de Aurora) | CloudWatch |
| Carga y esperas | Performance/Database Insights + `pg_stat_statements` | Performance Insights (AWR/ASH con licencia aparte) |
| Logs | `postgresql`, `upgrade` | `alert`, `audit`, `listener`, `trace` |
| Métricas internas | postgres_exporter (`pg_monitor`) | Exporter de Oracle (usuario de monitorización) |
| Herramientas del fabricante | — | OEM (option group) |

---

## 8. Enfoque profesional DBA

- **Combinar fuentes**: CloudWatch (servicio), Enhanced Monitoring (SO), Performance/Database Insights (carga y SQL), logs del motor, eventos, métricas internas por SQL.
- **Definir alarmas mínimas** para almacenamiento, WAL retenido, wraparound, CPU/créditos, memoria, conexiones, lag, latencia, eventos y backups, con runbooks.
- **Integrar** con la plataforma de observabilidad común (Prometheus, Grafana, Alertmanager) y enrutar a las mismas guardias.
- **Usar la carga (AAS) y las esperas** para diagnosticar rendimiento; `pg_stat_statements` activado.
- **Dimensionar y controlar costes** con datos (incluida la E/S de Aurora).
- **Gestionar la monitorización como código** (Terraform) y revisar periódicamente su utilidad.

---

## 9. Consideraciones técnicas

- **CloudWatch** tiene granularidad de minutos para las métricas del servicio; Enhanced Monitoring ofrece segundos para el SO.
- **`FreeableMemory`** no equivale a memoria libre real; en Aurora es baja por diseño.
- **Las métricas de E/S** deben compararse con los límites del almacenamiento **y** de la clase de instancia.
- **El tratamiento de datos ausentes** en las alarmas determina si una métrica que deja de llegar alerta o no.
- **Performance Insights** está evolucionando hacia CloudWatch Database Insights: funciones y precios pueden cambiar.
- **La exportación de logs y las llamadas a la API** tienen coste.
- **Los logs detallados** pueden contener datos sensibles.

---

## 10. Resumen conceptual

- Monitorización en AWS: **CloudWatch metrics**, **Enhanced Monitoring**, **Performance Insights / Database Insights** (carga **AAS** por esperas y SQL), **CloudWatch Logs** (logs del motor, Logs Insights, filtros de métricas), **eventos** (EventBridge), recomendaciones y métricas internas por **SQL/exporters**.
- Métricas clave: almacenamiento y **WAL retenido**, **wraparound**, CPU/créditos, memoria/swap, E/S y latencia frente a lo aprovisionado, conexiones, **lag**, métricas propias de Aurora.
- **Alarmas** con umbrales, periodos, datos ausentes y runbooks; **EventBridge** para eventos del servicio.
- **Integración** con Prometheus (YACE/cloudwatch_exporter, postgres_exporter), Grafana y Alertmanager (S60).
- **Dimensionamiento y costes** basados en datos; Oracle: licencias de AWR/ASH aparte.

---

## 11. Referencias y documentación

- [Amazon RDS — Monitoring metrics in an Amazon RDS instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Monitoring.html)
- [Amazon RDS — CloudWatch metrics for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-metrics.html)
- [Amazon RDS — Enhanced Monitoring](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Monitoring.OS.html)
- [Amazon RDS — Performance Insights](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.html)
- [Amazon CloudWatch — Database Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html)
- [Amazon RDS — Publishing PostgreSQL logs to CloudWatch Logs](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Concepts.PostgreSQL.html)
- [Amazon RDS — Event categories and messages (EventBridge)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Events.Messages.html)
- [Amazon Aurora — Monitoring metrics](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.AuroraMonitoring.Metrics.html)
- [YACE — Yet Another CloudWatch Exporter](https://github.com/prometheus-community/yet-another-cloudwatch-exporter)

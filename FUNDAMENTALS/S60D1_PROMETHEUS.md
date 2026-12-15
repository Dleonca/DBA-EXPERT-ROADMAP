# Semana 60 · Día 1 — Contenedores, orquestación y monitoreo: Prometheus

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Prometheus: modelo de métricas, recolección, PromQL y reglas aplicados a bases de datos
> **Tecnologías:** Prometheus 2.x/3.x, Prometheus Operator / kube-prometheus-stack, almacenamiento a largo plazo (Thanos, Grafana Mimir, VictoriaMetrics). Algunas opciones y comportamientos cambian entre la versión 2 y la 3.

---

## 1. Introducción

### 1.1 Definición

**Prometheus** es un sistema de **monitorización y alertas** de código abierto (proyecto graduado de la CNCF) que **recoge métricas** numéricas de los sistemas a intervalos regulares, las almacena como **series temporales** en su propia base de datos (TSDB), permite consultarlas con el lenguaje **PromQL** y evalúa **reglas** para precalcular datos y generar **alertas** (que gestiona Alertmanager, día 4).

### 1.2 Propósito

Para el DBA, Prometheus es la base de la **observabilidad cuantitativa** de la plataforma de bases de datos:

- **Estado actual**: ¿está arriba la instancia?, ¿cuál es el lag de replicación?, ¿cuántas conexiones hay?
- **Tendencias**: crecimiento del almacenamiento, evolución de la carga, degradación de tiempos.
- **Alertas** basadas en síntomas y en predicciones (por ejemplo, "el disco se llenará en 4 horas").
- **Correlación** entre la base de datos, el sistema operativo, Kubernetes y las aplicaciones.
- **Planificación de capacidad** (S39D1) con datos históricos.

### 1.3 Importancia y contexto

Las semanas anteriores construyeron la plataforma (contenedores, Kubernetes, operadores); esta semana la hace **observable**: Prometheus (hoy), exporters (día 2), Grafana (día 3), Alertmanager (día 4) y logs centralizados (día 5). Prometheus es el estándar de facto en entornos de Kubernetes y cada vez más en infraestructuras tradicionales, y los operadores de PostgreSQL (S59) exponen sus métricas en su formato.

---

## 2. Fundamentos y conceptos

### 2.1 Modelo de datos

Una **serie temporal** se identifica por un **nombre de métrica** y un conjunto de **etiquetas** (*labels*):

```text
pg_stat_database_xact_commit{cluster="pg-erp", instance="pg-erp-1", datname="erp"}  →  (t1, 81234567), (t2, 81239012), ...
└────────── nombre ─────────┘└──────────────────── etiquetas ────────────────────┘      muestras (marca de tiempo, valor)
```

| Elemento | Descripción |
|---|---|
| Nombre de métrica | Qué se mide (convención: `<sistema>_<subsistema>_<medida>_<unidad>`, por ejemplo `node_filesystem_avail_bytes`) |
| Etiquetas | Dimensiones (instancia, clúster, base de datos, modo...) |
| Muestra | Valor `float64` con marca de tiempo (milisegundos) |

### 2.2 Tipos de métricas

| Tipo | Comportamiento | Ejemplo | Uso en PromQL |
|---|---|---|---|
| **Counter** | Solo crece (se reinicia a 0 al reiniciar el proceso) | Transacciones confirmadas, bloques leídos, segundos de CPU | `rate()`, `increase()` (nunca el valor bruto) |
| **Gauge** | Sube y baja | Conexiones activas, lag en bytes, espacio libre | Valor directo, `avg_over_time`, `predict_linear` |
| **Histogram** | Cuenta observaciones en **buckets** acumulativos (`_bucket{le="..."}`) + `_sum` + `_count` | Duración de consultas o peticiones | `histogram_quantile()` (agregable entre instancias) |
| **Summary** | Cuantiles calculados en el cliente + `_sum` + `_count` | Latencias | No agregable entre instancias |

Las versiones recientes incluyen **histogramas nativos** (buckets exponenciales en una sola serie), habilitables según la versión.

### 2.3 Modelo de recolección (*pull*)

```text
 Prometheus ──HTTP GET /metrics cada scrape_interval──► objetivo (exporter / aplicación)
                                                        responde en formato de exposición:
                                                        # HELP pg_up Whether the last scrape was able to connect
                                                        # TYPE pg_up gauge
                                                        pg_up 1
```

| Ventajas del modelo pull | Consideraciones |
|---|---|
| Prometheus controla la frecuencia y detecta objetivos caídos (`up == 0`) | Los objetivos deben ser alcanzables por la red desde Prometheus |
| Los objetivos no necesitan saber dónde está Prometheus | Trabajos cortos (scripts, backups) que terminan antes de ser consultados → **Pushgateway** o el *textfile collector* de node_exporter (día 2) |
| Fácil de probar (`curl /metrics`) | — |

Para cada objetivo, Prometheus genera métricas propias: **`up`** (1 si la consulta tuvo éxito), `scrape_duration_seconds`, `scrape_samples_scraped`.

### 2.4 Descubrimiento de objetivos

| Mecanismo | Uso |
|---|---|
| `static_configs` | Lista fija de objetivos (laboratorio, pocos servidores) |
| `file_sd_configs` | Archivos JSON/YAML generados por otra herramienta (por ejemplo, Ansible a partir del inventario, S56D2) |
| `kubernetes_sd_configs` | Pods, Services, Endpoints, nodos de Kubernetes |
| Descubrimiento en la nube | EC2, Azure, GCE, Consul, DNS... |
| **Prometheus Operator** | Objetos `ServiceMonitor` / `PodMonitor` (los operadores de bases de datos los crean, S59D2) |

El **relabeling** (`relabel_configs`) transforma los metadatos descubiertos en etiquetas (por ejemplo, convertir la etiqueta de Kubernetes `cnpg.io/cluster` en `cluster`) y filtra objetivos.

---

## 3. Arquitectura

### 3.1 Componentes del ecosistema

```text
                      ┌──────────────── Prometheus server ─────────────────┐
 Exporters / apps ◄───┤ Recolección (scrape) ─► TSDB local (retención días)  │
 (node, postgres,     │ Evaluación de reglas: recording + alerting          │──► Alertmanager (día 4)
  patroni, pgbouncer, │ API HTTP / PromQL                                   │       │
  cnpg, oracle...)    └───────────┬────────────────────────┬────────────────┘       ▼
                                  │ remote_write           │ consultas          Correo, chat, PagerDuty...
                                  ▼                        ▼
                     Almacenamiento a largo plazo    Grafana (día 3)
                     (Thanos, Mimir, VictoriaMetrics)
```

### 3.2 Almacenamiento

| Aspecto | Detalle |
|---|---|
| TSDB local | Bloques de 2 h compactados; WAL propio para la ingesta; muy eficiente (del orden de 1–2 bytes por muestra) |
| Retención | `--storage.tsdb.retention.time` (15 días por defecto) y/o `--storage.tsdb.retention.size` |
| Alta disponibilidad | Dos instancias idénticas recogiendo lo mismo (sin replicación entre ellas); deduplicación en la capa de consulta |
| Largo plazo | `remote_write` a Thanos/Mimir/VictoriaMetrics/Cortex (retención de meses o años, consulta global, deduplicación) |

Para planificación de capacidad de bases de datos (tendencias de meses), la retención local por defecto es insuficiente: se necesita almacenamiento a largo plazo o *downsampling*.

### 3.3 Cardinalidad

La **cardinalidad** es el número de series temporales distintas. Cada combinación de valores de etiquetas es una serie nueva:

| Etiqueta | Cardinalidad | Riesgo |
|---|---|---|
| `instance`, `cluster`, `datname` | Baja/media | Adecuada |
| `relname` (tabla) en bases de datos con miles de tablas | Alta | Puede multiplicar las series por miles |
| `queryid` de `pg_stat_statements` | Muy alta y cambiante | Riesgo de explosión de series; limitar a las N principales |
| Texto de consultas, usuario de aplicación por sesión, PID | Ilimitada | **Nunca** como etiqueta |

Una cardinalidad excesiva consume memoria, ralentiza las consultas y puede tumbar Prometheus.

### 3.4 Prometheus en Kubernetes

El **Prometheus Operator** (y el paquete **kube-prometheus-stack**) gestiona Prometheus, Alertmanager y Grafana declarativamente:

| CRD | Función |
|---|---|
| `Prometheus` | Instancia de Prometheus (réplicas, retención, almacenamiento, selectores de monitores y reglas) |
| `ServiceMonitor` / `PodMonitor` | Qué Services/Pods recoger y cómo |
| `PrometheusRule` | Reglas de registro y de alerta |
| `Alertmanager` / `AlertmanagerConfig` | Alertmanager y su configuración por namespace |

---

## 4. Funcionamiento interno

### 4.1 PromQL esencial

| Expresión | Significado |
|---|---|
| `pg_up` | Vector instantáneo: valor actual de cada serie |
| `pg_up{cluster="pg-erp"}` | Filtrado por etiqueta (`=`, `!=`, `=~` regex, `!~`) |
| `rate(pg_stat_database_xact_commit[5m])` | Tasa por segundo de un counter en los últimos 5 minutos (gestiona reinicios del contador) |
| `increase(pg_stat_database_deadlocks[1h])` | Incremento en la última hora |
| `sum by (cluster) (rate(...[5m]))` | Agregación por etiquetas (`sum`, `avg`, `max`, `min`, `count`, `topk`) |
| `max_over_time(x[1h])` | Agregación en el tiempo de un gauge |
| `predict_linear(node_filesystem_avail_bytes[6h], 4*3600)` | Valor previsto dentro de 4 h según la tendencia de las últimas 6 h |
| `histogram_quantile(0.95, sum by (le) (rate(x_bucket[5m])))` | Percentil 95 a partir de un histograma |
| `x offset 1w` | Valor de hace una semana (comparación) |
| `absent(pg_up{cluster="pg-erp"})` | Devuelve 1 si la serie **no existe** (detectar que dejaron de llegar datos) |
| `a / on (instance) b`, `group_left` | Operaciones entre vectores con correspondencia de etiquetas |

### 4.2 Reglas de registro (*recording rules*)

Precalculan expresiones costosas o muy usadas y las guardan como nuevas series:

```yaml
groups:
  - name: postgresql.registro
    interval: 30s
    rules:
      - record: cluster:pg_xact_commit:rate5m
        expr: sum by (cluster) (rate(pg_stat_database_xact_commit[5m]))
```

Convención de nombres: `nivel:métrica:operaciones`. Aceleran los paneles (día 3) y simplifican las alertas.

### 4.3 Reglas de alerta

```yaml
- alert: PostgreSQLInstanciaCaida
  expr: pg_up == 0
  for: 2m
  labels: { severity: critical }
  annotations:
    summary: "PostgreSQL {{ $labels.instance }} no responde"
    runbook_url: "https://runbooks.interno.example.com/RB-PG-01"
```

| Estado de la alerta | Significado |
|---|---|
| `inactive` | Expresión sin resultados |
| `pending` | Hay resultados, pero aún no durante el tiempo `for` |
| `firing` | Condición sostenida: se envía a Alertmanager |

El diseño de alertas se trata en el día 4.

### 4.4 Intervalos y precisión

- `scrape_interval` típico: 15–60 s; `evaluation_interval` similar.
- El rango de `rate()` debe abarcar **al menos cuatro** intervalos de recolección para ser estable (con 15 s, `[1m]` como mínimo; habitualmente `[5m]`).
- Las métricas son **muestreadas**: un pico de 5 s entre dos recolecciones de 30 s puede no verse; para eventos se necesitan counters (que acumulan) o logs (día 5).
- Prometheus prioriza la **disponibilidad** sobre la exactitud absoluta: no es adecuado para facturación ni auditoría exacta.

---

## 5. Conceptos técnicos importantes

### 5.1 Métodos para elegir métricas

| Método | Para | Métricas |
|---|---|---|
| **USE** (Utilization, Saturation, Errors) | Recursos (CPU, memoria, disco, red, conexiones) | Uso de CPU, cola de E/S, espacio, conexiones/max_connections, errores |
| **RED** (Rate, Errors, Duration) | Servicios (peticiones) | Transacciones/s, errores/rollbacks/s, latencia de consultas |
| **Cuatro señales doradas** (Google SRE) | Servicios | Latencia, tráfico, errores, saturación |

Para una base de datos se combinan: USE para el servidor y los recursos internos (conexiones, WAL, espacio), RED para la carga de trabajo (transacciones, errores, duración de consultas).

### 5.2 Métricas clave de una plataforma PostgreSQL

| Área | Métricas (nombres orientativos según exporter) |
|---|---|
| Disponibilidad | `up`, `pg_up`, rol (primario/réplica) |
| Carga | `rate(pg_stat_database_xact_commit[5m])`, `xact_rollback`, `tup_*` |
| Caché | Proporción `blks_hit / (blks_hit + blks_read)` |
| Conexiones | Conexiones por estado frente a `max_connections` |
| Replicación | Lag en bytes y segundos, estado de las réplicas, slots y WAL retenido |
| Archivado | Fallos de `pg_stat_archiver`, antigüedad del último WAL archivado |
| Mantenimiento | Edad de `datfrozenxid` (riesgo de *wraparound*), tuplas muertas, último autovacuum |
| Bloqueos | Bloqueos en espera, deadlocks |
| Almacenamiento | Espacio libre de datos y WAL, `predict_linear` |
| Backups | Antigüedad del último backup correcto (exporter de pgBackRest, métricas del operador) |
| Sistema | CPU, memoria, E/S, red (node_exporter) |

### 5.3 Monitorizar al monitor

- Prometheus expone sus propias métricas (`prometheus_tsdb_head_series`, fallos de reglas, duración de recolecciones).
- **Alerta "dead man's switch"**: una alerta que **siempre** está activa (`vector(1)`) y que un sistema externo espera recibir; si deja de llegar, el pipeline de alertas está roto (día 4).
- Alertar por `absent()` cuando un objetivo crítico desaparece del descubrimiento (no solo `up == 0`).

### 5.4 Seguridad

- El endpoint `/metrics` de los exporters puede revelar información (nombres de bases de datos, usuarios, consultas): restringir la red (NetworkPolicies, S58D3) y usar TLS/autenticación cuando sea posible.
- Los exporters de bases de datos usan **usuarios con privilegios mínimos** (por ejemplo, `pg_monitor` en PostgreSQL).
- La API de Prometheus permite consultar todo: protegerla tras autenticación (proxy) y restringir las APIs de administración.

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de Prometheus para servidores tradicionales

```yaml
# prometheus.yml
global:
  scrape_interval: 30s
  evaluation_interval: 30s
  external_labels: { region: eu-madrid, entorno: produccion }

rule_files:
  - /etc/prometheus/reglas/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager-1:9093", "alertmanager-2:9093"]

scrape_configs:
  - job_name: node
    file_sd_configs:
      - files: ["/etc/prometheus/objetivos/node_*.yml"]      # generados por Ansible desde el inventario

  - job_name: postgres
    file_sd_configs:
      - files: ["/etc/prometheus/objetivos/postgres_*.yml"]
    relabel_configs:
      - source_labels: [__address__]
        regex: "([^:]+):.*"
        target_label: host

  - job_name: patroni
    metrics_path: /metrics
    scheme: https
    tls_config: { ca_file: /etc/prometheus/ca.pem }
    file_sd_configs:
      - files: ["/etc/prometheus/objetivos/patroni_*.yml"]
```

```yaml
# /etc/prometheus/objetivos/postgres_erp.yml (generado)
- targets: ["db01.example.com:9187", "db02.example.com:9187", "db03.example.com:9187"]
  labels: { cluster: pg-erp, tier: "0" }
```

**Qué representa:** recolección de métricas del sistema operativo, PostgreSQL y Patroni con objetivos generados desde el inventario (una sola fuente de verdad, S56D2), etiquetas de contexto (clúster, tier, región) y dos Alertmanager en alta disponibilidad.

### 6.2 ServiceMonitor / PodMonitor en Kubernetes

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: pg-erp
  namespace: bases-datos
  labels: { release: kube-prometheus-stack }     # para que la instancia de Prometheus lo seleccione
spec:
  selector:
    matchLabels: { cnpg.io/cluster: pg-erp }
  podMetricsEndpoints:
    - port: metrics
      interval: 30s
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_label_cnpg_io_cluster]
          targetLabel: cluster
        - sourceLabels: [__meta_kubernetes_pod_label_cnpg_io_instanceRole]
          targetLabel: role
```

**Qué representa:** con el Prometheus Operator, la recolección de los Pods de un clúster de base de datos se declara con un objeto (que CloudNativePG puede crear automáticamente con `enablePodMonitor`), y el *relabeling* convierte etiquetas de Kubernetes en etiquetas de métricas útiles (`cluster`, `role`).

### 6.3 Consultas PromQL para el DBA

```promql
# Transacciones por segundo por clúster
sum by (cluster) (rate(pg_stat_database_xact_commit{datname!~"template.*"}[5m]))

# Ratio de aciertos de caché por base de datos (últimos 10 minutos)
sum by (cluster, datname) (rate(pg_stat_database_blks_hit[10m]))
/
(sum by (cluster, datname) (rate(pg_stat_database_blks_hit[10m])) + sum by (cluster, datname) (rate(pg_stat_database_blks_read[10m])))

# Porcentaje de conexiones usadas
sum by (instance) (pg_stat_activity_count) / on (instance) pg_settings_max_connections

# Días hasta que se llene el sistema de archivos de datos, según la tendencia de 24 h
(node_filesystem_avail_bytes{mountpoint="/var/lib/pgsql"}
  / -deriv(node_filesystem_avail_bytes{mountpoint="/var/lib/pgsql"}[24h])) / 86400

# Comparación con la semana pasada
sum by (cluster) (rate(pg_stat_database_xact_commit[5m]))
/ sum by (cluster) (rate(pg_stat_database_xact_commit[5m] offset 1w))
```

**Qué representa:** las preguntas habituales del DBA expresadas en PromQL: carga, eficiencia de la caché, saturación de conexiones, previsión de llenado y comparación con un periodo anterior. Los nombres de las métricas dependen del exporter y su versión (día 2).

### 6.4 Reglas de registro para paneles y alertas

```yaml
groups:
  - name: postgresql.registro
    rules:
      - record: cluster_datname:pg_cache_hit_ratio:rate10m
        expr: |
          sum by (cluster, datname) (rate(pg_stat_database_blks_hit[10m]))
          / clamp_min(sum by (cluster, datname) (rate(pg_stat_database_blks_hit[10m]) + rate(pg_stat_database_blks_read[10m])), 1)
      - record: instance:pg_conexiones_uso:ratio
        expr: sum by (instance) (pg_stat_activity_count) / on (instance) pg_settings_max_connections
```

**Qué representa:** expresiones reutilizadas en varios paneles y alertas se calculan una vez; `clamp_min` evita divisiones por cero en bases de datos sin actividad.

---

## 7. Prometheus con PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Exporters | postgres_exporter, métricas integradas de operadores (CloudNativePG), pgbouncer_exporter, pgbackrest_exporter, métricas de Patroni | Oracle Database Observability Exporter (oficial), exporters de la comunidad |
| Fuentes internas | Vistas `pg_stat_*` | Vistas `V$`/`GV$` (cuidado con vistas que requieren Diagnostics Pack) |
| Métricas de HA | Patroni `/metrics`, estado del operador | Data Guard (`V$DATAGUARD_STATS`), RAC (`GV$`) |
| Alternativa propietaria | — | Oracle Enterprise Manager (con sus propias licencias) |

---

## 8. Enfoque profesional DBA

- **Instrumentar toda la plataforma**: sistema operativo, bases de datos, poolers, gestores de HA, backups.
- **Etiquetar con contexto** (clúster, rol, entorno, tier) y **controlar la cardinalidad**.
- **Dominar PromQL**: `rate` para counters, agregaciones por etiquetas, `predict_linear`, `absent`, `offset`.
- **Reglas de registro** para lo costoso y lo reutilizado.
- **Retención a largo plazo** para planificación de capacidad.
- **Monitorizar el propio sistema de monitorización** (dead man's switch, `absent`).
- **Proteger** los endpoints y usar usuarios de monitorización con privilegios mínimos.

---

## 9. Consideraciones técnicas

- **Los counters se reinician**: usar siempre `rate`/`increase`.
- **El rango de `rate`** debe cubrir varios intervalos de recolección.
- **Las muestras** pueden no capturar picos breves.
- **La cardinalidad** es el principal riesgo de rendimiento.
- **La retención local** por defecto (15 días) no sirve para tendencias largas.
- **Los nombres de métricas** dependen del exporter y de su versión.
- **Prometheus 3** cambia algunos comportamientos por defecto respecto a la versión 2 (revisar notas de migración).

---

## 10. Resumen conceptual

- **Prometheus** recoge **métricas** por **pull** (`/metrics`), las guarda como **series temporales** (nombre + etiquetas) en su **TSDB** y las consulta con **PromQL**.
- Tipos: **counter** (con `rate`), **gauge**, **histogram** (`histogram_quantile`), **summary**.
- **Descubrimiento**: estático, archivos, Kubernetes (**ServiceMonitor/PodMonitor**), nube; **relabeling** para etiquetas útiles.
- **Reglas**: de registro (precálculo) y de alerta (`for`, etiquetas, anotaciones con runbook) hacia **Alertmanager**.
- Diseño: métodos **USE/RED**, control de **cardinalidad**, **largo plazo** (Thanos/Mimir/VictoriaMetrics), monitorizar al monitor.
- Para bases de datos: disponibilidad, carga, caché, conexiones, replicación, archivado, mantenimiento, almacenamiento y backups.

---

## 11. Referencias y documentación

- [Prometheus — Documentación](https://prometheus.io/docs/introduction/overview/)
- [Prometheus — Data model y metric types](https://prometheus.io/docs/concepts/data_model/)
- [Prometheus — Querying basics (PromQL)](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus — Recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Prometheus — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Prometheus — Storage](https://prometheus.io/docs/prometheus/latest/storage/)
- [Prometheus — Naming best practices](https://prometheus.io/docs/practices/naming/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [Google SRE Book — Monitoring Distributed Systems (cuatro señales doradas)](https://sre.google/sre-book/monitoring-distributed-systems/)

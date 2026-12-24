# Semana 60 · Día 2 — Contenedores, orquestación y monitoreo: Exporters

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Exporters de Prometheus para el sistema operativo, PostgreSQL, su ecosistema y Oracle Database
> **Tecnologías:** node_exporter, postgres_exporter (Prometheus Community), pgbouncer_exporter, pgbackrest_exporter, métricas de Patroni y CloudNativePG, Oracle Database Observability Exporter, sql_exporter, blackbox_exporter. Nombres de métricas, opciones y colectores varían entre versiones.

---

## 1. Introducción

### 1.1 Definición

Un **exporter** es un proceso que **obtiene métricas** de un sistema que no las expone en formato Prometheus (el sistema operativo, una base de datos, un pooler) y las **publica** en un endpoint HTTP (`/metrics`) con el formato de exposición de Prometheus. En cada recolección, el exporter consulta el sistema (por ejemplo, ejecuta consultas sobre `pg_stat_*` o `V$`), traduce los resultados a métricas con etiquetas y los devuelve.

### 1.2 Propósito

- Hacer **observables** sistemas sin instrumentación nativa para Prometheus.
- Estandarizar la recolección de métricas de bases de datos en toda la plataforma.
- Permitir **métricas personalizadas** a partir de consultas SQL específicas de la organización (por ejemplo, antigüedad del último proceso de negocio, colas de trabajo).

### 1.3 Importancia y contexto

Prometheus (día 1) solo sabe recoger métricas de endpoints HTTP; los **exporters** son el puente con PostgreSQL, Oracle, el sistema operativo y las herramientas de HA y backup. Elegir, desplegar y configurar correctamente los exporters determina **qué puede verse** en Grafana (día 3) y **sobre qué se puede alertar** (día 4). Mal configurados, pueden además **cargar** la base de datos o exponer información sensible.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de integración

| Tipo | Ejemplo |
|---|---|
| **Exporter independiente** que consulta el sistema | postgres_exporter, oracledb exporter, node_exporter |
| **Métricas nativas** del componente | Patroni (`/metrics` en su API REST), etcd, PgBouncer (no nativo: requiere exporter), CloudNativePG (exporter integrado en el instance manager), Prometheus, Kubernetes |
| **Textfile collector** de node_exporter | Scripts (por ejemplo, de backup) escriben métricas en un archivo `.prom` que node_exporter publica |
| **Pushgateway** | Trabajos efímeros envían métricas (usar con moderación) |
| **Exporter genérico SQL** | sql_exporter / query-exporter: métricas definidas por consultas SQL para cualquier base de datos |
| **blackbox_exporter** | Comprobaciones "desde fuera" (TCP, HTTP, ICMP) |

### 2.2 Exporters de la plataforma de bases de datos

| Componente | Exporter / fuente | Puerto habitual |
|---|---|---|
| Sistema operativo | **node_exporter** | 9100 |
| PostgreSQL | **postgres_exporter** (o integrado en el operador) | 9187 |
| PgBouncer | **pgbouncer_exporter** | 9127 |
| pgBackRest | **pgbackrest_exporter** (comunidad) | 9854 |
| Patroni | `/metrics` en la API REST | 8008 |
| etcd | Métricas nativas | 2379 / 2381 |
| HAProxy | Endpoint Prometheus nativo (`http-request use-service prometheus-exporter`) | Configurable |
| Oracle Database | **Oracle Database Observability Exporter** (oficial) o exporters de la comunidad | 9161 |
| Comprobaciones externas | **blackbox_exporter** | 9115 |

(Los puertos son los habituales por convención; se pueden cambiar.)

### 2.3 Diseño de un exporter de base de datos

| Aspecto | Buenas prácticas |
|---|---|
| **Usuario** | Dedicado, con privilegios mínimos (PostgreSQL: rol `pg_monitor`; Oracle: privilegios `SELECT` concretos sobre vistas `V$`/`DBA_`) |
| **Conexión** | Pocas conexiones persistentes; `application_name`/`MODULE` identificables (S53D4) |
| **Coste de las consultas** | Consultas ligeras; las costosas (tamaños de todas las tablas, *bloat*) con menor frecuencia o caché |
| **Tiempo máximo** | `statement_timeout` / tiempo máximo de recolección menor que el intervalo |
| **Cardinalidad** | Limitar métricas por tabla, por consulta (`pg_stat_statements`), por usuario |
| **Errores** | Métrica de éxito (`pg_up`, `*_scrape_error`) para distinguir "base de datos caída" de "exporter caído" |
| **Ubicación** | Cerca de la base de datos (mismo host o sidecar) para medir la base de datos, no la red |

---

## 3. Arquitectura

### 3.1 Despliegue en servidores tradicionales

```text
 Servidor db01
 ├── PostgreSQL :5432 ◄── postgres_exporter :9187 (usuario prometheus, pg_monitor, socket local)
 ├── Patroni :8008/metrics
 ├── PgBouncer :6432 ◄── pgbouncer_exporter :9127
 ├── node_exporter :9100  (+ textfile collector: /var/lib/node_exporter/textfile/*.prom)
 └── pgbackrest_exporter :9854 (o métricas de backup en textfile)
          ▲
          └── Prometheus recoge todos los puertos (cortafuegos: solo desde Prometheus)
```

Los exporters se instalan y configuran con Ansible (rol `monitorizacion`, S56D5) como servicios systemd.

### 3.2 Despliegue en Kubernetes

| Patrón | Uso |
|---|---|
| **Exporter integrado** en el Pod de la base de datos (CloudNativePG) | Métricas por instancia sin despliegues adicionales |
| **Sidecar** postgres_exporter en el Pod | Operadores basados en Patroni (Zalando/PGO pueden añadirlo) |
| **Deployment separado** que se conecta por Service | Bases de datos externas o servicios gestionados |
| **DaemonSet** node_exporter | Métricas de los nodos (incluido en kube-prometheus-stack) |
| **kube-state-metrics** | Estado de objetos de Kubernetes (Pods, PVC, StatefulSets) |
| **Métricas del kubelet** | Uso de volúmenes (`kubelet_volume_stats_*`), contenedores (cAdvisor) |

### 3.3 Métricas de postgres_exporter (selección)

| Métrica (orientativa) | Origen | Uso |
|---|---|---|
| `pg_up` | Conexión correcta | Disponibilidad |
| `pg_stat_database_*` (`xact_commit`, `xact_rollback`, `blks_hit`, `blks_read`, `tup_*`, `deadlocks`, `temp_bytes`) | `pg_stat_database` | Carga, caché, errores, temporales |
| `pg_stat_activity_count{state=...}` | `pg_stat_activity` | Conexiones por estado |
| `pg_stat_activity_max_tx_duration` | `pg_stat_activity` | Transacciones largas |
| `pg_settings_*` | `pg_settings` | Parámetros (por ejemplo, `max_connections`) |
| `pg_stat_replication_*`, `pg_replication_lag_seconds` | `pg_stat_replication`, funciones de recuperación | Lag de replicación |
| `pg_replication_slots_*` | `pg_replication_slots` | Slots activos y WAL retenido |
| `pg_stat_archiver_*` | `pg_stat_archiver` | Archivado (fallos, último archivado) |
| `pg_database_size_bytes` | `pg_database_size()` | Crecimiento |
| `pg_stat_bgwriter_*` / `pg_stat_checkpointer_*` (PG 17) | Estadísticas de escritura | Checkpoints |
| `pg_stat_user_tables_*` | Por tabla (opcional, cardinalidad) | Tuplas muertas, autovacuum |
| `pg_stat_statements_*` | Extensión (opcional, limitada a las N principales) | Consultas más costosas |

Los nombres y la disponibilidad dependen de la versión del exporter, de los **colectores** habilitados y de la versión de PostgreSQL (por ejemplo, la reorganización de `pg_stat_bgwriter`/`pg_stat_checkpointer` en PostgreSQL 17).

---

## 4. Funcionamiento interno

### 4.1 Ciclo de una recolección

1. Prometheus hace `GET /metrics` al exporter.
2. El exporter ejecuta sus **colectores**: consultas SQL o llamadas al sistema.
3. Convierte los resultados en métricas (columnas numéricas → valores; columnas de texto → etiquetas).
4. Responde con todas las métricas; si una consulta falla, lo indica con métricas de error y el resto se publica igualmente.
5. Prometheus guarda las muestras con la marca de tiempo de la recolección.

Como cada recolección ejecuta consultas, **la frecuencia de Prometheus determina la carga** que el exporter genera en la base de datos.

### 4.2 Métricas personalizadas

| Mecanismo | Descripción |
|---|---|
| Consultas personalizadas del exporter | Archivo YAML con consultas y mapeo de columnas a métricas (en postgres_exporter, el mecanismo clásico `--extend.query-path` está **obsoleto** en versiones recientes; se recomienda sql_exporter o las consultas personalizadas del operador) |
| Consultas personalizadas de CloudNativePG | ConfigMaps/Secrets con consultas referenciados desde `spec.monitoring.customQueriesConfigMap` |
| **sql_exporter** | Exporter genérico con "colectores" SQL definidos en YAML, para cualquier base de datos con controlador |
| Textfile collector | Scripts que calculan métricas (por ejemplo, tras cada backup) y las escriben en un archivo |

### 4.3 Métricas de backups

La antigüedad del último backup correcto es una de las métricas más importantes (S52D1) y no la proporciona postgres_exporter:

| Fuente | Métrica |
|---|---|
| pgbackrest_exporter | Antigüedad y estado del último backup por stanza y tipo; estado del archivado |
| CloudNativePG | Métricas del último backup correcto/fallido y del primer punto recuperable |
| Textfile collector desde el script de backup (S53) | Métrica propia (`dba_backup_ultimo_ok_timestamp_seconds{stanza=...}`) |
| Oracle | Consulta a `V$RMAN_BACKUP_JOB_DETAILS` en el exporter |

### 4.4 Oracle Database Observability Exporter

- Exporter oficial de Oracle (proyecto de código abierto) que se conecta con python-oracledb/Go y ejecuta consultas definidas en archivos de configuración (TOML/YAML según versión), con un conjunto de métricas por defecto (estado, sesiones, actividad, tablespaces, esperas) y métricas personalizadas.
- Se puede desplegar como contenedor o binario, junto a la base de datos o centralizado.
- **Licencias**: las consultas sobre vistas de AWR/ASH (`DBA_HIST_*`, `V$ACTIVE_SESSION_HISTORY`) requieren **Diagnostics Pack**; las métricas por defecto deben revisarse para no usar vistas con licencia que no se tenga (S54D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Impacto en la base de datos

| Riesgo | Mitigación |
|---|---|
| Consultas costosas en cada recolección (tamaños de miles de tablas, *bloat*) | Desactivar colectores pesados o recogerlos con menos frecuencia (otro *job* con mayor `scrape_interval`) |
| Muchas conexiones (varios Prometheus, varios exporters) | Un exporter por instancia; conexiones persistentes |
| Bloqueos | Las consultas de monitorización no deben tomar bloqueos fuertes; `lock_timeout` |
| `pg_stat_statements` con miles de consultas | Limitar a las N principales; no exponer el texto como etiqueta |
| Exporter que se cuelga | Tiempos máximos; métricas de duración de la recolección |

### 5.2 Seguridad

| Aspecto | Práctica |
|---|---|
| Credenciales | Archivo de entorno con permisos restrictivos, `.pgpass`, Secrets de Kubernetes montados como archivos (S58D5); nunca en la línea de comandos |
| Privilegios | `pg_monitor` (lectura de estadísticas y configuración), no superusuario |
| Exposición | `/metrics` accesible solo desde Prometheus (cortafuegos, NetworkPolicies); TLS y autenticación básica (soportadas por los exporters del ecosistema Prometheus mediante *web config*) |
| Datos sensibles | No exportar texto de consultas, valores de negocio ni datos personales como etiquetas |

### 5.3 Comprobaciones externas

El **blackbox_exporter** prueba desde fuera: ¿acepta conexiones TCP el puerto del Service `pg-erp-rw`?, ¿responde HTTPS la API de Patroni?, ¿resuelve el DNS? Complementa a los exporters internos: un exporter puede decir que la base de datos está bien mientras los clientes no pueden llegar a ella (red, balanceador, DNS).

### 5.4 Etiquetas de contexto

Las métricas del exporter llevan etiquetas propias (`datname`, `state`, `server`); el **contexto de plataforma** (clúster, rol, entorno, tier) se añade en Prometheus mediante `relabel_configs` o las etiquetas de los objetivos (día 1), no en cada consulta del exporter.

---

## 6. Ejemplos ilustrativos

### 6.1 Usuario de monitorización y postgres_exporter con systemd

```sql
CREATE ROLE prometheus WITH LOGIN;
GRANT pg_monitor TO prometheus;
ALTER ROLE prometheus SET statement_timeout = '10s';
ALTER ROLE prometheus SET lock_timeout = '1s';
ALTER ROLE prometheus CONNECTION LIMIT 5;
```

```ini
# /etc/systemd/system/postgres_exporter.service
[Unit]
Description=Prometheus PostgreSQL Exporter
After=network-online.target

[Service]
User=postgres_exporter
# DATA_SOURCE_NAME (sin contraseña: socket + peer). En systemd, los comentarios van en su propia línea
EnvironmentFile=/etc/default/postgres_exporter
ExecStart=/usr/local/bin/postgres_exporter \
  --web.listen-address=:9187 \
  --web.config.file=/etc/postgres_exporter/web.yml \
  --collector.stat_statements \
  --no-collector.stat_user_tables
Restart=on-failure
NoNewPrivileges=yes
ProtectSystem=strict

[Install]
WantedBy=multi-user.target
```

```text
# /etc/default/postgres_exporter (permisos 0600)
DATA_SOURCE_NAME="host=/var/run/postgresql user=prometheus dbname=postgres sslmode=disable application_name=postgres_exporter"
```

**Qué representa:** un usuario de monitorización con privilegios mínimos, tiempos máximos y límite de conexiones; el exporter se conecta por socket local sin contraseña (requiere una regla `peer`/`map` adecuada en `pg_hba.conf`), con TLS/autenticación en su endpoint, el colector de `pg_stat_statements` activado y el de estadísticas por tabla desactivado para controlar la cardinalidad. Los nombres de los colectores dependen de la versión del exporter.

### 6.2 Métrica de backup con el textfile collector

```bash
# Al final de backup_pg.sh (S53D2), tras un backup correcto
escribir_metrica_backup() {      # <stanza> <tipo>
  local dir=/var/lib/node_exporter/textfile tmp
  tmp=$(mktemp "$dir/.backup_$1.XXXXXX")
  cat > "$tmp" <<EOF
# HELP dba_backup_ultimo_ok_timestamp_seconds Marca de tiempo del último backup correcto
# TYPE dba_backup_ultimo_ok_timestamp_seconds gauge
dba_backup_ultimo_ok_timestamp_seconds{stanza="$1",tipo="$2"} $(date +%s)
EOF
  mv -f "$tmp" "$dir/backup_$1_$2.prom"      # escritura atómica (S53D3)
}
```

```promql
# Horas desde el último backup correcto (para paneles y alertas)
(time() - max by (stanza) (dba_backup_ultimo_ok_timestamp_seconds)) / 3600
```

**Qué representa:** un script que no es un servicio publica su resultado como métrica a través de node_exporter; la escritura atómica evita que node_exporter lea un archivo a medias. La alerta por backup antiguo (día 4) se basa en esta métrica.

### 6.3 Métrica personalizada con sql_exporter

```yaml
# collectors/negocio.collector.yml
collector_name: negocio_erp
metrics:
  - metric_name: erp_facturas_pendientes
    type: gauge
    help: "Facturas pendientes de procesar en la cola"
    values: [pendientes]
    query: |
      SELECT count(*) AS pendientes FROM erp.cola_facturacion WHERE estado = 'PENDIENTE'
  - metric_name: erp_ultimo_cierre_timestamp_seconds
    type: gauge
    help: "Marca de tiempo del último cierre diario correcto"
    values: [ts]
    query: |
      SELECT extract(epoch FROM max(fin)) AS ts FROM erp.cierres WHERE estado = 'OK'
```

**Qué representa:** métricas propias de la organización (colas, procesos batch) definidas por SQL, que permiten alertar sobre problemas funcionales que la base de datos por sí sola no revela. La consulta debe ser barata y tener índices adecuados.

### 6.4 Exporter de Oracle en contenedor

```bash
docker run -d --name oracledb-exporter \
  -p 127.0.0.1:9161:9161 \
  -e DB_USERNAME=prometheus \
  -e DB_PASSWORD_FILE=/run/secrets/ora_prom \
  -e DB_CONNECT_STRING="dbora01.example.com:1521/fact_ro" \
  -v "$PWD/secretos/ora_prom:/run/secrets/ora_prom:ro" \
  -v "$PWD/metricas-personalizadas.toml:/config/metricas.toml:ro" \
  -e CUSTOM_METRICS=/config/metricas.toml \
  container-registry.oracle.com/database/observability-exporter:<versión>
```

```sql
-- Usuario de monitorización en Oracle (privilegios mínimos; ajustar a las consultas usadas)
CREATE USER prometheus IDENTIFIED BY "...";
GRANT CREATE SESSION TO prometheus;
GRANT SELECT_CATALOG_ROLE TO prometheus;          -- o SELECT concreto sobre las vistas V$/DBA_ necesarias
```

**Qué representa:** el exporter oficial de Oracle conectado a un servicio de solo lectura con un usuario de monitorización y métricas personalizadas. Las variables de entorno, el formato del archivo de métricas y la etiqueta de la imagen dependen de la versión; las consultas por defecto deben revisarse frente a las licencias (Diagnostics Pack).

### 6.5 Comprobación externa con blackbox_exporter

```yaml
# blackbox.yml
modules:
  tcp_postgres:
    prober: tcp
    timeout: 5s
```

```yaml
# prometheus.yml (job)
- job_name: blackbox_pg
  metrics_path: /probe
  params: { module: [tcp_postgres] }
  static_configs:
    - targets: ["pg-erp-rw.bases-datos.svc:5432", "pgbouncer-erp.erp.svc:6432"]
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox-exporter.monitorizacion.svc:9115
```

**Qué representa:** Prometheus comprueba, desde el punto de vista de un cliente, que los puntos de entrada (Service del primario y PgBouncer) aceptan conexiones; `probe_success == 0` revela problemas de red, DNS o balanceo que los exporters internos no ven.

---

## 7. Exporters para PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Exporter principal | postgres_exporter / integrado en operadores | Oracle Database Observability Exporter |
| Usuario de monitorización | Rol `pg_monitor` | `SELECT_CATALOG_ROLE` o privilegios concretos |
| Métricas de HA | Patroni `/metrics`, lag y slots | `V$DATAGUARD_STATS`, `V$ARCHIVE_DEST_STATUS`, `GV$` en RAC |
| Backups | pgbackrest_exporter, operador, textfile | Consultas a `V$RMAN_*` |
| Pooler | pgbouncer_exporter | DRCP (`V$CPOOL_STATS`) |
| Licencias | Ninguna | Evitar vistas de Diagnostics/Tuning Pack sin licencia |

---

## 8. Enfoque profesional DBA

- **Cubrir todas las capas**: sistema, base de datos, pooler, HA, backups, comprobaciones externas, métricas de negocio.
- **Usuarios de monitorización** con privilegios mínimos, tiempos máximos y límite de conexiones.
- **Controlar el coste y la cardinalidad**: colectores pesados desactivados o menos frecuentes; `pg_stat_statements` limitado.
- **Métricas de backups** explícitas (exporter, operador o textfile).
- **Proteger los endpoints** y las credenciales.
- **Desplegar los exporters como código** (Ansible, sidecars, operadores) y versionarlos.
- **Revisar las licencias** en Oracle.

---

## 9. Consideraciones técnicas

- **Cada recolección ejecuta consultas** en la base de datos.
- **Los nombres de métricas y colectores** cambian entre versiones de los exporters y de PostgreSQL.
- **El mecanismo de consultas personalizadas** de postgres_exporter está obsoleto en versiones recientes.
- **`pg_up = 0`** puede deberse a la base de datos o a las credenciales/red del exporter.
- **El textfile collector** requiere escrituras atómicas.
- **Pushgateway** no es adecuado para métricas de servicios de larga duración.
- **Las métricas por tabla o por consulta** pueden disparar la cardinalidad.

---

## 10. Resumen conceptual

- Un **exporter** traduce el estado de un sistema a métricas Prometheus en `/metrics`.
- Plataforma PostgreSQL: **node_exporter**, **postgres_exporter** (o integrado en el operador), **pgbouncer_exporter**, **pgbackrest_exporter**, **Patroni `/metrics`**, etcd, HAProxy; **blackbox_exporter** para comprobaciones externas; **sql_exporter** y **textfile collector** para métricas propias.
- Oracle: **Oracle Database Observability Exporter**, con atención a las **licencias**.
- Buenas prácticas: **privilegios mínimos** (`pg_monitor`), **tiempos máximos**, **coste** y **cardinalidad** controlados, **seguridad** de endpoints, **métricas de backup** explícitas.

---

## 11. Referencias y documentación

- [Prometheus — Exporters and integrations](https://prometheus.io/docs/instrumenting/exporters/)
- [Prometheus — Writing exporters](https://prometheus.io/docs/instrumenting/writing_exporters/)
- [postgres_exporter (Prometheus Community)](https://github.com/prometheus-community/postgres_exporter)
- [node_exporter (textfile collector)](https://github.com/prometheus/node_exporter)
- [pgbouncer_exporter](https://github.com/prometheus-community/pgbouncer_exporter)
- [Patroni — REST API (/metrics)](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [CloudNativePG — Monitoring](https://cloudnative-pg.io/documentation/current/monitoring/)
- [Oracle Database Observability Exporter](https://github.com/oracle/oracle-db-appdev-monitoring)
- [blackbox_exporter](https://github.com/prometheus/blackbox_exporter)
- [PostgreSQL — Predefined Roles (pg_monitor)](https://www.postgresql.org/docs/current/predefined-roles.html)

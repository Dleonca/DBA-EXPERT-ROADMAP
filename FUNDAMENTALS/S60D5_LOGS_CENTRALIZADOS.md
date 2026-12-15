# Semana 60 · Día 5 — Contenedores, orquestación y monitoreo: Logs centralizados

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Centralización, análisis y alertas sobre logs de PostgreSQL, Oracle y su plataforma
> **Tecnologías:** Grafana Loki (LogQL), Grafana Alloy (sucesor de Promtail), Fluent Bit, Vector, Elasticsearch/OpenSearch, rsyslog/journald; PostgreSQL 15+ (`jsonlog`), pgAudit, pgBadger; Oracle Database 19c/23ai (ADR, alert log, auditoría unificada). Las herramientas de recolección evolucionan rápidamente.

---

## 1. Introducción

### 1.1 Definición

Los **logs centralizados** consisten en **recoger** los registros de eventos generados por todos los componentes de la plataforma (bases de datos, gestores de HA, poolers, herramientas de backup, sistema operativo, Kubernetes, scripts), **transportarlos** a un sistema común, **almacenarlos** con una retención definida y **permitir buscarlos, analizarlos, correlacionarlos y generar alertas** a partir de ellos.

### 1.2 Propósito

Las métricas (días 1–4) dicen **cuánto** y **cuándo**; los logs dicen **qué** y **por qué**:

- **Diagnóstico**: el mensaje exacto del error (`FATAL: too many connections`, `ORA-01555`), la consulta lenta, el bloqueo, el motivo de un failover.
- **Auditoría y seguridad**: conexiones, accesos fallidos, cambios de privilegios, sentencias auditadas (pgAudit, auditoría unificada de Oracle).
- **Análisis de rendimiento**: consultas lentas, esperas por bloqueos, checkpoints, autovacuum, archivos temporales.
- **Línea de tiempo** de incidentes (S52D5) a partir de logs de todos los componentes con relojes sincronizados.
- **Retención** de evidencias más allá de la vida de un Pod o servidor.

### 1.3 Importancia y contexto

En Kubernetes los logs de un Pod **desaparecen** con él; en un clúster de alta disponibilidad, la historia de un incidente está repartida entre varias instancias, Patroni, el operador, el pooler y el balanceador. Sin centralización, reconstruir qué pasó es lento o imposible. Esta lección completa la observabilidad (métricas + logs) y cierra el Mes 14; el día 6 del calendario la integra ("Observabilidad integral").

---

## 2. Fundamentos y conceptos

### 2.1 Pipeline de logs

```text
 Fuentes                        Recolección / agentes             Almacén e indexación          Consumo
 ─────────────────────────      ───────────────────────────       ─────────────────────         ─────────────────
 PostgreSQL (stderr/jsonlog)    Alloy / Promtail                   Loki (índice de etiquetas)    Grafana Explore,
 Patroni, operador, PgBouncer   Fluent Bit / Fluentd               Elasticsearch / OpenSearch    paneles, alertas,
 Oracle (alert log, listener,   Vector                             (índice de texto completo)    pgBadger, SIEM
   auditoría)                   rsyslog / journald reenvío         Servicios cloud / SIEM
 Sistema, Kubernetes, scripts   (análisis, etiquetas, filtrado,
                                 enmascarado de datos)
```

### 2.2 Modelos de almacenamiento

| Sistema | Modelo | Ventajas | Inconvenientes |
|---|---|---|---|
| **Loki** | Indexa solo **etiquetas** (pocas, de baja cardinalidad); el contenido se guarda comprimido y se filtra al consultar | Barato, sencillo, integrado con Grafana y con el modelo de etiquetas de Prometheus | Búsquedas de texto en rangos grandes más lentas; requiere buen diseño de etiquetas |
| **Elasticsearch / OpenSearch** | Índice invertido de **texto completo** y campos | Búsquedas y agregaciones potentes | Más recursos (almacenamiento, memoria), operación más compleja |
| **SIEM** (Splunk, Sentinel, etc.) | Análisis de seguridad, correlación | Detección de amenazas, cumplimiento | Coste por volumen |

Es habitual combinar: Loki/Elasticsearch para operación y un **SIEM** para auditoría y seguridad.

### 2.3 Logs estructurados

| Formato | Ejemplo | Análisis |
|---|---|---|
| Texto con prefijo | `2026-12-15 10:42:01.123 CET [48211] app_erp@erp app=erp-api LOG:  duration: 1532.4 ms ...` | Expresiones regulares |
| **CSV** (`csvlog`) | Campos separados | Columnas fijas |
| **JSON** (`jsonlog`, PostgreSQL 15+) | `{"timestamp":"...","user":"app_erp","dbname":"erp","pid":48211,"error_severity":"LOG","message":"duration: ..."}` | Directo, sin expresiones regulares frágiles |

Los logs estructurados (JSON) simplifican enormemente el análisis y el etiquetado en el pipeline.

---

## 3. Arquitectura

### 3.1 Logs de PostgreSQL: configuración

| Parámetro | Uso recomendado |
|---|---|
| `log_destination` | `stderr` (contenedores) o `jsonlog` con `logging_collector = on` (servidores); `csvlog` en versiones anteriores |
| `logging_collector` | `on` en servidores para escribir archivos rotados; en contenedores suele usarse stderr (recogido por el runtime) |
| `log_line_prefix` | Con texto: `'%m [%p] %q%u@%d app=%a client=%h '` (tiempo, PID, usuario, base de datos, aplicación, cliente) |
| `log_min_duration_statement` | Consultas lentas (por ejemplo, 500–1000 ms) |
| `log_lock_waits` | `on`: esperas de bloqueo superiores a `deadlock_timeout` |
| `log_temp_files` | `0` o un umbral: archivos temporales (falta de `work_mem`) |
| `log_checkpoints` | `on` (por defecto desde PG 15) |
| `log_autovacuum_min_duration` | Umbral para registrar ejecuciones de autovacuum (por defecto 10 min desde PG 15) |
| `log_connections` / `log_disconnections` | Según necesidades de auditoría (volumen) |
| `log_statement` | `ddl` para registrar cambios de esquema; `all` solo de forma puntual |
| `auto_explain` | Planes de ejecución de las consultas lentas (`auto_explain.log_min_duration`) |
| **pgAudit** | Auditoría detallada por clase de sentencia y objeto, con formato analizable |

### 3.2 Logs de Oracle

| Fuente | Ubicación / acceso |
|---|---|
| **Alert log** | ADR: `$ORACLE_BASE/diag/rdbms/<db>/<sid>/trace/alert_<SID>.log` (texto) y `.../alert/log.xml` (XML); consultable con `adrci` y `V$DIAG_ALERT_EXT` |
| **Archivos de traza** e incidentes | ADR (`trace/`, `incident/`) |
| **Listener log** | ADR del listener (`diag/tnslsnr/...`): conexiones, errores TNS |
| **Auditoría unificada** | Tabla `AUDSYS` (vista `UNIFIED_AUDIT_TRAIL`); exportable a syslog (parámetros `UNIFIED_AUDIT_SYSTEMLOG` en versiones recientes) |
| **Data Guard Broker** | `drc<SID>.log` en el directorio de traza |
| **Clusterware / ASM** (RAC) | ADR del Grid Infrastructure |

Los agentes de logs leen los archivos del ADR (preferiblemente el formato XML o el texto con un analizador de varias líneas), y la auditoría se envía al SIEM.

### 3.3 Logs en Kubernetes

- Los contenedores escriben en **stdout/stderr**; el runtime los guarda en archivos del nodo (`/var/log/pods/...`), con rotación por tamaño.
- Un **agente en cada nodo** (DaemonSet: Alloy, Fluent Bit, Vector) lee esos archivos, añade metadatos de Kubernetes (namespace, Pod, contenedor, etiquetas como `cnpg.io/cluster`) y los envía al almacén.
- `kubectl logs` solo muestra los logs del contenedor actual (y del anterior con `--previous`): tras eliminar un Pod, los logs solo existen en el sistema centralizado.
- Los operadores (CloudNativePG) emiten los logs de PostgreSQL en **JSON** por stdout, junto con los del instance manager.

### 3.4 Diseño de etiquetas (Loki)

| Etiqueta | Adecuada | Motivo |
|---|---|---|
| `cluster`, `namespace`, `instance`/`pod`, `container`, `entorno`, `app`/`componente` | Sí | Baja cardinalidad, filtrado principal |
| `level`/`severity` | Sí (pocos valores) | Filtrar errores |
| `user`, `dbname` | Con cautela | Cardinalidad media; mejor como campo extraído en la consulta |
| `pid`, `query`, `session_id`, `client_ip` | **No** | Cardinalidad ilimitada: degradan Loki; filtrar como contenido |

Mismo principio que la cardinalidad en Prometheus (día 1).

---

## 4. Funcionamiento interno

### 4.1 Recolección y procesamiento

El agente:

1. **Lee** (archivos con seguimiento de posición, journald, stdout de contenedores).
2. **Agrupa líneas múltiples** (por ejemplo, un `ERROR` seguido de `DETAIL`, `STATEMENT` en logs de texto; trazas de pila).
3. **Analiza** (JSON, expresiones regulares) y extrae campos.
4. **Etiqueta** (metadatos del host o de Kubernetes, nivel).
5. **Filtra y enmascara** (descartar ruido, ocultar datos sensibles).
6. **Envía** con reintentos y almacenamiento temporal (*buffer*) si el destino no está disponible.

### 4.2 Consultas LogQL (Loki)

| Consulta | Significado |
|---|---|
| `{cluster="pg-erp", container="postgres"}` | Todas las líneas del clúster |
| `{cluster="pg-erp"} \|= "FATAL"` | Filtrar por texto |
| `{cluster="pg-erp"} \| json \| error_severity=~"ERROR\|FATAL\|PANIC"` | Analizar JSON y filtrar por campo |
| `{cluster="pg-erp"} \| json \| message=~"duration: .*"` | Consultas lentas registradas |
| `sum by (instance) (count_over_time({cluster="pg-erp"} \|= "deadlock detected" [5m]))` | **Métrica derivada** de logs: deadlocks por instancia |
| `rate({container="pgbouncer"} \|= "no more connections allowed" [5m])` | Tasa de rechazos del pooler |

Las consultas que convierten logs en métricas permiten **alertar sobre logs** con reglas de Loki (*ruler*), enviadas a Alertmanager (día 4).

### 4.3 Retención y coste

| Tipo de log | Retención orientativa |
|---|---|
| Operación (errores, consultas lentas, HA) | Semanas a meses (diagnóstico, análisis de incidentes que empiezan días antes, S52D5) |
| Auditoría y seguridad | Según normativa (meses a años), en almacenamiento protegido e inmutable |
| Depuración detallada (`log_statement = all`) | Horas o días, solo cuando se activa |

El volumen de logs de bases de datos puede ser enorme (`log_connections` con miles de conexiones por segundo, `log_statement = all`): definir qué se registra es una decisión de coste y de rendimiento (escribir logs también consume E/S en el servidor).

### 4.4 Relojes y correlación

- **Sincronización horaria** (chrony/NTP) en todos los servidores y nodos (S53D4).
- Marcas de tiempo con **zona horaria** o en **UTC**.
- **Identificadores de correlación**: `application_name` con identificador de ejecución (S53D4), `MODULE`/`ACTION` en Oracle, identificadores de traza de las aplicaciones en `application_name` o comentarios SQL.

---

## 5. Conceptos técnicos importantes

### 5.1 Qué buscar en los logs de bases de datos

| Patrón | Indica |
|---|---|
| `FATAL: too many connections` / `remaining connection slots are reserved` | Saturación de conexiones (pooler, `max_connections`) |
| `FATAL: password authentication failed` (frecuente) | Credenciales erróneas o intento de acceso |
| `ERROR: deadlock detected` | Deadlocks (diseño de la aplicación) |
| `process ... still waiting for ... Lock` | Esperas de bloqueo (`log_lock_waits`) |
| `temporary file: path ... size` | Operaciones que exceden `work_mem` |
| `checkpoints are occurring too frequently` | `max_wal_size` insuficiente |
| `archive command failed` | Archivado fallando (S41, RB-PG-11) |
| `could not write ... No space left on device`, `PANIC` | Disco lleno / fallo grave |
| `database system was not properly shut down` | Recuperación tras caída |
| `server process (PID ...) was terminated by signal 9` | OOM killer |
| Patroni: `promoted self to leader`, `demoting self` | Failover / degradación |
| Oracle: `ORA-00600`, `ORA-07445` | Errores internos (incidentes ADR, soporte) |
| Oracle: `ORA-01555` | *Snapshot too old* (undo) |
| Oracle: `ORA-00257`, `ORA-19815` | Archivado / FRA llena (RB-ORA-08) |
| Oracle: `ORA-04031` | Memoria compartida insuficiente |
| Oracle: `TNS-12535`, `ORA-12170` | Tiempos de espera de red |

### 5.2 Análisis de rendimiento a partir de logs

- **pgBadger** analiza los logs de PostgreSQL y genera informes HTML: consultas más lentas y frecuentes, esperas por bloqueos, temporales, checkpoints, autovacuum, conexiones, errores. Requiere un `log_line_prefix` compatible o `jsonlog`/`csvlog`.
- `auto_explain` añade los **planes** de las consultas lentas para su análisis.
- Complementa a `pg_stat_statements` (agregado, sin planes individuales ni momentos exactos).

### 5.3 Seguridad, privacidad y cumplimiento

| Riesgo | Medida |
|---|---|
| Consultas registradas con **datos personales** o **contraseñas** (`ALTER ROLE ... PASSWORD 'x'` con `log_statement = ddl/all`) | Evitar `log_statement` amplio; enmascarado en el pipeline; contraseñas cifradas en el cliente (`\password` en psql envía el hash) |
| Parámetros de las consultas en los logs | `log_parameter_max_length` / `log_parameter_max_length_on_error` (PostgreSQL 13+) |
| Acceso a los logs centralizados | RBAC por equipo; los logs de auditoría solo para seguridad/auditoría |
| Manipulación de evidencias | Almacenamiento de auditoría inmutable y separado de los administradores de la base de datos |
| Retención excesiva | Políticas de retención por tipo; cumplimiento normativo (minimización de datos) |

### 5.4 Logs y alertas

- Alertar sobre logs **cuando no hay una métrica equivalente**: `PANIC`, `ORA-00600`, intentos de autenticación fallidos repetidos, `archive command failed` (como refuerzo), mensajes de failover.
- Preferir métricas cuando existen (son más baratas y fiables para alertas por umbral).
- Las alertas de logs se enrutan por el mismo Alertmanager (día 4), con severidad y runbook.

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de logs de PostgreSQL (servidor)

```ini
# postgresql.conf (fragmento)
logging_collector = on
log_destination = 'jsonlog'                 # PostgreSQL 15+
log_directory = 'log'
log_filename = 'postgresql-%Y-%m-%d_%H.log'
log_rotation_age = 1h
log_rotation_size = 0
log_truncate_on_rotation = on
log_file_mode = 0640

log_min_duration_statement = 1000
log_lock_waits = on
log_temp_files = 10MB
log_checkpoints = on
log_autovacuum_min_duration = 10s
log_statement = 'ddl'
log_parameter_max_length = 0                # no registrar valores de parámetros
log_parameter_max_length_on_error = 0

shared_preload_libraries = 'pg_stat_statements,auto_explain,pgaudit'
auto_explain.log_min_duration = '5s'
auto_explain.log_analyze = off
pgaudit.log = 'role, ddl'
```

**Qué representa:** logs en JSON rotados por hora, con consultas lentas, esperas de bloqueo, temporales, checkpoints, autovacuum y DDL; sin valores de parámetros (privacidad); planes de las consultas muy lentas y auditoría de cambios de roles y DDL con pgAudit. `log_parameter_max_length = 0` desactiva el registro de valores de parámetros de sentencias enlazadas.

### 6.2 Agente Grafana Alloy enviando logs de PostgreSQL a Loki

```alloy
// /etc/alloy/config.alloy
local.file_match "postgres" {
  path_targets = [{ "__path__" = "/var/lib/pgsql/17/data/log/*.json",
                    "cluster" = "pg-erp", "instance" = "db01", "componente" = "postgresql" }]
}

loki.source.file "postgres" {
  targets    = local.file_match.postgres.targets
  forward_to = [loki.process.postgres.receiver]
}

loki.process "postgres" {
  stage.json {
    expressions = { level = "error_severity", ts = "timestamp" }
  }
  stage.labels { values = { level = "" } }               // nivel como etiqueta (pocos valores)
  stage.timestamp {
    source = "ts"
    format = "2006-01-02 15:04:05.000 MST"
  }
  forward_to = [loki.write.central.receiver]
}

loki.write "central" {
  endpoint {
    url = "https://loki.interno.example.com/loki/api/v1/push"
  }
}
```

**Qué representa:** el agente lee los archivos JSON de PostgreSQL, extrae el nivel (como etiqueta de baja cardinalidad) y la marca de tiempo, añade etiquetas de contexto (clúster, instancia, componente) y envía a Loki. La sintaxis de Alloy y el formato de fecha deben ajustarse a la versión del agente y al formato exacto del `jsonlog`. (Promtail, el agente anterior de Loki, está en fase de retirada en favor de Alloy.)

### 6.3 Consultas LogQL de diagnóstico

```logql
# Errores y fatales del clúster en la última hora
{cluster="pg-erp", componente="postgresql"} | json | error_severity =~ "ERROR|FATAL|PANIC"

# Consultas de más de 5 s (de log_min_duration_statement), con usuario y base de datos
{cluster="pg-erp"} | json | message =~ "duration: [0-9]{4,}\\.[0-9]+ ms.*"
  | line_format "{{.user}}@{{.dbname}} {{.message}}"

# Deadlocks por instancia (métrica derivada para un panel o alerta)
sum by (instance) (count_over_time({cluster="pg-erp"} |= "deadlock detected" [15m]))

# Eventos de failover de Patroni en todo el entorno
{componente="patroni"} |~ "promoted self to leader|demoting self|acquired session lock as a leader"
```

**Qué representa:** las preguntas típicas de un incidente (qué errores hubo, qué consultas fueron lentas, cuántos deadlocks, cuándo hubo failover) respondidas sobre los logs de todas las instancias a la vez. Los mensajes exactos de Patroni varían entre versiones.

### 6.4 Regla de alerta sobre logs (Loki ruler)

```yaml
groups:
  - name: postgresql.logs
    rules:
      - alert: PostgreSQLPanic
        expr: sum by (cluster, instance) (count_over_time({componente="postgresql"} |= "PANIC" [5m])) > 0
        labels: { severity: critical, equipo: dba }
        annotations:
          summary: "PANIC en el log de {{ $labels.instance }} ({{ $labels.cluster }})"
          runbook_url: "https://runbooks.interno.example.com/RB-PG-20"
      - alert: AutenticacionesFallidasRepetidas
        expr: sum by (cluster) (count_over_time({componente="postgresql"} |= "password authentication failed" [10m])) > 50
        labels: { severity: warning, equipo: seguridad }
        annotations:
          summary: "Más de 50 autenticaciones fallidas en 10 min en {{ $labels.cluster }}"
```

**Qué representa:** alertas sobre eventos que solo aparecen en los logs (PANIC, intentos de acceso), enviadas a Alertmanager y enrutadas a DBA o a seguridad según la etiqueta `equipo`.

### 6.5 Alert log de Oracle: lectura y envío

```sql
-- Errores ORA- recientes del alert log (vista sobre el ADR)
SELECT originating_timestamp, message_text
FROM   v$diag_alert_ext
WHERE  originating_timestamp > SYSTIMESTAMP - INTERVAL '1' HOUR
AND    message_text LIKE '%ORA-%'
ORDER  BY originating_timestamp;
```

```bash
adrci exec="set home diag/rdbms/fact/FACT; show alert -tail 50"
```

```text
Agente de logs (Fluent Bit / Alloy):
  - Fuente: $ORACLE_BASE/diag/rdbms/fact/FACT/trace/alert_FACT.log
  - Agrupación multilínea: cada entrada empieza por una marca de tiempo ISO
  - Etiquetas: cluster="ora-fact", instance="dbora01", componente="oracle-alert"
  - Alertas: ORA-00600 / ORA-07445 (crítica), ORA-00257 / ORA-19815 (crítica), ORA-01555 (aviso)
```

**Qué representa:** el alert log de Oracle como fuente centralizada, con agrupación de entradas de varias líneas y alertas por los errores más relevantes (S52D4 RB-ORA-08). La auditoría unificada se envía por separado al SIEM.

### 6.6 Informe de pgBadger

```bash
pgbadger --format jsonlog --jobs 4 \
  --outfile /var/www/informes/pg-erp-$(date +%F).html \
  /var/lib/pgsql/17/data/log/postgresql-$(date -d yesterday +%Y-%m-%d)_*.json
```

**Qué representa:** un informe diario de la actividad registrada (consultas lentas, bloqueos, temporales, checkpoints, errores), útil para el análisis de rendimiento y como anexo de los reportes semanales (S54D4). La opción de formato depende de la versión de pgBadger y del formato de log configurado.

---

## 7. Logs de PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Log principal | Log del servidor (`stderr`, `csvlog`, `jsonlog`) | Alert log (texto y XML en el ADR) |
| Configuración | `log_*`, `logging_collector`, `auto_explain` | Parámetros de diagnóstico; ADR (`adrci`) |
| Auditoría | pgAudit (en el log del servidor) | Auditoría unificada (`UNIFIED_AUDIT_TRAIL`), exportable a syslog |
| Errores graves | `PANIC`, terminación por señales | `ORA-00600`, `ORA-07445` (incidentes ADR) |
| Análisis | pgBadger, `pg_stat_statements` | AWR/ASH (con licencia), informes de traza (`tkprof`) |
| En Kubernetes | stdout JSON (operadores) | stdout de la imagen / archivos del ADR en el volumen |

---

## 8. Enfoque profesional DBA

- **Centralizar** los logs de todas las capas (base de datos, HA, pooler, backups, sistema, Kubernetes, scripts) con relojes sincronizados.
- **Configurar los logs de la base de datos** con intención: consultas lentas, bloqueos, temporales, checkpoints, autovacuum, DDL, auditoría; formato estructurado (JSON).
- **Diseñar etiquetas** de baja cardinalidad y extraer el resto como campos.
- **Proteger la privacidad**: no registrar parámetros ni datos sensibles; enmascarar; controlar el acceso.
- **Separar auditoría** (SIEM, inmutable, retención normativa) de logs operativos.
- **Alertar sobre logs** solo cuando no hay métrica equivalente, con severidad y runbook.
- **Usar herramientas de análisis** (pgBadger, LogQL, paneles en Grafana) y **correlacionar** con métricas y eventos.

---

## 9. Consideraciones técnicas

- **El volumen de logs** (conexiones, sentencias) afecta al coste y al rendimiento del servidor.
- **Los logs de texto multilínea** requieren agrupación en el agente.
- **La cardinalidad de etiquetas** degrada Loki.
- **Los logs de Pods** se pierden sin centralización.
- **`log_statement = all`** puede registrar datos sensibles y degradar el rendimiento.
- **Los formatos** (`jsonlog`) dependen de la versión de PostgreSQL; los de Oracle, de la versión y del ADR.
- **Los agentes** (Promtail → Alloy) y sus configuraciones cambian entre versiones.

---

## 10. Resumen conceptual

- Los **logs centralizados** recogen, transportan, almacenan y permiten consultar y alertar sobre los eventos de toda la plataforma: explican el **qué** y el **por qué** que las métricas no muestran.
- **Pipeline**: fuentes → agentes (**Alloy**, **Fluent Bit**, **Vector**) → almacén (**Loki** por etiquetas, **Elasticsearch/OpenSearch** por texto, **SIEM**) → Grafana, alertas, informes.
- **PostgreSQL**: `jsonlog`, `log_min_duration_statement`, `log_lock_waits`, `log_temp_files`, checkpoints, autovacuum, DDL, **auto_explain**, **pgAudit**, **pgBadger**. **Oracle**: alert log/ADR, listener, auditoría unificada, `V$DIAG_ALERT_EXT`.
- Claves: **logs estructurados**, **etiquetas de baja cardinalidad**, **retención por tipo**, **privacidad**, **relojes sincronizados**, **correlación** con métricas y eventos, **alertas** sobre eventos sin métrica.

---

## 11. Referencias y documentación

- [PostgreSQL — Error Reporting and Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [PostgreSQL — auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)
- [pgAudit](https://github.com/pgaudit/pgaudit)
- [pgBadger](https://pgbadger.darold.net/)
- [Grafana Loki — Documentación (LogQL)](https://grafana.com/docs/loki/latest/)
- [Grafana Alloy](https://grafana.com/docs/alloy/latest/)
- [Fluent Bit](https://docs.fluentbit.io/)
- [OpenSearch](https://opensearch.org/docs/latest/)
- [Oracle Database Administrator's Guide — Managing Diagnostic Data (ADR, alert log)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/diagnosing-and-resolving-problems.html)
- [Oracle Database Security Guide — Unified Auditing](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)

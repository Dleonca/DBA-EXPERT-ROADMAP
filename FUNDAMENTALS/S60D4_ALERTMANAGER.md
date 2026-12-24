# Semana 60 · Día 4 — Contenedores, orquestación y monitoreo: Alertmanager

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Alertmanager y el diseño de alertas para plataformas de bases de datos
> **Tecnologías:** Alertmanager 0.27+, reglas de alerta de Prometheus, Prometheus Operator (`PrometheusRule`, `AlertmanagerConfig`), `amtool`; integraciones con correo, Slack/Teams, PagerDuty/Opsgenie, webhooks. Opciones de configuración pueden variar entre versiones.

---

## 1. Introducción

### 1.1 Definición

**Alertmanager** es el componente del ecosistema Prometheus que **recibe las alertas** generadas por las reglas de Prometheus (día 1) y se encarga de **agruparlas**, **deduplicarlas**, **enrutarlas** al receptor adecuado (equipo, canal, sistema de guardias), **inhibir** alertas redundantes, aplicar **silencios** durante mantenimientos y **notificar** (y repetir la notificación) mientras la alerta siga activa, además de avisar cuando se **resuelve**.

### 1.2 Propósito

- Que cada problema llegue **a quien debe resolverlo**, **una sola vez** (no cien mensajes por un mismo fallo) y con la **urgencia adecuada**.
- Evitar la **fatiga de alertas**: si todo alerta, nada alerta.
- Integrar las alertas de bases de datos con los procesos de guardia, incidentes y runbooks (S52D4).

### 1.3 Importancia y contexto

Las métricas (días 1–2) y los paneles (día 3) solo sirven si alguien los mira; las **alertas** son las que despiertan a la guardia. Un mal diseño de alertas tiene dos fallos opuestos: **no avisar** de un problema real (backups que no se hacen durante semanas, S52D1) o **avisar de todo** hasta que el equipo deja de prestar atención. Esta lección trata Alertmanager y, sobre todo, **cómo diseñar alertas** para PostgreSQL, Oracle y su plataforma.

---

## 2. Fundamentos y conceptos

### 2.1 De la regla a la notificación

```text
 Prometheus: regla de alerta (expr + for) ──firing──► Alertmanager
                                                        │ 1. Deduplicación (mismas etiquetas desde varios Prometheus)
                                                        │ 2. Inhibición (¿otra alerta la hace redundante?)
                                                        │ 3. Silencios (¿mantenimiento?)
                                                        │ 4. Enrutamiento (árbol de rutas por etiquetas)
                                                        │ 5. Agrupación (group_by, group_wait, group_interval)
                                                        ▼
                                          Receptor: PagerDuty (crítico) / chat (aviso) / correo / webhook
                                                        │ repetición (repeat_interval) mientras siga activa
                                                        ▼
                                          Notificación de resolución (send_resolved)
```

### 2.2 Conceptos

| Concepto | Descripción |
|---|---|
| **Alerta** | Conjunto de **etiquetas** (identidad: `alertname`, `cluster`, `instance`, `severity`) + **anotaciones** (texto: resumen, descripción, `runbook_url`) |
| **Ruta** (*route*) | Nodo del árbol de enrutamiento: condiciones (*matchers*) sobre etiquetas y receptor; rutas hijas más específicas |
| **Receptor** (*receiver*) | Destino con sus integraciones (correo, Slack, PagerDuty, webhook...) |
| **Agrupación** | Combinar alertas con las mismas etiquetas `group_by` en una sola notificación |
| **`group_wait`** | Espera antes de la primera notificación de un grupo (para reunir alertas relacionadas) |
| **`group_interval`** | Espera antes de notificar alertas **nuevas** añadidas a un grupo ya notificado |
| **`repeat_interval`** | Cada cuánto se repite la notificación de un grupo que sigue activo |
| **Inhibición** | Si está activa una alerta "origen", se suprimen las alertas "destino" relacionadas |
| **Silencio** | Supresión temporal por etiquetas (mantenimiento, problema conocido), con autor, motivo y caducidad |
| **Intervalos de tiempo** (`time_intervals`) | Rutas activas o silenciadas en horarios concretos (por ejemplo, avisos solo en horario laboral) |

### 2.3 Severidades

| Severidad | Significado | Canal | Ejemplo |
|---|---|---|---|
| **critical** | Impacto en el servicio o riesgo inminente para los datos; **requiere acción inmediata** | Guardia (llamada/página) a cualquier hora | Primario caído sin failover, disco de WAL al 95 %, XID cerca del límite |
| **warning** | Situación anómala que requiere atención en horas laborables | Chat / ticket | Lag elevado sostenido, backup con 30 h de antigüedad, conexiones al 80 % |
| **info** | Información sin acción obligatoria | Panel / chat de bajo volumen | Switchover completado |

Una alerta **crítica** debe ser: **real** (no falsa), **urgente**, **accionable** y con **runbook**. Si no cumple las cuatro, no debe despertar a nadie.

---

## 3. Arquitectura

### 3.1 Alta disponibilidad

- Varias instancias de Alertmanager forman un **clúster** (protocolo de *gossip*) que comparte silencios y el estado de las notificaciones, **deduplicando** entre ellas.
- Cada Prometheus envía sus alertas a **todas** las instancias de Alertmanager (no a un balanceador).
- Dos Prometheus en HA envían las mismas alertas; Alertmanager las deduplica por etiquetas (las `external_labels` que distinguen a cada réplica de Prometheus deben excluirse o ser iguales).

### 3.2 Árbol de enrutamiento para una plataforma de bases de datos

```text
 route (receptor por defecto: correo-plataforma; group_by: [alertname, cluster])
 ├── match: severity="critical", equipo="dba"          → pagerduty-dba      (repeat 1h)
 │     └── match: entorno=~"desarrollo|pruebas"        → chat-dba           (no despertar por no producción)
 ├── match: severity="warning", equipo="dba"            → chat-dba           (repeat 12h, horario laboral)
 ├── match: equipo="aplicacion-erp"                     → chat-erp
 └── match: alertname="Watchdog"                        → deadmansswitch     (repeat 1m)
```

### 3.3 Fuentes de alertas para bases de datos

| Capa | Alertas típicas |
|---|---|
| Disponibilidad | Instancia caída, exporter sin datos, sin primario, Service sin endpoints |
| Replicación / HA | Lag alto, réplica desconectada, slot inactivo con WAL retenido, Patroni sin líder, failover ocurrido |
| Durabilidad | Archivado de WAL fallando, backup antiguo o fallido, primer punto recuperable demasiado reciente |
| Capacidad | Espacio de datos/WAL/FRA, previsión de llenado, conexiones, *wraparound* de XID |
| Rendimiento | Latencia o tiempo de transacción anómalo, bloqueos prolongados, deadlocks frecuentes |
| Plataforma | Nodo caído, PVC casi lleno, Pod en CrashLoop, certificado próximo a caducar |
| Monitorización | Watchdog (dead man's switch), objetivos ausentes |

---

## 4. Funcionamiento interno

### 4.1 Ciclo de una alerta en Prometheus

| Estado | Condición |
|---|---|
| `inactive` | La expresión no devuelve resultados |
| `pending` | Devuelve resultados durante menos de `for` |
| `firing` | Devuelve resultados durante al menos `for`; se envía a Alertmanager en cada evaluación |
| Resuelta | Deja de devolver resultados; Prometheus envía la resolución |

`for` filtra fluctuaciones breves (un reinicio rápido, un pico puntual), a costa de retrasar el aviso: alertas críticas con `for` cortos (1–5 min), avisos con `for` más largos (15–60 min). `keep_firing_for` evita alertas intermitentes en condiciones que oscilan.

### 4.2 Agrupación e inhibición en la práctica

- **Agrupación**: si un nodo cae con tres instancias de bases de datos, una notificación con las tres alertas (agrupadas por `alertname` y `cluster`) en lugar de tres mensajes.
- **Inhibición**: si el nodo está caído (`NodoCaido`), no notificar `PostgreSQLInstanciaCaida` ni `ExporterSinDatos` de las instancias de ese nodo; si el primario está caído, no notificar el lag de las réplicas.

### 4.3 Silencios

- Se crean en la interfaz web, con `amtool` o por API, con **matchers**, **autor**, **comentario** y **fin**.
- Uso: mantenimientos planificados (actualización *rolling*, S56D3), problemas conocidos en tratamiento.
- Riesgo: silencios **demasiado amplios** o **sin caducidad** ocultan problemas nuevos. Buenas prácticas: silencios estrechos (clúster concreto), con duración ajustada y referencia al cambio o incidente; automatizar su creación en los pipelines de mantenimiento.

### 4.4 Notificaciones y plantillas

- Las notificaciones usan **plantillas** (Go templates) con las etiquetas y anotaciones: resumen, valor, enlace al panel de Grafana y al runbook.
- Una buena notificación responde: **qué** ocurre, **dónde** (clúster, instancia, entorno), **desde cuándo**, **cuán grave** y **qué hacer** (enlace al runbook, S52D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Principios de diseño de alertas

| Principio | Aplicación |
|---|---|
| **Alertar por síntomas** | "Los clientes no pueden escribir" / "no hay primario" mejor que "CPU al 90 %" |
| **Alertar por riesgo para los datos** | Archivado fallando, backups antiguos, *wraparound*, WAL llenando el disco: no tienen síntoma visible hasta que es tarde |
| **Accionable** | Si nadie puede hacer nada, no es una alerta (es un panel) |
| **Con runbook** | `runbook_url` en cada alerta crítica |
| **Predictivas** donde sea posible | `predict_linear` para espacio: avisar horas antes de llenarse |
| **Sin duplicados** | Agrupación e inhibición |
| **Revisadas periódicamente** | Alertas que saltan sin acción → ajustar o eliminar; incidentes sin alerta → crear |
| **Probadas** | Reglas con pruebas unitarias (`promtool test rules`) y simulacros |

### 5.2 Fatiga de alertas

| Causa | Corrección |
|---|---|
| Umbrales demasiado sensibles | Umbrales y `for` basados en datos históricos |
| Alertas por causas, no por síntomas | Revisar si cada alerta indica impacto o riesgo real |
| Duplicados (una causa, muchas alertas) | Agrupación, inhibición, alertas a nivel de clúster |
| Avisos de no producción en la guardia | Rutas por entorno |
| Alertas sin propietario | Etiqueta `equipo` obligatoria |
| `repeat_interval` muy corto | Repetir críticas cada 1–4 h, avisos cada 12–24 h |

Indicador útil: porcentaje de notificaciones de guardia que llevaron a una acción. Si es bajo, sobran alertas.

### 5.3 Monitorizar el sistema de alertas

- **Watchdog / dead man's switch**: una alerta siempre activa (`expr: vector(1)`) enviada a un servicio externo que **avisa si deja de recibirla**: detecta Prometheus caído, Alertmanager caído o la ruta de notificación rota.
- Alertas sobre la propia monitorización: fallos de evaluación de reglas, notificaciones fallidas de Alertmanager (`alertmanager_notifications_failed_total`), objetivos desaparecidos (`absent`).

### 5.4 Pruebas de reglas

`promtool test rules` permite definir series de entrada sintéticas y comprobar qué alertas se generan en qué momento: las reglas se prueban en CI como el resto del código (S55D3).

---

## 6. Ejemplos ilustrativos

### 6.1 Reglas de alerta para PostgreSQL

```yaml
groups:
  - name: postgresql.alertas
    rules:
      - alert: PostgreSQLInstanciaCaida
        expr: pg_up == 0
        for: 2m
        labels: { severity: critical, equipo: dba }
        annotations:
          summary: "PostgreSQL {{ $labels.instance }} ({{ $labels.cluster }}) no responde"
          runbook_url: "https://runbooks.interno.example.com/RB-PG-01"

      - alert: PostgreSQLSinPrimario
        expr: count by (cluster) (pg_up == 1) > 0
              unless count by (cluster) (pg_replication_is_primary == 1)
        for: 1m
        labels: { severity: critical, equipo: dba }
        annotations:
          summary: "El clúster {{ $labels.cluster }} no tiene primario"
          runbook_url: "https://runbooks.interno.example.com/RB-PG-02"

      - alert: PostgreSQLLagReplicacionAlto
        expr: max by (cluster, instance) (pg_replication_lag_seconds) > 300
        for: 10m
        labels: { severity: warning, equipo: dba }
        annotations:
          summary: "Réplica {{ $labels.instance }} con {{ $value | humanizeDuration }} de retraso"

      - alert: PostgreSQLArchivadoFallando
        expr: increase(pg_stat_archiver_failed_count[15m]) > 0
        for: 15m
        labels: { severity: critical, equipo: dba }
        annotations:
          summary: "Archivado de WAL fallando en {{ $labels.instance }}: riesgo para PITR y llenado de pg_wal"
          runbook_url: "https://runbooks.interno.example.com/RB-PG-11"

      - alert: PostgreSQLConexionesAltas
        expr: instance:pg_conexiones_uso:ratio > 0.85
        for: 15m
        labels: { severity: warning, equipo: dba }
        annotations:
          summary: "{{ $labels.instance }} usa el {{ $value | humanizePercentage }} de max_connections"

      - alert: PostgreSQLWraparoundXID
        expr: max by (cluster, datname) (pg_database_xid_age) > 1.0e9
        for: 30m
        labels: { severity: critical, equipo: dba }
        annotations:
          summary: "Edad de XID de {{ $labels.datname }} en {{ $labels.cluster }}: {{ $value }}"
          runbook_url: "https://runbooks.interno.example.com/RB-PG-07"

      - alert: BackupAntiguo
        expr: (time() - max by (stanza) (dba_backup_ultimo_ok_timestamp_seconds)) / 3600 > 26
        for: 30m
        labels: { severity: warning, equipo: dba }
        annotations:
          summary: "Último backup correcto de {{ $labels.stanza }} hace {{ $value | printf \"%.0f\" }} h"
          runbook_url: "https://runbooks.interno.example.com/RB-BK-01"

      - alert: DiscoDatosSeLlenaPronto
        expr: predict_linear(node_filesystem_avail_bytes{mountpoint=~"/var/lib/pgsql.*"}[6h], 4 * 3600) < 0
        for: 30m
        labels: { severity: critical, equipo: dba }
        annotations:
          summary: "{{ $labels.instance }}:{{ $labels.mountpoint }} se llenará en menos de 4 h al ritmo actual"
```

**Qué representa:** un conjunto de alertas que cubre disponibilidad, ausencia de primario, replicación, **durabilidad** (archivado, backups), capacidad (conexiones, XID, previsión de llenado), con severidad, equipo y runbook. Los nombres de las métricas son orientativos y dependen de los exporters (la métrica de "es primario", la edad de XID o la antigüedad del archivado pueden requerir consultas personalizadas). `PostgreSQLArchivadoFallando` detecta fallos recientes; conviene complementarla con una alerta sobre la antigüedad del último WAL archivado correctamente, que detecta también el archivado detenido sin errores.

### 6.2 Configuración de Alertmanager

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m

route:
  receiver: correo-plataforma
  group_by: [alertname, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: [alertname="Watchdog"]
      receiver: deadmansswitch
      repeat_interval: 1m
    - matchers: [equipo="dba", severity="critical", entorno="produccion"]
      receiver: pagerduty-dba
      repeat_interval: 1h
    - matchers: [equipo="dba", severity=~"critical|warning"]
      receiver: chat-dba
      repeat_interval: 12h
      active_time_intervals: [horario-laboral]

inhibit_rules:
  - source_matchers: [alertname="NodoCaido"]
    target_matchers: [alertname=~"PostgreSQLInstanciaCaida|ExporterSinDatos"]
    equal: [node]
  - source_matchers: [alertname="PostgreSQLSinPrimario"]
    target_matchers: [alertname="PostgreSQLLagReplicacionAlto"]
    equal: [cluster]

time_intervals:
  - name: horario-laboral
    time_intervals:
      - weekdays: ["monday:friday"]
        times: [{ start_time: "08:00", end_time: "19:00" }]
        location: Europe/Madrid

receivers:
  - name: correo-plataforma
    email_configs:
      - to: plataforma@example.com
        send_resolved: true
  - name: pagerduty-dba
    pagerduty_configs:
      - routing_key_file: /etc/alertmanager/secretos/pagerduty_dba
        send_resolved: true
  - name: chat-dba
    webhook_configs:
      - url_file: /etc/alertmanager/secretos/webhook_chat_dba
        send_resolved: true
  - name: deadmansswitch
    webhook_configs:
      - url_file: /etc/alertmanager/secretos/deadmansswitch_url
```

**Qué representa:** las críticas de producción del equipo DBA van a la guardia (PagerDuty); los avisos al chat del equipo solo en horario laboral; las alertas de instancias en un nodo caído se inhiben; el Watchdog va a un servicio externo. Los secretos (claves de integración, URLs de webhooks) se leen de archivos (`*_file`), no del YAML. Algunos campos (`routing_key_file`, `url_file`, `time_intervals`) dependen de la versión de Alertmanager.

### 6.3 Watchdog (dead man's switch)

```yaml
- alert: Watchdog
  expr: vector(1)
  labels: { severity: none }
  annotations:
    summary: "Alerta siempre activa: si deja de recibirse, la cadena de alertas está rota"
```

**Qué representa:** si Prometheus o Alertmanager caen, o la red hacia el receptor se rompe, el servicio externo deja de recibir esta alerta y avisa por otro canal.

### 6.4 Silencio durante una actualización *rolling*

```bash
amtool --alertmanager.url=http://alertmanager:9093 silence add \
  cluster=pg-erp alertname=~"PostgreSQLInstanciaCaida|PostgreSQLLagReplicacionAlto" \
  --duration=2h --author="dba.lopez" --comment="CHG-2026-0455 actualización menor rolling pg-erp"

amtool --alertmanager.url=http://alertmanager:9093 silence query cluster=pg-erp
```

**Qué representa:** un silencio **estrecho** (solo el clúster y las alertas esperadas durante el mantenimiento), con duración limitada y referencia al cambio; el resto de alertas del clúster (por ejemplo, `BackupAntiguo` o `DiscoDatosSeLlenaPronto`) siguen activas.

### 6.5 Prueba unitaria de una regla

```yaml
# tests/postgresql_test.yml
rule_files: [../reglas/postgresql.yml]
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'pg_up{cluster="pg-erp", instance="pg-erp-1"}'
        values: "1 1 0 0 0 0"
    alert_rule_test:
      - eval_time: 3m
        alertname: PostgreSQLInstanciaCaida
        exp_alerts: []                       # aún pending (for: 2m)
      - eval_time: 5m
        alertname: PostgreSQLInstanciaCaida
        exp_alerts:
          - exp_labels: { severity: critical, equipo: dba, cluster: pg-erp, instance: pg-erp-1 }
            exp_annotations:                 # promtool también compara las anotaciones
              summary: "PostgreSQL pg-erp-1 (pg-erp) no responde"
              runbook_url: "https://runbooks.interno.example.com/RB-PG-01"
```

```bash
promtool test rules tests/postgresql_test.yml
```

**Qué representa:** las reglas se prueban en CI con series sintéticas: la alerta no salta durante el periodo `for` y salta después, con las etiquetas y anotaciones esperadas.

---

## 7. Alertas para PostgreSQL y Oracle

| Área | PostgreSQL | Oracle |
|---|---|---|
| Disponibilidad | `pg_up`, sin primario | Estado de la instancia/servicio, listener |
| HA | Lag, slots, Patroni sin líder | Lag de Data Guard (transporte/aplicación), estado del Broker, FSFO |
| Durabilidad | Archivado, backups (pgBackRest/operador) | Destinos de archivado (`V$ARCHIVE_DEST_STATUS`), backups RMAN, FRA |
| Capacidad | Espacio, conexiones, XID | Tablespaces (`DBA_TABLESPACE_USAGE_METRICS`), FRA, procesos/sesiones |
| Errores | Deadlocks, errores en logs (día 5) | Errores ORA- en el alert log (día 5) |

---

## 8. Enfoque profesional DBA

- **Diseñar alertas por síntomas y por riesgo para los datos**, accionables y con runbook.
- **Severidades claras**: solo lo crítico despierta a la guardia, y solo de producción.
- **Agrupar, inhibir y silenciar** con precisión; silencios estrechos y con caducidad.
- **Alertas predictivas** de capacidad.
- **Monitorizar la cadena de alertas** (Watchdog) y la propia monitorización.
- **Probar las reglas** en CI y en simulacros; **revisar** periódicamente la utilidad de cada alerta.
- **Gestionar reglas y configuración como código** (PrometheusRule, AlertmanagerConfig, Git).

---

## 9. Consideraciones técnicas

- **`for`** retrasa el aviso; equilibrar con la tolerancia a falsos positivos.
- **Las alertas de Prometheus HA** necesitan etiquetas coherentes para la deduplicación.
- **Los silencios amplios** ocultan problemas nuevos.
- **Las alertas por "ausencia"** requieren `absent()` o comparaciones explícitas.
- **Las integraciones** (Slack, PagerDuty...) cambian sus APIs; probar la entrega.
- **Los secretos** de las integraciones deben gestionarse fuera del YAML.
- **Los nombres de métricas** usados en las reglas deben coincidir con los exporters desplegados.

---

## 10. Resumen conceptual

- **Alertmanager** recibe alertas de Prometheus y las **deduplica**, **inhibe**, **silencia**, **enruta**, **agrupa** y **notifica** (con repetición y resolución).
- Configuración: **árbol de rutas** por etiquetas, **receptores**, `group_by`/`group_wait`/`group_interval`/`repeat_interval`, **inhibiciones**, **intervalos de tiempo**; clúster en HA.
- **Diseño de alertas**: síntomas y riesgo para los datos, **accionables**, **severidad**, **runbook**, predictivas, sin duplicados, revisadas y **probadas** (`promtool test rules`).
- Para bases de datos: disponibilidad, primario, replicación, **archivado y backups**, capacidad (espacio, conexiones, XID), plataforma; **Watchdog** para la propia cadena de alertas.

---

## 11. Referencias y documentación

- [Prometheus — Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Prometheus — Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Prometheus — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Prometheus — Unit testing for rules (promtool)](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)
- [Prometheus — Alerting best practices](https://prometheus.io/docs/practices/alerting/)
- [Google SRE Book — Practical Alerting](https://sre.google/sre-book/practical-alerting/)
- [Awesome Prometheus Alerts (reglas de la comunidad)](https://samber.github.io/awesome-prometheus-alerts/)
- [Prometheus Operator — PrometheusRule y AlertmanagerConfig](https://prometheus-operator.dev/docs/developer/alerting/)

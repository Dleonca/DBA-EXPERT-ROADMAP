# Semana 76 · Día 5 — Proyecto final: Monitoreo

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 18 — Proyecto final y evaluación profesional
> **Fase del proyecto:** semana de integración (HA PostgreSQL → HA Oracle → Backups → Recuperación → **Monitoreo** → hito de Integración)
> **Tipo de documento:** guía de proyecto aplicada al caso **Grupo Veltara** (empresa ficticia, S74D1). Aplica la observabilidad (S60), la gestión de incidentes y su clasificación (S70D1–D2), los SLO (S71D2) y la capacidad (S71D3) a la plataforma construida.

---

## 1. Objetivo de la fase

Implantar una **observabilidad única** para PostgreSQL y Oracle que permita:

- **medir los SLO** de cada servicio desde la perspectiva del usuario (S71D2);
- **detectar y avisar** de los problemas antes de que afecten al servicio, con alertas **accionables**, clasificadas y enlazadas a runbooks (S70);
- **diagnosticar** con paneles por capa y servicio (S70D3);
- vigilar la **alta disponibilidad, los backups y la capacidad** (S76D1–D4, S71D3);
- enviar la **actividad de seguridad** al SIEM (S74D5).

---

## 2. Entregables de la fase

| ID | Entregable | Contenido |
|---|---|---|
| E5.1 | **Arquitectura de observabilidad** | Recolectores, almacenamiento de métricas y logs, alertas, paneles, SIEM, redundancia |
| E5.2 | **Exportadores y fuentes** | Por tipo de nodo y motor |
| E5.3 | **SLI y SLO implementados** | Sondas sintéticas, reglas de registro, alertas por tasa de consumo |
| E5.4 | **Catálogo de alertas** | Nombre, condición, severidad, equipo, runbook, justificación |
| E5.5 | **Enrutamiento y guardias** | Alertmanager → herramienta de guardias, inhibiciones, agrupaciones (S70D2, S70D4) |
| E5.6 | **Paneles** | Flota, servicio, clúster, HA, backups, capacidad, SLO |
| E5.7 | **Logs y auditoría** | Centralización de logs, envío de auditoría al SIEM |
| E5.8 | **Verificación de alertas** | Prueba de que cada alerta crítica se dispara y llega a quien debe |

---

## 3. Método paso a paso

### Paso 1 — Diseñar la arquitectura

- **Métricas**: Prometheus (o compatible) por región, con almacenamiento a largo plazo (13 meses, estacionalidad anual, S71D3).
- **Alertas**: Alertmanager en clúster (alta disponibilidad), integrado con la herramienta de guardias.
- **Paneles**: Grafana.
- **Logs**: centralización de logs de PostgreSQL, Patroni, PgBouncer y Oracle (alert log); la auditoría va al SIEM.
- **Independencia**: la monitorización no puede caer con lo que vigila (región de monitorización redundante, sondas externas).

### Paso 2 — Instrumentar cada componente

| Componente | Fuente |
|---|---|
| Sistema operativo | `node_exporter` |
| PostgreSQL | `postgres_exporter` con consultas personalizadas (replicación, slots, edad de XID, bloat estimado, `pg_stat_statements` agregado) |
| Patroni | Endpoint de métricas de la API de Patroni |
| DCS (etcd) | Métricas nativas de etcd |
| PgBouncer | Exportador de PgBouncer |
| pgBackRest | Exportador de pgBackRest o métricas derivadas de `pgbackrest info --output=json` |
| Oracle | Exportador de métricas de Oracle (consultas a vistas `V$` permitidas por la licencia), alert log, estado del Broker y de RMAN |
| Servicio (usuario) | Sondas sintéticas (`blackbox_exporter` o sondas de transacción propias) y métricas de las aplicaciones (RED) |

### Paso 3 — Implementar SLI y SLO

Sondas de transacción contra el endpoint del servicio, reglas de registro del SLI y alertas por tasa de consumo del presupuesto de errores (S71D2 §6.2).

### Paso 4 — Construir el catálogo de alertas

Cada alerta: **accionable**, con **severidad** (S70D2), **equipo**, **runbook** y **justificación**. Las alertas técnicas se clasifican en síntomas (afectan al usuario: aviso inmediato) y causas/riesgos (tickets, salvo riesgo inminente).

### Paso 5 — Enrutar y agrupar

Enrutamiento por severidad y equipo, inhibición de alertas derivadas, agrupación por clúster/servicio, ventanas de silencio para mantenimientos planificados (S71D1).

### Paso 6 — Paneles

Jerarquía: flota → servicio → clúster → nodo; paneles transversales de SLO, HA, backups y capacidad.

### Paso 7 — Verificar

Provocar cada condición crítica en preproducción (o con reglas de prueba) y comprobar que la alerta se dispara, llega a la guardia correcta con el runbook y se resuelve.

---

## 4. Plantillas

### 4.1 Ficha de alerta

```text
Nombre:          [PgReplicacionDRRetrasada]
Condición:       [expresión y duración]
Severidad:       [critical / warning / info] — justificación según S70D2
Equipo:          [dba]
Impacto:         [qué riesgo o síntoma indica]
Runbook:         [URL]
Acción esperada: [qué hace la guardia]
Probada:         [fecha, cómo]
```

---

## 5. Decisiones de implantación en Grupo Veltara

| Tema | Decisión |
|---|---|
| Plataforma | Prometheus por región (UE-1, MX-1, UE-2) + almacenamiento a largo plazo central, Alertmanager en clúster de 3, Grafana, centralización de logs; Oracle en CPD incluido con exportadores en los servidores |
| Oracle Enterprise Manager | No se despliega; el diagnóstico profundo de ERP y TAR usa AWR/ASH (Diagnostics Pack licenciado) y el del DWH, Statspack (S75D4) |
| Sondas | Transacción sintética cada 10 s por servicio desde dos regiones distintas de la del servicio y desde el CPD |
| Guardias | Alertas `critical` de producción → herramienta de guardias (política de S70D4); `warning` → tickets |
| Seguridad | pgaudit y Unified Auditing → SIEM (casos de uso de S72D1 §6.4); la monitorización operativa no almacena datos de auditoría |
| Monitorización de la monitorización | Alerta "watchdog" permanente que, si deja de recibirse, avisa por un canal externo |

---

## 6. Ejemplo resuelto

### 6.1 Consultas personalizadas para `postgres_exporter` (extracto)

```yaml
# queries.yaml
pg_replicacion:
  query: |
    SELECT application_name,
           coalesce(extract(epoch FROM replay_lag), 0) AS replay_lag_seconds,
           pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes,
           CASE sync_state WHEN 'quorum' THEN 1 WHEN 'sync' THEN 1 ELSE 0 END AS sincrona
    FROM pg_stat_replication
  metrics:
    - application_name: { usage: LABEL }
    - replay_lag_seconds: { usage: GAUGE, description: "Retraso de aplicación de la réplica" }
    - replay_lag_bytes:   { usage: GAUGE, description: "Retraso en bytes" }
    - sincrona:           { usage: GAUGE, description: "1 si participa en el quórum síncrono" }

pg_slots:
  query: |
    SELECT slot_name, slot_type, active::int AS activo,
           pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS wal_retenido_bytes
    FROM pg_replication_slots
  metrics:
    - slot_name: { usage: LABEL }
    - slot_type: { usage: LABEL }
    - activo: { usage: GAUGE }
    - wal_retenido_bytes: { usage: GAUGE }

pg_xid:
  query: "SELECT datname, age(datfrozenxid) AS edad FROM pg_database WHERE datallowconn"
  metrics:
    - datname: { usage: LABEL }
    - edad: { usage: GAUGE, description: "Edad de transacción para el riesgo de wraparound" }
```

**Qué representa:** métricas específicas que no vienen por defecto y que vigilan riesgos estudiados en el curso: retraso y pertenencia al quórum (S68D4), WAL retenido por slots (S68D1, S70D3) y edad de XID (S71D3). La configuración por archivo de consultas personalizadas está marcada como obsoleta en versiones recientes de `postgres_exporter` en favor de colectores integrados o exportadores dedicados: verificar la opción vigente.

### 6.2 Catálogo de alertas (E5.4, extracto)

| Alerta | Condición (resumen) | Severidad | Runbook |
|---|---|---|---|
| `SLOConsumoRapido` | Tasa de consumo del presupuesto 14,4× en 1 h y 5 min (S71D2) | critical | Respuesta a incidentes del servicio |
| `SondaServicioFallando` | Transacción sintética fallando > 2 min desde dos orígenes | critical | Diagnóstico por capas (S70D3) |
| `PgSinLider` | Ningún miembro de Patroni con rol de líder > 1 min | critical | RB-PG-02 |
| `PgQuorumDegradado` | Réplicas síncronas disponibles < 1 durante 5 min | warning (critical si persiste 30 min) | RB-PG-03 |
| `PgReplicacionDRRetrasada` | Retraso del standby cluster de UE-2 > 60 s durante 10 min | warning | RB-PG-08 |
| `PgSlotInactivoRetieneWAL` | Slot inactivo con > 50 GB retenidos | warning (critical > 80 % de `max_slot_wal_keep_size`) | RB-PG-05 |
| `PgXidEdadAlta` | Edad > 1 000 millones | warning (critical > 1 500 millones) | RB-PG-06 |
| `PgConexionesAltas` | > 85 % de `max_connections` | warning | S70D1 |
| `PgBouncerColaEspera` | Clientes en espera > 0 durante 2 min | warning | RB-PG-04 |
| `EtcdSinLider` / `EtcdCambiosLiderFrecuentes` | Sin líder; > 3 cambios en 1 h | critical / warning | RB-PG-09 |
| `BackupNoRealizado` | Último backup correcto > 26 h | warning (critical > 48 h) | RB-BK-01 |
| `ArchivadoRetrasado` | Último WAL/archivado respaldado > 15 min (ERP → Barcelona > 5 min) | critical | RB-BK-02 |
| `OraDataGuardRetraso` | Transport/apply lag de Barcelona > 60 s; de CPD2 > 0 en modo SYNC durante 5 min | warning / critical | RB-ORA-02 |
| `OraObservadorCaido` | Sin observador maestro > 5 min | critical | RB-ORA-03 |
| `OraFRAOcupacion` | FRA > 85 % no reclamable | warning (critical > 95 %) | RB-ORA-05 |
| `AlmacenamientoDiasRestantes` | < 30 días según tendencia (S71D3) | warning | Plan de capacidad |
| `CertificadoCaducaPronto` | < 21 días | warning | Rotación de certificados (S75D5) |
| `Watchdog` | Siempre activa (latido de la monitorización) | — | Si deja de llegar: monitorización caída |

### 6.3 Reglas de Prometheus (extracto)

```yaml
groups:
- name: veltara-postgresql
  rules:
  - alert: PgSinLider
    expr: max by (scope) (patroni_primary) == 0
    for: 1m
    labels: { severity: critical, team: dba, category: availability }
    annotations:
      summary: "Clúster {{ $labels.scope }} sin líder"
      runbook_url: "https://wiki.veltara.internal/runbooks/RB-PG-02"
  - alert: PgReplicacionDRRetrasada
    expr: max by (cluster) (pg_replicacion_replay_lag_seconds{application_name=~".*-dr-.*"}) > 60
    for: 10m
    labels: { severity: warning, team: dba, category: replication }
    annotations:
      summary: "DR de {{ $labels.cluster }} con {{ $value | humanizeDuration }} de retraso (objetivo < 10 s)"
      runbook_url: "https://wiki.veltara.internal/runbooks/RB-PG-08"
  - alert: PgSlotInactivoRetieneWAL
    expr: (pg_slots_wal_retenido_bytes > 50 * 1024^3) and on (instance, slot_name) (pg_slots_activo == 0)
    for: 15m
    labels: { severity: warning, team: dba, category: capacity }
    annotations:
      runbook_url: "https://wiki.veltara.internal/runbooks/RB-PG-05"
```

**Qué representa:** alertas sobre métricas de Patroni y de las consultas personalizadas, con severidad, categoría (para el enrutamiento y la inhibición, S70D2) y runbook. Los nombres de las métricas dependen de los exportadores y de las versiones (por ejemplo, Patroni expone el rol con métricas como `patroni_primary`); deben verificarse en el entorno real. La alerta del slot combina dos métricas de la consulta personalizada (WAL retenido y actividad) emparejadas por instancia y nombre de slot.

### 6.4 Enrutamiento e inhibición (Alertmanager)

```yaml
route:
  receiver: tickets-dba
  group_by: [alertname, cluster, scope]
  group_wait: 30s
  repeat_interval: 4h
  routes:
    - matchers: [ 'severity="critical"', 'env="prod"' ]
      receiver: guardia-dba
      continue: true
    - matchers: [ 'category="security"' ]
      receiver: soc
inhibit_rules:
  - source_matchers: [ 'alertname="PgSinLider"' ]
    target_matchers: [ 'category=~"replication|performance"' ]
    equal: [ cluster ]
  - source_matchers: [ 'alertname="SondaServicioFallando"' ]
    target_matchers: [ 'alertname="SLOConsumoRapido"' ]
    equal: [ servicio ]
receivers:
  - name: guardia-dba      # integración con la herramienta de guardias (política de S70D4)
  - name: tickets-dba      # creación de tickets
  - name: soc
```

**Qué representa:** las alertas críticas de producción van a la guardia (y también generan ticket gracias a `continue`), las de seguridad al SOC, y las alertas derivadas se inhiben para que una sola causa no genere decenas de avisos (S70D2 §3.4).

### 6.5 Paneles (E5.6)

| Panel | Contenido |
|---|---|
| **Flota** | Todas las bases de datos: estado, rol, versión, SLO, alertas activas, días hasta agotamiento (ordenado por riesgo) |
| **Servicio** (por ejemplo, catálogo) | SLI y presupuesto de errores, latencia p50/p95/p99, errores, tráfico; enlaces a clúster y runbooks |
| **Clúster PostgreSQL** | Líder y réplicas, quórum, retraso (incluido DR), slots, conexiones y pooler, transacciones, esperas, autovacuum, edad de XID, E/S, WAL |
| **Oracle** | Rol y estado del Broker, retrasos de transporte y aplicación, observadores, sesiones activas por clase de espera, FRA, tablespaces, RMAN |
| **Backups** | Último backup por base de datos, duración, tamaño, archivado, validaciones, repositorios |
| **Capacidad** | Tendencias de almacenamiento, CPU y memoria, días restantes, contadores (S71D3) |
| **SLO** | Cumplimiento por servicio, presupuesto restante, incidentes que lo consumieron (S71D2) |

### 6.6 Verificación de alertas (E5.8, extracto)

| Alerta | Cómo se provocó (preproducción) | Llegó a | Tiempo | Resultado |
|---|---|---|---|---|
| `PgSinLider` | Parada de Patroni en los tres nodos de un clúster de prueba | Guardia DBA (llamada) | 1 min 40 s | ✔ |
| `PgReplicacionDRRetrasada` | Corte de red simulado UE-1 → UE-2 | Ticket DBA | 11 min | ✔ |
| `PgSlotInactivoRetieneWAL` | Slot de prueba sin consumidor + carga de escritura | Ticket DBA | 16 min | ✔ |
| `BackupNoRealizado` | Backup diferencial deshabilitado 27 h | Ticket DBA | 26 h 05 min | ✔ |
| `OraObservadorCaido` | Parada de los tres observadores | Guardia DBA | 5 min 30 s | ✔ (tras corregir la etiqueta `env`) |
| `Watchdog` | Parada de Alertmanager de prueba | Canal externo | 3 min | ✔ |

---

## 7. Criterios de calidad de la fase

| Criterio | Comprobación |
|---|---|
| Perspectiva del usuario | SLI de cada servicio medidos con sondas y métricas de aplicación |
| Cobertura técnica | HA, replicación, slots, DCS, pooler, backups, capacidad, Oracle |
| Alertas accionables | Cada alerta con severidad, equipo, runbook y justificación; sin alertas que no requieran acción |
| Enrutamiento correcto | Guardia, tickets y SOC según severidad y categoría; inhibiciones |
| Independencia | La monitorización sobrevive a la caída de una región; latido externo |
| Verificado | Cada alerta crítica probada de extremo a extremo |
| Conformidad de licencias | Sin uso de funciones de Oracle no licenciadas para monitorizar |

---

## 8. Errores frecuentes

| Error | Consecuencia |
|---|---|
| Medir solo "la base de datos está arriba" | Incidentes reales sin detectar (S67D3) |
| Alertas sin runbook ni dueño | Avisos ignorados o mal atendidos |
| Todas las alertas como críticas | Fatiga de guardias (S70D2) |
| Monitorización en la misma región que lo monitorizado, sin latido | Ceguera en el peor momento |
| Vigilar el porcentaje de disco y no los días restantes | Sorpresas por crecimientos rápidos |
| No vigilar slots, edad de XID ni archivado | Paradas evitables (S70D3) |
| Consultas de los exportadores pesadas | La monitorización degrada la base de datos |
| Usar vistas de Oracle que requieren packs no licenciados | Incumplimiento de licencias |

---

## 9. Conexión con el resto del proyecto

| Fase | Relación |
|---|---|
| S76D6 Integración | La monitorización acompaña las pruebas de extremo a extremo |
| S77D1–D2 | Medición de las pruebas de carga y de fallos |
| S77D4 Capacidad | Datos para recalibrar el plan de capacidad |
| Operación | Base de las guardias y de la gestión de incidentes (S70) |

---

## 10. Referencias

- Observabilidad: S60 · Incidentes, clasificación y escalamiento: S70D1–D4 · SLO: S71D2 · Capacidad: S71D3
- [Prometheus — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Alertmanager — Configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [postgres_exporter](https://github.com/prometheus-community/postgres_exporter)
- [Patroni — REST API (metrics)](https://patroni.readthedocs.io/en/latest/rest_api.html)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

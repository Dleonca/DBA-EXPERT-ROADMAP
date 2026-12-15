# Semana 60 · Día 3 — Contenedores, orquestación y monitoreo: Grafana

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Grafana: visualización, paneles para bases de datos, variables, aprovisionamiento como código y buenas prácticas de diseño
> **Tecnologías:** Grafana 10/11+ (la interfaz y algunas funciones cambian entre versiones), fuentes de datos Prometheus, Loki, PostgreSQL; aprovisionamiento por archivos, Grafana Operator, proveedor de Terraform. PostgreSQL 16/17 y Oracle 19c/23ai como sistemas observados.

---

## 1. Introducción

### 1.1 Definición

**Grafana** es una plataforma de código abierto de **visualización y análisis** de datos observables: se conecta a múltiples **fuentes de datos** (Prometheus, Loki, Elasticsearch, bases de datos SQL, servicios cloud) y permite construir **paneles** (*dashboards*) interactivos, explorar datos ad hoc, anotar eventos y, opcionalmente, definir alertas. No almacena las métricas: las **consulta** en las fuentes.

### 1.2 Propósito

Para el DBA, Grafana es la "pantalla" de la observabilidad:

- **Ver de un vistazo** el estado de la flota de bases de datos (semáforos, disponibilidad, lag, espacio, backups).
- **Diagnosticar** incidentes navegando desde la visión general hasta una instancia concreta, y correlacionando métricas con logs (día 5) y eventos (despliegues, failovers).
- **Analizar tendencias** para planificación de capacidad (S39D1).
- **Comunicar** el estado del servicio a otros equipos y a la dirección.

### 1.3 Importancia y contexto

Prometheus (día 1) y los exporters (día 2) generan miles de series; sin una buena visualización son inútiles en un incidente. Un panel bien diseñado reduce el **tiempo de diagnóstico** (MTTD/MTTR, S52D5); uno mal diseñado (cien gráficos sin jerarquía) lo aumenta. Esta lección cubre el funcionamiento de Grafana, el diseño de paneles para bases de datos y su gestión **como código**.

---

## 2. Fundamentos y conceptos

### 2.1 Elementos principales

| Elemento | Descripción |
|---|---|
| **Fuente de datos** (*data source*) | Conexión a un backend (Prometheus, Loki, PostgreSQL, Oracle mediante plugin...) |
| **Dashboard** | Conjunto de paneles organizados en filas, con variables y rango de tiempo |
| **Panel** | Visualización de una o varias consultas: serie temporal, *stat*, *gauge*, tabla, mapa de calor, barras, *state timeline*, logs |
| **Consulta** | Expresión en el lenguaje de la fuente (PromQL, LogQL, SQL) |
| **Variable** (*template variable*) | Valor seleccionable que parametriza las consultas (`$cluster`, `$instance`, `$datname`) |
| **Transformaciones** | Operaciones sobre los resultados (unir, renombrar, calcular) |
| **Anotaciones** | Marcas de eventos en el tiempo (despliegues, failovers, incidentes) |
| **Carpetas y permisos** | Organización y control de acceso por equipos |
| **Explore** | Exploración ad hoc de métricas y logs, sin construir paneles |
| **Grafana Alerting** | Motor de alertas propio (alternativa o complemento a Alertmanager, día 4) |

### 2.2 Tipos de visualización y uso

| Visualización | Uso para bases de datos |
|---|---|
| **Stat** / **Gauge** | Valor actual con umbrales: conexiones usadas %, lag actual, horas desde el último backup |
| **Time series** | Evolución: TPS, latencias, lag, uso de CPU, E/S |
| **State timeline** / **Status history** | Estado en el tiempo: rol de cada instancia (primario/réplica), disponibilidad |
| **Table** | Inventario: instancias, versiones, tamaños, último backup; top consultas |
| **Heatmap** | Distribución de latencias (histogramas) |
| **Bar gauge** | Comparación entre instancias (espacio libre, edad de XID) |
| **Logs** | Líneas de log correlacionadas (Loki, día 5) |

### 2.3 Variables

| Tipo | Ejemplo |
|---|---|
| **Query** | `label_values(pg_up, cluster)` → lista de clústeres disponibles |
| **Encadenada** | `label_values(pg_up{cluster="$cluster"}, instance)` → instancias del clúster elegido |
| **Custom** | Valores fijos (`5m,15m,1h` para el rango de `rate`) |
| **Intervalo** | `$__rate_interval` (variable integrada recomendada para `rate()` con Prometheus) |
| **Data source** | Elegir entre varios Prometheus (por región/entorno) |
| Opciones | Selección múltiple, "All", valores por defecto |

Las variables permiten **un único panel** para todos los clústeres e instancias, en lugar de uno por base de datos.

---

## 3. Arquitectura

### 3.1 Despliegue

```text
 Usuarios (navegador, SSO) ──► Grafana (servidor web + API)
                                 ├── Base de datos propia (SQLite por defecto; PostgreSQL/MySQL en producción)
                                 │     usuarios, dashboards, carpetas, alertas, preferencias
                                 └── Consultas a fuentes de datos:
                                       Prometheus / Thanos / Mimir (métricas)
                                       Loki / Elasticsearch (logs)
                                       PostgreSQL (repositorio DBA, S54D4) — datos de inventario e informes
```

| Aspecto | Práctica |
|---|---|
| Base de datos de Grafana | PostgreSQL (con backups) en producción para alta disponibilidad (varias réplicas de Grafana) |
| Autenticación | SSO corporativo (OIDC, SAML, LDAP); roles Viewer/Editor/Admin; equipos |
| Fuentes de datos con credenciales | Usuarios de solo lectura; para fuentes SQL, usuario con acceso solo a vistas preparadas |
| Kubernetes | Incluido en kube-prometheus-stack; Grafana Operator para gestionarlo declarativamente |

### 3.2 Jerarquía de paneles para una plataforma de bases de datos

```text
 Nivel 1 — Visión general de la flota
   Semáforos por clúster: disponibilidad, primario presente, réplicas sanas, lag, espacio,
   último backup, alertas activas. Enlaces al nivel 2.
        │
 Nivel 2 — Clúster ($cluster)
   Rol de cada instancia en el tiempo, TPS, conexiones, lag y slots, archivado,
   espacio y previsión, backups, eventos (failovers, despliegues). Enlaces al nivel 3.
        │
 Nivel 3 — Instancia ($instance)
   Detalle: caché, temporales, checkpoints, bloqueos, autovacuum, XID, top consultas,
   CPU/memoria/E/S del nodo, logs de la instancia.
        │
 Paneles específicos: replicación, backups, PgBouncer, Patroni/operador, capacidad (meses), Oracle
```

Este diseño de **desglose** (*drill-down*) responde primero "¿hay algún problema y dónde?" y después "¿qué ocurre exactamente?".

### 3.3 Paneles como código

| Método | Descripción |
|---|---|
| **Aprovisionamiento por archivos** | YAML que declara fuentes de datos y proveedores de dashboards (JSON en una carpeta); Grafana los carga al arrancar y periódicamente |
| **Grafana Operator** | CRD (`GrafanaDashboard`, `GrafanaDatasource`, `GrafanaFolder`) en Kubernetes |
| **ConfigMaps con etiqueta** (kube-prometheus-stack) | Un sidecar carga los dashboards de ConfigMaps etiquetados |
| **Terraform** (proveedor de Grafana) | Dashboards, carpetas, permisos, fuentes, alertas |
| **Generadores** (Grafonnet/Jsonnet, SDK) | Generar el JSON de forma programática y reutilizable |

Los dashboards en Git se revisan por PR (S55D3) y se despliegan igual en todos los entornos; los cambios manuales en la interfaz se pierden o deben exportarse a Git.

---

## 4. Funcionamiento interno

### 4.1 Ejecución de una consulta de panel

1. El panel construye la consulta sustituyendo las **variables** (`$cluster`) y los intervalos (`$__rate_interval`, `$__interval`) según el rango de tiempo y la anchura del panel.
2. Grafana (backend) envía la consulta a la fuente de datos (por ejemplo, la API `query_range` de Prometheus) con un **paso** (*step*) calculado para no devolver más puntos de los que se pueden dibujar.
3. Aplica **transformaciones** y **umbrales**, y dibuja.

Consecuencias: un dashboard con muchos paneles y rangos largos genera muchas consultas costosas; las **reglas de registro** de Prometheus (día 1) y la reducción de paneles mejoran el rendimiento.

### 4.2 `$__rate_interval`

Para `rate()` con Prometheus se recomienda `rate(x[$__rate_interval])`: Grafana calcula un rango que es, como mínimo, cuatro veces el intervalo de recolección configurado en la fuente de datos, y se adapta al zoom, evitando huecos o picos falsos.

### 4.3 Umbrales, unidades y mapeos de valores

| Función | Ejemplo |
|---|---|
| **Unidades** | `bytes(IEC)`, `s`, `percentunit`, `ops/sec`: el panel formatea automáticamente (GiB, ms) |
| **Umbrales** | Verde < 70 %, ámbar < 90 %, rojo ≥ 90 % para el uso de conexiones |
| **Mapeo de valores** | `pg_up`: 1 → "OK" (verde), 0 → "CAÍDA" (rojo); rol: 1 → "primario" |
| **Enlaces** | Del panel al dashboard de la instancia, al runbook o a los logs (con las variables y el tiempo) |

### 4.4 Correlación con logs y eventos

- Paneles de métricas y de logs (Loki) en el mismo dashboard con las mismas variables (`{cluster="$cluster"}`).
- **Anotaciones** automáticas desde consultas (por ejemplo, cambios en la métrica de rol de Patroni → marca "failover"), desde Loki (líneas de "promoted to primary") o desde la API (el pipeline de despliegue registra cada cambio).
- Ver en el mismo gráfico el momento del despliegue y el aumento de latencia acelera el diagnóstico.

---

## 5. Conceptos técnicos importantes

### 5.1 Principios de diseño de paneles

| Principio | Aplicación |
|---|---|
| **Responder preguntas concretas** | Cada panel tiene un propósito ("¿llega el WAL a las réplicas?"), no "todas las métricas disponibles" |
| **Lo importante arriba** | Estado y síntomas primero; detalles después (o en otro dashboard) |
| **Coherencia** | Mismos colores, unidades y umbrales en todos los dashboards |
| **Contexto** | Mostrar límites (`max_connections`, tamaño del volumen) junto al uso |
| **Pocas series por panel** | `topk` para limitar; tablas para listados largos |
| **Descripciones** | Texto de ayuda en cada panel: qué muestra, qué es normal, qué hacer |
| **Enlaces a runbooks** | Desde los paneles de estado (S52D4) |
| **Evitar valores medios engañosos** | Percentiles y máximos para latencias; el promedio oculta picos |

### 5.2 Paneles de la comunidad

Existen dashboards publicados por la comunidad para node_exporter, postgres_exporter, PgBouncer, CloudNativePG, Patroni o el exporter de Oracle. Son un buen **punto de partida**, pero suelen requerir adaptación: nombres de métricas según la versión del exporter, etiquetas propias (`cluster`, `role`), umbrales de la organización y eliminación de paneles irrelevantes. Se importan, se adaptan y se guardan en Git como propios.

### 5.3 Grafana con PostgreSQL como fuente de datos

Grafana puede consultar directamente una base de datos PostgreSQL:

- **Útil** para el **repositorio DBA** (S54D4): inventario, historial de backups, pruebas de restauración, ejecuciones de scripts, informes de capacidad.
- **No recomendable** para consultar en tiempo real las bases de datos de **producción** desde Grafana (carga imprevisible, permisos): para eso están los exporters.
- Usuario de solo lectura con acceso a vistas preparadas; macros de tiempo (`$__timeFilter(columna)`).

### 5.4 Seguridad y acceso

- SSO y roles; carpetas con permisos por equipo (el equipo de una aplicación ve los paneles de su base de datos).
- Las fuentes de datos con credenciales no exponen la contraseña a los usuarios, pero quien puede editar paneles puede ejecutar consultas arbitrarias contra la fuente: restringir los permisos de edición y usar usuarios de solo lectura con alcance limitado.
- Compartición pública de dashboards desactivada salvo necesidad explícita.

---

## 6. Ejemplos ilustrativos

### 6.1 Aprovisionamiento de fuentes de datos

```yaml
# /etc/grafana/provisioning/datasources/datasources.yml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    url: http://thanos-query.monitorizacion.svc:9090
    isDefault: true
    jsonData:
      timeInterval: 30s                 # intervalo de recolección: base de $__rate_interval
  - name: Loki
    uid: loki
    type: loki
    url: http://loki-gateway.monitorizacion.svc
  - name: Repositorio DBA
    uid: repo-dba
    type: grafana-postgresql-datasource   # el identificador del tipo depende de la versión de Grafana
    url: repo-dba.interno.example.com:5432
    user: grafana_lectura
    jsonData: { database: dbadmin, sslmode: verify-full }
    secureJsonData:
      password: $GRAFANA_REPO_DBA_PASSWORD   # desde variable de entorno / Secret
```

**Qué representa:** las fuentes de datos declaradas como código: métricas (vía Thanos), logs (Loki) y el repositorio DBA (PostgreSQL, usuario de solo lectura, TLS verificado), con la contraseña inyectada por variable de entorno.

### 6.2 Variables de un dashboard de clúster

```text
Variable   Tipo    Consulta / valores
---------  ------  ---------------------------------------------------------------
entorno    query   label_values(pg_up, entorno)
cluster    query   label_values(pg_up{entorno="$entorno"}, cluster)
instance   query   label_values(pg_up{entorno="$entorno", cluster="$cluster"}, instance)   (multi, All)
datname    query   label_values(pg_stat_database_xact_commit{cluster="$cluster"}, datname)
```

**Qué representa:** variables encadenadas para navegar desde el entorno hasta la base de datos concreta con un único dashboard.

### 6.3 Paneles de un dashboard de clúster PostgreSQL (consultas)

```text
Panel (tipo)                         Consulta PromQL                                                   Unidad / umbrales
-----------------------------------  ----------------------------------------------------------------  --------------------------
Instancias arriba (stat)             sum(pg_up{cluster="$cluster"}) / count(pg_up{cluster="$cluster"})  percentunit; <1 rojo
Rol por instancia (state timeline)   max by (instance) (cnpg_pg_replication_in_recovery{cluster="$cluster"})  mapeo 0=primario, 1=réplica
TPS (time series)                    sum by (instance) (rate(pg_stat_database_xact_commit{cluster="$cluster"}[$__rate_interval]))   ops/s
Conexiones usadas (gauge)            instance:pg_conexiones_uso:ratio{cluster="$cluster"}             percentunit; 0.7 ámbar, 0.9 rojo
Lag de réplicas (time series)        max by (instance) (pg_replication_lag_seconds{cluster="$cluster"}) s; 30 ámbar, 300 rojo
WAL retenido por slots (bar gauge)   pg_replication_slots_pg_wal_lsn_diff{cluster="$cluster"}          bytes(IEC)
Horas desde último backup (stat)     (time() - max(dba_backup_ultimo_ok_timestamp_seconds{stanza="$cluster"})) / 3600   h; 26 ámbar, 48 rojo
Días hasta llenado (stat)            min(predict_linear(...)) ...                                      d; 30 ámbar, 7 rojo
Edad de XID (bar gauge)              max by (datname) (pg_database_xid_age{cluster="$cluster"})        2e8 ámbar, 1e9 rojo
```

**Qué representa:** un dashboard de nivel 2 centrado en las preguntas operativas (¿está todo arriba?, ¿quién es primario?, ¿hay lag?, ¿se retiene WAL?, ¿hay backup?, ¿cuándo se llenará?, ¿riesgo de *wraparound*?). Los nombres de las métricas son ilustrativos y dependen de los exporters y de su versión (algunas, como la edad de XID o el WAL retenido por slot, pueden requerir consultas personalizadas).

### 6.4 Dashboard en Kubernetes con Grafana Operator

```yaml
apiVersion: grafana.integreatly.org/v1beta1
kind: GrafanaDashboard
metadata:
  name: postgresql-cluster
  namespace: monitorizacion
spec:
  instanceSelector:
    matchLabels: { dashboards: grafana }
  folder: Bases de datos
  configMapRef:
    name: dashboard-postgresql-cluster      # JSON del dashboard, versionado en Git
    key: postgresql-cluster.json
```

**Qué representa:** el dashboard se despliega como un recurso declarativo más (GitOps, S59D4); la versión de la API del operador de Grafana puede variar.

### 6.5 Panel de inventario desde el repositorio DBA (SQL)

```sql
-- Fuente de datos "Repositorio DBA" — panel de tabla
SELECT i.instancia, i.motor, i.version, i.entorno, i.tier,
       pg_size_pretty(m.usado_bytes)                 AS tamano,
       max(b.fin) FILTER (WHERE b.estado = 'OK')     AS ultimo_backup_ok,
       max(p.fecha) FILTER (WHERE p.resultado = 'OK') AS ultima_prueba_restauracion
FROM   dba.instancias i
LEFT   JOIN dba.metricas_tamano m ON m.instancia = i.instancia AND m.fecha = current_date
LEFT   JOIN dba.backups b         ON b.instancia = i.instancia
LEFT   JOIN dba.pruebas_restauracion p ON p.sistema = i.instancia
WHERE  i.entorno = '$entorno'
GROUP  BY 1, 2, 3, 4, 5, m.usado_bytes
ORDER  BY i.tier, i.instancia;
```

**Qué representa:** Grafana como interfaz del repositorio DBA (S54D4): inventario de PostgreSQL y Oracle, versiones (S55D5), último backup y última prueba de restauración (S52), en la misma herramienta que las métricas. La variable `$entorno` debe definirse con valores controlados para evitar inyecciones en la consulta.

---

## 7. Grafana para PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Fuente de métricas | Prometheus (postgres_exporter, operador, Patroni, PgBouncer) | Prometheus (Oracle Database Observability Exporter) |
| Fuente SQL directa | Plugin integrado de PostgreSQL (repositorio DBA) | Plugin de Oracle (comercial en Grafana Enterprise/Cloud o de la comunidad) |
| Dashboards de partida | Comunidad (postgres_exporter, CloudNativePG, Patroni) | Los publicados con el exporter oficial |
| Paneles específicos | Replicación, slots, archivado, XID, autovacuum | Tablespaces, sesiones y esperas, Data Guard, ASM |

---

## 8. Enfoque profesional DBA

- **Diseñar una jerarquía** de dashboards (flota → clúster → instancia → temas) con variables y enlaces.
- **Responder preguntas operativas** con cada panel; estado arriba, detalle abajo; umbrales y unidades coherentes.
- **Correlacionar** métricas, logs y eventos (anotaciones de despliegues y failovers).
- **Usar `$__rate_interval`** y reglas de registro para paneles fiables y rápidos.
- **Gestionar Grafana como código** (aprovisionamiento, operador, Terraform) y revisar los cambios por PR.
- **Proteger el acceso** (SSO, carpetas, permisos de edición, fuentes de solo lectura).
- **Usar el repositorio DBA** como fuente para inventario e informes; no consultar producción directamente.

---

## 9. Consideraciones técnicas

- **Grafana no almacena métricas**: depende de la retención de las fuentes.
- **Muchos paneles con rangos largos** generan consultas costosas.
- **Los dashboards de la comunidad** dependen de versiones concretas de los exporters.
- **Quien puede editar paneles** puede consultar cualquier dato de la fuente.
- **Los cambios hechos en la interfaz** se pierden si el dashboard se aprovisiona desde archivos.
- **Los identificadores de plugins y opciones** cambian entre versiones de Grafana.
- **Las variables en consultas SQL** requieren cuidado frente a inyecciones.

---

## 10. Resumen conceptual

- **Grafana** visualiza datos de múltiples **fuentes** (Prometheus, Loki, PostgreSQL) en **dashboards** con **paneles**, **variables**, **transformaciones** y **anotaciones**.
- **Jerarquía** de paneles para bases de datos: flota → clúster → instancia → temas, con desglose y enlaces a runbooks y logs.
- Buenas prácticas: preguntas concretas, estado arriba, **unidades y umbrales** coherentes, percentiles, **`$__rate_interval`**, pocas series por panel.
- **Como código**: aprovisionamiento por archivos, **Grafana Operator**, Terraform, revisión por PR.
- **Seguridad**: SSO, permisos por carpeta, fuentes de solo lectura; el **repositorio DBA** como fuente SQL.

---

## 11. Referencias y documentación

- [Grafana — Documentación](https://grafana.com/docs/grafana/latest/)
- [Grafana — Dashboards best practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Grafana — Variables](https://grafana.com/docs/grafana/latest/dashboards/variables/)
- [Grafana — Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)
- [Grafana — Prometheus data source ($__rate_interval)](https://grafana.com/docs/grafana/latest/datasources/prometheus/)
- [Grafana — PostgreSQL data source](https://grafana.com/docs/grafana/latest/datasources/postgres/)
- [Grafana Operator](https://grafana.github.io/grafana-operator/)
- [Grafana Dashboards (comunidad)](https://grafana.com/grafana/dashboards/)

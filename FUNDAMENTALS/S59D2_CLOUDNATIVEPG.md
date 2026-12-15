# Semana 59 · Día 2 — Contenedores, orquestación y monitoreo: CloudNativePG

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** CloudNativePG: arquitectura, recursos, alta disponibilidad, backups y operación
> **Tecnologías:** CloudNativePG 1.24–1.27 (funciones y campos varían entre versiones; se indica cuando aplica), plugin `kubectl cnpg`, Barman Cloud (integrado o como plugin CNPG-I), PostgreSQL 13–17/18 según imagen, Kubernetes 1.29+.

---

## 1. Introducción

### 1.1 Definición

**CloudNativePG** (CNPG) es un operador de código abierto, proyecto de la **CNCF** (originalmente desarrollado por EDB), que gestiona el ciclo de vida completo de clústeres **PostgreSQL** en Kubernetes: despliegue, replicación en streaming, **failover automático**, Services de rol, TLS, configuración declarativa, **backups continuos y PITR** (con Barman Cloud o instantáneas de volumen), actualizaciones *rolling*, **PgBouncer** gestionado, monitorización y **clústeres réplica** para recuperación ante desastres.

### 1.2 Propósito

Ofrecer PostgreSQL en Kubernetes de forma **nativa**: sin dependencias externas de alta disponibilidad (no usa Patroni ni etcd propios), apoyándose directamente en la **API de Kubernetes** como fuente de verdad del estado del clúster, y con un modelo declarativo completo para el DBA.

### 1.3 Importancia y contexto

CloudNativePG se ha convertido en uno de los operadores de PostgreSQL más adoptados. Estudiarlo en detalle permite ver, en un caso concreto, cómo se traducen a Kubernetes los conceptos de las semanas anteriores: replicación (S44), slots y sincronía, failover (S46, S50), backups y PITR (S40–S41), DR (S51) y configuración declarativa (S55–S56). El día 3 muestra el enfoque alternativo basado en Patroni.

---

## 2. Fundamentos y conceptos

### 2.1 Recursos personalizados

| Recurso (`postgresql.cnpg.io/v1`) | Función |
|---|---|
| **`Cluster`** | Clúster PostgreSQL: instancias, imagen, almacenamiento, parámetros, `pg_hba`, bootstrap, backups, réplica, monitorización |
| **`Backup`** | Backup bajo demanda |
| **`ScheduledBackup`** | Backups programados (expresión cron de **seis campos**, con segundos) |
| **`Pooler`** | PgBouncer gestionado (Deployment + Service) para un clúster |
| **`Database`** | Base de datos declarativa dentro de un clúster (versiones recientes) |
| **`Publication` / `Subscription`** | Replicación lógica declarativa (versiones recientes) |
| **`ImageCatalog` / `ClusterImageCatalog`** | Catálogo de imágenes por versión mayor |
| `ObjectStore` (`barmancloud.cnpg.io/v1`, plugin Barman Cloud) | Destino de backups cuando se usa el plugin |

### 2.2 Objetos que crea para un `Cluster` llamado `pg-erp`

| Objeto | Nombre | Contenido |
|---|---|---|
| Pods | `pg-erp-1`, `pg-erp-2`, `pg-erp-3` | Una instancia PostgreSQL por Pod (nuevos números si se recrean instancias) |
| PVC | `pg-erp-1`, `pg-erp-1-wal`... | Datos y, opcionalmente, WAL separado |
| Services | `pg-erp-rw`, `pg-erp-ro`, `pg-erp-r` | Primario / réplicas / cualquiera |
| Secrets | `pg-erp-app` (usuario de aplicación: `username`, `password`, `uri`, `jdbc-uri`...), `pg-erp-superuser` (si se habilita), certificados `pg-erp-ca`, `pg-erp-server`, `pg-erp-replication` | Credenciales y TLS |
| PodDisruptionBudgets | Para primario y réplicas | Mantenimientos de nodos |
| ConfigMaps / PodMonitor | Métricas | Monitorización |

### 2.3 Etiquetas importantes

| Etiqueta | Valor |
|---|---|
| `cnpg.io/cluster` | Nombre del clúster |
| `cnpg.io/instanceName` | Nombre de la instancia |
| `cnpg.io/instanceRole` | `primary` / `replica` (usada por los Services) |
| `cnpg.io/podRole` | `instance` / `pooler` |

---

## 3. Arquitectura

### 3.1 Componentes

```text
 Operador (Deployment cnpg-controller-manager)
   │  observa Cluster/Backup/Pooler...; crea Pods, PVC, Services, Secrets;
   │  decide failover/switchover; coordina actualizaciones
   ▼
 Pod pg-erp-N
   └── instance manager (PID 1)                 ← binario del operador dentro de la imagen
         ├── arranca y supervisa postgres (proceso hijo)
         ├── genera postgresql.conf / pg_hba.conf a partir del Cluster
         ├── expone /healthz, /readyz (probes) y métricas (:9187)
         ├── archivado de WAL (barman-cloud-wal-archive o plugin)
         └── informa de su estado (LSN, rol) al operador vía API de Kubernetes/HTTP
```

Características del diseño:

| Decisión | Consecuencia |
|---|---|
| **Sin StatefulSets**: el operador gestiona Pods y PVC directamente | Control fino (qué instancia recrear, PVC por instancia, números de instancia no reutilizados) |
| **Sin Patroni ni DCS externo** | La API de Kubernetes es la fuente de verdad; el operador decide los failovers |
| **Instance manager** como PID 1 | Gestión de señales, configuración, probes y archivado integrados |
| **Replicación en streaming nativa** con slots gestionados | Las réplicas usan slots de replicación sincronizados (HA de slots) |

### 3.2 Alta disponibilidad

- **Failover automático**: si el primario deja de estar sano, el operador elige la réplica con el **LSN más avanzado**, la promueve, actualiza la etiqueta de rol (el Service `-rw` la sigue) y reconfigura las demás réplicas. `failoverDelay` permite esperar unos segundos antes de actuar.
- **Antiguo primario**: al volver, el instance manager detecta que ya no es primario y lo reincorpora como réplica (con `pg_rewind` si es necesario).
- **Replicación síncrona** configurable (`spec.postgresql.synchronous` con método `any`/`first` y número de réplicas, en versiones recientes; en versiones anteriores, `minSyncReplicas`/`maxSyncReplicas`), con opciones para priorizar la disponibilidad o la durabilidad (S44D4).
- **Switchover** planificado con el plugin (`kubectl cnpg promote`).
- **Actualizaciones**: `primaryUpdateStrategy: unsupervised` (automático) o `supervised` (el DBA decide cuándo cambiar el primario); `primaryUpdateMethod: switchover` o `restart`.

### 3.3 Backups y recuperación

| Mecanismo | Descripción |
|---|---|
| **Barman Cloud** (almacenamiento de objetos: S3, Azure Blob, GCS, compatibles) | Archivado continuo de WAL + copias base; PITR |
| Integración Barman Cloud **dentro del `Cluster`** (`spec.backup.barmanObjectStore`) | Método clásico; **declarado obsoleto** en versiones recientes (1.26+) en favor del plugin |
| **Plugin Barman Cloud** (CNPG-I) con un recurso `ObjectStore` | Método recomendado en versiones recientes |
| **Instantáneas de volumen** (`method: volumeSnapshot`) | Backups rápidos a nivel de almacenamiento (CSI), con WAL archivado para PITR |
| **Recuperación** | Un **clúster nuevo** con `bootstrap.recovery` desde un backup/almacén (con `recoveryTarget` para PITR) o desde instantáneas |
| **`bootstrap.pg_basebackup`** | Clonar desde otro PostgreSQL en ejecución (migraciones) |
| **Importación lógica** (`bootstrap.initdb.import`) | Migrar bases de datos (incluso entre versiones mayores) desde otro servidor |

### 3.4 Recuperación ante desastres: clústeres réplica

Un **clúster réplica** (`spec.replica.enabled: true`) en otra región o en otro clúster de Kubernetes se alimenta del primario mediante streaming y/o del archivo de WAL en el almacenamiento de objetos. Tiene un "primario designado" que es en realidad una réplica en cascada; en un desastre se **promueve** (cambiando la configuración del CR) para convertirse en el clúster principal (S50D5, S51). Versiones recientes ofrecen una **topología distribuida** que facilita los switchovers controlados entre regiones.

---

## 4. Funcionamiento interno

### 4.1 Creación de un clúster

1. El operador valida el `Cluster` (webhook) y crea los Secrets (credenciales y certificados).
2. Crea el PVC y un **Job de inicialización** (`initdb`, recuperación o `pg_basebackup`) para la primera instancia.
3. Arranca el Pod de la primera instancia (primario).
4. Para cada réplica: crea el PVC, un Job que clona el primario (`pg_basebackup`, o desde instantánea), y arranca el Pod como réplica.
5. Crea los Services, PDB y, si se pide, el PodMonitor.
6. Actualiza el `status` (`Cluster in healthy state`).

### 4.2 Configuración declarativa

- Los parámetros se declaran en `spec.postgresql.parameters`; el operador genera la configuración y la aplica: **recarga** si el parámetro es dinámico, **reinicio rolling** si requiere reinicio.
- Algunos parámetros están **gestionados por el operador** (por ejemplo, los relacionados con la replicación, el archivado, `listen_addresses`, rutas) y no se pueden fijar.
- `ALTER SYSTEM` está **deshabilitado por defecto** (versiones recientes), para que la configuración solo cambie por el CR.
- `pg_hba` se declara en `spec.postgresql.pg_hba` (las reglas del operador para replicación y su usuario se añaden automáticamente).
- **Roles declarativos** (`spec.managed.roles`) y **bases de datos declarativas** (`Database`) en versiones recientes.

### 4.3 Probes

El instance manager expone endpoints de salud propios: la readiness refleja si PostgreSQL acepta conexiones (y, en réplicas, su estado); la liveness comprueba el instance manager (no reinicia PostgreSQL durante una recuperación larga, S58D2). La startup probe tiene un tiempo configurable (`startDelay`). Versiones recientes añaden comprobaciones adicionales (por ejemplo, aislamiento del primario respecto a la API) y configuración de las probes en el CR.

### 4.4 Actualizaciones de versión

| Tipo | Procedimiento |
|---|---|
| **Menor** (17.1 → 17.2) | Cambiar `imageName` (o el catálogo): actualización *rolling* (réplicas, luego switchover o reinicio del primario) |
| **Mayor** | Versiones recientes (1.26+) admiten actualización mayor **in situ** cambiando a una imagen de otra versión mayor (con `pg_upgrade`, con parada); alternativamente, **clúster nuevo** con importación lógica o replicación lógica declarativa para minimizar la parada |
| **Del operador** | Al actualizar el operador, los Pods se actualizan para usar el nuevo instance manager (de forma *rolling* o en caliente según configuración) |

---

## 5. Conceptos técnicos importantes

### 5.1 El plugin `kubectl cnpg`

| Comando | Función |
|---|---|
| `kubectl cnpg status <cluster>` | Estado completo: primario, réplicas, lag, slots, archivado de WAL, backups, certificados |
| `kubectl cnpg promote <cluster> <instancia>` | Switchover a una instancia concreta |
| `kubectl cnpg restart <cluster> [instancia]` | Reinicio *rolling* (o de una instancia) |
| `kubectl cnpg reload <cluster>` | Recargar la configuración |
| `kubectl cnpg backup <cluster>` | Backup bajo demanda |
| `kubectl cnpg psql <cluster>` | Abrir `psql` en el primario (o una réplica con `--replica`) |
| `kubectl cnpg fencing on\|off <cluster> [instancia]` | **Aislar** instancias (PostgreSQL detenido, Pod en marcha) para investigar (día 5) |
| `kubectl cnpg hibernate on\|off <cluster>` | Detener el clúster conservando los PVC |
| `kubectl cnpg maintenance set\|unset` | Ventana de mantenimiento de nodos |
| `kubectl cnpg destroy <cluster> <instancia>` | Eliminar una instancia y sus PVC (se recrea desde el primario) |
| `kubectl cnpg report operator\|cluster` | Recoger información de diagnóstico |

### 5.2 Mantenimiento de nodos

- Los PDB del clúster impiden vaciar a la vez nodos con varias instancias.
- Al vaciar el nodo del primario, el operador hace **switchover** antes.
- `nodeMaintenanceWindow` (`inProgress`, `reusePVC`) indica si durante el mantenimiento se espera a que el nodo vuelva (reutilizando el PVC, útil con almacenamiento local) o se recrea la instancia en otro nodo.

### 5.3 Seguridad

- **TLS** obligatorio entre instancias y disponible para clientes, con certificados generados por el operador o proporcionados por el usuario (cert-manager).
- Acceso de **superusuario deshabilitado por defecto** (`enableSuperuserAccess: false`).
- Usuario de aplicación y base de datos creados en `bootstrap.initdb`; Secret `-app` listo para las aplicaciones.
- Imágenes mínimas (variantes *minimal*/*standard* según versión) y ejecución sin root.

### 5.4 Monitorización

- Exporter integrado en el instance manager (puerto 9187) con métricas por defecto y **consultas personalizadas** desde ConfigMaps/Secrets.
- `spec.monitoring.enablePodMonitor: true` crea un PodMonitor para Prometheus Operator (semana 60).
- El `status` del Cluster y los eventos complementan las métricas.

---

## 6. Ejemplos ilustrativos

### 6.1 Clúster de producción (ejemplo comentado)

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg-erp
  namespace: bases-datos
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:17.2
  primaryUpdateStrategy: unsupervised
  primaryUpdateMethod: switchover

  postgresql:
    parameters:
      shared_buffers: "4GB"
      max_connections: "300"
      work_mem: "16MB"
      log_min_duration_statement: "500"
      pg_stat_statements.max: "10000"
    shared_preload_libraries: [pg_stat_statements]
    pg_hba:
      - hostssl erp app 10.244.0.0/16 scram-sha-256
    synchronous:                       # versiones recientes
      method: any
      number: 1
      dataDurability: required

  bootstrap:
    initdb:
      database: erp
      owner: app
      dataChecksums: true

  storage:
    storageClass: ssd-db
    size: 200Gi
  walStorage:
    storageClass: ssd-db
    size: 50Gi

  resources:
    requests: { cpu: "4", memory: 16Gi }
    limits:   { cpu: "4", memory: 16Gi }

  affinity:
    enablePodAntiAffinity: true
    podAntiAffinityType: required
    topologyKey: kubernetes.io/hostname
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels: { cnpg.io/cluster: pg-erp }

  monitoring:
    enablePodMonitor: true

  plugins:                              # backups con el plugin Barman Cloud (versiones recientes)
    - name: barman-cloud.cloudnative-pg.io
      isWALArchiver: true
      parameters:
        barmanObjectName: backups-erp
```

```yaml
apiVersion: barmancloud.cnpg.io/v1
kind: ObjectStore
metadata:
  name: backups-erp
  namespace: bases-datos
spec:
  retentionPolicy: "30d"
  configuration:
    destinationPath: s3://backups-bd/pg-erp/
    s3Credentials:
      accessKeyId:     { name: backups-s3, key: ACCESS_KEY_ID }
      secretAccessKey: { name: backups-s3, key: ACCESS_SECRET_KEY }
    wal:  { compression: gzip }
    data: { compression: gzip }
```

**Qué representa:** un clúster de tres instancias en nodos y zonas distintos:

- **Replicación síncrona** con al menos una réplica confirmando.
- Datos y WAL en **volúmenes separados**, con recursos de clase Guaranteed y parámetros ajustados a ellos.
- Checksums de datos y TLS por defecto.
- **Archivado continuo** de WAL y backups en almacenamiento de objetos con retención de 30 días.

Los nombres de los campos (`synchronous`, `plugins`, `ObjectStore`) dependen de la versión del operador y del plugin. En versiones anteriores, los backups se declaran en `spec.backup.barmanObjectStore`.

### 6.2 Backups programados y bajo demanda

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: pg-erp-diario
  namespace: bases-datos
spec:
  schedule: "0 15 1 * * *"          # segundos minutos horas día mes día_semana → 01:15:00 diario
  backupOwnerReference: self
  cluster: { name: pg-erp }
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
```

```bash
kubectl cnpg backup pg-erp -n bases-datos --method plugin --plugin-name barman-cloud.cloudnative-pg.io
kubectl -n bases-datos get backups
# NAME                    AGE   CLUSTER   METHOD   PHASE       ERROR
# pg-erp-diario-20261215  8h    pg-erp    plugin   completed
```

**Qué representa:** copias base diarias (el WAL se archiva continuamente) y un backup puntual antes de un cambio importante. La expresión cron tiene **seis** campos (empieza por los segundos), a diferencia del cron clásico (S53D5).

### 6.3 Restauración PITR en un clúster nuevo

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg-erp-restaurado
  namespace: bases-datos
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:17.2
  storage: { storageClass: ssd-db, size: 200Gi }
  bootstrap:
    recovery:
      source: origen
      recoveryTarget:
        targetTime: "2026-12-15 10:42:00.000000+01"
  externalClusters:
    - name: origen
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: backups-erp
          serverName: pg-erp
```

**Qué representa:** la recuperación a un instante (por ejemplo, justo antes de un borrado accidental, S41D2) se hace creando un **clúster nuevo** que restaura la copia base y aplica el WAL hasta el objetivo. El clúster original sigue intacto para comparar o extraer datos. Es la base de las pruebas de restauración automatizadas (S52D2). Los campos de `externalClusters` dependen del método de backup y de la versión.

### 6.4 Pooler PgBouncer gestionado

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Pooler
metadata:
  name: pg-erp-pooler-rw
  namespace: bases-datos
spec:
  cluster: { name: pg-erp }
  instances: 2
  type: rw
  pgbouncer:
    poolMode: transaction
    parameters:
      max_client_conn: "2000"
      default_pool_size: "50"
```

**Qué representa:** dos réplicas de PgBouncer en modo transacción delante del primario, con su propio Service (`pg-erp-pooler-rw`); las aplicaciones conectan al pooler en lugar de directamente a la base de datos (S50D3).

### 6.5 Operación diaria con el plugin

```bash
kubectl cnpg status pg-erp -n bases-datos
# Cluster Summary
# Primary instance:  pg-erp-1
# Status:            Cluster in healthy state
# Instances:         3   Ready instances: 3
# Continuous Backup status: First Point of Recoverability: 2026-11-15T01:15:22Z
#                           Working WAL archiving: OK
# Streaming Replication status
# Name      Sent LSN    Write LSN   Flush LSN   Replay LSN  ...  Sync State
# pg-erp-2  3/5A0001C8  3/5A0001C8  3/5A0001C8  3/5A0001C8       quorum
# pg-erp-3  3/5A0001C8  3/5A0001C8  3/5A0001C8  3/5A0001C8       quorum

kubectl cnpg promote pg-erp pg-erp-2 -n bases-datos        # switchover planificado
kubectl cnpg psql pg-erp -n bases-datos -- -c "SELECT pg_is_in_recovery()"
```

**Qué representa:** de un vistazo, el estado de la HA, la replicación, el archivado y el primer punto recuperable (equivalente a `patronictl list` + `pgbackrest info`), y operaciones como el switchover con un único comando. El formato de salida varía entre versiones.

---

## 7. CloudNativePG frente a la arquitectura clásica

| Aspecto | Servidores (Patroni + etcd + pgBackRest, S46) | CloudNativePG |
|---|---|---|
| DCS | etcd/Consul externos | API de Kubernetes |
| Gestor de HA | Patroni en cada nodo | Operador + instance manager |
| Enrutamiento al primario | HAProxy + API de Patroni / VIP | Service `-rw` con etiqueta de rol |
| Backups | pgBackRest/Barman con timers | Barman Cloud (plugin) / instantáneas, `ScheduledBackup` |
| PITR | Restaurar sobre un servidor | Clúster nuevo con `bootstrap.recovery` |
| Configuración | Plantillas + Ansible / Patroni dinámico | `spec.postgresql` del Cluster |
| Pooler | PgBouncer instalado y configurado | `Pooler` |
| DR | Standby cluster de Patroni / réplica remota | Clúster réplica (`spec.replica`) |
| Oracle | — | No aplica (operador específico de Oracle, S59D1) |

---

## 8. Enfoque profesional DBA

- **Declarar todo en el `Cluster`** (parámetros, `pg_hba`, roles, bases de datos) y gestionarlo por GitOps; `ALTER SYSTEM` deshabilitado.
- **Configurar la HA** conscientemente: número de instancias, reparto por zonas, sincronía (durabilidad frente a disponibilidad).
- **Backups con el método recomendado** para la versión (plugin Barman Cloud), almacenamiento externo, retención, cifrado; **probar** la recuperación con clústeres nuevos.
- **Usar `Pooler`** para las aplicaciones.
- **Operar con el plugin** (`status`, `promote`, `fencing`, `report`) y supervisar el `status` y las métricas.
- **Planificar actualizaciones** (menores *rolling*, mayores con el método adecuado, del operador con pruebas).
- **Clústeres réplica** para DR entre regiones.

---

## 9. Consideraciones técnicas

- **La integración de Barman Cloud dentro del `Cluster`** está obsoleta en versiones recientes: planificar la migración al plugin.
- **La expresión de `ScheduledBackup`** tiene seis campos (segundos).
- **Algunos parámetros** son gestionados por el operador y no pueden fijarse.
- **El failover** depende de la API de Kubernetes y del operador en ejecución.
- **Los números de instancia** no se reutilizan: una instancia recreada recibe un número nuevo.
- **Las actualizaciones mayores in situ** implican parada; valorar alternativas con replicación lógica.
- **Los campos del CR** cambian entre versiones: leer las notas de versión.

---

## 10. Resumen conceptual

- **CloudNativePG** es un operador de PostgreSQL **nativo de Kubernetes**: sin StatefulSets, sin Patroni, sin DCS externo; la **API de Kubernetes** es la fuente de verdad y un **instance manager** gestiona cada Pod.
- Recursos: **`Cluster`**, **`Backup`**, **`ScheduledBackup`**, **`Pooler`**, **`Database`**, catálogos de imágenes; crea Pods, PVC, Services `-rw/-ro/-r`, Secrets, certificados y PDB.
- **HA**: failover automático a la réplica más avanzada, sincronía configurable, switchover con `kubectl cnpg promote`, actualizaciones *rolling*.
- **Backups**: Barman Cloud (plugin en versiones recientes) e instantáneas; **PITR** creando clústeres nuevos; **clústeres réplica** para DR.
- **Operación**: plugin `kubectl cnpg` (status, promote, fencing, hibernate, report), monitorización integrada.

---

## 11. Referencias y documentación

- [CloudNativePG — Documentación](https://cloudnative-pg.io/documentation/current/)
- [CloudNativePG — Architecture](https://cloudnative-pg.io/documentation/current/architecture/)
- [CloudNativePG — Replication (synchronous replicas)](https://cloudnative-pg.io/documentation/current/replication/)
- [CloudNativePG — Backup and Recovery](https://cloudnative-pg.io/documentation/current/backup/)
- [CloudNativePG — Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/)
- [CloudNativePG — Connection Pooling (Pooler)](https://cloudnative-pg.io/documentation/current/connection_pooling/)
- [CloudNativePG — kubectl plugin](https://cloudnative-pg.io/documentation/current/kubectl-plugin/)
- [CloudNativePG — Replica clusters](https://cloudnative-pg.io/documentation/current/replica_cluster/)
- [Barman — Documentación](https://docs.pgbarman.org/)

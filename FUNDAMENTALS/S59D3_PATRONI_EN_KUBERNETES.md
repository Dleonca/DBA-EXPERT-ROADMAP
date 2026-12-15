# Semana 59 · Día 3 — Contenedores, orquestación y monitoreo: Patroni en Kubernetes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Patroni ejecutándose en Kubernetes: la API de Kubernetes como DCS, etiquetas de rol, Services y operadores basados en Patroni
> **Tecnologías:** Patroni 3.x/4.x (en Patroni 4 el rol del líder se denomina `primary` en lugar de `master` en varios lugares), imagen Spilo (Zalando), Zalando Postgres Operator, Crunchy PGO, Percona y StackGres; Kubernetes 1.29+.

---

## 1. Introducción

### 1.1 Definición

**Patroni** (S46D1) es un gestor de alta disponibilidad para PostgreSQL que, en cada nodo, supervisa la instancia local y compite por un **bloqueo de líder** en un almacén de configuración distribuida (**DCS**). En Kubernetes, Patroni puede usar **la propia API de Kubernetes como DCS** (en lugar de etcd, Consul o ZooKeeper externos), guardando el líder y la configuración del clúster en objetos de Kubernetes y **etiquetando los Pods** con su rol para que los **Services** dirijan el tráfico al primario.

### 1.2 Propósito

- Reutilizar en Kubernetes un gestor de HA **maduro y probado**, con el mismo comportamiento y las mismas herramientas (`patronictl`, API REST) que en servidores tradicionales.
- Eliminar la necesidad de un clúster etcd dedicado para la base de datos.
- Entender la base de varios **operadores** (Zalando, Crunchy PGO, Percona, StackGres), que ejecutan Patroni dentro de cada Pod.

### 1.3 Importancia y contexto

El día 2 mostró CloudNativePG, que **no** usa Patroni. Muchos clústeres PostgreSQL en Kubernetes, en cambio, usan Patroni, directamente o a través de un operador. Esta lección conecta lo aprendido sobre Patroni (S46, S50) con los objetos de Kubernetes (S58): StatefulSets, Services, Endpoints, ConfigMaps, RBAC.

---

## 2. Fundamentos y conceptos

### 2.1 La API de Kubernetes como DCS

| Información que Patroni guarda en el DCS | Objeto de Kubernetes |
|---|---|
| **Clave de líder** (quién es el primario, con TTL) | Un objeto **Endpoints** (modo `use_endpoints: true`) o un **ConfigMap** `<scope>-leader` (modo ConfigMaps), con anotaciones (`leader`, `acquireTime`, `renewTime`, `ttl`) |
| **Configuración dinámica del clúster** | ConfigMap/Endpoints `<scope>-config` |
| **Historial** y estado de inicialización | Anotaciones en el objeto de configuración |
| **Estado de cada miembro** | Anotaciones en el propio **Pod** (`status`: rol, LSN, estado, URL de la API...) |
| **Failover/switchover pendiente** | `<scope>-failover` |
| **Slots y sincronía** | `<scope>-sync`, anotaciones |

La exclusión mutua se apoya en la **concurrencia optimista** de la API (actualizaciones condicionadas por `resourceVersion`), respaldada por el etcd del clúster de Kubernetes: solo un miembro puede renovar con éxito la clave de líder.

### 2.2 Modos: Endpoints o ConfigMaps

| Modo | Funcionamiento | Consideraciones |
|---|---|---|
| **`use_endpoints: true`** | El líder se guarda en un objeto Endpoints que coincide con el **Service del primario** (sin selector): al renovar el líder, Patroni escribe también **su IP** en esos Endpoints | El Service del primario apunta siempre al líder sin depender de etiquetas; requiere permisos sobre Endpoints |
| **ConfigMaps** (por defecto) | El líder se guarda en un ConfigMap; el Service del primario usa un **selector de etiquetas** de rol | Requiere que Patroni actualice la etiqueta de rol del Pod |

### 2.3 Etiquetas de rol

Patroni etiqueta su Pod con el rol actual (configurable):

| Parámetro (`kubernetes:`) | Función |
|---|---|
| `labels` | Etiquetas que identifican los objetos del clúster (por ejemplo, `application: spilo`) |
| `scope_label` | Etiqueta con el nombre del clúster (`cluster-name` por defecto) |
| `role_label` | Nombre de la etiqueta de rol (`role` por defecto) |
| `leader_label_value` / `follower_label_value` / `standby_leader_label_value` | Valores de la etiqueta según el rol (en Patroni 4 el valor por defecto del líder es `primary`; antes, `master`) |
| `tmp_role_label` | Etiqueta temporal durante transiciones (versiones recientes) |

Un Service con selector `role: primary` (o el valor configurado) y la etiqueta de clúster dirige el tráfico al líder; uno con `role: replica` a las réplicas (S58D3).

### 2.4 Configuración de Patroni para Kubernetes

```yaml
# patroni.yml (fragmento)
scope: pg-erp
name: pg-erp-0                       # normalmente el nombre del Pod (variable PATRONI_NAME)
kubernetes:
  namespace: bases-datos
  labels: { application: patroni, cluster-name: pg-erp }
  scope_label: cluster-name
  role_label: role
  use_endpoints: true
  pod_ip: 10.244.1.23                # normalmente desde la variable PATRONI_KUBERNETES_POD_IP (Downward API)
  ports: [{ name: postgresql, port: 5432 }]
restapi:
  listen: 0.0.0.0:8008
  connect_address: 10.244.1.23:8008
postgresql:
  listen: 0.0.0.0:5432
  connect_address: 10.244.1.23:5432
  data_dir: /home/postgres/pgdata/pgroot/data
```

Casi todo se configura mediante **variables de entorno** (`PATRONI_KUBERNETES_NAMESPACE`, `PATRONI_KUBERNETES_LABELS`, `PATRONI_KUBERNETES_USE_ENDPOINTS`, `PATRONI_KUBERNETES_POD_IP`, `PATRONI_SCOPE`, `PATRONI_NAME`...) inyectadas en la plantilla del Pod con la **Downward API** (nombre e IP del Pod).

---

## 3. Arquitectura

### 3.1 Clúster Patroni en Kubernetes (sin operador)

```text
 Namespace bases-datos
 ├── ServiceAccount "patroni" + Role/RoleBinding (permisos sobre pods, endpoints/configmaps, services)
 ├── StatefulSet "pg-erp" (3 réplicas) → Pods pg-erp-0, pg-erp-1, pg-erp-2
 │     cada Pod: contenedor con Patroni + PostgreSQL (por ejemplo, imagen Spilo)
 │               Patroni: API REST :8008, gestiona PostgreSQL :5432
 │               PVC de datos por Pod (volumeClaimTemplates)
 ├── Service "pg-erp"          (primario)  → Endpoints gestionados por Patroni (use_endpoints)
 │                                           o selector {cluster-name: pg-erp, role: primary}
 ├── Service "pg-erp-repl"     (réplicas)  → selector {cluster-name: pg-erp, role: replica}
 ├── Service "pg-erp-config"   (headless, para el objeto de configuración)
 └── Endpoints/ConfigMaps "pg-erp", "pg-erp-config", "pg-erp-sync"...  ← DCS
```

### 3.2 RBAC necesario

| Recurso | Verbos | Motivo |
|---|---|---|
| `endpoints` (o `configmaps`) | get, list, watch, create, update, patch, delete | Clave de líder y configuración en el DCS |
| `pods` | get, list, watch, patch, update | Anotaciones de estado y etiquetas de rol |
| `services` | create (y get) | Crear el Service asociado a los Endpoints del líder (según modo) |

Sin estos permisos, Patroni no puede tomar ni renovar el liderazgo: los errores aparecen en sus logs (`403 Forbidden`).

### 3.3 Spilo y el operador de Zalando

- **Spilo** es la imagen de Zalando que combina PostgreSQL (varias versiones mayores), **Patroni** y **WAL-G** (backups y archivado de WAL a almacenamiento de objetos), configurada por variables de entorno.
- El **Zalando Postgres Operator** crea, a partir de un CR `postgresql`, el StatefulSet de Spilo, los Services, los Secrets de usuarios, los PDB y la configuración de Patroni y de backups; la HA la gestiona **Patroni** dentro de los Pods.
- **Crunchy PGO** y **Percona** siguen un modelo similar con Patroni + **pgBackRest** (con un repositorio de backups y Jobs de backup gestionados por el operador).

### 3.4 Comparación con CloudNativePG

| Aspecto | Patroni en Kubernetes (directo u operadores basados en Patroni) | CloudNativePG |
|---|---|---|
| Quién decide el failover | **Patroni** en cada Pod (elección distribuida mediante la clave de líder) | El **operador** central |
| DCS | API de Kubernetes (Endpoints/ConfigMaps) o etcd | API de Kubernetes (estado del CR y Pods) |
| Gestión de Pods | StatefulSet | Pods y PVC directamente |
| Herramientas | `patronictl`, API REST de Patroni | `kubectl cnpg` |
| Continuidad sin el operador | La HA funciona aunque el operador esté caído (Patroni es autónomo) | El failover requiere el operador en ejecución |
| Experiencia previa | La misma que en servidores (S46) | Modelo propio |

---

## 4. Funcionamiento interno

### 4.1 Ciclo de HA de Patroni en Kubernetes

Cada `loop_wait` (10 s por defecto), cada Patroni:

1. Lee el estado del DCS (objetos de Kubernetes) y el de su PostgreSQL.
2. Si es el **líder**: renueva la clave de líder (actualización condicionada); si no puede renovarla antes del `ttl` (30 s por defecto), **se degrada** (deja de aceptar escrituras) para evitar split-brain.
3. Si **no hay líder** (clave caducada): los miembros sanos compiten; gana el más adecuado (lag dentro de `maximum_lag_on_failover`, sin `nofailover`, en el conjunto síncrono si aplica), que se **promueve**.
4. Actualiza sus anotaciones de estado y su **etiqueta de rol**; con `use_endpoints`, el líder escribe su IP en los Endpoints del Service del primario.
5. Las réplicas se reconfiguran para seguir al nuevo líder; el antiguo líder, al volver, se reincorpora (con `pg_rewind` si está habilitado).

### 4.2 Dependencia de la API de Kubernetes

| Situación | Comportamiento de Patroni |
|---|---|
| La API no responde temporalmente | El líder no puede renovar la clave: tras el `ttl`, **se degrada** (protección contra split-brain); el clúster queda sin primario hasta que la API vuelve |
| Modo **failsafe** (`failsafe_mode: true`, Patroni 3.0+) | Si el DCS no está accesible pero el líder puede comunicarse con **todos** los miembros por la API REST, se mantiene como primario |
| Particiones de red entre nodos | El líder aislado de la API se degrada; otro miembro con acceso a la API puede tomar el liderazgo |

Este es el mismo comportamiento que con etcd (S46D2, S46D5), con el plano de control de Kubernetes como DCS.

### 4.3 Recreación de Pods y StatefulSets

- Si se elimina un Pod, el StatefulSet lo recrea con el **mismo nombre** y el **mismo PVC**: Patroni arranca, detecta el estado de los datos y se reincorpora como réplica (o recupera el liderazgo si nadie lo tomó).
- Si un **nodo** falla, el Pod del StatefulSet no se recrea en otro nodo hasta que Kubernetes confirma que el Pod original ha terminado (S58D1); mientras, Patroni ya ha promovido otra instancia, por lo que el servicio continúa con dos instancias.
- `patronictl reinit` reconstruye una réplica desde el primario (por ejemplo, tras un error irrecuperable en sus datos).

### 4.4 Sidecars y backups

- En Spilo, **WAL-G** archiva el WAL (`archive_command`) y hace copias base periódicas al almacenamiento de objetos; la recuperación (clonado o PITR) se configura con variables de entorno de la imagen o desde el CR del operador.
- En PGO/Percona, **pgBackRest** con un repositorio (en volumen o almacenamiento de objetos) y Jobs de backup programados por el operador.

---

## 5. Conceptos técnicos importantes

### 5.1 Patroni en Kubernetes sin operador: cuándo

| Situación | Valoración |
|---|---|
| Equipo con experiencia profunda en Patroni que quiere control total | Viable, con mucha automatización propia (Helm/Ansible) |
| Laboratorio para entender el funcionamiento | Muy útil |
| Producción general | Mejor un **operador** (basado en Patroni o CloudNativePG): backups, usuarios, TLS, actualizaciones y DR integrados |

### 5.2 Operación con `patronictl` dentro de Kubernetes

| Tarea | Comando |
|---|---|
| Estado del clúster | `kubectl exec -it pg-erp-0 -- patronictl list` |
| Switchover | `kubectl exec -it pg-erp-0 -- patronictl switchover --leader pg-erp-0 --candidate pg-erp-1 --force` |
| Modo mantenimiento (sin failover automático) | `patronictl pause` / `patronictl resume` |
| Cambiar configuración dinámica | `patronictl edit-config` (o el CR del operador, que puede sobrescribirla) |
| Reconstruir una réplica | `patronictl reinit pg-erp pg-erp-2` |
| Historial de failovers | `patronictl history` |

Con un operador, los cambios de configuración deben hacerse **en el CR** del operador (que es el estado deseado); un cambio hecho con `patronictl edit-config` puede ser revertido por el operador (día 4).

### 5.3 Etiquetas y Services: errores frecuentes

| Error | Consecuencia |
|---|---|
| Cambiar el valor de la etiqueta del líder (`master` → `primary`) al actualizar Patroni sin actualizar los selectores de los Services | El Service del primario queda **sin endpoints** |
| Editar etiquetas de rol a mano | Tráfico al Pod equivocado hasta el siguiente ciclo de Patroni |
| Service del primario con selector **y** `use_endpoints` | Conflicto entre los endpoints calculados por Kubernetes y los escritos por Patroni (el Service para `use_endpoints` debe ser **sin selector**) |
| Falta de RBAC | Patroni no puede tomar el liderazgo ni etiquetar el Pod |

### 5.4 Spilo y la configuración por variables

Las imágenes como Spilo se configuran casi por completo con variables de entorno (`SCOPE`, `PGVERSION`, `WAL_S3_BUCKET`, `USE_WALG_BACKUP`, `BACKUP_SCHEDULE`...); un operador genera esas variables a partir del CR. Conviene consultar la documentación de la imagen para entender qué hace cada variable y cuál es el comportamiento por defecto (por ejemplo, programación de backups y retención).

---

## 6. Ejemplos ilustrativos

### 6.1 RBAC para Patroni

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: { name: patroni, namespace: bases-datos }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: patroni, namespace: bases-datos }
rules:
  - apiGroups: [""]
    resources: [endpoints, configmaps]
    verbs: [get, list, watch, create, update, patch, delete, deletecollection]
  - apiGroups: [""]
    resources: [pods]
    verbs: [get, list, watch, patch, update]
  - apiGroups: [""]
    resources: [services]
    verbs: [create]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: patroni, namespace: bases-datos }
subjects: [{ kind: ServiceAccount, name: patroni, namespace: bases-datos }]
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: patroni }
```

**Qué representa:** los permisos mínimos para que Patroni use la API de Kubernetes como DCS y etiquete su Pod, restringidos al namespace del clúster.

### 6.2 StatefulSet con Patroni (fragmento)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: pg-erp, namespace: bases-datos }
spec:
  serviceName: pg-erp-config
  replicas: 3
  selector:
    matchLabels: { application: patroni, cluster-name: pg-erp }
  template:
    metadata:
      labels: { application: patroni, cluster-name: pg-erp }
    spec:
      serviceAccountName: patroni
      terminationGracePeriodSeconds: 120
      containers:
        - name: postgres
          image: ghcr.io/zalando/spilo-17:4.0-p2          # etiqueta ilustrativa
          ports:
            - { containerPort: 8008, name: patroni }
            - { containerPort: 5432, name: postgresql }
          env:
            - name: PATRONI_KUBERNETES_POD_IP
              valueFrom: { fieldRef: { fieldPath: status.podIP } }
            - name: PATRONI_KUBERNETES_NAMESPACE
              valueFrom: { fieldRef: { fieldPath: metadata.namespace } }
            - { name: PATRONI_KUBERNETES_LABELS, value: '{application: patroni, cluster-name: pg-erp}' }
            - { name: PATRONI_KUBERNETES_USE_ENDPOINTS, value: "true" }
            - { name: SCOPE, value: pg-erp }
            - name: PGPASSWORD_SUPERUSER
              valueFrom: { secretKeyRef: { name: pg-erp-credenciales, key: superuser } }
            - name: PGPASSWORD_STANDBY
              valueFrom: { secretKeyRef: { name: pg-erp-credenciales, key: replication } }
          readinessProbe:
            httpGet: { path: /readiness, port: 8008 }
            periodSeconds: 10
          volumeMounts:
            - { name: pgdata, mountPath: /home/postgres/pgdata }
  volumeClaimTemplates:
    - metadata: { name: pgdata }
      spec:
        accessModes: [ReadWriteOnce]
        storageClassName: ssd-db
        resources: { requests: { storage: 100Gi } }
```

**Qué representa:** un clúster de tres instancias en el que Patroni (en la imagen Spilo) obtiene su IP y namespace de la Downward API, usa la API de Kubernetes como DCS y expone su API REST, cuya ruta `/readiness` alimenta la readiness probe. Las variables de credenciales y la etiqueta de imagen son específicas de Spilo y de su versión; en producción, estos manifiestos los genera un operador.

### 6.3 Service del primario con `use_endpoints`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pg-erp                        # mismo nombre que el scope: Patroni escribe los Endpoints
  namespace: bases-datos
  labels: { application: patroni, cluster-name: pg-erp }
spec:
  type: ClusterIP
  ports: [{ name: postgresql, port: 5432, targetPort: 5432 }]
  # SIN selector: los Endpoints los gestiona Patroni (IP del líder)
---
apiVersion: v1
kind: Service
metadata: { name: pg-erp-repl, namespace: bases-datos }
spec:
  selector: { application: patroni, cluster-name: pg-erp, role: replica }
  ports: [{ name: postgresql, port: 5432, targetPort: 5432 }]
```

**Qué representa:** el Service del primario no selecciona Pods por etiqueta: Patroni actualiza sus Endpoints con la IP del líder al adquirir o renovar el liderazgo; el de réplicas usa la etiqueta de rol.

### 6.4 Observar el DCS en objetos de Kubernetes

```bash
kubectl -n bases-datos get endpoints pg-erp -o yaml | grep -A6 annotations
#   annotations:
#     acquireTime: "2026-12-15T08:02:11.512Z"
#     leader: pg-erp-1
#     optime: "56237498184"
#     renewTime: "2026-12-15T10:41:57.903Z"
#     ttl: "30"

kubectl -n bases-datos get pods -l cluster-name=pg-erp -L role
# NAME       READY   STATUS    ROLE
# pg-erp-0   1/1     Running   replica
# pg-erp-1   1/1     Running   primary        (o "master" en versiones anteriores de Patroni)
# pg-erp-2   1/1     Running   replica

kubectl -n bases-datos exec pg-erp-0 -- patronictl list
```

**Qué representa:** la clave de líder vive en las anotaciones del objeto Endpoints (con su renovación periódica), las etiquetas de rol en los Pods, y `patronictl` muestra la misma información que en un clúster en servidores.

### 6.5 Clúster con el operador de Zalando

```yaml
apiVersion: acid.zalan.do/v1
kind: postgresql
metadata:
  name: erp-pg-erp
  namespace: bases-datos
spec:
  teamId: erp
  numberOfInstances: 3
  postgresql:
    version: "17"
    parameters:
      shared_buffers: "2GB"
      max_connections: "200"
  volume: { size: 100Gi, storageClass: ssd-db }
  users:
    app_erp: []                   # crea el usuario y su Secret
  databases:
    erp: app_erp                  # base de datos y propietario
  patroni:
    synchronous_mode: true
    maximum_lag_on_failover: 33554432
  resources:
    requests: { cpu: "2", memory: 8Gi }
    limits:   { cpu: "2", memory: 8Gi }
```

**Qué representa:** el operador traduce este CR a un StatefulSet de Spilo con Patroni (incluida su configuración: modo síncrono, lag máximo para failover), Services, Secrets de usuarios y PDB. La sección `patroni` expone parámetros de Patroni directamente (S46D4). Los campos exactos dependen de la versión del operador.

---

## 7. Patroni en servidores frente a Patroni en Kubernetes

| Aspecto | Servidores (S46) | Kubernetes |
|---|---|---|
| DCS | etcd/Consul/ZooKeeper | API de Kubernetes (Endpoints/ConfigMaps) o etcd |
| Enrutamiento | HAProxy + API REST / VIP / vip-manager | Services (Endpoints del líder o selector de rol) |
| Identidad del nodo | Hostname | Nombre del Pod (StatefulSet) e IP por Downward API |
| Arranque/parada | systemd | Pod (probes, `terminationGracePeriodSeconds`) |
| Reconstrucción de una réplica | `patronictl reinit` | `patronictl reinit` o eliminar Pod y PVC (según el operador) |
| Configuración | `patroni.yml` + `edit-config` | Variables de entorno / CR del operador |

---

## 8. Enfoque profesional DBA

- **Entender cómo Patroni usa la API de Kubernetes** (clave de líder, anotaciones, etiquetas) para diagnosticar failovers.
- **Configurar RBAC mínimo** y verificarlo.
- **Elegir el modo** (`use_endpoints` o ConfigMaps) y diseñar los Services de forma coherente (sin selector para Endpoints gestionados; selectores de rol con el valor correcto según la versión de Patroni).
- **Preferir un operador basado en Patroni** para producción; usar Patroni directo para laboratorio o casos con automatización propia madura.
- **Cambiar la configuración en el CR** del operador, no con `patronictl edit-config`.
- **Probar** failovers, particiones de red y caídas de la API (y el modo failsafe) antes de producción.

---

## 9. Consideraciones técnicas

- **El valor de la etiqueta del líder** cambió (`master` → `primary`) en Patroni 4: revisar selectores al actualizar.
- **Sin acceso a la API**, el líder se degrada tras el `ttl` (salvo failsafe).
- **`use_endpoints`** requiere un Service sin selector con el nombre adecuado.
- **Los StatefulSets** no recrean Pods de nodos caídos automáticamente.
- **Las variables de las imágenes** (Spilo) y los campos de los operadores varían entre versiones.
- **El operador puede sobrescribir** cambios hechos directamente en Patroni.

---

## 10. Resumen conceptual

- **Patroni en Kubernetes** usa la **API de Kubernetes como DCS**: la clave de líder en **Endpoints** o **ConfigMaps** (anotaciones con TTL), el estado de cada miembro en anotaciones de su **Pod** y la **etiqueta de rol** en el Pod.
- **Services**: el del primario con **Endpoints gestionados por Patroni** (`use_endpoints`) o con **selector de rol**; el de réplicas con selector de rol.
- Requiere **RBAC** sobre endpoints/configmaps, pods y services; se configura con **variables de entorno** y la **Downward API**.
- El comportamiento de HA es el de siempre (renovación del líder, degradación sin DCS, failsafe, `pg_rewind`, `patronictl`).
- Base de los operadores **Zalando (Spilo + WAL-G)**, **Crunchy PGO** y **Percona (pgBackRest)**, **StackGres**; alternativa al modelo sin Patroni de CloudNativePG.

---

## 11. Referencias y documentación

- [Patroni — Using Patroni with Kubernetes](https://patroni.readthedocs.io/en/latest/kubernetes.html)
- [Patroni — YAML Configuration Settings (kubernetes)](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- [Patroni — Environment Configuration Settings](https://patroni.readthedocs.io/en/latest/ENVIRONMENT.html)
- [Patroni — DCS Failsafe Mode](https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html)
- [Patroni — Release notes (cambios de etiquetas en 4.0)](https://patroni.readthedocs.io/en/latest/releases.html)
- [Spilo (Zalando)](https://github.com/zalando/spilo)
- [Zalando Postgres Operator](https://postgres-operator.readthedocs.io/)
- [Crunchy PGO — High Availability](https://access.crunchydata.com/documentation/postgres-operator/latest)
- [Kubernetes — Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/)

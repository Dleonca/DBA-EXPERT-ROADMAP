# Semana 58 · Día 1 — Contenedores, orquestación y monitoreo: Kubernetes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Kubernetes: arquitectura, modelo declarativo y objetos principales desde la perspectiva del DBA
> **Tecnologías:** Kubernetes 1.29+ (las funciones evolucionan en cada versión; se indica cuando una depende de la versión), `kubectl`; distribuciones locales (kind, minikube, k3s) y gestionadas (EKS, AKS, GKE, OKE), OpenShift.

---

## 1. Introducción

### 1.1 Definición

**Kubernetes** (K8s) es una plataforma de código abierto para **orquestar contenedores** en un **clúster** de varias máquinas: decide en qué nodo se ejecuta cada contenedor, los mantiene en el estado deseado (los reinicia o los recoloca si fallan), los conecta en red, les proporciona almacenamiento persistente, configuración y secretos, y permite actualizarlos de forma controlada. Todo se describe de forma **declarativa** en objetos (normalmente YAML) que se envían a una **API**.

### 1.2 Propósito

Para el DBA, Kubernetes es relevante porque:

- Cada vez más organizaciones ejecutan **bases de datos en Kubernetes**, sobre todo PostgreSQL mediante **operadores** (CloudNativePG, Zalando Postgres Operator, Crunchy PGO, StackGres; semana 59).
- Las **aplicaciones** que usan las bases de datos se despliegan en Kubernetes: el DBA debe entender cómo se conectan, cómo escalan y cómo afectan a la base de datos (número de conexiones, reinicios, redes).
- Muchas **herramientas DBA** (exporters, poolers, trabajos de backup y mantenimiento) se ejecutan en el clúster.
- Los servicios de bases de datos gestionados y las plataformas internas se exponen cada vez más con APIs de estilo Kubernetes.

### 1.3 Importancia y contexto

La semana 57 mostró contenedores en un único anfitrión (Docker y Compose). Kubernetes lleva el mismo enfoque a **un clúster** con **autorreparación**, **planificación** y **almacenamiento distribuido**. Esta semana cubre Kubernetes (hoy), Pods (día 2), Services (día 3), Persistent Volumes (día 4) y ConfigMaps y Secrets (día 5); la semana 59 trata los operadores de PostgreSQL.

---

## 2. Fundamentos y conceptos

### 2.1 Modelo declarativo y reconciliación

```text
 Usuario / CI ──kubectl apply──► API server ──► etcd (estado deseado)
                                     │
                     Controladores observan el estado deseado y el real
                                     │
             ¿Coinciden? ── no ──► actúan (crear Pods, reprogramar, adjuntar volúmenes...)
                                     │
                                 bucle continuo (reconciliación)
```

- Se describe **qué** se quiere (3 réplicas de una aplicación, un volumen de 100 GiB), no **cómo** conseguirlo.
- Los **controladores** comparan continuamente el estado deseado con el real y actúan para converger.
- Si un nodo falla, los controladores recrean en otro nodo lo que se ejecutaba en él (según el tipo de objeto y las restricciones de almacenamiento).

Este es el mismo principio que la idempotencia de Ansible (S56D1), pero **continuo**.

### 2.2 Objetos principales

| Objeto | Función | Relevancia DBA |
|---|---|---|
| **Namespace** | Partición lógica del clúster (nombres, permisos, cuotas) | Separar bases de datos por equipo/entorno |
| **Pod** | Unidad mínima: uno o varios contenedores que comparten red y volúmenes (día 2) | La instancia de base de datos vive en un Pod |
| **Deployment** | Pods **sin estado** intercambiables, con actualizaciones *rolling* | Aplicaciones, PgBouncer, exporters |
| **StatefulSet** | Pods **con identidad estable** (nombre, red, volumen) y orden | Bases de datos (directamente o gestionadas por un operador) |
| **DaemonSet** | Un Pod por nodo | Agentes de logs/monitorización |
| **Job / CronJob** | Tareas que terminan / programadas | Backups lógicos, mantenimiento, informes |
| **Service** | Punto de acceso estable a un conjunto de Pods (día 3) | Conexión al primario, a las réplicas |
| **Ingress / Gateway** | Acceso HTTP(S) externo | Consolas web, APIs (no protocolos de base de datos en general) |
| **PersistentVolume / PersistentVolumeClaim / StorageClass** | Almacenamiento persistente (día 4) | Datos, WAL, backups |
| **ConfigMap / Secret** | Configuración y datos sensibles (día 5) | Parámetros, `pg_hba`, contraseñas, certificados |
| **PodDisruptionBudget** | Límite de Pods que pueden interrumpirse voluntariamente | Proteger el quórum y el primario durante mantenimientos de nodos |
| **NetworkPolicy** | Cortafuegos entre Pods | Restringir quién llega a la base de datos |
| **CustomResourceDefinition (CRD)** | Nuevos tipos de objeto | Los operadores definen `Cluster`, `Backup`, `postgresql`... (semana 59) |

### 2.3 Etiquetas y selectores

Las **etiquetas** (*labels*) son pares clave-valor en los objetos (`app: postgres`, `cluster: erp`, `role: primary`); los **selectores** eligen objetos por sus etiquetas. Son el mecanismo que conecta Services con Pods, Deployments con sus Pods, NetworkPolicies con sus destinos. Para bases de datos, un operador puede cambiar la etiqueta `role` de un Pod al promoverlo, y el Service del primario empezará a enviarle tráfico (día 3).

### 2.4 `kubectl`

| Comando | Función |
|---|---|
| `kubectl get <tipo> [-n ns] [-o wide\|yaml]` | Listar objetos |
| `kubectl describe <tipo> <nombre>` | Detalle y **eventos** (primera parada para diagnosticar) |
| `kubectl apply -f archivo.yaml` | Crear/actualizar de forma declarativa |
| `kubectl delete -f archivo.yaml` | Eliminar |
| `kubectl logs <pod> [-c contenedor] [--previous]` | Logs (del contenedor anterior tras un reinicio con `--previous`) |
| `kubectl exec -it <pod> -- <cmd>` | Ejecutar un comando (por ejemplo, `psql`) |
| `kubectl port-forward <pod\|svc> 5432:5432` | Túnel local para administración |
| `kubectl get events --sort-by=.lastTimestamp` | Eventos recientes |
| `kubectl diff -f archivo.yaml` | Diferencias antes de aplicar (similar a `--check --diff`) |
| `kubectl explain <tipo>.<campo>` | Documentación de los campos |

---

## 3. Arquitectura

### 3.1 Componentes del clúster

```text
 PLANO DE CONTROL
 ├── kube-apiserver        ← punto de entrada único (REST); autenticación, autorización, validación
 ├── etcd                  ← almacén clave-valor con consenso Raft: TODO el estado del clúster
 ├── kube-scheduler        ← elige nodo para cada Pod (recursos, afinidad, topología, volúmenes)
 ├── kube-controller-manager ← controladores (Deployment, StatefulSet, Node, Endpoints...)
 └── cloud-controller-manager ← integración con la nube (balanceadores, discos)

 NODOS DE TRABAJO (cada uno)
 ├── kubelet               ← agente: arranca Pods, ejecuta probes, informa del estado
 ├── container runtime     ← containerd / CRI-O (interfaz CRI)
 ├── kube-proxy            ← reglas de red para los Services (o equivalente del plugin de red)
 └── plugins CNI / CSI     ← red de Pods / almacenamiento
```

El clúster de **etcd** que usa Kubernetes es el mismo tipo de sistema de consenso que se estudió como DCS de Patroni (S46D2): requiere quórum, latencia baja y backups (sus copias de seguridad son, a su vez, responsabilidad de la plataforma).

### 3.2 Planificación de Pods de bases de datos

| Mecanismo | Uso para bases de datos |
|---|---|
| **requests / limits** de CPU y memoria | Reservar recursos; la memoria con `limit` = `request` evita expulsiones y da clase de calidad **Guaranteed** (día 2) |
| **Afinidad / antiafinidad de Pods** | No colocar dos instancias del mismo clúster en el mismo nodo |
| **Topology spread constraints** | Repartir las instancias entre zonas de disponibilidad |
| **Afinidad de nodo, taints y tolerations** | Reservar nodos dedicados (discos locales, más memoria) para bases de datos |
| **Topología de volúmenes** | Un disco zonal obliga a planificar el Pod en su zona (día 4) |
| **PriorityClass** | Evitar que las bases de datos sean desalojadas antes que cargas menos críticas |

### 3.3 Cargas sin estado y con estado

| Aspecto | Deployment (sin estado) | StatefulSet (con estado) |
|---|---|---|
| Nombres de Pods | Aleatorios (`app-7c9f-xk2l`) | Estables y ordinales (`pg-0`, `pg-1`, `pg-2`) |
| Almacenamiento | Compartido o ninguno | Un PVC propio por Pod (`volumeClaimTemplates`), que lo sigue si se recrea |
| Red | Intercambiables tras un Service | Nombre DNS estable por Pod (Service *headless*) |
| Orden | Sin orden | Creación, actualización y eliminación ordenadas (configurable) |
| Uso | Aplicaciones, poolers | Bases de datos, etcd, Kafka |

Un **StatefulSet** proporciona identidad y almacenamiento estables, pero **no** sabe nada de replicación, primario/réplica, failover ni backups: eso lo aporta un **gestor de HA** (Patroni) o un **operador** (semana 59).

### 3.4 Operadores

Un **operador** es un controlador personalizado que codifica el conocimiento operativo de un sistema (un "DBA automatizado"): define CRDs (por ejemplo, un objeto `Cluster` de PostgreSQL con número de instancias, versión, backups) y reconcilia continuamente: crea Pods y volúmenes, configura la replicación, gestiona failovers, backups, actualizaciones y certificados. Es la forma recomendada de ejecutar bases de datos en Kubernetes (semana 59).

---

## 4. Funcionamiento interno

### 4.1 Ciclo de creación de un Pod

1. `kubectl apply` envía el objeto al **API server**, que lo valida y lo guarda en **etcd**.
2. El controlador correspondiente (por ejemplo, StatefulSet) crea los objetos Pod (y PVC).
3. El **scheduler** asigna un nodo que cumpla los recursos, las afinidades y la topología del volumen.
4. El controlador de almacenamiento (CSI) **aprovisiona** y **adjunta** el volumen al nodo.
5. El **kubelet** del nodo descarga la imagen, monta volúmenes, ConfigMaps y Secrets, y arranca los contenedores a través del runtime.
6. El kubelet ejecuta las **probes** y comunica el estado; cuando el Pod está *Ready*, el Service lo incluye en sus destinos.

### 4.2 Fallo de un nodo

- El controlador de nodos marca el nodo como no disponible tras un tiempo sin latidos.
- Los Pods de **Deployments** se recrean rápidamente en otros nodos.
- Los Pods de **StatefulSets** **no** se recrean automáticamente en otro nodo mientras Kubernetes no esté seguro de que el Pod original ha muerto (para no tener dos Pods con la misma identidad escribiendo en el mismo volumen: el equivalente al *split-brain*, S46D5). Puede requerir intervención (eliminación forzada del Pod, o *node shutdown* gestionado/`out-of-service taint`) — y antes de forzar, confirmar que el nodo está realmente apagado.
- Para bases de datos, la **alta disponibilidad real** no proviene de esta recreación (lenta y dependiente del volumen), sino de **réplicas** de la base de datos con failover gestionado por Patroni o el operador.

### 4.3 Interrupciones voluntarias

Actualizaciones de nodos, vaciados (`kubectl drain`) y escalados del clúster expulsan Pods. Un **PodDisruptionBudget** (`maxUnavailable: 1`) impide que se expulsen varias instancias de un clúster de base de datos a la vez; los operadores además pueden hacer un **switchover** antes de expulsar el primario.

### 4.4 Seguridad del clúster

| Mecanismo | Función |
|---|---|
| **RBAC** | Quién puede hacer qué sobre qué objetos (por ejemplo, el equipo de aplicaciones no puede leer los Secrets de la base de datos) |
| **ServiceAccounts** | Identidad de los Pods frente a la API (los operadores y Patroni la usan) |
| **Pod Security Standards** | Restricciones de seguridad de los Pods por namespace (`restricted`, `baseline`) |
| **NetworkPolicies** | Tráfico permitido entre Pods (día 3) |
| **Cifrado de Secrets en etcd** | Configuración del clúster (día 5) |
| **Auditoría de la API** | Registro de acciones |

---

## 5. Conceptos técnicos importantes

### 5.1 ¿Bases de datos en Kubernetes?

| A favor | En contra / precauciones |
|---|---|
| Plataforma unificada con las aplicaciones | Complejidad añadida (red, almacenamiento, operador, Kubernetes) |
| Autoservicio y automatización (operadores) | El equipo necesita conocer **a la vez** la base de datos y Kubernetes |
| Infraestructura como código (YAML en Git, GitOps) | El almacenamiento debe ser fiable y con rendimiento predecible |
| Densidad y portabilidad entre nubes | Actualizaciones del clúster afectan a las bases de datos |
| Operadores maduros para PostgreSQL | Soporte de fabricantes (Oracle: opciones más limitadas; Oracle Database Operator for Kubernetes, condiciones de soporte y licencia) |

La decisión es organizativa y técnica; en ningún caso se ejecuta una base de datos de producción en Kubernetes **sin operador o gestor de HA**, **sin almacenamiento persistente adecuado** y **sin backups externos** probados.

### 5.2 Distribuciones para el DBA

| Uso | Opción |
|---|---|
| Laboratorio local | **kind** (Kubernetes en contenedores Docker), **minikube**, **k3s/k3d** |
| Producción en la nube | EKS (AWS), AKS (Azure), GKE (Google), OKE (Oracle) |
| Producción en centro de datos | Kubernetes *upstream* (kubeadm), **OpenShift**, Rancher/RKE2, Tanzu |

### 5.3 GitOps

El estado deseado (manifiestos YAML, configuración de los operadores, CRDs de bases de datos) se guarda en **Git** y una herramienta (Argo CD, Flux) lo aplica y mantiene sincronizado con el clúster. Los cambios en bases de datos (más réplicas, nueva versión, parámetros) se hacen por **pull request** (S55D3), con revisión y trazabilidad.

### 5.4 Diagnóstico básico

| Síntoma | Primer paso |
|---|---|
| Pod en `Pending` | `kubectl describe pod` → eventos: recursos insuficientes, PVC no enlazado, afinidad imposible |
| `CrashLoopBackOff` | `kubectl logs --previous`; configuración, permisos del volumen, contraseña |
| `OOMKilled` | `kubectl describe pod` (Last State); límites frente a parámetros de memoria |
| No conecta | Service y endpoints (`kubectl get endpointslices`), readiness, NetworkPolicy (día 3) |
| `ContainerCreating` prolongado | Adjuntar volumen (eventos de `FailedAttachVolume`/`FailedMount`) |

---

## 6. Ejemplos ilustrativos

### 6.1 Clúster de laboratorio con kind

```yaml
# kind-lab.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
    labels: { zona: a }
  - role: worker
    labels: { zona: b }
  - role: worker
    labels: { zona: c }
```

```bash
kind create cluster --name dba-lab --config kind-lab.yaml
kubectl get nodes -L zona
kubectl create namespace bases-datos
```

**Qué representa:** un clúster de cuatro nodos (uno de control y tres de trabajo con una etiqueta de "zona" simulada) en contenedores Docker, suficiente para practicar la planificación, el almacenamiento y los operadores de PostgreSQL.

### 6.2 Manifiesto mínimo: PostgreSQL de laboratorio con StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: pg-lab
  namespace: bases-datos
spec:
  serviceName: pg-lab                    # Service headless (día 3)
  replicas: 1
  selector:
    matchLabels: { app: pg-lab }
  template:
    metadata:
      labels: { app: pg-lab }
    spec:
      terminationGracePeriodSeconds: 120
      containers:
        - name: postgres
          image: postgres:17.2
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: pg-lab-credenciales, key: password }   # día 5
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          ports:
            - containerPort: 5432
          resources:
            requests: { cpu: "1", memory: 2Gi }
            limits:   { memory: 2Gi }
          volumeMounts:
            - name: datos
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:                  # día 4
    - metadata:
        name: datos
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 10Gi
```

**Qué representa:** la forma más básica de una base de datos en Kubernetes: identidad estable (`pg-lab-0`), un volumen persistente propio, recursos reservados y tiempo de parada amplio. `PGDATA` apunta a un subdirectorio porque algunos volúmenes contienen `lost+found` en su raíz y `initdb` exige un directorio vacío. **No** tiene réplicas, failover ni backups: útil para aprender, no para producción (semana 59).

### 6.3 Exploración y diagnóstico

```bash
kubectl apply -f pg-lab.yaml
kubectl -n bases-datos get statefulset,pod,pvc
kubectl -n bases-datos describe pod pg-lab-0 | sed -n '/Events/,$p'
kubectl -n bases-datos logs pg-lab-0
kubectl -n bases-datos exec -it pg-lab-0 -- psql -U postgres -c "SELECT version()"
kubectl -n bases-datos port-forward pod/pg-lab-0 15432:5432     # acceso local temporal para administración
```

**Qué representa:** el ciclo básico: aplicar, observar objetos y eventos, consultar logs, ejecutar el cliente dentro del Pod y abrir un túnel local sin exponer la base de datos.

### 6.4 PodDisruptionBudget para un clúster de base de datos

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: pg-erp-pdb
  namespace: bases-datos
spec:
  maxUnavailable: 1
  selector:
    matchLabels: { cluster: pg-erp }
```

**Qué representa:** durante el vaciado de nodos para mantenimiento, Kubernetes no expulsará más de una instancia del clúster `pg-erp` a la vez. (Los operadores suelen crear sus propios PDB.)

### 6.5 Antiafinidad y reparto por zonas

```yaml
# Fragmento de spec.template.spec de un StatefulSet de 3 instancias
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { cluster: pg-erp }
        topologyKey: kubernetes.io/hostname
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels: { cluster: pg-erp }
```

**Qué representa:** las instancias del mismo clúster nunca comparten nodo y se reparten entre zonas: un fallo de nodo o de zona no se lleva más de una instancia (el mismo principio que separar primario y standby en S47–S50).

---

## 7. PostgreSQL y Oracle en Kubernetes

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Madurez del ecosistema | Alta: varios operadores de código abierto y comerciales (CloudNativePG, Zalando, Crunchy PGO, StackGres, Percona) | Menor: **Oracle Database Operator for Kubernetes** (OraOperator) para bases de datos únicas, Autonomous y otras; despliegues sujetos a condiciones de soporte y licencia |
| Alta disponibilidad | Gestionada por el operador (replicación en streaming + failover) o Patroni con DCS Kubernetes | Data Guard gestionado por el operador en algunas configuraciones; RAC en Kubernetes no es un caso habitual |
| Imágenes | Oficiales y de los operadores | Oracle Container Registry |
| Uso típico | Producción en organizaciones con plataforma Kubernetes madura | Desarrollo/pruebas; producción con valoración específica |

---

## 8. Enfoque profesional DBA

- **Entender la arquitectura** de Kubernetes (API, etcd, scheduler, kubelet, controladores) para diagnosticar problemas de bases de datos en el clúster.
- **Usar StatefulSets** (directamente o vía operadores) para bases de datos; nunca Deployments para datos persistentes.
- **No confiar en la recreación de Pods como HA**: réplicas de base de datos + failover gestionado.
- **Planificar con cuidado**: requests/limits, antiafinidad, reparto por zonas, nodos dedicados, PDB.
- **Gestionar todo como código** (GitOps, PR).
- **Diagnosticar con `describe`, eventos y logs**.
- **Preferir operadores** para producción (semana 59) y mantener **backups externos** al clúster.

---

## 9. Consideraciones técnicas

- **Las APIs y funciones** de Kubernetes cambian entre versiones (algunas pasan de alfa a beta y a estables).
- **Los StatefulSets** no recrean un Pod en otro nodo mientras el nodo original no se considere apagado.
- **Las actualizaciones del clúster** (nodos, versión) implican expulsiones de Pods de bases de datos.
- **etcd** es crítico: su indisponibilidad detiene los cambios del clúster.
- **El acceso a la API** con permisos amplios permite leer Secrets y borrar volúmenes.
- **Los clústeres locales** (kind, minikube) no reproducen el almacenamiento ni la red de producción.

---

## 10. Resumen conceptual

- **Kubernetes** orquesta contenedores en un clúster con un **modelo declarativo** y **reconciliación continua**.
- Arquitectura: **API server**, **etcd**, **scheduler**, **controladores**; en los nodos, **kubelet**, **runtime**, **kube-proxy**, **CNI** y **CSI**.
- Objetos clave: **Namespace**, **Pod**, **Deployment**, **StatefulSet**, **Job/CronJob**, **Service**, **PV/PVC/StorageClass**, **ConfigMap/Secret**, **PDB**, **NetworkPolicy**, **CRD**.
- Para bases de datos: **StatefulSet** (identidad y volumen estables) + **operador o gestor de HA** (replicación, failover, backups); **planificación** con requests/limits, antiafinidad, zonas, PDB.
- La recreación de Pods **no es alta disponibilidad** de la base de datos; los **operadores** (semana 59) aportan el conocimiento operativo.

---

## 11. Referencias y documentación

- [Kubernetes — Documentación](https://kubernetes.io/es/docs/home/)
- [Kubernetes — Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes — StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes — Run a Replicated Stateful Application (tutorial)](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [Kubernetes — Disruptions and PodDisruptionBudget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Kubernetes — Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [kubectl — Quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [kind](https://kind.sigs.k8s.io/)
- [CloudNativePG](https://cloudnative-pg.io/)
- [Oracle Database Operator for Kubernetes](https://github.com/oracle/oracle-database-operator)

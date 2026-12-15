# Semana 58 · Día 2 — Contenedores, orquestación y monitoreo: Pods

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Pods en Kubernetes: ciclo de vida, probes, recursos, seguridad y su configuración para bases de datos
> **Tecnologías:** Kubernetes 1.29+ (los *sidecars* nativos y otras funciones dependen de la versión), containerd/CRI-O; imágenes de PostgreSQL y Oracle.

---

## 1. Introducción

### 1.1 Definición

Un **Pod** es la **unidad mínima de ejecución** de Kubernetes: un grupo de uno o varios **contenedores** que se planifican **juntos en el mismo nodo**, comparten el **namespace de red** (misma IP, se comunican por `localhost`) y pueden compartir **volúmenes**. Es efímero: un Pod no se "repara"; si falla irremediablemente, un controlador (StatefulSet, Deployment, operador) crea otro.

### 1.2 Propósito

Para una base de datos, el Pod es donde se ejecuta la instancia (PostgreSQL, Oracle), normalmente acompañada de contenedores auxiliares: **sidecars** (exporter de métricas, agente de backup, gestor de HA como Patroni en algunas arquitecturas) y **contenedores de inicialización** (preparar permisos, restaurar o clonar datos antes de arrancar). La configuración del Pod determina cómo arranca, cómo se comprueba su salud, cuántos recursos recibe, cómo se detiene y con qué privilegios se ejecuta.

### 1.3 Importancia y contexto

Muchos problemas de bases de datos en Kubernetes son problemas de **configuración del Pod**: una *liveness probe* que mata PostgreSQL durante una recuperación larga, un límite de memoria que provoca `OOMKilled`, un tiempo de gracia de 30 s que corta el checkpoint, o un `/dev/shm` insuficiente. Esta lección se apoya en Kubernetes (día 1) y en lo visto sobre contenedores (semana 57), y prepara Services (día 3) y almacenamiento (día 4).

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de contenedores en un Pod

| Tipo | Comportamiento | Ejemplo en bases de datos |
|---|---|---|
| **Contenedor principal** | Proceso de la aplicación | `postgres`, base de datos Oracle |
| **Init container** | Se ejecuta **antes** que los principales, en orden, hasta terminar con éxito | Ajustar permisos del volumen, restaurar desde un backup o clonar desde el primario (`pg_basebackup`) si el volumen está vacío |
| **Sidecar** | Acompaña al principal durante toda su vida | Exporter de métricas, agente de archivado de WAL, proxy |
| **Sidecar nativo** (init container con `restartPolicy: Always`, Kubernetes 1.29+ beta por defecto) | Arranca antes que el principal y se detiene después | Agentes que deben estar disponibles antes y durante la vida del contenedor principal |
| **Contenedor efímero** | Se añade a un Pod en ejecución para depurar (`kubectl debug`) | Herramientas de diagnóstico sin incluirlas en la imagen |

### 2.2 Ciclo de vida

| Fase del Pod | Significado |
|---|---|
| `Pending` | Aceptado, pero aún sin nodo asignado o descargando imágenes / montando volúmenes |
| `Running` | Asignado a un nodo y al menos un contenedor en ejecución |
| `Succeeded` | Todos los contenedores terminaron con éxito (Jobs) |
| `Failed` | Todos terminaron y alguno con error |
| `Unknown` | Sin comunicación con el nodo |

Estados de contenedor: `Waiting` (razones: `ContainerCreating`, `CrashLoopBackOff`, `ImagePullBackOff`), `Running`, `Terminated` (razón: `Completed`, `Error`, `OOMKilled`). **Condiciones** del Pod: `PodScheduled`, `Initialized`, `ContainersReady`, **`Ready`** (recibe tráfico de los Services).

### 2.3 Probes (comprobaciones de salud)

| Probe | Pregunta | Efecto si falla |
|---|---|---|
| **startupProbe** | ¿Ha terminado de arrancar? | Mientras no tiene éxito, las demás probes no se ejecutan; si se agota, el contenedor se reinicia |
| **readinessProbe** | ¿Puede recibir tráfico ahora? | El Pod se retira de los endpoints de los Services (**no** se reinicia) |
| **livenessProbe** | ¿Está vivo o bloqueado sin remedio? | El contenedor se **reinicia** |

Mecanismos: `exec` (comando, por ejemplo `pg_isready`), `tcpSocket`, `httpGet` (por ejemplo, la API de Patroni), `grpc`. Parámetros: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`.

### 2.4 Recursos y calidad de servicio

| Campo | Significado |
|---|---|
| `requests.cpu` / `requests.memory` | Cantidad **reservada**: el scheduler solo coloca el Pod en un nodo con esa capacidad libre |
| `limits.cpu` | Máximo de CPU: si se supera, el contenedor es **limitado** (*throttling*), no terminado |
| `limits.memory` | Máximo de memoria: si se supera, el contenedor es **terminado** (`OOMKilled`) |

| Clase QoS | Condición | Prioridad de expulsión ante presión de memoria del nodo |
|---|---|---|
| **Guaranteed** | requests = limits en CPU y memoria para todos los contenedores | La última en ser expulsada |
| **Burstable** | Algún request o limit, sin ser Guaranteed | Intermedia |
| **BestEffort** | Sin requests ni limits | La primera |

Para bases de datos: **Guaranteed** (o al menos memoria con request = limit) es la opción habitual.

---

## 3. Arquitectura: el Pod de una base de datos

### 3.1 Anatomía típica (PostgreSQL gestionado por un operador)

```text
 Pod "pg-erp-1"  (nodo worker-2, zona b)
 ├── initContainer "bootstrap"     → si el volumen está vacío: initdb, restauración o pg_basebackup
 ├── container "postgres"          → postgres (+ gestor de instancia del operador)
 │     ├── startupProbe   → hasta 1 h para recuperación tras caída
 │     ├── readinessProbe → ¿acepta conexiones / réplica con lag aceptable?
 │     ├── livenessProbe  → ¿responde el gestor de la instancia? (conservadora)
 │     ├── resources      → requests = limits (Guaranteed)
 │     └── volumeMounts   → /var/lib/postgresql/data (PVC), /dev/shm (emptyDir Memory),
 │                          configuración (ConfigMap), certificados y contraseñas (Secrets)
 ├── container "exporter" (sidecar) → métricas en :9187
 ├── terminationGracePeriodSeconds  → amplio (parada limpia)
 └── securityContext                → no root, sin escalado de privilegios, fsGroup
```

### 3.2 Probes en bases de datos: el riesgo de la liveness

| Situación | Probe mal diseñada | Consecuencia |
|---|---|---|
| Recuperación tras caída con mucho WAL/redo por aplicar | `livenessProbe` con `pg_isready` y pocos reintentos | Kubernetes reinicia el contenedor **en mitad de la recuperación**, una y otra vez (bucle de reinicios) |
| Checkpoint largo o E/S saturada | `livenessProbe` con `timeoutSeconds: 1` | Reinicios bajo carga: el problema se agrava |
| Réplica con mucho retraso | `readinessProbe` que no considera el lag | Lecturas obsoletas servidas a los clientes |
| Primario degradado pero vivo | Solo liveness | Sigue recibiendo tráfico |

Diseño recomendado:

- **startupProbe** generosa (`failureThreshold × periodSeconds` cubre el peor tiempo de recuperación esperado).
- **livenessProbe** conservadora, que compruebe que el proceso **no está bloqueado** (no que la base de datos esté "perfecta"); con operadores, suele comprobar al gestor de la instancia, que sabe si PostgreSQL está en recuperación.
- **readinessProbe** que refleje si la instancia **debe recibir tráfico** (acepta conexiones; en réplicas, lag aceptable).

### 3.3 Memoria: parámetros frente a límites

```text
 limits.memory (por ejemplo 16 GiB)
 ├── shared_buffers (por ejemplo 4 GiB)                      ← memoria compartida
 ├── work_mem × operaciones × conexiones activas             ← variable
 ├── maintenance_work_mem × procesos de mantenimiento
 ├── memoria por backend, catálogo, caché de planes
 ├── /dev/shm (emptyDir medium: Memory) — cuenta contra el límite
 └── sidecars (cada contenedor tiene su propio límite)
```

- Si la suma supera el límite, el núcleo mata un proceso → PostgreSQL reinicia todos los backends (S39D3) y el contenedor puede reiniciarse.
- La **caché de páginas** del sistema de archivos dentro del cgroup cuenta en la memoria del contenedor, aunque es recuperable.
- Ajustar `shared_buffers`, `work_mem`, `max_connections` (con pooler) **en función del límite**, no de la memoria del nodo.

### 3.4 Parada del Pod

1. El Pod pasa a `Terminating`; se retira de los endpoints de los Services.
2. Se ejecuta el hook **`preStop`** (si existe).
3. Se envía **SIGTERM** (o la `STOPSIGNAL` de la imagen) al proceso principal de cada contenedor.
4. Si no terminan en **`terminationGracePeriodSeconds`** (30 s por defecto, contando desde el inicio de la terminación, incluido `preStop`), se envía **SIGKILL**.

Para PostgreSQL: `SIGTERM` es *smart shutdown* (espera a que terminen las sesiones) salvo que la imagen defina `SIGINT` (*fast*); los operadores suelen gestionar la parada con un `preStop` que hace un *fast shutdown* (o un switchover si es el primario) y un periodo de gracia amplio.

---

## 4. Funcionamiento interno

### 4.1 Contenedor de inicialización para clonar una réplica

Un init container puede comprobar si el volumen de datos está vacío y, en ese caso, ejecutar `pg_basebackup` desde el primario (o restaurar desde pgBackRest) antes de arrancar PostgreSQL. Esto es exactamente lo que hacen internamente muchos operadores y la imagen de Patroni en Kubernetes.

### 4.2 Memoria compartida (`/dev/shm`)

El tamaño por defecto de `/dev/shm` en un contenedor es 64 MiB (día 1 de la semana 57). En Kubernetes se amplía montando un volumen **`emptyDir` con `medium: Memory`** (con `sizeLimit`) en `/dev/shm`. Esa memoria cuenta contra el límite del contenedor.

### 4.3 Contexto de seguridad

| Campo | Uso |
|---|---|
| `runAsUser` / `runAsGroup` | UID/GID del proceso (por ejemplo, 999 para la imagen Debian de PostgreSQL, 26 en algunas imágenes de operadores) |
| `runAsNonRoot: true` | Rechaza ejecutar como root |
| `fsGroup` | Grupo propietario de los volúmenes montados (permite al proceso escribir en el PVC) |
| `fsGroupChangePolicy: OnRootMismatch` | Evita recorrer recursivamente un volumen grande al arrancar para cambiar permisos (puede tardar mucho con millones de archivos) |
| `allowPrivilegeEscalation: false` | Sin escalado de privilegios |
| `readOnlyRootFilesystem: true` | Sistema de archivos del contenedor en solo lectura (los directorios escribibles se montan como volúmenes) |
| `capabilities.drop: [ALL]` | Sin capabilities de Linux |
| `seccompProfile: RuntimeDefault` | Filtro de llamadas al sistema |

### 4.4 Reinicios y `CrashLoopBackOff`

Con `restartPolicy: Always` (obligatorio en StatefulSets/Deployments), un contenedor que termina se reinicia con espera exponencial (hasta 5 minutos): `CrashLoopBackOff`. Para una base de datos, las causas típicas son errores de configuración, permisos del volumen, directorio de datos incompatible (versión mayor), falta de memoria o una liveness agresiva. `kubectl logs --previous` muestra la salida del intento anterior.

---

## 5. Conceptos técnicos importantes

### 5.1 Requests, limits y CPU

- Un `limits.cpu` bajo provoca **throttling**: la base de datos se ralentiza de forma intermitente (latencias en picos) sin errores visibles. Muchas organizaciones no ponen límite de CPU a las bases de datos (solo request), o lo ponen igual al request para obtener QoS Guaranteed y, con la política de CPU estática del kubelet, CPUs dedicadas.
- La **memoria** siempre con límite y request iguales para evitar expulsiones y comportamientos imprevisibles.
- Huge pages: Kubernetes las gestiona como recurso (`hugepages-2Mi`); requieren configuración previa en los nodos y se piden explícitamente (útil para `shared_buffers` grandes, S39D3; en Oracle, para la SGA).

### 5.2 Afinidad y colocación (repaso)

La configuración del Pod incluye afinidades, tolerancias y restricciones de topología (día 1): la plantilla del Pod de un StatefulSet de base de datos debe asegurar que las instancias no comparten nodo ni, preferiblemente, zona.

### 5.3 Sidecars en Pods de bases de datos

| Sidecar | Función | Consideración |
|---|---|---|
| Exporter de métricas | Expone métricas de PostgreSQL a Prometheus (semana 60) | Usuario de monitorización con privilegios mínimos |
| Agente de backup / archivado | Envía WAL o backups al almacenamiento externo | Recursos propios; su fallo no debe matar la base de datos |
| Proxy / pooler | PgBouncer en el mismo Pod | Alternativa: Deployment separado (escala independiente) |
| Patroni | Gestor de HA (en algunas arquitecturas, en el mismo contenedor que PostgreSQL) | Usa la API de Kubernetes como DCS (ConfigMaps/Endpoints/Leases) |

### 5.4 Pods de Oracle Database

- Imágenes de varios GB: la primera descarga en un nodo es lenta (`ImagePullBackOff` por tiempos de espera o credenciales del registro con licencia: `imagePullSecrets`).
- Creación inicial de la base de datos de varios minutos: `startupProbe` muy generosa.
- SGA en memoria compartida: dimensionar `limits.memory` con margen y considerar huge pages.
- Parada: tiempo de gracia de varios minutos para `SHUTDOWN IMMEDIATE`.
- El **Oracle Database Operator** genera los Pods con estos ajustes para los tipos de base de datos que soporta.

---

## 6. Ejemplos ilustrativos

### 6.1 Plantilla de Pod de PostgreSQL bien configurada (fragmento de StatefulSet)

```yaml
spec:
  template:
    metadata:
      labels: { app: postgres, cluster: pg-lab }
    spec:
      terminationGracePeriodSeconds: 180
      securityContext:
        runAsUser: 999
        runAsGroup: 999
        runAsNonRoot: true
        fsGroup: 999
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: postgres
          image: postgres:17.2
          args: ["-c", "shared_buffers=1GB", "-c", "max_connections=100", "-c", "work_mem=16MB"]
          env:
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
            - name: POSTGRES_PASSWORD_FILE
              value: /etc/pg-secretos/password
          ports:
            - { name: postgres, containerPort: 5432 }
          resources:
            requests: { cpu: "2", memory: 4Gi }
            limits:   { cpu: "2", memory: 4Gi }        # Guaranteed
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: [ALL] }
          startupProbe:
            exec: { command: ["pg_isready", "-U", "postgres", "-q"] }
            periodSeconds: 10
            failureThreshold: 360                     # hasta 1 h de arranque/recuperación
          readinessProbe:
            exec: { command: ["psql", "-U", "postgres", "-XAtc", "SELECT 1"] }
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
          livenessProbe:
            exec: { command: ["pg_isready", "-U", "postgres", "-q"] }
            periodSeconds: 30
            timeoutSeconds: 10
            failureThreshold: 6                       # 3 min sin respuesta antes de reiniciar
          lifecycle:
            preStop:
              exec: { command: ["pg_ctl", "stop", "-m", "fast", "-t", "150"] }
          volumeMounts:
            - { name: datos, mountPath: /var/lib/postgresql/data }
            - { name: dshm,  mountPath: /dev/shm }
            - { name: secretos, mountPath: /etc/pg-secretos, readOnly: true }
      volumes:
        - name: dshm
          emptyDir: { medium: Memory, sizeLimit: 1Gi }
        - name: secretos
          secret: { secretName: pg-lab-credenciales, defaultMode: 0400 }
```

**Qué representa:** un Pod de base de datos con todos los aspectos de esta lección: QoS Guaranteed y parámetros de memoria por debajo del límite, `startupProbe` generosa, liveness conservadora y readiness real, parada rápida y limpia con tiempo de gracia suficiente, `/dev/shm` ampliado, ejecución sin privilegios y contraseña montada desde un Secret. (La comprobación de readiness usa la conexión local del contenedor; con autenticación por contraseña en local, habría que ajustar `pg_hba.conf` o usar `PGPASSFILE`.)

### 6.2 Init container que clona una réplica si el volumen está vacío

```yaml
initContainers:
  - name: clonar-replica
    image: postgres:17.2
    command: ["/bin/bash", "-c"]
    args:
      - |
        set -euo pipefail
        if [ -s "$PGDATA/PG_VERSION" ]; then echo "Datos existentes: nada que hacer"; exit 0; fi
        export PGPASSWORD="$(cat /etc/pg-secretos/replicador)"
        pg_basebackup -h pg-lab-0.pg-lab -U replicador -D "$PGDATA" -R -X stream
        chmod 0700 "$PGDATA"
    env:
      - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
    securityContext: { runAsUser: 999, allowPrivilegeEscalation: false }
    volumeMounts:
      - { name: datos, mountPath: /var/lib/postgresql/data }
      - { name: secretos, mountPath: /etc/pg-secretos, readOnly: true }
```

**Qué representa:** la lógica de inicialización de una réplica en Kubernetes: el contenedor principal solo arranca cuando el init container ha preparado los datos. `pg-lab-0.pg-lab` es el nombre DNS estable del primer Pod del StatefulSet (día 3). Esto es lo que automatizan los operadores (además del failover, que este ejemplo no resuelve).

### 6.3 Diagnóstico de un Pod de base de datos

```bash
kubectl -n bases-datos get pod pg-lab-0 -o wide
kubectl -n bases-datos describe pod pg-lab-0 | grep -A5 -E 'Last State|Liveness|Readiness|Events'
#    Last State:     Terminated
#      Reason:       OOMKilled
#      Exit Code:    137
kubectl -n bases-datos logs pg-lab-0 -c postgres --previous | tail -20
kubectl -n bases-datos top pod pg-lab-0 --containers       # requiere metrics-server
```

**Qué representa:** las causas típicas de reinicio (`OOMKilled`, fallos de probes) se identifican en el estado anterior del contenedor y en los eventos; los logs del intento anterior muestran qué hacía la base de datos al morir.

### 6.4 Contenedor efímero de depuración

```bash
kubectl -n bases-datos debug -it pg-lab-0 --image=nicolaka/netshoot --target=postgres -- bash
# ss -ltnp ; ps aux (procesos del contenedor objetivo, al compartir el namespace de procesos)
```

**Qué representa:** depurar un Pod en ejecución con herramientas que no están en la imagen de la base de datos, sin reiniciarlo.

---

## 7. Pods de PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Arranque | Segundos (salvo recuperación de mucho WAL) | Minutos (creación inicial; arranque de instancia) |
| `startupProbe` | Cubrir la recuperación de caída | Cubrir la creación de la base de datos y el arranque |
| Readiness | `pg_isready` / consulta; lag en réplicas | Consulta a `V$INSTANCE`/servicio abierto |
| Memoria | `shared_buffers` + `work_mem` × conexiones; `/dev/shm` | SGA + PGA; huge pages |
| Parada | `SIGINT`/`pg_ctl -m fast` | `SHUTDOWN IMMEDIATE` (scripts de la imagen u operador) |
| Sidecars comunes | Exporter, agente de backup, Patroni | Exporter (por ejemplo, observability exporter de Oracle) |

---

## 8. Enfoque profesional DBA

- **Diseñar las probes** para la base de datos: startup generosa, liveness conservadora, readiness significativa.
- **QoS Guaranteed** (memoria request = limit) y parámetros del motor dimensionados por el límite del contenedor.
- **Tiempo de gracia amplio** y parada rápida y limpia (`preStop`).
- **`/dev/shm`** con `emptyDir` en memoria.
- **Ejecutar sin privilegios** (`securityContext`), con `fsGroupChangePolicy: OnRootMismatch`.
- **Usar init containers** para preparar datos y sidecars para métricas y backups, sin que su fallo derribe la base de datos.
- **Diagnosticar** con `describe`, `logs --previous`, eventos y `kubectl debug`.

---

## 9. Consideraciones técnicas

- **Una liveness agresiva** puede convertir una recuperación en un bucle de reinicios.
- **El límite de memoria** incluye `/dev/shm` en memoria y la caché de páginas del cgroup.
- **`limits.cpu`** causa throttling, no errores.
- **`terminationGracePeriodSeconds`** por defecto (30 s) es corto para bases de datos.
- **`fsGroup`** sin `OnRootMismatch` puede retrasar mucho el arranque con volúmenes grandes.
- **Los sidecars nativos** dependen de la versión de Kubernetes.
- **Las imágenes de Oracle** requieren credenciales de registro (`imagePullSecrets`) y mucho tiempo de descarga.

---

## 10. Resumen conceptual

- El **Pod** es la unidad mínima: contenedores que comparten **red** y **volúmenes** en un mismo nodo; es efímero y lo recrean los controladores.
- Contenedores **principales**, **init containers** (preparar datos), **sidecars** (métricas, backup, HA) y **efímeros** (depuración).
- **Probes**: **startup** (arranque/recuperación), **readiness** (tráfico), **liveness** (reinicio) — diseñadas con cuidado para bases de datos.
- **Recursos**: requests/limits, clases **QoS** (Guaranteed para bases de datos), memoria del motor ajustada al límite, `OOMKilled`, throttling de CPU.
- **Parada**: `preStop`, señal, `terminationGracePeriodSeconds` amplio. **Seguridad**: `securityContext` sin privilegios, `fsGroup`.

---

## 11. Referencias y documentación

- [Kubernetes — Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes — Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Kubernetes — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Kubernetes — Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Kubernetes — Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Kubernetes — Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [PostgreSQL — Shutting Down the Server](https://www.postgresql.org/docs/current/server-shutdown.html)

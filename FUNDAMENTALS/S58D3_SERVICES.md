# Semana 58 · Día 3 — Contenedores, orquestación y monitoreo: Services

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Services de Kubernetes: descubrimiento, enrutamiento y exposición de bases de datos
> **Tecnologías:** Kubernetes 1.29+ (EndpointSlices, kube-proxy en modos iptables/IPVS/nftables según versión, o reemplazos basados en eBPF como Cilium), CoreDNS, NetworkPolicies (requieren un plugin CNI que las aplique).

---

## 1. Introducción

### 1.1 Definición

Un **Service** es un objeto de Kubernetes que proporciona un **punto de acceso estable** (nombre DNS y, normalmente, una IP virtual) a un **conjunto de Pods** seleccionados por **etiquetas**. Los Pods son efímeros y cambian de IP al recrearse; el Service abstrae esa variabilidad: los clientes se conectan siempre al mismo nombre y Kubernetes enruta el tráfico a los Pods que en ese momento cumplen el selector y están **listos** (*Ready*).

### 1.2 Propósito

Para las bases de datos, los Services resuelven:

- **Conexión al primario** con un nombre estable que siga al primario tras un failover (`pg-erp-rw`).
- **Conexión a las réplicas** para lecturas (`pg-erp-ro`), con balanceo entre ellas.
- **Identidad de red estable por instancia** (Service *headless* de un StatefulSet: `pg-erp-0.pg-erp`) para replicación y gestión.
- **Exposición controlada** fuera del clúster cuando sea necesario.

### 1.3 Importancia y contexto

En la arquitectura de alta disponibilidad clásica, el enrutamiento al primario se resolvía con HAProxy + API de Patroni, VIP o servicios de Oracle (S46D3, S50). En Kubernetes, ese papel lo cumplen los **Services** combinados con **etiquetas** que el operador o Patroni actualizan al cambiar de rol. Esta lección se apoya en los Pods (día 2) y en las redes de contenedores (S57D4).

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de Service

| Tipo | Accesible desde | Funcionamiento | Uso DBA |
|---|---|---|---|
| **ClusterIP** (por defecto) | Dentro del clúster | IP virtual interna + nombre DNS | Acceso de aplicaciones, poolers y herramientas a la base de datos |
| **Headless** (`clusterIP: None`) | Dentro del clúster | Sin IP virtual: el DNS devuelve las IP de los Pods; con StatefulSet, un registro por Pod | Identidad estable de cada instancia (replicación, gestión) |
| **NodePort** | Fuera, vía `IP-de-nodo:puerto` (30000–32767) | Puerto abierto en todos los nodos | Laboratorios; rara vez para bases de datos en producción |
| **LoadBalancer** | Fuera, vía balanceador externo (nube o MetalLB) | Aprovisiona un balanceador que reenvía a los nodos/Pods | Acceso desde fuera del clúster (con IP interna y restricciones) |
| **ExternalName** | Dentro | Alias DNS (CNAME) a un nombre externo | Apuntar a una base de datos fuera del clúster (gestionada, en VM) con un nombre interno |

### 2.2 Selectores y endpoints

```text
 Service "pg-erp-rw"  selector: {cluster: pg-erp, role: primary}
        │
        ▼ el controlador de endpoints busca Pods con esas etiquetas y condición Ready
 EndpointSlice: 10.244.2.15:5432 (pg-erp-1)
        │
        ▼ kube-proxy (o el plugin de red) programa reglas: IP virtual del Service → IP del Pod
 Cliente → pg-erp-rw.bases-datos.svc.cluster.local:5432 → 10.96.40.12 (IP virtual) → 10.244.2.15
```

- Los Pods que **no** están *Ready* (readiness probe fallida, día 2) se excluyen de los endpoints (salvo `publishNotReadyAddresses: true`).
- Un Service **sin selector** permite definir los endpoints manualmente (por ejemplo, para apuntar a IP de bases de datos externas).

### 2.3 DNS de Services

| Registro | Ejemplo | Resuelve a |
|---|---|---|
| Service | `pg-erp-rw.bases-datos.svc.cluster.local` | IP virtual del Service (ClusterIP) |
| Forma corta (mismo namespace) | `pg-erp-rw` | Ídem |
| Service headless | `pg-erp.bases-datos.svc.cluster.local` | IP de todos los Pods listos |
| Pod de StatefulSet vía headless | `pg-erp-0.pg-erp.bases-datos.svc.cluster.local` | IP de ese Pod concreto |
| Registro SRV | `_postgres._tcp.pg-erp-rw.bases-datos.svc.cluster.local` | Puerto con nombre |

El DNS lo sirve **CoreDNS**; el sufijo `cluster.local` es el predeterminado y puede variar según el clúster.

### 2.4 Puertos

```yaml
ports:
  - name: postgres
    port: 5432          # puerto del Service
    targetPort: 5432    # puerto (o nombre de puerto) del contenedor
    protocol: TCP
```

---

## 3. Arquitectura: Services para un clúster de base de datos

### 3.1 Patrón de Services con conciencia de rol

```text
 StatefulSet/Pods del clúster "pg-erp" (etiquetas gestionadas por el operador/Patroni)
   pg-erp-1  {cluster: pg-erp, role: primary}
   pg-erp-2  {cluster: pg-erp, role: replica}
   pg-erp-3  {cluster: pg-erp, role: replica}

 Services
   pg-erp-rw   selector {cluster: pg-erp, role: primary}   → solo el primario   (escrituras)
   pg-erp-ro   selector {cluster: pg-erp, role: replica}   → solo réplicas      (lecturas)
   pg-erp-r    selector {cluster: pg-erp}                  → cualquier instancia (lecturas tolerantes)
   pg-erp      headless                                     → DNS por instancia (replicación, gestión)
```

Tras un **failover**, el operador (o Patroni) cambia las etiquetas: el nuevo primario pasa a `role: primary`; el Service `pg-erp-rw` actualiza sus endpoints en segundos. Los clientes reconectan al **mismo nombre**. Este es el equivalente en Kubernetes al HAProxy con comprobaciones de rol de S46D3.

Los operadores de PostgreSQL crean estos Services automáticamente (por ejemplo, CloudNativePG crea `<cluster>-rw`, `<cluster>-ro` y `<cluster>-r`; semana 59).

### 3.2 Poolers y Services

```text
 Aplicaciones → Service "pg-erp-pooler-rw" → Deployment PgBouncer (N réplicas) → Service "pg-erp-rw" → primario
```

- El pooler se despliega como **Deployment** (sin estado, escalable) detrás de su propio Service.
- Reduce el número de conexiones reales a la base de datos cuando muchas réplicas de la aplicación (Pods) abren conexiones (S50D3).

### 3.3 Acceso desde fuera del clúster

| Opción | Consideraciones |
|---|---|
| `kubectl port-forward` | Administración puntual; túnel autenticado por la API de Kubernetes; no para aplicaciones |
| `LoadBalancer` interno (anotaciones del proveedor para IP privada) | Aplicaciones fuera del clúster; restringir con `loadBalancerSourceRanges` y cortafuegos |
| `NodePort` | Expone el puerto en **todos** los nodos; difícil de controlar |
| Ingress / Gateway API | Pensados para HTTP; para TCP genérico (PostgreSQL) requieren configuraciones específicas del controlador (TCPRoute, *TCP services* de algunos controladores) |

Las bases de datos **no** deben exponerse a Internet; el acceso externo se limita a redes internas, con TLS y autenticación fuerte.

### 3.4 NetworkPolicies

Por defecto, **todos los Pods pueden comunicarse con todos**. Las NetworkPolicies (aplicadas por el plugin CNI: Calico, Cilium, etc.) restringen el tráfico:

| Política | Efecto |
|---|---|
| Denegar todo el tráfico entrante en el namespace de bases de datos | Base segura |
| Permitir 5432 solo desde los Pods del pooler y del operador | Las aplicaciones pasan por el pooler |
| Permitir replicación solo entre instancias del mismo clúster | Aislamiento |
| Permitir métricas (9187) solo desde el namespace de monitorización | Observabilidad acotada |
| Permitir salida solo hacia el almacenamiento de backups y el DNS | Limitar exfiltración |

---

## 4. Funcionamiento interno

### 4.1 Implementación de la IP virtual

- **kube-proxy** observa Services y EndpointSlices y programa reglas en cada nodo (**iptables**, **IPVS** o **nftables** según la versión y configuración) que traducen la IP virtual a la IP de un Pod (DNAT), eligiendo uno de los endpoints (aleatorio o round-robin).
- Plugins como **Cilium** sustituyen a kube-proxy con **eBPF**.
- La conexión TCP se establece con el Pod elegido y **permanece** con él: el balanceo es por **conexión**, no por consulta. Con conexiones persistentes (pools de aplicación), el reparto entre réplicas puede quedar desequilibrado.

### 4.2 Qué ocurre durante un failover

1. El primario `pg-erp-1` falla; su readiness falla y se retira de los endpoints (o el Pod desaparece).
2. El operador/Patroni promueve `pg-erp-2` y cambia su etiqueta a `role: primary`.
3. El controlador de endpoints actualiza el EndpointSlice de `pg-erp-rw`; kube-proxy reprograma las reglas en los nodos (segundos).
4. Las **conexiones existentes** al antiguo primario se cortan (o quedan colgadas si el nodo desapareció sin cerrar TCP: los clientes deben tener *keepalives* y tiempos máximos).
5. Los clientes **reconectan** al mismo nombre y llegan al nuevo primario.

Los clientes deben **reintentar** la conexión (S50D4) y no cachear la IP resuelta indefinidamente.

### 4.3 Sesiones y afinidad

- `sessionAffinity: ClientIP` envía las conexiones de un mismo cliente al mismo Pod; rara vez útil para bases de datos.
- `internalTrafficPolicy: Local` / `externalTrafficPolicy: Local` limitan el enrutamiento a endpoints del mismo nodo (preservan la IP de origen del cliente en LoadBalancer/NodePort, útil para `pg_hba.conf` y auditoría, pero pueden descartar tráfico si el nodo no tiene endpoints).

### 4.4 IP de origen y `pg_hba.conf`

Dentro del clúster, la base de datos ve la **IP del Pod cliente** (con el Service ClusterIP, en general sin NAT de origen). Las reglas de `pg_hba.conf` se escriben para el **rango de IP de Pods** del clúster (CIDR de Pods), complementadas con NetworkPolicies, ya que las IP individuales de los Pods cambian.

---

## 5. Conceptos técnicos importantes

### 5.1 Services y alta disponibilidad: limitaciones

| Limitación | Mitigación |
|---|---|
| El Service no sabe si un Pod es primario: depende de las **etiquetas** | Etiquetas gestionadas solo por el operador/Patroni (no a mano) |
| Ventana entre el fallo y la actualización de endpoints | Reintentos en los clientes; detección rápida del gestor de HA |
| Conexiones colgadas tras la caída de un nodo | TCP keepalives, `tcp_user_timeout`, tiempos máximos en el cliente |
| Riesgo de dos Pods con `role: primary` (split-brain) | El gestor de HA usa un bloqueo de líder (Leases/Endpoints de Kubernetes o etcd) y degrada al antiguo primario; *fencing* (S46D5) |
| Balanceo por conexión | Poolers; distribución de conexiones en la aplicación |

### 5.2 Patroni con Kubernetes como DCS

Patroni puede usar la **API de Kubernetes** como almacén de configuración distribuida en lugar de etcd: guarda el líder y la configuración en objetos **Endpoints** o **ConfigMaps** (con anotaciones) y **etiqueta** los Pods con su rol, de modo que un Service con selector de rol apunta al primario. El bloqueo de líder se basa en las garantías de consistencia de la API (respaldada por el etcd del clúster).

### 5.3 Conexión desde las aplicaciones

| Recomendación | Motivo |
|---|---|
| Usar el **Service de rol** (`-rw`, `-ro`), nunca la IP o el nombre de un Pod concreto | Seguir al primario tras failover |
| Cadena de conexión con **reintentos** y tiempos máximos | Failovers y reprogramaciones |
| Credenciales desde Secrets (día 5) | Sin contraseñas en la configuración |
| `sslmode=verify-full` con el nombre del Service en el certificado | Cifrado y verificación de identidad (los operadores generan certificados con los nombres de los Services) |
| Pooler entre la aplicación y la base de datos | Control del número de conexiones |

### 5.4 Bases de datos fuera del clúster

Para aplicaciones en Kubernetes que usan una base de datos externa (VM, Oracle en servidores dedicados, servicio gestionado):

- **ExternalName**: alias DNS a un nombre externo (`ora-fact.bases-datos.svc` → `scan-fact.example.com`).
- **Service sin selector + EndpointSlice manual**: nombre interno que apunta a IP externas.
- Ventaja: las aplicaciones usan nombres internos uniformes; cambiar el destino (migración) no requiere cambiar la aplicación.

---

## 6. Ejemplos ilustrativos

### 6.1 Services con conciencia de rol

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pg-erp-rw
  namespace: bases-datos
spec:
  type: ClusterIP
  selector: { cluster: pg-erp, role: primary }
  ports:
    - { name: postgres, port: 5432, targetPort: 5432 }
---
apiVersion: v1
kind: Service
metadata:
  name: pg-erp-ro
  namespace: bases-datos
spec:
  type: ClusterIP
  selector: { cluster: pg-erp, role: replica }
  ports:
    - { name: postgres, port: 5432, targetPort: 5432 }
---
apiVersion: v1
kind: Service
metadata:
  name: pg-erp
  namespace: bases-datos
spec:
  clusterIP: None                      # headless: DNS por Pod del StatefulSet
  selector: { cluster: pg-erp }
  publishNotReadyAddresses: true       # resolver instancias aunque no estén Ready (útil para replicación/arranque)
  ports:
    - { name: postgres, port: 5432 }
```

**Qué representa:** el trío habitual de Services de un clúster: escrituras al primario, lecturas a las réplicas y DNS estable por instancia. Las etiquetas `role` las mantiene el gestor de HA (en un operador, estos Services se crean solos).

### 6.2 Comprobar a dónde apunta cada Service

```bash
kubectl -n bases-datos get pods -l cluster=pg-erp -L role
# NAME       READY   STATUS    ROLE
# pg-erp-1   1/1     Running   primary
# pg-erp-2   1/1     Running   replica
# pg-erp-3   1/1     Running   replica

kubectl -n bases-datos get endpointslices -l kubernetes.io/service-name=pg-erp-rw \
  -o jsonpath='{.items[*].endpoints[*].targetRef.name}'
# pg-erp-1

kubectl -n bases-datos run psql-cli --rm -it --image=postgres:17.2 --restart=Never -- \
  psql "host=pg-erp-rw user=app_erp dbname=erp sslmode=require" -c "SELECT pg_is_in_recovery()"
```

**Qué representa:** verificación de que el Service de escritura apunta al primario y de que una conexión a través de él llega a una instancia que **no** está en recuperación.

### 6.3 NetworkPolicies para la base de datos

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: denegar-entrada
  namespace: bases-datos
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: pg-erp-acceso
  namespace: bases-datos
spec:
  podSelector:
    matchLabels: { cluster: pg-erp }
  policyTypes: [Ingress]
  ingress:
    - from:                                     # pooler del ERP
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: erp } }
          podSelector:       { matchLabels: { app: pgbouncer-erp } }
      ports: [{ protocol: TCP, port: 5432 }]
    - from:                                     # replicación entre instancias del clúster
        - podSelector: { matchLabels: { cluster: pg-erp } }
      ports: [{ protocol: TCP, port: 5432 }]
    - from:                                     # métricas desde monitorización
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: monitorizacion } }
      ports: [{ protocol: TCP, port: 9187 }]
```

**Qué representa:** denegación por defecto y aperturas mínimas: solo el pooler del ERP (en su namespace), las propias instancias del clúster y la monitorización. Si existe un operador, también debe permitirse su acceso (puertos de su API de instancia, según el operador).

### 6.4 Servicio interno para una base de datos Oracle externa

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ora-fact
  namespace: erp
spec:
  type: ExternalName
  externalName: scan-fact.example.com
```

```text
Cadena de conexión de la aplicación: ora-fact.erp.svc.cluster.local:1521/fact_rw
```

**Qué representa:** las aplicaciones del clúster usan un nombre interno estable para una base de datos Oracle RAC externa (dirección SCAN, S49); si la base de datos se migra, solo cambia el Service. (Con Oracle, la verificación de certificados TLS y las redirecciones del listener deben tener en cuenta el nombre real del servidor.)

### 6.5 Exposición controlada fuera del clúster

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pg-erp-rw-externo
  namespace: bases-datos
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internal     # anotación específica del proveedor
spec:
  type: LoadBalancer
  selector: { cluster: pg-erp, role: primary }
  loadBalancerSourceRanges: ["10.50.0.0/24"]                          # red de administración
  externalTrafficPolicy: Local
  ports:
    - { name: postgres, port: 5432, targetPort: 5432 }
```

**Qué representa:** un balanceador **interno** (IP privada), restringido a una red concreta y que preserva la IP de origen del cliente. Las anotaciones dependen del proveedor y del controlador de balanceadores.

---

## 7. Services para PostgreSQL y Oracle

| Aspecto | PostgreSQL en Kubernetes | Oracle |
|---|---|---|
| Primario / escrituras | Service con selector de rol (operador/Patroni) | Servicios de base de datos con rol (Data Guard) + Service de Kubernetes que apunta al Pod/endpoint adecuado (según operador) |
| Lecturas | Service de réplicas | Active Data Guard / servicios de solo lectura |
| Identidad por instancia | Service headless | Service por Pod / headless |
| Bases de datos externas | ExternalName / Service sin selector | Igual (SCAN, servicios) |
| Particularidad | Balanceo por conexión; poolers | Redirecciones del listener (deben resolverse desde los clientes) |

---

## 8. Enfoque profesional DBA

- **Conectar siempre a Services de rol** (`-rw`, `-ro`), nunca a Pods ni IP.
- **Delegar las etiquetas de rol** en el operador o Patroni; no modificarlas a mano.
- **Readiness probes** coherentes con el rol y el lag (los Services dependen de ellas).
- **Clientes con reintentos**, keepalives y tiempos máximos para los failovers.
- **Poolers** como Deployments detrás de su propio Service.
- **NetworkPolicies** con denegación por defecto y aperturas mínimas.
- **Exposición externa** solo interna y restringida; `port-forward` para administración.
- **ExternalName / Services sin selector** para bases de datos externas.

---

## 9. Consideraciones técnicas

- **El balanceo es por conexión**, no por consulta.
- **Las conexiones existentes** no migran tras un failover.
- **Las NetworkPolicies** solo tienen efecto si el plugin CNI las aplica.
- **NodePort** abre el puerto en todos los nodos.
- **Ingress** es para HTTP; TCP requiere soluciones específicas.
- **El sufijo DNS** del clúster puede no ser `cluster.local`.
- **ExternalName** no funciona con IP (solo nombres) y puede afectar a la verificación TLS.

---

## 10. Resumen conceptual

- Un **Service** da un **nombre y una IP estables** a un conjunto de Pods seleccionados por **etiquetas** y **listos**.
- Tipos: **ClusterIP**, **headless** (DNS por Pod de StatefulSet), **NodePort**, **LoadBalancer**, **ExternalName**.
- Para bases de datos: Services **por rol** (`-rw`, `-ro`, `-r`) que siguen al primario mediante **etiquetas** gestionadas por el operador/Patroni; **headless** para identidad por instancia.
- Funcionamiento: **EndpointSlices**, **kube-proxy**/eBPF, **CoreDNS**; balanceo **por conexión**; failover = cambio de endpoints + reconexión de clientes.
- Seguridad: **NetworkPolicies**, exposición externa mínima, TLS con nombres de Service.

---

## 11. Referencias y documentación

- [Kubernetes — Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes — EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Kubernetes — Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes — Virtual IPs and Service Proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Patroni — Kubernetes (DCS)](https://patroni.readthedocs.io/en/latest/kubernetes.html)
- [CloudNativePG — Service management](https://cloudnative-pg.io/documentation/current/service_management/)
- [PostgreSQL — libpq Connection Parameters (keepalives, tcp_user_timeout)](https://www.postgresql.org/docs/current/libpq-connect.html)

# Semana 59 · Día 4 — Contenedores, orquestación y monitoreo: Estado deseado

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** El modelo de estado deseado: `spec` y `status`, reconciliación, desviaciones y GitOps aplicados a bases de datos en Kubernetes
> **Tecnologías:** Kubernetes 1.29+ (controladores, `generation`/`observedGeneration`, condiciones, finalizadores, *owner references*, *server-side apply*), operadores de PostgreSQL (CloudNativePG, operadores basados en Patroni), Argo CD y Flux.

---

## 1. Introducción

### 1.1 Definición

El **estado deseado** es la descripción declarativa de **cómo debe ser** un sistema (por ejemplo: "un clúster PostgreSQL 17.2 con tres instancias, 200 GiB de datos, `work_mem` de 16 MB, backups diarios y una réplica síncrona"). En Kubernetes se expresa en el campo **`spec`** de los objetos. El **estado observado** (o real) es cómo **está** el sistema en cada momento, y los controladores lo publican en **`status`**. La **reconciliación** es el proceso continuo por el que los controladores (y los operadores) actúan para que el estado real converja con el deseado.

### 1.2 Propósito

- **Describir** la infraestructura y las bases de datos como datos versionables, no como secuencias de comandos.
- **Autocorregir** desviaciones: si algo cambia o falla, el sistema vuelve al estado declarado.
- **Auditar y reproducir**: el estado deseado en Git es la fuente de verdad (GitOps).
- **Separar** la intención (qué) de la ejecución (cómo, que la implementa el operador).

### 1.3 Importancia y contexto

Este concepto atraviesa toda la Etapa V: la idempotencia de Ansible (S56D1), el modelo declarativo de Kubernetes (S58D1), los operadores (días 1–3). Para el DBA tiene consecuencias prácticas muy concretas: un cambio manual en un clúster gestionado puede ser **revertido** por el operador; un cambio en el CR puede provocar **reinicios**; el `status` es la principal fuente de diagnóstico. Esta lección explica el modelo con profundidad y prepara la recuperación de Pods (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Imperativo frente a declarativo

| Enfoque imperativo | Enfoque declarativo |
|---|---|
| "Crea una réplica", "promueve pg-erp-2", "cambia work_mem" | "Debe haber 3 instancias", "work_mem = 16MB" |
| Secuencia de acciones; el resultado depende del estado inicial | Descripción del resultado; el controlador calcula las acciones |
| Si una acción falla a medias, el estado queda indeterminado | El controlador reintenta hasta converger |
| Difícil de repetir y auditar | Versionable, revisable, reproducible |

Ambos conviven: algunas operaciones son **intrínsecamente imperativas** (un switchover en un momento concreto, un backup bajo demanda, una restauración) y los operadores las exponen como comandos (`kubectl cnpg promote`) o como **objetos de acción** (`Backup`).

### 2.2 `spec`, `status` y metadatos de reconciliación

| Campo | Contenido | Quién lo escribe |
|---|---|---|
| `metadata.generation` | Se incrementa con cada cambio del `spec` | API server |
| **`spec`** | Estado deseado | Usuario / GitOps |
| **`status`** | Estado observado: fase, primario actual, instancias listas, último backup, condiciones | Controlador / operador |
| `status.observedGeneration` | Última `generation` procesada por el controlador | Controlador |
| `status.conditions` | Lista de condiciones (`type`, `status`, `reason`, `message`, `lastTransitionTime`), por ejemplo `Ready`, `ContinuousArchiving`, `LastBackupSucceeded` | Controlador |

Si `observedGeneration < generation`, el controlador **aún no ha procesado** el último cambio. Las condiciones permiten automatizar comprobaciones (`kubectl wait --for=condition=Ready cluster/pg-erp`).

### 2.3 Bucle de reconciliación

```text
           ┌──────────────────────────────────────────────────────────┐
           │  evento (cambio en el CR, Pod caído, PVC, temporizador)   │
           └───────────────┬──────────────────────────────────────────┘
                           ▼
              Leer estado deseado (spec) + estado real (objetos, PostgreSQL)
                           ▼
              Calcular diferencias  ──── ninguna ───► actualizar status, fin
                           │ hay diferencias
                           ▼
              Ejecutar el siguiente paso seguro (crear PVC, clonar réplica, promover,
              reiniciar instancia, aplicar parámetro...)
                           ▼
              Actualizar status y condiciones; volver a encolar si queda trabajo
```

Propiedades clave:

| Propiedad | Significado |
|---|---|
| **Basado en nivel** (*level-triggered*) | El controlador actúa según el **estado actual**, no según el evento concreto: si se pierde un evento, la siguiente reconciliación corrige igualmente |
| **Idempotente** | Ejecutar la reconciliación varias veces produce el mismo resultado |
| **Incremental** | Avanza paso a paso hacia el estado deseado (por ejemplo, una instancia cada vez) |
| **Continuo** | No es una ejecución puntual (como Ansible), sino un bucle permanente |

### 2.4 Propiedad de los objetos y recolección de basura

- **Owner references**: los objetos creados por un operador (Pods, PVC, Services, Secrets) indican qué objeto los **posee** (el CR `Cluster`). Al eliminar el propietario, Kubernetes **elimina en cascada** los objetos dependientes (según la política de borrado).
- **Finalizadores**: impiden que un objeto se elimine hasta que su controlador haya hecho la limpieza necesaria (por ejemplo, la protección de PVC en uso, o finalizadores de operadores).
- Consecuencia para el DBA: **eliminar el CR de una base de datos puede eliminar sus volúmenes** si el operador o las políticas de almacenamiento lo permiten (S58D4).

---

## 3. Arquitectura

### 3.1 Capas de estado deseado en una plataforma de bases de datos

```text
 Git (fuente de verdad)
   ├── Infraestructura (Terraform): clúster de Kubernetes, redes, almacenamiento de objetos
   ├── Plataforma (GitOps): operador (versión), StorageClasses, políticas, cert-manager, ESO
   └── Bases de datos (GitOps): CR Cluster/postgresql, Pooler, ScheduledBackup, ExternalSecret,
                                 ConfigMaps de monitorización, NetworkPolicies
         │
         ▼  Argo CD / Flux: sincroniza Git → API de Kubernetes
 API de Kubernetes (spec de los objetos)
         │
         ▼  Operador: reconcilia spec → Pods, PVC, Services, PostgreSQL
 Estado real (PostgreSQL en ejecución) ──► status / métricas / eventos ──► DBA
```

Hay **dos bucles de reconciliación** encadenados: GitOps (Git → objetos de Kubernetes) y el operador (objetos → base de datos real).

### 3.2 GitOps

| Principio GitOps | Aplicación |
|---|---|
| **Declarativo** | Todo el estado deseado en manifiestos |
| **Versionado e inmutable** | En Git, con historia (S55) |
| **Extraído automáticamente** | Un agente en el clúster (Argo CD, Flux) obtiene los cambios de Git |
| **Reconciliado continuamente** | El agente detecta y corrige desviaciones (*drift*) |

| Función | Argo CD | Flux |
|---|---|---|
| Unidad de despliegue | `Application` / `ApplicationSet` | `Kustomization` / `HelmRelease` |
| Detección de desviación | Estado `OutOfSync` y diferencias | Reconciliación periódica |
| Autocorrección | `selfHeal: true` | Por defecto |
| Eliminación de recursos que ya no están en Git | `prune: true` | `prune: true` |

**Precaución con bases de datos**: `prune` puede **eliminar un clúster** si su manifiesto se borra de Git por error; para recursos críticos se usan protecciones (anotaciones para impedir la eliminación automática, políticas de retención, revisión de PR).

### 3.3 Qué pertenece al estado deseado y qué no

| En el estado deseado (Git/CR) | Fuera (estado operativo / datos) |
|---|---|
| Número de instancias, versión, recursos, almacenamiento | **Qué instancia es el primario en cada momento** (lo decide el operador) |
| Parámetros de PostgreSQL, `pg_hba`, extensiones | Los **datos** de las bases de datos |
| Roles y bases de datos (declarativos, si el operador los soporta) | Usuarios y objetos creados por la aplicación |
| Política de backups, retención, destino | Cada backup concreto (objetos `Backup` generados) |
| Configuración de monitorización, NetworkPolicies | Métricas y logs |
| Referencias a secretos (ExternalSecret) | Los valores de los secretos |
| Esquema de la aplicación (migraciones, S55D4) | — (se gestiona con su propia herramienta, también versionada) |

---

## 4. Funcionamiento interno

### 4.1 Qué ocurre al cambiar el estado deseado

| Cambio en el CR | Acción típica del operador |
|---|---|
| `instances: 3 → 4` | Crear PVC y clonar una réplica nueva |
| `instances: 4 → 3` | Eliminar una réplica (normalmente la de número más alto que no sea primario) |
| Parámetro dinámico (`work_mem`) | Regenerar configuración y **recargar** |
| Parámetro que requiere reinicio (`shared_buffers`, `max_connections`) | **Reinicio rolling**: réplicas y después switchover/reinicio del primario |
| Imagen (versión menor) | Actualización *rolling* |
| Tamaño de almacenamiento (aumento) | Expandir los PVC |
| Recursos (CPU/memoria) | Recrear Pods (*rolling*) |
| Campos inmutables (por ejemplo, algunas opciones de bootstrap) | Rechazo por el webhook o sin efecto: requieren un clúster nuevo |

Antes de aplicar un cambio, el DBA debe saber **qué acción desencadenará** (¿recarga o reinicio?, ¿switchover?), y aplicarlo en una ventana adecuada si implica interrupciones.

### 4.2 Desviaciones (*drift*)

| Tipo de desviación | Ejemplo | Quién la corrige |
|---|---|---|
| Objeto de Kubernetes modificado a mano | `kubectl edit` del Service o del CR | GitOps (si `selfHeal`) revierte al contenido de Git |
| Configuración de PostgreSQL modificada fuera del CR | `ALTER SYSTEM SET work_mem` | El operador la impide (deshabilitado) o la sobrescribe al regenerar la configuración |
| Estado de Patroni modificado con `patronictl edit-config` | Parámetros dinámicos | El operador puede revertirlos en la siguiente reconciliación |
| Objetos creados por la aplicación en la base de datos | Tablas, roles de aplicación | No es desviación: no forman parte del estado deseado del operador |

Regla: **todos los cambios de configuración pasan por el estado deseado** (Git → CR). Los cambios de emergencia se reflejan en Git inmediatamente después (S55D3).

### 4.3 Conflictos entre controladores

Dos controladores que gestionan el mismo campo provocan oscilaciones (*fighting*): por ejemplo, Argo CD fija `instances: 3` desde Git mientras un autoescalador lo cambia a 4. Soluciones: que cada campo tenga un único propietario (*server-side apply* con *field managers*), o indicar a GitOps que ignore los campos gestionados por otros (`ignoreDifferences` en Argo CD).

### 4.4 Estado deseado y operaciones imperativas

Algunas acciones no encajan en "estado deseado" y se modelan de otras formas:

| Acción | Modelo |
|---|---|
| Backup bajo demanda | Objeto `Backup` (se crea, se ejecuta, queda como registro) |
| Switchover | Comando del plugin / anotación / campo del CR (`targetPrimary` en CloudNativePG, gestionado por el plugin) |
| Restauración | **Nuevo** CR con bootstrap de recuperación (el estado deseado de un clúster nuevo) |
| Reinicio | Comando del plugin / anotación con marca de tiempo |
| Aislamiento (fencing) | Anotación en el CR (día 5) |

---

## 5. Conceptos técnicos importantes

### 5.1 Leer el estado: herramientas

| Necesidad | Comando |
|---|---|
| Resumen | `kubectl get cluster pg-erp` / `kubectl cnpg status pg-erp` |
| Condiciones y fase | `kubectl get cluster pg-erp -o jsonpath='{.status.conditions}'` |
| ¿Procesado el último cambio? | Comparar `metadata.generation` y `status.observedGeneration` |
| Esperar a que esté listo (en scripts/CI) | `kubectl wait --for=condition=Ready cluster/pg-erp --timeout=15m` |
| Historia de acciones | `kubectl get events --field-selector involvedObject.name=pg-erp` |
| Diferencias antes de aplicar | `kubectl diff -f cluster.yaml`; vista de diferencias en Argo CD |
| Sincronización GitOps | `argocd app get bd-erp` / `flux get kustomizations` |

### 5.2 Diseño de cambios seguros

| Práctica | Motivo |
|---|---|
| Cambios pequeños, uno por PR | Saber qué acción desencadena cada cambio |
| Conocer qué campos provocan reinicio | Planificar ventanas |
| `primaryUpdateStrategy: supervised` (o equivalente) en sistemas críticos | El DBA decide el momento del switchover |
| Probar el cambio en preproducción con el mismo operador y versión | El comportamiento depende de la versión |
| Esperar a la convergencia (`observedGeneration`, condiciones) antes del siguiente cambio | No encadenar cambios sobre un estado transitorio |
| Proteger recursos críticos frente a `prune` | Evitar eliminaciones accidentales |

### 5.3 Estado deseado y DR

- Si el clúster de Kubernetes se pierde, el **estado deseado** (Git) permite recrear la plataforma y los CR rápidamente; pero los **datos** solo se recuperan desde **backups externos** o **clústeres réplica** (S51).
- Un CR de "clúster restaurado" (bootstrap desde el almacén de backups) preparado en Git acelera la recuperación y puede probarse periódicamente (S52D2).

### 5.4 Comparación con la gestión de configuración clásica

| Aspecto | Ansible (S56) | Operador + GitOps |
|---|---|---|
| Modelo | Declarativo e idempotente | Declarativo e idempotente |
| Ejecución | Cuando se lanza el playbook (empuje) | Continua (bucle de reconciliación; extracción desde Git) |
| Corrección de desviaciones | En la siguiente ejecución | Automática y continua |
| Conocimiento de la base de datos | En los roles y playbooks | En el operador |
| Orquestación (rolling, switchover) | Codificada en playbooks | Integrada en el operador |

---

## 6. Ejemplos ilustrativos

### 6.1 Cambio de un parámetro y seguimiento de la convergencia

```bash
# En Git (PR revisado): work_mem 16MB → 32MB en el Cluster pg-erp; Argo CD sincroniza.
kubectl -n bases-datos get cluster pg-erp -o jsonpath='{.metadata.generation} {.status.observedGeneration}{"\n"}'
# 18 17          → el operador aún no ha procesado el cambio
# 18 18          → procesado

kubectl -n bases-datos get cluster pg-erp -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
# Ready=True ClusterIsReady
# ContinuousArchiving=True ContinuousArchivingSuccess
# LastBackupSucceeded=True LastBackupSucceeded

kubectl cnpg psql pg-erp -n bases-datos -- -XAtc "SHOW work_mem"
# 32MB           → aplicado con recarga, sin reinicio
```

**Qué representa:** el ciclo completo: cambio declarativo revisado, sincronización GitOps, procesamiento por el operador (`observedGeneration`), condiciones de salud y verificación del efecto en PostgreSQL. (Los nombres de las condiciones son los de CloudNativePG y pueden variar entre versiones.)

### 6.2 Desviación revertida por el operador

```bash
kubectl cnpg psql pg-erp -n bases-datos -- -c "ALTER SYSTEM SET work_mem = '256MB'"
# ERROR:  ALTER SYSTEM is not allowed in this environment
```

**Qué representa:** con `ALTER SYSTEM` deshabilitado (comportamiento por defecto en versiones recientes de CloudNativePG, `allow_alter_system = off` en PostgreSQL 17+), la configuración solo puede cambiar a través del estado deseado. El mensaje exacto depende de la versión.

### 6.3 Aplicación de Argo CD para las bases de datos de un equipo

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: bd-erp
  namespace: argocd
spec:
  project: bases-datos
  source:
    repoURL: https://git.interno.example.com/plataforma/bases-datos.git
    targetRevision: main
    path: erp/produccion
  destination:
    server: https://kubernetes.default.svc
    namespace: bases-datos
  syncPolicy:
    automated:
      selfHeal: true
      prune: false                       # no eliminar recursos automáticamente (protección de bases de datos)
    syncOptions:
      - ServerSideApply=true
  ignoreDifferences:
    - group: postgresql.cnpg.io
      kind: Cluster
      jsonPointers:
        - /spec/instances                # si otro proceso gestionara este campo (ejemplo)
```

**Qué representa:** Git como fuente de verdad del clúster del ERP, con autocorrección de desviaciones pero **sin** eliminación automática (un error en Git no borra la base de datos), y un ejemplo de cómo excluir campos gestionados por otros controladores.

### 6.4 Protección contra eliminaciones

```yaml
metadata:
  name: pg-erp
  annotations:
    argocd.argoproj.io/sync-options: Delete=false      # Argo CD no elimina este recurso aunque desaparezca de Git
```

```text
Además:
- StorageClass con reclaimPolicy: Retain (S58D4).
- RBAC: solo el equipo DBA y el agente GitOps pueden eliminar recursos Cluster.
- Backups externos e inmutables (S51D4): la última línea de defensa.
```

**Qué representa:** varias capas de protección para que un cambio declarativo erróneo (borrar un archivo en Git, `prune`) no destruya una base de datos de producción.

### 6.5 Estado deseado de un clúster de DR preparado en Git

```yaml
# erp/dr/pg-erp-dr.yaml — clúster réplica en otra región (aplicado en el clúster de Kubernetes de DR)
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg-erp-dr
  namespace: bases-datos
spec:
  instances: 2
  imageName: ghcr.io/cloudnative-pg/postgresql:17.2
  storage: { storageClass: ssd-db, size: 200Gi }
  replica:
    enabled: true                         # en un desastre: false → promoción del clúster DR
    source: pg-erp
  bootstrap:
    recovery:
      source: pg-erp
  externalClusters:
    - name: pg-erp
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters: { barmanObjectName: backups-erp-replicado, serverName: pg-erp }
```

**Qué representa:** el clúster de recuperación ante desastres también es estado deseado: existe y se mantiene sincronizado desde el almacén de backups replicado; la promoción en un desastre es un **cambio de una línea** (`enabled: false`) revisado y aplicado según el plan de DR (S51D2). Los campos concretos dependen de la versión del operador.

---

## 7. Estado deseado en PostgreSQL y Oracle

| Aspecto | PostgreSQL con operadores | Oracle |
|---|---|---|
| Recurso declarativo | `Cluster` / `postgresql` / `PostgresCluster` | Recursos del Oracle Database Operator (`SingleInstanceDatabase`, `DataguardBroker`, `AutonomousDatabase`...) |
| Configuración del motor | Parámetros en el CR; `ALTER SYSTEM` deshabilitado | Parámetros iniciales en el CR según el tipo; cambios posteriores con más intervención manual |
| Fuera de Kubernetes | Ansible (S56), Patroni dinámico | Ansible; herramientas de Oracle (OEM, `dbca` con plantillas) |
| GitOps | Habitual | Posible con el operador; menos extendido |

---

## 8. Enfoque profesional DBA

- **Pensar en estado deseado**: definir qué debe ser cada base de datos en el CR y en Git, no en comandos.
- **Todos los cambios de configuración por Git → CR**; las emergencias se regularizan inmediatamente.
- **Conocer el efecto de cada campo** (recarga, reinicio, switchover, recreación) antes de cambiarlo.
- **Leer el `status`**, las condiciones, `observedGeneration` y los eventos para diagnosticar y para encadenar cambios.
- **Proteger los recursos críticos** frente a eliminaciones declarativas (`prune`, owner references, `Retain`, RBAC).
- **Evitar conflictos** entre controladores (un propietario por campo).
- **Incluir el DR en el estado deseado** y probarlo.

---

## 9. Consideraciones técnicas

- **La reconciliación es continua**: un cambio manual puede revertirse en cualquier momento.
- **Eliminar un CR** puede eliminar en cascada sus objetos (incluidos PVC, según políticas).
- **`prune` en GitOps** elimina lo que desaparece de Git.
- **Algunos campos son inmutables** o solo tienen efecto en la creación (bootstrap).
- **Los cambios encadenados** sobre un estado aún no convergido pueden tener efectos inesperados.
- **El estado deseado no contiene los datos**: los backups siguen siendo imprescindibles.
- **El comportamiento ante cada cambio** depende de la versión del operador.

---

## 10. Resumen conceptual

- **Estado deseado** (`spec`) frente a **estado observado** (`status`); **reconciliación** continua, **basada en nivel**, **idempotente** e **incremental**.
- Metadatos clave: **`generation`/`observedGeneration`**, **condiciones**, **eventos**, **owner references**, **finalizadores**.
- **GitOps** (Argo CD, Flux): Git como fuente de verdad, sincronización y autocorrección; cuidado con **`prune`** en bases de datos.
- **Desviaciones**: cambios manuales revertidos o impedidos (`ALTER SYSTEM` deshabilitado); todo cambio por el CR.
- Cada cambio del `spec` desencadena una **acción** concreta (recarga, reinicio rolling, nuevas instancias, expansión); las operaciones imperativas se modelan como objetos o comandos.
- El estado deseado **no incluye los datos**: backups externos y clústeres réplica completan la protección.

---

## 11. Referencias y documentación

- [Kubernetes — Objects in Kubernetes (spec y status)](https://kubernetes.io/docs/concepts/overview/working-with-objects/)
- [Kubernetes — Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Kubernetes — Owners and Dependents / Garbage Collection](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/)
- [Kubernetes — Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)
- [Kubernetes — Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [OpenGitOps — Principles](https://opengitops.dev/)
- [Argo CD — Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Flux — Documentación](https://fluxcd.io/flux/)
- [CloudNativePG — PostgreSQL Configuration](https://cloudnative-pg.io/documentation/current/postgresql_conf/)

# Semana 59 · Día 1 — Contenedores, orquestación y monitoreo: Operadores PostgreSQL

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** El patrón operador y los operadores de PostgreSQL para Kubernetes
> **Tecnologías:** Kubernetes 1.29+; operadores CloudNativePG, Zalando Postgres Operator, Crunchy Postgres for Kubernetes (PGO), StackGres, Percona Operator for PostgreSQL; Oracle Database Operator for Kubernetes como referencia. Las funciones de cada operador cambian con rapidez entre versiones.

---

## 1. Introducción

### 1.1 Definición

Un **operador** de Kubernetes es un **controlador personalizado** que extiende la API de Kubernetes con **recursos propios** (*Custom Resources*, definidos mediante *CustomResourceDefinitions*, CRD) y **codifica el conocimiento operativo** de un sistema: cómo desplegarlo, configurarlo, escalarlo, actualizarlo, hacer backups, recuperarlo y reaccionar ante fallos. Un **operador de PostgreSQL** permite declarar "quiero un clúster PostgreSQL 17 de tres instancias, con replicación, backups diarios a almacenamiento de objetos y PgBouncer", y se encarga de crearlo y **mantenerlo** en ese estado de forma continua.

### 1.2 Propósito

- **Automatizar las tareas del DBA** que en Kubernetes serían imposibles de hacer bien a mano: inicializar réplicas, configurar la replicación, gestionar el failover, actualizar los Services de rol, emitir certificados, programar backups, aplicar parámetros y actualizaciones nodo a nodo.
- **Ofrecer bases de datos como servicio** (autoservicio) dentro de la organización, con un modelo declarativo y estándares comunes.
- **Integrar** la base de datos en el ciclo GitOps de la plataforma (S58D1).

### 1.3 Importancia y contexto

La semana 58 mostró que Kubernetes por sí mismo (StatefulSets, PVC, Services) proporciona identidad, almacenamiento y red, pero **no** sabe qué es un primario, una réplica, el WAL o un backup. El operador es la pieza que aporta ese conocimiento: es, en la práctica, un "DBA automatizado" que reconcilia constantemente. Esta semana cubre los operadores en general (hoy), **CloudNativePG** en detalle (día 2), **Patroni en Kubernetes** (día 3), el concepto de **estado deseado** (día 4) y la **recuperación de pods** (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 El patrón operador

```text
 Usuario / GitOps ──► Recurso personalizado (CR)                 ← estado DESEADO (spec)
                       kind: Cluster
                       spec: { instances: 3, postgresql: {...}, backup: {...} }
                              │
                              ▼  observa (watch)
                       Controlador del operador  ◄──── estado REAL (Pods, PVC, Services, PostgreSQL)
                              │  reconcilia: compara y actúa
                              ▼
                 Crea/actualiza Pods, PVC, Services, Secrets, PDB, configuración de PostgreSQL,
                 promueve réplicas, lanza backups... y publica el resultado en status
```

| Elemento | Función |
|---|---|
| **CRD** | Define el nuevo tipo de recurso (esquema, versiones de la API, validación) |
| **Custom Resource (CR)** | Instancia concreta (el clúster `pg-erp`) con `spec` (deseado) y `status` (observado) |
| **Controlador** | Proceso (normalmente un Deployment en el clúster) que ejecuta el bucle de reconciliación |
| **Webhooks** | Validan y completan los recursos al crearlos (rechazan configuraciones inválidas) |
| **RBAC del operador** | Permisos para gestionar Pods, PVC, Services, Secrets en los namespaces que controla |

### 2.2 Niveles de capacidad de un operador

El *Operator Capability Model* clasifica la madurez de un operador:

| Nivel | Capacidad | Para PostgreSQL |
|---|---|---|
| 1. Instalación básica | Despliegue y configuración | Crear instancias y usuarios |
| 2. Actualizaciones sin interrupción | Parches y versiones menores | Rolling update con switchover |
| 3. Ciclo de vida completo | Backups, recuperación, failover | Backups + PITR + failover automático |
| 4. Visión profunda | Métricas, alertas, logs | Exporter integrado, eventos |
| 5. Piloto automático | Ajuste, escalado y reparación automáticos | Autoreparación de réplicas, ajustes automáticos |

### 2.3 Qué automatiza un operador de PostgreSQL

| Área | Tareas |
|---|---|
| **Despliegue** | Primario + réplicas, `initdb`, clonado de réplicas (`pg_basebackup`), extensiones |
| **Alta disponibilidad** | Detección de fallos, elección y promoción de la réplica, reconfiguración del resto, reincorporación del antiguo primario (`pg_rewind`), protección contra split-brain |
| **Red** | Services `-rw`/`-ro`, etiquetas de rol |
| **Seguridad** | Certificados TLS (servidor, replicación, clientes), usuarios y Secrets |
| **Configuración** | Parámetros de PostgreSQL y `pg_hba` declarativos; recarga o reinicio *rolling* según el parámetro |
| **Backups** | Copias base y archivado continuo de WAL en almacenamiento de objetos (Barman, pgBackRest, WAL-G), instantáneas de volumen, retención |
| **Recuperación** | Restaurar un clúster nuevo desde backups (PITR), clonar clústeres |
| **Actualizaciones** | Versiones menores *rolling*; versiones mayores (según el operador) |
| **Pooling** | PgBouncer gestionado |
| **Monitorización** | Exporter de métricas, PodMonitor para Prometheus |
| **DR** | Clústeres réplica en otra región/clúster de Kubernetes |

---

## 3. Arquitectura

### 3.1 Comparación de operadores de PostgreSQL

| Operador | Gestor de HA | Herramienta de backup | Recursos (CRD) principales | Características destacadas |
|---|---|---|---|---|
| **CloudNativePG** (CNCF) | **Propio** (instance manager; usa la API de Kubernetes, sin DCS externo) | Barman Cloud (como plugin en versiones recientes), instantáneas de volumen | `Cluster`, `Backup`, `ScheduledBackup`, `Pooler`, `Database` | Diseño nativo de Kubernetes (sin StatefulSets), plugin `kubectl cnpg`, clústeres réplica |
| **Zalando Postgres Operator** | **Patroni** (imagen Spilo), DCS Kubernetes | WAL-G (en Spilo) | `postgresql`, `OperatorConfiguration` | Veterano; orientado a equipos (`teamId`); UI opcional |
| **Crunchy PGO** | **Patroni** | **pgBackRest** | `PostgresCluster`, `PGUpgrade` | pgBackRest completo, actualizaciones mayores con `PGUpgrade`, ecosistema Crunchy |
| **StackGres** | **Patroni** | WAL-G | `SGCluster`, `SGBackup`, `SGDistributedLogs`... | Consola web, Envoy, muchas extensiones |
| **Percona Operator for PostgreSQL** | **Patroni** | **pgBackRest** | `PerconaPGCluster` | Basado en PGO; integración con herramientas Percona |

Todos son de código abierto (con ofertas de soporte comercial en varios casos). La elección depende de la madurez, la comunidad, el modelo de HA preferido, la herramienta de backup que domine el equipo, las funciones necesarias y el soporte disponible.

### 3.2 Arquitectura típica de un clúster gestionado

```text
 Namespace bases-datos
 ├── Operador (Deployment, normalmente en su propio namespace)
 ├── CR "pg-erp" (Cluster / postgresql / PostgresCluster)
 ├── Pods pg-erp-1 (primario), pg-erp-2, pg-erp-3 (réplicas)   ← repartidos por nodos/zonas
 │     └── PVC de datos (+ WAL) por instancia
 ├── Services pg-erp-rw / pg-erp-ro / pg-erp-r
 ├── Secrets: usuario de aplicación, superusuario, certificados
 ├── PodDisruptionBudget
 ├── Pooler (PgBouncer, Deployment) + Service
 └── Backups → almacenamiento de objetos externo (S3/Azure Blob/GCS/OCI)
```

### 3.3 El DBA frente al operador

| Antes (servidores) | Con operador |
|---|---|
| Instalar y configurar PostgreSQL, Patroni, etcd, pgBackRest | Declarar un CR |
| Configurar la replicación y los slots | El operador lo hace |
| Runbook de failover | Automático; el DBA supervisa y valida |
| Cambiar parámetros servidor a servidor | Editar el CR (PR en Git) |
| Programar backups con timers | `ScheduledBackup` / sección de backup del CR |
| Restaurar con pgBackRest/Barman | Crear un clúster nuevo con `bootstrap` de recuperación |

El rol del DBA **cambia**, no desaparece: diseñar la configuración, entender qué hace el operador (y qué no), supervisar, diagnosticar cuando el operador no puede resolver algo, planificar capacidad, rendimiento, seguridad, pruebas de restauración y DR.

---

## 4. Funcionamiento interno

### 4.1 Reconciliación

- El operador **observa** los CR y los objetos que gestiona; ante cualquier cambio (o periódicamente) ejecuta la reconciliación.
- La reconciliación es **idempotente**: calcula qué falta o sobra respecto al `spec` y actúa; ejecutarla de nuevo sin cambios no hace nada.
- Publica el resultado en el **`status`** del CR (fase, primario actual, instancias listas, último backup, condiciones) y en **eventos** de Kubernetes.
- Profundización en el día 4 (estado deseado).

### 4.2 Detección de fallos y failover

Dos modelos principales:

| Modelo | Funcionamiento | Operadores |
|---|---|---|
| **Patroni dentro de cada Pod** | Cada instancia ejecuta Patroni, que compite por el bloqueo de líder en un DCS (la API de Kubernetes o etcd); el operador gestiona el ciclo de vida, Patroni la HA | Zalando, Crunchy PGO, StackGres, Percona |
| **Operador + gestor de instancia** | Un gestor de instancia en cada Pod informa al operador; el **operador** decide la promoción usando la API de Kubernetes como fuente de verdad | CloudNativePG |

En ambos casos, el failover implica: detectar que el primario no está disponible, elegir la réplica más avanzada (menor pérdida de datos, S44D5), promoverla, actualizar las etiquetas/Services, reconfigurar las demás réplicas y reincorporar el antiguo primario cuando vuelva (normalmente con `pg_rewind`).

### 4.3 Actualizaciones *rolling*

Para cambios que requieren reinicio (versión menor de la imagen, parámetros estáticos):

1. Reiniciar/actualizar las **réplicas** una a una, esperando a que estén sanas.
2. Hacer **switchover** a una réplica actualizada (o reiniciar el primario, según la configuración).
3. Actualizar el antiguo primario como réplica.

Es exactamente el procedimiento manual de S56D3, ejecutado por el operador.

### 4.4 Backups y recuperación

- **Archivado continuo de WAL** hacia un almacenamiento de objetos + **copias base** periódicas → PITR (S41).
- **Recuperación** = crear un **clúster nuevo** cuyo `bootstrap` indica "recuperar desde este backup hasta este instante" (no se "restaura encima" del clúster existente).
- **Instantáneas de volumen** (S58D4) como método rápido, en los operadores que lo soportan.
- El almacenamiento de backups debe estar **fuera** del clúster de Kubernetes (y, para DR, fuera de la región), con inmutabilidad cuando sea posible (S51D4).

---

## 5. Conceptos técnicos importantes

### 5.1 Criterios para elegir un operador

| Criterio | Preguntas |
|---|---|
| Madurez y comunidad | ¿Adopción, frecuencia de versiones, gobernanza (CNCF, empresa)? |
| HA | ¿Patroni o gestor propio? ¿Sincronía configurable? ¿Protección contra split-brain? |
| Backups | ¿Herramienta (Barman, pgBackRest, WAL-G)? ¿PITR? ¿Instantáneas? ¿Cifrado? |
| Actualizaciones | ¿Menores *rolling*? ¿Mayores integradas? |
| Seguridad | ¿TLS por defecto? ¿Gestión de usuarios? ¿Integración con cert-manager y gestores de secretos? |
| Operación | ¿Plugin de `kubectl`, observabilidad, documentación de recuperación? |
| DR | ¿Clústeres réplica entre clústeres de Kubernetes/regiones? |
| Extensiones | ¿Cómo se añaden (imágenes propias, catálogos de imágenes)? |
| Soporte | ¿Soporte comercial disponible? ¿Compatible con la distribución de Kubernetes usada? |

### 5.2 Riesgos y responsabilidades

| Riesgo | Mitigación |
|---|---|
| Confiar ciegamente en el operador | Entender su comportamiento; pruebas de failover y restauración (S52) |
| Actualizar el operador sin probar | Leer notas de versión; probar en preproducción; fijar versiones (S55D5) |
| Borrar el CR y perder datos/PVC | Políticas de retención; RBAC; backups externos |
| Cambios manuales en PostgreSQL que el operador revierte o no conoce | Todo por el CR (día 4) |
| Dependencia de la API de Kubernetes | Si el plano de control falla, el failover puede no ser posible (según el diseño) |
| Desconocimiento de Kubernetes en el equipo DBA | Formación; colaboración con el equipo de plataforma |

### 5.3 Oracle y operadores

El **Oracle Database Operator for Kubernetes** (OraOperator) gestiona distintos tipos de bases de datos (instancia única en contenedor, bases de datos sharded, Autonomous Database en OCI, bases de datos en OCI/Exadata, Data Guard en algunas configuraciones, y conexiones vía ORDS). Su enfoque y madurez difieren de los operadores de PostgreSQL; el uso en producción debe valorarse según el soporte y la licencia de Oracle.

---

## 6. Ejemplos ilustrativos

### 6.1 Instalación de un operador (ejemplo: CloudNativePG)

```bash
# Instalación con el manifiesto publicado (versión fijada, revisada previamente)
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.25/releases/cnpg-1.25.1.yaml

kubectl -n cnpg-system rollout status deployment/cnpg-controller-manager
kubectl get crds | grep cnpg.io
```

**Qué representa:** el operador se instala una vez por clúster de Kubernetes (con sus CRD, RBAC y webhooks). La versión debe fijarse y actualizarse deliberadamente; la URL y el número de versión son ilustrativos (consultar la versión vigente y la compatibilidad con Kubernetes; también existe un *chart* de Helm).

### 6.2 Un clúster declarado (comparación de dos operadores)

```yaml
# CloudNativePG
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pg-erp
  namespace: bases-datos
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:17.2
  storage: { size: 100Gi, storageClass: ssd-db }
```

```yaml
# Zalando Postgres Operator
apiVersion: acid.zalan.do/v1
kind: postgresql
metadata:
  name: erp-pg-erp            # el nombre debe empezar por el teamId
  namespace: bases-datos
spec:
  teamId: erp
  numberOfInstances: 3
  postgresql: { version: "17" }
  volume: { size: 100Gi, storageClass: ssd-db }
```

**Qué representa:** la misma intención (tres instancias de PostgreSQL 17 con 100 GiB) expresada en los CR de dos operadores distintos; cada uno crea Pods, volúmenes, Services, Secrets y la replicación a partir de esa declaración. Los campos exactos dependen de la versión de cada operador.

### 6.3 Observar lo que hace el operador

```bash
kubectl -n bases-datos get cluster pg-erp
# NAME     AGE   INSTANCES   READY   STATUS                     PRIMARY
# pg-erp   12m   3           3       Cluster in healthy state   pg-erp-1

kubectl -n bases-datos get pods,pvc,svc,secrets -l cnpg.io/cluster=pg-erp
kubectl -n bases-datos describe cluster pg-erp | sed -n '/Status:/,$p'
kubectl -n bases-datos get events --sort-by=.lastTimestamp | tail -20
kubectl -n cnpg-system logs deploy/cnpg-controller-manager | tail -50
```

**Qué representa:** el `status` del CR, los objetos creados, los eventos y los logs del operador son las fuentes para entender qué ha decidido el operador y por qué (por ejemplo, durante un failover o una actualización).

### 6.4 Checklist de adopción de un operador en producción

```text
[ ] Operador elegido con criterios documentados; versión fijada; procedimiento de actualización probado.
[ ] StorageClass de bases de datos (Retain, WaitForFirstConsumer, rendimiento medido).
[ ] Instancias repartidas por nodos y zonas; PDB; requests/limits; probes revisadas.
[ ] Backups a almacenamiento de objetos externo, cifrados; retención; PITR probado.
[ ] Restauración completa probada (clúster nuevo desde backup) y medido el RTA (S52D2).
[ ] Failover y switchover probados (S52D3); comportamiento ante caída de nodo y de zona.
[ ] TLS habilitado; Secrets gestionados (ESO/cert-manager); RBAC del namespace.
[ ] Monitorización y alertas (semana 60); logs centralizados.
[ ] Runbooks actualizados al modelo del operador (S52D4).
[ ] Configuración en Git (GitOps); cambios por PR.
```

**Qué representa:** los requisitos mínimos antes de confiar bases de datos de producción a un operador, enlazando con las prácticas de las Etapas IV y V.

---

## 7. Operadores para PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Oferta | Varios operadores maduros de código abierto | Oracle Database Operator for Kubernetes |
| HA | Replicación en streaming + failover automático (Patroni o gestor propio) | Según el tipo de base de datos soportado (Data Guard en algunas configuraciones) |
| Backups | Barman, pgBackRest, WAL-G, instantáneas | RMAN / servicios de OCI según el tipo |
| Uso habitual en producción | Extendido en organizaciones con plataforma Kubernetes | Más limitado; valorar soporte y licencia |

---

## 8. Enfoque profesional DBA

- **No ejecutar bases de datos de producción en Kubernetes sin operador** (o gestor de HA equivalente).
- **Elegir el operador con criterios explícitos** y fijar su versión.
- **Entender su modelo**: cómo detecta fallos, cómo promueve, cómo hace backups, qué hace al cambiar cada campo.
- **Declarar todo en el CR** y gestionarlo por GitOps; evitar cambios manuales.
- **Backups externos** y **pruebas** periódicas de restauración y failover.
- **Supervisar** el `status`, los eventos y las métricas.
- **Colaborar con el equipo de plataforma** (Kubernetes, almacenamiento, red).

---

## 9. Consideraciones técnicas

- **Los CRD y sus campos** cambian entre versiones del operador.
- **Actualizar el operador** puede desencadenar reinicios *rolling* de las instancias.
- **Eliminar un CR** puede eliminar sus recursos (según el operador y las políticas).
- **El failover** depende de la disponibilidad de la API de Kubernetes (o del DCS).
- **Cada operador** usa imágenes propias o compatibles; las extensiones requieren imágenes adecuadas.
- **La documentación de recuperación** de cada operador debe conocerse antes de necesitarla.

---

## 10. Resumen conceptual

- Un **operador** extiende Kubernetes con **CRD** y un **controlador** que **reconcilia** continuamente el **estado deseado** (`spec`) con el real, publicando el resultado en `status`.
- Un operador de PostgreSQL automatiza despliegue, **replicación**, **failover**, **Services de rol**, **TLS**, **configuración**, **backups/PITR**, **actualizaciones rolling**, **pooling**, **monitorización** y **DR**.
- Principales: **CloudNativePG** (gestor propio, sin DCS externo), **Zalando**, **Crunchy PGO**, **StackGres**, **Percona** (basados en **Patroni**).
- El DBA pasa de ejecutar tareas a **diseñar, supervisar, probar y diagnosticar**; los backups externos y las pruebas siguen siendo imprescindibles.

---

## 11. Referencias y documentación

- [Kubernetes — Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Kubernetes — Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Operator Framework — Operator Capability Levels](https://sdk.operatorframework.io/docs/overview/operator-capabilities/)
- [CloudNativePG — Documentación](https://cloudnative-pg.io/documentation/current/)
- [Zalando Postgres Operator](https://postgres-operator.readthedocs.io/)
- [Crunchy Postgres for Kubernetes (PGO)](https://access.crunchydata.com/documentation/postgres-operator/latest)
- [StackGres](https://stackgres.io/doc/latest/)
- [Percona Operator for PostgreSQL](https://docs.percona.com/percona-operator-for-postgresql/)
- [Oracle Database Operator for Kubernetes](https://github.com/oracle/oracle-database-operator)

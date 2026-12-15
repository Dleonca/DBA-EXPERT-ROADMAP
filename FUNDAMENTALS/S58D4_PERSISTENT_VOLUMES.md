# Semana 58 · Día 4 — Contenedores, orquestación y monitoreo: Persistent Volumes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Almacenamiento persistente en Kubernetes: PV, PVC, StorageClass, CSI e instantáneas para bases de datos
> **Tecnologías:** Kubernetes 1.29+ (algunas funciones, como la política de retención de PVC de StatefulSets o el modo de acceso `ReadWriteOncePod`, dependen de la versión), controladores CSI (discos cloud, SAN, Ceph/Rook, Longhorn, OpenEBS, volúmenes locales), VolumeSnapshots.

---

## 1. Introducción

### 1.1 Definición

En Kubernetes, el almacenamiento persistente se modela con tres objetos:

- **PersistentVolume (PV)**: un volumen concreto de almacenamiento del clúster (un disco cloud, un LUN, un volumen de Ceph, un directorio local), con su capacidad, modo de acceso y política de recuperación.
- **PersistentVolumeClaim (PVC)**: una **solicitud** de almacenamiento hecha por un Pod/aplicación ("necesito 100 GiB, lectura-escritura en un nodo, de la clase `ssd-db`").
- **StorageClass**: una **clase** de almacenamiento que describe cómo aprovisionar PV dinámicamente (proveedor/CSI, tipo de disco, IOPS, cifrado, política de recuperación, expansión, topología).

El **Container Storage Interface (CSI)** es el estándar mediante el cual los proveedores de almacenamiento se integran con Kubernetes.

### 1.2 Propósito

Para una base de datos, el PV contiene **el directorio de datos**, y su comportamiento determina:

- **Durabilidad**: ¿sobreviven los datos al Pod, al nodo, a la zona?
- **Rendimiento**: latencia, IOPS y rendimiento secuencial (S39D4).
- **Movilidad**: ¿puede el Pod reprogramarse en otro nodo o zona con su volumen?
- **Protección**: instantáneas, clonación, expansión, política al borrar.

### 1.3 Importancia y contexto

Los contenedores y Pods son efímeros (días 1–2); los **datos no**. Muchos de los riesgos de las bases de datos en Kubernetes son de almacenamiento: borrar un PVC con política `Delete` elimina el disco; un disco zonal impide reprogramar el Pod en otra zona; un almacenamiento en red lento o con `fsync` poco fiable degrada o pone en riesgo la base de datos. Esta lección se apoya en los volúmenes de Docker (S57D3) y prepara los operadores (semana 59), que gestionan PVC por instancia.

---

## 2. Fundamentos y conceptos

### 2.1 Relación entre objetos

```text
 StorageClass "ssd-db"  (provisioner: ebs.csi.aws.com, type: gp3, iops: 6000, reclaimPolicy: Retain,
                         volumeBindingMode: WaitForFirstConsumer, allowVolumeExpansion: true)
         │  aprovisionamiento dinámico
         ▼
 PVC "datos-pg-erp-0" (100Gi, RWO, storageClassName: ssd-db) ──enlace (bind)──► PV "pvc-7f3a..." (disco real)
         │
         ▼ montado por
 Pod "pg-erp-0" (StatefulSet)
```

- **Aprovisionamiento dinámico**: al crear un PVC de una StorageClass, el CSI crea el disco y el PV automáticamente.
- **Aprovisionamiento estático**: el administrador crea PV de antemano y los PVC se enlazan a los que encajan.
- La relación PVC ↔ PV es **uno a uno**.

### 2.2 Modos de acceso

| Modo | Significado | Uso para bases de datos |
|---|---|---|
| **ReadWriteOnce (RWO)** | Lectura-escritura montado en **un nodo** (varios Pods del mismo nodo podrían montarlo) | **Habitual** para datos de bases de datos (almacenamiento de bloques) |
| **ReadWriteOncePod (RWOP)** | Lectura-escritura por **un único Pod** (estable en versiones recientes; requiere soporte CSI) | Garantía adicional contra dos Pods escribiendo el mismo volumen |
| **ReadOnlyMany (ROX)** | Solo lectura en varios nodos | Datos de referencia |
| **ReadWriteMany (RWX)** | Lectura-escritura en varios nodos (sistemas de archivos de red) | Repositorios de backup compartidos; **no** para el directorio de datos de PostgreSQL (una instancia por directorio de datos) |

### 2.3 Política de recuperación (*reclaim policy*)

| Política | Al eliminar el PVC |
|---|---|
| **Delete** (por defecto en la mayoría de StorageClasses dinámicas) | Se elimina el PV **y el disco subyacente**: los datos se pierden |
| **Retain** | El PV y el disco se conservan (estado `Released`); requiere intervención manual para reutilizarlos o eliminarlos |

Para bases de datos de producción, **`Retain`** (o una política de protección equivalente) evita que un borrado accidental del PVC destruya los datos.

### 2.4 Modo de enlace (*volume binding mode*)

| Modo | Comportamiento |
|---|---|
| `Immediate` | El volumen se crea al crear el PVC, en una zona arbitraria; el Pod puede quedar sin poder planificarse si sus restricciones apuntan a otra zona |
| **`WaitForFirstConsumer`** | El volumen se crea cuando se planifica el Pod, en la **zona del nodo elegido**: respeta afinidades y repartos por zona (**recomendado**) |

---

## 3. Arquitectura

### 3.1 Tipos de almacenamiento para bases de datos

| Tipo | Ejemplos | Ventajas | Inconvenientes |
|---|---|---|---|
| **Bloques en red (cloud/SAN)** | EBS, Azure Disk, Persistent Disk, OCI Block Volume, LUN vía CSI de cabina | Sobrevive al nodo; reasignable a otro nodo de la **misma zona**; instantáneas | Zonal; latencia de red; IOPS por tamaño/tipo |
| **Almacenamiento distribuido definido por software** | Ceph RBD (Rook), Longhorn, Portworx, OpenEBS | Réplica entre nodos/zonas; independencia del proveedor | Latencia adicional; complejidad operativa; escritura replicada |
| **Volúmenes locales** (`local` PV, CSI de discos locales, LVM local) | NVMe del nodo | **Máximo rendimiento** y latencia mínima | El volumen está atado al nodo: si el nodo muere, los datos de esa instancia se pierden con él → requiere **réplicas de base de datos** (la HA la da la base de datos, no el almacenamiento) |
| **Ficheros en red (NFS, SMB, EFS, Azure Files)** | RWX | Compartición | No recomendado para el directorio de datos (semántica de bloqueos y `fsync`, rendimiento); útil para repositorios de backup |

**Patrón habitual con operadores de PostgreSQL**: cada instancia con su propio volumen (de bloques o local), y la **replicación de la base de datos** (streaming) como mecanismo de redundancia, **no** la replicación del almacenamiento. Replicar en ambos niveles multiplica el coste de escritura.

### 3.2 StatefulSets y volúmenes

- `volumeClaimTemplates` crea un **PVC por Pod** (`datos-pg-erp-0`, `datos-pg-erp-1`...).
- Si el Pod se elimina y se recrea, vuelve a montar **su** PVC: mantiene los datos.
- Al **reducir** réplicas o **eliminar** el StatefulSet, los PVC **no** se eliminan por defecto (protección); la política `persistentVolumeClaimRetentionPolicy` (`whenDeleted`, `whenScaled`: `Retain` o `Delete`, estable en versiones recientes) permite cambiarlo.
- Los operadores gestionan sus propios PVC por instancia y pueden separar **datos**, **WAL** y **tablespaces** en volúmenes distintos.

### 3.3 Topología

- Un disco **zonal** solo puede adjuntarse a nodos de su zona: si la zona cae, el Pod no puede trasladarse con su volumen a otra zona.
- Por eso la HA entre zonas se consigue con **instancias en zonas distintas** (topology spread, día 1), cada una con su volumen, sincronizadas por replicación de la base de datos (S44, S50D5).
- `WaitForFirstConsumer` + restricciones de topología garantizan que cada volumen se cree en la zona de su instancia.

---

## 4. Funcionamiento interno

### 4.1 Ciclo de vida de un volumen dinámico

1. Se crea el PVC (por el StatefulSet o el operador) → estado `Pending`.
2. Con `WaitForFirstConsumer`, se espera a que el scheduler asigne el Pod a un nodo.
3. El **provisioner** CSI crea el disco en la zona del nodo y el PV correspondiente → el PVC pasa a `Bound`.
4. El **attacher** adjunta el disco al nodo; el kubelet lo **formatea** (si es nuevo) y lo **monta** en el Pod.
5. Al reprogramar el Pod en otro nodo (misma zona), el disco se **desadjunta** del nodo antiguo y se adjunta al nuevo (si el nodo antiguo no responde, el desadjuntado puede tardar o requerir intervención).
6. Al eliminar el PVC, se aplica la **reclaim policy** del PV.

### 4.2 Expansión de volúmenes

- Con `allowVolumeExpansion: true` en la StorageClass, basta con aumentar `spec.resources.requests.storage` del PVC.
- El CSI amplía el disco y el sistema de archivos (en línea o al reiniciar el Pod, según el controlador).
- **No** se puede reducir un PVC.
- Para PVC creados por `volumeClaimTemplates`, el cambio se hace en **cada PVC** (modificar la plantilla del StatefulSet no altera los PVC existentes); los operadores suelen hacerlo automáticamente al cambiar el tamaño en su recurso.

### 4.3 Instantáneas (VolumeSnapshots)

| Objeto | Función |
|---|---|
| `VolumeSnapshotClass` | Clase de instantáneas del controlador CSI (política de borrado) |
| `VolumeSnapshot` | Instantánea de un PVC |
| `VolumeSnapshotContent` | Instantánea real en el almacenamiento |
| PVC con `dataSource: VolumeSnapshot` | Restaurar/clonar un volumen desde una instantánea |

Para bases de datos:

- Una instantánea de un volumen de PostgreSQL es una copia **consistente tras caída** (*crash-consistent*) si datos y WAL están en el **mismo volumen** (o en instantáneas atómicas de grupo); al restaurarla, PostgreSQL hace recuperación de caída.
- Para usarla como backup con PITR se coordina con `pg_backup_start`/`pg_backup_stop` y el archivado de WAL; algunos operadores (por ejemplo, CloudNativePG) soportan **backups basados en instantáneas de volumen** de forma integrada.
- Las instantáneas suelen residir en el mismo sistema de almacenamiento o región: **no sustituyen** a los backups externos e inmutables (S51D3–D4).

### 4.4 Rendimiento y durabilidad

| Aspecto | Comprobación |
|---|---|
| Latencia de `fsync` | `pg_test_fsync` dentro del Pod (S57D3) |
| IOPS y rendimiento | `fio` en un Pod de pruebas con la misma StorageClass |
| Límites del proveedor | IOPS/rendimiento por tamaño o tipo de disco; límites por nodo (instancia) |
| Caché de escritura | Que el almacenamiento garantice la persistencia de las escrituras sincronizadas |
| Sistema de archivos | `fsType` (ext4/xfs) en la StorageClass |
| Ruido de vecinos | Almacenamiento compartido entre muchas cargas |

---

## 5. Conceptos técnicos importantes

### 5.1 Riesgos de pérdida de datos

| Acción | Riesgo | Protección |
|---|---|---|
| `kubectl delete pvc` con `reclaimPolicy: Delete` | Se elimina el disco | StorageClass con `Retain`; RBAC restrictivo; backups |
| Eliminar el namespace | Elimina todos sus PVC (y con `Delete`, los discos) | RBAC, protección de namespaces críticos, `Retain` |
| Eliminar el recurso del operador | Según el operador, puede eliminar PVC | Revisar la política del operador; backups |
| Volumen local en un nodo que se reemplaza | Los datos desaparecen con el nodo | Réplicas de base de datos; backups |
| Forzar la eliminación de un Pod cuyo nodo no responde | Dos Pods podrían montar el mismo volumen si el nodo seguía vivo | Confirmar que el nodo está apagado; RWOP; *fencing* |

El **finalizador** `kubernetes.io/pvc-protection` impide eliminar un PVC mientras un Pod lo usa, pero no protege frente a un borrado cuando el Pod ya no existe.

### 5.2 Separación de volúmenes en PostgreSQL

| Volumen | Contenido | Motivo |
|---|---|---|
| Datos (`PGDATA`) | Tablas, índices, catálogo | Principal |
| WAL (`pg_wal`) | Registro de transacciones | Aislar la E/S secuencial y síncrona; evitar que un llenado del WAL comparta espacio con los datos |
| Tablespaces | Datos específicos | Distintas clases de almacenamiento |
| Repositorio de backups | No en el clúster de base de datos: almacenamiento de objetos externo | Independencia de fallos |

### 5.3 Monitorización del espacio

- El uso de los volúmenes se observa con métricas del kubelet (`kubelet_volume_stats_used_bytes`, `..._capacity_bytes`) en Prometheus (semana 60) y desde la base de datos.
- Un volumen de WAL lleno detiene PostgreSQL (S41, S52D4 RB-PG-11): alertas tempranas y expansión planificada.

### 5.4 Oracle Database en Kubernetes

- Volúmenes RWO por base de datos para datafiles, redo, control files y FRA (según la configuración del operador o de la imagen).
- Rendimiento de redo: almacenamiento de baja latencia.
- RAC requiere almacenamiento **compartido** con semántica de clúster (ASM sobre discos compartidos): no es un patrón habitual en Kubernetes.
- Backups con RMAN hacia almacenamiento externo (objetos, NFS dedicado), no solo instantáneas.

---

## 6. Ejemplos ilustrativos

### 6.1 StorageClass para bases de datos (ejemplo en AWS)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ssd-db
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "6000"
  throughput: "250"
  encrypted: "true"
  csi.storage.k8s.io/fstype: xfs
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

**Qué representa:** una clase dedicada a bases de datos: discos cifrados con IOPS y rendimiento fijados, sistema de archivos XFS, **conservación** del disco si se borra el PVC, creación en la zona del Pod y posibilidad de ampliar. Los parámetros son específicos de cada controlador CSI.

### 6.2 StatefulSet con volúmenes separados para datos y WAL

```yaml
spec:
  template:
    spec:
      containers:
        - name: postgres
          image: postgres:17.2
          env:
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
            - { name: POSTGRES_INITDB_WALDIR, value: /var/lib/postgresql/wal/pg_wal }
          volumeMounts:
            - { name: datos, mountPath: /var/lib/postgresql/data }
            - { name: wal,   mountPath: /var/lib/postgresql/wal }
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  volumeClaimTemplates:
    - metadata: { name: datos }
      spec:
        storageClassName: ssd-db
        accessModes: [ReadWriteOncePod]
        resources: { requests: { storage: 200Gi } }
    - metadata: { name: wal }
      spec:
        storageClassName: ssd-db
        accessModes: [ReadWriteOncePod]
        resources: { requests: { storage: 50Gi } }
```

**Qué representa:** cada instancia recibe dos PVC propios (datos y WAL) de la clase de bases de datos, con acceso exclusivo por Pod, y los PVC se conservan aunque se elimine o reduzca el StatefulSet. (`ReadWriteOncePod` requiere soporte del CSI; si no lo hay, `ReadWriteOnce`.)

### 6.3 Ampliar el volumen de WAL

```bash
kubectl -n bases-datos get pvc
# NAME            STATUS  VOLUME        CAPACITY  ACCESS MODES  STORAGECLASS
# wal-pg-erp-0    Bound   pvc-91c2...   50Gi      RWOP          ssd-db

kubectl -n bases-datos patch pvc wal-pg-erp-0 \
  -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'
kubectl -n bases-datos describe pvc wal-pg-erp-0 | grep -iE 'capacity|condition|resiz'
kubectl -n bases-datos exec pg-erp-0 -- df -h /var/lib/postgresql/wal
```

**Qué representa:** expansión de un volumen en uso (si el CSI la admite en línea), con verificación del tamaño visto por el contenedor. La causa del crecimiento del WAL (slot inactivo, archivado fallido) debe investigarse igualmente.

### 6.4 Instantánea y clon de un volumen

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: datos-pg-lab-0-20261215
  namespace: bases-datos
spec:
  volumeSnapshotClassName: csi-snapclass
  source:
    persistentVolumeClaimName: datos-pg-lab-0
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: datos-pg-lab-clon
  namespace: bases-datos
spec:
  storageClassName: ssd-db
  dataSource:
    name: datos-pg-lab-0-20261215
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 10Gi } }
```

**Qué representa:** una instantánea del volumen de datos (con datos y WAL en el mismo volumen, consistente tras caída) y un PVC nuevo creado a partir de ella, útil para clonar un entorno de pruebas o para una prueba de restauración (S52D2). No sustituye a un backup externo con PITR.

### 6.5 Recuperar un PV conservado (`Retain`) tras borrar su PVC

```bash
kubectl get pv | grep Released
# pvc-7f3a...  200Gi  RWO  Retain  Released  bases-datos/datos-pg-erp-0  ssd-db

# 1. Eliminar la referencia al PVC antiguo para que el PV vuelva a estar disponible
kubectl patch pv pvc-7f3a... -p '{"spec":{"claimRef":null}}'
# 2. Crear un PVC nuevo que apunte explícitamente a ese PV (spec.volumeName: pvc-7f3a...)
```

**Qué representa:** con la política `Retain`, un borrado accidental del PVC es recuperable: el disco sigue existiendo y puede volver a enlazarse a un PVC nuevo (procedimiento a documentar en un runbook, S52D4).

---

## 7. Almacenamiento para PostgreSQL y Oracle en Kubernetes

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Volúmenes por instancia | Datos, WAL, tablespaces (operadores lo soportan) | Datafiles, redo, FRA |
| Redundancia | Replicación en streaming entre instancias (preferible a la replicación de almacenamiento) | Data Guard (según operador); RAC no habitual |
| Volúmenes locales | Viables con réplicas suficientes (operadores lo contemplan) | Poco habitual |
| Instantáneas | Backups basados en instantáneas integrados en algunos operadores | Coordinadas con modo backup / RMAN |
| Backups | pgBackRest/Barman hacia almacenamiento de objetos | RMAN hacia almacenamiento externo |

---

## 8. Enfoque profesional DBA

- **StorageClass dedicada** para bases de datos: rendimiento medido, cifrado, **`Retain`**, **`WaitForFirstConsumer`**, expansión permitida.
- **Un volumen por instancia** (RWO/RWOP); nunca RWX para el directorio de datos.
- **Redundancia con replicación de la base de datos** e instancias repartidas por zonas; no confiar en que un disco zonal "viaje" entre zonas.
- **Separar datos y WAL** cuando la carga lo justifique.
- **Proteger contra borrados**: RBAC, `Retain`, políticas de retención del StatefulSet, revisión del comportamiento del operador.
- **Instantáneas para clones y restauraciones rápidas**; **backups externos** con PITR igualmente.
- **Medir** (`pg_test_fsync`, `fio`) y **monitorizar** el uso de los volúmenes.

---

## 9. Consideraciones técnicas

- **`reclaimPolicy: Delete`** (habitual por defecto) elimina el disco al borrar el PVC.
- **Los discos zonales** no se mueven entre zonas.
- **Los PVC no se pueden reducir**.
- **Modificar `volumeClaimTemplates`** no cambia los PVC existentes.
- **Los volúmenes locales** se pierden con el nodo.
- **Las instantáneas** son consistentes tras caída solo si incluyen datos y WAL de forma atómica.
- **El desadjuntado de discos** de nodos que no responden puede bloquear la reprogramación.
- **Las funciones** (RWOP, políticas de retención de PVC, instantáneas) dependen de las versiones de Kubernetes y del CSI.

---

## 10. Resumen conceptual

- **PV** (volumen real), **PVC** (solicitud), **StorageClass** (cómo aprovisionar) y **CSI** (integración con el almacenamiento).
- **Modos de acceso**: RWO / **RWOP** para bases de datos; RWX solo para compartición (backups). **Reclaim policy**: **Retain** para datos valiosos. **Binding**: **WaitForFirstConsumer**.
- **StatefulSets**: un PVC por Pod que lo sigue; política de retención de PVC.
- Tipos de almacenamiento: **bloques en red** (zonal), **distribuido**, **local** (rendimiento máximo, requiere réplicas), **ficheros** (no para datos).
- **Expansión**, **instantáneas** (consistentes tras caída; clones) y **backups externos** (imprescindibles).
- La redundancia de la base de datos la aporta la **replicación entre instancias**, no el almacenamiento.

---

## 11. Referencias y documentación

- [Kubernetes — Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes — Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes — Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [Kubernetes — StatefulSets (PersistentVolumeClaim retention)](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes — Expanding Persistent Volumes Claims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#expanding-persistent-volumes-claims)
- [Kubernetes CSI Developer Documentation](https://kubernetes-csi.github.io/docs/)
- [CloudNativePG — Storage](https://cloudnative-pg.io/documentation/current/storage/)
- [PostgreSQL — Backup and Restore: File System Level Backup (instantáneas consistentes)](https://www.postgresql.org/docs/current/backup-file.html)

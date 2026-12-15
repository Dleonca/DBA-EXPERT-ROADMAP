# Semana 59 · Día 5 — Contenedores, orquestación y monitoreo: Recuperación de pods

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Recuperación de instancias PostgreSQL en Kubernetes: escenarios de fallo, comportamiento de los operadores y procedimientos del DBA
> **Tecnologías:** Kubernetes 1.29+, CloudNativePG 1.24+ y operadores basados en Patroni (comandos y anotaciones dependen de la versión), PostgreSQL 16/17.

---

## 1. Introducción

### 1.1 Definición

La **recuperación de pods** comprende los mecanismos automáticos y los procedimientos manuales con los que una instancia de base de datos que se ejecuta en un Pod vuelve a un estado sano tras un fallo: el reinicio de un contenedor, la recreación de un Pod, su reprogramación en otro nodo, la reconstrucción de una réplica a partir del primario, el failover cuando falla el primario, y —en el peor caso— la restauración del clúster desde backups.

### 1.2 Propósito

- **Restablecer** el servicio y la redundancia (número de réplicas sanas) lo antes posible.
- **Preservar los datos** y evitar *split-brain*.
- **Entender qué hace el operador** en cada escenario y **cuándo** debe intervenir el DBA.
- **Disponer de runbooks** específicos de Kubernetes (S52D4).

### 1.3 Importancia y contexto

Esta lección cierra la semana de operadores y aplica todo lo visto: Pods y probes (S58D2), Services (S58D3), volúmenes (S58D4), operadores (días 1–3) y estado deseado (día 4). Los fallos en Kubernetes tienen formas propias (Pod en `CrashLoopBackOff`, nodo `NotReady`, PVC que no se puede adjuntar, volumen local perdido) que se suman a los fallos clásicos de PostgreSQL (disco lleno, corrupción, réplica desincronizada). El DBA debe saber distinguirlos y actuar con seguridad.

---

## 2. Fundamentos y conceptos

### 2.1 Capas de recuperación

| Capa | Mecanismo | Quién actúa | Ejemplo |
|---|---|---|---|
| **Contenedor** | Reinicio por `restartPolicy` / fallo de liveness | kubelet | PostgreSQL muere por OOM y el contenedor se reinicia (recuperación de caída con WAL) |
| **Pod** | Recreación del Pod con el **mismo PVC** | StatefulSet / operador | Pod eliminado; vuelve con sus datos |
| **Nodo** | Reprogramación en otro nodo (si el volumen puede moverse) | Kubernetes + operador | Nodo apagado; disco de red reasignado |
| **Rol** | **Failover**: promoción de una réplica | Operador / Patroni | Primario caído |
| **Instancia** | Reconstrucción de una réplica desde el primario (`pg_basebackup`/`pg_rewind`) | Operador / DBA | PVC perdido, datos corruptos en una réplica |
| **Clúster** | Restauración desde backups (PITR) o promoción de un clúster réplica (DR) | DBA (con el operador) | Pérdida de todas las instancias, error lógico, desastre regional |

### 2.2 Señales de diagnóstico

| Señal | Dónde |
|---|---|
| Estado del Pod (`Pending`, `CrashLoopBackOff`, `Terminating`, `Unknown`) | `kubectl get pods` |
| Último estado del contenedor (`OOMKilled`, código de salida) | `kubectl describe pod` |
| Eventos (`FailedScheduling`, `FailedAttachVolume`, `FailedMount`, `Unhealthy`, `Killing`) | `kubectl get events`, `describe` |
| Logs actuales y anteriores | `kubectl logs [--previous]` |
| Estado del clúster según el operador | `kubectl cnpg status` / `patronictl list` / `status` del CR |
| Estado de los nodos | `kubectl get nodes`, `describe node` |
| Estado de PVC/PV | `kubectl get pvc,pv`, `VolumeAttachment` |
| Logs del operador | `kubectl logs` del Deployment del operador |

### 2.3 Principios

| Principio | Motivo |
|---|---|
| **Diagnosticar antes de actuar** | Eliminar un Pod o un PVC "para ver si se arregla" puede destruir la única copia de datos |
| **Dejar actuar al operador** en los escenarios que gestiona | Sus acciones están coordinadas (rol, Services, slots) |
| **Nunca forzar dos primarios** | Antes de forzar una eliminación o una promoción, confirmar que el primario anterior está realmente detenido |
| **Recuperar la redundancia** | Tras un failover, el clúster está degradado hasta que vuelve el número de réplicas |
| **Registrar** | Línea de tiempo del incidente y revisión posterior (S52D5) |

---

## 3. Arquitectura: escenarios y respuesta

### 3.1 Matriz de escenarios

| Escenario | Comportamiento automático (operador típico) | Intervención del DBA |
|---|---|---|
| **Proceso PostgreSQL muere** (OOM, error) en una réplica | Reinicio del contenedor; recuperación de caída; vuelve a replicar | Investigar la causa (límites de memoria, parámetros) |
| **Proceso PostgreSQL muere en el primario** | Si se recupera rápido: reinicio en el mismo Pod; si no: failover a la réplica más avanzada | Investigar; verificar la reincorporación del antiguo primario |
| **Pod eliminado** | Recreado con el mismo PVC; rol conservado o failover si era el primario y tardó | Ninguna (salvo que no vuelva) |
| **Nodo caído** con almacenamiento de red | Failover si era el primario; el Pod se recrea en otro nodo de la misma zona cuando el volumen se libera | Confirmar el estado del nodo; si el Pod queda en `Terminating`/`Unknown`, actuar con *node shutdown* gestionado o eliminación forzada **solo** si el nodo está apagado |
| **Nodo caído** con **almacenamiento local** | Failover; la instancia no puede volver hasta que vuelva el nodo | Si el nodo no vuelve: eliminar la instancia y su PVC para que el operador cree una nueva réplica en otro nodo |
| **PVC/volumen lleno** | PostgreSQL se detiene (WAL lleno) o falla escrituras; el operador puede detectar falta de espacio | Ampliar el PVC (S58D4) y corregir la causa (slots, archivado) |
| **Réplica con datos corruptos o desincronizada** (timeline divergente, WAL eliminado) | Algunos operadores intentan `pg_rewind`; si no es posible, la instancia queda no sana | Reconstruir la réplica (eliminar instancia y PVC / `patronictl reinit`) |
| **Zona caída** | Failover a una instancia de otra zona (si existe) | Recuperar la redundancia cuando vuelva la zona o aumentar instancias en las zonas sanas |
| **Operador caído** | Los Pods siguen funcionando; con CloudNativePG no hay failover hasta que el operador vuelve; con Patroni, la HA sigue funcionando | Restaurar el operador |
| **API de Kubernetes inaccesible** | Con Patroni, el líder se degrada tras el TTL (salvo failsafe); con CloudNativePG, el primario puede seguir sirviendo pero no hay cambios de rol | Restaurar el plano de control |
| **Error lógico** (borrado de datos) | Replicado a todas las instancias | PITR en un clúster nuevo (S59D2) |
| **Pérdida del clúster de Kubernetes / región** | — | Promover el clúster réplica de DR o restaurar desde el almacén de backups en otro clúster |

### 3.2 Aislamiento (*fencing*) en Kubernetes

| Mecanismo | Efecto |
|---|---|
| **Fencing de CloudNativePG** (`kubectl cnpg fencing on`, anotación `cnpg.io/fencedInstances`) | Detiene PostgreSQL en la(s) instancia(s) indicada(s) manteniendo el Pod y el PVC: permite investigar los datos sin que la instancia participe en el clúster; si se aísla el primario, no se promueve otro automáticamente |
| **`patronictl pause`** | Desactiva el failover automático (mantenimiento) |
| **Eliminación del Pod con el nodo confirmado apagado** | Permite al StatefulSet recrear el Pod en otro nodo |
| **`out-of-service` taint / *non-graceful node shutdown*** | Indica a Kubernetes que un nodo está apagado para que libere sus volúmenes y Pods |
| **Hibernación** (`kubectl cnpg hibernate on`) | Detiene todo el clúster conservando los PVC |

### 3.3 Reincorporación del antiguo primario

Tras un failover, el antiguo primario puede haber recibido escrituras que no llegaron a la réplica promovida (en replicación asíncrona). Al volver:

1. El operador/Patroni detecta que ya no es el líder.
2. Intenta **`pg_rewind`** (requiere `wal_log_hints` o checksums de datos) para alinear su historia con el nuevo primario (S46D4).
3. Si `pg_rewind` no es posible, la instancia debe **reconstruirse** desde el primario.
4. Las transacciones que solo existían en el antiguo primario **se pierden** (es la pérdida de datos del RPO de un failover asíncrono, S51D1): en replicación síncrona no debería haberlas.

---

## 4. Funcionamiento interno

### 4.1 Recreación de un Pod de CloudNativePG

- El operador mantiene un Pod por instancia; si un Pod desaparece, lo **recrea con el mismo nombre y el mismo PVC**.
- Si el PVC de una instancia se pierde (almacenamiento local, borrado), el operador **no** puede recuperar esa instancia: se elimina (`kubectl cnpg destroy`) y el operador crea una **instancia nueva** (con un número nuevo) clonando del primario, hasta volver al número de `instances` declarado.
- Para el primario, si su Pod no vuelve a estar sano en el tiempo previsto (y `failoverDelay`), el operador promueve una réplica.

### 4.2 Recreación con Patroni y StatefulSet

- El StatefulSet recrea el Pod con el **mismo nombre y PVC**; Patroni arranca y se reincorpora.
- Si el PVC está vacío (perdido y recreado), Patroni **clona** automáticamente desde el líder (método de creación de réplicas configurado: `basebackup`, WAL-G, pgBackRest).
- `patronictl reinit <cluster> <miembro>` fuerza la reconstrucción de una réplica.

### 4.3 Nodos que no responden

1. El nodo pasa a `NotReady`; tras el tiempo de tolerancia (por defecto unos 5 minutos), sus Pods se marcan para eliminación, pero quedan en `Terminating` porque el kubelet no confirma.
2. Los Pods de StatefulSets (y los de operadores que siguen el mismo criterio de seguridad) **no** se recrean en otro nodo mientras el antiguo no se confirme detenido.
3. Un volumen RWO sigue **adjunto** al nodo antiguo hasta que se desadjunta.
4. La base de datos sigue funcionando gracias al **failover** a otra instancia; la redundancia se recupera cuando el nodo vuelve o cuando el DBA confirma que está apagado y libera la instancia.

Forzar la eliminación de un Pod (`--grace-period=0 --force`) con el nodo todavía vivo puede llevar a **dos procesos** escribiendo el mismo volumen o a **dos primarios**: solo se hace tras confirmar el apagado (consola del hipervisor o de la nube).

### 4.4 Recuperación de caída dentro del Pod

Cuando PostgreSQL se reinicia tras una parada no limpia, reproduce el WAL desde el último checkpoint. Con mucho WAL pendiente puede tardar minutos: la **startup probe** debe permitirlo (S58D2); de lo contrario, Kubernetes reinicia el contenedor en bucle. Los operadores configuran sus probes teniendo esto en cuenta (y permiten ajustar el tiempo de arranque).

---

## 5. Conceptos técnicos importantes

### 5.1 Runbooks específicos de Kubernetes

| Runbook | Contenido clave |
|---|---|
| RB-K8S-PG-01 Pod en `CrashLoopBackOff` | `describe`, `logs --previous`, causas (OOM, permisos, configuración, versión mayor incompatible, volumen lleno) |
| RB-K8S-PG-02 Nodo `NotReady` con instancia de base de datos | Verificar failover; confirmar el estado del nodo; *out-of-service taint* o esperar; recuperación de la redundancia |
| RB-K8S-PG-03 Réplica no sana / desincronizada | `status` del operador; lag; slots; reconstrucción |
| RB-K8S-PG-04 Volumen lleno | Ampliar PVC; causa (WAL, slots, archivado); limpieza |
| RB-K8S-PG-05 Restauración PITR en clúster nuevo | Identificar el instante; CR de recuperación; validación; redirección de la aplicación |
| RB-K8S-PG-06 Pérdida del clúster de Kubernetes | Promoción del clúster de DR o restauración en otro clúster; DNS/Services; GitOps |

### 5.2 Evitar daños durante la recuperación

| Acción peligrosa | Riesgo | Alternativa |
|---|---|---|
| `kubectl delete pvc` de una instancia sin comprobar su rol | Eliminar los datos del primario o de la única réplica sana | `kubectl cnpg status` / `patronictl list` antes; aislar (fencing) para investigar |
| Eliminar el CR del clúster para "empezar de cero" | Borrado en cascada de Pods y PVC | Nunca en producción; restauración en un clúster nuevo |
| Forzar la eliminación de Pods con el nodo en estado desconocido | Dos primarios / dos escritores | Confirmar apagado |
| Promover manualmente una réplica con el operador activo | Conflicto con las decisiones del operador | Usar el comando del operador (`cnpg promote`, `patronictl failover`) |
| Editar etiquetas de rol a mano | Tráfico al Pod equivocado | Dejar que el operador las gestione |

### 5.3 Pruebas de recuperación

Las mismas prácticas de S52D2–D3 se aplican en Kubernetes, con escenarios propios:

| Prueba | Método |
|---|---|
| Eliminación del Pod primario | `kubectl delete pod pg-erp-1` → medir tiempo hasta nuevo primario y reconexión |
| Fallo de nodo | Vaciar/apagar el nodo del primario |
| Fallo de zona | Aislar o apagar los nodos de una zona |
| Pérdida de PVC de una réplica | Destruir la instancia y medir la reconstrucción |
| OOM | Carga que supere el límite de memoria |
| Caída del operador | Escalar el Deployment del operador a 0 y provocar un fallo |
| PITR | Clúster nuevo desde el almacén de backups; validación de datos |
| DR | Promoción del clúster réplica en otra región |

Herramientas de **ingeniería del caos** (Chaos Mesh, LitmusChaos) automatizan la inyección de fallos en Kubernetes.

### 5.4 Métricas de recuperación

- **Tiempo hasta nuevo primario** (detección + promoción + actualización del Service).
- **Tiempo hasta reconexión de las aplicaciones** (depende de los reintentos de los clientes y del pooler).
- **Datos perdidos** (RPO real: transacciones confirmadas en el antiguo primario no presentes en el nuevo).
- **Tiempo hasta recuperar la redundancia** (réplica reconstruida y sincronizada).
- **RTA de una restauración completa** (PITR).

---

## 6. Ejemplos ilustrativos

### 6.1 Prueba controlada: eliminación del Pod primario (CloudNativePG)

```bash
kubectl cnpg status pg-erp -n bases-datos | grep -E 'Primary instance|Status'
# Primary instance: pg-erp-1
# Status:           Cluster in healthy state

date -u +%T; kubectl -n bases-datos delete pod pg-erp-1 --wait=false
kubectl -n bases-datos get pods -l cnpg.io/cluster=pg-erp -L cnpg.io/instanceRole -w
# pg-erp-1   0/1   Terminating   primary
# pg-erp-2   1/1   Running       primary        ← promovida
# pg-erp-1   0/1   Running       replica        ← recreado como réplica (con pg_rewind si es necesario)
# pg-erp-1   1/1   Running       replica

kubectl cnpg status pg-erp -n bases-datos | grep -E 'Primary instance|Status'
kubectl -n bases-datos get events --sort-by=.lastTimestamp | grep -iE 'failover|promot|switch' | tail
```

**Qué representa:** un simulacro de fallo del primario: el operador promueve la réplica más avanzada, el Service `-rw` la sigue y el Pod eliminado vuelve como réplica. Con un cliente de prueba conectado al Service se mide el tiempo de indisponibilidad (S52D3). (Según la configuración, el operador puede esperar a que el Pod recreado vuelva antes de promover, si lo hace dentro del tiempo previsto.)

### 6.2 Nodo caído con el Pod en `Terminating`

```bash
kubectl get nodes
# worker-2   NotReady   <none>   41d   v1.30.4

kubectl -n bases-datos get pods -o wide -l cnpg.io/cluster=pg-erp
# pg-erp-1   1/1   Terminating   ...   worker-2
# pg-erp-2   1/1   Running       ...   worker-1   (primario tras failover)
# pg-erp-3   1/1   Running       ...   worker-3

# 1. Confirmar en la consola de la nube/hipervisor que worker-2 está APAGADO.
# 2. Marcar el nodo como fuera de servicio (non-graceful node shutdown) para liberar Pods y volúmenes:
kubectl taint nodes worker-2 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
# 3. El Pod se elimina, el volumen se desadjunta y la instancia se recrea en otro nodo de la misma zona.
# 4. Cuando worker-2 se repare y vuelva, retirar el taint:
kubectl taint nodes worker-2 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute-
```

**Qué representa:** el servicio ya continúa tras el failover; el procedimiento recupera la **redundancia** de forma segura, solo después de confirmar que el nodo está realmente apagado (si no, dos instancias podrían escribir el mismo volumen). Con almacenamiento local, la instancia no puede trasladarse y se recrea desde el primario (6.3).

### 6.3 Reconstrucción de una réplica

```bash
# CloudNativePG: eliminar la instancia dañada y sus PVC; el operador crea otra (con un número nuevo)
kubectl cnpg status pg-erp -n bases-datos          # confirmar que pg-erp-3 es una RÉPLICA
kubectl cnpg destroy pg-erp 3 -n bases-datos
kubectl -n bases-datos get pods -l cnpg.io/cluster=pg-erp -w
# pg-erp-4-join-xxxxx   0/1   Running      ← Job que clona desde el primario
# pg-erp-4              1/1   Running

# Patroni (StatefulSet / operadores basados en Patroni)
kubectl -n bases-datos exec pg-erp-0 -- patronictl reinit pg-erp pg-erp-2 --force
```

**Qué representa:** cuando los datos de una réplica no son recuperables (PVC perdido, corrupción, historia divergente sin `pg_rewind` posible), se reconstruye desde el primario. Antes de destruir nada, se verifica el **rol** de la instancia.

### 6.4 Aislamiento para investigar una instancia

```bash
kubectl cnpg fencing on pg-erp pg-erp-3 -n bases-datos
# PostgreSQL detenido en pg-erp-3; Pod y PVC conservados; la instancia no participa en el clúster
kubectl -n bases-datos exec -it pg-erp-3 -- ls -l /var/lib/postgresql/data/pgdata/pg_wal | tail
kubectl -n bases-datos exec -it pg-erp-3 -- pg_controldata /var/lib/postgresql/data/pgdata | head -20
kubectl cnpg fencing off pg-erp pg-erp-3 -n bases-datos
```

**Qué representa:** examinar los archivos de una instancia problemática (por ejemplo, tras un error de corrupción) sin que el operador la reinicie o la reconstruya mientras tanto. El aislamiento del primario impide la promoción automática de otra instancia: usarlo con cuidado.

### 6.5 Volumen de WAL lleno

```bash
kubectl -n bases-datos logs pg-erp-2 | grep -i 'No space left'
# PANIC:  could not write to file "pg_wal/xlogtemp.123": No space left on device

kubectl cnpg status pg-erp -n bases-datos | grep -A8 -i 'Replication Slots'   # ¿slot inactivo reteniendo WAL?
kubectl cnpg status pg-erp -n bases-datos | grep -i 'WAL archiving'           # ¿archivado fallando?

# Ampliar el almacenamiento de WAL en el estado deseado (PR en Git): walStorage.size 50Gi → 100Gi
kubectl -n bases-datos get pvc -l cnpg.io/cluster=pg-erp
```

**Qué representa:** el mismo incidente de S52D4 (RB-PG-11) en Kubernetes: se diagnostica la **causa** (slot, archivado) y se amplía el volumen a través del CR. No se borran archivos de `pg_wal` a mano.

### 6.6 Restauración del clúster tras un error lógico

```bash
# 1. Identificar el instante anterior al error (logs de la aplicación, auditoría): 2026-12-15 10:42:00 CET
# 2. Crear el clúster pg-erp-restaurado con bootstrap.recovery y targetTime (S59D2, ejemplo 6.3)
kubectl apply -f pg-erp-restaurado.yaml
kubectl -n bases-datos wait --for=condition=Ready cluster/pg-erp-restaurado --timeout=60m
# 3. Validar los datos restaurados
kubectl cnpg psql pg-erp-restaurado -n bases-datos -- -d erp -c "SELECT count(*) FROM facturas WHERE fecha >= '2026-12-01'"
# 4. Decidir: extraer los datos borrados hacia el clúster original, o redirigir la aplicación al restaurado
```

**Qué representa:** ante un error lógico (replicado a todas las instancias), ninguna recuperación de Pods sirve: la solución es una **PITR en un clúster nuevo**, con validación antes de decidir cómo reincorporar los datos (S41D2, S52D2).

---

## 7. Recuperación en CloudNativePG y en operadores basados en Patroni

| Escenario | CloudNativePG | Patroni (StatefulSet / Zalando / PGO) |
|---|---|---|
| Fallo del primario | Failover decidido por el operador | Failover decidido por Patroni (clave de líder) |
| Operador caído | Sin failover hasta que vuelve | La HA sigue funcionando |
| Reconstruir réplica | `kubectl cnpg destroy` (instancia nueva) | `patronictl reinit` / eliminar Pod y PVC |
| Aislamiento | `kubectl cnpg fencing` | `patronictl pause`, `nofailover` |
| Reincorporación del antiguo primario | Automática (`pg_rewind`) | Automática (`use_pg_rewind`) |
| PITR | Clúster nuevo con `bootstrap.recovery` | Clúster nuevo / clon desde backup (según operador: WAL-G, pgBackRest) |
| DR | Clúster réplica (`spec.replica`) | Standby cluster de Patroni / funciones del operador |

---

## 8. Enfoque profesional DBA

- **Conocer el comportamiento del operador** en cada escenario de fallo y documentarlo en runbooks específicos de Kubernetes.
- **Diagnosticar con `status`, eventos, `describe` y logs** antes de actuar.
- **Dejar actuar al operador** y verificar el resultado; intervenir con sus herramientas (`cnpg promote`/`destroy`/`fencing`, `patronictl`).
- **Nunca forzar** eliminaciones o promociones sin confirmar que el primario anterior está detenido.
- **Recuperar la redundancia** tras cada failover.
- **Separar fallos de infraestructura** (Pod, nodo, volumen) de **fallos lógicos** (PITR) y **desastres** (DR).
- **Probar periódicamente** los escenarios (simulacros, ingeniería del caos) y medir tiempos y pérdida de datos.

---

## 9. Consideraciones técnicas

- **Los Pods de nodos caídos** quedan en `Terminating` hasta confirmar el apagado.
- **Los volúmenes locales** se pierden con su nodo.
- **`pg_rewind`** requiere checksums o `wal_log_hints`.
- **Con CloudNativePG**, el failover depende de que el operador esté en ejecución; con Patroni, de la API de Kubernetes/DCS.
- **Las startup probes cortas** pueden impedir recuperaciones de caída largas.
- **El aislamiento del primario** impide la promoción automática.
- **Los comandos y anotaciones** de los operadores cambian entre versiones.

---

## 10. Resumen conceptual

- La recuperación tiene **capas**: contenedor (reinicio), Pod (recreación con el mismo PVC), nodo (reprogramación), **rol** (failover), instancia (reconstrucción), clúster (**PITR** / **DR**).
- Los **operadores** automatizan la mayoría: failover a la réplica más avanzada, reincorporación con `pg_rewind`, recreación de instancias, recuperación de la redundancia.
- El DBA **diagnostica** (status, eventos, logs), **interviene con las herramientas del operador** (promote, destroy, fencing, reinit) y **nunca fuerza** dos primarios.
- Casos especiales: **nodos caídos** (confirmar apagado, *out-of-service taint*), **almacenamiento local** (reconstruir), **volumen lleno** (ampliar y corregir la causa), **errores lógicos** (PITR en clúster nuevo).
- **Runbooks**, **simulacros** y **métricas** (tiempo hasta nuevo primario, reconexión, RPO real, redundancia, RTA) completan la preparación.

---

## 11. Referencias y documentación

- [CloudNativePG — Failure Modes](https://cloudnative-pg.io/documentation/current/failure_modes/)
- [CloudNativePG — Automated failover](https://cloudnative-pg.io/documentation/current/failover/)
- [CloudNativePG — Fencing](https://cloudnative-pg.io/documentation/current/fencing/)
- [CloudNativePG — Recovery](https://cloudnative-pg.io/documentation/current/recovery/)
- [Patroni — Replica imaging and bootstrap / reinit](https://patroni.readthedocs.io/en/latest/replica_bootstrap.html)
- [Kubernetes — Non-Graceful Node Shutdown](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/)
- [Kubernetes — Force Delete StatefulSet Pods](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/)
- [PostgreSQL — pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html)
- [Chaos Mesh](https://chaos-mesh.org/docs/)

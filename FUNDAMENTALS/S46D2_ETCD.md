# Semana 46 · Día 2 — Replicación y alta disponibilidad: Etcd

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** etcd como almacén de configuración distribuido (DCS) para Patroni
> **Tecnologías:** etcd 3.5/3.6 (proyecto de la CNCF), API v3. No forma parte de PostgreSQL: sus parámetros deben contrastarse con la documentación de la versión instalada.

---

## 1. Introducción

### 1.1 Definición

**etcd** es un **almacén distribuido de pares clave-valor**, fuertemente consistente, diseñado para guardar datos de configuración y coordinación críticos. Varios servidores etcd forman un **clúster** que replica los datos mediante el algoritmo de consenso **Raft**: todos los miembros acuerdan el mismo orden de escrituras, y el clúster sigue funcionando mientras una **mayoría** (quórum) de miembros esté disponible.

En una arquitectura PostgreSQL con Patroni, etcd actúa como **DCS** (*Distributed Configuration Store*): guarda la clave de líder, el estado de los miembros y la configuración del clúster (S46D1).

### 1.2 Propósito

- Proporcionar a Patroni una **fuente única de verdad** sobre quién es el líder.
- Garantizar que la **elección de líder** sea **atómica** y **consistente**, incluso con fallos de red o de nodos.
- Expirar automáticamente el liderazgo si el líder deja de renovarlo (**leases** con TTL).
- Notificar cambios (**watch**) a los agentes.

### 1.3 Importancia y contexto

La seguridad de un clúster Patroni frente al split-brain **depende** de la corrección de etcd: si etcd permitiera que dos nodos creyeran tener la clave de líder, habría dos primarios. A la vez, etcd es una **dependencia crítica**: si pierde el quórum, Patroni degrada el primario (salvo configuraciones específicas) y las escrituras se detienen. El DBA que opera Patroni debe entender etcd lo suficiente para dimensionarlo, desplegarlo, supervisarlo y recuperarlo.

---

## 2. Fundamentos y conceptos

### 2.1 Consenso

El **consenso** es el problema de que varios nodos, comunicándose por una red que puede fallar, **acuerden** un valor (o una secuencia de operaciones) de forma que:

- Todos los nodos que deciden, deciden **lo mismo** (seguridad).
- Mientras una mayoría funcione y se comunique, el sistema **progresa** (disponibilidad).

etcd implementa **Raft**, un algoritmo de consenso diseñado para ser comprensible, equivalente en garantías a Paxos.

### 2.2 Raft en síntesis

| Concepto | Descripción |
|---|---|
| **Roles** | Cada miembro es **líder** (*leader*), **seguidor** (*follower*) o **candidato** (*candidate*) |
| **Término** (*term*) | Número que aumenta con cada elección; identifica "épocas" de liderazgo |
| **Elección** | Si un seguidor no recibe latidos del líder durante el *election timeout*, se convierte en candidato, incrementa el término y pide votos; gana si obtiene la **mayoría** |
| **Replicación del log** | Toda escritura va al líder Raft, que la añade a su log y la envía a los seguidores; se **confirma** (*commit*) cuando la mayoría la ha persistido |
| **Latido** (*heartbeat*) | El líder envía latidos periódicos para mantener su autoridad |
| **Quórum** | Mayoría estricta: `⌊n/2⌋ + 1` miembros |

**Importante:** el **líder Raft de etcd** no tiene nada que ver con el **líder de Patroni** (el primario PostgreSQL). Son dos elecciones distintas en dos capas distintas.

### 2.3 Quórum y tolerancia a fallos

| Miembros etcd | Quórum | Fallos tolerados |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | **0** (peor que 1: dos puntos de fallo) |
| 3 | 2 | 1 |
| 4 | 3 | 1 (no mejora a 3) |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Por eso se usan **números impares**: 3 (habitual) o 5 (mayor tolerancia). Más miembros aumentan la tolerancia, pero también la latencia de escritura (más miembros que confirmar) y la complejidad.

### 2.4 Consistencia

- Las **escrituras** se confirman solo con quórum.
- Las **lecturas** son por defecto **linealizables** (*linearizable*): reflejan la última escritura confirmada, pasando por el consenso. También existen lecturas serializables (más rápidas, posiblemente desactualizadas) que Patroni no usa para decisiones críticas.
- Un miembro **aislado** en minoría **no puede** confirmar escrituras ni servir lecturas linealizables: deja de ser útil para los clientes, lo cual es correcto (evita decisiones basadas en información desactualizada).

### 2.5 Leases (arrendamientos) y TTL

Un **lease** es un contrato con duración (TTL) que el cliente debe renovar (*keep-alive*). Las claves asociadas a un lease **se eliminan** automáticamente cuando el lease expira. Patroni asocia la **clave de líder** a un lease: si el líder no la renueva, desaparece y las réplicas pueden competir por ella.

### 2.6 Transacciones y comparaciones

La API v3 permite **transacciones condicionales** (*compare-and-swap*): "si la clave `leader` no existe (o tiene tal revisión), créala con mi nombre". Solo una de varias solicitudes concurrentes puede tener éxito, lo que garantiza una **elección atómica** del líder de Patroni.

---

## 3. Arquitectura y componentes

### 3.1 Arquitectura de un clúster etcd para Patroni

```text
           ┌─────────── Clúster etcd (3 miembros) ────────────┐
           │  etcd1 (líder Raft) ◄── peer :2380 ──► etcd2     │
           │        ▲                                 ▲       │
           │        └──────── peer :2380 ──► etcd3 ◄──┘       │
           └───────▲──────────────▲──────────────▲────────────┘
                   │ cliente :2379│              │
            Patroni pg1     Patroni pg2     Patroni pg3
```

| Puerto | Uso |
|---|---|
| **2379** | Clientes (Patroni, `etcdctl`) |
| **2380** | Comunicación entre miembros (*peers*): Raft, replicación |

### 3.2 Almacenamiento

| Elemento | Función |
|---|---|
| **WAL de etcd** | Registro de escrituras; cada entrada confirmada se sincroniza a disco (`fsync`) |
| **Snapshots** | Estado compactado periódico para no reproducir todo el log |
| **Backend (bbolt)** | Base de datos de claves con historial de **revisiones** (MVCC propio de etcd) |
| **Compactación** | Elimina revisiones antiguas del historial |
| **Desfragmentación** | Recupera el espacio de las revisiones compactadas |
| **Cuota del backend** (`--quota-backend-bytes`, por defecto 2 GB) | Si se supera, etcd entra en **alarma NOSPACE** y rechaza escrituras |

### 3.3 Parámetros relevantes

| Parámetro | Función | Valor por defecto |
|---|---|---|
| `--name` | Nombre del miembro | — |
| `--data-dir` | Directorio de datos | — |
| `--listen-client-urls`, `--advertise-client-urls` | URLs de clientes | — |
| `--listen-peer-urls`, `--initial-advertise-peer-urls` | URLs entre miembros | — |
| `--initial-cluster`, `--initial-cluster-state`, `--initial-cluster-token` | Formación del clúster | — |
| `--heartbeat-interval` | Intervalo de latidos Raft | 100 ms |
| `--election-timeout` | Tiempo sin latidos antes de iniciar elección | 1000 ms |
| `--auto-compaction-mode`, `--auto-compaction-retention` | Compactación automática del historial | Depende de la versión |
| `--quota-backend-bytes` | Tamaño máximo del backend | 2 GB |
| `--snapshot-count` | Entradas antes de un snapshot | Depende de la versión |
| TLS: `--cert-file`, `--key-file`, `--trusted-ca-file`, `--client-cert-auth`, `--peer-*` | Cifrado y autenticación | — |

### 3.4 API v2 y v3

- La **API v3** (gRPC, con pasarela HTTP/JSON) es la actual. En Patroni se configura en la sección **`etcd3`**.
- La **API v2** está **desaprobada** y deshabilitada por defecto en versiones recientes de etcd; las configuraciones antiguas de Patroni con la sección `etcd` (v2) deben migrarse a `etcd3`.
- Los datos de v2 y v3 son espacios **separados**: claves escritas con una API no son visibles desde la otra.

---

## 4. Funcionamiento interno

### 4.1 Escritura de la clave de líder de Patroni

1. El agente Patroni del primario envía a cualquier miembro de etcd una renovación (*keep-alive*) del lease de la clave de líder.
2. Si el miembro no es el líder Raft, reenvía la solicitud al líder.
3. El líder Raft añade la operación a su log, la replica a los seguidores y espera a que **la mayoría** la persista (con `fsync`).
4. Se confirma y se responde al cliente.

Si falla el quórum (por ejemplo, 2 de 3 miembros caídos), el paso 3 no se completa: Patroni no puede renovar, y el primario se degrada al agotar `ttl`/`retry_timeout`.

### 4.2 Elección de líder Raft tras la caída del líder etcd

1. Los seguidores dejan de recibir latidos.
2. Tras el *election timeout* (con aleatoriedad para evitar empates), uno se convierte en candidato y pide votos.
3. Con la mayoría, se convierte en el nuevo líder Raft; las operaciones continúan.
4. Durante la elección (normalmente un segundo o dos), las escrituras se retrasan; Patroni lo absorbe gracias a `retry_timeout`.

### 4.3 Partición de red

```text
Partición:   [etcd1]   |   [etcd2, etcd3]
Minoría (1):  no puede confirmar escrituras ni servir lecturas linealizables
Mayoría (2):  elige (o mantiene) líder Raft y sigue funcionando
```

Si el primario PostgreSQL está en el lado de la **minoría** (con etcd1), su Patroni no puede renovar la clave de líder: se **degrada**. En el lado de la **mayoría**, la clave expira y una réplica se promueve. Resultado: **un solo primario**, en el lado que tiene quórum. Esto es exactamente lo que evita el split-brain (día 5).

### 4.4 Sensibilidad a la latencia de disco y red

- Cada escritura requiere un `fsync` del WAL de etcd en la mayoría de miembros: **discos lentos** (o compartidos con PostgreSQL bajo carga) producen latencias altas, latidos perdidos, **elecciones innecesarias** y, en cascada, renovaciones fallidas de la clave de Patroni.
- La **latencia de red** entre miembros debe ser baja respecto al `heartbeat-interval`; en despliegues entre centros de datos distantes, hay que ajustar los tiempos (heartbeat y election timeout) de forma coherente.
- Síntomas en los logs de etcd: avisos de "slow fdatasync", "apply request took too long", cambios frecuentes de líder.

---

## 5. Conceptos técnicos importantes

### 5.1 Ubicación de los miembros

| Topología | Comportamiento |
|---|---|
| 3 miembros en un solo CPD | Tolera la caída de un servidor; no tolera la caída del CPD |
| 2 miembros en CPD-A + 1 en CPD-B | Si cae CPD-A, CPD-B queda en minoría: **no hay quórum** y no hay failover automático hacia CPD-B |
| 1 + 1 + 1 en **tres** ubicaciones | Tolera la caída de cualquier ubicación completa |
| 2 + 2 + 1 (5 miembros, tercera ubicación como testigo) | Tolera la caída de una ubicación con dos miembros |

**Consecuencia:** para failover automático entre **dos** centros de datos, se necesita una **tercera ubicación** (aunque sea un pequeño nodo "testigo" en la nube o en otra sede) que aporte el voto decisivo. Sin ella, la caída del CPD con más miembros deja el clúster sin quórum.

### 5.2 etcd en los mismos servidores que PostgreSQL o separado

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| **Separado** (servidores/VMs dedicados) | Aislamiento de recursos; un problema de PostgreSQL no afecta al consenso | Más infraestructura |
| **Coubicado** con los nodos PostgreSQL | Menos servidores | La E/S de PostgreSQL puede retrasar el `fsync` de etcd; la caída de un nodo afecta a ambas capas |

Si se coubica, se recomienda un **disco dedicado** (o al menos de baja latencia) para el directorio de datos de etcd.

### 5.3 Mantenimiento

| Tarea | Motivo |
|---|---|
| **Compactación** automática | Evitar el crecimiento del historial de revisiones |
| **Desfragmentación** periódica (`etcdctl defrag`, miembro a miembro) | Recuperar espacio en disco tras compactar |
| **Snapshots/backups** (`etcdctl snapshot save`) | Poder reconstruir el clúster etcd |
| **Supervisión de la cuota** | Evitar la alarma NOSPACE |
| **Actualización** de versión miembro a miembro | Mantener la compatibilidad y la seguridad |
| **Rotación de certificados** TLS | Seguridad |

Para Patroni, el volumen de datos en etcd es **pequeño** (unas pocas claves por clúster), por lo que los problemas de espacio son raros salvo que etcd sea compartido con otros sistemas (por ejemplo, Kubernetes).

### 5.4 Recuperación de etcd

| Situación | Acción |
|---|---|
| Un miembro caído | Repararlo y arrancarlo; se pone al día desde el líder. Si su disco se perdió: `etcdctl member remove` + `member add` + arrancar con datos vacíos (`--initial-cluster-state existing`) |
| Pérdida de quórum (mayoría caída) | Recuperar los miembros caídos; si no es posible, **recrear el clúster** desde un snapshot (`etcdctl snapshot restore` / `etcdutl snapshot restore`) en los nuevos miembros |
| Datos de Patroni perdidos | Patroni puede **reconstruir** su estado en un etcd vacío (los agentes vuelven a registrarse; la clave `initialize` se reescribe a partir del sistema existente), siempre que los nodos PostgreSQL sigan intactos; requiere cuidado para no reinicializar el clúster |

### 5.5 Seguridad

- Cifrado **TLS** entre clientes y miembros, y entre miembros.
- Autenticación de clientes por **certificado** o por usuario/contraseña con **RBAC** de etcd (roles con permisos sobre prefijos de claves, por ejemplo `/service/`).
- Acceso de red limitado a los nodos de Patroni y administración.

### 5.6 Alternativas a etcd como DCS

| DCS | Notas |
|---|---|
| **etcd** | El más usado con Patroni; Raft |
| **Consul** | Raft; incluye descubrimiento de servicios y DNS |
| **ZooKeeper** | ZAB (similar a Paxos); habitual en ecosistemas Java/Hadoop |
| **Kubernetes API** | Patroni usa objetos de Kubernetes (Endpoints/ConfigMaps/Leases) en despliegues sobre K8s, que internamente se apoyan en etcd |

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración de un miembro (archivo YAML de etcd)

```yaml
# /etc/etcd/etcd.conf.yml — miembro etcd1
name: etcd1
data-dir: /var/lib/etcd
listen-client-urls: https://10.0.4.21:2379,https://127.0.0.1:2379
advertise-client-urls: https://10.0.4.21:2379
listen-peer-urls: https://10.0.4.21:2380
initial-advertise-peer-urls: https://10.0.4.21:2380
initial-cluster: etcd1=https://10.0.4.21:2380,etcd2=https://10.0.4.22:2380,etcd3=https://10.0.4.23:2380
initial-cluster-state: new
initial-cluster-token: pg-erp-etcd
heartbeat-interval: 100
election-timeout: 1000
auto-compaction-mode: periodic
auto-compaction-retention: "1h"
client-transport-security:
  cert-file: /etc/etcd/pki/etcd1.crt
  key-file: /etc/etcd/pki/etcd1.key
  trusted-ca-file: /etc/etcd/pki/ca.crt
  client-cert-auth: true
peer-transport-security:
  cert-file: /etc/etcd/pki/etcd1.crt
  key-file: /etc/etcd/pki/etcd1.key
  trusted-ca-file: /etc/etcd/pki/ca.crt
  client-cert-auth: true
```

**Qué representa:** un miembro de un clúster de tres, con TLS mutuo en ambos canales y compactación automática. Los otros dos miembros usan la misma configuración cambiando nombre y direcciones.

### 6.2 Estado del clúster etcd

```bash
export ETCDCTL_API=3
export ETCDCTL_ENDPOINTS=https://10.0.4.21:2379,https://10.0.4.22:2379,https://10.0.4.23:2379
export ETCDCTL_CACERT=/etc/etcd/pki/ca.crt ETCDCTL_CERT=/etc/etcd/pki/admin.crt ETCDCTL_KEY=/etc/etcd/pki/admin.key

etcdctl member list -w table
etcdctl endpoint health -w table
etcdctl endpoint status -w table
```

```text
+--------------------------+------------------+---------+---------+-----------+-----------+------------+
|         ENDPOINT         |        ID        | VERSION | DB SIZE | IS LEADER | RAFT TERM | RAFT INDEX |
+--------------------------+------------------+---------+---------+-----------+-----------+------------+
| https://10.0.4.21:2379   | 8e9e05c52164694d |  3.5.17 |  2.1 MB |      true |        14 |     982311 |
| https://10.0.4.22:2379   | 91bc3c398fb3c146 |  3.5.17 |  2.1 MB |     false |        14 |     982311 |
| https://10.0.4.23:2379   | fd422379fda50e48 |  3.5.17 |  2.1 MB |     false |        14 |     982311 |
+--------------------------+------------------+---------+---------+-----------+-----------+------------+
```

**Interpretación:** tres miembros sanos, mismo término Raft (14) y mismo índice (todos al día), con etcd1 como líder Raft. Un término que aumenta con frecuencia indica elecciones repetidas (problemas de latencia o red).

### 6.3 Claves de Patroni en etcd

```bash
etcdctl get --prefix /service/pg-erp/ --keys-only
```

```text
/service/pg-erp/config
/service/pg-erp/history
/service/pg-erp/initialize
/service/pg-erp/leader
/service/pg-erp/members/pg1
/service/pg-erp/members/pg2
/service/pg-erp/members/pg3
/service/pg-erp/status
/service/pg-erp/sync
```

```bash
etcdctl get /service/pg-erp/leader
#  /service/pg-erp/leader
#  pg2
etcdctl get /service/pg-erp/leader -w json | jq '.kvs[0].lease'
```

**Qué representa:** el estado del clúster Patroni tal como lo almacena etcd. La clave `leader` contiene el nombre del primario y está asociada a un lease. Estas claves **no deben modificarse manualmente** salvo en procedimientos documentados de recuperación.

### 6.4 Backup de etcd

```bash
etcdctl snapshot save /backup/etcd/etcd-$(date +%F).db
etcdutl snapshot status /backup/etcd/etcd-$(date +%F).db -w table
```

**Qué representa:** una copia consistente del estado de etcd. En versiones recientes, las operaciones offline sobre snapshots (`status`, `restore`) se hacen con `etcdutl`.

### 6.5 Sustituir un miembro averiado

```bash
etcdctl member remove fd422379fda50e48
etcdctl member add etcd3 --peer-urls=https://10.0.4.23:2380
# En el nuevo etcd3: data-dir vacío, initial-cluster-state: existing, y arrancar el servicio
```

**Qué representa:** el procedimiento para reemplazar un miembro cuyo disco se perdió, sin afectar al quórum de los otros dos (mientras se hace, el clúster tolera cero fallos adicionales).

### 6.6 Simular la pérdida de quórum (entorno de pruebas)

```bash
# Detener dos de tres miembros
systemctl stop etcd   # en etcd2
systemctl stop etcd   # en etcd3
```

```text
# Log de Patroni en el primario, tras retry_timeout/ttl
WARNING: Request failed to etcd ... 
ERROR: failed to update leader lock
INFO: Demoting self (immediate-nolock)
INFO: demoted self because failed to update leader lock in DCS
```

**Interpretación:** sin quórum, el primario no puede renovar su clave y se degrada: **no hay ningún primario** hasta que etcd recupere el quórum. Es el comportamiento seguro (evita split-brain) pero implica indisponibilidad de escritura; el modo *failsafe* de Patroni (día 5) puede mitigarlo en ciertos escenarios. Los mensajes exactos dependen de la versión de Patroni.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL + Patroni + etcd | Oracle |
|---|---|---|
| Árbitro en Data Guard | DCS con consenso (etcd) | **Observer** de Fast-Start Failover (proceso externo) |
| Regla de decisión | Quórum del DCS (mayoría de miembros etcd) | Dos de tres (primario, standby objetivo, observer) deben estar de acuerdo |
| Árbitro en clústeres activos | — | **Oracle Clusterware** en RAC: *voting disks* (quórum) y OCR (registro del clúster) |
| Tercera ubicación | Recomendada para failover automático entre dos CPDs | Observer en una tercera ubicación recomendado |

El concepto de **quórum** de etcd es análogo al de los **voting disks** de Oracle Clusterware (semana 49): ambos deciden qué parte del clúster sobrevive ante una partición.

---

## 8. Enfoque profesional DBA

- **Desplegar 3 o 5 miembros**, nunca 2 ni 4, repartidos de forma que el fallo de una ubicación no destruya el quórum (tercera ubicación para entornos con dos CPDs).
- **Dar a etcd discos de baja latencia** y, si es posible, servidores dedicados.
- **Cifrar y autenticar** (TLS mutuo, RBAC) y limitar el acceso de red.
- **Supervisar** salud de los miembros, líder Raft, cambios de término, latencia de `fsync`, tamaño del backend y alarmas.
- **Respaldar** etcd periódicamente y **documentar** su recuperación.
- **Usar la API v3** (`etcd3` en Patroni).
- **No modificar** manualmente las claves de Patroni salvo en procedimientos de recuperación documentados.
- **Probar** la pérdida de un miembro y la pérdida de quórum para conocer el comportamiento real del clúster PostgreSQL.

---

## 9. Consideraciones técnicas

- **Sin quórum, etcd no acepta escrituras**: Patroni degrada el primario (comportamiento seguro, pero indisponible).
- **Número par de miembros** no aumenta la tolerancia y añade puntos de fallo.
- **Discos y redes lentos** provocan elecciones Raft y renovaciones fallidas en cascada.
- **Dos CPDs sin tercera ubicación** impiden el failover automático cuando cae el CPD mayoritario.
- **La alarma NOSPACE** detiene las escrituras: compactar, desfragmentar y desactivar la alarma.
- **API v2 desaprobada**: datos no visibles desde v3.
- **Coubicación con PostgreSQL** expone etcd a la carga de E/S de la base de datos.
- **Restaurar etcd desde snapshot** crea un clúster nuevo; los agentes Patroni deben reconectarse correctamente.

---

## 10. Resumen conceptual

- **etcd** es un almacén clave-valor distribuido y **fuertemente consistente** basado en **Raft**; en Patroni actúa como **DCS**.
- Raft elige un **líder** por **términos**, replica un **log** y confirma escrituras con **quórum** (`⌊n/2⌋ + 1`).
- **3 o 5 miembros** en ubicaciones independientes; con dos CPDs, una **tercera ubicación** aporta el voto decisivo.
- **Leases con TTL** y **transacciones condicionales** permiten a Patroni una elección de líder atómica y expirable.
- Ante una **partición**, solo el lado con **mayoría** sigue operando: base de la prevención del split-brain.
- Es sensible a la **latencia de disco y red**; requiere mantenimiento (compactación, desfragmentación, snapshots) y seguridad (TLS, RBAC).
- Su pérdida de quórum **detiene las escrituras** del clúster PostgreSQL.

---

## 11. Referencias y documentación

- [etcd — Documentación oficial](https://etcd.io/docs/)
- [etcd — Configuration options](https://etcd.io/docs/latest/op-guide/configuration/)
- [etcd — Clustering guide](https://etcd.io/docs/latest/op-guide/clustering/)
- [etcd — Hardware recommendations](https://etcd.io/docs/latest/op-guide/hardware/)
- [etcd — Tuning (heartbeat y election timeout)](https://etcd.io/docs/latest/tuning/)
- [etcd — Disaster recovery](https://etcd.io/docs/latest/op-guide/recovery/)
- [etcd — Maintenance (compactación, desfragmentación, cuota)](https://etcd.io/docs/latest/op-guide/maintenance/)
- [The Raft Consensus Algorithm](https://raft.github.io/)
- [Patroni — Configuración de etcd3](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)

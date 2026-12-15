# Semana 68 · Día 5 — Arquitectura avanzada y sistemas distribuidos: Consenso

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Algoritmos de consenso (Paxos, Raft, ZAB): el problema, sus propiedades y límites teóricos, funcionamiento de Raft (elección de líder, replicación del log, seguridad, cambios de pertenencia), lecturas linealizables, rendimiento y su papel en las plataformas de bases de datos
> **Tecnologías:** etcd 3.5+ (Raft), Consul (Raft), ZooKeeper (ZAB), Patroni (DCS basados en consenso), Kubernetes (etcd), Oracle Globally Distributed Database 23ai (replicación Raft), SQL distribuido (Spanner con Paxos; CockroachDB, YugabyteDB, TiDB con Raft) como referencia. Las opciones de configuración dependen de la versión.

---

## 1. Introducción

### 1.1 Definición

El **consenso** es el problema de conseguir que un conjunto de nodos que pueden fallar y comunicarse por una red no fiable **acuerden un valor** (o una secuencia de valores) de forma que todos los nodos correctos decidan lo mismo y la decisión no se pueda deshacer. Aplicado repetidamente sobre un **log** de operaciones, permite construir una **máquina de estados replicada**: todas las réplicas aplican las mismas operaciones en el mismo orden y llegan al mismo estado, aunque algunas fallen.

### 1.2 Propósito

| Uso | Ejemplo |
|---|---|
| **Elección de líder** sin split-brain | Clave del líder de Patroni en etcd |
| **Configuración y metadatos fiables** | Estado del clúster de Kubernetes, catálogos de sistemas distribuidos |
| **Replicación con RPO 0 y failover automático** | Grupos Raft por rango de datos en SQL distribuido; Raft en Oracle 23ai |
| **Bloqueos distribuidos y servicios de coordinación** | etcd, ZooKeeper, Consul |
| **Orden total de operaciones** | Log replicado como fuente de verdad |

### 1.3 Importancia y contexto

La semana 67 presentó el consenso como uno de los modelos de replicación (S67D1) y el quórum (día 4) como su ingrediente básico. Hoy se estudia **cómo funciona** por dentro, porque el DBA moderno opera sistemas que dependen de él (etcd bajo Patroni y Kubernetes, bases de datos SQL distribuidas, Oracle con Raft) y debe entender sus garantías, su coste en latencia y sus modos de fallo. Es la base del día 6 del calendario ("Diseño de arquitectura").

---

## 2. Fundamentos y conceptos

### 2.1 Propiedades del consenso

| Propiedad | Significado |
|---|---|
| **Acuerdo** (*agreement*) | Ningún par de nodos correctos decide valores distintos |
| **Validez** (*validity*) | El valor decidido fue propuesto por algún nodo |
| **Integridad** | Cada nodo decide como máximo una vez (la decisión es irrevocable) |
| **Terminación** (*termination*) | Todo nodo correcto acaba decidiendo |

Las tres primeras son propiedades de **seguridad** (*safety*: nunca ocurre nada malo); la última, de **vivacidad** (*liveness*: algo bueno acaba ocurriendo).

### 2.2 Límites teóricos

| Resultado | Implicación práctica |
|---|---|
| **FLP** (Fischer, Lynch, Paterson, 1985): en un sistema **asíncrono** con un solo proceso que pueda fallar, ningún algoritmo determinista garantiza siempre la terminación | Los algoritmos reales garantizan **siempre la seguridad** y la terminación solo cuando la red se comporta "razonablemente" (usan temporizadores y aleatoriedad) |
| **Mayoría necesaria**: con fallos por caída, se necesitan **2f + 1** nodos para tolerar f fallos | Clústeres de 3 o 5 miembros (día 4) |
| **Fallos bizantinos** (nodos que mienten o se comportan arbitrariamente): **3f + 1** nodos | Los sistemas de bases de datos asumen fallos por caída (*crash-stop/crash-recovery*); el consenso bizantino (PBFT) es propio de entornos sin confianza (blockchain) |
| **Consenso ≡ difusión de orden total** | Un log replicado con consenso da un orden único de operaciones a todas las réplicas |

### 2.3 Algoritmos principales

| Algoritmo | Origen | Características | Dónde se usa |
|---|---|---|---|
| **Paxos** (*single-decree*) | Lamport (1989/1998) | Acuerdo sobre un valor; proponentes, aceptadores, aprendices; dos fases | Base teórica |
| **Multi-Paxos** | Extensión | Líder estable que evita la primera fase en cada valor; log de decisiones | Google Spanner, Chubby |
| **Viewstamped Replication** | Oki y Liskov (1988) | Equivalente a Multi-Paxos, orientado a replicación | Influencia en Raft |
| **ZAB** | ZooKeeper | Difusión atómica con líder; recuperación por épocas | ZooKeeper (Kafka hasta KRaft) |
| **Raft** | Ongaro y Ousterhout (2014) | Diseñado para ser comprensible: líder fuerte, elección, replicación del log, seguridad | etcd, Consul, CockroachDB, YugabyteDB, TiKV, Kafka KRaft, Oracle 23ai |

### 2.4 Consenso frente a otros mecanismos

| Mecanismo | Diferencia |
|---|---|
| **Replicación con líder único** (streaming, Data Guard) | Replica el log, pero **la elección del líder no forma parte** del protocolo: la resuelve un componente externo (Patroni + etcd, observer) |
| **2PC** (S67D1) | Acuerdo sobre *commit/abort* entre participantes con datos **distintos**; requiere a **todos** y se bloquea si cae el coordinador. El consenso requiere solo la **mayoría** de réplicas de los **mismos** datos |
| **Quórum W + R > N** (día 4) | Sin orden total ni líder: no resuelve escrituras concurrentes sin mecanismos adicionales |

En SQL distribuido se combinan: **consenso** dentro de cada grupo de réplicas (durabilidad y failover) y **2PC** entre grupos para transacciones que tocan varios rangos (los participantes son grupos Raft, por lo que ya no se bloquean por la caída de un nodo).

---

## 3. Arquitectura

### 3.1 Raft: roles y estado

```text
 Roles:  Líder ──AppendEntries (entradas + latido)──► Seguidores
         Candidato (durante una elección)

 Estado persistente de cada nodo:  currentTerm, votedFor, log[] (entradas con término e índice)
 Estado volátil:                   commitIndex (última entrada confirmada), lastApplied
 Estado del líder:                 nextIndex[], matchIndex[] por seguidor

 Términos (terms): números de época crecientes; cada término tiene como máximo un líder
   término 1: líder A │ término 2: elección fallida │ término 3: líder C │ ...
```

### 3.2 Paxos en una imagen

```text
 Fase 1 (Prepare/Promise):  el proponente elige un número n y pide a los aceptadores que prometan
                            no aceptar propuestas < n; responden con el valor de mayor número ya aceptado
 Fase 2 (Accept/Accepted):  el proponente pide aceptar (n, v), donde v es el valor de mayor número
                            recibido (o el suyo si no hay ninguno); decidido cuando lo acepta una mayoría
 Multi-Paxos:               un líder estable ejecuta la fase 1 una vez y después solo la fase 2 por cada entrada
```

Raft y Multi-Paxos son equivalentes en lo esencial (líder, mayorías, números de época); Raft fija más decisiones de diseño, lo que facilita implementarlo y operarlo.

### 3.3 Consenso en una plataforma de bases de datos

| Capa | Sistema de consenso | Qué protege |
|---|---|---|
| Coordinación del clúster PostgreSQL | etcd/Consul/ZooKeeper (o la API de Kubernetes respaldada por etcd) usados por Patroni/operadores | Quién es el primario; configuración dinámica |
| Orquestación | etcd de Kubernetes | Todo el estado del clúster (incluidos los recursos de los operadores de bases de datos) |
| Datos (SQL distribuido) | Un grupo Raft/Paxos por rango/tablet/región | Cada escritura; failover automático por rango |
| Oracle Globally Distributed Database 23ai | Raft por **unidad de replicación** (*replication unit*, conjunto de chunks) | Replicación de los datos fragmentados con failover automático en segundos |

### 3.4 Raft en Oracle Globally Distributed Database (23ai)

| Concepto | Descripción |
|---|---|
| Replicación nativa (*Raft replication*) | Alternativa a Data Guard por shard: cada unidad de replicación tiene un líder y seguidores en otros shards |
| Factor de replicación | Normalmente 3 (líder + 2 seguidores): tolera la caída de un shard |
| Commit | Confirmado cuando la mayoría del grupo recibe el redo |
| Failover | Automático, elegido por Raft, sin observer |
| Distribución de líderes | Repartidos entre shards para que todos procesen escrituras (activo–activo por unidad) |
| Gestión | `GDSCTL` (por ejemplo, estado de las unidades de replicación); requiere 23ai y su modelo de licencia |

---

## 4. Funcionamiento interno

### 4.1 Elección de líder (Raft)

1. Cada seguidor espera latidos del líder; si su **temporizador de elección** (aleatorio, por ejemplo, 150–300 ms en el artículo; configurable y mayor en producción) expira, pasa a **candidato**.
2. El candidato incrementa `currentTerm`, se vota a sí mismo y envía `RequestVote` a los demás.
3. Cada nodo vota **como máximo una vez por término**, y solo a un candidato cuyo log esté **al menos tan actualizado** como el suyo (último término y, a igualdad, último índice): la **restricción de elección**.
4. Con votos de una **mayoría**, el candidato se convierte en líder y envía latidos.
5. Si recibe un mensaje de un término mayor, vuelve a seguidor; si nadie gana (votos repartidos), expira otro temporizador aleatorio y se repite.

La aleatoriedad del temporizador hace improbables los empates repetidos (forma práctica de esquivar FLP).

### 4.2 Replicación del log y commit

```text
 Cliente ──► Líder: añade la entrada (término 5, índice 101) a su log
             Líder ──AppendEntries(prevLogIndex=100, prevLogTerm=5, entries=[101])──► Seguidores
             Seguidor: acepta si su entrada 100 tiene término 5 (comprobación de coherencia); si no, rechaza
                       y el líder retrocede nextIndex hasta encontrar el punto común (sobrescribe lo divergente)
             Mayoría con la entrada 101 → commitIndex = 101 → el líder aplica y responde al cliente
             Siguiente AppendEntries comunica commitIndex → los seguidores aplican hasta 101
```

| Propiedad de seguridad | Garantía |
|---|---|
| *Election Safety* | Como máximo un líder por término |
| *Leader Append-Only* | El líder nunca sobrescribe ni borra su log |
| *Log Matching* | Si dos logs tienen una entrada con el mismo índice y término, son idénticos hasta ella |
| *Leader Completeness* | Una entrada confirmada está en el log de todos los líderes futuros (gracias a la restricción de elección) |
| *State Machine Safety* | Ninguna réplica aplica una entrada distinta en el mismo índice |

Sutileza: un líder solo considera confirmadas por recuento de réplicas las entradas **de su propio término**; las de términos anteriores quedan confirmadas indirectamente (evita un caso de pérdida descrito en el artículo de Raft).

### 4.3 Lecturas linealizables

| Técnica | Funcionamiento | Coste |
|---|---|---|
| Lectura a través del log | La lectura se registra como entrada | Una ronda de consenso por lectura |
| **ReadIndex** | El líder anota su `commitIndex`, confirma con una ronda de latidos que sigue siendo líder y responde cuando lo ha aplicado | Un RTT a la mayoría, sin escribir en el log |
| **Lease reads** | El líder responde localmente mientras dure su *lease* | Sin RTT, pero depende de relojes acotados |
| Lecturas en seguidores | El seguidor pide al líder el `commitIndex` y espera a aplicarlo | Reparte la carga del líder |
| Lecturas obsoletas acotadas | Seguidor local sin coordinación, con antigüedad máxima | Sin linealizabilidad (consistencia eventual acotada) |

Un líder antiguo aislado podría responder con datos obsoletos si leyera sin comprobar su liderazgo: por eso etcd ofrece lecturas linealizables por defecto y lecturas *serializable* (locales, posiblemente obsoletas) como opción.

### 4.4 Cambios de pertenencia, instantáneas y compactación

- **Cambios de pertenencia**: añadir o quitar miembros sin romper la intersección de mayorías. Raft usa **consenso conjunto** (*joint consensus*: transición con mayorías de la configuración vieja y la nueva) o cambios de **un servidor cada vez**. etcd añade miembros como *learners* (sin voto) hasta que se ponen al día.
- **Instantáneas y compactación**: el log no puede crecer indefinidamente; se toma una instantánea del estado y se descartan las entradas anteriores; los seguidores muy atrasados reciben la instantánea (`InstallSnapshot`). En etcd: compactación de revisiones y `defrag` para recuperar espacio.

### 4.5 Rendimiento

| Factor | Efecto |
|---|---|
| Latencia de commit | ≥ RTT del líder a la réplica que completa la mayoría + fsync del log (día 3) |
| Disco | Cada entrada se persiste con fsync en la mayoría: etcd necesita discos de baja latencia (SSD) |
| Líder único por grupo | Cuello de botella de escritura: los sistemas distribuidos usan **muchos grupos** (uno por rango) para repartir líderes |
| Agrupación y canalización | Varias entradas por `AppendEntries` y envíos sin esperar respuesta |
| Colocación del líder | Cerca de quien escribe (preferencias de líder, *leaseholder*) |
| Temporizadores | Demasiado bajos: elecciones espurias por pausas o latencia; demasiado altos: failover lento |

---

## 5. Conceptos técnicos importantes

### 5.1 Operación de etcd como sistema de consenso de la plataforma

| Aspecto | Práctica |
|---|---|
| Tamaño | 3 miembros (tolera 1) o 5 (tolera 2) en zonas distintas |
| Disco | SSD dedicado; vigilar `wal_fsync_duration_seconds` y `backend_commit_duration_seconds` |
| Red | Baja latencia entre miembros; ajustar `--heartbeat-interval` y `--election-timeout` si hay más latencia (por ejemplo, entre regiones) |
| Mantenimiento | Compactación automática, `defrag` periódico, cuota de espacio (`--quota-backend-bytes`) |
| Copias | `etcdctl snapshot save` periódico (y restauración probada) |
| Seguridad | TLS mutuo entre miembros y clientes; autenticación |
| Métricas clave | `etcd_server_has_leader`, `etcd_server_leader_changes_seen_total`, `etcd_server_proposals_failed_total` |

### 5.2 Modos de fallo y su efecto

| Fallo | Efecto en un grupo de 3 | Efecto en un grupo de 5 |
|---|---|---|
| Cae un seguidor | Sigue funcionando | Sigue funcionando |
| Cae el líder | Elección (pausa de escrituras ~ temporizador de elección) | Igual |
| Caen 2 | **Sin quórum**: no hay escrituras | Sigue funcionando |
| Partición (1 aislado frente a 2) | La parte de 2 sigue; el aislado no puede ser líder | La parte con 3 o más sigue |
| Disco lento en el líder | Latencia de todo el grupo; posibles elecciones espurias | Igual |
| Pausa larga del líder (GC, VM congelada) | Nuevo líder elegido; el antiguo descubre al volver que su término caducó | Igual |

### 5.3 Errores frecuentes

| Error | Consecuencia |
|---|---|
| etcd en discos compartidos lentos o con mucha carga | Latencia de fsync → elecciones repetidas → failovers espurios de Patroni |
| Clúster de consenso de 2 o 4 miembros | Sin ganancia de tolerancia |
| Restaurar un miembro desde una copia antigua sin reconfigurar | Datos incoherentes o miembro rechazado |
| Temporizadores por defecto con miembros entre regiones | Elecciones continuas |
| Usar el DCS para datos voluminosos | Cuota superada, rendimiento degradado (es para metadatos pequeños) |
| Confundir réplica síncrona con consenso | La replicación síncrona no elige líder ni garantiza por sí sola la ausencia de split-brain |
| Sin supervisión de cambios de líder | Inestabilidad que pasa desapercibida hasta un incidente |

### 5.4 ¿Cuándo usar bases de datos basadas en consenso?

| Indicador a favor | Indicador en contra |
|---|---|
| RPO 0 con failover automático sin depender de un gestor externo | OLTP muy sensible a la latencia de commit |
| Escalado horizontal de escrituras (muchos grupos con líderes repartidos) | Carga que cabe en un servidor con réplicas |
| Despliegues multirregión que deben sobrevivir a la pérdida de una región | Dependencia de funciones específicas de PostgreSQL/Oracle no soportadas |
| Equipo dispuesto a operar un sistema distinto | Ecosistema y experiencia centrados en un motor tradicional |

---

## 6. Ejemplos ilustrativos

### 6.1 Traza de una elección y de un commit en Raft

```text
 Clúster de 3 nodos: N1 (líder, término 4), N2, N3. Log confirmado hasta el índice 57.

 t0   N1 cae.
 t+280 ms  N3 no recibe latidos → candidato, término 5, vota a sí mismo, RequestVote(últimoTérmino=4, últimoÍndice=57)
 t+285 ms  N2 (log hasta 57, término 4) concede su voto → N3 tiene 2/3 → LÍDER del término 5
 t+290 ms  N3 envía latidos; Patroni/aplicaciones ven el nuevo líder

 t1   Cliente escribe en N3 → entrada (término 5, índice 58)
      N3 → AppendEntries a N2 (prev=57/4) → N2 acepta y persiste → mayoría (N3+N2) → commitIndex 58 → respuesta OK
 t2   N1 vuelve con término 4 → recibe AppendEntries de término 5 → pasa a seguidor y se pone al día
      (si tenía entradas no confirmadas del término 4 posteriores a 57, se sobrescriben: nunca se confirmaron)
```

**Qué representa:** la elección por mayoría con la restricción de log actualizado, el commit por mayoría y la reincorporación segura de un antiguo líder: ninguna entrada confirmada se pierde y las no confirmadas se descartan.

### 6.2 Operación de un clúster etcd

```bash
export ETCDCTL_API=3
EP=https://etcd-a:2379,https://etcd-b:2379,https://etcd-c:2379
TLS="--cacert=/etc/etcd/ca.crt --cert=/etc/etcd/cliente.crt --key=/etc/etcd/cliente.key"

etcdctl --endpoints=$EP $TLS endpoint status -w table              # líder, term, índice de Raft
etcdctl --endpoints=$EP $TLS member add etcd-d --learner --peer-urls=https://etcd-d:2380
etcdctl --endpoints=$EP $TLS member promote <ID_DE_ETCD_D>         # cuando el learner se ha puesto al día
etcdctl --endpoints=https://etcd-a:2379 $TLS snapshot save /backup/etcd-$(date +%F).db
etcdctl --endpoints=https://etcd-a:2379 $TLS defrag                # uno a uno, nunca todos a la vez

# Lectura linealizable (por defecto) frente a lectura local posiblemente obsoleta
etcdctl --endpoints=$EP $TLS get /service/pg-erp/leader
etcdctl --endpoints=$EP $TLS get /service/pg-erp/leader --consistency=s
```

**Qué representa:** las tareas habituales del DBA sobre el sistema de consenso de Patroni: comprobar el liderazgo, ampliar el clúster con un *learner* (sin alterar el quórum hasta que está al día), copias, desfragmentación escalonada y la diferencia entre lecturas linealizables y serializables. (Al pasar de 3 a 4 miembros votantes el quórum sube a 3; lo habitual es ampliar hasta 5 o reemplazar un miembro.)

### 6.3 Ajuste de temporizadores para miembros con más latencia

```yaml
# etcd.conf.yml (fragmento) — miembros en tres zonas con RTT ~2 ms
heartbeat-interval: 100        # ms; ~ 0,5–1,5 × RTT máximo entre miembros, con margen
election-timeout: 1000         # ms; ≥ 10 × heartbeat; mayor que pausas esperables
quota-backend-bytes: 8589934592
auto-compaction-mode: periodic
auto-compaction-retention: "1h"
```

**Qué representa:** los temporizadores de Raft deben adaptarse a la red: un *election-timeout* demasiado bajo para la latencia o las pausas del entorno provoca elecciones continuas, que en Patroni se traducen en indisponibilidad del DCS y degradaciones del primario. Los valores son orientativos.

### 6.4 Replicación Raft en Oracle Globally Distributed Database (23ai)

```text
GDSCTL> create shardcatalog -database cat-host:1521/catpdb -user gsmadmin/****** -repl native -repfactor 3 -sharding system
GDSCTL> add shard -connect shard1-host:1521/shpdb1 ...
GDSCTL> add shard -connect shard2-host:1521/shpdb2 ...
GDSCTL> add shard -connect shard3-host:1521/shpdb3 ...
GDSCTL> deploy
GDSCTL> status ru -show_chunks          # unidades de replicación: líder, seguidores, estado
GDSCTL> switchover ru -ru 2 -shard shpdb3   # mover el liderazgo de una unidad de replicación
```

**Qué representa:** la replicación nativa basada en Raft: cada unidad de replicación tiene un líder y dos seguidores en otros shards; el commit espera a la mayoría y el failover es automático, sin Data Guard ni observer. Los nombres de opciones y comandos son orientativos y deben comprobarse en la documentación de la versión instalada (requiere 23ai).

### 6.5 Comparación: Patroni + streaming frente a un grupo Raft

```text
                         Patroni + etcd + streaming síncrono      Grupo Raft (SQL distribuido / Oracle 23ai)
 Elección de líder       etcd (consenso) + lógica de Patroni      Integrada en el protocolo de replicación
 Durabilidad del commit  synchronous_standby_names (ANY k)        Mayoría del grupo
 Riesgo de divergencia   Bajo con modo síncrono + watchdog;       Imposible por diseño (Log Matching)
                         con async, pérdida del lag en failover
 Granularidad            Toda la instancia                        Por rango/unidad de replicación
 Escrituras              Un único primario                        Un líder por grupo (muchos grupos → escala)
 Latencia de commit      fsync + RTT a k réplicas                 fsync + RTT a la mayoría
 Madurez/ecosistema      PostgreSQL completo                      Depende del producto
```

**Qué representa:** la arquitectura clásica separa **consenso para el control** (quién es primario) y **replicación del log para los datos**; los sistemas basados en Raft unifican ambos. Las dos son válidas; la elección depende de la escala, la latencia y el ecosistema.

---

## 7. Consenso en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Consenso en el motor | No: replicación con líder único; el consenso está en el DCS externo | No en la base de datos clásica; **Raft** en Globally Distributed Database 23ai |
| Elección del primario | Patroni/operadores sobre etcd/Consul/ZooKeeper/Kubernetes | Observer FSFO (quórum de 2 de 3); Raft (23ai sharding) |
| Coordinación del clúster | DCS | Clusterware (CSS, discos de votación) |
| Compatibles basados en consenso | YugabyteDB (API PostgreSQL), CockroachDB (protocolo PostgreSQL) | — |
| Transacciones entre grupos | 2PC (Citus) | 2PC / coordinador multishard |

---

## 8. Enfoque profesional DBA

- **Entender las garantías**: seguridad siempre, vivacidad solo con mayoría y red razonable.
- **Operar el sistema de consenso** de la plataforma (etcd) como componente crítico: discos rápidos, zonas distintas, copias, compactación, métricas de liderazgo.
- **Ajustar temporizadores** a la latencia y a las pausas del entorno.
- **Distinguir** replicación síncrona, quórum, 2PC y consenso, y saber qué protege cada uno.
- **Evaluar sistemas basados en consenso** por su latencia de commit, su granularidad y su modelo de lecturas.
- **Probar** pérdida de líder, de mayoría, particiones y cambios de pertenencia.

---

## 9. Consideraciones técnicas

- **FLP**: ningún algoritmo garantiza siempre la terminación en un sistema asíncrono; los reales priorizan la seguridad.
- **2f + 1 nodos** para f fallos por caída; **3f + 1** para fallos bizantinos.
- **El commit con consenso** cuesta al menos un RTT a la mayoría más fsync.
- **Un líder por grupo** limita las escrituras de cada grupo.
- **etcd** es sensible a la latencia de disco y de red.
- **La replicación Raft de Oracle** requiere 23ai; sus comandos y licencias dependen de la versión.

---

## 10. Resumen conceptual

- El **consenso** permite que nodos falibles acuerden valores irrevocables; aplicado a un **log** construye una **máquina de estados replicada**.
- Propiedades: **acuerdo, validez, integridad** (seguridad) y **terminación** (vivacidad); límites: **FLP**, **2f + 1**, **3f + 1** bizantino.
- Algoritmos: **Paxos/Multi-Paxos**, **ZAB**, **Raft** (líder, términos, elección por mayoría con log actualizado, replicación y commit por mayoría, propiedades de seguridad).
- **Lecturas linealizables** (ReadIndex, leases), **cambios de pertenencia** (joint consensus, learners), **instantáneas** y compactación.
- En las plataformas de bases de datos: **etcd/Consul/ZooKeeper** bajo Patroni y Kubernetes, **grupos Raft/Paxos** en SQL distribuido y **Raft** en Oracle 23ai; diferencia con 2PC, quórum y replicación síncrona.

---

## 11. Referencias y documentación

- [Raft — sitio oficial y artículo *In Search of an Understandable Consensus Algorithm*](https://raft.github.io/)
- Lamport, L. *Paxos Made Simple* (2001)
- Fischer, M.; Lynch, N.; Paterson, M. *Impossibility of Distributed Consensus with One Faulty Process* (JACM, 1985)
- [etcd — Documentación (operations guide, tuning, FAQ)](https://etcd.io/docs/latest/)
- [Apache ZooKeeper — documentación](https://zookeeper.apache.org/doc/current/)
- [Oracle Globally Distributed Database Guide 23ai (Raft replication)](https://docs.oracle.com/en/database/oracle/oracle-database/23/shard/)
- [Patroni — DCS configuration](https://patroni.readthedocs.io/en/latest/yaml_configuration.html)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulo 9 (consistencia y consenso)

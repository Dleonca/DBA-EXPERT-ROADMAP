# Semana 67 · Día 1 — Arquitectura avanzada y sistemas distribuidos: Sistemas distribuidos

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Fundamentos de los sistemas distribuidos aplicados a bases de datos: arquitecturas, modelos de fallo, tiempo y relojes, replicación, consenso y transacciones distribuidas
> **Tecnologías:** PostgreSQL (replicación física y lógica, Patroni + etcd, Citus, transacciones preparadas), Oracle Database (RAC, Data Guard, transacciones distribuidas, Globally Distributed Database/Sharding), bases de datos SQL distribuidas (CockroachDB, YugabyteDB, Google Spanner, TiDB) como referencia. Funciones según versión.

---

## 1. Introducción

### 1.1 Definición

Un **sistema distribuido** es un conjunto de nodos independientes (procesos en distintas máquinas) que se comunican por **red** y cooperan para ofrecer un servicio que el usuario percibe como único. Una **base de datos distribuida** reparte el almacenamiento y/o el procesamiento entre varios nodos (réplicas, particiones o ambas) y debe mantener ciertas garantías (durabilidad, consistencia, disponibilidad) a pesar de que los nodos y la red **fallan de forma independiente y parcial**.

### 1.2 Propósito

- **Disponibilidad**: seguir funcionando aunque fallen nodos, zonas o regiones.
- **Escalabilidad**: superar los límites de un solo servidor (datos, escrituras, lecturas).
- **Latencia**: acercar los datos a usuarios distribuidos geográficamente.
- **Cumplimiento**: mantener datos en regiones concretas (residencia de datos).

### 1.3 Importancia y contexto

Desde la Etapa IV el curso ha tratado sistemas distribuidos sin nombrarlos así: replicación (S44–S45), Patroni con etcd (S46), Data Guard (S47–S48), RAC (S49), replicación geográfica (S50D5), Kubernetes (S58). Esta semana da el **marco teórico** común: sistemas distribuidos (hoy), consistencia (día 2), disponibilidad (día 3), particionamiento (día 4) y sharding (día 5). Entenderlo permite razonar sobre cualquier arquitectura de bases de datos, no solo aplicar recetas.

---

## 2. Fundamentos y conceptos

### 2.1 Por qué distribuir es difícil: las falacias

Las **falacias de la computación distribuida** (L. Peter Deutsch y otros) son supuestos falsos que causan errores de diseño:

| Falacia | Realidad para bases de datos |
|---|---|
| La red es fiable | Se pierden, retrasan y duplican mensajes; particiones de red |
| La latencia es cero | Replicación síncrona entre regiones añade decenas de ms a cada commit |
| El ancho de banda es infinito | Reconstruir una réplica de varios TB tarda horas |
| La red es segura | Tráfico de replicación sin TLS (S65D2) |
| La topología no cambia | Failovers, nodos que entran y salen |
| Hay un solo administrador | Varios equipos y proveedores |
| El coste de transporte es cero | Transferencia entre zonas/regiones facturada (S62D5) |
| La red es homogénea | Distintas versiones, sistemas y proveedores |

### 2.2 Modelos de fallo

| Fallo | Descripción | Ejemplo |
|---|---|---|
| **Caída** (*crash-stop / crash-recovery*) | El nodo deja de funcionar (y quizá vuelve) | Servidor que se apaga |
| **Omisión** | Se pierden mensajes | Paquetes descartados |
| **Temporización** | Respuestas demasiado lentas | Nodo con E/S saturada, pausa larga del proceso |
| **Partición de red** | Grupos de nodos que no se ven entre sí pero siguen funcionando | Corte entre zonas |
| **Bizantino** | Comportamiento arbitrario o malicioso | Corrupción, nodo comprometido (raro en bases de datos internas) |

El problema central: **un nodo no puede distinguir** entre otro nodo caído, lento o aislado por la red. De ahí los **timeouts**, los **quórums** y el **cercado** (*fencing*, S46D5).

### 2.3 Arquitecturas de bases de datos

| Arquitectura | Qué se comparte | Ejemplos | Escala |
|---|---|---|---|
| **Shared-everything** | Un servidor | PostgreSQL u Oracle en una sola instancia | Vertical |
| **Shared-disk** | Almacenamiento compartido; varias instancias con coordinación de caché | **Oracle RAC** (Cache Fusion), Aurora (almacenamiento distribuido compartido con un escritor) | Cómputo horizontal limitado por la coordinación |
| **Shared-nothing** | Nada: cada nodo con su CPU, memoria y disco; datos particionados | **Citus**, Oracle Globally Distributed Database, CockroachDB, YugabyteDB, Spanner, DW MPP | Horizontal |
| **Primario + réplicas** | Datos completos replicados | Streaming replication, Data Guard | Lecturas horizontales; escrituras en un nodo |

### 2.4 Replicación y particionamiento: los dos ejes

```text
                  Particionamiento (sharding) →  reparte los DATOS para escalar escrituras/volumen
                  ┌─────────────┬─────────────┬─────────────┐
 Replicación      │ Shard A     │ Shard B     │ Shard C     │
 (copias) ↓       │ líder       │ líder       │ líder       │
                  │ réplica     │ réplica     │ réplica     │   ← disponibilidad y lecturas
                  └─────────────┴─────────────┴─────────────┘
```

La mayoría de las bases de datos distribuidas combinan ambos: cada partición (*shard*) se replica en varios nodos.

---

## 3. Arquitectura

### 3.1 Modelos de replicación

| Modelo | Escrituras | Conflictos | Ejemplos |
|---|---|---|---|
| **Líder único** (*single-leader*) | En un nodo; los demás replican | No hay conflictos de escritura | Streaming replication, Data Guard, Patroni, Aurora |
| **Multilíder** (*multi-leader*) | En varios nodos (por ejemplo, uno por región) | Sí: resolución necesaria | Replicación lógica bidireccional, pglogical/BDR (EDB Postgres Distributed), GoldenGate activo-activo |
| **Sin líder** (*leaderless*) | En varios nodos con quórum de escritura y lectura | Resueltos con versiones, *last-write-wins*, CRDT | Cassandra, DynamoDB (modelos tipo Dynamo) |
| **Consenso por partición** | Cada partición con un líder elegido por **Raft/Paxos** | No (el consenso ordena las escrituras) | CockroachDB, YugabyteDB, Spanner, TiDB, Oracle Globally Distributed Database con replicación Raft (23ai) |

### 3.2 Consenso

El **consenso** permite que un grupo de nodos acuerde un valor (quién es el líder, el orden de las operaciones) aunque algunos fallen, siempre que **la mayoría** (quórum) esté disponible.

| Aspecto | Descripción |
|---|---|
| Algoritmos | **Paxos**, **Raft** (más comprensible, muy extendido), Zab (ZooKeeper) |
| Quórum | Mayoría estricta: con N = 3 tolera 1 fallo; con N = 5, 2 fallos (2f + 1 nodos para f fallos) |
| Elección de líder | Un líder por mandato (*term*); si no responde, se elige otro |
| Registro replicado | Las operaciones se confirman cuando la mayoría las registra |
| Uso en bases de datos | **etcd** (DCS de Patroni, Kubernetes), Raft en bases de datos SQL distribuidas, el observador de Fast-Start Failover y los discos de votación de RAC aplican ideas de quórum |

Consecuencia práctica: los clústeres de consenso se despliegan con **número impar** de nodos en **dominios de fallo distintos** (tres zonas), y una minoría aislada **no** puede tomar decisiones (evita el *split-brain*).

### 3.3 Transacciones distribuidas

| Técnica | Funcionamiento | Consideraciones |
|---|---|---|
| **Two-phase commit (2PC)** | Un coordinador pide a todos los participantes que se **preparen** (fase 1) y luego que **confirmen** (fase 2) | Bloqueante si el coordinador falla entre fases (transacciones "en duda"); requiere recuperación |
| PostgreSQL | `PREPARE TRANSACTION` / `COMMIT PREPARED` (`max_prepared_transactions`); usado por gestores de transacciones externos y por Citus internamente | Transacciones preparadas olvidadas retienen bloqueos y el horizonte de vacuum |
| Oracle | Transacciones distribuidas por **database links** (2PC automático), XA; `DBA_2PC_PENDING` para transacciones en duda | Gestión de fallos con `COMMIT FORCE`/`ROLLBACK FORCE` en casos extremos |
| **Sagas** | Secuencia de transacciones locales con **acciones compensatorias** si algo falla | Sin atomicidad global ni aislamiento; patrón habitual en microservicios (con outbox, S66D1) |
| **Bases de datos con consenso** | Transacciones distribuidas serializables sobre particiones (con relojes y consenso) | Mayor latencia de commit entre regiones |

### 3.4 Bases de datos SQL distribuidas ("NewSQL")

| Sistema | Características |
|---|---|
| **Google Spanner** | Consistencia externa con relojes TrueTime, Paxos por partición, global |
| **CockroachDB** | Compatible con el protocolo de PostgreSQL, Raft por rango, serializable |
| **YugabyteDB** | Capa de consulta basada en el código de PostgreSQL, Raft por tablet |
| **TiDB** | Compatible con MySQL, Raft (TiKV) |
| **Citus** | Extensión de PostgreSQL: tablas distribuidas por *hash* entre nodos (día 5) |
| **Oracle Globally Distributed Database** | Sharding de Oracle con catálogo y directores; replicación con Data Guard/GoldenGate o Raft (23ai) |

Ofrecen escalado horizontal con SQL y transacciones, a cambio de mayor latencia por transacción, diferencias de compatibilidad y complejidad operativa.

---

## 4. Funcionamiento interno

### 4.1 Tiempo y relojes

| Concepto | Descripción | Implicación |
|---|---|---|
| **Relojes físicos** | Hora del sistema, sincronizada con NTP/chrony | Desfases de milisegundos (o más); saltos al corregir; no fiables para ordenar eventos entre nodos |
| **Relojes monotónicos** | Solo avanzan; para medir duraciones | Correctos para timeouts, no para comparar entre nodos |
| **Relojes lógicos de Lamport** | Contador que se incrementa y se propaga en los mensajes | Orden causal parcial |
| **Relojes vectoriales** | Un contador por nodo | Detectan concurrencia (conflictos) |
| **Relojes lógicos híbridos (HLC)** | Combinan tiempo físico y lógico | Usados en CockroachDB, YugabyteDB |
| **TrueTime** | Intervalo de incertidumbre acotado (relojes atómicos/GPS) | Spanner espera la incertidumbre para garantizar el orden |
| **LSN / SCN** | Posición en el log del motor (PostgreSQL LSN, Oracle SCN) | Orden total **dentro** de un sistema de líder único; base de la replicación y de la consistencia de lectura en réplicas |

Para el DBA: la sincronización horaria es imprescindible (auditoría, logs, S60D5), pero **nunca** debe usarse la hora de distintos nodos para decidir el orden de las escrituras (resolución *last-write-wins* con relojes desfasados pierde datos).

### 4.2 Detección de fallos y timeouts

- Los sistemas usan **latidos** (*heartbeats*) y **timeouts**: si un nodo no responde en un tiempo, se considera caído.
- Timeouts **cortos**: failovers rápidos, pero falsos positivos ante pausas o congestión (failovers innecesarios, *flapping*).
- Timeouts **largos**: menos falsos positivos, pero más tiempo de indisponibilidad.
- Ejemplos: `ttl`/`loop_wait` de Patroni (S46D4), `FastStartFailoverThreshold` de Data Guard (S48D3), `misscount` de Clusterware (S49D2).

### 4.3 Cercado (*fencing*) y tokens de época

Cuando un nodo antiguo (por ejemplo, un primario aislado que no sabe que ha sido sustituido) intenta seguir escribiendo, el sistema debe impedirlo:

| Mecanismo | Ejemplo |
|---|---|
| Autodegradación al perder el liderazgo | Patroni degrada el primario si no puede renovar la clave en el DCS |
| STONITH / reinicio forzado | Watchdog, apagado por la plataforma, reinicio de nodo por Clusterware |
| Tokens de época (*fencing tokens*) | Números de mandato crecientes que el almacenamiento o los participantes comprueban (timelines en PostgreSQL, incarnations en Oracle) |
| Quórum | Un nodo sin mayoría no acepta escrituras |

### 4.4 Latencia y localidad

| Operación | Latencia aproximada |
|---|---|
| Lectura en memoria local | Nanosegundos–microsegundos |
| Ida y vuelta en la misma zona | < 1 ms |
| Ida y vuelta entre zonas de una región | ~1 ms |
| Ida y vuelta entre regiones del mismo continente | Decenas de ms |
| Ida y vuelta intercontinental | 100+ ms |

Todo protocolo que requiere **acuerdo** (replicación síncrona, consenso, 2PC) entre ubicaciones lejanas paga esas latencias en cada operación: el diseño distribuido consiste en gran medida en **decidir dónde se coordina y dónde no**.

---

## 5. Conceptos técnicos importantes

### 5.1 ¿Cuándo distribuir?

| Situación | Recomendación |
|---|---|
| Un servidor bien dimensionado soporta la carga | **No distribuir** la escritura: primario + réplicas para HA y lecturas |
| Lecturas superan la capacidad de un nodo | Réplicas de lectura, cachés |
| Escrituras o volumen superan un servidor grande | Particionamiento funcional (por dominio), luego sharding |
| Usuarios globales con requisitos de latencia de escritura local | Multilíder (con conflictos) o bases de datos distribuidas con datos ubicados por región |
| Requisitos de residencia de datos | Particionado geográfico (datos de la UE en la UE) |
| Disponibilidad ante pérdida de región | Réplicas en otra región (asíncronas) o consenso entre tres regiones (latencia mayor) |

La distribución añade complejidad operativa, nuevos modos de fallo y costes: se adopta cuando el beneficio la justifica.

### 5.2 Equivalencias con lo estudiado

| Concepto distribuido | En el curso |
|---|---|
| Replicación de líder único | Streaming replication (S44), Data Guard (S47) |
| Replicación lógica / multilíder | S45; GoldenGate |
| Consenso y quórum | etcd/Patroni (S46), observer de FSFO (S48D3), votación de RAC (S49D2) |
| Cercado | Watchdog de Patroni, STONITH, reinicio de nodos en RAC (S46D5, S49) |
| Almacenamiento compartido distribuido | Aurora (S61D2), ASM/RAC (S49) |
| Controladores de reconciliación | Kubernetes y operadores (S58–S59) |
| Replicación geográfica | S50D5, Global Database (S61D2) |

### 5.3 Observabilidad de sistemas distribuidos

- Métricas por nodo y agregadas (lag, estado del consenso, líder actual, elecciones, latencias entre nodos).
- **Trazas distribuidas** (OpenTelemetry) para seguir una petición a través de servicios y bases de datos.
- Logs con relojes sincronizados y correlación.
- Pruebas de caos: particiones de red, nodos lentos, pérdida de zona (S52D3, S59D5).

### 5.4 Errores frecuentes de diseño

| Error | Consecuencia |
|---|---|
| Suponer que la réplica asíncrona tiene los datos más recientes | Lecturas obsoletas, pérdida de datos en failover |
| Clúster de consenso con dos nodos o en una sola zona | Sin tolerancia real a fallos |
| Resolución de conflictos por hora del sistema | Pérdida silenciosa de escrituras |
| Transacciones distribuidas en caminos críticos de alta frecuencia | Latencia y bloqueos |
| Timeouts sin ajustar | Failovers innecesarios o detección lenta |
| No probar las particiones de red | Split-brain en producción |

---

## 6. Ejemplos ilustrativos

### 6.1 Quórum de un clúster etcd para Patroni

```text
 3 nodos etcd en 3 zonas (a, b, c)            5 nodos etcd en 3 zonas (a, a, b, b, c)
   quórum = 2, tolera 1 fallo                   quórum = 3, tolera 2 fallos
   pérdida de la zona a → b y c (2/3) OK        pérdida de la zona a → b, b, c (3/5) OK
                                                 pérdida de a y b → c (1/5) sin quórum: sin cambios de líder
```

```bash
etcdctl --endpoints=https://etcd-a:2379,https://etcd-b:2379,https://etcd-c:2379 endpoint status -w table
etcdctl --endpoints=... endpoint health
```

**Qué representa:** el dimensionamiento de un clúster de consenso: número impar de miembros repartidos en dominios de fallo, de modo que la pérdida de una zona no impida alcanzar la mayoría. Sin quórum, Patroni no puede renovar ni elegir líder y el primario se degrada (salvo modo *failsafe*, S59D3).

### 6.2 Transacción preparada (2PC) en PostgreSQL

```sql
-- max_prepared_transactions > 0 (requiere reinicio)
BEGIN;
UPDATE cuentas SET saldo = saldo - 100 WHERE id = 1;
PREPARE TRANSACTION 'transf-2026-12-15-0001';      -- fase 1: preparada y persistente
-- ... el coordinador prepara también el otro participante ...
COMMIT PREPARED 'transf-2026-12-15-0001';          -- fase 2

-- Transacciones preparadas pendientes (riesgo: retienen bloqueos y el horizonte de vacuum)
SELECT gid, prepared, owner, database FROM pg_prepared_xacts;
```

**Qué representa:** el mecanismo de dos fases que usan los gestores de transacciones distribuidas. Una transacción preparada que el coordinador olvida (por un fallo) queda bloqueando filas indefinidamente: debe vigilarse y resolverse (S60D4).

### 6.3 Transacción distribuida en Oracle por database link

```sql
UPDATE pedidos SET estado = 'FACTURADO' WHERE id = 1001;
INSERT INTO facturas@db_finanzas (pedido_id, importe) VALUES (1001, 120);
COMMIT;                                          -- Oracle coordina el 2PC entre ambas bases de datos

-- Transacciones en duda tras un fallo durante el commit
SELECT local_tran_id, global_tran_id, state, fail_time FROM dba_2pc_pending;
```

**Qué representa:** Oracle hace el 2PC automáticamente cuando una transacción modifica datos en varias bases de datos; si falla la red durante la confirmación, la transacción queda "en duda" y el proceso RECO intenta resolverla. Como patrón general, evitar transacciones distribuidas en procesos de alta frecuencia.

### 6.4 Saga con compensación (esquema)

```text
 Reserva de viaje:
   1. Servicio Vuelos   : reservar asiento (tx local)          ← compensación: cancelar asiento
   2. Servicio Hotel    : reservar habitación (tx local)        ← compensación: cancelar habitación
   3. Servicio Pagos    : cobrar (tx local)  ✘ falla
   → Compensar 2 (cancelar habitación) y 1 (cancelar asiento)
 Cada paso publica eventos mediante outbox (S66D1); cada compensación es idempotente.
```

**Qué representa:** la alternativa habitual a las transacciones distribuidas entre servicios: consistencia final mediante pasos locales y compensaciones, aceptando estados intermedios visibles.

### 6.5 Orden con LSN: la réplica ha aplicado un cambio concreto

```sql
-- Primario: posición tras la escritura del usuario
SELECT pg_current_wal_insert_lsn();            -- 3/5A0001C8 (la aplicación lo guarda)

-- Réplica: ¿ha aplicado ya esa posición?
SELECT pg_last_wal_replay_lsn() >= '3/5A0001C8'::pg_lsn AS al_dia;
```

**Qué representa:** en un sistema de líder único, el LSN (o el SCN en Oracle) da un **orden total**: comparar posiciones es la forma correcta de saber si una réplica contiene una escritura (base de la consistencia "lee tus escrituras", día 2), no comparar horas de reloj entre nodos.

---

## 7. Sistemas distribuidos en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Arquitectura nativa | Shared-everything + réplicas | Shared-everything, **shared-disk (RAC)** + réplicas |
| Replicación de líder único | Streaming | Data Guard |
| Multilíder | Replicación lógica bidireccional (con cuidado), soluciones comerciales | GoldenGate activo-activo |
| Consenso | Externo (etcd para Patroni) | Integrado en Clusterware (votación), observer de FSFO; Raft en Globally Distributed Database (23ai) |
| Shared-nothing | **Citus**, bases de datos compatibles (YugabyteDB, CockroachDB) | **Globally Distributed Database** (Sharding) |
| Transacciones distribuidas | `PREPARE TRANSACTION`, gestores externos | Database links (2PC automático), XA |
| Orden del log | LSN | SCN |

---

## 8. Enfoque profesional DBA

- **Razonar en términos de fallos parciales**: red, latencia, nodos lentos, particiones.
- **Elegir el modelo de replicación** (líder único, multilíder, consenso) según los requisitos de consistencia, latencia y disponibilidad.
- **Dimensionar los quórums** (impares, en dominios de fallo distintos) y garantizar el **cercado**.
- **Evitar transacciones distribuidas** en caminos críticos; preferir sagas y outbox.
- **No usar relojes de pared** para ordenar escrituras; usar LSN/SCN o relojes lógicos.
- **Distribuir solo cuando sea necesario** y con observabilidad y pruebas de caos.

---

## 9. Consideraciones técnicas

- **Un nodo no puede distinguir** entre otro nodo caído, lento o aislado.
- **Los timeouts** equilibran rapidez de detección y falsos positivos.
- **El 2PC** puede dejar transacciones en duda con bloqueos.
- **Los clústeres de consenso** con número par de nodos no aumentan la tolerancia a fallos.
- **La coordinación entre regiones** añade latencia a cada operación.
- **Las bases de datos distribuidas** tienen diferencias de compatibilidad y comportamiento con PostgreSQL/Oracle.

---

## 10. Resumen conceptual

- Un **sistema distribuido** coordina nodos independientes por red; sufre **fallos parciales**, latencia y particiones (las **falacias** de la computación distribuida).
- Arquitecturas: **shared-everything**, **shared-disk** (RAC, Aurora), **shared-nothing** (Citus, sharding, NewSQL), **primario + réplicas**.
- **Replicación**: líder único, multilíder, sin líder, **consenso por partición** (Raft/Paxos); **quórum** de mayoría (2f + 1).
- **Tiempo**: relojes físicos no fiables para ordenar; **Lamport**, vectoriales, **HLC**, TrueTime; **LSN/SCN** como orden en sistemas de líder único.
- **Transacciones distribuidas**: **2PC** (bloqueante, transacciones en duda) frente a **sagas**; **cercado** y tokens de época frente al split-brain.

---

## 11. Referencias y documentación

- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), partes II y III
- Ongaro, D. y Ousterhout, J. *In Search of an Understandable Consensus Algorithm (Raft)* (USENIX ATC 2014) — [raft.github.io](https://raft.github.io/)
- Lamport, L. *Time, Clocks, and the Ordering of Events in a Distributed System* (CACM, 1978)
- Corbett, J. et al. *Spanner: Google's Globally-Distributed Database* (OSDI 2012)
- [PostgreSQL — PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html)
- [Oracle Database Administrator's Guide — Distributed Database Management](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Globally Distributed Database (Sharding) Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/shard/)
- [etcd — Documentación (FAQ sobre tamaño del clúster y quórum)](https://etcd.io/docs/)

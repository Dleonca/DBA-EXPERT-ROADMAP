# Semana 68 · Día 4 — Arquitectura avanzada y sistemas distribuidos: Quórum

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Quórum en sistemas de bases de datos: mayorías, intersección de quórums, quórums de lectura y escritura, testigos, colocación en dominios de fallo, quórum en la replicación síncrona y en la decisión de failover, split-brain y fencing
> **Tecnologías:** PostgreSQL 14–18 (`synchronous_standby_names` con `FIRST`/`ANY`), Patroni 3.x/4.x (`synchronous_mode`, modo de quórum en Patroni 4.0+), etcd/Consul/ZooKeeper, Oracle Clusterware (discos de votación), Data Guard Fast-Start Failover (observer), Oracle 23ai (replicación Raft en Globally Distributed Database). Las opciones dependen de la versión.

---

## 1. Introducción

### 1.1 Definición

Un **quórum** es el **número mínimo de participantes** de un grupo que deben estar de acuerdo (o confirmar una operación) para que una decisión o una escritura se considere válida. En sistemas distribuidos se elige de forma que **dos quórums cualesquiera se solapen** en al menos un miembro: así es imposible que dos partes aisladas tomen decisiones contradictorias (dos primarios, dos valores confirmados distintos).

### 1.2 Propósito

| Uso | Ejemplo |
|---|---|
| **Decidir quién es el líder** sin split-brain | Elección del primario en Patroni (DCS con mayoría), observer de Data Guard |
| **Garantizar la durabilidad** de una escritura | Commit confirmado por *k* de *n* réplicas (`ANY k`) |
| **Mantener la pertenencia al clúster** | Discos de votación de Oracle Clusterware: los nodos sin mayoría se expulsan |
| **Lecturas consistentes en sistemas sin líder** | W + R > N |
| **Consenso** | Raft/Paxos aceptan una entrada cuando la replica una mayoría (día 5) |

### 1.3 Importancia y contexto

El quórum ya apareció en la alta disponibilidad (S46D5, split-brain; S47 Patroni/etcd; S49 FSFO; S48 RAC) y en la teoría (S67D1–D3). Hoy se trata como herramienta de diseño: **cuántos** votantes, **dónde** colocarlos, **qué** ocurre cuando se pierde el quórum y cómo se combina con la latencia (día 3) en arquitecturas multirregión (día 2). Es el puente hacia el consenso (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Mayoría y tolerancia a fallos

```text
 Quórum mayoritario de N votantes:  Q = ⌊N/2⌋ + 1
 Fallos tolerados:                   f = N − Q = ⌊(N−1)/2⌋      ⇔   N = 2f + 1
```

| Votantes (N) | Quórum (Q) | Fallos tolerados (f) | Comentario |
|---|---|---|---|
| 1 | 1 | 0 | Sin tolerancia |
| 2 | 2 | 0 | **Peor que 1**: dos puntos de fallo y ninguna tolerancia |
| 3 | 2 | 1 | Mínimo habitual |
| 4 | 3 | 1 | Igual tolerancia que 3, más coste y más latencia |
| 5 | 3 | 2 | Tolerancia a dos fallos (mantenimiento + fallo) |
| 7 | 4 | 3 | Raro; más latencia de acuerdo |

Por eso los clústeres de consenso (etcd, discos de votación) usan un **número impar** de miembros.

### 2.2 Intersección de quórums

- Dos mayorías de un mismo conjunto **siempre comparten al menos un miembro**: si la mayoría A eligió al líder L1, cualquier otra mayoría B incluye a alguien que conoce esa elección.
- Generalización (quórums de lectura/escritura): con N réplicas, escrituras confirmadas por W y lecturas a R, si **W + R > N** toda lectura incluye al menos una réplica con la última escritura confirmada; si además **W > N/2**, no puede haber dos escrituras concurrentes confirmadas sin solaparse.

| Configuración (N = 3) | W | R | Propiedad |
|---|---|---|---|
| Escritura y lectura mayoritarias | 2 | 2 | Lecturas ven la última escritura (con salvedades de concurrencia) |
| Escritura en todas | 3 | 1 | Lecturas rápidas; una réplica caída bloquea las escrituras |
| Escritura en una | 1 | 3 | Escrituras rápidas; lecturas costosas |
| Eventual | 1 | 1 | Sin garantía de leer lo último |

En bases de datos con **líder único** (PostgreSQL, Oracle), las lecturas consistentes se obtienen del líder; el quórum se usa sobre todo para **elegir al líder** y para la **durabilidad del commit**.

### 2.3 Tipos de quórum en una plataforma de bases de datos

| Quórum | Pregunta que responde | Implementación |
|---|---|---|
| **De liderazgo** | ¿Quién puede ser primario ahora? | DCS (etcd/Consul/ZooKeeper/Kubernetes API), observer FSFO, CSS de Clusterware |
| **De durabilidad** | ¿Cuántas copias deben tener la transacción antes de confirmarla? | `synchronous_standby_names`, Data Guard SYNC con varias standbys, Raft |
| **De pertenencia** | ¿Qué nodos siguen formando parte del clúster? | Discos de votación y *heartbeat* de red en Clusterware |
| **De lectura/escritura** (sin líder) | ¿Cuántas réplicas consultar/escribir? | Cassandra, DynamoDB (referencia) |

### 2.4 Testigos y árbitros

Un **testigo** (*witness*, *tiebreaker*, *arbiter*) es un votante **sin datos** (o con datos mínimos) cuya función es desempatar:

| Testigo | Sistema |
|---|---|
| Tercer miembro de etcd en un tercer sitio | Patroni |
| **Observer** de Fast-Start Failover | Data Guard |
| Disco de votación en un tercer sitio (por ejemplo, NFS *quorum failure group*) | Oracle Clusterware extendido |
| Réplica "testigo" sin datos completos | Spanner (*witness replicas*), algunos sistemas SQL distribuidos |

El testigo debe estar en un **dominio de fallo independiente** de los dos sitios principales; si comparte red o centro con uno de ellos, deja de desempatar.

---

## 3. Arquitectura

### 3.1 Colocación de votantes en dominios de fallo

```text
 3 zonas/sitios, 3 votantes (1 por zona)            → sobrevive a la pérdida de cualquier zona
 2 sitios, 3 votantes (2 + 1)                       → si cae el sitio con 2, se pierde el quórum
 2 sitios + testigo en un tercero (1 + 1 + 1)       → sobrevive a la pérdida de cualquier sitio
 5 votantes en 3 zonas (2 + 2 + 1)                  → sobrevive a una zona caída o a dos nodos cualesquiera (no a una zona de 2 + otro nodo)
 2 regiones con N votantes, sin tercera ubicación   → imposible sobrevivir a la pérdida de la región "mayoritaria" de forma automática
```

Regla: con votantes repartidos en **D dominios**, el quórum sobrevive a la pérdida de un dominio solo si **ningún dominio contiene la mayoría** de los votantes. Con dos sitios, eso exige un **tercer sitio** (aunque sea solo un testigo).

### 3.2 PostgreSQL: quórum de durabilidad

| Sintaxis de `synchronous_standby_names` | Semántica |
|---|---|
| `'r1'` | Esperar a r1 (un único punto de espera) |
| `'FIRST 1 (r1, r2)'` | Prioridad: esperar a la primera disponible por orden (r1; si no, r2) |
| `'FIRST 2 (r1, r2, r3)'` | Las dos de mayor prioridad disponibles |
| `'ANY 1 (r1, r2)'` | **Quórum**: basta la confirmación de cualquiera de ellas (la más rápida) |
| `'ANY 2 (r1, r2, r3)'` | Cualquier par de las tres |

- Con `ANY k`, el commit espera a las **k más rápidas**: mejora la latencia de cola (día 3) y tolera la caída de réplicas sin bloquear (mientras queden k).
- Si no hay suficientes réplicas síncronas disponibles, los commits **esperan indefinidamente** (consistencia sobre disponibilidad), salvo que un gestor (Patroni) modifique la configuración.
- El quórum de durabilidad de PostgreSQL **no** decide el failover: eso corresponde al gestor del clúster.

### 3.3 Patroni: quórum de liderazgo y modos síncronos

| Elemento | Función |
|---|---|
| DCS (etcd 3 o 5 nodos) | Clave del líder con TTL; solo un nodo puede poseerla; el DCS usa Raft (mayoría) |
| Pérdida de acceso al DCS | El primario **se degrada** a réplica al expirar el TTL (salvo `failsafe_mode`, que mantiene el liderazgo si ve a todos los miembros) |
| `synchronous_mode: true` | Patroni gestiona `synchronous_standby_names` y solo promueve una réplica que estaba sincronizada (sin pérdida de datos confirmados) |
| `synchronous_mode_strict: true` | Si no hay réplica síncrona, bloquea los commits en lugar de degradar a asíncrono |
| `synchronous_node_count` | Número de réplicas síncronas |
| **`synchronous_mode: quorum`** (Patroni 4.0+) | Usa `ANY k (...)`; en el failover, Patroni verifica que la réplica candidata pertenece a un conjunto que garantiza tener las transacciones confirmadas (intersección de quórums) |

### 3.4 Oracle: Clusterware, FSFO y Raft

| Componente | Quórum |
|---|---|
| **Discos de votación** (Clusterware/RAC) | Cada nodo debe acceder a la **mayoría** de los discos de votación (1, 3 o 5 según la redundancia de ASM); un nodo que no puede, o que pierde el *heartbeat* de red con el resto, es **expulsado** (*node eviction*) y se reinicia para proteger los datos |
| Clúster extendido (dos sitios) | Tercer disco de votación en un tercer sitio (*quorum failure group*, a menudo NFS) |
| **Fast-Start Failover** | Primario, standby objetivo y observer: el failover automático requiere que el **observer y la standby** estén de acuerdo en que el primario se perdió (2 de 3); el primario aislado de ambos se **detiene** (`FastStartFailoverPmyShutdown = TRUE`) tras el umbral |
| Varios observers (12.2+) | Hasta tres observers con uno maestro: redundancia del árbitro |
| Data Guard con varias standbys SYNC | Modo de protección y destinos que confirman (en 23ai, opciones de quórum de confirmación de redo según versión) |
| **Raft** (Globally Distributed Database 23ai) | Cada grupo de replicación confirma por mayoría y elige líder automáticamente (día 5) |

---

## 4. Funcionamiento interno

### 4.1 Pérdida del quórum

| Sistema | Comportamiento al perder el quórum |
|---|---|
| etcd | La minoría deja de aceptar escrituras (y lecturas linealizables) |
| Patroni sin DCS (sin failsafe) | El primario se degrada a solo lectura al expirar el TTL de su clave |
| PostgreSQL con `ANY k` sin k réplicas | Commits bloqueados hasta que vuelvan réplicas o se cambie la configuración |
| Clusterware | Los nodos sin mayoría de discos de votación se expulsan |
| FSFO | Primario aislado de observer y standby se apaga; standby sin observer no promueve sola |
| Raft | La minoría no puede elegir líder ni confirmar |

Perder el quórum **reduce la disponibilidad deliberadamente** para preservar la consistencia (elección CP, S67D3). Es el comportamiento correcto: debe documentarse y probarse.

### 4.2 Split-brain y fencing

- **Split-brain**: dos nodos creen ser primarios y aceptan escrituras divergentes. El quórum lo evita **en la decisión**, pero un primario antiguo aislado puede seguir aceptando escrituras de clientes que aún llegan a él hasta que **se entere** de que perdió el liderazgo.
- **Fencing** (aislamiento del perdedor):

| Mecanismo | Ejemplo |
|---|---|
| Autodegradación por expiración de *lease* | Patroni: el primario se degrada si no puede renovar su clave antes del TTL |
| Watchdog | Patroni con `/dev/watchdog`: si Patroni se cuelga, el nodo se reinicia antes de que expire el TTL |
| STONITH (*Shoot The Other Node In The Head*) | Apagar el nodo por IPMI/API del proveedor (Pacemaker) |
| Expulsión de nodos | Clusterware reinicia el nodo expulsado |
| Apagado del primario aislado | FSFO `FastStartFailoverPmyShutdown` |
| Tokens de fencing / épocas | El almacenamiento o el consumidor rechaza operaciones de un líder con época antigua (Raft *term*, S67D1) |
| Redirección del tráfico | Retirar endpoints/etiquetas/servicios del nodo antiguo |

### 4.3 Tiempo y quórum: *leases*

- El liderazgo se concede por un tiempo (**lease**/TTL): el líder debe renovarlo antes de que expire; los demás esperan a la expiración antes de elegir otro.
- La seguridad depende de que el antiguo líder **deje de actuar antes** de que el nuevo empiece: los relojes y las pausas largas (GC, congelación de VM) pueden romperlo; por eso se combinan *leases* con margen, watchdog y fencing.
- Parámetros típicos en Patroni: `ttl` (30 s), `loop_wait` (10 s), `retry_timeout` (10 s), con la regla `loop_wait + 2 × retry_timeout ≤ ttl`.

### 4.4 Quórum y latencia

- El commit con quórum espera a la **k-ésima respuesta más rápida**: con réplicas en zonas diferentes, el quórum suele formarse con la más cercana.
- Con votantes en varias regiones, la latencia de cada decisión es el RTT a la réplica que completa la mayoría: colocar la mayoría cerca del líder (por ejemplo, 2 votantes en la región principal en zonas distintas + 1 remoto) reduce la latencia pero hace que perder la región principal deje sin quórum.

```text
 5 votantes: 2 en región A (zonas a1, a2), 2 en región B, 1 en región C
   Líder en A: quórum (3) = líder + 1 de A + 1 de B o C → commit ≈ RTT A↔(más cercana de B/C)
   Sobrevive a: pérdida de cualquier región completa (quedan 3 de 5)
```

---

## 5. Conceptos técnicos importantes

### 5.1 Dimensionamiento de un quórum

| Requisito | Configuración |
|---|---|
| Sobrevivir a la caída de 1 nodo | 3 votantes |
| Sobrevivir a 1 caída durante mantenimiento de otro | 5 votantes |
| Sobrevivir a la pérdida de una zona | Votantes en ≥ 3 zonas, ninguna con mayoría |
| Sobrevivir a la pérdida de un sitio con 2 sitios principales | Testigo en un tercer sitio |
| Sobrevivir a la pérdida de una región con failover automático | Votantes en ≥ 3 regiones (latencia de cada decisión entre regiones) |

### 5.2 Errores frecuentes

| Error | Consecuencia |
|---|---|
| Número par de votantes (2 o 4) | Sin mejora de tolerancia; empates |
| Todos los votantes en la misma zona/rack | El quórum cae con la zona |
| Mayoría de votantes en un sitio | Perder ese sitio deja sin quórum al resto |
| Testigo en uno de los dos sitios principales | No desempata ante la pérdida de ese sitio |
| etcd compartido sobrecargado o en discos lentos | Elecciones espurias y failovers innecesarios |
| `ANY k` con k = número de réplicas | Cualquier réplica caída bloquea los commits |
| Forzar el failover sin fencing del antiguo primario | Split-brain |
| Desactivar el watchdog o el apagado del primario aislado | Ventana de escrituras divergentes |

### 5.3 Quórum frente a disponibilidad y RPO

| Configuración | Disponibilidad ante fallos | RPO |
|---|---|---|
| Async + failover sin quórum | Alta, con riesgo de split-brain | > 0 |
| Async + failover con quórum (DCS/observer) | Alta | > 0 (lag) |
| Sync `FIRST 1` + modo síncrono de Patroni | Alta mientras haya una réplica sincronizada | 0 |
| Sync `ANY 1 (r1, r2)` | Tolera la caída de una réplica sin bloquear | 0 |
| Strict / Maximum Protection sin réplicas suficientes | Commits bloqueados (o primario detenido) | 0 |

### 5.4 Pruebas del quórum

- Aislar un nodo (reglas de cortafuegos) y verificar que **la minoría deja de escribir** y la mayoría elige nuevo líder.
- Aislar el sitio principal completo con el testigo accesible solo desde el secundario.
- Parar un miembro del DCS y luego otro (pérdida de quórum del DCS): comprobar `failsafe_mode` o la degradación esperada.
- Congelar (`SIGSTOP`) el proceso del gestor en el primario para comprobar el watchdog.
- En Oracle: desconectar el observer, desconectar la standby, aislar el primario (FSFO), retirar un disco de votación.

---

## 6. Ejemplos ilustrativos

### 6.1 Replicación síncrona por quórum (PostgreSQL)

```sql
-- Primario con tres réplicas en tres zonas: basta la confirmación de dos cualesquiera
ALTER SYSTEM SET synchronous_standby_names = 'ANY 2 (pg_a2, pg_b1, pg_c1)';
SELECT pg_reload_conf();

SELECT application_name, sync_state, sync_priority, write_lag, flush_lag, replay_lag
FROM   pg_stat_replication ORDER BY application_name;
-- sync_state = 'quorum' en las réplicas candidatas
```

**Qué representa:** cada commit espera a las dos réplicas más rápidas de tres (RPO 0 aunque se pierdan el primario y una réplica); la caída de una réplica no bloquea las escrituras. Sin un gestor que sepa qué réplica tiene los datos, un failover manual debe elegir la réplica con el LSN más avanzado.

### 6.2 Patroni con modo de quórum y watchdog

```yaml
# patroni.yml (fragmento) — Patroni 4.0+
bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    synchronous_mode: quorum            # gestiona 'ANY k (...)' y failover con intersección de quórum
    synchronous_node_count: 1
    failsafe_mode: true                 # mantener el líder si el DCS cae pero todos los miembros se ven
etcd3:
  hosts: [etcd-a.erp.example.com:2379, etcd-b.erp.example.com:2379, etcd-c.erp.example.com:2379]  # 3 zonas
watchdog:
  mode: required                        # sin watchdog operativo, el nodo no puede ser líder
  device: /dev/watchdog
  safety_margin: 5
```

**Qué representa:** los tres tipos de protección combinados: quórum de liderazgo (etcd en tres zonas), quórum de durabilidad gestionado por Patroni y fencing por watchdog; con `failsafe_mode` se evita degradar el primario cuando lo que falla es solo el DCS.

### 6.3 Dimensionar y comprobar etcd

```bash
etcdctl --endpoints=https://etcd-a:2379,https://etcd-b:2379,https://etcd-c:2379 endpoint status -w table
etcdctl --endpoints=https://etcd-a:2379,https://etcd-b:2379,https://etcd-c:2379 endpoint health
etcdctl member list -w table
```

```text
 (columnas resumidas)
 ENDPOINT              IS LEADER   RAFT TERM   RAFT INDEX   ERRORS
 https://etcd-a:2379   true        14          1204551
 https://etcd-b:2379   false       14          1204551
 https://etcd-c:2379   false       14          1204551
```

**Qué representa:** un DCS sano: un único líder, el mismo *term* en todos los miembros y el índice de Raft alineado; *terms* que aumentan con frecuencia indican elecciones repetidas (latencia de disco o de red), que pueden provocar failovers espurios en Patroni.

### 6.4 Discos de votación y observer (Oracle)

```bash
crsctl query css votedisk                           # discos de votación y su estado
crsctl get css misscount                            # segundos sin heartbeat de red antes de expulsar
crsctl get css disktimeout
```

```text
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverThreshold = 30;
DGMGRL> EDIT CONFIGURATION SET PROPERTY FastStartFailoverPmyShutdown = TRUE;
DGMGRL> START OBSERVER obs_sitio3 IN BACKGROUND FILE IS '/u01/dg/fsfo.dat' LOGFILE IS '/u01/dg/obs.log' CONNECT IDENTIFIER IS erp_mad;
DGMGRL> ENABLE FAST_START FAILOVER;
DGMGRL> SHOW FAST_START FAILOVER;
```

**Qué representa:** el quórum de pertenencia de Clusterware (mayoría de discos de votación, tiempos de expulsión) y el quórum de failover de Data Guard (observer en un tercer sitio, primario que se apaga si queda aislado de observer y standby durante el umbral). La sintaxis de `START OBSERVER` varía entre versiones.

### 6.5 Razonamiento sobre una partición entre dos centros

```text
 Despliegue: CPD1 = primario PG + etcd-1 ; CPD2 = réplica síncrona + etcd-2 ; CPD3 (nube) = etcd-3
 Partición: CPD1 aislado de CPD2 y CPD3

 CPD1: etcd-1 en minoría → Patroni no puede renovar la clave → al expirar el TTL degrada el primario
       (el watchdog garantiza el reinicio si Patroni no responde)
 CPD2+CPD3: mayoría etcd → la réplica síncrona (sin pérdida de datos confirmados) se promueve
 Clientes: los endpoints/servicios apuntan al nuevo primario; las conexiones al antiguo fallan → reintento

 Sin etcd-3: ninguna parte tiene mayoría → ningún primario hasta la intervención humana (sin split-brain, sin disponibilidad)
```

**Qué representa:** el quórum en acción: el tercer sitio convierte una partición entre dos centros en un failover seguro y automático, y el fencing (degradación por TTL + watchdog) cierra la ventana en la que el antiguo primario podría aceptar escrituras.

---

## 7. Quórum en PostgreSQL y Oracle

| Aspecto | PostgreSQL (+ Patroni) | Oracle |
|---|---|---|
| Quórum de liderazgo | DCS (etcd/Consul/ZooKeeper/Kubernetes) con Raft/ZAB | Observer FSFO (2 de 3); CSS de Clusterware |
| Quórum de pertenencia | — (lo gestiona el DCS) | **Discos de votación** + heartbeat de red |
| Quórum de durabilidad | `synchronous_standby_names` `ANY k` / `FIRST k`; Patroni `synchronous_mode: quorum` | Data Guard SYNC con varios destinos; Raft (23ai) |
| Testigo | etcd en tercer sitio | Observer en tercer sitio; disco de votación de quórum |
| Fencing | TTL + watchdog, retirada de endpoints | Expulsión y reinicio de nodos, apagado del primario aislado |
| Comportamiento sin quórum | Primario degradado / commits bloqueados | Nodos expulsados / primario detenido / sin failover |

---

## 8. Enfoque profesional DBA

- **Usar número impar** de votantes y **N = 2f + 1** según los fallos que deban tolerarse.
- **Repartir los votantes** en dominios de fallo sin que ninguno tenga la mayoría; **testigo en un tercer sitio** con dos centros.
- **Separar los tres quórums** (liderazgo, durabilidad, pertenencia) y diseñar cada uno.
- **Usar quórum en la replicación síncrona** (`ANY k`) para tolerar réplicas caídas y mejorar la latencia de cola.
- **Implantar fencing** (watchdog, apagado del primario aislado, retirada de endpoints).
- **Documentar y probar** el comportamiento sin quórum y las particiones de red.
- **Vigilar la salud del sistema de quórum** (líder, *terms*, latencia de disco de etcd, observers).

---

## 9. Consideraciones técnicas

- **Dos votantes** no toleran ningún fallo.
- **La mayoría en un sitio** impide sobrevivir a la pérdida de ese sitio.
- **El quórum evita el split-brain en la decisión**; el fencing lo evita en la práctica.
- **`ANY k` sin k réplicas** bloquea los commits indefinidamente.
- **Los quórums entre regiones** añaden su RTT a cada decisión o commit.
- **El modo de quórum de Patroni** requiere Patroni 4.0+; varias opciones de Data Guard dependen de la versión.

---

## 10. Resumen conceptual

- **Quórum**: mínimo de participantes que deben coincidir; las **mayorías se solapan**, lo que impide decisiones contradictorias.
- **N = 2f + 1**; número impar; **W + R > N** para lecturas que ven la última escritura.
- Tres quórums: **liderazgo** (DCS, observer), **durabilidad** (`ANY k`, Data Guard SYNC, Raft) y **pertenencia** (discos de votación).
- **Testigos** en dominios de fallo independientes; ningún dominio con la mayoría.
- Sin quórum, el sistema **sacrifica disponibilidad** para preservar la consistencia; **fencing** (TTL, watchdog, STONITH, apagado del aislado) contra el split-brain.
- El quórum **añade latencia** (la k-ésima respuesta) y su colocación define qué fallos se sobreviven.

---

## 11. Referencias y documentación

- [PostgreSQL — synchronous_standby_names](https://www.postgresql.org/docs/current/runtime-config-replication.html#GUC-SYNCHRONOUS-STANDBY-NAMES)
- [PostgreSQL — Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)
- [Patroni — Replication modes (synchronous and quorum)](https://patroni.readthedocs.io/en/latest/replication_modes.html)
- [Patroni — Watchdog support](https://patroni.readthedocs.io/en/latest/watchdog.html)
- [etcd — FAQ (cluster size, failure tolerance)](https://etcd.io/docs/latest/faq/)
- [Oracle Clusterware Administration and Deployment Guide 19c (voting files)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwadd/)
- [Oracle Data Guard Broker 19c — Fast-Start Failover](https://docs.oracle.com/en/database/oracle/oracle-database/19/dgbkr/)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulos 5 (quórums) y 8 (fencing tokens)

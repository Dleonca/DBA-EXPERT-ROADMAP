# Semana 44 · Día 4 — Replicación y alta disponibilidad: Sync y async

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Replicación síncrona y asíncrona
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

- **Replicación asíncrona:** el primario confirma el commit al cliente en cuanto el WAL de la transacción está seguro **en su propio disco**, sin esperar a ningún standby. El WAL se envía a los standbys inmediatamente, pero el cliente no espera.
- **Replicación síncrona:** el primario **espera** a que uno o varios standbys **confirmen** haber recibido (y, según el nivel, escrito, sincronizado o aplicado) el WAL de la transacción **antes** de devolver el commit al cliente.

En PostgreSQL, el modo se determina por dos parámetros: **`synchronous_standby_names`** (qué standbys son síncronos) y **`synchronous_commit`** (qué nivel de confirmación se espera).

### 1.2 Propósito

Elegir el equilibrio entre:

- **Durabilidad / RPO:** cuántos datos confirmados pueden perderse si el primario desaparece.
- **Latencia:** cuánto tarda cada commit.
- **Disponibilidad:** qué ocurre con las escrituras si un standby no responde.

### 1.3 Importancia y contexto

La replicación por defecto en PostgreSQL es **asíncrona**: rápida, pero con una ventana de pérdida de datos en caso de failover. Muchas organizaciones necesitan **RPO cero** para ciertos sistemas (financieros, pedidos, registros legales); otras no pueden permitirse el coste de latencia. Entender exactamente qué garantiza cada configuración, y qué **no** garantiza, es crucial para diseñar la alta disponibilidad (semanas 46 y 50) y para comunicar correctamente los niveles de servicio.

---

## 2. Fundamentos y conceptos

### 2.1 El ciclo de un commit con replicación

```text
Cliente          Primario                                   Standby
  │ COMMIT          │                                           │
  ├────────────────►│ 1. escribe y sincroniza su WAL (local)    │
  │                 │ 2. walsender envía el WAL ───────────────►│ 3. walreceiver lo escribe (write)
  │                 │                                           │ 4. lo sincroniza a disco (flush)
  │                 │                                           │ 5. startup lo aplica (apply)
  │                 │◄────── confirmación (write/flush/apply) ──┤
  │◄────────────────┤ 6. devuelve "COMMIT" al cliente           │
```

Según el modo, el paso 6 ocurre tras el paso 1 (asíncrono) o tras recibir la confirmación del standby correspondiente al paso 3, 4 o 5 (síncrono).

### 2.2 Niveles de `synchronous_commit`

| Valor | El commit espera a... | Garantía ante caída del **primario** | Garantía ante caída del primario **y** del standby (SO) |
|---|---|---|---|
| **`off`** | Nada: ni siquiera la sincronización local del WAL (se hace poco después, en ms) | Puede perder las últimas transacciones confirmadas **incluso sin replicación** (no corrompe) | — |
| **`local`** | Sincronización del WAL en el primario | Sin replicación síncrona: puede perder lo no replicado | — |
| **`remote_write`** | Primario sincronizado **+** standby síncrono ha **escrito** el WAL en su sistema de archivos (sin `fsync`) | Sin pérdida si sobrevive el standby y su sistema operativo | Puede perderse si el standby cae a nivel de SO antes de sincronizar |
| **`on`** (por defecto) | Primario sincronizado **+** standby síncrono ha **sincronizado** el WAL a disco | Sin pérdida si sobrevive el standby | Sin pérdida de lo confirmado mientras el disco del standby sobreviva |
| **`remote_apply`** | Primario sincronizado **+** standby síncrono ha **aplicado** el WAL | Como `on` | Como `on`, y además las consultas en el standby **ven** la transacción tras el commit |

Importante: si **`synchronous_standby_names` está vacío**, no hay standbys síncronos y los valores `remote_write`, `on` y `remote_apply` se comportan como **`local`** (la replicación es asíncrona).

### 2.3 `synchronous_standby_names`

Define **qué standbys** cuentan como síncronos y **cuántos** deben confirmar. Los standbys se identifican por su **`application_name`** (en `primary_conninfo`).

| Sintaxis | Significado |
|---|---|
| `''` (vacío, por defecto) | Replicación asíncrona |
| `'db02'` | `db02` es el standby síncrono |
| `'FIRST 1 (db02, db03)'` | **Prioridad:** espera al primero de la lista que esté conectado y en streaming (`db02`); si no está, `db03` |
| `'FIRST 2 (db02, db03, db04)'` | Espera a los dos de mayor prioridad disponibles |
| `'ANY 2 (db02, db03, db04)'` | **Quórum:** espera a cualquier par de los tres |
| `'ANY 1 (*)'` | Cualquier standby conectado |
| `'db02, db03'` | Sintaxis antigua, equivalente a `FIRST 1 (db02, db03)` |

### 2.4 Estados de sincronía (`pg_stat_replication.sync_state`)

| Estado | Significado |
|---|---|
| `async` | Standby asíncrono |
| `potential` | Standby listado como síncrono, pero actualmente no es necesario (por ejemplo, el segundo en una lista `FIRST 1`); pasaría a `sync` si el actual falla |
| `sync` | Standby síncrono actual (modo `FIRST`) |
| `quorum` | Candidato en un grupo `ANY` |

### 2.5 RPO de cada configuración

| Configuración | RPO ante pérdida del primario |
|---|---|
| Asíncrona | Lo que no se había enviado/recibido: típicamente milisegundos o segundos, pero puede crecer mucho con retraso de red o de standby |
| Síncrona `remote_write` | Cero si el standby no cae a nivel de SO en el mismo evento |
| Síncrona `on` | Cero respecto al standby síncrono |
| Síncrona `remote_apply` | Cero, y lectura coherente en el standby |

"Cero" se refiere a las transacciones confirmadas **al cliente**. Lo que no llegó a confirmarse puede perderse en cualquier modo, como en una base de datos sin replicación.

---

## 3. Arquitectura y componentes

### 3.1 Dónde se configura

| Parámetro | Ámbito | Notas |
|---|---|---|
| `synchronous_standby_names` | Primario (y en standbys en previsión de su promoción) | Recarga de configuración |
| `synchronous_commit` | Global, por base de datos, por rol, por sesión **o por transacción** | Permite mezclar transacciones síncronas y asíncronas |
| `application_name` | En `primary_conninfo` de cada standby | Identifica al standby |
| `wal_receiver_status_interval` | Standby | Afecta a la frecuencia de confirmaciones (para modos síncronos, el standby responde inmediatamente al escribir/sincronizar) |

### 3.2 Granularidad: síncrono por transacción

`synchronous_commit` puede cambiarse por transacción:

```sql
BEGIN;
SET LOCAL synchronous_commit = off;   -- esta transacción no espera
INSERT INTO logs.eventos ...;
COMMIT;
```

Así, en un mismo sistema:

- Transacciones **críticas** (pagos, pedidos) esperan la confirmación síncrona.
- Transacciones **tolerantes** (registros de actividad, métricas) no esperan.

No es posible lo contrario: una transacción no puede pedir más sincronía de la que `synchronous_standby_names` define (si no hay standbys síncronos configurados, no hay nada que esperar).

### 3.3 Qué espera exactamente el backend

1. El backend escribe y sincroniza su WAL (salvo `off`).
2. Se pone en una **cola de espera** con el LSN de su commit.
3. El walsender recibe confirmaciones de los standbys con sus LSN de write, flush y apply.
4. Cuando el número requerido de standbys síncronos confirma un LSN igual o mayor al del commit (en el nivel requerido), el walsender **libera** los backends en espera.
5. El backend devuelve el commit al cliente.

Durante la espera, el backend aparece en `pg_stat_activity` con `wait_event = 'SyncRep'` (tipo `IPC`).

---

## 4. Funcionamiento interno

### 4.1 Coste de latencia

Con replicación síncrona, cada commit añade como mínimo:

```text
latencia adicional ≈ ida y vuelta de red (RTT) primario↔standby
                   + escritura (remote_write) / fsync (on) / aplicación (remote_apply) en el standby
```

| Distancia | RTT típico | Impacto |
|---|---|---|
| Mismo CPD | 0,1–0,5 ms | Asumible para la mayoría de cargas |
| CPDs en la misma ciudad/región | 1–5 ms | Notable en cargas con muchos commits pequeños |
| Regiones distintas | 20–100+ ms | Normalmente inaceptable para OLTP síncrono |

El efecto se nota sobre todo en **transacciones pequeñas y numerosas**: el throughput por sesión queda limitado por la latencia del commit (ley de Little, S39D1). Con muchas sesiones concurrentes, el **group commit** reparte el coste: varios commits se confirman con una misma escritura/confirmación.

`remote_apply` añade además el tiempo de aplicación en el standby, que puede crecer si el standby tiene conflictos de recuperación o carga de E/S.

### 4.2 ¿Qué ocurre si el standby síncrono no responde?

Si el número de standbys síncronos disponibles es **menor** que el requerido:

- Los commits **esperan indefinidamente** (no fallan, no pasan a asíncronos automáticamente).
- Las sesiones se acumulan en `SyncRep`; para la aplicación, la base de datos "se cuelga" en las escrituras.
- Las lecturas siguen funcionando.

Esto es **intencionado**: PostgreSQL prefiere no confirmar antes que confirmar sin la garantía prometida. Consecuencias de diseño:

- Con **un solo** standby síncrono, su caída **detiene** las escrituras del primario.
- Por eso se configuran **varios candidatos** (`FIRST 1 (db02, db03)`, `ANY 1 (db02, db03)`): si uno falla, otro asume el rol.
- Alternativamente, una herramienta de HA puede **degradar** temporalmente a asíncrono (vaciando `synchronous_standby_names`) cuando no hay standbys síncronos disponibles, aceptando conscientemente el riesgo (por ejemplo, Patroni con `synchronous_mode` y su comportamiento configurable).

### 4.3 Cancelación de una espera síncrona

Si un cliente cancela una consulta que está esperando la confirmación síncrona (o se termina su sesión):

```text
WARNING: canceling wait for synchronous replication due to user request
DETAIL:  The transaction has already committed locally, but might not have been replicated to the standby.
```

La transacción **ya está confirmada en el primario**: cancelar la espera no la deshace. La aplicación recibe un aviso y no tiene garantía de que esté en el standby. Es un caso límite que debe conocerse: la replicación síncrona garantiza que **no se devuelve éxito** sin la confirmación, no que la transacción no exista en el primario.

### 4.4 Prioridad frente a quórum

| | `FIRST n` (prioridad) | `ANY n` (quórum) |
|---|---|---|
| Quién confirma | Los n de mayor prioridad disponibles | Cualquier n del grupo |
| Latencia | La del standby prioritario (aunque otros sean más rápidos) | La del n-ésimo más rápido |
| Selección del standby a promover | Clara: el síncrono actual tiene todo | Hay que comprobar qué standby tiene más WAL (todos los confirmados en quórum cubren lo confirmado, pero no todos individualmente) |
| Uso típico | Un standby principal y otros de reserva | Varios standbys equivalentes; más tolerancia a la lentitud de uno |

### 4.5 Replicación síncrona y standbys en cascada

Los standbys en cascada **no pueden** ser síncronos respecto al primario: solo los standbys conectados directamente al primario participan. Un standby intermedio no reenvía las confirmaciones de sus standbys en cascada al primario.

---

## 5. Conceptos técnicos importantes

### 5.1 Garantías y no garantías

| La replicación síncrona **garantiza** | La replicación síncrona **no garantiza** |
|---|---|
| Que un commit confirmado al cliente está en el standby síncrono (en el nivel elegido) | Que el standby síncrono esté **al día aplicando** (salvo `remote_apply`) |
| RPO cero frente a la pérdida del primario, si se promueve el standby síncrono | Que una lectura en un standby asíncrono vea la transacción |
| | Disponibilidad de escritura si el standby síncrono falla |
| | Protección frente a errores lógicos (se replican igual) |
| | Que una transacción cancelada durante la espera no esté confirmada en el primario |

### 5.2 Lectura tras escritura (*read-your-writes*)

Con `remote_apply`, una vez que el cliente recibe el commit, una consulta en el **standby síncrono** ya ve la transacción. Útil cuando la aplicación escribe en el primario y lee inmediatamente desde réplicas. Coste: mayor latencia de commit y sensibilidad a los retrasos de aplicación en el standby.

### 5.3 Elección del modo

| Requisito | Configuración típica |
|---|---|
| Máximo rendimiento, RPO de segundos aceptable | Asíncrona |
| RPO cero en el mismo CPD | Síncrona `on` con al menos dos candidatos locales (`ANY 1` o `FIRST 1`) |
| RPO cero y lectura coherente en réplicas | `remote_apply` (con cuidado de la latencia) |
| RPO cero entre CPDs cercanos | Síncrona con standby en el otro CPD, evaluando la latencia |
| DR geográfico | Asíncrona hacia la región remota (complementada con síncrona local) |
| Datos mixtos | Síncrona global + `synchronous_commit = local/off` en transacciones no críticas |

### 5.4 Relación con `synchronous_commit = off` sin replicación

`synchronous_commit = off` es útil incluso sin replicación: el commit no espera el `fsync` local del WAL (se hace en los siguientes ms, según `wal_writer_delay`). Ante una caída del servidor pueden perderse las últimas transacciones confirmadas, pero **no hay corrupción** (a diferencia de `fsync = off`). Es una forma controlada de cambiar durabilidad por rendimiento para cargas tolerantes.

### 5.5 Supervisión

| Indicador | Fuente |
|---|---|
| Standbys síncronos actuales | `pg_stat_replication.sync_state`, `sync_priority` |
| Sesiones esperando confirmación | `pg_stat_activity` con `wait_event = 'SyncRep'` |
| Latencia de las confirmaciones | `write_lag`, `flush_lag`, `replay_lag` (día 5) |
| Número de candidatos síncronos disponibles | Recuento de `sync`/`potential`/`quorum` frente a lo requerido |
| Latencia de commit en la aplicación | Métricas de la aplicación, `pg_stat_statements` |

---

## 6. Ejemplos ilustrativos

### 6.1 Replicación asíncrona (por defecto)

```ini
# postgresql.conf del primario
synchronous_standby_names = ''
synchronous_commit        = on      # en la práctica, equivale a 'local' sin standbys síncronos
```

**Qué representa:** los commits solo esperan al disco local; los standbys reciben el WAL lo antes posible pero sin bloquear al cliente.

### 6.2 Un standby síncrono con reserva

```ini
synchronous_standby_names = 'FIRST 1 (db02, db03)'
synchronous_commit        = on
```

```sql
SELECT application_name, sync_priority, sync_state, flush_lag
FROM   pg_stat_replication
ORDER  BY sync_priority;
```

```text
 application_name | sync_priority | sync_state | flush_lag
------------------+---------------+------------+-----------------
 db02             |             1 | sync       | 00:00:00.000391
 db03             |             2 | potential  | 00:00:00.000455
 db04             |             0 | async      | 00:00:00.041220
```

**Interpretación:** `db02` es el síncrono; si falla, `db03` lo sustituye automáticamente sin detener las escrituras. `db04` (en otra región, por ejemplo) es asíncrono.

### 6.3 Quórum

```ini
synchronous_standby_names = 'ANY 2 (db02, db03, db04)'
```

**Qué representa:** cada commit espera a que dos de los tres standbys lo confirmen. Tolera la caída o lentitud de uno cualquiera sin afectar a las escrituras. En un failover, hay que elegir el standby con mayor LSN recibido.

### 6.4 Escrituras bloqueadas por falta de standbys síncronos

```sql
SELECT pid, state, wait_event_type, wait_event, now() - query_start AS esperando, left(query, 40)
FROM   pg_stat_activity
WHERE  wait_event = 'SyncRep';
```

```text
  pid  | state  | wait_event_type | wait_event | esperando       | left
-------+--------+-----------------+------------+-----------------+------------------------------------------
 48211 | active | IPC             | SyncRep    | 00:02:14.21     | COMMIT
 48230 | active | IPC             | SyncRep    | 00:02:13.80     | COMMIT
```

```sql
SELECT application_name, state, sync_state FROM pg_stat_replication;
-- (sin filas: ningún standby conectado)
```

**Interpretación:** el único standby síncrono se ha caído y todas las escrituras esperan desde hace más de dos minutos. Decisión de negocio: esperar a que vuelva (sin riesgo de pérdida) o degradar temporalmente a asíncrono:

```sql
ALTER SYSTEM SET synchronous_standby_names = '';
SELECT pg_reload_conf();
```

Al recargar, los commits en espera se liberan. Las transacciones confirmadas a partir de ese momento solo están en el primario hasta que haya de nuevo un standby síncrono.

### 6.5 Transacciones no críticas sin espera

```sql
-- Para el rol que registra eventos de navegación
ALTER ROLE app_eventos SET synchronous_commit = local;
```

```sql
-- Para una transacción concreta
BEGIN;
SET LOCAL synchronous_commit = off;
INSERT INTO metricas.visitas (pagina, ts) VALUES ('/inicio', now());
COMMIT;
```

**Qué representa:** los pagos siguen siendo síncronos, mientras que las métricas no añaden latencia de red ni de disco a cada commit.

### 6.6 Lectura coherente en réplicas

```ini
synchronous_standby_names = 'FIRST 1 (db02)'
synchronous_commit        = remote_apply
```

**Qué representa:** tras recibir el commit, una consulta en `db02` ve la transacción. Si `db02` acumula retraso de aplicación (por ejemplo, por conflictos con consultas largas), la latencia de commit del primario lo refleja directamente.

### 6.7 Medir el coste de la replicación síncrona (ilustrativo)

```bash
# Prueba con pgbench (S38) en el primario, misma carga, distintos modos
pgbench -c 32 -j 8 -T 300 -N erp_bench     # synchronous_commit = local
pgbench -c 32 -j 8 -T 300 -N erp_bench     # synchronous_commit = on, standby en el mismo CPD
pgbench -c 32 -j 8 -T 300 -N erp_bench     # synchronous_commit = on, standby en otro CPD
```

```text
Modo                            TPS      Latencia media
local                          14 820    2,16 ms
on (mismo CPD, RTT 0,3 ms)     12 950    2,47 ms
on (otro CPD, RTT 6 ms)         4 210    7,60 ms
```

**Interpretación (cifras ilustrativas):** en el mismo CPD el coste es moderado; con 6 ms de RTT, el throughput se reduce a menos de un tercio con 32 sesiones. Estas mediciones, hechas con la carga real, son las que justifican la decisión de arquitectura.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Data Guard |
|---|---|---|
| Configuración | `synchronous_standby_names` + `synchronous_commit` | Atributos `SYNC`/`ASYNC` y `AFFIRM`/`NOAFFIRM` en `LOG_ARCHIVE_DEST_n` + **modo de protección** |
| Modos | Asíncrono; síncrono `remote_write`, `on`, `remote_apply` | **Maximum Performance** (ASYNC), **Maximum Availability** (SYNC, degrada si el standby no responde), **Maximum Protection** (SYNC, el primario se detiene si ningún standby confirma) |
| Comportamiento si el standby síncrono falla | Las escrituras esperan indefinidamente (salvo intervención o herramienta de HA) | Depende del modo: Maximum Availability continúa en asíncrono; Maximum Protection detiene el primario |
| Granularidad por transacción | Sí (`SET LOCAL synchronous_commit`) | No en el mismo sentido (el `COMMIT WRITE NOWAIT` afecta a la escritura local de redo) |
| Quórum | `ANY n` | Varios destinos síncronos; Far Sync para distancia |
| Larga distancia | Asíncrono o standby intermedio | **Far Sync** instance (licencia Active Data Guard) para síncrono cercano + asíncrono lejano |

Los modos de protección de Data Guard se estudian en la semana 48.

---

## 8. Enfoque profesional DBA

- **Partir de los requisitos de negocio** (RPO por tipo de dato) y no aplicar la replicación síncrona "por defecto".
- **Medir la latencia** real entre nodos y el impacto en la carga antes de decidir.
- **Nunca depender de un único standby síncrono**: configurar candidatos con `FIRST n` o `ANY n`.
- **Definir el comportamiento ante la pérdida de standbys síncronos**: esperar o degradar, y quién decide (persona o herramienta de HA).
- **Usar `synchronous_commit` por transacción o rol** para equilibrar durabilidad y rendimiento.
- **Supervisar** `sync_state`, las esperas `SyncRep` y los retrasos.
- **Documentar** las garantías reales (y sus límites) para los equipos de aplicación.
- **En failover**, promover el standby síncrono (o el de mayor LSN en quórum) para mantener RPO cero.

---

## 9. Consideraciones técnicas

- **Sin `synchronous_standby_names`**, los niveles remotos de `synchronous_commit` equivalen a `local`.
- **Las escrituras esperan indefinidamente** si no hay suficientes standbys síncronos.
- **Cancelar la espera** no deshace la transacción ya confirmada en el primario.
- **`remote_write`** no protege ante la caída simultánea del sistema operativo del standby.
- **`remote_apply`** hace que la latencia de commit dependa de la aplicación en el standby (conflictos, E/S).
- **Los standbys en cascada** no pueden ser síncronos.
- **`recovery_min_apply_delay`** es incompatible en la práctica con `remote_apply`.
- **La replicación síncrona no protege** frente a errores lógicos.
- **La latencia de red** domina el coste: la distancia entre CPDs es una decisión de arquitectura.

---

## 10. Resumen conceptual

- **Asíncrona:** el commit no espera a los standbys; mínima latencia; posible pérdida de las últimas transacciones en failover.
- **Síncrona:** el commit espera la confirmación de standbys definidos en **`synchronous_standby_names`**, al nivel de **`synchronous_commit`**: `remote_write`, `on` o `remote_apply`.
- **`FIRST n`** (prioridad) y **`ANY n`** (quórum) definen cuántos y cuáles standbys deben confirmar.
- Coste: **latencia de red + escritura/aplicación** en cada commit.
- Si faltan standbys síncronos, **las escrituras se bloquean**: configurar varios candidatos o una política de degradación.
- `synchronous_commit` puede ajustarse **por transacción, rol o base de datos**.
- `remote_apply` proporciona **lectura coherente** en el standby síncrono.

---

## 11. Referencias y documentación

- [Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)
- [Replication — Primary Server (synchronous_standby_names)](https://www.postgresql.org/docs/current/runtime-config-replication.html#RUNTIME-CONFIG-REPLICATION-PRIMARY)
- [Write Ahead Log — synchronous_commit](https://www.postgresql.org/docs/current/runtime-config-wal.html#GUC-SYNCHRONOUS-COMMIT)
- [Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)
- [pg_stat_replication](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)
- [Wait Events (SyncRep)](https://www.postgresql.org/docs/current/monitoring-stats.html#WAIT-EVENT-TABLE)
- [Oracle Data Guard Concepts and Administration — Data Guard Protection Modes](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/) (referencia comparativa)

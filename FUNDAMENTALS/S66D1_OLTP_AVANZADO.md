# Semana 66 · Día 1 — Arquitectura avanzada y sistemas distribuidos: OLTP avanzado

> **Etapa:** VI — Arquitectura, especialización y experiencia simulada
> **Módulo:** Mes 16 — Arquitectura avanzada y sistemas distribuidos
> **Tema:** Diseño y operación de sistemas OLTP de alto rendimiento: concurrencia, contención, transacciones, claves, colas, escalado y durabilidad en PostgreSQL y Oracle
> **Tecnologías:** PostgreSQL 15–18, Oracle Database 19c/23ai (algunas funciones dependen de la versión: secuencias escalables desde 18c, `MERGE` en PostgreSQL desde 15, UUID v7 nativo en PostgreSQL 18, *lock-free reservations* en 23ai).

---

## 1. Introducción

### 1.1 Definición

Un sistema **OLTP** (*Online Transaction Processing*) procesa un gran número de **transacciones cortas** y concurrentes que leen y modifican **pocas filas** cada una (altas de pedidos, pagos, reservas, movimientos de inventario), con requisitos estrictos de **latencia**, **consistencia** (ACID) y **disponibilidad**. El **OLTP avanzado** se ocupa de lo que ocurre cuando la carga crece: miles de transacciones por segundo, contención sobre los mismos datos, picos de concurrencia, requisitos de latencia en percentiles altos y escalado más allá de un servidor.

### 1.2 Propósito

- **Mantener latencias bajas y estables** (p99) bajo alta concurrencia.
- **Evitar cuellos de botella** de contención (filas calientes, bloques calientes, secuencias, índices).
- **Garantizar la corrección** (aislamiento, idempotencia, ausencia de anomalías) sin sacrificar el rendimiento.
- **Escalar** el sistema de forma predecible.

### 1.3 Importancia y contexto

La Etapa VI integra todo lo aprendido para asumir responsabilidades de **diseño y arquitectura**. Esta semana contrapone los dos grandes tipos de carga: **OLTP** (hoy) y **analítica** (OLAP, Data Warehouse, Data Marts y modelado dimensional, días 2–5). Se apoya en el rendimiento (S39), la replicación y HA (S44–S50) y la observabilidad (S60), y prepara los sistemas distribuidos (semana 67).

---

## 2. Fundamentos y conceptos

### 2.1 Características de una carga OLTP

| Característica | Valor típico |
|---|---|
| Duración de la transacción | Milisegundos |
| Filas por transacción | Pocas (acceso por clave o índice selectivo) |
| Proporción lectura/escritura | Mixta, con escrituras frecuentes |
| Concurrencia | Cientos o miles de sesiones activas |
| Modelo de datos | Normalizado (3FN) |
| Métricas clave | Transacciones/s, latencia p95/p99, tasa de errores y reintentos, esperas por bloqueos |
| Requisitos | ACID, alta disponibilidad, RPO bajo |

### 2.2 Concurrencia: MVCC en ambos motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Versiones antiguas de filas | **En la propia tabla** (tuplas muertas), limpiadas por **VACUUM** | En el **undo** (segmentos de rollback) |
| Lectores y escritores | No se bloquean entre sí | No se bloquean entre sí |
| Riesgo característico | *Bloat* y necesidad de vacuum; *wraparound* de XID | `ORA-01555` (snapshot too old) si el undo no retiene lo suficiente |
| Actualizaciones | Nueva versión de la fila (HOT si no cambia columna indexada y hay espacio en la página) | Modificación en el sitio + undo |
| Bloqueos de fila | En la cabecera de la tupla (+ multixact para bloqueos compartidos) | En el bloque (ITL, *Interested Transaction List*) |

### 2.3 Niveles de aislamiento

| Nivel | PostgreSQL | Oracle | Anomalías posibles |
|---|---|---|---|
| Read Committed (por defecto en ambos) | Instantánea por sentencia | Instantánea por sentencia | Lecturas no repetibles, fantasmas, *lost updates* si no se bloquea |
| Repeatable Read | Instantánea por transacción (error de serialización si hay conflicto de escritura) | — (Oracle no lo ofrece con ese nombre) | *Write skew* |
| Serializable | **SSI** (detección de dependencias, errores `40001` a reintentar) | Instantánea por transacción con error `ORA-08177` ante conflictos (no es serializable estricto: admite *write skew*) | PostgreSQL: ninguna; Oracle: *write skew* |

Elegir el nivel adecuado y **diseñar para los reintentos** (S53D3, S54D2) es parte del diseño OLTP.

### 2.4 Fuentes de contención

| Contención | Causa | Síntoma |
|---|---|---|
| **Fila caliente** | Muchas transacciones actualizan la misma fila (contador, saldo agregado, stock de un producto popular) | Esperas de bloqueo de fila (`Lock:transactionid` en PG; `enq: TX - row lock contention` en Oracle) |
| **Bloque/página caliente** | Inserciones concurrentes en el mismo bloque (índice sobre clave creciente: secuencia, marca de tiempo) | PG: esperas `LWLock:BufferContent`; Oracle: `buffer busy waits`, `enq: TX - index contention` |
| **Secuencias** | Generación de valores centralizada (sobre todo en RAC sin caché) | `enq: SQ`, esperas en la secuencia |
| **Bloqueos de objeto** | DDL o `LOCK TABLE` durante la carga | Colas de bloqueos (S55D4) |
| **Recursos internos** | WAL/redo (commits frecuentes), latches/LWLocks, conexiones | Esperas de `WALWrite`/`log file sync`, demasiados procesos |

---

## 3. Arquitectura

### 3.1 Arquitectura de referencia de un sistema OLTP

```text
 Clientes ──► Balanceador ──► Aplicaciones sin estado (N réplicas)
                                 │ pool de conexiones (pequeño por instancia) / PgBouncer / DRCP
                                 ▼
                            Primario (escrituras + lecturas que requieren consistencia)
                              │ replicación síncrona (HA, RPO 0) ──► standby en otra zona
                              │ replicación asíncrona ──► réplicas de lectura (consultas tolerantes al retraso)
                              ▼
                            Colas / eventos (outbox → CDC → otros sistemas)
                            Caché (Redis) para lecturas muy frecuentes y datos poco cambiantes
                            Analítica fuera del OLTP (réplica, CDC → DW, días 2–3)
```

| Principio | Motivo |
|---|---|
| **Pocas conexiones activas** al servidor (pool) | Cada conexión cuesta memoria y CPU; la contención crece con la concurrencia (S50D3) |
| **Transacciones cortas** | Menos tiempo con bloqueos, menos instantáneas largas (vacuum/undo) |
| **Nada analítico pesado en el primario** | Las consultas largas compiten por recursos y (en PG) retrasan la limpieza |
| **Lecturas en réplicas** solo si toleran retraso | Consistencia eventual |
| **Idempotencia** y **reintentos** | Fallos transitorios, failovers, errores de serialización |

### 3.2 Generación de claves

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| **Secuencia / IDENTITY** (`bigint`) | Compacta, ordenada, eficiente en índices | Índice "a la derecha" caliente con inserciones muy concurrentes; en sistemas distribuidos requiere coordinación |
| **UUID v4** (aleatorio) | Generación sin coordinación (también en la aplicación) | 16 bytes; inserciones aleatorias en el índice → divisiones de página, peor caché, más WAL |
| **UUID v7** (ordenado por tiempo) | Sin coordinación y casi ordenado (localidad en el índice) | 16 bytes; revela el instante de creación |
| **Secuencias con caché grande** (Oracle `CACHE 1000`, PostgreSQL `CACHE n` por sesión) | Menos contención | Huecos (y en PG, orden no global entre sesiones) |
| **Secuencias escalables** (Oracle 18c+, `SCALE`) | Prefijos por instancia/sesión que evitan la contención del índice en RAC | Valores más grandes, no consecutivos |
| **Índices de clave invertida** (Oracle, `REVERSE`) / particionado hash del índice | Reparten las inserciones de claves crecientes | Sin búsquedas por rango eficientes sobre la clave |

### 3.3 Patrones de diseño para la contención

| Problema | Patrón |
|---|---|
| Contador o saldo agregado muy actualizado | **Contadores repartidos** (N filas por clave, sumadas al leer) o acumulación en una tabla de movimientos y agregación asíncrona |
| Stock de un producto muy demandado | `UPDATE ... SET stock = stock - 1 WHERE id = $1 AND stock > 0` atómico (sin leer y luego escribir); en Oracle 23ai, **lock-free reservations** para columnas reservables |
| Colas de trabajo en tablas | `SELECT ... FOR UPDATE SKIP LOCKED` (ambos motores) |
| Actualizaciones perdidas (*lost update*) | **Bloqueo optimista** (columna de versión: `UPDATE ... WHERE id = $1 AND version = $2`) o pesimista (`SELECT ... FOR UPDATE`) |
| Interbloqueos | Orden consistente de acceso a filas/tablas; transacciones cortas; reintento |
| Inserciones masivas concurrentes en la misma tabla | Particionado hash, claves no monótonas (UUID v7 con particionado), `INITRANS`/`FREELISTS` adecuados en Oracle (ASSM), `fillfactor` |
| Doble procesamiento por reintentos | **Claves de idempotencia** con restricción única |
| Integración con otros sistemas sin transacciones distribuidas | Patrón **outbox** (evento en una tabla en la misma transacción + CDC/lector) |

---

## 4. Funcionamiento interno

### 4.1 Coste de una confirmación

1. Las modificaciones generan WAL/redo en memoria.
2. Al confirmar, el WAL/redo debe escribirse y **sincronizarse** (`fsync`) en el almacenamiento (y, con replicación síncrona, confirmarse en el standby).
3. La latencia del commit = latencia de `fsync` local + (si síncrona) ida y vuelta de red + escritura en el standby.

| Ajuste | Efecto |
|---|---|
| **Agrupación de commits** (*group commit*) | Ambos motores agrupan automáticamente los commits concurrentes en una escritura; PostgreSQL ofrece además `commit_delay`/`commit_siblings` |
| **Almacenamiento de baja latencia** para WAL/redo | Reduce la latencia de cada commit |
| **Lotes** en la aplicación (varias filas por transacción cuando la semántica lo permite) | Menos commits por fila |
| PostgreSQL `synchronous_commit = off` por transacción (datos no críticos) | Commit sin esperar el `fsync` (riesgo de perder las últimas transacciones confirmadas tras una caída, sin corrupción) |
| Oracle `COMMIT WRITE NOWAIT` / `BATCH` | Equivalente en Oracle |
| Tamaño adecuado de redo logs (Oracle) / `max_wal_size` (PG) | Evita checkpoints demasiado frecuentes |

### 4.2 Actualizaciones HOT en PostgreSQL

- Si una actualización **no modifica columnas indexadas** y la nueva versión **cabe en la misma página**, PostgreSQL hace una actualización **HOT** (*heap-only tuple*): no crea nuevas entradas en los índices.
- Reducir el `fillfactor` de tablas muy actualizadas (por ejemplo, 80–90) deja espacio libre en las páginas y aumenta la proporción de HOT (`pg_stat_user_tables.n_tup_hot_upd`).
- Evitar índices innecesarios sobre columnas que se actualizan a menudo.

### 4.3 Vacuum y undo bajo carga OLTP

| Motor | Riesgos | Medidas |
|---|---|---|
| PostgreSQL | Autovacuum insuficiente en tablas muy actualizadas → *bloat*, índices degradados; transacciones largas o slots que impiden limpiar | Ajustes de autovacuum por tabla (`autovacuum_vacuum_scale_factor` bajo, `cost_limit` alto), `idle_in_transaction_session_timeout`, vigilar `backend_xmin`, slots y réplicas con `hot_standby_feedback` |
| Oracle | Undo insuficiente → `ORA-01555`; transacciones muy largas que generan mucho undo | `UNDO_RETENTION` y tamaño del tablespace de undo adecuados; transacciones de tamaño razonable |

### 4.4 Particionado en OLTP

- El particionado en OLTP sirve sobre todo para **gestión** (purgar datos antiguos con `DROP/DETACH PARTITION` en lugar de `DELETE` masivo, mantenimiento por partición) y para **reducir contención** (particionado hash).
- Las consultas deben incluir la clave de partición para que el *pruning* funcione; las claves primarias y únicas deben incluir la clave de partición (PostgreSQL) o usarse índices globales (Oracle).
- Demasiadas particiones aumentan el coste de planificación y de bloqueo (PostgreSQL bloquea todas las particiones no podadas en la planificación).

---

## 5. Conceptos técnicos importantes

### 5.1 Diagnóstico de contención

| Motor | Herramientas |
|---|---|
| PostgreSQL | `pg_stat_activity` (`wait_event_type`/`wait_event`), `pg_locks` + `pg_blocking_pids()`, `pg_stat_statements` (tiempos, llamadas), `log_lock_waits`, `pg_stat_user_tables` (HOT, tuplas muertas), muestreo de esperas (extensiones como `pg_wait_sampling`) |
| Oracle | AWR/ASH (Diagnostics Pack): eventos de espera (`enq: TX - row lock contention`, `buffer busy waits`, `log file sync`), `V$SESSION` (`BLOCKING_SESSION`), `V$SEGMENT_STATISTICS` (objetos con más esperas), `V$LOCK` |
| Servicios cloud | Performance Insights / Database Insights (carga por esperas y SQL, S61D5) |

### 5.2 Pruebas de carga

- **pgbench** (PostgreSQL) con scripts personalizados que reproduzcan las transacciones reales; **Swingbench**/**HammerDB** (Oracle y PostgreSQL) para cargas tipo TPC-C.
- Medir percentiles de latencia, no solo medias; buscar el **punto de saturación** (más concurrencia ya no aumenta el rendimiento y dispara la latencia).
- Probar también fallos (failover durante la carga) y la recuperación de los clientes (S52D3).

### 5.3 Escalado de un sistema OLTP

| Estrategia | Alcance |
|---|---|
| **Vertical** (más CPU, memoria, almacenamiento más rápido) | Primera opción; límite físico/coste |
| **Optimización** (consultas, índices, modelo, pool, eliminar trabajo innecesario) | Normalmente el mayor retorno |
| **Réplicas de lectura** | Escala lecturas tolerantes al retraso |
| **Caché** | Lecturas muy repetidas |
| **Particionado funcional** (separar dominios en bases de datos distintas) | Reduce la carga por base de datos; complica las transacciones entre dominios |
| **RAC** (Oracle) | Escala escrituras en varios nodos sobre almacenamiento compartido (con atención a la contención entre nodos: servicios por partición de la carga, secuencias escalables) |
| **Sharding** (Citus, Oracle Sharding, a nivel de aplicación) | Escala escrituras horizontalmente; complejidad (semana 67) |

### 5.4 Durabilidad frente a latencia

| Configuración | RPO | Latencia de commit |
|---|---|---|
| Commit síncrono local, réplica asíncrona | Segundos (lag) ante pérdida del primario | Mínima |
| Replicación síncrona a otra zona | 0 | + ida y vuelta entre zonas (~1 ms) |
| Replicación síncrona a otra región | 0 | + decenas de ms: normalmente inaceptable para OLTP |
| Commit asíncrono (`synchronous_commit = off`) para datos no críticos | Pérdida de las últimas transacciones tras una caída | Muy baja |

La decisión se toma por tipo de dato y transacción (S51D1), no globalmente.

---

## 6. Ejemplos ilustrativos

### 6.1 Cola de trabajos con `SKIP LOCKED`

```sql
-- PostgreSQL y Oracle: varios trabajadores toman tareas distintas sin bloquearse entre sí
-- PostgreSQL
WITH tarea AS (
  SELECT id FROM cola_tareas
  WHERE  estado = 'PENDIENTE'
  ORDER  BY prioridad, id
  FOR UPDATE SKIP LOCKED
  LIMIT  10
)
UPDATE cola_tareas c SET estado = 'EN_CURSO', tomada_en = now(), trabajador = $1
FROM   tarea WHERE c.id = tarea.id
RETURNING c.id, c.payload;
```

```sql
-- Oracle: cursor con SKIP LOCKED; el límite se aplica al leer, no en la consulta
DECLARE
  CURSOR c_tareas IS
    SELECT id FROM cola_tareas
    WHERE  estado = 'PENDIENTE'
    ORDER  BY prioridad, id
    FOR UPDATE SKIP LOCKED;
  TYPE t_ids IS TABLE OF cola_tareas.id%TYPE;
  v_ids t_ids;
BEGIN
  OPEN c_tareas;
  FETCH c_tareas BULK COLLECT INTO v_ids LIMIT 10;
  FORALL i IN 1 .. v_ids.COUNT
    UPDATE cola_tareas SET estado = 'EN_CURSO', tomada_en = SYSTIMESTAMP WHERE id = v_ids(i);
  CLOSE c_tareas;
  COMMIT;
END;
/
```

**Qué representa:** el patrón estándar para colas en tablas: cada trabajador bloquea filas distintas y salta las bloqueadas por otros, sin esperas ni doble procesamiento. Requiere un índice que soporte el filtro y el orden (`(estado, prioridad, id)` o índice parcial `WHERE estado = 'PENDIENTE'` en PostgreSQL). En Oracle no se puede combinar `FETCH FIRST` con `FOR UPDATE` (restricción documentada en 19c): por eso se abre un cursor con `FOR UPDATE SKIP LOCKED` y se leen solo 10 filas. Tampoco sirve filtrar con `ROWNUM <= 10`: el límite se aplicaría antes de saltar las filas bloqueadas y un trabajador podría quedarse sin tareas aunque las hubiera.

### 6.2 Bloqueo optimista con columna de versión

```sql
-- Lectura
SELECT id, saldo, version FROM cuentas WHERE id = 42;          -- saldo 100, version 7

-- Escritura condicionada (la aplicación calcula el nuevo saldo)
UPDATE cuentas SET saldo = 80, version = version + 1
WHERE  id = 42 AND version = 7;
-- 1 fila → éxito; 0 filas → otro proceso modificó la fila: releer y reintentar
```

**Qué representa:** evita *lost updates* sin mantener bloqueos entre la lectura y la escritura (útil cuando entre ambas hay interacción con el usuario o con otros servicios). Para operaciones aritméticas simples, una actualización atómica (`SET saldo = saldo - 20 WHERE id = 42 AND saldo >= 20`) es aún mejor.

### 6.3 Idempotencia con clave única

```sql
CREATE TABLE pagos (
  id               bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  clave_idempotencia text NOT NULL UNIQUE,
  pedido_id        bigint NOT NULL,
  importe          numeric(12,2) NOT NULL,
  creado           timestamptz NOT NULL DEFAULT now()
);

-- PostgreSQL: un reintento de la misma petición no duplica el pago
INSERT INTO pagos (clave_idempotencia, pedido_id, importe)
VALUES ($1, $2, $3)
ON CONFLICT (clave_idempotencia) DO NOTHING
RETURNING id;
```

**Qué representa:** las peticiones que se reintentan (por un timeout o un failover) no generan operaciones duplicadas: la base de datos garantiza la unicidad. En Oracle se usa `MERGE` o se captura la violación de unicidad (`ORA-00001`).

### 6.4 Patrón outbox

```sql
BEGIN;
INSERT INTO pedidos (id, cliente_id, total, estado) VALUES (1001, 55, 120.00, 'CREADO');
INSERT INTO outbox (agregado, agregado_id, tipo_evento, payload)
VALUES ('pedido', 1001, 'PedidoCreado', '{"id":1001,"cliente":55,"total":120.00}');
COMMIT;
-- Un proceso (CDC con replicación lógica/Debezium, o un lector con SKIP LOCKED) publica los eventos de outbox
-- en el sistema de mensajería y los marca/elimina.
```

**Qué representa:** el pedido y su evento se registran en la **misma transacción**; la publicación a otros sistemas es asíncrona y fiable, sin transacciones distribuidas (base de muchas arquitecturas de microservicios y de la alimentación del DW, día 3).

### 6.5 Reducción de contención en índices crecientes (Oracle)

```sql
-- Secuencia escalable (18c+): prefijo por instancia y sesión → inserciones repartidas en el índice
CREATE SEQUENCE seq_pedidos START WITH 1 CACHE 1000 SCALE EXTEND;

-- Alternativa: índice de clave primaria particionado por hash
CREATE TABLE eventos (
  id      NUMBER NOT NULL,
  fecha   TIMESTAMP NOT NULL,
  datos   VARCHAR2(4000)
) INITRANS 8;
CREATE UNIQUE INDEX eventos_pk ON eventos (id) GLOBAL PARTITION BY HASH (id) PARTITIONS 16;
ALTER TABLE eventos ADD CONSTRAINT eventos_pk PRIMARY KEY (id) USING INDEX eventos_pk;
```

**Qué representa:** técnicas de Oracle para el "bloque caliente" en el extremo derecho del índice de una clave creciente con muchas inserciones concurrentes (especialmente en RAC): secuencias escalables o particionado hash del índice; `INITRANS` reserva entradas de transacción por bloque para reducir esperas de ITL. El particionado de índices puede requerir la opción Partitioning.

### 6.6 Prueba de carga con pgbench y transacción personalizada

```sql
-- pedido.sql (script de pgbench)
\set cliente random(1, 100000)
\set producto random_zipfian(1, 10000, 1.1)
BEGIN;
UPDATE productos SET stock = stock - 1 WHERE id = :producto AND stock > 0;
INSERT INTO pedidos (cliente_id, producto_id, creado) VALUES (:cliente, :producto, now());
COMMIT;
```

```bash
pgbench -h pg-erp -U bench -n -f pedido.sql -c 64 -j 8 -T 300 -P 10 --latency-limit=50 erp
# ... latency average = 4.8 ms, latency stddev = 9.1 ms
# ... number of transactions above the 50.0 ms latency limit: 1.2 %
```

**Qué representa:** una prueba que reproduce una transacción real con distribución sesgada (Zipf: unos pocos productos muy populares, como en la realidad), lo que hace aflorar la **contención de filas calientes** que una distribución uniforme ocultaría; se mide la latencia y el porcentaje de transacciones que superan el objetivo, a distintas concurrencias.

---

## 7. OLTP en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| MVCC | Versiones en la tabla + VACUUM | Undo |
| Serializable | SSI (verdadero serializable) | Instantánea (permite *write skew*) |
| Contención de índice creciente | Menos acusada (sin RAC), `fillfactor`, particionado hash, UUID v7 | `buffer busy waits`/`index contention`: secuencias escalables, índices invertidos, particionado hash, `INITRANS` |
| Escalado de escrituras | Vertical, particionado funcional, sharding (Citus) | Vertical, **RAC**, Oracle Sharding |
| Colas | `SKIP LOCKED`, extensiones (pgmq), LISTEN/NOTIFY | `SKIP LOCKED`, **Advanced Queuing / Transactional Event Queues** |
| Commit asíncrono | `synchronous_commit = off` | `COMMIT WRITE NOWAIT` |
| Diagnóstico | `pg_stat_activity`, `pg_locks`, `pg_stat_statements` | AWR/ASH (licencia), `V$SESSION`, `V$SEGMENT_STATISTICS` |

---

## 8. Enfoque profesional DBA

- **Diseñar para la concurrencia**: transacciones cortas, accesos por clave, orden consistente, reintentos, idempotencia.
- **Identificar y eliminar la contención**: filas y bloques calientes, secuencias, índices sobre claves crecientes.
- **Elegir aislamiento y patrones de bloqueo** (optimista/pesimista, `SKIP LOCKED`) según el caso.
- **Gestionar las conexiones** con pools pequeños y eficientes.
- **Proteger el OLTP** de la analítica (réplicas, CDC hacia el DW).
- **Ajustar commit, WAL/redo, vacuum/undo** a la carga.
- **Probar con cargas realistas** (distribuciones sesgadas, picos, fallos) y medir percentiles.
- **Escalar por etapas**: optimización → vertical → réplicas/caché → particionado funcional → RAC/sharding.

---

## 9. Consideraciones técnicas

- **El serializable de Oracle** no evita el *write skew*.
- **Los UUID aleatorios** degradan índices y caché en tablas grandes.
- **Las secuencias con caché** generan huecos; nunca depender de la ausencia de huecos.
- **Las transacciones largas** perjudican vacuum (PG) y el undo (Oracle).
- **El commit asíncrono** acepta pérdida de datos recientes ante caídas.
- **La replicación síncrona** añade latencia a cada commit.
- **Las funciones** (secuencias escalables, *lock-free reservations*, UUID v7) dependen de la versión.

---

## 10. Resumen conceptual

- **OLTP**: transacciones cortas y concurrentes sobre pocas filas, con requisitos de latencia, consistencia y disponibilidad.
- **MVCC**: PostgreSQL (versiones en tabla + vacuum) frente a Oracle (undo); **aislamiento** y reintentos (SSI en PG, `ORA-08177` en Oracle).
- **Contención**: filas calientes, bloques/índices calientes, secuencias, WAL/redo, conexiones; patrones: **atomicidad en SQL**, **bloqueo optimista**, **`SKIP LOCKED`**, **contadores repartidos**, **idempotencia**, **outbox**, claves adecuadas (secuencias con caché/escalables, UUID v7, particionado hash).
- **Rendimiento**: coste del commit (group commit, almacenamiento del WAL, lotes), HOT y `fillfactor`, vacuum/undo, particionado para gestión.
- **Escalado** por etapas y **pruebas de carga** realistas.

---

## 11. Referencias y documentación

- [PostgreSQL — Concurrency Control (MVCC, isolation)](https://www.postgresql.org/docs/current/mvcc.html)
- [PostgreSQL — Explicit Locking (SKIP LOCKED, advisory locks)](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL — pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [Oracle Database Concepts 19c — Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database SQL Language Reference — CREATE SEQUENCE (SCALE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-SEQUENCE.html)
- [Oracle Database 23ai — Lock-Free Reservations](https://docs.oracle.com/en/database/oracle/oracle-database/23/adfns/)
- [Oracle Database Performance Tuning Guide 19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- Kleppmann, M. *Designing Data-Intensive Applications* (O'Reilly), capítulos 7 (transacciones) y 11 (flujos de datos)

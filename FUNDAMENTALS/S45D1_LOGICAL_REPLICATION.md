# Semana 45 · Día 1 — Replicación y alta disponibilidad: Logical replication

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Logical replication (replicación lógica)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **replicación lógica** es el mecanismo nativo de PostgreSQL (desde la versión 10) que replica **cambios a nivel de fila** (`INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`) de tablas seleccionadas desde un servidor **publicador** (*publisher*) hacia uno o varios servidores **suscriptores** (*subscribers*). En lugar de copiar bloques físicos, el publicador **decodifica** su WAL en operaciones lógicas y el suscriptor las **vuelve a ejecutar** sobre sus propias tablas.

Se basa en un modelo de **publicaciones** (qué se publica, día 2) y **suscripciones** (quién lo recibe, día 3).

### 1.2 Propósito

- **Replicar solo parte** de los datos: algunas tablas, algunas filas, algunas columnas.
- Replicar **entre versiones mayores** distintas: actualizaciones con mínimo tiempo de inactividad.
- Replicar entre **plataformas** o arquitecturas distintas.
- **Consolidar** datos de varias bases de datos en una (por ejemplo, un almacén de informes).
- **Distribuir** datos a sistemas diferentes (microservicios, réplicas regionales parciales).
- Alimentar sistemas externos mediante **captura de cambios** (*Change Data Capture*, CDC).
- Mantener un destino **escribible**, con tablas, índices o datos propios además de los replicados.

### 1.3 Importancia y contexto

La semana 44 trató la replicación física, que copia el clúster completo y es la base de la alta disponibilidad. La replicación lógica resuelve **otros problemas**: selectividad, independencia de versión y flexibilidad del destino. A cambio, tiene limitaciones importantes (no replica DDL, no replica secuencias, puede generar conflictos) que el DBA debe conocer y gestionar.

---

## 2. Fundamentos y conceptos

### 2.1 Física frente a lógica

| Aspecto | Replicación física | Replicación lógica |
|---|---|---|
| Unidad replicada | Bloques (WAL físico) | Filas (cambios decodificados) |
| Alcance | Clúster completo | Tablas, filas y columnas seleccionadas |
| Versiones | Misma versión mayor | Puede ser entre versiones mayores distintas |
| Destino | Solo lectura, copia idéntica | Base de datos independiente, escribible |
| DDL | Replicado (forma parte del WAL) | **No** replicado |
| Secuencias | Replicadas | **No** replicadas (hasta las versiones estudiadas) |
| Índices en el destino | Idénticos al origen | Pueden ser distintos |
| Uso principal | Alta disponibilidad, DR | Integración, migración, actualización, distribución selectiva |
| Coste en el origen | Bajo (envío de WAL) | Mayor (decodificación de WAL, `wal_level = logical`) |

### 2.2 Decodificación lógica

La **decodificación lógica** (*logical decoding*) es la capacidad del servidor de leer su WAL físico y **reconstruir** a partir de él las operaciones lógicas realizadas sobre las tablas:

1. El WAL contiene cambios en bloques, con información suficiente (gracias a `wal_level = logical`) para identificar qué filas cambiaron.
2. Un proceso **walsender lógico** lee el WAL, consulta el **catálogo** del sistema (para saber qué tabla y columnas corresponden a cada cambio, tal como eran en ese momento) y agrupa los cambios por **transacción**.
3. Un **plugin de salida** (*output plugin*) convierte los cambios en un formato concreto.
4. Los cambios de cada transacción se envían **en orden de commit** y solo si la transacción se confirma (las abortadas se descartan).

El plugin usado por la replicación lógica nativa es **`pgoutput`**. Otros plugins (por ejemplo, `test_decoding` incluido como ejemplo, o `wal2json` de terceros) se usan para CDC.

### 2.3 Componentes conceptuales

| Componente | Dónde | Función |
|---|---|---|
| **Publicación** (*publication*) | Publicador | Conjunto de tablas (y filas/columnas) cuyos cambios se publican |
| **Suscripción** (*subscription*) | Suscriptor | Conexión con un publicador y lista de publicaciones a recibir |
| **Slot lógico** | Publicador | Guarda la posición de cada suscripción en el WAL y retiene el WAL y el catálogo necesarios (S44D3) |
| **Origen de replicación** (*replication origin*) | Suscriptor | Registra hasta dónde ha aplicado el suscriptor y marca los cambios aplicados como provenientes del publicador |
| **Identidad de réplica** (*replica identity*) | Tabla en el publicador | Columnas que identifican una fila para replicar `UPDATE` y `DELETE` |

### 2.4 Modelo transaccional

- Las transacciones se aplican en el suscriptor **en el mismo orden de commit** que en el publicador, preservando la consistencia transaccional **por suscripción**.
- Por defecto, una transacción se envía **cuando se confirma** en el publicador. Las transacciones muy grandes pueden **enviarse en streaming** mientras están en curso (`streaming = on`, PG 14+) y aplicarse en paralelo (`streaming = parallel`, PG 16+), para reducir el retraso y el uso de disco en el publicador.

---

## 3. Arquitectura y componentes

### 3.1 Esquema general

```text
┌──────────────────────── PUBLICADOR (db_origen) ─────────────────────────┐
│ Backends ──► WAL (wal_level = logical)                                   │
│                    │                                                     │
│     walsender lógico ── decodificación ── pgoutput ── filtra por         │
│     (uno por suscripción)   (catálogo histórico)        publicación      │
│                    │                                                     │
│     Slot lógico "sub_ventas" (restart_lsn, confirmed_flush_lsn,          │
│                               catalog_xmin)                              │
└────────────────────┼────────────────────────────────────────────────────┘
                     │ conexión de replicación (protocolo lógico)
┌────────────────────┼──────────────── SUSCRIPTOR (db_destino) ───────────┐
│     apply worker (uno por suscripción)                                   │
│        └── aplica INSERT/UPDATE/DELETE/TRUNCATE en tablas locales       │
│     tablesync workers (temporales, sincronización inicial por tabla)    │
│     parallel apply workers (PG 16+, transacciones grandes en streaming) │
│     Origen de replicación: progreso aplicado                            │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Procesos

| Proceso | Servidor | Función |
|---|---|---|
| **walsender lógico** | Publicador | Decodifica el WAL y envía los cambios de las publicaciones de su suscripción |
| **logical replication launcher** | Suscriptor | Arranca los apply workers de las suscripciones habilitadas |
| **apply worker** | Suscriptor | Recibe los cambios y los aplica; uno por suscripción |
| **tablesync worker** | Suscriptor | Copia los datos iniciales de una tabla y la pone al día; temporales |
| **parallel apply worker** (PG 16+) | Suscriptor | Aplica en paralelo transacciones grandes recibidas en streaming |

### 3.3 Parámetros principales

| Parámetro | Servidor | Función |
|---|---|---|
| **`wal_level = logical`** | Publicador | Registra en el WAL la información necesaria para decodificar (requiere reinicio) |
| `max_replication_slots` | Publicador | Un slot por suscripción (más los temporales de la sincronización inicial) |
| `max_wal_senders` | Publicador | Un walsender por suscripción (más los de sincronización inicial) |
| `max_slot_wal_keep_size` | Publicador | Límite de retención de WAL por slot |
| `logical_decoding_work_mem` | Publicador | Memoria de decodificación antes de volcar a disco o enviar en streaming |
| `max_logical_replication_workers` | Suscriptor | Workers de replicación lógica (apply, tablesync, parallel apply) |
| `max_sync_workers_per_subscription` | Suscriptor | Tablas sincronizadas en paralelo por suscripción |
| `max_parallel_apply_workers_per_subscription` (PG 16+) | Suscriptor | Workers de aplicación paralela |
| `max_worker_processes` | Suscriptor | Límite global de procesos de fondo (debe cubrir los anteriores) |

### 3.4 Requisitos de las tablas

- La tabla debe existir en el suscriptor con el **mismo nombre** (esquema y tabla) y las columnas replicadas con los **mismos nombres**. Los tipos pueden diferir si el valor se puede convertir (los datos se transfieren en formato texto salvo `binary = true`).
- El suscriptor puede tener **columnas adicionales** (que tomarán su valor por defecto o `NULL`); no puede **faltarle** una columna publicada.
- Para replicar `UPDATE` y `DELETE`, la tabla del publicador necesita una **identidad de réplica** válida (normalmente la clave primaria). Sin ella, esas operaciones **fallan en el publicador** si la tabla está en una publicación que las publica (día 2).

---

## 4. Funcionamiento interno

### 4.1 Ciclo de vida

1. **Configurar el publicador:** `wal_level = logical` (reinicio), parámetros de slots y walsenders, `pg_hba.conf`.
2. **Crear el esquema** en el suscriptor (la replicación lógica no crea tablas): normalmente con `pg_dump --schema-only`.
3. **Crear la publicación** en el publicador.
4. **Crear la suscripción** en el suscriptor. Por defecto:
   - Se conecta al publicador y **crea un slot lógico** con el nombre de la suscripción.
   - Arranca el **apply worker**.
   - Para cada tabla, un **tablesync worker** copia los datos existentes (sincronización inicial, día 4).
5. **Replicación continua:** el apply worker recibe y aplica los cambios de las transacciones confirmadas en el publicador.
6. **Confirmación de progreso:** el suscriptor informa de lo aplicado; el publicador avanza `confirmed_flush_lsn` del slot y libera WAL.

### 4.2 Qué se envía por cada cambio

| Operación | Información enviada |
|---|---|
| `INSERT` | Todos los valores de la fila (o de las columnas publicadas) |
| `UPDATE` | Valores nuevos + valores de la **identidad de réplica** de la fila antigua (si la clave cambió o con `REPLICA IDENTITY FULL`) |
| `DELETE` | Valores de la identidad de réplica de la fila borrada |
| `TRUNCATE` (PG 11+) | Las tablas truncadas |

El suscriptor localiza la fila a actualizar o borrar mediante la identidad de réplica: usando un índice adecuado (clave primaria o índice único de la identidad), o con `REPLICA IDENTITY FULL` mediante una búsqueda que, sin índices utilizables, recorre la tabla (PG 16 permite usar otros índices B-tree en el suscriptor para estas búsquedas).

### 4.3 Aplicación en el suscriptor

- El apply worker ejecuta los cambios como el **propietario de la suscripción** (o del propietario de la tabla, según `run_as_owner`, PG 16+).
- Por defecto, se ejecuta con **`session_replication_role = replica`**: los **triggers** ordinarios y las reglas **no se disparan**, salvo los configurados con `ENABLE REPLICA TRIGGER` o `ENABLE ALWAYS TRIGGER`. Las restricciones (`CHECK`, `NOT NULL`, únicas, claves foráneas) **sí** se comprueban (las claves foráneas se implementan con triggers internos que no se disparan en modo réplica, por lo que **no** se validan en los cambios aplicados).
- Si un cambio falla (por ejemplo, violación de clave única), el apply worker se **detiene con error** y reintenta periódicamente: la replicación queda bloqueada hasta resolverlo (día 5).

### 4.4 Relación con la replicación física

- Un clúster puede ser a la vez primario físico y publicador lógico.
- Desde **PG 16**, se puede hacer decodificación lógica **en un standby** (publicar desde una réplica física).
- Desde **PG 17**:
  - Los slots lógicos pueden **sincronizarse a standbys** físicos para sobrevivir a un failover (`failover = true`, `sync_replication_slots`, S44D3).
  - **`pg_createsubscriber`** convierte una réplica física en un suscriptor lógico, evitando la copia inicial de datos.
  - `pg_upgrade` **conserva los slots lógicos** y las suscripciones al actualizar el publicador o el suscriptor (con condiciones).

---

## 5. Conceptos técnicos importantes

### 5.1 Casos de uso y adecuación

| Caso | ¿Replicación lógica? | Notas |
|---|---|---|
| Alta disponibilidad de todo el clúster | No (física) | No replica DDL ni secuencias; failover complejo |
| Actualización a una versión mayor con mínima parada | **Sí** | Caso estrella |
| Réplica de informes con solo algunas tablas | **Sí** | Con índices propios en el destino |
| Consolidar varias bases de datos en una | **Sí** | Varias suscripciones en el mismo suscriptor |
| Enviar cambios a Kafka/otros sistemas | Decodificación lógica con plugins/herramientas CDC | No con suscripciones nativas |
| Multimaestro (escritura en ambos lados) | Con mucha cautela | Sin resolución automática de conflictos completa; requiere particionar las escrituras |

### 5.2 Limitaciones principales

| Limitación | Consecuencia |
|---|---|
| **No replica DDL** | El esquema debe mantenerse manualmente en ambos lados (día 4) |
| **No replica secuencias** | Hay que sincronizar sus valores antes de un cambio de rol |
| **No replica large objects** (`pg_largeobject`) | Usar `bytea` o mecanismos alternativos |
| **No replica vistas, vistas materializadas ni tablas foráneas** | Solo tablas (incluidas particionadas) |
| **Necesita identidad de réplica** para UPDATE/DELETE | Tablas sin clave primaria requieren `REPLICA IDENTITY FULL` o un índice único |
| **Coste en el publicador** | Decodificación, más WAL (`wal_level = logical`), slots que retienen WAL y catálogo |
| **Retraso con transacciones muy grandes** | Mitigable con `streaming` |
| **Conflictos** en el suscriptor | Detienen la replicación (día 5) |

### 5.3 Riesgos operativos

- **Slots lógicos inactivos:** si un suscriptor deja de funcionar, su slot retiene WAL **y** `catalog_xmin` en el publicador (bloat del catálogo, riesgo de llenar `pg_wal`). Es el mismo riesgo estudiado en S44D3, agravado.
- **Failover del publicador:** antes de PG 17, tras promover un standby del publicador, las suscripciones no podían continuar (el slot no existía en el nuevo primario) y había que resincronizar.
- **Errores que bloquean:** un conflicto detiene toda la suscripción hasta resolverse.

### 5.4 Supervisión

| Vista | Servidor | Información |
|---|---|---|
| `pg_publication`, `pg_publication_tables` | Publicador | Publicaciones y tablas publicadas |
| `pg_replication_slots` | Publicador | Slots lógicos, `confirmed_flush_lsn`, `catalog_xmin`, retención |
| `pg_stat_replication` | Publicador | Walsenders lógicos y su retraso |
| `pg_stat_replication_slots` (PG 14+) | Publicador | Datos volcados a disco y enviados en streaming por slot |
| `pg_subscription`, `pg_subscription_rel` | Suscriptor | Suscripciones y estado de sincronización por tabla |
| `pg_stat_subscription` | Suscriptor | Workers, últimas posiciones recibidas y confirmadas |
| `pg_stat_subscription_stats` (PG 15+) | Suscriptor | Errores de aplicación y sincronización (y conflictos por tipo en PG 18) |
| `pg_replication_origin_status` | Suscriptor | Progreso de aplicación por origen |

---

## 6. Ejemplos ilustrativos

### 6.1 Configuración del publicador

```ini
# postgresql.conf del publicador
wal_level               = logical
max_replication_slots   = 20
max_wal_senders         = 20
max_slot_wal_keep_size  = 100GB
```

```sql
CREATE ROLE repl_logica WITH LOGIN REPLICATION PASSWORD '********';
GRANT USAGE ON SCHEMA ventas TO repl_logica;
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO repl_logica;
```

```text
# pg_hba.conf del publicador: la replicación lógica se conecta a una base de datos concreta
hostssl  erp  repl_logica  10.0.3.30/32  scram-sha-256
```

**Qué representa:** el publicador registra información lógica en el WAL; el rol usado por la suscripción necesita el atributo `REPLICATION` y permiso de lectura (`SELECT`) sobre las tablas para la copia inicial. A diferencia de la replicación física, la entrada de `pg_hba.conf` indica la **base de datos** (`erp`), no la palabra clave `replication`.

### 6.2 Publicación y suscripción mínimas

```sql
-- Publicador (base de datos erp)
CREATE PUBLICATION pub_ventas FOR TABLE ventas.clientes, ventas.pedidos;
```

```sql
-- Suscriptor (base de datos informes, con las tablas ya creadas)
CREATE SUBSCRIPTION sub_ventas
  CONNECTION 'host=10.0.3.20 dbname=erp user=repl_logica sslmode=verify-full'
  PUBLICATION pub_ventas;
```

**Qué representa:** el suscriptor crea un slot `sub_ventas` en el publicador, copia los datos existentes de las dos tablas y empieza a aplicar los cambios.

### 6.3 Estado de la replicación

```sql
-- Suscriptor
SELECT subname, pid, relid::regclass AS tabla_sync, received_lsn, latest_end_lsn, latest_end_time
FROM   pg_stat_subscription;
```

```sql
-- Publicador
SELECT slot_name, plugin, active, confirmed_flush_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS retraso
FROM   pg_replication_slots
WHERE  slot_type = 'logical';
```

**Qué representa:** en el suscriptor, el apply worker (`tabla_sync` nulo) y los workers de sincronización inicial (con su tabla); en el publicador, cuánto WAL queda pendiente de confirmar por la suscripción.

### 6.4 Observar la decodificación lógica con `test_decoding`

```sql
-- En el publicador (entorno de pruebas): slot con el plugin de ejemplo
SELECT pg_create_logical_replication_slot('prueba_decoding', 'test_decoding');

INSERT INTO ventas.clientes (id, nombre) VALUES (9001, 'Cliente demo');
UPDATE ventas.clientes SET nombre = 'Cliente demo 2' WHERE id = 9001;

SELECT lsn, xid, data FROM pg_logical_slot_get_changes('prueba_decoding', NULL, NULL);
```

```text
    lsn     |  xid   |                                   data
------------+--------+--------------------------------------------------------------------------
 B/8A0012F8 | 912001 | BEGIN 912001
 B/8A0013A0 | 912001 | table ventas.clientes: INSERT: id[integer]:9001 nombre[text]:'Cliente demo'
 B/8A001460 | 912001 | COMMIT 912001
 B/8A0014D8 | 912002 | BEGIN 912002
 B/8A001520 | 912002 | table ventas.clientes: UPDATE: id[integer]:9001 nombre[text]:'Cliente demo 2'
 B/8A0015A0 | 912002 | COMMIT 912002
```

```sql
SELECT pg_drop_replication_slot('prueba_decoding');   -- imprescindible: no dejar slots huérfanos
```

**Qué representa:** lo que la decodificación lógica extrae del WAL: transacciones con sus cambios a nivel de fila. `pgoutput` produce lo mismo en un formato binario para las suscripciones. Ejemplo didáctico: el slot debe eliminarse al terminar.

### 6.5 Actualización de versión mayor (esquema general)

```text
1. Nuevo clúster PostgreSQL 18 (suscriptor) con el esquema copiado (pg_dump --schema-only).
2. Publicación FOR ALL TABLES en el clúster 16 (publicador).
3. Suscripción en el clúster 18: copia inicial + replicación continua.
4. Esperar a que el retraso sea mínimo; validar datos.
5. Ventana de corte: detener escrituras en el 16, esperar a retraso 0,
   sincronizar secuencias, redirigir la aplicación al 18.
6. Eliminar la suscripción (y su slot en el publicador).
```

**Qué representa:** el caso de uso más habitual de la replicación lógica: la parada se reduce a la ventana de corte del paso 5 (minutos), frente a las horas de un `pg_dump`/restauración o la parada de `pg_upgrade` en clústeres grandes. Se desarrolla en el día 4.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL replicación lógica | Oracle |
|---|---|---|
| Tecnología nativa | Publicaciones/suscripciones (incluida) | **GoldenGate** (producto con licencia propia); históricamente Streams (desaprobado y desupportado) |
| Lectura de cambios | Decodificación lógica del WAL | Captura (*Extract*) del redo, también mediante LogMiner/XStream |
| Selectividad | Tablas, filas, columnas | Tablas, filas, columnas, transformaciones |
| DDL | No replicado | GoldenGate puede replicar DDL |
| Bidireccional / conflictos | Limitado (`origin = none`, detección de conflictos en PG 18) | GoldenGate con detección y resolución de conflictos configurable |
| Heterogéneo (otros SGBD) | Mediante herramientas CDC sobre decodificación lógica | GoldenGate soporta múltiples motores |
| Logical standby | No existe como tal | Data Guard Logical Standby (SQL Apply) |

---

## 8. Enfoque profesional DBA

- **Elegir la replicación lógica por sus fortalezas** (selectividad, independencia de versión, destino escribible), no como sustituto de la física para HA.
- **Planificar `wal_level = logical`** con antelación (reinicio) y evaluar su coste en volumen de WAL.
- **Garantizar identidades de réplica** adecuadas en todas las tablas publicadas.
- **Gestionar el esquema** de forma coordinada en ambos lados (día 4).
- **Vigilar los slots lógicos**: un suscriptor caído pone en riesgo al publicador; usar `max_slot_wal_keep_size`.
- **Supervisar errores de aplicación** y tenerlos en las alertas: un conflicto detiene la replicación.
- **Proteger** las conexiones (SSL) y usar roles con los permisos mínimos.
- **Documentar** cada flujo de replicación lógica: publicador, suscriptor, publicaciones, responsable y procedimiento de retirada.
- **Probar** el procedimiento completo (en especial, actualizaciones de versión) antes de aplicarlo en producción.

---

## 9. Consideraciones técnicas

- **`wal_level = logical`** requiere reinicio y aumenta algo el volumen de WAL.
- **No replica DDL, secuencias ni large objects.**
- **UPDATE/DELETE** requieren identidad de réplica; si falta, fallan en el publicador.
- **Triggers** del suscriptor no se disparan por defecto; las **claves foráneas** no se validan en los cambios aplicados.
- **Un error detiene la suscripción** completa.
- **Slots lógicos** retienen WAL y catálogo: bloat y riesgo de disco lleno.
- **Failover del publicador** sin sincronización de slots (PG 17+) obliga a resincronizar.
- **Muchas novedades dependen de la versión** (streaming PG 14, filtros de filas y columnas PG 15, aplicación paralela y `origin` PG 16, failover de slots y `pg_createsubscriber` PG 17, detección de conflictos PG 18); publicador y suscriptor pueden ser de versiones distintas, y la funcionalidad disponible depende de ambos.

---

## 10. Resumen conceptual

- La **replicación lógica** replica **cambios de filas** de tablas seleccionadas desde un **publicador** a **suscriptores**, decodificando el WAL (`wal_level = logical`, plugin `pgoutput`).
- Se organiza en **publicaciones** (qué) y **suscripciones** (quién), con un **slot lógico** por suscripción en el publicador.
- Procesos: **walsender lógico** (publicador), **apply worker**, **tablesync workers** y **parallel apply workers** (suscriptor).
- Permite replicar **entre versiones mayores**, de forma **selectiva**, hacia destinos **escribibles**.
- Limitaciones: **sin DDL**, **sin secuencias**, **sin large objects**, necesidad de **identidad de réplica**, posibles **conflictos** que detienen la replicación.
- Casos de uso típicos: **actualizaciones de versión**, réplicas de informes parciales, consolidación, CDC.

---

## 11. Referencias y documentación

- [Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [Logical Replication — Architecture](https://www.postgresql.org/docs/current/logical-replication-architecture.html)
- [Logical Replication — Restrictions](https://www.postgresql.org/docs/current/logical-replication-restrictions.html)
- [Logical Replication — Configuration Settings](https://www.postgresql.org/docs/current/logical-replication-config.html)
- [Logical Decoding](https://www.postgresql.org/docs/current/logicaldecoding.html)
- [test_decoding](https://www.postgresql.org/docs/current/test-decoding.html)
- [pg_createsubscriber (PG 17+)](https://www.postgresql.org/docs/current/app-pgcreatesubscriber.html)
- [Logical Replication Failover (PG 17+)](https://www.postgresql.org/docs/current/logical-replication-failover.html)
- [Oracle GoldenGate Documentation](https://docs.oracle.com/en/middleware/goldengate/) (referencia comparativa)

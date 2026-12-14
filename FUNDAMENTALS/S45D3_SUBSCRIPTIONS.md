# Semana 45 · Día 3 — Replicación y alta disponibilidad: Subscriptions

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Subscriptions (suscripciones)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Una **suscripción** (*subscription*) es el objeto del lado **suscriptor** de la replicación lógica. Define **a qué publicador** conectarse (cadena de conexión), **qué publicaciones** recibir y **cómo** recibir y aplicar los cambios. Se crea en una base de datos del suscriptor con `CREATE SUBSCRIPTION`.

### 1.2 Propósito

- Establecer y mantener la conexión de replicación lógica con el publicador.
- Realizar la **sincronización inicial** de los datos existentes.
- **Aplicar** de forma continua los cambios publicados, en orden transaccional.
- Registrar el **progreso** para poder continuar tras reinicios o desconexiones.

### 1.3 Importancia y contexto

El día 2 trató el lado del origen. La suscripción es donde ocurre el trabajo de **aplicación**, donde aparecen los **errores** y **conflictos** (día 5) y donde se gestiona el ciclo de vida del flujo (alta, pausa, refresco, retirada). Una suscripción mal gestionada (por ejemplo, eliminada sin limpiar su slot) puede poner en riesgo al publicador.

---

## 2. Fundamentos y conceptos

### 2.1 Elementos de una suscripción

| Elemento | Descripción |
|---|---|
| **Nombre** | Identifica la suscripción; por defecto también es el nombre del **slot** en el publicador |
| **Conexión** (`CONNECTION`) | Cadena libpq al publicador: host, base de datos, usuario, SSL... |
| **Publicaciones** (`PUBLICATION`) | Una o varias publicaciones del publicador |
| **Slot lógico** | Creado en el publicador (por defecto, al crear la suscripción) |
| **Origen de replicación** | Creado en el suscriptor (`pg_<oid>`) para registrar el progreso |
| **Propietario** | Rol del suscriptor que posee la suscripción; los cambios se aplican con sus privilegios (o los del propietario de la tabla, según `run_as_owner`) |

### 2.2 Opciones de `CREATE SUBSCRIPTION ... WITH (...)`

| Opción | Por defecto | Función |
|---|---|---|
| `connect` | `true` | Si es `false`, no se conecta al publicador al crearse (no crea slot ni copia datos); útil para preparar sin red |
| `create_slot` | `true` | Crear el slot lógico en el publicador |
| `slot_name` | nombre de la suscripción | Nombre del slot; `NONE` para desvincular |
| `enabled` | `true` | Empezar a replicar inmediatamente |
| **`copy_data`** | `true` | Copiar los datos existentes (sincronización inicial); `false` si el suscriptor ya tiene los datos |
| `synchronous_commit` | `off` | Valor de `synchronous_commit` para el apply worker (afecta a la durabilidad de lo aplicado, no a la del publicador) |
| `binary` | `false` | Transferir los datos en formato binario (más eficiente; requiere tipos compatibles) |
| **`streaming`** | `off` (hasta PG 17); `parallel` desde PG 18 | Recibir transacciones grandes en curso: `on` (se escriben a archivos y se aplican al confirmarse) o `parallel` (PG 16+, aplicadas por parallel apply workers) |
| `two_phase` | `false` | Replicar transacciones preparadas (`PREPARE TRANSACTION`) (PG 15+) |
| **`disable_on_error`** | `false` | Deshabilitar la suscripción ante un error en lugar de reintentar indefinidamente (PG 15+) |
| **`origin`** | `any` | `none` para recibir solo cambios originados en el publicador, no los que este recibió a su vez por replicación (PG 16+, evita bucles en topologías bidireccionales) |
| `password_required` | `true` | Exigir contraseña en la conexión si el propietario no es superusuario (PG 16+) |
| `run_as_owner` | `false` | Aplicar como el propietario de la suscripción en lugar de cambiar al propietario de cada tabla (PG 16+) |
| **`failover`** | `false` | Crear el slot con capacidad de sincronizarse a standbys del publicador (PG 17+) |

(Los valores por defecto pueden variar entre versiones; consultar la documentación de la versión en uso.)

### 2.3 Estados de sincronización por tabla

Cada tabla de la suscripción tiene un estado en **`pg_subscription_rel.srsubstate`**:

| Estado | Significado |
|---|---|
| `i` | *initialize*: pendiente de sincronizar |
| `d` | *data copy*: copiando datos |
| `f` | *finished table copy*: copia terminada (PG 15+) |
| `s` | *synchronized*: sincronizada, esperando que el apply worker la alcance |
| `r` | *ready*: replicación normal |

Una suscripción está completamente operativa cuando todas sus tablas están en `r`.

---

## 3. Arquitectura y componentes

### 3.1 Workers

| Worker | Cuántos | Función |
|---|---|---|
| **Apply worker** | Uno por suscripción habilitada | Recibe el flujo de cambios y los aplica |
| **Tablesync worker** | Hasta `max_sync_workers_per_subscription` simultáneos | Sincronización inicial de una tabla cada uno |
| **Parallel apply worker** (PG 16+) | Hasta `max_parallel_apply_workers_per_subscription` | Aplicar transacciones grandes en streaming en paralelo |

Todos cuentan para `max_logical_replication_workers` y `max_worker_processes`. Un suscriptor con muchas suscripciones o tablas necesita valores suficientes; si no hay workers disponibles, las sincronizaciones esperan.

### 3.2 Sincronización inicial paso a paso

1. Al crear (o refrescar) la suscripción, las tablas quedan en estado `i`.
2. Un **tablesync worker** para cada tabla (hasta el límite):
   a. Se conecta al publicador y crea un **slot temporal** de sincronización, que exporta un **snapshot** consistente.
   b. Ejecuta **`COPY`** de la tabla en ese snapshot (aplicando filtros de filas y columnas de la publicación).
   c. Marca la tabla como copiada.
   d. **Aplica los cambios** de esa tabla producidos desde su snapshot hasta alcanzar la posición del apply worker.
3. El apply worker y el tablesync worker coordinan el paso al estado `r`: a partir de ahí, el apply worker aplica los cambios de esa tabla.
4. Se elimina el slot temporal de sincronización.

Consecuencias:

- La sincronización inicial de tablas grandes puede tardar horas; durante ese tiempo, el publicador **retiene WAL** para el slot principal y los temporales.
- Cada tabla se copia en **su propio snapshot**: hasta que todas están en `r`, el suscriptor no es transaccionalmente consistente entre tablas.

### 3.3 Aplicación de cambios

- El apply worker recibe transacciones completas (o en streaming) y las aplica **en orden de commit**.
- Inserta, actualiza o borra localizando filas mediante la identidad de réplica (día 2).
- Tras aplicar, avanza el **origen de replicación** local y comunica al publicador la posición confirmada, para que este libere WAL del slot.
- Ejecuta con `session_replication_role = replica` (triggers normales no se disparan, salvo `ENABLE REPLICA`/`ALWAYS`).

### 3.4 Seguridad y propietarios

- Crear suscripciones requiere ser **superusuario** o (PG 16+) miembro del rol predefinido **`pg_create_subscription`** con privilegio `CREATE` en la base de datos.
- Los cambios se aplican con los privilegios del **propietario de la suscripción**, que debe poder escribir en las tablas destino; por defecto (PG 16+), el apply worker cambia al **propietario de cada tabla** al aplicar, para que un propietario de tabla no pueda escalar privilegios mediante triggers (`run_as_owner = false`).
- La contraseña de la cadena de conexión se guarda en el catálogo (`pg_subscription.subconninfo`), visible solo para superusuarios; es preferible usar `.pgpass` en el servidor suscriptor o certificados.

---

## 4. Funcionamiento interno: ciclo de vida

### 4.1 Operaciones sobre suscripciones

| Operación | Sintaxis | Efecto |
|---|---|---|
| Crear | `CREATE SUBSCRIPTION ...` | Slot en el publicador + sincronización inicial + replicación |
| Deshabilitar | `ALTER SUBSCRIPTION s DISABLE` | Detiene el apply worker; el slot sigue reteniendo WAL en el publicador |
| Habilitar | `ALTER SUBSCRIPTION s ENABLE` | Reanuda desde la última posición confirmada |
| Refrescar | `ALTER SUBSCRIPTION s REFRESH PUBLICATION [WITH (copy_data = ...)]` | Incorpora tablas añadidas a las publicaciones (sincronizándolas) y deja de replicar las eliminadas |
| Cambiar publicaciones | `ALTER SUBSCRIPTION s SET/ADD/DROP PUBLICATION ...` | Modifica la lista (con refresco implícito por defecto) |
| Cambiar conexión | `ALTER SUBSCRIPTION s CONNECTION '...'` | Por ejemplo, tras mover el publicador |
| Cambiar opciones | `ALTER SUBSCRIPTION s SET (streaming = parallel, ...)` | |
| Saltar una transacción | `ALTER SUBSCRIPTION s SKIP (lsn = '...')` (PG 15+) | Omite la transacción que provoca un error (día 5) |
| Eliminar | `DROP SUBSCRIPTION s` | Elimina la suscripción **y su slot en el publicador** (requiere conexión) |

### 4.2 Eliminar una suscripción correctamente

`DROP SUBSCRIPTION` intenta conectarse al publicador para eliminar el slot. Si el publicador **no está disponible**:

```sql
ALTER SUBSCRIPTION s DISABLE;
ALTER SUBSCRIPTION s SET (slot_name = NONE);
DROP SUBSCRIPTION s;
-- Y después, en el publicador (cuando sea accesible):
SELECT pg_drop_replication_slot('s');
```

Olvidar el último paso deja un **slot huérfano** que retiene WAL en el publicador indefinidamente (S44D3).

### 4.3 Suscripción sin copia inicial

`copy_data = false` se usa cuando el suscriptor **ya tiene los datos** coherentes con el punto de creación del slot, por ejemplo:

- Tras restaurar un backup en un punto conocido y crear el slot en ese mismo punto (procedimiento delicado).
- Con **`pg_createsubscriber`** (PG 17+), que convierte un standby físico en suscriptor: el standby ya tiene los datos, y la herramienta crea publicaciones, slots y suscripciones en el punto exacto en que detiene la replicación física.

Si los datos no son coherentes con el punto de inicio del slot, aparecerán conflictos (filas duplicadas, filas inexistentes).

### 4.4 Supervisión

| Vista | Información |
|---|---|
| `pg_subscription` | Definición (conexión, publicaciones, opciones, `subenabled`) |
| `pg_subscription_rel` | Estado de cada tabla (`srsubstate`) y LSN de sincronización |
| **`pg_stat_subscription`** | Un registro por worker: `pid`, `relid` (tablesync), `received_lsn`, `last_msg_send_time`, `last_msg_receipt_time`, `latest_end_lsn`, `latest_end_time`; `worker_type` (PG 17+) |
| **`pg_stat_subscription_stats`** (PG 15+) | `apply_error_count`, `sync_error_count`; contadores de conflictos por tipo (PG 18) |
| `pg_replication_origin_status` | Posición remota aplicada (`remote_lsn`) y local |
| Publicador: `pg_stat_replication`, `pg_replication_slots` | Walsenders y slots asociados a la suscripción, retraso |

---

## 5. Conceptos técnicos importantes

### 5.1 Retraso en la replicación lógica

- En el publicador: `pg_current_wal_lsn() - confirmed_flush_lsn` del slot, y `pg_stat_replication` del walsender lógico (`write_lag`, `flush_lag`, `replay_lag`).
- En el suscriptor: `latest_end_time` de `pg_stat_subscription` y una **tabla de latido** replicada (S44D5).
- Causas propias de la replicación lógica: decodificación de transacciones grandes (mitigada con `streaming`), un único apply worker por suscripción que aplica fila a fila, búsquedas costosas en el suscriptor (`REPLICA IDENTITY FULL` sin índices), y **errores que detienen** la aplicación.

### 5.2 Paralelizar la aplicación

- Con un solo apply worker por suscripción, una suscripción con mucha carga puede no dar abasto.
- **`streaming = parallel`** (PG 16+) paraleliza la aplicación de transacciones **grandes**.
- Para cargas con muchas transacciones pequeñas, una técnica es **repartir las tablas en varias suscripciones** (cada una con su worker), a costa de perder la consistencia transaccional entre suscripciones.

### 5.3 Varias suscripciones y orígenes

- Un suscriptor puede tener suscripciones a **varios publicadores** (consolidación).
- Un mismo publicador puede tener **varios suscriptores**, cada uno con su slot.
- Un servidor puede ser **suscriptor y publicador** a la vez (cascada lógica).
- Con `origin = none` (PG 16+), una suscripción ignora los cambios que el publicador recibió a su vez por replicación lógica: base para topologías **bidireccionales** sin bucles infinitos (los conflictos siguen siendo responsabilidad del diseño, día 5).

### 5.4 Escritura en tablas suscritas

El suscriptor es una base de datos normal: nada impide escribir en las tablas suscritas. Pero hacerlo crea **divergencias** y **conflictos** (por ejemplo, insertar en el suscriptor una fila con una clave que luego llega del publicador). Se recomienda **revocar** permisos de escritura sobre las tablas replicadas a los usuarios de aplicación del suscriptor.

---

## 6. Ejemplos ilustrativos

### 6.1 Crear una suscripción con opciones

```sql
CREATE SUBSCRIPTION sub_catalogo
  CONNECTION 'host=pg-erp.example.local port=5432 dbname=erp user=repl_logica sslmode=verify-full'
  PUBLICATION pub_catalogo
  WITH (copy_data = true,
        streaming = parallel,
        disable_on_error = true,
        binary = true);
```

**Qué representa:** suscripción con copia inicial, aplicación paralela de transacciones grandes, transferencia binaria y deshabilitación automática ante errores (para no reintentar indefinidamente y que la alerta salte por el estado deshabilitado). La contraseña se obtiene del `.pgpass` del usuario del sistema que ejecuta PostgreSQL en el suscriptor.

### 6.2 Seguimiento de la sincronización inicial

```sql
SELECT srrelid::regclass AS tabla,
       CASE srsubstate WHEN 'i' THEN 'inicial' WHEN 'd' THEN 'copiando'
                       WHEN 'f' THEN 'copiada' WHEN 's' THEN 'sincronizada'
                       WHEN 'r' THEN 'lista' END AS estado,
       srsublsn
FROM   pg_subscription_rel
WHERE  srsubid = (SELECT oid FROM pg_subscription WHERE subname = 'sub_catalogo');
```

```text
      tabla          |  estado   | srsublsn
---------------------+-----------+------------
 ventas.categorias   | lista     | B/90012A00
 ventas.productos    | copiando  |
 ventas.devoluciones | inicial   |
```

**Qué representa:** `categorias` ya replica normalmente; `productos` se está copiando; `devoluciones` espera un worker libre.

### 6.3 Estado de los workers

```sql
SELECT subname, worker_type, pid, relid::regclass AS tabla,
       received_lsn, latest_end_lsn, latest_end_time
FROM   pg_stat_subscription;
```

```text
   subname    | worker_type | pid   |      tabla       | received_lsn | latest_end_lsn | latest_end_time
--------------+-------------+-------+------------------+--------------+----------------+-------------------------------
 sub_catalogo | apply       | 61022 |                  | B/9A11C030   | B/9A11C030     | 2026-12-21 10:02:14.88+00
 sub_catalogo | table synchronization | 61040 | ventas.productos | |              |
```

**Qué representa:** el apply worker al día y un worker de sincronización inicial trabajando en `productos` (`worker_type` existe desde PG 17).

### 6.4 Errores de aplicación

```sql
SELECT subname, apply_error_count, sync_error_count, stats_reset
FROM   pg_stat_subscription_stats;
```

```sql
SELECT subname, subenabled FROM pg_subscription;
--  sub_catalogo | f      ← deshabilitada por disable_on_error
```

**Qué representa:** con `disable_on_error`, un error deja la suscripción deshabilitada. El detalle del error está en el log del suscriptor (día 5).

### 6.5 Incorporar una tabla añadida a la publicación

```sql
-- Tras ALTER PUBLICATION ... ADD TABLE en el publicador y crear la tabla en el suscriptor:
ALTER SUBSCRIPTION sub_catalogo REFRESH PUBLICATION;
```

**Qué representa:** la suscripción detecta la nueva tabla, la marca como `i` y lanza su sincronización inicial.

### 6.6 Pausar y reanudar durante un mantenimiento del suscriptor

```sql
ALTER SUBSCRIPTION sub_catalogo DISABLE;
-- ... mantenimiento en el suscriptor ...
ALTER SUBSCRIPTION sub_catalogo ENABLE;
```

```sql
-- En el publicador, mientras tanto: vigilar la retención del slot
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))
FROM   pg_replication_slots WHERE slot_name = 'sub_catalogo';
```

**Qué representa:** la pausa no pierde cambios (el slot los conserva), pero cada minuto de pausa aumenta el WAL retenido en el publicador.

### 6.7 Convertir un standby físico en suscriptor (PG 17+)

```bash
# Con el standby detenido
pg_createsubscriber -D /pgdata/17/standby \
                    -P "host=db01 dbname=erp user=postgres" \
                    -d erp \
                    --publication=pub_upgrade --subscription=sub_upgrade \
                    --verbose
```

**Qué representa:** en lugar de copiar terabytes con la sincronización inicial, se parte de un standby físico ya al día: la herramienta crea la publicación y el slot en el primario, lleva el standby hasta el punto exacto de creación del slot, lo promociona fuera de la replicación física y crea la suscripción sin copia de datos. Muy útil para preparar actualizaciones de versión (combinado después con `pg_upgrade` del suscriptor). Consultar la documentación para requisitos y limitaciones.

### 6.8 Eliminar la suscripción

```sql
DROP SUBSCRIPTION sub_catalogo;
--  NOTICE:  dropped replication slot "sub_catalogo" on publisher
```

**Qué representa:** retirada limpia: se elimina el slot remoto y se libera el WAL retenido en el publicador.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL suscripción | Oracle GoldenGate (referencia) |
|---|---|---|
| Componente de aplicación | Apply worker (+ tablesync, parallel apply) | *Replicat* (clásico, integrado, coordinado, paralelo) |
| Carga inicial | Integrada (`copy_data`) | Procesos de *initial load* o Data Pump con SCN de inicio coordinado |
| Progreso | Origen de replicación + slot en el publicador | *Checkpoint table* / trail files |
| Paralelismo | Parallel apply (transacciones grandes), varias suscripciones | Replicat coordinado/paralelo con dependencias |
| Gestión de errores | Reintento, `disable_on_error`, `SKIP` | `REPERROR`, reglas de manejo de errores, CDR |

---

## 8. Enfoque profesional DBA

- **Preparar el suscriptor**: esquema creado, workers suficientes, permisos y conexión segura.
- **Planificar la sincronización inicial** de tablas grandes (tiempo, retención de WAL en el publicador, carga de E/S).
- **Usar `disable_on_error`** y alertas sobre suscripciones deshabilitadas y errores.
- **Supervisar** retraso, estados de tablas, errores y slots asociados.
- **Proteger las tablas suscritas** frente a escrituras locales.
- **Retirar correctamente**: `DROP SUBSCRIPTION` con el publicador accesible, o limpieza manual del slot.
- **Usar `pg_createsubscriber`** (PG 17+) para evitar copias iniciales enormes cuando haya un standby disponible.
- **Documentar** cada suscripción: publicador, publicaciones, propietario, propósito y procedimiento de corte o retirada.

---

## 9. Consideraciones técnicas

- **Sin tablas en el suscriptor**, la suscripción falla: el esquema se crea antes.
- **Workers insuficientes** retrasan sincronizaciones y aplicaciones.
- **Durante la sincronización inicial**, el suscriptor no es consistente entre tablas.
- **Deshabilitar** una suscripción mantiene el slot y la retención de WAL en el publicador.
- **`DROP SUBSCRIPTION` sin conexión** requiere desvincular el slot y eliminarlo después manualmente.
- **Un error detiene** la suscripción completa (todas sus tablas).
- **Escrituras locales** en tablas suscritas generan conflictos.
- **Opciones y valores por defecto** varían entre versiones (`streaming`, `origin`, `failover`, `run_as_owner`...).

---

## 10. Resumen conceptual

- Una **suscripción** conecta el suscriptor con un publicador, recibe publicaciones y aplica sus cambios.
- Crea por defecto un **slot lógico** en el publicador y un **origen de replicación** local.
- La **sincronización inicial** la realizan **tablesync workers** con `COPY` en snapshots por tabla, pasando por los estados `i → d → f → s → r`.
- El **apply worker** aplica los cambios en orden de commit; **parallel apply** (PG 16+) acelera transacciones grandes.
- Operaciones clave: **`ENABLE`/`DISABLE`**, **`REFRESH PUBLICATION`**, **`SKIP`**, **`DROP`** (con limpieza del slot).
- Opciones relevantes: `copy_data`, `streaming`, `binary`, `disable_on_error`, `origin`, `failover`.
- Se supervisa con **`pg_stat_subscription`**, **`pg_subscription_rel`** y **`pg_stat_subscription_stats`**, junto con los slots del publicador.

---

## 11. Referencias y documentación

- [Logical Replication — Subscription](https://www.postgresql.org/docs/current/logical-replication-subscription.html)
- [CREATE SUBSCRIPTION](https://www.postgresql.org/docs/current/sql-createsubscription.html)
- [ALTER SUBSCRIPTION](https://www.postgresql.org/docs/current/sql-altersubscription.html)
- [DROP SUBSCRIPTION](https://www.postgresql.org/docs/current/sql-dropsubscription.html)
- [Logical Replication — Initial Snapshot](https://www.postgresql.org/docs/current/logical-replication-architecture.html#LOGICAL-REPLICATION-SNAPSHOT)
- [Logical Replication — Monitoring](https://www.postgresql.org/docs/current/logical-replication-monitoring.html)
- [Logical Replication — Security](https://www.postgresql.org/docs/current/logical-replication-security.html)
- [pg_createsubscriber](https://www.postgresql.org/docs/current/app-pgcreatesubscriber.html)
- [Oracle GoldenGate Documentation](https://docs.oracle.com/en/middleware/goldengate/) (referencia comparativa)

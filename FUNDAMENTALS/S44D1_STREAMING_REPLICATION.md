# Semana 44 · Día 1 — Replicación y alta disponibilidad: Streaming replication

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Streaming replication
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **replicación en streaming** (*streaming replication*) es el mecanismo nativo de PostgreSQL por el cual un servidor **standby** recibe el **WAL** de un servidor **primario** a través de una **conexión de red persistente**, a medida que se genera, y lo **reaplica** de forma continua para mantener una copia física prácticamente al día del clúster primario.

### 1.2 Propósito

- **Alta disponibilidad:** disponer de una copia lista para asumir el rol de primario si este falla (*failover*).
- **Escalado de lecturas:** ejecutar consultas de solo lectura en los standbys (*hot standby*).
- **Protección de datos:** reducir la pérdida de datos ante la pérdida del primario (RPO de segundos, o cero con replicación síncrona).
- **Recuperación ante desastres:** standbys en otro centro de datos o región.
- **Descarga de tareas:** backups, informes o extracciones desde un standby.

### 1.3 Importancia y contexto

Durante el mes 10 se estudió cómo el WAL permite recuperar un clúster a partir de un backup base (PITR). La replicación en streaming usa **exactamente el mismo mecanismo** (recuperación desde WAL en modo standby), pero de forma **continua** y recibiendo el WAL **en tiempo real** en lugar de esperar a que cada segmento se archive.

Esta semana se dedica a la replicación física: hoy el mecanismo de streaming; después, la replicación física como arquitectura, los slots, la replicación síncrona y asíncrona y el retraso (*lag*). La replicación lógica se estudia en la semana 45, y la automatización de la alta disponibilidad (Patroni) en la 46.

---

## 2. Fundamentos y conceptos

### 2.1 Evolución: del envío de archivos al streaming

| Método | Funcionamiento | Retraso típico |
|---|---|---|
| **Envío de archivos de log** (*log shipping*) | El standby obtiene segmentos de WAL **completos** desde el archivo mediante `restore_command` | Hasta que se llena y archiva un segmento (16 MB) o `archive_timeout` |
| **Streaming** | El standby recibe los **registros de WAL** por una conexión de replicación en cuanto se escriben en el primario | Normalmente milisegundos o segundos |

Ambos pueden combinarse: el standby usa el streaming de forma normal y, si se queda atrás más de lo que el primario conserva en `pg_wal`, recurre al archivo de WAL (`restore_command`) para ponerse al día y vuelve después al streaming.

### 2.2 Roles

| Rol | Descripción |
|---|---|
| **Primario** | Acepta lecturas y escrituras; genera el WAL |
| **Standby** | Está en recuperación continua; aplica el WAL recibido; puede aceptar consultas de solo lectura (*hot standby*) |
| **Standby en cascada** | Standby que recibe el WAL de otro standby en lugar del primario |

Todos los servidores de una configuración de replicación física comparten el **mismo identificador de sistema** (`system_identifier` en `pg_control`): son copias del mismo clúster.

### 2.3 Qué se replica

La replicación en streaming es **física**: replica los cambios a nivel de bloque registrados en el WAL. Por tanto:

- Se replica el **clúster completo**: todas las bases de datos, roles, tablespaces.
- No se puede replicar solo una base de datos o una tabla (eso es replicación lógica, semana 45).
- Primario y standby deben tener la **misma versión mayor** de PostgreSQL y una plataforma compatible.
- El standby es **solo lectura** mientras esté en recuperación.

---

## 3. Arquitectura y componentes

### 3.1 Procesos

```text
┌──────────────────────────── PRIMARIO ────────────────────────────┐
│ Backends ──► WAL buffers ──► pg_wal/ (segmentos)                 │
│                                   │                              │
│                          walsender (uno por standby conectado)   │
└───────────────────────────────────┼──────────────────────────────┘
                                    │ conexión de replicación (TCP, libpq)
                                    │  ── registros de WAL ──►
                                    │  ◄── confirmaciones (write/flush/apply LSN) ──
┌───────────────────────────────────┼──────────────────────────────┐
│                           walreceiver                            │
│                                   │ escribe y sincroniza         │
│                                   ▼                              │
│                               pg_wal/                            │
│                                   │                              │
│                          startup process (reaplica el WAL)       │
│                                   │                              │
│ Backends de solo lectura ◄── datos actualizados                  │
└──────────────────────────── STANDBY ─────────────────────────────┘
```

| Proceso | Servidor | Función |
|---|---|---|
| **walsender** | Primario (o standby en cascada) | Lee el WAL y lo envía al standby; recibe sus confirmaciones |
| **walreceiver** | Standby | Se conecta al servidor de origen, recibe el WAL, lo escribe en `pg_wal/` y lo sincroniza a disco; envía confirmaciones periódicas |
| **startup** | Standby | Reaplica el WAL (el mismo proceso que en una recuperación desde archivo) |
| **checkpointer** | Standby | Realiza *restartpoints* (equivalente de checkpoints durante la recuperación) |

### 3.2 Parámetros en el primario

| Parámetro | Función |
|---|---|
| `wal_level` | `replica` (por defecto) o `logical`; `minimal` impide la replicación |
| `max_wal_senders` | Número máximo de conexiones de replicación simultáneas (standbys, `pg_basebackup`, `pg_receivewal`); por defecto 10 |
| `wal_keep_size` (PG 13+) | WAL mínimo que se conserva en `pg_wal` para standbys que se retrasan (antes `wal_keep_segments`) |
| `max_replication_slots` | Número de slots disponibles (día 3) |
| `wal_sender_timeout` | Tiempo tras el cual se cierra una conexión de replicación inactiva |
| `synchronous_standby_names`, `synchronous_commit` | Replicación síncrona (día 4) |
| `pg_hba.conf` | Entrada para la pseudo-base de datos `replication` |

### 3.3 Parámetros en el standby

| Parámetro / archivo | Función |
|---|---|
| **`standby.signal`** | Archivo vacío en `PGDATA` que indica al servidor que arranque como standby (PG 12+) |
| **`primary_conninfo`** | Cadena de conexión al servidor de origen (host, puerto, usuario, `application_name`, SSL...) |
| `primary_slot_name` | Slot de replicación a usar en el origen (día 3) |
| `restore_command` | Obtener WAL del archivo si el streaming no lo tiene disponible |
| `hot_standby` | Permitir consultas de solo lectura (por defecto `on`) |
| `wal_receiver_status_interval` | Frecuencia mínima de envío de confirmaciones al origen |
| `wal_receiver_timeout` | Tiempo sin datos tras el cual el walreceiver considera caída la conexión |
| `wal_retrieve_retry_interval` | Espera antes de reintentar obtener WAL (streaming o archivo) |
| `recovery_min_apply_delay` | Retraso intencional en la aplicación (día 2 y 5) |

Desde PG 12, `primary_conninfo` y `primary_slot_name` pueden modificarse con una **recarga** de la configuración (en versiones anteriores requerían reinicio).

### 3.4 Autenticación y seguridad

- Rol con atributo **`REPLICATION`** (o superusuario; se recomienda un rol dedicado).
- Entrada en `pg_hba.conf` con la palabra clave `replication` en la columna de base de datos.
- **Cifrado** de la conexión con SSL/TLS (`sslmode=verify-full` en `primary_conninfo` con certificados): el WAL contiene todos los datos modificados.
- Credenciales en `.pgpass` (o certificados) en lugar de contraseñas en `primary_conninfo`.

---

## 4. Funcionamiento interno

### 4.1 Creación de un standby paso a paso

1. **Preparar el primario:** rol de replicación, `pg_hba.conf`, `max_wal_senders` suficiente.
2. **Copiar el clúster** al servidor standby con **`pg_basebackup`** (S40D5), normalmente con `-X stream -R` (y `-C -S slot` si se usa un slot).
3. `-R` crea **`standby.signal`** y escribe **`primary_conninfo`** (y `primary_slot_name`) en `postgresql.auto.conf`.
4. Ajustar la configuración del standby si es necesario (por ejemplo, `hot_standby`, memoria).
5. **Arrancar** el standby.

### 4.2 Arranque del standby y conexión

1. El servidor encuentra `standby.signal` y entra en **modo recuperación continua**.
2. El proceso startup aplica el WAL disponible localmente (el incluido en el backup) desde el punto indicado por `backup_label`.
3. Al alcanzar el **punto de consistencia**, si `hot_standby = on`, empieza a aceptar conexiones de solo lectura.
4. Cuando necesita WAL que no tiene, el startup **lanza el walreceiver**, que se conecta al origen con `primary_conninfo` y solicita el streaming desde la posición necesaria (`START_REPLICATION`).
5. En el origen se crea un **walsender** que empieza a enviar WAL desde esa posición (desde `pg_wal`, o desde el slot si existe).
6. Si el origen ya no tiene ese WAL (fue reciclado y no hay slot), el walsender devuelve un error (`requested WAL segment ... has already been removed`) y el standby intenta obtenerlo del **archivo** con `restore_command`; si tampoco está disponible, el standby no puede continuar y debe **reconstruirse**.

### 4.3 Flujo estable

1. Una transacción en el primario genera WAL, que se escribe en los WAL buffers y luego en `pg_wal`.
2. El walsender lee el WAL **ya escrito** (y, en general, ya sincronizado en el primario) y lo envía al walreceiver.
3. El walreceiver lo **escribe** en su `pg_wal` (write) y lo **sincroniza** a disco (flush).
4. El walreceiver envía periódicamente un mensaje de estado con tres posiciones: **write LSN**, **flush LSN** y **replay LSN** (lo aplicado por el startup).
5. El startup **reaplica** el WAL; los cambios se hacen visibles para las consultas en el standby.
6. El primario usa esas confirmaciones para la replicación síncrona (día 4), para medir el retraso (día 5) y para avanzar los slots (día 3).

### 4.4 Reconexión y comportamiento ante fallos de red

- Si la conexión se interrumpe, el walreceiver termina; el startup reintenta periódicamente (`wal_retrieve_retry_interval`) alternando entre streaming, archivo (`restore_command`) y `pg_wal` local.
- Al restablecerse, el standby continúa desde el último LSN recibido, sin necesidad de reconstrucción, **siempre que el WAL necesario siga disponible** (en el primario gracias a `wal_keep_size` o a un slot, o en el archivo).

### 4.5 Replicación en cascada

Un standby puede actuar como origen de otros standbys:

```text
Primario ──► Standby A (mismo CPD) ──► Standby B (otro CPD)
                                  └──► Standby C (informes)
```

- Reduce la carga de walsenders y el tráfico de red en el primario (especialmente hacia sitios remotos).
- El standby intermedio necesita `max_wal_senders` y `hot_standby` habilitados, y una entrada `replication` en su `pg_hba.conf`.
- Los standbys en cascada son siempre **asíncronos** respecto al primario.
- Si el standby intermedio promociona, los standbys en cascada lo siguen como nuevo primario (siguiendo el cambio de timeline).

---

## 5. Conceptos técnicos importantes

### 5.1 Posiciones de WAL relevantes

| Posición | Dónde | Significado |
|---|---|---|
| `pg_current_wal_lsn()` | Primario | Posición de escritura actual del WAL |
| `sent_lsn` | `pg_stat_replication` (primario) | Último WAL enviado a ese standby |
| `write_lsn` | `pg_stat_replication` | Último WAL escrito por el standby (en su sistema de archivos, sin sincronizar) |
| `flush_lsn` | `pg_stat_replication` | Último WAL sincronizado a disco en el standby |
| `replay_lsn` | `pg_stat_replication` | Último WAL aplicado en el standby |
| `pg_last_wal_receive_lsn()` | Standby | Último WAL recibido y sincronizado |
| `pg_last_wal_replay_lsn()` | Standby | Último WAL aplicado |

La diferencia entre estas posiciones es el **retraso** en cada fase (día 5).

### 5.2 Retención de WAL para los standbys

Si un standby se desconecta o se retrasa, el primario puede reciclar el WAL que el standby aún necesita. Tres mecanismos lo evitan:

| Mecanismo | Funcionamiento | Riesgo |
|---|---|---|
| `wal_keep_size` | Conserva siempre una cantidad fija de WAL | Si el standby se retrasa más, se pierde la continuidad |
| **Slot de replicación** | Conserva todo el WAL que el standby no ha confirmado | Puede llenar `pg_wal` si el standby no vuelve (limitable con `max_slot_wal_keep_size`) |
| **Archivo de WAL** + `restore_command` | El standby recupera del archivo lo que el primario ya no tiene | Depende de la disponibilidad y retención del archivo |

### 5.3 Hot standby

Con `hot_standby = on`, el standby acepta consultas de solo lectura mientras aplica WAL. Esto introduce **conflictos** entre la aplicación del WAL y las consultas en curso (por ejemplo, el primario elimina filas que una consulta del standby todavía necesita). Se estudia en el día 2.

### 5.4 Monitorización básica

| Vista / función | Servidor | Información |
|---|---|---|
| `pg_stat_replication` | Origen | Un registro por walsender: estado, posiciones, retrasos, modo síncrono |
| `pg_stat_wal_receiver` | Standby | Estado del walreceiver, posiciones recibidas, servidor de origen |
| `pg_is_in_recovery()` | Cualquiera | `true` en un standby |
| `pg_stat_replication_slots` / `pg_replication_slots` | Origen | Slots (día 3) |
| Log de PostgreSQL | Ambos | Conexiones, desconexiones, errores de replicación |

### 5.5 Requisitos de compatibilidad

- **Misma versión mayor** (por ejemplo, 17.x en ambos); se recomienda la misma versión menor, actualizando primero los standbys y después el primario.
- Misma arquitectura (64 bits, mismo orden de bytes) y opciones de compilación compatibles (tamaño de bloque, etc.).
- **Collations** compatibles (misma versión de glibc/ICU) para que los índices sobre texto sean válidos al promover.
- Los **tablespaces** deben existir en las mismas rutas (o remapearse al crear el standby).
- Algunos parámetros del standby deben ser **iguales o mayores** que en el primario (`max_connections`, `max_worker_processes`, `max_wal_senders`, `max_prepared_transactions`, `max_locks_per_transaction`); si no, el standby puede detener la recuperación.

---

## 6. Ejemplos ilustrativos

### 6.1 Preparación del primario

```sql
CREATE ROLE replicador WITH LOGIN REPLICATION PASSWORD '********';
```

```text
# pg_hba.conf del primario
# TYPE    DATABASE     USER        ADDRESS          METHOD
hostssl   replication  replicador  10.0.2.21/32     scram-sha-256
```

```ini
# postgresql.conf del primario (valores por defecto en versiones recientes, explícitos aquí)
wal_level        = replica
max_wal_senders  = 10
max_replication_slots = 10
wal_keep_size    = 2GB
```

**Qué representa:** un rol dedicado y una entrada que solo permite conexiones de replicación cifradas desde el servidor standby.

### 6.2 Creación del standby

```bash
# En el servidor standby (10.0.2.21), con PostgreSQL detenido y PGDATA vacío
pg_basebackup -h 10.0.2.20 -U replicador \
              -D /pgdata/17/main \
              -X stream -C -S standby_db02 -R -P \
              -d "sslmode=verify-full application_name=db02"
pg_ctl -D /pgdata/17/main start
```

```ini
# postgresql.auto.conf generado (fragmento)
primary_conninfo  = 'user=replicador passfile=''/var/lib/postgresql/.pgpass'' host=10.0.2.20 port=5432 sslmode=verify-full application_name=db02'
primary_slot_name = 'standby_db02'
```

**Qué representa:** copia del clúster con su WAL, creación de un slot en el primario, y configuración del standby en un solo paso. `application_name` identifica al standby en `pg_stat_replication` y en `synchronous_standby_names`.

### 6.3 Comprobar la replicación desde el primario

```sql
SELECT application_name, client_addr, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn,
       write_lag, flush_lag, replay_lag
FROM   pg_stat_replication;
```

```text
 application_name | client_addr | state     | sync_state | sent_lsn   | write_lsn  | flush_lsn  | replay_lsn | write_lag       | flush_lag       | replay_lag
------------------+-------------+-----------+------------+------------+------------+------------+------------+-----------------+-----------------+-----------------
 db02             | 10.0.2.21   | streaming | async      | B/4F2A1C88 | B/4F2A1C88 | B/4F2A1C88 | B/4F2A1B10 | 00:00:00.000412 | 00:00:00.001208 | 00:00:00.003910
```

**Interpretación:** el standby `db02` está en streaming, de forma asíncrona, con todo el WAL enviado ya escrito y sincronizado, y la aplicación unos pocos cientos de bytes por detrás (4 ms). Estado sano.

### 6.4 Comprobar la replicación desde el standby

```sql
SELECT pg_is_in_recovery(),
       pg_last_wal_receive_lsn(),
       pg_last_wal_replay_lsn(),
       pg_last_xact_replay_timestamp();

SELECT status, sender_host, sender_port, slot_name,
       written_lsn, flushed_lsn, latest_end_lsn, latest_end_time
FROM   pg_stat_wal_receiver;
```

**Qué representa:** confirmación de que el servidor está en recuperación, qué ha recibido y aplicado, y el estado de la conexión con el origen (`status = streaming`).

### 6.5 Standby con respaldo en el archivo de WAL

```ini
# postgresql.auto.conf del standby
primary_conninfo = 'host=10.0.2.20 user=replicador application_name=db03 sslmode=verify-full'
restore_command  = 'cp /archivo_wal/db01/%f %p'
```

**Qué representa:** un standby que normalmente usa streaming y que, si se desconecta durante horas y el primario ya no conserva el WAL, se pone al día desde el archivo y luego vuelve al streaming. Es una alternativa (o complemento) a los slots.

### 6.6 Replicación en cascada

```ini
# Standby C, que replica desde el standby A (db02) en lugar del primario
primary_conninfo = 'host=10.0.2.21 user=replicador application_name=db04 sslmode=verify-full'
```

```sql
-- En db02 (standby intermedio): aparece db04 como receptor
SELECT application_name, state FROM pg_stat_replication;
--  db04 | streaming
```

**Qué representa:** `db02` es a la vez standby (de `db01`) y origen (de `db04`). El primario no ve directamente a `db04`.

### 6.7 Error típico: WAL ya eliminado

```text
LOG:  started streaming WAL from primary at B/12000000 on timeline 1
FATAL:  could not receive data from WAL stream: ERROR:  requested WAL segment 000000010000000B00000012 has already been removed
```

**Interpretación:** el standby estuvo desconectado más tiempo del que `wal_keep_size` cubría y no usa slot ni archivo. Sin otra fuente de ese WAL, el standby debe reconstruirse con un nuevo `pg_basebackup` (o con `pg_rewind` en algunos escenarios, día 2). Prevención: slot con límite, `restore_command`, o `wal_keep_size` adecuado.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL streaming replication | Oracle Data Guard (physical standby) |
|---|---|---|
| Transporte | Walsender → walreceiver por protocolo de replicación | Redo transport (procesos de transporte, `LOG_ARCHIVE_DEST_n SERVICE=`) → RFS en el standby |
| Aplicación | Proceso startup (monoproceso, con prefetch) | Redo Apply (MRP, aplicación en paralelo) |
| Lectura en el standby | Hot standby (incluido) | Active Data Guard (opción con licencia) |
| Configuración | `primary_conninfo`, `standby.signal` | Parámetros `LOG_ARCHIVE_DEST_n`, `FAL_SERVER`, `DB_UNIQUE_NAME`, standby redo logs |
| Gestión | Manual o herramientas externas (Patroni, repmgr) | Data Guard Broker (`DGMGRL`) |
| Cascada | Sí | Sí (*cascaded redo transport*) |
| Retención de logs para el standby | `wal_keep_size`, slots, archivo | Archived logs + FAL (Fetch Archive Log) para resolver huecos |

Data Guard se estudia en las semanas 47 y 48.

---

## 8. Enfoque profesional DBA

- **Construir standbys con `pg_basebackup -R`** (o con la herramienta de HA) y documentar el procedimiento.
- **Usar un rol dedicado**, conexiones cifradas y credenciales fuera de `primary_conninfo`.
- **Identificar cada standby** con `application_name`.
- **Garantizar la continuidad del WAL** con slots (con límite), archivo de WAL o ambos.
- **Supervisar** `pg_stat_replication` y `pg_stat_wal_receiver`: estado, posiciones y retraso.
- **Mantener la compatibilidad**: misma versión, parámetros equivalentes o mayores, collations.
- **Diseñar la topología**: standby local para HA, remoto para DR, en cascada para reducir carga y tráfico.
- **Probar** periódicamente la promoción y la reconstrucción de standbys.
- **Recordar que la replicación no sustituye a los backups**: replica también los errores lógicos.

---

## 9. Consideraciones técnicas

- **Replica el clúster completo**, no bases de datos o tablas individuales.
- **Misma versión mayor** obligatoria; las actualizaciones mayores requieren otras técnicas.
- **Standby solo lectura**: no permite escrituras, DDL ni tablas temporales.
- **Sin slot ni archivo**, una desconexión larga obliga a reconstruir el standby.
- **Con slot sin límite**, un standby caído puede llenar `pg_wal` en el primario.
- **Parámetros "de capacidad"** del standby deben ser iguales o superiores a los del primario.
- **Tablas unlogged** no se replican (en el standby están vacías).
- **El WAL viaja sin cifrar** si no se configura SSL.
- **La replicación asíncrona** (por defecto) puede perder las últimas transacciones confirmadas si el primario falla (día 4).

---

## 10. Resumen conceptual

- La **streaming replication** envía el WAL del primario al standby en tiempo real por una conexión de replicación y lo reaplica continuamente.
- Procesos: **walsender** (origen), **walreceiver** y **startup** (standby).
- Configuración: rol con `REPLICATION`, `pg_hba.conf`, `max_wal_senders`; en el standby, **`standby.signal`** y **`primary_conninfo`**; creación habitual con **`pg_basebackup -R`**.
- Es **física**: replica todo el clúster, requiere la misma versión mayor y el standby es de solo lectura.
- La continuidad del WAL se garantiza con **`wal_keep_size`**, **slots** o el **archivo de WAL**.
- Admite **cascada**, **hot standby** y respaldo en el archivo.
- Se supervisa con **`pg_stat_replication`** (origen) y **`pg_stat_wal_receiver`** (standby).

---

## 11. Referencias y documentación

- [High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [Log-Shipping Standby Servers — Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION)
- [Cascading Replication](https://www.postgresql.org/docs/current/warm-standby.html#CASCADING-REPLICATION)
- [Replication — Sending Servers y Standby Servers (parámetros)](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [Streaming Replication Protocol](https://www.postgresql.org/docs/current/protocol-replication.html)
- [pg_stat_replication](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)
- [pg_stat_wal_receiver](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-WAL-RECEIVER-VIEW)
- [pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
- [Oracle Data Guard Concepts and Administration](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/) (referencia comparativa)

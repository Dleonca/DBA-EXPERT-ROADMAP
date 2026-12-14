# Semana 44 · Día 2 — Replicación y alta disponibilidad: Physical replication

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Physical replication (replicación física)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **replicación física** es la técnica que mantiene una o más **copias idénticas a nivel de bloque** de un clúster PostgreSQL, aplicando en ellas el WAL generado por el primario. El standby es una réplica **byte a byte** del primario (salvo por los cambios aún no aplicados): mismos archivos de datos, mismas bases de datos, mismos roles, mismos OIDs.

El día 1 se estudió el **transporte** del WAL por streaming. Hoy se estudia la replicación física como **arquitectura**: tipos de standby, lectura en el standby y sus conflictos, standbys con retraso, promoción, reincorporación del antiguo primario y limitaciones.

### 1.2 Propósito

- **Alta disponibilidad:** un standby que puede promocionarse a primario en segundos o minutos.
- **Recuperación ante desastres:** standbys en otros sitios.
- **Escalado de lectura** y descarga de consultas analíticas, backups y extracciones.
- **Protección frente a errores lógicos** con standbys con retraso intencionado.

### 1.3 Importancia y contexto

La replicación física es la base de prácticamente todas las arquitecturas de alta disponibilidad de PostgreSQL (Patroni, repmgr, servicios gestionados en la nube). Entender cómo se comporta un standby, qué ocurre al promoverlo y cómo reincorporar el antiguo primario es indispensable antes de automatizar el failover (semana 46).

---

## 2. Fundamentos y conceptos

### 2.1 Física frente a lógica

| Aspecto | Replicación física | Replicación lógica (semana 45) |
|---|---|---|
| Qué se replica | Cambios en bloques (WAL físico) | Cambios en filas (INSERT/UPDATE/DELETE decodificados) |
| Alcance | Clúster completo | Tablas seleccionadas (publicaciones) |
| Versión | Misma versión mayor | Puede ser entre versiones mayores distintas |
| Destino | Solo lectura | Lectura/escritura (con riesgos de conflicto) |
| DDL | Se replica (es un cambio más en el WAL) | No se replica automáticamente |
| Uso típico | HA, DR, réplicas de lectura | Integraciones, migraciones, actualizaciones mayores, consolidación |

### 2.2 Tipos de standby

| Tipo | Descripción |
|---|---|
| **Warm standby** | Aplica WAL continuamente pero **no acepta consultas** (`hot_standby = off`) |
| **Hot standby** | Aplica WAL y **acepta consultas de solo lectura** (por defecto) |
| **Standby por envío de archivos** | Obtiene WAL solo del archivo (`restore_command`), sin streaming |
| **Standby por streaming** | Recibe el WAL por conexión de replicación (día 1) |
| **Standby síncrono / asíncrono** | Según si el primario espera su confirmación al confirmar transacciones (día 4) |
| **Standby con retraso** | Aplica el WAL con un retraso fijo (`recovery_min_apply_delay`) |
| **Standby en cascada** | Recibe WAL de otro standby |

### 2.3 El standby es recuperación continua

Un standby es, internamente, un servidor en **recuperación desde archivo que nunca termina**: el mismo proceso startup que se estudió en PITR (S41D2) aplica WAL indefinidamente, esperando más WAL cuando se le acaba. La **promoción** es, precisamente, **terminar esa recuperación** y abrir el servidor para escritura, creando una **nueva timeline**.

---

## 3. Arquitectura y componentes

### 3.1 Topologías habituales

```text
1) Primario + standby local (HA)
   [db01 primario] ──stream──► [db02 standby]                         mismo CPD

2) Primario + standby local + standby remoto (HA + DR)
   [db01] ──stream──► [db02]                                          CPD-A
      └──────stream──► [db03]                                         CPD-B

3) Cascada para reducir tráfico entre sitios
   [db01] ──► [db02] (CPD-A)
              └──► [db03] (CPD-B) ──► [db04] (CPD-B, informes)

4) Standby con retraso para errores lógicos
   [db01] ──► [db05] recovery_min_apply_delay = 4h
```

### 3.2 Hot standby: qué se puede hacer en un standby

| Permitido | No permitido |
|---|---|
| `SELECT`, `COPY TO`, cursores de solo lectura | `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `COPY FROM` |
| `EXPLAIN` (sin ejecutar escrituras) | DDL (`CREATE`, `ALTER`, `DROP`) |
| `SET`, `SHOW` | `CREATE TEMP TABLE`, `LISTEN`/`NOTIFY` |
| Transacciones `READ ONLY` | `nextval()` de secuencias |
| `pg_dump` (con las consideraciones de conflictos) | `VACUUM`, `ANALYZE` |
| Bloqueos de nivel bajo (`ACCESS SHARE`) | `SELECT ... FOR UPDATE/SHARE` |

### 3.3 Conflictos de recuperación

El standby aplica cambios que el primario hizo sin conocer las consultas que se ejecutan en el standby. Algunos cambios **chocan** con esas consultas:

| Tipo de conflicto | Causa en el primario | Efecto en el standby |
|---|---|---|
| **Snapshot** | `VACUUM` elimina versiones de filas que una consulta del standby aún necesita ver | La aplicación del WAL debe esperar o cancelar la consulta |
| **Lock** | Operaciones con `ACCESS EXCLUSIVE` (`DROP TABLE`, `TRUNCATE`, `ALTER TABLE`, `VACUUM` que trunca la tabla) | La consulta que tiene un lock sobre la tabla bloquea la aplicación |
| **Tablespace** | Eliminación de un tablespace usado por archivos temporales en el standby | Cancelación |
| **Database** | `DROP DATABASE` | Desconexión de las sesiones |
| **Buffer pin** | Limpieza de una página que una consulta tiene fijada | Espera o cancelación |
| **Deadlock** | Interbloqueo con el proceso startup | Cancelación |

PostgreSQL resuelve el conflicto **esperando** hasta un límite y, después, **cancelando** la consulta del standby:

```text
ERROR:  canceling statement due to conflict with recovery
DETAIL: User query might have needed to see row versions that must be removed.
```

Los conflictos se contabilizan por tipo en **`pg_stat_database_conflicts`**.

### 3.4 Parámetros para gestionar los conflictos

| Parámetro | Efecto | Contrapartida |
|---|---|---|
| `max_standby_streaming_delay` (por defecto 30 s) | Cuánto puede retrasarse la aplicación de WAL recibido por streaming esperando a las consultas antes de cancelarlas | Valores altos = más retraso de la réplica; `-1` = esperar indefinidamente |
| `max_standby_archive_delay` (por defecto 30 s) | Lo mismo para WAL obtenido del archivo | Igual |
| **`hot_standby_feedback`** (por defecto `off`) | El standby informa al primario del `xmin` de sus consultas; el primario **no elimina** filas que el standby necesita | **Bloat** en el primario si hay consultas largas en el standby; el primario "hereda" el horizonte de las consultas del standby |
| Slot de replicación | Con `hot_standby_feedback`, el `xmin` se mantiene en el slot aunque el standby se desconecte | Retención de filas muertas en el primario mientras el slot esté activo con ese xmin |

No hay una configuración perfecta: se elige entre **cancelar consultas en el standby**, **retrasar la réplica** o **acumular bloat en el primario**. Es habitual dedicar standbys distintos a HA (retraso mínimo, consultas cortas) y a informes (retraso tolerado, consultas largas).

### 3.5 Standby con retraso intencionado

```ini
recovery_min_apply_delay = '4h'
```

- El standby recibe el WAL inmediatamente, pero **aplica** cada transacción solo cuando han pasado 4 horas desde su commit en el primario.
- Si alguien ejecuta un `DROP TABLE` erróneo, durante 4 horas existe un standby donde la tabla aún existe: se **pausa** la aplicación (`pg_wal_replay_pause()`), se ajusta el objetivo de recuperación (S41D3) y se extraen los datos, sin restaurar backups.
- No es adecuado para HA (siempre está 4 horas atrás), y no admite replicación síncrona con `remote_apply`.
- Con slots, el primario retiene el WAL correspondiente a ese retraso.

---

## 4. Funcionamiento interno

### 4.1 Promoción

**Promover** un standby lo convierte en un primario independiente:

| Método | Uso |
|---|---|
| `SELECT pg_promote();` (PG 12+) | Desde SQL, con espera opcional |
| `pg_ctl promote -D ...` | Desde la línea de comandos |
| Herramienta de HA (Patroni, repmgr) | Failover/switchover automatizado |

(El parámetro `promote_trigger_file` se eliminó en PG 16.)

Al promover:

1. El proceso startup aplica el WAL ya recibido que quede pendiente.
2. Termina la recuperación: elige una **nueva timeline** (por ejemplo, de 1 a 2) y escribe el archivo **`.history`**.
3. Elimina `standby.signal`.
4. Realiza un checkpoint (por defecto, de forma rápida tras abrir) y empieza a **aceptar escrituras**.
5. Los standbys en cascada que replicaban de este servidor **siguen** la nueva timeline (con `recovery_target_timeline = 'latest'`, el valor por defecto).

Las transacciones confirmadas en el antiguo primario cuyo WAL **no llegó** al standby (replicación asíncrona) **no existen** en el nuevo primario: es la pérdida de datos del failover asíncrono.

### 4.2 Switchover planificado

Un **switchover** es un cambio de rol **controlado**, sin pérdida de datos:

1. Detener la escritura de la aplicación (o poner el primario en modo que impida escrituras).
2. **Detener el primario** limpiamente (`pg_ctl stop -m fast`): en el apagado, el walsender envía todo el WAL pendiente, incluido el checkpoint de apagado, a los standbys conectados.
3. Comprobar que el standby ha recibido y aplicado todo (`pg_last_wal_replay_lsn()` igual a la posición final del antiguo primario).
4. **Promover** el standby.
5. Reconfigurar el **antiguo primario como standby** del nuevo (`standby.signal` + `primary_conninfo`), sin necesidad de reconstruirlo, porque no tiene cambios posteriores al punto de bifurcación.
6. Redirigir la aplicación.

### 4.3 Failover y reincorporación del antiguo primario

Tras un **failover** (fallo no planificado), el antiguo primario puede tener **WAL que nunca llegó** al standby promovido: su historia **diverge** de la nueva timeline. No puede seguir al nuevo primario tal cual.

Opciones:

| Opción | Descripción |
|---|---|
| **Reconstruir** con `pg_basebackup` | Seguro, pero copia todo el clúster (lento en clústeres grandes) |
| **`pg_rewind`** | Sincroniza el antiguo primario con el nuevo copiando **solo los bloques que cambiaron** desde el punto de divergencia; después se configura como standby y aplica el WAL del nuevo primario |

Requisitos de `pg_rewind`:

- El antiguo primario debe haberse inicializado con **checksums de datos** o tener **`wal_log_hints = on`** (para que los cambios de bits de visibilidad queden registrados en el WAL).
- Debe estar **detenido limpiamente** (si cayó, arrancarlo y detenerlo de nuevo, o usar la opción que realiza la recuperación previa, según versión).
- Necesita el WAL del antiguo primario desde el punto de divergencia (en `pg_wal` o mediante `--restore-target-wal`, que usa `restore_command`).
- Las transacciones del antiguo primario posteriores a la divergencia **se descartan**.

### 4.4 El problema del cerebro dividido (*split-brain*)

Si el antiguo primario **sigue aceptando escrituras** después de promover el standby (por ejemplo, porque solo se perdió la conectividad entre ellos), existen **dos primarios** con historias divergentes: los datos escritos en ambos no se pueden reconciliar automáticamente. Las soluciones de HA usan **cercado** (*fencing*), consenso (etcd, Consul) y control del acceso de la aplicación para evitarlo. Se estudia en la semana 46.

### 4.5 Qué no se replica o se comporta de forma distinta

| Elemento | Comportamiento |
|---|---|
| **Tablas unlogged** | Sus datos no se replican; en el standby promovido aparecen vacías |
| **Tablas temporales** | No existen en el standby |
| **Estadísticas acumulativas** (`pg_stat_*`) | Son propias de cada servidor; tras promover, el nuevo primario no tiene las estadísticas de uso del antiguo (las estadísticas del optimizador, `pg_statistic`, sí se replican) |
| **Configuración** (`postgresql.conf`, `pg_hba.conf`) | No se replica: cada servidor tiene la suya |
| **Slots de replicación** | No se replican (salvo la sincronización de slots lógicos en PG 17, semana 45) |
| **Secuencias** | Se replican, pero el primario registra en el WAL valores por adelantado (lotes de 32): tras un failover, las secuencias pueden "saltar" valores (sin reutilizarlos) |

---

## 5. Conceptos técnicos importantes

### 5.1 Coherencia de lectura en el standby

- En un standby **asíncrono**, una lectura puede no ver una escritura recién confirmada en el primario (*read-after-write inconsistency*).
- Soluciones: leer del primario lo recién escrito, usar `synchronous_commit = remote_apply` (día 4) o que la aplicación espere a que el standby alcance un LSN determinado (consultando `pg_last_wal_replay_lsn()`).

### 5.2 Estado de la replicación tras promover

Tras una promoción, los demás standbys que replicaban del antiguo primario deben **reapuntar** su `primary_conninfo` al nuevo primario. Si no tienen WAL divergente (lo normal en standbys que estaban por detrás del promovido), siguen la nueva timeline sin reconstruirse. Si alguno estaba **por delante** del promovido (había recibido WAL que el promovido no tenía), habrá divergido y necesitará `pg_rewind` o reconstrucción.

### 5.3 Selección del standby a promover

En failover con varios standbys, se promueve el que tenga **más WAL recibido** (mayor `pg_last_wal_receive_lsn()`), para minimizar la pérdida de datos; o el síncrono, si existe. Las herramientas de HA automatizan esta decisión.

### 5.4 Actualizaciones de versión menor

Con replicación física, las versiones menores (por ejemplo, 17.2 → 17.3) se actualizan de forma escalonada: primero los standbys, después un switchover, y por último el antiguo primario. La replicación funciona entre versiones menores distintas de la misma versión mayor, aunque se recomienda que el periodo de convivencia sea breve. Las versiones **mayores** requieren `pg_upgrade`, `pg_dump`/restauración o replicación lógica.

### 5.5 Supervisión específica del hot standby

| Indicador | Fuente |
|---|---|
| Consultas canceladas por conflictos | `pg_stat_database_conflicts` (`confl_snapshot`, `confl_lock`, `confl_bufferpin`...) |
| Retraso de aplicación | `replay_lag`, `pg_last_xact_replay_timestamp()` (día 5) |
| `xmin` retenido por `hot_standby_feedback` | `pg_stat_replication.backend_xmin`, `pg_replication_slots.xmin` |
| Bloat en el primario | Tuplas muertas crecientes en tablas muy actualizadas |
| Estado de pausa | `pg_get_wal_replay_pause_state()` |

---

## 6. Ejemplos ilustrativos

### 6.1 Conflicto de recuperación en el standby

```text
-- En el standby, un informe de 10 minutos:
ERROR:  canceling statement due to conflict with recovery
DETAIL:  User query might have needed to see row versions that must be removed.
```

```sql
SELECT datname, confl_snapshot, confl_lock, confl_bufferpin, confl_deadlock
FROM   pg_stat_database_conflicts
WHERE  datname = 'erp';
--  erp | 41 | 2 | 0 | 0
```

**Interpretación:** 41 consultas canceladas porque el primario limpió filas que necesitaban. Opciones: aumentar `max_standby_streaming_delay` en ese standby (aceptando más retraso), activar `hot_standby_feedback` (aceptando bloat en el primario) o mover los informes largos a un standby dedicado.

### 6.2 Standby dedicado a informes

```ini
# postgresql.conf del standby de informes (db04)
hot_standby                 = on
max_standby_streaming_delay = 30min
max_standby_archive_delay   = 30min
hot_standby_feedback        = off
```

**Qué representa:** las consultas largas pueden ejecutarse hasta 30 minutos sin cancelarse; a cambio, este standby puede ir hasta 30 minutos por detrás del primario cuando hay conflictos. No se usa para failover.

### 6.3 Standby con retraso y recuperación de una tabla borrada

```ini
# db05
recovery_min_apply_delay = '4h'
```

```sql
-- 10:15: se detecta un DROP TABLE ejecutado a las 10:02 en el primario.
-- En db05 (que va 4 horas atrás), detener la aplicación antes de que llegue el DROP:
SELECT pg_wal_replay_pause();
SELECT pg_get_wal_replay_pause_state();     -- paused
SELECT pg_last_xact_replay_timestamp();     -- 06:15 aprox.
```

```bash
# Extraer la tabla, que todavía existe en db05
pg_dump -h db05 -d erp -t ventas.tarifas -Fc -f tarifas.dump
```

```sql
-- Después, reanudar
SELECT pg_wal_replay_resume();
```

**Qué representa:** el standby con retraso actúa como "máquina del tiempo" de 4 horas sin restaurar backups. Si se necesitara el estado justo anterior a las 10:02 (y no el de las 06:15), se podría reiniciar el standby con un objetivo de recuperación (`recovery_target_time`) y `recovery_target_action = 'pause'`; al reanudar después, habría que tener en cuenta que ese standby dejaría de seguir al primario si se promueve.

### 6.4 Switchover controlado

```bash
# 1. En db01 (primario): detener limpiamente tras parar las escrituras de la aplicación
pg_ctl -D /pgdata/17/main stop -m fast
```

```sql
-- 2. En db02 (standby): comprobar que ha aplicado todo y promover
SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();
SELECT pg_promote(wait => true);
```

```bash
# 3. En db01: convertirlo en standby de db02
touch /pgdata/17/main/standby.signal
cat >> /pgdata/17/main/postgresql.auto.conf <<'EOF'
primary_conninfo = 'host=db02 user=replicador application_name=db01 sslmode=verify-full'
EOF
pg_ctl -D /pgdata/17/main start
```

**Qué representa:** intercambio de roles sin pérdida de datos ni reconstrucción: el antiguo primario no tiene cambios que el nuevo no conozca, así que sigue la nueva timeline como standby.

### 6.5 Reincorporar el antiguo primario tras un failover con `pg_rewind`

```bash
# db01 cayó; db02 fue promovido. db01 vuelve a estar disponible (detenido).
pg_rewind --target-pgdata=/pgdata/17/main \
          --source-server="host=db02 user=postgres dbname=postgres sslmode=verify-full" \
          --restore-target-wal --progress
```

```text
pg_rewind: servers diverged at WAL location B/7A0012F8 on timeline 1
pg_rewind: rewinding from last common checkpoint at B/79FF3A10 on timeline 1
pg_rewind: reading source file list
pg_rewind: reading target file list
pg_rewind: reading WAL in target
pg_rewind: need to copy 1824 MB (total source directory size is 412 GB)
pg_rewind: syncing target data directory
pg_rewind: Done!
```

```bash
touch /pgdata/17/main/standby.signal
# primary_conninfo apuntando a db02 (pg_rewind puede escribirlo con --write-recovery-conf)
pg_ctl -D /pgdata/17/main start
```

**Interpretación:** en lugar de copiar 412 GB, `pg_rewind` copió 1,8 GB (los bloques modificados desde la divergencia) y deja db01 listo para seguir a db02. Las transacciones que db01 confirmó tras la divergencia (y que no llegaron a db02) se descartan definitivamente.

### 6.6 Requisito previo para `pg_rewind`

```sql
SHOW data_checksums;   -- on  → pg_rewind utilizable
SHOW wal_log_hints;    -- alternativa si no hay checksums (requiere reinicio para activarlo)
```

**Qué representa:** sin una de estas dos condiciones, `pg_rewind` no puede determinar todos los bloques modificados y se niega a funcionar; la única opción sería reconstruir con `pg_basebackup`. Conviene comprobarlo **antes** de necesitarlo.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL | Oracle Data Guard |
|---|---|---|
| Standby físico | Hot standby (lectura incluida) | Physical standby; lectura con **Active Data Guard** (licencia) |
| Standby lógico | Replicación lógica (otro mecanismo) | Logical standby (SQL Apply) |
| Retraso intencionado | `recovery_min_apply_delay` | Atributo `DELAY` en el destino de redo |
| Promoción | `pg_promote()` | `ALTER DATABASE ... FAILOVER` / broker `FAILOVER` |
| Switchover | Manual o con herramientas | Broker `SWITCHOVER` |
| Reincorporar antiguo primario | `pg_rewind` | **Reinstate** con Flashback Database |
| Conflictos de lectura | Cancelación de consultas / `hot_standby_feedback` | Consultas en Active Data Guard sobre datos consistentes, sin el mismo tipo de cancelaciones |

---

## 8. Enfoque profesional DBA

- **Diseñar la topología** según los objetivos: standby local para HA, remoto para DR, cascada para reducir tráfico, standby con retraso para errores lógicos, standbys dedicados a lectura.
- **Configurar los conflictos** por tipo de standby: retraso mínimo en los de HA, tolerancia en los de informes.
- **Usar `hot_standby_feedback`** con criterio y vigilar su efecto en el bloat del primario.
- **Activar checksums** (o `wal_log_hints`) para poder usar `pg_rewind`.
- **Practicar switchover, failover y reincorporación** con regularidad.
- **Prevenir el split-brain** con cercado y herramientas de HA con consenso.
- **Mantener la configuración** (`postgresql.conf`, `pg_hba.conf`) coherente entre nodos, ya que no se replica.
- **Supervisar** conflictos, retraso, estado de los standbys y `xmin` retenido.
- **Recordar** que la réplica no sustituye a los backups.

---

## 9. Consideraciones técnicas

- **Misma versión mayor y plataforma** en todos los nodos.
- **Solo lectura en el standby**; no se pueden crear objetos ni tablas temporales.
- **Cancelaciones por conflictos** son normales en standbys con consultas largas si no se configuran.
- **`hot_standby_feedback`** traslada el problema al primario (bloat).
- **`recovery_min_apply_delay`** no es compatible con alta disponibilidad inmediata ni con `remote_apply`.
- **Failover asíncrono** puede perder transacciones confirmadas.
- **Tras un failover**, el antiguo primario no puede reincorporarse sin `pg_rewind` o reconstrucción.
- **`promote_trigger_file`** ya no existe (PG 16+).
- **Tablas unlogged** quedan vacías en el nuevo primario.
- **Configuración y slots** no se replican.

---

## 10. Resumen conceptual

- La **replicación física** mantiene copias a nivel de bloque del clúster completo aplicando el WAL del primario; el standby es una **recuperación continua**.
- Tipos: **warm/hot**, **streaming/archivo**, **síncrono/asíncrono**, **en cascada** y **con retraso**.
- El **hot standby** permite lecturas, pero genera **conflictos de recuperación** que se gestionan con `max_standby_*_delay` y `hot_standby_feedback`, con contrapartidas.
- **Promover** termina la recuperación y crea una **nueva timeline**; un **switchover** no pierde datos; un **failover** asíncrono puede perderlos.
- El antiguo primario se reincorpora con **`pg_rewind`** (requiere checksums o `wal_log_hints`) o reconstruyéndolo.
- El **split-brain** es el riesgo principal de la promoción mal controlada.
- No se replican tablas unlogged, configuración ni slots; las secuencias pueden saltar valores tras un failover.

---

## 11. Referencias y documentación

- [High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [Log-Shipping Standby Servers](https://www.postgresql.org/docs/current/warm-standby.html)
- [Failover](https://www.postgresql.org/docs/current/warm-standby-failover.html)
- [Hot Standby (conflictos y consultas permitidas)](https://www.postgresql.org/docs/current/hot-standby.html)
- [Replication — Standby Servers (max_standby_streaming_delay, hot_standby_feedback, recovery_min_apply_delay)](https://www.postgresql.org/docs/current/runtime-config-replication.html#RUNTIME-CONFIG-REPLICATION-STANDBY)
- [pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html)
- [Recovery Control Functions (pg_promote, pg_wal_replay_pause)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-CONTROL)
- [pg_stat_database_conflicts](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-DATABASE-CONFLICTS-VIEW)
- [Oracle Data Guard Concepts and Administration](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/) (referencia comparativa)

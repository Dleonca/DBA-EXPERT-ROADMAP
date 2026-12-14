# Semana 44 · Día 3 — Replicación y alta disponibilidad: Slots

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 11 — Replicación y alta disponibilidad
> **Tema:** Slots de replicación
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **slot de replicación** (*replication slot*) es un objeto persistente del servidor PostgreSQL que **representa a un consumidor de WAL** (un standby, un receptor de WAL o un suscriptor lógico) y registra **hasta dónde ha consumido**. Mientras el slot exista, el servidor **conserva** el WAL (y, si procede, las versiones de filas) que ese consumidor aún necesita, aunque esté desconectado.

### 1.2 Propósito

- Evitar que un standby o receptor de WAL **pierda la continuidad** porque el primario recicló WAL que aún no había recibido.
- Evitar **conflictos** en standbys con `hot_standby_feedback`, conservando el `xmin` aunque el standby se desconecte.
- Ser la **base de la replicación lógica**: cada suscripción usa un slot lógico que guarda su posición de decodificación (semana 45).

### 1.3 Importancia y contexto

En el día 1 se vio que, sin un mecanismo de retención, un standby desconectado demasiado tiempo debe reconstruirse. Los slots resuelven ese problema **de forma exacta** (retienen solo lo necesario, sin adivinar una cantidad fija como `wal_keep_size`), pero introducen un **riesgo serio**: un slot olvidado o un consumidor caído retienen WAL **indefinidamente** hasta llenar el disco del primario. Gestionar slots es una tarea de primer nivel en cualquier entorno replicado.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de slots

| Tipo | Consumidor | Qué retiene |
|---|---|---|
| **Físico** | Standby por streaming, `pg_receivewal`, `pg_basebackup -X stream` (slot temporal) | **WAL** desde `restart_lsn`; con `hot_standby_feedback`, también el **`xmin`** (filas que no se pueden limpiar) |
| **Lógico** | Suscripciones de replicación lógica, herramientas de captura de cambios (CDC) | **WAL** desde `restart_lsn` y el **`catalog_xmin`** (versiones del catálogo necesarias para decodificar) |

### 2.2 Permanentes y temporales

- **Permanentes:** sobreviven a reinicios del servidor; existen hasta que se eliminan explícitamente.
- **Temporales:** existen solo mientras dura la sesión que los creó; se eliminan automáticamente al desconectarse o ante un error. `pg_basebackup -X stream` usa uno por defecto durante el backup.

### 2.3 Posiciones y horizontes de un slot

| Atributo | Significado |
|---|---|
| **`restart_lsn`** | WAL más antiguo que el consumidor puede necesitar; el servidor no elimina WAL desde este punto |
| **`confirmed_flush_lsn`** (lógicos) | Hasta dónde ha confirmado el consumidor lógico haber procesado los cambios |
| **`xmin`** | Horizonte de transacciones que el servidor no puede limpiar (físicos con `hot_standby_feedback`) |
| **`catalog_xmin`** | Horizonte de transacciones para el catálogo del sistema (lógicos) |
| **`active`** / `active_pid` | Si hay una conexión usando el slot en este momento |

### 2.4 Por qué los slots son peligrosos

Un slot **no sabe si su consumidor volverá**. Si el standby se destruye sin eliminar su slot, o si un suscriptor lógico deja de funcionar:

```text
restart_lsn congelado
        │
        ▼
El servidor no recicla el WAL desde ese punto
        │
        ▼
pg_wal crece continuamente
        │
        ▼
Disco lleno → PANIC → el primario se detiene
```

Además, un `xmin` o `catalog_xmin` retenido impide a VACUUM limpiar filas muertas en **todo el clúster** (bloat) y acerca el riesgo de **wraparound** de XID (S39D1, S41D5).

---

## 3. Arquitectura y componentes

### 3.1 Almacenamiento

- Los slots se guardan en **`pg_replslot/<nombre>/`** en el directorio de datos.
- Su estado se escribe a disco en los checkpoints y al apagar.
- **No se replican** a los standbys por la replicación física: tras un failover, el nuevo primario **no tiene** los slots del antiguo (salvo la sincronización de slots lógicos de PG 17, sección 4.5).
- No se incluyen en los backups físicos (`pg_basebackup` excluye su contenido).

### 3.2 Parámetros

| Parámetro | Servidor | Función |
|---|---|---|
| `max_replication_slots` | Origen | Número máximo de slots (por defecto 10); requiere reinicio |
| `primary_slot_name` | Standby | Slot del origen que usará el walreceiver |
| **`max_slot_wal_keep_size`** (PG 13+) | Origen | Límite de WAL que un slot puede retener; si se supera, el slot se **invalida** (`wal_status = lost`) y el WAL se libera. Por defecto `-1` (sin límite) |
| `wal_keep_size` | Origen | Retención fija adicional, independiente de los slots |
| **`idle_replication_slot_timeout`** (PG 18+) | Origen | Invalida slots inactivos durante más del tiempo indicado |
| `hot_standby_feedback` | Standby | Si está activo, el `xmin` del standby se refleja en su slot físico |
| `sync_replication_slots`, `synchronized_standby_slots` (PG 17+) | Standby / primario | Sincronización de slots lógicos a standbys para failover (semana 45) |

### 3.3 Vista `pg_replication_slots`

| Columna | Significado |
|---|---|
| `slot_name`, `plugin`, `slot_type`, `database` | Identificación (plugin y base de datos solo en lógicos) |
| `temporary` | Temporal o permanente |
| `active`, `active_pid` | En uso y por qué proceso |
| `xmin`, `catalog_xmin` | Horizontes retenidos |
| `restart_lsn`, `confirmed_flush_lsn` | Posiciones |
| **`wal_status`** (PG 13+) | `reserved` (dentro de `max_wal_size`), `extended` (por encima, retenido por el slot o `wal_keep_size`), `unreserved` (el WAL ya no está garantizado y se eliminará en el próximo checkpoint), `lost` (WAL eliminado: el slot ya no es usable) |
| **`safe_wal_size`** (PG 13+) | Cuánto WAL más puede generarse antes de que el slot pase a `lost` (con `max_slot_wal_keep_size`) |
| `two_phase` (PG 14+), `failover`, `synced` (PG 17+) | Opciones de slots lógicos |
| **`inactive_since`** (PG 17+) | Desde cuándo está inactivo |
| **`invalidation_reason`** (PG 17+) | Motivo de invalidación: `wal_removed`, `rows_removed`, `wal_level_insufficient`, `idle_timeout` (PG 18)... |
| `conflicting` (PG 16+) | Slot lógico en standby invalidado por conflicto |

Estadísticas de uso de slots lógicos en `pg_stat_replication_slots` (PG 14+).

### 3.4 Funciones

| Función | Uso |
|---|---|
| `pg_create_physical_replication_slot(nombre [, immediately_reserve, temporary])` | Crear slot físico |
| `pg_create_logical_replication_slot(nombre, plugin [, temporary, two_phase, failover])` | Crear slot lógico |
| `pg_drop_replication_slot(nombre)` | Eliminar (no puede estar activo) |
| `pg_replication_slot_advance(nombre, lsn)` | Avanzar un slot sin consumir (descartar WAL/cambios) |
| `pg_copy_physical_replication_slot` / `pg_copy_logical_replication_slot` | Copiar un slot |
| Comandos del protocolo de replicación | `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` (usados por `pg_basebackup -C`, `pg_receivewal --create-slot`) |

---

## 4. Funcionamiento interno

### 4.1 Ciclo de vida de un slot físico

1. **Creación** (`pg_create_physical_replication_slot`, o `pg_basebackup -C -S`). Con `immediately_reserve = true` (o al crearlo durante un backup), el slot **reserva WAL desde el momento de su creación**; sin reserva inmediata, `restart_lsn` queda nulo hasta que se conecte un consumidor.
2. **Conexión** del standby con `primary_slot_name`: el walsender asocia la conexión al slot (`active = true`).
3. **Avance:** cada vez que el standby confirma que ha escrito/sincronizado WAL (*flush*), el walsender avanza `restart_lsn` del slot. Con `hot_standby_feedback`, también actualiza `xmin`.
4. **Desconexión:** el slot queda inactivo, pero **conserva** su posición y su `xmin`.
5. **Checkpoint:** al reciclar WAL, el servidor calcula el mínimo `restart_lsn` de todos los slots (y `wal_keep_size`) y no elimina segmentos posteriores a ese punto.
6. **Invalidación** (si se configuró `max_slot_wal_keep_size` o `idle_replication_slot_timeout`): si el slot retiene demasiado WAL o está inactivo demasiado tiempo, se invalida; el WAL se libera y el standby asociado deberá recurrir al archivo o reconstruirse.
7. **Eliminación** explícita cuando el consumidor desaparece.

### 4.2 Slots en un standby

- Un standby puede tener **sus propios slots físicos** para los standbys en cascada que replican de él.
- Desde **PG 16**, un standby puede tener **slots lógicos** (decodificación lógica desde un standby).
- Tras promover el standby, sus slots locales siguen existiendo; los slots que tenía el antiguo primario no.

### 4.3 Slots y `hot_standby_feedback`

```text
Standby: consulta larga con snapshot antiguo (xmin = 81200)
     │ hot_standby_feedback = on
     ▼
Primario: slot "standby_db02" con xmin = 81200
     │
     ▼
VACUUM no puede eliminar versiones de filas posteriores a 81200 en ningún lugar del clúster
```

- Sin slot, el `xmin` del feedback desaparece cuando el standby se desconecta; con slot, **persiste** mientras el slot exista.
- Ventaja: menos cancelaciones en el standby (día 2). Riesgo: bloat en el primario mientras haya consultas largas en el standby, o mientras el slot conserve un `xmin` antiguo.

### 4.4 Slots lógicos (adelanto de la semana 45)

- Cada slot lógico está asociado a **una base de datos** y a un **plugin de salida** (`pgoutput` para la replicación lógica nativa, otros para CDC).
- Retiene WAL desde `restart_lsn` y `catalog_xmin` (versiones de tablas del catálogo necesarias para interpretar el WAL).
- Un suscriptor caído o desactivado sin eliminar el slot provoca el mismo problema de retención que un slot físico, más la retención de catálogo.
- Requiere `wal_level = logical`.

### 4.5 Failover de slots lógicos (PG 17+)

Antes de PG 17, tras promover un standby, los suscriptores lógicos no podían continuar porque el nuevo primario no tenía sus slots. Desde PG 17:

- Un slot lógico creado con `failover = true` puede **sincronizarse** a standbys físicos (`sync_replication_slots = on` en el standby, con `hot_standby_feedback` y `primary_slot_name`).
- **`synchronized_standby_slots`** en el primario indica qué standbys físicos deben haber recibido el WAL antes de que los consumidores lógicos lo reciban, para que el slot sincronizado nunca esté "por delante" del standby.
- Tras promover el standby, los suscriptores pueden continuar desde el slot sincronizado.

Se desarrollará en la semana 45.

---

## 5. Conceptos técnicos importantes

### 5.1 Slots frente a `wal_keep_size` frente a archivo

| Mecanismo | Precisión | Riesgo de perder continuidad | Riesgo para el primario |
|---|---|---|---|
| `wal_keep_size` | Cantidad fija, independiente del consumidor | Sí, si el retraso supera la cantidad | Bajo (consumo fijo y conocido) |
| Slot sin límite | Exacta | No | **Alto**: retención ilimitada |
| Slot con `max_slot_wal_keep_size` | Exacta hasta el límite | Sí, al invalidarse | Acotado |
| Archivo de WAL + `restore_command` | Según retención del archivo | Bajo, si el archivo es fiable | Ninguno en `pg_wal` |

Una práctica habitual es combinar **slot con límite** + **archivo de WAL**: el slot garantiza la continuidad en desconexiones normales; si se invalida, el standby se pone al día desde el archivo.

### 5.2 Cálculo del WAL retenido

```sql
SELECT slot_name,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retenido
FROM   pg_replication_slots;
```

En un standby se usa `pg_last_wal_receive_lsn()` o `pg_last_wal_replay_lsn()` en lugar de `pg_current_wal_lsn()` para los slots locales.

### 5.3 Edad de los horizontes

```sql
SELECT slot_name, age(xmin) AS edad_xmin, age(catalog_xmin) AS edad_catalog_xmin
FROM   pg_replication_slots;
```

Una edad creciente indica que el slot impide la limpieza; si se acerca a los cientos de millones de transacciones, el riesgo de wraparound es real.

### 5.4 Alertas recomendadas

| Condición | Motivo |
|---|---|
| Slot inactivo más de N minutos | Consumidor caído o eliminado |
| WAL retenido por un slot por encima de un umbral | Riesgo de llenar `pg_wal` |
| `wal_status` en `unreserved` o `lost` | Slot a punto de invalidarse o ya invalidado |
| Edad de `xmin`/`catalog_xmin` alta | Bloat y riesgo de wraparound |
| Espacio libre del volumen de `pg_wal` | Último indicador antes de la parada |

### 5.5 Nomenclatura y gestión

- Nombres de slot: solo minúsculas, números y guion bajo; conviene que identifiquen al consumidor (`standby_db02`, `sub_inventario`, `cdc_kafka`).
- **Inventario**: cada slot debe tener un responsable y un consumidor conocido.
- **Procedimiento de retirada**: al eliminar un standby o una suscripción, eliminar su slot como parte del mismo procedimiento.

---

## 6. Ejemplos ilustrativos

### 6.1 Crear un slot físico y usarlo en un standby

```sql
-- En el primario
SELECT pg_create_physical_replication_slot('standby_db02', true);
--  (standby_db02, B/4F000028)
```

```ini
# postgresql.auto.conf del standby db02
primary_conninfo  = 'host=db01 user=replicador application_name=db02 sslmode=verify-full'
primary_slot_name = 'standby_db02'
```

**Qué representa:** el slot reserva WAL desde su creación (`immediately_reserve = true`), de modo que no se pierde nada entre la creación y la primera conexión del standby.

### 6.2 Estado de los slots

```sql
SELECT slot_name, slot_type, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retenido,
       pg_size_pretty(safe_wal_size)                                       AS margen,
       inactive_since,
       age(xmin)                                                           AS edad_xmin
FROM   pg_replication_slots
ORDER  BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;
```

```text
 slot_name      | slot_type | active | wal_status | wal_retenido | margen  | inactive_since                | edad_xmin
----------------+-----------+--------+------------+--------------+---------+-------------------------------+-----------
 standby_db03   | physical  | f      | extended   | 58 GB        | 6144 MB | 2026-12-20 03:12:44.10+00     |   4821390
 standby_db02   | physical  | t      | reserved   | 12 MB        | 63 GB   |                               |       210
 sub_inventario | logical   | t      | reserved   | 220 MB       | 63 GB   |                               |
```

**Interpretación:** `standby_db03` lleva inactivo desde las 03:12, retiene 58 GB de WAL y un `xmin` de casi 5 millones de transacciones; quedan 6 GB antes de que `max_slot_wal_keep_size` lo invalide. Hay que averiguar si `db03` volverá (y cuándo) o si debe eliminarse su slot. (`inactive_since` existe desde PG 17.)

### 6.3 Limitar la retención

```ini
# postgresql.conf del primario
max_slot_wal_keep_size = 64GB
```

```sql
-- Tras superar el límite:
SELECT slot_name, wal_status, invalidation_reason FROM pg_replication_slots;
--  standby_db03 | lost | wal_removed
```

**Qué representa:** el primario se protege: el slot se invalida y el WAL se libera. `db03` ya no puede continuar desde el slot; si existe un archivo de WAL accesible mediante `restore_command`, podrá ponerse al día desde él (y el slot tendrá que recrearse); si no, deberá reconstruirse.

### 6.4 Invalidación de slots inactivos (PG 18+)

```ini
idle_replication_slot_timeout = '2d'
```

**Qué representa:** cualquier slot inactivo durante más de dos días se invalida automáticamente (`invalidation_reason = idle_timeout`), complementando el límite por tamaño. Útil para slots olvidados en entornos con muchos consumidores.

### 6.5 Retirar un standby correctamente

```sql
-- 1. Detener el standby db03 (en su servidor)
-- 2. En el primario, comprobar que el slot está inactivo y eliminarlo
SELECT active FROM pg_replication_slots WHERE slot_name = 'standby_db03';   -- f
SELECT pg_drop_replication_slot('standby_db03');
```

**Qué representa:** el paso que se olvida con frecuencia al desmantelar réplicas. Sin él, el slot retendría WAL indefinidamente.

### 6.6 Diagnóstico de `pg_wal` lleno por un slot

```text
LOG:  could not write to file "pg_wal/xlogtemp.48211": No space left on device
PANIC:  could not write to file "pg_wal/xlogtemp.48211": No space left on device
```

```sql
-- Tras liberar espacio de forma segura y arrancar (S41D5):
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))
FROM   pg_replication_slots;
--  cdc_antiguo | f | 340 GB
```

**Interpretación:** un slot lógico de una herramienta de CDC retirada retenía 340 GB. Se confirma con su responsable que ya no se usa, se elimina el slot y el WAL se recicla en los siguientes checkpoints. Prevención: límites, alertas e inventario de slots.

### 6.7 Slot de un receptor de WAL

```bash
pg_receivewal -h db01 -U replicador -S archivo_stream --create-slot --if-not-exists
pg_receivewal -h db01 -U replicador -S archivo_stream -D /archivo_wal/db01 --synchronous
```

**Qué representa:** un slot físico que garantiza que el receptor de WAL (S41D1) no pierda segmentos durante sus reinicios. Sujeto a los mismos riesgos si el receptor deja de funcionar.

---

## 7. Comparación con Oracle Database

| Aspecto | PostgreSQL slots | Oracle |
|---|---|---|
| Retención de logs para standbys | Slots físicos (o `wal_keep_size`, archivo) | Archived logs en la FRA, con `ARCHIVELOG DELETION POLICY TO APPLIED ON [ALL] STANDBY`; FAL para resolver huecos |
| Retención para captura lógica | Slots lógicos (`restart_lsn`, `catalog_xmin`) | Capture de GoldenGate/XStream con su propio punto de inicio (*checkpoint*), logs retenidos según la configuración de captura |
| Riesgo de llenado | `pg_wal` lleno → parada del primario | FRA llena → bloqueo del archivado (ORA-00257) |
| Límite automático | `max_slot_wal_keep_size`, `idle_replication_slot_timeout` | Gestión de espacio de la FRA y políticas de borrado |

---

## 8. Enfoque profesional DBA

- **Usar slots** para standbys y consumidores críticos, **siempre con límite** (`max_slot_wal_keep_size`) y, si es posible, con archivo de WAL como respaldo.
- **Mantener un inventario** de slots con su consumidor y responsable.
- **Eliminar el slot** al retirar cualquier standby, receptor o suscripción.
- **Alertar** sobre slots inactivos, WAL retenido, `wal_status` y edad de `xmin`/`catalog_xmin`.
- **Tener en cuenta los slots en los failovers**: no se replican (salvo sincronización de slots lógicos en PG 17+); deben recrearse en el nuevo primario para los standbys que lo sigan.
- **Evaluar `hot_standby_feedback`** junto con los slots por su efecto en el bloat.
- **Dimensionar `pg_wal`** considerando la retención máxima permitida a los slots.

---

## 9. Consideraciones técnicas

- **Sin límite**, un slot inactivo puede detener el primario por disco lleno.
- **Un slot invalidado** no se recupera: hay que recrearlo y el consumidor debe resincronizarse (archivo de WAL, reconstrucción o resincronización lógica).
- **Los slots no se replican** con la replicación física ni se incluyen en backups (salvo sincronización de slots lógicos, PG 17+).
- **`xmin` y `catalog_xmin` retenidos** provocan bloat y riesgo de wraparound.
- **Un slot activo no se puede eliminar**: primero hay que desconectar al consumidor.
- **`max_replication_slots`** requiere reinicio para cambiarse.
- **Columnas y parámetros** dependen de la versión (`wal_status` PG 13, `inactive_since`/`invalidation_reason` PG 17, `idle_replication_slot_timeout` PG 18).

---

## 10. Resumen conceptual

- Un **slot de replicación** registra la posición de un consumidor de WAL y hace que el servidor **conserve** el WAL (y horizontes de limpieza) que necesita.
- **Físicos** (standbys, receptores de WAL) y **lógicos** (replicación lógica, CDC); **permanentes** o **temporales**.
- Atributos clave: **`restart_lsn`**, **`xmin`**, **`catalog_xmin`**, **`active`**, **`wal_status`**, **`safe_wal_size`**.
- Ventaja: continuidad exacta del WAL. Riesgo: **retención ilimitada** que llena `pg_wal` y provoca bloat.
- Protecciones: **`max_slot_wal_keep_size`** (PG 13+), **`idle_replication_slot_timeout`** (PG 18+), alertas, inventario y eliminación al retirar consumidores.
- No se replican ni se respaldan; desde PG 17 los slots lógicos pueden **sincronizarse** a standbys para failover.

---

## 11. Referencias y documentación

- [Replication Slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)
- [pg_replication_slots](https://www.postgresql.org/docs/current/view-pg-replication-slots.html)
- [Replication Management Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-REPLICATION)
- [Replication — Sending Servers (max_slot_wal_keep_size, idle_replication_slot_timeout)](https://www.postgresql.org/docs/current/runtime-config-replication.html#RUNTIME-CONFIG-REPLICATION-SENDER)
- [Logical Decoding — Replication Slots](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)
- [Logical Replication Failover (PG 17+)](https://www.postgresql.org/docs/current/logical-replication-failover.html)
- [pg_stat_replication_slots](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-SLOTS-VIEW)
- [Notas de versión de PostgreSQL](https://www.postgresql.org/docs/release/)

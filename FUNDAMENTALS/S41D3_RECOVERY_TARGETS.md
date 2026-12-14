# Semana 41 · Día 3 — Backup y recuperación avanzada: Recovery targets

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Recovery targets (objetivos de recuperación)
> **Motor:** PostgreSQL (referencia: versiones 16, 17 y 18; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

Un **objetivo de recuperación** (*recovery target*) es el **punto exacto del flujo de WAL en el que una recuperación desde archivo debe detenerse**. Se expresa mediante un único parámetro `recovery_target*` (por hora, por transacción, por LSN, por punto de restauración con nombre o "en cuanto sea consistente"), complementado con parámetros que determinan si el punto se incluye, qué timeline seguir y qué hacer al alcanzarlo.

### 1.2 Propósito

El día 2 se estudió el **proceso** de PITR. Hoy se estudia la **precisión**: cómo indicar a PostgreSQL dónde parar para que el clúster recuperado contenga **todo lo correcto y nada de lo erróneo**.

- Detenerse **demasiado tarde** reintroduce el error.
- Detenerse **demasiado pronto** pierde transacciones legítimas.

### 1.3 Importancia

En un incidente real, la información disponible suele ser imprecisa: "alguien borró los datos sobre las 11:40". Convertir esa información en un objetivo exacto, y entender cómo PostgreSQL lo interpreta, es una de las habilidades más importantes de un DBA en recuperación.

---

## 2. Fundamentos y conceptos

### 2.1 Qué "ve" la recuperación

La recuperación avanza registro a registro por el WAL. Los objetivos se evalúan sobre los **registros de fin de transacción** (commit y abort) y, en el caso de los puntos de restauración, sobre registros especiales. Esto tiene una implicación fundamental:

> Una transacción se recupera **completa o no se recupera**. No existe la posibilidad de detenerse "a mitad" de una transacción: sus cambios se hacen visibles en su commit.

Por tanto, "detenerse a las 11:42:00" significa en realidad "recuperar todas las transacciones **confirmadas** antes de las 11:42:00 (o hasta ese instante inclusive) y ninguna confirmada después".

### 2.2 Tipos de objetivo

| Parámetro | Valor | Se detiene en... |
|---|---|---|
| **`recovery_target = 'immediate'`** | — | El **punto de consistencia** del backup base: lo antes posible |
| **`recovery_target_name`** | Nombre creado con `pg_create_restore_point()` | El punto de restauración con ese nombre |
| **`recovery_target_time`** | Marca de tiempo (`timestamptz`) | La primera transacción cuyo commit/abort tiene una hora posterior (o igual, según `inclusive`) |
| **`recovery_target_xid`** | ID de transacción | El commit de esa transacción |
| **`recovery_target_lsn`** (PG 10+) | LSN (`pg_lsn`) | Ese LSN del WAL |

**Solo puede especificarse uno** de estos objetivos; si se configuran varios, el servidor no arranca con error. Si no se especifica ninguno, la recuperación continúa hasta el **final del WAL disponible**.

### 2.3 Parámetros complementarios

| Parámetro | Valores | Efecto |
|---|---|---|
| **`recovery_target_inclusive`** | `on` (por defecto) / `off` | Con `on`, se detiene **después** del objetivo (lo incluye); con `off`, **antes**. Aplica a `time`, `xid` y `lsn` |
| **`recovery_target_timeline`** | `latest` (por defecto desde PG 12), `current`, o un número | Timeline por la que avanza la recuperación |
| **`recovery_target_action`** | `pause` (por defecto), `promote`, `shutdown` | Qué hacer al alcanzar el objetivo |

### 2.4 Inclusivo frente a exclusivo

Para un error en una transacción conocida, la combinación correcta depende del tipo de objetivo:

| Objetivo | Para **excluir** la transacción errónea | Para **incluir** una transacción concreta |
|---|---|---|
| `recovery_target_xid = X` | `inclusive = off` (detenerse antes del commit de X) | `inclusive = on` (detenerse tras el commit de X) |
| `recovery_target_lsn = L` | `L` = LSN del registro erróneo, `inclusive = off` | `L` = LSN del registro deseado, `inclusive = on` |
| `recovery_target_time = T` | `T` = un instante anterior al commit erróneo, con cualquiera de los dos valores; o la hora exacta del commit erróneo con `inclusive = off` | `T` = hora del commit deseado, `inclusive = on` |

---

## 3. Arquitectura y componentes

### 3.1 Objetivo por tiempo (`recovery_target_time`)

- Se compara con la **marca de tiempo registrada en el WAL** en los registros de commit y abort (la hora de confirmación, no la de inicio de la transacción).
- Se recomienda indicar siempre la **zona horaria** explícita (`'2026-12-16 11:42:00+00'` o `'2026-12-16 11:42:00 America/Bogota'`): si no se indica, se interpreta con la zona horaria del servidor (`timezone` en la configuración), lo que puede diferir de la zona del usuario que informó del incidente.
- Es el objetivo más usado porque es el que conoce la gente ("a las 11:40"), pero también el más **impreciso**: varias transacciones pueden confirmarse en el mismo segundo, y la hora informada puede no ser exacta.
- La precisión del registro es de **microsegundos**.

### 3.2 Objetivo por transacción (`recovery_target_xid`)

- Detiene la recuperación en el commit de la transacción indicada.
- **Matiz importante:** los XID se asignan en el **inicio** de la transacción, pero las transacciones **se confirman en otro orden**. La recuperación incluye las transacciones que **confirmaron antes** que la transacción objetivo (y opcionalmente esta), aunque tengan un XID mayor. No se debe razonar "todas las de XID menor".
- Útil cuando se conoce el XID de la transacción errónea (por logs, por `pg_waldump`, por auditoría).

### 3.3 Objetivo por LSN (`recovery_target_lsn`)

- La forma **más precisa**: identifica una posición exacta del flujo de WAL.
- Requiere localizar el LSN, normalmente analizando el WAL con **`pg_waldump`**.
- Es el método preferido cuando la precisión importa (por ejemplo, un `DROP TABLE` en un sistema con mucha actividad, donde en el mismo segundo hay cientos de transacciones legítimas).

### 3.4 Objetivo por nombre (`recovery_target_name`)

- **`SELECT pg_create_restore_point('nombre');`** escribe en el WAL un registro especial con ese nombre (requiere privilegios de superusuario o permisos concedidos sobre la función) y devuelve su LSN.
- La recuperación se detiene al encontrar el **primer** punto con ese nombre (los nombres no tienen por qué ser únicos; conviene usar nombres únicos, por ejemplo con fecha y hora).
- Uso típico: **antes de una operación de riesgo** (despliegue, migración de datos, carga masiva) se crea un punto de restauración; si algo sale mal, se recupera exactamente hasta él.
- `recovery_target_inclusive` no aplica a puntos de restauración.

### 3.5 `recovery_target = 'immediate'`

- La recuperación termina en cuanto el clúster es **consistente**: el estado del backup base al final de su copia.
- Útil para:
  - Restaurar un backup "tal cual", sin aplicar WAL posterior.
  - Clonar rápidamente el estado de un backup.
  - Verificar que un backup base es restaurable (día 4).

### 3.6 `recovery_target_timeline`

| Valor | Comportamiento |
|---|---|
| **`latest`** (por defecto PG 12+) | Sigue la timeline más reciente que encuentre en el archivo (a través de los archivos `.history`) |
| **`current`** | Permanece en la timeline del backup base |
| **Número** (p. ej., `'2'`) | Sigue una timeline concreta |

Ejemplo: tras un PITR anterior que creó la timeline 2, si se descubre que se eligió mal el punto y se quiere un punto de la **historia original** (timeline 1) posterior a la bifurcación, hay que indicar `recovery_target_timeline = '1'` (o `current`, si el backup base es de la timeline 1); con `latest`, la recuperación seguiría por la timeline 2.

### 3.7 `recovery_target_action`

| Valor | Comportamiento | Uso |
|---|---|---|
| **`pause`** (por defecto) | Detiene la reaplicación y espera; permite consultas de solo lectura si `hot_standby = on` | Inspeccionar antes de decidir |
| **`promote`** | Finaliza la recuperación y abre la base de datos para escritura | Procedimientos automatizados con objetivo seguro |
| **`shutdown`** | Detiene el servidor tras alcanzar el objetivo | Preparar una copia en un estado concreto sin abrirla; al rearrancar, vuelve a entrar en recuperación salvo que se cambie la configuración |

Si `hot_standby` está desactivado, `pause` se comporta como `shutdown`.

---

## 4. Funcionamiento interno

### 4.1 Evaluación del objetivo durante la reaplicación

Para cada registro de WAL leído, el proceso startup:

1. Si es un registro de **commit o abort** y el objetivo es `time` o `xid`, comprueba si se ha alcanzado:
   - **time:** compara la marca de tiempo del registro con el objetivo.
   - **xid:** compara el XID del registro con el objetivo.
2. Si el objetivo es **lsn**, compara la posición del registro con el LSN objetivo.
3. Si es un **punto de restauración** y el objetivo es `name`, compara el nombre.
4. Si el objetivo se alcanza:
   - Con `inclusive = off` (o en el caso de time cuando el commit es posterior), **no** aplica el registro y se detiene **antes**.
   - Con `inclusive = on`, aplica el registro y se detiene **después**.
5. Registra en el log el motivo y la posición de la parada (`recovery stopping before/after commit of transaction ...`).
6. Ejecuta `recovery_target_action`.

Los registros que no son de fin de transacción (inserciones, actualizaciones...) se aplican sin detenerse: los cambios de una transacción no confirmada quedan en las páginas pero **no son visibles**, porque su transacción nunca consta como confirmada en el clúster recuperado y se considera abortada.

### 4.2 Pausa y decisión

Con `pause`:

1. La reaplicación se detiene; el estado de pausa es visible con `pg_get_wal_replay_pause_state()` (PG 14+).
2. Se inspeccionan los datos con consultas de solo lectura.
3. Opciones:
   - **El punto es correcto:** `SELECT pg_promote();` (o `pg_wal_replay_resume()`, que en este estado finaliza la recuperación).
   - **El punto es demasiado temprano:** se puede **cambiar el objetivo a uno posterior** y reiniciar el servidor; la recuperación continuará desde donde estaba (los restartpoints permiten no empezar de cero).
   - **El punto es demasiado tardío** (el error ya está aplicado): no se puede retroceder; hay que **restaurar de nuevo el backup base** y repetir con un objetivo anterior.

Por eso, ante la duda, conviene empezar con un objetivo **ligeramente anterior** y avanzar progresivamente: avanzar es posible, retroceder no.

### 4.3 Localizar el objetivo con `pg_waldump`

`pg_waldump` decodifica segmentos de WAL y muestra sus registros: gestor de recursos (*resource manager*), LSN, XID, tipo de registro y descripción. Permite encontrar:

- El commit de un `DROP TABLE` (registros del gestor `Storage`/`Transaction` que mencionan la eliminación de archivos de una relación).
- Un `TRUNCATE`.
- Commits de una transacción concreta y su hora exacta.

Para relacionar registros con tablas, se usan los **relfilenodes** (`base/<oid_bd>/<relfilenode>`), que se pueden obtener de un backup o del catálogo (`pg_relation_filenode()`), teniendo en cuenta que operaciones como `TRUNCATE`, `VACUUM FULL` o `CLUSTER` cambian el relfilenode.

### 4.4 Otras fuentes para determinar el objetivo

| Fuente | Información |
|---|---|
| **Log de PostgreSQL** con `log_statement = 'ddl'` o `'mod'`, y `log_line_prefix` con `%m` (hora), `%x` (XID), `%p`, `%u`, `%d` | Hora exacta y XID de la sentencia errónea |
| **`track_commit_timestamp = on`** | Permite consultar `pg_xact_commit_timestamp(xid)` y relacionar XID y hora |
| **Auditoría** (por ejemplo, la extensión `pgaudit`) | Sentencias ejecutadas, usuario y hora |
| **Logs de la aplicación o del despliegue** | Hora de inicio de la operación |
| **Puntos de restauración** creados antes de operaciones de riesgo | Objetivo exacto sin investigación |

La preparación (logs adecuados, puntos de restauración) se hace **antes** del incidente.

---

## 5. Conceptos técnicos importantes

### 5.1 Precisión por tipo de objetivo

| Objetivo | Precisión | Facilidad de obtención | Riesgo |
|---|---|---|---|
| `immediate` | Fija (fin del backup) | Inmediata | No avanza más allá del backup |
| `name` | Exacta | Inmediata (si se creó antes) | Requiere previsión |
| `lsn` | Exacta | Requiere análisis con `pg_waldump` | Errores al identificar el registro |
| `xid` | Exacta para esa transacción | Requiere logs o análisis | Malinterpretar el orden de commits |
| `time` | Aproximada (segundo informado vs commits reales) | Fácil | Incluir o excluir transacciones del mismo instante |

### 5.2 Transacciones concurrentes con el error

Un error rara vez está aislado en el tiempo. Entre el instante anterior al error y el error mismo pueden haberse confirmado transacciones legítimas, y después del error otras transacciones legítimas habrán seguido. Un PITR siempre **pierde lo posterior al objetivo**; por eso, en errores localizados, se recupera en un servidor auxiliar y se reintroducen solo los datos afectados (día 2).

### 5.3 Objetivo no alcanzado

- Si el objetivo es posterior al último WAL disponible, o hay un hueco en el archivo, desde **PG 13** la recuperación termina con **FATAL** en lugar de abrir la base de datos en un punto anterior.
- Si el objetivo es anterior al **punto de consistencia** del backup base, no es alcanzable con ese backup: el servidor lo indica con error y hay que usar un backup base anterior.

### 5.4 Zonas horarias y relojes

- La hora del WAL proviene del reloj del servidor de base de datos al confirmar. Si los relojes de la aplicación y del servidor difieren, la hora informada por la aplicación puede no coincidir.
- Los servidores deben estar sincronizados (NTP/chrony).
- Indicar siempre la zona horaria en `recovery_target_time`.

---

## 6. Ejemplos ilustrativos

### 6.1 Punto de restauración antes de un despliegue

```sql
-- Antes de la migración de datos de la versión 5.2 de la aplicación
SELECT pg_create_restore_point('antes_release_5_2_2026-12-16_2200');
--  pg_create_restore_point
-- -------------------------
--  A/61002F18

SELECT pg_switch_wal();   -- opcional: forzar el archivado inmediato del segmento
```

```ini
# Si el despliegue sale mal, configuración de recuperación:
recovery_target_name   = 'antes_release_5_2_2026-12-16_2200'
recovery_target_action = 'pause'
```

**Qué representa:** un objetivo exacto creado preventivamente. Es la práctica más sencilla y fiable para operaciones planificadas de riesgo.

### 6.2 Objetivo por tiempo con zona horaria y exclusión

```ini
recovery_target_time      = '2026-12-16 11:42:00-05'   # hora de Bogotá, explícita
recovery_target_inclusive = off
recovery_target_action    = 'pause'
```

**Qué representa:** recuperar todas las transacciones confirmadas antes de las 11:42:00 (UTC−5). La recuperación se detendrá antes del primer commit con hora igual o posterior.

### 6.3 Localizar un `DROP TABLE` con `pg_waldump`

```bash
# Relfilenode de la tabla antes del borrado (obtenido de un backup o del catálogo):
#   base/16384/24611  →  base de datos OID 16384, relfilenode 24611

pg_waldump -p /archivo_wal/db01 \
           -s A/4F000000 -e A/50000000 \
           | grep -E 'COMMIT|24611'
```

```text
rmgr: Transaction len (rec/tot):     34/    34, tx:    9188229, lsn: A/4F2B1A40, prev A/4F2B1A08, desc: COMMIT 2026-12-16 11:41:58.207301 UTC
rmgr: Transaction len (rec/tot):     66/    66, tx:    9188231, lsn: A/4F2B3C88, prev A/4F2B3C40, desc: COMMIT 2026-12-16 11:42:03.512944 UTC; rels: base/16384/24611; ...
rmgr: Transaction len (rec/tot):     34/    34, tx:    9188232, lsn: A/4F2B3D10, prev A/4F2B3CC8, desc: COMMIT 2026-12-16 11:42:03.514120 UTC
```

**Interpretación:** el commit de la transacción 9188231, en el LSN `A/4F2B3C88`, incluye en su descripción la eliminación de los archivos de la relación `base/16384/24611`: es el `DROP TABLE`. La salida real puede variar entre versiones; lo esencial es localizar el registro de commit que libera los archivos de la relación. El objetivo preciso es:

```ini
recovery_target_lsn       = 'A/4F2B3C88'
recovery_target_inclusive = off
recovery_target_action    = 'pause'
```

o, equivalentemente:

```ini
recovery_target_xid       = '9188231'
recovery_target_inclusive = off
```

Observar que la transacción 9188232 se confirmó 1 ms después: un objetivo por tiempo con precisión de segundos (`11:42:03`) habría sido ambiguo.

### 6.4 Restaurar solo hasta la consistencia del backup

```ini
recovery_target        = 'immediate'
recovery_target_action = 'promote'
```

**Qué representa:** el clúster se abre en el estado en que terminó la copia del backup base, sin aplicar WAL posterior. Útil para verificar backups o crear copias de ese momento.

### 6.5 Elegir la timeline correcta

```text
Timeline 1: ──── B1 ───────●──────────X────────────►   (X = punto deseado, posterior a la bifurcación)
                           │
Timeline 2:                └──────────────────────►   (creada por un PITR anterior, en un punto demasiado temprano)
```

```ini
recovery_target_timeline = '1'
recovery_target_time     = '2026-12-16 11:50:00+00'
```

**Qué representa:** con el valor por defecto `latest`, la recuperación desde B1 seguiría por la timeline 2 al pasar por la bifurcación y nunca llegaría a X. Indicando la timeline 1, se recorre la historia original hasta el punto deseado.

### 6.6 Avanzar progresivamente durante una pausa

```ini
# Primer intento: objetivo deliberadamente temprano
recovery_target_time = '2026-12-16 11:35:00+00'
```

```sql
-- En pausa: los datos están bien, pero faltan transacciones legítimas entre 11:35 y 11:42
```

```ini
# Se modifica el objetivo a un punto posterior y se reinicia el servidor
recovery_target_time = '2026-12-16 11:41:59+00'
```

**Qué representa:** como avanzar es posible y retroceder no, una estrategia prudente es detenerse primero en un punto seguro y avanzar en pasos más pequeños hasta el límite justo anterior al error.

### 6.7 Registro útil para futuras recuperaciones

```ini
# postgresql.conf — preparar la información necesaria para objetivos precisos
log_line_prefix        = '%m [%p] %q%u@%d xid=%x '
log_statement          = 'ddl'
track_commit_timestamp = on
```

**Qué representa:** cada sentencia DDL queda registrada con hora en milisegundos, usuario, base de datos y XID (el XID se muestra si la transacción ya tiene uno asignado), y PostgreSQL guarda la hora de commit de cada transacción. Ante un `DROP TABLE` erróneo, el log proporciona el XID directamente. `track_commit_timestamp` requiere reinicio y tiene un pequeño coste de almacenamiento.

---

## 7. Comparación con Oracle Database

| Objetivo | PostgreSQL | Oracle (RMAN / SQL*Plus) |
|---|---|---|
| Por tiempo | `recovery_target_time` | `UNTIL TIME` |
| Por posición del log | `recovery_target_lsn` | `UNTIL SCN`, `UNTIL SEQUENCE` (número de secuencia de log) |
| Por transacción | `recovery_target_xid` | No como objetivo directo de recuperación; se identifica el SCN con LogMiner o Flashback Transaction Query |
| Punto con nombre | `pg_create_restore_point()` + `recovery_target_name` | **Restore points** (`CREATE RESTORE POINT`), incluidos *guaranteed restore points* con Flashback Database |
| Hasta la consistencia | `recovery_target = 'immediate'` | Recuperación hasta el fin del backup (`RECOVER ... UNTIL` el SCN de fin) |
| Línea histórica | Timelines | Incarnations (`RESET DATABASE TO INCARNATION`) |
| Análisis del log | `pg_waldump` | LogMiner |

---

## 8. Enfoque profesional DBA

- **Preparar los objetivos antes de necesitarlos:** puntos de restauración antes de operaciones de riesgo, logs con XID y hora, `track_commit_timestamp`, auditoría.
- **Preferir objetivos exactos** (`name`, `lsn`, `xid`) cuando la actividad es alta; usar `time` cuando no hay más información, con zona horaria explícita y margen prudente.
- **Usar `pause` siempre** que haya intervención humana, e inspeccionar antes de promover.
- **Avanzar progresivamente** si hay dudas: empezar temprano y acercarse al error.
- **Dominar `pg_waldump`** para localizar con precisión operaciones destructivas.
- **Comprender las timelines** antes de encadenar recuperaciones.
- **Documentar** en el informe del incidente el objetivo usado, el motivo y lo que se recuperó y perdió.
- **Mantener los relojes sincronizados** en servidores de base de datos y aplicación.

---

## 9. Consideraciones técnicas

- **Solo un objetivo** `recovery_target*` a la vez.
- **`recovery_target_inclusive`** no aplica a `name` ni a `immediate`.
- **Los XID no indican orden de commit.**
- **`recovery_target_time` sin zona horaria** usa la del servidor.
- **`latest` como timeline por defecto** (PG 12+) puede llevar por una rama no deseada tras PITR anteriores.
- **Objetivo anterior a la consistencia del backup** o posterior al WAL disponible: error (desde PG 13, explícito).
- **`pause` sin `hot_standby`** equivale a `shutdown`.
- **Los cambios de configuración del objetivo** requieren reiniciar el servidor para tener efecto.
- **`pg_waldump`** debe ser de la misma versión mayor que el WAL que analiza, y su formato de salida puede variar entre versiones.
- **Puntos de restauración** solo son útiles si el WAL que los contiene se archiva.

---

## 10. Resumen conceptual

- Un **recovery target** define dónde se detiene la reaplicación del WAL en una recuperación desde archivo.
- Tipos: **`immediate`**, **`name`** (punto de restauración), **`time`**, **`xid`** y **`lsn`**; solo uno a la vez; sin objetivo se aplica todo el WAL disponible.
- La recuperación se detiene en **límites de transacción**: cada transacción se recupera completa o no se recupera.
- **`recovery_target_inclusive`** decide si se incluye el objetivo; **`recovery_target_timeline`** qué rama de la historia seguir; **`recovery_target_action`** (`pause`, `promote`, `shutdown`) qué hacer al llegar.
- **Avanzar es posible, retroceder no:** ante la duda, empezar con un objetivo anterior.
- **`pg_waldump`**, los logs con XID y los **puntos de restauración** permiten objetivos exactos.
- La precisión del objetivo determina cuántos datos legítimos se pierden y si el error se reintroduce.

---

## 11. Referencias y documentación

- [Write Ahead Log — Recovery Target](https://www.postgresql.org/docs/current/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY-TARGET)
- [Continuous Archiving and Point-in-Time Recovery — Timelines](https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-TIMELINES)
- [Backup Control Functions (pg_create_restore_point)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-BACKUP)
- [Recovery Control Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-CONTROL)
- [pg_waldump](https://www.postgresql.org/docs/current/pgwaldump.html)
- [Error Reporting and Logging (log_line_prefix, log_statement)](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Replication — track_commit_timestamp](https://www.postgresql.org/docs/current/runtime-config-replication.html)
- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) (referencia comparativa)

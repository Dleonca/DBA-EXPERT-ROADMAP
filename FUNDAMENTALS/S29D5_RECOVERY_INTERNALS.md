# La recuperación por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** el WAL, los *checkpoints* y el archivado se estudiaron en [S29D1](S29D1_WAL.md), [S29D2](S29D2_CHECKPOINTS.md) y [S29D4](S29D4_ARCHIVING.md); la secuencia de una caída y su recuperación vista desde el *postmaster*, en [S27D5](S27D5_BACKEND_PROCESSES.md) (sección 4.1); MVCC en las réplicas, en [S28D1](S28D1_MVCC_PROFUNDO.md) (sección 3.2). Este documento estudia la **recuperación** como mecanismo interno común a varios escenarios: los **puntos de partida** (`pg_control`, `backup_label`, archivos de señal `recovery.signal` y `standby.signal`); el **bucle de reproducción** del proceso *startup* (lectura de registros, fuentes del WAL, funciones *redo* de los gestores de recursos, imágenes completas, comprobación del LSN de página); el **punto de coherencia** (*consistent recovery state*) y la apertura a consultas (*hot standby*); la **recuperación a un punto en el tiempo** (objetivos, acción final, inclusividad); las **líneas temporales** y los archivos `.history`; el **fin de la recuperación** y la promoción; el **rendimiento** de la reproducción (un solo proceso, precarga de bloques, `recovery_prefetch`); los **conflictos** en las réplicas; y las herramientas que actúan sobre el WAL y el estado (`pg_rewind`, `pg_resetwal`) con sus riesgos. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL usa **un único mecanismo** de recuperación —reproducir el WAL desde un punto conocido— para escenarios muy distintos:

| Escenario | Punto de partida | Hasta dónde |
| --- | --- | --- |
| **Recuperación tras caída** | Último *checkpoint* (`pg_control`) | Final del WAL local |
| **Restauración de una copia** (copia base + archivo) | Inicio de la copia (`backup_label`) | Final del archivo o un **objetivo** (PITR) |
| **Réplica física** | Su último *restartpoint* o la copia base | Indefinidamente (en continuo), hasta la promoción |
| Tras `pg_rewind` | El punto de divergencia | Coherencia con el nuevo primario |

Conocer el mecanismo permite entender cuánto tardará una recuperación, por qué una réplica se retrasa en la aplicación, por qué una restauración no "encuentra" un segmento, qué es una línea temporal y por qué ciertas herramientas son peligrosas.

---

## 2. Fundamentos y conceptos

### 2.1. Puntos de partida

| Elemento | Contenido | Uso |
| --- | --- | --- |
| **`pg_control`** (`global/pg_control`) | Estado del clúster (en producción, en recuperación, apagado), **ubicación del último *checkpoint***, línea temporal, parámetros críticos, LSN mínimo de recuperación | Recuperación tras caída; también el estado de las réplicas |
| **`backup_label`** | Creado por la copia base: punto de inicio (*redo*) de la copia, *checkpoint* desde el que empezar, línea temporal, método | En una restauración, **sustituye** a `pg_control` como punto de partida (la copia se hizo en caliente y `pg_control` copiado puede ser posterior al inicio de la copia) |
| `tablespace_map` | Correspondencia de los enlaces de tablespaces de la copia | Restauraciones con tablespaces |
| **`recovery.signal`** | Archivo vacío: "recuperación desde archivo" (restauración, PITR) | Al terminar, el servidor se abre en una **nueva línea temporal** |
| **`standby.signal`** | Archivo vacío: "funcionar como réplica" | Recuperación continua hasta la promoción |
| Ninguno | Recuperación tras caída hasta el final del WAL local | — |

Desde la 12, `recovery.conf` desapareció: los parámetros de recuperación (`restore_command`, `recovery_target_*`, `primary_conninfo`...) están en la configuración normal.

### 2.2. El bucle de reproducción

```text
Proceso startup:
 1. Leer pg_control / backup_label → punto de redo y registro de checkpoint
 2. Bucle:
    a. Leer el siguiente registro del WAL (XLogReader), comprobando CRC y continuidad (xl_prev)
       Fuentes (en réplica/restauración): archivo (restore_command) → pg_wal local → streaming (walreceiver)
    b. ¿Se alcanzó el objetivo de recuperación? → parar (§2.4)
    c. Para cada bloque referenciado:
         - si el registro trae IMAGEN COMPLETA → restaurarla tal cual
         - si no → leer la página; si su pd_lsn ≥ LSN del registro, el cambio YA está aplicado → omitir
                   si no → aplicar la función redo del gestor de recursos (heap_redo, btree_redo...)
         - poner pd_lsn = LSN del registro; marcar la página sucia
    d. Actualizar el estado (siguiente XID, KnownAssignedXids, CLOG...)
    e. Periódicamente: restartpoints (en réplicas), progreso en el registro
 3. Fin del WAL disponible (o promoción) → fin de la recuperación (§2.6)
```

| Propiedad | Consecuencia |
| --- | --- |
| **Idempotencia** por el LSN de página | Reproducir un registro ya aplicado no tiene efecto: la recuperación puede reiniciarse sin problemas |
| Imágenes completas | Reparan páginas rotas por escrituras parciales ([S27D3](S27D3_BUFFER_MANAGER.md), sección 3.2) |
| Fallo de CRC o de continuidad | Fin del WAL válido (normal en la recuperación tras caída: el último registro puede estar a medias) |
| Un solo proceso | La reproducción es **secuencial**: con mucha escritura concurrente en el primario, una réplica puede no dar abasto |

### 2.3. Punto de coherencia y *hot standby*

| Concepto | Detalle |
| --- | --- |
| **Punto de coherencia mínimo** (`minRecoveryPoint`) | LSN a partir del cual la base es coherente (todas las páginas reflejan un estado válido); en una restauración, al menos el **final de la copia base** |
| Registro | `consistent recovery state reached at 4A/0F00A1B8` |
| ***Hot standby*** (`hot_standby = on`) | Tras el punto de coherencia **y** tras recibir información de las transacciones en curso (registro `RUNNING_XACTS`), la réplica acepta consultas de solo lectura: `database system is ready to accept read-only connections` |
| `minRecoveryPoint` en `pg_control` | Se avanza cuando se escriben páginas en la réplica: si la réplica cae, no puede abrirse a consultas antes de volver a ese punto |

### 2.4. Recuperación a un punto en el tiempo (PITR)

| Parámetro | Función |
| --- | --- |
| **`recovery_target_time`** | Detenerse en el primer registro de confirmación/aborto posterior a esa hora |
| `recovery_target_xid` | Tras una transacción concreta |
| `recovery_target_lsn` | En un LSN |
| `recovery_target_name` | En un punto creado con `pg_create_restore_point('nombre')` |
| `recovery_target = 'immediate'` | En cuanto se alcanza la coherencia (restaurar solo la copia base) |
| `recovery_target_inclusive` | Incluir (por defecto) o no la transacción objetivo |
| **`recovery_target_action`** | Al alcanzar el objetivo: **`pause`** (por defecto con *hot standby*: permite consultar y comprobar), `promote` (abrir en una nueva línea temporal), `shutdown` |
| `recovery_target_timeline` | Línea temporal a seguir (por defecto `latest`) |

Con `pause`, se comprueba si los datos son los esperados; si el objetivo era demasiado pronto, se puede reiniciar con un objetivo posterior (mientras no se haya promovido); si es correcto, `pg_wal_replay_resume()` promueve.

### 2.5. Líneas temporales

| Concepto | Detalle |
| --- | --- |
| **Línea temporal** (*timeline*) | Identificador de una "rama" de la historia del WAL; empieza en 1 |
| Cuándo se crea una nueva | Al terminar una recuperación desde archivo (PITR) o al **promover** una réplica |
| Por qué | Tras un PITR, el WAL posterior al objetivo (de la historia "antigua") sigue existiendo en el archivo; la nueva historia necesita nombres de segmento **distintos** para no colisionar |
| Nombres de segmento | Los 8 primeros caracteres hexadecimales son la línea temporal |
| **`<TLI>.history`** | Texto con las líneas temporales antecesoras y el LSN en el que se bifurcó cada una; imprescindible para seguir la historia correcta |
| `recovery_target_timeline = 'latest'` | Las réplicas siguen automáticamente al primario promovido (nueva línea temporal) |

```text
TLI 1 ───────────────●───────────────────────────►  (historia antigua, con el error a las 10:42)
                     │ 4A/A0000000 (PITR a las 10:41)
TLI 2                └──────────────────────────►  (nueva historia tras la restauración)
00000002.history:  "1  4A/A0000000  before 2026-12-14 10:41:00+00"
```

### 2.6. Fin de la recuperación y promoción

| Paso | Detalle |
| --- | --- |
| 1 | Se agota el WAL (caída), se alcanza el objetivo con `promote`, o se ordena la promoción (`pg_promote()`, `pg_ctl promote`) |
| 2 | Si hubo recuperación desde archivo: nueva **línea temporal**, archivo `.history`, el último segmento de la línea anterior se renombra `.partial` |
| 3 | Se escribe un registro de **fin de recuperación**; *checkpoint* de fin de recuperación (inmediato, o en segundo plano tras una promoción rápida) |
| 4 | Se eliminan los archivos de señal; `pg_control` pasa a "en producción" |
| 5 | Se lanzan los procesos normales (autovacuum, archivador si `archive_mode`...) |
| 6 | `database system is ready to accept connections` |

---

## 3. Arquitectura y componentes

### 3.1. Rendimiento de la reproducción

| Factor | Efecto | Mejora |
| --- | --- | --- |
| **Un solo proceso** aplica todo el WAL | CPU de un núcleo; el primario genera WAL con muchos procesos en paralelo | Reducir WAL innecesario en el primario |
| **Lecturas de páginas** que no están en caché | Cada registro sobre una página no cacheada espera una lectura síncrona | **Precarga**: `recovery_prefetch` (15+, `try` por defecto) lee por adelantado los bloques referenciados en el WAL (`wal_decode_buffer_size`, `maintenance_io_concurrency`); `pg_stat_recovery_prefetch` |
| Imágenes completas | No necesitan leer la página | — |
| `shared_buffers` de la réplica | Igual de importante que en el primario | Dimensionar igual |
| `full_page_writes` | Más WAL, pero menos lecturas en la recuperación | — |
| Conflictos con consultas | La aplicación se **detiene** hasta `max_standby_streaming_delay`/`max_standby_archive_delay` | §3.2 |

| Medida | Fuente |
| --- | --- |
| Retraso de aplicación de una réplica | `pg_stat_replication.replay_lag` (en el primario), `pg_last_wal_replay_lsn()` frente a `pg_last_wal_receive_lsn()` (en la réplica) |
| Progreso de una recuperación larga | `log_startup_progress_interval` (15+): `redo in progress, elapsed time: ..., current LSN: ...` |
| Precarga | `pg_stat_recovery_prefetch` (bloques precargados, aciertos, omitidos) |

### 3.2. Conflictos de recuperación en las réplicas

| Tipo (`pg_stat_database_conflicts`) | Causa | Gestión |
| --- | --- | --- |
| `confl_snapshot` | El WAL elimina versiones que una consulta de la réplica necesita | `hot_standby_feedback`, límites de tiempo ([S24D3](S24D3_VACUUM_AVANZADO.md), sección 2.3) |
| `confl_lock` | El WAL reproduce un bloqueo `ACCESS EXCLUSIVE` (DDL, truncado de `VACUUM`) incompatible con una consulta | `vacuum_truncate = false`, coordinar DDL |
| `confl_bufferpin` | Una consulta mantiene un *pin* sobre una página que la reproducción debe limpiar | Consultas y cursores más cortos |
| `confl_tablespace` | Eliminación de un tablespace en uso por temporales de la réplica | — |
| `confl_deadlock` | Interbloqueo con el proceso de reproducción | — |
| `confl_active_logicalslot` (16+) | *Slots* lógicos en la réplica invalidados por la eliminación de filas de catálogo | `hot_standby_feedback` |

| Parámetro | Efecto |
| --- | --- |
| `max_standby_streaming_delay` / `max_standby_archive_delay` (30 s) | Cuánto espera la reproducción antes de **cancelar** las consultas en conflicto (−1: espera indefinida → retraso ilimitado) |
| `recovery_min_apply_delay` | Retraso deliberado de la aplicación (réplica "retrasada" para protegerse de errores humanos) |
| `log_recovery_conflict_waits` (14+) | Registrar las esperas por conflicto |

### 3.3. Herramientas sobre el estado y el WAL

| Herramienta | Función | Riesgo |
| --- | --- | --- |
| **`pg_rewind`** | Resincronizar un antiguo primario con el nuevo, copiando solo los bloques que divergieron desde la bifurcación; requiere `wal_log_hints = on` o sumas de verificación | Bajo si se cumplen los requisitos; el antiguo primario debe estar detenido limpiamente |
| `pg_waldump` | Leer el WAL | Ninguno |
| **`pg_resetwal`** | Reinicia el WAL y `pg_control` cuando están **dañados** para que el servidor arranque | **Muy alto**: descarta el WAL no aplicado, puede dejar la base **incoherente** y corrupta; último recurso, seguido de volcado y restauración en un clúster nuevo |
| `pg_controldata` | Leer `pg_control` | Ninguno |
| Borrar `backup_label` en una restauración | Haría arrancar desde un `pg_control` posterior al inicio de la copia | **Corrupción silenciosa**: nunca |

---

## 4. Funcionamiento interno

### 4.1. Recuperación tras caída: qué se lee y qué se escribe

```text
pg_control: estado "in production" (no se apagó limpiamente); último checkpoint en 4A/1B2C3D40, redo en 4A/0F00A1B8
startup: leer registros desde 4A/0F00A1B8
  - registro Heap INSERT en blk 1022 con FPI   → restaurar imagen (la página podía estar rota)
  - registro Heap UPDATE en blk 77, pd_lsn > LSN → ya aplicado: omitir
  - ...
  - registro incompleto en 4A/2C1D0040 (CRC inválido) → fin del WAL válido
fin: registro de fin de recuperación + checkpoint → abrir
```

Las transacciones sin registro de confirmación quedan como **abortadas** (sus cambios son versiones muertas que `VACUUM` limpiará): no hay fase de "deshacer" como en Oracle.

### 4.2. Restauración PITR paso a paso

| Paso | Detalle |
| --- | --- |
| 1 | Restaurar la **copia base** (incluido `backup_label`) en un directorio vacío |
| 2 | Configurar `restore_command` y el objetivo (`recovery_target_time`, `recovery_target_action = 'pause'`) |
| 3 | Crear `recovery.signal` |
| 4 | Arrancar: reproduce desde el inicio de la copia, alcanza la coherencia (final de la copia) y sigue hasta el objetivo |
| 5 | En pausa: comprobar los datos (consultas de solo lectura) |
| 6 | `pg_wal_replay_resume()` → promoción a una **nueva línea temporal** |
| 7 | Hacer una **copia base nueva** y revisar el archivado (la nueva línea temporal se archiva con sus `.history`) |

---

## 5. Conceptos técnicos importantes

### 5.1. Errores típicos de recuperación

| Mensaje | Causa | Acción |
| --- | --- | --- |
| `could not locate required checkpoint record` | Falta el segmento con el *checkpoint* (`backup_label` correcto pero WAL ausente) | Revisar `restore_command` y el archivo |
| `requested timeline N is not a child of this server's history` | Línea temporal incompatible (falta un `.history` o se mezclaron historias) | Recuperar los `.history` del archivo; revisar el objetivo de línea temporal |
| `recovery ended before configured recovery target was reached` | El archivo no contiene WAL suficiente | Comprobar la continuidad del archivo |
| `WAL ends before end of online backup` | Falta WAL entre el inicio y el fin de la copia | La copia no es restaurable sin ese WAL |
| `invalid record length at ...` | Fin normal del WAL (recuperación tras caída) | Ninguna |
| `requested WAL segment ... has already been removed` (réplica) | El primario ya no tiene el segmento | *Slot*, archivo o reconstrucción de la réplica |

### 5.2. Recuperación en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle ([S19D4](S19D4_STARTUP_SHUTDOWN.md), [S20D3](S20D3_CONTROL_FILES.md)) |
| --- | --- | --- |
| Punto de partida | `pg_control` / `backup_label` | Archivos de control y cabeceras de los archivos de datos |
| Fases | Solo *redo* (lo no confirmado queda muerto) | *Roll forward* + *roll back* con *undo* |
| Reproducción | Un proceso (con precarga en 15+) | Recuperación paralela |
| Bifurcaciones de historia | **Líneas temporales** + `.history` | **Encarnaciones** + `RESETLOGS` |
| Promoción | `pg_promote()` | *Failover*/*switchover* de Data Guard |
| Resincronizar el antiguo primario | `pg_rewind` | *Flashback Database* + reinstauración |
| Herramienta peligrosa de último recurso | `pg_resetwal` | `_allow_resetlogs_corruption` (solo con Soporte) |

---

## 6. Ejemplos ilustrativos

### 6.1. Estado de `pg_control`

```bash
pg_controldata $PGDATA | grep -E "cluster state|Latest checkpoint location|REDO location|TimeLineID|Minimum recovery ending"
```

```text
Database cluster state:               in archive recovery
Latest checkpoint location:           4A/1B2C3D40
Latest checkpoint's REDO location:    4A/0F00A1B8
Latest checkpoint's TimeLineID:       1
Minimum recovery ending location:     4A/2A001020
```

### 6.2. Progreso de una recuperación larga (registro)

```text
LOG:  starting point-in-time recovery to 2026-12-14 10:41:00+00
LOG:  redo starts at 4A/0F00A1B8
LOG:  redo in progress, elapsed time: 10.01 s, current LSN: 4A/3B001E20
LOG:  consistent recovery state reached at 4A/2A001020
LOG:  database system is ready to accept read-only connections
LOG:  recovery stopping before commit of transaction 88123150, time 2026-12-14 10:41:02.311+00
LOG:  pausing at the end of recovery
HINT:  Execute pg_wal_replay_resume() to promote.
```

### 6.3. Comprobar y promover tras el PITR

```sql
SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state(), pg_last_xact_replay_timestamp();
SELECT count(*) FROM app.pedidos WHERE fecha > '2026-12-14 10:00';     -- comprobación de los datos
SELECT pg_wal_replay_resume();                                           -- promueve (recovery_target_action = pause)
```

### 6.4. Punto de restauración con nombre antes de un cambio arriesgado

```sql
SELECT pg_create_restore_point('antes_migracion_CHG5510');
-- ... si la migración sale mal: PITR con recovery_target_name = 'antes_migracion_CHG5510'
```

### 6.5. Retraso y precarga en una réplica

```sql
-- En la réplica
SELECT pg_last_wal_receive_lsn() AS recibido, pg_last_wal_replay_lsn() AS aplicado,
       pg_size_pretty(pg_wal_lsn_diff(pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn())) AS pendiente,
       now() - pg_last_xact_replay_timestamp() AS retraso_tiempo;

SELECT prefetch, hit, skip_init, skip_new, skip_fpw, skip_rep, wal_distance, block_distance, io_depth
FROM   pg_stat_recovery_prefetch;
```

### 6.6. Resincronizar el antiguo primario con `pg_rewind`

```bash
# Antiguo primario detenido limpiamente; el nuevo primario en marcha
pg_rewind --target-pgdata=$PGDATA --source-server="host=db2 user=postgres dbname=postgres" --progress
touch $PGDATA/standby.signal      # y configurar primary_conninfo para que siga al nuevo primario
pg_ctl start -D $PGDATA
```

---

## 7. Enfoque profesional DBA

- **Conocer los puntos de partida** (`pg_control`, `backup_label`, archivos de señal) y no manipularlos nunca a mano.
- **Entender el bucle de reproducción** (fuentes, imágenes completas, LSN de página, idempotencia) para interpretar los mensajes y estimar tiempos.
- **Dominar PITR**: objetivos, `pause` para comprobar, promoción, nueva línea temporal y copia posterior; crear puntos de restauración antes de cambios arriesgados.
- **Comprender las líneas temporales** y conservar los `.history`.
- **Vigilar el rendimiento** de la reproducción en las réplicas (un proceso, precarga, `shared_buffers`) y gestionar los **conflictos**.
- **Usar `pg_rewind`** con sus requisitos y evitar `pg_resetwal` salvo como último recurso documentado.
- **Ensayar** recuperaciones tras caída, restauraciones y promociones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Eliminar `backup_label` en una restauración | Corrupción silenciosa | Nunca |
| `pg_resetwal` como "arreglo" | Pérdida e incoherencia de datos | Último recurso, con volcado posterior |
| Faltan archivos `.history` en el archivo | Recuperaciones fallidas tras promociones | Archivarlos y conservarlos |
| Réplica con `shared_buffers` pequeño | Reproducción lenta | Igual que el primario |
| `max_standby_*_delay = -1` | Retraso ilimitado de la réplica | Valores acotados |
| Promover sin copia base posterior | Ventana sin copia válida de la nueva línea temporal | Copia inmediata |
| `pg_rewind` sin `wal_log_hints` ni sumas de verificación | No funciona | Configurarlo desde el principio |
| Estimar la recuperación sin medir | RTO incumplido | Pruebas de caída controladas |

---

## 9. Resumen conceptual

- La recuperación siempre consiste en **reproducir el WAL** desde un punto conocido: `pg_control` (tras caída) o **`backup_label`** (restauración), con **`recovery.signal`** (recuperación desde archivo) o **`standby.signal`** (réplica).
- El proceso ***startup*** lee los registros (archivo → `pg_wal` → *streaming*), restaura **imágenes completas** o aplica la función *redo* de cada gestor si el **LSN de la página** es anterior: la reproducción es **idempotente**.
- Tras el **punto de coherencia**, una réplica con *hot standby* acepta consultas de solo lectura.
- **PITR** se detiene en un objetivo (tiempo, XID, LSN, nombre, inmediato) con una acción final (`pause`, `promote`, `shutdown`); al terminar una recuperación desde archivo o promover, nace una nueva **línea temporal** con su archivo `.history`.
- La reproducción la hace **un solo proceso**; la **precarga** (15+) y una caché adecuada la aceleran; los **conflictos** con consultas en réplicas se gestionan con retrasos máximos y `hot_standby_feedback`.
- **`pg_rewind`** resincroniza un antiguo primario; **`pg_resetwal`** es un último recurso peligroso.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — WAL Internals y Reliability](https://www.postgresql.org/docs/17/wal-internals.html)
- [PostgreSQL 17 — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/17/continuous-archiving.html)
- [PostgreSQL 17 — Recovery Configuration (`recovery_target_*`, `restore_command`)](https://www.postgresql.org/docs/17/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY-TARGET)
- [PostgreSQL 17 — Hot Standby](https://www.postgresql.org/docs/17/hot-standby.html)
- [PostgreSQL 17 — Recovery Control Functions](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-RECOVERY-CONTROL)
- [PostgreSQL 17 — pg_rewind](https://www.postgresql.org/docs/17/app-pgrewind.html) y [pg_resetwal](https://www.postgresql.org/docs/17/app-pgresetwal.html)
- [PostgreSQL — código fuente: `src/backend/access/transam/xlogrecovery.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/access/transam/xlogrecovery.c)

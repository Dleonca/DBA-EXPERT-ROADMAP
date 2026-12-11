# *Redo logs* en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** el papel del *redo* en la durabilidad y en la recuperación se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (secciones 4.4 a 4.7) y [S11D2](S11D2_ACID.md); el proceso LGWR y el *log buffer*, en [S18D2](S18D2_SGA_PGA.md) y [S18D3](S18D3_PROCESOS_BACKGROUND.md). Este documento estudia los ***redo logs* como estructura administrada**: los **registros de *redo*** y vectores de cambio; los **grupos y miembros** y su multiplexación; los **hilos** (*threads*) en RAC; el **cambio de grupo** (*log switch*), los **estados** de los grupos y la **secuencia**; las condiciones de escritura de LGWR; el **dimensionamiento** (tamaño y número de grupos, `Checkpoint not complete`, `ARCHIVE_LAG_TARGET`); el **modo `ARCHIVELOG`** y el *redo* archivado; los **errores** de miembros y grupos y su tratamiento (`CLEAR LOGFILE`); los ***standby redo logs***; las operaciones **`NOLOGGING`**, `FORCE LOGGING` y el *logging* suplementario; las **esperas** asociadas (`log file sync`, `log file parallel write`); y las vistas de administración. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El ***redo log*** registra **todos los cambios** hechos en la base de datos —en tablas, índices, *undo*, diccionario— en forma de **registros de *redo***. Es lo que garantiza que una transacción confirmada no se pierda aunque sus bloques modificados aún no se hayan escrito en los archivos de datos, y es la base de:

- la **recuperación de la instancia** tras una caída ([S19D4](S19D4_STARTUP_SHUTDOWN.md), sección 3.2);
- la **recuperación de medios** a partir de copias de seguridad (con el *redo* archivado);
- **Data Guard**, que envía el *redo* a las bases *standby*;
- **GoldenGate**, **LogMiner** y otras herramientas de captura de cambios.

El *redo* en línea es un recurso **circular** y de tamaño fijo: un número limitado de grupos que se reutilizan. Su dimensionamiento y su protección son responsabilidades directas del DBA: un *redo* mal dimensionado provoca esperas en todas las transacciones, y la pérdida de un grupo sin copias puede implicar pérdida de datos.

---

## 2. Fundamentos y conceptos

### 2.1. Registros de *redo*

| Elemento | Descripción |
| --- | --- |
| **Vector de cambio** (*change vector*) | Descripción de un cambio en **un bloque**: dirección del bloque, versión, operación y datos necesarios para rehacerlo |
| **Registro de *redo*** (*redo record*) | Grupo de vectores de cambio de una operación atómica: por ejemplo, el cambio en el bloque de la tabla, en el bloque de índice y en el bloque de *undo* correspondiente |
| **RBA** (*redo byte address*) | Posición en el *redo*: secuencia + bloque + byte |
| **SCN** | Número de cambio del sistema asociado a los registros |

El *redo* también protege el ***undo***: por eso la recuperación puede reconstruir primero todo (incluido el *undo*) y revertir después las transacciones no confirmadas.

### 2.2. Grupos, miembros e hilos

| Concepto | Descripción |
| --- | --- |
| **Grupo** | Unidad lógica de *redo* en línea; mínimo **dos** grupos por hilo; LGWR escribe en un grupo cada vez |
| **Miembro** | Archivo físico de un grupo; todos los miembros de un grupo son **copias idénticas** (multiplexación) |
| **Hilo** (*thread*) | Conjunto de grupos de una instancia: una base sin RAC tiene un hilo; en RAC, **un hilo por instancia** |
| **Secuencia** (*log sequence number*) | Número que recibe cada "uso" de un grupo; aumenta en cada cambio de grupo y es único por hilo y encarnación |

### 2.3. Estados de un grupo (`V$LOG.STATUS`)

| Estado | Significado |
| --- | --- |
| **`CURRENT`** | LGWR está escribiendo en él |
| **`ACTIVE`** | Ya no es el actual, pero **aún es necesario para la recuperación de la instancia** (el *checkpoint* no ha cubierto sus cambios) o aún no se ha archivado |
| **`INACTIVE`** | Ya no es necesario para la recuperación de la instancia; puede reutilizarse (si está archivado) |
| `UNUSED` | Recién creado o borrado con `CLEAR`; nunca escrito |
| `CLEARING` / `CLEARING_CURRENT` | Siendo reinicializado |

Estados de los miembros (`V$LOGFILE.STATUS`): vacío (en uso y correcto), **`INVALID`** (inaccesible), **`STALE`** (contenido incompleto), `DELETED`.

### 2.4. Cuándo escribe LGWR

LGWR escribe el contenido del *log buffer* en todos los miembros del grupo actual:

| Condición | Detalle |
| --- | --- |
| **`COMMIT`** de una transacción | La sesión espera (`log file sync`) hasta que su *redo* esté en disco |
| Cada **3 segundos** | Escritura periódica |
| *Log buffer* lleno en **un tercio** o con **1 MB** de *redo* | Para no llenarlo |
| Antes de que **DBWn** escriba un bloque | Protocolo de escritura anticipada |
| Cambio de grupo | Vaciado completo |

Desde 12c, LGWR puede usar **procesos auxiliares** (LGnn) para escribir en paralelo y alterna adaptativamente entre notificar las confirmaciones por sondeo o por espera (*adaptive log file sync*).

### 2.5. Cambio de grupo (*log switch*)

Cuando el grupo actual se llena (o se fuerza con `ALTER SYSTEM SWITCH LOGFILE` o por `ARCHIVE_LAG_TARGET`):

1. LGWR pasa al **siguiente grupo** y se incrementa la secuencia.
2. Se inicia un ***checkpoint*** asociado al grupo que se deja (para que pase de `ACTIVE` a `INACTIVE`).
3. En modo `ARCHIVELOG`, **ARCn** archiva el grupo lleno.
4. El archivo de control registra el cambio.
5. El registro de alertas muestra `Thread 1 advanced to log sequence N`.

LGWR **no puede reutilizar** un grupo mientras:

- esté `ACTIVE` (su *checkpoint* no ha terminado) → espera **`log file switch (checkpoint incomplete)`**, mensaje **`Checkpoint not complete`**;
- no se haya archivado (en `ARCHIVELOG`) → espera **`log file switch (archiving needed)`**.

Durante esas esperas, **ninguna transacción puede generar *redo***: la base se detiene a efectos prácticos.

### 2.6. Modo `ARCHIVELOG`

| Aspecto | `NOARCHIVELOG` | `ARCHIVELOG` |
| --- | --- | --- |
| Reutilización de grupos | Tras el *checkpoint* | Tras el *checkpoint* **y** el archivado |
| Recuperación posible | Solo restaurar la última copia en frío completa | Recuperación completa o a un punto en el tiempo |
| Copias en caliente | No | Sí |
| Data Guard, *Flashback Database* | No | Sí |
| Uso | Pruebas, bases recreables | **Producción** |

| Elemento | Configuración |
| --- | --- |
| Destinos | `LOG_ARCHIVE_DEST_n` (`LOCATION=USE_DB_RECOVERY_FILE_DEST` para la FRA, o rutas; `SERVICE=` para Data Guard) |
| Nombre | `LOG_ARCHIVE_FORMAT` (por ejemplo `%t_%s_%r.arc`: hilo, secuencia, encarnación) cuando no se usa la FRA/OMF |
| Procesos | `LOG_ARCHIVE_MAX_PROCESSES` |
| Cambio de modo | Con la base **montada**: `ALTER DATABASE ARCHIVELOG` ([S19D4](S19D4_STARTUP_SHUTDOWN.md)) |
| Eliminación | Con RMAN, según la política de borrado (`ARCHIVELOG DELETION POLICY`), tras copiarlos y, con Data Guard, tras aplicarlos |

### 2.7. `NOLOGGING`, `FORCE LOGGING` y *logging* suplementario

| Mecanismo | Efecto | Consideraciones |
| --- | --- | --- |
| **`NOLOGGING`** (en tablas, índices, operaciones de carga directa `INSERT /*+ APPEND */`, `CREATE TABLE AS SELECT`, `CREATE INDEX`) | Se genera *redo* mínimo para los datos cargados | Los bloques afectados **no son recuperables** con el *redo*: tras una restauración aparecen como corruptos lógicos (`ORA-26040`); tampoco llegan a la *standby*; exige una copia posterior |
| **`FORCE LOGGING`** (base o tablespace) | Ignora `NOLOGGING`: todo genera *redo* | Imprescindible con **Data Guard**; `V$DATABASE.FORCE_LOGGING` |
| Desde 18c: modos `STANDBY NOLOGGING FOR DATA AVAILABILITY / LOAD PERFORMANCE` | Variantes con Active Data Guard | Confirmar en la documentación de la versión |
| ***Logging* suplementario** | Añade al *redo* columnas adicionales (clave primaria, todas las columnas) para identificar las filas | Necesario para LogMiner, GoldenGate, *standby* lógica |
| `V$DATABASE.UNRECOVERABLE_CHANGE#`, `V$DATAFILE.UNRECOVERABLE_CHANGE#` | Última operación no registrada | Para decidir si hace falta una copia nueva |

### 2.8. *Standby redo logs*

En una base *standby* física, los **standby redo logs** (SRL) reciben el *redo* transmitido desde el primario en tiempo real, permitiendo la **aplicación en tiempo real** y los modos de protección con pérdida cero. Se crean también en el **primario** (para cuando cambie de rol):

- mismo tamaño que los grupos en línea;
- **un grupo más** por hilo que los grupos en línea;
- `ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 SIZE 4G`.

---

## 3. Arquitectura y componentes

### 3.1. Vistas

| Vista | Contenido |
| --- | --- |
| **`V$LOG`** | Grupos: hilo, secuencia, tamaño, miembros, `ARCHIVED`, `STATUS`, `FIRST_CHANGE#`, `FIRST_TIME` |
| **`V$LOGFILE`** | Miembros: grupo, ruta, estado, tipo (`ONLINE`, `STANDBY`) |
| `V$STANDBY_LOG` | Grupos de *standby redo log* |
| **`V$LOG_HISTORY`** | Historial de cambios de grupo (del archivo de control) |
| **`V$ARCHIVED_LOG`** | *Redo* archivado: destino, secuencia, SCN, si está borrado, si se aplicó |
| `V$ARCHIVE_DEST`, `V$ARCHIVE_DEST_STATUS` | Estado de los destinos de archivado |
| `V$INSTANCE_RECOVERY` | Estimación del tiempo de recuperación y **`OPTIMAL_LOGFILE_SIZE`** (con `FAST_START_MTTR_TARGET` fijado) |
| `V$SYSSTAT` | `redo size`, `redo writes`, `redo log space requests`, `redo synch time` |

### 3.2. Esperas relacionadas

| Espera | Quién | Causa | Mejora |
| --- | --- | --- | --- |
| **`log file sync`** | Sesiones al confirmar | Tiempo hasta que LGWR confirma la escritura: E/S del *redo*, CPU, confirmaciones demasiado frecuentes | Almacenamiento rápido para el *redo*; reducir confirmaciones fila a fila ([S12D5](S12D5_BULK_PROCESSING.md)) |
| **`log file parallel write`** | LGWR | Latencia de la E/S del *redo* | Almacenamiento de baja latencia, sin otros archivos en los mismos discos |
| `log file switch (checkpoint incomplete)` | Sesiones | Grupos insuficientes o pequeños; DBWn lento | Más grupos o mayores |
| `log file switch (archiving needed)` | Sesiones | Archivado lento o destino lleno | Destino con espacio y rendimiento |
| `log file switch completion` | Sesiones | Cambios de grupo muy frecuentes | Grupos mayores |
| `log buffer space` | Sesiones | *Log buffer* pequeño o LGWR lento | E/S del *redo*; `LOG_BUFFER` |

Una relación útil: `log file sync` ≈ `log file parallel write` + tiempo de CPU y planificación. Si `log file sync` es mucho mayor que `log file parallel write`, el problema no es (solo) la E/S.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de una confirmación

1. La sesión modifica bloques; los vectores de cambio se copian al ***log buffer*** (en la SGA), con su SCN.
2. Al ejecutar `COMMIT`, se genera el registro de confirmación y la sesión pide a LGWR que escriba hasta esa posición.
3. LGWR escribe en **todos los miembros** del grupo actual (en paralelo); a menudo escribe a la vez el *redo* de varias sesiones (***group commit***).
4. Cuando la escritura termina, LGWR notifica a la sesión, que devuelve el control a la aplicación.

`COMMIT_WAIT = NOWAIT` / `COMMIT_LOGGING = BATCH` (o `COMMIT WRITE BATCH NOWAIT`) relajan este comportamiento a costa de la **durabilidad**: una caída puede perder transacciones confirmadas. Solo es aceptable en casos muy concretos.

### 4.2. Errores de miembros y grupos

| Situación | Efecto | Tratamiento |
| --- | --- | --- |
| Un **miembro** inaccesible, quedan otros en el grupo | LGWR sigue escribiendo en los demás; el miembro pasa a `INVALID`; mensaje en el registro de alertas | Eliminar y volver a crear el miembro (`DROP LOGFILE MEMBER` / `ADD LOGFILE MEMBER`) cuando el grupo no sea el actual |
| **Todos** los miembros del grupo actual inaccesibles | La instancia se detiene | Recuperación; posible pérdida de datos si el grupo no estaba archivado |
| Grupo `INACTIVE` dañado, **archivado** | No afecta a la recuperación | `ALTER DATABASE CLEAR LOGFILE GROUP n` |
| Grupo `INACTIVE` dañado, **no archivado** | Impide el archivado; la base se detiene al necesitarlo | `ALTER DATABASE CLEAR UNARCHIVED LOGFILE GROUP n` y **copia completa inmediata** (se rompe la cadena de recuperación) |
| Grupo `ACTIVE` o `CURRENT` dañado sin miembros válidos | Necesario para la recuperación de la instancia | Recuperación incompleta (`RESETLOGS`) o *flashback*; con Data Guard, conmutación |

Por eso la **multiplexación** (al menos dos miembros en almacenamiento independiente) es imprescindible.

---

## 5. Conceptos técnicos importantes

### 5.1. Dimensionamiento

| Criterio | Práctica habitual |
| --- | --- |
| **Frecuencia de cambios** | En la hora punta, del orden de **un cambio cada 15–20 minutos** (como referencia orientativa) |
| Tamaño | Calculado a partir del *redo* generado por hora en la punta (AWR, `V$LOG_HISTORY`, `V$ARCHIVED_LOG`) |
| Número de grupos | Suficientes para que el *checkpoint* y el archivado terminen antes de reutilizar un grupo (habitualmente 4–6 o más por hilo) |
| Mismo tamaño en todos los grupos | Comportamiento predecible |
| `ARCHIVE_LAG_TARGET` | Fuerza cambios de grupo cada N segundos (por ejemplo 1 800): limita la pérdida de datos en *standby* sin SRL y en escenarios de archivado, independientemente del tamaño |
| `OPTIMAL_LOGFILE_SIZE` | Sugerencia de `V$INSTANCE_RECOVERY` según `FAST_START_MTTR_TARGET` |
| Tamaño de bloque | 512 bytes o **4 KB** (`BLOCKSIZE 4096` con discos de sector nativo de 4 KB) |

### 5.2. Modificar el *redo* en línea

No se puede cambiar el tamaño de un grupo existente: se **añaden grupos nuevos** del tamaño deseado y se **eliminan los antiguos** cuando estén `INACTIVE` (y archivados), forzando cambios de grupo y *checkpoints* hasta conseguirlo.

### 5.3. *Redo* de Oracle frente al WAL de PostgreSQL

| Aspecto | Oracle *redo* | PostgreSQL WAL |
| --- | --- | --- |
| Estructura | Grupos fijos y circulares, multiplexados | Segmentos de 16 MB (por defecto) en `pg_wal`, reciclados |
| Multiplexación nativa | Sí (miembros) | No (depende del almacenamiento) |
| Archivado | ARCn a `LOG_ARCHIVE_DEST_n` | `archive_command`/`archive_library` |
| *Undo* en el registro | Sí (el *undo* es un segmento más) | No hay *undo*: MVCC en las tablas |
| Imágenes de página completa | Solo en casos concretos (copias en caliente fuera de RMAN) | *Full page writes* tras cada *checkpoint* |
| Réplicas | Data Guard, SRL | Replicación en *streaming*, *slots* |
| Esperas de confirmación | `log file sync` | `WALWrite`, `WALSync` (`pg_stat_io`, eventos de espera) |
| Durabilidad relajable | `COMMIT_WAIT = NOWAIT` | `synchronous_commit = off` |

---

## 6. Ejemplos ilustrativos

### 6.1. Grupos, miembros y estado

```sql
SELECT l.thread#, l.group#, l.sequence#, l.bytes / 1024 / 1024 AS mb,
       l.members, l.archived, l.status, f.member, f.status AS estado_miembro
FROM   v$log l JOIN v$logfile f ON f.group# = l.group#
ORDER  BY l.thread#, l.group#, f.member;
```

```text
THREAD# GROUP# SEQUENCE#   MB MEMBERS ARC STATUS   MEMBER                          ESTADO_MIEMBRO
------- ------ --------- ---- ------- --- -------- ------------------------------- --------------
      1      1     44521 4096       2 YES INACTIVE /u02/oradata/ERP/redo01a.log
      1      1     44521 4096       2 YES INACTIVE /u03/oradata/ERP/redo01b.log
      1      2     44522 4096       2 YES ACTIVE   /u02/oradata/ERP/redo02a.log
      1      2     44522 4096       2 YES ACTIVE   /u03/oradata/ERP/redo02b.log
      1      3     44523 4096       2 NO  CURRENT  /u02/oradata/ERP/redo03a.log
      1      3     44523 4096       2 NO  CURRENT  /u03/oradata/ERP/redo03b.log
```

### 6.2. Cambios de grupo por hora

```sql
SELECT TO_CHAR(first_time, 'YYYY-MM-DD HH24') AS hora, COUNT(*) AS cambios
FROM   v$log_history
WHERE  first_time > SYSDATE - 2
GROUP  BY TO_CHAR(first_time, 'YYYY-MM-DD HH24')
ORDER  BY 1;
```

### 6.3. *Redo* generado por día (a partir del archivado)

```sql
SELECT TRUNC(completion_time) AS dia,
       ROUND(SUM(blocks * block_size) / 1024 / 1024 / 1024, 1) AS gb_redo
FROM   v$archived_log
WHERE  dest_id = 1 AND completion_time > SYSDATE - 14
GROUP  BY TRUNC(completion_time) ORDER BY 1;
```

### 6.4. Sustituir los grupos por otros mayores

```sql
ALTER DATABASE ADD LOGFILE THREAD 1 GROUP 11 ('+DATA', '+FRA') SIZE 8G;
ALTER DATABASE ADD LOGFILE THREAD 1 GROUP 12 ('+DATA', '+FRA') SIZE 8G;
ALTER DATABASE ADD LOGFILE THREAD 1 GROUP 13 ('+DATA', '+FRA') SIZE 8G;
ALTER DATABASE ADD LOGFILE THREAD 1 GROUP 14 ('+DATA', '+FRA') SIZE 8G;

-- Avanzar hasta que los grupos antiguos queden INACTIVE y archivados
ALTER SYSTEM SWITCH LOGFILE;
ALTER SYSTEM CHECKPOINT;
SELECT group#, status, archived FROM v$log;

ALTER DATABASE DROP LOGFILE GROUP 1;   -- repetir con cada grupo antiguo INACTIVE
```

Con archivos en un sistema de archivos (no OMF), `DROP LOGFILE` no borra los archivos: se eliminan después con el SO.

### 6.5. Recrear un miembro inválido

```sql
SELECT group#, member, status FROM v$logfile WHERE status = 'INVALID';
-- Con el grupo no CURRENT:
ALTER DATABASE DROP LOGFILE MEMBER '/u03/oradata/ERP/redo02b.log';
ALTER DATABASE ADD LOGFILE MEMBER '/u03/oradata/ERP/redo02b.log' REUSE TO GROUP 2;
```

### 6.6. Activar `ARCHIVELOG` y `FORCE LOGGING`

```sql
SHUTDOWN IMMEDIATE
STARTUP MOUNT
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
ALTER DATABASE FORCE LOGGING;
ARCHIVE LOG LIST
SELECT log_mode, force_logging FROM v$database;
```

### 6.7. Tiempo de las esperas de *redo*

```sql
SELECT event, total_waits, ROUND(time_waited_micro / NULLIF(total_waits, 0) / 1000, 2) AS ms_media
FROM   v$system_event
WHERE  event IN ('log file sync', 'log file parallel write',
                 'log file switch (checkpoint incomplete)', 'log file switch (archiving needed)',
                 'log file switch completion', 'log buffer space');
```

### 6.8. Operaciones no registradas

```sql
SELECT file#, unrecoverable_change#, unrecoverable_time
FROM   v$datafile WHERE unrecoverable_time IS NOT NULL ORDER BY unrecoverable_time DESC;
```

---

## 7. Enfoque profesional DBA

- **Multiplexar** el *redo* en línea (al menos dos miembros por grupo en almacenamiento independiente) y ubicarlo en almacenamiento de **baja latencia**.
- **Dimensionar** tamaño y número de grupos a partir del *redo* generado en la punta, vigilando `Checkpoint not complete` y la frecuencia de cambios.
- **Operar en `ARCHIVELOG`** en producción, con destinos con espacio, política de borrado en RMAN y vigilancia del archivado.
- **Activar `FORCE LOGGING`** con Data Guard y controlar las operaciones `NOLOGGING` (y la copia posterior).
- **Crear *standby redo logs*** en primario y *standby*.
- **Diagnosticar** `log file sync`, `log file parallel write` y las esperas de cambio de grupo.
- **Conocer los procedimientos** de miembros inválidos y grupos dañados (`CLEAR LOGFILE`, `CLEAR UNARCHIVED LOGFILE` con copia inmediata).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Un único miembro por grupo | Pérdida de datos ante un fallo de disco | Multiplexar |
| Grupos pequeños | Cambios muy frecuentes, `Checkpoint not complete`, contención en el archivo de control | Aumentar tamaño o número |
| Grupos enormes sin `ARCHIVE_LAG_TARGET` | Mayor pérdida potencial con archivado/Data Guard sin SRL | `ARCHIVE_LAG_TARGET` |
| *Redo* en discos compartidos con datos | Latencia de `log file sync` | Almacenamiento separado y rápido |
| Destino de archivado lleno | Base detenida (`archiving needed`) | Vigilancia de la FRA y del destino |
| `NOARCHIVELOG` en producción | Sin recuperación a un punto en el tiempo | `ARCHIVELOG` |
| `NOLOGGING` con Data Guard sin `FORCE LOGGING` | Bloques inválidos en la *standby* | `FORCE LOGGING` |
| `CLEAR UNARCHIVED LOGFILE` sin copia posterior | Cadena de recuperación rota | Copia completa inmediata |
| Confirmación fila a fila en cargas | `log file sync` dominante | Confirmaciones por lotes |
| Durabilidad relajada (`COMMIT_WAIT = NOWAIT`) | Pérdida de transacciones confirmadas | Solo con aceptación explícita |

---

## 9. Resumen conceptual

- El ***redo log*** registra todos los cambios (incluido el *undo*) como **registros de *redo*** formados por **vectores de cambio**; garantiza la durabilidad y permite la recuperación de la instancia y de medios, Data Guard y la captura de cambios.
- Se organiza en **grupos** (mínimo dos por **hilo**) de **miembros** idénticos (multiplexación); LGWR escribe en el grupo **`CURRENT`** al confirmar, cada 3 segundos, con el *log buffer* a un tercio o 1 MB, y antes de que DBWn escriba.
- En cada **cambio de grupo** aumenta la **secuencia**, se inicia un *checkpoint* y (en `ARCHIVELOG`) se archiva el grupo; un grupo **`ACTIVE`** o sin archivar no puede reutilizarse (**`Checkpoint not complete`**, `archiving needed`), lo que detiene la generación de *redo*.
- **`ARCHIVELOG`** es imprescindible en producción; **`FORCE LOGGING`** evita las operaciones `NOLOGGING` no recuperables; los ***standby redo logs*** permiten la aplicación en tiempo real.
- El dimensionamiento busca unos **15–20 minutos** entre cambios en la punta (orientativo); el tamaño se cambia añadiendo grupos nuevos y eliminando los antiguos.
- Las esperas **`log file sync`** y **`log file parallel write`** reflejan el coste de la durabilidad y la latencia del almacenamiento del *redo*.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing the Redo Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-the-redo-log.html)
- [Oracle Database 19c — Administrator's Guide: Managing Archived Redo Log Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-archived-redo-log-files.html)
- [Oracle Database 19c — Concepts: Online Redo Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/physical-storage-structures.html)
- [Oracle Data Guard Concepts and Administration 19c: Managing Standby Redo Logs](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database 19c — Performance Tuning Guide: Configuring and Using the Redo Log Files; Wait Events](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Reference: `V$LOG`, `V$LOGFILE`, `V$LOG_HISTORY`, `V$ARCHIVED_LOG`, `ARCHIVE_LAG_TARGET`, `LOG_ARCHIVE_DEST_n`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

# Semana 43 · Día 3 — Backup y recuperación avanzada: Recover database

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Recover database (recuperación de medios)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Recuperar** (*recover*) es **aplicar cambios** a archivos de datos restaurados (o desactualizados) para llevarlos desde el SCN de su backup hasta un SCN **consistente** con el resto de la base de datos: el actual (recuperación completa) o uno anterior elegido (recuperación incompleta). En RMAN se realiza con el comando **`RECOVER`**, que aplica, en este orden:

1. **Backups incrementales** de nivel 1 (si existen y son útiles).
2. **Archived redo logs** (restaurándolos desde backups si no están en disco).
3. **Online redo logs** (en la recuperación completa).

### 1.2 Propósito

- Completar la restauración (día 2): un archivo restaurado está "en el pasado" y debe ponerse al día.
- Realizar una **recuperación completa**, sin pérdida de datos.
- Servir de base a la **recuperación incompleta** (día 4) cuando se limita con `SET UNTIL`.
- Actualizar **image copies** (`RECOVER COPY`, S42D3) y aplicar redo en standbys (mecanismo compartido con Data Guard).

### 1.3 Importancia y contexto

`RECOVER` es el paso que garantiza la **integridad transaccional**: tras él, la base de datos refleja exactamente todas las transacciones confirmadas hasta el punto alcanzado. Entender cómo funciona, qué necesita y qué errores puede producir es imprescindible para evitar pérdidas de datos innecesarias o aperturas imposibles.

---

## 2. Fundamentos y conceptos

### 2.1 Recuperación de medios

La **recuperación de medios** (*media recovery*) se aplica a archivos restaurados o desactualizados, y la inicia el DBA. Se diferencia de la recuperación de instancia (automática, solo con online redo) en que:

- Puede necesitar **archived logs** e incrementales.
- Puede aplicarse a **parte** de la base de datos (datafile, tablespace).
- Puede **detenerse** en un punto anterior (incompleta).

### 2.2 Recuperación completa

| Característica | Detalle |
|---|---|
| Hasta dónde | Último cambio registrado en el redo (incluido el online redo actual) |
| Requisitos | Todos los archived logs desde el SCN del backup restaurado + online redo logs intactos + control file actual (no de backup) |
| Apertura | `ALTER DATABASE OPEN` (sin `RESETLOGS`) |
| Pérdida de datos | Ninguna |

Si se recupera solo un datafile o tablespace, el objetivo es alcanzar el SCN del **resto de la base de datos**; la recuperación es siempre completa (no puede dejarse un datafile "en el pasado" mientras el resto está en el presente, salvo con TSPITR, día 4).

### 2.3 Uso de incrementales en la recuperación

RMAN **prefiere aplicar incrementales** antes que redo, porque:

- Un incremental contiene la **imagen final** de cada bloque modificado; aplicarlo es copiar el bloque.
- Aplicar redo requiere procesar **cada cambio** individual (un bloque modificado mil veces requiere mil cambios).

Así, con un nivel 0 del domingo y niveles 1 diarios, una recuperación el jueves aplica el nivel 0, los incrementales lunes–miércoles (o el último acumulativo) y solo el redo desde el último incremental.

### 2.4 Paralelismo de la recuperación

La aplicación de redo es **paralela por defecto** (*parallel media recovery*): un proceso coordinador lee el redo y varios procesos esclavos aplican los cambios a distintos bloques. El grado se ajusta automáticamente (relacionado con `CPU_COUNT`) y puede modificarse (`RECOVER ... PARALLEL n` en SQL*Plus, parámetro `RECOVERY_PARALLELISM`).

### 2.5 Fuzziness y consistencia

Un datafile restaurado de un backup en caliente está ***fuzzy***: contiene bloques de momentos distintos. La recuperación debe aplicar redo al menos hasta el SCN en que terminó el backup de ese archivo (*absolute fuzzy SCN*) para que sea consistente. RMAN informa de ese mínimo ("Recovery must be done beyond SCN ... to clear datafile fuzziness"). Intentar abrir antes produce `ORA-01194` / `ORA-01110`.

---

## 3. Arquitectura y componentes

### 3.1 Elementos

| Elemento | Papel |
|---|---|
| **Cabecera de cada datafile** | SCN de inicio de la recuperación para ese archivo |
| **Control file** | Lista de archived logs, SCN esperados, incarnations |
| **Repositorio RMAN** | Qué incrementales y archived logs hay y dónde |
| **Incrementales de nivel 1** | Bloques cambiados, aplicados en primer lugar |
| **Archived logs** | Redo histórico (restaurado automáticamente si no está en disco) |
| **Online redo logs** | Redo más reciente (recuperación completa) |
| **Proceso coordinador + esclavos de recuperación** | Aplicación paralela de redo |

### 3.2 Comandos

| Herramienta | Comando | Notas |
|---|---|---|
| **RMAN** | `RECOVER DATABASE`, `RECOVER TABLESPACE`, `RECOVER DATAFILE`, `RECOVER PLUGGABLE DATABASE` | Gestiona incrementales y restauración de archived logs automáticamente |
| RMAN | `RECOVER ... DELETE ARCHIVELOG [MAXSIZE n]` | Borra los archived logs restaurados tras aplicarlos |
| RMAN | `RECOVER DATABASE NOREDO` | Aplica solo incrementales (NOARCHIVELOG o redo no disponible) |
| RMAN | `RECOVER DATABASE SKIP TABLESPACE ...` | Excluir tablespaces (por ejemplo, que se eliminarán) |
| **SQL*Plus** | `RECOVER [AUTOMATIC] DATABASE \| TABLESPACE \| DATAFILE ...` | Recuperación *user-managed*: solo aplica redo; los archived logs deben estar en disco |
| SQL*Plus | `RECOVER DATABASE UNTIL CANCEL` | Recuperación incompleta interactiva |
| SQL*Plus | `RECOVER DATABASE TEST` | **Recuperación de prueba** (*trial recovery*): aplica el redo en memoria sin escribir, para detectar problemas |

### 3.3 Vistas

| Vista | Información |
|---|---|
| `V$RECOVER_FILE` | Archivos que necesitan recuperación |
| `V$RECOVERY_LOG` | Archived logs necesarios para la recuperación en curso |
| `V$RECOVERY_PROGRESS` | Progreso de la recuperación (redo aplicado, tasa, tiempo) |
| `V$DATAFILE_HEADER` | SCN de checkpoint y fuzziness de cada datafile |
| `V$SESSION_LONGOPS` | Progreso de operaciones RMAN |

---

## 4. Funcionamiento interno

### 4.1 Secuencia de `RECOVER DATABASE` en RMAN

1. **Determinar el punto de inicio:** RMAN lee la cabecera de cada datafile (SCN de checkpoint).
2. **Aplicar incrementales:** busca incrementales de nivel 1 cuyo SCN base sea compatible con el estado de cada datafile y los aplica en orden.
3. **Determinar el redo necesario:** desde el SCN alcanzado tras los incrementales hasta el objetivo.
4. **Restaurar archived logs** que no estén en disco (desde backup sets), en el destino de archivado o el indicado con `SET ARCHIVELOG DESTINATION`.
5. **Aplicar redo** de archived logs, en orden de secuencia, con el coordinador y los esclavos de recuperación.
6. **Aplicar online redo** (recuperación completa) hasta el final.
7. Al terminar, los datafiles quedan consistentes y con el SCN alcanzado; el control file se actualiza.
8. El DBA abre la base de datos: `ALTER DATABASE OPEN` (completa) o `OPEN RESETLOGS` (incompleta o con control file de backup).
9. Tras abrir, SMON y procesos auxiliares **deshacen** las transacciones no confirmadas (rollback con undo).

### 4.2 Qué ocurre con las transacciones en curso

El redo contiene los cambios de **todas** las transacciones, confirmadas o no. La recuperación los aplica todos (roll forward). Las transacciones que no llegaron a confirmarse antes del punto final se deshacen **después de abrir**, usando el undo que también se reconstruyó con el redo. El resultado: solo las transacciones confirmadas quedan visibles, igual que tras una recuperación de instancia.

### 4.3 Datafile creado después del backup

Si se recupera la base de datos y el redo contiene la creación de un datafile que no existe en ningún backup:

- RMAN (o la recuperación) **crea el datafile** automáticamente a partir del redo (en recuperación *user-managed* puede ser necesario `ALTER DATABASE CREATE DATAFILE`) y aplica todos sus cambios desde su creación.
- Requiere que los parámetros de nombres (OMF, `DB_CREATE_FILE_DEST`) permitan crearlo en una ubicación válida.

### 4.4 Errores típicos durante la recuperación

| Error | Significado | Acción |
|---|---|---|
| `ORA-01113: file n needs media recovery` | El datafile está desactualizado | Ejecutar `RECOVER` |
| `ORA-01194: file n needs more recovery to be consistent` | La recuperación se detuvo antes de eliminar la fuzziness | Aplicar más redo; si no existe, usar un backup anterior |
| `ORA-00308: cannot open archived log '...'` | Falta un archived log | Restaurarlo (RMAN lo hace si hay backup); si no existe en ningún lugar → hueco: recuperación incompleta hasta el log anterior |
| `RMAN-06054: media recovery requesting unknown archived log ... for thread 1 with sequence n` | Se ha aplicado todo el redo conocido y se pide el siguiente | En recuperación tras perder online redo/control file: es el final esperado; abrir con `RESETLOGS` |
| `ORA-01547: warning: RECOVER succeeded but OPEN RESETLOGS would get error below` + `ORA-01194` | La recuperación incompleta no alcanzó la consistencia | Aplicar más redo o usar otro backup |
| `ORA-01152: file n was not restored from a sufficiently old backup` | Un archivo restaurado es posterior al punto de recuperación pedido | Restaurar ese archivo desde un backup anterior |
| `ORA-01589: must use RESETLOGS or NORESETLOGS option for database open` | Se intenta abrir sin especificar tras una recuperación con control file de backup | Usar `OPEN RESETLOGS` |

### 4.5 Recuperación de un tablespace con la base de datos abierta

1. El tablespace está offline (los usuarios reciben error al acceder a sus objetos).
2. `RESTORE TABLESPACE` + `RECOVER TABLESPACE`: el redo se aplica hasta alcanzar el SCN actual de la base de datos (que sigue avanzando mientras tanto).
3. `ALTER TABLESPACE ... ONLINE`: Oracle verifica que el tablespace está al día y lo pone en línea.

### 4.6 Recuperación de prueba (*trial recovery*)

`RECOVER DATABASE TEST` (SQL*Plus) aplica el redo en memoria **sin escribir** en los datafiles y sin marcar nada como recuperado. Detecta si la recuperación encontraría problemas (por ejemplo, bloques corruptos en el redo) antes de comprometerse. Al finalizar, los archivos siguen en el estado anterior.

---

## 5. Conceptos técnicos importantes

### 5.1 Recuperación en NOARCHIVELOG

Sin archived logs, la única recuperación posible es volver al estado del backup:

- Restaurar el **backup consistente** (tomado con la base de datos montada tras cierre limpio), incluidos control file y datafiles.
- Si hay **incrementales** (consistentes), aplicarlos con `RECOVER DATABASE NOREDO`.
- Abrir con `RESETLOGS`.
- Todos los cambios posteriores al último backup **se pierden**.

### 5.2 Huecos de redo

Cualquier archived log que falte (borrado, corrupto, no respaldado) **detiene** la recuperación en ese punto. Opciones:

- Buscar el log en otro destino (segundo destino de archivado, backup duplexado, standby).
- Si no existe en ningún sitio: **recuperación incompleta** hasta el último log disponible antes del hueco + `OPEN RESETLOGS` (pérdida de lo posterior).
- Si existe un incremental posterior al hueco, RMAN puede **saltarlo** aplicando el incremental (un uso valioso de los incrementales).

### 5.3 Tiempo de recuperación

| Factor | Efecto |
|---|---|
| Volumen de redo a aplicar | Principal factor; se reduce con incrementales recientes o image copies actualizadas |
| Restauración de archived logs desde SBT | Puede dominar si los logs están en cinta |
| Paralelismo de aplicación | CPU y E/S aleatoria del almacenamiento |
| Tipo de cambios | Cambios dispersos (muchos bloques distintos) cuestan más E/S que cambios concentrados |

`V$RECOVERY_PROGRESS` permite estimar el tiempo restante durante la recuperación.

### 5.4 Recuperación *user-managed*

Sin RMAN (backups hechos con herramientas del sistema y `BEGIN/END BACKUP`):

- El DBA copia los archivos de backup manualmente.
- `RECOVER [AUTOMATIC] DATABASE` en SQL*Plus aplica el redo; los archived logs deben estar accesibles en el destino de archivado (o indicarse manualmente).
- No hay aplicación de incrementales ni restauración automática de logs.

Se estudia como conocimiento de base; RMAN es el método recomendado.

### 5.5 Después de recuperar

- **Completa:** abrir y verificar; no hace falta nuevo backup, aunque es buena práctica validar.
- **Incompleta / `RESETLOGS`:** nueva incarnation; **backup completo** cuanto antes.
- Revisar el **alert log** y `V$DATABASE_BLOCK_CORRUPTION` por si se detectaron bloques corruptos durante la recuperación.
- Verificar la **aplicación** y comunicar el resultado.

---

## 6. Ejemplos ilustrativos

### 6.1 Recuperación completa de la base de datos

```text
RMAN> STARTUP MOUNT;
RMAN> RESTORE DATABASE;
RMAN> RECOVER DATABASE;

Starting recover at 19-DEC-26
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
destination for restore of datafile 00001: +DATA/ORCL/DATAFILE/system.256.1150000000
...
channel ORA_DISK_1: restore complete, elapsed time: 00:04:12

starting media recovery
archived log for thread 1 with sequence 1381 is already on disk as file +RECO/ORCL/ARCHIVELOG/...
channel ORA_DISK_1: starting archived log restore to default destination
channel ORA_DISK_1: restoring archived log
archived log thread=1 sequence=1376
...
media recovery complete, elapsed time: 00:06:31
Finished recover at 19-DEC-26

RMAN> ALTER DATABASE OPEN;
```

**Interpretación:** RMAN aplicó primero un incremental de nivel 1 ("incremental datafile backup set restore"), después restauró los archived logs que no estaban en disco, aplicó todo el redo (incluido el online) y terminó. La base de datos se abre sin `RESETLOGS`: recuperación completa.

### 6.2 Archivos que necesitan recuperación

```sql
SELECT r.file#, d.name, r.error, r.change#, r.time
FROM   v$recover_file r
JOIN   v$datafile d ON d.file# = r.file#;
```

```text
FILE# NAME                                            ERROR CHANGE#  TIME
----- ----------------------------------------------- ----- -------- ---------
    7 +DATA/ORCL/DATAFILE/ventas_hist.288.1150300001        88412010 16-DEC-26
```

**Interpretación:** el datafile 7 fue restaurado (SCN 88.4 M) y necesita redo desde ese punto. Sin error asociado: el archivo existe y es legible.

### 6.3 Seguimiento del progreso

```sql
SELECT item, units, sofar, total
FROM   v$recovery_progress
WHERE  start_time > SYSDATE - 1/24;
```

```text
ITEM                    UNITS       SOFAR      TOTAL
----------------------- ---------- ---------- ----------
Log Files               Files              37         84
Active Apply Rate       KB/sec          98214
Average Apply Rate      KB/sec          87102
Redo Applied            Megabytes       18602
Last Applied Redo       SCN+Time   ...
Elapsed Time            Seconds           219
```

**Qué representa:** se han aplicado 37 de 84 archived logs a ~87 MB/s de media; con este ritmo puede estimarse el tiempo restante.

### 6.4 Archived log ausente: hueco de redo

```text
RMAN> RECOVER DATABASE;
...
RMAN-03002: failure of recover command at 12/19/2026 11:20:14
RMAN-06053: unable to perform media recovery because of missing log
RMAN-06025: no backup of archived log for thread 1 with sequence 1392 and starting SCN of 90442118 found to restore
```

**Interpretación:** el archived log de la secuencia 1392 no existe ni en disco ni en ningún backup registrado. Si tampoco está en otro destino o standby, la recuperación solo puede llegar hasta la secuencia 1391: recuperación incompleta (`SET UNTIL SEQUENCE 1392 THREAD 1`) y `OPEN RESETLOGS`, con pérdida de los cambios posteriores. Si existiera un incremental posterior a la secuencia 1392, RMAN podría usarlo para saltar el hueco.

### 6.5 Recuperación tras restaurar el control file

```text
RMAN> RECOVER DATABASE;
...
archived log file name=+RECO/ORCL/ARCHIVELOG/2026_12_19/thread_1_seq_1407.399.1150400012 thread=1 sequence=1407
unable to find archived log
archived log thread=1 sequence=1408
RMAN-03002: failure of recover command at 12/19/2026 12:05:51
RMAN-06054: media recovery requesting unknown archived log for thread 1 with sequence 1408 and starting SCN of 92098811

RMAN> ALTER DATABASE OPEN RESETLOGS;
```

**Interpretación:** tras aplicar todo el redo archivado disponible (hasta la secuencia 1407), RMAN pide el siguiente, que nunca se archivó (estaba en el online redo perdido). Este "error" es el final esperado de la recuperación en este escenario; se abre con `RESETLOGS`.

### 6.6 Recuperación de prueba en SQL*Plus

```sql
STARTUP MOUNT
RECOVER DATABASE TEST;
-- ORA-10574: Test recovery did not corrupt any data block
-- ORA-10573: Test recovery tested redo from change 88231940 to 92118830
```

**Qué representa:** la recuperación aplicó todo el redo en memoria sin detectar problemas que corrompan bloques. Da confianza antes de una recuperación real, sin modificar los archivos.

### 6.7 Limitar el espacio de archived logs restaurados

```text
RUN {
  SET ARCHIVELOG DESTINATION TO '/u06/arch_tmp';
  RECOVER DATABASE DELETE ARCHIVELOG MAXSIZE 100G;
}
```

**Qué representa:** los archived logs se restauran en una ubicación temporal, se eliminan tras aplicarse, y RMAN no ocupa más de 100 GB a la vez; útil cuando el volumen de redo a aplicar supera el espacio disponible.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle `RECOVER` | PostgreSQL (recuperación desde archivo) |
|---|---|---|
| Activación | Comando explícito (`RECOVER`) con la BD montada/abierta | Arranque con `recovery.signal` + `restore_command` |
| Incrementales en la recuperación | Aplicados antes del redo | Incrementales combinados antes con `pg_combinebackup` (PG 17) |
| Obtención del redo | RMAN restaura archived logs desde backups automáticamente | `restore_command` obtiene segmentos del archivo |
| Paralelismo | Aplicación de redo paralela | Proceso startup único (con prefetch de bloques, PG 15+) |
| Ámbito | Base de datos, tablespace, datafile, PDB | Clúster completo |
| Recuperación de prueba | `RECOVER DATABASE TEST` | No nativa |
| Rollback de no confirmadas | Tras abrir, con undo | No necesario (MVCC: no visibles) |
| Hueco de redo | Se puede saltar con un incremental posterior | Detiene la recuperación (error FATAL desde PG 13 si no se alcanza el objetivo) |

---

## 8. Enfoque profesional DBA

- **Asegurar la cadena de redo:** archived logs respaldados, duplicados y verificados; es lo que determina si la recuperación será completa.
- **Usar incrementales** para reducir el redo a aplicar y como "puente" ante posibles huecos.
- **Distinguir los errores esperados** (fin del redo tras perder el online redo) de los reales (hueco, archivo de backup demasiado reciente).
- **Supervisar** el progreso con `V$RECOVERY_PROGRESS` y comunicar estimaciones.
- **Aplicar la recuperación mínima necesaria:** datafile o tablespace en línea cuando sea posible.
- **Tras `RESETLOGS`**, backup completo y validación.
- **Documentar** en runbooks qué hacer ante cada error típico.
- **Medir en pruebas** la tasa de aplicación de redo para estimar el RTO.

---

## 9. Consideraciones técnicas

- **Recuperación completa** requiere el online redo actual y un control file actual; con un control file de backup, la apertura exige `RESETLOGS`.
- **Un archived log faltante** limita la recuperación salvo que un incremental permita saltar el hueco.
- **Bloques NOLOGGING** quedan marcados como corruptos lógicamente tras la recuperación si no se respaldaron después de la operación.
- **`RECOVER` en SQL*Plus** no restaura archived logs ni aplica incrementales: es la vía user-managed.
- **Espacio** para archived logs restaurados: planificarlo o usar `DELETE ARCHIVELOG MAXSIZE`.
- **RAC:** se necesita el redo de **todos los threads**.
- **Multitenant:** se pueden recuperar PDBs individualmente con el CDB abierto.

---

## 10. Resumen conceptual

- **`RECOVER`** aplica **incrementales**, **archived logs** y **online redo** a archivos restaurados para hacerlos consistentes.
- **Completa:** hasta el último cambio, sin `RESETLOGS`, sin pérdida de datos. **Incompleta:** hasta un punto anterior, con `RESETLOGS`.
- RMAN **restaura automáticamente** los archived logs necesarios y **prefiere los incrementales** al redo.
- La aplicación de redo es **paralela**; tras abrir, las transacciones no confirmadas se **deshacen** con undo.
- Los archivos restaurados de backups en caliente son ***fuzzy*** hasta aplicar suficiente redo.
- Los **huecos de redo** limitan la recuperación; los incrementales pueden salvarlos.
- **`RECOVER DATABASE TEST`** permite una recuperación de prueba sin escribir.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Performing Complete Database Recovery*, *Performing User-Managed Database Recovery* y *Performing RMAN Recovery: Advanced Scenarios*
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entrada *RECOVER*
- [Oracle Database 19c SQL*Plus User's Guide and Reference — RECOVER](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database 19c Reference — V$RECOVERY_PROGRESS, V$RECOVER_FILE, V$RECOVERY_LOG](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c Error Messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)

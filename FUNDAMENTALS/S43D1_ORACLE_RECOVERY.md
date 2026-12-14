# Semana 43 · Día 1 — Backup y recuperación avanzada: Oracle recovery

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Oracle recovery (fundamentos de la recuperación en Oracle Database)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **recuperación** (*recovery*) en Oracle Database es el conjunto de mecanismos que devuelven la base de datos a un **estado consistente y utilizable** tras un fallo. Incluye:

- La **recuperación de instancia** (*instance recovery*), automática, tras una caída de la instancia.
- La **recuperación de medios** (*media recovery*), iniciada por el DBA, tras la pérdida o el daño de archivos, que combina **restauración** (`RESTORE`) de backups y **recuperación** (`RECOVER`) aplicando incrementales y redo.
- Las tecnologías **Flashback**, que permiten deshacer errores lógicos sin restaurar backups.

### 1.2 Propósito

- Comprender **qué ocurre internamente** cuando Oracle se recupera.
- **Clasificar** cada escenario de fallo y elegir la técnica adecuada.
- Conocer la terminología que se usará toda la semana: restore, recover, completa, incompleta, `RESETLOGS`, incarnation.

### 1.3 Importancia y contexto

La semana 42 trató cómo se generan los backups con RMAN. Esta semana trata **cómo se usan**. Hoy se presenta la visión general; los días siguientes profundizan en `RESTORE DATABASE`, `RECOVER DATABASE`, la recuperación a un punto en el tiempo y la recuperación de bloques. Es el equivalente Oracle de lo estudiado en PostgreSQL en la semana 41, con una diferencia de fondo: Oracle permite recuperar a **granularidades** mucho más finas (datafile, tablespace, tabla, bloque).

---

## 2. Fundamentos y conceptos

### 2.1 Elementos que determinan la consistencia

| Elemento | Papel en la recuperación |
|---|---|
| **SCN** | Reloj lógico. Cada cambio y cada commit tienen un SCN |
| **Cabecera de cada datafile** | Registra el **SCN de checkpoint** del archivo y si está *fuzzy* (puede contener cambios posteriores a ese SCN o faltarle cambios) |
| **Control file** | Registra la estructura de la base de datos, el SCN de checkpoint esperado para cada datafile, el historial de logs y el estado de cierre |
| **Online redo logs** | Cambios recientes, necesarios para la recuperación de instancia |
| **Archived redo logs** | Cambios históricos, necesarios para la recuperación de medios |
| **Undo** | Versiones anteriores de los datos; permite **deshacer** transacciones no confirmadas y dar lecturas consistentes |

Al abrir, Oracle comprueba que **todos los datafiles** están en un SCN coherente con el control file y no son *fuzzy*. Si no es así, exige recuperación.

### 2.2 Roll forward y rollback

Toda recuperación en Oracle tiene dos fases:

1. **Roll forward (cache recovery):** aplicar redo para rehacer **todos** los cambios registrados, confirmados o no. Los bloques quedan como estaban en el momento del fallo (o del objetivo de recuperación), incluido el undo generado.
2. **Rollback (transaction recovery):** deshacer los cambios de las transacciones **no confirmadas**, usando el undo que se reconstruyó en la fase anterior.

En Oracle, el rollback ocurre **después de abrir** la base de datos (*fast-start*): la base de datos está disponible mientras SMON y los procesos de recuperación paralela deshacen las transacciones pendientes; si una sesión necesita un bloque afectado, se deshace bajo demanda.

### 2.3 Recuperación de instancia

Ocurre automáticamente al abrir la base de datos tras un `SHUTDOWN ABORT`, una caída del servidor o un fallo de un proceso crítico:

1. Oracle detecta en el control file que la base de datos no se cerró limpiamente.
2. Aplica el redo de los **online redo logs** desde el último checkpoint (roll forward).
3. Abre la base de datos.
4. Deshace en segundo plano las transacciones no confirmadas (rollback).

No requiere intervención ni backups. Su duración depende de cuánto redo hay que aplicar desde el último checkpoint, controlable con **`FAST_START_MTTR_TARGET`** (tiempo objetivo de recuperación de instancia, en segundos): Oracle ajusta la frecuencia de escritura de bloques sucios para respetarlo. `V$INSTANCE_RECOVERY` muestra la estimación actual.

En RAC, si falla una instancia, otra instancia superviviente realiza la recuperación del thread de la instancia caída (*crash recovery* del thread) sin detener el servicio.

### 2.4 Recuperación de medios

Necesaria cuando un archivo **se pierde o se daña** (o se restaura desde un backup antiguo):

```text
RESTORE  → reconstruye el archivo desde un backup (backup set o image copy)
RECOVER  → aplica incrementales + archived redo + online redo hasta el punto deseado
OPEN     → normal (recuperación completa) o RESETLOGS (recuperación incompleta)
```

| Tipo | Hasta dónde | Apertura | Pérdida de datos |
|---|---|---|---|
| **Completa** | Último cambio registrado (todo el redo, incluido el online) | `ALTER DATABASE OPEN` | Ninguna |
| **Incompleta** (point-in-time) | Un SCN, hora, secuencia o restore point anterior | `ALTER DATABASE OPEN RESETLOGS` | Todo lo posterior al objetivo |

### 2.5 `RESETLOGS` e incarnations

Tras una recuperación incompleta (o tras restaurar un control file de backup), la base de datos debe abrirse con **`RESETLOGS`**:

- Reinicializa los online redo logs (los vacía) y reinicia la **secuencia de log a 1**.
- Crea una nueva **incarnation** de la base de datos (`V$DATABASE_INCARNATION`).
- Los backups y archived logs anteriores **siguen siendo utilizables** (desde 10g, RMAN puede recuperar atravesando `RESETLOGS`), y el catálogo/control file sabe a qué incarnation pertenecen.

Es el equivalente de la **nueva timeline** de PostgreSQL.

### 2.6 Etapas de arranque y operaciones posibles

| Etapa | Qué está disponible | Operaciones de recuperación típicas |
|---|---|---|
| **NOMOUNT** | Instancia (SGA, procesos), spfile/pfile leído | Restaurar control file (`RESTORE CONTROLFILE`) o spfile |
| **MOUNT** | Control file leído; datafiles no abiertos | Restaurar/recuperar la base de datos completa o archivos de `SYSTEM`/undo; recuperación incompleta; `FLASHBACK DATABASE` |
| **OPEN** | Base de datos accesible | Restaurar/recuperar datafiles y tablespaces **no críticos** (offline), block media recovery, Flashback Table/Query |

---

## 3. Arquitectura: escenarios de fallo y técnicas

### 3.1 Mapa de escenarios

| Fallo | Técnica | Estado de la BD durante la recuperación |
|---|---|---|
| Caída de instancia | Recuperación de instancia automática | Arranque normal |
| Pérdida de un datafile **no crítico** | `RESTORE` + `RECOVER DATAFILE/TABLESPACE`, con el archivo offline | **Abierta** (resto disponible) |
| Pérdida de un datafile de **SYSTEM** o undo activo | `RESTORE` + `RECOVER` | **Montada** |
| Pérdida de todos los datafiles | `RESTORE DATABASE` + `RECOVER DATABASE` | Montada |
| Pérdida de **una copia** del control file (multiplexado) | Copiar una copia sana sobre la dañada (o ajustar `CONTROL_FILES`) | Instancia detenida y reiniciada |
| Pérdida de **todas** las copias del control file | `RESTORE CONTROLFILE` + `RECOVER DATABASE` + `OPEN RESETLOGS` | Nomount → mount |
| Pérdida de un **miembro** de un grupo de redo | Eliminar y recrear el miembro | Abierta |
| Pérdida de un grupo de redo **INACTIVE** | `ALTER DATABASE CLEAR [UNARCHIVED] LOGFILE GROUP n` | Abierta/montada |
| Pérdida del grupo de redo **CURRENT** (todos sus miembros) | Recuperación incompleta hasta el último log disponible (pérdida de datos) o failover a standby | Montada |
| Pérdida del spfile | `RESTORE SPFILE FROM AUTOBACKUP` o recrearlo desde un pfile | Nomount |
| Bloques corruptos | **Block media recovery** (día 5) | Abierta |
| Error lógico (borrado, actualización errónea) | Flashback Query/Table/Drop, `RECOVER TABLE`, TSPITR, DBPITR o Flashback Database (día 4) | Según la técnica |
| Pérdida del servidor o del sitio | Failover a standby (Data Guard) o restauración en otro servidor | — |

### 3.2 Tecnologías Flashback

Permiten **deshacer errores lógicos** sin restaurar backups, aprovechando undo, papelera o flashback logs:

| Tecnología | Basada en | Uso |
|---|---|---|
| **Flashback Query** (`AS OF TIMESTAMP/SCN`) | Undo | Consultar datos tal como eran en el pasado |
| **Flashback Version Query** (`VERSIONS BETWEEN`) | Undo | Ver todas las versiones de filas en un intervalo |
| **Flashback Transaction Query** | Undo + `FLASHBACK_TRANSACTION_QUERY` | Ver los cambios de una transacción y el SQL para deshacerlos (requiere *supplemental logging*) |
| **Flashback Table** (`FLASHBACK TABLE ... TO TIMESTAMP/SCN`) | Undo | Devolver una tabla a un momento anterior (requiere `ROW MOVEMENT`) |
| **Flashback Drop** (`FLASHBACK TABLE ... TO BEFORE DROP`) | Papelera (*recycle bin*) | Recuperar una tabla eliminada |
| **Flashback Database** | Flashback logs en la FRA | Devolver la base de datos completa a un momento anterior, sin restaurar backups |

Las basadas en undo dependen de `UNDO_RETENTION` y del espacio de undo disponible; si la información se ha sobrescrito, fallan (por ejemplo, con `ORA-01555`). Flashback Database requiere haberlo activado previamente (día 4). La disponibilidad de algunas funciones depende de la edición (por ejemplo, Flashback Table, Flashback Database y Flashback Transaction Query requieren Enterprise Edition).

### 3.3 Herramientas de diagnóstico

| Herramienta | Función |
|---|---|
| **Alert log** y trazas (ADR) | Errores (ORA-01157, ORA-01110, ORA-00313, ORA-01578...) y contexto |
| `V$RECOVER_FILE` | Datafiles que necesitan recuperación y el motivo |
| `V$DATAFILE_HEADER` | Estado de la cabecera: SCN de checkpoint, *fuzzy*, errores |
| `V$DATAFILE` | Estado, SCN de checkpoint en el control file |
| `V$LOG`, `V$LOGFILE` | Estado de grupos y miembros de redo |
| `V$DATABASE_BLOCK_CORRUPTION` | Bloques corruptos detectados |
| `V$DATABASE_INCARNATION` | Incarnations |
| **RMAN `RESTORE ... PREVIEW` / `VALIDATE`** | Qué backups se usarían y si son legibles |
| **Data Recovery Advisor** (`LIST FAILURE`, `ADVISE FAILURE`, `REPAIR FAILURE`) | Diagnóstico y reparación asistidos; **desaprobado** en versiones recientes (21c) y con soporte limitado a instancia única: consultar el estado en la versión usada |

---

## 4. Funcionamiento interno

### 4.1 Cómo decide Oracle que hace falta recuperación

Al montar y abrir:

1. Compara el **SCN de checkpoint** de cada datafile (cabecera) con el registrado en el **control file**.
2. Si un datafile es **más antiguo** (restaurado de un backup) → necesita recuperación de medios (`ORA-01113: file n needs media recovery`).
3. Si la cabecera indica que el archivo está **fuzzy** (por ejemplo, copiado en caliente y no recuperado lo suficiente) → no puede abrirse (`ORA-01194: file n needs more recovery to be consistent`).
4. Si el archivo **no existe o no es legible** → `ORA-01157: cannot identify/lock data file n` + `ORA-01110: data file n: '<ruta>'`.
5. Si el control file indica un cierre no limpio, pero los archivos son coherentes → recuperación de instancia.

### 4.2 Recuperación de medios: secuencia

```text
1. Determinar archivos afectados y SCN de partida (cabecera de cada archivo restaurado)
2. RMAN restaura los archivos desde el backup adecuado
3. RMAN aplica incrementales de nivel 1 (más rápido que redo)
4. RMAN restaura los archived logs necesarios (si no están en disco) y Oracle los aplica
5. Se aplica el online redo (recuperación completa) o se detiene en el objetivo (incompleta)
6. OPEN (completa) / OPEN RESETLOGS (incompleta)
7. Rollback de transacciones no confirmadas en segundo plano
```

La aplicación de redo es **paralela** por defecto (varios procesos aplican redo a distintos bloques), lo que acelera la recuperación en sistemas multinúcleo.

### 4.3 Recuperación de un datafile con la base de datos abierta

Para un datafile que no pertenece a `SYSTEM` ni al undo activo:

1. Poner el datafile (o el tablespace) **offline**.
2. `RESTORE DATAFILE n;`
3. `RECOVER DATAFILE n;` (aplica redo hasta alcanzar el SCN actual de la base de datos).
4. Poner el datafile **online**.

Durante el proceso, el resto de la base de datos sigue disponible; solo los objetos de ese archivo no son accesibles. Esta capacidad de recuperación **parcial y en línea** es una diferencia fundamental con PostgreSQL.

### 4.4 Pérdida del grupo de redo actual

Es uno de los fallos más graves sin Data Guard:

- El redo del grupo CURRENT aún no está archivado: los cambios confirmados registrados solo allí **se pierden**.
- Si la instancia sigue en marcha, la base de datos suele detenerse; si no se puede hacer un checkpoint completo, hay que hacer una **recuperación incompleta** hasta el último archived log disponible y abrir con `RESETLOGS`.
- La prevención es la **multiplexación** de los online redo logs en discos independientes y, para pérdida cero, Data Guard con transporte síncrono.

---

## 5. Conceptos técnicos importantes

### 5.1 Restore frente a recover

| | Restore | Recover |
|---|---|---|
| Qué hace | Copia archivos desde backups | Aplica cambios (incrementales y redo) |
| Fuente | Backup sets, image copies | Incrementales, archived logs, online redo |
| Resultado | Archivos en un estado antiguo (SCN del backup) | Archivos en el SCN deseado y consistentes |
| Comando RMAN | `RESTORE` | `RECOVER` |

Siempre es `RESTORE` seguido de `RECOVER` (salvo en NOARCHIVELOG sin incrementales, donde no hay redo que aplicar y se usa `RECOVER ... NOREDO` o se abre con `RESETLOGS` tras restaurar el backup consistente).

### 5.2 Recuperación completa frente a incompleta

- **Completa:** sin pérdida de datos; requiere **todo** el redo desde el backup, incluido el online redo actual. Se abre sin `RESETLOGS`.
- **Incompleta:** intencional (para deshacer un error) o forzada (falta redo: un archived log perdido, el grupo current perdido). Se abre con `RESETLOGS` y crea una nueva incarnation. Siempre conviene **tomar un backup** después.

### 5.3 MTTR y RTO

- **`FAST_START_MTTR_TARGET`** acota la duración de la **recuperación de instancia**.
- La duración de la **recuperación de medios** depende del tamaño de lo restaurado y del redo a aplicar: más incrementales y backups recientes → menos redo → menor RTO.
- Las **image copies** con `SWITCH` (S42D3), **Flashback Database** y **Data Guard** son las opciones para RTO muy bajos.

### 5.4 Recuperación de datafiles sin backup

Si se pierde un datafile **creado después** del último backup, RMAN puede **recrearlo vacío** (a partir de la información del control file) y aplicar todo el redo desde su creación, siempre que exista el redo completo desde ese momento. Esto lo hace automáticamente `RESTORE`/`RECOVER`.

### 5.5 Preparación para la recuperación

- Modo **ARCHIVELOG** y **FORCE LOGGING**.
- **Control files multiplexados** y **autobackup** activado.
- **Online redo logs multiplexados**.
- **DBID** documentado.
- **Backups validados** y **restauraciones probadas**.
- **Flashback Database** activado (si se dispone de Enterprise Edition y espacio en la FRA), para errores lógicos graves.
- **Runbooks** por escenario (S41D5).

---

## 6. Ejemplos ilustrativos

### 6.1 Diagnóstico de un datafile perdido

```text
-- Alert log
ORA-01157: cannot identify/lock data file 7 - see DBWR trace file
ORA-01110: data file 7: '+DATA/ORCL/DATAFILE/ventas_hist.288.1150300001'
ORA-17503: ksfdopn:2 Failed to open file +DATA/ORCL/DATAFILE/ventas_hist.288.1150300001
```

```sql
SELECT file#, online_status, error, change#, time FROM v$recover_file;
--  FILE#  ONLINE_STATUS  ERROR           CHANGE#  TIME
--      7  ONLINE         FILE NOT FOUND        0
```

**Interpretación:** el datafile 7 (tablespace `VENTAS_HIST`) no existe. No pertenece a `SYSTEM`: puede recuperarse con la base de datos abierta.

### 6.2 Recuperación en línea de un datafile no crítico

```text
RMAN> ALTER DATABASE DATAFILE 7 OFFLINE;
RMAN> RESTORE DATAFILE 7;
RMAN> RECOVER DATAFILE 7;
RMAN> ALTER DATABASE DATAFILE 7 ONLINE;
```

**Qué representa:** el procedimiento canónico restore → recover → online. Los usuarios de otros tablespaces no se ven afectados.

### 6.3 Estado de las cabeceras

```sql
SELECT file#, status, fuzzy, checkpoint_change#, TO_CHAR(checkpoint_time, 'YYYY-MM-DD HH24:MI') AS ckpt
FROM   v$datafile_header
ORDER  BY file#;
```

```text
FILE# STATUS  FUZ CHECKPOINT_CHANGE# CKPT
----- ------- --- ------------------ ----------------
    1 ONLINE  NO           92118830 2026-12-19 10:02
    5 ONLINE  NO           92118830 2026-12-19 10:02
    7 ONLINE  YES          88412010 2026-12-16 01:22
```

**Interpretación:** el datafile 7 acaba de restaurarse desde un backup del día 16 (SCN 88.4 M) y está *fuzzy*: necesita redo hasta alcanzar el SCN de los demás archivos.

### 6.4 Pérdida de una copia del control file

```text
-- Alert log
ORA-00210: cannot open the specified control file
ORA-00202: control file: '/u02/oradata/ORCL/control02.ctl'
```

```bash
# Con la instancia detenida: copiar una copia sana sobre la dañada
cp /u01/oradata/ORCL/control01.ctl /u02/oradata/ORCL/control02.ctl
```

**Qué representa:** gracias a la multiplexación, perder una copia del control file se resuelve copiando otra (todas son idénticas) y reiniciando, sin restaurar backups ni perder datos. Si el disco no está disponible, se puede eliminar temporalmente esa ruta de `CONTROL_FILES` en el spfile.

### 6.5 Pérdida de un miembro de un grupo de redo

```sql
SELECT group#, member, status FROM v$logfile WHERE status = 'INVALID';
--  GROUP#  MEMBER                         STATUS
--       2  /u02/oradata/ORCL/redo02b.log  INVALID

ALTER DATABASE DROP LOGFILE MEMBER '/u02/oradata/ORCL/redo02b.log';
ALTER DATABASE ADD LOGFILE MEMBER '/u02/oradata/ORCL/redo02b.log' TO GROUP 2;
```

**Qué representa:** el grupo 2 sigue funcionando con su otro miembro; se recrea el miembro dañado (el grupo no debe ser el CURRENT en el momento de eliminar el miembro; si lo es, se fuerza antes un cambio de log). Sin multiplexación, este fallo sería mucho más grave.

### 6.6 Flashback Query para examinar un error

```sql
SELECT id, importe, estado
FROM   ventas.pedidos AS OF TIMESTAMP TO_TIMESTAMP('2026-12-19 09:40:00', 'YYYY-MM-DD HH24:MI:SS')
WHERE  cliente_id = 4812;
```

**Qué representa:** lectura de los datos tal como eran a las 09:40, usando el undo. Permite comprobar qué había antes de un error y, si el undo lo conserva, reinsertar o corregir los datos sin restaurar nada.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle | PostgreSQL |
|---|---|---|
| Recuperación tras caída | Roll forward con online redo + rollback con undo tras abrir | Redo desde el último checkpoint; las transacciones no confirmadas simplemente no son visibles (MVCC), sin fase de rollback |
| Control del tiempo de recuperación tras caída | `FAST_START_MTTR_TARGET` | `checkpoint_timeout`, `max_wal_size` |
| Granularidad de la recuperación de medios | Base de datos, tablespace, datafile, bloque | Clúster completo |
| Recuperación en línea de una parte | Sí (datafile offline) | No |
| Nueva línea histórica | Incarnation (`RESETLOGS`) | Timeline |
| Errores lógicos sin restaurar | Tecnologías Flashback | No nativo (PITR en auxiliar) |
| Control file / `pg_control` | Multiplexado, restaurable desde autobackup | Un `pg_control`, restaurado con el clúster |

---

## 8. Enfoque profesional DBA

- **Clasificar el fallo** con evidencia (alert log, `V$RECOVER_FILE`, `V$DATAFILE_HEADER`, `V$LOG`) antes de actuar.
- **Elegir la técnica de menor impacto:** recuperación de un datafile en línea antes que de la base de datos completa; Flashback antes que restaurar; block media recovery antes que restaurar un datafile.
- **Preferir la recuperación completa**; recurrir a la incompleta solo cuando sea intencional o inevitable, y comunicar la pérdida de datos.
- **Preparar el terreno:** multiplexación de control files y redo logs, autobackup, ARCHIVELOG, FORCE LOGGING, Flashback Database, DBID documentado.
- **Usar `RESTORE ... PREVIEW` y `VALIDATE`** para confirmar que los backups necesarios existen y son legibles antes de empezar.
- **Tras una recuperación incompleta o `RESETLOGS`**, tomar un backup completo.
- **Practicar** cada escenario en un entorno de pruebas y mantener runbooks actualizados.

---

## 9. Consideraciones técnicas

- **Archivos de SYSTEM y undo activo** solo se recuperan con la base de datos montada.
- **Perder el grupo de redo CURRENT** sin standby implica pérdida de datos.
- **`RESETLOGS` crea una nueva incarnation**; RMAN maneja la recuperación a través de incarnations, pero conviene un backup nuevo.
- **Flashback basado en undo** depende de `UNDO_RETENTION` y del espacio de undo; no garantiza la disponibilidad salvo con `RETENTION GUARANTEE`.
- **Data Recovery Advisor** está desaprobado en versiones recientes; no basar procedimientos en él.
- **Edición y licencias:** varias funciones (Flashback Database, Flashback Table, paralelismo de RMAN, block media recovery) dependen de Enterprise Edition; confirmar en el *Licensing Information User Manual*.
- **Multitenant:** se pueden recuperar PDBs individuales; el CDB root y el undo compartido (si no se usa undo local) imponen restricciones.

---

## 10. Resumen conceptual

- La recuperación en Oracle combina **roll forward** (aplicar redo) y **rollback** (deshacer con undo, tras abrir).
- **Recuperación de instancia:** automática tras una caída, con online redo; su duración se controla con `FAST_START_MTTR_TARGET`.
- **Recuperación de medios:** `RESTORE` (desde backups) + `RECOVER` (incrementales + redo); **completa** (sin pérdida, `OPEN`) o **incompleta** (`OPEN RESETLOGS`, nueva incarnation).
- Oracle permite recuperar a nivel de **base de datos, tablespace, datafile y bloque**, en muchos casos con la base de datos abierta.
- Las tecnologías **Flashback** deshacen errores lógicos sin restaurar.
- El diagnóstico se apoya en el **alert log**, `V$RECOVER_FILE`, `V$DATAFILE_HEADER` y `V$LOG`.
- La preparación (multiplexación, ARCHIVELOG, autobackup, Flashback, pruebas) determina el resultado.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — partes *Diagnosing and Responding to Failures* y *Performing User-Directed Recovery*
- [Oracle Database 19c Concepts — Backup and Recovery / Instance Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- [Oracle Database 19c Administrator's Guide — Managing Control Files / Managing the Redo Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c Development Guide — Using Oracle Flashback Technology](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/)
- [Oracle Database 19c Reference — V$RECOVER_FILE, V$DATAFILE_HEADER, FAST_START_MTTR_TARGET](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

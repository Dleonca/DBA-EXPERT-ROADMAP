# Semana 42 · Día 4 — Backup y recuperación avanzada: Archivelog

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Archivelog (modo ARCHIVELOG y archived redo logs)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**ARCHIVELOG** es el modo de funcionamiento de una base de datos Oracle en el que, cada vez que se llena un **grupo de online redo log**, su contenido se **copia** a uno o más destinos como **archived redo log** (log archivado) antes de que el grupo pueda reutilizarse. El conjunto de archived logs forma una historia continua de todos los cambios de la base de datos.

El modo contrario, **NOARCHIVELOG**, reutiliza los grupos de redo sin conservar copia: el redo anterior se pierde al sobrescribirse.

### 1.2 Propósito

El modo ARCHIVELOG es requisito para:

- **Backups en caliente** (con la base de datos abierta) con RMAN.
- **Recuperación completa** tras la pérdida de datafiles: restaurar y aplicar todo el redo hasta el último cambio.
- **Recuperación a un punto en el tiempo** (DBPITR, TSPITR, `RECOVER TABLE`).
- **Data Guard** (envío y aplicación de redo en standbys), **GoldenGate** y otras tecnologías basadas en redo.
- **Flashback Database** (además de flashback logs).
- Recuperación de datafiles con la base de datos abierta (en línea).

### 1.3 Importancia y contexto

Es el equivalente Oracle del archivado de WAL de PostgreSQL (S41D1). Prácticamente **toda base de datos de producción** debe funcionar en modo ARCHIVELOG. Esta lección cubre la arquitectura del redo, la configuración del archivado, su supervisión y los incidentes asociados (por ejemplo, la detención de la base de datos por destino de archivado lleno), así como la gestión de los archived logs dentro de la estrategia RMAN.

---

## 2. Fundamentos y conceptos

### 2.1 Redo: repaso

- Cada cambio en la base de datos genera **entradas de redo** (*redo records*) que describen el cambio en bloques de datos (incluido el undo).
- Las entradas se escriben en el **redo log buffer** (SGA) y el proceso **LGWR** las escribe en el **grupo de online redo log actual**.
- En el **commit**, LGWR escribe el redo de la transacción antes de confirmar (*write-ahead logging*, S39D4).
- La base de datos tiene **al menos dos grupos** de online redo logs, usados de forma **circular**; cada grupo puede tener varios **miembros** (copias idénticas en discos distintos: *multiplexación*).

### 2.2 Estados de un grupo de redo

| Estado (`V$LOG.STATUS`) | Significado |
|---|---|
| **CURRENT** | Grupo en el que LGWR escribe actualmente |
| **ACTIVE** | Ya no es el actual, pero aún es necesario para la **recuperación de instancia** (su checkpoint no ha terminado) |
| **INACTIVE** | No es necesario para la recuperación de instancia; reutilizable si ya está archivado (en ARCHIVELOG) |
| **UNUSED** | Recién creado, nunca usado |
| **CLEARING / CLEARING_CURRENT** | En proceso de reinicialización |

La columna `ARCHIVED` (`YES`/`NO`) indica si el grupo ya se archivó.

### 2.3 Cambio de log (*log switch*)

Cuando el grupo actual se llena (o se fuerza con `ALTER SYSTEM SWITCH LOGFILE` o `ALTER SYSTEM ARCHIVE LOG CURRENT`):

1. LGWR pasa a escribir en el siguiente grupo.
2. Se inicia un **checkpoint** asociado al grupo que se ha llenado.
3. En modo ARCHIVELOG, el grupo lleno queda **pendiente de archivar**; un proceso **ARCn** lo copia a los destinos configurados.
4. El grupo solo podrá reutilizarse cuando esté **archivado** (en ARCHIVELOG) y su checkpoint completado (estado INACTIVE).

### 2.4 Número de secuencia, thread y resetlogs

Cada log tiene:

- **Número de secuencia** (*log sequence number*): se incrementa en cada cambio de log; identifica el orden.
- **Thread:** en RAC, cada instancia tiene su propio flujo de redo (thread); en instancia única, el thread es 1.
- **Resetlogs ID / incarnation:** al abrir la base de datos con `RESETLOGS` (tras una recuperación incompleta), la secuencia vuelve a empezar en 1 y comienza una nueva **incarnation**. El identificador de resetlogs distingue los archived logs de distintas incarnations.

Por eso el formato del nombre de los archived logs debe incluir **thread, secuencia y resetlogs ID** (`%t`, `%s`, `%r`).

### 2.5 NOARCHIVELOG frente a ARCHIVELOG

| Aspecto | NOARCHIVELOG | ARCHIVELOG |
|---|---|---|
| Redo histórico | Se pierde al reutilizar grupos | Se conserva como archived logs |
| Backups | Solo consistentes, con la base de datos montada | En caliente, con la base de datos abierta |
| Recuperación tras pérdida de datafiles | Solo restaurando el último backup completo (se pierde todo lo posterior) | Recuperación completa o a un punto en el tiempo |
| Recuperación de instancia (caída) | Sí (usa online redo logs) | Sí |
| Data Guard, Flashback Database | No | Sí |
| Coste | Ninguno adicional | Espacio para archived logs, E/S de archivado, gestión |

---

## 3. Arquitectura y componentes

### 3.1 Componentes

```text
Sesiones ─► Redo log buffer ─► LGWR ─► Online redo logs (grupos circulares, miembros multiplexados)
                                              │
                                              │ grupo lleno
                                              ▼
                                         ARCn (procesos de archivado)
                                              │
                    ┌─────────────────────────┼──────────────────────────┐
                    ▼                         ▼                          ▼
          LOG_ARCHIVE_DEST_1          LOG_ARCHIVE_DEST_2          LOG_ARCHIVE_DEST_n
          (FRA o ruta local)          (otra ruta local)           (SERVICE=standby, Data Guard)
```

| Componente | Función |
|---|---|
| **ARCn** | Procesos que copian los grupos llenos a los destinos; número inicial controlado por `LOG_ARCHIVE_MAX_PROCESSES` (Oracle puede iniciar más según la carga) |
| **`LOG_ARCHIVE_DEST_n`** (n = 1…31) | Destinos de archivado: `LOCATION=` (local o ASM), `LOCATION=USE_DB_RECOVERY_FILE_DEST` (FRA), `SERVICE=` (base de datos remota, Data Guard) |
| **`LOG_ARCHIVE_DEST_STATE_n`** | `ENABLE`, `DEFER`, `ALTERNATE` |
| **Atributos de destino** | `MANDATORY`/`OPTIONAL`, `REOPEN=segundos`, `VALID_FOR=(...)`, `ALTERNATE=`, `MAX_FAILURE`, y para Data Guard `SYNC`/`ASYNC`, `DB_UNIQUE_NAME`... |
| **`LOG_ARCHIVE_FORMAT`** | Formato del nombre de archivo (por ejemplo `arch_%t_%s_%r.arc`); no aplica a archivos OMF en la FRA |
| **`LOG_ARCHIVE_MIN_SUCCEED_DEST`** | Número mínimo de destinos locales que deben archivar con éxito |
| **`ARCHIVE_LAG_TARGET`** | Fuerza un cambio de log si han pasado más de N segundos (acota la pérdida de datos en standbys) |
| **FRA** | Destino recomendado: gestión automática del espacio y de los archivos obsoletos |

Si existe una FRA configurada y no se define ningún `LOG_ARCHIVE_DEST_n`, Oracle archiva **implícitamente** en la FRA.

### 3.2 Destinos obligatorios y opcionales

- **MANDATORY:** el grupo **no puede reutilizarse** hasta que se archive con éxito en ese destino. Si el destino falla, la base de datos acabará deteniéndose cuando necesite reutilizar ese grupo.
- **OPTIONAL** (valor por defecto): un fallo no impide la reutilización, siempre que se cumpla `LOG_ARCHIVE_MIN_SUCCEED_DEST` (por defecto 1: al menos un destino local debe archivar con éxito).
- **REOPEN:** tiempo tras el cual ARCn reintenta un destino que falló.
- **ALTERNATE:** destino alternativo a usar si el principal falla.

### 3.3 Vistas

| Vista | Información |
|---|---|
| `V$DATABASE` (`LOG_MODE`, `FORCE_LOGGING`) | Modo de archivado y force logging |
| `V$LOG`, `V$LOGFILE` | Grupos, miembros, estados, tamaños, si están archivados |
| `V$ARCHIVED_LOG` | Registro de archived logs (nombre, secuencia, thread, SCN inicial/final, destino, si está respaldado o eliminado) |
| `V$ARCHIVE_DEST`, `V$ARCHIVE_DEST_STATUS` | Configuración y estado de cada destino; errores |
| `V$ARCHIVE_PROCESSES` | Estado de los procesos ARCn |
| `V$LOG_HISTORY` | Historial de cambios de log |
| `V$RECOVERY_FILE_DEST`, `V$RECOVERY_AREA_USAGE` | Espacio de la FRA |

---

## 4. Funcionamiento interno

### 4.1 Activar el modo ARCHIVELOG

El cambio requiere que la base de datos esté **montada, no abierta**:

1. Configurar los destinos (o la FRA).
2. `SHUTDOWN IMMEDIATE`
3. `STARTUP MOUNT`
4. `ALTER DATABASE ARCHIVELOG;`
5. `ALTER DATABASE OPEN;`
6. **Tomar un backup completo** inmediatamente: los backups hechos en NOARCHIVELOG no permiten aplicar los archived logs que se generen a partir de ahora como punto de partida de una recuperación completa en caliente.

En entornos multitenant, el modo de archivado es del **CDB** completo; no se configura por PDB.

### 4.2 Archivado de un grupo

1. Se produce el cambio de log.
2. ARCn lee el grupo lleno (de cualquiera de sus miembros válidos).
3. Escribe el archived log en cada destino habilitado.
4. Registra cada archived log en el control file (`V$ARCHIVED_LOG`).
5. Cuando los destinos obligatorios y el mínimo de destinos se han cumplido, marca el grupo como archivado.

### 4.3 Bloqueo por archivado

Si ARCn **no puede archivar** (destino lleno, FRA sin espacio, destino obligatorio caído):

1. Los grupos llenos se acumulan sin archivar.
2. Cuando LGWR necesita reutilizar el siguiente grupo y este **no está archivado**, LGWR **espera**.
3. Todas las sesiones que generan redo **se bloquean** (esperando en eventos como `log file switch (archiving needed)`).
4. El alert log muestra errores de archivado, y los usuarios pueden recibir **ORA-00257** (error del archivador; solo se permiten conexiones administrativas hasta que se resuelva).

Es el incidente más típico del modo ARCHIVELOG. La solución es **liberar espacio de forma segura**: respaldar y eliminar archived logs con RMAN (`BACKUP ARCHIVELOG ALL DELETE INPUT`), eliminar backups obsoletos de la FRA (`DELETE OBSOLETE`), aumentar `DB_RECOVERY_FILE_DEST_SIZE` si hay espacio físico, o habilitar un destino alternativo. **No** se deben borrar archived logs con el sistema operativo sin que estén respaldados: se rompería la capacidad de recuperación (y el repositorio quedaría desactualizado hasta un `CROSSCHECK`).

### 4.4 Force logging y operaciones NOLOGGING

Ciertas operaciones pueden ejecutarse en modo **NOLOGGING** (por ejemplo, `CREATE TABLE ... AS SELECT NOLOGGING`, cargas directas `INSERT /*+ APPEND */` en tablas NOLOGGING, creación de índices NOLOGGING): generan un redo mínimo y sus bloques **no pueden recuperarse** desde el redo. Si se restaura un backup anterior y se aplica el redo, esos bloques quedan marcados como **corruptos lógicamente** (*soft corrupt*).

- **`ALTER DATABASE FORCE LOGGING;`** obliga a generar redo completo para todas las operaciones, ignorando NOLOGGING. Es recomendable (y obligatorio en Data Guard) cuando la recuperabilidad es prioritaria.
- Para detectar archivos afectados: `REPORT UNRECOVERABLE` en RMAN, o `V$DATAFILE.UNRECOVERABLE_CHANGE#` / `UNRECOVERABLE_TIME`. Tras una operación NOLOGGING, hay que respaldar los datafiles afectados.

### 4.5 Gestión de archived logs con RMAN

| Necesidad | Mecanismo |
|---|---|
| Respaldar archived logs | `BACKUP ARCHIVELOG ALL`, `... NOT BACKED UP n TIMES`, `PLUS ARCHIVELOG` |
| Liberar espacio tras respaldarlos | `DELETE INPUT` en el backup, o `DELETE ARCHIVELOG ALL BACKED UP n TIMES TO DEVICE TYPE ...` |
| Regla persistente de borrado | `CONFIGURE ARCHIVELOG DELETION POLICY TO BACKED UP n TIMES TO DEVICE TYPE ...` / `TO APPLIED ON [ALL] STANDBY` / `TO SHIPPED TO ALL STANDBY` |
| Sincronizar el repositorio | `CROSSCHECK ARCHIVELOG ALL` + `DELETE EXPIRED ARCHIVELOG ALL` |
| Registrar archived logs no conocidos | `CATALOG ARCHIVELOG '...'` / `CATALOG START WITH '...'` |
| Evitar respaldar duplicados | `CONFIGURE BACKUP OPTIMIZATION ON` |

En la FRA, la política de borrado determina qué archived logs se consideran **recuperables** (eliminables) cuando falta espacio.

### 4.6 Dimensionamiento de los online redo logs

El tamaño de los grupos determina la frecuencia de cambios de log:

- Grupos **pequeños**: cambios muy frecuentes → muchos checkpoints, esperas `log file switch (checkpoint incomplete)`, muchos archived logs pequeños.
- Grupos **grandes**: menos cambios, pero más redo sin archivar en el grupo actual (mayor exposición si se pierde el grupo y no hay standby).
- Una pauta habitual es dimensionarlos para unos pocos cambios por hora en el pico (S39D4), y usar `ARCHIVE_LAG_TARGET` para limitar el tiempo máximo entre cambios.
- Debe haber **suficientes grupos** para que ARCn y los checkpoints terminen antes de que LGWR necesite reutilizarlos.

---

## 5. Conceptos técnicos importantes

### 5.1 Multiplexación de online redo logs

Los online redo logs **no se respaldan con RMAN**. Su protección es la **multiplexación**: cada grupo con al menos dos miembros en discos (o grupos de discos ASM) distintos. Perder todos los miembros del grupo CURRENT implica pérdida de datos confirmados (y una recuperación incompleta) salvo que exista un standby sincronizado.

### 5.2 Archived logs y recuperación

```text
Backup nivel 0 (SCN 88.2M) ─── L1 ─── L1 ─── [archived logs seq 1201..1388] ─── online redo (seq 1389)
                                                                                    │
                                             recuperación completa: hasta el final ─┘
```

- Para una **recuperación completa**, se necesitan todos los archived logs desde el SCN del backup restaurado (o del último incremental aplicado) hasta el presente, más el online redo actual.
- Un **hueco** (*gap*) en la secuencia impide avanzar más allá: la recuperación será incompleta hasta el último log anterior al hueco (requiriendo `OPEN RESETLOGS`).

### 5.3 Supervisión

| Indicador | Cómo |
|---|---|
| Errores de archivado | `V$ARCHIVE_DEST_STATUS` (`STATUS`, `ERROR`), alert log |
| Grupos no archivados | `V$LOG` (`ARCHIVED = 'NO'` en grupos no actuales) |
| Espacio de la FRA y de los destinos | `V$RECOVERY_FILE_DEST`, `V$RECOVERY_AREA_USAGE`, sistema de archivos/ASM |
| Generación de redo | `V$ARCHIVED_LOG` por hora/día (S39D1) |
| Frecuencia de cambios de log | `V$LOG_HISTORY` |
| Archived logs sin respaldar | `V$ARCHIVED_LOG.BACKUP_COUNT = 0`, `REPORT NEED BACKUP` |
| Operaciones NOLOGGING | `V$DATAFILE.UNRECOVERABLE_TIME`, `REPORT UNRECOVERABLE` |

### 5.4 Relación con Data Guard

En Data Guard, un destino `LOG_ARCHIVE_DEST_n` con `SERVICE=` envía el redo a la base de datos standby (en tiempo real con `SYNC` o `ASYNC` desde el redo log buffer o los online logs mediante procesos de transporte). La política `APPLIED ON ALL STANDBY` evita eliminar archived logs que el standby todavía no ha aplicado. Se estudiará en el mes 11.

---

## 6. Ejemplos ilustrativos

### 6.1 Comprobar el modo

```sql
SELECT name, log_mode, force_logging FROM v$database;
--  NAME  LOG_MODE      FORCE_LOGGING
--  ORCL  NOARCHIVELOG  NO
```

```text
SQL> ARCHIVE LOG LIST
Database log mode              No Archive Mode
Automatic archival             Disabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     1386
Current log sequence           1388
```

**Qué representa:** la base de datos está en NOARCHIVELOG: no admite backups en caliente ni recuperación a un punto en el tiempo.

### 6.2 Activar ARCHIVELOG con la FRA como destino

```sql
ALTER SYSTEM SET db_recovery_file_dest_size = 500G SCOPE = BOTH;
ALTER SYSTEM SET db_recovery_file_dest      = '+RECO' SCOPE = BOTH;

SHUTDOWN IMMEDIATE
STARTUP MOUNT
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE FORCE LOGGING;
ALTER DATABASE OPEN;
```

```text
RMAN> BACKUP INCREMENTAL LEVEL 0 DATABASE PLUS ARCHIVELOG;
```

**Qué representa:** se define la FRA (primero el tamaño, luego la ubicación), se activa el modo de archivado y el force logging con la base de datos montada, y se toma inmediatamente un backup base que podrá recuperarse con los archived logs futuros.

### 6.3 Varios destinos de archivado

```sql
ALTER SYSTEM SET log_archive_dest_1 = 'LOCATION=USE_DB_RECOVERY_FILE_DEST MANDATORY' SCOPE = BOTH;
ALTER SYSTEM SET log_archive_dest_2 = 'LOCATION=/arch2/ORCL OPTIONAL REOPEN=300' SCOPE = BOTH;
ALTER SYSTEM SET log_archive_format = 'arch_%t_%s_%r.arc' SCOPE = SPFILE;
```

**Qué representa:** cada archived log se escribe en la FRA (obligatorio) y en una segunda ubicación local (opcional, reintentando cada 5 minutos si falla). El formato con `%t_%s_%r` garantiza nombres únicos entre threads e incarnations; se aplica a destinos no OMF y requiere reinicio al usar `SCOPE = SPFILE`.

### 6.4 Estado de los grupos de redo

```sql
SELECT group#, thread#, sequence#, ROUND(bytes/1024/1024) AS mb, members, archived, status
FROM   v$log
ORDER  BY group#;
```

```text
GROUP# THREAD# SEQUENCE#   MB MEMBERS ARC STATUS
------ ------- --------- ---- ------- --- ----------
     1       1      1386 2048       2 YES INACTIVE
     2       1      1387 2048       2 NO  ACTIVE
     3       1      1388 2048       2 NO  CURRENT
```

**Interpretación:** el grupo 2 está lleno pero no archivado y aún activo; si el grupo 1 se reutiliza y el grupo 2 sigue sin archivar al siguiente cambio, la base de datos podría detenerse. Un patrón persistente así indica que el archivado no da abasto o ha fallado.

### 6.5 Estado de los destinos

```sql
SELECT dest_id, dest_name, status, type, destination, error
FROM   v$archive_dest_status
WHERE  status <> 'INACTIVE';
```

```text
DEST_ID DEST_NAME           STATUS    TYPE  DESTINATION             ERROR
------- ------------------- --------- ----- ----------------------- -------------------------------------------
      1 LOG_ARCHIVE_DEST_1  VALID     LOCAL USE_DB_RECOVERY_FILE_DEST
      2 LOG_ARCHIVE_DEST_2  ERROR     LOCAL /arch2/ORCL             ORA-19504: failed to create file "/arch2/..."
```

**Interpretación:** el segundo destino falla (probablemente por espacio o permisos). Al ser opcional, la base de datos sigue funcionando, pero la segunda copia no se está generando: debe corregirse.

### 6.6 Liberar espacio de forma segura ante un bloqueo de archivado

```text
-- Situación: alert log con "ORA-19809: limit exceeded for recovery files" y "ORA-00257"

RMAN> BACKUP ARCHIVELOG ALL NOT BACKED UP 1 TIMES DEVICE TYPE SBT;
RMAN> DELETE NOPROMPT ARCHIVELOG ALL BACKED UP 1 TIMES TO DEVICE TYPE SBT;
RMAN> DELETE NOPROMPT OBSOLETE;
```

```sql
-- Si hay espacio físico en el grupo de discos, ampliar temporalmente la cuota de la FRA
ALTER SYSTEM SET db_recovery_file_dest_size = 650G SCOPE = BOTH;
```

**Qué representa:** los archived logs se respaldan primero a cinta/SBT y solo después se eliminan de la FRA; se eliminan también los backups obsoletos. En cuanto hay espacio, ARCn archiva los grupos pendientes y las sesiones se desbloquean. Después hay que analizar la causa (crecimiento del redo, backups de archived logs que no se ejecutaron, cuota insuficiente).

### 6.7 Generación de redo por día

```sql
SELECT TRUNC(completion_time)                                   AS dia,
       COUNT(*)                                                 AS logs,
       ROUND(SUM(blocks * block_size) / 1024 / 1024 / 1024, 1) AS gb
FROM   v$archived_log
WHERE  dest_id = 1
  AND  completion_time > SYSDATE - 14
GROUP  BY TRUNC(completion_time)
ORDER  BY dia;
```

**Propósito:** dimensionar la FRA, la frecuencia de backups de archived logs y el ancho de banda hacia standbys (S39D1). Filtrar por un destino evita contar varias veces los logs archivados en varios destinos.

### 6.8 Detectar operaciones NOLOGGING

```text
RMAN> REPORT UNRECOVERABLE;

Report of files that need backup due to unrecoverable operations
File Type of Backup Required Name
---- ----------------------- -----------------------------------
7    full or incremental     +DATA/ORCL/DATAFILE/staging.288.1150300001
```

**Interpretación:** el datafile 7 tuvo operaciones NOLOGGING posteriores a su último backup; si se restaurara y recuperara con redo, los bloques afectados quedarían inutilizables. Hay que respaldarlo (o activar `FORCE LOGGING` para que no vuelva a ocurrir).

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle ARCHIVELOG | PostgreSQL archivado de WAL |
|---|---|---|
| Activación | `ALTER DATABASE ARCHIVELOG` (montada) | `archive_mode = on` (reinicio) |
| Unidad | Grupo de online redo log completo | Segmento de WAL (16 MB por defecto) |
| Logs en línea | Grupos circulares multiplexados, tamaño configurable por grupo | Segmentos en `pg_wal`, reciclados tras checkpoint |
| Proceso | ARCn | archiver |
| Destinos | Hasta 31 `LOG_ARCHIVE_DEST_n`, locales o remotos, obligatorios/opcionales | Un `archive_command`/`archive_library` (que puede enviar a varios sitios) |
| Fallo del archivado | Sesiones bloqueadas al no poder reutilizar grupos (ORA-00257) | `pg_wal` crece hasta llenar el disco y detener la instancia |
| Gestión de retención | RMAN, FRA, políticas de borrado | Externa (herramientas, `pg_archivecleanup`) |
| Forzar cambio | `ALTER SYSTEM SWITCH LOGFILE` / `ARCHIVE LOG CURRENT`, `ARCHIVE_LAG_TARGET` | `pg_switch_wal()`, `archive_timeout` |
| Operaciones sin log | NOLOGGING (evitable con FORCE LOGGING) | Tablas `UNLOGGED`; `wal_level = minimal` |

---

## 8. Enfoque profesional DBA

- **Ejecutar en ARCHIVELOG** toda base de datos que requiera recuperación más allá del último backup o backups en caliente.
- **Activar FORCE LOGGING** cuando la recuperabilidad completa sea prioritaria (y siempre con Data Guard).
- **Usar la FRA** como destino principal y dimensionarla con datos reales de generación de redo.
- **Configurar al menos dos copias** de cada archived log (destino adicional o backups duplicados) y respaldarlos con frecuencia.
- **Definir la política de borrado** de archived logs con RMAN; nunca borrar archived logs con el sistema operativo sin respaldarlos.
- **Multiplexar los online redo logs** y dimensionarlos adecuadamente.
- **Supervisar** errores de destinos, espacio de la FRA, grupos sin archivar y operaciones NOLOGGING.
- **Tener un procedimiento** para el bloqueo por archivado (ORA-00257) que libere espacio sin comprometer la recuperabilidad.
- **Tomar un backup completo** inmediatamente después de pasar a ARCHIVELOG.

---

## 9. Consideraciones técnicas

- **El cambio de modo requiere reiniciar** (montar sin abrir).
- **Destinos MANDATORY** que fallan pueden detener la base de datos.
- **Formato de nombres** debe incluir `%t`, `%s` y `%r` en destinos no OMF.
- **Huecos en la secuencia** de archived logs limitan la recuperación al último log anterior al hueco.
- **Operaciones NOLOGGING** sin FORCE LOGGING producen bloques irrecuperables.
- **La FRA llena** no solo afecta a los backups: detiene el archivado y, con él, la base de datos.
- **Multitenant:** el modo de archivado y los archived logs son del CDB.
- **RAC:** cada instancia genera su propio thread de redo; todos los threads deben archivarse y estar disponibles para la recuperación.
- **Coste:** almacenamiento de archived logs, E/S de archivado, backups adicionales.

---

## 10. Resumen conceptual

- **ARCHIVELOG** conserva copia de cada grupo de online redo log lleno como **archived redo log**, creando una historia continua de cambios.
- Es requisito para **backups en caliente**, **recuperación completa**, **PITR**, **Data Guard** y **Flashback Database**.
- Los grupos de redo son **circulares**; un grupo no puede reutilizarse hasta que esté **archivado** y su checkpoint completado.
- **ARCn** archiva en hasta 31 destinos (`LOG_ARCHIVE_DEST_n`), con la **FRA** como destino recomendado.
- Si el archivado falla, la base de datos **se bloquea** (ORA-00257); se resuelve liberando espacio con RMAN, nunca borrando archived logs sin respaldar.
- **FORCE LOGGING** evita bloques irrecuperables por operaciones NOLOGGING.
- RMAN gestiona el respaldo y la eliminación de archived logs con **políticas de borrado**.

---

## 11. Referencias y documentación

- [Oracle Database 19c Administrator's Guide — Managing Archived Redo Log Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-archived-redo-log-files.html)
- [Oracle Database 19c Administrator's Guide — Managing the Redo Log](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-the-redo-log.html)
- [Oracle Database 19c Backup and Recovery User's Guide — Configuring the Fast Recovery Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c Reference — LOG_ARCHIVE_DEST_n](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/LOG_ARCHIVE_DEST_n.html)
- [Oracle Database 19c Reference — V$ARCHIVED_LOG, V$LOG, V$ARCHIVE_DEST_STATUS](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Data Guard Concepts and Administration — Redo Transport Services](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Database 23ai Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/admin/)

# Semana 42 · Día 1 — Backup y recuperación avanzada: Oracle RMAN

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Oracle RMAN (Recovery Manager)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**RMAN** (*Recovery Manager*) es la herramienta de Oracle Database para **respaldar, restaurar y recuperar** bases de datos. Está integrada en el propio servidor: el cliente `rman` envía órdenes y son **procesos de la instancia** los que leen los archivos de datos, construyen los backups, los validan y, cuando es necesario, restauran y recuperan.

RMAN es la herramienta **recomendada y soportada por Oracle** para backup y recuperación físicos, frente a los métodos manuales (*user-managed*) basados en copias del sistema operativo.

### 1.2 Propósito

- Realizar **backups físicos** de la base de datos completa o de partes de ella (tablespaces, datafiles, control file, spfile, archived redo logs).
- Realizar **backups incrementales** que solo copian los bloques modificados.
- **Restaurar y recuperar** desde la base de datos completa hasta bloques individuales.
- **Gestionar** el ciclo de vida de los backups: catálogo, retención, obsolescencia, verificación.
- **Duplicar** bases de datos y crear standbys de Data Guard.
- **Detectar corrupción** de bloques durante el backup y la validación.

### 1.3 Importancia y contexto

En el mundo Oracle, saber RMAN es una competencia básica del DBA. A diferencia de PostgreSQL, donde las herramientas nativas cubren lo esencial y la gestión avanzada (retención, catálogo, paralelismo) suele delegarse en herramientas de terceros, **RMAN integra todo el ciclo de vida** en una única herramienta.

Esta semana estudia RMAN y sus piezas: hoy la arquitectura y el funcionamiento general; después, los formatos (*backup sets* e *image copies*), el modo ARCHIVELOG y el catálogo de recuperación. La semana 43 trata la recuperación.

---

## 2. Fundamentos y conceptos

### 2.1 Archivos de una base de datos Oracle relevantes para el backup

| Archivo | Función | ¿Lo respalda RMAN? |
|---|---|---|
| **Datafiles** | Datos de tablas, índices, undo, etc., organizados en tablespaces | Sí |
| **Control file** | Estructura física de la base de datos, SCN de checkpoint, historial de logs y **repositorio de RMAN** | Sí |
| **Server parameter file (spfile)** | Parámetros de inicialización | Sí |
| **Online redo logs** | Registro de cambios en curso | **No** (no se respaldan; se protegen multiplexándolos) |
| **Archived redo logs** | Copias de los redo logs llenos (modo ARCHIVELOG) | Sí |
| **Tempfiles** | Tablespaces temporales | No (se recrean) |
| **Password file, `sqlnet.ora`, `tnsnames.ora`, wallet** | Configuración y seguridad | No: se respaldan aparte |

### 2.2 SCN

El **SCN** (*System Change Number*) es el reloj lógico de Oracle: un número que aumenta con cada commit y que marca la versión de la base de datos. Cada datafile registra en su cabecera el **SCN de checkpoint**. La recuperación consiste en aplicar redo hasta que todos los datafiles alcancen un SCN coherente. Es el equivalente funcional del LSN de PostgreSQL.

### 2.3 Tipos de backup

| Dimensión | Tipos | Descripción |
|---|---|---|
| **Alcance** | *Whole* / parcial | Toda la base de datos (datafiles + control file) o solo algunos tablespaces/datafiles |
| **Contenido** | *Full* / incremental | Todos los bloques usados, o solo los bloques cambiados |
| **Consistencia** | Consistente / inconsistente | Tomado con la base de datos **montada tras un cierre limpio** (todos los datafiles con el mismo SCN) o con la base de datos **abierta** (requiere redo para hacerse consistente) |
| **Formato** | *Backup set* / *image copy* | Formato propietario de RMAN o copia exacta del archivo (días 2 y 3) |

**Regla fundamental:** una base de datos en modo **NOARCHIVELOG** solo puede respaldarse de forma **consistente** (cerrada y montada). Los backups en caliente (base de datos abierta) requieren modo **ARCHIVELOG** (día 4).

### 2.4 Incrementales: niveles 0 y 1

- **Nivel 0:** copia todos los bloques usados; es la **base** de una estrategia incremental. Equivale en contenido a un full, pero puede servir de base para incrementales.
- **Nivel 1 diferencial** (por defecto): bloques cambiados desde el **último incremental de nivel 0 o 1**.
- **Nivel 1 acumulativo** (`CUMULATIVE`): bloques cambiados desde el **último nivel 0**.

```text
Domingo   Lunes   Martes   Miércoles   Jueves
  L0       L1d     L1d       L1d        L1d       Diferencial: cada uno, cambios desde el anterior
  L0       L1c     L1c       L1c        L1c       Acumulativo: cada uno, cambios desde el domingo
```

Los acumulativos ocupan más pero la restauración aplica menos backups. Un **backup full** (no incremental) **no puede** servir de base para incrementales.

### 2.5 Repositorio de RMAN

RMAN registra todo lo que hace (backups, copias, archived logs, su ubicación, estado y SCN) en su **repositorio**, que reside:

- **Siempre** en el **control file** de la base de datos objetivo. Los registros reutilizables se conservan al menos `CONTROL_FILE_RECORD_KEEP_TIME` días (por defecto **7**).
- **Opcionalmente** en un **catálogo de recuperación** (*recovery catalog*): un esquema en otra base de datos (día 5).

RMAN decide qué restaurar **consultando el repositorio**: un backup que no está registrado no es "visible" para RMAN, aunque exista en disco (puede registrarse con `CATALOG`).

---

## 3. Arquitectura y componentes

### 3.1 Visión general

```text
                ┌─────────────────────┐
                │ Cliente RMAN (rman) │
                └──────────┬──────────┘
        TARGET             │             CATALOG (opcional)        AUXILIARY (duplicación)
   ┌───────────────────────┼─────────────────────────┐
   ▼                       │                         ▼
┌──────────────────────────────────┐        ┌──────────────────────────┐
│ Base de datos objetivo (target)  │        │ Base de datos del        │
│  Sesión por defecto (PL/SQL)     │        │ catálogo de recuperación │
│  Canales = sesiones de servidor  │        └──────────────────────────┘
│   ORA_DISK_1, ORA_DISK_2, ...    │
│  Control file (repositorio)      │
└───────┬───────────────┬──────────┘
        ▼               ▼
  ┌──────────┐   ┌────────────────────────────┐
  │ Disco /  │   │ SBT: Media Management      │
  │ FRA      │   │ Library → cinta, appliance,│
  └──────────┘   │ nube                        │
                 └────────────────────────────┘
```

### 3.2 Componentes

| Componente | Función |
|---|---|
| **Cliente RMAN** | Ejecutable `rman` que interpreta comandos y los traduce en llamadas PL/SQL al servidor |
| **Base de datos objetivo** (*target*) | La base de datos que se respalda o recupera |
| **Sesión por defecto** | Sesión de servidor que ejecuta los paquetes internos de RMAN (`DBMS_RCVMAN`, `DBMS_BACKUP_RESTORE`) para consultar el repositorio y coordinar |
| **Canales** (*channels*) | Sesiones de servidor que realizan la E/S hacia un dispositivo. Cada canal lee datafiles y escribe backups. Más canales = más **paralelismo** |
| **Tipo de dispositivo** | `DISK` o `SBT` (*System Backup to Tape*, a través de una biblioteca de gestión de medios) |
| **Media Management Library (MML)** | Biblioteca de un proveedor (software de backup, appliances, nube) que implementa la interfaz SBT |
| **Fast Recovery Area (FRA)** | Ubicación de disco gestionada por Oracle para backups, archived logs, flashback logs y autobackups |
| **Repositorio** | Control file (+ catálogo opcional) |
| **Catálogo de recuperación** | Base de datos/esquema con el historial de RMAN de uno o varios objetivos |
| **Base de datos auxiliar** | Destino de una duplicación o de ciertas recuperaciones (TSPITR, `RECOVER TABLE`) |

### 3.3 Privilegios de conexión

- **`SYSBACKUP`** (12c+): privilegio administrativo específico para backup y recuperación, siguiendo el principio de mínimo privilegio. Es el recomendado.
- **`SYSDBA`**: también permite usar RMAN.
- En **multitenant**, conectando al `CDB$ROOT` se respalda el CDB completo o PDBs concretas; conectando directamente a una PDB, se respalda solo esa PDB (con limitaciones en las operaciones disponibles).

### 3.4 Fast Recovery Area

| Parámetro | Función |
|---|---|
| `DB_RECOVERY_FILE_DEST` | Ubicación (directorio o grupo de discos ASM, p. ej. `+FRA`) |
| `DB_RECOVERY_FILE_DEST_SIZE` | Cuota máxima de espacio |

La FRA almacena: backups RMAN, image copies, archived redo logs, autobackups de control file, flashback logs, copias multiplexadas de control file y redo logs. Oracle **elimina automáticamente** archivos **obsoletos** o ya respaldados según la política cuando necesita espacio. Si la FRA se llena con archivos que no se pueden eliminar, el archivado se detiene y la base de datos queda bloqueada (día 4).

### 3.5 Configuración persistente

RMAN guarda configuraciones por defecto en el control file (y en el catálogo) con `CONFIGURE`; se consultan con `SHOW ALL`.

| Configuración | Ejemplo | Función |
|---|---|---|
| Política de retención | `CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 14 DAYS;` | Qué backups se consideran necesarios; el resto son **obsoletos** |
| Autobackup del control file | `CONFIGURE CONTROLFILE AUTOBACKUP ON;` | Tras cada backup y cambio estructural, respalda automáticamente control file y spfile (activado por defecto desde 12.2) |
| Paralelismo y tipo | `CONFIGURE DEVICE TYPE DISK PARALLELISM 4 BACKUP TYPE TO COMPRESSED BACKUPSET;` | Canales automáticos y formato por defecto |
| Formato de nombres | `CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT '/backup/%d_%U';` | Ubicación y nombre de los backups |
| Optimización | `CONFIGURE BACKUP OPTIMIZATION ON;` | Omitir archivos idénticos ya respaldados (archived logs, tablespaces read-only) |
| Borrado de archived logs | `CONFIGURE ARCHIVELOG DELETION POLICY TO BACKED UP 2 TIMES TO DEVICE TYPE SBT;` | Cuándo pueden borrarse |
| Compresión | `CONFIGURE COMPRESSION ALGORITHM 'MEDIUM';` | Algoritmo de compresión |
| Cifrado | `CONFIGURE ENCRYPTION FOR DATABASE ON;` | Backups cifrados |

### 3.6 Retención y obsolescencia

| Política | Significado |
|---|---|
| `REDUNDANCY n` (por defecto `1`) | Conservar las n copias más recientes de cada datafile |
| `RECOVERY WINDOW OF n DAYS` | Conservar lo necesario para recuperar a **cualquier instante** de los últimos n días |
| `NONE` | Sin política: nada se considera obsoleto |

- **Obsoleto** (*obsolete*): ya no es necesario según la política. `REPORT OBSOLETE` / `DELETE OBSOLETE`.
- **Caducado** (*expired*): registrado en el repositorio pero **no encontrado** al verificarlo con `CROSSCHECK`. `DELETE EXPIRED` elimina su registro.

---

## 4. Funcionamiento interno

### 4.1 Qué ocurre en un `BACKUP DATABASE`

1. El cliente compila el comando y consulta el repositorio y la configuración.
2. **Asigna canales** (automáticos según `CONFIGURE`, o manuales en un bloque `RUN`).
3. **Reparte los archivos** entre los canales (balanceando por tamaño).
4. Cada canal **lee** los datafiles mediante buffers de entrada en memoria (PGA, o SGA/large pool con E/S de esclavos), **comprueba cada bloque** (estructura física y, opcionalmente, lógica), **descarta** los bloques nunca usados o no usados (en backup sets) y **escribe** en buffers de salida hacia el dispositivo.
5. Al terminar los datafiles, si `CONTROLFILE AUTOBACKUP` está activo, respalda control file y spfile.
6. Registra cada backup en el **control file** (y en el catálogo, al resincronizar).

Con la base de datos abierta, los bloques pueden cambiar durante la lectura. RMAN **no necesita** poner los tablespaces en modo backup (`BEGIN BACKUP`): detecta y relee bloques fraccionados (*fractured blocks*) porque lee los bloques a través de la caché de E/S de Oracle y conoce su estructura. El backup resultante es **inconsistente** y se hace consistente al recuperar con redo.

### 4.2 Detección de corrupción

- Por defecto, RMAN comprueba la **corrupción física** (cabecera, checksum, estructura) de cada bloque leído y **falla** si encuentra un bloque corrupto (salvo que se tolere con `SET MAXCORRUPT`).
- Con **`CHECK LOGICAL`**, comprueba además la **coherencia lógica** (filas, índices dentro del bloque).
- Los bloques corruptos detectados se registran en **`V$DATABASE_BLOCK_CORRUPTION`**.
- **`VALIDATE`** (o `BACKUP VALIDATE`) lee y comprueba los archivos **sin generar backup**: sirve para verificar la base de datos o los backups (`RESTORE ... VALIDATE`).

### 4.3 Block Change Tracking

Sin ayuda, un incremental de nivel 1 debe **leer todos los bloques** de los datafiles para comparar su SCN con el del backup anterior: el tiempo de lectura es similar al de un nivel 0, aunque se escriba poco.

Con **Block Change Tracking** (BCT, Enterprise Edition), el proceso **CTWR** registra en un **archivo de seguimiento** qué bloques cambian, y los incrementales leen **solo esos bloques**:

```sql
ALTER DATABASE ENABLE BLOCK CHANGE TRACKING USING FILE '+DATA/ORCL/bct.f';
SELECT status, filename, bytes FROM v$block_change_tracking;
```

Reduce drásticamente la duración de los incrementales en bases de datos grandes con pocos cambios.

### 4.4 Restauración y recuperación (visión general)

- **`RESTORE`**: reconstruye archivos desde backups (copiando image copies o extrayendo de backup sets). RMAN elige automáticamente el backup más adecuado según el repositorio.
- **`RECOVER`**: aplica **incrementales** (si existen) y después **redo** (archived + online) para llevar los archivos a un SCN consistente.
- RMAN prefiere aplicar incrementales antes que redo porque es más rápido.

```text
RESTORE DATABASE   → datafiles desde el nivel 0
RECOVER DATABASE   → aplica L1 (lunes, martes...) + archived logs + online redo
ALTER DATABASE OPEN
```

Se detalla en la semana 43.

---

## 5. Conceptos técnicos importantes

### 5.1 Comandos principales

| Comando | Función |
|---|---|
| `BACKUP` | Crea backups (database, tablespace, datafile, archivelog, controlfile, spfile, backupset, copy) |
| `RESTORE` | Restaura archivos desde backups |
| `RECOVER` | Aplica incrementales y redo |
| `LIST` | Muestra backups y copias registrados |
| `REPORT` | Análisis: `NEED BACKUP`, `OBSOLETE`, `SCHEMA`, `UNRECOVERABLE` |
| `CROSSCHECK` | Comprueba que los backups registrados existen en el dispositivo |
| `DELETE` | Elimina backups (`OBSOLETE`, `EXPIRED`, por clave o etiqueta) |
| `CATALOG` | Registra en el repositorio archivos creados fuera de RMAN o no registrados |
| `VALIDATE` | Comprueba archivos o backups sin crearlos/restaurarlos |
| `CONFIGURE` / `SHOW` | Configuración persistente |
| `RUN { ... }` | Bloque de comandos con canales y opciones específicos |
| `DUPLICATE` | Clona la base de datos o crea un standby |
| `SWITCH` | Usa image copies como datafiles (día 3) |
| `SET` | Opciones de sesión o de bloque (`SET UNTIL`, `SET NEWNAME`, `SET DBID`) |

Desde 12c, RMAN acepta **sentencias SQL directamente** (por ejemplo, `SELECT` o `ALTER SYSTEM`), sin necesidad del antiguo prefijo `SQL '...'`.

### 5.2 Canales automáticos y manuales

- **Automáticos:** definidos con `CONFIGURE DEVICE TYPE ... PARALLELISM n` y `CONFIGURE CHANNEL`; RMAN los asigna en cada comando.
- **Manuales:** dentro de un bloque `RUN`, con `ALLOCATE CHANNEL`, para necesidades puntuales (otra ubicación, otro dispositivo, parámetros de MML).

El paralelismo con varios canales está disponible en **Enterprise Edition**; en Standard Edition, RMAN usa un único canal.

### 5.3 Etiquetas (tags) y claves

- Cada backup recibe una **etiqueta** (`TAG`), por defecto `TAGyyyymmddThhmmss`; se pueden asignar etiquetas significativas (`TAG 'L0_SEMANAL'`) y usarlas en `RESTORE ... FROM TAG` o `DELETE ... TAG`.
- Cada backup set, pieza o copia tiene una **clave** (*key*) numérica en el repositorio.

### 5.4 Compresión y cifrado

| Característica | Detalle | Licencia |
|---|---|---|
| Compresión `BASIC` | Buena tasa, alto uso de CPU | Incluida |
| Compresión `LOW`, `MEDIUM`, `HIGH` | Diferentes equilibrios velocidad/tasa (`MEDIUM` suele ser el recomendado) | **Advanced Compression Option** |
| Cifrado de backups | Transparente (wallet/keystore), por contraseña o dual | Para backups en disco, **Advanced Security Option** (con excepciones, como backups a Oracle Cloud) |

Las condiciones de licencia deben verificarse en el *Database Licensing Information User Manual* de la versión en uso.

### 5.5 Supervisión

| Vista | Información |
|---|---|
| `V$RMAN_BACKUP_JOB_DETAILS` | Resumen por trabajo: estado, duración, tamaños de entrada/salida, tasa de compresión |
| `V$RMAN_STATUS`, `V$RMAN_OUTPUT` | Estado y salida de las operaciones |
| `V$SESSION_LONGOPS` | Progreso de operaciones en curso |
| `V$BACKUP_SET`, `V$BACKUP_PIECE`, `V$BACKUP_DATAFILE` | Detalle de backup sets |
| `V$DATAFILE_COPY` | Image copies |
| `V$BACKUP_CORRUPTION`, `V$COPY_CORRUPTION`, `V$DATABASE_BLOCK_CORRUPTION` | Corrupción detectada |
| `V$RECOVERY_FILE_DEST`, `V$RECOVERY_AREA_USAGE` | Uso de la FRA |

---

## 6. Ejemplos ilustrativos

### 6.1 Conexión

```bash
rman target '"/ as sysbackup"'
# o con catálogo:
rman target sys_bkp@ORCL catalog rco@CATDB
```

**Qué representa:** conexión a la base de datos objetivo con el privilegio `SYSBACKUP` mediante autenticación del sistema operativo; o conexión con un usuario de red y, además, a un catálogo de recuperación.

### 6.2 Configuración típica

```text
RMAN> CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 14 DAYS;
RMAN> CONFIGURE CONTROLFILE AUTOBACKUP ON;
RMAN> CONFIGURE DEVICE TYPE DISK PARALLELISM 4 BACKUP TYPE TO COMPRESSED BACKUPSET;
RMAN> CONFIGURE BACKUP OPTIMIZATION ON;
RMAN> CONFIGURE ARCHIVELOG DELETION POLICY TO BACKED UP 1 TIMES TO DISK;
RMAN> SHOW ALL;
```

```text
RMAN configuration parameters for database with db_unique_name ORCL are:
CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 14 DAYS;
CONFIGURE BACKUP OPTIMIZATION ON;
CONFIGURE DEFAULT DEVICE TYPE TO DISK; # default
CONFIGURE CONTROLFILE AUTOBACKUP ON;
CONFIGURE DEVICE TYPE DISK PARALLELISM 4 BACKUP TYPE TO COMPRESSED BACKUPSET;
CONFIGURE ARCHIVELOG DELETION POLICY TO BACKED UP 1 TIMES TO DISK;
...
```

**Qué representa:** una configuración persistente: cualquier `BACKUP` posterior usará cuatro canales, backup sets comprimidos, la retención de 14 días y el autobackup de control file. Las líneas con `# default` indican valores no modificados.

### 6.3 Estrategia incremental semanal

```text
# Domingo: nivel 0 + archived logs
RMAN> BACKUP INCREMENTAL LEVEL 0 DATABASE TAG 'L0_SEMANAL' PLUS ARCHIVELOG;

# Lunes a sábado: nivel 1 diferencial + archived logs
RMAN> BACKUP INCREMENTAL LEVEL 1 DATABASE TAG 'L1_DIARIO' PLUS ARCHIVELOG;

# Limpieza según la política de retención
RMAN> DELETE NOPROMPT OBSOLETE;
```

**Qué representa:** `PLUS ARCHIVELOG` hace que RMAN fuerce un cambio de log, respalde los archived logs pendientes, haga el backup de la base de datos, vuelva a forzar un cambio de log y respalde los archived logs generados durante el backup. Así el backup incluye el redo necesario para hacerse consistente.

### 6.4 Bloque `RUN` con canales manuales

```text
RUN {
  ALLOCATE CHANNEL c1 DEVICE TYPE DISK FORMAT '/backup2/%d_%T_%U';
  ALLOCATE CHANNEL c2 DEVICE TYPE DISK FORMAT '/backup3/%d_%T_%U';
  BACKUP AS COMPRESSED BACKUPSET TABLESPACE users, ventas TAG 'PRE_CAMBIO';
  RELEASE CHANNEL c1;
  RELEASE CHANNEL c2;
}
```

**Qué representa:** un backup puntual de dos tablespaces repartido en dos ubicaciones, sin alterar la configuración persistente.

### 6.5 Verificación y mantenimiento del repositorio

```text
RMAN> CROSSCHECK BACKUP;
RMAN> CROSSCHECK ARCHIVELOG ALL;
RMAN> DELETE NOPROMPT EXPIRED BACKUP;
RMAN> REPORT NEED BACKUP;
RMAN> REPORT OBSOLETE;
RMAN> RESTORE DATABASE VALIDATE;
RMAN> BACKUP VALIDATE CHECK LOGICAL DATABASE ARCHIVELOG ALL;
```

**Qué representa:** comprobar que los backups registrados existen (`CROSSCHECK`), limpiar registros de backups desaparecidos, detectar archivos sin backup suficiente según la política, comprobar que la base de datos **podría restaurarse** con los backups disponibles (leyéndolos sin escribir nada) y validar los archivos actuales en busca de corrupción física y lógica.

### 6.6 Informe de trabajos de backup

```sql
SELECT session_key, input_type, status,
       TO_CHAR(start_time, 'YYYY-MM-DD HH24:MI') AS inicio,
       ROUND(elapsed_seconds / 60)               AS minutos,
       input_bytes_display, output_bytes_display,
       ROUND(compression_ratio, 1)              AS ratio
FROM   v$rman_backup_job_details
WHERE  start_time > SYSDATE - 7
ORDER  BY start_time;
```

```text
SESSION_KEY INPUT_TYPE    STATUS     INICIO           MINUTOS INPUT_BYTES OUTPUT_BYTES RATIO
----------- ------------- ---------- ---------------- ------- ----------- ------------ -----
       1201 DB INCR       COMPLETED  2026-12-13 01:00     142    1.82T       412.50G     4.5
       1214 DB INCR       COMPLETED  2026-12-14 01:00      18   96.40G        21.30G     4.5
       1227 ARCHIVELOG    COMPLETED  2026-12-14 07:00       3   12.10G         3.05G     4.0
       1240 DB INCR       FAILED     2026-12-15 01:00       6    8.20G         1.90G     4.3
```

**Interpretación:** el nivel 0 del domingo tardó 142 minutos; los incrementales tardan 18 (posiblemente con BCT); el del 15 **falló** y debe investigarse en `V$RMAN_OUTPUT` o en el log del trabajo.

### 6.7 Uso de la FRA

```sql
SELECT file_type, percent_space_used, percent_space_reclaimable, number_of_files
FROM   v$recovery_area_usage;
```

**Qué representa:** qué tipos de archivo ocupan la FRA y qué porcentaje es **recuperable** (obsoleto o ya respaldado según la política). Si el espacio usado se acerca al 100 % y el recuperable es bajo, el archivado puede detenerse.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle RMAN | PostgreSQL |
|---|---|---|
| Herramienta | Integrada, con repositorio y gestión del ciclo de vida | `pg_basebackup` + archivado de WAL; gestión avanzada con herramientas de terceros |
| Ejecución | Procesos del servidor (canales) | Walsender envía archivos a un cliente |
| Granularidad | Base de datos, tablespace, datafile, bloque | Clúster completo |
| Incrementales | Nivel 0/1, diferencial y acumulativo, BCT | Nativos desde PG 17 (resúmenes de WAL) |
| Retención y obsolescencia | Nativa (`RETENTION POLICY`, `DELETE OBSOLETE`) | Externa |
| Detección de corrupción | Física y lógica durante backup y validación | Checksums de página en `pg_basebackup`; `amcheck` aparte |
| Catálogo | Control file + recovery catalog | Manifiesto por backup; sin catálogo nativo |
| Paralelismo | Canales (EE) | `pg_basebackup` monohilo |

---

## 8. Enfoque profesional DBA

- **Usar RMAN** como método estándar de backup físico; evitar métodos manuales salvo casos justificados (por ejemplo, snapshots de almacenamiento integrados con `BEGIN BACKUP`).
- **Diseñar la estrategia** a partir de RPO/RTO: nivel 0 periódico, incrementales, archived logs frecuentes, retención como `RECOVERY WINDOW`.
- **Activar el autobackup** de control file y spfile; sin ellos, recuperar tras perder todos los control files es mucho más difícil.
- **Usar `SYSBACKUP`** y cuentas dedicadas; proteger credenciales y wallets.
- **Configurar BCT** (EE) en bases de datos grandes.
- **Supervisar** cada trabajo (`V$RMAN_BACKUP_JOB_DETAILS`), el espacio de la FRA y los fallos.
- **Mantener el repositorio limpio:** `CROSSCHECK`, `DELETE EXPIRED`, `DELETE OBSOLETE`.
- **Validar** periódicamente con `RESTORE ... VALIDATE` y `BACKUP VALIDATE CHECK LOGICAL`, y realizar **restauraciones de prueba** completas.
- **Respaldar lo que RMAN no cubre:** password file, configuración de red, wallets/keystores (sin la clave, los backups cifrados son inservibles), scripts.
- **Conocer las implicaciones de licencia** de paralelismo, BCT, compresión avanzada y cifrado.

---

## 9. Consideraciones técnicas

- **NOARCHIVELOG** solo permite backups consistentes con la base de datos montada y recuperación al momento del backup.
- **`CONTROL_FILE_RECORD_KEEP_TIME`** debe ser mayor que la ventana de retención si no se usa catálogo; si no, registros antiguos pueden sobrescribirse y RMAN "olvidar" backups existentes.
- **Online redo logs** no se respaldan: deben multiplexarse en discos distintos.
- **Un full no sirve como base** de incrementales; usar nivel 0.
- **`DELETE OBSOLETE`** elimina archivos físicamente; verificar la política antes.
- **FRA llena** puede detener la base de datos al bloquear el archivado.
- **Tempfiles** se recrean automáticamente al abrir tras una recuperación; no se respaldan.
- **Diferencias SE/EE**: paralelismo y BCT requieren Enterprise Edition.
- **Compatibilidad de versiones**: el cliente RMAN debe ser compatible con la versión de la base de datos objetivo (normalmente, de la misma versión).

---

## 10. Resumen conceptual

- **RMAN** es la herramienta integrada de Oracle para backup, restauración, recuperación y gestión de backups.
- Arquitectura: **cliente**, **base de datos objetivo**, **canales** (sesiones de servidor que hacen la E/S), dispositivos **DISK/SBT**, **FRA** y **repositorio** (control file + catálogo opcional).
- Respalda datafiles, control file, spfile y archived logs; **no** respalda online redo logs.
- Tipos: whole/parcial, full/incremental (**nivel 0**, **nivel 1 diferencial o acumulativo**), consistente/inconsistente, backup set/image copy.
- Los backups en caliente requieren **ARCHIVELOG**.
- **Configuración persistente** (`CONFIGURE`): retención, autobackup, paralelismo, formato, optimización, compresión, cifrado.
- Detecta **corrupción física y lógica**; `VALIDATE` y `RESTORE ... VALIDATE` verifican sin escribir.
- **BCT** acelera los incrementales; varias funciones dependen de la **edición y opciones** licenciadas.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c Backup and Recovery Reference (sintaxis RMAN)](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- Capítulos recomendados de la guía: *Getting Started with RMAN*, *RMAN Architecture*, *Configuring the RMAN Environment*, *Backing Up the Database*.
- [Oracle Database 19c Reference — V$RMAN_BACKUP_JOB_DETAILS](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-RMAN_BACKUP_JOB_DETAILS.html)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

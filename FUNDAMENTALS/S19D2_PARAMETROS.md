# Parámetros de inicialización de Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** se estudian los **parámetros de inicialización** de Oracle Database como sistema de configuración: su **clasificación** (básicos, derivados, dependientes del sistema operativo, ocultos, obsoletos y desaconsejados); los **valores por defecto** y derivados; la diferencia entre parámetros **estáticos** y **dinámicos** (modificables por el sistema de forma inmediata o diferida, por la sesión, por instancia en RAC, por PDB); la sentencia **`ALTER SYSTEM`** con sus cláusulas `SCOPE` (`MEMORY`, `SPFILE`, `BOTH`), `DEFERRED`, `SID` y `COMMENT`; `ALTER SESSION`; las **vistas** de parámetros (`V$PARAMETER`, `V$SYSTEM_PARAMETER`, `V$SPPARAMETER`, `V$PARAMETER_VALID_VALUES`...); los **parámetros por PDB** y por instancia en **RAC**; los grupos de parámetros importantes por área (identidad, memoria, procesos, archivos, *redo* y archivado, *undo*, optimizador, seguridad, diagnóstico, compatibilidad); el parámetro **`COMPATIBLE`** y su irreversibilidad; los **parámetros ocultos** y su uso solo bajo indicación de Soporte; y la **gestión de cambios** de configuración. El archivo donde se guardan (SPFILE y PFILE) se estudia en [S19D3](S19D3_SPFILE_PFILE.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Los **parámetros de inicialización** determinan cómo se configura y comporta una instancia de Oracle: cuánta memoria usa, cuántos procesos admite, dónde están los archivos de control y el área de recuperación, cómo se archiva el *redo*, cómo se comporta el optimizador, qué se audita y cuánta información de diagnóstico se genera. Oracle Database 19c tiene varios cientos de parámetros documentados (y miles de parámetros **ocultos** internos).

El sistema de parámetros de Oracle se diferencia del de PostgreSQL ([S15D1](S15D1_POSTGRESQL_CONF.md)) en aspectos importantes:

- Los parámetros se guardan en un archivo **binario** (SPFILE) que se modifica con `ALTER SYSTEM`, no editando texto.
- Cada cambio indica su **alcance**: solo en memoria, solo en el archivo o en ambos.
- Muchos parámetros se pueden fijar **por PDB** y, en RAC, **por instancia**.
- Algunos parámetros (como `COMPATIBLE`) tienen efectos **irreversibles**.

El DBA debe saber consultar los valores efectivos, distinguir lo que se puede cambiar en caliente de lo que exige reiniciar, aplicar los cambios con el alcance correcto y documentarlos.

---

## 2. Fundamentos y conceptos

### 2.1. Clasificación

| Categoría | Descripción | Ejemplos |
| --- | --- | --- |
| **Básicos** | Unos 30 parámetros que Oracle recomienda revisar en toda base | `DB_NAME`, `DB_DOMAIN`, `CONTROL_FILES`, `DB_BLOCK_SIZE`, `SGA_TARGET`, `PGA_AGGREGATE_TARGET`, `PROCESSES`, `COMPATIBLE`, `DB_RECOVERY_FILE_DEST`, `LOG_ARCHIVE_DEST_n`, `UNDO_TABLESPACE`, `REMOTE_LOGIN_PASSWORDFILE`, `OPEN_CURSORS`, `NLS_LANGUAGE`, `NLS_TERRITORY`, `CLUSTER_DATABASE`, `DB_UNIQUE_NAME`... |
| **Derivados** | Su valor por defecto se calcula a partir de otros | `SESSIONS` (de `PROCESSES`), `TRANSACTIONS` (de `SESSIONS`), `PGA_AGGREGATE_LIMIT`, `DB_FILE_MULTIBLOCK_READ_COUNT` |
| **Dependientes del SO** | Su valor válido o por defecto depende de la plataforma | `DB_WRITER_PROCESSES`, `FILESYSTEMIO_OPTIONS` |
| **Variables** | Ajustables por el DBA según la carga | Memoria, cursores, optimizador |
| **Ocultos** (*underscore*) | Empiezan por `_`; internos, no documentados | `_optimizer_...`, `_allow_resetlogs_corruption` |
| **Obsoletos** / **desaconsejados** (*deprecated*) | Ya no tienen efecto o se eliminarán | Se listan en `V$OBSOLETE_PARAMETER`; el registro de alertas avisa al arrancar |

### 2.2. Parámetros estáticos y dinámicos

| Tipo | Cambio | Columna en `V$PARAMETER` |
| --- | --- | --- |
| **Estático** | Solo en el SPFILE; se aplica al **reiniciar** | `ISSYS_MODIFIABLE = FALSE` |
| **Dinámico inmediato** | Con `ALTER SYSTEM` se aplica **de inmediato** a todas las sesiones | `ISSYS_MODIFIABLE = IMMEDIATE` |
| **Dinámico diferido** | Con `ALTER SYSTEM ... DEFERRED` se aplica a las **sesiones nuevas** | `ISSYS_MODIFIABLE = DEFERRED` |
| **Modificable por sesión** | `ALTER SESSION SET ...` | `ISSES_MODIFIABLE = TRUE` |
| **Modificable por instancia** (RAC) | Valores distintos por instancia | `ISINSTANCE_MODIFIABLE = TRUE` |
| **Modificable por PDB** | Valores propios en cada PDB | `ISPDB_MODIFIABLE = TRUE` |

### 2.3. `ALTER SYSTEM`

```sql
ALTER SYSTEM SET parametro = valor
    [COMMENT = 'texto']
    [DEFERRED]
    [SCOPE = MEMORY | SPFILE | BOTH]
    [SID = 'instancia' | '*'];

ALTER SYSTEM RESET parametro [SCOPE = SPFILE | ...] [SID = ...];
```

| Cláusula | Efecto |
| --- | --- |
| **`SCOPE = MEMORY`** | Solo en la instancia en ejecución; se pierde al reiniciar (útil para pruebas) |
| **`SCOPE = SPFILE`** | Solo en el SPFILE; se aplica en el siguiente arranque (**única opción** para los parámetros estáticos) |
| **`SCOPE = BOTH`** (por defecto si la instancia arrancó con SPFILE) | En memoria y en el SPFILE |
| `DEFERRED` | Para parámetros diferidos: afecta a las sesiones nuevas |
| `SID = '*'` / `SID = 'ERP1'` | En RAC: todas las instancias o una concreta |
| `COMMENT` | Comentario guardado en el SPFILE junto al valor (por ejemplo, número de cambio y motivo) |
| `ALTER SYSTEM RESET` | Elimina el valor del SPFILE: el parámetro vuelve a su valor por defecto en el siguiente arranque |

Si la instancia arrancó con un **PFILE**, `SCOPE = SPFILE` o `BOTH` no son posibles (no hay SPFILE que modificar) ([S19D3](S19D3_SPFILE_PFILE.md)).

### 2.4. `ALTER SESSION`

Los parámetros modificables por sesión (y otros atributos de la sesión) se cambian con `ALTER SESSION SET`:

| Uso | Ejemplo |
| --- | --- |
| Optimizador para una sesión | `ALTER SESSION SET optimizer_mode = FIRST_ROWS_10` |
| Formato de fechas | `ALTER SESSION SET nls_date_format = 'YYYY-MM-DD HH24:MI:SS'` |
| Esquema por defecto | `ALTER SESSION SET current_schema = VENTAS` |
| Diagnóstico | `ALTER SESSION SET statistics_level = ALL`, `ALTER SESSION SET tracefile_identifier = 'caso42'` |
| Contenedor | `ALTER SESSION SET CONTAINER = ventaspdb` ([S18D5](S18D5_CDB_PDB.md)) |
| Tiempos de bloqueo de DDL | `ALTER SESSION SET ddl_lock_timeout = 30` ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |

Los disparadores de inicio de sesión (`AFTER LOGON`) pueden fijar parámetros de sesión para ciertos usuarios ([S8D5](S8D5_TRIGGERS_EXCEPCIONES.md)), con cuidado de no impedir el acceso si fallan.

### 2.5. Parámetros por PDB y por instancia

| Ámbito | Funcionamiento |
| --- | --- |
| **PDB** | Desde la PDB, `ALTER SYSTEM SET ... SCOPE = BOTH` guarda el valor en el diccionario de la CDB para esa PDB (no en el SPFILE); los parámetros no fijados se heredan de la raíz; viajan con la PDB ([S18D5](S18D5_CDB_PDB.md), sección 2.7) |
| **Instancia (RAC)** | Entradas `ERP1.parametro=valor` en el SPFILE compartido para valores específicos; `*.parametro=valor` para todas; algunos parámetros deben ser iguales en todas las instancias y otros, distintos (`INSTANCE_NUMBER`, `THREAD`, `UNDO_TABLESPACE`) |

### 2.6. `COMPATIBLE`

| Aspecto | Detalle |
| --- | --- |
| Función | Determina qué **formatos y funcionalidades** puede usar la base en sus archivos (bloques, *redo*, diccionario) |
| Aumentarlo | Habilita funcionalidades de la versión; Oracle escribe estructuras con el nuevo formato |
| **Disminuirlo** | **No es posible** una vez aumentado (salvo restaurando una copia anterior o con *flashback* a un punto de restauración previo) |
| Práctica | Tras una actualización de versión, mantener el valor anterior durante un periodo (para poder volver a la versión anterior) y aumentarlo después, de forma planificada |
| Data Guard | La *standby* debe tener un valor igual o superior al del primario |

### 2.7. Parámetros ocultos

| Regla | Motivo |
| --- | --- |
| Solo se cambian por **indicación de Oracle Support** (o en una nota documentada para un problema concreto) | Su efecto no está documentado y puede ser grave (corrupción, comportamientos imprevistos) |
| Algunos se usan en procedimientos de **recuperación de emergencia** (por ejemplo, abrir una base corrupta) | Con la base en un estado irregular, como último recurso |
| Se documenta su uso y se eliminan cuando ya no son necesarios | Evitar que permanezcan tras actualizaciones |
| Se consultan en `X$KSPPI`/`X$KSPPCV` (como `SYS`) | No aparecen en `V$PARAMETER` salvo que se hayan fijado |

---

## 3. Arquitectura y componentes

### 3.1. Vistas de parámetros

| Vista | Contenido |
| --- | --- |
| **`V$PARAMETER`** | Valores **en vigor en la sesión actual** (incluidos los cambios de `ALTER SESSION`), con `ISDEFAULT`, `ISMODIFIED`, `ISADJUSTED`, `ISSYS_MODIFIABLE`, `ISSES_MODIFIABLE`, `ISPDB_MODIFIABLE`, `ISDEPRECATED`, `DESCRIPTION`, `UPDATE_COMMENT` |
| **`V$SYSTEM_PARAMETER`** | Valores en vigor **en la instancia** (los que verán las sesiones nuevas) |
| `V$PARAMETER2`, `V$SYSTEM_PARAMETER2` | Igual, con una fila por cada valor de los parámetros de varios valores (como `CONTROL_FILES`) |
| **`V$SPPARAMETER`** | Contenido del **SPFILE** (incluidos los valores que aún no están en memoria); `ISSPECIFIED` indica si está fijado |
| `V$PARAMETER_VALID_VALUES` | Valores admitidos de los parámetros enumerados |
| `V$OBSOLETE_PARAMETER` | Parámetros obsoletos y si están fijados |
| `DBA_HIST_PARAMETER` | Historial en AWR (con licencia) |
| `SHOW PARAMETER texto` / `SHOW SPPARAMETER texto` | Comandos de SQL*Plus ([S19D1](S19D1_SQLPLUS.md)) |

### 3.2. Registro de los cambios

| Fuente | Información |
| --- | --- |
| **Registro de alertas** | Cada `ALTER SYSTEM SET` queda registrado con la hora y el valor; al arrancar, se listan **todos los parámetros con valor distinto del predeterminado** ([S19D5](S19D5_ALERT_LOG.md)) |
| `UPDATE_COMMENT` | Comentario asociado al valor (cláusula `COMMENT`) |
| Auditoría unificada | Políticas que auditan `ALTER SYSTEM` |
| AWR | Valores por instantánea (con licencia) |

---

## 4. Funcionamiento interno

### 4.1. Cómo se determina el valor de un parámetro

1. Al arrancar, la instancia lee el SPFILE (o PFILE): los parámetros fijados toman ese valor.
2. Los demás toman su **valor por defecto**, que puede ser **derivado** de otros (por ejemplo, `SESSIONS` a partir de `PROCESSES`) o depender de la plataforma y los recursos (CPU, memoria).
3. Algunos valores se **ajustan** automáticamente si el indicado no es válido (`ISADJUSTED`).
4. Durante el funcionamiento, `ALTER SYSTEM` cambia el valor de la instancia (y del SPFILE según el alcance); `ALTER SESSION`, el de una sesión.
5. En una CDB, al abrir una PDB se aplican sus valores propios.

### 4.2. Qué ocurre con un cambio dinámico

| Parámetro | Efecto de `ALTER SYSTEM SET ... SCOPE = BOTH` |
| --- | --- |
| `SGA_TARGET` (dentro de `SGA_MAX_SIZE`) | MMAN redistribuye la memoria |
| `PGA_AGGREGATE_TARGET` | El gestor de PGA ajusta los tamaños de las áreas de trabajo |
| `OPEN_CURSORS` | Nuevo límite inmediato |
| `LOG_ARCHIVE_DEST_STATE_n` | Activa o desactiva un destino de archivo |
| `DB_RECOVERY_FILE_DEST_SIZE` | Nuevo tamaño de la FRA |
| `OPTIMIZER_*` | Los cursores nuevos se optimizan con el nuevo valor (los existentes se invalidan según el parámetro) |
| `RESOURCE_MANAGER_PLAN` | Activa otro plan |

Los cambios en parámetros que afectan a los planes (optimizador) pueden provocar **regresiones** masivas: se prueban primero por sesión o en otro entorno ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 5.4).

---

## 5. Conceptos técnicos importantes

### 5.1. Parámetros importantes por área

| Área | Parámetros |
| --- | --- |
| **Identidad** | `DB_NAME`, `DB_UNIQUE_NAME`, `DB_DOMAIN`, `INSTANCE_NAME`, `SERVICE_NAMES` (desaconsejado: se usan servicios gestionados), `CLUSTER_DATABASE` |
| **Memoria** | `MEMORY_TARGET`, `SGA_TARGET`, `SGA_MAX_SIZE`, `PGA_AGGREGATE_TARGET`, `PGA_AGGREGATE_LIMIT`, `USE_LARGE_PAGES`, `DB_CACHE_SIZE`, `SHARED_POOL_SIZE` ([S18D2](S18D2_SGA_PGA.md)) |
| **Procesos y sesiones** | `PROCESSES`, `SESSIONS`, `JOB_QUEUE_PROCESSES`, `PARALLEL_MAX_SERVERS`, `DB_WRITER_PROCESSES` ([S18D3](S18D3_PROCESOS_BACKGROUND.md)) |
| **Archivos** | `CONTROL_FILES`, `DB_CREATE_FILE_DEST`, `DB_CREATE_ONLINE_LOG_DEST_n`, `DB_RECOVERY_FILE_DEST`, `DB_RECOVERY_FILE_DEST_SIZE`, `DIAGNOSTIC_DEST`, `AUDIT_FILE_DEST`, `WALLET_ROOT` ([S18D4](S18D4_ARCHIVOS_FISICOS.md)) |
| ***Redo* y archivado** | `LOG_ARCHIVE_DEST_n`, `LOG_ARCHIVE_DEST_STATE_n`, `LOG_ARCHIVE_FORMAT`, `ARCHIVE_LAG_TARGET`, `FAST_START_MTTR_TARGET` |
| ***Undo*** | `UNDO_MANAGEMENT` (AUTO), `UNDO_TABLESPACE`, `UNDO_RETENTION` ([S11D3](S11D3_MVCC.md)) |
| **Optimizador** | `OPTIMIZER_MODE`, `OPTIMIZER_FEATURES_ENABLE`, `OPTIMIZER_ADAPTIVE_PLANS`, `OPTIMIZER_ADAPTIVE_STATISTICS`, `OPTIMIZER_DYNAMIC_SAMPLING`, `CURSOR_SHARING`, `OPTIMIZER_INDEX_COST_ADJ` (desaconsejado modificarlo) |
| **Cursores** | `OPEN_CURSORS`, `SESSION_CACHED_CURSORS` ([S12D2](S12D2_CURSORES.md)) |
| **Seguridad** | `REMOTE_LOGIN_PASSWORDFILE`, `SEC_CASE_SENSITIVE_LOGON` (obsoleto), `AUDIT_TRAIL`, `SQL92_SECURITY`, `O7_DICTIONARY_ACCESSIBILITY` (eliminado), `SEC_MAX_FAILED_LOGIN_ATTEMPTS`, `REMOTE_OS_AUTHENT` (eliminado) |
| **Diagnóstico** | `STATISTICS_LEVEL`, `CONTROL_MANAGEMENT_PACK_ACCESS`, `MAX_DUMP_FILE_SIZE` |
| **Compatibilidad** | `COMPATIBLE`, `OPTIMIZER_FEATURES_ENABLE` |
| **E/S** | `FILESYSTEMIO_OPTIONS`, `DISK_ASYNCH_IO`, `DB_FILE_MULTIBLOCK_READ_COUNT` (mejor dejarlo sin fijar) |
| **Multitenant** | `ENABLE_PLUGGABLE_DATABASE`, `MAX_PDBS`, `PDB_LOCKDOWN`, `COMMON_USER_PREFIX` |
| **Globalización** | `NLS_LANGUAGE`, `NLS_TERRITORY`, `NLS_DATE_FORMAT` (mejor fijarlos en la sesión o el cliente) |

### 5.2. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Fijar solo lo necesario; dejar el resto en sus valores por defecto | Los valores por defecto evolucionan con las versiones y suelen ser adecuados |
| Revisar los parámetros fijados tras cada actualización de versión | Obsoletos, desaconsejados, valores que ya no tienen sentido |
| `SCOPE = BOTH` con `COMMENT` en los cambios permanentes | Trazabilidad |
| Probar con `SCOPE = MEMORY` o por sesión antes de hacerlo permanente | Vuelta atrás sencilla |
| No usar parámetros ocultos sin indicación de Soporte | Riesgo |
| No modificar `OPTIMIZER_FEATURES_ENABLE` ni parámetros globales del optimizador para resolver problemas de una consulta | Regresiones en otras |
| Planificar el aumento de `COMPATIBLE` | Irreversible |
| Copiar el SPFILE (o generar un PFILE) antes de cambios importantes | Vuelta atrás si la instancia no arranca ([S19D3](S19D3_SPFILE_PFILE.md)) |
| Mantener un inventario de parámetros no por defecto por base | Comparación entre entornos |

### 5.3. Parámetros de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Almacenamiento | SPFILE binario (o PFILE de texto) | `postgresql.conf` + `postgresql.auto.conf` |
| Cambio | `ALTER SYSTEM ... SCOPE` | Editar el archivo o `ALTER SYSTEM` + recarga |
| Tipos de cambio | Estáticos, inmediatos, diferidos, por sesión, por instancia, por PDB | Contextos (`postmaster`, `sighup`, `user`...) |
| Ámbitos adicionales | PDB, instancia RAC, sesión | Base, rol, sesión, transacción, función |
| Comentario del cambio | `COMMENT` en el SPFILE | Comentarios en el archivo de texto |
| Vistas | `V$PARAMETER`, `V$SYSTEM_PARAMETER`, `V$SPPARAMETER` | `pg_settings`, `pg_file_settings` |
| Parámetros ocultos | Sí (`_`) | No (opciones de desarrollador documentadas) |

---

## 6. Ejemplos ilustrativos

### 6.1. Consultar un parámetro y su modificabilidad

```sql
SHOW PARAMETER open_cursors

SELECT name, value, isdefault, ismodified, isadjusted,
       issys_modifiable, isses_modifiable, ispdb_modifiable, isdeprecated, update_comment
FROM   v$parameter
WHERE  name IN ('open_cursors', 'processes', 'sga_target', 'optimizer_mode', 'compatible');
```

```text
NAME            VALUE   ISDEFAULT ISMODIFIED ISSYS_MODIFIABLE ISSES_MODIFIABLE ISPDB_MODIFIABLE
--------------- ------- --------- ---------- ---------------- ---------------- ----------------
compatible      19.0.0  FALSE     FALSE      FALSE            FALSE            FALSE
open_cursors    500     FALSE     FALSE      IMMEDIATE        FALSE            TRUE
optimizer_mode  ALL_ROWS TRUE     FALSE      IMMEDIATE        TRUE             TRUE
processes       1500    FALSE     FALSE      FALSE            FALSE            FALSE
sga_target      150G    FALSE     FALSE      IMMEDIATE        FALSE            TRUE
```

### 6.2. Cambios con alcance y comentario

```sql
-- Dinámico, permanente, con trazabilidad
ALTER SYSTEM SET open_cursors = 800 COMMENT = 'CHG-4471 aumento por app_portal' SCOPE = BOTH;

-- Estático: solo en el SPFILE, efectivo al reiniciar
ALTER SYSTEM SET processes = 2000 COMMENT = 'CHG-4472' SCOPE = SPFILE;

-- Prueba temporal en memoria (se pierde al reiniciar)
ALTER SYSTEM SET db_file_multiblock_read_count = 64 SCOPE = MEMORY;

-- Diferido: afecta a las sesiones nuevas
ALTER SYSTEM SET sort_area_size = 1048576 DEFERRED SCOPE = BOTH;

-- Volver al valor por defecto en el próximo arranque
ALTER SYSTEM RESET db_file_multiblock_read_count SCOPE = SPFILE;
```

### 6.3. Diferencias entre memoria y SPFILE

```sql
SELECT p.name, p.value AS en_memoria, s.value AS en_spfile
FROM   v$system_parameter p
JOIN   v$spparameter s ON s.name = p.name AND s.sid = '*'
WHERE  s.isspecified = 'TRUE'
AND    NVL(p.value, '-') <> NVL(s.value, '-');
```

Muestra los parámetros cuyo valor en el SPFILE difiere del de la instancia: cambios pendientes de un reinicio o cambios hechos solo en memoria que se perderán.

### 6.4. Parámetros no por defecto (inventario)

```sql
SELECT name, value, update_comment
FROM   v$system_parameter
WHERE  isdefault = 'FALSE'
ORDER  BY name;
```

Comparar este inventario entre producción, preproducción y pruebas detecta diferencias de configuración que explican comportamientos distintos.

### 6.5. Parámetros en una PDB

```sql
ALTER SESSION SET CONTAINER = ventaspdb;
ALTER SYSTEM SET open_cursors = 1000 SCOPE = BOTH;          -- valor propio de la PDB
ALTER SYSTEM SET optimizer_adaptive_plans = FALSE SCOPE = BOTH;

-- Desde la raíz: valores propios de cada PDB
ALTER SESSION SET CONTAINER = CDB$ROOT;
SELECT c.name AS pdb, p.name, p.value
FROM   v$system_parameter p JOIN v$containers c ON c.con_id = p.con_id
WHERE  p.name IN ('open_cursors', 'optimizer_adaptive_plans') AND p.con_id > 2;
```

### 6.6. RAC: valores por instancia

```sql
ALTER SYSTEM SET undo_tablespace = 'UNDOTBS2' SID = 'ERP2' SCOPE = SPFILE;
ALTER SYSTEM SET open_cursors = 800 SID = '*' SCOPE = BOTH;
SELECT sid, name, value FROM v$spparameter WHERE name IN ('undo_tablespace', 'open_cursors') AND isspecified = 'TRUE';
```

### 6.7. Parámetros obsoletos fijados

```sql
SELECT name, isspecified FROM v$obsolete_parameter WHERE isspecified = 'TRUE';
SELECT name, value FROM v$parameter WHERE isdeprecated = 'TRUE' AND isdefault = 'FALSE';
```

---

## 7. Enfoque profesional DBA

- **Consultar los valores efectivos** (`V$SYSTEM_PARAMETER`) y los del SPFILE (`V$SPPARAMETER`), y detectar diferencias pendientes.
- **Conocer la modificabilidad** de cada parámetro (estático, inmediato, diferido, por sesión, por PDB, por instancia) antes de planificar un cambio.
- **Aplicar los cambios con el alcance correcto** (`SCOPE`, `SID`, `DEFERRED`) y con **comentario**; probar primero en memoria o por sesión.
- **Fijar solo lo necesario** y revisar los parámetros tras cada actualización (obsoletos, desaconsejados).
- **Tratar `COMPATIBLE` como irreversible** y planificar su aumento.
- **No usar parámetros ocultos** sin indicación de Oracle Support, y documentarlos si se usan.
- **Gestionar los parámetros por PDB** en consolidaciones y por instancia en RAC.
- **Mantener un inventario y un historial** de parámetros (registro de alertas, auditoría, AWR) y compararlos entre entornos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `SCOPE = MEMORY` en cambios que deberían ser permanentes | El cambio se pierde al reiniciar | `SCOPE = BOTH` |
| `SCOPE = SPFILE` olvidado tras un cambio estático | Instancia arrancando con valores inesperados meses después | Registro y seguimiento de cambios pendientes |
| Valor inválido en el SPFILE | La instancia no arranca | Copia del SPFILE o PFILE previo ([S19D3](S19D3_SPFILE_PFILE.md)) |
| Aumentar `COMPATIBLE` sin plan | Imposibilidad de volver a la versión anterior | Esperar a estabilizar la actualización |
| Parámetros ocultos heredados | Comportamientos imprevistos tras actualizaciones | Revisarlos y eliminarlos |
| Cambios globales del optimizador | Regresiones masivas de planes | Por sesión, parches SQL o líneas base |
| `PROCESSES` aumentado sin revisar el SO | Fallos al crear procesos | Límites del SO y memoria |
| Instancia arrancada con PFILE | `ALTER SYSTEM ... SCOPE = SPFILE` imposible | Crear y usar SPFILE |
| Parámetros distintos entre instancias RAC sin motivo | Comportamiento inconsistente | `SID = '*'` salvo los que deben diferir |
| Parámetros de PDB no revisados al conectarla en otra CDB | Configuración inesperada | Revisar tras conectar |

---

## 9. Resumen conceptual

- Los **parámetros de inicialización** configuran la instancia: básicos, derivados, dependientes del SO, ocultos (`_`, solo con Soporte) y obsoletos o desaconsejados.
- Pueden ser **estáticos** (solo en el SPFILE, efectivos al reiniciar) o **dinámicos** (inmediatos o **diferidos** para sesiones nuevas), y algunos son modificables **por sesión**, **por instancia** (RAC) y **por PDB** (`ISSYS_MODIFIABLE`, `ISSES_MODIFIABLE`, `ISINSTANCE_MODIFIABLE`, `ISPDB_MODIFIABLE`).
- **`ALTER SYSTEM SET`** aplica los cambios con **`SCOPE = MEMORY | SPFILE | BOTH`**, `DEFERRED`, `SID` y `COMMENT`; **`ALTER SYSTEM RESET`** devuelve un parámetro a su valor por defecto; **`ALTER SESSION SET`** cambia la sesión.
- Las vistas **`V$PARAMETER`** (sesión), **`V$SYSTEM_PARAMETER`** (instancia), **`V$SPPARAMETER`** (SPFILE), `V$PARAMETER_VALID_VALUES` y `V$OBSOLETE_PARAMETER` permiten consultar valores, modificabilidad y diferencias.
- En una CDB, los parámetros de una PDB se guardan en el diccionario y viajan con ella; en RAC, el SPFILE compartido admite valores por instancia.
- **`COMPATIBLE`** habilita formatos y funcionalidades de forma **irreversible**.
- La buena práctica es fijar lo mínimo, documentar y comentar los cambios, probarlos antes de hacerlos permanentes, revisar tras las actualizaciones y mantener un inventario comparable entre entornos.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Reference: Initialization Parameters](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/initialization-parameters.html)
- [Oracle Database 19c — Reference: Basic Initialization Parameters](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/basic-initialization-parameters.html)
- [Oracle Database 19c — Administrator's Guide: Managing Initialization Parameters Using a Server Parameter File](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/creating-and-configuring-an-oracle-database.html)
- [Oracle Database 19c — SQL Language Reference: ALTER SYSTEM](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SYSTEM.html) y [ALTER SESSION](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-SESSION.html)
- [Oracle Database 19c — Reference: `V$PARAMETER`, `V$SYSTEM_PARAMETER`, `V$SPPARAMETER`, `V$PARAMETER_VALID_VALUES`, `V$OBSOLETE_PARAMETER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Upgrade Guide: The COMPATIBLE Initialization Parameter](https://docs.oracle.com/en/database/oracle/oracle-database/19/upgrd/)
- [Oracle Database 19c — Multitenant Administrator's Guide: Modifying Initialization Parameters in a PDB](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)

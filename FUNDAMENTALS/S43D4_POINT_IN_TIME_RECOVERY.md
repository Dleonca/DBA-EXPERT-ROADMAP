# Semana 43 · Día 4 — Backup y recuperación avanzada: Point-in-time recovery

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Point-in-time recovery en Oracle (DBPITR, TSPITR, PDB PITR, RECOVER TABLE y Flashback Database)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **recuperación a un punto en el tiempo** (*point-in-time recovery*, PITR) es una **recuperación incompleta intencional**: se devuelve la base de datos (o una parte de ella) al estado que tenía en un **momento anterior** al presente, para deshacer un error o un daño ocurrido después de ese momento.

En Oracle existen varias variantes, según el **alcance**:

| Variante | Alcance | Mecanismo |
|---|---|---|
| **DBPITR** (*Database PITR*) | Base de datos completa (CDB completo en multitenant) | `RESTORE` + `RECOVER` con `SET UNTIL` + `OPEN RESETLOGS` |
| **PDB PITR** | Una PDB | `RECOVER PLUGGABLE DATABASE ... UNTIL` |
| **TSPITR** (*Tablespace PITR*) | Uno o varios tablespaces | Instancia auxiliar automática + transporte de tablespaces |
| **`RECOVER TABLE`** (12c+) | Tablas o particiones | Instancia auxiliar automática + Data Pump |
| **Flashback Database** | Base de datos completa (o PDB, con limitaciones según versión) | Flashback logs, sin restaurar backups |

### 1.2 Propósito

- Deshacer **errores lógicos** de gran alcance: borrados masivos, actualizaciones erróneas, despliegues defectuosos, `DROP` de objetos.
- Volver a un estado conocido tras una **corrupción lógica** o un ataque.
- Volver atrás tras **pruebas** o **actualizaciones** fallidas (con restore points).

### 1.3 Importancia y contexto

Es el equivalente Oracle del PITR de PostgreSQL (S41D2–D3), pero con una diferencia fundamental: Oracle ofrece **granularidades** menores que la base de datos completa (PDB, tablespace, tabla) y alternativas **sin restauración** (Flashback). Elegir el mecanismo adecuado minimiza la pérdida de datos legítimos y el tiempo de recuperación.

---

## 2. Fundamentos y conceptos

### 2.1 Objetivos de recuperación

| Cláusula (`SET UNTIL` / `UNTIL`) | Punto |
|---|---|
| `UNTIL TIME 'fecha'` | Momento en el tiempo (formato según `NLS_DATE_FORMAT` o `TO_DATE`) |
| `UNTIL SCN n` | SCN exacto (la recuperación se detiene **antes** del SCN indicado) |
| `UNTIL SEQUENCE n THREAD t` | Hasta (sin incluir) el log de secuencia n |
| `TO RESTORE POINT nombre` | Un restore point creado previamente |

**Semántica:** la recuperación aplica cambios **hasta** el punto indicado sin incluirlo (por ejemplo, `UNTIL SCN 1000` aplica hasta el SCN 999). Al igual que en PostgreSQL, las transacciones se recuperan completas o no se recuperan: las no confirmadas en el punto se deshacen al abrir.

### 2.2 Restore points

- **Normal:** `CREATE RESTORE POINT antes_despliegue;` — nombre asociado a un SCN, almacenado en el control file. Facilita indicar el punto sin buscar SCN ni horas.
- **Garantizado** (*guaranteed restore point*): `CREATE RESTORE POINT antes_upgrade GUARANTEE FLASHBACK DATABASE;` — Oracle **garantiza** conservar los flashback logs necesarios para volver a ese punto con Flashback Database, **aunque** Flashback Database no esté activado de forma continua. Consume espacio en la FRA hasta que se elimina: si la FRA se llena, puede detener la base de datos.

### 2.3 Incarnations y `RESETLOGS`

Toda PITR que abre la base de datos completa en un punto anterior lo hace con **`OPEN RESETLOGS`**, creando una nueva **incarnation**:

```text
Incarnation 1: ──── backup ──────────●──────────── error ────────►
                                     │ PITR al punto anterior al error
Incarnation 2:                       └───────────────────────────►
```

- `LIST INCARNATION` muestra la historia.
- Si el punto elegido no era el adecuado y se necesita un punto de la incarnation 1 posterior a la bifurcación, se usa **`RESET DATABASE TO INCARNATION n`** antes de restaurar y recuperar.

### 2.4 Determinar el punto objetivo

| Fuente | Información |
|---|---|
| Logs de aplicación, auditoría (Unified Auditing) | Hora y autor de la operación errónea |
| **Flashback Query / Version Query** | Valores anteriores y momento del cambio (si el undo lo conserva) |
| **Flashback Transaction Query** | Transacción, SCN y SQL de deshacer (requiere supplemental logging) |
| **LogMiner** (`DBMS_LOGMNR`) | Análisis del redo/archived logs: SCN exacto de un `DROP`, `DELETE`, `UPDATE` |
| `TIMESTAMP_TO_SCN()` / `SCN_TO_TIMESTAMP()` | Conversión aproximada entre tiempo y SCN (dentro del periodo conservado) |
| Restore points creados antes de operaciones de riesgo | Punto exacto sin investigación |

### 2.5 Elegir el mecanismo

```text
¿Afecta a pocas filas y el undo aún las conserva?
    → Flashback Query / Flashback Table
¿Se eliminó una tabla y está en la papelera?
    → Flashback Drop
¿Afecta a tablas concretas (o particiones) y no hay undo suficiente?
    → RECOVER TABLE (auxiliar automática)
¿Afecta a un tablespace autocontenido?
    → TSPITR
¿Afecta a una PDB?
    → PDB PITR (o Flashback PLUGGABLE DATABASE)
¿Afecta a toda la base de datos (o no se puede aislar)?
    → Flashback Database (si está activado o hay restore point garantizado)
    → DBPITR (restaurar + recuperar + RESETLOGS)
```

Cuanto menor el alcance, menos datos legítimos se pierden: con DBPITR se pierde **todo** lo ocurrido después del punto en **toda** la base de datos.

---

## 3. Arquitectura y componentes

### 3.1 DBPITR

| Elemento | Papel |
|---|---|
| Backups de datafiles **anteriores** al punto | Punto de partida |
| Archived logs desde el backup hasta el punto | Redo a aplicar |
| `SET UNTIL` en un bloque `RUN` | Asegura que `RESTORE` elija backups anteriores y `RECOVER` se detenga en el punto |
| Base de datos **montada** | Requisito |
| `OPEN RESETLOGS` | Apertura en la nueva incarnation |

### 3.2 Instancia auxiliar automática (TSPITR y `RECOVER TABLE`)

Para recuperar un tablespace o una tabla a un punto anterior **sin afectar al resto** de la base de datos, RMAN:

1. Crea automáticamente una **instancia auxiliar** temporal en una ubicación indicada (`AUXILIARY DESTINATION`).
2. Restaura en ella el control file, `SYSTEM`, `SYSAUX`, undo y los tablespaces implicados, desde backups anteriores al punto.
3. Recupera la base de datos auxiliar hasta el punto indicado y la abre.
4. **TSPITR:** exporta los metadatos de los tablespaces recuperados (transportable tablespaces) y los "conecta" en la base de datos objetivo, sustituyendo a los actuales.
   **`RECOVER TABLE`:** exporta las tablas con **Data Pump** y las importa en la base de datos objetivo (con el mismo nombre, renombradas o solo como archivo de exportación).
5. Elimina la instancia auxiliar.

### 3.3 Flashback Database

| Elemento | Papel |
|---|---|
| **Flashback logs** | Imágenes anteriores de bloques, escritas periódicamente por el proceso **RVWR** en la FRA |
| `DB_FLASHBACK_RETENTION_TARGET` | Objetivo de retención (minutos; por defecto 1440 = 1 día); no es una garantía |
| `ALTER DATABASE FLASHBACK ON` | Activación (desde 11gR2 puede hacerse con la base de datos abierta) |
| Redo (archived/online) | Complemento para llegar exactamente al punto tras aplicar las imágenes de bloques |
| `V$FLASHBACK_DATABASE_LOG` | Punto más antiguo al que se puede volver (`OLDEST_FLASHBACK_SCN`/`TIME`) |

**Funcionamiento:** en lugar de restaurar datafiles desde backups y aplicar días de redo hacia delante, Oracle **sustituye los bloques modificados** por sus imágenes anteriores (hacia atrás) y aplica un poco de redo para ajustar el punto exacto. Su duración es proporcional a la **cantidad de cambios a deshacer**, no al tamaño de la base de datos. Requiere Enterprise Edition.

Limitaciones: no deshace la **pérdida física** de datafiles (no sirve si el archivo está dañado), no puede atravesar ciertas operaciones (por ejemplo, reducción de un datafile con `RESIZE` a menor tamaño, o recreación del control file), y solo puede volver hasta donde lleguen los flashback logs.

### 3.4 PDB PITR

En multitenant, `RECOVER PLUGGABLE DATABASE ... UNTIL ...` recupera **una PDB** a un punto anterior mientras el CDB y las demás PDBs siguen funcionando:

- Con **undo local** por PDB (modo por defecto desde 12.2), la recuperación se hace "in situ", sin instancia auxiliar.
- Con **undo compartido**, RMAN necesita una instancia auxiliar para el undo del CDB.
- Tras la recuperación, la PDB se abre con `ALTER PLUGGABLE DATABASE ... OPEN RESETLOGS` (nueva incarnation de la PDB).
- **`FLASHBACK PLUGGABLE DATABASE`** (12.2+) permite lo mismo usando flashback logs.

---

## 4. Funcionamiento interno: procedimientos

### 4.1 DBPITR paso a paso

1. **Determinar el punto** (SCN preferiblemente).
2. **Verificar** que existen backups anteriores al punto y el redo necesario: `RESTORE DATABASE PREVIEW` con `SET UNTIL`.
3. **Preservar** el estado actual si es posible (por ejemplo, exportar datos posteriores al punto que se quieran reintroducir después; una vez abierta con `RESETLOGS`, recuperarlos requiere otra recuperación en un entorno aparte).
4. `SHUTDOWN IMMEDIATE` + `STARTUP MOUNT`.
5. En un bloque `RUN`: `SET UNTIL ...`, `RESTORE DATABASE`, `RECOVER DATABASE`.
6. (Opcional y recomendado) **Abrir en solo lectura** (`ALTER DATABASE OPEN READ ONLY`) para comprobar los datos antes de comprometerse con `RESETLOGS`. Si el punto no es adecuado, volver a montar, ajustar el objetivo y recuperar más (si el nuevo punto es posterior) o restaurar de nuevo (si es anterior).
7. `ALTER DATABASE OPEN RESETLOGS`.
8. **Backup completo** inmediato de la nueva incarnation.

### 4.2 Flashback Database paso a paso

1. Verificar la ventana disponible (`V$FLASHBACK_DATABASE_LOG`) o la existencia del restore point garantizado.
2. `SHUTDOWN IMMEDIATE` + `STARTUP MOUNT`.
3. `FLASHBACK DATABASE TO SCN n` (o `TO TIMESTAMP`, `TO RESTORE POINT`).
4. (Opcional) `ALTER DATABASE OPEN READ ONLY` para comprobar; si hace falta ir más atrás, repetir `FLASHBACK DATABASE` a un punto anterior; si se fue demasiado atrás, `RECOVER DATABASE UNTIL ...` para avanzar.
5. `ALTER DATABASE OPEN RESETLOGS`.

Ventaja clave: **se puede ir y volver** (hacia atrás con flashback, hacia delante con recover) mientras no se abra con `RESETLOGS`.

### 4.3 `RECOVER TABLE` paso a paso (lo que hace RMAN)

```text
RECOVER TABLE ventas.pedidos
  UNTIL SCN 92010455
  AUXILIARY DESTINATION '/u07/aux'
  REMAP TABLE ventas.pedidos:pedidos_recuperados;
```

1. RMAN calcula los tablespaces necesarios (los de la tabla + `SYSTEM`, `SYSAUX`, undo).
2. Crea la instancia auxiliar en `/u07/aux`.
3. Restaura y recupera esos tablespaces hasta el SCN.
4. Exporta la tabla con Data Pump.
5. Importa la tabla en la base de datos objetivo como `pedidos_recuperados` (sin tocar la tabla actual).
6. Elimina la instancia auxiliar.

El DBA compara `pedidos_recuperados` con `pedidos` y reintroduce los datos necesarios. Opciones: `NOTABLEIMPORT` (solo genera el archivo de exportación), `DATAPUMP DESTINATION`, `REMAP TABLESPACE`. Requiere espacio en la ubicación auxiliar para los tablespaces restaurados.

### 4.4 TSPITR: requisitos

- Los tablespaces deben ser un **conjunto autocontenido**: no puede haber referencias (por ejemplo, índices o claves foráneas) entre objetos dentro y fuera del conjunto. `DBMS_TTS.TRANSPORT_SET_CHECK` lo verifica; la vista `TS_PITR_CHECK` también.
- Los objetos creados en esos tablespaces **después** del punto se perderán; `TS_PITR_OBJECTS_TO_BE_DROPPED` los muestra.
- No se puede aplicar a `SYSTEM`, `SYSAUX` ni al undo.
- Tras la TSPITR, los tablespaces quedan **offline**; se hace un backup de ellos y se ponen online (los backups previos ya no sirven para recuperarlos hasta el presente).

---

## 5. Conceptos técnicos importantes

### 5.1 Comparación de técnicas

| Técnica | Pérdida de datos legítimos | Tiempo | Requisitos | Disponibilidad durante la operación |
|---|---|---|---|---|
| Flashback Query/Table | Solo en la tabla | Segundos-minutos | Undo suficiente; `ROW MOVEMENT` para Flashback Table | Base de datos abierta |
| Flashback Drop | Ninguna adicional | Segundos | Tabla en la papelera | Abierta |
| `RECOVER TABLE` | Ninguna (se reintroduce selectivamente) | Restaurar SYSTEM/SYSAUX/undo + tablespace | Backups, espacio auxiliar | Abierta |
| TSPITR | Cambios posteriores en esos tablespaces | Restaurar tablespaces + auxiliar | Conjunto autocontenido | Abierta (tablespaces afectados offline) |
| PDB PITR / Flashback PDB | Cambios posteriores en la PDB | Restauración de la PDB / flashback | Undo local recomendado | CDB abierto, PDB cerrada |
| Flashback Database | Cambios posteriores en toda la BD | Proporcional a los cambios a deshacer | Flashback activado o restore point garantizado | Montada |
| DBPITR | Cambios posteriores en toda la BD | Restaurar toda la BD + redo | Backups y redo | Montada |

### 5.2 `SET UNTIL` dentro de `RUN`

`SET UNTIL` debe estar **dentro del mismo bloque `RUN`** que `RESTORE` y `RECOVER`, para que ambos usen el mismo punto: `RESTORE` elige backups anteriores a ese punto y `RECOVER` se detiene en él. Si se restaura sin `SET UNTIL` (backups recientes) y luego se intenta recuperar a un punto anterior, aparece `ORA-01152` (archivo no restaurado desde un backup suficientemente antiguo).

### 5.3 Formato de fecha

`SET UNTIL TIME` interpreta la cadena según `NLS_DATE_FORMAT` del entorno de RMAN (variable de entorno `NLS_DATE_FORMAT`, `NLS_LANG`) o explícitamente con `TO_DATE`:

```text
SET UNTIL TIME "TO_DATE('2026-12-19 09:41:00','YYYY-MM-DD HH24:MI:SS')";
```

Usar `TO_DATE` explícito evita ambigüedades. Igual que en PostgreSQL, conviene preferir **SCN** cuando la actividad es alta.

### 5.4 Después de una PITR

- **Nueva incarnation** (base de datos o PDB): backup inmediato.
- **Standbys de Data Guard:** tras un `RESETLOGS` en el primario, los standbys deben seguir a la nueva incarnation (con Flashback Database en el standby puede evitarse recrearlo) o reconstruirse.
- **Réplicas lógicas / GoldenGate:** revisar el punto de sincronización.
- **Aplicaciones y sistemas externos:** los datos posteriores al punto ya no existen en la base de datos; coordinar con los responsables.

---

## 6. Ejemplos ilustrativos

### 6.1 Localizar el SCN de un `DELETE` erróneo con Flashback Version Query

```sql
SELECT versions_startscn, versions_starttime, versions_operation, versions_xid, id, importe
FROM   ventas.pedidos
       VERSIONS BETWEEN TIMESTAMP SYSTIMESTAMP - INTERVAL '2' HOUR AND SYSTIMESTAMP
WHERE  id = 9917301;
```

```text
VERSIONS_STARTSCN VERSIONS_STARTTIME     V VERSIONS_XID       ID IMPORTE
----------------- ---------------------- - ---------------- ---- -------
         92010455 19-DEC-26 09.41.07 AM  D 0A001B00F3A20000  9917301  120.50
                                           ...
```

**Interpretación:** la fila fue eliminada (`D`) por la transacción `0A001B00F3A20000` en el SCN 92.010.455. Recuperar con `UNTIL SCN 92010455` excluye ese borrado (y todo lo posterior).

### 6.2 DBPITR con verificación en solo lectura

```text
RMAN> SHUTDOWN IMMEDIATE;
RMAN> STARTUP MOUNT;
RMAN> RUN {
        SET UNTIL SCN 92010455;
        RESTORE DATABASE;
        RECOVER DATABASE;
      }
RMAN> ALTER DATABASE OPEN READ ONLY;
```

```sql
SELECT count(*) FROM ventas.pedidos WHERE fecha >= DATE '2026-12-19';
-- comprobar que los pedidos borrados están presentes
```

```text
RMAN> SHUTDOWN IMMEDIATE;
RMAN> STARTUP MOUNT;
RMAN> ALTER DATABASE OPEN RESETLOGS;
```

**Qué representa:** la base de datos completa vuelve al instante anterior al borrado. La apertura en solo lectura permite verificar antes de `RESETLOGS`. Todo lo ocurrido después del SCN 92.010.455 en **toda** la base de datos se pierde.

### 6.3 Recuperar solo la tabla

```text
RMAN> RECOVER TABLE ventas.pedidos
        UNTIL SCN 92010455
        AUXILIARY DESTINATION '/u07/aux'
        REMAP TABLE ventas.pedidos:pedidos_0941;
```

```sql
-- Reintroducir solo las filas borradas
INSERT INTO ventas.pedidos
SELECT r.* FROM ventas.pedidos_0941 r
WHERE  NOT EXISTS (SELECT 1 FROM ventas.pedidos p WHERE p.id = r.id);
COMMIT;
```

**Qué representa:** la misma situación del ejemplo anterior, resuelta **sin perder** ningún cambio legítimo posterior al error y sin detener la base de datos. Es la opción preferible cuando el error afecta a tablas concretas.

### 6.4 Restore point garantizado antes de una actualización de aplicación

```sql
CREATE RESTORE POINT antes_release_7 GUARANTEE FLASHBACK DATABASE;

SELECT name, scn, time, guarantee_flashback_database, storage_size
FROM   v$restore_point;
```

```text
-- Si la actualización falla:
SHUTDOWN IMMEDIATE
STARTUP MOUNT
FLASHBACK DATABASE TO RESTORE POINT antes_release_7;
ALTER DATABASE OPEN RESETLOGS;

-- Si sale bien, eliminar el restore point para liberar la FRA:
DROP RESTORE POINT antes_release_7;
```

**Qué representa:** un "punto de retorno" que permite volver en minutos al estado previo a la actualización, sin restaurar backups. Olvidar eliminarlo hace que los flashback logs crezcan indefinidamente en la FRA.

### 6.5 Activar y supervisar Flashback Database

```sql
ALTER SYSTEM SET db_flashback_retention_target = 2880 SCOPE = BOTH;  -- 2 días
ALTER DATABASE FLASHBACK ON;

SELECT oldest_flashback_scn,
       TO_CHAR(oldest_flashback_time, 'YYYY-MM-DD HH24:MI') AS mas_antiguo,
       retention_target,
       ROUND(flashback_size / 1024 / 1024 / 1024, 1)     AS gb_actual,
       ROUND(estimated_flashback_size / 1024 / 1024 / 1024, 1) AS gb_estimado
FROM   v$flashback_database_log;
```

**Qué representa:** con la retención de 2 días, se puede volver a cualquier punto dentro de la ventana real (`mas_antiguo`), siempre que la FRA tenga espacio; `estimated_flashback_size` ayuda a dimensionarla.

### 6.6 PDB PITR

```text
RMAN> ALTER PLUGGABLE DATABASE pdb_ventas CLOSE;
RMAN> RUN {
        SET UNTIL TIME "TO_DATE('2026-12-19 09:40:00','YYYY-MM-DD HH24:MI:SS')";
        RESTORE PLUGGABLE DATABASE pdb_ventas;
        RECOVER PLUGGABLE DATABASE pdb_ventas;
      }
RMAN> ALTER PLUGGABLE DATABASE pdb_ventas OPEN RESETLOGS;
```

**Qué representa:** solo la PDB `pdb_ventas` vuelve a las 09:40; el resto de PDBs y el CDB siguen funcionando sin interrupción.

### 6.7 Volver a una incarnation anterior

```text
RMAN> LIST INCARNATION OF DATABASE;

DB Key  Inc Key DB Name  DB ID         STATUS   Reset SCN  Reset Time
------- ------- -------- ------------- -------- ---------- ----------
1       1       ORCL     2847561930    PARENT   1          01-JAN-26
1       2       ORCL     2847561930    CURRENT  92010455   19-DEC-26

RMAN> STARTUP FORCE MOUNT;
RMAN> RESET DATABASE TO INCARNATION 1;
RMAN> RUN {
        SET UNTIL SCN 92010900;
        RESTORE DATABASE;
        RECOVER DATABASE;
      }
RMAN> ALTER DATABASE OPEN RESETLOGS;
```

**Qué representa:** tras una PITR al SCN 92.010.455 (incarnation 2), se decide que el punto correcto era el SCN 92.010.900 de la historia original. Se vuelve a la incarnation 1 y se recupera hasta ese punto, creando una nueva incarnation. Equivale a elegir la timeline en PostgreSQL (S41D3).

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle | PostgreSQL |
|---|---|---|
| PITR de la base de datos completa | DBPITR (`SET UNTIL` + `RESETLOGS`) | PITR del clúster (`recovery_target_*` + promoción) |
| PITR parcial | PDB, tablespace (TSPITR), tabla (`RECOVER TABLE`) | No nativo: PITR en auxiliar + extracción manual |
| Sin restaurar backups | Flashback Database, Flashback Table/Query/Drop | No nativo |
| Puntos con nombre | Restore points (normales y garantizados) | `pg_create_restore_point()` |
| Verificación antes de abrir | `OPEN READ ONLY` | `recovery_target_action = pause` + hot standby |
| Volver a una historia anterior | `RESET DATABASE TO INCARNATION` | `recovery_target_timeline` |
| Análisis del log | LogMiner, Flashback Transaction Query | `pg_waldump` |

---

## 8. Enfoque profesional DBA

- **Elegir la técnica de menor alcance** que resuelva el problema: tabla < tablespace < PDB < base de datos.
- **Preferir SCN** como objetivo y determinarlo con Flashback Version/Transaction Query o LogMiner.
- **Usar restore points** (garantizados si se necesita) antes de operaciones de riesgo, y **eliminarlos** después.
- **Activar Flashback Database** en bases de datos críticas (EE) con una retención y una FRA dimensionadas.
- **Verificar en solo lectura** antes de `RESETLOGS`.
- **Comunicar** el alcance de la pérdida de datos en DBPITR y coordinar con los responsables.
- **Tomar un backup** tras cualquier `RESETLOGS` y revisar los standbys y réplicas.
- **Practicar** `RECOVER TABLE` y TSPITR en pruebas: requieren espacio auxiliar y conocer sus requisitos.

---

## 9. Consideraciones técnicas

- **DBPITR afecta a toda la base de datos** (a todo el CDB en multitenant, salvo PDB PITR).
- **`SET UNTIL` debe aplicarse tanto a `RESTORE` como a `RECOVER`.**
- **Flashback Database no repara pérdidas físicas** de archivos y tiene operaciones que no puede atravesar.
- **Restore points garantizados** consumen FRA hasta eliminarse; una FRA llena puede detener la base de datos.
- **Flashback basado en undo** depende de la retención de undo; puede fallar si la información ya no está.
- **TSPITR** requiere conjuntos autocontenidos y deja los tablespaces offline hasta respaldarlos.
- **`RECOVER TABLE`** no admite tablas de `SYSTEM`/`SYSAUX` ni ciertos tipos de objeto; consultar las limitaciones en la documentación de la versión.
- **Licencias:** Flashback Database, Flashback Table y otras funciones requieren Enterprise Edition.

---

## 10. Resumen conceptual

- La **PITR** es una recuperación incompleta intencional para volver a un punto anterior al error.
- Objetivos: **`UNTIL TIME`**, **`UNTIL SCN`**, **`UNTIL SEQUENCE`**, **`TO RESTORE POINT`**; preferir SCN.
- **DBPITR:** `SET UNTIL` + `RESTORE` + `RECOVER` + **`OPEN RESETLOGS`** (nueva incarnation); pierde todo lo posterior en toda la base de datos.
- **Granularidades menores:** **PDB PITR**, **TSPITR** y **`RECOVER TABLE`** (instancia auxiliar automática + Data Pump).
- **Flashback Database** vuelve atrás sin restaurar, usando flashback logs; **restore points garantizados** aseguran puntos de retorno.
- **`OPEN READ ONLY`** permite verificar antes de comprometerse; **`RESET DATABASE TO INCARNATION`** permite elegir otra historia.
- Tras una PITR: **backup**, revisión de standbys y coordinación con negocio.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Performing Flashback and Database Point-in-Time Recovery*, *Performing RMAN Tablespace Point-in-Time Recovery (TSPITR)*, *Recovering Tables and Table Partitions from RMAN Backups*, *Using Flashback Database and Restore Points*
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entradas *RECOVER*, *SET*, *FLASHBACK DATABASE*, *RESET DATABASE*
- [Oracle Database 19c Development Guide — Using Oracle Flashback Technology](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/)
- [Oracle Database 19c Utilities — Using LogMiner to Analyze Redo Log Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
- [Oracle Multitenant Administrator's Guide — PDB Point-in-Time Recovery y Flashback PDB](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Database 19c Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

# Semana 43 · Día 2 — Backup y recuperación avanzada: Restore database

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Restore database (restauración con RMAN)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

**Restaurar** (*restore*) es **reconstruir archivos de la base de datos a partir de backups**: datafiles, control file, spfile o archived redo logs. En RMAN se realiza con el comando **`RESTORE`**, que selecciona automáticamente los backups adecuados según el repositorio, los lee (de backup sets o image copies, en disco o SBT) y escribe los archivos en su ubicación original o en una nueva.

`RESTORE DATABASE` restaura **todos los datafiles** de la base de datos. Tras restaurar, los archivos están en el estado (SCN) del backup y casi siempre necesitan **recuperación** (`RECOVER`, día 3) antes de poder abrirse.

### 1.2 Propósito

- Reconstruir la base de datos tras la pérdida del almacenamiento.
- Restaurar archivos concretos (un datafile, un tablespace).
- Restaurar el **control file** o el **spfile** perdidos.
- Llevar la base de datos a **otro servidor** (recuperación ante desastres, clonación, pruebas de restauración).
- Restaurar archivos en **nuevas ubicaciones** (otro disco, otro grupo ASM).

### 1.3 Importancia y contexto

Restaurar es la parte "pesada" de la recuperación: mueve volúmenes de datos del tamaño de la base de datos, y su duración domina el RTO en la mayoría de escenarios. Saber **qué** restaurar, **desde dónde**, **en qué orden** y **cómo verificarlo antes** es esencial para una recuperación rápida y sin errores.

---

## 2. Fundamentos y conceptos

### 2.1 Qué se puede restaurar

| Objeto | Comando | Estado necesario de la base de datos |
|---|---|---|
| spfile | `RESTORE SPFILE [TO ...] FROM AUTOBACKUP` | NOMOUNT (instancia arrancada con un pfile mínimo o sin parámetros, con RMAN) |
| Control file | `RESTORE CONTROLFILE [FROM AUTOBACKUP \| FROM '...']` | NOMOUNT |
| Base de datos completa | `RESTORE DATABASE` | MOUNT |
| Tablespace | `RESTORE TABLESPACE nombre` | MOUNT, u OPEN con el tablespace offline (si no es SYSTEM/undo activo) |
| Datafile | `RESTORE DATAFILE n` | MOUNT, u OPEN con el datafile offline (si no es SYSTEM/undo activo) |
| Archived logs | `RESTORE ARCHIVELOG FROM SEQUENCE ... UNTIL SEQUENCE ...` | MOUNT u OPEN |
| PDB | `RESTORE PLUGGABLE DATABASE nombre` | CDB montado o abierto, con la PDB cerrada |

### 2.2 Selección automática de backups

RMAN consulta el repositorio (control file y catálogo) y elige, para cada archivo:

- El backup **más reciente** que sea **adecuado** para el objetivo (si hay un `SET UNTIL`, el más reciente anterior a ese punto).
- Prefiere **image copies** en disco (más rápidas) frente a backup sets, y backups en disco frente a SBT, salvo indicación contraria.
- Solo considera backups con estado **AVAILABLE** (por eso es importante `CROSSCHECK`).
- Respeta la **incarnation** actual (o la indicada con `RESET DATABASE TO INCARNATION`).

Si un backup elegido resulta ilegible o falta una pieza, RMAN intenta automáticamente **otra copia** u **otro backup anterior** (*restore failover*), siempre que exista.

### 2.3 Restore optimization

Si un datafile ya existe en su ubicación con la cabecera correcta (mismo archivo, SCN compatible), RMAN **no lo restaura** de nuevo (*restore optimization*), salvo que se use `FORCE`. Esto acelera restauraciones repetidas o parciales.

### 2.4 Verificación previa

| Comando | Qué hace |
|---|---|
| `RESTORE DATABASE PREVIEW [SUMMARY]` | Muestra **qué backups** y archived logs se usarían, sin leerlos |
| `RESTORE DATABASE VALIDATE` | **Lee** los backups que se usarían y comprueba que no están corruptos, sin escribir nada |
| `RESTORE ARCHIVELOG ALL VALIDATE` | Igual para archived logs |

Ejecutarlos antes de una restauración real (o periódicamente, S41D4) evita descubrir a mitad del proceso que falta una pieza o un archived log.

---

## 3. Arquitectura y componentes

### 3.1 Flujo de una restauración

```text
           Repositorio (control file / catálogo)
                        │  ¿qué backup contiene cada archivo?
                        ▼
┌────────────┐   ┌──────────────────────────┐   ┌───────────────────────────┐
│ Disco/FRA  │──►│ Canales RMAN             │──►│ Ubicación de los datafiles│
│ SBT/cinta  │   │  - leen piezas o copias  │   │ (original o SET NEWNAME)  │
│ Otra BD    │   │  - extraen bloques       │   └───────────────────────────┘
│ (FROM      │   │  - reconstruyen bloques  │
│  SERVICE)  │   │    no usados             │
└────────────┘   └──────────────────────────┘
```

### 3.2 Componentes

| Componente | Función |
|---|---|
| **Canales** | Sesiones que leen los backups y escriben los archivos; más canales = más paralelismo (EE) |
| **`SET NEWNAME`** | Define la nueva ubicación de un datafile o tempfile para la restauración |
| **`SWITCH DATAFILE ALL`** | Actualiza el control file para que apunte a las nuevas ubicaciones tras restaurar |
| **`SET UNTIL`** | Hace que RMAN elija backups adecuados para un punto anterior (recuperación incompleta) |
| **`FROM TAG` / `FROM BACKUPSET`** | Fuerza el uso de un backup concreto |
| **`FROM SERVICE`** (12c+) | Restaura los archivos **por la red** desde otra base de datos (normalmente un standby físico) |
| **`CATALOG START WITH`** | Registra backups copiados a una ubicación nueva (por ejemplo, en un servidor de DR) |
| **`SET DBID`** | Identifica la base de datos al restaurar spfile/control file sin catálogo |

---

## 4. Funcionamiento interno

### 4.1 Restauración de la base de datos completa (control file disponible)

1. `STARTUP MOUNT` (el control file indica qué datafiles existen y dónde).
2. (Opcional) `RESTORE DATABASE PREVIEW` / `VALIDATE`.
3. `RESTORE DATABASE;`
   - RMAN reparte los datafiles entre los canales.
   - Para cada archivo, extrae sus bloques del backup set o copia la image copy.
   - Reconstruye los bloques no incluidos en el backup (bloques vacíos).
   - Al terminar, cada datafile tiene en su cabecera el SCN del backup.
4. A continuación: `RECOVER DATABASE;` y `ALTER DATABASE OPEN;` (día 3).

### 4.2 Restauración tras perder todo (control file incluido)

Escenario: pérdida total del almacenamiento de la base de datos, con backups disponibles (FRA en otro almacenamiento o SBT) y autobackup de control file.

1. **spfile:** `STARTUP NOMOUNT` (RMAN puede arrancar una instancia "ficticia" sin parámetros) → `SET DBID` (si no hay catálogo) → `RESTORE SPFILE FROM AUTOBACKUP` → `SHUTDOWN` → `STARTUP NOMOUNT` con el spfile restaurado.
2. **Control file:** `RESTORE CONTROLFILE FROM AUTOBACKUP` (o desde el catálogo) → `ALTER DATABASE MOUNT`.
3. **Registro de backups:** si existen backups posteriores al autobackup restaurado que este no conoce, registrarlos con `CATALOG START WITH '...'`.
4. **Datafiles:** `RESTORE DATABASE`.
5. **Recuperación:** `RECOVER DATABASE` (incompleta por definición: el control file es de backup y el online redo se perdió; se recupera hasta el último archived log disponible).
6. **Apertura:** `ALTER DATABASE OPEN RESETLOGS`.
7. **Backup completo** inmediato.

Al restaurar un control file desde backup, la apertura **siempre** requiere `RESETLOGS`, aunque se hayan aplicado todos los archived logs.

### 4.3 Restauración en un nuevo servidor o nuevas rutas

Diferencias respecto al caso anterior:

- Las **rutas** de los datafiles pueden no existir en el nuevo servidor → `SET NEWNAME FOR DATAFILE n TO '...'` (o `SET NEWNAME FOR DATABASE TO '/ruta/%b'`) y, tras restaurar, `SWITCH DATAFILE ALL`.
- Los **online redo logs** se recrean en `OPEN RESETLOGS`; si sus rutas no existen, se renombran antes con `ALTER DATABASE RENAME FILE` o con `LOG_FILE_NAME_CONVERT`.
- Los **tempfiles** se recrean al abrir (pueden reubicarse con `SET NEWNAME FOR TEMPFILE` y `SWITCH TEMPFILE ALL`).
- El **pfile/spfile** puede necesitar ajustes (rutas de control files, `DB_RECOVERY_FILE_DEST`, memoria).
- Si los backups están en una **ubicación distinta** a la registrada, se catalogan en la nueva ruta.
- Para crear una **copia independiente** con nuevo DBID (clonación), se usa `DUPLICATE` en lugar de este procedimiento; restaurar con el mismo DBID es apropiado para **recuperación ante desastres** o pruebas aisladas (sin conectarse al catálogo de producción como si fuera la misma base de datos, para no confundir los registros).

### 4.4 Restauración desde la red (`FROM SERVICE`)

Desde 12c, RMAN puede restaurar datafiles, control file o la base de datos **desde otra base de datos accesible por Oracle Net** (típicamente un standby físico, o el primario para reparar un standby):

```text
RESTORE DATAFILE 7 FROM SERVICE prod_stby SECTION SIZE 8G;
```

No requiere backups: copia los archivos actuales de la base de datos remota. Es muy útil en entornos Data Guard para reparar rápidamente un datafile perdido usando la copia del standby.

### 4.5 Restauración de una PDB

En multitenant:

1. `ALTER PLUGGABLE DATABASE pdb_ventas CLOSE;`
2. `RESTORE PLUGGABLE DATABASE pdb_ventas;`
3. `RECOVER PLUGGABLE DATABASE pdb_ventas;`
4. `ALTER PLUGGABLE DATABASE pdb_ventas OPEN;`

El CDB y las demás PDBs siguen funcionando. Restaurar el `CDB$ROOT` es más delicado (requiere el CDB montado).

---

## 5. Conceptos técnicos importantes

### 5.1 Rendimiento de la restauración

| Factor | Influencia |
|---|---|
| Número de **canales** | Paralelismo entre archivos (y dentro de archivos grandes con `SECTION SIZE` en la restauración, si el backup es multisección) |
| **Formato del backup** | Image copies: copia directa (o `SWITCH` sin copiar); backup sets: extracción, descompresión, descifrado |
| **Multiplexación** del backup | Restaurar un solo archivo de un backup set muy multiplexado obliga a leer piezas con datos de otros archivos |
| **Compresión** | Ahorra E/S de lectura pero consume CPU al descomprimir |
| **Ubicación de los backups** | Disco local > red > SBT/cinta (montaje de cintas, latencia) > nube (ancho de banda) |
| **Almacenamiento de destino** | Velocidad de escritura de los datafiles |

El tiempo de restauración **debe medirse** en pruebas (S41D4): es la mayor parte del RTO.

### 5.2 Restaurar no es recuperar

Un error común es pensar que `RESTORE DATABASE` deja la base de datos lista. Tras restaurar, los datafiles están en el SCN del backup (y probablemente *fuzzy* si era un backup en caliente). Intentar abrir sin recuperar produce `ORA-01113` o `ORA-01194`.

### 5.3 Restaurar el control file implica `RESETLOGS`

El control file restaurado no conoce los cambios posteriores a su backup en la estructura (datafiles añadidos, logs). RMAN y la recuperación lo actualizan, pero la apertura exige `RESETLOGS`, que crea una nueva incarnation. Por eso, si hay una **copia multiplexada** del control file intacta, es mucho mejor usarla que restaurar uno de backup.

### 5.4 Restauración de archived logs

Durante `RECOVER`, RMAN restaura automáticamente los archived logs que no estén en disco. Se puede:

- Indicar dónde dejarlos: `SET ARCHIVELOG DESTINATION TO '/ruta';`
- Eliminarlos tras aplicarlos: `RECOVER DATABASE DELETE ARCHIVELOG MAXSIZE 50G;` (limita el espacio usado por los archived logs restaurados).

### 5.5 Restaurar a otra versión o plataforma

`RESTORE` está pensado para la **misma versión y plataforma** (endianness). Para mover una base de datos a otra plataforma se usan técnicas específicas (transportable tablespaces/database multiplataforma con `CONVERT`, backups multiplataforma de RMAN `FOR TRANSPORT`, Data Pump). Para una versión superior, se restaura con los binarios de la versión original y luego se actualiza, o se sigue el procedimiento de actualización soportado.

---

## 6. Ejemplos ilustrativos

### 6.1 Previsualizar y validar

```text
RMAN> STARTUP MOUNT;
RMAN> RESTORE DATABASE PREVIEW SUMMARY;

List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
3480    B  0  A DISK        14-DEC-26       1       1       YES        L0_SEMANAL
3481    B  0  A DISK        14-DEC-26       1       1       YES        L0_SEMANAL
...
List of Archived Log Copies for database with db_unique_name ORCL
...
recovery will be done up to SCN 92118830
Media recovery start SCN is 88231940
Recovery must be done beyond SCN 88239012 to clear datafile fuzziness

RMAN> RESTORE DATABASE VALIDATE;
...
channel ORA_DISK_1: validation complete, elapsed time: 00:18:40
Finished restore at 19-DEC-26
```

**Interpretación:** RMAN restauraría desde el nivel 0 del día 14; la recuperación empezaría en el SCN 88.23 M y debe superar el SCN 88.239 M para que los datafiles dejen de ser *fuzzy*. La validación leyó todos los backups necesarios sin errores: la restauración real debería funcionar.

### 6.2 Restauración completa con control file disponible

```text
RMAN> STARTUP MOUNT;
RMAN> RUN {
        ALLOCATE CHANNEL d1 DEVICE TYPE DISK;
        ALLOCATE CHANNEL d2 DEVICE TYPE DISK;
        ALLOCATE CHANNEL d3 DEVICE TYPE DISK;
        ALLOCATE CHANNEL d4 DEVICE TYPE DISK;
        RESTORE DATABASE;
        RECOVER DATABASE;
      }
RMAN> ALTER DATABASE OPEN;
```

**Qué representa:** restauración en paralelo con cuatro canales y recuperación completa (todo el redo disponible, incluido el online redo, que sigue intacto). La base de datos se abre sin `RESETLOGS`: no hay pérdida de datos.

### 6.3 Pérdida total: spfile y control file desde autobackup

```text
$ rman target /
RMAN> STARTUP NOMOUNT;            -- RMAN arranca una instancia mínima si no hay parámetros
RMAN> SET DBID 2847561930;
RMAN> RESTORE SPFILE FROM AUTOBACKUP DB_RECOVERY_FILE_DEST='+RECO' DB_NAME='ORCL';
RMAN> STARTUP FORCE NOMOUNT;      -- reinicia con el spfile restaurado
RMAN> RESTORE CONTROLFILE FROM AUTOBACKUP;
RMAN> ALTER DATABASE MOUNT;
RMAN> CATALOG START WITH '+RECO/ORCL/BACKUPSET/' NOPROMPT;
RMAN> RESTORE DATABASE;
RMAN> RECOVER DATABASE;
RMAN> ALTER DATABASE OPEN RESETLOGS;
```

**Qué representa:** la secuencia de recuperación desde cero sin catálogo: DBID → spfile → control file → registro de backups recientes → datafiles → redo → apertura con `RESETLOGS`. `RECOVER DATABASE` terminará con un error indicando que no encuentra el siguiente archived log (el online redo se perdió): es esperable, y se abre con `RESETLOGS` hasta el último log aplicado. Algunos detalles (parámetros de búsqueda del autobackup, mensajes) varían según la configuración.

### 6.4 Restauración en nuevas rutas

```text
RUN {
  SET NEWNAME FOR DATABASE TO '/u05/oradata/ORCL/%b';
  SET NEWNAME FOR TEMPFILE 1 TO '/u05/oradata/ORCL/temp01.dbf';
  RESTORE DATABASE;
  SWITCH DATAFILE ALL;
  SWITCH TEMPFILE ALL;
  RECOVER DATABASE;
}
```

**Qué representa:** todos los datafiles se restauran en `/u05/oradata/ORCL/` conservando su nombre base (`%b`); `SWITCH` actualiza el control file para que apunte a las nuevas rutas antes de recuperar. Útil cuando el almacenamiento original no está disponible.

### 6.5 Restaurar un tablespace con la base de datos abierta

```text
RMAN> ALTER TABLESPACE ventas_hist OFFLINE IMMEDIATE;
RMAN> RESTORE TABLESPACE ventas_hist;
RMAN> RECOVER TABLESPACE ventas_hist;
RMAN> ALTER TABLESPACE ventas_hist ONLINE;
```

**Qué representa:** `OFFLINE IMMEDIATE` no intenta checkpoint (los archivos pueden no estar accesibles); el resto de la base de datos sigue operativa durante la restauración.

### 6.6 Reparar un datafile desde el standby

```text
RMAN> ALTER DATABASE DATAFILE 7 OFFLINE;
RMAN> RESTORE DATAFILE 7 FROM SERVICE prod_stby SECTION SIZE 16G;
RMAN> RECOVER DATAFILE 7;
RMAN> ALTER DATABASE DATAFILE 7 ONLINE;
```

**Qué representa:** el datafile se copia por la red desde el standby físico (identificado por su servicio Oracle Net), en secciones paralelas, sin necesidad de backups. La recuperación aplica el redo local para ponerlo al día.

### 6.7 Restaurar archived logs para análisis o recuperación

```text
RUN {
  SET ARCHIVELOG DESTINATION TO '/tmp/arch_restore';
  RESTORE ARCHIVELOG FROM SEQUENCE 1201 UNTIL SEQUENCE 1210 THREAD 1;
}
```

**Qué representa:** restaurar archived logs concretos en una ubicación temporal, por ejemplo para analizarlos con LogMiner y determinar el momento exacto de un error (día 4).

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle `RESTORE` | PostgreSQL |
|---|---|---|
| Granularidad | Base de datos, tablespace, datafile, control file, spfile, archived logs, PDB | Clúster completo (copiar el backup base) |
| Selección de backups | Automática según el repositorio | Manual o mediante la herramienta de terceros |
| Verificación previa | `PREVIEW`, `VALIDATE` | `pg_verifybackup`, verificación de la herramienta |
| Restauración en línea de una parte | Sí | No |
| Nuevas rutas | `SET NEWNAME` + `SWITCH` | Copiar a otro `PGDATA`, `tablespace_map`/`-T` |
| Desde la red sin backups | `FROM SERVICE` | `pg_basebackup` desde un primario o standby (crea una copia nueva del clúster) |
| Control file / `pg_control` | Restaurable por separado (implica `RESETLOGS`) | Parte del clúster |

---

## 8. Enfoque profesional DBA

- **Verificar antes de restaurar:** `RESTORE ... PREVIEW` y `VALIDATE`; resolver huecos antes de empezar.
- **Restaurar lo mínimo necesario:** un datafile o tablespace en línea antes que la base de datos completa.
- **Usar copias multiplexadas** de control file y redo antes que restaurar desde backup.
- **Paralelizar** con canales y aprovechar backups multisección.
- **Documentar el DBID**, la ubicación de autobackups y las rutas, para el escenario de pérdida total.
- **Practicar la restauración en otro servidor**, incluyendo `SET NEWNAME`, catalogación de backups y ajustes de parámetros.
- **Considerar `FROM SERVICE`** en entornos Data Guard para reparaciones rápidas.
- **Medir los tiempos** de cada fase y compararlos con el RTO.
- **Tras `RESETLOGS`**, tomar un backup completo.

---

## 9. Consideraciones técnicas

- **`RESTORE` sin `RECOVER`** deja la base de datos inutilizable (salvo backups consistentes en NOARCHIVELOG).
- **Restaurar el control file obliga a `RESETLOGS`.**
- **Backups no registrados** (copiados de otro lugar, posteriores al control file restaurado) deben catalogarse.
- **Archivos de SYSTEM/undo** requieren la base de datos montada.
- **Restore optimization** omite archivos aparentemente correctos; usar `FORCE` si se quiere restaurar igualmente.
- **SBT y nube** añaden latencia y dependencias (biblioteca MML, credenciales, ancho de banda).
- **Restaurar con el mismo DBID en otro servidor** conectado al mismo catálogo puede confundir el repositorio; para clones, usar `DUPLICATE`.
- **Misma versión y plataforma** para `RESTORE`; otras técnicas para migraciones.

---

## 10. Resumen conceptual

- **`RESTORE`** reconstruye archivos desde backups; después siempre se necesita **`RECOVER`** para hacerlos consistentes.
- Se puede restaurar **spfile y control file** (en NOMOUNT), la **base de datos** (en MOUNT), **tablespaces/datafiles** (incluso con la base de datos abierta) y **archived logs**.
- RMAN **elige automáticamente** los backups según el repositorio y aplica *restore failover*.
- **`PREVIEW`** y **`VALIDATE`** verifican la restauración sin escribir.
- **`SET NEWNAME`** + **`SWITCH`** reubican archivos; **`CATALOG`** registra backups en nuevas ubicaciones; **`FROM SERVICE`** restaura por la red.
- Restaurar un **control file** de backup implica abrir con **`RESETLOGS`**.
- El tiempo de restauración domina el RTO y debe medirse.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Performing Complete Database Recovery*, *Performing RMAN Recovery: Advanced Scenarios* (restauración en un nuevo host, pérdida de control file y spfile)
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entradas *RESTORE*, *SET*, *SWITCH*, *CATALOG*
- [Oracle Data Guard Concepts and Administration — Using RMAN to Back Up and Restore Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Multitenant Administrator's Guide — Backing Up and Recovering CDBs and PDBs](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)

# Archivos de datos (*datafiles*) en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** el inventario general de los archivos físicos y la cabecera de los archivos de datos se presentaron en [S18D4](S18D4_ARCHIVOS_FISICOS.md) (secciones 2.1 y 2.2); los tablespaces que los agrupan, en [S20D1](S20D1_TABLESPACES_ORACLE.md). Este documento estudia los **archivos de datos** en profundidad: su **estructura** interna (cabecera, mapas de bits de espacio, bloques de datos); su **identificación** (número absoluto y relativo); sus **límites** de tamaño y número; el **crecimiento** (`AUTOEXTEND`, `RESIZE`) y la reducción; su **ubicación** (sistema de archivos, ASM, OMF); el **movimiento y renombrado** (en línea con `MOVE DATAFILE`, y fuera de línea); los **estados** (en línea, fuera de línea, necesita recuperación); la **coherencia** con el archivo de control (SCN de *checkpoint*, *fuzziness*); los **archivos temporales** y sus diferencias; la **detección de corrupción** (`DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`, `DBVERIFY`, RMAN `VALIDATE`); y las **estadísticas de E/S** por archivo. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Los **archivos de datos** contienen todos los datos persistentes de la base: el diccionario, las tablas, los índices, los LOB y el *undo*. Cada uno pertenece a **un único tablespace** y a una única base de datos.

Para el DBA, los archivos de datos son objeto de tareas diarias y de algunas de las situaciones más críticas:

- **Capacidad**: añadir archivos, ampliarlos, configurar su crecimiento automático, reducirlos.
- **Ubicación**: moverlos entre sistemas de archivos o a ASM, idealmente sin parar la base.
- **Disponibilidad**: un archivo inaccesible o dañado impide abrir la base o deja datos inaccesibles.
- **Integridad**: detectar bloques corruptos antes de que se propaguen a las copias.
- **Rendimiento**: identificar los archivos con más E/S o con tiempos de respuesta altos.

---

## 2. Fundamentos y conceptos

### 2.1. Estructura de un archivo de datos

| Zona | Contenido |
| --- | --- |
| Bloque 0 | Bloque de cabecera del sistema operativo (no lo usa la base) |
| **Bloque 1: cabecera del archivo** | Identidad (`DBID`, nombre de la base, número de archivo, tablespace), **SCN de *checkpoint***, estado (*fuzzy*, en copia de seguridad), información de creación y de la encarnación |
| **Mapas de bits** de espacio (gestión local) | Registro de qué bloques del archivo pertenecen a extensiones asignadas |
| **Bloques de datos** | Bloques de los segmentos: cabecera del bloque (tipo, dirección, SCN, ITL), directorio de filas, filas, espacio libre ([S3D2](S3D2_ORACLE_ARQUITECTURA.md), sección 3.4.1) |

Todos los bloques tienen el tamaño del tablespace (normalmente `DB_BLOCK_SIZE`). Cada bloque se identifica por su **DBA** (*data block address*: número de archivo relativo + número de bloque).

### 2.2. Identificación

| Identificador | Ámbito | Uso |
| --- | --- | --- |
| **Número absoluto** (`FILE#`, `FILE_ID`) | Único en la base | Comandos de administración (`ALTER DATABASE DATAFILE 7 ...`), RMAN |
| **Número relativo** (`RFILE#`, `RELATIVE_FNO`) | Único dentro del tablespace | Parte de los `ROWID` y de las direcciones de bloque |
| Nombre | Ruta del archivo o nombre ASM | Comandos y vistas |

En la mayoría de bases ambos números coinciden, pero no siempre (tablespaces *bigfile*, bases con más de 1 023 archivos, tablespaces transportados).

### 2.3. Límites

| Límite | Valor |
| --- | --- |
| Bloques por archivo *smallfile* | 4 194 303 (2²² − 1): 32 GB con 8 KB |
| Bloques por archivo *bigfile* | 4 294 967 295 (2³² − 1): 32 TB con 8 KB |
| Archivos por tablespace *smallfile* | 1 022 |
| Archivos por base | 65 533 (dependiente también del SO) |
| **`DB_FILES`** | Número máximo de archivos que la instancia puede abrir (por defecto 200); parámetro **estático**: si se alcanza, no se pueden añadir archivos hasta reiniciar ([S19D2](S19D2_PARAMETROS.md)) |
| `MAXDATAFILES` del archivo de control | Tamaño inicial de la sección; se amplía automáticamente ([S20D3](S20D3_CONTROL_FILES.md)) |

### 2.4. Crecimiento y reducción

| Operación | Sentencia | Observaciones |
| --- | --- | --- |
| Añadir un archivo | `ALTER TABLESPACE app_idx ADD DATAFILE ... SIZE 30G AUTOEXTEND ON ...` | No aplicable a *bigfile* |
| Crecimiento automático | `ALTER DATABASE DATAFILE n AUTOEXTEND ON NEXT 1G MAXSIZE 32767M` | `NEXT` y `MAXSIZE` definidos; el crecimiento se produce durante la sesión que necesita espacio (espera de E/S) |
| Ampliar | `ALTER DATABASE DATAFILE n RESIZE 40G` | En *bigfile*: `ALTER TABLESPACE ... RESIZE` |
| **Reducir** | `ALTER DATABASE DATAFILE n RESIZE 20G` | Solo hasta la **última extensión ocupada**: `ORA-03297: file contains used data beyond requested RESIZE value` si hay datos más allá; puede requerir mover segmentos |
| Eliminar un archivo | `ALTER TABLESPACE ... DROP DATAFILE n` | Solo si está vacío y no es el primero del tablespace |

En 23ai existe un procedimiento para reducir tablespaces *bigfile* moviendo los segmentos (`DBMS_SPACE.SHRINK_TABLESPACE`), que conviene confirmar en la documentación de la versión.

### 2.5. Ubicación: sistema de archivos, ASM y OMF

| Opción | Características |
| --- | --- |
| **Sistema de archivos** | Rutas explícitas; E/S asíncrona y directa recomendada (`FILESYSTEMIO_OPTIONS = SETALL`); convención OFA (`/u02/oradata/<DB>/...`) |
| **ASM** | Archivos en grupos de discos (`+DATA`), con reparto y redundancia gestionados por ASM; nombres OMF (`+DATA/ERP/<GUID>/DATAFILE/app_data.284.1186453021`) |
| **OMF** | `DB_CREATE_FILE_DEST`: Oracle elige el nombre y la ubicación, y **borra** el archivo al eliminar el tablespace |
| NFS con dNFS | Cliente NFS integrado en Oracle |

### 2.6. Movimiento y renombrado

| Método | Disponibilidad | Procedimiento |
| --- | --- | --- |
| **En línea** (12.1+) | La base y el archivo siguen en uso | `ALTER DATABASE MOVE DATAFILE 'origen' TO 'destino' [KEEP] [REUSE]`: Oracle copia el archivo mientras registra los cambios, y conmuta al final |
| Fuera de línea (archivo o tablespace) | El tablespace o archivo no está disponible | Poner fuera de línea → copiar con el SO → `ALTER DATABASE RENAME FILE` → recuperar si hace falta → en línea |
| Con la base montada | Base cerrada | Copiar → `ALTER DATABASE RENAME FILE` → abrir |
| RMAN | Entre sistemas de archivos y ASM | `BACKUP AS COPY` + `SWITCH DATAFILE ... TO COPY` |

`ALTER DATABASE RENAME FILE` solo cambia el nombre registrado en el **archivo de control**: no mueve el archivo en el sistema operativo.

### 2.7. Estados de un archivo de datos

| Estado (`V$DATAFILE.STATUS`) | Significado |
| --- | --- |
| `SYSTEM` | Archivo del tablespace `SYSTEM` |
| **`ONLINE`** | Disponible |
| **`OFFLINE`** | No disponible (por el DBA o por un error de escritura de DBWn) |
| `RECOVER` | Necesita **recuperación de medios** antes de ponerlo en línea |

| Operación | Sentencia | Observaciones |
| --- | --- | --- |
| Poner un archivo fuera de línea | `ALTER DATABASE DATAFILE n OFFLINE` | Exige modo `ARCHIVELOG` (en `NOARCHIVELOG`, solo `OFFLINE FOR DROP`) |
| Recuperarlo | `RECOVER DATAFILE n` (RMAN o SQL*Plus) | Aplica *redo* archivado y en línea |
| Ponerlo en línea | `ALTER DATABASE DATAFILE n ONLINE` | — |

Si DBWn no puede escribir en un archivo que no es de `SYSTEM` ni de *undo*, lo pone **fuera de línea** automáticamente (y se registra en el registro de alertas); si es de `SYSTEM`, la instancia se detiene.

### 2.8. Archivos temporales (*tempfiles*)

| Aspecto | Archivo de datos | Archivo temporal |
| --- | --- | --- |
| Tablespaces | Permanentes y de *undo* | Temporales |
| *Redo* de los datos | Sí | No |
| Copia con RMAN | Sí | **No**: se recrean |
| Registro en el archivo de control | Completo | Mínimo (nombre); se recrean automáticamente al abrir si faltan (desde 10gR2) |
| Reserva de espacio | Formateado al crear | Puede crearse como **disperso** (*sparse*): el espacio se ocupa al usarse |
| Vistas | `DBA_DATA_FILES`, `V$DATAFILE` | `DBA_TEMP_FILES`, `V$TEMPFILE` |

---

## 3. Arquitectura y componentes

### 3.1. Coherencia entre archivos de datos y archivo de control

| Elemento | Dónde | Uso |
| --- | --- | --- |
| **SCN de *checkpoint*** del archivo | Cabecera del archivo y archivo de control | Al abrir, deben coincidir; si la cabecera es **anterior** (archivo restaurado), el archivo necesita recuperación (`ORA-01113`) |
| **Estado *fuzzy*** | Cabecera | Indica que el archivo puede contener cambios posteriores al SCN de *checkpoint* (abierto en uso, o copiado en caliente); se resuelve con recuperación |
| SCN de parada (*stop SCN*) | Archivo de control | Infinito mientras el archivo está abierto en lectura/escritura; tras una parada limpia, igual al de *checkpoint* (no hace falta recuperación) |
| Modo de copia (`BEGIN BACKUP`) | Cabecera | Las copias en caliente fuera de RMAN congelan el SCN de la cabecera y generan *redo* de bloques completos |

```sql
SELECT file#, checkpoint_change#, fuzzy, status, recover, error FROM v$datafile_header;
SELECT file#, checkpoint_change#, last_change# FROM v$datafile;   -- LAST_CHANGE# NULL = abierto
```

### 3.2. Protección contra la corrupción de bloques

| Mecanismo | Funcionamiento | Valor por defecto |
| --- | --- | --- |
| **`DB_BLOCK_CHECKSUM`** | Suma de verificación en cada bloque al escribirlo; se verifica al leerlo: detecta corrupción **física** (cambios en el almacenamiento) | `TYPICAL` |
| **`DB_BLOCK_CHECKING`** | Comprobación **lógica** de la estructura del bloque al modificarlo | `FALSE`; `MEDIUM`/`FULL` con coste de CPU apreciable |
| `DB_LOST_WRITE_PROTECT` | Detecta **escrituras perdidas** (el almacenamiento confirmó una escritura que no hizo), especialmente con Data Guard | `NONE` |
| `DB_ULTRA_SAFE` | Activa conjuntamente los anteriores | `OFF` |
| **Reparación automática de bloques** | Con Active Data Guard, un bloque corrupto leído en el primario se repara con la copia de la *standby* (y viceversa) | Con Active Data Guard |
| **RMAN `VALIDATE`** / `BACKUP ... CHECK LOGICAL` | Lee todos los bloques y registra los corruptos | — |
| **`DBVERIFY`** (`dbv`) | Utilidad externa que verifica un archivo | — |
| **`V$DATABASE_BLOCK_CORRUPTION`** | Bloques corruptos detectados | — |
| **`RECOVER ... BLOCK`** (RMAN) | Recuperación de bloques individuales con el archivo en línea | — |

### 3.3. Estadísticas de E/S por archivo

| Vista | Contenido |
| --- | --- |
| `V$FILESTAT` | Lecturas y escrituras físicas, bloques, tiempos por archivo de datos |
| `V$TEMPSTAT` | Lo mismo para los archivos temporales |
| `V$IOSTAT_FILE` | E/S por archivo y tipo (datos, temporal, control, *redo*), incluidas lecturas pequeñas y grandes |
| `V$FILE_HISTOGRAM` | Histograma de tiempos de lectura por archivo |
| AWR (*File IO Stats*) | Estadísticas por intervalo (con licencia) |

---

## 4. Funcionamiento interno

### 4.1. Escritura de los bloques

1. Las sesiones modifican bloques en la *buffer cache* y generan *redo* ([S20D4](S20D4_REDO_LOGS.md)).
2. **DBWn** escribe los bloques sucios en los archivos de datos de forma **diferida** y por lotes: cuando faltan búferes libres, por el avance del *checkpoint* incremental, en los *checkpoints* de archivo o tablespace (fuera de línea, solo lectura, copia en caliente) y en la parada.
3. **CKPT** actualiza la cabecera de los archivos y el archivo de control con la posición del *checkpoint* (en los *checkpoints* completos y, periódicamente, con la posición del incremental en el archivo de control).
4. Antes de escribir un bloque, DBWn se asegura de que el *redo* correspondiente ya está en disco (**protocolo de escritura anticipada**).

Por eso un archivo de datos de una base abierta **nunca** es coherente por sí solo: necesita el *redo* para serlo.

### 4.2. Qué ocurre si se pierde un archivo de datos

| Archivo perdido | Efecto | Recuperación |
| --- | --- | --- |
| De `SYSTEM` o del *undo* activo | La instancia se detiene o no abre | Restaurar y recuperar con la base montada |
| De un tablespace de aplicación | Errores al acceder a sus datos; el archivo queda fuera de línea; el resto de la base sigue disponible | Restaurar y recuperar el archivo (o el tablespace) con la base abierta (`ARCHIVELOG`) |
| Temporal | Errores en operaciones que usan `TEMP` | Añadir un archivo temporal nuevo y eliminar el perdido |
| En modo `NOARCHIVELOG` | Solo es posible restaurar la última copia completa (perdiendo los cambios posteriores) | Ver Semana de copias y recuperación |

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| `AUTOEXTEND` con `NEXT` razonable y `MAXSIZE` | Crecimiento controlado; evitar incrementos muy pequeños (muchas esperas) |
| Prever `DB_FILES` con margen | Es estático |
| OMF y ASM donde sea posible | Menos errores de nomenclatura y ubicación |
| `MOVE DATAFILE` en línea para reubicar | Sin interrupción |
| `DB_BLOCK_CHECKSUM` al menos `TYPICAL` | Detección de corrupción física |
| Validaciones periódicas (RMAN `VALIDATE`, copias con `CHECK LOGICAL`) | Detectar corrupción antes de que caduquen las copias buenas |
| Revisar `V$DATABASE_BLOCK_CORRUPTION` y el registro de alertas | Corrupción detectada en el funcionamiento normal |
| Vigilar el espacio del almacenamiento subyacente | El `AUTOEXTEND` falla si el sistema de archivos está lleno |
| No borrar archivos con el SO mientras pertenecen a la base | Pérdida de datos |

### 5.2. Archivos de datos de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Relación con los objetos | Varios segmentos por archivo; un tablespace con varios archivos | Uno o varios archivos (de 1 GB) por relación ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md)) |
| Gestión del espacio | Extensiones dentro del archivo | El archivo crece con la relación |
| Tamaño | Predefinido o autoextensible | Crece y decrece con los datos |
| Cabecera con SCN | Sí, por archivo | No (el estado está en `pg_control`) |
| Movimiento en línea | `MOVE DATAFILE` | `ALTER TABLE ... SET TABLESPACE` (con bloqueo) |
| Sumas de verificación | `DB_BLOCK_CHECKSUM` | *Data checksums* (por defecto desde PostgreSQL 18; en versiones anteriores, al ejecutar `initdb`) ([S14D3](S14D3_INITDB.md)) |

---

## 6. Ejemplos ilustrativos

### 6.1. Inventario de los archivos de datos

```sql
SELECT f.file_id, f.relative_fno, f.tablespace_name, f.file_name,
       ROUND(f.bytes / 1024 / 1024 / 1024, 1)    AS gb,
       f.autoextensible,
       ROUND(f.maxbytes / 1024 / 1024 / 1024, 1) AS max_gb,
       f.increment_by * t.block_size / 1024 / 1024 AS next_mb,
       f.online_status
FROM   dba_data_files f JOIN dba_tablespaces t ON t.tablespace_name = f.tablespace_name
ORDER  BY f.tablespace_name, f.file_id;
```

### 6.2. Cuánto puede reducirse cada archivo

```sql
SELECT f.file_id, f.file_name,
       CEIL(f.bytes / 1024 / 1024)                                       AS actual_mb,
       CEIL(NVL(MAX(e.block_id + e.blocks - 1), 1) * t.block_size / 1024 / 1024) AS minimo_mb
FROM   dba_data_files f
JOIN   dba_tablespaces t ON t.tablespace_name = f.tablespace_name
LEFT   JOIN dba_extents e ON e.file_id = f.file_id
WHERE  f.tablespace_name = 'APP_IDX'
GROUP  BY f.file_id, f.file_name, f.bytes, t.block_size;
```

```sql
ALTER DATABASE DATAFILE 12 RESIZE 18G;    -- hasta el mínimo calculado (con margen)
```

### 6.3. Mover un archivo en línea

```sql
ALTER DATABASE MOVE DATAFILE '/u02/oradata/ERP/app_idx01.dbf'
  TO '/u04/oradata/ERP/app_idx01.dbf';

-- A ASM
ALTER DATABASE MOVE DATAFILE '/u04/oradata/ERP/app_idx01.dbf' TO '+DATA';
```

El progreso se consulta en `V$SESSION_LONGOPS`. Durante el movimiento hay doble escritura y E/S adicional: conviene hacerlo fuera de las horas punta.

### 6.4. Archivo de datos que necesita recuperación

```text
SQL> ALTER DATABASE OPEN;
ORA-01113: file 7 needs media recovery
ORA-01110: data file 7: '/u02/oradata/ERP/app_data01.dbf'
```

```text
RMAN> RECOVER DATAFILE 7;
RMAN> ALTER DATABASE OPEN;
```

### 6.5. Validar la base y consultar bloques corruptos

```text
RMAN> VALIDATE CHECK LOGICAL DATABASE;
```

```sql
SELECT c.file#, c.block#, c.blocks, c.corruption_type, e.owner, e.segment_name
FROM   v$database_block_corruption c
LEFT   JOIN dba_extents e ON e.file_id = c.file#
                         AND c.block# BETWEEN e.block_id AND e.block_id + e.blocks - 1;
```

```text
RMAN> RECOVER CORRUPTION LIST;      -- recupera los bloques listados
```

### 6.6. `DBVERIFY` sobre un archivo

```bash
dbv file=/u02/oradata/ERP/app_data01.dbf blocksize=8192
```

```text
DBVERIFY - Verification complete
Total Pages Examined         : 3932160
Total Pages Processed (Data) : 2811402
Total Pages Failing   (Data) : 0
Total Pages Processed (Index): 803211
Total Pages Failing   (Index): 0
Total Pages Empty            : 211004
Total Pages Marked Corrupt   : 0
```

### 6.7. Archivos con peor tiempo de lectura

```sql
SELECT d.name, s.phyrds, s.phywrts,
       ROUND(s.readtim * 10 / NULLIF(s.phyrds, 0), 2) AS ms_por_lectura    -- READTIM en centésimas
FROM   v$filestat s JOIN v$datafile d ON d.file# = s.file#
ORDER  BY ms_por_lectura DESC NULLS LAST FETCH FIRST 10 ROWS ONLY;
```

### 6.8. Recrear un archivo temporal

```sql
ALTER TABLESPACE temp ADD TEMPFILE SIZE 32G AUTOEXTEND ON NEXT 1G MAXSIZE 64G;
ALTER DATABASE TEMPFILE '/u02/oradata/ERP/temp01.dbf' DROP INCLUDING DATAFILES;
```

---

## 7. Enfoque profesional DBA

- **Mantener un inventario** de los archivos (número, tablespace, tamaño, crecimiento, ubicación) y vigilar el almacenamiento subyacente.
- **Gestionar el crecimiento** con `AUTOEXTEND` y `MAXSIZE`, `DB_FILES` con margen y previsión de capacidad.
- **Reducir** solo tras comprobar la posición de las extensiones, y mover segmentos cuando haga falta.
- **Reubicar en línea** con `MOVE DATAFILE` o RMAN, planificando la E/S adicional.
- **Entender la coherencia** entre cabeceras y archivo de control (SCN, *fuzzy*) para interpretar `ORA-01113`, `ORA-01157` y similares.
- **Proteger la integridad**: sumas de verificación, validaciones periódicas, vigilancia de bloques corruptos y recuperación de bloques.
- **Analizar la E/S por archivo** para detectar puntos calientes o almacenamiento degradado.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `DB_FILES` alcanzado | `ORA-00059`; no se pueden añadir archivos hasta reiniciar | Valor con margen |
| `NEXT` muy pequeño | Muchas ampliaciones y esperas | Incrementos de cientos de MB o GB |
| Reducir un archivo con datos al final | `ORA-03297` | Mover segmentos primero |
| Mover con el SO un archivo abierto | Corrupción o pérdida de datos | `MOVE DATAFILE` en línea o procedimiento fuera de línea |
| `RENAME FILE` sin mover el archivo | `ORA-01157` al abrir | Copiar primero |
| Borrar un archivo de un tablespace OMF a mano | Inconsistencia | `DROP TABLESPACE` o `DROP DATAFILE` |
| Corrupción no detectada | Propagación a todas las copias | Validaciones periódicas |
| `DB_BLOCK_CHECKING` `FULL` sin medir | Sobrecarga de CPU | Probar el impacto |
| Archivos temporales enormes no dispersos | Espacio reservado innecesario | Tamaño y crecimiento adecuados |
| `NOARCHIVELOG` en producción | Pérdida de datos ante la pérdida de un archivo | `ARCHIVELOG` |

---

## 9. Resumen conceptual

- Los **archivos de datos** contienen los bloques de los segmentos de un tablespace; su **cabecera** guarda la identidad del archivo, el **SCN de *checkpoint*** y el estado *fuzzy*, y la gestión local añade **mapas de bits** de espacio.
- Se identifican por número **absoluto** (`FILE#`) y **relativo** (`RFILE#`, usado en los `ROWID`); un archivo *smallfile* llega a 32 GB y uno *bigfile* a 32 TB (con bloques de 8 KB); **`DB_FILES`** limita, de forma estática, cuántos puede abrir la instancia.
- Crecen con **`AUTOEXTEND`** (con `NEXT` y `MAXSIZE`) o **`RESIZE`**, y se reducen solo hasta la última extensión ocupada.
- Se **mueven en línea** con `ALTER DATABASE MOVE DATAFILE` (12.1+); `RENAME FILE` solo cambia el nombre registrado en el archivo de control.
- Pueden estar en línea, fuera de línea o necesitar **recuperación**; al abrir, sus cabeceras deben ser coherentes con el archivo de control (`ORA-01113` si no).
- Los **archivos temporales** no generan *redo*, no se copian y se recrean.
- La integridad se protege con **`DB_BLOCK_CHECKSUM`**, `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT`, **RMAN `VALIDATE`**, **`dbv`** y la recuperación de bloques; la E/S por archivo se analiza con `V$FILESTAT` y `V$IOSTAT_FILE`.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Data Files and Temp Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-data-files-and-temp-files.html)
- [Oracle Database 19c — Concepts: Physical Storage Structures](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/physical-storage-structures.html)
- [Oracle Database 19c — SQL Language Reference: ALTER DATABASE (`MOVE DATAFILE`, `RENAME FILE`, `DATAFILE ... RESIZE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-DATABASE.html)
- [Oracle Database 19c — Database Physical and Logical Limits](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/physical-database-limits.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Validating Database Files and Backups; Performing Block Media Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c — Utilities: DBVERIFY](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-dbverify-utility.html)
- [Oracle Database 19c — Reference: `DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT`, `DB_FILES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

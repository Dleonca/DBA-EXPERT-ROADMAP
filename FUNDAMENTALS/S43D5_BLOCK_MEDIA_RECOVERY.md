# Semana 43 · Día 5 — Backup y recuperación avanzada: Block media recovery

> **Etapa:** IV — Backups, recuperación y alta disponibilidad
> **Módulo:** Mes 10 — Backup y recuperación avanzada
> **Tema:** Block media recovery (recuperación de bloques)
> **Motor:** Oracle Database (referencia: 19c y 23ai; las diferencias por versión o licencia se indican cuando aplican)

---

## 1. Introducción

### 1.1 Definición

La **recuperación de bloques** (*block media recovery*, BMR) es la técnica de RMAN que **repara bloques de datos corruptos individuales** restaurando una versión sana de cada bloque desde una fuente válida (backup, image copy, flashback logs o standby) y aplicando el redo necesario **solo a esos bloques**, mientras la base de datos permanece **abierta** y el resto del datafile sigue disponible.

### 1.2 Propósito

- Reparar **corrupción física** localizada (unos pocos bloques) sin restaurar datafiles completos.
- Minimizar la **indisponibilidad**: solo los bloques afectados están inaccesibles durante la reparación.
- Reducir drásticamente el **tiempo de recuperación** frente a restaurar y recuperar un datafile de cientos de GB.

### 1.3 Importancia y contexto

La corrupción de bloques es uno de los incidentes más delicados: puede pasar desapercibida durante semanas, propagarse a los backups y aparecer de repente como errores de consulta. En el día 1 se presentó el mapa de escenarios; hoy se estudia el más fino de ellos. Esta capacidad no tiene equivalente nativo en PostgreSQL (S41D5), donde la corrupción de una tabla obliga a reindexar, extraer datos o restaurar el clúster.

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de corrupción de bloques

| Tipo | Descripción | Ejemplos de causa | ¿Reparable con BMR? |
|---|---|---|---|
| **Física** (*media corrupt*) | El bloque no es reconocible como bloque Oracle válido: checksum incorrecto, cabecera inválida, número de bloque o DBA incoherente, bloque a ceros | Errores de disco, controladora, firmware, memoria, capa de almacenamiento, escrituras perdidas (*lost writes*) | **Sí** (caso principal) |
| **Lógica** (*logical corrupt*) | El bloque tiene formato válido pero su contenido es incoherente: punteros de filas erróneos, entradas de índice inconsistentes, información de transacciones inválida | Errores de software, corrupción en memoria escrita a disco | Depende: si la corrupción no está en el redo, una versión anterior sana + redo puede repararla; si el redo propaga el error, no |
| **Por NOLOGGING** (*soft corrupt*) | Bloques modificados con una operación NOLOGGING y luego recuperados desde un backup anterior: el redo no contiene sus cambios | Operaciones `NOLOGGING` sin `FORCE LOGGING` | **No**: no existe redo que reconstruya el contenido; se requiere un backup posterior a la operación o recrear el objeto |

### 2.2 Cómo se detecta la corrupción

| Mecanismo | Cuándo |
|---|---|
| **Lectura por una sesión** | Al leer un bloque corrupto, la sesión recibe **`ORA-01578: ORACLE data block corrupted (file # n, block # m)`** junto con `ORA-01110` |
| **Checksums** (`DB_BLOCK_CHECKSUM`) | Oracle calcula un checksum al escribir el bloque y lo verifica al leerlo; `TYPICAL` (valor por defecto) para datafiles; `FULL` añade comprobaciones en memoria con más coste |
| **Comprobación de bloques** (`DB_BLOCK_CHECKING`) | Verificaciones lógicas al modificar bloques (por defecto `FALSE`, salvo para SYSTEM); coste de CPU |
| **RMAN `BACKUP`, `VALIDATE`** | Comprueba todos los bloques leídos; con `CHECK LOGICAL`, también la coherencia lógica |
| **`DBVERIFY` (`dbv`)** | Utilidad que verifica la estructura física de datafiles (en línea o fuera de línea) |
| **`ANALYZE ... VALIDATE STRUCTURE [CASCADE]`** | Comprueba la coherencia de tablas e índices |
| **Protección contra escrituras perdidas** (`DB_LOST_WRITE_PROTECT`) | Detecta escrituras que el almacenamiento confirmó pero no persistió (especialmente útil con Data Guard) |
| **Active Data Guard** | Detecta y repara automáticamente bloques corruptos (sección 3.3) |

Los bloques corruptos detectados por RMAN (backup, validate, recover) y por algunas otras operaciones se registran en **`V$DATABASE_BLOCK_CORRUPTION`**.

### 2.3 Principio de funcionamiento

```text
Bloque corrupto (file 7, block 18231)
        │
        ▼
1. Obtener una versión sana anterior del bloque
   (flashback logs → standby físico → image copy → backup set nivel 0/full)
        │
        ▼
2. Aplicar a ese bloque el redo generado desde esa versión hasta el presente
   (archived logs + online redo)
        │
        ▼
3. Escribir el bloque reparado en el datafile
```

Solo el bloque afectado está inaccesible durante el proceso; las demás filas y bloques del datafile, de la tabla y de la base de datos se usan normalmente.

---

## 3. Arquitectura y componentes

### 3.1 Fuentes de bloques sanos

RMAN busca una versión sana del bloque en este orden de preferencia:

1. **Flashback logs** (si Flashback Database está activado): contienen imágenes anteriores de bloques y suelen ser recientes, por lo que requieren poco redo.
2. **Standby físico** en tiempo real (con Active Data Guard).
3. **Image copies** de los datafiles.
4. **Backup sets** de nivel 0 o full.

Los **incrementales de nivel 1 no se usan** como fuente, porque solo contienen los bloques que cambiaron y no garantizan la presencia de cada bloque.

### 3.2 Requisitos

| Requisito | Motivo |
|---|---|
| Modo **ARCHIVELOG** | Se necesita el redo desde la versión sana hasta el presente |
| **Backups** (o image copies, flashback logs, standby) que contengan el bloque sano | Punto de partida |
| **Redo completo** (archived + online) desde la fuente | Llevar el bloque al presente |
| **Enterprise Edition** | Block media recovery es una funcionalidad de Enterprise Edition |
| Base de datos **montada o abierta** | La recuperación se hace normalmente con la base de datos abierta |

### 3.3 Reparación automática de bloques (Active Data Guard)

Con **Active Data Guard** (opción con licencia) y un standby físico en sincronización:

- Si el **primario** lee un bloque corrupto, solicita automáticamente la copia sana al standby y lo repara, sin intervención y de forma transparente para la sesión (que puede no llegar a ver el error).
- Si el **standby** detecta un bloque corrupto al aplicar redo, lo obtiene del primario.

Esta capacidad (*automatic block media repair*) es una de las razones principales para usar Active Data Guard en sistemas críticos.

### 3.4 Componentes relacionados

| Componente | Función |
|---|---|
| `RECOVER DATAFILE n BLOCK m [, ...]` | Recupera bloques concretos |
| `RECOVER CORRUPTION LIST` | Recupera todos los bloques registrados en `V$DATABASE_BLOCK_CORRUPTION` |
| `V$DATABASE_BLOCK_CORRUPTION` | Lista de bloques corruptos: `FILE#`, `BLOCK#`, `BLOCKS`, `CORRUPTION_CHANGE#`, `CORRUPTION_TYPE` |
| `V$BACKUP_CORRUPTION`, `V$COPY_CORRUPTION` | Corrupción encontrada en backups y copias |
| `DBA_EXTENTS` | Identificar el segmento al que pertenece un bloque |
| **`DBMS_REPAIR`** | Paquete para **marcar y saltar** bloques corruptos cuando no se pueden recuperar (último recurso, con pérdida de las filas afectadas) |

---

## 4. Funcionamiento interno

### 4.1 Procedimiento paso a paso

1. **Detección:** error `ORA-01578` en una aplicación o en el alert log; o resultados de `VALIDATE`.
2. **Inventario completo:** ejecutar `VALIDATE` (base de datos, tablespace o datafile, con `CHECK LOGICAL`) para registrar **todos** los bloques corruptos en `V$DATABASE_BLOCK_CORRUPTION`, no solo el que provocó el error.
3. **Identificación de los objetos afectados** (`DBA_EXTENTS`): ¿tabla, índice, LOB, undo, segmento temporal?
4. **Elección de la acción según el objeto:**
   - **Índice:** puede bastar con **reconstruirlo** (`ALTER INDEX ... REBUILD ONLINE` lee la tabla, no el índice corrupto; un `REBUILD` normal puede leer el índice viejo).
   - **Tabla, LOB, undo, otros:** block media recovery.
   - **Segmento libre** (bloque que no pertenece a ningún segmento): normalmente no requiere acción inmediata; se reformateará al reutilizarse (y desaparecerá de la vista al resolverse).
5. **Recuperación:** `RECOVER CORRUPTION LIST;` (o `RECOVER DATAFILE n BLOCK m`).
6. **Verificación:** `VALIDATE` de nuevo; `V$DATABASE_BLOCK_CORRUPTION` debe quedar vacía para esos bloques.
7. **Causa raíz:** revisar el almacenamiento (logs de la cabina, `dmesg`, controladoras, firmware), multipathing, memoria. Una corrupción física casi siempre tiene origen en la capa inferior.
8. **Comprobar los backups:** si el backup usado como fuente contenía el bloque corrupto, RMAN busca uno anterior; conviene validar los backups recientes (`RESTORE ... VALIDATE`).

### 4.2 Qué hace RMAN internamente

1. Lee la lista de bloques a reparar.
2. Para cada bloque, busca la fuente sana más reciente (flashback logs, standby, copia, backup).
3. Restaura el bloque en memoria y comprueba que es válido.
4. Determina el redo necesario desde el SCN de esa versión y lo obtiene (restaurando archived logs si es necesario).
5. Aplica **solo los registros de redo** que afectan a esos bloques.
6. Escribe los bloques en el datafile y los marca como reparados.

Si no encuentra una fuente sana o falta redo, la recuperación de esos bloques falla y deben considerarse otras opciones.

### 4.3 Cuando BMR no es posible

| Situación | Opciones |
|---|---|
| Corrupción por NOLOGGING | Recrear el objeto (volver a cargar los datos) o restaurar desde un backup posterior a la operación NOLOGGING |
| No existe backup sano del bloque (corrupto también en todos los backups) | Restaurar desde un backup más antiguo + redo completo; si tampoco, extraer los datos recuperables |
| Falta redo | Imposible llevar el bloque al presente: recuperación de datafile/tablespace incompleta (TSPITR) o pérdida de esas filas |
| Muchos bloques o el datafile completo | Restaurar y recuperar el datafile (o `SWITCH` a una image copy) |
| Bloque en índice | Reconstruir el índice |
| Necesidad de continuar sin las filas afectadas | `DBMS_REPAIR.SKIP_CORRUPT_BLOCKS` y extraer el resto de los datos (pérdida de filas); o `CREATE TABLE ... AS SELECT` evitando los bloques afectados |

---

## 5. Conceptos técnicos importantes

### 5.1 Parámetros de protección

| Parámetro | Valores | Efecto | Coste |
|---|---|---|---|
| `DB_BLOCK_CHECKSUM` | `OFF`, `TYPICAL` (por defecto), `FULL` | Checksum al escribir y verificación al leer; `FULL` añade verificación en memoria antes de modificar | `TYPICAL`: bajo; `FULL`: moderado |
| `DB_BLOCK_CHECKING` | `FALSE`/`OFF`, `LOW`, `MEDIUM`, `TRUE`/`FULL` | Comprobaciones lógicas de la estructura del bloque al modificarlo | Desde bajo hasta significativo (CPU) |
| `DB_LOST_WRITE_PROTECT` | `NONE`, `TYPICAL`, `FULL` (y opciones adicionales en versiones recientes) | Registra en el redo las versiones leídas de los bloques para detectar escrituras perdidas, comparando con el standby | Algo de redo adicional |
| `DB_ULTRA_SAFE` | `OFF`, `DATA_ONLY`, `DATA_AND_INDEX` | Fija valores altos de los anteriores de forma conjunta | Según configuración |

Oracle recomienda, como mínimo, `DB_BLOCK_CHECKSUM = TYPICAL` (nunca `OFF`) y valorar `DB_BLOCK_CHECKING` y `DB_LOST_WRITE_PROTECT` según el coste aceptable y la criticidad (especialmente en entornos Data Guard, dentro de las recomendaciones de *Maximum Availability Architecture*).

### 5.2 Identificar el segmento de un bloque

```sql
SELECT owner, segment_name, segment_type, partition_name
FROM   dba_extents
WHERE  file_id = :file#
  AND  :block# BETWEEN block_id AND block_id + blocks - 1;
```

Si no devuelve filas, el bloque está en espacio libre (o es una cabecera de archivo u otro bloque especial).

### 5.3 BMR frente a restaurar el datafile

| | Block media recovery | Restaurar y recuperar el datafile |
|---|---|---|
| Datos restaurados | Solo los bloques afectados | El archivo completo |
| Disponibilidad | Resto del datafile y de la tabla en línea | Datafile offline durante la operación |
| Redo aplicado | Solo para esos bloques (aunque se leen los logs necesarios) | Todo el redo del archivo |
| Tiempo | Normalmente minutos | Proporcional al tamaño del archivo y al redo |
| Requisitos | EE, ARCHIVELOG, fuente sana, redo | ARCHIVELOG, backup, redo |

### 5.4 Corrupción y backups

- RMAN **detiene** el backup si encuentra un bloque corrupto (salvo `SET MAXCORRUPT`); por tanto, una corrupción aparecerá en el siguiente backup como fallo, lo que también es un mecanismo de detección.
- Si se permite continuar con `MAXCORRUPT`, el backup contiene el bloque corrupto: sigue siendo útil para el resto de bloques, pero no como fuente para ese bloque.
- Validar periódicamente (`BACKUP VALIDATE CHECK LOGICAL DATABASE`) permite detectar la corrupción **antes** de que una sesión la encuentre y antes de que los backups sanos salgan de la retención.

### 5.5 Corrupción en el standby y en el primario

En Data Guard, primario y standby tienen copias físicas independientes de los datafiles: una corrupción física en el almacenamiento del primario normalmente **no** se propaga al standby (el redo transporta cambios, no bloques dañados). Esto convierte al standby en una fuente excelente de bloques sanos, tanto para la reparación automática de Active Data Guard como para `RESTORE ... FROM SERVICE` (día 2).

---

## 6. Ejemplos ilustrativos

### 6.1 Error en una sesión

```text
SQL> SELECT SUM(importe) FROM ventas.pedidos WHERE fecha >= DATE '2026-01-01';
ERROR at line 1:
ORA-01578: ORACLE data block corrupted (file # 7, block # 18231)
ORA-01110: data file 7: '+DATA/ORCL/DATAFILE/ventas_hist.288.1150300001'
```

**Qué representa:** la consulta necesitó leer el bloque 18231 del datafile 7, cuya verificación falló. El resto de la tabla es legible, pero cualquier consulta que necesite ese bloque fallará.

### 6.2 Inventario de bloques corruptos

```text
RMAN> VALIDATE CHECK LOGICAL DATAFILE 7;

File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
7    FAILED 0              10221        4194304         92118830
  File Name: +DATA/ORCL/DATAFILE/ventas_hist.288.1150300001
  Block Type Blocks Failing Blocks Processed
  ---------- -------------- ----------------
  Data       3              3818210
  Index      0              352110
  Other      0              13763
```

```sql
SELECT file#, block#, blocks, corruption_change#, corruption_type
FROM   v$database_block_corruption;
```

```text
FILE#  BLOCK#  BLOCKS CORRUPTION_CHANGE# CORRUPTION_TYPE
----- ------- ------- ------------------ ---------------
    7   18231       2                  0 CHECKSUM
    7  902114       1                  0 CORRUPT
```

**Interpretación:** hay tres bloques corruptos (dos contiguos a partir del 18231 y uno en el 902114), físicamente (`CHECKSUM` y `CORRUPT`). `CORRUPTION_CHANGE#` igual a 0 indica corrupción de medios (física); un valor distinto de cero corresponde a corrupción lógica e indica el SCN en que se detectó. Desde 12.2, los bloques afectados por operaciones NOLOGGING se registran aparte, en `V$NONLOGGED_BLOCK`.

### 6.3 Identificar los objetos afectados

```sql
SELECT c.block#, e.owner, e.segment_name, e.segment_type
FROM   v$database_block_corruption c
LEFT   JOIN dba_extents e
       ON e.file_id = c.file#
      AND c.block# BETWEEN e.block_id AND e.block_id + e.blocks - 1;
```

```text
BLOCK#  OWNER   SEGMENT_NAME          SEGMENT_TYPE
------- ------- --------------------- ------------
  18231 VENTAS  PEDIDOS               TABLE
 902114 VENTAS  PEDIDOS_FECHA_IDX     INDEX
```

**Interpretación:** los bloques 18231–18232 pertenecen a la tabla (requieren BMR) y el 902114 a un índice (puede bastar con reconstruirlo, o incluirlo también en la recuperación de bloques).

### 6.4 Recuperación de todos los bloques registrados

```text
RMAN> RECOVER CORRUPTION LIST;

Starting recover at 19-DEC-26
using channel ORA_DISK_1
searching flashback logs for block images until SCN 92118830
finished flashback log search, restored 3 blocks

starting media recovery
media recovery complete, elapsed time: 00:00:21
Finished recover at 19-DEC-26
```

**Qué representa:** RMAN encontró versiones sanas de los tres bloques en los flashback logs (la fuente preferida, por ser la más reciente), aplicó el redo necesario y terminó en 21 segundos, con la base de datos abierta durante todo el proceso.

### 6.5 Recuperación de bloques concretos desde backups

```text
RMAN> RECOVER DATAFILE 7 BLOCK 18231, 18232;

Starting recover at 19-DEC-26
channel ORA_DISK_1: restoring block(s)
channel ORA_DISK_1: specifying block(s) to restore from backup set
restoring blocks of datafile 00007
channel ORA_DISK_1: reading from backup piece /backup/ORCL/ORCL_20261214_3q3c1a2p_1_1
channel ORA_DISK_1: restored block(s) from backup piece 1
channel ORA_DISK_1: block restore complete, elapsed time: 00:00:48

starting media recovery
archived log for thread 1 with sequence 1376 is already on disk as file ...
...
media recovery complete, elapsed time: 00:03:12
Finished recover at 19-DEC-26
```

**Qué representa:** sin flashback logs, RMAN tomó los bloques del nivel 0 del día 14 y aplicó cinco días de redo, pero solo a esos dos bloques. El tiempo está dominado por la lectura del redo.

### 6.6 Verificación posterior

```text
RMAN> VALIDATE DATAFILE 7;
...
File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
7    OK     0              10221        4194304         92131002
```

```sql
SELECT COUNT(*) FROM v$database_block_corruption;
--  0
```

**Qué representa:** el datafile ya no tiene bloques corruptos y la vista queda vacía. Siguiente paso: investigar la causa en el almacenamiento.

### 6.7 Configuración preventiva

```sql
ALTER SYSTEM SET db_block_checksum     = TYPICAL SCOPE = BOTH;
ALTER SYSTEM SET db_block_checking     = MEDIUM  SCOPE = BOTH;
ALTER SYSTEM SET db_lost_write_protect = TYPICAL SCOPE = BOTH;
ALTER DATABASE FORCE LOGGING;
```

```text
-- Validación semanal programada
RMAN> BACKUP VALIDATE CHECK LOGICAL DATABASE ARCHIVELOG ALL;
```

**Qué representa:** detección temprana de corrupción física y lógica, protección frente a escrituras perdidas, eliminación del riesgo de bloques irrecuperables por NOLOGGING y validación periódica de toda la base de datos. El coste de `DB_BLOCK_CHECKING = MEDIUM` debe evaluarse en pruebas de rendimiento antes de aplicarlo en producción.

### 6.8 Último recurso: saltar bloques irrecuperables

```sql
-- Solo si no existe ninguna fuente sana ni redo para reparar el bloque
BEGIN
  DBMS_REPAIR.SKIP_CORRUPT_BLOCKS(
    schema_name => 'VENTAS',
    object_name => 'PEDIDOS',
    object_type => DBMS_REPAIR.TABLE_OBJECT,
    flags       => DBMS_REPAIR.SKIP_FLAG);
END;
/
-- Las consultas omitirán los bloques marcados (y sus filas): extraer los datos legibles
CREATE TABLE ventas.pedidos_rescate AS SELECT * FROM ventas.pedidos;
```

**Qué representa:** las filas de los bloques corruptos **se pierden**; el resto se rescata para reconstruir la tabla. Antes de marcar los bloques (`DBMS_REPAIR.CHECK_OBJECT` y `FIX_CORRUPT_BLOCKS`) se requiere una tabla de reparación. Es una medida excepcional, documentada y acordada con los responsables de los datos.

---

## 7. Comparación con PostgreSQL

| Aspecto | Oracle | PostgreSQL |
|---|---|---|
| Detección | Checksums (`DB_BLOCK_CHECKSUM`), `DB_BLOCK_CHECKING`, RMAN `VALIDATE`, `dbv`, lost-write protection | Checksums de datos (opcionales hasta PG 17, por defecto en PG 18), `amcheck`/`pg_amcheck`, verificación en `pg_basebackup` |
| Registro de bloques corruptos | `V$DATABASE_BLOCK_CORRUPTION` | Errores en el log; sin vista equivalente |
| Reparación de bloques individuales | **Block media recovery** con la BD abierta | No existe: `REINDEX` para índices; para tablas, PITR en auxiliar + extracción, o rescate con `zero_damaged_pages` |
| Reparación automática desde réplica | Active Data Guard | No nativa |
| Saltar bloques irrecuperables | `DBMS_REPAIR` | `zero_damaged_pages` (pone a cero la página en memoria) |

---

## 8. Enfoque profesional DBA

- **Detectar pronto:** checksums activos, validación periódica con `CHECK LOGICAL`, supervisión del alert log y de `V$DATABASE_BLOCK_CORRUPTION`.
- **Inventariar todo** antes de reparar: un `ORA-01578` puede ser la punta de varios bloques afectados.
- **Elegir la acción por tipo de objeto:** reconstruir índices; BMR para tablas, LOBs y undo; ignorar temporalmente bloques en espacio libre.
- **Priorizar fuentes recientes** (flashback logs, standby) para minimizar el redo; mantener backups de nivel 0 o image copies suficientes.
- **Activar FORCE LOGGING** para evitar corrupción irrecuperable por NOLOGGING.
- **Considerar Active Data Guard** en sistemas críticos por la reparación automática de bloques.
- **Investigar la causa raíz** con los equipos de almacenamiento y sistemas: la corrupción física suele repetirse si no se corrige el origen.
- **Validar los backups** tras un incidente de corrupción.
- **Reservar `DBMS_REPAIR`** para cuando no haya alternativa, con acuerdo explícito sobre la pérdida de datos.

---

## 9. Consideraciones técnicas

- **Requiere Enterprise Edition**, modo ARCHIVELOG y redo completo desde la fuente.
- **No repara corrupción por NOLOGGING** (no hay redo con el contenido).
- **Los incrementales de nivel 1 no sirven** como fuente de bloques.
- **Bloques en índices** suelen resolverse mejor con `REBUILD ONLINE`.
- **Bloques en espacio libre** no requieren reparación inmediata.
- **Si los backups también contienen el bloque corrupto**, hay que recurrir a backups más antiguos (y más redo).
- **Corrupción recurrente** indica un problema de infraestructura no resuelto.
- **`DB_BLOCK_CHECKING`** y `DB_BLOCK_CHECKSUM = FULL` tienen coste de CPU: evaluar antes de activar.
- **Active Data Guard** es una opción de licencia adicional.

---

## 10. Resumen conceptual

- La **block media recovery** repara bloques corruptos individuales restaurando una versión sana y aplicando el redo solo a esos bloques, con la base de datos **abierta**.
- Repara principalmente **corrupción física**; no puede reparar la **corrupción por NOLOGGING**.
- Fuentes de bloques sanos, por preferencia: **flashback logs**, **standby** (Active Data Guard), **image copies**, **backups nivel 0/full**.
- Se ejecuta con **`RECOVER DATAFILE n BLOCK m`** o **`RECOVER CORRUPTION LIST`**, a partir de **`V$DATABASE_BLOCK_CORRUPTION`**, que se alimenta con **`VALIDATE`** y los backups.
- Requiere **Enterprise Edition**, **ARCHIVELOG** y redo completo.
- La prevención (checksums, `DB_BLOCK_CHECKING`, lost-write protection, FORCE LOGGING, validación periódica) y la investigación de la causa raíz son parte esencial del proceso.
- Con **Active Data Guard**, la reparación puede ser **automática**.

---

## 11. Referencias y documentación

- [Oracle Database 19c Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/) — capítulos *Performing Block Media Recovery* y *Validating Database Files and Backups*
- [Oracle Database 19c Backup and Recovery Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/) — entradas *RECOVER* (blockObject, `CORRUPTION LIST`) y *VALIDATE*
- [Oracle Database 19c Reference — DB_BLOCK_CHECKSUM, DB_BLOCK_CHECKING, DB_LOST_WRITE_PROTECT, V$DATABASE_BLOCK_CORRUPTION](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c Administrator's Guide — Repairing Corrupted Data (DBMS_REPAIR)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c Utilities — DBVERIFY](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
- [Oracle Data Guard Concepts and Administration — Automatic Block Media Repair](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)
- [Oracle Maximum Availability Architecture (MAA)](https://www.oracle.com/database/technologies/high-availability/maa.html)
- [Oracle Database 23ai Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)

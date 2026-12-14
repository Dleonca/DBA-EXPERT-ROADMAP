# El *redo* por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** los *redo logs* como estructura administrada (grupos, miembros, hilos, estados, cambios de grupo, archivado, `NOLOGGING`, dimensionamiento, esperas) se estudiaron en [S20D4](S20D4_REDO_LOGS.md); el *redo buffer*, sus hebras y la escritura de LGWR, en [S31D4](S31D4_REDO_BUFFER.md); la recuperación de la instancia desde la administración, en [S19D4](S19D4_STARTUP_SHUTDOWN.md) (sección 3.2); el *undo* y su relación con el *redo*, en [S33D1](S33D1_UNDO_INTERNALS.md). Este documento estudia el *redo* **como formato y como mecanismo de recuperación**: la **estructura de un registro** (cabecera, RBA, SCN, vectores de cambio con su capa y código de operación); los **vectores** de una operación típica (datos, *undo*, cabecera de *undo*, índices); la relación **SCN–RBA**; las **cabeceras** de los archivos de *redo*; el *redo* de las operaciones **sin registro**; el ***checkpoint* incremental** (RBA baja y alta de cada búfer, cola de *checkpoint*) y su relación con el tiempo de recuperación; la **recuperación de la instancia** en dos fases (*roll forward* y *roll back*) y su paralelismo; la **recuperación de medios** y de **bloques**; la lectura del *redo* con **LogMiner**; y el **volcado** del *redo* para diagnóstico. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El *redo* es la memoria del pasado reciente de la base: con él, Oracle puede **reconstruir** cualquier cambio confirmado aunque el bloque modificado no llegara al disco, y la tecnología de Data Guard, GoldenGate o LogMiner lo **reinterpreta** para replicar o auditar cambios.

Desde el punto de vista del rendimiento y de la recuperación, conocer su formato y su uso permite:

- estimar **cuánto *redo*** genera una operación y por qué (cada índice, el *undo*, la cabecera de *undo*);
- entender **cuánto tardará** una recuperación de instancia y qué controla ese tiempo;
- interpretar los **mensajes** de la recuperación en el registro de alertas;
- saber qué ocurre con las operaciones **`NOLOGGING`** en una restauración;
- leer el *redo* con **LogMiner** para investigar cambios.

---

## 2. Fundamentos y conceptos

### 2.1. Registro de *redo*

| Parte | Contenido |
| --- | --- |
| **Cabecera del registro** | Longitud, **RBA** (*redo byte address*: secuencia del archivo de *redo* + bloque + byte), **SCN** (y subSCN), indicadores |
| **Vectores de cambio** (*change vectors*) | Uno o varios cambios atómicos sobre **bloques**: cada vector indica el bloque (DBA), la **versión** esperada del bloque (para comprobar el orden), la **capa** y el **código de operación** (*layer.opcode*), y los datos del cambio |

| Capas habituales (orientativas) | Operaciones |
| --- | --- |
| 5.x | Gestión del *undo* (5.1 registro de *undo*, 5.2 cabecera de *undo* / inicio de transacción, 5.4 confirmación) |
| 10.x | Índices (10.2 insertar entrada en hoja...) |
| 11.x | Filas de tablas (11.2 insertar, 11.3 borrar, 11.5 actualizar, 11.19 actualización de varias filas...) |
| 13.x, 14.x | Gestión de segmentos y extensiones |
| 19.x | Cargas directas / bloques completos |
| 24.x | DDL (*supplemental logging* / LogMiner) |

(Las capas y códigos no forman parte de la documentación oficial de usuario; se citan como referencia para leer volcados.)

### 2.2. Vectores de una operación típica

```text
UPDATE de una fila de una tabla con 2 índices, cambiando una columna indexada:
  Registro de redo (atómico):
    CV 5.2   cabecera del segmento de undo: inicio de la transacción (si es el primer cambio)
    CV 5.1   bloque de undo: registro con el valor anterior de la fila
    CV 11.5  bloque de datos: actualización de la fila (con ITL y byte de bloqueo)
  Registro(s) siguientes:
    CV 5.1 + CV 10.x  undo y cambio del índice afectado (borrar entrada antigua, insertar nueva)
  En la confirmación:
    CV 5.4   confirmación (slot de la tabla de transacciones con su SCN)
```

| Consecuencia | Detalle |
| --- | --- |
| El *undo* genera *redo* | Cada cambio produce al menos dos vectores (datos y *undo*): el *undo* debe ser recuperable |
| Cada índice multiplica | Mantenimiento de índices = vectores adicionales (y su *undo*) |
| Atomicidad | Los vectores de un registro se aplican juntos en la recuperación |
| `redo entries` frente a `redo size` | Número de registros y bytes ([S31D4](S31D4_REDO_BUFFER.md), sección 3.2) |

### 2.3. SCN y RBA

| Concepto | Detalle |
| --- | --- |
| **SCN** | Reloj lógico de la base (48 bits): orden de los cambios y de las confirmaciones; se incrementa con las confirmaciones y otros eventos |
| **RBA** | Posición física en el *redo*: secuencia del archivo, bloque de *redo* y byte |
| Relación | Cada registro tiene ambos; los *checkpoints* se expresan en RBA (posición física) y SCN |
| Encarnaciones | Tras `RESETLOGS`, las secuencias vuelven a 1 en una nueva encarnación ([S19D4](S19D4_STARTUP_SHUTDOWN.md), sección 4.2) |
| Funciones | `DBMS_FLASHBACK.GET_SYSTEM_CHANGE_NUMBER`, `V$DATABASE.CURRENT_SCN`, `SCN_TO_TIMESTAMP`, `TIMESTAMP_TO_SCN` |

### 2.4. Cabecera de los archivos de *redo*

| Contenido | Uso |
| --- | --- |
| Hilo, secuencia, SCN bajo (primer cambio) y SCN siguiente (*next SCN*) | Saber qué rango de cambios contiene cada archivo (`V$LOG.FIRST_CHANGE#`, `NEXT_CHANGE#`; `V$ARCHIVED_LOG`) |
| Tamaño de bloque de *redo* | 512 o 4096 bytes |
| Identidad de la base y encarnación | Evitar aplicar *redo* de otra base |

### 2.5. *Redo* de las operaciones sin registro

| Operación `NOLOGGING` (cargas directas, `CREATE TABLE AS SELECT`, `CREATE INDEX` con `NOLOGGING`) | *Redo* generado |
| --- | --- |
| Bloques de datos cargados | **No** se registran |
| Diccionario, asignación de espacio | Sí |
| **Registro de invalidación** | Sí: marca los rangos de bloques como "no recuperables" |
| En una recuperación de medios | Esos bloques quedan marcados como **corruptos lógicamente** (`ORA-01578` + `ORA-26040: Data block was loaded using the NOLOGGING option`) |
| Protección | `FORCE LOGGING` ([S20D4](S20D4_REDO_LOGS.md), sección 2.7) |

---

## 3. Arquitectura y componentes

### 3.1. *Checkpoint* incremental

| Elemento | Detalle |
| --- | --- |
| **RBA baja** de un búfer (*low RBA*) | RBA del **primer** cambio desde que el búfer se ensució |
| RBA alta (*high RBA*) | RBA del **último** cambio |
| **Cola de *checkpoint*** | Búferes sucios ordenados por RBA baja ([S31D2](S31D2_BUFFER_CACHE.md), sección 2.3) |
| ***Checkpoint* incremental** | DBWn escribe continuamente desde la cabeza de la cola; cada pocos segundos, CKPT anota en el **archivo de control** la RBA baja del búfer más antiguo aún sucio: la **posición del *checkpoint*** |
| Significado | Todo cambio anterior a esa posición ya está en los archivos de datos: la recuperación de la instancia empieza ahí |
| Control | **`FAST_START_MTTR_TARGET`**: Oracle ajusta la agresividad de DBWn para que la recuperación estimada no supere ese tiempo ([S18D3](S18D3_PROCESOS_BACKGROUND.md), sección 2.4) |
| Estimación | `V$INSTANCE_RECOVERY`: `TARGET_MTTR`, `ESTIMATED_MTTR`, `RECOVERY_ESTIMATED_IOS`, `ACTUAL_REDO_BLKS`, `TARGET_REDO_BLKS`, `OPTIMAL_LOGFILE_SIZE` |
| *Checkpoints* completos | Además: cambio de grupo (*checkpoint* del grupo), `ALTER SYSTEM CHECKPOINT`, parada, copias en caliente, operaciones de tablespace |

### 3.2. Recuperación de la instancia

| Fase | Detalle |
| --- | --- |
| Detección | Al abrir, el archivo de control indica que los archivos de datos no se cerraron limpiamente |
| **Fase 1: *roll forward* (*cache recovery*)** | Leer el *redo* en línea desde la **posición del *checkpoint*** hasta el final; aplicar los vectores a los bloques cuya versión sea anterior (comprobando la versión del bloque); incluye el *redo* del *undo*, de modo que el *undo* de las transacciones no confirmadas también se reconstruye |
| Dos pasadas de lectura (10g+) | Una primera lectura del *redo* identifica qué bloques necesitan recuperación (y con *redo* de qué rango); la segunda aplica solo lo necesario, leyendo cada bloque una vez |
| Paralelismo | La aplicación del *redo* se reparte entre procesos de recuperación (paralelismo según la CPU, `RECOVERY_PARALLELISM`) |
| Apertura | La base se **abre** al terminar el *roll forward* |
| **Fase 2: *roll back* (*transaction recovery*)** | Las transacciones no confirmadas se revierten con su *undo* **en segundo plano** (SMON, *fast-start parallel rollback*); los bloques que una sesión necesite se revierten bajo demanda |
| Mensajes | `Beginning crash recovery of 1 threads`, `Started redo scan`, `Completed redo scan ... N data blocks need recovery`, `Started redo application`, `Completed redo application`, `Completed crash recovery at ...` ([S19D4](S19D4_STARTUP_SHUTDOWN.md), ejemplo 6.5) |

### 3.3. Recuperación de medios y de bloques

| Tipo | Detalle |
| --- | --- |
| **De medios** | A partir de copias restauradas: aplicar *redo* **archivado** y en línea desde el SCN de la copia; completa o incompleta (a un punto) |
| **De bloques** (*block media recovery*, RMAN) | Restaurar solo los bloques corruptos de una copia y aplicarles el *redo* correspondiente, con el archivo en línea ([S20D2](S20D2_DATAFILES.md), ejemplo 6.5) |
| Data Guard | La *standby* aplica continuamente el *redo* del primario (recuperación de medios gestionada, MRP) |
| Requisito | Cadena **completa** de *redo* desde la copia: un hueco impide la recuperación completa |

### 3.4. LogMiner

| Aspecto | Detalle |
| --- | --- |
| Qué hace | Lee archivos de *redo* (en línea o archivados) y reconstruye las operaciones como SQL (`SQL_REDO`) y su inverso (`SQL_UNDO`) |
| Requisitos | *Logging* suplementario mínimo (`ALTER DATABASE ADD SUPPLEMENTAL LOG DATA`) para identificar filas; diccionario (en línea, en el *redo* o en un archivo plano) |
| Uso | Investigar quién cambió qué y cuándo (cuando no había auditoría), recuperar datos borrados, analizar el volumen de cambios por objeto |
| Interfaz | `DBMS_LOGMNR.ADD_LOGFILE`, `START_LOGMNR`, vista `V$LOGMNR_CONTENTS` |
| Limitaciones | Ciertos tipos de datos u operaciones no se reconstruyen; coste de CPU en volúmenes grandes |

---

## 4. Funcionamiento interno

### 4.1. Por qué el tiempo de recuperación depende de la posición del *checkpoint*

```text
Redo en línea:  [ ...... | posición del checkpoint (RBA baja más antigua sucia) ............... fin del redo ]
                           └──────────────── redo a leer y aplicar en el roll forward ─────────────┘
Cuanto más agresivo es DBWn (FAST_START_MTTR_TARGET bajo) → posición más reciente → menos redo que aplicar,
pero más escrituras de DBWn durante el funcionamiento normal.
```

### 4.2. Volcado del *redo* (diagnóstico)

```sql
-- Volcar un rango de un archivo de redo a la traza de la sesión (entorno de pruebas o caso de Soporte)
ALTER SYSTEM DUMP LOGFILE '/u02/oradata/ERP/redo03a.log' SCN MIN 88123100 SCN MAX 88123160;
```

```text
REDO RECORD - Thread:1 RBA: 0x00ac2b.0000a1b2.0010 LEN: 0x01f4 VLD: 0x01 CON_UID: 0
SCN: 0x0000000005409e2e SUBSCN:  1 12/14/2026 10:02:14
CHANGE #1 CON_ID:3 TYP:0 CLS:31 AFN:5 DBA:0x01401c8f OBJ:4294967295 SCN:0x0000000005409e1a SEQ:1 OP:5.2
ktudh redo: slt: 0x000c sqn: 0x00000fb5 flg: 0x0012 siz: 160 fbi: 0
CHANGE #2 CON_ID:3 TYP:0 CLS:32 AFN:5 DBA:0x01401c8f OBJ:4294967295 ... OP:5.1
ktudb redo: siz: 160 spc: 4320 flg: 0x0012 seq: 0x0214 rec: 0x02 ...
CHANGE #3 CON_ID:3 TYP:2 CLS:1 AFN:7 DBA:0x01c003fe OBJ:88211 ... OP:11.5
KTB Redo op: 0x11  ver: 0x01 compat bit: 4 ... itl: 2 ... col  1: [ 3]  c2 02 15
```

(Formato ilustrativo: cada `CHANGE` es un vector; `OP` indica capa y operación; `slt`/`sqn` son el *slot* y la secuencia de la tabla de transacciones; `itl` la entrada de la ITL del bloque.)

---

## 5. Conceptos técnicos importantes

### 5.1. Reducir el *redo* generado

| Origen | Reducción |
| --- | --- |
| Índices innecesarios | Menos vectores por DML |
| Actualizaciones que no cambian nada | Condición `WHERE col <> nuevo` (Oracle registra la actualización aunque el valor sea igual) |
| Cargas masivas | Cargas directas (`APPEND`) con `NOLOGGING` **solo** si se asume la copia posterior y no hay Data Guard |
| Tablas temporales | `TEMP_UNDO_ENABLED` (sin *redo* del *undo* temporal) ([S20D5](S20D5_UNDO.md), sección 2.4) |
| Filas grandes actualizadas parcialmente | Solo se registran las columnas modificadas (pero las cadenas largas completas) |
| Muchas confirmaciones pequeñas | Desperdicio de bloques de *redo* ([S31D4](S31D4_REDO_BUFFER.md)) |

### 5.2. *Redo* de Oracle frente al WAL de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S29D1](S29D1_WAL.md), [S29D5](S29D5_RECOVERY_INTERNALS.md)) |
| --- | --- | --- |
| Unidad | Registro con vectores de cambio por bloque | Registro con referencias a bloques y gestor de recursos |
| *Undo* | Protegido por el propio *redo* | No hay *undo* |
| Imágenes completas | No (salvo copias en caliente fuera de RMAN) | Tras cada *checkpoint* |
| *Checkpoint* | Incremental continuo (RBA baja) + completos | Completo periódico |
| Recuperación | *Roll forward* (paralelo) + *roll back* en segundo plano | Solo *redo* (un proceso, con precarga) |
| Lectura lógica del registro | LogMiner | Decodificación lógica (`pg_logical`, *slots*) |
| Control del tiempo de recuperación | `FAST_START_MTTR_TARGET` | `checkpoint_timeout`, `max_wal_size` |

---

## 6. Ejemplos ilustrativos

### 6.1. Estado del *checkpoint* incremental y MTTR

```sql
SELECT target_mttr, estimated_mttr, recovery_estimated_ios, actual_redo_blks, target_redo_blks,
       optimal_logfile_size
FROM   v$instance_recovery;
```

### 6.2. *Redo* por tipo de operación en una sesión (prueba)

```sql
SELECT n.name, s.value FROM v$mystat s JOIN v$statname n USING (statistic#)
WHERE  n.name IN ('redo size', 'redo entries', 'undo change vector size', 'db block changes');
UPDATE app.pedidos SET estado = 'CERRADO' WHERE fecha < DATE '2025-01-01';
-- repetir: comparar 'redo size' con 'undo change vector size' (parte del redo que protege el undo)
ROLLBACK;
```

### 6.3. SCN y tiempo

```sql
SELECT current_scn, SCN_TO_TIMESTAMP(current_scn) AS ahora FROM v$database;
SELECT TIMESTAMP_TO_SCN(SYSTIMESTAMP - INTERVAL '1' HOUR) AS scn_hace_una_hora FROM dual;
```

### 6.4. Rango de SCN de los archivos de *redo*

```sql
SELECT sequence#, first_change#, next_change#, first_time, status FROM v$log ORDER BY sequence#;
SELECT sequence#, first_change#, next_change#, completion_time FROM v$archived_log
WHERE  first_time > SYSDATE - 1/24 ORDER BY sequence#;
```

### 6.5. LogMiner sobre un archivado

```sql
BEGIN
  DBMS_LOGMNR.ADD_LOGFILE('/u03/fra/ERP/archivelog/2026_12_14/o1_mf_1_44523_.arc', DBMS_LOGMNR.NEW);
  DBMS_LOGMNR.START_LOGMNR(options => DBMS_LOGMNR.DICT_FROM_ONLINE_CATALOG);
END;
/
SELECT scn, timestamp, username, operation, seg_owner, seg_name, sql_redo
FROM   v$logmnr_contents
WHERE  seg_owner = 'APP' AND seg_name = 'PEDIDOS' AND operation IN ('UPDATE', 'DELETE')
AND    ROWNUM <= 20;
EXEC DBMS_LOGMNR.END_LOGMNR;
```

### 6.6. Bloques no recuperables por `NOLOGGING`

```sql
SELECT file#, unrecoverable_change#, unrecoverable_time FROM v$datafile WHERE unrecoverable_time IS NOT NULL;
-- Tras restaurar y recuperar: RMAN> VALIDATE ... detecta los bloques; ORA-26040 al leerlos
```

---

## 7. Enfoque profesional DBA

- **Conocer el formato** del *redo* (registros, vectores, capas y operaciones, RBA, SCN) para estimar el *redo* de las operaciones y leer volcados.
- **Entender que el *undo* genera *redo*** y que cada índice lo multiplica.
- **Comprender el *checkpoint* incremental** y su relación con `FAST_START_MTTR_TARGET` y el tiempo de recuperación.
- **Conocer las dos fases** de la recuperación de la instancia (apertura tras el *roll forward*, reversión en segundo plano).
- **Tratar `NOLOGGING`** como una decisión con consecuencias en la recuperación.
- **Usar LogMiner** para investigar cambios cuando no hay auditoría.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `NOLOGGING` sin copia posterior | Bloques irrecuperables | `FORCE LOGGING` o copia tras la carga |
| `FAST_START_MTTR_TARGET` muy bajo | Más escrituras de DBWn | Equilibrio con el objetivo de recuperación |
| Volcados de *redo* en producción | Trazas enormes | Rangos acotados, en pruebas |
| LogMiner sin *logging* suplementario | Filas no identificables | Activarlo de antemano |
| Huecos en el *redo* archivado | Recuperación incompleta | Vigilancia del archivado y copias |

---

## 9. Resumen conceptual

- Un registro de *redo* tiene una cabecera (**RBA**, **SCN**) y **vectores de cambio** por bloque (DBA, versión, capa y operación, datos); un DML genera vectores de datos, de **_undo_**, de cabecera de *undo* y de **índices**.
- El **SCN** ordena lógicamente los cambios y la **RBA** los sitúa físicamente; las cabeceras de los archivos de *redo* indican su rango de SCN.
- Las operaciones **`NOLOGGING`** registran solo invalidaciones: sus bloques no se recuperan desde el *redo*.
- El ***checkpoint* incremental** avanza con la **RBA baja** del búfer sucio más antiguo; `FAST_START_MTTR_TARGET` controla cuánto *redo* habría que aplicar.
- La **recuperación de la instancia** hace un ***roll forward*** (en dos pasadas y en paralelo) y abre la base; la **reversión** se hace en segundo plano; la recuperación de **medios** y de **bloques** usa el *redo* archivado.
- **LogMiner** reconstruye las operaciones como SQL; los **volcados** muestran la estructura interna para diagnóstico.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Overview of the Online Redo Log; Database Checkpoints; Instance Recovery](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- [Oracle Database 19c — Backup and Recovery User's Guide: Database Recovery Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning Instance Recovery Performance (FAST_START_MTTR_TARGET)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Utilities: Using LogMiner to Analyze Redo Log Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/oracle-logminer-utility.html)
- [Oracle Database 19c — Reference: `V$INSTANCE_RECOVERY`, `V$LOG`, `V$ARCHIVED_LOG`, `V$LOGMNR_CONTENTS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

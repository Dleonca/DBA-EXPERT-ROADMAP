# El *undo* por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** el papel del *undo* en MVCC y su comparación con PostgreSQL se estudiaron en [S11D3](S11D3_MVCC.md); su administración (gestión automática, tablespace, estados de las extensiones, retención, `V$UNDOSTAT`, `ORA-01555` y `ORA-30036`, *undo* local y temporal, reversiones grandes) en [S20D5](S20D5_UNDO.md); la generación de *redo* para el *undo* y el *In-Memory Undo*, en [S31D4](S31D4_REDO_BUFFER.md). Este documento estudia la **estructura interna** del *undo*: la **cabecera del segmento** con la **tabla de transacciones** (*slots*, secuencias de reutilización) y el mapa de extensiones; los **bloques de *undo*** y los **registros** que contienen; el **identificador de transacción** (XID) y la **dirección de *undo*** (UBA); el encadenamiento de registros por transacción y por bloque; la **ITL** de los bloques de datos como puente entre los datos y el *undo*; el **ciclo de vida** de una transacción en el *undo* (inicio, cambios, confirmación rápida, reversión); la gestión automática de **segmentos** (puesta en línea, robo de extensiones, reutilización); las **esperas** asociadas; y las herramientas de inspección. La lectura consistente que usa estas estructuras se estudia en [S33D3](S33D3_CONSISTENCIA_LECTURA.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

En la Etapa II se administró el *undo* como un recurso: tamaño, retención, errores. Para entender los problemas de rendimiento que involucran al *undo* —lecturas consistentes costosas, `ORA-01555` inesperados, contención en la asignación de transacciones, reversiones que tardan horas— hay que conocer sus **estructuras**:

- Cada transacción ocupa un ***slot*** en la **tabla de transacciones** de un segmento de *undo*.
- Cada cambio genera un **registro de *undo*** encadenado con los anteriores de la misma transacción.
- Cada bloque de datos modificado guarda en su **ITL** un puntero al *undo* de su último cambio.
- La confirmación es **rápida** porque solo actualiza el *slot*; los bloques se "limpian" después.

Con estas piezas se explican la reversión, la lectura consistente, la limpieza diferida de bloques y la mayoría de los `ORA-01555`.

---

## 2. Fundamentos y conceptos

### 2.1. Segmento de *undo*

| Parte | Contenido |
| --- | --- |
| **Cabecera del segmento** (primer bloque) | Mapa de extensiones, **tabla de control de extensiones** (estado de cada extensión: activa, no expirada, expirada) y **tabla de transacciones** |
| **Tabla de transacciones** | Un número fijo de ***slots*** (del orden de 34 con bloques de 8 KB); cada *slot* describe una transacción: estado (activa, confirmada), **número de secuencia** (*wrap#*), SCN de confirmación, dirección del último registro de *undo*, extensión y bloque actuales |
| **Bloques de *undo*** | Contienen los **registros de *undo*** de las transacciones asignadas al segmento |
| Número de segmentos | Gestionado automáticamente: Oracle pone en línea más segmentos con la concurrencia (en el arranque y bajo demanda) |
| Nombres | `_SYSSMUn_<número>$` |

### 2.2. XID y UBA

| Identificador | Composición | Uso |
| --- | --- | --- |
| **XID** | **Número de segmento** de *undo* (USN) + **número de *slot*** + **secuencia** (*wrap#*: cuántas veces se ha reutilizado el *slot*) | Identifica la transacción de forma única; se guarda en la ITL de los bloques que modifica; el *enqueue* `TX` se basa en él |
| **UBA** (*Undo Block Address*) | Archivo y bloque de *undo* + secuencia del bloque + número de registro dentro del bloque | Apunta a un registro de *undo* concreto |
| `V$TRANSACTION` | `XIDUSN`, `XIDSLOT`, `XIDSQN`; `UBAFIL`, `UBABLK`, `UBASQN`, `UBAREC`; `START_UBA*`; `USED_UBLK`, `USED_UREC` | Estado de las transacciones activas |

Que el *slot* se **reutilice** con una secuencia nueva es clave: si una consulta necesita saber si el XID antiguo `(5, 12, 4021)` confirmó, y el *slot* 12 del segmento 5 ya tiene la secuencia 4022, sabe que la transacción 4021 confirmó **antes** que la reutilización (pero no exactamente cuándo; [S33D3](S33D3_CONSISTENCIA_LECTURA.md)).

### 2.3. Registros de *undo*

| Tipo de cambio | Contenido del registro |
| --- | --- |
| `INSERT` | "Borrar la fila *n* del bloque *b*" (mínimo) |
| `UPDATE` | Valores **anteriores** de las columnas modificadas |
| `DELETE` | La fila **completa** |
| Índices | Registro de *undo* de la entrada de índice |
| Cabecera común | XID, operación, **UBA del registro anterior de la misma transacción**, información de la ITL anterior del bloque (para reconstruir la ITL al deshacer) |

| Encadenamiento | Detalle |
| --- | --- |
| **Por transacción** | Cada registro apunta al anterior de la misma transacción: la reversión recorre la cadena desde el último hacia atrás |
| **Por bloque** | La ITL del bloque apunta al último registro de *undo* de la transacción para ese bloque, y ese registro guarda la ITL anterior: la lectura consistente recorre la cadena **del bloque** |

### 2.4. La ITL de los bloques de datos

| Campo de una entrada de la ITL | Significado |
| --- | --- |
| XID | Transacción que tiene o tuvo filas modificadas o bloqueadas en el bloque |
| **UBA** | Último registro de *undo* de esa transacción para este bloque |
| Indicadores (*flags*) | Estado: activa, **confirmada** (`C`), confirmada con SCN **aproximado** (`U`, cota superior), limpiada... |
| Bloqueo (*lock count*) | Número de filas bloqueadas por la transacción en el bloque |
| SCN/FSC | SCN de confirmación (o cota superior) tras la limpieza; espacio libre reservado en otro caso |

| Parámetro | Efecto |
| --- | --- |
| `INITRANS` | Entradas de ITL iniciales por bloque (1 en tablas, 2 en índices) |
| Crecimiento | Se añaden entradas si hay espacio libre en el bloque (hasta 255) |
| Sin espacio para una ITL nueva | La transacción espera: **`enq: TX - allocate ITL entry`** ([S33D4](S33D4_LOCKS.md)) |

Cada fila modificada tiene en su cabecera un **byte de bloqueo** con el número de la entrada de ITL de la transacción que la modificó: así se sabe si está bloqueada y por quién, sin tabla de bloqueos en memoria.

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida de una transacción en el *undo*

| Fase | Detalle |
| --- | --- |
| **Inicio** (primer cambio) | Elegir un segmento de *undo* en línea (equilibrando la carga), tomar un ***slot*** libre de su tabla de transacciones (con *redo*), incrementar su secuencia: nace el **XID**; tomar el *enqueue* `TX` en modo exclusivo sobre el XID |
| **Cada cambio** | Escribir el registro de *undo* (en el bloque de *undo* actual de la transacción; con IMU, en memoria privada) y su *redo*; en el bloque de datos: obtener/usar una entrada de ITL con el XID y la UBA, marcar el byte de bloqueo de la fila |
| Bloque de *undo* lleno | Pasar al siguiente bloque de la extensión; si la extensión se agota, tomar otra (expirada, nueva o robada) |
| **Confirmación** | **Confirmación rápida** (*fast commit*): marcar el *slot* como confirmado con el **SCN de confirmación**, generar el *redo* de la confirmación y esperar a LGWR; liberar el *enqueue* `TX`. Los bloques de datos **no** se tocan (o solo los que siguen en la caché y son pocos: *commit cleanout*) |
| **Reversión** | Recorrer la cadena de registros desde la última UBA, aplicando cada uno (lo que genera *redo* de los cambios inversos) y restaurando las ITL; al terminar, marcar el *slot* |
| Tras la confirmación | El *undo* pasa a **no expirado** durante la retención y luego a **expirado** ([S20D5](S20D5_UNDO.md), sección 2.2) |

### 3.2. Limpieza de bloques

| Tipo | Detalle |
| --- | --- |
| *Commit cleanout* | Al confirmar, Oracle limpia de forma rápida las ITL de **algunos** bloques modificados que siguen en la caché (pone el SCN de confirmación), sin bloquearlos ni generar *redo* de la limpieza en ese momento |
| **Limpieza diferida** (*delayed block cleanout*) | Los bloques no limpiados quedan con la ITL "activa"; la **siguiente** sesión que los lee consulta la tabla de transacciones del segmento de *undo*, descubre que la transacción confirmó y **limpia** el bloque (actualiza la ITL y los bytes de bloqueo), lo que genera *redo* y ensucia el bloque |
| Consecuencia | Una consulta tras una carga masiva puede **generar *redo*** y escrituras (análogo a los bits de pista de PostgreSQL, [S28D1](S28D1_MVCC_PROFUNDO.md)) |
| Estadísticas | `cleanouts only - consistent read gets`, `cleanouts and rollbacks - consistent read gets`, `deferred (CURRENT) block cleanout applications`, `commit cleanouts`, `commit cleanout failures: ...` |

### 3.3. Gestión automática de segmentos

| Mecanismo | Detalle |
| --- | --- |
| Puesta en línea | Al arrancar se ponen en línea segmentos según la carga previa; con más transacciones concurrentes, SMON/MMON ponen más en línea |
| Reparto | Las transacciones se reparten entre los segmentos en línea para limitar la contención en las cabeceras |
| Extensiones | Cada segmento crece tomando extensiones del tablespace; si no hay espacio libre, **roba** extensiones expiradas (y, si es necesario y no hay garantía de retención, no expiradas) de otros segmentos |
| Reducción | Los segmentos se reducen periódicamente liberando extensiones expiradas |
| Segmentos fuera de línea | Se pueden poner fuera de línea los que no se usan; en el cambio de tablespace de *undo*, los antiguos quedan `PENDING OFFLINE` ([S20D5](S20D5_UNDO.md), sección 5.2) |
| Vistas | `DBA_ROLLBACK_SEGS`, `V$ROLLSTAT` (`EXTENTS`, `RSSIZE`, `WRAPS`, `EXTENDS`, `SHRINKS`, `XACTS`), `V$ROLLNAME` |

---

## 4. Funcionamiento interno

### 4.1. Un `UPDATE` de dos filas, en estructuras

```text
T1: UPDATE cuentas SET saldo = saldo - 100 WHERE id IN (7, 8);   (filas en el bloque 1022)
 1. Inicio: segmento _SYSSMU5_..$, slot 12, wrap# 4021 → XID = 5.12.4021; enq TX exclusivo sobre el XID
 2. Fila 7: registro de undo #1 en el bloque de undo 7311 (saldo anterior de la fila 7; prev UBA = nada)
            bloque 1022: ITL[2] = (XID 5.12.4021, UBA 7311.r1, lck 1); byte de bloqueo de la fila 7 = 2
 3. Fila 8: registro de undo #2 en 7311 (saldo anterior de la fila 8; prev UBA = 7311.r1; ITL previa del bloque)
            bloque 1022: ITL[2].UBA = 7311.r2, lck 2; byte de bloqueo de la fila 8 = 2
 4. COMMIT: slot 12 → confirmado, SCN 88123150; redo del commit; LGWR; liberar enq TX
            bloque 1022: quizá limpiado ahora (commit cleanout) o más tarde (limpieza diferida)
```

### 4.2. Contención en el *undo*

| Espera | Causa | Acción |
| --- | --- | --- |
| `enq: US - contention` | Puesta en línea o fuera de línea de segmentos de *undo* bajo picos de concurrencia | Normalmente transitoria; tras reinicios, el número de segmentos en línea se ajusta |
| `undo segment extension` | Un segmento crece (asigna extensiones) | Tablespace de *undo* dimensionado; extensiones disponibles |
| `undo segment tx slot` | Esperando un *slot* libre en la tabla de transacciones | Muy alta concurrencia con pocos segmentos en línea |
| `buffer busy waits` (clase *undo header* / *undo block*) | Contención en la cabecera o en bloques de *undo* | Más segmentos en línea; revisar transacciones |
| `enq: TX - row lock contention` | No es del *undo*, sino del bloqueo de fila sobre el XID ([S33D4](S33D4_LOCKS.md)) | — |

---

## 5. Conceptos técnicos importantes

### 5.1. Inspección de las estructuras

| Herramienta | Información |
| --- | --- |
| `V$TRANSACTION` | XID, UBA actual e inicial, bloques y registros usados, inicio, `STATUS` |
| `V$ROLLSTAT`, `V$ROLLNAME` | Estado de los segmentos |
| `DBA_UNDO_EXTENTS` | Extensiones por estado ([S20D5](S20D5_UNDO.md)) |
| `X$KTUXE` (interna, `SYS`) | Tabla de transacciones de todos los segmentos: *slots*, secuencias, SCN de confirmación |
| `ALTER SYSTEM DUMP UNDO HEADER '_SYSSMU5_...$'` | Volcado de la cabecera (tabla de transacciones) a un archivo de traza: diagnóstico avanzado, en pruebas |
| `ALTER SYSTEM DUMP DATAFILE n BLOCK b` | Volcado de un bloque de datos con su ITL, o de un bloque de *undo* con sus registros |
| `DBMS_ROWID` | Archivo y bloque de una fila, para localizar el bloque a volcar |
| `FLASHBACK_TRANSACTION_QUERY` | SQL de deshacer de las transacciones (con *logging* suplementario) |

### 5.2. *Undo* de Oracle frente a versiones de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S28D2](S28D2_TUPLAS.md)) |
| --- | --- | --- |
| Dónde viven las versiones anteriores | Registros de *undo* en segmentos separados | Tuplas en el propio *heap* |
| Identificador de transacción en los datos | XID en la **ITL** del bloque; byte de bloqueo por fila | `xmin`/`xmax` en cada tupla |
| Estado de la transacción | Tabla de transacciones del segmento de *undo* | CLOG (`pg_xact`) |
| Confirmación | Rápida (solo el *slot*) + limpieza diferida | Rápida (2 bits en el CLOG) + bits de pista |
| Reversión | Aplicar la cadena de *undo* (proporcional al trabajo) | Inmediata (solo el CLOG) |
| Limpieza de versiones antiguas | Caducidad del *undo* | `VACUUM` |

---

## 6. Ejemplos ilustrativos

### 6.1. Transacciones activas y su posición en el *undo*

```sql
SELECT s.sid, s.username, t.xidusn || '.' || t.xidslot || '.' || t.xidsqn AS xid,
       t.ubafil || '/' || t.ubablk || '.' || t.ubarec AS uba_actual,
       t.used_ublk, t.used_urec, t.start_time, t.status
FROM   v$transaction t JOIN v$session s ON s.taddr = t.addr;
```

### 6.2. Segmentos en línea y su actividad

```sql
SELECT n.name, s.extents, ROUND(s.rssize / 1048576) AS mb, s.xacts AS transacciones, s.wraps, s.extends, s.shrinks
FROM   v$rollstat s JOIN v$rollname n ON n.usn = s.usn ORDER BY s.xacts DESC;
```

### 6.3. Volcado de un bloque con su ITL (entorno de pruebas)

```sql
SELECT DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID) AS archivo, DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID) AS bloque
FROM   app.cuentas WHERE id = 7;
ALTER SYSTEM DUMP DATAFILE 7 BLOCK 1022;
```

```text
 Itl           Xid                  Uba         Flag  Lck        Scn/Fsc
0x01   0x0004.00a.00000f9c  0x00c01c8f.0213.14  C---    0  scn  0x0000000005409e1a
0x02   0x0005.00c.00000fb5  0x00c01c8f.0214.02  ----    2  fsc 0x0000.00000000
...
tl: 39 fb: --H-FL-- lb: 0x2  cc: 4          ← fila con byte de bloqueo 2 (ITL 0x02, transacción activa)
```

### 6.4. Limpieza diferida tras una carga

```sql
SELECT name, value FROM v$mystat JOIN v$statname USING (statistic#)
WHERE  name IN ('redo size', 'cleanouts only - consistent read gets', 'db block changes');
SELECT COUNT(*) FROM app.carga_dia;            -- primera lectura tras una carga masiva confirmada
-- repetir la consulta de estadísticas: redo y cleanouts aumentan aunque sea un SELECT
```

### 6.5. Reversión en curso

```sql
-- Reversión de una sesión (ROLLBACK o sesión terminada): USED_UREC decrece hasta 0
SELECT s.sid, s.status, t.used_urec, t.used_ublk FROM v$transaction t JOIN v$session s ON s.taddr = t.addr
WHERE  s.sid = 412;
-- Reversión tras una caída (SMON, en paralelo):
SELECT usn, state, undoblocksdone, undoblockstotal FROM v$fast_start_transactions;
```

---

## 7. Enfoque profesional DBA

- **Conocer las estructuras** (tabla de transacciones, *slots*, XID, registros, UBA, ITL, byte de bloqueo) para entender reversión, bloqueos y lectura consistente.
- **Entender la confirmación rápida** y la **limpieza diferida**, y su efecto (consultas que generan *redo* tras cargas).
- **Interpretar `INITRANS`** y las esperas por ITL.
- **Relacionar las esperas del *undo*** (`enq: US`, `undo segment extension`, `buffer busy waits` en *undo*) con la gestión automática de segmentos.
- **Inspeccionar** con `V$TRANSACTION`, `V$ROLLSTAT` y, en pruebas, volcados de bloques y cabeceras.
- **Explicar las diferencias** con PostgreSQL en reversión, confirmación y limpieza.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Bloques muy concurridos con `INITRANS` bajo y llenos | `enq: TX - allocate ITL entry` | `INITRANS` mayor (aplica a bloques nuevos; reorganizar para los existentes) |
| Cargas masivas seguidas de consultas | *Redo* y escrituras por limpieza diferida | Recopilar estadísticas o recorrer la tabla tras la carga |
| Volcados de bloques en producción | Trazas y sobrecarga | Pruebas o casos de Soporte |
| Transacciones enormes | Reversión larga, cadenas de *undo* largas | Lotes |
| Consultar `X$KTUXE` con frecuencia | Coste | Diagnóstico puntual |

---

## 9. Resumen conceptual

- Cada segmento de *undo* tiene una **cabecera** con la **tabla de transacciones**: cada transacción ocupa un ***slot***, cuya **secuencia** aumenta al reutilizarse; el **XID** = segmento + *slot* + secuencia.
- Los **registros de *undo*** guardan lo necesario para deshacer cada cambio y se encadenan **por transacción** (reversión) y **por bloque** (lectura consistente) mediante **UBA**.
- La **ITL** de cada bloque de datos relaciona el bloque con las transacciones (XID, UBA, estado, SCN) y el **byte de bloqueo** de cada fila apunta a su entrada de ITL.
- La **confirmación** es rápida (solo el *slot*); los bloques se limpian al confirmar si es posible o con **limpieza diferida** por la siguiente sesión que los lee.
- Oracle gestiona automáticamente cuántos **segmentos** están en línea, sus **extensiones** y el **robo** de extensiones; las esperas `enq: US`, `undo segment extension` y `buffer busy waits` sobre *undo* reflejan esa gestión.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Undo Segments; Transactions (Transaction IDs, Transaction Table)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (Interested Transaction List)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Administrator's Guide: Managing Undo](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html)
- [Oracle Database 19c — Reference: `V$TRANSACTION`, `V$ROLLSTAT`, `DBA_ROLLBACK_SEGS`; estadísticas de *cleanout*](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

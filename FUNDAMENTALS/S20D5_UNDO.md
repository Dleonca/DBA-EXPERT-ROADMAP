# *Undo* en Oracle

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** el papel del *undo* en la **reversión** y en la **lectura consistente** (bloques CR, ITL, `ORA-01555`) se estudió conceptualmente en [S11D2](S11D2_ACID.md) y [S11D3](S11D3_MVCC.md) (secciones 2.5 y siguientes), y su relación con el *redo* en [S20D4](S20D4_REDO_LOGS.md). Este documento estudia el *undo* **como estructura administrada**: la **gestión automática** (`UNDO_MANAGEMENT = AUTO`); el **tablespace de *undo*** y sus **segmentos**, la **tabla de transacciones** y la asignación de transacciones a segmentos; los **estados de las extensiones** (`ACTIVE`, `UNEXPIRED`, `EXPIRED`); la **retención** (`UNDO_RETENTION`, retención autoajustada, `RETENTION GUARANTEE`); el **dimensionamiento** con `V$UNDOSTAT` y el Undo Advisor; los errores **`ORA-01555`** y **`ORA-30036`** desde el punto de vista administrativo; el **cambio de tablespace de *undo***; el ***undo* temporal**; el ***undo* local** en CDB y el *undo* en RAC; la dependencia de las funcionalidades ***Flashback***; y la **reversión** de transacciones grandes. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Cada vez que una transacción modifica datos, Oracle guarda en el ***undo*** la información necesaria para **deshacer** el cambio. Ese *undo* sirve para:

| Uso | Descripción |
| --- | --- |
| **Reversión** (`ROLLBACK`) | Deshacer los cambios de una transacción o de una sentencia fallida |
| **Recuperación** | Revertir las transacciones no confirmadas tras una caída ([S19D4](S19D4_STARTUP_SHUTDOWN.md), sección 3.2) |
| **Lectura consistente** | Reconstruir versiones anteriores de los bloques para las consultas ([S11D3](S11D3_MVCC.md)) |
| ***Flashback*** | Flashback Query, Flashback Versions Query, Flashback Transaction Query, Flashback Table |

El DBA no gestiona el *undo* fila a fila, pero sí decide **cuánto espacio** tiene, **cuánto tiempo** se conserva y cómo se vigila. Un *undo* insuficiente produce errores en las transacciones (`ORA-30036`) o en las consultas largas (`ORA-01555`); uno sobredimensionado desperdicia espacio. Además, el *undo* tiene particularidades en CDB, RAC y Data Guard.

---

## 2. Fundamentos y conceptos

### 2.1. Gestión automática del *undo*

| Elemento | Descripción |
| --- | --- |
| **`UNDO_MANAGEMENT = AUTO`** | Modo por defecto y estándar desde 11g; la gestión manual con segmentos de *rollback* es histórica |
| **`UNDO_TABLESPACE`** | Tablespace de *undo* que usa la instancia (uno activo por instancia) |
| **Segmentos de *undo*** | Creados y gestionados automáticamente por Oracle dentro del tablespace (`_SYSSMU1_...$`); su número se ajusta a la concurrencia |
| **Tabla de transacciones** | En la cabecera de cada segmento: una entrada (*slot*) por transacción con su estado, el SCN de confirmación y la dirección de su último *undo* |
| **XID** | Identificador de transacción: número de segmento + *slot* + secuencia (`V$TRANSACTION.XIDUSN`, `XIDSLOT`, `XIDSQN`) |

Una transacción se asigna a **un segmento** de *undo* al iniciar su primer cambio; todos sus registros de *undo* se escriben en ese segmento, encadenados.

### 2.2. Estados de las extensiones de *undo*

| Estado | Significado | Reutilizable |
| --- | --- | --- |
| **`ACTIVE`** | Contiene *undo* de transacciones **no confirmadas** | **Nunca** (necesario para la reversión) |
| **`UNEXPIRED`** | *Undo* de transacciones confirmadas, **dentro** del periodo de retención | Solo si falta espacio y no hay garantía de retención |
| **`EXPIRED`** | *Undo* confirmado, fuera del periodo de retención | Sí |

Cuando una transacción necesita espacio, Oracle busca, por este orden: espacio libre en su segmento, extensiones `EXPIRED`, ampliar el archivo (si es autoextensible), robar extensiones `EXPIRED` de otros segmentos y, en último caso, reutilizar extensiones `UNEXPIRED` (sacrificando la retención). Si no hay forma: **`ORA-30036: unable to extend segment by N in undo tablespace`**.

### 2.3. Retención

| Mecanismo | Funcionamiento |
| --- | --- |
| **`UNDO_RETENTION`** (segundos, por defecto **900**) | Objetivo mínimo de retención del *undo* confirmado |
| **Retención autoajustada** | Oracle ajusta la retención real (`V$UNDOSTAT.TUNED_UNDORETENTION`) |
| Tablespace **autoextensible** | Retención ajustada a algo más que la **consulta más larga** observada, y al menos `UNDO_RETENTION`; el tablespace crece si hace falta (hasta `MAXSIZE`) |
| Tablespace de **tamaño fijo** | Retención ajustada al **máximo posible** con el espacio disponible (puede ser muy superior a `UNDO_RETENTION`); `UNDO_RETENTION` solo actúa si hay garantía |
| **`RETENTION GUARANTEE`** | El *undo* `UNEXPIRED` **no se reutiliza nunca**: las transacciones fallan (`ORA-30036`) antes que perder la retención |

La garantía tiene sentido cuando las funcionalidades *Flashback* (o consultas críticas largas) deben poder retroceder un periodo determinado; el precio es que las transacciones pueden fallar por falta de espacio.

### 2.4. *Undo* temporal

Desde 12.1, con **`TEMP_UNDO_ENABLED = TRUE`**, el *undo* de las operaciones sobre **tablas temporales globales** se guarda en el tablespace **temporal** en lugar del de *undo*:

- reduce el tamaño del *undo* y del *redo* (el *undo* temporal no genera *redo*);
- permite DML sobre tablas temporales en una *standby* con Active Data Guard (donde siempre está activo).

### 2.5. *Undo* en CDB y RAC

| Entorno | Funcionamiento |
| --- | --- |
| **CDB en modo de *undo* local** (por defecto desde 12.2) | Cada PDB tiene **su propio** tablespace de *undo*; necesario para clonación en caliente, reubicación y *flashback* de PDB |
| CDB en modo de *undo* compartido | Un único *undo* en la raíz para todas las PDB (modo de 12.1) |
| Cambio de modo | `ALTER DATABASE LOCAL UNDO ON` con la CDB en modo `UPGRADE` |
| Consulta | `SELECT property_value FROM database_properties WHERE property_name = 'LOCAL_UNDO_ENABLED'` |
| **RAC** | Un tablespace de *undo* por **instancia** (`UNDO_TABLESPACE` con `SID`) ([S19D2](S19D2_PARAMETROS.md)); las lecturas consistentes pueden necesitar *undo* de otras instancias (vía Cache Fusion) |

### 2.6. *Undo* y *Flashback*

| Funcionalidad | Depende del *undo* |
| --- | --- |
| **Flashback Query** (`AS OF TIMESTAMP/SCN`) | Sí: alcance limitado por la retención real |
| Flashback Versions Query (`VERSIONS BETWEEN`) | Sí |
| Flashback Transaction Query (`FLASHBACK_TRANSACTION_QUERY`) | Sí (y *logging* suplementario) |
| **Flashback Table** (`FLASHBACK TABLE ... TO TIMESTAMP`) | Sí (y `ROW MOVEMENT`) |
| Flashback Drop (papelera) | No (papelera de reciclaje) |
| **Flashback Database** | No (registros de *flashback* en la FRA) |
| Flashback Data Archive | No (tablas de historial propias) |

---

## 3. Arquitectura y componentes

### 3.1. Vistas

| Vista | Contenido |
| --- | --- |
| **`V$UNDOSTAT`** | Estadísticas por intervalos de **10 minutos** (últimos 4 días aprox.): bloques de *undo* consumidos (`UNDOBLKS`), transacciones (`TXNCOUNT`), **consulta más larga** (`MAXQUERYLEN`, `MAXQUERYSQLID`), concurrencia máxima, **`TUNED_UNDORETENTION`**, **`SSOLDERRCNT`** (`ORA-01555`), **`NOSPACEERRCNT`** (`ORA-30036`), robos y reutilizaciones de extensiones (`UNXPSTEALCNT`, `EXPSTEALCNT`...) |
| `DBA_HIST_UNDOSTAT` | Historial en AWR (con licencia) |
| **`DBA_UNDO_EXTENTS`** | Extensiones por segmento y **estado** (`ACTIVE`, `UNEXPIRED`, `EXPIRED`) |
| `DBA_ROLLBACK_SEGS`, `V$ROLLSTAT`, `V$ROLLNAME` | Segmentos de *undo* y su actividad |
| **`V$TRANSACTION`** | Transacciones activas: XID, inicio, **`USED_UBLK`** y **`USED_UREC`** (bloques y registros de *undo* usados) |
| `V$FAST_START_TRANSACTIONS` | Transacciones en reversión tras la recuperación (progreso) |
| `DBA_TABLESPACES.RETENTION` | `GUARANTEE` / `NOGUARANTEE` |

### 3.2. Undo Advisor

El **Undo Advisor** (`DBMS_ADVISOR`, `DBMS_UNDO_ADV` y Enterprise Manager) usa la información de `V$UNDOSTAT`/AWR para recomendar el tamaño del tablespace de *undo* necesario para una retención deseada, y la retención alcanzable con un tamaño dado. Forma parte del paquete de diagnóstico cuando usa AWR (licencia).

### 3.3. Fórmula de dimensionamiento

Una estimación clásica del tamaño necesario:

```text
tamaño_undo ≈ retención_deseada (s) × bloques_de_undo_por_segundo (punta) × tamaño_de_bloque
```

donde `bloques_de_undo_por_segundo` se obtiene de `V$UNDOSTAT` (`UNDOBLKS / 600` en el intervalo de mayor consumo). La retención deseada debe cubrir la **consulta más larga** (`MAXQUERYLEN`) y el alcance requerido de *Flashback*. Se añade un margen para transacciones grandes activas (cuyo *undo* nunca puede reutilizarse).

---

## 4. Funcionamiento interno

### 4.1. Qué se guarda en el *undo* por cada operación

| Operación | *Undo* generado |
| --- | --- |
| `INSERT` | Poco: el identificador de la fila (para borrarla) |
| `UPDATE` | Los **valores anteriores** de las columnas modificadas |
| `DELETE` | La **fila completa** (el más costoso) |
| Índices | Entradas de *undo* por cada cambio en los índices |

Por eso un `DELETE` masivo genera mucho más *undo* que un `INSERT` equivalente, y las tablas con muchos índices multiplican el *undo* de cualquier DML. Las cargas directas (`INSERT /*+ APPEND */`) generan un *undo* mínimo para la tabla (los bloques se escriben por encima de la HWM).

### 4.2. `ORA-01555` desde el punto de vista del DBA

El error `ORA-01555: snapshot too old` aparece cuando una consulta necesita *undo* que ya se ha **sobrescrito** ([S11D3](S11D3_MVCC.md)). Causas administrativas habituales:

| Causa | Indicador | Tratamiento |
| --- | --- | --- |
| Retención real inferior a la duración de la consulta | `MAXQUERYLEN` > `TUNED_UNDORETENTION`; `SSOLDERRCNT` > 0 | Aumentar el tamaño del *undo* (o `UNDO_RETENTION` con autoextensible) |
| Reutilización de extensiones `UNEXPIRED` por falta de espacio | `UNXPSTEALCNT` > 0 | Más espacio |
| Consulta excesivamente larga | `MAXQUERYSQLID` | Optimizar la consulta; ejecutarla en una *standby* o en otro momento |
| Patrón *fetch across commit* (bucle que confirma mientras lee un cursor sobre la misma tabla) | Código de la aplicación | Cambiar el patrón ([S12D2](S12D2_CURSORES.md)) |
| Limpieza diferida de bloques tras grandes cargas | Errores en consultas sobre tablas recién cargadas | Recoger estadísticas o recorrer la tabla tras la carga |

El registro de alertas indica el `SQL_ID` y la duración de la consulta afectada ([S19D5](S19D5_ALERT_LOG.md)).

### 4.3. Reversión de transacciones grandes

| Situación | Comportamiento |
| --- | --- |
| `ROLLBACK` explícito | Lo ejecuta la propia sesión; puede tardar **tanto o más** que el trabajo original |
| Sesión terminada (`KILL SESSION`) | PMON/SMON revierten la transacción; la sesión aparece `KILLED` hasta terminar |
| Tras una caída | **Fast-start parallel rollback**: SMON revierte en segundo plano, en paralelo, con la base ya abierta (`FAST_START_PARALLEL_ROLLBACK`) |
| Progreso | `V$TRANSACTION.USED_UREC` decreciente; `V$FAST_START_TRANSACTIONS` (`UNDOBLOCKSDONE`/`UNDOBLOCKSTOTAL`) |

Matar una sesión con una transacción de horas **no** libera inmediatamente los bloqueos: hay que esperar a la reversión. Antes de terminar una transacción grande conviene valorar cuánto falta.

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas

| Práctica | Motivo |
| --- | --- |
| Dimensionar con `V$UNDOSTAT`/Undo Advisor a partir de la punta y de la consulta más larga | Evitar `ORA-01555` y `ORA-30036` |
| Tamaño fijo bien dimensionado, o autoextensible con `MAXSIZE` | Con autoextensible sin límite, una transacción descontrolada puede llenar el almacenamiento |
| `UNDO_RETENTION` acorde con las necesidades de *Flashback* | Alcance de Flashback Query/Table |
| `RETENTION GUARANTEE` solo si el *Flashback* es un requisito | Puede hacer fallar transacciones |
| Vigilar `SSOLDERRCNT`, `NOSPACEERRCNT`, `UNXPSTEALCNT` | Indicadores tempranos |
| Vigilar transacciones activas grandes y antiguas (`V$TRANSACTION`) | Consumen *undo* no reutilizable y bloquean |
| Cargas grandes en lotes confirmados o con carga directa | Menos *undo* por transacción |
| *Undo* local en CDB | Operaciones de PDB en caliente |

### 5.2. Cambiar el tablespace de *undo*

1. Crear el nuevo: `CREATE UNDO TABLESPACE undotbs2 DATAFILE ... SIZE ...`.
2. Conmutar: `ALTER SYSTEM SET undo_tablespace = undotbs2 SCOPE = BOTH`.
3. Las transacciones nuevas usan el nuevo; el antiguo queda en estado **`PENDING OFFLINE`** mientras tenga transacciones activas o *undo* necesario.
4. Cuando todos sus segmentos estén fuera de línea, se puede eliminar: `DROP TABLESPACE undotbs1 INCLUDING CONTENTS AND DATAFILES`.

Es el procedimiento para **reducir** un *undo* sobredimensionado (no puede reducirse por debajo de las extensiones en uso).

### 5.3. *Undo* de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Versiones anteriores | En el **tablespace de *undo*** | En la **propia tabla** (tuplas muertas) ([S11D3](S11D3_MVCC.md)) |
| Limpieza | El *undo* caduca y se reutiliza automáticamente | `VACUUM`/autovacuum ([S17D4](S17D4_VACUUM.md), [S17D5](S17D5_AUTOVACUUM.md)) |
| Problema con consultas largas | `ORA-01555` (la consulta falla) | Hinchazón (la limpieza se retrasa) |
| Problema con transacciones largas | *Undo* `ACTIVE` no reutilizable | Horizonte de limpieza retenido |
| Coste de un `ROLLBACK` | Proporcional al trabajo hecho | Casi inmediato (las tuplas quedan muertas) |
| Recuperación tras caída | *Roll forward* + reversión | Solo *roll forward* |
| Consultas "en el pasado" | Flashback Query (según retención) | No nativo |

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración del *undo*

```sql
SHOW PARAMETER undo
SELECT tablespace_name, status, retention, bigfile FROM dba_tablespaces WHERE contents = 'UNDO';
SELECT file_name, bytes / 1024 / 1024 / 1024 AS gb, autoextensible, maxbytes / 1024 / 1024 / 1024 AS max_gb
FROM   dba_data_files WHERE tablespace_name LIKE 'UNDO%';
```

### 6.2. Estado de las extensiones

```sql
SELECT status, ROUND(SUM(bytes) / 1024 / 1024 / 1024, 2) AS gb, COUNT(*) AS extensiones
FROM   dba_undo_extents GROUP BY status;
```

```text
STATUS            GB EXTENSIONES
--------- ---------- -----------
ACTIVE          1.84         212
UNEXPIRED      38.20        3911
EXPIRED        19.71        2304
```

### 6.3. Historial de consumo, retención y errores

```sql
SELECT begin_time, end_time, undoblks, txncount, maxquerylen, maxquerysqlid,
       tuned_undoretention, ssolderrcnt, nospaceerrcnt, unxpstealcnt
FROM   v$undostat
WHERE  begin_time > SYSDATE - 1
ORDER  BY undoblks DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.4. Estimación del tamaño necesario

```sql
-- Retención deseada: la mayor entre 4 horas y la consulta más larga observada
SELECT ROUND(
         GREATEST(4 * 3600, MAX(maxquerylen))                -- segundos
       * MAX(undoblks / ((end_time - begin_time) * 86400))   -- bloques/s en el peor intervalo
       * (SELECT value FROM v$parameter WHERE name = 'db_block_size')
       / 1024 / 1024 / 1024, 1) AS undo_necesario_gb
FROM   v$undostat;
```

Estimación orientativa: se añade un margen para transacciones activas grandes y para el crecimiento de la carga.

### 6.5. Transacciones activas que más *undo* consumen

```sql
SELECT s.sid, s.serial#, s.username, s.sql_id, t.start_time,
       t.used_ublk, t.used_urec,
       ROUND(t.used_ublk * (SELECT value FROM v$parameter WHERE name = 'db_block_size') / 1024 / 1024) AS undo_mb
FROM   v$transaction t JOIN v$session s ON s.taddr = t.addr
ORDER  BY t.used_ublk DESC;
```

Repetir la consulta durante un `ROLLBACK` muestra `USED_UREC` decreciendo, lo que permite estimar cuánto falta.

### 6.6. Progreso de la reversión tras una caída

```sql
SELECT usn, state, undoblocksdone, undoblockstotal,
       ROUND(undoblocksdone / NULLIF(undoblockstotal, 0) * 100, 1) AS pct
FROM   v$fast_start_transactions;
```

### 6.7. Garantía de retención para *Flashback*

```sql
ALTER SYSTEM SET undo_retention = 14400 SCOPE = BOTH;     -- 4 horas
ALTER TABLESPACE undotbs1 RETENTION GUARANTEE;

-- Consultar los datos de una tabla hace 2 horas
SELECT * FROM app.pedidos AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '2' HOUR) WHERE pedido_id = 881234;
```

### 6.8. Sustituir el tablespace de *undo*

```sql
CREATE UNDO TABLESPACE undotbs2 DATAFILE SIZE 60G AUTOEXTEND ON NEXT 1G MAXSIZE 100G;
ALTER SYSTEM SET undo_tablespace = undotbs2 SCOPE = BOTH;
SELECT segment_name, tablespace_name, status FROM dba_rollback_segs WHERE tablespace_name = 'UNDOTBS1';
-- Cuando no quede ninguno ONLINE ni PENDING OFFLINE:
DROP TABLESPACE undotbs1 INCLUDING CONTENTS AND DATAFILES;
```

---

## 7. Enfoque profesional DBA

- **Dimensionar el *undo*** con `V$UNDOSTAT` y el Undo Advisor, a partir del consumo en la punta, la consulta más larga y las necesidades de *Flashback*.
- **Elegir entre tamaño fijo y autoextensible** sabiendo cómo afecta a la retención autoajustada, y poner siempre `MAXSIZE`.
- **Vigilar** `ORA-01555` y `ORA-30036` (`SSOLDERRCNT`, `NOSPACEERRCNT`), los robos de extensiones `UNEXPIRED` y las transacciones grandes y antiguas.
- **Diagnosticar `ORA-01555`** distinguiendo falta de *undo*, consultas excesivas y patrones de aplicación.
- **Gestionar las reversiones** de transacciones grandes: estimar su progreso y valorar antes de matar sesiones.
- **Aplicar `RETENTION GUARANTEE`** solo cuando el *Flashback* sea un requisito, con espacio suficiente.
- **Configurar el *undo* local** en CDB y un *undo* por instancia en RAC; activar el *undo* temporal cuando se usen tablas temporales intensivamente.
- **Reducir** el *undo* sustituyendo el tablespace.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| *Undo* autoextensible sin `MAXSIZE` | Una transacción descontrolada llena el almacenamiento | `MAXSIZE` |
| *Undo* fijo pequeño | `ORA-01555` en informes y `ORA-30036` en cargas | Dimensionar |
| `RETENTION GUARANTEE` sin espacio suficiente | Transacciones fallando | Dimensionar o quitar la garantía |
| Transacción grande matada en hora punta | Reversión larga con bloqueos mantenidos | Valorar el progreso antes |
| `DELETE` masivo en una sola transacción | Enorme consumo de *undo* y *redo* | Lotes, particiones (`TRUNCATE`/`DROP PARTITION`), CTAS |
| *Fetch across commit* | `ORA-01555` en el propio proceso | Cambiar el patrón |
| Esperar que Flashback Query llegue más atrás que la retención real | Error al consultar | Retención acorde y garantía si es crítico |
| CDB en *undo* compartido | Sin clonación en caliente ni *flashback* de PDB | *Undo* local |
| Eliminar el antiguo *undo* con transacciones pendientes | No permitido / errores | Esperar a que quede fuera de línea |
| `UNDO_RETENTION` muy alto con tablespace fijo | No tiene efecto sin garantía | Entender la autoajustada |

---

## 9. Resumen conceptual

- El ***undo*** guarda la información para **deshacer** los cambios y sirve para la **reversión**, la **recuperación**, la **lectura consistente** y las funcionalidades ***Flashback*** basadas en *undo*.
- Con **gestión automática**, la instancia usa un **tablespace de *undo*** (`UNDO_TABLESPACE`) con **segmentos** creados por Oracle; cada transacción se asigna a un segmento y registra su estado en la **tabla de transacciones**.
- Las extensiones están **`ACTIVE`** (nunca reutilizables), **`UNEXPIRED`** (dentro de la retención) o **`EXPIRED`**; la falta de espacio produce **`ORA-30036`** y la reutilización de *undo* necesario por una consulta, **`ORA-01555`**.
- La **retención** se autoajusta según el tablespace sea autoextensible (algo más que la consulta más larga, al menos `UNDO_RETENTION`) o fijo (la máxima posible); **`RETENTION GUARANTEE`** la hace obligatoria.
- Se dimensiona con **`V$UNDOSTAT`** (intervalos de 10 minutos: consumo, consulta más larga, retención ajustada, errores) y el Undo Advisor.
- En CDB, el ***undo* local** (por defecto desde 12.2) da a cada PDB su propio *undo*; en RAC, cada instancia tiene el suyo; el ***undo* temporal** saca de él el *undo* de las tablas temporales.
- Un `ROLLBACK` grande puede durar tanto como el trabajo original; su progreso se sigue con `V$TRANSACTION` y `V$FAST_START_TRANSACTIONS`.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Undo](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html)
- [Oracle Database 19c — Concepts: Undo Segments; Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- [Oracle Database 19c — Reference: `UNDO_RETENTION`, `UNDO_TABLESPACE`, `TEMP_UNDO_ENABLED`, `V$UNDOSTAT`, `DBA_UNDO_EXTENTS`, `V$TRANSACTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Multitenant Administrator's Guide: Local Undo Mode](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database 19c — Development Guide: Using Oracle Flashback Technology](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/flashback.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_UNDO_ADV](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_UNDO_ADV.html)

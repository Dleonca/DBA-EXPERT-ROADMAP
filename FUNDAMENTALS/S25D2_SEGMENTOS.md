# Segmentos en Oracle: gestión y recuperación de espacio

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** la jerarquía bloque–extensión–segmento–tablespace se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.4); la gestión de extensiones, ASSM, la marca de agua alta (HWM) y la creación diferida de segmentos, en [S20D1](S20D1_TABLESPACES_ORACLE.md) (secciones 2.3, 2.4 y 4.2). Este documento estudia los **segmentos** como objeto de mantenimiento: los **tipos** de segmento; la estructura de espacio de un segmento (extensiones, HWM alta y baja, bloques por estado de ocupación); **`PCTFREE`**, las **filas encadenadas y migradas**; la medición del espacio (`DBA_SEGMENTS`, `DBMS_SPACE`); el **asesor de segmentos**; la **recuperación de espacio** (`SHRINK SPACE`, `MOVE` y `MOVE ONLINE`, redefinición en línea con `DBMS_REDEFINITION`, `TRUNCATE`, operaciones de partición); el mantenimiento de **índices** (`REBUILD ONLINE`, `COALESCE`, `SHRINK`, índices `UNUSABLE`); los segmentos **LOB**; la **compresión**; y la **papelera de reciclaje**. El equivalente en PostgreSQL (hinchazón) se estudió en [S24D4](S24D4_BLOAT.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un **segmento** es el conjunto de extensiones que ocupa un objeto con almacenamiento: una tabla, una partición, un índice, un LOB. En Oracle no hay versiones muertas que limpiar, pero los segmentos también acumulan **espacio que no se usa**:

- Tras borrados masivos, la **HWM** no baja: los recorridos completos siguen leyendo hasta ella y el espacio no se devuelve al tablespace.
- Las actualizaciones que alargan filas provocan **filas migradas**, que cuestan una lectura adicional.
- Los índices de claves que se borran por un extremo quedan con bloques poco ocupados.
- Los objetos eliminados quedan en la **papelera** ocupando espacio.

El DBA debe saber **medir** el espacio de los segmentos, **identificar** el recuperable (con el asesor de segmentos o con `DBMS_SPACE`) y **recuperarlo** con la técnica adecuada, preferiblemente **en línea**.

---

## 2. Fundamentos y conceptos

### 2.1. Tipos de segmento

| Tipo (`DBA_SEGMENTS.SEGMENT_TYPE`) | Objeto |
| --- | --- |
| `TABLE`, `TABLE PARTITION`, `TABLE SUBPARTITION` | Tablas y particiones |
| `INDEX`, `INDEX PARTITION`, `INDEX SUBPARTITION` | Índices |
| `LOBSEGMENT`, `LOBINDEX`, `LOB PARTITION` | Datos de columnas LOB (fuera de la fila) y su índice |
| `CLUSTER` | *Clusters* de tablas |
| `NESTED TABLE` | Tablas anidadas |
| `TYPE2 UNDO` | Segmentos de *undo* ([S20D5](S20D5_UNDO.md)) |
| `TEMPORARY` | Segmentos temporales (también, transitoriamente, durante la creación de índices o `MOVE`) |
| `ROLLBACK` | Segmentos de *rollback* (el de `SYSTEM`) |

Las tablas organizadas por índice (IOT) se almacenan como un segmento de tipo `INDEX`.

### 2.2. Estructura de espacio de un segmento (ASSM)

| Elemento | Descripción |
| --- | --- |
| Extensiones asignadas | Todo el espacio del segmento (`DBA_SEGMENTS.BYTES`) |
| **HWM alta** | Por encima, bloques nunca formateados |
| **HWM baja** | Por debajo, todos los bloques están formateados; entre ambas, algunos sí y otros no |
| Bloques por ocupación | Llenos, 0–25 %, 25–50 %, 50–75 %, 75–100 % libres, sin formatear |
| Recorridos completos | Leen hasta la HWM, estén los bloques llenos o vacíos |

### 2.3. `PCTFREE`, filas encadenadas y migradas

| Concepto | Detalle |
| --- | --- |
| **`PCTFREE`** (10 por defecto) | Porcentaje de cada bloque que se reserva para que las filas existentes puedan **crecer** con actualizaciones; un bloque deja de admitir inserciones al alcanzarlo |
| **Fila migrada** | Una actualización alarga la fila y no cabe en su bloque: la fila se mueve a otro bloque y en el original queda un puntero; el `ROWID` no cambia, pero los accesos por índice hacen **una E/S adicional** |
| **Fila encadenada** | Una fila que no cabe en **ningún** bloque (filas muy largas, más de 255 columnas) se reparte en varios bloques |
| Detección | Estadística `table fetch continued row` (`V$SYSSTAT`/`V$SESSTAT`); `ANALYZE TABLE ... LIST CHAINED ROWS INTO CHAINED_ROWS` (tabla creada con `utlchain.sql`); `DBA_TABLES.CHAIN_CNT` solo lo rellena `ANALYZE ... COMPUTE STATISTICS` (no `DBMS_STATS`) |
| Corrección de migradas | Reorganizar (`MOVE`) y ajustar `PCTFREE` para el futuro |
| Prevención | `PCTFREE` acorde con el crecimiento esperado de las filas (por ejemplo, filas insertadas casi vacías y completadas después) |

### 2.4. Medición del espacio

| Fuente | Información |
| --- | --- |
| `DBA_SEGMENTS` | Bytes, bloques, extensiones asignadas, tablespace |
| `DBA_EXTENTS` | Extensiones individuales |
| `DBA_TABLES` (`NUM_ROWS`, `BLOCKS`, `AVG_ROW_LEN`, `EMPTY_BLOCKS`) | Estadísticas: permiten **estimar** el espacio útil frente al asignado |
| **`DBMS_SPACE.SPACE_USAGE`** | Bloques de un segmento ASSM por grado de ocupación (llenos, FS1–FS4, sin formatear) |
| `DBMS_SPACE.UNUSED_SPACE` | Bloques por encima de la HWM |
| **`DBMS_SPACE.OBJECT_GROWTH_TREND`** | Tendencia de crecimiento a partir de AWR (con licencia del Diagnostics Pack) |
| `DBMS_SPACE.CREATE_TABLE_COST` / `CREATE_INDEX_COST` | Estimación del tamaño de una tabla o índice antes de crearlo |
| **Asesor de segmentos** | Recomendaciones de recuperación de espacio (§3.1) |

---

## 3. Arquitectura y componentes

### 3.1. Asesor de segmentos (*Segment Advisor*)

| Aspecto | Detalle |
| --- | --- |
| Función | Identifica segmentos con **espacio recuperable** significativo y recomienda `SHRINK`, `MOVE`/reorganización en línea o compresión |
| Ejecución automática | Tarea *auto space advisor* en las ventanas de mantenimiento ([S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md)) |
| Ejecución manual | `DBMS_ADVISOR` (crear tarea, objetos, ejecutar) |
| Resultados | `DBMS_SPACE.ASA_RECOMMENDATIONS` (resumen de las recomendaciones automáticas), `DBA_ADVISOR_FINDINGS`, `DBA_ADVISOR_RECOMMENDATIONS`, `DBA_ADVISOR_ACTIONS` |
| Licencia | Incluido en la base (no requiere el Diagnostics Pack para el asesor en sí; la tendencia de crecimiento basada en AWR sí) — confirmar en la documentación de licencias |

### 3.2. Técnicas de recuperación de espacio de tablas

| Técnica | Funcionamiento | Disponibilidad | Requisitos y efectos |
| --- | --- | --- | --- |
| **`ALTER TABLE ... SHRINK SPACE`** | Compacta las filas moviéndolas hacia el inicio del segmento (con `DELETE`/`INSERT` internos) y baja la HWM | En línea (bloqueo breve al final para bajar la HWM) | Tablespace **ASSM**; **`ROW MOVEMENT`** habilitado (los `ROWID` cambian); `COMPACT` compacta sin bajar la HWM (fase en línea; después `SHRINK SPACE` breve); `CASCADE` incluye índices dependientes; no admitido en ciertos casos (tablas con índices basados en funciones de algunos tipos, LOB BasicFile, tablas comprimidas con compresión básica, *clusters*) |
| **`ALTER TABLE ... MOVE`** | Reescribe la tabla en un segmento nuevo (en el mismo u otro tablespace) | **Bloquea** la tabla; los índices quedan `UNUSABLE` (salvo `UPDATE INDEXES`) | Permite cambiar de tablespace, `PCTFREE`, compresión |
| **`ALTER TABLE ... MOVE ONLINE`** (12.2+) | Igual, permitiendo DML durante la operación | En línea | Índices mantenidos; no para todas las tablas (por ejemplo, IOT con ciertas características) |
| **`DBMS_REDEFINITION`** | Redefinición en línea: tabla provisional, copia, sincronización de cambios y conmutación | En línea | Cambios de estructura (columnas, particionado) además de reorganización; más pasos |
| `TRUNCATE` | Vacía la tabla y libera el espacio (`DROP STORAGE` o `REUSE STORAGE`) | Bloqueo breve | Solo si se pueden eliminar todas las filas |
| Operaciones de partición | `DROP`, `TRUNCATE`, `MOVE PARTITION ... ONLINE`, `MERGE` | Por partición | Purgas sin borrados masivos |
| Exportar e importar | Data Pump | Fuera de línea | Histórico, para reorganizaciones completas |

### 3.3. Mantenimiento de índices

| Operación | Efecto | Bloqueo |
| --- | --- | --- |
| `ALTER INDEX ... REBUILD` | Reconstruye a partir del índice existente (o de la tabla) | Bloquea DML de la tabla |
| **`ALTER INDEX ... REBUILD ONLINE`** | Reconstrucción permitiendo DML | Bloqueos breves al inicio y al final |
| **`ALTER INDEX ... COALESCE`** | Fusiona bloques hoja adyacentes poco ocupados **sin** reducir el número de niveles ni liberar espacio al tablespace | En línea, ligero |
| `ALTER INDEX ... SHRINK SPACE [COMPACT]` | Compacta y libera espacio | En línea |
| Índices **`UNUSABLE`** | Tras `MOVE` sin `UPDATE INDEXES` u operaciones de partición; no se mantienen ni se usan; `SKIP_UNUSABLE_INDEXES = TRUE` permite DML sobre la tabla (salvo índices únicos) | Reconstruir |
| Índices **invisibles** (`ALTER INDEX ... INVISIBLE`) | Se mantienen pero el optimizador no los usa: probar la eliminación de un índice sin eliminarlo | — |

La documentación y la experiencia de Oracle desaconsejan las reconstrucciones **rutinarias** de índices: los B-tree de Oracle reutilizan bien el espacio. Se reconstruye por motivos concretos (índices `UNUSABLE`, cambio de tablespace o de parámetros, patrones de borrado que dejan bloques casi vacíos medidos y con impacto).

### 3.4. Segmentos LOB

| Tipo | Características |
| --- | --- |
| **SecureFiles** (por defecto desde 12c) | Deduplicación, compresión y cifrado (Advanced Compression/Advanced Security para algunas funciones); mejor rendimiento |
| BasicFiles | Formato antiguo; `SHRINK SPACE` admitido en BasicFiles; la reducción de SecureFiles tiene soporte limitado según la versión (confirmar en la versión usada) |
| Reorganización | `ALTER TABLE ... MOVE LOB (col) STORE AS (TABLESPACE ...)` o `MOVE ONLINE`; redefinición en línea para convertir BasicFiles en SecureFiles |
| Espacio | `DBMS_SPACE.SPACE_USAGE` en su versión para SecureFiles; el `LOBSEGMENT` puede ser mucho mayor que la tabla |

### 3.5. Compresión

| Tipo | Uso | Licencia |
| --- | --- | --- |
| **Básica** (`COMPRESS BASIC`) | Solo para cargas directas (`INSERT /*+ APPEND */`, `MOVE`, CTAS); las actualizaciones descomprimen | Incluida en Enterprise Edition |
| **Avanzada de filas** (`ROW STORE COMPRESS ADVANCED`) | OLTP: comprime también con DML convencional | **Advanced Compression** |
| Índices (prefijos, avanzada) | Índices más pequeños | Prefijos: incluida; avanzada: Advanced Compression |
| **Columnar híbrida** (HCC) | Almacenes de datos | Solo en almacenamiento de Oracle (Exadata, ZFS, etc.) |
| Asesor | `DBMS_COMPRESSION.GET_COMPRESSION_RATIO` estima la ganancia | — |

### 3.6. Papelera de reciclaje (*recycle bin*)

| Aspecto | Detalle |
| --- | --- |
| Funcionamiento | `DROP TABLE` (sin `PURGE`) renombra la tabla y sus dependientes (`BIN$...`) y los deja en la papelera: siguen ocupando espacio en su tablespace |
| Recuperación | `FLASHBACK TABLE t TO BEFORE DROP` |
| Liberación automática | Oracle elimina objetos de la papelera cuando el tablespace necesita espacio (antes de ampliar archivos autoextensibles) |
| Purga | `PURGE TABLE`, `PURGE TABLESPACE`, `PURGE RECYCLEBIN` (propia), `PURGE DBA_RECYCLEBIN` (todas) |
| Parámetro | `RECYCLEBIN = ON` (por defecto) |
| Vistas | `DBA_RECYCLEBIN`, `USER_RECYCLEBIN` |

Las aplicaciones que crean y eliminan tablas con frecuencia llenan la papelera: conviene `DROP TABLE ... PURGE` en esos procesos o purgarla periódicamente.

---

## 4. Funcionamiento interno

### 4.1. Las dos fases de `SHRINK SPACE`

```text
Fase 1 — compactación (SHRINK SPACE COMPACT):
   recorre el segmento desde el final hacia el principio; mueve las filas de los bloques finales
   a huecos de los bloques iniciales (DELETE + INSERT internos con nuevo ROWID); en línea, con DML concurrente
Fase 2 — ajuste de la HWM:
   bloqueo breve de la tabla; la HWM baja al último bloque usado; el espacio se libera al tablespace
```

Hacer la fase 1 en horario normal (`SHRINK SPACE COMPACT`) y la fase 2 en un momento tranquilo (`SHRINK SPACE`) minimiza el impacto. Como las filas cambian de `ROWID`, los disparadores de fila **no** se disparan, pero cualquier aplicación que guarde `ROWID` se ve afectada (de ahí el requisito explícito de `ROW MOVEMENT`).

### 4.2. Por qué un borrado masivo no reduce el segmento

Igual que en PostgreSQL ([S24D4](S24D4_BLOAT.md), sección 4.1), un `DELETE` libera espacio **dentro** de los bloques (reutilizable por inserciones) pero no baja la HWM: el segmento conserva su tamaño y los recorridos completos leen todos los bloques. Solo `SHRINK`, `MOVE`, la redefinición o `TRUNCATE` bajan la HWM.

---

## 5. Conceptos técnicos importantes

### 5.1. Cómo elegir la técnica

| Situación | Técnica |
| --- | --- |
| Tabla con mucho espacio libre tras purgas, en ASSM, sin dependencia de `ROWID` | `SHRINK SPACE COMPACT` + `SHRINK SPACE CASCADE` |
| Cambiar de tablespace, compresión o `PCTFREE`, con DML concurrente | `MOVE ONLINE` |
| Cambios de estructura en línea (particionar, columnas) | `DBMS_REDEFINITION` |
| Filas migradas | `MOVE` (u `ONLINE`) y ajuste de `PCTFREE` |
| Purgas recurrentes por fecha | Particionado y `DROP`/`TRUNCATE PARTITION` |
| Índices con bloques poco ocupados y búsquedas por rango afectadas | `COALESCE` o `SHRINK`; `REBUILD ONLINE` si se mide beneficio |
| Índices `UNUSABLE` | `REBUILD [ONLINE]` |
| Espacio en la papelera | `PURGE` |

### 5.2. Segmentos en Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Espacio no usado | HWM alta tras borrados; filas migradas | Tuplas muertas y espacio libre ([S24D4](S24D4_BLOAT.md)) |
| Compactación en línea nativa | `SHRINK SPACE`, `MOVE ONLINE`, `DBMS_REDEFINITION` | No nativa (`pg_repack`, `pg_squeeze`) |
| Reserva para crecimiento | `PCTFREE` | `fillfactor` |
| Filas que no caben | Encadenamiento/migración | TOAST ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md)) |
| Asesor | *Segment Advisor* | No |
| Papelera | Sí | No |

---

## 6. Ejemplos ilustrativos

### 6.1. Segmentos más grandes

```sql
SELECT owner, segment_name, partition_name, segment_type, tablespace_name,
       ROUND(bytes / 1024 / 1024 / 1024, 2) AS gb, extents
FROM   dba_segments
WHERE  owner NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
ORDER  BY bytes DESC FETCH FIRST 15 ROWS ONLY;
```

### 6.2. Ocupación de los bloques de una tabla (ASSM)

```sql
SET SERVEROUTPUT ON
DECLARE
  v_unf NUMBER; v_unfb NUMBER; v_fs1 NUMBER; v_fs1b NUMBER; v_fs2 NUMBER; v_fs2b NUMBER;
  v_fs3 NUMBER; v_fs3b NUMBER; v_fs4 NUMBER; v_fs4b NUMBER; v_full NUMBER; v_fullb NUMBER;
BEGIN
  DBMS_SPACE.SPACE_USAGE('APP_OWNER', 'SESIONES_WEB', 'TABLE',
    v_unf, v_unfb, v_fs1, v_fs1b, v_fs2, v_fs2b, v_fs3, v_fs3b, v_fs4, v_fs4b, v_full, v_fullb);
  DBMS_OUTPUT.PUT_LINE('Llenos: ' || v_full || ' | 75-100% libres: ' || v_fs4 ||
                       ' | 50-75%: ' || v_fs3 || ' | 25-50%: ' || v_fs2 || ' | 0-25%: ' || v_fs1 ||
                       ' | sin formatear: ' || v_unf);
END;
/
```

```text
Llenos: 41022 | 75-100% libres: 3112004 | 50-75%: 12044 | 25-50%: 8011 | 0-25%: 2201 | sin formatear: 0
```

Lectura: la mayoría de los bloques están casi vacíos: candidata a `SHRINK`.

### 6.3. Recomendaciones del asesor de segmentos automático

```sql
SELECT segment_owner, segment_name, segment_type, partition_name,
       ROUND(allocated_space / 1024 / 1024) AS asignado_mb,
       ROUND(reclaimable_space / 1024 / 1024) AS recuperable_mb,
       recommendations, c1 AS accion1
FROM   TABLE(DBMS_SPACE.ASA_RECOMMENDATIONS('FALSE', 'FALSE', 'FALSE'))
ORDER  BY reclaimable_space DESC;
```

### 6.4. `SHRINK` en dos fases

```sql
ALTER TABLE app_owner.sesiones_web ENABLE ROW MOVEMENT;
ALTER TABLE app_owner.sesiones_web SHRINK SPACE COMPACT;           -- en línea, horario normal
ALTER TABLE app_owner.sesiones_web SHRINK SPACE CASCADE;           -- bloqueo breve; incluye índices
```

### 6.5. `MOVE ONLINE` a otro tablespace con compresión básica

```sql
ALTER TABLE app_owner.pedidos_2023 MOVE ONLINE TABLESPACE app_hist COMPRESS;
-- Índices mantenidos (ONLINE); comprobar después:
SELECT index_name, status FROM dba_indexes WHERE table_owner = 'APP_OWNER' AND table_name = 'PEDIDOS_2023';
```

### 6.6. Filas migradas

```sql
@?/rdbms/admin/utlchain.sql                         -- crea la tabla CHAINED_ROWS
ANALYZE TABLE app_owner.clientes LIST CHAINED ROWS INTO chained_rows;
SELECT COUNT(*) FROM chained_rows WHERE table_name = 'CLIENTES';

SELECT name, value FROM v$sysstat WHERE name = 'table fetch continued row';
```

### 6.7. Índices `UNUSABLE` y su reconstrucción

```sql
SELECT owner, index_name, status FROM dba_indexes WHERE status = 'UNUSABLE'
UNION ALL
SELECT index_owner, index_name || ':' || partition_name, status FROM dba_ind_partitions WHERE status = 'UNUSABLE';

ALTER INDEX app_owner.pedidos_cliente_idx REBUILD ONLINE;
```

### 6.8. Papelera

```sql
SELECT owner, original_name, type, ts_name, droptime, ROUND(space * 8 / 1024) AS mb_aprox   -- SPACE en bloques
FROM   dba_recyclebin ORDER BY space DESC;

PURGE DBA_RECYCLEBIN;
```

---

## 7. Enfoque profesional DBA

- **Medir** el espacio de los segmentos con `DBA_SEGMENTS`, `DBMS_SPACE` y el **asesor de segmentos**.
- **Recuperar espacio en línea**: `SHRINK SPACE` en dos fases, `MOVE ONLINE`, redefinición en línea; reservar `MOVE` y exportación a ventanas.
- **Prevenir** con particionado para purgas, `PCTFREE` adecuado y compresión donde aporte (con su licencia).
- **Mantener los índices** solo con motivo: `UNUSABLE`, cambio de tablespace, beneficio medido; usar `COALESCE`/`SHRINK` e índices invisibles para probar eliminaciones.
- **Gestionar los LOB** como segmentos propios y la **papelera** como espacio ocupado.
- **Comprobar** índices y objetos tras cada reorganización.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `MOVE` sin `ONLINE` ni `UPDATE INDEXES` | Tabla bloqueada e índices `UNUSABLE` | `MOVE ONLINE` |
| `SHRINK` con aplicaciones que guardan `ROWID` | Referencias inválidas | Revisar antes de `ENABLE ROW MOVEMENT` |
| `SHRINK` en tablespace no ASSM | No admitido | `MOVE ONLINE` |
| Reconstrucciones rutinarias de índices | Coste sin beneficio | Solo con motivo |
| Compresión avanzada sin licencia | Incumplimiento | Comprobar licencias |
| Compresión básica en tablas con DML convencional | Filas descomprimidas y migradas | Solo para cargas directas o datos históricos |
| `CHAIN_CNT` esperado tras `DBMS_STATS` | No se rellena | `ANALYZE ... LIST CHAINED ROWS` |
| Papelera llena en procesos que crean tablas | Espacio ocupado | `DROP ... PURGE` o purga periódica |
| Reorganizar sin espacio | Fallo a mitad | Espacio para el segmento nuevo |
| *Redo* de las reorganizaciones | Archivado y Data Guard saturados | Por partes, vigilar |

---

## 9. Resumen conceptual

- Un **segmento** es el espacio de un objeto (tabla, partición, índice, LOB, *undo*, temporal); en ASSM tiene una **HWM** alta y baja y bloques clasificados por ocupación.
- **`PCTFREE`** reserva espacio para el crecimiento de las filas; sin él suficiente, aparecen **filas migradas** (una E/S adicional); las **encadenadas** no caben en un bloque.
- El espacio se mide con `DBA_SEGMENTS`, **`DBMS_SPACE`** y el **asesor de segmentos**, que recomienda acciones.
- Los borrados no bajan la HWM; el espacio se recupera con **`SHRINK SPACE`** (en línea, ASSM, `ROW MOVEMENT`), **`MOVE ONLINE`** (12.2+), **`DBMS_REDEFINITION`**, `TRUNCATE` u operaciones de **partición**.
- Los índices se mantienen con `REBUILD ONLINE`, `COALESCE` o `SHRINK` solo cuando hay motivo; los `UNUSABLE` se reconstruyen.
- Los **LOB** tienen sus propios segmentos; la **compresión** reduce el espacio (con distintas licencias); la **papelera** conserva el espacio de los objetos eliminados hasta purgarlos.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Space for Schema Objects (Segment Advisor, shrink, recuperación de espacio)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-space-for-schema-objects.html)
- [Oracle Database 19c — Administrator's Guide: Managing Tables (MOVE ONLINE, redefinición en línea, compresión)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Oracle Database 19c — Administrator's Guide: Managing Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-indexes.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_SPACE](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SPACE.html) y [DBMS_REDEFINITION](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_REDEFINITION.html)
- [Oracle Database 19c — SecureFiles and Large Objects Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/adlob/)
- [Oracle Database 19c — Database Licensing Information User Manual (Advanced Compression)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

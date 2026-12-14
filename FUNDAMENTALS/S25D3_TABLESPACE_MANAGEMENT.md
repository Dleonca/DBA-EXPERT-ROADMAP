# Gestión operativa de tablespaces en Oracle

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** los conceptos de tablespace (tipos, *smallfile*/*bigfile*, gestión de extensiones, ASSM, estados, cuotas, temporales, TDE, CDB, alertas de espacio, Resumable, transportables) se estudiaron en [S20D1](S20D1_TABLESPACES_ORACLE.md); los archivos de datos (crecimiento, reducción, movimiento en línea), en [S20D2](S20D2_DATAFILES.md); el *undo*, en [S20D5](S20D5_UNDO.md); los segmentos y la recuperación de espacio, en [S25D2](S25D2_SEGMENTOS.md). Este documento trata la **gestión operativa** del espacio a nivel de tablespace: la **vigilancia** y la **previsión de capacidad** (historial, tendencias, previsión de llenado); los **procedimientos** para añadir espacio con seguridad; la **reducción** de un tablespace (por qué es difícil y cómo hacerlo: mover segmentos, reducir archivos, recrear); el **movimiento de objetos** entre tablespaces (tablas, particiones, índices, LOB) en línea; la gestión operativa de **`SYSAUX`** (ocupantes y su reubicación), de **`TEMP`** y del ***undo***; el **ciclo de vida** de los datos históricos (solo lectura, compresión, almacenamiento más barato, transporte); la **eliminación** de tablespaces; y la relación con el almacenamiento subyacente (**ASM**, sistemas de archivos, FRA). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

La mayoría de las incidencias de espacio en Oracle no son técnicamente complejas, pero sí **urgentes**: un tablespace lleno detiene las inserciones (`ORA-01653`), un `TEMP` agotado hace fallar los informes (`ORA-01652`), un `SYSAUX` lleno detiene AWR y la auditoría, un grupo de discos ASM lleno impide ampliar cualquier archivo.

La gestión operativa de tablespaces busca que esas situaciones **no lleguen a producirse**:

- **vigilando** la ocupación respecto al máximo real (incluido el crecimiento automático y el almacenamiento subyacente);
- **previendo** cuándo se llenará cada tablespace a partir de su tendencia;
- **ampliando** con procedimientos seguros y con antelación;
- **devolviendo** espacio cuando se purgan datos y no se va a reutilizar;
- **organizando** los datos según su ciclo de vida.

---

## 2. Fundamentos y conceptos

### 2.1. Capas del espacio

```text
Segmentos ──► extensiones ──► archivos de datos (tamaño actual, AUTOEXTEND hasta MAXSIZE)
                                   └─► sistema de archivos / grupo de discos ASM (espacio libre real)
```

| Capa | Pregunta | Fuente |
| --- | --- | --- |
| Tablespace | ¿Cuánto ocupa respecto a su tamaño actual y a su máximo? | `DBA_TABLESPACE_USAGE_METRICS`, `DBA_DATA_FILES`, `DBA_FREE_SPACE` |
| Archivos | ¿Pueden crecer? ¿Hasta dónde? | `AUTOEXTENSIBLE`, `MAXBYTES`, `INCREMENT_BY` |
| Almacenamiento | ¿Hay espacio real para que crezcan? | `V$ASM_DISKGROUP` (`FREE_MB`, `USABLE_FILE_MB`), `df` del SO |

Un error frecuente es vigilar solo el tablespace con su máximo autoextensible, sin comprobar que el **almacenamiento** tiene espacio para que todos los archivos alcancen sus máximos: la suma de los `MAXSIZE` suele superar con creces el espacio real.

### 2.2. Previsión de capacidad

| Fuente | Información | Licencia |
| --- | --- | --- |
| **`DBA_HIST_TBSPC_SPACE_USAGE`** | Tamaño y uso de cada tablespace en cada instantánea de AWR | Diagnostics Pack |
| `DBMS_SPACE.OBJECT_GROWTH_TREND` | Tendencia por segmento | Diagnostics Pack |
| Historial propio | Trabajo programado que guarda periódicamente el uso de cada tablespace ([S23D5](S23D5_SCHEDULER.md)) | Sin licencia adicional |
| `V$DATAFILE` + `DBA_DATA_FILES` en el tiempo | Crecimiento de los archivos | — |

| Cálculo | Ejemplo |
| --- | --- |
| Crecimiento medio diario | Pendiente de la regresión lineal del uso en los últimos 30–90 días |
| Días hasta el llenado | (máximo − usado) / crecimiento diario |
| Margen de seguridad | Ampliar cuando queden menos de N días (por ejemplo, 60–90) para tener tiempo de pedir almacenamiento |

Los crecimientos **estacionales** (cierres, campañas) y las **cargas puntuales** se tienen en cuenta: la regresión sobre un periodo corto puede engañar.

### 2.3. Procedimiento para añadir espacio

| Paso | Detalle |
| --- | --- |
| 1 | Confirmar la causa (crecimiento normal, carga anómala, papelera, segmento descontrolado) antes de ampliar |
| 2 | Comprobar el espacio libre en el almacenamiento (ASM, sistema de archivos) |
| 3 | Elegir: ampliar un archivo (`RESIZE`), aumentar `MAXSIZE`, añadir un archivo (*smallfile*) o ampliar el *bigfile* |
| 4 | En Data Guard: con `STANDBY_FILE_MANAGEMENT = AUTO`, los archivos añadidos se crean en la *standby*; comprobar que tiene espacio |
| 5 | Verificar la nueva ocupación y registrar la intervención |

### 2.4. Reducir un tablespace

Reducir es más difícil que ampliar, porque un archivo solo puede reducirse hasta su **última extensión ocupada** ([S20D2](S20D2_DATAFILES.md), sección 2.4).

| Técnica | Funcionamiento | Disponibilidad |
| --- | --- | --- |
| Reducir los archivos hasta el máximo posible | `RESIZE` al tamaño calculado | En línea |
| **Mover los segmentos del final** del archivo a otro lugar | `MOVE ONLINE`, `REBUILD ONLINE`, `SHRINK`, redefinición; después reducir | En línea, por partes |
| **Vaciar y recrear**: mover todos los segmentos a un tablespace nuevo y eliminar el antiguo | `MOVE ONLINE` de todos los objetos | En línea, más trabajo |
| `DBMS_SPACE.SHRINK_TABLESPACE` (23ai, *bigfile*) | Mueve segmentos y reduce el archivo automáticamente | En línea (confirmar alcance en la versión) |
| Exportar e importar | Data Pump | Ventana |

Antes de reducir, conviene comprobar que el espacio **no se va a necesitar** pronto: reducir y volver a ampliar no aporta nada.

### 2.5. Movimiento de objetos entre tablespaces

| Objeto | Operación en línea |
| --- | --- |
| Tabla | `ALTER TABLE ... MOVE ONLINE TABLESPACE ts` (12.2+) |
| Partición | `ALTER TABLE ... MOVE PARTITION p ONLINE TABLESPACE ts [UPDATE INDEXES]` (12.1+) |
| Índice | `ALTER INDEX ... REBUILD ONLINE TABLESPACE ts` |
| Partición de índice | `ALTER INDEX ... REBUILD PARTITION p ONLINE TABLESPACE ts` |
| LOB | `ALTER TABLE ... MOVE ONLINE LOB (col) STORE AS (TABLESPACE ts)` |
| IOT | `ALTER TABLE ... MOVE ONLINE TABLESPACE ts` (con restricciones) |
| Cambios combinados | `DBMS_REDEFINITION` |

Cada movimiento genera *redo* del tamaño del objeto (salvo `NOLOGGING`, desaconsejado con Data Guard, [S20D4](S20D4_REDO_LOGS.md)) y necesita espacio libre en el destino.

---

## 3. Arquitectura y componentes

### 3.1. Gestión de `SYSAUX`

| Ocupante habitual | Control |
| --- | --- |
| **AWR** (`SM/AWR`) | Retención e intervalo ([S23D3](S23D3_AWR.md)); purgas que no avanzan |
| **Auditoría unificada** (`AUDSYS`) | Purga con `DBMS_AUDIT_MGMT` y traslado a un tablespace propio ([S21D5](S21D5_AUDITORIA.md)) |
| **Historial de estadísticas** (`SM/OPTSTAT`) | `DBMS_STATS.ALTER_STATS_HISTORY_RETENTION` (31 días por defecto); `PURGE_STATS` ([S25D4](S25D4_ESTADISTICAS_ORACLE.md)) |
| Asesores (`SM/ADVISOR`) | Purga de tareas antiguas |
| Scheduler | `LOG_HISTORY` |
| Otros componentes (XDB, Spatial, Text) | Según uso |

`V$SYSAUX_OCCUPANTS` indica el espacio de cada ocupante y, en la columna `MOVE_PROCEDURE`, el procedimiento para **reubicarlo** en otro tablespace cuando el componente lo admite.

### 3.2. Gestión de `TEMP`

| Situación | Acción |
| --- | --- |
| `ORA-01652` puntual por una consulta | Identificar la sesión y la sentencia (`V$TEMPSEG_USAGE`, ASH `TEMP_SPACE_ALLOCATED`) y corregir la consulta antes de ampliar |
| Necesidad estructural | Añadir archivos temporales o ampliar; grupos de tablespaces temporales para separar cargas |
| `TEMP` que creció por un pico | `ALTER TABLESPACE temp SHRINK SPACE KEEP n` |
| Usuarios de informes que consumen mucho | Tablespace temporal propio para esos usuarios |
| Alertas | Umbrales sobre el uso de `TEMP` (las alertas automáticas de tablespace también cubren los temporales) |

### 3.3. Gestión del *undo*

| Situación | Acción |
| --- | --- |
| `ORA-30036` | Transacción descontrolada (`V$TRANSACTION`) o tamaño insuficiente ([S20D5](S20D5_UNDO.md)) |
| *Undo* sobredimensionado tras un pico | Crear uno nuevo menor, conmutar y eliminar el antiguo ([S20D5](S20D5_UNDO.md), sección 5.2) |
| RAC | Un *undo* por instancia, dimensionados de forma coherente |

### 3.4. Ciclo de vida de los datos históricos

| Etapa | Técnica |
| --- | --- |
| Datos activos | Tablespace en almacenamiento rápido |
| Datos que dejan de modificarse | Partición movida (`MOVE PARTITION ONLINE`) a un tablespace histórico, **comprimida** |
| Datos históricos estables | Tablespace en **`READ ONLY`**: se copia una vez, puede residir en almacenamiento más barato |
| Archivo o traslado | Tablespaces transportables a una base de archivo ([S20D1](S20D1_TABLESPACES_ORACLE.md), sección 3.3) |
| Eliminación | `DROP PARTITION` / `DROP TABLESPACE` según la retención |
| Automatización | **ILM** con *Automatic Data Optimization* (políticas de compresión y movimiento según el uso; requiere Advanced Compression y *Heat Map*) |

### 3.5. Eliminación de tablespaces

| Sentencia | Efecto |
| --- | --- |
| `DROP TABLESPACE ts` | Solo si está vacío |
| `DROP TABLESPACE ts INCLUDING CONTENTS` | Elimina también los segmentos (no los archivos, salvo OMF) |
| `DROP TABLESPACE ts INCLUDING CONTENTS AND DATAFILES` | Elimina segmentos y archivos |
| `... CASCADE CONSTRAINTS` | Elimina las restricciones de otras tablas que referencian tablas del tablespace |

Antes de eliminar: comprobar los segmentos que contiene (`DBA_SEGMENTS`), los usuarios que lo tienen como tablespace por defecto, las dependencias y que existe una copia de seguridad.

---

## 4. Funcionamiento interno

### 4.1. Por qué un archivo no se reduce aunque el tablespace esté casi vacío

```text
Archivo app_data01.dbf (30 GB)
[ seg A ][ libre ......................................... ][ seg B (100 MB) ]
                                                             ↑ última extensión ocupada en el GB 29,9
ALTER DATABASE DATAFILE ... RESIZE 5G  ──►  ORA-03297: file contains used data beyond requested RESIZE value
```

Hay que **mover** el segmento B (por ejemplo, `ALTER TABLE ... MOVE ONLINE` dentro del mismo tablespace, que lo reubicará en el espacio libre del principio, o a otro tablespace) y después reducir. La consulta de [S20D2](S20D2_DATAFILES.md), sección 6.2, calcula el mínimo, y otra sobre `DBA_EXTENTS` identifica qué segmentos ocupan el final.

### 4.2. Espacio en ASM

| Columna de `V$ASM_DISKGROUP` | Significado |
| --- | --- |
| `TOTAL_MB`, `FREE_MB` | Espacio bruto (sin descontar la redundancia) |
| `REQUIRED_MIRROR_FREE_MB` | Espacio que debe quedar libre para restaurar la redundancia si falla un disco o grupo de fallo |
| **`USABLE_FILE_MB`** | Espacio realmente utilizable por archivos nuevos respetando la redundancia; **negativo** = el grupo no podría recuperar la redundancia tras un fallo |

La vigilancia debe usar `USABLE_FILE_MB`, no `FREE_MB`.

---

## 5. Conceptos técnicos importantes

### 5.1. Buenas prácticas operativas

| Práctica | Motivo |
| --- | --- |
| Vigilar tablespace **y** almacenamiento | El máximo autoextensible no garantiza espacio real |
| Previsión de llenado con margen de 60–90 días | Tiempo para conseguir almacenamiento |
| Investigar la causa antes de ampliar | Evitar alimentar un proceso descontrolado |
| Umbrales de alerta por tablespace ajustados a su tamaño | El 85 % de 10 TB son 1,5 TB libres; el de 10 GB, 1,5 GB |
| Mantener `SYSAUX` bajo control | AWR, auditoría y estadísticas |
| Usar operaciones en línea para mover y reorganizar | Sin interrupciones |
| Separar datos por ciclo de vida | Históricos en solo lectura y comprimidos |
| Documentar el procedimiento de ampliación | Respuesta rápida y homogénea ante alertas |

### 5.2. Gestión de tablespaces en Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Unidad de vigilancia | Tablespace con archivos y máximos | Sistema de archivos ([S17D1](S17D1_TABLESPACES.md)) |
| Ampliar | Archivos de datos | Ampliar el volumen |
| Reducir | Mover segmentos y reducir archivos | El espacio se libera al reescribir o eliminar relaciones |
| Datos históricos | `READ ONLY`, transportables, compresión, ILM | Particiones en otro tablespace, extensiones |
| Previsión | AWR (licencia) o historial propio | Historial propio o herramientas |

---

## 6. Ejemplos ilustrativos

### 6.1. Ocupación respecto al máximo y espacio real en ASM

```sql
SELECT m.tablespace_name, ROUND(m.used_percent, 1) AS pct_sobre_maximo,
       ROUND(m.used_space * t.block_size / POWER(1024, 3), 1)      AS usado_gb,
       ROUND(m.tablespace_size * t.block_size / POWER(1024, 3), 1) AS maximo_gb
FROM   dba_tablespace_usage_metrics m JOIN dba_tablespaces t USING (tablespace_name)
ORDER  BY m.used_percent DESC;

SELECT name, type, total_mb, free_mb, required_mirror_free_mb, usable_file_mb FROM v$asm_diskgroup;
```

### 6.2. Historial propio de uso (sin licencia del Diagnostics Pack)

```sql
CREATE TABLE dba_admin.historico_tablespaces (
  fecha DATE, tablespace_name VARCHAR2(30), usado_gb NUMBER, maximo_gb NUMBER);

BEGIN
  DBMS_SCHEDULER.CREATE_JOB(
    job_name        => 'DBA_ADMIN.HISTORICO_TABLESPACES',
    job_type        => 'PLSQL_BLOCK',
    job_action      => q'[INSERT INTO dba_admin.historico_tablespaces
                          SELECT TRUNC(SYSDATE), m.tablespace_name,
                                 m.used_space * t.block_size / POWER(1024, 3),
                                 m.tablespace_size * t.block_size / POWER(1024, 3)
                          FROM dba_tablespace_usage_metrics m JOIN dba_tablespaces t USING (tablespace_name);
                          COMMIT;]',
    repeat_interval => 'FREQ=DAILY; BYHOUR=6',
    enabled         => TRUE);
END;
/
```

### 6.3. Previsión de llenado

```sql
SELECT tablespace_name,
       ROUND(REGR_SLOPE(usado_gb, fecha - DATE '2000-01-01'), 2)               AS gb_por_dia,
       MAX(maximo_gb) - MAX(usado_gb) KEEP (DENSE_RANK LAST ORDER BY fecha)    AS gb_libres,
       ROUND((MAX(maximo_gb) - MAX(usado_gb) KEEP (DENSE_RANK LAST ORDER BY fecha))
             / NULLIF(REGR_SLOPE(usado_gb, fecha - DATE '2000-01-01'), 0))     AS dias_hasta_lleno
FROM   dba_admin.historico_tablespaces
WHERE  fecha > SYSDATE - 90
GROUP  BY tablespace_name
ORDER  BY dias_hasta_lleno NULLS LAST;
```

### 6.4. Qué segmentos ocupan el final de un archivo

```sql
SELECT owner, segment_name, partition_name, segment_type,
       MAX(block_id + blocks - 1) AS ultimo_bloque
FROM   dba_extents
WHERE  file_id = 12
GROUP  BY owner, segment_name, partition_name, segment_type
ORDER  BY ultimo_bloque DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.5. Mover objetos a un tablespace nuevo en línea

```sql
ALTER TABLE app_owner.pedidos_2024 MOVE ONLINE TABLESPACE app_hist COMPRESS;
ALTER INDEX app_owner.pedidos_2024_pk REBUILD ONLINE TABLESPACE app_hist;
ALTER TABLE app_owner.documentos MOVE ONLINE LOB (contenido) STORE AS (TABLESPACE app_lob);
```

### 6.6. Reubicar un ocupante de `SYSAUX`

```sql
SELECT occupant_name, ROUND(space_usage_kbytes / 1024) AS mb, move_procedure
FROM   v$sysaux_occupants ORDER BY space_usage_kbytes DESC;
```

```sql
-- Auditoría unificada a su propio tablespace
BEGIN
  DBMS_AUDIT_MGMT.SET_AUDIT_TRAIL_LOCATION(
    audit_trail_type           => DBMS_AUDIT_MGMT.AUDIT_TRAIL_UNIFIED,
    audit_trail_location_value => 'AUDIT_DATA');
END;
/
```

### 6.7. Reducir `TEMP` tras un pico

```sql
SELECT tablespace_name, ROUND(tablespace_size / POWER(1024, 3), 1) AS gb,
       ROUND(free_space / POWER(1024, 3), 1) AS libre_gb
FROM   dba_temp_free_space;

ALTER TABLESPACE temp SHRINK SPACE KEEP 32G;
```

### 6.8. Pasar un tablespace histórico a solo lectura

```sql
ALTER TABLESPACE app_hist_2024 READ ONLY;
-- RMAN: copia una vez; con BACKUP OPTIMIZATION ON no vuelve a copiarlo
```

---

## 7. Enfoque profesional DBA

- **Vigilar** las tres capas: tablespace, archivos y almacenamiento (ASM `USABLE_FILE_MB`, sistemas de archivos).
- **Prever** el llenado con historial (AWR con licencia o propio) y ampliar con margen.
- **Investigar** antes de ampliar y seguir un **procedimiento** documentado (incluida la *standby*).
- **Reducir** solo cuando el espacio no se vaya a reutilizar, moviendo segmentos en línea o recreando el tablespace.
- **Gestionar `SYSAUX`, `TEMP` y *undo*** con sus herramientas específicas.
- **Organizar los datos por ciclo de vida**: compresión, solo lectura, almacenamiento más barato, transporte, eliminación.
- **Eliminar** tablespaces solo tras comprobar su contenido y dependencias.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Suma de `MAXSIZE` mayor que el almacenamiento | Fallos de ampliación inesperados | Vigilar el almacenamiento |
| Vigilar `FREE_MB` de ASM | Ignorar la redundancia | `USABLE_FILE_MB` |
| Ampliar sin investigar | Alimentar un proceso descontrolado | Causa primero |
| Umbrales porcentuales únicos | Alertas tardías o ruidosas | Umbrales por tablespace |
| `SYSAUX` lleno | AWR, auditoría y estadísticas detenidos | Vigilancia y purgas |
| Ampliar `TEMP` por una consulta mala | Problema repetido | Corregir la consulta |
| Mover objetos sin espacio en el destino | Fallo a mitad | Comprobar antes |
| *Redo* de movimientos masivos | Archivado y *standby* saturados | Por partes |
| `DROP TABLESPACE ... INCLUDING CONTENTS` sin revisar | Pérdida de datos | Inventario y copia |
| Añadir archivos en el primario sin espacio en la *standby* | Aplicación del *redo* detenida | Comprobar la *standby* |

---

## 9. Resumen conceptual

- La gestión operativa de tablespaces vigila tres capas: **tablespace** (respecto al máximo), **archivos** (crecimiento) y **almacenamiento** (ASM `USABLE_FILE_MB`, sistemas de archivos).
- La **previsión de capacidad** usa el historial de uso (AWR con licencia o un historial propio) para calcular los días hasta el llenado y ampliar con margen.
- Añadir espacio sigue un **procedimiento**: causa, almacenamiento, ampliación, *standby*, verificación.
- **Reducir** exige mover los segmentos del final de los archivos (o recrear el tablespace) con operaciones **en línea**; 23ai añade la reducción de tablespaces *bigfile*.
- Los objetos se **mueven entre tablespaces** en línea (`MOVE ONLINE`, `REBUILD ONLINE`, LOB, particiones).
- **`SYSAUX`** (AWR, auditoría, estadísticas), **`TEMP`** y el ***undo*** tienen su gestión específica.
- El **ciclo de vida** de los datos (compresión, solo lectura, almacenamiento más barato, transporte, eliminación) reduce el coste y simplifica las copias.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Administrator's Guide: Managing Tablespaces](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tablespaces.html)
- [Oracle Database 19c — Administrator's Guide: Managing Space for Schema Objects](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-space-for-schema-objects.html)
- [Oracle Database 19c — Reference: `DBA_TABLESPACE_USAGE_METRICS`, `DBA_HIST_TBSPC_SPACE_USAGE`, `V$SYSAUX_OCCUPANTS`, `V$ASM_DISKGROUP`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Automatic Storage Management Administrator's Guide 19c: Managing Capacity in Disk Groups](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/)
- [Oracle Database 19c — VLDB and Partitioning Guide: Information Lifecycle Management](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 23ai — New Features Guide (reducción de tablespaces)](https://docs.oracle.com/en/database/oracle/oracle-database/23/nfcoa/)

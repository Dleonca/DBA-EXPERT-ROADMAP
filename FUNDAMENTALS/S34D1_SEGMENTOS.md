# Segmentos de Oracle por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la jerarquía bloque–extensión–segmento–tablespace se presentó en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.4); la gestión de extensiones, ASSM, la HWM y la creación diferida, en [S20D1](S20D1_TABLESPACES_ORACLE.md) (secciones 2.3, 2.4 y 4.2); los segmentos como objeto de mantenimiento (tipos, HWM alta y baja, `PCTFREE`, filas migradas, medición, asesor, `SHRINK`, `MOVE`, LOB, compresión, papelera), en [S25D2](S25D2_SEGMENTOS.md). Este documento abre la semana de almacenamiento estudiando el **segmento como estructura interna**: la relación entre **objeto lógico**, **número de objeto** y **número de objeto de datos**; el **bloque de cabecera del segmento** y lo que contiene (mapa de extensiones, marcas de agua, punteros a los mapas de bits o listas libres); la **organización interna con ASSM** (bloques de mapa de bits de niveles 1, 2 y 3) frente a la gestión manual; los **segmentos de los distintos objetos** (tablas, índices, particiones, LOB, IOT, clústeres) y cuándo un objeto **no** tiene segmento; los **segmentos temporales** y de **_undo_** como casos especiales; el **ciclo de vida** de un segmento (creación, crecimiento, truncado, borrado) y su efecto en el número de objeto de datos; y la **inspección** de la cabecera (`DBA_SEGMENTS`, `DBMS_SPACE`, volcados). Las extensiones se estudian en [S34D2](S34D2_EXTENTS.md), los bloques en [S34D3](S34D3_BLOQUES.md) y el espacio dentro del segmento en [S34D4](S34D4_ESPACIO.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Para el usuario existe una tabla; para el motor existe un **segmento**: un conjunto de extensiones, con un bloque de cabecera que sabe dónde están, hasta dónde se ha usado el espacio y cómo encontrar bloques con hueco para nuevas filas. Toda operación de espacio (inserción, recorrido completo, `TRUNCATE`, `SHRINK`, carga directa) pasa por las estructuras del segmento.

Conocerlas permite entender:

- por qué un recorrido completo lee bloques vacíos (HWM) y por qué `TRUNCATE` es instantáneo;
- por qué cambia el `DATA_OBJECT_ID` y qué consecuencias tiene;
- de dónde salen esperas como `buffer busy waits` sobre la **cabecera del segmento** o los **bloques de mapa de bits**;
- qué objetos ocupan espacio y cuáles no;
- cómo leer `DBA_SEGMENTS.HEADER_FILE`/`HEADER_BLOCK` y un volcado de la cabecera cuando hace falta.

---

## 2. Fundamentos y conceptos

### 2.1. Objeto lógico y segmento

| Concepto | Detalle |
| --- | --- |
| **Objeto** | Entrada del diccionario (`OBJ$`): tabla, índice, partición, LOB...; identificado por **`OBJECT_ID`** (`OBJ#`) |
| **Segmento** | Espacio físico asociado a un objeto **con almacenamiento**; identificado por el tablespace, el archivo y el bloque de su **cabecera** (`SEG$`, `DBA_SEGMENTS`) |
| **Número de objeto de datos** (`DATA_OBJECT_ID`, `DATAOBJ#`) | Identifica la **versión física** del segmento; es el que aparece en los `ROWID` y en las cabeceras de los bloques |
| Por qué dos números | El `OBJECT_ID` es estable durante la vida del objeto; el `DATA_OBJECT_ID` **cambia** cuando el segmento se **recrea** (`TRUNCATE`, `MOVE`, `REBUILD`, `ALTER TABLE ... SHRINK` no lo cambia) |
| Utilidad del cambio | Los bloques del segmento antiguo que queden en la caché o en el disco no se confunden con los del nuevo (su `DATAOBJ#` no coincide) |

### 2.2. Objetos con y sin segmento

| Objeto | Segmento |
| --- | --- |
| Tabla normal (*heap*) | Uno (tipo `TABLE`) |
| Tabla particionada | **Ninguno** propio: cada **partición** (o subpartición) tiene el suyo (`TABLE PARTITION`, `TABLE SUBPARTITION`) |
| Índice | Uno (`INDEX`), o uno por partición (`INDEX PARTITION`) |
| Tabla organizada por índice (IOT) | El segmento es el del **índice** de clave primaria (`INDEX`); más un segmento de **desbordamiento** opcional |
| Columna LOB | Segmento de **LOB** (`LOBSEGMENT`) y segmento de **índice de LOB** (`LOBINDEX`), salvo valores pequeños guardados en la fila |
| Clúster | Un segmento compartido por las tablas del clúster (`CLUSTER`) |
| Vista, sinónimo, secuencia, procedimiento | Ninguno |
| Tabla temporal global | Segmento **temporal** creado al usarse, en el tablespace temporal, por sesión o transacción |
| Tabla vacía con creación diferida | Ninguno hasta la primera fila ([S20D1](S20D1_TABLESPACES_ORACLE.md), sección 4.2) |
| Tabla externa | Ninguno (los datos están fuera de la base) |
| Índice `UNUSABLE` (11gR2+) | Su segmento se **libera** |

### 2.3. El bloque de cabecera del segmento

| Contenido | Uso |
| --- | --- |
| **Mapa de extensiones** (*extent map*) | Lista de las extensiones: archivo relativo, bloque inicial, longitud; si no cabe en la cabecera, continúa en **bloques de mapa de extensiones** adicionales |
| Control de extensiones | Número de extensiones y de bloques, última extensión asignada |
| **Marcas de agua** | HWM alta y, con ASSM, HWM baja ([S25D2](S25D2_SEGMENTOS.md), sección 2.2) |
| Con **ASSM** | Bloque de mapa de bits de nivel 3 (normalmente dentro de la propia cabecera) y punteros a los de nivel 2 |
| Con gestión **manual** | Listas de bloques libres (*freelists*) del segmento y, si hay, grupos de listas libres |
| Ubicación | `DBA_SEGMENTS.HEADER_FILE`, `HEADER_BLOCK` |

### 2.4. Organización con ASSM

| Nivel | Qué es | Qué registra |
| --- | --- | --- |
| **L1** (*first-level bitmap block*) | Bloque de mapa de bits que cubre un rango de bloques de datos (de 16 a 1 024 según el tamaño del segmento) | El **estado** de cada bloque: sin formatear, lleno, 0–25 %, 25–50 %, 50–75 %, 75–100 % libre |
| **L2** | Bloque que apunta a muchos L1 | Para cada L1, su "mejor" grado de espacio libre |
| **L3** | Normalmente en la **cabecera del segmento**; segmentos enormes pueden tener L3 adicionales | Apunta a los L2 |
| Situación física | En una extensión nueva, los primeros bloques suelen ser bloques L1 (y, en la primera, L2 y la cabecera); el resto son bloques de datos |

```text
Primera extensión de una tabla con ASSM (bloques de 8 KB, extensión de 64 KB = 8 bloques):
  bloque 0: L1 (mapa de bits de primer nivel)
  bloque 1: L2
  bloque 2: cabecera del segmento (incluye el L3 y el mapa de extensiones)   ← DBA_SEGMENTS.HEADER_BLOCK
  bloques 3–7: datos
```

| Ventaja de ASSM | Detalle |
| --- | --- |
| Concurrencia | Las sesiones se reparten entre distintos L1 según su proceso o instancia: menos contención que con una única lista libre |
| Sin parámetros | `FREELISTS`, `FREELIST GROUPS` y `PCTUSED` se ignoran |
| Coste | Bloques de "metadatos" adicionales; HWM baja/alta y bloques sin formatear entre ellas |

### 2.5. Gestión manual (MSSM), para comparar

| Elemento | Detalle |
| --- | --- |
| **Listas libres** | Listas enlazadas de bloques con espacio por debajo de `PCTUSED` |
| Contención | Todas las sesiones compiten por la cabeza de la lista: se mitigaba con `FREELISTS` y `FREELIST GROUPS` |
| Situación actual | Solo en tablespaces con `SEGMENT SPACE MANAGEMENT MANUAL` (por ejemplo, algunos segmentos del diccionario); no recomendada para objetos de aplicación |

---

## 3. Arquitectura y componentes

### 3.1. Segmentos especiales

| Tipo | Particularidades |
| --- | --- |
| **Temporales** (`TEMPORARY`) | Para ordenaciones, *hash* y tablas temporales: en el tablespace temporal existe un **segmento de ordenación** por tablespace, compartido, cuyas extensiones se reparten entre sesiones y se reutilizan sin devolverse ([S34D2](S34D2_EXTENTS.md), sección 3.2) |
| Temporales en tablespaces permanentes | Se crean durante `CREATE INDEX`, `CREATE TABLE AS SELECT` o `MOVE`: el nuevo segmento es temporal hasta que la operación termina y se convierte en permanente; si falla, SMON lo limpia |
| **De *undo*** (`TYPE2 UNDO`) | Su cabecera contiene la **tabla de transacciones** ([S33D1](S33D1_UNDO_INTERNALS.md)) |
| **LOB** (SecureFiles) | Gestión de espacio propia (extensiones variables, "*chunks*", espacio para versiones anteriores según `RETENTION`), distinta de ASSM ([S25D2](S25D2_SEGMENTOS.md), sección 3.4) |
| *Bootstrap* y diccionario | Segmentos en `SYSTEM` con gestión especial (por ejemplo, el *bootstrap* `BOOTSTRAP$`, cuya ubicación está fijada en la cabecera del archivo de `SYSTEM`) |

### 3.2. Vistas y paquetes

| Fuente | Contenido |
| --- | --- |
| `DBA_SEGMENTS` | Propietario, nombre, partición, tipo, tablespace, `HEADER_FILE`, `HEADER_BLOCK`, `BYTES`, `BLOCKS`, `EXTENTS`, `SEGMENT_SUBTYPE` (`ASSM`, `MSSM`, `SECUREFILE`) |
| `DBA_OBJECTS` | `OBJECT_ID` y `DATA_OBJECT_ID` |
| `DBA_EXTENTS` | Extensiones de cada segmento ([S34D2](S34D2_EXTENTS.md)) |
| `DBMS_SPACE.SPACE_USAGE` | Bloques por estado (ASSM) |
| `DBMS_SPACE.UNUSED_SPACE` | Bloques por encima de la HWM |
| `SYS.SEG$` | Tabla del diccionario de segmentos (consulta interna) |
| `V$SEGMENT_STATISTICS` | Lecturas, esperas de búfer y de ITL por segmento |

### 3.3. Esperas relacionadas con las estructuras del segmento

| Espera | Bloque implicado | Causa típica |
| --- | --- | --- |
| `buffer busy waits` sobre la **cabecera del segmento** | Cabecera (`HEADER_BLOCK`) | Asignación de extensiones frecuente, segmentos MSSM con una lista libre |
| `buffer busy waits` sobre bloques **L1/L2** | Clases `1st level bmb`, `2nd level bmb` en `V$WAITSTAT` | Inserciones muy concurrentes en el mismo rango |
| `enq: HW - contention` | HWM | Avance de la HWM muy frecuente (LOB, cargas concurrentes) ([S33D4](S33D4_LOCKS.md), sección 2.5) |
| `enq: FB - contention` | Formateo de bloques | Muchas sesiones formateando bloques nuevos |

`V$WAITSTAT` distingue por **clase de bloque**: `segment header`, `data block`, `undo header`, `undo block`, `1st level bmb`, `2nd level bmb`, `3rd level bmb`, `extent map`, `file header block`...

---

## 4. Funcionamiento interno

### 4.1. Ciclo de vida de un segmento

```text
CREATE TABLE t (...)             → objeto en OBJ$ (OBJECT_ID = DATA_OBJECT_ID = 88211); sin segmento (diferido)
INSERT primera fila              → asignar primera extensión, formatear L1, L2, cabecera; HWM tras los metadatos
INSERT masivo                     → formatear bloques, avanzar HWM, nuevas extensiones (S34D2), nuevos L1
DELETE de todas las filas         → bloques marcados con espacio libre; HWM y extensiones sin cambios
TRUNCATE TABLE t                  → nuevo DATA_OBJECT_ID (88412), HWM al inicio, extensiones liberadas salvo
                                    la inicial (DROP STORAGE por defecto); sin generar undo de las filas
ALTER TABLE t MOVE                → nuevo segmento (temporal durante la operación), nuevo DATA_OBJECT_ID;
                                    los índices quedan UNUSABLE salvo UPDATE INDEXES o MOVE ONLINE
DROP TABLE t                      → con papelera: segmento renombrado (BIN$...) y conservado; con PURGE: liberado
```

### 4.2. Por qué `TRUNCATE` es inmediato

| Paso | Coste |
| --- | --- |
| Pedir el bloqueo `TM` exclusivo | Esperar transacciones en curso |
| *Checkpoint* de objeto | Escribir bloques sucios del objeto (`enq: KO`/`RO`) |
| Cambiar el `DATA_OBJECT_ID` | Los bloques antiguos quedan "huérfanos" sin necesidad de borrarlos |
| Reiniciar la cabecera y la HWM | Unos pocos bloques |
| Liberar extensiones | Actualizar los mapas de bits del archivo ([S34D2](S34D2_EXTENTS.md)) |
| No hay *undo* de las filas | Por eso `TRUNCATE` es DDL y no se puede revertir |

---

## 5. Conceptos técnicos importantes

### 5.1. Consecuencias prácticas

| Hecho interno | Consecuencia |
| --- | --- |
| La HWM no baja con `DELETE` | Recorridos completos leen bloques vacíos ([S25D2](S25D2_SEGMENTOS.md), sección 4.2) |
| `DATA_OBJECT_ID` cambia al recrear | Scripts que relacionan `V$BH.OBJD`, `X$BH.OBJ`, `ROW_WAIT_OBJ#` o `ROWID` deben usar `DATA_OBJECT_ID` |
| Cabecera del segmento como punto único | Contención en asignaciones muy frecuentes: extensiones mayores |
| Tablas particionadas sin segmento propio | El espacio se mira por partición |
| Segmentos de LOB e índices de LOB separados | El espacio de una tabla con LOB está en varios segmentos |

### 5.2. Segmentos de Oracle frente a relaciones de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md)) |
| --- | --- | --- |
| Unidad física | Segmento: extensiones dentro de archivos de datos compartidos | Relación: archivos propios (`relfilenode`, segmentos de 1 GB) |
| Identidad física | `DATA_OBJECT_ID` (cambia al recrear) | `relfilenode` (cambia con `TRUNCATE`, `VACUUM FULL`, `CLUSTER`) |
| Metadatos de espacio | Cabecera + mapas de bits L1/L2/L3 dentro del segmento | Mapa de espacio libre (`_fsm`) y de visibilidad (`_vm`) en archivos aparte |
| Marca de agua | HWM | Tamaño del archivo (se trunca al final con `VACUUM` si las páginas finales están vacías) |
| Valores grandes | Segmentos LOB | Tabla TOAST |
| Tablas particionadas | Segmentos por partición | Relaciones por partición |

---

## 6. Ejemplos ilustrativos

### 6.1. Cabecera y tipo de gestión de los segmentos de un esquema

```sql
SELECT segment_name, partition_name, segment_type, segment_subtype, tablespace_name,
       header_file, header_block, extents, blocks
FROM   dba_segments WHERE owner = 'APP' ORDER BY blocks DESC FETCH FIRST 15 ROWS ONLY;
```

### 6.2. `OBJECT_ID` frente a `DATA_OBJECT_ID` antes y después de `TRUNCATE`

```sql
SELECT object_id, data_object_id FROM dba_objects WHERE owner = 'APP' AND object_name = 'CARGA_DIA';
TRUNCATE TABLE app.carga_dia;
SELECT object_id, data_object_id FROM dba_objects WHERE owner = 'APP' AND object_name = 'CARGA_DIA';
-- OBJECT_ID igual; DATA_OBJECT_ID nuevo
```

### 6.3. Segmentos de una tabla con LOB y particiones

```sql
SELECT segment_name, partition_name, segment_type, ROUND(bytes/1024/1024) AS mb
FROM   dba_segments
WHERE  owner = 'APP'
AND   (segment_name = 'DOCUMENTOS'
       OR segment_name IN (SELECT segment_name FROM dba_lobs WHERE owner = 'APP' AND table_name = 'DOCUMENTOS')
       OR segment_name IN (SELECT index_name   FROM dba_lobs WHERE owner = 'APP' AND table_name = 'DOCUMENTOS'));
```

### 6.4. Espacio por encima de la HWM

```sql
DECLARE
  tb NUMBER; tby NUMBER; ub NUMBER; uby NUMBER; lf NUMBER; lb NUMBER; lbl NUMBER;
BEGIN
  DBMS_SPACE.UNUSED_SPACE('APP', 'PEDIDOS', 'TABLE', tb, tby, ub, uby, lf, lb, lbl);
  DBMS_OUTPUT.PUT_LINE('Bloques totales: ' || tb || '  sin usar (sobre la HWM): ' || ub
                       || '  último bloque usado: archivo ' || lf || ', bloque ' || lb);
END;
/
```

### 6.5. Esperas por clase de bloque

```sql
SELECT class, count, time FROM v$waitstat WHERE count > 0 ORDER BY time DESC;
```

### 6.6. Volcado de la cabecera de un segmento (pruebas o caso de Soporte)

```sql
-- HEADER_FILE = 7, HEADER_BLOCK = 4098 (de DBA_SEGMENTS)
ALTER SYSTEM DUMP DATAFILE 7 BLOCK 4098;
```

```text
  Extent Control Header
  -----------------------------------------------------------------
  Extent Header:: spare1: 0      spare2: 0      #extents: 23     #blocks: 6016
                  last map  0x00000000  #maps: 0      offset: 2716
      Highwater::  0x01c017ff  ext#: 22     blk#: 383    ext size: 1024
  #blocks in seg. hdr's freelists: 0
  #blocks below: 5891
  mapblk  0x00000000  offset: 22
                   Unlocked
  --------------------------------------------------------
  Low HighWater Mark :
      Highwater::  0x01c0177f  ext#: 22     blk#: 255    ext size: 1024
  ...
  Extent Map
  -----------------------------------------------------------------
   0x01c01000  length: 8
   0x01c01008  length: 8
   ...
```

(Formato ilustrativo y dependiente de la versión: número de extensiones y bloques, HWM alta y baja con su extensión y bloque, y el mapa de extensiones.)

---

## 7. Enfoque profesional DBA

- **Distinguir objeto y segmento**, `OBJECT_ID` y `DATA_OBJECT_ID`, y usar el adecuado en cada vista.
- **Saber qué objetos tienen segmento** (particiones, LOB, IOT, temporales, creación diferida).
- **Conocer la cabecera del segmento** y la jerarquía L1/L2/L3 de ASSM, para interpretar las esperas por clase de bloque.
- **Entender el ciclo de vida** del segmento y lo que hace realmente `TRUNCATE`, `MOVE` o `DROP`.
- **Usar `DBMS_SPACE` y `V$WAITSTAT`** antes de recurrir a volcados.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Usar `OBJECT_ID` en lugar de `DATA_OBJECT_ID` con `ROWID` o `V$BH` | Resultados vacíos o erróneos tras `TRUNCATE`/`MOVE` | `DATA_OBJECT_ID` |
| Medir solo el segmento de la tabla | Olvidar LOB e índices | Sumar todos los segmentos relacionados |
| Tablespaces con MSSM para objetos de aplicación | Contención en listas libres | ASSM |
| Volcados de bloques en producción | Trazas y carga | Solo diagnóstico puntual |
| Segmentos temporales huérfanos tras operaciones fallidas | Espacio ocupado temporalmente | SMON los limpia; vigilar en el registro de alertas |

---

## 9. Resumen conceptual

- Un **segmento** es el espacio físico de un objeto con almacenamiento; el **`DATA_OBJECT_ID`** identifica su versión física y cambia al recrearlo (`TRUNCATE`, `MOVE`, `REBUILD`).
- Las tablas particionadas no tienen segmento propio; LOB, índices de LOB, IOT y clústeres tienen segmentos específicos; vistas, tablas externas y tablas vacías con creación diferida no tienen.
- El **bloque de cabecera** contiene el **mapa de extensiones**, las **marcas de agua** y los punteros a los mapas de bits (ASSM) o a las listas libres (manual).
- Con **ASSM**, los bloques de mapa de bits **L1** registran el estado de cada bloque de datos, los **L2** resumen los L1 y el **L3** (en la cabecera) apunta a los L2; esto reparte la concurrencia de las inserciones.
- Los segmentos **temporales**, de ***undo*** y **LOB** tienen gestión específica.
- `TRUNCATE` es inmediato porque cambia el `DATA_OBJECT_ID`, reinicia la cabecera y libera extensiones sin tocar las filas; las esperas por clase de bloque (`V$WAITSTAT`) señalan contención en cabeceras y mapas de bits.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Logical Storage Structures (Overview of Segments, Segment Space and the High Water Mark)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
- [Oracle Database 19c — Administrator's Guide: Managing Space for Schema Objects](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-space-for-schema-objects.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_SPACE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SPACE.html)
- [Oracle Database 19c — Reference: `DBA_SEGMENTS`, `DBA_OBJECTS`, `V$WAITSTAT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

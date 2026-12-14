# El bloque de datos de Oracle por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** las partes de un bloque (cabecera, directorios, espacio libre, filas) se enumeraron en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.4.1); los tamaños de bloque no estándar, en [S20D1](S20D1_TABLESPACES_ORACLE.md) (sección 2.5); `DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT`, `DBVERIFY` y RMAN `VALIDATE`, en [S20D2](S20D2_DATAFILES.md) (sección 3.2); la ITL y el byte de bloqueo, en [S33D1](S33D1_UNDO_INTERNALS.md) (sección 2.4); las filas migradas y encadenadas, en [S25D2](S25D2_SEGMENTOS.md) (sección 2.3). Este documento estudia el **formato** del bloque capa por capa: la **capa de caché** (tipo, formato, dirección del bloque, SCN, secuencia, indicadores, suma de verificación y **cola** de comprobación); la **capa de transacción** (cabecera, SCN de limpieza, ITL); la **capa de datos** (cabecera de datos, directorio de tablas, **directorio de filas**, espacio libre); el **formato de fila** (indicadores, byte de bloqueo, número de columnas, longitudes, `NULL`, piezas de fila y el límite de 255 columnas); el **`ROWID`** y su relación con la dirección del bloque; los **tipos** de bloque; la elección del **tamaño de bloque**; los **bloques fracturados** y las escrituras perdidas; los bloques de **índice** y **comprimidos**; y la lectura de un **volcado** de bloque. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

El bloque es la unidad de E/S, de caché, de bloqueo de fila y de recuperación de Oracle. Todo lo estudiado en el mes converge en él:

- la *buffer cache* guarda bloques;
- el *redo* describe cambios sobre bloques;
- la lectura consistente reconstruye bloques;
- los bloqueos de fila viven en el bloque;
- el espacio se gestiona por bloques.

Conocer su formato byte a byte no es una tarea diaria, pero sí la base para:

- interpretar volcados en casos de corrupción o de Soporte;
- entender el espacio que ocupa realmente una fila;
- comprender por qué un bloque se detecta como **fracturado** o **corrupto**;
- razonar sobre el efecto de `PCTFREE`, `INITRANS` o el tamaño de bloque.

---

## 2. Fundamentos y conceptos

### 2.1. Las tres capas del bloque

```text
┌───────────────────────────────────────────────────────────────┐
│ Capa de caché (20 bytes): tipo, formato, RDBA, SCN, seq, flags,│
│                           checksum                             │
├───────────────────────────────────────────────────────────────┤
│ Capa de transacción: cabecera (tipo, objeto, SCN de limpieza,  │
│                      nº de ITL, ...) + ITL (24 bytes cada una) │
├───────────────────────────────────────────────────────────────┤
│ Capa de datos: cabecera de datos (nº de filas, espacio libre…) │
│                directorio de tablas                            │
│                directorio de filas (2 bytes por fila)  ↓ crece │
│                                                                │
│                ESPACIO LIBRE                                   │
│                                                                │
│                filas (se insertan desde el final)      ↑ crece │
├───────────────────────────────────────────────────────────────┤
│ Cola (4 bytes): parte baja del SCN + tipo + secuencia          │
└───────────────────────────────────────────────────────────────┘
```

### 2.2. Capa de caché

| Campo | Contenido |
| --- | --- |
| Tipo | Tipo de bloque (por ejemplo, `0x06` = datos de tabla o índice, `0x02` = *undo*, `0x01` = cabecera de *undo*, `0x20`–`0x23` = mapas de bits ASSM y cabecera del segmento) |
| Formato | Versión del formato de bloque |
| **RDBA** | Dirección relativa del bloque: número de archivo relativo + número de bloque; permite detectar un bloque escrito en una posición equivocada |
| **SCN** | SCN del último cambio del bloque |
| **Secuencia** | Número de cambio dentro del mismo SCN |
| Indicadores | Por ejemplo, bloque con suma de verificación, bloque nuevo, con *delayed logging* |
| Suma de verificación | Calculada al escribir si `DB_BLOCK_CHECKSUM` está activo |
| **Cola** (últimos 4 bytes) | Parte baja del SCN, tipo y secuencia: debe coincidir con la cabecera; si no coincide, el bloque está **fracturado** (escritura parcial) |

### 2.3. Capa de transacción

| Campo | Contenido |
| --- | --- |
| Tipo y `DATAOBJ#` | Número de objeto de datos del segmento ([S34D1](S34D1_SEGMENTOS.md), sección 2.1) |
| SCN de limpieza (*cleanout SCN*) | Último SCN en el que se limpió el bloque |
| `itc` | Número de entradas de ITL (como mínimo `INITRANS`, por defecto 2 en tablas) |
| Indicadores | Por ejemplo, bloque en una lista libre (MSSM) o estado ASSM |
| **ITL** | 24 bytes por entrada: XID, UBA, indicadores, número de filas bloqueadas, SCN/FSC ([S33D1](S33D1_UNDO_INTERNALS.md), sección 2.4) |

### 2.4. Capa de datos

| Campo | Contenido |
| --- | --- |
| Cabecera de datos | Número de tablas en el bloque (1 salvo clústeres), número de filas, punteros al inicio y al final del espacio libre, espacio disponible (`avsp`), espacio total reutilizable (`tosp`) |
| Directorio de tablas | Para clústeres: qué rango del directorio de filas pertenece a cada tabla |
| **Directorio de filas** | 2 bytes por fila: desplazamiento de la fila dentro del bloque; el número de entrada es el **número de fila** del `ROWID` |
| Espacio libre | Entre el directorio de filas y los datos |
| Filas | Se insertan desde el final del bloque hacia el principio |

| Comportamiento | Detalle |
| --- | --- |
| Borrado | La fila se marca como borrada (indicador), su espacio cuenta como reutilizable tras la confirmación; la entrada del directorio se conserva hasta poder reutilizarse |
| Actualización que alarga la fila | Si cabe en el espacio libre, la fila se reescribe en otra posición del bloque (el directorio apunta a la nueva) |
| **Compactación** del bloque | Cuando hace falta espacio contiguo, Oracle reorganiza las filas dentro del bloque (*block coalesce*), sin cambiar los `ROWID` |
| Fila que no cabe | Migración a otro bloque ([S25D2](S25D2_SEGMENTOS.md), sección 2.3) |

### 2.5. Formato de fila

| Parte | Tamaño | Contenido |
| --- | --- | --- |
| **Indicadores** (*flag*) | 1 byte | `H` cabecera de fila, `F` primera pieza, `L` última pieza, `D` borrada, `K` clave de clúster, `C` miembro de clúster... (`--H-FL--` = fila completa en una pieza) |
| **Byte de bloqueo** | 1 byte | Índice de la ITL de la transacción que la bloquea (0 = sin bloqueo) |
| Número de columnas | 1 byte | Columnas almacenadas en esta pieza |
| Puntero a la siguiente pieza | 6 bytes (si existe) | Para filas migradas o encadenadas |
| Por cada columna | Longitud (1 byte si ≤ 250; `0xFE` + 2 bytes si es mayor) + datos | **`NULL`** = un byte `0xFF`; los **`NULL` finales** no se almacenan |

| Consecuencias | Detalle |
| --- | --- |
| Sobrecarga | ~3 bytes por fila + 1–3 bytes por columna + 2 bytes en el directorio de filas |
| Columnas que suelen ser `NULL` al final | No ocupan espacio: conviene situarlas al final de la tabla |
| **255 columnas** por pieza | Las filas con más de 255 columnas se dividen en varias piezas (encadenamiento **dentro** del bloque, o entre bloques) |
| Tipos internos | `NUMBER` en formato decimal de longitud variable (1–22 bytes); `DATE` 7 bytes; `VARCHAR2` con su longitud real |

### 2.6. El `ROWID`

| Formato extendido (10 bytes) | Bits | Significado |
| --- | --- | --- |
| Número de objeto de datos | 32 | `DATA_OBJECT_ID` del segmento |
| Archivo relativo | 10 | `RELATIVE_FNO` (de ahí el límite de 1 023 archivos por tablespace *smallfile*) |
| Bloque | 22 | Número de bloque dentro del archivo |
| Fila | 16 | Entrada en el directorio de filas |

| Variante | Detalle |
| --- | --- |
| Representación | Base 64 de 18 caracteres: `OOOOOOFFFBBBBBBRRR` |
| *Bigfile* | Archivo relativo y bloque se combinan en un número de bloque de 32 bits (un único archivo por tablespace) |
| `ROWID` restringido (6 bytes) | Se usa dentro de los índices de tablas no particionadas (el objeto está implícito) |
| `UROWID` | Para IOT (lógico, basado en la clave primaria) |
| Herramientas | `DBMS_ROWID` (`ROWID_OBJECT`, `ROWID_RELATIVE_FNO`, `ROWID_BLOCK_NUMBER`, `ROWID_ROW_NUMBER`, `ROWID_CREATE`) |

---

## 3. Arquitectura y componentes

### 3.1. Bloques de índice y comprimidos

| Tipo | Particularidades |
| --- | --- |
| **Hoja de índice B*-tree** | Misma capa de caché y de transacción; en la capa de datos, entradas ordenadas: clave + `ROWID` (+ indicadores y byte de bloqueo); punteros a las hojas vecinas (lista doblemente enlazada) |
| Rama de índice | Entradas con prefijos de clave y punteros (DBA) a los bloques del nivel inferior |
| Divisiones | 50/50 en general; **90/10** cuando se inserta la clave más alta (claves crecientes) ([S34D4](S34D4_ESPACIO.md), sección 3.3) |
| Compresión de prefijos de índice | Las partes repetidas de la clave se guardan una vez por bloque |
| **Compresión básica / avanzada de filas** (OLTP) | Una **tabla de símbolos** en el bloque guarda los valores repetidos; las filas referencian esos símbolos |
| Compresión híbrida en columnas (HCC) | Solo en almacenamiento de Oracle (Exadata, ZFS, ciertos sistemas): unidades de compresión que abarcan varios bloques, organizadas por columnas |

### 3.2. Tamaño de bloque

| Aspecto | Detalle |
| --- | --- |
| `DB_BLOCK_SIZE` | Fijado al crear la base (8 KB habitual; 2, 4, 16, 32 KB posibles según la plataforma) |
| Tablespaces con otro tamaño | Requieren su propia caché (`DB_nK_CACHE_SIZE`); uso principal: transportar tablespaces entre bases con tamaños distintos |
| Bloques mayores | Menos sobrecarga relativa por bloque, índices menos profundos, más filas por E/S; pero más contención por bloque (más filas por bloque) y más memoria por bloque leído |
| Bloques menores | Menos contención, más E/S para recorridos |
| Recomendación | 8 KB salvo motivo medido; los tamaños distintos por tablespace complican la gestión de memoria |
| Alineación | El bloque debe ser múltiplo del sector del almacenamiento (512 B o 4 KB) |

### 3.3. Bloques fracturados y escrituras perdidas

| Situación | Detección | Origen |
| --- | --- | --- |
| **Bloque fracturado** | La cola no coincide con la cabecera, o falla la suma de verificación | Escritura interrumpida a mitad (corte de energía sin protección de escritura atómica); copia de archivos en caliente con herramientas del SO fuera del modo `BEGIN BACKUP` |
| `BEGIN BACKUP` | En ese modo, el primer cambio de cada bloque registra **el bloque completo** en el *redo* para poder reparar fracturas al restaurar (de ahí el aumento de *redo*) | |
| RMAN | Relee los bloques fracturados al copiar: no necesita el modo `BEGIN BACKUP` | |
| **Escritura perdida** | El almacenamiento confirmó una escritura que no hizo: el bloque es válido pero antiguo | `DB_LOST_WRITE_PROTECT` (registra en el *redo* las lecturas de bloques para compararlas en la *standby*); en 18c+, **protección de escrituras perdidas con tablespaces de sombra** (*shadow lost write protection*) |
| Corrupción **lógica** | Estructura incoherente dentro de un bloque con suma correcta | `DB_BLOCK_CHECKING` |
| Errores | `ORA-01578` (corrupción física detectada al leer), `ORA-00600 [kdsgrp1]` y otros internos (lógica) | |

---

## 4. Funcionamiento interno

### 4.1. Volcado de un bloque de tabla

```sql
SELECT DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID) AS f, DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID) AS b
FROM   app.cuentas WHERE id = 7;
ALTER SYSTEM DUMP DATAFILE 7 BLOCK 4542;      -- pruebas o caso de Soporte
```

```text
Block header dump:  0x01c011be
 Object id on Block? Y
 seg/obj: 0x158a3  csc:  0x0000000005409e1a  itc: 2  flg: E  typ: 1 - DATA
     brn: 0  bdba: 0x1c01180 ver: 0x01 opc: 0
     inc: 0  exflg: 0

 Itl           Xid                  Uba         Flag  Lck        Scn/Fsc
0x01   0x0005.00c.00000fb5  0x01401c8f.0214.02  --U-    1  scn 0x0000.05409e2e
0x02   0x0000.000.00000000  0x00000000.0000.00  ----    0  fsc 0x0000.00000000

data_block_dump,data header at 0x7f3a1c0a5064
===============
tsiz: 0x1f98            ← espacio total para datos
hsiz: 0x24              ← tamaño de la cabecera de datos y directorios
pbl: 0x7f3a1c0a5064
     76543210
flag=--------
ntab=1                  ← tablas en el bloque
nrow=9                  ← filas
frre=-1
fsbo=0x24               ← inicio del espacio libre
fseo=0x1b2c             ← fin del espacio libre
avsp=0x1b08             ← espacio disponible
tosp=0x1b08
0xe:pti[0]  nrow=9  offs=0
0x12:pri[0] offs=0x1f6d ← directorio de filas
...
block_row_dump:
tab 0, row 7, @0x1e4a
tl: 29 fb: --H-FL-- lb: 0x1  cc: 4      ← longitud total, indicadores, byte de bloqueo (ITL 1), columnas
col  0: [ 2]  c1 08                     ← NUMBER 7
col  1: [ 9]  4d 41 52 49 41 20 47 4f 4d  ← VARCHAR2 'MARIA GOM'
col  2: [ 4]  c3 02 15 33               ← NUMBER
col  3: [ 7]  78 7e 0c 0e 0b 03 0f      ← DATE
end_of_block_dump
```

(Formato ilustrativo y dependiente de la versión. `seg/obj` es el `DATA_OBJECT_ID` en hexadecimal; `csc` el SCN de limpieza; `lb: 0x1` indica que la fila está bloqueada por la ITL 1, cuya transacción figura como confirmada (`U`, limpieza rápida con SCN de cota superior): el byte de bloqueo se limpiará en una limpieza diferida posterior.)

---

## 5. Conceptos técnicos importantes

### 5.1. Implicaciones prácticas del formato

| Hecho | Implicación |
| --- | --- |
| `NULL` finales gratuitos | Orden de columnas con las opcionales al final |
| 255 columnas por pieza | Tablas muy anchas = filas encadenadas internamente (más CPU, `table fetch continued row`) |
| ITL de 24 bytes | `INITRANS` alto reduce el espacio de datos de cada bloque |
| Directorio de filas de 2 bytes | Muchas filas pequeñas = sobrecarga notable; límite práctico de filas por bloque |
| Cola de 4 bytes | Detección de escrituras parciales |
| `DATA_OBJECT_ID` en cada bloque | Bloques de segmentos antiguos no se confunden con los nuevos |

### 5.2. Bloque de Oracle frente a página de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S17D3](S17D3_PAGINAS_TUPLAS.md), [S28D2](S28D2_TUPLAS.md)) |
| --- | --- | --- |
| Tamaño | `DB_BLOCK_SIZE` (8 KB habitual), varios tamaños posibles | 8 KB (fijado al compilar) |
| Cabecera | Capa de caché + transacción (ITL) + datos | `PageHeaderData` (24 bytes): LSN, *checksum*, punteros |
| Directorio | Directorio de filas (2 bytes) | Punteros de línea (4 bytes) |
| Información de transacción | En la **ITL** del bloque (por transacción) | En **cada tupla** (`xmin`, `xmax`) |
| Versiones antiguas | Fuera, en el *undo* | Dentro, como tuplas |
| Detección de fracturas | Cola + suma de verificación; bloques completos en el *redo* solo con `BEGIN BACKUP` | Imágenes completas en el WAL tras cada *checkpoint* (`full_page_writes`) |
| Identificador de fila | `ROWID` (objeto, archivo, bloque, fila) | `ctid` (página, puntero) |

---

## 6. Ejemplos ilustrativos

### 6.1. Descomponer un `ROWID`

```sql
SELECT ROWID,
       DBMS_ROWID.ROWID_OBJECT(ROWID)       AS data_obj,
       DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID) AS rfile,
       DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID) AS bloque,
       DBMS_ROWID.ROWID_ROW_NUMBER(ROWID)   AS fila
FROM   app.cuentas WHERE id BETWEEN 1 AND 5;
```

### 6.2. Filas por bloque de una tabla

```sql
SELECT filas_por_bloque, COUNT(*) AS bloques FROM (
  SELECT DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID) f, DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID) b, COUNT(*) AS filas_por_bloque
  FROM   app.cuentas GROUP BY DBMS_ROWID.ROWID_RELATIVE_FNO(ROWID), DBMS_ROWID.ROWID_BLOCK_NUMBER(ROWID))
GROUP BY filas_por_bloque ORDER BY filas_por_bloque;
```

### 6.3. Tamaño medio real de fila y por columna

```sql
SELECT avg_row_len, num_rows, blocks, ROUND(num_rows / NULLIF(blocks, 0)) AS filas_por_bloque
FROM   dba_tables WHERE owner = 'APP' AND table_name = 'CUENTAS';
SELECT column_name, avg_col_len, num_nulls FROM dba_tab_col_statistics
WHERE  owner = 'APP' AND table_name = 'CUENTAS' ORDER BY column_id;
SELECT VSIZE(nombre), DUMP(saldo) FROM app.cuentas WHERE id = 7;   -- bytes y representación interna
```

### 6.4. Tamaño de bloque y cachés

```sql
SELECT tablespace_name, block_size FROM dba_tablespaces ORDER BY block_size, tablespace_name;
SELECT name, value FROM v$parameter WHERE name LIKE 'db%k_cache_size' OR name = 'db_block_size';
```

### 6.5. Corrupción detectada

```sql
SELECT file#, block#, blocks, corruption_type FROM v$database_block_corruption;
-- RMAN> VALIDATE DATAFILE 7 BLOCK 4542;   o   VALIDATE CHECK LOGICAL DATABASE;
```

---

## 7. Enfoque profesional DBA

- **Conocer las tres capas** del bloque y la cola de comprobación.
- **Leer el formato de fila** para estimar el espacio y entender `NULL`, piezas de fila y el límite de 255 columnas.
- **Descomponer `ROWID`** y relacionarlo con archivos, bloques y `DATA_OBJECT_ID`.
- **Elegir el tamaño de bloque** con criterio (8 KB salvo motivo medido).
- **Entender fracturas, escrituras perdidas y corrupción lógica**, y las protecciones de cada una.
- **Usar volcados** solo para diagnóstico, preferentemente en copias o con Soporte.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Tablas con más de 255 columnas | Encadenamiento interno | Diseño del modelo |
| `INITRANS` muy alto | Menos espacio para filas | Solo en bloques muy concurrentes |
| Tamaños de bloque mezclados | Cachés separadas difíciles de dimensionar | Evitar salvo transporte |
| Copias en caliente sin RMAN ni `BEGIN BACKUP` | Bloques fracturados irrecuperables | RMAN |
| Almacenamiento sin escritura atómica | Bloques fracturados tras cortes | Sumas de verificación, recuperación de bloques |
| Volcados de bloques con datos sensibles | Exposición de datos en trazas | Proteger y eliminar las trazas |

---

## 9. Resumen conceptual

- El bloque tiene una **capa de caché** (tipo, RDBA, SCN, secuencia, suma de verificación, **cola**), una **capa de transacción** (objeto, SCN de limpieza, **ITL**) y una **capa de datos** (cabecera, directorio de tablas, **directorio de filas**, espacio libre y filas).
- Cada fila tiene **indicadores**, **byte de bloqueo**, número de columnas y, por columna, longitud y datos; los **`NULL` finales** no ocupan y una pieza admite **255 columnas**.
- El **`ROWID`** codifica el objeto de datos, el archivo relativo, el bloque y la entrada del directorio de filas.
- Los bloques de **índice** y **comprimidos** comparten las capas comunes con contenidos específicos.
- El **tamaño de bloque** de 8 KB es el razonable por defecto.
- La cola y las sumas de verificación detectan **fracturas**; las **escrituras perdidas** y la corrupción **lógica** requieren protecciones adicionales.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Logical Storage Structures (Overview of Data Blocks: Data Block Format, Row Format, Rowid Format)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_ROWID`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_ROWID.html)
- [Oracle Database 19c — Reference: `DB_BLOCK_SIZE`, `DB_nK_CACHE_SIZE`, `DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT`, `V$DATABASE_BLOCK_CORRUPTION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Backup and Recovery User's Guide: Detecting and Repairing Block Corruption; Making User-Managed Backups (BEGIN BACKUP)](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
- [Oracle Database 19c — Administrator's Guide: Managing Lost Write Protection with Shadow Tablespaces](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)

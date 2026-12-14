# Gestión del espacio dentro de los segmentos

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la medición del espacio de un segmento, `PCTFREE`, las filas migradas, el asesor de segmentos y las técnicas de recuperación de espacio (`SHRINK`, `MOVE`, redefinición) se estudiaron en [S25D2](S25D2_SEGMENTOS.md); la vigilancia, la previsión de capacidad y la reducción de tablespaces, en [S25D3](S25D3_TABLESPACE_MANAGEMENT.md); los mapas de bits L1/L2/L3 de ASSM, en [S34D1](S34D1_SEGMENTOS.md) (sección 2.4); la asignación de extensiones, en [S34D2](S34D2_EXTENTS.md); el formato del bloque, en [S34D3](S34D3_BLOQUES.md). Este documento estudia **cómo decide Oracle dónde va cada fila** y cómo evoluciona el espacio dentro de un segmento: los **estados** de los bloques en ASSM y sus **transiciones** (umbrales y `PCTFREE`); el **algoritmo de búsqueda** de un bloque con espacio y el reparto entre sesiones; el **formateo** de bloques y la HWM baja; la **reutilización** del espacio liberado (confirmado y no confirmado); el espacio en los **índices** (divisiones 50/50 y 90/10, bloques vacíos, reutilización de claves); el espacio de las **cargas directas** frente a las convencionales; el espacio de los **LOB SecureFiles**; las **esperas** de la gestión del espacio; y la **estimación** del espacio de objetos futuros y del crecimiento (`DBMS_SPACE`). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Cada `INSERT` convencional obliga a Oracle a responder una pregunta: **¿en qué bloque cabe esta fila?** La respuesta debe ser rápida, no crear contención entre cientos de sesiones concurrentes y no desperdiciar espacio. ASSM resuelve la pregunta con sus mapas de bits; las cargas directas la evitan escribiendo por encima de la HWM.

De este mecanismo dependen fenómenos cotidianos:

- tablas que crecen aunque se borre tanto como se inserta;
- índices que ocupan el doble de lo esperado;
- inserciones concurrentes que esperan en `buffer busy waits`;
- espacio que no se reutiliza hasta que una transacción confirma.

---

## 2. Fundamentos y conceptos

### 2.1. Estados de un bloque en ASSM

| Estado (registrado en el L1) | Significado | `DBMS_SPACE.SPACE_USAGE` |
| --- | --- | --- |
| Sin formatear | Asignado (por debajo de la HWM alta) pero nunca usado | `unformatted_blocks` |
| **Lleno** | Libre por debajo de `PCTFREE`: no admite inserciones | `full_blocks` |
| 0–25 % libre | Admite filas pequeñas | `fs1_blocks` |
| 25–50 % libre | | `fs2_blocks` |
| 50–75 % libre | | `fs3_blocks` |
| 75–100 % libre | | `fs4_blocks` |

| Transición | Cuándo |
| --- | --- |
| Formateado → con espacio | Al formatear un grupo de bloques por encima de la HWM baja |
| Con espacio → **lleno** | Cuando el espacio libre cae por debajo de **`PCTFREE`** |
| Lleno → con espacio | Cuando borrados (confirmados) o actualizaciones que acortan filas liberan espacio y cruzan el umbral de un estado |
| Entre estados | Al cruzar los umbrales del 25, 50 o 75 % |

`PCTFREE` decide cuándo un bloque se considera **lleno** para inserciones; las actualizaciones de las filas existentes siguen usando ese espacio reservado. `PCTUSED` no se aplica en ASSM: un bloque vuelve a estar disponible en cuanto su estado lo permite.

### 2.2. Búsqueda de un bloque para una inserción

```text
INSERT convencional (ASSM):
 1. Partir del L3 (cabecera del segmento) → elegir un L2 → elegir un L1
    La elección del L1 depende de la instancia y del proceso (hash del PID): sesiones distintas
    van a L1 distintos → inserciones concurrentes en bloques distintos
 2. En el L1, buscar un bloque cuyo estado indique espacio suficiente para la fila
 3. Leer el bloque y comprobar el espacio real (el estado es aproximado)
    - si no cabe (por ejemplo, el espacio libre no está confirmado): marcarlo y probar otro
 4. Si el L1 no tiene bloques adecuados: probar otros L1 del L2, otros L2...
 5. Si no hay bloques con espacio por debajo de la HWM: formatear nuevos bloques (avanzar la HWM baja/alta)
 6. Si la extensión se agota: asignar una extensión nueva (S34D2)
```

| Consecuencia | Detalle |
| --- | --- |
| Inserciones repartidas | Las filas insertadas a la vez por sesiones distintas acaban en bloques distintos: buena concurrencia, peor agrupamiento físico |
| Orden físico | Una tabla *heap* no garantiza ningún orden; el **factor de agrupamiento** de los índices lo refleja ([S32D3](S32D3_CBO.md)) |
| Estados aproximados | El L1 se actualiza al cruzar umbrales, no con cada byte |

### 2.3. Formateo de bloques y HWM baja

| Aspecto | Detalle |
| --- | --- |
| Formateo por grupos | Al avanzar la HWM, ASSM formatea un **rango** de bloques (por ejemplo, los cubiertos por un L1), no todo el resto de la extensión |
| HWM baja | Por debajo, todos los bloques están formateados |
| Entre HWM baja y alta | Mezcla de formateados y sin formatear: los recorridos completos consultan los L1 para saltarse los no formateados |
| Esperas | `enq: FB - contention` (formateo concurrente) |

### 2.4. Reutilización del espacio liberado

| Situación | ¿Se reutiliza? |
| --- | --- |
| Fila borrada por una transacción **no confirmada** | Solo por la **propia** transacción; las demás no pueden usar ese espacio (podría necesitarse para la reversión) |
| Fila borrada y **confirmada** | Sí, en cuanto el bloque cruza un umbral de estado y una inserción lo encuentra |
| Espacio libre en un bloque "lleno" que no cruza `PCTFREE` | Solo para actualizaciones de filas del bloque |
| Bloques vacíos por debajo de la HWM | Reutilizables, pero la HWM no baja ([S25D2](S25D2_SEGMENTOS.md), sección 4.2) |
| Tras una carga directa | El espacio libre de los bloques existentes no se usa (la carga escribe por encima de la HWM) |

---

## 3. Arquitectura y componentes

### 3.1. Cargas directas frente a convencionales

| Aspecto | Convencional | Directa (`APPEND`, `APPEND_VALUES`, SQL*Loader directo, CTAS) |
| --- | --- | --- |
| Dónde escribe | Bloques con espacio por debajo de la HWM (vía ASSM) | **Por encima de la HWM**, en bloques nuevos formateados en la PGA |
| *Buffer cache* | Sí | No (escritura directa) |
| Espacio libre previo | Se reutiliza | Se ignora |
| `PCTFREE` | Se respeta | Se respeta (los bloques se llenan hasta `PCTFREE`) |
| Bloqueo | `TM` modo 3 | `TM` exclusivo (modo 6) hasta la confirmación, salvo cargas en particiones concretas |
| Lectura antes de confirmar | Normal | `ORA-12838` si la misma transacción lee o modifica la tabla |
| *Undo* / *redo* | De las filas | Mínimo *undo* (solo del diccionario y del espacio); *redo* salvo `NOLOGGING` |

### 3.2. Espacio en tablas con borrado y carga continuos

| Patrón | Efecto | Alternativa |
| --- | --- | --- |
| `DELETE` de lo antiguo + `INSERT` convencional de lo nuevo | El espacio se reutiliza (tabla estable, sin orden físico por fecha) | Correcto si no importa el orden |
| `DELETE` + `INSERT /*+ APPEND */` | El espacio liberado **nunca** se reutiliza: la tabla crece sin límite | Particionar y eliminar particiones, o carga convencional |
| `UPDATE` que alarga filas en bloques sin `PCTFREE` suficiente | Filas migradas | `PCTFREE` acorde |

### 3.3. Espacio en los índices B*-tree

| Aspecto | Detalle |
| --- | --- |
| Inserción ordenada | Cada clave va a **su** hoja (no hay libertad de elección como en una tabla) |
| **División 50/50** | Si la hoja está llena, se divide en dos medio llenas; el espacio libre se aprovecha con inserciones posteriores en ese rango |
| **División 90/10** | Si la clave insertada es la **mayor** del índice (secuencias, fechas), la nueva hoja recibe solo esa clave: el índice queda casi lleno |
| Borrados | Las entradas se marcan como borradas; el espacio de la hoja se reutiliza **solo** para claves de ese rango |
| Hojas vacías | Permanecen en la estructura (y en la lista de libres del segmento) hasta reutilizarse en cualquier posición |
| Patrón problemático | Claves crecientes con borrado de las antiguas salvo algunas: hojas casi vacías que no se reutilizan ("índices dispersos") → `COALESCE` o `SHRINK SPACE` ([S25D2](S25D2_SEGMENTOS.md), sección 3.3) |
| Estadísticas | `leaf node splits`, `leaf node 90-10 splits`, `branch node splits`, `index split (cr)` (en `V$SYSSTAT`) |
| `PCTFREE` del índice | Solo se aplica al **crear o reconstruir** el índice |

### 3.4. Espacio en LOB SecureFiles

| Aspecto | Detalle |
| --- | --- |
| Gestión propia | Espacio organizado en "*chunks*" de tamaño variable, con su propia estructura de espacio libre, no con los L1 de ASSM |
| Versiones antiguas | Los LOB modificados o borrados conservan su espacio según `RETENTION` (`AUTO`, `MIN n`, `MAX`, `NONE`) para la lectura consistente |
| Espacio "libre" que no se reutiliza de inmediato | Por la retención |
| Medición | `DBMS_SPACE.SPACE_USAGE` (variante para SecureFiles: bloques usados, expirados y no expirados) |
| Esperas | `enq: HW - contention` con inserciones concurrentes de LOB grandes |

---

## 4. Funcionamiento interno

### 4.1. Por qué una tabla crece aunque borre tanto como inserta

```text
Proceso diario:
  01:00  DELETE FROM eventos WHERE fecha < SYSDATE - 30;  COMMIT;     → libera 1 M filas en bloques antiguos
  02:00  INSERT /*+ APPEND */ INTO eventos SELECT ... ;    COMMIT;     → 1 M filas por ENCIMA de la HWM
Resultado: los bloques liberados quedan con estado "75–100 % libre" pero ninguna carga directa los usa;
           la HWM avanza cada día; la tabla crece indefinidamente y los recorridos completos leen bloques vacíos.
Correcciones: inserción convencional (reutiliza), o particionado por fecha con DROP PARTITION (sin DELETE).
```

### 4.2. Índice sobre una secuencia con purga de lo antiguo

```text
Clave = id de secuencia; se insertan ids crecientes (divisiones 90/10 en el extremo derecho)
Se borran los ids antiguos, salvo un 2 % que se conserva por motivos de negocio
→ las hojas de la izquierda quedan con el 2 % de sus entradas: no se reutilizan (nuevas claves van a la derecha)
→ el índice crece aunque el número de filas sea estable
Corrección: COALESCE periódico (en línea), o rediseñar la purga
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de problemas de espacio

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| Tabla que crece sin aumentar sus filas | `DBMS_SPACE.SPACE_USAGE` (muchos bloques fs4), forma de carga | Cambiar el patrón de carga o particionar |
| Índice mucho mayor que lo esperado | `INDEX_STATS` tras `VALIDATE STRUCTURE` (bloquea), comparar con `DBMS_SPACE.CREATE_INDEX_COST` | `COALESCE`, `SHRINK`, `REBUILD ONLINE` |
| `buffer busy waits` en bloques de datos con inserciones | Clase `data block`, bloques calientes | ASSM, particionado *hash*, claves no secuenciales |
| `buffer busy waits` en L1/L2 | `V$WAITSTAT` | Extensiones mayores, particionado |
| `enq: HW` en LOB | Segmento LOB | Extensiones mayores, particionado, SecureFiles |
| Filas migradas tras actualizaciones | `table fetch continued row` | `PCTFREE`, reorganizar |

### 5.2. Gestión del espacio: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S24D4](S24D4_BLOAT.md), [S30D3](S30D3_BLOAT.md)) |
| --- | --- | --- |
| Dónde va una fila nueva | Bloque elegido vía ASSM (L1 por proceso) | Página elegida vía mapa de espacio libre (FSM) |
| Actualización | En su sitio (si cabe) o migración | Nueva versión (en la misma página con HOT, o en otra) |
| Espacio de una fila borrada | Reutilizable al confirmar | Reutilizable tras `VACUUM` y cuando ninguna instantánea la necesita |
| Reserva para actualizaciones | `PCTFREE` | `fillfactor` |
| Cargas que ignoran el espacio libre | Cargas directas | `COPY ... FREEZE` en tabla recién creada (similar en efecto) |
| Índices | Divisiones 50/50 y 90/10; hojas vacías reutilizables | Divisiones con estrategia para claves crecientes; páginas vacías recicladas por `VACUUM`; *deduplication* y borrado *bottom-up* |

---

## 6. Ejemplos ilustrativos

### 6.1. Bloques por estado (ASSM)

```sql
DECLARE
  unf NUMBER; unfb NUMBER; fs1 NUMBER; fs1b NUMBER; fs2 NUMBER; fs2b NUMBER;
  fs3 NUMBER; fs3b NUMBER; fs4 NUMBER; fs4b NUMBER; llenos NUMBER; llenosb NUMBER;
BEGIN
  DBMS_SPACE.SPACE_USAGE('APP', 'EVENTOS', 'TABLE', unf, unfb, fs1, fs1b, fs2, fs2b, fs3, fs3b, fs4, fs4b, llenos, llenosb);
  DBMS_OUTPUT.PUT_LINE('Sin formatear: ' || unf || '  0-25%: ' || fs1 || '  25-50%: ' || fs2 ||
                       '  50-75%: ' || fs3 || '  75-100%: ' || fs4 || '  llenos: ' || llenos);
END;
/
```

### 6.2. Estimar el tamaño de una tabla y un índice antes de crearlos

```sql
DECLARE ub NUMBER; ab NUMBER;
BEGIN
  DBMS_SPACE.CREATE_TABLE_COST('APP_DATA', 120, 50000000, 10, ub, ab);     -- tamaño medio de fila, filas, PCTFREE
  DBMS_OUTPUT.PUT_LINE('Tabla: usados ' || ROUND(ub/1024/1024) || ' MB, asignados ' || ROUND(ab/1024/1024) || ' MB');
  DBMS_SPACE.CREATE_INDEX_COST('CREATE INDEX app.ix_eventos_tipo ON app.eventos (tipo, fecha)', ub, ab);
  DBMS_OUTPUT.PUT_LINE('Índice: usados ' || ROUND(ub/1024/1024) || ' MB, asignados ' || ROUND(ab/1024/1024) || ' MB');
END;
/
```

(`CREATE_INDEX_COST` usa las estadísticas de la tabla.)

### 6.3. Tendencia de crecimiento de un objeto (usa AWR: Diagnostics Pack)

```sql
SELECT timepoint, space_usage, space_alloc, quality
FROM   TABLE(DBMS_SPACE.OBJECT_GROWTH_TREND('APP', 'EVENTOS', 'TABLE'))
ORDER  BY timepoint;
```

### 6.4. Divisiones de índices en la instancia

```sql
SELECT name, value FROM v$sysstat
WHERE  name IN ('leaf node splits', 'leaf node 90-10 splits', 'branch node splits');
```

### 6.5. Comparar carga convencional y directa (prueba)

```sql
CREATE TABLE app.prueba_carga AS SELECT * FROM app.eventos WHERE 1 = 0;
INSERT INTO app.prueba_carga SELECT * FROM app.eventos WHERE ROWNUM <= 100000; COMMIT;
DELETE FROM app.prueba_carga; COMMIT;
INSERT /*+ APPEND */ INTO app.prueba_carga SELECT * FROM app.eventos WHERE ROWNUM <= 100000; COMMIT;
-- DBMS_SPACE.SPACE_USAGE: los bloques liberados por el DELETE siguen vacíos (fs4) y la HWM se ha duplicado
DROP TABLE app.prueba_carga PURGE;
```

### 6.6. Espacio de un LOB SecureFiles

```sql
DECLARE
  seg_blocks NUMBER; seg_bytes NUMBER; used_blocks NUMBER; used_bytes NUMBER;
  exp_blocks NUMBER; exp_bytes NUMBER; unexp_blocks NUMBER; unexp_bytes NUMBER;
  lob_seg VARCHAR2(128);
BEGIN
  SELECT segment_name INTO lob_seg FROM dba_lobs WHERE owner = 'APP' AND table_name = 'DOCUMENTOS' AND column_name = 'CONTENIDO';
  DBMS_SPACE.SPACE_USAGE('APP', lob_seg, 'LOB', seg_blocks, seg_bytes, used_blocks, used_bytes,
                         exp_blocks, exp_bytes, unexp_blocks, unexp_bytes);
  DBMS_OUTPUT.PUT_LINE('Usados: ' || ROUND(used_bytes/1024/1024) || ' MB  expirados: ' || ROUND(exp_bytes/1024/1024) ||
                       ' MB  no expirados: ' || ROUND(unexp_bytes/1024/1024) || ' MB');
END;
/
```

---

## 7. Enfoque profesional DBA

- **Entender cómo elige ASSM el bloque** de cada fila y por qué reparte las inserciones concurrentes.
- **Conocer los estados** de los bloques y el papel real de `PCTFREE`.
- **Saber cuándo se reutiliza el espacio** (confirmado, por inserciones convencionales) y cuándo no (cargas directas, transacciones abiertas).
- **Comprender el espacio de los índices** (divisiones 50/50 y 90/10, hojas que no se reutilizan).
- **Diseñar los patrones de carga y purga** para que el espacio sea estable (particionado frente a `DELETE` + `APPEND`).
- **Estimar el espacio** de objetos futuros y su crecimiento con `DBMS_SPACE`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `DELETE` + `INSERT /*+ APPEND */` | Crecimiento indefinido | Particionado o carga convencional |
| `PCTFREE` 0 en tablas que se actualizan | Filas migradas | `PCTFREE` acorde |
| `ANALYZE INDEX ... VALIDATE STRUCTURE` en producción | Bloqueo de la tabla | `ONLINE` (sin rellenar `INDEX_STATS`) o en una copia |
| Purgas parciales sobre índices de claves crecientes | Índices dispersos | `COALESCE` periódico |
| `RETENTION MAX` en LOB muy modificados | Crecimiento del segmento LOB | Retención adecuada |
| `OBJECT_GROWTH_TREND` | Requiere AWR (licencia) | Historial propio si no se dispone |

---

## 9. Resumen conceptual

- En ASSM, cada bloque tiene un **estado** (sin formatear, lleno, o con 0–25/25–50/50–75/75–100 % libre) en su **L1**; `PCTFREE` determina cuándo está **lleno** para inserciones.
- La **búsqueda** de un bloque recorre L3 → L2 → L1 según el proceso, reparte las inserciones concurrentes y, si no hay espacio, **formatea** bloques nuevos y avanza la HWM.
- El espacio liberado se reutiliza solo cuando está **confirmado** y por **inserciones convencionales**; las **cargas directas** escriben por encima de la HWM e ignoran ese espacio.
- En los **índices**, cada clave va a su hoja; las divisiones son **50/50** o **90/10**, y las hojas parcialmente vaciadas solo se reutilizan en su rango.
- Los **LOB SecureFiles** gestionan su espacio aparte y conservan versiones según `RETENTION`.
- `DBMS_SPACE` mide el estado de los bloques, estima el tamaño de objetos futuros y, con AWR, la tendencia de crecimiento.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Logical Storage Structures (Segment Space Management, Data Block Space Management, PCTFREE)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
- [Oracle Database 19c — Administrator's Guide: Managing Space for Schema Objects; Loading Tables (Direct-Path INSERT)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_SPACE` (`SPACE_USAGE`, `CREATE_TABLE_COST`, `CREATE_INDEX_COST`, `OBJECT_GROWTH_TREND`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SPACE.html)
- [Oracle Database 19c — SecureFiles and Large Objects Developer's Guide: LOB Storage (RETENTION)](https://docs.oracle.com/en/database/oracle/oracle-database/19/adlob/)
- [Oracle Database 19c — Reference: Statistics Descriptions (leaf node splits)](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/statistics-descriptions-2.html)

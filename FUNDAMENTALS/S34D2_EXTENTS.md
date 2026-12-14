# Extensiones (*extents*) por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** la gestión local frente a la de diccionario y los modos `AUTOALLOCATE` y `UNIFORM` se presentaron en [S20D1](S20D1_TABLESPACES_ORACLE.md) (sección 2.3), junto con la secuencia de asignación de espacio y los errores `ORA-0165x` (sección 4.1); la reducción de archivos y tablespaces, en [S20D2](S20D2_DATAFILES.md) y [S25D3](S25D3_TABLESPACE_MANAGEMENT.md); el segmento y su mapa de extensiones, en [S34D1](S34D1_SEGMENTOS.md). Este documento estudia la **extensión** como unidad de asignación: los **mapas de bits** de espacio de los archivos de datos en la gestión local y cómo se buscan y marcan extensiones libres; el **algoritmo de tamaños** de `AUTOALLOCATE` y sus consecuencias; `UNIFORM` y los parámetros históricos de almacenamiento (`INITIAL`, `NEXT`, `MINEXTENTS`) en tablespaces locales; la **liberación** de extensiones (`TRUNCATE ... DROP/REUSE STORAGE`, `DEALLOCATE UNUSED`, `SHRINK`, `DROP`); el **recorte de extensiones** en cargas directas paralelas; las extensiones del **tablespace temporal** (segmento de ordenación, reutilización, vistas); la relación con el **espacio libre** (`DBA_FREE_SPACE`) y la **fragmentación**; y las **esperas** asociadas. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Una extensión es un conjunto de **bloques contiguos** de un mismo archivo de datos que se asigna a un segmento de una sola vez. Es la unidad con la que el tablespace reparte su espacio: los segmentos crecen por extensiones, las liberan al truncarse o borrarse, y el espacio libre del tablespace es un conjunto de rangos de extensiones libres.

Con la gestión local, la asignación de extensiones es una operación rápida sobre mapas de bits, sin acceso al diccionario. Aun así, el tamaño y el número de extensiones influyen en:

- cuánto espacio "desperdicia" un segmento pequeño;
- la contención en la cabecera del segmento cuando crece muy rápido;
- el espacio que deja una carga directa paralela;
- si un archivo puede **reducirse** o no;
- el comportamiento del tablespace **temporal**.

---

## 2. Fundamentos y conceptos

### 2.1. Mapas de bits de espacio en los archivos

| Elemento | Detalle |
| --- | --- |
| **Cabecera de espacio del archivo** (*file space header*) | Tras la cabecera del archivo: tamaño, bloques usados, tamaño de la unidad de asignación, punteros a los bloques de mapa de bits |
| **Bloques de mapa de bits** (*space bitmap blocks*) | Cada **bit** representa una **unidad de asignación**: en `UNIFORM`, una extensión del tamaño uniforme; en `AUTOALLOCATE`, 64 KB (la extensión mínima) |
| Zona reservada | Los primeros bloques de cada archivo (cabecera y mapas de bits) no contienen datos de segmentos; en versiones modernas, la primera extensión de datos suele empezar tras el primer MB |
| Asignar | Buscar en los mapas una racha de bits libres del tamaño necesario y ponerlos a 1 (cambio en bloques del archivo, con *redo*) |
| Liberar | Poner los bits a 0 |
| Diccionario | No interviene (salvo `SEG$` para los datos del segmento): no hay tablas `UET$`/`FET$` ni el antiguo *enqueue* `ST` de transacciones de espacio |
| Vista interna | `X$KTFBUE` (extensiones usadas) y `X$KTFBFE` (libres), en las que se basan `DBA_EXTENTS` y `DBA_FREE_SPACE` |

### 2.2. `AUTOALLOCATE`: tamaños de extensión

Oracle decide el tamaño de cada nueva extensión según el tamaño que ya tiene el segmento. El comportamiento observado habitualmente (no documentado como contrato, y puede variar) es:

| Tamaño acumulado del segmento | Tamaño de las nuevas extensiones |
| --- | --- |
| Hasta 1 MB | 64 KB (16 extensiones) |
| Hasta 64 MB | 1 MB |
| Hasta ~1 GB | 8 MB |
| Más allá | 64 MB |

| Consecuencia | Detalle |
| --- | --- |
| Segmentos pequeños | Ocupan poco (64 KB): adecuado para esquemas con miles de objetos pequeños |
| Segmentos grandes | Pocas extensiones grandes: mapa de extensiones corto y asignaciones poco frecuentes |
| Huecos de distinto tamaño | Al liberar extensiones quedan huecos de 64 KB, 1 MB, 8 MB o 64 MB: un segmento grande no puede usar los huecos pequeños, pero las unidades de 64 KB los hacen reutilizables a medio plazo |
| `INITIAL` en la creación | Si se indica `INITIAL 100M`, Oracle asigna extensiones (de los tamaños del algoritmo) hasta sumar ese espacio |

### 2.3. `UNIFORM`

| Aspecto | Detalle |
| --- | --- |
| Tamaño fijo | Todas las extensiones del tablespace iguales (1 MB por defecto) |
| Ventaja | Sin fragmentación: cualquier hueco sirve a cualquier segmento; tamaños predecibles |
| Inconveniente | Un segmento vacío ocupa al menos una extensión completa (con extensiones grandes y miles de objetos, mucho espacio) |
| Tablespaces temporales | Siempre `UNIFORM` |
| `NEXT`, `PCTINCREASE`, `MAXEXTENTS` | Ignorados en tablespaces locales; `INITIAL` y `MINEXTENTS` solo determinan el espacio inicial |

---

## 3. Arquitectura y componentes

### 3.1. Liberación de extensiones

| Operación | Efecto sobre las extensiones |
| --- | --- |
| `DELETE` | Ninguno (las extensiones siguen asignadas) |
| `TRUNCATE ... DROP STORAGE` (por defecto) | Libera todas salvo las iniciales (`MINEXTENTS`/`INITIAL`) |
| `TRUNCATE ... REUSE STORAGE` | Conserva todas las extensiones (útil antes de recargar la misma cantidad) |
| `TRUNCATE ... DROP ALL STORAGE` | Libera todas, incluida la inicial |
| `ALTER TABLE ... DEALLOCATE UNUSED [KEEP n]` | Libera las extensiones (o la parte) **por encima de la HWM** |
| `ALTER TABLE ... SHRINK SPACE` | Compacta y luego libera por encima de la nueva HWM ([S25D2](S25D2_SEGMENTOS.md), sección 4.1) |
| `MOVE`, `REBUILD` | Asigna extensiones nuevas y libera las antiguas al terminar (requiere espacio para ambas a la vez) |
| `DROP` con papelera | Las extensiones siguen asignadas al objeto `BIN$`; se liberan con `PURGE` o automáticamente cuando el tablespace necesita espacio |

### 3.2. Extensiones del tablespace temporal

| Elemento | Detalle |
| --- | --- |
| **Segmento de ordenación** (*sort segment*) | Uno por tablespace temporal (por instancia en RAC), creado con el primer uso |
| Asignación | Las sesiones toman extensiones del segmento compartido; al terminar la operación, las extensiones se marcan como **libres dentro del segmento** pero **no** se devuelven al tablespace |
| Consecuencia | `DBA_FREE_SPACE` no informa del temporal; el segmento queda del tamaño del pico: "temporal lleno" sin problema real |
| Vistas | `V$SORT_SEGMENT` (extensiones totales, usadas, libres, pico), `V$TEMPSEG_USAGE` (consumo por sesión y sentencia), `DBA_TEMP_FREE_SPACE` (espacio realmente disponible) |
| Tablas temporales globales | Segmentos temporales por sesión o transacción, en el temporal del usuario |
| Reducción | `ALTER TABLESPACE temp SHRINK SPACE [KEEP n]` ([S25D3](S25D3_TABLESPACE_MANAGEMENT.md), sección 3.2) |

### 3.3. Recorte de extensiones en cargas directas paralelas

| Aspecto | Detalle |
| --- | --- |
| Situación | En `INSERT /*+ APPEND PARALLEL */` o `CREATE TABLE AS SELECT` paralelo, cada servidor paralelo carga en **sus propias extensiones** temporales, que luego se fusionan con el segmento |
| Problema | La última extensión de cada servidor queda a medio llenar: con muchos servidores y extensiones grandes, mucho espacio vacío |
| **Recorte** (*extent trimming*) | En tablespaces `AUTOALLOCATE`, Oracle recorta la última extensión de cada servidor a lo usado (en unidades de 64 KB) |
| En `UNIFORM` | No se puede recortar (todas las extensiones del mismo tamaño): el espacio vacío permanece |
| Efecto secundario | Con `AUTOALLOCATE`, las cargas paralelas producen extensiones de tamaños **no estándar** |
| Técnicas modernas | Estrategias de carga *High Water Mark Brokering* y *Hybrid TSM/HWMB* de 12c+ (visibles en los planes como `LOAD AS SELECT (HYBRID TSM/HWMB)`) para reducir el número de extensiones parciales |

### 3.4. Espacio libre y fragmentación

| Concepto | Detalle |
| --- | --- |
| `DBA_FREE_SPACE` | Rangos de bloques libres por archivo (incluye extensiones de objetos en la papelera, marcadas como recuperables) |
| Fragmentación del tablespace | Espacio libre repartido en huecos; con gestión local y `UNIFORM` es irrelevante; con `AUTOALLOCATE` es raramente un problema |
| Fragmentación al final del archivo | Lo que importa para **reducir** archivos: una sola extensión ocupada al final impide `RESIZE` ([S25D3](S25D3_TABLESPACE_MANAGEMENT.md), sección 4.1) |
| `COALESCE` | Innecesario con gestión local (los bits contiguos ya forman huecos contiguos) |

---

## 4. Funcionamiento interno

### 4.1. Asignación de una extensión paso a paso

```text
1. El segmento necesita espacio por encima de su última extensión (S34D1: cabecera, HWM)
2. Determinar el tamaño: UNIFORM → tamaño fijo; AUTOALLOCATE → según el tamaño actual del segmento
3. Elegir archivo del tablespace (reparto entre archivos) y buscar en sus mapas de bits una racha de bits libres
4. Si no hay: probar otros archivos; ampliar un archivo autoextensible; purgar objetos de la papelera
5. Marcar los bits (cambio en bloques de mapa de bits del archivo, con redo y undo)
6. Añadir la extensión al mapa de extensiones de la cabecera del segmento (o a un bloque de mapa de extensiones)
7. Con ASSM: formatear los bloques L1 de la nueva extensión y enlazarlos al L2
8. Si nada de lo anterior es posible: ORA-01653/01654/01652/01688/01691 (o suspensión con Resumable)
```

### 4.2. Por qué el temporal "siempre está lleno"

```text
09:00  Informe con ordenación de 40 GB → el segmento de ordenación crece hasta 40 GB (extensiones nuevas)
09:30  El informe termina → las extensiones quedan libres dentro del segmento, no en el tablespace
       DBA_TEMP_FILES: 40 GB usados del archivo; V$SORT_SEGMENT: USED_EXTENTS ≈ 0, FREE_EXTENTS = todas
10:00  Otra ordenación reutiliza esas extensiones sin asignar nada nuevo
Conclusión: vigilar V$SORT_SEGMENT / DBA_TEMP_FREE_SPACE / V$TEMPSEG_USAGE, no el tamaño de los archivos
```

---

## 5. Conceptos técnicos importantes

### 5.1. Elegir entre `AUTOALLOCATE` y `UNIFORM`

| Criterio | `AUTOALLOCATE` | `UNIFORM` |
| --- | --- | --- |
| Muchos objetos pequeños | Adecuado | Desperdicio si la extensión es grande |
| Pocos objetos grandes y homogéneos | Adecuado | Adecuado (por ejemplo, 8–64 MB) |
| Cargas directas paralelas | Recorte de extensiones | Espacio vacío en la última extensión de cada servidor |
| Previsibilidad | Menor | Total |
| Temporales | No disponible | Obligatorio |
| Recomendación general | Por defecto | Casos específicos |

### 5.2. Extensiones en Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S17D2](S17D2_ALMACENAMIENTO_FISICO.md)) |
| --- | --- | --- |
| Unidad de crecimiento | Extensión (bloques contiguos asignados de una vez) | Página a página (con extensión en lote de varias páginas bajo concurrencia) |
| Registro del espacio libre del tablespace | Mapas de bits en los archivos | El sistema de archivos del SO |
| Liberar espacio al SO | Reducir archivos (si el final está libre) | Truncar el final de la relación o reescribirla |
| Espacio temporal | Segmento de ordenación reutilizado | Archivos temporales creados y borrados por operación (`temp_tablespaces`) |

---

## 6. Ejemplos ilustrativos

### 6.1. Distribución de tamaños de extensión de un segmento

```sql
SELECT bytes/1024 AS kb, COUNT(*) AS extensiones, SUM(bytes)/1024/1024 AS mb
FROM   dba_extents WHERE owner = 'APP' AND segment_name = 'PEDIDOS'
GROUP  BY bytes ORDER BY bytes;
```

```text
        KB EXTENSIONES         MB
---------- ----------- ----------
        64          16          1
      1024          63         63
      8192         120        960
     65536          14        896
```

### 6.2. Atributos de extensión de los tablespaces

```sql
SELECT tablespace_name, extent_management, allocation_type, initial_extent, next_extent,
       segment_space_management, bigfile
FROM   dba_tablespaces ORDER BY tablespace_name;
```

### 6.3. Huecos libres por tamaño en un tablespace

```sql
SELECT ROUND(bytes/1024/1024) AS mb_hueco, COUNT(*) AS huecos
FROM   dba_free_space WHERE tablespace_name = 'APP_DATA'
GROUP  BY ROUND(bytes/1024/1024) ORDER BY mb_hueco DESC;
```

### 6.4. Liberar el espacio por encima de la HWM

```sql
ALTER TABLE app.staging_cargas DEALLOCATE UNUSED KEEP 10M;
```

### 6.5. Temporal: uso real frente a tamaño

```sql
SELECT tablespace_name, total_extents, used_extents, free_extents, max_used_size
FROM   v$sort_segment;
SELECT tablespace_name, ROUND(free_space/1024/1024) AS libre_mb FROM dba_temp_free_space;

SELECT s.sid, s.username, u.sql_id, u.segtype, ROUND(u.blocks * 8192/1024/1024) AS mb   -- bloques de 8 KB
FROM   v$tempseg_usage u JOIN v$session s ON s.saddr = u.session_addr
ORDER  BY u.blocks DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.6. Extensiones tras una carga directa paralela

```sql
INSERT /*+ APPEND PARALLEL(8) */ INTO app.hist_pedidos SELECT * FROM app.pedidos WHERE fecha < DATE '2024-01-01';
COMMIT;
SELECT bytes/1024 AS kb, COUNT(*) FROM dba_extents
WHERE  owner = 'APP' AND segment_name = 'HIST_PEDIDOS' GROUP BY bytes ORDER BY 1;
-- Con AUTOALLOCATE aparecen tamaños no estándar: últimas extensiones recortadas de cada servidor
```

---

## 7. Enfoque profesional DBA

- **Entender la gestión local**: mapas de bits en los archivos, sin diccionario.
- **Conocer el algoritmo de `AUTOALLOCATE`** y saber cuándo conviene `UNIFORM`.
- **Distinguir las formas de liberar extensiones** (`TRUNCATE` con sus variantes, `DEALLOCATE UNUSED`, `SHRINK`, `MOVE`, papelera).
- **Interpretar el temporal** con las vistas adecuadas y no por el tamaño de sus archivos.
- **Tener en cuenta el recorte de extensiones** y el espacio de las cargas paralelas.
- **Mirar el final de los archivos**, no la fragmentación global, cuando el objetivo es reducirlos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `UNIFORM` grande con miles de tablas pequeñas | Gran desperdicio | `AUTOALLOCATE` o tamaño uniforme pequeño |
| Cargas paralelas en `UNIFORM` | Extensiones medio vacías | `AUTOALLOCATE` o menos paralelismo |
| `MOVE` sin espacio para la copia | `ORA-01653` a mitad | Espacio para ambos segmentos |
| Alarma por temporal "lleno" | Falsos positivos | `V$SORT_SEGMENT`, `DBA_TEMP_FREE_SPACE` |
| Papelera ocupando espacio | Espacio aparentemente ocupado | Se libera bajo presión; `PURGE` controlado |
| Confiar en tamaños de `AUTOALLOCATE` exactos | Comportamiento no contractual | Medir en la versión propia |

---

## 9. Resumen conceptual

- Una **extensión** es un conjunto de bloques contiguos de un archivo asignado de una vez a un segmento; con la **gestión local**, el espacio se registra en **mapas de bits** de los propios archivos.
- **`AUTOALLOCATE`** crece en extensiones de 64 KB, 1 MB, 8 MB y 64 MB según el tamaño del segmento; **`UNIFORM`** usa un tamaño fijo y es obligatorio en temporales.
- Las extensiones se liberan con `TRUNCATE` (`DROP`/`REUSE`/`DROP ALL STORAGE`), `DEALLOCATE UNUSED`, `SHRINK`, `MOVE` o `DROP ... PURGE`, no con `DELETE`.
- El **temporal** reutiliza las extensiones de su **segmento de ordenación** sin devolverlas: se vigila con `V$SORT_SEGMENT`, `V$TEMPSEG_USAGE` y `DBA_TEMP_FREE_SPACE`.
- Las cargas directas **paralelas** recortan la última extensión de cada servidor en `AUTOALLOCATE`.
- Para reducir archivos importa lo que hay **al final**, no la fragmentación global.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Logical Storage Structures (Overview of Extents, Locally Managed Tablespaces)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
- [Oracle Database 19c — Administrator's Guide: Managing Tablespaces (Locally Managed Tablespaces) y Managing Space for Schema Objects (Deallocating Unused Space)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
- [Oracle Database 19c — SQL Language Reference: `TRUNCATE TABLE`, `storage_clause`, `ALTER TABLE ... DEALLOCATE UNUSED`](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/)
- [Oracle Database 19c — VLDB and Partitioning Guide: Parallel Execution (space management in direct-path loads)](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 19c — Reference: `DBA_EXTENTS`, `DBA_FREE_SPACE`, `V$SORT_SEGMENT`, `V$TEMPSEG_USAGE`, `DBA_TEMP_FREE_SPACE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

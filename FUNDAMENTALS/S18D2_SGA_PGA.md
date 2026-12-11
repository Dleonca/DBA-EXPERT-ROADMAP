# SGA y PGA

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** la descripción de los componentes de la SGA (*buffer cache*, *shared pool*, *redo log buffer*, *large pool*, *Java pool*, *Streams pool*), de la PGA y la UGA, y una primera visión de la gestión automática de memoria se presentaron en [S3D2](S3D2_ORACLE_ARQUITECTURA.md) (sección 3.1); la memoria del sistema operativo, en [S9D5](S9D5_MEMORIA_CPU.md); la memoria de PL/SQL en la PGA, en [S12D4](S12D4_PLSQL_AVANZADO.md) (sección 3.1). Este documento profundiza en la **administración de la memoria** de Oracle: los **modos de gestión** (AMM con `MEMORY_TARGET`, ASMM con `SGA_TARGET`, gestión manual) y su interacción con las **páginas enormes**; los **gránulos** y el redimensionamiento dinámico (MMAN); el interior de la ***buffer cache*** (lista LRU, *touch count*, *pools* `KEEP`/`RECYCLE`, cachés de tamaños de bloque no estándar, lecturas directas); el interior de la ***shared pool*** (*library cache*, *dictionary cache*, *result cache*, subpools, fragmentación y `ORA-04031`); el *large pool*, el *In-Memory Column Store* y el *redo log buffer*; la **PGA** a fondo (áreas de trabajo SQL, modos óptimo, una pasada y varias pasadas, `PGA_AGGREGATE_TARGET` como objetivo y `PGA_AGGREGATE_LIMIT` como límite); los **asesores** de memoria; la memoria en una **CDB** (límites por PDB); y el **diagnóstico**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai** en Linux.

---

## 1. Introducción

Oracle divide su memoria en dos grandes áreas:

| Área | Naturaleza | Contenido |
| --- | --- | --- |
| **SGA** (*System Global Area*) | **Compartida** por todos los procesos de la instancia; se reserva al arrancar | Caché de datos, caché de SQL y del diccionario, búfer de *redo*, *pools* auxiliares |
| **PGA** (*Program Global Area*) | **Privada** de cada proceso (servidor o de fondo) | Áreas de trabajo de ordenación y *hash*, estado de la sesión (con servidores dedicados), pila, variables de PL/SQL |

A diferencia de PostgreSQL, que usa una caché propia moderada y confía en la del sistema operativo ([S15D2](S15D2_MEMORIA.md)), Oracle suele trabajar con **E/S directa** o asíncrona (`FILESYSTEMIO_OPTIONS = SETALL`) o con ASM, que no pasa por la caché del sistema operativo: la ***buffer cache*** de la SGA es la caché principal y, por tanto, suele ser **grande** (la mayor parte de la memoria del servidor que no necesitan la PGA y el sistema).

La configuración de memoria determina el rendimiento (aciertos de caché, análisis de SQL, ordenaciones en memoria) y la estabilidad (errores `ORA-04031` por falta de memoria compartida, `ORA-04036` por exceso de PGA, OOM del sistema operativo). El DBA debe elegir el modo de gestión, dimensionar cada área, interpretar los asesores y diagnosticar los problemas.

---

## 2. Fundamentos y conceptos

### 2.1. Modos de gestión de la memoria

| Modo | Parámetros | Funcionamiento | Consideraciones |
| --- | --- | --- | --- |
| **AMM** (*Automatic Memory Management*) | **`MEMORY_TARGET`**, `MEMORY_MAX_TARGET` | Oracle reparte un total entre SGA y PGA y los ajusta dinámicamente | Usa `/dev/shm` en Linux y es **incompatible con las páginas enormes**: por eso **no se recomienda** en servidores con SGA grande (más de unos 4 GB) |
| **ASMM** (*Automatic Shared Memory Management*) | **`SGA_TARGET`** (y `SGA_MAX_SIZE`) + **`PGA_AGGREGATE_TARGET`** | Oracle reparte la SGA entre sus componentes automáticamente; la PGA se gestiona con su propio objetivo | **El modo habitual en producción**, compatible con páginas enormes |
| Manual | `DB_CACHE_SIZE`, `SHARED_POOL_SIZE`, `LARGE_POOL_SIZE`, `JAVA_POOL_SIZE`, `STREAMS_POOL_SIZE`... | El DBA fija cada componente | Casos especiales |
| Mínimos con ASMM | Fijar `DB_CACHE_SIZE`, `SHARED_POOL_SIZE`... junto con `SGA_TARGET` | Esos valores actúan como **mínimos** del componente | Evitar que un componente se reduzca demasiado |

### 2.2. Gránulos y redimensionamiento

| Concepto | Detalle |
| --- | --- |
| **Gránulo** | Unidad de asignación de memoria entre componentes de la SGA; su tamaño depende del tamaño total de la SGA (de 4 MB para SGA pequeñas a 16 MB, 32 MB, 64 MB... para SGA grandes) |
| **MMAN** (*Memory Manager*) | Proceso de fondo que mueve gránulos entre componentes con ASMM/AMM según las necesidades y los asesores |
| `SGA_MAX_SIZE` | Tamaño máximo reservado de la SGA (`SGA_TARGET` puede crecer hasta él sin reiniciar) |
| `V$SGA_DYNAMIC_COMPONENTS` | Tamaño actual, mínimo y máximo alcanzado de cada componente |
| `V$SGA_RESIZE_OPS` | Historial de redimensionamientos (qué componente creció o se redujo, cuándo y por qué) |

Redimensionamientos muy frecuentes entre la *buffer cache* y la *shared pool* (por ejemplo, la *shared pool* creciendo a costa de la caché por SQL con literales) indican un problema de la carga más que de configuración, y pueden fijarse mínimos para estabilizar.

### 2.3. Páginas enormes y la SGA

| Parámetro `USE_LARGE_PAGES` | Comportamiento |
| --- | --- |
| `TRUE` (por defecto) | Usa páginas enormes si las hay; si no son suficientes, usa las disponibles y el resto en páginas normales |
| **`ONLY`** | Si no hay suficientes páginas enormes para toda la SGA, la instancia **no arranca**: garantiza que la SGA esté entera en páginas enormes |
| `AUTO` | Intenta reservar las páginas enormes necesarias en el sistema operativo al arrancar |
| `AUTO_ONLY` (19c+) | Como `AUTO`, y no arranca si no lo consigue |
| `FALSE` | No las usa |

Con la SGA en páginas enormes, se evita el consumo de memoria de las tablas de páginas de cientos de procesos que la mapean, y la SGA no puede paginarse al disco. Se calcula el número de páginas necesario (la documentación incluye un script) y se reserva `vm.nr_hugepages`; el registro de alertas indica al arrancar cuánta SGA quedó en páginas enormes. Recordatorio: incompatible con AMM.

### 2.4. *Buffer cache*

| Elemento | Detalle |
| --- | --- |
| Contenido | Copias de **bloques** de datos, índices, *undo*... en memoria; estados: libre, limpio, **sucio** (modificado y pendiente de escribir por DBWn), fijado |
| Algoritmo | Lista LRU con **contador de accesos** (*touch count*): los bloques muy usados se mantienen; los recorridos completos de tablas grandes leen en el extremo frío de la lista o con **lecturas directas** a la PGA para no expulsar la caché útil |
| Lecturas directas (*direct path reads*) | Lecturas de segmentos grandes (recorridos completos en serie o en paralelo) que van directamente a la PGA sin pasar por la *buffer cache*; decisión automática según el tamaño del segmento y de la caché |
| **Pools** | `DEFAULT` (por defecto), **`KEEP`** (`DB_KEEP_CACHE_SIZE`: retener objetos pequeños muy usados), **`RECYCLE`** (`DB_RECYCLE_CACHE_SIZE`: aislar objetos de acceso aleatorio grande); un objeto se asigna con `STORAGE (BUFFER_POOL KEEP)` |
| Cachés de tamaño de bloque no estándar | `DB_nK_CACHE_SIZE` (2K, 4K, 16K, 32K) para tablespaces con otro tamaño de bloque |
| *Flash Cache* | Extensión de la caché en almacenamiento flash (`DB_FLASH_CACHE_FILE`) en ciertas plataformas |
| Asesor | `V$DB_CACHE_ADVICE`: lecturas físicas estimadas con distintos tamaños de caché |

### 2.5. *Shared pool*

| Componente | Contenido |
| --- | --- |
| ***Library cache*** | Cursores compartidos (padres e hijos) con sus planes, unidades PL/SQL compiladas, metadatos de objetos ([S12D2](S12D2_CURSORES.md), sección 3.4) |
| ***Dictionary cache*** (*row cache*) | Filas del diccionario de datos usadas por el análisis (usuarios, objetos, privilegios, columnas) |
| ***Result cache*** (de servidor) | Resultados de consultas y funciones (`RESULT_CACHE_MAX_SIZE`, `RESULT_CACHE_MODE`; [S8D3](S8D3_PROCEDURES_FUNCTIONS.md)) |
| Otros | Estructuras de control, estado de paquetes con servidores compartidos (parte de la UGA), ASH (con licencia) |
| **Subpools** | La *shared pool* se divide en varios subpools (según CPU y tamaño) para reducir la contención |
| `SHARED_POOL_RESERVED_SIZE` | Reserva para asignaciones grandes y contiguas |

**`ORA-04031: unable to allocate N bytes of shared memory`**: no hay memoria contigua suficiente en la *shared pool* (u otro *pool*). Causas habituales:

| Causa | Corrección |
| --- | --- |
| SQL con **literales** que llena la *library cache* de cursores de un solo uso y la fragmenta | Variables de enlace ([S12D3](S12D3_SQL_DINAMICO.md)); `CURSOR_SHARING = FORCE` como remedio temporal |
| *Shared pool* insuficiente para la carga (muchos objetos PL/SQL, muchos cursores hijos) | Aumentar `SGA_TARGET` o fijar un mínimo de `SHARED_POOL_SIZE` |
| Asignaciones grandes de componentes concretos (por ejemplo, ASH, paralelismo sin *large pool*) | *Large pool*, reservas |
| Errores del software | Parches |

`V$SGASTAT` muestra el reparto de la *shared pool* por componente y `V$SHARED_POOL_ADVICE` estima el efecto de cambiar su tamaño.

### 2.6. Otros componentes de la SGA

| Componente | Uso | Parámetro |
| --- | --- | --- |
| ***Large pool*** | Memoria de sesión con **servidores compartidos** y DRCP, búferes de **RMAN** (E/S de copias), mensajes de ejecución en **paralelo** | `LARGE_POOL_SIZE` (o automático con ASMM) |
| *Java pool* | Ejecución de Java en la base | `JAVA_POOL_SIZE` |
| *Streams pool* | Colas de Advanced Queuing con búferes, GoldenGate integrado, Data Pump | `STREAMS_POOL_SIZE` |
| ***Redo log buffer*** | Búfer circular de entradas de *redo* antes de que LGWR las escriba | `LOG_BUFFER` (normalmente automático; esperas `log buffer space` indican que es pequeño o que LGWR no da abasto) |
| ***In-Memory Column Store*** | Copia **columnar** de tablas seleccionadas para consultas analíticas | `INMEMORY_SIZE` (opción **Database In-Memory**, con licencia; existe un modo gratuito limitado en versiones recientes) |
| *Fixed SGA* | Estructuras internas de tamaño fijo | — |
| *Memoptimize pool* | Lecturas rápidas por clave y escrituras rápidas para IoT (18c+) | `MEMOPTIMIZE_POOL_SIZE` |

### 2.7. PGA a fondo

| Componente de la PGA | Contenido |
| --- | --- |
| Área de la sesión / UGA (con servidores dedicados) | Estado de la sesión, variables de paquetes ([S8D4](S8D4_PACKAGES.md)), cursores privados |
| **Áreas de trabajo SQL** | Memoria para **ordenaciones**, uniones ***hash***, creación de *bitmaps*, operaciones de agrupación |
| Colecciones y variables de PL/SQL | [S12D4](S12D4_PLSQL_AVANZADO.md), sección 3.1 |
| Búferes de lecturas directas | Recorridos con lectura directa |

**Modos de ejecución de un área de trabajo**:

| Modo | Significado |
| --- | --- |
| **Óptimo** (*optimal*) | La operación cabe entera en memoria |
| **Una pasada** (*one-pass*) | Los datos se escriben al **tablespace temporal** una vez y se leen una vez |
| **Varias pasadas** (*multi-pass*) | Varias escrituras y lecturas del temporal: muy costoso |

Con **`WORKAREA_SIZE_POLICY = AUTO`** (por defecto), Oracle reparte la memoria de las áreas de trabajo según **`PGA_AGGREGATE_TARGET`**, que es un **objetivo** (no un límite): el total puede superarlo. El límite **duro** es **`PGA_AGGREGATE_LIMIT`** (12c+): si la PGA total de la instancia lo supera, Oracle **termina** las llamadas o sesiones que más PGA usan (`ORA-04036`). Su valor por defecto es el mayor entre 2 GB, el 200 % de `PGA_AGGREGATE_TARGET` y 3 MB por proceso (`PROCESSES`), acotado en relación con la memoria física.

| Vista | Información |
| --- | --- |
| `V$PGASTAT` | PGA total asignada y usada, máximo alcanzado, *cache hit percentage* de las áreas de trabajo, recuento de sobreasignaciones |
| `V$PGA_TARGET_ADVICE` | Estimación del efecto de otros valores de `PGA_AGGREGATE_TARGET` |
| `V$SQL_WORKAREA`, `V$SQL_WORKAREA_ACTIVE` | Áreas de trabajo por sentencia: ejecuciones óptimas, de una pasada y de varias pasadas; memoria y temporal actuales |
| `V$PROCESS` (`PGA_USED_MEM`, `PGA_ALLOC_MEM`, `PGA_MAX_MEM`), `V$PROCESS_MEMORY` | PGA por proceso y por categoría |

### 2.8. Memoria en una CDB

En una base multitenant ([S18D5](S18D5_CDB_PDB.md)), la SGA y la PGA son de la **instancia** y las comparten todas las PDB. Desde 12.2, se pueden fijar **garantías y límites por PDB**:

| Parámetro a nivel de PDB | Efecto |
| --- | --- |
| `SGA_TARGET` | Máximo de SGA que puede usar la PDB |
| `SGA_MIN_SIZE` | SGA garantizada para la PDB |
| `DB_CACHE_SIZE`, `SHARED_POOL_SIZE` | Mínimos garantizados de esos componentes |
| `PGA_AGGREGATE_TARGET`, `PGA_AGGREGATE_LIMIT` | Objetivo y límite de PGA de la PDB |

Además, Resource Manager de la CDB reparte CPU, sesiones y E/S entre PDB. Sin límites, una PDB con mucha carga puede desplazar de la caché los datos de las demás (vecino ruidoso).

---

## 3. Arquitectura y componentes

### 3.1. Reparto típico de la memoria de un servidor dedicado

```text
 Memoria física: 256 GB
 ├── SGA (páginas enormes):       ~150 GB   (buffer cache ~120 GB, shared pool ~20 GB, large pool, redo buffer...)
 ├── PGA_AGGREGATE_TARGET:          40 GB   (PGA_AGGREGATE_LIMIT, por ejemplo, 80 GB)
 ├── Procesos y sistema operativo:  ~20 GB
 └── Margen y caché del SO:         resto   (con E/S directa, la caché del SO aporta poco a los datos)
```

El reparto es orientativo: cargas OLTP priorizan la *buffer cache*; cargas analíticas con grandes ordenaciones y uniones *hash*, la PGA.

### 3.2. Asesores de memoria

| Vista | Pregunta que responde |
| --- | --- |
| `V$MEMORY_TARGET_ADVICE` | Con AMM: efecto de cambiar `MEMORY_TARGET` en el tiempo de la base |
| **`V$SGA_TARGET_ADVICE`** | Efecto de cambiar `SGA_TARGET` en el tiempo de la base y en las lecturas físicas |
| `V$DB_CACHE_ADVICE` | Lecturas físicas estimadas con otros tamaños de *buffer cache* |
| `V$SHARED_POOL_ADVICE` | Tiempo de análisis ahorrado con otros tamaños de *shared pool* |
| **`V$PGA_TARGET_ADVICE`** | Porcentaje de aciertos de las áreas de trabajo y sobreasignaciones con otros valores de `PGA_AGGREGATE_TARGET` |

Los asesores se basan en la carga observada desde el arranque: sus estimaciones son útiles tras un periodo representativo de actividad.

### 3.3. Diagnóstico de problemas de memoria

| Síntoma | Fuente | Posible causa |
| --- | --- | --- |
| Esperas `db file sequential read`/`scattered read` altas | Eventos de espera, `V$DB_CACHE_ADVICE` | *Buffer cache* insuficiente para el conjunto de trabajo, o SQL ineficiente ([S13D1](S13D1_SQL_TUNING_BASICO.md)) |
| `ORA-04031` | Registro de alertas, `V$SGASTAT`, `V$SGA_RESIZE_OPS` | Fragmentación por literales, *shared pool* pequeña |
| Esperas `library cache: mutex X`, `cursor: pin S` | Eventos de espera | Análisis excesivos, contención en cursores |
| Ordenaciones en disco (`direct path write temp`) | `V$SQL_WORKAREA`, `V$TEMPSEG_USAGE` | PGA insuficiente o SQL que ordena demasiado |
| `ORA-04036` | Registro de alertas | Sesiones con PGA excesiva (colecciones de PL/SQL, áreas de trabajo) |
| `log buffer space` | Eventos de espera | `LOG_BUFFER` pequeño o *redo* lento |
| Intercambio (*swap*) del sistema operativo | Herramientas del SO | Memoria total excesiva (SGA + PGA + SO) |

---

## 4. Funcionamiento interno

### 4.1. Lectura de un bloque

1. El proceso servidor calcula la dirección del bloque y busca en la *buffer cache* (tabla *hash* con cadenas protegidas por *latches* `cache buffers chains`).
2. **Acierto**: incrementa el contador de accesos del búfer y lo usa (lectura lógica, *consistent get* o *current get*).
3. **Fallo**: busca un búfer libre recorriendo la lista LRU desde el extremo frío (si encuentra muchos sucios, pide a DBWn que escriba), lee el bloque del disco (`db file sequential read`) y lo coloca en la caché.
4. Para una lectura consistente que necesita una versión anterior, crea un bloque CR aplicando *undo* ([S11D3](S11D3_MVCC.md), sección 2.6).

### 4.2. Análisis de una sentencia y la *shared pool*

1. Se calcula el *hash* del texto y se busca en la *library cache* (con *mutex*).
2. Si existe un cursor compartible: **análisis parcial**.
3. Si no: **análisis completo**: se consulta el *dictionary cache* (objetos, columnas, privilegios, estadísticas), se optimiza y se reserva memoria en la *shared pool* para el nuevo cursor (posiblemente desalojando objetos no fijados).
4. Si no hay memoria contigua suficiente tras desalojar, `ORA-04031`.

### 4.3. Asignación de memoria de trabajo en la PGA

1. Al empezar una operación de ordenación o *hash*, el proceso pide un tamaño de área de trabajo al gestor de memoria de la PGA.
2. El gestor calcula un tamaño en función de `PGA_AGGREGATE_TARGET`, de la memoria ya usada por todas las sesiones y de los límites internos por operación.
3. Si los datos caben: modo óptimo; si no, la operación vuelca al tablespace temporal (una o varias pasadas).
4. Si la PGA total de la instancia supera `PGA_AGGREGATE_LIMIT`, Oracle termina las llamadas de las sesiones que más consumen.

---

## 5. Conceptos técnicos importantes

### 5.1. Criterios de dimensionamiento

| Decisión | Criterio |
| --- | --- |
| Modo de gestión | ASMM (`SGA_TARGET` + `PGA_AGGREGATE_TARGET`) con páginas enormes en servidores de producción; AMM solo en sistemas pequeños |
| Tamaño de la SGA | Conjunto de trabajo de la carga (asesores, aciertos, esperas de E/S), memoria disponible tras PGA y sistema |
| Mínimos de componentes | `SHARED_POOL_SIZE`/`DB_CACHE_SIZE` mínimos si hay redimensionamientos oscilantes |
| `PGA_AGGREGATE_TARGET` | Según la carga (OLTP: moderada; analítica: alta) y `V$PGA_TARGET_ADVICE` |
| `PGA_AGGREGATE_LIMIT` | Por encima del pico legítimo, por debajo de lo que pondría en riesgo el servidor |
| Páginas enormes | `USE_LARGE_PAGES = ONLY` cuando se quiere garantizar (con la reserva correcta) |
| CDB | Límites por PDB (`SGA_TARGET`, `PGA_AGGREGATE_LIMIT` a nivel de PDB) en consolidaciones |

### 5.2. Memoria: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Caché de datos | *Buffer cache* **grande**, normalmente con E/S directa | `shared_buffers` moderado + caché del SO |
| Caché de SQL | *Library cache* **compartida** entre sesiones | Planes en caché por sesión |
| Memoria de trabajo | Gestionada globalmente (`PGA_AGGREGATE_TARGET`) con límite duro | `work_mem` por operación sin límite global |
| Gestión automática | AMM / ASMM con asesores | Valores fijos |
| Errores típicos | `ORA-04031`, `ORA-04036` | `out of memory`, OOM del SO |
| Memoria por "base" | Límites por PDB | No (clúster) |

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración de memoria con ASMM y páginas enormes

```sql
ALTER SYSTEM SET memory_target = 0 SCOPE = SPFILE;              -- sin AMM
ALTER SYSTEM SET sga_max_size = 160G SCOPE = SPFILE;
ALTER SYSTEM SET sga_target = 150G SCOPE = SPFILE;
ALTER SYSTEM SET shared_pool_size = 16G SCOPE = SPFILE;          -- mínimo de la shared pool
ALTER SYSTEM SET pga_aggregate_target = 40G SCOPE = SPFILE;
ALTER SYSTEM SET pga_aggregate_limit = 80G SCOPE = SPFILE;
ALTER SYSTEM SET use_large_pages = 'ONLY' SCOPE = SPFILE;
-- Reinicio planificado (los parámetros con SCOPE = SPFILE se aplican al arrancar; Semana 19)
```

```ini
# /etc/sysctl.d/97-oracle-hugepages.conf (calculado para una SGA de 160 GB con páginas de 2 MB, más margen)
vm.nr_hugepages = 82000
```

```text
# Registro de alertas al arrancar (extracto ilustrativo)
Supported system pagesize(s):
  PAGESIZE  AVAILABLE_PAGES  EXPECTED_PAGES  ALLOCATED_PAGES  ERROR(s)
        4K       Configured              12              12        NONE
     2048K            82000           81921           81921        NONE
```

### 6.2. Componentes de la SGA y redimensionamientos

```sql
SELECT component, ROUND(current_size / 1024 / 1024 / 1024, 1) AS gb_actual,
       ROUND(min_size / 1024 / 1024 / 1024, 1) AS gb_min, ROUND(max_size / 1024 / 1024 / 1024, 1) AS gb_max,
       granule_size / 1024 / 1024 AS granulo_mb
FROM   v$sga_dynamic_components
WHERE  current_size > 0;

SELECT component, oper_type, initial_size / 1024 / 1024 AS inicial_mb, final_size / 1024 / 1024 AS final_mb,
       status, start_time
FROM   v$sga_resize_ops
ORDER  BY start_time DESC
FETCH FIRST 10 ROWS ONLY;
```

### 6.3. Asesor de la SGA

```sql
SELECT sga_size / 1024 AS sga_gb, sga_size_factor, estd_db_time_factor, estd_physical_reads
FROM   v$sga_target_advice
ORDER  BY sga_size;
```

```text
 SGA_GB  SGA_SIZE_FACTOR  ESTD_DB_TIME_FACTOR  ESTD_PHYSICAL_READS
 ------  ---------------  -------------------  -------------------
   75           .5               1.38               9 812 220 110
  112          .75               1.09               4 120 412 007
  150            1               1                  3 011 422 812
  187         1.25                .98               2 901 115 300
  225          1.5                .98               2 880 004 120
```

Resultado ilustrativo: aumentar la SGA más allá del valor actual apenas reduce el tiempo de la base (factor 0,98): la memoria adicional aportaría poco.

### 6.4. Reparto de la *shared pool* y `ORA-04031`

```sql
SELECT pool, name, ROUND(bytes / 1024 / 1024) AS mb
FROM   v$sgastat
WHERE  pool = 'shared pool'
ORDER  BY bytes DESC
FETCH FIRST 10 ROWS ONLY;

-- Sentencias "iguales salvo literales" que llenan la library cache (S12D2)
SELECT force_matching_signature, COUNT(*) AS cursores, MAX(sql_text) AS ejemplo
FROM   v$sql
WHERE  force_matching_signature <> 0
GROUP  BY force_matching_signature
HAVING COUNT(*) > 500
ORDER  BY cursores DESC;
```

### 6.5. Estado de la PGA y del asesor

```sql
SELECT name, ROUND(value / 1024 / 1024) AS mb, unit
FROM   v$pgastat
WHERE  name IN ('aggregate PGA target parameter', 'total PGA allocated', 'maximum PGA allocated',
                'total PGA used for auto workareas', 'over allocation count', 'cache hit percentage');

SELECT ROUND(pga_target_for_estimate / 1024 / 1024 / 1024) AS objetivo_gb, pga_target_factor,
       estd_pga_cache_hit_percentage, estd_overalloc_count
FROM   v$pga_target_advice
ORDER  BY pga_target_for_estimate;
```

Un `over allocation count` creciente indica que el objetivo es insuficiente: Oracle no puede respetarlo y la PGA real lo supera.

### 6.6. Áreas de trabajo que van a disco

```sql
SELECT sql_id, operation_type, policy,
       optimal_executions, onepass_executions, multipasses_executions,
       ROUND(last_memory_used / 1024 / 1024) AS ultima_mem_mb,
       ROUND(last_tempseg_size / 1024 / 1024) AS ultimo_temp_mb
FROM   v$sql_workarea
WHERE  onepass_executions + multipasses_executions > 0
ORDER  BY multipasses_executions DESC, onepass_executions DESC
FETCH FIRST 10 ROWS ONLY;
```

### 6.7. Objetos en el *pool* `KEEP`

```sql
ALTER SYSTEM SET db_keep_cache_size = 2G SCOPE = BOTH;
ALTER TABLE ventas.tarifa STORAGE (BUFFER_POOL KEEP);
ALTER INDEX ventas.tarifa_pk STORAGE (BUFFER_POOL KEEP);
```

Útil para tablas de referencia pequeñas y muy consultadas que, en la caché por defecto, son desplazadas por recorridos de tablas grandes; no sustituye a la corrección de SQL ineficiente.

### 6.8. Límites de memoria por PDB

```sql
ALTER SESSION SET CONTAINER = ERPPDB;
ALTER SYSTEM SET sga_target = 40G SCOPE = BOTH;                 -- máximo de SGA para esta PDB
ALTER SYSTEM SET sga_min_size = 20G SCOPE = BOTH;               -- garantía
ALTER SYSTEM SET pga_aggregate_limit = 16G SCOPE = BOTH;

SELECT con_id, name, value FROM v$system_parameter
WHERE  name IN ('sga_target', 'sga_min_size', 'pga_aggregate_limit');
```

---

## 7. Enfoque profesional DBA

- **Elegir ASMM con páginas enormes** en servidores de producción y reservar AMM para sistemas pequeños.
- **Dimensionar la SGA y la PGA** según la carga y la memoria disponible, con márgenes para el sistema operativo, y fijar mínimos de componentes si hay redimensionamientos oscilantes.
- **Garantizar las páginas enormes** (`USE_LARGE_PAGES = ONLY` con la reserva correcta) y verificar su uso en el registro de alertas.
- **Interpretar los asesores** (`V$SGA_TARGET_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$DB_CACHE_ADVICE`, `V$SHARED_POOL_ADVICE`) tras periodos representativos.
- **Prevenir `ORA-04031`** con variables de enlace y una *shared pool* adecuada; diagnosticar con `V$SGASTAT` y el historial de redimensionamientos.
- **Fijar `PGA_AGGREGATE_LIMIT`** de forma consciente y vigilar `over allocation count`, áreas de trabajo en disco y `ORA-04036`.
- **Limitar la memoria por PDB** en consolidaciones multitenant.
- **Correlacionar** los síntomas de memoria con el SQL y el código que los causan, antes de aumentar la memoria.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| AMM con SGA grande | Sin páginas enormes; consumo de tablas de páginas | ASMM + páginas enormes |
| `USE_LARGE_PAGES = TRUE` con reserva insuficiente | SGA parcialmente en páginas normales sin aviso evidente | `ONLY` y revisar el registro de alertas |
| Páginas enormes transparentes activas | Latencias y consumo inesperado | Desactivarlas |
| *Shared pool* fragmentada por literales | `ORA-04031` | Variables de enlace |
| Redimensionamientos constantes | Inestabilidad de rendimiento | Mínimos por componente |
| `PGA_AGGREGATE_TARGET` bajo | Ordenaciones en disco; sobreasignaciones | Asesor y ajuste |
| `PGA_AGGREGATE_LIMIT` demasiado bajo | Sesiones terminadas por `ORA-04036` | Dimensionarlo sobre el pico legítimo |
| Colecciones de PL/SQL sin límite | PGA desbordada | `BULK COLLECT ... LIMIT` |
| SGA + PGA + SO mayores que la memoria física | *Swap* o terminación de procesos | Planificar el total |
| PDB sin límites en consolidaciones | Vecinos ruidosos | Límites por PDB y Resource Manager |
| *In-Memory* sin licencia | Incumplimiento de licencia | Verificar opciones licenciadas |

---

## 9. Resumen conceptual

- Oracle usa una **SGA** compartida (*buffer cache*, *shared pool*, *large pool*, *redo log buffer* y otros *pools*) y una **PGA** privada por proceso (áreas de trabajo, estado de sesión, PL/SQL); con E/S directa, la *buffer cache* es la caché principal y suele ser grande.
- Modos de gestión: **AMM** (`MEMORY_TARGET`, incompatible con páginas enormes), **ASMM** (`SGA_TARGET` + `PGA_AGGREGATE_TARGET`, el habitual) y manual; la memoria se asigna en **gránulos** que **MMAN** mueve entre componentes.
- La **SGA en páginas enormes** (`USE_LARGE_PAGES`, mejor `ONLY`) evita el coste de las tablas de páginas y la paginación.
- La ***buffer cache*** usa una LRU con *touch count*, lecturas directas para recorridos grandes, *pools* `KEEP`/`RECYCLE` y cachés de otros tamaños de bloque.
- La ***shared pool*** contiene la *library cache*, el *dictionary cache* y la *result cache*; su fragmentación (típicamente por SQL con literales) produce **`ORA-04031`**.
- En la **PGA**, las áreas de trabajo se ejecutan en modo **óptimo**, de **una pasada** o de **varias pasadas**; **`PGA_AGGREGATE_TARGET`** es un objetivo y **`PGA_AGGREGATE_LIMIT`** un límite duro (`ORA-04036`).
- Los **asesores** (`V$SGA_TARGET_ADVICE`, `V$PGA_TARGET_ADVICE`, `V$DB_CACHE_ADVICE`, `V$SHARED_POOL_ADVICE`) orientan el dimensionamiento.
- En una **CDB**, la memoria es de la instancia, con garantías y límites por PDB (12.2+).

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — Administrator's Guide: Managing Memory](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-memory.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Database Memory Allocation, Tuning the SGA, Tuning the Database Buffer Cache, Tuning the Shared Pool and the Large Pool, Tuning the Program Global Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
- [Oracle Database 19c — Database Installation Guide for Linux: Configuring HugePages](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/)
- [Oracle Database 19c — Reference: `SGA_TARGET`, `MEMORY_TARGET`, `PGA_AGGREGATE_TARGET`, `PGA_AGGREGATE_LIMIT`, `USE_LARGE_PAGES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: `V$SGASTAT`, `V$SGA_DYNAMIC_COMPONENTS`, `V$SGA_RESIZE_OPS`, `V$PGASTAT`, `V$SQL_WORKAREA`, vistas de asesores](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Multitenant Administrator's Guide: Managing Memory for PDBs](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)
- [Oracle Database In-Memory Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/inmem/)

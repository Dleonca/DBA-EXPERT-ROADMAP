# La PGA por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** los componentes de la PGA, los modos de ejecución de las áreas de trabajo (óptimo, una pasada, varias pasadas), `PGA_AGGREGATE_TARGET` como objetivo, `PGA_AGGREGATE_LIMIT` como límite, las vistas y el asesor se estudiaron en [S18D2](S18D2_SGA_PGA.md) (sección 2.7 y ejemplos 6.5 y 6.6); la memoria de PL/SQL, en [S12D4](S12D4_PLSQL_AVANZADO.md) (sección 3.1). Este documento estudia la PGA **como sistema de gestión de memoria**: su **estructura** (área privada de SQL con su parte persistente y de ejecución, UGA y su ubicación según el tipo de servidor, memoria de sesión, áreas de trabajo, PL/SQL); la diferencia entre memoria **ajustable** y **no ajustable**; el **gestor de memoria de áreas de trabajo** (el "intermediario" que calcula un **límite global** y los **límites por área de trabajo** a partir de `PGA_AGGREGATE_TARGET`, en serie y en paralelo); cómo un área de trabajo **decide** su modo y se adapta durante la ejecución; la relación con el **tablespace temporal**; el funcionamiento de **`PGA_AGGREGATE_LIMIT`** (qué sesiones se terminan y por qué); la contabilidad por proceso (`V$PROCESS_MEMORY_DETAIL`); y el diagnóstico de procesos con PGA excesiva. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

La **PGA** (*Program Global Area*) es la memoria **privada** de cada proceso de Oracle. A diferencia de la SGA, no se comparte, se asigna y libera dinámicamente, y su consumo total depende del número de procesos y de lo que hace cada uno.

Su comportamiento interno es más sofisticado que el de `work_mem` de PostgreSQL ([S27D4](S27D4_MEMORY_CONTEXTS.md), sección 2.4): Oracle reparte **dinámicamente** la memoria de las áreas de trabajo entre todas las sesiones activas para cumplir un **objetivo global**, de modo que una ordenación puede recibir mucha memoria cuando el sistema está tranquilo y poca en las horas punta.

Para el DBA, entender esta mecánica explica:

- por qué la misma consulta va a disco (`direct path write temp`) unas veces y otras no;
- por qué la PGA total supera `PGA_AGGREGATE_TARGET`;
- por qué una sesión con colecciones PL/SQL enormes puede provocar `ORA-04036` en otras;
- cómo dimensionar la PGA y el tablespace temporal de forma coherente.

---

## 2. Fundamentos y conceptos

### 2.1. Estructura de la PGA

| Componente | Contenido | ¿Ajustable? |
| --- | --- | --- |
| **Área privada de SQL** — parte **persistente** | Información de enlace (*binds*) y de tipos de un cursor abierto; dura mientras el cursor esté abierto | No |
| Área privada de SQL — parte de **ejecución** (*runtime*) | Estado de la ejecución en curso; se libera al terminar | No (salvo sus áreas de trabajo) |
| **Áreas de trabajo SQL** (*work areas*) | Ordenaciones, uniones *hash*, *bitmap merge*, *bitmap create*, agrupaciones *hash*, ventanas analíticas | **Sí** (las gestiona el intermediario) |
| **UGA** (*User Global Area*) | Estado de la sesión: variables de paquetes, cursores abiertos, información de inicio de sesión | No |
| Ubicación de la UGA | **Servidor dedicado**: dentro de la PGA. **Servidor compartido / DRCP**: en la SGA (*large pool*), porque la sesión puede ser atendida por distintos procesos | — |
| Memoria de PL/SQL | Colecciones, variables, pila de llamadas, cursores PL/SQL | **No** (ej.: `BULK COLLECT` sin `LIMIT`) |
| Búferes de lectura y escritura directa | Lecturas directas de recorridos completos, escrituras al temporal | No |
| Memoria de Java y otras | Según el uso | No |

### 2.2. Ajustable frente a no ajustable

| Tipo | Gestión | Riesgo |
| --- | --- | --- |
| **Ajustable** (áreas de trabajo) | El intermediario decide su tamaño; si no hay memoria, la operación usa el **temporal** | Rendimiento (E/S temporal), no error |
| **No ajustable** (cursores, UGA, PL/SQL) | Se asigna lo que se pide | Crecimiento sin control → presión de memoria del servidor; `ORA-04030` (falta de memoria del proceso) o `ORA-04036` (límite de la instancia) |

`PGA_AGGREGATE_TARGET` solo puede controlar la parte **ajustable**: si la no ajustable crece, la PGA total supera el objetivo ("sobreasignación").

### 2.3. El intermediario de memoria (*memory broker*)

| Elemento | Detalle |
| --- | --- |
| Función | Repartir `PGA_AGGREGATE_TARGET` entre las áreas de trabajo activas, descontando la memoria no ajustable en uso |
| Ciclo | Recalcula periódicamente (cada pocos segundos) y en ciertos eventos |
| **Límite global** (*global memory bound*) | Tamaño máximo que puede recibir **un** área de trabajo en este momento; baja cuando hay muchas áreas activas o mucha memoria no ajustable, y sube cuando el sistema está libre |
| Límites por área de trabajo en serie | Un área individual no puede usar más de una fracción del objetivo (del orden del 5 % hasta ciertos tamaños de objetivo, con un tope absoluto que depende de la versión y del objetivo) |
| Paralelismo | El conjunto de áreas de una operación paralela puede usar hasta una fracción mayor del objetivo (del orden del 50 %), repartida entre los esclavos |
| Publicación | `V$PGASTAT`: `aggregate PGA auto target` (lo disponible para lo ajustable), `global memory bound` |
| Consecuencia | La memoria de una ordenación **no es fija**: depende de la carga del sistema en el momento |

(Los porcentajes y topes exactos son internos, cambian entre versiones y no deben ajustarse con parámetros ocultos.)

### 2.4. Decisión del modo de un área de trabajo

```text
Al iniciar la operación (y periódicamente durante ella):
 1. Estimar la memoria necesaria para el modo óptimo (según las filas y anchos esperados)
 2. Consultar el límite global actual
 3. Si óptimo ≤ límite → modo ÓPTIMO (todo en memoria)
 4. Si no, si la memoria para una pasada ≤ límite → modo UNA PASADA (escribir al temporal una vez)
 5. Si no → VARIAS PASADAS
 Durante la ejecución, el área puede crecer o reducirse si el límite cambia o la estimación era errónea
```

| Modo | Coste |
| --- | --- |
| Óptimo | Sin E/S temporal |
| Una pasada | Escribir y leer los datos una vez (`direct path write temp`, `direct path read temp`) |
| Varias pasadas | Varias lecturas y escrituras: puede multiplicar el tiempo por mucho |

La proporción de ejecuciones en modo óptimo es la métrica clave (`V$PGASTAT`: `cache hit percentage`, y `V$SQL_WORKAREA_HISTOGRAM` por tamaños).

---

## 3. Arquitectura y componentes

### 3.1. `PGA_AGGREGATE_LIMIT`

| Aspecto | Detalle |
| --- | --- |
| Función | Límite **duro** de la PGA total de la instancia (12c+) |
| Valor por defecto | El mayor entre 2 GB, el 200 % de `PGA_AGGREGATE_TARGET` y 3 MB × `PROCESSES` (con topes relacionados con la memoria física y la SGA) ([S18D2](S18D2_SGA_PGA.md), sección 2.7) |
| Al superarlo | Oracle **aborta las llamadas** de las sesiones que más memoria **no ajustable** usan (`ORA-04036: PGA memory used by the instance exceeds PGA_AGGREGATE_LIMIT`); si no basta, **termina** sesiones; los procesos de fondo y `SYS` no se terminan |
| Por PDB | `PGA_AGGREGATE_LIMIT` y `PGA_AGGREGATE_TARGET` configurables por PDB (12.2+) |
| `0` | Sin límite (comportamiento previo a 12c): riesgo de agotar la memoria del servidor |
| Registro | El registro de alertas y las trazas indican qué sesiones se interrumpieron y cuánta memoria usaban |

### 3.2. Contabilidad por proceso

| Vista | Contenido |
| --- | --- |
| `V$PROCESS` | `PGA_USED_MEM`, `PGA_ALLOC_MEM`, `PGA_FREEABLE_MEM`, `PGA_MAX_MEM` por proceso |
| **`V$PROCESS_MEMORY`** | Por categoría: `SQL`, `PL/SQL`, `Freeable`, `Other` |
| **`V$PROCESS_MEMORY_DETAIL`** | Detalle por *heap* y componente, tras activarlo para un proceso (`ALTER SESSION SET EVENTS 'immediate trace name pga_detail_get level <pid>'` o `ORADEBUG`); útil para identificar fugas (instrucción para diagnóstico, con cuidado) |
| `V$SQL_WORKAREA_ACTIVE` | Áreas de trabajo en curso: operación, memoria actual, máxima, temporal en uso, número de pasadas |
| `V$SQL_WORKAREA` | Histórico por cursor: ejecuciones óptimas, de una y de varias pasadas, último tamaño |
| `V$TEMPSEG_USAGE` | Uso del temporal por sesión ([S20D1](S20D1_TABLESPACES_ORACLE.md), ejemplo 6.5) |

### 3.3. PGA y tablespace temporal

| Relación | Detalle |
| --- | --- |
| Áreas de trabajo que no caben | Se vuelcan al **tablespace temporal** (`TEMP`) |
| Dimensionamiento conjunto | Una PGA pequeña desplaza carga al temporal (E/S); un temporal pequeño provoca `ORA-01652` cuando la PGA no basta |
| Tablas temporales globales | Usan el temporal (y el *undo* temporal si está activado, [S20D5](S20D5_UNDO.md)) |
| Esperas | `direct path write temp`, `direct path read temp` |

### 3.4. PGA en servidores compartidos y DRCP

| Modelo | UGA | Consecuencia |
| --- | --- | --- |
| Servidor dedicado | En la PGA del proceso | Memoria por conexión, aunque esté inactiva |
| Servidor compartido | En el *large pool* (SGA) | Menos procesos; la UGA de todas las sesiones en la SGA |
| DRCP | En el *pool* compartido de la base (SGA) | Igual |

---

## 4. Funcionamiento interno

### 4.1. La misma ordenación a distintas horas

| Momento | Áreas activas | Límite global | Ordenación de 800 MB |
| --- | --- | --- | --- |
| 03:00 (sistema libre, objetivo 20 GB) | 4 | ~1 GB | **Óptima** |
| 11:00 (punta, objetivo 20 GB) | 300 + mucha memoria no ajustable | ~60 MB | **Una pasada** (800 MB escritos y leídos del temporal) |
| 11:00 con PL/SQL de una sesión usando 6 GB de colecciones | 300 | ~40 MB | Una pasada o varias |

Esto explica variaciones de rendimiento de una misma consulta sin cambio de plan.

### 4.2. Sobreasignación

| Situación | Efecto |
| --- | --- |
| Memoria no ajustable (PL/SQL, cursores) + mínimos de las áreas de trabajo > objetivo | `over allocation count` aumenta en `V$PGASTAT`; la PGA total supera el objetivo |
| Interpretación | El objetivo es demasiado bajo para la carga, o hay consumidores no ajustables excesivos |
| Acción | Aumentar el objetivo (con el asesor) o corregir los consumidores (colecciones sin `LIMIT`, demasiados cursores abiertos) |

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de la PGA

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| Muchas esperas `direct path write/read temp` | `V$SQL_WORKAREA` (pasadas), `V$PGASTAT` (`cache hit percentage`) | Objetivo mayor (asesor), o reducir el volumen de las operaciones (planes, filtros) |
| Ejecuciones de varias pasadas | `V$SQL_WORKAREA.MULTIPASSES_EXECUTIONS` | Prioridad alta: memoria o rediseño |
| `over allocation count` > 0 | `V$PGASTAT` | Objetivo o consumidores no ajustables |
| `ORA-04036` | Registro de alertas, sesiones interrumpidas, `V$PROCESS_MEMORY` | Identificar el consumidor (PL/SQL, cursores); ajustar el límite si la carga es legítima |
| `ORA-04030` | Falta de memoria del proceso en el SO (límites, `ulimit`, memoria física) | Memoria del servidor, consumo del proceso |
| PGA total que crece con el número de conexiones | `V$PROCESS` | *Pools*, servidores compartidos o DRCP |

### 5.2. PGA de Oracle frente a la memoria privada de PostgreSQL

| Aspecto | Oracle | PostgreSQL ([S27D4](S27D4_MEMORY_CONTEXTS.md)) |
| --- | --- | --- |
| Memoria de operaciones | Repartida dinámicamente con un objetivo global | `work_mem` fijo por nodo |
| Adaptación a la carga | Sí (límite global variable) | No |
| Límite total | `PGA_AGGREGATE_LIMIT` (interrumpe sesiones) | No nativo (SO, cgroups) |
| Planes | En la SGA (compartidos) | En la memoria privada |
| Volcado a disco | Tablespace temporal | Archivos temporales |
| Observación | `V$PGASTAT`, `V$SQL_WORKAREA*`, `V$PROCESS_MEMORY*` | `pg_backend_memory_contexts`, `temp_files` |

---

## 6. Ejemplos ilustrativos

### 6.1. Estado del intermediario

```sql
SELECT name, ROUND(value / 1048576) AS mb, unit
FROM   v$pgastat
WHERE  name IN ('aggregate PGA target parameter', 'aggregate PGA auto target', 'global memory bound',
                'total PGA inuse', 'total PGA allocated', 'maximum PGA allocated',
                'total freeable PGA memory', 'over allocation count', 'cache hit percentage');
```

(`over allocation count` y `cache hit percentage` no son MB: leer la columna `VALUE` directamente.)

### 6.2. Histograma de áreas de trabajo por tamaño

```sql
SELECT low_optimal_size / 1024 AS desde_kb, (high_optimal_size + 1) / 1024 AS hasta_kb,
       optimal_executions, onepass_executions, multipasses_executions
FROM   v$sql_workarea_histogram
WHERE  total_executions > 0 ORDER BY low_optimal_size;
```

### 6.3. Áreas de trabajo activas

```sql
SELECT sid, operation_type, ROUND(actual_mem_used / 1048576) AS mem_mb,
       ROUND(max_mem_used / 1048576) AS max_mb, ROUND(tempseg_size / 1048576) AS temp_mb, number_passes
FROM   v$sql_workarea_active ORDER BY actual_mem_used DESC;
```

### 6.4. Procesos con más PGA y su composición

```sql
SELECT p.spid, s.sid, s.username, s.module,
       ROUND(p.pga_alloc_mem / 1048576) AS pga_mb, ROUND(p.pga_max_mem / 1048576) AS pga_max_mb
FROM   v$process p LEFT JOIN v$session s ON s.paddr = p.addr
ORDER  BY p.pga_alloc_mem DESC FETCH FIRST 10 ROWS ONLY;

SELECT category, ROUND(allocated / 1048576) AS mb, ROUND(used / 1048576) AS usado_mb
FROM   v$process_memory WHERE pid = (SELECT pid FROM v$process WHERE spid = '48211');
```

### 6.5. Asesor de la PGA

```sql
SELECT ROUND(pga_target_for_estimate / 1048576) AS objetivo_mb, pga_target_factor,
       estd_pga_cache_hit_percentage, estd_overalloc_count
FROM   v$pga_target_advice ORDER BY pga_target_for_estimate;
```

### 6.6. PL/SQL sin límite y su corrección

```sql
-- Consumo no ajustable: toda la tabla en una colección
SELECT * BULK COLLECT INTO v_tabla FROM app.movimientos;               -- millones de filas en la PGA

-- Por lotes
OPEN c; LOOP FETCH c BULK COLLECT INTO v_tabla LIMIT 1000; EXIT WHEN v_tabla.COUNT = 0; ... END LOOP; CLOSE c;
```

([S12D5](S12D5_BULK_PROCESSING.md))

---

## 7. Enfoque profesional DBA

- **Conocer la estructura** de la PGA y distinguir memoria **ajustable** (áreas de trabajo) de **no ajustable** (cursores, UGA, PL/SQL).
- **Entender el intermediario**: el límite global varía con la carga, y por eso la misma operación puede ir a disco o no.
- **Medir** la eficacia con la proporción de ejecuciones óptimas, las pasadas y el asesor, y dimensionar el objetivo y el temporal juntos.
- **Usar `PGA_AGGREGATE_LIMIT`** como protección del servidor e interpretar `ORA-04036` identificando el consumidor.
- **Diagnosticar procesos con PGA excesiva** con `V$PROCESS_MEMORY(_DETAIL)` y corregir los patrones (colecciones sin `LIMIT`, cursores abiertos).
- **Elegir el modelo de servidor** (dedicado, compartido, DRCP) según el número de conexiones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `PGA_AGGREGATE_TARGET` bajo para la carga | E/S temporal y varias pasadas | Asesor |
| `PGA_AGGREGATE_LIMIT = 0` | Agotamiento de la memoria del servidor | Mantener un límite |
| `WORKAREA_SIZE_POLICY = MANUAL` con `SORT_AREA_SIZE`/`HASH_AREA_SIZE` | Sin adaptación | `AUTO` |
| Colecciones PL/SQL masivas | `ORA-04036` en la instancia | `LIMIT` |
| Miles de conexiones dedicadas | PGA total elevada | *Pools*, DRCP |
| Ajustar parámetros ocultos del intermediario | Comportamiento imprevisible | Solo con Soporte |
| Temporal pequeño con PGA pequeña | `ORA-01652` | Dimensionar ambos |

---

## 9. Resumen conceptual

- La PGA contiene el **área privada de SQL** (persistente y de ejecución), las **áreas de trabajo**, la **UGA** (en la PGA con servidores dedicados, en la SGA con compartidos o DRCP), la memoria de **PL/SQL** y búferes de E/S directa.
- Solo las **áreas de trabajo** son **ajustables**: el **intermediario** reparte `PGA_AGGREGATE_TARGET` entre las activas calculando un **límite global** variable y límites por área en serie y en paralelo.
- Cada área decide su modo (**óptimo**, **una pasada**, **varias pasadas**) según el límite global y puede adaptarse durante la ejecución; lo que no cabe va al **temporal**.
- La memoria **no ajustable** provoca **sobreasignación** y, con **`PGA_AGGREGATE_LIMIT`**, la interrupción de las sesiones que más consumen (`ORA-04036`).
- `V$PGASTAT`, `V$SQL_WORKAREA*`, `V$PROCESS_MEMORY(_DETAIL)` y el asesor permiten medir, dimensionar y diagnosticar.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Program Global Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning the Program Global Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-program-global-area.html)
- [Oracle Database 19c — Reference: `PGA_AGGREGATE_TARGET`, `PGA_AGGREGATE_LIMIT`, `WORKAREA_SIZE_POLICY`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: `V$PGASTAT`, `V$SQL_WORKAREA`, `V$SQL_WORKAREA_ACTIVE`, `V$SQL_WORKAREA_HISTOGRAM`, `V$PROCESS_MEMORY`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

# La *shared pool* por dentro

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** los componentes de la *shared pool* (*library cache*, *dictionary cache*, *result cache*), los subpools, la reserva y las causas y correcciones generales de `ORA-04031` se estudiaron en [S18D2](S18D2_SGA_PGA.md) (sección 2.5 y ejemplo 6.4); los cursores compartidos, en [S12D2](S12D2_CURSORES.md) (sección 3.4); el SQL dinámico y las variables de enlace, en [S12D3](S12D3_SQL_DINAMICO.md); la caché del diccionario, en [S23D1](S23D1_DICCIONARIO_ORACLE.md) (sección 3.1). Este documento estudia la *shared pool* **como gestor de memoria y como caché de objetos**: el **gestor de *heaps*** (KGH): trozos, tipos (libres, recreables, liberables, permanentes), listas de libres, LRU de trozos recreables, **subpools** y **duraciones**, área **reservada**; la mecánica real de **`ORA-04031`**; la ***library cache***: *handles*, *heaps* de objetos, cursores **padre e hijo**, `SQL_ID` y valor *hash*; el **análisis** duro, blando y la **caché de cursores de sesión**; la **protección** con *mutex* y los bloqueos y *pins* de la *library cache*; las **invalidaciones**; por qué no se comparten los cursores (`V$SQL_SHARED_CURSOR`); la ***row cache***; la ***result cache***; la **fijación** de objetos; y el diagnóstico. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

La *shared pool* es la memoria donde Oracle guarda todo lo que **reutiliza entre sesiones** para no recalcularlo: los planes de ejecución, el código PL/SQL compilado, las filas del diccionario, los resultados cacheados. Es una de las grandes ventajas de Oracle (un plan se calcula una vez y lo usan miles de sesiones) y también una fuente clásica de problemas:

- **`ORA-04031`**: no hay memoria contigua suficiente.
- **Análisis duros** excesivos que consumen CPU y contienden en la *library cache*.
- Esperas **`cursor: pin S wait on X`**, **`library cache: mutex X`**, **`library cache lock`**, **`row cache lock`**.
- **Cursores hijo** que se multiplican por miles.
- Invalidaciones masivas tras un DDL o una recopilación de estadísticas.

Comprender cómo se gestiona la memoria de la *shared pool* y cómo se organizan los objetos de la *library cache* es imprescindible para diagnosticar estos problemas.

---

## 2. Fundamentos y conceptos

### 2.1. El gestor de *heaps* (KGH)

| Concepto | Detalle |
| --- | --- |
| *Heap* | Región de memoria gestionada en **trozos** (*chunks*); la *shared pool* es un *heap* (con subpools), y cada objeto de la *library cache* tiene a su vez *heaps* propios |
| Tipos de trozo | **`free`** (libre), **`recr`** (recreable: puede liberarse y reconstruirse si hace falta, por ejemplo el plan de un cursor no fijado), **`freeabl`** (liberable explícitamente por su propietario), **`perm`** (permanente durante la vida de la instancia) |
| Listas de libres | Por tamaño (*buckets*); una asignación busca en la lista adecuada |
| **LRU de recreables** | Si no hay memoria libre suficiente, se liberan trozos recreables **no fijados** desde el extremo frío de una LRU |
| Fusión | Trozos libres adyacentes se fusionan; aun así, con asignaciones de tamaños muy variados, la memoria se **fragmenta** |
| *Latch* | **`latch: shared pool`** protege la asignación en cada subpool |

### 2.2. Subpools y duraciones

| Elemento | Detalle |
| --- | --- |
| **Subpools** | La *shared pool* se divide en hasta 7 subpools (según CPU y tamaño), cada uno con su propio *latch*, listas de libres y LRU: reduce la contención |
| Asignación a un subpool | Un objeto se asigna a un subpool concreto (según un *hash*): un subpool puede quedarse sin memoria mientras otros tienen libre → `ORA-04031` con memoria libre total aparente |
| **Duraciones** (10g+) | Dentro de cada subpool, la memoria se agrupa por "duración" (instancia, sesión, ejecución...) para que la memoria liberada juntos esté junta y fragmente menos |
| Vista | `V$SGASTAT` (por componente), `X$KSMSS` (por subpool), `X$KSMSP` (trozos; **no** consultar en producción: recorre toda la *shared pool* con el *latch*) |

### 2.3. Área reservada

| Aspecto | Detalle |
| --- | --- |
| `SHARED_POOL_RESERVED_SIZE` | Parte de la *shared pool* (5 % por defecto) reservada para asignaciones **grandes** (por encima de un umbral, del orden de unos pocos KB) |
| Objetivo | Que las peticiones grandes encuentren memoria contigua aunque el resto esté fragmentado |
| `V$SHARED_POOL_RESERVED` | `REQUEST_FAILURES`, `REQUEST_MISSES`, `LAST_FAILURE_SIZE`: si hay fallos, el área reservada es pequeña o las peticiones grandes son demasiadas |

### 2.4. Mecánica de `ORA-04031`

```text
Petición de N bytes en el subpool k (duración d):
 1. Buscar en las listas de libres del tamaño adecuado
 2. Si no hay: liberar trozos recreables no fijados desde la LRU (varias rondas)
 3. Si es una petición grande: probar el área reservada
 4. Con ASMM/AMM: pedir a MMAN un crecimiento inmediato de la shared pool (S31D1, sección 2.5)
 5. Si todo falla: ORA-04031: unable to allocate N bytes of shared memory ("shared pool","objeto","tipo de heap","nombre de la asignación")
```

| Lectura del mensaje | Información |
| --- | --- |
| Tamaño solicitado | Peticiones pequeñas que fallan indican agotamiento real; grandes, fragmentación o reserva insuficiente |
| *Pool* | `shared pool`, `large pool`, `java pool`, `streams pool` |
| Nombre de la asignación (`KGLH0^...`, `SQLA^...`, `kglsim object batch`...) | Qué componente pedía la memoria: indica la causa (cursores, PL/SQL, ASH, etc.) |
| Traza e incidente | Volcado del estado del *heap* en el ADR ([S19D5](S19D5_ALERT_LOG.md)) |

---

## 3. Arquitectura y componentes

### 3.1. La *library cache*

| Elemento | Detalle |
| --- | --- |
| **Tabla *hash*** de la *library cache* | Localiza los objetos por nombre (para el SQL, por el valor *hash* de su texto) |
| ***Handle*** (objeto de la *library cache*, KGLOB) | Describe un objeto: nombre, tipo, dependencias, *mutex*, listas de bloqueos y *pins* |
| ***Heaps*** del objeto | `Heap 0` (metadatos, dependencias) y otros *heaps* (el plan ejecutable de un cursor, el código PL/SQL compilado...) |
| **Cursor padre** | Identificado por el **texto** del SQL (`SQL_ID`, derivado del *hash* del texto); contiene la lista de cursores hijo |
| **Cursor hijo** | Una **versión ejecutable**: plan, entorno del optimizador, enlaces, privilegios verificados; un padre puede tener muchos hijos |
| Objetos PL/SQL, tablas, sinónimos | También tienen *handles* (para dependencias e invalidación) |
| Vistas | `V$SQLAREA` (padres), `V$SQL` (hijos), `V$DB_OBJECT_CACHE` (objetos), `V$LIBRARYCACHE` (estadísticas por espacio de nombres) |

### 3.2. Análisis duro, blando y caché de cursores de sesión

| Tipo | Qué ocurre | Coste |
| --- | --- | --- |
| **Análisis duro** (*hard parse*) | No existe un cursor hijo reutilizable: análisis sintáctico y semántico, comprobación de privilegios, **optimización**, creación del padre o de un hijo nuevo | Alto: CPU, memoria de la *shared pool*, *mutex* y *latches* |
| **Análisis blando** (*soft parse*) | Existe el padre y un hijo compatible: se reutiliza tras comprobar el texto y el entorno | Moderado (búsqueda con *mutex*) |
| **Caché de cursores de sesión** (`SESSION_CACHED_CURSORS`) | La sesión recuerda los cursores que ha analizado varias veces; el siguiente análisis los encuentra directamente | Bajo ("softer soft parse") |
| **Sin análisis** | La aplicación mantiene el cursor abierto y solo lo ejecuta (sentencias preparadas reutilizadas, caché de sentencias del controlador, PL/SQL estático) | Mínimo |

| Estadística (`V$SYSSTAT`) | Significado |
| --- | --- |
| `parse count (total)`, `parse count (hard)` | Análisis totales y duros |
| `session cursor cache hits` | Aciertos de la caché de cursores de sesión |
| `parse time cpu`, `hard parse elapsed time` (modelo de tiempo) | Coste del análisis |

### 3.3. Protección: *mutex*, bloqueos y *pins*

| Mecanismo | Uso | Esperas |
| --- | --- | --- |
| ***Mutex*** de la tabla *hash* y de cada objeto | Proteger la búsqueda y el acceso concurrente | **`library cache: mutex X`** (contención en un objeto o *bucket*), **`cursor: mutex S/X`** |
| ***Pin*** de cursor (mediante *mutex*) | Mantener un cursor en uso mientras se ejecuta | **`cursor: pin S`** (muchas sesiones ejecutando el mismo cursor intensamente), **`cursor: pin S wait on X`** (una sesión está **construyendo** el cursor —análisis duro— y las demás esperan) |
| **Bloqueo de la *library cache*** (*KGL lock*) | Mantener una referencia a un objeto (y detectar cambios) | **`library cache lock`**: por ejemplo, DDL sobre un objeto en uso, compilaciones |
| ***Pin* de la *library cache*** (*KGL pin*) | Impedir que un objeto se modifique mientras se ejecuta | **`library cache pin`**: recompilar un paquete que otras sesiones están ejecutando |

Un patrón clásico: `ALTER PACKAGE ... COMPILE` (o un despliegue) sobre un paquete muy usado en producción queda esperando `library cache pin` y, a su vez, todas las sesiones nuevas que quieren ejecutarlo esperan `library cache lock` detrás de él.

### 3.4. Invalidaciones

| Origen | Efecto |
| --- | --- |
| DDL sobre un objeto (tabla, índice, vista) | Los cursores dependientes se **invalidan**: el siguiente uso provoca un análisis duro |
| Recopilación de estadísticas | Invalidación (escalonada con `AUTO_INVALIDATE`, [S25D4](S25D4_ESTADISTICAS_ORACLE.md), sección 4.2) |
| Concesión o revocación de privilegios | Invalidación de cursores que dependen de ellos |
| `V$SQL.INVALIDATIONS`, `LOADS` | Recuento por cursor |
| Riesgo | Tormentas de análisis duros (`cursor: pin S wait on X` masivo) tras un DDL en horas punta |

### 3.5. Por qué no se comparten los cursores

| Motivo (columnas de `V$SQL_SHARED_CURSOR`) | Situación |
| --- | --- |
| Texto distinto (literales) | Cada valor es un **padre** distinto: inundación de la *library cache* |
| `BIND_MISMATCH`, `BIND_LENGTH_UPGRADEABLE` | Variables de enlace de tipos o longitudes distintos (controladores que envían longitudes variables) |
| `OPTIMIZER_MISMATCH` | Parámetros del optimizador distintos entre sesiones |
| `AUTH_CHECK_MISMATCH`, `TRANSLATION_MISMATCH` | Mismo texto, distintos esquemas u objetos (sin cualificar) |
| `LANGUAGE_MISMATCH` | NLS distintos |
| `USE_FEEDBACK_STATS`, `BIND_EQUIV_FAILURE` | Mecanismos adaptativos (retroalimentación, cursores adaptativos por valores de enlace) |
| `ROLL_INVALID_MISMATCH` | Invalidación escalonada |
| Consecuencia | Cientos o miles de **hijos** por padre: búsquedas largas bajo *mutex*, memoria, `cursor: mutex S` |

### 3.6. *Row cache* y *result cache*

| Caché | Detalle | Esperas / problemas |
| --- | --- | --- |
| ***Row cache*** (*dictionary cache*) | Filas del diccionario por tipo (`dc_objects`, `dc_users`, `dc_sequences`, `dc_histogram_defs`...) | **`row cache lock`** (DDL frecuente, secuencias sin caché, creación masiva de usuarios), `row cache mutex` |
| ***Result cache*** del servidor | Resultados de consultas (`/*+ RESULT_CACHE */`, `RESULT_CACHE_MODE`) y de funciones PL/SQL | `latch: Result Cache: RC Latch` con mucha concurrencia o invalidaciones frecuentes (cualquier DML en las tablas implicadas invalida los resultados); usar solo para datos casi estáticos |

---

## 4. Funcionamiento interno

### 4.1. Un análisis duro paso a paso

```text
Sesión ejecuta "SELECT ... WHERE id = :b1"
 1. Calcular el hash del texto → bucket de la library cache (mutex)
 2. ¿Existe el padre? No → crearlo (KGL handle + heap 0)
 3. Pin X del nuevo cursor (otras sesiones con el mismo texto esperarán "cursor: pin S wait on X")
 4. Análisis sintáctico y semántico: consultas a la row cache (objetos, columnas, privilegios)
 5. Optimización: estadísticas, histogramas, generación de planes, elección
 6. Generar el plan ejecutable en un heap del cursor hijo (memoria de la shared pool)
 7. Registrar dependencias (para invalidaciones)
 8. Liberar el pin X; las sesiones en espera usan el cursor (análisis blando)
```

### 4.2. Inundación por literales

```text
Una aplicación genera "SELECT * FROM pedidos WHERE id = 81233", "... = 81234", ...
 → un padre por valor, cada uno con su análisis duro y su plan
 → parse count (hard) ≈ ejecuciones; CPU alta en análisis; latch: shared pool y library cache: mutex X
 → la shared pool se llena de cursores de un solo uso → crecimientos inmediatos (MMAN) a costa de la caché
 → fragmentación → ORA-04031
Corrección: variables de enlace en la aplicación; CURSOR_SHARING = FORCE como paliativo temporal
```

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de la *shared pool*

| Síntoma | Comprobación | Acción |
| --- | --- | --- |
| Muchos análisis duros | `parse count (hard)` por segundo; SQL con el mismo `FORCE_MATCHING_SIGNATURE` y distintos `SQL_ID` | Variables de enlace |
| Muchos hijos por cursor | `V$SQLAREA.VERSION_COUNT`; `V$SQL_SHARED_CURSOR` | Corregir la causa (tipos de enlace, entornos) |
| `cursor: pin S wait on X` masivo | Tras invalidaciones o con análisis duros concurrentes del mismo SQL | Evitar DDL en horas punta; estabilizar |
| `library cache pin`/`lock` | Recompilaciones o DDL con el objeto en uso | Despliegues en ventanas, *Edition-Based Redefinition* |
| `cursor: pin S` | Ejecución extremadamente frecuente del mismo cursor | Reducir llamadas (lotes, caché en la aplicación) |
| `ORA-04031` | Nombre de la asignación, subpool, memoria libre por subpool, reserva | Según la causa: literales, tamaño, reserva, parches |
| `row cache lock` | Tipo de caché (`dc_sequences`...) | `CACHE` en secuencias, menos DDL |

### 5.2. *Shared pool* de Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Planes | Compartidos entre sesiones (*library cache*) | Privados por sesión (sentencias preparadas, planes genéricos) ([S27D1](S27D1_ARQUITECTURA_INTERNA.md)) |
| Coste de análisis por sesión | Bajo si se comparte | Cada sesión analiza y planifica |
| Diccionario | *Row cache* compartida | `catcache`/`relcache` por proceso ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md)) |
| Riesgos | `ORA-04031`, *mutex*, inundación por literales | Memoria por conexión, planes genéricos inadecuados |
| Caché de resultados | *Result cache* | No nativa |

---

## 6. Ejemplos ilustrativos

### 6.1. Reparto de la *shared pool*

```sql
SELECT name, ROUND(bytes / 1024 / 1024) AS mb
FROM   v$sgastat WHERE pool = 'shared pool' ORDER BY bytes DESC FETCH FIRST 12 ROWS ONLY;
```

```text
NAME                               MB
-------------------------- ----------
free memory                      2104
SQLA                             6120     ← planes de cursores
KGLH0                            3022     ← heap 0 de objetos de la library cache
KGLHD                             812     ← handles
row cache                         410
PLMCD                             602     ← código PL/SQL
ASH buffers                       256
...
```

### 6.2. Análisis por segundo

```sql
SELECT metric_name, ROUND(value, 1) AS valor
FROM   v$sysmetric
WHERE  group_id = 2 AND metric_name IN ('Hard Parse Count Per Sec', 'Total Parse Count Per Sec', 'Executions Per Sec');
```

### 6.3. SQL que solo difiere en literales

```sql
SELECT force_matching_signature, COUNT(*) AS sql_distintos, MIN(sql_text) AS ejemplo
FROM   v$sql
WHERE  force_matching_signature > 0
GROUP  BY force_matching_signature
HAVING COUNT(*) > 50
ORDER  BY 2 DESC FETCH FIRST 10 ROWS ONLY;
```

### 6.4. Cursores con muchos hijos y el motivo

```sql
SELECT sql_id, version_count, executions, SUBSTR(sql_text, 1, 60) AS texto
FROM   v$sqlarea WHERE version_count > 50 ORDER BY version_count DESC;

SELECT * FROM v$sql_shared_cursor WHERE sql_id = '8w3k2t9q1xvzn' AND ROWNUM <= 5;
-- Columnas con 'Y' indican el motivo de cada hijo nuevo
```

### 6.5. Área reservada

```sql
SELECT free_space, request_misses, request_failures, last_failure_size FROM v$shared_pool_reserved;
```

### 6.6. Fijar un paquete muy usado

```sql
EXEC SYS.DBMS_SHARED_POOL.KEEP('APP_OWNER.PKG_PEDIDOS', 'P');
SELECT owner, name, type, kept FROM v$db_object_cache WHERE kept = 'YES' AND owner = 'APP_OWNER';
```

(Útil para objetos grandes muy usados que, si se expulsan, provocan recargas costosas; con la *shared pool* bien dimensionada rara vez es necesario.)

---

## 7. Enfoque profesional DBA

- **Entender el gestor de *heaps*** (trozos, LRU de recreables, subpools, reserva) para leer correctamente `ORA-04031`.
- **Conocer la *library cache*** (padres, hijos, *handles*, *heaps*) y medir el análisis (duro, blando, caché de sesión).
- **Combatir los literales** y las causas de múltiples hijos con datos (`FORCE_MATCHING_SIGNATURE`, `V$SQL_SHARED_CURSOR`).
- **Interpretar las esperas** de *mutex*, bloqueos y *pins* de la *library cache* y de la *row cache*.
- **Gestionar los despliegues** y DDL para evitar invalidaciones y esperas en horas punta.
- **Usar la *result cache*** solo con datos casi estáticos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `CURSOR_SHARING = FORCE` permanente | Planes subóptimos por compartir con valores distintos | Paliativo temporal |
| `ALTER SYSTEM FLUSH SHARED_POOL` en producción | Tormenta de análisis duros | Solo en casos excepcionales |
| Consultar `X$KSMSP` | Bloqueo prolongado de la *shared pool* | Nunca en producción |
| `SESSION_CACHED_CURSORS` bajo con aplicaciones que reanalizan | Análisis blandos costosos | Aumentarlo |
| Despliegues con sesiones activas sobre los paquetes | `library cache pin` y bloqueos en cadena | Ventanas o EBR |
| *Result cache* en tablas muy modificadas | Contención e invalidaciones | Evitarla |
| Secuencias `NOCACHE` muy usadas | `row cache lock` (`dc_sequences`) | `CACHE` |

---

## 9. Resumen conceptual

- La *shared pool* es un *heap* gestionado por **KGH** en **trozos** (libres, recreables, liberables, permanentes), dividido en **subpools** y **duraciones**, con una **LRU** de recreables y un **área reservada** para asignaciones grandes; `ORA-04031` aparece cuando ni las listas, ni la LRU, ni la reserva, ni MMAN encuentran memoria contigua en el subpool.
- La ***library cache*** organiza **cursores padre** (por texto, `SQL_ID`) con **hijos** (versiones ejecutables), *handles* y *heaps*, protegidos por ***mutex***, **bloqueos** y ***pins***.
- El **análisis duro** optimiza y crea cursores; el **blando** reutiliza; la **caché de cursores de sesión** y mantener cursores abiertos reducen aún más el coste.
- Los **literales** y las incompatibilidades de entorno (`V$SQL_SHARED_CURSOR`) multiplican padres e hijos; los **DDL** y las estadísticas **invalidan** cursores.
- La ***row cache*** guarda el diccionario y la ***result cache*** los resultados; cada una tiene sus esperas características.

---

## Referencias y documentación oficial

- [Oracle Database 19c — Concepts: Shared Pool](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning the Shared Pool and the Large Pool](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-shared-pool-and-large-pool.html)
- [Oracle Database 19c — SQL Tuning Guide: SQL Processing (análisis duro y blando)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/sql-processing.html)
- [Oracle Database 19c — Database Performance Tuning Guide: Tuning the Result Cache](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-result-cache.html)
- [Oracle Database 19c — Reference: `V$SGASTAT`, `V$SQL_SHARED_CURSOR`, `V$SHARED_POOL_RESERVED`, `V$LIBRARYCACHE`, `V$ROWCACHE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_SHARED_POOL](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SHARED_POOL.html)

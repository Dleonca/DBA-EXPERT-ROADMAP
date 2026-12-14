# Planes de ejecución en Oracle: lectura avanzada y gestión

> **Etapa III — Rendimiento e internals. Mes 8 — Internals y rendimiento de Oracle.**
> **Alcance de este documento:** el plan como árbol, los métodos de acceso y de unión, `EXPLAIN PLAN` frente a `DBMS_XPLAN.DISPLAY_CURSOR`, los formatos básicos (`ALLSTATS LAST`, `+PEEKED_BINDS`, `+OUTLINE`, `+ADAPTIVE`), la anatomía de un plan (`Starts`, `E-Rows`, `A-Rows`, `access`/`filter`, `Note`) y el método de lectura con estadísticas reales se estudiaron en [S13D3](S13D3_PLANES_EJECUCION.md); la estabilidad de planes en su visión general, en [S13D1](S13D1_SQL_TUNING_BASICO.md) (sección 3.4); las transformaciones y el *outline*, en [S32D3](S32D3_CBO.md). Este documento trata la **lectura avanzada** y la **gestión** de planes: el **orden de ejecución** real y sus excepciones (subconsultas escalares, `FILTER`, uniones en bucle); los planes **paralelos** (coordinador, servidores, colas de tabla, métodos de distribución, filtros Bloom); los planes con **particiones**; los planes **adaptativos** completos; el **valor *hash*** del plan y su comparación (`DBMS_XPLAN.COMPARE_PLANS`); **SQL Monitor** como plan en tiempo real; y la **gestión de planes**: **SQL Plan Management** (captura, evolución, aceptación, planes fijos), **perfiles SQL**, **parches SQL**, *outlines* almacenados (obsoletos) y un **procedimiento de respuesta** ante regresiones. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Leer un plan sencillo es fácil; los planes reales de producción no lo son: decenas de operaciones, subconsultas escalares, vistas, paralelismo, particiones, partes adaptativas inactivas. Y cuando un plan cambia a peor de un día para otro, hace falta un procedimiento para **devolver el plan bueno** rápidamente y, después, entender por qué cambió.

Oracle proporciona dos familias de herramientas:

- de **observación**: `DBMS_XPLAN` con sus formatos, SQL Monitor, AWR, `COMPARE_PLANS`;
- de **control**: SQL Plan Management (líneas base), perfiles SQL, parches SQL e indicaciones.

---

## 2. Fundamentos y conceptos

### 2.1. Orden de ejecución

| Regla | Detalle |
| --- | --- |
| General | Una operación se ejecuta cuando su padre le pide filas; las hojas más profundas, empezando por la **primera hija**, producen las primeras filas |
| Uniones | En `NESTED LOOPS`, la primera hija (tabla **conductora**) se lee una vez y la segunda se ejecuta **por cada fila** (`Starts`); en `HASH JOIN`, la primera hija construye la tabla *hash* y la segunda se recorre (sonda) |
| **Excepción: subconsultas escalares** | Una subconsulta en la lista `SELECT` aparece **encima** (antes) de la operación principal en el plan, pero se ejecuta **por cada fila** del resultado (con caché de resultados escalares) |
| **Excepción: `FILTER`** | Con subconsultas no desanidadas: la primera hija produce filas y las demás se ejecutan por fila como comprobaciones |
| Uniones en bucle por lotes | `NESTED LOOPS` con `TABLE ACCESS BY INDEX ROWID BATCHED` y doble nivel de bucles (12c+): el acceso a la tabla se agrupa por lotes de `ROWID` |
| Herramienta | `Starts` en `ALLSTATS LAST` confirma cuántas veces se ejecutó cada operación |

### 2.2. Valor *hash* del plan

| Elemento | Detalle |
| --- | --- |
| **`PLAN_HASH_VALUE`** | Identificador calculado sobre la **forma** del plan (operaciones, objetos, orden); no incluye predicados ni costes |
| Uso | Detectar cambios de plan en el tiempo (`V$SQL`, `DBA_HIST_SQLSTAT`) ([S23D3](S23D3_AWR.md), ejemplo 6.4) |
| Limitación | Dos planes con el mismo valor pueden diferir en predicados; usar `FULL_PLAN_HASH_VALUE` (12c+) para comparar más finamente |
| `DBMS_XPLAN.COMPARE_PLANS` (19c) | Informe de diferencias entre planes de varias fuentes (cursor, AWR, líneas base, conjuntos de ajuste) |

### 2.3. Planes paralelos

```text
| Id | Operation                     | Name     |    TQ  |IN-OUT| PQ Distrib |
|  0 | SELECT STATEMENT              |          |        |      |            |
|  1 |  PX COORDINATOR               |          |        |      |            |
|  2 |   PX SEND QC (RANDOM)         | :TQ10002 |  Q1,02 | P->S | QC (RAND)  |
|  3 |    HASH JOIN                  |          |  Q1,02 | PCWP |            |
|  4 |     PX RECEIVE                |          |  Q1,02 | PCWP |            |
|  5 |      PX SEND HASH             | :TQ10000 |  Q1,00 | P->P | HASH       |
|  6 |       PX BLOCK ITERATOR       |          |  Q1,00 | PCWC |            |
|  7 |        TABLE ACCESS FULL      | CLIENTES |  Q1,00 | PCWP |            |
|  8 |     PX RECEIVE                |          |  Q1,02 | PCWP |            |
|  9 |      PX SEND HASH             | :TQ10001 |  Q1,01 | P->P | HASH       |
| 10 |       PX BLOCK ITERATOR       |          |  Q1,01 | PCWC |            |
| 11 |        TABLE ACCESS FULL      | PEDIDOS  |  Q1,01 | PCWP |            |
```

| Elemento | Significado |
| --- | --- |
| `PX COORDINATOR` | El coordinador (la sesión del usuario) recibe los resultados |
| `TQ` (*table queue*) | Canal entre conjuntos de servidores paralelos (`Q1,00`...) |
| `IN-OUT` | `P->P` (de paralelo a paralelo: redistribución), `P->S` (al coordinador), `PCWP`/`PCWC` (en el mismo conjunto) |
| `PQ Distrib` | Método de redistribución: **`HASH`** (por la clave de unión), **`BROADCAST`** (una tabla pequeña a todos), `PARTITION`, `RANDOM`, `HYBRID HASH` (adaptativo, 12c+) |
| `PX BLOCK ITERATOR` | Reparto del recorrido por rangos de bloques |
| Filtros Bloom (`:BF0000`, `JOIN FILTER CREATE/USE`) | Filtro probabilístico creado con una entrada de la unión para descartar filas antes de redistribuir |
| Grado | `Degree of Parallelism is N because of ...` en la sección `Note` |
| Diagnóstico | `+PARALLEL`, SQL Monitor (actividad por servidor), `V$PQ_TQSTAT` (filas por servidor tras la ejecución: sesgo de distribución) |

### 2.4. Planes con particiones

| Elemento | Significado |
| --- | --- |
| `PARTITION RANGE SINGLE / ITERATOR / ALL / INLIST` | Una partición, un rango de particiones, todas, una lista |
| `Pstart` / `Pstop` | Particiones accedidas: números concretos (poda en el análisis) o **`KEY`** (poda en ejecución, por enlaces o subconsultas) |
| `PARTITION RANGE SUBQUERY` / `JOIN FILTER` | Poda dinámica mediante subconsulta o filtro Bloom de la otra tabla de la unión |
| `PARTITION HASH ALL` + `PX PARTITION` | Uniones por particiones (*partition-wise joins*) completas o parciales |
| Señal de alarma | `PARTITION ... ALL` cuando se esperaba poda: función sobre la clave, tipo de datos distinto |

### 2.5. Planes adaptativos completos

| Formato | Contenido |
| --- | --- |
| `TYPICAL` (por defecto) | Solo el plan **final** (las líneas inactivas no aparecen) |
| **`+ADAPTIVE`** | El plan **completo** con las líneas inactivas marcadas con `-` y el `STATISTICS COLLECTOR` ([S32D3](S32D3_CBO.md), sección 4.2) |
| `V$SQL.IS_RESOLVED_ADAPTIVE_PLAN` | `Y` si el plan adaptativo ya se resolvió |

---

## 3. Arquitectura y componentes

### 3.1. SQL Monitor

| Aspecto | Detalle |
| --- | --- |
| Qué es | Supervisión **en tiempo real** de sentencias largas (más de 5 s de CPU o E/S) o paralelas, o con la indicación `MONITOR` |
| Información | Plan con actividad **por línea** (filas, ejecuciones, memoria, temporal, E/S), esperas por línea (ASH), progreso, valores de enlace, paralelismo por servidor |
| Acceso | `DBMS_SQL_MONITOR.REPORT_SQL_MONITOR(sql_id => ..., type => 'TEXT'/'HTML'/'ACTIVE')`, Enterprise Manager; vistas `V$SQL_MONITOR`, `V$SQL_PLAN_MONITOR` |
| Ventaja sobre `ALLSTATS LAST` | No requiere `GATHER_PLAN_STATISTICS`; funciona **mientras** la sentencia se ejecuta |
| Licencia | **Tuning Pack** (con Diagnostics Pack) ([S23D2](S23D2_VISTAS_DINAMICAS.md), sección 3.3) |

### 3.2. Mecanismos de control de planes

| Mecanismo | Qué hace | Ventajas | Inconvenientes | Licencia |
| --- | --- | --- | --- | --- |
| **SQL Plan Management** (líneas base) | Solo permite usar planes **aceptados** para una sentencia; los planes nuevos se registran como no aceptados hasta que se **verifica** que no son peores | Estabilidad con capacidad de evolución; resistente a cambios de estadísticas y versiones | Requiere gestión (evolución) | Incluido en EE (la evolución automática con el asesor de SQL usa el Tuning Pack en algunos modos; confirmar) |
| **Perfil SQL** (*SQL profile*) | Información auxiliar de estimación (factores de corrección) generada por el **SQL Tuning Advisor** | Corrige estimaciones sin fijar el plan | Puede quedarse obsoleto | **Tuning Pack** |
| **Parche SQL** (*SQL patch*, `DBMS_SQLDIAG.CREATE_SQL_PATCH`) | Añade **indicaciones** a una sentencia sin cambiar el código | Inmediato, preciso | Indicaciones fijas | Incluido |
| Indicaciones en el código | Directamente en la sentencia | Explícito | Requiere cambiar la aplicación | Incluido |
| *Stored outlines* | Mecanismo antiguo | — | **Desaconsejados**: migrar a líneas base | — |

### 3.3. Ciclo de vida de SQL Plan Management

| Fase | Detalle |
| --- | --- |
| **Captura** | Automática (`OPTIMIZER_CAPTURE_SQL_PLAN_BASELINES = TRUE`: sentencias repetidas) o manual desde el cursor en memoria, AWR o un conjunto de ajuste (`DBMS_SPM.LOAD_PLANS_FROM_CURSOR_CACHE`, `LOAD_PLANS_FROM_AWR`, `LOAD_PLANS_FROM_SQLSET`) |
| **Uso** | `OPTIMIZER_USE_SQL_PLAN_BASELINES = TRUE` (por defecto): el optimizador calcula su plan; si no está aceptado en la línea base, usa el **mejor plan aceptado** y registra el nuevo como **no aceptado** |
| **Evolución** | Verificar los planes no aceptados ejecutándolos y comparando su rendimiento (`DBMS_SPM.CREATE_EVOLVE_TASK`/`EXECUTE_EVOLVE_TASK`, o la tarea automática `SYS_AUTO_SPM_EVOLVE_TASK`); los mejores se **aceptan** |
| **Fijación** | Atributo `FIXED = YES`: los planes fijos tienen prioridad y no se evolucionan otros |
| Estados | `ENABLED`, `ACCEPTED`, `FIXED`, `REPRODUCED` (si el plan aún puede reproducirse) |
| Vista | `DBA_SQL_PLAN_BASELINES` (por `SQL_HANDLE` y `PLAN_NAME`) |
| En el plan | `Note: SQL plan baseline "SQL_PLAN_xxx" used for this statement` |
| SPM automático (versiones recientes) | En plataformas autónomas y versiones recientes, SPM puede capturar y aceptar automáticamente para corregir regresiones; confirmar disponibilidad en la versión |

---

## 4. Funcionamiento interno

### 4.1. Procedimiento ante una regresión de plan

| Paso | Acción | Herramienta |
| --- | --- | --- |
| 1. Confirmar | ¿La sentencia empeoró por cambio de plan? | `DBA_HIST_SQLSTAT` por `PLAN_HASH_VALUE` ([S23D3](S23D3_AWR.md)), `V$SQL` |
| 2. Identificar el plan bueno | ¿Está en memoria (otro hijo) o en AWR? | `V$SQL`, `DBA_HIST_SQL_PLAN` |
| 3. **Restaurar** | Cargar el plan bueno como línea base aceptada (y fija si se quiere asegurar) | `DBMS_SPM.LOAD_PLANS_FROM_CURSOR_CACHE` / `LOAD_PLANS_FROM_AWR` (licencia de Diagnostics Pack para AWR) |
| 4. Verificar | La sentencia usa la línea base (`Note`) y el rendimiento vuelve | `DBMS_XPLAN.DISPLAY_CURSOR` |
| 5. **Causa** | ¿Estadísticas nuevas? ¿Valor espiado? ¿Cambio de parámetros o versión? ¿Datos? | [S25D4](S25D4_ESTADISTICAS_ORACLE.md), [S32D4](S32D4_CURSOR_SHARING.md) |
| 6. Corregir de fondo | Estadísticas, histogramas, índice, reescritura | — |
| 7. Revisar la línea base | Mantenerla, dejar que evolucione o eliminarla | `DBMS_SPM` |

Restaurar primero (minutos) y diagnosticar después: la línea base actúa como red de seguridad sin cambiar la aplicación.

### 4.2. Cómo aplica el optimizador una línea base

```text
1. Optimizar la sentencia normalmente → plan P (hash X)
2. ¿Existe línea base para la sentencia (por su firma normalizada)?
     no  → usar P
     sí  → ¿P está aceptado? → sí: usar P
                              no: añadir P como no aceptado; reproducir el mejor plan aceptado con su outline → usarlo
3. Si ningún plan aceptado puede reproducirse (por ejemplo, se eliminó un índice) → usar P (y marcar REPRODUCED = NO)
```

---

## 5. Conceptos técnicos importantes

### 5.1. Lectura de planes complejos: método

| Paso | Detalle |
| --- | --- |
| 1 | Obtener el plan **real** con `ALLSTATS LAST` (o SQL Monitor) y `+PEEKED_BINDS +ALIAS +PARALLEL` |
| 2 | Leer la sección `Note` (línea base, perfil, parche, estadísticas dinámicas, adaptativo, paralelismo) |
| 3 | Localizar el tiempo: `A-Time` acumulado; buscar la operación donde el tiempo **salta** |
| 4 | Comparar `E-Rows × Starts` con `A-Rows`: el primer gran error de estimación desde las hojas suele ser la causa |
| 5 | Revisar `Starts` anómalos (operaciones ejecutadas millones de veces) |
| 6 | Revisar `filter` en operaciones de índice y `PARTITION ... ALL` |
| 7 | En paralelo: sesgo de distribución (`V$PQ_TQSTAT`), `BROADCAST` de tablas grandes |
| 8 | Memoria y temporal (`Used-Mem`, `Used-Tmp`) ([S31D5](S31D5_PGA.md)) |

### 5.2. Gestión de planes: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Fijar planes sin cambiar el código | Líneas base, parches SQL, perfiles | No en el núcleo (`pg_hint_plan` con tabla de indicaciones) |
| Historial de planes | AWR (licencia) | Extensiones (`pg_store_plans`), `auto_explain` |
| Plan en tiempo real | SQL Monitor (licencia) | `EXPLAIN ANALYZE` al terminar; extensiones para planes en curso |
| Comparación de planes | `COMPARE_PLANS` | Manual |
| Evolución verificada | SPM | No |

---

## 6. Ejemplos ilustrativos

### 6.1. Plan real completo con detalle

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('8w3k2t9q1xvzn', NULL,
                    'ALLSTATS LAST +PEEKED_BINDS +ALIAS +PARALLEL +ADAPTIVE +NOTE'));
```

### 6.2. Subconsulta escalar ejecutada por fila

```text
| Id | Operation                       | Name         | Starts | E-Rows | A-Rows |
|  0 | SELECT STATEMENT                |              |      1 |        |  51203 |
|  1 |  TABLE ACCESS BY INDEX ROWID    | CLIENTES     |  48211 |      1 |  48211 |   ← subconsulta escalar
|* 2 |   INDEX UNIQUE SCAN             | CLIENTES_PK  |  48211 |      1 |  48211 |
|  3 |  TABLE ACCESS FULL              | PEDIDOS      |      1 |  51203 |  51203 |   ← operación principal
```

`Starts = 48211` (menor que las 51 203 filas gracias a la caché de subconsultas escalares): convertirla en una unión puede reducir el trabajo.

### 6.3. Comparar dos planes (19c)

```sql
VARIABLE informe CLOB
EXEC :informe := DBMS_XPLAN.COMPARE_PLANS(
       reference_plan => CURSOR_CACHE_OBJECT('8w3k2t9q1xvzn', 0),
       compare_plan_list => PLAN_OBJECT_LIST(AWR_OBJECT('8w3k2t9q1xvzn', NULL, NULL, 2948576120)),
       type => 'TEXT', level => 'TYPICAL');
PRINT informe
```

### 6.4. Restaurar el plan bueno con una línea base

```sql
DECLARE
  n PLS_INTEGER;
BEGIN
  n := DBMS_SPM.LOAD_PLANS_FROM_CURSOR_CACHE(
         sql_id => '8w3k2t9q1xvzn', plan_hash_value => 2948576120, fixed => 'YES', enabled => 'YES');
  DBMS_OUTPUT.PUT_LINE('Planes cargados: ' || n);
END;
/
SELECT sql_handle, plan_name, enabled, accepted, fixed, reproduced, origin
FROM   dba_sql_plan_baselines WHERE signature = (SELECT exact_matching_signature FROM v$sql WHERE sql_id = '8w3k2t9q1xvzn' AND ROWNUM = 1);
```

### 6.5. Parche SQL con una indicación

```sql
DECLARE
  v VARCHAR2(128);
BEGIN
  v := DBMS_SQLDIAG.CREATE_SQL_PATCH(
         sql_id    => '8w3k2t9q1xvzn',
         hint_text => 'INDEX(@"SEL$1" "P"@"SEL$1" "PEDIDOS_FECHA_IX")',
         name      => 'PATCH_PEDIDOS_FECHA');
END;
/
-- En el plan: Note - SQL patch "PATCH_PEDIDOS_FECHA" used for this statement
```

### 6.6. Evolución de los planes no aceptados

```sql
DECLARE
  t VARCHAR2(128); e VARCHAR2(128);
BEGIN
  t := DBMS_SPM.CREATE_EVOLVE_TASK(sql_handle => 'SQL_8a2f1c04e5d3b711');
  e := DBMS_SPM.EXECUTE_EVOLVE_TASK(task_name => t);
  DBMS_OUTPUT.PUT_LINE(DBMS_SPM.REPORT_EVOLVE_TASK(task_name => t));
END;
/
```

### 6.7. SQL Monitor de una sentencia en curso (Tuning Pack)

```sql
SET LONG 1000000 LONGCHUNKSIZE 1000000 LINESIZE 250 PAGESIZE 0
SELECT DBMS_SQL_MONITOR.REPORT_SQL_MONITOR(sql_id => '8w3k2t9q1xvzn', type => 'TEXT') FROM dual;
```

---

## 7. Enfoque profesional DBA

- **Leer planes complejos** con método: plan real, `Note`, dónde salta el tiempo, primer error de estimación, `Starts` anómalos, poda, paralelismo, memoria.
- **Conocer las excepciones** al orden de ejecución (subconsultas escalares, `FILTER`, bucles por lotes).
- **Interpretar planes paralelos** (colas de tabla, distribución, filtros Bloom) y con particiones (`Pstart`/`Pstop`, `KEY`).
- **Detectar cambios de plan** por su valor *hash* y compararlos (`COMPARE_PLANS`).
- **Usar SQL Plan Management** como red de seguridad: restaurar el plan bueno rápido, diagnosticar después, evolucionar con control.
- **Elegir el mecanismo** (línea base, parche, perfil, indicación) según el caso y la licencia.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Líneas base fijas sin revisión | Planes obsoletos cuando cambian los datos | Revisión periódica, evolución |
| Captura automática de líneas base de todo | Gestión masiva | Capturar las sentencias críticas |
| Perfiles SQL sin Tuning Pack | Incumplimiento de licencia | Comprobar |
| Parches con alias incorrectos | Indicación ignorada | `+HINT_REPORT` |
| Interpretar `E-Rows` sin `Starts` | Conclusiones erróneas | `E-Rows × Starts` |
| SQL Monitor sin licencia | Incumplimiento | `ALLSTATS LAST` con `GATHER_PLAN_STATISTICS` |
| *Stored outlines* heredados | Mecanismo obsoleto | Migrar a líneas base (`DBMS_SPM.MIGRATE_STORED_OUTLINE`) |

---

## 9. Resumen conceptual

- El orden de ejecución sigue el árbol desde la primera hija más profunda, con **excepciones** (subconsultas escalares por fila, `FILTER`, bucles por lotes) que `Starts` permite confirmar.
- El **`PLAN_HASH_VALUE`** identifica la forma del plan y permite detectar cambios; **`COMPARE_PLANS`** detalla las diferencias.
- Los planes **paralelos** muestran coordinador, colas de tabla, métodos de distribución y filtros Bloom; los de **particiones**, el tipo de poda (`Pstart`/`Pstop`, `KEY`); `+ADAPTIVE` muestra los planes adaptativos completos.
- **SQL Monitor** (Tuning Pack) muestra la actividad por línea en tiempo real.
- Los planes se controlan con **SQL Plan Management** (captura, uso de planes aceptados, evolución verificada, fijación), **parches SQL** (indicaciones sin tocar el código) y **perfiles SQL** (Tuning Pack).
- Ante una regresión: **restaurar** el plan bueno con una línea base, verificar, y después **corregir la causa**.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Generating and Displaying Execution Plans; Reading Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing SQL Plan Baselines](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-sql-plan-baselines.html)
- [Oracle Database 19c — SQL Tuning Guide: Monitoring Database Operations (SQL Monitor)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/monitoring-database-operations.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_XPLAN, DBMS_SPM, DBMS_SQLDIAG, DBMS_SQL_MONITOR](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database 19c — VLDB and Partitioning Guide: Parallel Execution; Partition Pruning](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 19c — Database Licensing Information User Manual (Tuning Pack)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

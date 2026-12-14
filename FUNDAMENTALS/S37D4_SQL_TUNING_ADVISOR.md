# SQL Tuning Advisor

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** el SQL Tuning Advisor y el SQL Access Advisor se mencionaron como herramientas del Tuning Pack en [S13D1](S13D1_SQL_TUNING_BASICO.md) (sección 3.2); ADDM y sus recomendaciones de ajuste de sentencias, en [S23D3](S23D3_AWR.md); los mecanismos de control de planes (líneas base, perfiles, parches) y el procedimiento ante regresiones, en [S32D5](S32D5_EXECUTION_PLANS.md); el CBO y sus estimaciones, en [S37D1](S37D1_ORACLE_CBO.md); `DBMS_XPLAN`, en [S37D3](S37D3_DBMS_XPLAN.md). Este documento estudia el **SQL Tuning Advisor** (STA) en profundidad: su motor, el **optimizador de ajuste automático** (*Automatic Tuning Optimizer*), y la diferencia con el modo normal; los **análisis** que realiza (estadísticas, **perfilado SQL**, rutas de acceso, estructura de la sentencia, **planes alternativos**); los **orígenes** de las sentencias (texto, caché de cursores, AWR, **conjuntos de ajuste** SQL); la **API** `DBMS_SQLTUNE` (crear, ejecutar, informar, aceptar, generar scripts) y las vistas del asesor; la **tarea automática** de ajuste en las ventanas de mantenimiento y su configuración; la **interpretación crítica** de sus recomendaciones; y las **licencias**. Los perfiles SQL que genera se estudian en [S37D5](S37D5_SQL_PROFILES.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Cuando una sentencia rinde mal, el DBA sigue un método:

- mira el plan y localiza el error de estimación;
- revisa las estadísticas y los índices;
- considera reescrituras;
- prueba alternativas.

El **SQL Tuning Advisor** automatiza buena parte de ese trabajo. Invoca al optimizador en un modo especial, con más tiempo y licencia para **experimentar**: ejecuta fragmentos de la consulta para comprobar estimaciones, prueba caminos alternativos y compara con planes históricos.

Sus recomendaciones pueden ser excelentes, como un perfil que corrige una cardinalidad o un índice que faltaba. También pueden ser irrelevantes o peligrosas, como un índice que ralentiza las escrituras o un perfil que fija un plan bueno solo para los datos de hoy. Este documento explica cómo funciona el asesor para usar sus resultados con criterio.

---

## 2. Fundamentos y conceptos

### 2.1. Optimizador normal frente a optimizador de ajuste automático

| Aspecto | Modo normal | **Modo de ajuste** (*Automatic Tuning Optimizer*) |
| --- | --- | --- |
| Tiempo | Fracciones de segundo | Minutos (límite configurable) |
| Datos | Estadísticas del diccionario | Estadísticas + **muestreo** y **ejecuciones parciales** para verificar estimaciones |
| Objetivo | Elegir un plan | Encontrar **por qué** el plan es malo y cómo corregirlo |
| Resultado | Un plan | **Hallazgos** y **recomendaciones** con beneficio estimado |
| Efecto | Ejecutar | Ninguno hasta que se **acepta** una recomendación |

### 2.2. Análisis

| Análisis | Qué hace | Recomendación típica |
| --- | --- | --- |
| **Estadísticas** | Detecta objetos sin estadísticas, obsoletas o incompletas | Recopilar estadísticas de la tabla o índice |
| **Perfilado SQL** | Verifica las estimaciones del optimizador (cardinalidades de tablas, uniones, predicados) ejecutando fragmentos de la consulta y recopila **factores de corrección**; también ajusta parámetros del optimizador para la sentencia (por ejemplo, `FIRST_ROWS`) | **Aceptar un perfil SQL** |
| **Rutas de acceso** | Evalúa si un índice nuevo mejoraría mucho la sentencia | Crear un índice (y ejecutar el SQL Access Advisor para valorar la carga completa) |
| **Estructura de la sentencia** | Detecta construcciones que impiden buenos planes: `UNION` en lugar de `UNION ALL`, `NOT IN` con `NULL`, conversiones de tipos sobre columnas indexadas, productos cartesianos | **Reescribir** la sentencia (no se aplica automáticamente) |
| **Planes alternativos** | Busca en la caché de cursores y en AWR planes **históricos** de la misma sentencia y compara su rendimiento | Crear una **línea base** con un plan alternativo |
| Paralelismo | Evalúa ejecución paralela | Perfil con paralelismo (beneficio frente al uso de recursos) |

### 2.3. Ámbito y límite de tiempo

| Parámetro | Detalle |
| --- | --- |
| `scope => 'LIMITED'` | Sin perfilado SQL: análisis rápido |
| `scope => 'COMPREHENSIVE'` (por defecto) | Todos los análisis, incluido el perfilado |
| `time_limit` | Segundos máximos de la tarea (por defecto, 30 minutos en tareas manuales; por sentencia en la automática) |
| *Test execute* | El asesor puede **ejecutar** la sentencia con el plan original y el propuesto para medir el beneficio real (parámetro `TEST_EXECUTE`); en sentencias DML, solo las consultas internas |

---

## 3. Arquitectura y componentes

### 3.1. Orígenes de las sentencias

| Origen | Uso |
| --- | --- |
| Texto SQL (con variables y sus valores) | Sentencias que no están en la caché |
| Caché de cursores (`sql_id`, opcionalmente `plan_hash_value`) | Sentencias actuales |
| AWR (rango de instantáneas) | Sentencias que ya no están en memoria (Diagnostics Pack) |
| **Conjunto de ajuste SQL** (STS) | Varias sentencias a la vez, con sus estadísticas, valores de enlace y entorno |

| Conjunto de ajuste SQL (*SQL Tuning Set*) | Detalle |
| --- | --- |
| Qué guarda | Texto, valores de enlace, entorno de análisis, estadísticas de ejecución y planes de un conjunto de sentencias |
| Carga | Desde la caché (`SELECT_CURSOR_CACHE`), AWR (`SELECT_WORKLOAD_REPOSITORY`), otro STS, o captura incremental durante un periodo (`CAPTURE_CURSOR_CACHE_SQLSET`) |
| Usos | Entrada del STA y del SQL Access Advisor; SQL Performance Analyzer; carga de líneas base; **transporte** entre bases (`CREATE_STGTAB_SQLSET`, `PACK_STGTAB_SQLSET`) |
| API | `DBMS_SQLTUNE` (o `DBMS_SQLSET` en 18c+) |

### 3.2. API `DBMS_SQLTUNE`

| Subprograma | Función |
| --- | --- |
| `CREATE_TUNING_TASK` | Crea la tarea (por texto, `sql_id`, AWR o STS), con ámbito, límite de tiempo, nombre y descripción |
| `SET_TUNING_TASK_PARAMETER` | Ajusta parámetros de la tarea (por ejemplo, `TEST_EXECUTE`) |
| `EXECUTE_TUNING_TASK` | Ejecuta el análisis |
| `INTERRUPT_TUNING_TASK`, `RESUME_TUNING_TASK`, `CANCEL_TUNING_TASK`, `RESET_TUNING_TASK`, `DROP_TUNING_TASK` | Control |
| `REPORT_TUNING_TASK` | Informe (`TEXT`, `HTML`, `XML`; nivel `BASIC`, `TYPICAL`, `ALL`; sección) |
| `SCRIPT_TUNING_TASK` | Genera un **script** con las acciones recomendadas (para revisarlo antes de ejecutar) |
| `ACCEPT_SQL_PROFILE` | Acepta el perfil recomendado (nombre, categoría, `force_match`) |
| `ACCEPT_ALL_SQL_PROFILES` | Acepta los perfiles de una tarea de varias sentencias |

| Vista | Contenido |
| --- | --- |
| `DBA_ADVISOR_TASKS`, `DBA_ADVISOR_LOG` | Tareas y su estado |
| `DBA_ADVISOR_FINDINGS`, `DBA_ADVISOR_RECOMMENDATIONS`, `DBA_ADVISOR_RATIONALE`, `DBA_ADVISOR_ACTIONS` | Hallazgos, recomendaciones, justificación y acciones |
| `DBA_SQLTUNE_STATISTICS`, `DBA_SQLTUNE_PLANS` | Estadísticas y planes evaluados |
| `V$ADVISOR_PROGRESS` | Progreso de tareas en ejecución |

### 3.3. Tarea automática de ajuste SQL

| Aspecto | Detalle |
| --- | --- |
| Nombre | `SYS_AUTO_SQL_TUNING_TASK` |
| Cuándo | En las **ventanas de mantenimiento** (tareas automáticas: `sql tuning advisor` en `DBA_AUTOTASK_CLIENT`) |
| Qué sentencias | Las de mayor impacto de AWR (semana anterior, día, hora...) con planes repetidos; excluye DML paralelo, sentencias recursivas, DDL y las ya ajustadas recientemente |
| Qué hace | Ejecuta el STA sobre cada una con un límite por sentencia; **prueba** los perfiles con *test execute* |
| Aceptación automática de perfiles | **Desactivada** por defecto (`ACCEPT_SQL_PROFILES = FALSE`); si se activa, acepta perfiles con beneficio verificado de al menos 3 veces |
| Configuración | `DBMS_AUTO_SQLTUNE.SET_AUTO_TUNING_TASK_PARAMETER` (12c+; en versiones anteriores, `DBMS_SQLTUNE.SET_TUNING_TASK_PARAMETER` sobre la tarea) |
| Informe | `DBMS_AUTO_SQLTUNE.REPORT_AUTO_TUNING_TASK` |
| Activación | `DBMS_AUTO_TASK_ADMIN.ENABLE/DISABLE(client_name => 'sql tuning advisor', ...)` |

### 3.4. Licencias

| Componente | Licencia |
| --- | --- |
| SQL Tuning Advisor, SQL Access Advisor, SQL Monitor, perfiles SQL | **Tuning Pack** (requiere **Diagnostics Pack**) |
| Uso de AWR como origen | Diagnostics Pack |
| Conjuntos de ajuste SQL | Según la guía de licencias actual, incluidos en Enterprise Edition para ciertos usos; confirmar en la versión |
| Control | `CONTROL_MANAGEMENT_PACK_ACCESS = 'DIAGNOSTIC+TUNING'` (o `DIAGNOSTIC`, `NONE`) |

---

## 4. Funcionamiento interno

### 4.1. Cómo descubre el perfilado SQL un error de cardinalidad

```text
Sentencia: unión de PEDIDOS (filtro estado = 'PENDIENTE' AND region = 'NORTE') con CLIENTES y LINEAS
Modo normal: E-Rows(PEDIDOS filtrado) = 4 800 → bucles anidados
Modo de ajuste:
  1. Ejecuta una consulta de muestreo/parcial: SELECT COUNT(*) FROM pedidos WHERE estado = ... AND region = ...
     → ≈ 21 000 filas → factor de corrección ×4,4 para esa tabla con esos predicados
  2. Verifica la cardinalidad de la unión PEDIDOS ⋈ LINEAS con el factor → otro factor
  3. Reoptimiza con los factores → hash join, coste 30 % del original
  4. Test execute: ejecuta ambos planes (con límite) → beneficio real 78 %
Hallazgo: "A potentially better execution plan was found for this statement" → recomendación de perfil SQL
El perfil contiene los factores (OPT_ESTIMATE), no el plan (S37D5)
```

### 4.2. Recomendación de índice que no conviene

```text
Hallazgo: "The execution plan of this statement can be improved by creating one or more indices"
  Índice recomendado: PEDIDOS(ESTADO, REGION, FECHA); beneficio estimado 95 % para la sentencia
Análisis del DBA:
  - la tabla recibe 3 000 inserciones/s y 1 000 actualizaciones de ESTADO/s
  - ya existen 9 índices; ESTADO cambia en cada actualización → el índice se modifica en cada una
  - la sentencia se ejecuta 4 veces al día
Decisión: no crear el índice; aceptar el perfil (o reescribir); evaluar la carga completa con SQL Access Advisor
```

---

## 5. Conceptos técnicos importantes

### 5.1. Interpretar las recomendaciones con criterio

| Recomendación | Preguntas antes de aplicar |
| --- | --- |
| Recopilar estadísticas | ¿Por qué estaban mal? ¿Hay que cambiar la estrategia de recopilación de esa tabla? |
| Perfil SQL | ¿El beneficio está verificado (*test execute*)? ¿Los datos cambian de forma que el factor se quedará obsoleto? ¿Conviene `force_match`? |
| Índice | ¿Coste en escrituras? ¿Redundante con otros? ¿Lo usan otras sentencias? ([S35D5](S35D5_INDEX_DESIGN.md)) |
| Reescritura | ¿Es posible cambiar el código? ¿La reescritura es semánticamente equivalente (`UNION` → `UNION ALL` solo si no hay duplicados)? |
| Plan alternativo (línea base) | ¿Por qué se perdió el plan bueno? ¿La línea base debe ser fija o evolucionar? |
| Paralelismo | ¿Hay recursos? ¿Es una consulta OLTP? |

### 5.2. Asesores de Oracle frente a PostgreSQL

| Necesidad | Oracle | PostgreSQL |
| --- | --- | --- |
| Asesor de ajuste de sentencias | SQL Tuning Advisor (Tuning Pack) | No nativo; herramientas externas y análisis manual ([S36D4](S36D4_CARDINALIDAD.md)) |
| Recomendación de índices | SQL Access Advisor, STA, indexación automática | `hypopg` + análisis; extensiones de terceros |
| Corrección de estimaciones sin cambiar el código | Perfil SQL | Estadísticas extendidas, `n_distinct`, `ROWS` de funciones |
| Captura de cargas de trabajo | Conjuntos de ajuste SQL | `pg_stat_statements` |

---

## 6. Ejemplos ilustrativos

### 6.1. Ajustar una sentencia de la caché

```sql
DECLARE
  t VARCHAR2(128);
BEGIN
  t := DBMS_SQLTUNE.CREATE_TUNING_TASK(
         sql_id      => '3fz8m2kq9wx7b',
         scope       => DBMS_SQLTUNE.SCOPE_COMPREHENSIVE,
         time_limit  => 600,
         task_name   => 'TUNE_3fz8m2kq9wx7b',
         description => 'Informe de ventas por región');
  DBMS_SQLTUNE.EXECUTE_TUNING_TASK(task_name => t);
END;
/
SET LONG 1000000 LONGCHUNKSIZE 1000000 LINESIZE 200 PAGESIZE 0
SELECT DBMS_SQLTUNE.REPORT_TUNING_TASK('TUNE_3fz8m2kq9wx7b') FROM dual;
```

### 6.2. Estructura del informe

```text
GENERAL INFORMATION SECTION
  Tuning Task Name   : TUNE_3fz8m2kq9wx7b       Scope : COMPREHENSIVE   Time Limit(seconds): 600
FINDINGS SECTION (2 findings)
1- SQL Profile Finding
   A potentially better execution plan was found for this statement.
   Recommendation (estimated benefit: 78.4%)
   - Consider accepting the recommended SQL profile.
     execute dbms_sqltune.accept_sql_profile(task_name => 'TUNE_3fz8m2kq9wx7b', task_owner => 'DBA_ADMIN', replace => TRUE);
   Validation results: original plan  elapsed 41.2 s, buffer gets 2.1M;  with SQL profile  8.9 s, 310K
2- Index Finding (see explain plans section below)
   Consider running the Access Advisor to improve the physical schema design or creating the recommended index.
EXPLAIN PLANS SECTION
  1- Original   2- Using SQL Profile   3- Using New Indices
```

### 6.3. Script de las recomendaciones

```sql
SELECT DBMS_SQLTUNE.SCRIPT_TUNING_TASK('TUNE_3fz8m2kq9wx7b') FROM dual;
```

### 6.4. Conjunto de ajuste desde AWR y tarea sobre él (con licencias)

```sql
BEGIN
  DBMS_SQLTUNE.CREATE_SQLSET(sqlset_name => 'STS_CIERRE_NOV');
END;
/
DECLARE
  c DBMS_SQLTUNE.SQLSET_CURSOR;
BEGIN
  OPEN c FOR SELECT VALUE(p) FROM TABLE(
    DBMS_SQLTUNE.SELECT_WORKLOAD_REPOSITORY(begin_snap => 47012, end_snap => 47060,
      basic_filter => q'[parsing_schema_name = 'VENTAS']', ranking_measure1 => 'elapsed_time',
      result_limit => 20)) p;
  DBMS_SQLTUNE.LOAD_SQLSET(sqlset_name => 'STS_CIERRE_NOV', populate_cursor => c);
END;
/
VARIABLE t VARCHAR2(128)
EXEC :t := DBMS_SQLTUNE.CREATE_TUNING_TASK(sqlset_name => 'STS_CIERRE_NOV', time_limit => 3600, task_name => 'TUNE_CIERRE_NOV');
EXEC DBMS_SQLTUNE.EXECUTE_TUNING_TASK('TUNE_CIERRE_NOV');
```

### 6.5. Tarea automática: estado e informe

```sql
SELECT client_name, status FROM dba_autotask_client WHERE client_name = 'sql tuning advisor';
SELECT parameter_name, parameter_value FROM dba_advisor_parameters
WHERE  task_name = 'SYS_AUTO_SQL_TUNING_TASK' AND parameter_name IN ('ACCEPT_SQL_PROFILES', 'MAX_SQL_PROFILES_PER_EXEC', 'LOCAL_TIME_LIMIT');
SELECT DBMS_AUTO_SQLTUNE.REPORT_AUTO_TUNING_TASK FROM dual;
```

### 6.6. Hallazgos de una tarea en tablas

```sql
SELECT f.type, f.message, r.benefit, a.command
FROM   dba_advisor_findings f
LEFT   JOIN dba_advisor_recommendations r ON r.task_id = f.task_id AND r.finding_id = f.finding_id
LEFT   JOIN dba_advisor_actions a ON a.task_id = r.task_id AND a.rec_id = r.rec_id
WHERE  f.task_name = 'TUNE_3fz8m2kq9wx7b';
```

---

## 7. Enfoque profesional DBA

- **Entender el modo de ajuste**: más tiempo, verificación de estimaciones y comparación con planes históricos.
- **Conocer los análisis** y el tipo de recomendación de cada uno.
- **Usar la API** `DBMS_SQLTUNE` con orígenes adecuados (caché, AWR, STS) y revisar los scripts antes de aplicarlos.
- **Configurar la tarea automática** conscientemente (aceptación de perfiles desactivada salvo política explícita).
- **Evaluar cada recomendación** frente a la carga completa, el coste de escritura y la evolución de los datos.
- **Cumplir las licencias** (Tuning y Diagnostics Pack) y controlar `CONTROL_MANAGEMENT_PACK_ACCESS`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aceptar todos los perfiles recomendados | Planes fijados a datos de un momento | Revisión individual |
| Crear todos los índices recomendados | Escrituras lentas, redundancia | Diseño de índices de la carga completa |
| Tareas con límite de tiempo alto en horas punta | Ejecuciones parciales y muestreos que cargan el sistema | Ventanas tranquilas |
| *Test execute* de sentencias costosas | Consumo de recursos | Límite de tiempo |
| Aceptación automática de perfiles activada | Cambios de plan sin control | Política y seguimiento |
| Uso sin licencia | Incumplimiento | `CONTROL_MANAGEMENT_PACK_ACCESS` |

---

## 9. Resumen conceptual

- El **SQL Tuning Advisor** usa el optimizador en **modo de ajuste**: con más tiempo, muestreos y ejecuciones parciales, busca **por qué** el plan es malo.
- Sus análisis son: **estadísticas**, **perfilado SQL** (factores de corrección verificados), **rutas de acceso** (índices), **estructura** de la sentencia (reescrituras) y **planes alternativos** históricos (líneas base).
- Las sentencias pueden venir del texto, de la caché, de AWR o de **conjuntos de ajuste SQL**, que también sirven para transportar cargas de trabajo.
- `DBMS_SQLTUNE` crea, ejecuta, informa, genera scripts y acepta perfiles. Las vistas `DBA_ADVISOR_*` guardan los resultados.
- La **tarea automática** (`SYS_AUTO_SQL_TUNING_TASK`) ajusta las sentencias de mayor impacto en las ventanas de mantenimiento. Por defecto **no** acepta perfiles.
- Las recomendaciones se **evalúan con criterio**. Requiere **Tuning Pack** y **Diagnostics Pack**.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Analyzing SQL with SQL Tuning Advisor](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/sql-tuning-advisor.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing SQL Tuning Sets](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: `DBMS_SQLTUNE`, `DBMS_AUTO_SQLTUNE`, `DBMS_SQLSET`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database 19c — Administrator's Guide: Managing Automated Database Maintenance Tasks](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-automated-database-maintenance-tasks.html)
- [Oracle Database 19c — Database Licensing Information User Manual (Tuning Pack, Diagnostics Pack)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/)

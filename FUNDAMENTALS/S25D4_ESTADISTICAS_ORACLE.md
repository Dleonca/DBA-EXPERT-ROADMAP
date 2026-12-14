# Estadísticas del optimizador en Oracle: operación y mantenimiento

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** qué son las estadísticas, cómo las usa el optimizador, `DBMS_STATS` (procedimientos, opciones y preferencias), la recopilación automática y el concepto de estadísticas obsoletas, las estadísticas en línea, las incrementales y los mecanismos adaptativos se estudiaron en [S13D2](S13D2_ESTADISTICAS.md) (secciones 3.4 a 3.8 y ejemplos 6.6 a 6.11). Este documento trata las estadísticas como **tarea operativa de mantenimiento**: el funcionamiento y la **vigilancia de la tarea automática** (qué procesa, en qué orden, qué deja sin hacer, cómo se registra); su **ajuste** (ventanas, concurrencia, preferencias globales y por objeto); la integración en los **procesos de carga** (ETL); la estrategia para **tablas particionadas** en producción (incrementales, copia de estadísticas a particiones nuevas); la **gestión del riesgo** de los cambios de estadísticas (estadísticas pendientes, restauración, relación con la estabilidad de planes); el **asesor de estadísticas**; las estadísticas del **diccionario**, de **objetos fijos** y del **sistema** en el calendario de mantenimiento; la gestión del **historial** en `SYSAUX`; la **copia** de estadísticas entre entornos; y una **guía de diagnóstico**. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

En Oracle, el optimizador basado en costes depende de las estadísticas para elegir los planes. La recopilación es **automática**, lo que lleva a muchas organizaciones a no ocuparse de ella... hasta que un informe pasa de minutos a horas tras una carga, o un plan cambia de repente tras la recopilación nocturna.

Desde el punto de vista del mantenimiento, el DBA se ocupa de:

- **Asegurar** que la tarea automática se ejecuta y termina, y que los objetos importantes tienen estadísticas al día.
- **Complementarla** donde no llega: tablas cargadas fuera de la ventana, particiones nuevas, tablas temporales y volátiles.
- **Gestionar el riesgo** de que estadísticas nuevas cambien los planes para peor, con mecanismos para probar y volver atrás.
- **Mantener** las estadísticas del diccionario, de los objetos fijos y el historial.

---

## 2. Fundamentos y conceptos

### 2.1. La tarea automática en detalle

| Aspecto | Comportamiento |
| --- | --- |
| Nombre | *auto optimizer stats collection* (cliente de `DBMS_AUTO_TASK_ADMIN`) |
| Cuándo | En las **ventanas de mantenimiento** (`MAINTENANCE_WINDOW_GROUP`; por defecto, días laborables de 22:00 a 02:00 y fines de semana de 06:00 durante 20 horas) ([S23D5](S23D5_SCHEDULER.md), sección 3.3) |
| Qué procesa | Objetos **sin estadísticas** y **obsoletos** (más del `STALE_PERCENT` modificado), incluidos los del diccionario |
| Orden | Prioriza los objetos más necesitados (sin estadísticas, más obsoletos) |
| Duración | Limitada por la ventana: los objetos no procesados al cerrarse **quedan para la siguiente** |
| Preferencias | Usa las preferencias globales y por objeto ([S13D2](S13D2_ESTADISTICAS.md), sección 3.5) |
| Paralelismo | Preferencia `CONCURRENT` (recopilar varios objetos a la vez mediante trabajos del Scheduler) y `DEGREE` |
| Registro | **`DBA_OPTSTAT_OPERATIONS`** (operaciones de `DBMS_STATS`, incluidas las automáticas) y **`DBA_OPTSTAT_OPERATION_TASKS`** (cada objeto procesado, con su duración y estado) |
| Estado de la tarea | `DBA_AUTOTASK_CLIENT`, `DBA_AUTOTASK_CLIENT_HISTORY`, `DBA_AUTOTASK_JOB_HISTORY` ([S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md)) |

### 2.2. Qué no cubre bien la tarea automática

| Caso | Problema | Solución |
| --- | --- | --- |
| **Cargas durante el día** seguidas de consultas | Las estadísticas se actualizan por la noche: las consultas de después de la carga usan estadísticas antiguas | Recopilar al final de la carga (§2.3) |
| **Tablas cargadas en vacío** con `APPEND` o CTAS | Tienen estadísticas en línea (sin histogramas) | Normalmente suficiente; añadir histogramas si hacen falta |
| **Particiones nuevas** consultadas antes de la ventana | Sin estadísticas (o con valores de cero filas): planes muy malos | Recopilar o copiar estadísticas (§3.1) |
| **Valores fuera de rango** en columnas crecientes (fechas, secuencias) | El optimizador subestima las filas para los valores recientes (la tabla no está "obsoleta" aún) | Recopilar con más frecuencia esa tabla, `STALE_PERCENT` menor, o ajustar el máximo con `SET_COLUMN_STATS` ([S13D2](S13D2_ESTADISTICAS.md), sección 4.3) |
| **Tablas volátiles** (vacías por la noche, llenas por el día) | Estadísticas tomadas en el momento equivocado | Estadísticas representativas **bloqueadas** ([S13D2](S13D2_ESTADISTICAS.md), ejemplo 6.11) |
| **Tablas temporales globales** | El contenido es de cada sesión | Estadísticas de sesión (`GLOBAL_TEMP_TABLE_STATS = SESSION`) o muestreo dinámico |
| **Ventana insuficiente** | Objetos que nunca llegan a procesarse | Ampliar la ventana, `CONCURRENT`, revisar objetos que tardan mucho |

### 2.3. Estadísticas en los procesos de carga

| Práctica | Detalle |
| --- | --- |
| Recopilar al final de la carga, **antes** de que los datos se consulten | En el propio proceso (procedimiento o paso de la cadena del Scheduler) |
| Recopilar solo lo cargado | La partición cargada (`PARTNAME`, `GRANULARITY => 'PARTITION'`) con estadísticas incrementales activadas en la tabla |
| `NO_INVALIDATE => AUTO_INVALIDATE` | Invalidación escalonada de los cursores |
| Paralelismo | `DEGREE` acorde con los recursos disponibles en ese momento |
| Aprovechar las estadísticas en línea | Cargas directas en tablas o particiones vacías |
| Registrar | Tiempo de recopilación en el registro del proceso |

---

## 3. Arquitectura y componentes

### 3.1. Estrategia para tablas particionadas en producción

| Elemento | Práctica |
| --- | --- |
| **Estadísticas incrementales** | `SET_TABLE_PREFS(..., 'INCREMENTAL', 'TRUE')`: las globales se derivan de las sinopsis de cada partición |
| Sinopsis | Desde 12.2, formato basado en *HyperLogLog* (`INCREMENTAL_STALENESS`, `APPROXIMATE_NDV_ALGORITHM`), mucho más compacto que el antiguo |
| `INCREMENTAL_STALENESS` | `USE_STALE_PERCENT`, `USE_LOCKED_STATS`: cuándo considerar obsoleta una partición para el cálculo |
| **Partición nueva sin datos todavía** | `DBMS_STATS.COPY_TABLE_STATS` copia las estadísticas de una partición representativa (ajustando los límites de la clave de partición) |
| Particiones históricas sin cambios | No se vuelven a recopilar (y pueden **bloquearse**) |
| Tablas de intercambio (`EXCHANGE PARTITION`) | Recopilar en la tabla antes del intercambio (con sinopsis si es incremental, preferencia `INCREMENTAL_LEVEL = TABLE`) |

### 3.2. Gestión del riesgo de los cambios

| Mecanismo | Uso |
| --- | --- |
| **Estadísticas pendientes** (`PUBLISH = FALSE`) | Las nuevas estadísticas se guardan sin publicarse; se prueban en una sesión con `OPTIMIZER_USE_PENDING_STATISTICS = TRUE`; se publican (`PUBLISH_PENDING_STATS`) o descartan (`DELETE_PENDING_STATS`) |
| **Restauración** | `RESTORE_TABLE_STATS`/`RESTORE_SCHEMA_STATS` a un instante anterior, dentro de la retención del historial (31 días por defecto) |
| Comparación | `DBMS_STATS.DIFF_TABLE_STATS_IN_HISTORY`, `DIFF_TABLE_STATS_IN_PENDING` |
| **SQL Plan Management** (líneas base de planes) | Para sentencias críticas: aunque cambien las estadísticas, solo se usan planes aceptados; los nuevos se verifican antes (Semanas de rendimiento) |
| `NO_INVALIDATE` | Evita que todos los cursores se reanalicen a la vez |
| Registro | `DBA_OPTSTAT_OPERATIONS` responde "¿qué estadísticas cambiaron anoche?" ante una regresión |

### 3.3. Asesor de estadísticas (*Optimizer Statistics Advisor*, 12.2+)

| Aspecto | Detalle |
| --- | --- |
| Función | Analiza cómo se recopilan las estadísticas en la base y detecta **malas prácticas**: preferencias no recomendadas, recopilaciones manuales que interfieren con la automática, objetos bloqueados innecesariamente, `ESTIMATE_PERCENT` fijo, estadísticas obsoletas recurrentes |
| Ejecución | Automática en la ventana de mantenimiento (*AUTO_STATS_ADVISOR_TASK*) o manual con `DBMS_STATS.CREATE_ADVISOR_TASK`/`EXECUTE_ADVISOR_TASK` |
| Resultado | `DBMS_STATS.REPORT_ADVISOR_TASK`; puede generar un *script* de corrección (`SCRIPT_ADVISOR_TASK`) |
| Licencia | Incluido en la base (confirmar en la documentación de licencias) |

### 3.4. Estadísticas especiales en el calendario

| Tipo | Cuándo |
| --- | --- |
| **Diccionario** (`GATHER_DICTIONARY_STATS`) | La tarea automática las incluye; manualmente tras actualizaciones, parches importantes o creación/eliminación masiva de objetos |
| **Objetos fijos** (`GATHER_FIXED_OBJECTS_STATS`) | No las recopila la tarea automática de forma habitual (solo si no existen, según la versión): tras actualizaciones y cambios grandes de configuración, **con carga representativa** ([S23D1](S23D1_DICCIONARIO_ORACLE.md), sección 4.3) |
| **Sistema** (`GATHER_SYSTEM_STATS`) | En general, mantener los valores por defecto; recopilar solo con un motivo y pruebas (en Exadata existe el modo `EXADATA`) |

### 3.5. Historial de estadísticas en `SYSAUX`

| Aspecto | Gestión |
| --- | --- |
| Retención | `DBMS_STATS.GET_STATS_HISTORY_RETENTION`; `ALTER_STATS_HISTORY_RETENTION(n)` |
| Disponibilidad | `DBMS_STATS.GET_STATS_HISTORY_AVAILABILITY` (fecha más antigua restaurable) |
| Purga | Automática según la retención; manual con `PURGE_STATS` |
| Problema típico | En bases con muchas particiones y recopilaciones frecuentes, el historial (`WRI$_OPTSTAT_*`) puede ocupar decenas de GB en `SYSAUX` |

### 3.6. Copia entre entornos

| Técnica | Uso |
| --- | --- |
| `CREATE_STAT_TABLE` + `EXPORT_SCHEMA_STATS` / `IMPORT_SCHEMA_STATS` | Llevar las estadísticas de producción a pruebas (con Data Pump para la tabla de estadísticas) para reproducir planes con pocos datos |
| `DBMS_STATS.TRANSFER_STATS` (12.2+) | Transferencia directa mediante un enlace de base de datos |
| Uso típico | Diagnóstico de planes de producción en entornos de prueba; pruebas de rendimiento antes de despliegues |

---

## 4. Funcionamiento interno

### 4.1. Cómo detecta Oracle las estadísticas obsoletas

1. El **seguimiento de modificaciones** (siempre activo con `STATISTICS_LEVEL = TYPICAL`) cuenta inserciones, actualizaciones, borrados y truncados por tabla y partición en memoria.
2. Periódicamente (y con `DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO`), los contadores se vuelcan a **`DBA_TAB_MODIFICATIONS`**.
3. `DBA_TAB_STATISTICS.STALE_STATS = 'YES'` cuando las modificaciones superan el `STALE_PERCENT` de las filas registradas en la última recopilación.
4. La tarea automática (y `GATHER_*_STATS` con `OPTIONS => 'GATHER STALE'`/`'GATHER AUTO'`) usa esa información para decidir qué recopilar.

Para ver el estado real en un momento concreto hay que volcar antes la información de seguimiento.

### 4.2. Qué ocurre con los cursores al publicar estadísticas nuevas

Con `NO_INVALIDATE => DBMS_STATS.AUTO_INVALIDATE` (por defecto), los cursores dependientes no se invalidan de golpe: se marcan para que, en las siguientes ejecuciones a lo largo de un periodo (`_optimizer_invalidation_period`, por defecto 5 horas), se vayan reanalizando de forma escalonada. Esto evita **tormentas de análisis duro**, pero significa que el efecto de unas estadísticas nuevas en los planes puede aparecer **horas después** de la recopilación.

---

## 5. Conceptos técnicos importantes

### 5.1. Guía de diagnóstico: "la consulta empezó a ir lenta"

| Paso | Comprobación |
| --- | --- |
| 1 | ¿Cambió el plan? `DBA_HIST_SQLSTAT.PLAN_HASH_VALUE` en el tiempo ([S23D3](S23D3_AWR.md), ejemplo 6.4) o `V$SQL` |
| 2 | ¿Cambiaron las estadísticas de los objetos implicados? `DBA_TAB_STATS_HISTORY`, `DBA_OPTSTAT_OPERATION_TASKS`, `LAST_ANALYZED` |
| 3 | ¿Son representativas? `NUM_ROWS` frente al recuento real, máximos de columnas frente a los datos recientes, histogramas |
| 4 | ¿Están obsoletas o ausentes? `STALE_STATS`, particiones nuevas sin estadísticas |
| 5 | Corrección inmediata | Restaurar las estadísticas anteriores, recopilar las que faltan, fijar el plan bueno (SPM o *SQL patch*) |
| 6 | Corrección de fondo | Preferencias de la tabla, recopilación en el proceso de carga, incrementales, histogramas adecuados |

### 5.2. Estadísticas en Oracle frente a PostgreSQL (operación)

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Recopilación automática | Tarea en ventanas | Autoanalyze por umbral continuo ([S17D5](S17D5_AUTOVACUUM.md)) |
| Registro de operaciones | `DBA_OPTSTAT_OPERATIONS` | `last_autoanalyze`, registro de autovacuum |
| Probar antes de publicar | Estadísticas pendientes | No |
| Volver atrás | `RESTORE_*_STATS` | No nativo |
| Copiar entre entornos | `EXPORT/IMPORT_*_STATS`, `TRANSFER_STATS` | No nativo (en 18, `pg_upgrade` conserva las estadísticas; funciones de restauración de estadísticas, confirmar) |
| Asesor | Optimizer Statistics Advisor | No |

---

## 6. Ejemplos ilustrativos

### 6.1. ¿Terminó la tarea automática y qué procesó?

```sql
SELECT id, operation, target, start_time, end_time, status
FROM   dba_optstat_operations
WHERE  operation LIKE 'gather_database_stats (auto)%' AND start_time > SYSDATE - 7
ORDER  BY start_time DESC;

SELECT target, target_type, start_time, end_time - start_time AS duracion, status
FROM   dba_optstat_operation_tasks
WHERE  opid = 98123                       -- id de la operación anterior
ORDER  BY end_time - start_time DESC FETCH FIRST 15 ROWS ONLY;
```

### 6.2. Objetos obsoletos o sin estadísticas

```sql
EXEC DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO;

SELECT owner, table_name, partition_name, num_rows, last_analyzed, stale_stats
FROM   dba_tab_statistics
WHERE  owner NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
AND    (stale_stats = 'YES' OR last_analyzed IS NULL)
ORDER  BY owner, table_name, partition_name;
```

### 6.3. Recopilación al final de una carga de partición

```sql
BEGIN
  DBMS_STATS.GATHER_TABLE_STATS(
    ownname     => 'APP_OWNER',
    tabname     => 'VENTAS',
    partname    => 'VENTAS_2026_12',
    granularity => 'AUTO',                -- con INCREMENTAL = TRUE, actualiza la partición y las globales por sinopsis
    degree      => 4,
    no_invalidate => DBMS_STATS.AUTO_INVALIDATE);
END;
/
```

### 6.4. Copiar estadísticas a una partición recién creada

```sql
BEGIN
  DBMS_STATS.COPY_TABLE_STATS(
    ownname     => 'APP_OWNER', tabname => 'VENTAS',
    srcpartname => 'VENTAS_2026_11', dstpartname => 'VENTAS_2026_12');
END;
/
```

### 6.5. Probar estadísticas antes de publicarlas

```sql
EXEC DBMS_STATS.SET_TABLE_PREFS('APP_OWNER', 'PEDIDOS', 'PUBLISH', 'FALSE');
EXEC DBMS_STATS.GATHER_TABLE_STATS('APP_OWNER', 'PEDIDOS');

ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
-- ... ejecutar y comparar los planes de las consultas críticas ...
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('APP_OWNER', 'PEDIDOS');      -- o DELETE_PENDING_STATS
EXEC DBMS_STATS.SET_TABLE_PREFS('APP_OWNER', 'PEDIDOS', 'PUBLISH', 'TRUE');
```

### 6.6. Restaurar las estadísticas de ayer

```sql
SELECT DBMS_STATS.GET_STATS_HISTORY_AVAILABILITY FROM dual;
EXEC DBMS_STATS.RESTORE_TABLE_STATS('APP_OWNER', 'PEDIDOS', SYSTIMESTAMP - INTERVAL '1' DAY);
```

### 6.7. Asesor de estadísticas

```sql
DECLARE
  v_tarea VARCHAR2(128) := 'ASESOR_STATS_202612';
  v_res   VARCHAR2(4000);
BEGIN
  v_res := DBMS_STATS.CREATE_ADVISOR_TASK(v_tarea);
  v_res := DBMS_STATS.EXECUTE_ADVISOR_TASK(v_tarea);
END;
/
SET LONG 1000000
SELECT DBMS_STATS.REPORT_ADVISOR_TASK('ASESOR_STATS_202612', type => 'TEXT', section => 'ALL', level => 'TYPICAL') FROM dual;
```

### 6.8. Espacio del historial y retención

```sql
SELECT occupant_name, ROUND(space_usage_kbytes / 1024) AS mb FROM v$sysaux_occupants WHERE occupant_name = 'SM/OPTSTAT';
SELECT DBMS_STATS.GET_STATS_HISTORY_RETENTION AS dias FROM dual;
EXEC DBMS_STATS.ALTER_STATS_HISTORY_RETENTION(14);
```

---

## 7. Enfoque profesional DBA

- **Vigilar la tarea automática**: que se ejecute, termine en su ventana y procese los objetos importantes (`DBA_OPTSTAT_OPERATIONS`, `DBA_AUTOTASK_*`).
- **Complementarla** donde no llega: recopilación en los procesos de carga, particiones nuevas, columnas crecientes, tablas volátiles y temporales.
- **Diseñar la estrategia de particiones**: incrementales, copia de estadísticas a particiones nuevas, bloqueo de las históricas.
- **Gestionar el riesgo**: estadísticas pendientes, restauración, invalidación escalonada y SPM para sentencias críticas.
- **Usar el asesor de estadísticas** para detectar malas prácticas.
- **Incluir en el calendario** las estadísticas del diccionario y de objetos fijos tras parches y actualizaciones.
- **Controlar el historial** en `SYSAUX` y **copiar** estadísticas a pruebas para reproducir planes.
- **Diagnosticar** regresiones relacionando cambios de plan con cambios de estadísticas.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Confiar ciegamente en la tarea automática | Estadísticas tardías tras cargas diurnas | Recopilar en el proceso de carga |
| Ventana de mantenimiento insuficiente | Objetos nunca procesados | Ampliarla, `CONCURRENT`, revisar los lentos |
| Recopilaciones manuales con opciones antiguas (`ESTIMATE_PERCENT` fijo, `METHOD_OPT` sin `AUTO`) | Peores estadísticas que la automática | Usar preferencias y valores `AUTO` |
| Particiones nuevas sin estadísticas | Planes muy malos el primer día | Copiar o recopilar |
| Recalcular globales de tablas enormes sin incrementales | Horas de recopilación | `INCREMENTAL = TRUE` |
| Bloquear estadísticas sin documentarlo | Estadísticas obsoletas para siempre | Registro y revisión |
| Publicar estadísticas nuevas en sistemas críticos sin prueba | Regresiones | Pendientes o SPM |
| Historial con retención alta en bases con muchas particiones | `SYSAUX` enorme | Ajustar la retención |
| Estadísticas de objetos fijos tomadas sin carga | Planes malos en consultas a `V$` | Con carga representativa |
| Esperar efecto inmediato tras recopilar | Invalidación escalonada (horas) | Saberlo; invalidar explícitamente si es urgente |

---

## 9. Resumen conceptual

- La **tarea automática** recopila en las ventanas de mantenimiento los objetos sin estadísticas u obsoletos, priorizándolos; lo que no termina queda para la siguiente ventana; se vigila con **`DBA_OPTSTAT_OPERATIONS`** y `DBA_OPTSTAT_OPERATION_TASKS`.
- No cubre bien las **cargas diurnas**, las **particiones nuevas**, los **valores fuera de rango**, las tablas **volátiles** y **temporales**: se complementa recopilando en los procesos de carga, copiando estadísticas o bloqueándolas.
- En tablas particionadas, las **estadísticas incrementales** (sinopsis) y **`COPY_TABLE_STATS`** permiten recopilar solo lo nuevo.
- El riesgo de los cambios se gestiona con **estadísticas pendientes**, **restauración** (historial de 31 días), invalidación escalonada y **SQL Plan Management**.
- El **asesor de estadísticas** detecta malas prácticas; las estadísticas del **diccionario** y de **objetos fijos** forman parte del calendario tras parches; el **historial** se controla en `SYSAUX`.
- Las estadísticas pueden **copiarse** a otros entornos para reproducir planes.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL Tuning Guide: Managing Optimizer Statistics: Basic Topics](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-optimizer-statistics-basic-topics.html)
- [Oracle Database 19c — SQL Tuning Guide: Managing Optimizer Statistics: Advanced Topics (pendientes, restauración, transporte)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/managing-optimizer-statistics-advanced-topics.html)
- [Oracle Database 19c — SQL Tuning Guide: Gathering Optimizer Statistics (tarea automática, concurrencia, incrementales)](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/gathering-optimizer-statistics.html)
- [Oracle Database 19c — SQL Tuning Guide: Analyzing Statistics Using Optimizer Statistics Advisor](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-statistics-advisor.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference: DBMS_STATS](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_STATS.html)
- [Oracle Database 19c — Reference: `DBA_OPTSTAT_OPERATIONS`, `DBA_TAB_STATISTICS`, `DBA_TAB_MODIFICATIONS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

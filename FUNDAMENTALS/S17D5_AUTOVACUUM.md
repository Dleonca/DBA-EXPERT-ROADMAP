# Autovacuum

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** la necesidad de autovacuum y sus umbrales básicos se presentaron en [S11D3](S11D3_MVCC.md) (sección 3.5); sus parámetros globales con valores orientativos, en [S15D5](S15D5_PARAMETROS_SERVIDOR.md) (secciones 2.8 y 4.2); y `VACUUM` como operación, en [S17D4](S17D4_VACUUM.md). Este documento estudia **autovacuum como sistema**: la **arquitectura** (proceso lanzador y trabajadores), cómo decide **qué base** y **qué tabla** procesar y en qué orden, las **fórmulas** de activación (filas muertas, inserciones, análisis, congelamiento), el **reparto del límite de coste** entre trabajadores, los **parámetros por tabla** (incluidos los de la tabla TOAST), su comportamiento con **tablas particionadas** y **temporales**, la **cancelación** por conflictos de bloqueo y su excepción (vacíos para prevenir el reinicio circular), el **monitoreo** (`pg_stat_activity`, `pg_stat_user_tables`, registros), una **metodología de ajuste** basada en síntomas, los patrones de carga que exigen ajustes específicos (tablas de cola, tablas enormes, tablas de solo inserción) y las novedades de las versiones recientes. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

**Autovacuum** es el subsistema de PostgreSQL que ejecuta `VACUUM` y `ANALYZE` **automáticamente** sobre las tablas que lo necesitan. Sin él, cualquier base con actualizaciones y borrados se hincharía indefinidamente, las estadísticas quedarían obsoletas y, tarde o temprano, el contador de XID obligaría a detener las escrituras.

Autovacuum está activado por defecto y, en bases pequeñas, funciona bien sin ajustes. En sistemas de producción con tablas grandes y mucha escritura, sus valores por defecto suelen quedarse cortos:

- El umbral del **20 %** de filas muertas significa que una tabla de 500 millones de filas acumula 100 millones de versiones muertas antes de limpiarse.
- El **límite de coste** por defecto (200 por ciclo, repartido entre todos los trabajadores) fue pensado para discos mecánicos de hace décadas.
- Con **3 trabajadores**, una sola tabla enorme puede ocupar uno durante horas mientras las demás esperan.

El resultado típico de un autovacuum infradimensionado es una **degradación lenta**: tablas e índices que crecen, consultas cada vez más lentas, mapas de visibilidad desactualizados y vacíos agresivos imprevistos. El DBA debe entender cómo decide y trabaja autovacuum para ajustarlo a la carga.

---

## 2. Fundamentos y conceptos

### 2.1. Arquitectura

```text
 postmaster
   └── autovacuum launcher (un proceso)
         │  cada autovacuum_naptime / número de bases: elige una base
         └── autovacuum worker (hasta autovacuum_max_workers procesos simultáneos)
               ├── se conecta a la base elegida
               ├── revisa las tablas de esa base y decide cuáles necesitan VACUUM / ANALYZE
               └── las procesa una a una; termina al acabar la lista
```

| Componente | Función |
| --- | --- |
| **Lanzador** (*autovacuum launcher*) | Programa la visita a cada base: intenta visitar cada base una vez por `autovacuum_naptime` (1 min), repartiendo los lanzamientos en el tiempo (con 10 bases, uno cada 6 s) |
| **Trabajadores** (*autovacuum workers*) | Procesos que se conectan a una base y procesan sus tablas pendientes; como máximo `autovacuum_max_workers` (3) a la vez en todo el clúster |
| Prioridad de las bases | Las bases con riesgo de **reinicio circular** (edad de `datfrozenxid` o `datminmxid` por encima de los umbrales) tienen prioridad |
| Requisitos | `autovacuum = on` y `track_counts = on` (las decisiones se basan en las estadísticas acumuladas) |

### 2.2. Fórmulas de activación

Para cada tabla, el trabajador calcula (usando los parámetros globales o los de la tabla):

| Operación | Se lanza cuando | Parámetros |
| --- | --- | --- |
| **VACUUM por filas muertas** | `n_dead_tup > autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × reltuples` | 50 + 0,2 × filas; en la **18**, además, con un tope absoluto `autovacuum_vacuum_max_threshold` (100 millones por defecto) |
| **VACUUM por inserciones** (13+) | `n_ins_since_vacuum > autovacuum_vacuum_insert_threshold + autovacuum_vacuum_insert_scale_factor × reltuples` (en la 18, la fracción se calcula sobre las páginas no congeladas) | 1 000 + 0,2 × filas |
| **ANALYZE** | `n_mod_since_analyze > autovacuum_analyze_threshold + autovacuum_analyze_scale_factor × reltuples` | 50 + 0,1 × filas |
| **VACUUM para prevenir el reinicio circular** | `age(relfrozenxid) > autovacuum_freeze_max_age` o `mxid_age(relminmxid) > autovacuum_multixact_freeze_max_age` | 200 M / 400 M; se lanza **aunque autovacuum esté desactivado** |

El **vacío por inserciones** (13+) es importante para las tablas de solo inserción (registros, eventos, históricos): sin él, nunca acumularían filas muertas, nunca se marcarían sus páginas como visibles (las exploraciones solo de índice no funcionarían) y todo el congelamiento se concentraría en un vacío para prevenir el reinicio circular enorme.

### 2.3. Control de coste y reparto entre trabajadores

| Parámetro | Por defecto | Función |
| --- | --- | --- |
| `autovacuum_vacuum_cost_limit` | -1 (= `vacuum_cost_limit` = 200) | "Presupuesto" de trabajo antes de una pausa |
| `autovacuum_vacuum_cost_delay` | 2 ms | Duración de la pausa |
| `vacuum_cost_page_hit` / `_miss` / `_dirty` | 1 / 2 / 20 | Coste de cada página según esté en caché, haya que leerla o se ensucie |

El límite de coste se **reparte** entre los trabajadores activos que usan los valores globales: con un límite de 200 y 4 trabajadores, cada uno dispone de unos 50 por ciclo. Por eso **aumentar el número de trabajadores sin aumentar el límite no acelera la limpieza total**: solo la reparte entre más tablas a la vez. Las tablas con parámetros de coste propios quedan fuera del reparto.

Con los valores por defecto (200 cada 2 ms), el máximo teórico es del orden de 100 000 unidades de coste por segundo, unos 800 MB/s de páginas en caché, unos 400 MB/s de lecturas o solo unos 40 MB/s de páginas ensuciadas: en tablas con mucho trabajo de escritura, autovacuum avanza despacio.

### 2.4. Parámetros por tabla

Casi todos los parámetros de autovacuum pueden fijarse **por tabla** como parámetros de almacenamiento, y también para su **tabla TOAST** con el prefijo `toast.`:

| Parámetro de tabla | Uso típico |
| --- | --- |
| `autovacuum_enabled` | Desactivar autovacuum en una tabla concreta (casi nunca recomendable; el vacío para prevenir el reinicio circular se ejecuta igualmente) |
| `autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_threshold` | Umbral más bajo para tablas grandes (por ejemplo, 0,01 o 0 con un umbral fijo) |
| `autovacuum_vacuum_insert_scale_factor`, `..._insert_threshold` | Tablas de solo inserción |
| `autovacuum_analyze_scale_factor`, `..._threshold` | Estadísticas más frecuentes en tablas con claves crecientes ([S13D2](S13D2_ESTADISTICAS.md)) |
| `autovacuum_vacuum_cost_limit`, `autovacuum_vacuum_cost_delay` | Más capacidad para tablas críticas (fuera del reparto global) |
| `autovacuum_freeze_min_age`, `autovacuum_freeze_max_age`, `autovacuum_freeze_table_age` | Congelamiento específico |
| `log_autovacuum_min_duration` | Registro específico de una tabla |
| `vacuum_truncate`, `vacuum_index_cleanup` | Comportamiento del `VACUUM` en esa tabla |
| `toast.autovacuum_*` | Lo mismo para la tabla TOAST |

### 2.5. Cancelación por conflictos de bloqueo

Autovacuum está diseñado para **no estorbar** a la aplicación:

| Situación | Comportamiento |
| --- | --- |
| Otra sesión pide un bloqueo incompatible con el de autovacuum (por ejemplo, un `ALTER TABLE`, `TRUNCATE`, `LOCK TABLE`, `CREATE INDEX` sin `CONCURRENTLY`) y espera más de `deadlock_timeout` | El trabajador **se cancela** a sí mismo (`canceling autovacuum task` en el registro) y la otra sesión continúa; el trabajo hecho en el recorrido no se pierde del todo (las páginas ya procesadas quedan marcadas), pero la tabla seguirá pendiente |
| Vacío **para prevenir el reinicio circular** | **No** se cancela por conflictos (aparece como `autovacuum: VACUUM ... (to prevent wraparound)` en `pg_stat_activity`); las operaciones que necesitan bloqueos incompatibles **esperan** |
| Truncado del final | Se intenta brevemente; si hay esperas, se abandona |

Consecuencia: en tablas sometidas a DDL frecuente o a `LOCK TABLE` periódicos (por ejemplo, procesos que truncan o recrean particiones), autovacuum puede no terminar **nunca**, y la tabla llega a necesitar un vacío para prevenir el reinicio circular, que entonces sí bloquea esas operaciones. Es un patrón de incidente conocido.

### 2.6. Tablas particionadas y temporales

| Tipo | Comportamiento de autovacuum |
| --- | --- |
| **Particiones** | Cada partición es una tabla: autovacuum las procesa individualmente |
| **Tabla particionada (padre)** | Autovacuum **no** la analiza: sus estadísticas de la jerarquía requieren `ANALYZE` manual ([S13D2](S13D2_ESTADISTICAS.md), sección 3.2) |
| **Tablas temporales** | Autovacuum no puede acceder a ellas (son privadas de la sesión): `VACUUM`/`ANALYZE` manuales si se usan intensamente |
| Tablas TOAST | Se procesan con la tabla principal o por separado según sus propios umbrales |

---

## 3. Arquitectura y componentes

### 3.1. Decisión del lanzador

1. Cada cierto tiempo (según `autovacuum_naptime` y el número de bases), el lanzador elige una base:
   - Primero, las que tienen riesgo de reinicio circular (de XID o de MultiXact).
   - Después, la que lleva más tiempo sin visitarse.
2. Si hay un hueco de trabajador libre, arranca uno para esa base; si todos están ocupados, la visita se retrasa.

Con muchas bases (por ejemplo, cientos de bases de inquilinos) y pocos trabajadores, cada base se visita con poca frecuencia: `autovacuum_naptime` y `autovacuum_max_workers` deben dimensionarse en consecuencia.

### 3.2. Trabajo del trabajador en una base

1. Se conecta a la base y obtiene la lista de tablas con sus estadísticas (`n_dead_tup`, `n_ins_since_vacuum`, `n_mod_since_analyze`, `reltuples`, edades de congelamiento).
2. Aplica las fórmulas (globales o de cada tabla) y construye la lista de tablas que necesitan `VACUUM`, `ANALYZE` o ambos (las de riesgo de reinicio circular primero).
3. Procesa las tablas de una en una; antes de cada una, comprueba de nuevo que sigue siendo necesario (otro trabajador puede haberla procesado) y que no la está procesando otro.
4. Al terminar la lista, el trabajador sale y su hueco queda libre.

Una tabla enorme puede mantener ocupado a un trabajador durante horas: si hay varias así, pueden ocupar todos los huecos y las demás tablas esperan, aunque necesiten limpieza urgente. Este es el motivo de aumentar `autovacuum_max_workers` en clústeres con muchas tablas grandes (junto con el límite de coste).

### 3.3. Parámetros globales (resumen)

| Parámetro | Por defecto | Contexto |
| --- | --- | --- |
| `autovacuum` | `on` | `sighup` |
| `autovacuum_max_workers` | 3 | `postmaster` hasta la 17; en la **18** puede cambiarse con recarga dentro del máximo fijado por `autovacuum_worker_slots` |
| `autovacuum_naptime` | 1 min | `sighup` |
| `autovacuum_vacuum_threshold` / `_scale_factor` | 50 / 0,2 | `sighup` |
| `autovacuum_vacuum_insert_threshold` / `_scale_factor` | 1 000 / 0,2 | `sighup` |
| `autovacuum_analyze_threshold` / `_scale_factor` | 50 / 0,1 | `sighup` |
| `autovacuum_vacuum_cost_limit` / `_delay` | -1 (200) / 2 ms | `sighup` |
| `autovacuum_freeze_max_age` / `autovacuum_multixact_freeze_max_age` | 200 M / 400 M | `postmaster` |
| `autovacuum_work_mem` | -1 (= `maintenance_work_mem`) | `sighup` |
| `log_autovacuum_min_duration` | 10 min (15+) | `sighup` |

---

## 4. Funcionamiento interno

### 4.1. Ejemplo de cálculo

Tabla `ventas.pedido` con 50 millones de filas y valores por defecto:

```text
 VACUUM por filas muertas:  50 + 0,2 × 50 000 000 = 10 000 050 filas muertas
 ANALYZE:                   50 + 0,1 × 50 000 000 =  5 000 050 filas modificadas
```

Con 2 millones de actualizaciones diarias, autovacuum solo actuaría **cada cinco días**, con 10 millones de versiones muertas acumuladas (hinchazón y peores planes entretanto), y las estadísticas se renovarían cada dos días y medio. Con `autovacuum_vacuum_scale_factor = 0.01` en esa tabla, actuaría cada 500 000 filas muertas (unas 6 veces al día), con trabajos más cortos y una tabla más estable.

### 4.2. Por qué autovacuum "no da abasto"

| Síntoma | Causa probable |
| --- | --- |
| `n_dead_tup` crece sin parar y `last_autovacuum` es antiguo | Umbral demasiado alto (tablas grandes) o trabajadores siempre ocupados |
| Autovacuum trabaja constantemente en la tabla, pero tarda horas | Límite de coste bajo; índices numerosos o enormes; memoria de TID insuficiente (hasta la 16) |
| Autovacuum termina, pero `n_dead_tup` apenas baja ("dead but not yet removable") | **Horizonte retenido** ([S17D4](S17D4_VACUUM.md), sección 5.3) |
| `canceling autovacuum task` repetido en el registro | Conflictos de bloqueo con DDL o `LOCK TABLE` |
| Todos los trabajadores siempre ocupados | Pocos trabajadores para el número de tablas que necesitan limpieza |
| Vacíos "to prevent wraparound" frecuentes en tablas grandes | Congelamiento acumulado: falta vacío por inserciones o congelamiento anticipado |

### 4.3. Interacción con la carga

Autovacuum consume E/S y CPU: el control de coste lo frena para no afectar a la carga, pero si se frena demasiado, la hinchazón degrada la carga más que el propio autovacuum. En almacenamiento moderno (SSD/NVMe), lo habitual es aumentar bastante el límite de coste (1 000–10 000) o reducir la pausa, observando el impacto en la latencia de las consultas.

---

## 5. Conceptos técnicos importantes

### 5.1. Metodología de ajuste

| Paso | Acción |
| --- | --- |
| 1 | **Medir**: tablas con más filas muertas, frecuencia de autovacuum por tabla, duración (registros con `log_autovacuum_min_duration` bajo), trabajadores ocupados, cancelaciones, edades de congelamiento |
| 2 | **Eliminar retenciones** del horizonte (transacciones largas, ranuras, transacciones preparadas, *feedback* de réplicas) |
| 3 | **Ajustar los umbrales por tabla** para las tablas grandes y muy modificadas (escalas de 0,01–0,05 o umbrales fijos) |
| 4 | **Aumentar el límite de coste** global (y, si hace falta, por tabla para las críticas) |
| 5 | **Aumentar los trabajadores** si siempre están todos ocupados (junto con el límite de coste) |
| 6 | **Dar memoria** (`autovacuum_work_mem`) para que los índices se recorran una vez |
| 7 | **Revisar las operaciones** que cancelan autovacuum y reprogramarlas |
| 8 | **Verificar** la evolución de `n_dead_tup`, del tamaño de las tablas y de las edades de congelamiento |

### 5.2. Patrones de carga y ajustes

| Patrón | Problema con los valores por defecto | Ajuste |
| --- | --- | --- |
| **Tabla de cola** (inserciones y borrados constantes de pocas filas) | Muchísimas versiones muertas relativas al tamaño; consultas que recorren filas muertas | Umbral fijo bajo (`scale_factor = 0`, `threshold` de miles), límite de coste propio alto; evitar transacciones largas |
| **Tabla enorme** muy actualizada | El 20 % son decenas de millones de filas muertas | Escala muy baja (0,005–0,02), límite de coste propio, más memoria |
| **Tabla de solo inserción** (registros, eventos) | Sin vacíos hasta el de prevención del reinicio circular | Umbral de inserciones; congelamiento anticipado; particionamiento |
| **Particiones por tiempo** | Las antiguas no cambian; las recientes concentran el trabajo | Congelar las antiguas una vez (`VACUUM FREEZE`); `ANALYZE` del padre |
| **Tablas pequeñas muy actualizadas** (contadores, configuraciones) | Hinchazón relativa grande | Umbral fijo bajo; `fillfactor` para HOT |
| **Muchas bases** (multiinquilino) | Visitas poco frecuentes a cada base | Menor `autovacuum_naptime`, más trabajadores |
| **Cargas por lotes** con `TRUNCATE`/recreación frecuentes | Cancelación de autovacuum | Coordinar horarios; `VACUUM` manual tras la carga |

### 5.3. Lo que no hay que hacer

| Antipatrón | Consecuencia |
| --- | --- |
| Desactivar autovacuum (global o por tabla) "por rendimiento" | Hinchazón progresiva y vacíos de prevención del reinicio circular inevitables |
| Sustituir autovacuum por un `VACUUM` nocturno programado | Las tablas se hinchan durante el día; el vacío nocturno concentra la carga |
| Más trabajadores sin subir el límite de coste | Cada uno más lento, sin ganancia total |
| Límite de coste altísimo sin observar la latencia | Impacto en la carga en horas punta |
| Ignorar las cancelaciones de autovacuum | Tablas que nunca se limpian |
| Ajustar solo globalmente | Las tablas grandes siguen mal servidas |

---

## 6. Ejemplos ilustrativos

### 6.1. Trabajadores de autovacuum en curso

```sql
SELECT a.pid, a.datname, now() - a.xact_start AS duracion, a.query,
       p.relid::regclass AS tabla, p.phase,
       round(100.0 * p.heap_blks_scanned / NULLIF(p.heap_blks_total, 0), 1) AS pct
FROM   pg_stat_activity a
LEFT   JOIN pg_stat_progress_vacuum p USING (pid)
WHERE  a.backend_type = 'autovacuum worker';
```

```text
  pid  | datname | duracion |                         query                                   |     tabla        |     phase      | pct
-------+---------+----------+-----------------------------------------------------------------+------------------+----------------+------
 52010 | erp     | 02:14:31 | autovacuum: VACUUM ventas.movimiento (to prevent wraparound)    | ventas.movimiento| scanning heap  | 61.2
 52133 | erp     | 00:00:12 | autovacuum: VACUUM ANALYZE ventas.cola_envios                    | ventas.cola_envios| vacuuming heap| 88.0
 52201 | dw      | 00:41:05 | autovacuum: ANALYZE hist.ventas_2026                             |                  |                |
```

Resultado ilustrativo: un trabajador lleva más de dos horas en un vacío para prevenir el reinicio circular (que no se cancelará por bloqueos), otro procesa una tabla de cola y el tercero analiza una tabla del almacén de datos.

### 6.2. Tablas candidatas y umbrales efectivos

```sql
WITH par AS (
    SELECT current_setting('autovacuum_vacuum_threshold')::float8    AS v_thr,
           current_setting('autovacuum_vacuum_scale_factor')::float8 AS v_sf
)
SELECT s.relname,
       s.n_live_tup, s.n_dead_tup,
       round(coalesce(
             (SELECT option_value::float8 FROM pg_options_to_table(c.reloptions) WHERE option_name = 'autovacuum_vacuum_threshold'), par.v_thr)
           + coalesce(
             (SELECT option_value::float8 FROM pg_options_to_table(c.reloptions) WHERE option_name = 'autovacuum_vacuum_scale_factor'), par.v_sf)
           * c.reltuples) AS umbral_vacuum,
       s.last_autovacuum, s.autovacuum_count
FROM   pg_stat_user_tables s
JOIN   pg_class c ON c.oid = s.relid
CROSS  JOIN par
ORDER  BY s.n_dead_tup DESC
LIMIT  15;
```

Compara las filas muertas actuales con el umbral efectivo de cada tabla (global o propio): las tablas grandes con `n_dead_tup` alto pero por debajo de un umbral enorme son las candidatas a un ajuste por tabla.

### 6.3. Ajustes por tabla

```sql
-- Tabla enorme muy actualizada
ALTER TABLE ventas.movimiento SET (
    autovacuum_vacuum_scale_factor = 0.01,
    autovacuum_analyze_scale_factor = 0.005,
    autovacuum_vacuum_cost_limit = 4000
);

-- Tabla de cola
ALTER TABLE ventas.cola_envios SET (
    autovacuum_vacuum_scale_factor = 0,
    autovacuum_vacuum_threshold = 5000,
    autovacuum_vacuum_cost_delay = 0
);

-- Tabla de solo inserción
ALTER TABLE app.evento SET (
    autovacuum_vacuum_insert_scale_factor = 0.02,
    autovacuum_freeze_min_age = 1000000
);

-- Ver los parámetros de almacenamiento de las tablas
SELECT relname, reloptions FROM pg_class WHERE reloptions IS NOT NULL AND relkind IN ('r', 'p', 't');
```

### 6.4. Configuración global para almacenamiento moderno (orientativa)

```ini
# conf.d/50-autovacuum.conf
autovacuum_max_workers = 6
autovacuum_naptime = 30s
autovacuum_vacuum_cost_limit = 3000
autovacuum_vacuum_cost_delay = 2ms
autovacuum_vacuum_scale_factor = 0.05
autovacuum_analyze_scale_factor = 0.05
autovacuum_vacuum_insert_scale_factor = 0.05
autovacuum_work_mem = 1GB
log_autovacuum_min_duration = 1s
```

### 6.5. Detectar cancelaciones

```text
# Registro del servidor
2026-12-11 03:00:04.112 UTC [61022] ERROR:  canceling autovacuum task
2026-12-11 03:00:04.112 UTC [61022] CONTEXT:  while scanning block 1203311 of relation "ventas.movimiento"
        automatic vacuum of table "erp.ventas.movimiento"
```

Si se repite cada noche a la misma hora, alguna operación programada (por ejemplo, un `ALTER TABLE` o `LOCK TABLE` de un proceso por lotes) interrumpe sistemáticamente el vacío de la tabla.

### 6.6. Estadísticas de actividad de autovacuum por tabla

```sql
SELECT relname, n_dead_tup, n_ins_since_vacuum, n_mod_since_analyze,
       last_autovacuum, last_autoanalyze, autovacuum_count, autoanalyze_count,
       total_autovacuum_time, total_autoanalyze_time       -- columnas de tiempo acumulado (18+)
FROM   pg_stat_user_tables
ORDER  BY autovacuum_count DESC
LIMIT  10;
```

Las columnas de tiempo acumulado de vacío y análisis se añadieron en versiones recientes; en versiones anteriores, el tiempo se obtiene de los registros.

---

## 7. Enfoque profesional DBA

- **Mantener autovacuum siempre activo** y entender su arquitectura (lanzador, trabajadores, prioridad de las bases con riesgo de reinicio circular).
- **Conocer las fórmulas** de activación (filas muertas, inserciones, análisis, congelamiento) y calcular los umbrales efectivos de las tablas grandes.
- **Ajustar por tabla** las tablas grandes, de cola, de solo inserción y muy actualizadas, incluidas sus tablas TOAST cuando corresponda.
- **Dar capacidad suficiente**: límite de coste acorde al almacenamiento (teniendo en cuenta que se reparte entre trabajadores), número de trabajadores, memoria.
- **Eliminar las causas externas**: horizonte retenido y operaciones que cancelan autovacuum.
- **Cubrir lo que autovacuum no hace**: `ANALYZE` de tablas particionadas, tablas temporales, `VACUUM` tras cargas masivas.
- **Monitorear** trabajadores activos, filas muertas, últimas ejecuciones, cancelaciones, vacíos para prevenir el reinicio circular y edades de congelamiento, con registros detallados (`log_autovacuum_min_duration` bajo).
- **Seguir una metodología** basada en síntomas y verificar el efecto de cada ajuste.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Autovacuum desactivado | Hinchazón y bloqueos por vacíos de emergencia | Nunca |
| Escala del 20 % en tablas enormes | Decenas de millones de filas muertas | Ajuste por tabla |
| Límite de coste por defecto en SSD/NVMe | Autovacuum demasiado lento | Aumentarlo |
| Más trabajadores sin más límite | Sin mejora total | Ajustar ambos |
| Pocos trabajadores con muchas tablas grandes | Tablas que esperan horas | Más trabajadores |
| DDL o `LOCK TABLE` frecuentes | Autovacuum cancelado repetidamente | Reprogramar; `VACUUM` manual |
| Vacío para prevenir el reinicio circular en horario punta | Bloquea DDL y consume E/S | Congelamiento anticipado planificado |
| Tablas de solo inserción sin umbral de inserciones (antes de la 13) | Sin mapa de visibilidad; congelamiento masivo tardío | Versiones recientes; vacíos manuales |
| Tablas TOAST hinchadas | Espacio y lentitud ocultos | `toast.autovacuum_*` |
| Tablas particionadas sin `ANALYZE` del padre | Estimaciones pobres | `ANALYZE` programado |
| `autovacuum_naptime` alto con muchas bases | Visitas poco frecuentes | Reducirlo |
| `log_autovacuum_min_duration` por defecto (10 min) | Actividad invisible | Umbral bajo |

---

## 9. Resumen conceptual

- **Autovacuum** ejecuta `VACUUM` y `ANALYZE` automáticamente mediante un **lanzador** que visita cada base cada `autovacuum_naptime` (dando prioridad a las que tienen riesgo de reinicio circular) y **trabajadores** (hasta `autovacuum_max_workers`) que procesan las tablas pendientes de una base.
- Se activa por **filas muertas** (`threshold + scale_factor × filas`, con tope absoluto en la 18), por **inserciones** (13+), por **modificaciones** para `ANALYZE` y por **edad de congelamiento** (`autovacuum_freeze_max_age`, que actúa incluso con autovacuum desactivado).
- El **límite de coste** se **reparte** entre los trabajadores activos: más trabajadores sin más límite no aceleran el total; los valores por defecto son bajos para almacenamiento moderno.
- Casi todos los parámetros se pueden fijar **por tabla** (y por tabla TOAST), lo que permite tratar de forma específica las tablas grandes, de cola, de solo inserción y muy actualizadas.
- Autovacuum **se cancela** ante conflictos de bloqueo, salvo en los vacíos **para prevenir el reinicio circular**, que entonces bloquean las operaciones incompatibles.
- No analiza las **tablas particionadas** (padre) ni procesa las **temporales**.
- Su ajuste sigue una **metodología**: medir, eliminar retenciones del horizonte, ajustar umbrales por tabla, aumentar el límite de coste y los trabajadores, dar memoria, evitar cancelaciones y verificar; desactivarlo o sustituirlo por vacíos nocturnos son antipatrones.

---

## Referencias y documentación oficial

- [PostgreSQL — The Autovacuum Daemon](https://www.postgresql.org/docs/current/routine-vacuuming.html#AUTOVACUUM)
- [PostgreSQL — Automatic Vacuuming (parámetros)](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html)
- [PostgreSQL — CREATE TABLE: Storage Parameters (`autovacuum_*`, `toast.autovacuum_*`)](https://www.postgresql.org/docs/current/sql-createtable.html#SQL-CREATETABLE-STORAGE-PARAMETERS)
- [PostgreSQL — Resource Consumption: Cost-based Vacuum Delay](https://www.postgresql.org/docs/current/runtime-config-resource.html#RUNTIME-CONFIG-RESOURCE-VACUUM-COST)
- [PostgreSQL — `pg_stat_all_tables`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ALL-TABLES-VIEW)
- [PostgreSQL — Progress Reporting: VACUUM](https://www.postgresql.org/docs/current/progress-reporting.html#VACUUM-PROGRESS-REPORTING)
- [PostgreSQL — Error Reporting and Logging: `log_autovacuum_min_duration`](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [PostgreSQL 13 — Release Notes (vacío por inserciones)](https://www.postgresql.org/docs/release/13.0/)
- [PostgreSQL 18 — Release Notes (`autovacuum_vacuum_max_threshold`, `autovacuum_worker_slots`)](https://www.postgresql.org/docs/release/18.0/)

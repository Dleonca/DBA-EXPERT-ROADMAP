# Autovacuum por dentro

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** la arquitectura general de autovacuum (lanzador y trabajadores), las **fórmulas de activación**, el control de coste, los parámetros por tabla, la cancelación por conflictos de bloqueo, la metodología de ajuste y las consultas de diagnóstico se estudiaron en [S17D5](S17D5_AUTOVACUUM.md); las situaciones a escala, en [S24D3](S24D3_VACUUM_AVANZADO.md); el algoritmo de `VACUUM` que ejecutan los trabajadores, en [S30D1](S30D1_VACUUM_INTERNO.md). Este documento estudia la **implementación** de autovacuum (`autovacuum.c`): cómo el **lanzador** planifica las bases (lista de bases, intervalos, prioridad por riesgo de reinicio circular), cómo pide al *postmaster* que cree **trabajadores** y con qué límites; cómo un trabajador **elige** las tablas de su base (lectura de las estadísticas acumuladas, parámetros por tabla, tablas TOAST, comprobación justo antes de procesar), en qué **orden** y cómo se **coordinan** varios trabajadores en una misma base; el **reparto del coste** entre trabajadores; la **autocancelación** ante bloqueos y sus excepciones; la **dependencia** de las estadísticas acumuladas; las novedades de la 16, 17 y 18; y cómo **observar** al lanzador y a los trabajadores. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Autovacuum se configura con unos pocos parámetros, pero su comportamiento real depende de decisiones internas que no son evidentes:

- ¿Por qué una base con muchas tablas pequeñas "acapara" a los trabajadores?
- ¿Por qué, con tres trabajadores ocupados en tablas enormes, las tablas pequeñas y muy activas esperan horas?
- ¿Por qué aumentar `autovacuum_max_workers` no hace que la limpieza vaya más rápido?
- ¿Por qué tras un reinicio no programado autovacuum "olvida" las tablas que necesitaba limpiar?
- ¿Por qué ciertos vacíos no se cancelan nunca ante un `ALTER TABLE`?

Este documento responde siguiendo el código del lanzador y de los trabajadores.

---

## 2. Fundamentos y conceptos

### 2.1. El lanzador

| Aspecto | Detalle |
| --- | --- |
| Proceso | `autovacuum launcher`, uno por clúster, arrancado por el *postmaster* si `autovacuum = on` (o forzado para la prevención del reinicio circular aunque esté desactivado) |
| No se conecta a ninguna base | Lee la lista de bases y sus estadísticas globales (`datfrozenxid`, `datminmxid`) de la memoria compartida y de los catálogos compartidos |
| **Lista de bases** | Mantiene una lista ordenada con la próxima hora de visita de cada base |
| **Intervalo** | Intenta visitar **cada base** una vez cada **`autovacuum_naptime`** (1 min): con N bases, lanza un trabajador cada `naptime / N` aproximadamente |
| **Prioridad** | Si alguna base supera los límites de congelamiento (`autovacuum_freeze_max_age`, `autovacuum_multixact_freeze_max_age`), se visita **primero** (y de forma más agresiva cuanto mayor es el riesgo) |
| Bases sin actividad | Las bases sin estadísticas de actividad se visitan solo por riesgo de reinicio circular |
| Lanzar un trabajador | Pide al *postmaster* (`SendPostmasterSignal`) que cree un trabajador para una base concreta; si hay `autovacuum_max_workers` activos, espera |
| Sin trabajadores libres | Si todos están ocupados en tablas grandes, las demás bases esperan aunque su turno haya llegado |

### 2.2. El trabajador

| Paso | Detalle |
| --- | --- |
| 1. Conectar | A la base asignada, como superusuario de arranque (sin autenticación) |
| 2. **Leer las estadísticas** | Para cada tabla: `n_dead_tup`, `n_ins_since_vacuum`, `n_mod_since_analyze`, `last_*` de las estadísticas acumuladas ([S22D2](S22D2_VISTAS_ESTADISTICAS.md)) |
| 3. **Construir la lista** | Recorre `pg_class` (tablas, vistas materializadas, TOAST) y evalúa `relation_needs_vacanalyze()` con las fórmulas y los parámetros por tabla ([S17D5](S17D5_AUTOVACUUM.md), sección 2.2) |
| 4. Tablas TOAST | Se evalúan por separado con sus parámetros `toast.*`; se procesan como relaciones independientes |
| 5. Tablas temporales huérfanas | Elimina tablas temporales de sesiones que ya no existen (tras caídas), que impedirían avanzar `datfrozenxid` |
| 6. **Procesar** cada tabla | Antes de cada una, **vuelve a comprobar** (`table_recheck_autovac`) que sigue necesitándolo y que **ningún otro trabajador** la está procesando |
| 7. Fin | Al terminar la lista, sale; el lanzador lanzará otro trabajador en la próxima visita |

| Detalle | Consecuencia |
| --- | --- |
| Orden de la lista | Hasta la 17, el orden es el de `pg_class` (no por urgencia): una tabla urgente puede esperar a que el trabajador procese otras antes (hay propuestas de priorización en versiones recientes; confirmar en la documentación de la versión) |
| Varios trabajadores en la misma base | Cada uno construye su lista; se reparten las tablas porque cada trabajador anota en memoria compartida la que está procesando y los demás la saltan |
| Una tabla enorme | Ocupa a un trabajador durante horas; si hay pocas tablas grandes y muchos trabajadores, el resto procesa las pequeñas |

### 2.3. Reparto del coste

| Aspecto | Detalle |
| --- | --- |
| Límite global | `autovacuum_vacuum_cost_limit` (o `vacuum_cost_limit` si es −1; 200 por defecto) se **reparte** entre los trabajadores activos (`autovac_recalculate_workers_for_balance` en la 16+, antes `autovac_balance_cost`) |
| Consecuencia | Con 3 trabajadores, cada uno dispone de ~1/3 del límite: **aumentar `autovacuum_max_workers` no aumenta el ritmo total de E/S** de autovacuum, solo lo reparte |
| Tablas con parámetros de coste propios | Las tablas con `autovacuum_vacuum_cost_limit`/`_delay` por tabla **no** participan en el reparto: usan sus valores |
| Recarga | Desde la 16, los trabajadores aplican los cambios de los parámetros de coste en caliente |
| Espera por defecto | `autovacuum_vacuum_cost_delay` = 2 ms (desde la 12; antes 20 ms) |
| Ritmo máximo orientativo | Límite 200 cada 2 ms → ~100 000 unidades de coste/s; con lecturas (coste 2) ≈ 400 MB/s, con páginas ensuciadas (coste 20) ≈ 40 MB/s, **repartidos** entre todos los trabajadores |

### 2.4. Autocancelación ante bloqueos

| Situación | Comportamiento |
| --- | --- |
| Un proceso pide un bloqueo incompatible con el `SHARE UPDATE EXCLUSIVE` de un trabajador (por ejemplo, `ALTER TABLE`, `LOCK TABLE`, `TRUNCATE`, `CREATE INDEX` no concurrente) y espera más de `deadlock_timeout` | El detector de deadlocks ve que el bloqueante es un trabajador de autovacuum y le envía una **cancelación**: `canceling autovacuum task` |
| **Vacío anti-reinicio circular** (por `autovacuum_freeze_max_age`) | **No** se cancela: el otro proceso espera (en el registro: `automatic aggressive vacuum to prevent wraparound`) |
| Efecto acumulado | Una tabla con DDL o bloqueos frecuentes puede no completar nunca un autovacuum normal |
| `ANALYZE` de autovacuum | También cancelable |

### 2.5. Dependencia de las estadísticas acumuladas

| Hecho | Consecuencia |
| --- | --- |
| Autovacuum decide con `n_dead_tup`, `n_ins_since_vacuum`, `n_mod_since_analyze` | Sin `track_counts = on`, autovacuum no puede decidir (solo vacíos anti-reinicio) |
| Las estadísticas se **pierden tras una caída** o una parada inmediata ([S22D2](S22D2_VISTAS_ESTADISTICAS.md), sección 2.1) | Tras un reinicio no limpio, autovacuum no sabe qué tablas tenían filas muertas hasta que se acumulan de nuevo: conviene un `VACUUM ANALYZE` de las tablas importantes |
| `pg_stat_reset()` | Mismo efecto, provocado |
| Estimaciones | `n_dead_tup` es una estimación: las tablas TOAST y las actualizaciones masivas pueden estimarse mal |

---

## 3. Arquitectura y componentes

### 3.1. Límites de concurrencia

| Parámetro | Efecto |
| --- | --- |
| **`autovacuum_max_workers`** (3) | Trabajadores simultáneos en todo el clúster; hasta la 17 requiere reinicio |
| `autovacuum_worker_slots` (18) | *Slots* reservados al arrancar; `autovacuum_max_workers` puede cambiarse con recarga hasta ese número |
| Relación con `max_connections` | Los trabajadores tienen *slots* propios (no consumen conexiones de clientes) |
| `autovacuum_naptime` (1 min) | Intervalo objetivo de visita de cada base |
| `autovacuum_work_mem` | Memoria por trabajador para el almacén de TID |

### 3.2. Novedades recientes

| Versión | Cambio |
| --- | --- |
| 13 | Activación por **inserciones** (`autovacuum_vacuum_insert_threshold`, `_scale_factor`) |
| 14 | Modo de emergencia (`vacuum_failsafe_age`) también en autovacuum |
| 15 | Estadísticas en memoria compartida (sin *stats collector*) |
| 16 | Recarga en caliente de los parámetros de coste; anillo configurable (`vacuum_buffer_usage_limit`) |
| 17 | Almacén de TID compacto: menos pasadas de índices |
| 18 | `autovacuum_worker_slots` y `autovacuum_max_workers` sin reinicio; **`autovacuum_vacuum_max_threshold`** (tope absoluto del umbral, 100 M por defecto); `relallfrozen` en las decisiones por inserción; congelamiento anticipado; tiempos totales de vacío por tabla en `pg_stat_all_tables` |

---

## 4. Funcionamiento interno

### 4.1. Un minuto de autovacuum en un clúster con 3 bases

```text
t=0s    launcher: lista [erp @ t0, crm @ t0+20s, informes @ t0+40s]  (naptime 60 s / 3 bases)
t=0s    launcher → postmaster: trabajador para erp → W1 conecta a erp
        W1: lista = [pedidos (muertas 2,1M > umbral 2,0M), sesiones_web (muertas 40k > 10k), ...]
        W1: recheck pedidos → OK → VACUUM pedidos (tardará 40 min)
t=20s   launcher → trabajador para crm → W2: lista = [contactos] → 3 min
t=40s   launcher → trabajador para informes → W3: sin tablas que lo necesiten → sale
t=60s   launcher → trabajador para erp → W4... pero W1 ya está en erp: W4 construye su lista,
        salta pedidos (W1 la procesa) y empieza por sesiones_web
t=80s   crm: W2 sigue activo; max_workers=3 ocupado (W1, W2, W4) → el lanzador espera
```

### 4.2. Por qué una tabla pequeña y muy activa puede esperar

| Causa | Mecanismo |
| --- | --- |
| Todos los trabajadores ocupados en tablas grandes | El lanzador no puede crear más |
| La tabla está al final de la lista del trabajador de su base | Orden no por urgencia |
| Coste repartido entre muchos trabajadores | Cada uno va más lento |
| La tabla se procesó hace poco pero vuelve a acumular rápidamente | El umbral por defecto (20 % + 50) es demasiado alto para ella |

Soluciones: parámetros por tabla (umbrales absolutos bajos, coste propio que no se reparte), más trabajadores **y** más límite de coste global, y aligerar las tablas grandes (particionado).

---

## 5. Conceptos técnicos importantes

### 5.1. Observación del lanzador y los trabajadores

| Pregunta | Fuente |
| --- | --- |
| ¿Qué hacen los trabajadores ahora? | `pg_stat_activity` (`backend_type = 'autovacuum worker'`, `query` muestra `autovacuum: VACUUM app.pedidos` y `(to prevent wraparound)` si procede) |
| ¿Progreso? | `pg_stat_progress_vacuum` ([S30D1](S30D1_VACUUM_INTERNO.md), sección 5.1) |
| ¿Cuánto tarda cada tabla? | `log_autovacuum_min_duration` y su análisis ([S24D5](S24D5_LOGS.md), sección 3.1) |
| ¿Están todos ocupados? | Recuento frente a `autovacuum_max_workers` de forma sostenida |
| ¿Se cancela? | `canceling autovacuum task` en el registro |
| ¿Qué tablas esperan? | Umbral efectivo frente a contadores ([S17D5](S17D5_AUTOVACUUM.md), ejemplo 6.2) |
| ¿Cada cuánto se procesa una tabla? | `autovacuum_count`, `last_autovacuum`; en la 18, `total_autovacuum_time` |

### 5.2. Autovacuum frente a las tareas automáticas de Oracle

| Aspecto | PostgreSQL | Oracle ([S25D5](S25D5_SCHEDULER_MANTENIMIENTO.md)) |
| --- | --- | --- |
| Planificación | Continua, por umbrales, cada `naptime` | En ventanas de mantenimiento |
| Objetivo | Limpieza, congelamiento, estadísticas | Estadísticas y asesores (no hay limpieza de versiones) |
| Control de recursos | Coste repartido entre trabajadores | Resource Manager en la ventana |
| Prioridad por riesgo | Bases con riesgo de reinicio circular primero | Objetos con estadísticas más obsoletas primero |

---

## 6. Ejemplos ilustrativos

### 6.1. Trabajadores activos y tipo de vacío

```sql
SELECT pid, datname, now() - xact_start AS duracion, wait_event_type || ':' || wait_event AS espera,
       query
FROM   pg_stat_activity
WHERE  backend_type = 'autovacuum worker'
ORDER  BY xact_start;
```

```text
  pid  | datname |  duracion  |     espera       |                           query
-------+---------+------------+------------------+-------------------------------------------------------------
 61022 | erp     | 02:41:10   | Timeout:VacuumDelay | autovacuum: VACUUM app.historico (to prevent wraparound)
 61540 | erp     | 00:12:03   | IO:DataFileRead  | autovacuum: VACUUM ANALYZE app.pedidos
 61611 | crm     | 00:00:41   |                  | autovacuum: VACUUM pg_toast.pg_toast_20112
```

`Timeout:VacuumDelay` dominante en un vacío anti-reinicio de horas: el control de coste lo frena; valorar un `VACUUM` manual sin coste en horas valle o un límite propio para la tabla.

### 6.2. Saturación sostenida de trabajadores

```sql
-- Muestreo periódico (por ejemplo, con pg_cron cada minuto) a una tabla propia
INSERT INTO dba_mon.autovacuum_ocupacion
SELECT now(), count(*) FILTER (WHERE backend_type = 'autovacuum worker'),
       current_setting('autovacuum_max_workers')::int
FROM   pg_stat_activity;
```

Si la ocupación está al máximo la mayor parte del tiempo, hay trabajo pendiente acumulado.

### 6.3. Límite de coste global coherente con los trabajadores

```ini
autovacuum_max_workers = 6
autovacuum_vacuum_cost_limit = 2000     # repartido entre los 6: ~333 cada uno
autovacuum_vacuum_cost_delay = 2ms
autovacuum_naptime = 30s
```

### 6.4. Tabla pequeña y muy activa con coste propio

```sql
ALTER TABLE app.sesiones_web SET (
  autovacuum_vacuum_scale_factor = 0, autovacuum_vacuum_threshold = 5000,
  autovacuum_vacuum_cost_limit = 1000, autovacuum_vacuum_cost_delay = 0);   -- no participa en el reparto
```

### 6.5. Después de una caída: recuperar la información perdida

```bash
vacuumdb --all --analyze-only --jobs=4       # o VACUUM ANALYZE de las tablas más activas
```

### 6.6. Cancelaciones en el registro

```text
ERROR:  canceling autovacuum task
CONTEXT:  while scanning block 1203311 of relation "app.pedidos"
          automatic vacuum of table "erp.app.pedidos"
```

```bash
grep -c "canceling autovacuum task" /var/log/postgresql/postgresql-$(date +%F).log
```

---

## 7. Enfoque profesional DBA

- **Entender la planificación** del lanzador (visita de bases cada `naptime`, prioridad por riesgo de reinicio circular) y la elección de tablas de los trabajadores.
- **Recordar que el coste se reparte**: aumentar trabajadores exige aumentar el límite global; las tablas críticas pueden tener coste propio.
- **Vigilar la saturación** de trabajadores, las cancelaciones y las tablas que esperan.
- **Conocer la dependencia de las estadísticas** y compensar tras caídas o reinicios de contadores.
- **Aprovechar las novedades** de cada versión (recarga del coste en la 16, almacén de TID en la 17, trabajadores sin reinicio y tope de umbral en la 18).
- **Diseñar para autovacuum**: particionar tablas enormes, evitar DDL frecuente sobre tablas grandes.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Más trabajadores sin más límite de coste | Igual ritmo total, más lento por trabajador | Ajustar ambos |
| Cientos de bases en el clúster | Visitas espaciadas por base | `naptime` menor, más trabajadores |
| Tablas enormes que ocupan trabajadores durante horas | Inanición de tablas pequeñas | Coste propio, particionado |
| DDL frecuente | Autovacuum cancelado repetidamente | Revisar procesos |
| `track_counts = off` | Autovacuum ciego | Mantenerlo activado |
| Reinicio no limpio | Estadísticas perdidas | `VACUUM ANALYZE` posterior |
| `autovacuum = off` | Vacíos anti-reinicio igualmente, tarde y agresivos | Mantenerlo activado |

---

## 9. Resumen conceptual

- El **lanzador** mantiene una lista de bases y visita cada una cada **`autovacuum_naptime`**, priorizando las que tienen **riesgo de reinicio circular**; pide al *postmaster* trabajadores hasta **`autovacuum_max_workers`**.
- Cada **trabajador** se conecta a una base, lee las **estadísticas acumuladas**, construye la lista de tablas (incluidas TOAST) que superan sus umbrales, **vuelve a comprobar** antes de cada una y salta las que procesa otro trabajador.
- El **límite de coste** se **reparte** entre los trabajadores activos (salvo tablas con coste propio): más trabajadores no significa más ritmo total.
- Los trabajadores se **cancelan** ante bloqueos incompatibles tras `deadlock_timeout`, salvo los vacíos **anti-reinicio circular**.
- Autovacuum **depende** de las estadísticas acumuladas, que se pierden tras caídas.
- Las versiones recientes añaden activación por inserciones (13), recarga del coste (16), almacén de TID compacto (17) y trabajadores ajustables sin reinicio y tope de umbral (18).

---

## Referencias y documentación oficial

- [PostgreSQL 17 — The Autovacuum Daemon](https://www.postgresql.org/docs/17/routine-vacuuming.html#AUTOVACUUM)
- [PostgreSQL 17 — Automatic Vacuuming (parámetros)](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html)
- [PostgreSQL 17 — Storage Parameters (parámetros de autovacuum por tabla)](https://www.postgresql.org/docs/17/sql-createtable.html#SQL-CREATETABLE-STORAGE-PARAMETERS)
- [PostgreSQL 18 — Release Notes (cambios de autovacuum)](https://www.postgresql.org/docs/18/release-18.html)
- [PostgreSQL — código fuente: `src/backend/postmaster/autovacuum.c`](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/postmaster/autovacuum.c)

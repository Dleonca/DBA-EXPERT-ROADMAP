# Resolución de problemas de `VACUUM` y autovacuum

> **Etapa III — Rendimiento e internals. Mes 7 — Internals de PostgreSQL.**
> **Alcance de este documento:** integra lo estudiado sobre la limpieza en una **guía de diagnóstico**: `VACUUM` ([S17D4](S17D4_VACUUM.md), [S30D1](S30D1_VACUUM_INTERNO.md)), autovacuum ([S17D5](S17D5_AUTOVACUUM.md), [S30D2](S30D2_AUTOVACUUM.md)), situaciones avanzadas ([S24D3](S24D3_VACUUM_AVANZADO.md)), hinchazón ([S24D4](S24D4_BLOAT.md), [S30D3](S30D3_BLOAT.md)), congelamiento y reinicio circular ([S28D5](S28D5_WRAPAROUND.md), [S30D4](S30D4_FREEZE.md)) y el método general de diagnóstico ([S26D3](S26D3_DIAGNOSTICO.md)). Se organiza por **síntomas**: autovacuum **no se ejecuta**; se ejecuta pero **no da abasto**; se ejecuta pero **no elimina** nada; se **cancela**; **no termina** (lento, bloqueado, esperando); **falla** con errores; **perjudica** a la carga o a las réplicas; la **edad de XID** crece; y problemas de **`VACUUM FULL`** y de catálogos. Para cada síntoma: qué comprobar, con qué consulta, cuál es la causa interna y cómo actuar. Cierra con un **kit de consultas** y **casos completos**. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Los problemas de limpieza son los más frecuentes y característicos de la operación de PostgreSQL. Se manifiestan de forma indirecta —consultas que se vuelven lentas, disco que crece, réplicas que se retrasan, advertencias de reinicio circular— y sus causas suelen estar **lejos** del síntoma: una sesión olvidada en otra aplicación, un *slot* de replicación abandonado, un proceso que ejecuta DDL cada minuto, un índice de expresión cuya función falla.

Este documento propone un recorrido sistemático. El principio rector es el del método de diagnóstico ([S26D3](S26D3_DIAGNOSTICO.md)): **delimitar el síntoma**, **medir**, buscar la **causa interna** y actuar sobre ella, no solo sobre el efecto.

---

## 2. Fundamentos y conceptos

### 2.1. Árbol de síntomas

```text
¿Se ejecuta autovacuum en la tabla?  (last_autovacuum, autovacuum_count, pg_stat_activity)
 ├─ NO → §2.2 "No se ejecuta"
 └─ SÍ
     ├─ ¿Termina? (registro "automatic vacuum of table", duración)
     │   ├─ NO, se cancela        → §2.5
     │   ├─ NO, tarda muchísimo   → §2.6
     │   └─ NO, falla con ERROR   → §2.7
     └─ SÍ, termina
         ├─ ¿Elimina filas muertas? ("dead but not yet removable" alto) → NO → §2.4 horizonte
         ├─ ¿Llega a tiempo? (n_dead_tup crece entre ejecuciones)      → NO → §2.3 no da abasto
         └─ ¿Perjudica a la carga o a las réplicas?                    → §2.8
```

### 2.2. Autovacuum no se ejecuta

| Comprobación | Consulta / fuente | Causa | Acción |
| --- | --- | --- | --- |
| ¿Está activado? | `SHOW autovacuum; SHOW track_counts;` | Desactivado globalmente o sin contadores | Activarlo |
| ¿Desactivado en la tabla? | `SELECT reloptions FROM pg_class WHERE oid = 'x'::regclass` (`autovacuum_enabled = false`) | Desactivado a mano y olvidado | Reactivar |
| ¿Supera el umbral? | Umbral efectivo frente a `n_dead_tup`, `n_ins_since_vacuum` ([S17D5](S17D5_AUTOVACUUM.md), ejemplo 6.2) | Umbral proporcional demasiado alto para la tabla | Umbrales por tabla |
| ¿Contadores a cero? | `n_dead_tup = 0` en una tabla muy activa; `stats_reset` reciente | Caída o `pg_stat_reset()` ([S30D2](S30D2_AUTOVACUUM.md), sección 2.5) | `VACUUM ANALYZE` manual |
| ¿Trabajadores ocupados? | Todos los `autovacuum worker` activos durante horas | Capacidad insuficiente | Más trabajadores **y** más límite de coste; tablas grandes con coste propio |
| ¿Tabla temporal? | `relpersistence = 't'` | Autovacuum no procesa temporales | La aplicación debe limpiarlas |
| ¿Tabla particionada padre? | `relkind = 'p'` | No tiene datos; no se analiza automáticamente | `ANALYZE` del padre |

### 2.3. Se ejecuta pero no da abasto

| Señal | Causa interna | Acción |
| --- | --- | --- |
| `n_dead_tup` crece entre ejecuciones | Ritmo de generación mayor que el de limpieza | Umbrales menores (más frecuente), más coste |
| Ejecuciones de horas con `Timeout:VacuumDelay` dominante | Control de coste restrictivo; coste repartido entre trabajadores | Límite de coste mayor (global y por tabla) |
| `index scans` > 1 (≤ 16) | Almacén de TID insuficiente | `autovacuum_work_mem` hasta 1 GB, o actualizar a 17 |
| Muchos índices grandes | Cada pasada los recorre todos | Eliminar índices sin uso; `VACUUM (PARALLEL)` manual |
| Lecturas lentas (`IO:DataFileRead`) | Almacenamiento saturado | Capacidad de E/S, horarios, `BUFFER_USAGE_LIMIT` |
| Tabla enorme | Una ejecución dura más que el intervalo de acumulación | Particionado |

### 2.4. Se ejecuta pero no elimina nada

Señal: en el registro, `tuples: 0 removed, N remain, M are dead but not yet removable` con M alto, y `removable cutoff: X, which was N XIDs old`.

| Retención | Consulta | Acción |
| --- | --- | --- |
| Sesión con transacción antigua | `pg_stat_activity` ordenada por `age(backend_xmin)` | Terminarla; tiempos máximos ([S22D3](S22D3_SESIONES.md)) |
| Transacción preparada | `pg_prepared_xacts` | `COMMIT/ROLLBACK PREPARED` tras confirmar |
| *Slot* de replicación | `pg_replication_slots` (`xmin`, `catalog_xmin`, `active`) | Reactivar el consumidor o eliminar el *slot* |
| Réplica con `hot_standby_feedback` y consultas largas | `pg_stat_replication.backend_xmin` | Tiempos máximos en la réplica |
| Copia o `pg_dump` en curso | Sesión de la herramienta | Programar fuera de horas o desde una réplica |
| Catálogos que no se limpian | `catalog_xmin` de *slots* lógicos | Revisar la replicación lógica |

### 2.5. Se cancela

| Señal | Causa | Acción |
| --- | --- | --- |
| `ERROR: canceling autovacuum task` repetido en la misma tabla | Bloqueos incompatibles frecuentes (`ALTER TABLE`, `LOCK`, `TRUNCATE`, `CREATE INDEX` no concurrente, refrescos de vistas materializadas sin `CONCURRENTLY`) | Identificar el proceso (registro, auditoría de DDL), cambiar su patrón; `VACUUM` manual en una ventana |
| La tabla nunca completa un vacío y su edad crece | Lo anterior | Hasta que llegue el vacío anti-reinicio (que no se cancela, pero bloqueará el DDL) |

### 2.6. No termina (lento, bloqueado, esperando)

| Espera del trabajador | Significado | Acción |
| --- | --- | --- |
| `Timeout:VacuumDelay` | Control de coste | §2.3 |
| `IO:DataFileRead`/`Write` | E/S | Almacenamiento, horarios |
| `BufferPin` | Un vacío **agresivo** espera el bloqueo de limpieza de una página fijada por otra sesión (cursor abierto) ([S30D1](S30D1_VACUUM_INTERNO.md), sección 2.2) | Localizar la sesión (cursores abiertos, consultas largas) |
| `Lock:relation` | Espera un bloqueo de la tabla (lo tiene otra operación) | Ver `pg_locks` y `pg_blocking_pids` |
| Fase `truncating heap` prolongada | Truncado con interrupciones | `vacuum_truncate = false` |
| Fase `vacuuming indexes` muy larga | Índices enormes | Paralelismo, menos índices |
| Vacío anti-reinicio que bloquea un DDL | El DDL espera al vacío (que no se cancela) | Esperar o terminar el vacío solo si es seguro (volverá a lanzarse) |

### 2.7. Falla con errores

| Error (en el registro, `automatic vacuum of table ...`) | Causa | Acción |
| --- | --- | --- |
| `ERROR: could not read block N in file ...` / `invalid page` | Corrupción o problema de E/S | `amcheck`, `pg_checksums`, restauración del objeto ([S24D1](S24D1_MANTENIMIENTO_POSTGRESQL.md), ejemplo 6.5) |
| `ERROR: found xmin X from before relfrozenxid Y` / `uncommitted xmin ... needs to be frozen` | Corrupción de datos de visibilidad (históricamente, por errores de software o restauraciones incorrectas) | Investigar; actualizar a la última versión menor; `pg_surgery` (14+) solo con conocimiento profundo; copia y recreación |
| Error en una **función de un índice de expresión** o de un índice parcial (por ejemplo, función que ya no es inmutable o que falla con ciertos datos) | `VACUUM` evalúa expresiones de índices en algunas operaciones | Corregir la función o recrear el índice |
| `ERROR: multixact ... does not exist` | Corrupción de MultiXact | Actualizar; soporte experto |
| `canceling statement due to statement timeout` | `statement_timeout` fijado para el rol que ejecuta `VACUUM` manual | Desactivarlo en la sesión de mantenimiento |

Un `VACUUM` que **siempre** falla en la misma tabla impide que avance su `relfrozenxid`: es un camino directo al reinicio circular y debe tratarse con prioridad.

### 2.8. Perjudica a la carga o a las réplicas

| Síntoma | Causa | Acción |
| --- | --- | --- |
| Latencia de consultas durante los vacíos | E/S de autovacuum | Coste más conservador en las horas punta (cambiable en caliente en la 16+), anillo pequeño |
| Picos de WAL y retraso de réplicas | Congelamiento y poda masivos, imágenes completas | Escalonar, `wal_compression`, vacíos manuales en horas valle |
| Consultas canceladas en réplicas (`confl_snapshot`, `confl_lock`) | Limpieza y truncado reproducidos | `hot_standby_feedback` con tiempos máximos, `vacuum_truncate = false` ([S29D5](S29D5_RECOVERY_INTERNALS.md), sección 3.2) |
| Caché expulsada | Anillo grande en vacíos manuales | `BUFFER_USAGE_LIMIT` moderado |

### 2.9. Edad de XID creciente

Ver [S28D5](S28D5_WRAPAROUND.md) (sección 3.1). Lista rápida: horizonte retenido; transacciones preparadas; *slots*; **tablas temporales** de sesiones largas; vacíos que se **cancelan** o **fallan** en una tabla; capacidad insuficiente; tablas enormes sin congelar.

### 2.10. `VACUUM FULL` y catálogos

| Problema | Causa | Acción |
| --- | --- | --- |
| `VACUUM FULL` bloquea toda la aplicación | `ACCESS EXCLUSIVE` durante toda la operación | `pg_repack`/`pg_squeeze` |
| `VACUUM FULL` no reduce el tamaño | Las tuplas muertas aún son visibles para alguien (horizonte) y se copian | Despejar el horizonte antes |
| `VACUUM FULL` falla por espacio | Necesita el tamaño de la tabla y sus índices adicional | Espacio o alternativa por partes |
| Hinchazón de `pg_attribute`/`pg_class` | Creación y eliminación masiva de tablas temporales | Revisar la aplicación; `VACUUM` de catálogos; `VACUUM FULL` de catálogos solo en ventana ([S22D1](S22D1_CATALOGOS_POSTGRESQL.md), sección 4.1) |

---

## 3. Arquitectura y componentes

### 3.1. Kit de consultas de diagnóstico

```sql
-- 1. Configuración efectiva
SELECT name, setting, unit FROM pg_settings
WHERE  name LIKE 'autovacuum%' OR name LIKE 'vacuum%' OR name IN ('track_counts', 'maintenance_work_mem');

-- 2. Tablas candidatas y su situación
SELECT s.relid::regclass AS tabla, s.n_live_tup, s.n_dead_tup, s.n_ins_since_vacuum,
       s.last_autovacuum, s.last_vacuum, s.autovacuum_count,
       age(c.relfrozenxid) AS edad_xid, c.reloptions
FROM   pg_stat_user_tables s JOIN pg_class c ON c.oid = s.relid
ORDER  BY s.n_dead_tup DESC LIMIT 20;

-- 3. Trabajadores ahora
SELECT pid, datname, now() - xact_start AS duracion, wait_event_type, wait_event, query
FROM   pg_stat_activity WHERE backend_type = 'autovacuum worker';

-- 4. Progreso
SELECT * FROM pg_stat_progress_vacuum;

-- 5. Retenciones del horizonte (S28D5, ejemplo 6.3)

-- 6. Edad por base y tablas más antiguas (S28D5, ejemplos 6.1 y 6.2)
```

```bash
# 7. Registro de autovacuum: cancelaciones, errores, duraciones
grep -E "canceling autovacuum task|automatic (aggressive )?vacuum|ERROR" /var/log/postgresql/postgresql-*.log | tail -50
```

### 3.2. Configuración base para el diagnóstico

| Parámetro | Valor | Motivo |
| --- | --- | --- |
| `log_autovacuum_min_duration` | `0` o pocos segundos | Ver todas (o casi) las ejecuciones con su detalle |
| `track_io_timing` | `on` (tras medir su coste) | Tiempos de E/S en el registro de autovacuum |
| `log_lock_waits` | `on` | Ver qué bloquea a qué (incluido el DDL frente a autovacuum) |
| `track_cost_delay_timing` (18) | `on` | Tiempo de espera por el control de coste |

---

## 4. Funcionamiento interno

### 4.1. Caso: "la tabla de pedidos crece y las consultas empeoran cada semana"

| Paso | Observación | Conclusión |
| --- | --- | --- |
| 1 | `last_autovacuum` reciente, `autovacuum_count` alto | Se ejecuta |
| 2 | Registro: `tuples: 120 removed, 31203112 remain, 4120331 are dead but not yet removable`, `removable cutoff ... 38 millones de XIDs old` | No elimina: horizonte retenido |
| 3 | `pg_replication_slots`: *slot* lógico `cdc_antiguo`, `active = false`, `catalog_xmin` y `restart_lsn` de hace 3 semanas | Consumidor de CDC dado de baja sin eliminar el *slot* |
| 4 | Acción: confirmar con el equipo de integración y eliminar el *slot*; `VACUUM` de las tablas más afectadas; `pg_repack` donde la hinchazón heredada importe | — |
| 5 | Prevención: `max_slot_wal_keep_size`, alerta sobre *slots* inactivos | — |

### 4.2. Caso: "advertencias de reinicio circular en una base pequeña"

| Paso | Observación | Conclusión |
| --- | --- | --- |
| 1 | `age(datfrozenxid)` 1 500 M; las tablas de usuario tienen edades bajas | Algo que no es una tabla normal |
| 2 | La tabla más antigua: `pg_temp_31.tmp_trabajo`, edad 1 500 M | Tabla temporal de una sesión abierta desde hace semanas |
| 3 | `pg_stat_activity`: un proceso de un servidor de aplicaciones conectado desde hace 40 días que creó la tabla temporal al inicio | Conexión permanente de un *pool* sin vida máxima |
| 4 | Acción: terminar la sesión (la tabla temporal desaparece); `VACUUM` de la base para actualizar `datfrozenxid` | — |
| 5 | Prevención: vida máxima de las conexiones en el *pool* ([S22D4](S22D4_CONEXIONES.md)); vigilancia de tablas temporales antiguas | — |

### 4.3. Caso: "autovacuum de una tabla dura 6 horas"

| Paso | Observación | Conclusión |
| --- | --- | --- |
| 1 | `pg_stat_activity`: espera `Timeout:VacuumDelay` el 85 % del tiempo | Control de coste |
| 2 | 6 trabajadores activos con `autovacuum_vacuum_cost_limit = 200` | Cada uno con ~33 de límite |
| 3 | Registro: `index scans: 4` (versión 16) | Además, memoria insuficiente |
| 4 | Acción: `autovacuum_vacuum_cost_limit = 2000`, `autovacuum_work_mem = 1GB`, coste propio para la tabla; planificar la actualización a la 17 | — |

---

## 5. Conceptos técnicos importantes

### 5.1. Principios de actuación

| Principio | Detalle |
| --- | --- |
| Buscar la causa, no forzar más `VACUUM` | Un `VACUUM` manual no elimina nada si el horizonte está retenido |
| Primero el horizonte | Es la causa más frecuente de casi todos los síntomas |
| Medir antes de cambiar parámetros | Coste, memoria y trabajadores tienen efectos distintos |
| No usar `VACUUM FULL` como solución rutinaria | Bloqueos y espacio; alternativas en línea |
| Tratar los errores de vacío como urgentes | Bloquean el congelamiento |
| Prevenir con vigilancia | Alertas sobre horizonte, edad, cancelaciones, errores, saturación de trabajadores |

### 5.2. Problemas de limpieza: PostgreSQL frente a Oracle

| Problema de PostgreSQL | Equivalente aproximado en Oracle |
| --- | --- |
| Horizonte retenido por una transacción larga | *Undo* `ACTIVE` que crece; `ORA-01555` en consultas largas |
| Hinchazón | Espacio bajo la HWM ([S25D2](S25D2_SEGMENTOS.md)) |
| Reinicio circular | Sin equivalente práctico |
| Autovacuum que no da abasto | Sin equivalente (no hay limpieza de versiones) |
| Tablas temporales que bloquean el congelamiento | Sin equivalente |

---

## 6. Ejemplos ilustrativos

### 6.1. Tablas cuyo autovacuum se cancela (registro)

```bash
grep -A2 "canceling autovacuum task" /var/log/postgresql/postgresql-*.log \
 | grep -oE 'automatic vacuum of table "[^"]+"' | sort | uniq -c | sort -rn | head
```

### 6.2. Cursores y sesiones que fijan páginas

```sql
SELECT a.pid, a.usename, a.application_name, a.state, now() - a.state_change AS en_estado,
       (SELECT count(*) FROM pg_locks l WHERE l.pid = a.pid AND l.locktype = 'relation') AS relaciones_bloqueadas
FROM   pg_stat_activity a
WHERE  a.state LIKE 'idle in transaction%' ORDER BY a.state_change;
```

### 6.3. Errores de vacío por tabla

```bash
grep -B1 -A3 "ERROR" /var/log/postgresql/postgresql-*.log | grep -E "ERROR|automatic vacuum of table" | head -40
```

### 6.4. Vacío manual de diagnóstico sin coste

```sql
SET statement_timeout = 0;
SET maintenance_work_mem = '1GB';
VACUUM (VERBOSE, BUFFER_USAGE_LIMIT '256MB') app.pedidos;
```

La salida `VERBOSE` confirma si el problema es el horizonte (no elimina), la memoria (varias pasadas) o la E/S (velocidades de lectura).

### 6.5. Alertas mínimas de limpieza (orientativas)

| Alerta | Condición |
| --- | --- |
| Horizonte retenido | `max(age(backend_xmin))` > 10 M XID o transacción > 1 h |
| *Slot* inactivo | `active = false` durante > 1 h |
| Transacción preparada antigua | > 1 h |
| Edad de XID | > 500 M (aviso), > 1 000 M (crítico) |
| Cancelaciones de autovacuum | > N por hora en la misma tabla |
| Error de vacío | Cualquiera |
| Trabajadores saturados | 100 % durante > 1 h |
| Hinchazón estimada | Tablas grandes con > 50 % y creciente |

---

## 7. Enfoque profesional DBA

- **Diagnosticar por síntomas** con el árbol: no se ejecuta, no da abasto, no elimina, se cancela, no termina, falla, perjudica.
- **Comprobar primero el horizonte**, la causa más frecuente.
- **Usar el kit de consultas** y el registro de autovacuum con el detalle activado.
- **Actuar sobre la causa** (sesiones, *slots*, DDL, configuración, diseño) y no solo forzar vacíos.
- **Tratar con urgencia** los errores de vacío y la edad de XID creciente.
- **Configurar alertas preventivas** para cada uno de los síntomas.
- **Documentar los casos** resueltos como base de conocimiento del equipo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Forzar `VACUUM` con el horizonte retenido | Esfuerzo inútil | Despejar el horizonte |
| Aumentar trabajadores sin coste | Sin mejora | Ajustar ambos |
| Desactivar autovacuum en una tabla "problemática" | Hinchazón y reinicio circular | Ajustar, no desactivar |
| `pg_surgery` sin experiencia | Daño irreversible | Solo con conocimiento profundo y copia |
| Ignorar las cancelaciones | Tablas que nunca se limpian | Corregir el patrón de bloqueos |
| `log_autovacuum_min_duration` por defecto (10 min) | Falta de información | Valores bajos |

---

## 9. Resumen conceptual

- Los problemas de limpieza se diagnostican por **síntomas**: autovacuum **no se ejecuta** (desactivado, umbrales, contadores perdidos, trabajadores ocupados, temporales), **no da abasto** (coste, memoria, índices, tamaño), **no elimina** (horizonte retenido), **se cancela** (bloqueos), **no termina** (coste, E/S, `BufferPin`, truncado), **falla** (corrupción, funciones de índices) o **perjudica** (E/S, WAL, réplicas).
- El **horizonte retenido** (sesiones, transacciones preparadas, *slots*, réplicas, copias) es la causa más frecuente y debe comprobarse primero.
- Los **errores de vacío** y las **tablas temporales** de sesiones largas bloquean el congelamiento y llevan al reinicio circular.
- Un **kit de consultas** (configuración, tablas, trabajadores, progreso, retenciones, edad) y el **registro de autovacuum** detallado permiten diagnosticar con rapidez.
- La prevención se basa en **alertas** sobre horizonte, *slots*, edad, cancelaciones, errores, saturación e hinchazón, y en **diseño** (particionado, conexiones con vida máxima, DDL controlado).

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Routine Vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html)
- [PostgreSQL 17 — Automatic Vacuuming (parámetros)](https://www.postgresql.org/docs/17/runtime-config-autovacuum.html)
- [PostgreSQL 17 — Progress Reporting](https://www.postgresql.org/docs/17/progress-reporting.html)
- [PostgreSQL 17 — amcheck](https://www.postgresql.org/docs/17/amcheck.html) y [pg_surgery](https://www.postgresql.org/docs/17/pgsurgery.html)
- [PostgreSQL 17 — Error Reporting and Logging (`log_autovacuum_min_duration`)](https://www.postgresql.org/docs/17/runtime-config-logging.html)

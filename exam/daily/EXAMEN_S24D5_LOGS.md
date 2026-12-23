# Examen diario — Semana 24, Día 5: Logs

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 24, Día 5: *Logs*), `FUNDAMENTALS/S24D5_LOGS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de interpretación y operación):**
  - Severidades y su significado operativo.
  - Mensajes a vigilar por área (recuperación, *checkpoints*, archivado, congelamiento, bloqueos, memoria, conexiones, replicación, corrupción).
  - Códigos SQLSTATE por clase y su uso para agrupar y alertar.
  - Lectura de líneas de autovacuum y de *checkpoint*.
  - Control del volumen (muestreo, `auto_explain`, ajustes por rol).
  - Centralización y reglas de alerta con prioridad.
  - Investigación de un incidente; espacio y retención; revisión periódica.
  - Registro frente a auditoría (pgAudit); comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Configuración básica del registro (ya evaluada en la Semana 15, Día 4).
  - Mantenimiento de Oracle → Semana 25; auditoría y diagnóstico comparados → Semana 26.
  - WAL y *checkpoints* internos → Semana 29.
  - Copias y archivado → Semanas 40 y 41; replicación → Semana 44.
  - Observabilidad con Prometheus, Grafana y *logs* centralizados en práctica → Semana 60.

---

## Sección teórica

1. Explica qué implican `PANIC`, `FATAL` y `ERROR` en la operación y qué respuesta exige cada uno. ¿Por qué un `WARNING` debe revisarse siempre?

2. ¿Por qué es más fiable alertar por SQLSTATE que por el texto del mensaje? ¿Cómo se consigue que aparezca en cada línea?

3. ¿Qué secuencia de mensajes deja en el registro la actuación del *OOM killer* sobre una sesión y por qué se cortan todas las demás?

4. ¿Qué consecuencia tiene un fallo de archivado sostenido y qué mensaje aparecerá al final si no se corrige?

5. ¿Qué diferencia hay entre `checkpoint starting: wal` y `checkpoint starting: time`? ¿Qué indica que el primero sea frecuente?

6. Distingue los mensajes `40001`, `40P01` y `57014`. ¿Cuáles debe reintentar la aplicación?

7. ¿Qué mecanismos permiten estudiar la carga completa sin registrar todas las sentencias?

8. ¿Qué mensajes apuntan a corrupción o a un almacenamiento defectuoso y por qué son críticos?

9. ¿Por qué pgAudit cubre necesidades que `log_statement = 'all'` no cubre?

---

## Sección práctica

**Ejercicio 1. Interpretar autovacuum.**

```text
automatic vacuum of table "erp.app.pedidos": index scans: 5
  pages: 0 removed, 2100000 remain, 1980000 scanned (94.29% of total)
  tuples: 210000 removed, 71000000 remain, 9400000 are dead but not yet removable
  removable cutoff: 4410022, which was 22000000 XIDs old when operation ended
  system usage: CPU: user: 402.11 s, system: 88.40 s, elapsed: 9120.55 s
```

a) ¿Qué indica el porcentaje de páginas recorridas?
b) ¿Qué problema revelan las líneas `tuples` y `removable cutoff`?
c) ¿Qué indica `index scans: 5`?
d) ¿Fue útil esta ejecución de dos horas y media? Justifica.
e) ¿Qué harías primero y qué comprobarías después?

**Ejercicio 2. Interpretar un *checkpoint*.**

```text
checkpoint starting: wal
checkpoint complete: wrote 1310720 buffers (62.5%); write=41.300 s, sync=38.912 s, total=81.440 s;
  sync files=910, longest=9.870 s, average=0.042 s; distance=4190211 kB, estimate=4201090 kB
```

a) ¿Qué lo provocó?
b) ¿Qué sugiere `sync=38.9 s` con `longest=9.87 s`?
c) ¿Qué parámetro revisarías y qué efecto tendría?
d) ¿Qué comprobarías fuera de PostgreSQL?

**Ejercicio 3. Diagnóstico por mensajes.** Indica la causa probable, la prioridad y la acción:

a) `archive command failed with exit code 1`, repetido desde hace una hora.
b) `server process (PID 4182) was terminated by signal 9: Killed`.
c) `requested WAL segment 0000000100004A1B000000C2 has already been removed`.
d) 400 mensajes `28P01` en dos minutos desde una misma dirección.
e) `page verification failed, calculated checksum 4211 but expected 9087`.
f) `database "erp" must be vacuumed within 39000000 transactions`.
g) `temporary file: path "base/pgsql_tmp/…", size 21474836480`.

**Ejercicio 4. Diseño.** Diseña la explotación de los registros de una organización con 30 servidores.

a) ¿Qué formato, agente y retención propondrías?
b) Define seis reglas de alerta con su prioridad.
c) ¿Qué revisarías a diario, cada semana y tras cada despliegue?
d) ¿Cómo limitarías el volumen y los datos sensibles registrados?
e) ¿Cómo evitarías que un registro detallado olvidado llene el disco de datos?

**Ejercicio 5. Investigación y comparación.** A las 11:20 la aplicación devolvió errores durante cuatro minutos.

a) Describe los pasos de la investigación con los registros.
b) ¿Por qué te interesa el primer mensaje anómalo?
c) ¿Qué campos usarías para enlazar con sesiones y con `pg_stat_statements`?
d) ¿Qué registros externos correlacionarías?
e) Compara PostgreSQL y Oracle en registro principal, detalle por proceso, errores internos, planes de sentencias lentas y auditoría.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Reinicio de todos los procesos (alerta inmediata); fin de una sesión (vigilar patrones); sentencia abortada (tendencias). Los `WARNING` anticipan problemas graves: XID, intercalación, *checkpoints*. |
| T2 | No depende del idioma ni de la redacción y permite agrupar por clase. `%e` en `log_line_prefix`, o `csvlog`/`jsonlog`. |
| T3 | `terminated by signal 9: Killed` → `terminating any other active server processes` → recuperación automática. La memoria compartida puede ser inconsistente. |
| T4 | El WAL se acumula en `pg_wal` hasta llenar el volumen: `No space left on device` y `PANIC`. |
| T5 | Por volumen de WAL frente a por tiempo. `max_wal_size` pequeño para la carga. |
| T6 | Fallo de serialización y deadlock: reintentar la transacción; cancelación por tiempo máximo o por el DBA: investigar, no reintentar sin más. |
| T7 | `log_min_duration_sample` con `log_statement_sample_rate`, `log_transaction_sample_rate`, `auto_explain` con muestreo, ajustes por rol o temporales. |
| T8 | `invalid page`, fallo de suma de verificación, `could not read block`, `could not fsync`, `XX001`/`XX002`/`58030`: datos dañados que pueden propagarse a copias. |
| T9 | Clases y objetos concretos, registros estructurados, y sentencias dentro de funciones y SQL dinámico. |
| P1 | a) El mapa de visibilidad apenas permitió omitir páginas. b) Horizonte retenido: 9,4 M de filas no eliminables y un corte 22 M de XID antiguo. c) Memoria de TID insuficiente. d) Muy poco: eliminó 210.000 filas y dejó 9,4 M. e) Localizar quién retiene el horizonte y resolverlo; después repetir el vacío y ajustar la memoria. |
| P2 | a) El volumen de WAL (`max_wal_size`). b) Sincronización lenta: almacenamiento saturado o con problemas. c) `max_wal_size` (y `checkpoint_timeout`): *checkpoints* más espaciados y repartidos, a cambio de más tiempo de recuperación. d) Latencia de disco, otros procesos y errores en el SO o la cabina. |
| P3 | a) Crítica: destino lleno o inaccesible; corregir antes de que se llene `pg_wal`. b) Crítica: *OOM killer*; memoria y *overcommit*. c) Alta: la réplica necesita el archivo o reconstruirse; revisar *slots* o `wal_keep_size`. d) Alta: ataque o aplicación mal configurada; bloquear el origen. e) Crítica: corrupción; preservar, identificar el objeto y recuperar. f) Alta: riesgo de reinicio circular; quitar retenciones y vaciar. g) Media: 20 GB de temporal; revisar la consulta y `work_mem`. |
| P4 | a) `jsonlog`/`csvlog`, agente (Fluent Bit, Vector…) y 30–90 días centralizados. b) P. ej.: `PANIC`, `XX001`/`58030`, archivado y disco lleno (críticas); `53300`, XID, ráfaga `28P01` (altas). c) Errores nuevos por SQLSTATE; pgBadger; mensajes nuevos tras el cambio. d) Umbrales, muestreo y `log_parameter_max_length`. e) Volumen propio, alerta de crecimiento y reversión del ajuste. |
| P5 | a) Delimitar → primer error → sesiones → correlacionar → contexto (consultas y planes) → documentar. b) Suele ser la causa; el resto, consecuencias. c) `%p`, `%c`, `%a`, `%u`, `%h` y `%Q` (`query_id`). d) `journalctl`/`dmesg`, métricas, despliegues. e) Registro del servidor frente a *alert log*; mismo archivo frente a trazas; `PANIC`/`XX000` frente a `ORA-00600` con incidentes; `auto_explain` frente a SQL Monitor/AWR; pgAudit frente a auditoría unificada. |

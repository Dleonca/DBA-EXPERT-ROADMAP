# Registros de PostgreSQL en la operación y el mantenimiento

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** la **configuración** del registro del servidor —destinos, recolector, rotación, `log_line_prefix`, niveles de severidad, registro de sentencias y de eventos operativos, `jsonlog`, coste, seguridad y privacidad, pgBadger— se estudió en [S15D4](S15D4_LOGS.md). Este documento trata el **uso operativo** de los registros: la **revisión periódica** como tarea de mantenimiento; los **mensajes** que deben vigilarse y su significado (por severidad y por área: arranque y recuperación, *checkpoints*, WAL y archivado, autovacuum, bloqueos y deadlocks, temporales, conexiones y autenticación, replicación, corrupción y E/S); la lectura de las líneas de **autovacuum** y de ***checkpoint***; los **códigos SQLSTATE**; el control del **volumen** (muestreo de sentencias y transacciones, `auto_explain`); la **centralización** y las **alertas**; la gestión del **espacio** y la **retención**; la **correlación** con otras fuentes (`query_id`, `application_name`, sistema operativo); y la diferencia entre registro y auditoría con **pgAudit**. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

Configurar bien el registro es solo la mitad del trabajo. La otra mitad es **leerlo**: un registro que nadie revisa no detecta nada. En la operación diaria, los registros de PostgreSQL son la fuente principal para:

- **Detectar** problemas antes de que se conviertan en incidentes: archivado que falla, *checkpoints* demasiado frecuentes, autovacuum que no termina, errores de E/S.
- **Investigar** incidentes: qué pasó, en qué orden, qué sesión lo provocó.
- **Optimizar**: sentencias lentas, archivos temporales, esperas de bloqueo.
- **Mantener**: tendencias de errores, efectos de los cambios de configuración, comportamiento de autovacuum.
- **Seguridad**: fallos de autenticación, conexiones inesperadas.

Este documento convierte el registro en una herramienta de **mantenimiento**: qué buscar, cómo interpretarlo, cómo controlar su volumen y cómo automatizar su revisión.

---

## 2. Fundamentos y conceptos

### 2.1. Mensajes por severidad: qué significa cada nivel en la operación

| Severidad | Significado operativo | Acción |
| --- | --- | --- |
| **`PANIC`** | Error que obliga a reiniciar **todas** las sesiones (el *postmaster* reinicia los procesos y hace recuperación) | **Alerta inmediata** |
| **`FATAL`** | Error que termina **una sesión** (autenticación fallida, conexión rechazada, sesión terminada por un tiempo máximo o por el DBA) | Vigilar patrones y volumen |
| **`ERROR`** | Error que aborta una **sentencia** (sintaxis, violación de restricción, cancelación, deadlock) | Analizar tendencias y errores nuevos |
| `WARNING` | Situación anómala no fatal (por ejemplo, edad de XID, desajuste de intercalación, *checkpoints* frecuentes) | Revisar siempre |
| `LOG` | Información operativa (*checkpoints*, conexiones, autovacuum, sentencias lentas) | Base del análisis |

### 2.2. Mensajes a vigilar por área

| Área | Mensaje (extracto) | Significado |
| --- | --- | --- |
| **Arranque y recuperación** | `database system was not properly shut down; automatic recovery in progress` | Caída anterior: recuperación desde el WAL |
| | `server process (PID N) was terminated by signal 9: Killed` | Un proceso murió (a menudo, el *OOM killer* del SO): reinicio de todas las sesiones |
| | `terminating any other active server processes` | Consecuencia del anterior |
| ***Checkpoints*** | `checkpoints are occurring too frequently (N seconds apart)` + `HINT: Consider increasing the configuration parameter "max_wal_size"` | `max_wal_size` pequeño para la carga |
| | `checkpoint complete: wrote N buffers ...; write=..., sync=..., total=...` | Duración y volumen (`sync` alto: almacenamiento lento) |
| **WAL y archivado** | `archive command failed with exit code N` / `archiving write-ahead log file "..." failed too many times, will try again later` | El archivado falla: el WAL se acumula en `pg_wal` hasta llenar el volumen |
| | `could not write to file "pg_wal/xlogtemp..."` / `No space left on device` | Volumen lleno: el servidor se detiene (`PANIC`) |
| **Autovacuum y congelamiento** | `automatic vacuum of table "..."` (con detalle) | Ejecución (§3.1) |
| | `canceling autovacuum task` | Cancelado por un bloqueo |
| | `WARNING: database "x" must be vacuumed within N transactions` | Riesgo de reinicio circular |
| | `automatic aggressive vacuum to prevent wraparound` | Vacío forzoso |
| **Bloqueos** | `process N still waiting for ShareLock on transaction M after 1000.123 ms` | Espera larga de bloqueo (`log_lock_waits`) |
| | `deadlock detected` + `DETAIL: Process N waits for ...` | Deadlock con la descripción de las sesiones ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **Memoria y temporales** | `temporary file: path "...", size N` | Archivo temporal grande (`log_temp_files`): `work_mem` o la consulta |
| | `out of memory` + volcado de contextos | Agotamiento de memoria en una sesión |
| **Conexiones** | `FATAL: sorry, too many clients already` / `remaining connection slots are reserved` | Saturación de conexiones ([S22D4](S22D4_CONEXIONES.md)) |
| | `FATAL: password authentication failed for user "..."` | Credenciales incorrectas (¿ataque, aplicación mal configurada?) |
| | `FATAL: no pg_hba.conf entry for host ...` | Conexión desde un origen no permitido |
| | `terminating connection due to idle-in-transaction timeout` | Tiempo máximo aplicado ([S22D3](S22D3_SESIONES.md)) |
| **Replicación** | `canceling statement due to conflict with recovery` | Conflicto en una réplica ([S24D3](S24D3_VACUUM_AVANZADO.md)) |
| | `requested WAL segment ... has already been removed` | La réplica perdió segmentos necesarios: hay que reconstruirla o recuperar del archivo |
| | `replication slot "..." ... inactive` (y crecimiento de `pg_wal`) | *Slot* inactivo reteniendo WAL |
| **Corrupción y E/S** | `invalid page in block N of relation ...` | Página corrupta |
| | `page verification failed, calculated checksum X but expected Y` | Fallo de suma de verificación |
| | `could not read block N in file "...": read only 0 of 8192 bytes` | Archivo truncado o problema de E/S |
| | `could not fsync file` | Problema grave de almacenamiento: el servidor entra en `PANIC` (comportamiento seguro desde la 12) |

### 2.3. Códigos SQLSTATE

| Clase | Significado | Ejemplos |
| --- | --- | --- |
| `08` | Excepciones de conexión | `08006` (fallo de conexión), `08P01` (violación del protocolo) |
| `23` | Violación de restricción | `23505` (único), `23503` (clave foránea), `23502` (NOT NULL) |
| `25` | Estado de transacción inválido | `25P02` (transacción abortada), `25P03` (tiempo de `idle in transaction`) |
| `28` | Autorización | `28P01` (contraseña incorrecta), `28000` (autorización inválida) |
| `40` | Reversión de transacción | **`40001`** (fallo de serialización), **`40P01`** (deadlock) |
| `42` | Sintaxis o permisos | `42501` (privilegios insuficientes), `42P01` (tabla inexistente) |
| `53` | Recursos insuficientes | `53100` (disco lleno), `53200` (memoria), `53300` (demasiadas conexiones) |
| `57` | Intervención del operador | `57014` (cancelación: `statement_timeout` o `pg_cancel_backend`), `57P01` (terminación por el administrador) |
| `58` | Error del sistema | `58030` (error de E/S) |
| `XX` | Error interno | `XX000`, **`XX001`** (datos corruptos), `XX002` (índice corrupto) |

Con `%e` en `log_line_prefix` (o en `csvlog`/`jsonlog`) el código aparece en cada línea, lo que permite **agrupar** y **alertar** por clase de forma fiable, independientemente del idioma de los mensajes (`lc_messages`).

---

## 3. Arquitectura y componentes

### 3.1. Lectura de una línea de autovacuum

```text
LOG:  automatic vacuum of table "erp.app.movimientos": index scans: 1
        pages: 0 removed, 1048576 remain, 210334 scanned (20.06% of total)
        tuples: 3120044 removed, 98100233 remain, 412000 are dead but not yet removable
        removable cutoff: 88123004, which was 1840221 XIDs old when operation ended
        frozen: 18233 pages from table (1.74% of total) had 1022331 tuples frozen
        index scan needed: 160221 pages from table (15.28% of total) had 3120044 dead item identifiers removed
        index "movimientos_pkey": pages: 412003 in total, 0 newly deleted, 1022 currently deleted, 1022 reusable
        avg read rate: 41.229 MB/s, avg write rate: 18.112 MB/s
        buffer usage: 402331 hits, 210004 misses, 92231 dirtied
        WAL usage: 312004 records, 90122 full page images, 512334112 bytes
        system usage: CPU: user: 12.41 s, system: 3.12 s, elapsed: 39.80 s
```

| Dato | Lectura |
| --- | --- |
| `scanned (20.06% of total)` | El mapa de visibilidad permitió omitir el 80 % de las páginas |
| `412000 are dead but not yet removable` + `1840221 XIDs old` | Una transacción de hace casi 2 millones de XID retiene el horizonte: buscarla |
| `frozen` | Trabajo de congelamiento oportunista |
| `index scans: 1` | Una sola pasada de índices: memoria suficiente |
| `avg read/write rate`, `elapsed` | Rendimiento (comparar con otras ejecuciones) |
| `WAL usage ... full page images` | WAL generado (impacto en réplicas y archivado) |

### 3.2. Lectura de una línea de *checkpoint*

```text
LOG:  checkpoint starting: wal
LOG:  checkpoint complete: wrote 412331 buffers (19.7%); 0 WAL file(s) added, 12 removed, 31 recycled;
      write=268.112 s, sync=1.204 s, total=269.880 s; sync files=402, longest=0.211 s, average=0.003 s;
      distance=1612331 kB, estimate=1702114 kB; lsn=4A/1B2C3D40, redo lsn=4A/0F00A1B8
```

| Dato | Lectura |
| --- | --- |
| `starting: wal` | Provocado por el volumen de WAL (`max_wal_size`), no por tiempo (`time`): si es frecuente, `max_wal_size` es pequeño |
| `write=268 s` | Escritura repartida según `checkpoint_completion_target` |
| `sync=1.2 s`, `longest` | Sincronización: valores altos indican almacenamiento lento |
| `distance`, `estimate` | WAL entre *checkpoints* |

### 3.3. Control del volumen

| Mecanismo | Uso |
| --- | --- |
| `log_min_duration_statement` | Umbral de sentencias lentas (todas las que lo superan) |
| **`log_min_duration_sample`** + **`log_statement_sample_rate`** (13+) | Registrar solo una **muestra** de las sentencias que superan un umbral menor |
| `log_transaction_sample_rate` (12+) | Registrar todas las sentencias de una fracción de las transacciones (para estudiar el comportamiento completo de una aplicación) |
| `log_parameter_max_length`, `log_parameter_max_length_on_error` (13+) | Limitar el tamaño de los parámetros registrados (y no registrarlos si contienen datos sensibles) |
| **`auto_explain`** (`auto_explain.log_min_duration`, `log_analyze`, `sample_rate`) | Registrar los **planes** de las sentencias lentas, con muestreo para limitar el coste |
| Ajustes por rol o base | `ALTER ROLE informes SET log_min_duration_statement = '5s'` |
| Ajuste temporal | Aumentar el detalle durante una investigación y revertirlo ([S15D4](S15D4_LOGS.md), sección 6.5) |

### 3.4. Centralización y alertas

| Componente | Función |
| --- | --- |
| Formato estructurado (`jsonlog` 15+, `csvlog`) | Análisis fiable sin depender de expresiones regulares sobre texto libre |
| Agente (Fluent Bit, Vector, Filebeat, Promtail, rsyslog) | Lee los archivos y los envía |
| Plataforma (Elasticsearch/OpenSearch, Loki, Splunk, servicios en la nube) | Búsqueda, paneles, retención |
| **Alertas** | Reglas sobre severidad, SQLSTATE y patrones |
| **pgBadger** | Informes periódicos (diarios, semanales) e incrementales ([S15D4](S15D4_LOGS.md), sección 3.4) |

| Regla de alerta orientativa | Prioridad |
| --- | --- |
| Cualquier `PANIC` | Crítica |
| SQLSTATE `XX001`, `XX002`, `58030`, mensajes de suma de verificación | Crítica |
| Fallos de archivado | Crítica |
| `No space left on device` / `53100` | Crítica |
| Advertencias de reinicio circular | Alta |
| `too many clients` / `53300` | Alta |
| Ráfaga de `28P01` desde un mismo origen | Alta (posible ataque) |
| `requested WAL segment ... has already been removed` | Alta |
| Deadlocks (`40P01`) por encima del nivel habitual | Media |
| `checkpoints are occurring too frequently` | Media |
| Aumento de `57014` (cancelaciones por tiempo máximo) | Media |

---

## 4. Funcionamiento interno

### 4.1. Investigación de un incidente con los registros

| Paso | Uso del registro |
| --- | --- |
| 1. Delimitar | Mensajes en la ventana del incidente (con zona horaria coherente) |
| 2. Primer error | El primer mensaje anómalo suele ser la causa; los siguientes, consecuencias |
| 3. Identificar sesiones | `%p` (pid), `%c` (id de sesión), `%a` (aplicación), `%u`, `%d`, `%h`, `%Q` (`query_id`) |
| 4. Correlacionar | Con el registro del SO (`journalctl`, `dmesg`: *OOM killer*, errores de disco), con el monitoreo (CPU, E/S), con los despliegues y cambios |
| 5. Contexto | `pg_stat_statements` (por `query_id`), los planes de `auto_explain` |
| 6. Documentar | Extractos en el informe del incidente |

### 4.2. Espacio y retención

| Riesgo | Prevención |
| --- | --- |
| Registros en el mismo volumen que los datos | Volumen propio para `log_directory` ([S15D4](S15D4_LOGS.md), sección 3.3) |
| Registro detallado olvidado tras una investigación | Revertir; alertas de crecimiento del volumen |
| Retención local excesiva | Rotación cíclica o limpieza programada ([S22D5](S22D5_JOBS.md)) |
| Retención insuficiente para investigar | Centralización con retención acordada (por ejemplo, 30–90 días o según normativa) |

---

## 5. Conceptos técnicos importantes

### 5.1. Revisión periódica como tarea de mantenimiento

| Frecuencia | Revisión |
| --- | --- |
| Continua (alertas) | Mensajes críticos y altos (§3.4) |
| Diaria | Errores nuevos o en aumento (agrupados por SQLSTATE y mensaje); `FATAL` de autenticación; archivos temporales grandes; cancelaciones |
| Semanal | Informe de pgBadger: sentencias lentas y frecuentes, *checkpoints*, autovacuum (duración, cancelaciones, filas no eliminables), bloqueos, conexiones |
| Tras cada cambio | Mensajes nuevos tras un despliegue, un cambio de configuración o una actualización |

### 5.2. Registro frente a auditoría: pgAudit

| Aspecto | Registro del servidor | **pgAudit** |
| --- | --- | --- |
| Objetivo | Operación y diagnóstico | **Auditoría** (quién accedió a qué) |
| Granularidad | `log_statement` (`ddl`, `mod`, `all`) | Clases (`READ`, `WRITE`, `DDL`, `ROLE`, `FUNCTION`, `MISC`) y **por objeto** (mediante un rol de auditoría) |
| Formato | Texto de la sentencia | Registros `AUDIT:` estructurados (tipo, clase, comando, objeto, sentencia) |
| Sentencias dentro de funciones y SQL dinámico | No se ven | Se registran |
| Instalación | — | Extensión (`shared_preload_libraries = 'pgaudit'`) |
| Equivalente en Oracle | — | Auditoría unificada ([S21D5](S21D5_AUDITORIA.md)) |

Los registros de auditoría deben enviarse fuera del servidor y protegerse frente a los administradores auditados, igual que en Oracle.

### 5.3. Registros de PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Registro principal | Registro del servidor (eventos, errores, sentencias según configuración) | Registro de alertas (eventos de la instancia) ([S19D5](S19D5_ALERT_LOG.md)) |
| Detalle por proceso | En el mismo registro | Archivos de traza |
| Errores internos | `PANIC`, `XX000`; volcados del SO | `ORA-00600` con incidentes y paquetes IPS |
| Planes de sentencias lentas | `auto_explain` | SQL Monitor, AWR (con licencia) |
| Auditoría | pgAudit (extensión) | Auditoría unificada (nativa) |
| Consulta con SQL | `pg_read_file` (privilegios) o carga de `csvlog` en una tabla | `V$DIAG_ALERT_EXT` |

---

## 6. Ejemplos ilustrativos

### 6.1. Prefijo con SQLSTATE y `query_id`

```ini
# postgresql.conf (fragmento)
log_line_prefix = '%m [%p] %q%u@%d app=%a client=%h sqlstate=%e qid=%Q '
compute_query_id = on
```

### 6.2. Muestreo de sentencias y planes

```ini
log_min_duration_statement = 2000          # todas las de más de 2 s
log_min_duration_sample    = 200           # muestra de las de más de 200 ms...
log_statement_sample_rate  = 0.05          # ...el 5 %
shared_preload_libraries   = 'pg_stat_statements,auto_explain'
auto_explain.log_min_duration = '3s'
auto_explain.log_analyze      = on
auto_explain.log_buffers      = on
auto_explain.sample_rate      = 0.2
auto_explain.log_format       = 'json'
```

`auto_explain.log_analyze` mide el tiempo de cada nodo del plan en todas las sentencias afectadas por el muestreo, con un coste apreciable: se usa con `sample_rate` y un umbral alto.

### 6.3. Errores del día agrupados por código (con `jsonlog`)

```bash
jq -r 'select(.error_severity == "ERROR" or .error_severity == "FATAL") | [.state_code, .message] | @tsv' \
   /var/log/postgresql/postgresql-2026-12-11.json \
 | sort | uniq -c | sort -rn | head -20
```

```text
  4120  57014  canceling statement due to statement timeout
   812  23505  duplicate key value violates unique constraint "pedidos_ref_externa_key"
   201  28P01  password authentication failed for user "app_batch"
    14  40P01  deadlock detected
```

### 6.4. Cargar el registro CSV en una tabla para analizarlo con SQL

```sql
CREATE TABLE dba_mon.postgres_log (
  log_time timestamptz, user_name text, database_name text, process_id int, connection_from text,
  session_id text, session_line_num bigint, command_tag text, session_start_time timestamptz,
  virtual_transaction_id text, transaction_id bigint, error_severity text, sql_state_code text,
  message text, detail text, hint text, internal_query text, internal_query_pos int, context text,
  query text, query_pos int, location text, application_name text, backend_type text,
  leader_pid int, query_id bigint);
COPY dba_mon.postgres_log FROM '/var/log/postgresql/postgresql-2026-12-11.csv' WITH (FORMAT csv);
```

(Las columnas del formato CSV dependen de la versión: se toman de la documentación de la versión instalada.)

### 6.5. Informe incremental de pgBadger

```bash
pgbadger --incremental --outdir /var/www/pgbadger/erp /var/log/postgresql/postgresql-*.json
```

### 6.6. Detectar el *OOM killer* en el SO

```bash
journalctl -k --since "2026-12-11 10:00" | grep -i -E "out of memory|killed process"
```

```text
kernel: Out of memory: Killed process 48211 (postgres) total-vm:..., anon-rss:31.2GB
```

Correlación con el registro de PostgreSQL: `server process (PID 48211) was terminated by signal 9: Killed` y la recuperación posterior. La prevención pasa por la configuración de memoria ([S15D2](S15D2_MEMORIA.md)) y `vm.overcommit_memory = 2` en servidores dedicados.

### 6.7. pgAudit para una tabla sensible

```sql
-- postgresql.conf: shared_preload_libraries = '...,pgaudit'; pgaudit.role = 'auditor'
CREATE EXTENSION pgaudit;
CREATE ROLE auditor NOLOGIN;
GRANT SELECT, UPDATE ON app.medios_pago TO auditor;     -- se auditan esas operaciones sobre esa tabla
ALTER SYSTEM SET pgaudit.log = 'ddl, role';              -- además, DDL y cambios de roles para todos
SELECT pg_reload_conf();
```

```text
LOG:  AUDIT: OBJECT,1,1,READ,SELECT,TABLE,app.medios_pago,"SELECT numero FROM app.medios_pago WHERE cliente_id = $1",<not logged>
```

---

## 7. Enfoque profesional DBA

- **Revisar los registros periódicamente** como tarea de mantenimiento: alertas continuas, revisión diaria de errores, informe semanal de pgBadger, revisión tras cada cambio.
- **Conocer los mensajes críticos** por área y su significado, y los **códigos SQLSTATE** para agrupar y alertar.
- **Leer** las líneas de autovacuum y de *checkpoint* para diagnosticar limpieza, horizonte, WAL y almacenamiento.
- **Controlar el volumen** con muestreo de sentencias y `auto_explain` muestreado.
- **Centralizar** con formatos estructurados y **alertar** sobre los patrones críticos.
- **Gestionar el espacio** y la retención de los registros.
- **Correlacionar** con el sistema operativo, el monitoreo y los cambios.
- **Separar auditoría de registro** con pgAudit cuando la normativa lo exija.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Registros que nadie revisa | Problemas detectados tarde | Alertas y revisión periódica |
| Alertas sobre texto de mensajes en un idioma | Fallan al cambiar `lc_messages` o de versión | SQLSTATE y formatos estructurados |
| `log_statement = 'all'` permanente | Volumen enorme, coste, datos sensibles | Muestreo o pgAudit |
| `auto_explain.log_analyze` sin muestreo | Sobrecarga | `sample_rate`, umbral alto |
| Ignorar fallos de archivado | Volumen de WAL lleno y servidor detenido | Alerta crítica |
| Ignorar "dead but not yet removable" | Hinchazón progresiva | Buscar el horizonte |
| Registros en el volumen de datos | Llenado del volumen | Volumen propio |
| Parámetros de sentencias con datos personales | Exposición | `log_parameter_max_length`, revisar la política |
| Sin `%e` ni `%Q` en el prefijo | Análisis y correlación difíciles | Prefijo completo o `jsonlog` |
| Investigar sin el registro del SO | Causas fuera de PostgreSQL ignoradas | `journalctl`, `dmesg` |

---

## 9. Resumen conceptual

- El registro del servidor es una herramienta de **mantenimiento**: debe **revisarse** con alertas continuas, revisiones diarias y semanales y tras cada cambio.
- Los mensajes críticos se agrupan por **severidad** (`PANIC`, `FATAL`, `ERROR`, `WARNING`, `LOG`) y por **área**: recuperación, *checkpoints*, WAL y archivado, autovacuum y congelamiento, bloqueos, memoria, conexiones, replicación, corrupción y E/S.
- Los **códigos SQLSTATE** (`%e`) permiten agrupar y alertar de forma fiable; `query_id` (`%Q`) correlaciona con `pg_stat_statements`.
- Las líneas de **autovacuum** y de ***checkpoint*** contienen el diagnóstico de la limpieza, el horizonte, el WAL y el almacenamiento.
- El volumen se controla con **muestreo** de sentencias y transacciones y con **`auto_explain`** muestreado.
- La **centralización** con formatos estructurados, las **alertas**, la gestión del **espacio** y la **correlación** con el sistema operativo completan la operación; **pgAudit** cubre la auditoría.

---

## Referencias y documentación oficial

- [PostgreSQL 17 — Error Reporting and Logging](https://www.postgresql.org/docs/17/runtime-config-logging.html)
- [PostgreSQL 17 — PostgreSQL Error Codes (SQLSTATE)](https://www.postgresql.org/docs/17/errcodes-appendix.html)
- [PostgreSQL 17 — auto_explain](https://www.postgresql.org/docs/17/auto-explain.html)
- [PostgreSQL 17 — Log File Maintenance](https://www.postgresql.org/docs/17/logfile-maintenance.html)
- [pgAudit — documentación](https://github.com/pgaudit/pgaudit)
- [pgBadger — documentación](https://pgbadger.darold.net/documentation.html)

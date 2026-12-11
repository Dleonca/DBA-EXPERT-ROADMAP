# Registros (*logs*) del servidor PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia el **registro del servidor** de PostgreSQL: los **destinos** (`stderr`, `csvlog`, `jsonlog`, `syslog`, `eventlog`) y el **recolector de registros** (`logging_collector`), la **ubicación, nombre y rotación** de los archivos, el **prefijo de línea** (`log_line_prefix`) y sus códigos, los **niveles de severidad** y qué se registra (`log_min_messages`, `log_min_error_statement`), el registro de **sentencias** (`log_statement`, `log_min_duration_statement`, muestreo, parámetros de las sentencias), de **eventos operativos** (conexiones, *checkpoints*, autovacuum, esperas de bloqueo, archivos temporales, conflictos de recuperación, progreso del arranque), la **verbosidad** de los errores, la integración con **`journald`** y sistemas centralizados, el **análisis** de registros (pgBadger), y las consideraciones de **seguridad y privacidad** (datos sensibles en los registros, auditoría con pgAudit frente a `log_statement`). Los procesos del servidor y `systemd` se estudiaron en [S14D4](S14D4_PG_CTL_SYSTEMD.md); la ubicación de los archivos en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md); el sistema de configuración en [S15D1](S15D1_POSTGRESQL_CONF.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

El **registro del servidor** (*server log*) es la principal fuente de información sobre lo que ocurre dentro de PostgreSQL: errores, arranques y paradas, recuperaciones, *checkpoints*, actividad de autovacuum, conexiones, sentencias lentas, esperas de bloqueo, deadlocks, archivos temporales, problemas de replicación. Muchas de las técnicas de diagnóstico estudiadas en semanas anteriores dependen de él: los planes de `auto_explain` ([S13D1](S13D1_SQL_TUNING_BASICO.md)), los deadlocks ([S11D5](S11D5_LOCKS_DEADLOCKS.md)), los errores de conexión ([S15D3](S15D3_CONEXIONES.md)).

Una configuración de registros profesional equilibra tres objetivos:

| Objetivo | Riesgo si se descuida |
| --- | --- |
| **Información suficiente** para diagnosticar incidentes, incluso después de que ocurran | Incidentes imposibles de explicar ("anoche fue lento, pero no sabemos por qué") |
| **Volumen controlado** | Discos llenos, E/S adicional, registros imposibles de analizar |
| **Seguridad y privacidad** | Contraseñas, datos personales o de negocio expuestos en archivos de texto con acceso más amplio que la base |

Los valores por defecto de PostgreSQL registran poco: en producción hay que configurar explícitamente qué registrar, con qué formato y dónde.

---

## 2. Fundamentos y conceptos

### 2.1. Niveles de severidad

| Nivel | Uso |
| --- | --- |
| `DEBUG5` … `DEBUG1` | Información de depuración (muy voluminosa) |
| `INFO` | Información solicitada explícitamente por el usuario (por ejemplo, `VACUUM VERBOSE`) |
| `NOTICE` | Avisos útiles para el usuario (por ejemplo, truncado de identificadores) |
| `WARNING` | Advertencias (por ejemplo, `COMMIT` fuera de una transacción) |
| **`LOG`** | Información para el administrador (*checkpoints*, conexiones, sentencias registradas) |
| **`ERROR`** | Error que aborta la sentencia actual |
| **`FATAL`** | Error que termina la **sesión** |
| **`PANIC`** | Error que obliga a reiniciar **todos** los procesos del servidor |

Parámetros que controlan qué se registra por severidad:

| Parámetro | Función | Por defecto |
| --- | --- | --- |
| **`log_min_messages`** | Nivel mínimo de los mensajes que van al registro del servidor | `warning` |
| **`log_min_error_statement`** | Nivel mínimo a partir del cual se registra también la **sentencia** que causó el mensaje | `error` |
| `client_min_messages` | Nivel mínimo de los mensajes que se envían al **cliente** | `notice` |

Nota: `LOG` se sitúa por encima de `ERROR` en la escala del registro del servidor (se registra siempre que `log_min_messages` sea `warning` o inferior), pero por debajo de `NOTICE` para el cliente.

### 2.2. Destinos y recolector

| Parámetro | Función |
| --- | --- |
| **`log_destination`** | `stderr` (por defecto), `csvlog`, **`jsonlog`** (15+), `syslog`, `eventlog` (Windows); admite varios a la vez |
| **`logging_collector`** | Si está activo (contexto `postmaster`), un proceso **recolector** captura la salida y la escribe en archivos con rotación; necesario para `csvlog` y `jsonlog` |
| `log_directory` | Directorio de los archivos (relativo a `PGDATA` o absoluto) |
| `log_filename` | Patrón del nombre con códigos de `strftime` (`postgresql-%Y-%m-%d_%H%M%S.log`) |
| `log_file_mode` | Permisos de los archivos (`0600`) |
| `log_rotation_age`, `log_rotation_size` | Rotación por tiempo y por tamaño |
| `log_truncate_on_rotation` | Sobrescribir (en lugar de añadir) cuando el nombre se repite: permite retención circular (por ejemplo, un archivo por día de la semana) |
| `syslog_facility`, `syslog_ident` | Configuración para `syslog` |

| Configuración | Ventajas | Inconvenientes |
| --- | --- | --- |
| `stderr` **sin** recolector (con `systemd`) | Todo va a `journald`; integración con las herramientas del sistema | Rotación y retención de `journald`; sin CSV/JSON |
| `stderr` **con** recolector (habitual en paquetes PGDG) | Archivos propios con rotación; no se pierden mensajes bajo carga | Gestión de la retención por el DBA |
| **`jsonlog`** o `csvlog` con recolector | Formato estructurado, fácil de enviar a sistemas centralizados y de analizar | Algo más de volumen |
| `syslog` | Integración con la infraestructura de registros | `syslog` puede **perder mensajes** bajo carga y trunca líneas largas |

### 2.3. Prefijo de línea

**`log_line_prefix`** define la información que precede a cada línea en el formato `stderr` (en `csvlog` y `jsonlog`, los campos ya son estructurados):

| Código | Contenido |
| --- | --- |
| `%m` | Marca de tiempo con milisegundos |
| `%n` | Marca de tiempo como época Unix con milisegundos |
| `%p` | PID del proceso |
| `%u` | Usuario |
| `%d` | Base de datos |
| `%a` | `application_name` |
| `%h` / `%r` | Host del cliente / host y puerto |
| `%c` | Identificador de sesión (inicio + PID) |
| `%l` | Número de línea dentro de la sesión |
| `%x` / `%v` | Identificador de transacción / identificador virtual |
| `%e` | Código `SQLSTATE` |
| `%b` | Tipo de proceso (`client backend`, `autovacuum worker`, `checkpointer`...) |
| `%Q` | Identificador de la consulta (`query_id`, 14+, con `compute_query_id`) |
| `%q` | Fin del prefijo para procesos que no son de sesión (lo que sigue solo se imprime en sesiones) |

El valor por defecto (desde la versión 10) es `'%m [%p] '`. En producción se amplía para identificar usuario, base, aplicación y origen, por ejemplo `'%m [%p] %q%u@%d app=%a client=%h '`.

### 2.4. Registro de sentencias

| Parámetro | Registra | Por defecto |
| --- | --- | --- |
| **`log_min_duration_statement`** | Cada sentencia completada que tarde más del umbral, con su duración | `-1` (desactivado) |
| `log_min_duration_sample` + `log_statement_sample_rate` (13+) | Una **muestra** de las sentencias que superan un umbral menor | Desactivado |
| `log_transaction_sample_rate` (12+) | Todas las sentencias de una fracción de las **transacciones** | 0 |
| **`log_statement`** | Sentencias por tipo **al iniciarse** (sin duración): `none`, `ddl`, `mod` (DDL + DML), `all` | `none` |
| `log_duration` | La duración de **todas** las sentencias (sin texto) | `off` |
| `log_parameter_max_length`, `log_parameter_max_length_on_error` (13+) | Longitud máxima de los **valores de los parámetros** registrados con las sentencias (y en errores) | `-1` (completos) / `0` (ninguno) |
| `log_error_verbosity` | Detalle de los mensajes: `terse`, `default`, `verbose` (incluye archivo y línea del código fuente) | `default` |

`log_min_duration_statement` es el parámetro de registro de sentencias más útil en producción: registra solo lo lento, con duración y texto. Un umbral típico es de cientos de milisegundos a pocos segundos según la carga; un umbral de 0 registra **todo** (útil durante periodos cortos de análisis).

### 2.5. Registro de eventos operativos

| Parámetro | Registra | Recomendación |
| --- | --- | --- |
| **`log_checkpoints`** | Cada *checkpoint*: causa, búferes escritos, duración, archivos de WAL | Activado (por defecto desde la 15) |
| **`log_connections`**, `log_disconnections` | Conexiones (y su autenticación) y desconexiones con duración de la sesión | Activados en la mayoría de entornos (con mucho volumen si las aplicaciones no usan pools); en la **18**, `log_connections` acepta una lista de aspectos a registrar (recepción, autenticación, autorización, tiempos de establecimiento) |
| **`log_lock_waits`** | Esperas de bloqueo más largas que `deadlock_timeout` | Activado (por defecto en la 18) ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) |
| **`log_temp_files`** | Archivos temporales mayores que el umbral | Un umbral (por ejemplo, 10–64 MB) ([S15D2](S15D2_MEMORIA.md)) |
| **`log_autovacuum_min_duration`** | Ejecuciones de autovacuum/autoanalyze más largas que el umbral, con detalle de páginas, filas muertas, E/S | `10min` por defecto desde la 15; en producción, menor (por ejemplo, `1s` o `0`) |
| `log_recovery_conflict_waits` (14+) | Esperas por conflictos de recuperación en réplicas | Activado en réplicas con consultas |
| `log_startup_progress_interval` (15+) | Progreso de operaciones largas del arranque (recuperación, sincronización de archivos) | Por defecto, 10 s |
| `log_replication_commands` | Comandos de replicación | Según necesidad |
| `log_hostname` | Nombre del host del cliente (resolución inversa de DNS) | **Desactivado** (latencia de DNS en cada conexión; [S10D2](S10D2_DNS.md)) |
| `log_timezone` | Zona horaria de las marcas de tiempo | Coherente en toda la organización (UTC es habitual) |

---

## 3. Arquitectura y componentes

### 3.1. El recolector de registros

```text
 Procesos de servidor ──(stderr)──► tubería ──► proceso "logger" (recolector) ──► archivos en log_directory
                                                         │                         (rotación por tiempo/tamaño)
                                                         └──► current_logfiles (archivo actual por formato)
```

| Característica | Detalle |
| --- | --- |
| Sin pérdida de mensajes | El recolector está diseñado para **no perder** mensajes: si no da abasto, los procesos escritores esperan (bajo una avalancha de registros, el registro puede ralentizar la base) |
| Rotación | Por tiempo, tamaño, o bajo demanda (`pg_rotate_logfile()`, `pg_ctl logrotate`) |
| Archivo actual | `current_logfiles` en `PGDATA` y la función `pg_current_logfile()` |
| Mensajes del arranque | Los anteriores al inicio del recolector van a la salida estándar (en `systemd`, a `journald`) |

### 3.2. Formato `jsonlog`

Desde la versión 15, cada línea de `jsonlog` es un objeto JSON con campos como `timestamp`, `user`, `dbname`, `pid`, `remote_host`, `session_id`, `line_num`, `ps`, `session_start`, `vxid`, `txid`, `error_severity`, `state_code`, `message`, `detail`, `hint`, `statement`, `context`, `application_name`, `backend_type`, `query_id`. Es el formato más cómodo para enviarlo a plataformas centralizadas (Elastic, Loki, Splunk, servicios de la nube) mediante agentes que leen los archivos.

### 3.3. Retención y centralización

| Necesidad | Solución |
| --- | --- |
| Retención local acotada | Rotación + `log_truncate_on_rotation` con nombres cíclicos, o limpieza externa (`logrotate`, tareas programadas) |
| Conservación a largo plazo y búsqueda | Envío a un sistema centralizado (agentes como Fluent Bit, Vector, Filebeat, Promtail) |
| Separación del volumen | `log_directory` en un volumen propio o en `/var/log/...` para que un exceso de registros no llene el volumen de datos ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 5.2) |
| Correlación entre sistemas | Marcas de tiempo en la misma zona horaria, `application_name` y, desde la 14, `query_id` |

### 3.4. Análisis de registros

| Herramienta | Uso |
| --- | --- |
| **pgBadger** | Analiza los registros (formatos `stderr` con un prefijo adecuado, CSV o JSON) y genera informes: sentencias más lentas y frecuentes, errores, conexiones, *checkpoints*, autovacuum, bloqueos, archivos temporales |
| `pg_stat_statements` | Complementario: estadísticas agregadas de **todas** las sentencias, no solo las registradas ([S13D1](S13D1_SQL_TUNING_BASICO.md)) |
| Plataformas centralizadas | Búsquedas, paneles y **alertas** sobre los registros (por ejemplo, alertar ante cualquier mensaje `PANIC` o `FATAL` de autenticación repetido) |

---

## 4. Funcionamiento interno

### 4.1. De un mensaje al archivo

1. Un proceso genera un mensaje (por ejemplo, un `ERROR` de una sentencia) con su severidad, `SQLSTATE`, texto, detalle, sugerencia y contexto ([S7D5](S7D5_MANEJO_EXCEPCIONES.md)).
2. Si la severidad alcanza `log_min_messages`, se formatea para cada destino de `log_destination`: en `stderr`, con el `log_line_prefix`; en CSV/JSON, con todos los campos.
3. Si la severidad alcanza `log_min_error_statement`, se añade la sentencia (`STATEMENT: ...`).
4. El mensaje se escribe en la tubería hacia el recolector (o directamente a `stderr`/`syslog`).
5. El recolector lo escribe en el archivo correspondiente al formato y rota si corresponde.

### 4.2. Coste del registro

| Configuración | Impacto |
| --- | --- |
| `log_min_duration_statement` con umbral razonable | Bajo |
| `log_min_duration_statement = 0` o `log_statement = 'all'` en sistemas con miles de sentencias por segundo | **Alto**: volumen enorme, E/S, posible contención en el recolector que ralentiza las sesiones |
| `log_connections` sin pools y con conexiones cortas | Volumen alto |
| `log_hostname` | Una resolución DNS inversa por conexión |
| `auto_explain` con `log_analyze` sin muestreo | Sobrecarga en todas las sentencias ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 6.11) |

Para análisis puntuales de toda la carga, son preferibles el **muestreo** (`log_min_duration_sample`, `log_statement_sample_rate`, `log_transaction_sample_rate`) o activar el registro detallado **por rol o base** durante un tiempo limitado.

---

## 5. Conceptos técnicos importantes

### 5.1. Seguridad y privacidad de los registros

| Riesgo | Ejemplo | Mitigación |
| --- | --- | --- |
| **Contraseñas** en sentencias registradas | `ALTER ROLE app PASSWORD 'secreto'` con `log_statement = 'ddl'` o en un error | Cambiar contraseñas con métodos que envían el verificador ya cifrado (`\password` en `psql`); evitar `log_statement = 'all'`/`'ddl'` sin necesidad |
| **Datos personales o de negocio** | Valores en el texto de las sentencias, parámetros registrados, mensajes de error con el valor duplicado (`DETAIL: Key (email)=(ana@...) already exists`) | `log_parameter_max_length` limitado, acceso restringido a los registros, retención mínima, anonimización en los sistemas centralizados |
| Acceso a los archivos | Registros legibles por usuarios no autorizados | `log_file_mode = 0600`, permisos del directorio, control de acceso en la plataforma centralizada |
| Normativa | Protección de datos personales | Clasificar los registros como datos sensibles |

### 5.2. Registro frente a auditoría

| Necesidad | Herramienta |
| --- | --- |
| Diagnóstico operativo | Registros del servidor |
| **Auditoría** (quién hizo qué, sobre qué objetos, con trazabilidad exigida por normativa) | **pgAudit** (extensión): registra sesiones u objetos con clasificación (`READ`, `WRITE`, `DDL`, `ROLE`...), sin depender del texto de la sentencia, con un formato pensado para auditoría |
| `log_statement = 'all'` como auditoría | Insuficiente: no registra el acceso a través de funciones o vistas de forma clara, genera mucho volumen y mezcla datos |

La auditoría se estudiará en el módulo de seguridad.

### 5.3. Configuración base recomendada

| Parámetro | Valor orientativo | Motivo |
| --- | --- | --- |
| `logging_collector` | `on` | Archivos propios con rotación |
| `log_destination` | `jsonlog` (o `stderr` + `csvlog`) | Formato estructurado |
| `log_line_prefix` | `'%m [%p] %q%u@%d app=%a client=%h '` | Identificación completa en `stderr` |
| `log_min_duration_statement` | 500 ms – 2 s (según la carga) | Sentencias lentas |
| `log_checkpoints` | `on` | Diagnóstico de E/S y WAL |
| `log_connections`, `log_disconnections` | `on` (valorar volumen) | Seguridad y diagnóstico |
| `log_lock_waits` | `on` | Contención |
| `log_temp_files` | 10–64 MB | Memoria de trabajo insuficiente |
| `log_autovacuum_min_duration` | `1s` (o `0` temporalmente) | Mantenimiento |
| `log_min_error_statement` | `error` | Sentencia que causa los errores |
| `log_error_verbosity` | `default` | `verbose` solo para diagnóstico |
| `log_timezone` | `UTC` (o la estándar de la organización) | Correlación |
| `log_rotation_age`, `log_rotation_size` | 1 día / 1 GB | Archivos manejables |

---

## 6. Ejemplos ilustrativos

### 6.1. Configuración de registros (orientativa)

```ini
# conf.d/40-logs.conf
logging_collector = on
log_destination = 'jsonlog,stderr'
log_directory = '/pglog/17/main'              # volumen propio
log_filename = 'postgresql-%Y-%m-%d_%H%M.log'
log_file_mode = 0600
log_rotation_age = 1d
log_rotation_size = 1GB
log_line_prefix = '%m [%p] %q%u@%d app=%a client=%h qid=%Q '
log_timezone = 'UTC'

log_min_messages = warning
log_min_error_statement = error
log_min_duration_statement = 1s
log_parameter_max_length = 256

log_checkpoints = on
log_connections = on
log_disconnections = on
log_lock_waits = on
log_temp_files = 32MB
log_autovacuum_min_duration = 1s
log_recovery_conflict_waits = on

compute_query_id = on                          # para %Q y query_id en jsonlog
```

### 6.2. Líneas típicas del registro (`stderr`)

```text
2026-12-11 14:02:11.481 UTC [41822] app_erp@erp app=facturacion client=10.0.4.21 qid=-7215133418 LOG:  duration: 2841.552 ms  statement: SELECT ... FROM pedido p JOIN ...
2026-12-11 14:02:15.006 UTC [41901] app_erp@erp app=facturacion client=10.0.4.22 qid=0 LOG:  process 41901 still waiting for ShareLock on transaction 734600120 after 1000.112 ms
2026-12-11 14:02:15.006 UTC [41901] app_erp@erp app=facturacion client=10.0.4.22 qid=0 DETAIL:  Process holding the lock: 41877. Wait queue: 41901.
2026-12-11 14:03:00.120 UTC [2210] LOG:  checkpoint complete: wrote 18233 buffers (0.9%); 0 WAL file(s) added, 0 removed, 12 recycled; write=26.910 s, sync=0.102 s, total=27.140 s; ...
2026-12-11 14:03:41.774 UTC [52010] LOG:  automatic vacuum of table "erp.ventas.pedido": index scans: 1
        pages: 0 removed, 2301442 remain, 188210 scanned (8.18% of total)
        tuples: 410224 removed, 48119822 remain, 0 are dead but not yet removable
        ...
2026-12-11 14:05:02.318 UTC [52133] [unknown]@[unknown] app=[unknown] client=10.0.6.40 FATAL:  no pg_hba.conf entry for host "10.0.6.40", user "analista", database "erp", no encryption
```

Líneas ilustrativas. El prefijo permite saber de inmediato qué aplicación, usuario y equipo generan cada mensaje; las líneas de los procesos de fondo (*checkpointer*, autovacuum) omiten la parte de sesión gracias a `%q`.

### 6.3. Una línea en `jsonlog`

```json
{"timestamp":"2026-12-11 14:02:11.481 UTC","user":"app_erp","dbname":"erp","pid":41822,
 "remote_host":"10.0.4.21","remote_port":51344,"session_id":"6759a1f3.a35e","line_num":118,
 "ps":"SELECT","session_start":"2026-12-11 13:40:03 UTC","vxid":"12/88412","txid":0,
 "error_severity":"LOG","message":"duration: 2841.552 ms  statement: SELECT ...",
 "application_name":"facturacion","backend_type":"client backend","query_id":-7215133418}
```

### 6.4. Ubicar y rotar el registro actual

```sql
SELECT pg_current_logfile();              -- log/postgresql-2026-12-11_0000.log
SELECT pg_current_logfile('jsonlog');     -- log/postgresql-2026-12-11_0000.json
SELECT pg_rotate_logfile();               -- fuerza la rotación
SELECT * FROM pg_ls_logdir() ORDER BY modification DESC LIMIT 5;
```

### 6.5. Registro detallado temporal y acotado

```sql
-- Registrar todas las sentencias de una aplicación concreta durante una investigación
ALTER ROLE app_integracion SET log_min_duration_statement = 0;
-- ... (las sesiones nuevas de ese rol registran todo) ...
ALTER ROLE app_integracion RESET log_min_duration_statement;
```

```ini
# Muestreo en lugar de registrar todo: 10 % de las sentencias de más de 50 ms, además de todas las de más de 1 s
log_min_duration_sample = 50ms
log_statement_sample_rate = 0.1
log_min_duration_statement = 1s
```

### 6.6. Registro de `journald` sin recolector

```bash
# Con logging_collector = off y log_destination = 'stderr'
journalctl -u postgresql-17 --since "today" -p warning
journalctl -u postgresql-17 -f                          # seguimiento en tiempo real
```

### 6.7. Informe con pgBadger

```bash
pgbadger --format jsonlog --outfile /informes/pgbadger-2026-12-11.html /pglog/17/main/postgresql-2026-12-11_*.json
# Informe con: sentencias más lentas y frecuentes, errores, conexiones por usuario y aplicación,
# checkpoints, autovacuum, esperas de bloqueo, archivos temporales, distribución horaria de la carga
```

### 6.8. El riesgo de las contraseñas en el registro

```sql
-- Con log_statement = 'ddl', esta sentencia queda en el registro con la contraseña en claro:
ALTER ROLE app_erp PASSWORD 'Clave$uperSecreta';
-- LOG:  statement: ALTER ROLE app_erp PASSWORD 'Clave$uperSecreta';
```

```text
-- Alternativa: en psql, \password envía al servidor el verificador SCRAM ya calculado
postgres=# \password app_erp
Enter new password for user "app_erp":
-- LOG:  statement: ALTER USER app_erp PASSWORD 'SCRAM-SHA-256$4096:...'    ← sin la contraseña en claro
```

---

## 7. Enfoque profesional DBA

- **Configurar explícitamente los registros** en producción: recolector, formato estructurado (`jsonlog`), prefijo completo, rotación y volumen propio.
- **Registrar lo que permite diagnosticar después**: sentencias lentas, *checkpoints*, conexiones, esperas de bloqueo, archivos temporales, autovacuum, conflictos de recuperación, errores con su sentencia.
- **Controlar el volumen**: umbrales razonables, muestreo para análisis amplios, registro detallado solo por rol o base y durante tiempos acotados.
- **Proteger los registros** como datos sensibles: permisos, retención, limitación de parámetros registrados, cambios de contraseña sin texto en claro.
- **Centralizar y analizar**: envío a una plataforma de registros, informes periódicos con pgBadger, alertas ante `PANIC`, `FATAL` repetidos, errores de autenticación y avisos de espacio.
- **Correlacionar** registros, `pg_stat_statements` y métricas con marcas de tiempo coherentes, `application_name` y `query_id`.
- **Distinguir registro de auditoría** y usar pgAudit cuando la normativa exige trazabilidad.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Valores por defecto en producción | Información insuficiente para diagnosticar | Configuración explícita |
| `log_statement = 'all'` o `log_min_duration_statement = 0` permanentes | Volumen enorme, ralentización, datos sensibles | Umbrales, muestreo, ámbito acotado |
| Registros en el volumen de datos | Un exceso de registros llena el volumen y detiene el servidor | Volumen propio |
| Sin rotación ni retención | Disco lleno | Rotación y limpieza o centralización |
| `syslog` bajo carga | Mensajes perdidos o truncados | Recolector con archivos |
| Prefijo mínimo (`%m [%p]`) | No se sabe quién generó cada mensaje | Prefijo completo o formato JSON |
| `log_hostname = on` | Latencia de DNS en cada conexión | Desactivado |
| Contraseñas en sentencias registradas | Exposición de credenciales | `\password`, evitar registrar DDL completo |
| Valores de parámetros completos en el registro | Datos personales en los registros | `log_parameter_max_length` |
| `log_connections` con conexiones muy cortas sin pool | Volumen alto | Pools; valorar el registro |
| Zonas horarias distintas entre servidores | Correlación difícil | `log_timezone` común |
| `log_autovacuum_min_duration` por defecto (10 min) | Actividad de autovacuum invisible | Umbral bajo |
| Usar los registros como auditoría normativa | Trazabilidad insuficiente | pgAudit |

---

## 9. Resumen conceptual

- El **registro del servidor** recoge errores, eventos operativos y sentencias; en producción debe configurarse explícitamente para equilibrar **información**, **volumen** y **seguridad**.
- Los mensajes tienen **severidad** (`DEBUG` … `LOG`, `ERROR`, `FATAL`, `PANIC`); `log_min_messages` decide qué se registra y `log_min_error_statement` cuándo se añade la sentencia.
- Los **destinos** son `stderr`, `csvlog`, **`jsonlog`** (15+), `syslog` y `eventlog`; el **recolector** (`logging_collector`) escribe archivos con rotación sin perder mensajes; sin él, con `systemd`, los mensajes van a `journald`.
- **`log_line_prefix`** identifica cada línea (`%m`, `%p`, `%u`, `%d`, `%a`, `%h`, `%Q`, `%q`...); los formatos estructurados incluyen todos los campos.
- **`log_min_duration_statement`** registra las sentencias lentas; el **muestreo** (`log_min_duration_sample`, `log_statement_sample_rate`, `log_transaction_sample_rate`) permite análisis amplios con poco volumen; `log_statement` registra por tipo de sentencia sin duración.
- Los eventos operativos clave son **`log_checkpoints`** (activo por defecto desde la 15), **conexiones y desconexiones**, **`log_lock_waits`**, **`log_temp_files`**, **`log_autovacuum_min_duration`** y los conflictos de recuperación.
- Los registros pueden contener **contraseñas y datos sensibles**: se protegen, se limitan y se retienen lo mínimo; la **auditoría** normativa usa **pgAudit**.
- Los registros se **centralizan** y se **analizan** (pgBadger, plataformas de registros, alertas), correlacionándolos con `pg_stat_statements` mediante `application_name` y `query_id`.

---

## Referencias y documentación oficial

- [PostgreSQL — Error Reporting and Logging (destinos, recolector, cuándo y qué registrar, `log_line_prefix`, CSV y JSON)](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [PostgreSQL — Log File Maintenance](https://www.postgresql.org/docs/current/logfile-maintenance.html)
- [PostgreSQL — Message Severity Levels](https://www.postgresql.org/docs/current/runtime-config-logging.html#RUNTIME-CONFIG-SEVERITY-LEVELS)
- [PostgreSQL — Using JSON-Format Log Output](https://www.postgresql.org/docs/current/runtime-config-logging.html#RUNTIME-CONFIG-LOGGING-JSONLOG)
- [PostgreSQL — Server Signaling Functions (`pg_rotate_logfile`) y System Information Functions (`pg_current_logfile`)](https://www.postgresql.org/docs/current/functions-admin.html)
- [PostgreSQL — Statistics: `compute_query_id`](https://www.postgresql.org/docs/current/runtime-config-statistics.html)
- [PostgreSQL 18 — Release Notes (cambios en `log_connections` y valores por defecto)](https://www.postgresql.org/docs/release/18.0/)
- [pgBadger — PostgreSQL log analyzer](https://github.com/darold/pgbadger)
- [pgAudit — PostgreSQL Audit Extension](https://www.pgaudit.org/)

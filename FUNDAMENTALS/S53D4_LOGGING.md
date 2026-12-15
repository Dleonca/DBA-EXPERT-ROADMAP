# Semana 53 · Día 4 — Automatización e infraestructura como código: Logging

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Registro de actividad (logging) en scripts y automatizaciones DBA
> **Tecnologías:** GNU Bash 5.x; `logger`/syslog (rsyslog), systemd-journald (`journalctl`), `logrotate`; clientes `psql`, `sqlplus`, `rman`. Las opciones concretas dependen de la distribución y de la versión de systemd.

---

## 1. Introducción

### 1.1 Definición

El **logging** (registro de actividad) es la generación sistemática de **registros** (*logs*) que describen qué hace un script o proceso automatizado: cuándo empieza y termina, qué pasos ejecuta, sobre qué objetos, con qué resultado, cuánto tarda y qué errores encuentra. Cada registro es un **evento** con, como mínimo, una **marca de tiempo**, un **nivel** de severidad, un **origen** y un **mensaje**.

### 1.2 Propósito

- **Diagnóstico**: entender qué falló y por qué, después de que ocurra (a menudo de madrugada, sin nadie mirando).
- **Auditoría y evidencia**: demostrar qué se ejecutó, cuándo y con qué resultado (S52D1).
- **Monitorización y alertas**: los eventos de error alimentan alertas; las duraciones alimentan tendencias.
- **Línea de tiempo** de incidentes (S52D5): reconstruir los hechos con horas precisas.
- **Trazabilidad**: relacionar la acción de un script con su efecto en la base de datos.

### 1.3 Importancia y contexto

Un script automatizado se ejecuta sin supervisión: su log es la **única** ventana a lo que hizo. Un backup sin log fiable no se puede auditar; un incidente sin logs no se puede analizar. Esta lección completa el manejo de errores (día 3): los errores detectados deben quedar **registrados** de forma útil, y los registros deben **llegar** a donde se consultan (archivos, journald, syslog, plataformas centralizadas que se estudiarán en la semana 60).

---

## 2. Fundamentos y conceptos

### 2.1 Niveles de severidad

| Nivel | Uso | Ejemplo |
|---|---|---|
| **DEBUG** | Detalle para depuración; desactivado normalmente | Comando exacto ejecutado, valores intermedios |
| **INFO** | Hitos normales del proceso | Inicio, fin, "backup de pg-erp completado en 42 min" |
| **WARN** | Situación anómala que no impide continuar | Espacio libre al 18 %; intento 2 de 3 tras fallo transitorio |
| **ERROR** | Fallo de una operación | "pg_dump de crm falló (código 1)" |
| **CRITICAL/FATAL** | Fallo que obliga a detener el proceso o pone en riesgo los datos | "El repositorio de backups no es accesible; se aborta" |

Los niveles de syslog (RFC 5424) son: `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`. Conviene mapear los niveles del script a estos.

### 2.2 Qué registrar

| Registrar | No registrar |
|---|---|
| Inicio y fin, con duración y código de salida | Contraseñas, tokens, claves |
| Parámetros relevantes (base de datos, modo, opciones) | Datos personales o de negocio (contenido de tablas) |
| Cada paso significativo y su resultado | Cadenas de conexión con credenciales |
| Objetos afectados (base de datos, archivos, tamaños) | Salidas masivas sin valor (miles de líneas por objeto) |
| Errores con contexto (comando, código, mensaje de la herramienta) | |
| Identificadores de correlación (ejecución, incidente, cambio) | |
| Usuario y host que ejecutan | |

### 2.3 Formato de un evento

```text
2026-12-15T02:00:03.412+0100 db01 backup_pg.sh[48211] INFO run=7f3a2c stanza=pg-erp tipo=full msg="Inicio del backup"
```

| Campo | Propósito |
|---|---|
| Marca de tiempo **ISO 8601 con zona** (o UTC) | Ordenar y correlacionar entre sistemas |
| Host | Origen en entornos con muchos servidores |
| Script y PID | Distinguir ejecuciones simultáneas |
| Nivel | Filtrado y alertas |
| Identificador de ejecución (`run`) | Agrupar todos los eventos de una ejecución |
| Pares clave=valor / campos estructurados | Búsqueda y análisis automatizado |
| Mensaje legible | Lectura humana |

### 2.4 Texto libre frente a registros estructurados

| Formato | Ventajas | Inconvenientes |
|---|---|---|
| **Texto libre** | Simple, legible | Difícil de analizar automáticamente |
| **Clave=valor** (logfmt) | Legible y analizable | Requiere disciplina en el escapado |
| **JSON por línea** | Ideal para plataformas centralizadas (Loki, Elasticsearch, etc.) | Menos legible a simple vista; generarlo en Bash requiere cuidado (usar `jq`) |

Para automatizaciones que alimentan plataformas centralizadas, el formato estructurado es preferible; un formato clave=valor coherente es un buen equilibrio en Bash.

---

## 3. Arquitectura: destinos de los registros

### 3.1 Opciones

| Destino | Mecanismo | Uso |
|---|---|---|
| **stdout / stderr** | `printf ... >&2` | Ejecución interactiva; bajo systemd se capturan automáticamente en journald |
| **Archivo propio** | Redirección (`>>`), `exec > >(tee -a ...)` | Logs dedicados por script o ejecución |
| **syslog** | `logger -t etiqueta -p facility.nivel` | Integración con rsyslog/syslog-ng y reenvío a servidores centrales |
| **journald** | stdout/stderr bajo systemd; `systemd-cat`; `logger` (que journald también recoge) | Sistemas con systemd; consulta con `journalctl` y metadatos (unidad, PID, prioridad) |
| **Plataforma centralizada** | Agentes (Promtail/Alloy, Fluent Bit, Filebeat...) leen archivos o journald | Búsqueda y alertas a escala (semana 60) |
| **Tabla en una base de datos** | `INSERT` en una tabla de operaciones | Historial consultable de ejecuciones (backups, pruebas) |

### 3.2 Arquitectura recomendada

```text
 Script DBA
   ├── stderr ───────────────► journald (si se ejecuta como servicio systemd)
   ├── archivo /var/log/dba/<script>.log ─► logrotate
   ├── logger (syslog) ──────► rsyslog ──► servidor central / SIEM
   └── resumen de ejecución ─► tabla dba.ejecuciones (inicio, fin, estado, duración)
                                       │
                                       ▼
                  Monitorización: alertas por ERROR, por ausencia de ejecución,
                  por duraciones anómalas
```

No es necesario usar todos los destinos: lo habitual es **journald o archivo** como registro detallado, **syslog/agente** para centralizar, y opcionalmente una **tabla de resumen** para informes.

### 3.3 Logs de las herramientas invocadas

| Herramienta | Log propio |
|---|---|
| `pgbackrest` | `/var/log/pgbackrest/` (niveles configurables: `log-level-file`, `log-level-console`) |
| `rman` | `LOG=archivo` o redirección; además `V$RMAN_OUTPUT` y `V$RMAN_STATUS` en la base de datos |
| `pg_dump`/`pg_restore` | stderr (`--verbose` para más detalle) |
| `patronictl` | Salida; los eventos de Patroni van a su propio log/journal |
| `dgmgrl` | Salida; log del Broker (`drc<SID>.log`) en el directorio de traza |
| PostgreSQL | Log del servidor (`log_line_prefix` con `%a` muestra `application_name` → identificar el script) |
| Oracle | Alert log; `V$SESSION.MODULE`/`ACTION` si el script los establece |

El log del script debe **referenciar** (ruta o identificador) el log detallado de la herramienta, y extraer de él lo esencial en caso de error.

---

## 4. Funcionamiento interno

### 4.1 Redirección global de la salida del script

```bash
exec > >(tee -a "$LOG_FILE") 2>&1
```

- Todo lo que el script (y los comandos que ejecute) escriban en stdout/stderr se añade al archivo y se muestra en pantalla.
- `tee` se ejecuta como un proceso aparte mediante sustitución de procesos: al terminar el script, puede escribir sus últimas líneas un instante después (detalle a tener en cuenta si otro proceso lee el archivo inmediatamente).
- Alternativa sin pantalla: `exec >> "$LOG_FILE" 2>&1`.

### 4.2 journald

- Bajo systemd, stdout y stderr de un servicio se envían a **journald**, que añade metadatos: unidad (`_SYSTEMD_UNIT`), PID, usuario, host, marca de tiempo precisa.
- La **prioridad** de cada línea puede indicarse con prefijos `<N>` (por ejemplo `<3>` = err) si la unidad tiene `SyslogLevelPrefix=yes` (valor por defecto).
- Consulta: `journalctl -u backup-pg.service --since today -p err`.
- La **persistencia** depende de la configuración (`Storage=persistent` o existencia de `/var/log/journal`); en algunas distribuciones journald es volátil por defecto y se pierde al reiniciar.
- Retención controlada por `SystemMaxUse`, `MaxRetentionSec`, etc. en `journald.conf`.

### 4.3 syslog con `logger`

```bash
logger -t backup_pg -p local3.err "stanza=pg-erp msg=\"Backup fallido\""
```

- `-t` etiqueta, `-p` *facility*.nivel (las facilidades `local0`–`local7` son para uso propio).
- rsyslog puede enrutar la facility a un archivo dedicado y reenviarla a un servidor central.
- `logger --id=$$` incluye el PID; algunas versiones admiten datos estructurados (`--sd-id`, `--sd-param`, RFC 5424).

### 4.4 Rotación y retención

| Mecanismo | Funcionamiento |
|---|---|
| **logrotate** | Rota archivos por tamaño/periodo, comprime, conserva N copias; `copytruncate` cuando el proceso mantiene el archivo abierto (con riesgo de perder líneas durante la copia) o `create` + señal al proceso |
| **Un archivo por ejecución** | `script_YYYYmmdd_HHMMSS.log` + limpieza por antigüedad (`find -mtime +N -delete`) |
| **journald** | Rotación interna por tamaño y tiempo |

La retención debe responder a necesidades de **diagnóstico** (incidentes que empiezan días antes, S52D5) y de **auditoría/cumplimiento** (meses o años para evidencias de backups).

### 4.5 Sincronización horaria

La correlación de eventos entre scripts, bases de datos, Patroni, Data Guard y monitorización exige **relojes sincronizados** (chrony/NTP) y marcas de tiempo con **zona horaria** explícita o en **UTC**.

---

## 5. Conceptos técnicos importantes

### 5.1 Identificador de ejecución y correlación

- Generar un **identificador único** por ejecución (por ejemplo, `RUN_ID=$(date +%Y%m%d%H%M%S)-$$` o un UUID) e incluirlo en cada evento.
- Propagarlo a la base de datos: `PGAPPNAME="backup_pg:$RUN_ID"` (aparece en `pg_stat_activity` y en el log de PostgreSQL con `%a`), `DBMS_APPLICATION_INFO.SET_MODULE('backup_ora', '$RUN_ID')` en Oracle.
- Así, un evento del log del servidor puede relacionarse con la ejecución exacta del script.

### 5.2 Registro de duración

Registrar la duración de cada paso (con `SECONDS` o `date +%s%N`) permite detectar **degradaciones** (un backup que pasa de 40 a 90 minutos es una señal temprana de problemas de capacidad o de red, S39D1).

### 5.3 Logs y secretos

| Riesgo | Prevención |
|---|---|
| `set -x` muestra variables con contraseñas | No usar `set -x` en producción; o desactivarlo alrededor de las secciones sensibles (`set +x`) |
| Cadenas de conexión con contraseña | Usar `.pgpass`/wallets; nunca registrar la cadena completa |
| Salidas de herramientas con datos | Revisar qué se registra con `--verbose` |
| Permisos del archivo de log | `0640`/`0600`, propietario adecuado, directorio protegido |

### 5.4 Ausencia de logs como señal

Un script programado que **no ejecuta** no genera errores: simplemente no deja rastro. La monitorización debe detectar la **ausencia** de eventos esperados (por ejemplo, "no hay registro de backup correcto en las últimas 26 h"), no solo la presencia de errores (S52D1).

### 5.5 Calidad de los mensajes

| Mal | Bien |
|---|---|
| `Hecho` | `INFO stanza=pg-erp tipo=incr duracion_s=812 tamano=14.2GB msg="Backup completado"` |
| `Error en la base` | `ERROR db=crm paso=pg_dump codigo=1 msg="pg_dump falló: permission denied for table facturas"` |
| `Reintentando...` | `WARN host=db02 intento=2/5 espera_s=4 msg="Sin conexión; reintento"` |

---

## 6. Ejemplos ilustrativos

### 6.1 Funciones de registro para la biblioteca común

```bash
# /opt/dba/lib/dba_log.sh
: "${LOG_LEVEL:=INFO}"                 # DEBUG | INFO | WARN | ERROR
: "${LOG_FILE:=}"                      # vacío = solo stderr
: "${LOG_SYSLOG:=0}"                   # 1 = enviar también a syslog
: "${RUN_ID:=$(date +%Y%m%d%H%M%S)-$$}"

declare -A _LOG_NUM=( [DEBUG]=10 [INFO]=20 [WARN]=30 [ERROR]=40 [CRIT]=50 )
declare -A _LOG_SYS=( [DEBUG]=debug [INFO]=info [WARN]=warning [ERROR]=err [CRIT]=crit )

# _log <NIVEL> <mensaje> [clave=valor ...]
_log() {
  local nivel="$1" msg="$2"; shift 2
  (( _LOG_NUM[$nivel] >= _LOG_NUM[$LOG_LEVEL] )) || return 0
  local ts linea
  ts=$(date '+%Y-%m-%dT%H:%M:%S.%3N%z')
  linea=$(printf '%s %s %s[%d] %-5s run=%s %s msg="%s"' \
          "$ts" "$(hostname -s)" "${SCRIPT_NAME:-script}" "$$" "$nivel" "$RUN_ID" "$*" "${msg//\"/}")
  printf '%s\n' "$linea" >&2
  [[ -n "$LOG_FILE" ]] && printf '%s\n' "$linea" >> "$LOG_FILE"
  if (( LOG_SYSLOG )); then
    logger -t "${SCRIPT_NAME:-script}" -p "local3.${_LOG_SYS[$nivel]}" -- "run=$RUN_ID $* msg=\"$msg\""
  fi
  return 0
}

log_debug() { _log DEBUG "$@"; }
log_info()  { _log INFO  "$@"; }
log_warn()  { _log WARN  "$@"; }
log_error() { _log ERROR "$@"; }
log_crit()  { _log CRIT  "$@"; }
```

```bash
log_info "Inicio del backup" stanza=pg-erp tipo=full
log_warn "Reintento de conexión" host=db02 intento=2
```

**Qué representa:** un formato coherente (marca de tiempo con milisegundos y zona, host, script, PID, nivel, identificador de ejecución, pares clave=valor y mensaje), filtrado por nivel, salida a stderr, archivo y syslog de forma configurable. Las comillas dobles del mensaje se eliminan para no romper el formato; si se necesita conservarlas, es preferible generar JSON con `jq`.

### 6.2 Registro de pasos con duración

```bash
# step <descripcion> <comando...>  → ejecuta, mide y registra
step() {
  local desc="$1"; shift
  local inicio=$SECONDS rc=0
  log_info "Inicio: $desc"
  "$@" || rc=$?
  local dur=$(( SECONDS - inicio ))
  if (( rc == 0 )); then
    log_info "Fin: $desc" duracion_s="$dur" resultado=OK
  else
    log_error "Fallo: $desc" duracion_s="$dur" codigo="$rc"
  fi
  return "$rc"
}

step "Backup completo pg-erp" pgbackrest --stanza=pg-erp --type=full backup
step "Verificación pg-erp"   pgbackrest --stanza=pg-erp verify
```

**Qué representa:** cada paso queda registrado con su inicio, fin, duración y resultado, base para detectar fallos y tendencias.

### 6.3 Resumen de ejecución en una tabla

```sql
CREATE TABLE IF NOT EXISTS dba.ejecuciones (
  run_id     text PRIMARY KEY,
  script     text NOT NULL,
  host       text NOT NULL,
  objeto     text,
  inicio     timestamptz NOT NULL,
  fin        timestamptz,
  estado     text CHECK (estado IN ('EN_CURSO','OK','ERROR','AVISO')),
  codigo     int,
  detalle    text,
  log_ruta   text
);
```

```bash
registrar_inicio() {
  psql -X -q -v ON_ERROR_STOP=1 -d dbadmin \
       -v run="$RUN_ID" -v script="$SCRIPT_NAME" -v host="$(hostname -s)" -v obj="$1" -v log="$LOG_FILE" <<'SQL'
INSERT INTO dba.ejecuciones (run_id, script, host, objeto, inicio, estado, log_ruta)
VALUES (:'run', :'script', :'host', :'obj', now(), 'EN_CURSO', :'log');
SQL
}

registrar_fin() {          # <estado> <codigo> <detalle>
  psql -X -q -v ON_ERROR_STOP=1 -d dbadmin \
       -v run="$RUN_ID" -v est="$1" -v cod="$2" -v det="$3" <<'SQL'
UPDATE dba.ejecuciones SET fin = now(), estado = :'est', codigo = :'cod'::int, detalle = :'det'
WHERE  run_id = :'run';
SQL
}
```

```sql
-- Ejecuciones esperadas que no se han producido o han fallado (últimas 26 h)
SELECT s.script, s.objeto, max(e.fin) FILTER (WHERE e.estado = 'OK') AS ultimo_ok
FROM   dba.programacion s
LEFT   JOIN dba.ejecuciones e USING (script, objeto)
GROUP  BY s.script, s.objeto
HAVING coalesce(max(e.fin) FILTER (WHERE e.estado = 'OK'), '-infinity') < now() - interval '26 hours';
```

**Qué representa:** un historial consultable de ejecuciones que permite informes, auditorías y la detección de ejecuciones **ausentes** (la tabla `dba.programacion` contiene lo que debería ejecutarse). El registro en la base de datos no debe ser imprescindible: si falla, el script debe seguir registrando en el archivo o journald.

### 6.4 Integración con journald

```bash
# Mensajes con prioridad reconocida por journald (si el script corre como servicio systemd)
printf '<6>backup iniciado stanza=pg-erp\n'      # info
printf '<4>espacio bajo en /backups (18%%)\n'    # warning
printf '<3>backup fallido stanza=pg-erp\n'       # err
```

```bash
# Consultas
journalctl -u backup-pg.service --since "2026-12-14 00:00" --until "2026-12-15 06:00"
journalctl -u backup-pg.service -p warning -o short-iso
journalctl -t backup_pg -o json-pretty | jq '.MESSAGE'
```

**Qué representa:** journald conserva el nivel y los metadatos de la unidad; `journalctl` permite filtrar por unidad, periodo, prioridad o etiqueta y exportar en JSON.

### 6.5 Configuración de logrotate

```text
# /etc/logrotate.d/dba-scripts
/var/log/dba/*.log {
    daily
    rotate 90
    missingok
    notifempty
    compress
    delaycompress
    dateext
    create 0640 postgres dba
    su postgres dba
}
```

**Qué representa:** rotación diaria con 90 días de retención, compresión y permisos restringidos para los logs de los scripts. La retención real debe ajustarse a los requisitos de auditoría.

### 6.6 Identificación del script en la base de datos

```bash
# PostgreSQL: application_name visible en pg_stat_activity y en el log del servidor (%a)
export PGAPPNAME="vacuum_mantenimiento:${RUN_ID}"
psql -X -v ON_ERROR_STOP=1 -d erp -c "VACUUM (ANALYZE) facturas"
```

```sql
-- Oracle: módulo y acción visibles en V$SESSION, ASH y AWR
BEGIN
  DBMS_APPLICATION_INFO.SET_MODULE(module_name => 'stats_mantenimiento',
                                   action_name => '20261215020003-48211');
END;
/
```

**Qué representa:** el identificador de ejecución enlaza el log del script con la actividad observada en el servidor (sesiones, esperas, sentencias lentas registradas).

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Identificar la sesión del script | `application_name` (`PGAPPNAME`) | `MODULE`/`ACTION`/`CLIENT_INFO` (`DBMS_APPLICATION_INFO`) |
| Log del servidor | Log de PostgreSQL (`log_line_prefix`, `log_destination` incl. `jsonlog` desde PG 15) | Alert log y archivos de traza (ADR, `adrci`) |
| Historial de backups en la base de datos | Herramientas externas (`pgbackrest info`), tabla propia | `V$RMAN_STATUS`, `V$RMAN_OUTPUT`, `V$RMAN_BACKUP_JOB_DETAILS`, catálogo |
| Log de la herramienta de backup | pgBackRest (`/var/log/pgbackrest`) | Log de RMAN (`LOG=`) |
| Log de HA | Patroni (journal/archivo) | Log del Broker (`drc<SID>.log`) |

---

## 8. Enfoque profesional DBA

- **Estandarizar el formato** de los logs en la biblioteca común (marca de tiempo con zona, host, script, PID, nivel, identificador de ejecución, clave=valor).
- **Registrar** inicio, fin, duración, parámetros, pasos, objetos y errores con contexto; **nunca** secretos ni datos.
- **Elegir destinos**: journald o archivo para el detalle; syslog/agentes para centralizar; tabla de resumen para informes.
- **Correlacionar** con la base de datos (`application_name`, `MODULE`/`ACTION`).
- **Configurar rotación y retención** según diagnóstico y auditoría; proteger los archivos con permisos.
- **Alertar por errores y por ausencia** de ejecuciones esperadas.
- **Registrar duraciones** para detectar degradaciones.

---

## 9. Consideraciones técnicas

- **journald puede ser volátil** según la configuración: verificar la persistencia.
- **`exec > >(tee ...)`** introduce un proceso asíncrono: las últimas líneas pueden escribirse tras la salida del script.
- **`copytruncate`** puede perder líneas escritas durante la rotación.
- **Los relojes** deben estar sincronizados para correlacionar eventos.
- **Los logs con secretos** son un riesgo de seguridad; revisar `set -x` y salidas `--verbose`.
- **El registro en una base de datos** no debe convertirse en un punto de fallo del script.
- **El formato de salida de herramientas** (incluido JSON) puede variar entre versiones.

---

## 10. Resumen conceptual

- El **logging** es la ventana a lo que hace un script sin supervisión: diagnóstico, auditoría, monitorización y líneas de tiempo.
- Cada evento: **marca de tiempo con zona**, **host**, **script/PID**, **nivel**, **identificador de ejecución**, **datos estructurados** y **mensaje**.
- **Niveles**: DEBUG, INFO, WARN, ERROR, CRIT (mapeables a syslog).
- **Destinos**: stderr/**journald**, **archivo** con **logrotate**, **syslog** (`logger`), plataformas centralizadas, **tabla de ejecuciones**.
- **Correlación** con la base de datos mediante `application_name` y `DBMS_APPLICATION_INFO`.
- Nunca **secretos** en los logs; alertar también por la **ausencia** de ejecuciones; registrar **duraciones**.

---

## 11. Referencias y documentación

- [systemd — journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [systemd — journald.conf](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
- [systemd — sd-daemon (prefijos de prioridad en stderr)](https://www.freedesktop.org/software/systemd/man/latest/sd-daemon.html)
- [util-linux — logger(1)](https://man7.org/linux/man-pages/man1/logger.1.html)
- [RFC 5424 — The Syslog Protocol](https://datatracker.ietf.org/doc/html/rfc5424)
- [logrotate(8)](https://man7.org/linux/man-pages/man8/logrotate.8.html)
- [PostgreSQL — Error Reporting and Logging](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [Oracle Database PL/SQL Packages and Types Reference — DBMS_APPLICATION_INFO](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_APPLICATION_INFO.html)
- [pgBackRest — Configuration Reference (Log options)](https://pgbackrest.org/configuration.html)

# Semana 53 · Día 3 — Automatización e infraestructura como código: Manejo de errores

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Manejo de errores en scripts Bash para tareas DBA
> **Tecnologías:** GNU Bash 5.x; clientes `psql`, `sqlplus`, `rman`, `pgbackrest`. Las características que dependen de la versión de Bash se indican.

---

## 1. Introducción

### 1.1 Definición

El **manejo de errores** en un script es el conjunto de técnicas que permiten **detectar** que algo ha fallado, **decidir** qué hacer (detenerse, reintentar, continuar con otra tarea, revertir), **limpiar** los recursos usados (archivos temporales, bloqueos, conexiones, procesos) e **informar** del fallo con un **código de salida** y mensajes que permitan diagnosticarlo.

### 1.2 Propósito

- **Evitar daños**: un script que continúa tras un fallo puede borrar el archivo equivocado, sobrescribir un backup válido o actuar sobre el nodo incorrecto.
- **No ocultar fallos**: un backup que "termina bien" aunque falló es peor que uno que falla visiblemente.
- **Facilitar el diagnóstico**: saber qué falló, dónde y por qué.
- **Integrarse** con planificadores (cron, systemd) y monitorización mediante códigos de salida fiables.
- **Recuperarse** de fallos transitorios (red, bloqueos) cuando sea seguro.

### 1.3 Importancia y contexto

En el ámbito de la base de datos, los scripts tocan **datos críticos**: backups, restauraciones, promociones, limpiezas de archivos. Un error no detectado en un script de backup puede pasar meses sin notarse hasta el día en que se necesita restaurar (S52D1). Esta lección es, por tanto, central en la automatización DBA y se apoya en lo visto sobre funciones (día 2) y prepara el registro (día 4) y la programación (día 5).

---

## 2. Fundamentos y conceptos

### 2.1 Códigos de salida

| Código | Convención |
|---|---|
| `0` | Éxito |
| `1` | Error general |
| `2` | Uso incorrecto (argumentos) — convención habitual de muchas herramientas |
| `126` | Comando encontrado pero no ejecutable |
| `127` | Comando no encontrado |
| `128 + N` | Terminado por la señal N (por ejemplo, `130` = SIGINT/Ctrl-C, `137` = SIGKILL, `143` = SIGTERM) |
| Otros | Definidos por cada programa (`psql`, `rman`, `pgbackrest` documentan los suyos) |

Un script debe definir **sus propios códigos** de forma documentada (por ejemplo, 0 éxito, 1 error, 2 uso, 3 advertencia de umbral, 4 nodo no primario...).

### 2.2 Modo estricto: `set -Eeuo pipefail`

| Opción | Efecto | Matices |
|---|---|---|
| **`-e`** (`errexit`) | Termina el script si un comando devuelve distinto de 0 | **No** se aplica a comandos en condiciones (`if`, `while`, `&&`, `\|\|`), a comandos negados (`!`), ni dentro de funciones llamadas en esos contextos; las sustituciones de comandos en asignaciones `local var=$(cmd)` ocultan el fallo (el código es el de `local`) |
| **`-u`** (`nounset`) | Error al usar una variable no definida | Usar `${var:-}` cuando la ausencia es legítima |
| **`-o pipefail`** | Una tubería falla si falla **cualquiera** de sus comandos (no solo el último) | Algunos comandos terminan "con error" legítimamente en tuberías (por ejemplo, `head` cierra la tubería y el anterior recibe SIGPIPE) |
| **`-E`** (`errtrace`) | El `trap ... ERR` se hereda en funciones y subshells | Necesario para que el manejador de errores funcione dentro de funciones |

El modo estricto es una **red de seguridad**, no un sustituto de comprobar explícitamente los comandos críticos.

### 2.3 Comprobación explícita

```bash
if ! pgbackrest --stanza=pg-erp --type=full backup; then
  die "El backup completo de pg-erp ha fallado"
fi

salida=$(psql -XAtc "SELECT 1") || die "No se pudo conectar a PostgreSQL"
```

Para los pasos críticos, comprobar explícitamente el resultado es más claro y no depende de los matices de `set -e`.

### 2.4 `trap`: gestión de señales y eventos

| Evento | Cuándo se ejecuta | Uso |
|---|---|---|
| **`EXIT`** | Al terminar el script, por cualquier motivo (normal, `exit`, error con `-e`, señal manejada) | **Limpieza** garantizada (temporales, bloqueos) |
| **`ERR`** | Cuando un comando falla (con las mismas excepciones que `-e`) | Registrar el error con contexto (línea, comando, función) |
| **`INT`**, **`TERM`**, **`HUP`** | Al recibir esas señales | Terminar ordenadamente (por ejemplo, el planificador o un operador detienen el script) |
| `RETURN`, `DEBUG` | Al volver de funciones / antes de cada comando | Depuración |

`SIGKILL` (9) no se puede capturar: el script muere sin ejecutar `trap`. Por eso, los recursos críticos (bloqueos) deben diseñarse para liberarse solos (por ejemplo, `flock` sobre un descriptor de archivo, que el sistema libera al terminar el proceso).

### 2.5 Variables útiles para el diagnóstico

| Variable | Contenido |
|---|---|
| `$?` | Código del último comando |
| `PIPESTATUS[@]` | Códigos de todos los comandos de la última tubería |
| `LINENO` | Línea actual |
| `BASH_LINENO[@]`, `FUNCNAME[@]`, `BASH_SOURCE[@]` | Pila de llamadas (línea, función, archivo) |
| `BASH_COMMAND` | Comando que se estaba ejecutando (útil en `trap ERR`) |

---

## 3. Arquitectura: estrategia de manejo de errores

### 3.1 Clasificación de errores

| Tipo | Ejemplos | Respuesta habitual |
|---|---|---|
| **De uso / validación** | Argumentos incorrectos, base de datos inexistente | Terminar con código de uso y mensaje claro, **antes** de hacer nada |
| **De precondición** | No es el usuario correcto; el nodo no es primario; falta espacio | Terminar sin actuar (puede ser código específico, no necesariamente "error") |
| **Transitorios** | Red, servidor reiniciándose, bloqueo temporal, *serialization failure* | **Reintentar** con espera exponencial y límite |
| **Permanentes** | Permisos, sintaxis, archivo corrupto | Terminar con error; no reintentar |
| **Parciales** | Falla una de N tareas independientes | Continuar con las demás, registrar, devolver error global al final |
| **Críticos con efectos** | Fallo a mitad de una operación con cambios | Detener, **revertir** si es posible, alertar |

### 3.2 Patrón general

```text
1. Validar entradas y precondiciones          → fallar pronto, sin efectos
2. Adquirir recursos (bloqueo, temporales)    → registrar limpieza con trap EXIT
3. Ejecutar pasos con comprobación            → reintentos solo donde es seguro
4. Ante fallo en un paso con efectos          → revertir o dejar estado conocido, alertar
5. Liberar recursos (trap EXIT)
6. Salir con un código significativo
```

### 3.3 Atomicidad en operaciones con archivos

Para evitar dejar resultados a medias (por ejemplo, un dump truncado con el nombre definitivo):

- Escribir en un **archivo temporal** en el mismo sistema de archivos (`mktemp`).
- Verificar el resultado (código de salida, tamaño, `pg_restore -l`, checksum).
- **Renombrar** (`mv`) al nombre definitivo solo si todo es correcto (el renombrado es atómico dentro de un mismo sistema de archivos).
- En caso de fallo, el `trap EXIT` elimina el temporal.

### 3.4 Errores de los clientes de base de datos

| Cliente | Detección |
|---|---|
| `psql` | `-v ON_ERROR_STOP=1`: al primer error SQL, termina con código 3 (error durante un script); código 1 errores fatales propios; 2 fallo de conexión |
| `sqlplus` | `WHENEVER SQLERROR EXIT SQL.SQLCODE` (o `EXIT FAILURE`) y `WHENEVER OSERROR EXIT FAILURE`; sin ellos, `sqlplus` termina con 0 aunque haya errores |
| `rman` | Código distinto de 0 si algún comando falla; revisar también el log (`RMAN-`, `ORA-`) |
| `pgbackrest` | Códigos de salida documentados por tipo de error |
| `pg_dump`/`pg_restore` | Distinto de 0 en error; `pg_restore` sin `--exit-on-error` continúa y termina con código distinto de 0 si hubo errores |
| `patronictl`, `dgmgrl` | Códigos de salida; revisar la salida para estados intermedios |

Un error frecuente es confiar en el código de salida de `sqlplus` **sin** `WHENEVER SQLERROR`: el script continúa como si nada.

---

## 4. Funcionamiento interno

### 4.1 Las trampas de `set -e`

```bash
set -e

f() {
  false               # con set -e debería terminar...
  echo "sigo"         # ...pero si f se llama en un if, se ejecuta esto
}
if f; then echo "f OK"; fi      # imprime "sigo" y "f OK"

local v=$(false)      # dentro de una función: el fallo de false se pierde (código de 'local')
v=$(false)            # sin 'local': sí detiene el script

cmd | grep algo       # sin pipefail: solo cuenta el código de grep
```

Recomendaciones:

- Declarar y asignar por separado: `local v; v=$(cmd)`.
- Usar `pipefail`.
- No confiar en `-e` dentro de funciones usadas en condiciones; comprobar explícitamente.
- Comprobar explícitamente los pasos críticos.

### 4.2 Orden de ejecución de los traps

1. Un comando falla con `-e` activo → se ejecuta `trap ERR` (si existe) → el shell inicia la salida → se ejecuta `trap EXIT`.
2. Llega `SIGTERM` → se ejecuta `trap TERM` (si existe) → si el manejador llama a `exit`, se ejecuta `trap EXIT`.
3. Dentro de `trap EXIT`, `$?` contiene el código con el que el script está terminando (puede usarse para registrar el resultado).

### 4.3 Procesos hijos y señales

- Si el script lanza procesos en segundo plano, al recibir `SIGTERM` debe **propagar** la señal o esperar a que terminen, para no dejar procesos huérfanos (por ejemplo, un `pg_dump` que sigue ejecutándose).
- Un patrón habitual: guardar los PIDs y, en el `trap TERM`, enviarles la señal y hacer `wait`.
- Bajo systemd, la unidad puede configurarse para terminar todo el grupo de procesos (`KillMode`), día 5.

### 4.4 Reintentos seguros

Un reintento solo es seguro si la operación es **idempotente** o si el estado tras el fallo es conocido:

| Operación | ¿Reintentable? |
|---|---|
| Consultas de lectura, comprobaciones | Sí |
| Conexión al servidor | Sí |
| Transacción con `serialization_failure` (40001) o *deadlock* (40P01) | Sí (la transacción se revierte) |
| Subida de un archivo de backup a un repositorio | Normalmente sí (sobrescritura o verificación de existencia) |
| `DROP`, `DELETE`, promoción de una réplica | **No** sin comprobar el estado actual |
| Backup completo que falló a mitad | Depende de la herramienta (muchas lo gestionan; verificar) |

---

## 5. Conceptos técnicos importantes

### 5.1 Mensajes de error útiles

Un buen mensaje de error responde: **qué** se intentaba, **sobre qué** objeto, **qué** ocurrió y, si es posible, **qué hacer**:

| Mal | Bien |
|---|---|
| `Error` | `ERROR backup_pg.sh: el backup completo de la stanza pg-erp falló (pgbackrest código 56). Ver /var/log/pgbackrest/pg-erp-backup.log` |
| `No se puede conectar` | `ERROR check_lag.sh: sin conexión a db02:5432 (timeout 5 s) — comprobar el estado del nodo en patronictl list` |

### 5.2 Códigos de salida y monitorización

- El planificador (cron/systemd) y las herramientas de monitorización interpretan el **código de salida**: 0 = OK.
- Los scripts de comprobación pueden seguir convenciones de monitorización (por ejemplo, 0 OK, 1 WARNING, 2 CRITICAL, 3 UNKNOWN en sistemas tipo Nagios).
- Documentar los códigos en la cabecera del script.

### 5.3 Fallos silenciosos frecuentes

| Fallo silencioso | Prevención |
|---|---|
| `sqlplus` sin `WHENEVER SQLERROR` | Siempre incluirlo |
| `psql` sin `ON_ERROR_STOP` | Siempre incluirlo |
| Tuberías sin `pipefail` (`pg_dump \| gzip > f.gz`) | `set -o pipefail` y comprobar `PIPESTATUS` |
| `local v=$(cmd)` | Separar declaración y asignación |
| Redirigir errores a `/dev/null` indiscriminadamente | Redirigir a un log; solo silenciar lo realmente irrelevante |
| `cmd \|\| true` para "evitar que falle" | Solo si el fallo es realmente aceptable, con comentario |
| No revisar el log de herramientas que escriben errores ahí (RMAN) | Buscar patrones de error en el log además del código |

### 5.4 Depuración

| Técnica | Uso |
|---|---|
| `bash -n script.sh` | Comprobar la sintaxis sin ejecutar |
| `bash -x script.sh` / `set -x` | Traza de cada comando ejecutado (cuidado: puede mostrar secretos) |
| `PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: '` | Traza con archivo, línea y función |
| `BASH_XTRACEFD` | Enviar la traza a un descriptor/archivo separado |
| ShellCheck | Detectar errores antes de ejecutar |

---

## 6. Ejemplos ilustrativos

### 6.1 Cabecera con manejo de errores, limpieza y señales

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
readonly SCRIPT_NAME="${0##*/}"

TMPDIR_SCRIPT=""
LOCK_FD=9

cleanup() {
  local rc=$?
  [[ -n "$TMPDIR_SCRIPT" && -d "$TMPDIR_SCRIPT" ]] && rm -rf -- "$TMPDIR_SCRIPT"
  if (( rc == 0 )); then
    printf '%s: finalizado correctamente\n' "$SCRIPT_NAME" >&2
  else
    printf '%s: finalizado con error (código %d)\n' "$SCRIPT_NAME" "$rc" >&2
  fi
  exit "$rc"
}

on_error() {
  local rc=$? line=$1 cmd=$2
  printf '%s: ERROR código %d en la línea %d (función %s): %s\n' \
         "$SCRIPT_NAME" "$rc" "$line" "${FUNCNAME[1]:-main}" "$cmd" >&2
}

on_signal() {
  printf '%s: señal %s recibida, terminando\n' "$SCRIPT_NAME" "$1" >&2
  exit 130
}

trap cleanup EXIT
trap 'on_error "$LINENO" "$BASH_COMMAND"' ERR
trap 'on_signal INT' INT
trap 'on_signal TERM' TERM

TMPDIR_SCRIPT=$(mktemp -d "/tmp/${SCRIPT_NAME}.XXXXXX")
```

**Qué representa:** cualquier fallo queda registrado con su línea, función y comando; las señales terminan ordenadamente; y la limpieza de temporales se ejecuta siempre, conservando el código de salida original.

### 6.2 Dump atómico y verificado

```bash
dump_atomico() {        # <db> <destino_final>
  local db="$1" destino="$2" tmp
  tmp=$(mktemp "${destino}.tmp.XXXXXX")

  if ! pg_dump -Fc -Z 6 -d "$db" -f "$tmp" 2> "${tmp}.err"; then
    log_error "pg_dump de $db falló: $(tail -n 5 "${tmp}.err")"
    rm -f -- "$tmp" "${tmp}.err"
    return 1
  fi

  if ! pg_restore -l "$tmp" > /dev/null 2>> "${tmp}.err"; then
    log_error "El archivo de $db no es legible por pg_restore"
    rm -f -- "$tmp" "${tmp}.err"
    return 1
  fi

  mv -f -- "$tmp" "$destino"          # atómico en el mismo sistema de archivos
  rm -f -- "${tmp}.err"
  log_info "Dump de $db completado: $destino ($(du -h "$destino" | cut -f1))"
}
```

**Qué representa:** el archivo definitivo solo aparece si el dump terminó correctamente y es legible; nunca queda un dump truncado con el nombre "bueno". El temporal se crea junto al destino para que `mv` sea un renombrado atómico dentro del mismo sistema de archivos.

### 6.3 Reintentos con espera exponencial

```bash
# retry <intentos> <espera_inicial_s> <comando...>
retry() {
  local intentos="$1" espera="$2"; shift 2
  local n=1 rc
  while true; do
    rc=0
    "$@" || rc=$?              # capturar aquí: tras un "if" sin rama ejecutada, $? vale 0
    if (( rc == 0 )); then return 0; fi
    if (( n >= intentos )); then
      log_error "Fallo definitivo tras $n intentos (código $rc): $(printf '%q ' "$@")"
      return "$rc"
    fi
    log_warn "Intento $n fallido (código $rc); reintento en ${espera}s"
    sleep "$espera"
    (( n++ ))
    espera=$(( espera * 2 > 60 ? 60 : espera * 2 ))
  done
}

retry 5 2 pg_isready -q -h db01 -p 5432 -t 5
retry 3 10 pgbackrest --stanza=pg-erp check
```

**Qué representa:** reintentos acotados para operaciones idempotentes ante fallos transitorios, con espera creciente (máximo 60 s) y registro de cada intento.

### 6.4 Comprobar todos los componentes de una tubería

```bash
pg_dump -d erp -Fp | zstd -T0 -q -o /backups/erp.sql.zst
estados=("${PIPESTATUS[@]}")
if (( estados[0] != 0 || estados[1] != 0 )); then
  log_error "Dump comprimido fallido: pg_dump=${estados[0]} zstd=${estados[1]}"
  rm -f /backups/erp.sql.zst
  exit 1
fi
```

**Qué representa:** sin esta comprobación (o `pipefail`), un `pg_dump` fallido seguido de una compresión correcta produciría un archivo comprimido vacío o truncado y un código de salida 0.

### 6.5 Errores parciales en tareas independientes

```bash
main() {
  local -a fallidas=()
  local db
  for db in erp crm bi; do
    if ! dump_atomico "$db" "/backups/logicos/${db}_$(date +%F).dump"; then
      fallidas+=("$db")
    fi
  done
  if (( ${#fallidas[@]} > 0 )); then
    log_error "Dumps fallidos: ${fallidas[*]}"
    exit 1
  fi
}
```

**Qué representa:** el fallo de una base de datos no impide intentar las demás, pero el script termina con error indicando cuáles fallaron, para que la monitorización lo detecte.

### 6.6 Oracle: RMAN y SQL*Plus con detección de errores

```bash
rman_backup() {
  local log="/var/log/dba/rman_$(date +%F_%H%M).log"
  if ! rman target / log="$log" <<'RMAN'
RUN {
  BACKUP INCREMENTAL LEVEL 1 DATABASE PLUS ARCHIVELOG;
  DELETE NOPROMPT OBSOLETE;
}
EXIT
RMAN
  then
    log_error "RMAN terminó con error; ver $log"
    grep -E 'RMAN-[0-9]+|ORA-[0-9]+' "$log" | head -n 20 >&2
    return 1
  fi
  if grep -qE 'RMAN-0[0-9]{4}|ORA-[0-9]{5}' "$log"; then
    log_warn "RMAN terminó con código 0 pero el log contiene errores; revisar $log"
    return 3
  fi
}
```

**Qué representa:** se comprueba el código de salida de RMAN y, además, se buscan mensajes de error en el log como salvaguarda adicional (los patrones deben ajustarse para no considerar mensajes informativos como errores).

### 6.7 Traza de depuración con contexto

```bash
export PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: '
exec 5> "/tmp/${SCRIPT_NAME}.trace"
BASH_XTRACEFD=5
set -x
```

**Qué representa:** traza detallada enviada a un archivo aparte (sin mezclarse con la salida normal), útil para depurar; debe desactivarse en producción o asegurarse de que no expone secretos.

---

## 7. Comparación entre motores

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Detener ante errores SQL | `psql -v ON_ERROR_STOP=1` (código 3) | `WHENEVER SQLERROR EXIT SQL.SQLCODE` |
| Errores del sistema operativo en el cliente | Código de salida de `psql` | `WHENEVER OSERROR EXIT FAILURE` |
| Herramienta de backup | `pgbackrest` / `pg_dump` (códigos documentados) | `rman` (código + log) |
| Errores reintentables | SQLSTATE `40001`, `40P01`, errores de conexión | `ORA-00060` (deadlock), `ORA-08177` (serialización), errores de red (`ORA-12xxx`) |
| Atomicidad de resultados | Archivo temporal + verificación (`pg_restore -l`) + `mv` | Ídem con validación (`RESTORE ... VALIDATE`) cuando aplique |

---

## 8. Enfoque profesional DBA

- **Activar el modo estricto** (`set -Eeuo pipefail`) conociendo sus excepciones, y **comprobar explícitamente** los pasos críticos.
- **Configurar los clientes** para fallar ante errores (`ON_ERROR_STOP`, `WHENEVER SQLERROR`).
- **Usar `trap EXIT`** para la limpieza y **`trap ERR`** para registrar el contexto de los fallos.
- **Clasificar errores** y reintentar solo los transitorios en operaciones idempotentes.
- **Hacer atómicos** los resultados (temporal + verificación + renombrado).
- **Definir y documentar códigos de salida** significativos.
- **Nunca silenciar errores** sin justificación; registrar todo lo relevante (día 4).

---

## 9. Consideraciones técnicas

- **`set -e` no detiene** en condiciones, funciones llamadas en condiciones ni `local var=$(...)`.
- **`pipefail`** puede marcar como fallo situaciones legítimas (SIGPIPE con `head`).
- **`SIGKILL`** no se puede capturar: diseñar los recursos para liberarse solos.
- **Procesos en segundo plano** deben gestionarse al recibir señales.
- **Las trazas (`set -x`)** pueden revelar secretos.
- **Los códigos de salida** de las herramientas cambian poco, pero conviene verificarlos en su documentación.

---

## 10. Resumen conceptual

- El **manejo de errores** detecta fallos, decide la respuesta, **limpia** recursos e **informa** con códigos de salida y mensajes útiles.
- **Modo estricto** `set -Eeuo pipefail` como red de seguridad, con matices importantes de `-e`; **comprobación explícita** de los pasos críticos.
- **`trap`**: `EXIT` para limpieza garantizada, `ERR` para registrar el contexto, `INT`/`TERM` para terminar ordenadamente.
- **Clasificación** de errores: validación, precondición, transitorios (reintentar), permanentes, parciales, críticos (revertir).
- **Atomicidad** con archivos temporales, verificación y `mv`.
- Clientes: **`psql -v ON_ERROR_STOP=1`**, **`WHENEVER SQLERROR EXIT`**, códigos y logs de **RMAN** y **pgBackRest**; comprobar **`PIPESTATUS`** en tuberías.

---

## 11. Referencias y documentación

- [GNU Bash Reference Manual — The Set Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)
- [GNU Bash Reference Manual — Signals / trap](https://www.gnu.org/software/bash/manual/html_node/Signals.html)
- [Greg's Wiki — BashFAQ/105: Why doesn't set -e do what I expected?](https://mywiki.wooledge.org/BashFAQ/105)
- [PostgreSQL — psql (Exit Status, ON_ERROR_STOP)](https://www.postgresql.org/docs/current/app-psql.html)
- [PostgreSQL — Appendix A. Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [Oracle SQL*Plus User's Guide and Reference — WHENEVER SQLERROR / OSERROR](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database Backup and Recovery Reference — RMAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)
- [pgBackRest — Command Reference](https://pgbackrest.org/command.html)

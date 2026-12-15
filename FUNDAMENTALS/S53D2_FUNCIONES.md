# Semana 53 · Día 2 — Automatización e infraestructura como código: Funciones

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Funciones en Bash y bibliotecas reutilizables para tareas DBA
> **Tecnologías:** GNU Bash 5.x; clientes `psql` y `sqlplus`/`rman`. Las características que dependen de la versión de Bash se indican.

---

## 1. Introducción

### 1.1 Definición

Una **función** en Bash es un bloque de comandos con **nombre**, que se define una vez y se invoca como si fuera un comando más, recibiendo **argumentos posicionales** y devolviendo un **código de salida** (y, opcionalmente, datos por la salida estándar). Las funciones permiten **dividir** un script en piezas con una responsabilidad clara, **reutilizarlas** entre scripts mediante **bibliotecas** y **probarlas** por separado.

### 1.2 Propósito

- **Estructurar** los scripts: un flujo principal legible (`main`) que llama a funciones con nombres descriptivos.
- **Eliminar duplicación**: una única implementación de tareas comunes (conectar a una base de datos, registrar mensajes, comprobar el rol de un nodo, enviar alertas).
- **Encapsular** detalles (opciones de `psql`, entorno de Oracle) detrás de interfaces simples.
- **Facilitar el mantenimiento y las pruebas**.

### 1.3 Importancia y contexto

En el día 1 se vio la estructura de un script profesional; las funciones son su columna vertebral. Un equipo DBA que automatiza a escala termina desarrollando una **biblioteca común** (registro, ejecución de SQL, comprobaciones de rol, gestión de bloqueos, notificaciones) que todos los scripts reutilizan. Esta lección prepara ese diseño, que se complementará con el manejo de errores (día 3) y el registro (día 4).

---

## 2. Fundamentos y conceptos

### 2.1 Definición e invocación

```bash
nombre_funcion() {
  comandos
}

nombre_funcion arg1 arg2
```

- La función debe estar **definida antes** de ser invocada (en orden de ejecución).
- La sintaxis alternativa `function nombre { ... }` es específica de Bash; la forma `nombre() { ... }` es la más portable y habitual.

### 2.2 Argumentos

| Variable | Contenido |
|---|---|
| `$1`, `$2`, ... `${10}` | Argumentos posicionales de la función |
| `$#` | Número de argumentos |
| `"$@"` | Todos los argumentos, cada uno como palabra separada (forma correcta de reenviarlos) |
| `"$*"` | Todos los argumentos unidos en una sola cadena |
| `$0` | Nombre del **script** (no de la función) |
| `FUNCNAME` | Array con la pila de llamadas de funciones (`${FUNCNAME[0]}` = función actual) |
| `shift [n]` | Desplaza los argumentos |

### 2.3 Ámbito de las variables

- Por defecto, las variables de Bash son **globales**: una variable asignada dentro de una función modifica la del script.
- **`local`** declara variables con ámbito de la función (y visibles en las funciones que esta llame: ámbito **dinámico**).
- Buena práctica: declarar **todas** las variables internas de una función como `local`.

```bash
contar() {
  local n=0           # sin 'local', sobrescribiría una variable global 'n'
  ...
}
```

### 2.4 Devolver resultados

| Mecanismo | Uso | Limitación |
|---|---|---|
| **Código de salida** (`return N`, 0–255) | Éxito/fallo, estados | Solo enteros pequeños |
| **Salida estándar** + sustitución de comandos `resultado=$(funcion)` | Devolver datos (texto) | Se ejecuta en un **subshell**: los cambios de variables dentro se pierden; coste de crear el subshell |
| **Variable global** convenida | Devolver datos sin subshell | Acoplamiento; riesgo de colisiones |
| **Referencia por nombre** (`declare -n`, Bash 4.3+) | La función escribe en una variable cuyo nombre recibe como argumento | Evitar colisiones de nombres entre la referencia y la variable apuntada |

Regla práctica: **código de salida para el éxito/fallo**, **salida estándar para datos simples**, **nameref** para devolver arrays o varios valores.

### 2.5 Separar datos y mensajes

- La salida estándar (**stdout**) de una función que devuelve datos debe contener **solo datos**.
- Los mensajes informativos y de error deben ir a **stderr** (`>&2`) o a la función de registro, para no contaminar los datos capturados con `$(...)`.

---

## 3. Arquitectura: bibliotecas de funciones

### 3.1 Biblioteca común

Un archivo con funciones reutilizables que los scripts cargan con **`source`** (o `.`):

```bash
# En cada script
readonly LIB_DIR="/opt/dba/lib"
# shellcheck source=/opt/dba/lib/dba_common.sh
source "${LIB_DIR}/dba_common.sh"
```

Contenido típico de una biblioteca DBA:

| Módulo / función | Responsabilidad |
|---|---|
| `log_info`, `log_warn`, `log_error`, `die` | Registro y terminación con mensaje (día 4) |
| `require_cmd` | Comprobar que existen los comandos necesarios |
| `require_user` | Comprobar el usuario del sistema operativo (por ejemplo, `postgres`/`oracle`) |
| `pg_query`, `pg_scalar` | Ejecutar SQL en PostgreSQL con las opciones correctas |
| `pg_is_primary` | Comprobar el rol del nodo |
| `ora_env`, `ora_query` | Preparar el entorno de Oracle y ejecutar SQL |
| `ora_role` | Rol de la base de datos (`PRIMARY`, `PHYSICAL STANDBY`) |
| `acquire_lock` | Bloqueo exclusivo con `flock` (día 5) |
| `notify` | Envío de alertas (correo, webhook) |
| `confirm` | Confirmación interactiva (y su desactivación en modo no interactivo) |
| `run` | Ejecutar un comando respetando el modo simulación |

### 3.2 Principios de diseño

| Principio | Aplicación |
|---|---|
| **Responsabilidad única** | Cada función hace una cosa |
| **Nombres descriptivos** con prefijo por módulo | `pg_`, `ora_`, `log_` evitan colisiones |
| **Interfaz explícita** | Argumentos documentados; validar el número y formato |
| **Sin efectos secundarios ocultos** | No modificar variables globales salvo que sea su propósito documentado |
| **Variables `local`** | Siempre |
| **Idempotencia** cuando sea posible | Repetir la función no causa daños |
| **Biblioteca sin código "suelto"** | Al cargarla solo se definen funciones y constantes; no ejecuta acciones |
| **Protección contra doble carga** | Variable centinela (`[[ -n ${_DBA_COMMON_LOADED:-} ]] && return`) |
| **Versionado** | La biblioteca evoluciona con control de versiones (semana 55) |

### 3.3 Documentación de funciones

Una cabecera breve por función:

```bash
# pg_scalar <base_de_datos> <sql>
#   Ejecuta <sql> en <base_de_datos> y escribe en stdout el primer valor del resultado.
#   Devuelve 0 si la consulta se ejecuta correctamente; distinto de 0 en caso de error.
#   Ejemplo: edad=$(pg_scalar postgres "SELECT max(age(datfrozenxid)) FROM pg_database")
```

---

## 4. Funcionamiento interno

### 4.1 Funciones y subshells

- Llamar a una función con `$(funcion)` la ejecuta en un **subshell**: cualquier `exit` dentro termina solo el subshell, y las variables modificadas no se ven fuera.
- Una función que llama a `exit` sin subshell **termina todo el script** (útil en `die`, peligroso en funciones de biblioteca de uso general: preferir `return` y que el llamador decida).
- `set -e` tiene comportamientos sutiles dentro de funciones llamadas en contextos condicionales (`if funcion; then`, `funcion || ...`): los errores internos no detienen la función (día 3).

### 4.2 Ámbito dinámico

```bash
a() { local x=1; b; }
b() { echo "$x"; }      # imprime 1: b ve la variable local de a
```

Las funciones ven las variables `local` de quien las llama. Puede usarse deliberadamente, pero suele ser fuente de errores: es preferible pasar los datos como argumentos.

### 4.3 Recursividad y rendimiento

- Bash admite recursividad, pero es lento y con límites de profundidad (`FUNCNEST`).
- Cada sustitución de comandos crea un proceso: en bucles con miles de iteraciones, devolver datos por nameref o variable es mucho más rápido que `$(funcion)`.

### 4.4 Exportar funciones

`export -f funcion` hace visible una función en los procesos hijos Bash (por ejemplo, para `xargs bash -c 'funcion "$1"'`). Se usa con moderación: es específico de Bash y tiene implicaciones de seguridad si el entorno no es de confianza.

---

## 5. Conceptos técnicos importantes

### 5.1 Análisis de argumentos con `getopts`

```bash
parse_args() {
  local OPTIND opt
  while getopts ":d:H:p:nvh" opt; do
    case "$opt" in
      d) DB="$OPTARG" ;;
      H) HOST="$OPTARG" ;;
      p) PORT="$OPTARG" ;;
      n) DRY_RUN=1 ;;
      v) VERBOSE=1 ;;
      h) usage; exit 0 ;;
      :) die "La opción -$OPTARG requiere un valor" ;;
      \?) die "Opción no válida: -$OPTARG" ;;
    esac
  done
  shift $((OPTIND - 1))
  ARGS=("$@")
}
```

- `getopts` gestiona opciones cortas; para opciones largas (`--database`) se usa un bucle `case` manual o `getopt` (GNU), con cuidado de portabilidad.
- `local OPTIND` permite llamar a `getopts` en funciones sin interferencias.

### 5.2 Patrón "run" para el modo simulación

```bash
run() {
  if (( ${DRY_RUN:-0} )); then
    log_info "[SIMULACIÓN] $(printf '%q ' "$@")"
  else
    "$@"
  fi
}

run pgbackrest --stanza=pg-erp --type=full backup
run rm -f -- "${OLD_FILE:?}"
```

Todas las acciones con efectos pasan por `run`; en modo simulación solo se registran. El comando se recibe como **array de argumentos** (`"$@"`), nunca como cadena interpretada (`eval`), lo que evita problemas de comillas e inyección.

### 5.3 Funciones "envoltorio" de clientes de base de datos

Encapsular las opciones de los clientes garantiza un comportamiento uniforme:

| Aspecto | Encapsulado en la función |
|---|---|
| Opciones de seguridad | `-X -v ON_ERROR_STOP=1` en `psql`; `WHENEVER SQLERROR EXIT` en `sqlplus` |
| Formato de salida | Sin cabeceras, separador fijo |
| Identificación | `PGAPPNAME`, `MODULE`/`ACTION` en Oracle (`DBMS_APPLICATION_INFO`) |
| Tiempos máximos | `statement_timeout`, `connect_timeout` |
| Registro | Registrar la consulta ejecutada (sin datos sensibles) y su duración |

### 5.4 Pruebas de funciones

- Las funciones de una biblioteca pueden probarse con frameworks como **Bats** (*Bash Automated Testing System*) o **shUnit2**, ejecutándolas con entradas controladas y comprobando su salida y su código de retorno.
- Las funciones que acceden a bases de datos se prueban contra contenedores o instancias de prueba (semana 57).

---

## 6. Ejemplos ilustrativos

### 6.1 Biblioteca común (extracto)

```bash
# /opt/dba/lib/dba_common.sh — Biblioteca común de scripts DBA
[[ -n "${_DBA_COMMON_LOADED:-}" ]] && return 0
readonly _DBA_COMMON_LOADED=1

# ---------- Registro (versión simple; ver día 4) ----------
_ts()      { date '+%Y-%m-%dT%H:%M:%S%z'; }
log_info() { printf '%s [INFO]  %s: %s\n' "$(_ts)" "${SCRIPT_NAME:-script}" "$*" >&2; }
log_warn() { printf '%s [WARN]  %s: %s\n' "$(_ts)" "${SCRIPT_NAME:-script}" "$*" >&2; }
log_error(){ printf '%s [ERROR] %s: %s\n' "$(_ts)" "${SCRIPT_NAME:-script}" "$*" >&2; }
die()      { log_error "$*"; exit "${2:-1}"; }

# ---------- Requisitos ----------
# require_cmd <cmd> [<cmd>...]
require_cmd() {
  local c
  for c in "$@"; do
    command -v "$c" > /dev/null 2>&1 || die "Comando requerido no encontrado: $c"
  done
}

# require_user <usuario>
require_user() {
  [[ "$(id -un)" == "$1" ]] || die "Este script debe ejecutarse como el usuario '$1'"
}

# ---------- Ejecución con modo simulación ----------
run() {
  if (( ${DRY_RUN:-0} )); then
    log_info "[SIMULACIÓN] $(printf '%q ' "$@")"
  else
    "$@"
  fi
}
```

**Qué representa:** funciones pequeñas con nombres claros, protección contra doble carga y mensajes a stderr, para que los scripts que capturan datos con `$(...)` no los mezclen con el registro.

### 6.2 Funciones para PostgreSQL

```bash
# pg_query <db> <sql> [var=valor ...]
#   Ejecuta SQL y escribe filas separadas por tabuladores en stdout.
pg_query() {
  local db="$1" sql="$2"; shift 2
  local -a vars=()
  local kv
  for kv in "$@"; do vars+=(-v "$kv"); done
  PGAPPNAME="${PGAPPNAME:-${SCRIPT_NAME:-dba_script}}" \
  psql -X -q -A -t -F $'\t' -v ON_ERROR_STOP=1 "${vars[@]}" -d "$db" <<< "$sql"
}

# pg_scalar <db> <sql> [var=valor ...]  → primer valor
pg_scalar() {
  local r
  r=$(pg_query "$@") || return
  printf '%s\n' "${r%%$'\t'*}" | head -n 1
}

# pg_is_primary [<db>] → código 0 si el nodo local es primario
pg_is_primary() {
  local r
  r=$(pg_scalar "${1:-postgres}" "SELECT NOT pg_is_in_recovery()") || return 2
  [[ "$r" == "t" ]]
}
```

```bash
# Uso
if pg_is_primary; then
  edad=$(pg_scalar postgres "SELECT max(age(datfrozenxid)) FROM pg_database")
  (( edad > 1000000000 )) && log_warn "Edad de XID elevada: $edad"
else
  log_info "Nodo réplica: se omite la comprobación"
fi
```

**Qué representa:** las opciones correctas de `psql` quedan centralizadas; los scripts usan funciones con significado (`pg_is_primary`) en lugar de repetir comandos. `pg_is_primary` distingue tres resultados: 0 (primario), 1 (réplica), 2 (error), lo que permite decisiones seguras. El SQL se pasa por la entrada estándar (*here-string*) y no con `-c`, porque `psql` solo sustituye sus variables (`:'var'`) en el texto que procesa él mismo, no en las cadenas de `-c`, que envía directamente al servidor.

### 6.3 Funciones para Oracle

```bash
# ora_env <ORACLE_SID>
ora_env() {
  export ORACLE_SID="$1" ORAENV_ASK=NO
  # shellcheck disable=SC1091
  . /usr/local/bin/oraenv > /dev/null || return 1
}

# ora_query <sql>  → filas en stdout (conexión local como SYSDBA)
ora_query() {
  sqlplus -s -L / as sysdba <<SQL
WHENEVER SQLERROR EXIT SQL.SQLCODE
WHENEVER OSERROR EXIT FAILURE
SET HEADING OFF FEEDBACK OFF PAGESIZE 0 LINESIZE 32767 TRIMSPOOL ON VERIFY OFF TAB OFF
$1
EXIT
SQL
}

# ora_role → PRIMARY | PHYSICAL STANDBY | ...
ora_role() {
  ora_query "SELECT database_role FROM v\$database;" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//'
}
```

```bash
ora_env ORCL || die "No se pudo preparar el entorno de ORCL"
rol=$(ora_role) || die "No se pudo obtener el rol"
[[ "$rol" == "PRIMARY" ]] || { log_info "ORCL no es primaria ($rol): fin"; exit 0; }
```

**Qué representa:** el equivalente para Oracle; el here-document sin comillas permite insertar el SQL recibido (por eso el `$` de `v$database` se escapa). El SQL pasado a `ora_query` debe ser **constante o validado**, nunca construido con entradas no controladas.

### 6.4 Devolver varios valores con una referencia (nameref)

```bash
# pg_db_info <db> <nombre_array_asociativo>
pg_db_info() {
  local db="$1"
  local -n _out="$2"            # referencia a la variable del llamador (Bash 4.3+)
  local tam conns
  tam=$(pg_scalar postgres "SELECT pg_size_pretty(pg_database_size(:'db'))" "db=$db") || return
  conns=$(pg_scalar postgres "SELECT count(*) FROM pg_stat_activity WHERE datname = :'db'" "db=$db") || return
  _out=( [tamano]="$tam" [conexiones]="$conns" )
}

declare -A info
pg_db_info erp info && printf 'erp: %s, %s conexiones\n' "${info[tamano]}" "${info[conexiones]}"
```

**Qué representa:** una función que "devuelve" un array asociativo sin subshell, usando una referencia por nombre; el prefijo `_out` reduce el riesgo de colisión con el nombre de la variable del llamador.

### 6.5 Script principal estructurado con funciones

```bash
#!/usr/bin/env bash
# check_backups.sh — Verifica la antigüedad del último backup de cada stanza de pgBackRest.
set -Eeuo pipefail
readonly SCRIPT_NAME="${0##*/}"
source /opt/dba/lib/dba_common.sh

MAX_HORAS=26

usage() { printf 'Uso: %s [-m horas_max] [-n]\n' "$SCRIPT_NAME"; }

parse_args() {
  local OPTIND opt
  while getopts ":m:nh" opt; do
    case "$opt" in
      m) MAX_HORAS="$OPTARG" ;;
      n) DRY_RUN=1 ;;
      h) usage; exit 0 ;;
      *) usage; exit 2 ;;
    esac
  done
}

ultima_copia_epoch() {          # <stanza> → epoch del último backup
  pgbackrest --stanza="$1" info --output=json | jq -r '.[0].backup | last | .timestamp.stop // 0'
}

comprobar_stanza() {            # <stanza> → 0 OK, 1 antiguo
  local stanza="$1" ultimo ahora horas
  ultimo=$(ultima_copia_epoch "$stanza")
  ahora=$(date +%s)
  horas=$(( (ahora - ultimo) / 3600 ))
  if (( horas > MAX_HORAS )); then
    log_warn "Stanza $stanza: último backup hace ${horas} h (> ${MAX_HORAS} h)"
    return 1
  fi
  log_info "Stanza $stanza: último backup hace ${horas} h"
}

main() {
  parse_args "$@"
  require_cmd pgbackrest jq
  local fallos=0 s
  for s in pg-erp pg-crm pg-bi; do
    comprobar_stanza "$s" || (( ++fallos ))
  done
  (( fallos == 0 )) || die "$fallos stanza(s) con backups antiguos" 3
}

main "$@"
```

**Qué representa:** un script cuyo `main` se lee como una descripción del procedimiento; cada función tiene una responsabilidad y un contrato claro, y el código de salida final permite que el planificador y la monitorización detecten el problema. (El formato JSON de `pgbackrest info` depende de la versión.)

---

## 7. Comparación entre motores

| Función de biblioteca | PostgreSQL | Oracle |
|---|---|---|
| Preparar el entorno | Variables `PG*`, `.pgpass` | `oraenv` (`ORACLE_SID`, `ORACLE_HOME`), wallet |
| Ejecutar SQL | `psql -X -A -t -v ON_ERROR_STOP=1` | `sqlplus -s -L` + `WHENEVER SQLERROR EXIT` |
| Parámetros seguros | Variables de `psql` (`:'var'`) | Variables bind/sustitución con validación previa |
| Rol del nodo | `pg_is_in_recovery()`, API de Patroni | `V$DATABASE.DATABASE_ROLE`, `dgmgrl` |
| Identificar el script | `PGAPPNAME` | `DBMS_APPLICATION_INFO.SET_MODULE` |

---

## 8. Enfoque profesional DBA

- **Estructurar los scripts** con funciones de responsabilidad única y un `main` legible.
- **Usar `local`** para todas las variables internas y pasar datos como argumentos.
- **Separar datos (stdout) y mensajes (stderr/log)**.
- **Construir una biblioteca común** versionada (registro, requisitos, ejecución de SQL, roles, bloqueos, notificaciones, modo simulación).
- **Encapsular los clientes de base de datos** con opciones seguras y uniformes.
- **Diseñar códigos de retorno** significativos (0 éxito, distintos valores para distintos fallos).
- **Probar** las funciones de la biblioteca (Bats/shUnit2) y pasar ShellCheck.

---

## 9. Consideraciones técnicas

- **Variables sin `local`** contaminan el ámbito global.
- **`$(funcion)`** ejecuta en subshell: los cambios de variables y los `exit` no afectan al script.
- **`return`** solo devuelve enteros 0–255.
- **`set -e`** no se aplica dentro de funciones llamadas en contextos condicionales (día 3).
- **Namerefs** requieren Bash 4.3+ y cuidado con colisiones de nombres.
- **Las bibliotecas** no deben ejecutar acciones al cargarse.
- **`eval`** debe evitarse: los comandos se pasan como arrays.

---

## 10. Resumen conceptual

- Las **funciones** dividen los scripts en piezas con responsabilidad única, reutilizables y probables.
- Reciben **argumentos posicionales** (`$1`, `"$@"`), devuelven **códigos de salida** (`return`) y datos por **stdout** o mediante **namerefs**.
- **`local`** limita el ámbito (que en Bash es **dinámico**); por defecto las variables son globales.
- Las **bibliotecas** (`source`) centralizan registro, requisitos, ejecución de SQL, comprobaciones de rol, bloqueos, notificaciones y modo simulación.
- Patrones clave: **`getopts`**, **`run`** para simulación, **envoltorios** de `psql`/`sqlplus`, separación **stdout/stderr**.
- Diseño: nombres con prefijo, interfaz documentada, sin efectos ocultos, idempotencia, versionado y pruebas.

---

## 11. Referencias y documentación

- [GNU Bash Reference Manual — Shell Functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
- [GNU Bash Reference Manual — Bash Builtins (local, declare -n, getopts)](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html)
- [Greg's Wiki — BashFAQ (funciones, getopts, valores de retorno)](https://mywiki.wooledge.org/BashFAQ)
- [Google Shell Style Guide — Functions](https://google.github.io/styleguide/shellguide.html)
- [Bats-core (Bash Automated Testing System)](https://github.com/bats-core/bats-core)
- [ShellCheck](https://www.shellcheck.net/)
- [PostgreSQL — psql (variables, -v)](https://www.postgresql.org/docs/current/app-psql.html)
- [Oracle SQL*Plus User's Guide and Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)

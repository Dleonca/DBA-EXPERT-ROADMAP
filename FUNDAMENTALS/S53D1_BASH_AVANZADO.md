# Semana 53 · Día 1 — Automatización e infraestructura como código: Bash avanzado

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Bash avanzado para la automatización de tareas DBA
> **Tecnologías:** GNU Bash 5.x en Linux; clientes `psql` (PostgreSQL 16/17/18) y `sqlplus`/`rman` (Oracle 19c/23ai). Algunas características dependen de la versión de Bash (se indica cuando aplica).

---

## 1. Introducción

### 1.1 Definición

**Bash** (*Bourne Again SHell*) es el intérprete de comandos más extendido en los sistemas Linux donde se ejecutan PostgreSQL y Oracle. Además de interfaz interactiva, es un **lenguaje de scripting** con variables, estructuras de control, funciones, arrays, expansiones y gestión de procesos, que permite **encadenar** herramientas del sistema (`psql`, `sqlplus`, `rman`, `pgbackrest`, `patronictl`, `systemctl`...) en procedimientos automatizados.

"Bash avanzado" se refiere a usar el lenguaje con **rigor**: entender cómo expande y separa las palabras, cómo gestiona procesos y códigos de salida, cómo maneja datos estructurados y cómo escribir scripts **robustos, seguros y mantenibles**, en lugar de listas de comandos frágiles.

### 1.2 Propósito

- Automatizar tareas repetitivas: backups, verificaciones, informes, limpieza, rotaciones, comprobaciones de salud.
- Implementar **runbooks como código** (S52D4) con salvaguardas.
- Integrar herramientas heterogéneas (base de datos, sistema operativo, almacenamiento, monitorización).
- Reducir errores humanos y obtener resultados reproducibles.

### 1.3 Importancia y contexto

La Etapa V trata la automatización y la administración a escala. Bash es el primer nivel: casi todos los servidores de bases de datos lo tienen, y gran parte de la operación diaria del DBA (y de los scripts heredados que encontrará) está escrita en él. Esta semana cubre el lenguaje (hoy), las funciones (día 2), el manejo de errores (día 3), el registro de actividad (día 4) y la programación de ejecuciones con cron y systemd (día 5). Las semanas siguientes tratan Python (54), Git (55) y Ansible (56).

---

## 2. Fundamentos y conceptos

### 2.1 Cómo procesa Bash una línea

Entender el **orden de las expansiones** evita la mayoría de los errores:

```text
1. Separación en tokens (palabras y operadores) y reconocimiento de comillas
2. Expansión de llaves                    {a,b}        → a b
3. Expansión de tilde                     ~postgres    → /var/lib/postgresql
4. Expansión de parámetros y variables    $var, ${var:-x}
5. Sustitución de comandos                $(comando)
6. Expansión aritmética                   $(( 1 + 2 ))
7. Separación de palabras (word splitting) según IFS  ← solo en resultados NO entrecomillados
8. Expansión de nombres de archivo (globbing)  *.dump ← solo en resultados NO entrecomillados
9. Eliminación de comillas
```

**Consecuencia práctica:** una variable **sin comillas** (`$archivo`) se separa en palabras y se interpreta como patrón de archivos; con comillas (`"$archivo"`) se mantiene como un único valor. La regla general es **entrecomillar siempre las expansiones** salvo que se quiera explícitamente lo contrario.

### 2.2 Comillas

| Forma | Comportamiento |
|---|---|
| `'texto'` | Literal: no hay expansiones |
| `"texto $var"` | Se expanden variables, sustituciones de comandos y aritmética; no hay separación de palabras ni globbing |
| `$'texto\n'` | Interpreta secuencias de escape (ANSI-C) |
| Sin comillas | Todas las expansiones + separación de palabras + globbing |

### 2.3 Expansión de parámetros

| Expresión | Resultado |
|---|---|
| `${var:-defecto}` | `defecto` si `var` no existe o está vacía |
| `${var:=defecto}` | Igual, y además asigna el valor |
| `${var:?mensaje}` | Si `var` no existe o está vacía, error con `mensaje` y termina (en scripts) |
| `${var:+alt}` | `alt` si `var` tiene valor |
| `${#var}` | Longitud |
| `${var#patrón}` / `${var##patrón}` | Elimina el prefijo más corto / más largo |
| `${var%patrón}` / `${var%%patrón}` | Elimina el sufijo más corto / más largo |
| `${var/a/b}` / `${var//a/b}` | Reemplaza la primera / todas las apariciones |
| `${var:inicio:longitud}` | Subcadena |
| `${var^^}` / `${var,,}` | Mayúsculas / minúsculas (Bash 4+) |
| `${!prefijo*}` | Nombres de variables que empiezan por el prefijo |

Estas expansiones evitan invocar procesos externos (`basename`, `sed`, `cut`) para manipulaciones simples.

### 2.4 Pruebas y aritmética

| Construcción | Uso |
|---|---|
| `[[ ... ]]` | Pruebas de Bash: comparación de cadenas (`==`, `!=`, patrones), expresiones regulares (`=~`), archivos (`-f`, `-d`, `-s`, `-r`), sin separación de palabras dentro |
| `(( ... ))` | Aritmética entera y comparaciones numéricas (`(( n > 10 ))`) |
| `[ ... ]` / `test` | Forma POSIX; más propensa a errores con variables vacías |

Tras `[[ $x =~ regex ]]`, los grupos capturados quedan en el array `BASH_REMATCH`.

### 2.5 Arrays

| Tipo | Declaración | Uso típico |
|---|---|---|
| **Indexado** | `bases=(erp crm fact)` | Listas de elementos |
| **Asociativo** (Bash 4+) | `declare -A puerto=([erp]=5432 [crm]=5433)` | Mapas clave → valor |

| Operación | Sintaxis |
|---|---|
| Todos los elementos (cada uno como palabra) | `"${bases[@]}"` |
| Número de elementos | `${#bases[@]}` |
| Claves de un asociativo | `"${!puerto[@]}"` |
| Añadir | `bases+=(bi)` |
| Leer líneas de un comando a un array | `mapfile -t lineas < <(comando)` |

Los arrays son la forma correcta de manejar **listas con espacios** y de construir **argumentos de comandos** de forma segura: `cmd "${args[@]}"`.

### 2.6 Redirecciones y procesos

| Construcción | Significado |
|---|---|
| `> archivo`, `>> archivo` | Salida estándar a archivo (sobrescribir / añadir) |
| `2> archivo`, `2>&1`, `&> archivo` | Error estándar; unir error a salida |
| `< archivo` | Entrada desde archivo |
| `<<'EOF' ... EOF` | *Here-document* literal (sin expansiones con la marca entrecomillada) |
| `<<< "texto"` | *Here-string* |
| `cmd1 \| cmd2` | Tubería: salida de cmd1 a entrada de cmd2 |
| `<(cmd)` / `>(cmd)` | Sustitución de procesos (un archivo virtual con la salida/entrada del comando) |
| `$(cmd)` | Sustitución de comandos (captura la salida) |
| `( ... )` | Subshell: cambios de variables y directorio no afectan al shell actual |
| `{ ...; }` | Agrupación en el shell actual |
| `cmd &` / `wait` | Ejecución en segundo plano y espera |

### 2.7 Códigos de salida

- Todo comando devuelve un **código de salida**: `0` = éxito; distinto de `0` = fallo (convención; algunos programas usan códigos específicos).
- `$?` contiene el código del último comando.
- En una tubería, `$?` es el del **último** comando; `PIPESTATUS` contiene los de todos; `set -o pipefail` hace que la tubería falle si falla cualquiera (día 3).
- `&&` y `||` encadenan según el éxito o el fallo.

---

## 3. Arquitectura: estructura de un script profesional

### 3.1 Esqueleto

```bash
#!/usr/bin/env bash
#
# nombre_script.sh — Descripción breve de lo que hace.
# Uso: nombre_script.sh -d <base_de_datos> [-n] [-v]
# Requisitos: psql 16+, acceso por .pgpass
#
set -Eeuo pipefail          # día 3: detener ante errores, variables no definidas, fallos en tuberías
IFS=$'\n\t'                 # separación de palabras solo por salto de línea y tabulador

readonly SCRIPT_NAME="${0##*/}"
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# --- Configuración (valores por defecto, sobrescribibles por entorno) ---
: "${PGHOST:=localhost}"
: "${LOG_DIR:=/var/log/dba}"

# --- Funciones (día 2) ---
usage() { ... }
log()   { ... }             # día 4
main()  { ... }

main "$@"
```

### 3.2 Elementos de un script robusto

| Elemento | Motivo |
|---|---|
| **Shebang** `#!/usr/bin/env bash` (o `#!/bin/bash`) | Garantiza Bash (no `sh`) |
| **Cabecera** con propósito, uso y requisitos | Mantenibilidad |
| **Modo estricto** (`set -Eeuo pipefail`) | Fallar pronto ante errores (con matices, día 3) |
| **Configuración** al principio, con valores por defecto | Adaptación sin editar el código |
| **Análisis de argumentos** (`getopts`) | Interfaz clara |
| **Validación de entradas** | Evitar acciones sobre objetos equivocados |
| **Funciones** con responsabilidad única | Legibilidad y reutilización |
| **Registro** (log) | Trazabilidad (día 4) |
| **Limpieza** con `trap` | Archivos temporales, bloqueos (día 3) |
| **Bloqueo** contra ejecuciones simultáneas | `flock` (día 5) |
| **Modo simulación** (`-n`/`DRY_RUN`) | Seguridad en operaciones destructivas |
| **Código de salida** significativo | Integración con planificadores y monitorización |
| **ShellCheck** | Análisis estático que detecta errores habituales |

### 3.3 Interacción con clientes de base de datos

| Cliente | Opciones recomendadas en scripts |
|---|---|
| **`psql`** | `-X` (no leer `.psqlrc`), `-v ON_ERROR_STOP=1` (fallar al primer error SQL), `-A -t` (salida sin alinear y sin cabeceras), `-F $'\t'` (separador), `-q` (silencioso), variables con `-v nombre=valor` y `:'nombre'` en el SQL (entrecomillado seguro), `PGAPPNAME` para identificar el script en `pg_stat_activity` |
| **`sqlplus`** | `-s` (silencioso), `-L` (un solo intento de conexión), `WHENEVER SQLERROR EXIT SQL.SQLCODE` y `WHENEVER OSERROR EXIT FAILURE`, `SET HEADING OFF FEEDBACK OFF PAGESIZE 0 ...` para salida limpia |
| **`rman`** | Código de salida distinto de 0 ante errores; `LOG=archivo` / `msglog`; scripts en archivos o here-documents |
| **`dgmgrl`**, **`patronictl`**, **`pgbackrest`** | Salidas en JSON cuando existe la opción (`patronictl list -f json`, `pgbackrest info --output=json`) para procesarlas con `jq` |

### 3.4 Credenciales

| Motor | Mecanismo seguro |
|---|---|
| PostgreSQL | `~/.pgpass` (permisos `0600`) o variable `PGPASSFILE`; autenticación `peer` local; certificados |
| Oracle | Autenticación del sistema operativo (`/ as sysdba` para tareas administrativas locales); **Secure External Password Store** (wallet con `mkstore`) para conexiones de red sin contraseña en claro |

**Nunca** contraseñas en el script, en argumentos de la línea de comandos (visibles en `ps`) ni en logs.

---

## 4. Funcionamiento interno

### 4.1 Subshells y su efecto

Cada **tubería**, **sustitución de comandos** y **`( ... )`** se ejecuta en un **subshell** (un proceso hijo). Las variables modificadas dentro no afectan al shell padre:

```bash
contador=0
psql -XAtc "SELECT datname FROM pg_database" | while read -r db; do
  (( contador++ ))            # se incrementa en el subshell de la tubería
done
echo "$contador"              # imprime 0
```

Soluciones: redirección desde sustitución de procesos (`done < <(psql ...)`), `mapfile`, o `shopt -s lastpipe` (en scripts no interactivos).

### 4.2 Lectura segura de líneas

```bash
while IFS= read -r linea; do
  ...
done < archivo
```

- `IFS=` evita que se recorten espacios al inicio y al final.
- `-r` evita que las barras invertidas se interpreten como escapes.
- Para separar campos: `IFS=$'\t' read -r db tamano edad <<< "$linea"`.

### 4.3 Entorno de Oracle

Los clientes de Oracle dependen de variables de entorno (`ORACLE_HOME`, `ORACLE_SID`, `PATH`, `LD_LIBRARY_PATH`, `TNS_ADMIN`, `NLS_LANG`). En scripts (y sobre todo bajo cron o systemd, que no cargan el perfil del usuario) deben establecerse explícitamente, por ejemplo con `oraenv` en modo no interactivo (`ORAENV_ASK=NO`) o definiéndolas en el script o en un archivo de entorno.

### 4.4 Ejecución en paralelo controlada

`&` y `wait` permiten ejecutar tareas en paralelo (por ejemplo, comprobaciones contra varios servidores). Es necesario **limitar** la concurrencia (por ejemplo, con `wait -n` en Bash 4.3+, o `xargs -P`) para no saturar los servidores, y recoger el código de salida de cada tarea.

---

## 5. Conceptos técnicos importantes

### 5.1 Errores clásicos

| Error | Consecuencia | Corrección |
|---|---|---|
| Variables sin comillas | Separación de palabras y globbing inesperados (rutas con espacios, `*`) | `"$var"` |
| `for f in $(ls *.dump)` | Rompe con espacios; procesa mal nombres especiales | `for f in *.dump` (con `nullglob`) |
| `cd dir; rm -rf *` sin comprobar `cd` | Borrado en el directorio equivocado | `cd dir \|\| exit 1`; `rm -rf -- "${dir:?}"/*` |
| `rm -rf "$DIR/"` con `DIR` vacío | Borrado desde `/` | `${DIR:?}` |
| Analizar la salida de `ls` | Frágil | Globs, `find -print0` + `read -d ''` |
| Usar `echo` con datos arbitrarios | Interpretación de opciones/escapes | `printf '%s\n' "$var"` |
| SQL construido concatenando entradas | Inyección SQL | Variables de `psql` (`:'var'`), validación estricta |
| Contraseñas en la línea de comandos | Visibles en `ps` | `.pgpass`, wallets |
| Depender del `PATH` del usuario | Fallos bajo cron/systemd | Rutas absolutas o `PATH` explícito |

### 5.2 Globbing seguro

| Opción | Efecto |
|---|---|
| `shopt -s nullglob` | Un patrón sin coincidencias se expande a nada (en lugar de a sí mismo) |
| `shopt -s failglob` | Un patrón sin coincidencias es un error |
| `shopt -s globstar` | `**` recorre subdirectorios |
| `shopt -s extglob` | Patrones extendidos (`!(patrón)`, `+(a\|b)`) |

### 5.3 ShellCheck y estilo

- **ShellCheck** detecta: variables sin comillas, `read` sin `-r`, comparaciones incorrectas, subshells con efectos perdidos, usos peligrosos de `rm` y muchos más.
- Integrarlo en el editor y en la integración continua (semana 55).
- Seguir una **guía de estilo** común en el equipo (nomenclatura, indentación, estructura).

### 5.4 Cuándo no usar Bash

| Situación | Alternativa |
|---|---|
| Lógica compleja, estructuras de datos ricas, manejo de JSON extenso | Python (semana 54) |
| Gestión de configuración de muchos servidores | Ansible (semana 56) |
| Aplicaciones con pruebas unitarias extensas | Python u otros lenguajes |
| Interacciones complejas con bases de datos (transacciones, tipos) | Drivers (`psycopg`, `python-oracledb`) |

Bash es excelente para **orquestar herramientas** existentes; no para reimplementar lógica compleja.

---

## 6. Ejemplos ilustrativos

### 6.1 Consulta a PostgreSQL con salida estructurada

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

export PGAPPNAME="dba_tamano_bases"
umbral_gb="${1:-100}"

mapfile -t filas < <(
  psql -X -A -t -F $'\t' -v ON_ERROR_STOP=1 -v umbral="$umbral_gb" -d postgres <<'SQL'
SELECT datname, pg_database_size(datname) / 1024 / 1024 / 1024 AS gb
FROM   pg_database
WHERE  datallowconn
  AND  pg_database_size(datname) > :'umbral'::bigint * 1024 * 1024 * 1024
ORDER  BY 2 DESC;
SQL
)

printf '%-20s %10s\n' "BASE DE DATOS" "GB"
for fila in "${filas[@]}"; do
  IFS=$'\t' read -r db gb <<< "$fila"
  printf '%-20s %10s\n' "$db" "$gb"
done
printf 'Total: %d bases por encima de %s GB\n' "${#filas[@]}" "$umbral_gb"
```

**Qué representa:** la consulta se pasa por here-document literal; el umbral se inyecta como variable de `psql` (`:'umbral'`), evitando concatenar texto en el SQL; la salida separada por tabuladores se lee en un array con `mapfile` (sin subshell que pierda datos) y se procesa campo a campo.

### 6.2 Consulta a Oracle con `sqlplus` en modo script

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

export ORACLE_SID=ORCL ORAENV_ASK=NO
. /usr/local/bin/oraenv > /dev/null

salida=$(sqlplus -s -L / as sysdba <<'SQL'
WHENEVER SQLERROR EXIT SQL.SQLCODE
WHENEVER OSERROR EXIT FAILURE
SET HEADING OFF FEEDBACK OFF PAGESIZE 0 LINESIZE 200 TRIMSPOOL ON VERIFY OFF
SELECT tablespace_name || CHR(9) || ROUND(used_percent, 1)
FROM   dba_tablespace_usage_metrics
WHERE  used_percent > 85
ORDER  BY used_percent DESC;
EXIT
SQL
)

while IFS=$'\t' read -r ts pct; do
  [[ -z "$ts" ]] && continue
  printf 'AVISO: tablespace %s al %s %%\n' "$ts" "$pct"
done <<< "$salida"
```

**Qué representa:** entorno de Oracle establecido de forma no interactiva, `sqlplus` en modo silencioso con salida limpia y salida con código de error ante cualquier fallo SQL (que `set -e` convertirá en fallo del script).

### 6.3 Arrays asociativos para un inventario

```bash
declare -A puerto=( [pg-erp]=5432 [pg-crm]=5433 [pg-bi]=5434 )
declare -A host=(   [pg-erp]=db01 [pg-crm]=db02 [pg-bi]=db03 )

for nombre in "${!puerto[@]}"; do
  if pg_isready -q -h "${host[$nombre]}" -p "${puerto[$nombre]}" -t 5; then
    estado="OK"
  else
    estado="NO RESPONDE"
  fi
  printf '%-8s %-5s %-6s %s\n' "$nombre" "${host[$nombre]}" "${puerto[$nombre]}" "$estado"
done
```

**Qué representa:** un inventario simple en memoria y una comprobación de disponibilidad con `pg_isready`; en un entorno real, el inventario se leería de un archivo o de la CMDB.

### 6.4 Validación de entradas con expresiones regulares

```bash
validar_nombre_bd() {
  local nombre="$1"
  if [[ ! "$nombre" =~ ^[a-z_][a-z0-9_]{0,62}$ ]]; then
    printf 'Nombre de base de datos no válido: %q\n' "$nombre" >&2
    return 1
  fi
}

validar_nombre_bd "${1:?Indique la base de datos}" || exit 2
```

**Qué representa:** antes de usar un argumento en comandos o SQL, se valida contra un patrón estricto; `%q` muestra el valor de forma segura en el mensaje.

### 6.5 Paralelismo limitado con `xargs`

```bash
# Comprobar en paralelo (máx. 4 a la vez) la versión de una lista de servidores
printf '%s\n' db01 db02 db03 db04 db05 db06 \
  | xargs -P 4 -I{} bash -c 'v=$(psql -X -A -t -h "$1" -d postgres -c "SHOW server_version") && echo "$1 $v" || echo "$1 ERROR"' _ {}
```

**Qué representa:** ejecución concurrente controlada; el nombre del servidor se pasa como argumento posicional (`$1`) al subshell, evitando interpolarlo en el texto del comando.

### 6.6 Procesar JSON de herramientas con `jq`

```bash
patronictl -c /etc/patroni/patroni.yml list -f json \
  | jq -r '.[] | [.Member, .Role, .State, (.["Lag in MB"] // 0)] | @tsv' \
  | while IFS=$'\t' read -r miembro rol estado lag; do
      (( lag > 16 )) && printf 'Réplica %s con retraso de %s MB\n' "$miembro" "$lag"
    done
```

**Qué representa:** las salidas JSON de las herramientas son más fiables que analizar tablas de texto; `jq` extrae los campos y Bash aplica la lógica. Los nombres exactos de los campos dependen de la versión de la herramienta.

---

## 7. Comparación entre motores (en la automatización con Bash)

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Cliente para scripts | `psql` (`-X -A -t -v ON_ERROR_STOP=1`) | `sqlplus -s -L` con `WHENEVER SQLERROR EXIT` |
| Variables seguras en SQL | `-v nombre=valor` + `:'nombre'` | Variables de sustitución (`DEFINE`, `&var`) o variables bind (`VARIABLE`) con validación previa |
| Credenciales | `.pgpass`, `peer`, certificados | Autenticación del SO, wallet (Secure External Password Store) |
| Entorno | `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGAPPNAME` | `ORACLE_HOME`, `ORACLE_SID`, `PATH`, `TNS_ADMIN`, `NLS_LANG` (`oraenv`) |
| Herramientas con JSON | `pgbackrest`, `patronictl` | Algunas utilidades recientes; lo habitual es formatear desde SQL |
| Comprobación de disponibilidad | `pg_isready` | `tnsping` (resolución/escucha), conexión de prueba |

---

## 8. Enfoque profesional DBA

- **Escribir scripts robustos**: comillas, modo estricto, validación de entradas, rutas absolutas, códigos de salida significativos.
- **Usar los clientes en modo script** (`psql -X -v ON_ERROR_STOP=1`, `sqlplus -s -L` + `WHENEVER SQLERROR`).
- **Gestionar credenciales** con `.pgpass` y wallets, nunca en el código.
- **Preferir salidas estructuradas** (tabuladores, JSON) a analizar tablas de texto.
- **Pasar ShellCheck** y seguir una guía de estilo común.
- **Incluir modo simulación** y confirmaciones en operaciones destructivas.
- **Saber cuándo cambiar de herramienta** (Python, Ansible).
- **Versionar** los scripts (semana 55) y documentarlos.

---

## 9. Consideraciones técnicas

- **Las expansiones sin comillas** son la principal fuente de errores en Bash.
- **Las tuberías crean subshells**: las variables modificadas dentro se pierden.
- **Las versiones de Bash** difieren (arrays asociativos desde 4.0, `wait -n` desde 4.3, `${var@Q}` desde 4.4); los sistemas antiguos pueden tener versiones antiguas.
- **cron y systemd** ejecutan con un entorno mínimo (día 5).
- **La salida de herramientas** puede cambiar entre versiones: preferir formatos estables (JSON) y validar.
- **El SQL construido con texto** es vulnerable a inyección.

---

## 10. Resumen conceptual

- **Bash** es el lenguaje de orquestación natural en los servidores de bases de datos: encadena herramientas en procedimientos automatizados.
- Entender el **orden de las expansiones** y **entrecomillar siempre** evita la mayoría de errores.
- Herramientas del lenguaje: **expansión de parámetros**, **`[[ ]]`** y **`(( ))`**, **arrays** indexados y asociativos, **here-documents**, **sustitución de procesos**, **códigos de salida**.
- Un script profesional tiene **cabecera**, **modo estricto**, **configuración**, **argumentos**, **validación**, **funciones**, **registro**, **limpieza**, **bloqueo**, **modo simulación** y **ShellCheck**.
- Con bases de datos: **`psql -X -A -t -v ON_ERROR_STOP=1`** y variables seguras; **`sqlplus -s -L`** con **`WHENEVER SQLERROR EXIT`**; credenciales con **`.pgpass`** y **wallets**; entorno de Oracle explícito.
- Bash para orquestar; **Python** y **Ansible** cuando la lógica o la escala lo exigen.

---

## 11. Referencias y documentación

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [ShellCheck](https://www.shellcheck.net/)
- [Greg's Wiki — BashGuide y BashPitfalls](https://mywiki.wooledge.org/BashGuide)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- [PostgreSQL — psql](https://www.postgresql.org/docs/current/app-psql.html)
- [PostgreSQL — The Password File (.pgpass)](https://www.postgresql.org/docs/current/libpq-pgpass.html)
- [Oracle SQL*Plus User's Guide and Reference — WHENEVER SQLERROR](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database Security Guide — Secure External Password Store](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [jq Manual](https://jqlang.github.io/jq/manual/)

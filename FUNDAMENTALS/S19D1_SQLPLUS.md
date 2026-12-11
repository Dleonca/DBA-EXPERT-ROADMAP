# SQL*Plus

> **Mes 5 — Administración avanzada de Oracle.**
> **Alcance de este documento:** las variables de enlace y de sustitución de SQL*Plus, la diferencia entre ambas, los componentes del cliente (SQL*Plus y SQLcl) y el control de errores en scripts con `WHENEVER` se presentaron en [S8D2](S8D2_BLOQUES_ANONIMOS.md) (secciones 3.2 a 3.4 y 5.3). Este documento estudia **SQL*Plus como herramienta de administración**: su papel y sus formas de ejecución (interactiva, *scripts*, desde el *shell*), las **formas de conexión** (autenticación del sistema operativo, privilegios administrativos, cadenas EZConnect y alias de `tnsnames.ora`, `/nolog`, almacén externo de contraseñas), las **variables de entorno** que lo condicionan, los **perfiles** (`glogin.sql`, `login.sql`), los **comandos de SQL*Plus** frente a las sentencias SQL, la **configuración de la sesión** (`SET`), el **formato** de los resultados (`COLUMN`, `BREAK`, `COMPUTE`, `TTITLE`), la **salida** a archivos (`SPOOL`, CSV, HTML), los **scripts** (`@`, `@@`, parámetros, `ACCEPT`, `PROMPT`), los comandos de **administración** (`STARTUP`, `SHUTDOWN`, `SHOW`, `RECOVER`, `ARCHIVE LOG LIST`), `AUTOTRACE`, la integración con el ***shell*** (códigos de salida, *heredocs*), el **modo restringido** y la comparación con **SQLcl**. El arranque y la parada se estudian en [S19D4](S19D4_STARTUP_SHUTDOWN.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

**SQL*Plus** es el cliente de línea de comandos que acompaña a Oracle Database desde sus primeras versiones. Aunque existen herramientas gráficas (SQL Developer, Enterprise Manager) y un sucesor moderno (**SQLcl**), SQL*Plus sigue siendo **la herramienta esencial del DBA de Oracle**:

- Está disponible en **todo** servidor con Oracle (forma parte del *home*), incluso cuando no hay entorno gráfico ni acceso de red.
- Es la herramienta para **arrancar y detener** la instancia, conectarse con privilegios administrativos sin red y ejecutar operaciones con la base sin abrir (`NOMOUNT`, `MOUNT`).
- Es el intérprete de los **scripts** de Oracle (creación del diccionario, actualizaciones, parches) y de los *scripts* de operación de la organización.
- Se integra con el ***shell*** para tareas programadas, monitoreo y automatización.

Dominar SQL*Plus significa conocer sus formas de conexión, su configuración, sus comandos propios y cómo escribir *scripts* robustos y seguros.

---

## 2. Fundamentos y conceptos

### 2.1. Sentencias SQL, bloques PL/SQL y comandos de SQL*Plus

| Tipo | Ejemplo | Quién lo ejecuta | Terminación |
| --- | --- | --- | --- |
| Sentencia SQL | `SELECT * FROM dual;` | El servidor | `;` o `/` en una línea |
| Bloque PL/SQL | `BEGIN ... END;` | El servidor | `/` en una línea propia |
| **Comando de SQL*Plus** | `SET LINESIZE 200`, `SPOOL`, `COLUMN`, `DESCRIBE`, `SHOW`, `STARTUP` | **SQL*Plus** (cliente) | Fin de línea (no necesita `;`) |

La última sentencia SQL o bloque se guarda en el **búfer** de SQL*Plus (`LIST` para verlo, `/` para volver a ejecutarlo, `EDIT` para editarlo con el editor definido en `_EDITOR`).

### 2.2. Formas de conexión

| Forma | Ejemplo | Autenticación |
| --- | --- | --- |
| **Local con autenticación del SO** | `sqlplus / as sysdba` | Pertenencia al grupo OSDBA ([S18D1](S18D1_INSTALACION_INSTANCIAS.md), sección 2.3); usa `ORACLE_SID` y `ORACLE_HOME` |
| Otros privilegios administrativos | `sqlplus / as sysbackup`, `as sysdg`, `as syskm`, `as sysoper` | Grupos correspondientes |
| Sin conexión inicial | `sqlplus /nolog` y después `CONNECT` | Útil en *scripts* para no exponer credenciales en la línea de comandos |
| **EZConnect** | `sqlplus app_erp@//db-erp.empresa.local:1521/erp.empresa.local` | Contraseña (solicitada) |
| Alias de `tnsnames.ora` | `sqlplus app_erp@ERP` | Contraseña; el alias se resuelve en `TNS_ADMIN` |
| Administrativa remota | `sqlplus sys@ERP as sysdba` | **Archivo de contraseñas** |
| **Almacén externo de contraseñas** | `sqlplus /@ERP_BATCH` | Credencial guardada en un *wallet* (`mkstore`): *scripts* sin contraseñas en claro |
| Proxy | `sqlplus mgarcia[app_erp]@ERP` | Un usuario se conecta como otro mediante autenticación *proxy* |
| Conexión a una PDB | `sqlplus usuario@//host:1521/ventaspdb.empresa.local`; o, como `SYSDBA` local, `ALTER SESSION SET CONTAINER = ...` o la variable `ORACLE_PDB_SID` | [S18D5](S18D5_CDB_PDB.md), sección 2.4 |

**Nunca** se escribe la contraseña en la línea de comandos (`sqlplus usuario/clave@ERP`): queda visible en la lista de procesos (`ps`) y en el historial del *shell*.

### 2.3. Variables de entorno

| Variable | Efecto |
| --- | --- |
| **`ORACLE_HOME`** | *Home* cuyo SQL*Plus y bibliotecas se usan |
| **`ORACLE_SID`** | Instancia para las conexiones locales (`/ as sysdba`) |
| `ORACLE_PDB_SID` (19c+) | PDB a la que se conecta una sesión local como `SYSDBA` (con el disparador correspondiente) |
| **`TNS_ADMIN`** | Directorio de `tnsnames.ora` y `sqlnet.ora` |
| **`NLS_LANG`** | Idioma, territorio y **juego de caracteres del cliente** (`SPANISH_COLOMBIA.AL32UTF8`): debe coincidir con la codificación real del terminal o del archivo, o los caracteres no ASCII se corrompen |
| `NLS_DATE_FORMAT` | Formato de fechas en la sesión |
| `SQLPATH` / `ORACLE_PATH` | Directorios donde buscar *scripts* y `login.sql` |
| `PATH`, `LD_LIBRARY_PATH` | Ejecutable y bibliotecas del *home* correcto |

En servidores con varias instancias y *homes*, el script **`oraenv`** (`. oraenv`) fija `ORACLE_SID`, `ORACLE_HOME` y `PATH` según `/etc/oratab`.

### 2.4. Perfiles de inicio

| Archivo | Ámbito | Uso |
| --- | --- | --- |
| **`glogin.sql`** | Todo el *home* (`$ORACLE_HOME/sqlplus/admin/glogin.sql`) | Configuración común: formato, prompt con el usuario y la base |
| **`login.sql`** | Usuario | Configuración personal; desde 12.2, SQL*Plus solo lo busca en los directorios de **`ORACLE_PATH`/`SQLPATH`** (ya no en el directorio actual, por seguridad) |

Un *prompt* que muestra **usuario, contenedor y base** (`SET SQLPROMPT`) evita uno de los errores más peligrosos de la administración: ejecutar un comando en la base o el contenedor equivocados.

---

## 3. Arquitectura y componentes

### 3.1. Configuración de la sesión (`SET`)

| Comando | Efecto |
| --- | --- |
| `SET LINESIZE n`, `SET PAGESIZE n` | Ancho de línea y filas por página (`PAGESIZE 0` suprime encabezados y saltos) |
| `SET FEEDBACK ON/OFF`, `SET HEADING ON/OFF` | Mensajes de filas afectadas y encabezados |
| `SET TIMING ON` | Tiempo de cada sentencia |
| **`SET SERVEROUTPUT ON SIZE UNLIMITED`** | Mostrar la salida de `DBMS_OUTPUT` |
| `SET LONG n`, `SET LONGCHUNKSIZE n` | Cuánto mostrar de columnas `LONG`/`CLOB` (por ejemplo, DDL de `DBMS_METADATA`) |
| `SET TRIMSPOOL ON`, `SET TRIMOUT ON` | Eliminar espacios finales |
| `SET TERMOUT OFF` | No mostrar la salida en pantalla (en *scripts* con `SPOOL`) |
| `SET ECHO ON` | Mostrar los comandos de un *script* al ejecutarlo |
| `SET VERIFY OFF` | No mostrar el antes y después de las sustituciones de variables |
| `SET DEFINE OFF` | Desactivar las variables de sustitución (evita que `&` en los datos se interprete) |
| `SET NULL texto` | Mostrar los NULL con un texto |
| `SET SQLPROMPT` | *Prompt* (admite variables predefinidas como `_USER`, `_CONNECT_IDENTIFIER`) |
| **`SET MARKUP CSV ON`** (12.2+) / `SET MARKUP HTML ON` | Salida en CSV o HTML |
| `SET ARRAYSIZE n` | Filas por viaje de red ([S12D2](S12D2_CURSORES.md), sección 3.6) |
| `SET AUTOCOMMIT` | Confirmación automática (por defecto `OFF`) |
| `SET ERRORLOGGING ON` | Registrar los errores del *script* en una tabla (`SPERRORLOG`) |
| **`SET AUTOTRACE`** | Plan y estadísticas de ejecución de cada sentencia (`TRACEONLY` para no mostrar las filas) |

### 3.2. Formato de los resultados

| Comando | Uso |
| --- | --- |
| `COLUMN col FORMAT A30` / `FORMAT 999,999.99` | Ancho de texto y máscara numérica |
| `COLUMN col HEADING 'Título'` | Encabezado |
| `COLUMN col NEW_VALUE var` | Guardar el valor de una columna en una variable de sustitución (útil en *scripts*: nombre de la base, fecha) |
| `BREAK ON col SKIP 1`, `COMPUTE SUM OF col ON col` | Agrupaciones y subtotales en informes |
| `TTITLE`, `BTITLE` | Títulos de página |
| `CLEAR COLUMNS`, `CLEAR BREAKS` | Restablecer |

### 3.3. Salida y *scripts*

| Comando | Función |
| --- | --- |
| **`SPOOL archivo`** / `SPOOL OFF` | Copiar la salida a un archivo (`SPOOL archivo APPEND`) |
| `@script.sql [args]` / `START` | Ejecutar un *script* (los argumentos llegan como `&1`, `&2`...) |
| `@@script.sql` | Ejecutar un *script* relativo al directorio del *script* actual |
| `PROMPT texto` | Mostrar texto |
| `ACCEPT var PROMPT 'texto' [HIDE]` | Pedir un valor (con `HIDE`, sin eco: contraseñas) |
| `DEFINE var = valor`, `UNDEFINE` | Variables de sustitución |
| `VARIABLE v NUMBER`, `PRINT v`, `EXEC :v := ...` | Variables de enlace ([S8D2](S8D2_BLOQUES_ANONIMOS.md), sección 3.2) |
| **`WHENEVER SQLERROR EXIT SQL.SQLCODE ROLLBACK`**, `WHENEVER OSERROR EXIT FAILURE` | Comportamiento ante errores ([S8D2](S8D2_BLOQUES_ANONIMOS.md), sección 5.3) |
| `HOST comando` (`!` en Linux) | Ejecutar un comando del sistema operativo |
| `EXIT [código]` | Salir con un código de retorno |

### 3.4. Comandos de administración

| Comando | Uso |
| --- | --- |
| `STARTUP`, `SHUTDOWN` | Arranque y parada de la instancia ([S19D4](S19D4_STARTUP_SHUTDOWN.md)) |
| `SHOW PARAMETER texto` | Parámetros que contienen el texto ([S19D2](S19D2_PARAMETROS.md)) |
| `SHOW SGA` | Tamaños de la SGA |
| `SHOW PDBS`, `SHOW CON_NAME`, `SHOW CON_ID` | Contenedores |
| `SHOW ERRORS [tipo nombre]` | Errores de compilación de PL/SQL |
| `SHOW USER`, `SHOW SPPARAMETER` | Usuario actual, parámetros del SPFILE |
| `ARCHIVE LOG LIST` | Modo de archivado, destino, secuencias |
| `RECOVER DATABASE` | Recuperación de medios desde SQL*Plus (normalmente se usa RMAN) |
| `DESCRIBE objeto` | Estructura de tablas, vistas, procedimientos, paquetes |
| `PASSWORD [usuario]` | Cambiar una contraseña sin que se muestre ni quede en el historial |

### 3.5. Opciones de la línea de comandos

| Opción | Efecto |
| --- | --- |
| `-S` | Modo silencioso (sin cabecera ni *prompts*): para *scripts* |
| `-L` | Un solo intento de conexión (no vuelve a pedir credenciales si falla) |
| `-R n` | **Modo restringido**: deshabilita comandos que interactúan con el SO (`HOST`, `EDIT`, `SPOOL`, `@` de archivos según el nivel) |
| `-M "CSV ON"` / `-M "HTML ON"` | Formato de salida desde el inicio |
| `-F` (12.2+) | Modo de salida rápida (optimiza la recuperación de filas para exportaciones) |
| `-V` | Versión |

---

## 4. Funcionamiento interno

### 4.1. Ejecución de un *script* desde el *shell*

1. El *shell* lanza `sqlplus -S /nolog` con el *script* (como argumento `@script.sql` o por la entrada estándar con un *heredoc*).
2. SQL*Plus lee `glogin.sql` y `login.sql`.
3. El *script* se conecta (`CONNECT`), fija el comportamiento ante errores (`WHENEVER`), configura la salida y ejecuta sentencias.
4. Ante un error de SQL con `WHENEVER SQLERROR EXIT ...`, sale con el código indicado (y, opcionalmente, revierte).
5. El *shell* comprueba el **código de salida** (`$?`) para decidir si el proceso tuvo éxito.

Sin `WHENEVER SQLERROR EXIT`, SQL*Plus **continúa** tras un error y termina con código 0: el *shell* creerá que todo fue bien.

### 4.2. Códigos de salida

| Situación | Código |
| --- | --- |
| `EXIT` o fin normal | 0 (o el indicado: `EXIT 3`) |
| `WHENEVER SQLERROR EXIT SQL.SQLCODE` | El código de error de Oracle (módulo 256 en Unix: `ORA-01017` → 1017 mod 256 = 249) |
| `WHENEVER SQLERROR EXIT FAILURE` | 1 |
| Error de conexión inicial con `-L` | Distinto de 0 |

Como los códigos se truncan a 8 bits en Unix, en *scripts* robustos se usa `EXIT FAILURE` o un código propio, y se guarda el error en el registro (`SPOOL`).

### 4.3. Autenticación con `/ as sysdba`

1. SQL*Plus se conecta a la instancia indicada por `ORACLE_SID` mediante un mecanismo local (*bequeath*: el propio cliente arranca el proceso servidor), sin *listener*.
2. Oracle comprueba que el usuario del SO pertenece al grupo OSDBA.
3. La sesión se conecta como `SYS` con privilegio `SYSDBA`, aunque la instancia no esté arrancada (para poder ejecutar `STARTUP`: "Connected to an idle instance").

---

## 5. Conceptos técnicos importantes

### 5.1. *Scripts* robustos y seguros

| Práctica | Motivo |
| --- | --- |
| `sqlplus -S -L /nolog` + `CONNECT` dentro del *script* o *wallet* | Credenciales fuera de la línea de comandos |
| `WHENEVER SQLERROR EXIT FAILURE ROLLBACK` y `WHENEVER OSERROR EXIT FAILURE` al principio | Fallar de forma controlada |
| Comprobar `$?` en el *shell* | Detectar fallos |
| `SET DEFINE OFF` salvo que se usen sustituciones | Evitar que `&` en datos o en código se interprete |
| `SPOOL` con fecha en el nombre | Registro de cada ejecución |
| Mostrar el contenedor y la base al principio (`SELECT name, con_name ...`) | Trazabilidad y prevención de errores |
| Variables de enlace para valores | Evitar análisis completos y problemas de comillas |
| `-R` en *scripts* distribuidos a terceros | Impedir comandos del SO |
| `NLS_LANG` coherente con la codificación de los archivos | Evitar corrupción de caracteres al cargar datos |

### 5.2. SQL*Plus frente a SQLcl

| Aspecto | SQL*Plus | SQLcl (`sql`) |
| --- | --- | --- |
| Distribución | Incluido en el *home* y en Instant Client | Descarga independiente (Java); incluido en versiones recientes |
| Compatibilidad | — | Ejecuta la mayoría de *scripts* de SQL*Plus |
| Edición | Búfer de una línea | Edición multilínea, historial (`HISTORY`), autocompletado |
| Formato | `COLUMN`, `SET MARKUP` | `SET SQLFORMAT` (CSV, JSON, INSERT, `ansiconsole`) |
| Funciones adicionales | — | `DDL` para obtener definiciones, `INFO` de objetos, `LOAD` de CSV, integración con Liquibase, Data Pump, *scripting* en JavaScript |
| Administración local sin red | Sí (*bequeath*) | Sí, con limitaciones según la versión |
| Uso habitual | Operación en servidores, *scripts* de Oracle | Trabajo interactivo y desarrollo |

### 5.3. SQL*Plus frente a `psql`

| Aspecto | SQL*Plus | `psql` |
| --- | --- | --- |
| Conexión administrativa local | `/ as sysdba` (grupo del SO) | `peer` con el usuario `postgres` |
| Comandos propios | `SET`, `COLUMN`, `SHOW`, `SPOOL`, `STARTUP` | Metacomandos `\` (`\d`, `\set`, `\o`, `\copy`) |
| Arranque y parada del servidor | Desde SQL*Plus (`STARTUP`/`SHUTDOWN`) | Fuera (`pg_ctl`, `systemctl`; [S14D4](S14D4_PG_CTL_SYSTEMD.md)) |
| Errores en *scripts* | `WHENEVER SQLERROR` | `\set ON_ERROR_STOP on` |
| Transacciones | Sin confirmación automática por defecto | Confirmación automática por defecto |

---

## 6. Ejemplos ilustrativos

### 6.1. `glogin.sql` con un *prompt* informativo

```sql
-- $ORACLE_HOME/sqlplus/admin/glogin.sql
SET LINESIZE 220 PAGESIZE 100 TRIMSPOOL ON TAB OFF
SET SERVEROUTPUT ON SIZE UNLIMITED
DEFINE _EDITOR = vi
COLUMN contenedor NEW_VALUE v_con NOPRINT
SET TERMOUT OFF
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS contenedor FROM dual;
SET TERMOUT ON
SET SQLPROMPT "_USER'@'_CONNECT_IDENTIFIER'('&v_con')> '"
```

```text
SYS@ERP(CDB$ROOT)> ALTER SESSION SET CONTAINER = ventaspdb;
SYS@ERP(CDB$ROOT)>            ← el prompt no se actualiza solo al cambiar de contenedor:
                                 conviene volver a ejecutar el bloque o comprobar con SHOW CON_NAME
```

### 6.2. Conexiones habituales

```bash
. oraenv <<< ERP
sqlplus / as sysdba                                                   # local, autenticación del SO
sqlplus app_erp@//db-erp.empresa.local:1521/erp.empresa.local         # EZConnect; pide la contraseña
sqlplus -L /@ERP_BATCH                                                # almacén externo de contraseñas
```

### 6.3. Informe con formato

```sql
SET PAGESIZE 60 LINESIZE 160 FEEDBACK OFF
TTITLE CENTER 'Ocupación de tablespaces' SKIP 2
COLUMN tablespace_name FORMAT A25 HEADING 'Tablespace'
COLUMN usado_gb  FORMAT 999,990.9 HEADING 'Usado (GB)'
COLUMN max_gb    FORMAT 999,990.9 HEADING 'Máximo (GB)'
COLUMN pct       FORMAT 990.0     HEADING '% uso'

SELECT tablespace_name,
       used_space * 8192 / 1024 / 1024 / 1024       AS usado_gb,
       tablespace_size * 8192 / 1024 / 1024 / 1024  AS max_gb,
       used_percent                                  AS pct
FROM   dba_tablespace_usage_metrics
ORDER  BY used_percent DESC;
TTITLE OFF
```

El cálculo supone bloques de 8 kB (las métricas están en bloques).

### 6.4. Exportar una consulta a CSV

```bash
sqlplus -S -M "CSV ON" -L /@ERP_BATCH <<'EOF' > /export/clientes_$(date +%F).csv
SET FEEDBACK OFF
SELECT cliente_id, nombre, email FROM ventas.cliente WHERE activo = 'S';
EXIT
EOF
```

### 6.5. *Script* de operación robusto

```bash
#!/bin/bash
# Comprobación diaria: termina con código distinto de 0 si algo falla
export ORACLE_SID=ERP
. oraenv <<< ERP >/dev/null
LOG=/var/log/oracle/check_$(date +%F_%H%M).log

sqlplus -S -L /nolog <<'EOF' > "$LOG"
WHENEVER OSERROR  EXIT FAILURE
WHENEVER SQLERROR EXIT FAILURE ROLLBACK
CONNECT / AS SYSDBA
SET DEFINE OFF FEEDBACK OFF PAGESIZE 100 LINESIZE 200
SELECT name, open_mode, database_role, log_mode FROM v$database;
SELECT name, open_mode FROM v$pdbs;
SELECT COUNT(*) AS objetos_invalidos FROM cdb_objects WHERE status = 'INVALID';
EXIT
EOF
rc=$?
if [ $rc -ne 0 ]; then
    echo "Fallo en la comprobación (código $rc). Ver $LOG" >&2
    exit $rc
fi
```

### 6.6. Parámetros posicionales y valores pedidos

```sql
-- crear_usuario.sql  — uso: @crear_usuario.sql NOMBRE TABLESPACE
SET VERIFY OFF
DEFINE usuario = &1
DEFINE ts      = &2
ACCEPT clave CHAR PROMPT 'Contraseña inicial: ' HIDE
CREATE USER &usuario IDENTIFIED BY "&clave" DEFAULT TABLESPACE &ts QUOTA 10G ON &ts PASSWORD EXPIRE;
GRANT CREATE SESSION TO &usuario;
UNDEFINE clave
```

### 6.7. `AUTOTRACE` para una consulta

```sql
SET AUTOTRACE TRACEONLY EXPLAIN STATISTICS
SELECT * FROM ventas.pedido WHERE cliente_id = 4711;
SET AUTOTRACE OFF
```

`AUTOTRACE` muestra el plan **estimado** (como `EXPLAIN PLAN`) y las estadísticas reales de la ejecución (lecturas lógicas, físicas, viajes de red, filas); para el plan realmente ejecutado se usa `DBMS_XPLAN.DISPLAY_CURSOR` ([S13D3](S13D3_PLANES_EJECUCION.md), sección 6.4).

### 6.8. Obtener la DDL de un objeto

```sql
SET LONG 100000 LONGCHUNKSIZE 100000 PAGESIZE 0 LINESIZE 200
SELECT DBMS_METADATA.GET_DDL('TABLE', 'PEDIDO', 'VENTAS') FROM dual;
```

```text
-- SQLcl
SQL> DDL ventas.pedido
SQL> INFO ventas.pedido
```

---

## 7. Enfoque profesional DBA

- **Dominar las formas de conexión** (local con autenticación del SO, privilegios administrativos, EZConnect, alias, almacén de contraseñas) y no escribir nunca contraseñas en la línea de comandos.
- **Configurar el entorno** (`oraenv`, `ORACLE_SID`, `ORACLE_HOME`, `TNS_ADMIN`, `NLS_LANG`) y un **prompt** que muestre usuario, base y contenedor.
- **Estandarizar `glogin.sql`** y los *scripts* de operación de la organización.
- **Escribir *scripts* robustos**: `/nolog`, `WHENEVER`, códigos de salida comprobados, `SPOOL` con registro, `SET DEFINE OFF` cuando proceda, variables de enlace.
- **Usar los comandos de administración** (`SHOW PARAMETER`, `SHOW PDBS`, `ARCHIVE LOG LIST`, `DESCRIBE`, `PASSWORD`) y las salidas en CSV o HTML para informes.
- **Aprovechar SQLcl** en el trabajo interactivo sin abandonar SQL*Plus para la operación y los *scripts* de Oracle.
- **Restringir** SQL*Plus (`-R`) cuando se distribuye a usuarios no administradores.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `sqlplus usuario/clave@base` | Contraseña visible en `ps` y en el historial | `/nolog` + `CONNECT`, *wallet* |
| *Scripts* sin `WHENEVER SQLERROR` | Errores ignorados; código de salida 0 | `WHENEVER SQLERROR EXIT FAILURE` |
| `&` en datos o en código PL/SQL | Sustituciones inesperadas | `SET DEFINE OFF` |
| `NLS_LANG` distinto de la codificación del terminal o archivo | Caracteres corruptos | `NLS_LANG` coherente |
| `ORACLE_SID` equivocado | Comandos ejecutados en otra instancia | `oraenv`, *prompt* informativo |
| Contenedor equivocado en una CDB | Cambios en la PDB o la raíz incorrectas | `SHOW CON_NAME` antes de actuar |
| `login.sql` en el directorio actual (antes de 12.2) | Ejecución de código no deseado | Versiones recientes; `SQLPATH` controlado |
| `SET AUTOCOMMIT ON` olvidado | Cambios confirmados sin intención | Mantenerlo en `OFF` |
| `AUTOTRACE` para diagnosticar planes | Plan estimado, no real | `DISPLAY_CURSOR` |
| `HOST` en *scripts* distribuidos | Ejecución de comandos del SO | Modo restringido |

---

## 9. Resumen conceptual

- **SQL*Plus** es el cliente de línea de comandos presente en todo *home* de Oracle: imprescindible para la administración local, el arranque y la parada, y los *scripts* de Oracle y de operación.
- Distingue **sentencias SQL**, **bloques PL/SQL** (terminados en `/`) y **comandos de SQL*Plus** (ejecutados por el cliente).
- Se conecta **localmente** con autenticación del SO (`/ as sysdba` y otros privilegios administrativos), por **EZConnect** o **alias** de `tnsnames.ora`, con el **archivo de contraseñas** para administración remota, o con un **almacén externo de contraseñas**; nunca con la contraseña en la línea de comandos.
- Su comportamiento depende de **variables de entorno** (`ORACLE_HOME`, `ORACLE_SID`, `TNS_ADMIN`, `NLS_LANG`, `SQLPATH`) y de los perfiles **`glogin.sql`** y **`login.sql`** (este último, desde 12.2, solo desde `SQLPATH`/`ORACLE_PATH`).
- Los comandos **`SET`**, **`COLUMN`**, **`BREAK`/`COMPUTE`**, **`SPOOL`** y **`SET MARKUP CSV/HTML`** controlan la sesión y la salida; **`@`/`@@`**, **`DEFINE`/`ACCEPT`**, **`VARIABLE`** y **`WHENEVER`** construyen *scripts*; **`SHOW`**, **`STARTUP`/`SHUTDOWN`**, **`ARCHIVE LOG LIST`**, **`DESCRIBE`** y **`PASSWORD`** sirven a la administración.
- Los *scripts* robustos usan `/nolog`, `WHENEVER`, códigos de salida comprobados por el *shell*, registro con `SPOOL` y `SET DEFINE OFF` cuando procede.
- **SQLcl** añade edición, historial, formatos y utilidades modernas, manteniendo la compatibilidad con los *scripts* de SQL*Plus.

---

## Referencias y documentación oficial

- [Oracle Database 19c — SQL*Plus User's Guide and Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database 19c — SQL*Plus User's Guide: SQL*Plus Command Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/SQL-Plus-command-reference.html)
- [Oracle Database 19c — SQL*Plus User's Guide: Configuring SQL*Plus (`glogin.sql`, `login.sql`, variables de entorno)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/configuring-SQL-Plus.html)
- [Oracle Database 19c — SQL*Plus User's Guide: Using Scripts in SQL*Plus](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/)
- [Oracle Database 19c — Net Services Administrator's Guide: Easy Connect Naming](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- [Oracle Database 19c — Security Guide: Managing the Secure External Password Store](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/)
- [Oracle SQLcl — Documentation](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/)

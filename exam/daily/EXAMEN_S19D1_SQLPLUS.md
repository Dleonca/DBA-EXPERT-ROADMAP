# Examen diario — Semana 19, Día 1: SQL*Plus

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 19, Día 1: *SQL\*Plus*), `FUNDAMENTALS/S19D1_SQLPLUS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL (`psql`) aparece solo como comparación.
- **Temas incluidos (nivel de uso operativo):**
  - Sentencias SQL, bloques PL/SQL y comandos de SQL\*Plus; el búfer.
  - Formas de conexión (`/ as sysdba`, `/nolog`, EZConnect, `tnsnames.ora`, archivo de contraseñas, *wallet*, proxy, PDB) y por qué no escribir contraseñas en la línea de comandos.
  - Variables de entorno (`ORACLE_HOME`, `ORACLE_SID`, `ORACLE_PDB_SID`, `TNS_ADMIN`, `NLS_LANG`, `SQLPATH`) y `oraenv`.
  - Perfiles `glogin.sql` y `login.sql`; *prompt* informativo.
  - Comandos `SET`, formato de resultados, salida y *scripts* (`SPOOL`, `@`, `ACCEPT`, `DEFINE`, `VARIABLE`, `WHENEVER`, `HOST`, `EXIT`).
  - Comandos de administración (`SHOW`, `ARCHIVE LOG LIST`, `DESCRIBE`, `PASSWORD`); opciones de la línea de comandos (`-S`, `-L`, `-R`, `-M`).
  - Ejecución de un *script* desde el *shell*; códigos de salida; autenticación *bequeath*.
  - *Scripts* robustos y seguros; SQL\*Plus frente a SQLcl y frente a `psql`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Parámetros → Semana 19, Día 2; SPFILE/PFILE → Semana 19, Día 3; arranque y parada → Semana 19, Día 4; alert log → Semana 19, Día 5.
  - Usuarios, perfiles y autenticación proxy en detalle → Semana 21.
  - Diccionario y vistas dinámicas → Semana 23; `AUTOTRACE` y planes en profundidad → Semana 37.
  - RMAN → Semana 42; Bash avanzado y automatización → Semana 53.

---

## Sección teórica

1. Distingue sentencias SQL, bloques PL/SQL y comandos de SQL\*Plus: quién los ejecuta y cómo terminan. ¿Qué es el búfer?

2. Compara las formas de conexión: `/ as sysdba`, `/nolog` + `CONNECT`, EZConnect, alias de `tnsnames.ora`, `sys@ERP as sysdba` y `/@ERP_BATCH`. ¿Cómo se autentica cada una?

3. ¿Por qué nunca debe escribirse la contraseña en la línea de comandos? ¿Qué alternativas hay para *scripts*?

4. Explica `ORACLE_HOME`, `ORACLE_SID`, `TNS_ADMIN` y `NLS_LANG`. ¿Qué ocurre si `NLS_LANG` no coincide con la codificación real del terminal o del archivo? ¿Para qué sirve `oraenv`?

5. Compara `glogin.sql` y `login.sql`. ¿Qué cambió en 12.2 sobre la búsqueda de `login.sql` y por qué? ¿Por qué es importante un *prompt* con usuario, contenedor y base?

6. Explica `SET SERVEROUTPUT`, `SET DEFINE OFF`, `SET MARKUP CSV ON`, `SET AUTOCOMMIT` y `SET AUTOTRACE`.

7. Explica `WHENEVER SQLERROR EXIT ... ROLLBACK` y `WHENEVER OSERROR`. ¿Qué ocurre en un *script* sin `WHENEVER SQLERROR`?

8. ¿Por qué los códigos de salida se truncan en Unix? ¿Qué devuelve `ORA-01017` y qué alternativa se usa en *scripts* robustos?

9. Explica la autenticación *bequeath* con `/ as sysdba`. ¿Por qué es posible conectarse a una instancia no arrancada?

---

## Sección práctica

**Ejercicio 1. Script robusto.** Diseña un *script* de *shell* que ejecute cada noche un informe de SQL\*Plus sobre la PDB `ERPPDB` y deje un registro.

a) ¿Cómo lanzarías SQL\*Plus y con qué opciones?
b) ¿Cómo gestionarías las credenciales sin contraseñas en claro?
c) ¿Qué comandos pondrías al principio del *script* SQL y por qué?
d) ¿Cómo dejarías un registro con fecha en el nombre?
e) ¿Cómo comprobaría el *shell* el éxito?
f) ¿Cómo evitarías que un `&` en los datos se interprete como variable?

**Ejercicio 2. Diagnóstico.** Indica la causa probable y la corrección:

a) Un DBA ejecutó `SHUTDOWN` en la instancia equivocada de un servidor con tres bases.
b) Un *script* de carga deja los acentos corruptos en la base.
c) Un *script* falla a mitad, pero el planificador lo marca como correcto.
d) `login.sql` del directorio actual no se aplica en 19c.
e) Un procedimiento escribe con `DBMS_OUTPUT` pero no aparece nada.
f) La contraseña del usuario aparece en la salida de `ps`.

**Ejercicio 3. Formato e informes.** Analiza:

a) ¿Cómo generarías un CSV desde SQL\*Plus sin encabezados ni mensajes de filas?
b) ¿Cómo darías formato a una columna de texto y a una numérica, y cambiarías su encabezado?
c) ¿Cómo guardarías el nombre de la base en una variable para usarlo en el nombre del archivo de salida?
d) ¿Cómo obtendrías el DDL completo de un objeto con `DBMS_METADATA` sin que se corte?
e) ¿Cómo pedirías una contraseña al usuario sin mostrarla?

**Ejercicio 4. Administración y seguridad.** Analiza:

a) ¿Qué comandos usarías para ver los contenedores, el contenedor actual, el modo de archivado y la SGA?
b) ¿Cómo cambiarías una contraseña sin que quede en el historial?
c) ¿Qué hace la opción `-R` y cuándo la usarías?
d) ¿Cómo te conectarías como `SYSDBA` directamente a una PDB en local?
e) ¿Qué es la autenticación proxy y qué aporta?

**Ejercicio 5. Comparación.** Analiza:

a) Compara SQL\*Plus y SQLcl en edición, formatos y funciones adicionales. ¿Cuándo usarías cada uno?
b) Compara SQL\*Plus y `psql` en conexión administrativa local, comandos propios, arranque del servidor, control de errores y confirmación automática.
c) ¿Qué riesgo tiene trasladar la costumbre de `psql` (confirmación automática) a SQL\*Plus y viceversa?
d) ¿Qué equivalente tiene `WHENEVER SQLERROR` en `psql`?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | SQL (servidor, ; o /), PL/SQL (servidor, / en su línea), comandos del cliente (fin de línea). El búfer guarda la última sentencia o bloque: LIST, /, EDIT. |
| T2 | OSDBA; sin credenciales iniciales; contraseña; contraseña con alias en TNS_ADMIN; archivo de contraseñas; wallet (mkstore). |
| T3 | Visible en ps y en el historial. /nolog + CONNECT, wallet, ACCEPT HIDE. |
| T4 | Home, instancia local, directorio de tnsnames/sqlnet, idioma, territorio y juego de caracteres del cliente; si no coincide, los caracteres no ASCII se corrompen. oraenv fija SID, HOME y PATH según oratab. |
| T5 | glogin: del home; login: del usuario. Desde 12.2 solo se busca en ORACLE_PATH/SQLPATH (seguridad). Evita ejecutar comandos en la base o el contenedor equivocados. |
| T6 | Muestra DBMS_OUTPUT; desactiva la sustitución de &; salida CSV; confirmación automática (OFF por defecto); plan y estadísticas de cada sentencia. |
| T7 | Sale con un código (y revierte) ante un error de SQL o del SO. Sin él continúa y termina con 0. |
| T8 | Se truncan a 8 bits: 1017 mod 256 = 249. EXIT FAILURE o un código propio, con registro del error. |
| T9 | El cliente arranca el proceso servidor localmente sin listener, comprueba OSDBA y conecta como SYS SYSDBA aunque la instancia esté parada ("idle instance") para poder hacer STARTUP. |
| P1 | a) `sqlplus -S -L /nolog @informe.sql`. b) Wallet (`/@ALIAS`) o CONNECT dentro del script. c) WHENEVER SQLERROR EXIT FAILURE ROLLBACK, WHENEVER OSERROR, SET DEFINE OFF, mostrar la base y el contenedor. d) SPOOL con fecha (COLUMN NEW_VALUE o variable del shell). e) Comprobando $?. f) SET DEFINE OFF. |
| P2 | a) ORACLE_SID equivocado: oraenv y prompt con la base. b) NLS_LANG distinto de la codificación del archivo. c) Sin WHENEVER SQLERROR (o sin comprobar $?). d) Desde 12.2 se busca solo en SQLPATH/ORACLE_PATH. e) Falta SET SERVEROUTPUT ON. f) Contraseña en la línea de comandos: /nolog o wallet. |
| P3 | a) SET MARKUP CSV ON (o -M), SET FEEDBACK OFF, HEADING OFF/PAGESIZE 0. b) COLUMN col FORMAT A30 / 999,999.99 HEADING 'x'. c) COLUMN name NEW_VALUE db. d) SET LONG y LONGCHUNKSIZE. e) ACCEPT var PROMPT … HIDE. |
| P4 | a) SHOW PDBS, SHOW CON_NAME, ARCHIVE LOG LIST, SHOW SGA. b) PASSWORD. c) Modo restringido sin comandos del SO; scripts distribuidos a terceros. d) ORACLE_PDB_SID o ALTER SESSION SET CONTAINER. e) Conectarse como otro usuario con la identidad propia (trazabilidad sin compartir contraseñas). |
| P5 | a) SQLcl: multilínea, historial, SQLFORMAT, DDL, LOAD, Liquibase; SQL\*Plus en servidores y scripts de Oracle. b) /as sysdba frente a peer; SET/COLUMN frente a metacomandos \; STARTUP frente a pg_ctl/systemctl; WHENEVER frente a ON_ERROR_STOP; sin autocommit frente a autocommit. c) Olvidar el COMMIT en SQL\*Plus (cambios perdidos o bloqueos) o confirmar sin querer en psql. d) `\set ON_ERROR_STOP on`. |

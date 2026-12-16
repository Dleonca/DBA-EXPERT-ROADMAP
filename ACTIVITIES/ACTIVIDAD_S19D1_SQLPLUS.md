# Actividad práctica — Semana 19, Día 1: SQL*Plus

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S19D1_SQLPLUS.md`).

1. **Clasificar lo que se escribe en SQL\*Plus.** Para cada línea, indica si es una sentencia SQL, un bloque PL/SQL o un comando de SQL\*Plus, si necesita terminador (`;` o `/`) y si llega al servidor o lo procesa el cliente:
   - a) `SET LINESIZE 200`
   - b) `SELECT instance_name FROM v$instance;`
   - c) `BEGIN dbms_stats.gather_schema_stats('VENTAS'); END;`
   - d) `SPOOL /tmp/informe.txt`
   - e) `STARTUP MOUNT`
   - f) `DEFINE fecha = '2026-12-01'`
   - g) `ALTER SYSTEM SWITCH LOGFILE;`

   Explica por qué `STARTUP` puede ejecutarse aunque la base no esté abierta.

2. **Formas de conexión.** Para cada necesidad, escribe la forma de conexión adecuada y justifica su seguridad:
   - a) Un DBA en el propio servidor que necesita arrancar la instancia.
   - b) Un script remoto que se conecta a una PDB mediante su servicio.
   - c) Un proceso programado que no debe tener la contraseña escrita en el script ni visible en la lista de procesos.
   - d) Un DBA que se conecta con privilegios de copia de seguridad en lugar de `SYSDBA`.

   Explica qué variables de entorno necesita SQL\*Plus y qué ocurre con `/ as sysdba` si `ORACLE_SID` apunta a otra instancia.

3. **Un script de operación robusto.** Escribe un script de SQL\*Plus que se ejecute desde el *shell* para comprobar el estado de la instancia y el espacio de los tablespaces, y que: termine con un código de salida distinto de cero si hay un error SQL o de sistema operativo, no muestre la contraseña, genere su salida en un archivo con formato legible y reciba un umbral como parámetro posicional. Explica cada directiva que usas (`WHENEVER SQLERROR`, `SET` de formato, `SPOOL`, parámetros) y cómo leería el *shell* el código de salida.

4. **Herramientas y comparación.** Analiza y propone acción:
   - a) Necesitas exportar el resultado de una consulta a CSV: indica las opciones de SQL\*Plus del material.
   - b) Quieres ver el plan y las estadísticas de una consulta sin trazar la sesión: explica qué muestra `AUTOTRACE` y qué opción usarías para no mostrar las filas.
   - c) Necesitas la DDL completa de una tabla: explica cómo la obtendrías.
   - d) Diseña un `glogin.sql` con un *prompt* que muestre usuario, contenedor e instancia, y explica por qué ayuda a evitar errores en producción.
   - e) Compara SQL\*Plus con SQLcl y con `psql`.

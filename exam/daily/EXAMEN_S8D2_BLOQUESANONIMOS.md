# Examen diario — Semana 8, Día 2: Bloques anónimos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 8, Día 2: *Bloques anónimos*), `FUNDAMENTALS/S8D2_BLOQUES_ANONIMOS.md`.
- **Motores involucrados:** Oracle Database. El bloque `DO` de PostgreSQL aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de lenguaje y uso operativo):**
  - Estructura y secciones de un bloque; orden de las declaraciones y declaración anticipada.
  - Bloques anidados, alcance y visibilidad; etiquetas; subprogramas locales.
  - Bloque anónimo frente a unidad almacenada.
  - Ciclo de vida en el servidor (shared pool, `COMMAND_TYPE = 47`).
  - Variables de enlace (`:v`) frente a variables de sustitución (`&v`).
  - Comandos de SQL\*Plus y SQLcl (`/`, `EXEC`, `SERVEROUTPUT`, `WHENEVER SQLERROR`, `SPOOL`).
  - Búfer de `DBMS_OUTPUT`; transacciones en el bloque; atomicidad a nivel de llamada ante una excepción no capturada.
  - Bloques anidados para aislar errores; privilegios con roles en el bloque anónimo frente a unidades con derechos del propietario.
  - Bloques enviados por aplicaciones; scripts idempotentes (`IF [NOT] EXISTS` en 23ai); `PRAGMA EXCEPTION_INIT` para errores esperados.
  - Presión en la shared pool (`ORA-04031`); bloques en Scheduler, a nivel de identificación; comparación con `DO`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procedimientos, funciones, parámetros y `AUTHID` en detalle → Semana 8, Día 3.
  - Paquetes → Semana 8, Día 4.
  - Excepciones predefinidas, `RAISE_APPLICATION_ERROR` y triggers → Semana 8, Día 5.
  - PL/SQL avanzado y SQL dinámico en profundidad → Semana 12.
  - SQL\*Plus como herramienta de administración → Semana 19, Día 1.
  - Privilegios y roles → Semana 21.
  - Scheduler (`DBMS_SCHEDULER`) → Semanas 23 y 25.
  - Shared pool y cursor sharing en profundidad → Semanas 31 y 32.
  - No se pide escribir bloques completos.

---

## Sección teórica

1. Describe las tres secciones de un bloque PL/SQL y sus reglas. ¿Qué errores captura la sección `EXCEPTION` de un bloque? ¿Qué debe contener como mínimo la sección ejecutable?

2. ¿En qué orden deben declararse los elementos en la sección declarativa? ¿Qué es una declaración anticipada y cuándo se necesita?

3. Explica la diferencia entre **alcance** y **visibilidad**. ¿Cómo se accede a una variable exterior oculta por otra del mismo nombre? ¿Para qué sirven los bloques anidados?

4. Compara un bloque anónimo con una unidad almacenada en almacenamiento, compilación, parámetros, privilegios, dependencias y uso típico.

5. Compara las variables de enlace (`:v`) y las variables de sustitución (`&v`): quién las procesa, efecto en la shared pool, riesgo de inyección y uso adecuado.

6. Explica cómo funciona el búfer de `DBMS_OUTPUT`. ¿Por qué los mensajes aparecen al terminar el bloque? ¿Por qué no es un mecanismo de registro para producción?

7. Explica la atomicidad a nivel de llamada: ¿qué revierte Oracle cuando un bloque termina con una excepción no capturada? ¿Qué cambia si la excepción se captura dentro del bloque?

8. Explica por qué un código que funciona en un bloque anónimo puede fallar al convertirlo en un procedimiento almacenado con `ORA-00942`. ¿Cuáles son las soluciones?

9. ¿Por qué los bloques anónimos generados con literales presionan la shared pool? ¿Cómo se diagnostica y se corrige?

---

## Sección práctica

**Ejercicio 1. Alcance y transacciones.** Analiza:

a) En un bloque exterior `v_total = 100` y en uno interior `v_total = 5`. ¿Qué muestran `v_total` y `exterior.v_total` dentro del interior, y `v_total` fuera de él?
b) Una sesión tiene un `UPDATE` pendiente (A). Luego ejecuta un bloque con dos `INSERT` (B y C); C produce una excepción no capturada. ¿Qué queda pendiente?
c) Un bloque anónimo inserta datos sin `COMMIT` y el usuario cierra SQL\*Plus con `EXIT`. ¿Qué ocurre por defecto? ¿Y si la sesión se interrumpe?
d) Dentro de un bloque con cambios pendientes se ejecuta `EXECUTE IMMEDIATE 'CREATE TABLE ...'`. ¿Qué ocurre con los cambios?

**Ejercicio 2. Script de despliegue robusto.** Un script de SQL\*Plus crea una tabla de parámetros, inserta datos de referencia y crea una vista; debe poder ejecutarse varias veces sin errores.

a) Describe cómo hacer idempotente la creación de la tabla antes de 23ai y en 23ai.
b) ¿Por qué capturar solo `ORA-00955` con `PRAGMA EXCEPTION_INIT` y no `OTHERS`? ¿Por qué aquí sí es aceptable un manejador que no hace nada?
c) ¿Cómo insertarías los datos de referencia sin duplicarlos?
d) ¿Qué directivas usarías para que el script se detenga y devuelva un código de error al orquestador ante cualquier fallo? ¿Qué no puede revertir `ROLLBACK`?
e) ¿Cómo dejarías registro de la ejecución?

**Ejercicio 3. Variables de enlace y de sustitución.** Analiza:

a) Un script pide el nombre de un esquema con `ACCEPT` y lo usa con `&esquema` en `DBMS_STATS.GATHER_SCHEMA_STATS`. ¿Es aceptable? ¿Con qué condiciones?
b) Una aplicación web construye un bloque anónimo concatenando el valor que escribe el usuario. ¿Qué dos problemas causa?
c) ¿Cómo devolvería un bloque anónimo un conjunto de resultados al cliente de SQL\*Plus?
d) ¿Por qué el texto `EXEC :v_region := 'NORTE'` seguido de un bloque que usa `:v_region` se compila una sola vez para cualquier región?

**Ejercicio 4. Aislar errores.** Se necesita vaciar con `TRUNCATE` todas las tablas del esquema `STAGING`, sin que el fallo en una detenga las demás.

a) Describe la estructura con bloques anidados.
b) ¿Cómo construirías de forma segura el nombre de cada tabla en el SQL dinámico?
c) ¿Tiene este patrón un coste por iteración comparable al de PostgreSQL? ¿Por qué?
d) Si este bloque se programara como trabajo `PLSQL_BLOCK` del Scheduler, ¿dónde quedaría el resultado y qué ocurre con `DBMS_OUTPUT`?

**Ejercicio 5. Comparación con PostgreSQL.** Explica las diferencias entre el bloque anónimo de Oracle y el bloque `DO` de PostgreSQL en:

a) Valores de entrada y salida.
b) Reutilización en caché.
c) `COMMIT` y `ROLLBACK`.
d) Comportamiento ante un error no capturado.
e) Subprogramas locales.
f) Salida de mensajes.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Declarativa (opcional), ejecutable (obligatoria, al menos una sentencia, puede ser `NULL;`), excepciones (opcional). Captura los errores de la sección ejecutable de ese bloque y de lo que este llama. |
| T2 | Tipos → variables y constantes → excepciones y pragmas → cursores → subprogramas locales al final. Declaración anticipada para subprogramas mutuamente recursivos. |
| T3 | Alcance = dónde existe; visibilidad = dónde se usa sin calificar. Se califica con la etiqueta. Los bloques anidados delimitan excepciones y la vida de las variables. |
| T4 | Anónimo: sin nombre ni almacenamiento, se compila en cada envío o se reutiliza, usa binds, privilegios del usuario con roles, sin dependencias, para scripts. Almacenado: diccionario, una compilación, parámetros, `DEFINER` sin roles, dependencias, reutilizable. |
| T5 | Enlace: las procesa el servidor, mismo texto, una compilación, sin inyección, para datos. Sustitución: el cliente reemplaza el texto, una compilación por valor, riesgo de inyección, para partes estructurales controladas por el DBA. |
| T6 | Búfer en la PGA de la sesión que el cliente lee con `GET_LINES` al terminar la llamada si tiene `SERVEROUTPUT`. Consume memoria y no se ve en trabajos ni aplicaciones. |
| T7 | Revierte los cambios de ese bloque, no los previos de la transacción, que continúa. Si se captura, no revierte nada: los cambios anteriores a la sentencia fallida permanecen y el manejador decide. |
| T8 | El anónimo usa los roles activos; el procedimiento `DEFINER` no cuenta los roles. Soluciones: `GRANT` directo al propietario o `AUTHID CURRENT_USER`. |
| T9 | Cada texto distinto es un hard parse costoso: fragmentación y `ORA-04031`. Diagnóstico: `V$SQL` con `COMMAND_TYPE = 47` y textos casi idénticos. Usar binds o procedimientos. |
| P1 | a) 5, 100 y 100. b) Se revierte B y queda A pendiente. c) `EXIT` confirma por defecto; si se interrumpe, se pierden. d) El DDL confirma implícitamente lo pendiente. |
| P2 | a) Consultar `USER_TABLES` o capturar `ORA-00955` con SQL dinámico; en 23ai, `CREATE TABLE IF NOT EXISTS`. b) Para que otros errores (espacio, privilegios) sigan deteniendo el script; ignorar es el resultado deseado. c) `MERGE`. d) `WHENEVER SQLERROR EXIT SQL.SQLCODE ROLLBACK` y `OSERROR`; el DDL y lo confirmado no se revierten. e) `SPOOL`, `SET ECHO`/`TIMING`. |
| P3 | a) Aceptable para partes estructurales controladas por el DBA, nunca con entrada no confiable; `SET VERIFY OFF`. b) Inyección y hard parse por valor. c) `VARIABLE rc REFCURSOR` y `PRINT`. d) El valor viaja aparte: mismo texto. |
| P4 | a) Bucle sobre `DBA_TABLES` con un bloque interno con `EXCEPTION` por tabla. b) `DBMS_ASSERT.ENQUOTE_NAME`. c) No: Oracle no crea subtransacción. d) Sesión del coordinador con privilegios del propietario; resultado en las vistas del Scheduler; `DBMS_OUTPUT` no se ve. |
| P5 | a) Binds de entrada y salida y `REF CURSOR` frente a ninguno. b) Cursor en la shared pool frente a sin caché. c) Siempre permitidos frente a solo fuera de una transacción explícita. d) Revierte el bloque y continúa frente a transacción abortada. e) Sí frente a no. f) `DBMS_OUTPUT` al final frente a `RAISE NOTICE` inmediato. |

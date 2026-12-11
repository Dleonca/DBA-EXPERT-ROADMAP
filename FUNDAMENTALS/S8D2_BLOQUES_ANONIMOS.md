# Bloques anónimos en PL/SQL

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudia el **bloque**, la unidad estructural de PL/SQL, y en particular el **bloque anónimo**: su estructura (`DECLARE`, `BEGIN`, `EXCEPTION`, `END`), las reglas de declaración, alcance y visibilidad, los bloques anidados y las etiquetas, los subprogramas locales, cómo se envía, compila, cachea y ejecuta un bloque anónimo en el servidor, su relación con las transacciones y los privilegios, y su uso desde los clientes (SQL\*Plus, SQLcl, SQL Developer, aplicaciones), con especial atención a los **scripts de administración y despliegue** del DBA. La arquitectura general de PL/SQL, los tipos, cursores y operaciones masivas se estudiaron en [S8D1](S8D1_PLSQL_ORACLE.md); los subprogramas almacenados se desarrollan en [S8D3](S8D3_PROCEDURES_FUNCTIONS.md), los paquetes en [S8D4](S8D4_PACKAGES.md) y el manejo de excepciones en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md). El equivalente en PostgreSQL, el bloque `DO`, se vio en [S7D2](S7D2_PLPGSQL.md), sección 2.2. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un **bloque** es la unidad básica de organización del código PL/SQL: agrupa declaraciones, sentencias ejecutables y manejadores de excepciones. Todo el código PL/SQL —procedimientos, funciones, paquetes, triggers— está formado por bloques.

Un **bloque anónimo** es un bloque **sin nombre** que **no se almacena** en la base de datos como objeto: se envía al servidor, se compila, se ejecuta y, una vez terminado, no queda como objeto del esquema (aunque su texto compilado puede permanecer temporalmente en la shared pool como cualquier cursor).

```sql
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(ownname => 'VENTAS', tabname => 'PEDIDO');
END;
/
```

Los bloques anónimos son la forma de ejecutar PL/SQL **sin crear objetos**:

| Uso | Ejemplo |
| --- | --- |
| **Llamar a subprogramas** almacenados o suministrados | `BEGIN DBMS_SCHEDULER.RUN_JOB('CIERRE'); END;` |
| **Scripts administrativos** | Recorrer el diccionario y ejecutar acciones (recompilar, recopilar estadísticas, crear particiones) |
| **Scripts de despliegue** | DDL condicional e idempotente, migraciones de datos |
| **Correcciones de datos puntuales** | Ajustes que requieren lógica procedural y se ejecutan una vez |
| **Pruebas** de código | Probar procedimientos y funciones con distintos parámetros |
| **Llamadas desde aplicaciones** | Una aplicación envía un bloque que ejecuta varias operaciones en un solo viaje de ida y vuelta |

Para un DBA de Oracle, el bloque anónimo es la **herramienta de trabajo diaria**: casi toda la administración avanzada se realiza escribiendo pequeños bloques que llaman a paquetes `DBMS_*` o que automatizan tareas sobre el diccionario. Conocer sus reglas (alcance, transacciones, privilegios, comportamiento ante errores, interacción con SQL\*Plus) es lo que separa un script robusto de uno que deja la base en un estado inconsistente cuando algo falla.

---

## 2. Fundamentos y conceptos

### 2.1. Estructura de un bloque

```sql
<<etiqueta>>                 -- opcional
DECLARE                       -- opcional: sección declarativa
    declaraciones;
BEGIN                         -- obligatorio: sección ejecutable
    sentencias;
EXCEPTION                     -- opcional: sección de manejo de excepciones
    WHEN excepcion THEN
        sentencias;
END etiqueta;                 -- el nombre de la etiqueta tras END es opcional
```

| Sección | Contenido | Reglas |
| --- | --- | --- |
| **Declarativa** (`DECLARE`) | Tipos, variables, constantes, cursores, excepciones de usuario, subprogramas locales | Los elementos se crean al entrar en el bloque y desaparecen al salir |
| **Ejecutable** (`BEGIN ... END`) | Sentencias PL/SQL y SQL | Debe contener **al menos una sentencia** (puede ser `NULL;`) |
| **Excepciones** (`EXCEPTION`) | Manejadores `WHEN ... THEN` | Solo captura errores producidos en la sección ejecutable **de este bloque** (y de los bloques que este llama) |

En los subprogramas almacenados, la palabra `DECLARE` no se usa: la sección declarativa va entre la cabecera (`... IS` / `... AS`) y `BEGIN` ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).

### 2.2. Orden de las declaraciones

Dentro de la sección declarativa, PL/SQL exige que **cada elemento se declare antes de usarse**. El orden habitual es:

1. Tipos (`TYPE`, `SUBTYPE`).
2. Constantes y variables.
3. Excepciones de usuario y sus `PRAGMA EXCEPTION_INIT`.
4. Cursores.
5. **Subprogramas locales** (procedimientos y funciones declarados dentro del bloque), siempre **al final** de la sección declarativa.

Si dos subprogramas locales se llaman mutuamente, uno de ellos debe tener una **declaración anticipada** (*forward declaration*): su cabecera, sin cuerpo, antes del otro.

### 2.3. Bloques anidados, alcance y visibilidad

Un bloque puede contener otros bloques en su sección ejecutable o en su sección de excepciones:

```sql
<<exterior>>
DECLARE
    v_total NUMBER := 100;
BEGIN
    <<interior>>
    DECLARE
        v_total NUMBER := 5;              -- oculta a la variable del bloque exterior
    BEGIN
        DBMS_OUTPUT.PUT_LINE(v_total);           -- 5
        DBMS_OUTPUT.PUT_LINE(exterior.v_total);  -- 100: referencia calificada con la etiqueta
    END interior;
    DBMS_OUTPUT.PUT_LINE(v_total);               -- 100
END exterior;
/
```

Conceptos:

- **Alcance** (*scope*): la región del código donde un identificador existe. Una variable existe desde su declaración hasta el final del bloque donde se declaró, incluidos sus bloques anidados.
- **Visibilidad** (*visibility*): la región donde el identificador puede usarse **sin calificar**. Si un bloque interior declara un identificador con el mismo nombre, oculta al exterior; el exterior sigue accesible **calificándolo con la etiqueta** del bloque.
- Un bloque exterior **no** puede ver las variables de sus bloques interiores.

Los bloques anidados sirven para:

- **Delimitar el manejo de excepciones:** capturar un error en una parte concreta del código y continuar con el resto (sección 4.4).
- **Limitar la vida de las variables** a la parte del código que las necesita.

### 2.4. Etiquetas

Una **etiqueta** (`<<nombre>>`) identifica un bloque o un bucle:

- Permite **calificar** identificadores ocultos (`exterior.v_total`).
- Permite **salir** o **continuar** un bucle exterior desde uno interior (`EXIT exterior WHEN ...`, `CONTINUE exterior`).
- Mejora la legibilidad en bloques largos (`END interior;`).

### 2.5. Subprogramas locales

Un bloque anónimo puede declarar **procedimientos y funciones locales**, visibles solo dentro de él:

```sql
DECLARE
    v_contador PLS_INTEGER := 0;

    PROCEDURE registrar(p_texto VARCHAR2) IS
    BEGIN
        v_contador := v_contador + 1;
        DBMS_OUTPUT.PUT_LINE(TO_CHAR(SYSTIMESTAMP, 'HH24:MI:SS') || ' [' || v_contador || '] ' || p_texto);
    END registrar;
BEGIN
    registrar('Inicio del proceso');
    -- ...
    registrar('Fin del proceso');
END;
/
```

Los subprogramas locales permiten **estructurar** scripts largos sin crear objetos en la base de datos. Pueden acceder a las variables del bloque que los contiene. No pueden invocarse desde SQL (una función local no puede usarse dentro de un `SELECT` del mismo bloque); para eso existen las funciones en la cláusula `WITH` de una consulta ([S5D4](S5D4_CTE.md), sección 5.2) o las funciones almacenadas.

### 2.6. Bloques anónimos frente a unidades almacenadas

| Aspecto | Bloque anónimo | Procedimiento / función / paquete almacenado |
| --- | --- | --- |
| Nombre | No | Sí |
| Almacenamiento | No (solo el texto, temporalmente, en la shared pool) | Diccionario de datos (`DBA_SOURCE`, `DBA_OBJECTS`) |
| Compilación | En cada envío (o reutilizado desde la shared pool si el texto es idéntico) | Una vez, al crear o modificar |
| Parámetros | No directamente; se usan **variables de enlace** del cliente | Parámetros formales `IN`, `OUT`, `IN OUT` |
| Privilegios con los que se ejecuta | Los del **usuario que lo ejecuta**, **con sus roles activos** | Por defecto, los del **propietario**, **sin roles** (`AUTHID DEFINER`) |
| Dependencias registradas | No | Sí (invalidación y recompilación) |
| Reutilización | Copiar el texto | Llamar por su nombre desde cualquier sitio |
| Uso típico | Scripts, pruebas, llamadas, tareas puntuales | Lógica reutilizable, interfaces para aplicaciones |

---

## 3. Arquitectura y componentes

### 3.1. Ciclo de vida de un bloque anónimo en el servidor

Cuando un cliente envía un bloque anónimo:

1. El texto completo del bloque (desde `DECLARE` o `BEGIN` hasta el `END;` final) llega al servidor como **una sola llamada**.
2. Oracle busca en la **shared pool** un cursor con **exactamente el mismo texto** (y el mismo entorno). Si lo encuentra, lo reutiliza (*soft parse*); si no, **compila** el bloque (*hard parse*): análisis, resolución de nombres contra el diccionario, comprobación de privilegios, generación de código.
3. Se **ejecuta**: el motor PL/SQL recorre el código y envía al motor SQL cada sentencia SQL que contiene ([S8D1](S8D1_PLSQL_ORACLE.md), sección 3.1).
4. Al terminar, el resultado (éxito o error) vuelve al cliente, junto con los valores de las variables de enlace de salida y el contenido del búfer de `DBMS_OUTPUT` si el cliente lo solicita.
5. El bloque **no queda** como objeto, pero su cursor puede permanecer en la shared pool y aparecer en `V$SQL` (con `COMMAND_TYPE = 47`, *PL/SQL EXECUTE*) hasta que se expulse.

Las sentencias SQL **dentro** del bloque se comparten en la shared pool como cursores independientes, con sus variables PL/SQL convertidas en variables de enlace.

### 3.2. Variables de enlace en bloques anónimos

Un bloque anónimo no tiene parámetros, pero puede recibir y devolver valores mediante **variables de enlace del cliente** (*bind variables*), escritas con dos puntos (`:nombre`):

```sql
-- SQL*Plus / SQLcl
VARIABLE v_total NUMBER
VARIABLE v_region VARCHAR2(20)
EXEC :v_region := 'NORTE'

BEGIN
    SELECT SUM(total) INTO :v_total
    FROM   pedido p JOIN cliente c ON c.cliente_id = p.cliente_id
    WHERE  c.region = :v_region;
END;
/

PRINT v_total
```

Ventajas:

- El **texto del bloque es siempre el mismo**, sea cual sea el valor: se compila una vez y se reutiliza.
- No hay riesgo de **inyección**: los valores nunca forman parte del texto del código.
- Permiten **devolver** valores al cliente (variables de salida), incluidos `REF CURSOR` (`VARIABLE rc REFCURSOR`).

Desde una aplicación, el mecanismo es el mismo: el controlador (JDBC con `CallableStatement`, OCI, `python-oracledb`) envía el texto del bloque con marcadores `:nombre` y los valores por separado.

### 3.3. Variables de sustitución de SQL\*Plus: no confundir

SQL\*Plus y SQLcl tienen además **variables de sustitución** (`&nombre`, `&&nombre`, `DEFINE`, `ACCEPT`), que funcionan de forma totalmente distinta:

| Aspecto | Variable de enlace (`:v`) | Variable de sustitución (`&v`) |
| --- | --- | --- |
| Quién la procesa | El **servidor**, como valor separado del código | El **cliente**, que **reemplaza el texto** antes de enviarlo |
| Texto que llega al servidor | Siempre el mismo | Cambia con cada valor |
| Efecto en la shared pool | Una sola compilación | Una compilación por valor distinto |
| Riesgo de inyección | No | Sí: el valor se convierte en parte del código |
| Uso adecuado | Valores de datos | Partes estructurales de scripts (nombres de esquema, rutas de archivos) controladas por el DBA |

```sql
-- Sustitución: SQL*Plus reemplaza &esquema por el texto introducido antes de enviar el bloque
ACCEPT esquema PROMPT 'Esquema: '
BEGIN
    DBMS_STATS.GATHER_SCHEMA_STATS(ownname => '&esquema');
END;
/
```

En scripts administrativos, las variables de sustitución son útiles para parametrizar nombres, pero **nunca** deben usarse con valores introducidos por usuarios no confiables, y `SET VERIFY OFF` evita que SQL\*Plus muestre el texto antes y después de la sustitución.

### 3.4. Componentes del cliente: SQL\*Plus y SQLcl

| Comando del cliente | Función |
| --- | --- |
| **`/`** (en una línea sola) | Envía al servidor el bloque PL/SQL del búfer y lo ejecuta. El `;` final de `END;` termina el bloque, pero **no** lo ejecuta |
| `.` (en una línea sola) | Termina la introducción del bloque sin ejecutarlo |
| **`EXEC[UTE] sentencia`** | Atajo de una línea: SQL\*Plus envuelve la sentencia en `BEGIN ... END;` |
| **`SET SERVEROUTPUT ON [SIZE UNLIMITED] [FORMAT WRAPPED]`** | Hace que, tras cada llamada, el cliente lea y muestre el búfer de `DBMS_OUTPUT` |
| `VARIABLE`, `PRINT` | Declarar y mostrar variables de enlace del cliente |
| `DEFINE`, `ACCEPT`, `&`, `&&`, `SET VERIFY` | Variables de sustitución |
| **`WHENEVER SQLERROR EXIT [código] [ROLLBACK \| COMMIT]`** | Comportamiento del script ante errores (sección 5.3) |
| `SPOOL archivo` | Guardar la salida en un archivo (registro de la ejecución) |
| `SHOW ERRORS` | Errores de compilación del último objeto creado |
| `SET ECHO ON`, `SET TIMING ON`, `SET FEEDBACK` | Mostrar los comandos, tiempos de ejecución y mensajes de resultado |

**SQLcl** es la herramienta de línea de comandos moderna de Oracle: compatible con los scripts de SQL\*Plus, añade historial, edición de comandos, formatos de salida (`CSV`, `JSON`), integración con Liquibase para despliegues y comandos adicionales.

En **SQL Developer**, un bloque anónimo se ejecuta como script (F5) o como sentencia (Ctrl+Enter); la salida de `DBMS_OUTPUT` se muestra en un panel propio que hay que activar.

---

## 4. Funcionamiento interno

### 4.1. El búfer de `DBMS_OUTPUT`

`DBMS_OUTPUT.PUT_LINE` **no** escribe en la pantalla: escribe en un **búfer en la memoria de la sesión** (en la PGA/UGA del servidor). El cliente, si tiene `SERVEROUTPUT` activado, llama a `DBMS_OUTPUT.GET_LINES` **después** de cada llamada para leer el búfer y mostrarlo.

Consecuencias:

- Los mensajes aparecen **al terminar el bloque**, no mientras se ejecuta: un bloque que dura una hora no muestra nada hasta el final. Para seguir el progreso en tiempo real se usan `DBMS_APPLICATION_INFO` y `V$SESSION_LONGOPS` ([S8D1](S8D1_PLSQL_ORACLE.md), sección 6.7), o un registro en una tabla con transacción autónoma.
- El búfer consume **memoria del servidor**: millones de líneas ocupan mucha PGA. Desde Oracle 10g R2, el tamaño puede ser ilimitado (`SET SERVEROUTPUT ON SIZE UNLIMITED`, o `DBMS_OUTPUT.ENABLE(NULL)`); cada línea admite hasta 32 767 bytes.
- Si el cliente **no** tiene `SERVEROUTPUT` activado (por ejemplo, una aplicación o un trabajo programado), `PUT_LINE` no produce ningún efecto visible (y, si no se ha llamado a `ENABLE`, ni siquiera guarda los mensajes).
- `DBMS_OUTPUT` es una herramienta de **depuración y scripts interactivos**, no un mecanismo de registro para producción.

### 4.2. Transacciones y bloques anónimos

Un bloque anónimo **no** inicia ni termina transacciones por sí mismo ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 2.2):

- Se ejecuta en la transacción de la sesión. Si la sesión ya tenía cambios pendientes, el bloque continúa esa transacción.
- Puede ejecutar `COMMIT`, `ROLLBACK` y `SAVEPOINT` en cualquier punto, sin restricciones especiales (a diferencia del bloque `DO` de PostgreSQL, [S7D3](S7D3_PROCEDIMIENTOS.md), sección 2.5).
- Si el bloque **no** hace `COMMIT`, sus cambios quedan **pendientes** al terminar: en SQL\*Plus, se confirmarán al salir normalmente (`EXIT`, por defecto con `COMMIT`) o se perderán si la sesión se interrumpe. Es una fuente habitual de confusiones ("el script terminó bien pero los datos no están").
- Cualquier **DDL** dentro del bloque (por SQL dinámico) confirma **implícitamente** todo lo pendiente ([S4D3](S4D3_DDL_DML.md), sección 4.2).

### 4.3. Atomicidad ante una excepción no capturada

Si un bloque anónimo termina con una **excepción no capturada**, Oracle aplica la **atomicidad a nivel de llamada**: revierte los cambios que hizo **ese bloque** (como si hubiera un punto de guardado implícito al empezar la llamada), pero **no** los cambios que la transacción tuviera antes de ejecutarlo, ni los que el propio bloque hubiera confirmado con `COMMIT`.

```text
UPDATE ...;                 -- cambio pendiente previo (A)
BEGIN
    INSERT ...;             -- (B)
    INSERT ...;             -- (C) → excepción no capturada
END;
/
-- Resultado: B se revierte; A sigue pendiente; la transacción continúa
```

En cambio, si la excepción **se captura** dentro del bloque, Oracle **no** revierte nada automáticamente: los cambios anteriores a la sentencia que falló (dentro del propio bloque) permanecen, y el manejador decide qué hacer (normalmente `ROLLBACK` o relanzar la excepción). Esta diferencia, y su contraste con PostgreSQL (donde un bloque con `EXCEPTION` revierte todo su contenido; [S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 3.3), se desarrollan en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md).

### 4.4. Bloques anidados para aislar errores

Un bloque anidado con su propia sección `EXCEPTION` permite tratar un error **localmente** y continuar con el resto del bloque exterior:

```sql
BEGIN
    FOR r IN (SELECT owner, table_name FROM dba_tables WHERE owner = 'STAGING') LOOP
        BEGIN
            EXECUTE IMMEDIATE 'TRUNCATE TABLE ' ||
                DBMS_ASSERT.ENQUOTE_NAME(r.owner) || '.' || DBMS_ASSERT.ENQUOTE_NAME(r.table_name);
        EXCEPTION
            WHEN OTHERS THEN
                DBMS_OUTPUT.PUT_LINE('No se pudo vaciar ' || r.table_name || ': ' || SQLERRM);
        END;
    END LOOP;
END;
/
```

Cada tabla se procesa en su propio bloque: un error en una no detiene las demás. A diferencia de PostgreSQL, en Oracle este patrón **no** crea una subtransacción ni tiene un costo significativo por iteración.

### 4.5. Privilegios: el bloque anónimo usa los roles

Esta es una de las diferencias de comportamiento más importantes para el DBA:

- Un **bloque anónimo** se ejecuta con los privilegios del **usuario actual**, incluidos los recibidos a través de **roles activos** en la sesión (como `DBA`).
- Un **procedimiento almacenado con derechos del propietario** (el valor por defecto, `AUTHID DEFINER`) se compila y ejecuta con los privilegios del **propietario**, **sin roles**: solo cuentan los privilegios concedidos **directamente** ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).

Consecuencia típica:

```text
1. Un usuario con el rol DBA prueba un bloque anónimo que lee DBA_USERS: funciona.
2. Convierte el mismo código en un procedimiento: al compilar, ORA-00942: table or view does not exist.
3. Motivo: el privilegio sobre DBA_USERS le llega por el rol DBA, que no cuenta en el procedimiento.
4. Solución: conceder el privilegio directamente al propietario (GRANT SELECT ON sys.dba_users TO ...),
   o usar AUTHID CURRENT_USER si el diseño lo permite.
```

### 4.6. Bloques anónimos enviados por aplicaciones

Las aplicaciones también pueden enviar bloques anónimos (por ejemplo, para ejecutar varias operaciones en un solo viaje de red o para llamar a procedimientos con parámetros de salida). Recomendaciones:

- Usar **variables de enlace** para todos los valores: un bloque con literales distintos en cada llamada es un texto distinto y obliga a un *hard parse* cada vez, llenando la shared pool de cursores casi idénticos (visibles en `V$SQL` con el mismo `FORCE_MATCHING_SIGNATURE`).
- Si la lógica se repite, **convertirla en un procedimiento almacenado**: se compila una vez, sus dependencias quedan registradas, se gestiona con privilegios propios y se reutiliza desde cualquier aplicación.
- Recordar que los bloques enviados por la aplicación se ejecutan con los privilegios (y roles) de la **cuenta de la aplicación**.

---

## 5. Conceptos técnicos importantes

### 5.1. Scripts idempotentes

Un script de despliegue es **idempotente** si puede ejecutarse varias veces con el mismo resultado final, sin errores en las ejecuciones repetidas. Es imprescindible en despliegues reales, donde un script puede fallar a mitad y volver a lanzarse.

Técnicas en Oracle:

| Técnica | Ejemplo |
| --- | --- |
| **Comprobar el diccionario antes de actuar** | Crear la tabla solo si no existe en `USER_TABLES` |
| **Capturar el error esperado** | Capturar `ORA-00955` (nombre ya usado) al crear, u `ORA-00942` al eliminar algo que no existe |
| **`CREATE OR REPLACE`** | Para vistas, procedimientos, funciones, paquetes, triggers, sinónimos |
| **`IF [NOT] EXISTS` en DDL** (Oracle **23ai**) | `CREATE TABLE IF NOT EXISTS ...`, `DROP TABLE IF EXISTS ...` |
| **`MERGE`** para datos de referencia | Insertar o actualizar parámetros sin duplicar |

Antes de 23ai, el DDL condicional requería bloques anónimos con SQL dinámico y manejo de excepciones; en 23ai, la sintaxis `IF [NOT] EXISTS` simplifica muchos scripts.

### 5.2. Excepciones con nombre para errores conocidos

Para capturar un error concreto de Oracle por su número, se declara una excepción y se asocia con **`PRAGMA EXCEPTION_INIT`**:

```sql
DECLARE
    e_ya_existe EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_ya_existe, -955);     -- ORA-00955: name is already used by an existing object
BEGIN
    EXECUTE IMMEDIATE 'CREATE TABLE ventas.parametro (clave VARCHAR2(50) PRIMARY KEY, valor VARCHAR2(4000))';
EXCEPTION
    WHEN e_ya_existe THEN
        NULL;                                       -- la tabla ya existía: es el resultado deseado
END;
/
```

Capturar **solo** el error esperado (no `OTHERS`) garantiza que cualquier otro problema (tablespace lleno, falta de privilegios) siga deteniendo el script. Este es uno de los pocos casos en los que un manejador que no hace nada (`NULL;`) es correcto, porque el error capturado representa exactamente el estado buscado. El manejo de excepciones se desarrolla en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md).

### 5.3. Control de errores en scripts de SQL\*Plus

Por defecto, SQL\*Plus **continúa** con la siguiente sentencia del script aunque una falle. En un despliegue, eso puede significar ejecutar el paso 7 sobre una base en la que el paso 3 falló. Las directivas de control:

```sql
WHENEVER SQLERROR EXIT SQL.SQLCODE ROLLBACK    -- ante un error SQL o PL/SQL: revertir y salir con el código de error
WHENEVER OSERROR  EXIT FAILURE ROLLBACK        -- ante un error del sistema operativo (por ejemplo, al escribir el spool)
```

- `EXIT SQL.SQLCODE` devuelve al sistema operativo un código de salida distinto de cero, que el orquestador del despliegue (un script de shell, una herramienta de CI/CD) puede detectar. Los códigos de salida se truncan según el sistema operativo (en Unix, módulo 256), por lo que suele usarse `EXIT FAILURE` cuando solo importa el éxito o el fracaso.
- `ROLLBACK` revierte lo pendiente; lo confirmado (incluido todo DDL) no puede revertirse, lo que refuerza la necesidad de scripts idempotentes.
- `WHENEVER SQLERROR CONTINUE` restablece el comportamiento por defecto para secciones donde los errores son esperables.

### 5.4. Bloques anónimos y la shared pool

Los bloques anónimos generados dinámicamente con valores literales son una causa conocida de **fragmentación y presión en la shared pool**:

- Cada texto distinto se compila (*hard parse*) y ocupa memoria en la library cache.
- La compilación de un bloque PL/SQL es más costosa que la de una sentencia SQL simple.
- En casos extremos, aparecen esperas en la shared pool y errores `ORA-04031` (no hay memoria contigua suficiente).

El diagnóstico se hace buscando en `V$SQL` (o `V$SQLAREA`) muchos cursores con `COMMAND_TYPE = 47` y textos casi idénticos. La solución es usar variables de enlace o procedimientos almacenados. `CURSOR_SHARING = FORCE` no siempre resuelve el problema para los literales dentro de bloques PL/SQL.

### 5.5. Bloques anónimos en tareas programadas

En **Oracle Scheduler**, un trabajo puede ser de tipo `PLSQL_BLOCK`, cuyo cuerpo es un bloque anónimo:

```sql
BEGIN
    DBMS_SCHEDULER.CREATE_JOB(
        job_name        => 'PURGA_LOGS_DIARIA',
        job_type        => 'PLSQL_BLOCK',
        job_action      => 'BEGIN app.purgar_logs(p_dias => 90); END;',
        start_date      => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY; BYHOUR=3; BYMINUTE=15',
        enabled         => TRUE);
END;
/
```

Consideraciones: el bloque se ejecuta en una sesión del **coordinador de trabajos**, con los privilegios del **propietario del trabajo** (sin `SERVEROUTPUT`: `DBMS_OUTPUT` no se ve; el resultado y los errores quedan en `DBA_SCHEDULER_JOB_RUN_DETAILS`). Para lógica de más de una línea, es preferible que el bloque solo llame a un **procedimiento almacenado** (tipo `STORED_PROCEDURE`), más fácil de mantener, versionar y probar.

### 5.6. Bloque anónimo de Oracle frente a bloque `DO` de PostgreSQL

| Aspecto | Bloque anónimo (Oracle) | `DO` (PostgreSQL) |
| --- | --- | --- |
| Sintaxis | `[DECLARE ...] BEGIN ... END;` + `/` en SQL\*Plus | `DO $$ [DECLARE ...] BEGIN ... END $$;` |
| Valores de entrada y salida | **Variables de enlace** del cliente (`:v`), incluidas de salida y `REF CURSOR` | No admite parámetros ni devuelve resultados (solo mensajes `NOTICE`) |
| Reutilización en caché | Cursor en la shared pool, compartido | No se cachea entre ejecuciones |
| `COMMIT` / `ROLLBACK` | Siempre permitidos | Solo si el `DO` no está dentro de una transacción explícita (11+) |
| Error no capturado | Revierte los cambios del bloque; la transacción continúa | La transacción queda abortada |
| Privilegios | Del usuario, con roles | Del usuario |
| Subprogramas locales | Sí | No (se usan funciones almacenadas o temporales) |
| Salida de mensajes | `DBMS_OUTPUT` (búfer, se ve al final) | `RAISE NOTICE` (se envía al cliente inmediatamente) |

---

## 6. Ejemplos ilustrativos

### 6.1. Bloque completo con todas sus secciones

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
    c_dias        CONSTANT PLS_INTEGER := 90;
    v_limite      DATE := TRUNC(SYSDATE) - c_dias;
    v_borradas    PLS_INTEGER;
    e_tabla_bloqueada EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_tabla_bloqueada, -54);   -- ORA-00054: resource busy
BEGIN
    DELETE FROM app.sesion_web WHERE fin < v_limite;
    v_borradas := SQL%ROWCOUNT;
    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Sesiones eliminadas: ' || v_borradas);
EXCEPTION
    WHEN e_tabla_bloqueada THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Tabla bloqueada por otra sesión; reintentar más tarde.');
    WHEN OTHERS THEN
        ROLLBACK;
        RAISE;                                        -- relanzar: el script debe fallar
END;
/
```

Qué ilustra:

- Constante y variable calculada en la sección declarativa.
- `SQL%ROWCOUNT` justo después del `DELETE` (antes de cualquier otra sentencia que lo cambie).
- `COMMIT` explícito: el resultado no depende de cómo termine la sesión de SQL\*Plus.
- Excepción con nombre para un error concreto y esperable, y `WHEN OTHERS` que **revierte y relanza** (no silencia) cualquier otro error.

### 6.2. Script de despliegue idempotente

```sql
WHENEVER SQLERROR EXIT FAILURE ROLLBACK
SPOOL despliegue_v42.log
SET ECHO ON TIMING ON

-- 1. Columna nueva, solo si no existe (compatible con 19c)
DECLARE
    v_existe PLS_INTEGER;
BEGIN
    SELECT COUNT(*) INTO v_existe
    FROM   user_tab_columns
    WHERE  table_name = 'PEDIDO' AND column_name = 'CANAL';

    IF v_existe = 0 THEN
        EXECUTE IMMEDIATE 'ALTER TABLE pedido ADD (canal VARCHAR2(20 CHAR) DEFAULT ''WEB'' NOT NULL)';
    END IF;
END;
/

-- 2. Índice, capturando solo el error "ya existe"
DECLARE
    e_ya_existe EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_ya_existe, -955);
BEGIN
    EXECUTE IMMEDIATE 'CREATE INDEX ix_pedido_canal ON pedido (canal) ONLINE';
EXCEPTION
    WHEN e_ya_existe THEN NULL;
END;
/

-- 3. Datos de referencia
MERGE INTO parametro p
USING (SELECT 'CANAL_DEFECTO' AS clave, 'WEB' AS valor FROM dual) s
   ON (p.clave = s.clave)
WHEN MATCHED THEN UPDATE SET p.valor = s.valor
WHEN NOT MATCHED THEN INSERT (clave, valor) VALUES (s.clave, s.valor);
COMMIT;

-- 4. Código PL/SQL (CREATE OR REPLACE es idempotente por naturaleza)
@@paquetes/pkg_pedido.pks
@@paquetes/pkg_pedido.pkb

SPOOL OFF
```

```sql
-- Oracle 23ai: el paso 2 se simplifica con IF NOT EXISTS
CREATE INDEX IF NOT EXISTS ix_pedido_canal ON pedido (canal) ONLINE;
-- Para el paso 1 (añadir una columna), comprobar en la documentación de la versión en uso
-- si la cláusula se admite a nivel de columna; si no, mantener la comprobación del diccionario
```

El script puede ejecutarse varias veces; ante cualquier error inesperado, `WHENEVER SQLERROR` lo detiene y devuelve un código de fallo; el `SPOOL` deja constancia de lo ejecutado. `@@` ejecuta otros scripts relativos a la ubicación del actual.

### 6.3. Recorrer el diccionario para administrar

```sql
-- Recopilar estadísticas de las tablas del esquema VENTAS con estadísticas obsoletas
SET SERVEROUTPUT ON SIZE UNLIMITED
DECLARE
    v_inicio TIMESTAMP;
BEGIN
    FOR r IN (SELECT owner, table_name
              FROM   dba_tab_statistics
              WHERE  owner = 'VENTAS'
              AND    object_type = 'TABLE'
              AND    (stale_stats = 'YES' OR last_analyzed IS NULL)
              ORDER  BY table_name)
    LOOP
        v_inicio := SYSTIMESTAMP;
        DBMS_STATS.GATHER_TABLE_STATS(ownname => r.owner, tabname => r.table_name,
                                      cascade => TRUE, degree => 4);
        DBMS_OUTPUT.PUT_LINE(RPAD(r.table_name, 32) ||
                             TO_CHAR(EXTRACT(SECOND FROM (SYSTIMESTAMP - v_inicio)), '990.00') || ' s');
    END LOOP;
END;
/
```

Un patrón muy común del DBA: una consulta al diccionario determina **sobre qué** actuar, y un paquete `DBMS_*` realiza la acción. `DBMS_STATS.GATHER_TABLE_STATS` hace un `COMMIT` implícito (es una operación de diccionario). El tiempo mostrado solo toma la parte de segundos del intervalo: es una simplificación válida para tablas pequeñas.

### 6.4. Variables de enlace y `REF CURSOR` hacia el cliente

```sql
VARIABLE rc REFCURSOR
VARIABLE v_region VARCHAR2(20)
EXEC :v_region := 'SUR'

BEGIN
    OPEN :rc FOR
        SELECT c.cliente_id, c.nombre, SUM(p.total) AS total
        FROM   cliente c JOIN pedido p ON p.cliente_id = c.cliente_id
        WHERE  c.region = :v_region
        GROUP  BY c.cliente_id, c.nombre
        ORDER  BY total DESC
        FETCH FIRST 10 ROWS ONLY;
END;
/

PRINT rc
```

El bloque abre un cursor y lo devuelve al cliente a través de la variable de enlace `:rc`; SQL\*Plus lo recorre con `PRINT`. Es exactamente el mecanismo que usan las aplicaciones para recibir conjuntos de resultados desde PL/SQL.

### 6.5. Subprogramas locales para estructurar un script

```sql
DECLARE
    v_errores PLS_INTEGER := 0;

    PROCEDURE log(p_texto VARCHAR2) IS
    BEGIN
        DBMS_OUTPUT.PUT_LINE(TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS') || '  ' || p_texto);
    END;

    PROCEDURE recompilar(p_owner VARCHAR2, p_tipo VARCHAR2, p_nombre VARCHAR2) IS
    BEGIN
        EXECUTE IMMEDIATE 'ALTER ' ||
            CASE p_tipo WHEN 'PACKAGE BODY' THEN 'PACKAGE' ELSE p_tipo END || ' ' ||
            DBMS_ASSERT.ENQUOTE_NAME(p_owner) || '.' || DBMS_ASSERT.ENQUOTE_NAME(p_nombre) ||
            CASE p_tipo WHEN 'PACKAGE BODY' THEN ' COMPILE BODY' ELSE ' COMPILE' END;
        log('OK     ' || p_tipo || ' ' || p_nombre);
    EXCEPTION
        WHEN OTHERS THEN
            v_errores := v_errores + 1;
            log('ERROR  ' || p_tipo || ' ' || p_nombre || ': ' || SQLERRM);
    END;
BEGIN
    log('Inicio de recompilación');
    FOR r IN (SELECT owner, object_type, object_name
              FROM   dba_objects
              WHERE  owner = 'VENTAS' AND status = 'INVALID'
              AND    object_type IN ('VIEW', 'PROCEDURE', 'FUNCTION', 'PACKAGE', 'PACKAGE BODY', 'TRIGGER')
              ORDER  BY CASE object_type WHEN 'VIEW' THEN 1 WHEN 'PACKAGE' THEN 2 ELSE 3 END)
    LOOP
        recompilar(r.owner, r.object_type, r.object_name);
    END LOOP;
    log('Fin. Errores: ' || v_errores);
END;
/
```

Los subprogramas locales `log` y `recompilar` organizan el script sin crear objetos. En la práctica, para recompilar se prefiere `UTL_RECOMP` (que resuelve el orden de dependencias y puede trabajar en paralelo); el ejemplo ilustra la estructura.

### 6.6. Diagnóstico de bloques anónimos con literales en la shared pool

```sql
-- Bloques PL/SQL con el mismo patrón pero distintos literales
SELECT force_matching_signature,
       COUNT(*)              AS versiones,
       MIN(SUBSTR(sql_text, 1, 80)) AS ejemplo
FROM   v$sql
WHERE  command_type = 47                     -- PL/SQL EXECUTE
GROUP  BY force_matching_signature
HAVING COUNT(*) > 100
ORDER  BY versiones DESC;
```

Un número alto de versiones con la misma firma indica una aplicación que genera bloques anónimos con literales. La corrección está en la aplicación: variables de enlace o llamada a un procedimiento almacenado.

---

## 7. Enfoque profesional DBA

- **Usar bloques anónimos como herramienta de administración:** llamadas a paquetes `DBMS_*`, recorridos del diccionario, tareas puntuales; estructurarlos con subprogramas locales y bloques anidados cuando crecen.
- **Escribir scripts de despliegue robustos:** idempotentes (comprobaciones en el diccionario, excepciones esperadas con nombre, `CREATE OR REPLACE`, `IF [NOT] EXISTS` en 23ai), con `WHENEVER SQLERROR EXIT`, `SPOOL` de la ejecución y confirmaciones explícitas.
- **Gestionar las transacciones explícitamente:** `COMMIT` o `ROLLBACK` deliberados en cada bloque que modifica datos; recordar que el DDL confirma implícitamente y que SQL\*Plus confirma al salir.
- **Capturar solo los errores esperados** y relanzar el resto, para que los scripts fallen de forma visible ante problemas imprevistos.
- **Distinguir variables de enlace y de sustitución:** valores con `:variable`; sustitución (`&`) solo para partes estructurales controladas por el DBA, con `SET VERIFY OFF`.
- **Tener presente el modelo de privilegios:** lo que funciona en un bloque anónimo con roles puede fallar en un procedimiento almacenado; conceder privilegios directos cuando el código pasa a ser almacenado.
- **Vigilar el uso de bloques anónimos por las aplicaciones:** literales que provocan *hard parses* y presión en la shared pool; promover variables de enlace y procedimientos almacenados.
- **No usar `DBMS_OUTPUT` para seguir procesos en producción:** preferir `DBMS_APPLICATION_INFO`, `V$SESSION_LONGOPS` y registros persistentes.
- **En trabajos programados**, limitar el bloque a la llamada de un procedimiento almacenado y revisar los resultados en `DBA_SCHEDULER_JOB_RUN_DETAILS`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Olvidar la `/` tras el bloque en SQL\*Plus | El bloque no se ejecuta (el cliente sigue esperando) | `/` en una línea sola tras `END;` |
| Bloque que modifica datos sin `COMMIT` | Cambios pendientes que se pierden o se confirman al salir, según cómo termine la sesión | `COMMIT`/`ROLLBACK` explícitos |
| DDL dinámico dentro del bloque | `COMMIT` implícito de todo lo pendiente | Separar DDL y DML; diseñar los pasos sabiendo que el DDL no se revierte |
| Script de SQL\*Plus sin `WHENEVER SQLERROR` | Continúa tras un error y ejecuta pasos sobre un estado inconsistente | `WHENEVER SQLERROR EXIT FAILURE ROLLBACK` |
| `WHEN OTHERS THEN NULL` | Errores silenciados | Capturar errores concretos con `PRAGMA EXCEPTION_INIT`; relanzar el resto |
| Variables de sustitución con valores de usuarios | Inyección de código; *hard parses* | Variables de enlace |
| Bloques con literales enviados por aplicaciones | Presión en la shared pool, `ORA-04031` | Variables de enlace o procedimientos almacenados |
| `DBMS_OUTPUT` para seguir el progreso | Los mensajes llegan al final; memoria del búfer | `DBMS_APPLICATION_INFO`, `V$SESSION_LONGOPS` |
| Código probado en un bloque con rol `DBA` convertido en procedimiento | `ORA-00942` / `ORA-01031` al compilar | Privilegios directos al propietario o `AUTHID CURRENT_USER` |
| Bloques anónimos largos y repetidos | Sin dependencias registradas, difíciles de mantener | Convertirlos en procedimientos o paquetes |
| `SQL%ROWCOUNT` consultado tarde | Refleja otra sentencia | Leerlo inmediatamente después de la sentencia que interesa |
| Subprogramas locales usados dentro de SQL | No permitido | Funciones almacenadas o funciones en la cláusula `WITH` |
| Scripts que dependen de `IF NOT EXISTS` | No existe antes de 23ai | Comprobar el diccionario o capturar el error en versiones anteriores |

---

## 9. Resumen conceptual

- El **bloque** es la unidad estructural de PL/SQL: sección **declarativa** (opcional), **ejecutable** (obligatoria, con al menos una sentencia) y de **excepciones** (opcional).
- Un **bloque anónimo** no tiene nombre ni se almacena como objeto: se envía, se compila (o se reutiliza desde la shared pool si el texto es idéntico) y se ejecuta.
- Las declaraciones siguen un orden (tipos, variables, excepciones, cursores, subprogramas locales al final); los bloques **anidados** delimitan el alcance de las variables y el manejo de errores; las **etiquetas** permiten calificar identificadores ocultos y controlar bucles anidados.
- Los **subprogramas locales** estructuran scripts sin crear objetos, pero no pueden usarse desde SQL.
- Los bloques anónimos reciben y devuelven datos con **variables de enlace** (`:v`), que mantienen el texto constante y evitan la inyección; las **variables de sustitución** de SQL\*Plus (`&v`) reemplazan texto en el cliente.
- En SQL\*Plus y SQLcl, la **`/`** ejecuta el bloque, `SET SERVEROUTPUT ON` muestra `DBMS_OUTPUT` (al terminar la llamada), y `WHENEVER SQLERROR EXIT` detiene los scripts ante errores.
- Un bloque anónimo **no** controla transacciones salvo que lo haga explícitamente; puede hacer `COMMIT` en cualquier punto. Ante una excepción **no capturada**, Oracle revierte solo los cambios del bloque; si se **captura**, no revierte nada automáticamente.
- Un bloque anónimo se ejecuta con los privilegios del usuario **incluidos sus roles**; los procedimientos con derechos del propietario, **sin roles**.
- Para el DBA, es la herramienta principal de administración y despliegue: scripts **idempotentes**, errores esperados capturados con nombre, transacciones explícitas, variables de enlace y registro de la ejecución.

---

## Referencias y documentación oficial

- [Oracle Database 19c — PL/SQL Language Reference: Blocks](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/block.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Language Fundamentals (alcance, visibilidad, etiquetas)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-language-fundamentals.html)
- [Oracle Database 19c — PL/SQL Language Reference: Nested, Package, and Standalone Subprograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-subprograms.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Error Handling (`PRAGMA EXCEPTION_INIT`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-error-handling.html)
- [Oracle Database 19c — SQL*Plus User's Guide and Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/index.html)
- [Oracle Database 19c — SQL*Plus: WHENEVER SQLERROR](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/WHENEVER-SQLERROR.html)
- [Oracle Database 19c — SQL*Plus: Using Substitution Variables](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/using-substitution-variables-sqlplus.html)
- [Oracle Database 19c — SQL*Plus: VARIABLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqpug/VARIABLE.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_OUTPUT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_OUTPUT.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_SCHEDULER`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SCHEDULER.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_ASSERT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_ASSERT.html)
- [Oracle SQLcl — User's Guide](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/)
- [Oracle Database 23ai — SQL Language Reference: `IF [NOT] EXISTS`](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)

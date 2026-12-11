# Procedures y Functions en Oracle

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian los **subprogramas almacenados** de Oracle: **procedimientos** y **funciones** independientes (*standalone*). Se analiza su definición, el **paso de parámetros** (modos `IN`, `OUT`, `IN OUT`, valores por defecto, notación con nombre, `NOCOPY`), las reglas para usar funciones **desde SQL** (pureza, `DETERMINISTIC`, `PARALLEL_ENABLE`, `PRAGMA UDF`, caché de resultados, funciones de tabla *pipelined*, macros SQL), el **modelo de privilegios** (`AUTHID DEFINER` y `CURRENT_USER`, roles, `INHERIT PRIVILEGES`, control de acceso basado en código, `ACCESSIBLE BY`) y las **transacciones autónomas**. Los fundamentos de PL/SQL (motores, compilación, dependencias, tipos, cursores, operaciones masivas) se vieron en [S8D1](S8D1_PLSQL_ORACLE.md); la estructura de bloques en [S8D2](S8D2_BLOQUES_ANONIMOS.md). Los **paquetes**, que es donde se recomienda ubicar los subprogramas en sistemas reales, se estudian en [S8D4](S8D4_PACKAGES.md); triggers y excepciones en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md). Las funciones y procedimientos de PostgreSQL se estudiaron en [S7D1](S7D1_FUNCIONES_POSTGRESQL.md) y [S7D3](S7D3_PROCEDIMIENTOS.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Un **subprograma** es un bloque PL/SQL **con nombre** que puede recibir parámetros e invocarse repetidamente. Oracle distingue dos tipos:

- Un **procedimiento** (*procedure*) realiza una **acción**: registrar un pedido, cerrar un periodo contable, recalcular saldos. No devuelve un valor como resultado de una expresión, aunque puede devolver datos mediante parámetros de salida.
- Una **función** (*function*) **calcula y devuelve un valor** mediante `RETURN`. Puede usarse en expresiones PL/SQL y, si cumple ciertas reglas, **dentro de sentencias SQL**.

Cuando se crean con `CREATE PROCEDURE` o `CREATE FUNCTION`, son **subprogramas independientes** (*standalone*), objetos del esquema con su propio nombre, privilegios, dependencias y estado de validez. También pueden declararse **dentro de un paquete** (la opción recomendada en la mayoría de los casos, [S8D4](S8D4_PACKAGES.md)) o como **subprogramas locales** dentro de otro bloque ([S8D2](S8D2_BLOQUES_ANONIMOS.md), sección 2.5).

Los subprogramas almacenados son la base de la programación en el servidor con Oracle:

| Beneficio | Detalle |
| --- | --- |
| **Encapsulación** | La lógica de negocio queda en un solo lugar, junto a los datos |
| **Rendimiento** | Varias sentencias se ejecutan en el servidor con una sola llamada desde la aplicación; el SQL estático usa variables de enlace y cursores compartidos |
| **Seguridad** | Las aplicaciones pueden recibir `EXECUTE` sobre los subprogramas **sin** privilegios sobre las tablas (modelo de derechos del propietario) |
| **Integridad** | Las reglas que no pueden expresarse con restricciones se aplican siempre que se use el subprograma |
| **Mantenimiento** | Dependencias registradas, validación al compilar, estado `VALID`/`INVALID` |

Para un DBA, los subprogramas son importantes porque:

- El **modelo de privilegios** de Oracle (derechos del propietario por defecto, roles desactivados en ese modelo) es diferente del de PostgreSQL y es una fuente constante de errores y de vulnerabilidades si se diseña mal.
- Las **funciones llamadas desde SQL** son una causa frecuente de lentitud (cambios de contexto por fila) y tienen reglas específicas (pureza, determinismo, paralelismo).
- Las **transacciones autónomas** resuelven problemas de registro y auditoría, pero mal usadas producen inconsistencias y bloqueos mutuos.
- El DBA gestiona su despliegue, su validez, sus privilegios y su rendimiento.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis

```sql
CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE] PROCEDURE [esquema.]nombre
    [( parametro [IN | OUT | IN OUT] [NOCOPY] tipo [DEFAULT valor], ... )]
    [AUTHID {DEFINER | CURRENT_USER}]
    [ACCESSIBLE BY (unidad, ...)]
{IS | AS}
    declaraciones locales
BEGIN
    sentencias
[EXCEPTION
    manejadores]
END [nombre];
/

CREATE [OR REPLACE] FUNCTION [esquema.]nombre
    [( parametros )]
    RETURN tipo
    [AUTHID ...] [ACCESSIBLE BY ...]
    [DETERMINISTIC] [PARALLEL_ENABLE] [RESULT_CACHE] [PIPELINED] [SQL_MACRO]
{IS | AS}
    [PRAGMA UDF;]
    declaraciones locales
BEGIN
    sentencias
    RETURN expresion;
[EXCEPTION
    manejadores]
END [nombre];
/
```

| Elemento | Significado |
| --- | --- |
| `OR REPLACE` | Sustituye la definición conservando los privilegios concedidos sobre el objeto |
| `EDITIONABLE` / `NONEDITIONABLE` | Si el objeto puede tener versiones distintas por **edición** (redefinición basada en ediciones) |
| `IS` / `AS` | Equivalentes; separan la cabecera de la sección declarativa (no se usa `DECLARE`) |
| `AUTHID` | Modelo de derechos: del propietario (por defecto) o del invocador (sección 3.1) |
| `ACCESSIBLE BY` | Lista blanca de unidades que pueden llamar al subprograma (12c+) |
| `RETURN tipo` | Obligatorio en funciones: tipo del valor devuelto |
| Atributos de función | `DETERMINISTIC`, `PARALLEL_ENABLE`, `RESULT_CACHE`, `PIPELINED`, `SQL_MACRO` (sección 4) |

### 2.2. Procedimientos frente a funciones

| Aspecto | Procedimiento | Función |
| --- | --- | --- |
| Propósito | Realizar una acción | Calcular un valor |
| Valor de retorno | No (puede usar `OUT`) | Sí, obligatorio con `RETURN` |
| Invocación en PL/SQL | Como sentencia: `nombre(args);` | Dentro de una expresión: `v := nombre(args);` |
| Invocación desde el cliente | `EXEC nombre(args)`, `CALL nombre(args)`, bloque anónimo | `SELECT nombre(args) FROM dual`, `CALL nombre(args) INTO :v`, bloque anónimo |
| **Uso dentro de SQL** | **No** | **Sí**, si cumple las reglas de pureza (sección 4.1) |
| Control de transacciones (`COMMIT`) | Permitido | Permitido en PL/SQL; **no** si se llama desde una consulta SQL (salvo transacción autónoma) |
| Parámetros `OUT` | Uso normal | Admitidos, pero desaconsejados (y no utilizables si se llama desde SQL) |

Diferencias importantes con PostgreSQL ([S7D3](S7D3_PROCEDIMIENTOS.md), sección 2.2): en Oracle, **tanto procedimientos como funciones** pueden ejecutar `COMMIT` cuando se llaman desde PL/SQL, y los procedimientos existen desde siempre.

### 2.3. Parámetros

#### Modos

| Modo | Dentro del subprograma | Argumento que se pasa | Mecanismo por defecto |
| --- | --- | --- | --- |
| **`IN`** (por defecto) | De solo lectura (no se puede asignar) | Cualquier expresión | **Por referencia** |
| **`OUT`** | Empieza en NULL (salvo tipos con `NOT NULL`); se asigna dentro | Una **variable** | **Por valor** (copia al terminar) |
| **`IN OUT`** | Se lee y se modifica | Una **variable** inicializada | **Por valor** (copia al entrar y al salir) |

Reglas de los tipos de los parámetros:

- Los parámetros **no admiten restricciones de tamaño ni de precisión**: se declara `VARCHAR2`, no `VARCHAR2(50)`; `NUMBER`, no `NUMBER(10,2)`. La restricción la impone el argumento real (para `OUT` e `IN OUT`, la variable del llamante).
- Se puede usar **`%TYPE`** y **`%ROWTYPE`** (`p_cliente_id cliente.cliente_id%TYPE`), lo que documenta la relación con la columna y crea una dependencia.
- Los parámetros pueden ser de cualquier tipo PL/SQL: registros, colecciones, `REF CURSOR`, tipos de objeto.

#### Copia de `OUT` e `IN OUT` y la sugerencia `NOCOPY`

Por defecto, los parámetros `OUT` e `IN OUT` se pasan **por valor**: el subprograma trabaja sobre una copia, y los valores se copian al argumento real **solo si el subprograma termina con éxito**. Si termina con una excepción no capturada, el argumento conserva su valor anterior.

Para parámetros grandes (colecciones de miles de elementos, registros con LOB), la copia es costosa. La sugerencia **`NOCOPY`** pide al compilador pasarlos **por referencia**:

- Ventaja: se evita la copia (mejora notable con colecciones grandes).
- Riesgo: si el subprograma falla a mitad, el argumento del llamante puede quedar **parcialmente modificado**.
- Es una **sugerencia**: el compilador puede ignorarla en ciertos casos (por ejemplo, si hace falta una conversión de tipos).

#### Valores por defecto y notación de llamada

```sql
CREATE OR REPLACE PROCEDURE registrar_evento (
    p_tipo     IN VARCHAR2,
    p_detalle  IN VARCHAR2 DEFAULT NULL,
    p_nivel    IN PLS_INTEGER DEFAULT 1
) IS ...

registrar_evento('LOGIN');                                   -- posicional, con valores por defecto
registrar_evento('LOGIN', p_nivel => 3);                      -- mixta
registrar_evento(p_nivel => 3, p_tipo => 'LOGIN');            -- con nombre, en cualquier orden
```

La **notación con nombre** (`=>`) hace el código más legible y robusto frente a cambios en el orden de los parámetros. Desde 11g también puede usarse al llamar a funciones **dentro de SQL**.

### 2.4. Sobrecarga: solo en paquetes

En Oracle, los subprogramas **independientes** no pueden **sobrecargarse**: no pueden existir dos procedimientos independientes con el mismo nombre en el mismo esquema, aunque tengan parámetros distintos (el nombre identifica al objeto). La **sobrecarga** (varios subprogramas con el mismo nombre y distintos parámetros) solo es posible **dentro de un paquete** o entre subprogramas locales ([S8D4](S8D4_PACKAGES.md)). Es una diferencia con PostgreSQL, donde las funciones independientes se sobrecargan libremente ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 4.1).

### 2.5. Formas de invocación

| Desde | Procedimiento | Función |
| --- | --- | --- |
| PL/SQL | `p(1, 'A');` | `v := f(1);` o en cualquier expresión |
| SQL\*Plus / SQLcl | `EXEC p(1, 'A')` | `EXEC :v := f(1)` o `SELECT f(1) FROM dual` |
| SQL estándar | `CALL p(1, 'A')` | `CALL f(1) INTO :v` |
| Sentencias SQL | No | `SELECT f(col) FROM t WHERE f(col) > 0` |
| Aplicación (JDBC, OCI, python-oracledb) | Llamada con parámetros enlazados (`{call p(?, ?)}`, `cursor.callproc`) | Llamada con retorno (`{? = call f(?)}`, `cursor.callfunc`) |
| Oracle Scheduler | Trabajo de tipo `STORED_PROCEDURE` | A través de un bloque |

---

## 3. Arquitectura y componentes

### 3.1. Modelo de privilegios: derechos del propietario y del invocador

Es el aspecto más importante de los subprogramas desde el punto de vista del DBA.

#### `AUTHID DEFINER` (derechos del propietario, por defecto)

- El subprograma se **compila y ejecuta** con los privilegios de su **propietario** (el esquema donde se creó).
- Los nombres no calificados (`pedido`) se resuelven en el **esquema del propietario**.
- **Los roles no se tienen en cuenta**: solo cuentan los privilegios concedidos **directamente** al propietario (o a `PUBLIC`).
- Quien llama solo necesita **`EXECUTE`** sobre el subprograma; no necesita privilegios sobre las tablas que usa.

Es el modelo de la **encapsulación**: el esquema propietario de las tablas (por ejemplo, `VENTAS`) crea procedimientos que las manipulan, y las cuentas de aplicación reciben solo `EXECUTE`. Las tablas quedan inaccesibles directamente; solo se pueden modificar a través de la lógica del procedimiento.

¿Por qué no cuentan los roles? Porque los roles pueden **activarse y desactivarse** en cada sesión (`SET ROLE`), y un subprograma compilado debe tener un conjunto de privilegios **estable** que no dependa de la sesión de quien lo llama. Oracle comprueba los privilegios del propietario al **compilar** y vuelve a necesitarlos al **ejecutar**; si se revoca un privilegio directo, el subprograma queda inválido.

#### `AUTHID CURRENT_USER` (derechos del invocador)

- El subprograma se ejecuta con los privilegios del **usuario que lo llama** (incluidos sus **roles activos**).
- Los nombres no calificados en el SQL se resuelven en tiempo de ejecución en el **esquema del invocador** (o según sus sinónimos).
- Útil para **utilidades genéricas** que deben actuar sobre los objetos de quien las usa (por ejemplo, una función de diagnóstico instalada una vez y usada por varios esquemas), y para evitar que un subprograma sea una vía de **escalada de privilegios**.

| Aspecto | `AUTHID DEFINER` | `AUTHID CURRENT_USER` |
| --- | --- | --- |
| Privilegios efectivos | Del propietario, sin roles | Del invocador, con roles |
| Resolución de nombres en SQL | Esquema del propietario | Esquema del invocador (en ejecución) |
| Privilegios que necesita quien llama | Solo `EXECUTE` | `EXECUTE` + privilegios sobre los objetos que usa el código |
| Riesgo principal | El subprograma permite hacer lo que el propietario puede hacer: si tiene SQL dinámico vulnerable o lógica permisiva, es una vía de escalada | Un usuario con más privilegios que ejecute código malicioso de otro le cede sus privilegios (sección 3.2) |
| Uso típico | API de la aplicación sobre su propio esquema | Utilidades compartidas, código que debe respetar los privilegios de cada usuario |

En PostgreSQL, el valor por defecto es el **opuesto** (`SECURITY INVOKER`; [S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.3).

### 3.2. Protecciones adicionales (12c+)

| Mecanismo | Función |
| --- | --- |
| **`INHERIT PRIVILEGES`** | Un subprograma con derechos del invocador creado por el usuario A, ejecutado por un usuario B con más privilegios, se ejecuta con los privilegios de B. Para que eso esté permitido, **B debe haber concedido `INHERIT PRIVILEGES` a A** (o A tener `INHERIT ANY PRIVILEGES`). Protege a los usuarios privilegiados frente a código de invocador malicioso. Por compatibilidad, al actualizar a 12c se concede a `PUBLIC` sobre los usuarios existentes; los DBA suelen revocarlo para las cuentas privilegiadas |
| **Control de acceso basado en código** (*Code-Based Access Control*, CBAC) | Se pueden **conceder roles a una unidad de programa** (`GRANT rol TO PROCEDURE esquema.p`). Así, un subprograma con derechos del invocador recibe privilegios adicionales solo mientras se ejecuta, y uno con derechos del propietario puede usar privilegios que le llegan por un rol |
| **`ACCESSIBLE BY (unidades)`** | Restringe qué unidades pueden llamar al subprograma (lista blanca). Útil para subprogramas auxiliares que solo deben usarse desde un paquete concreto |

### 3.3. Privilegios de sistema y de objeto relacionados

| Privilegio | Permite |
| --- | --- |
| `CREATE PROCEDURE` | Crear procedimientos, funciones y paquetes en el propio esquema |
| `CREATE ANY PROCEDURE`, `ALTER ANY PROCEDURE`, `DROP ANY PROCEDURE` | Lo mismo en cualquier esquema (privilegios muy potentes) |
| **`EXECUTE`** sobre un subprograma | Ejecutarlo; **no** se concede a `PUBLIC` por defecto (diferencia con PostgreSQL) |
| `EXECUTE ANY PROCEDURE` | Ejecutar cualquier subprograma de cualquier esquema (incluidos los de `SYS`, salvo protección del diccionario): **muy peligroso** |
| `DEBUG` sobre un subprograma / `DEBUG CONNECT SESSION` | Depurarlo |

Los privilegios `ANY` deben concederse con extremo cuidado: `CREATE ANY PROCEDURE` combinado con `EXECUTE ANY PROCEDURE` permite, en la práctica, ejecutar código con los privilegios de cualquier usuario.

### 3.4. Información en el diccionario

| Vista | Contenido |
| --- | --- |
| `DBA_OBJECTS` | Objeto, tipo (`PROCEDURE`, `FUNCTION`), estado, fechas, `EDITIONABLE` |
| `DBA_SOURCE` | Código fuente |
| **`DBA_PROCEDURES`** | Atributos: `AUTHID`, `DETERMINISTIC`, `PARALLEL`, `PIPELINED`, `AGGREGATE`, `RESULT_CACHE`, `POLYMORPHIC`... |
| **`DBA_ARGUMENTS`** | Parámetros: nombre, posición, modo, tipo, valor por defecto |
| `DBA_DEPENDENCIES` | Dependencias |
| `DBA_ERRORS` | Errores de compilación |
| `DBA_TAB_PRIVS` | Concesiones de `EXECUTE` |
| `DBA_CODE_ROLE_PRIVS` | Roles concedidos a unidades de programa (CBAC) |

### 3.5. Transacciones autónomas

Una **transacción autónoma** es una transacción **independiente** iniciada desde otra transacción (la principal). Se declara con **`PRAGMA AUTONOMOUS_TRANSACTION`** en la sección declarativa de un subprograma, un bloque anónimo de nivel superior o un trigger:

```sql
CREATE OR REPLACE PROCEDURE log_error (p_modulo VARCHAR2, p_mensaje VARCHAR2) IS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    INSERT INTO log_aplicacion (momento, modulo, mensaje, usuario)
    VALUES (SYSTIMESTAMP, p_modulo, p_mensaje, SYS_CONTEXT('USERENV', 'SESSION_USER'));
    COMMIT;                -- obligatorio antes de salir
END;
/
```

Funcionamiento:

1. Al llamar al subprograma, la transacción principal se **suspende**.
2. El subprograma trabaja en una **transacción nueva**, con su propia instantánea: **no ve** los cambios no confirmados de la transacción principal.
3. El subprograma debe terminar su transacción con `COMMIT` o `ROLLBACK`; si intenta salir con cambios pendientes, se produce **`ORA-06519: active autonomous transaction detected and rolled back`**.
4. Al volver, la transacción principal **continúa**; lo que la autónoma confirmó **permanece aunque la principal haga `ROLLBACK`**.

Usos legítimos:

- **Registro de errores y auditoría** que debe conservarse aunque la operación principal falle ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 4.4, explica que PostgreSQL no tiene este mecanismo).
- **Contadores o secuencias** propias que no deben revertirse.
- Llamar desde SQL a una función que necesita escribir (con mucha cautela).

Riesgos:

- **Bloqueo mutuo con la transacción principal:** si la principal ha bloqueado una fila y la autónoma intenta modificarla, la autónoma espera a la principal, que está suspendida esperando a la autónoma: Oracle lo detecta como un **deadlock** (`ORA-00060`).
- **Inconsistencia:** datos confirmados por la autónoma que se refieren a una operación que finalmente se revirtió (por ejemplo, un registro de "pedido creado" para un pedido que no existe).
- **Uso para "esquivar" restricciones** (por ejemplo, hacer `COMMIT` dentro de un trigger o escribir desde una función en una consulta): suele ser un síntoma de un diseño equivocado.

---

## 4. Funcionamiento interno

### 4.1. Funciones llamadas desde SQL: reglas de pureza

Una función puede usarse en una sentencia SQL (`SELECT`, `WHERE`, `ORDER BY`, `VALUES`, `SET`) si:

- Es una función **almacenada** (independiente o de paquete), no local.
- Sus parámetros son de modo **`IN`** y de **tipos SQL** (no tipos exclusivos de PL/SQL como `BOOLEAN` antes de 23ai, ni registros PL/SQL).
- Su tipo de retorno es un **tipo SQL**.

Además, debe respetar restricciones sobre lo que hace (**pureza**), comprobadas en tiempo de ejecución:

| Contexto de la llamada | Restricción | Error si se incumple |
| --- | --- | --- |
| Desde un `SELECT` | No puede modificar la base de datos (`INSERT`/`UPDATE`/`DELETE`) | `ORA-14551: cannot perform a DML operation inside a query` |
| Desde cualquier sentencia SQL | No puede ejecutar `COMMIT`, `ROLLBACK` ni DDL | `ORA-14552: cannot perform a DDL, commit or rollback inside a query or DML` |
| Desde un `INSERT`/`UPDATE`/`DELETE` sobre una tabla | No puede consultar ni modificar esa misma tabla | `ORA-04091: table is mutating` |
| Desde consultas paralelas o remotas | No puede leer ni escribir variables de paquete | Restricciones de paralelismo |

Las transacciones autónomas permiten saltar las dos primeras restricciones, con los riesgos de la sección 3.5. La directiva histórica `PRAGMA RESTRICT_REFERENCES` (para declarar la pureza) está obsoleta: Oracle comprueba estas reglas en ejecución.

### 4.2. El costo de las funciones en SQL

Una función PL/SQL llamada en una consulta se ejecuta, en principio, **una vez por cada fila** procesada, con un **cambio de contexto** SQL → PL/SQL en cada llamada ([S8D1](S8D1_PLSQL_ORACLE.md), sección 3.1). En una consulta sobre diez millones de filas, son diez millones de cambios de contexto y de ejecuciones de la función (incluido cualquier SQL que contenga, que se ejecutará diez millones de veces: es el problema del "SQL dentro de funciones llamadas desde SQL").

Técnicas para reducir el costo:

| Técnica | Cómo funciona | Cuándo usarla |
| --- | --- | --- |
| **Reescribir en SQL** | Expresiones, `CASE`, joins en lugar de llamar a la función | Siempre que la lógica sea expresable en SQL |
| **`PRAGMA UDF`** (12c+) | Compila la función optimizada para ser llamada desde SQL, reduciendo el costo del cambio de contexto | Funciones llamadas principalmente desde SQL |
| **Función en la cláusula `WITH`** (12c+) | La función se define dentro de la consulta ([S5D4](S5D4_CTE.md), sección 5.2), con un efecto similar a `UDF` | Lógica específica de una consulta |
| **`DETERMINISTIC`** | Indica que el resultado solo depende de los argumentos; Oracle puede reutilizar resultados para argumentos repetidos **dentro de una misma recuperación** (*fetch*) de filas | Funciones realmente deterministas |
| **Caché de subconsultas escalares** | Envolver la llamada en una subconsulta escalar, `(SELECT f(col) FROM dual)`, activa la caché de subconsultas ([S5D2](S5D2_SUBCONSULTAS.md), sección 4.3) | Pocos valores distintos de entrada |
| **`RESULT_CACHE`** | Guarda los resultados en una caché compartida entre sesiones (sección 4.4) | Funciones costosas sobre datos que cambian poco |
| **Transpilador SQL** (23ai) | Convierte automáticamente funciones simples en expresiones SQL | Funciones con lógica traducible a SQL |
| **Macros SQL** (`SQL_MACRO`, 19c+/21c) | La función devuelve **texto SQL** que se integra en la consulta al analizarla, sin ejecutar PL/SQL por fila (sección 4.6) | Reutilizar lógica de consultas sin costo por fila |

### 4.3. `DETERMINISTIC` y `PARALLEL_ENABLE`

- **`DETERMINISTIC`** declara que la función devuelve **siempre el mismo resultado para los mismos argumentos** y no tiene efectos secundarios. Es **obligatoria** para usar la función en **índices basados en funciones**, **columnas virtuales** y algunas vistas materializadas con refresco incremental o reescritura. Oracle **confía** en la declaración: marcar como determinista una función que lee tablas o depende de `SYSDATE` o del idioma de la sesión produce resultados incorrectos e índices inconsistentes, igual que en PostgreSQL con `IMMUTABLE` ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 2.6).
- **`PARALLEL_ENABLE`** declara que la función puede ejecutarse de forma segura en **procesos paralelos** (no depende del estado de sesión ni de variables de paquete que se modifiquen). Sin ella, una consulta paralela que la usa puede verse forzada a ejecutar esa parte en serie.

### 4.4. Caché de resultados de funciones

Con la cláusula **`RESULT_CACHE`**, Oracle guarda los resultados de la función en la **caché de resultados** (*server result cache*), un área de la **shared pool** compartida por todas las sesiones de la instancia:

1. En cada llamada, Oracle busca en la caché una entrada con los mismos argumentos.
2. Si la encuentra (y es válida), devuelve el resultado sin ejecutar la función.
3. Si no, ejecuta la función y guarda el resultado.
4. Desde 11g R2, Oracle **detecta automáticamente** las tablas que la función consulta; cuando se **confirma** un cambio en alguna de ellas, invalida las entradas afectadas. (La antigua cláusula `RELIES_ON` está obsoleta.)

Parámetros y vistas: `RESULT_CACHE_MAX_SIZE`, `RESULT_CACHE_MAX_RESULT`, `RESULT_CACHE_MODE`; `V$RESULT_CACHE_STATISTICS`, `V$RESULT_CACHE_OBJECTS`; paquete `DBMS_RESULT_CACHE` para vaciarla o consultar su estado.

Es útil para funciones costosas, con **pocos valores de entrada distintos** y sobre **datos que cambian poco** (tablas de parámetros, conversiones de moneda del día, permisos). Mal usada (funciones con millones de argumentos distintos, o sobre tablas que cambian constantemente), genera **contención** en la caché (esperas de `Result Cache: RC Latch`) y empeora el rendimiento.

### 4.5. Funciones de tabla y funciones *pipelined*

Una **función de tabla** (*table function*) devuelve una **colección** (tabla anidada o VARRAY de un tipo de esquema) que puede consultarse en el `FROM` como si fuera una tabla:

```sql
SELECT * FROM TABLE(mi_funcion(:parametro));   -- en 12c+ puede omitirse TABLE()
```

Una función normal construye la colección **completa** en memoria antes de devolverla. Una función **`PIPELINED`** devuelve las filas **a medida que las produce**, con **`PIPE ROW(fila)`**:

| Aspecto | Función de tabla normal | Función `PIPELINED` |
| --- | --- | --- |
| Memoria | La colección completa en la PGA | Solo las filas en curso |
| Primera fila disponible | Al terminar la función | Inmediatamente |
| Consumo por el llamante | Al final | En flujo (*streaming*), con posibilidad de detenerse antes (por ejemplo, con `FETCH FIRST`) |
| Paralelismo | Limitado | Admite `PARALLEL_ENABLE (PARTITION cursor BY ...)` para procesar en paralelo un cursor de entrada |

Las funciones *pipelined* son una herramienta clásica en procesos de transformación de datos (ETL dentro de la base): reciben un cursor de entrada, transforman cada fila en PL/SQL y devuelven filas que un `INSERT ... SELECT` consume directamente. Oracle 18c añadió además las **funciones de tabla polimórficas** (*polymorphic table functions*), cuya estructura de salida se determina según la entrada.

### 4.6. Macros SQL

Una **macro SQL** (`SQL_MACRO`) es una función que, en lugar de calcular un valor por fila, devuelve un **fragmento de texto SQL** que Oracle **inserta en la consulta al analizarla**:

- **Macros de tabla** (`SQL_MACRO(TABLE)`, desde 19c en sus actualizaciones recientes): devuelven una consulta que se usa en el `FROM`, como una vista con parámetros.
- **Macros escalares** (`SQL_MACRO(SCALAR)`, desde 21c y algunas actualizaciones de 19c): devuelven una expresión que se usa en el `SELECT` o el `WHERE`.

Como el resultado es SQL integrado en la consulta, el optimizador lo trata como si se hubiera escrito directamente: **no hay cambios de contexto** por fila y se pueden usar índices. Es el equivalente conceptual de la integración en línea de funciones SQL en PostgreSQL ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 4.3).

### 4.7. Compilación, recompilación y dependencias

Los subprogramas independientes siguen el ciclo de compilación y validez descrito en [S8D1](S8D1_PLSQL_ORACLE.md), secciones 3.2 y 3.4:

- `CREATE OR REPLACE` recompila e **invalida** a los objetos que dependen del subprograma si su **interfaz** (cabecera) cambió; con subprogramas independientes, cualquier recompilación puede provocar la invalidación de quienes los llaman, que deben recompilarse a su vez. Los **paquetes** resuelven este problema separando la especificación del cuerpo ([S8D4](S8D4_PACKAGES.md)).
- `ALTER PROCEDURE nombre COMPILE [REUSE SETTINGS]` recompila manualmente.
- Un subprograma **en ejecución** por otras sesiones no puede reemplazarse: el `CREATE OR REPLACE` espera (eventos de *library cache pin*) o falla por tiempo de espera.

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de la interfaz de un subprograma

| Recomendación | Motivo |
| --- | --- |
| Parámetros con **prefijo** (`p_`) y tipos anclados (`%TYPE`) | Evitar confusión con columnas en el SQL interno; documentar la relación con los datos |
| **Funciones sin efectos secundarios** y sin parámetros `OUT` | Poder usarlas en SQL y razonar sobre ellas; las acciones van en procedimientos |
| **Notación con nombre** en las llamadas | Legibilidad y robustez ante cambios |
| Valores por defecto al **final** de la lista de parámetros | Permitir llamadas posicionales cortas |
| No hacer `COMMIT` dentro de subprogramas reutilizables, salvo que su contrato lo indique | Que quien llama controle la transacción; poder combinar varias operaciones atómicamente |
| Agrupar en **paquetes** | Sobrecarga, encapsulación, menos invalidaciones ([S8D4](S8D4_PACKAGES.md)) |
| Validar los parámetros al principio y lanzar errores claros | Fallar pronto, con información útil ([S8D5](S8D5_TRIGGERS_EXCEPCIONES.md)) |

La regla sobre `COMMIT` merece énfasis: un procedimiento `registrar_pedido` que confirma internamente no puede combinarse con otras operaciones en una transacción atómica (si la siguiente falla, el pedido ya quedó confirmado). Lo habitual es que confirme **quien inicia la transacción** (la aplicación o un procedimiento de nivel superior que orquesta el proceso).

### 5.2. Subprogramas como API de la base de datos

Un patrón de arquitectura frecuente en entornos Oracle (a veces llamado *thick database* o *SmartDB*) consiste en que las aplicaciones **no accedan a las tablas**, sino solo a una **API de paquetes y procedimientos**:

- El esquema propietario de los datos contiene las tablas y la API (con `AUTHID DEFINER`).
- La cuenta de la aplicación recibe solo `EXECUTE` sobre la API (y, a veces, `SELECT` sobre vistas).
- Toda modificación pasa por la lógica de la API, que valida, audita y garantiza la integridad.

Ventajas: seguridad (la aplicación no puede ejecutar SQL arbitrario sobre las tablas), coherencia de las reglas y rendimiento (procesamiento en el servidor). Inconvenientes: más código en la base de datos, mayor dependencia del motor y de las habilidades de PL/SQL del equipo.

### 5.3. Transacciones autónomas: buenas prácticas

- Usarlas **solo** para lo que debe sobrevivir a la transacción principal: registros de errores, auditoría, trazas.
- Mantenerlas **cortas** y **sin acceso** a las filas que la transacción principal pueda tener bloqueadas.
- **Terminar siempre** con `COMMIT` o `ROLLBACK`, incluso en sus manejadores de excepciones.
- No usarlas para hacer `COMMIT` dentro de triggers o para escribir desde funciones en consultas, salvo casos muy justificados y documentados.

### 5.4. Derechos del propietario y SQL dinámico: el riesgo de escalada

Un procedimiento con `AUTHID DEFINER` propiedad de un usuario privilegiado, con `EXECUTE` concedido a otros y **SQL dinámico construido con parámetros**, es una de las vulnerabilidades más graves posibles:

```sql
-- VULNERABLE: cualquiera con EXECUTE puede ejecutar SQL arbitrario con los privilegios del propietario
CREATE OR REPLACE PROCEDURE admin.borrar_tabla_temporal (p_nombre VARCHAR2) IS
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE ' || p_nombre;
END;
/
-- Nada impide pasar el nombre de cualquier tabla a la que el propietario tenga acceso
-- (por ejemplo, 'ventas.pedido'), ni añadir cláusulas al texto de la sentencia
```

Las protecciones son: validar los identificadores con `DBMS_ASSERT` y con listas blancas (por ejemplo, comprobar que la tabla existe en el esquema permitido y sigue un patrón de nombre), usar variables de enlace para los valores, conceder `EXECUTE` solo a quien lo necesita, y preferir `AUTHID CURRENT_USER` cuando el subprograma no necesita privilegios del propietario.

### 5.5. Procedimientos y funciones en Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Derechos por defecto | **Propietario** (`AUTHID DEFINER`) | **Invocador** (`SECURITY INVOKER`) |
| Roles en código con derechos del propietario | **No cuentan** | Cuentan (los privilegios del propietario incluyen sus roles heredados) |
| `EXECUTE` por defecto | Solo el propietario | `PUBLIC` |
| Sobrecarga de subprogramas independientes | **No** (solo en paquetes) | **Sí** |
| `COMMIT` en funciones | Sí, si no se llaman desde SQL | No (solo procedimientos) |
| `COMMIT` en procedimientos | Siempre que no se llamen desde SQL o triggers | Solo en contexto no atómico ([S7D3](S7D3_PROCEDIMIENTOS.md)) |
| Transacciones autónomas | `PRAGMA AUTONOMOUS_TRANSACTION` | No |
| Atributo equivalente a inmutabilidad | `DETERMINISTIC` | `IMMUTABLE` (y `STABLE`) |
| Caché de resultados compartida | `RESULT_CACHE` | No (salvo extensiones) |
| Funciones que devuelven filas en flujo | `PIPELINED` | `RETURNS SETOF` (acumula en tuplestore) |
| Integración de la función en la consulta | Macros SQL (19c+/21c), transpilador (23ai) | Integración en línea de funciones SQL |
| Parámetros `OUT` | Copia al terminar con éxito; `NOCOPY` | Devueltos como fila de resultado |

---

## 6. Ejemplos ilustrativos

### 6.1. Procedimiento con parámetros de entrada y salida

```sql
CREATE OR REPLACE PROCEDURE ventas.registrar_pedido (
    p_cliente_id  IN  ventas.cliente.cliente_id%TYPE,
    p_total       IN  ventas.pedido.total%TYPE,
    p_canal       IN  VARCHAR2 DEFAULT 'WEB',
    p_pedido_id   OUT ventas.pedido.pedido_id%TYPE
)
AUTHID DEFINER
IS
    v_estado ventas.cliente.estado%TYPE;
BEGIN
    SELECT estado INTO v_estado
    FROM   ventas.cliente
    WHERE  cliente_id = p_cliente_id
    FOR UPDATE;                                   -- bloquea al cliente durante la transacción

    IF v_estado = 'BLOQUEADO' THEN
        RAISE_APPLICATION_ERROR(-20010, 'Cliente ' || p_cliente_id || ' bloqueado');
    END IF;

    INSERT INTO ventas.pedido (cliente_id, total, canal, estado, fecha)
    VALUES (p_cliente_id, p_total, p_canal, 'NUEVO', SYSDATE)
    RETURNING pedido_id INTO p_pedido_id;
    -- Sin COMMIT: la transacción la controla quien llama
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RAISE_APPLICATION_ERROR(-20011, 'Cliente inexistente: ' || p_cliente_id);
END registrar_pedido;
/

GRANT EXECUTE ON ventas.registrar_pedido TO app_ventas;
```

```sql
-- Llamada desde SQL*Plus
VARIABLE v_id NUMBER
EXEC ventas.registrar_pedido(p_cliente_id => 4711, p_total => 250, p_pedido_id => :v_id)
PRINT v_id
COMMIT;
```

Qué ilustra:

- Parámetros anclados con `%TYPE`, valor por defecto, parámetro `OUT`.
- `AUTHID DEFINER` (explícito, aunque sea el valor por defecto): la cuenta `app_ventas` solo necesita `EXECUTE`, no privilegios sobre las tablas.
- El procedimiento **no confirma**: quien lo llama decide.
- Los errores de negocio se lanzan con `RAISE_APPLICATION_ERROR` (códigos −20000 a −20999), que se estudia en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md).

### 6.2. Función determinista para un índice basado en funciones

```sql
CREATE OR REPLACE FUNCTION ventas.normalizar_documento (p_doc VARCHAR2)
RETURN VARCHAR2
DETERMINISTIC
PARALLEL_ENABLE
IS
    PRAGMA UDF;
BEGIN
    RETURN UPPER(REGEXP_REPLACE(p_doc, '[^0-9A-Za-z]', ''));
END;
/

CREATE INDEX ventas.ix_cliente_doc_norm
    ON ventas.cliente (ventas.normalizar_documento(documento));

SELECT * FROM ventas.cliente
WHERE  ventas.normalizar_documento(documento) = ventas.normalizar_documento(:doc);
```

- `DETERMINISTIC` es **obligatoria** para el índice basado en funciones; la función solo depende de su argumento.
- `PRAGMA UDF` reduce el costo de llamarla desde SQL (por ejemplo, al crear el índice sobre millones de filas o al evaluar otras consultas).
- Si la lógica de la función cambia, Oracle **no** recalcula el índice: hay que reconstruirlo (o el índice queda deshabilitado/inválido según el caso).

### 6.3. Función con caché de resultados

```sql
CREATE OR REPLACE FUNCTION ventas.tasa_cambio (p_moneda VARCHAR2, p_fecha DATE)
RETURN NUMBER
RESULT_CACHE
IS
    v_tasa NUMBER;
BEGIN
    SELECT tasa INTO v_tasa
    FROM   ventas.tipo_cambio
    WHERE  moneda = p_moneda AND fecha = TRUNC(p_fecha);
    RETURN v_tasa;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RETURN NULL;
END;
/

SELECT pedido_id, total * ventas.tasa_cambio(moneda, fecha) AS total_local
FROM   ventas.pedido
WHERE  fecha >= DATE '2026-12-01';
```

Aunque la consulta procese millones de pedidos, hay pocas combinaciones distintas de moneda y fecha: la mayoría de las llamadas se resuelven desde la caché de resultados, compartida entre sesiones. Cuando se confirma una nueva tasa en `tipo_cambio`, Oracle invalida las entradas de la caché que dependen de esa tabla. Aun así, una reescritura con un **join** a `tipo_cambio` evitaría los cambios de contexto por completo y sería la primera opción a considerar.

### 6.4. Comparar la llamada directa con la caché de subconsultas escalares

```sql
-- Una llamada por fila (salvo optimizaciones de DETERMINISTIC dentro de cada fetch)
SELECT p.pedido_id, ventas.nombre_region(p.region_id) FROM ventas.pedido p;

-- Caché de subconsultas: una llamada por valor distinto de region_id (aproximadamente)
SELECT p.pedido_id, (SELECT ventas.nombre_region(p.region_id) FROM dual) FROM ventas.pedido p;

-- Mejor aún: un join, sin llamadas a PL/SQL
SELECT p.pedido_id, r.nombre FROM ventas.pedido p JOIN ventas.region r ON r.region_id = p.region_id;
```

Con 20 regiones y diez millones de pedidos, la primera forma puede ejecutar la función diez millones de veces; la segunda, unas pocas decenas (dependiendo de la caché de subconsultas); la tercera, ninguna.

### 6.5. Transacción autónoma para registrar errores

```sql
CREATE OR REPLACE PROCEDURE util.log_error (
    p_modulo  VARCHAR2,
    p_codigo  NUMBER,
    p_mensaje VARCHAR2,
    p_pila    VARCHAR2 DEFAULT NULL
) IS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    INSERT INTO util.error_log (momento, modulo, codigo, mensaje, pila, usuario, sesion)
    VALUES (SYSTIMESTAMP, p_modulo, p_codigo, SUBSTR(p_mensaje, 1, 4000), SUBSTR(p_pila, 1, 4000),
            SYS_CONTEXT('USERENV', 'SESSION_USER'), SYS_CONTEXT('USERENV', 'SID'));
    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;            -- nunca dejar la transacción autónoma abierta
END;
/

-- Uso desde otro procedimiento
BEGIN
    ventas.cierre_mensual(p_periodo => '2026-11');
    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        util.log_error('CIERRE_MENSUAL', SQLCODE, SQLERRM,
                       DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
        ROLLBACK;            -- se revierte el cierre, pero el registro del error permanece
        RAISE;
END;
/
```

El registro del error se confirma en su propia transacción y **sobrevive** al `ROLLBACK` de la principal. Este patrón resuelve en Oracle lo que en PostgreSQL requiere conexiones separadas ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 4.4). El manejador `WHEN OTHERS` del propio registro evita que un fallo al registrar oculte el error original; en un sistema real, convendría además emitir el fallo por otra vía (por ejemplo, al log de alertas).

### 6.6. Función *pipelined* para transformación de datos

```sql
CREATE OR REPLACE TYPE ventas.t_linea_norm AS OBJECT (
    pedido_id   NUMBER,
    producto    VARCHAR2(50),
    cantidad    NUMBER
);
/
CREATE OR REPLACE TYPE ventas.t_lineas_norm AS TABLE OF ventas.t_linea_norm;
/

CREATE OR REPLACE FUNCTION ventas.desglosar_lineas (p_origen SYS_REFCURSOR)
RETURN ventas.t_lineas_norm
PIPELINED
IS
    v_pedido_id NUMBER;
    v_detalle   VARCHAR2(4000);       -- formato: 'PROD1:2;PROD2:5;...'
    v_item      VARCHAR2(200);
    i           PLS_INTEGER;
BEGIN
    LOOP
        FETCH p_origen INTO v_pedido_id, v_detalle;
        EXIT WHEN p_origen%NOTFOUND;
        i := 1;
        LOOP
            v_item := REGEXP_SUBSTR(v_detalle, '[^;]+', 1, i);
            EXIT WHEN v_item IS NULL;
            PIPE ROW (ventas.t_linea_norm(
                v_pedido_id,
                REGEXP_SUBSTR(v_item, '^[^:]+'),
                TO_NUMBER(REGEXP_SUBSTR(v_item, '[^:]+$'))));
            i := i + 1;
        END LOOP;
    END LOOP;
    CLOSE p_origen;
    RETURN;
END;
/

INSERT INTO ventas.linea_normalizada (pedido_id, producto, cantidad)
SELECT pedido_id, producto, cantidad
FROM   TABLE(ventas.desglosar_lineas(CURSOR(SELECT pedido_id, detalle FROM ventas.pedido_importado)));
```

La función recibe un cursor, transforma cada fila en varias y las devuelve **en flujo** con `PIPE ROW`; el `INSERT ... SELECT` las consume sin acumularlas en memoria. El ejemplo usa **tipos de esquema** (`CREATE TYPE`); en las funciones *pipelined*, los tipos de salida también pueden declararse en la especificación de un paquete.

### 6.7. Inventario de subprogramas con derechos del propietario ejecutables por otros

```sql
SELECT p.owner, p.object_name, p.object_type, p.authid,
       t.grantee, t.privilege
FROM   dba_procedures p
JOIN   dba_tab_privs  t ON t.owner = p.owner AND t.table_name = p.object_name
WHERE  p.authid = 'DEFINER'
AND    p.procedure_name IS NULL                 -- el objeto en sí, no subprogramas de paquetes
AND    t.privilege = 'EXECUTE'
AND    p.owner NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
ORDER  BY p.owner, p.object_name, t.grantee;
```

Es la base de una revisión de seguridad: cada subprograma con derechos del propietario ejecutable por otros usuarios es una "puerta" hacia los privilegios del propietario, y debe revisarse (especialmente si contiene SQL dinámico).

---

## 7. Enfoque profesional DBA

- **Diseñar el modelo de privilegios:** esquema propietario de datos y API con `AUTHID DEFINER`, cuentas de aplicación con solo `EXECUTE`; `AUTHID CURRENT_USER` para utilidades compartidas; privilegios concedidos **directamente** al propietario cuando el código los necesita; revisión periódica de las concesiones de `EXECUTE` y de los privilegios `ANY`.
- **Proteger a los usuarios privilegiados:** revisar las concesiones de `INHERIT PRIVILEGES` a `PUBLIC` sobre cuentas administrativas; usar CBAC para conceder privilegios a unidades concretas en lugar de ampliar los del propietario; aplicar `ACCESSIBLE BY` en subprogramas internos.
- **Auditar el SQL dinámico** en subprogramas con derechos del propietario: variables de enlace, `DBMS_ASSERT`, listas blancas.
- **Optimizar las funciones llamadas desde SQL:** detectar consultas con funciones PL/SQL por fila, y proponer reescritura en SQL, joins, `PRAGMA UDF`, funciones en `WITH`, caché de subconsultas, `RESULT_CACHE` (vigilando su contención), macros SQL o el transpilador de 23ai.
- **Verificar `DETERMINISTIC` y `PARALLEL_ENABLE`:** que solo se declaren cuando son verdad, especialmente en funciones usadas en índices y columnas virtuales; reconstruir los índices al cambiar la lógica.
- **Gobernar las transacciones autónomas:** limitarlas a registros y auditoría, revisar su terminación correcta y los posibles bloqueos mutuos con la transacción principal.
- **Gestionar los despliegues:** preferir paquetes a subprogramas independientes (menos invalidaciones en cascada), planificar el reemplazo de código en uso, revisar objetos inválidos y errores de compilación.
- **Supervisar la caché de resultados:** tamaño, tasa de aciertos, invalidaciones y contención (`V$RESULT_CACHE_STATISTICS`).
- **Planificar migraciones a PostgreSQL:** modelo de derechos opuesto, `EXECUTE` a `PUBLIC`, ausencia de transacciones autónomas, de caché de resultados y de funciones *pipelined* con flujo real, sobrecarga en funciones independientes.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Privilegios por roles en código con `AUTHID DEFINER` | `ORA-00942` / `ORA-01031` al compilar | Conceder directamente al propietario, o CBAC |
| `AUTHID DEFINER` con SQL dinámico concatenado | Escalada de privilegios | `DBMS_ASSERT`, variables de enlace, listas blancas, `AUTHID CURRENT_USER` |
| Código de invocador ejecutado por cuentas privilegiadas | Uso de sus privilegios por código malicioso | `INHERIT PRIVILEGES` restringido |
| `EXECUTE ANY PROCEDURE` / `CREATE ANY PROCEDURE` | Ejecución de código con privilegios de otros | Evitar; conceder privilegios de objeto concretos |
| Función con DML llamada desde un `SELECT` | `ORA-14551` | Rediseñar; transacción autónoma solo si está justificado |
| Función con `COMMIT` llamada desde SQL | `ORA-14552` | No confirmar en funciones usadas en SQL |
| Función que consulta la tabla que se está modificando | `ORA-04091` (tabla mutante) | Rediseño ([S8D5](S8D5_TRIGGERS_EXCEPCIONES.md)) |
| Funciones PL/SQL por fila en consultas grandes | Millones de cambios de contexto | SQL, joins, `UDF`, caché de subconsultas, macros, transpilador |
| `DETERMINISTIC` falso | Índices inconsistentes, resultados incorrectos | Declararlo solo si es cierto |
| `RESULT_CACHE` con muchos argumentos distintos o datos muy cambiantes | Contención en la caché, peor rendimiento | Usarlo con pocos valores y datos estables |
| `COMMIT` en subprogramas reutilizables | Imposibilidad de combinar operaciones atómicamente | Que confirme quien inicia la transacción |
| Transacción autónoma que toca filas bloqueadas por la principal | `ORA-00060` (deadlock) | Limitar a tablas propias de registro |
| Salir de una transacción autónoma sin `COMMIT`/`ROLLBACK` | `ORA-06519` | Terminar siempre, incluso en manejadores |
| `NOCOPY` con colecciones y fallos a mitad | Argumentos parcialmente modificados | Usarlo conscientemente; no depender del estado tras un error |
| Restricciones de tamaño en parámetros (`VARCHAR2(50)`) | Error de compilación | Tipos sin restricción o `%TYPE` |
| Intentar sobrecargar subprogramas independientes | Error de nombre existente | Usar paquetes |
| `CREATE OR REPLACE` de un subprograma en uso | Esperas o `ORA-04021`; invalidación de dependientes | Paquetes, ventanas de mantenimiento, EBR |

---

## 9. Resumen conceptual

- Los **procedimientos** realizan acciones; las **funciones** devuelven un valor con `RETURN` y pueden usarse en SQL si cumplen ciertas reglas. Ambos son objetos del esquema con dependencias, privilegios y estado de validez.
- Los parámetros tienen modo **`IN`** (por referencia, de solo lectura), **`OUT`** e **`IN OUT`** (por valor, copiados al terminar con éxito; `NOCOPY` evita la copia a costa de estados parciales); no admiten restricciones de tamaño; admiten valores por defecto y **notación con nombre**.
- La **sobrecarga** solo es posible en paquetes; los subprogramas independientes tienen nombres únicos.
- **`AUTHID DEFINER`** (por defecto) ejecuta con los privilegios del **propietario, sin roles**; **`AUTHID CURRENT_USER`** con los del **invocador, con roles**. `INHERIT PRIVILEGES`, el **control de acceso basado en código** y **`ACCESSIBLE BY`** refinan el modelo. `EXECUTE` no se concede a `PUBLIC` por defecto.
- Las funciones en SQL deben ser **puras** según el contexto (sin DML en consultas, sin `COMMIT`, sin acceder a tablas mutantes); cada llamada por fila implica un **cambio de contexto**.
- Para reducir su costo: reescritura en SQL, **`PRAGMA UDF`**, funciones en `WITH`, **`DETERMINISTIC`**, caché de subconsultas escalares, **`RESULT_CACHE`**, **macros SQL** y el **transpilador** de 23ai.
- **`DETERMINISTIC`** es obligatorio para índices basados en funciones y columnas virtuales, y debe ser verdad; **`PARALLEL_ENABLE`** permite la ejecución en paralelo.
- Las funciones **`PIPELINED`** devuelven filas en flujo con `PIPE ROW`, útiles en transformaciones de datos.
- Las **transacciones autónomas** (`PRAGMA AUTONOMOUS_TRANSACTION`) confirman de forma independiente de la transacción principal; son la herramienta para registros y auditoría persistentes, con riesgos de inconsistencia y bloqueos mutuos.
- El DBA diseña el modelo de privilegios, audita el SQL dinámico, optimiza las funciones en SQL, verifica atributos como `DETERMINISTIC`, gobierna las transacciones autónomas y gestiona el despliegue y la validez del código.

---

## Referencias y documentación oficial

- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Subprograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-subprograms.html)
- [Oracle Database 19c — PL/SQL Language Reference: CREATE PROCEDURE Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/CREATE-PROCEDURE-statement.html)
- [Oracle Database 19c — PL/SQL Language Reference: CREATE FUNCTION Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/CREATE-FUNCTION-statement.html)
- [Oracle Database 19c — PL/SQL Language Reference: Invoker's Rights and Definer's Rights (AUTHID Property)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-subprograms.html)
- [Oracle Database 19c — PL/SQL Language Reference: AUTONOMOUS_TRANSACTION Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/AUTONOMOUS_TRANSACTION-pragma.html)
- [Oracle Database 19c — PL/SQL Language Reference: UDF Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/UDF-pragma.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Function Result Cache](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-subprograms.html)
- [Oracle Database 19c — PL/SQL Language Reference: Pipelined Table Functions](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-optimization-and-tuning.html)
- [Oracle Database 19c — PL/SQL Language Reference: SQL_MACRO Clause](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/SQL_MACRO-clause.html)
- [Oracle Database 19c — Security Guide: Managing Security for Definer's Rights and Invoker's Rights (INHERIT PRIVILEGES, CBAC)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-security-for-definers-rights-and-invokers-rights.html)
- [Oracle Database 19c — Development Guide: Coding PL/SQL Subprograms and Packages](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/plsql-subprograms-packages.html)
- [Oracle Database 19c — Reference: `ALL_PROCEDURES`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_PROCEDURES.html), [`ALL_ARGUMENTS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_ARGUMENTS.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_RESULT_CACHE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_RESULT_CACHE.html)
- [Oracle Database 23ai — SQL Tuning Guide: Automatic PL/SQL to SQL Transpiler](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)

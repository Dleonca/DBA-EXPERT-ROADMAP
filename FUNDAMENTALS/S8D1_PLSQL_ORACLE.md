# PL/SQL en Oracle Database

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudia **PL/SQL** como lenguaje y como componente del motor de Oracle: la arquitectura del **motor PL/SQL** y su relación con el motor SQL (y el costo de los **cambios de contexto**), cómo se **compila**, almacena y valida el código (estado `VALID`/`INVALID`, dependencias, compilación interpretada y nativa, parámetros de compilación, compilación condicional), su **sistema de tipos** (incluidos registros y colecciones), la integración con SQL (SQL estático, cursores implícitos y explícitos, variables de cursor), el **procesamiento masivo** (`BULK COLLECT`, `FORALL`) y el **SQL dinámico**. La estructura detallada de los bloques anónimos se desarrolla en [S8D2](S8D2_BLOQUES_ANONIMOS.md); procedimientos y funciones en [S8D3](S8D3_PROCEDURES_FUNCTIONS.md); paquetes en [S8D4](S8D4_PACKAGES.md); triggers y excepciones en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md). La arquitectura de Oracle (SGA, PGA, shared pool) se estudió en [S3D2](S3D2_ORACLE_ARQUITECTURA.md), y PL/pgSQL, el lenguaje equivalente de PostgreSQL, en [S7D2](S7D2_PLPGSQL.md). Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

**PL/SQL** (*Procedural Language extensions to SQL*) es el lenguaje procedural de Oracle Database. Combina SQL con las construcciones de un lenguaje de programación (variables, condiciones, bucles, subprogramas, manejo de excepciones, tipos estructurados) y se ejecuta **dentro del servidor**, junto a los datos.

Oracle introdujo PL/SQL en la versión 6 (1988) y lo convirtió en pieza central de la plataforma. Su sintaxis deriva del lenguaje **Ada**: estructura de bloques `DECLARE ... BEGIN ... EXCEPTION ... END`, tipado fuerte, paquetes con especificación y cuerpo. PL/pgSQL de PostgreSQL se diseñó a imitación de PL/SQL ([S7D2](S7D2_PLPGSQL.md)), pero las implementaciones son muy distintas.

En el ecosistema Oracle, PL/SQL está presente en todas partes:

- **Lógica de aplicación en el servidor:** muchas aplicaciones empresariales (incluidas las de Oracle, como E-Business Suite) contienen millones de líneas de PL/SQL.
- **El propio motor:** gran parte de la funcionalidad administrativa se expone como **paquetes PL/SQL suministrados** (`DBMS_STATS`, `DBMS_SCHEDULER`, `DBMS_METADATA`, `DBMS_MVIEW`, `DBMS_REDEFINITION`, `UTL_FILE`...).
- **Herramientas:** Oracle APEX, Data Pump, RMAN (en parte), el diccionario y los scripts de actualización se apoyan en PL/SQL.

Para un DBA de Oracle, PL/SQL es imprescindible por tres motivos:

- Es la **herramienta de administración** diaria: casi todas las tareas avanzadas se realizan llamando a paquetes `DBMS_*` desde bloques PL/SQL.
- El código PL/SQL de las aplicaciones forma parte de la base de datos: el DBA gestiona su **compilación, validez, dependencias, despliegue y rendimiento** (objetos inválidos tras cambios, recompilación tras actualizaciones, consumo de memoria compartida y de sesión).
- Muchos problemas de rendimiento se originan en código PL/SQL: procesamiento fila a fila, **cambios de contexto** excesivos, SQL dinámico sin variables de enlace.

---

## 2. Fundamentos y conceptos

### 2.1. Unidades de PL/SQL

| Unidad | Descripción | Se almacena en la base | Tema |
| --- | --- | --- | --- |
| **Bloque anónimo** | Bloque sin nombre, se compila y ejecuta una vez | No | [S8D2](S8D2_BLOQUES_ANONIMOS.md) |
| **Procedimiento** | Subprograma con nombre que realiza una acción | Sí | [S8D3](S8D3_PROCEDURES_FUNCTIONS.md) |
| **Función** | Subprograma con nombre que devuelve un valor; usable en SQL | Sí | [S8D3](S8D3_PROCEDURES_FUNCTIONS.md) |
| **Paquete** | Especificación (interfaz) + cuerpo (implementación) que agrupa subprogramas, tipos, variables y cursores | Sí | [S8D4](S8D4_PACKAGES.md) |
| **Trigger** | Bloque asociado a un evento de tabla, vista, esquema o base de datos | Sí | [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md) |
| **Tipo de objeto** (cuerpo) | Métodos de un tipo de objeto (`CREATE TYPE BODY`) | Sí | — |

A las unidades almacenadas se las llama **unidades de programa almacenadas** (*stored program units*) y se gestionan como objetos del esquema.

### 2.2. Estructura de bloque

```sql
[DECLARE
    declaraciones]
BEGIN
    sentencias
[EXCEPTION
    manejadores]
END;
```

Todo código PL/SQL se organiza en bloques, que pueden anidarse. En los subprogramas almacenados, la palabra `DECLARE` se sustituye por la cabecera (`CREATE PROCEDURE ... IS`). El detalle de la estructura, el alcance de los identificadores y las etiquetas se desarrolla en [S8D2](S8D2_BLOQUES_ANONIMOS.md).

### 2.3. Sistema de tipos

PL/SQL tiene **tipado estático y fuerte**: cada variable tiene un tipo conocido en tiempo de compilación.

#### Tipos escalares

| Categoría | Tipos | Observaciones |
| --- | --- | --- |
| Tipos SQL | `NUMBER`, `VARCHAR2`, `CHAR`, `DATE`, `TIMESTAMP`, `RAW`, `CLOB`, `BLOB`... ([S4D1](S4D1_TIPOS_DATOS.md)) | En PL/SQL, `VARCHAR2` admite hasta **32 767 bytes**, aunque en SQL el límite sea 4 000 (sin `MAX_STRING_SIZE = EXTENDED`) |
| **`PLS_INTEGER`** / `BINARY_INTEGER` | Entero con signo de 32 bits | Aritmética nativa de la máquina: mucho más rápida que `NUMBER` para contadores e índices. Desborda con error |
| `SIMPLE_INTEGER` | Subtipo de `PLS_INTEGER` `NOT NULL` sin comprobación de desbordamiento | El más rápido en compilación nativa |
| `BINARY_FLOAT`, `BINARY_DOUBLE` | Coma flotante IEEE 754 | Cálculo científico |
| **`BOOLEAN`** | `TRUE`, `FALSE`, `NULL` | Siempre existió en PL/SQL; en **SQL** solo desde **23ai** ([S4D1](S4D1_TIPOS_DATOS.md), sección 3.4) |

#### Tipos anclados

| Atributo | Significado |
| --- | --- |
| **`%TYPE`** | El tipo de una columna (`cliente.nombre%TYPE`) o de otra variable |
| **`%ROWTYPE`** | Un registro con la estructura de una tabla, vista o cursor |

Anclar los tipos hace que el código **se adapte** a cambios en las columnas (por ejemplo, ampliar un `VARCHAR2`) y documenta la relación entre la variable y los datos. A cambio, crea una **dependencia** del código respecto a la tabla (sección 3.4).

#### Registros

Un **registro** (*record*) agrupa campos de distintos tipos:

```sql
TYPE t_resumen IS RECORD (
    cliente_id  cliente.cliente_id%TYPE,
    pedidos     PLS_INTEGER,
    total       NUMBER(14,2)
);
v_resumen t_resumen;
```

#### Colecciones

Las **colecciones** son estructuras de varios elementos del mismo tipo. Son la base del procesamiento masivo (sección 4.3):

| Tipo | Declaración | Índice | Tamaño | Uso en SQL | Uso típico |
| --- | --- | --- | --- | --- | --- |
| **Array asociativo** (*associative array*, antes *index-by table*) | `TYPE t IS TABLE OF tipo INDEX BY PLS_INTEGER` (o `VARCHAR2(n)`) | Entero o cadena, disperso | Sin límite fijo | Solo si se declara en un paquete (12c+, con restricciones) | Tablas de búsqueda en memoria, `BULK COLLECT` |
| **Tabla anidada** (*nested table*) | `TYPE t IS TABLE OF tipo` | Entero desde 1; puede quedar disperso tras borrar | Sin límite fijo | **Sí**, si el tipo se crea a nivel de esquema (`CREATE TYPE`); se puede consultar con `TABLE()` | Pasar listas a SQL, operaciones de conjuntos (`MULTISET`) |
| **VARRAY** | `TYPE t IS VARRAY(n) OF tipo` | Entero desde 1, denso | Máximo fijo *n* | Sí (tipo de esquema) | Listas pequeñas de tamaño acotado |

Métodos de las colecciones: `COUNT`, `FIRST`, `LAST`, `NEXT`, `PRIOR`, `EXISTS`, `EXTEND`, `DELETE`, `TRIM`, `LIMIT`.

Desde **18c**, las **expresiones calificadas** permiten inicializar registros y colecciones en una sola expresión (`t_lista(1 => 'A', 2 => 'B')`), y desde **21c** existen **iteradores** más expresivos en los bucles `FOR` (`FOR i IN VALUES OF coleccion`, `INDICES OF`, `PAIRS OF`).

### 2.4. SQL dentro de PL/SQL

PL/SQL permite escribir directamente sentencias **SQL estáticas** (conocidas al compilar):

| Sentencia | Uso |
| --- | --- |
| `SELECT ... INTO variables` | Consulta de **una** fila. Si no hay filas: excepción **`NO_DATA_FOUND`**; si hay varias: **`TOO_MANY_ROWS`** |
| `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Directamente; con `RETURNING ... INTO` para recoger valores |
| `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Control de transacciones, permitido en cualquier bloque (con restricciones si el código se llama desde SQL o triggers) |
| DDL | **No** se permite como SQL estático; requiere SQL dinámico (sección 3.6) |

Diferencia clave con PL/pgSQL: en PL/SQL, `SELECT INTO` sin filas **siempre** lanza `NO_DATA_FOUND` (en PL/pgSQL, solo con `STRICT`).

#### Cursores implícitos y sus atributos

Cada sentencia DML o `SELECT INTO` usa un **cursor implícito** llamado `SQL`, con atributos que describen la **última** sentencia ejecutada:

| Atributo | Significado |
| --- | --- |
| `SQL%ROWCOUNT` | Filas afectadas |
| `SQL%FOUND` | `TRUE` si afectó al menos una fila |
| `SQL%NOTFOUND` | `TRUE` si no afectó ninguna |
| `SQL%ISOPEN` | Siempre `FALSE` para el cursor implícito |
| `SQL%BULK_ROWCOUNT(i)` | Filas afectadas por la iteración *i* de un `FORALL` |
| `SQL%BULK_EXCEPTIONS` | Errores de un `FORALL ... SAVE EXCEPTIONS` |

### 2.5. Cursores explícitos y variables de cursor

| Tipo | Declaración | Uso |
| --- | --- | --- |
| **Cursor explícito** | `CURSOR c_nombre [(parámetros)] IS consulta;` | `OPEN`, `FETCH ... INTO`, `CLOSE`, atributos `c%FOUND`, `c%NOTFOUND`, `c%ROWCOUNT`, `c%ISOPEN` |
| **Bucle `FOR` de cursor** | `FOR r IN c_nombre LOOP` o `FOR r IN (consulta) LOOP` | Abre, recorre y cierra el cursor automáticamente; la forma más simple y menos propensa a errores |
| **Variable de cursor** (*REF CURSOR*) | `TYPE t IS REF CURSOR [RETURN tipo];` o el tipo predefinido **`SYS_REFCURSOR`** | Puntero a un cursor abierto en tiempo de ejecución; puede **devolverse a una aplicación** (que lee el resultado) o pasarse entre subprogramas |

Los `REF CURSOR` son el mecanismo estándar para que un procedimiento devuelva un **conjunto de resultados** a una aplicación (Java, .NET, Python).

### 2.6. Control de flujo

| Construcción | Forma |
| --- | --- |
| Condicional | `IF ... THEN ... ELSIF ... ELSE ... END IF;` |
| `CASE` (sentencia y expresión) | Simple o con búsqueda; la **sentencia** `CASE` sin rama coincidente ni `ELSE` lanza `CASE_NOT_FOUND` |
| Bucle básico | `LOOP ... EXIT WHEN condición; ... END LOOP;` |
| `WHILE` | `WHILE condición LOOP ... END LOOP;` |
| `FOR` numérico | `FOR i IN [REVERSE] 1..n LOOP` (el índice es implícito y de tipo `PLS_INTEGER`) |
| `FOR` de cursor | `FOR r IN (SELECT ...) LOOP` |
| Saltos | `EXIT`, `CONTINUE` (11g+), con `WHEN` y etiquetas; `GOTO` (desaconsejado) |

---

## 3. Arquitectura y componentes

### 3.1. Motor PL/SQL y motor SQL

Oracle tiene **dos motores** de ejecución distintos que colaboran:

```text
┌──────────────────────────── Proceso servidor ────────────────────────────┐
│                                                                          │
│   ┌──────────────────────┐   sentencia SQL + valores    ┌─────────────┐  │
│   │     Motor PL/SQL     │ ───────────────────────────► │  Motor SQL  │  │
│   │  (ejecuta sentencias │                              │ (analiza,   │  │
│   │   procedurales)      │ ◄─────────────────────────── │  optimiza,  │  │
│   └──────────────────────┘   filas / resultado          │  ejecuta)   │  │
│                                                         └─────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

- El **motor PL/SQL** ejecuta las sentencias procedurales: asignaciones, condiciones, bucles, llamadas a subprogramas.
- Cada vez que encuentra una sentencia SQL, la envía al **motor SQL**, que la ejecuta y devuelve el resultado.
- Cuando una sentencia SQL llama a una función PL/SQL (`SELECT mi_funcion(col) FROM t`), el motor SQL llama al motor PL/SQL **por cada fila**.

Cada transferencia de control entre ambos motores es un **cambio de contexto** (*context switch*): implica preparar los valores, cambiar de motor, ejecutar y devolver los resultados. Un cambio de contexto es barato, pero millones de ellos no lo son. Es el principio que explica casi todas las recomendaciones de rendimiento de PL/SQL:

- Procesar **por conjuntos** en una sola sentencia SQL en lugar de bucles con una sentencia por fila.
- Usar **`BULK COLLECT`** y **`FORALL`** para mover lotes de filas en un solo cambio de contexto (sección 4.3).
- Reducir las llamadas a funciones PL/SQL desde SQL (o hacerlas más baratas con `PRAGMA UDF`, funciones en la cláusula `WITH`, caché de resultados; [S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).

En **Oracle 23ai** (y 26ai), el **transpilador SQL** (*SQL Transpiler*) puede convertir automáticamente ciertas funciones PL/SQL simples llamadas desde SQL en expresiones SQL equivalentes, eliminando los cambios de contexto (parámetro `SQL_TRANSPILER`).

### 3.2. Compilación y almacenamiento

Cuando se crea o modifica una unidad almacenada (`CREATE OR REPLACE PROCEDURE ...`), Oracle:

1. **Analiza** el código fuente y comprueba la sintaxis.
2. **Resuelve** todos los nombres: tablas, columnas, otros subprogramas, tipos, sinónimos. Las sentencias SQL estáticas se **validan contra el diccionario**: una tabla inexistente o una columna mal escrita produce un **error de compilación** (a diferencia de PL/pgSQL, [S7D2](S7D2_PLPGSQL.md), sección 3.2).
3. **Comprueba los privilegios** del propietario sobre los objetos referenciados (deben estar concedidos **directamente**, no a través de roles, en las unidades con derechos del propietario; [S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).
4. Genera el **código ejecutable** (*m-code* o código nativo) y la información de dependencias.
5. Guarda todo en el **diccionario de datos**:

| Información | Vista del diccionario |
| --- | --- |
| Código fuente | `DBA_SOURCE` (línea a línea) |
| Objeto, estado (`VALID`/`INVALID`), fechas | `DBA_OBJECTS` |
| Errores de compilación | `DBA_ERRORS` (y `SHOW ERRORS` en SQL\*Plus/SQLcl) |
| Dependencias | `DBA_DEPENDENCIES` |
| Parámetros con los que se compiló | `DBA_PLSQL_OBJECT_SETTINGS` |
| Identificadores (si se activó PL/Scope) | `DBA_IDENTIFIERS`, `DBA_STATEMENTS` |

Si la compilación falla, el objeto **se crea igualmente** pero en estado **`INVALID`**, con los errores en `DBA_ERRORS`. Cualquier intento de ejecutarlo producirá `ORA-06575` o `ORA-04063` (objeto inválido) hasta que se corrija.

### 3.3. Compilación interpretada y nativa

| Modo | Parámetro | Funcionamiento | Uso |
| --- | --- | --- | --- |
| **Interpretado** (por defecto) | `PLSQL_CODE_TYPE = INTERPRETED` | El código se compila a *m-code* (código intermedio), que ejecuta el intérprete de PL/SQL | Código con mucho SQL, donde el tiempo se pasa en el motor SQL |
| **Nativo** | `PLSQL_CODE_TYPE = NATIVE` | El código se compila a **código máquina** almacenado en el diccionario y cargado en memoria compartida; no requiere compilador C externo desde 11g | Código con mucha lógica procedural (cálculos, bucles); mejora típica moderada, mayor en cálculo intensivo |

La compilación nativa **no acelera el SQL** que contiene el código: solo la parte procedural. Puede configurarse por objeto (`ALTER PROCEDURE p COMPILE PLSQL_CODE_TYPE = NATIVE`) o por sesión/sistema.

### 3.4. Dependencias e invalidación

Una unidad PL/SQL **depende** de todos los objetos que referencia: tablas, vistas, sinónimos, secuencias, tipos y otras unidades. Oracle registra estas dependencias y, cuando un objeto referenciado cambia, puede **invalidar** las unidades dependientes:

- Desde **11g**, el seguimiento es **de grano fino** (*fine-grained dependency tracking*): solo se invalidan las unidades afectadas por el elemento que cambió. Por ejemplo, añadir una columna a una tabla no invalida un procedimiento que no la usa; cambiar el tipo de una columna que el procedimiento ancla con `%TYPE`, sí.
- Una unidad `INVALID` se **recompila automáticamente** la próxima vez que se usa. Si la recompilación tiene éxito, la llamada continúa con normalidad (con un pequeño retraso); si falla, la llamada da error.
- Cambiar la **especificación** de un paquete invalida todo lo que depende de ella; cambiar solo el **cuerpo** no ([S8D4](S8D4_PACKAGES.md)). Es una de las razones principales para usar paquetes.

Efectos operativos de las invalidaciones:

- **Cascadas:** cambiar una tabla puede invalidar decenas de vistas, procedimientos, paquetes y triggers.
- **Recompilaciones concurrentes:** si muchas sesiones intentan usar a la vez una unidad inválida, se esperan entre sí (eventos de espera de *library cache lock* / *library cache pin*), lo que puede bloquear una aplicación durante un despliegue.
- **No se puede recompilar una unidad en uso** por otras sesiones: el DDL sobre un paquete que se está ejecutando espera (o falla con `ORA-04021` por tiempo de espera). Por eso los despliegues de PL/SQL en sistemas activos requieren ventanas de mantenimiento o **redefinición basada en ediciones** (*Edition-Based Redefinition*, EBR).

### 3.5. PL/SQL en la memoria

| Estructura | Ubicación | Contenido |
| --- | --- | --- |
| **Código compilado** de las unidades almacenadas | **Shared pool** (library cache), en la SGA | Compartido por todas las sesiones; se carga la primera vez que se usa y puede ser expulsado si falta memoria |
| **Cursores** de las sentencias SQL estáticas | Shared pool (cursores compartidos) + caché de cursores de PL/SQL en la sesión | Las sentencias SQL de PL/SQL se comparten como cualquier cursor ([S5D5](S5D5_CONSULTAS_COMPLEJAS.md), sección 3.2) |
| **Variables locales**, colecciones, registros | PGA de la sesión (en la UGA) | Privados de cada ejecución |
| **Estado de los paquetes** (variables a nivel de paquete) | UGA de la sesión | Persiste durante toda la sesión ([S8D4](S8D4_PACKAGES.md)) |

Consecuencias para el DBA:

- Las **colecciones** cargadas con `BULK COLLECT` sin límite ocupan memoria **de la PGA** proporcional al número de filas: cargar diez millones de filas en una colección puede consumir gigabytes por sesión y alcanzar `PGA_AGGREGATE_LIMIT` (sesiones terminadas con `ORA-04036`).
- Las unidades grandes y muy usadas pueden "fijarse" en la shared pool con **`DBMS_SHARED_POOL.KEEP`** para evitar recargas, una práctica que hoy es menos necesaria pero sigue existiendo en sistemas con presión sobre la shared pool (errores `ORA-04031`).
- La **caché de cursores de PL/SQL** mantiene abiertos los cursores de las sentencias estáticas entre ejecuciones (limitada por `OPEN_CURSORS` y `SESSION_CACHED_CURSORS`), lo que evita reanalizar las sentencias: el SQL estático en PL/SQL usa **variables de enlace automáticamente** y es muy eficiente en el uso de la shared pool.

### 3.6. SQL dinámico

Cuando la sentencia no se conoce al compilar (nombres de tablas o columnas variables, DDL, filtros opcionales), se usa **SQL dinámico**:

| Mecanismo | Características |
| --- | --- |
| **`EXECUTE IMMEDIATE`** (SQL dinámico nativo) | Ejecuta una sentencia en texto; `INTO` para el resultado de una fila, `BULK COLLECT INTO` para varias, **`USING`** para pasar valores como variables de enlace, `RETURNING INTO` |
| **`OPEN cursor FOR texto USING ...`** | Abre un `REF CURSOR` sobre una consulta dinámica |
| **`DBMS_SQL`** | API completa para casos en que el número o el tipo de columnas o de variables de enlace no se conoce hasta la ejecución (por ejemplo, herramientas genéricas); desde 11g es interoperable con los `REF CURSOR` |

Reglas de seguridad y rendimiento (análogas a las de PostgreSQL, [S7D2](S7D2_PLPGSQL.md), sección 5.1):

- **Valores siempre con `USING`** (variables de enlace): evita la inyección SQL y permite reutilizar el cursor. Concatenar valores produce una sentencia distinta por cada valor (*hard parse*), contaminando la shared pool.
- **Identificadores** validados con **`DBMS_ASSERT`** (`ENQUOTE_NAME`, `SIMPLE_SQL_NAME`, `SQL_OBJECT_NAME`, `SCHEMA_NAME`) antes de concatenarlos.
- El DDL dinámico (`EXECUTE IMMEDIATE 'CREATE TABLE ...'`) hace `COMMIT` implícito, como todo DDL ([S4D3](S4D3_DDL_DML.md), sección 4.2).

### 3.7. Parámetros de compilación

| Parámetro | Efecto |
| --- | --- |
| **`PLSQL_OPTIMIZE_LEVEL`** | Nivel del optimizador del compilador PL/SQL (0 a 3; por defecto **2**). El nivel 2 reorganiza código, elimina código muerto y convierte automáticamente los bucles `FOR` de cursor en recuperaciones por lotes de 100 filas. El nivel 3 añade, entre otras cosas, la integración automática (*inlining*) de subprogramas |
| **`PLSQL_CODE_TYPE`** | `INTERPRETED` o `NATIVE` |
| **`PLSQL_WARNINGS`** | Activa advertencias del compilador (`'ENABLE:ALL'`, `'ENABLE:PERFORMANCE'`, `'ERROR:...'` para tratarlas como errores) |
| **`PLSQL_CCFLAGS`** | Banderas para la **compilación condicional** |
| `PLSCOPE_SETTINGS` | Activa **PL/Scope**, que registra identificadores y sentencias del código para análisis (`DBA_IDENTIFIERS`, `DBA_STATEMENTS`) |
| `PLSQL_DEBUG` (obsoleto) / privilegio `DEBUG CONNECT SESSION` | Depuración |

Los valores efectivos con los que se compiló cada unidad se guardan con ella (`DBA_PLSQL_OBJECT_SETTINGS`) y se **conservan** al recompilar con `ALTER ... COMPILE REUSE SETTINGS`.

#### Compilación condicional

```sql
$IF DBMS_DB_VERSION.VERSION >= 23 $THEN
    -- código que usa características de 23ai
$ELSE
    -- alternativa para versiones anteriores
$END

$IF $$depuracion $THEN
    DBMS_OUTPUT.PUT_LINE('Valor intermedio: ' || v_total);
$END
```

La compilación condicional permite mantener **un solo código fuente** para varias versiones del motor o activar trazas de depuración sin coste en producción (`ALTER SESSION SET PLSQL_CCFLAGS = 'depuracion:TRUE'` y recompilar).

---

## 4. Funcionamiento interno

### 4.1. Ejecución de una unidad almacenada

Para una llamada `BEGIN registrar_venta(4711, 250); END;`:

1. El bloque anónimo de la llamada se analiza y compila (se reutiliza si ya está en la shared pool con el mismo texto).
2. El motor PL/SQL localiza `REGISTRAR_VENTA` en la library cache; si no está cargada, la lee del diccionario. Si está `INVALID`, la **recompila** antes de ejecutarla.
3. Se crea el **marco de activación** (variables locales, parámetros) en la PGA.
4. Se ejecutan las sentencias procedurales en el motor PL/SQL.
5. Cada sentencia SQL se envía al motor SQL **con sus variables como variables de enlace**; el cursor se busca en la caché de cursores de la sesión o en la shared pool (en la primera ejecución, se analiza).
6. Los resultados vuelven al motor PL/SQL.
7. Al terminar, se libera el marco de activación; los cursores pueden quedar en caché para la siguiente llamada.

### 4.2. El costo de procesar fila a fila

```sql
-- Fila a fila: una consulta para recorrer y un UPDATE (cambio de contexto) por fila
FOR r IN (SELECT pedido_id, total FROM pedido WHERE estado = 'PENDIENTE') LOOP
    UPDATE pedido SET total_con_iva = r.total * 1.19 WHERE pedido_id = r.pedido_id;
END LOOP;

-- Por conjuntos: una sola sentencia, un solo cambio de contexto
UPDATE pedido SET total_con_iva = total * 1.19 WHERE estado = 'PENDIENTE';
```

Con un millón de filas, la versión fila a fila realiza un millón de cambios de contexto, un millón de ejecuciones del `UPDATE` (cada una con su búsqueda por índice) y genera más undo y redo de forma dispersa. La versión por conjuntos suele ser **decenas de veces más rápida**. La regla, igual que en PostgreSQL: **si se puede hacer en una sola sentencia SQL, hacerlo en SQL**.

### 4.3. Procesamiento masivo: `BULK COLLECT` y `FORALL`

Cuando la lógica no puede expresarse en una sola sentencia (por ejemplo, porque cada fila requiere cálculos procedurales), PL/SQL ofrece **operaciones masivas** que transfieren **lotes** de filas entre los motores en un solo cambio de contexto:

| Operación | Efecto |
| --- | --- |
| **`BULK COLLECT INTO colección`** | Recupera **muchas filas** de una consulta y las carga en colecciones en una sola operación |
| **`FETCH cursor BULK COLLECT INTO colección LIMIT n`** | Recupera las filas **por lotes** de *n*, controlando la memoria |
| **`FORALL i IN colección.FIRST .. colección.LAST`** | Envía una sentencia DML **una sola vez** al motor SQL con **todos** los valores de la colección (*array binding*) |
| `FORALL ... SAVE EXCEPTIONS` | Continúa aunque algunas filas fallen; los errores se recogen en `SQL%BULK_EXCEPTIONS` y se lanza `ORA-24381` al final |
| `FORALL i IN INDICES OF col` / `VALUES OF col` | Para colecciones dispersas o para usar un subconjunto de índices |

Patrón estándar de procesamiento por lotes:

```text
OPEN cursor
LOOP
    FETCH cursor BULK COLLECT INTO colección LIMIT 1000    ← 1 cambio de contexto por lote
    EXIT WHEN colección.COUNT = 0
    procesar la colección en PL/SQL (lógica procedural)
    FORALL i IN 1 .. colección.COUNT                         ← 1 cambio de contexto por lote
        INSERT / UPDATE / MERGE ... (colección(i))
    COMMIT (opcional, si el diseño lo admite)
END LOOP
CLOSE cursor
```

Con lotes de 1 000 filas, un millón de filas implica unos **2 000** cambios de contexto en lugar de **2 000 000**. El tamaño del lote equilibra la reducción de cambios de contexto con el **consumo de memoria PGA** de las colecciones (lotes de cientos a pocos miles de filas son habituales).

Aclaraciones importantes:

- `FORALL` **no es un bucle**: es una única sentencia que el motor SQL ejecuta con un arreglo de valores. Dentro solo puede ir **una** sentencia DML.
- Con `PLSQL_OPTIMIZE_LEVEL >= 2`, los **bucles `FOR` de cursor** (`FOR r IN (SELECT ...) LOOP`) ya recuperan internamente las filas **de 100 en 100**, pero las sentencias DML **dentro** del bucle siguen ejecutándose fila a fila: para la escritura, hace falta `FORALL`.
- `BULK COLLECT` **sin** `LIMIT` carga **todas** las filas en memoria: peligroso con resultados grandes.

### 4.4. Transacciones en PL/SQL

- PL/SQL **no** inicia transacciones propias: el código se ejecuta en la transacción de la sesión, que empieza implícitamente con el primer DML ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 2.2).
- `COMMIT` y `ROLLBACK` pueden ejecutarse en **cualquier** bloque, procedimiento o función (salvo en funciones llamadas desde sentencias SQL que consultan o modifican datos, y en triggers, donde están prohibidos salvo transacciones autónomas).
- Si un bloque anónimo o un subprograma termina con una **excepción no capturada**, Oracle revierte los cambios hechos **por esa llamada** (rollback a un punto de guardado implícito al inicio de la llamada de nivel superior), pero **no** los cambios previos de la transacción. Este comportamiento, y las diferencias con PostgreSQL, se desarrollan en [S8D5](S8D5_TRIGGERS_EXCEPCIONES.md).
- Las **transacciones autónomas** (`PRAGMA AUTONOMOUS_TRANSACTION`) permiten que un subprograma confirme su trabajo de forma independiente de la transacción que lo llamó ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).

### 4.5. Entrada y salida

PL/SQL se ejecuta en el servidor y no tiene acceso directo a la pantalla del usuario:

| Mecanismo | Uso | Consideraciones |
| --- | --- | --- |
| **`DBMS_OUTPUT.PUT_LINE`** | Escribe en un búfer de la sesión que el cliente (SQL\*Plus, SQLcl, SQL Developer) muestra **al terminar** la llamada si tiene `SERVEROUTPUT ON` | No sirve para seguir el progreso en tiempo real; el búfer ocupa memoria |
| `DBMS_APPLICATION_INFO` (`SET_MODULE`, `SET_ACTION`, `SET_SESSION_LONGOPS`) | Publica el progreso en `V$SESSION` y `V$SESSION_LONGOPS` | Visible **en tiempo real** desde otras sesiones; la forma recomendada de instrumentar procesos largos |
| `UTL_FILE` | Lectura y escritura de archivos en el servidor, a través de **objetos `DIRECTORY`** | Requiere privilegios sobre el directorio; el archivo está en el servidor de base de datos |
| Tablas de registro con transacción autónoma | Registro persistente de eventos y errores | Patrón muy habitual ([S8D5](S8D5_TRIGGERS_EXCEPCIONES.md)) |

---

## 5. Conceptos técnicos importantes

### 5.1. `PLS_INTEGER` frente a `NUMBER`

`NUMBER` es un tipo decimal de longitud variable con aritmética implementada en software ([S4D1](S4D1_TIPOS_DATOS.md), sección 4.2). Para **contadores, índices de bucles e índices de colecciones**, `PLS_INTEGER` (o `SIMPLE_INTEGER`) usa aritmética entera nativa y es notablemente más rápido. Los índices de los bucles `FOR` numéricos ya son `PLS_INTEGER` implícitamente. Para importes y cantidades exactas con decimales, se sigue usando `NUMBER`.

### 5.2. Advertencias del compilador

Con `PLSQL_WARNINGS = 'ENABLE:ALL'`, el compilador informa de problemas como:

| Código | Advertencia |
| --- | --- |
| `PLW-05005` | Un subprograma o bloque puede terminar sin `RETURN` |
| `PLW-06002` | Código inalcanzable |
| `PLW-06009` | Un manejador `OTHERS` no termina con `RAISE` ni `RAISE_APPLICATION_ERROR` (posible error silenciado) |
| `PLW-07204` | Conversión de tipos que puede producir un plan subóptimo (por ejemplo, comparar una columna `VARCHAR2` con un número) |
| `PLW-06010` | Uso de una palabra clave como identificador |

Activarlas en desarrollo (incluso como errores para las categorías más graves) es una práctica de calidad equivalente a `plpgsql.extra_errors` en PostgreSQL.

### 5.3. Seguridad en PL/SQL

Los aspectos de seguridad más relevantes, que se desarrollan en los días siguientes:

- **Derechos del propietario frente a derechos del invocador** (`AUTHID DEFINER` por defecto, o `AUTHID CURRENT_USER`): con qué privilegios se ejecuta el código ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).
- **Privilegios a través de roles:** en las unidades con derechos del propietario, los privilegios concedidos mediante **roles no cuentan** al compilar ni al ejecutar; deben concederse directamente al propietario. Es una de las causas más frecuentes de `ORA-00942` / `ORA-01031` al compilar código que funciona en un bloque anónimo.
- **`EXECUTE`** sobre las unidades: a diferencia de PostgreSQL, **no** se concede a `PUBLIC` por defecto.
- **Inyección SQL** en SQL dinámico: variables de enlace y `DBMS_ASSERT`.
- **`ACCESSIBLE BY`** (12c+): restringe qué unidades pueden llamar a un subprograma o paquete ("lista blanca").
- **Ofuscación** (*wrapping*) con la utilidad `wrap` o `DBMS_DDL.WRAP`: oculta el código fuente en `DBA_SOURCE`, aunque no es un mecanismo de seguridad fuerte.

### 5.4. Paquetes suministrados por Oracle

Oracle incluye cientos de paquetes PL/SQL. Los más usados por el DBA:

| Paquete | Función |
| --- | --- |
| `DBMS_STATS` | Recopilación y gestión de estadísticas del optimizador |
| `DBMS_SCHEDULER` | Planificación de trabajos |
| `DBMS_METADATA` | Extracción del DDL de objetos |
| `DBMS_XPLAN` | Presentación de planes de ejecución |
| `DBMS_MVIEW`, `DBMS_REFRESH` | Vistas materializadas ([S6D5](S6D5_VISTAS_MATERIALIZADAS.md)) |
| `DBMS_REDEFINITION` | Redefinición de tablas en línea |
| `DBMS_SPACE` | Análisis del uso del espacio |
| `DBMS_LOCK` / `DBMS_SESSION.SLEEP` | Bloqueos de usuario y pausas |
| `DBMS_APPLICATION_INFO` | Instrumentación de sesiones |
| `DBMS_UTILITY` | Utilidades varias (`FORMAT_ERROR_BACKTRACE`, `COMPILE_SCHEMA`, `EXPAND_SQL_TEXT`) |
| `UTL_RECOMP` | Recompilación de objetos inválidos |
| `DBMS_HPROF`, `DBMS_PROFILER` | Perfilado de PL/SQL |
| `DBMS_ASSERT` | Validación de identificadores para SQL dinámico |
| `UTL_FILE`, `UTL_HTTP`, `UTL_SMTP` | Acceso a archivos, HTTP y correo (estos dos últimos, controlados por **ACL de red** desde 11g) |

### 5.5. Herramientas de desarrollo y diagnóstico

| Herramienta | Uso |
| --- | --- |
| SQL Developer, SQLcl, SQL\*Plus | Edición, compilación (`SHOW ERRORS`), ejecución, depuración (SQL Developer) |
| **`DBMS_HPROF`** (*hierarchical profiler*) | Perfil jerárquico de las llamadas: tiempo por subprograma, incluido el tiempo en SQL |
| `DBMS_PROFILER` | Perfil por línea |
| **PL/Scope** | Análisis estático de identificadores y sentencias |
| `V$SQL` (columnas `PROGRAM_ID`, `PROGRAM_LINE#`) | Para cada sentencia SQL, qué unidad PL/SQL y qué línea la ejecutó |
| `DBMS_APPLICATION_INFO` + `V$SESSION` | Seguimiento del progreso |
| ASH / AWR (con licencia de *Diagnostics Pack*) | Columnas `PLSQL_ENTRY_OBJECT_ID`, `PLSQL_OBJECT_ID` en ASH: qué código PL/SQL estaba ejecutando la sesión |

### 5.6. PL/SQL frente a PL/pgSQL

| Aspecto | PL/SQL (Oracle) | PL/pgSQL (PostgreSQL) |
| --- | --- | --- |
| Validación de SQL al compilar | **Sí**: errores de tablas y columnas al crear | No: se detectan al ejecutar |
| Estado del objeto | `VALID` / `INVALID`, recompilación automática | Sin estado de validez |
| Ejecución | Motor PL/SQL + motor SQL (cambios de contexto); interpretado o nativo | Intérprete + SPI; sin compilación nativa |
| Código compilado | En la shared pool, compartido entre sesiones | En la memoria de cada sesión |
| Procesamiento masivo | `BULK COLLECT`, `FORALL` | SQL por conjuntos, arreglos con `unnest` |
| Colecciones | Arrays asociativos, tablas anidadas, VARRAY | Arreglos SQL |
| `SELECT INTO` sin filas | `NO_DATA_FOUND` | NULL (salvo `STRICT`) |
| Paquetes y estado de sesión | Sí | No |
| `COMMIT` en el código | En cualquier subprograma (con restricciones) | Solo en procedimientos y bloques `DO` |
| Transacciones autónomas | Sí | No |
| Bloques `EXCEPTION` | Sin subtransacción | Subtransacción |
| Compilación condicional | Sí (`$IF`) | No |

---

## 6. Ejemplos ilustrativos

### 6.1. Tipos anclados, registros y `SELECT INTO`

```sql
DECLARE
    v_cliente   cliente%ROWTYPE;
    v_pedidos   PLS_INTEGER;
    v_total     pedido.total%TYPE;
BEGIN
    SELECT * INTO v_cliente
    FROM   cliente
    WHERE  cliente_id = 4711;                 -- NO_DATA_FOUND si no existe

    SELECT COUNT(*), NVL(SUM(total), 0)
    INTO   v_pedidos, v_total
    FROM   pedido
    WHERE  cliente_id = v_cliente.cliente_id;  -- COUNT(*) siempre devuelve una fila

    DBMS_OUTPUT.PUT_LINE(v_cliente.nombre || ': ' || v_pedidos || ' pedidos, total ' || v_total);
END;
/
```

`v_cliente%ROWTYPE` se adapta a la estructura de la tabla. Si se elimina la columna `nombre` de `cliente`, el bloque (o el procedimiento que lo contenga) fallará al compilar, en lugar de fallar al ejecutar en producción. La `/` final es la marca de fin de bloque en SQL\*Plus y SQLcl ([S8D2](S8D2_BLOQUES_ANONIMOS.md)).

### 6.2. Cursor explícito con parámetro y bucle `FOR`

```sql
DECLARE
    CURSOR c_pedidos (p_region VARCHAR2) IS
        SELECT p.pedido_id, p.total
        FROM   pedido p JOIN cliente c ON c.cliente_id = p.cliente_id
        WHERE  c.region = p_region
        AND    p.estado = 'PENDIENTE';
    v_total NUMBER := 0;
BEGIN
    FOR r IN c_pedidos('NORTE') LOOP
        v_total := v_total + r.total;
    END LOOP;
    DBMS_OUTPUT.PUT_LINE('Total pendiente NORTE: ' || v_total);
END;
/
```

El bucle `FOR` de cursor abre, recupera (en lotes de 100 internamente, con `PLSQL_OPTIMIZE_LEVEL >= 2`) y cierra el cursor automáticamente, incluso si se produce una excepción. Para sumar, por supuesto, un `SELECT SUM(...)` sería preferible: el ejemplo ilustra la sintaxis.

### 6.3. Procesamiento masivo con `BULK COLLECT ... LIMIT` y `FORALL`

```sql
DECLARE
    CURSOR c_origen IS
        SELECT pedido_id, total, region
        FROM   pedido
        WHERE  estado = 'CERRADO' AND fecha < DATE '2025-01-01';

    TYPE t_ids     IS TABLE OF pedido.pedido_id%TYPE;
    TYPE t_totales IS TABLE OF pedido.total%TYPE;
    TYPE t_regiones IS TABLE OF pedido.region%TYPE;

    v_ids       t_ids;
    v_totales   t_totales;
    v_regiones  t_regiones;
    c_lote      CONSTANT PLS_INTEGER := 1000;
BEGIN
    OPEN c_origen;
    LOOP
        FETCH c_origen BULK COLLECT INTO v_ids, v_totales, v_regiones LIMIT c_lote;
        EXIT WHEN v_ids.COUNT = 0;

        -- Lógica procedural por elemento (aquí, una regla de negocio que no cabe en SQL simple)
        FOR i IN 1 .. v_ids.COUNT LOOP
            IF v_regiones(i) = 'EXPORT' THEN
                v_totales(i) := ROUND(v_totales(i) * 0.95, 2);
            END IF;
        END LOOP;

        FORALL i IN 1 .. v_ids.COUNT
            INSERT INTO pedido_historico (pedido_id, total_ajustado, region)
            VALUES (v_ids(i), v_totales(i), v_regiones(i));

        FORALL i IN 1 .. v_ids.COUNT
            DELETE FROM pedido WHERE pedido_id = v_ids(i);

        COMMIT;
    END LOOP;
    CLOSE c_origen;
END;
/
```

Qué ilustra:

- `LIMIT 1000` mantiene acotada la memoria de las colecciones.
- La comprobación de salida es **`v_ids.COUNT = 0`**, no `c_origen%NOTFOUND`: con `LIMIT`, `%NOTFOUND` es `TRUE` en el último lote **parcial**, y salir en ese momento perdería las últimas filas (un error clásico).
- Cada `FORALL` es **una** sentencia enviada al motor SQL con 1 000 juegos de valores.
- El `COMMIT` dentro de un bucle sobre un cursor abierto en la misma tabla tiene riesgos: si el recorrido es muy largo, el cursor puede necesitar undo ya sobrescrito y fallar con **`ORA-01555: snapshot too old`** (sección 8). Si la lógica lo permite, la versión por conjuntos (`INSERT ... SELECT` + `DELETE`) es más simple y eficiente.

### 6.4. `FORALL` con `SAVE EXCEPTIONS`

```sql
DECLARE
    TYPE t_ids IS TABLE OF NUMBER;
    v_ids       t_ids := t_ids(101, 102, 103, 104);
    e_errores_masivos EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_errores_masivos, -24381);
BEGIN
    FORALL i IN 1 .. v_ids.COUNT SAVE EXCEPTIONS
        INSERT INTO cliente_vip (cliente_id) VALUES (v_ids(i));
EXCEPTION
    WHEN e_errores_masivos THEN
        FOR j IN 1 .. SQL%BULK_EXCEPTIONS.COUNT LOOP
            DBMS_OUTPUT.PUT_LINE(
                'Elemento ' || SQL%BULK_EXCEPTIONS(j).ERROR_INDEX ||
                ' (id ' || v_ids(SQL%BULK_EXCEPTIONS(j).ERROR_INDEX) || '): ' ||
                SQLERRM(-SQL%BULK_EXCEPTIONS(j).ERROR_CODE));
        END LOOP;
END;
/
```

Las filas válidas se insertan; las que fallan (por ejemplo, duplicados) se recogen con su índice y su código de error. Una alternativa sin PL/SQL para cargas es el **registro de errores DML** (`LOG ERRORS INTO`, [S4D4](S4D4_RESTRICCIONES.md), sección 6.8).

### 6.5. SQL dinámico seguro

```sql
CREATE OR REPLACE FUNCTION contar_desde(p_tabla VARCHAR2, p_desde DATE)
RETURN NUMBER
AUTHID CURRENT_USER
IS
    v_total NUMBER;
BEGIN
    EXECUTE IMMEDIATE
        'SELECT COUNT(*) FROM ' || DBMS_ASSERT.SQL_OBJECT_NAME(p_tabla) ||
        ' WHERE fecha >= :desde'
        INTO v_total
        USING p_desde;
    RETURN v_total;
END;
/
```

- `DBMS_ASSERT.SQL_OBJECT_NAME` comprueba que el parámetro es el nombre de un objeto existente y válido; si contiene cualquier otra cosa, lanza un error en lugar de construir una sentencia inyectada.
- `:desde` es una **variable de enlace**: la sentencia tiene un texto fijo por tabla y se reutiliza en la shared pool.
- `AUTHID CURRENT_USER` hace que la función se ejecute con los privilegios de quien la llama, de modo que no permite contar filas de tablas a las que el llamante no tiene acceso ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)).

### 6.6. Consultar el estado y los errores de compilación

```sql
-- Objetos PL/SQL inválidos de un esquema
SELECT object_type, object_name, status, last_ddl_time
FROM   dba_objects
WHERE  owner = 'VENTAS'
AND    object_type IN ('PROCEDURE', 'FUNCTION', 'PACKAGE', 'PACKAGE BODY', 'TRIGGER', 'TYPE BODY')
AND    status = 'INVALID';

-- Errores de compilación de una unidad
SELECT line, position, text
FROM   dba_errors
WHERE  owner = 'VENTAS' AND name = 'REGISTRAR_VENTA'
ORDER  BY sequence;

-- Parámetros con los que se compiló
SELECT name, type, plsql_optimize_level, plsql_code_type, plsql_warnings
FROM   dba_plsql_object_settings
WHERE  owner = 'VENTAS';
```

### 6.7. Instrumentar un proceso largo

```sql
DECLARE
    v_rindex  BINARY_INTEGER := DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS_NOHINT;
    v_slno    BINARY_INTEGER;
    v_total   NUMBER;
    v_hecho   NUMBER := 0;
BEGIN
    DBMS_APPLICATION_INFO.SET_MODULE(module_name => 'CIERRE_MENSUAL', action_name => 'inicio');
    SELECT COUNT(*) INTO v_total FROM cuenta WHERE activa = 'S';

    FOR r IN (SELECT cuenta_id FROM cuenta WHERE activa = 'S') LOOP
        -- procesar la cuenta...
        v_hecho := v_hecho + 1;
        IF MOD(v_hecho, 1000) = 0 THEN
            DBMS_APPLICATION_INFO.SET_ACTION('cuentas: ' || v_hecho);
            DBMS_APPLICATION_INFO.SET_SESSION_LONGOPS(
                rindex => v_rindex, slno => v_slno, op_name => 'Cierre mensual',
                sofar => v_hecho, totalwork => v_total, units => 'cuentas');
        END IF;
    END LOOP;
    DBMS_APPLICATION_INFO.SET_MODULE(NULL, NULL);
END;
/
```

Desde otra sesión, `V$SESSION` muestra `MODULE` y `ACTION`, y `V$SESSION_LONGOPS` el porcentaje completado y el tiempo restante estimado. Además, `MODULE` y `ACTION` quedan asociados en ASH y AWR a la actividad del proceso, lo que facilita su diagnóstico.

---

## 7. Enfoque profesional DBA

- **Dominar PL/SQL como herramienta de administración:** la mayoría de las tareas avanzadas (estadísticas, planificación, metadatos, redefinición, espacio) se realizan llamando a paquetes `DBMS_*` desde bloques PL/SQL.
- **Gestionar la validez del código:** vigilar objetos `INVALID` tras despliegues, cambios de esquema, parches y actualizaciones; recompilar con `UTL_RECOMP` o `utlrp.sql`; revisar `DBA_ERRORS`.
- **Planificar los despliegues de PL/SQL** en sistemas activos: no se puede recompilar código en uso; las invalidaciones en cascada provocan esperas de *library cache lock/pin*. Usar ventanas de mantenimiento, paquetes (cambios solo en cuerpos) y, para disponibilidad continua, redefinición basada en ediciones.
- **Promover el procesamiento por conjuntos y masivo:** detectar bucles fila a fila (por ejemplo, sentencias con un número de ejecuciones igual al de filas procesadas en `V$SQL`, identificadas por `PROGRAM_ID` y `PROGRAM_LINE#`) y proponer SQL por conjuntos o `BULK COLLECT`/`FORALL`.
- **Controlar la memoria de PL/SQL:** colecciones sin `LIMIT`, estado de paquetes grande, efectos sobre `PGA_AGGREGATE_LIMIT`; presión sobre la shared pool (`ORA-04031`).
- **Revisar la seguridad del código:** SQL dinámico con variables de enlace y `DBMS_ASSERT`, modelo de derechos (`AUTHID`), privilegios concedidos directamente frente a roles, `ACCESSIBLE BY`, ACL de red para `UTL_HTTP` y `UTL_SMTP`.
- **Configurar los parámetros de compilación** adecuados (`PLSQL_OPTIMIZE_LEVEL`, `PLSQL_WARNINGS` en desarrollo, compilación nativa donde aporte) y conservarlos en las recompilaciones (`REUSE SETTINGS`).
- **Instrumentar y diagnosticar:** `DBMS_APPLICATION_INFO` en los procesos largos, perfiladores (`DBMS_HPROF`), PL/Scope, y la relación entre SQL y PL/SQL en `V$SQL` y ASH.
- **Planificar migraciones a PostgreSQL:** conocer las diferencias de modelo (validación al compilar, paquetes, colecciones, `BULK COLLECT`/`FORALL`, transacciones autónomas, comportamiento de excepciones) que obligan a reescribir y no solo a traducir.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Bucles con una sentencia DML por fila | Millones de cambios de contexto; lentitud | SQL por conjuntos o `BULK COLLECT` + `FORALL` |
| `BULK COLLECT` sin `LIMIT` sobre resultados grandes | Consumo de PGA de gigabytes; `ORA-04036` | `LIMIT` de cientos a miles de filas |
| `EXIT WHEN c%NOTFOUND` justo después de un `FETCH ... LIMIT` | Se pierde el último lote parcial | `EXIT WHEN coleccion.COUNT = 0` |
| `COMMIT` dentro de un bucle sobre un cursor abierto (*fetch across commit*) | `ORA-01555 snapshot too old` en recorridos largos | SQL por conjuntos; cursores acotados; `UNDO_RETENTION` adecuado |
| Funciones PL/SQL llamadas desde SQL sobre muchas filas | Un cambio de contexto por fila | `PRAGMA UDF`, funciones en `WITH`, caché de resultados, transpilador (23ai), o reescritura en SQL |
| SQL dinámico con valores concatenados | Inyección SQL y *hard parses* masivos | `USING` (variables de enlace) y `DBMS_ASSERT` |
| `SELECT INTO` que puede no devolver filas | `NO_DATA_FOUND` no previsto | Manejo explícito o consultas con agregados |
| Privilegios por roles en unidades con derechos del propietario | `ORA-00942` / `ORA-01031` al compilar | Conceder directamente al propietario |
| Cambios de esquema en sistemas activos | Invalidaciones en cascada, esperas de *library cache* | Ventanas de mantenimiento, paquetes, EBR |
| Recompilar un paquete en uso | Espera o `ORA-04021` | Ventana sin uso; EBR |
| Objetos inválidos tras parches o actualizaciones | Errores en las aplicaciones | `utlrp.sql` / `UTL_RECOMP` y verificación |
| `DBMS_OUTPUT` para seguir procesos largos | Solo se ve al terminar; consume memoria | `DBMS_APPLICATION_INFO` |
| `NUMBER` para contadores en bucles intensivos | Aritmética más lenta | `PLS_INTEGER` / `SIMPLE_INTEGER` |
| Compilación nativa esperando acelerar el SQL | Sin efecto en el SQL | Usarla para código procedural intensivo |
| Uso de `UTL_HTTP`/`UTL_SMTP` | Bloqueado sin ACL de red | Configurar ACL con `DBMS_NETWORK_ACL_ADMIN` |

---

## 9. Resumen conceptual

- **PL/SQL** es el lenguaje procedural de Oracle, derivado de Ada, con bloques `DECLARE ... BEGIN ... EXCEPTION ... END`; se ejecuta en el servidor y es la base tanto del código de aplicación como de la administración (paquetes `DBMS_*`).
- Sus unidades son **bloques anónimos**, **procedimientos**, **funciones**, **paquetes**, **triggers** y cuerpos de tipos; las almacenadas se compilan, se guardan en el diccionario y tienen estado **`VALID`/`INVALID`**.
- Oracle tiene **dos motores**: PL/SQL y SQL. Cada transferencia entre ellos es un **cambio de contexto**; minimizar su número (SQL por conjuntos, operaciones masivas) es la clave del rendimiento.
- Al compilar, Oracle **valida el SQL estático contra el diccionario** y comprueba privilegios (concedidos directamente, no por roles, en código con derechos del propietario). El código compilado vive en la **shared pool**; las variables y colecciones, en la **PGA** de la sesión.
- Las **dependencias** se registran con grano fino; los cambios invalidan las unidades afectadas, que se **recompilan automáticamente** al usarse. No se puede recompilar código en uso.
- El sistema de tipos incluye tipos SQL, **`PLS_INTEGER`**, **`BOOLEAN`**, tipos anclados (**`%TYPE`**, **`%ROWTYPE`**), **registros** y **colecciones** (arrays asociativos, tablas anidadas, VARRAY).
- El SQL estático usa **variables de enlace** automáticamente. `SELECT INTO` lanza **`NO_DATA_FOUND`** o **`TOO_MANY_ROWS`**. Los cursores pueden ser implícitos (`SQL%ROWCOUNT`...), explícitos, bucles `FOR` de cursor o **`REF CURSOR`** para devolver resultados.
- **`BULK COLLECT ... LIMIT`** y **`FORALL`** procesan lotes con un solo cambio de contexto por lote; `SAVE EXCEPTIONS` permite continuar ante errores parciales.
- El **SQL dinámico** (`EXECUTE IMMEDIATE`, `DBMS_SQL`) exige **`USING`** para los valores y **`DBMS_ASSERT`** para los identificadores.
- La compilación puede ser **interpretada** o **nativa**; parámetros como `PLSQL_OPTIMIZE_LEVEL`, `PLSQL_WARNINGS` y la **compilación condicional** (`$IF`) controlan el código generado.
- El DBA gestiona la validez, los despliegues, la memoria, la seguridad y el rendimiento del PL/SQL, y lo usa como herramienta principal de administración.

---

## Referencias y documentación oficial

- [Oracle Database 19c — PL/SQL Language Reference (manual completo)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/index.html)
- [Oracle Database 19c — PL/SQL Language Reference: Overview of PL/SQL](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/overview.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Data Types](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-data-types.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Collections and Records](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-collections-and-records.html)
- [Oracle Database 19c — PL/SQL Language Reference: Static SQL (cursores)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/static-sql.html)
- [Oracle Database 19c — PL/SQL Language Reference: Dynamic SQL](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/dynamic-sql.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Optimization and Tuning (bulk SQL, cambios de contexto)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-optimization-and-tuning.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Source Text Wrapping](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-source-text-wrapping.html)
- [Oracle Database 19c — PL/SQL Language Reference: Conditional Compilation](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-language-fundamentals.html)
- [Oracle Database 19c — Development Guide: Schema Object Dependency](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/schema-object-dependency.html)
- [Oracle Database 19c — Development Guide: Using PL/Scope](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/plscope.html)
- [Oracle Database 19c — Development Guide: Using the PL/SQL Hierarchical Profiler](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/hierarchical-profiler.html)
- [Oracle Database 19c — Reference: `PLSQL_OPTIMIZE_LEVEL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/PLSQL_OPTIMIZE_LEVEL.html), [`PLSQL_CODE_TYPE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/PLSQL_CODE_TYPE.html), [`PLSQL_WARNINGS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/PLSQL_WARNINGS.html)
- [Oracle Database 19c — PL/SQL Packages and Types Reference (paquetes suministrados)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/index.html)
- [Oracle Database 23ai — PL/SQL Language Reference (novedades)](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/)
- [Oracle Database 23ai — SQL Tuning Guide: Automatic PL/SQL to SQL Transpiler](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)

# Funciones en PostgreSQL

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudia el **modelo de funciones de PostgreSQL**: qué es una función en el servidor, cómo se define (`CREATE FUNCTION`), en qué lenguajes puede escribirse, cómo recibe y devuelve datos, qué **atributos** declara (volatilidad, tratamiento de NULL, paralelismo, costo, seguridad) y cómo influyen en el optimizador y en la seguridad, cómo se resuelven las sobrecargas, cómo se ejecutan e integran en las consultas (incluida la **integración en línea** de funciones SQL), y cómo las administra el DBA (catálogo, privilegios, dependencias, monitoreo). El lenguaje **PL/pgSQL** en profundidad se estudia en [S7D2](S7D2_PLPGSQL.md); los **procedimientos** y el control de transacciones en [S7D3](S7D3_PROCEDIMIENTOS.md); los **triggers** en [S7D4](S7D4_TRIGGERS.md); el **manejo de excepciones** en [S7D5](S7D5_MANEJO_EXCEPCIONES.md). La programación en Oracle (PL/SQL) corresponde a la Semana 8. Versión de referencia: **PostgreSQL 17**, con notas sobre la 18.

---

## 1. Introducción

Una **función** (*function*) en PostgreSQL es un objeto de la base de datos que recibe cero o más **argumentos**, ejecuta lógica en el **servidor** y **devuelve** un resultado: un valor, una fila, un conjunto de filas o nada (`void`). Se invoca desde SQL como cualquier función del sistema:

```sql
SELECT calcular_iva(100.00);
SELECT * FROM pedidos_de_cliente(4711);
```

PostgreSQL se distingue de otros motores por la **centralidad** de las funciones en su arquitectura:

- **Todo** es una función internamente: los operadores (`+`, `=`, `||`) se implementan con funciones; los tipos de datos se definen mediante funciones de entrada y salida; los agregados se construyen a partir de funciones de transición; los triggers ejecutan funciones; los métodos de índice usan funciones de soporte.
- Las funciones pueden escribirse en **muchos lenguajes**: SQL, PL/pgSQL, C, y lenguajes procedurales adicionales (Python, Perl, Tcl, JavaScript y otros mediante extensiones).
- El usuario puede **ampliar el motor** con funciones, tipos, operadores y agregados propios, empaquetados como **extensiones** (`CREATE EXTENSION`).

Las funciones permiten:

| Uso | Ejemplo |
| --- | --- |
| **Encapsular cálculos reutilizables** | Impuestos, conversiones, validaciones de formato |
| **Centralizar reglas de negocio** cerca de los datos | Asignar un número de factura, calcular un descuento |
| **Reducir el tráfico** entre la aplicación y la base de datos | Una llamada que hace varias consultas en el servidor en lugar de varias idas y vueltas por la red |
| **Exponer una interfaz controlada** | Las aplicaciones llaman funciones en lugar de acceder a las tablas, con `SECURITY DEFINER` |
| **Extender el SQL** | Funciones usadas en índices de expresión, columnas generadas, restricciones `CHECK` |
| **Implementar triggers** | Las funciones de trigger ([S7D4](S7D4_TRIGGERS.md)) |

Para un DBA, las funciones son importantes porque:

- Sus **atributos** (volatilidad, `STRICT`, `PARALLEL`, `COST`, `SECURITY DEFINER`) afectan directamente a los **planes de ejecución**, al **paralelismo**, a la posibilidad de crear **índices** y a la **seguridad** de la base de datos. Atributos mal declarados producen resultados incorrectos o vulnerabilidades.
- El privilegio de ejecución sobre las funciones se concede **a todos (`PUBLIC`) por defecto**, algo que hay que conocer para diseñar la seguridad.
- Las funciones crean **dependencias** y afectan a las copias de seguridad y restauraciones, a las actualizaciones de versión y a la migración entre motores.
- La lógica dentro de funciones es **menos visible** en las herramientas de monitoreo: hay que configurar específicamente su seguimiento.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis general

```sql
CREATE [OR REPLACE] FUNCTION nombre ( [modo] [nombre_arg] tipo [DEFAULT valor], ... )
RETURNS tipo_retorno
LANGUAGE lenguaje
[IMMUTABLE | STABLE | VOLATILE]
[CALLED ON NULL INPUT | RETURNS NULL ON NULL INPUT | STRICT]
[SECURITY INVOKER | SECURITY DEFINER]
[PARALLEL {UNSAFE | RESTRICTED | SAFE}]
[COST n] [ROWS n]
[LEAKPROOF]
[SET parametro = valor]
AS $$ cuerpo $$;
```

O, para funciones SQL desde la versión 14, con **cuerpo estándar**:

```sql
CREATE FUNCTION nombre (...) RETURNS tipo
LANGUAGE SQL
[atributos]
RETURN expresion;          -- una sola expresión

-- o bien
BEGIN ATOMIC
    sentencia; sentencia;
END;
```

### 2.2. Lenguajes

| Lenguaje | Tipo | Características |
| --- | --- | --- |
| **`SQL`** | Integrado | Una o varias sentencias SQL; sin variables ni control de flujo. Puede **integrarse en línea** en la consulta que la llama (sección 4.3) |
| **`plpgsql`** | Procedural, instalado por defecto | Variables, condiciones, bucles, cursores, manejo de excepciones, SQL dinámico ([S7D2](S7D2_PLPGSQL.md)) |
| **`C`** | Compilado | Máximo rendimiento y acceso a las estructuras internas; se carga desde bibliotecas compartidas. Un error puede **tumbar el servidor** |
| **`internal`** | Integrado | Funciones C ya compiladas dentro del servidor (la mayoría de las funciones del sistema) |
| **`plpython3u`**, **`plperl`** / **`plperlu`**, **`pltcl`** / **`pltclu`** | Procedurales, extensiones de la distribución | Acceso a las bibliotecas del lenguaje |
| **`plv8`**, **`plrust`**, **`pljava`** y otros | Extensiones externas | Disponibilidad según la plataforma o el servicio en la nube |

#### Lenguajes de confianza y sin confianza

- Un lenguaje **de confianza** (*trusted*) no permite acceder a recursos fuera de la base de datos (archivos, red, procesos del sistema operativo). Cualquier usuario con privilegio `USAGE` sobre el lenguaje puede crear funciones en él. Ejemplos: `sql`, `plpgsql`, `plperl`, `pltcl`.
- Un lenguaje **sin confianza** (*untrusted*, sufijo **`u`**: `plpython3u`, `plperlu`, `pltclu`, y también `C`) puede hacer cualquier cosa que pueda hacer el usuario del sistema operativo que ejecuta PostgreSQL. **Solo los superusuarios** pueden crear funciones en estos lenguajes.

Para el DBA, permitir lenguajes sin confianza equivale a dar a quien crea las funciones acceso al servidor con los privilegios del usuario `postgres` del sistema operativo.

### 2.3. Argumentos

#### Modos de argumento

| Modo | Significado |
| --- | --- |
| `IN` (por defecto) | Argumento de entrada |
| `OUT` | Valor de salida: forma parte del resultado (una función con argumentos `OUT` devuelve un registro con ellos) |
| `INOUT` | Entrada y salida |
| `VARIADIC` | Último argumento, de tipo arreglo, que acepta un **número variable** de valores |

#### Valores por defecto y notación de llamada

```sql
CREATE FUNCTION precio_final(base NUMERIC, iva NUMERIC DEFAULT 0.19, descuento NUMERIC DEFAULT 0)
RETURNS NUMERIC LANGUAGE SQL IMMUTABLE
RETURN round(base * (1 - descuento) * (1 + iva), 2);

SELECT precio_final(100);                          -- notación posicional, con valores por defecto
SELECT precio_final(100, 0.19, 0.10);              -- posicional completa
SELECT precio_final(base => 100, descuento => 0.10);  -- notación con nombre
SELECT precio_final(100, descuento => 0.10);       -- mixta
```

La notación con nombre (`=>`) hace las llamadas más legibles y más robustas frente a cambios en el orden de los argumentos.

### 2.4. Tipos de retorno

| Tipo de retorno | Resultado | Cómo se invoca habitualmente |
| --- | --- | --- |
| Tipo escalar (`integer`, `text`, `numeric`...) | Un valor | `SELECT f(x)` o en cualquier expresión |
| Tipo compuesto (una tabla o un tipo `CREATE TYPE ... AS (...)`) | Una fila | `SELECT * FROM f(x)` o `(f(x)).campo` |
| `RECORD` con argumentos `OUT` | Una fila con las columnas `OUT` | `SELECT * FROM f(x)` |
| **`SETOF tipo`** | Conjunto de valores o filas | `SELECT * FROM f(x)` |
| **`TABLE (col tipo, ...)`** | Conjunto de filas con columnas declaradas | `SELECT * FROM f(x)` |
| `void` | Nada | `SELECT f(x)` o `PERFORM f(x)` en PL/pgSQL |
| `trigger`, `event_trigger` | Uso exclusivo en triggers | Asociada a un trigger ([S7D4](S7D4_TRIGGERS.md)) |
| Tipos **polimórficos** (`anyelement`, `anyarray`, `anycompatible`...) | El tipo se determina en cada llamada según los argumentos | Funciones genéricas |

Las funciones que devuelven conjuntos (**SRF**, *set-returning functions*) se usan en el `FROM` como si fueran tablas, y pueden combinarse con otras tablas mediante joins laterales ([S5D1](S5D1_JOIN_AVANZADOS.md), sección 5.1).

### 2.5. Volatilidad

Es el atributo **más importante** de una función, porque le dice al optimizador qué puede suponer sobre ella:

| Categoría | Promesa | Lo que permite al optimizador | Ejemplos del sistema |
| --- | --- | --- | --- |
| **`IMMUTABLE`** | Con los mismos argumentos devuelve **siempre** el mismo resultado; no consulta la base de datos ni depende de ninguna configuración | Evaluarla **una vez al planificar** si los argumentos son constantes; usarla en **índices de expresión**, **columnas generadas** y claves de particionamiento | `abs()`, `lower()`, `round()`, operadores aritméticos |
| **`STABLE`** | Con los mismos argumentos devuelve el mismo resultado **durante una sentencia**; puede leer la base de datos y depender de la configuración de la sesión | Evaluarla una vez por sentencia; usarla en **búsquedas por índice** (`WHERE col = f()`) | `now()`, `current_setting()`, `to_char()` (depende de la configuración regional) |
| **`VOLATILE`** (por defecto) | Puede devolver resultados distintos en cada llamada o tener **efectos secundarios** (modificar datos) | Ninguna suposición: se evalúa en **cada fila**, cada vez | `random()`, `nextval()`, `clock_timestamp()`, funciones que hacen `INSERT`/`UPDATE` |

Consecuencias prácticas:

- `WHERE fecha > now() - interval '1 day'` puede usar un índice sobre `fecha` porque `now()` es `STABLE`: se calcula una vez y se usa como valor de búsqueda.
- `WHERE fecha > clock_timestamp() - interval '1 day'` **no** puede usar el índice de la misma forma, porque `clock_timestamp()` es `VOLATILE`.
- Una función propia que **solo calcula** pero se deja con la volatilidad por defecto (`VOLATILE`) impide optimizaciones: no se puede usar en un índice, no se puede integrar en línea, impide integrar CTE ([S5D4](S5D4_CTE.md), sección 4.5) y se evalúa en cada fila.

El riesgo contrario es **más grave**: declarar `IMMUTABLE` una función que no lo es.

### 2.6. El peligro de una falsa inmutabilidad

PostgreSQL **confía** en lo que se declara y no verifica la volatilidad real. Declarar `IMMUTABLE` una función que no lo es produce errores silenciosos:

- **Índices corruptos lógicamente:** si un índice de expresión usa una función "inmutable" cuyo resultado cambia (porque lee una tabla, o depende de la zona horaria o del idioma), las entradas del índice quedan con valores antiguos. Las búsquedas por índice devuelven resultados distintos que los recorridos completos.
- **Resultados congelados en planes:** si la función se llama con constantes, el planificador puede calcular su valor **al planificar** y guardarlo en un plan reutilizado; cambios posteriores de los datos no se reflejan.
- **Restauraciones fallidas:** una función `IMMUTABLE` que consulta tablas, usada en un índice de expresión, puede fallar al restaurar un volcado, porque la tabla consultada puede no estar cargada todavía.

Ejemplos de funciones que **no** son inmutables aunque lo parezcan:

| Función | Por qué no es `IMMUTABLE` |
| --- | --- |
| `to_char(fecha, 'Month')` | Depende de `lc_time` (idioma de los nombres de mes) |
| Conversión de `timestamptz` a texto o a `date` | Depende de la zona horaria de la sesión (`TimeZone`) |
| `lower()` / `upper()` con algunos proveedores de collation | Pueden cambiar tras actualizar la biblioteca de collation del sistema operativo |
| Una función que lee una tabla de parámetros | Los datos de la tabla pueden cambiar |

### 2.7. Tratamiento de NULL: `STRICT`

| Atributo | Comportamiento |
| --- | --- |
| `CALLED ON NULL INPUT` (por defecto) | La función se ejecuta normalmente aunque algún argumento sea NULL |
| `RETURNS NULL ON NULL INPUT` / **`STRICT`** | Si **algún** argumento es NULL, la función **no se ejecuta** y el resultado es NULL directamente |

`STRICT` evita tener que tratar los NULL dentro de la función y ahorra la llamada. Pero hay una consecuencia importante: una función SQL **`STRICT`** no puede integrarse en línea en algunos casos (sección 4.3), lo que puede **empeorar** el rendimiento de funciones SQL sencillas.

---

## 3. Arquitectura y componentes

### 3.1. El catálogo `pg_proc`

Cada función (y cada procedimiento, agregado y función de ventana) es una fila de **`pg_proc`**:

| Columna | Contenido |
| --- | --- |
| `proname`, `pronamespace` | Nombre y esquema |
| `proargtypes`, `proallargtypes`, `proargmodes`, `proargnames` | Tipos, modos y nombres de los argumentos |
| `prorettype`, `proretset` | Tipo de retorno y si devuelve un conjunto |
| `prolang` | Lenguaje (referencia a `pg_language`) |
| `prokind` | `f` función, `p` procedimiento, `a` agregado, `w` función de ventana |
| `provolatile` | `i` inmutable, `s` estable, `v` volátil |
| `proisstrict` | `STRICT` |
| `proparallel` | `s` seguro, `r` restringido, `u` inseguro |
| `prosecdef` | `SECURITY DEFINER` |
| `proleakproof` | `LEAKPROOF` |
| `procost`, `prorows` | Costo estimado por llamada y filas estimadas (para SRF) |
| `proconfig` | Parámetros fijados con `SET` |
| `prosrc` | Cuerpo como texto (funciones con cuerpo entre comillas) o símbolo C |
| `prosqlbody` | Cuerpo analizado (funciones SQL con cuerpo estándar, 14+) |
| `proacl` | Privilegios |

Funciones de ayuda: `pg_get_functiondef(oid)` (definición completa como `CREATE OR REPLACE FUNCTION`), `pg_get_function_arguments(oid)`, `pg_get_function_result(oid)`. En `psql`: `\df+ nombre` y `\sf nombre`.

### 3.2. Dos formas de guardar el cuerpo de una función SQL

Desde PostgreSQL 14 existen dos formas de escribir una función en lenguaje SQL, con diferencias importantes:

| Aspecto | Cuerpo como cadena (`AS $$ ... $$`) | Cuerpo estándar (`RETURN ...` / `BEGIN ATOMIC ... END`) |
| --- | --- | --- |
| Almacenamiento | Texto en `prosrc` | Árbol analizado en `prosqlbody` |
| Momento de análisis | Al **ejecutar** (con comprobación básica al crear, desactivable con `check_function_bodies`) | Al **crear** la función |
| Dependencias | **No** se registran: se pueden eliminar o renombrar tablas que usa la función y solo se descubrirá al ejecutarla | **Sí** se registran en `pg_depend`, como en las vistas |
| Resolución de nombres | En cada ejecución, según el `search_path` vigente | Fijada al crear la función |
| Portabilidad | Sintaxis de PostgreSQL | Sintaxis del estándar SQL |

El cuerpo estándar se comporta como una **vista**: más seguro frente a cambios de esquema y frente a manipulaciones del `search_path`, pero también más rígido (no se pueden eliminar los objetos de los que depende sin eliminar la función). Las funciones en PL/pgSQL y otros lenguajes siempre guardan su cuerpo como texto.

### 3.3. Seguridad: `SECURITY INVOKER` y `SECURITY DEFINER`

| Atributo | Privilegios con los que se ejecuta |
| --- | --- |
| **`SECURITY INVOKER`** (por defecto) | Los del **usuario que llama** a la función |
| **`SECURITY DEFINER`** | Los del **propietario** de la función |

`SECURITY DEFINER` es el mecanismo para dar a un usuario la capacidad de hacer **algo concreto** sin darle privilegios generales: por ejemplo, permitir que una aplicación registre un pago llamando a `registrar_pago()`, sin concederle `INSERT` sobre la tabla de pagos. Es equivalente, en concepto, a los programas con *setuid* en Unix.

Riesgo principal: **secuestro del `search_path`**. Dentro de una función `SECURITY DEFINER`, un nombre no calificado (`pago`, `lower()`, el operador `=`) se resuelve según el `search_path` de la sesión del **llamante**. Un usuario malintencionado puede crear en un esquema que controle un objeto con el mismo nombre (una tabla `pago` o una función `lower(text)`) y hacer que la función, que se ejecuta con privilegios elevados, use **su** objeto. La protección es fijar el `search_path` en la propia función:

```sql
CREATE FUNCTION registrar_pago(...) ...
SECURITY DEFINER
SET search_path = pg_catalog, pagos, pg_temp;   -- pg_temp al final
```

Y, como práctica complementaria, **calificar** con el esquema los objetos usados dentro de la función.

### 3.4. Privilegios sobre funciones

- Para ejecutar una función hace falta el privilegio **`EXECUTE`**.
- **Por defecto, `EXECUTE` se concede a `PUBLIC`** (a todos los usuarios) al crear la función. Para funciones sensibles (especialmente `SECURITY DEFINER`), hay que **revocarlo** explícitamente y concederlo solo a los roles adecuados.
- `ALTER DEFAULT PRIVILEGES ... REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC` cambia el comportamiento para las funciones que se creen en adelante en un esquema o por un rol.
- Para **crear** funciones en un esquema hace falta `CREATE` en el esquema; desde PostgreSQL 15, el esquema `public` ya **no** concede `CREATE` a todos los usuarios por defecto.
- Para crear funciones en un lenguaje hace falta `USAGE` sobre el lenguaje (los lenguajes sin confianza, solo superusuarios).

### 3.5. Atributos para el optimizador: `COST`, `ROWS`, `PARALLEL`, `LEAKPROOF`, `SUPPORT`

| Atributo | Uso |
| --- | --- |
| **`COST n`** | Costo estimado de una llamada, en unidades de `cpu_operator_cost` (por defecto 1 para funciones C/internas, 100 para el resto). El optimizador lo usa para decidir el **orden** de evaluación de los filtros: evalúa primero las condiciones baratas |
| **`ROWS n`** | Número estimado de filas que devuelve una función de conjunto (por defecto **1000**). Una estimación errónea desvía los planes de los joins con la función |
| **`PARALLEL SAFE`** | La función puede ejecutarse en procesos trabajadores paralelos |
| **`PARALLEL RESTRICTED`** | Puede ejecutarse en consultas paralelas, pero solo en el proceso líder |
| **`PARALLEL UNSAFE`** (por defecto) | Su presencia **impide** que la consulta se ejecute en paralelo |
| **`LEAKPROOF`** | Garantiza que la función no revela información sobre sus argumentos (ni siquiera en mensajes de error). Permite usarla antes que los filtros de vistas `security_barrier` y de políticas RLS ([S6D4](S6D4_VISTAS.md), sección 5.3). Solo un superusuario puede declararla |
| **`SUPPORT funcion`** | Función de soporte, escrita en C, que da al planificador información específica (por ejemplo, estimaciones de selectividad o filas, o transformaciones de la llamada) |

El valor por defecto `PARALLEL UNSAFE` merece atención: una sola función propia sin marcar en la lista del `SELECT` o en el `WHERE` puede **impedir el paralelismo** de una consulta analítica grande. Una función que no modifica datos, no usa variables de sesión ni secuencias y no accede a tablas temporales normalmente puede marcarse `PARALLEL SAFE`.

### 3.6. Parámetros de configuración por función: `SET`

La cláusula `SET` fija un parámetro de configuración **mientras se ejecuta la función** y lo restaura al terminar:

```sql
CREATE FUNCTION informe_pesado() ...
SET work_mem = '256MB'
SET statement_timeout = '5min';
```

Se usa para `search_path` (seguridad), memoria de trabajo para funciones con consultas analíticas, zona horaria o formato de fechas. Efecto secundario a considerar: una función con cláusula `SET` **no puede integrarse en línea** (sección 4.3).

---

## 4. Funcionamiento interno

### 4.1. Resolución de la llamada: sobrecarga

PostgreSQL permite **varias funciones con el mismo nombre** y distintos tipos de argumentos (**sobrecarga**, *overloading*). La firma de una función es su nombre **más los tipos de sus argumentos de entrada**; el tipo de retorno no forma parte de ella.

Al encontrar una llamada `f(x, y)`, el motor:

1. Busca las funciones llamadas `f` en los esquemas del `search_path` (en orden).
2. Descarta las que no admiten ese número de argumentos (considerando valores por defecto y `VARIADIC`).
3. Prefiere la que coincide **exactamente** con los tipos de los argumentos.
4. Si no hay coincidencia exacta, considera las conversiones **implícitas** posibles y aplica reglas de preferencia por categorías de tipos.
5. Si queda más de una candidata igualmente buena, falla con `function f(...) is not unique`; si no queda ninguna, con `function f(...) does not exist`.

Problemas frecuentes:

- Literales sin tipo (`'2026-12-10'`) que encajan con varias sobrecargas.
- Sobrecargas con valores por defecto que vuelven **ambiguas** llamadas que antes funcionaban.
- `CREATE OR REPLACE FUNCTION` con **otros tipos** de argumento **no reemplaza**: crea una **nueva** sobrecarga, y la versión anterior sigue existiendo. Es una fuente habitual de confusión en los despliegues.

### 4.2. Llamada a una función: el *function manager*

Cada llamada a una función pasa por el **gestor de funciones** (*fmgr*): prepara los argumentos, comprueba `STRICT`, invoca al manejador del lenguaje y recoge el resultado. Según el lenguaje:

- **C / internal:** llamada directa a código compilado. Costo mínimo.
- **SQL (no integrada):** el ejecutor analiza y planifica las sentencias del cuerpo (con caché por llamada o por sesión según el caso) y las ejecuta.
- **PL/pgSQL:** el intérprete de PL/pgSQL ejecuta el cuerpo; las sentencias SQL internas se preparan y sus planes se cachean por sesión ([S7D2](S7D2_PLPGSQL.md)).
- **PL/Python, PL/Perl...:** se llama al intérprete del lenguaje, con conversión de tipos en cada argumento y resultado.

El costo de **llamar** a una función se paga **por fila** cuando la función aparece en una consulta que procesa muchas filas. Una función PL/pgSQL trivial llamada sobre diez millones de filas añade diez millones de entradas y salidas al intérprete. Por eso, para cálculos sencillos por fila, las funciones **SQL integrables** o las expresiones directas son mucho más eficientes.

### 4.3. Integración en línea de funciones SQL

El planificador puede **sustituir** la llamada a una función SQL por **su cuerpo** (*inlining*), como si se hubiera escrito la expresión directamente. Esto elimina el costo de la llamada y, sobre todo, permite al optimizador **ver dentro** de la función: usar índices, reordenar condiciones, estimar con estadísticas.

Hay dos casos:

**Funciones escalares** (devuelven un valor): se integran si, entre otras condiciones:

- Están escritas en `LANGUAGE SQL` y su cuerpo es un único `SELECT expresion` sin `FROM` (o un cuerpo `RETURN expresion`).
- No son `SECURITY DEFINER` ni tienen cláusulas `SET`.
- No son `VOLATILE` si la expresión resultante no lo es, y la expresión no se vuelve más volátil que la función declarada.
- Si son `STRICT`, la expresión debe garantizar el mismo comportamiento ante NULL.
- Cada argumento se usa de forma que la sustitución no cambie el resultado (por ejemplo, argumentos volátiles usados más de una vez lo impiden).

**Funciones de tabla** (`RETURNS SETOF` / `RETURNS TABLE`) usadas en el `FROM`: se integran si su cuerpo es un único `SELECT`, son `STABLE` o `IMMUTABLE` (no `VOLATILE`), no son `STRICT`, no son `SECURITY DEFINER` ni tienen `SET`. Una vez integrada, la función se comporta como una **vista con parámetros**: los filtros de la consulta externa pueden llegar a las tablas de la función y usar sus índices.

```sql
-- Función de tabla integrable: se comporta como una vista parametrizada
CREATE FUNCTION pedidos_de_cliente(p_cliente bigint)
RETURNS SETOF pedido
LANGUAGE SQL STABLE
AS $$ SELECT * FROM pedido WHERE cliente_id = p_cliente $$;

SELECT * FROM pedidos_de_cliente(4711) WHERE estado = 'PAGADO';
-- El planificador ve: SELECT * FROM pedido WHERE cliente_id = 4711 AND estado = 'PAGADO'
```

Si la misma función se declarara `VOLATILE` (el valor por defecto) o en PL/pgSQL, el planificador la trataría como una **caja negra**: ejecutaría la función completa, materializaría sus filas (con una estimación fija de `ROWS 1000`) y luego aplicaría el filtro `estado = 'PAGADO'` sobre el resultado.

### 4.4. Funciones que devuelven conjuntos: ejecución

Una función de conjunto **no integrada** se ejecuta en el plan con un nodo **`Function Scan`**:

- Para funciones en lenguaje SQL no integradas y la mayoría de las de PL/pgSQL, el resultado completo se acumula en un **tuplestore** (memoria hasta `work_mem`, luego disco) antes de entregarse a la consulta; no se consumen filas "a medida que se producen".
- El planificador usa el atributo **`ROWS`** como estimación de cuántas filas devuelve (1000 por defecto). Si la función devuelve normalmente 5 filas o 5 millones, conviene declararlo.
- Las funciones de conjunto en la **lista del `SELECT`** (`SELECT generate_series(1, 3)`) son una extensión de PostgreSQL con semántica particular (desde la versión 10, se ejecutan con un nodo `ProjectSet`); la forma recomendada es usarlas en el `FROM`, con `LATERAL` si dependen de otras tablas.

### 4.5. Funciones y transacciones

- Una función se ejecuta **dentro de la transacción** de la sentencia que la llama. Todo lo que modifica se confirma o revierte con esa transacción.
- Una función **no puede** ejecutar `COMMIT` ni `ROLLBACK`. Para controlar transacciones desde el servidor se usan **procedimientos** (`CREATE PROCEDURE`, `CALL`), desde PostgreSQL 11 ([S7D3](S7D3_PROCEDIMIENTOS.md)).
- Si la función produce un error no capturado, la **sentencia** que la llamó falla y, con ella, la transacción queda abortada ([S4D5](S4D5_TRANSACCIONES_BASICAS.md)).
- Las sentencias dentro de una función ven los datos según el nivel de aislamiento de la transacción y, en funciones `VOLATILE`, ven también los cambios hechos por sentencias anteriores de la misma función. Las funciones `STABLE` e `IMMUTABLE` usan la instantánea de la sentencia que las llama, por lo que **no ven** cambios hechos durante esa sentencia (y no deben hacer cambios).

### 4.6. Funciones en índices, columnas generadas y restricciones

| Uso | Requisito de volatilidad | Motivo |
| --- | --- | --- |
| **Índice de expresión** (`CREATE INDEX ... ON t (f(col))`) | `IMMUTABLE` | El valor indexado debe ser siempre el mismo para la misma fila |
| **Índice parcial** (`WHERE f(col)`) | `IMMUTABLE` | Igual |
| **Columna generada** (`GENERATED ALWAYS AS (f(col)) STORED`) | `IMMUTABLE` | Se calcula al escribir y se guarda |
| **Restricción `CHECK`** | Se asume inmutable (no se verifica) | Una función no determinista deja datos que dejan de cumplir la regla ([S4D4](S4D4_RESTRICCIONES.md), sección 3.2) |
| **Clave de particionamiento** con expresión | `IMMUTABLE` | La fila debe ir siempre a la misma partición |

PostgreSQL 18 añade columnas generadas **virtuales** (calculadas al leer, no almacenadas), que pasan a ser el tipo por defecto; también exigen expresiones inmutables.

### 4.7. Volcado, restauración y `search_path`

Desde las versiones de seguridad publicadas en 2018 (10.3 y equivalentes), `pg_dump` y `pg_restore` ejecutan la restauración con un **`search_path` vacío** (solo `pg_catalog`), para impedir ataques de secuestro de nombres durante la restauración. Consecuencia: una función usada en un **índice de expresión**, en una **columna generada** o en una restricción, que dentro de su cuerpo usa nombres **no calificados** (`SELECT ... FROM tabla_parametros`, o una función de un esquema no estándar), **falla durante la restauración** porque no encuentra esos objetos.

Las soluciones son calificar los nombres dentro del cuerpo (`esquema.tabla`), fijar `SET search_path` en la función, o usar el cuerpo SQL estándar (que resuelve los nombres al crear la función).

---

## 5. Conceptos técnicos importantes

### 5.1. Categorías de funciones del sistema

PostgreSQL incluye miles de funciones. Las categorías que el DBA usa con más frecuencia:

| Categoría | Ejemplos |
| --- | --- |
| Matemáticas y texto | `round`, `abs`, `length`, `substring`, `regexp_replace`, `format`, `concat_ws` |
| Fecha y hora | `now`, `current_date`, `date_trunc`, `extract`, `age`, `make_interval`, `generate_series` |
| Condicionales | `coalesce`, `nullif`, `greatest`, `least` |
| JSON | `jsonb_build_object`, `jsonb_path_query`, `json_agg`, `jsonb_set` |
| Información del sistema | `current_user`, `version()`, `pg_backend_pid()`, `current_setting()`, `has_table_privilege()` |
| Administración | `pg_size_pretty`, `pg_relation_size`, `pg_total_relation_size`, `pg_database_size`, `pg_cancel_backend`, `pg_terminate_backend`, `pg_reload_conf`, `pg_switch_wal` |
| Bloqueos y actividad | `pg_blocking_pids`, `pg_stat_get_activity`, `pg_try_advisory_lock` |
| Catálogo | `pg_get_viewdef`, `pg_get_functiondef`, `pg_get_indexdef`, `pg_get_constraintdef`, `obj_description` |

Varias funciones de administración (`pg_terminate_backend`, `pg_reload_conf`, lectura de archivos del servidor) están restringidas a superusuarios o a **roles predefinidos** (`pg_signal_backend`, `pg_read_server_files`, `pg_monitor`...), lo que permite delegar tareas sin conceder el rol de superusuario.

### 5.2. Agregados y funciones de ventana propios

Con `CREATE AGGREGATE`, PostgreSQL permite definir **agregados** propios a partir de funciones:

- Una **función de transición** (`SFUNC`) que actualiza un estado con cada fila.
- Opcionalmente, una **función final** (`FINALFUNC`), una **función de combinación** (`COMBINEFUNC`, necesaria para la agregación **paralela**), y funciones de **transición inversa** (`MSFUNC`/`MINVFUNC`) para el modo de agregado móvil en ventanas ([S6D1](S6D1_WINDOW_FUNCTIONS.md), sección 4.2).

Cualquier agregado (propio o del sistema) puede usarse también como función de ventana con `OVER`.

### 5.3. Funciones y extensiones

Las funciones relacionadas suelen distribuirse como **extensiones** (`CREATE EXTENSION`): un conjunto versionado de funciones, tipos, operadores y tablas que se instala, actualiza (`ALTER EXTENSION ... UPDATE`) y elimina como una unidad. Ejemplos: `pg_stat_statements`, `pgcrypto`, `pg_trgm`, `postgis`, `uuid-ossp`. El DBA:

- Controla qué extensiones pueden instalarse (en servicios gestionados, solo una lista aprobada).
- Verifica la **compatibilidad** de las extensiones antes de actualizar la versión de PostgreSQL: las extensiones con código C deben compilarse para la nueva versión.
- Gestiona su actualización tras instalar nuevas versiones de los paquetes.

### 5.4. Monitoreo de funciones

Por defecto, la ejecución de funciones es poco visible:

| Herramienta | Qué aporta | Configuración |
| --- | --- | --- |
| **`pg_stat_user_functions`** | Número de llamadas, tiempo total y tiempo propio (sin funciones anidadas) por función | `track_functions = 'pl'` (solo lenguajes procedurales) o `'all'` (incluye SQL y C); por defecto `none` |
| **`pg_stat_statements`** | Estadísticas de las sentencias SQL ejecutadas **dentro** de las funciones | `pg_stat_statements.track = 'all'` (por defecto `top`, solo las sentencias de nivel superior) |
| **`auto_explain`** | Planes de las consultas lentas, incluidas las internas | `auto_explain.log_nested_statements = on` |
| **`EXPLAIN (ANALYZE, VERBOSE)`** | Tiempo del `Function Scan` y, para funciones integradas, el plan real de su cuerpo | — |

Sin esta configuración, una consulta que llama a una función lenta aparece en `pg_stat_statements` solo como "una sentencia lenta", sin detalle de qué sentencia interna consume el tiempo.

### 5.5. Funciones en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 8) |
| --- | --- | --- |
| Lenguajes | SQL, PL/pgSQL, C, PL/Python, PL/Perl, etc. | PL/SQL, Java, C externo, SQL (macros SQL en 21c+/19.x) |
| Organización | Funciones sueltas por esquema; extensiones | Funciones sueltas y **paquetes** (especificación + cuerpo) |
| Volatilidad declarada | `IMMUTABLE` / `STABLE` / `VOLATILE` | `DETERMINISTIC` (equivale aproximadamente a inmutable), `PARALLEL_ENABLE`, `RESULT_CACHE` |
| Seguridad | `SECURITY INVOKER` / `DEFINER` (por defecto invoker) | `AUTHID CURRENT_USER` / `DEFINER` (por defecto **definer**) |
| Privilegio de ejecución por defecto | `EXECUTE` a `PUBLIC` | Solo el propietario; hay que conceder `EXECUTE` explícitamente |
| Control de transacciones dentro | No (solo procedimientos) | Sí, en funciones y procedimientos (con restricciones si se llaman desde SQL) |
| Estado de validez | Sin estado (salvo cuerpo SQL estándar con dependencias) | `VALID` / `INVALID`, recompilación |

Dos diferencias destacadas para quien migra entre motores: el **valor por defecto de seguridad** es opuesto (PostgreSQL ejecuta con los privilegios del llamante; Oracle, del propietario), y PostgreSQL concede `EXECUTE` a todos por defecto.

---

## 6. Ejemplos ilustrativos

### 6.1. Función escalar SQL integrable

```sql
CREATE FUNCTION importe_con_iva(base NUMERIC, tasa NUMERIC DEFAULT 0.19)
RETURNS NUMERIC
LANGUAGE SQL
IMMUTABLE
PARALLEL SAFE
RETURN round(base * (1 + tasa), 2);

SELECT pedido_id, importe_con_iva(total) FROM pedido;
```

`IMMUTABLE` y `PARALLEL SAFE` son correctos: el resultado depende solo de los argumentos. Al no ser `STRICT`, ni `SECURITY DEFINER`, ni tener `SET`, el planificador la integra: el plan muestra directamente `round((total * 1.19), 2)` en lugar de una llamada a la función.

### 6.2. Función de tabla como vista parametrizada

```sql
CREATE FUNCTION ventas_periodo(p_desde date, p_hasta date)
RETURNS TABLE (cliente_id bigint, pedidos bigint, importe numeric)
LANGUAGE SQL
STABLE
PARALLEL SAFE
AS $$
    SELECT p.cliente_id, count(*), sum(p.total)
    FROM   pedido p
    WHERE  p.fecha >= p_desde AND p.fecha < p_hasta
    GROUP  BY p.cliente_id
$$;

SELECT v.*, c.nombre
FROM   ventas_periodo(DATE '2026-11-01', DATE '2026-12-01') v
JOIN   cliente c ON c.cliente_id = v.cliente_id
WHERE  v.importe > 10000;
```

Al ser `STABLE` y de un solo `SELECT`, se integra: el filtro por fechas usa el índice de `pedido (fecha)` y el join con `cliente` se planifica junto con la agregación, con las estimaciones reales de las tablas.

### 6.3. Comparación de planes: integrada frente a caja negra

```sql
-- Misma lógica, declarada VOLATILE (por defecto) en PL/pgSQL
CREATE FUNCTION ventas_periodo_pl(p_desde date, p_hasta date)
RETURNS TABLE (cliente_id bigint, pedidos bigint, importe numeric)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT p.cliente_id, count(*), sum(p.total)
    FROM   pedido p
    WHERE  p.fecha >= p_desde AND p.fecha < p_hasta
    GROUP  BY p.cliente_id;
END;
$$;
```

```text
-- Plan con la versión PL/pgSQL (ilustrativo)
Hash Join  (rows=333)
  Hash Cond: (v.cliente_id = c.cliente_id)
  ->  Function Scan on ventas_periodo_pl v  (rows=333)    ← estimación derivada de ROWS 1000 y el filtro
        Filter: (importe > 10000)
  ->  Hash
        ->  Seq Scan on cliente c
```

La función se ejecuta completa, su resultado se acumula en memoria, y el planificador solo sabe que "devuelve unas 1000 filas". Para lógica que cabe en una sola consulta, la versión SQL integrable es preferible.

### 6.4. Función `SECURITY DEFINER` segura

```sql
-- La aplicación no tiene privilegios sobre pagos.pago; solo puede llamar a esta función
CREATE FUNCTION pagos.registrar_pago(p_pedido bigint, p_monto numeric)
RETURNS bigint
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
DECLARE
    v_id bigint;
BEGIN
    IF p_monto <= 0 THEN
        RAISE EXCEPTION 'El monto debe ser positivo: %', p_monto;
    END IF;

    INSERT INTO pagos.pago (pedido_id, monto, registrado_por, fecha)
    VALUES (p_pedido, p_monto, session_user, now())
    RETURNING pago_id INTO v_id;

    RETURN v_id;
END;
$$;

REVOKE EXECUTE ON FUNCTION pagos.registrar_pago(bigint, numeric) FROM PUBLIC;
GRANT  EXECUTE ON FUNCTION pagos.registrar_pago(bigint, numeric) TO rol_app_cobros;
```

Elementos de seguridad:

- `SET search_path = pg_catalog, pg_temp` impide el secuestro de nombres; los objetos propios se califican con el esquema (`pagos.pago`).
- `session_user` registra el usuario **real** de la sesión (dentro de una función `SECURITY DEFINER`, `current_user` devuelve el **propietario** de la función).
- `REVOKE ... FROM PUBLIC` elimina el privilegio concedido por defecto; solo `rol_app_cobros` puede llamarla.
- La validación del monto ocurre dentro de la función, que es la única vía de escritura.

### 6.5. Índice de expresión con una función inmutable

```sql
-- Normalizar documentos de identidad (quitar puntos, guiones y espacios; mayúsculas)
CREATE FUNCTION normalizar_documento(doc text)
RETURNS text
LANGUAGE SQL
IMMUTABLE STRICT PARALLEL SAFE
RETURN upper(regexp_replace(doc, '[^0-9A-Za-z]', '', 'g'));

CREATE INDEX ix_cliente_doc_norm ON cliente (normalizar_documento(documento));

-- La búsqueda usa el índice si se escribe con la misma expresión
SELECT * FROM cliente WHERE normalizar_documento(documento) = normalizar_documento('12.345.678-K');
```

La función es realmente inmutable (solo transforma su argumento). Si en el futuro se cambia su lógica con `CREATE OR REPLACE`, el índice **no** se recalcula automáticamente: hay que **reconstruirlo** (`REINDEX`), porque sus entradas se calcularon con la versión anterior.

### 6.6. Sobrecarga y `CREATE OR REPLACE`

```sql
CREATE FUNCTION buscar_cliente(p_id integer) RETURNS SETOF cliente ...;

-- Más tarde, alguien "cambia" el tipo del argumento:
CREATE OR REPLACE FUNCTION buscar_cliente(p_id bigint) RETURNS SETOF cliente ...;

-- Resultado: ahora existen DOS funciones
SELECT oid::regprocedure FROM pg_proc WHERE proname = 'buscar_cliente';
--  buscar_cliente(integer)
--  buscar_cliente(bigint)
```

`CREATE OR REPLACE` solo reemplaza una función con **la misma firma**. Para cambiar los tipos de los argumentos hay que **eliminar** la versión anterior (`DROP FUNCTION buscar_cliente(integer)`). Las sobrecargas olvidadas pueden hacer que las llamadas con literales resuelvan a la versión antigua.

### 6.7. Inventario de funciones con atributos de riesgo

```sql
-- Funciones SECURITY DEFINER sin search_path fijado, ejecutables por PUBLIC
SELECT p.oid::regprocedure                                   AS funcion,
       pg_get_userbyid(p.proowner)                           AS propietario,
       p.proconfig                                           AS configuracion,
       has_function_privilege('public', p.oid, 'EXECUTE')    AS publica
FROM   pg_proc p
JOIN   pg_namespace n ON n.oid = p.pronamespace
WHERE  p.prosecdef
AND    n.nspname NOT IN ('pg_catalog', 'information_schema')
AND    (p.proconfig IS NULL
        OR NOT EXISTS (SELECT 1 FROM unnest(p.proconfig) c WHERE c LIKE 'search_path=%'));
```

```sql
-- Funciones propias que impiden el paralelismo o tienen volatilidad por defecto
SELECT p.oid::regprocedure, p.provolatile, p.proparallel, l.lanname
FROM   pg_proc p
JOIN   pg_namespace n ON n.oid = p.pronamespace
JOIN   pg_language  l ON l.oid = p.prolang
WHERE  n.nspname NOT IN ('pg_catalog', 'information_schema')
AND    p.prokind = 'f'
AND    (p.provolatile = 'v' OR p.proparallel = 'u')
ORDER  BY 1;
```

La primera consulta forma parte de una **auditoría de seguridad** básica; la segunda, de una revisión de rendimiento (no todas las funciones listadas están mal: las que modifican datos deben ser volátiles, pero conviene revisarlas una a una).

### 6.8. Estadísticas de ejecución de funciones

```sql
-- Requiere track_functions = 'pl' o 'all'
SELECT schemaname, funcname, calls,
       round(total_time::numeric, 1)                 AS ms_total,
       round(self_time::numeric, 1)                  AS ms_propio,
       round((total_time / NULLIF(calls, 0))::numeric, 3) AS ms_por_llamada
FROM   pg_stat_user_functions
ORDER  BY total_time DESC
LIMIT  10;
```

`self_time` excluye el tiempo pasado en otras funciones llamadas desde esta; la diferencia con `total_time` indica cuánto tiempo se va en funciones anidadas.

---

## 7. Enfoque profesional DBA

- **Revisar los atributos de cada función** en los despliegues: volatilidad correcta (ni falsamente inmutable, ni innecesariamente volátil), `PARALLEL SAFE` cuando corresponda, `STRICT` consciente, `ROWS` realista en funciones de conjunto y `COST` en funciones costosas.
- **Auditar la seguridad:** funciones `SECURITY DEFINER` con `search_path` fijado y objetos calificados; revocar `EXECUTE` a `PUBLIC` en funciones sensibles; usar `ALTER DEFAULT PRIVILEGES` para que las funciones nuevas no queden públicas; controlar quién puede crear funciones y en qué esquemas; restringir los lenguajes sin confianza a superusuarios y evaluar su necesidad.
- **Preferir funciones SQL integrables** para cálculos sencillos y consultas parametrizadas, y reservar PL/pgSQL para lógica procedural real ([S7D2](S7D2_PLPGSQL.md)).
- **Gestionar las funciones usadas en índices y columnas generadas:** cualquier cambio de su lógica exige reconstruir los índices y recalcular las columnas; verificar que no dependen de configuración regional, zona horaria ni tablas.
- **Prevenir errores de restauración:** calificar nombres o fijar `search_path` en funciones usadas por índices de expresión, columnas generadas y restricciones; probar las restauraciones de los volcados.
- **Controlar las sobrecargas** en los despliegues: eliminar las versiones antiguas cuando cambia la firma, y revisar `pg_proc` en busca de duplicados.
- **Configurar la observabilidad:** `track_functions`, `pg_stat_statements.track = 'all'` y `auto_explain.log_nested_statements` en entornos donde la lógica en el servidor es relevante, considerando su sobrecosto.
- **Gestionar las extensiones** como componentes con versión: inventario, compatibilidad antes de actualizar PostgreSQL y actualización tras instalar nuevos paquetes.
- **Delegar tareas administrativas** mediante roles predefinidos (`pg_monitor`, `pg_signal_backend`, `pg_maintain`...) o funciones `SECURITY DEFINER` acotadas, en lugar de conceder el rol de superusuario.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Función que solo calcula, con volatilidad por defecto | Sin índices de expresión, sin integración, evaluación por fila, impide integrar CTE | Declarar `IMMUTABLE` o `STABLE` según corresponda |
| Función declarada `IMMUTABLE` que lee tablas o depende de la configuración | Índices lógicamente corruptos, resultados congelados, restauraciones fallidas | Declarar `STABLE`; nunca usarla en índices |
| Cambio de lógica de una función usada en un índice | Índice con valores antiguos | `REINDEX` tras el cambio |
| Funciones con `PARALLEL UNSAFE` por defecto en consultas analíticas | Consultas sin paralelismo | `PARALLEL SAFE` cuando sea correcto |
| Función de conjunto con `ROWS 1000` por defecto | Planes de join mal estimados | `ROWS` realista o función SQL integrable |
| `SECURITY DEFINER` sin `SET search_path` | Secuestro de nombres y escalada de privilegios | `SET search_path = pg_catalog, pg_temp` y nombres calificados |
| `EXECUTE` concedido a `PUBLIC` por defecto | Funciones sensibles ejecutables por cualquier usuario | `REVOKE ... FROM PUBLIC`; `ALTER DEFAULT PRIVILEGES` |
| `current_user` dentro de `SECURITY DEFINER` | Devuelve el propietario, no el usuario real | `session_user` para auditoría |
| Lenguajes sin confianza disponibles | Acceso al sistema operativo del servidor | Restringirlos; evaluar si son necesarios |
| `CREATE OR REPLACE` con otra firma | Se crea una sobrecarga adicional | `DROP` de la versión anterior |
| Funciones con cuerpo como cadena | Dependencias no registradas; errores descubiertos al ejecutar | Cuerpo SQL estándar (14+) cuando sea posible; pruebas tras cambios de esquema |
| Nombres no calificados en funciones usadas por índices | Fallos al restaurar con `search_path` vacío | Calificar nombres o fijar `search_path` |
| Función PL/pgSQL trivial llamada por millones de filas | Sobrecosto del intérprete por fila | Función SQL integrable o expresión directa |
| Intento de `COMMIT` dentro de una función | Error | Procedimientos ([S7D3](S7D3_PROCEDIMIENTOS.md)) |
| Lógica en funciones sin monitoreo configurado | Tiempo invisible en `pg_stat_statements` | `track_functions`, `pg_stat_statements.track = 'all'`, `auto_explain` |
| Migración desde Oracle | Valores por defecto opuestos de seguridad y privilegios | Revisar `SECURITY DEFINER` y privilegios de cada función migrada |

---

## 9. Resumen conceptual

- Una **función** de PostgreSQL recibe argumentos, ejecuta lógica en el servidor y devuelve un valor, una fila, un conjunto de filas o nada; se invoca desde SQL. Internamente, gran parte del motor (operadores, tipos, agregados, triggers) se construye con funciones.
- Pueden escribirse en **SQL**, **PL/pgSQL**, **C** y otros lenguajes; los lenguajes **sin confianza** (sufijo `u`, y C) dan acceso al sistema operativo y solo los superusuarios pueden usarlos.
- Los argumentos pueden ser `IN`, `OUT`, `INOUT` o `VARIADIC`, con valores por defecto y notación con nombre (`=>`). Las funciones pueden devolver escalares, filas, `SETOF`, `TABLE` o tipos polimórficos.
- La **volatilidad** (`IMMUTABLE`, `STABLE`, `VOLATILE`) indica al optimizador qué puede suponer: los índices de expresión y columnas generadas exigen `IMMUTABLE`; una falsa inmutabilidad corrompe resultados e índices; una volatilidad innecesaria impide optimizaciones.
- **`STRICT`** devuelve NULL sin ejecutar si algún argumento es NULL. **`PARALLEL SAFE`** permite el paralelismo (el valor por defecto lo impide). **`COST`** y **`ROWS`** guían al planificador. **`LEAKPROOF`** permite usar la función antes de los filtros de seguridad.
- Las funciones **SQL** sencillas pueden **integrarse en línea**: la llamada se sustituye por su cuerpo y el optimizador la optimiza como parte de la consulta. Las funciones de tabla integradas actúan como **vistas con parámetros**. PL/pgSQL, `VOLATILE`, `SECURITY DEFINER` y `SET` lo impiden.
- **`SECURITY DEFINER`** ejecuta con los privilegios del propietario; exige fijar `search_path` y calificar los nombres. `EXECUTE` se concede a **`PUBLIC`** por defecto.
- Las funciones se ejecutan dentro de la transacción del llamante y **no pueden** hacer `COMMIT`; para eso existen los **procedimientos**.
- `CREATE OR REPLACE` solo reemplaza la misma **firma**; cambiar los tipos crea una **sobrecarga**.
- El cuerpo **SQL estándar** (14+) registra dependencias y fija la resolución de nombres al crear la función; el cuerpo como cadena se resuelve en cada ejecución.
- El DBA audita atributos, seguridad y privilegios, configura el monitoreo de funciones y gestiona su impacto en índices, restauraciones, extensiones y migraciones.

---

## Referencias y documentación oficial

- [PostgreSQL — Server Programming: User-Defined Functions](https://www.postgresql.org/docs/current/xfunc.html)
- [PostgreSQL — CREATE FUNCTION](https://www.postgresql.org/docs/current/sql-createfunction.html)
- [PostgreSQL — Query Language (SQL) Functions](https://www.postgresql.org/docs/current/xfunc-sql.html)
- [PostgreSQL — Function Volatility Categories](https://www.postgresql.org/docs/current/xfunc-volatility.html)
- [PostgreSQL — Function Overloading](https://www.postgresql.org/docs/current/xfunc-overload.html)
- [PostgreSQL — Type Conversion: Functions](https://www.postgresql.org/docs/current/typeconv-func.html)
- [PostgreSQL — Calling Functions (notación posicional y con nombre)](https://www.postgresql.org/docs/current/sql-syntax-calling-funcs.html)
- [PostgreSQL — Parallel Safety](https://www.postgresql.org/docs/current/parallel-safety.html)
- [PostgreSQL — Function Optimization Information (`SUPPORT`)](https://www.postgresql.org/docs/current/xfunc-optimization.html)
- [PostgreSQL — Writing SECURITY DEFINER Functions Safely](https://www.postgresql.org/docs/current/sql-createfunction.html#SQL-CREATEFUNCTION-SECURITY)
- [PostgreSQL — Procedural Languages (trusted y untrusted)](https://www.postgresql.org/docs/current/xplang.html)
- [PostgreSQL — `pg_proc` catalog](https://www.postgresql.org/docs/current/catalog-pg-proc.html)
- [PostgreSQL — Privileges (`EXECUTE`, `ALTER DEFAULT PRIVILEGES`)](https://www.postgresql.org/docs/current/ddl-priv.html)
- [PostgreSQL — CREATE AGGREGATE](https://www.postgresql.org/docs/current/sql-createaggregate.html)
- [PostgreSQL — Packaging Related Objects into an Extension](https://www.postgresql.org/docs/current/extend-extensions.html)
- [PostgreSQL — Functions and Operators (catálogo de funciones del sistema)](https://www.postgresql.org/docs/current/functions.html)
- [PostgreSQL — Cumulative Statistics: `pg_stat_user_functions`, `track_functions`](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL — Predefined Roles](https://www.postgresql.org/docs/current/predefined-roles.html)
- [PostgreSQL — CVE-2018-1058: protección del `search_path`](https://wiki.postgresql.org/wiki/A_Guide_to_CVE-2018-1058:_Protect_Your_Search_Path)

# PL/pgSQL avanzado

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** los fundamentos de PL/pgSQL (estructura de bloque, variables, `SELECT ... INTO`, control de flujo, devolución de resultados, intérprete, caché de planes, resolución de nombres, coste de cruzar la frontera con SQL) se estudiaron en [S7D2](S7D2_PLPGSQL.md); las funciones y sus atributos en [S7D1](S7D1_FUNCIONES_POSTGRESQL.md); los procedimientos y el control de transacciones en [S7D3](S7D3_PROCEDIMIENTOS.md); los disparadores en [S7D4](S7D4_TRIGGERS.md); y los errores y subtransacciones en [S7D5](S7D5_MANEJO_EXCEPCIONES.md). Este documento aborda PL/pgSQL **a escala profesional**: los **tipos compuestos, registros y arreglos** (incluida su representación expandida en memoria), los **tipos polimórficos** y las funciones `VARIADIC`, el tratamiento de **JSON** en PL/pgSQL, la **materialización** de las funciones que devuelven conjuntos, los **planes genéricos y personalizados** de las sentencias internas, el **estado de sesión** sin paquetes (variables de configuración propias), las notificaciones con `pg_notify`, la **organización del código** (esquemas como sustituto de paquetes, extensiones, versionado y despliegue), y el **ciclo de calidad**: análisis estático con `plpgsql_check`, perfilado, depuración y pruebas unitarias con pgTAP. Los **cursores** se estudian en [S12D2](S12D2_CURSORES.md), el **SQL dinámico** en [S12D3](S12D3_SQL_DINAMICO.md), el **PL/SQL avanzado** en [S12D4](S12D4_PLSQL_AVANZADO.md) y el **procesamiento masivo** en [S12D5](S12D5_BULK_PROCESSING.md). Motor de referencia: **PostgreSQL** 17 (con notas sobre la 18), con comparaciones puntuales con Oracle.

---

## 1. Introducción

Escribir una función PL/pgSQL que funcione es sencillo; mantener **cientos** de funciones, procedimientos y disparadores que forman la lógica de negocio de un sistema crítico es otra cosa. En ese escenario aparecen preguntas que los fundamentos no responden:

- ¿Cómo se manejan estructuras de datos complejas (registros, colecciones, documentos JSON) sin convertir cada función en un bucle lento?
- ¿Cómo se escribe una función que sirva para varios tipos de datos?
- ¿Por qué una función que devuelve millones de filas consume tanta memoria y disco temporal?
- ¿Por qué una sentencia dentro de una función va rápida las primeras cinco veces y después se vuelve lenta?
- PostgreSQL no tiene **paquetes**: ¿cómo se organiza el código, cómo se guarda el estado de sesión, cómo se versiona y despliega?
- ¿Cómo se detectan errores antes de producción (en PL/pgSQL, muchos errores solo aparecen al ejecutar), cómo se perfila una función lenta, cómo se prueban?

El DBA es a menudo quien **revisa, despliega, diagnostica y optimiza** este código, por lo que debe dominar tanto las capacidades avanzadas del lenguaje como sus herramientas de calidad.

---

## 2. Fundamentos y conceptos

### 2.1. Tipos compuestos y registros

| Tipo | Declaración | Estructura | Uso típico |
| --- | --- | --- | --- |
| **Tipo compuesto con nombre** | `CREATE TYPE direccion AS (calle text, ciudad text, cp text)` | Fija, definida en el catálogo | Parámetros y resultados estructurados, columnas compuestas |
| **Tipo fila de una tabla** | `v cliente%ROWTYPE` o simplemente `v cliente` | La de la tabla (cada tabla define un tipo compuesto con su nombre) | Leer y manipular una fila completa |
| **`record`** | `v record` | **Sin estructura** hasta que se le asigna una fila; puede cambiar en cada asignación | Recorrer consultas de estructura variable, resultados de SQL dinámico |
| **`%TYPE`** | `v cliente.limite_credito%TYPE` | El tipo de una columna o variable | Desacoplar el código de los tipos de las columnas |

Operaciones habituales con compuestos:

```sql
v_cli := ROW(1, 'ACME', 'NORTE')::cliente_resumen;   -- construcción
v_cli.region := 'SUR';                                -- asignación de un campo
SELECT * INTO v_fila FROM cliente WHERE id = 7;       -- fila completa
RETURN (v_fila).nombre;                               -- acceso a un campo de una expresión compuesta
```

Desde PostgreSQL 17, `%TYPE` y `%ROWTYPE` pueden declarar también **arreglos** (`v_ids cliente.id%TYPE[]`).

### 2.2. Arreglos

Los arreglos son la **colección** natural de PL/pgSQL (el equivalente aproximado a las colecciones de PL/SQL; [S8D1](S8D1_PLSQL_ORACLE.md)):

| Operación | Sintaxis |
| --- | --- |
| Literal y construcción | `ARRAY[1, 2, 3]`, `'{1,2,3}'::int[]` |
| Agregar desde una consulta | `SELECT array_agg(id ORDER BY id) INTO v_ids FROM ...` o `v_ids := ARRAY(SELECT id FROM ...)` |
| Acceso y asignación | `v_ids[1]`, `v_ids[i] := 10`, cortes `v_ids[2:5]` |
| Añadir | `v_ids := v_ids \|\| 4`, `array_append(v_ids, 4)` |
| Longitud | `cardinality(v_ids)`, `array_length(v_ids, 1)` |
| Recorrer | `FOREACH v_id IN ARRAY v_ids LOOP ... END LOOP;` (con `SLICE n` para recorrer subarreglos de un arreglo multidimensional) |
| Usar en SQL | `WHERE id = ANY (v_ids)`, `FROM unnest(v_ids) WITH ORDINALITY AS t(id, pos)` |
| Arreglos de compuestos | `v_lineas linea_pedido[]`; `unnest(v_lineas)` devuelve filas con sus columnas |

Los arreglos son el puente para pasar **conjuntos de datos** entre la aplicación y la base de una sola vez (un parámetro `bigint[]` en lugar de N llamadas) y entre PL/pgSQL y SQL (`= ANY`, `unnest`), lo que se aprovecha en el procesamiento masivo ([S12D5](S12D5_BULK_PROCESSING.md)).

### 2.3. Tipos polimórficos

Los **pseudotipos polimórficos** permiten escribir una función que sirva para varios tipos de datos; el tipo real se resuelve en cada llamada:

| Pseudotipo | Significado |
| --- | --- |
| `anyelement` | Cualquier tipo; todas las apariciones en una llamada deben ser del **mismo** tipo |
| `anyarray` | Cualquier arreglo; su tipo de elemento coincide con `anyelement` |
| `anynonarray`, `anyenum`, `anyrange`, `anymultirange` (14+) | Restricciones adicionales |
| **`anycompatible`**, `anycompatiblearray`, `anycompatiblerange`... (13+) | Como los anteriores, pero los argumentos se **convierten a un tipo común** (por ejemplo, `int` y `numeric` → `numeric`) en lugar de exigir el mismo tipo exacto |

Dentro de la función, `$0` o la variable de resultado tienen el tipo resuelto, y `pg_typeof()` permite consultarlo.

### 2.4. Funciones `VARIADIC`

Una función con un último parámetro `VARIADIC` acepta un número variable de argumentos, que recibe como arreglo:

```sql
CREATE FUNCTION primero_no_vacio(VARIADIC p_valores text[]) RETURNS text ...
SELECT primero_no_vacio(NULL, '', 'ACME', 'Otro');         -- recibe '{NULL,"",ACME,Otro}'
SELECT primero_no_vacio(VARIADIC ARRAY['a', 'b']);          -- pasar directamente un arreglo
```

Combinado con `anycompatible`, permite funciones genéricas como las del sistema (`concat`, `greatest`, `format`).

### 2.5. JSON en PL/pgSQL

Muchas funciones de base de datos actúan como **API** para las aplicaciones y reciben o devuelven JSON. `jsonb` ofrece funciones que evitan recorrer documentos a mano:

| Necesidad | Función |
| --- | --- |
| JSON → fila de un tipo | `jsonb_populate_record(NULL::cliente, p_doc)` |
| Arreglo JSON → conjunto de filas | `jsonb_populate_recordset(NULL::linea_pedido, p_doc -> 'lineas')`, `jsonb_to_recordset(...) AS t(col tipo, ...)` |
| Fila → JSON | `to_jsonb(v_fila)`, `row_to_json(...)` |
| Construir JSON | `jsonb_build_object(...)`, `jsonb_agg(...)`, `jsonb_object_agg(...)` |
| Extraer valores | `p_doc ->> 'campo'`, `p_doc #>> '{a,b}'`, `jsonb_path_query(...)` |
| Construcción y consultas SQL/JSON estándar | `JSON_OBJECT`, `JSON_ARRAYAGG` (16+); `JSON_TABLE`, `JSON_VALUE`, `JSON_QUERY`, `JSON_EXISTS` (17+) |

El patrón eficiente es **convertir el JSON en filas con una sola sentencia SQL** (`jsonb_to_recordset`, `JSON_TABLE`) e insertarlas en bloque, en lugar de recorrer el documento elemento a elemento en un bucle PL/pgSQL.

### 2.6. Estado de sesión sin paquetes

Oracle guarda estado de sesión en **variables de paquete** ([S8D4](S8D4_PACKAGES.md)). PostgreSQL no tiene paquetes ni variables de sesión de lenguaje (hay propuestas, pero no forman parte del núcleo en las versiones de referencia). Alternativas:

| Técnica | Funcionamiento | Consideraciones |
| --- | --- | --- |
| **Parámetros de configuración propios** (*custom GUC*) | `set_config('app.usuario_id', '42', true)` y `current_setting('app.usuario_id', true)`; el nombre debe tener un prefijo con punto | Solo texto; con el tercer argumento `true` (o `SET LOCAL`) duran la **transacción** (seguro con pools en modo transacción); con `false`, la sesión. Muy usados para pasar el usuario de la aplicación a disparadores de auditoría y a políticas de seguridad por filas |
| Tablas temporales | Estado estructurado por sesión | Coste de catálogo; problemas con pools en modo transacción |
| Extensiones (`pg_variables`, otras) | Variables de sesión tipadas | No forman parte del núcleo; disponibilidad según el proveedor |

### 2.7. Notificaciones: `pg_notify`

`pg_notify(canal, carga)` (equivalente a `NOTIFY`) envía un mensaje a las sesiones que ejecutaron `LISTEN canal`:

- Es **transaccional**: la notificación se entrega **al confirmar** la transacción, y se descarta si se revierte.
- Las notificaciones idénticas (mismo canal y carga) dentro de una transacción pueden **fusionarse**.
- La carga es texto de menos de 8 000 bytes; para datos mayores, se envía un identificador y el receptor consulta la tabla.
- Uso típico: un disparador avisa de cambios a un proceso que invalida cachés o publica eventos.
- No es una cola fiable: si no hay ninguna sesión escuchando, el mensaje se pierde; para entrega garantizada se usa una tabla (patrón *outbox*; [S11D1](S11D1_TRANSACCIONES.md), sección 5.4).

---

## 3. Arquitectura y componentes

### 3.1. Representación de las variables en memoria

| Tipo de variable | Representación |
| --- | --- |
| Escalares | Un `Datum` por variable en el área de ejecución de la función |
| `%ROWTYPE` / tipos compuestos con nombre | Estructura de campos (cada campo, una variable) |
| `record` | Tupla con descriptor que se fija en cada asignación |
| **Arreglos y registros grandes** | Representación **expandida** (desde 9.5): una estructura en memoria que permite leer y **modificar elementos en el lugar**; si no existiera, cada asignación `v[i] := x` copiaría el arreglo completo |

La representación expandida hace que construir un arreglo elemento a elemento en un bucle sea razonablemente eficiente **mientras se manipule como variable local**. Cada vez que el arreglo se pasa a una función que no admite la forma expandida o se guarda en una tabla, se **aplana** (se copia en formato compacto). Aun así, para colecciones grandes casi siempre es mejor generarlas con SQL (`array_agg`, `ARRAY(SELECT ...)`) que con bucles.

### 3.2. Funciones que devuelven conjuntos: materialización

Una función PL/pgSQL `RETURNS SETOF` o `RETURNS TABLE` **no** devuelve las filas a medida que las produce: `RETURN NEXT` y `RETURN QUERY` las acumulan en un **almacén de tuplas** (*tuplestore*), y el resultado completo se entrega al terminar la función.

| Consecuencia | Detalle |
| --- | --- |
| Memoria y disco | El *tuplestore* usa hasta `work_mem`; el resto se **vuelca a archivos temporales** |
| Latencia | La primera fila llega solo cuando la función termina por completo |
| `LIMIT` exterior | `SELECT * FROM f() LIMIT 10` **no** detiene la función: produce todas las filas y después se toman 10 |
| Estimaciones del optimizador | `ROWS` de la función (1 000 por defecto) salvo función de soporte ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.5) |

Alternativas cuando el volumen es grande: una **función SQL** integrable (el optimizador la sustituye por su consulta y sí puede aplicar `LIMIT` y filtros), una **vista**, o devolver un **cursor** que el cliente lee por partes ([S12D2](S12D2_CURSORES.md)).

### 3.3. Planes genéricos y personalizados de las sentencias internas

Las sentencias SQL estáticas de PL/pgSQL se preparan y sus planes se guardan en caché por sesión ([S7D2](S7D2_PLPGSQL.md), sección 3.3). Para sentencias con parámetros (variables de PL/pgSQL), PostgreSQL decide entre:

| Plan | Características |
| --- | --- |
| **Personalizado** (*custom*) | Se planifica en cada ejecución con los **valores concretos** de los parámetros; aprovecha las estadísticas de esos valores (por ejemplo, un cliente con millones de pedidos frente a uno con tres) |
| **Genérico** | Se planifica **una vez** sin conocer los valores; se reutiliza, ahorrando el tiempo de planificación |

Heurística por defecto (`plan_cache_mode = auto`): las **cinco primeras** ejecuciones usan planes personalizados; después, si el coste estimado del plan genérico no es sensiblemente peor que la media de los personalizados, se pasa al **genérico**. Problema típico con datos **sesgados**: el plan genérico, bueno para la mayoría de los valores, es desastroso para los valores frecuentes, y la función se vuelve lenta "de repente" a partir de la sexta llamada en una sesión.

| Remedio | Efecto |
| --- | --- |
| `plan_cache_mode = force_custom_plan` (en la función: `ALTER FUNCTION ... SET plan_cache_mode = force_custom_plan`) | Siempre planes personalizados: más tiempo de planificación, planes adecuados para cada valor |
| `force_generic_plan` | Siempre genérico: útil cuando la planificación es cara y los datos son uniformes |
| `EXECUTE` (SQL dinámico) | Se planifica en cada ejecución con los valores ([S12D3](S12D3_SQL_DINAMICO.md)) |

### 3.4. Organización del código sin paquetes

| Necesidad (en Oracle, paquetes) | Alternativa en PostgreSQL |
| --- | --- |
| Agrupar funciones relacionadas | **Esquemas** por módulo (`facturacion.emitir()`, `facturacion.anular()`) |
| Separar API pública de implementación privada | Esquema público de API + esquema interno; `GRANT EXECUTE` solo sobre las funciones públicas y `REVOKE ... FROM PUBLIC` sobre las internas |
| Constantes | Funciones `IMMUTABLE` que devuelven el valor (integrables si son SQL) |
| Tipos compartidos | Tipos compuestos y dominios en el esquema del módulo |
| Estado de sesión | Parámetros de configuración propios (sección 2.6) |
| Inicialización del paquete | Sin equivalente; inicialización perezosa en cada función |
| Distribución versionada de un conjunto de objetos | **Extensiones** (`CREATE EXTENSION`, con scripts de actualización entre versiones) |

### 3.5. Herramientas del ciclo de calidad

| Herramienta | Función |
| --- | --- |
| **`plpgsql_check`** (extensión) | Análisis estático: compila todas las sentencias de una función sin ejecutarla y detecta referencias a columnas o tablas inexistentes, tipos incompatibles, variables sin usar, código inalcanzable, problemas de rendimiento (conversiones implícitas), riesgos de inyección SQL; incluye un **perfilador** por sentencia y un trazador |
| `plpgsql.extra_warnings` / `extra_errors` | Comprobaciones integradas (sombreado de variables, `SELECT INTO` con varias filas...) ([S7D2](S7D2_PLPGSQL.md), sección 5.3) |
| `track_functions = pl` + `pg_stat_user_functions` | Llamadas y tiempo total/propio por función |
| `pg_stat_statements` con `pg_stat_statements.track = all` | Estadísticas de las **sentencias internas** de las funciones |
| `auto_explain` con `log_nested_statements = on` | Planes de las sentencias internas lentas |
| **pldebugger** (`pldbgapi`) | Depurador paso a paso (puntos de interrupción, variables), usado por pgAdmin |
| **pgTAP** | Marco de **pruebas unitarias** en SQL: aserciones (`is`, `ok`, `throws_ok`, `results_eq`), pruebas de esquema (`has_table`, `has_function`), ejecución con `pg_prove` |
| `GET DIAGNOSTICS ... = PG_CONTEXT` | Pila de llamadas actual, útil para registros y trazas |

---

## 4. Funcionamiento interno

### 4.1. Compilación perezosa: por qué los errores aparecen tarde

Al ejecutar `CREATE FUNCTION`, PL/pgSQL solo comprueba la **sintaxis** del cuerpo. Las sentencias SQL internas se analizan y planifican **la primera vez que se ejecutan**. Consecuencias:

- Una función con una columna mal escrita en una rama poco usada (`IF` de un caso excepcional) se crea sin error y falla en producción el día que se ejecuta esa rama.
- Una función que referencia una tabla que todavía no existe se puede crear (útil en despliegues, peligroso como fuente de errores).
- Cambiar el esquema de una tabla no invalida explícitamente las funciones que la usan: se replanifican, y fallan solo si la sentencia ya no es válida.

Por eso el análisis estático con `plpgsql_check` (que realiza esa validación completa sin ejecutar) es la herramienta clave de calidad, y conviene ejecutarlo en la integración continua sobre todas las funciones tras cada migración.

### 4.2. Coste de los patrones habituales

| Patrón | Coste | Alternativa |
| --- | --- | --- |
| `SELECT ... INTO` dentro de un bucle de N iteraciones | N ejecuciones de SQL (y N cambios de contexto) | Una consulta con `JOIN` o `= ANY(arreglo)` |
| Construir un arreglo con `v := v \|\| x` en un bucle | Aceptable gracias a la representación expandida, pero cada iteración es código interpretado | `array_agg` en SQL |
| Concatenar texto en un bucle (`v := v \|\| linea`) | Copia creciente del texto | `string_agg` en SQL |
| Bloque `BEGIN ... EXCEPTION` dentro de un bucle | Una subtransacción por iteración ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 3.4) | Validar antes; agrupar |
| `RETURN NEXT` fila a fila desde un bucle sobre una consulta | Bucle interpretado + materialización | `RETURN QUERY SELECT ...` (materializa igual, pero sin bucle) o función SQL |
| Funciones PL/pgSQL llamadas por fila en consultas grandes | Una llamada interpretada por fila; caja negra para el optimizador | Función SQL integrable o expresión en la consulta |
| Recorrer JSON con bucles | Interpretación elemento a elemento | `jsonb_to_recordset`, `JSON_TABLE` |

El principio común: **PL/pgSQL orquesta; SQL procesa los datos**.

### 4.3. Llamadas anidadas y recursión

- Cada llamada a una función PL/pgSQL desde otra (o desde una sentencia SQL dentro de otra) usa pila del proceso; la recursión profunda termina con `stack depth limit exceeded` (`max_stack_depth`, 2 MB por defecto, limitado por el `ulimit -s` del sistema operativo).
- Las consultas recursivas (`WITH RECURSIVE`; [S6D3](S6D3_CONSULTAS_RECURSIVAS.md)) suelen ser más eficientes que la recursión en PL/pgSQL para recorrer jerarquías.
- Los disparadores que modifican tablas con otros disparadores forman cadenas de llamadas; `pg_trigger_depth()` permite detectar y cortar la recursión.

### 4.4. Funciones y paralelismo

Las funciones PL/pgSQL se declaran `PARALLEL UNSAFE` por defecto: una consulta que las invoca **no puede usar planes paralelos**. Si una función no escribe, no usa estado de sesión ni secuencias y es segura para ejecutarse en trabajadores paralelos, declararla `PARALLEL SAFE` (o `RESTRICTED`) permite el paralelismo ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.5). Declararla segura cuando no lo es produce errores o resultados incorrectos.

---

## 5. Conceptos técnicos importantes

### 5.1. Diseño de APIs de base de datos

Cuando las aplicaciones acceden a los datos a través de funciones y procedimientos (en lugar de SQL directo), conviene:

| Principio | Aplicación |
| --- | --- |
| Interfaces **por conjuntos** | Parámetros de arreglos o JSON para operar con muchos elementos en una llamada |
| Contratos estables | Tipos compuestos o JSON con esquema documentado para entradas y salidas; versionado de la API (`api_v2.emitir_factura`) cuando cambia el contrato |
| Errores estructurados | `SQLSTATE` propios y campos `DETAIL`/`HINT` ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 5.3) |
| Seguridad | Privilegios solo sobre la API; `SECURITY DEFINER` con `search_path` fijado donde haga falta ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.3) |
| Sin estado oculto | Pasar el contexto (usuario, empresa) como parámetro o variable de transacción, no de sesión |
| Transacciones controladas por quien llama | Las funciones no confirman; los procedimientos solo cuando el diseño lo exige ([S7D3](S7D3_PROCEDIMIENTOS.md)) |

### 5.2. Versionado y despliegue del código

| Práctica | Detalle |
| --- | --- |
| Código en **control de versiones** | Cada función en un archivo; la base no es la fuente de la verdad |
| Herramientas de migración | Flyway, Liquibase, Sqitch, o las del framework de la aplicación; en Flyway, las migraciones **repetibles** (`R__`) reaplican funciones con `CREATE OR REPLACE` cuando cambia su archivo |
| `CREATE OR REPLACE` | Sustituye el cuerpo conservando el OID, los privilegios y las dependencias; **no** puede cambiar el tipo de retorno ni los nombres de los parámetros de salida (hay que `DROP` + `CREATE`, y volver a conceder privilegios y recrear dependencias) |
| Cambios de firma | Una firma distinta crea una **sobrecarga** nueva, no reemplaza la anterior ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 6.6): hay que eliminar la antigua explícitamente |
| Atomicidad del despliegue | El DDL transaccional permite desplegar un conjunto de funciones en una transacción ([S11D2](S11D2_ACID.md), sección 2.3) |
| Despliegue sin interrupción | Las sesiones existentes recogen la nueva versión en su siguiente llamada (se invalida la caché); los cambios incompatibles requieren versiones paralelas de la API |
| Comprobación tras el despliegue | `plpgsql_check` sobre todas las funciones y ejecución de las pruebas |

### 5.3. Pruebas unitarias con pgTAP

Las pruebas de funciones de base de datos se ejecutan **dentro de una transacción que se revierte**, de modo que no dejan datos:

- Preparar datos de prueba, llamar a la función y comprobar resultados (`is`, `results_eq`, `bag_eq`).
- Comprobar errores esperados (`throws_ok` con el `SQLSTATE` y el mensaje).
- Comprobar la estructura (`has_function`, `function_returns`, `is_definer`, `function_privs_are`).
- Ejecutarlas en integración continua contra una base efímera (contenedor) con `pg_prove`.

### 5.4. Perfilado de funciones lentas

1. Identificar la función: `pg_stat_user_functions` (`self_time` frente a `total_time`) o `pg_stat_statements` (la llamada de nivel superior).
2. Identificar la **sentencia interna**: `pg_stat_statements.track = all` agrupa las sentencias internas; `auto_explain.log_nested_statements` registra sus planes.
3. Identificar la **línea**: perfilador de `plpgsql_check`, que mide el tiempo y el número de ejecuciones por sentencia del cuerpo.
4. Comprobar si el problema es un **plan genérico** inadecuado (comparar con `EXPLAIN` de la sentencia con valores concretos; probar `plan_cache_mode = force_custom_plan`).

### 5.5. PL/pgSQL frente a otros lenguajes de procedimiento

| Lenguaje | Cuándo |
| --- | --- |
| **SQL** (`LANGUAGE sql`, con `BEGIN ATOMIC` desde 14) | Lógica expresable en una consulta: integrable por el optimizador, dependencias registradas |
| **PL/pgSQL** | Lógica procedimental con varias sentencias SQL, control de flujo y errores |
| PL/Python, PL/Perl, PL/v8 (sin confianza o con confianza, según el lenguaje) | Bibliotecas externas, cálculo intensivo, procesamiento de texto; requieren instalación y consideraciones de seguridad |
| Extensiones en C (o Rust con `pgrx`) | Máximo rendimiento y funcionalidad de bajo nivel; mayor riesgo (un error puede tumbar el servidor) |

---

## 6. Ejemplos ilustrativos

### 6.1. Registrar un pedido completo desde JSON en una llamada

```sql
CREATE TYPE api.resultado_pedido AS (pedido_id bigint, lineas int, total numeric);

CREATE OR REPLACE FUNCTION api.crear_pedido(p_doc jsonb)
RETURNS api.resultado_pedido
LANGUAGE plpgsql
SET search_path = ventas, pg_temp
AS $$
DECLARE
    v_res api.resultado_pedido;
BEGIN
    INSERT INTO pedido (cliente_id, fecha, estado)
    VALUES ((p_doc ->> 'cliente_id')::bigint, current_date, 'NUEVO')
    RETURNING pedido_id INTO v_res.pedido_id;

    -- Todas las líneas en una sola sentencia, sin bucles
    INSERT INTO linea_pedido (pedido_id, linea_no, producto_id, cantidad, precio)
    SELECT v_res.pedido_id, l.ord, l.producto_id, l.cantidad, p.precio
    FROM   jsonb_to_recordset(p_doc -> 'lineas') WITH ORDINALITY
               AS l(producto_id bigint, cantidad int, ord bigint)
    JOIN   producto p USING (producto_id);

    GET DIAGNOSTICS v_res.lineas = ROW_COUNT;

    IF v_res.lineas <> jsonb_array_length(p_doc -> 'lineas') THEN
        RAISE EXCEPTION 'Producto inexistente en el pedido'
              USING ERRCODE = 'P0002', DETAIL = format('Recibidas %s líneas, válidas %s',
                    jsonb_array_length(p_doc -> 'lineas'), v_res.lineas);
    END IF;

    SELECT sum(cantidad * precio) INTO v_res.total
    FROM   linea_pedido WHERE pedido_id = v_res.pedido_id;

    RETURN v_res;
END;
$$;

SELECT * FROM api.crear_pedido('{"cliente_id": 4711,
                                 "lineas": [{"producto_id": 501, "cantidad": 2},
                                            {"producto_id": 777, "cantidad": 1}]}');
```

Una llamada desde la aplicación, tres sentencias SQL dentro (independientemente del número de líneas), un resultado tipado y un error estructurado si algún producto no existe.

### 6.2. Arreglos como parámetros y `FOREACH`

```sql
CREATE OR REPLACE FUNCTION ventas.bloquear_clientes(p_ids bigint[], p_motivo text)
RETURNS int
LANGUAGE plpgsql AS $$
DECLARE
    v_n int;
BEGIN
    UPDATE cliente SET bloqueado = true, motivo_bloqueo = p_motivo
    WHERE  cliente_id = ANY (p_ids) AND NOT bloqueado;
    GET DIAGNOSTICS v_n = ROW_COUNT;
    RETURN v_n;
END;
$$;

-- Recorrido de un arreglo bidimensional por filas con SLICE
DO $$
DECLARE
    v_matriz int[] := ARRAY[[1, 10], [2, 20], [3, 30]];
    v_par    int[];
BEGIN
    FOREACH v_par SLICE 1 IN ARRAY v_matriz LOOP
        RAISE NOTICE 'id=% valor=%', v_par[1], v_par[2];
    END LOOP;
END;
$$;
```

### 6.3. Función polimórfica

```sql
CREATE OR REPLACE FUNCTION util.coalesce_vacio(p_valor anycompatible, p_defecto anycompatible)
RETURNS anycompatible
LANGUAGE sql IMMUTABLE PARALLEL SAFE AS
$$ SELECT CASE WHEN p_valor IS NULL OR p_valor::text = '' THEN p_defecto ELSE p_valor END $$;

SELECT util.coalesce_vacio(''::text, 'sin nombre');   -- 'sin nombre' (text)
SELECT util.coalesce_vacio(NULL::int, 2.5);           -- 2.5 (numeric: tipo común de int y numeric)
```

Con `anyelement`, la segunda llamada fallaría por tipos distintos; `anycompatible` los convierte al tipo común.

### 6.4. Contexto de la aplicación para auditoría con parámetros propios

```sql
-- La aplicación, al inicio de cada transacción
BEGIN;
SELECT set_config('app.usuario', 'mgarcia', true);    -- true: solo para esta transacción
UPDATE cliente SET limite_credito = 50000 WHERE cliente_id = 4711;
COMMIT;

-- Disparador de auditoría genérico
CREATE OR REPLACE FUNCTION auditoria.registrar() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO auditoria.cambio (tabla, operacion, usuario_app, usuario_bd, momento, antes, despues)
    VALUES (TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME, TG_OP,
            current_setting('app.usuario', true),       -- NULL si no se fijó
            current_user, clock_timestamp(),
            CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END,
            CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END);
    RETURN NULL;
END;
$$;
```

El usuario de la aplicación (que con un pool de conexiones no coincide con el usuario de la base) llega al disparador sin estado de sesión y de forma compatible con pools en modo transacción.

### 6.5. Notificar cambios para invalidar una caché

```sql
CREATE OR REPLACE FUNCTION catalogo.notificar_cambio_precio() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    PERFORM pg_notify('cambio_precio', NEW.producto_id::text);
    RETURN NULL;
END;
$$;

CREATE TRIGGER producto_precio_notifica
AFTER UPDATE OF precio ON catalogo.producto
FOR EACH ROW WHEN (OLD.precio IS DISTINCT FROM NEW.precio)
EXECUTE FUNCTION catalogo.notificar_cambio_precio();

-- Proceso de caché (otra sesión)
LISTEN cambio_precio;
-- recibe: Asynchronous notification "cambio_precio" with payload "501" ... (solo tras el COMMIT del cambio)
```

### 6.6. Plan genérico inadecuado con datos sesgados

```sql
-- El cliente 1 (cuenta corporativa) tiene 5 millones de pedidos; el resto, unas decenas
CREATE OR REPLACE FUNCTION ventas.total_cliente(p_cliente bigint) RETURNS numeric
LANGUAGE plpgsql AS $$
DECLARE v numeric;
BEGIN
    SELECT sum(total) INTO v FROM pedido WHERE cliente_id = p_cliente;
    RETURN v;
END;
$$;

-- En la sexta llamada de la sesión puede pasar a plan genérico (por ejemplo, índice para todos los clientes);
-- la llamada para el cliente 1 se vuelve mucho más lenta que con un plan personalizado.
ALTER FUNCTION ventas.total_cliente(bigint) SET plan_cache_mode = force_custom_plan;
```

### 6.7. Análisis estático con `plpgsql_check`

```sql
CREATE EXTENSION IF NOT EXISTS plpgsql_check;

-- Comprobar una función
SELECT * FROM plpgsql_check_function('ventas.total_cliente(bigint)');

-- Comprobar todas las funciones PL/pgSQL de los esquemas de la aplicación
SELECT p.oid::regprocedure AS funcion, c.*
FROM   pg_proc p
JOIN   pg_namespace n ON n.oid = p.pronamespace
JOIN   pg_language l  ON l.oid = p.prolang AND l.lanname = 'plpgsql'
CROSS  JOIN LATERAL plpgsql_check_function_tb(p.oid) c
WHERE  n.nspname IN ('api', 'ventas', 'catalogo', 'auditoria')
AND    p.prorettype <> 'trigger'::regtype;
```

```text
funcion                       | lineno | statement | sqlstate | message                                | level
------------------------------+--------+-----------+----------+----------------------------------------+-------
ventas.anular_pedido(bigint)  |     14 | SQL       | 42703    | column "fecha_anulacion" does not exist | error
ventas.reparto(int)           |      8 | DECLARE   | 00000    | unused variable "v_tmp"                | warning
```

Resultado ilustrativo: el error de la línea 14 estaba en una rama que no se había ejecutado nunca; la comprobación lo descubre antes de que falle en producción. Las funciones de disparador se comprueban indicando la tabla (`plpgsql_check_function('fn()', 'tabla')`).

### 6.8. Prueba unitaria con pgTAP

```sql
BEGIN;
SELECT plan(4);

INSERT INTO ventas.cliente (cliente_id, nombre) VALUES (900001, 'Cliente de prueba');
INSERT INTO catalogo.producto (producto_id, nombre, precio) VALUES (900501, 'Prueba', 10);

SELECT is(
    (api.crear_pedido('{"cliente_id": 900001, "lineas": [{"producto_id": 900501, "cantidad": 3}]}')).total,
    30::numeric,
    'El total del pedido es cantidad por precio');

SELECT throws_ok(
    $$ SELECT api.crear_pedido('{"cliente_id": 900001, "lineas": [{"producto_id": -1, "cantidad": 1}]}') $$,
    'P0002', 'Producto inexistente en el pedido',
    'Un producto inexistente produce un error de negocio');

SELECT has_function('api', 'crear_pedido', ARRAY['jsonb'], 'Existe la API de pedidos');
SELECT function_privs_are('api', 'crear_pedido', ARRAY['jsonb'], 'app_ventas', ARRAY['EXECUTE'],
                          'La aplicación puede ejecutar la API');

SELECT * FROM finish();
ROLLBACK;
```

### 6.9. Pila de llamadas para el registro de errores

```sql
CREATE OR REPLACE FUNCTION util.pila_actual() RETURNS text
LANGUAGE plpgsql AS $$
DECLARE v text;
BEGIN
    GET DIAGNOSTICS v = PG_CONTEXT;
    RETURN v;
END;
$$;
-- Llamada desde una función anidada:
-- PL/pgSQL function util.pila_actual() line 4 at GET DIAGNOSTICS
-- PL/pgSQL function ventas.facturar(bigint) line 22 at assignment
-- PL/pgSQL function api.cerrar_dia() line 9 at PERFORM
```

---

## 7. Enfoque profesional DBA

- **Promover patrones por conjuntos** en el código PL/pgSQL: arreglos y JSON como parámetros, `= ANY`, `unnest`, `jsonb_to_recordset`/`JSON_TABLE`, agregados en SQL; detectar bucles con SQL dentro en las revisiones.
- **Revisar las funciones que devuelven conjuntos** grandes: materialización, archivos temporales y `LIMIT` ineficaz; proponer funciones SQL integrables, vistas o cursores.
- **Diagnosticar planes genéricos inadecuados** en las sentencias internas y aplicar `plan_cache_mode` por función cuando los datos están sesgados.
- **Organizar el código** en esquemas por módulo con API pública y parte interna, privilegios mínimos y `search_path` fijado; usar parámetros de configuración propios para el contexto de la aplicación.
- **Gestionar el código como software**: control de versiones, migraciones, cuidado con `CREATE OR REPLACE` y las sobrecargas, despliegues transaccionales.
- **Incorporar el ciclo de calidad**: `plpgsql_check` en la integración continua y tras cada migración, pruebas pgTAP, perfilado con `pg_stat_user_functions`, `pg_stat_statements.track = all`, `auto_explain` anidado y el perfilador de `plpgsql_check`.
- **Declarar correctamente** volatilidad y seguridad paralela para no impedir optimizaciones ni causar errores.
- **Evaluar el lenguaje adecuado** para cada función (SQL, PL/pgSQL u otros) con criterios de rendimiento, mantenimiento y seguridad.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Errores en ramas no ejecutadas | Fallos en producción en casos excepcionales | `plpgsql_check` y pruebas que cubran las ramas |
| Bucles con `SELECT INTO` por elemento | Rendimiento muy bajo | Consultas por conjuntos con arreglos |
| Recorrer JSON en bucles | Lentitud | `jsonb_to_recordset`, `JSON_TABLE` |
| `RETURNS SETOF` con millones de filas | Memoria, archivos temporales, `LIMIT` ineficaz | Función SQL, vista o cursor |
| Plan genérico con datos sesgados | Degradación tras la quinta llamada | `plan_cache_mode = force_custom_plan` en la función |
| Estado en parámetros de sesión con pools en modo transacción | Contexto de un usuario visible para otro | `set_config(..., true)` / `SET LOCAL` |
| `current_setting('app.x')` sin segundo argumento | Error si no se fijó | `current_setting('app.x', true)` |
| `pg_notify` como cola de mensajes | Pérdida de mensajes sin oyentes | Tabla *outbox* |
| `CREATE OR REPLACE` con cambio de firma | Sobrecargas duplicadas; llamadas ambiguas | Eliminar la versión antigua explícitamente |
| Cambio del tipo de retorno | `CREATE OR REPLACE` falla | `DROP` + `CREATE`, restaurar privilegios y dependencias |
| Funciones `PARALLEL UNSAFE` por defecto en consultas analíticas | Sin paralelismo | Declarar `PARALLEL SAFE` cuando lo sean |
| Recursión profunda en PL/pgSQL | `stack depth limit exceeded` | `WITH RECURSIVE`; limitar la profundidad |
| Funciones PL/pgSQL llamadas por fila en consultas grandes | Coste de llamada por fila; sin optimización | Funciones SQL integrables o expresiones |
| Lenguajes sin confianza instalados sin control | Ejecución de código con privilegios del sistema operativo | Restringir a superusuarios y revisar |
| Pruebas que dejan datos | Bases de prueba contaminadas | Pruebas en transacciones que se revierten |

---

## 9. Resumen conceptual

- PL/pgSQL avanzado combina **estructuras de datos** ricas (tipos compuestos, `%ROWTYPE`, `record`, **arreglos** con representación **expandida**, JSON) con el principio de **orquestar en PL/pgSQL y procesar en SQL**.
- Los **arreglos** y el **JSON** son el puente para operar por conjuntos: parámetros con muchos elementos, `= ANY`, `unnest`, `jsonb_to_recordset`, `JSON_TABLE` (17+); evitan bucles con SQL dentro.
- Los **tipos polimórficos** (`anyelement`, `anyarray` y la familia `anycompatible` desde 13) y `VARIADIC` permiten funciones genéricas.
- Las funciones PL/pgSQL que devuelven conjuntos **materializan** todo el resultado en un *tuplestore* (memoria hasta `work_mem` y después disco) antes de devolverlo; `LIMIT` no las detiene.
- Las sentencias internas pasan de **planes personalizados** a **genéricos** tras cinco ejecuciones si el coste lo justifica; con datos sesgados conviene `plan_cache_mode = force_custom_plan` en la función.
- Sin paquetes, el código se organiza en **esquemas** con API pública e implementación interna; el estado de sesión se sustituye por **parámetros de configuración propios** (preferiblemente de transacción); las **extensiones** permiten distribuir conjuntos versionados.
- `pg_notify` envía notificaciones **transaccionales** (entregadas al confirmar), pero no es una cola fiable.
- La **compilación perezosa** hace que muchos errores aparezcan solo al ejecutar: **`plpgsql_check`** los detecta de forma estática; **pgTAP** permite pruebas unitarias en transacciones que se revierten; el perfilado combina `pg_stat_user_functions`, `pg_stat_statements.track = all`, `auto_explain` anidado y el perfilador de `plpgsql_check`.
- El código de base de datos se gestiona como software: control de versiones, migraciones, cuidado con `CREATE OR REPLACE` y las sobrecargas, y despliegues transaccionales.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — PL/pgSQL: Declarations (`%TYPE`, `%ROWTYPE`, `record`, tipos polimórficos)](https://www.postgresql.org/docs/current/plpgsql-declarations.html)
- [PostgreSQL — PL/pgSQL: Control Structures (`RETURN NEXT`, `RETURN QUERY`, `FOREACH ... SLICE`, `GET DIAGNOSTICS`)](https://www.postgresql.org/docs/current/plpgsql-control-structures.html)
- [PostgreSQL — PL/pgSQL Under the Hood (caché de planes, planes genéricos y personalizados)](https://www.postgresql.org/docs/current/plpgsql-implementation.html)
- [PostgreSQL — Tips for Developing in PL/pgSQL](https://www.postgresql.org/docs/current/plpgsql-development-tips.html)
- [PostgreSQL — Polymorphic Types](https://www.postgresql.org/docs/current/extend-type-system.html#EXTEND-TYPES-POLYMORPHIC)
- [PostgreSQL — SQL Functions with Variable Numbers of Arguments (`VARIADIC`)](https://www.postgresql.org/docs/current/xfunc-sql.html#XFUNC-SQL-VARIADIC-FUNCTIONS)
- [PostgreSQL — Arrays](https://www.postgresql.org/docs/current/arrays.html)
- [PostgreSQL — Composite Types](https://www.postgresql.org/docs/current/rowtypes.html)
- [PostgreSQL — JSON Functions and Operators (incluidas las funciones SQL/JSON y `JSON_TABLE`)](https://www.postgresql.org/docs/current/functions-json.html)
- [PostgreSQL — Configuration Settings Functions (`set_config`, `current_setting`)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-SET)
- [PostgreSQL — Customized Options (parámetros propios)](https://www.postgresql.org/docs/current/runtime-config-custom.html)
- [PostgreSQL — NOTIFY y `pg_notify`](https://www.postgresql.org/docs/current/sql-notify.html)
- [PostgreSQL — Query Planning: `plan_cache_mode`](https://www.postgresql.org/docs/current/runtime-config-query.html#GUC-PLAN-CACHE-MODE)
- [PostgreSQL — Packaging Related Objects into an Extension](https://www.postgresql.org/docs/current/extend-extensions.html)
- [PostgreSQL — Porting from Oracle PL/SQL](https://www.postgresql.org/docs/current/plpgsql-porting.html)

### Herramientas

- [plpgsql_check — análisis estático, perfilador y trazador](https://github.com/okbob/plpgsql_check)
- [pgTAP — Unit testing for PostgreSQL](https://pgtap.org/)
- [pldebugger — depurador de PL/pgSQL](https://github.com/EnterpriseDB/pldebugger)
- [Flyway — Repeatable migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations/repeatable-migrations)

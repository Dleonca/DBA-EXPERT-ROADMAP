# PL/pgSQL

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudia **PL/pgSQL**, el lenguaje procedural nativo de PostgreSQL: estructura de bloques, variables y tipos, ejecución de SQL dentro del lenguaje, control de flujo, formas de devolver resultados, cursores, **SQL dinámico** y su seguridad, y, sobre todo, **cómo funciona internamente** (compilación, caché de planes, evaluación de expresiones, resolución de nombres) y qué implica para el rendimiento y la operación. El modelo general de funciones (atributos, volatilidad, seguridad, integración en línea) se estudió en [S7D1](S7D1_FUNCIONES_POSTGRESQL.md). Los **procedimientos** y el control de transacciones se desarrollan en [S7D3](S7D3_PROCEDIMIENTOS.md), los **triggers** en [S7D4](S7D4_TRIGGERS.md) y el **manejo de excepciones** (bloque `EXCEPTION`, `RAISE`, `GET STACKED DIAGNOSTICS`) en [S7D5](S7D5_MANEJO_EXCEPCIONES.md). Versión de referencia: **PostgreSQL 17**, con notas sobre la 18.

---

## 1. Introducción

**PL/pgSQL** (*Procedural Language/PostgreSQL*) es un lenguaje procedural que añade a SQL **variables, condiciones, bucles, cursores y manejo de errores**, y que se ejecuta **dentro del servidor** de PostgreSQL. Se instala por defecto en todas las bases de datos y es el lenguaje más usado para funciones, procedimientos y triggers de PostgreSQL.

Su diseño está inspirado en **PL/SQL de Oracle** (y, a través de él, en el lenguaje Ada): la estructura de bloques `DECLARE ... BEGIN ... EXCEPTION ... END`, los atributos `%TYPE` y `%ROWTYPE` o los bucles `FOR ... IN consulta` resultarán familiares a quien conozca PL/SQL, aunque los detalles y la implementación son distintos (Semana 8).

PL/pgSQL tiene sentido cuando la lógica **no puede expresarse en una sola sentencia SQL**:

- Decisiones que dependen de resultados intermedios ("si el cliente tiene saldo suficiente, registrar el pago; si no, registrar un rechazo").
- Procesos de varios pasos que deben ejecutarse juntos en el servidor (validar, insertar en varias tablas, registrar auditoría).
- Lógica de **triggers**.
- Construcción de **SQL dinámico** (nombres de tablas o columnas que se conocen en tiempo de ejecución).
- Tareas administrativas automatizadas (mantenimiento por lotes, purgas, creación de particiones).

Para un DBA, PL/pgSQL es importante en dos sentidos:

- Como **herramienta propia**: buena parte de la automatización administrativa en el servidor (purgas por lotes, mantenimiento de particiones, recolección de métricas) se escribe en PL/pgSQL.
- Como **código que debe revisar y operar**: el rendimiento de PL/pgSQL depende de cómo se cachean los planes, de cuántas veces se cruza la frontera entre el intérprete y el ejecutor SQL, y de si el código trabaja **fila a fila** o **por conjuntos**. Los problemas de seguridad más graves (inyección SQL en SQL dinámico, secuestro del `search_path`) aparecen en código PL/pgSQL.

---

## 2. Fundamentos y conceptos

### 2.1. Estructura de bloque

Todo código PL/pgSQL se organiza en **bloques**:

```sql
[ <<etiqueta>> ]
[ DECLARE
    declaraciones; ]
BEGIN
    sentencias;
[ EXCEPTION
    WHEN condicion THEN
        sentencias; ]
END [ etiqueta ];
```

| Sección | Contenido | Obligatoria |
| --- | --- | --- |
| **Etiqueta** | Nombre del bloque, para referirse a sus variables o salir de él | No |
| **`DECLARE`** | Variables, constantes, cursores, alias | No |
| **`BEGIN ... END`** | Sentencias ejecutables | Sí |
| **`EXCEPTION`** | Manejadores de errores ([S7D5](S7D5_MANEJO_EXCEPCIONES.md)) | No |

- Los bloques pueden **anidarse**: un bloque interior tiene sus propias variables, que ocultan a las del mismo nombre del bloque exterior (accesibles como `etiqueta.variable`).
- El cuerpo de una función es un bloque, normalmente escrito entre **comillas de dólar** (`$$ ... $$`), que evitan tener que duplicar las comillas simples dentro del código. Se pueden etiquetar (`$cuerpo$ ... $cuerpo$`) cuando el código contiene `$$`.
- El `BEGIN` de un bloque PL/pgSQL **no** inicia una transacción: es solo un delimitador. La transacción la controla quien llama a la función ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 4.5).

### 2.2. Bloques anónimos: `DO`

La sentencia `DO` ejecuta un bloque PL/pgSQL **sin crear una función**:

```sql
DO $$
DECLARE
    v_tabla text;
BEGIN
    FOR v_tabla IN SELECT tablename FROM pg_tables WHERE schemaname = 'staging' LOOP
        EXECUTE format('ANALYZE staging.%I', v_tabla);
    END LOOP;
END;
$$;
```

Es la herramienta habitual del DBA para **scripts administrativos puntuales** en el servidor. Un bloque `DO` no recibe parámetros ni devuelve resultados (salvo mensajes con `RAISE NOTICE`), y desde PostgreSQL 11 puede ejecutar `COMMIT` si no se llama dentro de una transacción explícita ([S7D3](S7D3_PROCEDIMIENTOS.md)).

### 2.3. Variables y tipos

```sql
DECLARE
    v_contador     integer := 0;
    v_total        numeric(12,2) NOT NULL DEFAULT 0;
    c_iva          CONSTANT numeric := 0.19;
    v_nombre       cliente.nombre%TYPE;         -- mismo tipo que la columna
    v_cliente      cliente%ROWTYPE;             -- una fila completa de la tabla
    v_fila         record;                      -- estructura que toma la forma de lo que se le asigne
    v_ids          bigint[];                    -- arreglo
    p_id ALIAS FOR $1;                          -- alias de un parámetro (forma antigua)
```

| Elemento | Uso |
| --- | --- |
| Tipos SQL | Cualquier tipo de PostgreSQL, incluidos arreglos, compuestos, `jsonb`, rangos |
| **`%TYPE`** | El tipo de una columna o de otra variable; el código se adapta si la columna cambia de tipo |
| **`%ROWTYPE`** | Una fila con la estructura de una tabla o vista |
| **`record`** | Fila sin estructura predefinida; toma la forma de la consulta asignada |
| `CONSTANT` | No puede modificarse después de la inicialización |
| `NOT NULL` | Debe inicializarse y no puede recibir NULL |
| Valor inicial | `:=`, `=` o `DEFAULT`; sin él, la variable vale **NULL** |

Las variables se **inicializan cada vez** que se entra en el bloque (no conservan su valor entre llamadas a la función).

Asignación:

```sql
v_total := v_total + 10;
v_total = v_total + 10;        -- equivalente
```

### 2.4. Ejecución de SQL dentro de PL/pgSQL

#### Sentencias sin resultado

Cualquier `INSERT`, `UPDATE`, `DELETE`, `MERGE` o DDL se escribe directamente:

```sql
UPDATE cuenta SET saldo = saldo - p_monto WHERE cuenta_id = p_cuenta;
```

Para ejecutar una consulta **descartando** su resultado (por ejemplo, llamar a una función por sus efectos), se usa **`PERFORM`** en lugar de `SELECT`:

```sql
PERFORM pg_notify('canal_pagos', p_id::text);
```

#### Consultas de una fila: `SELECT ... INTO`

```sql
SELECT nombre, saldo INTO v_nombre, v_saldo
FROM   cliente
WHERE  cliente_id = p_id;
```

| Situación | Sin `STRICT` | Con `INTO STRICT` |
| --- | --- | --- |
| Ninguna fila | Las variables quedan en **NULL**, sin error | Error `NO_DATA_FOUND` |
| Una fila | Se asignan los valores | Se asignan los valores |
| Varias filas | Se asigna la **primera** (orden no garantizado), sin error | Error `TOO_MANY_ROWS` |

`INTO STRICT` es la forma segura cuando se espera **exactamente una** fila: convierte situaciones anómalas en errores en lugar de continuar con datos equivocados. Es el comportamiento por defecto de `SELECT INTO` en PL/SQL de Oracle.

`INSERT`, `UPDATE`, `DELETE` y `MERGE` pueden devolver valores con **`RETURNING ... INTO`**:

```sql
INSERT INTO pedido (cliente_id, total) VALUES (p_cliente, p_total)
RETURNING pedido_id INTO v_pedido_id;
```

#### Estado de la última sentencia

| Mecanismo | Información |
| --- | --- |
| Variable **`FOUND`** | `true` si la última sentencia SQL afectó o devolvió al menos una fila (y tras un `FOR` que iteró al menos una vez) |
| **`GET DIAGNOSTICS v := ROW_COUNT`** | Número de filas afectadas por la última sentencia |
| `GET DIAGNOSTICS v := PG_CONTEXT` | Pila de llamadas actual (útil para depuración) |

```sql
UPDATE cuenta SET saldo = saldo - p_monto WHERE cuenta_id = p_cuenta AND saldo >= p_monto;
IF NOT FOUND THEN
    RAISE EXCEPTION 'Saldo insuficiente o cuenta inexistente: %', p_cuenta;
END IF;
```

### 2.5. Control de flujo

#### Condicionales

```sql
IF v_saldo < 0 THEN
    v_estado := 'MOROSO';
ELSIF v_saldo = 0 THEN
    v_estado := 'SIN_SALDO';
ELSE
    v_estado := 'AL_DIA';
END IF;

CASE v_tipo
    WHEN 'A', 'B' THEN v_tasa := 0.10;
    WHEN 'C'      THEN v_tasa := 0.05;
    ELSE               v_tasa := 0;
END CASE;
```

Diferencia con la expresión `CASE` de SQL: la **sentencia** `CASE` de PL/pgSQL produce un error `CASE_NOT_FOUND` si ninguna rama se cumple y no hay `ELSE`.

#### Bucles

| Forma | Uso |
| --- | --- |
| `LOOP ... END LOOP` | Bucle infinito, con salida explícita (`EXIT [WHEN condición]`) |
| `WHILE condición LOOP ... END LOOP` | Mientras se cumpla la condición |
| `FOR i IN 1..10 [BY 2] LOOP` / `FOR i IN REVERSE 10..1 LOOP` | Rango de enteros |
| `FOR fila IN consulta LOOP` | Recorre las filas de una consulta (cursor implícito) |
| `FOR fila IN EXECUTE texto [USING ...] LOOP` | Recorre una consulta dinámica |
| `FOREACH elemento IN ARRAY arreglo LOOP` | Recorre los elementos de un arreglo |

`EXIT` sale del bucle (o del bloque etiquetado indicado); `CONTINUE` salta a la siguiente iteración. Ambos admiten `WHEN condición` y una etiqueta para salir de bucles anidados.

### 2.6. Devolver resultados

| Tipo de función | Cómo devuelve |
| --- | --- |
| Escalar | `RETURN expresión;` |
| Con parámetros `OUT` | Se asignan los parámetros `OUT` y se termina con `RETURN;` (sin expresión) o al llegar al final |
| `void` | `RETURN;` o al llegar al final |
| `SETOF` / `RETURNS TABLE` | **`RETURN NEXT`** (una fila o un valor por llamada), **`RETURN QUERY consulta`** (todas las filas de una consulta), **`RETURN QUERY EXECUTE`** (consulta dinámica), y finalmente `RETURN;` |

Con `RETURN NEXT` y `RETURN QUERY`, las filas **no se envían** al llamante a medida que se generan: se **acumulan** en un almacén temporal (tuplestore, en memoria hasta `work_mem` y luego en disco) y se entregan cuando la función termina. Una función que devuelve millones de filas las materializa todas antes de que el llamante vea la primera.

En funciones con `RETURNS TABLE (col1 ..., col2 ...)`, los nombres de las columnas de salida son **variables** dentro de la función, lo que puede producir **conflictos de nombres** con columnas de las tablas consultadas (sección 4.5).

---

## 3. Arquitectura y componentes

### 3.1. El intérprete de PL/pgSQL

PL/pgSQL está implementado como un **manejador de lenguaje** (*language handler*), una biblioteca C (`plpgsql.so`) cargada en cada proceso servidor que la usa. Sus componentes:

| Componente | Función |
| --- | --- |
| **Analizador** (*parser*) | Convierte el texto de la función en un **árbol de instrucciones** PL/pgSQL. Las expresiones y sentencias SQL internas se identifican pero **no** se analizan completamente en este momento |
| **Caché de funciones compiladas** | Guarda, **por proceso servidor (sesión)**, el árbol compilado de cada función, para no volver a analizarlo en cada llamada |
| **Ejecutor de instrucciones** | Recorre el árbol: asignaciones, condiciones, bucles, llamadas |
| **Interfaz SPI** (*Server Programming Interface*) | API interna con la que PL/pgSQL (y otros lenguajes) prepara y ejecuta sentencias SQL a través del ejecutor normal de PostgreSQL |
| **Evaluador de expresiones simples** | Ruta rápida para expresiones sin acceso a tablas (`v_total + 10`, `v_saldo < 0`), que evita gran parte del costo del ejecutor SQL |

Toda expresión de PL/pgSQL —incluso `v_contador + 1` o la condición de un `IF`— es, conceptualmente, una **consulta SQL** (`SELECT v_contador + 1`) que se prepara y ejecuta. El evaluador de expresiones simples existe precisamente para que esas "consultas" triviales sean baratas.

### 3.2. Ciclo de vida de una función PL/pgSQL en una sesión

1. **Creación** (`CREATE FUNCTION`): se guarda el texto en `pg_proc.prosrc`. Con `check_function_bodies = on` (por defecto), se hace una **comprobación sintáctica** del código PL/pgSQL, pero **no** se comprueban las sentencias SQL internas contra el catálogo: una tabla inexistente o una columna mal escrita **no** produce error al crear la función.
2. **Primera llamada en la sesión:** el intérprete **compila** la función (analiza el texto y construye el árbol) y la guarda en la caché del proceso.
3. **Primera ejecución de cada sentencia SQL interna:** la sentencia se **analiza y prepara** con SPI; en ese momento se detectan los errores de tablas o columnas inexistentes.
4. **Ejecuciones siguientes:** se reutilizan el árbol compilado y las sentencias preparadas (con la política de planes de la sección 3.3).
5. **Invalidación:** si se modifica la función (`CREATE OR REPLACE`), la siguiente llamada la recompila. Si cambian los objetos que usan las sentencias internas (por ejemplo, `ALTER TABLE`), los planes afectados se invalidan y se **replanifican** en el siguiente uso.

Consecuencias operativas:

- Los errores en las sentencias SQL de una rama que **nunca se ejecuta** en las pruebas no se descubren hasta producción. La extensión externa **`plpgsql_check`** realiza un análisis estático completo (incluidas las sentencias SQL) y es una herramienta muy recomendada.
- La compilación y la caché son **por sesión**: con muchas conexiones de corta vida (sin un *pooler*), cada sesión paga el costo de compilar las funciones que usa. Con un *pooler*, la caché se aprovecha entre peticiones.
- Las funciones compiladas y sus planes ocupan **memoria por proceso**; en sistemas con miles de funciones y cientos de conexiones, este consumo puede ser apreciable.

### 3.3. Caché de planes de las sentencias internas

Las sentencias SQL estáticas de una función PL/pgSQL se ejecutan como **sentencias preparadas**, con las variables de PL/pgSQL convertidas en **parámetros**:

```sql
-- En el código:
SELECT saldo INTO v_saldo FROM cuenta WHERE cuenta_id = p_cuenta;
-- Lo que se prepara:
SELECT saldo FROM cuenta WHERE cuenta_id = $1;
```

Se aplica la misma política que a cualquier sentencia preparada ([S5D5](S5D5_CONSULTAS_COMPLEJAS.md), sección 3.2):

- Las primeras **cinco** ejecuciones usan **planes personalizados** (con los valores concretos de los parámetros).
- Después, PostgreSQL calcula un **plan genérico** y lo usa si su costo estimado no es claramente peor que el promedio de los personalizados.
- `plan_cache_mode` (`auto`, `force_custom_plan`, `force_generic_plan`) cambia esta política; puede fijarse por función con `SET plan_cache_mode = ...` ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.6).

El riesgo es el de siempre con planes genéricos: con datos **sesgados**, un plan genérico adecuado para la mayoría de los valores puede ser pésimo para algunos. Un síntoma típico: "la función es rápida las primeras veces y luego, en la misma sesión, se vuelve lenta para ciertos clientes".

Las sentencias de **SQL dinámico** (`EXECUTE`) **no** se cachean: se planifican en cada ejecución, con los valores reales.

### 3.4. SQL dinámico

**`EXECUTE`** ejecuta una sentencia construida como **texto** en tiempo de ejecución:

```sql
EXECUTE 'SELECT count(*) FROM ' || quote_ident(p_tabla) INTO v_total;
EXECUTE format('SELECT count(*) FROM %I.%I WHERE fecha >= $1', p_esquema, p_tabla)
   INTO v_total
   USING p_desde;
```

| Elemento | Uso |
| --- | --- |
| `EXECUTE texto` | Ejecuta la sentencia |
| `INTO [STRICT] variables` | Recoge el resultado de una fila |
| **`USING valores`** | Pasa **valores** como parámetros (`$1`, `$2`...): sin riesgo de inyección y sin conversiones a texto |
| **`format()`** | Construye el texto: **`%I`** para identificadores (tablas, columnas; los entrecomilla si es necesario), **`%L`** para literales (los escapa), `%s` para texto sin modificar |
| `quote_ident()`, `quote_literal()`, `quote_nullable()` | Funciones equivalentes para construir el texto |

El SQL dinámico se necesita cuando la **estructura** de la sentencia no se conoce al escribir la función: el nombre de la tabla o de una columna, la lista de columnas, la cláusula `ORDER BY`, sentencias DDL. Para los **valores**, siempre debe usarse `USING`.

---

## 4. Funcionamiento interno

### 4.1. Ejecución de una función paso a paso

Para una llamada `SELECT registrar_venta(4711, 250.00)`:

1. El ejecutor de la consulta llama al gestor de funciones, que invoca al manejador de PL/pgSQL.
2. El manejador busca la función en la **caché de la sesión**; si no está (o cambió), la compila.
3. Crea el **contexto de ejecución**: memoria para las variables, inicializadas con sus valores por defecto o NULL.
4. Recorre las instrucciones:
   - Una **expresión simple** (`v_total := p_monto * 1.19`) se evalúa por la ruta rápida.
   - Una **sentencia SQL** se prepara (la primera vez) y se ejecuta a través de SPI, con las variables como parámetros; el resultado se copia a las variables de PL/pgSQL.
   - Un **bloque con `EXCEPTION`** abre una **subtransacción** al entrar ([S7D5](S7D5_MANEJO_EXCEPCIONES.md)).
5. Al llegar a `RETURN`, se devuelve el valor al ejecutor de la consulta.
6. Se libera la memoria del contexto de ejecución.

### 4.2. El costo de cruzar la frontera entre PL/pgSQL y SQL

Cada sentencia SQL dentro de una función implica: preparar o reutilizar el plan, crear el estado de ejecución, ejecutar, copiar los resultados a variables y liberar recursos. Ese costo fijo es pequeño en una ejecución, pero se **multiplica** en los bucles:

```sql
-- Fila a fila: una sentencia UPDATE por cada pedido
FOR r IN SELECT pedido_id, total FROM pedido WHERE estado = 'PENDIENTE' LOOP
    UPDATE pedido SET total_con_iva = r.total * 1.19 WHERE pedido_id = r.pedido_id;
END LOOP;

-- Por conjuntos: una sola sentencia
UPDATE pedido SET total_con_iva = total * 1.19 WHERE estado = 'PENDIENTE';
```

Con un millón de pedidos pendientes, la versión fila a fila ejecuta un millón de `UPDATE` con su búsqueda por índice correspondiente; la versión por conjuntos, un único recorrido. La diferencia suele ser de **uno o dos órdenes de magnitud**. Este patrón, llamado a veces "fila a fila, lento a lento" (*row by agonizing row*), es el problema de rendimiento más frecuente en código PL/pgSQL.

Principio general: **usar PL/pgSQL para orquestar sentencias SQL que trabajan por conjuntos**, no para reemplazar el SQL con bucles.

### 4.3. Bucles sobre consultas y cursores

Un `FOR fila IN consulta LOOP` usa un **cursor implícito**: PL/pgSQL no carga todas las filas en memoria, sino que las obtiene **en lotes pequeños** a medida que avanza el bucle. Esto permite recorrer resultados grandes con memoria acotada.

Los **cursores explícitos** dan más control:

```sql
DECLARE
    c_pendientes CURSOR (p_region text) FOR
        SELECT pedido_id, total FROM pedido WHERE region = p_region AND estado = 'PENDIENTE';
    r record;
BEGIN
    OPEN c_pendientes('NORTE');
    LOOP
        FETCH c_pendientes INTO r;
        EXIT WHEN NOT FOUND;
        -- procesar r
    END LOOP;
    CLOSE c_pendientes;
END;
```

| Tipo | Declaración | Uso |
| --- | --- | --- |
| **Cursor ligado** (*bound*) | `CURSOR [(parámetros)] FOR consulta` | La consulta se fija al declararlo |
| **Cursor no ligado** | Variable de tipo `refcursor` | La consulta se indica al abrirlo (`OPEN c FOR consulta` u `OPEN c FOR EXECUTE texto`) |
| **Cursor devuelto** | La función devuelve un `refcursor` | El llamante recibe un cursor abierto y obtiene filas con `FETCH` en la misma transacción; permite devolver resultados grandes por partes |

Operaciones: `OPEN`, `FETCH` (con dirección: `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ABSOLUTE n`, `RELATIVE n`, en cursores desplazables), `MOVE`, `CLOSE`, y `UPDATE ... WHERE CURRENT OF cursor` para modificar la fila actual.

Los cursores se cierran automáticamente al terminar la **transacción** (salvo cursores `WITH HOLD` del SQL, no de PL/pgSQL). Dentro de procedimientos con `COMMIT` intermedio, los bucles `FOR` sobre consultas siguen funcionando: PostgreSQL convierte el cursor en uno que sobrevive al `COMMIT` ([S7D3](S7D3_PROCEDIMIENTOS.md)).

### 4.4. Expresiones simples y su caché

Las expresiones que no acceden a tablas (`v_a + v_b`, `v_texto || 'x'`, `coalesce(v_x, 0)`, comparaciones) se evalúan por la **ruta de expresiones simples**: se preparan una vez y luego se evalúan directamente sin pasar por todo el ejecutor. Es mucho más rápida que una consulta, pero sigue siendo más lenta que el código compilado. Consecuencias:

- Los cálculos numéricos intensivos en bucles (millones de iteraciones) son lentos en PL/pgSQL comparados con otros lenguajes. Para cálculo intensivo, se usan funciones SQL sobre conjuntos, funciones en C o lenguajes como PL/Python (según el caso).
- Asignar a variables de tipos con **modificadores** (`numeric(12,2)`, `varchar(20)`) obliga a aplicar la conversión en cada asignación; los tipos sin modificador son algo más eficientes en bucles intensivos.

### 4.5. Resolución de nombres: variables frente a columnas

Dentro de una sentencia SQL en PL/pgSQL, un identificador como `cliente_id` puede referirse a una **columna** de una tabla o a una **variable** (o parámetro) de la función. Si existen ambos, hay ambigüedad:

```sql
CREATE FUNCTION saldo_de(cliente_id bigint) RETURNS numeric
LANGUAGE plpgsql AS $$
DECLARE v numeric;
BEGIN
    SELECT saldo INTO v FROM cuenta WHERE cuenta_id = cliente_id;   -- ¿columna o parámetro?
    RETURN v;
END; $$;
```

El parámetro `plpgsql.variable_conflict` controla qué ocurre:

| Valor | Comportamiento |
| --- | --- |
| **`error`** (por defecto) | Error de compilación de la sentencia: `column reference "cliente_id" is ambiguous` |
| `use_variable` | Prevalece la variable (comportamiento de versiones antiguas) |
| `use_column` | Prevalece la columna (comportamiento de PL/SQL de Oracle) |

Puede fijarse por función con la directiva `#variable_conflict use_column` al principio del cuerpo. La práctica recomendada es **evitar el conflicto**: prefijos en los parámetros (`p_`) y variables (`v_`), y calificar las columnas con el alias de la tabla. Las columnas de `RETURNS TABLE (...)` son variables y son la causa más frecuente de estos conflictos.

### 4.6. Funciones PL/pgSQL y el optimizador

Desde el punto de vista de la consulta que llama a una función PL/pgSQL:

- La función es una **caja negra**: nunca se integra en línea ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 4.3).
- Su costo es el declarado (`COST`, 100 por defecto) y, si devuelve un conjunto, sus filas estimadas son las declaradas (`ROWS`, 1000 por defecto).
- Si se usa en un `WHERE` sobre millones de filas, se ejecuta **una vez por fila**, con todo el costo descrito en 4.2.

Por eso, una función PL/pgSQL usada como filtro (`WHERE es_cliente_vip(cliente_id)`) en consultas grandes suele ser una mala idea: la lógica debería expresarse como un join o una subconsulta (o una función SQL integrable).

---

## 5. Conceptos técnicos importantes

### 5.1. Inyección SQL en SQL dinámico

La **inyección SQL** ocurre cuando un valor externo se **concatena** en el texto de una sentencia y se interpreta como código:

```sql
-- VULNERABLE
EXECUTE 'SELECT * FROM cliente WHERE nombre = ''' || p_nombre || '''';
-- Con p_nombre = $$x' OR '1'='1$$ se devuelven todos los clientes;
-- con otros valores podría ejecutar sentencias adicionales.
```

Reglas para escribir SQL dinámico seguro:

| Elemento variable | Técnica segura |
| --- | --- |
| **Valores** (números, textos, fechas) | Parámetros con **`USING`** (`WHERE nombre = $1`) |
| **Identificadores** (tablas, columnas, esquemas) | `format('%I', ...)` o `quote_ident()` |
| Literales que no pueden pasarse como parámetros (por ejemplo, dentro de DDL) | `format('%L', ...)` o `quote_literal()` / `quote_nullable()` |
| Palabras clave o fragmentos de sintaxis (`ASC`/`DESC`, operadores) | **Lista blanca**: comparar con los valores permitidos y rechazar cualquier otro |

Combinado con `SECURITY DEFINER`, el SQL dinámico vulnerable permite a cualquier usuario con `EXECUTE` sobre la función ejecutar sentencias con los privilegios del propietario. Es uno de los puntos que el DBA debe revisar en toda auditoría de código.

### 5.2. Mensajes y aserciones

```sql
RAISE NOTICE 'Procesadas % filas en la tabla %', v_filas, v_tabla;
RAISE WARNING 'Cliente % sin región asignada', v_cliente;
RAISE EXCEPTION 'Saldo insuficiente' USING ERRCODE = 'P0001', HINT = 'Verifique el límite de crédito';
ASSERT v_total >= 0, 'El total no puede ser negativo';
```

- **`RAISE`** con niveles `DEBUG`, `LOG`, `INFO`, `NOTICE`, `WARNING` emite mensajes; con **`EXCEPTION`** (el nivel por defecto) lanza un error que aborta la sentencia. Qué niveles llegan al cliente y cuáles al log del servidor depende de `client_min_messages` y `log_min_messages`. El manejo de errores se desarrolla en [S7D5](S7D5_MANEJO_EXCEPCIONES.md).
- **`ASSERT`** comprueba una condición que **debería ser siempre cierta** (un invariante del programa) y lanza un error si no lo es. Puede desactivarse globalmente con `plpgsql.check_asserts = off`, por lo que no debe usarse para validar datos de entrada.

### 5.3. Advertencias y comprobaciones adicionales del compilador

Los parámetros **`plpgsql.extra_warnings`** y **`plpgsql.extra_errors`** activan comprobaciones adicionales durante la compilación o la ejecución:

| Comprobación | Detecta |
| --- | --- |
| `shadowed_variables` | Variables que ocultan a otras de un bloque exterior o a parámetros |
| `strict_multi_assignment` | Asignaciones `INTO` con distinto número de columnas que de variables |
| `too_many_rows` | `SELECT INTO` sin `STRICT` que devuelve más de una fila |
| `all` | Todas las anteriores |

Activarlas como **errores** en los entornos de desarrollo y pruebas (`plpgsql.extra_errors = 'all'`) y como **advertencias** en producción es una buena práctica de calidad.

### 5.4. Herramientas de desarrollo y diagnóstico

| Herramienta | Tipo | Función |
| --- | --- | --- |
| **`plpgsql_check`** | Extensión externa | Análisis estático completo: sentencias SQL internas, tipos, variables no usadas, problemas de rendimiento; también incluye un perfilador |
| **`plprofiler`** | Extensión externa | Perfilado: tiempo por línea y por función |
| **`pldebugger`** (`pldbgapi`) | Extensión externa | Depuración paso a paso desde herramientas gráficas (por ejemplo, pgAdmin) |
| **`auto_explain`** con `log_nested_statements` | Extensión de la distribución | Planes de las sentencias lentas ejecutadas dentro de funciones |
| **`pg_stat_statements`** con `track = 'all'` | Extensión de la distribución | Estadísticas de las sentencias internas |
| **`pg_stat_user_functions`** con `track_functions` | Sistema | Llamadas y tiempo por función |
| `RAISE NOTICE` / `GET DIAGNOSTICS ... PG_CONTEXT` | Lenguaje | Trazas manuales |

### 5.5. Arreglos y procesamiento por lotes

Cuando una función recibe o procesa **muchos elementos**, los arreglos permiten mantener el trabajo en el plano de los conjuntos:

```sql
-- En lugar de un INSERT por elemento dentro de un bucle:
INSERT INTO etiqueta_producto (producto_id, etiqueta)
SELECT p_producto, e
FROM   unnest(p_etiquetas) AS e;              -- p_etiquetas: text[]

-- Actualizar muchas filas con valores distintos en una sola sentencia
UPDATE producto p
SET    precio = v.precio
FROM   unnest(p_ids, p_precios) AS v(producto_id, precio)   -- dos arreglos en paralelo
WHERE  p.producto_id = v.producto_id;
```

`unnest` convierte los arreglos en filas, que se procesan con una sola sentencia. Es la forma eficiente de recibir lotes desde una aplicación en una sola llamada.

### 5.6. PL/pgSQL frente a PL/SQL

| Aspecto | PL/pgSQL | PL/SQL (Oracle, Semana 8) |
| --- | --- | --- |
| Estructura de bloques | `DECLARE` / `BEGIN` / `EXCEPTION` / `END` | Igual |
| Organización | Funciones y procedimientos sueltos | Además, **paquetes** con estado de sesión |
| `SELECT INTO` sin filas | NULL sin error (salvo `STRICT`) | Error `NO_DATA_FOUND` |
| Variables globales de sesión | No (se simulan con `current_setting` o tablas temporales) | Variables de paquete |
| Compilación | En la primera llamada de cada sesión; sin validación de las sentencias SQL al crear | Al crear: el código se compila y se valida contra el diccionario; estado `VALID`/`INVALID` |
| Procesamiento masivo | Sentencias por conjuntos, arreglos con `unnest` | `BULK COLLECT`, `FORALL` |
| Bloques `EXCEPTION` | Cada uno crea una **subtransacción** (costo) | Sin subtransacción; costo bajo |
| Funciones con `COMMIT` | No (solo procedimientos) | Sí, con restricciones |

---

## 6. Ejemplos ilustrativos

### 6.1. Función con validaciones y varias sentencias

```sql
CREATE FUNCTION transferir(p_origen bigint, p_destino bigint, p_monto numeric)
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
    v_saldo        cuenta.saldo%TYPE;
    v_movimiento   bigint;
BEGIN
    IF p_monto <= 0 THEN
        RAISE EXCEPTION 'Monto inválido: %', p_monto;
    END IF;

    -- Bloquear ambas cuentas en orden de id para evitar deadlocks
    PERFORM 1 FROM cuenta
    WHERE  cuenta_id IN (p_origen, p_destino)
    ORDER  BY cuenta_id
    FOR UPDATE;

    SELECT c.saldo INTO STRICT v_saldo
    FROM   cuenta c
    WHERE  c.cuenta_id = p_origen;

    IF v_saldo < p_monto THEN
        RAISE EXCEPTION 'Saldo insuficiente en cuenta %: % < %', p_origen, v_saldo, p_monto;
    END IF;

    UPDATE cuenta SET saldo = saldo - p_monto WHERE cuenta_id = p_origen;
    UPDATE cuenta SET saldo = saldo + p_monto WHERE cuenta_id = p_destino;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Cuenta destino inexistente: %', p_destino;
    END IF;

    INSERT INTO movimiento (origen, destino, monto, fecha)
    VALUES (p_origen, p_destino, p_monto, now())
    RETURNING movimiento_id INTO v_movimiento;

    RETURN v_movimiento;
END;
$$;
```

Qué ilustra:

- **`%TYPE`** para que la variable tenga el tipo de la columna.
- **Bloqueo en orden determinista** de las dos cuentas, para evitar deadlocks entre transferencias cruzadas ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 4.6).
- **`INTO STRICT`**: si la cuenta de origen no existe, se produce `NO_DATA_FOUND` en lugar de continuar con un saldo NULL.
- **`FOUND`** tras el segundo `UPDATE` para detectar una cuenta destino inexistente.
- Cualquier `RAISE EXCEPTION` aborta la sentencia que llamó a la función, y con ella todos los cambios hechos dentro (atomicidad).

### 6.2. Función que devuelve un conjunto

```sql
CREATE FUNCTION resumen_tablas(p_esquema text)
RETURNS TABLE (tabla text, filas_estimadas bigint, tamano text)
LANGUAGE plpgsql
AS $$                       -- VOLATILE por defecto: pg_total_relation_size() es volátil
DECLARE
    r record;
BEGIN
    FOR r IN
        SELECT c.oid, c.relname, c.reltuples
        FROM   pg_class c
        JOIN   pg_namespace n ON n.oid = c.relnamespace
        WHERE  n.nspname = p_esquema
        AND    c.relkind IN ('r', 'p')
        ORDER  BY pg_total_relation_size(c.oid) DESC
    LOOP
        tabla           := r.relname;
        filas_estimadas := r.reltuples::bigint;
        tamano          := pg_size_pretty(pg_total_relation_size(r.oid));
        RETURN NEXT;
    END LOOP;
END;
$$;

SELECT * FROM resumen_tablas('ventas');
```

Las columnas de `RETURNS TABLE` (`tabla`, `filas_estimadas`, `tamano`) son variables; `RETURN NEXT` sin argumento añade una fila con sus valores actuales. Este caso concreto podría escribirse como una sola consulta con `RETURN QUERY` (o como función SQL); la versión con bucle se muestra para ilustrar `RETURN NEXT`, útil cuando cada fila requiere lógica adicional.

### 6.3. SQL dinámico seguro

```sql
CREATE FUNCTION contar_filas(p_esquema text, p_tabla text, p_desde date)
RETURNS bigint
LANGUAGE plpgsql
STABLE
AS $$
DECLARE
    v_total bigint;
BEGIN
    EXECUTE format('SELECT count(*) FROM %I.%I WHERE fecha >= $1', p_esquema, p_tabla)
       INTO v_total
       USING p_desde;
    RETURN v_total;
END;
$$;
```

- `%I` entrecomilla los identificadores si contienen mayúsculas, espacios o caracteres especiales, y neutraliza cualquier intento de inyectar sintaxis en el nombre.
- El valor `p_desde` se pasa con `USING`, como parámetro, nunca concatenado.

### 6.4. Procesamiento fila a fila frente a por conjuntos

```sql
-- Versión fila a fila (evitar)
CREATE FUNCTION recalcular_categorias_lento() RETURNS void LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
    FOR r IN SELECT cliente_id FROM cliente LOOP
        UPDATE cliente
        SET    categoria = CASE
                             WHEN (SELECT sum(total) FROM pedido p WHERE p.cliente_id = r.cliente_id) > 100000 THEN 'ORO'
                             WHEN (SELECT sum(total) FROM pedido p WHERE p.cliente_id = r.cliente_id) > 10000  THEN 'PLATA'
                             ELSE 'BRONCE'
                           END
        WHERE  cliente_id = r.cliente_id;
    END LOOP;
END; $$;

-- Versión por conjuntos (preferible)
CREATE FUNCTION recalcular_categorias() RETURNS bigint LANGUAGE plpgsql AS $$
DECLARE v_filas bigint;
BEGIN
    UPDATE cliente c
    SET    categoria = CASE
                         WHEN t.total > 100000 THEN 'ORO'
                         WHEN t.total > 10000  THEN 'PLATA'
                         ELSE 'BRONCE'
                       END
    FROM  (SELECT c2.cliente_id, coalesce(sum(p.total), 0) AS total
           FROM   cliente c2
           LEFT JOIN pedido p ON p.cliente_id = c2.cliente_id
           GROUP  BY c2.cliente_id) t
    WHERE  t.cliente_id = c.cliente_id
    AND    c.categoria IS DISTINCT FROM CASE
                                          WHEN t.total > 100000 THEN 'ORO'
                                          WHEN t.total > 10000  THEN 'PLATA'
                                          ELSE 'BRONCE'
                                        END;
    GET DIAGNOSTICS v_filas = ROW_COUNT;
    RETURN v_filas;
END; $$;
```

La primera versión ejecuta, por cada cliente, un `UPDATE` con dos subconsultas agregadas. La segunda calcula todos los totales con un solo agregado, actualiza solo los clientes cuya categoría **cambia** (evitando escrituras, WAL y tuplas muertas innecesarias; [S4D3](S4D3_DDL_DML.md), sección 4.7) y devuelve cuántos se modificaron.

### 6.5. Conflicto de nombres y su solución

```sql
-- Falla al ejecutarse: "column reference "cliente_id" is ambiguous"
CREATE FUNCTION pedidos_cliente(cliente_id bigint)
RETURNS TABLE (pedido_id bigint, total numeric)
LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY SELECT pedido_id, total FROM pedido WHERE cliente_id = cliente_id;
END; $$;

-- Corrección: prefijos en los parámetros y columnas calificadas
CREATE FUNCTION pedidos_cliente(p_cliente_id bigint)
RETURNS TABLE (pedido_id bigint, total numeric)
LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY
    SELECT p.pedido_id, p.total FROM pedido p WHERE p.cliente_id = p_cliente_id;
END; $$;
```

En la primera versión hay tres conflictos: `cliente_id` (parámetro y columna), y `pedido_id` y `total` (columnas de `RETURNS TABLE` y columnas de `pedido`). El error aparece **al ejecutar** la función por primera vez, no al crearla.

### 6.6. Bloque `DO` administrativo con lotes

```sql
-- Crear las particiones mensuales de 2027 para la tabla particionada ventas.pedido_hist
DO $$
DECLARE
    v_inicio date;
    v_fin    date;
    v_nombre text;
BEGIN
    FOR m IN 1..12 LOOP
        v_inicio := make_date(2027, m, 1);
        v_fin    := (v_inicio + interval '1 month')::date;
        v_nombre := format('pedido_hist_%s', to_char(v_inicio, 'YYYY_MM'));

        IF NOT EXISTS (SELECT 1 FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
                       WHERE n.nspname = 'ventas' AND c.relname = v_nombre) THEN
            EXECUTE format('CREATE TABLE ventas.%I PARTITION OF ventas.pedido_hist
                            FOR VALUES FROM (%L) TO (%L)', v_nombre, v_inicio, v_fin);
            RAISE NOTICE 'Creada partición %', v_nombre;
        END IF;
    END LOOP;
END;
$$;
```

Un ejemplo típico de automatización del DBA: el bucle `FOR m IN 1..12` declara implícitamente la variable entera `m`; el DDL se construye con `format`, usando `%I` para el nombre y `%L` para los límites (que no pueden pasarse como parámetros en un DDL); la comprobación previa hace el script **idempotente** (se puede ejecutar varias veces sin error). El particionamiento se estudiará más adelante en el plan.

### 6.7. Detectar sentencias internas lentas

```sql
-- En la sesión de diagnóstico (o en postgresql.conf para todo el servidor)
LOAD 'auto_explain';
SET auto_explain.log_min_duration = '200ms';
SET auto_explain.log_nested_statements = on;
SET auto_explain.log_analyze = on;

SELECT recalcular_categorias_lento();
-- El log del servidor mostrará los planes de las sentencias internas que superen 200 ms
```

Sin `log_nested_statements`, solo se registraría el plan de `SELECT recalcular_categorias_lento()`, que no dice nada de lo que ocurre dentro. `log_analyze` añade tiempos reales, con un sobrecosto considerable: se usa en sesiones de diagnóstico, no de forma permanente.

---

## 7. Enfoque profesional DBA

- **Promover el procesamiento por conjuntos:** revisar los bucles que ejecutan sentencias SQL por fila y proponer sentencias únicas, uso de arreglos con `unnest`, o lotes con `COMMIT` intermedio en procedimientos ([S7D3](S7D3_PROCEDIMIENTOS.md)).
- **Exigir SQL dinámico seguro:** `USING` para valores, `format('%I')`/`quote_ident` para identificadores, listas blancas para fragmentos de sintaxis. Revisar especialmente las funciones `SECURITY DEFINER` con `EXECUTE`.
- **Aplicar convenciones de nombres** (`p_`, `v_`, columnas calificadas) para evitar conflictos variable/columna, y mantener `plpgsql.variable_conflict = error`.
- **Usar `INTO STRICT`** cuando se espera exactamente una fila, y comprobar `FOUND` o `ROW_COUNT` tras las modificaciones relevantes.
- **Incorporar análisis estático** (`plpgsql_check`) y comprobaciones adicionales (`plpgsql.extra_errors`) en los entornos de desarrollo y en los procesos de despliegue: los errores en sentencias SQL internas no se detectan al crear la función.
- **Diagnosticar el rendimiento** con las herramientas adecuadas: `pg_stat_user_functions`, `pg_stat_statements.track = 'all'`, `auto_explain.log_nested_statements`, perfiladores; considerar el efecto de los planes genéricos (`plan_cache_mode` por función) en datos sesgados.
- **Entender el costo por sesión** de la compilación y la caché de planes, y su relación con el uso de *poolers* de conexiones.
- **Usar PL/pgSQL para la automatización administrativa** (bloques `DO`, funciones de mantenimiento) con scripts idempotentes, identificadores protegidos y mensajes de progreso.
- **Gestionar el código como cualquier otro código:** control de versiones, revisiones, pruebas automatizadas y despliegue mediante migraciones ([S4D3](S4D3_DDL_DML.md), sección 5.5).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Bucles con una sentencia SQL por fila | Rendimiento uno o dos órdenes de magnitud peor | Sentencias por conjuntos, `unnest`, lotes |
| `SELECT INTO` sin `STRICT` | Continúa con NULL o con una fila arbitraria | `INTO STRICT` cuando se espera una fila |
| Errores en sentencias SQL de ramas no probadas | Fallos en producción | `plpgsql_check`, pruebas de cobertura |
| Parámetros o columnas de `RETURNS TABLE` con el mismo nombre que columnas | Error de ambigüedad al ejecutar | Prefijos y columnas calificadas |
| Concatenación de valores en `EXECUTE` | Inyección SQL | `USING`, `format('%I'/'%L')` |
| `EXECUTE` en bucles de alta frecuencia | Planificación en cada ejecución | SQL estático cuando la estructura es fija |
| Plan genérico inadecuado para datos sesgados | Función lenta tras varias llamadas en la sesión | `SET plan_cache_mode = force_custom_plan` en la función, o SQL dinámico |
| `RETURN NEXT` / `RETURN QUERY` con resultados enormes | Materialización completa en memoria o disco | Devolver un `refcursor`, paginar o procesar en el servidor |
| Función PL/pgSQL usada en `WHERE` sobre muchas filas | Ejecución por fila como caja negra | Join, subconsulta o función SQL integrable |
| Cálculo numérico intensivo en bucles | Lentitud del intérprete | Expresiones SQL por conjuntos, C u otro lenguaje |
| Bloques `EXCEPTION` dentro de bucles | Una subtransacción por iteración | Ver [S7D5](S7D5_MANEJO_EXCEPCIONES.md) |
| `ASSERT` para validar datos de entrada | Puede estar desactivado (`plpgsql.check_asserts`) | `RAISE EXCEPTION` para validaciones |
| Muchas conexiones de corta vida | Compilación repetida de funciones en cada sesión | *Pooler* de conexiones |
| Migración de PL/SQL a PL/pgSQL | Diferencias en `SELECT INTO`, paquetes, excepciones, `COMMIT` | Revisión función a función; herramientas de migración como apoyo |

---

## 9. Resumen conceptual

- **PL/pgSQL** es el lenguaje procedural nativo de PostgreSQL, inspirado en PL/SQL: añade variables, control de flujo, cursores, SQL dinámico y manejo de errores, y se ejecuta en el servidor.
- El código se organiza en **bloques** (`DECLARE`, `BEGIN`, `EXCEPTION`, `END`) anidables; `BEGIN` no inicia transacciones. Los bloques **`DO`** ejecutan código sin crear funciones.
- Las variables admiten cualquier tipo SQL, **`%TYPE`**, **`%ROWTYPE`** y **`record`**; sin valor inicial valen NULL.
- **`SELECT ... INTO`** sin `STRICT` no falla si no hay filas o hay varias; **`INTO STRICT`** exige exactamente una. **`FOUND`** y **`GET DIAGNOSTICS ROW_COUNT`** informan del resultado de la última sentencia; **`PERFORM`** descarta resultados; **`RETURNING INTO`** recoge valores de las modificaciones.
- Las funciones de conjunto devuelven filas con **`RETURN NEXT`** y **`RETURN QUERY`**, que se **acumulan** antes de entregarse.
- Internamente, la función se **compila en la primera llamada de cada sesión**; las sentencias SQL internas se **preparan** con SPI y sus planes se **cachean** (cinco planes personalizados y luego, posiblemente, uno genérico). Los errores en sentencias SQL no se detectan al crear la función.
- Cada sentencia SQL tiene un costo fijo de ejecución: los **bucles fila a fila** son la principal causa de lentitud. PL/pgSQL debe **orquestar** SQL por conjuntos, no reemplazarlo.
- Los **cursores** (implícitos en `FOR ... IN consulta`, explícitos o `refcursor`) recorren resultados grandes con memoria acotada.
- El **SQL dinámico** (`EXECUTE`) se planifica en cada ejecución y debe construirse con **`USING`** para valores y **`format('%I')`** para identificadores, para evitar la **inyección SQL**.
- Los conflictos entre **variables y columnas** producen errores por defecto; se evitan con prefijos y columnas calificadas.
- Herramientas como **`plpgsql_check`**, `plpgsql.extra_errors`, `auto_explain` (sentencias anidadas) y `pg_stat_user_functions` son esenciales para la calidad y el diagnóstico del código PL/pgSQL.

---

## Referencias y documentación oficial

- [PostgreSQL — PL/pgSQL: SQL Procedural Language (capítulo completo)](https://www.postgresql.org/docs/current/plpgsql.html)
- [PostgreSQL — PL/pgSQL: Structure](https://www.postgresql.org/docs/current/plpgsql-structure.html)
- [PostgreSQL — PL/pgSQL: Declarations](https://www.postgresql.org/docs/current/plpgsql-declarations.html)
- [PostgreSQL — PL/pgSQL: Basic Statements (`SELECT INTO`, `PERFORM`, `EXECUTE`, `GET DIAGNOSTICS`)](https://www.postgresql.org/docs/current/plpgsql-statements.html)
- [PostgreSQL — PL/pgSQL: Control Structures](https://www.postgresql.org/docs/current/plpgsql-control-structures.html)
- [PostgreSQL — PL/pgSQL: Cursors](https://www.postgresql.org/docs/current/plpgsql-cursors.html)
- [PostgreSQL — PL/pgSQL: Errors and Messages (`RAISE`, `ASSERT`)](https://www.postgresql.org/docs/current/plpgsql-errors-and-messages.html)
- [PostgreSQL — PL/pgSQL Under the Hood (sustitución de variables, caché de planes)](https://www.postgresql.org/docs/current/plpgsql-implementation.html)
- [PostgreSQL — Tips for Developing in PL/pgSQL (`extra_warnings`, `extra_errors`)](https://www.postgresql.org/docs/current/plpgsql-development-tips.html)
- [PostgreSQL — Porting from Oracle PL/SQL](https://www.postgresql.org/docs/current/plpgsql-porting.html)
- [PostgreSQL — DO](https://www.postgresql.org/docs/current/sql-do.html)
- [PostgreSQL — `format()` y funciones de cadenas](https://www.postgresql.org/docs/current/functions-string.html)
- [PostgreSQL — Server Programming Interface (SPI)](https://www.postgresql.org/docs/current/spi.html)
- [PostgreSQL — `auto_explain`](https://www.postgresql.org/docs/current/auto-explain.html)
- [plpgsql_check — Repositorio y documentación](https://github.com/okbob/plpgsql_check)
- [plprofiler — Repositorio y documentación](https://github.com/bigsql/plprofiler)

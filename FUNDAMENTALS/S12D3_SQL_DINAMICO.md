# SQL dinámico

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** la sintaxis básica del SQL dinámico y las reglas elementales contra la inyección se presentaron en [S7D2](S7D2_PLPGSQL.md) (secciones 3.4, 5.1 y 6.3: `EXECUTE`, `USING`, `format()` con `%I`/`%L`, listas blancas) y en [S8D1](S8D1_PLSQL_ORACLE.md) (secciones 3.6 y 6.5: `EXECUTE IMMEDIATE`). Este documento profundiza: **cuándo** está justificado el SQL dinámico y qué alternativas existen (predicados opcionales, macros SQL de Oracle, funciones SQL integrables); el SQL dinámico **nativo** de Oracle (`EXECUTE IMMEDIATE` con `USING`, `RETURNING`, `BULK COLLECT`; `OPEN ... FOR`) y el paquete **`DBMS_SQL`** para sentencias con número de columnas o parámetros desconocido; en PostgreSQL, `EXECUTE`, `RETURN QUERY EXECUTE`, `FOR ... IN EXECUTE`, `OPEN ... FOR EXECUTE`, `PREPARE`/`EXECUTE` de SQL y la validación de identificadores con tipos `reg*`; el impacto en el **rendimiento** (variables de enlace frente a literales, análisis completos, `CURSOR_SHARING`, planes por ejecución); la **seguridad** a fondo (inyección por identificadores, inyección de segundo orden, inyección lateral por NLS en Oracle, `DBMS_ASSERT`, derechos del definidor y del invocador, roles en unidades con derechos del definidor, `search_path`); la pérdida de **dependencias** y de comprobaciones en compilación; y la **auditoría y depuración** del código dinámico. Los cursores se estudiaron en [S12D2](S12D2_CURSORES.md); el procesamiento masivo se estudia en [S12D5](S12D5_BULK_PROCESSING.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

El **SQL dinámico** es SQL cuyo **texto se construye en tiempo de ejecución** y se envía al motor para que lo analice y ejecute en ese momento. Se opone al **SQL estático**, cuyo texto está fijado en el código del programa y que el compilador de PL/SQL o PL/pgSQL conoce de antemano.

Es una herramienta imprescindible para ciertas tareas:

- Sentencias cuya **estructura** depende de datos: el nombre de una tabla o partición, la lista de columnas, el orden, los filtros opcionales.
- **DDL** desde PL/SQL (que no admite DDL estático) o desde PL/pgSQL con nombres variables.
- Utilidades **genéricas** de administración: recorrer el catálogo y actuar sobre muchos objetos (mantenimiento de particiones, concesión de privilegios, recálculo de estadísticas).

Y es también una de las fuentes principales de problemas en el código de base de datos:

| Problema | Consecuencia |
| --- | --- |
| **Inyección SQL** | Un atacante (o un dato malicioso) ejecuta sentencias no previstas, a menudo con los privilegios del propietario del código |
| **Literales en lugar de parámetros** | En Oracle, análisis completos constantes y saturación de la *library cache*; en ambos, planificación en cada ejecución |
| **Pérdida de comprobaciones** | Errores (columnas inexistentes, tipos) que solo aparecen al ejecutar; dependencias que el catálogo no registra |
| **Depuración difícil** | El texto ejecutado no está en el código fuente |

El DBA revisa, audita y a menudo escribe SQL dinámico (scripts de administración), por lo que debe dominar tanto sus capacidades como sus riesgos.

---

## 2. Fundamentos y conceptos

### 2.1. Cuándo está justificado

| Necesidad | ¿Requiere SQL dinámico? |
| --- | --- |
| Valores variables en filtros (`WHERE cliente_id = :id`) | **No**: variables en SQL estático |
| Nombre de tabla, columna o esquema variable | **Sí** |
| Lista de columnas variable (proyecciones definidas por el usuario) | Sí |
| `ORDER BY` por columna elegida | Sí, o `CASE` en `ORDER BY` con SQL estático (menos eficiente para índices) |
| Filtros **opcionales** (búsquedas con muchos criterios) | No obligatorio, pero a menudo **mejor** con SQL dinámico (sección 5.4) |
| DDL en PL/SQL | **Sí** (PL/SQL no admite DDL estático) |
| DDL en PL/pgSQL con nombres fijos | No (PL/pgSQL admite DDL estático); sí con nombres variables |
| Sentencias con número de columnas o parámetros desconocido hasta la ejecución | Sí (en Oracle, `DBMS_SQL`) |
| Operaciones sobre "la partición del mes" o tablas por cliente | Sí (o rediseño con particionamiento declarativo) |

Regla general: **SQL estático siempre que sea posible**; SQL dinámico solo para lo que varía la **estructura**, y con los **valores** siempre como parámetros.

### 2.2. Elementos de una sentencia dinámica

| Elemento que varía | Cómo incorporarlo de forma segura |
| --- | --- |
| **Valores** | **Variables de enlace** / parámetros (`USING`): no forman parte del texto |
| **Identificadores** | Validación contra el catálogo o con funciones de comprobación, y **entrecomillado** (`format('%I')`, `quote_ident`, `DBMS_ASSERT.ENQUOTE_NAME`) |
| **Palabras clave y operadores** (`ASC`/`DESC`, `AND`/`OR`, `=`/`>`) | **Lista blanca** en el código: nunca texto procedente del exterior |
| Fragmentos de SQL arbitrarios (filtros escritos por el usuario) | **No admitirlos**; ofrecer una interfaz estructurada (campo, operador de una lista, valor) |
| Literales en DDL (que no admite parámetros) | Entrecomillado de literales (`format('%L')`, `quote_literal`, `DBMS_ASSERT.ENQUOTE_LITERAL`) |

### 2.3. Oracle: SQL dinámico nativo

| Forma | Uso |
| --- | --- |
| `EXECUTE IMMEDIATE texto` | DDL, DML o consultas de una fila |
| `... INTO var1, var2` | Resultado de una fila |
| `... BULK COLLECT INTO coleccion` | Resultado de varias filas en colecciones |
| `... USING [IN \| OUT \| IN OUT] valor` | Variables de enlace (`:1`, `:nombre`) en orden de **posición** |
| `... RETURNING INTO` / `RETURNING BULK COLLECT INTO` | Valores devueltos por DML |
| `OPEN cursor_ref FOR texto USING ...` | Consultas de varias filas en un `REF CURSOR` |
| Bloques PL/SQL anónimos | `EXECUTE IMMEDIATE 'BEGIN pkg.proc(:a, :b); END;' USING IN x, OUT y` |

Particularidades:

- Las variables de enlace se asocian por **posición** en sentencias SQL (aunque tengan nombre: `:a` y `:a` repetidos cuentan como dos posiciones); en bloques PL/SQL anónimos, por **nombre** (un nombre repetido se enlaza una vez).
- Las variables de enlace no pueden sustituir **identificadores** ni palabras clave, ni usarse en DDL.
- El texto **no** debe terminar en punto y coma (salvo los bloques PL/SQL, que terminan en `END;`).
- Un `EXECUTE IMMEDIATE` de DDL realiza un **`COMMIT` implícito** antes y después ([S11D2](S11D2_ACID.md), sección 2.3).

### 2.4. Oracle: `DBMS_SQL`

El paquete `DBMS_SQL` expone el ciclo de vida completo del cursor ([S12D2](S12D2_CURSORES.md), sección 2.1) paso a paso:

```text
OPEN_CURSOR → PARSE → BIND_VARIABLE (×n) → DEFINE_COLUMN (×m) → EXECUTE → FETCH_ROWS / COLUMN_VALUE (bucle) → CLOSE_CURSOR
```

| Usarlo cuando | Motivo |
| --- | --- |
| El **número o los tipos de las columnas** del resultado no se conocen hasta la ejecución | `DESCRIBE_COLUMNS` / `DESCRIBE_COLUMNS3` devuelve la estructura del resultado |
| El **número de variables de enlace** no se conoce de antemano | Enlace en bucle con `BIND_VARIABLE` (el SQL dinámico nativo exige conocerlas al escribir el `USING`) |
| Se quiere **analizar una vez y ejecutar muchas** con valores distintos explícitamente | El cursor se mantiene abierto entre ejecuciones |
| Se necesita describir una consulta sin ejecutarla | Herramientas genéricas (exportadores, generadores de informes) |

Desde 11g, `DBMS_SQL.TO_REFCURSOR` y `DBMS_SQL.TO_CURSOR_NUMBER` convierten entre un cursor de `DBMS_SQL` y un `REF CURSOR`, combinando la flexibilidad del enlace de `DBMS_SQL` con la comodidad de devolver un `SYS_REFCURSOR`. Por seguridad, Oracle 11g+ comprueba que el cursor de `DBMS_SQL` se use desde la misma sesión y usuario que lo abrió (protección contra el secuestro de cursores, controlada por el parámetro `security_level` de `OPEN_CURSOR`).

### 2.5. PostgreSQL: formas de SQL dinámico

| Forma | Uso |
| --- | --- |
| `EXECUTE texto [INTO [STRICT] vars] [USING valores]` | Sentencias de cualquier tipo; resultado de una fila (sin `STRICT`, toma la primera fila si hay varias) |
| `RETURN QUERY EXECUTE texto USING ...` | Devolver el resultado de una consulta dinámica desde una función de conjunto |
| `FOR fila IN EXECUTE texto USING ... LOOP` | Recorrer el resultado |
| `OPEN cursor FOR EXECUTE texto USING ...` | Abrir un `refcursor` con una consulta dinámica |
| `PREPARE nombre (tipos) AS sentencia` / `EXECUTE nombre (valores)` / `DEALLOCATE` | Sentencias preparadas a nivel **SQL** (de sesión); no confundir con `EXECUTE` de PL/pgSQL |
| `format('... %I ... %L ... %s', ...)` | Construcción del texto con entrecomillado |
| `\gexec` en `psql` | Ejecuta como sentencias las filas devueltas por una consulta (muy útil en scripts de administración) |

Los parámetros de `USING` (`$1`, `$2`...) se pasan con su **tipo**: no hay conversión a texto ni dependencia de configuraciones regionales, y la sentencia puede planificarse con los valores reales.

### 2.6. Alternativas al SQL dinámico

| Alternativa | Motor | Descripción |
| --- | --- | --- |
| **Macros SQL** (`SQL_MACRO`) | Oracle 19c (macros de tabla desde una actualización de 19c) y 21c+ (macros escalares) | Funciones PL/SQL que devuelven **texto SQL** que el optimizador **inserta** en la consulta en tiempo de análisis; parametrizan estructura (por ejemplo, la tabla de una consulta) con comprobación por el optimizador y sin el coste de cambiar de contexto |
| **Funciones SQL integrables** | PostgreSQL | Funciones `LANGUAGE sql` que el optimizador sustituye por su cuerpo ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 4.3) |
| Vistas y particionamiento declarativo | Ambos | Evitan elegir "la tabla del mes" en el código |
| `CASE` en `ORDER BY` o en predicados | Ambos | Para unos pocos casos fijos, a costa de planes menos específicos |
| Generar código en el despliegue | Ambos | Las variantes se generan como SQL estático al desplegar, no en cada ejecución |

---

## 3. Arquitectura y componentes

### 3.1. Qué ocurre al ejecutar SQL dinámico

| Paso | SQL estático en PL/SQL o PL/pgSQL | SQL dinámico |
| --- | --- | --- |
| Comprobación de sintaxis y objetos | Al **compilar** (PL/SQL) o en la primera ejecución (PL/pgSQL) | En **cada ejecución** del texto (o cuando el texto cambia) |
| Dependencias en el catálogo | **Registradas** (`DBA_DEPENDENCIES`; en PostgreSQL, solo para funciones SQL con `BEGIN ATOMIC`) | **No registradas** |
| Invalidación al cambiar un objeto | La unidad se invalida y se recompila (Oracle) | Nada: el error aparece al ejecutar |
| Plan | Cacheado con la unidad (PL/pgSQL, por sesión) o compartido (Oracle) | PostgreSQL: **planificado en cada `EXECUTE`**; Oracle: compartido en la *library cache* si el texto coincide exactamente |
| Privilegios | Comprobados al compilar (Oracle, con los privilegios directos del propietario) | Comprobados al ejecutar |

### 3.2. Oracle: variables de enlace, literales y `CURSOR_SHARING`

La *library cache* identifica las sentencias por su **texto exacto** ([S12D2](S12D2_CURSORES.md), sección 3.4). Con SQL dinámico que concatena valores:

```text
SELECT * FROM pedido WHERE cliente_id = 4711
SELECT * FROM pedido WHERE cliente_id = 4712
SELECT * FROM pedido WHERE cliente_id = 4713   ← tres cursores padre, tres análisis completos
```

Con variables de enlace:

```text
SELECT * FROM pedido WHERE cliente_id = :1      ← un cursor, análisis completo una vez
```

| Mecanismo | Funcionamiento | Consideración |
| --- | --- | --- |
| **Variables de enlace** | Un solo cursor compartido | Solución correcta |
| **`CURSOR_SHARING = EXACT`** (por defecto) | Solo se comparten textos idénticos | — |
| `CURSOR_SHARING = FORCE` | Oracle sustituye los literales por variables de enlace del sistema (`:"SYS_B_0"`) antes de buscar el cursor | Remedio para aplicaciones que no se pueden corregir; efectos secundarios (planes que dependían del literal, tipos y longitudes de columnas en los resultados); no sustituye a corregir el código |
| `CURSOR_SHARING = SIMILAR` | — | Obsoleto, no debe usarse |
| *Bind peeking* y compartición adaptativa de cursores | El optimizador mira los valores de enlace al analizar y puede crear hijos con planes distintos según la selectividad | Mitiga el problema de un único plan para datos sesgados |

### 3.3. PostgreSQL: planificación del SQL dinámico

- Un `EXECUTE` de PL/pgSQL **planifica la sentencia en cada ejecución**, con los valores concretos de `USING` (equivale a un plan personalizado). Ventaja: planes adecuados para cada valor, útil con datos sesgados ([S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 3.3). Inconveniente: el coste de planificar en cada llamada, apreciable en sentencias complejas ejecutadas muchas veces.
- PostgreSQL **no** tiene una caché de planes compartida entre sesiones: concatenar literales no satura ninguna caché compartida, pero cada sentencia distinta se planifica y no se reutiliza. `pg_stat_statements` **normaliza** las constantes, por lo que las sentencias que solo difieren en literales se agrupan en sus estadísticas.
- En las aplicaciones, los controladores usan **sentencias preparadas del protocolo** (por ejemplo, JDBC con `prepareThreshold`, 5 ejecuciones por defecto, a partir de las cuales usa una sentencia preparada con nombre en el servidor) para evitar replanificar las sentencias frecuentes.
- Los parámetros (`$n`) siguen siendo imprescindibles por **seguridad** y por corrección de tipos, aunque el impacto en rendimiento de los literales sea menor que en Oracle.

### 3.4. Derechos del definidor y del invocador

| Modelo | Oracle | PostgreSQL |
| --- | --- | --- |
| **Derechos del definidor** | Por defecto (`AUTHID DEFINER`): el código se ejecuta con los privilegios del **propietario** | `SECURITY DEFINER` |
| **Derechos del invocador** | `AUTHID CURRENT_USER`: con los privilegios de quien llama; los nombres no calificados se resuelven en su esquema | Por defecto (`SECURITY INVOKER`) |

Implicaciones para el SQL dinámico:

- En Oracle, dentro de una unidad con derechos del **definidor**, los **roles están deshabilitados**: el SQL dinámico solo puede usar los privilegios concedidos **directamente** al propietario. Un procedimiento que ejecuta `EXECUTE IMMEDIATE 'SELECT ... FROM otro.tabla'` y cuyo propietario tiene el acceso a través de un rol falla con **`ORA-00942`** o **`ORA-01031`** al ejecutar, aunque la misma consulta funcione en SQL*Plus.
- Un SQL dinámico **vulnerable a inyección** en una unidad con derechos del definidor (o `SECURITY DEFINER`) permite al atacante actuar con los privilegios del propietario: un procedimiento de un esquema con privilegios de DBA, vulnerable y ejecutable por `PUBLIC`, es una **escalada de privilegios** completa.
- Las utilidades genéricas que operan sobre objetos de quien las llama (por ejemplo, "reconstruir los índices de mi esquema") suelen ser de derechos del **invocador**.
- En PostgreSQL, las funciones `SECURITY DEFINER` deben fijar el **`search_path`** (`SET search_path = esquema, pg_temp`) para que un usuario no pueda anteponer objetos suyos a los que usa la función, tanto en SQL estático como dinámico ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.3).

### 3.5. Validación de identificadores

| Técnica | PostgreSQL | Oracle |
| --- | --- | --- |
| Entrecomillar | `format('%I', x)`, `quote_ident(x)` | `DBMS_ASSERT.ENQUOTE_NAME(x, capitalize => FALSE)` |
| Comprobar que el texto es un nombre SQL válido | — (el entrecomillado lo hace seguro) | `DBMS_ASSERT.SIMPLE_SQL_NAME`, `QUALIFIED_SQL_NAME` |
| **Comprobar que el objeto existe** | Conversión a **`regclass`**, `regproc`, `regnamespace`, `regrole` (`p_tabla::regclass` falla si no existe; `to_regclass(p_tabla)` devuelve NULL) | `DBMS_ASSERT.SQL_OBJECT_NAME`, `SCHEMA_NAME`; consulta a `ALL_OBJECTS` |
| Usar el resultado validado | `format('%s', p_tabla::regclass)` genera el nombre correctamente calificado y entrecomillado | El valor devuelto por `DBMS_ASSERT` |
| Lista blanca | Comparar con un conjunto fijo o con el catálogo filtrado (por ejemplo, solo tablas del esquema `ventas`) | Igual |

Comprobar la **existencia** del objeto no basta para la seguridad: también hay que limitar **qué** objetos puede afectar la rutina (un nombre de tabla válido de otro esquema puede ser igualmente indebido).

---

## 4. Funcionamiento interno

### 4.1. Inyección SQL: variantes

| Variante | Mecanismo | Ejemplo |
| --- | --- | --- |
| **Clásica en valores** | Un valor concatenado cierra la comilla y añade código | `' OR '1'='1` en un filtro de nombre |
| **En identificadores** | Un "nombre de tabla" o "columna" contiene código | `p_tabla = 'cliente; DROP TABLE pedido; --'` (posible donde el motor admite varias sentencias en un texto, como `EXECUTE` en PostgreSQL) o `p_orden = 'nombre, (SELECT ...)'` |
| **En palabras clave** | Texto libre usado como `ASC`/`DESC` o como operador | `p_dir = 'DESC, (SELECT password FROM ...)'` |
| **De segundo orden** | Un dato se guarda sin problema y **más tarde** otro proceso lo concatena en SQL dinámico | Un nombre de cliente `x'); DELETE ...` que un proceso nocturno usa para construir sentencias |
| **Lateral por NLS** (Oracle) | Se concatena un valor de tipo **fecha o número** sin conversión explícita: Oracle lo convierte a texto con **`NLS_DATE_FORMAT`** o **`NLS_NUMERIC_CHARACTERS`** de la **sesión**, que el atacante puede cambiar (`ALTER SESSION`) para que la conversión produzca código | `'... WHERE fecha > ''' \|\| p_fecha \|\| ''''` con `NLS_DATE_FORMAT = '"'' OR 1=1 --"'` |
| **A ciegas** (*blind*) | El atacante no ve resultados, pero deduce información por errores o tiempos de respuesta | Condiciones que provocan `pg_sleep` o divisiones por cero |

La inyección lateral muestra por qué **ningún tipo de valor** debe concatenarse, ni siquiera números o fechas "que no pueden contener comillas": las variables de enlace eliminan la conversión a texto y, con ella, el problema.

### 4.2. Errores y diagnóstico en tiempo de ejecución

Como el texto solo existe al ejecutar, los errores del SQL dinámico no indican la línea del código fuente que construyó la sentencia, sino la propia sentencia (o ni eso). Prácticas habituales:

- Construir el texto en una **variable** y registrarlo (nivel `DEBUG`) antes de ejecutarlo, o incluirlo en el mensaje del error capturado.
- En PostgreSQL, el `CONTEXT` del error incluye la sentencia dinámica (`SQL statement "..."`) y la línea del `EXECUTE`.
- En Oracle, capturar el error, registrar el texto (`DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` y el texto de la sentencia) y relanzarlo.
- Probar el texto generado de forma independiente (copiándolo del registro) con `EXPLAIN`.

### 4.3. DDL dinámico y transacciones

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| DDL en una función | Transaccional: se revierte con la transacción | `COMMIT` implícito: confirma también el DML previo de la transacción |
| DDL que no admite transacciones (`CREATE INDEX CONCURRENTLY`, `VACUUM`, `CREATE DATABASE`) | **No** puede ejecutarse desde una función ni un procedimiento (están dentro de un bloque de transacción) | — |
| DDL dentro de un disparador | Posible, con cuidado | No permitido salvo en transacciones autónomas (y desaconsejado) |
| Invalidación de dependientes | Los planes en caché se invalidan | Las unidades PL/SQL dependientes se invalidan y se recompilan al usarse |

Para tareas administrativas que necesitan sentencias no transaccionales en PostgreSQL, se generan las sentencias con una consulta y se ejecutan desde el cliente (`\gexec` en `psql`, scripts), o con herramientas como `pg_cron` (cada sentencia en su propia transacción).

---

## 5. Conceptos técnicos importantes

### 5.1. Reglas de seguridad completas

| Regla | Detalle |
| --- | --- |
| **Valores siempre por enlace** | `USING` en ambos motores; también números y fechas |
| **Identificadores validados y entrecomillados** | `regclass`/`format('%I')` en PostgreSQL; `DBMS_ASSERT` en Oracle; lista blanca de objetos permitidos |
| **Palabras clave por lista blanca** | `CASE p_dir WHEN 'ASC' THEN 'ASC' WHEN 'DESC' THEN 'DESC' ELSE error END` |
| **Sin fragmentos de SQL del exterior** | Interfaces estructuradas para filtros |
| **Privilegios mínimos** | Derechos del invocador cuando la rutina actúa sobre objetos del llamante; propietarios de rutinas con derechos del definidor sin privilegios excesivos; `EXECUTE` solo a quien lo necesita (`REVOKE ... FROM PUBLIC`) |
| `search_path` fijado (PostgreSQL) | En toda función `SECURITY DEFINER` |
| Revisión de código | Toda aparición de `EXECUTE`/`EXECUTE IMMEDIATE`/`DBMS_SQL` revisada específicamente |
| Defensa en profundidad | Usuarios de aplicación sin privilegios de DDL; auditoría de sentencias sensibles |

### 5.2. Auditoría del código dinámico

| Motor | Localizar SQL dinámico |
| --- | --- |
| PostgreSQL | `pg_proc.prosrc` con búsquedas de `EXECUTE`, `format(` y concatenaciones (`\|\|`) cercanas; `plpgsql_check` señala algunos patrones de riesgo de inyección |
| Oracle | `DBA_SOURCE` con `EXECUTE IMMEDIATE`, `DBMS_SQL`, `OPEN ... FOR` seguidos de variables de texto; herramientas de análisis estático; `DBA_DEPENDENCIES` con referencias a `DBMS_SQL` |

Prioridad de revisión: rutinas con derechos del **definidor** cuyo propietario tiene privilegios elevados y que pueden ejecutar usuarios poco privilegiados.

### 5.3. Rendimiento del SQL dinámico

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Literales concatenados | Planificación en cada ejecución; estadísticas agrupadas por `pg_stat_statements` | **Análisis completos**, *library cache* llena de cursores de un solo uso, contención en *latches*/*mutex* |
| Variables de enlace | Planificación en cada `EXECUTE` con los valores (plan personalizado); sentencias preparadas en los controladores | Un cursor compartido; *bind peeking* y compartición adaptativa |
| Coste de construir el texto | Despreciable frente a la ejecución | Despreciable |
| Sentencias ejecutadas muchas veces con la misma estructura | `PREPARE` (SQL) o SQL estático | `DBMS_SQL` (analizar una vez, ejecutar muchas) o SQL dinámico nativo con enlace (la caché de cursores de sesión reduce el análisis parcial) |

### 5.4. Búsquedas con filtros opcionales

Un caso muy frecuente: una pantalla de búsqueda con diez criterios opcionales.

| Enfoque | Ejemplo | Problema o ventaja |
| --- | --- | --- |
| **SQL estático con "comodines"** | `WHERE (:cliente IS NULL OR cliente_id = :cliente) AND (:estado IS NULL OR estado = :estado) ...` | Un único plan para todas las combinaciones: el optimizador no puede usar bien los índices de cada criterio (con planes genéricos o compartidos); a menudo acaba en exploraciones completas |
| **SQL dinámico con solo los filtros presentes** | Se añade `AND cliente_id = $1` solo si se indicó el cliente | Un plan adecuado por combinación; cada combinación es un texto distinto (pocas decenas, no millones) |

El enfoque dinámico debe seguir usando **parámetros** para los valores. En Oracle, como las variables de enlace se asocian por posición, se usa una técnica habitual: incluir **siempre** todos los parámetros y añadir para los criterios ausentes un predicado neutro que los consuma (`AND (1 = 1 OR :cliente IS NULL)`), de modo que la lista `USING` sea fija; o usar `DBMS_SQL`, que permite enlazar un número variable de parámetros.

### 5.5. SQL dinámico para administración

El DBA usa SQL dinámico constantemente para generar y ejecutar sentencias a partir del catálogo:

| Tarea | Fuente de los nombres |
| --- | --- |
| Conceder privilegios sobre todas las tablas de un esquema | `information_schema.tables`, `pg_class`; `DBA_TABLES` |
| Eliminar o archivar particiones antiguas | `pg_inherits`/`pg_partitioned_table`; `DBA_TAB_PARTITIONS` (con `HIGH_VALUE`) |
| Reconstruir índices, recalcular estadísticas | `pg_index`; `DBA_INDEXES` |
| Desactivar y activar restricciones o disparadores para una carga | `pg_constraint`, `pg_trigger`; `DBA_CONSTRAINTS`, `DBA_TRIGGERS` |
| Cambiar propietarios, mover objetos de tablespace | Catálogo de objetos |

Buenas prácticas en estos scripts: generar primero las sentencias como **texto para revisarlas** (modo "simulación"), entrecomillar los nombres, registrar cada sentencia ejecutada y su resultado, y tratar los errores por objeto sin abortar todo el proceso cuando proceda.

---

## 6. Ejemplos ilustrativos

### 6.1. Búsqueda con filtros opcionales (PostgreSQL)

```sql
CREATE OR REPLACE FUNCTION ventas.buscar_pedidos(
    p_cliente bigint  DEFAULT NULL,
    p_estado  text    DEFAULT NULL,
    p_desde   date    DEFAULT NULL,
    p_orden   text    DEFAULT 'fecha',
    p_dir     text    DEFAULT 'DESC',
    p_limite  int     DEFAULT 50)
RETURNS SETOF ventas.pedido
LANGUAGE plpgsql STABLE
SET search_path = ventas, pg_temp
AS $$
DECLARE
    v_sql text := 'SELECT * FROM ventas.pedido WHERE true';
BEGIN
    IF p_cliente IS NOT NULL THEN v_sql := v_sql || ' AND cliente_id = $1'; END IF;
    IF p_estado  IS NOT NULL THEN v_sql := v_sql || ' AND estado = $2';     END IF;
    IF p_desde   IS NOT NULL THEN v_sql := v_sql || ' AND fecha >= $3';     END IF;

    -- Columna de orden: lista blanca; dirección: lista blanca
    IF p_orden NOT IN ('fecha', 'total', 'pedido_id') THEN
        RAISE EXCEPTION 'Columna de orden no permitida: %', p_orden USING ERRCODE = '22023';
    END IF;
    IF upper(p_dir) NOT IN ('ASC', 'DESC') THEN
        RAISE EXCEPTION 'Dirección no permitida: %', p_dir USING ERRCODE = '22023';
    END IF;

    v_sql := v_sql || format(' ORDER BY %I %s, pedido_id LIMIT $4', p_orden, upper(p_dir));

    RAISE DEBUG 'buscar_pedidos: %', v_sql;
    RETURN QUERY EXECUTE v_sql USING p_cliente, p_estado, p_desde, p_limite;
END;
$$;
```

Los parámetros no usados en el texto (por ejemplo, `$1` cuando no hay cliente) se pasan igualmente en `USING` sin problema. Cada combinación de filtros genera un texto distinto que se planifica con los valores reales.

### 6.2. La misma búsqueda en Oracle

```sql
CREATE OR REPLACE PROCEDURE ventas.buscar_pedidos(
    p_cliente IN  NUMBER   DEFAULT NULL,
    p_estado  IN  VARCHAR2 DEFAULT NULL,
    p_desde   IN  DATE     DEFAULT NULL,
    p_result  OUT SYS_REFCURSOR)
AUTHID DEFINER AS
    v_sql VARCHAR2(4000) := 'SELECT pedido_id, cliente_id, fecha, estado, total FROM ventas.pedido WHERE 1 = 1';
BEGIN
    -- Cada criterio aparece siempre, en el mismo orden, para que la lista USING sea fija
    v_sql := v_sql || CASE WHEN p_cliente IS NOT NULL THEN ' AND cliente_id = :c' ELSE ' AND (1 = 1 OR :c IS NULL)' END;
    v_sql := v_sql || CASE WHEN p_estado  IS NOT NULL THEN ' AND estado = :e'     ELSE ' AND (1 = 1 OR :e IS NULL)' END;
    v_sql := v_sql || CASE WHEN p_desde   IS NOT NULL THEN ' AND fecha >= :d'     ELSE ' AND (1 = 1 OR :d IS NULL)' END;
    v_sql := v_sql || ' ORDER BY fecha DESC FETCH FIRST 50 ROWS ONLY';

    OPEN p_result FOR v_sql USING p_cliente, p_estado, p_desde;
END;
/
```

El optimizador elimina los predicados `1 = 1 OR ...`; cada combinación de criterios produce un texto distinto (como mucho 2³ = 8 cursores), todos con variables de enlace.

### 6.3. `EXECUTE IMMEDIATE` con enlace, `RETURNING` y `BULK COLLECT`

```sql
DECLARE
    TYPE t_ids IS TABLE OF NUMBER;
    v_ids    t_ids;
    v_tabla  VARCHAR2(128) := DBMS_ASSERT.SQL_OBJECT_NAME('VENTAS.PEDIDO_2025');
    v_n      NUMBER;
BEGIN
    EXECUTE IMMEDIATE
        'UPDATE ' || v_tabla || ' SET estado = :nuevo WHERE estado = :viejo AND fecha < :limite
         RETURNING pedido_id INTO :ids'
        USING 'ARCHIVADO', 'CERRADO', DATE '2025-07-01'
        RETURNING BULK COLLECT INTO v_ids;
    DBMS_OUTPUT.PUT_LINE(v_ids.COUNT || ' pedidos archivados');

    EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM ' || v_tabla || ' WHERE estado = :e'
        INTO v_n USING 'ARCHIVADO';
END;
/
```

`DBMS_ASSERT.SQL_OBJECT_NAME` falla si el objeto no existe, impidiendo que un texto arbitrario llegue al SQL.

### 6.4. `DBMS_SQL` con columnas desconocidas

```sql
CREATE OR REPLACE PROCEDURE util.volcar_consulta(p_sql IN VARCHAR2) AUTHID CURRENT_USER AS
    c        INTEGER := DBMS_SQL.OPEN_CURSOR;
    v_ncols  INTEGER;
    v_desc   DBMS_SQL.DESC_TAB3;
    v_valor  VARCHAR2(4000);
    v_linea  VARCHAR2(32767);
    v_filas  INTEGER;
BEGIN
    DBMS_SQL.PARSE(c, p_sql, DBMS_SQL.NATIVE);
    DBMS_SQL.DESCRIBE_COLUMNS3(c, v_ncols, v_desc);
    FOR i IN 1 .. v_ncols LOOP
        DBMS_SQL.DEFINE_COLUMN(c, i, v_valor, 4000);       -- todas las columnas como texto
        v_linea := v_linea || v_desc(i).col_name || ';';
    END LOOP;
    DBMS_OUTPUT.PUT_LINE(v_linea);

    v_filas := DBMS_SQL.EXECUTE(c);
    WHILE DBMS_SQL.FETCH_ROWS(c) > 0 LOOP
        v_linea := NULL;
        FOR i IN 1 .. v_ncols LOOP
            DBMS_SQL.COLUMN_VALUE(c, i, v_valor);
            v_linea := v_linea || v_valor || ';';
        END LOOP;
        DBMS_OUTPUT.PUT_LINE(v_linea);
    END LOOP;
    DBMS_SQL.CLOSE_CURSOR(c);
EXCEPTION
    WHEN OTHERS THEN
        IF DBMS_SQL.IS_OPEN(c) THEN DBMS_SQL.CLOSE_CURSOR(c); END IF;
        RAISE;
END;
/
```

Una utilidad genérica de este tipo ejecuta **cualquier consulta** que reciba: es razonable solo con **derechos del invocador** (se ejecuta con los privilegios de quien la llama) y nunca expuesta a datos de usuarios finales.

### 6.5. Inyección lateral por NLS (Oracle)

```sql
-- VULNERABLE: la fecha se convierte a texto con el NLS_DATE_FORMAT de la sesión
CREATE OR REPLACE PROCEDURE ventas.pedidos_desde(p_desde IN DATE, p_res OUT SYS_REFCURSOR) AS
BEGIN
    OPEN p_res FOR 'SELECT * FROM ventas.pedido WHERE fecha >= ''' || p_desde || '''';
END;
/
-- Un atacante puede ejecutar antes:
--   ALTER SESSION SET NLS_DATE_FORMAT = '"'' OR 1=1 --"';
-- y la conversión de la fecha produce el texto  ' OR 1=1 --  dentro de la sentencia.

-- SEGURO: variable de enlace (sin conversión a texto)
CREATE OR REPLACE PROCEDURE ventas.pedidos_desde(p_desde IN DATE, p_res OUT SYS_REFCURSOR) AS
BEGIN
    OPEN p_res FOR 'SELECT * FROM ventas.pedido WHERE fecha >= :d' USING p_desde;
END;
/
```

En este caso concreto, el SQL dinámico ni siquiera es necesario: la consulta debería ser estática (`OPEN p_res FOR SELECT ... WHERE fecha >= p_desde`).

### 6.6. Roles deshabilitados en derechos del definidor (Oracle)

```sql
-- El usuario INFORMES tiene SELECT sobre VENTAS.PEDIDO a través del rol R_LECTURA_VENTAS
CREATE OR REPLACE PROCEDURE informes.contar(p_tabla IN VARCHAR2) AUTHID DEFINER AS
    v NUMBER;
BEGIN
    EXECUTE IMMEDIATE 'SELECT COUNT(*) FROM ' || DBMS_ASSERT.SQL_OBJECT_NAME(p_tabla) INTO v;
    DBMS_OUTPUT.PUT_LINE(v);
END;
/
EXEC informes.contar('VENTAS.PEDIDO');
-- ORA-00942: table or view does not exist   (o ORA-44002 desde DBMS_ASSERT, que tampoco ve el objeto)
-- La misma consulta funciona en SQL*Plus como INFORMES, porque allí el rol está activo.
```

Soluciones: conceder el privilegio **directamente** al propietario del procedimiento, usar `AUTHID CURRENT_USER` si la rutina debe actuar con los privilegios de quien la llama, o (12c+) conceder el rol **al propio procedimiento** (*code-based access control*: `GRANT r_lectura_ventas TO PROCEDURE informes.contar`).

### 6.7. Mantenimiento con identificadores validados (PostgreSQL)

```sql
CREATE OR REPLACE PROCEDURE admin.conceder_lectura(p_esquema text, p_rol text)
LANGUAGE plpgsql AS $$
DECLARE
    v_esquema regnamespace := p_esquema::regnamespace;   -- falla si el esquema no existe
    v_rol     regrole      := p_rol::regrole;            -- falla si el rol no existe
    r         record;
BEGIN
    FOR r IN SELECT c.oid::regclass AS tabla
             FROM   pg_class c
             WHERE  c.relnamespace = v_esquema AND c.relkind IN ('r', 'p', 'v', 'm')
    LOOP
        EXECUTE format('GRANT SELECT ON %s TO %s', r.tabla, v_rol);   -- regclass y regrole ya salen entrecomillados
        RAISE NOTICE 'GRANT SELECT ON % TO %', r.tabla, v_rol;
    END LOOP;
END;
$$;

CALL admin.conceder_lectura('ventas', 'informes');
```

### 6.8. Generar y ejecutar sentencias desde `psql`

```sql
-- Revisar primero las sentencias generadas
SELECT format('ALTER TABLE %s DETACH PARTITION %s CONCURRENTLY;', i.inhparent::regclass, i.inhrelid::regclass)
FROM   pg_inherits i
JOIN   pg_class c ON c.oid = i.inhrelid
WHERE  i.inhparent = 'ventas.movimiento'::regclass
AND    c.relname < 'movimiento_2024_01';

-- Ejecutarlas: \gexec ejecuta cada fila como una sentencia independiente (fuera de un bloque de transacción)
\gexec
```

`DETACH PARTITION ... CONCURRENTLY` no puede ejecutarse dentro de una función ni de una transacción explícita; generarlo con SQL y ejecutarlo con `\gexec` resuelve el problema.

### 6.9. Macro SQL como alternativa (Oracle 19c+)

```sql
CREATE OR REPLACE FUNCTION util.ultimos_n(p_tabla DBMS_TF.TABLE_T, p_n NUMBER)
RETURN VARCHAR2 SQL_MACRO AS
BEGIN
    RETURN 'SELECT * FROM p_tabla ORDER BY fecha DESC FETCH FIRST p_n ROWS ONLY';
END;
/

SELECT * FROM util.ultimos_n(ventas.pedido, 10);
SELECT * FROM util.ultimos_n(ventas.devolucion, 5);
```

El texto devuelto por la macro se integra en la consulta al analizarla: la tabla se pasa como objeto (no como texto), el optimizador ve la consulta completa y no hay SQL dinámico en tiempo de ejecución ni riesgo de inyección por el nombre de la tabla.

---

## 7. Enfoque profesional DBA

- **Limitar el SQL dinámico** a lo que varía la estructura; preferir SQL estático, vistas, particionamiento declarativo, macros SQL (Oracle) o funciones SQL integrables (PostgreSQL).
- **Exigir variables de enlace** para todos los valores, incluidos números y fechas; en Oracle, detectar los literales concatenados por sus efectos (análisis completos, `FORCE_MATCHING_SIGNATURE`) y considerar `CURSOR_SHARING = FORCE` solo como remedio temporal.
- **Validar identificadores** contra el catálogo y entrecomillarlos (`regclass`, `format('%I')`, `DBMS_ASSERT`), con listas blancas para palabras clave y para el conjunto de objetos permitidos.
- **Auditar el código dinámico**, priorizando las rutinas con derechos del definidor y propietarios privilegiados; revisar `search_path` en las funciones `SECURITY DEFINER`.
- **Explicar y resolver** los fallos por roles deshabilitados en unidades con derechos del definidor (privilegios directos, derechos del invocador o roles concedidos al código).
- **Diseñar las búsquedas con filtros opcionales** con SQL dinámico parametrizado en lugar de predicados comodín.
- **Escribir scripts de administración seguros**: generación previa para revisión, nombres validados, registro de cada sentencia, tratamiento de errores por objeto, `\gexec` para sentencias no transaccionales.
- **Facilitar el diagnóstico**: registro del texto generado, errores que incluyan la sentencia y pruebas del texto con `EXPLAIN`.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Valores concatenados en el texto | Inyección; análisis completos (Oracle) | `USING` siempre |
| Fechas o números concatenados en Oracle | Inyección lateral por NLS; resultados que dependen de la configuración de la sesión | Variables de enlace |
| Identificadores sin validar | Inyección por identificadores | `regclass`/`%I`; `DBMS_ASSERT`; listas blancas |
| `ASC`/`DESC` u operadores recibidos como texto libre | Inyección | Lista blanca |
| SQL dinámico vulnerable con derechos del definidor | Escalada de privilegios | Revisión prioritaria; privilegios mínimos; `REVOKE ... FROM PUBLIC` |
| `SECURITY DEFINER` sin `search_path` fijado | Suplantación de objetos | `SET search_path` en la función |
| Privilegios por roles en unidades con derechos del definidor (Oracle) | `ORA-00942`/`ORA-01031` en ejecución | Privilegios directos, `AUTHID CURRENT_USER` o roles al código |
| Errores que aparecen solo al ejecutar | Fallos en producción | Pruebas que ejecuten todas las variantes; registro del texto |
| Dependencias no registradas | Cambios de esquema que rompen el código sin aviso | Pruebas tras cada migración; documentar las dependencias |
| `EXECUTE IMMEDIATE` de DDL en mitad de una transacción (Oracle) | `COMMIT` implícito del trabajo previo | Separar el DDL de las transacciones de datos |
| DDL no transaccional desde funciones (PostgreSQL) | Error | Generar y ejecutar desde el cliente (`\gexec`) |
| Predicados comodín (`:x IS NULL OR col = :x`) | Planes inadecuados | SQL dinámico con los filtros presentes |
| `CURSOR_SHARING = FORCE` permanente | Efectos sobre planes y resultados | Corregir la aplicación |
| Utilidades que ejecutan cualquier consulta recibida | Puerta abierta a todo | Derechos del invocador; uso restringido |
| `EXECUTE ... INTO` sin `STRICT` en PostgreSQL con varias filas | Se toma la primera fila silenciosamente | `STRICT` cuando se espera una sola fila |
| Enlace por posición con nombres repetidos (Oracle) | Número de valores en `USING` incorrecto | Recordar que en SQL cada aparición cuenta |

---

## 9. Resumen conceptual

- El **SQL dinámico** construye el texto de la sentencia en tiempo de ejecución; es necesario cuando varía la **estructura** (tablas, columnas, orden, filtros opcionales, DDL), nunca para los **valores**, que van siempre como **variables de enlace**.
- **Oracle** ofrece SQL dinámico **nativo** (`EXECUTE IMMEDIATE` con `INTO`, `BULK COLLECT`, `USING`, `RETURNING`; `OPEN ... FOR`) y **`DBMS_SQL`** para sentencias con columnas o parámetros desconocidos, convertible a `REF CURSOR`. El DDL dinámico confirma implícitamente.
- **PostgreSQL** ofrece `EXECUTE ... INTO ... USING`, `RETURN QUERY EXECUTE`, `FOR ... IN EXECUTE`, `OPEN ... FOR EXECUTE`, `PREPARE` de SQL, `format()` con `%I`/`%L` y `\gexec` en `psql`; cada `EXECUTE` se **planifica** con los valores reales.
- En Oracle, los literales concatenados generan **análisis completos** y saturan la *library cache*; `CURSOR_SHARING = FORCE` es un remedio, no una solución.
- La **inyección SQL** tiene variantes más allá de la clásica: por **identificadores**, por **palabras clave**, de **segundo orden** y **lateral por NLS** en Oracle (concatenar fechas o números). Las defensas son el enlace de valores, la **validación** y el entrecomillado de identificadores (`regclass`, `format('%I')`, **`DBMS_ASSERT`**), las **listas blancas** y los privilegios mínimos.
- Con **derechos del definidor**, un SQL dinámico vulnerable permite la escalada de privilegios; en Oracle, además, los **roles están deshabilitados** y el SQL dinámico solo ve los privilegios directos del propietario. En PostgreSQL, las funciones `SECURITY DEFINER` deben fijar `search_path`.
- El SQL dinámico pierde las **comprobaciones en compilación** y las **dependencias** registradas: los errores aparecen al ejecutar; el texto generado debe registrarse y probarse.
- Para búsquedas con **filtros opcionales**, el SQL dinámico parametrizado da mejores planes que los predicados comodín. Alternativas que evitan el SQL dinámico: **macros SQL** (Oracle 19c+), funciones SQL integrables, vistas y particionamiento declarativo.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — PL/pgSQL: Executing Dynamic Commands (`EXECUTE`, `USING`, `format`)](https://www.postgresql.org/docs/current/plpgsql-statements.html#PLPGSQL-STATEMENTS-EXECUTING-DYN)
- [PostgreSQL — String Functions: `format`, `quote_ident`, `quote_literal`, `quote_nullable`](https://www.postgresql.org/docs/current/functions-string.html)
- [PostgreSQL — Object Identifier Types (`regclass`, `regrole`, `regnamespace`, `to_regclass`)](https://www.postgresql.org/docs/current/datatype-oid.html)
- [PostgreSQL — PREPARE](https://www.postgresql.org/docs/current/sql-prepare.html)
- [PostgreSQL — psql: `\gexec`](https://www.postgresql.org/docs/current/app-psql.html)
- [PostgreSQL — CREATE FUNCTION: Writing SECURITY DEFINER Functions Safely](https://www.postgresql.org/docs/current/sql-createfunction.html#SQL-CREATEFUNCTION-SECURITY)
- [PostgreSQL JDBC Driver — Server Prepared Statements (`prepareThreshold`)](https://jdbc.postgresql.org/documentation/server-prepare/)
- [plpgsql_check — comprobaciones de seguridad y rendimiento](https://github.com/okbob/plpgsql_check)

### Oracle Database

- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Dynamic SQL (nativo, `DBMS_SQL`, inyección SQL)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/dynamic-sql.html)
- [Oracle Database 19c — PL/SQL Language Reference: EXECUTE IMMEDIATE Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/EXECUTE-IMMEDIATE-statement.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_SQL`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SQL.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_ASSERT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_ASSERT.html)
- [Oracle Database 19c — Reference: `CURSOR_SHARING`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/CURSOR_SHARING.html)
- [Oracle Database 19c — Security Guide: Managing Security for Definer's Rights and Invoker's Rights (roles concedidos a unidades de código)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-security-for-definers-rights-and-invokers-rights.html)
- [Oracle Database 19c — PL/SQL Language Reference: SQL_MACRO Clause](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/sql_macro-clause.html)
- [Oracle — *How to write SQL injection proof PL/SQL* (white paper técnico de Oracle)](https://www.oracle.com/technetwork/database/features/plsql/overview/how-to-write-injection-proof-plsql-1-129572.pdf)

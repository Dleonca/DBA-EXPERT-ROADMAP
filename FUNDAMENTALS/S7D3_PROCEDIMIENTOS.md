# Procedimientos en PostgreSQL

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian los **procedimientos almacenados** de PostgreSQL (`CREATE PROCEDURE`, `CALL`), disponibles desde la versión 11: en qué se diferencian de las funciones, cómo reciben y devuelven datos, y sobre todo su capacidad distintiva, el **control de transacciones** dentro del servidor (`COMMIT`, `ROLLBACK`, `COMMIT AND CHAIN`), con sus reglas, restricciones e implementación interna. Se analizan los patrones de uso del DBA (procesos por lotes, purgas, mantenimiento programado), la interacción con controladores de aplicación y *poolers*, y su operación en producción. El modelo general de funciones se estudió en [S7D1](S7D1_FUNCIONES_POSTGRESQL.md) y el lenguaje PL/pgSQL en [S7D2](S7D2_PLPGSQL.md); el bloque `EXCEPTION` y su relación con las transacciones se desarrollan en [S7D5](S7D5_MANEJO_EXCEPCIONES.md); las transacciones en general, en [S4D5](S4D5_TRANSACCIONES_BASICAS.md). Versión de referencia: **PostgreSQL 17**, con notas sobre la 18.

---

## 1. Introducción

Un **procedimiento** (*procedure*) es un objeto de la base de datos que, como una función, contiene lógica ejecutable en el servidor, pero con dos diferencias fundamentales:

1. **No devuelve un valor** como resultado de una expresión: se invoca como una **sentencia independiente** con `CALL`, no dentro de un `SELECT`.
2. **Puede controlar transacciones**: ejecutar `COMMIT` y `ROLLBACK` en medio de su ejecución, confirmando el trabajo por partes.

```sql
CALL purgar_logs_antiguos(90);
```

Durante muchos años, PostgreSQL solo tuvo funciones, y "procedimiento almacenado" era un nombre informal para una función que devolvía `void`. Esa función no podía confirmar trabajo parcial: todo lo que hacía formaba parte de **una única transacción**, la de la sentencia que la llamó. Para procesar millones de filas por lotes, había que controlar los lotes **desde fuera** (un script o la aplicación, llamando a la función repetidamente).

**PostgreSQL 11** introdujo `CREATE PROCEDURE` y `CALL`, según el estándar SQL, con control de transacciones en PL/pgSQL y otros lenguajes procedurales. Esto acercó a PostgreSQL a lo que otros motores (Oracle, SQL Server) ofrecían desde hace mucho.

Para un DBA, los procedimientos son importantes porque:

- Son la herramienta natural para **procesos por lotes dentro del servidor**: purgas, archivado, recálculos, mantenimiento de particiones, cargas, migraciones de datos. Confirmar por lotes evita las transacciones largas y sus efectos (bloqueos, hinchazón, imposibilidad de `VACUUM`; [S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.2).
- El control de transacciones tiene **reglas estrictas** (cuándo se permite `COMMIT`, cómo afectan los controladores con autocommit desactivado, los bloques de excepción o `SECURITY DEFINER`) cuya ignorancia produce errores en producción.
- Su comportamiento ante fallos (qué queda confirmado y qué no) debe diseñarse para que los procesos sean **reanudables**.
- En migraciones desde Oracle, los procedimientos PL/SQL con `COMMIT` se traducen a procedimientos PostgreSQL, con diferencias importantes.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis

```sql
CREATE [OR REPLACE] PROCEDURE nombre ( [modo] [nombre_arg] tipo [DEFAULT valor], ... )
LANGUAGE lenguaje
[SECURITY INVOKER | SECURITY DEFINER]
[SET parametro = valor]
AS $$ cuerpo $$;

-- o, en lenguaje SQL con cuerpo estándar (14+)
CREATE PROCEDURE nombre (...)
LANGUAGE SQL
BEGIN ATOMIC
    sentencia; sentencia;
END;

CALL nombre(argumentos);
```

Atributos que **no** existen en los procedimientos (porque no se usan dentro de expresiones): `RETURNS`, volatilidad (`IMMUTABLE`/`STABLE`/`VOLATILE`), `STRICT`, `PARALLEL`, `COST`, `ROWS`, `LEAKPROOF`.

### 2.2. Funciones frente a procedimientos

| Aspecto | Función | Procedimiento |
| --- | --- | --- |
| Creación | `CREATE FUNCTION` | `CREATE PROCEDURE` (11+) |
| Invocación | Dentro de expresiones: `SELECT f()`, `WHERE`, `INSERT ... VALUES (f())`, `PERFORM f()` | Solo con **`CALL p()`** |
| Valor de retorno | Obligatorio (`RETURNS`, aunque sea `void`) | No; puede devolver datos mediante parámetros `INOUT` y `OUT` |
| Devolver conjuntos de filas | Sí (`SETOF`, `TABLE`) | No (sí puede devolver `refcursor` como `INOUT`) |
| **`COMMIT` / `ROLLBACK` internos** | **No** | **Sí**, si se llama en un contexto que lo permite |
| Uso en índices, `CHECK`, columnas generadas | Sí (si es inmutable) | No |
| Uso en triggers | Sí (funciones de trigger) | No |
| Volatilidad, `PARALLEL`, `COST`, `ROWS` | Sí | No aplican |
| Catálogo | `pg_proc` con `prokind = 'f'` | `pg_proc` con `prokind = 'p'` |
| Privilegio de ejecución | `EXECUTE` (a `PUBLIC` por defecto) | `EXECUTE` (a `PUBLIC` por defecto) |

Criterio de elección:

- **Función:** cuando el resultado se usa en una consulta (un valor, una fila, un conjunto), cuando se necesita en índices, restricciones o triggers, o cuando todo el trabajo debe ser atómico con la sentencia que la llama.
- **Procedimiento:** cuando la rutina es una **acción** (un proceso, una tarea de mantenimiento) y, especialmente, cuando necesita **confirmar trabajo por partes**.

### 2.3. Parámetros `IN`, `INOUT` y `OUT`

- **`IN`** (por defecto): entrada.
- **`INOUT`**: entrada y salida. Al terminar `CALL`, sus valores finales se devuelven **como una fila de resultado**.
- **`OUT`**: solo salida; admitido en procedimientos desde **PostgreSQL 14** (antes había que usar `INOUT`). En la llamada, a los parámetros `OUT` se les pasa un valor ficticio, normalmente `NULL`.

```sql
CREATE PROCEDURE contar_pendientes(IN p_region text, OUT p_total bigint)
LANGUAGE plpgsql AS $$
BEGIN
    SELECT count(*) INTO p_total FROM pedido WHERE region = p_region AND estado = 'PENDIENTE';
END; $$;

CALL contar_pendientes('NORTE', NULL);
--  p_total
-- ---------
--     1532
```

Cuando un procedimiento llama a otro con `CALL` desde PL/pgSQL, los argumentos `INOUT` y `OUT` deben ser **variables**, que reciben los valores de salida.

### 2.4. Control de transacciones dentro de un procedimiento

En un procedimiento escrito en PL/pgSQL (y en otros lenguajes procedurales que lo soporten, como PL/Python, PL/Perl y PL/Tcl), se pueden ejecutar:

| Sentencia | Efecto |
| --- | --- |
| **`COMMIT`** | Confirma todo lo hecho desde el inicio de la transacción actual e **inicia automáticamente una transacción nueva** |
| **`ROLLBACK`** | Revierte lo hecho desde el inicio de la transacción actual e inicia una transacción nueva |
| **`COMMIT AND CHAIN`** / **`ROLLBACK AND CHAIN`** | Igual, pero la transacción nueva hereda las características de la anterior (nivel de aislamiento, solo lectura) |

El procedimiento **continúa ejecutándose** después de cada `COMMIT` o `ROLLBACK`: la ejecución del código no se interrumpe, solo cambia la transacción en la que trabaja.

En procedimientos escritos en **lenguaje SQL** no puede usarse control de transacciones.

### 2.5. Contexto atómico y no atómico

La regla fundamental: un procedimiento solo puede hacer `COMMIT` o `ROLLBACK` si se ejecuta en un **contexto no atómico**. El contexto es no atómico cuando el `CALL` se ejecuta:

- Como **sentencia de nivel superior**, enviada directamente por el cliente, **fuera de un bloque de transacción explícito** (`BEGIN ... COMMIT`), o
- Desde otro `CALL` o desde un bloque **`DO`**, que a su vez cumplen esta misma condición, **sin** ninguna llamada a función ni sentencia `SELECT` intermedia en la cadena.

El contexto es **atómico** (y `COMMIT` produce el error `invalid transaction termination`) cuando, por ejemplo:

| Situación | Por qué |
| --- | --- |
| `BEGIN; CALL p(); COMMIT;` | El cliente abrió una transacción explícita: el procedimiento no puede terminarla |
| `SELECT f()` donde `f` hace `CALL p()` | Hay una función en la cadena de llamadas |
| El procedimiento es **`SECURITY DEFINER`** | No se permite cambiar de transacción con privilegios distintos |
| El procedimiento tiene cláusulas **`SET`** | El parámetro se restauraría a mitad de una transacción |
| El `COMMIT` está dentro de un bloque PL/pgSQL con sección **`EXCEPTION`** | El bloque es una subtransacción ([S7D5](S7D5_MANEJO_EXCEPCIONES.md)) |
| El controlador de la aplicación tiene **autocommit desactivado** | El controlador envía `BEGIN` antes del `CALL` (sección 4.4) |

---

## 3. Arquitectura y componentes

### 3.1. Representación en el catálogo

Los procedimientos son filas de `pg_proc` con **`prokind = 'p'`** y `prorettype` igual a `void` (o `record` si tienen parámetros de salida). Comparten con las funciones:

- El espacio de nombres: no puede haber una función y un procedimiento con el mismo nombre y los mismos tipos de argumentos de entrada en el mismo esquema.
- La **sobrecarga** y sus reglas de resolución ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 4.1).
- Los privilegios (`EXECUTE`), la propiedad, los comentarios y la gestión con `ALTER PROCEDURE` / `DROP PROCEDURE`.

En `psql`, `\df` lista funciones y procedimientos (con la columna "Type" que indica `proc` o `func`), y `\sf nombre` muestra su definición.

### 3.2. La sentencia `CALL`

`CALL` es una sentencia SQL de nivel superior:

- No forma parte de expresiones; no puede usarse en un `SELECT` ni dentro de otras sentencias.
- Admite argumentos posicionales y con nombre (`=>`), con valores por defecto.
- Si el procedimiento tiene parámetros `INOUT`/`OUT`, devuelve una fila con sus valores finales.
- Dentro de PL/pgSQL, `CALL` se usa directamente como una instrucción para invocar otros procedimientos.

### 3.3. Cómo implementa PostgreSQL el `COMMIT` dentro de un procedimiento

En una función normal, todo el código se ejecuta dentro de la transacción de la sentencia que la llamó, y el sistema mantiene a lo largo de la ejecución una serie de recursos ligados a esa transacción: la instantánea de datos, los portales (cursores) abiertos, la memoria asociada, los bloqueos.

Para que un procedimiento pueda confirmar a mitad de su ejecución, PostgreSQL ejecuta el `CALL` de nivel superior en un modo **no atómico**, en el que:

1. Al ejecutar `COMMIT` dentro del procedimiento, el motor **confirma la transacción actual** como si fuera el final de una sentencia: escribe el registro de confirmación en el WAL, espera su escritura a disco (según `synchronous_commit`), libera los bloqueos y hace visibles los cambios a las demás sesiones.
2. **Inicia inmediatamente una transacción nueva** (con un nuevo XID cuando escriba), con una **instantánea nueva**.
3. El intérprete de PL/pgSQL **conserva su estado** (variables, posición en el código), porque ese estado no pertenece a la transacción, y continúa con la siguiente instrucción.
4. Los **cursores** abiertos por bucles `FOR ... IN consulta` se convierten en cursores que **sobreviven a la confirmación** (*holdable*): antes del `COMMIT`, las filas que faltan por leer se **materializan** en un almacén temporal, para que el bucle pueda continuar en la transacción siguiente.

El punto 4 tiene una consecuencia práctica: en un bucle `FOR r IN SELECT ... LOOP ... COMMIT; END LOOP;`, la consulta del bucle se evalúa con la instantánea **del inicio**, y al primer `COMMIT` se materializan **todas** sus filas restantes. El bucle no "ve" los cambios confirmados en iteraciones anteriores, y una consulta de bucle que devuelve millones de filas puede ocupar mucha memoria o espacio temporal en ese momento.

### 3.4. Relación con el resto de componentes

| Componente | Efecto de los `COMMIT` intermedios |
| --- | --- |
| **Bloqueos** | Se liberan en cada `COMMIT`: otras sesiones pueden acceder a las filas ya procesadas |
| **`VACUUM`** | Las tuplas muertas generadas por lotes ya confirmados pueden limpiarse mientras el procedimiento continúa, porque ya no hay una única transacción larga reteniendo el horizonte de limpieza |
| **WAL** | Cada `COMMIT` añade un registro de confirmación y una espera de escritura a disco (con `synchronous_commit = on`) |
| **Réplicas** | Los cambios de cada lote se replican y aplican a medida que se confirman |
| **Recuperación** | Si el servidor cae a mitad del procedimiento, los lotes confirmados permanecen; el lote en curso se pierde |
| **`pg_stat_activity`** | La sesión muestra la sentencia `CALL`; `xact_start` se renueva en cada `COMMIT`, mientras que `query_start` sigue siendo el inicio del `CALL` |

---

## 4. Funcionamiento interno

### 4.1. Ejecución de un procedimiento con lotes paso a paso

Para un procedimiento que purga registros antiguos por lotes:

1. El cliente envía `CALL purgar(90);` **fuera** de una transacción explícita. El servidor inicia una transacción implícita y ejecuta el `CALL` en contexto no atómico.
2. El procedimiento borra el primer lote (por ejemplo, 10 000 filas) en la transacción T1.
3. `COMMIT`: T1 se confirma, se liberan sus bloqueos, se escribe y sincroniza el WAL; se inicia T2.
4. El procedimiento borra el segundo lote en T2, confirma, inicia T3...
5. Cuando no quedan filas, el procedimiento termina. La última transacción (la que se abrió tras el último `COMMIT`) se confirma al terminar el `CALL`, como cualquier sentencia en modo autocommit.

Si en el paso 4 se produce un **error** no capturado:

- La transacción en curso (el lote actual) se **revierte**.
- Los lotes **ya confirmados** permanecen.
- El `CALL` termina con error.

El procedimiento debe diseñarse para que, al volver a ejecutarse, **continúe** donde quedó (sección 5.2).

### 4.2. Qué ocurre con la instantánea y el aislamiento

- Tras cada `COMMIT`, la transacción nueva toma una **instantánea nueva**: las sentencias siguientes del procedimiento ven los cambios confirmados por otras sesiones en el intervalo.
- El nivel de aislamiento de la transacción nueva es el **predeterminado** de la sesión (`default_transaction_isolation`), salvo que se use `COMMIT AND CHAIN` (que conserva el de la anterior) o se ejecute `SET TRANSACTION ISOLATION LEVEL ...` como **primera sentencia** de la nueva transacción.
- `SET TRANSACTION` solo es válido al principio de una transacción: dentro de un procedimiento, solo inmediatamente después de un `COMMIT` o `ROLLBACK`.

### 4.3. Procedimientos anidados

Un procedimiento puede llamar a otro con `CALL`, y el control de transacciones se propaga si toda la cadena es no atómica:

```text
Cliente → CALL proceso_nocturno()          (no atómico: puede hacer COMMIT)
              └─ CALL purgar_logs(90)       (no atómico: puede hacer COMMIT)
              └─ CALL recalcular_saldos()   (no atómico)
                    └─ PERFORM f_validar()  (función: dentro de ella, contexto atómico)
```

- Un `COMMIT` dentro de `purgar_logs` confirma **todo** lo pendiente de la transacción actual, incluido lo que `proceso_nocturno` hubiera hecho antes de llamarlo: no existe una transacción "propia" de cada procedimiento.
- Las funciones llamadas desde un procedimiento se ejecutan dentro de la transacción vigente y no pueden hacer `COMMIT`.
- Un bloque `DO` ejecutado fuera de una transacción explícita también es un contexto no atómico y puede hacer `COMMIT` y llamar a procedimientos que lo hagan.

### 4.4. Interacción con los controladores de las aplicaciones

El error más frecuente al empezar a usar procedimientos con `COMMIT` es `invalid transaction termination` al llamarlos **desde una aplicación**. La causa casi siempre es que el **controlador** abre una transacción antes del `CALL`:

| Cliente / controlador | Comportamiento por defecto | Consecuencia |
| --- | --- | --- |
| `psql` | Autocommit activado | `CALL` en contexto no atómico: los `COMMIT` funcionan |
| JDBC (PgJDBC) | Autocommit **activado** por defecto | Funciona; si la aplicación lo desactiva (`setAutoCommit(false)`), el controlador envía `BEGIN` y el `COMMIT` interno falla |
| Python `psycopg` (2 y 3) | Autocommit **desactivado** | El controlador abre una transacción: hay que activar el autocommit en la conexión para llamar a procedimientos con `COMMIT` |
| ORM y *frameworks* | Suelen envolver cada operación en una transacción | Requieren una conexión o bloque específico en modo autocommit |
| `pg_cron` | Ejecuta cada tarea como sentencia de nivel superior | Funciona |

Además, en JDBC, el controlador traduce por defecto la sintaxis de escape `{call ...}` a `SELECT * FROM ...` (pensada para funciones); para invocar procedimientos se ejecuta `CALL` directamente o se ajusta la propiedad `escapeSyntaxCallMode`.

### 4.5. Procedimientos y *poolers* de conexiones

Con un *pooler* como PgBouncer en modo **transacción** (cada transacción puede ir a una conexión distinta del servidor):

- Un `CALL` con `COMMIT` intermedios **mantiene la misma conexión** durante toda su ejecución, porque es una única sentencia del cliente; no hay problema de cambio de conexión a mitad del procedimiento.
- Pero el procedimiento **ocupa una conexión del servidor** durante toda su duración, que puede ser de minutos u horas. Los procesos largos deben ejecutarse con conexiones directas o con un grupo (*pool*) dedicado para no agotar las conexiones de la aplicación.
- El estado de sesión (`SET` de parámetros, tablas temporales) no debe darse por persistente entre llamadas en modo transacción.

---

## 5. Conceptos técnicos importantes

### 5.1. Tamaño del lote

Elegir cuántas filas procesar entre `COMMIT` es un equilibrio:

| Lotes muy pequeños (por ejemplo, 1 fila) | Lotes muy grandes |
| --- | --- |
| Un `COMMIT` (con escritura síncrona de WAL) por fila: muy lento | Transacciones largas: bloqueos prolongados, `VACUUM` bloqueado, más WAL acumulado antes de confirmar |
| Máxima granularidad en caso de error | Mucho trabajo perdido si falla un lote |
| Bloqueos muy breves | Picos de retraso en las réplicas |

Valores habituales están entre **miles y decenas de miles de filas** por lote, ajustados midiendo la duración de cada lote (por ejemplo, objetivo de lotes de 0,5 a 5 segundos). Puede añadirse una **pausa** entre lotes (`pg_sleep`) para reducir el impacto en las demás cargas y dar tiempo a las réplicas.

### 5.2. Procesos reanudables e idempotentes

Como un procedimiento con `COMMIT` intermedios puede fallar a mitad, deja la base en un estado **parcialmente procesado**. El diseño debe permitir **volver a ejecutarlo** sin efectos indeseados:

- **Idempotencia por condición:** cada lote selecciona solo lo que **todavía falta** (por ejemplo, `WHERE procesado = false` o `WHERE fecha < límite` en un borrado), de modo que volver a ejecutar el procedimiento continúa donde quedó.
- **Tabla de control o de puntos de control** (*checkpoint*): el procedimiento registra, en la misma transacción que cada lote, hasta qué clave procesó; al reiniciarse, lee ese valor y continúa.
- **Recorrido por clave**, no por `OFFSET`: avanzar con `WHERE id > :ultimo_id ORDER BY id LIMIT n` es estable y eficiente ([S5D5](S5D5_CONSULTAS_COMPLEJAS.md), sección 4.5).

### 5.3. Limitaciones respecto a sentencias administrativas

Algunas sentencias **no pueden ejecutarse dentro de un procedimiento** (ni de una función), porque exigen ejecutarse fuera de cualquier bloque de transacción o como sentencia de nivel superior:

- `VACUUM` (y `VACUUM FULL`).
- `CREATE INDEX CONCURRENTLY`, `REINDEX ... CONCURRENTLY`, `DROP INDEX CONCURRENTLY`.
- `CREATE DATABASE`, `DROP DATABASE`, `CREATE TABLESPACE`.
- `ALTER SYSTEM`.

Para automatizarlas se usan herramientas externas (scripts con `psql`, `vacuumdb`, `reindexdb`), `pg_cron` ejecutando la sentencia directamente, o extensiones especializadas. `ANALYZE` sí puede ejecutarse dentro de una transacción y, por tanto, dentro de un procedimiento.

### 5.4. Procedimientos y seguridad

- `SECURITY DEFINER` es compatible con los procedimientos, pero un procedimiento `SECURITY DEFINER` **no puede** ejecutar `COMMIT` ni `ROLLBACK`. Si se necesita un proceso por lotes con privilegios elevados, la opción habitual es un procedimiento `SECURITY INVOKER` ejecutado por un rol con los privilegios necesarios (por ejemplo, el rol del trabajo programado), o un procedimiento invocador que llame en cada lote a una **función** `SECURITY DEFINER` acotada.
- Las cláusulas `SET` (incluido `SET search_path`) también impiden el control de transacciones. En procedimientos con `COMMIT`, los objetos deben **calificarse con su esquema**, y el `search_path` puede fijarse en el rol que los ejecuta.
- Como en las funciones, **`EXECUTE` se concede a `PUBLIC`** por defecto: hay que revocarlo en procedimientos que realizan operaciones masivas o destructivas.

### 5.5. Observabilidad de los procesos largos

Un procedimiento que dura horas necesita mostrar su progreso:

| Técnica | Ventaja | Limitación |
| --- | --- | --- |
| `RAISE NOTICE` por lote | Simple; el cliente (por ejemplo, `psql`) recibe los mensajes a medida que se emiten | Solo lo ve el cliente que ejecuta el `CALL`; no queda registro si no se guarda |
| `RAISE LOG` | Queda en el log del servidor | Hay que consultar el log |
| **Tabla de progreso** actualizada y confirmada en cada lote | Visible desde cualquier sesión; sirve de punto de control para reanudar | Escritura adicional por lote |
| `pg_stat_activity` | Muestra la sentencia `CALL`, `query_start` y el `xact_start` del lote actual | No muestra el avance interno |
| `application_name` | Identificar la sesión del proceso (`SET application_name = 'purga_logs'` antes del `CALL`) | Solo identifica |

### 5.6. Procedimientos en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 8) |
| --- | --- | --- |
| Disponibilidad | Desde la versión 11 | Desde siempre en PL/SQL |
| Invocación | `CALL` | `EXEC` / `CALL` / dentro de bloques PL/SQL |
| `COMMIT` dentro | Solo en contexto no atómico, sin `SECURITY DEFINER`, sin `SET`, fuera de bloques con `EXCEPTION` | En cualquier procedimiento (y en funciones no llamadas desde SQL) |
| Transacciones autónomas | No (se simulan con conexiones separadas) | `PRAGMA AUTONOMOUS_TRANSACTION` |
| Organización | Procedimientos sueltos por esquema | Procedimientos sueltos o en **paquetes** |
| Derechos por defecto | Invocador | Definidor (`AUTHID DEFINER`) |
| `COMMIT` desde un bloque con manejador de excepciones | No permitido | Permitido |
| Cursores tras `COMMIT` | Los cursores de bucles `FOR` se materializan y continúan | Los cursores abiertos pueden seguir usándose, con riesgo de `ORA-01555` en recorridos largos |

Al migrar de Oracle, la combinación habitual "bucle con `COMMIT` dentro de un bloque con `EXCEPTION`" **no funciona** en PostgreSQL y debe reestructurarse ([S7D5](S7D5_MANEJO_EXCEPCIONES.md)).

---

## 6. Ejemplos ilustrativos

### 6.1. Purga por lotes con confirmación intermedia

```sql
CREATE PROCEDURE mantenimiento.purgar_logs(p_dias integer, p_lote integer DEFAULT 10000)
LANGUAGE plpgsql
AS $$
DECLARE
    v_limite  timestamptz := now() - make_interval(days => p_dias);
    v_filas   bigint;
    v_total   bigint := 0;
BEGIN
    LOOP
        DELETE FROM app.log_aplicacion
        WHERE  ctid IN (SELECT ctid
                        FROM   app.log_aplicacion
                        WHERE  fecha < v_limite
                        LIMIT  p_lote);
        GET DIAGNOSTICS v_filas = ROW_COUNT;
        EXIT WHEN v_filas = 0;

        v_total := v_total + v_filas;
        COMMIT;
        RAISE NOTICE '% filas eliminadas (acumulado %)', v_filas, v_total;
    END LOOP;
END;
$$;

REVOKE EXECUTE ON PROCEDURE mantenimiento.purgar_logs(integer, integer) FROM PUBLIC;

CALL mantenimiento.purgar_logs(90);
```

Qué ilustra:

- `v_limite` se calcula **una vez**: todos los lotes usan el mismo límite, aunque el proceso dure horas.
- Cada lote es una transacción corta: libera bloqueos, permite a `VACUUM` limpiar las tuplas muertas de los lotes ya confirmados y mantiene acotado el retraso de las réplicas.
- El procedimiento es **reanudable** por naturaleza: si falla, volver a llamarlo borra solo lo que queda.
- Con un índice sobre `fecha`, la subconsulta de cada lote localiza rápidamente las filas; sin él, cada lote recorrería la tabla.
- Para purgas periódicas de grandes volúmenes, eliminar **particiones** completas es todavía más eficiente (particionamiento, más adelante en el plan).

### 6.2. Proceso reanudable con tabla de control

```sql
CREATE TABLE mantenimiento.control_proceso (
    proceso      text PRIMARY KEY,
    ultimo_id    bigint NOT NULL DEFAULT 0,
    actualizado  timestamptz NOT NULL DEFAULT now()
);

CREATE PROCEDURE mantenimiento.recalcular_totales(p_lote integer DEFAULT 5000)
LANGUAGE plpgsql
AS $$
DECLARE
    v_desde  bigint;
    v_hasta  bigint;
BEGIN
    INSERT INTO mantenimiento.control_proceso (proceso) VALUES ('recalcular_totales')
    ON CONFLICT (proceso) DO NOTHING;
    COMMIT;

    LOOP
        SELECT ultimo_id INTO v_desde
        FROM   mantenimiento.control_proceso
        WHERE  proceso = 'recalcular_totales';

        SELECT max(pedido_id) INTO v_hasta
        FROM  (SELECT pedido_id FROM ventas.pedido
               WHERE  pedido_id > v_desde
               ORDER  BY pedido_id
               LIMIT  p_lote) t;

        EXIT WHEN v_hasta IS NULL;

        UPDATE ventas.pedido p
        SET    total = s.suma
        FROM  (SELECT pedido_id, sum(cantidad * precio) AS suma
               FROM   ventas.linea
               WHERE  pedido_id > v_desde AND pedido_id <= v_hasta
               GROUP  BY pedido_id) s
        WHERE  p.pedido_id = s.pedido_id
        AND    p.total IS DISTINCT FROM s.suma;

        UPDATE mantenimiento.control_proceso
        SET    ultimo_id = v_hasta, actualizado = now()
        WHERE  proceso = 'recalcular_totales';

        COMMIT;      -- el lote y su punto de control se confirman juntos
    END LOOP;
END;
$$;
```

La actualización de los datos y la del punto de control se confirman **en la misma transacción**: nunca puede quedar un lote procesado sin registrar, ni registrado sin procesar. Volver a ejecutar el procedimiento continúa desde `ultimo_id`. Para reiniciar el proceso desde cero, basta con poner `ultimo_id = 0`.

### 6.3. El error de contexto atómico

```sql
BEGIN;
CALL mantenimiento.purgar_logs(90);
-- ERROR:  invalid transaction termination
-- CONTEXT:  PL/pgSQL function mantenimiento.purgar_logs(integer,integer) line 15 at COMMIT
ROLLBACK;
```

```python
# Python con psycopg 3: activar autocommit para poder llamar a procedimientos con COMMIT
import psycopg

with psycopg.connect("dbname=erp user=operador", autocommit=True) as conn:
    conn.execute("CALL mantenimiento.purgar_logs(%s)", (90,))
```

Con `autocommit=False` (el valor por defecto de psycopg), el controlador enviaría `BEGIN` antes del `CALL` y se produciría el mismo error.

### 6.4. `COMMIT` dentro de un bloque con manejador de excepciones

```sql
-- No funciona en PostgreSQL
CREATE PROCEDURE procesar_cola() LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
    FOR r IN SELECT id FROM cola WHERE estado = 'PENDIENTE' LOOP
        BEGIN
            PERFORM procesar_elemento(r.id);
            COMMIT;                                   -- ERROR: cannot commit while a subtransaction is active
        EXCEPTION WHEN OTHERS THEN
            UPDATE cola SET estado = 'ERROR' WHERE id = r.id;
        END;
    END LOOP;
END; $$;
```

```sql
-- Reestructurado: el bloque con EXCEPTION protege el trabajo; el COMMIT queda fuera de él
CREATE PROCEDURE procesar_cola() LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
    FOR r IN SELECT id FROM cola WHERE estado = 'PENDIENTE' ORDER BY id LOOP
        BEGIN
            PERFORM procesar_elemento(r.id);
            UPDATE cola SET estado = 'OK' WHERE id = r.id;
        EXCEPTION WHEN OTHERS THEN
            UPDATE cola SET estado = 'ERROR', detalle = SQLERRM WHERE id = r.id;
        END;
        COMMIT;                                       -- fuera del bloque con EXCEPTION
    END LOOP;
END; $$;
```

Es la reestructuración típica al migrar código de Oracle. El detalle de por qué un bloque con `EXCEPTION` es una subtransacción se desarrolla en [S7D5](S7D5_MANEJO_EXCEPCIONES.md). Confirmar después de **cada** elemento tiene el costo de una escritura síncrona de WAL por elemento; si la cola es grande, conviene confirmar cada N elementos.

### 6.5. `COMMIT AND CHAIN` y nivel de aislamiento

```sql
CREATE PROCEDURE informe_consistente() LANGUAGE plpgsql AS $$
BEGIN
    COMMIT;                                       -- cierra la transacción en la que se inició el CALL
    SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;   -- primera sentencia de la nueva transacción
    INSERT INTO resumen_ventas SELECT ... ;      -- parte 1, con una instantánea fija
    COMMIT AND CHAIN;                             -- la nueva transacción también es REPEATABLE READ
    INSERT INTO resumen_stock SELECT ... ;       -- parte 2, con una instantánea nueva pero el mismo nivel
END; $$;

CALL informe_consistente();
```

`SET TRANSACTION` debe ser la primera sentencia de una transacción. Como el propio `CALL` ya se ejecuta dentro de una transacción que ha empezado a trabajar, el procedimiento la cierra primero con `COMMIT` y fija el nivel al comienzo de la siguiente. Con `COMMIT` simple en lugar de `COMMIT AND CHAIN`, la segunda parte se ejecutaría con el nivel por defecto de la sesión.

### 6.6. Programación con `pg_cron`

```sql
-- Purga diaria a las 03:15
SELECT cron.schedule('purga_logs_diaria', '15 3 * * *',
                     'CALL mantenimiento.purgar_logs(90)');

-- VACUUM no puede ir dentro de un procedimiento, pero pg_cron puede ejecutarlo directamente
SELECT cron.schedule('vacuum_logs', '45 3 * * *',
                     'VACUUM (ANALYZE) app.log_aplicacion');
```

`pg_cron` ejecuta cada tarea como sentencia de nivel superior, por lo que los procedimientos pueden usar `COMMIT`. El historial de ejecuciones queda en `cron.job_run_details`.

### 6.7. Tabla de progreso visible desde otras sesiones

```sql
-- Dentro del bucle de un procedimiento, tras cada lote:
UPDATE mantenimiento.progreso
SET    procesadas = procesadas + v_filas,
       ultimo_lote = clock_timestamp()
WHERE  proceso = 'purga_logs';
COMMIT;

-- Desde otra sesión, en cualquier momento:
SELECT proceso, procesadas, ultimo_lote,
       clock_timestamp() - ultimo_lote AS desde_ultimo_lote
FROM   mantenimiento.progreso;
```

Se usa `clock_timestamp()` (hora real) en lugar de `now()`, que devuelve la hora de **inicio de la transacción** y, por tanto, cambia solo en cada lote.

---

## 7. Enfoque profesional DBA

- **Usar procedimientos para los procesos por lotes en el servidor** (purgas, archivado, recálculos, migraciones de datos), con lotes de tamaño medido, transacciones cortas y, si es necesario, pausas entre lotes.
- **Diseñar procesos reanudables e idempotentes:** condiciones que seleccionan lo pendiente, recorrido por clave y puntos de control confirmados junto con cada lote.
- **Conocer y comunicar las reglas del contexto no atómico** a los equipos de desarrollo: autocommit del controlador, ausencia de `BEGIN` explícito, ni `SECURITY DEFINER` ni `SET` en procedimientos con `COMMIT`, ni `COMMIT` dentro de bloques con `EXCEPTION`.
- **Gestionar la seguridad:** revocar `EXECUTE` a `PUBLIC`, ejecutar los procesos con roles dedicados de privilegios mínimos, calificar los objetos con su esquema (al no poder fijar `search_path` en el procedimiento si usa `COMMIT`).
- **Proporcionar observabilidad:** `application_name`, tablas de progreso, `RAISE LOG` y registro de inicio, fin, filas procesadas y errores de cada ejecución.
- **Programar con las herramientas adecuadas:** `pg_cron` u orquestadores externos para `CALL`; ejecución directa (no dentro de procedimientos) para `VACUUM`, `REINDEX CONCURRENTLY` y similares.
- **Considerar el impacto en la infraestructura:** WAL generado y sincronizaciones por `COMMIT`, retraso de réplicas, conexiones ocupadas durante procesos largos (especialmente con *poolers*), y ventanas de ejecución.
- **Planificar las migraciones desde Oracle:** identificar procedimientos con `COMMIT` en bloques con manejadores de excepciones, transacciones autónomas y paquetes con estado, que requieren rediseño.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `CALL` dentro de `BEGIN ... COMMIT` | `invalid transaction termination` | Ejecutar el `CALL` fuera de transacciones explícitas |
| Controlador con autocommit desactivado (psycopg, ORM, JDBC configurado) | El mismo error | Conexión en modo autocommit para el `CALL` |
| Procedimiento `SECURITY DEFINER` o con `SET` que hace `COMMIT` | Error al confirmar | `SECURITY INVOKER`, objetos calificados; funciones `SECURITY DEFINER` acotadas para las partes privilegiadas |
| `COMMIT` dentro de un bloque con `EXCEPTION` | `cannot commit while a subtransaction is active` | Mover el `COMMIT` fuera del bloque protegido |
| Lotes de una fila | Una sincronización de WAL por fila; proceso muy lento | Lotes de miles de filas |
| Lotes enormes | Transacciones largas con todos sus efectos | Lotes medidos (segundos) |
| Proceso que falla a mitad | Estado parcialmente procesado | Diseño idempotente y puntos de control |
| Bucle `FOR` sobre una consulta grande con `COMMIT` | Materialización de todas las filas restantes en el primer `COMMIT`; el bucle no ve cambios posteriores | Recorrido por lotes con consultas acotadas por clave |
| `now()` en procesos con varios `COMMIT` | Cambia en cada transacción | Calcular límites al inicio; `clock_timestamp()` para marcas reales |
| `VACUUM`, `CREATE INDEX CONCURRENTLY` dentro del procedimiento | Error | Ejecutar fuera, con `pg_cron` o scripts |
| Procedimientos largos con *pooler* en modo transacción | Conexión ocupada durante horas | Conexión directa o *pool* dedicado |
| `EXECUTE` concedido a `PUBLIC` | Cualquier usuario puede lanzar procesos masivos | `REVOKE ... FROM PUBLIC` |
| JDBC con sintaxis `{call ...}` | Traducción a `SELECT` (para funciones) | `CALL` directo o `escapeSyntaxCallMode` |
| Migración de procedimientos Oracle con transacciones autónomas | Sin equivalente nativo | Rediseño o conexiones separadas (`dblink`) |

---

## 9. Resumen conceptual

- Un **procedimiento** (`CREATE PROCEDURE`, PostgreSQL 11+) se invoca con **`CALL`** como sentencia independiente, no devuelve un valor en una expresión y puede devolver datos mediante parámetros **`INOUT`** y **`OUT`** (14+).
- Su capacidad distintiva es el **control de transacciones**: `COMMIT`, `ROLLBACK` y sus variantes `AND CHAIN`, que confirman o revierten el trabajo hecho hasta ese punto y abren automáticamente una transacción nueva, mientras el procedimiento continúa.
- El control de transacciones solo funciona en un **contexto no atómico**: `CALL` de nivel superior fuera de transacciones explícitas, o cadenas de `CALL`/`DO` sin funciones intermedias. Lo impiden `BEGIN` explícito, controladores con autocommit desactivado, `SECURITY DEFINER`, cláusulas `SET` y bloques con `EXCEPTION`.
- Internamente, cada `COMMIT` confirma la transacción (WAL, bloqueos, visibilidad) e inicia otra con una instantánea nueva; el estado de PL/pgSQL se conserva, y los cursores de los bucles `FOR` se **materializan** para sobrevivir a la confirmación.
- Las **funciones** siguen siendo la elección para todo lo que se usa en expresiones, índices, restricciones y triggers, o debe ser atómico con la sentencia que lo llama; los **procedimientos**, para acciones y procesos por lotes.
- Los procesos por lotes deben tener **lotes medidos**, ser **reanudables e idempotentes** (condiciones sobre lo pendiente, recorrido por clave, puntos de control confirmados con cada lote) y ser **observables** (tablas de progreso, registro de ejecuciones).
- `VACUUM`, `CREATE INDEX CONCURRENTLY` y otras sentencias no pueden ejecutarse dentro de procedimientos; se programan aparte.
- Frente a Oracle, PostgreSQL impone más restricciones al `COMMIT` (no en bloques con manejadores de excepciones, no con `SECURITY DEFINER`) y no tiene transacciones autónomas ni paquetes, lo que exige rediseño en las migraciones.

---

## Referencias y documentación oficial

- [PostgreSQL — CREATE PROCEDURE](https://www.postgresql.org/docs/current/sql-createprocedure.html)
- [PostgreSQL — CALL](https://www.postgresql.org/docs/current/sql-call.html)
- [PostgreSQL — ALTER PROCEDURE](https://www.postgresql.org/docs/current/sql-alterprocedure.html)
- [PostgreSQL — User-Defined Procedures](https://www.postgresql.org/docs/current/xproc.html)
- [PostgreSQL — PL/pgSQL: Transaction Management](https://www.postgresql.org/docs/current/plpgsql-transactions.html)
- [PostgreSQL — PL/pgSQL: Calling a Procedure](https://www.postgresql.org/docs/current/plpgsql-control-structures.html#PLPGSQL-STATEMENTS-CALLING-PROCEDURE)
- [PostgreSQL — DO](https://www.postgresql.org/docs/current/sql-do.html)
- [PostgreSQL — COMMIT (`AND CHAIN`)](https://www.postgresql.org/docs/current/sql-commit.html)
- [PostgreSQL — SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- [PostgreSQL — PL/Python: Transaction Management](https://www.postgresql.org/docs/current/plpython-transactions.html)
- [PostgreSQL 11 — Release Notes (procedimientos y control de transacciones)](https://www.postgresql.org/docs/11/release-11.html)
- [PostgreSQL 14 — Release Notes (parámetros `OUT` en procedimientos)](https://www.postgresql.org/docs/14/release-14.html)
- [PgJDBC — Connection properties (`escapeSyntaxCallMode`)](https://jdbc.postgresql.org/documentation/use/)
- [psycopg 3 — Transactions management (autocommit)](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- [pg_cron — Repositorio y documentación](https://github.com/citusdata/pg_cron)

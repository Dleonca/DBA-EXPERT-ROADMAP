# Manejo de excepciones en PostgreSQL

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudia cómo PostgreSQL representa, emite, propaga y permite capturar los **errores**: el modelo de errores del servidor (códigos `SQLSTATE`, niveles de severidad, campos del error), la emisión de errores y mensajes con `RAISE`, la captura con el bloque **`EXCEPTION`** de PL/pgSQL y `GET STACKED DIAGNOSTICS`, y, sobre todo, la **implementación interna** de la captura mediante **subtransacciones**, con sus consecuencias en el estado de los datos, el rendimiento y el control de transacciones. Se analizan los patrones correctos e incorrectos de manejo de errores, el registro de errores y la configuración del servidor para su diagnóstico. Se apoya en [S4D5](S4D5_TRANSACCIONES_BASICAS.md) (transacciones y su estado tras un error), [S7D2](S7D2_PLPGSQL.md) (PL/pgSQL), [S7D3](S7D3_PROCEDIMIENTOS.md) (procedimientos y `COMMIT`) y [S7D4](S7D4_TRIGGERS.md) (triggers). El manejo de excepciones en PL/SQL de Oracle se estudia en la Semana 8. Versión de referencia: **PostgreSQL 17**, con notas sobre la 18.

---

## 1. Introducción

Una **excepción** es una condición anómala que interrumpe el flujo normal de ejecución: una violación de restricción, una división por cero, un dato con formato inválido, un bloqueo mutuo, una consulta cancelada, o un error que el propio código decide lanzar porque una regla de negocio no se cumple.

El **manejo de excepciones** consiste en decidir qué hacer ante cada una:

- **Dejar que se propague** hasta quien llamó (la aplicación), que decide si reintenta, informa al usuario o aborta el proceso.
- **Capturarla** en el código del servidor para recuperarse (continuar con otra alternativa), **traducirla** (convertir un error técnico en un mensaje de negocio), **enriquecerla** (añadir contexto) o **registrarla**.
- **Lanzarla** deliberadamente para impedir que una operación inválida continúe.

En PostgreSQL, el manejo de errores tiene particularidades que lo distinguen de otros motores y lenguajes:

- Un error en una transacción la deja **abortada**: ninguna sentencia posterior se ejecuta hasta un `ROLLBACK` ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 2.2). No basta con "ignorar el error y seguir".
- Capturar un error en PL/pgSQL **revierte automáticamente** todos los cambios hechos en el bloque protegido, porque el bloque se implementa como una **subtransacción**. Esto da una semántica limpia, pero tiene **costo** y **limitaciones** (no se puede hacer `COMMIT` dentro de un bloque con manejador).
- Los errores se identifican con **códigos estándar** (`SQLSTATE`), lo que permite a las aplicaciones reaccionar de forma precisa (por ejemplo, reintentar solo ante fallos de serialización o bloqueos mutuos).

Para un DBA, el manejo de excepciones importa porque:

- Un manejo incorrecto **oculta errores** (capturas que lo ignoran todo), deja **datos inconsistentes** o produce **degradaciones de rendimiento** difíciles de diagnosticar (subtransacciones masivas).
- La **configuración del registro** de errores del servidor determina si se puede diagnosticar un incidente a partir del log.
- El DBA define, junto con desarrollo, las **convenciones** de códigos de error propios, mensajes y reintentos.

---

## 2. Fundamentos y conceptos

### 2.1. Niveles de severidad

Todo mensaje que produce el servidor tiene un nivel de severidad:

| Nivel | Significado | Efecto |
| --- | --- | --- |
| `DEBUG1` a `DEBUG5` | Información de depuración | Ninguno |
| `LOG` | Información para el administrador | Se registra en el log; normalmente no se envía al cliente |
| `INFO` | Información solicitada explícitamente (por ejemplo, `VACUUM VERBOSE`) | Se envía al cliente |
| `NOTICE` | Información útil para el usuario | Se envía al cliente |
| `WARNING` | Advertencia de una situación probablemente no deseada | Se envía al cliente; la ejecución continúa |
| **`ERROR`** | Error que **aborta la sentencia actual** | La transacción queda abortada |
| **`FATAL`** | Error que **termina la sesión** actual | La conexión se cierra |
| **`PANIC`** | Error que obliga a **reiniciar todo el servidor** | Todas las sesiones terminan; recuperación desde el WAL |

Los niveles `ERROR` y superiores son **excepciones**: interrumpen la ejecución. Los inferiores son **mensajes**: la ejecución continúa. Solo los errores de nivel `ERROR` pueden capturarse en PL/pgSQL; `FATAL` y `PANIC` no.

Qué mensajes llegan al cliente y cuáles al log se controla con `client_min_messages` (por defecto `NOTICE`) y `log_min_messages` (por defecto `WARNING`).

### 2.2. Códigos `SQLSTATE`

Cada error tiene un código **`SQLSTATE`** de **cinco caracteres**, definido por el estándar SQL y ampliado por PostgreSQL:

- Los **dos primeros caracteres** indican la **clase** del error.
- Los **tres restantes**, la condición concreta dentro de la clase. Un código terminado en `000` representa la clase en general.

Clases más relevantes:

| Clase | Significado | Ejemplos (código, nombre de condición) |
| --- | --- | --- |
| `00` | Éxito | `00000` `successful_completion` |
| `01` | Advertencia | `01000` `warning` |
| `02` | Sin datos | `02000` `no_data` |
| `08` | Excepción de conexión | `08006` `connection_failure` |
| `22` | Excepción de datos | `22012` `division_by_zero`, `22P02` `invalid_text_representation`, `22001` `string_data_right_truncation`, `22003` `numeric_value_out_of_range` |
| **`23`** | **Violación de restricción de integridad** | `23505` `unique_violation`, `23503` `foreign_key_violation`, `23502` `not_null_violation`, `23514` `check_violation`, `23P01` `exclusion_violation` |
| `25` | Estado de transacción inválido | `25P02` `in_failed_sql_transaction`, `25006` `read_only_sql_transaction` |
| `28` | Autorización inválida | `28P01` `invalid_password` |
| **`40`** | **Reversión de transacción** | `40001` `serialization_failure`, `40P01` `deadlock_detected` |
| `42` | Error de sintaxis o de acceso | `42601` `syntax_error`, `42501` `insufficient_privilege`, `42P01` `undefined_table`, `42703` `undefined_column` |
| `53` | Recursos insuficientes | `53100` `disk_full`, `53200` `out_of_memory`, `53300` `too_many_connections` |
| `55` | Objeto en estado no válido | `55P03` `lock_not_available` |
| `57` | Intervención del operador | `57014` `query_canceled`, `57P01` `admin_shutdown` |
| `P0` | Errores de PL/pgSQL | `P0001` `raise_exception`, `P0002` `no_data_found`, `P0003` `too_many_rows`, `P0004` `assert_failure` |
| `XX` | Error interno | `XX000` `internal_error`, `XX001` `data_corrupted` |

Cada código tiene un **nombre de condición** (`unique_violation`, `division_by_zero`...) que se usa en los manejadores de PL/pgSQL. La lista completa está en el apéndice A de la documentación.

Los códigos son el mecanismo **estable** para identificar errores: los **mensajes** pueden cambiar entre versiones y dependen del idioma configurado (`lc_messages`); los códigos no. Las aplicaciones y los manejadores deben decidir según el **código**, nunca analizando el texto del mensaje.

### 2.3. Campos de un error

Un error de PostgreSQL no es solo un mensaje: es una estructura con varios campos, que se transmiten al cliente y pueden registrarse:

| Campo | Contenido |
| --- | --- |
| Severidad | `ERROR`, `FATAL`... |
| `SQLSTATE` | Código del error |
| Mensaje (*message*) | Descripción principal, breve |
| Detalle (*detail*) | Información adicional (por ejemplo, el valor duplicado: `Key (correo)=(a@b.com) already exists.`) |
| Sugerencia (*hint*) | Recomendación para resolverlo |
| Contexto (*context*) | Pila de llamadas: funciones, líneas y sentencias por las que pasó el error |
| Posición | Posición del error en el texto de la sentencia |
| Esquema, tabla, columna, tipo de dato, restricción | Objeto relacionado, cuando aplica (por ejemplo, el nombre de la restricción violada) |

El campo **restricción** (`CONSTRAINT_NAME`) es especialmente útil: permite a una aplicación saber **qué** restricción falló sin analizar el mensaje, y mapearla a un mensaje de negocio ("ya existe un cliente con ese correo"). Es otra razón para **nombrar las restricciones** ([S4D4](S4D4_RESTRICCIONES.md), sección 2.2).

### 2.4. Emitir mensajes y errores: `RAISE`

```sql
RAISE [ nivel ] 'formato' [, expresion, ...] [ USING opcion = valor [, ...] ];
RAISE [ nivel ] nombre_condicion [ USING ... ];
RAISE [ nivel ] SQLSTATE 'codigo' [ USING ... ];
RAISE [ nivel ] USING opcion = valor [, ...];
RAISE;                                    -- solo dentro de un manejador: relanza el error actual
```

| Elemento | Uso |
| --- | --- |
| Nivel | `DEBUG`, `LOG`, `INFO`, `NOTICE`, `WARNING`, **`EXCEPTION`** (por defecto) |
| Formato | Texto con `%` como marcadores, sustituidos por las expresiones (`%%` para un `%` literal) |
| `USING MESSAGE` | Mensaje (si no se dio en el formato) |
| `USING DETAIL`, `HINT` | Detalle y sugerencia |
| `USING ERRCODE` | Código `SQLSTATE` (o nombre de condición) |
| `USING COLUMN`, `CONSTRAINT`, `DATATYPE`, `TABLE`, `SCHEMA` | Objetos relacionados |

Sin `ERRCODE`, `RAISE EXCEPTION` usa `P0001` (`raise_exception`).

#### Códigos de error propios

Para errores de negocio, conviene definir **códigos propios** que las aplicaciones puedan reconocer. PostgreSQL permite cualquier código de cinco caracteres (dígitos y letras mayúsculas) distinto de `00000`. Recomendaciones:

- No usar códigos terminados en `000` (representan clases).
- Evitar las clases que usa PostgreSQL, para no confundir errores propios con errores del sistema. Una práctica habitual es reservar una clase propia (por ejemplo, códigos que empiezan por una letra no usada por el estándar) y documentar el catálogo de códigos de la organización.

### 2.5. Capturar errores: el bloque `EXCEPTION`

```sql
BEGIN
    sentencias;
EXCEPTION
    WHEN condicion [ OR condicion ... ] THEN
        sentencias_del_manejador;
    WHEN condicion THEN
        ...
END;
```

| Forma de la condición | Captura |
| --- | --- |
| Nombre de condición (`unique_violation`) | Ese error concreto |
| Nombre de clase (`integrity_constraint_violation`) | Todos los errores de la clase |
| `SQLSTATE 'código'` | Un código concreto, incluidos los códigos propios |
| **`OTHERS`** | Todos los errores, **excepto** `query_canceled` (`57014`) y `assert_failure` (`P0004`), que solo se capturan nombrándolos explícitamente |

Funcionamiento:

- Si una sentencia del bloque produce un error, la ejecución **salta** al primer manejador cuya condición coincida.
- Si ninguno coincide, el error **se propaga** al bloque exterior (y, si nadie lo captura, a quien llamó a la función).
- Dentro de un manejador están disponibles las variables **`SQLSTATE`** (código) y **`SQLERRM`** (mensaje).
- `RAISE;` sin argumentos dentro del manejador **relanza** el error original.
- Si el propio manejador produce un error, ese nuevo error se propaga (no se captura en el mismo bloque).

### 2.6. Información detallada: `GET STACKED DIAGNOSTICS`

Dentro de un manejador, `GET STACKED DIAGNOSTICS` obtiene todos los campos del error capturado:

```sql
EXCEPTION WHEN OTHERS THEN
    GET STACKED DIAGNOSTICS
        v_estado     = RETURNED_SQLSTATE,
        v_mensaje    = MESSAGE_TEXT,
        v_detalle    = PG_EXCEPTION_DETAIL,
        v_sugerencia = PG_EXCEPTION_HINT,
        v_contexto   = PG_EXCEPTION_CONTEXT,
        v_restriccion= CONSTRAINT_NAME,
        v_tabla      = TABLE_NAME,
        v_columna    = COLUMN_NAME;
```

`PG_EXCEPTION_CONTEXT` contiene la **pila de llamadas** en el momento del error (qué función, qué línea, qué sentencia), imprescindible para registrar errores de forma útil. No debe confundirse con `GET DIAGNOSTICS` (sin `STACKED`), que informa de la **última sentencia** ejecutada (`ROW_COUNT`, `PG_CONTEXT`; [S7D2](S7D2_PLPGSQL.md), sección 2.4).

---

## 3. Arquitectura y componentes

### 3.1. El sistema de errores del servidor

Internamente, PostgreSQL gestiona los errores con un mecanismo propio (las rutinas `ereport`/`elog` del código C):

1. El código que detecta el problema construye el error con su nivel, código y campos.
2. Para niveles inferiores a `ERROR`, el mensaje se envía al cliente y/o al log según la configuración, y la ejecución continúa.
3. Para `ERROR`, el servidor **interrumpe** la ejecución de la sentencia y **retrocede** (mediante un salto no local, `longjmp`) hasta el punto que debe gestionar el error: el bucle principal del proceso servidor o un manejador de PL/pgSQL.
4. Se liberan los recursos de la sentencia (memoria, bloqueos de búfer, ficheros temporales) y se marca la **transacción como abortada**.
5. El error se envía al cliente con todos sus campos y se registra en el log según `log_min_error_statement` y `log_min_messages`.

Para `FATAL`, el proceso servidor termina tras enviar el error. Para `PANIC`, el postmaster reinicia todos los procesos y se ejecuta la recuperación desde el WAL.

### 3.2. Estado de la transacción tras un error

En PostgreSQL, un error deja la transacción **abortada** ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 2.2):

```text
BEGIN;
INSERT ...;           -- OK
INSERT ...;           -- ERROR: duplicate key value violates unique constraint
SELECT 1;             -- ERROR: current transaction is aborted, commands ignored until end of transaction block (25P02)
COMMIT;               -- responde ROLLBACK
```

Las alternativas para continuar tras un error dentro de la misma transacción son:

- **`SAVEPOINT`** antes de la sentencia arriesgada y **`ROLLBACK TO SAVEPOINT`** tras el error (desde el cliente).
- Un **bloque `EXCEPTION`** de PL/pgSQL, que hace lo mismo automáticamente (sección 3.3).
- En `psql`, `\set ON_ERROR_ROLLBACK on` (o `interactive`), que crea un savepoint implícito antes de cada sentencia.

Este comportamiento difiere del de Oracle, donde un error revierte solo la sentencia fallida y la transacción continúa.

### 3.3. Implementación del bloque `EXCEPTION`: subtransacciones

Esta es la clave del manejo de excepciones en PL/pgSQL:

> **Al entrar en un bloque que tiene sección `EXCEPTION`, PL/pgSQL crea una subtransacción** (equivalente a un `SAVEPOINT`). Si el bloque termina sin error, la subtransacción se confirma dentro de la transacción principal (equivalente a `RELEASE SAVEPOINT`). Si se produce un error, **se revierte la subtransacción** (equivalente a `ROLLBACK TO SAVEPOINT`) y después se ejecuta el manejador.

Consecuencias directas:

1. **Todos los cambios en la base de datos** hechos dentro del bloque protegido **se deshacen** al capturar el error. El manejador se ejecuta como si el bloque no hubiera modificado nada.
2. Las **variables locales** de PL/pgSQL **no** se revierten: conservan el valor que tenían en el momento del error (las variables no forman parte de la transacción).
3. Los **bloqueos** adquiridos dentro del bloque se liberan al revertirse la subtransacción (salvo los que ya tenía la transacción principal).
4. La transacción principal **sigue viva**: tras el manejador, la ejecución continúa normalmente.
5. El bloque es una subtransacción, por lo que **no se puede ejecutar `COMMIT` ni `ROLLBACK`** dentro de él ([S7D3](S7D3_PROCEDIMIENTOS.md), sección 2.5).
6. La subtransacción se crea **al entrar en el bloque**, haya o no error: el costo se paga **siempre**.

```text
Transacción principal ─────────────────────────────────────────────►
        │
        ├─ Entra en bloque con EXCEPTION → SAVEPOINT implícito (subtransacción)
        │      INSERT ... (ok)
        │      UPDATE ... → ERROR
        │  ← ROLLBACK TO SAVEPOINT implícito: se deshacen el INSERT y el UPDATE
        │  → se ejecuta el manejador WHEN ... THEN
        │
        └─ La transacción principal continúa
```

### 3.4. El costo de las subtransacciones

Cada subtransacción tiene un costo que normalmente es pequeño, pero que se vuelve importante a gran escala:

| Aspecto | Detalle |
| --- | --- |
| **Creación** | Cada entrada en un bloque con `EXCEPTION` crea la subtransacción y sus estructuras de memoria |
| **Identificador propio** | Si la subtransacción **escribe** en la base de datos, recibe su propio XID (*subXID*), que consume identificadores de transacción y se registra en `pg_subtrans` |
| **Caché de subtransacciones por proceso** | Cada proceso servidor guarda en memoria compartida hasta **64** subXID activos de su transacción. Si una transacción supera ese número de subtransacciones con escritura aún no cerradas en su jerarquía, la caché **se desborda** (*subtransaction overflow*) |
| **Efecto del desbordamiento** | Las demás sesiones, al comprobar la visibilidad de filas, deben consultar `pg_subtrans` (en disco, con una caché limitada en memoria) para saber a qué transacción principal pertenece cada subXID. En sistemas con mucha concurrencia, esto produce contención (esperas en los bloqueos de `SubtransSLRU` / `SubtransBuffer`) y degradaciones severas, especialmente en las **réplicas** |
| **Bloqueos de filas compartidos** | Las subtransacciones aumentan el uso de *multixacts* cuando varias subtransacciones bloquean la misma fila |

Desde PostgreSQL 17, el tamaño de las cachés de las estructuras SLRU (incluida `pg_subtrans`) es configurable (`subtransaction_buffers`), lo que mitiga parte del problema.

Patrones que generan muchas subtransacciones:

- Un bloque con `EXCEPTION` **dentro de un bucle** que procesa miles de filas: una subtransacción por iteración.
- Funciones con manejadores llamadas **por fila** en consultas o triggers.
- Controladores o herramientas que crean un **savepoint por sentencia** (`ON_ERROR_ROLLBACK`, algunos ORM y controladores con "autosave", como la opción `autosave` de PgJDBC).

La recomendación práctica: usar bloques `EXCEPTION` **donde realmente hay que recuperarse** de un error, no por costumbre en todas las funciones, y evitarlos dentro de bucles grandes cuando sea posible (validando antes, o usando construcciones que no fallan, como `INSERT ... ON CONFLICT`).

### 3.5. Propagación de errores entre funciones y triggers

- Un error no capturado en una función se **propaga** a quien la llamó, que puede ser otra función (con su propio bloque `EXCEPTION`), un trigger o una sentencia SQL del cliente.
- El campo **contexto** del error acumula cada nivel por el que pasa: `PL/pgSQL function f2() line 5 at SQL statement` → `PL/pgSQL function f1() line 10 at PERFORM` → `SQL statement "..."`.
- Un error en un **trigger** aborta la **sentencia** que lo disparó, con todos sus efectos (incluidos los de otros triggers ya ejecutados). Un trigger puede usarse deliberadamente para impedir una operación lanzando `RAISE EXCEPTION`.
- Un error capturado y no relanzado **desaparece**: quien llamó a la función nunca sabrá que ocurrió.

---

## 4. Funcionamiento interno

### 4.1. Ejecución de un bloque con manejador paso a paso

Para el bloque:

```sql
BEGIN
    INSERT INTO cliente (correo, nombre) VALUES (p_correo, p_nombre);
    INSERT INTO auditoria_alta (correo) VALUES (p_correo);
EXCEPTION
    WHEN unique_violation THEN
        RAISE NOTICE 'El cliente % ya existía', p_correo;
END;
```

1. Al entrar en el bloque: `BeginInternalSubTransaction` (savepoint implícito).
2. Primer `INSERT`: escribe la fila; la subtransacción recibe un subXID.
3. Segundo `INSERT`: escribe la fila de auditoría.
4. Supongamos que el **primer** `INSERT` falló por clave duplicada: el servidor genera el error `23505`, salta al manejador de PL/pgSQL.
5. PL/pgSQL **revierte la subtransacción**: se deshace todo lo hecho en el bloque (en este caso, nada se había completado).
6. Busca un manejador: `unique_violation` coincide con `23505`.
7. Ejecuta el manejador (`RAISE NOTICE`) en el contexto de la **transacción principal**.
8. Continúa con la sentencia siguiente al bloque.

Si el error hubiera ocurrido en el **segundo** `INSERT` (por ejemplo, una violación en la tabla de auditoría con otro código), y no hubiera manejador para ese código, el error se propagaría; pero si lo hubiera, el primer `INSERT` (el de `cliente`) **también se desharía**, porque está dentro del mismo bloque protegido. El bloque es **atómico**: o se aplica entero o no se aplica nada.

### 4.2. Granularidad de los bloques protegidos

Como cada bloque con `EXCEPTION` es una unidad atómica, el **tamaño** del bloque define qué se deshace ante un error:

```sql
-- Un bloque por elemento: un error deshace solo ese elemento
FOR r IN SELECT ... LOOP
    BEGIN
        -- procesar r
    EXCEPTION WHEN OTHERS THEN
        -- registrar el error de r y seguir
    END;
END LOOP;

-- Un bloque para todo el bucle: un error deshace TODO lo procesado en el bucle
BEGIN
    FOR r IN SELECT ... LOOP
        -- procesar r
    END LOOP;
EXCEPTION WHEN OTHERS THEN
    -- se pierde todo el trabajo del bucle
END;
```

El primer patrón permite "procesar lo que se pueda y registrar lo que falle", a costa de una subtransacción por elemento (sección 3.4). El segundo es barato, pero todo o nada. Entre ambos, una opción intermedia es procesar **por lotes**: un bloque protegido por lote y, si el lote falla, reprocesar sus elementos uno a uno.

### 4.3. Errores que no conviene capturar en el servidor

Algunos errores **no** deben capturarse dentro de funciones, porque la recuperación correcta no es posible en ese nivel:

| Error | Por qué no capturarlo en el servidor | Dónde manejarlo |
| --- | --- | --- |
| `40001` `serialization_failure` | La transacción completa debe reiniciarse con una **nueva instantánea**; reintentar dentro de la misma transacción vuelve a ver los mismos datos | En la **aplicación**: repetir la transacción completa ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.3) |
| `40P01` `deadlock_detected` | Igual: la transacción elegida como víctima debe repetirse completa | En la aplicación |
| `57014` `query_canceled` | Lo produce `statement_timeout` o una cancelación del administrador: capturarlo anula la intención de cancelar | No capturarlo (`OTHERS` no lo incluye) |
| `53xxx` (recursos insuficientes) | Disco lleno, memoria agotada: el manejador probablemente también fallará | Propagar y alertar |
| `XX001` `data_corrupted` y otros `XX` | Errores internos o corrupción | Propagar, registrar y escalar |

### 4.4. Registrar errores de forma persistente: el problema de la reversión

Un patrón intuitivo es registrar los errores en una tabla desde el manejador:

```sql
EXCEPTION WHEN OTHERS THEN
    INSERT INTO log_errores (momento, mensaje) VALUES (now(), SQLERRM);
    RAISE;          -- relanzar para que la operación falle
```

Esto **no funciona** como se espera: al relanzar el error, la transacción principal se aborta y el `INSERT` en `log_errores` **se revierte junto con todo lo demás**. El registro desaparece.

Opciones reales:

| Opción | Funcionamiento | Limitaciones |
| --- | --- | --- |
| **Registrar y no relanzar** | El manejador registra el error en una tabla y la función devuelve un estado de error a quien llama | La operación se considera "exitosa" desde el punto de vista de la transacción; quien llama debe comprobar el estado |
| **`RAISE LOG` / `RAISE WARNING`** | Escribir en el **log del servidor**, que no es transaccional | Hay que procesar el log; el nivel debe superar `log_min_messages` |
| **Conexión independiente** (extensiones `dblink` o `pg_background`) | Insertar el registro en **otra transacción**, que se confirma aunque la principal falle (simulación de una transacción autónoma) | Costo de abrir la conexión; complejidad; credenciales |
| **Registro en la aplicación** | La aplicación recibe el error (con todos sus campos) y lo registra en su sistema de logs o en otra transacción | El servidor no lo registra por sí mismo |

Oracle resuelve este caso con `PRAGMA AUTONOMOUS_TRANSACTION` (Semana 8); PostgreSQL no tiene transacciones autónomas nativas.

### 4.5. No hay `FINALLY`

PL/pgSQL no tiene una cláusula `FINALLY` para ejecutar código de limpieza tanto si hay error como si no. Pero, a diferencia de otros lenguajes, **raramente hace falta**: la propia transacción garantiza la limpieza de los cambios en la base de datos, de los bloqueos y de los cursores al abortarse. Los recursos que **no** son transaccionales (por ejemplo, un bloqueo de asesoramiento de sesión, `pg_advisory_lock`, o el estado en un sistema externo) deben liberarse explícitamente en el manejador (y repetirse la liberación en el camino normal), o diseñarse para que su liberación no dependa del código (por ejemplo, usar bloqueos de asesoramiento **de transacción**, `pg_advisory_xact_lock`, que se liberan solos al terminar la transacción).

---

## 5. Conceptos técnicos importantes

### 5.1. Antipatrones

| Antipatrón | Problema |
| --- | --- |
| **`EXCEPTION WHEN OTHERS THEN NULL;`** | Silencia **cualquier** error, incluidos los imprevistos (tablas inexistentes, permisos, datos corruptos). La operación parece exitosa y los datos quedan incompletos |
| Capturar con `OTHERS` y devolver un mensaje genérico | Se pierde el código, el detalle y el contexto del error original |
| Bloques `EXCEPTION` en todas las funciones "por si acaso" | Costo de subtransacciones sin beneficio; errores ocultos |
| Usar excepciones para el **flujo normal** (por ejemplo, insertar y capturar `unique_violation` en lugar de `ON CONFLICT`) | Una subtransacción por operación; consumo de XID; registros de error en el log |
| Reintentar dentro de la función ante `serialization_failure` o `deadlock_detected` | No resuelve el problema: la transacción debe repetirse completa desde fuera |
| Registrar en una tabla y relanzar | El registro se revierte |
| Analizar el **texto** de `SQLERRM` para decidir | Los mensajes cambian con la versión y el idioma; usar `SQLSTATE` y `CONSTRAINT_NAME` |
| Capturar `query_canceled` | Impide que `statement_timeout` y las cancelaciones del DBA funcionen |

### 5.2. Patrones correctos

| Patrón | Cuándo |
| --- | --- |
| **Dejar propagar** el error | Opción por defecto: la aplicación es quien sabe si reintentar, informar o abortar |
| **Capturar errores concretos** (`unique_violation`, `foreign_key_violation`...) para una recuperación específica | Cuando hay una alternativa real (por ejemplo, usar un valor existente) |
| **Traducir** errores técnicos a errores de negocio con código propio, conservando el original en el detalle | Interfaces de funciones usadas por aplicaciones |
| **Enriquecer y relanzar**: añadir contexto (qué elemento se procesaba) y relanzar | Procesos por lotes, para saber qué dato causó el error |
| **Aislar elementos** en procesos por lotes (un bloque por elemento o por lote, registrando los fallos y continuando) | Cargas en las que unos pocos registros inválidos no deben detener todo el proceso |
| **Validar antes** de operar cuando la validación es barata | Evitar excepciones en el flujo normal |
| **Construcciones que no fallan** | `INSERT ... ON CONFLICT`, `SELECT ... FOR UPDATE SKIP LOCKED`, `lock_timeout` con manejo en la aplicación |

### 5.3. Errores de negocio con información estructurada

Un error de negocio bien diseñado incluye:

- Un **código propio** documentado, que la aplicación reconoce.
- Un **mensaje** claro para el usuario o para el registro.
- **Detalle** con los datos relevantes (identificadores, valores).
- **Sugerencia**, cuando la haya.
- Opcionalmente, la **tabla**, **columna** o **restricción** asociadas.

Esto permite a la aplicación mostrar mensajes adecuados y a los equipos de soporte diagnosticar sin acceder a la base de datos.

### 5.4. Configuración del servidor para el diagnóstico de errores

| Parámetro | Efecto | Valor habitual en producción |
| --- | --- | --- |
| `log_min_messages` | Nivel mínimo de los mensajes del servidor que se escriben en el log | `warning` (por defecto) |
| **`log_min_error_statement`** | Nivel mínimo a partir del cual se registra **la sentencia que causó** el error | `error` (por defecto): toda sentencia que falla aparece en el log |
| `client_min_messages` | Nivel mínimo de los mensajes enviados al cliente | `notice` (por defecto) |
| **`log_error_verbosity`** | `terse`, `default` o `verbose` (`verbose` añade el `SQLSTATE` y la ubicación en el código fuente del servidor) | `default`; `verbose` para diagnóstico |
| **`log_line_prefix`** | Prefijo de cada línea del log; puede incluir `%e` (`SQLSTATE`), `%u` (usuario), `%d` (base), `%a` (aplicación), `%p` (proceso), `%m` (fecha con milisegundos) | Incluir al menos fecha, proceso, usuario, base, aplicación y `SQLSTATE` |
| `log_destination` | `stderr`, `csvlog`, `jsonlog` (15+), `syslog`, `eventlog` | `csvlog` o `jsonlog` facilitan el análisis automatizado (incluyen `SQLSTATE`, detalle, contexto como campos separados) |
| `lc_messages` | Idioma de los mensajes | Inglés (`C` o `en_US`) en servidores, para facilitar búsquedas y herramientas |

Indicadores de errores en las estadísticas del servidor:

- `pg_stat_database.xact_rollback`: transacciones revertidas (incluidas las abortadas por error).
- `pg_stat_database.deadlocks` y `conflicts`: bloqueos mutuos y conflictos de recuperación en réplicas.
- Las **sentencias que fallan** no se contabilizan en `pg_stat_statements` (solo las que terminan); los errores deben analizarse en el log.

### 5.5. Errores en el lado de la aplicación

Los controladores exponen el `SQLSTATE` y los campos del error:

| Cliente | Acceso al código y campos |
| --- | --- |
| JDBC | `SQLException.getSQLState()`; `PSQLException.getServerErrorMessage()` con detalle, sugerencia, restricción, tabla |
| psycopg 3 | `e.sqlstate`, `e.diag.message_detail`, `e.diag.constraint_name`; clases de excepción por código (`psycopg.errors.UniqueViolation`) |
| libpq (C) | `PQresultErrorField(res, PG_DIAG_SQLSTATE)`, y el resto de `PG_DIAG_*` |
| `psql` | `\set VERBOSITY verbose` muestra el `SQLSTATE` y la ubicación; `\errverbose` muestra el último error con todo el detalle |

La política de reintentos de la aplicación debe basarse en estos códigos: reintentar `40001` y `40P01` (repitiendo la transacción completa), tratar `55P03` (`lock_not_available`, por `lock_timeout` o `NOWAIT`) según el caso, y **no** reintentar errores de datos o de integridad (`22xxx`, `23xxx`), que se repetirán.

### 5.6. Manejo de excepciones en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL (PL/pgSQL) | Oracle (PL/SQL, Semana 8) |
| --- | --- | --- |
| Identificación | `SQLSTATE` (5 caracteres, estándar) y nombres de condición | `SQLCODE` numérico (`ORA-nnnnn`), excepciones predefinidas con nombre |
| Error en una transacción | La transacción queda **abortada** | Solo se revierte la sentencia; la transacción continúa |
| Bloque `EXCEPTION` | Crea una **subtransacción**: deshace los cambios del bloque, con costo | Sin subtransacción; los cambios del bloque **no** se deshacen automáticamente (solo la sentencia fallida) |
| `COMMIT` dentro de un bloque con manejador | No permitido | Permitido |
| Errores propios | `RAISE EXCEPTION ... USING ERRCODE = '...'` | `RAISE_APPLICATION_ERROR(-20000..-20999, ...)`, excepciones declaradas, `PRAGMA EXCEPTION_INIT` |
| Información del error | `GET STACKED DIAGNOSTICS` | `SQLCODE`, `SQLERRM`, `DBMS_UTILITY.FORMAT_ERROR_STACK`, `FORMAT_ERROR_BACKTRACE` |
| Registro persistente aunque se revierta | Sin transacciones autónomas (conexión separada) | `PRAGMA AUTONOMOUS_TRANSACTION` |
| `SELECT INTO` sin filas | Sin error salvo `STRICT` | `NO_DATA_FOUND` |

La diferencia más importante para la migración: en Oracle, capturar un error dentro de un bloque **no** deshace los cambios previos del bloque; en PostgreSQL **sí**. Código migrado que dependa de conservar trabajo parcial dentro de un bloque con manejador cambiará de comportamiento.

---

## 6. Ejemplos ilustrativos

### 6.1. Lanzar errores de negocio con información estructurada

```sql
CREATE FUNCTION ventas.registrar_pedido(p_cliente bigint, p_total numeric)
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
    v_estado  text;
    v_id      bigint;
BEGIN
    SELECT c.estado INTO v_estado
    FROM   ventas.cliente c
    WHERE  c.cliente_id = p_cliente;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Cliente inexistente'
              USING ERRCODE = 'VE001',
                    DETAIL  = format('cliente_id = %s', p_cliente),
                    TABLE   = 'cliente';
    END IF;

    IF v_estado = 'BLOQUEADO' THEN
        RAISE EXCEPTION 'El cliente está bloqueado y no puede realizar pedidos'
              USING ERRCODE = 'VE002',
                    DETAIL  = format('cliente_id = %s', p_cliente),
                    HINT    = 'Contacte con el área de cartera para desbloquearlo';
    END IF;

    INSERT INTO ventas.pedido (cliente_id, total, estado)
    VALUES (p_cliente, p_total, 'NUEVO')
    RETURNING pedido_id INTO v_id;

    RETURN v_id;
END;
$$;
```

La función **no captura** errores: valida, lanza errores de negocio con códigos propios (`VE001`, `VE002`, documentados en el catálogo de errores de la organización) y deja que cualquier error técnico (por ejemplo, una violación de `CHECK` sobre `total`) se propague con su código estándar. La aplicación decide según el código.

### 6.2. Captura de un error concreto con alternativa

```sql
CREATE FUNCTION ventas.obtener_o_crear_etiqueta(p_nombre text)
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
    v_id bigint;
BEGIN
    INSERT INTO ventas.etiqueta (nombre) VALUES (p_nombre)
    ON CONFLICT (nombre) DO NOTHING
    RETURNING etiqueta_id INTO v_id;

    IF v_id IS NULL THEN                 -- ya existía
        SELECT e.etiqueta_id INTO STRICT v_id
        FROM   ventas.etiqueta e
        WHERE  e.nombre = p_nombre;
    END IF;

    RETURN v_id;
END;
$$;
```

Esta versión **no usa** un bloque `EXCEPTION`: `ON CONFLICT DO NOTHING` evita el error de duplicado sin subtransacción. La versión clásica anterior a PostgreSQL 9.5, que capturaba `unique_violation` dentro de un bucle de reintento, era más costosa y más compleja; es un ejemplo de por qué conviene preferir construcciones que **no fallan** al manejo de excepciones para el flujo normal.

### 6.3. Proceso por lotes que aísla los elementos con error

```sql
CREATE PROCEDURE etl.cargar_clientes_staging(p_lote integer DEFAULT 1000)
LANGUAGE plpgsql
AS $$
DECLARE
    r            record;
    v_contador   integer := 0;
    v_estado     text;
    v_mensaje    text;
    v_detalle    text;
    v_restriccion text;
BEGIN
    FOR r IN SELECT * FROM etl.cliente_staging WHERE procesado = false ORDER BY staging_id LOOP
        BEGIN
            INSERT INTO ventas.cliente (documento, nombre, correo, region)
            VALUES (r.documento, r.nombre, r.correo, r.region);

            UPDATE etl.cliente_staging
            SET    procesado = true, error = NULL
            WHERE  staging_id = r.staging_id;
        EXCEPTION
            WHEN integrity_constraint_violation OR data_exception THEN
                GET STACKED DIAGNOSTICS
                    v_estado      = RETURNED_SQLSTATE,
                    v_mensaje     = MESSAGE_TEXT,
                    v_detalle     = PG_EXCEPTION_DETAIL,
                    v_restriccion = CONSTRAINT_NAME;

                UPDATE etl.cliente_staging
                SET    procesado = true,
                       error = format('[%s] %s %s %s', v_estado, v_mensaje,
                                      coalesce(v_detalle, ''), coalesce(v_restriccion, ''))
                WHERE  staging_id = r.staging_id;
        END;

        v_contador := v_contador + 1;
        IF v_contador % p_lote = 0 THEN
            COMMIT;                          -- fuera del bloque con EXCEPTION
        END IF;
    END LOOP;
END;
$$;
```

Qué ilustra:

- Solo se capturan las **clases** de errores esperables en datos de entrada (`23xxx` y `22xxx`). Cualquier otro error (permisos, tabla inexistente, disco lleno) se **propaga** y detiene el proceso.
- Cuando una fila falla, la subtransacción deshace su `INSERT` (y su `UPDATE`), y el manejador marca la fila con el error y sus datos estructurados: el registro **no se pierde**, porque el manejador se ejecuta en la transacción principal, que continúa.
- El `COMMIT` cada `p_lote` filas está **fuera** del bloque protegido ([S7D3](S7D3_PROCEDIMIENTOS.md), sección 6.4).
- El costo: una subtransacción por fila. Para cargas muy grandes con pocos errores esperados, es más eficiente **validar** primero (con consultas por conjuntos que detecten duplicados, valores fuera de rango o referencias inexistentes) y cargar las filas válidas con una sola sentencia.

### 6.4. Enriquecer el error y relanzarlo

```sql
CREATE FUNCTION ventas.aplicar_tarifas(p_lista_id bigint)
RETURNS void
LANGUAGE plpgsql
AS $$
DECLARE
    r record;
BEGIN
    FOR r IN SELECT producto_id, nuevo_precio FROM ventas.tarifa_pendiente WHERE lista_id = p_lista_id LOOP
        UPDATE ventas.producto SET precio = r.nuevo_precio WHERE producto_id = r.producto_id;
    END LOOP;
EXCEPTION
    WHEN check_violation THEN
        RAISE EXCEPTION 'No se pudo aplicar la lista de tarifas %: precio inválido para el producto %',
                        p_lista_id, r.producto_id
              USING ERRCODE = 'VE010',
                    DETAIL  = SQLERRM;
END;
$$;
```

El bloque protegido cubre **todo** el bucle: si un precio viola la restricción `CHECK`, se deshacen todos los cambios de la lista (comportamiento todo o nada, deseado en este caso). El manejador aprovecha que la variable `r` **conserva** su valor tras el error (las variables no se revierten) para indicar qué producto causó el fallo, y lanza un error de negocio con el mensaje original en el detalle.

### 6.5. El antipatrón `WHEN OTHERS THEN NULL`

```sql
-- NO hacer esto
CREATE FUNCTION sincronizar_inventario() RETURNS void LANGUAGE plpgsql AS $$
BEGIN
    UPDATE inventario i SET stock = s.stock FROM inventario_externo s WHERE s.producto_id = i.producto_id;
    DELETE FROM inventario_externo;
EXCEPTION WHEN OTHERS THEN
    NULL;      -- "para que no falle el proceso nocturno"
END; $$;
```

Si `inventario_externo` no existe, si cambia una columna, si falta un permiso o si hay un error de datos, la función termina "con éxito", no actualiza nada y nadie se entera. Los problemas aparecen días después como datos desactualizados. Si el proceso no debe detenerse, al menos hay que **registrar** el error (con `RAISE WARNING` o `RAISE LOG`, que llegan al log del servidor) y devolver un indicador de fallo.

### 6.6. Registro de errores en el log del servidor

```sql
EXCEPTION WHEN OTHERS THEN
    GET STACKED DIAGNOSTICS v_contexto = PG_EXCEPTION_CONTEXT;
    RAISE LOG 'proceso_cierre: error % (%) en %', SQLSTATE, SQLERRM, v_contexto;
    RAISE;                                    -- relanzar: el proceso falla y la transacción se revierte
```

`RAISE LOG` escribe en el log del servidor **inmediatamente** (el log no es transaccional), por lo que el registro sobrevive a la reversión. Con `log_destination = 'jsonlog'` o `'csvlog'` y un `log_line_prefix` adecuado, estos mensajes pueden procesarse automáticamente por las herramientas de monitoreo.

### 6.7. Configuración del log para diagnosticar errores

```ini
# postgresql.conf
log_destination = 'jsonlog'               # PostgreSQL 15+; o 'csvlog'
logging_collector = on
log_min_messages = warning
log_min_error_statement = error           # registrar la sentencia que falla
log_error_verbosity = default             # 'verbose' temporalmente para diagnóstico
log_line_prefix = '%m [%p] %q%u@%d app=%a sqlstate=%e '
lc_messages = 'C'                          # mensajes en inglés, estables para herramientas
```

Con esta configuración, cada error queda en el log con su fecha, proceso, usuario, base, aplicación, código `SQLSTATE`, mensaje, detalle, contexto y la sentencia que lo provocó.

### 6.8. Reintento de transacciones en la aplicación

```python
# Python con psycopg 3: reintentar la transacción completa ante fallos de serialización y deadlocks
import time
import psycopg
from psycopg import errors

REINTENTABLES = (errors.SerializationFailure, errors.DeadlockDetected)

def transferir(conn, origen, destino, monto, intentos=5):
    for intento in range(1, intentos + 1):
        try:
            with conn.transaction():
                conn.execute("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")
                conn.execute("SELECT transferir(%s, %s, %s)", (origen, destino, monto))
            return
        except REINTENTABLES:
            if intento == intentos:
                raise
            time.sleep(0.05 * 2 ** intento)     # espera creciente entre intentos
```

El reintento se hace **fuera** de la base de datos, repitiendo la transacción completa con una instantánea nueva. Los errores de datos o de integridad no se reintentan: se propagan para que se corrijan.

---

## 7. Enfoque profesional DBA

- **Definir con desarrollo las convenciones de errores:** catálogo de códigos `SQLSTATE` propios, formato de mensajes, uso de `DETAIL` y `HINT`, nombres de restricciones legibles, y qué errores se reintentan en la aplicación (solo `40001`, `40P01` y, según el caso, `55P03`).
- **Revisar el código en busca de antipatrones:** `WHEN OTHERS THEN NULL`, captura de errores de serialización dentro de funciones, registro en tablas seguido de `RAISE`, decisiones basadas en el texto de `SQLERRM`, bloques `EXCEPTION` innecesarios.
- **Vigilar el uso de subtransacciones:** bloques `EXCEPTION` en bucles grandes o en funciones llamadas por fila, controladores con savepoints automáticos; detectar el desbordamiento de la caché de subtransacciones (esperas `SubtransSLRU`/`SubtransBuffer` en `pg_stat_activity`, especialmente en réplicas) y, en PostgreSQL 17+, ajustar `subtransaction_buffers` si es necesario.
- **Configurar el registro de errores** del servidor para que todo error sea diagnosticable: `log_min_error_statement`, `log_line_prefix` con `%e`, formato estructurado (`jsonlog`/`csvlog`), idioma estable, y su integración con la plataforma de monitoreo y alertas.
- **Monitorear indicadores de error:** `xact_rollback`, `deadlocks` y `conflicts` en `pg_stat_database`, frecuencia de errores por código en el log, errores de recursos (`53xxx`) y errores internos o de corrupción (`XX`), que deben escalarse inmediatamente.
- **Diseñar procesos por lotes tolerantes a errores** con el equilibrio adecuado entre aislar elementos (subtransacciones) y validar por conjuntos, registrando los rechazos de forma persistente.
- **Planificar migraciones desde Oracle** teniendo en cuenta la diferencia en el estado de la transacción tras un error, la reversión automática de los bloques con manejador, la ausencia de transacciones autónomas y la imposibilidad de `COMMIT` dentro de bloques protegidos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Error en una transacción sin manejador | Transacción abortada; `25P02` en las sentencias siguientes | `ROLLBACK`, savepoints o bloques `EXCEPTION` según el caso |
| `WHEN OTHERS THEN NULL` | Errores silenciados, datos incompletos | Capturar condiciones concretas; registrar y relanzar |
| Bloque `EXCEPTION` dentro de un bucle grande | Una subtransacción por iteración; posible desbordamiento de la caché de subtransacciones | Validar por conjuntos; bloques por lote; `ON CONFLICT` |
| Más de 64 subtransacciones con escritura en una transacción | Contención en `pg_subtrans`, degradación en primario y réplicas | Reducir subtransacciones; `subtransaction_buffers` (17+) |
| Controladores con savepoint por sentencia (`autosave`, `ON_ERROR_ROLLBACK`) | Subtransacciones masivas en procesos grandes | Desactivar en procesos por lotes |
| Esperar conservar cambios del bloque tras capturar un error | El bloque se revierte completo | Diseñar la granularidad del bloque |
| `COMMIT` dentro de un bloque con manejador | Error | `COMMIT` fuera del bloque protegido |
| Registrar en una tabla y relanzar | El registro se revierte | `RAISE LOG`, conexión separada o registro en la aplicación |
| Capturar `40001` / `40P01` dentro de funciones | Reintento inútil con la misma instantánea | Reintentar la transacción completa en la aplicación |
| Capturar `query_canceled` | `statement_timeout` y cancelaciones dejan de funcionar | No capturarlo (`OTHERS` no lo incluye) |
| Decidir según el texto de `SQLERRM` | Falla al cambiar la versión o el idioma | Usar `SQLSTATE` y `CONSTRAINT_NAME` |
| Restricciones sin nombre | Errores difíciles de mapear a mensajes de negocio | Nombres explícitos ([S4D4](S4D4_RESTRICCIONES.md)) |
| Códigos propios que coinciden con clases del sistema | Confusión entre errores de negocio y del motor | Clase propia documentada; evitar códigos terminados en `000` |
| `ASSERT` usado para validar entradas | Puede desactivarse (`plpgsql.check_asserts`) | `RAISE EXCEPTION` |
| Log sin `SQLSTATE` ni sentencia | Diagnóstico imposible | `log_line_prefix` con `%e`, `log_min_error_statement = error` |
| Errores `XX001` (`data_corrupted`) u otros internos | Posible corrupción | Escalar, verificar integridad física ([S4D2](S4D2_INTEGRIDAD.md)) |

---

## 9. Resumen conceptual

- Los mensajes del servidor tienen **niveles**: hasta `WARNING` la ejecución continúa; **`ERROR`** aborta la sentencia y deja la **transacción abortada**; `FATAL` termina la sesión; `PANIC` reinicia el servidor.
- Cada error tiene un código **`SQLSTATE`** de cinco caracteres (clase + condición) y un **nombre de condición**; es el identificador estable del error, frente al mensaje, que cambia con la versión y el idioma.
- Un error incluye **mensaje, detalle, sugerencia, contexto** (pila de llamadas) y los **objetos relacionados** (tabla, columna, restricción).
- **`RAISE`** emite mensajes o lanza errores, con `USING ERRCODE`, `DETAIL`, `HINT` y otros campos; los errores de negocio deben usar **códigos propios** documentados.
- El bloque **`EXCEPTION`** captura errores por nombre de condición, clase, `SQLSTATE` u `OTHERS` (que excluye `query_canceled` y `assert_failure`); **`GET STACKED DIAGNOSTICS`** obtiene todos los campos del error; **`RAISE;`** lo relanza.
- Internamente, cada bloque con `EXCEPTION` es una **subtransacción**: al capturar un error se **deshacen todos los cambios** del bloque, las variables locales conservan su valor, la transacción principal continúa, y no se puede hacer `COMMIT` dentro del bloque.
- Las subtransacciones tienen **costo**, que se paga al entrar en el bloque aunque no haya error; muchas subtransacciones con escritura en una transacción **desbordan** su caché y degradan el rendimiento de todo el sistema.
- Los errores de **serialización** y **deadlock** se manejan en la **aplicación**, repitiendo la transacción completa; `query_canceled` no debe capturarse.
- Registrar errores en una tabla y relanzarlos **no funciona** (el registro se revierte): se usa el log del servidor, una conexión separada o la aplicación.
- Los antipatrones más dañinos son silenciar errores (`WHEN OTHERS THEN NULL`) y usar excepciones para el flujo normal; los patrones correctos son propagar, capturar errores concretos, traducir y enriquecer, y aislar elementos en procesos por lotes.
- El DBA define las convenciones de errores, revisa el código, vigila las subtransacciones y configura el registro (`log_min_error_statement`, `log_line_prefix` con `%e`, formato estructurado) para que todo error sea diagnosticable.

---

## Referencias y documentación oficial

- [PostgreSQL — PL/pgSQL: Errors and Messages (`RAISE`, `ASSERT`)](https://www.postgresql.org/docs/current/plpgsql-errors-and-messages.html)
- [PostgreSQL — PL/pgSQL: Trapping Errors (`EXCEPTION`, `GET STACKED DIAGNOSTICS`)](https://www.postgresql.org/docs/current/plpgsql-control-structures.html#PLPGSQL-ERROR-TRAPPING)
- [PostgreSQL — Appendix A. PostgreSQL Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [PostgreSQL — Error Reporting and Logging (`log_min_messages`, `log_min_error_statement`, `log_error_verbosity`, `log_line_prefix`, `jsonlog`)](https://www.postgresql.org/docs/current/runtime-config-logging.html)
- [PostgreSQL — Error Message Style Guide](https://www.postgresql.org/docs/current/error-style-guide.html)
- [PostgreSQL — Subtransactions](https://www.postgresql.org/docs/current/subxacts.html)
- [PostgreSQL — SAVEPOINT](https://www.postgresql.org/docs/current/sql-savepoint.html)
- [PostgreSQL — PL/pgSQL: Transaction Management (restricciones con bloques `EXCEPTION`)](https://www.postgresql.org/docs/current/plpgsql-transactions.html)
- [PostgreSQL — Resource Consumption (`subtransaction_buffers`, PostgreSQL 17+)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Wait Events (`SubtransSLRU`, `SubtransBuffer`)](https://www.postgresql.org/docs/current/monitoring-stats.html#WAIT-EVENT-TABLE)
- [PostgreSQL — Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html)
- [PostgreSQL — libpq: Error fields (`PG_DIAG_*`)](https://www.postgresql.org/docs/current/libpq-exec.html#LIBPQ-PQRESULTERRORFIELD)
- [PostgreSQL — Porting from Oracle PL/SQL](https://www.postgresql.org/docs/current/plpgsql-porting.html)
- [psycopg 3 — Errors (`sqlstate`, `diag`)](https://www.psycopg.org/psycopg3/docs/api/errors.html)

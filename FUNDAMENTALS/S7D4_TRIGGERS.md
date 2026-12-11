# Triggers en PostgreSQL

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian los **triggers** (disparadores) de PostgreSQL sobre tablas y vistas: su modelo de dos objetos (función de trigger + trigger), momento (`BEFORE`, `AFTER`, `INSTEAD OF`), nivel (por fila o por sentencia), eventos, condiciones `WHEN`, **tablas de transición**, triggers de restricción diferibles, el **orden de ejecución** y su relación con las restricciones, la cola de eventos `AFTER`, la visibilidad de los datos, el comportamiento con tablas particionadas, `MERGE`, `INSERT ... ON CONFLICT`, `COPY`, `TRUNCATE` y replicación lógica, y su gestión operativa. Los **triggers de eventos** (DDL) se mencionaron en [S4D3](S4D3_DDL_DML.md), sección 5.3, y los triggers `INSTEAD OF` sobre vistas en [S6D4](S6D4_VISTAS.md), sección 6.4. El lenguaje PL/pgSQL se estudió en [S7D2](S7D2_PLPGSQL.md); el manejo de errores dentro de los triggers se completa en [S7D5](S7D5_MANEJO_EXCEPCIONES.md). Los triggers de Oracle se estudian en la Semana 8. Versión de referencia: **PostgreSQL 17**, con notas sobre la 18.

---

## 1. Introducción

Un **trigger** (disparador) es una especificación que indica que la base de datos debe **ejecutar automáticamente** una función cuando ocurre un determinado **evento** sobre una tabla o vista: una inserción, una actualización, un borrado o un vaciado (`TRUNCATE`).

La característica esencial de un trigger es que **nadie lo llama explícitamente**: se ejecuta como efecto de una operación de datos, cualquiera que sea su origen (la aplicación, un script, un proceso ETL, una consola de administración). Por eso es un mecanismo potente para garantizar que cierta lógica se aplique **siempre**, y también un mecanismo peligroso: la lógica queda **oculta** para quien escribe la sentencia original.

Usos habituales:

| Uso | Ejemplo |
| --- | --- |
| **Auditoría** | Registrar quién modificó qué fila, cuándo y con qué valores anteriores |
| **Historial de versiones** | Guardar cada versión de una fila en una tabla histórica |
| **Mantenimiento de columnas** | Actualizar `fecha_modificacion` en cada `UPDATE` |
| **Validaciones complejas** | Reglas que involucran otras filas u otras tablas, imposibles con `CHECK` ([S4D4](S4D4_RESTRICCIONES.md)) |
| **Datos derivados** | Mantener totales, contadores o tablas de resumen sincronizados |
| **Integración** | Notificar cambios a otros procesos (`pg_notify`), encolar eventos |
| **Vistas actualizables** | Traducir escrituras sobre vistas complejas (`INSTEAD OF`) |
| **Integridad referencial** | El propio PostgreSQL implementa las claves foráneas con triggers internos ([S4D2](S4D2_INTEGRIDAD.md), sección 4.2) |

Para un DBA, los triggers son importantes porque:

- Afectan al **rendimiento** de todas las operaciones sobre la tabla: un trigger por fila mal diseñado puede multiplicar el costo de un `UPDATE` masivo.
- Cambian el **comportamiento** de operaciones administrativas: cargas masivas, `TRUNCATE`, replicación lógica, restauraciones, migraciones.
- Pueden **desactivarse**, a veces de forma accidental o global, y con ello desactivar también la integridad referencial.
- Concentran lógica de negocio **poco visible**, que hay que inventariar, documentar y revisar.

---

## 2. Fundamentos y conceptos

### 2.1. Dos objetos: la función de trigger y el trigger

En PostgreSQL, un trigger se compone de **dos objetos separados**:

1. Una **función de trigger**: una función sin argumentos declarados que devuelve el tipo especial **`trigger`** (o `event_trigger` para triggers de eventos). Contiene la lógica.
2. El **trigger** propiamente dicho (`CREATE TRIGGER`): asocia la función a una tabla o vista, e indica **cuándo** y **para qué eventos** se ejecuta.

```sql
CREATE FUNCTION fn_marcar_modificacion() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.fecha_modificacion := now();
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_cliente_modificacion
BEFORE UPDATE ON cliente
FOR EACH ROW
EXECUTE FUNCTION fn_marcar_modificacion();
```

La separación permite **reutilizar** la misma función en muchas tablas (en el ejemplo, cualquier tabla con una columna `fecha_modificacion`). Es una diferencia con Oracle, donde el cuerpo del trigger se escribe directamente en `CREATE TRIGGER`.

Las funciones de trigger pueden escribirse en PL/pgSQL, en otros lenguajes procedurales o en C; **no** en lenguaje SQL.

### 2.2. Sintaxis de `CREATE TRIGGER`

```sql
CREATE [OR REPLACE] [CONSTRAINT] TRIGGER nombre
{ BEFORE | AFTER | INSTEAD OF } { evento [OR ...] }
ON tabla
[ FROM tabla_referenciada ]
[ NOT DEFERRABLE | [ DEFERRABLE ] [ INITIALLY IMMEDIATE | INITIALLY DEFERRED ] ]
[ REFERENCING { { OLD | NEW } TABLE [ AS ] nombre_transicion } [ ... ] ]
[ FOR [ EACH ] { ROW | STATEMENT } ]
[ WHEN ( condicion ) ]
EXECUTE { FUNCTION | PROCEDURE } funcion ( argumentos );

-- evento:  INSERT | UPDATE [ OF columna [, ...] ] | DELETE | TRUNCATE
```

| Elemento | Opciones |
| --- | --- |
| **Momento** | `BEFORE` (antes de la operación), `AFTER` (después), `INSTEAD OF` (en lugar de; solo vistas y por fila) |
| **Evento** | `INSERT`, `UPDATE` (opcionalmente `OF` columnas concretas), `DELETE`, `TRUNCATE`; varios con `OR` |
| **Nivel** | `FOR EACH ROW` (una vez por fila afectada) o `FOR EACH STATEMENT` (una vez por sentencia; valor por defecto) |
| **`WHEN`** | Condición evaluada **antes** de llamar a la función; si es falsa, la función no se ejecuta |
| **`REFERENCING`** | Tablas de transición con todas las filas antiguas y nuevas de la sentencia (solo `AFTER`) |
| **Argumentos** | Constantes de texto que la función recibe en `TG_ARGV` |
| `OR REPLACE` | Reemplaza un trigger existente (PostgreSQL 14+) |
| `CONSTRAINT` | Trigger de restricción, que puede ser diferible (sección 3.4) |

`EXECUTE PROCEDURE` es la sintaxis histórica, equivalente a `EXECUTE FUNCTION` (11+): la función sigue siendo una función, no un procedimiento.

### 2.3. Combinaciones de momento y nivel

| | Por fila (`FOR EACH ROW`) | Por sentencia (`FOR EACH STATEMENT`) |
| --- | --- | --- |
| **`BEFORE`** | Puede **modificar** la fila (`NEW`) o **descartarla** (devolver NULL). Uso: normalizar datos, completar columnas, validar | Se ejecuta una vez antes de la sentencia, aunque no afecte a ninguna fila. Uso: validaciones globales, comprobaciones de permisos |
| **`AFTER`** | Ve la fila definitiva. Uso: auditoría, sincronizar otras tablas, validaciones que dependen del resultado | Una vez al final de la sentencia; con tablas de transición, ve **todas** las filas afectadas. Uso: auditoría masiva, recálculos |
| **`INSTEAD OF`** | Solo en **vistas**: sustituye la operación ([S6D4](S6D4_VISTAS.md)) | No admitido: `INSTEAD OF` solo existe por fila |

Matices:

- Los triggers **`TRUNCATE`** solo pueden ser **por sentencia**.
- Los triggers `INSTEAD OF` solo pueden ser **por fila** y solo sobre **vistas**; no admiten `WHEN`.
- Sobre **vistas**, se permiten triggers `BEFORE`/`AFTER` **por sentencia** (no por fila).

### 2.4. Variables disponibles en la función de trigger (PL/pgSQL)

| Variable | Contenido |
| --- | --- |
| **`NEW`** | La fila nueva (`INSERT`, `UPDATE`) en triggers por fila; NULL en `DELETE` y en triggers por sentencia |
| **`OLD`** | La fila anterior (`UPDATE`, `DELETE`) en triggers por fila; NULL en `INSERT` y en triggers por sentencia |
| **`TG_OP`** | Operación: `'INSERT'`, `'UPDATE'`, `'DELETE'` o `'TRUNCATE'` |
| `TG_WHEN` | `'BEFORE'`, `'AFTER'` o `'INSTEAD OF'` |
| `TG_LEVEL` | `'ROW'` o `'STATEMENT'` |
| `TG_NAME` | Nombre del trigger |
| `TG_TABLE_NAME`, `TG_TABLE_SCHEMA`, `TG_RELID` | Tabla que disparó el trigger |
| `TG_NARGS`, `TG_ARGV[]` | Argumentos indicados en `CREATE TRIGGER` |

Una misma función puede servir para varios eventos y tablas consultando `TG_OP` y `TG_TABLE_NAME`.

### 2.5. Valor de retorno de la función de trigger

El valor que devuelve la función tiene significado **solo** en algunos tipos de trigger:

| Tipo de trigger | Devolver la fila (`NEW` / `OLD`) | Devolver `NULL` |
| --- | --- | --- |
| `BEFORE INSERT/UPDATE` por fila | La operación continúa **con esa fila** (que puede haberse modificado) | La operación **se omite para esa fila**, sin error; los triggers siguientes no se ejecutan |
| `BEFORE DELETE` por fila | Devolver `OLD` (o cualquier valor no nulo): el borrado continúa | El borrado **se omite** para esa fila |
| `INSTEAD OF` por fila | Indica que la fila se "procesó" (cuenta para `ROW_COUNT` y `RETURNING`) | Indica que no se procesó |
| `AFTER` por fila | **Ignorado** | Ignorado |
| Cualquier trigger por sentencia | Ignorado | Ignorado (por convención, se devuelve NULL) |

Un error frecuente: una función `BEFORE UPDATE` que olvida `RETURN NEW` y termina con `RETURN NULL` (o sin `RETURN`, lo que produce un error) hace que los `UPDATE` **no modifiquen nada** y no informen de error: simplemente afectan a 0 filas.

Para abortar la operación con un error, la función ejecuta `RAISE EXCEPTION`; toda la sentencia (y sus efectos) se revierte ([S7D5](S7D5_MANEJO_EXCEPCIONES.md)).

### 2.6. Condición `WHEN`

```sql
CREATE TRIGGER trg_precio_historial
AFTER UPDATE OF precio ON producto
FOR EACH ROW
WHEN (OLD.precio IS DISTINCT FROM NEW.precio)
EXECUTE FUNCTION fn_registrar_cambio_precio();
```

- `UPDATE OF precio` limita el trigger a las sentencias `UPDATE` que **mencionan** la columna `precio` en su `SET` (aunque no cambien su valor).
- `WHEN (OLD.precio IS DISTINCT FROM NEW.precio)` limita la ejecución a las filas donde el valor **realmente cambia**.
- La condición `WHEN` se evalúa **sin llamar a la función**: es mucho más barata que filtrar dentro de la función. En triggers `AFTER` por fila, además, las filas que no cumplen la condición **no se encolan** (sección 4.2).

---

## 3. Arquitectura y componentes

### 3.1. El catálogo `pg_trigger`

Cada trigger es una fila de **`pg_trigger`**:

| Columna | Contenido |
| --- | --- |
| `tgrelid` | Tabla a la que pertenece |
| `tgname` | Nombre |
| `tgfoid` | Función que ejecuta |
| `tgtype` | Máscara de bits con momento, nivel y eventos |
| `tgenabled` | Estado de activación: `O` (origen y local, por defecto), `D` (desactivado), `R` (solo en modo réplica), `A` (siempre) |
| `tgisinternal` | `true` para triggers creados por el sistema (claves foráneas, restricciones diferibles) |
| `tgconstraint` | Restricción asociada (para triggers de restricción) |
| `tgdeferrable`, `tginitdeferred` | Si es diferible y su estado inicial |
| `tgattr` | Columnas de `UPDATE OF` |
| `tgqual` | Condición `WHEN` |
| `tgoldtable`, `tgnewtable` | Nombres de las tablas de transición |

`pg_get_triggerdef(oid)` reconstruye el `CREATE TRIGGER`. En `psql`, `\d tabla` muestra los triggers de una tabla (los internos no se listan). La vista `information_schema.triggers` ofrece la información en formato estándar.

### 3.2. Tablas de transición

Desde PostgreSQL 10, los triggers **`AFTER`** pueden declarar **tablas de transición** con todas las filas afectadas por la sentencia:

```sql
CREATE TRIGGER trg_auditar_pedidos
AFTER UPDATE ON pedido
REFERENCING OLD TABLE AS filas_antes NEW TABLE AS filas_despues
FOR EACH STATEMENT
EXECUTE FUNCTION fn_auditar_pedidos();
```

Dentro de la función, `filas_antes` y `filas_despues` se consultan como tablas normales (de solo lectura). Esto permite procesar **todas las filas de una sentencia con una sola consulta**, en lugar de ejecutar la función una vez por fila: es el equivalente, para los triggers, de pasar de "fila a fila" a "por conjuntos" ([S7D2](S7D2_PLPGSQL.md), sección 4.2).

Restricciones:

- Solo en triggers `AFTER` (por sentencia o por fila; el uso habitual es por sentencia).
- No se pueden combinar con `UPDATE OF columnas` ni definirse en triggers que respondan a varios eventos (en un trigger con tablas de transición, hay que crear uno por evento).
- No están disponibles en triggers de restricción ni en vistas.
- Las filas se almacenan en un tuplestore (memoria hasta `work_mem`, luego disco).

### 3.3. Triggers internos del sistema

PostgreSQL crea **triggers internos** (`tgisinternal = true`) para implementar:

- **Claves foráneas:** en la tabla hija, triggers `AFTER INSERT/UPDATE` que comprueban la existencia del padre; en la tabla padre, triggers `AFTER UPDATE/DELETE` que aplican la acción referencial (`RI_FKey_*`).
- **Restricciones únicas y de exclusión diferibles:** triggers que vuelven a comprobar la unicidad al final de la sentencia o al `COMMIT`.

No aparecen en `\d`, pero sí en `pg_trigger`. Su existencia explica por qué **desactivar todos los triggers** de una tabla (`DISABLE TRIGGER ALL`) desactiva también la integridad referencial (sección 5.4).

### 3.4. Triggers de restricción

Un **trigger de restricción** (`CREATE CONSTRAINT TRIGGER`) es un trigger `AFTER ... FOR EACH ROW` que puede ser **diferible**: su ejecución puede posponerse al `COMMIT` con `SET CONSTRAINTS` ([S4D4](S4D4_RESTRICCIONES.md), sección 4.4).

```sql
CREATE CONSTRAINT TRIGGER trg_factura_cuadrada
AFTER INSERT OR UPDATE OR DELETE ON linea_factura
DEFERRABLE INITIALLY DEFERRED
FOR EACH ROW
EXECUTE FUNCTION fn_validar_factura_cuadrada();
```

Uso típico: reglas que solo pueden comprobarse cuando la transacción ha terminado de hacer **todos** sus cambios (por ejemplo, "el total de la cabecera de una factura coincide con la suma de sus líneas": durante la transacción, mientras se insertan las líneas, la regla no se cumple). Se registran en `pg_constraint` con `contype = 't'`, además de en `pg_trigger`.

### 3.5. Triggers de eventos

Los **triggers de eventos** (`CREATE EVENT TRIGGER`) no se asocian a tablas sino a eventos **DDL** de la base de datos (`ddl_command_start`, `ddl_command_end`, `sql_drop`, `table_rewrite`, y `login` desde PostgreSQL 17). Se usan para auditar o impedir cambios de esquema ([S4D3](S4D3_DDL_DML.md), sección 5.3). Solo los superusuarios pueden crearlos, y un trigger de evento defectuoso puede **bloquear todo el DDL** de la base (o, con el evento `login`, impedir las conexiones), por lo que existe el parámetro `event_triggers` (17+) para desactivarlos en una sesión de emergencia.

---

## 4. Funcionamiento interno

### 4.1. Orden de ejecución durante una sentencia

Para una sentencia `UPDATE` sobre una tabla con todo tipo de triggers y restricciones, el orden es:

1. Triggers **`BEFORE ... FOR EACH STATEMENT`**.
2. Para **cada fila** afectada:
   1. Triggers **`BEFORE ... FOR EACH ROW`** (pueden modificar o descartar la fila).
   2. Comprobación de restricciones **`NOT NULL`** y **`CHECK`** sobre la fila resultante.
   3. Escritura de la fila e inserción en los **índices** (comprobación de unicidad no diferida).
   4. Si existen triggers `AFTER ... FOR EACH ROW` (incluidos los internos de claves foráneas), se **encola** un evento.
3. Al terminar de procesar todas las filas, se **disparan los eventos encolados**: triggers **`AFTER ... FOR EACH ROW`**, incluidas las comprobaciones de claves foráneas, en el orden en que se generaron.
4. Triggers **`AFTER ... FOR EACH STATEMENT`**.
5. Los triggers de restricción **diferidos** y las restricciones diferidas se ejecutan al **`COMMIT`**.

Dentro de un mismo grupo (mismo momento, nivel y evento), los triggers se ejecutan en **orden alfabético de su nombre**. Esta es la única forma de controlar el orden entre varios triggers de la misma tabla, por lo que algunas organizaciones usan prefijos numéricos en los nombres (`trg_10_normalizar`, `trg_20_validar`).

Consecuencias del orden:

- Un trigger `BEFORE` que modifica `NEW` lo hace **antes** de que se comprueben `NOT NULL` y `CHECK`: puede completar valores obligatorios, pero también puede introducir valores inválidos que las restricciones rechazarán.
- Las validaciones en un trigger `BEFORE` por fila no ven el resultado completo de la sentencia; las de un trigger `AFTER` (por fila o por sentencia) sí.

### 4.2. La cola de eventos `AFTER`

Los triggers `AFTER` por fila no se ejecutan inmediatamente: cada fila afectada genera un **evento** que se guarda en la **cola de triggers diferidos** (*after-trigger event queue*), y los eventos se procesan al final de la sentencia (o al `COMMIT`, si son diferidos).

Implicaciones para el DBA:

- La cola se guarda en **memoria del proceso servidor**. Un `UPDATE` de 50 millones de filas sobre una tabla con un trigger `AFTER` por fila (o con una clave foránea, que usa triggers internos `AFTER`) encola 50 millones de eventos antes de ejecutar el primero. El consumo de memoria puede ser de **gigabytes** y, en casos extremos, agotar la memoria del servidor. Por eso las operaciones masivas sobre tablas con triggers `AFTER` (o con claves foráneas) deben hacerse **por lotes**.
- Como los triggers se ejecutan al final, una sentencia masiva que falla en el último evento de la cola revierte **todo** el trabajo de la sentencia.
- La condición `WHEN` y la lista de columnas de `UPDATE OF` se evalúan **antes de encolar**: las filas que no cumplen no ocupan la cola. Es otra razón para preferir `WHEN` frente a filtrar dentro de la función.
- Las **tablas de transición** con un trigger por sentencia evitan la cola por fila: las filas se guardan en un tuplestore (que se desborda a disco) y la función se ejecuta una sola vez.

### 4.3. Visibilidad de los datos desde la función de trigger

Las sentencias SQL ejecutadas **dentro** de una función de trigger ven los datos así:

| Tipo de trigger | Qué ve la función al consultar la tabla |
| --- | --- |
| `BEFORE` por sentencia | Ningún cambio de la sentencia actual |
| `BEFORE` por fila | Los cambios hechos por la sentencia en las **filas anteriores** ya procesadas (si la función es `VOLATILE`), pero **no** la fila actual (que aún no se ha escrito) |
| `AFTER` por fila | **Todos** los cambios de la sentencia (porque se ejecuta al final), incluida la fila actual |
| `AFTER` por sentencia | Todos los cambios de la sentencia |

El caso `BEFORE` por fila hace que el resultado de una validación que consulta la propia tabla **dependa del orden** en que se procesan las filas, que no está garantizado. Las validaciones que consultan la tabla modificada deben hacerse en triggers **`AFTER`**.

PostgreSQL **no** tiene el error de "tabla mutante" de Oracle (`ORA-04091`, Semana 8): permite consultar y modificar la tabla dentro de su propio trigger, con las reglas de visibilidad descritas. La contrapartida es que la responsabilidad de que el resultado sea coherente recae en quien escribe el trigger.

### 4.4. Triggers en cascada y recursión

Un trigger puede ejecutar sentencias que disparan **otros triggers** (o el mismo, si modifica la misma tabla):

- PostgreSQL **no limita** la profundidad de forma explícita (el límite práctico es el de la pila, `max_stack_depth`). Un trigger que actualiza la misma tabla sin una condición de parada provoca una recursión hasta el error `stack depth limit exceeded`.
- La función **`pg_trigger_depth()`** devuelve el nivel de anidamiento actual (0 fuera de triggers). Se usa para evitar recursiones (`WHEN (pg_trigger_depth() < 1)`) o para distinguir cambios hechos por la aplicación de los hechos por otros triggers.
- Las cadenas de triggers (A actualiza B, cuyo trigger actualiza C...) son difíciles de entender y diagnosticar. Es una de las fuentes clásicas de lentitud inexplicable en escrituras.

### 4.5. Comportamiento con otras operaciones

| Operación | Triggers que dispara |
| --- | --- |
| **`COPY FROM`** | Los triggers de `INSERT` (por fila y por sentencia), como un `INSERT` |
| **`INSERT ... ON CONFLICT DO UPDATE`** | `BEFORE INSERT` por fila para cada fila propuesta; si hay conflicto, `BEFORE UPDATE` y `AFTER UPDATE` por fila; triggers por sentencia de **`INSERT` y de `UPDATE`** |
| **`INSERT ... ON CONFLICT DO NOTHING`** | `BEFORE INSERT` por fila (aunque luego la fila se descarte por conflicto) |
| **`MERGE`** | Los triggers de cada acción ejecutada (`INSERT`, `UPDATE`, `DELETE`); los triggers por sentencia de **todas** las acciones especificadas en el `MERGE`, aunque no se ejecuten |
| **`TRUNCATE`** | Solo los triggers **`TRUNCATE`** (por sentencia); **no** los de `DELETE` |
| **`UPDATE`** que cambia la clave de partición y mueve la fila a otra partición | `BEFORE UPDATE` en la partición de origen, y luego **`DELETE`** en la de origen e **`INSERT`** en la de destino (con sus triggers) |
| **Acciones referenciales en cascada** (`ON DELETE CASCADE`) | Los triggers de las tablas hijas afectadas, como si se ejecutara un `DELETE` sobre ellas |
| Restauración con `pg_restore` / carga de `pg_dump` | Los triggers de las tablas se disparan durante la carga de datos, salvo la opción `--disable-triggers` (solo para volcados de datos) |

El caso de `TRUNCATE` merece atención: una auditoría basada solo en triggers `DELETE` **no registra** los vaciados de tabla. Si la auditoría es obligatoria, hay que añadir triggers `TRUNCATE` o restringir el privilegio `TRUNCATE`.

### 4.6. Triggers en tablas particionadas

- Un trigger **por fila** definido en una **tabla particionada** se crea automáticamente en **todas sus particiones**, incluidas las que se añadan después (PostgreSQL 11+; los `BEFORE` por fila, desde la 13). Los triggers clonados no pueden eliminarse individualmente de una partición.
- Un trigger `BEFORE` por fila en una tabla particionada **no puede** cambiar la partición a la que va la fila (modificar la clave de partición en `NEW` produce un error).
- Los triggers **por sentencia** se disparan en la tabla a la que se dirige la sentencia (la particionada o la partición, según la sentencia).
- Antes de la versión 10, el particionamiento se implementaba con **herencia y triggers** que redirigían las inserciones a las tablas hijas. Ese esquema heredado, todavía presente en algunos sistemas, tiene un costo alto y se sustituye por el particionamiento declarativo.

### 4.7. Triggers y replicación lógica

En el **suscriptor** de una replicación lógica, los cambios replicados se aplican con `session_replication_role = replica`. Según el estado de activación del trigger (`tgenabled`):

| Estado | Comando | Se dispara en sesiones normales | Se dispara en la aplicación de cambios replicados |
| --- | --- | --- | --- |
| `O` (por defecto) | `ENABLE TRIGGER` | Sí | **No** |
| `R` | `ENABLE REPLICA TRIGGER` | No | **Sí** |
| `A` | `ENABLE ALWAYS TRIGGER` | Sí | Sí |
| `D` | `DISABLE TRIGGER` | No | No |

Por defecto, los triggers del suscriptor **no** se ejecutan con los cambios replicados (ni los de usuario ni los internos de claves foráneas). Si se necesita, por ejemplo, auditoría también en el suscriptor, el trigger debe configurarse como `ENABLE ALWAYS` o `ENABLE REPLICA`. En la replicación **física** (streaming), la réplica es de solo lectura y aplica el WAL directamente: ningún trigger se ejecuta allí.

---

## 5. Conceptos técnicos importantes

### 5.1. Costo de los triggers

| Elemento | Costo |
| --- | --- |
| Trigger por fila | Una llamada a la función **por fila**: con PL/pgSQL, el intérprete se invoca millones de veces en operaciones masivas |
| Sentencias SQL dentro de la función | Se ejecutan **por fila**: un `INSERT` de auditoría por cada fila modificada |
| Cola de eventos `AFTER` | Memoria proporcional al número de filas afectadas |
| Trigger que actualiza otra fila "resumen" | **Contención**: todas las transacciones que modifican filas relacionadas compiten por bloquear la misma fila resumen |
| Cadenas de triggers | El costo se acumula en cada nivel |

Medidas para reducirlo:

- Condiciones **`WHEN`** y `UPDATE OF` para no ejecutar la función cuando no hace falta.
- **Tablas de transición** con triggers por sentencia para procesar las filas por conjuntos.
- **Columnas generadas** (`GENERATED ALWAYS AS ... STORED`, o virtuales en PostgreSQL 18) en lugar de triggers para valores calculados a partir de la propia fila.
- **Valores por defecto** (`DEFAULT now()`) en lugar de triggers `BEFORE INSERT` que solo asignan una fecha.

### 5.2. El problema de los contadores y totales desnormalizados

Un patrón tentador es mantener con triggers un **contador** o **total** en otra tabla (por ejemplo, `cliente.numero_pedidos` actualizado por un trigger en `pedido`):

- Cada `INSERT` en `pedido` hace un `UPDATE` sobre la fila del cliente. Dos transacciones que insertan pedidos del **mismo cliente** se **serializan**: la segunda espera el bloqueo de la fila del cliente hasta que la primera confirme.
- Si el total es **global** (una única fila "total de ventas del día"), **todas** las transacciones de inserción se serializan sobre esa fila: el sistema pierde toda su concurrencia.
- Cada actualización genera una nueva versión de la fila resumen ([S4D3](S4D3_DDL_DML.md), sección 4.7): hinchazón y trabajo de `VACUUM` sobre una tabla pequeña y muy caliente.

Alternativas: calcular bajo demanda con índices adecuados, vistas materializadas refrescadas periódicamente ([S6D5](S6D5_VISTAS_MATERIALIZADAS.md)), o tablas de **deltas** (insertar incrementos y consolidarlos periódicamente), que no bloquean una fila común.

### 5.3. Triggers para auditoría

La auditoría de cambios de datos es el uso más común de los triggers. Decisiones de diseño:

| Decisión | Opciones |
| --- | --- |
| Qué guardar | Fila completa antigua y nueva (por ejemplo, en `jsonb` con `to_jsonb(OLD)`, `to_jsonb(NEW)`), o solo las columnas cambiadas |
| Quién hizo el cambio | `session_user` (usuario real de la base de datos), `current_setting('app.usuario', true)` (usuario de la aplicación, si la aplicación lo fija en la sesión), `inet_client_addr()` |
| Cuándo | `now()` (inicio de la transacción) o `clock_timestamp()` (momento exacto) |
| Nivel | Por fila (simple) o por sentencia con tablas de transición (más eficiente en cambios masivos) |
| Una tabla de auditoría por tabla o una genérica | Genérica con `TG_TABLE_NAME` y `jsonb`: un solo trigger reutilizable |

Limitaciones: los triggers no registran **lecturas** (`SELECT`), los superusuarios y propietarios pueden **desactivarlos**, `TRUNCATE` requiere un trigger propio, y en el suscriptor de replicación lógica no se disparan por defecto. Para auditoría de seguridad formal se complementan con **`pgaudit`** y con la configuración de registro del servidor (`log_statement`, `log_connections`).

### 5.4. Desactivación de triggers

| Comando | Efecto | Privilegio necesario |
| --- | --- | --- |
| `ALTER TABLE t DISABLE TRIGGER nombre` | Desactiva un trigger concreto | Propietario de la tabla |
| `ALTER TABLE t DISABLE TRIGGER USER` | Desactiva todos los triggers **de usuario** (no los internos) | Propietario |
| `ALTER TABLE t DISABLE TRIGGER ALL` | Desactiva **todos**, incluidos los **internos de claves foráneas** | **Superusuario** (por los triggers internos) |
| `SET session_replication_role = replica` | En la sesión, no se disparan los triggers con estado `O` (incluidos los internos de claves foráneas) | Superusuario |

Riesgos:

- `ALTER TABLE ... DISABLE TRIGGER` toma un bloqueo **`SHARE ROW EXCLUSIVE`** sobre la tabla y afecta a **todas las sesiones**, no solo a la que lo ejecuta: mientras está desactivado, las escrituras de la aplicación tampoco disparan el trigger.
- Desactivar los triggers internos de claves foráneas permite cargar **datos huérfanos**; al reactivarlos, PostgreSQL **no** comprueba las filas cargadas mientras estaban desactivados.
- `session_replication_role = replica` está pensado para herramientas de replicación; usarlo en cargas de aplicación desactiva silenciosamente la integridad referencial ([S4D2](S4D2_INTEGRIDAD.md), sección 5.6).

Toda desactivación en producción debe ser **planificada**, **acotada en el tiempo**, **documentada** y seguida de una verificación de la integridad.

### 5.5. Triggers frente a otras alternativas

| Necesidad | Alternativa preferible al trigger, si es posible |
| --- | --- |
| Valor calculado de la propia fila | Columna generada |
| Fecha de creación | `DEFAULT now()` |
| Regla sobre la propia fila | Restricción `CHECK` |
| Unicidad o no solapamiento | `UNIQUE`, restricción de exclusión |
| Referencia a otra tabla | `FOREIGN KEY` |
| Resumen consultado con frecuencia | Vista materializada |
| Lógica de negocio compleja con efectos en varias tablas | Función o procedimiento invocado explícitamente por la aplicación |
| Notificación a sistemas externos | Tabla de cola (*outbox*) con un trigger mínimo, o decodificación lógica (CDC) |

El trigger sigue siendo la herramienta adecuada cuando la lógica debe aplicarse **siempre**, independientemente del origen del cambio, y no puede expresarse declarativamente: auditoría, historial, validaciones entre tablas.

### 5.6. Triggers en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle (Semana 8) |
| --- | --- | --- |
| Estructura | Función de trigger + `CREATE TRIGGER` | Cuerpo PL/SQL dentro de `CREATE TRIGGER` |
| Referencias a filas | `NEW`, `OLD` | `:NEW`, `:OLD` |
| Nivel por defecto | Por sentencia | Por sentencia |
| Procesamiento por conjuntos | Tablas de transición (10+) | Triggers compuestos (*compound triggers*, 11g+) |
| Consultar la tabla modificada en un trigger por fila | Permitido (con reglas de visibilidad) | Error de **tabla mutante** (`ORA-04091`) |
| Orden entre triggers | Alfabético por nombre | Cláusula `FOLLOWS` / `PRECEDES` |
| `TRUNCATE` | Triggers `TRUNCATE` | Triggers de sistema sobre DDL (`TRUNCATE` es DDL) |
| Triggers DDL y de sistema | Triggers de eventos (incluido `login` en 17+) | Triggers de sistema (`AFTER LOGON`, `BEFORE DDL`...) |

---

## 6. Ejemplos ilustrativos

### 6.1. Fecha de modificación reutilizable

```sql
CREATE FUNCTION fn_fecha_modificacion() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.fecha_modificacion := clock_timestamp();
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_cliente_fmod
BEFORE UPDATE ON cliente
FOR EACH ROW
WHEN (OLD.* IS DISTINCT FROM NEW.*)
EXECUTE FUNCTION fn_fecha_modificacion();

CREATE TRIGGER trg_producto_fmod
BEFORE UPDATE ON producto
FOR EACH ROW
WHEN (OLD.* IS DISTINCT FROM NEW.*)
EXECUTE FUNCTION fn_fecha_modificacion();
```

La misma función sirve para cualquier tabla con la columna `fecha_modificacion`. La condición `WHEN (OLD.* IS DISTINCT FROM NEW.*)` evita actualizar la fecha (y llamar a la función) cuando un `UPDATE` no cambia ningún valor. Para la fecha de **creación**, basta `DEFAULT now()` en la columna.

### 6.2. Auditoría genérica por fila con `jsonb`

```sql
CREATE TABLE auditoria.cambio (
    cambio_id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tabla          text        NOT NULL,
    operacion      text        NOT NULL,
    usuario_bd     text        NOT NULL DEFAULT session_user,
    usuario_app    text,
    momento        timestamptz NOT NULL DEFAULT clock_timestamp(),
    antes          jsonb,
    despues        jsonb
);

CREATE FUNCTION auditoria.fn_auditar() RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
    INSERT INTO auditoria.cambio (tabla, operacion, usuario_app, antes, despues)
    VALUES (TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME,
            TG_OP,
            current_setting('app.usuario', true),
            CASE WHEN TG_OP IN ('UPDATE', 'DELETE') THEN to_jsonb(OLD) END,
            CASE WHEN TG_OP IN ('INSERT', 'UPDATE') THEN to_jsonb(NEW) END);
    RETURN NULL;          -- AFTER: el valor de retorno se ignora
END;
$$;

CREATE TRIGGER trg_pedido_auditoria
AFTER INSERT OR UPDATE OR DELETE ON ventas.pedido
FOR EACH ROW
EXECUTE FUNCTION auditoria.fn_auditar();
```

- `SECURITY DEFINER` permite que la función escriba en `auditoria.cambio` aunque los usuarios de la aplicación no tengan privilegios sobre esa tabla (y, por tanto, no puedan manipular la auditoría). Con `SET search_path` fijado ([S7D1](S7D1_FUNCIONES_POSTGRESQL.md), sección 3.3).
- `current_setting('app.usuario', true)` recoge el usuario de la aplicación si esta lo fija al inicio de cada transacción (`SET LOCAL app.usuario = 'mgarcia'`); el segundo argumento `true` evita el error si no está definido.
- Una función `SECURITY DEFINER` usada como trigger se ejecuta con los privilegios de su propietario; `session_user` sigue registrando el usuario real.

### 6.3. Auditoría por sentencia con tablas de transición

```sql
CREATE FUNCTION auditoria.fn_auditar_update_masivo() RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
    INSERT INTO auditoria.cambio (tabla, operacion, usuario_app, antes, despues)
    SELECT TG_TABLE_SCHEMA || '.' || TG_TABLE_NAME,
           'UPDATE',
           current_setting('app.usuario', true),
           to_jsonb(a),
           to_jsonb(d)
    FROM   filas_antes  a
    JOIN   filas_despues d ON d.pedido_id = a.pedido_id
    WHERE  to_jsonb(a) IS DISTINCT FROM to_jsonb(d);
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_pedido_auditoria_upd
AFTER UPDATE ON ventas.pedido
REFERENCING OLD TABLE AS filas_antes NEW TABLE AS filas_despues
FOR EACH STATEMENT
EXECUTE FUNCTION auditoria.fn_auditar_update_masivo();
```

Un `UPDATE` de un millón de filas ejecuta la función **una vez** y genera las filas de auditoría con un único `INSERT ... SELECT`, en lugar de un millón de llamadas y un millón de `INSERT`. La unión entre las tablas de transición se hace por la clave primaria (aquí se supone que no se modifica). Como las tablas de transición no admiten varios eventos en el mismo trigger, se crearía un trigger similar para `INSERT` y otro para `DELETE`.

### 6.4. Validación entre tablas con trigger de restricción diferido

```sql
CREATE FUNCTION fn_validar_factura_cuadrada() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
    v_factura   bigint := COALESCE(NEW.factura_id, OLD.factura_id);
    v_total     numeric;
    v_suma      numeric;
BEGIN
    SELECT f.total INTO v_total FROM factura f WHERE f.factura_id = v_factura;
    SELECT coalesce(sum(l.importe), 0) INTO v_suma FROM linea_factura l WHERE l.factura_id = v_factura;

    IF v_total IS DISTINCT FROM v_suma THEN
        RAISE EXCEPTION 'Factura % descuadrada: total % <> suma de líneas %',
                        v_factura, v_total, v_suma;
    END IF;
    RETURN NULL;
END;
$$;

CREATE CONSTRAINT TRIGGER trg_factura_cuadrada
AFTER INSERT OR UPDATE OR DELETE ON linea_factura
DEFERRABLE INITIALLY DEFERRED
FOR EACH ROW
EXECUTE FUNCTION fn_validar_factura_cuadrada();
```

Al ser diferido, la validación se ejecuta al `COMMIT`, cuando la transacción ya insertó la cabecera y todas las líneas. Limitaciones a tener en cuenta:

- Se ejecuta una vez **por cada línea** modificada (la misma factura se valida varias veces).
- Una actualización de `factura.total` sin tocar las líneas no dispara este trigger: haría falta otro trigger sobre `factura`.
- Bajo concurrencia, dos transacciones que modifican líneas de la misma factura podrían validar cada una su propia visión sin ver la otra ([S4D2](S4D2_INTEGRIDAD.md), sección 5.3); para reglas estrictas, se bloquea la fila de la cabecera (`SELECT ... FOR UPDATE`) antes de validar.

### 6.5. Evitar la recursión

```sql
-- Trigger que, al actualizar una categoría, recalcula la ruta de sus subcategorías
CREATE TRIGGER trg_categoria_ruta
AFTER UPDATE OF nombre, padre_id ON categoria
FOR EACH ROW
WHEN (pg_trigger_depth() < 1)            -- solo para cambios hechos fuera de triggers
EXECUTE FUNCTION fn_recalcular_rutas();
```

La función actualiza otras filas de `categoria`, lo que dispararía el mismo trigger una y otra vez; la condición con `pg_trigger_depth()` limita la ejecución a los cambios originales. La función debe encargarse de recalcular todo el subárbol en una sola operación (por ejemplo, con una CTE recursiva; [S6D3](S6D3_CONSULTAS_RECURSIVAS.md)).

### 6.6. Inventario de triggers

```sql
SELECT c.relnamespace::regnamespace          AS esquema,
       c.relname                             AS tabla,
       t.tgname                              AS trigger,
       t.tgfoid::regprocedure                AS funcion,
       CASE t.tgenabled
            WHEN 'O' THEN 'activo'
            WHEN 'D' THEN 'DESACTIVADO'
            WHEN 'R' THEN 'solo réplica'
            WHEN 'A' THEN 'siempre'
       END                                   AS estado,
       pg_get_triggerdef(t.oid)              AS definicion
FROM   pg_trigger t
JOIN   pg_class   c ON c.oid = t.tgrelid
WHERE  NOT t.tgisinternal
AND    c.relnamespace::regnamespace::text NOT IN ('pg_catalog', 'information_schema')
ORDER  BY 1, 2, 3;
```

Es la consulta base para documentar la lógica oculta en triggers y para detectar triggers **desactivados** que quedaron así tras una carga o un incidente.

### 6.7. Carga masiva con triggers de usuario desactivados

```sql
BEGIN;
ALTER TABLE ventas.pedido DISABLE TRIGGER USER;      -- solo triggers de usuario; las FK siguen activas
COPY ventas.pedido FROM '/datos/pedidos_2026.csv' WITH (FORMAT csv, HEADER);
-- Registrar en la auditoría la carga como un único evento, en lugar de millones de filas
INSERT INTO auditoria.cambio (tabla, operacion, usuario_app, despues)
VALUES ('ventas.pedido', 'CARGA_MASIVA', 'proceso_etl',
        jsonb_build_object('archivo', 'pedidos_2026.csv'));
ALTER TABLE ventas.pedido ENABLE TRIGGER USER;
COMMIT;
```

Al hacerlo dentro de una transacción, el bloqueo tomado por `ALTER TABLE` se mantiene hasta el `COMMIT`, de modo que **ninguna otra sesión** puede escribir en la tabla mientras los triggers están desactivados (y no quedan escrituras de la aplicación sin auditar). La contrapartida es que la tabla queda bloqueada para escrituras durante toda la carga.

---

## 7. Enfoque profesional DBA

- **Inventariar y documentar los triggers** de cada base de datos: qué hacen, en qué tablas, con qué funciones, y su estado de activación. Detectar triggers desactivados inesperadamente.
- **Revisar el diseño de los triggers nuevos:** necesidad real (frente a columnas generadas, valores por defecto, restricciones, vistas materializadas), nivel adecuado (por sentencia con tablas de transición para operaciones masivas), condiciones `WHEN` y `UPDATE OF`, valor de retorno correcto, ausencia de recursión y de cadenas largas.
- **Vigilar el rendimiento de las escrituras:** costo por fila, contención sobre filas de resumen, memoria de la cola de eventos `AFTER` en operaciones masivas (también por las claves foráneas), y planificar las operaciones grandes por lotes.
- **Gestionar las desactivaciones** de forma controlada: preferir `DISABLE TRIGGER USER` a `ALL`, hacerlo dentro de transacciones cuando sea posible, verificar la integridad referencial tras cualquier carga con triggers internos desactivados, y nunca usar `session_replication_role = replica` en procesos de aplicación.
- **Diseñar la auditoría basada en triggers** con protección (tabla de auditoría inaccesible para la aplicación, funciones `SECURITY DEFINER` seguras), cobertura de `TRUNCATE`, identificación del usuario real y de la aplicación, y complementarla con `pgaudit` cuando se exige auditoría formal.
- **Configurar los triggers en replicación lógica** (`ENABLE ALWAYS` / `ENABLE REPLICA`) según la función de cada trigger en el suscriptor.
- **Controlar los triggers de eventos:** solo superusuarios, pruebas cuidadosas (pueden bloquear el DDL o las conexiones) y conocimiento del procedimiento de emergencia para desactivarlos.
- **Planificar migraciones desde Oracle:** traducir triggers compuestos a tablas de transición, revisar la lógica que en Oracle evitaba la tabla mutante, y el orden de ejecución (`FOLLOWS` frente a orden alfabético).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Función `BEFORE` por fila que devuelve `NULL` por error | Las operaciones no modifican nada, sin error | Revisar el valor de retorno; pruebas que verifiquen `ROW_COUNT` |
| Filtrar dentro de la función en lugar de `WHEN` | Llamadas y eventos encolados innecesarios | `WHEN` y `UPDATE OF` |
| Trigger por fila en operaciones masivas | Millones de llamadas e inserciones | Tablas de transición con trigger por sentencia; lotes |
| `UPDATE`/`DELETE` masivo con triggers `AFTER` o claves foráneas | Cola de eventos en memoria de gigabytes | Procesar por lotes |
| Validaciones que consultan la tabla en un trigger `BEFORE` por fila | Resultados dependientes del orden de las filas | Triggers `AFTER` |
| Trigger que actualiza la misma tabla | Recursión hasta `stack depth limit exceeded` | `pg_trigger_depth()`, condiciones de parada |
| Contadores y totales mantenidos por triggers | Contención y serialización sobre filas calientes | Cálculo bajo demanda, vistas materializadas, tablas de deltas |
| Auditoría solo con triggers `DELETE` | `TRUNCATE` no queda registrado | Triggers `TRUNCATE` o restringir el privilegio |
| Varios triggers en la misma tabla y evento | Orden implícito alfabético | Nombres con prefijos de orden; consolidar lógica |
| `DISABLE TRIGGER ALL` | Integridad referencial desactivada sin verificación posterior | `DISABLE TRIGGER USER`; verificación de huérfanos |
| `DISABLE TRIGGER` fuera de una transacción | Escrituras de la aplicación sin triggers durante la ventana | Hacerlo dentro de una transacción o en ventana sin actividad |
| Triggers en el suscriptor de replicación lógica | No se disparan por defecto | `ENABLE ALWAYS` / `ENABLE REPLICA` según el caso |
| Trigger `BEFORE` en tabla particionada que modifica la clave de partición | Error | Cambiar la clave en la sentencia, no en el trigger |
| `MERGE` e `INSERT ... ON CONFLICT` | Triggers por sentencia de varios eventos y `BEFORE INSERT` en filas finalmente actualizadas | Diseñar las funciones para esos casos |
| Trigger de evento defectuoso | DDL o conexiones bloqueadas | Pruebas; `event_triggers = off` (17+) en sesión de superusuario para recuperarse |
| Lógica de negocio dispersa en triggers | Comportamiento difícil de entender y mantener | Documentación, inventario, preferir llamadas explícitas para lógica no obligatoria |

---

## 9. Resumen conceptual

- Un **trigger** ejecuta automáticamente una función cuando ocurre un evento (`INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`) sobre una tabla o vista, cualquiera que sea el origen del cambio.
- En PostgreSQL se compone de una **función de trigger** (`RETURNS trigger`, reutilizable) y del **trigger** (`CREATE TRIGGER`) que la asocia a una tabla con un momento, un nivel y unos eventos.
- **Momento:** `BEFORE` (puede modificar o descartar la fila), `AFTER` (ve el resultado definitivo), `INSTEAD OF` (solo vistas, por fila). **Nivel:** por fila o por sentencia (por defecto).
- En los triggers por fila, **`NEW`** y **`OLD`** contienen la fila nueva y la anterior; `TG_OP`, `TG_TABLE_NAME` y otras variables describen el contexto. En un `BEFORE` por fila, devolver `NULL` **omite la operación** para esa fila sin error.
- **`WHEN`** y **`UPDATE OF`** filtran antes de llamar a la función y antes de encolar eventos.
- Orden: `BEFORE` por sentencia → por cada fila: `BEFORE` por fila, `NOT NULL`/`CHECK`, escritura e índices → `AFTER` por fila (encolados, incluidas las claves foráneas) → `AFTER` por sentencia → diferidos al `COMMIT`. Entre triggers del mismo tipo, **orden alfabético**.
- Los triggers `AFTER` por fila se acumulan en una **cola en memoria**; las operaciones masivas deben hacerse por lotes o con **tablas de transición** (`REFERENCING OLD/NEW TABLE`) en triggers por sentencia.
- Los **triggers de restricción** pueden diferirse al `COMMIT` para validar reglas que solo se cumplen al final de la transacción.
- PostgreSQL implementa las **claves foráneas** con triggers internos: `DISABLE TRIGGER ALL` y `session_replication_role = replica` desactivan también la integridad referencial.
- `TRUNCATE` no dispara triggers de `DELETE`; `COPY`, `MERGE` e `INSERT ... ON CONFLICT` disparan los triggers correspondientes con reglas específicas; en replicación lógica, los triggers del suscriptor no se disparan por defecto.
- Los triggers tienen **costo por fila**, pueden provocar **contención** (contadores) y **recursión**, y ocultan lógica: el DBA los inventaría, revisa, controla su activación y prefiere alternativas declarativas cuando existen.

---

## Referencias y documentación oficial

- [PostgreSQL — Triggers (capítulo completo)](https://www.postgresql.org/docs/current/triggers.html)
- [PostgreSQL — Overview of Trigger Behavior](https://www.postgresql.org/docs/current/trigger-definition.html)
- [PostgreSQL — Visibility of Data Changes](https://www.postgresql.org/docs/current/trigger-datachanges.html)
- [PostgreSQL — CREATE TRIGGER](https://www.postgresql.org/docs/current/sql-createtrigger.html)
- [PostgreSQL — ALTER TABLE (`ENABLE` / `DISABLE TRIGGER`)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — PL/pgSQL: Trigger Functions](https://www.postgresql.org/docs/current/plpgsql-trigger.html)
- [PostgreSQL — Event Triggers](https://www.postgresql.org/docs/current/event-triggers.html)
- [PostgreSQL — `pg_trigger` catalog](https://www.postgresql.org/docs/current/catalog-pg-trigger.html)
- [PostgreSQL — `pg_trigger_depth()` (System Information Functions)](https://www.postgresql.org/docs/current/functions-info.html)
- [PostgreSQL — INSERT (`ON CONFLICT` y triggers)](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL — MERGE (comportamiento de triggers)](https://www.postgresql.org/docs/current/sql-merge.html)
- [PostgreSQL — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [PostgreSQL — Logical Replication: Triggers](https://www.postgresql.org/docs/current/logical-replication-architecture.html)
- [PostgreSQL — Client Connection Defaults (`session_replication_role`)](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [pgaudit — Repositorio y documentación](https://github.com/pgaudit/pgaudit)

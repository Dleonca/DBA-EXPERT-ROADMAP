# Triggers y excepciones en Oracle

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian dos mecanismos de PL/SQL estrechamente relacionados: los **triggers** (DML por fila y por sentencia, `INSTEAD OF`, **triggers compuestos**, triggers de sistema sobre DDL y eventos de la base de datos) con su orden de ejecución, sus restricciones (incluido el error de **tabla mutante**) y su operación; y el **manejo de excepciones** (excepciones predefinidas y de usuario, `PRAGMA EXCEPTION_INIT`, `RAISE_APPLICATION_ERROR`, propagación, información de diagnóstico) con su efecto sobre las **transacciones**. Se apoya en [S8D1](S8D1_PLSQL_ORACLE.md) (PL/SQL), [S8D2](S8D2_BLOQUES_ANONIMOS.md) (bloques), [S8D3](S8D3_PROCEDURES_FUNCTIONS.md) (subprogramas y transacciones autónomas) y [S8D4](S8D4_PACKAGES.md) (paquetes). Los triggers y el manejo de excepciones en PostgreSQL se estudiaron en [S7D4](S7D4_TRIGGERS.md) y [S7D5](S7D5_MANEJO_EXCEPCIONES.md), con los que se compara este documento. Versiones de referencia: **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Este tema reúne dos mecanismos que, en la práctica, aparecen juntos:

- Un **trigger** (disparador) es una unidad PL/SQL almacenada que Oracle ejecuta **automáticamente** cuando ocurre un evento: una operación DML sobre una tabla o vista, una sentencia DDL, o un evento de la base de datos (inicio de sesión, arranque, error). Igual que en PostgreSQL, su característica esencial es que **nadie lo llama explícitamente**.
- Una **excepción** es una condición de error que interrumpe la ejecución normal de un bloque PL/SQL. El **manejo de excepciones** decide qué hacer: dejar que el error se propague, capturarlo para recuperarse, traducirlo a un error de negocio o registrarlo.

Están relacionados porque los triggers son uno de los lugares donde más se lanzan excepciones (para **impedir** operaciones inválidas) y donde un manejo incorrecto de errores tiene efectos más graves (un trigger que silencia errores, o uno de inicio de sesión que impide conectarse a todo el mundo).

Para un DBA de Oracle:

- Los **triggers** contienen lógica oculta que afecta al rendimiento de todas las operaciones sobre una tabla, a las cargas masivas, a la replicación y a los despliegues. Los **triggers de sistema** son herramientas administrativas (auditoría de DDL, control de inicios de sesión, registro global de errores) y, a la vez, un riesgo: un trigger de inicio de sesión defectuoso puede bloquear el acceso a la base de datos.
- El **manejo de excepciones** determina si los errores se diagnostican o se ocultan, si los datos quedan coherentes tras un fallo y si los procesos por lotes son robustos. Oracle tiene reglas de transacción ante errores **muy distintas** de las de PostgreSQL, que hay que dominar para escribir y revisar código, y para migrar entre motores.

---

## 2. Fundamentos y conceptos: triggers

### 2.1. Tipos de triggers

| Tipo | Se asocia a | Eventos | Uso típico |
| --- | --- | --- | --- |
| **DML simple** | Tabla (o vista, para sentencia) | `INSERT`, `UPDATE [OF columnas]`, `DELETE` | Validaciones, auditoría, valores derivados |
| **`INSTEAD OF`** | Vista (o columnas de tablas anidadas de vistas) | `INSERT`, `UPDATE`, `DELETE` | Hacer actualizables vistas complejas ([S6D4](S6D4_VISTAS.md), sección 6.4) |
| **Compuesto** (*compound*, 11g+) | Tabla o vista | DML | Varios momentos en un solo trigger con estado compartido; solución al error de tabla mutante |
| **De sistema sobre DDL** | Esquema o base de datos | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `GRANT`, `RENAME`, `DDL` (cualquiera)... | Auditoría o prohibición de cambios de estructura |
| **De eventos de base de datos** | Esquema o base de datos | `LOGON`, `LOGOFF`, `STARTUP`, `SHUTDOWN`, `SERVERERROR`, `SUSPEND`, `DB_ROLE_CHANGE` | Control de acceso, inicialización de sesiones, registro de errores |

### 2.2. Triggers DML: momento, nivel y eventos

```sql
CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE] TRIGGER [esquema.]nombre
{BEFORE | AFTER} {INSERT | UPDATE [OF columna, ...] | DELETE} [OR ...]
ON [esquema.]tabla
[REFERENCING OLD AS viejo NEW AS nuevo]
[FOR EACH ROW]
[FOLLOWS | PRECEDES otro_trigger]
[ENABLE | DISABLE]
[WHEN (condición)]
[DECLARE
    declaraciones]
BEGIN
    cuerpo
[EXCEPTION
    manejadores]
END;
/
```

Diferencia estructural con PostgreSQL: en Oracle, el **cuerpo del trigger se escribe directamente** en `CREATE TRIGGER`; no hay una función de trigger separada ([S7D4](S7D4_TRIGGERS.md), sección 2.1). Para reutilizar lógica, el trigger llama a un procedimiento de un paquete.

| Combinación | Características |
| --- | --- |
| `BEFORE ... FOR EACH ROW` | Puede **modificar** los valores nuevos (`:NEW.columna := ...`); se ejecuta antes de escribir la fila |
| `AFTER ... FOR EACH ROW` | Ve los valores definitivos; **no** puede modificar `:NEW` |
| `BEFORE` por sentencia | Una vez antes de la sentencia, aunque no afecte a ninguna fila |
| `AFTER` por sentencia | Una vez al final de la sentencia |

Sin `FOR EACH ROW`, el trigger es **por sentencia** (el valor por defecto, igual que en PostgreSQL).

### 2.3. Pseudorregistros `:NEW` y `:OLD`

| Operación | `:OLD` | `:NEW` |
| --- | --- | --- |
| `INSERT` | Todas las columnas NULL | Valores que se insertan |
| `UPDATE` | Valores antes del cambio | Valores después del cambio |
| `DELETE` | Valores de la fila borrada | Todas las columnas NULL |

- En el **cuerpo** se escriben con dos puntos (`:NEW.total`); en la cláusula **`WHEN`**, **sin** dos puntos (`WHEN (NEW.total > 1000)`).
- Solo existen en los triggers **por fila**.
- `:NEW` solo puede asignarse en triggers **`BEFORE`** por fila.
- `REFERENCING` permite renombrarlos (necesario si la tabla se llama `NEW` u `OLD`).

### 2.4. Predicados condicionales

Un trigger que responde a varios eventos puede saber cuál lo disparó con los **predicados condicionales**:

| Predicado | Verdadero cuando |
| --- | --- |
| `INSERTING` | El evento es un `INSERT` |
| `UPDATING` | El evento es un `UPDATE` |
| `UPDATING('columna')` | El evento es un `UPDATE` que incluye esa columna en el `SET` |
| `DELETING` | El evento es un `DELETE` |

Equivalen a consultar `TG_OP` en PostgreSQL.

### 2.5. Orden de ejecución

Para una sentencia DML sobre una tabla con todo tipo de triggers, Oracle sigue este orden:

1. Triggers **`BEFORE`** por **sentencia**.
2. Para **cada fila** afectada:
   1. Triggers **`BEFORE`** por **fila**.
   2. Operación sobre la fila: escritura, mantenimiento de índices y comprobación de las **restricciones de integridad** no diferidas.
   3. Triggers **`AFTER`** por **fila**.
3. Comprobación de las restricciones diferibles en modo inmediato que se verifican a nivel de sentencia.
4. Triggers **`AFTER`** por **sentencia**.

Diferencia con PostgreSQL: en Oracle, los triggers `AFTER` **por fila** se ejecutan **fila a fila**, intercalados con el procesamiento de la sentencia, no acumulados en una cola hasta el final ([S7D4](S7D4_TRIGGERS.md), sección 4.2).

Cuando hay varios triggers del **mismo tipo** sobre la misma tabla, el orden **no está garantizado**, salvo que se use **`FOLLOWS`** o **`PRECEDES`** (11g+) para establecerlo explícitamente. En PostgreSQL, en cambio, el orden es alfabético.

### 2.6. Triggers compuestos

Un **trigger compuesto** (*compound trigger*, 11g+) agrupa en un solo objeto secciones para varios momentos, con **variables comunes** a todas ellas durante la ejecución de la sentencia:

```sql
CREATE OR REPLACE TRIGGER nombre
FOR INSERT OR UPDATE OR DELETE ON tabla
COMPOUND TRIGGER
    -- declaraciones comunes: viven mientras dura la sentencia
    ...
    BEFORE STATEMENT IS BEGIN ... END BEFORE STATEMENT;
    BEFORE EACH ROW  IS BEGIN ... END BEFORE EACH ROW;
    AFTER  EACH ROW  IS BEGIN ... END AFTER EACH ROW;
    AFTER  STATEMENT IS BEGIN ... END AFTER STATEMENT;
END nombre;
/
```

Usos principales:

- **Procesar por conjuntos** las filas afectadas: acumular en una colección en `AFTER EACH ROW` y procesar todas juntas (por ejemplo, con `FORALL`) en `AFTER STATEMENT`. Es el equivalente en Oracle de las **tablas de transición** de PostgreSQL ([S7D4](S7D4_TRIGGERS.md), sección 3.2).
- **Evitar el error de tabla mutante** (sección 4.2): las filas se recogen en la sección por fila y la consulta sobre la tabla se hace en la sección por sentencia, cuando la tabla ya no está "mutando".

Antes de 11g, esto se conseguía con **tres triggers y un paquete** con variables compartidas (el estado del paquete), una técnica todavía presente en código antiguo.

### 2.7. Triggers de sistema

```sql
CREATE [OR REPLACE] TRIGGER nombre
{BEFORE | AFTER} {evento_ddl | evento_bd} [OR ...]
ON {[esquema.]SCHEMA | DATABASE}
[WHEN (condición)]
BEGIN
    ...
END;
/
```

| Evento | Momento | Ámbito |
| --- | --- | --- |
| `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `GRANT`, `REVOKE`, `COMMENT`, `AUDIT`, `ANALYZE`, `DDL` | `BEFORE` / `AFTER` | Esquema o base de datos |
| `LOGON` | `AFTER` | Esquema o base de datos |
| `LOGOFF` | `BEFORE` | Esquema o base de datos |
| `STARTUP` | `AFTER` | Base de datos |
| `SHUTDOWN` | `BEFORE` | Base de datos |
| `SERVERERROR` | `AFTER` | Esquema o base de datos |
| `SUSPEND` | `AFTER` | Esquema o base de datos (al suspenderse una operación por falta de espacio con *resumable space allocation*) |
| `DB_ROLE_CHANGE` | `AFTER` | Base de datos (cambio de rol en Data Guard) |

Dentro de estos triggers, las **funciones de atributos de evento** informan del contexto: `ORA_SYSEVENT` (evento), `ORA_DICT_OBJ_OWNER`, `ORA_DICT_OBJ_NAME`, `ORA_DICT_OBJ_TYPE` (objeto afectado por el DDL), `ORA_LOGIN_USER`, `ORA_CLIENT_IP_ADDRESS`, `ORA_SQL_TXT` (texto de la sentencia), `ORA_SERVER_ERROR(n)` / `ORA_IS_SERVERERROR(código)` (errores en `SERVERERROR`).

Crear triggers sobre `DATABASE` requiere el privilegio **`ADMINISTER DATABASE TRIGGER`**.

---

## 3. Fundamentos y conceptos: excepciones

### 3.1. Tipos de excepciones

| Tipo | Origen | Cómo se captura |
| --- | --- | --- |
| **Predefinidas** | Errores de Oracle a los que el paquete `STANDARD` asigna un nombre | Por nombre (`WHEN NO_DATA_FOUND`) |
| **Internas sin nombre** | Cualquier otro error de Oracle (`ORA-nnnnn`) | Asociándoles un nombre con `PRAGMA EXCEPTION_INIT`, o con `OTHERS` y `SQLCODE` |
| **De usuario** | Declaradas en el código (`e_x EXCEPTION;`) y lanzadas con `RAISE` | Por nombre |
| **De aplicación** | Lanzadas con `RAISE_APPLICATION_ERROR(-20000..-20999, mensaje)` | Asociándoles un nombre con `PRAGMA EXCEPTION_INIT`, o con `OTHERS` |

### 3.2. Excepciones predefinidas más importantes

| Excepción | Error | Cuándo ocurre |
| --- | --- | --- |
| `NO_DATA_FOUND` | `ORA-01403` | `SELECT INTO` sin filas; leer un elemento inexistente de un array asociativo |
| `TOO_MANY_ROWS` | `ORA-01422` | `SELECT INTO` con más de una fila |
| `DUP_VAL_ON_INDEX` | `ORA-00001` | Violación de una restricción única |
| `VALUE_ERROR` | `ORA-06502` | Error de conversión, truncamiento o restricción de tamaño en PL/SQL |
| `INVALID_NUMBER` | `ORA-01722` | Conversión de texto a número fallida **en SQL** (en PL/SQL procedural es `VALUE_ERROR`) |
| `ZERO_DIVIDE` | `ORA-01476` | División por cero |
| `CASE_NOT_FOUND` | `ORA-06592` | Sentencia `CASE` sin rama coincidente ni `ELSE` |
| `CURSOR_ALREADY_OPEN` | `ORA-06511` | Abrir un cursor ya abierto |
| `INVALID_CURSOR` | `ORA-01001` | Operación sobre un cursor no abierto |
| `COLLECTION_IS_NULL` | `ORA-06531` | Usar una tabla anidada o VARRAY no inicializada |
| `SUBSCRIPT_BEYOND_COUNT` | `ORA-06533` | Índice mayor que el número de elementos |
| `TIMEOUT_ON_RESOURCE` | `ORA-00051` | Tiempo de espera agotado esperando un recurso |
| `STORAGE_ERROR` | `ORA-06500` | PL/SQL se quedó sin memoria |
| `PROGRAM_ERROR` | `ORA-06501` | Error interno de PL/SQL |

### 3.3. Declarar, asociar y lanzar excepciones

```sql
DECLARE
    -- Excepción de usuario
    e_saldo_insuficiente EXCEPTION;

    -- Nombre para un error de Oracle sin nombre predefinido
    e_recurso_ocupado EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_recurso_ocupado, -54);       -- ORA-00054

    -- Nombre para un error de aplicación
    e_cliente_bloqueado EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_cliente_bloqueado, -20010);
BEGIN
    IF v_saldo < v_monto THEN
        RAISE e_saldo_insuficiente;                       -- lanza la excepción de usuario (ORA-06510 si nadie la captura)
    END IF;

    RAISE_APPLICATION_ERROR(-20010, 'Cliente bloqueado', TRUE);  -- error de aplicación con mensaje
EXCEPTION
    WHEN e_saldo_insuficiente THEN ...
    WHEN e_recurso_ocupado THEN ...
END;
```

| Mecanismo | Función |
| --- | --- |
| `RAISE excepción` | Lanza una excepción (de usuario o predefinida) |
| `RAISE;` (sin nombre, dentro de un manejador) | **Relanza** la excepción actual |
| **`RAISE_APPLICATION_ERROR(código, mensaje [, conservar_pila])`** | Lanza un error con un código entre **−20000 y −20999** y un mensaje propio (hasta 2 048 bytes). Con el tercer argumento `TRUE`, conserva la pila de errores anteriores |
| **`PRAGMA EXCEPTION_INIT(excepción, código)`** | Asocia un nombre a un código de error de Oracle o de aplicación, para capturarlo por nombre |

Una excepción de usuario lanzada con `RAISE` y no capturada llega al cliente como `ORA-06510: PL/SQL: unhandled user-defined exception`, sin el mensaje de negocio. Por eso, los errores que deben llegar a las **aplicaciones** se lanzan con **`RAISE_APPLICATION_ERROR`**, que permite un código y un mensaje significativos.

### 3.4. Información del error

| Función | Devuelve |
| --- | --- |
| **`SQLCODE`** | Número del error (negativo; `+100` para `NO_DATA_FOUND`; `1` para excepciones de usuario) |
| **`SQLERRM`** | Mensaje del error (limitado a 512 bytes) |
| **`DBMS_UTILITY.FORMAT_ERROR_STACK`** | Pila completa de errores (hasta 2 000 bytes) |
| **`DBMS_UTILITY.FORMAT_ERROR_BACKTRACE`** | **Línea y unidad** donde se produjo el error originalmente, aunque se haya relanzado: imprescindible para el diagnóstico |
| `DBMS_UTILITY.FORMAT_CALL_STACK` | Pila de llamadas actual |
| **`UTL_CALL_STACK`** (12c+) | Acceso estructurado a la pila de llamadas, de errores y de rastreo (nombres de subprogramas, líneas, profundidad) |

`SQLCODE` y `SQLERRM` no pueden usarse directamente dentro de una sentencia SQL: hay que asignarlos antes a variables.

---

## 4. Funcionamiento interno

### 4.1. Restricciones de los triggers

| Restricción | Error | Motivo |
| --- | --- | --- |
| `COMMIT`, `ROLLBACK`, `SAVEPOINT` en un trigger | `ORA-04092: cannot COMMIT in a trigger` | El trigger forma parte de la sentencia que lo disparó; no puede confirmar a mitad de ella. Solo con **transacción autónoma** |
| DDL en un trigger (por SQL dinámico) | `ORA-04092` (el DDL confirma implícitamente) | Igual; los triggers de sistema con transacción autónoma pueden ejecutar DDL con cuidado |
| Consultar o modificar la tabla que se está modificando, en un trigger **por fila** | **`ORA-04091: table is mutating, trigger/function may not see it`** | Sección 4.2 |
| Asignar `:NEW` en un trigger `AFTER` | Error de compilación | La fila ya se escribió |
| Tamaño del cuerpo | Hasta 32 KB de código | Para lógica extensa, llamar a un paquete |

### 4.2. El error de tabla mutante

Una tabla está **mutando** (*mutating*) mientras se ejecuta sobre ella una sentencia DML (y también las tablas afectadas por acciones `ON DELETE CASCADE`). Oracle **prohíbe** que un trigger **por fila** consulte o modifique una tabla mutante:

```sql
-- Regla: un empleado no puede ganar más que su jefe
CREATE OR REPLACE TRIGGER trg_salario_jefe
BEFORE INSERT OR UPDATE OF salario ON empleado
FOR EACH ROW
DECLARE
    v_salario_jefe empleado.salario%TYPE;
BEGIN
    SELECT salario INTO v_salario_jefe FROM empleado WHERE empleado_id = :NEW.jefe_id;
    -- En un UPDATE: ORA-04091: table EMPLEADO is mutating, trigger/function may not see it
    ...
END;
/
```

¿Por qué existe esta restricción? Porque, durante una sentencia que modifica varias filas, la tabla está en un **estado intermedio**: algunas filas ya se han modificado y otras no. El resultado de consultarla dependería del **orden** en que se procesan las filas, que no está definido. Oracle prefiere impedirlo a devolver resultados inconsistentes.

(Excepción: un `INSERT ... VALUES` de **una sola fila** no considera la tabla como mutante en un trigger `BEFORE` por fila, porque no hay estado intermedio; un `INSERT ... SELECT`, sí.)

PostgreSQL, en cambio, **permite** consultar la tabla con reglas de visibilidad definidas ([S7D4](S7D4_TRIGGERS.md), sección 4.3), y deja la responsabilidad de la coherencia a quien escribe el trigger.

Soluciones:

| Solución | Funcionamiento |
| --- | --- |
| **Trigger compuesto** | Recoger las claves afectadas en `AFTER EACH ROW` y validar en `AFTER STATEMENT`, cuando la tabla ya no muta |
| **Trigger por sentencia** | Validar la regla sobre toda la tabla (o sobre las filas afectadas) al final de la sentencia |
| **Restricción declarativa** | Si la regla puede expresarse con `CHECK`, `UNIQUE` o claves foráneas, no hace falta trigger |
| **Rediseño** | La regla pertenece a la lógica de la API (procedimiento) que hace la modificación |
| Transacción autónoma en el trigger | **No es una solución**: la transacción autónoma no ve los cambios de la sentencia en curso y puede tomar decisiones con datos incorrectos |

### 4.3. Reinicio de sentencias y triggers que se ejecutan más de una vez

En Oracle, una sentencia `UPDATE` o `DELETE` en `READ COMMITTED` puede **reiniciarse** internamente: si encuentra una fila que otra transacción modificó y confirmó después del inicio de la sentencia, y el cambio afecta a la condición de la sentencia, Oracle **revierte** el trabajo hecho hasta el momento y **vuelve a ejecutar la sentencia completa** con una instantánea nueva (*write consistency*, [S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 4.3).

Consecuencia: los triggers **`BEFORE` por fila** (y por sentencia) pueden **ejecutarse más de una vez** para la misma fila. Los efectos de esos triggers dentro de la transacción se deshacen con el reinicio, pero los efectos **no transaccionales** no:

- Escrituras con **transacciones autónomas** (registros de auditoría duplicados).
- Llamadas a `UTL_HTTP`, `UTL_SMTP`, `UTL_FILE`, `DBMS_PIPE` (correos o mensajes enviados dos veces).
- Variables de paquete (contadores incrementados dos veces).

Regla de diseño: los triggers no deben tener efectos fuera de la transacción. Las notificaciones externas se encolan en una tabla (o con **Advanced Queuing**) dentro de la transacción, y un proceso independiente las envía después del `COMMIT`.

### 4.4. Propagación de excepciones

Cuando se produce una excepción en un bloque:

1. La ejecución de la sección ejecutable se **interrumpe**.
2. Oracle busca un manejador que coincida en la sección `EXCEPTION` **del mismo bloque**, en orden.
3. Si lo encuentra, ejecuta el manejador; al terminar, el bloque **termina normalmente** y el control pasa al bloque que lo contiene (o a quien llamó al subprograma), **después** del bloque.
4. Si no lo encuentra, la excepción se **propaga** al bloque exterior (o a quien llamó), donde se repite el proceso.
5. Si llega al nivel superior sin ser capturada, el error se devuelve al cliente.

Reglas importantes:

- Una excepción producida en la **sección declarativa** (por ejemplo, al inicializar una variable con un valor demasiado largo) **no** puede capturarse en la sección `EXCEPTION` del mismo bloque: se propaga directamente al bloque exterior.
- Una excepción producida **dentro de un manejador** se propaga al bloque exterior (no la capturan los demás manejadores del mismo bloque).
- Tras capturar una excepción, **no se puede volver** al punto donde se produjo: para "continuar con la siguiente iteración" hay que encerrar el trabajo de cada iteración en un **bloque anidado** con su propio manejador ([S8D2](S8D2_BLOQUES_ANONIMOS.md), sección 4.4).
- `WHEN OTHERS` captura todas las excepciones; debe ser el **último** manejador.

### 4.5. Excepciones y transacciones en Oracle

Este es el punto en el que Oracle y PostgreSQL más difieren:

| Situación | Oracle | PostgreSQL |
| --- | --- | --- |
| Una **sentencia SQL** falla | Se revierte **solo esa sentencia** (atomicidad a nivel de sentencia); la transacción sigue viva | La transacción queda **abortada** |
| Una excepción se **captura** en un bloque PL/SQL | **No** se revierte nada automáticamente, aparte de la sentencia que falló: los cambios hechos antes en el bloque **permanecen** | Se revierten **todos** los cambios del bloque protegido (subtransacción) |
| Una excepción **no se captura** y llega al cliente desde una llamada de nivel superior (bloque anónimo, `CALL`) | Se revierten **los cambios de esa llamada** (punto de guardado implícito al inicio de la llamada); los anteriores de la transacción permanecen | La transacción queda abortada |
| Costo de un bloque con manejador | Prácticamente nulo | Una subtransacción por entrada |
| `COMMIT` dentro de un bloque con manejador | Permitido | No permitido |

Ejemplo del caso más sorprendente para quien viene de PostgreSQL:

```sql
BEGIN
    INSERT INTO cuenta_movimiento (...) VALUES (...);   -- (1) se ejecuta correctamente
    UPDATE cuenta SET saldo = saldo - 100 WHERE ...;    -- (2) falla por una restricción CHECK
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
        -- Sin ROLLBACK: el INSERT (1) sigue pendiente en la transacción.
        -- Si después se hace COMMIT, queda un movimiento sin su actualización de saldo.
END;
```

En Oracle, el manejador **debe decidir** explícitamente: revertir (`ROLLBACK` o `ROLLBACK TO SAVEPOINT`), relanzar (`RAISE`) para que la llamada completa se revierta, o continuar conscientemente. Por eso los patrones habituales son:

```sql
-- Revertir solo el trabajo del bloque con un punto de guardado explícito
SAVEPOINT antes_de_operacion;
BEGIN
    ...
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK TO antes_de_operacion;
        registrar_error(...);
        RAISE;          -- o continuar, según el diseño
END;
```

### 4.6. Errores en triggers

- Una excepción no capturada en un trigger DML **aborta la sentencia** que lo disparó: se revierte la sentencia completa (todas sus filas y los efectos de los demás triggers), y el error llega a quien ejecutó la sentencia.
- Lanzar `RAISE_APPLICATION_ERROR` en un trigger es la forma estándar de **impedir** una operación inválida con un mensaje claro.
- Un trigger que **captura y silencia** errores (`WHEN OTHERS THEN NULL`) permite que la operación continúe con efectos incompletos (por ejemplo, sin auditoría).
- En los **triggers de sistema**, los errores tienen efectos específicos: un error en un trigger **`LOGON`** **impide la conexión** de los usuarios a los que se aplica (salvo los que tienen el privilegio `ADMINISTER DATABASE TRIGGER`, que pueden conectarse igualmente para corregir el problema); un error en un trigger `BEFORE DDL` **impide** el DDL; los errores en triggers `STARTUP`, `SHUTDOWN` o `SERVERERROR` se registran en el *alert log* sin detener la operación.

---

## 5. Conceptos técnicos importantes

### 5.1. Usos y alternativas de los triggers

| Uso | ¿Trigger? | Alternativa preferible |
| --- | --- | --- |
| Valores por defecto simples (`SYSDATE`, usuario) | No | `DEFAULT` en la columna (desde 12c, `DEFAULT ON NULL` y secuencias como valor por defecto) |
| Claves sustitutas con secuencias | No (patrón clásico anterior a 12c) | Columnas **identidad** (`GENERATED ... AS IDENTITY`) o `DEFAULT secuencia.NEXTVAL` |
| Valores calculados a partir de la propia fila | No | **Columnas virtuales** |
| Reglas de la propia fila | No | `CHECK` |
| Unicidad, referencias | No | `UNIQUE`, `FOREIGN KEY` |
| Auditoría de cambios de datos | A veces | **Auditoría unificada** (*Unified Auditing*) para auditoría de seguridad; **Flashback Data Archive** para historial de versiones; triggers para auditoría funcional a medida |
| Historial de versiones de filas | A veces | Flashback Data Archive (*Total Recall*) |
| Validaciones entre tablas o filas | Sí (trigger compuesto o por sentencia), o lógica en la API | Procedimientos de la API |
| Vistas complejas actualizables | Sí (`INSTEAD OF`) | — |
| Auditoría o prohibición de DDL | Sí (triggers de sistema) | Auditoría unificada (registro); privilegios (prohibición) |
| Control de inicio de sesión | Sí (`LOGON`), con mucha cautela | Perfiles, Resource Manager, listas de acceso de red |

### 5.2. Desactivación de triggers

| Comando | Efecto |
| --- | --- |
| `ALTER TRIGGER nombre DISABLE` / `ENABLE` | Un trigger concreto |
| `ALTER TABLE tabla DISABLE ALL TRIGGERS` / `ENABLE ALL TRIGGERS` | Todos los triggers de la tabla |
| `CREATE TRIGGER ... DISABLE` (11g+) | Crear el trigger desactivado, para validarlo antes de activarlo |

A diferencia de PostgreSQL ([S7D4](S7D4_TRIGGERS.md), sección 5.4), en Oracle las **claves foráneas no son triggers**: desactivar todos los triggers de una tabla **no** desactiva la integridad referencial (que se gestiona con `ALTER TABLE ... DISABLE CONSTRAINT`). La desactivación afecta a **todas las sesiones** y debe planificarse igual que en PostgreSQL.

Comportamiento en cargas:

- Las cargas **convencionales** (`INSERT`, SQL\*Loader convencional, Data Pump con método *conventional*) disparan los triggers.
- Una inserción **de ruta directa** (`INSERT /*+ APPEND */`) sobre una tabla con triggers habilitados **no** puede usar la ruta directa y se ejecuta de forma convencional (con los triggers).
- SQL\*Loader en modo **directo** desactiva temporalmente los triggers de la tabla durante la carga (y no los ejecuta para las filas cargadas).
- **Data Pump** con el método *direct path* no dispara los triggers; con *external tables* o métodos convencionales, sí, según el caso.

### 5.3. Triggers y replicación, Data Guard y ediciones

- En **Data Guard** físico, la base standby aplica el redo: los triggers no se ejecutan allí (los cambios que generaron en el primario ya están en el redo).
- En replicación lógica (por ejemplo, **GoldenGate**), los triggers del destino pueden ejecutarse con los cambios replicados, duplicando efectos; las herramientas ofrecen mecanismos para desactivarlos durante la aplicación (por ejemplo, la propiedad de "no disparar" basada en `DBMS_DDL.SET_TRIGGER_FIRING_PROPERTY`).
- En la **redefinición basada en ediciones**, los **triggers entre ediciones** (*crossedition triggers*) transforman los datos entre la estructura antigua y la nueva mientras ambas versiones de la aplicación conviven.

### 5.4. Patrones de manejo de excepciones

| Patrón | Uso |
| --- | --- |
| **Dejar propagar** | Opción por defecto: quien llama decide; el error llega con su código y su pila |
| **Capturar errores concretos** por nombre (`NO_DATA_FOUND`, `DUP_VAL_ON_INDEX`, excepciones con `EXCEPTION_INIT`) | Cuando hay una alternativa real de recuperación |
| **Traducir** a un error de aplicación con `RAISE_APPLICATION_ERROR(..., TRUE)` | Interfaces de paquetes usadas por aplicaciones; conserva la pila original |
| **Registrar y relanzar** con transacción autónoma | Registro persistente del error ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 6.5), seguido de `RAISE` |
| **Aislar iteraciones** con bloques anidados | Procesos por lotes que continúan ante errores de elementos concretos |
| **`SAVEPOINT` + `ROLLBACK TO`** en el manejador | Revertir solo el trabajo de una parte |
| **Paquete centralizado de errores** | Catálogo de códigos y mensajes de la aplicación, procedimientos para lanzarlos y registrarlos de forma uniforme |

### 5.5. Antipatrones

| Antipatrón | Problema |
| --- | --- |
| **`WHEN OTHERS THEN NULL`** | Silencia cualquier error (el compilador avisa con `PLW-06009`) |
| `WHEN OTHERS` sin `RAISE` ni `RAISE_APPLICATION_ERROR` | El error desaparece; la operación parece correcta |
| Capturar sin `ROLLBACK` ni relanzar | Cambios parciales que pueden confirmarse después |
| `DBMS_OUTPUT.PUT_LINE(SQLERRM)` como único tratamiento | El mensaje solo se ve en clientes interactivos; en producción, el error se pierde |
| Registrar solo `SQLERRM` | Sin `FORMAT_ERROR_BACKTRACE`, no se sabe en qué línea ocurrió el error |
| `RAISE` de excepciones de usuario hacia la aplicación | La aplicación recibe `ORA-06510` sin mensaje útil |
| Usar excepciones para el flujo normal (por ejemplo, capturar `DUP_VAL_ON_INDEX` en lugar de usar `MERGE`) | Costo y legibilidad; aunque en Oracle es mucho más barato que en PostgreSQL, sigue siendo menos claro |

### 5.6. Registro global de errores con `SERVERERROR`

Un trigger `AFTER SERVERERROR ON DATABASE` se ejecuta cada vez que una sesión recibe un error, lo que permite **registrar centralizadamente** los errores de todas las aplicaciones (con el usuario, el programa, el texto de la sentencia y la pila). Debe hacerse con cuidado:

- Filtrar los errores relevantes (no registrar `NO_DATA_FOUND` de todas las consultas, ni errores esperados).
- Escribir con **transacción autónoma** y con un manejador que nunca falle.
- Vigilar el volumen de la tabla de registro.
- Algunos errores no disparan el trigger (por ejemplo, ciertos errores internos o de memoria).

Desde 12c, la **auditoría unificada** y el *alert log* cubren parte de estas necesidades sin código.

### 5.7. Triggers y excepciones: Oracle frente a PostgreSQL

| Aspecto | Oracle | PostgreSQL |
| --- | --- | --- |
| Estructura del trigger | Cuerpo en `CREATE TRIGGER` | Función de trigger + `CREATE TRIGGER` |
| Filas | `:NEW` / `:OLD` (sin `:` en `WHEN`) | `NEW` / `OLD` |
| Operación | `INSERTING`, `UPDATING('col')`, `DELETING` | `TG_OP` |
| `AFTER` por fila | Fila a fila, intercalado | Encolado hasta el final de la sentencia |
| Orden entre triggers | Sin garantía, salvo `FOLLOWS` / `PRECEDES` | Alfabético |
| Consultar la tabla modificada | `ORA-04091` (tabla mutante) | Permitido, con reglas de visibilidad |
| Procesamiento por conjuntos | Triggers compuestos | Tablas de transición |
| Claves foráneas como triggers | No | Sí (internos) |
| `TRUNCATE` | Trigger de sistema DDL (`ON SCHEMA`) | Trigger `TRUNCATE` sobre la tabla |
| Triggers de sistema | `LOGON`, `LOGOFF`, `STARTUP`, `SHUTDOWN`, `SERVERERROR`, DDL... | Triggers de eventos (DDL, `login` en 17+) |
| Ejecución múltiple por reinicio de sentencias | Posible en triggers `BEFORE` | No (no hay reinicio de sentencias) |
| Error de sentencia | Revierte la sentencia; la transacción sigue | Transacción abortada |
| Bloque con manejador | Sin subtransacción; no revierte el bloque | Subtransacción; revierte el bloque |
| Errores propios | `RAISE_APPLICATION_ERROR(-20000..-20999)` | `RAISE EXCEPTION ... USING ERRCODE` |
| Diagnóstico | `SQLCODE`, `SQLERRM`, `FORMAT_ERROR_BACKTRACE`, `UTL_CALL_STACK` | `SQLSTATE`, `SQLERRM`, `GET STACKED DIAGNOSTICS` |
| Registro persistente al revertir | Transacción autónoma | Conexión separada o log del servidor |

---

## 6. Ejemplos ilustrativos

### 6.1. Trigger `BEFORE` por fila para normalizar y validar

```sql
CREATE OR REPLACE TRIGGER ventas.trg_cliente_biu
BEFORE INSERT OR UPDATE ON ventas.cliente
FOR EACH ROW
BEGIN
    :NEW.correo := LOWER(TRIM(:NEW.correo));
    :NEW.documento := UPPER(REGEXP_REPLACE(:NEW.documento, '[^0-9A-Za-z]', ''));

    IF UPDATING THEN
        :NEW.fecha_modificacion := SYSTIMESTAMP;
        :NEW.modificado_por := SYS_CONTEXT('USERENV', 'SESSION_USER');
    END IF;

    IF :NEW.limite_credito < 0 THEN
        RAISE_APPLICATION_ERROR(-20100, 'El límite de crédito no puede ser negativo');
    END IF;
END;
/
```

- Modifica `:NEW` en un trigger `BEFORE` por fila (normalización y datos de modificación).
- `UPDATING` distingue el evento.
- La validación del límite sería mejor como restricción `CHECK (limite_credito >= 0)`: es más eficiente, declarativa y visible en el diccionario. Se incluye aquí para ilustrar `RAISE_APPLICATION_ERROR` en un trigger.

### 6.2. Trigger de auditoría con predicados condicionales

```sql
CREATE OR REPLACE TRIGGER ventas.trg_pedido_aud
AFTER INSERT OR UPDATE OR DELETE ON ventas.pedido
FOR EACH ROW
BEGIN
    INSERT INTO auditoria.pedido_cambio
        (pedido_id, operacion, estado_antes, estado_despues, total_antes, total_despues,
         usuario, cliente_id_app, momento)
    VALUES
        (COALESCE(:NEW.pedido_id, :OLD.pedido_id),
         CASE WHEN INSERTING THEN 'I' WHEN UPDATING THEN 'U' ELSE 'D' END,
         :OLD.estado, :NEW.estado, :OLD.total, :NEW.total,
         SYS_CONTEXT('USERENV', 'SESSION_USER'),
         SYS_CONTEXT('USERENV', 'CLIENT_IDENTIFIER'),       -- usuario final, si la aplicación lo fija
         SYSTIMESTAMP);
END;
/
```

El registro de auditoría se inserta **en la misma transacción** que el cambio: si la operación se revierte, el registro también. Es lo correcto para auditoría funcional (solo queda constancia de lo que realmente ocurrió). `CLIENT_IDENTIFIER` permite conocer al usuario final cuando la aplicación usa un pool de conexiones con una cuenta común ([S8D4](S8D4_PACKAGES.md), sección 4.4).

### 6.3. Trigger compuesto para evitar la tabla mutante

```sql
-- Regla: ningún empleado puede ganar más que su jefe
CREATE OR REPLACE TRIGGER rrhh.trg_empleado_salario
FOR INSERT OR UPDATE OF salario, jefe_id ON rrhh.empleado
COMPOUND TRIGGER
    g_ids SYS.ODCINUMBERLIST := SYS.ODCINUMBERLIST();   -- colección de tipo de esquema, consultable con TABLE()

    AFTER EACH ROW IS
    BEGIN
        g_ids.EXTEND;
        g_ids(g_ids.LAST) := :NEW.empleado_id;      -- solo se recogen claves: no se consulta la tabla
    END AFTER EACH ROW;

    AFTER STATEMENT IS
        v_conflictos PLS_INTEGER;
    BEGIN
        SELECT COUNT(*) INTO v_conflictos
        FROM   rrhh.empleado e
        JOIN   rrhh.empleado j ON j.empleado_id = e.jefe_id
        WHERE  e.salario > j.salario
        AND   (e.empleado_id IN (SELECT COLUMN_VALUE FROM TABLE(g_ids))
               OR j.empleado_id IN (SELECT COLUMN_VALUE FROM TABLE(g_ids)));

        IF v_conflictos > 0 THEN
            RAISE_APPLICATION_ERROR(-20200,
                'La operación deja ' || v_conflictos || ' empleado(s) con salario superior al de su jefe');
        END IF;
    END AFTER STATEMENT;
END trg_empleado_salario;
/
```

- La sección por fila solo **acumula** las claves afectadas; la consulta a `empleado` se hace en `AFTER STATEMENT`, cuando la tabla ya no muta.
- La validación cubre tanto a los empleados modificados como a los subordinados de los jefes modificados.
- Si la regla falla, `RAISE_APPLICATION_ERROR` aborta la sentencia completa.
- Para consultar la colección con `TABLE()` desde SQL, su tipo debe ser utilizable en SQL. Un tipo declarado localmente dentro del trigger no lo es; por eso se usa el tipo de esquema predefinido `SYS.ODCINUMBERLIST` (también valdría un tipo propio creado con `CREATE TYPE ... AS TABLE OF NUMBER`).
- Bajo concurrencia, dos transacciones podrían modificar a la vez un jefe y su subordinado sin ver los cambios de la otra ([S4D2](S4D2_INTEGRIDAD.md), sección 5.3); para una garantía estricta, habría que bloquear las filas implicadas.

### 6.4. Trigger de sistema para auditar y restringir DDL

```sql
CREATE OR REPLACE TRIGGER admin.trg_ddl_produccion
BEFORE DDL ON DATABASE
BEGIN
    IF ORA_DICT_OBJ_OWNER IN ('VENTAS', 'RRHH')
       AND ORA_SYSEVENT IN ('DROP', 'TRUNCATE')
       AND SYS_CONTEXT('USERENV', 'SESSION_USER') NOT IN ('DEPLOY_ADMIN') THEN
        RAISE_APPLICATION_ERROR(-20900,
            ORA_SYSEVENT || ' sobre ' || ORA_DICT_OBJ_OWNER || '.' || ORA_DICT_OBJ_NAME ||
            ' solo está permitido a la cuenta de despliegue');
    END IF;
END;
/
```

Impide que cualquier usuario distinto de la cuenta de despliegue ejecute `DROP` o `TRUNCATE` sobre los esquemas de negocio. Precauciones: los triggers sobre `DATABASE` afectan a **todo** el DDL de la instancia (incluido el de las herramientas de administración y los parches), por lo que deben probarse cuidadosamente, mantenerse simples y documentarse. La **auditoría unificada** es preferible para el simple **registro** del DDL.

### 6.5. Trigger `LOGON` con precauciones

```sql
CREATE OR REPLACE TRIGGER admin.trg_logon_app
AFTER LOGON ON DATABASE
BEGIN
    IF SYS_CONTEXT('USERENV', 'SESSION_USER') = 'APP_VENTAS' THEN
        EXECUTE IMMEDIATE q'[ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD HH24:MI:SS']';
        DBMS_APPLICATION_INFO.SET_MODULE('APP_VENTAS', NULL);
    END IF;
EXCEPTION
    WHEN OTHERS THEN
        NULL;     -- deliberado: un fallo aquí no debe impedir la conexión de la aplicación
END;
/
```

Un error **no capturado** en un trigger `LOGON` impediría conectarse a todos los usuarios afectados. Por eso este es uno de los pocos casos en los que capturar todo es defendible (idealmente registrando el error en una tabla con transacción autónoma). Los usuarios con `ADMINISTER DATABASE TRIGGER` (por ejemplo, los DBA) pueden conectarse aunque el trigger falle, lo que permite corregirlo. `q'[...]'` es la sintaxis de **comillas alternativas** de Oracle, que evita duplicar las comillas simples dentro del texto.

### 6.6. Manejo de excepciones en un procedimiento: capturar, traducir, registrar

```sql
CREATE OR REPLACE PROCEDURE ventas.transferir (
    p_origen  IN NUMBER,
    p_destino IN NUMBER,
    p_monto   IN NUMBER
) IS
    e_saldo_insuficiente EXCEPTION;
    v_saldo  ventas.cuenta.saldo%TYPE;
BEGIN
    SAVEPOINT inicio_transferencia;

    SELECT saldo INTO v_saldo
    FROM   ventas.cuenta
    WHERE  cuenta_id = p_origen
    FOR UPDATE;

    IF v_saldo < p_monto THEN
        RAISE e_saldo_insuficiente;
    END IF;

    UPDATE ventas.cuenta SET saldo = saldo - p_monto WHERE cuenta_id = p_origen;
    UPDATE ventas.cuenta SET saldo = saldo + p_monto WHERE cuenta_id = p_destino;
    IF SQL%ROWCOUNT = 0 THEN
        RAISE_APPLICATION_ERROR(-20302, 'Cuenta destino inexistente: ' || p_destino);
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        ROLLBACK TO inicio_transferencia;
        RAISE_APPLICATION_ERROR(-20301, 'Cuenta origen inexistente: ' || p_origen);
    WHEN e_saldo_insuficiente THEN
        ROLLBACK TO inicio_transferencia;
        RAISE_APPLICATION_ERROR(-20300,
            'Saldo insuficiente en ' || p_origen || ': ' || v_saldo || ' < ' || p_monto);
    WHEN OTHERS THEN
        ROLLBACK TO inicio_transferencia;
        util.log_error('TRANSFERIR', SQLCODE, SQLERRM, DBMS_UTILITY.FORMAT_ERROR_BACKTRACE);
        RAISE;
END transferir;
/
```

Qué ilustra:

- **`SAVEPOINT`** al principio y **`ROLLBACK TO`** en cada manejador: como en Oracle capturar una excepción **no** revierte el trabajo ya hecho, el procedimiento deshace explícitamente su parte sin afectar al resto de la transacción del llamante.
- Los errores de negocio se traducen a **errores de aplicación** con códigos y mensajes significativos para la aplicación.
- `WHEN OTHERS` registra el error con su **backtrace** (mediante un procedimiento con transacción autónoma, [S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 6.5) y lo **relanza**.
- El `RAISE_APPLICATION_ERROR` lanzado **dentro** de la sección ejecutable (`-20302`) no lo capturan los manejadores `NO_DATA_FOUND` ni `e_saldo_insuficiente`, pero sí `WHEN OTHERS`, que lo registra y relanza tras deshacer los cambios.

### 6.7. Capturar errores de Oracle por nombre

```sql
DECLARE
    e_fk_hijos EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_fk_hijos, -2292);     -- ORA-02292: child record found
BEGIN
    DELETE FROM ventas.cliente WHERE cliente_id = :id;
    COMMIT;
EXCEPTION
    WHEN e_fk_hijos THEN
        ROLLBACK;
        RAISE_APPLICATION_ERROR(-20400,
            'No se puede eliminar el cliente ' || :id || ': tiene pedidos asociados', TRUE);
END;
/
```

Con el tercer argumento `TRUE`, el error original (`ORA-02292` con el nombre de la restricción) se conserva en la pila, debajo del mensaje de negocio: la aplicación muestra el mensaje claro y el soporte técnico ve la causa exacta.

### 6.8. Inventario de triggers

```sql
SELECT owner, trigger_name, trigger_type, triggering_event,
       table_owner, table_name, base_object_type, status
FROM   dba_triggers
WHERE  owner NOT IN (SELECT username FROM dba_users WHERE oracle_maintained = 'Y')
ORDER  BY base_object_type, owner, table_name, trigger_name;
```

`BASE_OBJECT_TYPE` distingue los triggers de tablas (`TABLE`), vistas (`VIEW`), esquema (`SCHEMA`) y base de datos (`DATABASE`); `STATUS` muestra los desactivados. Los triggers sobre `DATABASE` (especialmente `LOGON` y `DDL`) merecen revisión prioritaria, por su alcance.

---

## 7. Enfoque profesional DBA

- **Inventariar y revisar los triggers:** propósito, tipo, estado, orden (`FOLLOWS`/`PRECEDES`), y existencia de alternativas declarativas (identidad, columnas virtuales, `CHECK`, auditoría unificada, Flashback Data Archive).
- **Controlar los triggers de sistema:** solo los imprescindibles, probados, simples y documentados; especial cuidado con `LOGON` y `DDL ON DATABASE`; conocer el procedimiento de recuperación (conexión con `ADMINISTER DATABASE TRIGGER`, desactivación del trigger).
- **Diagnosticar y resolver la tabla mutante** con triggers compuestos o con lógica en la API, nunca con transacciones autónomas.
- **Evitar efectos no transaccionales en triggers** (correo, HTTP, archivos, transacciones autónomas), por el reinicio de sentencias: usar colas dentro de la transacción.
- **Planificar las cargas** considerando qué métodos disparan triggers y cuáles no (ruta directa, SQL\*Loader directo, Data Pump), y desactivarlos de forma controlada cuando corresponda, sabiendo que en Oracle las claves foráneas son independientes de los triggers.
- **Definir con desarrollo las convenciones de excepciones:** rango de códigos `-20000..-20999` por área, paquete centralizado de errores, uso de `RAISE_APPLICATION_ERROR(..., TRUE)`, registro con `FORMAT_ERROR_BACKTRACE` en transacciones autónomas.
- **Revisar el manejo de excepciones** en busca de antipatrones (`WHEN OTHERS THEN NULL`, capturas sin `ROLLBACK` ni relanzamiento), apoyándose en las advertencias del compilador (`PLW-06009`).
- **Explicar las diferencias transaccionales** con PostgreSQL a los equipos que trabajan con ambos motores o que migran código: atomicidad por sentencia, ausencia de reversión automática al capturar, transacciones autónomas.
- **Usar el registro centralizado de errores** (trigger `SERVERERROR` acotado, auditoría unificada, *alert log*) para detectar errores recurrentes de las aplicaciones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Trigger por fila que consulta su propia tabla | `ORA-04091` (tabla mutante) | Trigger compuesto, trigger por sentencia o lógica en la API |
| Transacción autónoma para "evitar" la tabla mutante | Decisiones con datos que no incluyen la sentencia en curso | No usarla con ese fin |
| `COMMIT` en un trigger | `ORA-04092` | Que confirme quien inicia la transacción |
| Efectos externos en triggers `BEFORE` | Duplicados por reinicio de sentencias | Encolar en tablas o Advanced Queuing |
| Varios triggers del mismo tipo sin `FOLLOWS` | Orden de ejecución no garantizado | `FOLLOWS` / `PRECEDES`, o consolidar en uno |
| Trigger `LOGON` con errores no capturados | Usuarios sin poder conectarse | Manejadores robustos; recuperación con `ADMINISTER DATABASE TRIGGER` |
| Trigger `DDL ON DATABASE` complejo | Bloqueo de despliegues, parches y herramientas | Lógica mínima, pruebas, documentación |
| Triggers para claves sustitutas o valores por defecto | Código innecesario y más lento | Identidad, `DEFAULT`, columnas virtuales |
| `INSERT /*+ APPEND */` sobre tablas con triggers | La ruta directa se desactiva silenciosamente | Desactivar triggers de forma controlada si procede |
| SQL\*Loader directo o Data Pump directo | Triggers no ejecutados para las filas cargadas | Aplicar después la lógica que el trigger habría hecho |
| Excepción capturada sin `ROLLBACK` ni relanzamiento | Cambios parciales confirmados después | `SAVEPOINT` + `ROLLBACK TO`, o `RAISE` |
| `WHEN OTHERS THEN NULL` | Errores silenciados | Capturar errores concretos; relanzar |
| Excepciones de usuario hacia la aplicación | `ORA-06510` sin mensaje útil | `RAISE_APPLICATION_ERROR` |
| Registro de errores sin backtrace | Imposible localizar la línea del fallo | `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` o `UTL_CALL_STACK` |
| Registro de errores en la transacción principal | El registro se revierte con el error | Transacción autónoma |
| Excepciones en la sección declarativa | No las captura el manejador del mismo bloque | Inicializar en la sección ejecutable o capturar en el bloque exterior |
| Código migrado desde PostgreSQL que confía en la reversión automática del bloque | Cambios parciales que permanecen | Añadir `SAVEPOINT` y `ROLLBACK TO` explícitos |

---

## 9. Resumen conceptual

- Un **trigger** de Oracle es una unidad PL/SQL que se ejecuta automáticamente ante eventos DML, DDL o de la base de datos; su cuerpo se escribe directamente en `CREATE TRIGGER`.
- Los triggers DML pueden ser **`BEFORE`/`AFTER`**, **por fila/por sentencia**, con **`:NEW`/`:OLD`**, predicados **`INSERTING`/`UPDATING`/`DELETING`**, condición `WHEN` y `UPDATE OF`. Solo los `BEFORE` por fila pueden modificar `:NEW`.
- Orden: `BEFORE` por sentencia → por cada fila: `BEFORE` por fila, operación con restricciones, `AFTER` por fila → `AFTER` por sentencia. Entre triggers del mismo tipo no hay orden garantizado sin **`FOLLOWS`/`PRECEDES`**.
- Un trigger por fila **no puede consultar ni modificar** su tabla mientras muta (**`ORA-04091`**); los **triggers compuestos** (acumular por fila, procesar por sentencia) son la solución estándar.
- Los triggers **no pueden hacer `COMMIT`** (`ORA-04092`), salvo con transacciones autónomas, y no deben tener efectos externos, porque el **reinicio de sentencias** puede ejecutarlos más de una vez.
- Los **triggers de sistema** (DDL, `LOGON`, `STARTUP`, `SERVERERROR`...) son herramientas administrativas potentes y peligrosas; un error en un trigger `LOGON` impide las conexiones.
- En Oracle, las **claves foráneas no son triggers**: desactivar los triggers no desactiva la integridad referencial.
- Las **excepciones** pueden ser predefinidas (`NO_DATA_FOUND`, `TOO_MANY_ROWS`, `DUP_VAL_ON_INDEX`...), errores de Oracle con nombre asignado (`PRAGMA EXCEPTION_INIT`), de usuario (`RAISE`) o de aplicación (**`RAISE_APPLICATION_ERROR`**, códigos −20000 a −20999).
- Una excepción se busca en el bloque actual y se **propaga** hacia fuera si no se captura; las de la sección declarativa y las de los manejadores se propagan directamente al bloque exterior.
- En Oracle, un error revierte **solo la sentencia**; capturar una excepción **no revierte** el trabajo previo del bloque (se usa `SAVEPOINT` + `ROLLBACK TO`); una excepción no capturada revierte los cambios **de la llamada de nivel superior**. Es la diferencia más importante con PostgreSQL.
- El diagnóstico se apoya en `SQLCODE`, `SQLERRM`, **`FORMAT_ERROR_BACKTRACE`** y `UTL_CALL_STACK`, y el registro persistente en **transacciones autónomas**.
- El DBA inventaría y controla los triggers, previene los antipatrones de excepciones y define con desarrollo las convenciones de errores.

---

## Referencias y documentación oficial

- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Triggers](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-triggers.html)
- [Oracle Database 19c — PL/SQL Language Reference: CREATE TRIGGER Statement](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/CREATE-TRIGGER-statement.html)
- [Oracle Database 19c — PL/SQL Language Reference: Compound DML Triggers](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-triggers.html#GUID-D2A6EB41-EB97-4EE8-8C30-1CC5CBDB7C10)
- [Oracle Database 19c — PL/SQL Language Reference: Mutating-Table Restriction](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-triggers.html)
- [Oracle Database 19c — PL/SQL Language Reference: Event Attribute Functions](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-triggers.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Error Handling](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-error-handling.html)
- [Oracle Database 19c — PL/SQL Language Reference: Predefined Exceptions](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-error-handling.html#GUID-8C327B4A-71FA-4CFB-8BC9-4550A23734D6)
- [Oracle Database 19c — PL/SQL Language Reference: RAISE_APPLICATION_ERROR](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-error-handling.html)
- [Oracle Database 19c — PL/SQL Language Reference: EXCEPTION_INIT Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/EXCEPTION_INIT-pragma.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_UTILITY` (`FORMAT_ERROR_BACKTRACE`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_UTILITY.html)
- [Oracle Database 19c — PL/SQL Packages: `UTL_CALL_STACK`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/UTL_CALL_STACK.html)
- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (statement-level atomicity, write consistency)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Reference: `ALL_TRIGGERS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_TRIGGERS.html)
- [Oracle Database 19c — Security Guide: Introduction to Auditing (Unified Auditing)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/introduction-to-auditing.html)
- [Oracle Database 19c — Development Guide: Using Flashback Data Archive](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/flashback.html)
- [Oracle Database 19c — Error Messages](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/index.html)

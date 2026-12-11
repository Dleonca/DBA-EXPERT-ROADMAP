# Cursores

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** la sintaxis básica de los cursores en los lenguajes de procedimiento se presentó en días anteriores: en PL/pgSQL, los bucles `FOR` sobre consultas, los cursores ligados y no ligados y las operaciones `OPEN`/`FETCH`/`MOVE`/`CLOSE` ([S7D2](S7D2_PLPGSQL.md), sección 4.3); en PL/SQL, los cursores implícitos y sus atributos, los cursores explícitos, los bucles `FOR` de cursor y los `REF CURSOR` ([S8D1](S8D1_PLSQL_ORACLE.md), secciones 2.4 y 2.5; [S8D2](S8D2_BLOQUES_ANONIMOS.md), sección 6.4), y los cursores de paquete ([S8D4](S8D4_PACKAGES.md), sección 4.3). Este documento estudia el **cursor como concepto del motor**: su ciclo de vida (análisis, enlace, ejecución, obtención de filas), su **consistencia** (el resultado queda fijado al abrirlo), cómo se representan en cada motor (en **PostgreSQL**, **portales**, cursores SQL `DECLARE`, `SCROLL`, `WITH HOLD`, `pg_cursors` y `cursor_tuple_fraction`; en **Oracle**, áreas SQL privadas y **cursores compartidos** en la *library cache*, cursores padre e hijo, `OPEN_CURSORS`, la caché de cursores de sesión y de PL/SQL), los **cursores de actualización** (`FOR UPDATE`, `WHERE CURRENT OF`), la **obtención por lotes** entre el servidor y las aplicaciones (*fetch size*, *prefetch*, modos de fila única y por bloques), la devolución de resultados a las aplicaciones (`refcursor`, `SYS_REFCURSOR`, resultados implícitos), la paginación, y los problemas operativos: fugas de cursores, `ORA-01000`, `ORA-01002`, cursores retenidos y su relación con los pools de conexiones. El SQL dinámico con cursores se trata en [S12D3](S12D3_SQL_DINAMICO.md) y la obtención masiva (`BULK COLLECT`) en [S12D5](S12D5_BULK_PROCESSING.md). Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

Un **cursor** es la estructura con la que un motor de base de datos **ejecuta una consulta y entrega su resultado por partes**: en lugar de construir y enviar todas las filas de una vez, el motor mantiene el estado de la ejecución (el plan, la posición, la instantánea de datos) y el cliente **pide filas** a medida que las necesita.

En la práctica, **toda** consulta usa un cursor, aunque el programador no lo declare:

- Una aplicación Java que ejecuta un `SELECT` y recorre el `ResultSet` está leyendo de un cursor del servidor.
- Un bucle `FOR r IN (SELECT ...)` en PL/SQL o PL/pgSQL abre, recorre y cierra un cursor.
- Un `UPDATE` ejecutado desde PL/SQL usa el cursor implícito `SQL`.

Para un DBA, los cursores no son solo una construcción del lenguaje, sino un **recurso del servidor** con implicaciones de rendimiento y de estabilidad:

- En Oracle, el número de cursores abiertos por sesión está limitado (`OPEN_CURSORS`), y las aplicaciones que no cierran sus cursores acaban fallando con **`ORA-01000: maximum open cursors exceeded`**.
- La forma en que se **reutilizan** los cursores (análisis completo, análisis parcial, caché de cursores) determina buena parte del consumo de CPU y de la contención en la *library cache* de Oracle.
- El **tamaño de la obtención** (cuántas filas se piden en cada viaje de red) puede multiplicar o dividir el tiempo de una consulta que devuelve muchas filas.
- Un cliente que lee un resultado enorme **sin** cursor del servidor puede agotar su memoria; uno que mantiene abierto un cursor durante horas retiene la instantánea (horizonte de `VACUUM`, undo).
- Los cursores que sobreviven a la transacción (`WITH HOLD`) o a la llamada (`REF CURSOR`) interactúan con los pools de conexiones.

---

## 2. Fundamentos y conceptos

### 2.1. Ciclo de vida de un cursor

| Fase | Qué ocurre | PostgreSQL | Oracle |
| --- | --- | --- | --- |
| **Apertura / análisis** (*parse*) | Análisis sintáctico y semántico, reescritura, búsqueda de un plan existente o generación de uno nuevo | `Parse` (sentencia preparada) | *Parse*: búsqueda del cursor compartido en la *library cache* (análisis **parcial**) o creación (análisis **completo**, *hard parse*) |
| **Enlace** (*bind*) | Se asignan valores a los parámetros | `Bind` (crea un **portal**) | *Bind* |
| **Ejecución** | Se inicia la ejecución del plan; en consultas, se fija la **instantánea** | `Execute` | *Execute*: se fija el **SCN** de lectura consistente |
| **Obtención** (*fetch*) | El cliente pide lotes de filas; el motor avanza en el plan para producirlas | `Execute` con un número máximo de filas, o `FETCH` | *Fetch* (con tamaño de lote del cliente) |
| **Cierre** | Se liberan los recursos de la ejecución | `Close` del portal; fin de la transacción | *Close*; el cursor puede quedar en caché |

Para un DML (`INSERT`, `UPDATE`, `DELETE`), no hay fase de obtención (salvo `RETURNING`): la ejecución realiza todo el trabajo.

### 2.2. El resultado se fija al abrir

Una propiedad fundamental de los cursores en ambos motores: el conjunto de filas que devuelve un cursor corresponde a la **instantánea tomada al ejecutarlo**, aunque se lea durante minutos u horas ([S11D3](S11D3_MVCC.md)).

- Las filas insertadas, modificadas o borradas por **otras** transacciones después de abrir el cursor **no** se reflejan en él.
- En Oracle, las modificaciones de la **propia** transacción realizadas después de abrir el cursor tampoco: el cursor ve el SCN de apertura.
- En PostgreSQL, los cursores son siempre **insensibles** (*insensitive*) en el sentido del estándar SQL: las palabras clave `SENSITIVE`/`ASENSITIVE` no cambian este comportamiento.

Consecuencias:

| Consecuencia | PostgreSQL | Oracle |
| --- | --- | --- |
| Un cursor abierto durante mucho tiempo | Retiene el **horizonte** de limpieza de `VACUUM` mientras esté abierto | Necesita el **undo** desde su apertura: riesgo de **`ORA-01555`** |
| Modificar la tabla que se está recorriendo | El cursor no ve los cambios (no hay "bucles infinitos" por filas que se mueven) | Igual |

### 2.3. Tipos de cursor por quién los gestiona

| Tipo | Descripción | Ejemplos |
| --- | --- | --- |
| **Implícito** | Lo crea el motor o el lenguaje para cada sentencia | Cursor `SQL` de PL/SQL; cada sentencia estática de PL/pgSQL; cada `executeQuery` de JDBC |
| **Explícito** (declarado) | El programador lo declara, abre, recorre y cierra | `CURSOR c IS ...` en PL/SQL; `DECLARE c CURSOR FOR ...` en SQL de PostgreSQL |
| **Variable de cursor** | Referencia a un cursor abierto que puede pasarse entre programas o devolverse al cliente | `SYS_REFCURSOR` en Oracle; `refcursor` en PostgreSQL |
| **Cursor del servidor frente a resultado completo** | El cliente lee por partes desde el servidor, o recibe todo el resultado de una vez | `setFetchSize` en JDBC; `FETCH_COUNT` en `psql`; cursores con nombre en psycopg |

### 2.4. Cursores desplazables y retenidos

| Propiedad | Significado | PostgreSQL | Oracle |
| --- | --- | --- | --- |
| **Solo hacia delante** | `FETCH NEXT` únicamente | `NO SCROLL` (y por defecto cuando el plan no admite retroceder) | Comportamiento de los cursores del servidor |
| **Desplazable** (*scrollable*) | Permite `PRIOR`, `FIRST`, `LAST`, `ABSOLUTE n`, `RELATIVE n` | `DECLARE ... SCROLL CURSOR`; puede exigir materializar el resultado | Lo implementan los controladores en el cliente (por ejemplo, `ResultSet` desplazable en JDBC, que almacena filas en el cliente) |
| **Retenido** (*holdable*) | Sobrevive al `COMMIT` de la transacción que lo abrió | `DECLARE ... CURSOR WITH HOLD`: al confirmar, el resultado restante se **materializa** | Los cursores normales sobreviven al `COMMIT` (salvo `FOR UPDATE`; sección 3.5) |

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL: sentencias preparadas y portales

En el **protocolo extendido** de PostgreSQL, las fases del cursor tienen objetos propios:

| Objeto | Contenido | Vida |
| --- | --- | --- |
| **Sentencia preparada** | Consulta analizada (y, según el caso, plan genérico en caché) | Hasta el fin de la sesión o `DEALLOCATE` (las sentencias con nombre); la sentencia sin nombre se reemplaza en cada consulta |
| **Portal** | Sentencia preparada + valores de los parámetros + estado de ejecución (posición, instantánea) | Hasta el fin de la **transacción** (o `Close`), salvo los retenidos |

Un portal **es** un cursor. El mensaje `Execute` admite un **número máximo de filas**: si el cliente pide 1 000 filas, el servidor ejecuta el plan hasta producirlas, las envía y deja el portal **suspendido** (`PortalSuspended`) hasta el siguiente `Execute`. Los controladores usan este mecanismo para leer por partes (sección 3.6).

Los cursores **SQL** (`DECLARE nombre CURSOR FOR ...`, `FETCH`, `MOVE`, `CLOSE`) y los cursores de PL/pgSQL (`refcursor`) son portales **con nombre**, visibles en la vista **`pg_cursors`** (nombre, sentencia, `is_holdable`, `is_scrollable`, `is_binary`, `creation_time`).

### 3.2. PostgreSQL: planificación para cursores

Cuando una consulta se ejecuta a través de un cursor declarado, el optimizador no sabe si el cliente leerá todas las filas o solo las primeras. El parámetro **`cursor_tuple_fraction`** (0,1 por defecto) indica la fracción de filas que se espera leer:

- Con 0,1, el optimizador favorece planes de **arranque rápido** (por ejemplo, recorrer un índice en el orden del `ORDER BY` en lugar de ordenar todo el resultado), útiles si solo se leen las primeras filas.
- Si el cliente siempre lee **todo** el resultado, esos planes pueden ser peores que los de consulta normal; fijar `cursor_tuple_fraction = 1.0` hace que se planifique como una consulta completa.

Este parámetro afecta a los cursores declarados (SQL y PL/pgSQL `OPEN`), no a las consultas leídas por partes mediante `Execute` con límite de filas desde el protocolo.

### 3.3. PostgreSQL: cursores `WITH HOLD` y desplazables

| Característica | Implementación |
| --- | --- |
| `WITH HOLD` | Al confirmar la transacción, PostgreSQL **ejecuta el resto de la consulta** y guarda las filas pendientes en un almacén temporal (memoria hasta `work_mem` y después disco); el cursor sigue disponible en la sesión hasta `CLOSE` o el fin de la sesión. Por eso el `COMMIT` puede tardar si el resultado es grande |
| `WITH HOLD` y `FOR UPDATE` | Incompatibles |
| `SCROLL` | Si el plan no puede ejecutarse hacia atrás, PostgreSQL añade un nodo de **materialización**; un cursor `NO SCROLL` evita ese coste |
| Cursores en procedimientos con `COMMIT` | Los bucles `FOR` sobre consultas en procedimientos que confirman se convierten automáticamente en retenidos ([S7D3](S7D3_PROCEDIMIENTOS.md)) |

Un cursor `WITH HOLD` olvidado (la aplicación no lo cierra) ocupa espacio temporal durante toda la sesión; en pools de conexiones en modo transacción, además, queda en una conexión que usarán otros clientes.

### 3.4. Oracle: cursores compartidos y privados

En Oracle, un cursor tiene dos partes:

| Parte | Ubicación | Contenido | Compartida |
| --- | --- | --- | --- |
| **Cursor compartido** (área SQL compartida) | **Library cache** (*shared pool*) | Texto de la sentencia, árbol analizado, **plan de ejecución**, metadatos de dependencias | **Sí**, entre todas las sesiones que ejecutan la misma sentencia con el mismo entorno |
| **Área SQL privada** | Memoria de la sesión (UGA/PGA) | Valores de enlace, estado de la ejecución, posición del cursor, áreas de trabajo | **No** |

El cursor compartido se organiza en:

- **Cursor padre**: identificado por el **texto** de la sentencia (y su `SQL_ID`, un *hash* del texto).
- **Cursores hijo**: uno por cada combinación distinta de entorno que requiere un plan o tratamiento diferente (usuario o esquema distinto que resuelve a otros objetos, parámetros del optimizador distintos, tipos o longitudes de enlace muy distintos, **compartición adaptativa de cursores** por selectividad de los valores de enlace...). `V$SQL` tiene una fila por hijo; `V$SQL_SHARED_CURSOR` explica por qué no se reutilizó un hijo existente.

| Tipo de análisis | Situación | Coste |
| --- | --- | --- |
| **Análisis completo** (*hard parse*) | No existe un cursor compartido utilizable: hay que optimizar y crear uno | Alto: CPU del optimizador, *latches*/*mutex* de la *library cache* y del *shared pool* |
| **Análisis parcial** (*soft parse*) | Existe el cursor compartido; la sesión lo localiza y crea su área privada | Moderado: búsqueda en la *library cache* |
| **Sin análisis** (caché de cursores de sesión o cursor mantenido abierto) | La sesión ya tiene el cursor abierto o en su caché | Mínimo |

Las sentencias con **literales** en lugar de **variables de enlace** (`WHERE id = 4711`, `WHERE id = 4712`...) generan un cursor padre distinto por valor: análisis completos constantes, una *library cache* llena de cursores de un solo uso y contención. Es uno de los problemas de rendimiento más clásicos de Oracle ([S12D3](S12D3_SQL_DINAMICO.md)).

### 3.5. Oracle: límites y cachés de cursores

| Parámetro / mecanismo | Función |
| --- | --- |
| **`OPEN_CURSORS`** | Número máximo de cursores abiertos **simultáneamente por sesión** (por defecto 50 en 19c; en producción se fija habitualmente en varios cientos). Superarlo produce **`ORA-01000`** |
| **`SESSION_CACHED_CURSORS`** | Número de cursores **cerrados** que la sesión conserva en su caché para evitar incluso el análisis parcial cuando se vuelve a ejecutar la misma sentencia (por defecto 50 en 19c) |
| Caché de cursores de PL/SQL | Los cursores **estáticos** de PL/SQL que el programa cierra se mantienen abiertos en una caché (limitada también por `SESSION_CACHED_CURSORS`) para reutilizarlos en la siguiente ejecución; se cierran si la sesión necesita espacio para nuevos cursores |
| Caché de sentencias del controlador | JDBC (*implicit/explicit statement caching*), OCI y ODP.NET mantienen sentencias preparadas en el cliente para no volver a analizarlas |
| `V$OPEN_CURSOR` | Cursores abiertos y en caché por sesión; la columna `CURSOR_TYPE` (12c+) distingue los abiertos por el usuario, los de la caché de sesión, los de PL/SQL, etc. |
| Estadísticas | `opened cursors current`, `session cursor cache hits`, `session cursor cache count`, `parse count (total)`, `parse count (hard)` en `V$SYSSTAT`/`V$SESSTAT` |

Una proporción alta de `parse count (hard)` sobre `parse count (total)` indica falta de variables de enlace; una proporción baja de `session cursor cache hits` respecto a los análisis indica que la aplicación abre y cierra cursores constantemente sin aprovechar las cachés.

### 3.6. Obtención por lotes entre servidor y cliente

El número de filas que viaja en cada intercambio cliente-servidor determina el número de **viajes de ida y vuelta**:

```text
tiempo de obtención ≈ (filas / tamaño del lote) × latencia de red + tiempo de producir y transferir las filas
```

Con 1 000 000 de filas y 1 ms de latencia: lotes de 10 filas → 100 000 viajes ≈ 100 s solo de esperas de red; lotes de 1 000 → 1 000 viajes ≈ 1 s.

| Cliente | Comportamiento por defecto | Ajuste |
| --- | --- | --- |
| **libpq** (PostgreSQL), `psql` | Recibe y guarda **todo el resultado** en memoria del cliente antes de devolverlo | Modo de **fila única** (`PQsetSingleRowMode`), modo **por bloques** (`PQsetChunkedRowsMode`, 17+), cursores declarados; en `psql`, `\set FETCH_COUNT 1000` |
| **JDBC de PostgreSQL** | Carga **todo** el resultado en memoria | `setFetchSize(n)` **con autocommit desactivado** (usa un portal y `Execute` con límite); con autocommit activado se ignora |
| psycopg (Python) | Cursores normales: todo el resultado en el cliente | **Cursores con nombre** (del servidor) con `itersize` |
| **JDBC de Oracle** | Lotes pequeños (*row prefetch* de 10 filas) | `setFetchSize(n)` o propiedad `defaultRowPrefetch` |
| OCI, ODP.NET, python-oracledb | Lotes configurables (`FetchSize`, `arraysize`, `prefetchrows`) | Aumentar para resultados grandes |
| SQL*Plus / SQLcl | `ARRAYSIZE` 15 por defecto | `SET ARRAYSIZE 500` |
| **Bucle `FOR` de cursor en PL/SQL** | Con `PLSQL_OPTIMIZE_LEVEL` ≥ 2 (por defecto), obtiene internamente de **100 en 100** filas | Para más control, `BULK COLLECT ... LIMIT` ([S12D5](S12D5_BULK_PROCESSING.md)) |

Los dos extremos son problemáticos: en PostgreSQL, el comportamiento por defecto de varios controladores (todo el resultado en memoria) puede provocar **errores de memoria** en el cliente con resultados grandes; en Oracle, el tamaño de lote por defecto pequeño puede hacer que las consultas que devuelven muchas filas pasen la mayor parte del tiempo esperando a la red (evento `SQL*Net message from client` entre lotes).

### 3.7. Devolver resultados a las aplicaciones

| Mecanismo | PostgreSQL | Oracle |
| --- | --- | --- |
| Cursor devuelto por un subprograma | Función que devuelve `refcursor` (o varios con `SETOF refcursor`); el cliente lee con `FETCH ALL IN "nombre"` **en la misma transacción** | Procedimiento con parámetro `OUT SYS_REFCURSOR`; el controlador lo trata como un `ResultSet` |
| Resultados implícitos | — | `DBMS_SQL.RETURN_RESULT` (12c+): el procedimiento "publica" uno o varios cursores que el cliente recibe sin declararlos como parámetros (útil en migraciones desde otros motores) |
| Funciones de tabla | `RETURNS TABLE` / `SETOF` (materializadas en PL/pgSQL; [S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 3.2) | Funciones de tabla en tubería (`PIPELINED`; [S8D3](S8D3_PROCEDURES_FUNCTIONS.md)) |
| Expresiones de cursor | — | `CURSOR(subconsulta)` dentro de un `SELECT`: devuelve un cursor anidado por fila (resultados jerárquicos) |

Un `refcursor` en PostgreSQL **depende de la transacción**: si el controlador está en autocommit, la transacción termina al volver la función y el cursor ya no existe cuando el cliente intenta leerlo (`cursor "<unnamed portal 1>" does not exist`). Los controladores que soportan `refcursor` (JDBC de PostgreSQL) requieren autocommit desactivado.

---

## 4. Funcionamiento interno

### 4.1. Cursores de actualización

Un cursor declarado `FOR UPDATE` **bloquea las filas** de su resultado para que el programa pueda modificarlas con `WHERE CURRENT OF`:

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Momento del bloqueo | A medida que se **obtienen** las filas (las que no se lean no se bloquean) | Al **abrir** el cursor: Oracle identifica y bloquea **todas** las filas del resultado antes de devolver la primera |
| `WHERE CURRENT OF c` | Modifica la última fila obtenida (también en cursores sin `FOR UPDATE` si la consulta es simple y actualizable) | Modifica la última fila obtenida; requiere `FOR UPDATE` |
| Opciones | `NOWAIT`, `SKIP LOCKED`, `FOR NO KEY UPDATE`, `FOR SHARE`... ([S11D5](S11D5_LOCKS_DEADLOCKS.md)) | `NOWAIT`, `WAIT n`, `SKIP LOCKED`, `FOR UPDATE OF columna` (qué tablas bloquear en una unión) |
| `COMMIT` mientras está abierto | El cursor deja de existir (salvo en procedimientos, que no admiten cursores `FOR UPDATE` retenidos) | Los bloqueos se liberan y el siguiente `FETCH` falla con **`ORA-01002: fetch out of sequence`** |

El patrón "abrir un cursor `FOR UPDATE`, recorrerlo y modificar fila a fila con `WHERE CURRENT OF`" es correcto, pero casi siempre más lento que una sentencia `UPDATE` sobre el conjunto; se justifica cuando cada fila requiere lógica compleja que no puede expresarse en SQL.

### 4.2. Confirmar mientras se recorre un cursor (*fetch across commit*)

Un proceso que recorre un cursor grande y confirma cada N filas:

| Motor | Comportamiento |
| --- | --- |
| **Oracle** | El cursor sigue abierto tras el `COMMIT` (si no es `FOR UPDATE`), pero sigue necesitando el undo desde su **apertura**. Al confirmar, el proceso libera undo que puede reutilizarse, incluido el que su propio cursor necesitará para reconstruir bloques que el mismo proceso modificó: riesgo elevado de **`ORA-01555`**. Patrón recomendado: procesar por **lotes con cursores nuevos** (cada lote abre un cursor que selecciona las siguientes N filas pendientes) |
| **PostgreSQL** | En una función, el `COMMIT` no está permitido. En un procedimiento, el bucle `FOR` se convierte en un cursor retenido y el resto del resultado se **materializa** en el primer `COMMIT` (el cursor sigue viendo la instantánea original). En SQL, un cursor `WITH HOLD` se comporta igual. La instantánea original no retiene el horizonte de `VACUUM` una vez materializada |

### 4.3. Cursores y el plan de ejecución

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Reutilización de planes | Planes en caché por **sesión** (sentencias preparadas, PL/pgSQL); planes personalizados o genéricos ([S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 3.3) | Planes **compartidos entre sesiones** en la *library cache* |
| Valores de enlace y selectividad | Planes personalizados con los valores concretos durante las primeras ejecuciones | *Bind peeking* en el análisis completo; **compartición adaptativa de cursores** (crea hijos con planes distintos para rangos de selectividad) |
| Invalidación | Al cambiar los objetos referenciados o sus estadísticas (en la siguiente ejecución) | Cursores **invalidados** por DDL o nuevas estadísticas (con invalidación diferida por defecto tras `DBMS_STATS`) |
| Visibilidad | `pg_stat_statements` (por sentencia normalizada), `pg_prepared_statements` (de la sesión) | `V$SQL`, `V$SQLAREA`, `V$SQL_PLAN`, `V$SQL_SHARED_CURSOR` |

La gestión del plan de los cursores, las estadísticas y la estabilidad de los planes se estudian en el bloque de SQL *tuning* (Semana 13).

### 4.4. Paginación: cursores frente a consultas por clave

Para presentar resultados por páginas (aplicaciones web, APIs), mantener un cursor abierto entre peticiones **no** es viable: cada petición puede ir a una conexión distinta del pool y el cursor retendría la instantánea indefinidamente. Alternativas:

| Técnica | Funcionamiento | Valoración |
| --- | --- | --- |
| `OFFSET n LIMIT m` / `OFFSET n ROWS FETCH NEXT m ROWS ONLY` | Salta n filas en cada página | Sencilla, pero el coste crece con n (hay que producir y descartar las n filas) y es inestable si cambian los datos entre páginas |
| **Paginación por clave** (*keyset*, "búsqueda por el último valor") | `WHERE (fecha, id) < (:ultima_fecha, :ultimo_id) ORDER BY fecha DESC, id DESC LIMIT m` | Coste constante con un índice adecuado; estable ante inserciones; no permite saltar a la página N directamente |
| Cursor del servidor | Solo dentro de una misma sesión y transacción (exportaciones, procesos por lotes) | Adecuado para recorrer un resultado completo, no para navegación interactiva |

---

## 5. Conceptos técnicos importantes

### 5.1. Fugas de cursores y `ORA-01000`

Una **fuga de cursores** se produce cuando la aplicación abre cursores (sentencias, `ResultSet`, `REF CURSOR` recibidos) y **no los cierra**. En Oracle, el contador de cursores abiertos de la sesión crece hasta `OPEN_CURSORS` y la siguiente apertura falla con `ORA-01000`. Con pools de conexiones, las conexiones viven indefinidamente y la fuga se acumula hasta afectar a todas.

| Causa | Corrección |
| --- | --- |
| `Statement`/`ResultSet` sin cerrar en caminos de error | *try-with-resources* (Java), `using` (.NET), gestores de contexto (Python) |
| `REF CURSOR` devueltos por procedimientos que el cliente no consume ni cierra | Cerrar el `ResultSet` correspondiente |
| Cursores explícitos en PL/SQL sin `CLOSE` en el manejador de excepciones | Bucles `FOR` (cierran automáticamente) o `CLOSE` en todos los caminos |
| Caché de sentencias del controlador mayor que `OPEN_CURSORS` | Ajustar ambas de forma coherente |

Subir `OPEN_CURSORS` es razonable si el número legítimo de cursores lo requiere (aplicaciones con cachés de sentencias grandes), pero **no corrige** una fuga: solo retrasa el error.

En PostgreSQL no hay un límite equivalente por sesión, pero los portales con nombre y los cursores `WITH HOLD` olvidados consumen memoria y espacio temporal, y los no retenidos se liberan al terminar la transacción.

### 5.2. Cursores abiertos y la instantánea

Un cursor abierto mantiene viva su instantánea:

- En PostgreSQL, una sesión que deja un cursor (no retenido) abierto en una transacción larga, o un cliente que lee muy despacio un resultado grande, aparece en `pg_stat_activity` con un `backend_xmin` antiguo y retiene el horizonte de `VACUUM` ([S11D3](S11D3_MVCC.md), sección 3.2).
- En Oracle, la duración de la lectura del cursor debe ser menor que la retención efectiva del undo; un informe que se lee "por páginas" durante una hora con un único cursor puede acabar en `ORA-01555`.

Leer **rápido** (lotes grandes, sin procesamiento lento entre lotes) y **cerrar** en cuanto se termina reduce ambos problemas.

### 5.3. Cursores y pools de conexiones

| Situación | Problema |
| --- | --- |
| PgBouncer en modo transacción con cursores `WITH HOLD` | El cursor queda en una conexión del servidor que otro cliente reutiliza; el cliente original no puede volver a encontrarlo |
| `refcursor` con autocommit | El cursor desaparece al terminar la transacción implícita |
| Lectura por partes con `setFetchSize` en PostgreSQL | Requiere una transacción abierta durante toda la lectura (modo transacción del pool: la conexión queda asignada durante toda la lectura) |
| Fugas de cursores con pools en Oracle | Acumulación de cursores abiertos en conexiones de larga vida hasta `ORA-01000` |
| Caché de sentencias en el cliente con DRCP u otros pools del servidor | La caché debe ser coherente con la reutilización de las conexiones |

### 5.4. Cuándo usar cursores explícitos

| Situación | Recomendación |
| --- | --- |
| Procesar un conjunto aplicando la misma transformación | **Una sentencia SQL** sobre el conjunto (sin cursor explícito) |
| Recorrer un resultado en PL/SQL o PL/pgSQL con lógica por fila | Bucle `FOR` (implícito; cierra solo) |
| Procesar muchas filas en lotes con control del tamaño | `BULK COLLECT ... LIMIT` en PL/SQL; lotes con consultas por clave en PL/pgSQL ([S12D5](S12D5_BULK_PROCESSING.md)) |
| Leer un resultado enorme desde una aplicación | Cursor del servidor con tamaño de lote adecuado |
| Devolver un resultado a la aplicación desde un procedimiento | `SYS_REFCURSOR` en Oracle; en PostgreSQL, preferiblemente una función de tabla o una consulta directa, o `refcursor` dentro de una transacción |
| Modificar fila a fila con lógica compleja | `FOR UPDATE` + `WHERE CURRENT OF` (o, mejor, actualizaciones por lotes) |
| Recorrer el resultado varias veces o hacia atrás | Cursor desplazable (con su coste de materialización) |

---

## 6. Ejemplos ilustrativos

### 6.1. Cursor SQL en PostgreSQL para una exportación

```sql
BEGIN;
DECLARE c_export NO SCROLL CURSOR FOR
    SELECT pedido_id, cliente_id, fecha, total
    FROM   pedido
    WHERE  fecha >= DATE '2026-01-01'
    ORDER  BY pedido_id;

FETCH FORWARD 10000 FROM c_export;     -- primer lote
FETCH FORWARD 10000 FROM c_export;     -- segundo lote
-- ...hasta que FETCH devuelva 0 filas
CLOSE c_export;
COMMIT;
```

```sql
-- Desde otra sesión, o desde la misma, durante la exportación
SELECT name, is_holdable, is_scrollable, creation_time, left(statement, 60)
FROM   pg_cursors;
```

Toda la exportación ve los datos tal como estaban al ejecutar `DECLARE`; la transacción abierta retiene el horizonte de `VACUUM` mientras dure.

### 6.2. Lectura por partes desde `psql` y desde JDBC (PostgreSQL)

```text
-- psql: sin FETCH_COUNT, el cliente carga todo el resultado antes de mostrar nada
\set FETCH_COUNT 5000
SELECT * FROM movimiento_contable WHERE ejercicio = 2025;
```

```java
// JDBC de PostgreSQL: setFetchSize solo tiene efecto con autocommit desactivado
conn.setAutoCommit(false);
try (PreparedStatement ps = conn.prepareStatement(
        "SELECT * FROM movimiento_contable WHERE ejercicio = ?")) {
    ps.setFetchSize(5000);
    ps.setInt(1, 2025);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) { /* procesar */ }
    }
}
conn.commit();
```

Sin `setFetchSize` (o con autocommit activado), el controlador intentaría cargar millones de filas en la memoria del proceso Java.

### 6.3. Tamaño de lote en Oracle

```sql
-- SQL*Plus / SQLcl
SET ARRAYSIZE 15
SET AUTOTRACE TRACEONLY STATISTICS
SELECT * FROM movimiento_contable WHERE ejercicio = 2025;
--   66 668  SQL*Net roundtrips to/from client       (≈ 1 000 000 filas / 15)

SET ARRAYSIZE 1000
SELECT * FROM movimiento_contable WHERE ejercicio = 2025;
--   1 001   SQL*Net roundtrips to/from client
```

```java
// JDBC de Oracle: el prefetch por defecto es de 10 filas
ps.setFetchSize(1000);
```

Cifras ilustrativas: el número de viajes de red se divide entre el tamaño del lote, y con él el tiempo de espera de red. Además, con lotes mayores, Oracle suele visitar menos veces los mismos bloques (menos `consistent gets`).

### 6.4. Diagnóstico de `ORA-01000` (Oracle)

```sql
-- Sesiones con más cursores abiertos frente al límite
SELECT s.sid, s.username, s.program, st.value AS cursores_abiertos,
       (SELECT value FROM v$parameter WHERE name = 'open_cursors') AS limite
FROM   v$sesstat st
JOIN   v$statname n ON n.statistic# = st.statistic# AND n.name = 'opened cursors current'
JOIN   v$session s  ON s.sid = st.sid
WHERE  s.username IS NOT NULL
ORDER  BY st.value DESC
FETCH FIRST 10 ROWS ONLY;

-- Qué sentencias acumulan cursores abiertos en una sesión sospechosa
SELECT cursor_type, sql_id, COUNT(*) AS veces, MAX(sql_text) AS texto
FROM   v$open_cursor
WHERE  sid = :sid
GROUP  BY cursor_type, sql_id
ORDER  BY veces DESC
FETCH FIRST 10 ROWS ONLY;
```

Si una misma sentencia aparece cientos de veces como `OPEN` (no en caché) en una sesión, la aplicación la abre repetidamente sin cerrarla: es una fuga. Los cursores de tipo `SESSION CURSOR CACHED` o `PL/SQL CURSOR CACHED` son cachés legítimas.

### 6.5. Análisis completos y uso de la caché de cursores (Oracle)

```sql
SELECT name, value
FROM   v$sysstat
WHERE  name IN ('parse count (total)', 'parse count (hard)', 'execute count',
                'session cursor cache hits', 'opened cursors cumulative');

-- Sentencias "iguales salvo los literales": candidatas a variables de enlace
SELECT force_matching_signature, COUNT(*) AS cursores, MAX(sql_text) AS ejemplo
FROM   v$sql
WHERE  force_matching_signature <> 0
GROUP  BY force_matching_signature
HAVING COUNT(*) > 100
ORDER  BY cursores DESC;

-- Por qué una sentencia tiene muchos cursores hijo
SELECT * FROM v$sql_shared_cursor WHERE sql_id = :sql_id;
```

Muchas sentencias con la misma `FORCE_MATCHING_SIGNATURE` indican que la aplicación concatena literales en lugar de usar variables de enlace ([S12D3](S12D3_SQL_DINAMICO.md)).

### 6.6. Cursor de actualización en PL/SQL

```sql
DECLARE
    CURSOR c_pend IS
        SELECT pedido_id, total, cliente_id
        FROM   pedido
        WHERE  estado = 'PENDIENTE' AND region = 'NORTE'
        FOR UPDATE OF estado SKIP LOCKED;
BEGIN
    FOR r IN c_pend LOOP
        IF evaluar_riesgo(r.cliente_id, r.total) = 'ALTO' THEN
            UPDATE pedido SET estado = 'REVISION' WHERE CURRENT OF c_pend;
        ELSE
            UPDATE pedido SET estado = 'APROBADO' WHERE CURRENT OF c_pend;
        END IF;
    END LOOP;
    COMMIT;      -- después de cerrar el cursor; un COMMIT dentro del bucle provocaría ORA-01002
END;
/
```

Con `SKIP LOCKED`, varias instancias del proceso pueden ejecutarse en paralelo sin esperar unas a otras: cada una procesa las filas que logra bloquear al abrir el cursor.

### 6.7. Procedimiento que devuelve un cursor a la aplicación

```sql
-- Oracle
CREATE OR REPLACE PROCEDURE ventas.pedidos_cliente(
    p_cliente IN  NUMBER,
    p_result  OUT SYS_REFCURSOR) AS
BEGIN
    OPEN p_result FOR
        SELECT pedido_id, fecha, total FROM pedido
        WHERE  cliente_id = p_cliente ORDER BY fecha DESC;
END;
/
```

```sql
-- PostgreSQL: el cursor solo existe dentro de la transacción
CREATE OR REPLACE FUNCTION ventas.pedidos_cliente(p_cliente bigint)
RETURNS refcursor LANGUAGE plpgsql AS $$
DECLARE c refcursor := 'pedidos_cliente_cur';
BEGIN
    OPEN c FOR SELECT pedido_id, fecha, total FROM pedido
               WHERE cliente_id = p_cliente ORDER BY fecha DESC;
    RETURN c;
END;
$$;

BEGIN;
SELECT ventas.pedidos_cliente(4711);
FETCH 50 FROM pedidos_cliente_cur;
CLOSE pedidos_cliente_cur;
COMMIT;
```

En PostgreSQL, salvo que se necesite realmente leer por partes, una función `RETURNS TABLE` o una consulta directa es más sencilla para la aplicación y compatible con autocommit y con cualquier modo de pool.

### 6.8. Resultados implícitos (Oracle 12c+)

```sql
CREATE OR REPLACE PROCEDURE ventas.resumen_cliente(p_cliente IN NUMBER) AS
    c1 SYS_REFCURSOR;
    c2 SYS_REFCURSOR;
BEGIN
    OPEN c1 FOR SELECT nombre, limite_credito FROM cliente WHERE cliente_id = p_cliente;
    DBMS_SQL.RETURN_RESULT(c1);
    OPEN c2 FOR SELECT pedido_id, total FROM pedido WHERE cliente_id = p_cliente;
    DBMS_SQL.RETURN_RESULT(c2);
END;
/
-- En SQL*Plus/SQLcl, EXEC ventas.resumen_cliente(4711) muestra ambos resultados;
-- los controladores recuperan los resultados implícitos con su API específica (getMoreResults en JDBC).
```

### 6.9. Paginación por clave

```sql
-- Primera página
SELECT pedido_id, fecha, total
FROM   pedido
WHERE  cliente_id = :cliente
ORDER  BY fecha DESC, pedido_id DESC
FETCH FIRST 50 ROWS ONLY;

-- Página siguiente: a partir de la última fila mostrada (fecha y id de la fila 50)
SELECT pedido_id, fecha, total
FROM   pedido
WHERE  cliente_id = :cliente
AND    (fecha, pedido_id) < (:ultima_fecha, :ultimo_id)      -- comparación de filas en PostgreSQL
ORDER  BY fecha DESC, pedido_id DESC
FETCH FIRST 50 ROWS ONLY;
```

Con un índice sobre `(cliente_id, fecha DESC, pedido_id DESC)`, cada página cuesta lo mismo, sea la primera o la milésima. En Oracle, la comparación de filas se escribe como `fecha < :ultima_fecha OR (fecha = :ultima_fecha AND pedido_id < :ultimo_id)`.

---

## 7. Enfoque profesional DBA

- **Entender el cursor como recurso del servidor** con un ciclo de vida (análisis, enlace, ejecución, obtención, cierre) y una instantánea fijada al abrirlo.
- **En Oracle, vigilar los cursores**: `OPEN_CURSORS` adecuado, `SESSION_CACHED_CURSORS` para reducir análisis, proporción de análisis completos, cursores hijo excesivos (`V$SQL_SHARED_CURSOR`), y diagnóstico de fugas con `V$OPEN_CURSOR` antes de subir límites.
- **Promover las variables de enlace** y la reutilización de sentencias preparadas (cachés de sentencias de los controladores).
- **Ajustar la obtención por lotes**: `setFetchSize`/`ARRAYSIZE`/`prefetchrows` en Oracle para resultados grandes; cursores del servidor, `FETCH_COUNT` y `setFetchSize` con autocommit desactivado en PostgreSQL para no agotar la memoria del cliente.
- **Revisar los cursores de larga duración**: transacciones con cursores abiertos que retienen el horizonte de `VACUUM` o necesitan undo antiguo; cursores `WITH HOLD` olvidados.
- **Evitar el *fetch across commit*** en Oracle y diseñar los procesos por lotes con cursores nuevos por lote.
- **Asesorar sobre la devolución de resultados** (`SYS_REFCURSOR`, resultados implícitos, `refcursor` en transacción, funciones de tabla) y sobre la **paginación por clave** en lugar de `OFFSET` grande o cursores entre peticiones.
- **Considerar los pools de conexiones** al usar cursores retenidos, `refcursor` y lectura por partes.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Aplicación que no cierra sentencias o `ResultSet` | `ORA-01000` tras horas o días | Cierre garantizado (*try-with-resources*); diagnóstico con `V$OPEN_CURSOR` |
| Subir `OPEN_CURSORS` para "resolver" `ORA-01000` | La fuga continúa | Corregir la aplicación |
| Literales en lugar de variables de enlace | Análisis completos, *library cache* saturada | Variables de enlace |
| Muchos cursores hijo por sentencia | Consumo de *shared pool*, contención | Analizar `V$SQL_SHARED_CURSOR` |
| `ARRAYSIZE`/*prefetch* pequeño con resultados grandes (Oracle) | Tiempo dominado por viajes de red | Lotes de cientos o miles de filas |
| Controladores de PostgreSQL que cargan todo el resultado | Agotamiento de memoria en el cliente | Cursor del servidor, `setFetchSize` con autocommit desactivado, `FETCH_COUNT` |
| `setFetchSize` con autocommit activado (JDBC de PostgreSQL) | Se ignora sin aviso | Desactivar autocommit |
| Cursor abierto en una transacción larga | Horizonte de `VACUUM` retenido; `ORA-01555` | Leer rápido y cerrar |
| `COMMIT` dentro de un bucle sobre un cursor `FOR UPDATE` (Oracle) | `ORA-01002` | Confirmar tras cerrar el cursor o procesar por lotes |
| *Fetch across commit* en Oracle | `ORA-01555` | Cursores nuevos por lote |
| Cursores `WITH HOLD` grandes | `COMMIT` lento (materialización), espacio temporal | Cerrar en cuanto se termine; considerar alternativas |
| `refcursor` con autocommit | El cursor no existe al leerlo | Transacción explícita o función de tabla |
| Cursores retenidos con PgBouncer en modo transacción | Cursores perdidos o compartidos | Modo sesión o diseño sin cursores retenidos |
| `cursor_tuple_fraction` por defecto con clientes que leen todo | Planes de arranque rápido ineficientes | `cursor_tuple_fraction = 1.0` donde corresponda |
| Paginación con `OFFSET` grande | Coste creciente por página | Paginación por clave |
| Cursores `SCROLL` innecesarios | Materialización del resultado | `NO SCROLL` |

---

## 9. Resumen conceptual

- Un **cursor** es la estructura con la que el motor ejecuta una consulta y entrega su resultado **por partes**; toda consulta usa uno, implícito o explícito. Su ciclo de vida es **análisis, enlace, ejecución, obtención y cierre**.
- El resultado de un cursor queda **fijado al ejecutarlo** (instantánea o SCN): no ve cambios posteriores; un cursor abierto mucho tiempo retiene el horizonte de **`VACUUM`** (PostgreSQL) o necesita **undo** antiguo (`ORA-01555` en Oracle).
- **PostgreSQL** representa los cursores como **portales** del protocolo extendido; los cursores SQL (`DECLARE`, `FETCH`, `MOVE`, `CLOSE`) y los `refcursor` son portales con nombre (`pg_cursors`). Son siempre **insensibles**; `SCROLL` puede exigir materializar; **`WITH HOLD`** materializa el resto al confirmar; `cursor_tuple_fraction` orienta la planificación.
- **Oracle** separa el **cursor compartido** (en la *library cache*: padre por texto, hijos por entorno) del **área SQL privada** de la sesión; distingue análisis **completo**, **parcial** y sin análisis (caché de cursores de sesión y de PL/SQL); `OPEN_CURSORS` limita los cursores abiertos por sesión (`ORA-01000`).
- Los cursores **`FOR UPDATE`** bloquean filas (al obtenerlas en PostgreSQL; todas al abrir en Oracle) y permiten `WHERE CURRENT OF`; en Oracle, confirmar con el cursor abierto produce **`ORA-01002`**, y el *fetch across commit* aumenta el riesgo de `ORA-01555`.
- El **tamaño de lote** de obtención determina los viajes de red: los controladores de Oracle usan lotes pequeños por defecto; varios controladores de PostgreSQL cargan **todo el resultado** salvo que se use un cursor del servidor (`setFetchSize` con autocommit desactivado, `FETCH_COUNT`, cursores con nombre).
- Los resultados se devuelven a las aplicaciones con **`SYS_REFCURSOR`**, **resultados implícitos** (`DBMS_SQL.RETURN_RESULT`) o, en PostgreSQL, `refcursor` **dentro de una transacción** o funciones de tabla.
- Las **fugas de cursores**, los cursores retenidos con pools en modo transacción y la paginación con cursores entre peticiones son problemas operativos frecuentes; para la navegación por páginas, la **paginación por clave** es la técnica adecuada.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — DECLARE (cursores SQL, `SCROLL`, `WITH HOLD`, sensibilidad)](https://www.postgresql.org/docs/current/sql-declare.html)
- [PostgreSQL — FETCH](https://www.postgresql.org/docs/current/sql-fetch.html)
- [PostgreSQL — PL/pgSQL: Cursors](https://www.postgresql.org/docs/current/plpgsql-cursors.html)
- [PostgreSQL — `pg_cursors`](https://www.postgresql.org/docs/current/view-pg-cursors.html)
- [PostgreSQL — Frontend/Backend Protocol: Extended Query (portales, `Execute` con límite de filas)](https://www.postgresql.org/docs/current/protocol-flow.html#PROTOCOL-FLOW-EXT-QUERY)
- [PostgreSQL — Query Planning: `cursor_tuple_fraction`](https://www.postgresql.org/docs/current/runtime-config-query.html#GUC-CURSOR-TUPLE-FRACTION)
- [PostgreSQL — libpq: Retrieving Query Results in Chunks / Single-Row Mode](https://www.postgresql.org/docs/current/libpq-single-row-mode.html)
- [PostgreSQL — psql (`FETCH_COUNT`)](https://www.postgresql.org/docs/current/app-psql.html)
- [PostgreSQL JDBC Driver — Getting results based on a cursor](https://jdbc.postgresql.org/documentation/query/#getting-results-based-on-a-cursor)
- [psycopg 3 — Server-side cursors](https://www.psycopg.org/psycopg3/docs/advanced/cursors.html)

### Oracle Database

- [Oracle Database 19c — Concepts: Shared SQL Areas and Private SQL Areas](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
- [Oracle Database 19c — SQL Tuning Guide: SQL Processing (análisis completo y parcial) y Cursor Sharing](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
- [Oracle Database 19c — PL/SQL Language Reference: Cursors Overview, Cursor Variables, Cursor Expressions](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/static-sql.html)
- [Oracle Database 19c — Reference: `OPEN_CURSORS`, `SESSION_CACHED_CURSORS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Reference: `V$OPEN_CURSOR`, `V$SQL`, `V$SQL_SHARED_CURSOR`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_SQL.RETURN_RESULT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SQL.html)
- [Oracle Database 19c — JDBC Developer's Guide: Oracle Row Prefetching y Statement Caching](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/)
- [Oracle Database 19c — Error Messages: ORA-01000, ORA-01002](https://docs.oracle.com/en/database/oracle/oracle-database/19/errmg/)

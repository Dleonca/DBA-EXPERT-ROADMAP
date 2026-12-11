# PL/SQL avanzado

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** la Semana 8 cubrió los fundamentos de PL/SQL: arquitectura, tipos, colecciones y sus métodos, compilación interpretada y nativa, dependencias, compilación condicional, advertencias ([S8D1](S8D1_PLSQL_ORACLE.md)); bloques anónimos ([S8D2](S8D2_BLOQUES_ANONIMOS.md)); procedimientos y funciones, derechos del propietario y del invocador, `ACCESSIBLE BY`, transacciones autónomas, reglas de pureza, `DETERMINISTIC`, caché de resultados, funciones *pipelined* y macros SQL ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md)); paquetes, estado y `ORA-04068` ([S8D4](S8D4_PACKAGES.md)); y disparadores y excepciones ([S8D5](S8D5_TRIGGERS_EXCEPCIONES.md)). Este documento aborda PL/SQL **a escala profesional**: el **optimizador del compilador** (`PLSQL_OPTIMIZE_LEVEL`, integración de subprogramas, `NOCOPY`, `PRAGMA UDF`, funciones en la cláusula `WITH`, transpilación a SQL en 23ai), el **uso de memoria** de las colecciones y sus límites, los **tipos de objeto**, la API de **JSON** y los **LOB** temporales; el procesamiento **asíncrono** (`DBMS_SCHEDULER`, colas de Advanced Queuing y *Transactional Event Queues*, `DBMS_PIPE`/`DBMS_ALERT`); el acceso a recursos externos (`UTL_HTTP`, `UTL_FILE` y las **ACL de red**); la **redefinición basada en ediciones** (EBR) para actualizar aplicaciones sin interrupción; y el **ciclo de calidad**: PL/Scope, perfiladores (`DBMS_HPROF`), cobertura de código, `UTL_CALL_STACK`, `PRAGMA DEPRECATE` y pruebas con utPLSQL. Los cursores y el SQL dinámico se estudiaron en [S12D2](S12D2_CURSORES.md) y [S12D3](S12D3_SQL_DINAMICO.md); el procesamiento masivo (`BULK COLLECT`, `FORALL`, `DBMS_PARALLEL_EXECUTE`) se estudia en [S12D5](S12D5_BULK_PROCESSING.md); el equivalente en PostgreSQL, en [S12D1](S12D1_PLPGSQL_AVANZADO.md). Motor de referencia: **Oracle Database** 19c y 23ai/26ai, con comparaciones puntuales con PostgreSQL.

---

## 1. Introducción

En muchas organizaciones, PL/SQL contiene una parte esencial de la lógica de negocio: cientos de paquetes, millones de líneas, procesos nocturnos, integraciones y API consumidas por las aplicaciones. Mantener ese código en producción plantea problemas que van más allá de la sintaxis:

- **Rendimiento**: cómo optimiza el compilador, cuándo copia parámetros grandes, cuánto cuesta llamar a PL/SQL desde SQL.
- **Memoria**: colecciones de millones de elementos que agotan la PGA de la sesión o del servidor.
- **Integración**: comunicación asíncrona entre procesos, llamadas a servicios web, archivos, colas de mensajes.
- **Despliegues sin interrupción**: cambiar paquetes usados continuamente por cientos de sesiones sin provocar esperas ni `ORA-04068`.
- **Calidad**: encontrar código muerto, perfilar procesos lentos, medir la cobertura de las pruebas, saber quién llama a qué.

El DBA es a menudo el responsable de la configuración (parámetros de compilación, ACL de red, trabajos del planificador, colas, ediciones) y de diagnosticar los problemas de rendimiento y de memoria del código PL/SQL, por lo que necesita conocer estas capacidades avanzadas.

---

## 2. Fundamentos y conceptos

### 2.1. El optimizador del compilador de PL/SQL

Desde 10g, el compilador de PL/SQL **optimiza** el código (reordena, elimina cálculos redundantes, convierte bucles) según **`PLSQL_OPTIMIZE_LEVEL`**:

| Nivel | Efecto |
| --- | --- |
| 0 | Sin optimización (comportamiento de versiones antiguas); pierde, entre otras, la obtención por lotes implícita |
| 1 | Optimizaciones locales básicas |
| **2** (por defecto) | Optimizaciones globales; **obtención implícita por lotes de 100 filas** en los bucles `FOR` de cursor ([S12D2](S12D2_CURSORES.md), sección 3.6); integración de los subprogramas marcados con `PRAGMA INLINE` |
| 3 | Además, **integración automática** (*inlining*) de subprogramas locales pequeños cuando el compilador lo considera beneficioso |

La **integración de subprogramas** (*subprogram inlining*) sustituye una llamada a un subprograma local por su cuerpo, eliminando el coste de la llamada en bucles intensivos. `PRAGMA INLINE(nombre, 'YES')` la solicita en una llamada concreta; `'NO'` la impide.

El nivel efectivo de cada unidad se consulta en `USER_PLSQL_OBJECT_SETTINGS` (`PLSQL_OPTIMIZE_LEVEL`, `PLSQL_CODE_TYPE`, `PLSQL_WARNINGS`...), y cada unidad conserva los parámetros con los que se compiló (se puede recompilar con `REUSE SETTINGS`).

### 2.2. Paso de parámetros y `NOCOPY`

| Modo | Paso por defecto |
| --- | --- |
| `IN` | Por **referencia** (no se copia; no puede modificarse) |
| `OUT`, `IN OUT` | Por **valor**: se copia el valor de entrada (en `IN OUT`) y, al terminar **con éxito**, el valor local se copia al parámetro real |

Con colecciones, registros o LOB grandes, esas copias son costosas en tiempo y memoria. La indicación **`NOCOPY`** pide al compilador pasar el parámetro **por referencia**:

```sql
PROCEDURE normalizar(p_lineas IN OUT NOCOPY t_lineas);
```

Consideraciones:

- Es una **indicación**: el compilador puede ignorarla (por ejemplo, si el parámetro real requiere una conversión de tipo, es un elemento de una colección o en ciertas llamadas remotas).
- Cambia la **semántica ante excepciones**: sin `NOCOPY`, si el subprograma falla, el parámetro real conserva su valor original; con `NOCOPY`, conserva las **modificaciones parciales** hechas antes del error.
- Si el mismo objeto se pasa también por otra vía (otro parámetro, variable global), el **aliasing** puede producir resultados inesperados.

### 2.3. Llamadas a PL/SQL desde SQL

El coste de cambiar entre los motores SQL y PL/SQL en cada fila ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), secciones 4.2 y 4.4) se mitiga con:

| Técnica | Versión | Funcionamiento |
| --- | --- | --- |
| Caché de subconsultas escalares | — | `(SELECT f(x) FROM dual)` reutiliza resultados para valores repetidos |
| `DETERMINISTIC`, caché de resultados | — | [S8D3](S8D3_PROCEDURES_FUNCTIONS.md) |
| **`PRAGMA UDF`** | 12c | Compila la función de forma optimizada para ser llamada **desde SQL** (reduce el coste del cambio de contexto); puede ser más lenta si se llama desde PL/SQL |
| **Funciones en la cláusula `WITH`** | 12c | `WITH FUNCTION f(...) RETURN ... IS BEGIN ... END; SELECT f(col) FROM ...`: la función se define en la propia consulta, con un coste de llamada reducido |
| **Macros SQL** | 19c/21c | El cuerpo se convierte en SQL; no hay llamada PL/SQL ([S8D3](S8D3_PROCEDURES_FUNCTIONS.md), sección 4.6) |
| **Transpilador de PL/SQL a SQL** | 23ai | Con el parámetro `SQL_TRANSPILER = ON`, el optimizador puede **convertir automáticamente** funciones PL/SQL sencillas (expresiones, sin SQL interno) llamadas desde SQL en expresiones SQL equivalentes |

### 2.4. Tipos de objeto

Oracle permite definir **tipos de objeto** a nivel de esquema, con atributos y **métodos**:

| Elemento | Descripción |
| --- | --- |
| `CREATE TYPE t AS OBJECT (atributos, MEMBER FUNCTION ...)` | Tipo con atributos y métodos de instancia (`MEMBER`) o de clase (`STATIC`) |
| `CREATE TYPE BODY` | Implementación de los métodos |
| Constructores | Por defecto (todos los atributos) o definidos (`CONSTRUCTOR FUNCTION`) |
| Herencia | `NOT FINAL`, `UNDER tipo_padre`, `OVERRIDING` |
| `MAP` / `ORDER` | Métodos de comparación y ordenación |
| Colecciones de objetos | `CREATE TYPE t_lista AS TABLE OF t` |
| Evolución | `ALTER TYPE ... ADD ATTRIBUTE ... CASCADE` (propaga a las tablas y tipos dependientes) |

Usos actuales razonables: **parámetros estructurados** de API (listas de registros que se pasan desde Java u otros lenguajes, consultables con `TABLE()`), resultados de funciones de tabla. Las **tablas de objetos** y las columnas de tipos de objeto en tablas son menos habituales y complican la evolución del esquema (los tipos con tablas dependientes no se pueden sustituir libremente).

### 2.5. JSON en PL/SQL

| Elemento | Versión | Uso |
| --- | --- | --- |
| Funciones SQL/JSON (`JSON_VALUE`, `JSON_QUERY`, `JSON_TABLE`, `JSON_OBJECT`, `JSON_ARRAYAGG`) | 12c+ | Convertir JSON en filas y filas en JSON **en SQL** (la forma eficiente para volúmenes grandes) |
| **API de objetos JSON**: `JSON_OBJECT_T`, `JSON_ARRAY_T`, `JSON_ELEMENT_T`, `JSON_KEY_LIST` | 12.2+ | Construir, recorrer y modificar documentos en PL/SQL (`get_string`, `put`, `get_keys`, `to_clob`...) |
| Tipo de datos **`JSON`** nativo (binario OSON) | 21c+ | Almacenamiento y procesamiento eficientes |
| **Vistas de dualidad JSON-relacional** | 23ai | Documentos JSON actualizables sobre tablas relacionales |

Como en PostgreSQL ([S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 2.5), el patrón eficiente es convertir el documento en filas con `JSON_TABLE` en una sentencia, en lugar de recorrerlo elemento a elemento con la API de objetos.

### 2.6. LOB en PL/SQL

| Concepto | Detalle |
| --- | --- |
| LOB persistente | Columna `CLOB`/`BLOB` de una tabla (SecureFiles por defecto en versiones actuales) |
| **LOB temporal** | Creado en PL/SQL (`DBMS_LOB.CREATETEMPORARY`, o implícitamente al concatenar o convertir texto grande); se guarda en el **tablespace temporal** |
| Liberación | `DBMS_LOB.FREETEMPORARY`; los LOB temporales implícitos se liberan al salir de su ámbito, pero los referenciados desde variables de paquete o devueltos a clientes que no los liberan **persisten** hasta el fin de la sesión |
| Diagnóstico | `V$TEMPORARY_LOBS` (por sesión), uso del tablespace temporal (`V$TEMPSEG_USAGE`, segmento de tipo `LOB_DATA`) |
| Operaciones | `DBMS_LOB.APPEND`, `WRITEAPPEND`, `SUBSTR`, `INSTR`, `GETLENGTH`; procesamiento por fragmentos para LOB grandes |

Las **fugas de LOB temporales** (procesos que construyen documentos grandes en bucles sin liberarlos, sesiones de pool que acumulan LOB) consumen el tablespace temporal hasta provocar `ORA-01652`.

---

## 3. Arquitectura y componentes

### 3.1. Memoria de PL/SQL

| Elemento | Ubicación |
| --- | --- |
| Código compilado (*m-code* o nativo) de las unidades | **Shared pool** (compartido) |
| **Estado de paquetes** y variables de sesión | **UGA** (en la PGA con servidores dedicados; en la SGA con servidores compartidos) |
| Variables locales y **colecciones** de las unidades en ejecución | **PGA** del proceso |
| LOB temporales | Tablespace temporal (con *buffers* en memoria) |

Las colecciones no tienen límite de tamaño propio: una sesión que carga con `BULK COLLECT` sin `LIMIT` una tabla de 50 millones de filas intenta reservar varios gigabytes de PGA. Consecuencias:

| Error | Causa |
| --- | --- |
| `ORA-04030: out of process memory` | El sistema operativo no puede proporcionar más memoria al proceso (o se alcanza un límite del proceso) |
| **`ORA-04036: PGA memory used by the instance exceeds PGA_AGGREGATE_LIMIT`** | La PGA total de la instancia supera `PGA_AGGREGATE_LIMIT` (12c+): Oracle **termina** las sesiones o llamadas que más memoria usan para proteger el servidor |

`PGA_AGGREGATE_TARGET` es un objetivo para las áreas de trabajo de SQL (ordenaciones, *hash*), pero **no** limita la memoria de las colecciones de PL/SQL; el límite duro es `PGA_AGGREGATE_LIMIT`. `V$PROCESS_MEMORY` muestra el uso por categoría (`SQL`, `PL/SQL`, `Other`, `Freeable`) de cada proceso. Por eso el procesamiento masivo debe usar siempre `BULK COLLECT ... LIMIT` ([S12D5](S12D5_BULK_PROCESSING.md)).

### 3.2. `DBMS_SCHEDULER`

El planificador de Oracle ejecuta tareas en segundo plano, en procesos esclavos de trabajos (`Jnnn`, coordinados por `CJQ0`):

| Objeto | Función |
| --- | --- |
| **Trabajo** (*job*) | Qué ejecutar (bloque PL/SQL, procedimiento almacenado, programa externo, cadena) y cuándo |
| Programa | Definición reutilizable de qué ejecutar, con argumentos |
| Planificación (*schedule*) | Cuándo: expresiones de calendario (`FREQ=DAILY; BYHOUR=2`), ventanas, eventos |
| **Cadena** (*chain*) | Flujo de pasos con dependencias y condiciones |
| Clase de trabajo | Agrupa trabajos con un grupo de consumidores de Resource Manager y nivel de registro |
| Ventanas | Periodos con plan de recursos (las tareas automáticas de mantenimiento usan las ventanas de mantenimiento) |
| Trabajos ligeros | Trabajos con menos metadatos, para crear muchos rápidamente |
| Credenciales y agentes | Trabajos externos (scripts del sistema operativo) y remotos |

Parámetros e información: `JOB_QUEUE_PROCESSES` (máximo de esclavos), vistas `DBA_SCHEDULER_JOBS`, `DBA_SCHEDULER_RUNNING_JOBS`, **`DBA_SCHEDULER_JOB_RUN_DETAILS`** (historial con estado, duración y error de cada ejecución), `DBA_SCHEDULER_JOB_LOG`. El paquete antiguo `DBMS_JOB` está obsoleto (desde 19c sus trabajos se implementan sobre el planificador).

Además de programar procesos, el planificador permite **paralelizar** trabajo PL/SQL (varios trabajos concurrentes) y ejecutar tareas de forma **asíncrona** desde una transacción (el trabajo creado con `DBMS_SCHEDULER.CREATE_JOB` dentro de una transacción solo comienza tras el `COMMIT`, ya que la creación es transaccional en los trabajos normales).

### 3.3. Colas: Advanced Queuing y *Transactional Event Queues*

**Oracle Advanced Queuing** (AQ, `DBMS_AQADM`/`DBMS_AQ`) implementa **colas de mensajes dentro de la base de datos**:

| Característica | Detalle |
| --- | --- |
| **Transaccional** | `ENQUEUE` forma parte de la transacción: el mensaje solo es visible para los consumidores si la transacción confirma; `DEQUEUE` también (si el consumidor revierte, el mensaje vuelve a la cola, con reintentos y cola de excepciones) |
| Tipos de carga | Tipos de objeto, `RAW`, `JSON` (versiones recientes) |
| Modelos | Punto a punto (un consumidor) y publicación/suscripción (varios suscriptores) |
| Funcionalidades | Prioridades, retrasos, caducidad, agrupación de mensajes, notificaciones (*callbacks* PL/SQL), propagación entre bases |
| Interfaces | PL/SQL, JMS, OCI y otras |
| **Transactional Event Queues** (TxEventQ, 21c; disponibles con matices en 19c) | Implementación de alto rendimiento sobre tablas particionadas, con escalado en RAC; en 23ai, compatibles con API de **Kafka** |

AQ es la forma nativa en Oracle de implementar el **patrón *outbox*** y la comunicación asíncrona fiable entre procesos ([S11D1](S11D1_TRANSACCIONES.md), sección 5.4): el evento se encola en la misma transacción que el cambio de negocio.

### 3.4. Comunicación entre sesiones: `DBMS_PIPE` y `DBMS_ALERT`

| Paquete | Funcionamiento | Transaccional |
| --- | --- | --- |
| `DBMS_PIPE` | Canales con nombre en la SGA para enviar mensajes entre sesiones de la misma instancia | **No**: el mensaje se envía inmediatamente, aunque la transacción revierta |
| `DBMS_ALERT` | Señales con nombre que las sesiones esperan (`WAITONE`, `WAITANY`) | **Sí**: la señal se entrega al confirmar |

Son mecanismos ligeros (equivalentes aproximados de `pg_notify` en PostgreSQL); no garantizan entrega persistente. Para mensajería fiable, AQ.

### 3.5. Acceso a recursos externos y ACL de red

| Paquete | Función |
| --- | --- |
| `UTL_HTTP` | Llamadas HTTP/HTTPS a servicios web (con *wallet* para TLS; [S10D5](S10D5_TLS_CERTIFICADOS.md)) |
| `UTL_SMTP`, `UTL_MAIL` | Envío de correo |
| `UTL_TCP` | Conexiones TCP genéricas |
| `UTL_FILE` | Lectura y escritura de archivos en el servidor, a través de objetos **`DIRECTORY`** (con privilegios `READ`/`WRITE` concedidos) |
| `DBMS_CLOUD` (Autonomous Database y 19c+ instalable) | Acceso a almacenamiento de objetos en la nube |

Desde 11g, el acceso de red desde PL/SQL está bloqueado por defecto y se controla con **listas de control de acceso** (ACL): `DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE` concede a un usuario el privilegio `connect`/`resolve` (y `http`, `smtp`...) para un host y rango de puertos. Sin ACL, la llamada falla con **`ORA-24247: network access denied by access control list (ACL)`**. Vistas: `DBA_HOST_ACES`, `DBA_NETWORK_ACLS`.

Consideraciones del DBA: las llamadas externas dentro de transacciones **mantienen bloqueos** mientras esperan la respuesta (con tiempos máximos: `UTL_HTTP.SET_TRANSFER_TIMEOUT`); los errores de red deben tratarse explícitamente; y conceder acceso de red es una decisión de seguridad (exfiltración de datos).

### 3.6. Redefinición basada en ediciones (EBR)

**Edition-Based Redefinition** (11gR2+) permite instalar una **nueva versión** del código de una aplicación **mientras la versión anterior sigue en uso**, y pasar las sesiones de una a otra sin interrupción:

| Concepto | Descripción |
| --- | --- |
| **Edición** | Espacio de nombres de versiones de los objetos **editionables**: unidades PL/SQL, vistas, sinónimos, tipos sin dependencias de tablas. Las ediciones forman una jerarquía (`ORA$BASE` → `E2` → `E3`...) y cada edición hereda los objetos de la anterior hasta que se redefinen |
| Usuario habilitado para ediciones | `ALTER USER app ENABLE EDITIONS`: sus objetos editionables pasan a ser versionados |
| Edición de la sesión | `ALTER SESSION SET EDITION = e2`; propiedad `EDITION` de los **servicios** (las aplicaciones nuevas se conectan al servicio de la nueva edición) |
| **Vistas de edición** (*editioning views*) | Vistas especiales que cubren cada tabla y que el código usa en lugar de la tabla; permiten que cada edición "vea" columnas distintas |
| **Disparadores entre ediciones** (*crossedition triggers*) | Mantienen sincronizados los datos durante la transición: los **hacia delante** transforman los cambios de la edición antigua al formato nuevo, y los **hacia atrás**, al revés |
| Retirada | Cuando ninguna sesión usa la edición antigua, se retira (`DROP EDITION` o revocar su uso) |

Las tablas **no** son editionables: los cambios de estructura se hacen de forma compatible (añadir columnas nuevas) y las vistas de edición ocultan las diferencias. EBR resuelve también el problema de los paquetes en uso durante los despliegues ([S8D4](S8D4_PACKAGES.md), secciones 4.1 y 4.2): las sesiones antiguas siguen usando la versión de su edición.

PostgreSQL no tiene un equivalente: los despliegues sin interrupción se logran con versiones paralelas de la API (esquemas `api_v1`, `api_v2`) y cambios de esquema compatibles.

### 3.7. Herramientas de calidad y diagnóstico

| Herramienta | Versión | Función |
| --- | --- | --- |
| **PL/Scope** | 11g (sentencias SQL desde 12.2) | Con `PLSCOPE_SETTINGS = 'IDENTIFIERS:ALL, STATEMENTS:ALL'`, el compilador registra todos los **identificadores** (declaraciones, referencias, llamadas, asignaciones) y las **sentencias SQL** de cada unidad en `ALL_IDENTIFIERS` y `ALL_STATEMENTS`: análisis de impacto, variables sin usar, SQL duplicado, localizar todo el SQL dinámico |
| **`DBMS_HPROF`** (perfilador jerárquico) | 11g (con mejoras en 18c) | Tiempo por subprograma, con relaciones llamante-llamado y separación entre tiempo propio y de subprogramas; informe HTML |
| `DBMS_PROFILER` | 8i | Tiempo **por línea** |
| **`DBMS_PLSQL_CODE_COVERAGE`** | 12.2 | **Cobertura de código** por bloque básico durante la ejecución de las pruebas |
| **`UTL_CALL_STACK`** | 12c | Pila de llamadas estructurada (unidad, subprograma, línea) y pila de errores, más fácil de procesar que `DBMS_UTILITY.FORMAT_CALL_STACK` |
| **`PRAGMA DEPRECATE`** | 12.2 | Marca subprogramas como obsoletos; el compilador emite advertencias (`PLW-06019`/`06020`) al compilar código que los usa |
| **utPLSQL** (código abierto) | — | Pruebas unitarias con anotaciones (`--%suite`, `--%test`, `--%throws`), expectativas (`ut.expect(...).to_equal(...)`), informes para integración continua y cobertura |
| `DBMS_APPLICATION_INFO`, `DBMS_SESSION.SET_IDENTIFIER` | — | Instrumentación visible en `V$SESSION` y en ASH ([S8D1](S8D1_PLSQL_ORACLE.md), sección 6.7) |

---

## 4. Funcionamiento interno

### 4.1. El coste de la copia de parámetros

Un procedimiento que recibe una colección de 1 millón de registros en modo `IN OUT` sin `NOCOPY`:

1. Al entrar, se **copia** la colección a la variable formal (memoria duplicada en la PGA).
2. El procedimiento trabaja sobre la copia.
3. Al salir con éxito, se **copia de vuelta** al parámetro real.

Con llamadas repetidas en un bucle, el coste de copia puede dominar el tiempo total y duplicar el consumo de PGA. Con `NOCOPY` (si el compilador lo respeta), solo se pasa una referencia. Por eso `NOCOPY` es habitual en las API internas que procesan colecciones grandes, documentando la semántica ante errores.

### 4.2. Compilación y recompilación con parámetros distintos

Cada unidad guarda los parámetros de compilación con los que se compiló (`PLSQL_OPTIMIZE_LEVEL`, `PLSQL_CODE_TYPE`, `PLSQL_CCFLAGS`, `PLSQL_WARNINGS`, `PLSCOPE_SETTINGS`). Implicaciones:

- Cambiar un parámetro a nivel de sistema **no** recompila nada: afecta a las unidades que se compilen a partir de entonces.
- `ALTER ... COMPILE` sin `REUSE SETTINGS` usa los parámetros **actuales de la sesión**, que pueden diferir de los originales (por ejemplo, perder la compilación nativa o las banderas de compilación condicional).
- `UTL_RECOMP` y `utlrp.sql` recompilan unidades inválidas (en paralelo) tras actualizaciones o parches.
- Para cambiar en bloque (por ejemplo, compilar todo en nativo), se recompila explícitamente con el parámetro deseado.

### 4.3. Encolar y desencolar de forma transaccional

```text
 Transacción del pedido:
   INSERT INTO pedido ...
   DBMS_AQ.ENQUEUE(cola => 'EVENTOS_PEDIDO', mensaje => PedidoCreado(...))
   COMMIT        ← el pedido y el mensaje se hacen visibles a la vez

 Proceso consumidor:
   DBMS_AQ.DEQUEUE(cola => 'EVENTOS_PEDIDO', modo => REMOVE, espera => 60)
   ...publicar / procesar...
   COMMIT        ← el mensaje se elimina de la cola
   (si falla y revierte: el mensaje vuelve a la cola; tras MAX_RETRIES, pasa a la cola de excepciones)
```

El consumidor puede esperar mensajes de forma **bloqueante** (sin sondeo), y varios consumidores pueden repartirse los mensajes. Es el mecanismo que hace fiable el patrón *outbox* sin un proceso que consulte una tabla.

### 4.4. Paso de sesiones entre ediciones

1. La versión 1 de la aplicación usa la edición `ORA$BASE` (servicio `erp_v1`).
2. Se crea la edición `E2` y, en ella, se despliegan las nuevas versiones de paquetes y vistas de edición; se añaden las columnas nuevas a las tablas (invisibles para la edición antigua a través de sus vistas de edición).
3. Se crean disparadores entre ediciones que mantienen sincronizadas las columnas antiguas y nuevas, y se transforman los datos existentes.
4. Se crea el servicio `erp_v2` con `EDITION = E2`; las instancias nuevas de la aplicación se conectan a él, mientras las antiguas siguen funcionando con `ORA$BASE`.
5. Cuando no quedan sesiones en la edición antigua, se eliminan los disparadores entre ediciones y se retira la edición.

Durante todo el proceso, ninguna sesión antigua ve código nuevo ni recibe `ORA-04068` por la recompilación de sus paquetes, porque las versiones antiguas siguen existiendo en su edición.

---

## 5. Conceptos técnicos importantes

### 5.1. Diagnóstico de memoria de PL/SQL

| Pregunta | Fuente |
| --- | --- |
| ¿Qué sesiones consumen más PGA? | `V$PROCESS` (`PGA_USED_MEM`, `PGA_ALLOC_MEM`, `PGA_MAX_MEM`) unida a `V$SESSION` |
| ¿Cuánto es PL/SQL? | `V$PROCESS_MEMORY` por categoría |
| ¿Se acerca la instancia al límite? | `V$PGASTAT` (`total PGA allocated`) frente a `PGA_AGGREGATE_LIMIT` |
| ¿LOB temporales acumulados? | `V$TEMPORARY_LOBS`, `V$TEMPSEG_USAGE` |
| ¿Qué código lo causa? | `SQL_ID`/`PLSQL_ENTRY_OBJECT_ID` de `V$SESSION`, `MODULE`/`ACTION` instrumentados |

### 5.2. Despliegue de código PL/SQL en producción

| Situación | Técnica |
| --- | --- |
| Paquete muy usado que hay que modificar | EBR; o ventana de despliegue; o cambios solo en el cuerpo (sin estado) para minimizar invalidaciones ([S8D4](S8D4_PACKAGES.md)) |
| Muchas unidades inválidas tras un cambio | `UTL_RECOMP.RECOMP_PARALLEL`; revisar `DBA_OBJECTS` con `STATUS = 'INVALID'` |
| Mantener los parámetros de compilación | `REUSE SETTINGS`; definir parámetros en el script de despliegue |
| Interfaces obsoletas | `PRAGMA DEPRECATE` antes de eliminarlas |
| Comprobar el impacto de un cambio | PL/Scope (`ALL_IDENTIFIERS` con `USAGE = 'CALL'`), `DBA_DEPENDENCIES` |
| Pruebas antes y después | utPLSQL con cobertura en integración continua |

### 5.3. Perfilado de un proceso PL/SQL lento

1. **Instrumentación**: `MODULE`/`ACTION` para saber en qué fase está; ASH (con licencia) para ver si el tiempo es SQL o PL/SQL (`IN_PLSQL_EXECUTION`, `IN_SQL_EXECUTION`).
2. Si el tiempo está en **SQL**: identificar las sentencias (`SQL_ID`, `V$SQL` con `PROGRAM_ID` y `PROGRAM_LINE#`, que indican la unidad PL/SQL y la línea que las ejecuta) y optimizarlas.
3. Si está en **PL/SQL**: `DBMS_HPROF` para localizar los subprogramas con más tiempo propio; revisar bucles, cambios de contexto, copias de parámetros, concatenaciones de LOB.
4. Comprobar los parámetros de compilación (nivel de optimización, nativo).

### 5.4. Seguridad de las capacidades avanzadas

| Capacidad | Riesgo | Control |
| --- | --- | --- |
| Acceso de red (`UTL_HTTP`, `UTL_SMTP`, `UTL_TCP`) | Exfiltración de datos, uso del servidor como pasarela | ACL mínimas por usuario y host; revocar `EXECUTE` de `PUBLIC` sobre estos paquetes según las guías de seguridad |
| `UTL_FILE` y `DIRECTORY` | Lectura o escritura de archivos del servidor | Directorios específicos, privilegios mínimos, nunca directorios del sistema o de la base |
| Trabajos externos del planificador | Ejecución de programas del sistema operativo | Credenciales específicas, privilegio `CREATE EXTERNAL JOB` restringido |
| `DBMS_PIPE` | Canales públicos que otras sesiones pueden leer | Canales privados |
| Colas | Acceso a mensajes de otros | Privilegios por cola (`DBMS_AQADM.GRANT_QUEUE_PRIVILEGE`) |

### 5.5. PL/SQL avanzado frente a PostgreSQL

| Capacidad | Oracle | PostgreSQL |
| --- | --- | --- |
| Optimización del compilador | Niveles, integración, nativo | Intérprete sin optimizaciones equivalentes; JIT de LLVM solo para expresiones de SQL |
| Paso por referencia | `NOCOPY` | Arreglos y registros expandidos en variables locales ([S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 3.1) |
| Tipos de objeto con métodos | Sí | Tipos compuestos sin métodos (funciones que los reciben) |
| Colas transaccionales | AQ / TxEventQ | Tablas con `SKIP LOCKED`; extensiones como PGMQ; `pg_notify` no persistente |
| Planificador | `DBMS_SCHEDULER` | `pg_cron` (extensión) o planificadores externos |
| Llamadas HTTP | `UTL_HTTP` con ACL | Extensiones (`http`, `pg_net`) |
| Despliegues sin interrupción | EBR | Versiones paralelas de la API |
| Análisis estático | PL/Scope | `plpgsql_check` |
| Pruebas | utPLSQL | pgTAP |

---

## 6. Ejemplos ilustrativos

### 6.1. Nivel de optimización, integración y parámetros de compilación

```sql
ALTER SESSION SET PLSQL_OPTIMIZE_LEVEL = 3;
ALTER SESSION SET PLSQL_CODE_TYPE = 'NATIVE';

CREATE OR REPLACE PACKAGE BODY calc.tarifas AS
    FUNCTION redondear(p NUMBER) RETURN NUMBER IS
    BEGIN
        RETURN ROUND(p, 2);
    END;

    FUNCTION total(p_lineas t_lineas) RETURN NUMBER IS
        v NUMBER := 0;
    BEGIN
        FOR i IN 1 .. p_lineas.COUNT LOOP
            PRAGMA INLINE(redondear, 'YES');
            v := v + redondear(p_lineas(i).cantidad * p_lineas(i).precio);
        END LOOP;
        RETURN v;
    END;
END tarifas;
/

SELECT name, type, plsql_optimize_level, plsql_code_type, plsql_warnings
FROM   user_plsql_object_settings
WHERE  name = 'TARIFAS';

-- Recompilar conservando los parámetros con los que se compiló
ALTER PACKAGE calc.tarifas COMPILE BODY REUSE SETTINGS;
```

### 6.2. `NOCOPY` en una API que procesa colecciones

```sql
CREATE OR REPLACE PACKAGE ventas.lineas_api AS
    TYPE t_linea  IS RECORD (producto_id NUMBER, cantidad NUMBER, precio NUMBER, descuento NUMBER);
    TYPE t_lineas IS TABLE OF t_linea INDEX BY PLS_INTEGER;

    -- Las líneas se modifican en el lugar; si falla a mitad, el llamante verá cambios parciales
    PROCEDURE aplicar_descuentos(p_lineas IN OUT NOCOPY t_lineas, p_cliente IN NUMBER);
END lineas_api;
/
```

La documentación de la especificación debe indicar que, ante un error, la colección puede quedar parcialmente modificada.

### 6.3. Función en la cláusula `WITH` y `PRAGMA UDF`

```sql
-- Función definida dentro de la consulta (12c+)
WITH
    FUNCTION dias_habiles(p_desde DATE, p_hasta DATE) RETURN NUMBER IS
        v NUMBER := 0;
    BEGIN
        FOR d IN 0 .. p_hasta - p_desde LOOP
            IF TO_CHAR(p_desde + d, 'DY', 'NLS_DATE_LANGUAGE=ENGLISH') NOT IN ('SAT', 'SUN') THEN
                v := v + 1;
            END IF;
        END LOOP;
        RETURN v;
    END;
SELECT pedido_id, dias_habiles(fecha, fecha_entrega) AS plazo
FROM   ventas.pedido
WHERE  fecha >= DATE '2026-11-01';
/

-- Alternativa almacenada optimizada para llamadas desde SQL
CREATE OR REPLACE FUNCTION util.dias_habiles(p_desde DATE, p_hasta DATE) RETURN NUMBER IS
    PRAGMA UDF;
    v NUMBER := 0;
BEGIN
    -- mismo cuerpo
    RETURN v;
END;
/
```

### 6.4. Recorrer y construir JSON en PL/SQL

```sql
DECLARE
    v_doc    JSON_OBJECT_T := JSON_OBJECT_T.parse('{"cliente_id": 4711, "lineas": [{"producto_id": 501, "cantidad": 2}]}');
    v_lineas JSON_ARRAY_T  := v_doc.get_array('lineas');
    v_resp   JSON_OBJECT_T := JSON_OBJECT_T();
BEGIN
    v_resp.put('cliente_id', v_doc.get_number('cliente_id'));
    v_resp.put('num_lineas', v_lineas.get_size);
    v_resp.put('procesado', SYSTIMESTAMP);
    DBMS_OUTPUT.PUT_LINE(v_resp.to_string);
END;
/

-- Para insertar las líneas, mejor una sentencia SQL con JSON_TABLE que un bucle sobre v_lineas
INSERT INTO ventas.linea_pedido (pedido_id, producto_id, cantidad)
SELECT :pedido_id, jt.producto_id, jt.cantidad
FROM   JSON_TABLE(:doc, '$.lineas[*]'
           COLUMNS (producto_id NUMBER PATH '$.producto_id',
                    cantidad    NUMBER PATH '$.cantidad')) jt;
```

### 6.5. Diagnóstico de memoria PL/SQL y LOB temporales

```sql
-- Sesiones con más PGA y su desglose por categoría
SELECT s.sid, s.username, s.module, s.action,
       ROUND(p.pga_used_mem / 1024 / 1024) AS pga_usada_mb,
       ROUND(pm.allocated / 1024 / 1024)   AS plsql_mb
FROM   v$session s
JOIN   v$process p ON p.addr = s.paddr
LEFT   JOIN v$process_memory pm ON pm.pid = p.pid AND pm.category = 'PL/SQL'
ORDER  BY p.pga_used_mem DESC
FETCH FIRST 10 ROWS ONLY;

-- PGA total de la instancia frente al límite
SELECT name, ROUND(value / 1024 / 1024) AS mb
FROM   v$pgastat
WHERE  name IN ('total PGA allocated', 'maximum PGA allocated');
SELECT value / 1024 / 1024 AS limite_mb FROM v$parameter WHERE name = 'pga_aggregate_limit';

-- LOB temporales por sesión
SELECT sid, cache_lobs, nocache_lobs, abstract_lobs FROM v$temporary_lobs WHERE cache_lobs + nocache_lobs + abstract_lobs > 0;
```

### 6.6. Cola transaccional para eventos de pedidos

```sql
-- Creación (DBA o propietario con privilegios de AQ)
BEGIN
    DBMS_AQADM.CREATE_QUEUE_TABLE(
        queue_table        => 'ventas.qt_eventos',
        queue_payload_type => 'JSON',            -- versiones recientes; en otras, un tipo de objeto o RAW
        multiple_consumers => FALSE);
    DBMS_AQADM.CREATE_QUEUE(queue_name => 'ventas.q_eventos_pedido', queue_table => 'ventas.qt_eventos',
                            max_retries => 5, retry_delay => 30);
    DBMS_AQADM.START_QUEUE('ventas.q_eventos_pedido');
END;
/

-- Encolar en la misma transacción que el pedido
DECLARE
    v_opts  DBMS_AQ.ENQUEUE_OPTIONS_T;
    v_props DBMS_AQ.MESSAGE_PROPERTIES_T;
    v_id    RAW(16);
BEGIN
    INSERT INTO ventas.pedido (pedido_id, cliente_id, total) VALUES (991234, 4711, 250);
    DBMS_AQ.ENQUEUE(queue_name         => 'ventas.q_eventos_pedido',
                    enqueue_options    => v_opts,
                    message_properties => v_props,
                    payload            => JSON('{"tipo":"PedidoCreado","pedido_id":991234}'),
                    msgid              => v_id);
    COMMIT;   -- pedido y evento visibles a la vez
END;
/
```

El consumidor desencola con `DBMS_AQ.DEQUEUE` (esperando hasta que haya mensajes) y confirma tras procesarlos; si revierte, el mensaje se reintenta y, tras cinco intentos, pasa a la cola de excepciones. La sintaxis concreta de las cargas JSON depende de la versión.

### 6.7. Trabajo del planificador y su historial

```sql
BEGIN
    DBMS_SCHEDULER.CREATE_JOB(
        job_name        => 'ADMIN.CIERRE_DIARIO',
        job_type        => 'STORED_PROCEDURE',
        job_action      => 'VENTAS.CIERRE.EJECUTAR',
        start_date      => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY; BYHOUR=2; BYMINUTE=0',
        job_class       => 'BATCH_NOCTURNO',
        enabled         => TRUE,
        comments        => 'Cierre contable diario');
END;
/

SELECT job_name, status, actual_start_date, run_duration, error#, SUBSTR(additional_info, 1, 200) AS info
FROM   dba_scheduler_job_run_details
WHERE  job_name = 'CIERRE_DIARIO'
ORDER  BY actual_start_date DESC
FETCH FIRST 7 ROWS ONLY;
```

### 6.8. ACL para llamar a un servicio web

```sql
BEGIN
    DBMS_NETWORK_ACL_ADMIN.APPEND_HOST_ACE(
        host       => 'api.pagos.empresa.local',
        lower_port => 443,
        upper_port => 443,
        ace        => xs$ace_type(privilege_list => xs$name_list('http'),
                                  principal_name => 'INTEGRACION',
                                  principal_type => xs_acl.ptype_db));
END;
/

SELECT host, lower_port, upper_port, principal, privilege FROM dba_host_aces WHERE principal = 'INTEGRACION';
```

Sin esta entrada, cualquier `UTL_HTTP.REQUEST` del usuario `INTEGRACION` falla con `ORA-24247`. Para HTTPS, además, el *wallet* con la CA del servicio ([S10D5](S10D5_TLS_CERTIFICADOS.md)).

### 6.9. Despliegue con ediciones (esquema simplificado)

```sql
-- Una vez: habilitar ediciones y cubrir las tablas con vistas de edición
ALTER USER erp ENABLE EDITIONS;
-- (la tabla CLIENTE se renombra a CLIENTE_T y se crea: CREATE EDITIONING VIEW cliente AS SELECT ... FROM cliente_t;)

-- Nueva versión
CREATE EDITION e2 AS CHILD OF ora$base;
ALTER SESSION SET EDITION = e2;
ALTER TABLE erp.cliente_t ADD (email_normalizado VARCHAR2(320));       -- las tablas no son editionables
CREATE OR REPLACE EDITIONING VIEW erp.cliente AS
    SELECT cliente_id, nombre, email, email_normalizado FROM erp.cliente_t;
CREATE OR REPLACE PACKAGE BODY erp.clientes_api AS ... END;             -- versión 2, solo en E2
/
-- Disparador entre ediciones hacia delante: rellena la columna nueva con los cambios de la edición antigua
CREATE OR REPLACE TRIGGER erp.cliente_fwd
    BEFORE INSERT OR UPDATE ON erp.cliente_t FOR EACH ROW
    FORWARD CROSSEDITION
BEGIN
    :NEW.email_normalizado := LOWER(TRIM(:NEW.email));
END;
/

-- Servicio para la nueva versión de la aplicación
-- srvctl modify service -db ERP -service erp_v2 -edition E2
SELECT edition_name, parent_edition_name, usable FROM dba_editions;
```

Ejemplo muy simplificado: un proyecto real con EBR requiere planificación (vistas de edición para todas las tablas, transformación de los datos existentes con `DBMS_SQL.PARSE` y `APPLY_CROSSEDITION_TRIGGER`, pruebas y retirada de ediciones).

### 6.10. PL/Scope, perfilador jerárquico y pila de llamadas

```sql
-- Análisis de impacto: ¿quién llama a CLIENTES_API.BLOQUEAR?
ALTER SESSION SET PLSCOPE_SETTINGS = 'IDENTIFIERS:ALL, STATEMENTS:ALL';
-- (recompilar las unidades de interés para registrar la información)
SELECT object_name, object_type, line, usage
FROM   all_identifiers
WHERE  name = 'BLOQUEAR' AND usage = 'CALL'
ORDER  BY object_name, line;

-- Todo el SQL dinámico de un esquema
SELECT object_name, line, type, SUBSTR(text, 1, 80) AS texto
FROM   all_statements
WHERE  owner = 'ERP' AND type = 'EXECUTE IMMEDIATE';
```

```sql
-- Perfil jerárquico de un proceso
EXEC DBMS_HPROF.CREATE_TABLES;            -- 18c+: crea las tablas del perfilador
DECLARE v_runid NUMBER;
BEGIN
    DBMS_HPROF.START_PROFILING;
    ventas.cierre.ejecutar;
    DBMS_HPROF.STOP_PROFILING;
    v_runid := DBMS_HPROF.ANALYZE(trace_id => NULL);   -- el uso exacto de START/ANALYZE varía entre versiones
END;
/
SELECT owner, module, function, subtree_elapsed_time, function_elapsed_time, calls
FROM   dbmshp_function_info
ORDER  BY function_elapsed_time DESC
FETCH FIRST 10 ROWS ONLY;
```

```sql
-- Pila de llamadas legible en un registro de errores
CREATE OR REPLACE FUNCTION util.pila RETURN VARCHAR2 IS
    v VARCHAR2(4000);
BEGIN
    FOR i IN 2 .. UTL_CALL_STACK.DYNAMIC_DEPTH LOOP
        v := v || UTL_CALL_STACK.CONCATENATE_SUBPROGRAM(UTL_CALL_STACK.SUBPROGRAM(i))
               || ':' || UTL_CALL_STACK.UNIT_LINE(i) || CHR(10);
    END LOOP;
    RETURN v;
END;
/
```

### 6.11. Prueba unitaria con utPLSQL

```sql
CREATE OR REPLACE PACKAGE test_tarifas AS
    --%suite(Cálculo de tarifas)

    --%test(El total suma cantidad por precio redondeado)
    PROCEDURE total_basico;

    --%test(Un precio negativo produce un error de negocio)
    --%throws(-20010)
    PROCEDURE precio_negativo;
END;
/
CREATE OR REPLACE PACKAGE BODY test_tarifas AS
    PROCEDURE total_basico IS
        l calc.tarifas.t_lineas;
    BEGIN
        l(1).cantidad := 3; l(1).precio := 10.005;
        ut.expect(calc.tarifas.total(l)).to_equal(30.02);
    END;

    PROCEDURE precio_negativo IS
        l calc.tarifas.t_lineas;
    BEGIN
        l(1).cantidad := 1; l(1).precio := -5;
        DECLARE v NUMBER; BEGIN v := calc.tarifas.total(l); END;
    END;
END;
/
EXEC ut.run('test_tarifas');
```

utPLSQL ejecuta cada prueba en un punto de guardado que se revierte, y puede generar informes de cobertura y en formatos para integración continua.

---

## 7. Enfoque profesional DBA

- **Gestionar los parámetros de compilación**: nivel de optimización, compilación nativa donde aporte, PL/Scope en desarrollo, advertencias; recompilar con `REUSE SETTINGS` y vigilar las unidades inválidas tras despliegues y parches.
- **Vigilar la memoria de PL/SQL**: colecciones sin límite, LOB temporales sin liberar, `PGA_AGGREGATE_LIMIT` y `ORA-04036`; exigir `BULK COLLECT ... LIMIT` y la liberación explícita de LOB temporales.
- **Reducir el coste de PL/SQL llamado desde SQL** con `PRAGMA UDF`, funciones en `WITH`, macros SQL, caché de subconsultas o el transpilador de 23ai, según el caso.
- **Administrar el planificador**: clases de trabajo con Resource Manager, `JOB_QUEUE_PROCESSES`, vigilancia de `DBA_SCHEDULER_JOB_RUN_DETAILS`, credenciales de trabajos externos.
- **Implementar mensajería fiable** con AQ/TxEventQ (colas, privilegios, colas de excepciones, crecimiento de las tablas de colas) y conocer los mecanismos ligeros (`DBMS_ALERT`, `DBMS_PIPE`).
- **Controlar el acceso externo**: ACL de red mínimas, *wallets* para TLS, objetos `DIRECTORY` y privilegios sobre los paquetes `UTL_*`.
- **Planificar despliegues sin interrupción** con EBR en las aplicaciones críticas, o al menos con procedimientos que eviten `ORA-04068` y las esperas de bibliotecas.
- **Incorporar el ciclo de calidad**: PL/Scope para análisis de impacto y auditoría del SQL dinámico, `DBMS_HPROF` para el perfilado, cobertura de código, utPLSQL en integración continua, `PRAGMA DEPRECATE` para retirar interfaces.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `PLSQL_OPTIMIZE_LEVEL` 0 o 1 heredado | Pérdida de optimizaciones (obtención por lotes implícita) | Nivel 2 o 3 y recompilación |
| Recompilar sin `REUSE SETTINGS` | Cambio involuntario de parámetros (nativo, banderas) | `REUSE SETTINGS` o parámetros explícitos |
| `IN OUT` con colecciones grandes sin `NOCOPY` | Copias costosas y doble memoria | `NOCOPY`, documentando la semántica ante errores |
| `NOCOPY` con código que depende de la restauración tras un error | Estado parcialmente modificado | Revisar el manejo de errores del llamante |
| Colecciones sin límite | `ORA-04030` / `ORA-04036`, sesiones terminadas | `BULK COLLECT ... LIMIT` |
| LOB temporales no liberados | Tablespace temporal lleno (`ORA-01652`) | `DBMS_LOB.FREETEMPORARY`; vigilancia de `V$TEMPORARY_LOBS` |
| Funciones PL/SQL por fila en consultas grandes | Cambios de contexto | `PRAGMA UDF`, `WITH FUNCTION`, macros, transpilador, reescritura en SQL |
| Tipos de objeto usados en tablas | Evolución del esquema complicada | Usarlos preferentemente para parámetros y resultados |
| Llamadas HTTP dentro de transacciones | Bloqueos retenidos mientras se espera la red | Tiempos máximos; llamadas fuera de la transacción o asíncronas (colas, trabajos) |
| ACL amplias o `EXECUTE` de `UTL_*` a `PUBLIC` | Exfiltración, uso indebido | ACL mínimas; revocar de `PUBLIC` |
| `DBMS_PIPE` para mensajes importantes | Mensajes no transaccionales ni persistentes | AQ |
| Colas sin consumidor o con errores repetidos | Crecimiento de las tablas de colas; mensajes en la cola de excepciones | Vigilancia de las colas y de las excepciones |
| `DBMS_JOB` en código antiguo | API obsoleta | Migrar a `DBMS_SCHEDULER` |
| Despliegues de paquetes en uso sin EBR | Esperas de bibliotecas, `ORA-04068` | EBR o ventanas de despliegue |
| PL/Scope activado en producción para todo | Sobrecarga de compilación y espacio en `SYSAUX` | Activarlo en desarrollo o para análisis puntuales |

---

## 9. Resumen conceptual

- El **compilador de PL/SQL optimiza** el código según `PLSQL_OPTIMIZE_LEVEL` (2 por defecto, con obtención implícita por lotes; 3 con integración automática de subprogramas); `PRAGMA INLINE` controla la integración y cada unidad conserva sus parámetros de compilación (`REUSE SETTINGS`).
- Los parámetros `OUT`/`IN OUT` se copian por defecto; **`NOCOPY`** pide el paso por referencia (indicación, con semántica distinta ante errores).
- El coste de llamar a PL/SQL desde SQL se reduce con **`PRAGMA UDF`**, **funciones en la cláusula `WITH`**, **macros SQL** y el **transpilador** de 23ai.
- Las **colecciones** viven en la **PGA**: sin límite propio, pueden provocar `ORA-04030` u **`ORA-04036`** (`PGA_AGGREGATE_LIMIT`); los **LOB temporales** no liberados llenan el tablespace temporal.
- Los **tipos de objeto** aportan atributos y métodos, útiles sobre todo para parámetros estructurados; la API **`JSON_OBJECT_T`/`JSON_ARRAY_T`** manipula documentos, pero el procesamiento masivo se hace con `JSON_TABLE`.
- **`DBMS_SCHEDULER`** ejecuta y paraleliza trabajo en segundo plano con historial y control de recursos; **AQ / TxEventQ** ofrecen **colas transaccionales** (base del *outbox* nativo); `DBMS_ALERT` (transaccional) y `DBMS_PIPE` (no transaccional) son mecanismos ligeros.
- El acceso a la red desde PL/SQL (`UTL_HTTP`, `UTL_SMTP`...) requiere **ACL** (`ORA-24247` sin ellas); `UTL_FILE` requiere objetos `DIRECTORY`; ambos son decisiones de seguridad.
- La **redefinición basada en ediciones** permite desplegar nuevas versiones de código con la antigua en uso (ediciones, vistas de edición, disparadores entre ediciones, servicios por edición).
- El ciclo de calidad se apoya en **PL/Scope** (identificadores y sentencias), **`DBMS_HPROF`**, **cobertura de código**, **`UTL_CALL_STACK`**, **`PRAGMA DEPRECATE`** y **utPLSQL**.

---

## Referencias y documentación oficial

### Oracle Database

- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Optimization and Tuning (optimizador, `PRAGMA INLINE`, `NOCOPY`, `PRAGMA UDF`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-optimization-and-tuning.html)
- [Oracle Database 19c — PL/SQL Language Reference: PL/SQL Subprograms (paso de parámetros, `NOCOPY`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-subprograms.html)
- [Oracle Database 19c — SQL Language Reference: SELECT, cláusula `WITH` con `plsql_declarations`](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
- [Oracle Database 23ai — SQL Tuning Guide / Reference: `SQL_TRANSPILER`](https://docs.oracle.com/en/database/oracle/oracle-database/23/refrn/)
- [Oracle Database 19c — Object-Relational Developer's Guide (tipos de objeto)](https://docs.oracle.com/en/database/oracle/oracle-database/19/adobj/)
- [Oracle Database 19c — JSON Developer's Guide: PL/SQL Object Types for JSON](https://docs.oracle.com/en/database/oracle/oracle-database/19/adjsn/)
- [Oracle Database 19c — SecureFiles and Large Objects Developer's Guide (LOB temporales)](https://docs.oracle.com/en/database/oracle/oracle-database/19/adlob/)
- [Oracle Database 19c — Reference: `PGA_AGGREGATE_LIMIT`, `V$PROCESS_MEMORY`, `V$TEMPORARY_LOBS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)
- [Oracle Database 19c — Administrator's Guide: Scheduling Jobs with Oracle Scheduler](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/scheduling-jobs-with-oracle-scheduler.html)
- [Oracle Database 19c — Database Advanced Queuing User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/adque/)
- [Oracle Database 23ai — Transactional Event Queues and Advanced Queuing User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/adque/)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_PIPE`, `DBMS_ALERT`, `UTL_HTTP`, `UTL_FILE`, `DBMS_NETWORK_ACL_ADMIN`, `DBMS_HPROF`, `DBMS_PLSQL_CODE_COVERAGE`, `UTL_CALL_STACK`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/)
- [Oracle Database 19c — Security Guide: Managing Fine-Grained Access in PL/SQL Packages and Types (ACL de red)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/managing-fine-grained-access-in-pl-sql-packages-and-types.html)
- [Oracle Database 19c — Development Guide: Using Edition-Based Redefinition](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html)
- [Oracle Database 19c — Development Guide: Using PL/Scope](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/plscope.html)
- [Oracle Database 19c — Development Guide: Using the PL/SQL Hierarchical Profiler](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/hierarchical-profiler.html)
- [Oracle Database 19c — PL/SQL Language Reference: DEPRECATE Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/DEPRECATE-pragma.html)

### Herramientas

- [utPLSQL — Unit testing framework for PL/SQL](https://www.utplsql.org/)

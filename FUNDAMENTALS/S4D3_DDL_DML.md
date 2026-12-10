# DDL y DML

> **Alcance de este documento:** se estudian los dos sublenguajes principales de SQL, **DDL** (definición de estructuras) y **DML** (manipulación de datos), desde la perspectiva del DBA: qué hace internamente el motor al ejecutar cada tipo de sentencia, qué bloqueos toma, qué registra, cómo afecta al diccionario de datos y qué riesgos tiene en producción. Se usan **PostgreSQL** (versión de referencia: 17, con notas sobre la 18) y **Oracle Database** (versiones de referencia: 19c y 23ai/26ai). Los tipos de datos se vieron en [S4D1](S4D1_TIPOS_DATOS.md) y la integridad en [S4D2](S4D2_INTEGRIDAD.md); el detalle de las restricciones se desarrolla en [S4D4](S4D4_RESTRICCIONES.md) y el control de transacciones en [S4D5](S4D5_TRANSACCIONES_BASICAS.md). Las consultas avanzadas (`SELECT` con joins, subconsultas, CTE) corresponden al Mes 2.

---

## 1. Introducción

**SQL** (*Structured Query Language*) es el lenguaje estándar para trabajar con bases de datos relacionales. No es un bloque único: sus sentencias se agrupan en **sublenguajes** según su propósito. Los dos más importantes son:

- **DDL** (*Data Definition Language*, lenguaje de definición de datos): crea, modifica y elimina las **estructuras** que contienen los datos: tablas, índices, vistas, secuencias, esquemas. Sus sentencias principales son `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` y `COMMENT`.
- **DML** (*Data Manipulation Language*, lenguaje de manipulación de datos): consulta y modifica el **contenido** de esas estructuras. Sus sentencias principales son `INSERT`, `UPDATE`, `DELETE`, `MERGE` y, según la clasificación que se use, `SELECT`.

Una analogía útil: el DDL construye y remodela el edificio (paredes, habitaciones, puertas); el DML mueve los muebles y las personas que viven en él. Remodelar un edificio habitado exige cerrar temporalmente algunas zonas, y lo mismo ocurre con el DDL sobre una base de datos en uso.

Para un DBA, entender la diferencia entre ambos no es una cuestión de vocabulario:

- El **DDL** modifica el **diccionario de datos**, toma **bloqueos fuertes**, invalida planes de ejecución y código dependiente, y en Oracle **confirma implícitamente la transacción**. Un `ALTER TABLE` mal planificado puede detener una aplicación completa.
- El **DML** genera **registro de transacciones** (WAL o redo), **información de deshacer** (versiones de fila o undo), bloqueos de fila y trabajo de mantenimiento posterior. Un `UPDATE` masivo mal diseñado puede saturar el disco, provocar retrasos en las réplicas o llenar el tablespace de undo.
- Ambos son el núcleo de la **gestión de cambios**: cada despliegue de una aplicación implica DDL y DML que el DBA debe revisar, planificar y, si algo falla, revertir.

---

## 2. Fundamentos y conceptos

### 2.1. Los sublenguajes de SQL

| Sublenguaje | Propósito | Sentencias principales |
| --- | --- | --- |
| **DDL** | Definir estructuras | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `COMMENT` |
| **DML** | Manipular datos | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DQL** (*Data Query Language*) | Consultar datos | `SELECT` |
| **DCL** (*Data Control Language*) | Controlar permisos | `GRANT`, `REVOKE` |
| **TCL** (*Transaction Control Language*) | Controlar transacciones | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

La clasificación **no es universal**. La documentación de Oracle incluye `SELECT` dentro del DML ("consultar o manipular datos") y considera `GRANT`/`REVOKE` como DDL, porque modifican el diccionario. Otras fuentes separan DQL y DCL. Lo importante no es la etiqueta, sino el **comportamiento** de cada sentencia: si modifica el diccionario o los datos, qué bloqueos toma y cómo se relaciona con las transacciones.

### 2.2. Qué distingue al DDL del DML

| Característica | DDL | DML |
| --- | --- | --- |
| Objeto que modifica | Metadatos (diccionario de datos) | Filas de datos de usuario |
| Unidad típica de trabajo | Un objeto completo | Un conjunto de filas |
| Bloqueos | Fuertes, sobre el objeto completo | De fila (y bloqueos de tabla compatibles entre sí) |
| Efecto sobre otras sesiones | Puede bloquear todo acceso al objeto | Normalmente solo bloquea las filas modificadas |
| Invalidación | Invalida planes de ejecución y objetos dependientes | No invalida estructuras |
| Transacciones | Oracle: confirmación implícita. PostgreSQL: transaccional en general | Transaccional en ambos motores |
| Frecuencia en producción | Baja (despliegues, mantenimiento) | Continua (operación del negocio) |

### 2.3. El diccionario de datos como destino del DDL

Toda estructura de la base existe porque hay **filas que la describen** en el diccionario de datos (catálogo del sistema). Ejecutar DDL es, internamente, **ejecutar DML sobre el diccionario**:

- **PostgreSQL:** `CREATE TABLE` inserta filas en `pg_class` (la tabla), `pg_attribute` (sus columnas), `pg_type` (su tipo compuesto), `pg_constraint` (sus restricciones), `pg_depend` (sus dependencias), entre otros catálogos. Además crea un archivo de datos vacío en disco.
- **Oracle Database:** `CREATE TABLE` modifica tablas internas del diccionario (como `OBJ$`, `TAB$`, `COL$`, `SEG$`) mediante sentencias internas llamadas **SQL recursivo**, y reserva espacio (un **segmento**) en un tablespace, salvo que actúe la creación diferida de segmentos.

El DBA consulta el diccionario a través de vistas (`information_schema` en ambos motores, catálogos `pg_*` en PostgreSQL, vistas `DBA_*`, `ALL_*`, `USER_*` en Oracle), nunca modificándolo directamente.

### 2.4. Sentencias declarativas

SQL es un lenguaje **declarativo**: una sentencia DML describe **qué** filas se quieren modificar, no **cómo** encontrarlas. El **optimizador** decide el camino (recorrer la tabla completa, usar un índice, en qué orden). Por eso un `UPDATE` o un `DELETE` tienen plan de ejecución igual que un `SELECT`, y pueden ser lentos por las mismas razones.

### 2.5. Atomicidad a nivel de sentencia

Ambos motores garantizan que **cada sentencia DML es atómica**: si un `UPDATE` que afecta a 10 000 filas falla en la fila 9 000 (por ejemplo, por violar una restricción), **ninguna** de las 10 000 queda modificada. Lo que cambia entre motores es el efecto sobre la transacción en curso:

- **Oracle:** se revierte solo la sentencia fallida; los cambios anteriores de la transacción siguen vigentes y la transacción puede continuar.
- **PostgreSQL:** la transacción completa queda en estado **abortado**; cualquier sentencia posterior falla con `current transaction is aborted` hasta ejecutar `ROLLBACK` (o volver a un `SAVEPOINT`).

---

## 3. Arquitectura y componentes

### 3.1. Sentencias DDL principales

| Sentencia | Función | Observaciones |
| --- | --- | --- |
| `CREATE` | Crea un objeto | Tablas, índices, vistas, secuencias, esquemas, funciones, usuarios/roles |
| `ALTER` | Modifica un objeto existente | Añadir o cambiar columnas, restricciones, parámetros de almacenamiento, renombrar |
| `DROP` | Elimina un objeto y sus datos | `CASCADE` elimina también los dependientes (con matices por motor) |
| `TRUNCATE` | Vacía una tabla eliminando todas sus filas | Se clasifica como DDL por su mecanismo, aunque su efecto se parece a `DELETE` |
| `RENAME` | Cambia el nombre | En PostgreSQL es una forma de `ALTER ... RENAME` |
| `COMMENT` | Documenta un objeto en el diccionario | Útil para el diccionario de datos funcional |

### 3.2. Sentencias DML principales

| Sentencia | Función | Variantes relevantes |
| --- | --- | --- |
| `INSERT` | Añade filas | Fila a fila (`VALUES`), desde consulta (`INSERT ... SELECT`), multitabla (`INSERT ALL`, Oracle) |
| `UPDATE` | Modifica valores de filas existentes | Con subconsultas o, en PostgreSQL, `UPDATE ... FROM` |
| `DELETE` | Elimina filas | Con condición; sin condición elimina todas, fila a fila |
| `MERGE` | Combina insertar, actualizar y borrar según coincidencias con un origen | Oracle desde 9i; PostgreSQL desde la versión 15 |
| `INSERT ... ON CONFLICT` | Inserta o, si hay conflicto de unicidad, actualiza o ignora (*upsert*) | Específico de PostgreSQL |
| `COPY` | Carga y exportación masiva | Específico de PostgreSQL; no es DML estándar pero inserta filas |

La cláusula **`RETURNING`** devuelve los valores de las filas afectadas en la misma sentencia (por ejemplo, el identificador generado). En PostgreSQL funciona en `INSERT`, `UPDATE`, `DELETE` y, desde la versión 17, en `MERGE`; PostgreSQL 18 permite además referenciar valores anteriores y nuevos (`OLD`/`NEW`). En Oracle, `RETURNING ... INTO` se usa principalmente desde PL/SQL o desde la interfaz del cliente.

### 3.3. Componentes del motor que intervienen

| Componente | Papel en DDL | Papel en DML |
| --- | --- | --- |
| **Analizador y optimizador** | Valida la sentencia y los permisos | Valida y elige el plan de ejecución |
| **Diccionario de datos** | Se modifica | Se consulta (para conocer la estructura) |
| **Gestor de bloqueos** | Bloqueos exclusivos sobre el objeto | Bloqueos de fila y de tabla compatibles |
| **Caché de datos** (`shared_buffers` / *buffer cache*) | Páginas del diccionario y, si hay reescritura, de la tabla | Páginas de datos e índices modificadas |
| **Registro de transacciones** (WAL / redo) | Registra los cambios en el diccionario y, si hay reescritura, en los datos | Registra cada cambio de fila e índice |
| **Información de deshacer** | PostgreSQL: versiones antiguas del catálogo. Oracle: undo del SQL recursivo | PostgreSQL: versiones de fila en la tabla. Oracle: tablespace de undo |
| **Cachés de metadatos y planes** | Se invalidan | Se reutilizan |

### 3.4. Dependencias entre objetos

Los objetos de una base dependen unos de otros: una vista depende de sus tablas, una función de las tablas que usa, un índice de su tabla, una clave foránea de dos tablas. El motor registra estas dependencias:

- **PostgreSQL:** en el catálogo `pg_depend`. Por defecto, `DROP` se niega a eliminar un objeto del que dependen otros (`RESTRICT`); con `CASCADE` los elimina también.
- **Oracle Database:** en el diccionario, visible en `DBA_DEPENDENCIES`. Cuando se modifica una tabla, los objetos PL/SQL y vistas que dependen de ella pueden quedar en estado **`INVALID`**; Oracle intenta **recompilarlos automáticamente** en su siguiente uso. `DROP TABLE` elimina índices, restricciones y triggers de la tabla, y deja inválidas las vistas y el código que la referencian.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de ejecución de una sentencia DDL

De forma general, una sentencia `ALTER TABLE` sigue estos pasos:

1. **Análisis:** se valida la sintaxis, la existencia del objeto y los privilegios.
2. **Adquisición de bloqueos:** se solicita un bloqueo fuerte sobre el objeto. Si otra sesión lo está usando, el DDL **espera** (PostgreSQL) o **falla de inmediato** (Oracle, por defecto).
3. **Modificación del diccionario:** se actualizan las filas del catálogo que describen el objeto.
4. **Trabajo físico, si lo requiere:** algunos cambios solo tocan metadatos; otros obligan a **reescribir la tabla completa** y reconstruir sus índices.
5. **Invalidación:** se notifica a todas las sesiones que sus metadatos y planes guardados del objeto ya no son válidos.
6. **Confirmación:** en Oracle se confirma automáticamente; en PostgreSQL, al confirmar la transacción que contiene el DDL.

### 4.2. DDL y transacciones: la diferencia más importante entre motores

#### Oracle Database: confirmación implícita

Toda sentencia DDL en Oracle ejecuta un **`COMMIT` implícito antes** de comenzar y **otro después** de terminar (incluso si el DDL falla, el `COMMIT` previo ya ocurrió). Consecuencias:

- Cualquier DML pendiente de la transacción **queda confirmado** al ejecutar un DDL, aunque el programador pensara revertirlo después.
- **No se puede revertir un DDL con `ROLLBACK`.** Un `DROP TABLE` o `TRUNCATE` ejecutado por error no se deshace con `ROLLBACK`; se recupera con otros mecanismos (papelera de reciclaje, Flashback, backups).
- Un script de despliegue que falla a mitad deja la base en un **estado intermedio**: los DDL anteriores al error ya están aplicados.

#### PostgreSQL: DDL transaccional

En PostgreSQL, la mayoría de las sentencias DDL son **transaccionales**: pueden ejecutarse dentro de `BEGIN ... COMMIT` junto con DML, y un `ROLLBACK` deshace todo, incluida la creación o eliminación de tablas. Esto es posible porque el catálogo del sistema es un conjunto de tablas más, gestionadas con el mismo MVCC que los datos de usuario.

Hay excepciones que no pueden ejecutarse dentro de un bloque de transacción, entre ellas `CREATE DATABASE`, `DROP DATABASE`, `CREATE TABLESPACE`, `CREATE INDEX CONCURRENTLY`, `REINDEX ... CONCURRENTLY`, `VACUUM` y `ALTER SYSTEM`.

| Escenario | Oracle | PostgreSQL |
| --- | --- | --- |
| `INSERT` pendiente + `CREATE TABLE` + `ROLLBACK` | El `INSERT` y la tabla quedan confirmados | Se deshacen ambos |
| Script de migración que falla en el paso 5 de 10 | Pasos 1 a 4 aplicados | Si todo estaba en una transacción, nada se aplica |
| `DROP TABLE` por error | Papelera de reciclaje o Flashback, si están disponibles | `ROLLBACK` si la transacción sigue abierta; si no, backups |

### 4.3. Bloqueos que toma el DDL

#### PostgreSQL

PostgreSQL define ocho modos de bloqueo de tabla. La mayoría de las variantes de `ALTER TABLE`, así como `DROP TABLE`, `TRUNCATE` y `VACUUM FULL`, requieren **`ACCESS EXCLUSIVE`**, el único modo que entra en conflicto incluso con un `SELECT` (que toma `ACCESS SHARE`). Algunas operaciones usan modos menores: `CREATE INDEX` toma `SHARE` (bloquea escrituras, permite lecturas) y `CREATE INDEX CONCURRENTLY` toma `SHARE UPDATE EXCLUSIVE` (permite lecturas y escrituras).

El riesgo más importante es la **cola de bloqueos**:

```text
1. Sesión A: transacción larga que hizo SELECT sobre "pedido"  -> tiene ACCESS SHARE
2. Sesión B: ALTER TABLE pedido ...                          -> pide ACCESS EXCLUSIVE, espera a A
3. Sesiones C, D, E...: SELECT sobre "pedido"                -> piden ACCESS SHARE, esperan detrás de B
```

Aunque el `ALTER TABLE` en sí tardaría milisegundos, mientras espera **bloquea a todas las sesiones que llegan después**, incluso las de solo lectura. La aplicación se detiene. La defensa estándar es fijar un **`lock_timeout`** corto antes del DDL, para que falle rápido en lugar de formar la cola, y reintentarlo.

#### Oracle Database

El DDL en Oracle necesita un **bloqueo DDL exclusivo** sobre el objeto y un bloqueo de tabla (TM) en modo exclusivo. Si alguna transacción tiene filas modificadas sin confirmar en esa tabla, el DDL falla de inmediato con:

```text
ORA-00054: resource busy and acquire with NOWAIT specified or timeout expired
```

El parámetro **`DDL_LOCK_TIMEOUT`** (por defecto `0`) permite que el DDL espere un número de segundos antes de fallar. Las lecturas no se bloquean, porque las consultas en Oracle no toman bloqueos sobre las filas que leen.

Además, muchas operaciones admiten la cláusula **`ONLINE`**, que permite el DML concurrente durante la operación: `CREATE INDEX ... ONLINE`, `ALTER INDEX ... REBUILD ONLINE`, `ALTER TABLE ... MOVE ONLINE` (desde 12.2) y la redefinición en línea con el paquete `DBMS_REDEFINITION`. Varias de estas operaciones en línea requieren **Enterprise Edition**.

### 4.4. Cambios solo de metadatos frente a cambios con reescritura

El costo real de un `ALTER TABLE` depende de si el motor puede limitarse a actualizar el diccionario o debe reescribir los datos:

| Operación | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Añadir columna nullable sin valor por defecto | Solo metadatos | Solo metadatos |
| Añadir columna con valor por defecto constante | Solo metadatos desde la versión 11 (valor guardado en el catálogo) | Solo metadatos: desde 11g si es `NOT NULL`, desde 12c también si es nullable |
| Añadir columna con valor por defecto volátil (`random()`, `clock_timestamp()`) | Reescribe la tabla | No aplica de la misma forma |
| Eliminar columna | Solo metadatos: la columna queda oculta; el espacio se recupera en reescrituras posteriores | `SET UNUSED` es solo metadatos; `DROP COLUMN` recorre y modifica todos los bloques |
| Ampliar `VARCHAR(n)` | Solo metadatos | Solo metadatos |
| Cambiar el tipo de una columna a uno incompatible | Reescribe tabla e índices | Requiere columna vacía o datos compatibles; los cambios de fondo se hacen con migración o redefinición |
| Añadir `NOT NULL` | Recorre la tabla para validar (con `ACCESS EXCLUSIVE`) | Recorre la tabla para validar |
| Mover la tabla a otro tablespace | Reescribe (`ALTER TABLE ... SET TABLESPACE`) | Reescribe (`ALTER TABLE ... MOVE`), invalida los índices salvo `ONLINE` o `UPDATE INDEXES` |

Conocer esta tabla para la versión exacta de producción es lo que separa un despliegue de segundos de uno de horas con la aplicación detenida.

### 4.5. Invalidación de cachés y planes

Tras un DDL, las sesiones no pueden seguir usando la descripción antigua del objeto:

- **PostgreSQL:** el backend que ejecuta el DDL emite **mensajes de invalidación**; cada backend los procesa y descarta sus entradas de la caché de relaciones (*relcache*) y de catálogo (*catcache*). Las sentencias preparadas y los planes guardados en funciones PL/pgSQL se **replanifican** en su siguiente ejecución.
- **Oracle Database:** los cursores compartidos de la **library cache** (en la *shared pool*) que dependen del objeto se invalidan y deben **analizarse de nuevo** (*hard parse*). Los objetos PL/SQL dependientes quedan `INVALID` y se recompilan en su siguiente uso. Ejecutar DDL en horas de alta concurrencia puede provocar una ráfaga de análisis y esperas en la shared pool.

### 4.6. Ciclo de ejecución de una sentencia DML

Un `UPDATE` típico sigue estos pasos:

1. **Análisis y optimización:** se elige un plan para localizar las filas.
2. **Lectura de las filas candidatas** desde la caché de datos (o desde disco).
3. **Bloqueo de cada fila** que se modificará. Si otra transacción no confirmada la tiene bloqueada, se **espera**.
4. **Generación de información de deshacer** para poder revertir y ofrecer lecturas consistentes.
5. **Modificación de la fila** y de las entradas de índice afectadas, en la caché de datos.
6. **Registro del cambio** en el registro de transacciones (WAL / redo).
7. **Evaluación de restricciones y triggers.**
8. Las páginas modificadas se escriben a disco **más tarde**; la durabilidad la garantiza el registro de transacciones en el `COMMIT`.

Lo que cambia radicalmente entre motores es el paso 4 y el 5.

### 4.7. Cómo implementa cada motor `UPDATE` y `DELETE`

#### PostgreSQL: nuevas versiones de fila

PostgreSQL implementa MVCC guardando **varias versiones de cada fila en la propia tabla**:

- **`INSERT`:** crea una versión de fila (*tupla*) cuyo campo `xmin` contiene el identificador de la transacción que la creó.
- **`DELETE`:** **no borra físicamente** la tupla; escribe en su campo `xmax` el identificador de la transacción que la eliminó. Para las transacciones que empezaron antes, la fila sigue visible.
- **`UPDATE`:** equivale a un `DELETE` más un `INSERT`: marca la versión antigua con `xmax` y **escribe una versión nueva completa** de la fila. Si la tabla tiene índices, normalmente también se añaden entradas de índice apuntando a la nueva versión.
- Las versiones que ya ninguna transacción puede ver son **tuplas muertas** (*dead tuples*). Ocupan espacio hasta que **`VACUUM`** (o el proceso automático `autovacuum`) las marca como reutilizables. Si no se limpian, la tabla y sus índices crecen sin control: es la **hinchazón** (*bloat*).
- Optimización **HOT** (*Heap-Only Tuple*): si el `UPDATE` no modifica ninguna columna indexada y hay espacio libre en la misma página, la nueva versión se guarda en esa página **sin crear entradas nuevas en los índices**. Dejar espacio libre en las páginas (parámetro de tabla `fillfactor`) favorece las actualizaciones HOT.

#### Oracle Database: modificación en el lugar con undo

Oracle mantiene **una sola versión actual** de cada fila en el bloque de datos y guarda la información para reconstruir versiones anteriores en el **tablespace de undo**:

- **`INSERT`:** escribe la fila en un bloque; en el undo guarda la información para borrarla (muy poca).
- **`UPDATE`:** guarda en el undo los **valores anteriores de las columnas modificadas** y modifica la fila **en el lugar**. Si la fila crece y no cabe en el bloque, se produce **migración de fila** (ver [S4D1](S4D1_TIPOS_DATOS.md)).
- **`DELETE`:** marca la fila como borrada en el bloque y guarda en el undo **la fila completa**, para poder reinsertarla en un `ROLLBACK`. Por eso `DELETE` es la operación DML que más undo y redo genera en Oracle.
- Las consultas que necesitan una versión anterior la **reconstruyen** aplicando el undo (lectura consistente). Si el undo necesario ya se sobrescribió, la consulta falla con **`ORA-01555: snapshot too old`**.
- Cada bloque guarda en su cabecera una **lista de transacciones interesadas** (*ITL*, *Interested Transaction List*) con las transacciones que tienen filas bloqueadas en él; los bloqueos de fila de Oracle son un byte en la fila que apunta a esa lista, no una estructura en memoria.

| Aspecto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Dónde vive la versión anterior | En la propia tabla (tupla antigua) | En el tablespace de undo |
| Costo de `UPDATE` | Fila completa nueva (+ índices, salvo HOT) | Solo las columnas modificadas en el undo |
| Costo de `DELETE` | Marcar `xmax` (barato en el momento) | Copia completa de la fila al undo |
| Limpieza posterior | `VACUUM` / `autovacuum` | Automática; el undo caduca según `UNDO_RETENTION` |
| Riesgo típico | Hinchazón de tablas e índices | `ORA-01555` y crecimiento del tablespace de undo |

### 4.8. `DELETE`, `TRUNCATE` y `DROP`

Las tres sentencias eliminan datos, con mecanismos muy distintos:

| Característica | `DELETE` (DML) | `TRUNCATE` (DDL) | `DROP` (DDL) |
| --- | --- | --- | --- |
| Qué elimina | Filas seleccionadas (o todas) | Todas las filas | La tabla completa (estructura y datos) |
| Mecanismo | Fila a fila, con undo y registro por fila | Desasigna el almacenamiento completo | Elimina el objeto del diccionario y su almacenamiento |
| Velocidad en tablas grandes | Lenta | Muy rápida | Muy rápida |
| Triggers de fila `DELETE` | Se disparan | No se disparan | No aplica |
| Espacio | PostgreSQL: requiere `VACUUM`. Oracle: el espacio queda en el segmento, la marca de agua alta (*HWM*) no baja | Se libera; en Oracle, la marca de agua alta se reinicia | Se libera (salvo papelera de reciclaje en Oracle) |
| ¿Se puede revertir? | Sí, con `ROLLBACK` | **Oracle: no.** PostgreSQL: sí, dentro de una transacción | **Oracle: no** (papelera o Flashback). PostgreSQL: sí, dentro de una transacción |
| Con claves foráneas que referencian la tabla | Se verifica fila a fila | Oracle: falla si hay claves foráneas habilitadas (salvo `CASCADE` desde 12c). PostgreSQL: falla salvo `CASCADE` | Requiere `CASCADE CONSTRAINTS` (Oracle) o `CASCADE` (PostgreSQL) |

Detalles internos:

- **PostgreSQL `TRUNCATE`:** asigna a la tabla un **archivo nuevo vacío** (nuevo `relfilenode`) y programa la eliminación del archivo antiguo cuando la transacción confirma. Por eso es reversible y por eso necesita `ACCESS EXCLUSIVE`. No es "seguro para MVCC": una transacción que empezó antes verá la tabla vacía.
- **Oracle `TRUNCATE`:** reinicia la **marca de agua alta** (*High Water Mark*, el límite hasta el que el segmento ha tenido datos y que los recorridos completos leen) y libera las extensiones, salvo `REUSE STORAGE`. Genera muy poco undo y redo.
- **Oracle `DROP TABLE`:** si la **papelera de reciclaje** (*recycle bin*) está activa (parámetro `RECYCLEBIN`, activo por defecto), la tabla solo se renombra (nombres `BIN$...`) y puede recuperarse con `FLASHBACK TABLE ... TO BEFORE DROP`. `DROP TABLE ... PURGE` la elimina definitivamente. PostgreSQL no tiene papelera de reciclaje.

### 4.9. DML masivo: rutas de carga especiales

Insertar millones de filas por el camino normal (fila a fila, con undo, registro completo y mantenimiento de índices) es costoso. Ambos motores ofrecen rutas especiales:

- **Oracle — inserción de ruta directa** (*direct-path insert*): con la indicación `/*+ APPEND */` en `INSERT ... SELECT`, o en cargas con SQL\*Loader o Data Pump, las filas se escriben **por encima de la marca de agua alta**, saltando la caché de datos y generando un undo mínimo. Toma un bloqueo exclusivo de la tabla hasta el `COMMIT`. Combinada con **`NOLOGGING`**, minimiza el redo, pero esos datos **no son recuperables** desde los backups anteriores ni se transmiten a una standby de Data Guard (por eso muchas bases de producción activan `FORCE LOGGING`).
- **PostgreSQL — `COPY`:** carga masiva mucho más eficiente que `INSERT` fila a fila. Las **tablas `UNLOGGED`** no escriben WAL (más rápidas), pero se **vacían tras una caída** y no se replican. Con `wal_level = minimal`, un `COPY` sobre una tabla creada o truncada en la misma transacción puede omitir el WAL.

---

## 5. Conceptos técnicos importantes

### 5.1. Volumen de registro y efectos en la infraestructura

Cada cambio DML genera WAL o redo proporcional al volumen modificado. Un `UPDATE` de 50 millones de filas puede generar decenas de gigabytes de registro, con efectos en cadena:

- **Archivado:** llenado del destino de archivos WAL o *archived redo logs*.
- **Réplicas:** retraso de aplicación en standbys y réplicas.
- **Backups:** más volumen en los backups incrementales y en la recuperación a un punto en el tiempo.
- **Checkpoints** más frecuentes y más E/S.

### 5.2. Transacciones largas

Un DML masivo ejecutado en una sola transacción mantiene bloqueos y recursos durante toda su duración:

- **PostgreSQL:** mientras una transacción está abierta, `VACUUM` no puede limpiar las tuplas muertas que esa transacción aún podría ver, **en toda la base**: una sola transacción larga provoca hinchazón en tablas que no toca.
- **Oracle:** el undo de una transacción activa no puede liberarse; un tablespace de undo insuficiente produce `ORA-30036` (no se puede extender el segmento de undo) o, para otras sesiones, `ORA-01555`.
- **Ambos:** un `ROLLBACK` de una transacción enorme puede tardar tanto como la operación original (o más).

La práctica habitual es procesar el DML masivo **por lotes**, confirmando cada cierto número de filas, con un mecanismo para reanudar si se interrumpe. Confirmar en cada fila, en cambio, multiplica el costo de cada `COMMIT`.

### 5.3. Triggers de DDL y auditoría de cambios de estructura

Los cambios de estructura deben quedar registrados:

- **PostgreSQL:** los **event triggers** (`CREATE EVENT TRIGGER`) se disparan ante eventos DDL (`ddl_command_start`, `ddl_command_end`, `sql_drop`, `table_rewrite`) y permiten registrar o impedir cambios. El parámetro `log_statement = 'ddl'` escribe todo DDL en el log del servidor. La extensión `pgaudit` ofrece auditoría más completa.
- **Oracle Database:** los **triggers de sistema** sobre eventos DDL (`BEFORE DDL ON SCHEMA`, `AFTER CREATE ON DATABASE`) y la **auditoría unificada** (*Unified Auditing*), con políticas que registran sentencias DDL en `UNIFIED_AUDIT_TRAIL`.

### 5.4. Obtener el DDL de los objetos existentes

El DBA necesita con frecuencia reconstruir la definición de un objeto (para documentar, comparar entornos o migrar):

- **PostgreSQL:** `pg_dump --schema-only` genera el DDL de un esquema o base; funciones como `pg_get_indexdef`, `pg_get_viewdef` y `pg_get_constraintdef` devuelven la definición de objetos concretos.
- **Oracle Database:** el paquete `DBMS_METADATA` (`DBMS_METADATA.GET_DDL`) devuelve el DDL de cualquier objeto; Data Pump puede exportar solo metadatos (`CONTENT=METADATA_ONLY`).

### 5.5. Gestión de cambios de esquema (migraciones)

En entornos profesionales, el DDL no se ejecuta "a mano" en producción. Se gestiona como código:

- **Scripts de migración versionados**, guardados en un repositorio, que se aplican en orden y se registran en una tabla de control. Herramientas habituales: Flyway, Liquibase, o los mecanismos de migración de los frameworks de desarrollo.
- **Mismo script en todos los entornos** (desarrollo, pruebas, producción), para que el despliegue en producción sea una repetición de algo ya probado.
- **Scripts de reversión** (*rollback scripts*) cuando sea posible, especialmente en Oracle, donde el DDL no puede revertirse con `ROLLBACK`.
- **Cambios compatibles hacia atrás** (*expand and contract*): primero se añade la estructura nueva sin romper la antigua, se migra la aplicación y los datos, y solo después se elimina lo antiguo. Permite desplegar sin detener el servicio.
- En Oracle existe además la **redefinición basada en ediciones** (*Edition-Based Redefinition*), que permite tener versiones paralelas de código PL/SQL y vistas durante una actualización en caliente.

### 5.6. DML y concurrencia: bloqueos de fila

- Dos transacciones que modifican **filas distintas** no se bloquean entre sí en ninguno de los dos motores.
- Si modifican **la misma fila**, la segunda espera hasta que la primera confirme o revierta.
- En ambos motores, **las lecturas no bloquean a las escrituras ni las escrituras a las lecturas**, gracias a MVCC.
- Los **bloqueos mutuos** (*deadlocks*) se detectan automáticamente: el motor elige una de las transacciones y la hace fallar (`ORA-00060` en Oracle; `deadlock detected` en PostgreSQL). Su causa habitual es que dos procesos modifican las mismas filas en **orden distinto**.

El detalle del control de transacciones se desarrolla en [S4D5](S4D5_TRANSACCIONES_BASICAS.md).

---

## 6. Ejemplos ilustrativos

### 6.1. DDL dentro de una transacción (diferencia entre motores)

```sql
-- PostgreSQL: todo se deshace
BEGIN;
CREATE TABLE auditoria_temp (id BIGINT, detalle TEXT);
INSERT INTO auditoria_temp VALUES (1, 'prueba');
ALTER TABLE cliente ADD COLUMN segmento VARCHAR(20);
ROLLBACK;
-- Resultado: auditoria_temp no existe y cliente no tiene la columna segmento
```

```sql
-- Oracle: cada DDL confirma implícitamente
INSERT INTO cliente (cliente_id, nombre) VALUES (100, 'Ana');
CREATE TABLE auditoria_temp (id NUMBER, detalle VARCHAR2(200));  -- COMMIT implícito antes y después
ROLLBACK;
-- Resultado: la fila de Ana está confirmada y la tabla auditoria_temp existe
```

Ilustra por qué un script de despliegue en Oracle debe diseñarse pensando que **cada DDL es un punto sin retorno**.

### 6.2. DDL protegido contra la cola de bloqueos (PostgreSQL)

```sql
SET lock_timeout = '3s';
ALTER TABLE pedido ADD COLUMN canal VARCHAR(20);
-- Si en 3 segundos no obtiene ACCESS EXCLUSIVE, falla con
-- "canceling statement due to lock timeout" en lugar de bloquear la aplicación
```

```sql
-- Oracle: esperar hasta 10 segundos en lugar de fallar con ORA-00054 de inmediato
ALTER SESSION SET DDL_LOCK_TIMEOUT = 10;
ALTER TABLE pedido ADD (canal VARCHAR2(20 CHAR));
```

Ambos son ejemplos de cómo el DBA **controla el tiempo de espera** del DDL en vez de dejarlo al azar.

### 6.3. Añadir una columna con valor por defecto sin reescritura

```sql
-- PostgreSQL 11+: solo metadatos; el valor 'WEB' se guarda en el catálogo
ALTER TABLE pedido ADD COLUMN origen VARCHAR(10) NOT NULL DEFAULT 'WEB';

-- Oracle 12c+: solo metadatos
ALTER TABLE pedido ADD (origen VARCHAR2(10 CHAR) DEFAULT 'WEB' NOT NULL);
```

En versiones antiguas de ambos motores, la misma sentencia reescribía cada fila de la tabla.

### 6.4. Índices sin bloquear la escritura

```sql
-- PostgreSQL: permite INSERT/UPDATE/DELETE concurrentes; no puede ir dentro de BEGIN ... COMMIT
CREATE INDEX CONCURRENTLY idx_pedido_cliente ON pedido (cliente_id);

-- Oracle: permite DML concurrente durante la creación
CREATE INDEX idx_pedido_cliente ON pedido (cliente_id) ONLINE;
```

Si `CREATE INDEX CONCURRENTLY` falla, deja un índice marcado como **inválido** (`indisvalid = false` en `pg_index`) que hay que eliminar y volver a crear.

### 6.5. `MERGE` e *upsert*

```sql
-- Sintaxis estándar: válida conceptualmente en Oracle y en PostgreSQL 15+
MERGE INTO inventario i
USING movimiento_diario m
   ON (i.producto_id = m.producto_id)
WHEN MATCHED THEN
     UPDATE SET stock = i.stock + m.cantidad   -- PostgreSQL no admite alias en la columna destino
WHEN NOT MATCHED THEN
     INSERT (producto_id, stock) VALUES (m.producto_id, m.cantidad);
```

```sql
-- PostgreSQL: upsert basado en una restricción de unicidad
INSERT INTO inventario (producto_id, stock)
VALUES (501, 10)
ON CONFLICT (producto_id)
DO UPDATE SET stock = inventario.stock + EXCLUDED.stock;
```

`MERGE` combina varias operaciones en una sola sentencia atómica. En PostgreSQL, `INSERT ... ON CONFLICT` está diseñado para ser seguro bajo concurrencia frente a inserciones simultáneas de la misma clave; `MERGE` no ofrece esa misma garantía y puede fallar por violación de unicidad si otra sesión inserta la misma clave al mismo tiempo.

### 6.6. Ver las versiones de fila en PostgreSQL

```sql
SELECT ctid, xmin, xmax, producto_id, stock
FROM   inventario
WHERE  producto_id = 501;
-- Tras un UPDATE confirmado, ctid (posición física) cambia: es una tupla nueva

-- Tuplas vivas y muertas por tabla
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM   pg_stat_user_tables
ORDER  BY n_dead_tup DESC;
```

Permite observar el mecanismo descrito en la sección 4.7: cada `UPDATE` produce una nueva versión y deja una tupla muerta pendiente de `VACUUM`.

### 6.7. Papelera de reciclaje en Oracle

```sql
DROP TABLE pedido_historico;               -- la tabla pasa a la papelera (BIN$...)
SELECT object_name, original_name, droptime FROM user_recyclebin;
FLASHBACK TABLE pedido_historico TO BEFORE DROP;   -- recuperada con sus datos

DROP TABLE pedido_temporal PURGE;          -- eliminación definitiva, sin papelera
```

La papelera no es un sustituto del backup: el espacio que ocupa se reclama automáticamente cuando el tablespace lo necesita.

### 6.8. DML masivo por lotes

```sql
-- PostgreSQL 11+: procedimiento que borra por lotes con COMMIT intermedio
CREATE PROCEDURE purgar_logs_antiguos()
LANGUAGE plpgsql AS $$
DECLARE
    filas INTEGER;
BEGIN
    LOOP
        DELETE FROM log_aplicacion
        WHERE  ctid IN (SELECT ctid FROM log_aplicacion
                        WHERE  fecha < now() - INTERVAL '2 years'
                        LIMIT  10000);
        GET DIAGNOSTICS filas = ROW_COUNT;
        EXIT WHEN filas = 0;
        COMMIT;
    END LOOP;
END;
$$;
```

Ilustra el patrón de lotes: cada iteración es una transacción corta, que libera bloqueos, permite a `VACUUM` avanzar y reduce el impacto en las réplicas. Para purgas periódicas de grandes volúmenes, el **particionamiento** por fecha (y eliminar particiones completas) es una solución más eficiente, que se estudiará más adelante en el plan.

### 6.9. Extraer el DDL de un objeto

```sql
-- Oracle
SELECT DBMS_METADATA.GET_DDL('TABLE', 'PEDIDO', 'VENTAS') FROM dual;
```

```bash
# PostgreSQL: DDL de una tabla concreta, sin datos
pg_dump --schema-only --table=ventas.pedido --dbname=erp
```

---

## 7. Enfoque profesional DBA

- **Revisar todo DDL antes de producción:** para cada sentencia, saber qué bloqueo toma, si reescribe la tabla, cuánto tarda con el volumen real, qué invalida y cómo se revierte.
- **Conocer el comportamiento por versión:** las optimizaciones de "solo metadatos" y las operaciones en línea cambian entre versiones y ediciones (por ejemplo, Enterprise frente a Standard Edition en Oracle).
- **Controlar las esperas del DDL:** `lock_timeout` en PostgreSQL, `DDL_LOCK_TIMEOUT` en Oracle, y despliegues en ventanas de baja actividad.
- **Diseñar despliegues reversibles:** en Oracle, con scripts de reversión y respaldo previo de los objetos afectados (exportación o Flashback, si está disponible); en PostgreSQL, aprovechando el DDL transaccional cuando las operaciones lo permiten.
- **Gestionar el esquema como código:** migraciones versionadas, aplicadas por herramienta y nunca modificadas a mano en producción; detectar desviaciones entre entornos (*schema drift*).
- **Auditar el DDL:** registrar quién cambió qué estructura y cuándo (event triggers, `log_statement`, `pgaudit`, Unified Auditing).
- **Supervisar el efecto del DML:** hinchazón y `autovacuum` en PostgreSQL; tamaño y retención del undo en Oracle; volumen de WAL o redo generado; retraso de las réplicas.
- **Gobernar el DML masivo:** exigir procesamiento por lotes, ventanas de ejecución, estimación de redo o WAL y plan de reversión para purgas, migraciones de datos y correcciones manuales.
- **Usar con criterio las rutas rápidas:** `NOLOGGING`, cargas de ruta directa y tablas `UNLOGGED` aceleran las cargas a costa de la recuperabilidad; su uso debe acordarse con la estrategia de backup y alta disponibilidad.
- **Distinguir `DELETE`, `TRUNCATE` y `DROP`** en cada solicitud de "borrar datos", eligiendo la operación según volumen, necesidad de reversión, triggers e integridad referencial.
- **Separar privilegios:** las cuentas de aplicación normalmente solo necesitan DML; el DDL queda reservado a cuentas de despliegue o al propietario del esquema (principio de mínimo privilegio, visto en [S1D1](S1D1_ROLDBA.md)).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| DDL en Oracle dentro de un proceso con DML pendiente | Confirmación implícita no deseada | Separar DDL y DML; diseñar los scripts sabiendo que el DDL confirma |
| `ALTER TABLE` en PostgreSQL con transacciones largas abiertas | Cola de bloqueos que detiene la aplicación | `lock_timeout` corto y reintentos |
| DDL en Oracle sobre tablas con transacciones activas | `ORA-00054` | `DDL_LOCK_TIMEOUT` u operaciones `ONLINE` |
| `ALTER` que reescribe una tabla grande | Horas de bloqueo exclusivo, doble espacio en disco durante la operación | Verificar si es solo metadatos; usar técnicas en línea o por etapas |
| DDL en horas pico (Oracle) | Invalidaciones y ráfagas de *hard parse* | Ventanas de baja actividad |
| `CREATE INDEX CONCURRENTLY` fallido | Índice inválido que ocupa espacio y ralentiza escrituras | Comprobar `indisvalid` y recrear |
| `UPDATE` o `DELETE` sin `WHERE` | Modificación de toda la tabla | Revisión de scripts; en PostgreSQL, ejecutar dentro de `BEGIN` y verificar antes de `COMMIT` |
| DML masivo en una sola transacción | Hinchazón (PostgreSQL), `ORA-01555`/`ORA-30036` (Oracle), `ROLLBACK` larguísimo | Procesar por lotes |
| `UPDATE` frecuentes sobre columnas indexadas (PostgreSQL) | Hinchazón de índices, sin actualizaciones HOT | Revisar índices innecesarios y `fillfactor` |
| `DELETE` masivo para vaciar una tabla | Lento y genera mucho registro | `TRUNCATE` si no se necesitan triggers ni reversión selectiva |
| `TRUNCATE` en Oracle | No reversible con `ROLLBACK` | Confirmar el objetivo; backup previo |
| `NOLOGGING` o tablas `UNLOGGED` | Datos no recuperables tras una restauración o una caída; no replicados | `FORCE LOGGING` en bases con standby; uso solo para datos regenerables |
| Papelera de reciclaje considerada como backup | El espacio se purga automáticamente | Backups y Flashback como mecanismos reales |
| `MERGE` concurrente en PostgreSQL | Errores de unicidad bajo inserciones simultáneas | `INSERT ... ON CONFLICT` para *upsert* concurrente |
| Cambios manuales de esquema en producción | Desviación entre entornos, despliegues que fallan | Migraciones versionadas y auditoría de DDL |

---

## 9. Resumen conceptual

- **DDL** define y modifica **estructuras** (actúa sobre el diccionario de datos); **DML** consulta y modifica **datos**. La clasificación de algunas sentencias (`SELECT`, `GRANT`, `TRUNCATE`) varía según la fuente; lo importante es su comportamiento.
- Ejecutar DDL es, internamente, modificar el **diccionario de datos**; por eso toma **bloqueos fuertes** e **invalida** planes y objetos dependientes.
- **Oracle confirma implícitamente** la transacción antes y después de cada DDL: el DDL no se revierte con `ROLLBACK`. **PostgreSQL tiene DDL transaccional**, con algunas excepciones (`CREATE DATABASE`, `CREATE INDEX CONCURRENTLY`, `VACUUM`).
- En PostgreSQL, la mayoría de los `ALTER TABLE` piden `ACCESS EXCLUSIVE`, y la **cola de bloqueos** detrás de un DDL en espera puede detener la aplicación: se controla con `lock_timeout`. En Oracle, el DDL falla con `ORA-00054` si hay transacciones activas, salvo `DDL_LOCK_TIMEOUT` u operaciones `ONLINE`.
- El costo de un `ALTER` depende de si es **solo de metadatos** o exige **reescribir la tabla**, y eso cambia según el motor y la versión.
- Toda sentencia DML es **atómica**. Ante un error, Oracle revierte solo la sentencia; PostgreSQL deja la transacción abortada.
- **PostgreSQL** implementa `UPDATE` como una **versión nueva de la fila** y `DELETE` como una marca; las versiones antiguas se limpian con `VACUUM`. **Oracle** modifica **en el lugar** y guarda los valores anteriores en el **undo**.
- `DELETE`, `TRUNCATE` y `DROP` difieren en mecanismo, velocidad, triggers, espacio y posibilidad de reversión.
- El DML genera **WAL / redo** proporcional al volumen modificado, con efectos en archivado, réplicas y backups; el DML masivo debe hacerse **por lotes**.
- Las rutas rápidas de carga (`APPEND`, `NOLOGGING`, `COPY`, `UNLOGGED`) cambian velocidad por recuperabilidad.
- El DBA gestiona el DDL como **código versionado y auditado**, revisa el impacto de cada cambio y supervisa los efectos del DML sobre el almacenamiento y la concurrencia.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — SQL Commands (referencia de todas las sentencias)](https://www.postgresql.org/docs/current/sql-commands.html)
- [PostgreSQL — Data Definition](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL — Data Manipulation](https://www.postgresql.org/docs/current/dml.html)
- [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [PostgreSQL — Explicit Locking (modos de bloqueo de tabla)](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL — `lock_timeout` y parámetros de cliente](https://www.postgresql.org/docs/current/runtime-config-client.html)
- [PostgreSQL — CREATE INDEX (`CONCURRENTLY`)](https://www.postgresql.org/docs/current/sql-createindex.html)
- [PostgreSQL — MERGE](https://www.postgresql.org/docs/current/sql-merge.html)
- [PostgreSQL — INSERT (`ON CONFLICT`)](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL — TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
- [PostgreSQL — COPY](https://www.postgresql.org/docs/current/sql-copy.html)
- [PostgreSQL — Concurrency Control (MVCC)](https://www.postgresql.org/docs/current/mvcc.html)
- [PostgreSQL — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL — Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL — Event Triggers](https://www.postgresql.org/docs/current/event-triggers.html)

### Oracle Database

- [Oracle Database 19c — Concepts: SQL (tipos de sentencias)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/sql.html)
- [Oracle Database 19c — SQL Language Reference: Types of SQL Statements](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/Types-of-SQL-Statements.html)
- [Oracle Database 19c — SQL Language Reference: ALTER TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ALTER-TABLE.html)
- [Oracle Database 19c — SQL Language Reference: MERGE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/MERGE.html)
- [Oracle Database 19c — SQL Language Reference: TRUNCATE TABLE](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/TRUNCATE-TABLE.html)
- [Oracle Database 19c — Concepts: Data Concurrency and Consistency (bloqueos DML y DDL)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/data-concurrency-and-consistency.html)
- [Oracle Database 19c — Reference: `DDL_LOCK_TIMEOUT`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DDL_LOCK_TIMEOUT.html)
- [Oracle Database 19c — Administrator's Guide: Managing Undo](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-undo.html)
- [Oracle Database 19c — Administrator's Guide: Online Redefinition of Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Oracle Database 19c — Administrator's Guide: Using the Recycle Bin](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_METADATA`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_METADATA.html)
- [Oracle Database 19c — Security Guide: Unified Auditing](https://docs.oracle.com/en/database/oracle/oracle-database/19/dbseg/introduction-to-auditing.html)
- [Oracle Database 19c — Development Guide: Edition-Based Redefinition](https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html)

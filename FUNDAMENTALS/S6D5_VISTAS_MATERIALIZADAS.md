# Vistas materializadas

> **Mes 2 — SQL avanzado y programación de bases de datos.**
> **Alcance de este documento:** se estudian las **vistas materializadas**: consultas cuyo resultado se **almacena físicamente** y se **refresca** periódicamente o ante cambios. Se analizan su almacenamiento, los métodos de refresco (completo, incremental, concurrente, al confirmar), los registros de cambios de Oracle (*materialized view logs*), la **reescritura de consultas** (*query rewrite*), su consistencia y su costo operativo, con las profundas diferencias entre ambos motores: PostgreSQL ofrece un mecanismo sencillo de refresco completo, y Oracle un subsistema completo orientado a almacenes de datos y replicación. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai. Las vistas normales se estudiaron en [S6D4](S6D4_VISTAS.md); las cargas OLTP y OLAP en [S1D4](S1D4_OLTP_OLAP.md).

---

## 1. Introducción

Una **vista materializada** (*materialized view*, MV) es un objeto de la base de datos que almacena **el resultado** de una consulta, no solo su definición. Se comporta como una tabla para las lecturas, pero su contenido se obtiene ejecutando la consulta que la define y se **actualiza** (se **refresca**) mediante un proceso explícito o automático.

La diferencia con una vista normal es la que hay entre una receta y un plato ya preparado:

| Aspecto | Vista normal ([S6D4](S6D4_VISTAS.md)) | Vista materializada |
| --- | --- | --- |
| Qué se guarda | Solo la consulta | La consulta **y su resultado** |
| Costo de cada consulta | Se ejecuta la consulta completa | Se lee el resultado ya calculado |
| Frescura de los datos | Siempre actuales | **Actuales al momento del último refresco** |
| Espacio en disco | Ninguno | El del resultado (más sus índices) |
| Índices propios | No | Sí |
| Mantenimiento | Ninguno | Refrescos, monitoreo, espacio |

Las vistas materializadas intercambian **frescura y espacio** por **velocidad de lectura**. Son útiles cuando:

- Una consulta es **costosa** (agregaciones sobre millones de filas, joins de muchas tablas) y se ejecuta **con frecuencia**.
- Los usuarios toleran que los datos estén **algo desactualizados** (un panel de indicadores actualizado cada hora, un informe diario).
- Se quiere **descargar** el sistema transaccional de consultas analíticas ([S1D4](S1D4_OLTP_OLAP.md)).
- Se necesita una **copia local** de datos de otra base de datos (replicación mediante vistas materializadas sobre enlaces de base de datos, uso clásico en Oracle).

Historia breve: Oracle introdujo este concepto en la versión 7 con el nombre de **snapshots** (orientado a replicación) y lo amplió en 8i como **vistas materializadas**, con reescritura de consultas para almacenes de datos. PostgreSQL las incorporó en la versión **9.3**, con un diseño mucho más simple.

Para un DBA, las vistas materializadas son objetos que exigen **operación continua**: hay que programar sus refrescos, vigilar su duración y sus fallos, gestionar el espacio y los bloqueos que producen, y explicar a los usuarios de negocio **cuán actuales** son los datos que están viendo.

---

## 2. Fundamentos y conceptos

### 2.1. Terminología

| Término | Significado |
| --- | --- |
| **Consulta de definición** | La consulta cuyo resultado almacena la vista materializada |
| **Tablas base** (*master tables*, *detail tables*) | Las tablas que lee la consulta de definición |
| **Refresco** (*refresh*) | Proceso que actualiza el contenido de la vista materializada para reflejar los cambios en las tablas base |
| **Refresco completo** (*complete refresh*) | Volver a ejecutar la consulta completa y reemplazar todo el contenido |
| **Refresco incremental** (*fast refresh*, *incremental refresh*) | Aplicar solo los **cambios** ocurridos en las tablas base desde el último refresco |
| **Obsolescencia** (*staleness*) | Estado de una vista materializada cuyos datos ya no reflejan las tablas base |
| **Registro de vista materializada** (*materialized view log*, Oracle) | Tabla asociada a una tabla base donde se registran sus cambios para permitir el refresco incremental |
| **Reescritura de consultas** (*query rewrite*, Oracle) | Capacidad del optimizador de responder una consulta sobre las tablas base usando una vista materializada, **sin que la consulta la nombre** |

### 2.2. El dilema frescura frente a costo

Toda vista materializada implica una decisión sobre **cuándo** refrescarla:

| Estrategia | Frescura | Costo |
| --- | --- | --- |
| Refresco **manual o programado** (cada hora, cada noche) | Datos con la antigüedad del intervalo | Costo concentrado en el refresco; ninguno en las transacciones |
| Refresco **al confirmar** (*on commit*, Oracle) | Siempre actualizada | Cada transacción que modifica las tablas base paga parte del refresco al hacer `COMMIT` |
| Refresco **al ejecutar cada sentencia** (*on statement*, Oracle 12.2+) | Siempre actualizada, incluso antes del `COMMIT` | Cada sentencia DML sobre las tablas base paga el refresco |
| **Vista materializada en tiempo real** (Oracle 12.2+) | Las consultas combinan el contenido obsoleto con los cambios pendientes | Costo en cada consulta, sin refresco inmediato |

No existe una opción gratuita: o se tolera la obsolescencia, o se traslada el costo a las escrituras o a las lecturas.

### 2.3. Vista materializada, tabla de resumen y caché

Antes de las vistas materializadas (y todavía hoy, en muchos sistemas), el mismo objetivo se lograba con **tablas de resumen** mantenidas por procesos ETL o por triggers. Las vistas materializadas aportan respecto a ellas:

- La **definición** queda en el diccionario, vinculada a las tablas base (dependencias, documentación automática).
- El **refresco** es un mecanismo del motor, no código propio.
- En Oracle, el **refresco incremental** y la **reescritura de consultas** sin que las aplicaciones cambien.

A cambio, las tablas de resumen ofrecen **control total** sobre cómo y cuándo se actualizan (por ejemplo, incrementalmente en PostgreSQL, donde las vistas materializadas no lo permiten de forma nativa).

---

## 3. Arquitectura y componentes

### 3.1. PostgreSQL

#### Almacenamiento

- Una vista materializada es una relación con `relkind = 'm'` en `pg_class`, con su **propio archivo de datos** (una tabla *heap* normal) y, opcionalmente, **índices** propios.
- Su consulta de definición se guarda, como en las vistas normales, como una regla `_RETURN` en `pg_rewrite`.
- La vista `pg_matviews` muestra su definición y si está **poblada** (`ispopulated`).
- Tiene **estadísticas** propias, que mantiene `autovacuum` (o `ANALYZE` manual), y se incluye en las copias de seguridad físicas y lógicas.

#### Operaciones

| Operación | Efecto |
| --- | --- |
| `CREATE MATERIALIZED VIEW ... AS consulta [WITH DATA]` | Crea la vista y la **llena** ejecutando la consulta |
| `CREATE MATERIALIZED VIEW ... WITH NO DATA` | Crea la vista **vacía y no poblada**: consultarla produce un error hasta el primer refresco |
| `REFRESH MATERIALIZED VIEW nombre` | **Refresco completo**: vuelve a ejecutar la consulta y reemplaza todo el contenido |
| `REFRESH MATERIALIZED VIEW CONCURRENTLY nombre` | Refresco completo que **no bloquea las lecturas** (9.4+; sección 4.2) |
| `REFRESH MATERIALIZED VIEW ... WITH NO DATA` | Vacía la vista y la deja no poblada |
| `ALTER MATERIALIZED VIEW` | Cambia nombre, propietario, esquema, tablespace, parámetros de almacenamiento; **no** la consulta |

Limitaciones importantes del modelo de PostgreSQL:

- **No hay refresco incremental nativo:** cada refresco recalcula la consulta completa. La extensión externa **`pg_ivm`** (*Incremental View Maintenance*) ofrece mantenimiento incremental para ciertos tipos de consulta, pero no forma parte del núcleo.
- **No hay refresco automático:** el refresco se programa externamente (con `cron`, con la extensión **`pg_cron`**, con el planificador de la aplicación) o con triggers que lo lancen.
- **No hay reescritura de consultas:** las aplicaciones deben consultar la vista materializada **por su nombre**.
- **Privilegios de refresco:** hasta la versión 16, solo el **propietario** podía refrescarla; desde la **17**, el privilegio **`MAINTAIN`** (y el rol predefinido `pg_maintain`) permite delegar el refresco, junto con `VACUUM`, `ANALYZE`, `REINDEX` y otras tareas de mantenimiento.
- Para cambiar la consulta, hay que **eliminar y recrear** la vista materializada (con sus índices y privilegios).

### 3.2. Oracle Database

Oracle ofrece un subsistema completo, con estos componentes:

#### La vista materializada y su tabla contenedora

- Al crear una vista materializada, Oracle crea una **tabla contenedora** (*container table*) con el mismo nombre, que almacena los datos en un segmento normal. Puede tener índices, particiones, compresión y estadísticas como cualquier tabla.
- La opción **`ON PREBUILT TABLE`** permite registrar como vista materializada una **tabla existente** que ya contiene el resultado (útil para migrar tablas de resumen al subsistema de vistas materializadas).
- La información se consulta en `DBA_MVIEWS` (definición, método de refresco, último refresco, estado de obsolescencia, posibilidad de reescritura), `DBA_MVIEW_REFRESH_TIMES`, `DBA_MVIEW_DETAIL_RELATIONS` y, desde 12.2, las estadísticas de refresco en `DBA_MVREF_STATS` y relacionadas.

#### Opciones de creación y refresco

```sql
CREATE MATERIALIZED VIEW nombre
  [BUILD IMMEDIATE | BUILD DEFERRED]
  [REFRESH {COMPLETE | FAST | FORCE}
           {ON DEMAND | ON COMMIT | ON STATEMENT}
           [START WITH fecha NEXT expresión]]
  [ENABLE | DISABLE QUERY REWRITE]
  [ENABLE ON QUERY COMPUTATION]
AS consulta;
```

| Opción | Significado |
| --- | --- |
| `BUILD IMMEDIATE` / `BUILD DEFERRED` | Poblar al crear, o en el primer refresco |
| `REFRESH COMPLETE` | Siempre refresco completo |
| `REFRESH FAST` | Siempre refresco incremental (falla al crear si la consulta no lo admite) |
| `REFRESH FORCE` (por defecto) | Incremental si es posible; si no, completo |
| `ON DEMAND` (por defecto) | Refresco cuando se solicita (`DBMS_MVIEW.REFRESH`) o según una programación |
| `ON COMMIT` | Refresco incremental automático al confirmar cada transacción que modifica las tablas base |
| `ON STATEMENT` (12.2+) | Refresco automático tras cada sentencia DML, sin necesidad de registros de vista materializada |
| `START WITH ... NEXT ...` | Programación automática del refresco mediante un trabajo del planificador |
| `ENABLE QUERY REWRITE` | Permite al optimizador usar la vista para responder consultas sobre las tablas base |
| `ENABLE ON QUERY COMPUTATION` (12.2+) | **Vista materializada en tiempo real**: las consultas combinan el contenido con los cambios pendientes |

#### Registros de vista materializada (*materialized view logs*)

Para el **refresco incremental basado en registros**, cada tabla base necesita un **registro de vista materializada**:

```sql
CREATE MATERIALIZED VIEW LOG ON pedido
WITH ROWID, SEQUENCE (cliente_id, fecha, total)
INCLUDING NEW VALUES;
```

- Es una tabla interna (`MLOG$_PEDIDO`) que recibe una fila por cada fila **insertada, modificada o eliminada** en la tabla base, escrita por el motor en la **misma transacción** que el cambio.
- Cada fila del registro indica la fila afectada (por `ROWID` o por clave primaria), el tipo de operación y, según las opciones, los valores de las columnas indicadas (`INCLUDING NEW VALUES` guarda también los valores nuevos, necesario para ciertos agregados).
- Durante el refresco incremental, Oracle lee el registro, calcula el efecto de los cambios sobre la vista materializada y los aplica. Después, **purga** del registro las entradas que ya no necesita ninguna vista materializada.
- Un registro compartido por varias vistas materializadas solo puede purgarse hasta el punto que **todas** han procesado: si una de ellas deja de refrescarse, el registro **crece indefinidamente**.

#### Seguimiento de cambios por partición (PCT)

El **Partition Change Tracking** (PCT) permite el refresco incremental cuando las tablas base están **particionadas**: Oracle detecta qué particiones han cambiado (incluidas operaciones como `TRUNCATE PARTITION` o `EXCHANGE PARTITION`, que no generan entradas en los registros) y recalcula solo las partes de la vista materializada que dependen de ellas. Es el mecanismo preferido en almacenes de datos con cargas por partición.

#### Grupos de refresco

Un **grupo de refresco** (`DBMS_REFRESH`) agrupa varias vistas materializadas para refrescarlas **de forma consistente**, en una sola transacción, de modo que todas reflejen el mismo momento de las tablas base. Es importante cuando varias vistas materializadas se consultan juntas (por ejemplo, cabecera y detalle replicados desde otra base de datos).

### 3.3. Reescritura de consultas (Oracle)

Con `ENABLE QUERY REWRITE`, el optimizador puede **transformar** una consulta escrita sobre las tablas base para que lea la vista materializada:

```sql
-- Vista materializada con ventas por mes y producto
CREATE MATERIALIZED VIEW mv_ventas_mes
ENABLE QUERY REWRITE AS
SELECT TRUNC(fecha, 'MM') AS mes, producto_id, SUM(importe) AS importe, COUNT(*) AS lineas
FROM   venta
GROUP  BY TRUNC(fecha, 'MM'), producto_id;

-- Consulta de un usuario que no conoce la vista materializada
SELECT TRUNC(fecha, 'MM') AS mes, SUM(importe)
FROM   venta
GROUP  BY TRUNC(fecha, 'MM');
-- El optimizador puede responderla sumando las filas de mv_ventas_mes por mes (rollup),
-- en lugar de recorrer millones de filas de venta
```

Componentes y parámetros:

| Elemento | Función |
| --- | --- |
| `QUERY_REWRITE_ENABLED` | Activa la reescritura (por defecto `TRUE`) |
| `QUERY_REWRITE_INTEGRITY` | Nivel de confianza exigido: **`ENFORCED`** (por defecto: solo usa vistas actualizadas y relaciones garantizadas por restricciones validadas), **`TRUSTED`** (acepta restricciones `RELY`, dimensiones declaradas y tablas prediseñadas), **`STALE_TOLERATED`** (usa también vistas obsoletas) |
| **Dimensiones** (`CREATE DIMENSION`) | Declaran jerarquías (día → mes → trimestre → año; ciudad → región) que permiten reescrituras con agregaciones a niveles superiores |
| `DBMS_MVIEW.EXPLAIN_REWRITE` | Explica por qué una consulta se reescribió o no |
| `DBMS_MVIEW.EXPLAIN_MVIEW` | Indica qué capacidades tiene una vista materializada (refresco incremental, reescritura) y por qué no tiene las que faltan |
| Hints `REWRITE` / `NO_REWRITE` | Fuerzan o impiden la reescritura en una consulta |

La reescritura es la razón por la que, en los almacenes de datos Oracle, las vistas materializadas se usan como **índices de agregación** transparentes: se añaden o eliminan sin modificar las consultas de las herramientas de informes. La reescritura de consultas es una característica de **Enterprise Edition**.

PostgreSQL **no** tiene reescritura de consultas con vistas materializadas.

---

## 4. Funcionamiento interno

### 4.1. Refresco completo en PostgreSQL (sin `CONCURRENTLY`)

1. Toma un bloqueo **`ACCESS EXCLUSIVE`** sobre la vista materializada: **bloquea todas las lecturas** durante el refresco.
2. Ejecuta la consulta de definición y escribe el resultado en un **archivo de datos nuevo** (un nuevo `relfilenode`).
3. Reconstruye los índices sobre el archivo nuevo.
4. Al confirmar, la vista materializada pasa a apuntar al archivo nuevo y el antiguo se elimina.

Ventajas: rápido y eficiente (escritura secuencial de un archivo nuevo, sin tuplas muertas ni hinchazón). Inconveniente: durante todo el refresco, **ninguna consulta puede leer la vista materializada**; las consultas quedan esperando, lo que en un panel consultado continuamente equivale a una interrupción del servicio.

### 4.2. Refresco concurrente en PostgreSQL

`REFRESH MATERIALIZED VIEW CONCURRENTLY` (9.4+):

1. Toma un bloqueo **`EXCLUSIVE`**, que impide otros refrescos y escrituras pero **permite las lecturas**.
2. Ejecuta la consulta de definición y guarda el resultado en una **tabla temporal**.
3. Compara el resultado nuevo con el contenido actual mediante un **join externo completo** sobre todas las columnas, para identificar las filas que sobran, las que faltan y las que cambiaron.
4. Aplica las diferencias con `DELETE` e `INSERT` sobre la vista materializada existente.

Requisitos y costos:

- La vista materializada debe tener al menos un **índice único** que use **solo nombres de columna** (no expresiones), sin cláusula `WHERE`, y que cubra todas las filas.
- La vista debe estar ya **poblada**.
- Es **más lento** que el refresco normal (calcula la consulta, la compara y aplica cambios), genera **más WAL** y deja **tuplas muertas** que `VACUUM` debe limpiar, como cualquier tabla con muchas modificaciones.
- Si cambia una proporción pequeña de las filas, el costo de aplicar las diferencias es bajo; si cambia la mayoría, el refresco normal es mucho más eficiente.

Es la opción estándar para vistas materializadas que deben estar **disponibles en todo momento**.

### 4.3. Refresco completo en Oracle

`DBMS_MVIEW.REFRESH('nombre', method => 'C')` ejecuta la consulta completa. El parámetro **`atomic_refresh`** decide cómo se reemplaza el contenido:

| `atomic_refresh` | Mecanismo | Lecturas durante el refresco | Costo |
| --- | --- | --- | --- |
| **`TRUE`** (por defecto) | `DELETE` de todas las filas + `INSERT` del resultado, en una transacción | Las consultas ven el contenido **anterior** (consistencia de lectura) hasta el `COMMIT` | Mucho undo y redo; lento con volúmenes grandes |
| **`FALSE`** | `TRUNCATE` + inserción de **ruta directa** (`APPEND`) | La vista aparece **vacía** durante el refresco | Mucho más rápido; mínimo undo |

Elegir entre ambos es una decisión de disponibilidad: `atomic_refresh => FALSE` es la opción habitual en procesos nocturnos de almacenes de datos, cuando nadie consulta; `TRUE` cuando la vista debe estar siempre disponible. En un grupo de refresco, el refresco es siempre atómico.

### 4.4. Refresco incremental en Oracle

Para una vista materializada con agregados y refresco `FAST`:

1. Oracle lee del registro (`MLOG$_...`) los cambios ocurridos en las tablas base desde el último refresco de **esta** vista.
2. Para cada grupo afectado, calcula el efecto de los cambios:
   - `SUM` y `COUNT` se ajustan sumando y restando los valores de las filas insertadas y eliminadas.
   - Para mantener `AVG`, la vista debe incluir también `SUM` y `COUNT` de la columna; para `COUNT(*)`, la vista debe incluir `COUNT(*)`.
   - `MIN` y `MAX` solo pueden mantenerse incrementalmente ante inserciones; las eliminaciones o modificaciones pueden obligar a recalcular el grupo.
3. Aplica los cambios a las filas correspondientes de la vista materializada.
4. Purga del registro las entradas que ya no necesita ninguna vista.

La lista exacta de requisitos para el refresco incremental es extensa y depende del tipo de vista (solo joins, agregados sobre una tabla, agregados con joins, operadores de conjunto, subconsultas) y de la versión. **`DBMS_MVIEW.EXPLAIN_MVIEW`** es la herramienta para conocer, para una consulta concreta, si admite refresco incremental y, si no, qué falta (columnas en el registro, `COUNT(*)`, `ROWID`, etc.).

El refresco incremental es eficiente cuando cambia **una proporción pequeña** de los datos. Si cambia gran parte de la tabla base, puede ser más lento que un refresco completo.

### 4.5. Refresco `ON COMMIT`

Con `REFRESH FAST ON COMMIT`, el refresco incremental se ejecuta **como parte del `COMMIT`** de cada transacción que modificó las tablas base:

- La vista materializada está **siempre** sincronizada con los datos confirmados.
- El `COMMIT` de las transacciones se vuelve **más lento**, porque incluye el trabajo de refresco.
- Las transacciones concurrentes que afectan a los **mismos grupos** de la vista se **serializan** en el refresco: en sistemas OLTP con mucha concurrencia, una vista `ON COMMIT` sobre una tabla muy modificada puede convertirse en un cuello de botella.
- Es adecuado para tablas con **pocas modificaciones** o cuando la consistencia inmediata es imprescindible y el volumen lo permite.

### 4.6. Vistas materializadas en tiempo real (Oracle 12.2+)

Con `ENABLE ON QUERY COMPUTATION`, una consulta sobre una vista materializada **obsoleta** (o reescrita para usarla) no lee solo su contenido: Oracle **combina** el contenido almacenado con los cambios pendientes de los registros, calculando en el momento el resultado actualizado. Así se obtienen datos actuales sin refrescar después de cada cambio, a costa de un trabajo adicional en las consultas, que crece con el volumen de cambios pendientes. Los refrescos periódicos siguen siendo necesarios para mantener ese volumen bajo.

### 4.7. Consistencia del contenido

- Una vista materializada refleja las tablas base **en el instante** en que se ejecutó la consulta de su último refresco (la instantánea del refresco).
- Dos vistas materializadas refrescadas en momentos distintos pueden **no cuadrar** entre sí (por ejemplo, un total por región y un total por producto que suman cantidades distintas). En Oracle, los **grupos de refresco** lo evitan; en PostgreSQL, se pueden refrescar varias en una **misma transacción** (sin `CONCURRENTLY` en todas, o aceptando que cada `REFRESH` toma su propia instantánea si la transacción usa `READ COMMITTED`; con `REPEATABLE READ`, todos los refrescos de la transacción ven la misma instantánea).
- Las consultas que leen una vista materializada **no saben** cuán antigua es, salvo que se exponga la información (por ejemplo, una columna con la hora del refresco o la consulta del diccionario).

---

## 5. Conceptos técnicos importantes

### 5.1. Obsolescencia y su comunicación

| Motor | Cómo conocer el estado |
| --- | --- |
| **Oracle** | `DBA_MVIEWS.STALENESS` (`FRESH`, `STALE`, `NEEDS_COMPILE`, `UNUSABLE`...), `LAST_REFRESH_DATE`, `LAST_REFRESH_TYPE`; `DBA_MVIEWS.COMPILE_STATE` |
| **PostgreSQL** | No registra la hora del último refresco ni si está obsoleta; solo `pg_matviews.ispopulated`. Se suele registrar en una tabla de control propia, o incluir en la consulta de definición una columna con `now()` (que se evaluará al refrescar) |

Comunicar la antigüedad de los datos es parte del servicio: un indicador de negocio calculado sobre una vista materializada debería mostrar "datos al 10/12/2026 06:00".

### 5.2. Índices sobre vistas materializadas

Una de las grandes ventajas frente a una vista normal es que el resultado puede **indexarse** según las consultas que lo usan:

- Índices para los filtros habituales de las consultas sobre la vista (`mes`, `region`, `producto_id`).
- En PostgreSQL, el **índice único** obligatorio para `CONCURRENTLY`.
- En Oracle, para el refresco incremental de ciertos tipos de vista, Oracle crea índices internos (por ejemplo, `I_SNAP$_...`) y recomienda índices adicionales en las columnas de agrupación.

Cada índice ralentiza el refresco (debe reconstruirse o mantenerse), por lo que hay que limitar su número a los realmente útiles.

### 5.3. Dependencias y cambios en las tablas base

- **PostgreSQL:** igual que las vistas normales ([S6D4](S6D4_VISTAS.md), sección 5.4): no se pueden eliminar ni cambiar de tipo las columnas que usa una vista materializada sin eliminarla antes (con `CASCADE` o explícitamente). Recrearla implica volver a calcularla completa, recrear sus índices y volver a conceder privilegios.
- **Oracle:** los cambios en las tablas base pueden dejar la vista materializada con `COMPILE_STATE = NEEDS_COMPILE` o inutilizable; se recompila con `ALTER MATERIALIZED VIEW ... COMPILE` y, si el cambio afecta a lo que almacena, requiere un refresco completo. Operaciones como `TRUNCATE` de la tabla base o cargas de ruta directa afectan a la capacidad de refresco incremental basado en registros (PCT puede cubrirlas en tablas particionadas).

### 5.4. Vistas materializadas y replicación

- **Oracle** usa históricamente las vistas materializadas para **replicar** datos entre bases de datos: una vista materializada en el sitio local, definida sobre tablas remotas a través de un **enlace de base de datos** (`FROM pedido@central`), con refresco incremental basado en los registros del sitio maestro. También existen vistas materializadas **actualizables** y **escribibles** para escenarios de replicación avanzada. Hoy, para replicación, Oracle recomienda tecnologías específicas (GoldenGate, Data Guard), pero este uso sigue muy presente en sistemas existentes.
- **PostgreSQL:** con **replicación física** (streaming), las vistas materializadas se replican como cualquier otro archivo y no pueden refrescarse en la réplica (que es de solo lectura); se refrescan en el primario. Con **replicación lógica**, el **contenido** de las vistas materializadas **no se replica**: hay que refrescarlas en el suscriptor.

### 5.5. Programación del refresco

| Motor | Mecanismos |
| --- | --- |
| **PostgreSQL** | `pg_cron` (extensión que programa sentencias SQL dentro de la base), `cron` del sistema operativo con `psql`, planificadores externos (orquestadores de ETL), triggers que lanzan el refresco tras cargas |
| **Oracle** | Cláusula `START WITH ... NEXT ...` (crea un trabajo automáticamente), **Oracle Scheduler** (`DBMS_SCHEDULER`) llamando a `DBMS_MVIEW.REFRESH` o a `DBMS_REFRESH`, refresco al final de los procesos de carga |

Buenas prácticas comunes:

- Refrescar **después** de que terminen las cargas de las tablas base, no a una hora fija que podría coincidir con una carga a medias.
- Evitar **solapamientos**: si un refresco tarda más que el intervalo de programación, se acumulan ejecuciones.
- Registrar **duración**, **resultado** y **errores** de cada refresco, y alertar sobre fallos y sobre duraciones anómalas.

### 5.6. Costos ocultos

| Costo | Detalle |
| --- | --- |
| **Espacio** | El resultado y sus índices, más (en PostgreSQL concurrente) tuplas muertas, y (en Oracle) los registros de vista materializada |
| **Carga del refresco** | CPU, E/S, memoria de trabajo y espacio temporal de la consulta de definición en cada refresco completo |
| **Registro de transacciones** | WAL o redo generado por el refresco (especialmente en refrescos atómicos o concurrentes) |
| **Escrituras en las tablas base** | En Oracle, cada DML sobre una tabla con registro de vista materializada escribe además en el registro; con `ON COMMIT`, el refresco se suma al `COMMIT` |
| **Bloqueos** | Refresco no concurrente en PostgreSQL bloquea las lecturas; `ON COMMIT` en Oracle puede serializar transacciones |
| **Mantenimiento** | Refrescos, purgas de registros, estadísticas, recreaciones tras cambios de esquema |

Una vista materializada que se refresca cada cinco minutos con una consulta que tarda cuatro minutos consume casi permanentemente los recursos de esa consulta: puede ser más costosa que las consultas que pretendía acelerar.

### 5.7. Alternativas

| Alternativa | Cuándo considerarla |
| --- | --- |
| **Índices** adecuados sobre las tablas base | Si la consulta es lenta por falta de índices, no por volumen de agregación |
| **Tabla de resumen** mantenida por ETL o triggers | Cuando se necesita refresco incremental en PostgreSQL o lógica de actualización a medida |
| **Extensión `pg_ivm`** (PostgreSQL) | Mantenimiento incremental de ciertas vistas sin código propio |
| **Particionamiento** de la tabla base | Si las consultas filtran por fecha y pueden leer solo las particiones necesarias |
| **Réplicas de lectura** | Para descargar consultas analíticas sin precalcular nada |
| **Almacén de datos** dedicado | Cuando el volumen de análisis justifica un sistema separado ([S1D4](S1D4_OLTP_OLAP.md)) |
| **Caché en la aplicación** | Cuando el resultado es pequeño y se puede invalidar con eventos de la aplicación |

---

## 6. Ejemplos ilustrativos

### 6.1. Vista materializada básica en PostgreSQL

```sql
CREATE MATERIALIZED VIEW mv_ventas_diarias AS
SELECT date_trunc('day', p.fecha)::date AS dia,
       c.region,
       COUNT(*)                         AS pedidos,
       SUM(p.total)                     AS importe,
       now()                            AS calculado_en      -- hora del refresco
FROM   pedido  p
JOIN   cliente c ON c.cliente_id = p.cliente_id
WHERE  p.estado <> 'ANULADO'
GROUP  BY date_trunc('day', p.fecha)::date, c.region
WITH DATA;

-- Índice único: requisito para REFRESH ... CONCURRENTLY y útil para las consultas
CREATE UNIQUE INDEX ux_mv_ventas_diarias ON mv_ventas_diarias (dia, region);

-- Refresco sin bloquear las lecturas
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_ventas_diarias;
```

La columna `calculado_en` permite a los informes mostrar la antigüedad de los datos. Si `region` pudiera ser NULL, el índice único no garantizaría la unicidad de las filas con NULL, y el refresco concurrente podría fallar o comportarse de forma inesperada; conviene asegurarse de que las columnas del índice no tienen NULL (o usar `NULLS NOT DISTINCT`, PostgreSQL 15+).

### 6.2. Programación con `pg_cron`

```sql
-- Refresco cada hora, en el minuto 5
SELECT cron.schedule('refresco_ventas_diarias', '5 * * * *',
                     'REFRESH MATERIALIZED VIEW CONCURRENTLY mv_ventas_diarias');

-- Historial de ejecuciones (duración y resultado)
SELECT jobid, status, start_time, end_time, return_message
FROM   cron.job_run_details
ORDER  BY start_time DESC
LIMIT  10;
```

`pg_cron` es una extensión externa al núcleo de PostgreSQL, disponible en la mayoría de los servicios gestionados en la nube.

### 6.3. Delegar el refresco (PostgreSQL 17+)

```sql
-- Permitir a un rol operativo refrescar la vista sin ser su propietario
GRANT MAINTAIN ON mv_ventas_diarias TO rol_operaciones;
```

Antes de la versión 17, solo el propietario de la vista materializada (o un superusuario) podía refrescarla, lo que obligaba a ejecutar los procesos de refresco con la cuenta propietaria o con funciones `SECURITY DEFINER`.

### 6.4. Vista materializada con refresco incremental en Oracle

```sql
-- Registros de cambios en las tablas base
CREATE MATERIALIZED VIEW LOG ON pedido
WITH ROWID, SEQUENCE (cliente_id, fecha, estado, total)
INCLUDING NEW VALUES;

CREATE MATERIALIZED VIEW LOG ON cliente
WITH ROWID, SEQUENCE (cliente_id, region)
INCLUDING NEW VALUES;

-- Vista materializada con agregados y join, refrescable incrementalmente
CREATE MATERIALIZED VIEW mv_ventas_region
BUILD IMMEDIATE
REFRESH FAST ON DEMAND
ENABLE QUERY REWRITE
AS
SELECT c.region,
       TRUNC(p.fecha) AS dia,
       COUNT(*)       AS pedidos,
       COUNT(p.total) AS cnt_total,
       SUM(p.total)   AS importe
FROM   pedido p, cliente c
WHERE  c.cliente_id = p.cliente_id
GROUP  BY c.region, TRUNC(p.fecha);
```

Detalles que ilustran los requisitos del refresco incremental:

- Los registros incluyen `ROWID`, `SEQUENCE` y las columnas usadas, con `INCLUDING NEW VALUES`.
- La vista incluye `COUNT(*)` y `COUNT(p.total)` junto a `SUM(p.total)`: Oracle los necesita para mantener el `SUM` incrementalmente ante eliminaciones y NULL.
- Para vistas de agregados con joins, la documentación de algunas versiones exige la sintaxis de join tradicional en el `WHERE`, o tiene restricciones con la sintaxis ANSI; `EXPLAIN_MVIEW` confirma las capacidades reales en la versión en uso.

### 6.5. Diagnosticar las capacidades de una vista materializada

```sql
-- Tabla de resultados (se crea una vez con el script utlxmv.sql)
EXEC DBMS_MVIEW.EXPLAIN_MVIEW('MV_VENTAS_REGION');

SELECT capability_name, possible, related_text, msgtxt
FROM   mv_capabilities_table
WHERE  capability_name IN ('REFRESH_FAST', 'REFRESH_FAST_AFTER_INSERT',
                           'REFRESH_FAST_AFTER_ANY_DML', 'REWRITE')
ORDER  BY seq;
```

```text
CAPABILITY_NAME              POSSIBLE  MSGTXT
---------------------------  --------  -------------------------------------------
REFRESH_FAST                 Y
REFRESH_FAST_AFTER_INSERT    Y
REFRESH_FAST_AFTER_ANY_DML   Y
REWRITE                      Y
```

Resultado ilustrativo. Si una capacidad no es posible, `MSGTXT` explica el motivo (por ejemplo, "mv log must have new values" o "agg(expr) requires corresponding COUNT(expr) function").

### 6.6. Refrescos en Oracle

```sql
-- Refresco incremental bajo demanda
EXEC DBMS_MVIEW.REFRESH('MV_VENTAS_REGION', method => 'F');

-- Refresco completo rápido para el proceso nocturno (la vista queda vacía durante el refresco)
EXEC DBMS_MVIEW.REFRESH('MV_VENTAS_REGION', method => 'C', atomic_refresh => FALSE);

-- Estado de las vistas materializadas del esquema
SELECT mview_name, refresh_mode, refresh_method, last_refresh_type,
       last_refresh_date, staleness, compile_state
FROM   user_mviews;

-- Tamaño de los registros de vista materializada (registros que crecen sin purgarse)
SELECT log_owner, master, log_table
FROM   dba_mview_logs;
```

Un registro de vista materializada que crece sin parar suele indicar que alguna vista materializada que lo usa ya **no se refresca** (o fue eliminada sin desregistrarse); `DBMS_MVIEW.PURGE_MVIEW_FROM_LOG` y `DBMS_MVIEW.PURGE_LOG` permiten corregirlo.

### 6.7. Verificar la reescritura de consultas

```sql
-- ¿Se reescribe esta consulta para usar la vista materializada?
SELECT /*+ REWRITE */ c.region, SUM(p.total)
FROM   pedido p JOIN cliente c ON c.cliente_id = p.cliente_id
GROUP  BY c.region;
```

```text
--------------------------------------------------------------------
| Id | Operation                       | Name             | Rows  |
--------------------------------------------------------------------
|  0 | SELECT STATEMENT                |                  |     5 |
|  1 |  HASH GROUP BY                  |                  |     5 |
|  2 |   MAT_VIEW REWRITE ACCESS FULL  | MV_VENTAS_REGION | 18250 |
--------------------------------------------------------------------
```

Plan ilustrativo. `MAT_VIEW REWRITE ACCESS` indica que el optimizador respondió la consulta agregando las 18 250 filas de la vista materializada (región × día) en lugar de recorrer la tabla `pedido`. Si no se reescribe, `DBMS_MVIEW.EXPLAIN_REWRITE` explica por qué (vista obsoleta con `QUERY_REWRITE_INTEGRITY = ENFORCED`, columnas que faltan, relaciones no garantizadas por restricciones).

### 6.8. Refresco consistente de varias vistas en PostgreSQL

```sql
-- Refrescar varias vistas materializadas viendo la misma instantánea de los datos
BEGIN ISOLATION LEVEL REPEATABLE READ;
REFRESH MATERIALIZED VIEW mv_ventas_diarias;
REFRESH MATERIALIZED VIEW mv_ventas_producto;
COMMIT;
```

Con `REPEATABLE READ`, ambos refrescos usan la misma instantánea, por lo que los totales de ambas vistas cuadran entre sí. Sin `CONCURRENTLY`, las dos vistas quedan bloqueadas para lectura hasta el `COMMIT`; `REFRESH ... CONCURRENTLY` también puede ejecutarse dentro de la transacción, sin bloquear las lecturas.

---

## 7. Enfoque profesional DBA

- **Evaluar si una vista materializada es la solución adecuada:** antes de crearla, comprobar si el problema se resuelve con índices, reescritura de la consulta o particionamiento. Una vista materializada añade operación permanente.
- **Acordar con negocio la frescura aceptable** y diseñar la estrategia de refresco en consecuencia (programado, tras las cargas, `ON COMMIT`, tiempo real), comunicando siempre la antigüedad de los datos.
- **Programar y vigilar los refrescos:** duración, resultado, errores, solapamientos; alertar sobre refrescos fallidos o anormalmente largos y sobre vistas obsoletas (`STALENESS` en Oracle; tabla de control en PostgreSQL).
- **Elegir el método de refresco según la disponibilidad requerida:** en PostgreSQL, `CONCURRENTLY` (con índice único) para vistas consultadas continuamente; en Oracle, `atomic_refresh` según si la vista puede quedar vacía durante el refresco.
- **Gestionar los registros de vista materializada en Oracle:** crecimiento, purgas, vistas materializadas abandonadas que impiden la purga, y su efecto sobre el rendimiento de las escrituras en las tablas base.
- **Usar `EXPLAIN_MVIEW` y `EXPLAIN_REWRITE`** (Oracle) para diseñar vistas que admitan refresco incremental y reescritura, y verificar en los planes que la reescritura se produce.
- **Considerar el licenciamiento:** la reescritura de consultas y otras capacidades avanzadas requieren **Enterprise Edition** en Oracle.
- **Planificar los cambios de esquema** que afectan a vistas materializadas (recreación, recálculo completo, índices y privilegios en PostgreSQL; recompilación y refresco completo en Oracle).
- **Tener en cuenta la replicación:** en PostgreSQL, refrescar en el primario (réplicas físicas) o en el suscriptor (replicación lógica); en Oracle, gestionar las vistas materializadas usadas como mecanismo de replicación y sus grupos de refresco.
- **Delegar el refresco con el mínimo privilegio:** privilegio `MAINTAIN` en PostgreSQL 17+; en Oracle, privilegios de ejecución sobre los procedimientos de refresco o trabajos del planificador propiedad del esquema adecuado.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `REFRESH MATERIALIZED VIEW` sin `CONCURRENTLY` en PostgreSQL | Bloqueo de todas las lecturas durante el refresco | `CONCURRENTLY` con índice único |
| `CONCURRENTLY` cuando cambia la mayoría de las filas | Más lento que el refresco normal; mucho WAL y tuplas muertas | Refresco normal en ventana sin lecturas, o tabla nueva y renombrado |
| Índice único sobre columnas con NULL | Refresco concurrente con comportamiento inesperado | Columnas `NOT NULL` en el índice o `NULLS NOT DISTINCT` (15+) |
| Falta de refresco incremental en PostgreSQL | Refrescos completos cada vez más costosos | Tablas de resumen incrementales, `pg_ivm`, particionamiento |
| Refrescos programados que se solapan | Acumulación de ejecuciones y contención | Programar tras las cargas; controlar duración |
| Vista obsoleta sin indicación de antigüedad | Decisiones de negocio con datos desactualizados | Columna de hora de cálculo; consultar `STALENESS` |
| Varias vistas refrescadas en momentos distintos | Totales que no cuadran entre sí | Grupos de refresco (Oracle); misma transacción `REPEATABLE READ` (PostgreSQL) |
| `atomic_refresh => FALSE` (Oracle) | La vista aparece vacía durante el refresco | Usar solo en ventanas sin consultas |
| `atomic_refresh => TRUE` con volúmenes grandes (Oracle) | Mucho undo y redo, refresco lento | `FALSE` en ventanas nocturnas, o refresco incremental |
| `REFRESH FAST ON COMMIT` en tablas OLTP muy modificadas | `COMMIT` lentos y serialización de transacciones | `ON DEMAND` programado o vistas en tiempo real |
| Registro de vista materializada sin purgar | Crecimiento indefinido y escrituras más lentas | Detectar vistas abandonadas; `PURGE_MVIEW_FROM_LOG` |
| `REFRESH FAST` que se degrada a completo (`FORCE`) sin aviso | Refrescos inesperadamente largos | Revisar `LAST_REFRESH_TYPE` y `EXPLAIN_MVIEW` |
| Reescritura que no se produce | Consultas lentas aunque exista la vista | `EXPLAIN_REWRITE`; restricciones validadas o `TRUSTED`; vista actualizada |
| `QUERY_REWRITE_INTEGRITY = STALE_TOLERATED` | Resultados obsoletos sin que el usuario lo sepa | Usar solo si se acepta explícitamente |
| Cambios de tipo de columnas usadas por la vista (PostgreSQL) | Error en `ALTER TABLE` | Eliminar y recrear la vista materializada con índices y privilegios |
| Replicación lógica en PostgreSQL | El contenido de la vista no se replica | Refrescar en el suscriptor |
| Refresco con privilegios de propietario (PostgreSQL < 17) | Procesos ejecutados con cuentas sobredimensionadas | `MAINTAIN` en 17+, o funciones `SECURITY DEFINER` acotadas |

---

## 9. Resumen conceptual

- Una **vista materializada** almacena el **resultado** de una consulta, no solo su definición; intercambia **frescura y espacio** por **velocidad de lectura**, y admite **índices** propios.
- Sus datos reflejan las tablas base **al momento del último refresco**; la **obsolescencia** debe gestionarse y comunicarse.
- **PostgreSQL** (9.3+) ofrece un modelo simple: `CREATE MATERIALIZED VIEW` y `REFRESH MATERIALIZED VIEW`, siempre **completo**. Sin `CONCURRENTLY`, el refresco **bloquea las lecturas**; con `CONCURRENTLY` (9.4+, requiere un **índice único**), las permite a costa de más trabajo, WAL y tuplas muertas. No hay refresco incremental nativo, ni refresco automático, ni reescritura de consultas. Desde la 17, el privilegio **`MAINTAIN`** permite delegar el refresco.
- **Oracle** ofrece un subsistema completo: refresco **`COMPLETE`**, **`FAST`** (incremental) o **`FORCE`**; **`ON DEMAND`**, **`ON COMMIT`** u **`ON STATEMENT`**; programación automática; **registros de vista materializada** (`MLOG$_`) que capturan los cambios; **PCT** para tablas particionadas; **grupos de refresco** para consistencia entre vistas; y vistas en **tiempo real**.
- El refresco completo en Oracle puede ser **atómico** (`DELETE` + `INSERT`, la vista sigue disponible, mucho undo y redo) o **no atómico** (`TRUNCATE` + inserción directa, más rápido, la vista queda vacía mientras dura).
- El refresco incremental exige requisitos específicos (registros con las columnas adecuadas, `COUNT(*)` y `COUNT(expr)` junto a los `SUM`...); **`DBMS_MVIEW.EXPLAIN_MVIEW`** los diagnostica.
- La **reescritura de consultas** (Oracle Enterprise Edition) permite al optimizador usar una vista materializada para responder consultas sobre las tablas base sin modificarlas, controlada por `QUERY_REWRITE_INTEGRITY` y apoyada en restricciones y dimensiones.
- Las vistas materializadas tienen **costos ocultos**: espacio, carga de refresco, registro de transacciones, escrituras adicionales en las tablas base, bloqueos y mantenimiento. Antes de crearlas, hay que considerar alternativas.
- El DBA acuerda la frescura con negocio, programa y vigila los refrescos, gestiona registros y dependencias, y verifica que la vista realmente se usa y compensa su costo.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Materialized Views (sistema de reglas)](https://www.postgresql.org/docs/current/rules-materializedviews.html)
- [PostgreSQL — CREATE MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-creatematerializedview.html)
- [PostgreSQL — REFRESH MATERIALIZED VIEW (`CONCURRENTLY`)](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html)
- [PostgreSQL — ALTER MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-altermaterializedview.html)
- [PostgreSQL — `pg_matviews`](https://www.postgresql.org/docs/current/view-pg-matviews.html)
- [PostgreSQL — Privileges (`MAINTAIN`, PostgreSQL 17+)](https://www.postgresql.org/docs/current/ddl-priv.html)
- [PostgreSQL — Predefined Roles (`pg_maintain`)](https://www.postgresql.org/docs/current/predefined-roles.html)
- [PostgreSQL — Logical Replication: Restrictions](https://www.postgresql.org/docs/current/logical-replication-restrictions.html)
- [pg_cron — Repositorio y documentación](https://github.com/citusdata/pg_cron)
- [pg_ivm — Incremental View Maintenance para PostgreSQL](https://github.com/sraoss/pg_ivm)

### Oracle Database

- [Oracle Database 19c — Data Warehousing Guide: Basic Materialized Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/basic-materialized-views.html)
- [Oracle Database 19c — Data Warehousing Guide: Advanced Materialized Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/advanced-materialized-views.html)
- [Oracle Database 19c — Data Warehousing Guide: Refreshing Materialized Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/refreshing-materialized-views.html)
- [Oracle Database 19c — Data Warehousing Guide: Basic Query Rewrite](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/basic-query-rewrite-materialized-views.html)
- [Oracle Database 19c — Data Warehousing Guide: Real-Time Materialized Views](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/refreshing-materialized-views.html)
- [Oracle Database 19c — SQL Language Reference: CREATE MATERIALIZED VIEW](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-MATERIALIZED-VIEW.html)
- [Oracle Database 19c — SQL Language Reference: CREATE MATERIALIZED VIEW LOG](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/CREATE-MATERIALIZED-VIEW-LOG.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_MVIEW`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_MVIEW.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_REFRESH`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_REFRESH.html)
- [Oracle Database 19c — Reference: `ALL_MVIEWS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/ALL_MVIEWS.html)
- [Oracle Database 19c — Database Licensing Information (Query Rewrite, Enterprise Edition)](https://docs.oracle.com/en/database/oracle/oracle-database/19/dblic/Licensing-Information.html)

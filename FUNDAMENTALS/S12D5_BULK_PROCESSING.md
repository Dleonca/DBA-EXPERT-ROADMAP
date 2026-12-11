# Procesamiento masivo (*bulk processing*)

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** las bases ya se presentaron en días anteriores: `BULK COLLECT ... LIMIT`, `FORALL`, `SAVE EXCEPTIONS`, `INDICES OF`/`VALUES OF` y el patrón de lotes en PL/SQL ([S8D1](S8D1_PLSQL_ORACLE.md), secciones 4.3, 6.3 y 6.4); arreglos con `unnest` en PL/pgSQL ([S7D2](S7D2_PLPGSQL.md), sección 5.5; [S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 2.2); procedimientos con confirmación por lotes y procesos reanudables ([S7D3](S7D3_PROCEDIMIENTOS.md)); y las rutas rápidas de carga (`COPY`, inserción de ruta directa, `UNLOGGED`, `NOLOGGING`; [S4D3](S4D3_DDL_DML.md)). Este documento trata el **procesamiento masivo como disciplina**: el espectro de técnicas desde fila a fila hasta conjuntos y cargas directas; el **lote desde la aplicación** (*batching* en JDBC y otros controladores, inserciones de varias filas, `COPY` desde el cliente, *array binding*); en **PostgreSQL**, `COPY` a fondo (`FREEZE`, `ON_ERROR`), `INSERT ... ON CONFLICT` y `MERGE` con arreglos, borrados y actualizaciones por lotes; en **Oracle**, `FORALL` avanzado (registros, `SQL%BULK_ROWCOUNT`, `RETURNING BULK COLLECT`, `APPEND_VALUES`), el **registro de errores DML** (`LOG ERRORS`), la **inserción de ruta directa** y el **DML paralelo**, **`DBMS_PARALLEL_EXECUTE`**, las **tablas externas** y SQL*Loader; las estrategias para **modificaciones de gran volumen** (crear y sustituir, operaciones sobre particiones); y los **efectos secundarios** que el DBA debe controlar: registro de transacciones, réplicas, undo, `VACUUM`, índices, restricciones, disparadores, estadísticas y bloqueos. Motores de referencia: **PostgreSQL** 17 (con notas sobre la 18) y **Oracle Database** 19c y 23ai/26ai.

---

## 1. Introducción

El **procesamiento masivo** abarca toda operación que lee o modifica **grandes volúmenes** de filas: cargas iniciales y migraciones, procesos ETL, cierres contables, purgas de datos históricos, recálculos de saldos, sincronización con otros sistemas, correcciones de datos.

En estas operaciones, la diferencia entre una técnica y otra no es de un 10 %, sino de **órdenes de magnitud**:

| Enfoque para cargar 10 millones de filas | Orden de magnitud del tiempo (ilustrativo) |
| --- | --- |
| Un `INSERT` por fila desde la aplicación, con `COMMIT` por fila | Horas |
| Un `INSERT` por fila con un `COMMIT` cada 1 000 | Decenas de minutos |
| Lotes de 1 000 filas por llamada (*batching*, *array binding*) | Minutos |
| Una sentencia `INSERT ... SELECT` en el servidor | Minutos o menos |
| `COPY` / ruta directa, sin índices durante la carga, en paralelo | Segundos a pocos minutos |

Las causas de esa diferencia son siempre las mismas: **viajes de red**, **cambios de contexto** entre el lenguaje y SQL, **confirmaciones** (cada una con su espera de sincronización; [S11D1](S11D1_TRANSACCIONES.md), sección 4.2), **análisis** y **mantenimiento de índices fila a fila**.

Pero la velocidad no es el único criterio. Una operación masiva mal planificada puede:

- Llenar el disco del WAL o del redo, o desbordar el archivado.
- Retrasar las réplicas minutos u horas.
- Agotar el undo (`ORA-30036`) o provocar `ORA-01555` en otras consultas.
- Hinchar las tablas de PostgreSQL y saturar autovacuum.
- Bloquear tablas durante horas.
- Dejar estadísticas obsoletas que estropean los planes de todas las consultas posteriores.

El DBA diseña, revisa y a menudo ejecuta estas operaciones, equilibrando **velocidad**, **impacto en el sistema** y **recuperabilidad**.

---

## 2. Fundamentos y conceptos

### 2.1. El espectro de técnicas

| Nivel | Técnica | Dónde se procesa | Viajes y cambios de contexto |
| --- | --- | --- | --- |
| 1 | **Fila a fila** desde la aplicación | Aplicación | Uno por fila |
| 2 | **Lotes** desde la aplicación (*batching*) | Aplicación + servidor | Uno por lote |
| 3 | Fila a fila **en el servidor** (bucles PL/SQL o PL/pgSQL con DML dentro) | Servidor | Sin red, pero un cambio de contexto por fila |
| 4 | **Lotes en el servidor** (`BULK COLLECT` + `FORALL`; arreglos con `unnest`) | Servidor | Uno por lote |
| 5 | **Una sentencia sobre el conjunto** (`INSERT ... SELECT`, `UPDATE ... FROM`, `MERGE`) | Motor SQL | Uno en total |
| 6 | **Rutas de carga directa** (`COPY`, ruta directa, tablas externas, SQL*Loader) | Motor SQL con rutas optimizadas | Uno en total, con menos trabajo por fila |
| 7 | **Paralelismo** (DML paralelo, `DBMS_PARALLEL_EXECUTE`, varias sesiones) | Varios procesos | Uno por trozo |

Regla práctica: **subir en el espectro tanto como permita la lógica**. Los niveles 3 y 4 solo se justifican cuando cada fila requiere lógica que no puede expresarse en SQL.

### 2.2. Lotes desde la aplicación

| Técnica | PostgreSQL | Oracle |
| --- | --- | --- |
| Lotes de sentencias preparadas | JDBC `addBatch`/`executeBatch` (envía las sentencias en canalización); con **`reWriteBatchedInserts=true`** el controlador reescribe los `INSERT` en inserciones de **varias filas** | JDBC `addBatch`/`executeBatch` con **array binding**: una sola ejecución con un arreglo de valores |
| Inserción de varias filas | `INSERT ... VALUES (...), (...), ...` (límite de 65 535 parámetros por sentencia en el protocolo) | `INSERT ALL ... SELECT FROM dual` (menos eficiente que el *array binding*); en 23ai, `INSERT ... VALUES` con varias filas |
| Pasar arreglos a una función | Parámetros `bigint[]`, `text[]` o `jsonb` con `unnest`/`jsonb_to_recordset` | Colecciones de tipos de esquema como parámetros (y `TABLE()`) |
| Carga en bloque | **`COPY ... FROM STDIN`** (`CopyManager` en JDBC, `cursor.copy()` en psycopg, `\copy` en `psql`) | **Direct path load** de OCI/SQL*Loader; *array DML* de OCI/ODP.NET/python-oracledb (`executemany`) |
| Canalización | Modo *pipeline* de libpq (14+): varias sentencias sin esperar a cada respuesta | — |

### 2.3. Inserción convencional frente a ruta directa (Oracle)

| Aspecto | Inserción convencional | **Ruta directa** (*direct-path*) |
| --- | --- | --- |
| Activación | `INSERT` normal | `INSERT /*+ APPEND */ ... SELECT`, `INSERT /*+ APPEND_VALUES */ ... VALUES` (con `FORALL`), `CREATE TABLE AS SELECT`, SQL*Loader `DIRECT=TRUE`, Data Pump |
| Dónde escribe | En bloques con espacio libre, a través de la *buffer cache* | **Por encima de la marca de agua alta**, formateando bloques nuevos directamente en los archivos de datos |
| Undo | Para cada fila | Mínimo (para los metadatos) |
| Redo | Completo | Completo, o mínimo con `NOLOGGING` (salvo `FORCE LOGGING`; [S11D2](S11D2_ACID.md), sección 4.6) |
| Bloqueo | De fila | **Exclusivo de la tabla** (o de la partición) hasta el `COMMIT` |
| Lectura posterior en la transacción | Normal | La transacción **no puede leer ni modificar** la tabla hasta confirmar (**`ORA-12838`**) |
| Espacio libre existente | Se reutiliza | **No** se reutiliza (las cargas repetidas tras borrados hacen crecer la tabla) |
| Índices | Mantenidos fila a fila | Mantenidos al final de la carga (más eficiente) |
| Restricciones y disparadores | Normales | Algunas condiciones (disparadores, claves foráneas activas) hacen que Oracle use la ruta convencional sin avisar |

### 2.4. `COPY` en PostgreSQL

`COPY` es la ruta de carga masiva de PostgreSQL:

| Forma | Uso |
| --- | --- |
| `COPY tabla FROM '/ruta/archivo'` | Archivo en el **servidor** (requiere ser superusuario o el rol `pg_read_server_files`) |
| `COPY tabla FROM STDIN` / `\copy` en `psql` | Datos enviados por el **cliente** (lo habitual) |
| `COPY tabla FROM PROGRAM 'comando'` | Salida de un programa del servidor (rol `pg_execute_server_program`) |
| `COPY (consulta) TO STDOUT` | Exportación masiva |
| Formatos | `text`, `csv`, `binary` |
| **`FREEZE`** | Inserta las filas ya **congeladas** y visibles para todos (sin trabajo posterior de bits de pista ni de congelamiento); solo si la tabla se creó o truncó en la **misma transacción** |
| **`ON_ERROR ignore`** (17+) | Descarta las filas con errores de **conversión de tipos** en lugar de abortar todo el `COPY`; `LOG_VERBOSITY verbose` registra cada fila descartada. PostgreSQL 18 añade `REJECT_LIMIT` para fijar un máximo de filas rechazadas |
| `WHERE condición` | Carga solo las filas que la cumplen |
| `HEADER`, `DELIMITER`, `NULL`, `FORCE_NULL`... | Opciones de formato |

`ON_ERROR` solo cubre errores de **formato y tipo** de los datos de entrada; una violación de restricción (clave duplicada, `CHECK`, clave foránea) sigue abortando el `COPY`. Para esos casos se carga primero en una **tabla de preparación** (*staging*) sin restricciones y después se insertan las filas válidas con SQL.

### 2.5. Registro de errores en operaciones masivas

| Mecanismo | Motor | Funcionamiento |
| --- | --- | --- |
| **`FORALL ... SAVE EXCEPTIONS`** | Oracle | Continúa tras los errores de filas individuales; `SQL%BULK_EXCEPTIONS` contiene índice y código de cada error; al final se lanza `ORA-24381` |
| **Registro de errores DML** (`LOG ERRORS INTO`) | Oracle | `INSERT`/`UPDATE`/`MERGE`/`DELETE` **de conjunto** que, en lugar de fallar, guarda las filas erróneas (con el código y mensaje del error y una etiqueta) en una tabla de errores creada con `DBMS_ERRLOG.CREATE_ERROR_LOG`; `REJECT LIMIT` fija cuántos errores se admiten |
| `COPY ... ON_ERROR ignore` | PostgreSQL 17+ | Errores de conversión de tipos |
| Tabla de preparación + validación SQL | Ambos | Cargar todo sin restricciones, separar con consultas las filas inválidas (duplicados, referencias inexistentes) e insertar las válidas |
| Bloque de excepción por fila | Ambos | Válido para volúmenes pequeños; en PostgreSQL, una subtransacción por fila ([S7D5](S7D5_MANEJO_EXCEPCIONES.md), sección 3.4) |

El registro de errores DML tiene limitaciones: algunos errores no se registran y abortan la sentencia (por ejemplo, violaciones de restricciones únicas en inserciones de ruta directa, o restricciones diferidas que fallan al confirmar).

### 2.6. Tamaño del lote

| Factor | Lotes más grandes | Lotes más pequeños |
| --- | --- | --- |
| Viajes de red y cambios de contexto | Menos | Más |
| Memoria (colecciones, búferes del controlador) | Más | Menos |
| Duración de cada transacción (si se confirma por lote) | Mayor: más bloqueos retenidos, más undo, horizonte de `VACUUM` retenido | Menor |
| Trabajo perdido si falla un lote | Mayor | Menor |
| Picos en replicación lógica y CDC | Mayores ([S11D1](S11D1_TRANSACCIONES.md), sección 4.6) | Menores |

Los beneficios de aumentar el lote **se saturan** rápidamente: pasar de 1 a 100 filas por lote suele dividir el tiempo por decenas; pasar de 1 000 a 10 000 apenas mejora. Valores de **cientos a pocos miles** de filas por lote (o transacciones de pocos segundos) son el punto de partida habitual, ajustado con mediciones.

---

## 3. Arquitectura y componentes

### 3.1. Oracle: componentes del procesamiento masivo

| Componente | Función |
| --- | --- |
| `BULK COLLECT`, `FORALL` | Transferencia de lotes entre PL/SQL y SQL ([S8D1](S8D1_PLSQL_ORACLE.md)) |
| `FORALL` con **registros** | `FORALL i IN 1 .. l.COUNT INSERT INTO t VALUES l(i)` (colección de registros con la estructura de la tabla) |
| `SQL%BULK_ROWCOUNT(i)` | Filas afectadas por cada elemento de un `FORALL` |
| `RETURNING ... BULK COLLECT INTO` | Recoger en colecciones los valores generados (identificadores) por el DML masivo |
| `TABLE(coleccion)` | Usar una colección (de tipo de esquema o, desde 12c, de paquete) como tabla en SQL: permite **sustituir el `FORALL` por una sentencia de conjunto** con uniones |
| **DML paralelo** | `ALTER SESSION ENABLE PARALLEL DML` o la indicación `ENABLE_PARALLEL_DML` (12c+) y paralelismo en la sentencia: varios procesos esclavos modifican la tabla a la vez |
| **`DBMS_PARALLEL_EXECUTE`** | Divide una tabla en **trozos** (por `ROWID`, por columna numérica o por una consulta) y ejecuta una sentencia sobre cada trozo en **trabajos del planificador** en paralelo, cada uno con su propia transacción; registra el estado de cada trozo y permite reanudar los fallidos |
| **Tablas externas** | Archivos del servidor (CSV, Data Pump) consultables con SQL (`ORACLE_LOADER`, `ORACLE_DATAPUMP`; desde 18c, tablas externas **en línea** en la cláusula `FROM`); permiten `INSERT /*+ APPEND */ ... SELECT` en paralelo desde archivos |
| **SQL*Loader** | Utilidad de carga desde archivos, con ruta convencional o directa y registro de filas rechazadas (*bad file*) |
| Data Pump | Exportación e importación lógicas masivas |

### 3.2. PostgreSQL: componentes del procesamiento masivo

| Componente | Función |
| --- | --- |
| `COPY` / `\copy` | Carga y exportación masivas |
| Arreglos y `unnest` | Lotes de valores en una sentencia; varios arreglos en paralelo (`unnest(a, b, c)`) |
| `jsonb_to_recordset`, `JSON_TABLE` (17+) | Lotes recibidos como JSON |
| `INSERT ... ON CONFLICT DO UPDATE/NOTHING` | *Upsert* masivo (una sola sentencia); no puede afectar dos veces a la misma fila en un comando (error `ON CONFLICT DO UPDATE command cannot affect row a second time` si el lote contiene claves duplicadas) |
| **`MERGE`** (15+; con `RETURNING` desde 17) | Sincronización masiva con inserciones, actualizaciones y borrados según condiciones |
| `UPDATE ... FROM`, `DELETE ... USING` | Modificaciones masivas basadas en otra tabla o en arreglos |
| Procedimientos con `COMMIT` | Lotes con confirmación intermedia ([S7D3](S7D3_PROCEDIMIENTOS.md)) |
| `CREATE TABLE AS SELECT` | Puede usar **planes paralelos** para la consulta; `INSERT ... SELECT` no usa paralelismo en la parte de lectura en las versiones de referencia |
| Tablas `UNLOGGED` | Tablas de preparación sin WAL |
| Extensiones y herramientas | `pg_bulkload`, `file_fdw`, `postgres_fdw` (con `batch_size` para inserciones remotas), herramientas ETL |

PostgreSQL no ofrece DML paralelo dentro de una sentencia `UPDATE`/`DELETE`; el paralelismo de las modificaciones se consigue con **varias sesiones** que procesan rangos disjuntos de claves (por ejemplo, desde un orquestador o con varios trabajos de `pg_cron`).

### 3.3. Efectos de una operación masiva en el sistema

| Recurso | PostgreSQL | Oracle |
| --- | --- | --- |
| **Registro de transacciones** | WAL proporcional a los datos (más imágenes completas tras los *checkpoints*); `pg_wal` puede crecer si el archivado o las ranuras no siguen el ritmo | Redo proporcional; cambios de grupo de redo frecuentes, `log file switch (checkpoint incomplete)`, archivado saturado |
| **Réplicas** | Retraso de las réplicas físicas y lógicas | Retraso de la standby (*apply lag*) |
| **Undo / versiones** | Filas muertas (actualizaciones y borrados): hinchazón, trabajo de autovacuum | Undo proporcional a los cambios: `ORA-30036`, `ORA-01555` en otras consultas |
| **Índices** | Mantenimiento por fila (o al final en algunas rutas); hinchazón de índices | Mantenimiento por fila (convencional) o al final (ruta directa) |
| **Bloqueos** | Bloqueos de fila de todas las filas modificadas hasta el `COMMIT` | Igual (convencional) o de tabla (ruta directa) |
| **Estadísticas** | Obsoletas hasta el siguiente `ANALYZE` (autovacuum puede tardar) | Obsoletas hasta la siguiente recopilación (con estadísticas en línea en algunas cargas de ruta directa en 12c+) |
| **Caché** | Expulsión de datos útiles de `shared_buffers` (los anillos de búfer de las operaciones masivas lo mitigan) | Lecturas y escrituras directas que evitan la *buffer cache* (ruta directa) |
| **Memoria** | `work_mem`/`maintenance_work_mem` en ordenaciones y creación de índices | PGA (colecciones, ordenaciones) |

---

## 4. Funcionamiento interno

### 4.1. Por qué los índices se crean después de la carga

Mantener un índice B-tree **fila a fila** durante una carga implica insertar cada clave en su posición: accesos aleatorios a hojas del índice, divisiones de páginas y, al final, un índice fragmentado. Crearlo **después** de la carga implica **ordenar** todas las claves una vez y construir el índice de abajo arriba, de forma secuencial y compacta.

Para cargas grandes en tablas vacías o casi vacías, la secuencia óptima suele ser:

1. Crear la tabla **sin índices secundarios** (y, si se puede, sin restricciones ni disparadores).
2. Cargar con la ruta más rápida (`COPY`, ruta directa).
3. Crear los índices (con más memoria: `maintenance_work_mem`, `max_parallel_maintenance_workers` en PostgreSQL; `PARALLEL` y `NOLOGGING` si procede en Oracle).
4. Crear o validar las restricciones (`NOT VALID` + `VALIDATE`, `ENABLE NOVALIDATE` + `VALIDATE`).
5. Recopilar estadísticas (y, en PostgreSQL, `VACUUM` para el mapa de visibilidad si no se usó `FREEZE`).

En tablas grandes **con datos existentes** que reciben una carga relativamente pequeña, eliminar y recrear los índices suele costar más que mantenerlos.

### 4.2. Modificaciones de gran volumen: crear y sustituir

Actualizar o borrar una gran parte de una tabla (por ejemplo, el 40 %) con una sentencia `UPDATE`/`DELETE` genera:

- En PostgreSQL: versiones nuevas o filas muertas por cada fila (la tabla y sus índices casi duplican su tamaño hasta `VACUUM`, que no devuelve el espacio al sistema operativo).
- En Oracle: undo y redo por cada fila, transacción enorme, reversión larga si falla.

La alternativa es **crear una tabla nueva** con el resultado deseado y **sustituir** la antigua:

```text
CREATE TABLE t_nueva AS SELECT ... (filas que se conservan, ya transformadas)    ← ruta directa / paralela
crear índices, restricciones, privilegios, disparadores en t_nueva
(bloqueo breve) renombrar t → t_antigua, t_nueva → t
eliminar t_antigua tras verificar
```

Requiere una ventana en la que la tabla no reciba escrituras (o un mecanismo para aplicar los cambios ocurridos durante la copia), y recrear dependencias (vistas, privilegios, claves foráneas que la referencian). Oracle ofrece **`DBMS_REDEFINITION`** para hacerlo en línea, y en PostgreSQL herramientas como `pg_repack` implementan el mismo principio para la reorganización.

### 4.3. Particiones: la operación masiva más barata

Con tablas **particionadas** por fecha, las purgas y cargas masivas se convierten en operaciones de **metadatos**:

| Operación | PostgreSQL | Oracle |
| --- | --- | --- |
| Purgar un mes | `DROP TABLE` de la partición o `ALTER TABLE ... DETACH PARTITION [CONCURRENTLY]` | `ALTER TABLE ... DROP PARTITION ... UPDATE INDEXES` |
| Vaciar | `TRUNCATE` de la partición | `TRUNCATE PARTITION` |
| Cargar un mes | Cargar en una tabla independiente, crear índices y adjuntarla: `ATTACH PARTITION` (con una restricción `CHECK` previa que evite el recorrido de validación) | **Intercambio de partición** (`EXCHANGE PARTITION ... WITH TABLE`): la tabla cargada pasa a ser la partición de forma instantánea |
| Archivar | `DETACH` y mover a otro esquema/tablespace | `EXCHANGE` con una tabla y moverla; compresión de particiones antiguas |

Borrar 100 millones de filas con `DELETE` puede tardar horas y generar gigabytes de registro de transacciones; eliminar la partición que las contiene tarda segundos. Diseñar el particionamiento pensando en el **ciclo de vida de los datos** es la técnica de procesamiento masivo más eficaz.

### 4.4. `DBMS_PARALLEL_EXECUTE` por dentro

1. `CREATE_TASK`: registra una tarea.
2. `CREATE_CHUNKS_BY_ROWID` (o `BY_NUMBER_COL`, `BY_SQL`): divide la tabla en trozos de aproximadamente N filas o bloques, guardados en `USER_PARALLEL_EXECUTE_CHUNKS`.
3. `RUN_TASK`: crea trabajos del planificador (hasta `parallel_level`) que toman trozos pendientes y ejecutan la sentencia indicada con `:start_id` y `:end_id` sustituidos por los límites del trozo; cada trozo se confirma por separado.
4. Los trozos quedan en estado `PROCESSED` o `PROCESSED_WITH_ERROR` (con el error registrado); `RESUME_TASK` reintenta los fallidos.
5. `DROP_TASK` elimina la tarea.

Requisitos: privilegio `CREATE JOB` y procesos de trabajos disponibles (`JOB_QUEUE_PROCESSES`). La sentencia debe ser **idempotente** o tolerar reintentos, ya que los trozos fallidos se vuelven a ejecutar.

### 4.5. Lotes en PostgreSQL: modificar por rangos de clave

PostgreSQL no admite `LIMIT` directamente en `UPDATE`/`DELETE`; los lotes se construyen seleccionando las claves del lote:

```text
LOOP
    DELETE FROM t WHERE id IN (SELECT id FROM t WHERE condición ORDER BY id LIMIT 10000)  ← un lote
    COMMIT                                                                                 ← (en un procedimiento)
    salir si no se borró nada
    pausa opcional para no saturar réplicas y autovacuum
END LOOP
```

Variantes: lotes por **rangos de clave** (`WHERE id BETWEEN :a AND :b`, avanzando el rango), más predecibles en tablas grandes que el `LIMIT` sobre una condición; uso de `ctid` en tablas sin clave adecuada. El procesamiento por rangos permite también **paralelizar** manualmente (cada sesión, un rango) y **reanudar** desde el último rango completado.

---

## 5. Conceptos técnicos importantes

### 5.1. Elegir la técnica

| Situación | Técnica recomendada |
| --- | --- |
| La transformación es expresable en SQL | **Una sentencia** de conjunto (`INSERT ... SELECT`, `UPDATE ... FROM`, `MERGE`) |
| Carga desde archivos | `COPY` (PostgreSQL); tablas externas o SQL*Loader con ruta directa (Oracle) |
| Carga desde una aplicación | `COPY FROM STDIN` (PostgreSQL); *array binding* / `executeBatch` (Oracle); lotes con `reWriteBatchedInserts` |
| Lógica procedural por fila en el servidor | `BULK COLLECT ... LIMIT` + `FORALL` (Oracle); lotes con arreglos o rangos de claves (PostgreSQL) |
| Volumen enorme en Oracle con tiempo limitado | DML paralelo, ruta directa, `DBMS_PARALLEL_EXECUTE` |
| Volumen enorme en PostgreSQL | Varias sesiones por rangos; `CREATE TABLE AS` paralelo + sustitución |
| Modificar una gran fracción de una tabla | Crear y sustituir, o `DBMS_REDEFINITION` |
| Purgas y cargas periódicas por fecha | Particionamiento y operaciones de partición |
| Datos con errores esperados | `LOG ERRORS` (Oracle), `COPY ... ON_ERROR` (PostgreSQL 17+), tabla de preparación |

### 5.2. Controlar el impacto en el sistema

| Medida | Objetivo |
| --- | --- |
| Ejecutar en ventanas de baja actividad | Reducir la contención con la carga OLTP |
| **Lotes con confirmación** y pausas | Limitar bloqueos, undo, horizonte de `VACUUM`, retraso de réplicas |
| **Vigilar** el retraso de las réplicas, el espacio de `pg_wal`/archivado y el undo durante la ejecución | Detener o ralentizar antes de un problema |
| Aumentar temporalmente recursos de la sesión | `maintenance_work_mem`, `work_mem` (PostgreSQL); paralelismo y PGA (Oracle) |
| Ajustar *checkpoints* para la carga | `max_wal_size` mayor durante cargas grandes (PostgreSQL); grupos de redo suficientes (Oracle) |
| Resource Manager (Oracle) | Limitar el consumo de CPU y paralelismo del proceso masivo |
| **Recopilar estadísticas** al terminar | Evitar planes erróneos en las consultas posteriores |
| En PostgreSQL, `VACUUM (ANALYZE)` tras actualizaciones o borrados masivos | Recuperar espacio para reutilizar, actualizar el mapa de visibilidad y las estadísticas |

### 5.3. Recuperabilidad frente a velocidad

| Técnica rápida | Lo que se sacrifica | Cuándo es aceptable |
| --- | --- | --- |
| `NOLOGGING` + ruta directa (Oracle) | Recuperación desde copias anteriores y propagación a la standby | Tablas de preparación, datos reconstruibles; **nunca** con `FORCE LOGGING` desactivado sin plan (y con Data Guard, `FORCE LOGGING` lo impide) |
| Tablas `UNLOGGED` (PostgreSQL) | Persistencia tras una caída, réplicas | Tablas de preparación |
| `synchronous_commit = off` en la sesión de carga | Las últimas confirmaciones ante una caída | Cargas repetibles |
| Desactivar restricciones o disparadores | Integridad de los datos cargados hasta validarlos | Cargas controladas con validación posterior |
| `wal_level = minimal` (PostgreSQL) | Archivado y réplicas | Cargas iniciales antes de poner el sistema en producción |

Tras una carga con `NOLOGGING` en Oracle, hay que **hacer una copia de seguridad** de los archivos afectados para que vuelvan a ser recuperables ([S11D2](S11D2_ACID.md), sección 6.6).

### 5.4. Restricciones y disparadores durante las cargas

| Elemento | Impacto en cargas masivas | Opciones |
| --- | --- | --- |
| Claves foráneas | Una comprobación por fila | Validar después (`NOT VALID`/`NOVALIDATE` + `VALIDATE`) o cargar en orden correcto con validación previa en la tabla de preparación |
| Restricciones únicas | Necesitan su índice | Mantenerlas (o crear el índice después y validar) |
| Disparadores por fila | Una ejecución por fila; impiden la ruta directa en Oracle | Desactivarlos durante cargas controladas y aplicar su lógica en bloque; en PostgreSQL, `session_replication_role = replica` (requiere privilegios elevados y desactiva también las claves foráneas, que se implementan con disparadores) |
| Disparadores con tablas de transición (PostgreSQL) | Una ejecución por sentencia con todas las filas | Preferirlos a los de fila para lógica de agregación ([S7D4](S7D4_TRIGGERS.md)) |

### 5.5. Medir

Toda operación masiva debe medirse y extrapolarse antes de ejecutarla en producción:

- **Filas por segundo** con una muestra representativa (por ejemplo, el 1 %) en un entorno con volúmenes y hardware comparables.
- **Volumen de registro** generado por millón de filas (`pg_current_wal_lsn()` antes y después y `pg_wal_lsn_diff`; estadística `redo size` en Oracle), para dimensionar el archivado y el impacto en las réplicas.
- **Undo** por millón de filas (`V$TRANSACTION.USED_UBLK`) o filas muertas generadas.
- Tiempo de creación de índices y de recopilación de estadísticas.

---

## 6. Ejemplos ilustrativos

### 6.1. `BULK COLLECT` + `FORALL` con registros, recuento por elemento y `RETURNING`

```sql
DECLARE
    CURSOR c_origen IS
        SELECT o.cliente_ext, o.nombre, o.email, o.pais
        FROM   staging.cliente_externo o
        WHERE  o.lote_id = :lote;
    TYPE t_origen  IS TABLE OF c_origen%ROWTYPE;
    TYPE t_destino IS TABLE OF ventas.cliente%ROWTYPE;
    TYPE t_ids     IS TABLE OF ventas.cliente.cliente_id%TYPE;
    v_origen  t_origen;
    v_destino t_destino := t_destino();
    v_ids     t_ids;
BEGIN
    OPEN c_origen;
    LOOP
        FETCH c_origen BULK COLLECT INTO v_origen LIMIT 2000;
        EXIT WHEN v_origen.COUNT = 0;

        v_destino.DELETE;
        v_destino.EXTEND(v_origen.COUNT);
        FOR i IN 1 .. v_origen.COUNT LOOP                   -- lógica procedural en memoria
            v_destino(i).cliente_id := ventas.seq_cliente.NEXTVAL;
            v_destino(i).nombre     := INITCAP(TRIM(v_origen(i).nombre));
            v_destino(i).email      := LOWER(TRIM(v_origen(i).email));
            v_destino(i).pais       := NVL(v_origen(i).pais, 'CO');
            v_destino(i).alta       := SYSDATE;
        END LOOP;

        FORALL i IN 1 .. v_destino.COUNT
            INSERT INTO ventas.cliente VALUES v_destino(i)          -- registro completo
            RETURNING cliente_id BULK COLLECT INTO v_ids;

        COMMIT;
    END LOOP;
    CLOSE c_origen;
END;
/
```

Si la transformación pudiera expresarse en SQL (como en este ejemplo, que solo usa funciones de texto), una sola sentencia `INSERT ... SELECT` sería aún más eficiente; el patrón tiene sentido cuando la lógica por fila es realmente procedural.

### 6.2. `SAVE EXCEPTIONS` frente al registro de errores DML (Oracle)

```sql
-- Registro de errores DML: sentencia de conjunto que no se detiene por filas erróneas
EXEC DBMS_ERRLOG.CREATE_ERROR_LOG('VENTAS', 'CLIENTE', 'ERR$_CLIENTE');

INSERT INTO ventas.cliente (cliente_id, nombre, email, pais, alta)
SELECT ventas.seq_cliente.NEXTVAL, INITCAP(TRIM(nombre)), LOWER(TRIM(email)), NVL(pais, 'CO'), SYSDATE
FROM   staging.cliente_externo
WHERE  lote_id = 2026121101
LOG ERRORS INTO ventas.err$_cliente ('lote 2026121101') REJECT LIMIT UNLIMITED;

SELECT ora_err_number$, ora_err_mesg$, ora_err_tag$, nombre, email
FROM   ventas.err$_cliente
WHERE  ora_err_tag$ = 'lote 2026121101';
```

Comparado con `FORALL ... SAVE EXCEPTIONS`, el registro de errores DML evita PL/SQL por completo y guarda las filas erróneas con sus datos y su error, listas para revisarlas y corregirlas.

### 6.3. Ruta directa, `APPEND_VALUES` y DML paralelo (Oracle)

```sql
-- Carga de ruta directa en paralelo desde una tabla de preparación
ALTER SESSION ENABLE PARALLEL DML;
INSERT /*+ APPEND PARALLEL(h, 8) */ INTO ventas.movimiento_hist h
SELECT /*+ PARALLEL(m, 8) */ * FROM ventas.movimiento m
WHERE  m.fecha < DATE '2025-01-01';
COMMIT;      -- obligatorio antes de volver a leer la tabla (ORA-12838)

-- Ruta directa desde FORALL (11gR2+)
FORALL i IN 1 .. v_filas.COUNT
    INSERT /*+ APPEND_VALUES */ INTO ventas.movimiento_hist VALUES v_filas(i);
COMMIT;
```

```sql
-- ¿Se usó realmente la ruta directa y el paralelismo? (en el plan, tras ejecutar)
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(format => 'BASIC +PARALLEL +NOTE'));
-- Buscar "LOAD AS SELECT" (ruta directa) frente a "LOAD TABLE CONVENTIONAL", y la nota de DML paralelo
```

`APPEND_VALUES` con lotes pequeños es contraproducente: cada ejecución formatea bloques nuevos por encima de la marca de agua alta, dejando bloques semivacíos; se usa con lotes grandes.

### 6.4. `DBMS_PARALLEL_EXECUTE` por `ROWID`

```sql
BEGIN
    DBMS_PARALLEL_EXECUTE.CREATE_TASK('recalculo_saldos');
    DBMS_PARALLEL_EXECUTE.CREATE_CHUNKS_BY_ROWID(
        task_name   => 'recalculo_saldos',
        table_owner => 'VENTAS',
        table_name  => 'CUENTA',
        by_row      => TRUE,
        chunk_size  => 50000);
    DBMS_PARALLEL_EXECUTE.RUN_TASK(
        task_name      => 'recalculo_saldos',
        sql_stmt       => 'UPDATE ventas.cuenta c
                           SET    saldo = (SELECT NVL(SUM(importe), 0) FROM ventas.movimiento m
                                           WHERE m.cuenta_id = c.cuenta_id)
                           WHERE  rowid BETWEEN :start_id AND :end_id',
        language_flag  => DBMS_SQL.NATIVE,
        parallel_level => 8);
END;
/

SELECT status, COUNT(*) FROM user_parallel_execute_chunks
WHERE  task_name = 'recalculo_saldos' GROUP BY status;

-- Reintentar los trozos fallidos y limpiar
EXEC DBMS_PARALLEL_EXECUTE.RESUME_TASK('recalculo_saldos');
EXEC DBMS_PARALLEL_EXECUTE.DROP_TASK('recalculo_saldos');
```

La sentencia es idempotente (recalcula el saldo desde los movimientos), por lo que reintentar un trozo es seguro.

### 6.5. Tabla externa en línea (Oracle 18c+)

```sql
INSERT /*+ APPEND */ INTO staging.cliente_externo (cliente_ext, nombre, email, pais, lote_id)
SELECT cliente_ext, nombre, email, pais, 2026121101
FROM   EXTERNAL (
         (cliente_ext VARCHAR2(20), nombre VARCHAR2(200), email VARCHAR2(320), pais VARCHAR2(2))
         TYPE ORACLE_LOADER
         DEFAULT DIRECTORY dir_cargas
         ACCESS PARAMETERS (
             RECORDS DELIMITED BY NEWLINE SKIP 1
             BADFILE dir_cargas:'clientes_2026121101.bad'
             FIELDS CSV WITH EMBEDDED TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
             MISSING FIELD VALUES ARE NULL)
         LOCATION ('clientes_2026121101.csv')
         REJECT LIMIT UNLIMITED);
COMMIT;
```

El archivo se lee directamente con SQL; las filas con formato incorrecto van al archivo de rechazos.

### 6.6. `COPY` en PostgreSQL: desde el cliente, con errores y con `FREEZE`

```sql
-- Desde psql, con el archivo en el equipo del cliente
\copy staging.cliente_externo (cliente_ext, nombre, email, pais) FROM 'clientes.csv' WITH (FORMAT csv, HEADER true)

-- PostgreSQL 17+: descartar filas con errores de tipo y registrarlas
COPY staging.cliente_externo (cliente_ext, nombre, email, pais, fecha_alta)
FROM STDIN WITH (FORMAT csv, HEADER true, ON_ERROR ignore, LOG_VERBOSITY verbose);
-- NOTICE: skipping row due to data type incompatibility at line 1834 for column "fecha_alta": "31/02/2026"
-- NOTICE: 12 rows were skipped due to data type incompatibility

-- Carga inicial con filas ya congeladas (tabla creada en la misma transacción)
BEGIN;
CREATE TABLE hist.movimiento_2024 (LIKE ventas.movimiento INCLUDING DEFAULTS);
COPY hist.movimiento_2024 FROM '/datos/movimiento_2024.csv' WITH (FORMAT csv, FREEZE true);
COMMIT;
```

Con `FREEZE`, las consultas posteriores no tienen que fijar bits de pista y la tabla no necesita un `VACUUM` de congelamiento; las filas son visibles inmediatamente para otras transacciones (incluso las que tomaron su instantánea antes, una excepción documentada a las reglas de MVCC).

### 6.7. *Upsert* masivo con arreglos y `MERGE` (PostgreSQL)

```sql
-- La aplicación envía tres arreglos en una sola llamada
INSERT INTO catalogo.precio (producto_id, lista, precio, actualizado)
SELECT v.producto_id, 'GENERAL', v.precio, now()
FROM   unnest($1::bigint[], $2::numeric[]) AS v(producto_id, precio)
ON CONFLICT (producto_id, lista) DO UPDATE
SET    precio = EXCLUDED.precio, actualizado = EXCLUDED.actualizado
WHERE  catalogo.precio.precio IS DISTINCT FROM EXCLUDED.precio;     -- no reescribir filas sin cambios
```

```sql
-- Sincronización completa desde una tabla de preparación (15+; RETURNING desde 17)
MERGE INTO catalogo.producto p
USING staging.producto_externo s ON p.codigo = s.codigo
WHEN MATCHED AND s.baja THEN
    DELETE
WHEN MATCHED AND (p.nombre, p.categoria) IS DISTINCT FROM (s.nombre, s.categoria) THEN
    UPDATE SET nombre = s.nombre, categoria = s.categoria
WHEN NOT MATCHED AND NOT s.baja THEN
    INSERT (codigo, nombre, categoria) VALUES (s.codigo, s.nombre, s.categoria)
RETURNING merge_action(), p.codigo;
```

La condición `IS DISTINCT FROM` evita actualizar filas idénticas, que en PostgreSQL generarían versiones nuevas (y WAL, y filas muertas) sin ningún cambio real.

### 6.8. Purga por lotes en un procedimiento (PostgreSQL)

```sql
CREATE OR REPLACE PROCEDURE admin.purgar_eventos(p_antes date, p_lote int DEFAULT 20000, p_pausa numeric DEFAULT 0.2)
LANGUAGE plpgsql AS $$
DECLARE
    v_n bigint;
    v_total bigint := 0;
BEGIN
    LOOP
        DELETE FROM app.evento
        WHERE  evento_id IN (SELECT evento_id FROM app.evento
                             WHERE  creado < p_antes
                             ORDER  BY evento_id
                             LIMIT  p_lote);
        GET DIAGNOSTICS v_n = ROW_COUNT;
        v_total := v_total + v_n;
        COMMIT;
        EXIT WHEN v_n = 0;
        RAISE NOTICE '% filas borradas', v_total;
        PERFORM pg_sleep(p_pausa);          -- dar margen a las réplicas y a autovacuum
    END LOOP;
END;
$$;

CALL admin.purgar_eventos(DATE '2025-01-01');
VACUUM (ANALYZE) app.evento;
```

Si la tabla estuviera particionada por fecha, la misma purga sería un `DROP` de las particiones antiguas.

### 6.9. Lotes desde JDBC

```java
// PostgreSQL: con reWriteBatchedInserts=true en la URL, los lotes se envían como INSERT de varias filas
// jdbc:postgresql://db-ventas:5432/erp?reWriteBatchedInserts=true
// Oracle: executeBatch usa array binding (una ejecución con un arreglo de valores)
conn.setAutoCommit(false);
try (PreparedStatement ps = conn.prepareStatement(
        "INSERT INTO ventas.lectura (sensor_id, momento, valor) VALUES (?, ?, ?)")) {
    int n = 0;
    for (Lectura l : lecturas) {
        ps.setLong(1, l.sensor());
        ps.setTimestamp(2, l.momento());
        ps.setBigDecimal(3, l.valor());
        ps.addBatch();
        if (++n % 1000 == 0) { ps.executeBatch(); conn.commit(); }
    }
    ps.executeBatch();
    conn.commit();
}
```

```java
// PostgreSQL: COPY desde la aplicación (la vía más rápida)
CopyManager cm = conn.unwrap(PGConnection.class).getCopyAPI();
long filas = cm.copyIn("COPY ventas.lectura (sensor_id, momento, valor) FROM STDIN WITH (FORMAT csv)", lectorCsv);
```

### 6.10. Crear y sustituir para una modificación masiva (PostgreSQL)

```sql
BEGIN;
CREATE TABLE ventas.pedido_nuevo AS
SELECT pedido_id, cliente_id, fecha,
       CASE WHEN estado = 'PEND' THEN 'PENDIENTE' ELSE estado END AS estado,   -- la transformación masiva
       total
FROM   ventas.pedido;
-- índices, restricciones, privilegios y disparadores sobre pedido_nuevo ...
ALTER TABLE ventas.pedido_nuevo ADD PRIMARY KEY (pedido_id);
LOCK TABLE ventas.pedido IN ACCESS EXCLUSIVE MODE;       -- breve: solo para el cambio de nombres
ALTER TABLE ventas.pedido RENAME TO pedido_antiguo;
ALTER TABLE ventas.pedido_nuevo RENAME TO pedido;
COMMIT;
ANALYZE ventas.pedido;
```

Simplificado: en un caso real hay que considerar las escrituras durante la copia, las claves foráneas que referencian la tabla, las vistas dependientes (que siguen apuntando a la tabla renombrada) y las secuencias.

### 6.11. Medir el registro de transacciones generado

```sql
-- PostgreSQL
SELECT pg_current_wal_lsn() AS lsn_inicio \gset
-- ... ejecutar una muestra de la operación ...
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn_inicio')) AS wal_generado;
```

```sql
-- Oracle: redo generado por la sesión actual
SELECT n.name, s.value
FROM   v$mystat s JOIN v$statname n ON n.statistic# = s.statistic#
WHERE  n.name IN ('redo size', 'undo change vector size');
```

Si la muestra del 1 % genera 2 GB de WAL, la operación completa generará unos 200 GB: hay que comprobar que el archivado, el disco de `pg_wal` y las réplicas pueden absorberlos, o dividirla en ventanas.

---

## 7. Enfoque profesional DBA

- **Elegir la técnica más alta del espectro** que permita la lógica: SQL de conjunto, rutas de carga directa y particiones antes que bucles; lotes antes que filas sueltas.
- **Asesorar a los desarrolladores** sobre los lotes desde la aplicación (`executeBatch`, `reWriteBatchedInserts`, `COPY FROM STDIN`, *array binding*) y sobre el tamaño de lote.
- **Diseñar el particionamiento** pensando en las purgas y cargas periódicas.
- **Planificar las operaciones masivas**: medición con muestras, estimación del registro de transacciones y del undo, ventana, lotes, pausas, plan de vuelta atrás y reanudación.
- **Controlar el impacto durante la ejecución**: retraso de réplicas, espacio de `pg_wal` y archivado, undo, bloqueos, autovacuum; ralentizar o detener si es necesario.
- **Gestionar los errores en bloque**: `LOG ERRORS`, `SAVE EXCEPTIONS`, `COPY ... ON_ERROR`, tablas de preparación con validación SQL.
- **Aprovechar el paralelismo** de forma controlada: DML paralelo y `DBMS_PARALLEL_EXECUTE` en Oracle (con Resource Manager); sesiones por rangos en PostgreSQL.
- **Equilibrar velocidad y recuperabilidad**: `NOLOGGING`/`UNLOGGED` solo donde se acepta, copias de seguridad tras cargas no registradas, `FORCE LOGGING` con Data Guard.
- **Cerrar correctamente**: índices y restricciones tras la carga, estadísticas, `VACUUM` en PostgreSQL, verificación de los datos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Fila a fila desde la aplicación con `COMMIT` por fila | Rendimiento limitado por red y confirmaciones | Lotes, `COPY`, *array binding* |
| `executeBatch` en PostgreSQL sin `reWriteBatchedInserts` | Mejora limitada | Activarlo o usar `COPY` |
| `BULK COLLECT` sin `LIMIT` | Agotamiento de PGA (`ORA-04036`) | `LIMIT` de cientos a miles |
| Lotes enormes en una sola transacción | Bloqueos, undo, horizonte de `VACUUM`, picos en CDC | Confirmar por lotes (con reanudación) |
| Inserción de ruta directa y lectura en la misma transacción | `ORA-12838` | Confirmar antes de leer |
| `APPEND` con cargas pequeñas repetidas | Crecimiento de la tabla sin reutilizar espacio | Ruta convencional para cargas pequeñas |
| Ruta directa que pasa a convencional sin avisar | Rendimiento inesperado | Comprobar el plan (`LOAD AS SELECT`) |
| `NOLOGGING` sin copia posterior | Datos no recuperables; corrupción lógica en la standby | `FORCE LOGGING` con Data Guard; copia tras la carga |
| `COPY ... ON_ERROR` esperando que filtre duplicados | El `COPY` falla igualmente | Tabla de preparación y validación SQL |
| `ON CONFLICT DO UPDATE` con claves duplicadas en el lote | Error de fila afectada dos veces | Eliminar duplicados en el lote (`DISTINCT ON`) |
| `UPDATE` masivo que reescribe filas sin cambios (PostgreSQL) | WAL y filas muertas innecesarias | `WHERE ... IS DISTINCT FROM` |
| `UPDATE`/`DELETE` de una gran fracción de la tabla | Hinchazón, transacción enorme | Crear y sustituir; particiones |
| Índices mantenidos durante cargas iniciales grandes | Carga lenta, índices fragmentados | Crear índices después |
| `session_replication_role = replica` para "acelerar" | Claves foráneas sin comprobar | Validación explícita posterior |
| Estadísticas no actualizadas tras la carga | Planes erróneos | `ANALYZE` / `DBMS_STATS` al terminar |
| Operación masiva sin vigilar las réplicas | Retraso de horas; conmutación con pérdida | Lotes con pausas; vigilancia del retraso |
| Trozos de `DBMS_PARALLEL_EXECUTE` no idempotentes | Datos duplicados al reintentar | Diseñar sentencias reintentables |

---

## 9. Resumen conceptual

- El **procesamiento masivo** cubre cargas, ETL, purgas, recálculos y migraciones; las diferencias entre técnicas son de **órdenes de magnitud**, por **viajes de red**, **cambios de contexto**, **confirmaciones**, análisis y mantenimiento de índices.
- El espectro va de **fila a fila** a **lotes**, **sentencias de conjunto**, **rutas de carga directa** y **paralelismo**; hay que subir en él tanto como permita la lógica.
- Desde la aplicación: `executeBatch` (con **array binding** en Oracle y **`reWriteBatchedInserts`** en PostgreSQL), inserciones de varias filas, arreglos o JSON como parámetros, y **`COPY FROM STDIN`**.
- **PostgreSQL**: `COPY` (con **`FREEZE`** para cargas en tablas nuevas y **`ON_ERROR ignore`** desde 17 para errores de tipo), `unnest` con varios arreglos, `INSERT ... ON CONFLICT`, **`MERGE`** (con `RETURNING` desde 17), lotes por rangos de clave en procedimientos con `COMMIT`, paralelismo mediante varias sesiones y `CREATE TABLE AS` paralelo.
- **Oracle**: `FORALL` con registros, `SQL%BULK_ROWCOUNT` y `RETURNING BULK COLLECT`; **registro de errores DML** (`LOG ERRORS`); **ruta directa** (`APPEND`, `APPEND_VALUES`; bloqueo de tabla, `ORA-12838`, sin reutilizar espacio); **DML paralelo**; **`DBMS_PARALLEL_EXECUTE`** por trozos reanudables; **tablas externas** (en línea desde 18c) y SQL*Loader.
- Para modificar una gran fracción de una tabla, **crear y sustituir** (o `DBMS_REDEFINITION`); para purgas y cargas periódicas, **operaciones de partición** (`DROP`/`DETACH`/`ATTACH`, `EXCHANGE`).
- En cargas grandes: tabla sin índices secundarios, carga rápida, **índices después**, restricciones validadas después, **estadísticas** y `VACUUM`.
- Las operaciones masivas afectan al **registro de transacciones**, las **réplicas**, el **undo**/`VACUUM`, los **bloqueos** y las **estadísticas**: se miden con muestras, se ejecutan por lotes con pausas y se vigilan; las técnicas sin registro (`NOLOGGING`, `UNLOGGED`) cambian velocidad por recuperabilidad.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Populating a Database (recomendaciones para cargas masivas)](https://www.postgresql.org/docs/current/populate.html)
- [PostgreSQL — COPY (`FREEZE`, `ON_ERROR`, `LOG_VERBOSITY`, `REJECT_LIMIT`)](https://www.postgresql.org/docs/current/sql-copy.html)
- [PostgreSQL — INSERT (`ON CONFLICT`)](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL — MERGE](https://www.postgresql.org/docs/current/sql-merge.html)
- [PostgreSQL — Table Partitioning: Partition Maintenance](https://www.postgresql.org/docs/current/ddl-partitioning.html#DDL-PARTITIONING-DECLARATIVE-MAINTENANCE)
- [PostgreSQL — Parallel Query: When Can Parallel Query Be Used?](https://www.postgresql.org/docs/current/when-can-parallel-query-be-used.html)
- [PostgreSQL — libpq Pipeline Mode](https://www.postgresql.org/docs/current/libpq-pipeline-mode.html)
- [PostgreSQL JDBC Driver — Connection parameters (`reWriteBatchedInserts`) y CopyManager](https://jdbc.postgresql.org/documentation/use/)
- [psycopg 3 — Using COPY TO and COPY FROM](https://www.psycopg.org/psycopg3/docs/basic/copy.html)

### Oracle Database

- [Oracle Database 19c — PL/SQL Language Reference: Bulk SQL and Bulk Binding (`FORALL`, `BULK COLLECT`, `SQL%BULK_ROWCOUNT`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-optimization-and-tuning.html)
- [Oracle Database 19c — Administrator's Guide: Inserting Data with Direct-Path INSERT / DML Error Logging](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_ERRLOG`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_ERRLOG.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_PARALLEL_EXECUTE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_PARALLEL_EXECUTE.html)
- [Oracle Database 19c — VLDB and Partitioning Guide: Parallel DML y mantenimiento de particiones](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)
- [Oracle Database 19c — Utilities: External Tables y SQL*Loader](https://docs.oracle.com/en/database/oracle/oracle-database/19/sutil/)
- [Oracle Database 19c — SQL Language Reference: INSERT (`error_logging_clause`, indicaciones `APPEND`/`APPEND_VALUES`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/INSERT.html)
- [Oracle Database 19c — PL/SQL Packages: `DBMS_REDEFINITION`](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_REDEFINITION.html)
- [Oracle Database 19c — JDBC Developer's Guide: Performance Extensions (Update Batching)](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/)

# Examen diario — Semana 12, Día 5: Bulk processing

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 12, Día 5: *Bulk processing*), `FUNDAMENTALS/S12D5_BULK_PROCESSING.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y operación):**
  - Espectro de técnicas, desde el procesamiento fila a fila hasta el paralelismo; lotes desde la aplicación (`executeBatch`, `reWriteBatchedInserts`, arreglos, `COPY FROM STDIN`, *array binding*, modo *pipeline*).
  - Inserción convencional frente a ruta directa en Oracle (`APPEND`, marca de agua alta, `ORA-12838`, bloqueo de tabla).
  - `COPY` en PostgreSQL (formas, `FREEZE`, `ON_ERROR`, `WHERE`).
  - Registro de errores (`SAVE EXCEPTIONS`, `LOG ERRORS`, `ON_ERROR`, tabla de preparación); tamaño del lote.
  - Componentes en Oracle (`FORALL` con registros, `SQL%BULK_ROWCOUNT`, `RETURNING BULK COLLECT`, `TABLE()`, DML paralelo, `DBMS_PARALLEL_EXECUTE`, tablas externas, SQL\*Loader).
  - Componentes en PostgreSQL (`unnest`, `ON CONFLICT`, `MERGE`, `UPDATE ... FROM`, `UNLOGGED`, varias sesiones por rangos).
  - Efectos en el sistema (registro, réplicas, undo y versiones, índices, bloqueos, estadísticas, caché).
  - Índices después de la carga; crear y sustituir; operaciones de partición; lotes por rangos de clave.
  - Elegir la técnica; controlar el impacto; recuperabilidad frente a velocidad; restricciones y disparadores en las cargas; medición.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SQL tuning, estadísticas y planes → Semana 13.
  - Parámetros de memoria y WAL (`work_mem`, `max_wal_size`) → Semana 15.
  - VACUUM y autovacuum en detalle → Semanas 17 y 24; redo y undo en Oracle → Semana 20.
  - Índices en profundidad → Semana 35; paralelismo y benchmarking → Semana 38.
  - Data Pump y backups → Semanas 40 a 43; replicación → Semanas 44 a 47.
  - Resource Manager → Semana 34; particionamiento en detalle → Semana 68; `DBMS_REDEFINITION` y operaciones online → Semana 71.
  - No se pide escribir código completo.

---

## Sección teórica

1. Describe el espectro de técnicas de procesamiento masivo y enuncia su regla práctica. ¿Cuándo se justifican los niveles fila a fila y por lotes en el servidor?

2. Compara la inserción convencional y la de ruta directa en Oracle: dónde escribe, undo, redo, bloqueo, lectura posterior, espacio libre e índices. ¿Qué condiciones hacen que Oracle use la ruta convencional sin avisar?

3. Explica las formas de `COPY` y los privilegios que exige cada una. ¿Qué hace `FREEZE` y qué condición exige?

4. Explica qué errores cubre `COPY ... ON_ERROR` y cuáles no. ¿Qué técnica usarías para los que no cubre?

5. Compara `FORALL ... SAVE EXCEPTIONS` y `LOG ERRORS INTO`. ¿Qué limitaciones tiene el registro de errores DML?

6. ¿Qué factores determinan el tamaño del lote? ¿Por qué se saturan los beneficios y qué rango recomienda el material?

7. ¿Qué efectos tiene una operación masiva en el registro de transacciones, las réplicas, el undo o las versiones, las estadísticas y la caché en cada motor?

8. ¿Por qué los índices se crean después de una carga grande? ¿Cuándo no compensa eliminarlos y recrearlos?

9. Explica por qué las particiones convierten purgas y cargas en operaciones de metadatos. ¿Cómo se carga un mes en cada motor?

---

## Sección práctica

**Ejercicio 1. Carga inicial.** Hay que cargar 500 millones de filas desde CSV en una tabla nueva antes de la puesta en producción.

a) Describe la secuencia óptima de cinco pasos.
b) ¿Qué ruta de carga usarías en cada motor?
c) En PostgreSQL, ¿qué aporta crear la tabla en la misma transacción y usar `FREEZE`? ¿Qué harías si no se usa `FREEZE`?
d) ¿Qué técnicas de velocidad podrías aplicar y qué sacrificas con cada una (`NOLOGGING`, `UNLOGGED`, `synchronous_commit`, `wal_level = minimal`)?
e) Tras una carga `NOLOGGING` en Oracle, ¿qué es obligatorio?
f) ¿Cómo tratarías las claves foráneas y los disparadores por fila?

**Ejercicio 2. Purga masiva.** Hay que eliminar el 40 % de una tabla de 300 millones de filas.

a) Explica los efectos de un `DELETE` único en cada motor.
b) Describe la alternativa de crear y sustituir, y sus requisitos.
c) Si la tabla estuviera particionada por fecha, ¿cómo cambiaría la operación?
d) Si hay que hacerlo con `DELETE` en PostgreSQL, describe el patrón por lotes y por qué se prefieren los rangos de clave al `LIMIT`.
e) ¿Qué harías al terminar en PostgreSQL?

**Ejercicio 3. Carga desde una aplicación.** Una aplicación Java inserta 2 millones de filas, una a una, con autocommit.

a) Identifica el nivel del espectro y el coste.
b) Propón la mejora en PostgreSQL (dos opciones) y en Oracle.
c) ¿Qué límite tiene `INSERT ... VALUES` de varias filas en PostgreSQL?
d) Se quiere hacer un *upsert* masivo en PostgreSQL. Compara `ON CONFLICT` y `MERGE`, y explica el error de afectar dos veces a la misma fila.
e) ¿Cómo recogerías en Oracle los identificadores generados por un DML masivo?

**Ejercicio 4. Paralelismo.** Hay que actualizar 1.000 millones de filas en una ventana de 4 horas.

a) En Oracle, compara el DML paralelo y `DBMS_PARALLEL_EXECUTE`.
b) Describe los pasos de `DBMS_PARALLEL_EXECUTE` y sus requisitos.
c) ¿Por qué la sentencia debe ser idempotente?
d) ¿Cómo se paraleliza en PostgreSQL, que no tiene DML paralelo en `UPDATE`?
e) ¿Qué diferencia de paralelismo hay entre `CREATE TABLE AS` e `INSERT ... SELECT` en PostgreSQL?

**Ejercicio 5. Control del impacto y medición.** Antes de ejecutar un proceso masivo en producción:

a) ¿Qué medirías con una muestra y cómo obtendrías el volumen de registro en cada motor?
b) Enumera las medidas para controlar el impacto durante la ejecución.
c) Durante una carga, la réplica acumula retraso y `pg_wal` crece. ¿Qué haces?
d) Un proceso hace `INSERT /*+ APPEND */` y luego, en la misma transacción, consulta la tabla. ¿Qué ocurre?
e) Cargas repetidas con `APPEND` tras borrados hacen crecer la tabla. ¿Por qué?
f) ¿Por qué hay que recopilar estadísticas al terminar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Fila a fila en la app → lotes desde la app → fila a fila en el servidor → lotes en el servidor → una sentencia → carga directa → paralelismo. Subir tanto como permita la lógica; 3 y 4 solo con lógica por fila no expresable en SQL. |
| T2 | Ruta directa: por encima de la HWM, undo mínimo, redo completo o mínimo con NOLOGGING, bloqueo de tabla, `ORA-12838`, no reutiliza el espacio libre, índices al final. Disparadores o FK activas la desactivan sin avisar. |
| T3 | Archivo del servidor (`pg_read_server_files`), STDIN/`\copy` del cliente, PROGRAM (`pg_execute_server_program`), TO STDOUT. FREEZE inserta las filas congeladas si la tabla se creó o truncó en la misma transacción. |
| T4 | Solo errores de formato o tipo (17+); las violaciones de restricciones abortan. Tabla de preparación más validación SQL. |
| T5 | SAVE EXCEPTIONS continúa con `SQL%BULK_EXCEPTIONS` y lanza `ORA-24381` al final; LOG ERRORS guarda las filas erróneas en las sentencias de conjunto. Algunos errores no se registran (únicas en ruta directa, etc.). |
| T6 | Viajes, memoria, duración de la transacción (bloqueos, undo, horizonte), trabajo perdido, picos de CDC. 1→100 mejora mucho; 1.000→10.000, apenas. Cientos a pocos miles. |
| T7 | WAL o redo proporcional (`pg_wal`, archivado), retraso de las réplicas, filas muertas o undo (`ORA-30036`/`01555`), estadísticas obsoletas, expulsión de la caché (anillos de búfer / lecturas directas). |
| T8 | Mantener el índice fila a fila genera accesos aleatorios, divisiones y fragmentación; crearlo después es ordenado, compacto y paralelo. No compensa en tablas grandes con datos que reciben cargas pequeñas. |
| T9 | DROP, TRUNCATE o DETACH frente a borrar fila a fila. PG: cargar una tabla, indexarla, CHECK previo y ATTACH. Oracle: EXCHANGE PARTITION. |
| P1 | a) Sin índices ni restricciones → carga rápida → índices con más memoria y en paralelo → restricciones NOT VALID/NOVALIDATE + VALIDATE → estadísticas (VACUUM). b) COPY; tablas externas/SQL\*Loader direct. c) Sin trabajo posterior de bits de pista ni congelamiento; si no, VACUUM. d) Recuperabilidad, persistencia o réplicas, últimas confirmaciones, archivado. e) Copia de seguridad de los archivos afectados. f) Validar después; desactivar disparadores y aplicar su lógica en bloque (`session_replication_role`). |
| P2 | a) PG: filas muertas y bloat de tabla e índices; Oracle: undo y redo enormes, reversión larga. b) CTAS con lo que se conserva, índices y dependencias, renombrado breve; ventana sin escrituras y recrear dependencias. c) DROP o DETACH de las particiones. d) Lotes con COMMIT en un procedimiento y pausas; los rangos son más predecibles. e) `VACUUM (ANALYZE)`. |
| P3 | a) Nivel 1: un viaje y un commit por fila. b) `reWriteBatchedInserts` + `executeBatch` o `COPY FROM STDIN`; array binding/`executeBatch`. c) 65.535 parámetros. d) ON CONFLICT es un upsert sencillo; MERGE admite insertar, actualizar y borrar. Duplicados en la entrada provocan el error: deduplicar. e) `RETURNING … BULK COLLECT INTO`. |
| P4 | a) DML paralelo: una sentencia con esclavos; DPE: trozos en trabajos con commit por trozo y reintentos. b) CREATE_TASK → CREATE_CHUNKS → RUN_TASK → estado y RESUME_TASK → DROP_TASK; `CREATE JOB` y `JOB_QUEUE_PROCESSES`. c) Los trozos fallidos se reejecutan. d) Varias sesiones con rangos disjuntos. e) CTAS puede usar un plan paralelo; INSERT…SELECT no en la lectura. |
| P5 | a) Filas por segundo, WAL o redo por millón (`pg_wal_lsn_diff`; `redo size`), undo (`USED_UBLK`), tiempo de índices y estadísticas. b) Ventanas, lotes con pausas, vigilancia, recursos de sesión, checkpoints, Resource Manager, estadísticas o VACUUM. c) Ralentizar o detener y revisar el archivado o las ranuras. d) `ORA-12838`. e) La ruta directa no reutiliza el espacio libre. f) Evitar planes erróneos. |

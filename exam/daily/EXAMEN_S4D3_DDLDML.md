# Examen diario — Semana 4, Día 3: DDL y DML

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 4, Día 3: *DDL y DML*), `FUNDAMENTALS/S4D3_DDL_DML.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y operativo):**
  - Sublenguajes de SQL y por qué su clasificación no es universal.
  - Diferencias entre DDL y DML; el DDL como DML sobre el diccionario; SQL declarativo.
  - Atomicidad de sentencia y su efecto sobre la transacción en cada motor.
  - Sentencias DDL y DML principales (`MERGE`, `ON CONFLICT`, `COPY`, `RETURNING`); dependencias entre objetos.
  - Ciclo de ejecución del DDL; COMMIT implícito en Oracle frente a DDL transaccional en PostgreSQL.
  - Bloqueos del DDL: cola de bloqueos y `lock_timeout`; `ORA-00054`, `DDL_LOCK_TIMEOUT` y `ONLINE`.
  - Cambios solo de metadatos frente a reescritura; invalidación de cachés y planes.
  - Ciclo del DML; versiones de fila en PostgreSQL (`xmin`/`xmax`, tuplas muertas, HOT) frente a undo en Oracle (ITL, `ORA-01555`).
  - `DELETE` frente a `TRUNCATE` frente a `DROP`; papelera de reciclaje.
  - Rutas de carga masiva; volumen de registro; transacciones largas; DML por lotes.
  - Auditoría de DDL, extracción del DDL, migraciones versionadas (*expand and contract*), bloqueos de fila a nivel introductorio.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Restricciones en detalle → Semana 4, Día 4.
  - Control de transacciones, aislamiento y savepoints → Semana 4, Día 5.
  - SQL avanzado (JOIN, subconsultas, CTE) → Semana 5.
  - Event triggers y triggers de sistema en la práctica → Semanas 7 y 8.
  - Locks y deadlocks en profundidad → Semana 11.
  - Bulk processing en PL → Semana 12.
  - GRANT y REVOKE → Semana 16; Semana 21.
  - Vacuum, autovacuum y bloat → Semana 17; Semanas 24 y 30.
  - Undo y redo como administración → Semana 20.
  - Auditoría en la práctica → Semana 21, Día 5; Semana 26.
  - Internals de MVCC → Semana 28; internals de undo → Semana 33.
  - Data Pump y `pg_dump` → Semana 40; Flashback y recuperación → Semana 43.
  - Replicación → Semana 44.
  - Operaciones en línea y redefinición → Semana 71.
  - No se pide escribir sentencias.

---

## Sección teórica

1. ¿Por qué la clasificación de los sublenguajes de SQL no es universal? Pon el ejemplo de Oracle y explica qué es lo realmente importante de cada sentencia.

2. Explica por qué ejecutar DDL es, internamente, ejecutar DML sobre el diccionario. ¿Qué catálogos o tablas se modifican en cada motor al crear una tabla?

3. Ambos motores garantizan la atomicidad de cada sentencia. Explica la diferencia en lo que ocurre con la transacción cuando una sentencia falla en Oracle y en PostgreSQL.

4. Explica el COMMIT implícito del DDL en Oracle y sus tres consecuencias. ¿Por qué PostgreSQL puede revertir un `CREATE TABLE` con `ROLLBACK`? Menciona dos excepciones.

5. Explica el problema de la **cola de bloqueos** en PostgreSQL al ejecutar un `ALTER TABLE` y la defensa estándar. ¿Cómo se comporta Oracle en la misma situación?

6. ¿Por qué el coste real de un `ALTER TABLE` depende de si basta con actualizar metadatos o hay que reescribir? Pon dos ejemplos de cada tipo.

7. Compara cómo implementan `UPDATE` y `DELETE` PostgreSQL y Oracle: dónde vive la versión anterior, el coste de cada operación, la limpieza y el riesgo típico.

8. ¿Qué es una actualización **HOT** en PostgreSQL y qué condiciones requiere? ¿Qué papel tiene el `fillfactor`?

9. Explica por qué una transacción larga afecta a toda la base en PostgreSQL y qué errores puede provocar en Oracle. ¿Por qué se recomienda procesar el DML masivo por lotes, pero no confirmar fila a fila?

---

## Sección práctica

**Ejercicio 1. Comparar comportamientos.** Explica el resultado en cada motor:

a) Se ejecuta un `INSERT` pendiente, luego un `CREATE TABLE` y después un `ROLLBACK`.
b) Un script de migración de 10 pasos falla en el paso 5.
c) Se ejecuta `DROP TABLE` por error y la sesión sigue abierta.
d) Un `UPDATE` de 10.000 filas falla en la fila 9.000 dentro de una transacción con cambios previos; después se intenta otra sentencia.

**Ejercicio 2. `DELETE`, `TRUNCATE` o `DROP`.** Elige la sentencia adecuada para cada necesidad y justifica:

a) Vaciar por completo una tabla de staging de 80 millones de filas antes de cada carga nocturna.
b) Eliminar los pedidos cancelados de 2019, manteniendo el resto.
c) Retirar definitivamente una tabla obsoleta sin dependencias.
d) Vaciar una tabla referenciada por claves foráneas.

Explica además qué ocurre con el espacio y con los triggers de fila en a) y b) en cada motor.

**Ejercicio 3. Planificar cambios de esquema.** Para una tabla `pedido` de 400 millones de filas en producción 24×7, analiza el coste (metadatos o reescritura), el bloqueo y la precaución de cada cambio en ambos motores:

a) Añadir una columna nullable sin valor por defecto.
b) Añadir una columna con valor por defecto constante.
c) Añadir una columna con un valor por defecto volátil (PostgreSQL).
d) Eliminar una columna.
e) Crear un índice sin bloquear las escrituras.

**Ejercicio 4. Diagnóstico de incidentes.** Indica la causa probable según el material y la medida correctiva:

a) PostgreSQL: un `ALTER TABLE` que debía tardar milisegundos detiene toda la aplicación durante minutos, incluidas las consultas de solo lectura.
b) Oracle: un despliegue falla con `ORA-00054`.
c) Oracle: un reporte largo falla con `ORA-01555` mientras un proceso modifica la misma tabla.
d) PostgreSQL: varias tablas que nadie modifica crecen y acumulan tuplas muertas; existe una sesión con una transacción abierta desde hace dos días.
e) Tras un DDL en horas pico, Oracle muestra una ráfaga de *hard parses* y esperas en la shared pool.

**Ejercicio 5. Carga masiva y gobierno de cambios.** Una empresa debe actualizar 50 millones de filas y desplegar cambios de esquema mensuales.

a) Enumera los efectos en cadena del volumen de WAL o redo generado.
b) Describe un enfoque por lotes razonable y qué debe permitir si se interrumpe.
c) Explica los riesgos de recuperabilidad de una inserción *direct-path* con `NOLOGGING` en Oracle y de una tabla `UNLOGGED` en PostgreSQL.
d) Describe cómo se gestionan profesionalmente las migraciones de esquema y en qué consiste el patrón *expand and contract*.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Oracle incluye `SELECT` en el DML y considera `GRANT` como DDL. Lo importante es si modifica el diccionario o los datos, qué bloqueos toma y cómo se relaciona con las transacciones. |
| T2 | Las estructuras existen como filas del catálogo. PG: `pg_class`, `pg_attribute`, `pg_type`, `pg_constraint`, `pg_depend` más el archivo. Oracle: `OBJ$`, `TAB$`, `COL$`, `SEG$` mediante SQL recursivo más el segmento. |
| T3 | Oracle revierte solo la sentencia y la transacción continúa. PostgreSQL deja la transacción abortada hasta `ROLLBACK` o volver a un savepoint. |
| T4 | COMMIT antes y después: confirma el DML pendiente, no se puede revertir y deja estados intermedios. En PG el catálogo usa MVCC. Excepciones: `CREATE/DROP DATABASE`, `CREATE INDEX CONCURRENTLY`, `VACUUM`, `ALTER SYSTEM`, `CREATE TABLESPACE`. |
| T5 | El `ACCESS EXCLUSIVE` espera tras una transacción con `ACCESS SHARE` y bloquea a todas las que llegan después. Defensa: `lock_timeout` corto y reintento. Oracle falla de inmediato (`ORA-00054`) o espera según `DDL_LOCK_TIMEOUT`, y no bloquea las lecturas. |
| T6 | Metadatos: columna nullable, default constante (PG 11+, Oracle 11g/12c), ampliar `VARCHAR`. Reescritura: tipo incompatible, default volátil, `MOVE` o `SET TABLESPACE`, `DROP COLUMN` en Oracle. |
| T7 | PG: versión en la tabla, `UPDATE` = fila nueva (más índices), `DELETE` barato, limpieza con VACUUM, riesgo de bloat. Oracle: undo, solo columnas cambiadas, `DELETE` copia la fila completa, `UNDO_RETENTION`, riesgo de `ORA-01555` y crecimiento del undo. |
| T8 | La nueva versión queda en la misma página sin nuevas entradas de índice si no cambian columnas indexadas y hay espacio. El `fillfactor` deja hueco en las páginas. |
| T9 | PG: VACUUM no limpia lo que esa transacción podría ver, en toda la base. Oracle: el undo no se libera (`ORA-30036`, `ORA-01555`), y el `ROLLBACK` de algo enorme tarda. Lotes con reanudación; confirmar fila a fila multiplica el coste del `COMMIT`. |
| P1 | a) Oracle confirma ambos; PG deshace ambos. b) Oracle: pasos 1 a 4 aplicados; PG: nada si todo estaba en una transacción. c) Oracle: papelera o Flashback; PG: `ROLLBACK`. d) Ninguna fila cambia; Oracle continúa, PG aborta la transacción. |
| P2 | a) `TRUNCATE`. b) `DELETE`. c) `DROP` (`PURGE` en Oracle si es definitivo). d) `TRUNCATE` falla salvo `CASCADE`, con cautela. Espacio: `TRUNCATE` libera (reinicia la HWM); `DELETE` requiere VACUUM en PG y no baja la HWM en Oracle. Los triggers de fila solo se disparan con `DELETE`. |
| P3 | a) Metadatos en ambos. b) Metadatos (según versión). c) Reescritura en PG. d) PG: oculta la columna (metadatos); Oracle: `SET UNUSED` frente a `DROP COLUMN`, que recorre los bloques. e) `CREATE INDEX CONCURRENTLY` / `ONLINE` (EE). Precaución: `lock_timeout` y versión exacta. |
| P4 | a) Cola de bloqueos: `lock_timeout`. b) Transacción con filas pendientes: `DDL_LOCK_TIMEOUT` o ventana. c) Undo sobrescrito: retención o tamaño. d) Transacción larga: cerrarla y vigilar. e) Invalidación de cursores: hacer DDL fuera de horas pico. |
| P5 | a) Archivado, retraso de las réplicas, volumen de backups o PITR, checkpoints. b) Confirmar cada N filas, con punto de reanudación. c) `NOLOGGING`: los datos no son recuperables desde el redo y hace falta backup posterior. `UNLOGGED`: se vacía tras una caída y no se replica. d) Scripts versionados, mismo script en todos los entornos, reversión y compatibilidad hacia atrás. |

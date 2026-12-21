# Examen diario — Semana 11, Día 2: ACID

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 11, Día 2: *ACID*), `FUNDAMENTALS/S11D2_ACID.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de mecanismos y operación):**
  - Mecanismos que implementan cada propiedad en cada motor.
  - Atomicidad de sentencia y de transacción (transacción abortada frente a reversión de sentencia; `ON_ERROR_ROLLBACK`/`autosave`); atomicidad y DDL.
  - Consistencia: qué garantiza la base y qué no; restricciones inmediatas, diferibles, no validadas y deshabilitadas.
  - Regla de escritura anticipada.
  - Atomicidad sin undo (PostgreSQL) frente a con undo (Oracle); componentes de la durabilidad (WAL/redo, controlfiles, `pg_control`, checksums).
  - Cadena de confianza del almacenamiento y `pg_test_fsync`.
  - Recuperación tras una caída en cada motor (*roll forward* y *roll back*, `FAST_START_MTTR_TARGET`).
  - Páginas rotas y `full_page_writes`; fallos de `fsync` (*fsyncgate*).
  - Niveles de durabilidad (`synchronous_commit`, `COMMIT NOWAIT`, modos de protección de Data Guard); `synchronous_commit = off` frente a `fsync = off`.
  - Operaciones sin registro (`UNLOGGED`, `NOLOGGING`, `FORCE LOGGING`).
  - Durabilidad frente a recuperabilidad; pérdida en conmutaciones y RPO; sumas de verificación; ACID frente a BASE y CAP; qué rompe cada propiedad.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - MVCC y visibilidad → Semana 11, Día 3; niveles de aislamiento → Semana 11, Día 4; locks → Semana 11, Día 5.
  - Triggers → Semanas 7 y 8.
  - Parámetros del servidor → Semanas 15 y 19; redo, undo y control files (administración) → Semana 20.
  - Internals de WAL, checkpoints y recuperación → Semana 29; redo y undo internals → Semana 33.
  - Copias, PITR, RMAN y Flashback → Semanas 40 a 43.
  - Replicación síncrona, Patroni y Data Guard → Semanas 44 a 48; sistemas distribuidos → Semana 67.
  - No se pide configurar ni ejecutar nada.

---

## Sección teórica

1. Indica con qué mecanismos implementa cada motor la atomicidad, la consistencia, el aislamiento y la durabilidad.

2. Explica los dos niveles de atomicidad. ¿Qué ocurre en cada motor con la transacción cuando falla una sentencia? ¿Cómo simulan algunos clientes el comportamiento de Oracle en PostgreSQL y qué coste tiene?

3. Compara el comportamiento del DDL en las transacciones de cada motor y su consecuencia en las migraciones de esquema.

4. ¿Por qué se dice que la "C" de ACID es en parte responsabilidad de la aplicación? ¿Qué reglas garantiza la base de forma declarativa y cuáles no?

5. Explica la regla de escritura anticipada y por qué permite que el `COMMIT` solo necesite una escritura secuencial.

6. Compara cómo logran la atomicidad PostgreSQL (sin undo) y Oracle (con undo). ¿Por qué un `ROLLBACK` grande es casi instantáneo en uno y puede tardar mucho en el otro? ¿Qué precio paga cada uno?

7. Describe la recuperación tras una caída en cada motor. ¿Por qué Oracle puede abrir la base antes de terminar de revertir las transacciones?

8. Explica el problema de las páginas rotas y cómo lo resuelve `full_page_writes`. ¿Cuándo es seguro desactivarlo? ¿Cómo lo resuelve Oracle?

9. Explica la diferencia entre `synchronous_commit = off` y `fsync = off`. ¿Por qué uno solo pierde transacciones recientes y el otro puede corromper la base?

---

## Sección práctica

**Ejercicio 1. Atomicidad en la práctica.** Analiza en cada motor:

a) Una transacción con un `INSERT` correcto seguido de un `UPDATE` que viola una restricción, y luego un `COMMIT`.
b) Una migración de esquema de cinco pasos que falla en el tercero.
c) Intercambiar los valores únicos de dos filas en una transacción. ¿Qué tipo de restricción lo permite y en qué motores?
d) Añadir una clave foránea a una tabla grande con datos históricos dudosos sin bloquear largamente. ¿Qué variante usarías en cada motor?

**Ejercicio 2. Durabilidad y almacenamiento.** Analiza:

a) `pg_test_fsync` muestra latencias de sincronización de 0,05 ms en un disco mecánico de 7.200 rpm. ¿Qué sospechas?
b) Una controladora RAID tiene caché de escritura sin batería en modo *write-back*. ¿Qué riesgo implica y cómo se corrige?
c) Tras un error de E/S, el log de PostgreSQL muestra un `PANIC` por fallo de `fsync`. ¿Por qué PostgreSQL 12+ se detiene en lugar de reintentar?
d) ¿Qué aportan `data_checksums` y `amcheck` en PostgreSQL, y `DB_BLOCK_CHECKSUM` y `DB_LOST_WRITE_PROTECT` en Oracle? ¿Detectan o reparan?
e) ¿Por qué desactivar `full_page_writes` en ext4 sería un riesgo?

**Ejercicio 3. Elegir el nivel de durabilidad.** Indica la configuración adecuada y su riesgo:

a) Registro de clics de navegación con alto volumen, donde perder los últimos segundos es aceptable.
b) Pagos con RPO = 0 entre dos centros de datos cercanos.
c) Una aplicación que debe leer en la réplica sus propias escrituras inmediatamente.
d) Un entorno Oracle que no puede perder datos pero tampoco puede detenerse si cae la standby.
e) Un entorno de pruebas desechable donde se quiere máxima velocidad. ¿Qué es aceptable y qué nunca lo es en producción?

**Ejercicio 4. Operaciones sin registro.** Analiza:

a) Una tabla `UNLOGGED` de staging en PostgreSQL tras una caída del servidor y en una réplica física.
b) Una carga `INSERT /*+ APPEND */` sobre una tabla `NOLOGGING` en Oracle con una standby de Data Guard.
c) ¿Qué hace `ALTER DATABASE FORCE LOGGING` y cuándo es obligatorio?
d) ¿Cómo detectarías archivos de datos con operaciones no registradas posteriores a la última copia?

**Ejercicio 5. Conceptos de disponibilidad y consistencia.** Analiza:

a) Un usuario ejecuta por error un `DELETE` y lo confirma. ¿Protege ACID contra esto? ¿Qué mecanismos sí lo hacen?
b) Con réplicas asíncronas, el primario cae y se promociona una réplica. ¿Qué se pierde y qué controla cuánto?
c) Explica la diferencia entre la "C" de ACID y la "C" de CAP.
d) Clasifica según CAP: Maximum Protection, Maximum Availability y lecturas en réplicas asíncronas.
e) Enumera qué rompe cada propiedad ACID según el material.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | A: `pg_xact` y versiones invisibles / undo. C: restricciones y triggers. I: MVCC + locks (+SSI) / MVCC con undo y SCN + ITL. D: WAL / redo sincronizado, checkpoints. |
| T2 | Sentencia: todo o nada; transacción: en bloque. PG aborta la transacción hasta ROLLBACK; Oracle revierte la sentencia y continúa. Savepoint implícito por sentencia (`ON_ERROR_ROLLBACK`, `autosave`), con coste de subtransacciones. |
| T3 | PG: DDL transaccional (salvo excepciones), la migración se revierte entera. Oracle: COMMIT implícito, estado intermedio, scripts de reversión. |
| T4 | La base solo hace cumplir lo declarado (tipos, CHECK, PK, UNIQUE, FK, EXCLUDE en PG); las reglas entre filas o tablas dependen de triggers, aislamiento o aplicación. |
| T5 | Cambios en memoria → registro → COMMIT tras sincronizar el registro → páginas después, nunca antes que su registro → reproducción tras una caída. Basta una escritura secuencial en lugar de muchas aleatorias. |
| T6 | PG marca el XID como abortado: instantáneo, pero deja filas muertas (VACUUM, bloat). Oracle aplica el undo en orden inverso: proporcional al trabajo; el undo también sirve para lecturas consistentes y Flashback. |
| T7 | PG: `pg_control` → redo point → reproducir WAL → sin commit = abortada → checkpoint. Oracle: roll forward (incluido el undo) → abrir → rollback en segundo plano (fast-start parallel). El undo ya está reconstruido. |
| T8 | 8 KB escritos en unidades menores pueden quedar a medias; se guarda la imagen completa en la primera modificación tras el checkpoint. Solo seguro con escrituras atómicas de 8 KB (ZFS). Oracle detecta bloques fracturados y recupera desde copia o redo (block media recovery). |
| T9 | `synchronous_commit = off`: el WAL es coherente, solo se pierden commits recientes. `fsync = off`: el orden y la persistencia no están garantizados: corrupción. |
| P1 | a) PG: transacción abortada y el COMMIT hace rollback. Oracle: se revierte la sentencia y el COMMIT confirma el INSERT. b) PG revierte todo si va en una transacción; Oracle queda a medias. c) Diferible (`UNIQUE DEFERRABLE` en PG; en Oracle, cualquier restricción diferible). d) `NOT VALID` + `VALIDATE` / `ENABLE NOVALIDATE` y validar después. |
| P2 | a) Una cache confirma sin persistir. b) Pérdida o corrupción ante cortes: BBWC/FBWC o write-through. c) El kernel puede descartar páginas y un nuevo fsync daría éxito falso; se reproduce el WAL. d) Detectan corrupción, no reparan (la reparación viene de copia, standby o WAL). e) Sin escrituras atómicas de 8 KB: páginas rotas irrecuperables. |
| P3 | a) `SET LOCAL synchronous_commit = off` / `COMMIT NOWAIT`: pérdida acotada. b) Réplica síncrona `on` / `SYNC AFFIRM`, con coste de latencia. c) `remote_apply`. d) Maximum Availability (pérdida posible si degrada). e) `synchronous_commit = off` o `UNLOGGED` aceptables; `fsync = off` nunca en producción. |
| P4 | a) Se vacía tras la caída y no se replica. b) No se replica a la standby: bloques irrecuperables. c) Ignora NOLOGGING; obligatorio con Data Guard. d) `V$DATAFILE.UNRECOVERABLE_CHANGE#`/`TIME`. |
| P5 | a) No: el DELETE es duradero; PITR, Flashback, réplicas con retraso. b) Commits no recibidos por la réplica; RPO, `maximum_lag_on_failover`, `FastStartFailoverLagLimit`. c) Restricciones frente a linealizabilidad. d) Consistencia; disponibilidad; no linealizables. e) Según la tabla del material (autocommit, DDL, restricciones no validadas, aislamiento bajo, fsync/caches, NOLOGGING, réplicas asíncronas). |

# Examen diario — Semana 7, Día 4: Triggers (PostgreSQL)

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 7, Día 4: *Triggers*), `FUNDAMENTALS/S7D4_TRIGGERS.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo en la tabla comparativa final del material.
- **Temas incluidos (nivel de diseño, funcionamiento y operación):**
  - Función de trigger y `CREATE TRIGGER`; momentos, eventos, niveles, `WHEN`, `UPDATE OF`, argumentos.
  - Combinaciones de momento y nivel; variables `NEW`, `OLD`, `TG_*`; significado del valor de retorno.
  - Catálogo `pg_trigger` y estados de activación; tablas de transición.
  - Triggers internos de las claves foráneas; triggers de restricción diferibles; triggers de eventos, solo a nivel de identificación.
  - Orden de ejecución durante una sentencia (alfabético dentro de cada grupo); cola de eventos `AFTER` y su memoria.
  - Visibilidad de los datos desde la función; ausencia de "tabla mutante"; recursión y `pg_trigger_depth()`.
  - Comportamiento con `COPY`, `ON CONFLICT`, `MERGE`, `TRUNCATE`, cascadas y particiones; replicación lógica (`ENABLE REPLICA/ALWAYS`).
  - Coste; contadores desnormalizados y contención; auditoría; desactivación de triggers y riesgos; alternativas; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `RAISE EXCEPTION` y manejo de errores en detalle → Semana 7, Día 5.
  - Triggers en Oracle (`:NEW`, tabla mutante, compound triggers) → Semana 8, Día 5.
  - Locks y concurrencia en profundidad → Semana 11.
  - Auditoría con `pgaudit` y auditoría de base de datos → Semana 21, Día 5; Semana 26.
  - Replicación lógica → Semana 45.
  - Particionamiento → Semana 68; CDC y decodificación lógica → Semanas 45 y 67.
  - No se pide escribir triggers completos.

---

## Sección teórica

1. Explica por qué en PostgreSQL un trigger son dos objetos (función de trigger y `CREATE TRIGGER`). ¿Qué ventaja tiene frente al modelo de Oracle? ¿En qué lenguajes no puede escribirse una función de trigger?

2. Compara las combinaciones `BEFORE`/`AFTER`/`INSTEAD OF` con `FOR EACH ROW`/`FOR EACH STATEMENT`: usos típicos y restricciones (TRUNCATE, vistas).

3. Explica el significado del valor de retorno de la función de trigger según su tipo. ¿Qué ocurre si una función `BEFORE UPDATE` termina con `RETURN NULL`?

4. ¿Qué diferencia hay entre `UPDATE OF precio` y `WHEN (OLD.precio IS DISTINCT FROM NEW.precio)`? ¿Por qué es mejor filtrar con `WHEN` que dentro de la función?

5. Describe el orden de ejecución de triggers y restricciones durante un `UPDATE`. ¿Cómo se ordenan varios triggers del mismo grupo? ¿Qué implica que un trigger `BEFORE` modifique `NEW` antes de las comprobaciones `CHECK` y `NOT NULL`?

6. Explica la cola de eventos `AFTER`. ¿Qué riesgo tiene en sentencias masivas y cómo la evitan `WHEN` y las tablas de transición?

7. Explica qué ve una consulta dentro de la función de trigger según el tipo de trigger. ¿Por qué las validaciones que consultan la tabla modificada deben hacerse en triggers `AFTER`? ¿Existe en PostgreSQL el error de "tabla mutante"?

8. Explica qué son los triggers internos y por qué `DISABLE TRIGGER ALL` es peligroso. ¿Qué ocurre al reactivar los triggers internos tras cargar datos?

9. Explica el problema de mantener con triggers un contador o un total desnormalizado. ¿Qué alternativas propone el material?

---

## Sección práctica

**Ejercicio 1. Elegir el tipo de trigger o la alternativa.** Para cada necesidad, indica si usarías un trigger (momento y nivel) o una alternativa preferible:

a) Asignar la fecha de creación de cada fila.
b) Actualizar `fecha_modificacion` en cada `UPDATE`.
c) Calcular `total_con_iva` a partir de `total` de la misma fila.
d) Registrar el historial de cambios de precio, solo cuando el precio cambia realmente.
e) Auditar un `UPDATE` masivo de 10 millones de filas con el menor coste posible.
f) Verificar que el total de la cabecera de factura coincide con la suma de sus líneas al final de la transacción.
g) Permitir `INSERT` sobre una vista con join.
h) Mantener el número de pedidos por cliente en tiempo real.

**Ejercicio 2. Analizar comportamientos.** Explica qué ocurre:

a) Una tabla tiene `trg_a_auditar` y `trg_b_normalizar`, ambos `BEFORE UPDATE FOR EACH ROW`. ¿En qué orden se ejecutan? ¿Qué problema podría haber?
b) Un `TRUNCATE` sobre una tabla auditada solo con triggers `DELETE`.
c) `INSERT ... ON CONFLICT DO UPDATE` sobre una tabla con triggers de `INSERT` y de `UPDATE`.
d) Un trigger `AFTER UPDATE` sobre `cuenta` que actualiza la misma tabla `cuenta` sin condición de parada.
e) Un `DELETE` en `cliente` con `ON DELETE CASCADE` hacia `pedido`, que tiene triggers `DELETE`.
f) Un `UPDATE` que cambia la clave de partición y mueve la fila a otra partición.

**Ejercicio 3. Diagnóstico operativo.** Indica la causa probable según el material y la acción:

a) Tras desplegar un trigger, los `UPDATE` de la aplicación "no hacen nada" y no dan error.
b) Un `UPDATE` de 50 millones de filas sobre una tabla con una clave foránea consume memoria creciente del proceso servidor.
c) Las inserciones de pedidos se serializan; el trigger actualiza una única fila de "total de ventas del día".
d) Las escrituras se volvieron lentas sin causa aparente; una tabla tiene triggers que actualizan otras tablas, cuyos triggers actualizan otras más.
e) En el suscriptor de una replicación lógica, la tabla de auditoría no recibe registros.
f) Para acelerar una carga, un DBA ejecutó `ALTER TABLE ... DISABLE TRIGGER ALL` durante el horario laboral.

**Ejercicio 4. Diseñar una auditoría.** Se requiere auditar los cambios de las tablas de clientes, pedidos y pagos.

a) Describe un diseño reutilizable (tabla genérica, `TG_TABLE_NAME`, `TG_OP`, `jsonb`).
b) ¿Cómo registrarías el usuario de la base de datos y el usuario de la aplicación? ¿Y el momento: `now()` o `clock_timestamp()`?
c) ¿Cuándo convendría un trigger por sentencia con tablas de transición en lugar de uno por fila?
d) Enumera las limitaciones de la auditoría basada en triggers según el material.

**Ejercicio 5. Comparación y desactivación.** Analiza:

a) Compara cómo procesan las filas por conjuntos PostgreSQL (tablas de transición) y Oracle (compound triggers).
b) ¿Cómo se controla el orden entre triggers en cada motor?
c) Compara `DISABLE TRIGGER nombre`, `DISABLE TRIGGER USER`, `DISABLE TRIGGER ALL` y `session_replication_role = replica`: alcance y privilegios.
d) ¿Por qué `ALTER TABLE ... DISABLE TRIGGER` afecta a todas las sesiones y qué bloqueo toma?
e) ¿Qué estado debe tener un trigger para ejecutarse también en el suscriptor de la replicación lógica?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Función (`RETURNS trigger`) más asociación a tabla y eventos; la función se reutiliza en varias tablas. En Oracle el cuerpo va dentro del trigger. No se pueden escribir en lenguaje SQL. |
| T2 | BEFORE fila: modificar o descartar la fila. AFTER fila: auditoría, validaciones sobre el resultado. AFTER sentencia: masivo con tablas de transición. INSTEAD OF: solo vistas y por fila. TRUNCATE: solo por sentencia. Vistas: BEFORE/AFTER solo por sentencia. |
| T3 | BEFORE: devolver la fila continúa la operación con ella; NULL la omite. INSTEAD OF: indica si la fila se procesó. AFTER y por sentencia: se ignora. `RETURN NULL` en BEFORE UPDATE: 0 filas afectadas sin error. |
| T4 | `UPDATE OF` = la columna se menciona en el `SET`; `WHEN` = el valor cambia realmente. `WHEN` se evalúa sin llamar a la función y evita encolar. |
| T5 | BEFORE sentencia → por fila: BEFORE fila, NOT NULL/CHECK, escritura e índices, encolar AFTER → AFTER fila (incluidas FK) → AFTER sentencia → diferidos al COMMIT. Dentro del grupo, orden alfabético. BEFORE puede completar valores o introducir valores inválidos. |
| T6 | Un evento por fila en la memoria del proceso hasta el final de la sentencia; las sentencias masivas agotan memoria y un fallo al final revierte todo. `WHEN` evita encolar; las tablas de transición usan tuplestore y una sola llamada. |
| T7 | BEFORE sentencia: nada. BEFORE fila: las filas anteriores, no la actual (depende del orden). AFTER: todos los cambios. Por eso las validaciones van en AFTER. No hay tabla mutante: la responsabilidad recae en el diseñador. |
| T8 | Triggers del sistema para FK y restricciones diferibles. `ALL` desactiva la integridad referencial (requiere superusuario). Al reactivar no se comprueban las filas cargadas. |
| T9 | Serializa las transacciones sobre la fila resumen (global: pierde toda la concurrencia) y genera bloat. Alternativas: calcular bajo demanda con índices, vistas materializadas, tablas de deltas. |
| P1 | a) `DEFAULT now()`. b) BEFORE UPDATE por fila. c) Columna generada. d) AFTER UPDATE OF precio con `WHEN IS DISTINCT FROM`. e) AFTER por sentencia con tablas de transición. f) Constraint trigger `DEFERRABLE INITIALLY DEFERRED`. g) INSTEAD OF. h) Evitarlo: deltas o cálculo bajo demanda. |
| P2 | a) Orden alfabético: `trg_a` antes de `trg_b`, así que audita antes de normalizar; usar prefijos de orden. b) No se registra: añadir trigger TRUNCATE o restringir el privilegio. c) BEFORE INSERT y, si hay conflicto, BEFORE/AFTER UPDATE; triggers por sentencia de INSERT y UPDATE. d) Recursión hasta `stack depth limit`: usar `pg_trigger_depth()` o una condición. e) Se disparan los triggers DELETE de `pedido`. f) BEFORE UPDATE en el origen, luego DELETE en el origen e INSERT en el destino. |
| P3 | a) BEFORE devuelve NULL: `RETURN NEW`. b) Cola de eventos AFTER de la FK: lotes. c) Contención sobre la fila resumen: deltas. d) Cadena de triggers: simplificar. e) Estado `O` no se dispara con cambios replicados: `ENABLE ALWAYS` o `REPLICA`. f) Afecta a todas las sesiones y desactiva las FK: planificar, acotar y verificar. |
| P4 | a) Trigger genérico con `to_jsonb(OLD/NEW)`, `TG_TABLE_NAME` y `TG_OP`. b) `session_user` y `current_setting('app.usuario', true)`; `now()` = inicio de la transacción, `clock_timestamp()` = momento exacto. c) Cambios masivos. d) No registra lecturas, puede desactivarse, TRUNCATE aparte, no actúa en el suscriptor por defecto. |
| P5 | a) Tablas de transición frente a compound triggers. b) Alfabético frente a `FOLLOWS`/`PRECEDES`. c) Uno; los de usuario (propietario); todos, incluidos los internos (superusuario); en la sesión, los de estado O (superusuario). d) Cambia la definición de la tabla, toma `SHARE ROW EXCLUSIVE`. e) `ENABLE ALWAYS` (o `REPLICA`). |

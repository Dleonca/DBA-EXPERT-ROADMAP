# Actividad práctica — Semana 11, Día 5: Locks y deadlocks

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S11D5_LOCKS_DEADLOCKS.md`).

1. **Qué bloqueo toma cada operación.** Para cada operación en PostgreSQL, indica el modo de bloqueo de tabla que toma y con qué operaciones concurrentes entra en conflicto; para las de Oracle, indica qué *enqueue* (TX o TM) interviene:
   - a) `SELECT` sobre `factura`.
   - b) `UPDATE` de una fila de `factura`.
   - c) `SELECT ... FOR UPDATE` sobre una fila.
   - d) `CREATE INDEX` sin `CONCURRENTLY`.
   - e) `ALTER TABLE factura ADD COLUMN ...`.
   - f) En Oracle, borrar una fila de `cliente` cuando `factura.cliente_id` no tiene índice.

   Para f), explica por qué una clave foránea sin índice provoca bloqueos de tabla en el hijo y cómo lo detectarías.

2. **¿Quién bloquea a quién?** A las 11:00 la aplicación de facturación se congela. Describe cómo construirías el árbol de bloqueos en cada motor (qué vistas o funciones usarías), cómo identificarías la sesión raíz y qué información reunirías antes de actuar (qué hace, cuánto lleva, si está inactiva en transacción). Decide cuándo cancelarías la sentencia y cuándo terminarías la sesión, y qué consecuencia tiene cada opción para la transacción.

3. **Anatomía de un deadlock.** Dos procesos de traslado de stock actualizan las mismas dos bodegas en orden inverso. Dibuja la secuencia que produce el *deadlock*, explica cómo lo detecta y resuelve cada motor (qué sesión recibe el error y qué se revierte: la sentencia o la transacción) y dónde quedaría registrado. Propón tres medidas de prevención del material, como el orden consistente de bloqueo.

4. **Bloqueos en la operación diaria.** Analiza y propone acción:
   - a) Una fila de "contador global de facturas" se actualiza en cada transacción y se convierte en el principal punto de espera: explica el problema de las filas calientes y propone una alternativa.
   - b) Un cambio de esquema en producción forma una cola de espera que bloquea las lecturas: describe cómo lo harías con un tiempo máximo de espera y reintentos.
   - c) Un proceso nocturno no debe ejecutarse dos veces a la vez: explica cómo usarías un bloqueo de asesoramiento en PostgreSQL o un bloqueo de usuario en Oracle.
   - d) Indica qué parámetros de tiempo máximo de espera fijarías en cada motor y a qué nivel (sesión, usuario o sentencia).

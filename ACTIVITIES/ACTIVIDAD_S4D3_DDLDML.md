# Actividad práctica — Semana 4, Día 3: DDL y DML

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S4D3_DDL_DML.md`).

1. **Predecir el resultado en cada motor.** Para cada secuencia, indica qué queda guardado al final en PostgreSQL y en Oracle Database, y explica por qué.
   - a) `INSERT` de un cliente → `CREATE TABLE auditoria (...)` → `ROLLBACK`.
   - b) Script de despliegue de 6 sentencias DDL dentro de un bloque de transacción que falla en la sentencia 4.
   - c) `TRUNCATE TABLE logs` ejecutado por error dentro de una transacción abierta, seguido de `ROLLBACK`.
   - d) `DROP TABLE tarifas` ejecutado por error y confirmado; han pasado 10 minutos.

2. **Elegir la sentencia correcta.** Para cada necesidad, decide si usarías `DELETE`, `TRUNCATE`, `DROP` o `MERGE`, y justifica en dos líneas considerando velocidad, reversibilidad, disparo de triggers, liberación de espacio y claves foráneas.
   - a) Vaciar cada noche una tabla de staging de 30 millones de filas que nadie referencia.
   - b) Eliminar solo los pedidos cancelados de hace más de 5 años, cuyas filas tienen triggers de auditoría que deben ejecutarse.
   - c) Cargar un archivo diario de precios que trae productos nuevos y cambios de precio de productos existentes.
   - d) Retirar definitivamente una tabla de un módulo que se dio de baja.

3. **La cola de bloqueos.** En un PostgreSQL en producción, un desarrollador ejecuta `ALTER TABLE pedido ADD COLUMN canal text;` a mediodía y la aplicación se detiene durante varios minutos, aunque la sentencia en sí tarda milisegundos. Describe, paso a paso y con las sesiones involucradas, qué ocurrió según el material. Después escribe el procedimiento que habría seguido un DBA para hacer ese mismo cambio de forma segura, indicando qué parámetro fijaría y qué haría si la sentencia falla.

4. **Cambios de esquema y DML masivo.** Hay que añadir una columna `estado` con valor por defecto `'ACTIVO'` a una tabla de 80 millones de filas y, después, actualizar el estado de 20 millones de esas filas. Analiza: (a) si añadir la columna implicará solo cambios de metadatos o una reescritura de la tabla, según lo que describe el material; (b) qué efectos tendría hacer la actualización en una sola transacción (volumen de WAL/redo, undo, duración, bloqueos de fila, réplicas) y cómo cambia el impacto según la forma en que cada motor implementa el `UPDATE`; y (c) cómo dividirías la actualización por lotes y qué controlarías entre lote y lote.

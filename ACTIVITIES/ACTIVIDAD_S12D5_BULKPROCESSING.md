# Actividad práctica — Semana 12, Día 5: Bulk processing

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S12D5_BULK_PROCESSING.md`).

1. **Elegir la técnica.** Para cada operación masiva, elige la técnica del espectro del material y justifícala considerando velocidad, impacto en el sistema y recuperabilidad:
   - a) Cargar cada noche un archivo CSV de 30 millones de filas en una tabla de staging de PostgreSQL.
   - b) Cargar 200 millones de filas en una tabla de hechos de Oracle durante una ventana de mantenimiento.
   - c) Actualizar el precio de 15 millones de productos en una tabla en uso en PostgreSQL.
   - d) Eliminar los datos de hace más de 7 años de una tabla de 3 000 millones de filas particionada por mes.
   - e) Insertar desde una aplicación Java 500 000 movimientos que llegan durante el día.

2. **Carga con errores.** La carga del punto 1-b trae filas inválidas (claves foráneas inexistentes, valores fuera de rango). Compara en Oracle `FORALL ... SAVE EXCEPTIONS` frente al registro de errores DML (`LOG ERRORS`) en cuanto a qué errores capturan, dónde quedan registrados y su rendimiento. Explica qué impide usar el registro de errores con la ruta directa y qué opción ofrece `COPY` en PostgreSQL para tratar filas erróneas según la versión.

3. **Crear y sustituir.** Para la actualización del punto 1-c, compara dos estrategias: (a) `UPDATE` por lotes recorriendo rangos de clave; (b) crear una tabla nueva con los datos transformados y sustituir la original. Analiza para cada una el volumen de log generado, la hinchazón, los bloqueos, el tiempo durante el que la tabla no está disponible y qué pasa con índices, restricciones, privilegios y dependencias. Explica por qué los índices se crean después de la carga y no antes.

4. **Controlar el impacto y medir.** Una carga masiva en el primario provoca que la réplica se retrase 40 minutos y que el disco del log se llene. Explica los efectos de una operación masiva en el sistema que describe el material (log, réplicas, autovacuum o estadísticas, undo, caché) y propone medidas para controlarlos (tamaño del lote, pausas, ruta directa sin registro con copia posterior, horario). Describe cómo medirías el volumen de log de transacciones generado por la operación en cada motor antes y después del cambio.

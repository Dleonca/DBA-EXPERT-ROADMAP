# Actividad práctica — Semana 20, Día 5: Undo

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S20D5_UNDO.md`).

1. **Qué se guarda en el *undo*.** Para cada operación, explica qué información se guarda en el *undo* y compara el volumen relativo que genera cada una:
   - a) `INSERT` de una fila.
   - b) `UPDATE` de una columna.
   - c) `DELETE` de una fila con muchas columnas.
   - d) `INSERT` de ruta directa.
   - e) Operaciones sobre tablas temporales con *undo* temporal activado.

   Explica por qué un `DELETE` masivo genera más *undo* que un `INSERT` masivo del mismo número de filas.

2. **Dimensionar el *undo*.** Una base genera en el pico 2 000 bloques de *undo* por segundo con bloques de 8 kB, y el informe más largo dura 2 horas. Aplica la fórmula de dimensionamiento del material para calcular el tamaño necesario del tablespace de *undo* para cubrir esa retención. Explica qué aporta el Undo Advisor, qué historial consultarías para validar el cálculo y qué diferencia hay entre `UNDO_RETENTION` como objetivo y la retención garantizada.

3. **`ORA-01555` desde el punto de vista del DBA.** Un informe falla con `ORA-01555`. Explica qué estados de las extensiones de *undo* (activas, no caducadas, caducadas) intervienen y por qué se reutilizó el *undo* que el informe necesitaba. Describe qué consultarías para confirmar la causa y qué opciones tienes para evitarlo (tamaño, retención, crecimiento automático, retención garantizada) con el riesgo de cada una para las transacciones de escritura.

4. **Operación del *undo*.** Analiza y propone acción:
   - a) Una transacción grande se cancela tras una caída de la instancia: explica cómo seguirías el progreso de la reversión y por qué la base puede abrirse antes de que termine.
   - b) Hay que identificar qué transacciones activas consumen más *undo*.
   - c) Hay que sustituir el tablespace de *undo* por uno nuevo: describe los pasos y por qué el antiguo no se puede eliminar de inmediato.
   - d) Explica qué cambia en una CDB con *undo* local y en RAC.
   - e) Compara el *undo* de Oracle con el modelo de PostgreSQL (versiones en la propia tabla y `VACUUM`).

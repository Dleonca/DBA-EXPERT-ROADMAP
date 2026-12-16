# Actividad práctica — Semana 12, Día 2: Cursores

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S12D2_CURSORES.md`).

1. **Elegir el tipo de cursor.** Para cada necesidad, decide qué tipo de cursor o técnica usarías (cursor implícito, explícito, variable de cursor / `REF CURSOR`, cursor SQL con `FETCH`, cursor retenido `WITH HOLD`, desplazable o paginación por clave) y en qué motor, justificando la elección:
   - a) Exportar 50 millones de filas a un archivo desde `psql` sin cargar todo en memoria.
   - b) Devolver a una aplicación Java el resultado de un procedimiento cuya consulta se decide en tiempo de ejecución.
   - c) Mostrar una lista paginada de 10 000 páginas en una aplicación web con miles de usuarios.
   - d) Recorrer filas y actualizar cada una con una lógica que no puede expresarse en una sola sentencia.

   Para la c), explica por qué un cursor abierto por usuario es mala idea y qué ventaja tiene la paginación por clave frente a `OFFSET`.

2. **El resultado se fija al abrir.** Explica qué ve un cursor abierto a las 10:00 que se recorre hasta las 10:30 si otras sesiones modifican las filas mientras tanto, en cada motor. Relaciona la respuesta con la instantánea y explica: (a) qué riesgo tiene confirmar mientras se recorre un cursor (*fetch across commit*) en Oracle, en relación con `ORA-01555`; (b) qué cuesta un cursor `WITH HOLD` en PostgreSQL al confirmar la transacción.

3. **Cursores compartidos y fugas.** Una aplicación Java en Oracle empieza a fallar con `ORA-01000` (número máximo de cursores abiertos excedido) tras varias horas en marcha. Explica la diferencia entre cursores compartidos (en la shared pool) y privados (de la sesión), qué indica este error sobre el código de la aplicación y cómo lo diagnosticarías desde las vistas del diccionario. Explica también qué aporta la caché de cursores de sesión y cómo evaluarías si está bien dimensionada.

4. **Obtención por lotes y planes.** Analiza y propone acción:
   - a) Una aplicación JDBC contra PostgreSQL agota la memoria al leer una consulta de 10 millones de filas: explica qué condiciones requiere el controlador para leer por partes.
   - b) Un proceso en Oracle tarda mucho en recibir 1 millón de filas con el tamaño de lote por defecto: explica el efecto del tamaño de lote en los viajes de ida y vuelta.
   - c) En PostgreSQL, explica por qué el plan de una consulta abierta como cursor puede ser distinto del de la misma consulta ejecutada normalmente y qué parámetro lo controla.

# Actividad práctica — Semana 39, Día 5: Bottlenecks

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S39D5_BOTTLENECKS.md`).

## 1. Métodos de análisis

Explica cuándo usarías cada método y qué pregunta responde: análisis basado en tiempo, método USE, método RED, enfoque descendente y comparación con la línea base. Aplica el método USE a tres recursos de un servidor de base de datos (CPU, almacenamiento, pool de conexiones) indicando qué medirías para utilización, saturación y errores.

## 2. Síntoma o causa

Para cada observación, decide si es síntoma o causa y cuál es la causa probable:

a) Esperas `latch: cache buffers chains` en Oracle con una consulta que hace millones de lecturas lógicas.
b) Muchas sesiones en `enq: TX - row lock contention` detrás de una sesión inactiva con una transacción abierta.
c) CPU al 100 % por una regresión de plan.
d) Picos de E/S cada 15 minutos.
e) Cientos de sesiones activas y contención de LWLocks tras ampliar el pool de la aplicación.

## 3. Patrones de la aplicación

Relaciona cada patrón con su indicio en la base de datos y la corrección: N+1 consultas, aplicación *chatty*, procesamiento fila a fila, `COMMIT` por fila, transacciones largas y pools mal dimensionados. Explica cómo demostrarías con datos que el cuello de botella está fuera de la base de datos.

## 4. Escenario: "la aplicación va lenta desde las 10:00"

Describe tu proceso de diagnóstico completo para este escenario en Oracle: qué instrumentación usarías (y cuál requiere licencia), qué clases de espera mirarías primero, cómo identificarías la cadena de bloqueo si existe, cómo compararías con la línea base y qué anti-patrones de diagnóstico evitarías. Indica qué usarías en su lugar en PostgreSQL.

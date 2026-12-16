# Actividad práctica — Semana 33, Día 1: Undo internals

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S33D1_UNDO_INTERNALS.md`).

## 1. Un `UPDATE` en estructuras

Una transacción actualiza dos filas situadas en bloques distintos de la tabla `CUENTAS`. Describe, en orden, qué estructuras se crean o modifican: *slot* en la tabla de transacciones del segmento de *undo*, XID, registros de *undo* y UBA, entradas de la ITL de cada bloque y byte de bloqueo de cada fila. Explica qué cambia en esas estructuras al confirmar y qué parte queda pendiente (limpieza diferida).

## 2. Confirmación y reversión

a) Explica por qué la confirmación es rápida en Oracle y qué trabajo se deja para después.
b) Explica por qué la reversión de una transacción que modificó 40 millones de filas tarda tanto como el trabajo original, y qué vista usarías para seguir su progreso.
c) Compara ambos comportamientos con PostgreSQL.

## 3. Esperas relacionadas con el *undo* y la ITL

Para cada espera, explica la causa y la acción:

a) `enq: TX - allocate ITL entry` en una tabla de saldos muy concurrida con `INITRANS` por defecto y bloques llenos.
b) `enq: US - contention` durante un pico de nuevas transacciones.
c) `buffer busy waits` sobre bloques de *undo*.
d) Una consulta de solo lectura genera *redo* justo después de una carga masiva.

Para el caso a), explica por qué cambiar `INITRANS` no basta para los bloques existentes.

## 4. Inspección

Diseña cómo investigarías en un entorno de pruebas qué transacción tiene bloqueada una fila concreta: cómo localizarías el bloque de la fila, cómo volcarías el bloque para ver su ITL, cómo relacionarías el XID con `V$TRANSACTION` y qué información obtendrías de la cabecera del segmento de *undo*. Indica por qué no harías esos volcados en producción.

# Actividad práctica — Semana 31, Día 4: Redo buffer

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S31D4_REDO_BUFFER.md`).

## 1. Camino de una entrada de *redo*

Describe el camino de una entrada de *redo* en una hebra pública (reserva de espacio, copia, *latches* implicados) y explica qué cambia con las hebras privadas e IMU. Indica por qué, gracias a ello, muchas transacciones pequeñas no compiten tanto por el *redo buffer* como parece.

## 2. Diagnosticar `log file sync`

Para cada combinación, explica dónde está el problema y qué harías:

a) `log file sync` de 25 ms y `log file parallel write` de 20 ms.
b) `log file sync` de 25 ms y `log file parallel write` de 1 ms.
c) `log buffer space` frecuente con `log file parallel write` alto.
d) `log buffer space` frecuente con `log file parallel write` bajo.
e) `latch: redo allocation` alto en un proceso que inserta filas una a una.

Indica qué revisarías en la traza de LGWR en relación con la sincronización adaptativa.

## 3. Muchas transacciones pequeñas

Un proceso de carga confirma después de cada fila (3 millones de filas). Explica dónde se va el tiempo (sincronizaciones, desperdicio de *redo*, CPU de LGWR) y qué cambiarías. Evalúa también la propuesta de poner `COMMIT_WAIT = NOWAIT` a nivel global para acelerarlo.

## 4. Dimensionamiento y comparación

a) Un DBA quiere multiplicar `LOG_BUFFER` por diez porque "hay esperas de *redo*". Indica qué comprobarías antes y en qué caso tendría sentido.
b) Propón tres medidas para reducir el *redo* generado por transacción, según el material.
c) Compara el *redo buffer* de Oracle con `wal_buffers` de PostgreSQL en: concurrencia de inserción, escritor, sincronización de la confirmación y espera por búfer lleno.

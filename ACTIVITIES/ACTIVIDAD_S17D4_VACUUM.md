# Actividad práctica — Semana 17, Día 4: Vacuum

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S17D4_VACUUM.md`).

1. **`VACUUM` frente a `VACUUM FULL`.** Para cada situación, decide si ejecutarías `VACUUM`, `VACUUM` con alguna opción concreta, `VACUUM FULL` u otra alternativa, y justifica según bloqueos, espacio liberado e impacto:
   - a) Tras borrar el 30 % de las filas de una tabla en uso que seguirá recibiendo inserciones.
   - b) Tras una carga inicial de 200 millones de filas que no se modificarán.
   - c) Una tabla de 400 GB con un 70 % de hinchazón en un sistema que no puede detenerse.
   - d) Una tabla cuyas estadísticas del optimizador son antiguas.
   - e) Una emergencia por riesgo de reinicio circular de XID en la que hay que congelar lo antes posible.

2. **Fases y salida de `VACUUM VERBOSE`.** Describe las fases de `VACUUM` (recorrido del *heap*, limpieza de índices, limpieza del *heap*, truncado) y qué actualiza al terminar (mapa de visibilidad, mapa de espacio libre, estadísticas, edad de congelamiento). Explica qué buscarías en la salida de `VACUUM VERBOSE` para saber si pudo eliminar las filas muertas o si algo las retuvo, y cómo seguirías el progreso de un `VACUUM` largo.

3. **Qué impide que `VACUUM` haga su trabajo.** `VACUUM` se ejecuta sin errores, pero las filas muertas no disminuyen. Enumera las causas del material que retienen el horizonte (transacciones largas, sesiones inactivas en transacción, ranuras de replicación, réplicas con retroalimentación, transacciones preparadas) y describe cómo encontrarías cuál es. Explica también qué bloqueos toma `VACUUM`, con qué operaciones entra en conflicto y por qué el truncado final puede bloquear brevemente la tabla.

4. **Riesgo de reinicio circular y control de coste.** El monitoreo avisa de que la edad de congelamiento de varias tablas se acerca a los umbrales de protección. Describe el plan de respuesta del material: cómo identificar las tablas con mayor edad, cómo congelar primero lo más urgente con `vacuumdb` en paralelo, cuándo omitir la limpieza de índices y qué parámetros de control de coste ajustarías para acelerar el proceso. Explica qué ocurre si no se actúa a tiempo y qué monitoreo permanente pondrías para que no se repita.

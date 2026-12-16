# Actividad práctica — Semana 11, Día 3: MVCC

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S11D3_MVCC.md`).

1. **Una actualización en dos motores.** Una fila de la tabla `cuenta` se actualiza tres veces en tres transacciones confirmadas. Dibuja cómo queda almacenada en cada motor: en PostgreSQL, las versiones de la tupla en la página con sus marcas de transacción de creación y eliminación; en Oracle, la fila en el bloque y la cadena de registros de undo. Después explica qué ve una consulta que empezó antes de la segunda actualización en cada motor y de dónde obtiene la versión que lee.

2. **Qué retiene la limpieza.** En un PostgreSQL de producción la tabla `pedido` crece sin parar aunque el número de filas vivas es estable, y autovacuum se ejecuta pero no libera nada. Enumera, según el material, las causas que pueden retener el horizonte de limpieza (transacción larga, sesión inactiva en transacción, ranura de replicación, réplica con `hot_standby_feedback`, transacción preparada) y describe cómo identificarías cuál es. Explica qué son las actualizaciones HOT, por qué reducen el trabajo de limpieza y de índices, y qué condición deben cumplir.

3. **El equivalente en Oracle.** Un informe de 3 horas en Oracle falla con `ORA-01555` (instantánea demasiado antigua). Explica qué ocurrió con el undo, qué relación tienen la retención del undo y el tamaño del tablespace de undo, y qué medidas tomarías para que no vuelva a ocurrir. Compara este problema con el de la pregunta 2: qué tienen en común las transacciones largas en ambos motores y cómo se manifiesta el daño en cada uno.

4. **Riesgos y decisiones de diseño.** Analiza cada caso y decide:
   - a) La edad del XID más antiguo de una base PostgreSQL se acerca al límite: explica el riesgo del reinicio circular, qué hace el congelamiento y qué harías.
   - b) Un desarrollador diseña una tabla de contadores que se actualiza miles de veces por segundo sobre las mismas filas. Explica por qué este patrón es más costoso en PostgreSQL que en Oracle y qué alternativa del material propondrías.
   - c) Una consulta en una réplica de PostgreSQL se cancela por un conflicto con la recuperación. Explica la causa y las opciones para evitarlo con sus costos.
   - d) Un usuario borró por error filas hace 20 minutos en Oracle: explica cómo Flashback Query aprovecha MVCC para consultarlas y de qué depende que siga siendo posible.

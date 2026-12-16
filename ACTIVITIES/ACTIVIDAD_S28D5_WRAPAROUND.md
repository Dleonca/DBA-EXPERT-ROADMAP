# Actividad práctica — Semana 28, Día 5: Wraparound

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S28D5_WRAPAROUND.md`).

## 1. El mecanismo

Explica con tus palabras por qué un XID de 32 bits con aritmética circular obliga a congelar las tuplas, qué representan `relfrozenxid` y `datfrozenxid`, y qué hace el servidor a medida que la edad se acerca a los límites (avisos, vacíos forzados, rechazo de escrituras). Explica también por qué el MultiXact es un segundo recurso que puede agotarse de dos formas.

## 2. ¿Por qué no avanza?

La edad de XID de la base `erp` crece de forma continua aunque autovacuum está activo. Enumera las causas reales del material que pueden impedir el avance del congelamiento y, para cada una, indica la consulta o vista con la que la detectarías. Incluye al menos una causa relacionada con tablas temporales.

## 3. Emergencia

El servidor empieza a rechazar escrituras por la edad de XID. Ordena el procedimiento de emergencia y justifica cada decisión:

- ¿Qué eliminarías primero y con qué precauciones (sesiones, transacciones preparadas, *slots*)?
- ¿Qué tablas vaciarías y cómo las encontrarías (incluidas TOAST)?
- ¿Por qué no usarías `VACUUM FULL` ni, salvo necesidad, el modo de usuario único?
- ¿Cómo estimarías el tiempo de recuperación?

## 4. Prevención

Diseña el plan de prevención de una plataforma con tablas de miles de millones de filas: umbrales de alerta y proyección temporal, horizonte, capacidad de autovacuum, congelamiento escalonado, congelamiento tras cargas, particionado, reducción del consumo de XID y alertas sobre errores de vacío. Explica después qué ha cambiado en las versiones recientes y qué **no** ha cambiado, y por qué Oracle no tiene un problema equivalente.

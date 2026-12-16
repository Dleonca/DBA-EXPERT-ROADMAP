# Actividad práctica — Semana 4, Día 4: Restricciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S4D4_RESTRICCIONES.md`).

1. **Diseño con convención de nombres.** Para un sistema de reservas de salas de reuniones, define la tabla `reserva` (identificador, sala, empleado, inicio, fin, número de asistentes, estado) con todas las restricciones necesarias, todas con nombre explícito según una convención que tú definas (prefijo por tipo, tabla y columnas). Explica tu convención y por qué es mejor que dejar que el motor genere los nombres cuando, por ejemplo, haya que diagnosticar un error de restricción o eliminarla en una migración.

2. **Reglas que van más allá de lo básico.** Para cada regla de las salas de reuniones, decide qué mecanismo usarías en PostgreSQL y en Oracle Database (restricción de exclusión, índice único parcial o basado en función, restricción temporal, restricción diferible, trigger u otro) y explica por qué. Indica si la solución aparece o no como restricción en el catálogo y si es segura bajo concurrencia.
   - a) Una sala no puede tener dos reservas que se solapen en el tiempo.
   - b) Cada empleado puede tener como máximo una sala marcada como "favorita".
   - c) Hay que intercambiar el orden de prioridad (1 y 2) de dos salas sin violar la unicidad de la columna `prioridad` a mitad de la operación.
   - d) Las tarifas de cada sala tienen periodos de vigencia que no pueden solaparse para una misma sala.

3. **Añadir restricciones a una tabla viva.** La tabla `reserva` ya tiene 15 millones de filas y no tiene la clave foránea hacia `empleado`; se sospecha que hay reservas de empleados que ya no existen. Diseña el plan para añadir la clave foránea en dos fases en ambos motores, explicando qué hace cada fase, qué bloquea y qué no, y qué riesgo existe entre una fase y la otra. Después describe cómo cargarías en Oracle un lote de 500 000 reservas desde una tabla de staging de manera que las filas inválidas no detengan la carga y queden registradas para revisarlas.

4. **Restricciones en otros contextos.** Analiza y responde razonadamente:
   - a) La tabla `reserva` se replicará con replicación lógica de PostgreSQL a otro servidor. ¿Qué restricción es imprescindible para replicar `UPDATE` y `DELETE`, y qué ocurre con las claves foráneas en el servidor suscriptor?
   - b) En el data warehouse de la empresa se propone declarar las claves foráneas sin hacerlas cumplir para no penalizar las cargas. Compara lo que ganarías con `DISABLE NOVALIDATE RELY` en Oracle frente a `NOT ENFORCED` en PostgreSQL 18, y qué responsabilidad asume quien las declara.
   - c) Un desarrollador prefiere validar todas estas reglas con triggers "para tener más control". Indica dos razones del material para preferir restricciones declarativas cuando son posibles.

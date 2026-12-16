# Actividad práctica — Semana 35, Día 2: Índices parciales

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S35D2_INDICES_PARCIALES.md`).

## 1. Candidatos

Para cada caso, decide si un índice parcial es adecuado y escribe en palabras su predicado y sus columnas:

a) Tabla `tareas` de 200 millones de filas donde solo 5.000 están en estado `PENDIENTE` y se consultan por prioridad y fecha.
b) Tabla `usuarios` con borrado lógico (`borrado = true`) donde el correo debe ser único solo entre los no borrados, sin distinguir mayúsculas.
c) Tabla `ventas` donde el 90 % de las filas son de tipo `NORMAL` y las consultas filtran por ese tipo.
d) Tabla `eventos` consultada siempre por datos de "este año".

## 2. ¿Lo usará el planificador?

Con un índice parcial `WHERE estado = 'PENDIENTE'`, indica si el planificador puede usarlo en cada caso y por qué:

a) `WHERE estado = 'PENDIENTE' AND prioridad > 3`
b) `WHERE estado = $1` en una sentencia preparada que se ejecuta muchas veces.
c) `WHERE estado IN ('PENDIENTE')`
d) `WHERE COALESCE(estado, 'X') = 'PENDIENTE'`

Explica el papel de la implicación de predicados y de los planes genéricos.

## 3. Antipatrones

Una plataforma multiinquilino creó un índice parcial por cliente (`WHERE cliente_id = 17`, `= 18`, …) y ya tiene 600. Además, se intenta que una clave foránea apunte a un índice único parcial. Explica los problemas de ambas decisiones y propone alternativas.

## 4. Colas y Oracle

a) Diseña el índice de una cola de trabajos que permita un *index-only scan* para obtener el siguiente trabajo pendiente, combinando parcialidad, orden e `INCLUDE`. Indica qué efecto tienen los cambios de estado sobre HOT y sobre `VACUUM` en esa tabla.
b) Explica cómo emularías en Oracle el índice parcial del caso a) del punto 1 y la unicidad condicional del caso b), y qué debe cumplir la consulta para usarlos. Indica también la alternativa para indexar solo algunas particiones.

# Actividad práctica — Semana 25, Día 3: Tablespace management

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S25D3_TABLESPACE_MANAGEMENT.md`).

## 1. Las tres capas

El monitoreo muestra que el tablespace `DATOS_VENTAS` está al 60 % respecto a su máximo autoextensible, pero esta noche falló una inserción por falta de espacio. El almacenamiento es ASM con redundancia normal.

Explica cómo es posible, qué tres capas del espacio debes vigilar, por qué la suma de `MAXSIZE` puede engañar y qué columna de ASM usarías en lugar de `FREE_MB`.

## 2. Alerta de llenado

Llega una alerta: `DATOS_LOG` pasó del 70 % al 94 % en dos horas. Redacta el procedimiento que seguirías, en orden, desde la investigación de la causa hasta la ampliación, incluyendo qué comprobarías en la *standby* antes de añadir un archivo de datos. Explica también por qué un umbral único del 85 % para todos los tablespaces no es adecuado.

## 3. Reducir espacio

Tras archivar datos antiguos, el tablespace `HISTORICO` está casi vacío, pero su archivo de datos de 400 GB no se puede reducir. Explica por qué (qué ocupa el final del archivo), cómo lo averiguarías y qué dos alternativas tienes para recuperar el espacio en disco. Indica en qué caso no merece la pena reducirlo.

## 4. Casos especiales y ciclo de vida

Decide la acción adecuada y justifica:

a) `SYSAUX` crece sin control.
b) `TEMP` creció hasta 200 GB por una única consulta mal escrita.
c) Los datos de ventas de más de cinco años casi no se consultan y nunca se modifican.
d) Se quiere eliminar un tablespace que "parece no usarse" con `DROP TABLESPACE ... INCLUDING CONTENTS`.
e) Compara con PostgreSQL: qué vigilarías allí en lugar del tablespace y cómo se liberaría el espacio.

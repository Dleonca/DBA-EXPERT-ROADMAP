# Actividad práctica — Semana 33, Día 2: Redo internals

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S33D2_REDO_INTERNALS.md`).

## 1. Vectores de una operación

Describe qué vectores de cambio genera un `UPDATE` de una fila en una tabla con tres índices (bloque de datos, bloque de *undo*, cabecera del segmento de *undo*, bloques de índice). Explica por qué "el *undo* genera *redo*" y cómo cada índice multiplica el *redo* de un DML.

## 2. Reducir el *redo*

Un proceso nocturno genera 600 GB de *redo* y satura el archivado y la *standby*. Propón medidas del material para reducirlo y, para cada una, indica la condición o el riesgo:

a) Índices que solo usa un informe anual.
b) Actualizaciones que escriben el mismo valor que ya tenía la columna.
c) Carga masiva con inserción directa y `NOLOGGING`.
d) Tablas temporales con mucho DML.
e) Confirmación tras cada fila.

## 3. Recuperación de la instancia

Explica las dos fases de la recuperación de la instancia y en qué momento se abre la base. Después, explica por qué el tiempo de recuperación depende de la posición del *checkpoint* incremental, qué controla `FAST_START_MTTR_TARGET` y qué coste tiene fijarlo muy bajo.

## 4. `NOLOGGING` y LogMiner

a) Tras una restauración, algunos bloques de una tabla cargada con `NOLOGGING` son irrecuperables. Explica por qué, cómo lo habrías evitado y cómo detectarías los archivos afectados.
b) Un auditor pregunta quién borró unas filas ayer y no hay auditoría. Describe cómo usarías LogMiner y qué requisito previo limita lo que puedes identificar.
c) Compara el *redo* de Oracle con el WAL de PostgreSQL en imágenes completas, *checkpoint*, fases de recuperación y lectura lógica del registro.

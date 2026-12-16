# Actividad práctica — Semana 31, Día 2: Buffer cache

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S31D2_BUFFER_CACHE.md`).

## 1. Distinguir esperas

Para cada espera, explica qué la provoca y qué acción propondrías:

a) `buffer busy waits` concentradas en un bloque de índice.
b) `read by other session` en un informe ejecutado por 40 usuarios a la vez.
c) `latch: cache buffers chains` con muy pocos bloques de `TCH` alto.
d) `free buffer waits` durante una carga masiva.
e) Cambio brusco de `db file scattered read` a `direct path read` en una consulta tras crecer la tabla.

## 2. "Más memoria lo arregla"

El equipo propone duplicar la *buffer cache* porque hay mucha contención `cache buffers chains`. Explica por qué no resolvería el problema, cómo identificarías el hijo del *latch* y los bloques calientes, y qué atacarías realmente.

## 3. Bloque caliente de índice

Una tabla de pedidos con clave generada por una secuencia recibe 8.000 inserciones por segundo desde muchas sesiones, y aparecen `buffer busy waits` sobre el bloque más a la derecha del índice de la clave primaria. Explica el mecanismo y propone dos soluciones de diseño del material. Compara con el síntoma equivalente en PostgreSQL.

## 4. Clones CR y caché `KEEP`

a) Unos informes leen bloques que una transacción larga está modificando, y `CR blocks created` es muy alto. Explica qué son los clones CR, qué coste tienen y qué harías.
b) Se asignó una caché `KEEP` de 2 GB a tres tablas que suman 6 GB. Evalúa la decisión.
c) Explica el algoritmo de *touch count* y la inserción en el punto medio, y por qué protegen la caché de los recorridos masivos.

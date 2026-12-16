# Actividad práctica — Semana 49, Día 4: Cache Fusion

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S49D4_CACHE_FUSION.md`).

## 1. Transferencias de bloques

Explica el problema de coherencia que resuelve Cache Fusion y describe el flujo cuando la instancia 1 necesita en modo actual un bloque que la instancia 3 tiene modificado y cuyo recurso maestro está en la instancia 2. Indica si es una transferencia de 2 o de 3 vías, qué son las *past images* y qué ocurre con una lectura consistente (CR) del mismo bloque.

## 2. Interpretar esperas `gc`

Para cada evento, explica qué indica y qué investigarías:

a) `gc cr block 2-way` y `gc current block 2-way` con tiempos medios bajos.
b) `gc current block busy` frecuente.
c) `gc buffer busy acquire` concentrado en un índice.
d) Bloques perdidos en el interconnect.
e) Tiempos medios de recepción altos en todas las instancias.

## 3. Patrones de contención global

Una aplicación en RAC de cuatro nodos sufre esperas de clase Cluster sobre el índice de la clave primaria de `PEDIDOS` (generada por una secuencia) y sobre una tabla pequeña de parámetros muy actualizada. Describe cómo identificarías el objeto caliente con ASH, y propone mitigaciones del material (secuencias con caché y `NOORDER` o escalables, particionado del índice, afinidad de servicios), indicando por qué la clave inversa tiene un coste en consultas por rango.

## 4. Interconnect y redo

a) Diseña el interconnect: latencia, jumbo frames de extremo a extremo, redundancia y red dedicada.
b) Explica por qué el redo lento de una instancia penaliza a las demás.
c) Explica qué es el *remastering* dinámico.
d) Describe cómo evaluarías la escalabilidad de una aplicación antes de llevarla a RAC.

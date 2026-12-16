# Actividad práctica — Semana 34, Día 4: Espacio

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S34D4_ESPACIO.md`).

## 1. La tabla que crece sin más filas

La tabla `MOVIMIENTOS_TEMP` mantiene unos 10 millones de filas: cada noche se borran las del día anterior y se cargan las nuevas con `INSERT /*+ APPEND */`. Sin embargo, ocupa un 30 % más cada mes. `DBMS_SPACE.SPACE_USAGE` muestra muchos bloques fs4.

Explica por qué crece, qué significan los estados de bloque de ASSM que aparecen, y propone dos cambios del patrón de carga o del diseño que estabilicen el espacio.

## 2. Búsqueda de bloque y reutilización

Describe cómo encuentra ASSM un bloque para una inserción convencional (L1 asignado al proceso, estados, formateo de bloques por debajo de la HWM baja). Explica también cuándo se puede reutilizar el espacio de una fila borrada y por qué una transacción abierta puede impedirlo temporalmente.

## 3. Espacio de los índices

Un índice sobre una columna alimentada por secuencia, en una tabla que purga cada día lo más antiguo, es tres veces mayor de lo esperado.

- Explica las divisiones 50/50 y 90/10 y cuál se produce aquí.
- Explica por qué las hojas de la parte antigua quedan dispersas.
- Indica cómo medirías el tamaño real frente al esperado y qué precaución tiene `ANALYZE INDEX ... VALIDATE STRUCTURE`.
- Propón la acción periódica adecuada.

## 4. Diagnóstico y estimación

a) Para cada síntoma, indica la comprobación y la acción: `buffer busy waits` en clase `data block` con inserciones concurrentes; `enq: HW` en un segmento LOB; `table fetch continued row` creciente.
b) Antes de crear una tabla y su índice principal para 500 millones de filas, describe cómo estimarías su tamaño con `DBMS_SPACE`.
c) Compara la gestión del espacio de Oracle y PostgreSQL para una fila actualizada y para una fila borrada.

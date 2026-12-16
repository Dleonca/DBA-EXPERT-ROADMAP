# Actividad práctica — Semana 49, Día 1: Oracle RAC

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S49D1_ORACLE_RAC.md`).

## 1. ¿Qué protege RAC?

Para cada evento, indica si RAC protege frente a él y, si no, qué tecnología lo cubriría:

a) Fallo de la placa base de uno de los cuatro servidores.
b) Aplicación de un parche del sistema operativo nodo a nodo.
c) Pérdida de la cabina de almacenamiento compartido.
d) Incendio en el CPD.
e) Un `DELETE` erróneo de un usuario.
f) Corrupción de bloques en un datafile.

## 2. Instancia y base de datos

Explica la diferencia entre base de datos e instancia en RAC y clasifica cada estructura como **compartida** o **por instancia**, justificando: datafiles, control files, online redo (threads), *undo*, SGA, spfile, parámetros como `INSTANCE_NUMBER` o `THREAD`. Describe qué ocurre cuando falla una instancia (quién recupera su redo y qué notan las sesiones de las demás instancias).

## 3. ¿Escalará?

Una aplicación OLTP en instancia única sufre contención en un índice sobre una clave secuencial y en una tabla de contadores muy actualizada. El equipo propone migrar a RAC de cuatro nodos "para multiplicar el rendimiento". Explica por qué la escalabilidad no es automática, qué patrones empeorarían en RAC y qué pruebas exigirías antes de decidir. Evalúa RAC One Node como alternativa.

## 4. Coste, licencias y operación

a) Explica las implicaciones de licencia y edición de RAC (incluido el cambio en SE2 desde 19c).
b) Enumera los requisitos de red y almacenamiento de un clúster RAC y por qué cada uno es crítico.
c) Explica por qué RAC no sustituye a Data Guard y cómo se combinan.
d) Indica qué vistas usarías para supervisar el clúster completo y qué preparativos necesitan las aplicaciones (SCAN, FAN, Application Continuity).

# Actividad práctica — Semana 31, Día 5: PGA

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S31D5_PGA.md`).

## 1. Ajustable o no ajustable

Clasifica cada consumidor de memoria como **ajustable** (área de trabajo gestionada por el intermediario) o **no ajustable**, y explica qué consecuencia tiene para el control con `PGA_AGGREGATE_TARGET`:

a) Una ordenación de un `ORDER BY`.
b) Una colección PL/SQL cargada con `BULK COLLECT` sin `LIMIT`.
c) Una unión por *hash*.
d) Cursores abiertos de una sesión.
e) La UGA de una sesión en servidor dedicado.

## 2. La misma ordenación a distintas horas

Una ordenación se ejecuta en modo óptimo a las 03:00 y en varias pasadas a las 11:00. Explica el funcionamiento del intermediario de memoria y la decisión del modo de un área de trabajo que lo provoca, y qué vistas usarías para demostrarlo y para dimensionar el objetivo (incluido el asesor).

## 3. Errores de memoria

Distingue y diagnostica:

a) `ORA-04036` en el registro de alertas con sesiones interrumpidas.
b) `ORA-04030` en un proceso concreto.
c) `over allocation count` mayor que 0 en `V$PGASTAT`.
d) `ORA-01652` en una consulta con grandes ordenaciones.

Para cada uno, indica qué consultarías y qué harías. Evalúa además la propuesta de poner `PGA_AGGREGATE_LIMIT = 0` "para que no corte sesiones".

## 4. Conexiones y comparación

a) Un servidor con 3.000 conexiones dedicadas tiene una PGA total enorme aunque casi todas están inactivas. Propón alternativas del material.
b) Compara la gestión de memoria de operaciones de Oracle (objetivo global, intermediario, límite total) con la de PostgreSQL (`work_mem`) y explica qué ventaja y qué riesgo tiene cada modelo.

# Actividad práctica — Semana 24, Día 2: Reindex

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S24D2_REINDEX.md`).

## 1. ¿Reconstruir o no?

Para cada índice, decide entre **reconstruir**, **eliminar**, **no actuar** o **corregir primero la causa**, y justifica:

a) Índice de 30 GB con densidad de hojas del 35 % y miles de recorridos diarios, en una tabla con transacciones de horas abiertas.
b) Índice de 8 GB con `idx_scan = 0` desde hace seis meses en el primario y en las réplicas, que no respalda ninguna restricción.
c) Índice idéntico a otro existente (mismas columnas y mismo predicado).
d) Índice de 200 MB con densidad del 80 %.
e) Índices sobre columnas de texto tras una actualización de `glibc`.

## 2. Plan de reconstrucción en línea

Diseña el procedimiento para reconstruir el índice a) en producción: qué comando usarías, qué parámetros de sesión ajustarías, en qué momento, qué vigilarías durante la operación (progreso, WAL, réplicas) y cómo verificarías el resultado. Explica qué bloqueos tendría la misma operación sin `CONCURRENTLY`.

## 3. Restos de un fallo

Un `REINDEX CONCURRENTLY` se canceló a mitad. Ahora aparecen índices con sufijos `_ccnew` y `_ccold`. Explica qué son, por qué penalizan a la tabla aunque no se usen en las consultas y qué harías con ellos.

## 4. Comparar y descartar prácticas

Clasifica cada práctica como **adecuada** o **inadecuada** y justifica:

a) Programar un `REINDEX DATABASE` completo cada domingo "por higiene".
b) Usar la técnica de crear un índice nuevo e intercambiarlo para reconstruir el índice de una clave primaria referenciada por claves foráneas.
c) Ejecutar `bt_index_parent_check` sobre el primario a mediodía.
d) Lanzar diez reconstrucciones grandes seguidas sin pausa en un servidor con réplicas.
e) Trasladar a Oracle la costumbre de reconstruir índices periódicamente.

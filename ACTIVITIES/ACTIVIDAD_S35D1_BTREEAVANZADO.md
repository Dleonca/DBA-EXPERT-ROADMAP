# Actividad práctica — Semana 35, Día 1: B-tree avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S35D1_BTREE_AVANZADO.md`).

## 1. Concurrencia y unicidad

a) Explica cómo permite el algoritmo de Lehman–Yao (enlaces a la derecha, *high key*) que una búsqueda continúe correctamente aunque la página que buscaba se haya dividido mientras tanto.
b) Dos sesiones insertan a la vez el mismo valor en una columna con índice único. Describe qué hace la segunda sesión mientras la primera no ha confirmado y qué ocurre si la primera confirma o si revierte. Indica qué espera verías.

## 2. Formato v4 y actualización

Un clúster se actualizó con `pg_upgrade` desde la versión 11 a la 17. Los índices sobre columnas con muchos duplicados ocupan mucho más que los mismos índices en un entorno nuevo. Explica la causa (formato v4, TID como desempate, truncado de sufijos, deduplicación), cómo lo comprobarías con `pageinspect` y qué plan de acción propondrías. Indica qué tipos de datos no se benefician de la deduplicación.

## 3. ¿Por qué no se usa?

Para cada caso, explica la causa y la solución:

a) `WHERE nombre LIKE 'Ana%'` no usa el índice B-tree sobre `nombre` en una base con intercalación distinta de `C`.
b) `WHERE id = ANY(:lista)` con 5.000 valores tiene un plan muy diferente en la versión 16 y en la 17.
c) Un índice sobre `(pais, fecha)` y una consulta que filtra solo por `fecha` en la versión 18.
d) `ORDER BY creado DESC LIMIT 20` hace una ordenación completa aunque existe un índice sobre `creado`.

## 4. Diagnóstico de índices

Diseña una revisión de los índices B-tree de una tabla crítica: qué vistas y funciones usarías para saber si se usan y cuándo, cuánto leen de disco, su altura y densidad, y si están corruptos. Indica qué función de `amcheck` usarías en el primario en horario laboral y cuál dejarías para una réplica. Compara al final el tratamiento de `NULL` y de las columnas no clave en PostgreSQL y en Oracle.

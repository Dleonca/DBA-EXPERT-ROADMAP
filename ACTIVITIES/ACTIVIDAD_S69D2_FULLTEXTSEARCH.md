# Actividad práctica — Semana 69, Día 2: Full-text search

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S69D2_FULL_TEXT_SEARCH.md`).

## 1. Del texto a los términos

Describe el proceso que convierte el texto "Las cámaras fotográficas más vendidas" en términos indexables en PostgreSQL con una configuración en español sin acentos (análisis, diccionarios, eliminación de palabras vacías, raíces). Explica por qué la configuración debe ser la misma en el índice y en la consulta, y qué ocurre si no es explícita en un índice de expresión.

## 2. Diseño en PostgreSQL

Diseña la búsqueda de un catálogo de 5 millones de productos con título, marca y descripción:

- Columna `tsvector` generada con pesos distintos por campo e índice GIN.
- Consulta estilo buscador con ranking y resaltado, y cómo controlarías el coste de `ts_headline`.
- Búsqueda difusa y por subcadena con `pg_trgm` para errores de escritura y `LIKE '%...%'`.

Explica cuándo usarías GiST en lugar de GIN y qué limitación tiene el ranking de PostgreSQL (sin IDF/BM25 nativos).

## 3. Oracle Text

Diseña un índice CONTEXT sobre varias columnas en Oracle Text y explica su sincronización asíncrona, la optimización y la fragmentación. Indica qué supervisarías y cómo programarías el mantenimiento.

## 4. ¿Base de datos o motor externo?

a) Define los criterios para mantener la búsqueda en la base de datos o pasar a un motor dedicado (volumen, relevancia, idiomas, facetas, carga).
b) Enumera errores frecuentes del material.
c) Explica la diferencia entre búsqueda léxica y semántica y qué es la búsqueda híbrida.
d) Explica qué se necesita para usar diccionarios Ispell/Hunspell en el servidor.

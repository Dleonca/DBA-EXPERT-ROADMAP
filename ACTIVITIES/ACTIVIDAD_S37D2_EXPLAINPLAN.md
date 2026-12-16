# Actividad práctica — Semana 37, Día 2: Explain Plan

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S37D2_EXPLAIN_PLAN.md`).

## 1. ¿Fiarse o no?

Para cada caso, indica la fiabilidad de `EXPLAIN PLAN` (alta, media o baja) y qué herramienta usarías en su lugar si procede:

a) Revisar el plan de una consulta nueva con literales antes de desplegarla.
b) Diagnosticar por qué una consulta con variable de enlace sobre una columna con histograma fue lenta anoche.
c) Estimar el tamaño de un índice antes de crearlo.
d) Una sentencia cuyo cursor está ahora mismo en la caché.
e) Una consulta que usa un plan adaptativo.

## 2. Plan explicado frente a real

Un desarrollador muestra un `EXPLAIN PLAN` con un `INDEX RANGE SCAN` y asegura que "producción usa el índice", pero la sentencia tarda minutos. Explica las causas por las que el plan explicado puede diferir del real (valores de enlace, tipos de las variables, conversión de tipo, entorno de la sesión) y cómo obtendrías el plan realmente usado.

## 3. Herramientas cliente

Un analista usa AUTOTRACE en SQL*Plus para "ver qué plan se usó" en un `UPDATE` de prueba sobre producción. Explica qué plan muestra realmente AUTOTRACE, qué ocurre con el `UPDATE` y qué precauciones debió tomar. Indica qué ventaja tiene la tabla de planes frente a las vistas de planes reales y viceversa.

## 4. Usos legítimos

Diseña cómo usarías `EXPLAIN PLAN` en un proceso de revisión de código antes de un despliegue: cómo etiquetarías varias alternativas de una misma consulta, qué columnas de la tabla de planes revisarías, cómo extraerías el *outline* de `OTHER_XML` y por qué no compararías los costes de sentencias distintas. Compara al final `EXPLAIN PLAN` con `EXPLAIN` de PostgreSQL.

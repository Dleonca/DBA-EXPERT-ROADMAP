# Actividad práctica — Semana 37, Día 3: DBMS_XPLAN

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S37D3_DBMS_XPLAN.md`).

## 1. Función y fuente

Indica qué función de `DBMS_XPLAN` usarías y de qué fuente obtiene el plan en cada caso:

a) El plan de una sentencia explicada con `EXPLAIN PLAN`.
b) El plan real de la última ejecución de una sentencia en la caché.
c) Los planes históricos de una sentencia de la semana pasada.
d) Los planes de un conjunto de ajuste SQL.
e) El plan de una línea base de SPM.

Indica cuál de ellas requiere licencia y cuál.

## 2. Errores clásicos

Para cada síntoma, explica la causa y la solución:

a) `DISPLAY_CURSOR()` sin parámetros muestra una llamada a `DBMS_OUTPUT`.
b) La salida no tiene columna `A-Rows`.
c) Los valores de `A-Rows` y `Buffers` son enormes y no corresponden a una ejecución.
d) Aparecen varios planes para el mismo `SQL_ID`.
e) `cannot fetch plan for SQL_ID`.
f) `A-Time` incoherente en una consulta paralela.

## 3. Lectura guiada

Diseña la combinación de formatos de diagnóstico que pedirías para una consulta lenta y explica qué pregunta responde cada sección de la salida: predicados (`access` y `filter`), valores espiados, alias, *outline*, informe de indicaciones y `Note`. Indica cómo obtendrías estadísticas de ejecución sin poner `STATISTICS_LEVEL = ALL` en todo el sistema.

## 4. Riesgos y comparación

a) Un DBA comparte en un ticket público una salida con `Peeked Binds` que incluye números de documento. Evalúa el riesgo y la práctica correcta.
b) Otro copia el *outline* completo en un parche permanente. Evalúa la decisión.
c) Compara `DBMS_XPLAN` con `EXPLAIN` de PostgreSQL para: plan real, valores de parámetros, indicaciones que reproducen el plan, planes históricos y memoria por operación.

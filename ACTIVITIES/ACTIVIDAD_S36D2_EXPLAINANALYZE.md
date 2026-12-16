# Actividad práctica — Semana 36, Día 2: EXPLAIN ANALYZE

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S36D2_EXPLAIN_ANALYZE.md`).

## 1. Leer los bucles

Un nodo `Index Scan` interior de un bucle anidado muestra `actual time=0.020..0.045 rows=3 loops=250000`. Calcula el tiempo total aproximado y las filas totales que aporta ese nodo, y explica por qué leer solo `rows=3` lleva a conclusiones erróneas. Explica cómo se interpretan los tiempos y las filas en un plan paralelo con varios trabajadores.

## 2. Lista de comprobación

Para cada hallazgo en un plan real, indica qué significa y qué harías:

a) `Sort Method: external merge Disk: 1.2GB`
b) `Hash` con `Batches: 64 (originally 1)`
c) `Rows Removed by Filter: 9.800.000` en un recorrido que devuelve 200 filas.
d) `Workers Planned: 4, Workers Launched: 0`
e) `Buffers: shared hit=120 read=480000` con `I/O Timings` altos.
f) Sección `JIT` con varios segundos de compilación en una consulta de 300 ms.
g) Un `SubPlan` con `loops=2.000.000`.

## 3. Medir sin engañarse

Describe cómo medirías correctamente un `UPDATE` sospechoso de ser lento sin modificar los datos, y qué sesgos controlarías: estado de la caché, valores reales de los parámetros, coste del reloj, coste de serialización y TOAST. Indica qué herramienta usarías para comprobar si el reloj del servidor es lento y qué opción de `EXPLAIN` reduce ese sesgo.

## 4. `auto_explain` en producción

Diseña la configuración de `auto_explain` para un servidor de producción con mucha carga: umbral de duración, muestreo, análisis, medición de tiempos y búferes. Justifica cada valor, indica qué riesgo de privacidad tiene registrar planes con parámetros y cómo lo mitigarías. Compara al final cómo obtendrías la misma información en Oracle.

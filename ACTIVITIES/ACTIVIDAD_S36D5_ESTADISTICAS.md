# Actividad práctica — Semana 36, Día 5: Estadísticas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S36D5_ESTADISTICAS.md`).

## 1. Muestreo y valores distintos

Una tabla de 2.000 millones de filas tiene una columna `cliente_id` con 40 millones de valores distintos, pero `pg_stats.n_distinct` indica unos 300.000.

- Calcula cuántas filas muestrea `ANALYZE` con el objetivo por defecto y con un objetivo de 1.000.
- Explica por qué el estimador de distintos falla en este caso.
- Propón la corrección y explica cómo comprobarías el valor real en una ventana tranquila.

## 2. MCV e histograma

Un valor que representa el 0,8 % de una columna no aparece en la lista de valores más frecuentes y las consultas por ese valor se estiman mal. Explica cómo se eligen los MCV, por qué ese valor puede quedarse fuera y qué ajuste harías (y a qué nivel). Justifica por qué no subirías `default_statistics_target` globalmente.

## 3. Gestión en producción

Diseña la política de estadísticas de una base de producción con tablas particionadas, cargas nocturnas masivas y una tabla de 500 millones de filas consultada por los datos de las últimas horas. Incluye: objetivos por columna, `n_distinct` fijado, estadísticas extendidas, *autoanalyze* por tabla, `ANALYZE` explícito (dónde y cuándo), tratamiento de la tabla padre particionada e inventario de tablas sin estadísticas.

## 4. Actualizaciones, seguridad y comparación

a) Tras una actualización de versión con `pg_upgrade` a la 18, explica qué estadísticas se conservan, cuáles no y qué ejecutarías.
b) Explica qué información sensible pueden exponer las estadísticas y cómo la protegerías.
c) Distingue las estadísticas del planificador de las estadísticas acumuladas y explica por qué no se deben confundir.
d) Compara el muestreo y la estimación de distintos de PostgreSQL con los de Oracle.

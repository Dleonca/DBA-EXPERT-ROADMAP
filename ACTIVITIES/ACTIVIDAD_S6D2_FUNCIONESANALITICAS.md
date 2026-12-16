# Actividad práctica — Semana 6, Día 2: Funciones analíticas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S6D2_FUNCIONES_ANALITICAS.md`).

**Datos de la actividad:** un equipo de DBA guarda métricas de sus servidores:

```text
metrica   (servidor, momento, transacciones_acumuladas)   -- contador que solo crece, salvo reinicios
respaldo  (servidor, fecha, resultado)                    -- 'OK' o 'ERROR', una fila por día
consulta  (query_id, tiempo_total_ms, ejecuciones)
evento    (usuario, momento, accion)
```

1. **Variaciones y deltas.** Escribe una consulta con `LAG` que calcule, para cada servidor, las transacciones por segundo entre dos lecturas consecutivas de `metrica`. Explica cómo detectarías y tratarías un reinicio del servidor (el contador vuelve a cero) para no obtener una tasa negativa. Explica también por qué `LAG` es preferible a una autounión para este cálculo.

2. **Huecos e islas.** Con la tabla `respaldo`:
   - a) Describe la técnica de huecos e islas para obtener los periodos de días consecutivos con resultado 'OK' de cada servidor (inicio, fin y duración de cada racha).
   - b) Escribe una consulta con `LEAD` que detecte los días en que no se registró ningún respaldo.
   - c) Explica qué haría falta para que el informe muestre también los días sin fila, considerando lo que dice el material sobre series incompletas.

3. **Percentiles y Pareto.** Con la tabla `consulta`:
   - a) Explica por qué la mediana y el percentil 95 del tiempo medio por ejecución describen mejor el rendimiento que el promedio, y escribe cómo los calcularías.
   - b) Escribe una consulta de Pareto que identifique el grupo mínimo de consultas que acumula el 80 % del tiempo total, y explica para qué le sirve ese resultado a un DBA que debe priorizar optimizaciones.

4. **Errores frecuentes con funciones analíticas.** Analiza cada caso, explica la causa y propone la forma correcta:
   - a) `LAST_VALUE(momento) OVER (PARTITION BY usuario ORDER BY momento)` devuelve en cada fila el propio momento de la fila, no el último del usuario.
   - b) Se quiere rellenar hacia delante los valores nulos de una lectura con el último valor conocido en PostgreSQL, que no admite `IGNORE NULLS` en todas las versiones.
   - c) Se necesita agrupar los eventos de cada usuario en sesiones, considerando que una sesión termina tras 30 minutos sin actividad. Describe los pasos de la sesionización.

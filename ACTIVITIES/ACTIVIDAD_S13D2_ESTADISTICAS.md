# Actividad práctica — Semana 13, Día 2: Estadísticas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S13D2_ESTADISTICAS.md`).

1. **Estimar la cardinalidad.** Una tabla `pedido` tiene 10 millones de filas. La columna `estado` tiene 5 valores: 'ENTREGADO' (94 %), 'ENVIADO' (3 %), 'PENDIENTE' (2 %), 'CANCELADO' (0,9 %) y 'DEVUELTO' (0,1 %). Calcula cuántas filas estimaría el optimizador para `estado = 'DEVUELTO'` si solo conociera el número de valores distintos (distribución uniforme) y cuántas si conoce los valores frecuentes o un histograma. Explica qué plan elegiría en cada caso y qué estadística del material resuelve el problema en cada motor (valores más comunes en PostgreSQL, histogramas de frecuencia en Oracle).

2. **Columnas correlacionadas y claves crecientes.** Analiza cada caso, explica por qué la estimación sale mal y qué estadística o técnica del material lo corregiría en cada motor:
   - a) `WHERE ciudad = 'Medellín' AND departamento = 'Antioquia'`: el optimizador multiplica las selectividades como si fueran independientes.
   - b) `WHERE fecha_creacion > now() - interval '1 hour'` en una tabla que recibe miles de filas por hora y cuyas estadísticas son de ayer.
   - c) Una tabla de staging que tiene 0 filas cuando se recopilan las estadísticas por la noche y 5 millones cuando se consulta por la mañana.

3. **Estrategia de estadísticas en producción.** Diseña la estrategia de estadísticas para una base con tablas OLTP, una tabla particionada por mes de 2 000 millones de filas y varias tablas de staging volátiles. Decide en cada motor: recopilación automática y su ventana, umbrales de análisis, objetivo de estadísticas por columna, estadísticas incrementales en particiones (Oracle) y estadísticas de la tabla padre en particionadas (PostgreSQL), y cuándo bloquearías o fijarías estadísticas. Justifica cada decisión.

4. **Cambiar estadísticas sin romper planes.** Recopilar estadísticas en una tabla crítica cambió el plan de la consulta principal y el sistema empeoró. Explica por qué recopilar estadísticas puede cambiar planes en uso y describe cómo lo evitarías o revertirías en Oracle (estadísticas pendientes, publicación, restauración de estadísticas anteriores) y qué opciones tienes en PostgreSQL. Indica también cómo diagnosticarías si un problema de rendimiento se debe a estadísticas obsoletas, y qué son las estadísticas del diccionario y de objetos fijos en Oracle.

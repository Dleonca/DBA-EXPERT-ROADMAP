# Examen diario — Semana 6, Día 2: Funciones analíticas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 6, Día 2: *Funciones analíticas*), `FUNDAMENTALS/S6D2_FUNCIONES_ANALITICAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL y patrones analíticos):**
  - `LAG` y `LEAD` (fila anterior frente a periodo calendario).
  - `FIRST_VALUE`, `LAST_VALUE` y `NTH_VALUE`, y la trampa de `LAST_VALUE` con el marco por defecto.
  - `NTILE`, `PERCENT_RANK`, `CUME_DIST` y `RATIO_TO_REPORT`.
  - `PERCENTILE_CONT`/`PERCENTILE_DISC` y `MEDIAN`, con las diferencias de uso como ventana entre motores.
  - Funciones estadísticas con `OVER`; `IGNORE NULLS`; `KEEP (DENSE_RANK FIRST|LAST)`.
  - Qué filas debe retener el operador según la función; combinación en una misma ventana.
  - `MATCH_RECOGNIZE` y `MODEL`, solo a nivel de identificación.
  - `LAG` frente a autounión; huecos e islas; relleno hacia delante sin `IGNORE NULLS`; sesionización; deltas de contadores acumulados.
  - Variaciones entre periodos con `NULLIF`; Pareto; series incompletas; `DISTINCT` con analíticas; filtrado por el resultado.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Generación de series con CTE recursiva y `CONNECT BY` → Semana 6, Día 3.
  - Vistas y vistas materializadas → Semana 6, Días 4 y 5.
  - Programación procedural → Semanas 7 y 8.
  - Vistas de estadísticas y monitoreo (`pg_stat_*`, `V$SYSSTAT`) → Semanas 22 y 23; AWR → Semana 23.
  - Internals de memoria → Semanas 27 y 31; planes de ejecución → Semanas 36 y 37.
  - Modelado analítico y OLAP → Semana 66.
  - No se pide escribir consultas completas.

---

## Sección teórica

1. Explica `LAG` y `LEAD`, su valor por defecto y por qué ignoran el marco. ¿Por qué `LAG` devuelve la fila anterior existente y no el periodo calendario anterior, y qué consecuencia tiene cuando faltan periodos?

2. Explica la trampa de `LAST_VALUE` con `ORDER BY` en la ventana y sin marco explícito. Describe las dos formas correctas de obtener el último valor de la partición.

3. Compara `NTILE`, `PERCENT_RANK` y `CUME_DIST`. ¿Por qué `NTILE` no es una forma exacta de calcular cuartiles estadísticos?

4. Compara `PERCENTILE_CONT` y `PERCENTILE_DISC` con la mediana de (10, 20, 30, 40). ¿Qué diferencia existe entre motores al usarlos como función de ventana?

5. Explica `IGNORE NULLS` y su soporte en cada motor. ¿Cómo se resuelve el relleno hacia delante en PostgreSQL?

6. Explica qué filas necesita retener el operador de ventana para `ROW_NUMBER`, `LAG`, `LEAD`, `LAST_VALUE` con marco completo y `NTILE`. ¿Qué consecuencia tiene para la memoria con particiones muy grandes?

7. Compara `LAG` con una autounión para calcular variaciones mensuales: lecturas, complejidad y semántica ante meses faltantes.

8. Explica la técnica de **huecos e islas** basada en la diferencia entre el valor y su número de fila. ¿Qué ocurre si hay valores repetidos?

9. ¿Por qué usar funciones analíticas seguidas de `DISTINCT` para obtener una fila por grupo es ineficiente? ¿Qué alternativa es mejor?

---

## Sección práctica

**Ejercicio 1. Predecir resultados.** Para las ventas mensuales de una tienda: enero 100, febrero 120, marzo 90 (no hay datos de abril), mayo 150, calcula:

a) `LAG(ventas)` y `LEAD(ventas)` para cada mes.
b) La variación relativa respecto al mes anterior con `NULLIF`. ¿Qué valor obtiene mayo y por qué es engañoso?
c) `LAST_VALUE(ventas) OVER (ORDER BY mes)` sin marco explícito, y con el marco completo.
d) `NTILE(2)` ordenado por mes.
e) `FIRST_VALUE(ventas) OVER (ORDER BY mes)`.

**Ejercicio 2. Huecos e islas, y sesionización.** Un usuario se conectó los días 01, 02, 03, 07, 08 y 12 de marzo.

a) Calcula `ROW_NUMBER()` y la diferencia fecha − número de fila para cada día e identifica las islas.
b) Describe cómo obtendrías una fila por racha con inicio, fin y duración.
c) Para una tabla de eventos de auditoría, describe los cuatro pasos para agrupar los eventos en sesiones con un umbral de 30 minutos de inactividad.
d) ¿Qué patrón general representa la combinación "marcar el inicio de grupo + acumulado"?

**Ejercicio 3. Relleno y valores nulos.** Una serie de mediciones tiene valores: t1 = 10, t2 = NULL, t3 = NULL, t4 = 25, t5 = NULL.

a) Calcula el grupo por conteo (`COUNT(x) OVER (ORDER BY t)`) y el valor rellenado para cada fila.
b) Describe la solución equivalente en Oracle.
c) ¿Cuántas ordenaciones puede requerir la solución de PostgreSQL y por qué?
d) Un `AVG` móvil incluye filas con NULL. ¿Entre cuántos valores divide?

**Ejercicio 4. Diagnóstico con funciones analíticas.** El DBA guarda cada 5 minutos una muestra de los contadores acumulados de `pg_stat_database` y de `V$SYSSTAT`.

a) Explica cómo calcular la actividad de cada intervalo con `LAG`.
b) ¿Qué problema causa un reinicio del motor o de las estadísticas y cómo se detecta?
c) Describe el análisis de Pareto para identificar las consultas que consumen el 80 % del tiempo de CPU a partir de `pg_stat_statements` o `V$SQLSTATS`.
d) Un filtro `WHERE mes >= DATE '2026-01-01'` se coloca en la consulta interna antes de calcular `LAG`. ¿Qué ocurre con el valor de enero?

**Ejercicio 5. Diferencias entre motores.** Indica cómo resolverías cada necesidad en PostgreSQL y en Oracle:

a) La mediana del tiempo de respuesta de cada servicio junto a cada fila de detalle.
b) La proporción de cada venta sobre el total de su región.
c) El precio de la fila con la fecha más reciente de cada producto.
d) Detectar secuencias de dos o más días de bajada seguidos de subidas en cotizaciones.
e) Comparar con el mismo mes del año anterior en una serie con meses faltantes.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `LAG` = k filas antes, `LEAD` = k después; NULL o el valor por defecto en los extremos; dependen de la posición, no del marco. Con huecos, compara con la última fila existente: completar la serie o usar autounión o `RANGE`. |
| T2 | El marco por defecto termina en la fila actual, así que devuelve el valor actual. Corrección: marco `UNBOUNDED PRECEDING … UNBOUNDED FOLLOWING`, o `FIRST_VALUE` con orden DESC. |
| T3 | `NTILE`: grupos de tamaño similar, resto en los primeros, sin respetar empates. `PERCENT_RANK` = (rank−1)/(n−1); `CUME_DIST` = ≤/n, ambos respetan empates. |
| T4 | CONT = 25 (interpola); DISC = 20 (valor existente). Oracle admite `OVER (PARTITION BY)`; PG no (usar `GROUP BY` en una CTE y unir). `MEDIAN` solo en Oracle. |
| T5 | Salta los NULL. Oracle sí lo soporta; PG no. En PG: grupos por conteo con `COUNT(x) OVER` y `FIRST_VALUE`/`MAX` por grupo. |
| T6 | `ROW_NUMBER`: streaming. `LAG`: k filas atrás. `LEAD`: leer por delante. `LAST_VALUE` completo y `NTILE`: toda la partición o su total. Particiones enormes desbordan a disco. |
| T7 | La autounión lee dos veces con hash join y compara con el periodo exacto (NULL si falta). `LAG` lee una vez y compara con la fila anterior existente. Elegir según la pregunta. |
| T8 | En una racha, valor y número de fila crecen igual y la diferencia es constante; en un hueco cambia. Agrupar por la diferencia. Con repetidos, `DENSE_RANK`. |
| T9 | Calcula la ventana para todas las filas y luego otra ordenación o hash. Mejor `GROUP BY`. |
| P1 | a) LAG: NULL,100,120,90; LEAD: 120,90,150,NULL. b) Feb 20 %, mar −25 %, may ≈ +66,7 % frente a marzo: no es mes contra mes (falta abril). c) Sin marco: el valor de cada fila; con marco completo: 150 en todas. d) 1,1,2,2. e) 100 en todas. |
| P2 | a) Diferencias 02-28 ×3, 03-03 ×2, 03-06: tres islas. b) Agrupar por la diferencia: MIN, MAX, COUNT. c) Calcular el intervalo con `LAG`, marcar inicio (>30 min o sin anterior), acumulado de marcas = sesión, agrupar. d) Agrupación por cambio de estado. |
| P3 | a) Grupos 1,1,1,2,2; valores 10,10,10,25,25. b) `LAST_VALUE(x IGNORE NULLS) OVER (ORDER BY t)`. c) Dos ventanas anidadas, posiblemente dos ordenaciones. d) Entre los valores no nulos. |
| P4 | a) `valor − LAG(valor)` por métrica. b) Delta negativo: detectarlo y descartarlo o reiniciar la base del cálculo. c) Ordenar DESC, acumulado / total, quedarse con los elementos cuyo acumulado anterior < 80 %. d) Enero queda sin anterior (NULL): filtrar después del `LAG`. |
| P5 | a) Oracle: `PERCENTILE_CONT … OVER (PARTITION BY)` o `MEDIAN`; PG: `GROUP BY` en CTE y join. b) `x / SUM(x) OVER (PARTITION BY region)`; Oracle además `RATIO_TO_REPORT`. c) Oracle: `KEEP (DENSE_RANK LAST)`; PG: `FIRST_VALUE … ORDER BY fecha DESC` o `DISTINCT ON`. d) Oracle: `MATCH_RECOGNIZE`; PG: sin equivalente directo (combinación de `LAG` y grupos). e) Completar la serie o autounión por periodo exacto, no `LAG(x,12)`. |

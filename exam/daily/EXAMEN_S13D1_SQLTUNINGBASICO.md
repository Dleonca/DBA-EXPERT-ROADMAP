# Examen diario — Semana 13, Día 1: SQL tuning básico

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 13, Día 1: *SQL tuning básico*), `FUNDAMENTALS/S13D1_SQL_TUNING_BASICO.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de método y diagnóstico):**
  - El método de optimización en siete pasos; el objetivo se fija antes de empezar.
  - Tiempo total frente a tiempo por ejecución; métricas de una sentencia (lecturas lógicas por fila).
  - El optimizador basado en costes y las estimaciones de cardinalidad.
  - Índices B-tree: selectividad, índices compuestos y orden de columnas, cobertura, expresión, parciales y su coste; diferencias entre motores (NULL, `INCLUDE`, IOT, `LIKE`, `CONCURRENTLY`/`ONLINE`, invisibles).
  - Sargabilidad y predicados que impiden usar índices.
  - Fuentes de información (`pg_stat_statements`, `auto_explain`, `V$SQL`, modelo de tiempo, ASH, AWR, Statspack, SQL Monitor, traza 10046) y sus licencias.
  - Análisis del tiempo de respuesta (CPU y esperas); estabilidad de los planes.
  - Por qué un índice no siempre se usa (correlación, *clustering factor*); del síntoma a la causa; el patrón N+1.
  - Antipatrones del SQL de las aplicaciones; criterios de diseño de índices; herramientas para probar hipótesis; lo que no es optimización.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Estadísticas del optimizador en detalle → Semana 13, Día 2.
  - Lectura detallada de planes de ejecución → Semana 13, Día 3.
  - Parámetros de memoria (`work_mem`, `shared_buffers`) → Semana 15.
  - Monitoreo, AWR y ASH en profundidad → Semanas 22 y 23.
  - CBO de Oracle por dentro → Semana 32; índices avanzados (GIN, BRIN, bitmap) → Semana 35.
  - Planificadores, hints, `pg_hint_plan` y SQL Plan Management → Semanas 36 y 37.
  - Benchmarking → Semana 38.

---

## Sección teórica

1. Describe los siete pasos del método de optimización. ¿Por qué el objetivo debe fijarse antes de empezar?

2. Explica la diferencia entre ordenar las sentencias por tiempo total y por tiempo medio. ¿Qué perspectiva corresponde a cada tipo de problema?

3. ¿Por qué las lecturas lógicas son la métrica más estable para comparar versiones de una sentencia? ¿Qué indica la relación entre lecturas lógicas y filas devueltas?

4. Explica cómo elige un plan el optimizador basado en costes. ¿Por qué la mayoría de los planes malos se deben a la cardinalidad?

5. Explica el orden de las columnas en un índice compuesto y para qué predicados sirve el índice `(a, b, c)`. ¿Qué es un índice de cobertura y qué requisito adicional tiene en PostgreSQL?

6. Compara el tratamiento de los NULL en los B-tree de cada motor. ¿Cómo se emula en Oracle un índice parcial?

7. ¿Qué es la sargabilidad? Enumera cuatro patrones que la impiden y su alternativa.

8. Explica por qué un recorrido completo puede ser la elección correcta aunque exista un índice. ¿Qué papel tiene la correlación o el *clustering factor*?

9. Explica el análisis del tiempo de respuesta: CPU frente a esperas. Indica la línea de acción para CPU dominante, E/S temporal, esperas de red y esperas de confirmación.

---

## Sección práctica

**Ejercicio 1. Priorizar.** Durante una hora se observan estas sentencias:

| Sentencia | Ejecuciones | Tiempo medio | Lecturas lógicas/ejecución | Filas/ejecución |
|---|---|---|---|---|
| A: informe | 2 | 35 s | 4.000.000 | 500 |
| B: búsqueda por email | 150.000 | 20 ms | 12.000 | 1 |
| C: alta de pedido | 40.000 | 3 ms | 15 | 1 |

a) Calcula el tiempo total de cada una y ordénalas para un problema de CPU saturada.
b) ¿Qué indica la relación lecturas/fila de B? ¿Qué sospechas?
c) El usuario del informe A se queja de que tarda. ¿Cambia la prioridad? Justifica.
d) ¿Qué objetivo medible fijarías para B?
e) ¿Por qué no basta con aumentar la caché para resolver B?

**Ejercicio 2. Sargabilidad.** Indica si el predicado puede usar un índice normal sobre la columna y propón la corrección:

a) `WHERE trunc(fecha_pedido) = DATE '2026-12-11'` (Oracle).
b) `WHERE codigo = 12345`, con `codigo VARCHAR2` (Oracle).
c) `WHERE lower(email) = 'ana@x.com'` (PostgreSQL).
d) `WHERE nombre LIKE '%perez%'`.
e) `WHERE total * 1.19 > 1000`.
f) `WHERE cliente_id = :x OR vendedor_id = :x`.

**Ejercicio 3. Diseño de índices.** Las consultas frecuentes sobre `pedido` son:
- Q1: `WHERE cliente_id = :c ORDER BY fecha DESC`
- Q2: `WHERE cliente_id = :c AND fecha >= :f`
- Q3: `WHERE estado = 'PENDIENTE'` (el 0,5 % de las filas)
- Q4: `WHERE estado = 'P' AND fecha > :f`

a) Propón un índice para Q1 y Q2 a la vez y justifica el orden.
b) Propón un índice para Q3 en cada motor.
c) Propón un índice para Q4 y justifica el orden.
d) Existe también un índice `(cliente_id)`. ¿Qué harías con él y cómo lo comprobarías sin riesgo en cada motor?
e) ¿Qué coste tienen los índices y qué revisarías antes de eliminar uno "no usado"?

**Ejercicio 4. Del síntoma a la causa.** Indica la causa probable y cómo la comprobarías:

a) Una sentencia que iba bien empieza a ir mal sin cambios de código.
b) Una sentencia tarda mucho con pocas lecturas lógicas.
c) `pg_stat_statements` muestra muchos bloques temporales en una sentencia.
d) Una pantalla tarda 4 s, pero ninguna sentencia supera los 10 ms.
e) Un informe con `SELECT DISTINCT` sobre una unión tarda mucho.
f) `NOT IN` con una subconsulta da resultados inesperados.

**Ejercicio 5. Herramientas y licencias.** Analiza:

a) ¿Qué fuentes usarías en PostgreSQL para localizar sentencias costosas y obtener sus planes? ¿Cómo se construye el histórico?
b) ¿Qué fuentes de Oracle requieren el Diagnostics Pack o el Tuning Pack? ¿Qué alternativas gratuitas hay?
c) ¿Cómo probarías si un índice se usaría antes de crearlo en cada motor?
d) ¿Para qué sirven `SET enable_seqscan = off` o las indicaciones en Oracle durante una prueba, y por qué no son una solución permanente?
e) ¿Cómo evitas que la caché distorsione la comparación de tiempos?
f) Explica por qué cambiar un parámetro global del optimizador no es optimización.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Definir → medir → localizar → entender → corregir → verificar → prevenir. Sin objetivo no hay criterio para parar. |
| T2 | Por tiempo total se ve el consumo de recursos (una sentencia rápida y frecuente puede dominar); por tiempo medio, las lentas. Capacidad → total; tiempo de respuesta → las sentencias de esa operación. |
| T3 | No dependen del estado de la caché. Muchas lecturas por fila (más allá de 3–5 en una búsqueda por clave) indican un problema de acceso. |
| T4 | Genera alternativas, estima la cardinalidad con estadísticas y supuestos, calcula el coste y elige el menor. Con una cardinalidad errónea, el coste y la elección también lo son. |
| T5 | Igualdad primero, luego rango u orden. Sirve para a; a,b; a,b,c (no b o c solos, salvo skip scan). Cobertura: sin acceder a la tabla; en PG, index-only scan con el mapa de visibilidad al día (INCLUDE). |
| T6 | PG indexa los NULL; Oracle no indexa las entradas con toda la clave NULL (compuesto con constante). Parcial: índice de función con CASE que devuelve NULL para las filas excluidas. |
| T7 | Que el predicado pueda acotar el índice. Función sobre la columna (rango o índice de expresión), aritmética (despejar), conversión implícita (tipos coherentes), comodín inicial (trigramas), OR (UNION ALL), negaciones. |
| T8 | Con poca selectividad, los accesos aleatorios superan la lectura secuencial. La correlación determina cuántas páginas distintas hay que visitar. |
| T9 | Tiempo = CPU + esperas: actuar sobre el componente dominante. CPU: mejor plan o menos ejecuciones; temporal: memoria o menos filas; red: lotes, fetch, menos llamadas; confirmaciones: agrupar commits o almacenamiento. |
| P1 | a) A 70 s, B 3.000 s, C 120 s → B, C, A. b) 12.000 lecturas por una fila: falta índice o no es utilizable (función o conversión). c) Sí: para tiempo de respuesta se analiza su operación. d) Por ejemplo, < 2 ms y < 10 lecturas por ejecución. e) Las lecturas lógicas siguen consumiendo CPU. |
| P2 | a) No: rango `>= d AND < d+1` o índice de función. b) No (TO_NUMBER en la columna): comparar con un literal de texto. c) No: índice sobre `lower(email)`. d) No: pg_trgm u Oracle Text. e) No: `total > 1000/1.19`. f) Limitado: índices en ambas columnas (bitmap / OR expansion) o UNION ALL. |
| P3 | a) `(cliente_id, fecha)`: igualdad y luego orden o rango. b) PG: parcial `WHERE estado='PENDIENTE'`; Oracle: función CASE. c) `(estado, fecha)`. d) Es redundante: eliminarlo tras hacerlo invisible (Oracle) o tras revisar idx_scan (PG). e) Escrituras, espacio y mantenimiento; revisar un periodo representativo, incluido el cierre de mes (`idx_scan`, `DBA_INDEX_USAGE`). |
| P4 | a) Cambio de plan: comparar planes (`DBA_HIST_SQL_PLAN`, auto_explain). b) Esperas: eventos de espera. c) Spill: memoria de trabajo o menos volumen. d) N+1: `calls`, unir o usar IN. e) Unión mal planteada: EXISTS. f) NULL en la subconsulta: NOT EXISTS. |
| P5 | a) `pg_stat_statements`, `auto_explain`, `log_min_duration_statement`, EXPLAIN (ANALYZE, BUFFERS); instantáneas periódicas. b) ASH, AWR, ADDM, SQL Monitor y asesores; Statspack, V$SQL, modelo de tiempo, 10046/tkprof, DISPLAY_CURSOR. c) hypopg; índice invisible. d) Comparar estrategias; son globales o rígidas y no se adaptan. e) Comparar lecturas lógicas y ejecutar varias veces, o considerar la caché fría. f) Afecta a todas las sentencias: arregla una y estropea otras. |

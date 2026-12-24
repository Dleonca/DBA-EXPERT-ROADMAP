# Examen diario — Semana 36, Día 1: Query Planner

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 36, Día 1: *Query Planner*), `FUNDAMENTALS/S36D1_QUERY_PLANNER.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Fases del planificador y transformaciones previas.
  - Clases de equivalencia.
  - Caminos, *pathkeys* y dominancia.
  - Búsqueda del orden de uniones, límites y GEQO.
  - Modelo de costes; coste de arranque y `LIMIT`.
  - Paralelismo (visión general).
  - Planes genéricos y personalizados.
  - Formas de influir en el planificador.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Lectura detallada de `EXPLAIN ANALYZE` → Semana 36, Día 2; métodos de unión → Día 3; cálculo de cardinalidad → Día 4; estadísticas → Día 5.
  - Optimización en Oracle → Semana 37; pruebas de carga → Semana 38.
  - Particionamiento → Semana 68.
  - Índices (Semana 35) y planes básicos (Semana 13) se dan por conocidos.

---

## Sección teórica

1. Ordena y explica las fases por las que pasa una consulta desde el árbol reescrito hasta el plan.

2. ¿Qué es el aplanamiento de subconsultas y por qué amplía las opciones del planificador? ¿Qué lo impide?

3. ¿Qué es una clase de equivalencia? Da un ejemplo de condición deducida.

4. ¿Cuándo puede eliminarse por completo un `LEFT JOIN`?

5. ¿Por qué el planificador conserva a veces un camino más caro que otro?

6. ¿Cómo evita la programación dinámica evaluar todos los órdenes posibles? ¿Cuándo entra GEQO y qué riesgo añade?

7. ¿Qué diferencia hay entre coste de arranque y coste total? ¿Cuándo importa cada uno?

8. ¿Qué representan `random_page_cost` y `effective_cache_size`? ¿Reserva memoria el segundo?

9. ¿Por qué `enable_seqscan = off` es una herramienta de diagnóstico y no una solución?

---

## Sección práctica

**Ejercicio 1. Predecir transformaciones.** Indica qué hará el planificador antes de buscar uniones:

a) `FROM pedido p LEFT JOIN cliente c ON c.id = p.cliente_id WHERE c.region = 'NORTE'`.
b) `SELECT p.id FROM pedido p LEFT JOIN cliente c ON c.id = p.cliente_id`, con `c.id` clave primaria.
c) `WHERE EXISTS (SELECT 1 FROM linea l WHERE l.pedido_id = p.id)`.
d) `WITH x AS (SELECT * FROM pedido) SELECT * FROM x WHERE id = 5`, y la misma con `MATERIALIZED`.
e) `p.cliente_id = c.id AND c.id = 42`, con índice en `pedido(cliente_id)`.
f) Una subconsulta del `FROM` con `LIMIT 100`.

**Ejercicio 2. Dominancia de caminos.** Para una relación existen estos caminos, con las mismas filas y sin parametrizar:

| Camino | Arranque | Total | Orden |
| --- | --- | --- | --- |
| A | 0 | 1.000 | ninguno |
| B | 0,5 | 1.200 | `fecha` |
| C | 900 | 1.300 | ninguno |
| D | 5 | 1.500 | `fecha` |

a) ¿Cuáles se descartan y por qué?
b) ¿Cuál gana si no se pide ningún orden?
c) ¿Cuál gana con `ORDER BY fecha`, si ordenar cuesta 300?
d) ¿Y si ordenar costase 100?
e) ¿Cuál favorecería `ORDER BY fecha LIMIT 5`?

**Ejercicio 3. Calcular costes.** Una tabla tiene 100.000 páginas y 8 millones de filas; la consulta tiene una condición. Se usan los parámetros por defecto.

a) Calcula el coste aproximado del recorrido secuencial sin paralelismo.
b) ¿Qué parte es E/S y cuál CPU?
c) Un camino por índice ordenado cuesta 400.000 en total, con arranque 0,5 y 20.000 filas estimadas. ¿Cuánto cuesta con `LIMIT 10`?
d) Otro camino filtra y ordena por 9.000, casi todo de arranque. ¿Cuál elige con `LIMIT 10`?
e) Las filas buscadas están todas al final del índice. ¿Qué ocurrirá en realidad?

**Ejercicio 4. Un plan que cambia solo.** Una consulta estable durante meses pasa de 30 ms a 25 s un martes. No hubo despliegue ni cambio de parámetros. La aplicación usa sentencias preparadas y el valor consultado concentra el 60 % de las filas en un solo cliente.

a) Enumera cuatro causas posibles por las que cambia un plan sin que nadie lo toque.
b) ¿Cómo comprobarías si se usa un plan genérico?
c) Explica la heurística de las cinco ejecuciones.
d) Propón una corrección acotada, no global.
e) ¿Cómo verías el plan genérico sin ejecutar la consulta en la versión 16 o posterior?

**Ejercicio 5. Valorar decisiones.** Argumenta:

a) "La consulta tiene 18 tablas y tarda 4 s en planificar y 50 ms en ejecutar. Necesita más índices."
b) "Pongamos `random_page_cost = 1.1` porque arregla la consulta del informe."
c) "Subamos `join_collapse_limit` a 30 en toda la instancia."
d) "Desactivemos `enable_nestloop` en producción."
e) "En PostgreSQL basta con fijar el plan como en Oracle."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Preprocesamiento, caminos por relación, orden de uniones, niveles superiores y conversión del más barato en plan. |
| T2 | Integra las tablas internas en la búsqueda de uniones. Lo impiden agregación, `LIMIT`, ventanas o CTE materializadas. |
| T3 | Expresiones que deben ser iguales. Si `a = b` y `b = 5`, se deduce `a = 5`. |
| T4 | No se usan sus columnas y la clave de unión es única: no altera el número de filas. |
| T5 | Porque aporta un orden útil o un arranque menor que puede compensar más arriba. |
| T6 | Construye por niveles, conserva solo los caminos no dominados y evita productos cartesianos. GEQO, desde `geqo_threshold` (12): búsqueda no exhaustiva y planes variables. |
| T7 | Hasta la primera fila y hasta la última. El total en consultas completas; el de arranque con `LIMIT` o cursores. |
| T8 | Coste relativo de la lectura aleatoria y estimación de la caché disponible. No reserva nada. |
| T9 | Muestra la alternativa y su coste real; penaliza un método para todas las consultas sin corregir la causa. |
| P1 | a) La condición rechaza `NULL`: pasa a unión interna. b) Elimina la unión. c) Semi unión. d) Se integra y usa el índice; materializada, lee toda la tabla antes de filtrar. e) Deduce `p.cliente_id = 42` y puede usar el índice. f) No se aplana: se planifica aparte. |
| P2 | a) C, dominado por A; D, dominado por B. b) A. c) B: 1.200 frente a 1.300. d) A con ordenación: 1.100. e) B: arranque bajo y orden ya disponible. |
| P3 | a) 100.000 + 8.000.000 × 0,0125 = 200.000. b) Mitad y mitad. c) ≈ 200,5. d) El índice ordenado. e) Leerá casi todo el índice antes de reunir 10 filas: plan muy lento. |
| P4 | a) `ANALYZE` automático, crecimiento, paso a plan genérico, valores fuera del histograma, GEQO. b) `generic_plans` y `custom_plans` en `pg_prepared_statements` desde la sesión, o `auto_explain` con `$1` en el plan. c) Cinco personalizados; después compara el coste medio con el genérico. d) `plan_cache_mode = force_custom_plan` para el usuario o la función. e) `EXPLAIN (GENERIC_PLAN)`. |
| P5 | a) No: el coste está en planificar; simplificar, dividir o reutilizar el plan. b) El valor puede ser correcto para SSD, pero se decide por el hardware y se valida con toda la carga. c) Crecimiento exponencial de la planificación: solo en la sesión o consulta que lo necesite. d) No: perjudica las búsquedas por clave; corregir la estimación. e) No hay mecanismo nativo: estadísticas, reescritura o `pg_hint_plan` como último recurso. |

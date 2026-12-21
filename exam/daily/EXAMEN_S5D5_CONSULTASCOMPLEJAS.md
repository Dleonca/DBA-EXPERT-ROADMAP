# Examen diario — Semana 5, Día 5: Consultas complejas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 5, Día 5: *Consultas complejas*), `FUNDAMENTALS/S5D5_CONSULTAS_COMPLEJAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de corrección SQL y diagnóstico introductorio):**
  - Orden lógico de procesamiento de un `SELECT`; granularidad; reglas de `GROUP BY` y dependencia funcional.
  - Agregados y NULL; expresiones `CASE`; predicados *sargable*.
  - Ciclo de vida de una consulta compleja.
  - Variables de enlace y caché de planes (soft y hard parse, bind peeking, Adaptive Cursor Sharing; planes personalizados y genéricos, `plan_cache_mode`), a nivel introductorio.
  - Componentes de diagnóstico y licenciamiento de los packs de Oracle.
  - Ejecución de `GROUP BY` (hash, ordenación); `GROUPING SETS`, `ROLLUP` y `CUBE` con `GROUPING()`.
  - Agregación condicional (`FILTER`, `CASE`); pivotado y sus límites; paginación por desplazamiento frente a por clave.
  - Límites del optimizador y propagación de errores de estimación.
  - Metodología de construcción; `DISTINCT` como síntoma; determinismo; patrones de ORM; consultas complejas en OLTP; funciones de agregado útiles.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Funciones de ventana y analíticas → Semana 6, Días 1 y 2.
  - Consultas recursivas → Semana 6, Día 3; vistas y vistas materializadas → Semana 6, Días 4 y 5.
  - SQL dinámico → Semana 12, Día 3.
  - SQL tuning, estadísticas y planes → Semana 13; Semanas 32, 36 y 37.
  - `pg_stat_statements` y monitoreo → Semana 22; AWR y ASH → Semana 23.
  - Cursor sharing en profundidad → Semana 32, Día 4.
  - Diseño de índices (de expresión, trigramas) → Semana 35.
  - SQL Plan Baselines y SQL Profiles → Semana 37.
  - PgBouncer → Semana 50; réplicas de lectura → Semanas 44 y 47.
  - No se pide escribir consultas completas.

---

## Sección teórica

1. Describe el orden lógico de procesamiento de un `SELECT`. Explica, a partir de él, por qué un alias del `SELECT` no puede usarse en el `WHERE`, por qué el `WHERE` no admite agregados y por qué el `ORDER BY` sí admite alias.

2. ¿Qué es la **granularidad** de un resultado? ¿Cómo la modifican un join y un `GROUP BY`? ¿Por qué es el concepto más importante para escribir consultas complejas correctas?

3. Explica las reglas de `GROUP BY` y la diferencia entre motores respecto a la dependencia funcional por clave primaria.

4. Explica el comportamiento de los agregados ante NULL y ante un conjunto vacío. ¿Por qué `AVG(col)` puede dar un resultado incorrecto? ¿Cómo agrupa `GROUP BY` los NULL?

5. ¿Qué es un predicado *sargable*? Pon tres ejemplos de predicados no aprovechables y su alternativa.

6. Compara la caché de planes de Oracle (compartida, soft y hard parse, bind peeking, Adaptive Cursor Sharing) con la de PostgreSQL (por sesión, planes personalizados y genéricos). ¿Qué es la sensibilidad a los parámetros?

7. Explica `GROUPING SETS`, `ROLLUP` y `CUBE`. ¿Cómo se distingue un NULL de subtotal de un NULL real? ¿Qué ventaja tienen frente a un `UNION ALL` de consultas agregadas?

8. Compara la paginación por desplazamiento y la paginación por clave en coste, estabilidad y requisitos.

9. Explica cómo se propaga un error de estimación en un plan de muchos pasos y dónde debe buscarse la causa.

---

## Sección práctica

**Ejercicio 1. Corrección de consultas.** Explica el error o el comportamiento de cada fragmento:

a) `SELECT precio * cantidad AS importe FROM linea WHERE importe > 100;`
b) `SELECT cliente_id FROM pedido WHERE SUM(total) > 1000 GROUP BY cliente_id;`
c) `SELECT c.cliente_id, c.nombre, SUM(p.total) FROM cliente c JOIN pedido p ON p.cliente_id = c.cliente_id GROUP BY c.cliente_id;` en PostgreSQL y en Oracle.
d) `CASE estado WHEN NULL THEN 'Sin estado' ELSE estado END`
e) `COUNT(CASE WHEN estado = 'ANULADO' THEN 1 ELSE 0 END)`

**Ejercicio 2. Reescribir predicados.** Propón una forma aprovechable por índices:

a) `WHERE EXTRACT(YEAR FROM fecha) = 2026`
b) `WHERE precio * 1.19 > 100`
c) En Oracle, `WHERE documento = 12345678` con `documento VARCHAR2`.
d) `WHERE COALESCE(fecha_baja, DATE '9999-12-31') > SYSDATE`
e) `WHERE UPPER(correo) = 'X@Y.COM'`

**Ejercicio 3. Construir un informe por pasos.** Se pide un informe con "una fila por cliente y mes de 2026 con el número de pedidos, el número de pedidos anulados, el total facturado y el total pagado", donde los pedidos y los pagos son relaciones uno a muchos desde el cliente.

a) Define el grano del resultado y el de cada fuente.
b) Describe los pasos de construcción según la metodología del material y cómo evitarías la trampa del abismo.
c) Indica cómo calcularías en un solo recorrido los pedidos y los anulados en cada motor.
d) Describe las verificaciones que harías en cada paso.
e) Se pide añadir subtotales por cliente y un total general. ¿Qué construcción usarías?

**Ejercicio 4. Diagnóstico de problemas.** Indica la causa probable y la corrección:

a) Oracle: miles de hard parses por minuto y contención en la shared pool; la aplicación concatena los valores en el texto SQL.
b) PostgreSQL: una sentencia preparada funciona bien en sus primeras ejecuciones y luego se vuelve lenta para ciertos clientes con muchos pedidos.
c) Una pantalla de búsqueda con `WHERE (:cliente IS NULL OR cliente_id = :cliente) AND (:fecha IS NULL OR fecha >= :fecha)` es lenta.
d) La página 5.000 de un listado tarda 40 segundos y la primera tarda 50 ms.
e) Un listado paginado muestra filas repetidas y saltadas entre páginas.
f) `EXPLAIN ANALYZE` muestra un `Planning Time` mayor que el `Execution Time` en una consulta de 20 tablas.
g) Un ORM ejecuta una consulta para la lista de pedidos y luego una por cada pedido para traer el cliente.

**Ejercicio 5. Criterio profesional.** Analiza:

a) Una consulta usa `SELECT DISTINCT` para eliminar duplicados que "aparecieron". ¿Qué preguntas haría el DBA?
b) Un informe regulatorio usa `FETCH FIRST 100 ROWS ONLY` con `ORDER BY fecha` y hay muchas filas con la misma fecha. ¿Qué problema existe?
c) Se quiere un pivot con "una columna por cada producto existente". ¿Qué limitación tiene SQL en ambos motores y qué implica?
d) Un analista ejecuta un informe de 3 horas sobre el primario OLTP de PostgreSQL. ¿Qué efectos tiene y qué alternativas propone el material?
e) Un DBA usa Real-Time SQL Monitoring y AWR en una base Oracle sin verificar las licencias. ¿Qué riesgo asume?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `WITH` → `FROM` → `WHERE` → `GROUP BY` → `HAVING` → ventanas → `SELECT` → `DISTINCT` → conjuntos → `ORDER BY` → `LIMIT`. El `WHERE` es anterior al alias y a los grupos; el `ORDER BY` es posterior. |
| T2 | Qué representa cada fila. El join puede aumentarla y el `GROUP BY` la reduce. Mezclar granos infla totales y distorsiona promedios. |
| T3 | Cada expresión es columna de agrupación, agregado o constante. PG acepta columnas dependientes de la PK agrupada; Oracle da `ORA-00979`. |
| T4 | Los agregados ignoran NULL salvo `COUNT(*)`. Sobre vacío: `COUNT` = 0, el resto NULL. `AVG` divide entre no nulos. Todos los NULL forman un único grupo. |
| T5 | Compara la columna tal cual. Ejemplos: función sobre la fecha, aritmética, conversión implícita, comodín inicial, `COALESCE` sobre la columna, con su alternativa. |
| T6 | Oracle: library cache compartida, el soft parse reutiliza, el hard parse optimiza, peeking en el primer parse, ACS crea cursores hijos. PG: por sesión, 5 planes personalizados y luego genérico si no es mucho peor. Sensibilidad: un plan óptimo para un valor puede ser pésimo para otro (datos sesgados). |
| T7 | Conjuntos explícitos, jerárquicos o todas las combinaciones. `GROUPING()` vale 1 en subtotales. Un solo recorrido frente a varios. |
| T8 | Offset: el coste crece con la página y las páginas se desplazan con inserciones. Clave: coste constante con índice y estable, pero requiere orden único y no permite saltar a una página. |
| T9 | Cada paso usa la estimación del anterior: nested loops equivocados, desbordes a disco. Buscar el primer paso, desde las hojas, donde lo real se separa de lo estimado. |
| P1 | a) Alias en el `WHERE`: error. b) Agregado en el `WHERE`: usar `HAVING`. c) PG lo acepta por dependencia funcional; Oracle da `ORA-00979`. d) `WHEN NULL` nunca se cumple: usar `WHEN estado IS NULL`. e) Cuenta todas las filas: quitar el `ELSE 0`. |
| P2 | a) Rango `>= 2026-01-01 AND < 2027-01-01`. b) `precio > 100/1.19`. c) Literal `'12345678'`. d) `fecha_baja IS NULL OR fecha_baja > SYSDATE`. e) Índice de expresión o collation insensible a mayúsculas. |
| P3 | a) Grano cliente-mes; pedido y pago con sus propios granos. b) Filtrar 2026, agregar pedidos y pagos por cliente-mes por separado y unir resultados del mismo grano. c) `FILTER` en PG; `CASE` sin `ELSE` en ambos. d) `COUNT(*)` frente a `COUNT(DISTINCT clave)`, totales de control, casos de NULL y vacíos. e) `ROLLUP`/`GROUPING SETS` con `GROUPING()`. |
| P4 | a) Literales: usar variables de enlace (`CURSOR_SHARING` como paliativo). b) Cambio a plan genérico con datos sesgados: `plan_cache_mode`. c) Filtros opcionales: SQL dinámico con solo los filtros presentes. d) Offset profundo: paginación por clave. e) Inserciones entre páginas u orden no determinista: clave de desempate o paginación por clave. f) Optimización costosa (límites de colapso o GEQO): simplificar o revisar el diseño. g) N+1: carga anticipada con join o `IN`. |
| P5 | a) ¿Por qué hay duplicados? Semi-join en lugar de join; join innecesario; error de grano. b) No determinismo con empates: completar el `ORDER BY`. c) Las columnas deben conocerse al analizar: SQL dinámico. d) Instantánea antigua que bloquea VACUUM y compite por recursos: réplica, ventana, almacén de datos o límites. e) Incumplimiento contractual (Diagnostics y Tuning Pack). |

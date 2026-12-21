# Examen diario — Semana 5, Día 3: EXISTS y operadores

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 5, Día 3: *EXISTS y operadores*), `FUNDAMENTALS/S5D3_EXISTS_OPERADORES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de semántica SQL y traducción por el optimizador):**
  - Lógica de tres valores y tablas de verdad; qué conservan `WHERE` y `CHECK`.
  - `EXISTS`/`NOT EXISTS`; `IN`/`NOT IN` y la trampa del NULL; `ANY`/`SOME`/`ALL` y el conjunto vacío.
  - Operadores de conjunto y su soporte por motor (`MINUS`, `EXCEPT` desde 21c).
  - NULL igual a NULL en operadores de conjunto; comparación segura ante NULL.
  - Traducción a semi-join y anti-join; anti-join consciente de NULL en Oracle frente a `SubPlan`/`hashed SubPlan` en PostgreSQL.
  - Listas `IN` literales (arreglo, `INLIST ITERATOR`, límite de 1.000); operadores de conjunto en el plan.
  - `IN` frente a `EXISTS`; las cuatro formas de un anti-join.
  - Evaluación de `ALL`/`ANY` con desigualdad; eliminación de duplicados; precedencia de operadores de conjunto.
  - Cuándo `NOT IN` es seguro; `LIMIT` dentro de `EXISTS`; `COUNT(*) > 0`; índices de apoyo; NULL a la izquierda; arreglos como parámetro.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - CTE → Semana 5, Día 4; consultas complejas → Semana 5, Día 5.
  - Funciones de ventana → Semana 6.
  - PL/SQL, PL/pgSQL y colecciones → Semanas 7, 8 y 12.
  - Planes de ejecución y caché de cursores en profundidad → Semanas 13, 32 y 36.
  - Parámetros de memoria → Semana 15.
  - Diseño de índices → Semana 35.
  - No se pide ejecutar consultas.

---

## Sección teórica

1. Explica la lógica de tres valores. ¿Por qué `NOT UNKNOWN` sigue siendo `UNKNOWN`? ¿Qué filas conservan `WHERE` y `HAVING`, y cuáles rechaza `CHECK`?

2. Explica las propiedades de `EXISTS`. ¿Por qué nunca devuelve desconocido y por qué `NOT EXISTS` es seguro ante NULL? ¿Importa la lista del `SELECT` de la subconsulta?

3. Usando la expansión en `OR` y en `AND`, explica por qué `x IN (1, 2, NULL)` no causa problemas en el `WHERE` y por qué `x NOT IN (1, 2, NULL)` nunca es verdadero.

4. Explica el comportamiento de `ANY` y `ALL` con un conjunto vacío. ¿Por qué `<> ANY` no equivale a `NOT IN`?

5. Explica por qué los operadores de conjunto, `DISTINCT` y `GROUP BY` tratan dos NULL como iguales, mientras que `=` e `IN` no. ¿Qué operadores ofrecen comparación segura ante NULL en cada motor?

6. Compara cómo trata cada motor `NOT IN (subconsulta)`: anti-join consciente de NULL en Oracle frente a `hashed SubPlan`/`SubPlan` en PostgreSQL. ¿Por qué en PostgreSQL se recomienda siempre `NOT EXISTS`?

7. ¿Es cierto que "`EXISTS` es más rápido que `IN`"? Explica qué hacen los optimizadores modernos y qué diferencias reales existen entre ambos.

8. Explica la diferencia de precedencia de los operadores de conjunto entre el estándar/PostgreSQL y Oracle. ¿Qué práctica la neutraliza?

9. ¿Por qué `UNION` puede costar mucho más que `UNION ALL`? ¿Cuándo debe usarse `UNION ALL`?

---

## Sección práctica

**Ejercicio 1. Evaluar resultados con NULL.** Indica el resultado (TRUE, FALSE o UNKNOWN) y si la fila pasaría el `WHERE`:

a) `5 IN (1, 2, NULL)`
b) `1 IN (1, 2, NULL)`
c) `5 NOT IN (1, 2, NULL)`
d) `NULL NOT IN (1, 2)`
e) `NULL NOT IN (subconsulta vacía)`
f) `5 > ALL (subconsulta vacía)`
g) `5 > ANY (subconsulta vacía)`
h) `3 <> ANY (1, 2)`

**Ejercicio 2. Las cuatro formas de un anti-join.** Se buscan "clientes sin pedidos" y `pedido.cliente_id` admite NULL; existe al menos un pedido con `cliente_id` NULL.

a) Indica el resultado de `NOT EXISTS`, `LEFT JOIN ... IS NULL`, `NOT IN` y `EXCEPT`/`MINUS`.
b) ¿Sobre qué columna debe comprobarse el `IS NULL` en la forma `LEFT JOIN` y por qué?
c) ¿Qué plan cabe esperar de `NOT IN` en cada motor?
d) Un cliente tiene `cliente_id` NULL. ¿Lo incluye `NOT EXISTS`? ¿Y `NOT IN`?

**Ejercicio 3. Trampas de `ALL` y equivalencias.** Para `WHERE precio > ALL (SELECT precio FROM producto WHERE categoria = 'X')`:

a) ¿Qué devuelve si la categoría X no tiene productos?
b) ¿Qué devuelve la versión `precio > (SELECT MAX(precio) ...)` en ese caso?
c) ¿Qué ocurre si algún producto de la categoría X tiene precio NULL?
d) ¿Cuándo puede Oracle transformar `> ALL` en `> MAX` de forma segura?

**Ejercicio 4. Diagnóstico de rendimiento.** Explica la causa según el material y propón la corrección:

a) PostgreSQL: un `NOT IN` contra una subconsulta de 30 millones de filas tarda horas; el plan muestra `SubPlan`.
b) Oracle: una aplicación construye `IN` con 1.500 valores y falla con `ORA-01795`.
c) Una aplicación genera listas `IN` de tamaño variable y la shared pool de Oracle se llena de cursores casi idénticos. ¿Qué alternativa existe en PostgreSQL y en Oracle?
d) `WHERE (SELECT COUNT(*) FROM pedido p WHERE p.cliente_id = c.cliente_id) > 0`.
e) Un desarrollador añade `LIMIT 1` dentro de un `EXISTS` en PostgreSQL "para acelerarlo".
f) `UNION` entre las ventas de 2025 y las de 2026, de 10 millones de filas cada una.

**Ejercicio 5. Operadores de conjunto en la práctica.** Analiza:

a) La consulta `A UNION B INTERSECT C` se migra de Oracle a PostgreSQL. ¿Puede cambiar el resultado? ¿Cómo se evita?
b) Comparar dos tablas completas de clientes entre producción y pruebas. Describe la forma con operadores de conjunto y la alternativa con join.
c) Detectar si alguna columna de una fila cambió entre dos versiones cuando las columnas admiten NULL. ¿Qué operador usarías en cada motor?
d) `EXCEPT` en Oracle 19c. ¿Qué ocurre y qué se usa en su lugar?
e) Se necesita ordenar el resultado de un `UNION ALL`. ¿Dónde va el `ORDER BY` y qué nombres de columna pueden usarse?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | TRUE, FALSE y UNKNOWN con sus tablas de verdad. Negar lo desconocido sigue siendo desconocido. `WHERE`/`HAVING` solo conservan TRUE; `CHECK` solo rechaza FALSE. |
| T2 | Solo importa si hay filas; una fila con todo NULL cuenta. Nunca es UNKNOWN, así que la negación es segura. La lista del `SELECT` es irrelevante (`SELECT 1` por convención). |
| T3 | `IN` es un `OR`: FALSE o UNKNOWN descartan por igual. `NOT IN` es un `AND`: un término UNKNOWN impide llegar a TRUE, y la consulta no devuelve filas. |
| T4 | `ANY` sobre vacío es FALSE; `ALL` sobre vacío es TRUE. `<> ANY` = "distinto de alguno", casi siempre verdadero. |
| T5 | Semántica de "no distinto" para identificar duplicados. `IS [NOT] DISTINCT FROM` (PG; Oracle 23ai según versión), `DECODE`, `OR … IS NULL`. |
| T6 | Oracle: `ANTI NA`/`ANTI SNA` respetan las cuatro reglas. PG no lo transforma: con `hashed SubPlan` si cabe en `work_mem`, si no `SubPlan` por fila, catastrófico. Además del riesgo semántico. |
| T7 | Ambos se transforman en semi-joins equivalentes con el mismo rendimiento. Diferencias: condiciones arbitrarias, legibilidad y, sobre todo, la negación. |
| T8 | Estándar/PG: `INTERSECT` tiene más precedencia. Oracle: igual precedencia, de izquierda a derecha. Usar paréntesis. |
| T9 | Elimina duplicados por hash u ordenación de todas las filas, con memoria y temporal. Usar `UNION ALL` cuando los duplicados son imposibles (ramas disjuntas). |
| P1 | a) UNKNOWN, no pasa. b) TRUE. c) UNKNOWN, no pasa. d) UNKNOWN. e) TRUE. f) TRUE. g) FALSE. h) TRUE. |
| P2 | a) `NOT EXISTS` y `LEFT JOIN` correctos; `NOT IN` vacío; `EXCEPT` correcto para las claves. b) Sobre una columna NOT NULL de la tabla derecha (la PK) para no confundir filas. c) PG: `SubPlan`/`hashed SubPlan`; Oracle: anti-join NA. d) `NOT EXISTS` lo incluye; `NOT IN` lo excluye. |
| P3 | a) Todos los productos. b) Ninguno (MAX es NULL). c) UNKNOWN para las filas que no fallen por FALSE: resultado vacío o reducido. d) Cuando garantiza que no hay NULL y que el conjunto no está vacío. |
| P4 | a) `NOT IN` sin anti-join: usar `NOT EXISTS`. b) Límite de 1.000: tabla temporal, colección o dividir la lista. c) Una sentencia por tamaño: arreglo `= ANY($1)` en PG, colección con `TABLE()` en Oracle. d) Contar es innecesario: `EXISTS`. e) Impide el semi-join: quitarlo. f) Ramas disjuntas: `UNION ALL`. |
| P5 | a) Sí, por la precedencia: usar paréntesis. b) `(A EXCEPT B) UNION ALL (B EXCEPT A)` o `FULL OUTER JOIN`. c) `IS DISTINCT FROM` / `DECODE` u `OR … IS NULL`. d) No existe antes de 21c: `MINUS`. e) Una vez, al final; nombres de la primera consulta o posición. |

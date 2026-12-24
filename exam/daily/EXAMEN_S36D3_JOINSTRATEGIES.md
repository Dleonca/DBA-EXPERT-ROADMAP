# Examen diario — Semana 36, Día 3: Join strategies

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 36, Día 3: *Join strategies*), `FUNDAMENTALS/S36D3_JOIN_STRATEGIES.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Bucles anidados: parametrizados, `Materialize` y `Memoize`.
  - *Hash join*: construcción, sondeo, cubos, lotes y sesgo; *Parallel Hash*.
  - *Merge join*: orden, duplicados y ventajas.
  - Semi uniones, anti uniones y unicidad del interior.
  - Uniones externas y uniones por particiones (visión general).
  - Coste y sensibilidad de cada método; método de diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Cálculo de cardinalidad → Semana 36, Día 4; estadísticas → Día 5.
  - Planes adaptativos en Oracle → Semana 37.
  - OLAP → Semana 66; particionamiento → Semana 68.
  - Planificador (Semana 36, Día 1) y lectura de planes (Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es un bucle anidado parametrizado y por qué es tan sensible a las filas exteriores?

2. ¿Qué hacen `Materialize` y `Memoize`? ¿En qué se diferencian?

3. Describe las dos fases de un *hash join*. ¿Qué lado conviene para construir?

4. ¿Qué ocurre cuando la tabla *hash* no cabe en memoria?

5. ¿Por qué duplicar los lotes no ayuda si una clave se repite millones de veces?

6. ¿Cuándo es preferible un *merge join* aunque no sea el más rápido de forma aislada?

7. ¿Qué condiciones de unión admite cada método?

8. ¿En qué se diferencia una semi unión de una unión interna? ¿Qué es `Inner Unique`?

9. ¿Por qué `NOT IN` puede ser mucho peor que `NOT EXISTS`, y no siempre equivalente?

---

## Sección práctica

**Ejercicio 1. Elegir método.** Indica el método esperado y por qué:

a) 20 pedidos de un cliente con sus líneas; índice en `linea(pedido_id)`.
b) 40 millones de líneas con 300.000 productos, sin filtros.
c) Dos tablas de 200 millones de filas, ambas con índice por la clave de unión, y `ORDER BY` por esa clave.
d) `ON e.momento BETWEEN t.inicio AND t.fin`.
e) `FULL JOIN` por igualdad.
f) Los primeros 10 resultados de una unión, ordenados por el índice exterior.

**Ejercicio 2. Punto de equilibrio.** Cada búsqueda en el interior cuesta 0,05 ms. El *hash join* equivalente tarda 3 s con independencia de las filas exteriores.

a) Calcula el tiempo del bucle anidado con 500 filas exteriores y con 400.000.
b) ¿A partir de cuántas filas compensa el *hash join*?
c) El planificador estimó 500 y llegaron 400.000. ¿Qué se observará en el plan?
d) ¿Qué método tolera mejor un error de estimación? ¿Por qué?
e) ¿Cuál es la corrección de fondo?

**Ejercicio 3. Memoria del *hash*.** El lado de construcción tiene 4 millones de filas de unos 100 bytes en memoria. `work_mem = 32MB` y `hash_mem_multiplier = 2`.

a) ¿Cuánta memoria hay disponible para la tabla *hash*?
b) ¿Cuántos lotes estimas?
c) ¿Qué verás en el plan y en los archivos temporales?
d) ¿Con qué `work_mem` cabría en un solo lote? ¿Por qué no fijarlo globalmente con 300 conexiones?
e) Propón dos formas de reducir la memoria necesaria sin tocar parámetros.

**Ejercicio 4. *Memoize*.** El exterior tiene 1 millón de filas.

a) Si hay 2.000 claves distintas y todas caben en la caché, ¿cuántas búsquedas interiores se harán? ¿Qué porcentaje de aciertos?
b) ¿Y con 900.000 claves distintas?
c) Un plan muestra `Hits: 8000 Misses: 992000 Evictions: 960000`. Interprétalo.
d) ¿Qué estadística indujo el error?
e) ¿Cómo lo comprobarías y corregirías?

**Ejercicio 5. Diagnosticar.** Explica la causa y la corrección:

a) `Buckets: 131072 (originally 1024) Batches: 32 (originally 1)` tras una carga masiva.
b) Un bucle anidado con `Join Filter` y `Rows Removed by Join Filter: 900000000`.
c) `WHERE id NOT IN (SELECT cliente_id FROM pedido)` no devuelve filas y tarda una hora.
d) `LEFT JOIN linea l ON l.pedido_id = p.id WHERE l.estado = 'OK'` no conserva los pedidos sin líneas.
e) Un *merge join* gasta el 90 % del tiempo en dos `Sort` a disco.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Repite una búsqueda por índice por cada fila exterior: el coste es proporcional a ellas. |
| T2 | Guarda todo el interior para releerlo; guarda resultados por valor de clave y evita repetir búsquedas. |
| T3 | Construir con el interior y sondear con el exterior. El menor. |
| T4 | Se divide en lotes en archivos temporales y se procesa uno a uno. |
| T5 | Todas esas filas tienen el mismo *hash* y caen en el mismo lote. |
| T6 | Si el orden ya existe o lo aprovecha el nivel superior, o si la memoria es escasa. |
| T7 | Bucles anidados, cualquiera; *hash* y *merge*, igualdad (con *hash* o B-tree, respectivamente). |
| T8 | Devuelve la fila exterior una sola vez, al primer acierto. El interior tiene como máximo una coincidencia y se deja de buscar. |
| T9 | Con posibles `NULL` no se convierte en anti unión; y un solo `NULL` hace que no devuelva filas. |
| P1 | a) Bucle anidado con índice. b) *Hash*, construido con productos. c) *Merge*: orden disponible y reutilizado. d) Bucles anidados: no es igualdad. e) *Hash* o *merge*. f) Bucle anidado: arranque inmediato. |
| P2 | a) 25 ms y 20 s. b) 60.000. c) `loops=400000` en el interior y gran distancia entre filas estimadas y reales. d) *Hash*: su coste crece linealmente y con suavidad. e) Corregir la estimación del exterior. |
| P3 | a) 64 MB. b) ≈ 400 MB / 64 MB: 8 lotes (potencia de 2). c) `Batches: 8` y `temp read/written`. d) ≈ 200 MB o más, por la sobrecarga; cada operación de cada sesión puede usarla: agotaría la RAM. e) Filtrar antes, seleccionar menos columnas o construir con el lado menor. |
| P4 | a) 2.000; 99,8 %. b) Al menos 900.000; 10 % como máximo. c) La caché casi nunca acierta y desaloja: solo añade coste. d) `n_distinct` de la clave exterior. e) Compararlo con `COUNT(DISTINCT)`, corregirlo y repetir `ANALYZE`; `enable_memoize = off` para probar. |
| P5 | a) Estimación muy baja por estadísticas ausentes: `ANALYZE` tras la carga. b) Condición no usable en el acceso: índice, tipos o reescritura. c) `NULL` en la subconsulta y `SubPlan`: `NOT EXISTS`. d) El `WHERE` descarta los `NULL`: mover la condición al `ON`. e) Sin orden previo: índice que lo aporte, más memoria o *hash join*. |

# Examen diario — Semana 35, Día 1: B-tree avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 35, Día 1: *B-tree avanzado*), `FUNDAMENTALS/S35D1_BTREE_AVANZADO.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Búsqueda concurrente: *high key* y enlaces a la derecha.
  - Formato v4: TID como desempate y truncado de sufijos.
  - Inserción, puntos de división y deduplicación.
  - Unicidad y MVCC.
  - Clases y familias de operadores; intercalación.
  - Recorridos, `= ANY`, *skip scan*, orden y `NULL`.
  - `INCLUDE`, coste en el planificador y diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Índices parciales → Semana 35, Día 2; GIN, GiST, BRIN y hash → Día 3; índices Oracle → Día 4; diseño → Día 5.
  - Planificador y métodos de unión → Semana 36.
  - `REINDEX` (Semana 24, Día 2), borrado de páginas por `VACUUM` (Semana 30, Día 1) y HOT (Semana 28) se dan por conocidos.

---

## Sección teórica

1. ¿Qué papel tienen la *high key* y el enlace a la derecha en una búsqueda concurrente con una división?

2. ¿Qué ventajas aporta tratar el TID como última columna de la clave?

3. ¿Qué es el truncado de sufijos y por qué reduce la altura del árbol?

4. ¿Por qué las claves crecientes producen índices compactos en lugar de páginas al 50 %?

5. ¿Qué intenta PostgreSQL antes de dividir una hoja llena?

6. ¿Qué hace una inserción en un índice único cuando encuentra la misma clave insertada por una transacción en curso?

7. ¿Qué define una clase de operadores y para qué sirve `text_pattern_ops`?

8. ¿Qué diferencia hay entre añadir una columna a la clave y ponerla en `INCLUDE`?

9. ¿Por qué el planificador puede descartar un índice correcto? Explica el papel de la correlación.

---

## Sección práctica

**Ejercicio 1. Seguir una división.** Una sesión A busca la clave 7.200 y ha leído en la página interna que debe ir a la hoja H (claves 6.000–8.000). Antes de llegar, B inserta en H, que se divide en H (hasta 6.999) y H2.

a) ¿Cómo detecta A que la clave ya no está en H?
b) ¿Qué hace a continuación? ¿Vuelve a la raíz?
c) ¿Qué bloqueos mantenía A sobre la página padre?
d) ¿Encontraría A la clave si el padre aún no se hubiese actualizado?
e) ¿Por qué este diseño favorece la concurrencia?

**Ejercicio 2. Predecir el uso del índice.** Existe un índice `(a, b, c)` en una tabla de 50 millones de filas; `a` tiene 5 valores distintos. Indica cómo se usa en cada consulta:

a) `a = 2 AND b = 10 AND c > 5`.
b) `a = 2 AND b > 10 AND c = 5`.
c) `b = 10` en la versión 17 y en la 18.
d) `a = 2 ORDER BY b DESC, c DESC LIMIT 20`.
e) `a = 2 ORDER BY b, c DESC`.
f) `a IN (1, 3) AND b = 10` en la versión 17.

**Ejercicio 3. Unicidad concurrente.** Un índice único protege `usuarios(email)`. T1 inserta `ana@x` y no confirma. T2 inserta `ana@x`.

a) ¿Qué espera T2 y qué evento muestra?
b) ¿Qué ocurre si T1 confirma? ¿Y si revierte?
c) ¿Qué cambia si T2 usa `ON CONFLICT DO NOTHING`?
d) Se necesitan intercambiar dos valores únicos con un solo `UPDATE`. ¿Por qué puede fallar y cómo se resuelve?
e) Se pueden insertar dos filas con `email` nulo. ¿Por qué? ¿Cómo se impide en la 15+?

**Ejercicio 4. Diagnosticar.** Indica la causa probable y la acción:

a) `WHERE nombre LIKE 'Gar%'` no usa el índice sobre `nombre` en una base con intercalación `es_ES`.
b) Error al insertar una URL de 6.000 caracteres en una columna indexada.
c) Tras actualizar el sistema operativo, algunas búsquedas por texto no encuentran filas que existen.
d) Un índice creado en la versión 11 y conservado tras actualizar a la 17 ocupa el triple que otro equivalente recién creado, con muchos duplicados.
e) Un *index-only scan* muestra `Heap Fetches: 3800000`.

**Ejercicio 5. Coste y correlación.** Una tabla tiene 10 millones de filas en 200.000 páginas. Una consulta devuelve el 2 % de las filas.

a) ¿Cuántas filas son? ¿Cuántas páginas del *heap* leería, aproximadamente, con correlación 1?
b) ¿Cuántas visitas al *heap* haría con correlación 0 en un *index scan* simple?
c) ¿Por qué un *bitmap scan* mejora el caso b)?
d) ¿Dónde consultas la correlación?
e) ¿Cómo comprobarías el coste de la alternativa descartada sin cambiar la configuración de la instancia?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La *high key* indica el límite de la página; si la clave la supera, hubo una división y se sigue el enlace. |
| T2 | Todas las entradas son únicas y ordenadas: localización directa de una entrada concreta y mejor manejo de duplicados. |
| T3 | Las separadoras conservan solo lo necesario para distinguir: caben más por página interna. |
| T4 | En la hoja más a la derecha se deja la izquierda llena según el `fillfactor`. |
| T5 | Eliminar entradas muertas, borrado ascendente y deduplicación. |
| T6 | Espera a que esa transacción termine y vuelve a comprobar. |
| T7 | Operadores y funciones de apoyo para un tipo. Comparación byte a byte para `LIKE` con prefijo. |
| T8 | La clave sirve para buscar, ordenar y unicidad; `INCLUDE` solo evita visitar la tabla. |
| T9 | Con baja correlación cada fila puede exigir una página aleatoria: *bitmap* o secuencial resultan más baratos. |
| P1 | a) 7.200 supera la *high key*. b) Sigue el enlace derecho; no. c) Ninguno: bloquea una página a la vez. d) Sí. e) No hay que bloquear el camino completo. |
| P2 | a) Acota con las tres. b) Acota con `a` y `b`; `c` se evalúa dentro del índice sin acotar bien. c) 17: no acota (recorrido completo del índice o secuencial); 18: posible *skip scan*, con solo 5 valores. d) Recorrido inverso, sin ordenar, se detiene en 20. e) El orden no coincide: hace falta ordenar (al menos, ordenación incremental por `b`). f) Un solo recorrido que atiende ambos valores. |
| P3 | a) `Lock:transactionid` de T1. b) Error de duplicado; T2 inserta. c) La misma espera, pero termina sin error. d) Se comprueba fila a fila: restricción `DEFERRABLE`. e) Los `NULL` son distintos por defecto; `NULLS NOT DISTINCT`. |
| P4 | a) La intercalación no admite prefijos: índice con `text_pattern_ops`. b) Supera el tamaño máximo de entrada: hash o expresión `md5`. c) Cambió la biblioteca de intercalación: `amcheck` y `REINDEX`. d) Conserva el formato antiguo, sin deduplicación: `REINDEX CONCURRENTLY`. e) Mapa de visibilidad desactualizado: `VACUUM`. |
| P5 | a) 200.000 filas; ≈ 4.000 páginas. b) Hasta unas 200.000. c) Ordena los TID por página y visita cada una una sola vez. d) `pg_stats.correlation`. e) En una sesión de prueba, `SET enable_seqscan = off` y comparar los costes. |

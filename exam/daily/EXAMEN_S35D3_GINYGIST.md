# Examen diario — Semana 35, Día 3: GIN y GiST

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 35, Día 3: *GIN y GiST*), `FUNDAMENTALS/S35D3_GIN_GIST.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y elección):**
  - Capacidades de los métodos de acceso.
  - GIN: estructura, lista pendiente, clases de operadores y limitaciones.
  - GiST: predicados, solapamiento, KNN y restricciones de exclusión.
  - SP-GiST, BRIN y hash: idea, usos y límites.
  - Elección del método, coste de escritura y diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Índices Oracle → Semana 35, Día 4; diseño global → Día 5.
  - Planificador → Semana 36; OLAP → Semana 66; particionamiento → Semana 68.
  - `jsonb` y extensiones en profundidad → Semana 69.
  - B-tree (Semana 35, Día 1) e índices parciales (Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es un índice invertido y por qué encaja con documentos, arreglos y texto?

2. Diferencia lista y árbol de publicaciones en GIN.

3. ¿Qué es la lista pendiente? Explica su ventaja y sus dos inconvenientes.

4. ¿Por qué GIN no acelera bien un `LIMIT 10` sobre un resultado enorme?

5. ¿Qué guarda una entrada interna de GiST y qué consecuencia tiene el solapamiento?

6. ¿Qué es una búsqueda KNN y qué métodos la permiten?

7. ¿Qué diferencia esencial hay entre GiST y SP-GiST?

8. ¿Qué requisito físico necesita BRIN y qué ocurre si no se cumple?

9. ¿Qué significa que un índice sea "con pérdida" y cómo se refleja en el plan?

---

## Sección práctica

**Ejercicio 1. Elegir método y clase.** Escribe el `CREATE INDEX` y justifícalo:

a) `producto.atributos @> '{"color":"rojo"}'` (`jsonb`).
b) Comprobar si el documento contiene la clave `garantia` en el primer nivel.
c) `doc->>'cliente' = '8812'`, siempre la misma ruta, con igualdad.
d) `nombre ILIKE '%garcia%'`.
e) Las 10 tiendas más próximas a un punto.
f) Rango de fechas en una tabla de 5 TB de solo inserción cronológica, con consultas analíticas.

**Ejercicio 2. Evitar solapamientos.** Una clínica reserva salas. No puede haber dos reservas de la misma sala con periodos solapados, aunque lleguen a la vez.

a) Escribe la restricción y la extensión necesaria.
b) ¿Por qué no basta una comprobación con `SELECT` en la aplicación?
c) ¿Qué ocurre si dos transacciones insertan periodos solapados a la vez?
d) ¿Se consideran solapadas `[10:00, 11:00)` y `[11:00, 12:00)`? ¿Por qué importa el tipo de límite?
e) Las reservas canceladas no deben contar. ¿Cómo lo resuelves?

**Ejercicio 3. GIN en producción.** Una tabla de documentos recibe 800 inserciones por segundo. La mayoría tarda 2 ms, pero cada cierto tiempo una tarda 900 ms. Además, las búsquedas son lentas a ratos.

a) Explica ambos síntomas con un solo mecanismo.
b) ¿Qué efecto tendría reducir `gin_pending_list_limit`?
c) ¿Y `fastupdate = off`?
d) ¿Qué papel tiene autovacuum y cómo lo ajustarías?
e) ¿Cómo vaciarías la lista manualmente antes de una hora punta?

**Ejercicio 4. BRIN que no funciona.** Una tabla de 1 TB (134 millones de páginas de 8 KB) tiene BRIN en `fecha` con `pages_per_range = 128`.

a) ¿Cuántos rangos tiene? ¿Por qué el índice es tan pequeño?
b) Con correlación perfecta, una consulta de un día (0,1 % de la tabla) ¿cuántas páginas leerá, aproximadamente?
c) Tras una carga desordenada de datos históricos, la misma consulta lee la mitad de la tabla. Explícalo.
d) Los datos de hoy siempre se leen enteros, aunque se pida solo la última hora. ¿Qué revisarías?
e) ¿Qué clase de operadores alternativa toleraría unos pocos valores atípicos?
f) ¿Sirve este índice para buscar un único `pedido_id` aleatorio?

**Ejercicio 5. Valorar afirmaciones.** Argumenta:

a) "GIN es siempre mejor que B-tree para `jsonb`."
b) "`jsonb_path_ops` sustituye por completo a `jsonb_ops`."
c) "Un índice hash es más rápido que un B-tree, así que usémoslo en las claves primarias."
d) `LIKE '%ab%'` con `gin_trgm_ops` apenas mejora. ¿Por qué?
e) Un plan muestra `Rows Removed by Index Recheck: 950000`. Interprétalo.
f) "Como GiST admite `ORDER BY`, puede sustituir a un B-tree para ordenar por fecha."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Para cada elemento extraído guarda las filas que lo contienen: un valor tiene muchos elementos y se busca por ellos. |
| T2 | Pocos TID comprimidos junto a la clave; un árbol propio cuando son muchos. |
| T3 | Acumula inserciones y las integra en bloque. Las búsquedas deben recorrerla y alguna inserción paga el vaciado. |
| T4 | Solo ofrece *bitmap*: obtiene todas las coincidencias antes de devolver filas. |
| T5 | Un predicado que abarca a sus hijos. Si se solapan, hay que bajar por varias ramas. |
| T6 | Los más próximos en orden de distancia, sin calcularlas todas: GiST y SP-GiST. |
| T7 | Equilibrado con regiones que pueden solaparse, frente a particiones del espacio sin solapamiento, no equilibrado. |
| T8 | Correlación entre valor y posición; si no, casi todos los rangos son candidatos. |
| T9 | Puede devolver falsos positivos que se comprueban en la tabla: `Recheck Cond`. |
| P1 | a) `USING gin (atributos jsonb_path_ops)`. b) `USING gin (doc)`, clase por defecto. c) B-tree sobre `((doc->>'cliente'))`. d) `USING gin (nombre gin_trgm_ops)` con `pg_trgm`. e) `USING gist (posicion)` con `ORDER BY posicion <-> …`. f) `USING brin (fecha)`. |
| P2 | a) `btree_gist`; `EXCLUDE USING gist (sala_id WITH =, periodo WITH &&)`. b) Carrera entre la comprobación y la inserción. c) La segunda espera y falla si la primera confirma. d) No: el límite superior es exclusivo; con ambos inclusivos coincidirían a las 11:00. e) Añadir `WHERE (estado <> 'CANCELADA')` a la restricción. |
| P3 | a) La lista pendiente crece, se recorre en cada búsqueda y una inserción la vacía. b) Vaciados más frecuentes y breves, y búsquedas más estables. c) Inserciones más caras, pero sin picos. d) Vacía en segundo plano: umbrales más bajos, también por inserciones. e) `gin_clean_pending_list()`. |
| P4 | a) ≈ 1,05 millones, con un resumen por rango. b) ≈ 134.000, más los rangos de los bordes. c) Los rangos mezclan fechas y sus límites se ensanchan. d) Rangos sin resumir (`autosummarize`, `brin_summarize_new_values`). e) `minmax-multi`. f) No, salvo correlación; clase `bloom` como aproximación, o B-tree. |
| P5 | a) Incorrecta: para una ruta fija con igualdad o rango, B-tree de expresión. b) Incorrecta: no permite preguntar por la existencia de claves. c) Incorrecta: no admite unicidad. d) Menos de tres caracteres útiles: no hay trigramas que buscar. e) Muchos falsos positivos o *bitmap* con pérdida: clase más precisa, consulta más selectiva o más `work_mem`. f) Incorrecta: ordena por distancia, no por valor en general. |

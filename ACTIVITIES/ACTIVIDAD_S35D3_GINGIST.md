# Actividad práctica — Semana 35, Día 3: GIN y GiST

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S35D3_GIN_GIST.md`).

## 1. Elegir el método

Elige el método de acceso (B-tree, GIN, GiST, SP-GiST, BRIN, Hash) y, si procede, la clase de operadores para cada necesidad, justificando:

a) Búsquedas de contención (`@>`) sobre una columna `jsonb` con documentos de pedidos.
b) Búsquedas `LIKE '%texto%'` sobre nombres de productos.
c) Impedir que dos reservas de la misma sala se solapen en el tiempo.
d) Los 10 puntos de venta más cercanos a una ubicación.
e) Tabla de lecturas de sensores de 5 TB insertada en orden de tiempo y consultada por rangos de fecha.
f) Búsqueda por igualdad de un código de 2 KB.

## 2. JSON: dos clases

Compara `jsonb_ops` y `jsonb_path_ops` en tamaño, operadores admitidos y precisión. Para una aplicación que solo consulta `documento @> '{"estado": "ENVIADO"}'` y otra que también pregunta si existe una clave, decide qué clase usarías en cada una. Explica cuándo un B-tree de expresión sobre una ruta concreta sería mejor que un GIN sobre todo el documento.

## 3. Diagnóstico

Para cada síntoma, explica la causa probable y la acción:

a) Las búsquedas GIN son lentas a ratos y luego se recuperan.
b) Algunas inserciones tardan mucho más que el resto en una tabla con GIN.
c) `Rows Removed by Index Recheck` muy alto en un índice de trigramas.
d) Un índice BRIN hace que la consulta lea casi toda la tabla.
e) Se quiere una restricción de exclusión que combine `sala_id` (entero) con el rango de tiempo.

## 4. Coste y comparación

Antes de crear un GIN sobre una tabla con 20.000 actualizaciones por segundo, describe qué medirías y qué opciones reducirían su coste de escritura (`fastupdate`, parcialidad, clase de operadores). Compara después qué ofrece Oracle para texto completo, JSON, rangos con exclusión y resumen por bloques.

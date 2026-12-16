# Actividad práctica — Semana 28, Día 2: Tuplas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S28D2_TUPLAS.md`).

## 1. ¿HOT o no HOT?

La tabla `pedidos` tiene índices sobre `id`, `cliente_id` y `estado`, y `fillfactor = 100`. Para cada `UPDATE`, decide si puede ser HOT, explica qué decide `heap_update` y qué coste tiene en índices, WAL y limpieza:

a) Se cambia la columna `observaciones` (no indexada) y la página tiene espacio libre.
b) Se cambia `estado`.
c) Se cambia `observaciones`, pero la página está llena.
d) Se cambia `cliente_id`.

## 2. Diseñar para HOT

La tabla `sesiones_web` se actualiza 5.000 veces por segundo (columna `ultimo_acceso`), y la proporción `n_tup_hot_upd / n_tup_upd` es del 8 %. Hay un índice sobre `ultimo_acceso` que solo usa un informe mensual. Propón las medidas del material para aumentar la proporción HOT, justifica cada una y explica cómo medirías el resultado.

## 3. Bloquear escribe

Un proceso ejecuta `SELECT ... FOR UPDATE` sobre 10 millones de filas "para asegurarse" antes de procesarlas, y la aplicación inserta muchas líneas de pedido concurrentes del mismo pedido padre.

- Explica por qué bloquear una fila genera escrituras y WAL, y qué efecto tiene sobre el mapa de visibilidad.
- Explica qué son los MultiXact, por qué aparecen con las inserciones concurrentes de hijos y qué vigilarías.
- Indica qué modo de bloqueo de fila toma una clave foránea al insertar un hijo.

## 4. Comparación y diseño

a) Compara en una tabla breve una actualización en PostgreSQL y en Oracle: qué se escribe, qué índices se tocan, dónde se guarda el bloqueo de fila y la estabilidad del identificador físico.
b) Una tabla de 3.000 millones de filas tiene columnas de longitud variable al principio y columnas de tipo fijo al final. Explica por qué afecta a la CPU de los recorridos y qué harías en el diseño de una tabla nueva similar.
c) Indica qué herramienta usarías para inspeccionar las banderas de las tuplas de una página y dónde la ejecutarías.

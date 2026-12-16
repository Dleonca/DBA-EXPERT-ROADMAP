# Actividad práctica — Semana 35, Día 5: Index design

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S35D5_INDEX_DESIGN.md`).

## 1. Diseño a partir de la carga

La tabla `pedidos` recibe estas consultas frecuentes (ordenadas por tiempo total):

1. `WHERE cliente_id = :c AND estado = :e ORDER BY fecha DESC LIMIT 20`
2. `WHERE cliente_id = :c AND fecha BETWEEN :f1 AND :f2`
3. `WHERE estado = 'PENDIENTE' ORDER BY fecha` (muy pocas filas pendientes)
4. `WHERE numero_externo = :n`

Hoy existen índices sobre `cliente_id`, `estado`, `fecha` y `(cliente_id, estado)`. Propón el conjunto final de índices aplicando la regla igualdad–orden–rango, la cobertura y la consolidación. Indica qué índices eliminarías y por qué.

## 2. Coste de cada índice

Un equipo quiere añadir cinco índices nuevos a una tabla que recibe 30.000 inserciones y actualizaciones por segundo y tiene dos réplicas. Enumera los costes que tendrías en cuenta (escritura, espacio, HOT, WAL o *redo*, réplicas, mantenimiento) y describe cómo validarías cada índice antes de crearlo en PostgreSQL y en Oracle.

## 3. Antipatrones

Para cada práctica, explica la consecuencia y la alternativa:

a) Un índice por cada columna de la tabla.
b) Aceptar todos los índices que sugiere el ORM o un asesor automático.
c) Un índice B-tree sobre una columna booleana en OLTP.
d) Eliminar índices con `idx_scan = 0` medido durante una semana.
e) Crear índices para un informe nocturno en una tabla OLTP muy activa.
f) No indexar las claves foráneas.

## 4. Ciclo de un cambio de índices

Describe el ciclo completo de un cambio de índices en producción: análisis, validación, creación en línea (y qué hacer si falla), medición posterior, documentación del porqué y revisión periódica del inventario. Indica qué comprobarías antes de eliminar un índice que podría soportar una restricción y qué cuidado tendrías con las estadísticas de uso de réplicas y reinicios.

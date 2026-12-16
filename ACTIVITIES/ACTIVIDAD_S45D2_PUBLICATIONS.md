# Actividad práctica — Semana 45, Día 2: Publications

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S45D2_PUBLICATIONS.md`).

## 1. Identidad de réplica

Para cada tabla que se quiere publicar con `insert`, `update` y `delete`, decide la identidad de réplica y justifica:

a) Tabla con clave primaria.
b) Tabla sin clave primaria, pero con un índice único sobre columnas `NOT NULL`.
c) Tabla de registro sin ninguna clave, que se actualiza raramente.
d) Tabla sin clave en la que solo se publicarán inserciones.

Explica el coste de `REPLICA IDENTITY FULL` y qué ocurre en el publicador si se añade a la publicación una tabla sin identidad utilizable.

## 2. Diseñar publicaciones

Un equipo de analítica necesita recibir los pedidos de Colombia (columna `pais`) sin las columnas `documento_cliente` ni `telefono`. Diseña la publicación usando un filtro de filas y una lista de columnas, e indica qué restricciones tienen ambos si se publican `update` y `delete`. Explica cómo minimizas así datos sensibles y tráfico.

## 3. Alcance

Compara publicar tablas concretas, `TABLES IN SCHEMA` y `FOR ALL TABLES` en: permisos necesarios, inclusión de tablas futuras y riesgo. Después, explica qué debe hacer el suscriptor cuando se añade una tabla nueva a una publicación y describe el procedimiento seguro para añadir una tabla.

## 4. Casos especiales

a) Explica las dos formas de publicar una tabla particionada y cuándo usarías la publicación a través de la raíz.
b) Indica qué objetos no se pueden publicar.
c) Explica qué hay que considerar al publicar `TRUNCATE`.
d) Diseña una revisión periódica de las publicaciones (qué vista compararías con lo esperado y qué harías con las publicaciones sin consumidores).

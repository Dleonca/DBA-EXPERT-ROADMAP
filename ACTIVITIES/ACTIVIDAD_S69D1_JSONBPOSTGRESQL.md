# Actividad práctica — Semana 69, Día 1: JSONB PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S69D1_JSONB_POSTGRESQL.md`).

## 1. ¿JSONB o columnas?

Una tabla de productos de un marketplace tiene atributos comunes (identificador, vendedor, precio, categoría, fecha de alta) y atributos muy variables según la categoría (talla, voltaje, autor, etc.). Diseña un modelo híbrido: qué va en columnas, qué en `jsonb` y por qué. Explica cuándo usarías `json` en lugar de `jsonb` y qué no conserva `jsonb`.

## 2. Índice adecuado al operador

Para cada consulta, indica qué índice crearías (GIN con `jsonb_ops`, GIN con `jsonb_path_ops`, B-tree de expresión) o si ninguno serviría, y justifica:

a) `atributos @> '{"color": "rojo"}'`
b) `atributos ? 'garantia'`
c) `atributos->>'marca' = 'Acme'`
d) `(atributos->>'peso')::numeric BETWEEN 1 AND 5`
e) `ORDER BY atributos->>'fecha_lanzamiento'`

Explica cómo verificarías el uso del índice y por qué las claves internas no tienen estadísticas sin índices de expresión o estadísticas extendidas.

## 3. Actualizaciones y tamaño

Una aplicación guarda el historial de eventos de cada pedido en un único documento `jsonb` que crece hasta varios cientos de KB y se actualiza en cada evento. Explica los problemas (reescritura completa del documento, TOAST, hinchazón, concurrencia) y propone un diseño alternativo. Explica cómo diagnosticarías el tamaño de los documentos y la frecuencia de actualización.

## 4. Validación y SQL/JSON

a) Diseña la validación de la estructura sin un esquema rígido (restricciones, versión del documento).
b) Enumera antipatrones del material con JSONB.
c) Explica qué aporta SQL/JSON path y `JSON_TABLE` (17+) y cuándo usarías `JSON_TABLE` para descomponer documentos en filas.
d) Compara brevemente el soporte JSON de Oracle con el de PostgreSQL.

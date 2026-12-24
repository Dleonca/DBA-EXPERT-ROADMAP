# Examen diario — Semana 69, Día 1: JSONB PostgreSQL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 69, Día 1: *JSONB PostgreSQL*), `FUNDAMENTALS/S69D1_JSONB_POSTGRESQL.md`.
- **Motores involucrados:** PostgreSQL, con una comparación breve con Oracle Database.
- **Temas incluidos (nivel de diseño y rendimiento):**
  - Diferencias entre `json` y `jsonb`.
  - Operadores, rutas y funciones.
  - Índices GIN y de expresión.
  - Almacenamiento TOAST y actualizaciones.
  - Estadísticas, validación y concurrencia.
  - Modelo híbrido y antipatrones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Búsqueda de texto → Semana 69, Día 2; extensiones → Día 3; FDW → Día 4; datos externos → Día 5.
  - Protección de datos personales → Semana 72.
  - SQL, normalización, índices, planes, MVCC, TOAST y estadísticas se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre `json` y `jsonb`? ¿Cuándo eliges el primero?

2. ¿Qué diferencia hay entre `->` y `->>`?

3. ¿Qué comprueba el operador `@>`?

4. ¿Por qué cambiar una sola clave de un documento grande es caro?

5. ¿Qué diferencia hay entre un GIN `jsonb_ops` y uno `jsonb_path_ops`?

6. ¿Por qué un GIN no ayuda a `datos->>'estado' = 'PAGADO'`?

7. ¿Por qué el planificador se equivoca con las claves internas de un documento?

8. ¿Qué es el modelo híbrido?

9. ¿Qué problema tiene leer el documento, cambiarlo en la aplicación y guardarlo entero?

---

## Sección práctica

**Ejercicio 1. Consultar documentos.** La tabla `pedidos(id, datos jsonb)` contiene documentos como `{"estado":"PAGADO","cliente":{"pais":"ES"},"total":120,"lineas":[{"sku":"A1","importe":120}]}`. Escribe:

a) El estado y el país de cada pedido, como texto
b) Los pedidos pagados, con un operador que use GIN
c) Los pedidos con total mayor de 100
d) Los pedidos que tienen la clave `cupon`
e) Una fila por cada línea de pedido

**Ejercicio 2. Elegir índices.** Indica el índice adecuado para cada consulta y escríbelo:

a) `datos @> '{"estado":"PAGADO"}'`, con muchas combinaciones de claves
b) `datos->>'estado' = 'PAGADO'`
c) `(datos->>'total')::numeric BETWEEN 100 AND 200`
d) `datos ? 'cupon'`, presente en el 1 % de las filas
e) ¿Cómo confirmas que se usan?

**Ejercicio 3. Modificar documentos.**

a) Cambia el estado del pedido 42 a `ENVIADO`.
b) Añade `"revisado": true` y elimina la clave `temporal` en una sola sentencia.
c) Dos sesiones cambian claves distintas del mismo pedido. ¿Qué ocurre?
d) Cada documento ocupa 200 KB y se cambia su contador 50 veces por minuto. Explica el problema y corrige el diseño.
e) `n_tup_hot_upd` es muy bajo. ¿Qué relación puede tener con un índice GIN?

**Ejercicio 4. Diseñar un catálogo.** Hay televisores, ropa y libros, cada uno con atributos distintos. Se filtra siempre por categoría y precio.

a) Escribe la tabla.
b) Añade una restricción que exija que los atributos sean un objeto.
c) Añade otra que exija que `peso_kg`, si existe, sea un número.
d) El negocio empieza a filtrar siempre por `marca`. ¿Qué cambias?
e) Un compañero propone una tabla con solo `id` y `datos`. Da tres motivos en contra.

**Ejercicio 5. Diagnosticar.**

a) La consulta usa `->>` y hace un recorrido completo a pesar del GIN. Escribe dos soluciones.
b) El plan estima 500 filas y salen 900.000. ¿Qué haces sin crear un índice?
c) Una conversión a `numeric` falla solo en algunas filas. ¿Qué buscas y cómo lo evitas?
d) El GIN es mayor que la tabla. Propón dos mejoras.
e) Se recibe un documento firmado que debe conservarse exactamente igual. ¿Qué tipo usas?
f) Hay que llevar esta tabla a Oracle. Indica un equivalente para guardar y otro para extraer valores.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Texto original; binario consultable. El primero para conservarlo exacto. |
| T2 | Devuelve `jsonb`; devuelve texto. |
| T3 | Que un documento contiene a otro. |
| T4 | Se escribe de nuevo entero, con WAL e índices. |
| T5 | Más operadores; más pequeño y rápido para contención. |
| T6 | Ese operador necesita un índice de la expresión. |
| T7 | No guarda estadísticas de cada clave. |
| T8 | Columnas para lo estable y `jsonb` para lo variable. |
| T9 | Se pierden cambios de otra sesión. |
| P1 | a) `->>` y `#>>` o equivalente. b) `@>`. c) Conversión a número. d) `?`. e) `jsonb_array_elements`, `jsonb_to_recordset` o `JSON_TABLE`. |
| P2 | a) GIN `jsonb_path_ops`. b) B-tree de esa expresión. c) B-tree de la expresión convertida. d) Parcial o GIN `jsonb_ops`. e) `EXPLAIN` con datos reales. |
| P3 | a) `jsonb_set`. b) Combinar fusión y `-`. c) La segunda espera, porque comparten fila. d) Reescribe 200 KB: contador en columna o tabla aparte. e) Cambia una columna indexada e impide HOT. |
| P4 | a) Categoría y precio en columnas; atributos en `jsonb`. b) `CHECK` con `jsonb_typeof`. c) Permitir ausencia y comprobar tipo. d) Columna propia e índice. e) Sin integridad, malas estimaciones y cambios caros. |
| P5 | a) Usar `@>` o índice de expresión. b) `CREATE STATISTICS` sobre la expresión y `ANALYZE`. c) Tipos mezclados; validar y limpiar. d) `jsonb_path_ops`, indexar una parte o índice parcial. e) `json` o texto. f) Tipo `JSON` o LOB con `IS JSON`; `JSON_VALUE`. |

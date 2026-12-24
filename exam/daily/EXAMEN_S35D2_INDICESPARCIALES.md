# Examen diario — Semana 35, Día 2: Índices parciales

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 35, Día 2: *Índices parciales*), `FUNDAMENTALS/S35D2_INDICES_PARCIALES.md`.
- **Motores involucrados:** PostgreSQL; Oracle (emulación).
- **Temas incluidos (nivel de comprensión y diseño):**
  - Definición, requisitos y contenido de un índice parcial.
  - Implicación de predicados.
  - Parámetros, planes personalizados y genéricos.
  - Índices únicos parciales y sus limitaciones.
  - Combinación con expresiones, `INCLUDE` y orden.
  - Mantenimiento, efecto en HOT y estadísticas.
  - Antipatrones; emulación en Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - GIN y GiST en detalle → Semana 35, Día 3; tipos de índice Oracle → Día 4; diseño global → Día 5.
  - Funcionamiento del planificador → Semana 36.
  - Particionamiento → Semana 68; `jsonb` → Semana 69.
  - B-tree (Semana 35, Día 1), HOT (Semana 28) y sentencias preparadas (Semana 27, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Qué contiene un índice parcial y qué restricciones tiene su predicado?

2. ¿Qué significa que la consulta deba "implicar" el predicado? ¿Es una cuestión de coste?

3. ¿Por qué un plan genérico no puede usar un índice parcial cuyo predicado depende del parámetro?

4. ¿Por qué conviene escribir como literal el valor que corresponde al predicado?

5. ¿Qué diferencia hay entre una restricción `UNIQUE` y un índice único parcial? Cita dos consecuencias.

6. ¿Cómo afecta el predicado a las actualizaciones HOT?

7. ¿Qué ocurre en el índice cuando una fila deja de cumplir el predicado?

8. ¿Cuándo un índice parcial no aporta nada frente a uno completo?

9. ¿Cómo se emula en Oracle y qué exige a la consulta?

---

## Sección práctica

**Ejercicio 1. Comprobar la implicación.** Existe `CREATE INDEX p_ix ON pedido (fecha) WHERE estado = 'PENDIENTE' AND importe > 100`. Indica si cada consulta puede usarlo y por qué:

a) `estado = 'PENDIENTE' AND importe > 500 AND fecha < '2026-01-01'`.
b) `estado = 'PENDIENTE' AND importe > 50`.
c) `estado = 'PENDIENTE' AND fecha < '2026-01-01'`.
d) `upper(estado) = 'PENDIENTE' AND importe > 200`.
e) `estado = $1 AND importe > 500`, con plan personalizado y `$1 = 'PENDIENTE'`; y con plan genérico.
f) `estado IN ('PENDIENTE', 'NUEVO') AND importe > 500`.

**Ejercicio 2. Diseñar para una cola.** `tarea` tiene 80 millones de filas; unas 2.000 están en estado `NUEVA`. Los trabajadores toman las 10 de mayor prioridad y, a igualdad, las más antiguas.

a) Escribe el índice y la consulta.
b) ¿Qué plan esperas? ¿Habrá ordenación?
c) Estima el tamaño del índice si cada entrada ocupa unos 40 bytes, frente al de un índice completo equivalente.
d) Cada tarea pasa de `NUEVA` a `PROCESADA`. ¿Qué ocurre en el índice y en HOT?
e) ¿Qué ajuste de mantenimiento propones?

**Ejercicio 3. Unicidad condicional.** Escribe la solución en PostgreSQL y explica sus límites:

a) Un cliente solo puede tener un contrato activo.
b) El correo debe ser único, sin distinguir mayúsculas, entre usuarios no borrados lógicamente.
c) Un `INSERT … ON CONFLICT` que use el índice de a).
d) Otra tabla necesita una clave foránea hacia `contrato(cliente_id)` activo. ¿Es posible?
e) Escribe el equivalente de a) en Oracle.

**Ejercicio 4. El índice que dejó de usarse.** Una aplicación usa `SELECT … WHERE estado = $1 AND fecha < $2`. Funciona con `PENDIENTE` durante semanas. Al añadir una pantalla que consulta `CERRADO` (90 % de las filas) con la misma sentencia, las búsquedas de `PENDIENTE` pasan a tardar 40 segundos.

a) Explica el mecanismo.
b) ¿Cómo lo confirmarías?
c) Propón la solución preferible y una alternativa por configuración.
d) ¿Por qué tras reconectar parece resolverse durante un rato?
e) ¿Habría evitado el problema un índice completo `(estado, fecha)`?

**Ejercicio 5. Criticar propuestas.** Argumenta:

a) "Creemos un índice parcial por cada uno de nuestros 600 inquilinos."
b) `CREATE INDEX … WHERE fecha > now() - interval '30 days'`.
c) `CREATE INDEX … WHERE activo`, con el 96 % de las filas activas.
d) La consulta usa `COALESCE(borrado, false) = false` y el índice, `WHERE NOT borrado`.
e) "Como el índice es parcial, sus estadísticas mejoran la estimación de filas de la consulta."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Solo las filas que cumplen el predicado, que debe usar expresiones inmutables, sin subconsultas ni `now()`. |
| T2 | El planificador debe poder demostrar que toda fila buscada está en el índice. No: si no lo demuestra, ni lo considera. |
| T3 | Debe ser válido para cualquier valor del parámetro. |
| T4 | Es conocido siempre al planificar, también en planes genéricos. |
| T5 | No es una restricción: no admite claves foráneas ni es diferible, y `ON CONFLICT` debe repetir el predicado. |
| T6 | Sus columnas cuentan como indexadas: modificarlas impide HOT. |
| T7 | La entrada queda muerta hasta su limpieza y no se crea otra. |
| T8 | Si el predicado incluye casi todas las filas o no coincide con las consultas. |
| T9 | Índice sobre una expresión que devuelve `NULL` en las filas excluidas; la consulta debe usar la misma expresión. |
| P1 | a) Sí. b) No: 50 no implica más de 100. c) No: falta la condición de importe. d) No: expresión distinta. e) Sí; no. f) No: `NUEVO` no está en el índice. |
| P2 | a) `(prioridad DESC, creada) WHERE estado = 'NUEVA'`; `ORDER BY prioridad DESC, creada LIMIT 10 FOR UPDATE SKIP LOCKED`. b) `Limit`, `LockRows`, `Index Scan`, sin ordenar. c) ≈ 80 KB (más entradas muertas) frente a ≈ 3 GB. d) Entrada muerta; la actualización no es HOT. e) Autovacuum con umbral absoluto bajo en la tabla. |
| P3 | a) `CREATE UNIQUE INDEX … ON contrato (cliente_id) WHERE activo`. b) `(lower(email)) WHERE borrado_en IS NULL`. c) `ON CONFLICT (cliente_id) WHERE activo DO UPDATE …`. d) No: exige una restricción o índice único no parcial; rediseñar. e) Índice único sobre `CASE WHEN activo = 'S' THEN cliente_id END`. |
| P4 | a) El coste medio de los planes personalizados sube por `CERRADO` y el genérico, que no puede usar el índice, resulta elegible. b) `EXPLAIN EXECUTE` o `auto_explain`: aparece `$1` en el plan; contadores en `pg_prepared_statements`. c) Consulta separada con el literal; `plan_cache_mode = force_custom_plan`. d) La sesión nueva empieza con planes personalizados. e) Se podría usar en el genérico, aunque el planificador podría preferir otro acceso según la estimación media, y ocuparía mucho más. |
| P5 | a) No: cientos de índices que evaluar y mantener; índice compuesto o particiones. b) Error: `now()` no es inmutable; con fecha fija habría que recrearlo: particionar. c) Casi igual que uno completo. d) No se demuestra la implicación: unificar la expresión. e) Incorrecta: usa las estadísticas de la tabla (salvo índices de expresión). |

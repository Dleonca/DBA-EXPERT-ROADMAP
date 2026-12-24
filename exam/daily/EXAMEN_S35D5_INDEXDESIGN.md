# Examen diario — Semana 35, Día 5: Index design

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 35, Día 5: *Index design*), `FUNDAMENTALS/S35D5_INDEX_DESIGN.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño profesional):**
  - Diseño a partir de la carga de trabajo y priorización por impacto.
  - Del tipo de consulta al camino de acceso.
  - Orden de columnas: igualdad, orden y rango.
  - Cobertura y consolidación.
  - Coste de cada índice.
  - Validación previa, despliegue y medición.
  - Gobierno del inventario; antipatrones.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Planificador de PostgreSQL y cardinalidad → Semana 36; asesores y CBO en la práctica → Semana 37.
  - Pruebas de carga → Semana 38; OLAP y vistas materializadas → Semana 66; particionamiento → Semana 68.
  - Tipos de índice (Semana 35, Días 1 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué se diseña para el conjunto de consultas de una tabla y no para cada una por separado?

2. ¿Cómo se prioriza una consulta frente a otra? Da un ejemplo en que la más lenta no sea la más importante.

3. Justifica el orden igualdad, ordenación y rango en un índice compuesto.

4. ¿Es cierto que la columna más selectiva debe ir siempre primero?

5. ¿Cuándo es redundante el índice `(a)` si existe `(a, b)`? Cita dos excepciones.

6. ¿Cuándo compensa un índice de cobertura y de qué depende su eficacia en PostgreSQL?

7. Enumera los costes de un índice que nadie usa.

8. ¿Por qué un índice con uso cero puede no ser prescindible?

9. ¿Qué camino seguirías para validar un índice nuevo sin afectar a producción en cada motor?

---

## Sección práctica

**Ejercicio 1. Rediseñar una tabla.** `ventas.factura` (90 millones de filas, 500 inserciones y 200 actualizaciones de `estado` por segundo):

| Consulta | Condición | Frecuencia |
| --- | --- | --- |
| Q1 | `id = ?` | 1.500/s |
| Q2 | `cliente_id = ? ORDER BY emitida DESC LIMIT 10` | 400/s |
| Q3 | `cliente_id = ? AND emitida BETWEEN ? AND ?` | 50/s |
| Q4 | `estado = 'IMPAGADA' AND vence < ?` (0,3 % de las filas) | 5/s |
| Q5 | Suma mensual de toda la tabla | 1/día |

Índices actuales: `PK(id)`, `(cliente_id)`, `(emitida)`, `(estado)`, `(cliente_id, estado)`, `(vence)`.

a) Propón el conjunto final para PostgreSQL y asocia cada índice con sus consultas.
b) ¿Qué índices retiras y qué comprobarías antes?
c) ¿Crearías un índice para Q5?
d) ¿Cómo afecta tu diseño a HOT?
e) ¿Cómo resolverías Q4 en Oracle?
f) ¿Cuántas escrituras de índice por segundo ahorras en las inserciones?

**Ejercicio 2. Ordenar columnas.** Propón el índice y razona el orden:

a) `WHERE tienda = ? AND fecha >= ? AND canal = ?`.
b) `WHERE tienda = ? ORDER BY importe DESC LIMIT 5`.
c) `WHERE tienda = ? AND fecha > ? ORDER BY importe LIMIT 20`: compara dos alternativas.
d) `WHERE a = ? OR b = ?`.
e) Unión por bucles anidados desde `cabecera` (50 filas) hacia `detalle` por `cabecera_id`.

**Ejercicio 3. Priorizar.** Dispones de estas mediciones diarias:

| Sentencia | Llamadas | Media |
| --- | --- | --- |
| S1 | 4.000.000 | 6 ms |
| S2 | 12 | 95 s |
| S3 | 90.000 | 40 ms |
| S4 | 15.000.000 | 0,2 ms |

a) Calcula el tiempo total de cada una y ordénalas.
b) ¿Por cuál empiezas?
c) S1 baja a 1 ms con un índice nuevo. ¿Cuántas horas ahorra al día?
d) Ese índice añade 0,05 ms a cada una de las 10 millones de inserciones diarias. ¿Compensa?
e) ¿Qué harías con S2?

**Ejercicio 4. Limpiar el inventario.** Un esquema tiene 210 índices en 40 tablas. La revisión muestra 38 con `idx_scan = 0`, 9 duplicados exactos y 14 posibles redundantes.

a) ¿Qué comprobaciones haces antes de retirar uno con uso cero?
b) Escribe la consulta de PostgreSQL que liste índices sin uso con su tamaño, excluyendo los que soportan restricciones.
c) ¿Qué retiras primero y por qué?
d) Describe la retirada segura en PostgreSQL y en Oracle.
e) ¿Cómo evitarás que el problema reaparezca dentro de un año?

**Ejercicio 5. Criticar propuestas.** Argumenta:

a) "Un índice por columna y que el optimizador los combine."
b) "Añadamos ocho columnas a `INCLUDE` para que todas las consultas sean solo de índice."
c) "Reconstruyamos todos los índices cada domingo."
d) "Este informe nocturno necesita tres índices en la tabla de pedidos."
e) "La clave foránea no necesita índice: nunca unimos por ella."
f) Redacta en cinco puntos el contenido mínimo de una petición de cambio para crear un índice.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Un índice bien elegido sirve a varias; diseñar por separado acumula índices redundantes y encarece las escrituras. |
| T2 | Frecuencia × coste. Una de milisegundos ejecutada millones de veces frente a un informe diario. |
| T3 | La igualdad deja un tramo contiguo, dentro del cual el orden se conserva; tras un rango, lo posterior solo filtra. |
| T4 | No: entre igualdades importa poco; cuenta más qué índice comparten las consultas y qué columnas son de rango u orden. |
| T5 | El compuesto sirve para `a`. Excepto si es único, soporta una restricción o es mucho menor y crítico. |
| T6 | Consultas frecuentes con acceso disperso a la tabla. Del mapa de visibilidad. |
| T7 | Escritura, WAL o *redo*, memoria, espacio, mantenimiento, planificación, copias y réplicas. |
| T8 | Usado en réplicas, procesos mensuales, restricciones, claves foráneas o tras un reinicio reciente de contadores. |
| T9 | `hypopg` o una copia; índice `INVISIBLE` probado en una sesión. |
| P1 | a) `PK(id)`: Q1; `(cliente_id, emitida DESC)`: Q2 y Q3; `(vence) WHERE estado = 'IMPAGADA'`: Q4. b) `(cliente_id)`, `(emitida)`, `(estado)`, `(cliente_id, estado)` y `(vence)`; uso en todo el ciclo, réplicas y restricciones. c) No: recorrido completo, réplica o resumen precalculado. d) `estado` sigue en un predicado: esas actualizaciones no son HOT. e) Índice sobre `CASE WHEN estado = 'IMPAGADA' THEN vence END` o columna virtual. f) De 6 a 2 (más el parcial cuando la factura nace impagada): hasta 2.000 por segundo. |
| P2 | a) `(tienda, canal, fecha)`: igualdades y rango. b) `(tienda, importe DESC)`: sin ordenar y con parada temprana. c) `(tienda, fecha)`, si el rango es selectivo, y ordenar; `(tienda, importe)`, si la mayoría de las filas cumple el rango. d) Dos índices combinables o `UNION`. e) Índice en `detalle(cabecera_id)`. |
| P3 | a) S1: 24.000 s; S3: 3.600 s; S4: 3.000 s; S2: 1.140 s. b) S1. c) 20.000 s ≈ 5,6 h. d) Cuesta 500 s: sí. e) Moverla a otra hora o réplica, o reescribirla; no justifica por sí sola un índice permanente. |
| P4 | a) Fecha de reinicio de las estadísticas, ciclo mensual, réplicas, restricciones, claves foráneas. b) `pg_stat_user_indexes` con `idx_scan = 0`, `pg_relation_size(indexrelid)`, sin únicos ni índices de `pg_constraint.conindid`. c) Duplicados exactos: sin pérdida funcional. d) Guardar la definición y `DROP INDEX CONCURRENTLY`; `INVISIBLE`, observar y eliminar. e) Comentario con la consulta que justifica cada índice, revisión periódica y control de cambios. |
| P5 | a) Combinar es peor que un compuesto y multiplica las escrituras. b) Índice enorme e impide más actualizaciones HOT: solo consultas críticas. c) Coste sin beneficio: solo con evidencia. d) Coste permanente para un uso puntual: réplica o resumen. e) Los borrados y cambios de clave en el padre recorren el hijo, y en Oracle bloquean. f) Consulta y peso, plan actual y esperado, coste de escritura y espacio, método de despliegue y reversión, y medición posterior. |

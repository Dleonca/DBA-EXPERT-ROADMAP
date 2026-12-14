# Índices parciales

> **Etapa III — Rendimiento e internals. Mes 9 — Performance Engineering.**
> **Alcance de este documento:** el índice parcial se presentó como técnica de optimización, junto con su emulación en Oracle, en [S13D1](S13D1_SQL_TUNING_BASICO.md) (secciones 2.5 y 2.6); los índices de expresión con funciones inmutables, en [S7D1](S7D1_FUNCIONES_POSTGRESQL.md) (ejemplo 6.5); las restricciones de unicidad y exclusión, en [S4D4](S4D4_RESTRICCIONES.md); el B-tree por dentro, en [S35D1](S35D1_BTREE_AVANZADO.md). Este documento estudia el **índice parcial** en profundidad: su **definición** y lo que se almacena; cómo el planificador **demuestra** que una consulta puede usarlo (implicación de predicados) y sus **límites**, en especial con **parámetros** y planes genéricos; los **índices únicos parciales** como restricciones de negocio y su uso con **`ON CONFLICT`**; la combinación con **expresiones** e **`INCLUDE`**; el efecto en el **mantenimiento**, las **actualizaciones HOT** y las estadísticas; los índices parciales sobre tablas **particionadas**; los **antipatrones**; y las **alternativas en Oracle** (índices basados en funciones que devuelven `NULL`, indexación parcial de tablas particionadas). Versiones de referencia: **PostgreSQL 17** (notas sobre la **18**) y **Oracle Database 19c** y **23ai/26ai**.

---

## 1. Introducción

Muchas tablas tienen un subconjunto pequeño de filas que concentra las consultas:

- pedidos **pendientes** entre millones de pedidos cerrados;
- tareas **no procesadas** en una cola;
- filas **activas** entre muchas históricas;
- valores raros de una columna muy desequilibrada.

Un índice sobre toda la tabla indexa millones de filas que nunca se buscan por ese camino. Un **índice parcial** indexa solo las filas que cumplen una condición. El resultado es un índice:

- mucho más **pequeño**, que cabe en memoria;
- más **barato** de mantener, porque las filas fuera del predicado no lo tocan;
- capaz de expresar **restricciones de negocio** que un índice completo no puede expresar ("un solo registro activo por cliente").

Su eficacia depende de que el planificador sepa **demostrar** que la consulta se refiere solo a ese subconjunto, y ahí aparecen las sutilezas.

---

## 2. Fundamentos y conceptos

### 2.1. Definición

```sql
CREATE INDEX pedido_pendiente_ix ON ventas.pedido (fecha) WHERE estado = 'PENDIENTE';
```

| Elemento | Detalle |
| --- | --- |
| Predicado | Expresión booleana sobre columnas de la tabla; se evalúa para cada fila insertada o actualizada |
| Requisitos | Solo funciones y operadores **`IMMUTABLE`** (no `now()`, no `current_user`, no subconsultas) |
| Contenido | Solo las filas que cumplen el predicado |
| Catálogo | `pg_index.indpred` (`pg_get_expr(indpred, indrelid)`), `pg_indexes.indexdef` |
| Métodos | Cualquier método de acceso (B-tree, GIN, GiST, BRIN...) |
| Columnas | Las columnas indexadas pueden ser distintas de las del predicado |

### 2.2. Cómo decide el planificador si puede usarlo

| Paso | Detalle |
| --- | --- |
| **Implicación de predicados** | El planificador intenta **demostrar** que las condiciones `WHERE` de la consulta **implican** el predicado del índice |
| Casos demostrables | Igualdad idéntica (`estado = 'PENDIENTE'`); desigualdades con constantes comparables mediante la misma familia de operadores B-tree (`importe > 1000` implica `importe > 500`); `IS NOT NULL` implicado por una comparación estricta; combinaciones con `AND`/`OR` simples |
| Casos no demostrables | Condiciones equivalentes escritas de otra forma (`estado IN ('PENDIENTE')` suele funcionar, pero `upper(estado) = 'PENDIENTE'` no); lógica que requiere conocimiento del dominio; funciones |
| Momento | Al planificar: el predicado de la consulta debe conocerse **en ese momento** |
| Independiente del coste | Si la implicación no se demuestra, el índice no se considera, aunque fuera perfecto |

### 2.3. Parámetros y planes genéricos

| Situación | ¿Usa el índice parcial `WHERE estado = 'PENDIENTE'`? |
| --- | --- |
| `WHERE estado = 'PENDIENTE'` (literal) | Sí |
| `WHERE estado = $1` con **plan personalizado** (valor conocido al planificar) | Sí, si `$1 = 'PENDIENTE'` |
| `WHERE estado = $1` con **plan genérico** | **No**: el planificador no puede demostrar la implicación para cualquier valor |
| Sentencias preparadas tras 5 ejecuciones | PostgreSQL puede cambiar a plan genérico si su coste estimado es comparable; si el genérico no usa el índice parcial, el coste será peor y normalmente **mantiene** el personalizado, pero conviene verificarlo |
| `plan_cache_mode = force_generic_plan` | El índice parcial queda fuera |
| Recomendación | Escribir el valor del predicado como **literal** en la consulta de la aplicación (`WHERE estado = 'PENDIENTE' AND fecha < $1`), parametrizando solo el resto |

### 2.4. Índices únicos parciales

| Uso | Ejemplo |
| --- | --- |
| Un registro activo por entidad | `CREATE UNIQUE INDEX ... ON contrato (cliente_id) WHERE activo` |
| Unicidad ignorando borrados lógicos | `CREATE UNIQUE INDEX ... ON usuario (lower(email)) WHERE borrado_en IS NULL` |
| Unicidad solo de valores no vacíos | `... WHERE codigo_externo IS NOT NULL` (aunque los `NULL` ya son distintos por defecto) |

| Limitación | Detalle |
| --- | --- |
| No es una **restricción** (`CONSTRAINT`) | No aparece en `pg_constraint`; no puede ser destino de una **clave foránea** |
| `ON CONFLICT` | Para que lo use como árbitro, la sentencia debe incluir el predicado: `ON CONFLICT (cliente_id) WHERE activo DO UPDATE ...` (inferencia del índice) |
| `DEFERRABLE` | No aplicable (solo las restricciones pueden ser diferibles) |

### 2.5. Combinaciones

| Combinación | Ejemplo | Ventaja |
| --- | --- | --- |
| Parcial + expresión | `ON cliente (lower(email)) WHERE activo` | Búsqueda insensible a mayúsculas solo sobre activos |
| Parcial + `INCLUDE` | `ON tarea (prioridad, creada) INCLUDE (id) WHERE estado = 'NUEVA'` | Cola resuelta con un *index-only scan* |
| Parcial + orden | `ON tarea (prioridad DESC, creada) WHERE estado = 'NUEVA'` | `ORDER BY ... LIMIT` sin ordenación |
| Parcial GIN | `USING gin (atributos jsonb_path_ops) WHERE tipo = 'PRODUCTO'` | Solo los documentos relevantes |
| Parcial BRIN | Raro: BRIN ya es pequeño | — |

---

## 3. Arquitectura y componentes

### 3.1. Mantenimiento y escritura

| Operación | Efecto sobre el índice parcial |
| --- | --- |
| `INSERT` de una fila que **no** cumple el predicado | No toca el índice |
| `INSERT` de una fila que lo cumple | Inserción normal |
| `UPDATE` que hace **entrar** la fila en el predicado | Nueva entrada |
| `UPDATE` que la hace **salir** | La entrada antigua queda muerta (limpieza por `VACUUM`); no se crea entrada nueva |
| `UPDATE` que no cambia columnas indexadas ni del predicado | Candidata a **HOT** |
| `DELETE` | Como en cualquier índice |

| Efecto en HOT | Detalle |
| --- | --- |
| Columnas del **predicado** | Cuentan como **columnas indexadas**: actualizar `estado` impide HOT si existe un índice parcial con `WHERE estado = ...`, aunque las columnas de la clave no cambien |
| Consecuencia | En colas donde el estado cambia en cada procesamiento, las actualizaciones no son HOT; aun así, el índice parcial suele ser mucho más pequeño y estable |

### 3.2. Estadísticas y estimaciones

| Aspecto | Detalle |
| --- | --- |
| Estimación de filas | El planificador estima con las estadísticas de la **tabla** (`pg_stats` de `estado`, `fecha`...), no del índice |
| Tamaño del índice | `pg_class.reltuples` y `relpages` del índice reflejan solo las filas del subconjunto |
| Estadísticas de expresiones | Los índices **de expresión** (parciales o no) hacen que `ANALYZE` recoja estadísticas de la expresión |
| Correlaciones | Si el predicado y las columnas de búsqueda están correlacionados, puede convenir **estadísticas extendidas** sobre la tabla |

### 3.3. Tablas particionadas

| Aspecto | Detalle |
| --- | --- |
| Índice parcial sobre la tabla particionada | Se crea en cada partición con el mismo predicado |
| Índice único parcial en tabla particionada | Debe incluir las columnas de la clave de partición |
| Alternativa | Si el subconjunto coincide con particiones (por ejemplo, datos recientes), basta con indexar solo esas particiones creando el índice en ellas directamente (un índice "parcial" por particiones, sin predicado) |

---

## 4. Funcionamiento interno

### 4.1. Cola de tareas con índice parcial

```text
Tabla app.tarea: 80 M filas; estado NUEVA ≈ 2 000 filas en cada momento; el resto PROCESADA
Consulta del trabajador:
  SELECT id FROM app.tarea WHERE estado = 'NUEVA' ORDER BY prioridad DESC, creada
  LIMIT 10 FOR UPDATE SKIP LOCKED;
Índice completo (estado, prioridad, creada): ~2,4 GB, con millones de entradas PROCESADA que nunca se leen
Índice parcial (prioridad DESC, creada) WHERE estado = 'NUEVA': unos pocos MB; siempre en memoria;
  el plan es Limit → LockRows → Index Scan, sin ordenación
Coste: cada cambio de estado deja una entrada muerta en el índice parcial (limpiada por VACUUM, o
  eliminada en las búsquedas); autovacuum frecuente en la tabla de cola
```

### 4.2. Plan genérico que deja de usar el índice

```text
PREPARE q(text) AS SELECT * FROM ventas.pedido WHERE estado = $1 AND fecha < now() - interval '1 day';
Ejecuciones 1–5: planes personalizados con $1 = 'PENDIENTE' → Index Scan using pedido_pendiente_ix
Ejecución 6+:    el planificador compara con el plan genérico; el genérico no puede usar el índice parcial
                 → coste mayor → sigue con personalizados (bien)
Pero si la aplicación también llama con $1 = 'CERRADO' (90 % de filas), el coste medio de los personalizados
sube y el genérico (Seq Scan) puede parecer competitivo → cambia a genérico → las consultas de 'PENDIENTE'
se vuelven recorridos completos
Solución: consulta separada con el literal 'PENDIENTE'
```

---

## 5. Conceptos técnicos importantes

### 5.1. Antipatrones

| Antipatrón | Problema |
| --- | --- |
| Un índice parcial por cliente o por inquilino | Cientos de índices: planificación más lenta (el planificador evalúa la implicación de todos), mantenimiento costoso |
| Predicado con un valor que cambia con el tiempo (`WHERE fecha > '2026-01-01'`) | Hay que recrearlo periódicamente; mejor particionar |
| Predicado poco selectivo (90 % de las filas) | Casi el mismo tamaño que el índice completo, sin ventaja |
| Consulta escrita de forma distinta al predicado | El índice no se usa (`COALESCE(borrado, false) = false` frente a `NOT borrado`) |
| Confiar en él con planes genéricos | Pérdida del índice en sentencias preparadas |
| Índice único parcial como destino de una clave foránea | No permitido |

### 5.2. Índices parciales: PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Índice con predicado | Nativo (`WHERE`) | No existe |
| Emulación | — | **Índice basado en funciones** que devuelve `NULL` para las filas excluidas (las claves totalmente `NULL` no se indexan): `CREATE INDEX ... ON pedido (CASE WHEN estado = 'PENDIENTE' THEN fecha END)` |
| Uso de la emulación | — | La consulta debe usar **la misma expresión**: `WHERE CASE WHEN estado = 'PENDIENTE' THEN fecha END < :f`; habitual encapsularla en una **columna virtual** o una vista |
| Unicidad condicional | Índice único parcial | Índice único basado en funciones: `ON contrato (CASE WHEN activo = 'S' THEN cliente_id END)` |
| Indexación parcial de tablas particionadas | Crear índices solo en algunas particiones | **`INDEXING OFF`** por partición y `CREATE INDEX ... INDEXING PARTIAL` (12c+): el índice solo cubre las particiones con `INDEXING ON` ([S35D4](S35D4_INDICES_ORACLE.md)) |
| Demostración de aplicabilidad | Implicación de predicados | Coincidencia exacta de la expresión |

---

## 6. Ejemplos ilustrativos

### 6.1. Índice parcial frente a completo

```sql
CREATE INDEX pedido_estado_fecha_ix ON ventas.pedido (estado, fecha);
CREATE INDEX pedido_pendiente_ix    ON ventas.pedido (fecha) WHERE estado = 'PENDIENTE';

SELECT indexrelid::regclass AS indice, pg_size_pretty(pg_relation_size(indexrelid)) AS tamano
FROM   pg_index WHERE indrelid = 'ventas.pedido'::regclass;
--  pedido_estado_fecha_ix | 1840 MB
--  pedido_pendiente_ix    | 3 MB
```

### 6.2. Predicados que implican el del índice

```sql
-- Índice: WHERE importe > 10000
CREATE INDEX pedido_grande_ix ON ventas.pedido (cliente_id) WHERE importe > 10000;
EXPLAIN SELECT * FROM ventas.pedido WHERE cliente_id = 7 AND importe > 50000;   -- usa el índice
EXPLAIN SELECT * FROM ventas.pedido WHERE cliente_id = 7 AND importe > 5000;    -- no (no implica)
```

### 6.3. Unicidad de un registro activo y `ON CONFLICT`

```sql
CREATE UNIQUE INDEX contrato_activo_ux ON ventas.contrato (cliente_id) WHERE activo;

INSERT INTO ventas.contrato (cliente_id, plan, activo) VALUES (42, 'PRO', true)
ON CONFLICT (cliente_id) WHERE activo
DO UPDATE SET plan = EXCLUDED.plan;
```

### 6.4. Unicidad con borrado lógico e insensible a mayúsculas

```sql
CREATE UNIQUE INDEX usuario_email_ux ON app.usuario (lower(email)) WHERE borrado_en IS NULL;
```

### 6.5. Índices parciales existentes y su uso

```sql
SELECT i.indexrelid::regclass AS indice, pg_get_expr(i.indpred, i.indrelid) AS predicado,
       s.idx_scan, pg_size_pretty(pg_relation_size(i.indexrelid)) AS tamano
FROM   pg_index i JOIN pg_stat_user_indexes s ON s.indexrelid = i.indexrelid
WHERE  i.indpred IS NOT NULL ORDER BY s.idx_scan;
```

### 6.6. Cola con *index-only scan*

```sql
CREATE INDEX tarea_nueva_ix ON app.tarea (prioridad DESC, creada) INCLUDE (id) WHERE estado = 'NUEVA';
EXPLAIN SELECT id FROM app.tarea WHERE estado = 'NUEVA' ORDER BY prioridad DESC, creada LIMIT 10;
-- Limit → Index Only Scan using tarea_nueva_ix
```

### 6.7. Emulación en Oracle con columna virtual

```sql
ALTER TABLE ventas.pedido ADD (fecha_pendiente AS (CASE WHEN estado = 'PENDIENTE' THEN fecha END));
CREATE INDEX pedido_pendiente_ix ON ventas.pedido (fecha_pendiente);
SELECT * FROM ventas.pedido WHERE fecha_pendiente < SYSDATE - 1;   -- usa el índice; solo filas pendientes
```

---

## 7. Enfoque profesional DBA

- **Identificar subconjuntos calientes** (colas, estados activos, valores raros) como candidatos a índice parcial.
- **Escribir las consultas** de forma que impliquen el predicado, con el valor como literal cuando se usan sentencias preparadas.
- **Usar índices únicos parciales** para reglas de negocio, conociendo sus límites (claves foráneas, `ON CONFLICT`).
- **Combinar** parciales con expresiones, orden e `INCLUDE` para resolver colas con *index-only scans*.
- **Tener en cuenta** el efecto en HOT y en el `VACUUM` de tablas de cola.
- **Emular** en Oracle con índices basados en funciones y columnas virtuales, o con indexación parcial por particiones.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Sentencias preparadas con el valor del predicado como parámetro | Plan genérico sin el índice | Literal en la consulta |
| Muchos índices parciales sobre la misma tabla | Planificación lenta, mantenimiento | Pocos y bien elegidos; particionado |
| Predicados dependientes del tiempo | Índice que envejece | Particionado o recreación planificada |
| Columnas del predicado actualizadas con frecuencia | Sin HOT, entradas muertas | Autovacuum agresivo en la tabla |
| Restricción de negocio implementada solo con un índice | No visible como restricción | Documentar; considerar restricciones de exclusión |
| Emulación en Oracle sin la misma expresión en la consulta | Índice no usado | Columna virtual o vista |

---

## 9. Resumen conceptual

- Un **índice parcial** indexa solo las filas que cumplen un **predicado inmutable**: más pequeño, más barato de mantener y capaz de expresar unicidad condicional.
- El planificador solo lo usa si puede **demostrar** que las condiciones de la consulta **implican** el predicado; con **parámetros** y **planes genéricos** esa demostración falla.
- Los **índices únicos parciales** sirven como reglas de negocio, pero no son restricciones: no admiten claves foráneas y `ON CONFLICT` debe indicar el predicado.
- Las columnas del predicado cuentan como **indexadas** a efectos de **HOT**.
- Se combinan con expresiones, orden e `INCLUDE`; sobre tablas particionadas se crean por partición.
- Oracle los **emula** con índices basados en funciones que devuelven `NULL` (mejor con columnas virtuales) y ofrece **indexación parcial** de tablas particionadas.

---

## Referencias y documentación oficial

- [PostgreSQL — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [PostgreSQL — Indexes on Expressions; Unique Indexes; Combining Multiple Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL — CREATE INDEX (`WHERE predicate`)](https://www.postgresql.org/docs/current/sql-createindex.html) e [INSERT (`ON CONFLICT`, *index_predicate*)](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL — PREPARE (planes personalizados y genéricos) y `plan_cache_mode`](https://www.postgresql.org/docs/current/sql-prepare.html)
- [Oracle Database 19c — Administrator's Guide: Managing Indexes (function-based indexes)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-indexes.html)
- [Oracle Database 19c — VLDB and Partitioning Guide: Partial Indexes for Partitioned Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/)

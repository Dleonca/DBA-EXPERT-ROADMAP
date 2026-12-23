# Examen diario — Semana 24, Día 2: Reindex

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 24, Día 2: *Reindex*), `FUNDAMENTALS/S24D2_REINDEX.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de decisión y ejecución):**
  - Por qué se degrada un B-tree; mitigaciones (deduplicación, eliminación *bottom-up*).
  - Cuándo reconstruir y cuándo no.
  - Formas de `REINDEX`, opciones y bloqueos sin `CONCURRENTLY`.
  - Fases, esperas, restricciones y fallos de `REINDEX CONCURRENTLY`; alternativa de crear e intercambiar.
  - Recursos de una reconstrucción; `reindexdb`; medición (`pgstatindex`) y verificación (`amcheck`).
  - Construcción de un B-tree; índices inválidos.
  - Estrategia de reconstrucción; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Vacuum avanzado → Semana 24, Día 3; bloat de tablas → Día 4; logs → Día 5.
  - Reconstrucción de índices en Oracle → Semana 25.
  - Diseño de índices, GIN, GiST y parciales → Semana 35.
  - Replicación → Semana 44; particionamiento → Semana 68.

---

## Sección teórica

1. Explica cuatro causas de degradación de un índice B-tree. ¿Por qué la ausencia de fusión de páginas es determinante?

2. ¿Qué aportan la deduplicación (13+) y la eliminación *bottom-up* (14+)?

3. ¿En qué situaciones es obligatorio reconstruir un índice y en cuáles es un coste sin beneficio?

4. Explica los bloqueos de un `REINDEX` normal. ¿Por qué puede bloquear también consultas de lectura?

5. Describe las fases de `REINDEX CONCURRENTLY`. ¿Por qué una transacción larga sobre **otra** tabla puede retrasarlo?

6. ¿Qué queda en la base si `REINDEX CONCURRENTLY` falla y por qué es perjudicial dejarlo así?

7. ¿Cuándo preferirías crear un índice nuevo e intercambiarlo en lugar de `REINDEX CONCURRENTLY`? ¿Qué limitación tiene con las restricciones?

8. Explica qué recursos consume una reconstrucción y cómo se ajustan la memoria y el paralelismo.

9. ¿Qué mide `avg_leaf_density` y qué valor aproximado tiene un índice recién creado? ¿Qué coste tiene obtenerlo?

---

## Sección práctica

**Ejercicio 1. ¿Reconstruir?** Decide y justifica en cada caso:

a) Índice de 90 GB, densidad de hojas del 34 %, muy usado.
b) Índice de 40 GB, densidad del 45 %, `idx_scan = 0` desde hace un año.
c) Índice de 200 MB con densidad del 68 % en una tabla con claves UUID v4.
d) Índice sobre `apellido` tras actualizar `glibc`.
e) Índice `pedidos_fecha_idx_ccnew` con `indisvalid = false`.
f) Todos los índices, una vez al mes, "por prevención".

**Ejercicio 2. Ejecución en producción.** Hay que reconstruir un índice de 120 GB en una tabla de uso continuo, con dos réplicas.

a) ¿Qué orden usarías y con qué ajustes de sesión?
b) ¿Qué comprobarías antes (espacio, transacciones, réplicas)?
c) ¿Cómo seguirías el progreso?
d) ¿Qué impacto esperas en el WAL y en las réplicas?
e) ¿Qué comprobarías al terminar?
f) ¿Puedes incluirlo en un bloque `BEGIN … COMMIT`? Justifica.

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la acción:

a) Un `REINDEX CONCURRENTLY` lleva horas sin avanzar y no consume CPU.
b) Las escrituras de una tabla son más lentas y hay tres índices `_ccnew`.
c) Un desarrollador ejecutó `REINDEX TABLE pedidos` a mediodía y la aplicación se detuvo.
d) Un índice reconstruido vuelve a estar hinchado en dos semanas.
e) `CREATE UNIQUE INDEX CONCURRENTLY` falla por duplicados.

**Ejercicio 4. Estrategia.** Ordena y explica los pasos de un programa de reconstrucción para una base con 900 índices.

a) ¿Cómo detectarías candidatos sin leer todos los índices?
b) ¿Con qué confirmarías y sobre cuáles?
c) ¿Qué descartarías antes de reconstruir?
d) ¿Por qué hay que corregir la causa antes de reconstruir?
e) ¿Qué cambios de diseño plantearías para un patrón de cola y para claves UUID aleatorias?

**Ejercicio 5. Comparación.** Compara PostgreSQL y Oracle en:

a) Fusión de páginas y necesidad de reconstruir.
b) Reconstrucción en línea.
c) Compactación sin reconstruir.
d) Índices no utilizables.
e) Riesgo por intercalación.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Divisiones de página, borrados y actualizaciones, patrón cola, actualizaciones no HOT, transacciones largas. Sin fusión, el espacio de páginas medio vacías solo sirve para claves de ese rango. |
| T2 | Claves repetidas almacenadas como lista de TID (índices más pequeños); eliminar entradas de versiones muertas antes de dividir una página. |
| T3 | Obligatorio: corrupción, cambio de intercalación, índice inválido (o eliminarlo). Conveniente: hinchazón medida y relevante. Sin beneficio: reconstrucción rutinaria sin medir, o índices sin uso. |
| T4 | `SHARE` en la tabla (bloquea escrituras) y `ACCESS EXCLUSIVE` en el índice; el planificador abre todos los índices de la tabla, incluso para leer. |
| T5 | Catálogo (`_ccnew`) → construcción → esperar transacciones y segundo recorrido → validar e intercambiar → invalidar y eliminar el antiguo. En ciertos puntos espera a todas las transacciones en curso. |
| T6 | Índices inválidos `_ccnew`/`_ccold`: no se usan en consultas, pero se mantienen en cada escritura y ocupan espacio. `DROP INDEX CONCURRENTLY` y reintentar. |
| T7 | Para cambiar a la vez la definición (columnas, predicado, `INCLUDE`, `fillfactor`). No sirve directamente para los que respaldan claves primarias o únicas referenciadas. |
| T8 | Memoria (`maintenance_work_mem`), CPU (`max_parallel_maintenance_workers`), espacio para dos copias, WAL del índice completo y lectura de la tabla (dos veces con `CONCURRENTLY`). |
| T9 | Ocupación media de las hojas; ~90 %. `pgstatindex` lee el índice completo. |
| P1 | a) Sí, con `CONCURRENTLY`. b) No: eliminarlo tras comprobar réplicas y procesos periódicos. c) No: es la ocupación normal con inserciones aleatorias. d) Sí, obligatorio. e) Eliminarlo (`DROP INDEX CONCURRENTLY`) y reintentar la reconstrucción. f) No: medir primero. |
| P2 | a) `REINDEX INDEX CONCURRENTLY` con `maintenance_work_mem`, trabajadores paralelos y `lock_timeout`. b) >120 GB libres más temporales, sin transacciones largas, réplicas y archivado al día, horas valle. c) `pg_stat_progress_create_index`. d) ~120 GB de WAL: retraso de réplicas y archivado. e) `indisvalid`, tamaño, sin restos `_ccnew`/`_ccold`, réplicas. f) No: no se permite dentro de una transacción. |
| P3 | a) Espera a una transacción larga: localizarla y terminarla si procede. b) Reconstrucciones fallidas: eliminarlos. c) Bloqueo de escrituras y del índice: cancelarlo y usar `CONCURRENTLY`. d) No se corrigió la causa (transacciones largas, no HOT, cola, autovacuum). e) Queda inválido: eliminarlo, depurar duplicados y reintentar. |
| P4 | a) Estimación estadística sobre todos. b) `pgstatindex` solo en los candidatos grandes, usados e hinchados. c) Sin uso y duplicados: eliminarlos. d) Si no, la hinchazón vuelve. e) Cola: particionado con eliminación de particiones; UUID: claves secuenciales (UUID v7, identidad). |
| P5 | a) No y moderada frente a reutilización/`COALESCE` y rara. b) `REINDEX CONCURRENTLY` frente a `REBUILD ONLINE`. c) No frente a `SHRINK SPACE`/`COALESCE`. d) `indisvalid = false` frente a `UNUSABLE`. e) Con `libc` frente a reglas propias. |

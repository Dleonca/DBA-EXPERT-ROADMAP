# Examen diario — Semana 17, Día 4: Vacuum

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 17, Día 4: *Vacuum*), `FUNDAMENTALS/S17D4_VACUUM.md`.
- **Motores involucrados:** PostgreSQL.
- **Temas incluidos (nivel de operación y diagnóstico):**
  - `VACUUM` frente a `VACUUM FULL` (funcionamiento, bloqueo, espacio).
  - Fases de `VACUUM` (`pg_stat_progress_vacuum`) y pasadas múltiples por memoria de TID.
  - Optimizaciones (omisión de páginas, omisión de la limpieza de índices, modo de emergencia, congelamiento oportunista y anticipado, anillo de búferes, paralelismo de índices).
  - Congelamiento (`relfrozenxid`, `datfrozenxid`, edades de congelamiento, vacío agresivo, MultiXact, protección ante el reinicio circular).
  - Opciones de `VACUUM` y de `vacuumdb`.
  - Lo que actualiza `VACUUM`; bloqueos e interacción; control de coste.
  - `VACUUM` paso a paso; lectura de `VACUUM VERBOSE`; respuesta ante el riesgo de reinicio circular.
  - Cuándo ejecutarlo manualmente; `VACUUM FULL` y alternativas; qué impide su trabajo; monitoreo.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Autovacuum (disparo, trabajadores, ajuste por tabla) → Semana 17, Día 5.
  - Vacuum avanzado, bloat y reindex en mantenimiento → Semana 24.
  - MVCC profundo y *wraparound* → Semana 28; vacuum interno y *freeze* → Semana 30.
  - Replicación y ranuras → Semana 44.
  - `pg_repack` y operaciones en línea → Semana 71.

---

## Sección teórica

1. Compara `VACUUM` y `VACUUM FULL` en funcionamiento, bloqueo, espacio liberado y espacio adicional necesario.

2. Describe las fases de `VACUUM`. ¿Qué ocurre si la memoria para los TID se llena durante el recorrido del *heap*?

3. Explica la omisión de páginas mediante el mapa de visibilidad y la omisión de la limpieza de índices (14+). ¿Qué hace el modo de emergencia?

4. ¿Qué es una tupla congelada? Explica `relfrozenxid`, `vacuum_freeze_min_age`, `vacuum_freeze_table_age` y `autovacuum_freeze_max_age`.

5. ¿Qué es un vacío agresivo y en qué se diferencia de uno normal?

6. ¿Qué ocurre si la edad de los XID se acerca al límite? ¿Por qué los MultiXact tienen su propio riesgo?

7. Explica los bloqueos de `VACUUM` y su interacción con DML, DDL, páginas fijadas y el truncado del final.

8. Compara el control de coste de un `VACUUM` manual y de autovacuum. ¿Qué implica que el manual se ejecute a toda velocidad?

9. ¿Qué causas impiden que `VACUUM` elimine versiones muertas? ¿Cómo se manifiestan?

---

## Sección práctica

**Ejercicio 1. Interpretar `VACUUM VERBOSE`.**

```text
pages: 0 removed, 2301442 remain, 188210 scanned (8.18% of total)
tuples: 410224 removed, 48119822 remain, 950000 are dead but not yet removable
removable cutoff: 734600011, which was 18000000 XIDs old when operation ended
index scans: 3
WAL usage: 211034 records, 52011 full page images, 98110344 bytes
```

a) ¿Qué indica el porcentaje de páginas recorridas?
b) Interpreta `950000 are dead but not yet removable` junto con la línea `removable cutoff`.
c) ¿Qué causas investigarías y con qué vistas?
d) ¿Qué significa `index scans: 3` y cómo lo corregirías?
e) ¿Qué indica el uso de WAL?

**Ejercicio 2. Riesgo de reinicio circular.** `age(datfrozenxid)` de una base es de 1.400 millones y crece.

a) Explica el riesgo y los umbrales relevantes.
b) Enumera las causas que investigarías primero.
c) ¿Cómo atacarías primero las tablas más urgentes?
d) ¿Qué opciones de `VACUUM` acelerarían un congelamiento urgente?
e) ¿Qué hace PostgreSQL al acercarse al límite y qué harías si rechaza escrituras?
f) ¿Qué alertas configurarías para prevenirlo?

**Ejercicio 3. Cuándo y cómo ejecutar VACUUM.** Indica la operación adecuada:

a) Tras cargar 100 millones de filas en una tabla nueva.
b) Tras borrar el 30 % de una tabla.
c) Ante un mapa de visibilidad sospechoso de estar dañado.
d) Ante una tabla cuyo autovacuum se cancela continuamente.
e) Antes de una actualización mayor.
f) Un `VACUUM` manual en horario laboral satura la E/S.

**Ejercicio 4. Recuperar espacio.** Una tabla de 500 GB tiene un 60 % de espacio libre tras una purga.

a) ¿Devolverá `VACUUM` ese espacio al SO? Explica.
b) Compara `VACUUM FULL`, `CLUSTER`, `pg_repack`, `pg_squeeze` y `REINDEX CONCURRENTLY`.
c) ¿Qué comprobarías antes de reescribir la tabla?
d) ¿Qué espacio adicional necesitas?
e) ¿Qué requisito tiene `pg_repack`?

**Ejercicio 5. Monitoreo y herramientas.** Analiza:

a) ¿Cómo seguirías el progreso de un `VACUUM` en curso?
b) ¿Qué vistas muestran filas muertas, últimos vacíos y edades de congelamiento?
c) ¿Qué opciones de `vacuumdb` usarías para procesar en paralelo y por urgencia?
d) ¿Qué actualiza `VACUUM` en `pg_class`, `pg_database` y en `pg_xact`?
e) ¿Por qué `VACUUM (PARALLEL n)` no aplica a autovacuum y qué paraleliza?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | VACUUM: limpia en el lugar, SHARE UPDATE EXCLUSIVE, espacio reutilizable (solo devuelve el final), sin espacio extra. FULL: reescribe, ACCESS EXCLUSIVE, devuelve todo, necesita el tamaño final. |
| T2 | initializing → scanning heap → vacuuming indexes → vacuuming heap → cleanup → truncating → final cleanup. Alterna: limpia índices y heap con los TID acumulados y continúa (varias pasadas por índices). |
| T3 | Omite las páginas all-visible (en agresivo solo las all-frozen). Omite índices si hay ~2 % de páginas con punteros muertos. Failsafe: sin control de coste ni limpieza de índices, para congelar cuanto antes. |
| T4 | xmin "anterior a todo", visible para todos. XID más antiguo no congelado; edad mínima para congelar; edad que fuerza un vacío agresivo; edad que lanza autovacuum antiwraparound. |
| T5 | Recorre todas las páginas no congeladas (no solo las no visibles) para avanzar relfrozenxid. |
| T6 | Advertencias "must be vacuumed within" y, con ~3 M restantes, deja de asignar XID (rechaza escrituras). MultiXact usa identificadores de 32 bits propios (relminmxid). |
| T7 | Compatible con DML; incompatible con DDL, CIC, ANALYZE y otro VACUUM; omite páginas fijadas en vacíos normales; el truncado necesita ACCESS EXCLUSIVE breve y desiste si hay esperas. |
| T8 | Manual: delay 0 (toda velocidad); autovacuum: 2 ms con límite repartido. El manual puede saturar la E/S: fijar vacuum_cost_delay en la sesión. |
| T9 | Transacciones largas o abandonadas, preparadas, ranuras, réplicas con feedback, cancelaciones, coste restrictivo, memoria de TID: "dead but not yet removable" alto o vacíos lentos. |
| P1 | a) El VM permitió omitir más del 90 %. b) Horizonte retenido (18 M XID de antigüedad). c) backend_xmin en pg_stat_activity, pg_prepared_xacts, pg_replication_slots, réplicas con feedback. d) Memoria de TID insuficiente: subir maintenance/autovacuum_work_mem. e) Volumen de WAL con imágenes completas: impacto en archivado y réplicas. |
| P2 | a) Reinicio circular: failsafe 1.600 M y límite de ~2.000 M (freeze_max_age 200 M ya superado). b) Horizonte retenido: transacciones largas, preparadas, ranuras, réplicas. c) `vacuumdb --min-xid-age`. d) INDEX_CLEANUP OFF, sin coste, FREEZE. e) Advertencias y rechazo de escrituras: eliminar las retenciones y VACUUM (sin FULL) de las tablas más antiguas. f) Alertas de edad muy por debajo de los límites (también MultiXact). |
| P3 | a) VACUUM (FREEZE, ANALYZE) o COPY FREEZE. b) VACUUM (ANALYZE). c) DISABLE_PAGE_SKIPPING. d) VACUUM manual en ventana y revisar los bloqueos. e) Dejar las tablas limpias y congeladas. f) vacuum_cost_delay en la sesión o BUFFER_USAGE_LIMIT. |
| P4 | a) No, salvo las páginas vacías del final. b) FULL/CLUSTER: ACCESS EXCLUSIVE; pg_repack/pg_squeeze: bloqueos breves; REINDEX CONCURRENTLY solo índices. c) Que el espacio no se vaya a reutilizar pronto. d) El tamaño final (más el registro de cambios en pg_repack). e) Clave primaria o única. |
| P5 | a) pg_stat_progress_vacuum. b) pg_stat_user_tables, age(datfrozenxid/relfrozenxid), mxid_age. c) --jobs, --min-xid-age. d) relpages, reltuples, relallvisible, relfrozenxid, relminmxid; datfrozenxid; truncado de pg_xact/multixact. e) Solo el VACUUM manual; paraleliza la limpieza de índices. |

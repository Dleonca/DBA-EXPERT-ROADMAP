# Examen diario — Semana 24, Día 3: Vacuum avanzado

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 24, Día 3: *Vacuum avanzado*), `FUNDAMENTALS/S24D3_VACUUM_AVANZADO.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de diagnóstico y estrategia):**
  - `VACUUM` en tablas muy grandes (almacén de TID hasta la 16 y desde la 17, pasadas de índices, factores de duración).
  - Estrategia de congelamiento (tormentas de vacíos agresivos, tablas de solo inserción, umbrales absolutos, MultiXact).
  - `VACUUM` y las réplicas (conflictos, `hot_standby_feedback`, truncado).
  - Control del impacto (E/S, caché, WAL, bloqueos, trabajadores).
  - Casos especiales (particionadas, TOAST, temporales, objetos grandes, catálogos).
  - Reducir el trabajo desde el diseño (HOT, `fillfactor`, particionado, lotes).
  - Señales en `VACUUM VERBOSE`; por qué un autovacuum "no termina nunca"; vacío manual de recuperación.
  - Diagnóstico de autovacuum; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Medición y eliminación de bloat → Semana 24, Día 4; logs → Día 5.
  - MVCC, XID y *wraparound* internos → Semana 28; vacuum interno y *freeze* → Semana 30.
  - Replicación física y lógica → Semanas 44 y 45.
  - Particionamiento → Semana 68.
  - Fundamentos de `VACUUM` y autovacuum (ya evaluados en la Semana 17, Días 4 y 5) se dan por conocidos.

---

## Sección teórica

1. Explica por qué, hasta PostgreSQL 16, la memoria para los TID muertos determinaba el número de pasadas por los índices. ¿Qué cambió en la 17?

2. ¿Qué es una "tormenta de vacíos agresivos" y cómo se previene?

3. ¿Por qué las tablas de solo inserción eran un problema hasta la versión 12 y qué lo resolvió en la 13?

4. ¿Por qué un `scale_factor` proporcional es inadecuado en tablas enormes? ¿Qué alternativas hay por tabla y en la versión 18?

5. Explica el conflicto entre la limpieza del primario y las consultas de una réplica. ¿Qué coste tiene `hot_standby_feedback = on`?

6. ¿Por qué el truncado de páginas finales puede cancelar consultas en una réplica y cómo se evita?

7. ¿Cómo trata autovacuum la tabla padre particionada, las tablas temporales y los objetos grandes huérfanos?

8. ¿Cómo reducen las actualizaciones HOT el trabajo de `VACUUM` y qué condiciones exigen? ¿Qué papel tiene `fillfactor`?

9. ¿Por qué la edad de `relfrozenxid` puede crecer aunque los vacíos terminen correctamente?

---

## Sección práctica

**Ejercicio 1. Un vacío que no termina.** Tabla de 800 GB con 6 índices en PostgreSQL 15; `autovacuum_work_mem` = 64 MB. El registro muestra `index scans: 14` y, cada noche, `canceling autovacuum task`.

a) Explica la secuencia que impide que el vacío termine.
b) ¿Qué indica `index scans: 14` y qué ajustarías?
c) ¿Qué origina las cancelaciones y cómo lo resolverías?
d) Describe un vacío manual de recuperación, con las opciones que usarías.
e) ¿Qué ajuste permanente dejarías para esa tabla?
f) ¿Qué ganaría esta tabla con una actualización a la versión 17?

**Ejercicio 2. Interpretar la salida.** Explica qué significa cada línea y qué harías:

a) `tuples: 1200 removed, 90000000 remain, 38000000 are dead but not yet removable`.
b) `removable cutoff: 51200344, which was 96000000 XIDs old when operation ended`.
c) `index scans: 1`.
d) `pages: 45000 removed`.
e) `frozen: 812000 pages from table (71% of total)`.
f) En `pg_stat_activity`: `autovacuum: VACUUM app.eventos (to prevent wraparound)`.

**Ejercicio 3. Réplicas.** Una réplica atiende informes de hasta 40 minutos y los usuarios reciben `canceling statement due to conflict with recovery`.

a) Explica la causa.
b) Compara tres opciones: aceptar cancelaciones, aumentar `max_standby_streaming_delay` y activar `hot_standby_feedback`.
c) ¿Qué combinación propondrías y con qué protección?
d) ¿Qué vigilarías en el primario tras el cambio?
e) Si las cancelaciones coinciden con el truncado de una tabla, ¿qué ajustarías?

**Ejercicio 4. Elegir la estrategia.** Indica la medida más adecuada y por qué:

a) Tras cargar 2.000 millones de filas históricas que no cambiarán.
b) Veinte tablas grandes que alcanzarán `autovacuum_freeze_max_age` la misma semana.
c) Una tabla de sesiones con actualizaciones constantes de una columna no indexada.
d) Una tabla de eventos que se purga cada mes con un `DELETE` de 300 millones de filas.
e) Consultas mal estimadas sobre una tabla particionada cuyas particiones están analizadas.
f) `mxid_age` creciente en una tabla referenciada por muchas claves foráneas.

**Ejercicio 5. Diagnóstico y comparación.** Analiza:

a) ¿Cómo sabrías si todos los trabajadores de autovacuum están ocupados?
b) ¿Cómo distinguirías un vacío normal de uno para prevenir el reinicio circular?
c) ¿Cómo comprobarías si el vacío limpia de verdad?
d) ¿Por qué un `VACUUM` manual puede saturar la E/S y uno automático no?
e) Compara PostgreSQL y Oracle en necesidad de limpieza, conflictos con réplicas y congelamiento.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | *Array* limitado por la memoria y a 1 GB: al llenarse se recorren todos los índices y se vacía. En la 17, almacén en árbol *radix* mucho más compacto y sin ese límite. |
| T2 | Muchas tablas cargadas en la misma época alcanzan el umbral a la vez. Congelar tras las cargas y escalonar vacíos manuales en horas valle. |
| T3 | Sin filas muertas no se alcanzaba el umbral, hasta el vacío agresivo. Umbrales por inserciones (`autovacuum_vacuum_insert_*`). |
| T4 | El 20 % de 1.000 millones son 200 millones de filas muertas. Umbral absoluto por tabla; en la 18, `autovacuum_vacuum_max_threshold`. |
| T5 | El WAL elimina versiones que la consulta necesita: espera `max_standby_streaming_delay` y la cancela. El *feedback* traslada el horizonte al primario: hinchazón si hay consultas largas. |
| T6 | El bloqueo `ACCESS EXCLUSIVE` se reproduce en la réplica. `vacuum_truncate = off` en la tabla (o `TRUNCATE OFF`). |
| T7 | Limpia y analiza las particiones, no el padre (`ANALYZE` manual); no accede a las temporales; no elimina los huérfanos (`vacuumlo`). |
| T8 | No crean entradas de índice y se podan dentro de la página. Espacio en la misma página y no modificar columnas indexadas; `fillfactor` < 100 reserva ese espacio. |
| T9 | El horizonte está retenido: las tuplas no visibles para todos no pueden congelarse. |
| P1 | a) Coste lento + poca memoria → muchas pasadas de 6 índices → más filas muertas → cancelación por DDL → vuelta a empezar. b) Memoria de TID insuficiente: subir `autovacuum_work_mem` (hasta 1 GB). c) Un DDL o `LOCK TABLE` nocturno: reprogramarlo. d) Comprobar el horizonte; `maintenance_work_mem` = 1 GB; `VACUUM (VERBOSE, PARALLEL n)` en horas valle, vigilando progreso, WAL y réplicas. `BUFFER_USAGE_LIMIT` no existe en la 15 (16+). e) Umbral absoluto y límite de coste por tabla; revisar índices sin uso. f) Muchas menos pasadas con la misma memoria. |
| P2 | a) Horizonte retenido: buscar quién. b) Transacción, *slot* o réplica muy antiguos. c) Memoria suficiente. d) Truncó páginas finales (bloqueo breve). e) Mucho trabajo de congelamiento: WAL. f) Vacío forzoso: no se cancela por conflictos; investigar por qué se llegó ahí. |
| P3 | a) El primario limpió versiones que la consulta necesitaba. b) Consultas fallidas; retraso de la réplica; hinchazón en el primario. c) P. ej., *feedback* con `statement_timeout` en la réplica (o una réplica dedicada con mayor retraso). d) Hinchazón y edad del horizonte. e) `vacuum_truncate = off`. |
| P4 | a) `VACUUM (FREEZE, ANALYZE)`. b) Congelamientos manuales escalonados. c) `fillfactor` menor para favorecer HOT. d) Particionado por tiempo y eliminar particiones. e) `ANALYZE` del padre. f) Vigilar miembros de MultiXact, reducir bloqueos compartidos y vaciar la tabla. |
| P5 | a) `backend_type = 'autovacuum worker'` frente a `autovacuum_max_workers`. b) `(to prevent wraparound)` en `query`. c) "dead but not yet removable". d) El manual no aplica control de coste por defecto (`vacuum_cost_delay = 0`). e) Imprescindible frente a inexistente; conflictos frente a lectura con *undo* replicado y posible `ORA-01555`; XID de 32 bits frente a SCN sin congelamiento. |

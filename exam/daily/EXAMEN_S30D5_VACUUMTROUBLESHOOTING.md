# Examen diario — Semana 30, Día 5: Vacuum troubleshooting

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 30, Día 5: *Vacuum troubleshooting*), `FUNDAMENTALS/S30D5_VACUUM_TROUBLESHOOTING.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de diagnóstico integrado):**
  - Árbol de síntomas de `VACUUM` y autovacuum.
  - No se ejecuta; no da abasto; no elimina nada; se cancela; no termina; falla con errores.
  - Impacto en la carga y en las réplicas.
  - Edad de XID creciente; problemas con `VACUUM FULL` y con los catálogos.
  - Kit de consultas y configuración de diagnóstico; principios de actuación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Internals de Oracle → Semanas 31 a 34.
  - Optimización de consultas e índices → Semanas 35 y 36.
  - Restauración ante corrupción → Semanas 40 y 41; operación de réplicas → Semana 44.
  - Paneles y alertas centralizadas → Semana 60.
  - El detalle de cada mecanismo (Semana 30, Días 1 a 4) se da por conocido.

---

## Sección teórica

1. Describe el árbol de diagnóstico de la limpieza. ¿Cuál es la primera pregunta y por qué?

2. ¿Cómo distingues en el registro entre "no se ejecuta", "no da abasto" y "no elimina nada"?

3. Enumera cinco posibles causas de un horizonte retenido y la vista donde se comprueba cada una.

4. ¿Por qué ejecutar más `VACUUM` no ayuda si el horizonte está retenido?

5. Interpreta las esperas `VacuumDelay`, `BufferPin` y `Lock:relation` en un trabajador.

6. ¿Por qué un `VACUUM` que siempre falla en una misma tabla es urgente?

7. ¿Qué combinación de síntomas indica memoria insuficiente en la versión 16?

8. ¿Cómo puede `VACUUM` perjudicar a las réplicas y qué compromiso plantea cada mitigación?

9. ¿Qué configuración previa facilita el diagnóstico y qué aporta cada parámetro?

---

## Sección práctica

**Ejercicio 1. Interpretar el registro.** Identifica el problema y el siguiente paso:

a) `tuples: 120 removed, 31203112 remain, 4120331 are dead but not yet removable; removable cutoff: 88123150, which was 38211004 XIDs old`
b) `index scans: 4` y una duración de 6 horas.
c) `ERROR: canceling autovacuum task` en la misma tabla cada quince minutos.
d) `ERROR: invalid page in block 88123 of relation …`, siempre en la misma tabla.
e) `automatic aggressive vacuum to prevent wraparound of table …`, con un `ALTER TABLE` esperando.
f) Ningún mensaje de esa tabla en dos semanas, con millones de filas muertas.

**Ejercicio 2. Caso: 6 horas.** Un autovacuum en la versión 16 dura 6 horas. El trabajador espera en `VacuumDelay` el 85 % del tiempo; hay seis trabajadores activos con límite de coste 200; el registro indica `index scans: 4`.

a) Calcula el límite por trabajador.
b) ¿Cuánto duraría aproximadamente sin esperas de coste, si el resto no cambiase?
c) Identifica los dos problemas y su orden de importancia.
d) Propón cambios concretos e indica cuáles se aplican sin reinicio.
e) ¿Qué riesgo tiene eliminar por completo el control de coste?
f) ¿Cómo comprobarías la mejora?

**Ejercicio 3. Caso: base pequeña, edad enorme.** `age(datfrozenxid)` de una base de 3 GB es de 1.500 millones. Las tablas de usuario tienen edades inferiores a 60 millones.

a) ¿Qué objetos buscarías y con qué consulta?
b) La relación más antigua es `pg_temp_31.tmp_trabajo`. Explica la causa.
c) ¿Por qué autovacuum no lo resuelve? ¿En qué caso sí eliminaría una tabla temporal?
d) ¿Cuál es la acción y qué hay que ejecutar después?
e) ¿Cómo evitarías la repetición?

**Ejercicio 4. Decidir la acción.** Para cada retención, indica qué comprobarías antes de actuar y cómo la eliminarías:

a) Una sesión `idle in transaction` de un analista desde el viernes.
b) Un *slot* físico inactivo desde hace tres semanas.
c) Una fila en `pg_prepared_xacts` de hace 10 días.
d) Una réplica con `hot_standby_feedback` y un informe de 9 horas.
e) Una copia lógica en curso.
f) Solo crecen `pg_class` y `pg_attribute`, y hay un *slot* lógico sin consumidor.

**Ejercicio 5. Criticar soluciones.** Valora cada propuesta y corrígela:

a) "La tabla está hinchada: `VACUUM FULL` esta tarde."
b) "Hemos ejecutado `VACUUM FULL` y no se ha reducido; repitámoslo."
c) "Autovacuum molesta a mediodía: lo desactivamos en esa tabla."
d) "El `ALTER TABLE` espera por un vacío anti-reinicio: lo mato cada vez que aparezca."
e) "Subamos a la vez los trabajadores, el coste, la memoria y los umbrales, y vemos."
f) Escribe un procedimiento de diagnóstico de una página para el equipo de guardia.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | ¿Se ejecuta? → ¿termina? → ¿elimina? → ¿llega a tiempo? → ¿perjudica? Cada respuesta lleva a causas distintas. |
| T2 | Sin entradas ni `last_autovacuum`; ejecuciones completas con `n_dead_tup` creciente entre ellas; muchas filas "dead but not yet removable". |
| T3 | Sesiones (`pg_stat_activity`), preparadas (`pg_prepared_xacts`), *slots* (`pg_replication_slots`), réplicas con *feedback* (`pg_stat_replication`), copias en curso (la sesión de la herramienta). |
| T4 | Las versiones siguen siendo necesarias para alguna instantánea: solo consumiría E/S. |
| T5 | Control de coste; un vacío agresivo espera una página fijada por otra sesión; otra operación tiene la tabla. |
| T6 | No avanza su `relfrozenxid`: lleva al reinicio circular. |
| T7 | Más de una pasada de índices, con fases repetidas de limpieza de índices. |
| T8 | Conflictos y retraso por WAL. *Feedback*: hinchazón en el primario; tiempos de espera: retraso; sin truncado: no devuelve espacio. |
| T9 | `log_autovacuum_min_duration` (detalle), `track_io_timing` (E/S), `log_lock_waits` (bloqueos), `track_cost_delay_timing` en la 18 (esperas). |
| P1 | a) Horizonte retenido: buscar quién. b) Almacén insuficiente: memoria, versión 17. c) Bloqueos incompatibles: identificar el proceso. d) Corrupción: conservar evidencias, `amcheck`, almacenamiento, plan de restauración. e) Vacío que no cede: dejarlo terminar y reprogramar el DDL. f) No se ejecuta: `reloptions`, umbral, contadores, trabajadores. |
| P2 | a) ≈ 33. b) ≈ 0,15 × 6 h = 54 min. c) Coste primero; después memoria. d) `autovacuum_vacuum_cost_limit` ≈ 2.000 (también por tabla) y `autovacuum_work_mem = 1GB`: ambos con recarga. e) Saturar el almacenamiento y afectar a las consultas. f) Duración, `index scans`, esperas y latencia de la aplicación, antes y después. |
| P3 | a) `pg_class` con `relkind IN ('r','t','m')`, sin excluir temporales ni catálogos, por `age(relfrozenxid) DESC`. b) Tabla temporal creada por una sesión que sigue conectada desde hace semanas. c) No accede a los búferes privados de otra sesión; solo elimina las huérfanas, cuya sesión ya no existe. d) Avisar y terminar la sesión; después, `VACUUM` para recalcular `datfrozenxid`. e) Vida máxima en el *pool* y vigilancia de temporales antiguas. |
| P4 | a) Responsable y trabajo pendiente; `pg_terminate_backend`. b) Si la réplica existe y puede reconstruirse; `pg_drop_replication_slot`. c) Estado de la transacción global; `COMMIT`/`ROLLBACK PREPARED`. d) Prioridad del informe; límites de tiempo o réplica dedicada. e) Dejarla terminar si es necesaria; moverla a una réplica u otra hora. f) `catalog_xmin`: confirmar con el consumidor y eliminar el *slot*. |
| P5 | a) Bloquea toda la tabla: medir, corregir la causa y usar `pg_repack`. b) Hay un horizonte retenido: despejarlo antes. c) Empeora el problema: ajustar el coste o vaciar en horas valle. d) Volverá a lanzarse y aumenta el riesgo: permitir que termine. e) No se sabrá qué funcionó: un cambio cada vez. f) Debe incluir árbol, consultas, umbrales, acciones seguras y escalado, con el horizonte en primer lugar. |

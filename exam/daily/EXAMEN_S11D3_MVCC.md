# Examen diario — Semana 11, Día 3: MVCC

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 11, Día 3: *MVCC*), `FUNDAMENTALS/S11D3_MVCC.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de funcionamiento y operación):**
  - Instantáneas (`xmin`/`xmax`/`xip` frente a SCN; por sentencia o por transacción).
  - Cabecera de tupla y operaciones en PostgreSQL; reglas de visibilidad y bits de pista.
  - Cambio en el lugar y undo en Oracle; ITL; lectura consistente y bloques CR; lectura consistente frente a lectura actual.
  - Componentes de MVCC en PostgreSQL (VACUUM, mapa de visibilidad y de espacio libre, poda de página).
  - Filas muertas, horizonte y lo que lo retiene; `VACUUM` frente a `VACUUM FULL`/`pg_repack`.
  - Actualizaciones HOT y `fillfactor`; congelamiento y reinicio circular de XID (parámetros de *freeze*); autovacuum y su ajuste básico.
  - Componentes de MVCC en Oracle (undo, `UNDO_RETENTION`, `RETENTION GUARANTEE`); estados del undo, `ORA-01555` y `ORA-30036`.
  - Flashback Query.
  - Actualización paso a paso en ambos motores; limpieza diferida de bloques; coherencia de escritura (EvalPlanQual frente a reinicio de sentencia).
  - MVCC en réplicas (conflictos, `hot_standby_feedback`); MVCC e índices (exploraciones solo de índice).
  - Hinchazón; dimensionamiento del undo (`V$UNDOSTAT`); transacciones largas; patrón de escritura según el motor.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Niveles de aislamiento y anomalías → Semana 11, Día 4; locks y deadlocks → Semana 11, Día 5.
  - Vacuum y autovacuum como administración → Semana 17; mantenimiento, bloat y reindex → Semana 24.
  - Undo como administración → Semana 20.
  - MVCC profundo, tuplas, mapa de visibilidad, XID y wraparound → Semana 28; vacuum interno y freeze → Semana 30.
  - Undo internals y consistencia de lectura → Semana 33.
  - Índices → Semana 35; planes de ejecución → Semana 36.
  - Flashback como recuperación → Semana 43; réplicas → Semanas 44 y 47; particionamiento → Semana 68.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica cómo representa cada motor una instantánea. ¿Cuándo se toma según el nivel de aislamiento? ¿Qué garantiza la lectura consistente a nivel de sentencia?

2. Describe los campos `xmin`, `xmax` y `ctid` de una tupla. ¿Por qué un `UPDATE` en PostgreSQL es físicamente un `INSERT` más un `DELETE` lógico?

3. Explica las reglas de visibilidad simplificadas de PostgreSQL y el papel de los bits de pista. ¿Por qué la primera lectura tras una carga masiva puede generar escrituras?

4. Explica cómo mantiene Oracle una sola versión de cada fila y cómo reconstruye versiones anteriores con la ITL y el undo. ¿Qué coste tienen los bloques CR?

5. ¿Qué es una fila muerta y qué es el horizonte? Enumera cuatro causas que retienen el horizonte y explica por qué una sola transacción abierta afecta a toda la base.

6. ¿Qué es una actualización HOT, qué condiciones requiere y qué beneficios aporta? ¿Cómo se favorece?

7. Explica el congelamiento y por qué es necesario. ¿Qué hace PostgreSQL si la edad de los XID se acerca al límite?

8. Explica los estados del undo y las causas de `ORA-01555`. ¿Qué es el *fetch across commit*? ¿Qué indica `ORA-30036`?

9. Compara la coherencia de escritura en lectura confirmada en ambos motores (EvalPlanQual frente a reinicio de sentencia). ¿Qué ocurre en los niveles serializables?

---

## Sección práctica

**Ejercicio 1. Seguir una actualización.** La fila `(id=7, saldo=100)` fue creada por el XID 900 confirmado. La transacción 1000 ejecuta `UPDATE cuenta SET saldo = 80 WHERE id = 7` con actualización HOT.

a) Describe el estado de las dos versiones (`xmin`, `xmax`, `ctid`) en la página.
b) ¿Qué ve la propia transacción, otra sesión antes del `COMMIT`, otra en lectura confirmada después del `COMMIT` y una transacción en lectura repetible iniciada antes del `COMMIT`?
c) ¿Cuándo se eliminará la versión antigua y qué mecanismo lo hará?
d) Describe la misma operación en Oracle: ITL, byte de bloqueo y undo. ¿Qué ve una consulta iniciada antes del `COMMIT` y todavía en curso?

**Ejercicio 2. Hinchazón y horizonte en PostgreSQL.** Una base muy activa muestra tablas e índices que crecen sin parar y autovacuum ejecutándose constantemente sin reducir `n_dead_tup`.

a) Enumera los lugares donde buscarías la causa del horizonte retenido (vistas y columnas).
b) Se encuentra una réplica con `hot_standby_feedback = on` ejecutando informes de seis horas. Explica el efecto y las alternativas.
c) Una vez eliminada la causa, ¿reduce `VACUUM` el tamaño de los archivos? ¿Cómo se recupera el espacio y qué inconveniente tiene cada opción?
d) Una tabla con muchos `UPDATE` tiene un porcentaje bajo de actualizaciones HOT. ¿Qué revisarías?
e) ¿Qué riesgo tiene desactivar autovacuum en una tabla grande?

**Ejercicio 3. Undo en Oracle.** Un informe nocturno de tres horas falla con `ORA-01555`.

a) Enumera las causas posibles según el material.
b) ¿Qué columnas de `V$UNDOSTAT` revisarías?
c) Calcula conceptualmente el espacio de undo necesario si se generan 2.000 bloques de undo por segundo de 8 KB y la consulta más larga dura 3 horas.
d) ¿Qué aporta `RETENTION GUARANTEE` y qué riesgo introduce?
e) Un proceso recorre un cursor sobre una tabla y confirma cada 100 filas que actualiza en esa misma tabla. ¿Por qué es propenso a `ORA-01555`?

**Ejercicio 4. Réplicas e índices.** Analiza:

a) En una réplica PostgreSQL, una consulta falla con `canceling statement due to conflict with recovery`. Explica la causa y las dos opciones de configuración, con sus efectos.
b) ¿Cómo maneja Oracle Active Data Guard las lecturas consistentes en la standby y qué error pueden sufrir sus consultas largas?
c) `EXPLAIN ANALYZE` muestra un *Index Only Scan* con muchos `Heap Fetches`. ¿Por qué?
d) ¿Por qué en PostgreSQL los índices no tienen información de visibilidad y qué implica?

**Ejercicio 5. Elegir el patrón según el motor.** Analiza el impacto en cada motor y la recomendación:

a) Un contador actualizado miles de veces por segundo en una única fila.
b) Un `UPDATE` de todas las filas de una tabla de 500 millones de filas.
c) Un `DELETE` mensual del 20 % de las filas más antiguas.
d) Recuperar en Oracle filas borradas por error hace 10 minutos. ¿Existe equivalente en PostgreSQL?
e) Resume las diferencias de conjunto entre ambos motores: almacenamiento de versiones, `ROLLBACK`, mantenimiento y error característico.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | PG: xmin, xmax y xip; Oracle: un SCN. Por sentencia en READ COMMITTED; por transacción en RR, SERIALIZABLE o READ ONLY. Todas las filas de una sentencia se leen con la misma instantánea. |
| T2 | xmin = creó; xmax = borró, reemplazó o bloqueó; ctid = versión siguiente. Marca xmax en la antigua y escribe una versión nueva completa. |
| T3 | xmin confirmado y anterior, y xmax nulo, abortado, en curso o solo bloqueo. Los bits de pista evitan consultar `pg_xact`; la primera lectura los fija y ensucia páginas. |
| T4 | Cambio en el lugar, ITL con XID y UBA, byte de bloqueo; un bloque CR aplica el undo hasta el SCN de la instantánea. Cuesta CPU y lecturas de undo (`consistent gets`, undo records applied). |
| T5 | Ninguna instantánea puede verla; el horizonte es el xmin más antiguo que se necesita. Transacciones largas o abandonadas, consultas RR largas, ranuras, réplicas con feedback, preparadas. VACUUM no limpia nada posterior al horizonte en ninguna tabla. |
| T6 | Sin columnas indexadas cambiadas y con espacio en la misma página: sin nuevas entradas de índice y con poda. `fillfactor` < 100 y evitar índices innecesarios. |
| T7 | XID de 32 bits circular: las tuplas antiguas parecerían futuras. Se congelan con los parámetros de freeze y autovacuum forzado. Avisos y, finalmente, deja de asignar XID (rechaza escrituras). |
| T8 | ACTIVE nunca se sobrescribe; UNEXPIRED se intenta conservar; EXPIRED es reutilizable. Causas: consulta más larga que la retención, undo pequeño, fetch across commit, limpieza diferida. Fetch across commit: el proceso libera undo que su propio cursor necesitará. `ORA-30036`: undo insuficiente para las transacciones activas. |
| T9 | PG sigue `ctid` y reevalúa el WHERE en la última versión (sin reiniciar la sentencia). Oracle reinicia la sentencia con una instantánea nueva si cambiaron las columnas de búsqueda. RR/SERIALIZABLE: `40001` / `ORA-08177`. |
| P1 | a) (12,3) xmin=900 xmax=1000 ctid→(12,5); (12,5) xmin=1000 xmax=0. b) 80; 100; 80; 100. c) Cuando ninguna instantánea la vea: poda de página o VACUUM. d) ITL activa con XID y UBA, fila bloqueada por ITL1, undo "saldo era 100"; la consulta iniciada antes ve 100 mientras exista el undo. |
| P2 | a) `pg_stat_activity` (backend_xmin, xact_start), `pg_replication_slots`, `pg_stat_replication.backend_xmin`, `pg_prepared_xacts`. b) Bloat en el primario: desactivar feedback y aceptar cancelaciones o retraso, o usar otra réplica. c) No: `pg_repack` (en línea), `VACUUM FULL`/`CLUSTER` (bloqueo exclusivo). d) `fillfactor` e índices sobre columnas actualizadas. e) Bloat y wraparound. |
| P3 | a) Retención efectiva menor, undo pequeño, fetch across commit, limpieza diferida. b) `MAXQUERYLEN`, `TUNED_UNDORETENTION`, `SSOLDERRCNT`, `UNDOBLKS`, `UNEXPIREDBLKS`. c) 2.000 × 10.800 × 8 KB ≈ 165 GB. d) Garantiza la retención, pero las transacciones nuevas pueden fallar por espacio. e) Genera y libera undo que su propio cursor necesita. |
| P4 | a) VACUUM del primario elimina versiones que la consulta necesita. `max_standby_streaming_delay` retrasa y luego cancela; `hot_standby_feedback` evita cancelaciones a costa de bloat en el primario. b) Undo replicado con query SCN; `ORA-01555`. c) Páginas no marcadas all-visible: VACUUM al día. d) Hay que visitar el heap para la visibilidad; depende del mapa de visibilidad. |
| P5 | a) PG: muchas versiones y bloat (HOT y poda ayudan); Oracle: undo y redo por actualización; evitar la fila caliente (deltas). b) PG duplica tabla e índices sin HOT: tabla nueva o lotes con VACUUM; Oracle: undo enorme, lotes. c) Particionar y eliminar particiones. d) Flashback Query `AS OF TIMESTAMP`; PG no: copia más PITR. e) Tabla frente a undo; instantáneo frente a proporcional; VACUUM frente a dimensionar el undo; bloat/wraparound frente a `ORA-01555`/`30036`. |

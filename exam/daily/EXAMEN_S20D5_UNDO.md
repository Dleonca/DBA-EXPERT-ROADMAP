# Examen diario — Semana 20, Día 5: Undo

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 20, Día 5: *Undo*), `FUNDAMENTALS/S20D5_UNDO.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de administración, dimensionamiento y diagnóstico):**
  - Gestión automática del *undo* (`UNDO_MANAGEMENT`, `UNDO_TABLESPACE`, segmentos, tabla de transacciones, XID).
  - Estados de las extensiones (`ACTIVE`, `UNEXPIRED`, `EXPIRED`) y orden de búsqueda de espacio.
  - Retención (`UNDO_RETENTION`, retención autoajustada en tablespace autoextensible y fijo, `RETENTION GUARANTEE`).
  - *Undo* temporal; *undo* en CDB (local y compartido) y RAC; *undo* y funcionalidades *Flashback*.
  - Vistas (`V$UNDOSTAT`, `DBA_UNDO_EXTENTS`, `V$TRANSACTION`, `V$FAST_START_TRANSACTIONS`); Undo Advisor; fórmula de dimensionamiento.
  - *Undo* por operación; `ORA-01555` desde el punto de vista del DBA; reversión de transacciones grandes.
  - Buenas prácticas; cambio del tablespace de *undo*; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Usuarios, roles y auditoría → Semana 21.
  - AWR (`DBA_HIST_UNDOSTAT`) → Semana 23; mantenimiento de Oracle → Semana 25.
  - Internals de undo, consistencia de lectura y locks → Semana 33.
  - Flashback Database y recuperación → Semanas 42 y 43; Active Data Guard → Semanas 47 y 48; RAC → Semana 49.

---

## Sección teórica

1. Explica la gestión automática del *undo*: tablespace, segmentos, tabla de transacciones y XID. ¿Cómo se asigna una transacción a un segmento?

2. Explica los estados `ACTIVE`, `UNEXPIRED` y `EXPIRED` de las extensiones. ¿En qué orden busca Oracle espacio para una transacción y cuándo aparece `ORA-30036`?

3. Explica `UNDO_RETENTION` y la retención autoajustada en un tablespace autoextensible y en uno de tamaño fijo.

4. ¿Qué hace `RETENTION GUARANTEE`, cuándo tiene sentido y qué precio tiene?

5. ¿Qué es el *undo* temporal y qué ventajas aporta?

6. Compara el *undo* local y el compartido en una CDB. ¿Cómo se organiza el *undo* en RAC?

7. ¿Qué funcionalidades *Flashback* dependen del *undo* y cuáles no?

8. ¿Cuánto *undo* genera `INSERT`, `UPDATE`, `DELETE` y los índices? ¿Por qué un `DELETE` masivo es costoso?

9. ¿Qué ocurre al revertir una transacción grande (explícitamente, al matar la sesión y tras una caída)? ¿Por qué matar la sesión no libera los bloqueos de inmediato?

---

## Sección práctica

**Ejercicio 1. Dimensionamiento.** `V$UNDOSTAT` muestra, en el intervalo de mayor consumo, `UNDOBLKS = 360.000` en 10 minutos; la consulta más larga (`MAXQUERYLEN`) es de 2 horas; el bloque es de 8 KB; se quiere Flashback Query de 3 horas.

a) Calcula los bloques de *undo* por segundo en la punta.
b) ¿Qué retención deseada usarías y por qué?
c) Calcula el tamaño aproximado del tablespace de *undo*.
d) ¿Elegirías tamaño fijo o autoextensible? ¿Con qué precaución?
e) ¿Activarías `RETENTION GUARANTEE`? Justifica.
f) ¿Qué herramienta de Oracle recomendaría el tamaño?

**Ejercicio 2. ORA-01555.** Un informe de 90 minutos falla con `ORA-01555`.

a) ¿Qué indicadores de `V$UNDOSTAT` revisarías y qué significan `SSOLDERRCNT`, `UNXPSTEALCNT` y `TUNED_UNDORETENTION`?
b) Si `MAXQUERYLEN` supera `TUNED_UNDORETENTION`, ¿qué harías?
c) Si `UNXPSTEALCNT` es mayor que 0, ¿qué indica?
d) El código del proceso confirma cada 1.000 filas mientras recorre un cursor sobre la misma tabla. ¿Qué patrón es y cómo se corrige?
e) El error aparece en consultas sobre una tabla recién cargada. ¿Por qué y qué harías?
f) ¿Dónde obtendrías el `SQL_ID` y la duración de la consulta afectada?

**Ejercicio 3. Transacciones y espacio.** Analiza:

a) Una transacción falla con `ORA-30036`. ¿Qué causas investigarías?
b) Una sesión lleva 4 horas con un `UPDATE` masivo. ¿Cómo verías cuánto *undo* usa y cuánto falta si la matas?
c) Tras una caída, la base abre pero hay transacciones revirtiéndose. ¿Cómo verías el progreso?
d) ¿Qué riesgo tiene un tablespace de *undo* autoextensible sin `MAXSIZE`?
e) ¿Cómo reducirías las necesidades de *undo* de una carga masiva?

**Ejercicio 4. Cambio de tablespace y CDB.** Analiza:

a) El tablespace de *undo* ocupa 400 GB tras una operación excepcional. Describe el procedimiento para reducirlo.
b) ¿Qué estado tiene el tablespace antiguo tras la conmutación y cuándo puede eliminarse?
c) ¿Cómo comprobarías si una CDB usa *undo* local y cómo lo activarías?
d) ¿Qué operaciones de PDB requieren *undo* local?
e) ¿Cómo se configura `UNDO_TABLESPACE` en un RAC de dos instancias?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Dónde se guardan las versiones anteriores y cómo se limpian.
b) Efecto de las consultas largas y de las transacciones largas.
c) Coste de un `ROLLBACK` y recuperación tras caída.
d) Consultas "en el pasado".
e) ¿Por qué el `ORA-01555` de Oracle y la hinchazón de PostgreSQL son dos caras del mismo problema?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | AUTO por defecto; un UNDO_TABLESPACE activo por instancia; segmentos _SYSSMU automáticos; tabla de transacciones con slots (estado, SCN de commit, último undo); XID = segmento+slot+secuencia. Se asigna a un segmento en su primer cambio. |
| T2 | ACTIVE: no confirmado (nunca reutilizable); UNEXPIRED: dentro de la retención; EXPIRED: reutilizable. Libre del segmento → EXPIRED → autoextender → robar EXPIRED de otros → UNEXPIRED (sin garantía) → ORA-30036. |
| T3 | Objetivo mínimo (900 s). Autoextensible: algo más que la consulta más larga (y ≥ UNDO_RETENTION), crece hasta MAXSIZE; fijo: el máximo posible con el espacio (UNDO_RETENTION solo actúa con garantía). |
| T4 | UNEXPIRED nunca se reutiliza: las transacciones fallan antes. Para Flashback o consultas críticas con alcance garantizado; precio: ORA-30036. |
| T5 | Undo de las GTT en el temporal (TEMP_UNDO_ENABLED): menos undo y redo, DML de GTT en Active Data Guard. |
| T6 | Local: un undo por PDB (clon en caliente, relocate, flashback de PDB); compartido: uno en la raíz. RAC: uno por instancia (UNDO_TABLESPACE con SID). |
| T7 | Dependen: Flashback Query, Versions, Transaction Query, Table. No: Drop (papelera), Database (registros en FRA), Data Archive. |
| T8 | INSERT poco (rowid), UPDATE valores anteriores, DELETE la fila completa, índices entradas por cada cambio. El DELETE guarda filas completas y se multiplica con los índices. |
| T9 | La propia sesión (puede tardar tanto o más); PMON/SMON (sesión KILLED hasta terminar); fast-start parallel rollback con la base abierta. Los bloqueos se mantienen hasta terminar la reversión. |
| P1 | a) 360.000/600 = 600 bloques/s. b) 3 h (10.800 s): cubre la consulta de 2 h y el flashback. c) 10.800 × 600 × 8 KB ≈ 49 GB (más margen). d) Fijo bien dimensionado o autoextensible con MAXSIZE. e) Solo si el flashback de 3 h es requisito (riesgo de ORA-30036). f) Undo Advisor. |
| P2 | a) SSOLDERRCNT (errores 01555), UNXPSTEALCNT (robos de UNEXPIRED), TUNED_UNDORETENTION (retención real). b) Aumentar el undo (o UNDO_RETENTION con autoextensible). c) Falta espacio: más undo. d) Fetch across commit: procesar por conjuntos o no confirmar sobre la misma tabla. e) Limpieza diferida de bloques: estadísticas o recorrer la tabla tras la carga. f) Alert log y MAXQUERYSQLID. |
| P3 | a) Undo insuficiente, garantía activa, transacción enorme, MAXSIZE alcanzado. b) V$TRANSACTION.USED_UBLK/USED_UREC: revertir puede tardar lo mismo. c) V$FAST_START_TRANSACTIONS (UNDOBLOCKSDONE/TOTAL), USED_UREC decreciente. d) Una transacción descontrolada llena el almacenamiento. e) Lotes confirmados o carga directa. |
| P4 | a) CREATE UNDO TABLESPACE nuevo → ALTER SYSTEM SET undo_tablespace → esperar → DROP del antiguo. b) PENDING OFFLINE mientras tenga transacciones activas o undo necesario. c) DATABASE_PROPERTIES LOCAL_UNDO_ENABLED; ALTER DATABASE LOCAL UNDO ON en modo UPGRADE. d) Clon en caliente, relocate, clones actualizables, flashback/PITR de PDB. e) UNDO_TABLESPACE con SID='ERP1'/'ERP2' (uno por instancia). |
| P5 | a) Tablespace de undo que caduca frente a tuplas muertas limpiadas por VACUUM. b) ORA-01555 y undo ACTIVE no reutilizable frente a hinchazón y horizonte retenido. c) Proporcional frente a casi inmediato; roll forward + rollback frente a solo roll forward. d) Flashback Query frente a no nativo. e) Ambos derivan de conservar versiones para consultas largas: Oracle descarta y falla la consulta; PG conserva y crece. |

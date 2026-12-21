# Examen diario — Semana 20, Día 4: Redo logs

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 20, Día 4: *Redo logs*), `FUNDAMENTALS/S20D4_REDO_LOGS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de administración, dimensionamiento y diagnóstico):**
  - Registros de *redo* (vector de cambio, registro, RBA, SCN) y protección del *undo*.
  - Grupos, miembros, hilos y secuencias; estados de grupos y miembros.
  - Cuándo escribe LGWR; *log switch* y condiciones que impiden reutilizar un grupo.
  - Modo `ARCHIVELOG` (destinos, formato, procesos, cambio de modo, eliminación).
  - `NOLOGGING`, `FORCE LOGGING` y *logging* suplementario; *standby redo logs*.
  - Vistas y esperas relacionadas (`log file sync`, `log file parallel write`, `checkpoint incomplete`, `archiving needed`).
  - Ciclo de una confirmación y durabilidad relajada; errores de miembros y grupos (`CLEAR LOGFILE`).
  - Dimensionamiento (frecuencia de cambios, tamaño, número de grupos, `ARCHIVE_LAG_TARGET`); modificación del *redo*; comparación con el WAL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Undo → Semana 20, Día 5.
  - AWR → Semana 23; internals de redo → Semana 33.
  - Archivado con RMAN, políticas de borrado y recuperación → Semanas 42 y 43.
  - Data Guard (transporte, SRL, modos de protección) → Semanas 47 y 48; RAC (hilos) → Semana 49.
  - LogMiner, GoldenGate y CDC → Semana 67.

---

## Sección teórica

1. Explica el vector de cambio, el registro de *redo*, la RBA y el SCN. ¿Por qué el *redo* también protege el *undo* y qué permite eso en la recuperación?

2. Distingue grupo, miembro, hilo y secuencia. ¿Cuántos grupos mínimos hay por hilo y cuántos hilos en un RAC?

3. Explica los estados `CURRENT`, `ACTIVE`, `INACTIVE` y `UNUSED` de un grupo, y `INVALID` y `STALE` de un miembro.

4. ¿Cuándo escribe LGWR? ¿Qué son el *adaptive log file sync* y los LGnn?

5. Describe el *log switch*. ¿Qué dos condiciones impiden reutilizar un grupo y qué ocurre con las transacciones mientras tanto?

6. Compara `NOARCHIVELOG` y `ARCHIVELOG`. ¿Cómo se cambia el modo y en qué fase?

7. Explica `NOLOGGING`, `FORCE LOGGING` y el *logging* suplementario. ¿Qué riesgo tiene `NOLOGGING` y por qué `FORCE LOGGING` es imprescindible con Data Guard?

8. ¿Qué son los *standby redo logs* y qué recomendaciones de tamaño y número tienen?

9. Explica la relación entre `log file sync` y `log file parallel write`. ¿Qué indica que el primero sea mucho mayor que el segundo?

---

## Sección práctica

**Ejercicio 1. Dimensionamiento.** Una base genera 24 GB de *redo* por hora en la hora punta y tiene tres grupos de 512 MB.

a) Calcula la frecuencia de cambios de grupo en la hora punta. ¿Qué problema ves?
b) Propón un tamaño y número de grupos razonables.
c) Describe el procedimiento para cambiar el tamaño de los grupos.
d) ¿Para qué fijarías `ARCHIVE_LAG_TARGET` y con qué valor?
e) ¿Qué vista sugiere un tamaño óptimo y bajo qué condición?
f) ¿Cuándo usarías `BLOCKSIZE 4096`?

**Ejercicio 2. Esperas y mensajes.** Indica la causa y la acción:

a) `Checkpoint not complete` frecuente en el registro de alertas.
b) `log file switch (archiving needed)` y la base parece detenida.
c) `log file sync` de 20 ms con `log file parallel write` de 2 ms.
d) `log file sync` y `log file parallel write` ambos altos.
e) `log file switch completion` frecuente.
f) `log buffer space`.

**Ejercicio 3. Errores de redo.** Describe el efecto y el tratamiento:

a) Un miembro de un grupo con dos miembros es inaccesible.
b) Todos los miembros del grupo actual son inaccesibles.
c) Un grupo `INACTIVE` y archivado está dañado.
d) Un grupo `INACTIVE` no archivado está dañado.
e) Un grupo `ACTIVE` sin miembros válidos.
f) ¿Por qué es imprescindible la multiplexación?

**Ejercicio 4. Archivado y logging.** Analiza:

a) Activa el modo `ARCHIVELOG` en una base de producción con destino en la FRA: pasos y verificación.
b) ¿Cómo se eliminan los archivados de forma segura?
c) Se hizo una carga `INSERT /*+ APPEND */` en una tabla `NOLOGGING`. ¿Qué consecuencia tiene para la recuperación y qué harías?
d) ¿Cómo comprobarías si hubo operaciones no registradas después de la última copia?
e) ¿Qué *logging* se necesita para LogMiner o GoldenGate?

**Ejercicio 5. Confirmación y comparación.** Analiza:

a) Describe el ciclo de una confirmación y el *group commit*.
b) ¿Qué hacen `COMMIT_WAIT = NOWAIT` y `COMMIT_LOGGING = BATCH` y cuándo serían aceptables?
c) Compara el *redo* de Oracle y el WAL de PostgreSQL en estructura, multiplexación, archivado, *undo*, imágenes de página completa y durabilidad relajable.
d) ¿Qué vistas usarías para inventariar grupos, miembros, historial y archivados?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambio en un bloque; grupo atómico de vectores (tabla, índice, undo); posición secuencia+bloque+byte; número de cambio. El redo incluye los cambios del undo: la recuperación rehace todo y luego revierte lo no confirmado. |
| T2 | Grupo: unidad lógica; miembro: copia idéntica; hilo: grupos de una instancia; secuencia: número de cada uso. Mínimo 2 por hilo; un hilo por instancia en RAC. |
| T3 | CURRENT (escribiendo), ACTIVE (necesario para recuperación o sin archivar), INACTIVE (reutilizable), UNUSED (nunca escrito). INVALID (inaccesible), STALE (incompleto). |
| T4 | COMMIT, cada 3 s, buffer a un tercio o 1 MB, antes de DBWn, log switch. Notificación por sondeo o espera adaptativa; LGnn escriben en paralelo. |
| T5 | Siguiente grupo, secuencia+1, checkpoint del anterior, ARCn, control file, alert. Si está ACTIVE (checkpoint incompleto) o sin archivar: ninguna transacción puede generar redo. |
| T6 | NOARCHIVELOG: solo restaurar la última copia en frío; ARCHIVELOG: recuperación completa o PITR, copias en caliente, DG, flashback. ALTER DATABASE ARCHIVELOG con la base montada. |
| T7 | NOLOGGING: redo mínimo; los bloques no son recuperables desde el redo (copia nueva). FORCE LOGGING ignora NOLOGGING (DG necesita todo el redo). Suplementario: columnas adicionales para LogMiner/GoldenGate/standby lógica. |
| T8 | Reciben el redo del primario en la standby (aplicación en tiempo real); mismo tamaño y un grupo más por hilo. |
| T9 | sync ≈ parallel write + CPU y planificación; si es mucho mayor, el problema no es solo la E/S (CPU, commits muy frecuentes). |
| P1 | a) 48 cambios/h (cada ~1,25 min): demasiado frecuentes. b) Grupos de ~6–8 GB (un cambio cada 15–20 min) y 4–6 grupos. c) Añadir grupos nuevos, forzar switches y checkpoint, eliminar los antiguos cuando estén INACTIVE y archivados. d) Limitar la pérdida potencial (p. ej., 1800 s). e) V$INSTANCE_RECOVERY.OPTIMAL_LOGFILE_SIZE con FAST_START_MTTR_TARGET. f) Discos de sector nativo de 4 KB. |
| P2 | a) Grupos pocos o pequeños, DBWn lento: más o mayores grupos. b) Archivado lento o destino lleno: liberar o ampliar (FRA). c) CPU o commits demasiado frecuentes. d) Almacenamiento del redo lento: baja latencia y discos dedicados. e) Grupos mayores. f) LOG_BUFFER pequeño o LGWR lento. |
| P3 | a) Sigue con el otro: eliminar y recrear el miembro. b) La instancia se detiene: recuperación, posible pérdida. c) CLEAR LOGFILE GROUP n. d) CLEAR UNARCHIVED LOGFILE y copia completa inmediata (se rompe la cadena). e) Recuperación incompleta (RESETLOGS), flashback o conmutación con DG. f) Un solo miembro es punto único de fallo. |
| P4 | a) Configurar LOG_ARCHIVE_DEST_1=USE_DB_RECOVERY_FILE_DEST, SHUTDOWN IMMEDIATE, STARTUP MOUNT, ALTER DATABASE ARCHIVELOG, OPEN, ARCHIVE LOG LIST y copia completa. b) RMAN con ARCHIVELOG DELETION POLICY tras copiarlos (y aplicarlos en DG). c) Bloques irrecuperables desde el redo: copia nueva (o FORCE LOGGING). d) UNRECOVERABLE_CHANGE# en V$DATABASE/V$DATAFILE frente a la última copia. e) Logging suplementario. |
| P5 | a) Vectores al log buffer → COMMIT → LGWR escribe en todos los miembros (varias sesiones a la vez) → notifica. b) Relajan la durabilidad (pérdida posible): solo con datos reconstruibles. c) Grupos circulares multiplexados frente a segmentos en pg_wal; nativa frente a no; ARCn frente a archive_command; undo en el redo frente a sin undo; FPW solo en casos concretos frente a tras cada checkpoint; NOWAIT frente a synchronous_commit=off. d) V$LOG, V$LOGFILE, V$LOG_HISTORY, V$ARCHIVED_LOG (y V$STANDBY_LOG). |

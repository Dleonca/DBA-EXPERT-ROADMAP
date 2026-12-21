# Examen diario — Semana 18, Día 3: Procesos background

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 18, Día 3: *Procesos background*), `FUNDAMENTALS/S18D3_PROCESOS_BACKGROUND.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de funcionamiento y diagnóstico):**
  - Clasificación (obligatorios, opcionales, esclavos, de servidor); `V$BGPROCESS`.
  - DBWn (cuándo escribe, regla de escritura anticipada, E/S asíncrona, esperas).
  - LGWR y LGnn (cuándo escribe, confirmación agrupada, *log switch*, fallo de escritura, esperas).
  - CKPT y los *checkpoints* (incremental, `FAST_START_MTTR_TARGET`, completo).
  - SMON, PMON, LREG, CLMN; MMON, MMNL, DIAG, DIA0, VKTM, MMAN, RECO y otros.
  - Procesos opcionales (ARCn, CJQ0/Jnnn, Pnnn, RVWR, CTWR, Data Guard, ASM, RAC, servidores compartidos, DRCP).
  - Procesos de servidor (dedicado, compartido, DRCP), `PROCESSES` y `SESSIONS`; ejecución multihilo.
  - Colaboración entre procesos; vistas de procesos.
  - Arranque de los procesos; qué ocurre cuando muere un proceso; recuperación de la instancia por SMON.
  - Esperas relacionadas; parámetros; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Archivos físicos (control files, redo, datafiles) → Semana 18, Día 4; CDB/PDB → Semana 18, Día 5.
  - Arranque y parada en detalle, alert log → Semana 19.
  - Redo, undo y *redo logs* en administración → Semana 20.
  - AWR, ASH y Scheduler → Semana 23; redo, undo y latches internos → Semana 33.
  - RMAN → Semana 42; Data Guard → Semana 47; RAC → Semana 49.

---

## Sección teórica

1. Clasifica los procesos de Oracle en obligatorios, opcionales, esclavos y de servidor, con ejemplos. ¿Cómo se identifican en `V$BGPROCESS` los que están en ejecución?

2. ¿Cuándo escribe DBWn? Explica la regla de escritura anticipada. ¿Por qué un `COMMIT` no implica que DBWn escriba?

3. ¿Cuándo escribe LGWR? ¿Qué son los LGnn? ¿Qué ocurre si LGWR no puede escribir en ningún miembro de un grupo y si falla solo un miembro?

4. Explica la función de CKPT y el *checkpoint* incremental. ¿Qué controla `FAST_START_MTTR_TARGET`?

5. Explica la función de SMON, PMON, LREG y CLMN.

6. Explica la función de MMON, MMNL, DIA0 y RECO. ¿Qué licencia requieren AWR, ASH y ADDM?

7. Compara servidor dedicado, servidor compartido y DRCP. ¿Qué ocurre al superar `PROCESSES`?

8. ¿Qué es la ejecución multihilo? ¿Qué beneficio aporta y por qué impide la autenticación del SO?

9. ¿Qué ocurre cuando muere un proceso de servidor, un proceso de fondo crítico y uno no crítico? ¿Por qué no debe usarse `kill` sobre procesos de fondo?

---

## Sección práctica

**Ejercicio 1. Colaboración.** Describe paso a paso, indicando el proceso responsable:

a) Una sesión modifica un bloque y confirma.
b) El grupo de *redo* actual se llena.
c) La base está en `ARCHIVELOG` y hay que copiar el grupo lleno.
d) El *checkpoint* avanza.
e) La instancia cae y vuelve a arrancar.
f) Una sesión de red muere con una transacción abierta.

**Ejercicio 2. Esperas.** Indica el proceso implicado, la interpretación y la acción:

a) `log file sync` alto.
b) `log file switch (checkpoint incomplete)`.
c) `log file switch (archiving needed)` y la base parece detenida.
d) `free buffer waits`.
e) `enq: CF - contention`.
f) `log file parallel write` con tiempos altos.

**Ejercicio 3. Diagnóstico.** Indica la causa probable y la acción:

a) Las aplicaciones reciben `ORA-00020: maximum number of processes exceeded`.
b) Tras un cambio de red, el *listener* no conoce los servicios de la instancia.
c) Un administrador terminó con `kill -9` un proceso `ora_smon_ORCL`.
d) Una sesión colgada mantiene bloqueos; ¿cómo la terminarías de forma segura?
e) Los trabajos de `DBMS_SCHEDULER` no se ejecutan.
f) La recuperación tras una caída tarda demasiado.

**Ejercicio 4. Vistas y configuración.** Analiza:

a) ¿Cómo relacionarías una sesión con su proceso del SO?
b) ¿Cómo verías la memoria PGA de cada proceso?
c) ¿Qué parámetros controlan el número de DBWn, los procesos de archivado, los esclavos de trabajos y los servidores paralelos?
d) ¿Qué procesos activa Flashback Database y qué activa el *block change tracking*?
e) ¿Qué se activa al montar y abrir la base frente a `STARTUP NOMOUNT`?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Proceso principal y limpieza de procesos muertos.
b) Escritura de datos y del registro.
c) *Checkpoint* y recuperación tras caída.
d) Mantenimiento de versiones (¿hay equivalente a autovacuum?).
e) Registro en el *listener* y estadísticas de rendimiento.
f) Trabajos programados.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Obligatorios (PMON, SMON, DBWn, LGWR, CKPT, MMON…), opcionales (ARCn, CJQ0, RVWR…), esclavos (Jnnn, Pnnn, Mnnn…), servidor (dedicados, Snnn, Lnnn). PADDR distinto de 00. |
| T2 | Sin búferes libres, checkpoint incremental o completo. Antes de escribir un bloque, su redo debe estar escrito. La durabilidad la da el redo: DBWn es perezoso. |
| T3 | COMMIT, búfer a un tercio, cada 3 s, antes de DBWn. LGnn: escritura paralela. Sin ningún miembro, la instancia se detiene; con un miembro fallido continúa y lo registra. |
| T4 | Registra el checkpoint en control files y cabeceras (no escribe datos); DBWn escribe los bloques sucios más antiguos y CKPT registra la posición. MTTR objetivo que ajusta la agresividad. |
| T5 | SMON: recuperación de la instancia y limpiezas; PMON: muerte de procesos de servidor (rollback, bloqueos); LREG: registro dinámico en listeners; CLMN: limpieza delegada. |
| T6 | MMON: AWR, ADDM, alertas; MMNL: ASH a disco y métricas; DIA0: hangs y deadlocks; RECO: transacciones distribuidas dudosas. Diagnostics Pack. |
| T7 | Dedicado: un proceso por sesión; compartido: despachadores y servidores (UGA en la large pool); DRCP: pool de servidores en la base. ORA-00020. |
| T8 | Procesos de fondo y servidores como hilos: menos procesos y memoria, cambios de contexto baratos. Requiere contraseña (archivo de contraseñas): / as sysdba no funciona. |
| T9 | Servidor: PMON/CLMN limpian y la instancia sigue; crítico: la instancia termina; no crítico: se reinicia o se registra. kill sobre un proceso crítico tira la instancia. |
| P1 | a) El servidor modifica en la buffer cache y genera redo; COMMIT → LGWR escribe; DBWn escribe más tarde. b) LGWR hace el log switch al siguiente grupo. c) ARCn lo copia a los destinos. d) DBWn escribe y CKPT registra en control y cabeceras. e) SMON aplica el redo, abre y revierte en segundo plano. f) PMON/CLMN revierten y liberan bloqueos. |
| P2 | a) LGWR: latencia de commit (almacenamiento del redo, agrupación). b) CKPT/DBWn: grupos pequeños o pocos, DBWn lento. c) ARCn: destino lento o FRA llena (liberar espacio). d) DBWn no libera búferes: E/S o más DBWn. e) Contención en el control file. f) LGWR: almacenamiento del redo lento. |
| P3 | a) Subir PROCESSES (y límites del SO) o usar pool. b) LREG/LOCAL_LISTENER: revisar el registro o forzarlo. c) La instancia termina: arrancar y recuperar. d) ALTER SYSTEM KILL SESSION (o kill del proceso de servidor, nunca de fondo). e) JOB_QUEUE_PROCESSES = 0 o CJQ0. f) FAST_START_MTTR_TARGET más bajo. |
| P4 | a) V$SESSION.PADDR = V$PROCESS.ADDR (SPID). b) V$PROCESS (PGA_*), V$PROCESS_MEMORY. c) DB_WRITER_PROCESSES, LOG_ARCHIVE_MAX_PROCESSES, JOB_QUEUE_PROCESSES, PARALLEL_MAX/MIN_SERVERS. d) RVWR; CTWR. e) NOMOUNT: SGA y procesos obligatorios; al montar y abrir: ARCn, CJQ0, tareas de MMON. |
| P5 | a) Sin principal único (PMON/CLMN) frente a postmaster que reinicia todo. b) DBWn y LGWR frente a bgwriter/checkpointer/sesiones y walwriter. c) CKPT+DBWn y SMON frente a checkpointer y startup. d) No (el undo se reutiliza) frente a autovacuum. e) LREG y MMON/MMNL frente a no aplica y estadísticas acumuladas. f) CJQ0/Jnnn frente a pg_cron. |

# Examen diario — Semana 19, Día 4: Startup y shutdown

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 19, Día 4: *Startup y shutdown*), `FUNDAMENTALS/S19D4_STARTUP_SHUTDOWN.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de operación y diagnóstico):**
  - Fases del arranque (`NOMOUNT`, `MOUNT`, `OPEN`), archivos usados y operaciones posibles en cada una.
  - Opciones de `STARTUP` (`RESTRICT`, `FORCE`, `READ ONLY`, `UPGRADE`) y `ALTER DATABASE` para avanzar fases (`OPEN RESETLOGS`).
  - Modos de parada (`NORMAL`, `TRANSACTIONAL`, `IMMEDIATE`, `ABORT`).
  - Restricción, inmovilización (`QUIESCE`) y suspensión (`SUSPEND`).
  - Arranque y parada en una CDB (`SAVE STATE`, apertura y cierre de PDB).
  - Arranque automático (`dbstart`/`dbshut`, `systemd`, Oracle Restart, `srvctl`).
  - Comprobaciones en cada fase; recuperación de la instancia al abrir; pasos de una parada `IMMEDIATE`.
  - Una parada que no termina; encarnaciones y `RESETLOGS`.
  - Qué modo usar; errores de arranque y su diagnóstico; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Alert log en detalle → Semana 19, Día 5.
  - Control files, redo y undo en administración → Semana 20.
  - Scheduler → Semanas 23 y 25.
  - Restauración y recuperación con RMAN, PITR → Semanas 42 y 43.
  - Data Guard y Active Data Guard → Semanas 47 y 48; RAC → Semana 49.
  - Actualizaciones de versión (`STARTUP UPGRADE` en práctica) → Semana 64.

---

## Sección teórica

1. Describe las fases del arranque: qué ocurre en cada una, qué archivos se usan y qué operaciones son posibles.

2. Explica `STARTUP RESTRICT`, `STARTUP FORCE`, `STARTUP UPGRADE` y `STARTUP OPEN READ ONLY`.

3. ¿Cuándo es necesario `ALTER DATABASE OPEN RESETLOGS` y qué efecto tiene? ¿Qué es una encarnación?

4. Compara los modos de parada `NORMAL`, `TRANSACTIONAL`, `IMMEDIATE` y `ABORT` en conexiones, sesiones, transacciones, *checkpoint* y siguiente arranque.

5. ¿Pierde `SHUTDOWN ABORT` transacciones confirmadas? ¿Qué implica para el siguiente arranque?

6. Compara `RESTRICTED SESSION`, `QUIESCE RESTRICTED` y `SUSPEND`. ¿Para qué se usa cada uno?

7. ¿Qué ocurre con las PDB al arrancar la CDB? ¿Qué hace `SAVE STATE` y qué ocurre con `STARTUP`/`SHUTDOWN` ejecutados desde una PDB?

8. ¿Por qué una base registrada en Oracle Restart o Clusterware debe arrancarse con `srvctl`?

9. Describe la recuperación de la instancia al abrir tras una caída y los pasos de una parada `IMMEDIATE`.

---

## Sección práctica

**Ejercicio 1. Operaciones por fase.** Indica en qué fase mínima debe estar la instancia para:

a) Crear la base o restaurar un archivo de control.
b) Renombrar o mover archivos de datos de la base.
c) Activar el modo `ARCHIVELOG`.
d) Realizar una recuperación de medios completa de la base.
e) Permitir que los usuarios trabajen.
f) Crear un SPFILE desde un PFILE.

**Ejercicio 2. Errores de arranque.** Indica la fase, la causa probable y la primera acción:

a) `ORA-01078` y `LRM-00109`.
b) `ORA-00845`.
c) `ORA-27102: out of memory` con `USE_LARGE_PAGES = ONLY`.
d) `ORA-00205`.
e) `ORA-01157` y `ORA-01110`.
f) `ORA-01113`.
g) `ORA-01589`.
h) `ORA-01034: ORACLE not available` en el cliente.

**Ejercicio 3. Parada planificada.** Hay que reiniciar una base de producción para cambiar un parámetro estático.

a) Enumera los pasos previos recomendados.
b) ¿Qué modo de parada usarías y por qué no `NORMAL` ni `ABORT`?
c) La parada `IMMEDIATE` tarda 20 minutos. ¿Qué compruebas y cómo?
d) Si la instancia está colgada, ¿qué harías y cómo la dejarías después cerrada limpiamente?
e) ¿Cómo dejarías la base abierta solo para el DBA durante una verificación?
f) Si la base está gestionada por Oracle Restart, ¿qué comandos usarías?

**Ejercicio 4. CDB y arranque automático.** Analiza:

a) Tras reiniciar el servidor, la CDB está abierta, pero las PDB están en `MOUNTED`. ¿Por qué y cómo lo corriges?
b) ¿Cómo cerrarías una PDB para mantenimiento sin afectar a las demás?
c) ¿Cómo configurarías el arranque automático con `systemd` sin Grid Infrastructure? ¿Qué cuidados tiene?
d) ¿Qué ventajas aporta Oracle Restart?
e) ¿Qué modo de parada usa `dbshut`?

**Ejercicio 5. Operaciones especiales y comparación.** Analiza:

a) ¿Cuándo usarías `ALTER SYSTEM SUSPEND` y qué precaución exige?
b) ¿Por qué nunca se hace una copia en frío tras `SHUTDOWN ABORT`?
c) ¿Qué hace `STARTUP FORCE` y cuándo es apropiado?
d) Compara las fases y los modos de parada de Oracle con los de PostgreSQL, indicando equivalencias.
e) Compara la recuperación tras caída y el mantenimiento sin usuarios en ambos motores.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | NOMOUNT: parámetros, SGA, procesos, alert (SPFILE) – crear la base, restaurar control file. MOUNT: control files – renombrar archivos, ARCHIVELOG, recuperación. OPEN: datafiles y redo, recuperación de instancia – uso normal. |
| T2 | Solo usuarios con RESTRICTED SESSION; ABORT + STARTUP; modo de actualización de versión o parches; abrir en solo lectura. |
| T3 | Tras una recuperación incompleta o con control file recreado/restaurado: reinicia la secuencia del redo y crea una nueva encarnación (V$DATABASE_INCARNATION). |
| T4 | Ninguno admite conexiones nuevas. NORMAL espera a las sesiones; TRANSACTIONAL espera a las transacciones; IMMEDIATE revierte y desconecta; los tres con checkpoint y sin recuperación. ABORT termina sin checkpoint y requiere recuperación. |
| T5 | No (están en el redo); el siguiente arranque aplica el redo y revierte lo no confirmado. |
| T6 | Restricted: solo bloquea conexiones nuevas; quiesce: deja en espera las sesiones no administrativas; suspend: detiene la E/S (instantáneas del almacenamiento). |
| T7 | Quedan MOUNTED salvo SAVE STATE o servicios de Clusterware; SAVE STATE guarda el modo de apertura; desde una PDB solo afectan a esa PDB. |
| T8 | Para que el gestor conozca el estado y no intente "recuperar" la base. |
| T9 | Detecta el cierre no limpio, SMON aplica el redo desde el checkpoint, abre y revierte en segundo plano. IMMEDIATE: sin conexiones nuevas → interrumpir y revertir → desconectar → checkpoint y cerrar → desmontar → detener. |
| P1 | a) NOMOUNT. b) MOUNT. c) MOUNT. d) MOUNT. e) OPEN. f) Instancia inactiva (o cualquiera). |
| P2 | a) NOMOUNT: no se encuentra el archivo de parámetros (SID/HOME). b) NOMOUNT: /dev/shm con MEMORY_TARGET. c) NOMOUNT: páginas enormes o memoria del SO. d) MOUNT: control file inaccesible (alert indica cuál). e) OPEN: datafile inaccesible: restaurar o dejarlo offline si no es crítico. f) OPEN: restaurado, requiere RECOVER. g) OPEN: tras recuperación incompleta: OPEN RESETLOGS. h) Instancia parada o entorno equivocado. |
| P3 | a) Avisar, detener trabajos (JOB_QUEUE_PROCESSES=0), drenar servicios, checkpoint, copia del SPFILE, comprobar transacciones grandes. b) IMMEDIATE: NORMAL no termina con pools; ABORT requiere recuperación. c) Reversión de transacciones grandes (V$TRANSACTION.USED_UREC decreciente) y alert log. d) SHUTDOWN ABORT + STARTUP; después STARTUP RESTRICT + SHUTDOWN IMMEDIATE. e) STARTUP RESTRICT o ENABLE RESTRICTED SESSION. f) srvctl stop/start database. |
| P4 | a) Sin SAVE STATE: abrirlas y SAVE STATE (o servicios). b) ALTER PLUGGABLE DATABASE pdb CLOSE IMMEDIATE. c) Unidad que llama a dbstart/dbshut como oracle con oratab=Y, TimeoutStopSec suficiente y dependencias de montajes. d) Recursos con orden correcto y reinicio automático. e) SHUTDOWN IMMEDIATE. |
| P5 | a) Instantáneas coherentes del almacenamiento, con la base en modo de copia y reanudando con RESUME. b) Deja la base inconsistente. c) ABORT + STARTUP para instancias que no se detienen. d) NOMOUNT/MOUNT/OPEN frente a arranque único; IMMEDIATE≈fast, ABORT≈immediate, NORMAL≈smart (TRANSACTIONAL sin equivalente). e) SMON con roll forward y rollback frente a startup solo con redo; RESTRICT/QUIESCE frente a pg_hba y límites. |

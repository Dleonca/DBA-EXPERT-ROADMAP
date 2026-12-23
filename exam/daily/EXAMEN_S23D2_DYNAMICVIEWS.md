# Examen diario — Semana 23, Día 2: Dynamic Views

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 23, Día 2: *Dynamic Views*), `FUNDAMENTALS/S23D2_VISTAS_DINAMICAS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de monitoreo y diagnóstico):**
  - Arquitectura (`X$`, `GV$`, `V$`, `V_$` y sinónimos); disponibilidad en `NOMOUNT`, `MOUNT` y `OPEN`.
  - Semántica (sin lectura consistente, acumuladas, por sesión, volátiles, instantáneas).
  - Modelo de esperas (clases, eventos, parámetros `P1`–`P3`, espera inactiva).
  - Modelo de tiempo (*DB time*, *DB CPU*, sesiones activas medias).
  - Vistas principales por área; comportamiento en RAC y CDB.
  - Licencias y `CONTROL_MANAGEMENT_PACK_ACCESS`.
  - De `V$SESSION` a la causa de un problema; coste de consultar las vistas.
  - Método de diagnóstico; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - AWR y ADDM → Semana 23, Día 3; ASH → Día 4; Scheduler → Día 5.
  - *Buffer cache*, *shared pool* y PGA en profundidad → Semana 31; latches y esperas internas → Semana 33.
  - Planes, SQL Monitor y asesores de ajuste → Semana 37.
  - RAC y esperas de clúster → Semana 49.

---

## Sección teórica

1. Explica la relación entre `X$`, `GV$` y `V$`. ¿Sobre qué objeto se conceden los privilegios de lectura de `V$SESSION`?

2. ¿Qué vistas están disponibles en `NOMOUNT`, en `MOUNT` y en `OPEN`? ¿Por qué el DBA trabaja con las `V$` durante una recuperación?

3. ¿Qué significa que las vistas dinámicas no tengan lectura consistente? Distingue vistas acumuladas, por sesión, volátiles e instantáneas.

4. Explica el modelo de esperas y cuatro clases de espera con un evento de cada una. ¿Por qué `SQL*Net message from client` no cuenta como tiempo de la base?

5. Compara `db file sequential read` y `db file scattered read`. ¿Qué aportan `P1`, `P2` y `P3`?

6. Define *DB time*, *DB CPU* y sesiones activas medias. ¿Cuál es el objetivo del ajuste de rendimiento en estos términos?

7. ¿Qué diferencia hay entre `V$SQL`, `V$SQLAREA` y `V$SQLSTATS`? ¿Cuál conviene al monitoreo frecuente y por qué?

8. ¿Qué muestran `V$` y `GV$` en RAC, y qué significa `CON_ID` en una CDB?

9. ¿Qué vistas requieren licencia de Diagnostics Pack o Tuning Pack? ¿Para qué sirve `CONTROL_MANAGEMENT_PACK_ACCESS = NONE`?

---

## Sección práctica

**Ejercicio 1. DB time.** En un intervalo de 10 minutos, `V$SYS_TIME_MODEL` muestra un incremento de 4.800 s de *DB time* y 1.200 s de *DB CPU*. El servidor tiene 8 CPU.

a) Calcula las sesiones activas medias.
b) ¿Qué porcentaje del tiempo fue CPU y qué fue el resto?
c) ¿Está saturada la CPU por la base? Justifica.
d) ¿Qué vista consultarías a continuación y qué buscarías?
e) ¿Por qué se usan diferencias entre dos instantes y no el valor acumulado?

**Ejercicio 2. Interpretar esperas.** Para cada evento dominante, indica la clase de espera, su significado y la línea de investigación:

a) `enq: TX - row lock contention`.
b) `log file sync`.
c) `log file switch (checkpoint incomplete)`.
d) `library cache lock`.
e) `direct path read temp`.
f) `resmgr:cpu quantum`.

**Ejercicio 3. De la sesión a la causa.** Los usuarios informan de que la aplicación "está colgada".

a) Describe los pasos a partir de `V$SESSION`, con las columnas que mirarías en cada uno.
b) ¿Cómo distingues una sesión en CPU de una que espera?
c) ¿Cómo encuentras la sesión que está en el origen de una cadena de bloqueos?
d) ¿Cómo sabrías qué aplicación y desde qué máquina?
e) ¿Cómo sabrías cuánto lleva ejecutándose la sentencia y cuánto falta para una operación larga?

**Ejercicio 4. Elegir la vista.** Indica la vista adecuada para cada pregunta:

a) ¿Se acerca la instancia al límite de procesos o sesiones?
b) ¿Por qué una sentencia tiene muchos cursores hijo?
c) ¿Cuál es la tasa de transacciones por segundo del último minuto, ya calculada?
d) ¿Hay redimensionamientos frecuentes de la SGA?
e) ¿Está saturada la CPU del servidor por otros procesos?
f) ¿Qué ha esperado una sesión concreta desde que se conectó?
g) Con la base montada, ¿qué archivos necesitan recuperación?

**Ejercicio 5. Coste, licencia y comparación.** Analiza:

a) Una herramienta consulta `V$SQL` cada 5 segundos en un sistema con cientos de miles de cursores. ¿Qué riesgo hay y qué propones?
b) Una sentencia ejecutada esta mañana ya no aparece en `V$SQL`. ¿Por qué?
c) Una base sin licencia de Diagnostics Pack usa `V$ACTIVE_SESSION_HISTORY` en un *script*. ¿Qué harías?
d) Compara Oracle y PostgreSQL en esperas acumuladas, modelo de tiempo, SQL, métricas calculadas y operaciones largas.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | `X$`: estructuras de memoria y archivo de control como tablas; `GV$`: con `INST_ID`, todas las instancias; `V$`: la instancia actual. Se concede sobre `SYS.V_$SESSION` (`V$SESSION` es un sinónimo). |
| T2 | `NOMOUNT`: solo memoria (`V$INSTANCE`, `V$PARAMETER`, `V$SESSION`); `MOUNT`: además archivo de control (`V$DATABASE`, `V$DATAFILE`, `V$LOG`); `OPEN`: todas y el diccionario. Con la base montada el diccionario no está disponible. |
| T3 | Los valores cambian durante la consulta y dos vistas pueden reflejar instantes distintos. Desde el arranque; desde el inicio de sesión; solo lo presente en memoria (`V$SQL`); estado del momento (`V$SESSION`). |
| T4 | Fuera de CPU la sesión espera y se registra el evento. P. ej.: User I/O, Commit (`log file sync`), Application (`enq: TX`), Concurrency (`library cache lock`), Configuration. Es espera inactiva: la sesión aguarda al cliente. |
| T5 | Lectura de un bloque (típica de índice) frente a multibloque (recorridos completos). Parámetros con detalle: archivo, bloque, número de bloques. |
| T6 | Tiempo de las sesiones en llamadas a la base = CPU + esperas no inactivas; parte en CPU; *DB time* / tiempo transcurrido. Reducir el *DB time*. |
| T7 | Un registro por cursor hijo; por sentencia; más ligera y conserva datos algo más. `V$SQLSTATS`: las otras recorren la *library cache* y adquieren *mutex*. |
| T8 | Instancia conectada frente a todas (`INST_ID`). `CON_ID`: 0 toda la CDB, 1 raíz, 2 semilla, 3+ PDB; desde una PDB solo se ven sus datos. |
| T9 | Diagnostics: ASH, `DBA_HIST_*`, informes AWR/ADDM; Tuning: `V$SQL_MONITOR`, `V$SQL_PLAN_MONITOR`, asesores de SQL. `NONE` evita usos accidentales sin licencia. |
| P1 | a) 4.800/600 = 8 sesiones activas medias. b) 25 % CPU; 75 % esperas no inactivas. c) No por la base: 1.200 s de 4.800 s de CPU disponibles (8 × 600), un 25 %; confirmar con `V$OSSTAT`. d) Diferencias de `V$SYSTEM_EVENT` o por clase: evento dominante. e) Son contadores desde el arranque: el acumulado diluye el intervalo. |
| P2 | a) Application: bloqueo de fila; buscar el bloqueador. b) Commit: latencia de confirmación; E/S del *redo* y frecuencia de `COMMIT`. c) Configuration: grupos de *redo* pequeños o pocos, DBWn. d) Concurrency: DDL o compilaciones concurrentes con el uso. e) User I/O: lectura del temporal; PGA u ordenaciones. f) Scheduler: Resource Manager limita la CPU. |
| P3 | a) Activas no inactivas → CPU o espera → `EVENT` y `P1–P3` → `SQL_ID` → bloqueador → identidad → duración. b) `STATE`: `WAITING` frente a `WAITED…`. c) `FINAL_BLOCKING_SESSION`. d) `MODULE`, `ACTION`, `PROGRAM`, `MACHINE`, `SERVICE_NAME`. e) `LAST_CALL_ET`, `SQL_EXEC_START`; `V$SESSION_LONGOPS`. |
| P4 | a) `V$RESOURCE_LIMIT`. b) `V$SQL_SHARED_CURSOR`. c) `V$SYSMETRIC`. d) `V$SGA_RESIZE_OPS`. e) `V$OSSTAT`. f) `V$SESSION_EVENT`. g) `V$RECOVER_FILE`. |
| P5 | a) Contención de *mutex* en la *library cache*: usar `V$SQLSTATS` y menor frecuencia. b) El cursor fue desalojado de la *shared pool*. c) Retirarlo, valorar `CONTROL_MANAGEMENT_PACK_ACCESS=NONE` y usar vistas incluidas o muestreo propio de `V$SESSION`. d) Nativas en Oracle frente a: solo instantáneas, no nativo, extensión `pg_stat_statements`, herramientas externas, `pg_stat_progress_*`. |

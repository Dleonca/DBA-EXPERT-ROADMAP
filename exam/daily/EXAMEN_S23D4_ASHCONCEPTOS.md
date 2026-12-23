# Examen diario — Semana 23, Día 4: ASH conceptos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 23, Día 4: *ASH conceptos*), `FUNDAMENTALS/S23D4_ASH.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel conceptual y de interpretación):**
  - Principio del muestreo (sesiones activas, una vez por segundo, muestra ≈ un segundo de *DB time*).
  - Arquitectura (*buffer* circular, `V$ACTIVE_SESSION_HISTORY`, volcado de una de cada diez muestras a `DBA_HIST_ACTIVE_SESS_HISTORY`).
  - Contenido de una muestra y análisis por dimensiones.
  - Herramientas (`ashrpt.sql`, ASH Analytics, *Performance Hub*, `ashdump`).
  - ASH en RAC y CDB; licencia y alternativa por muestreo propio.
  - Ciclo de muestreo sin bloqueos; interpretación estadística correcta.
  - ASH frente a `V$SESSION` y AWR; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Scheduler → Semana 23, Día 5.
  - Latches y esperas internas → Semana 33; planes de ejecución en detalle y SQL Monitor → Semana 37.
  - Active Data Guard → Semanas 47 y 48; esperas de clúster en RAC → Semana 49.

---

## Sección teórica

1. ¿Qué sesiones muestrea ASH, con qué frecuencia y por qué contar muestras equivale a estimar tiempo?

2. Explica la diferencia entre `V$ACTIVE_SESSION_HISTORY` y `DBA_HIST_ACTIVE_SESS_HISTORY` en contenido, alcance temporal y peso de cada muestra.

3. ¿Por qué el coste del muestreo es bajo y por qué ASH sigue funcionando cuando la base está colapsada?

4. ¿Qué permiten saber `SESSION_STATE`, `EVENT`, `SQL_PLAN_LINE_ID`, `CURRENT_OBJ#`, `BLOCKING_SESSION` y `TOP_LEVEL_SQL_ID`?

5. ¿Qué es el análisis multidimensional en ASH? Da un ejemplo combinando tres dimensiones.

6. ¿Por qué no debe sumarse `TIME_WAITED`? ¿Qué se hace en su lugar?

7. ¿Por qué no puede obtenerse de ASH el número de ejecuciones de una sentencia? ¿Qué fuente lo da?

8. ¿En qué casos usarías ASH, AWR o `V$SESSION`? Relaciónalo con la duración del problema y la unidad de análisis.

9. ¿Qué licencia requiere ASH y qué limitaciones tiene la alternativa de muestrear `V$SESSION`?

---

## Sección práctica

**Ejercicio 1. Contar muestras.** Entre las 10:00 y las 10:05, `V$ACTIVE_SESSION_HISTORY` contiene 3.000 muestras: 1.800 con `enq: TX - row lock contention`, 700 `ON CPU` y 500 con `db file sequential read`.

a) Calcula las sesiones activas medias del intervalo.
b) ¿Cuánto *DB time* aproximado supuso cada componente?
c) ¿Cuál es el siguiente paso para el componente dominante y qué columnas usarías?
d) Si los mismos datos procedieran de `DBA_HIST_ACTIVE_SESS_HISTORY`, ¿cuántas muestras esperarías aproximadamente?
e) ¿Qué precisión tiene esta estimación y de qué depende?

**Ejercicio 2. Validar afirmaciones.** Indica si cada afirmación es correcta y por qué:

a) "La sentencia X no aparece en ASH, luego no se ejecutó".
b) "La sentencia Y tiene 90 muestras en `DBA_HIST_ACTIVE_SESS_HISTORY`, luego consumió unos 90 segundos".
c) "Sumé `TIME_WAITED` por evento y obtuve el tiempo total esperado".
d) "La sesión 512 tiene 45 muestras consecutivas en el mismo evento en memoria, luego esperó unos 45 segundos".
e) "Una sesión `INACTIVE` que olvidó un `COMMIT` aparecerá con muchas muestras".
f) "El 80 % de las muestras de la sentencia está en la línea 7 del plan, luego ahí se gasta el tiempo".

**Ejercicio 3. Investigar un incidente pasado.** A las 14:32 la aplicación se detuvo durante tres minutos; son las 15:10.

a) ¿Por qué el informe AWR de 14:00 a 15:00 puede no mostrar el problema?
b) ¿Qué fuente consultarías ahora, y cuál si lo investigas dentro de una semana?
c) Describe el orden de dimensiones por las que agruparías.
d) Todas las muestras del incidente apuntan a una misma `BLOCKING_SESSION` que apenas tiene muestras propias. ¿Qué significa?
e) ¿Qué informe generarías para adjuntar al incidente?

**Ejercicio 4. Situaciones especiales.** Analiza:

a) La base está tan saturada que no admite consultas. ¿Cómo conservarías la información de ASH?
b) El *buffer* solo cubre 20 minutos en un sistema muy activo. ¿Qué implica para la investigación?
c) En RAC, ¿qué vista usarías para ver las muestras de todas las instancias?
d) En una PDB, ¿qué sesiones verás?
e) Una consulta paralela genera muestras de muchas sesiones. ¿Cómo las atribuyes al coordinador?

**Ejercicio 5. Sin licencia y comparación.** Analiza:

a) Diseña un "ASH simulado" para una base sin Diagnostics Pack: qué guardarías, con qué frecuencia y dónde.
b) ¿Qué se pierde respecto al ASH real?
c) ¿Qué precaución tomarías con el tamaño de la tabla y el coste del muestreo?
d) ¿Cómo harías lo equivalente en PostgreSQL y qué dimensión no tendrías?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Activas (en CPU o en espera no inactiva), una vez por segundo. Cada muestra representa ~1 s de *DB time*: el recuento estima el tiempo. |
| T2 | Memoria, todas las muestras, minutos u horas, ~1 s cada una; disco (AWR), una de cada diez, retención de AWR, ~10 s cada una. |
| T3 | Lee directamente las estructuras de la SGA, sin SQL ni bloqueos (lectura "sucia"). |
| T4 | CPU o espera; en qué espera; operación del plan; objeto (en esperas asociadas a objetos); quién bloqueaba; sentencia o llamada PL/SQL de nivel superior. |
| T5 | Agrupar por varias dimensiones a la vez; p. ej., evento + `SQL_ID` + bloqueador o módulo en una franja concreta. |
| T6 | Solo se rellena en la última muestra de cada espera y sesga el resultado: se cuentan muestras. |
| T7 | Estima tiempo, no cuenta ejecuciones; `V$SQLSTATS` o AWR. |
| T8 | Problemas cortos, por sesión o pasados recientes → ASH; tendencias y totales exactos → AWR; lo que ocurre ahora mismo → `V$SESSION`. |
| T9 | Diagnostics Pack. Menor frecuencia, mayor coste (SQL) y menos columnas (sin línea del plan). |
| P1 | a) 3.000/300 = 10. b) ~1.800 s, ~700 s y ~500 s. c) Identificar al bloqueador y la sentencia: `BLOCKING_SESSION`, `SQL_ID`, `CURRENT_OBJ#`, `MODULE`. d) ~300. e) Es estadística: mejora con más muestras y es débil para operaciones muy cortas o poco frecuentes. |
| P2 | a) Falsa: puede ser demasiado corta para ser muestreada. b) Falsa: ~900 s (×10). c) Falsa: sesgo; se cuentan muestras. d) Aproximadamente correcta. e) Falsa: no está activa; aparecen sus víctimas con ella como bloqueadora. f) Correcta como estimación. |
| P3 | a) Tres minutos se diluyen en una hora de promedio. b) `V$ACTIVE_SESSION_HISTORY` ahora; `DBA_HIST_ACTIVE_SESS_HISTORY` después. c) Tiempo → evento → SQL → sesión o módulo → objeto → bloqueador. d) El bloqueador estaba inactivo con una transacción abierta (esperando al cliente). e) `ashrpt.sql` del intervalo 14:30–14:36. |
| P4 | a) `ashdump` a un archivo de traza. b) Actuar pronto; pasado ese tiempo solo queda una de cada diez muestras en AWR. c) `GV$ACTIVE_SESSION_HISTORY`. d) Solo las de esa PDB. e) `QC_SESSION_ID` / `QC_INSTANCE_ID`. |
| P5 | a) Trabajo que cada pocos segundos guarda de `V$SESSION` las sesiones activas con hora, evento, `SQL_ID`, módulo y bloqueador en una tabla propia. b) Frecuencia, línea del plan, funcionamiento con la base colapsada. c) Purga o particionado por fecha y medir el coste. d) Muestreo de `pg_stat_activity` con `pg_blocking_pids`, o `pg_wait_sampling`; sin la línea del plan. |

# Examen diario — Semana 39, Día 5: Bottlenecks

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 39, Día 5: *Bottlenecks*), `FUNDAMENTALS/S39D5_BOTTLENECKS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diagnóstico profesional):**
  - Cuello de botella en términos de colas; teoría de las restricciones.
  - Síntoma frente a causa; cuellos globales y locales.
  - Análisis basado en tiempo, métodos USE y RED, enfoque descendente.
  - Sesiones activas medias; esperas activas e inactivas.
  - Cadenas de bloqueo y efecto cascada.
  - Instrumentación y cuellos característicos de cada motor.
  - Cuellos de la aplicación y antipatrones de diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Proyecto de rendimiento → Semana 39, Día 6 (no se evalúa).
  - RAC → Semana 49; *poolers* → Semana 50; plataformas de monitorización → Semana 60; particionamiento → Semana 68.
  - CPU, RAM y E/S (Semana 39, Días 2 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué los demás recursos parecen infrautilizados cuando existe un cuello de botella?

2. Enumera los cinco pasos de la teoría de las restricciones. ¿Por qué "explotar" va antes que "elevar"?

3. Da tres causas distintas para una CPU al 100 %.

4. ¿En qué consiste el análisis basado en tiempo y qué error evita?

5. ¿Qué mira el método USE y qué mira el RED? ¿Por qué se complementan?

6. ¿Qué diferencia hay entre una espera inactiva y una sesión `idle in transaction`?

7. ¿Por qué hay que llegar a la sesión raíz de un bloqueo?

8. ¿Por qué un cuello de botella eliminado siempre deja paso a otro?

9. Explica tres antipatrones de diagnóstico y su consecuencia.

---

## Sección práctica

**Ejercicio 1. Construir un perfil de carga.** Durante 300 segundos se muestrean cada segundo las sesiones activas de un servidor PostgreSQL con 24 núcleos:

| Estado | Muestras |
| --- | --- |
| CPU (sin espera) | 2.100 |
| `Lock:transactionid` | 5.400 |
| `IO:DataFileRead` | 900 |
| `IO:WALSync` | 300 |

a) Calcula las sesiones activas medias por estado y en total.
b) ¿Es la CPU el límite?
c) ¿Cuál es el componente dominante y qué investigas a continuación?
d) ¿Qué mejora máxima cabría esperar en `DB time` si se duplicase la velocidad del disco de datos?
e) ¿Cómo obtendrías este perfil en Oracle y qué licencia exige? ¿Qué alternativa hay sin ella?

**Ejercicio 2. Límite de rendimiento.** Cada transacción requiere 5 ms de disco y 2 ms de CPU. Cada recurso atiende una petición a la vez.

a) Calcula el máximo teórico y el recurso limitante.
b) Un índice reduce el disco a 1,5 ms. ¿Cuál es el nuevo máximo y el nuevo límite?
c) En una prueba, el sistema se estanca en 3.000 transacciones por segundo. Calcula el tiempo de respuesta con 60, 120 y 240 sesiones.
d) ¿Qué ganan los usuarios si se limitan a 60 las sesiones activas?
e) ¿Qué paso de la teoría de las restricciones es ese?

**Ejercicio 3. Relacionar evento y causa.** Indica interpretación, causa probable y acción:

a) Oracle: `enq: TM - contention` al borrar en una tabla padre.
b) Oracle: `enq: TX - index contention` con 400 sesiones insertando.
c) Oracle: `library cache: mutex X` y muchos análisis.
d) PostgreSQL: `LWLock:LockManager` en consultas sobre una tabla con 500 particiones.
e) PostgreSQL: `IO:BufFileWrite` y `temp_bytes` creciente.
f) PostgreSQL: `FATAL: sorry, too many clients already`.

**Ejercicio 4. Reconstruir una cascada.** A las 02:00 empieza una copia de seguridad. A las 02:05 suben las esperas de confirmación. A las 02:12 hay esperas de bloqueo. A las 02:20 la aplicación abre 300 conexiones más. A las 02:25 la CPU llega al 98 % y se recibe la alerta: "CPU saturada".

a) Ordena la cadena causal y explica cada paso.
b) ¿Qué papel tiene la ley de Little?
c) ¿Qué ocurriría si solo se añadiera CPU?
d) Propón la medida inmediata y la definitiva.
e) ¿Qué evidencia demostraría tu hipótesis?
f) Un operador reinició la base a las 02:30 y "se arregló". ¿Qué se ha perdido?

**Ejercicio 5. Investigar tres incidentes.** Describe los pasos y la consulta o fuente principal:

a) "Todo va lento desde las 10:00", pero la base muestra 3 sesiones activas y `DB time` normal.
b) Una sola pantalla se queda bloqueada; la sesión raíz lleva 40 minutos `idle in transaction`. ¿Qué haces ahora y qué cambias después?
c) Una carga de 500.000 filas confirma una por una, con 2 ms por confirmación. Calcula el tiempo de confirmación actual y con lotes de 1.000.
d) Una consulta tarda cada semana un poco más, sin cambios de código. Formula tres hipótesis con su comprobación.
e) Redacta un informe de causa raíz para el ejercicio 4 en seis líneas como máximo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El trabajo está detenido en la cola del recurso limitante. |
| T2 | Identificar, explotar, subordinar, elevar y repetir. Reducir trabajo innecesario suele ser más barato que comprar. |
| T3 | Consultas ineficientes, análisis repetido, espera activa, paralelismo o carga legítima. |
| T4 | Descomponer el tiempo en CPU y esperas y actuar sobre el mayor; evita ajustar por ratios. |
| T5 | Utilización, saturación y errores por recurso; ritmo, errores y duración por servicio. Causa y efecto en el usuario. |
| T6 | No consume tiempo de base; la segunda retiene bloqueos y la limpieza de versiones. |
| T7 | Las intermedias son víctimas: actuar sobre ellas no libera la cadena. |
| T8 | Siempre hay un recurso con la mayor demanda. |
| T9 | Ratios, varios cambios a la vez, medias de 24 horas, falta de línea base o reinicio, con su consecuencia. |
| P1 | a) 7, 18, 3 y 1: 29. b) No: 7 de 24. c) Bloqueos, un 62 %: cadena y sesión raíz. d) Como mucho 1,5 de 29, alrededor del 5 %. e) `V$ACTIVE_SESSION_HISTORY`, con Diagnostics Pack; muestrear `V$SESSION` o Statspack. |
| P2 | a) 200 por segundo; disco. b) 500 por segundo; CPU. c) 20, 40 y 80 ms. d) Mejor respuesta con el mismo rendimiento. e) Subordinar. |
| P3 | a) Clave foránea sin índice: crearlo. b) Bloque derecho caliente: partición por *hash*, clave inversa o secuencia escalable. c) Falta de variables de enlace o invalidaciones. d) Muchos bloqueos por consulta agotan las ranuras rápidas: poda, menos particiones o índices, planes reutilizados. e) Operaciones que no caben en `work_mem`: consulta o memoria acotada. f) Falta de pool o pools excesivos, no solo subir el límite. |
| P4 | a) E/S compartida, confirmación lenta, transacciones y bloqueos más largos, más sesiones y contención de CPU. b) A igual ritmo, más respuesta significa más sesiones activas. c) Nada relevante: la causa seguiría. d) Limitar o detener la copia; separar el log, copiar desde otra ubicación u horario y limitar las conexiones. e) Latencias del log y esperas alineadas con el inicio de la copia, y repetición controlada. f) Esperas, sesiones y cachés; la evidencia de la causa. |
| P5 | a) Demostrar que el tiempo está fuera: comparar tiempo en base y total por petición. b) `pg_blocking_pids`, contactar y terminar la sesión raíz; corregir la aplicación y fijar `idle_in_transaction_session_timeout`. c) 1.000 s y ≈ 1 s. d) Crecimiento sin índice, hinchazón, estadísticas o plan, conjunto de trabajo mayor que la caché, con su medida. e) Impacto, cronología, causa, evidencia, corrección y prevención. |

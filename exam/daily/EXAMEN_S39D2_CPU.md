# Examen diario — Semana 39, Día 2: CPU

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 39, Día 2: *CPU*), `FUNDAMENTALS/S39D2_CPU.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de análisis profesional):**
  - Sockets, núcleos, SMT y vCPU.
  - Reparto del tiempo de CPU, cola de ejecución y *load average*.
  - Utilización frente a saturación; CPU frente a tiempo transcurrido.
  - Qué consume CPU en una base de datos; coste de una lectura lógica.
  - Paralelismo y contención con espera activa.
  - Identificación del consumo en PostgreSQL y en Oracle.
  - Control de CPU: Resource Manager e *instance caging*.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Páginas grandes y NUMA en detalle → Semana 39, Día 3; E/S → Día 4; diagnóstico general → Día 5.
  - *Pooling* → Semana 50; créditos de CPU por proveedor → Semanas 61 y 62.
  - Planificación (Semana 39, Día 1), *parsing* (Semana 32) y *latches* (Semana 33) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué 64 vCPU no equivalen necesariamente a 64 núcleos?

2. Explica `us`, `sy`, `wa` y `st`. ¿Cuál no representa CPU ocupada?

3. Diferencia utilización y saturación de CPU. ¿Con qué se mide cada una?

4. ¿Por qué un *load average* alto no demuestra falta de CPU en Linux?

5. ¿Por qué una consulta que no toca el disco puede consumir mucha CPU?

6. ¿Qué mejora la velocidad por núcleo y qué mejora el número de núcleos?

7. ¿Qué es la espera activa y qué síntoma produce?

8. ¿Por qué PostgreSQL no permite saber directamente la CPU de cada consulta? ¿Qué aproximaciones existen?

9. En Oracle, ¿por qué ASH `ON CPU` puede superar a `DB CPU`?

---

## Sección práctica

**Ejercicio 1. Interpretar el sistema operativo.** Cuatro servidores de 16 CPU lógicas:

| Servidor | r | us | sy | id | wa | st | Observación |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 48 | 88 | 9 | 2 | 1 | 0 | respuesta lenta |
| B | 2 | 12 | 3 | 40 | 45 | 0 | *load average* 35 |
| C | 19 | 60 | 8 | 8 | 2 | 22 | máquina virtual |
| D | 40 | 40 | 48 | 10 | 2 | 0 | 900 sesiones activas |

a) Diagnostica cada servidor.
b) ¿En cuál ayudaría añadir CPU? ¿En cuáles no?
c) ¿Con quién hablarías en el caso C?
d) ¿Por qué B tiene un *load average* alto con CPU libre?
e) ¿Qué harías primero en D?

**Ejercicio 2. Modelo de tiempo en Oracle.** En una hora: `DB time` = 1.800 minutos; `DB CPU` = 840 minutos; `CPU_COUNT` = 16; ASH muestra 22 sesiones `ON CPU` de media.

a) Calcula las sesiones activas medias.
b) Calcula las CPU realmente consumidas y su porcentaje.
c) ¿Cuántas sesiones hay en cola de CPU?
d) ¿Qué porcentaje de `DB time` es CPU? ¿Es una carga limitada por CPU?
e) ¿Qué mirarías a continuación?

**Ejercicio 3. Priorizar sentencias.** Consumo diario de lecturas lógicas:

| Sentencia | Ejecuciones | Lecturas lógicas por ejecución | Filas devueltas |
| --- | --- | --- | --- |
| S1 | 2.000.000 | 40 | 1 |
| S2 | 500 | 3.000.000 | 20 |
| S3 | 50.000 | 9.000 | 15 |

a) Calcula el total de cada una y su peso.
b) ¿Por cuál empiezas? ¿Qué indica la relación entre lecturas y filas?
c) ¿Tiene sentido ajustar S1?
d) ¿De qué columnas obtendrías estos datos en cada motor?
e) ¿Qué comprobarías después del cambio, además del porcentaje de CPU?

**Ejercicio 4. Paralelismo.** Un informe serial tarda 40 minutos con un núcleo al 100 %; el servidor tiene 64 núcleos.

a) ¿Por qué no lo aceleran los 63 restantes?
b) Si el 90 % es paralelizable, estima el tiempo con 8 procesos.
c) ¿Aumenta o disminuye la CPU total consumida?
d) ¿Qué riesgo hay si se ejecuta en hora punta en un OLTP?
e) Escribe cómo limitarías el paralelismo en PostgreSQL y en Oracle.

**Ejercicio 5. Casos.** Explica la causa probable, la evidencia y la acción:

a) Al pasar de 100 a 400 sesiones, la CPU sube del 60 al 98 % y las transacciones bajan un 15 %.
b) Oracle: CPU alta, `hard parse elapsed time` elevado y miles de sentencias casi idénticas.
c) PostgreSQL: una consulta de 300 ms dedica 220 a la sección `JIT`.
d) Oracle: sesiones en `resmgr:cpu quantum`. ¿Es un fallo?
e) Dos instancias Oracle comparten 32 CPU y una acapara todas. ¿Qué configurarías y qué condición es necesaria?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Suelen ser hilos de hardware que comparten núcleo: ganancia parcial. |
| T2 | Código del proceso, del núcleo del sistema, ocioso con E/S pendiente y CPU no entregada por el hipervisor. `wa`. |
| T3 | Tiempo ocupado frente a trabajo en cola; porcentajes y columna `r`. |
| T4 | Incluye procesos en espera no interrumpible, normalmente E/S. |
| T5 | Cada lectura lógica busca, protege, fija y comprueba la visibilidad. |
| T6 | La latencia de cada consulta; cuántas se ejecutan a la vez. |
| T7 | Consultar repetidamente un bloqueo: CPU alta sin más trabajo útil. |
| T8 | Solo registra tiempo transcurrido. Sesiones activas sin espera, lecturas lógicas, `pg_stat_kcache` o herramientas del sistema. |
| T9 | Incluye sesiones que esperan turno: la base no ve la cola del sistema. |
| P1 | a) A: saturación; B: espera de E/S; C: CPU no entregada; D: exceso de sesiones y trabajo del sistema. b) En A, si antes no se puede reducir el trabajo; no en B; en C, reclamar la contratada; en D, no de entrada. c) Virtualización o proveedor. d) Procesos bloqueados en E/S. e) Limitar la concurrencia con un pool. |
| P2 | a) 30. b) 14; 87,5 %. c) ≈ 8. d) ≈ 47 %: CPU saturada, pero más de la mitad del tiempo son esperas y cola. e) Sentencias con más CPU y las clases de espera dominantes. |
| P3 | a) 80, 1.500 y 450 millones: 4 %, 74 % y 22 %. b) S2: 150.000 lecturas por fila indica un acceso ineficiente. c) Poco margen por ejecución; quizá reducir llamadas. d) `shared_blks_hit` y `calls`; `BUFFER_GETS` y `EXECUTIONS`. e) CPU por transacción y tiempo de respuesta. |
| P4 | a) Una consulta serial usa un solo núcleo. b) 1 / (0,1 + 0,9/8) ≈ 4,7: unos 8,5 minutos. c) Aumenta por la coordinación. d) Quita CPU a las transacciones cortas. e) `max_parallel_workers_per_gather` y `max_parallel_workers`, por rol; `PARALLEL_DEGREE_LIMIT`, encolado o Resource Manager. |
| P5 | a) Contención: esperas `LWLock` o *latches*; limitar sesiones. b) Falta de variables de enlace: corregir la aplicación; `CURSOR_SHARING` como paliativo. c) Compilación que no compensa: subir `jit_above_cost` o desactivarla para esa carga. d) No: aplica el plan de recursos; revisar si es adecuado. e) *Instance caging* con `CPU_COUNT` y un plan de recursos activo. |

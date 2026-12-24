# Examen diario — Semana 39, Día 3: RAM

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 39, Día 3: *RAM*), `FUNDAMENTALS/S39D3_RAM.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de dimensionamiento y diagnóstico):**
  - Memoria virtual, RSS y PSS, caché de páginas.
  - Swap, *overcommit* y OOM killer.
  - Conjunto de trabajo y curva de aciertos.
  - Memoria compartida y privada en ambos motores.
  - Presupuesto de memoria de un servidor.
  - Modos de gestión y asesores en Oracle.
  - Páginas grandes, THP y NUMA; síntomas de presión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - E/S en detalle → Semana 39, Día 4; método general de diagnóstico → Día 5.
  - *Poolers* → Semana 50; monitorización → Semana 60.
  - Interior de `shared_buffers` (Semana 27), SGA y PGA (Semana 31) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué sumar el RSS de todos los procesos sobreestima la memoria usada? ¿Qué alternativa hay?

2. ¿Por qué `available` es más útil que `free`?

3. ¿Por qué es especialmente dañino que una base de datos use swap?

4. ¿Qué ocurre si el OOM killer termina un proceso de sesión de PostgreSQL? ¿Y un proceso de fondo crítico de Oracle?

5. ¿Qué forma tiene la curva entre tamaño de caché y lecturas físicas? ¿Qué decisión permite tomar?

6. ¿Por qué la memoria privada es la que suele causar sorpresas?

7. ¿Qué es la doble caché de PostgreSQL y cómo afecta a la interpretación del ratio de aciertos?

8. Compara AMM y ASMM. ¿Por qué se desaconseja AMM con SGA grandes en Linux?

9. ¿Por qué un ratio de aciertos del 99 % puede ocultar un problema?

---

## Sección práctica

**Ejercicio 1. Presupuesto en PostgreSQL.** Servidor dedicado con 128 GB. Configuración actual: `shared_buffers = 32GB`, `work_mem = 256MB`, `hash_mem_multiplier = 2`, 400 conexiones.

a) Calcula el caso peor si las 400 ejecutan a la vez dos operaciones *hash*.
b) ¿Es realista ese caso? ¿Por qué hay que calcularlo?
c) Propón un valor de `work_mem` con 60 conexiones activas mediante un pool y recalcula.
d) Completa el presupuesto: sistema (6 GB), tres trabajadores de autovacuum con 1 GB y 20 MB de cachés por cada una de las 60 conexiones. ¿Cuánto queda para la caché de páginas?
e) ¿Qué `effective_cache_size` pondrías? ¿Reserva memoria?
f) Un informe nocturno necesita 1 GB para ordenar. ¿Cómo se lo concedes?

**Ejercicio 2. Páginas grandes.** Un servidor Oracle tiene una SGA de 96 GB y 500 procesos dedicados. Cada entrada de la tabla de páginas ocupa 8 bytes.

a) Con páginas de 4 KB, ¿cuántas entradas necesita cada proceso para mapear toda la SGA y cuánta memoria ocupan?
b) ¿Cuánto suponen los 500 procesos en el caso peor?
c) ¿Cuántas páginas de 2 MB necesita la SGA?
d) ¿Qué valor de `USE_LARGE_PAGES` evita un arranque degradado?
e) ¿Qué dos configuraciones son incompatibles o desaconsejadas? Indica el equivalente en PostgreSQL.

**Ejercicio 3. Interpretar la PGA.** `PGA_AGGREGATE_TARGET` = 20 GB; asignada, 34 GB; `over allocation count` = 1.200; `PGA_AGGREGATE_LIMIT` = 40 GB; el histograma muestra 300 ejecuciones *multipass*.

a) ¿Es normal superar el objetivo?
b) Interpreta el contador y las ejecuciones *multipass*.
c) ¿Qué ocurrirá si se alcanzan los 40 GB?
d) ¿Qué memoria no es ajustable y puede causarlo?
e) ¿Qué vista usarías para elegir un nuevo objetivo y qué comprobarías en el servidor?

**Ejercicio 4. Decidir una ampliación.** `V$SGA_TARGET_ADVICE`:

| Factor de tamaño | Factor de `DB time` |
| --- | --- |
| 0,5 | 1,90 |
| 1,0 | 1,00 |
| 1,5 | 0,97 |
| 2,0 | 0,96 |

a) ¿Comprarías memoria para duplicar la SGA?
b) ¿Qué indica el valor para 0,5?
c) ¿Dónde está el conjunto de trabajo respecto al tamaño actual?
d) ¿Cómo responderías la misma pregunta en PostgreSQL, que no tiene asesor?
e) ¿Qué limitación tiene cualquier asesor si la carga cambia?

**Ejercicio 5. Diagnosticar presión de memoria.** Indica la causa probable y la acción:

a) PostgreSQL se reinicia solo; el registro del sistema muestra *Out of memory: Killed process … (postgres)*.
b) `vmstat` muestra `si` y `so` constantes en hora punta.
c) Oracle devuelve `ORA-04031` con miles de sentencias literales.
d) Oracle devuelve `ORA-04036` en una única sesión con PL/SQL masivo.
e) PostgreSQL genera 300 GB diarios de temporales, casi todos de una consulta.
f) Hay latencias erráticas y CPU del sistema en compactación de memoria.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La memoria compartida se cuenta en cada proceso. PSS la reparte. |
| T2 | Incluye la caché recuperable. |
| T3 | Un acceso previsto en nanosegundos pasa a milisegundos, a menudo con recursos retenidos. |
| T4 | El postmaster reinicia todos los procesos y corta las sesiones; la instancia cae. |
| T5 | Cae mucho hasta cubrir el conjunto de trabajo y luego se aplana: saber si más memoria ayuda. |
| T6 | Se multiplica por sesiones y operaciones simultáneas. |
| T7 | Un bloque puede estar también en la caché del sistema: un fallo no implica lectura de disco. |
| T8 | Reparto automático entre SGA y PGA frente a solo la SGA. AMM no admite páginas grandes. |
| T9 | Muchas lecturas lógicas innecesarias elevan el ratio. |
| P1 | a) 400 × 2 × 512 MB = 400 GB. b) Poco probable, pero basta una fracción para agotar la RAM. c) Por ejemplo, 32 MB: 60 × 2 × 64 MB = 7,5 GB. d) 128 − 32 − 7,5 − 6 − 3 − 1,2 ≈ 78 GB. e) ≈ 100–110 GB; no. f) `ALTER ROLE … SET work_mem` o `SET LOCAL`. |
| P2 | a) ≈ 25,2 millones; 192 MB. b) ≈ 94 GB. c) 49.152, con un pequeño margen. d) `ONLY`. e) AMM y THP; `huge_pages = on` con `shared_memory_size_in_huge_pages`. |
| P3 | a) Es un objetivo, no un límite; de forma persistente indica un problema. b) Oracle no pudo respetarlo; operaciones con memoria muy insuficiente. c) Se abortan llamadas o sesiones con `ORA-04036`. d) Colecciones PL/SQL y cursores abiertos. e) `V$PGA_TARGET_ADVICE`; RAM disponible junto con la SGA. |
| P4 | a) No: solo un 4 % menos. b) Reducirla casi duplicaría el tiempo. c) Cabe prácticamente en el tamaño actual. d) Lecturas físicas, tiempos de E/S, `pg_buffercache` y pruebas con distintos tamaños. e) Estima con la carga observada. |
| P5 | a) Memoria privada excesiva: `work_mem`, conexiones, *overcommit* estricto. b) Memoria sobreasignada: reducir consumo y `swappiness`. c) Fragmentación del *shared pool*: variables de enlace. d) Límite de PGA: procesar por lotes con `LIMIT`. e) Ajustar esa consulta o su `work_mem`, no el valor global. f) THP: desactivarlo y usar páginas grandes explícitas. |

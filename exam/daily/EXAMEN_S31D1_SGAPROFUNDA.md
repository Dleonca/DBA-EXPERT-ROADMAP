# Examen diario — Semana 31, Día 1: SGA profunda

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 31, Día 1: *SGA profunda*), `FUNDAMENTALS/S31D1_SGA_PROFUNDA.md`.
- **Motores involucrados:** Oracle Database, con el sistema operativo Linux (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Creación y mapeo de la SGA; páginas enormes y tablas de páginas; NUMA (visión general).
  - SGA fija, SGA variable y *redo buffer*.
  - Contabilidad de gránulos y vistas de redimensionamiento.
  - Redimensionamiento diferido, inmediato y manual; oscilación.
  - Mecanismos de protección (visión general); tablas `X$`.
  - SGA en CDB y RAC (visión general); observación desde el SO.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Buffer cache* → Semana 31, Día 2; *shared pool* → Día 3; *redo buffer* → Día 4; PGA → Día 5.
  - Procesamiento SQL → Semana 32; *latches*, *mutex* y esperas en detalle → Semana 33.
  - Cache Fusion y RAC → Semana 49.
  - Dimensionamiento básico de SGA/PGA (Semana 18, Día 2) se da por conocido.

---

## Sección teórica

1. ¿En qué fase del arranque se crea la SGA y cómo acceden a ella los demás procesos?

2. ¿Por qué las tablas de páginas pueden consumir decenas de GB en un servidor con muchas conexiones y cómo lo evitan las páginas enormes?

3. ¿Por qué la gestión automática completa (`MEMORY_TARGET`) es incompatible con las páginas enormes?

4. Distingue SGA fija y variable. ¿Qué contiene cada una?

5. Compara el redimensionamiento diferido, el inmediato y el manual: origen y efecto.

6. ¿Qué pasos exige trasladar un gránulo de la *buffer cache* a la *shared pool* y qué puede retrasarlo?

7. ¿Qué es la oscilación entre componentes, qué suele causarla y cómo se estabiliza?

8. Compara *latch*, *mutex* y *enqueue* en duración y uso.

9. ¿Qué diferencia hay entre una vista `V$` y una tabla `X$` y qué precauciones exige la segunda?

---

## Sección práctica

**Ejercicio 1. Calcular el coste de las páginas.** Un servidor tiene una SGA de 96 GB y 800 procesos dedicados. Cada entrada de la tabla de páginas ocupa 8 bytes.

a) Con páginas de 4 KB, ¿cuántas entradas necesita un proceso que mapea toda la SGA y cuánto ocupan?
b) ¿Cuánto supondrían los 800 procesos si todos tocaran la SGA completa?
c) ¿Cuántas páginas de 2 MB hacen falta para esa SGA?
d) ¿Qué ocurre al arrancar con `USE_LARGE_PAGES = ONLY` si solo hay 40.000 reservadas? ¿Por qué puede ser preferible a `TRUE`?
e) ¿Cómo comprobarías en el SO y en Oracle que la SGA las está usando?

**Ejercicio 2. Leer los redimensionamientos.** `V$SGA_RESIZE_OPS` muestra en la última hora:

| Hora | Componente | Tipo | Modo |
| --- | --- | --- | --- |
| 10:02 | shared pool | GROW | IMMEDIATE |
| 10:02 | DEFAULT buffer cache | SHRINK | IMMEDIATE |
| 10:20 | shared pool | SHRINK | DEFERRED |
| 10:20 | DEFAULT buffer cache | GROW | DEFERRED |
| 10:31 | shared pool | GROW | IMMEDIATE |
| 10:31 | DEFAULT buffer cache | SHRINK | IMMEDIATE |

a) Describe el patrón.
b) ¿Qué intentaba evitar cada crecimiento inmediato?
c) ¿Qué sentirían los usuarios a las 10:02 y a las 10:31?
d) ¿Qué investigarías en la carga?
e) Propón una medida de estabilización y explica por qué no es la solución de fondo.

**Ejercicio 3. Interpretar componentes.** Responde con las vistas adecuadas:

a) ¿Dónde verías el tamaño del gránulo y la memoria libre de la SGA?
b) ¿Dónde verías los tamaños mínimo, máximo y actual de cada componente?
c) Escribe una consulta que cuente los redimensionamientos por componente, tipo y modo en las últimas 24 horas.
d) `V$SGASTAT` muestra `KGH: NO ACCESS` con 1,2 GB. ¿Qué es?
e) ¿Qué utilidad tiene `V$SGA_TARGET_ADVICE` y qué limitación?

**Ejercicio 4. Resolver casos.** Indica la causa probable y la acción:

a) Tras una caída, la instancia no arranca porque quedan segmentos de memoria compartida del arranque anterior.
b) `PageTables` en `/proc/meminfo` marca 60 GB.
c) `/dev/shm` contiene miles de archivos de la instancia. ¿Qué revela?
d) El servidor tiene intercambio activo con un 20 % de memoria libre y dos nodos NUMA.
e) La *shared pool* ha crecido de 4 a 30 GB en un mes sin devolverse.
f) Tras ampliar `SGA_TARGET` en la configuración, el arranque informa de memoria insuficiente.

**Ejercicio 5. Asociar esperas y componentes.** Relaciona cada espera con el mecanismo y la zona de la SGA, y di si el mero aumento de la SGA la resolvería:

a) `latch: cache buffers chains`.
b) `latch: shared pool`.
c) `cursor: pin S wait on X`.
d) `enq: TX - row lock contention`.
e) `SGA: allocation forcing component growth`.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | En `NOMOUNT`, por el primer proceso; los demás se adjuntan a los segmentos y la mapean completa. |
| T2 | Cada proceso mantiene sus propias entradas para toda la SGA. Con páginas de 2 MB hacen falta 512 veces menos y no son paginables. |
| T3 | Usa archivos de `/dev/shm` para mover memoria entre SGA y PGA, que no pueden respaldarse con esas páginas. |
| T4 | Estructuras de tamaño fijo (procesos, sesiones, *latches*) frente a gránulos repartidos entre componentes. |
| T5 | Periódico y guiado por asesores; provocado por una asignación que falla, bajo presión; ordenado por el DBA, como mínimo. |
| T6 | Elegir gránulos, escribir sucios e invalidar limpios, tránsito y entrega. Los búferes fijados o muy modificados. |
| T7 | Crecimientos y reducciones alternos, normalmente por SQL con literales o muchos cursores hijos. Corregir la carga y fijar mínimos. |
| T8 | Muy breve sobre estructuras de la SGA; más ligero e integrado en los objetos; cola ordenada sobre recursos durante más tiempo. |
| T9 | Documentada y estable frente a interna, cambiante y solo para `SYS`: puede ser costosa y usarse solo en diagnóstico. |
| P1 | a) 25.165.824 entradas; 192 MB. b) ≈ 150 GB. c) 49.152 (más un pequeño margen). d) No arranca; con `TRUE` arrancaría parcialmente sin ellas y el problema quedaría oculto. e) `HugePages_Free`/`Rsvd` y registro de alertas al arrancar. |
| P2 | a) Oscilación: crece de urgencia y se devuelve después. b) `ORA-04031`. c) Pausas y lecturas físicas adicionales por la reducción de la caché. d) Análisis duros, literales, cursores hijos, invalidaciones. e) Mínimos con `SHARED_POOL_SIZE` y `DB_CACHE_SIZE`: evita el vaivén, pero no reduce la demanda. |
| P3 | a) `V$SGAINFO`. b) `V$SGA_DYNAMIC_COMPONENTS`. c) `V$SGA_RESIZE_OPS` filtrada por `start_time > SYSDATE - 1`, agrupada por `component`, `oper_type`, `oper_mode`. d) Gránulos en tránsito que la caché aún referencia. e) Estima el efecto de otros tamaños con la carga actual; no corrige SQL ineficiente. |
| P4 | a) Recursos IPC huérfanos: confirmar que no hay procesos y limpiar los identificados con `sysresv`. b) Sin páginas enormes y con muchos procesos: configurarlas y usar *pool*. c) Se usa `MEMORY_TARGET`: migrar a ASMM con páginas enormes. d) Desequilibrio entre nodos: revisar la política según la plataforma. e) Demanda de la carga: SQL sin variables o versiones múltiples. f) Páginas enormes o límites del SO insuficientes. |
| P5 | a) *Latch* de la *buffer cache*: no. b) *Latch* de asignación de la *shared pool*: no por sí solo. c) *Mutex* de la *library cache*: no. d) *Enqueue* de fila, problema de la aplicación: no. e) Redimensionamiento inmediato: puede aliviarlo, pero hay que revisar la carga. |

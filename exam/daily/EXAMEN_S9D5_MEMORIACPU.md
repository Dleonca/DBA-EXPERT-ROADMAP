# Examen diario — Semana 9, Día 5: Memoria y CPU

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 9, Día 5: *Memoria y CPU*), `FUNDAMENTALS/S9D5_MEMORIA_CPU.md`.
- **Motores involucrados:** Linux, con el uso de memoria y CPU de PostgreSQL y Oracle Database.
- **Temas incluidos (nivel operativo y de diagnóstico):**
  - Memoria virtual y física; *demand paging*; tipos de uso de memoria física.
  - Interpretación de `free` y `/proc/meminfo` (`available`, `Shmem`, `Dirty`, `PageTables`, `HugePages_*`, `Committed_AS`).
  - VSZ, RSS, PSS y USS.
  - Recuperación de memoria (`kswapd`, recuperación directa), intercambio y `vm.swappiness`.
  - Páginas enormes: cálculo (`shared_memory_size_in_huge_pages`, suma de SGA) y configuración (`huge_pages`, `USE_LARGE_PAGES`, `memlock`); NUMA y `zone_reclaim_mode`.
  - Sockets, núcleos y SMT; componentes del uso de CPU (`us`, `sy`, `wa`, `st`).
  - Cola de ejecución y saturación; cambios de contexto; planificador, afinidad y cgroups; frecuencia, estados de energía y `tuned`.
  - Presupuesto de memoria de PostgreSQL (el riesgo de `work_mem`) y de Oracle (SGA, PGA, `PGA_AGGREGATE_LIMIT`, AMM).
  - Causas del OOM killer; fuentes de consumo de CPU; paralelismo y número de CPU.
  - CPU y licenciamiento de Oracle (factor de núcleo, particionamiento duro, *instance caging*), solo a nivel de consecuencias.
  - Máquinas virtuales y nube; metodología USE y PSI; herramientas (`vmstat`, `mpstat`, `pidstat`, `sar`, `smem`); señales en la base que apuntan al sistema; ajustes recomendados.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Redes → Semana 10.
  - Parámetros de memoria de PostgreSQL en la práctica (`postgresql.conf`) → Semana 15.
  - SGA y PGA en la práctica → Semana 18; parámetros Oracle → Semana 19.
  - AWR y ASH → Semana 23.
  - Internals de memoria (buffer manager, memory contexts) → Semana 27; SGA profunda y PGA → Semana 31; latches y waits → Semana 33.
  - Benchmarking y pruebas de carga → Semana 38; capacity planning de CPU y RAM → Semana 39.
  - Resource Manager y licenciamiento en detalle → Semanas 21 y 26.
  - No se pide ejecutar comandos ni calcular valores exactos de producción.

---

## Sección teórica

1. Explica el *demand paging* y cómo varias páginas virtuales pueden corresponder a la misma página física. Clasifica los tipos de uso de memoria física según si pueden recuperarse.

2. ¿Por qué mirar la columna `free` de `free -g` es un error? ¿Qué métrica es la relevante y qué incluye?

3. Compara VSZ, RSS, PSS y USS. ¿Por qué sumar el RSS de todos los procesos de la base sobrestima su consumo?

4. Explica cómo recupera memoria el kernel (`kswapd`, recuperación directa, OOM killer). ¿Por qué es perjudicial que la memoria de la base se intercambie? ¿Qué indica `vm.swappiness` y qué valores se usan en servidores de bases de datos?

5. Explica por qué las páginas enormes son especialmente importantes con una memoria compartida grande y muchos procesos. ¿Por qué conviene usar `huge_pages = on` o `USE_LARGE_PAGES = ONLY` en producción? ¿Qué ocurre si se reservan de más?

6. Explica NUMA y por qué el balanceo automático o `zone_reclaim_mode` distinto de cero pueden perjudicar a una base de datos con memoria compartida grande.

7. Explica los componentes `us`, `sy`, `wa` y `st`. ¿Por qué `wa` no es uso de CPU? ¿Qué indica un `st` sostenido?

8. Explica el presupuesto de memoria de PostgreSQL y por qué `work_mem` es el término peligroso. ¿Por qué AMM no se recomienda en Oracle con SGA grandes?

9. ¿Por qué añadir CPU o virtualizar puede aumentar el coste de licencias de Oracle? ¿Reduce *instance caging* las licencias necesarias?

---

## Sección práctica

**Ejercicio 1. Interpretar la memoria.** Un servidor de 251 GB muestra: `free 4`, `shared 48`, `buff/cache 160`, `available 112`, swap sin uso.

a) ¿Está el servidor falto de memoria? Justifica.
b) ¿Qué parte de `buff/cache` corresponde probablemente a la memoria compartida de la base?
c) `PageTables` ocupa 40 GB en un servidor Oracle con 500 procesos y sin páginas enormes. Explica la causa y la solución.
d) `AnonHugePages` no es cero. ¿Qué indica y qué se recomienda?
e) Un monitoreo suma el RSS de 300 backends y reporta 9 TB. ¿Cómo medirías el consumo real?

**Ejercicio 2. Calcular y configurar páginas enormes.** Analiza:

a) Calcula aproximadamente cuántas páginas de 2 MB necesita una SGA de 64 GB y compara el tamaño de las tablas de páginas por proceso con páginas de 4 KB y de 2 MB.
b) ¿Cómo obtiene PostgreSQL 15+ el número exacto de páginas enormes necesarias?
c) ¿Qué configuración adicional necesita Oracle respecto a la memoria bloqueada y dónde se configura si la base la arranca `systemd`?
d) Tras aumentar `shared_buffers`, PostgreSQL arranca pero el rendimiento empeora. ¿Qué pudo ocurrir con `huge_pages = try`?
e) ¿Qué hay que hacer con las páginas enormes al cambiar el tamaño de la memoria compartida?

**Ejercicio 3. Presupuesto de memoria.** Un servidor PostgreSQL de 128 GB tiene `shared_buffers = 32GB`, 200 conexiones y `work_mem = 256MB`.

a) Calcula el máximo teórico si 200 conexiones ejecutan consultas con tres operaciones de hash cada una (`hash_mem_multiplier` = 2). ¿Qué riesgo implica?
b) Describe un presupuesto razonable con todos sus términos.
c) ¿Qué alternativas tiene el DBA para no subir `work_mem` globalmente?
d) Para un servidor Oracle dedicado con E/S directa, ¿qué distribución orientativa de SGA y PGA propone el material? ¿Qué ocurre al superar `PGA_AGGREGATE_LIMIT`?
e) Enumera cuatro causas típicas de que actúe el OOM killer en un servidor de bases de datos.

**Ejercicio 4. Diagnóstico de CPU.** Indica el problema probable y la acción en cada caso:

a) `us` al 95 % y `vmstat r` = 120 en un servidor de 32 CPU lógicas.
b) `sy` al 40 % sostenido con 3.000 conexiones abiertas.
c) Carga de 50, `id` al 70 % y `wa` al 25 %.
d) `st` al 30 % en una máquina virtual.
e) Muchos cambios de contexto involuntarios por proceso.
f) Latencias cortas de transacciones OLTP irregulares, con el gobernador de frecuencia en modo de ahorro de energía.
g) Diez consultas paralelas con ocho trabajadores cada una en un servidor de 16 núcleos.

**Ejercicio 5. Metodología y relación con la base.** Analiza:

a) Aplica la metodología USE a la memoria y al disco: indica qué observarías para utilización, saturación y errores.
b) ¿Qué aporta PSI (`/proc/pressure/*`) frente a las métricas clásicas?
c) Ayer a las 03:00 hubo un pico de lentitud. ¿Qué herramienta te permite ver qué ocurrió?
d) Explica qué causa del sistema operativo sugiere cada señal en la base: todas las esperas crecen a la vez; `log file sync` se dispara con el disco sin saturar; PostgreSQL reinicia todas las conexiones; el rendimiento varía a lo largo del día sin cambios de carga.
e) ¿Por qué SMT no duplica la capacidad de un núcleo?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Las páginas se asignan al primer uso; memoria compartida, bibliotecas y CoW comparten páginas físicas. Recuperables: page cache y búferes. Con intercambio: anónima y shmem. No recuperables: huge pages reservadas; kernel parcialmente. |
| T2 | Linux usa la RAM sobrante como cache. `available` = libre + cache recuperable. |
| T3 | VSZ es virtual; RSS cuenta la shmem tocada por cada proceso; PSS la reparte; USS es exclusiva. Cada proceso suma la misma memoria compartida. |
| T4 | `kswapd` en segundo plano; recuperación directa con picos de latencia; OOM al final. Un bloque "en memoria" pasa a leerse de disco. Preferencia por intercambiar memoria anónima frente a descartar cache: 1–10. |
| T5 | Menos tablas de páginas y fallos de TLB, sin intercambio. Evita arrancar en silencio sin huge pages. Las reservadas de más quedan inutilizables. |
| T6 | Memoria local más rápida. Todos los procesos acceden a toda la shmem: el balanceo genera migraciones; `zone_reclaim_mode` descarta cache local en vez de usar memoria remota libre. Usar interleave y modo 0. |
| T7 | us = base; sy = kernel; wa = CPU ociosa esperando E/S; st = CPU robada por el hipervisor (sobreasignación del host). |
| T8 | shared_buffers + memoria local × conexiones + operaciones × work_mem × multiplicador + mantenimiento + SO < RAM con margen. `work_mem` se multiplica por operación y proceso. AMM es incompatible con huge pages. |
| T9 | Licencia por núcleos × factor de núcleo; sin particionamiento duro se licencia todo el host. *Instance caging* limita el uso, no las licencias. |
| P1 | a) No: `available` es de 112 GB. b) Unos 48 GB (`Shmem`). c) Cada proceso mapea la SGA con páginas de 4 KB: huge pages. d) THP activo: desactivarlo. e) PSS (`smem`, `smaps_rollup`) o `Shmem` más memoria privada. |
| P2 | a) 32.768 páginas; ~128 MB frente a ~256 KB por proceso. b) `shared_memory_size_in_huge_pages`. c) `memlock` en `limits.conf` y `LimitMEMLOCK` en la unidad. d) No había suficientes huge pages y arrancó con páginas normales: usar `on` y recalcular. e) Recalcular `vm.nr_hugepages`. |
| P3 | a) 200×3×256 MB×2 ≈ 300 GB, muy por encima de la RAM: OOM o intercambio. b) Suma de todos los términos dejando margen para la page cache. c) `work_mem` por sesión o rol, pool de conexiones, optimizar consultas. d) SGA 50–70 %, PGA 10–20 %; se terminan sesiones o llamadas (`ORA-04036`). e) `work_mem` o colecciones sin control, exceso de conexiones, huge pages mal dimensionadas, otros procesos, cgroups. |
| P4 | a) CPU saturada por trabajo de usuario: consultas e índices. b) Demasiados procesos o conexiones, THP o sin huge pages: pool. c) E/S lenta: almacenamiento. d) Sobreasignación del host. e) Competencia por la CPU. f) Gestión de energía: perfil de rendimiento (`tuned`/BIOS). g) 80 procesos saturan: paralelismo coherente con núcleos y concurrencia. |
| P5 | a) Memoria: `MemAvailable`; `si`/`so`, recuperación directa, PSI; OOM y errores `ORA-04030/31/36`. Disco: IOPS y caudal; `await`, cola, procesos D, `wa`; errores de E/S. b) Tiempo detenido esperando un recurso, más directo para detectar contención. c) `sar` (histórico). d) Saturación de CPU; LGWR o WAL writer sin CPU; OOM sobre un backend; otras VM, energía o intercambio. e) Los hilos comparten las unidades del núcleo. |

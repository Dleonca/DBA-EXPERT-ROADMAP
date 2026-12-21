# Examen diario — Semana 15, Día 2: Memoria

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 15, Día 2: *Memoria*), `FUNDAMENTALS/S15D2_MEMORIA.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de configuración y dimensionamiento):**
  - Mapa de la memoria (compartida, dinámica, privada, caché del SO).
  - `shared_buffers`: función, punto de partida del 25 % y doble caché; algoritmo de reloj y anillos de búferes.
  - `effective_cache_size` (estimación sin reserva).
  - `work_mem`, `hash_mem_multiplier` y consumo multiplicativo; vuelcos a disco.
  - `maintenance_work_mem`, `autovacuum_work_mem`, `max_parallel_maintenance_workers`.
  - Otros parámetros (`wal_buffers`, `temp_buffers`, `logical_decoding_work_mem`, `max_stack_depth`, cachés SLRU, tipos de memoria compartida).
  - Contextos de memoria y vistas de diagnóstico; memoria por conexión; páginas enormes.
  - Lectura y escritura de páginas (checkpointer, background writer, sesiones; `pg_stat_io`); cálculo del uso total.
  - Puntos de partida; proporción de aciertos y sus matices; riesgos de memoria; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Conexiones y pools → Semana 15, Día 3; parámetros de checkpoints y autovacuum → Semana 15, Día 5.
  - Monitoreo con vistas de estadísticas → Semana 22.
  - Internals de shared buffers, buffer manager y memory contexts → Semana 27.
  - SGA y PGA de Oracle → Semanas 18, 19 y 31.
  - Pruebas de carga y capacity planning → Semanas 38 y 39; PgBouncer → Semana 50.

---

## Sección teórica

1. Describe el mapa de memoria de un servidor PostgreSQL. ¿Qué parte se reserva al arrancar y cuál depende de las conexiones?

2. ¿Por qué el punto de partida de `shared_buffers` es el 25 % de la RAM y no el 80 %, como en otros motores?

3. Explica el algoritmo de barrido de reloj. ¿Para qué sirven los anillos de búferes?

4. ¿Qué es `effective_cache_size`? ¿Reserva memoria? ¿Qué efecto tiene un valor demasiado bajo o demasiado alto?

5. Explica por qué el consumo de `work_mem` es multiplicativo. ¿Qué ocurre cuando una operación lo supera? ¿Qué hace `hash_mem_multiplier`?

6. Explica `maintenance_work_mem` y `autovacuum_work_mem`. ¿Por qué conviene fijar este último explícitamente? ¿Qué cambió en la versión 17 para `VACUUM`?

7. ¿Qué son los contextos de memoria y qué herramientas permiten investigar el consumo de memoria de una sesión?

8. ¿Por qué las conexiones inactivas consumen memoria? ¿En qué casos sus cachés pueden ocupar cientos de MB?

9. ¿Qué procesos escriben las páginas modificadas y cuándo? ¿Qué indica que las sesiones escriban búferes ellas mismas?

---

## Sección práctica

**Ejercicio 1. Dimensionamiento.** Un servidor dedicado tiene 64 GB de RAM, 300 conexiones (unas 60 activas a la vez) y 3 trabajadores de autovacuum.

a) Propón valores de partida para `shared_buffers`, `effective_cache_size`, `work_mem`, `maintenance_work_mem` y `autovacuum_work_mem`, y justifícalos.
b) Calcula el peor caso teórico de memoria de trabajo con 60 conexiones activas, 3 operaciones por consulta y tu `work_mem`, sin paralelismo y con hash al doble.
c) Aplica la fórmula del material para estimar el uso total. ¿Qué no debe quedar en cero?
d) ¿Cómo calcularías las páginas enormes necesarias y comprobarías que se usan?
e) ¿Qué ajustes del SO complementan esta configuración?

**Ejercicio 2. Diagnóstico.** Indica la causa probable y la acción:

a) Los planes muestran `Sort Method: external merge Disk` en las consultas de informes.
b) El OOM killer termina procesos durante los picos de carga.
c) `pg_stat_io` muestra muchas escrituras de *client backend* en contexto `normal`.
d) La proporción de aciertos es del 99,9 %, pero una consulta tarda 30 s.
e) Las conexiones de una aplicación con miles de particiones ocupan 300 MB cada una.
f) Un proceso concreto consume mucha memoria y quieres ver sus contextos.

**Ejercicio 3. Ajustes por ámbito.** Analiza:

a) Un proceso ETL necesita 1 GB de `work_mem`. ¿Cómo lo concederías sin cambiar el valor global?
b) ¿Por qué subir `work_mem` globalmente a 1 GB es peligroso?
c) Un `CREATE INDEX` sobre una tabla grande es lento. ¿Qué parámetros de sesión ajustarías?
d) ¿Qué parámetros tienen contexto `postmaster` y cuáles `user` entre `shared_buffers`, `work_mem` y `effective_cache_size`?
e) ¿Cuándo tendría sentido ajustar `wal_buffers` o las cachés SLRU?

**Ejercicio 4. Proporción de aciertos e interpretación.** Analiza:

a) Escribe la fórmula de la proporción de aciertos e indica su fuente.
b) Explica tres matices que limitan su interpretación.
c) ¿Qué herramientas distinguen las lecturas reales de disco?
d) ¿Es preocupante una proporción del 70 % en un almacén de datos? Justifica.
e) Interpreta `Buffers: shared hit=120 read=50000` en un plan.

**Ejercicio 5. Riesgos y comparación.** Analiza:

a) Explica cada riesgo de memoria del material y su prevención.
b) Con `vm.overcommit_memory = 2`, una consulta falla con `out of memory`. ¿Por qué se considera preferible a la alternativa?
c) ¿Qué ocurre con `/dev/shm` en un contenedor y cómo afecta a las consultas paralelas?
d) Compara la gestión de memoria de PostgreSQL y Oracle (caché, memoria de trabajo, gestión automática).
e) ¿Por qué la ausencia de un límite global de memoria de trabajo hace críticos `work_mem` y el número de conexiones?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Compartida (shared_buffers, wal_buffers, bloqueos, SLRU) reservada al arrancar; dinámica en /dev/shm; privada por proceso (work_mem, mantenimiento, temp_buffers, cachés); caché del SO. La privada depende de las conexiones. |
| T2 | La E/S pasa por el sistema de archivos: doble caché. La caché del SO necesita espacio; con valores altos no siempre mejora. |
| T3 | Contador de uso de 0 a 5; el puntero lo decrementa y reutiliza el búfer cuando llega a 0. Los anillos evitan que los recorridos grandes, VACUUM o COPY expulsen la caché útil. |
| T4 | Estimación para el optimizador (shared_buffers + caché del SO); no reserva memoria. Bajo infravalora los índices; alto los sobrevalora. |
| T5 | Es por operación y se multiplica por operaciones, paralelos y conexiones. Al superarlo vuelca a disco (temporales), no falla. Las operaciones hash pueden usar work_mem × 2. |
| T6 | VACUUM, CREATE INDEX, FK, restauraciones; autovacuum_work_mem (-1 = maintenance), total = trabajadores × valor. En la 17, TidStore sin el límite de 1 GB y con menos consumo. |
| T7 | Contextos jerárquicos que se liberan en bloque. `pg_backend_memory_contexts`, `pg_log_backend_memory_contexts(pid)`, `pg_shmem_allocations`. |
| T8 | Cada conexión es un proceso con cachés de catálogo y planes. Con miles de tablas, particiones o funciones y conexiones de larga duración. |
| T9 | Checkpointer (todas las sucias en cada checkpoint), bgwriter (continuo), sesiones (si la víctima está sucia). Presión: shared_buffers pequeño o bgwriter insuficiente. |
| P1 | a) 16 GB; 32–48 GB; 16–64 MB conservador; 1–2 GB; explícito de 256 MB a 1 GB. b) Con 32 MB: 60×3×32 MB ≈ 5,6 GB (≈ 11 GB con hash al doble). c) Compartida + conexiones + trabajo + autovacuum + mantenimiento + paralelas + SO; la caché del SO no debe ser cero. d) `postgres -C shared_memory_size_in_huge_pages`, `vm.nr_hugepages`, `huge_pages_status`. e) THP desactivado, overcommit=2, swappiness bajo. |
| P2 | a) work_mem insuficiente: subirlo por rol o sesión, o reducir las filas. b) Sobrecompromiso: overcommit=2, work_mem moderado, pool, proteger el postmaster. c) Escrituras de las sesiones: shared_buffers o bgwriter. d) Consulta ineficiente con todo en caché: optimizar el SQL. e) Cachés de catálogo: pool con reciclado de conexiones y diseño de particiones. f) `pg_log_backend_memory_contexts(pid)`. |
| P3 | a) ALTER ROLE etl SET work_mem o SET LOCAL. b) Multiplicativo: riesgo de OOM. c) maintenance_work_mem y max_parallel_maintenance_workers. d) shared_buffers: postmaster; work_mem y effective_cache_size: user. e) Casos concretos de contención (por defecto suelen bastar). |
| P4 | a) blks_hit / (hit + read) en pg_stat_database. b) Alto no implica rápido; read puede venir de la caché del SO; en DW es normal que sea bajo. c) `track_io_timing`, `pg_stat_io`. d) No, por recorridos mayores que la memoria. e) Casi todo se leyó del SO o del disco: acceso de gran volumen o caché fría. |
| P5 | a) OOM (overcommit=2), swap (dimensionar, swappiness), out of memory (revisar la consulta), caché del SO sin espacio (margen), conexiones con cachés grandes (pools), /dev/shm (`--shm-size`). b) Falla la consulta en lugar de que el kernel mate procesos y reinicie el clúster. c) 64 MB por defecto: fallos en paralelismo; ampliarlo. d) PG: shared_buffers moderado + SO, work_mem sin límite global, valores fijos; Oracle: buffer cache grande con E/S directa, PGA con target y limit, gestión automática. e) Nada frena la suma: hay que controlarla con la configuración y los pools. |

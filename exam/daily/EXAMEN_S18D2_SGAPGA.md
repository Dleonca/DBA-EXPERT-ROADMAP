# Examen diario — Semana 18, Día 2: SGA y PGA

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 18, Día 2: *SGA y PGA*), `FUNDAMENTALS/S18D2_SGA_PGA.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Modos de gestión de la memoria (AMM, ASMM, manual, mínimos con ASMM).
  - Gránulos, MMAN y redimensionamiento (`SGA_MAX_SIZE`, `V$SGA_DYNAMIC_COMPONENTS`, `V$SGA_RESIZE_OPS`).
  - Páginas enormes y `USE_LARGE_PAGES`.
  - *Buffer cache* (estados, LRU con *touch count*, lecturas directas, pools `KEEP`/`RECYCLE`, cachés no estándar).
  - *Shared pool* (*library cache*, *dictionary cache*, *result cache*, subpools) y `ORA-04031`.
  - Otros componentes (*large pool*, *java pool*, *streams pool*, *redo log buffer*, *In-Memory*).
  - PGA (UGA, áreas de trabajo, modos óptimo/una pasada/varias pasadas, `PGA_AGGREGATE_TARGET` frente a `PGA_AGGREGATE_LIMIT`).
  - Memoria en una CDB (límites y garantías por PDB).
  - Reparto típico; asesores de memoria; diagnóstico de problemas.
  - Lectura de un bloque; análisis y *shared pool*; asignación de memoria de trabajo.
  - Criterios de dimensionamiento; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Procesos de fondo → Semana 18, Día 3; archivos físicos → Semana 18, Día 4; CDB/PDB → Semana 18, Día 5.
  - Parámetros, SPFILE y arranque → Semana 19.
  - AWR, ASH y vistas dinámicas en profundidad → Semana 23.
  - SGA profunda, latches y mutex → Semanas 31 y 33; parsing y cursor sharing → Semana 32.
  - Resource Manager y *capacity planning* → Semanas 34 y 39.

---

## Sección teórica

1. Compara AMM, ASMM y la gestión manual. ¿Por qué AMM es incompatible con las páginas enormes y en qué entornos se recomienda ASMM?

2. ¿Qué es un gránulo y qué hace MMAN? ¿Qué indican redimensionamientos muy frecuentes entre la *buffer cache* y la *shared pool*?

3. Explica los valores de `USE_LARGE_PAGES`. ¿Qué garantiza `ONLY` y qué beneficio aportan las páginas enormes?

4. Explica los estados de un búfer y el algoritmo LRU con contador de accesos. ¿Qué son las lecturas directas?

5. ¿Para qué sirven los pools `KEEP` y `RECYCLE`?

6. Describe los componentes de la *shared pool*. ¿Qué significa `ORA-04031` y cuáles son sus causas habituales?

7. Explica la función de la *large pool* y del *redo log buffer*. ¿Qué indica la espera `log buffer space`?

8. Explica los modos de ejecución de un área de trabajo. ¿Por qué `PGA_AGGREGATE_TARGET` es un objetivo y no un límite, y qué hace `PGA_AGGREGATE_LIMIT`?

9. ¿Cómo se comparte la memoria entre las PDB de una CDB? ¿Qué parámetros a nivel de PDB evitan el problema del vecino ruidoso?

---

## Sección práctica

**Ejercicio 1. Dimensionamiento.** Un servidor dedicado con 256 GB alojará una CDB OLTP con tres PDB.

a) ¿Qué modo de gestión elegirías y por qué?
b) Propón un reparto de SGA, PGA objetivo, PGA límite y margen para el SO.
c) ¿Cómo garantizarías que toda la SGA esté en páginas enormes?
d) ¿Fijarías mínimos de componentes? ¿Cuándo?
e) ¿Qué límites por PDB aplicarías para evitar el vecino ruidoso?
f) ¿Cómo cambiaría el reparto en una carga analítica?

**Ejercicio 2. Diagnóstico.** Indica la causa probable, la fuente de diagnóstico y la acción:

a) `ORA-04031: unable to allocate N bytes of shared memory` en horas punta.
b) Esperas `library cache: mutex X` y `cursor: pin S` altas.
c) Esperas `direct path write temp` en informes nocturnos.
d) `ORA-04036` durante un proceso PL/SQL.
e) Esperas `db file sequential read` altas en una carga OLTP.
f) La *shared pool* crece continuamente a costa de la *buffer cache*.

**Ejercicio 3. Asesores.** Analiza:

a) ¿Qué pregunta responde cada asesor: `V$SGA_TARGET_ADVICE`, `V$DB_CACHE_ADVICE`, `V$SHARED_POOL_ADVICE`, `V$PGA_TARGET_ADVICE`?
b) ¿Por qué hay que esperar un periodo representativo antes de usar sus estimaciones?
c) ¿Qué muestra `V$PGASTAT` y qué indica un recuento de sobreasignaciones alto?
d) ¿Cómo verías las áreas de trabajo por sentencia y sus ejecuciones de una o varias pasadas?
e) ¿Cómo verías el reparto de la *shared pool* por componente?

**Ejercicio 4. Funcionamiento interno.** Describe:

a) La lectura de un bloque con acierto y con fallo en la *buffer cache*.
b) Cómo se construye una versión consistente de un bloque.
c) Qué ocurre en la *shared pool* durante un análisis completo y cuándo surge `ORA-04031`.
d) Cómo se asigna memoria a una operación de ordenación en la PGA.
e) Qué hace Oracle si la PGA total supera `PGA_AGGREGATE_LIMIT`.

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Tamaño y papel de la caché de datos y uso de la caché del SO.
b) Caché de SQL (compartida frente a por sesión).
c) Gestión de la memoria de trabajo y existencia de un límite global.
d) Gestión automática de la memoria.
e) Errores típicos de memoria.
f) Control de memoria por "base".

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | AMM: MEMORY_TARGET reparte SGA y PGA (usa /dev/shm, incompatible con páginas enormes); ASMM: SGA_TARGET + PGA_AGGREGATE_TARGET; manual: cada componente. ASMM con páginas enormes en producción; AMM en sistemas pequeños. |
| T2 | Unidad de asignación (4–64 MB según el tamaño de la SGA); MMAN mueve gránulos. Las oscilaciones suelen indicar un problema de la carga (literales). |
| T3 | TRUE (usa las que haya), ONLY (no arranca sin todas), AUTO, AUTO_ONLY, FALSE. ONLY garantiza la SGA entera en páginas enormes: menos tablas de páginas y sin paginación. |
| T4 | Libre, limpio, sucio, fijado; los bloques con muchos accesos permanecen y los recorridos grandes van al extremo frío. Lecturas directas: segmentos grandes a la PGA sin pasar por la caché. |
| T5 | KEEP retiene objetos pequeños muy usados; RECYCLE aísla objetos con acceso aleatorio grande. |
| T6 | Library cache (cursores, PL/SQL), dictionary cache, result cache, subpools, reservada. No hay memoria contigua: literales que fragmentan, pool pequeña, asignaciones grandes, errores. |
| T7 | Large pool: servidores compartidos/DRCP, RMAN, paralelismo. Redo buffer: entradas antes de LGWR; log buffer space = búfer pequeño o LGWR lento. |
| T8 | Óptimo (en memoria), una pasada (temporal una vez), varias pasadas (muy costoso). El objetivo reparte las áreas de trabajo y puede superarse (PL/SQL, sesiones); LIMIT es el tope duro (ORA-04036). |
| T9 | SGA y PGA de la instancia compartidas; por PDB: SGA_TARGET, SGA_MIN_SIZE, mínimos de cache/shared pool, PGA_AGGREGATE_TARGET/LIMIT, más Resource Manager. |
| P1 | a) ASMM con páginas enormes. b) SGA ~150 GB (cache ~120, shared ~20), PGA 40 GB, límite 80 GB, ~20 GB para el SO y margen. c) USE_LARGE_PAGES=ONLY y nr_hugepages calculado. d) Sí, si hay redimensionamientos oscilantes. e) SGA_TARGET/SGA_MIN_SIZE y PGA_AGGREGATE_LIMIT por PDB. f) Más PGA. |
| P2 | a) Literales o shared pool pequeña: binds, mínimo de shared pool (V$SGASTAT, V$SGA_RESIZE_OPS). b) Análisis excesivos: binds. c) PGA insuficiente u ordenaciones grandes: V$SQL_WORKAREA, PGA o SQL. d) PGA excesiva por sesión: LIMIT en BULK COLLECT. e) Caché insuficiente o SQL ineficiente: V$DB_CACHE_ADVICE y optimizar. f) Literales: binds y mínimo de cache. |
| P3 | a) Tiempo de la base con otra SGA; lecturas físicas con otra caché; análisis ahorrado; aciertos y sobreasignaciones de la PGA. b) Se basan en la carga observada desde el arranque. c) PGA asignada, usada, máximo, cache hit %; el objetivo es demasiado bajo. d) V$SQL_WORKAREA(_ACTIVE). e) V$SGASTAT. |
| P4 | a) Hash con latches cache buffers chains; acierto: touch count y lectura lógica; fallo: búfer libre desde el extremo frío (DBWn si hay sucios) y db file sequential read. b) Bloque CR aplicando undo. c) Diccionario, optimización y memoria para el cursor (desalojando); sin memoria contigua, ORA-04031. d) El gestor calcula según el objetivo y el uso global; óptimo o vuelco al temporal. e) Termina las llamadas de las sesiones que más consumen. |
| P5 | a) Oracle: buffer cache grande con E/S directa; PG: shared_buffers moderado + caché del SO. b) Library cache compartida frente a planes por sesión. c) PGA global con límite frente a work_mem sin límite global. d) AMM/ASMM con asesores frente a valores fijos. e) ORA-04031/04036 frente a out of memory/OOM. f) Límites por PDB frente a nada (clúster). |

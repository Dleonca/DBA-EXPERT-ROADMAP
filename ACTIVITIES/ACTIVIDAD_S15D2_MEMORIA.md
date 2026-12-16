# Actividad práctica — Semana 15, Día 2: Memoria

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S15D2_MEMORIA.md`).

1. **Configurar la memoria de un servidor.** Propón valores iniciales para un servidor dedicado de 128 GB con carga mixta (OLTP durante el día, informes por la noche) y 400 conexiones a través de un pool de 80 conexiones reales al servidor: `shared_buffers`, `effective_cache_size`, `work_mem`, `maintenance_work_mem`, `autovacuum_work_mem` y páginas enormes. Justifica cada valor y explica por qué `effective_cache_size` no reserva memoria.

2. **El peor caso de `work_mem`.** Explica por qué `work_mem` no es un límite por sesión sino por operación de ordenación o hash (y puede multiplicarse por los nodos del plan y los trabajadores paralelos). Calcula el peor caso de memoria de trabajo para tu configuración del punto 1 con 80 conexiones activas, consultas con 4 operaciones de ordenación o hash y 2 trabajadores paralelos. Decide cómo ajustarías `work_mem` de forma global y para el usuario de informes, y qué señal del material indicaría que es insuficiente (archivos temporales).

3. **La proporción de aciertos de caché.** Un gerente pide "subir el *cache hit ratio* al 99,9 %". Explica, según el material, por qué esta métrica tiene matices: qué cuenta como acierto, por qué no ve la caché del sistema operativo y por qué un recorrido completo de una tabla grande puede bajarla sin que haya un problema real. Describe qué analizarías en su lugar (contenido de `shared_buffers`, escrituras de búferes por tipo de proceso, lecturas físicas reales).

4. **Riesgos de memoria y comparación con Oracle.** Analiza y propone acción:
   - a) Una sesión concreta consume varios GB de memoria: explica cómo investigarías sus contextos de memoria.
   - b) Tras subir `shared_buffers`, el servidor no arranca porque no hay suficientes páginas enormes reservadas: explica cómo calcularías el tamaño real de la memoria compartida.
   - c) Explica por qué un `shared_buffers` excesivo puede empeorar el rendimiento en PostgreSQL y en qué se diferencia de dimensionar el *buffer cache* de Oracle (doble almacenamiento, E/S directa).
   - d) Explica cómo decide el algoritmo de reloj qué búfer reemplazar.

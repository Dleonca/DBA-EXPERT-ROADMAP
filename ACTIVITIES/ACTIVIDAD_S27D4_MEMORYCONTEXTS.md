# Actividad práctica — Semana 27, Día 4: Memory contexts

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S27D4_MEMORY_CONTEXTS.md`).

## 1. `work_mem` no es por proceso

Un servidor tiene `work_mem = 256MB` global y 300 conexiones. Una consulta de informes con tres nodos de *hash* y dos de ordenación se ejecuta con 4 trabajadores paralelos.

Estima el consumo en el peor caso de esa consulta, explica por qué `work_mem` es un límite por nodo y no por proceso, y propone cómo lo configurarías (global, por rol, por operación) para evitar picos con concurrencia.

## 2. Investigar un proceso con mucha memoria

Un proceso servidor aparece con 6 GB en `top`. Siguiendo el método del material, describe qué harías en cada paso (identificación con la medida adecuada, relación con la sesión, volcado de contextos, localización del contexto grande, actuación). Explica por qué sumar el RSS de todos los procesos sobrestima el consumo.

## 3. Patrones de consumo

Para cada contexto grande encontrado en el volcado, indica qué patrón revela y qué acción tomarías:

a) `CacheMemoryContext` de 800 MB en una conexión que lleva 20 días abierta en una base con miles de particiones.
b) `ExecutorState`/`HashTableContext` grande en una consulta en curso.
c) Muchos `CachedPlan` en una sesión que prepara sentencias dinámicas sin reutilizarlas.
d) Un contexto de una extensión que crece de forma continua.

## 4. Proteger el servidor

Una noche, el *OOM killer* termina un proceso servidor y todas las sesiones se reinician. El servidor usa `vm.overcommit_memory = 0` y PostgreSQL se ejecuta en un contenedor con `/dev/shm` de 64 MB.

Explica qué ocurrió y por qué afecta a todas las sesiones, y propone las medidas de protección (sobrecompromiso, `oom_score_adj`, `/dev/shm`, límites del contenedor, vida máxima de las conexiones). Compara en dos líneas cómo limita Oracle la memoria privada total.

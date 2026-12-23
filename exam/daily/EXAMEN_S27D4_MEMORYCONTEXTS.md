# Examen diario — Semana 27, Día 4: Memory contexts

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 27, Día 4: *Memory contexts*), `FUNDAMENTALS/S27D4_MEMORY_CONTEXTS.md`.
- **Motores involucrados:** PostgreSQL, con el sistema operativo Linux (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Modelo de contextos jerárquicos: asignación, reinicio y eliminación.
  - Contextos principales y su duración; tipos de asignador (visión general).
  - Relación con `work_mem` y `hash_mem_multiplier`; lo que no limitan.
  - Memoria compartida dinámica (DSM/DSA).
  - Observación desde SQL, desde el registro y desde el SO (RSS, PSS, memoria privada).
  - Patrones de consumo excesivo; falta de memoria y *OOM killer*.
  - Método para investigar un proceso con mucha memoria.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Reacción del *postmaster* ante la caída de un proceso, en detalle → Semana 27, Día 5.
  - PGA de Oracle → Semana 31.
  - Optimización de planes y estimaciones → Semana 36.
  - Decodificación lógica → Semana 45; contenedores → Semanas 57 y 58.
  - Las funciones de programación en C del núcleo no se evalúan más allá del concepto.

---

## Sección teórica

1. ¿Qué es un contexto de memoria y qué problema evita frente a liberar cada asignación por separado?

2. ¿Qué diferencia hay entre reiniciar y eliminar un contexto? ¿Qué ocurre con sus descendientes?

3. Ordena por duración `ExprContext`, `MessageContext`, `ExecutorState`, `CacheMemoryContext` y el contexto de la transacción, e indica qué guarda cada uno.

4. ¿Qué memoria permanece entre consultas y explica que las conexiones antiguas ocupen más?

5. ¿Por qué `work_mem` no es un límite por consulta ni por proceso? ¿Qué añade `hash_mem_multiplier`?

6. Enumera cuatro consumos de memoria que `work_mem` no controla.

7. Distingue RSS, PSS y memoria privada. ¿Por qué sumar el RSS de todos los procesos engaña?

8. ¿Por qué el RSS de un proceso puede no bajar aunque PostgreSQL haya liberado sus contextos?

9. Compara el error `out of memory` con la actuación del *OOM killer*. ¿Cuál es preferible y cómo se favorece?

---

## Sección práctica

**Ejercicio 1. Calcular el consumo.** Una consulta tiene 3 nodos de ordenación y 2 de *hash*, con `work_mem = 64MB`, `hash_mem_multiplier = 2.0` y 4 trabajadores paralelos además del líder.

a) Calcula el máximo teórico de memoria de estas operaciones.
b) ¿Cuánto sería con 20 sesiones ejecutándola a la vez?
c) ¿Por qué el consumo real suele ser menor?
d) ¿Qué ocurre cuando un nodo de ordenación supera su límite?
e) ¿Cómo permitirías más memoria solo al usuario de informes?

**Ejercicio 2. Investigar un proceso.** `top` muestra un proceso servidor con 9 GB de RSS en un servidor con `shared_buffers = 8GB`.

a) ¿Es necesariamente un problema? ¿Qué medida consultarías?
b) La memoria privada resulta ser de 6,5 GB. Describe los pasos siguientes.
c) Escribe la orden que vuelca sus contextos e indica dónde aparece el resultado.
d) El volcado muestra 5,9 GB en `CacheMemoryContext`. ¿Qué causa sospechas y qué solución propones?
e) ¿Y si los 5,9 GB estuvieran en `HashTableContext` bajo `ExecutorState`?

**Ejercicio 3. Asociar patrón y contexto.** Indica el contexto implicado, la causa y la solución:

a) Un ORM prepara 20.000 sentencias distintas por conexión.
b) Una base con 60.000 particiones y conexiones que viven semanas.
c) Una consulta generada con 80.000 valores en `IN (…)`.
d) `string_agg` sobre 50 millones de filas.
e) Un contexto de una extensión crece sin parar durante días.
f) Una consulta falla con `could not resize shared memory segment … No space left on device` dentro de un contenedor.

**Ejercicio 4. Falta de memoria.** Un servidor dedicado de 64 GB con `vm.overcommit_memory = 0` sufre cada semana la muerte de un proceso por el *OOM killer*.

a) ¿Qué ven las aplicaciones y por qué les afecta a todas?
b) ¿Dónde buscarías la confirmación?
c) ¿Qué cambio del núcleo propondrías y qué pasaría entonces al agotarse la memoria?
d) ¿Por qué se protege al *postmaster* y no a todos sus hijos?
e) ¿Qué ajustes de PostgreSQL y de las conexiones revisarías?
f) ¿Cómo verificarías que la solución funciona?

**Ejercicio 5. Observar la propia sesión.** Quieres enseñar a un compañero cómo crece la memoria.

a) Escribe la consulta que muestre los diez contextos mayores de tu sesión.
b) ¿Qué contexto esperas que crezca tras acceder a miles de tablas?
c) ¿Qué contexto desaparece al terminar una consulta con un *hash* grande?
d) ¿Por qué esa vista no sirve para analizar otra sesión?
e) ¿Desde qué versión están disponibles la vista y la función de volcado, y qué permiso exige esta última?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Región de memoria con vida definida y jerárquica: se libera todo de una vez, lo que evita fugas y simplifica la gestión de errores. |
| T2 | Reiniciar libera su contenido y conserva el contexto; eliminar lo destruye. Ambos afectan a los descendientes. |
| T3 | Tupla (expresiones) < ejecución (estado del plan) ≲ mensaje (texto, árbol, plan) < transacción (si es explícita) < proceso (cachés). Se acepta explicar que mensaje y transacción dependen del caso. |
| T4 | Cachés del catálogo, planes preparados y funciones PL/pgSQL compiladas. |
| T5 | Se aplica a cada nodo y a cada proceso paralelo; el *hash* puede usar `work_mem` × multiplicador. |
| T6 | Cachés de catálogo, planes cacheados, estado de PL/pgSQL, listas enormes de valores, agregados que construyen valores grandes. |
| T7 | Residente con la compartida tocada; compartida repartida entre procesos; propia del proceso. El RSS cuenta `shared_buffers` muchas veces. |
| T8 | La biblioteca C puede conservar la memoria liberada; se devuelve al cerrar la conexión. |
| T9 | El primero aborta solo la operación de una sesión; el segundo mata un proceso y reinicia todas las sesiones. Preferible el error: `vm.overcommit_memory = 2`. |
| P1 | a) (3 × 64 + 2 × 128) × 5 = 2.240 MB. b) 44.800 MB, unos 43,75 GB. c) No todos los nodos alcanzan el límite ni coinciden en el tiempo. d) Vuelca a archivos temporales. e) `ALTER ROLE informes SET work_mem = …`. |
| P2 | a) No: puede incluir hasta 8 GB compartidos. PSS o memoria privada (`smaps_rollup`). b) Relacionar el PID con la sesión y volcar los contextos. c) `SELECT pg_log_backend_memory_contexts(pid)`: registro del servidor. d) Conexión larga que tocó muchísimos objetos: vida máxima en el *pool* y menos particiones. e) Consulta en curso: `work_mem`, estimaciones o plan. |
| P3 | a) `CachedPlan*`: limitar la caché del controlador. b) `CacheMemoryContext`: vida máxima. c) `MessageContext`/`ExecutorState`: tabla temporal o arrays por lotes. d) `ExecutorState`: valor enorme, revisar la consulta (además, el límite de 1 GB por valor). e) Fuga: identificar y actualizar la extensión. f) DSM: `/dev/shm` pequeño, ampliarlo. |
| P4 | a) Desconexión general, recuperación y reconexión: la memoria compartida puede estar dañada. b) `dmesg`/`journalctl` y registro (`signal 9`). c) `overcommit_memory = 2` con proporción adecuada: error en una sesión. d) Su muerte detiene el servicio; los hijos deben seguir siendo candidatos. e) `work_mem`, `shared_buffers`, conexiones, *pool*, consultas mayores. f) Sin nuevos eventos y con margen medido en los picos. |
| P5 | a) `pg_backend_memory_contexts` ordenada por `total_bytes DESC LIMIT 10`. b) `CacheMemoryContext`. c) `ExecutorState` y sus hijos. d) Solo muestra la propia. e) Desde la 14; superusuario o permiso concedido. |

# Examen diario — Semana 27, Día 1: Arquitectura interna

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 27, Día 1: *Arquitectura interna*), `FUNDAMENTALS/S27D1_ARQUITECTURA_INTERNA.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general de arquitectura).
- **Temas incluidos (nivel de comprensión de *internals*):**
  - Subsistemas del servidor y su relación con el código fuente.
  - Recorrido de una consulta (análisis, reescritura, planificación, ejecución); protocolo simple y extendido.
  - Capas de acceso a los datos (métodos de acceso, gestor de búferes, *smgr*, VFD, SO).
  - Memoria compartida: creación, tamaño fijo, estructuras principales; memoria dinámica.
  - Comunicación entre procesos y jerarquía de sincronización (*spinlock*, *LWLock*, bloqueo pesado, predicado, *fast-path*).
  - Componentes del sistema transaccional (visión general); puntos de extensión; herramientas de observación.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `shared_buffers` → Semana 27, Día 2; gestor de búferes → Día 3; contextos de memoria → Día 4; procesos → Día 5.
  - MVCC, visibilidad y XID en profundidad → Semana 28.
  - WAL y *checkpoints* → Semana 29; *vacuum* interno → Semana 30.
  - Arquitectura interna de Oracle → Semanas 31 a 34.
  - Planificador y costes → Semana 36.
  - No se exige memorizar nombres de archivos ni de funciones del código.

---

## Sección teórica

1. Describe las fases por las que pasa una sentencia `SELECT` sobre una vista, desde el texto hasta la primera fila. ¿En qué fase desaparece la vista?

2. ¿Qué diferencia hay entre el análisis sintáctico y el semántico? Indica qué tipo de error detecta cada uno.

3. ¿Qué cambia en ese recorrido con el protocolo extendido? Distingue plan genérico y plan a medida.

4. Ordena las capas que intervienen entre el ejecutor y el disco, y explica qué abstrae cada una.

5. ¿Qué significa que PostgreSQL use E/S con búfer del sistema operativo? ¿Qué consecuencia tiene para la memoria?

6. ¿Por qué `shared_buffers`, `max_connections` y `max_locks_per_transaction` exigen reinicio y `work_mem` no?

7. Compara *spinlock*, *LWLock* y bloqueo pesado en duración, objeto protegido y visibilidad para el DBA.

8. ¿Qué es el *fast-path* de bloqueos y por qué una consulta sobre cientos de particiones puede provocar esperas en `LWLock:LockManager`?

9. ¿Qué es un *hook* y por qué `pg_stat_statements` debe cargarse con `shared_preload_libraries`?

---

## Sección práctica

**Ejercicio 1. Localizar la fase.** Indica en qué subsistema se produce o se decide cada situación y justifícalo:

a) `ERROR: syntax error at or near "FORM"`.
b) `ERROR: column "importe" does not exist`.
c) Una política de seguridad por filas añade una condición a la consulta.
d) Se elige un *hash join* en lugar de un *nested loop*.
e) Se comprueba si una tupla es visible para la instantánea.
f) Una conexión se rechaza por `pg_hba.conf`.

**Ejercicio 2. Una lectura por índice.** Una consulta recupera una fila por clave primaria.

a) Describe el recorrido capa a capa hasta devolver la fila.
b) ¿En qué puntos puede aparecer `LWLock:BufferMapping`, `LWLock:BufferContent` e `IO:DataFileRead`?
c) ¿Qué ocurre si el bloque no está en `shared_buffers` pero sí en la caché del SO?
d) ¿Por qué se leen al menos dos relaciones distintas?
e) ¿Cómo puede esta lectura llegar a modificar una página?

**Ejercicio 3. Memoria compartida.** Un servidor tiene `max_connections = 200`, `max_prepared_transactions = 0` y `max_locks_per_transaction = 64`.

a) ¿Con cuántas entradas se dimensiona la tabla de bloqueos?
b) Una copia lógica de una base con 30.000 tablas falla con `out of shared memory` y la sugerencia de aumentar `max_locks_per_transaction`. Explica la causa.
c) ¿Qué valor propondrías y qué exige aplicarlo?
d) Escribe la consulta que muestre las diez mayores estructuras de la memoria compartida.
e) ¿Qué diferencia hay entre esa memoria y la que usa una consulta paralela para comunicarse?

**Ejercicio 4. Interpretar esperas.** Clasifica cada evento por mecanismo e indica qué investigarías:

a) `Lock / transactionid`.
b) `LWLock / LockManager`.
c) `IO / DataFileRead`.
d) `LWLock / XactSLRU` (o su equivalente según la versión).
e) `Client / ClientRead`.
f) ¿Cuáles aparecen en `pg_locks` y cuáles no? ¿Por qué?

**Ejercicio 5. Razonar sobre la arquitectura.** Valora cada afirmación (correcta, incorrecta o depende) y argumenta:

a) "Los planes de PostgreSQL se comparten entre todas las sesiones."
b) "Tras un `ALTER TABLE`, hay que reconectar para que las demás sesiones vean la nueva definición."
c) "Si no hay filas en `pg_locks` sin conceder, no hay contención en el servidor."
d) "Una extensión puede añadir un tipo de índice nuevo sin modificar el núcleo."
e) "`debug_print_plan` es una buena opción permanente en producción para auditar planes."

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Análisis sintáctico, semántico, reescritura, planificación, ejecución. La vista se expande en la reescritura. |
| T2 | Gramática frente a resolución de nombres y tipos contra los catálogos: error de sintaxis frente a objeto o columna inexistente. |
| T3 | Se separan `Parse`, `Bind` y `Execute`; se reutiliza el análisis. El genérico no depende de los valores; el plan a medida se genera para cada `Bind` (`plan_cache_mode`). |
| T4 | Método de acceso (tuplas) → gestor de búferes (páginas en caché) → *smgr* (bloques y *forks*) → VFD (descriptores) → SO. |
| T5 | Las lecturas y escrituras pasan por la caché del SO: una página puede estar duplicada, lo que condiciona el tamaño de `shared_buffers`. |
| T6 | Dimensionan estructuras compartidas reservadas una sola vez al arrancar; `work_mem` es memoria privada de cada proceso. |
| T7 | Nanosegundos, campos mínimos, casi invisible; microsegundos, estructuras compartidas, `LWLock`; hasta el fin de la transacción, objetos de usuario, `pg_locks` y con detección de deadlocks. |
| T8 | Bloqueos débiles registrados por proceso sin usar la tabla compartida, con *slots* limitados (16; configurable en la 18). Al superarlos, pasan a la tabla y compiten por sus particiones. |
| T9 | Función instalada en un punto del código. Necesita reservar memoria compartida e instalarse antes de crear los procesos. |
| P1 | a) Analizador sintáctico. b) Análisis semántico. c) Reescritura. d) Planificador. e) Método de acceso *heap* con la instantánea. f) Autenticación, antes de procesar consultas. |
| P2 | a) Ejecutor → índice → búferes → (SO) → TID → *heap* → visibilidad. b) Búsqueda o carga en la tabla de correspondencia; examen de la página; fallo de caché. c) Se cuenta como lectura, pero es rápida. d) Índice y tabla. e) Al poner bits de pista (o podar), la página queda sucia. |
| P3 | a) 64 × 200 = 12.800. b) Una sola transacción bloquea todas las tablas y agota la tabla compartida (el parámetro es una media, no un límite por transacción). c) P. ej., 256 (51.200 entradas): reinicio. d) `pg_shmem_allocations` ordenada por `allocated_size DESC LIMIT 10`. e) Dinámica (DSM), creada durante la ejecución. |
| P4 | a) Bloqueo pesado: transacción que lo retiene. b) Ligero: muchas relaciones o particiones por consulta. c) E/S: sentencias y latencia. d) Ligero: caché del estado de transacciones. e) Espera al cliente, normalmente inactiva. f) Solo los pesados y de predicado. |
| P5 | a) Incorrecta: son privados de cada sesión. b) Incorrecta: la cola de invalidación actualiza las cachés. c) Incorrecta: puede haber contención en *LWLocks* o E/S. d) Correcta: métodos de acceso extensibles. e) Incorrecta: volumen y uso de depuración; `auto_explain`. |

# Actividad práctica — Semana 27, Día 1: Arquitectura interna

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S27D1_ARQUITECTURA_INTERNA.md`).

## 1. Del síntoma al subsistema

Para cada síntoma, indica qué subsistema o capa interna está implicado (analizador, reescritor, planificador, ejecutor, gestor de búferes, gestor de bloqueos, sistema transaccional, SLRU…) y qué herramienta de observación del material usarías para confirmarlo:

a) Muchas sesiones esperando en un evento de tipo `LWLock` relacionado con el gestor de bloqueos al consultar una tabla con miles de particiones.
b) Una consulta tarda mucho en planificarse, pero poco en ejecutarse.
c) Actividad elevada en una caché SLRU.
d) Se quiere saber cuánta memoria compartida reserva cada componente.
e) Un proceso servidor consume el 100 % de una CPU y no se sabe en qué función.

## 2. El recorrido de una consulta

Describe, en orden, por qué capas pasa una sentencia `SELECT` que lee una fila por índice, desde que llega el mensaje del cliente hasta que se devuelve la fila. Para cada capa, indica qué memoria usa (compartida o privada del proceso) y qué estructura o mecanismo de sincronización interviene al acceder a la página.

## 3. Jerarquía de sincronización

Explica con tus palabras la diferencia entre *spinlocks*, *LWLocks* y bloqueos pesados (`Lock`): qué protegen, cuánto duran y dónde se observan. Después, clasifica estas esperas observadas en `pg_stat_activity` según el mecanismo y decide cuál investigarías primero en la aplicación y cuál en la configuración o el diseño:

- `Lock:relation`
- `LWLock:LockManager`
- `Lock:transactionid`
- `LWLock:BufferMapping`

## 4. Herramientas con criterio

Un compañero quiere activar `debug_print_plan` y lanzar `gdb` sobre procesos del primario de producción para estudiar un problema de rendimiento, y además hay seis extensiones con *hooks* instaladas "por si acaso". Evalúa los riesgos de cada propuesta, propone dónde y cómo hacerlo, y explica por qué ciertos parámetros relacionados con la memoria compartida exigen reinicio.

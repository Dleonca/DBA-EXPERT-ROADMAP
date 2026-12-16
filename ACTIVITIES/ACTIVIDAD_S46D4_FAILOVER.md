# Actividad práctica — Semana 46, Día 4: Failover

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S46D4_FAILOVER.md`).

## 1. Fases y tiempos

Descompón un failover automático con Patroni en sus fases (detección, elección, promoción, degradación del antiguo primario, redirección de la aplicación) y explica qué parámetro o componente determina la duración de cada una. Estima qué fase domina el tiempo total en un clúster con `ttl` de 30 segundos y réplicas al día, y cuál si la réplica candidata tiene mucho retraso de aplicación.

## 2. Elección del candidato

Un clúster asíncrono tiene tres réplicas:

| Réplica | Retraso | Etiqueta |
| --- | --- | --- |
| A | 2 MB | ninguna |
| B | 1,2 GB | ninguna |
| C | 0 MB | `nofailover` |

`maximum_lag_on_failover` es 1 MB. Cae el primario. Explica qué hará Patroni, por qué, qué pérdida de datos implica y qué opciones tendría el equipo si ninguna réplica fuera elegible. Indica quién debería autorizar un failover manual con pérdida de datos.

## 3. Escenarios de fallo

Indica el comportamiento esperado y el riesgo en cada escenario:

a) El agente Patroni del primario se cuelga sin watchdog.
b) Se pierde el quórum de etcd.
c) Un pico de latencia de red de 20 segundos con tiempos muy agresivos.
d) El antiguo primario vuelve tras el failover con transacciones no replicadas.

Para el caso d), explica qué hace `pg_rewind` con esas transacciones y cómo las conservarías antes de rebobinar.

## 4. Pruebas y después del failover

a) Diseña una prueba periódica de failover bajo carga: qué medirías (interrupción, pérdida de datos) y cómo.
b) Enumera lo que revisarías en el nuevo primario tras un failover (redundancia, backups, archivado, slots, suscripciones lógicas).
c) Explica qué debe preparar la aplicación para tolerar un failover.

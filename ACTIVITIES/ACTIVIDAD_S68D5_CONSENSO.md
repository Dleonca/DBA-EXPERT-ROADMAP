# Actividad práctica — Semana 68, Día 5: Consenso

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S68D5_CONSENSO.md`).

## 1. Propiedades y límites

Explica las propiedades del consenso (acuerdo, validez, terminación) y qué significa que los sistemas reales prioricen la seguridad sobre la vivacidad. Explica en tus palabras qué dice el resultado FLP y la diferencia entre tolerar fallos por caída (2f + 1) y bizantinos (3f + 1).

## 2. Raft paso a paso

Describe con una traza propia, para un clúster Raft de cinco nodos: la elección de un líder (términos, temporizadores, votos), la replicación de una entrada del log y el momento en que se considera confirmada. Explica qué ocurre si el líder queda aislado en una minoría y cómo se obtienen lecturas linealizables.

## 3. Distinguir mecanismos

Compara replicación síncrona, quórum de durabilidad, 2PC y consenso: qué problema resuelve cada uno, qué no garantiza y un ejemplo en la plataforma (PostgreSQL, Patroni, etcd, Oracle). Compara después Patroni con streaming frente a un grupo Raft (como en Oracle Globally Distributed Database en 23ai) en latencia de commit, granularidad y modelo de lecturas.

## 4. Operar etcd

a) Diseña la operación de etcd como sistema de consenso de la plataforma: discos, zonas, copias, compactación y métricas de liderazgo.
b) Explica cómo ajustarías los temporizadores para miembros con más latencia o con pausas del entorno.
c) Para cada modo de fallo, indica su efecto: pérdida del líder, pérdida de la mayoría, disco lento, partición de red.
d) Explica cuándo tiene sentido una base de datos basada en consenso y enumera errores frecuentes del material.

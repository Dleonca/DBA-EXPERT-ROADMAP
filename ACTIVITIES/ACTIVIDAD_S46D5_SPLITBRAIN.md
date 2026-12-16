# Actividad práctica — Semana 46, Día 5: Split-brain

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S46D5_SPLIT_BRAIN.md`).

## 1. Cómo se produce

Explica el problema fundamental ("¿está caído o solo no lo veo?") y analiza cómo podría producirse un split-brain en cada caso y qué capa de protección lo evita:

a) Partición de red con Patroni correctamente configurado.
b) La máquina virtual del primario se pausa 60 segundos y luego continúa.
c) El agente Patroni del primario se cuelga.
d) Un DBA promueve una réplica con `pg_ctl promote` fuera de Patroni.
e) Dos herramientas de alta disponibilidad gestionan los mismos nodos.

## 2. Capas de protección

Diseña las capas de protección contra el split-brain para un clúster crítico: DCS con quórum real, tiempos que deben cumplirse, watchdog (y en qué modo), enrutamiento solo a través del DCS, modo síncrono como barrera y modo *failsafe*. Para cada capa, explica qué cubre y qué límite tiene (por ejemplo, el watchdog software frente a un kernel bloqueado).

## 3. Detección y respuesta

a) Define las alertas que detectarían un split-brain (más de un primario, timelines divergentes, backends de escritura con más de un servidor).
b) Redacta el runbook de recuperación: aislar, preservar, determinar el punto de bifurcación, conciliar, reincorporar y analizar.
c) Explica por qué las secuencias generan un conflicto seguro al conciliar y por qué la conciliación es tan costosa.

## 4. Dos centros de datos

Una empresa tiene dos CPD y no quiere un tercer sitio. Explica qué ocurre si cae el CPD que tiene la mayoría de miembros de etcd, por qué el failover automático no es posible de forma segura en ese diseño, qué decisión humana y qué cercado previo exige, y qué cambio de arquitectura recomendarías. Compara disponibilidad frente a consistencia en tu respuesta.

# Actividad práctica — Semana 63, Día 4: State

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S63D4_STATE.md`).

## 1. Backend remoto seguro

Diseña el backend del estado de las bases de datos de producción en AWS o Azure: cifrado con clave propia, versionado, bloqueo, acceso restringido y sin acceso público. Explica por qué el estado debe tratarse como un secreto y por qué nunca usarías estados locales en configuraciones compartidas.

## 2. División del estado

Una organización tiene un único estado con la red, 60 bases de datos, sus réplicas y todos los entornos. Explica los riesgos (radio de impacto, bloqueos, tiempos de plan, permisos) y propone una división por entorno y componente, con las bases de producción en estados propios y pequeños.

## 3. Refactorizar y dejar de gestionar

Para cada necesidad, indica el mecanismo que usarías (`moved`, `removed`, `import`, comandos `state`) y por qué:

a) Mover la definición de una base de datos dentro de un módulo sin recrearla.
b) Dejar de gestionar con Terraform una base que pasa a otro equipo, sin destruirla.
c) Incorporar una base creada a mano.
d) Corregir un estado perdido.

Explica por qué se prefieren los bloques declarativos a los comandos imperativos sobre el estado.

## 4. Operaciones y recuperación

a) Tras un failover o una promoción de réplica hecha con la CLI, el siguiente plan propone cambios inesperados. Explica por qué y cómo reconciliarías código y estado como parte del runbook.
b) Diseña una detección programada de desviaciones.
c) Explica los riesgos de `force-unlock` con una ejecución en curso y de `state push`.
d) Explica qué contienen los planes guardados, por qué caducan y cómo los protegerías.
e) Describe cómo recuperarías el estado desde una versión anterior del backend.

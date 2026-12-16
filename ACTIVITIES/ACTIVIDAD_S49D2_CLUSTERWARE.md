# Actividad práctica — Semana 49, Día 2: Clusterware

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S49D2_CLUSTERWARE.md`).

## 1. Pertenencia y expulsiones

Explica cómo determina Clusterware qué nodos pertenecen al clúster (latidos de red y de disco), qué son los voting files y cómo se resuelve una partición de red. Para un clúster de tres nodos donde el nodo 3 pierde la red privada pero sigue viendo los voting files, describe qué ocurre y por qué el *fencing* es imprescindible.

## 2. Diagnosticar una expulsión

El nodo 2 se reinicia cada pocas semanas con mensajes de expulsión en el alert log de Clusterware. Enumera las causas posibles según el material (red privada inestable, nodo saturado, voting files, hora) y describe el procedimiento de diagnóstico: qué registros, herramientas (CHM, AHF/TFA) y comprobaciones del SO y de la red usarías. Explica por qué no cambiarías `misscount` o `disktimeout` para "resolverlo".

## 3. Recursos y comandos

a) Explica qué es un recurso de Clusterware y qué significa que su estado no coincida con su objetivo.
b) Indica qué comando usarías como comprobación básica del estado de los recursos.
c) Explica la pila de Clusterware y el orden de arranque de un nodo, y por qué conocerlo ayuda al diagnóstico.
d) Compara Oracle Restart con Clusterware en un clúster.

## 4. Diseño y protección

a) Diseña la red privada del clúster: redundancia (HAIP o bonding), MTU y latencia.
b) Diseña la ubicación de los voting files y del OCR (número, almacenamiento redundante, copias) y explica qué implica restaurar el OCR.
c) Explica qué haría `cluvfy` antes de una instalación, ampliación o parche.
d) Indica qué funcionalidades del material están desaprobadas en versiones recientes y por qué conviene evitarlas en diseños nuevos.

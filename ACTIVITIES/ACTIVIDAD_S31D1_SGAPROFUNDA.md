# Actividad práctica — Semana 31, Día 1: SGA profunda

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S31D1_SGA_PROFUNDA.md`).

## 1. Páginas enormes

Un servidor Linux con 512 GB de RAM aloja una instancia con una SGA de 300 GB gestionada con AMM. El SO muestra muchos GB en `PageTables`, hay intercambio esporádico y al subir la memoria apareció `ORA-00845`.

Explica qué está ocurriendo, por qué AMM y las páginas enormes no son compatibles, qué configuración recomendarías (modelo de gestión de memoria y `USE_LARGE_PAGES`) y cómo comprobarías tras el arranque que la SGA quedó en páginas enormes.

## 2. Oscilaciones de MMAN

`V$SGA_RESIZE_OPS` muestra que cada pocos minutos se mueven gránulos de la *buffer cache* a la *shared pool* y viceversa, y algunas operaciones son inmediatas. Interpreta la situación, explica qué efecto tienen las oscilaciones sobre las cachés y la carga, y propone cómo estabilizarlas sin ocultar la causa.

## 3. Diagnóstico de la SGA

Para cada pregunta, indica la fuente que usarías:

a) ¿Hay poca memoria libre en la *shared pool*?
b) ¿Qué estructuras de la SGA están en contención?
c) ¿Quedaron segmentos de memoria compartida huérfanos tras una caída que impiden arrancar?
d) ¿Cuántas páginas enormes están reservadas y libres?
e) ¿Cuál es la composición interna de la SGA por componentes?

Indica también por qué no consultarías las tablas `X$` con frecuencia en producción.

## 4. Comparación con PostgreSQL

Compara la SGA de Oracle con la memoria compartida de PostgreSQL en: peso en la memoria del servidor, redimensionamiento en caliente, caché de planes, caché del diccionario y mecanismos de protección. Explica qué consecuencia práctica tiene cada diferencia para el dimensionamiento de un servidor que alojara cualquiera de los dos motores.

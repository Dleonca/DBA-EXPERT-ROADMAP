# Actividad práctica — Semana 30, Día 2: Autovacuum

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S30D2_AUTOVACUUM.md`).

## 1. Lanzador y trabajadores

Explica cómo decide el lanzador qué base visitar y cada cuánto (`naptime`), qué prioridad aplica ante el riesgo de reinicio circular y cómo elige el trabajador las tablas. Después, razona qué le ocurre a la frecuencia de visita de cada base en un clúster con 300 bases y la configuración por defecto, y qué ajustarías.

## 2. Reparto del coste

Un DBA aumenta `autovacuum_max_workers` de 3 a 10 esperando que la limpieza vaya tres veces más rápida, pero no nota mejora. Explica por qué, qué parámetro debió ajustar a la vez y cómo protegerías a una tabla pequeña y muy activa que siempre espera detrás de tablas enormes.

## 3. Diagnóstico

Para cada observación, indica la causa probable y la actuación:

a) Durante horas, los trabajadores activos coinciden con `autovacuum_max_workers`.
b) El registro muestra `canceling autovacuum task` repetidamente en la misma tabla.
c) Tras un reinicio no limpio, autovacuum deja de procesar tablas que antes procesaba.
d) Una tabla grande nunca aparece como candidata y `track_counts = off`.
e) Alguien propone `autovacuum = off` "porque consume recursos".

## 4. Comparación y diseño

a) Compara autovacuum con las tareas automáticas de Oracle en planificación, objetivo, control de recursos y prioridad.
b) Indica qué novedades de las versiones recientes (16, 17, 18) aprovecharías en la administración de autovacuum y por qué.
c) Propón dos decisiones de diseño de la base que facilitan el trabajo de autovacuum.

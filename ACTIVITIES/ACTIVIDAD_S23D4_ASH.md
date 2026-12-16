# Actividad práctica — Semana 23, Día 4: ASH conceptos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S23D4_ASH.md`).

## 1. ¿ASH, AWR o `V$SESSION`?

Para cada pregunta, elige la fuente más adecuada y justifica con la granularidad y el alcance histórico:

a) ¿Qué ocurrió entre las 14:07 y las 14:09 de hoy, cuando la aplicación se congeló dos minutos?
b) ¿Cuántas veces se ejecutó una sentencia ayer y cuánto tardó de media por ejecución?
c) ¿Qué está esperando ahora mismo la sesión del proceso de facturación?
d) ¿Cómo ha evolucionado la carga total de la base en el último mes?
e) ¿Qué usuario concreto generó la carga de un pico del martes pasado?

## 2. Interpretación estadística

Un analista calcula el tiempo de un evento en un incidente de ayer sumando `TIME_WAITED` en `DBA_HIST_ACTIVE_SESS_HISTORY`, y además cuenta las filas para obtener "el número de ejecuciones" de una sentencia.

Explica por qué ambos cálculos son incorrectos, cómo se estima correctamente el tiempo a partir de las muestras (en memoria y en el historial) y qué fuente usarías para contar ejecuciones.

## 3. El bloqueador que no aparece

Durante un incidente, ASH muestra 300 muestras de sesiones esperando un bloqueo de fila, pero la sesión bloqueadora no aparece en ninguna muestra. Explica por qué es así según el diseño de ASH y qué fuentes alternativas usarías para identificar al bloqueador y lo que hacía.

## 4. Dimensiones y alternativas

a) La aplicación no rellena `MODULE` ni `ACTION`, y no se sabe qué funcionalidad genera la carga. Propón qué pedirías al equipo de desarrollo y qué ganarías en el análisis.
b) Una base no tiene licencia del Diagnostics Pack. Diseña, a nivel de esquema (qué vista muestrear, con qué frecuencia, qué columnas guardar, qué retención), un muestreo propio que cubra parte de lo que ofrece ASH.
c) Indica qué harías en PostgreSQL para obtener algo parecido, según el material.

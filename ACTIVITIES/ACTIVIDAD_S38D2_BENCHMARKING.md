# Actividad práctica — Semana 38, Día 2: Benchmarking

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S38D2_BENCHMARKING.md`).

## 1. La pregunta antes que la prueba

La dirección pregunta: "¿El nuevo tipo de servidor en la nube es mejor para nuestra base?". Reformula la pregunta en una hipótesis comprobable, define los criterios de decisión antes de medir y elige el tipo de prueba (micro, sistema, estándar, aplicación) justificando la elección.

## 2. Diseño del experimento A/B

Diseña un *benchmark* A/B para comparar dos configuraciones de `shared_buffers` en PostgreSQL: control del entorno (qué registrarías), variable única, calentamiento, duración, número de repeticiones, orden alternado y barrido de concurrencia. Explica qué análisis estadístico harías con los resultados y por qué presentarías percentiles y dispersión en lugar de una sola media.

## 3. Errores que invalidan

Para cada situación, explica por qué invalida o distorsiona el resultado y cómo la corregirías:

a) La prueba se ejecutó con `fsync = off` "para que fuera más rápida".
b) Se usó un tipo de máquina en la nube con créditos de ráfaga y pruebas de 5 minutos.
c) Se comparó PostgreSQL con la configuración por defecto frente a Oracle ajustado por un experto.
d) Se cambiaron a la vez la versión del motor y el tipo de disco.
e) Solo se hizo una ejecución por configuración.

## 4. Escalabilidad y publicación

a) Una curva de rendimiento crece hasta 32 clientes, se aplana y luego baja con 128. Explica qué modelo de escalabilidad del material describe mejor esa forma y qué indica la bajada.
b) El equipo quiere publicar en un blog una comparación de rendimiento entre Oracle y PostgreSQL y llamarla "resultados TPC-C". Explica las restricciones legales y de marca que aplican y qué harías.
c) Enumera qué debe incluir un informe honesto de resultados.

# Actividad práctica — Semana 60, Día 1: Prometheus

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S60D1_PROMETHEUS.md`).

## 1. Modelo de datos y tipos de métricas

Explica el modelo de datos de Prometheus (nombre, etiquetas, series) y clasifica cada métrica como counter, gauge, histogram o summary, indicando cómo la consultarías correctamente:

a) Transacciones confirmadas desde el arranque.
b) Número de conexiones activas.
c) Retraso de replicación en segundos.
d) Distribución de la duración de las consultas.
e) Bytes de WAL generados.

Explica por qué nunca graficarías un counter sin `rate` o `increase` y por qué el rango de `rate` debe cubrir varios intervalos de recolección.

## 2. Consultas PromQL del DBA

Describe (en palabras o en PromQL) cómo responderías a estas preguntas:

a) Transacciones por segundo por clúster en los últimos 5 minutos.
b) ¿Cuándo se llenará el volumen de datos al ritmo actual?
c) ¿Ha dejado de reportar un exporter?
d) Comparación del ritmo de WAL de hoy con el de hace una semana.
e) Porcentaje de conexiones usadas respecto a `max_connections` por instancia.

## 3. Cardinalidad y almacenamiento

Un equipo añade una etiqueta con el texto de la consulta y otra con el identificador de sesión a las métricas de la base. Explica por qué es un problema de cardinalidad, qué consecuencias tiene y qué etiquetas de contexto sí añadirías (clúster, rol, entorno, tier). Explica por qué la retención local por defecto no sirve para planificación de capacidad y qué alternativa propone el material.

## 4. Reglas y operación

a) Diseña dos reglas de registro útiles para paneles y alertas de PostgreSQL y explica su ventaja.
b) Explica cómo descubriría Prometheus los objetivos en servidores tradicionales y en Kubernetes (ServiceMonitor/PodMonitor).
c) Explica cómo monitorizarías al propio sistema de monitorización.
d) Enumera las medidas de seguridad de los endpoints y de los usuarios de monitorización.

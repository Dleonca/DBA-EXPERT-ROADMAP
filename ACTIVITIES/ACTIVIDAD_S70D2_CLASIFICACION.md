# Actividad práctica — Semana 70, Día 2: Clasificación

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S70D2_CLASIFICACION.md`).

## 1. Impacto, urgencia y severidad

Explica la diferencia entre impacto, urgencia, prioridad y severidad, y construye la matriz impacto × urgencia. Después, clasifica estos casos con la escala de severidad del material y justifica:

a) La base del ERP está caída en horario laboral.
b) Una réplica de informes tiene 2 horas de retraso.
c) Se detectan bloques corruptos en una tabla de facturación, sin errores visibles todavía.
d) Un volumen se llenará en 5 días al ritmo actual.
e) Un backup nocturno falló una vez.
f) Se sospecha que un tercero accedió a datos de clientes.

## 2. Los datos son especiales

Explica por qué cualquier sospecha de pérdida, corrupción o exposición de datos sube la severidad aunque el servicio funcione. Para el caso f) del punto 1, explica qué obligaciones de notificación pueden aplicar y por qué hay que detectarlo pronto.

## 3. Reclasificar y priorizar

a) Un incidente se declaró como Sev 3 ("lentitud en informes") y, tras 30 minutos, se descubre que afecta a la facturación de todos los clientes. Describe cómo se reclasifica y qué se registra.
b) Ocurren dos incidentes simultáneos: un Sev 2 de rendimiento y un Sev 2 de integridad de datos. Explica cómo priorizarías.
c) Explica por qué se clasifica por impacto y riesgo, no por causa, y qué hacer ante la duda.

## 4. Automatización y calidad

a) Diseña el etiquetado de alertas con severidad y categoría y su enrutamiento en Alertmanager.
b) Diseña un árbol de decisión de severidad para incidentes de base de datos.
c) Define métricas de calidad de la clasificación y SLA de respuesta por severidad alcanzables con las guardias reales.
d) Explica cómo usarías las categorías técnicas para la gestión de problemas y la capacidad.

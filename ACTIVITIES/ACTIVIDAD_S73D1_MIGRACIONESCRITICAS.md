# Actividad práctica — Semana 73, Día 1: Migraciones críticas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S73D1_MIGRACIONES_CRITICAS.md`).

## 1. Estrategia según la parada tolerable

Para cada migración, clasifícala según los tipos del material y elige la estrategia con la matriz de decisión (parada tolerable, vuelta atrás, volumen, tasa de cambio, coste), justificando:

a) ERP Oracle 12.2 de 6 TB a 19c, con 8 horas de parada aceptables en un fin de semana.
b) Plataforma de pagos PostgreSQL 13 de 2 TB a PostgreSQL 17 en la nube, con menos de 5 minutos de parada.
c) Aplicación de facturación de Oracle a PostgreSQL (heterogénea), con 2 horas de parada.
d) Traslado de 40 bases pequeñas a un nuevo CPD sin cambio de versión.

Explica por qué el tiempo de parada efectivo incluye validación, cambio de conexiones y reconexión.

## 2. Descubrimiento con datos

Diseña el descubrimiento previo de la migración b): dependencias reales a partir de las conexiones observadas, uso real de objetos, integraciones, requisitos no funcionales (rendimiento, disponibilidad, seguridad) y criterios de éxito medibles. Explica por qué no basta con la documentación existente y cómo lo harías en Oracle para la migración a).

## 3. Riesgos, ensayos y migraciones heterogéneas

a) Enumera al menos seis riesgos típicos de una migración crítica con su mitigación.
b) Diseña el programa de ensayos (*dress rehearsals*) y explica cuándo considerarías que los tiempos y el runbook son fiables.
c) Para la migración c), explica por qué el código, la semántica y la aplicación dominan el esfuerzo y cómo usarías una herramienta de evaluación como Ora2Pg.
d) Explica qué congelaciones aplicarías durante la migración.

## 4. Gobierno y cierre

a) Diseña la organización y los roles del programa de migración.
b) Define los criterios de ir/no ir antes del corte.
c) Explica por qué conviene separar cambios (por ejemplo, no cambiar versión, plataforma y esquema a la vez) y reducir el volumen antes de migrar.
d) Define indicadores de seguimiento y describe el cierre: hipercuidado, verificación de objetivos y retirada controlada del origen.
e) Indica qué herramientas de Oracle del material requieren licencia y cuáles son gratuitas.

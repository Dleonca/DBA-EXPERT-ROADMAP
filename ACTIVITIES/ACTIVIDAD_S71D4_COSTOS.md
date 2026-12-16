# Actividad práctica — Semana 71, Día 4: Costos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S71D4_COSTOS.md`).

## 1. Coste total de propiedad

Estructura una comparación de TCO a tres años entre: Oracle on-premise con RAC y Data Guard, Oracle en un servicio cloud, y una migración a PostgreSQL en un servicio gestionado. Indica qué categorías de coste incluirías (licencias y soporte, infraestructura, almacenamiento, red, backups, personal, migración, riesgo) y qué factores de coste de la nube para bases de datos no deben olvidarse.

## 2. Licencias de Oracle

Explica los riesgos de licencia de Oracle descritos en el material y cómo los controlarías:

a) Un DBA consulta vistas de AWR en una base sin Diagnostics Pack.
b) Una opción se activa accidentalmente en una base de producción.
c) Una base Oracle se ejecuta en una plataforma de virtualización compartida.
d) Se planifica mover bases a la nube.

Diseña cómo inventariarías el uso de opciones y packs y quién debe participar (SAM, compras).

## 3. Optimización con criterio

Para cada medida de optimización, indica su ahorro potencial y su riesgo, y en qué condiciones la aplicarías:

a) Reducir el tamaño de instancias con CPU media del 15 %.
b) Apagar automáticamente los entornos no productivos fuera del horario laboral.
c) Comprar instancias reservadas a tres años para toda la flota.
d) Eliminar la réplica de DR para ahorrar.
e) Revisar la retención y la clase de almacenamiento de los backups.

Explica por qué reducir redundancia es una decisión de negocio y por qué el dimensionamiento debe considerar picos y redundancia.

## 4. FinOps y gobierno

a) Describe las fases de FinOps y diseña una política de etiquetado para asignar costes por servicio, equipo y entorno (showback/chargeback).
b) Define un coste unitario para la plataforma de bases de datos y explica qué aporta frente al coste total.
c) Define indicadores de costes y alertas de presupuesto.
d) Explica cómo comunicarías los costes a la dirección y cómo los incorporarías a las decisiones de arquitectura.

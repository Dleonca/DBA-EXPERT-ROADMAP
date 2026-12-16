# Actividad práctica — Semana 68, Día 1: Replicación geográfica

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S68D1_REPLICACION_GEOGRAFICA.md`).

## 1. Topología

Una empresa tiene el primario en Bogotá, un CPD de respaldo en Medellín (240 km) y otra región en Madrid. Compara las topologías del material (estrella, cascada, Far Sync, archivado replicado) y diseña una para PostgreSQL y otra para Oracle que cumplan RPO 0 ante la pérdida del CPD principal y RPO de minutos ante la pérdida del país. Explica qué riesgo concentra la cascada y qué protege una réplica retrasada.

## 2. Dimensionar el enlace

El primario genera de media 8 MB/s de WAL, con picos de 60 MB/s durante las cargas nocturnas de 90 minutos. Describe cómo medirías el pico real, calcula el ancho de banda necesario con margen, y explica qué ocurre con el retraso y el RPO si el enlace se dimensiona por la media. Explica también cómo planificarías el sembrado inicial de una réplica de 10 TB.

## 3. Proteger el primario y recuperarse de cortes

a) Explica cómo una réplica remota caída puede afectar al primario (slots, retención de archivados) y qué límites configurarías.
b) Explica cómo se recupera la réplica tras un corte largo del enlace y por qué el archivo replicado actúa como respaldo del streaming.
c) Diseña la supervisión del RPO geográfico (transporte, aplicación, retención, archivado) con alertas.

## 4. Riesgos y cumplimiento

a) Explica por qué la replicación síncrona a larga distancia penaliza cada commit.
b) Explica el riesgo de un failover automático entre regiones sin árbitro.
c) Explica qué requisitos legales y de jurisdicción aplican a la replicación de datos personales entre países.
d) Indica qué funciones de Oracle del material requieren licencia.
e) Explica por qué las regiones deben mantener la misma configuración y capacidad.

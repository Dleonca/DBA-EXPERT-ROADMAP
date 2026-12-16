# Actividad práctica — Semana 66, Día 3: Data Warehouse

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S66D3_DATA_WAREHOUSE.md`).

## 1. Arquitectura

Compara los enfoques Inmon, Kimball, Data Vault y lakehouse, y elige uno (o una combinación) para una empresa con cinco sistemas de origen, necesidades de auditoría de la historia y un equipo de BI que necesita resultados rápidos. Describe las capas del DW (aterrizaje o cruda, preparación, integración, presentación) y explica por qué la zona cruda debe ser inmutable.

## 2. Extracción

Para cada mecanismo de extracción, indica ventajas, limitaciones e impacto en el origen:

a) Extracción completa nocturna.
b) Extracción incremental por marca de tiempo de actualización.
c) CDC basado en el log (replicación lógica o lectura del redo).

Diseña una extracción CDC desde un PostgreSQL de producción hacia la zona de aterrizaje sin perjudicarlo (publicación con filtro de columnas, slots vigilados, retención). Explica por qué la extracción por marca de tiempo no detecta borrados.

## 3. Carga y transformación

a) Diseña la carga diaria de una partición mediante intercambio o adjunción de particiones en PostgreSQL y en Oracle (con tabla externa).
b) Diseña una transformación incremental idempotente con `MERGE` y explica por qué las cargas no idempotentes generan duplicados al reintentar.
c) Explica el papel de un modelo ELT con pruebas de calidad (dbt) y de la orquestación (dependencias, reintentos, SLA, alertas).
d) Explica qué riesgo tienen `NOLOGGING`/`UNLOGGED` en las cargas y qué plan de backup exigen.

## 4. Operación y gobierno

a) Diseña los backups y el DR de un DW de 80 TB teniendo en cuenta la posibilidad de recargar desde la zona cruda.
b) Explica cómo debe diseñarse la conservación de la historia desde el principio.
c) Enumera errores frecuentes en proyectos de DW según el material.
d) Explica qué obligaciones de gobierno (metadatos, linaje, métricas, seguridad, privacidad) aplican al DW.

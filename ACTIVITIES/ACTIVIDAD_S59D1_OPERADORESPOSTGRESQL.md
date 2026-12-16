# Actividad práctica — Semana 59, Día 1: Operadores PostgreSQL

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S59D1_OPERADORES_POSTGRESQL.md`).

## 1. El patrón operador

Explica el patrón operador (CRD, controlador, reconciliación) y los niveles de capacidad de un operador. Enumera qué automatiza un operador de PostgreSQL y, para cada tarea, indica qué sigue siendo responsabilidad del DBA.

## 2. Elegir un operador

Tu organización va a llevar 30 bases PostgreSQL a Kubernetes. Define los criterios explícitos para elegir entre los operadores comparados en el material (madurez, modelo de HA, backups y PITR, actualizaciones, comunidad y soporte, licencia, imágenes y extensiones, observabilidad) y explica cómo ponderarías cada criterio para una plataforma con requisitos de DR entre regiones.

## 3. Entender el modelo antes de producción

Para el operador elegido, elabora la lista de preguntas que debes poder responder antes de producción: cómo detecta fallos, cómo promueve, de qué depende el failover (API, DCS), cómo hace backups, qué hace al cambiar cada campo del CR, qué ocurre al eliminar un CR y qué pasa al actualizar el propio operador. Explica por qué cada respuesta importa para los runbooks.

## 4. Adopción

a) Diseña una checklist de adopción en producción (al menos ocho puntos).
b) Explica cómo observarías lo que hace el operador (`status`, eventos, logs, métricas).
c) Explica por qué no ejecutarías bases de producción en Kubernetes sin operador o gestor de HA equivalente.
d) Explica qué opciones existen para Oracle según el material.

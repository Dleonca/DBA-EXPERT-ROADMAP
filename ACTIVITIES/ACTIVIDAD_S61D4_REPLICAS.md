# Actividad práctica — Semana 61, Día 4: Replicas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S61D4_REPLICAS.md`).

## 1. Elegir el mecanismo

Distingue standby de Multi-AZ, réplica de lectura de RDS, Aurora Replica, Aurora Global Database y replicación lógica. Elige el mecanismo para cada objetivo y justifica con RPO/RTO:

a) Alta disponibilidad dentro de la región.
b) Descargar informes del primario.
c) DR en otra región con RPO de segundos.
d) Actualización de versión mayor con un corte mínimo.
e) DR en otra región para una base RDS for PostgreSQL.

## 2. Lag y WAL retenido

Una réplica de lectura en otra región muestra un retraso creciente y el almacenamiento del primario disminuye rápidamente. Diagnostica la relación entre el lag, los slots y el WAL retenido, indica qué métricas supervisarías y qué harías. Explica también por qué una réplica recién creada puede tener lag y bajo rendimiento iniciales.

## 3. Promoción en un desastre regional

Redacta el procedimiento de promoción de la réplica de DR ante la pérdida de la región principal: decisión, promoción (y por qué es irreversible), cambio de endpoint, redirección de las aplicaciones (DNS propio, secretos, configuración), restablecimiento de Multi-AZ y backups en la nueva región. Indica qué datos se pierden con una réplica asíncrona. Compara con un switchover planificado de Aurora Global Database.

## 4. Conflictos, Blue/Green y Oracle

a) Explica los conflictos de consultas en réplicas y cómo los gestionarías según el uso de la réplica.
b) Explica cómo funciona un despliegue Blue/Green y cuándo lo usarías.
c) Diseña una actualización mayor con replicación lógica en RDS.
d) Explica qué implica en licencias usar réplicas de Oracle en RDS y qué costes de transferencia entre regiones considerarías.

# Actividad práctica — Semana 50, Día 1: PostgreSQL HA

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S50D1_POSTGRESQL_HA.md`).

## 1. ¿Qué protege cada mecanismo?

Para cada riesgo, indica qué mecanismo lo cubre (replicación física, gestor de HA, backups y PITR, copias fuera del sitio, réplica en otra región) y cuál **no** lo cubre aunque se crea lo contrario:

a) Caída del servidor primario.
b) Un `TRUNCATE` erróneo de una tabla de facturación.
c) Ransomware que cifra los servidores del CPD.
d) Corrupción de datos replicada a las réplicas.
e) Mantenimiento del SO del primario.

## 2. Arquitectura de referencia

Diseña una solución de alta disponibilidad para un PostgreSQL crítico en un CPD, capa por capa: nodos de base de datos, gestor de HA, DCS, enrutamiento, pooling, backups y supervisión. Para cada capa, explica cómo eliminas el punto único de fallo y cómo la dimensionas (por ejemplo, réplicas iguales al primario).

## 3. RTO y RPO por escenario

Construye una tabla con RTO y RPO esperados para: caída del primario, caída de una réplica, caída del DCS, error lógico y pérdida del CPD. Justifica cada valor con los componentes de tu diseño y explica qué no puedes evitar en modo asíncrono.

## 4. Mantenimiento, pruebas y errores de diseño

a) Describe una actualización de versión menor en rolling y explica por qué una versión mayor no puede hacerse en rolling con replicación física; enumera las opciones del material para la mayor.
b) Diseña una matriz de pruebas periódicas (al menos cinco escenarios) con el resultado esperado.
c) Revisa este diseño y señala sus errores: "dos nodos PostgreSQL con Patroni, etcd solo en el primario, un único HAProxy, backups en el mismo servidor, y la aplicación sin reintentos".

# Actividad práctica — Semana 45, Día 1: Logical replication

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S45D1_LOGICAL_REPLICATION.md`).

## 1. ¿Física o lógica?

Para cada necesidad, elige replicación física o lógica y justifica con las diferencias del material:

a) Alta disponibilidad de un clúster completo con failover rápido.
b) Enviar solo tres tablas de pedidos a un almacén de datos que tiene sus propias tablas e índices.
c) Actualizar de PostgreSQL 15 a 17 con un corte de pocos minutos.
d) Consolidar datos de cuatro bases regionales en una base central.
e) Una réplica de lectura idéntica al primario para informes.

## 2. Requisitos y preparación

Prepara un publicador para replicación lógica: qué valor de `wal_level` (y qué implica cambiarlo), qué otros parámetros revisarías, qué requisito deben cumplir las tablas para replicar `UPDATE` y `DELETE` y qué ocurre en el publicador si falta. Indica qué rol y permisos usarías y cómo protegerías la conexión.

## 3. Limitaciones

Una aplicación se va a migrar con replicación lógica. Enumera qué **no** se replica (DDL, secuencias, objetos grandes…) y cómo afecta cada limitación al plan de migración. Explica además qué ocurre con los triggers y las claves foráneas del suscriptor al aplicar los cambios, y qué sucede con la suscripción completa cuando un cambio falla.

## 4. Riesgos operativos y supervisión

a) El suscriptor está caído desde hace dos días. Explica el riesgo para el publicador (WAL y catálogo retenidos) y cómo lo limitarías.
b) Diseña la supervisión de un flujo de replicación lógica: qué vistas, qué alertas y qué documentación mantendrías.
c) Explica qué ocurre con la replicación lógica si el publicador hace failover a su standby físico en una versión anterior a la 17, y qué cambia desde la 17.

# Actividad práctica — Semana 46, Día 1: Patroni

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S46D1_PATRONI.md`).

## 1. El ciclo de alta disponibilidad

Explica qué es la clave de líder en el DCS, cómo la renueva el primario en cada ciclo y qué hace cada réplica cuando la clave caduca. Relaciona `ttl`, `loop_wait` y `retry_timeout` con la rapidez del failover y con el riesgo de failovers falsos, y propone valores coherentes justificándolos cualitativamente.

## 2. Operar a través de Patroni

Para cada acción de un DBA, indica si es correcta en un clúster gestionado por Patroni y, si no, qué debería hacer:

a) Reiniciar PostgreSQL con `systemctl restart postgresql`.
b) Cambiar `work_mem` con `ALTER SYSTEM` en el primario.
c) Promover manualmente una réplica con `pg_ctl promote`.
d) Poner el clúster en modo mantenimiento para actualizar el SO y olvidar reanudarlo.
e) Cambiar `shared_buffers` en todo el clúster con `patronictl edit-config`.

## 3. Diseño del nodo y del clúster

Diseña la configuración de un clúster de tres nodos para una base con RPO cero: modo síncrono, `maximum_lag_on_failover`, `use_pg_rewind` (y su requisito), watchdog, etiquetas de nodo (por ejemplo, un nodo que nunca debe ser primario) y protección de la API REST. Justifica cada decisión.

## 4. Lo que Patroni no hace

Un responsable de infraestructura afirma que "con Patroni ya tenemos backups, enrutamiento de la aplicación y monitoreo". Explica qué no hace Patroni según el material, qué componente cubre cada necesidad y qué supervisión específica del clúster mantendrías (estado, DCS, retraso, modo mantenimiento). Describe también cómo harías un switchover planificado con `patronictl`.

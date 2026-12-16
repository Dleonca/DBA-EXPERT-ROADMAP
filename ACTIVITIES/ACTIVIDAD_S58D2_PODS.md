# Actividad práctica — Semana 58, Día 2: Pods

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S58D2_PODS.md`).

## 1. Probes para una base de datos

Diseña las probes de un Pod de PostgreSQL: startup, liveness y readiness. Para cada una, indica qué comprobaría, con qué tiempos y por qué. Explica el riesgo de una liveness agresiva durante una recuperación tras caída larga y cómo ayuda la startup probe.

## 2. Memoria, CPU y QoS

Un Pod de PostgreSQL con `limits.memory` de 8Gi tiene `shared_buffers` de 6GB, `work_mem` alto y `/dev/shm` en un `emptyDir` en memoria. El Pod es terminado por OOM varias veces. Explica la relación entre los parámetros del motor y el límite del contenedor (incluido lo que cuenta en el límite), qué clase de QoS recomendarías y cómo la conseguirías. Explica también qué efecto tiene `limits.cpu` (throttling).

## 3. Parada y reinicios

a) Explica por qué `terminationGracePeriodSeconds` por defecto es corto para bases de datos y cómo diseñarías la parada (incluido `preStop`).
b) Un Pod está en `CrashLoopBackOff`. Describe el diagnóstico (`describe`, `logs --previous`, eventos, `kubectl debug`).
c) Explica por qué el arranque tarda mucho con un volumen grande y `fsGroup` sin `OnRootMismatch`.

## 4. Composición del Pod

a) Diseña un init container que clone una réplica si el volumen está vacío.
b) Diseña sidecars para métricas y backups y explica por qué su fallo no debe derribar la base.
c) Diseña el `securityContext` del Pod.
d) Explica qué particularidades tienen los Pods de Oracle Database (imágenes, credenciales del registro, tiempo de descarga).

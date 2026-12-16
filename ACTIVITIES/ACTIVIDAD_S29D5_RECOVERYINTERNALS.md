# Actividad práctica — Semana 29, Día 5: Recovery internals

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S29D5_RECOVERY_INTERNALS.md`).

## 1. Puntos de partida

Explica desde dónde empieza la reproducción del WAL en cada caso y qué archivo lo determina:

a) Recuperación tras una caída del servidor.
b) Restauración de una copia base tomada en caliente.
c) Arranque de una réplica.

Explica por qué eliminar `backup_label` durante una restauración provoca corrupción silenciosa, y qué garantiza la idempotencia de la reproducción (LSN de página e imágenes completas).

## 2. Diagnosticar mensajes

Para cada mensaje, explica la causa y la acción:

a) `could not locate required checkpoint record`
b) `requested timeline 3 is not a child of this server's history`
c) `recovery ended before configured recovery target was reached`
d) `invalid record length at ...` tras una caída
e) `requested WAL segment ... has already been removed` en una réplica

## 3. PITR paso a paso

A las 14:32 un desarrollador ejecutó un `DELETE` sin `WHERE` en producción. Describe el procedimiento de recuperación a un punto en el tiempo: elección del objetivo, uso de la pausa para comprobar antes de promover, promoción, nueva línea temporal y por qué harías una copia base inmediatamente después. Indica qué habrías hecho antes de un cambio arriesgado para facilitar esta recuperación.

## 4. Réplicas y antiguo primario

a) Una réplica acumula retraso de reproducción aunque recibe el WAL a tiempo. Enumera las causas del material (proceso único, precarga, `shared_buffers`) y las medidas.
b) Tras un *failover*, hay que reincorporar el antiguo primario como réplica. Explica qué herramienta usarías, qué requisitos de configuración debe haber cumplido desde el principio y por qué `pg_resetwal` no es una alternativa.
c) Compara líneas temporales y archivos `.history` con las encarnaciones y `RESETLOGS` de Oracle.

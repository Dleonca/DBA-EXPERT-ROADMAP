# Actividad práctica — Semana 44, Día 4: Sync y async

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S44D4_SYNC_Y_ASYNC.md`).

## 1. Niveles de `synchronous_commit`

Ordena los niveles de `synchronous_commit` (`off`, `local`, `remote_write`, `on`, `remote_apply`) según la garantía que ofrecen, indica qué espera el backend en cada uno y el RPO resultante ante la caída del primario. Explica por qué, sin `synchronous_standby_names`, los niveles remotos equivalen a `local`.

## 2. Elegir la configuración

Para cada requisito, propón `synchronous_standby_names` y el nivel de `synchronous_commit`, justificando:

a) Banco: RPO cero para transacciones de pagos, con dos standbys en el mismo CPD y uno en otro a 600 km.
b) Plataforma de contenidos: rendimiento máximo, tolerando perder algunos segundos.
c) Aplicación que necesita leer en la réplica justo después de escribir en el primario.
d) Sistema con tres standbys donde basta que dos de ellos confirmen.
e) Registro de telemetría no crítico dentro de una base con replicación síncrona.

## 3. Pérdida de standbys síncronos

El único standby síncrono se cae y todas las escrituras del primario quedan bloqueadas. Explica por qué ocurre, qué ve el DBA en las esperas, qué sucede si se cancela una espera síncrona (¿se deshace la transacción?) y cómo debió diseñarse la configuración para evitarlo. Indica quién debería decidir entre esperar o degradar.

## 4. Límites y medición

a) Explica qué no garantiza la replicación síncrona (errores lógicos, `remote_write` ante caída del SO del standby, standbys en cascada).
b) Diseña una medición del coste de latencia de la replicación síncrona antes de activarla.
c) En un failover con quórum, explica qué standby promoverías para mantener RPO cero.

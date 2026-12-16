# Actividad práctica — Semana 47, Día 5: Switchover

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S47D5_SWITCHOVER.md`).

## 1. Switchover o failover

Para cada situación, indica si corresponde un switchover o un failover y qué consecuencia tiene sobre los datos y sobre la antigua primaria:

a) Mantenimiento planificado del hardware de la primaria.
b) La primaria quedó destruida por un incendio.
c) Prueba trimestral del plan de recuperación.
d) Aplicar un parche con Standby-First Patch Apply.

## 2. Verificación previa

Redacta la lista de verificación antes de un switchover con SQL*Plus en 12c+: uso de `SWITCHOVER TO ... VERIFY`, comprobaciones de retraso y huecos, standby redo logs en ambos lados, `VALID_FOR`, `FAL_SERVER`, tempfiles, parámetros y wallets. Explica qué problema causaría en el nuevo rol cada elemento que falte.

## 3. Clientes y elementos externos

Tras un switchover, la base funciona, pero: la aplicación sigue intentando conectar al servidor antiguo, un trabajo nocturno intenta ejecutarse en la nueva standby, los backups no se ejecutan en la nueva primaria y el monitoreo muestra alarmas. Diseña cómo evitar cada problema (servicios basados en rol, descriptores con varias direcciones, FAN, Application Continuity, trabajos que solo se ejecutan en la primaria, revisión de backups y monitorización).

## 4. Tiempos y práctica

a) Enumera los factores que determinan la duración de un switchover y cómo la medirías en una prueba.
b) Explica qué ocurre si tras un failover no estaba activado Flashback Database en la antigua primaria.
c) Explica por qué es recomendable operar periódicamente desde el sitio secundario.
d) Indica qué cambia al gestionar estos procesos con el Broker frente a SQL*Plus.

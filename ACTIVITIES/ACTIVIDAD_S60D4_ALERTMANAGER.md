# Actividad práctica — Semana 60, Día 4: Alertmanager

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S60D4_ALERTMANAGER.md`).

## 1. Diseñar alertas

Diseña reglas de alerta para PostgreSQL con su severidad, duración (`for`), etiquetas y runbook asociado:

a) Instancia caída.
b) Retraso de replicación alto en una réplica candidata a failover.
c) Archivado de WAL fallando.
d) Volumen que se llenará en menos de 24 horas.
e) Edad de XID cercana al umbral de congelamiento.
f) Backup sin completarse en las últimas 26 horas.

Explica por qué se alerta por síntomas y por riesgo para los datos, y qué alertas no deberían despertar a la guardia.

## 2. Enrutamiento, agrupación e inhibición

Diseña el árbol de enrutamiento de Alertmanager para una plataforma con entornos de producción, preproducción y desarrollo, y equipos DBA y de plataforma. Explica cómo agruparías las alertas de un clúster, qué inhibición configurarías (por ejemplo, cuando cae un nodo completo) y cómo se deduplican las alertas de Prometheus en HA.

## 3. Fatiga y silencios

La guardia recibe 300 alertas por semana y ha empezado a ignorarlas. Diagnostica las causas posibles según el material y propone un plan para reducir la fatiga. Explica cómo crearías un silencio durante una actualización *rolling* (alcance estrecho y caducidad) y el riesgo de los silencios amplios.

## 4. Fiabilidad de la cadena

a) Explica qué es el Watchdog (dead man's switch) y cómo lo configurarías.
b) Explica cómo probarías una regla con una prueba unitaria en CI.
c) Explica cómo gestionarías reglas y configuración como código y los secretos de las integraciones.
d) Explica por qué las alertas por ausencia requieren `absent()` o comparaciones explícitas.

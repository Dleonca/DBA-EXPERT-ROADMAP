# Actividad práctica — Semana 61, Día 5: Monitoring

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S61D5_MONITORING.md`).

## 1. Fuentes de monitorización

Explica qué aporta cada fuente y su granularidad: métricas de CloudWatch, Enhanced Monitoring, Performance Insights / Database Insights, logs del motor en CloudWatch Logs, eventos con EventBridge y métricas internas obtenidas por SQL. Para cada pregunta, indica qué fuente usarías:

a) ¿Qué consultas generan la carga del pico de las 11:00?
b) ¿Qué proceso del SO consume memoria?
c) ¿Se produjo un failover anoche?
d) ¿Cuánto almacenamiento libre queda?
e) ¿Hay errores de autenticación?

## 2. Alarmas mínimas

Diseña el conjunto mínimo de alarmas de una instancia RDS PostgreSQL de producción: almacenamiento libre, WAL retenido por slots, riesgo de wraparound, CPU y créditos, memoria, conexiones, lag de réplicas, latencia de E/S, eventos críticos y backups. Para cada una, indica la métrica o fuente, el umbral orientativo y el tratamiento de datos ausentes, y explica por qué este último determina si una métrica que deja de llegar alerta o no.

## 3. Interpretar métricas

a) `FreeableMemory` de una instancia Aurora es baja de forma permanente. Explica si es un problema.
b) Las métricas de E/S de una instancia RDS se aplanan en un valor constante en picos. Explica qué límites revisarías (almacenamiento y clase de instancia).
c) Explica qué es la carga de la base de datos (DB Load / AAS) y cómo la compararías con el número de vCPU.
d) Describe cómo diagnosticarías un pico de carga con Performance Insights.

## 4. Integración y costes

a) Diseña la integración de la monitorización de RDS en la plataforma común (Prometheus con YACE, Grafana, Alertmanager) para enrutar a las mismas guardias.
b) Diseña una regla de EventBridge para eventos críticos y una consulta de CloudWatch Logs Insights para errores.
c) Explica qué costes tiene la monitorización (exportación de logs, llamadas a la API) y qué riesgos de datos sensibles tienen los logs detallados.
d) Explica qué particularidades tiene monitorizar Oracle en RDS.

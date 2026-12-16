# Actividad práctica — Semana 62, Día 1: Azure Database

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S62D1_AZURE_DATABASE.md`).

## 1. Decisiones en la creación

Diseña un Azure Database for PostgreSQL Flexible Server de producción y justifica cada decisión: modelo de red (acceso privado con integración en VNet o Private Endpoint), HA con redundancia de zona, redundancia de backups (local o georredundante) y retención, cifrado con clave del cliente (CMK), TLS, autenticación con Microsoft Entra ID, parámetros, extensiones permitidas y PgBouncer integrado. Señala qué decisiones solo pueden tomarse al crear el servidor.

## 2. Alta disponibilidad y DR

Explica cómo funciona la HA de Flexible Server (standby, redundancia de zona frente a misma zona) y qué ocurre en un failover. Diseña después la estrategia de DR con geo-réplica: RPO esperado, procedimiento de promoción y qué cambia para la aplicación. Explica por qué el standby de HA no sirve para descargar lecturas.

## 3. Comparar con AWS

Compara Azure Database for PostgreSQL Flexible Server con RDS/Aurora en: alta disponibilidad, réplicas, retención de backups, autenticación con identidades de la nube, pooler integrado y monitorización. Indica qué limitaciones del material debe conocer un equipo antes de migrar (extensiones, almacenamiento, servicio retirado).

## 4. Operación

a) Diseña la monitorización con Azure Monitor, diagnósticos en Log Analytics, Query Store y una alerta, y su integración con la plataforma común.
b) Explica cómo planificarías las actualizaciones menores y mayores.
c) Explica qué opciones hay para Oracle en Azure según el material y cuándo evaluarías Oracle Database@Azure.
d) Explica por qué gestionarías parámetros y extensiones como código.

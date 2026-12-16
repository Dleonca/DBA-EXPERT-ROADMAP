# Actividad práctica — Semana 48, Día 1: Oracle Data Guard avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S48D1_ORACLE_DATA_GUARD_AVANZADO.md`).

## 1. Nivel MAA por sistema

Asigna un nivel de arquitectura MAA (Bronze, Silver, Gold, Platinum) a cada sistema y justifica con su RPO/RTO y su coste:

a) Intranet de recursos humanos: RPO 24 h, RTO 1 día.
b) Sistema de facturación: RPO 5 min, RTO 2 h.
c) Plataforma de pagos: RPO 0, RTO de minutos, incluso ante la pérdida de un CPD.
d) Base de reporting regulatorio con cargas nocturnas.

## 2. Diseñar una topología

Diseña la arquitectura de referencia Gold para la plataforma c) del punto 1 con un CPD principal, un CPD secundario a 15 km y un sitio remoto a 1.000 km: standbys, Far Sync (y dónde ubicarlo para que proteja de verdad), modos de transporte, rutas de redo y uso de Active Data Guard. Explica qué protege cada componente y qué licencias implica.

## 3. Mantenimiento sin parada

a) Explica cómo aplicarías un parche trimestral con Standby-First Patch Apply y switchovers.
b) Describe las etapas de una actualización de versión con `DBMS_ROLLING` y qué limitaciones heredadas de SQL Apply revisarías antes.
c) Describe cómo usarías una snapshot standby para validar un cambio de aplicación antes de producción.

## 4. Capacidades avanzadas con criterio

Evalúa cada propuesta y decide:

a) Usar DML Redirection en la standby para que una aplicación de informes actualice una tabla de control en cada consulta.
b) Abrir la standby en solo lectura con aplicación activa en una empresa sin licencia de Active Data Guard.
c) Activar la detección de escrituras perdidas según MAA.
d) Coordinar Flashback en primaria y standby tras un error lógico.
e) Indica qué pasos adicionales requieren las PDB enchufadas y qué necesita una standby en RAC.

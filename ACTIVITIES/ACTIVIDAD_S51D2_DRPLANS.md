# Actividad práctica — Semana 51, Día 2: DR plans

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S51D2_DR_PLANS.md`).

## 1. Contenido del plan

Enumera las secciones que debe tener un plan de recuperación ante desastres según el material y explica para qué sirve cada una. Después, diseña el inventario de bases de datos que mantendrías como parte del plan: qué datos de cada base (arquitectura, backups, identificadores, secretos, dependencias) y dónde lo guardarías para que esté disponible aunque los sistemas estén caídos.

## 2. Orden de recuperación y dependencias

Una empresa tiene estas bases: identidad (directorio de usuarios), ERP, facturación (depende del ERP), portal de clientes (depende de facturación) y almacén de datos. Define el orden de recuperación y justifícalo. Enumera las dependencias no inventariadas típicas que hacen fracasar un DR (DNS, identidad, secretos, licencias en el sitio de DR, claves de cifrado).

## 3. Criterios de activación y fases

Redacta los criterios de activación del DR para el ERP (quién decide, con qué información y en qué plazo) y explica por qué, sin criterios claros, la decisión suele dominar el RTO. Describe las fases del plan y las decisiones críticas sobre las bases de datos, incluidos el cercado del sitio original y la estimación del RPO antes de promover.

## 4. Ransomware y mantenimiento del plan

a) Explica qué particularidades tiene un escenario de ransomware respecto a un desastre físico para las bases de datos (sitio DR y backups posiblemente comprometidos, punto de recuperación anterior a la infección, entorno limpio).
b) Diseña la estructura de un runbook de activación del DR de PostgreSQL o de Oracle con el Broker (pasos, resultados esperados, puntos de decisión).
c) Explica cómo mantendrías el plan vivo (versionado, revisión tras cambios, pruebas e incidentes) y qué indicadores del programa de DR seguirías.

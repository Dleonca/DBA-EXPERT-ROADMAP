# Actividad práctica — Semana 52, Día 2: Pruebas de restauración

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S52D2_PRUEBAS_DE_RESTAURACION.md`).

## 1. Programa de pruebas

Diseña un programa de pruebas de restauración para tres tiers de sistemas, cubriendo los tipos de restauración del material (completa, PITR, selectiva, desde copia externa, de objetos). Para cada tier, indica la frecuencia, qué backups o puntos de PITR rotarías y qué profundidad de verificación exigirías.

## 2. Profundidad de la verificación

Una prueba se da por buena porque "el servidor arrancó". Explica los niveles de verificación del material (básico, estructural, lógico, funcional) y qué referencias usarías para la verificación lógica. Enumera los fallos que solo una restauración real revela.

## 3. Bases muy grandes

Una base Oracle de 40 TB no puede restaurarse completa cada mes por coste y tiempo. Propón estrategias del material para probarla de forma representativa, explica qué no demuestran las restauraciones parciales y cómo documentarías el factor de capacidad si el entorno de prueba tiene menos recursos que producción.

## 4. Resultados, aislamiento y datos

a) Diseña el registro estructurado de resultados de cada prueba (campos mínimos) y un panel de seguimiento.
b) Una prueba falla porque falta un archived log. Explica por qué debe tratarse como un incidente.
c) Explica cómo aislarías el entorno (archivado, integraciones) y cómo protegerías y destruirías los datos reales restaurados.
d) Compara una prueba de restauración selectiva en PostgreSQL con pgBackRest con una recuperación de tabla en Oracle como prueba trimestral.

# Actividad práctica — Semana 54, Día 4: Reportes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S54D4_REPORTES.md`).

## 1. Reporte por audiencia

Diseña tres reportes distintos a partir de los mismos datos de 150 bases PostgreSQL y Oracle: uno operativo diario para el equipo DBA, uno mensual de capacidad para la dirección de infraestructura y uno de cumplimiento de backups para auditoría. Para cada uno, indica contenido, formato, frecuencia, canal de distribución y qué debe aparecer primero.

## 2. Del dato al reporte

Diseña la cadena de recolección, almacenamiento en un repositorio DBA, análisis, presentación y distribución. Explica cómo harías robusta la recolección (instancias que no responden, tiempos máximos) y por qué las instancias sin datos deben ser visibles en el reporte en lugar de desaparecer.

## 3. Tendencias y umbrales

a) Explica cómo calcularías la proyección de llenado de un tablespace o volumen a partir del historial y qué limitaciones tiene una proyección lineal ante cargas o purgas puntuales.
b) Diseña un esquema de semáforos con umbrales configurables fuera del código y documentados.
c) Explica qué cuidado tendrías con las unidades de tamaño en Oracle (bloques) y con las zonas horarias en todo el proceso.

## 4. Seguridad, licencias y técnica

a) Enumera medidas de seguridad y privacidad para los reportes (difusión, permisos, retención, ausencia de datos de negocio).
b) Explica por qué el correo no es adecuado para información sensible y qué límites tiene.
c) Indica qué restricciones de licencia de Oracle afectan a las fuentes de datos de los reportes.
d) Explica las precauciones técnicas con matplotlib en servidores y con fechas en Excel.

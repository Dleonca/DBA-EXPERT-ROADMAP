# Actividad práctica — Semana 64, Día 4: Migraciones Oracle

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S64D4_MIGRACIONES_ORACLE.md`).

## 1. Elegir el método

Para cada migración, elige el método (AutoUpgrade, Data Guard, XTTS con incrementales, Full Transportable Export/Import, Data Pump, GoldenGate) y justifica con versión, *endianness*, tamaño, parada, destino y licencias:

a) Base 12.2 non-CDB de 2 TB a 19c en el mismo servidor.
b) Base 19c de 8 TB a servidores nuevos Linux x86-64, con parada de minutos.
c) Base 19c de 10 TB desde AIX (big endian) a Linux x86-64.
d) Base de 300 GB a Autonomous Database.
e) Migración con reorganización de esquemas y parada casi nula.

## 2. Evaluación previa

Describe qué evaluarías con cada herramienta del material: AutoUpgrade en modo `analyze`, CPAT, DMU, `V$TRANSPORTABLE_PLATFORM` y el uso de funciones y opciones. Explica qué riesgos detecta cada una (incluidos el juego de caracteres y la zona horaria).

## 3. Actualización con AutoUpgrade

Redacta el plan de una actualización 12.2 non-CDB a 19c como PDB con AutoUpgrade: restore point garantizado, conversión a PDB, qué ocurre durante la actualización in situ y la vuelta atrás. Explica por qué retrasarías la subida de `COMPATIBLE` y qué implica subirlo.

## 4. Rendimiento y riesgos

a) Explica cómo protegerías el rendimiento tras migrar (estadísticas, captura y traslado de planes con SQL Plan Management, pruebas).
b) Explica qué limita la arquitectura non-CDB desde 21c.
c) Explica qué métodos admiten los servicios gestionados en la nube.
d) Enumera los riesgos frecuentes de las migraciones Oracle y qué licencias pueden requerir las herramientas.

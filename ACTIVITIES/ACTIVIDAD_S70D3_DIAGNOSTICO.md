# Actividad práctica — Semana 70, Día 3: Diagnóstico

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S70D3_DIAGNOSTICO.md`).

## 1. Razonar por hipótesis

"La aplicación va lenta desde las 10:30." Formula al menos cuatro hipótesis falsables (en distintas capas) y, para cada una, la prueba discriminante que la confirmaría o descartaría. Explica por qué la primera pregunta debe ser "¿qué ha cambiado?" y qué fuentes consultarías para responderla.

## 2. Barrido rápido

Describe un barrido rápido de dos minutos en PostgreSQL y su equivalente en Oracle: qué vistas o herramientas consultarías (sesiones activas y esperas, bloqueos, consultas costosas, sistema operativo) y qué buscarías en cada una. Explica cómo encontrarías el bloqueador raíz de una cadena de bloqueos en PostgreSQL y cómo interpretarías el tiempo de base de datos para saber si el problema está dentro o fuera del motor.

## 3. Patrones frecuentes

Para cada patrón, indica la causa probable y una mitigación segura:

a) PostgreSQL: muchas sesiones `idle in transaction` y crecimiento de la hinchazón.
b) PostgreSQL: `pg_wal` llenándose por un slot inactivo.
c) Oracle: esperas `enq: TX - row lock contention` concentradas.
d) Oracle: `log file sync` disparado.
e) CPU al 100 % por un cambio de plan de una consulta frecuente.

## 4. Diagnosticar sin empeorar

a) Explica por qué `EXPLAIN ANALYZE` puede ser peligroso durante un incidente y qué alternativa usarías.
b) Explica qué errores cognitivos pueden aparecer durante el diagnóstico y cómo evitarlos.
c) Enumera la preparación previa que facilita el diagnóstico (líneas base, historial, consultas probadas, accesos) e indica qué herramientas de Oracle requieren licencia.
d) Explica cómo comunicarías los hallazgos al coordinador con su nivel de confianza.

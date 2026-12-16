# Actividad práctica — Semana 73, Día 2: Cero o mínima interrupción

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S73D2_CERO_O_MINIMA_INTERRUPCION.md`).

## 1. El patrón general

Explica el patrón de mínima interrupción (carga inicial consistente, captura de cambios, convivencia, corte breve) y qué determina la duración real de la interrupción. Elige el mecanismo de sincronización para cada caso y justifica:

a) PostgreSQL 13 a 17 autogestionado.
b) Oracle a PostgreSQL en la nube.
c) Actualización de versión mayor en RDS.
d) Oracle 19c a Oracle 19c en una plataforma nueva con la misma *endianness*.

## 2. Arquitectura con replicación lógica

Diseña la arquitectura de referencia para el caso a): carga inicial consistente, convivencia vigilando el retraso en picos, la retención de WAL en el origen, los errores y las divergencias, tratamiento de las tablas sin clave primaria, y scripts de secuencias y objetos no replicados. Explica qué limitaciones de la sincronización lógica nativa debes resolver.

## 3. Capa de indirección y corte

a) Compara las capas de indirección para el cambio de conexiones (DNS, balanceador, PgBouncer, cadena de conexión, servicio Oracle) y explica por qué el DNS no garantiza un cambio inmediato.
b) Describe un corte con PgBouncer sin errores para los clientes.
c) Explica cómo garantizarías una sola fuente de escritura en cada momento y cómo bloquearías el origen en el corte.
d) Describe un despliegue Blue/Green gestionado y en qué casos lo usarías.

## 4. Aplicación, riesgos y coste

a) Enumera qué debe preparar la aplicación (reintentos, pools, idempotencia, Application Continuity).
b) Explica por qué las escrituras duales no son atómicas entre sistemas y qué es el patrón *strangler*.
c) Explica cómo medirías la interrupción real en un ensayo y optimizarías cada paso.
d) Enumera los riesgos específicos y el coste de buscar la mínima interrupción, e indica qué herramientas requieren licencia.

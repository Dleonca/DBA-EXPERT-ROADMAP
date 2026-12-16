# Actividad práctica — Semana 24, Día 1: PostgreSQL mantenimiento

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S24D1_MANTENIMIENTO_POSTGRESQL.md`).

## 1. "Autovacuum ya se encarga"

El responsable de una plataforma afirma que su PostgreSQL "no necesita mantenimiento porque autovacuum está activo". Enumera al menos seis tareas que, según el material, autovacuum **no** cubre, y para cada una indica qué consecuencia tendría ignorarla.

## 2. Comprobación de salud

Diseña la comprobación de salud semanal de un servidor de producción. Presenta una tabla con al menos ocho indicadores, la fuente que consultarías y el umbral orientativo. Después, clasifica estos hallazgos de una comprobación real en **actuar hoy**, **planificar** o **vigilar**, justificando:

a) `age(datfrozenxid)` de la base `pedidos` en 1.100 millones.
b) Un *slot* de replicación inactivo desde hace 9 días.
c) Una secuencia de tipo `integer` al 62 % de su máximo.
d) Una extensión con una versión por defecto más reciente que la instalada.
e) Una transacción preparada de hace 3 semanas.

## 3. Actualización del sistema operativo

El equipo de sistemas planea actualizar el SO de los servidores de base de datos el próximo fin de semana, lo que incluye una nueva versión de `glibc`. Explica qué riesgo específico implica para PostgreSQL, cómo lo detectarías (15+) y qué plan de intervención propondrías. Indica por qué este riesgo no existe de la misma forma en Oracle.

## 4. Preparar una intervención

Hay que añadir un índice y una restricción a una tabla de 400 GB muy concurrida. Redacta la lista de preparación de la intervención (estimación de tiempo, espacio y WAL, bloqueos, comprobaciones previas, opciones en línea, verificación y registro), y explica por qué `lock_timeout` es imprescindible aunque la operación en sí sea "rápida".

# Actividad práctica — Semana 30, Día 1: Vacuum interno

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S30D1_VACUUM_INTERNO.md`).

## 1. Las fases de `VACUUM`

Ordena las fases de un `VACUUM` y explica qué hace cada una: cálculo de límites, primera pasada del *heap*, limpieza de índices, segunda pasada del *heap*, limpieza final de índices, truncado y limpieza final. Para cada fase, indica qué columna de `pg_stat_progress_vacuum` consultarías para seguir su avance.

## 2. Leer el progreso

Interpreta cada observación de `pg_stat_progress_vacuum` sobre una tabla de 1 TB y di qué harías:

a) Fase `vacuuming indexes` con `index_vacuum_count = 4` en la versión 15.
b) Fase `scanning heap` avanzando muy despacio y `delay_time` alto (18).
c) Fase `truncating heap` que no termina y la réplica de lectura cancela consultas.
d) La tabla tiene 14 índices, de los que 6 nunca se usan.

## 3. Lo que `VACUUM` no puede hacer

Explica por qué, en cada caso, `VACUUM` no consigue su efecto:

a) No elimina tuplas muertas aunque se ejecute a mano varias veces.
b) Algunas páginas no se podan porque hay un cursor abierto desde hace horas.
c) Las páginas borradas de un índice B-tree no se reciclan todavía.
d) La tabla no se trunca al final aunque las últimas páginas estén vacías.

## 4. `VACUUM FULL` por dentro

Un compañero propone `VACUUM FULL` sobre una tabla de 400 GB en horario laboral para recuperar espacio. Explica qué hace internamente, qué bloqueo toma, cuánto espacio adicional necesita, qué efecto tiene en el WAL y por qué preferirías alternativas en línea. Compara brevemente con la reescritura de segmentos en Oracle.

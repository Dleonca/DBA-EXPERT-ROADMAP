# Actividad práctica — Semana 43, Día 5: Block media recovery

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S43D5_BLOCK_MEDIA_RECOVERY.md`).

## 1. Detectar e inventariar

Una sesión recibe `ORA-01578` al leer la tabla `PAGOS`. Describe cómo inventariarías todos los bloques corruptos (no solo el del error), qué vista consultarías, cómo identificarías el segmento al que pertenece cada bloque y qué tipos de corrupción distingue el material (física y lógica).

## 2. Elegir la acción por objeto

Para cada bloque corrupto, decide la acción y justifica:

a) Bloque de un índice B*-tree.
b) Bloque de una tabla con datos de negocio.
c) Bloque de un segmento LOB.
d) Bloque en espacio libre del tablespace.
e) Bloque de una tabla cargada con `NOLOGGING` sin backup posterior.
f) Bloque cuyo contenido también está corrupto en los backups recientes.

## 3. Procedimiento de BMR

Describe el procedimiento de *block media recovery* con RMAN: requisitos (edición, modo de archivado, redo), fuentes posibles de bloques sanos y su orden de preferencia (flashback logs, standby, backups), por qué los incrementales de nivel 1 no sirven como fuente y cómo verificarías el resultado. Compara BMR con restaurar el datafile completo.

## 4. Prevención y causa raíz

a) Diseña la configuración preventiva: parámetros de protección (y su coste de CPU), validaciones periódicas, `FORCE LOGGING` y supervisión.
b) Explica qué aporta Active Data Guard con la reparación automática de bloques y qué implica en licencia.
c) La corrupción reaparece cada pocas semanas en el mismo volumen. Indica qué harías.
d) Explica en qué caso y con qué acuerdo recurrirías a `DBMS_REPAIR` para saltar bloques irrecuperables.

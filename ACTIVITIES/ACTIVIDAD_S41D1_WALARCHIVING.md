# Actividad práctica — Semana 41, Día 1: WAL archiving

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S41D1_WAL_ARCHIVING.md`).

## 1. Nomenclatura y ciclo de vida

Interpreta el nombre de segmento `000000030000004A000000C7`: qué representan sus tres partes y qué indica el primer bloque sobre la historia del clúster. Después, describe el ciclo de vida de un segmento desde que se llena hasta que se recicla, indicando qué papel tienen los archivos `.ready` y `.done`, y qué otros archivos (además de los segmentos) deben archivarse.

## 2. Evaluar configuraciones

Clasifica cada configuración como **correcta**, **peligrosa** o **inútil**, y justifica según los requisitos de un archivado correcto:

a) `archive_command = 'true'` "mientras se configura el backup".
b) `archive_command` con un `cp` a un directorio local del mismo servidor.
c) Un script que ignora los errores de copia y siempre devuelve 0.
d) Dos clústeres archivando en el mismo directorio sin separación.
e) Archivado delegado en una herramienta de backup con envío asíncrono y compresión.
f) `wal_level = minimal` con `archive_mode = on`.

## 3. Fallo sostenido

El monitoreo muestra que `pg_stat_archiver.failed_count` crece desde hace 6 horas y que el volumen de `pg_wal` está al 85 %. Un operador propone borrar los segmentos más antiguos de `pg_wal`. Explica las consecuencias del fallo sostenido, por qué la propuesta es inaceptable, qué harías paso a paso y qué métricas habrías vigilado para detectarlo antes.

## 4. RPO, retención y streaming

a) Una base con poca actividad tarda horas en llenar un segmento. Explica cómo afecta al RPO y compara dos formas de acotarlo: `archive_timeout` y `pg_receivewal` (con sus costes y riesgos, incluido el de los slots inactivos).
b) Explica cómo coordinarías la retención del archivo de WAL con la de los backups base.
c) Explica qué cambia si se quiere archivar desde una standby.
d) ¿Qué parámetro requiere reinicio y cuáles se cambian con recarga? ¿Qué implica para un servidor nuevo?

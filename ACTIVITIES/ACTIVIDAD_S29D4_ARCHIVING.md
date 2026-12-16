# Actividad práctica — Semana 29, Día 4: Archiving

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S29D4_ARCHIVING.md`).

## 1. El contrato del archivado

Revisa estas propuestas de `archive_command` (descritas en palabras) y evalúa cada una frente al contrato del material (durabilidad, no sobrescribir, idempotencia, errores honestos):

a) Copiar el segmento con `cp` a un NFS.
b) Un *script* que copia el archivo y siempre termina con código 0 para "no bloquear la base".
c) Dos servidores de clústeres distintos que archivan en la misma carpeta sin distinguir el origen.
d) Una herramienta de copias probada en modo asíncrono con compresión.

Indica en qué caso usarías `archive_library` (por ejemplo, `basic_archive`) en lugar de un comando.

## 2. Un fallo de principio a fin

El archivado empieza a fallar a las 02:00 por un problema en el destino. Describe lo que ocurre a partir de ese momento (archivos `.ready`, reintentos, reciclado de `pg_wal`, crecimiento del volumen) hasta el peor desenlace, qué señales verías en `pg_stat_archiver` y qué alertas habrían evitado la parada. Explica por qué nunca deben borrarse segmentos de `pg_wal` a mano durante el incidente.

## 3. Capacidad y retención

En la punta se generan 300 MB de WAL por segundo y el archivador procesa 180 MB/s. Diagnostica el problema y propone medidas. Después, explica qué relación debe existir entre la retención del archivo y la de las copias base, qué archivos especiales deben conservarse (historia, parciales) y qué riesgo tiene un `archive_timeout` muy bajo.

## 4. Verificar y comparar

a) Diseña la verificación periódica del archivo: continuidad, integridad, retraso y restauración real.
b) Compara con Oracle qué ocurre cuando el archivado falla en cada motor y por qué el comportamiento de Oracle "detiene antes" la base.

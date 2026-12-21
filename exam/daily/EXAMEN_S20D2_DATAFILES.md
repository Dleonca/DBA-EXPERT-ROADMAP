# Examen diario — Semana 20, Día 2: Datafiles

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 20, Día 2: *Datafiles*), `FUNDAMENTALS/S20D2_DATAFILES.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de administración y diagnóstico):**
  - Estructura de un archivo de datos (cabecera, mapas de bits, bloques, DBA).
  - Identificación (número absoluto y relativo) y límites (`DB_FILES`, bloques por archivo).
  - Crecimiento y reducción (`ADD DATAFILE`, `AUTOEXTEND`, `RESIZE`, `ORA-03297`, `DROP DATAFILE`).
  - Ubicación (sistema de archivos, ASM, OMF, dNFS); movimiento y renombrado (`MOVE DATAFILE` en línea, `RENAME FILE`, RMAN).
  - Estados (`ONLINE`, `OFFLINE`, `RECOVER`) y operaciones; archivos temporales.
  - Coherencia con el archivo de control (SCN de *checkpoint*, *fuzzy*, *stop SCN*, `BEGIN BACKUP`).
  - Protección contra la corrupción (`DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING`, `DB_LOST_WRITE_PROTECT`, `VALIDATE`, `dbv`, recuperación de bloques).
  - Estadísticas de E/S por archivo; escritura de los bloques; pérdida de un archivo.
  - Buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Control files → Semana 20, Día 3; redo → Día 4; undo → Día 5.
  - Mantenimiento de segmentos y espacio → Semana 25; ASM y estructuras internas de bloques → Semana 34.
  - RMAN, restauración y recuperación de bloques en práctica → Semanas 42 y 43.
  - Active Data Guard y reparación automática de bloques → Semanas 47 y 48.

---

## Sección teórica

1. Describe la estructura de un archivo de datos. ¿Qué contiene la cabecera y qué es la DBA?

2. Distingue el número absoluto y el relativo de un archivo. ¿Cuándo no coinciden?

3. Explica los límites de bloques por archivo *smallfile* y *bigfile*, y `DB_FILES`. ¿Qué implica que `DB_FILES` sea estático?

4. ¿Cómo se configura el crecimiento automático y por qué conviene definir `NEXT` y `MAXSIZE`? ¿Hasta dónde puede reducirse un archivo?

5. Compara el movimiento en línea con `MOVE DATAFILE` y el renombrado con `RENAME FILE`. ¿Qué cambia exactamente `RENAME FILE`?

6. Explica los estados `ONLINE`, `OFFLINE` y `RECOVER`. ¿Qué hace DBWn si no puede escribir en un archivo de datos?

7. Compara archivos de datos y archivos temporales en *redo*, copias, registro en el archivo de control y reserva de espacio.

8. Explica el SCN de *checkpoint*, el estado *fuzzy* y el *stop SCN*. ¿Por qué un archivo de datos de una base abierta nunca es coherente por sí solo?

9. Compara `DB_BLOCK_CHECKSUM`, `DB_BLOCK_CHECKING` y `DB_LOST_WRITE_PROTECT`. ¿Qué tipo de corrupción detecta cada uno?

---

## Sección práctica

**Ejercicio 1. Operaciones.** Describe la sentencia o el procedimiento para:

a) Añadir un archivo de 30 GB con crecimiento controlado a un tablespace *smallfile*.
b) Ampliar un tablespace *bigfile*.
c) Reducir un archivo que tiene 80 GB asignados y solo 20 GB usados, pero falla con `ORA-03297`.
d) Mover un archivo de datos a otro sistema de archivos sin interrupción.
e) Mover archivos del sistema de archivos a ASM.
f) Eliminar un archivo vacío de un tablespace.

**Ejercicio 2. Diagnóstico.** Indica la causa y la acción:

a) No se pueden añadir archivos aunque hay espacio en disco; el error menciona el límite de archivos.
b) Un archivo de un tablespace de aplicación aparece `OFFLINE` en `V$DATAFILE` tras un error de E/S.
c) `V$DATAFILE_HEADER` muestra un archivo con `RECOVER = YES` y SCN anterior al resto.
d) El crecimiento automático falla aunque `MAXSIZE` no se ha alcanzado.
e) `V$DATABASE_BLOCK_CORRUPTION` muestra bloques corruptos en una tabla.
f) Se perdió un archivo temporal.

**Ejercicio 3. Pérdida de archivos.** Indica el efecto y la recuperación:

a) Un archivo de `SYSTEM`.
b) Un archivo del tablespace de *undo* activo.
c) Un archivo de un tablespace de aplicación en `ARCHIVELOG`.
d) Un archivo de un tablespace de aplicación en `NOARCHIVELOG`.
e) ¿Por qué no se deben borrar archivos con el SO mientras pertenecen a la base?

**Ejercicio 4. Corrupción y validación.** Diseña una estrategia de detección de corrupción.

a) ¿Qué parámetros configurarías y con qué valor?
b) ¿Qué validaciones periódicas programarías?
c) ¿Cómo verificarías un archivo con una utilidad externa?
d) ¿Cómo recuperarías bloques concretos sin dejar el archivo fuera de línea?
e) ¿Qué aporta Active Data Guard?

**Ejercicio 5. E/S y comparación.** Analiza:

a) ¿Qué vistas usarías para ver las lecturas, escrituras y tiempos por archivo de datos y temporal?
b) Describe cómo y cuándo escribe DBWn los bloques y qué actualiza CKPT.
c) Compara los archivos de datos de Oracle y PostgreSQL en relación con los objetos, gestión del espacio, tamaño, cabecera, movimiento en línea y sumas de verificación.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Bloque 0 del SO, bloque 1 cabecera, mapas de bits, bloques de datos. Cabecera: DBID, nombre, número, tablespace, SCN de checkpoint, estado. DBA = número relativo + número de bloque. |
| T2 | Absoluto: único en la base (comandos, RMAN); relativo: único en el tablespace (ROWID). No coinciden en bigfile, con más de 1.023 archivos o en transportados. |
| T3 | 4.194.303 bloques (32 GB) y 4.294.967.295 (32 TB) con 8 KB. DB_FILES (200 por defecto): estático, alcanzarlo impide añadir archivos hasta reiniciar. |
| T4 | AUTOEXTEND ON NEXT … MAXSIZE: crecimiento controlado, sin incrementos pequeños. Solo hasta la última extensión ocupada (ORA-03297). |
| T5 | MOVE copia en línea registrando los cambios y conmuta; RENAME FILE solo cambia el nombre en el control file (no mueve nada). |
| T6 | Disponible, no disponible, necesita recuperación de medios. DBWn lo pone OFFLINE si no es de SYSTEM/undo; si es de SYSTEM, la instancia se detiene. |
| T7 | Datafile: redo, copia RMAN, registro completo, formateado. Tempfile: sin redo, se recrea, registro mínimo (se recrea al abrir), puede ser disperso. |
| T8 | SCN de cabecera vs control file (si es anterior, recuperar); fuzzy: puede tener cambios posteriores; stop SCN infinito mientras está abierto. DBWn escribe de forma diferida y el archivo necesita el redo para ser coherente. |
| T9 | Checksum: física (TYPICAL); checking: lógica (coste de CPU); lost write: escrituras perdidas (con DG). |
| P1 | a) ALTER TABLESPACE … ADD DATAFILE … SIZE 30G AUTOEXTEND ON NEXT 1G MAXSIZE 32767M. b) ALTER TABLESPACE … RESIZE. c) Hay extensiones al final: mover/reorganizar segmentos o reducir hasta la última extensión. d) ALTER DATABASE MOVE DATAFILE. e) MOVE DATAFILE a +DATA o RMAN BACKUP AS COPY + SWITCH. f) ALTER TABLESPACE … DROP DATAFILE (no el primero). |
| P2 | a) DB_FILES alcanzado: subirlo con reinicio. b) DBWn lo puso offline: corregir E/S, RECOVER y ONLINE. c) Restaurado: RECOVER DATAFILE. d) FS subyacente lleno. e) Identificar el objeto y RECOVER … BLOCK con RMAN. f) Añadir un tempfile nuevo y eliminar el perdido. |
| P3 | a) La instancia se detiene: restaurar y recuperar montada. b) Igual. c) Ese tablespace inaccesible: restaurar y recuperar con la base abierta. d) Solo restaurar la última copia completa (pérdida). e) Pérdida de datos. |
| P4 | a) DB_BLOCK_CHECKSUM TYPICAL (o FULL), DB_BLOCK_CHECKING según CPU, DB_LOST_WRITE_PROTECT con DG. b) RMAN VALIDATE y copias con CHECK LOGICAL; revisar V$DATABASE_BLOCK_CORRUPTION y el alert. c) dbv. d) RMAN RECOVER … BLOCK. e) Reparación automática de bloques con la copia de la standby. |
| P5 | a) V$FILESTAT, V$TEMPSTAT, V$IOSTAT_FILE, V$FILE_HISTOGRAM. b) Diferida y por lotes (falta de búferes, checkpoint incremental o completo), tras escribir el redo; CKPT actualiza cabeceras y control file. c) Varios segmentos por archivo frente a archivos por relación; extensiones frente a crecimiento con la relación; predefinido/autoextend frente a variable; SCN en cabecera frente a pg_control; MOVE DATAFILE frente a SET TABLESPACE con bloqueo; DB_BLOCK_CHECKSUM frente a data checksums. |

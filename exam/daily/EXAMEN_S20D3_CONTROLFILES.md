# Examen diario — Semana 20, Día 3: Control files

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 20, Día 3: *Control files*), `FUNDAMENTALS/S20D3_CONTROL_FILES.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de administración, protección y recuperación):**
  - Contenido del archivo de control (identidad, estructura física, *checkpoint*, *redo*, archivado, RMAN).
  - Secciones reutilizables y no reutilizables; `CONTROL_FILE_RECORD_KEEP_TIME` y su relación con RMAN sin catálogo.
  - Multiplexación (`CONTROL_FILES`, escritura en todas, lectura de la primera, comportamiento ante fallos).
  - Copias (copia automática de RMAN, `BACKUP CURRENT CONTROLFILE`, `BACKUP CONTROLFILE TO TRACE`, archivo *snapshot*).
  - Quién escribe en el archivo de control y el *enqueue* `CF`; vistas relacionadas.
  - Archivos de control especiales (*standby*, de copia, creado).
  - Pérdida de una copia o de todas; `CREATE CONTROLFILE` (`NORESETLOGS`/`RESETLOGS`) y contenido de la traza.
  - Buenas prácticas; comparación con `pg_control`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Redo logs → Semana 20, Día 4; undo → Día 5.
  - RMAN (configuración, catálogo, restauración) → Semanas 42 y 43.
  - Data Guard y *standby* → Semanas 47 y 48; RAC → Semana 49.
  - Internals de redo y consistencia → Semana 33.

---

## Sección teórica

1. Enumera la información que contiene el archivo de control. ¿Por qué es imprescindible para montar la base?

2. Distingue las secciones reutilizables y no reutilizables. ¿Qué ocurre cuando se llena cada tipo?

3. Explica `CONTROL_FILE_RECORD_KEEP_TIME` y el riesgo de usar RMAN sin catálogo con una retención mayor.

4. Explica la multiplexación: en cuántas copias escribe la instancia, de cuál lee y qué ocurre si una copia no se puede escribir.

5. ¿Por qué se multiplexa entre grupos de discos distintos incluso con ASM y redundancia?

6. Compara la copia automática de RMAN, `BACKUP CURRENT CONTROLFILE` y `BACKUP CONTROLFILE TO TRACE`. ¿Qué contiene la traza?

7. ¿Qué es el archivo de control *snapshot* y qué requisito tiene en RAC?

8. ¿Qué procesos escriben en el archivo de control y cuándo? ¿Qué indica la espera `enq: CF - contention`?

9. Distingue los archivos de control de *standby*, de copia y creado. ¿Qué exige abrir la base con un archivo de control de copia?

---

## Sección práctica

**Ejercicio 1. Pérdida de archivos de control.** Describe el procedimiento:

a) Se pierde una de las dos copias multiplexadas.
b) Se pierden todas, y hay copia automática de RMAN.
c) Se pierden todas, sin copias, con los archivos de datos y *redo* intactos.
d) Se pierden todas y también los *redo* en línea.
e) ¿Qué información hay que conocer para escribir `CREATE CONTROLFILE` y dónde la obtendrías?
f) ¿Por qué hay que documentar el `DBID`?

**Ejercicio 2. Configuración.** Una base tiene un único archivo de control en `/u02/oradata/ERP/control01.ctl`.

a) ¿Qué riesgo tiene esta configuración?
b) Describe el procedimiento para añadir una segunda copia en la FRA.
c) ¿Qué ocurre si se modifica `CONTROL_FILES` sin copiar antes el archivo?
d) ¿Qué configuración de RMAN activarías?
e) ¿Qué valor de `CONTROL_FILE_RECORD_KEEP_TIME` elegirías si la ventana de recuperación de RMAN es de 30 días sin catálogo?

**Ejercicio 3. Diagnóstico.** Indica la causa y la acción:

a) `ORA-00205: error in identifying control file` al montar.
b) `ORA-00214`: las copias no coinciden.
c) La instancia se detiene al fallar el disco de una de las copias.
d) RMAN no encuentra copias de hace 20 días que existen en disco.
e) Esperas `enq: CF - contention` durante un archivado intenso.
f) En un RAC, RMAN falla al crear el archivo *snapshot*.

**Ejercicio 4. Consulta e inventario.** Analiza:

a) ¿Qué vistas muestran las copias, las secciones y su ocupación?
b) ¿Cómo sabrías si la base usa un archivo de control actual, de copia o de *standby*?
c) ¿Qué información de `V$ARCHIVED_LOG` y `V$LOG_HISTORY` procede del archivo de control?
d) ¿Cuándo regenerarías la traza `BACKUP CONTROLFILE TO TRACE` y dónde la guardarías?

**Ejercicio 5. Comparación.** Compara el archivo de control de Oracle con `pg_control` en:

a) Tamaño y contenido.
b) Lista de archivos.
c) Multiplexación y protección.
d) Recreación.
e) Herramientas de consulta.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | DB_NAME, DBID, encarnaciones, juego de caracteres, datafiles y redo, checkpoints, secuencia del redo, archivados, RMAN, DG, flashback, corrupción. Describe la estructura física: sin él no se monta. |
| T2 | No reutilizables (datafiles, redo, tablespaces): se amplían; reutilizables (archivados, historial, RMAN): sobrescriben registros más antiguos que KEEP_TIME. |
| T3 | Días mínimos que se conservan los registros reutilizables (7); sin catálogo, RMAN "olvida" copias más antiguas. |
| T4 | Escribe en todas, lee la primera; si una falla, la instancia se detiene. |
| T5 | Protege frente a la pérdida de un grupo de discos completo o errores lógicos. |
| T6 | Autobackup: control file y SPFILE tras copias y cambios estructurales; explícita: binaria; TO TRACE: script CREATE CONTROLFILE (NORESETLOGS/RESETLOGS) con redo, datafiles y juego de caracteres. |
| T7 | Copia temporal coherente que usa RMAN; en RAC debe estar en almacenamiento compartido. |
| T8 | CKPT (checkpoints), LGWR (log switches), ARCn (archivados), sesiones con DDL estructural, RMAN. Serialización en el enqueue CF por mucha actividad. |
| T9 | Standby (DG), de copia (no refleja el estado actual), creado (CREATE CONTROLFILE). Recuperación y OPEN RESETLOGS. |
| P1 | a) Instancia detenida: copiar una sana sobre la perdida (o quitarla de CONTROL_FILES) y arrancar. b) NOMOUNT → RESTORE CONTROLFILE FROM AUTOBACKUP → MOUNT → RECOVER → OPEN RESETLOGS. c) CREATE CONTROLFILE NORESETLOGS → RECOVER → OPEN (y tempfiles). d) CREATE CONTROLFILE RESETLOGS y recuperación incompleta. e) Todos los datafiles y redo, juego de caracteres, modo de archivado: traza TO TRACE. f) Para restaurar el control file sin catálogo. |
| P2 | a) Punto único de fallo. b) Ajustar CONTROL_FILES con SCOPE=SPFILE, detener, copiar el archivo a la FRA, arrancar. c) No montará por la copia ausente. d) CONFIGURE CONTROLFILE AUTOBACKUP ON. e) Mayor que 30 (p. ej., 31–35). |
| P3 | a) Control file inaccesible: alert indica cuál; permisos, montajes. b) Copias distintas: copiar la buena. c) Comportamiento esperado: corregir o quitar la copia y arrancar. d) Registros sobrescritos: CATALOG o catálogo de RMAN / subir KEEP_TIME. e) Contención: revisar la frecuencia de log switches y RMAN. f) Snapshot en almacenamiento compartido. |
| P4 | a) V$CONTROLFILE, V$CONTROLFILE_RECORD_SECTION. b) V$DATABASE.CONTROLFILE_TYPE. c) Los registros de archivado e historial de redo. d) Tras cambios estructurales, fuera del servidor. |
| P5 | a) Decenas de MB con estructura, historial y RMAN frente a 8 KB con estado y checkpoint. b) Sí frente a no. c) Nativa frente a copias del directorio. d) CREATE CONTROLFILE frente a pg_resetwal (extremo). e) V$CONTROLFILE*/V$DATABASE frente a pg_controldata/pg_control_checkpoint. |

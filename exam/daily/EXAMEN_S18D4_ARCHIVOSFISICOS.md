# Examen diario — Semana 18, Día 4: Archivos físicos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 18, Día 4: *Archivos físicos*), `FUNDAMENTALS/S18D4_ARCHIVOS_FISICOS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de identificación, protección e impacto):**
  - Archivos de la base (datos, temporales, control, *redo* en línea y archivado) y cabecera de los archivos de datos (SCN de *checkpoint*).
  - Archivos de la instancia y configuración (SPFILE, PFILE, archivo de contraseñas, `oratab`, red, `lk<DB_NAME>`).
  - ADR (`DIAGNOSTIC_DEST`, registro de alertas, trazas, incidentes, `adrci`, `V$DIAG_INFO`).
  - Archivos de auditoría (`adump`, auditoría unificada).
  - Archivos de recuperación (FRA, piezas de RMAN, *block change tracking*, *flashback*, copia automática).
  - Almacenes de claves (TDE, TLS, credenciales externas).
  - Opciones de almacenamiento (sistema de archivos, ASM, OMF).
  - Mapa de archivos OFA; vistas de inventario.
  - Archivos usados en cada fase del arranque; consecuencias de la pérdida de cada archivo.
  - Protección de los archivos críticos; gestión del espacio de los auxiliares; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - CDB y PDB → Semana 18, Día 5.
  - SPFILE/PFILE y fases de arranque en detalle, alert log en operación → Semana 19.
  - Administración de tablespaces, datafiles, control files, redo y undo → Semana 20; auditoría unificada → Semana 21.
  - ASM en profundidad → Semana 34; RMAN y restauración → Semanas 42 y 43.
  - TDE y cifrado → Semanas 65 y 72.

---

## Sección teórica

1. Describe los cinco tipos de archivos de la base y cuáles son imprescindibles. ¿Por qué los archivos temporales pueden recrearse?

2. ¿Qué información contiene la cabecera de un archivo de datos? ¿Cuándo exige Oracle recuperación de medios al abrir la base?

3. ¿Qué contiene el archivo de control y por qué es crítico?

4. Describe la estructura del ADR. ¿Qué contiene el registro de alertas y qué funciones tiene `adrci`?

5. Compara la auditoría obligatoria del SO y la auditoría unificada. ¿Qué problema operativo genera `adump`?

6. ¿Qué es la FRA, qué contiene y qué ocurre si se llena?

7. ¿Qué almacenes de claves usa Oracle? ¿Por qué perder el almacén de TDE es tan grave?

8. Compara el sistema de archivos, ASM y OMF. ¿Qué cambia en los comandos con OMF?

9. ¿Qué archivos se leen en cada fase del arranque (`NOMOUNT`, `MOUNT`, `OPEN`)?

---

## Sección práctica

**Ejercicio 1. Pérdida de archivos.** Indica la consecuencia y la recuperación para cada pérdida:

a) Una de las dos copias multiplexadas del archivo de control.
b) Todos los archivos de control.
c) Un miembro de un grupo de *redo* con dos miembros.
d) Todos los miembros del grupo de *redo* actual.
e) El archivo de datos del tablespace de *undo* activo.
f) Un archivo de datos de un tablespace de usuario.
g) Un archivo temporal.
h) El SPFILE.

**Ejercicio 2. Protección.** Diseña la protección de:

a) Los archivos de control.
b) El *redo* en línea.
c) El *redo* archivado.
d) El SPFILE y el archivo de contraseñas.
e) El almacén de claves de TDE.
f) Los archivos de red.

**Ejercicio 3. Espacio auxiliar.** Indica el riesgo y la gestión:

a) La FRA se acerca al 95 %.
b) El ADR acumula gigabytes de trazas e incidentes.
c) `adump` contiene millones de archivos generados por la herramienta de monitoreo.
d) El registro de alertas tiene varios gigabytes.
e) Los archivos de datos con crecimiento automático pueden llenar el disco.

**Ejercicio 4. Inventario y diagnóstico.** Analiza:

a) ¿Qué vistas usarías para inventariar los archivos de datos, temporales, de control, de *redo* y archivados?
b) ¿Cómo verías el uso de la FRA por tipo de archivo?
c) ¿Cómo localizarías el registro de alertas y el archivo de traza de tu sesión?
d) Al abrir la base aparece `ORA-01113: file needs media recovery`. ¿Qué significa y qué harías?
e) ¿Para qué sirve el archivo `lk<DB_NAME>`?
f) ¿Cómo reconstruirías el SPFILE si no hay copia?

**Ejercicio 5. Comparación y almacenamiento.** Analiza:

a) Compara Oracle y PostgreSQL en archivos de datos, estructura de la base, registro de transacciones, estado de las transacciones, parámetros y diagnóstico.
b) ¿Qué aportan ASM y OMF que PostgreSQL no tiene?
c) Describe el mapa OFA de una base `ERP` en sistema de archivos.
d) ¿Qué opción de E/S se recomienda en sistema de archivos?
e) ¿Qué equivalente tiene la FRA en PostgreSQL?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Datos, temporales, control, redo en línea, redo archivado. Imprescindibles: control, redo en línea y los datos de SYSTEM/SYSAUX/undo. Los temporales no contienen datos persistentes. |
| T2 | DBID, número, tablespace, SCN del checkpoint, estado, formato. Si el SCN de la cabecera es anterior al del control file (restaurado): ORA-01113. |
| T3 | Nombre, DBID, ubicación de datafiles y redo, checkpoint, historial de archivados y registros de RMAN: sin él la base no se monta. |
| T4 | diag/rdbms/<db_unique_name>/<instancia>/{alert, trace, incident, cdump, hm…}. Alert: arranques, paradas, parámetros, log switches, ORA-600/7445, espacio. adrci: consultar, empaquetar incidentes y purgar. |
| T5 | Obligatoria: conexiones administrativas y arranques en archivos del SO (siempre); unificada: políticas en SYSAUX. adump acumula millones de archivos: limpieza con DBMS_AUDIT_MGMT. |
| T6 | Ubicación gestionada (DB_RECOVERY_FILE_DEST/SIZE) para archivados, copias de RMAN, flashback, control/autobackup. Llena: se detiene el archivado y la base deja de aceptar cambios. |
| T7 | TDE (WALLET_ROOT/tde), wallet TLS, credenciales externas (mkstore). Sin el almacén de TDE los datos cifrados son irrecuperables, incluso con copias. |
| T8 | FS (XFS/ext4, E/S asíncrona y directa); ASM: grupos de discos con striping y espejo; OMF: Oracle crea, nombra y borra los archivos. Con OMF no se indican nombres y se borran al eliminar el tablespace. |
| T9 | NOMOUNT: SPFILE (y archivo de contraseñas, alert); MOUNT: control files idénticos; OPEN: datafiles y redo en línea (con verificación y recuperación si hace falta). |
| P1 | a) La instancia se detiene: copiar una válida o quitarla de CONTROL_FILES. b) No monta: autobackup de RMAN o CREATE CONTROLFILE (RESETLOGS). c) Sigue: recrear el miembro. d) Caída y posible pérdida: recuperación incompleta y RESETLOGS. e) Se detiene: restaurar y recuperar montada. f) Ese tablespace inaccesible: restaurar y recuperar con la base abierta. g) Errores en temporales: recrearlo. h) No arranca con él: autobackup, PFILE o reconstruirlo desde el alert. |
| P2 | a) Multiplexar en ubicaciones o grupos ASM distintos y CONTROLFILE AUTOBACKUP. b) Varios miembros en discos distintos. c) Varios destinos (FRA y standby) y copias. d) Autobackup y copias del sistema, en ASM para RAC/DG. e) Copias independientes y seguras. f) Gestión de configuración versionada. |
| P3 | a) Base detenida: tamaño adecuado, retención de RMAN, alertas. b) Disco lleno: políticas de purga de adrci. c) DBMS_AUDIT_MGMT o tareas de limpieza. d) Rotarlo y archivarlo (Oracle crea uno nuevo). e) MAXSIZE y vigilancia. |
| P4 | a) DBA_DATA_FILES/V$DATAFILE, V$TEMPFILE, V$CONTROLFILE, V$LOG/V$LOGFILE, V$ARCHIVED_LOG. b) V$RECOVERY_FILE_DEST, V$RECOVERY_AREA_USAGE. c) V$DIAG_INFO. d) Archivo restaurado de una copia anterior: recuperar el archivo. e) Evita que dos instancias monten la misma base. f) Desde los parámetros no por defecto que lista el alert en cada arranque. |
| P5 | a) Datafiles compartidos frente a un archivo por relación; control file frente a pg_control y catálogo; redo circular multiplexable frente a WAL; undo frente a pg_xact; SPFILE frente a .conf/auto.conf; ADR frente al log del servidor. b) Almacenamiento y nombres gestionados por el motor. c) Home en /u01/…, ADR y adump bajo ORACLE_BASE, /u02/oradata/ERP (datos, control01, redo a, subdirectorio de cada PDB), /u03/fra/ERP (archivados, copias, control02, redo b). d) FILESYSTEMIO_OPTIONS=SETALL. e) Herramientas externas (pgBackRest, Barman). |

# Examen diario — Semana 20, Día 1: Tablespaces Oracle

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 20, Día 1: *Tablespaces Oracle*), `FUNDAMENTALS/S20D1_TABLESPACES_ORACLE.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de diseño y administración):**
  - Tipos de tablespace (permanente, temporal, *undo*) y variantes *smallfile* y *bigfile*.
  - Tablespaces del sistema (`SYSTEM`, `SYSAUX`, *undo*, `TEMP`, `USERS`).
  - Gestión de extensiones (local, `AUTOALLOCATE`, `UNIFORM`) y del espacio de los segmentos (ASSM, HWM).
  - Tamaño de bloque; estados (`ONLINE`, `OFFLINE`, `READ ONLY`); tablespaces por defecto y cuotas.
  - Tablespaces temporales (grupos, locales, reducción, consumo); cifrado TDE; tablespaces en una CDB.
  - Vistas de espacio; alertas del servidor (MMON); tablespaces transportables.
  - Asignación de espacio a un segmento (`ORA-01653`, *Resumable*); creación diferida de segmentos.
  - Diseño de tablespaces; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Datafiles en detalle → Semana 20, Día 2; control files → Día 3; redo logs → Día 4; undo → Día 5.
  - Usuarios, cuotas y privilegios en detalle → Semana 21.
  - Mantenimiento de segmentos y tablespaces → Semana 25; segmentos, extensiones y bloques internos y ASM → Semana 34.
  - RMAN → Semanas 42 y 43; Data Pump y migraciones → Semana 64; TDE en profundidad → Semanas 65 y 72; particionamiento → Semana 68.

---

## Sección teórica

1. Compara los tablespaces permanentes, temporales y de *undo*. ¿Qué archivos usa cada uno y cuáles generan *redo*?

2. Compara *smallfile* y *bigfile*: número de archivos, tamaño máximo y cuándo conviene cada uno.

3. Describe el contenido de `SYSTEM` y `SYSAUX`. ¿Por qué no deben contener objetos de aplicación y cómo se analiza el crecimiento de `SYSAUX`?

4. Explica la gestión local de extensiones y compara `AUTOALLOCATE` y `UNIFORM SIZE`.

5. ¿Qué es ASSM? ¿Qué es la marca de agua alta (HWM) y qué efecto tiene en los recorridos completos?

6. Explica los estados `OFFLINE NORMAL`, `OFFLINE TEMPORARY`, `OFFLINE IMMEDIATE` y `READ ONLY`. ¿Qué tablespaces no pueden ponerse fuera de línea?

7. Explica las cuotas. ¿Por qué conviene no conceder `UNLIMITED TABLESPACE`?

8. ¿Qué son los grupos de tablespaces temporales y los temporales locales? ¿Cómo se reduce un tablespace temporal?

9. Describe los pasos de la asignación de espacio a un segmento hasta `ORA-01653`. ¿Qué aporta *Resumable Space Allocation*?

---

## Sección práctica

**Ejercicio 1. Diseño.** Diseña los tablespaces de una aplicación con datos transaccionales, índices, documentos LOB grandes e históricos anuales particionados.

a) Propón los tablespaces, sus nombres y si serían *bigfile* o *smallfile* (con ASM y OMF).
b) ¿Qué gestión de extensiones y de segmentos usarías?
c) ¿Qué harías con los tablespaces históricos de años cerrados?
d) ¿Qué cuotas y tablespaces por defecto asignarías al esquema?
e) ¿Usarías un tamaño de bloque distinto para los LOB? Justifica.
f) ¿Separar datos e índices mejora el rendimiento?

**Ejercicio 2. Espacio.** Indica la causa y la acción:

a) `ORA-01653: unable to extend table VENTAS.PEDIDO by 1024 in tablespace APP_DATA`.
b) `ORA-01652: unable to extend temp segment by 128 in tablespace TEMP`.
c) `DBA_FREE_SPACE` muestra mucho espacio libre, pero `DBA_TABLESPACE_USAGE_METRICS` muestra el 92 %.
d) Un proceso nocturno falla por falta de espacio y hay que repetirlo desde el principio.
e) `SYSAUX` crece sin parar.
f) Un esquema importado tiene miles de tablas vacías sin segmento y un proceso falla después.

**Ejercicio 3. Estados y operaciones.** Analiza:

a) ¿Qué ventajas tiene pasar a `READ ONLY` un tablespace histórico para las copias y el almacenamiento?
b) ¿Qué ocurre al poner un tablespace `OFFLINE IMMEDIATE` y qué exige?
c) ¿Cómo comprobarías qué sesiones consumen el tablespace temporal?
d) ¿Cómo convertirías un tablespace existente a cifrado sin pararlo?
e) ¿Qué ocurre con los nombres de tablespaces en dos PDB distintas?

**Ejercicio 4. Transporte y alertas.** Analiza:

a) Describe los pasos para transportar un tablespace a otra base de distinta plataforma.
b) ¿Por qué es el mecanismo más rápido para mover grandes volúmenes?
c) ¿Cómo funcionan las alertas de espacio del servidor y qué umbrales tienen por defecto?
d) ¿Qué vistas usarías para inventariar los tablespaces, su ocupación respecto al máximo y las alertas pendientes?

**Ejercicio 5. Comparación.** Compara los tablespaces de Oracle y PostgreSQL en:

a) Naturaleza y obligatoriedad.
b) Gestión del espacio y cuotas.
c) Estados.
d) Copia, recuperación y transporte individual.
e) Cifrado.
f) ¿Por qué no deben trasladarse prácticas de un motor al otro?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Permanente: segmentos de datos en datafiles (redo salvo NOLOGGING); temporal: ordenaciones, hash y GTT en tempfiles (sin redo de los datos); undo: segmentos de undo en datafiles (con redo). |
| T2 | Smallfile: hasta 1.022 archivos de 32 GB (bloque 8 KB); bigfile: un archivo de hasta 32 TB. Bigfile con ASM/OMF; smallfile para repartir en varios FS. |
| T3 | Diccionario y PL/SQL del sistema; AWR, historial de estadísticas, Scheduler, Text, auditoría. Las aplicaciones van en sus tablespaces. V$SYSAUX_OCCUPANTS. |
| T4 | Mapas de bits en los propios archivos (sin diccionario). AUTOALLOCATE: tamaños crecientes (64 KB, 1 MB, 8 MB, 64 MB); UNIFORM: todas iguales (homogéneos y temporales). |
| T5 | Mapas de bits por segmento con el grado de ocupación de los bloques (menos contención). HWM: límite de los bloques formateados; los recorridos completos leen hasta ella. |
| T6 | NORMAL: checkpoint, sin recuperación; TEMPORARY: checkpoint de los disponibles; IMMEDIATE: sin checkpoint, recuperación y ARCHIVELOG; READ ONLY: no se modifican ni se actualizan las cabeceras. SYSTEM, undo activo y temporal por defecto. |
| T7 | Sin cuota no se crean segmentos; UNLIMITED TABLESPACE omite las cuotas en todos los tablespaces (incluido SYSTEM). |
| T8 | Grupo: varios temporales asignables como uno (paralelismo); locales: tempfiles locales de cada nodo en RAC. SHRINK SPACE / SHRINK TEMPFILE. |
| T9 | Mapas de bits ASSM → avanzar la HWM → nueva extensión → autoextender hasta MAXSIZE → ORA-01653 (01654, 01652…) y la sentencia se revierte. Resumable: la suspende y alerta para añadir espacio sin perder trabajo. |
| P1 | a) APP_DATA, APP_IDX, APP_LOB, APP_HIST_2025… bigfile con ASM/OMF. b) Gestión local con AUTOALLOCATE (o UNIFORM) y ASSM. c) READ ONLY, compresión, almacenamiento barato y una sola copia. d) Cuota en los suyos, sin UNLIMITED; DEFAULT TABLESPACE APP_DATA. e) No: el estándar (salvo transporte). f) No con almacenamiento moderno: es organizativo. |
| P2 | a) Sin espacio: añadir o ampliar datafiles (autoextend con MAXSIZE). b) Temporal agotado: ampliar o revisar la consulta (V$TEMPSEG_USAGE). c) El crecimiento automático cuenta en las métricas respecto al máximo. d) RESUMABLE_TIMEOUT. e) V$SYSAUX_OCCUPANTS (AWR, estadísticas, auditoría). f) Creación diferida: el primer INSERT necesita cuota y espacio. |
| P3 | a) Se copia una vez y puede ir a almacenamiento barato o de solo lectura. b) Sin checkpoint: recuperación de medios al volver; ARCHIVELOG. c) V$TEMPSEG_USAGE. d) ALTER TABLESPACE … ENCRYPTION ONLINE ENCRYPT (12.2+). e) Únicos dentro de cada contenedor: pueden repetirse. |
| P4 | a) TRANSPORT_SET_CHECK → READ ONLY → Data Pump TRANSPORT_TABLESPACES → copiar archivos con RMAN CONVERT → importar metadatos. b) Copia archivos sin descargar ni recargar filas. c) MMON compara con los umbrales (85 % advertencia, 97 % crítico). d) DBA_TABLESPACES, DBA_TABLESPACE_USAGE_METRICS, DBA_OUTSTANDING_ALERTS/DBA_THRESHOLDS. |
| P5 | a) Contenedor lógico obligatorio frente a directorio opcional. b) Extensiones, mapas de bits, cuotas y alertas frente al FS. c) Online/offline/read only frente a ninguno. d) Sí (RMAN, transportables) frente a no. e) TDE por tablespace frente a cifrado del FS. f) La diferencia conceptual es grande. |

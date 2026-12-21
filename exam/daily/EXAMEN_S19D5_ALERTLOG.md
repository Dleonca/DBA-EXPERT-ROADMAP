# Examen diario — Semana 19, Día 5: Alert log

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 19, Día 5: *Alert log*), `FUNDAMENTALS/S19D5_ALERT_LOG.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de lectura, vigilancia y diagnóstico):**
  - Ubicación y formatos (XML y texto; `V$DIAG_INFO`); el registro en CDB y en RAC.
  - Formato de los mensajes (marca ISO 8601, proceso, contenedor, referencias a trazas e incidentes).
  - Contenido (arranque con parámetros no por defecto, parada, cambios, operaciones administrativas, *redo* y archivado, espacio, errores internos, procesos, deadlocks, Data Guard).
  - Trazas, incidentes, problemas y paquetes IPS.
  - Formas de consulta (`tail`, `adrci`, `V$DIAG_ALERT_EXT`, plataformas centralizadas); registros relacionados (listener, broker, ASM, Clusterware, `adump`).
  - Retención y mantenimiento (rotación del texto, políticas de purga del ADR).
  - Un arranque en el registro; patrones típicos y su significado.
  - Qué vigilar automáticamente; uso en el diagnóstico de incidentes; comparación con el registro de PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Administración de tablespaces, redo y undo → Semana 20; auditoría → Semana 21.
  - Vistas dinámicas, AWR y ASH → Semana 23; mantenimiento de Oracle → Semana 25.
  - Recuperación de bloques con RMAN → Semana 43; Data Guard → Semanas 47 y 48; ASM → Semana 34; RAC → Semana 49.
  - Observabilidad centralizada → Semana 60.

---

## Sección teórica

1. ¿Dónde están las versiones XML y de texto del registro de alertas y cómo se localizan desde SQL? ¿Cuántos registros hay en una CDB y en un RAC?

2. Describe el formato de una entrada desde 12.2. ¿Qué información aporta una entrada que referencia un archivo de traza y un incidente?

3. Enumera las categorías de información del registro de alertas con un ejemplo de cada una.

4. Distingue archivo de traza, incidente, problema y paquete IPS.

5. Compara las formas de consultar el registro: `tail`, `adrci` y `V$DIAG_ALERT_EXT`. ¿Qué ventajas tiene la consulta por SQL?

6. ¿Qué registros relacionados conviene correlacionar con el registro de alertas?

7. ¿Cómo se rota el archivo de texto y cómo se purga el ADR? Explica `SHORTP_POLICY` y `LONGP_POLICY`.

8. ¿Por qué es útil la lista de parámetros no por defecto de cada arranque?

9. ¿Qué patrones deben vigilarse con prioridad crítica y alta? ¿Por qué hay que vigilar también la ausencia de mensajes y las repeticiones?

---

## Sección práctica

**Ejercicio 1. Interpretar mensajes.** Indica el significado y la acción:

a) `Thread 1 cannot allocate new log, sequence 4521` seguido de `Checkpoint not complete`.
b) `Thread 1 cannot allocate new log` seguido de `All online logs needed archiving`.
c) `ORA-19815: WARNING: db_recovery_file_dest_size of 500 GB is 97.50% used`.
d) `ORA-1653: unable to extend table VENTAS.PEDIDO by 1024 in tablespace USERS`.
e) `ORA-01555 caused by SQL statement below (SQL ID: ..., Query Duration=5400 sec)`.
f) `ORA-00600: internal error code, arguments: [kdsgrp1]` con incidente.
g) `ORA-01578: ORACLE data block corrupted`.
h) `PMON (ospid: ...): terminating the instance due to ORA error 471`.

**Ejercicio 2. Diagnóstico de un incidente.** Una base cayó a las 03:14.

a) Describe los seis pasos de uso del registro de alertas en el diagnóstico.
b) ¿Por qué hay que buscar el primer error de la secuencia?
c) ¿Qué registros del sistema operativo consultarías para correlacionar?
d) ¿Cómo empaquetarías la información para Oracle Support?
e) ¿Qué incluirías en el informe del incidente?

**Ejercicio 3. Monitoreo automático.** Diseña la vigilancia del registro de alertas.

a) Clasifica por prioridad: `ORA-00600`, `ORA-04031`, `ORA-01555`, `ORA-00060`, `ORA-1652`, `ORA-27072`, `Checkpoint not complete`, arranques y paradas.
b) ¿Cómo consultarías los errores críticos de la última hora con SQL? ¿Qué columnas usarías?
c) ¿Cómo evitarías el ruido de mensajes normales sin perder repeticiones relevantes?
d) ¿Qué indicaría la ausencia de cambios de grupo de *redo* durante horas en una base activa?
e) ¿Cómo enviarías el registro a una plataforma centralizada?

**Ejercicio 4. Mantenimiento.** Analiza:

a) El archivo `alert_ERP.log` ocupa 6 GB. ¿Cómo lo rotarías sin detener la instancia?
b) El sistema de archivos de `DIAGNOSTIC_DEST` se llena por volcados de incidentes repetidos. ¿Qué harías?
c) ¿Cómo cambiarías las políticas de purga y ejecutarías una purga manual?
d) ¿Qué ocurre con el XML?

**Ejercicio 5. Uso del arranque y comparación.** Analiza:

a) Interpreta un arranque: tabla de páginas enormes con `ALLOCATED_PAGES` igual a `EXPECTED_PAGES`, lista de parámetros, `ALTER DATABASE MOUNT/OPEN`, apertura de PDB.
b) ¿Cómo reconstruirías un PFILE con la información del registro?
c) ¿Dónde mirarías errores `TNS-12514` y fallos de discos de ASM?
d) Compara el registro de alertas de Oracle con el de PostgreSQL en contenido, formatos, configuración, consulta con SQL, errores internos y parámetros al arrancar.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | log.xml en …/alert y alert_<SID>.log en …/trace; V$DIAG_INFO ('Diag Alert', 'Diag Trace'). Uno por instancia en la CDB (con nombre o CON_ID de la PDB); uno por instancia en RAC. |
| T2 | Marca ISO 8601 con zona y microsegundos, proceso, contenedor; la referencia remite a la traza o al incidente con el detalle (PDB, archivo, número de incidente). |
| T3 | Arranque (parámetros, fases), parada, ALTER SYSTEM, operaciones administrativas, log switches y archivador, espacio (ORA-1653), errores internos (600/7445), procesos, deadlocks, Data Guard, seguridad. |
| T4 | Traza: detalle de un proceso; incidente: ocurrencia de un error crítico con su información guardada; problema: incidentes con la misma clave; IPS: ZIP para Soporte. |
| T5 | tail: seguimiento directo; adrci: filtros, incidentes, IPS; V$DIAG_ALERT_EXT: SQL por fecha, nivel o contenedor, para scripts y sin entrar al servidor. |
| T6 | Listener, broker de Data Guard, ASM, Clusterware, adump (y los registros del SO). |
| T7 | Texto: moverlo o renombrarlo (Oracle crea uno nuevo) o logrotate copytruncate. ADR: SHORTP (30 días: trazas, volcados) y LONGP (365 días: incidentes, alert). |
| T8 | Muestra la configuración efectiva y permite reconstruir un PFILE si se pierde el SPFILE. |
| T9 | Crítica: 600/7445/603, terminating, corrupción, redo, E/S. Alta: 04031, FRA, espacio, 00020, Checkpoint not complete, archivador, DG. Repeticiones y ausencias (sin log switches) revelan problemas. |
| P1 | a) El checkpoint no terminó: más o mayores grupos de redo, DBWn. b) Archivado pendiente: destino lento o lleno. c) FRA casi llena: liberar o ampliar. d) Tablespace sin espacio: ampliar o añadir archivos. e) Snapshot too old: retención del undo o consultas largas. f) Error interno: buscar en MOS por los argumentos, IPS, SR. g) Bloque corrupto: identificar el objeto y recuperar el bloque con RMAN. h) Caída por un proceso crítico: analizar el error y la traza. |
| P2 | a) Delimitar el momento → primer error → seguir trazas e incidentes → correlacionar → cambios previos → documentar. b) Los posteriores suelen ser consecuencias. c) journalctl, dmesg (disco, OOM). d) adrci ips pack. e) Extractos del alert, causa, cambios y acciones. |
| P3 | a) Crítica: 600, 27072; alta: 04031, 1652, Checkpoint not complete frecuente; media: 01555, 00060; información: arranques y paradas. b) V$DIAG_ALERT_EXT con ORIGINATING_TIMESTAMP > SYSDATE-1/24 y MESSAGE_LEVEL ≤ 2 o MESSAGE_TEXT LIKE '%ORA-%'. c) Filtrar los mensajes normales y alertar por umbrales de repetición. d) La instancia podría estar colgada o el redo detenido. e) Agentes que leen el texto o el XML. |
| P4 | a) Renombrarlo/moverlo (Oracle crea uno nuevo) o logrotate copytruncate. b) Purgar con adrci, investigar el error repetido. c) adrci set control (SHORTP/LONGP_POLICY) y purge. d) Se rota automáticamente. |
| P5 | a) SGA entera en páginas enormes, configuración no por defecto, fases MOUNT/OPEN correctas y PDB abierta. b) Copiar la lista de parámetros no por defecto a un init.ora. c) Registro del listener (diag/tnslsnr) y alert de ASM. d) Eventos con detalle en trazas frente a configurable; XML+texto frente a stderr/CSV/JSON/syslog; fijo frente a log_*; V$DIAG_ALERT_EXT frente a pg_read_file; incidentes frente a PANIC/FATAL; lista de parámetros frente a nada. |

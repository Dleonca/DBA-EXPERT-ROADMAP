# Examen diario — Semana 43, Día 1: Oracle recovery

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 43, Día 1: *Oracle recovery*), `FUNDAMENTALS/S43D1_ORACLE_RECOVERY.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de diagnóstico y decisión):**
  - Elementos que determinan la consistencia.
  - *Roll forward* y *rollback*.
  - Recuperación de instancia y de medios; completa e incompleta.
  - `RESETLOGS` e *incarnations*.
  - Etapas de arranque y operaciones posibles.
  - Escenarios de fallo y técnica adecuada.
  - Tecnologías Flashback; vistas y herramientas de diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - `RESTORE` en detalle → Semana 43, Día 2; `RECOVER` → Día 3; recuperación a un punto → Día 4; bloques → Día 5.
  - *Failover* con Data Guard → Semana 47; RAC → Semana 49.
  - RMAN, copias, *archived logs* y catálogo (Semana 42) se dan por conocidos.

---

## Sección teórica

1. ¿Qué compara Oracle al abrir la base para decidir si necesita recuperación?

2. ¿Por qué se rehacen también los cambios de transacciones no confirmadas durante el *roll forward*?

3. ¿Por qué la base puede abrirse antes de terminar el *rollback*?

4. Compara la recuperación de instancia y la de medios: causa, fuentes de redo e intervención.

5. ¿Qué controla `FAST_START_MTTR_TARGET` y qué coste tiene reducirlo?

6. ¿Cuándo es obligatorio `OPEN RESETLOGS`? ¿Qué cambia en la base?

7. ¿Qué operaciones de recuperación se hacen en `NOMOUNT`, `MOUNT` y `OPEN`?

8. ¿Por qué perder el grupo de redo `CURRENT` es más grave que perder uno `INACTIVE`?

9. ¿De qué fuente depende cada una de estas técnicas: Flashback Query, Flashback Drop y Flashback Database?

---

## Sección práctica

**Ejercicio 1. Elegir la técnica.** Indica la técnica, el estado de la base y si hay pérdida de datos:

a) Corte eléctrico del servidor.
b) Desaparece el único archivo del tablespace `VENTAS_HIST`.
c) Desaparece el archivo de `SYSTEM`.
d) Se daña uno de los dos archivos de control multiplexados.
e) Se pierden todas las copias del archivo de control.
f) Se pierden todos los miembros del grupo `CURRENT`, con la instancia caída.

**Ejercicio 2. Interpretar las cabeceras.**

```text
FILE# STATUS  FUZ CHECKPOINT_CHANGE# CKPT
    1 ONLINE  NO           92118830 2026-12-19 10:02
    5 ONLINE  NO           92118830 2026-12-19 10:02
    7 ONLINE  YES          88412010 2026-12-16 01:22
```

a) ¿Qué ha ocurrido con el archivo 7?
b) ¿Qué error dará al ponerlo en línea o abrir la base?
c) ¿Qué redo hace falta para completar la recuperación?
d) Falta un *archived log* del día 17 y no existe en ninguna parte. ¿Puede quedar ese archivo en el estado del día 17 mientras los demás siguen en el día 19?
e) ¿En qué se diferencia esta situación de PostgreSQL?

**Ejercicio 3. Diagnosticar y actuar.** El *alert log* muestra:

```text
ORA-01157: cannot identify/lock data file 7 - see DBWR trace file
ORA-01110: data file 7: '+DATA/ORCL/DATAFILE/ventas_hist.288.1150300001'
```

a) ¿Qué significa cada mensaje?
b) ¿Qué vista consultas para confirmarlo?
c) Escribe la recuperación con la base abierta.
d) ¿Qué usuarios se ven afectados mientras tanto?
e) El archivo se creó ayer y la última copia es del domingo. ¿Se puede recuperar? ¿Con qué condición?

**Ejercicio 4. Fallos en archivos de control y redo.** Escribe las acciones:

a) `ORA-00202` en `/u02/…/control02.ctl`; `control01.ctl` está intacto.
b) El miembro `redo02b.log` aparece como `INVALID` y el grupo 2 es el actual.
c) Se pierden los dos miembros de un grupo `INACTIVE` ya archivado.
d) El mismo caso, pero el grupo no estaba archivado. ¿Qué consecuencia tiene para las copias?
e) Propón una distribución de archivos de control y redo que tolere la pérdida de un disco.

**Ejercicio 5. Errores lógicos y preparación.**

a) A las 09:41 se modificaron importes de un cliente. Son las 10:00. Escribe la consulta para ver los valores de las 09:40.
b) Aparece `ORA-01555`. ¿Qué ha pasado y qué opciones quedan?
c) Se eliminó una tabla con `DROP TABLE`, sin `PURGE`. Escribe la recuperación.
d) Un compañero propone `SHUTDOWN ABORT` "para parar antes". ¿Qué ocurrirá al arrancar?
e) Redacta una lista de seis preparativos que harían posible una recuperación total en otro servidor.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El SCN de cada cabecera con el del archivo de control, y si está *fuzzy*. |
| T2 | El redo contiene todos los cambios y reconstruye el undo necesario para deshacerlos. |
| T3 | Se deshace en segundo plano o cuando una sesión necesita el bloque. |
| T4 | Caída y *online redo*, automática; archivo perdido, copias y *archived logs*, iniciada por el DBA. |
| T5 | La duración de la recuperación de instancia; más escrituras de bloques sucios. |
| T6 | Tras una recuperación incompleta o con archivo de control de copia. Secuencia a 1 y nueva *incarnation*. |
| T7 | Archivo de control o *spfile*; base completa y archivos críticos; archivos no críticos y bloques. |
| T8 | Su redo puede no existir en ningún otro sitio; el inactivo ya no hace falta para la instancia. |
| T9 | Undo; papelera; *flashback logs*. |
| P1 | a) Recuperación de instancia; arranque normal; no. b) Restaurar y recuperar con el archivo fuera de línea; abierta; no. c) Lo mismo, montada; no. d) Copiar el sano, con la instancia detenida; no. e) Restaurarlo, recuperar y `RESETLOGS`; no, si queda todo el redo. f) Recuperación incompleta; montada; sí. |
| P2 | a) Se restauró desde la copia del día 16. b) `ORA-01113`. c) Desde el SCN 88412010 hasta el actual. d) No directamente: debe alcanzar a los demás; haría falta una recuperación de toda la base o en instancia auxiliar. e) Allí se restaura el clúster entero, no un archivo. |
| P3 | a) No puede abrir el archivo; indica cuál es. b) `V$RECOVER_FILE`. c) `OFFLINE`, `RESTORE DATAFILE 7`, `RECOVER DATAFILE 7` y `ONLINE`. d) Los que acceden a objetos de ese archivo. e) Sí: se recrea vacío si existe todo el redo desde su creación. |
| P4 | a) Parar la instancia, copiar `control01.ctl` y arrancar, o retirar la ruta. b) Cambiar de log, eliminar el miembro y añadirlo. c) `CLEAR LOGFILE GROUP n`. d) `CLEAR UNARCHIVED`: hueco de redo; copia completa inmediata. e) Al menos dos archivos de control y dos miembros por grupo en discos distintos. |
| P5 | a) `SELECT … AS OF TIMESTAMP TO_TIMESTAMP(…)`. b) El undo se sobrescribió: `RECOVER TABLE` u otras técnicas con copias. c) `FLASHBACK TABLE … TO BEFORE DROP`. d) Recuperación de instancia automática, sin pérdida de lo confirmado. e) ARCHIVELOG, copias fuera del servidor, copia automática del archivo de control, DBID, multiplexación, *wallet* y restauraciones probadas. |

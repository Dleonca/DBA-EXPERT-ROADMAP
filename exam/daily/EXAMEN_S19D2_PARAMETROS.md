# Examen diario — Semana 19, Día 2: Parámetros

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 19, Día 2: *Parámetros*), `FUNDAMENTALS/S19D2_PARAMETROS.md`.
- **Motores involucrados:** Oracle Database. PostgreSQL aparece solo como comparación.
- **Temas incluidos (nivel de configuración y diagnóstico):**
  - Clasificación de los parámetros (básicos, derivados, dependientes del SO, variables, ocultos, obsoletos).
  - Estáticos y dinámicos (inmediatos, diferidos, por sesión, por instancia, por PDB).
  - `ALTER SYSTEM` (`SCOPE`, `DEFERRED`, `SID`, `COMMENT`, `RESET`) y `ALTER SESSION`.
  - Parámetros por PDB y por instancia RAC.
  - `COMPATIBLE` y su irreversibilidad; parámetros ocultos.
  - Vistas (`V$PARAMETER`, `V$SYSTEM_PARAMETER`, `V$SPPARAMETER`, `V$OBSOLETE_PARAMETER`); registro de los cambios.
  - Determinación del valor de un parámetro; efecto de cambios dinámicos.
  - Parámetros importantes por área; buenas prácticas; comparación con PostgreSQL.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SPFILE y PFILE (creación, recuperación) → Semana 19, Día 3; arranque → Semana 19, Día 4; alert log → Semana 19, Día 5.
  - Parámetros de almacenamiento, redo y undo en administración → Semana 20; seguridad y auditoría → Semana 21.
  - AWR (`DBA_HIST_PARAMETER`) → Semana 23; optimizador en profundidad → Semanas 32 y 37.
  - RAC → Semana 49; migraciones y actualizaciones de versión → Semana 64.

---

## Sección teórica

1. Clasifica los parámetros de Oracle y da un ejemplo de cada categoría. ¿Qué es un parámetro derivado?

2. Distingue parámetros estáticos, dinámicos inmediatos y dinámicos diferidos. ¿Qué columnas de `V$PARAMETER` lo indican?

3. Explica `SCOPE = MEMORY`, `SPFILE` y `BOTH`. ¿Qué alcance es el único posible para un parámetro estático? ¿Qué ocurre si la instancia arrancó con un PFILE?

4. ¿Para qué sirven `COMMENT`, `DEFERRED`, `SID` y `ALTER SYSTEM RESET`?

5. Da cuatro usos de `ALTER SESSION`. ¿Qué precaución hay al fijar parámetros con disparadores `AFTER LOGON`?

6. ¿Cómo se guardan los parámetros de una PDB y de una instancia RAC?

7. Explica `COMPATIBLE`: qué controla, por qué no puede disminuirse y qué práctica se sigue tras una actualización de versión.

8. ¿Por qué los parámetros ocultos solo deben cambiarse por indicación de Soporte? ¿Dónde se consultan?

9. Compara `V$PARAMETER`, `V$SYSTEM_PARAMETER` y `V$SPPARAMETER`. ¿Dónde queda registrado cada cambio de parámetro?

---

## Sección práctica

**Ejercicio 1. Elegir el alcance.** Indica el comando y el alcance adecuados para cada cambio:

a) Aumentar `PROCESSES` de 600 a 1.000.
b) Aumentar `OPEN_CURSORS` de forma inmediata y permanente.
c) Probar durante una hora un nuevo valor de `PGA_AGGREGATE_TARGET`.
d) Cambiar el formato de fecha solo para tu sesión.
e) Volver `DB_FILE_MULTIBLOCK_READ_COUNT` a su valor por defecto.
f) Fijar `OPEN_CURSORS` distinto en una PDB.
g) Un parámetro distinto en una sola instancia de un RAC.

**Ejercicio 2. Diagnóstico.** Indica la causa y la acción:

a) `ALTER SYSTEM SET processes = 1000 SCOPE = BOTH` falla.
b) Un DBA cambió un parámetro con `SCOPE = MEMORY` y tras reiniciar volvió el valor anterior.
c) `ALTER SYSTEM ... SCOPE = SPFILE` devuelve un error porque la instancia arrancó con un PFILE.
d) Tras cambiar un parámetro del optimizador a nivel de sistema, muchas consultas empeoran.
e) El registro de alertas avisa de un parámetro obsoleto al arrancar tras una actualización.
f) Tras subir `COMPATIBLE`, se quiere volver a la versión anterior.

**Ejercicio 3. Investigación.** Un parámetro tiene un valor inesperado en tu sesión.

a) ¿Cómo comprobarías si el cambio es de tu sesión, de la instancia o del SPFILE?
b) ¿Qué indican `ISDEFAULT`, `ISMODIFIED` e `ISADJUSTED`?
c) ¿Cómo sabrías cuándo y quién lo cambió?
d) ¿Cómo verías los valores admitidos de un parámetro enumerado?
e) ¿Cómo verías los valores de un parámetro con varios valores como `CONTROL_FILES`?

**Ejercicio 4. Buenas prácticas.** Analiza:

a) ¿Por qué conviene fijar solo lo necesario y dejar el resto en sus valores por defecto?
b) ¿Qué revisarías tras una actualización de versión?
c) ¿Cómo harías trazables los cambios permanentes?
d) ¿Qué copia harías antes de un cambio importante y por qué?
e) ¿Por qué no se debe modificar `OPTIMIZER_FEATURES_ENABLE` para resolver el problema de una consulta?
f) ¿Qué utilidad tiene un inventario de parámetros no por defecto por base?

**Ejercicio 5. Comparación.** Compara Oracle y PostgreSQL en:

a) Almacenamiento de los parámetros.
b) Mecanismo de cambio y tipos de cambio.
c) Ámbitos adicionales (PDB, instancia, base, rol, función).
d) Vistas.
e) Parámetros ocultos.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Básicos (DB_NAME, SGA_TARGET), derivados (SESSIONS de PROCESSES), dependientes del SO (DB_WRITER_PROCESSES), variables, ocultos (_), obsoletos. Su valor por defecto se calcula a partir de otros. |
| T2 | Estático: SPFILE y reinicio; inmediato: todas las sesiones al instante; diferido: sesiones nuevas. ISSYS_MODIFIABLE (FALSE/IMMEDIATE/DEFERRED), ISSES_MODIFIABLE. |
| T3 | Solo memoria (se pierde), solo SPFILE (próximo arranque), ambos (por defecto con SPFILE). SPFILE para los estáticos. Con PFILE no son posibles SPFILE ni BOTH. |
| T4 | Comentario guardado en el SPFILE; aplicar a las sesiones nuevas; instancia RAC o todas; eliminar del SPFILE (valor por defecto en el siguiente arranque). |
| T5 | Optimizador de sesión, formato de fechas, current_schema, statistics_level/tracefile_identifier, contenedor, ddl_lock_timeout. Que un fallo del disparador no impida el acceso. |
| T6 | PDB: en el diccionario de la CDB (no en el SPFILE), heredados de la raíz y viajan con la PDB. RAC: entradas SID.param y *.param en el SPFILE compartido. |
| T7 | Formatos y funcionalidades en los archivos; las estructuras escritas con el formato nuevo impiden volver (salvo copia o flashback a un punto previo). Mantener el valor anterior un tiempo tras actualizar y subirlo de forma planificada. |
| T8 | Efectos no documentados y graves (corrupción). X$KSPPI/X$KSPPCV como SYS. |
| T9 | Sesión actual; instancia (sesiones nuevas); contenido del SPFILE. Alert log (cada ALTER SYSTEM y los no por defecto al arrancar), COMMENT, auditoría, AWR. |
| P1 | a) SCOPE=SPFILE y reinicio. b) SCOPE=BOTH. c) SCOPE=MEMORY. d) ALTER SESSION SET nls_date_format. e) ALTER SYSTEM RESET … SCOPE=SPFILE. f) ALTER SYSTEM desde la PDB. g) SID='ERP1'. |
| P2 | a) Estático: SCOPE=SPFILE. b) MEMORY no persiste: BOTH. c) Arrancó con PFILE: crear un SPFILE y arrancar con él. d) Regresión de planes: revertir y probar por sesión. e) Eliminarlo con RESET. f) No es posible: restaurar una copia previa o flashback a un punto de restauración. |
| P3 | a) V$PARAMETER (sesión) frente a V$SYSTEM_PARAMETER (instancia) frente a V$SPPARAMETER. b) Valor por defecto, modificado tras arrancar, ajustado por Oracle. c) Alert log y auditoría (UPDATE_COMMENT). d) V$PARAMETER_VALID_VALUES. e) V$PARAMETER2. |
| P4 | a) Los valores por defecto evolucionan y suelen ser adecuados. b) Obsoletos, desaconsejados y valores sin sentido. c) SCOPE=BOTH con COMMENT. d) Copia del SPFILE o PFILE para volver atrás si no arranca. e) Regresiones en otras consultas. f) Comparar entornos. |
| P5 | a) SPFILE binario/PFILE frente a postgresql.conf y auto.conf. b) ALTER SYSTEM SCOPE (estático, inmediato, diferido…) frente a archivo o ALTER SYSTEM con recarga y contextos. c) PDB, instancia, sesión frente a base, rol, sesión, transacción, función. d) V$PARAMETER/SYSTEM/SPPARAMETER frente a pg_settings/pg_file_settings. e) Sí (_) frente a no. |

# Actividad práctica — Semana 20, Día 4: Redo logs

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S20D4_REDO_LOGS.md`).

1. **Estados de los grupos.** Una consulta a `V$LOG` muestra cuatro grupos con estos estados: `CURRENT`, `ACTIVE`, `INACTIVE` y `UNUSED`. Explica qué significa cada estado, cuál puede eliminarse o recrearse y cuál no, y qué ocurriría si todos los grupos estuvieran en `ACTIVE` o pendientes de archivar en el momento de un cambio de grupo. Explica cuándo escribe LGWR el contenido del *log buffer* y qué ocurre en un cambio de grupo.

2. **Dimensionar el *redo*.** Una base genera 30 cambios de grupo por hora en la hora pico con grupos de 200 MB. Calcula el volumen de *redo* por hora, explica qué problemas causa un cambio de grupo tan frecuente y propone un nuevo tamaño y número de grupos para unos 3 a 4 cambios por hora. Describe el procedimiento para sustituir los grupos por otros mayores en línea, sin parar la base, y en qué orden se eliminan los antiguos.

3. **`ARCHIVELOG`, `NOLOGGING` y `FORCE LOGGING`.** Analiza y decide:
   - a) Una base de producción está en `NOARCHIVELOG`: explica qué no se puede hacer en ese modo y describe cómo activar `ARCHIVELOG`.
   - b) Un equipo hace cargas con `NOLOGGING` para ir más rápido en una base con *standby*: explica el riesgo y qué aporta `FORCE LOGGING`.
   - c) Explica cómo detectarías qué archivos de datos tienen operaciones no registradas desde la última copia.
   - d) Explica para qué sirven los *standby redo logs* y el *logging* suplementario.

4. **Fallos y esperas.** Analiza y propone acción:
   - a) Un miembro de un grupo aparece como `INVALID` y el otro miembro está sano: describe cómo lo recrearías.
   - b) Las sesiones esperan en eventos relacionados con la escritura del *redo* y los `COMMIT` tardan: explica qué medirías y qué causas revisarías.
   - c) Describe cómo calcularías el *redo* generado por día a partir del historial de archivado.
   - d) Compara el *redo* de Oracle con el WAL de PostgreSQL (grupos fijos reutilizados frente a segmentos que se reciclan, archivado, multiplexación).

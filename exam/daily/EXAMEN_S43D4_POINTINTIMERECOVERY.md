# Examen diario — Semana 43, Día 4: Point-in-time recovery

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 43, Día 4: *Point-in-time recovery*), `FUNDAMENTALS/S43D4_POINT_IN_TIME_RECOVERY.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de decisión y ejecución):**
  - Objetivos por tiempo, SCN, secuencia y *restore point*.
  - *Restore points* normales y garantizados.
  - Localización del momento del error.
  - Elección del mecanismo de menor alcance.
  - DBPITR, `RECOVER TABLE`, TSPITR y PITR de una PDB.
  - Flashback Database: funcionamiento, requisitos y límites.
  - *Incarnations* y acciones posteriores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Recuperación de bloques → Semana 43, Día 5.
  - Efectos sobre Data Guard en detalle → Semanas 47 y 48; Data Pump → Semana 64; auditoría → Semanas 65 y 72.
  - PITR de PostgreSQL (Semana 41) y `RECOVER` (Semana 43, Día 3) se dan por conocidos.

---

## Sección teórica

1. ¿Incluye `UNTIL SCN 1000` el cambio con SCN 1000? ¿Y `UNTIL SEQUENCE 1392` el log 1392?

2. Diferencia un *restore point* normal y uno garantizado. ¿Qué riesgo tiene olvidar el segundo?

3. ¿Por qué `SET UNTIL` debe estar en el mismo bloque `RUN` que `RESTORE` y `RECOVER`?

4. ¿Por qué se prefiere el mecanismo de menor alcance posible?

5. ¿Cómo consigue `RECOVER TABLE` recuperar una tabla sin afectar al resto?

6. ¿Por qué Flashback Database no depende del tamaño de la base?

7. Enumera tres situaciones en las que Flashback Database no sirve.

8. ¿Qué significa que un conjunto de tablespaces sea autocontenido?

9. ¿Qué ventaja ofrece abrir en solo lectura antes de `RESETLOGS`?

---

## Sección práctica

**Ejercicio 1. Elegir el mecanismo.** Justifica la opción de menor pérdida:

a) Se actualizó mal el precio de 300 productos hace diez minutos.
b) Se ejecutó `DROP TABLE` hace una hora, sin `PURGE`.
c) Se borró media tabla `PEDIDOS` hace tres días; el undo ya no lo conserva.
d) Un proceso corrompió casi todas las tablas de la aplicación en `PDB_VENTAS`; las demás PDB están bien.
e) Falla una actualización de la aplicación que modificó toda la base; se había creado un punto garantizado.
f) Igual que e), pero no hay Flashback ni punto de restauración.

**Ejercicio 2. Localizar y recuperar.**

```text
VERSIONS_STARTSCN VERSIONS_STARTTIME     V VERSIONS_XID     ID
         92010455 19-DEC-26 09.41.07 AM  D 0A001B00F3A20000 9917301
```

a) ¿Qué información da cada columna?
b) Escribe `RECOVER TABLE` para obtener la tabla anterior al borrado sin sustituir la actual.
c) ¿Qué tablespaces hay que restaurar en la instancia auxiliar? ¿Qué requisito de espacio implica?
d) Escribe la reintroducción de las filas perdidas.
e) ¿Qué otra herramienta usarías si el undo no conservara las versiones?

**Ejercicio 3. Ejecutar una DBPITR.** Hay que devolver toda la base al instante anterior al SCN 92010455.

a) Escribe el procedimiento con comprobación previa.
b) Se restauró sin `SET UNTIL` y aparece `ORA-01152`. Explícalo.
c) En solo lectura ves que faltan datos legítimos de unos minutos después. ¿Qué puedes hacer?
d) ¿Y si el error ya estuviera incluido?
e) Tras abrir con `RESETLOGS`, se decide que el punto correcto era el SCN 92010900 de la historia original. Escribe los pasos.

**Ejercicio 4. Comparar tiempos.** Base de 5 TB; restauración a 800 MB/s y 25 minutos de redo. Con Flashback Database, el proceso tardaría 12 minutos. (1 TB = 1.000.000 MB.)

a) Calcula la duración de la DBPITR.
b) ¿Qué factor domina en cada técnica?
c) `OLDEST_FLASHBACK_TIME` es de hace 20 horas, aunque la retención configurada es de 48. ¿Por qué puede ocurrir?
d) El error fue hace 30 horas. ¿Qué opciones quedan?
e) Con Flashback se ha retrocedido demasiado. ¿Cómo se avanza?

**Ejercicio 5. Preparar y cerrar.**

a) Escribe los pasos antes, durante y después de un despliegue con punto garantizado, con sus dos finales posibles.
b) Tres semanas después, la FRA está llena. ¿Qué compruebas primero?
c) Escribe la recuperación de `PDB_VENTAS` a las 09:40 del 19 de diciembre de 2026.
d) Un compañero usa `SET UNTIL TIME '19/12/26 09:40'`. ¿Qué riesgo hay?
e) El negocio pide "volver a ayer" sin más. Redacta las preguntas que harías antes de actuar.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | No en ambos casos: se detiene antes. |
| T2 | Nombre de un SCN; garantiza los *flashback logs*. Llena la FRA y puede detener la base. |
| T3 | Para restaurar copias anteriores al punto y detenerse en el mismo. |
| T4 | Se pierden menos cambios legítimos y suele haber menos interrupción. |
| T5 | Instancia auxiliar temporal, exportación e importación. |
| T6 | Depende de la cantidad de cambios que hay que deshacer. |
| T7 | Archivo perdido, archivo reducido, archivo de control recreado o punto fuera de la ventana. |
| T8 | Sin dependencias entre objetos de dentro y de fuera. |
| T9 | Comprobar el punto cuando todavía se puede avanzar o repetir. |
| P1 | a) Flashback Query o Table. b) Flashback Drop. c) `RECOVER TABLE`. d) PITR o Flashback de la PDB. e) Flashback Database al punto garantizado. f) DBPITR. |
| P2 | a) SCN y hora, borrado, transacción y fila. b) `RECOVER TABLE … UNTIL SCN 92010455 AUXILIARY DESTINATION … REMAP TABLE …`. c) `SYSTEM`, `SYSAUX`, undo y el de la tabla; espacio para todos. d) `INSERT … SELECT … WHERE NOT EXISTS`. e) LogMiner. |
| P3 | a) `PREVIEW`, montar, `RUN` con `SET UNTIL`, `RESTORE` y `RECOVER`; solo lectura, montar y `RESETLOGS`. b) Se usaron copias posteriores al punto. c) Montar y recuperar hasta un SCN posterior. d) Restaurar de nuevo y elegir un punto anterior. e) Montar, `RESET DATABASE TO INCARNATION` la original, `RUN` con el nuevo SCN y `RESETLOGS`. |
| P4 | a) 6.250 s ≈ 104 min, más 25: unos 129 min. b) Tamaño y redo; cantidad de cambios. c) Es un objetivo: falta espacio en la FRA o hubo más cambios. d) `RECOVER TABLE`, TSPITR o DBPITR. e) `RECOVER DATABASE UNTIL …`, antes de `RESETLOGS`. |
| P5 | a) `CREATE RESTORE POINT … GUARANTEE FLASHBACK DATABASE`; volver y `RESETLOGS`, o `DROP RESTORE POINT`. b) Puntos garantizados en `V$RESTORE_POINT`. c) `CLOSE`, `RUN` con `SET UNTIL TIME "TO_DATE(…)"`, `RESTORE`, `RECOVER` y `OPEN RESETLOGS` de la PDB. d) Depende de `NLS_DATE_FORMAT`: usar `TO_DATE` o SCN. e) Qué falló, desde cuándo, a qué objetos afecta, qué datos posteriores son válidos, tiempo admisible y quién autoriza la pérdida. |

# Examen diario — Semana 42, Día 4: Archivelog

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 42, Día 4: *Archivelog*), `FUNDAMENTALS/S42D4_ARCHIVELOG.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de administración profesional):**
  - Estados de los grupos y cambio de log.
  - NOARCHIVELOG frente a ARCHIVELOG; activación.
  - Destinos obligatorios y opcionales; FRA.
  - Bloqueo por archivado y liberación segura de espacio.
  - `NOLOGGING` y `FORCE LOGGING`.
  - Gestión de *archived logs* con RMAN.
  - Dimensionamiento, multiplexación, huecos y supervisión.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Catálogo → Semana 42, Día 5; recuperación incompleta e *incarnations* → Semana 43.
  - Transporte de redo a una base en espera → Semana 47; *threads* en RAC → Semana 49.
  - Generación de redo (Semana 33) y RMAN (Semana 42, Días 1 a 3) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre los estados `CURRENT`, `ACTIVE` e `INACTIVE`?

2. ¿Qué dos condiciones debe cumplir un grupo para reutilizarse en modo ARCHIVELOG?

3. ¿Qué puede y qué no puede recuperar una base en NOARCHIVELOG tras una caída de la instancia? ¿Y tras perder un disco?

4. ¿Por qué hay que hacer una copia completa inmediatamente después de activar ARCHIVELOG?

5. Diferencia un destino `MANDATORY` y uno `OPTIONAL`. ¿Qué papel tiene `LOG_ARCHIVE_MIN_SUCCEED_DEST`?

6. ¿Por qué `LOG_ARCHIVE_FORMAT` debe incluir `%t`, `%s` y `%r`?

7. ¿Qué ocurre con los bloques cargados con `NOLOGGING` si se restaura una copia anterior y se aplica el redo?

8. ¿Por qué hay que multiplexar los *online redo logs*, si ya se archivan?

9. ¿Por qué no se deben borrar *archived logs* con comandos del sistema operativo?

---

## Sección práctica

**Ejercicio 1. Activar el modo.** Una base de instancia única está en NOARCHIVELOG.

a) Escribe la secuencia completa, con una FRA de 500 GB en `+RECO` y registro forzado.
b) ¿En qué orden se definen los dos parámetros de la FRA?
c) ¿Qué copia haces al terminar?
d) Escribe dos comprobaciones.
e) La base es un CDB con cuatro PDB. ¿Se puede activar solo para una?

**Ejercicio 2. Interpretar los grupos.**

```text
GROUP# SEQUENCE#   MB MEMBERS ARC STATUS
     1      1386 2048       1 YES INACTIVE
     2      1387 2048       1 NO  ACTIVE
     3      1388 2048       1 NO  CURRENT
```

a) Explica la situación del grupo 2.
b) ¿Qué grupo se usará en el próximo cambio? ¿Y en el siguiente? ¿Qué puede ocurrir?
c) ¿Qué evento de espera verán las sesiones?
d) Señala un defecto de diseño visible y su consecuencia.
e) Escribe la consulta para saber por qué no se archiva.

**Ejercicio 3. Resolver un bloqueo.** La FRA tiene una cuota de 500 GB y 400 GB ocupados, sin espacio recuperable. A las 08:00 dejan de funcionar las copias de *archived logs*. Se generan 25 GB de redo por hora.

a) ¿A qué hora se llenará?
b) ¿Qué verán los usuarios y qué aparecerá en el *alert log*?
c) Ordena las acciones y escribe los comandos.
d) El grupo de discos tiene 300 GB libres. ¿Qué medida rápida existe? ¿Es definitiva?
e) Un operador borró con `rm` 60 *archived logs* sin respaldar. ¿Qué has perdido y qué ejecutas?
f) Propón dos alertas que lo habrían evitado.

**Ejercicio 4. Dimensionar el redo.** En el pico se generan 48 GB por hora, con cuatro grupos de 2 GB.

a) Calcula los cambios de log por hora.
b) ¿Qué tamaño daría cuatro cambios por hora?
c) Aparece `log file switch (checkpoint incomplete)`. ¿Qué significa y qué opciones hay?
d) Si el archivado se detiene, ¿cuántos minutos aguanta la base con la configuración actual, aproximadamente?
e) ¿Qué riesgo añade un grupo muy grande y qué parámetro lo limita?

**Ejercicio 5. Evaluar la capacidad de recuperación.**

a) La copia base incluye desde la secuencia 1201. Existen de la 1202 a la 1388, excepto la 1350, además del *online redo* con la 1389. ¿Hasta dónde se puede recuperar?
b) ¿Qué harías en cuanto detectas ese hueco, si la base sigue funcionando?
c) `REPORT UNRECOVERABLE` muestra el archivo 7. Explica la causa y las dos soluciones.
d) El segundo destino, opcional, lleva tres semanas en `ERROR`. ¿Por qué nadie lo notó y qué riesgo había?
e) Se pierden todos los miembros del grupo `CURRENT`. ¿Qué se pierde?
f) Escribe la política para que solo se puedan borrar *archived logs* copiados dos veces en cinta.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | En uso; necesario aún para recuperar la instancia; ya no necesario. |
| T2 | Estar archivado y haber completado su *checkpoint*. |
| T3 | Se recupera de la caída con el *online redo*; tras perder un disco, solo vuelve a la última copia consistente. |
| T4 | Para tener un punto de partida al que aplicar los *archived logs* nuevos. |
| T5 | El primero impide reutilizar el grupo si falla; el mínimo exige destinos locales con éxito. |
| T6 | Nombres únicos entre *threads*, secuencias e *incarnations*. |
| T7 | Quedan inutilizables: su contenido no está en el redo. |
| T8 | El grupo actual aún no está archivado y RMAN no lo copia. |
| T9 | Rompen la recuperación si no hay copia y dejan el repositorio desactualizado. |
| P1 | a) Tamaño y destino, `SHUTDOWN IMMEDIATE`, `STARTUP MOUNT`, `ARCHIVELOG`, `FORCE LOGGING` y `OPEN`. b) Primero el tamaño. c) Nivel 0 con *archived logs*. d) `V$DATABASE` y forzar un cambio de log y ver `V$ARCHIVED_LOG`. e) No: es del CDB. |
| P2 | a) Lleno, sin archivar y todavía necesario. b) El 1; después, el 2: si sigue sin archivar, LGWR espera y la base se detiene. c) `log file switch (archiving needed)`. d) Un solo miembro por grupo: perder un disco puede perder datos. e) `V$ARCHIVE_DEST_STATUS`, con `STATUS` y `ERROR`. |
| P3 | a) A las 12:00. b) Sesiones detenidas y `ORA-00257`; `ORA-19809` y errores de archivado. c) Copiar a cinta, borrar los copiados, borrar obsoletos y verificar. d) Ampliar la cuota; no: falta la causa. e) La continuidad: `CROSSCHECK`, `DELETE EXPIRED` y copia nueva inmediata. f) Uso no recuperable de la FRA; antigüedad de la última copia de *archived logs*. |
| P4 | a) 24. b) 12 GB. c) El siguiente grupo aún no ha terminado su *checkpoint*: grupos más grandes o más numerosos, o mejor escritura. d) Entre 6 y 8 GB, según lo lleno que esté el actual: unos 7,5 a 10 min. e) Más redo sin archivar: `ARCHIVE_LAG_TARGET`. |
| P5 | a) Hasta el final de la 1349, con apertura `RESETLOGS`. b) Una copia nueva, completa o incremental suficiente, para no depender de la 1350. c) Operación `NOLOGGING`: copiar el archivo y activar `FORCE LOGGING`. d) Al ser opcional no detiene la base: solo existía una copia. e) Las transacciones cuyo redo solo estaba ahí, salvo que haya una base en espera sincronizada. f) `CONFIGURE ARCHIVELOG DELETION POLICY TO BACKED UP 2 TIMES TO DEVICE TYPE SBT`. |

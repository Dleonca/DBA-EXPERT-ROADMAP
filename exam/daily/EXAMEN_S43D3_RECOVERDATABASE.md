# Examen diario — Semana 43, Día 3: Recover database

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 43, Día 3: *Recover database*), `FUNDAMENTALS/S43D3_RECOVER_DATABASE.md`.
- **Motores involucrados:** Oracle Database.
- **Temas incluidos (nivel de ejecución profesional):**
  - Requisitos de la recuperación completa.
  - Incrementales antes que redo; paralelismo.
  - Consistencia de los archivos restaurados.
  - Secuencia interna de `RECOVER DATABASE`.
  - Errores típicos y su acción.
  - Huecos de redo y uso de incrementales para saltarlos.
  - NOARCHIVELOG, recuperación de prueba, progreso y pasos posteriores.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Recuperación intencionada a un punto anterior → Semana 43, Día 4; bloques → Día 5.
  - Recuperación en una base en espera → Semana 47.
  - Diagnóstico y `RESTORE` (Semana 43, Días 1 y 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué tres condiciones permiten una recuperación completa sin `RESETLOGS`?

2. ¿Por qué aplicar una incremental suele ser más rápido que aplicar el redo del mismo periodo?

3. ¿Por qué un archivo de datos aislado siempre se recupera por completo?

4. ¿Qué significa que un archivo esté *fuzzy* y cuánto redo mínimo necesita?

5. ¿Qué ocurre con las transacciones abiertas en el punto final de la recuperación?

6. ¿Qué diferencia hay entre `RECOVER` en RMAN y en SQL*Plus?

7. ¿Qué hace `RECOVER DATABASE TEST` y qué estado deja?

8. ¿Qué hace `RECOVER DATABASE NOREDO` y cuándo se usa?

9. ¿Por qué hay que hacer una copia completa tras abrir con `RESETLOGS`?

---

## Sección práctica

**Ejercicio 1. Reconstruir la secuencia.** Nivel 0 el domingo y nivel 1 diferencial de lunes a sábado, siempre a las 01:00. El jueves a las 15:00 se pierden los archivos de datos; el archivo de control y el redo están intactos.

a) ¿Qué restaura `RESTORE DATABASE`?
b) ¿Qué aplica `RECOVER DATABASE`, en orden?
c) ¿Cuántas horas de redo aplica? ¿Y si no existieran incrementales?
d) ¿Cómo cambia b) si las incrementales fueran acumulativas?
e) ¿Cómo abres la base y qué datos se pierden?

**Ejercicio 2. Identificar errores.** Explica el significado y la acción:

a) `ORA-01113: file 7 needs media recovery`.
b) `ORA-01194: file 5 needs more recovery to be consistent`.
c) `ORA-01152: file 3 was not restored from a sufficiently old backup`.
d) `RMAN-06054: media recovery requesting unknown archived log for thread 1 with sequence 1408`, tras perder el *online redo*.
e) `ORA-01589: must use RESETLOGS or NORESETLOGS option for database open`.
f) `ORA-00308: cannot open archived log …`, usando SQL*Plus.

**Ejercicio 3. Resolver un hueco.** La copia de nivel 0 es del domingo. Falta la secuencia 1392, generada el miércoles a las 08:00. Hay *archived logs* hasta la 1450, del viernes. No existe otra copia de la 1392.

a) Sin incrementales, ¿hasta dónde puedes recuperar? ¿Cómo abres?
b) ¿Dónde buscarías la 1392 antes de rendirte?
c) Existe una incremental de nivel 1 del jueves a la 01:00 que parte del nivel 0. ¿Cambia el resultado? Explica por qué.
d) ¿Y si el log perdido fuera del jueves a las 10:00, sin incrementales posteriores?
e) ¿Qué enseña este caso sobre la función de las incrementales?

**Ejercicio 4. Estimar el progreso.**

```text
Log Files            Files         37 de 84
Redo Applied         Megabytes  18602
Average Apply Rate   KB/sec     87102
Elapsed Time         Seconds      219
```

a) ¿Qué porcentaje de *archived logs* se ha aplicado?
b) Estima el redo restante, suponiendo logs de tamaño similar.
c) Estima el tiempo restante.
d) ¿Qué factores pueden invalidar la estimación?
e) Los logs están en cinta y solo hay 100 GB libres. Escribe el bloque adecuado.

**Ejercicio 5. Decidir en casos especiales.**

a) Base en NOARCHIVELOG, con nivel 0 consistente del domingo e incremental consistente del miércoles. Se pierde un disco el viernes. Escribe los pasos e indica la pérdida.
b) Un archivo de datos creado el martes no está en ninguna copia. ¿Qué hace RMAN?
c) Durante la recuperación del tablespace `VENTAS`, los usuarios siguen trabajando en otros. ¿Hasta qué SCN debe llegar?
d) Tienes dudas sobre la integridad del redo antes de una recuperación crítica. ¿Qué ejecutas?
e) Redacta la lista de comprobaciones antes de devolver el servicio, en una recuperación completa y en una incompleta.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Todo el redo desde la copia, *online redo* intacto y archivo de control actual. |
| T2 | Lleva la versión final de cada bloque; el redo repite cada cambio. |
| T3 | Debe alcanzar el SCN del resto de la base. |
| T4 | Contiene bloques de momentos distintos; hasta el final de la copia de ese archivo. |
| T5 | Sus cambios se rehacen y se deshacen con undo tras abrir. |
| T6 | RMAN aplica incrementales y restaura logs; SQL*Plus solo aplica redo accesible en disco. |
| T7 | Aplica el redo en memoria para detectar problemas; no modifica los archivos. |
| T8 | Aplica solo incrementales; en NOARCHIVELOG o sin redo disponible. |
| T9 | Es una *incarnation* nueva: conviene un punto de partida directo y sencillo. |
| P1 | a) El nivel 0 del domingo. b) Lunes, martes, miércoles y jueves; después, *archived logs* y *online redo*. c) 14; 110. d) Solo la acumulativa del jueves. e) `OPEN`; nada. |
| P2 | a) Archivo atrasado: `RECOVER`. b) Se detuvo antes de la consistencia: más redo o una copia anterior. c) El archivo es posterior al punto pedido: restaurar uno más antiguo. d) Final esperado: `OPEN RESETLOGS`. e) Hay archivo de control de copia o recuperación incompleta: `OPEN RESETLOGS`. f) No está en disco: restaurarlo o usar RMAN. |
| P3 | a) Hasta el final de la 1391; `RESETLOGS`. b) Segundo destino, copias múltiples, cinta o base en espera. c) Sí: lleva los bloques más allá del hueco y permite seguir con los logs hasta el final. d) No ayuda: ninguna incremental cubre ese hueco y la recuperación termina en el log anterior. e) También protegen frente a la pérdida de *archived logs*. |
| P4 | a) 44 %. b) 47 × 503 ≈ 23.600 MB. c) Unos 278 s: menos de 5 minutos. d) Tamaños distintos, cambios dispersos, E/S o restauración desde cinta. e) `SET ARCHIVELOG DESTINATION` y `RECOVER DATABASE DELETE ARCHIVELOG MAXSIZE …`, por debajo de 100 GB. |
| P5 | a) Restaurar archivo de control y datos, `RECOVER DATABASE NOREDO` y `RESETLOGS`; todo desde el miércoles. b) Lo recrea y aplica el redo desde su creación, si existe completo. c) Al actual de la base, que sigue avanzando. d) `RECOVER DATABASE TEST`. e) *Alert log*, corrupción, datos y aplicación; además, en la incompleta, copia completa y comunicación de la pérdida. |

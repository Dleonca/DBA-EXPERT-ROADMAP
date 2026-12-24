# Examen diario — Semana 33, Día 2: Redo internals

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 33, Día 2: *Redo internals*), `FUNDAMENTALS/S33D2_REDO_INTERNALS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Registro de *redo* y vectores de cambio.
  - SCN y RBA; cabecera de los archivos de *redo*.
  - Operaciones `NOLOGGING` y su efecto en la recuperación.
  - *Checkpoint* incremental y `FAST_START_MTTR_TARGET`.
  - Fases de la recuperación de la instancia.
  - Recuperación de medios y de bloques (visión general); LogMiner.
  - Reducción del *redo*.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Lectura consistente → Semana 33, Día 3; bloqueos → Día 4; esperas → Día 5.
  - Copias y restauración con RMAN → Semana 42; recuperación práctica → Semana 43.
  - Data Guard → Semanas 47 y 48.
  - *Redo buffer* y LGWR (Semana 31, Día 4) y grupos de *redo* (Semana 20, Día 4) se dan por conocidos.
  - No se exige memorizar los códigos de capa y operación.

---

## Sección teórica

1. ¿Qué es un vector de cambio y por qué incluye la versión esperada del bloque?

2. ¿Por qué el *undo* genera *redo*? ¿Qué ocurriría en una recuperación si no fuese así?

3. Diferencia SCN y RBA. ¿Para qué se usa cada uno?

4. ¿Qué *redo* genera una operación `NOLOGGING` y qué consecuencia tiene tras restaurar una copia anterior?

5. ¿Qué son la RBA baja y la RBA alta de un búfer? ¿Cuál determina la posición del *checkpoint*?

6. ¿Cómo influye `FAST_START_MTTR_TARGET` en el funcionamiento normal y en la recuperación?

7. Describe las dos fases de la recuperación de la instancia. ¿En qué momento se abre la base?

8. ¿Qué diferencia hay entre recuperación de instancia, de medios y de bloques?

9. ¿Qué hace LogMiner, qué requisito previo tiene y en qué casos ayuda?

---

## Sección práctica

**Ejercicio 1. Contar vectores.** Una tabla tiene 5 índices. Se ejecutan estas sentencias, cada una sobre una fila y en su propia transacción:

a) `UPDATE` de una columna no indexada. Enumera los tipos de cambio registrados.
b) `UPDATE` de una columna presente en dos índices.
c) `INSERT` de una fila.
d) `UPDATE t SET estado = estado WHERE id = 7`. ¿Genera *redo*?
e) Tres de los índices no se usan. ¿Qué operaciones se beneficiarían al eliminarlos?

**Ejercicio 2. Leer un volcado.**

```text
REDO RECORD - Thread:1 RBA: 0x00ac2b.0000a1b2.0010 LEN: 0x01f4
SCN: 0x0000000005409e2e
CHANGE #1 ... CLS:31 AFN:5 ... OP:5.2    slt: 0x000c sqn: 0x00000fb5
CHANGE #2 ... CLS:32 AFN:5 ... OP:5.1
CHANGE #3 ... CLS:1  AFN:7 ... OBJ:88211 OP:11.5   itl: 2
```

Con la ayuda del material sobre capas, responde:

a) ¿Cuántos vectores hay y qué representa cada uno?
b) ¿Qué operación ejecutó el usuario?
c) Convierte a decimal el *slot* y la secuencia.
d) ¿Qué indica el primer componente de la RBA?
e) ¿Cómo averiguarías el nombre de la tabla afectada?
f) ¿Está confirmada la transacción según este registro?

**Ejercicio 3. Seguir una recuperación.** Al caer la instancia: posición del *checkpoint* en el SCN 1000; el *redo* termina en 1500. T1 modificó el bloque A en 900 y 1100 y confirmó en 1200. T2 modificó el bloque B en 1300 y no confirmó. En disco, A tiene la versión de 1100 y B, la de 1250.

a) ¿Desde qué SCN se lee el *redo*?
b) ¿Qué cambios se aplican a A y cuáles se omiten? ¿Por qué?
c) ¿Qué ocurre con el cambio de T2 en el *roll forward*?
d) ¿Cuándo se deshace y quién lo hace?
e) Una sesión necesita el bloque B justo después de abrir. ¿Qué sucede?

**Ejercicio 4. Ajustar la recuperación.** El negocio exige recuperar la instancia en menos de 60 segundos. `V$INSTANCE_RECOVERY` muestra `TARGET_MTTR = 60` y `ESTIMATED_MTTR = 145`.

a) Interpreta los valores.
b) Da dos causas posibles de que no se cumpla el objetivo.
c) ¿Qué coste tiene reducir aún más el parámetro?
d) ¿Incluye este tiempo la reversión de una transacción de tres horas? ¿Qué verán los usuarios?
e) ¿Garantiza el parámetro un RTO de 60 segundos para el servicio?

**Ejercicio 5. Decidir.** Argumenta:

a) Cargar cada noche 200 GB con `NOLOGGING` en una base con *standby*.
b) La misma carga en una base de pruebas que se regenera a diario.
c) Tras una restauración aparece `ORA-26040` en una tabla. ¿Qué ocurrió y qué opciones hay?
d) Alguien borró 300 filas ayer y no hay auditoría. ¿Sirve LogMiner? ¿Qué necesitas?
e) Falta un archivo archivado intermedio. ¿Hasta dónde se puede recuperar?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Cambio atómico sobre un bloque. La versión permite aplicarlo solo una vez y en orden. |
| T2 | El *undo* son bloques que también deben recuperarse. Sin ello no podrían revertirse las transacciones sin confirmar. |
| T3 | Reloj lógico frente a posición física: orden y visibilidad, y localización en los archivos. |
| T4 | Diccionario, espacio y marca de invalidación. Los bloques quedan lógicamente corruptos (`ORA-01578` y `ORA-26040`). |
| T5 | Primer y último cambio desde que se ensució. La baja del búfer sucio más antiguo. |
| T6 | Más escrituras continuas de DBWn a cambio de menos *redo* que aplicar. |
| T7 | *Roll forward* (también del *undo*) y *roll back*. Se abre entre ambas: la reversión continúa en segundo plano. |
| T8 | Tras una caída, con el *redo* en línea; tras restaurar una copia, con archivados; solo los bloques dañados, con el archivo en línea. |
| T9 | Reconstruye SQL y su inverso desde el *redo*. *Logging* suplementario. Investigar cambios o recuperar datos. |
| P1 | a) Inicio de transacción, *undo*, fila y confirmación. b) Lo anterior más, por cada uno de los dos índices, borrado de la entrada antigua e inserción de la nueva, con su *undo*. c) Fila y cinco índices, cada uno con su *undo*. d) Sí: se registra aunque el valor no cambie. e) `INSERT` y `DELETE` siempre; `UPDATE` solo si toca sus columnas. |
| P2 | a) Tres: cabecera de *undo*, registro de *undo* y fila. b) `UPDATE` de una fila (primer cambio de la transacción). c) 12 y 4021. d) Secuencia del archivo de *redo* (0xac2b = 44075). e) `DBA_OBJECTS` con el objeto 88211 (en general, `data_object_id`). f) No: faltaría el vector de confirmación. |
| P3 | a) 1000. b) El de 900 es anterior al *checkpoint* y el de 1100 ya está en disco: ninguno se aplica. c) Se aplica a B y también se reconstruye su *undo*. d) Tras abrir, en segundo plano (SMON y procesos paralelos). e) Se revierte lo necesario bajo demanda. |
| P4 | a) Objetivo de 60 s, estimación actual de 145 s. b) E/S de escritura insuficiente; ráfaga de cambios; *redo* mal dimensionado. c) Más escrituras y menos agrupación de cambios. d) No: la base abre, pero las filas afectadas exigen esperar o revertir. e) No: faltan detección, arranque y reconexión, entre otros. |
| P5 | a) No: la *standby* tendría bloques inutilizables; `FORCE LOGGING`. b) Aceptable. c) Carga sin registro posterior a la copia: recargar los datos o usar una copia posterior; copiar siempre tras cargar. d) Sí, con *redo* disponible y *logging* suplementario previo; valorar antes Flashback Query. e) Hasta el último cambio anterior al hueco. |

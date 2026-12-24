# Examen diario — Semana 33, Día 3: Consistencia de lectura

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 33, Día 3: *Consistencia de lectura*), `FUNDAMENTALS/S33D3_CONSISTENCIA_LECTURA.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - El SCN de la consulta y la regla de visibilidad.
  - Algoritmo de lectura consistente por bloque.
  - *Slot* reutilizado y cota superior del SCN.
  - Variantes de `ORA-01555` y su prevención.
  - Modo consistente frente a modo actual; estadísticas.
  - `SERIALIZABLE`, `READ ONLY` y `ORA-08177`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Enqueues* y deadlocks → Semana 33, Día 4; *latches* y esperas → Día 5.
  - Flashback en recuperación → Semana 43; Active Data Guard → Semana 48; Cache Fusion y RAC → Semana 49.
  - Estructuras del *undo* (Semana 33, Día 1), clones CR (Semana 31, Día 2) y niveles de aislamiento (Semana 11, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Cuándo se fija el SCN de una consulta en `READ COMMITTED` y en `SERIALIZABLE`? Enuncia la regla de visibilidad.

2. Describe el algoritmo de lectura consistente de un bloque.

3. ¿Por qué el coste depende de cuántas veces se modificó el bloque y no solo de cuántos bloques se leen?

4. ¿Qué problema plantea un *slot* reutilizado y cómo intenta Oracle resolverlo?

5. ¿Cómo puede aparecer `ORA-01555` en una tabla que nadie modifica desde ayer?

6. ¿Por qué el texto "rollback segment too small" es engañoso?

7. Explica el patrón *fetch across commit* y por qué el proceso se perjudica a sí mismo.

8. ¿Por qué el `SERIALIZABLE` de Oracle no equivale al de PostgreSQL?

9. Ante una consulta muy larga, ¿qué precio paga cada motor: Oracle y PostgreSQL?

---

## Sección práctica

**Ejercicio 1. Aplicar la visibilidad.** Una consulta empieza con SCN = 5000. El bloque B contiene cuatro filas modificadas por:

| Fila | Transacción | Estado |
| --- | --- | --- |
| 1 | T1 | Confirmada en SCN 4800 |
| 2 | T2 | Activa |
| 3 | T3 | Confirmada en SCN 5200 |
| 4 | T4 | Confirmada en SCN 4990, ITL sin limpiar |

a) ¿Qué versión ve la consulta de cada fila?
b) ¿Hace falta un clon? ¿Qué *undo* se aplica?
c) ¿Qué ocurre con la ITL de T4?
d) Otra consulta con SCN = 5300 lee el bloque después. ¿Qué cambia?
e) ¿Qué vería la propia sesión de T2 al consultar la fila 2?

**Ejercicio 2. Calcular la reconstrucción.** Un informe de 40 minutos recorre 2 millones de bloques. El 10 % se ha modificado 3 veces desde su inicio y 50 bloques calientes, 20.000 veces cada uno.

a) ¿Cuántos registros de *undo* se aplican en cada grupo?
b) ¿Qué grupo pesa más por bloque y qué efecto tiene?
c) ¿Qué estadísticas de sesión lo confirmarían?
d) ¿Qué lecturas físicas aparecerían y sobre qué objetos?
e) ¿Mejoraría empezar el informe a otra hora aunque el volumen de datos fuera el mismo?

**Ejercicio 3. Identificar la variante.** Para cada `ORA-01555`, indica la variante y la solución:

a) `UNDO_RETENTION = 900`; la consulta llevaba 48 minutos sobre una tabla muy activa.
b) Primera lectura, dos días después, de una tabla cargada en una sola transacción; el *undo* parece suficiente para la duración de la consulta.
c) Un bloque PL/SQL recorre `pedidos` con un cursor, actualiza cada fila y confirma cada 100.
d) Falla solo al leer una columna `BLOB` que se reemplaza a menudo.
e) ¿Qué dato del registro de alertas y qué vista consultarías primero en todos los casos?

**Ejercicio 4. Reescribir el proceso.** El proceso del apartado 3c trata 3 millones de filas y debe poder reanudarse.

a) Explica por qué falla a mitad y no al principio.
b) ¿Bastaría con aumentar la retención?
c) Propón una versión con una sola sentencia y sus inconvenientes.
d) Propón una versión por rangos de clave, con confirmaciones y reanudable.
e) ¿Por qué tu versión evita el error?

**Ejercicio 5. Transacciones serializables.** Un proceso de cierre usa `SERIALIZABLE`. A veces falla con `ORA-08177`.

a) Explica una secuencia que lo provoque.
b) ¿Qué debe hacer la aplicación?
c) Aparece también en tablas pequeñas con muchas sesiones por bloque, sin conflicto real de filas. ¿Qué revisarías?
d) El proceso solo lee. ¿Qué modo es preferible y por qué?
e) Dos médicos de guardia se dan de baja a la vez, cada uno tras comprobar que queda otro. ¿Lo impide el `SERIALIZABLE` de Oracle? Propón una solución.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Al ejecutar cada sentencia; al iniciar la transacción. Visible si confirmó con SCN menor o igual, o si es un cambio propio. |
| T2 | Bloque actual → ITL → estado de cada transacción → si algo no es visible, clonar y aplicar *undo* → leer. |
| T3 | Hay que aplicar un registro por cada cambio posterior al SCN de la consulta. |
| T4 | Se sabe que confirmó, no cuándo. Lectura consistente de la tabla de transacciones o una cota superior. |
| T5 | Bloques sin limpiar cuya transacción ya no puede fecharse porque se sobrescribió el *undo* de la tabla de transacciones. |
| T6 | Mensaje histórico: la causa suele ser la retención o el tamaño del tablespace, o el patrón de la aplicación. |
| T7 | Mantiene un cursor abierto mientras sus confirmaciones permiten reutilizar el *undo* que ese cursor necesita. |
| T8 | Es aislamiento de instantánea: no detecta la escritura sesgada. |
| T9 | Puede fallar por falta de *undo* y consume CPU; retiene versiones y genera hinchazón. |
| P1 | a) 1: nueva; 2: anterior; 3: anterior; 4: nueva. b) Sí: se deshacen T2 y T3. c) Se limpia con su SCN. d) Ve también el cambio de T3 (confirmado en 5200); solo deshace T2 si sigue activa. e) Su propio cambio. |
| P2 | a) 200.000 bloques × 3 = 600.000; 50 × 20.000 = 1.000.000. b) Los calientes: cada uno exige miles de aplicaciones y puede detener el avance. c) `CR blocks created`, `consistent changes`, `data blocks consistent reads - undo records applied`. d) `db file sequential read` sobre segmentos de *undo*. e) Sí: menos cambios que reconstruir. |
| P3 | a) Clásica: retención y tamaño adecuados. b) Limpieza diferida: recorrer la tabla tras la carga. c) *Fetch across commit*: cambiar el patrón. d) LOB: retención de su segmento. e) `SQL ID`, duración y SCN; `V$UNDOSTAT`. |
| P4 | a) Al principio el *undo* aún existe; con el avance se sobrescribe. b) Lo retrasa: depende de la duración y la carga. c) `UPDATE` único: coherente, pero con mucho *undo*, bloqueos largos y sin reanudación parcial. d) Rango de claves, `UPDATE`, registro del avance en una tabla de control y `COMMIT`, en la misma transacción. e) Cada lote usa una consulta nueva y breve, sin cursor abierto. |
| P5 | a) Otra transacción confirma un cambio en una fila después de su SCN y el proceso intenta modificarla. b) Revertir y reintentar la transacción completa. c) ITL insuficiente: `INITRANS`. d) `READ ONLY`: SCN fijo sin `ORA-08177`. e) No: modifican filas distintas; bloquear explícitamente una fila común o las filas leídas con `FOR UPDATE`. |

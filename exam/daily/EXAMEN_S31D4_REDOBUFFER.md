# Examen diario — Semana 31, Día 4: Redo buffer

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 31, Día 4: *Redo buffer*), `FUNDAMENTALS/S31D4_REDO_BUFFER.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Estructura circular, hebras públicas y privadas, *In-Memory Undo*.
  - Camino de una entrada de *redo* y sus *latches*.
  - Disparadores de escritura de LGWR; confirmación agrupada.
  - LGWR escalable y sincronización adaptativa.
  - Dimensionamiento de `LOG_BUFFER`; estadísticas de *redo*.
  - Modos de confirmación y sus riesgos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - PGA → Semana 31, Día 5.
  - Vectores de cambio, *undo* y *redo* internos, *latches* en detalle → Semana 33.
  - Benchmarking de almacenamiento → Semana 38.
  - Recuperación → Semana 43; transporte de *redo* de Data Guard → Semana 47.
  - Grupos, miembros y cambio de grupo (Semana 20, Día 4) se dan por conocidos.

---

## Sección teórica

1. ¿Por qué el *redo buffer* es circular y cuándo queda libre su espacio?

2. ¿Qué ventaja aportan varias hebras públicas?

3. Distingue los *latches* `redo allocation` y `redo copy`. ¿Por qué se copia fuera del primero?

4. ¿Qué son las hebras privadas y el *In-Memory Undo*, y a qué cargas benefician?

5. Enumera los disparadores de escritura de LGWR. ¿Por qué escribe antes de que DBWn escriba un bloque?

6. Explica la confirmación agrupada. ¿Por qué mejora con la concurrencia?

7. Compara el despertar explícito y el sondeo. ¿Cuándo elige Oracle cada uno?

8. ¿Por qué aumentar `LOG_BUFFER` puede no resolver `log buffer space`?

9. ¿Qué riesgo tiene `COMMIT_WAIT = NOWAIT` y qué optimización similar aplica PL/SQL por su cuenta?

---

## Sección práctica

**Ejercicio 1. Interpretar la confirmación.** En hora punta: 12.000 confirmaciones por segundo, 900 bytes de *redo* por transacción, `redo wastage` equivalente al 35 % de `redo size`, `log file sync` medio de 1,8 ms y `log file parallel write` medio de 0,4 ms.

a) Calcula los MB por segundo de *redo* generado.
b) ¿Qué indica el desperdicio del 35 %?
c) ¿Es lento el almacenamiento? ¿Dónde se van los 1,4 ms restantes?
d) ¿Mejoraría mucho con discos el doble de rápidos? Cuantifícalo de forma aproximada.
e) ¿Cuál es la medida con más impacto?

**Ejercicio 2. Medir el efecto de los lotes.** Un proceso inserta 100.000 filas desde un cliente, confirmando cada una, con una latencia de `log file sync` de 1,8 ms.

a) ¿Cuánto tiempo pasa esperando confirmaciones?
b) ¿Y si confirma cada 500 filas?
c) ¿Qué debe prever la aplicación al trabajar por lotes si falla a mitad?
d) El mismo bucle, dentro de un bloque PL/SQL con `COMMIT` en cada iteración, casi no muestra `log file sync`. ¿Por qué? ¿Qué implica para la durabilidad de los pasos intermedios?
e) ¿Por qué confirmar una sola vez los 100.000 tampoco es siempre lo mejor?

**Ejercicio 3. Distinguir causas.** Para cada combinación, indica la causa y la acción:

| Caso | `log file sync` | `log file parallel write` | Otros datos |
| --- | --- | --- | --- |
| A | 22 ms | 20 ms | Pocas confirmaciones |
| B | 15 ms | 0,5 ms | CPU al 98 % |
| C | 1 ms | 0,6 ms | `log buffer space` en ráfagas de 2 s durante cargas |
| D | 30 ms | 28 ms | `log buffer space` continuo |
| E | 2 ms | 0,5 ms | `latch: redo allocation` alto |

a) Resuelve los cinco casos.
b) ¿En cuál tiene sentido aumentar `LOG_BUFFER` y qué exige?
c) ¿En cuál lo empeoraría o sería inútil?

**Ejercicio 4. Seguir una transacción.** Ordena y explica los pasos de una actualización pequeña confirmada: aplicar el cambio al bloque, reservar espacio en la hebra, construir los vectores, escribir en los miembros, copiar al búfer, registrar la confirmación, avisar a LGWR, recibir `Commit complete`.

a) Escribe el orden correcto con una hebra pública.
b) ¿Qué cambia si se usa una hebra privada?
c) ¿En qué paso queda garantizada la durabilidad?
d) ¿Se ha escrito el bloque de datos en disco al confirmar?
e) ¿Qué estadísticas aumentan en la sesión?

**Ejercicio 5. Valorar decisiones.** Argumenta:

a) "Usemos `COMMIT_WAIT = NOWAIT` en toda la instancia para eliminar `log file sync`."
b) "Pongamos los *redo* en el mismo volumen que los datos, que es más grande."
c) "Un `LOG_BUFFER` de 2 GB acelerará las confirmaciones."
d) "Eliminar cinco índices sin uso reducirá el *redo*."
e) ¿Cómo medirías en una prueba el *redo* que genera una sentencia concreta?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El *redo* solo se necesita en memoria hasta que LGWR lo escribe: entonces el espacio se reutiliza. |
| T2 | Cada una tiene su *latch* de asignación: varias sesiones reservan espacio a la vez. |
| T3 | Reservar es brevísimo y serializado; copiar se hace en paralelo. LGWR espera las copias en curso del tramo. |
| T4 | Zonas propias de la transacción para generar *redo* y *undo* sin *latch* en cada cambio, volcadas al confirmar. OLTP con transacciones cortas. |
| T5 | Confirmación, cada 3 s, un tercio lleno o 1 MB, antes de DBWn y cambio de grupo. El registro debe preceder al dato para poder recuperar. |
| T6 | Una escritura incluye el *redo* de varias transacciones que esperaban; a más concurrencia, más confirmaciones por escritura. |
| T7 | Menor latencia, pero más trabajo de LGWR, frente a comprobación periódica. Se adapta a la latencia y a la carga. |
| T8 | Si LGWR escribe más despacio de lo que se genera, solo retrasa el llenado. |
| T9 | Perder transacciones que se dieron por confirmadas. PL/SQL solo espera la última antes de devolver el control. |
| P1 | a) ≈ 10,8 MB/s (10,3 MiB/s), sin el desperdicio. b) Bloques casi vacíos por confirmaciones diminutas. c) No: CPU, planificación, notificación y espera de la escritura anterior. d) No: ahorraría en torno a 0,2 ms de 1,8. e) Agrupar confirmaciones. |
| P2 | a) 180 s. b) 200 confirmaciones: 0,36 s. c) Poder reanudar sin duplicar ni perder: control del último lote. d) Solo espera al final: los intermedios podrían perderse ante una caída antes de escribirse. e) *Undo* y bloqueos prolongados, y reversión costosa. |
| P3 | a) A: almacenamiento lento. B: falta de CPU para LGWR. C: picos que el búfer no absorbe. D: LGWR no da abasto por la E/S. E: muchas entradas pequeñas: lotes y comprobar IMU. b) C; reinicio. c) D (inútil), y en A y B no aporta. |
| P4 | a) Vectores → reservar → copiar → aplicar al bloque → registrar confirmación → avisar a LGWR → escribir en los miembros → `Commit complete`. b) Los cambios se generan en la zona privada y se copian a la pública al confirmar. c) Al escribirse el *redo* con la confirmación. d) No necesariamente: lo hará DBWn. e) `redo size`, `redo entries`, `user commits`, `redo synch writes`. |
| P5 | a) Incorrecta: solo donde se acepte la pérdida, por sesión o sentencia. b) Incorrecta: compite con la E/S de datos. c) Incorrecta: la confirmación depende de la escritura. d) Correcta: cada índice genera *redo* y *undo*. e) Diferencia de `redo size` en `V$MYSTAT` antes y después. |

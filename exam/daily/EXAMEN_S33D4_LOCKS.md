# Examen diario — Semana 33, Día 4: Locks

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 33, Día 4: *Locks*), `FUNDAMENTALS/S33D4_LOCKS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y diagnóstico):**
  - Recursos, colas y modos de los *enqueues*; compatibilidad.
  - `TX` y `TM` en detalle; submodos de `TX`.
  - Otros tipos: `HW`, `SQ`, `CF`, `KO`, `US`, `UL`.
  - Bloqueos DDL y `DDL_LOCK_TIMEOUT`.
  - Vistas de bloqueos y parámetros de espera.
  - Detección y lectura de deadlocks.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Latches*, *mutex* e interfaz de esperas → Semana 33, Día 5.
  - Extensiones y marca de agua en detalle → Semana 34; diseño de índices → Semana 35.
  - Bloqueo global en RAC → Semana 49; particionamiento → Semana 68; operaciones en línea → Semana 71.
  - Bloqueos y deadlocks a nivel de aplicación (Semana 11, Día 5) e ITL (Semana 33, Día 1) se dan por conocidos.

---

## Sección teórica

1. ¿Qué identifica a un recurso de *enqueue* y qué tres colas mantiene?

2. ¿Por qué una petición compatible con el propietario actual puede tener que esperar?

3. ¿Por qué no existe un *enqueue* por fila? ¿A qué espera realmente una sesión que quiere una fila bloqueada?

4. Diferencia `TX` y `TM`: recurso, modo habitual y duración.

5. Compara las esperas `row lock contention`, `index contention` y `allocate ITL entry`.

6. ¿Cómo puede un `INSERT` esperar a otro `INSERT`, aunque ninguna de las filas exista todavía?

7. ¿Por qué falta un índice cuando las claves foráneas provocan `enq: TM - contention`?

8. ¿Qué se revierte en Oracle al detectar un deadlock y qué debe hacer la aplicación? Compáralo con PostgreSQL.

9. ¿Qué ventaja y qué inconveniente tiene `DDL_LOCK_TIMEOUT`?

---

## Sección práctica

**Ejercicio 1. Leer `V$LOCK`.**

| SID | TYPE | ID1 | ID2 | LMODE | REQUEST | CTIME | BLOCK |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 412 | TX | 327692 | 4021 | 6 | 0 | 1840 | 1 |
| 412 | TM | 88211 | 0 | 3 | 0 | 1840 | 0 |
| 418 | TX | 327692 | 4021 | 0 | 6 | 1210 | 0 |
| 418 | TM | 88211 | 0 | 3 | 0 | 1210 | 0 |
| 530 | TM | 88211 | 0 | 0 | 6 | 45 | 0 |

a) ¿Quién bloquea a quién y por qué recurso?
b) Obtén el XID de la transacción bloqueadora a partir de ID1 e ID2.
c) ¿Qué está intentando la sesión 530?
d) ¿Por qué coexisten los `TM` de 412 y 418?
e) Una sesión nueva quiere ejecutar un `UPDATE` sobre otra fila de esa tabla. ¿Qué le ocurrirá?
f) ¿Y una consulta?

**Ejercicio 2. El `ALTER` que detuvo la tienda.** A las 12:00 se ejecuta `ALTER TABLE pedidos ADD (nota VARCHAR2(100))` con `DDL_LOCK_TIMEOUT = 600`. Había una transacción abierta desde las 11:20. En un minuto, 700 sesiones esperan.

a) Describe la cola del recurso.
b) ¿Quién es el bloqueador raíz? ¿Es el `ALTER` el culpable?
c) ¿Qué acción libera antes a los usuarios con menos daño?
d) ¿Qué habría pasado con un tiempo de espera de 5 segundos?
e) Define una regla para ejecutar DDL en producción.

**Ejercicio 3. Leer un grafo de deadlock.**

```text
                        ---Blocker(s)---   ---Waiter(s)---
Resource Name           session holds      session waits
TX-0005000C-00000FB5       412     X          418      X
TX-0004000A-00000F9C       418     X          412      X
Rows waited on:  412: CUENTAS (fila AAH)   418: CUENTAS (fila AAC)
```

a) Describe la secuencia de operaciones que lo produjo.
b) ¿Qué sesión recibe el error y qué parte de su trabajo se pierde?
c) ¿Queda bloqueada la otra sesión? ¿Hasta cuándo?
d) Propón la corrección en la aplicación.
e) ¿Qué sospecharías si las esperas fueran `TX` en modo `S`? ¿Y si el recurso fuera `TM`?

**Ejercicio 4. Diagnosticar por tipo.** Indica la causa y la acción:

a) `enq: HW - contention` en una tabla con LOB y 200 inserciones concurrentes.
b) `enq: SQ - contention`.
c) `enq: TX - index contention` en la clave primaria.
d) `enq: TX - row lock contention` en la fila única de una tabla de contadores.
e) `enq: UL - contention`.
f) `enq: KO - fast object checkpoint` antes de cada recorrido completo.

**Ejercicio 5. Escribir y razonar.** Prepara:

a) Una consulta con las sesiones bloqueadas, su bloqueador final, el evento y los segundos de espera.
b) ¿Cómo identificarías la fila concreta que se espera?
c) El bloqueador final está `INACTIVE` desde hace 30 minutos y sin sentencia en curso. ¿Qué ha ocurrido y qué haces?
d) Al borrar un cliente sin pedidos se bloquean las inserciones en `pedidos`. Explica la causa y la solución.
e) Tras un `ORA-00060`, una aplicación ignora el error y ejecuta `COMMIT`. Explica el riesgo.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Tipo, ID1 e ID2. Propietarios, convertidores y esperas. |
| T2 | La cola respeta el orden: hay delante una petición incompatible. |
| T3 | El bloqueo está en el bloque (byte e ITL). Espera el `TX` de la transacción que la modificó. |
| T4 | XID, exclusivo, hasta el fin de la transacción; tabla, modo 3 en DML y 6 en DDL, también hasta el fin. |
| T5 | Fila u otra transacción con la misma clave; división de un bloque de índice; sin hueco para la entrada de la transacción. |
| T6 | Mismo valor en un índice único: debe saber si la primera confirma o revierte. |
| T7 | Sin él, modificar o borrar la clave del padre exige bloquear la tabla hija, porque no puede localizar ni proteger las filas relacionadas. |
| T8 | Solo la sentencia (`ORA-00060`); decidir y, normalmente, revertir y reintentar toda la transacción. PostgreSQL aborta la transacción completa. |
| T9 | Evita fallar al primer intento, pero mientras espera bloquea a los DML posteriores. |
| P1 | a) 412 bloquea a 418 (`TX`); 530 espera por los `TM` de 412 y 418. b) 327692 = 5 × 65536 + 12: `5.12.4021`. c) Un DDL o `LOCK TABLE` exclusivo. d) Modo 3 es compatible con modo 3. e) Espera detrás de 530 (`enq: TM - contention`). f) No espera: no toma `TM`. |
| P2 | a) Propietario en modo 3 → DDL en modo 6 → DML en modo 3. b) La transacción abierta; el `ALTER` convierte la espera en un bloqueo general. c) Cancelar el `ALTER`. d) `ORA-00054` a los 5 s y una pausa breve. e) Tiempo corto con reintentos, comprobar transacciones abiertas, ventana u operaciones en línea. |
| P3 | a) Cada una actualizó una cuenta y luego pidió la de la otra: orden inverso. b) Una de ellas; solo se revierte su sentencia. c) Sí, hasta que la primera termine su transacción. d) Actualizar siempre en el mismo orden (p. ej., por `id`) y reintentar. e) ITL, índice único o *bitmap*; claves foráneas sin índice. |
| P4 | a) Ampliación concurrente del segmento: extensiones mayores o particionado. b) `CACHE` pequeño: aumentarlo. c) Claves crecientes: partición *hash* o claves no secuenciales. d) Fila caliente: rediseñar (secuencia, contadores repartidos) y transacción más corta. e) Bloqueos de aplicación con `DBMS_LOCK`: revisar su lógica. f) Escritura previa a lecturas directas: esperable. |
| P5 | a) `V$SESSION` con `blocking_session IS NOT NULL`: `sid`, `final_blocking_session`, `event`, `seconds_in_wait` (o `wait_time_micro`). b) `ROW_WAIT_OBJ#`, archivo, bloque y fila, con `DBMS_ROWID.ROWID_CREATE`. c) Transacción abandonada: contactar y, si procede, terminar la sesión. d) Clave foránea sin índice en la tabla hija: crearlo. e) Confirma un trabajo parcial: falta la sentencia revertida. |

# Examen diario — Semana 33, Día 1: Undo internals

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 33, Día 1: *Undo internals*), `FUNDAMENTALS/S33D1_UNDO_INTERNALS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Segmento de *undo*, tabla de transacciones y *slots*.
  - XID y UBA; registros de *undo* y su encadenamiento.
  - ITL, byte de bloqueo e `INITRANS`.
  - Ciclo de vida de una transacción; confirmación rápida y reversión.
  - Limpieza de bloques; gestión automática de segmentos.
  - Contención en el *undo* y herramientas de inspección.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Vectores de *redo* y recuperación → Semana 33, Día 2.
  - Algoritmo de lectura consistente y variantes de `ORA-01555` → Día 3.
  - *Enqueues* → Día 4; *latches* y esperas → Día 5.
  - Estructura de bloques y extensiones → Semana 34.
  - Retención y dimensionamiento del *undo* (Semana 20, Día 5) se dan por conocidos.

---

## Sección teórica

1. ¿Qué contiene la cabecera de un segmento de *undo* y qué papel tiene la tabla de transacciones?

2. Descompón un XID en sus tres partes. ¿Por qué hace falta la secuencia?

3. ¿Qué es la UBA y dónde aparece?

4. Compara lo que se guarda en el *undo* para `INSERT`, `UPDATE` y `DELETE`. ¿Cuál ocupa más y por qué?

5. Distingue el encadenamiento por transacción y por bloque. ¿Qué operación recorre cada uno?

6. ¿Cómo sabe Oracle que una fila está bloqueada y por quién sin una tabla de bloqueos de fila en memoria?

7. ¿Por qué confirmar es rápido incluso tras modificar millones de filas y revertir no lo es?

8. ¿Qué es la limpieza diferida y por qué una consulta puede generar *redo*?

9. Compara dónde viven las versiones antiguas y el estado de las transacciones en Oracle y PostgreSQL.

---

## Sección práctica

**Ejercicio 1. Interpretar una transacción.** `V$TRANSACTION` muestra: `XIDUSN = 5`, `XIDSLOT = 12`, `XIDSQN = 4021`, `UBAFIL = 3`, `UBABLK = 7311`, `USED_UBLK = 48200`, `USED_UREC = 6100000`, inicio hace 3 horas.

a) Escribe el XID y explica cada parte.
b) ¿Qué indica la UBA?
c) ¿Cuánto *undo* ocupa con bloques de 8 KB?
d) Hay 2 millones de filas modificadas. Propón una explicación para los 6,1 millones de registros.
e) Se decide cancelarla. ¿Cómo seguirías el avance de la reversión y qué comportamiento esperas?
f) Escribe la consulta que relacione la transacción con su sesión.

**Ejercicio 2. Seguir un `UPDATE`.** T1 actualiza las filas 3 y 9 del bloque 500 y después la fila 1 del bloque 720. Usa el segmento 8, *slot* 4, secuencia 910.

a) Describe el estado de la ITL y de los bytes de bloqueo de ambos bloques antes de confirmar.
b) Dibuja la cadena de registros de *undo* por transacción.
c) ¿A qué registro apunta la ITL del bloque 500 y a cuál la del 720?
d) T1 ejecuta `ROLLBACK`: ¿en qué orden se deshacen los cambios?
e) Si en su lugar confirma, ¿qué se modifica inmediatamente y qué puede quedar pendiente?

**Ejercicio 3. Investigar un *slot*.** Un bloque tiene una entrada de ITL con el XID `8.4.910` sin limpiar. La tabla de transacciones del segmento 8 muestra el *slot* 4 con secuencia 913.

a) ¿Puede seguir activa la transacción 910? Justifícalo.
b) ¿Se conoce su SCN exacto de confirmación?
c) ¿Qué hará la siguiente sesión que lea el bloque?
d) ¿Qué habría cambiado si la secuencia del *slot* fuera 910 y estuviera marcado como confirmado?
e) ¿Qué estadísticas reflejarían este trabajo?

**Ejercicio 4. Tras la carga.** Una carga actualiza 5 millones de filas en una transacción y confirma. El primer informe posterior tarda el doble que el segundo y genera 900 MB de *redo*.

a) Explica ambos hechos.
b) ¿Por qué la confirmación no limpió todos los bloques?
c) ¿Ocurriría lo mismo si la carga afectara a 20 bloques?
d) ¿Cómo evitarías que lo sufra el primer usuario?
e) ¿Qué mecanismo equivalente existe en PostgreSQL?

**Ejercicio 5. Resolver la contención.** Indica la causa y la acción:

a) `enq: TX - allocate ITL entry` en una tabla con `PCTFREE 0` y 60 sesiones actualizando filas de los mismos bloques.
b) `enq: US - contention` durante los minutos posteriores a un reinicio.
c) `undo segment extension` en plena carga.
d) `buffer busy waits` de clase *undo header*.
e) Un compañero quiere ejecutar un volcado de cabecera de *undo* en producción "para mirar". Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Mapa y control de extensiones y tabla de transacciones: un *slot* por transacción con estado, secuencia, SCN y dirección del último *undo*. |
| T2 | Segmento, *slot* y secuencia. El *slot* se reutiliza: la secuencia evita confundir transacciones. |
| T3 | Dirección de un registro de *undo* (archivo, bloque, secuencia y registro). En la ITL, en el *slot* y en otros registros. |
| T4 | Orden de borrar; valores anteriores de las columnas; fila completa. El borrado, porque debe poder reconstruirla. |
| T5 | Registro anterior de la transacción: reversión. Registro anterior del bloque a través de la ITL: lectura consistente. |
| T6 | Byte de bloqueo de la fila → entrada de ITL → XID → estado en la tabla de transacciones. |
| T7 | Solo marca el *slot* y espera el *redo*; revertir aplica cada registro y genera más *redo*. |
| T8 | La siguiente sesión que lee el bloque comprueba la transacción y actualiza la ITL: modifica el bloque. |
| T9 | Segmentos de *undo* y tabla de transacciones, frente al propio *heap* y el CLOG. |
| P1 | a) `5.12.4021`: segmento, *slot* y secuencia. b) Bloque 7311 del archivo 3: último *undo* usado. c) ≈ 376 MB. d) Mantenimiento de índices: entrada borrada e insertada, además de la fila (3 registros por fila). e) `USED_UREC` decreciente; duración comparable o mayor que el trabajo hecho. f) `V$TRANSACTION` con `V$SESSION` por `t.addr = s.taddr`. |
| P2 | a) Bloque 500: una entrada con `8.4.910`, 2 filas bloqueadas; bloque 720: otra con 1. Los bytes de cada fila indican su entrada. b) r1 (fila 3) ← r2 (fila 9) ← r3 (fila 1). c) r2 y r3. d) Fila 1, 9 y 3. e) El *slot* con su SCN y el *redo*; la limpieza de los bloques. |
| P3 | a) No: un *slot* no se reutiliza mientras su transacción está activa. b) No directamente: solo una cota. c) Deducir que confirmó, limpiar el bloque y anotar el SCN, exacto o como cota superior. d) Tendría el SCN exacto. e) Las de `cleanouts … consistent read gets`. |
| P4 | a) Limpieza diferida: consulta las transacciones, modifica bloques y genera *redo*; el segundo ya los encuentra limpios. b) Eran demasiados o ya no estaban en la caché: la confirmación solo limpia algunos. c) Probablemente no. d) Recorrer la tabla tras la carga, p. ej., al recopilar estadísticas con lectura completa. e) Los bits de pista. |
| P5 | a) Sin espacio para nuevas entradas: `INITRANS` y `PCTFREE` mayores y reorganizar los bloques existentes. b) Puesta en línea de segmentos: normalmente transitoria. c) El segmento crece: tablespace bien dimensionado. d) Muchas transacciones por segmento: más segmentos en línea y revisar transacciones diminutas. e) No: es diagnóstico avanzado, para pruebas o a petición de Soporte; usar las vistas. |

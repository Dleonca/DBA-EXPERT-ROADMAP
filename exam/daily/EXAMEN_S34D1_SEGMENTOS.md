# Examen diario — Semana 34, Día 1: Segmentos

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 34, Día 1: *Segmentos*), `FUNDAMENTALS/S34D1_SEGMENTOS.md`.
- **Motores involucrados:** Oracle Database (PostgreSQL solo como contraste general).
- **Temas incluidos (nivel de comprensión interna):**
  - Objeto lógico y segmento; `OBJECT_ID` y `DATA_OBJECT_ID`.
  - Objetos con y sin segmento propio.
  - Cabecera del segmento; niveles L1, L2 y L3 de ASSM.
  - Gestión manual, solo como comparación.
  - Segmentos especiales; vistas y esperas asociadas.
  - Ciclo de vida del segmento y mecánica de `TRUNCATE`.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Asignación y tamaños de extensiones → Semana 34, Día 2; formato del bloque → Día 3; búsqueda de espacio y cargas directas → Día 4; ASM → Día 5.
  - Internals de índices Oracle → Semana 35, Día 4.
  - Diseño de particiones → Semana 68; operaciones en línea → Semana 71.
  - Marca de agua y `SHRINK` a nivel operativo (Semana 25, Día 2) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia hay entre un objeto y un segmento? Da tres ejemplos de objetos sin segmento propio.

2. ¿Por qué existen dos identificadores, `OBJECT_ID` y `DATA_OBJECT_ID`? ¿Qué operaciones cambian el segundo?

3. ¿Qué información contiene la cabecera de un segmento y por qué puede convertirse en un punto de contención?

4. Describe la jerarquía L1, L2 y L3. ¿Qué registra cada nivel?

5. ¿Por qué ASSM soporta mejor la concurrencia que una lista libre única? ¿Qué coste tiene?

6. ¿Cuántos segmentos puede tener una tabla con dos índices y una columna `CLOB`? Justifícalo.

7. ¿Por qué `TRUNCATE` es rápido y no puede revertirse?

8. ¿Qué le ocurre al segmento de una tabla cuando se ejecuta `DROP TABLE` con la papelera activa? ¿Y con `PURGE`?

9. Compara `DATA_OBJECT_ID` con el `relfilenode` de PostgreSQL.

---

## Sección práctica

**Ejercicio 1. Seguir los identificadores.** Una tabla se crea con `OBJECT_ID = 50100` y `DATA_OBJECT_ID = 50100`. Se ejecutan, en orden: carga de filas, `DELETE` de todo, `TRUNCATE`, `ALTER TABLE … MOVE`, `ALTER TABLE … SHRINK SPACE`.

a) Indica tras cada paso si cambia cada identificador.
b) ¿Qué ocurre con la marca de agua en cada paso?
c) ¿Qué pasa con los índices tras el `MOVE`?
d) ¿Por qué es útil que los bloques antiguos conserven el identificador anterior?
e) Escribe la consulta que muestre ambos identificadores.

**Ejercicio 2. Inventariar segmentos.** Un esquema contiene: `VENTAS` (particionada en 24 meses, con un índice local y otro global no particionado), `DOCUMENTOS` (un `BLOB`, un índice), `CODIGOS` (organizada por índice, sin desbordamiento) y `VACIA` (recién creada, creación diferida).

a) ¿Cuántos segmentos esperas de cada una? Detállalo por tipo.
b) `DBA_SEGMENTS` no devuelve ninguna fila con tipo `TABLE` para `VENTAS`. ¿Es un error?
c) Escribe la consulta que sume el tamaño total de `DOCUMENTOS`, con todos sus segmentos.
d) ¿Por qué falla un inventario que solo filtra `segment_name = 'DOCUMENTOS'`?
e) El índice de `DOCUMENTOS` se marca `UNUSABLE`. ¿Qué cambia?

**Ejercicio 3. Interpretar `V$WAITSTAT`.** En una hora de carga concurrente:

| Clase | Esperas | Tiempo (cs) |
| --- | --- | --- |
| data block | 1.200.000 | 95.000 |
| segment header | 4.000 | 300 |
| 1st level bmb | 310.000 | 41.000 |
| undo header | 900 | 40 |

a) ¿Qué representa la clase `1st level bmb` y qué sugiere su valor?
b) ¿Cuál es la clase dominante y qué investigarías?
c) ¿Qué vista te dice en qué segmento se concentran las esperas?
d) Propón una acción para cada una de las dos clases principales.
e) ¿Qué indicaría un valor alto de `segment header`?

**Ejercicio 4. Traducir identificadores.** Una consulta sobre `V$BH` muestra 90.000 bloques con `OBJD = 88412`. Un compañero busca `OBJECT_ID = 88412` en `DBA_OBJECTS` y encuentra una tabla que nadie usa.

a) Explica el error.
b) Escribe la consulta correcta.
c) ¿Por qué el método incorrecto acierta en muchas ocasiones?
d) ¿En qué otras columnas de diagnóstico debes tener la misma precaución?
e) ¿Qué podría significar que ningún objeto tenga ese `DATA_OBJECT_ID`?

**Ejercicio 5. Casos.** Explica y actúa:

a) `CREATE TABLE … AS SELECT` falla a mitad y queda un segmento de tipo `TEMPORARY` en un tablespace permanente.
b) Tras un `DELETE` del 99 % de las filas, el segmento conserva su tamaño y `COUNT(*)` tarda lo mismo.
c) `TRUNCATE` espera 40 segundos antes de completarse.
d) Una exportación de esquema no lista una tabla vacía en el inventario por segmentos.
e) Tras un `MOVE`, las inserciones fallan con un error de índice inutilizable.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Entrada del diccionario frente a espacio asignado. Vista, sinónimo, secuencia, tabla particionada, tabla externa o vacía diferida. |
| T2 | Identidad estable del objeto e identidad de su versión física. `TRUNCATE`, `MOVE`, `REBUILD`. |
| T3 | Mapa de extensiones, marcas de agua y punteros de ASSM. Es única y se modifica al asignar espacio. |
| T4 | L1: estado de bloques de datos; L2: mejor espacio libre de cada L1; L3: punteros a los L2. |
| T5 | Reparte sesiones entre distintos L1. Bloques de metadatos y zonas sin formatear. |
| T6 | Cinco: tabla, dos índices, `LOBSEGMENT` y `LOBINDEX`. |
| T7 | Cambia el identificador, reinicia la cabecera y libera extensiones; no genera *undo* de las filas y, como DDL, confirma. |
| T8 | Se renombra `BIN$…` y conserva el espacio; se libera de inmediato. |
| T9 | Ambos identifican la versión física y cambian al recrear el almacenamiento, no la identidad del objeto. |
| P1 | a) `OBJECT_ID` nunca cambia; `DATA_OBJECT_ID` cambia con `TRUNCATE` y `MOVE`. b) Sube con la carga, no baja con `DELETE`, se reinicia con `TRUNCATE`, se recalcula con `MOVE` y baja con `SHRINK` si hay espacio. c) `UNUSABLE`, salvo `ONLINE` o `UPDATE INDEXES`. d) No se confunden con los nuevos. e) `DBA_OBJECTS` con propietario y nombre. |
| P2 | a) `VENTAS`: 24 + 24 + 1 = 49; `DOCUMENTOS`: 4; `CODIGOS`: 1 (índice); `VACIA`: 0. Con particiones vacías diferidas podría haber menos. b) No: el espacio está en sus particiones. c) `DBA_SEGMENTS` incluyendo la tabla, los índices de `DBA_INDEXES` y los segmentos de `DBA_LOBS`. d) Los índices y LOB tienen otros nombres. e) Se libera su segmento. |
| P3 | a) Bloques L1 de ASSM: muchas inserciones concurrentes en el mismo rango. b) `data block`: bloques calientes, con objeto y sentencia. c) `V$SEGMENT_STATISTICS`. d) Repartir claves o particionar; extensiones mayores o particionado. e) Asignación frecuente de extensiones o gestión manual con una lista libre. |
| P4 | a) `OBJD` es `DATA_OBJECT_ID`. b) `DBA_OBJECTS` con `data_object_id = 88412`. c) Coinciden hasta la primera recreación. d) `X$BH.OBJ` y el objeto de un `ROWID`. e) Bloques de un segmento ya truncado, movido o eliminado, o de *undo*. |
| P5 | a) Segmento provisional: SMON lo limpia. b) La marca de agua no baja: `SHRINK` o `MOVE` si procede. c) Espera el bloqueo exclusivo o la escritura de los bloques sucios. d) No tiene segmento: inventariar por `DBA_TABLES`. e) Índices `UNUSABLE` porque cambiaron los `ROWID`: `REBUILD`, y usar `ONLINE` o `UPDATE INDEXES`. |

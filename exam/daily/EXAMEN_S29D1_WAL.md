# Examen diario — Semana 29, Día 1: WAL

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 29, Día 1: *WAL*), `FUNDAMENTALS/S29D1_WAL.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de comprensión interna y medición):**
  - LSN, segmentos y páginas del WAL.
  - Estructura de un registro y gestores de recursos.
  - `wal_level` y objetos que no se registran.
  - Camino de inserción, escritura y sincronización; confirmación agrupada.
  - `synchronous_commit` y sus riesgos.
  - Esperas del WAL; causas de un volumen elevado; herramientas de medición.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - *Checkpoints* → Semana 29, Día 2; *walwriter* en detalle → Día 3; archivado → Día 4; recuperación → Día 5.
  - *Redo* y LGWR de Oracle → Semanas 31 y 33.
  - PITR en la práctica → Semana 41; réplicas síncronas → Semana 44; decodificación lógica → Semana 45.
  - Regla de escritura anticipada e imágenes completas (Semana 27, Día 3) se dan por conocidas.

---

## Sección teórica

1. ¿Qué es un LSN y por qué la resta de dos LSN mide el WAL generado?

2. ¿Qué partes tiene un registro de WAL? ¿Para qué sirven el CRC y el puntero al registro anterior?

3. ¿Qué función cumple un gestor de recursos?

4. Compara `minimal`, `replica` y `logical`. ¿Qué se pierde y qué se gana en cada uno?

5. Describe cómo varias sesiones pueden insertar registros a la vez sin perder el orden del flujo.

6. ¿Quién puede escribir el WAL en disco? ¿Qué es la confirmación agrupada?

7. Explica los valores de `synchronous_commit`. ¿Qué riesgo tiene `off` y qué riesgo **no** tiene?

8. ¿Por qué una transacción pequeña puede generar mucho más WAL que los datos que modifica?

9. ¿Qué implica declarar una tabla `UNLOGGED`?

---

## Sección práctica

**Ejercicio 1. Trabajar con LSN.** Dos lecturas de `pg_current_wal_lsn()` devuelven `4A/1B2C3D40` a las 10:00 y `4A/9B2C3D40` a las 10:10. La línea temporal es la 1 y los segmentos son de 16 MB.

a) ¿Cuánto WAL se generó? (0x80000000 = 2.147.483.648)
b) Calcula el ritmo en MB/s y el volumen que supondría en 24 horas.
c) ¿Cuántos segmentos se llenaron aproximadamente?
d) ¿Qué nombre tiene el segmento que contiene el primer LSN?
e) Escribe la consulta que calcularía la diferencia.
f) ¿Por qué no debe extrapolarse este ritmo sin más?

**Ejercicio 2. Interpretar registros.** Una inserción confirmada genera, en este orden: `Heap INSERT` con imagen completa, dos `Btree INSERT_LEAF` y `Transaction COMMIT`.

a) ¿Cuántos índices tiene la tabla?
b) ¿Por qué el primer registro incluye una imagen completa y el siguiente `INSERT` en la misma página quizá no?
c) ¿Cuál de los registros provoca la sincronización y qué espera el cliente?
d) ¿Qué registros aparecerían en una actualización HOT de una fila de esta tabla?
e) ¿Qué herramienta y qué función SQL mostrarían estos registros?

**Ejercicio 3. Diagnosticar esperas.** Indica la causa y dos acciones para cada caso:

a) 200 sesiones en `IO:WALSync` durante una carga con *autocommit* fila a fila.
b) `LWLock:WALInsert` con cientos de sesiones insertando registros pequeños.
c) `IO:WALInitWrite` en los picos de carga.
d) `wal_buffers_full` crece de forma constante.
e) `LWLock:WALWrite` tras mover el WAL al mismo disco que los datos.

**Ejercicio 4. Reducir el volumen.** `pg_stat_wal` muestra en una hora 180 GB de WAL, con 21 millones de imágenes completas y 260 millones de registros.

a) Estima cuánto podrían representar las imágenes (a 8 KB cada una, sin comprimir) y valora el resultado.
b) Propón dos medidas para reducirlas.
c) ¿Cómo identificarías las sentencias que más WAL generan?
d) Una tabla se actualiza 40 millones de veces por hora con 7 índices y HOT al 5 %. ¿Qué relación tiene?
e) ¿Por qué reducir WAL beneficia también a otros componentes?

**Ejercicio 5. Decidir la durabilidad.** Elige y justifica `synchronous_commit` (sin réplicas síncronas) o una alternativa para:

a) Pagos con tarjeta.
b) Registro de clics para estadísticas.
c) Una tabla intermedia que se recrea cada noche.
d) Un proceso de carga reiniciable desde el principio.
e) Un compañero propone `fsync = off` "porque es como `synchronous_commit = off`". Responde.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Posición en bytes dentro de un flujo único y creciente: la diferencia son bytes generados. |
| T2 | Cabecera (longitud, XID, gestor, CRC, anterior), referencias a bloques con posible imagen y datos. Detectan registros dañados o incompletos y garantizan la continuidad. |
| T3 | Conoce cómo reproducir los registros de su subsistema en la recuperación. |
| T4 | Solo recuperación tras caída, con cargas más ligeras; archivado, PITR y réplicas físicas; además, decodificación lógica con algo más de WAL. |
| T5 | La reserva de posición es breve y serializada; la copia a los búferes se hace en paralelo con un máximo de 8 bloqueos de inserción. |
| T6 | Cualquier proceso que necesite asegurarlo, además del *walwriter*. Una sincronización cubre los registros de varias transacciones que esperaban. |
| T7 | Sin esperar, local, y variantes con réplicas síncronas. Puede perder las últimas confirmaciones ante una caída, pero no corrompe ni rompe la atomicidad. |
| T8 | Imágenes completas tras el *checkpoint*, registros de cada índice y bits de pista. |
| T9 | Más rápida, sin WAL de datos; se vacía tras una caída y no se replica. |
| P1 | a) 2 GiB. b) 2.048 MB / 600 s ≈ 3,4 MB/s; unos 288 GB al día. c) 128. d) `000000010000004A0000001B`. e) `pg_wal_lsn_diff('4A/9B2C3D40','4A/1B2C3D40')`. f) Depende de la hora, de los *checkpoints* y de procesos puntuales. |
| P2 | a) Dos. b) Solo la primera modificación de la página tras el *checkpoint* la incluye. c) `COMMIT`: espera la sincronización hasta su LSN. d) `HOT_UPDATE` y `COMMIT`, sin registros de índice. e) `pg_waldump`; `pg_walinspect` (15+). |
| P3 | a) Una sincronización por fila: lotes, `COPY`, almacenamiento de baja latencia. b) Competencia por la inserción: inserciones múltiples, menos registros. c) Creación de segmentos: subir `min_wal_size`. d) Búferes insuficientes: aumentar `wal_buffers`, repartir la carga. e) Competencia de E/S: volumen propio. |
| P4 | a) ≈ 160 GiB (172 GB): dominan el volumen, aunque el hueco libre y la compresión lo reducen. b) Espaciar *checkpoints* y `wal_compression`. c) `pg_stat_statements.wal_bytes`, `EXPLAIN (ANALYZE, WAL)`. d) Cada actualización registra tabla e índices y ensucia muchas páginas: favorecer HOT. e) Menos archivado, réplicas, copias y tiempo de recuperación. |
| P5 | a) `on`. b) `off` si se acepta perder los últimos instantes. c) `UNLOGGED` (o temporal). d) `off` en la transacción, con lotes. e) No: `fsync = off` puede corromper el clúster; `synchronous_commit = off` solo pierde las últimas transacciones. |

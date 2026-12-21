# Examen diario — Semana 6, Día 5: Vistas materializadas

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 6, Día 5: *Vistas materializadas*), `FUNDAMENTALS/S6D5_VISTAS_MATERIALIZADAS.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño, funcionamiento y operación):**
  - Vista normal frente a vista materializada; terminología (refresco completo e incremental, obsolescencia, registros, reescritura).
  - El dilema frescura frente a coste; comparación con tablas de resumen.
  - PostgreSQL: almacenamiento, `WITH [NO] DATA`, `REFRESH` y `CONCURRENTLY`, privilegio `MAINTAIN` (17+), sin refresco incremental, programación ni reescritura nativos.
  - Oracle: tabla contenedora, `ON PREBUILT TABLE`, `BUILD`, `REFRESH COMPLETE/FAST/FORCE`, `ON DEMAND/COMMIT/STATEMENT`, registros `MLOG$`, PCT, grupos de refresco.
  - Reescritura de consultas (`QUERY_REWRITE_INTEGRITY`, dimensiones, `EXPLAIN_REWRITE`/`EXPLAIN_MVIEW`).
  - Funcionamiento interno de cada tipo de refresco (bloqueos, `atomic_refresh`, mantenimiento de agregados, `ON COMMIT`, tiempo real).
  - Consistencia y comunicación de la obsolescencia; índices; dependencias; replicación; programación; costes ocultos; alternativas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Triggers y lógica de tablas de resumen → Semanas 7 y 8.
  - Locks en profundidad → Semana 11.
  - Privilegios y roles → Semanas 16 y 21.
  - Vacuum y autovacuum → Semana 17.
  - Jobs y Scheduler (`pg_cron`, `DBMS_SCHEDULER`) → Semana 22, Día 5; Semanas 23 y 25.
  - Planes y optimizador en profundidad → Semanas 32, 36 y 37.
  - Índices → Semana 35.
  - Replicación → Semanas 44 y 45; Data Guard → Semana 47.
  - Almacenes de datos, OLAP y dimensiones en profundidad → Semana 66; particionamiento → Semana 68; extensiones (`pg_ivm`) → Semana 69.
  - No se pide escribir DDL.

---

## Sección teórica

1. Compara una vista normal y una vista materializada en cuanto a qué guardan, el coste de cada consulta, la frescura, el espacio, los índices y el mantenimiento. ¿Cuándo es útil una vista materializada?

2. Explica el dilema frescura frente a coste y las estrategias de refresco (programado, `ON COMMIT`, `ON STATEMENT`, tiempo real). ¿Por qué "no existe una opción gratuita"?

3. ¿Qué aportan las vistas materializadas frente a las tablas de resumen mantenidas por ETL o triggers? ¿Qué ventaja conservan las tablas de resumen en PostgreSQL?

4. Enumera las limitaciones del modelo de vistas materializadas de PostgreSQL (refresco incremental, programación, reescritura, privilegios, cambio de la consulta).

5. Compara el refresco normal y el refresco `CONCURRENTLY` de PostgreSQL: bloqueos, mecanismo, requisitos y costes. ¿Cuándo es más eficiente cada uno?

6. Explica el parámetro `atomic_refresh` de Oracle en un refresco completo. ¿Qué ven las consultas durante el refresco en cada caso y cuándo se elige cada opción?

7. Explica los registros de vista materializada de Oracle: qué contienen, cuándo se escriben y cómo se purgan. ¿Por qué un registro puede crecer indefinidamente?

8. Explica cómo se mantienen incrementalmente `SUM`, `COUNT`, `AVG`, `MIN` y `MAX`. ¿Qué herramienta indica qué capacidades tiene una vista materializada?

9. Explica la reescritura de consultas de Oracle y el papel de `QUERY_REWRITE_INTEGRITY` (`ENFORCED`, `TRUSTED`) y de las dimensiones. ¿Por qué se dice que las vistas materializadas actúan como "índices de agregación transparentes"?

---

## Sección práctica

**Ejercicio 1. Elegir la estrategia de refresco.** Para cada caso, propón la estrategia en Oracle y en PostgreSQL y justifícala:

a) Un panel de ventas que se consulta cientos de veces por hora y tolera datos de hasta una hora de antigüedad.
b) Un saldo agregado por cuenta que debe ser siempre exacto, en una tabla con pocas modificaciones.
c) La misma necesidad que b), pero en una tabla OLTP con miles de transacciones concurrentes por segundo sobre las mismas cuentas.
d) Un informe de almacén de datos que se refresca cada noche tras la carga, cuando nadie lo consulta.
e) Un panel que debe estar disponible las 24 horas y en el que cada refresco cambia un 2 % de las filas.

**Ejercicio 2. Diagnóstico operativo.** Indica la causa probable según el material y la acción:

a) PostgreSQL: durante el refresco de una vista materializada, las consultas del panel quedan esperando varios minutos.
b) PostgreSQL: `REFRESH ... CONCURRENTLY` falla porque la vista no tiene un índice adecuado.
c) Oracle: el tablespace crece sin control por una tabla `MLOG$_PEDIDO` y una de las tres vistas que la usan dejó de refrescarse hace meses.
d) Oracle: tras activar `REFRESH FAST ON COMMIT` sobre `pedido`, el tiempo de `COMMIT` se dispara y aparecen esperas entre transacciones.
e) Una vista se refresca cada 5 minutos con una consulta que tarda 4 minutos.
f) Dos vistas materializadas (total por región y total por producto) no cuadran entre sí.

**Ejercicio 3. Reescritura de consultas.** Existe `mv_ventas_mes` con `ENABLE QUERY REWRITE`, agrupada por mes y producto.

a) Un usuario consulta `SUM(importe)` por mes directamente sobre `venta`. ¿Puede Oracle usar la vista? ¿Cómo?
b) La vista está obsoleta y `QUERY_REWRITE_INTEGRITY = ENFORCED`. ¿Se reescribe la consulta?
c) Una consulta pide totales por trimestre. ¿Qué objeto permitiría reescribirla usando la vista mensual?
d) ¿Cómo averiguarías por qué una consulta no se reescribió?
e) ¿Qué alternativa tiene una aplicación en PostgreSQL?

**Ejercicio 4. Comunicación y consistencia.** Analiza:

a) ¿Cómo conoce el DBA la obsolescencia de una vista materializada en Oracle y en PostgreSQL?
b) Propón cómo exponer a los usuarios de negocio la antigüedad de los datos en PostgreSQL.
c) ¿Cómo se garantiza en Oracle que varias vistas relacionadas reflejen el mismo instante?
d) Describe buenas prácticas de programación del refresco (momento, solapamientos, registro y alertas).
e) Con replicación física en PostgreSQL, ¿dónde se refresca la vista materializada? ¿Por qué?

**Ejercicio 5. Decidir si conviene una vista materializada.** Para cada situación, indica si la vista materializada es la mejor opción o qué alternativa del material es preferible:

a) Una consulta lenta porque filtra por `cliente_id` sin índice.
b) Consultas analíticas que filtran por fecha sobre una tabla de 2.000 millones de filas.
c) En PostgreSQL se necesita un resumen actualizado incrementalmente cada minuto.
d) Un resultado pequeño que la aplicación puede invalidar con eventos.
e) Un volumen de análisis que satura el sistema transaccional.
f) Enumera los costos ocultos que el DBA debe presentar antes de aprobar una nueva vista materializada.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | La vista materializada guarda el resultado, lee lo precalculado, está actual al último refresco, ocupa espacio, admite índices y exige mantenimiento. Útil para consultas costosas y frecuentes con tolerancia a la obsolescencia, para descargar el OLTP o tener copias locales. |
| T2 | Programado: obsolescencia según el intervalo. `ON COMMIT`/`STATEMENT`: el coste pasa a las escrituras. Tiempo real: el coste pasa a las lecturas. Siempre se paga en obsolescencia, escrituras o lecturas. |
| T3 | Definición en el diccionario, refresco del motor, incremental y reescritura en Oracle. La tabla de resumen da control total (incremental en PG). |
| T4 | Sin incremental nativo (`pg_ivm` es externa), sin programación (`pg_cron`, cron), sin reescritura, refresco solo del propietario hasta la 16 (`MAINTAIN` desde la 17), y hay que recrearla para cambiar la consulta. |
| T5 | Normal: `ACCESS EXCLUSIVE` que bloquea lecturas, archivo nuevo, rápido y sin bloat. `CONCURRENTLY`: `EXCLUSIVE` que permite leer, tabla temporal, full join, DELETE e INSERT; requiere índice único por columnas y vista poblada; más lento, más WAL y tuplas muertas. Concurrente si cambian pocas filas; normal si cambian muchas. |
| T6 | `TRUE`: DELETE + INSERT en una transacción; se ve el contenido anterior; mucho undo y redo. `FALSE`: TRUNCATE + APPEND; la vista aparece vacía; rápido. `FALSE` en cargas nocturnas; `TRUE` si debe estar siempre disponible. |
| T7 | Tabla `MLOG$` con una fila por cambio (ROWID/PK, operación, valores), escrita en la misma transacción. Se purga lo procesado por todas las vistas; una vista que no se refresca impide purgar. |
| T8 | `SUM`/`COUNT` se ajustan sumando y restando; `AVG` necesita `SUM` y `COUNT`; `MIN`/`MAX` solo con inserciones, si no recalculan el grupo. `DBMS_MVIEW.EXPLAIN_MVIEW`. |
| T9 | El optimizador usa la vista sin que la consulta la nombre. `ENFORCED`: solo vistas frescas y restricciones validadas; `TRUSTED`: acepta `RELY` y dimensiones. Las dimensiones permiten rollup jerárquico. Se añaden o quitan sin cambiar las consultas. |
| P1 | a) Programado cada hora (`ON DEMAND` con Scheduler / `REFRESH` con `pg_cron`). b) `FAST ON COMMIT` en Oracle; en PG, tabla de resumen o refresco frecuente. c) `ON COMMIT` serializa: mejor refresco programado, tiempo real o tabla de resumen. d) Completo con `atomic_refresh => FALSE` / `REFRESH` normal tras la carga. e) `CONCURRENTLY` en PG; en Oracle incremental o `atomic_refresh => TRUE`. |
| P2 | a) `ACCESS EXCLUSIVE`: usar `CONCURRENTLY`. b) Falta un índice único por columnas sin `WHERE`. c) El registro no se puede purgar: refrescar o retirar la vista inactiva. d) `ON COMMIT` serializa: cambiar de estrategia. e) Consume recursos casi siempre: revisar el intervalo o la alternativa. f) Refrescos en momentos distintos: grupo de refresco / control coordinado. |
| P3 | a) Sí, con reescritura y rollup por mes. b) No: `ENFORCED` exige vistas frescas. c) `CREATE DIMENSION` con mes → trimestre. d) `DBMS_MVIEW.EXPLAIN_REWRITE`. e) Consultar la vista por su nombre (no hay reescritura). |
| P4 | a) `DBA_MVIEWS.STALENESS`, `LAST_REFRESH_DATE`; PG solo `ispopulated`. b) Tabla de control o columna `now()` en la definición. c) Grupos de refresco (`DBMS_REFRESH`). d) Tras las cargas, evitar solapamientos, registrar duración y errores, alertar. e) En el primario: la réplica es de solo lectura. |
| P5 | a) Crear el índice. b) Particionamiento. c) Tabla de resumen o `pg_ivm`. d) Caché en la aplicación. e) Réplica de lectura o almacén de datos. f) Espacio, carga del refresco, WAL/redo, escrituras extra en las tablas base, bloqueos y mantenimiento. |

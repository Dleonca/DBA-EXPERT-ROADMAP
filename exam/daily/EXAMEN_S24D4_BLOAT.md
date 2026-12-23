# Examen diario — Semana 24, Día 4: Bloat

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 24, Día 4: *Bloat*), `FUNDAMENTALS/S24D4_BLOAT.md`.
- **Motores involucrados:** PostgreSQL. Oracle aparece solo como comparación.
- **Temas incluidos (nivel de medición, decisión y prevención):**
  - Componentes del espacio de una tabla y definición de hinchazón.
  - Causas (autovacuum insuficiente, horizonte retenido, cambios masivos, no HOT, patrón cola...).
  - Efectos y cuándo importan.
  - Métodos de medición (`pgstattuple`, `pgstattuple_approx`, `pgstatindex`, estimaciones, `pg_freespacemap`).
  - Métodos de eliminación, sus bloqueos y espacio adicional; cómo elegir; requisitos de `pg_repack`.
  - Por qué un `DELETE` masivo no reduce la tabla y por qué crece aunque haya espacio libre.
  - Prevención; comparación con Oracle.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Logs → Semana 24, Día 5.
  - Segmentos, `SHRINK SPACE` y *Segment Advisor* de Oracle → Semana 25.
  - Bloat y *freeze* a nivel interno → Semana 30.
  - Particionamiento → Semana 68; operaciones en línea y `DBMS_REDEFINITION` → Semana 71.

---

## Sección teórica

1. Define la hinchazón a partir de los componentes del espacio de una tabla. ¿Por qué el relleno de `fillfactor` no se considera hinchazón?

2. Distingue tuplas muertas y espacio libre reutilizable. ¿Qué método corrige cada situación?

3. Explica cuatro causas de hinchazón y el mecanismo de cada una.

4. ¿En qué casos la hinchazón perjudica el rendimiento y en cuáles puede tolerarse?

5. Compara `pgstattuple`, `pgstattuple_approx` y las estimaciones estadísticas en precisión y coste. ¿De qué dependen las estimaciones?

6. ¿Por qué `n_dead_tup` no basta para medir la hinchazón?

7. ¿Por qué una tabla no se reduce tras borrar el 80 % de sus filas y ejecutar `VACUUM`? ¿En qué caso sí lo haría?

8. ¿Por qué una tabla puede crecer aunque contenga espacio que quedará libre tras la limpieza?

9. Compara `VACUUM FULL`, `pg_repack` y `REINDEX CONCURRENTLY` en alcance, bloqueo y espacio adicional.

---

## Sección práctica

**Ejercicio 1. Interpretar una medición.** `pgstattuple` sobre una tabla de 100 GB devuelve: tuplas vivas 32 %, tuplas muertas 3 %, espacio libre 61 %.

a) ¿Cuánto ocuparía aproximadamente la tabla reescrita?
b) ¿Servirá un `VACUUM` para reducirla? Justifica con los datos.
c) ¿Qué dato necesitas sobre el futuro de la tabla antes de decidir?
d) Si los datos fueran 40 % vivas, 50 % muertas y 5 % libre, ¿cambiaría tu diagnóstico y tu acción?
e) ¿Qué coste tuvo obtener esta medición y qué alternativa usarías a diario?

**Ejercicio 2. Elegir el método.** Indica el método y justifícalo:

a) Tabla de 400 GB en uso continuo; se purgó el 70 % y no volverá a crecer.
b) Tabla de 60 MB muy hinchada.
c) Tabla compacta con índices al triple de su tamaño esperado.
d) Tabla con un 40 % libre que crece un 10 % al mes.
e) Tabla de 150 GB hinchada, sin uso entre las 02:00 y las 06:00 del domingo.
f) Purga mensual recurrente de datos de más de un año.

**Ejercicio 3. Aplicar `pg_repack`.** Se va a reorganizar una tabla de 500 GB que quedará en 180 GB.

a) ¿Qué requisitos debe cumplir la tabla?
b) ¿Cuánto espacio libre necesitas como mínimo y para qué más?
c) ¿Qué impacto tendrá en el WAL y en las réplicas?
d) ¿Qué no debe ocurrir sobre la tabla durante la operación?
e) ¿Qué comprobarías antes y después?

**Ejercicio 4. Diagnóstico de la causa.** Indica la causa probable y la corrección:

a) Todas las tablas de la base empezaron a crecer a la vez el lunes.
b) Una sola tabla crece y el registro muestra `canceling autovacuum task` sobre ella.
c) Los índices crecen mucho más que la tabla en una tabla muy actualizada.
d) `pg_attribute` ocupa 12 GB en una aplicación con muchas tablas temporales.
e) Una tabla se duplicó el día de un despliegue que rellenó una columna nueva.
f) Un proceso nocturno ejecuta `UPDATE cliente SET activo = true` sobre toda la tabla.

**Ejercicio 5. Prevención y comparación.** Analiza:

a) Propón cinco medidas de prevención para una base con purgas y actualizaciones frecuentes.
b) Diseña cómo actualizar 200 millones de filas sin duplicar la tabla.
c) ¿Qué indicadores vigilarías para detectar la tendencia?
d) Compara PostgreSQL y Oracle en el origen de la hinchazón, la compactación en línea y los asesores.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Total − (vivas + sobrecoste estructural + relleno deliberado): lo que se recuperaría al reescribir. El relleno se reserva a propósito para actualizaciones HOT. |
| T2 | Versiones pendientes de limpiar frente a espacio ya liberado y registrado en el FSM. `VACUUM` para las primeras; el segundo se reutiliza o exige una reescritura para devolverlo. |
| T3 | P. ej.: autovacuum lento (las versiones no encuentran sitio), horizonte retenido (nada es eliminable), `UPDATE` masivo (duplica), no HOT (entradas en todos los índices), patrón cola. |
| T4 | Perjudica con recorridos secuenciales, caché escasa, índices grandes, copias y `VACUUM` largos. Tolerable si es moderada, se accede por índice y el espacio se reutilizará. |
| T5 | Exacta leyendo toda la tabla; aproximada omitiendo páginas *all-visible*; orientativa y casi gratis. Dependen de estadísticas recientes (`reltuples`, anchos medios). |
| T6 | Solo estima tuplas muertas, no el espacio libre ya limpiado (ni el de los índices). |
| T7 | Las filas vivas siguen repartidas por todas las páginas; `VACUUM` solo trunca las vacías del final. Se reduciría si las borradas ocuparan el final. |
| T8 | El FSM no refleja el espacio hasta que pasa `VACUUM`: si va retrasado, se amplía la tabla. |
| T9 | Tabla e índices, `ACCESS EXCLUSIVE` todo el tiempo, tamaño final; tabla e índices, bloqueos breves, tamaño final más registro de cambios; solo índices, bloqueos breves, tamaño del índice. |
| P1 | a) Algo más de 32 GB (vivas más sobrecoste y relleno). b) No: solo hay un 3 % de muertas; el 61 % ya está libre dentro del archivo. c) Si volverá a crecer y reutilizará el espacio. d) Sí: el problema es autovacuum u horizonte; `VACUUM` y corregir la causa. e) Lectura completa de 100 GB; `pgstattuple_approx` o estimación. |
| P2 | a) `pg_repack`/`pg_squeeze`. b) `VACUUM FULL` (segundos). c) `REINDEX CONCURRENTLY`. d) Nada: se reutilizará. e) `VACUUM FULL` en la ventana si la duración cabe. f) Particionado y eliminación de particiones. |
| P3 | a) Clave primaria o única no nula y la extensión instalada. b) ≥ 180 GB más el registro de cambios y margen para WAL. c) WAL equivalente a reescribirla: retraso de réplicas y archivado. d) DDL concurrente. e) Espacio, transacciones largas y réplicas; después tamaño, índices válidos y restos de una ejecución fallida. |
| P4 | a) Horizonte retenido (transacción, *slot*, réplica). b) DDL o bloqueos periódicos que lo cancelan: reprogramar y vaciar. c) Actualizaciones no HOT: `fillfactor`, revisar índices y `REINDEX CONCURRENTLY`. d) DDL intenso: reducir temporales y vacío de catálogos. e) `UPDATE` masivo en una transacción: por lotes. f) Actualiza filas que no cambian: `IS DISTINCT FROM`. |
| P5 | a) Autovacuum por tabla, horizonte despejado con tiempos máximos, HOT y `fillfactor`, particionado, lotes, evitar cambios nulos, claves secuenciales. b) Lotes confirmados con `VACUUM` entre ellos (y solo las filas que cambian). c) Tamaño y estimación por tabla en el tiempo, `n_dead_tup`, edad del horizonte, cancelaciones. d) Versiones en la tabla frente a HWM por borrados; extensiones frente a `SHRINK`/`MOVE ONLINE`/redefinición; no nativo frente a *Segment Advisor*. |

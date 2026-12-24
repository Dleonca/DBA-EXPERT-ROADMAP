# Examen diario — Semana 36, Día 2: EXPLAIN ANALYZE

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 36, Día 2: *EXPLAIN ANALYZE*), `FUNDAMENTALS/S36D2_EXPLAIN_ANALYZE.md`.
- **Motores involucrados:** PostgreSQL (Oracle solo como contraste general).
- **Temas incluidos (nivel de análisis profesional):**
  - Instrumentación y su sobrecarga.
  - Semántica de tiempos, filas y bucles.
  - Búferes, tiempos de E/S y WAL.
  - Información específica de cada nodo.
  - Secciones finales: planificación, disparadores, JIT y serialización.
  - Efectos secundarios y sesgos de medida.
  - `auto_explain` en producción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Mecánica de los métodos de unión → Semana 36, Día 3; causa de los errores de estimación → Día 4; estadísticas → Día 5.
  - `DBMS_XPLAN` y planes en Oracle → Semana 37.
  - Pruebas de carga → Semana 38; plataformas de monitorización → Semana 60.
  - Fases del planificador (Semana 36, Día 1) se dan por conocidas.

---

## Sección teórica

1. En `actual time=A..B rows=R loops=L`, ¿qué significa cada valor y cómo se obtiene el total del nodo?

2. ¿Cómo se calcula el tiempo propio de un nodo?

3. ¿Por qué medir tiempos puede alterar la medida? ¿Cómo se comprueba y se evita?

4. ¿Qué diferencia hay entre `shared hit` y `shared read`? ¿Implica el segundo una lectura de disco?

5. ¿Por qué un `SELECT` puede mostrar `dirtied` y `written`?

6. ¿Qué indican `Batches: 16 (originally 1)` y `Sort Method: external merge`?

7. Cita tres costes reales de una consulta que `EXPLAIN ANALYZE` no incluye por defecto.

8. ¿Qué precaución exige `EXPLAIN ANALYZE` sobre una sentencia de modificación?

9. ¿Qué aporta `auto_explain` y qué opción tiene mayor sobrecarga?

---

## Sección práctica

**Ejercicio 1. Interpretar un plan.**

```text
Nested Loop  (cost=0.43..900.10 rows=150) (actual time=0.06..5230.40 rows=90000 loops=1)
  -> Seq Scan on cliente c  (rows=5) (actual time=0.02..14.00 rows=3000 loops=1)
        Filter: (segmento = 'PYME' AND zona = 'SUR')
        Rows Removed by Filter: 197000
  -> Index Scan using pedido_cliente_ix on pedido p  (rows=30) (actual time=0.02..1.70 rows=30 loops=3000)
        Buffers: shared hit=60000 read=45000
        I/O Timings: shared read=4300.0
Execution Time: 5241.00 ms
```

a) Calcula el tiempo y las filas totales del lado interior.
b) Calcula el tiempo propio de la unión.
c) ¿En qué nodo nace el error de estimación y de cuánto es?
d) ¿Cuánto tarda de media cada página leída? ¿Qué sugiere?
e) ¿Resolvería el problema un índice sobre `cliente(segmento, zona)`?
f) ¿Qué alternativa probarías para comparar?

**Ejercicio 2. Paralelismo y filas por bucle.** Un plan muestra `Workers Planned: 4`, `Workers Launched: 1` y un `Parallel Seq Scan` con `rows=5000000 loops=2`.

a) ¿Cuántas filas se leyeron en total?
b) ¿Por qué `loops` es 2?
c) ¿Qué causa probable tiene la diferencia entre previstos y lanzados?
d) ¿Qué parámetros revisarías?
e) El plan funciona bien de noche y mal de día. ¿Por qué?

**Ejercicio 3. Asociar síntoma y causa.** Explica cada fragmento y propón una acción:

a) `Rows Removed by Filter: 12000000`, con 40 filas devueltas.
b) `Heap Blocks: exact=2100 lossy=88000`.
c) `Trigger for constraint linea_pedido_fk: time=48000 calls=1200` en un `DELETE` de `pedido`.
d) `Planning Time: 900 ms`, `Execution Time: 3 ms`.
e) Sección `JIT` con 700 ms en una consulta que tarda 850 ms.
f) `Index Only Scan … Heap Fetches: 990000`.

**Ejercicio 4. Medidas que no cuadran.** Explica cada caso y cómo lo comprobarías:

a) `EXPLAIN ANALYZE` tarda 90 s; la consulta normal, 50 s. Un nodo produce 20 millones de filas. Calcula la sobrecarga si cada fila requiere dos lecturas del reloj de 1.000 ns, y con 40 ns.
b) `EXPLAIN ANALYZE` tarda 200 ms; la aplicación espera 9 s y recibe 300.000 filas con documentos grandes.
c) La primera ejecución tarda 12 s y la segunda 0,4 s.
d) En `psql` tarda 5 ms con el valor literal; en la aplicación, 8 s.
e) En la versión 16 un nodo interior muestra `rows=0 loops=50000` y la unión devuelve 20.000 filas.

**Ejercicio 5. Capturar en producción.** Una función PL/pgSQL tarda a veces 30 s, sin patrón claro. El servidor procesa 6.000 transacciones por segundo.

a) Propón una configuración de `auto_explain`.
b) ¿Por qué `log_nested_statements` es esencial aquí?
c) ¿Cómo limitas la sobrecarga?
d) ¿Por qué `log_min_duration` no reduce el coste de instrumentar?
e) ¿Qué riesgo tiene registrar los valores de los parámetros?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Primera fila, última fila y filas, medias por bucle; se multiplican por `L`. |
| T2 | Su total menos el total de sus hijos, cada uno por sus bucles. |
| T3 | Se lee el reloj por cada fila. `pg_test_timing`; `TIMING OFF`. |
| T4 | Encontrada en `shared_buffers` o pedida al sistema operativo, cuya caché puede tenerla. |
| T5 | Fija bits de pista y puede tener que escribir páginas sucias ajenas para liberar búferes. |
| T6 | La tabla *hash* se dividió porque la estimación falló; la ordenación no cupo en memoria. |
| T7 | Red, conversión y envío del resultado, lectura de TOAST no usado y tiempo del cliente. |
| T8 | La ejecuta: usar `BEGIN` y `ROLLBACK`; secuencias y efectos externos no se deshacen. |
| T9 | Planes de sentencias reales sin intervención. `log_analyze` con tiempos. |
| P1 | a) 1,70 × 3.000 ≈ 5.100 ms; 90.000 filas. b) ≈ 116 ms. c) En `cliente`: 5 frente a 3.000, ×600. d) ≈ 0,1 ms: caché del sistema o SSD rápido. e) Apenas: ahorra unos 14 ms, aunque sus estadísticas no corrigen la correlación. f) `SET LOCAL enable_nestloop = off` y comparar el tiempo real. |
| P2 | a) 10 millones. b) Líder y un trabajador. c) No había procesos libres. d) `max_parallel_workers` y `max_worker_processes`. e) De día otras consultas consumen los trabajadores. |
| P3 | a) Falta un índice adecuado. b) *Bitmap* degradado: más `work_mem` o consulta más selectiva. c) Clave foránea sin índice en `linea`. d) Muchas tablas, particiones o índices: simplificar o reutilizar el plan. e) El JIT no compensa: subir `jit_above_cost` o desactivarlo para ese caso. f) Mapa de visibilidad atrasado: `VACUUM`. |
| P4 | a) 40 s, coherente con la diferencia; con 40 ns, 1,6 s. `pg_test_timing` o `TIMING OFF`. b) Serialización, TOAST y red: `SERIALIZE` (17+) y medir el cliente. c) Caché fría: comparar `shared read`. d) Plan genérico, otro tipo de dato o parámetros de sesión distintos: `auto_explain`. e) Redondeo: 0,4 filas por bucle. |
| P5 | a) Umbral de unos segundos, `log_analyze`, `log_buffers`, `log_timing = off` y formato útil. b) Sin él solo se ve la llamada a la función. c) `sample_rate` bajo, sin tiempos, y activación temporal o por usuario. d) No se sabe de antemano cuál será lenta: se instrumentan todas las muestreadas. e) Datos personales en el log: restringir longitud y acceso. |

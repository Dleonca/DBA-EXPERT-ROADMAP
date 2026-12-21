# Examen diario — Semana 13, Día 3: Planes de ejecución

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 13, Día 3: *Planes de ejecución*), `FUNDAMENTALS/S13D3_PLANES_EJECUCION.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de lectura e interpretación):**
  - El plan como árbol; reglas de lectura (de dentro hacia fuera, tubería frente a nodos bloqueantes, ejecuciones múltiples).
  - Métodos de acceso (completo, índice, solo índice, bitmap, recorrido completo del índice, salto, particiones).
  - Métodos de unión (bucles anidados, hash, merge, semi y anti unión) y el error típico del bucle anidado subestimado.
  - Otras operaciones (ordenación, agregación, límite, `SubPlan`/`InitPlan`, `Memoize`, CTE, paralelismo, ventana).
  - Plan estimado frente a plan real; `EXPLAIN PLAN` sin *bind peeking*; plan genérico (`GENERIC_PLAN`).
  - `EXPLAIN` y sus opciones; anatomía de una línea en PostgreSQL (`cost`, `rows`, `loops`, `Index Cond` frente a `Filter`, `Buffers`, `Heap Fetches`, `Batches`).
  - `DBMS_XPLAN` y sus formatos; anatomía del plan de Oracle (`Starts`, `E-Rows`, `A-Rows`, `access`/`filter`, `Note`, `Plan hash value`).
  - Fuentes de planes históricos; método de lectura en siete pasos; errores típicos; el coste no es tiempo; sobrecarga de la medición.
  - Terminología comparada; herramientas de visualización y confidencialidad; del plan a la acción.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Transacciones complejas → Semana 13, Día 4.
  - Parámetros de memoria (`work_mem`, PGA) → Semana 15; VACUUM y mapa de visibilidad en operación → Semana 17.
  - AWR, ASH y SQL Monitor en profundidad → Semanas 22 y 23.
  - Internals del planificador → Semanas 27 a 30; CBO de Oracle → Semana 32.
  - Índices avanzados → Semana 35; hints, SQL Plan Management y perfiles → Semanas 36 y 37.
  - Paralelismo → Semana 38; particionamiento → Semana 68.

---

## Sección teórica

1. Explica por qué un plan se lee de dentro hacia fuera. ¿Qué diferencia hay entre nodos en tubería y nodos bloqueantes, y qué efecto tiene un `Limit`?

2. ¿Qué hijo de un *hash join* construye la tabla hash en cada motor? ¿Qué significa que un nodo se ejecute muchas veces y cómo se ve en cada motor?

3. Compara bucles anidados, hash join y merge join: cuándo es bueno y cuándo malo cada uno. ¿Cuál es el error más dañino de un plan?

4. ¿Por qué el plan estimado puede no coincidir con el usado en ejecución en cada motor? ¿Qué fuente es la fiable en Oracle?

5. Explica `EXPLAIN (ANALYZE)` en PostgreSQL. ¿Qué precaución hay que tomar con un `UPDATE`? ¿Qué aportan `BUFFERS`, `SETTINGS` y `GENERIC_PLAN`?

6. Explica la diferencia entre `Index Cond` y `Filter` en PostgreSQL, y entre `access` y `filter` en Oracle. ¿Qué indica un `Rows Removed by Filter` alto?

7. Explica la diferencia de semántica de las filas reales entre `actual rows` en PostgreSQL y `A-Rows` en Oracle. ¿Cómo se comparan con las estimaciones en cada motor?

8. ¿Por qué el coste no es tiempo? ¿Para qué sirve y para qué no?

9. ¿Qué requisito hay para obtener estadísticas reales por operación en Oracle? ¿Qué información crítica puede aparecer en la sección `Note` y qué indica el `Plan hash value`?

---

## Sección práctica

**Ejercicio 1. Interpretar una línea de PostgreSQL.**

```text
Index Scan using pedido_cliente_idx on pedido p  (cost=0.43..812.55 rows=210 width=48) (actual time=0.040..6.100 rows=190 loops=40)
  Index Cond: (cliente_id = c.cliente_id)
  Filter: (estado = 'PENDIENTE'::text)
  Rows Removed by Filter: 2100
  Buffers: shared hit=8400 read=120
```

a) Explica el significado de los dos valores de `cost` y de `rows=210`.
b) Calcula las filas reales totales y el tiempo total aproximado del nodo.
c) ¿Qué indica `Rows Removed by Filter`? Propón la mejora.
d) Interpreta `shared hit` y `read`.
e) ¿Es buena la estimación de este nodo? Justifica.

**Ejercicio 2. Interpretar un plan de Oracle.** En un plan con `ALLSTATS LAST`, la línea 4 (`TABLE ACCESS BY INDEX ROWID BATCHED PEDIDO`, con `filter("P"."ESTADO"='PENDIENTE')`) tiene `Starts = 30.000`, `E-Rows = 8`, `A-Rows = 210.000`; su padre es `NESTED LOOPS` y la línea 2 (lado exterior) estimó 25 filas y devolvió 30.000.

a) Compara estimación y realidad en la línea 4 aplicando la regla de Oracle.
b) ¿Dónde está el origen del error y cómo lo localizas con el método?
c) ¿Qué método de unión habría sido más adecuado y por qué?
d) ¿Qué causas de la estimación errónea investigarías?
e) ¿Qué formato de `DISPLAY_CURSOR` usarías para ver los valores de enlace observados y las indicaciones que reproducen el plan?

**Ejercicio 3. Errores típicos.** Indica el problema y la solución para cada patrón:

a) `Sort Method: external merge Disk: 850000kB`.
b) `Hash` con `Batches: 16`.
c) `Index Only Scan` con `Heap Fetches: 1200000`.
d) `SubPlan` con `loops=500000`.
e) `PARTITION RANGE ALL` en una consulta que filtra por un mes.
f) `filter(TO_NUMBER("CODIGO")=12345)`.
g) `Workers Planned: 4, Workers Launched: 0`.
h) `Bitmap Heap Scan` con `Heap Blocks: lossy=9000`.

**Ejercicio 4. Método y fuentes.** Analiza:

a) Describe los siete pasos del método de lectura de un plan con estadísticas reales.
b) ¿Por qué hay que buscar el primer nodo con un error grande empezando por las hojas?
c) ¿Cómo calculas el tiempo propio de un nodo?
d) ¿Cómo obtendrías el plan de una ejecución pasada y el historial de planes en cada motor?
e) ¿Cómo verías el plan de una sesión en ejecución en Oracle?

**Ejercicio 5. Medición y acción.** Analiza:

a) Compara la sobrecarga de `EXPLAIN`, `EXPLAIN ANALYZE`, `STATISTICS_LEVEL = ALL` y `auto_explain.log_analyze`. ¿Qué precauciones tomarías?
b) La aplicación usa sentencias preparadas y su consulta va lenta, pero `EXPLAIN` con constantes muestra un buen plan. ¿Qué ocurre y cómo lo compruebas?
c) Indica la acción preferente para: estimación errónea por correlación, acceso ineficiente con estimación correcta, plan correcto con memoria insuficiente, plan inestable.
d) ¿Qué precaución hay que tomar al usar visualizadores web de planes?
e) La nota del plan dice que se usó una línea base de planes. ¿Cómo afecta a tu análisis?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Los hijos producen las filas para el padre. Tubería: entrega a medida que recibe; bloqueantes (Sort, Hash, agregación hash) necesitan toda la entrada. Limit detiene a los hijos. |
| T2 | Oracle: el primer hijo; PG: el hijo `Hash` (el segundo). El lado interior de un bucle anidado se ejecuta por cada fila exterior: `loops` / `Starts`. |
| T3 | NL: exterior pequeño e índice interior, primeras filas; malo con exterior grande. Hash: entradas grandes por igualdad; malo si no cabe en memoria o sin igualdad. Merge: entradas ordenadas; malo si hay que ordenar mucho. Error típico: NL por subestimar el exterior. |
| T4 | Oracle: EXPLAIN PLAN sin bind peeking y todo como VARCHAR2; ejecución adaptativa → `DISPLAY_CURSOR`. PG: EXPLAIN con constantes = plan personalizado, mientras la aplicación puede usar uno genérico. |
| T5 | Ejecuta y da tiempos, filas y loops reales. Los cambios se aplican: BEGIN … ROLLBACK. BUFFERS = lecturas; SETTINGS = parámetros no por defecto; GENERIC_PLAN = plan con $n. |
| T6 | Acceso: acota la búsqueda; filtro: se aplica después de leer. Un descarte alto indica que el índice no cubre la condición: índice compuesto. |
| T7 | PG: promedio por bucle (multiplicar por loops); Oracle: total (comparar con E-Rows × Starts). |
| T8 | Unidades internas para comparar planes de la misma sentencia en la misma base; no predice segundos ni compara sentencias. |
| T9 | `GATHER_PLAN_STATISTICS` o `STATISTICS_LEVEL=ALL`. Note: estadísticas dinámicas, línea base o perfil, plan adaptativo, retroalimentación. Un valor de plan hash distinto indica un plan distinto. |
| P1 | a) Coste de arranque y total, acumulados con los hijos; filas estimadas por ejecución. b) 190×40 = 7.600 filas; 6,1×40 ≈ 244 ms. c) Filas leídas y descartadas: índice (cliente_id, estado). d) Páginas en shared_buffers frente a leídas del SO. e) Sí: 210 frente a 190 por bucle. |
| P2 | a) 8×30.000 = 240.000 frente a 210.000: correcta. b) El error está en la línea 2 (25 frente a 30.000): se buscan las discrepancias desde las hojas. c) Hash join, por la cardinalidad real grande del exterior. d) Estadísticas obsoletas, correlación, sesgo, fuera de rango. e) `+PEEKED_BINDS`, `+OUTLINE`. |
| P3 | a) Ordenación en disco: menos filas, índice que dé el orden, memoria de sesión. b) La hash no cabe: memoria o revisar la estimación. c) Mapa de visibilidad desactualizado: VACUUM. d) Subconsulta correlacionada: reescribir como unión o semiunión. e) Sin poda: predicado sobre la clave sin funciones. f) Conversión implícita: tipos coherentes. g) Faltan trabajadores paralelos. h) El bitmap no cupo en work_mem: recheck. |
| P4 | a) Total → dónde saltan tiempo o lecturas → estimado vs real desde las hojas → causa → decisiones derivadas → accesos → memoria. b) Los errores de los nodos superiores derivan del primero. c) El suyo menos el de sus hijos (son acumulados). d) PG: auto_explain, pg_store_plans; Oracle: `DBA_HIST_SQL_PLAN`, `DBA_HIST_SQLSTAT` por plan hash, Statspack. e) `V$SQL_PLAN` por SQL_ID/CHILD de V$SESSION, SQL Monitor. |
| P5 | a) Solo planificación; ejecución completa con sobrecarga de tiempos (TIMING OFF); sobrecarga por operación (no a nivel de sistema); todas las sentencias (muestrear). b) Plan genérico: `EXPLAIN (GENERIC_PLAN)` o auto_explain. c) Estadísticas extendidas; índice o reescritura; memoria de sesión; atacar la causa (estadísticas, binds) o línea base. d) Contienen nombres y valores: anonimizar. e) El plan está guiado, lo que explica por qué no cambia. |

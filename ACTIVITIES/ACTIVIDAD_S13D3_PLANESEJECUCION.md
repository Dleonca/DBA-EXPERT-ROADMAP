# Actividad práctica — Semana 13, Día 3: Planes de ejecución

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S13D3_PLANES_EJECUCION.md`).

1. **Leer un plan.** Analiza este fragmento de un plan de PostgreSQL obtenido con `EXPLAIN (ANALYZE, BUFFERS)` y responde:

   ```text
   Hash Join  (cost=..  rows=120) (actual time=0.9..8450.2 rows=1840000 loops=1)
     Hash Cond: (l.pedido_id = p.pedido_id)
     ->  Seq Scan on linea l  (rows=9500000) (actual rows=9500000 loops=1)
           Buffers: shared hit=2100 read=148000
     ->  Hash  (rows=40) (actual rows=610000 loops=1)
           Buckets: 1024  Batches: 64
           ->  Index Scan using ix_pedido_fecha on pedido p  (rows=40) (actual rows=610000 loops=1)
                 Index Cond: (fecha >= '2026-01-01')
   ```

   - a) Identifica el orden en que se ejecutan las operaciones y cuál es el nodo hoja de cada rama.
   - b) Encuentra la primera estimación errónea, cuantifica el error y explica cómo se propaga hacia arriba.
   - c) Explica qué indican los 64 lotes (*batches*) del hash y qué relación tienen con la memoria de trabajo.
   - d) Propón qué revisarías primero para corregir el plan.

2. **Estimado frente a real.** Explica la diferencia entre el plan estimado y el plan real en cada motor, cómo obtienes cada uno (`EXPLAIN` / `EXPLAIN ANALYZE`; `EXPLAIN PLAN` / `DBMS_XPLAN.DISPLAY_CURSOR` con estadísticas de ejecución) y por qué `EXPLAIN PLAN` puede mostrar en Oracle un plan distinto del que realmente se ejecuta cuando hay variables de enlace. Explica también por qué el costo no es tiempo y qué sobrecarga puede introducir la medición.

3. **Errores típicos que revela un plan.** Para cada observación en un plan, explica qué problema indica y qué acción propondrías:
   - a) Un *nested loop* con `loops=250000` sobre un acceso a índice en la rama interna.
   - b) Una ordenación con método "external merge" en disco.
   - c) Una tabla particionada por mes en la que se recorren las 60 particiones para una consulta de un solo mes.
   - d) Una subconsulta que aparece como `SubPlan` ejecutada una vez por cada fila de la consulta externa.
   - e) Un recorrido completo de una tabla grande que devuelve solo 3 filas.

4. **Terminología y planes históricos.** Construye una tabla que compare el nombre de las operaciones principales en ambos motores (recorrido completo, acceso por índice, acceso solo al índice, hash join, nested loop, merge join, ordenación, agregación). Después describe cómo compararías en Oracle el plan actual de una sentencia con el que tenía la semana pasada (fuentes de planes históricos y qué licencia requieren) y qué equivalente podrías tener en PostgreSQL.

# Actividad práctica — Semana 36, Día 4: Cardinalidad

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S36D4_CARDINALIDAD.md`).

## 1. ¿De dónde sale la estimación?

Para cada predicado, indica qué tipo de estimación usa el planificador (MCV, histograma, selectividad por defecto, unión, agregación) y qué riesgo tiene:

a) `WHERE pais = 'CO'` siendo `CO` uno de los valores más frecuentes.
b) `WHERE importe BETWEEN 100 AND 200`.
c) `WHERE lower(correo) = 'ana@ejemplo.com'` sin estadísticas de expresión.
d) `WHERE ciudad = 'Medellín' AND pais = 'CO'`.
e) `GROUP BY ciudad, pais`.
f) Una función que devuelve un conjunto, sin `ROWS` declarado.

## 2. El nodo más profundo

Un plan de 12 nodos es lento en el nodo superior. El primer nodo donde la estimación se separa de la realidad en más de un orden de magnitud es un recorrido de `facturas` con filtro `estado = 'ANULADA' AND motivo = 'DUPLICADO'`. Siguiendo el método del material, describe qué revisarías en `pg_stats`, qué corrección aplicarías y cómo verificarías el efecto. Explica por qué no se empieza por el nodo más lento.

## 3. Lo que no tiene solución estadística

Una consulta une `pedidos` con `clientes` y filtra `clientes.segmento = 'VIP'` y `pedidos.canal = 'TIENDA_VIP'`, dos condiciones muy correlacionadas entre tablas. Explica por qué las estadísticas extendidas no ayudan aquí y qué alternativas propone el material (diseño, consultas separadas, planes robustos).

## 4. Casos frecuentes

Propón la corrección para cada caso y justifica:

a) Un proceso ETL carga una tabla temporal de 5 millones de filas y la une inmediatamente con otras tablas.
b) `WHERE date_trunc('day', creado) = '2026-03-01'`.
c) Una CTE materializada grande en medio de una consulta compleja.
d) Un DBA quiere crear estadísticas extendidas para todos los pares de columnas de la base.

Compara al final los mecanismos de PostgreSQL y Oracle para corregir errores de cardinalidad.

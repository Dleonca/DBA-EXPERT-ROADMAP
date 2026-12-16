# Examen diario — Semana 1, Día 4: OLTP y OLAP

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 1, Día 4: *OLTP y OLAP*), `FUNDAMENTALS/S1D4_OLTP_OLAP.md`.
- **Motores involucrados:** el tema es transversal. PostgreSQL y Oracle Database aparecen como motores capaces de atender ambas cargas, y sus diferencias se mencionan a nivel conceptual (índices de bitmap nativos en Oracle frente a *bitmaps* en memoria en PostgreSQL; Database In-Memory como ejemplo de HTAP).
- **Temas incluidos (nivel conceptual e introductorio):**
  - OLTP y OLAP como tipos de carga de trabajo, no como tipos de motor, con sus características y su tabla comparativa.
  - Arquitectura típica OLTP: esquema normalizado, B-Tree, restricciones y concurrencia.
  - Modelo dimensional: tablas de hechos y dimensiones, esquema estrella y copo de nieve.
  - Data Warehouse y ETL frente a ELT; diferencia entre OLAP y Data Warehouse.
  - Procesamiento de una transacción OLTP y de una consulta OLAP, y la contención al mezclarlas.
  - ACID a nivel de definición en OLTP; MVCC solo a nivel de propósito.
  - Operaciones del cubo (roll-up, drill-down, slice, dice, pivot); MOLAP, ROLAP y HOLAP; HTAP.
  - Lectura (no redacción) de los ejemplos ilustrativos: transacción, consulta en estrella, `ROLLUP`, vista materializada e índice de bitmap.
  - Criterios profesionales: separar cargas, indexar y mantener según la carga, frescura de los datos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Modelo ER, claves y normalización 1FN–BCNF → Semana 2 (Mes 1).
  - Transacciones (`BEGIN`, `COMMIT`, `ROLLBACK`) en la práctica → Semana 4, Día 5.
  - Funciones analíticas y vistas materializadas en SQL (creación y refresco) → Semana 6 (Mes 2).
  - ACID en profundidad, MVCC, niveles de aislamiento y bloqueos → Semana 11 (Mes 3).
  - WAL y redo log → Semanas 20 y 29 (Meses 5 y 7).
  - Tipos de índices (B-Tree avanzado, bitmap, GIN/GiST) y su diseño → Semana 35 (Mes 9).
  - Planificador, paralelismo y planes de ejecución → Semanas 32 y 36 (Mes 9).
  - Réplicas de lectura → Semana 44 (Mes 11).
  - OLTP avanzado, OLAP, Data Warehouse, Data Marts y modelado dimensional en profundidad (SCD, granularidad, Database In-Memory) → Semana 66 (Mes 17).
  - Particionamiento → Semana 67, Día 4 (Mes 17).
  - No se pide escribir consultas, DDL ni configuraciones.

---

## Sección teórica

1. El material insiste en que OLTP y OLAP son tipos de **carga de trabajo**, no tipos de motor. Explica esta diferencia y por qué es un error afirmar que "PostgreSQL es para OLTP y Oracle para OLAP".

2. Describe cuatro características de una carga OLTP y cuatro de una carga OLAP, y explica la razón de diseño detrás de una de cada lista.

3. ¿Por qué un esquema normalizado favorece la integridad en escrituras frecuentes y, a la vez, no responde bien a consultas analíticas sobre millones de filas?

4. Explica qué contienen una **tabla de hechos** y una **tabla de dimensiones**. Compara el esquema estrella y el copo de nieve en normalización, complejidad de consultas y espacio.

5. Explica la diferencia entre **OLAP** y **Data Warehouse** según la precisión conceptual del material.

6. Compara **ETL** y **ELT**. ¿En qué tipo de arquitectura tiene sentido el segundo y por qué?

7. Explica por qué mezclar cargas OLTP y OLAP en el mismo sistema genera contención. Menciona al menos dos recursos por los que compiten.

8. Explica las diferencias entre **MOLAP**, **ROLAP** y **HOLAP** en cuanto a dónde se almacenan los datos y su compromiso entre rapidez y flexibilidad.

9. ¿Qué es **HTAP**? ¿Por qué el material afirma que no sustituye, por ahora, a la separación clásica en la mayoría de entornos empresariales?

---

## Sección práctica

**Ejercicio 1. Clasificar cargas.** Indica si cada operación corresponde a una carga OLTP u OLAP y qué característica del material lo justifica:

a) Registrar el pago de una factura en el sistema de cobros.
b) Comparar la rentabilidad por región entre los últimos tres años.
c) Actualizar el inventario tras cada venta en caja.
d) Un panel de gerencia con ventas mensuales por categoría de producto.
e) Consultar el saldo de una cuenta antes de autorizar una transferencia.
f) Detectar tendencias estacionales de demanda a partir de cinco años de pedidos.

**Ejercicio 2. Operaciones sobre el cubo.** Sobre un cubo de ventas con las dimensiones tiempo, producto y ciudad, identifica qué operación (roll-up, drill-down, slice, dice o pivot) representa cada petición de un analista:

a) "Pasa de ventas por día a ventas por mes."
b) "Muéstrame solo el año 2025."
c) "Quiero ver las ventas de 2024 y 2025 en Bogotá y Medellín, solo de electrónica."
d) "Del total anual de Cali, baja al detalle por mes."
e) "Pon las ciudades en columnas y los productos en filas."

**Ejercicio 3. Leer los ejemplos.** Observa estos fragmentos, del mismo nivel que los ejemplos ilustrativos del material:

```sql
-- (1)
UPDATE inventario SET stock = stock - 2 WHERE producto_id = 501;

-- (2)
SELECT df.anio, dp.categoria, SUM(fv.total_venta)
FROM fact_ventas fv
JOIN dim_fecha df ON df.id = fv.id_fecha
JOIN dim_producto dp ON dp.id = fv.id_producto
GROUP BY ROLLUP (df.anio, dp.categoria);
```

a) Clasifica cada fragmento como OLTP u OLAP y justifica según el volumen de filas y el tipo de acceso.
b) ¿Qué operación del cubo aplica `ROLLUP` en el fragmento (2)?
c) ¿Qué tipo de índice sugiere el material para el fragmento (1) y cuál para filtrar por categoría en el (2)? Explica la diferencia de cardinalidad.
*(No se pide escribir consultas ni crear índices.)*

**Ejercicio 4. Separar cargas.** Una empresa ejecuta sus reportes de gerencia directamente sobre la base transaccional primaria. Cada mañana, mientras se generan los reportes, las ventas en caja se vuelven lentas.

a) Explica la causa técnica según el material.
b) Propón tres alternativas de separación física descritas en el material y una ventaja de cada una.
c) Si se adopta un Data Warehouse alimentado por ETL nocturno, ¿qué compromiso debe comunicarse a quienes consultan los reportes?

**Ejercicio 5. Mantenimiento y diseño según la carga.** Para cada decisión, indica si es más propia de OLTP, de OLAP o de ambas, y justifica:

a) Vigilar de cerca bloqueos y concurrencia ante escrituras frecuentes.
b) Planificar ventanas de carga ETL y refrescos de vistas materializadas.
c) Particionar por fecha una tabla de hechos para descartar datos irrelevantes.
d) Usar índices B-Tree selectivos sobre claves foráneas.
e) Usar una vista materializada para una agregación costosa que se consulta cada hora, y definir su frecuencia de actualización.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Lo que cambia entre OLTP y OLAP es el modelado, la indexación y la configuración, no el motor. Ambos motores pueden atender las dos cargas; la aptitud depende del diseño del esquema y de la configuración. |
| T2 | OLTP: transacciones cortas, alta concurrencia, predominio de escrituras, datos actuales, ACID, esquema normalizado. OLAP: lectura intensiva, grandes volúmenes, datos históricos, análisis multidimensional, esquema dimensional, actualización periódica. La justificación debe ser causal. |
| T3 | La normalización evita la redundancia y hace que cada actualización ocurra en un solo lugar. Las consultas analíticas, en cambio, necesitan combinar muchas tablas y agregar grandes volúmenes, lo que resulta costoso. |
| T4 | Hechos = medidas numéricas y claves foráneas; dimensiones = atributos descriptivos para filtrar y agrupar. Estrella: dimensiones desnormalizadas, menos *joins*, más espacio. Copo de nieve: dimensiones parcialmente normalizadas, más *joins*, menos redundancia. |
| T5 | OLAP es el enfoque de procesamiento (la carga); el Data Warehouse es la estructura de almacenamiento que suele soportarlo. Se puede hacer OLAP sin un DW y un DW puede servir otros propósitos. |
| T6 | ETL transforma antes de cargar; ELT carga en bruto y transforma después en el destino. ELT tiene sentido en plataformas en la nube con gran capacidad de cómputo. |
| T7 | Las consultas analíticas largas compiten con las transacciones cortas por la caché de buffers, el ancho de banda de E/S y, en algunos modelos, los bloqueos. Una consulta analítica puede retrasar transacciones urgentes. |
| T8 | MOLAP: cubo precalculado, muy rápido pero con coste de construcción y menos flexible. ROLAP: directamente sobre el modelo relacional, flexible pero dependiente del motor. HOLAP: combina ambos. |
| T9 | HTAP sirve ambas cargas sobre los mismos datos sin un ETL separado (fila más columnar). La separación clásica sigue dominando por madurez, previsibilidad y menor complejidad operativa. |
| P1 | a) OLTP; b) OLAP; c) OLTP; d) OLAP; e) OLTP (SELECT puntual dentro de una operación); f) OLAP. Cada una con la característica que la justifica. |
| P2 | a) Roll-up; b) slice; c) dice; d) drill-down; e) pivot. |
| P3a | (1) OLTP: escritura puntual por clave sobre una fila. (2) OLAP: agregación de muchas filas de la tabla de hechos combinada con dimensiones. |
| P3b | Roll-up: genera subtotales por año, además del detalle por año y categoría. |
| P3c | B-Tree para búsquedas puntuales sobre columnas de alta cardinalidad (`producto_id`); bitmap para columnas de baja cardinalidad como la categoría, con soporte nativo en Oracle. No se exige sintaxis. |
| P4a | Contención por recursos compartidos entre la carga analítica y la transaccional. |
| P4b | Réplica de solo lectura, Data Warehouse separado o entorno específico de *reporting*, cada uno con una ventaja coherente (aislar la carga, modelo orientado a análisis, etc.). |
| P4c | Frescura: los datos reflejan la última carga, no el instante presente, y debe comunicarse para evitar interpretaciones erróneas. |
| P5 | a) OLTP; b) OLAP; c) OLAP (descartar datos; en OLTP el particionado sirve más bien al ciclo de vida); d) OLTP; e) OLAP, con una estrategia de refresco definida y comunicada. |

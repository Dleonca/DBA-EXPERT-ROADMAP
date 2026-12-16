# Actividad práctica — Semana 66, Día 2: OLAP

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S66D2_OLAP.md`).

## 1. OLTP frente a OLAP

Compara OLTP y OLAP en patrón de acceso, volumen por consulta, concurrencia, modelo de datos, índices y medida del rendimiento. Para cada consulta, indica si es OLTP u OLAP y qué técnica física la favorecería (índice, particionado y poda, paralelismo, columnar, agregado):

a) Obtener un pedido por su número.
b) Ventas por región y mes de los últimos tres años.
c) Comparar las ventas de cada mes con las del mismo mes del año anterior.
d) Subtotales por categoría y total general.

## 2. Diseño físico analítico

Diseña la tabla de hechos de ventas de 3.000 millones de filas en PostgreSQL: particionado por fecha, índices BRIN, paralelismo, gestión de `work_mem` por rol analítico y estadísticas tras cada carga. Explica por qué `work_mem` alto global es peligroso en consultas paralelas y por qué las vistas materializadas de PostgreSQL no se usan automáticamente.

## 3. Oracle como motor analítico

Diseña el soporte analítico equivalente en Oracle: particionado, índices bitmap y star transformation, vistas materializadas con reescritura de consultas y Database In-Memory. Indica qué opciones requieren licencia y por qué los índices bitmap no son aptos para DML concurrente.

## 4. Cargas mixtas y motores especializados

a) Una base atiende el OLTP y, a la vez, informes analíticos que degradan la aplicación. Propón cómo separar las cargas y gestionar los recursos.
b) Explica los riesgos de ejecutar analítica en réplicas (cancelaciones, retraso de la limpieza en el primario).
c) Explica cuándo PostgreSQL u Oracle son adecuados como motores analíticos y cuándo conviene un motor especializado.
d) Usa la lista de comprobación del material para revisar una consulta analítica lenta.

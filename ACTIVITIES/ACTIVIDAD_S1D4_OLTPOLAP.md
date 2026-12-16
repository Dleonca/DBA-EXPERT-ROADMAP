# Actividad práctica — Semana 1, Día 4: OLTP y OLAP

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S1D4_OLTP_OLAP.md`).

1. **Clasificación de cargas.** Para cada una de las siguientes operaciones de una cadena de farmacias, decide si corresponde a una carga OLTP u OLAP. Justifica en una línea usando al menos dos características de la tabla comparativa del material (operaciones predominantes, volumen procesado, tipo de datos, usuarios típicos).
   - a) Registrar la venta de un medicamento en la caja de una sucursal.
   - b) Comparar las ventas de antigripales de los últimos tres inviernos por ciudad.
   - c) Descontar del inventario de una sucursal las unidades vendidas.
   - d) Calcular qué categoría de productos dejó más margen por región el año pasado.
   - e) Consultar si un cliente tiene puntos acumulados antes de aplicarle un descuento.
   - f) Preparar el tablero mensual que revisa la gerencia con tendencias de compra.

2. **Del modelo operativo al modelo dimensional.** Esa cadena de farmacias registra sus ventas en tablas normalizadas (clientes, sucursales, productos, ventas y detalle de venta). Diseña en Markdown un esquema estrella para analizar sus ventas: nombra la tabla de hechos con sus medidas y al menos cuatro tablas de dimensiones con sus atributos principales. Después decide si convertirías una de tus dimensiones a copo de nieve y justifica tu decisión con la tabla comparativa estrella frente a copo de nieve.

3. **Operaciones sobre el cubo.** Usando el esquema que diseñaste en el punto 2, describe una necesidad concreta de un analista para cada una de las operaciones roll-up, drill-down, slice, dice y pivot. En cada caso, indica qué dimensión y qué nivel de detalle intervienen. No escribas SQL; describe la operación en una o dos líneas.

4. **Decisión de arquitectura.** La gerencia pide que el tablero del punto 1-f se calcule consultando directamente la base de datos de cajas en horario de atención, para que "siempre esté al día". Redacta una recomendación breve (un párrafo) en la que expliques qué problema técnico causaría, qué alternativa propones (réplica de lectura, Data Warehouse con ETL/ELT o vista materializada) y qué compromiso sobre la frescura de los datos debería aceptar la gerencia con tu alternativa.

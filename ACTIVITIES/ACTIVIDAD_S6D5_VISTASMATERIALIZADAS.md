# Actividad práctica — Semana 6, Día 5: Vistas materializadas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S6D5_VISTAS_MATERIALIZADAS.md`).

1. **Frescura frente a costo.** Para cada necesidad de una cadena de supermercados, decide si usarías una vista materializada y, en ese caso, qué estrategia de refresco (programado, al confirmar, al ejecutar cada sentencia o en tiempo real) y en qué motor es posible cada opción. Justifica quién paga el costo en cada caso (las escrituras, las lecturas o el refresco):
   - a) Panel de ventas por tienda y día que la gerencia revisa cada mañana.
   - b) Stock disponible por producto que la tienda en línea consulta en cada compra y debe ser exacto.
   - c) Informe mensual de márgenes por categoría sobre 3 años de ventas.
   - d) Resumen de ventas por hora que un equipo consulta en tiempo casi real, donde la tabla de ventas recibe 2 000 inserciones por segundo.

2. **Refresco en PostgreSQL.** La vista materializada `mv_ventas_dia` tarda 15 minutos en refrescarse y los usuarios se quejan de que el panel queda bloqueado durante el refresco. Explica qué bloqueo toma `REFRESH MATERIALIZED VIEW` sin `CONCURRENTLY`, qué requisito tiene la opción `CONCURRENTLY` y qué costo añade. Describe también cómo programarías el refresco, cómo delegarías el permiso de refresco a un rol que no es propietario (PostgreSQL 17+) y cómo refrescarías de forma consistente tres vistas materializadas que dependen unas de otras.

3. **Refresco incremental en Oracle.** Se quiere que `mv_ventas_dia` en Oracle se refresque de forma incremental (`FAST`). Explica qué necesita el motor para saber qué filas cambiaron (registros de vista materializada), qué herramienta del material usarías para comprobar si la vista admite refresco rápido y qué tipo de consultas suele impedirlo. Explica también qué es la reescritura de consultas (*query rewrite*), qué beneficio tiene para consultas que no nombran la vista materializada y cómo verificarías que se está aplicando.

4. **Costos ocultos y comunicación.** Un equipo propone crear 25 vistas materializadas para acelerar todos los informes. Elabora una lista de los costos ocultos que el material describe (espacio, índices, carga del refresco, registros de cambios en las tablas base, dependencias ante cambios de esquema) y una política para decidir cuándo crear una vista materializada frente a las alternativas del material. Indica cómo comunicarías a los usuarios la antigüedad de los datos que están viendo.

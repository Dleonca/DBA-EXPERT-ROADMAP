# Actividad práctica — Semana 7, Día 4: Triggers

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S7D4_TRIGGERS.md`).

1. **Elegir momento y nivel.** Para cada requisito de un sistema de inventario, decide el tipo de trigger (`BEFORE` o `AFTER`, por fila o por sentencia, con o sin condición `WHEN`, con tablas de transición o no) y qué debe devolver la función de trigger. Justifica cada decisión:
   - a) Rellenar automáticamente la columna `modificado_en` en cada actualización de `producto`.
   - b) Convertir a mayúsculas el código de producto antes de guardarlo.
   - c) Registrar en una tabla de auditoría los valores anteriores y nuevos solo cuando cambia el precio.
   - d) Auditar una carga masiva de 500 000 filas con un único registro por sentencia y no uno por fila.
   - e) Impedir que se borren productos con movimientos de stock.

2. **El contador desnormalizado.** El equipo quiere mantener con un trigger la columna `bodega.total_unidades`, actualizada en cada `INSERT` en `movimiento_stock`, y además una única fila con el "total de unidades de toda la empresa". Explica, según el material, qué efecto tendrá sobre la concurrencia y sobre `VACUUM` cuando decenas de transacciones inserten movimientos al mismo tiempo, y propone dos alternativas del material con sus ventajas.

3. **Validación entre tablas.** Una regla exige que la suma de las cantidades de las líneas de un traslado coincida con la cantidad declarada en la cabecera del traslado. Explica por qué un trigger por fila normal no sirve si las líneas se insertan en varias sentencias dentro de la misma transacción, y describe cómo usarías un trigger de restricción diferido para validarla al confirmar. Indica qué problema de concurrencia debe tenerse en cuenta en este tipo de validación.

4. **Triggers en la operación diaria.** Analiza y decide:
   - a) Un trigger sobre `producto` actualiza `categoria`, que tiene un trigger que actualiza `producto`: describe el riesgo y cómo evitarías la recursión.
   - b) Hay que cargar 20 millones de filas históricas y los triggers de auditoría hacen la carga 10 veces más lenta. Explica cómo desactivarías solo los triggers de usuario, qué riesgos asumes y qué comprobarías después.
   - c) La tabla se replica con replicación lógica: explica qué triggers se ejecutan en el suscriptor por defecto.
   - d) Describe qué consulta harías al catálogo para obtener el inventario de triggers de una base de datos heredada.

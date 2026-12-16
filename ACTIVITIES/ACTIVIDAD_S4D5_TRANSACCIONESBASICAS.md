# Actividad práctica — Semana 4, Día 5: Transacciones básicas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S4D5_TRANSACCIONES_BASICAS.md`).

1. **Identificar anomalías.** Para cada escenario de una tienda en línea, identifica la anomalía de concurrencia que se produce (lectura sucia, lectura no repetible, lectura fantasma, actualización perdida o sesgo de escritura) y el nivel de aislamiento mínimo que la evitaría. Después indica si `READ COMMITTED`, `REPEATABLE READ` o `SERIALIZABLE` la evitan en PostgreSQL y en Oracle Database, según las tablas del material.
   - a) Dos procesos leen el stock de un producto (5 unidades), restan 1 en la aplicación y escriben 4; deberían quedar 3.
   - b) Un informe cuenta los pedidos del día al principio y al final de su transacción y obtiene números distintos porque entraron pedidos nuevos.
   - c) La regla es que siempre haya al menos un almacén abierto; dos administradores cierran, cada uno, uno de los dos almacenes abiertos al mismo tiempo, creyendo que el otro sigue abierto.
   - d) Una consulta muestra el precio de un producto, otra sesión lo cambia y confirma, y al volver a leerlo en la misma transacción aparece otro precio.

2. **Mismo código, resultados distintos.** Un procedimiento de carga ejecuta: `INSERT` de un pedido válido, `INSERT` de un pedido con clave duplicada (falla) e `INSERT` de otro pedido válido, y termina con `COMMIT`. Predice qué queda guardado en PostgreSQL y en Oracle Database y explica la causa. Después rediseña la secuencia con *savepoints* para que, en PostgreSQL, se guarden los dos pedidos válidos aunque falle el duplicado, describiendo dónde pondrías cada *savepoint* y qué harías al detectar el error.

3. **Prevenir la actualización perdida.** Para el escenario 1-a, describe cuatro soluciones distintas según el material (actualización atómica, bloqueo pesimista, bloqueo optimista y aislamiento más alto). Para cada una, indica en qué situación de la tienda la elegirías, qué coste o riesgo introduce (esperas, *deadlocks*, reintentos) y qué tendría que hacer la aplicación si la operación falla.

4. **Transacciones en la operación diaria.** Analiza y propone una acción para cada situación:
   - a) Una aplicación Java (con autocommit activado por defecto) ejecuta una transferencia de saldo con dos `UPDATE` separados; a veces el saldo descontado no aparece en la cuenta destino.
   - b) Una herramienta de consultas en Python dejó una sesión con una transacción abierta desde ayer en PostgreSQL. Explica qué recursos retiene, qué efecto tiene sobre el mantenimiento y qué protección configurarías.
   - c) Diez procesos trabajadores toman tareas pendientes de la misma tabla y se bloquean entre sí esperando las mismas filas. Explica cómo reorganizarías la consulta que toma las tareas para que cada trabajador obtenga filas distintas sin esperar.

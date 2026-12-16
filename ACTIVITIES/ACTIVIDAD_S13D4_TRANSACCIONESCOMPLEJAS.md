# Actividad práctica — Semana 13, Día 4: Transacciones complejas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S13D4_TRANSACCIONES_COMPLEJAS.md`).

1. **Diseñar una transferencia segura.** Diseña la transacción de una transferencia entre dos cuentas de una billetera digital, en ambos motores, cumpliendo: no se permite saldo negativo, no puede haber *deadlocks* entre transferencias cruzadas (A→B y B→A al mismo tiempo), y si la aplicación reintenta por un corte de conexión, la transferencia no se aplica dos veces. Describe el orden de las sentencias, cómo y en qué orden bloquearías las filas, dónde validarías el invariante del saldo y cómo implementarías la idempotencia.

2. **Invariantes y trabajo oculto.** Para cada invariante de un sistema de inventario, decide dónde lo protegerías (restricción, actualización condicional, bloqueo, aislamiento serializable) y justifica:
   - a) El stock disponible nunca es negativo.
   - b) Un pedido solo puede pasar de 'PAGADO' a 'ENVIADO', nunca de 'CANCELADO' a 'ENVIADO'.
   - c) Las facturas deben numerarse sin huecos.

   Para la c), explica por qué una secuencia no garantiza ausencia de huecos y cómo afecta a la concurrencia la solución del material (numerar al final de la transacción). Enumera además el trabajo oculto que puede alargar una transacción (triggers, claves foráneas, índices, llamadas externas) y cómo afecta al tiempo que se mantienen los bloqueos.

3. **Transacciones entre bases.** Una transacción debe actualizar a la vez una tabla local y una tabla en otra base de datos. Analiza: (a) en Oracle, con un enlace de base de datos, qué es una transacción distribuida, qué es una transacción dudosa (*in-doubt*) y qué haría el DBA con ella; (b) en PostgreSQL, con `postgres_fdw`, qué riesgo existe si falla la confirmación en la base remota después de confirmar la local. Propón un diseño que evite la necesidad de una transacción distribuida.

4. **Subtransacciones y pruebas bajo concurrencia.** Analiza y propone acción:
   - a) Un procedimiento PostgreSQL procesa 10 000 elementos dentro de una transacción con un savepoint por elemento y el sistema se degrada, sobre todo en las réplicas. Explica la causa.
   - b) Diseña una prueba de concurrencia con `pgbench` para el punto 1: qué script usarías, con cuántos clientes y qué comprobarías al final (invariantes, *deadlocks*, errores de serialización).
   - c) Aplica la lista de comprobación de revisión de diseño del material a la transferencia del punto 1 e indica qué puntos cumple y cuáles quedan pendientes.

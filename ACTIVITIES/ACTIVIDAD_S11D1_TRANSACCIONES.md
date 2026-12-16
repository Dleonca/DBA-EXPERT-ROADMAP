# Actividad práctica — Semana 11, Día 1: Transacciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S11D1_TRANSACCIONES.md`).

1. **Transacción de base de datos frente a transacción de negocio.** Una agencia de viajes vende paquetes que incluyen vuelo, hotel y seguro. La reserva del vuelo se hace en un sistema externo, el hotel en la base propia y el seguro en otro servicio. El cliente puede tardar hasta 15 minutos en pagar. Explica por qué no puedes cubrir todo el proceso con una sola transacción de base de datos y diseña la solución combinando las técnicas del material: concurrencia optimista para la parte larga, una saga con acciones de compensación para los servicios externos y el patrón *outbox* para publicar el evento "paquete vendido" de forma atómica con la reserva.

2. **El camino crítico del `COMMIT`.** Un proceso de carga inserta 2 millones de filas confirmando cada fila y tarda 3 horas; con confirmaciones cada 10 000 filas tarda 6 minutos. Explica, según el material, qué trabajo se repite en cada `COMMIT` (escritura y sincronización del log), por qué la latencia de sincronización del almacenamiento domina el tiempo y qué aporta la confirmación agrupada cuando hay muchas sesiones concurrentes. Indica qué métricas revisarías en cada motor para medir las transacciones por segundo, la proporción de reversiones y la latencia del `COMMIT`.

3. **La ambigüedad del `COMMIT`.** La aplicación envía `COMMIT` de un pago y la conexión se corta antes de recibir la respuesta. Explica por qué la aplicación no sabe si el pago quedó confirmado y qué ocurre si simplemente lo reintenta. Diseña cómo resolverías la ambigüedad en PostgreSQL (por ejemplo, con una clave de idempotencia o consultando el estado de la transacción) y explica qué ofrecen Transaction Guard y Application Continuity en Oracle.

4. **Transacciones, pools y réplicas.** Analiza y propone acción:
   - a) Con un pool en modo transacción, una aplicación ejecuta `SET search_path` al conectar y después falla al encontrar sus tablas en algunas peticiones.
   - b) Un usuario guarda su perfil y, al recargar la página, que lee de una réplica asíncrona, no ve el cambio. Describe una técnica para "leer lo que uno escribió".
   - c) Una transacción de 4 horas abierta en el primario: explica qué efecto tiene sobre la replicación lógica o la captura de cambios.
   - d) Un servicio coordina dos bases con XA: indica qué riesgo operativo introducen las transacciones distribuidas que quedan pendientes.

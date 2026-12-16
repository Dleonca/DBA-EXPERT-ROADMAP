# Actividad práctica — Semana 67, Día 1: Sistemas distribuidos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S67D1_SISTEMAS_DISTRIBUIDOS.md`).

## 1. Las falacias en la práctica

Para cada supuesto de un equipo de desarrollo, identifica la falacia de los sistemas distribuidos que incumple y la consecuencia que tendría en una base de datos replicada:

a) "La réplica está en la misma red, así que siempre está disponible."
b) "La latencia entre regiones es despreciable."
c) "Si el nodo no responde, es que está caído."
d) "Ordenamos las escrituras de dos regiones por la hora del servidor."
e) "El ancho de banda entre CPD es ilimitado para enviar el WAL."

## 2. Modelos de fallo y cercado

Explica por qué un nodo no puede distinguir entre otro nodo caído, lento o aislado, y cómo afecta a la elección de los timeouts. Describe qué es el cercado (*fencing*) y los tokens de época, y explica cómo evitan que un antiguo líder siga escribiendo tras una partición. Relaciónalo con el quórum de un clúster etcd para Patroni (tamaño, dominios de fallo, número par de nodos).

## 3. Replicación y particionamiento

a) Compara los modelos de replicación de líder único, multilíder y por consenso en consistencia, latencia de escritura y disponibilidad, y elige uno para un sistema de pagos y otro para un catálogo de productos replicado en tres regiones.
b) Explica la diferencia entre replicación y particionamiento como ejes de distribución.
c) Explica por qué no usarías relojes de pared para ordenar escrituras y qué alternativas propone el material (LSN/SCN, relojes lógicos).

## 4. Transacciones distribuidas

a) Explica cómo funciona el 2PC y qué problema causa una transacción preparada en duda (en PostgreSQL y en Oracle por database link).
b) Diseña una saga con compensación para "reservar stock, cobrar y confirmar pedido" en servicios distintos, y explica qué aporta el patrón outbox.
c) Explica cuándo conviene distribuir y enumera errores frecuentes de diseño según el material.
d) Explica qué observabilidad necesita un sistema distribuido.

# Actividad práctica — Semana 38, Día 4: Latencia

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S38D4_LATENCIA.md`).

## 1. Medias que engañan

Un informe dice: "latencia media del alta de pedido: 40 ms". El histograma muestra que el 97 % de las transacciones tarda menos de 20 ms y el 1 % más de 900 ms. Explica por qué la media es engañosa, qué percentiles presentarías y por qué no se pueden promediar los p99 de distintos intervalos para obtener el p99 del día.

## 2. Presupuesto de latencia

El objetivo es "alta de pedido p99 < 300 ms a carga punta". Descompón ese presupuesto entre capas (cliente, red, aplicación, pool, base de datos, `COMMIT`), indica qué parte asignarías a la base de datos y cómo medirías cada capa en PostgreSQL y en Oracle. Propón una medida del material para reducir los viajes de ida y vuelta.

## 3. Colas y utilización

Un pool de conexiones tiene 20 conexiones y la base atiende cada transacción en 10 ms de media.

- Usa la ley de Little para estimar la capacidad máxima de transacciones por segundo del pool.
- Explica qué ocurre con la latencia cuando la utilización pasa del 70 % al 95 % y por qué.
- Indica qué margen de utilización recomienda el material para los recursos críticos.

## 4. Causas de la latencia de cola

Para cada observación, identifica la causa probable de la latencia de cola y la acción:

a) Picos de latencia cada 15 minutos que coinciden con los *checkpoints*.
b) p99 de `COMMIT` muy alto mientras la media es baja.
c) Picos durante la ejecución de autovacuum en una tabla grande.
d) Las mediciones de `pgbench` en carga cerrada no muestran los picos que sí ven los usuarios (omisión coordinada).
e) Una propuesta de poner `synchronous_commit = off` en todo el servidor para bajar el p99.

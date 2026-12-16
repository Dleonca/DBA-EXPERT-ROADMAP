# Actividad práctica — Semana 68, Día 3: Latencia

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S68D3_LATENCIA.md`).

## 1. Órdenes de magnitud

Usando la regla del material (aproximadamente 1 ms de RTT por cada 100 km de fibra), estima el RTT mínimo entre: dos zonas de la misma región (pocos km), Bogotá–Medellín, Bogotá–Miami y Bogotá–Madrid. Explica por qué ningún software puede eliminar esa latencia y qué implica para la replicación síncrona y el consenso.

## 2. Viajes de ida y vuelta

Tras un failover, el primario queda en otra zona a 2 ms de RTT de la aplicación. Una operación de alta de pedido ejecuta 45 sentencias individuales y pasa de 60 ms a 150 ms. Explica por qué, calcula aproximadamente el impacto de los viajes y propone técnicas del material para reducirlo (lotes, una sola sentencia, procedimientos, modo pipeline, fetch por lotes).

## 3. Presupuesto de latencia

Construye un presupuesto de latencia para una transacción con objetivo p99 de 100 ms: cliente, red, pool, ejecución de consultas, commit (con replicación síncrona a otra zona) y respuesta. Explica qué ocurre si se exige replicación síncrona a otra región y por qué reducir la durabilidad para ganar latencia es una decisión de negocio.

## 4. Medir y diagnosticar

a) Explica por qué se miden percentiles de extremo a extremo y no solo la media del servidor, y qué es la latencia de cola en sistemas replicados.
b) Describe cómo diagnosticarías si la latencia está en la base de datos o fuera (eventos de espera, tiempos del servidor frente al cliente).
c) Explica qué es el producto ancho de banda × retardo y cómo limita el rendimiento en enlaces con mucho retardo.
d) Diseña una medición del coste de la replicación síncrona en el commit.

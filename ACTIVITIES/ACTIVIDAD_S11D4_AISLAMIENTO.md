# Actividad práctica — Semana 11, Día 4: Aislamiento

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S11D4_AISLAMIENTO.md`).

1. **Clasificar anomalías y elegir nivel.** Para cada escenario de un sistema de reservas de un teatro, identifica la anomalía (lectura no repetible, sesgo de lectura, fantasma, actualización perdida, sesgo de escritura) y el nivel mínimo que la evita en PostgreSQL y en Oracle, considerando cómo implementa cada motor sus niveles:
   - a) Un informe suma las butacas vendidas por sector en dos consultas y el total no cuadra porque entre ambas se confirmó una venta.
   - b) Dos taquilleros venden la misma butaca leyendo primero que está libre.
   - c) La regla es que siempre debe quedar al menos un acomodador asignado por función; dos acomodadores se dan de baja a la vez.
   - d) Un proceso cuenta las reservas pendientes, decide y luego inserta una fila de control; otra transacción inserta una reserva nueva entre medias.

2. **Sesgo de escritura paso a paso.** Describe el escenario 1-c con una línea de tiempo de dos transacciones. Explica por qué el aislamiento de instantánea no lo detecta, cómo lo detecta SSI en PostgreSQL (dependencias de lectura-escritura y estructura peligrosa) y por qué el `SERIALIZABLE` de Oracle no lo evita. Propone dos formas de proteger la regla en Oracle con lectura confirmada, según las técnicas del material.

3. **Lógica de reintento.** Una aplicación pasa a `SERIALIZABLE` en PostgreSQL y empieza a recibir errores de serialización; en Oracle recibe `ORA-08177`. Escribe en pseudocódigo un bucle de reintento correcto, indicando qué errores reintentar, qué parte de la operación se repite (la transacción completa, incluidas las lecturas), cuántos intentos permitir y qué espera aplicar entre intentos. Explica por qué un informe largo de solo lectura puede usar una transacción `READ ONLY DEFERRABLE` en PostgreSQL para no fallar ni provocar fallos.

4. **Instantáneas en funciones y réplicas.** Analiza y explica:
   - a) En Oracle, una consulta en `READ COMMITTED` que llama en cada fila a una función PL/SQL que consulta otra tabla puede ver datos de distintos instantes. Explica por qué y cómo lo evitarías.
   - b) En PostgreSQL, explica qué instantánea ve una función `VOLATILE` frente a una `STABLE` dentro de una sentencia.
   - c) Explica qué niveles de aislamiento se pueden usar en una réplica de lectura de cada motor y qué limitaciones tiene `SERIALIZABLE` en ellas.
   - d) Resume en una tabla el costo de cada nivel (esperas, abortos, memoria) para justificar por qué la mayoría de los sistemas usa lectura confirmada por defecto.

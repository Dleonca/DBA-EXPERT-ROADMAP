# Actividad práctica — Semana 66, Día 1: OLTP avanzado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S66D1_OLTP_AVANZADO.md`).

## 1. Fuentes de contención

Para cada síntoma de un sistema OLTP, identifica la fuente de contención y propone un patrón de diseño del material para resolverla:

a) Todas las transacciones actualizan una fila de "contador de pedidos del día".
b) Esperas sobre el bloque más a la derecha del índice de una clave generada por secuencia (Oracle).
c) Varios trabajadores toman la misma tarea de una tabla de cola y se bloquean entre sí.
d) Dos usuarios editan la misma ficha de cliente y uno sobrescribe los cambios del otro.
e) Un reintento de la aplicación duplica un pago.
f) La aplicación debe publicar un evento solo si la transacción se confirma.

## 2. Aislamiento y concurrencia

Compara cómo implementan MVCC PostgreSQL y Oracle, y qué ofrece cada nivel de aislamiento en ambos motores. Explica qué es el *write skew*, por qué el serializable de Oracle no lo evita y cómo lo abordarías. Indica qué deben hacer las aplicaciones ante errores de serialización.

## 3. Claves, commit y mantenimiento

a) Compara secuencias, identidades, UUID aleatorios y UUID v7 como claves de tablas OLTP grandes, y explica el efecto de los UUID aleatorios en índices y caché.
b) Explica qué cuesta una confirmación y cómo influyen el commit asíncrono y la replicación síncrona en la latencia y la durabilidad.
c) Explica cómo favorecerías las actualizaciones HOT en PostgreSQL y qué efecto tienen las transacciones largas en el vacuum (PostgreSQL) y el undo (Oracle).
d) Explica cuándo aporta el particionado en OLTP.

## 4. Diagnóstico, pruebas y escalado

a) Describe cómo diagnosticarías la contención en ambos motores.
b) Diseña una prueba de carga realista (distribuciones sesgadas, picos, percentiles) con una transacción personalizada.
c) Ordena las etapas de escalado del material y justifica por qué no se empieza por el sharding.
d) Explica cómo protegerías el OLTP de las consultas analíticas.

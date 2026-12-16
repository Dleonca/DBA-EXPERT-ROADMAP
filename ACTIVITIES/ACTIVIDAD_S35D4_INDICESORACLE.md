# Actividad práctica — Semana 35, Día 4: Índices Oracle

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S35D4_INDICES_ORACLE.md`).

## 1. Elegir el tipo de índice

Elige el tipo de índice de Oracle para cada caso y justifica:

a) Tabla OLTP de pedidos consultada por cliente y rango de fechas.
b) Consultas `WHERE UPPER(apellido) = :ap`.
c) Inserciones masivas concurrentes con clave de secuencia, sin consultas por rango de la clave.
d) Almacén de datos con filtros combinados sobre columnas de baja cardinalidad y cargas por lotes nocturnas.
e) Tabla de parámetros leída siempre por su clave primaria.
f) Tabla particionada por mes cuyas consultas siempre incluyen la fecha.
g) Solo se necesita indexar los tres últimos meses de una tabla particionada de 10 años.

## 2. *Bitmap* en OLTP

Un equipo creó un índice *bitmap* sobre la columna `estado` de una tabla de pedidos con mucha concurrencia de DML, y empezaron los bloqueos y deadlocks. Explica el mecanismo ("el bloqueo que no se ve") y qué harías.

## 3. *Clustering factor*

Un índice sobre `fecha_alta` tiene un *clustering factor* cercano al número de filas, aunque los datos se insertan aproximadamente en orden de fecha en un tablespace ASSM. El optimizador lo ignora.

Explica qué mide el *clustering factor*, por qué ASSM puede distorsionarlo en este caso, cómo lo corregirías con `TABLE_CACHED_BLOCKS` y qué efecto esperarías en los planes.

## 4. Gobierno del inventario

a) Antes de eliminar un índice que parece no usarse, describe el procedimiento con índices invisibles y qué fuente de uso consultarías.
b) Un índice basado en funciones produce estimaciones erróneas. Explica qué estadística falta y cómo la recopilarías.
c) Evalúa: usar clave inversa en una columna consultada por rangos; índices globales en una tabla donde se truncan particiones cada semana; compresión avanzada de índices sin licencia.
d) Compara la indexación de tablas particionadas en Oracle y en PostgreSQL.

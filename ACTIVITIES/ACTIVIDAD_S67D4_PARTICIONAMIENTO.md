# Actividad práctica — Semana 67, Día 4: Particionamiento

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S67D4_PARTICIONAMIENTO.md`).

## 1. ¿Particionar y cómo?

Para cada tabla, decide si particionarías, con qué método (rango, lista, hash, compuesto) y con qué clave, y justifica con el propósito (ciclo de vida, poda, mantenimiento, contención):

a) Eventos de auditoría de 5.000 millones de filas, consultados por fecha y purgados tras 2 años.
b) Clientes de una aplicación multipaís, consultados casi siempre por país.
c) Tabla de sesiones con muchas inserciones concurrentes y sin consultas por rango.
d) Tabla de parámetros de 500 filas.
e) Pedidos y sus líneas, que deben purgarse juntos.

## 2. Poda y diseño

Una consulta `WHERE date_trunc('day', creado) = '2026-03-01'` sobre una tabla particionada por `creado` recorre todas las particiones. Explica por qué falla la poda, cómo reescribirías la consulta y cómo verificarías la poda en el plan. Explica además por qué en PostgreSQL las claves únicas deben incluir la clave de partición y qué ocurre con los índices globales en Oracle durante las operaciones de partición.

## 3. Coste y operaciones

a) Explica el coste de tener demasiadas particiones (planificación, bloqueos) y cómo dimensionarías el número.
b) Diseña la creación y retención automáticas con pg_partman.
c) Explica cómo separarías una partición sin bloquear las consultas en PostgreSQL 14+.
d) Diseña el ciclo de vida de los datos con particiones (compresión, solo lectura, archivo, borrado) e indica las licencias de Oracle implicadas.

## 4. Hacia la distribución

a) Explica por qué el reparto con hash mod N obliga a mover casi todos los datos al cambiar N y qué alternativas existen.
b) Explica por qué las claves monótonas generan puntos calientes en un reparto por rangos.
c) Explica qué es el particionamiento vertical y cuándo lo usarías.
d) Explica qué decisiones del diseño local facilitan un futuro sharding (coubicación).

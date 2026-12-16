# Actividad práctica — Semana 24, Día 4: Bloat

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S24D4_BLOAT.md`).

## 1. Medir antes de actuar

Una consulta de estimación rápida indica que la tabla `historial_precios` tiene un 70 % de hinchazón. Antes de intervenir:

- ¿Por qué no tomarías esa cifra como exacta?
- ¿Qué función usarías para confirmarlo y cuál evitarías en horas de carga sobre una tabla de 900 GB?
- ¿Qué componentes del espacio (tuplas vivas, muertas, espacio libre, TOAST, índices) revisarías y por qué?

## 2. ¿Por qué no se reduce?

Explica, con base en el funcionamiento interno descrito en el material, estos dos fenómenos que un desarrollador no entiende:

a) Borró el 60 % de las filas de una tabla con un `DELETE` y el tamaño en disco no cambió.
b) La tabla siguió creciendo aunque, según él, "tenía espacio libre de sobra".

## 3. Elegir el método

Elige el método de eliminación más adecuado para cada caso y justifica:

a) Tabla de 50 GB con un 40 % de tuplas muertas recientes y autovacuum atrasado.
b) Tabla de 300 GB con mucho espacio libre tras una purga, que no puede bloquearse en horario laboral.
c) Tabla pequeña de configuración, con ventana de mantenimiento disponible.
d) Solo los índices de una tabla están hinchados.
e) Una tabla de logs que se purga cada mes con un `DELETE` de 20 millones de filas.

Indica en qué caso decidirías **no actuar**, aunque la hinchazón sea alta.

## 4. Prevención

Diseña un plan de prevención para una aplicación que actualiza constantemente el estado de pedidos (incluidas columnas indexadas), usa UUID aleatorios como clave, purga datos con `DELETE` masivos y hace `UPDATE` que a menudo escriben el mismo valor. Para cada causa, propone la medida del material y el efecto esperado.

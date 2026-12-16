# Actividad práctica — Semana 30, Día 3: Bloat

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S30D3_BLOAT.md`).

## 1. Modelo de equilibrio

Explica con el modelo de equilibrio del material por qué el tamaño de una tabla refleja el **pico** de espacio muerto y no la situación actual. Después, interpreta estas tres series temporales (tamaño frente a filas vivas) y clasifícalas como **equilibrio sano**, **hinchazón heredada** o **hinchazón creciente**, indicando qué harías en cada caso:

a) El tamaño sube y baja ligeramente; las filas vivas son estables.
b) El tamaño es estable desde hace meses, pero el triple de lo que ocuparían las filas vivas.
c) El tamaño crece cada semana y las filas vivas no.

## 2. Una transacción olvidada

Un viernes a las 18:00 alguien deja abierta una transacción en una herramienta gráfica hasta el lunes. Describe la dinámica de la tabla `pedidos` durante el fin de semana (dónde se insertan las versiones nuevas, papel del FSM, qué hace autovacuum) y explica por qué, al cerrar la transacción el lunes, la tabla no vuelve a su tamaño anterior.

## 3. Fuentes ocultas

Una tabla parece sana, pero la base sigue creciendo. Explica cómo comprobarías la hinchazón de su TOAST y de sus índices, por qué cada uno es una fuente independiente, y cómo calculan los estimadores la hinchazón (y su margen de error).

## 4. Tabla de colas

Una tabla de colas recibe inserciones y borrados constantes, y su tamaño se multiplica por diez en horas punta. Analiza su dinámica según el material y propone un diseño y una configuración que eviten la hinchazón extrema. Compara brevemente cómo afectaría una transacción larga a una tabla similar en Oracle.

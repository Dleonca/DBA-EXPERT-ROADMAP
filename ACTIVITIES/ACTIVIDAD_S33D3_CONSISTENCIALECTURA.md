# Actividad práctica — Semana 33, Día 3: Consistencia de lectura

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S33D3_CONSISTENCIA_LECTURA.md`).

## 1. El algoritmo por bloque

Una consulta empieza en el SCN 5000 y lee un bloque cuya ITL muestra una transacción confirmada en el SCN 5200 y otra todavía activa. Describe paso a paso lo que hace Oracle para obtener la versión del bloque coherente con el SCN 5000 (ITL, tabla de transacciones, cadena de *undo*, clon CR) y qué estadísticas de sesión reflejarían ese trabajo.

## 2. Variantes de `ORA-01555`

Para cada caso, identifica la variante y la prevención adecuada:

a) Un informe de 5 horas falla; `V$UNDOSTAT` muestra `MAXQUERYLEN` mayor que la retención.
b) El informe falla aunque la retención parece suficiente; la tabla se cargó masivamente anoche y nadie la ha recorrido desde entonces.
c) Un proceso PL/SQL recorre un cursor sobre una tabla y confirma cada 1.000 filas actualizadas en la misma tabla.
d) Alguien propone aumentar el tamaño del segmento de *undo* porque el mensaje dice "too small".

Explica el concepto de cota superior del SCN al reutilizarse un *slot* y por qué explica errores aparentemente "imposibles".

## 3. Consultas lentas solo con escrituras

Un informe tarda 3 minutos de noche y 40 de día, cuando hay actividad de escritura intensa sobre la misma tabla. Diagnostica la causa con las estadísticas y esperas del material y propone dos alternativas operativas.

## 4. Serializable y comparación

a) Una aplicación usa aislamiento serializable y recibe `ORA-08177`. Explica la causa y qué debe hacer la aplicación.
b) Compara la consistencia de lectura de Oracle y PostgreSQL: dónde están las versiones, coste de leer datos muy modificados, qué ocurre cuando falta una versión y qué "precio" paga cada motor por su diseño.

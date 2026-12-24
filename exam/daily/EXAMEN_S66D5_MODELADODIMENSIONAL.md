# Examen diario — Semana 66, Día 5: Modelado dimensional

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 66, Día 5: *Modelado dimensional*), `FUNDAMENTALS/S66D5_MODELADO_DIMENSIONAL.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y carga):**
  - Proceso, grano, dimensiones y hechos.
  - Tipos de medidas y de tablas de hechos.
  - Estrella y copo de nieve.
  - Claves sustitutas y miembros especiales.
  - Dimensiones de cambio lento.
  - Implementación física y pruebas.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Diseño analítico completo → Semana 66, Día 6 (no se evalúa).
  - Particionamiento distribuido → Semana 67; JSONB y extensiones → Semana 69.
  - Normalización, particionado, OLAP, Data Warehouse y Data Marts (Semana 66, Días 2 a 4) se dan por conocidos.

---

## Sección teórica

1. ¿Qué es el grano y por qué se define primero?

2. ¿Qué diferencia hay entre un hecho y una dimensión?

3. ¿Qué diferencia hay entre medidas aditivas, semiaditivas y no aditivas?

4. ¿Por qué se usa una clave sustituta?

5. ¿Qué ventaja tiene la estrella frente al copo de nieve?

6. ¿Qué diferencia hay entre cambio lento de tipo 1 y de tipo 2?

7. ¿Para qué existe un miembro «desconocido»?

8. ¿Qué es una dimensión degenerada?

9. ¿Por qué se necesita una tabla de fechas si ya hay funciones de fecha?

---

## Sección práctica

**Ejercicio 1. Clasificar.** Indica el tipo de medida, tabla o dimensión:

a) Importe neto de una línea de venta
b) Existencias al final de cada día
c) Porcentaje de margen
d) Una fila por pedido que se actualiza al pagarlo, enviarlo y entregarlo
e) Asistencia de alumnos, sin importes
f) `dim_fecha` usada como fecha de pedido y de entrega

**Ejercicio 2. Diseñar una estrella.** Una cadena vende en tiendas. Quiere analizar ventas por día, producto, tienda, cliente y promoción.

a) Escribe el grano en una frase.
b) Lista las dimensiones, con tres atributos de cada una.
c) Lista cuatro medidas aditivas.
d) ¿Dónde guardas el número de ticket?
e) Una venta es anónima y sin promoción. ¿Qué claves guardas?

**Ejercicio 3. Detectar errores de cálculo.**

a) Las existencias del producto A son 100 el lunes, 80 el martes y 90 el miércoles. Un informe suma 270. Corrige.
b) La tienda 1 vende 1.000 con margen de 500. La tienda 2 vende 9.000 con margen de 900. Un informe promedia 50 % y 10 %. Calcula el margen real.
c) Una tabla mezcla líneas de ticket y totales del ticket. ¿Qué ocurre al sumar?
d) Una instantánea diaria incluye 20.000 productos y 50 almacenes. ¿Cuántas filas genera en 365 días?
e) Propón dos formas de manejar ese volumen.

**Ejercicio 4. Guardar la historia.** La clienta `C10` es «Básica» desde el 1 de enero de 2025 y pasa a «Premium» el 1 de junio de 2026.

a) Escribe las filas de la dimensión con tipo 2.
b) Una venta del 15 de mayo de 2026 llega el 10 de junio. ¿A qué versión se asocia?
c) Escribe la condición de unión que lo consigue.
d) ¿Qué mostraría el tipo 1 para las ventas de 2025?
e) Escribe los pasos SQL que cierran la versión anterior e insertan la nueva.
f) Se quiere analizar todo también por el segmento actual. ¿Qué añades?

**Ejercicio 5. Implementar y probar.**

a) ¿Cómo particionas e indexas la tabla de hechos en PostgreSQL y en Oracle?
b) ¿Por qué en Oracle se declaran claves ajenas con `RELY DISABLE NOVALIDATE` y qué riesgo hay?
c) Escribe una prueba que detecte clientes con más de una versión vigente.
d) Escribe una prueba que detecte hechos sin producto en la dimensión.
e) La carga usa `JOIN` interno con producto y entran menos filas que en el origen. Explica y corrige.
f) Llega una venta de un producto que aún no existe en la dimensión. ¿Qué haces?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Lo que representa una fila; condiciona todo lo demás. |
| T2 | Evento o medida; contexto para filtrar y agrupar. |
| T3 | Sumable siempre; no en el tiempo; nunca directamente. |
| T4 | Independencia del origen, historia y tamaño. |
| T5 | Menos uniones y más fácil de entender. |
| T6 | Sobrescribe; crea una versión nueva. |
| T7 | Evitar nulos y pérdida de filas al unir. |
| T8 | Identificador guardado en el hecho, sin tabla propia. |
| T9 | Festivos, periodos fiscales y atributos comunes. |
| P1 | a) Aditiva. b) Semiaditiva, instantánea periódica. c) No aditiva. d) Instantánea acumulativa. e) Sin hechos. f) Dimensión con roles. |
| P2 | a) Una fila por línea de ticket. b) Fecha, producto, tienda, cliente y promoción con atributos descriptivos. c) Unidades, bruto, descuento, neto o coste. d) En el hecho. e) Miembro desconocido y miembro sin promoción. |
| P3 | a) Último valor, 90, o media, 90. b) 14 %. c) Se cuenta doble: separar granos. d) 365 millones. e) Particiones, compresión, menos detalle antiguo o solo combinaciones útiles. |
| P4 | a) Dos claves; la primera acaba el 31 de mayo de 2026 y la segunda queda abierta. b) Básica. c) Código igual y fecha del hecho entre inicio y fin. d) Todas como Premium. e) `UPDATE` de fin y vigencia, e `INSERT`, en una transacción. f) Columna de segmento actual en todas las versiones. |
| P5 | a) Fecha en ambos; BRIN o B-tree, y bitmap locales. b) Informan al optimizador sin validar; datos incorrectos pueden dar resultados erróneos. c) Agrupar vigentes por código con más de una. d) `LEFT JOIN` o `NOT EXISTS`. e) Se pierden filas sin correspondencia: contarlas, apartarlas o usar desconocido. f) Crear miembro provisional y completarlo después. |

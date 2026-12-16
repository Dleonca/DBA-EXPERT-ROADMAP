# Actividad práctica — Semana 66, Día 5: Modelado dimensional

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S66D5_MODELADO_DIMENSIONAL.md`).

## 1. Proceso de diseño

Aplica el proceso de cuatro pasos de Kimball al proceso de negocio "devoluciones de productos" de una cadena de tiendas: elige el proceso, declara el grano (y justifica por qué atómico), identifica las dimensiones y define los hechos. Clasifica cada medida como aditiva, semiaditiva o no aditiva: importe devuelto, unidades devueltas, stock disponible al cierre, porcentaje de devolución.

## 2. Tipos de tablas de hechos y patrones

Elige el tipo de tabla de hechos (transacción, instantánea periódica, instantánea acumulativa, sin hechos) para cada necesidad y justifica:

a) Cada línea de venta.
b) El saldo de inventario por producto y tienda al final de cada día.
c) El ciclo de un pedido desde la recepción hasta la entrega, con fechas de cada hito.
d) La asistencia de alumnos a clases.

Después, explica qué patrón aplicarías: una fecha con varios papeles (pedido, envío, entrega), el número de factura sin atributos propios, varios indicadores de baja cardinalidad, atributos de cliente que cambian muy a menudo y un cliente con varias cuentas.

## 3. Dimensiones de cambio lento

Para la dimensión cliente, decide el tipo de SCD de cada atributo y justifica: nombre corregido por una errata, ciudad de residencia (importa analizar las ventas según dónde vivía el cliente en cada momento), segmento comercial actual y anterior, fecha de nacimiento. Explica qué implica el SCD tipo 2 en la carga de los hechos (búsqueda de la versión por fecha) y el uso de miembros especiales (desconocido, no aplica).

## 4. Implementación física y pruebas

a) Explica por qué se usan claves sustitutas y qué problema tienen las claves inteligentes de fecha en el particionado por intervalos numéricos.
b) Compara estrella y copo de nieve y elige uno justificando.
c) Diseña la implementación física en Oracle (particionado por fecha, índices bitmap, restricciones `RELY`) y explica el riesgo de `RELY` si la carga no garantiza la integridad.
d) Diseña las pruebas del modelo (grano, integridad, SCD, totales frente al origen) y enumera errores de diseño frecuentes, incluido mezclar granos.

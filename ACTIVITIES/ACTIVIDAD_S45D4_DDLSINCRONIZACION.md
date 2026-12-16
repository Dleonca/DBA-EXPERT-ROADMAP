# Actividad práctica — Semana 45, Día 4: DDL y sincronización

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S45D4_DDL_Y_SINCRONIZACION.md`).

## 1. El orden del despliegue

Para cada cambio de esquema en un entorno con replicación lógica, indica en qué orden lo aplicarías (publicador o suscriptor primero) y qué ocurre si se invierte el orden:

a) Añadir la columna `descuento` a `pedidos`.
b) Eliminar la columna `fax` de `clientes`.
c) Añadir en el suscriptor una columna `NOT NULL` sin valor por defecto.
d) Crear una tabla nueva que debe replicarse.

## 2. Diagnóstico de un error de esquema

La replicación se detiene y el registro del suscriptor indica que falta una columna. Explica la causa, cómo restablecerías el flujo y cómo evitarías que se repita (proceso de despliegue, registro de DDL en el publicador con un *event trigger*, comparación de columnas entre ambos lados).

## 3. Secuencias y corte

Vas a usar replicación lógica para actualizar de versión mayor. Redacta las etapas del procedimiento hasta el corte: esquema inicial, sincronización, verificación de retraso cero con el publicador sin escrituras, sincronización de secuencias (incluidas las de columnas identity), verificación de consistencia y redirección de la aplicación. Añade un plan de vuelta atrás con replicación inversa.

## 4. Consistencia y resincronización

a) Diseña una verificación de consistencia de una tabla entre publicador y suscriptor y explica su limitación (representación textual).
b) Explica cómo resincronizarías una sola tabla y qué implica para los consumidores durante el proceso.
c) Explica el efecto de las reescrituras de tablas y las cargas masivas en el publicador sobre la replicación.
d) Explica qué hay que considerar con `TRUNCATE` y claves foráneas en el suscriptor.

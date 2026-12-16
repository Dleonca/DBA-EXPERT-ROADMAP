# Actividad práctica — Semana 45, Día 3: Subscriptions

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S45D3_SUBSCRIPTIONS.md`).

## 1. Preparar y crear

Antes de crear una suscripción a una publicación con 40 tablas (una de ellas de 1 TB), describe qué preparas en el suscriptor (esquema, workers, permisos, conexión) y qué opciones de `CREATE SUBSCRIPTION ... WITH (...)` elegirías (por ejemplo, `disable_on_error`, `streaming`, copia inicial) justificando cada una.

## 2. Sincronización inicial

Explica paso a paso la sincronización inicial de una tabla (estados por tabla, workers de sincronización, paso a aplicación normal) y responde:

- ¿Por qué el suscriptor no es consistente entre tablas durante esta fase?
- ¿Qué impacto tiene la tabla de 1 TB en el publicador (WAL retenido, E/S)?
- ¿Qué alternativa ofrece `pg_createsubscriber` (17+) y qué necesita?
- ¿Cómo seguirías el avance de la sincronización?

## 3. Operación diaria

Para cada situación, indica la acción correcta:

a) Mantenimiento de dos horas en el suscriptor.
b) Se añadió una tabla nueva a la publicación.
c) La suscripción quedó deshabilitada por un error.
d) Un desarrollador escribe directamente en una tabla suscrita.
e) El retraso de la replicación lógica crece con transacciones grandes.

## 4. Retirar una suscripción

Describe cómo retirarías correctamente una suscripción cuando el publicador está accesible y cuando no lo está (desvincular el slot y limpiarlo después). Explica qué ocurre en el publicador si solo se deshabilita la suscripción y se olvida, y qué documentación mantendrías para cada suscripción.

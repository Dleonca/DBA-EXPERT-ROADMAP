# Actividad práctica — Semana 67, Día 2: Consistencia

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S67D2_CONSISTENCIA.md`).

## 1. Distinguir conceptos

Explica la diferencia entre la consistencia de la replicación, el aislamiento de las transacciones y la C de ACID. Ordena el espectro de modelos de consistencia del material y explica qué garantiza cada una de las garantías de sesión (leer tus escrituras, lecturas monótonas, etc.).

## 2. Lectura tras escritura

Un usuario cambia su contraseña y, en la siguiente pantalla, la aplicación lee de una réplica síncrona y sigue mostrando la contraseña antigua. Explica por qué una réplica "síncrona" puede devolver datos antiguos y compara las soluciones del material: pegajosidad al primario, lectura condicionada por LSN/SCN, `remote_apply` y `STANDBY_MAX_DATA_DELAY`. Indica el coste de cada una.

## 3. Elegir por tipo de dato

Asigna a cada dato una exigencia de consistencia (fuerte o eventual) y el endpoint desde el que se leería, justificando:

a) Saldo de una cuenta antes de autorizar un pago.
b) Número de "me gusta" de una publicación.
c) Estado de un pedido que el cliente acaba de confirmar.
d) Informe de ventas del mes anterior.
e) Inventario disponible en el momento de la compra.

## 4. Multilíder, replicación lógica y cachés

a) Explica qué se pierde cuando dos regiones resuelven un conflicto con *last writer wins* y por qué conviene evitar los conflictos en lugar de resolverlos por reloj.
b) Explica cómo la replicación lógica con varias suscripciones puede mostrar estados que nunca existieron en el origen.
c) Explica qué problemas de consistencia introducen las cachés.
d) Diseña una prueba de consistencia real bajo carga y durante un failover.
e) Explica qué opciones de Oracle requieren licencia en este contexto.

# Actividad práctica — Semana 45, Día 5: Conflictos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S45D5_CONFLICTOS.md`).

## 1. Tipos de conflicto

Para cada situación, indica el tipo de conflicto, si detiene la replicación o se omite silenciosamente, y qué riesgo tiene:

a) Llega un `INSERT` con una clave que ya existe en el suscriptor.
b) Llega un `UPDATE` de una fila que no existe en el suscriptor.
c) Llega un `DELETE` de una fila que ya fue borrada localmente.
d) El rol de la suscripción no tiene permiso sobre una tabla nueva.
e) En una topología bidireccional, dos nodos actualizan la misma fila a la vez.

Explica qué significa exactamente "la replicación se detiene" y qué ocurre en el publicador mientras tanto.

## 2. Resolver por orden de preferencia

La suscripción `sub_ventas` se detuvo por clave duplicada en `facturas`. Describe cómo diagnosticarías con el registro del suscriptor (tabla, operación, LSN de fin, tuplas) y aplica el orden de preferencia del material: corregir esquema o permisos, corregir el dato local, `SKIP` o resincronizar. Explica qué omite exactamente `SKIP` y por qué debe documentarse.

## 3. Prevención y detección

a) Propón cinco medidas de prevención de conflictos.
b) Diseña las alertas y la verificación periódica de divergencias silenciosas.
c) Explica qué requisito tiene la detección de conflictos `*_origin_differ` en la versión 18.

## 4. Multimaestro

Un equipo propone replicación bidireccional entre dos regiones para que ambas escriban en todas las tablas. Explica los riesgos (bucles, orígenes, "el último cambio gana", divergencias), qué condición mínima exigirías (particionado estricto de escrituras) y cómo funcionaría el ejemplo de bidireccional con particionado del material. Indica también qué ocurre con los triggers del suscriptor al aplicar cambios.

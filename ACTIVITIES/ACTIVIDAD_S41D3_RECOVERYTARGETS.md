# Actividad práctica — Semana 41, Día 3: Recovery targets

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S41D3_RECOVERY_TARGETS.md`).

## 1. Elegir el objetivo

Para cada escenario, elige el tipo de objetivo de recuperación (`time`, `xid`, `lsn`, `name`, `immediate`) y si usarías inclusión o exclusión, justificando:

a) Antes de un despliegue se creó un punto de restauración y el despliegue corrompió datos.
b) Se sabe que el error ocurrió "hacia las 16:05" y no hay más información.
c) Con `pg_waldump` se localizó el registro exacto del `DROP TABLE`.
d) Se necesita solo un clúster consistente del backup, sin aplicar WAL adicional.
e) Los registros de la aplicación muestran el identificador de la transacción errónea.

## 2. Precisión y concurrencia

En un sistema con 3.000 transacciones por segundo, el error ocurrió a las 10:15:32. Explica por qué un objetivo por tiempo es poco preciso en esta situación, qué ocurre con las transacciones concurrentes con el error, por qué los XID no indican el orden de confirmación y qué cuidados tendrías con la zona horaria del servidor.

## 3. Localizar el objetivo

Describe cómo usarías `pg_waldump` para localizar un `DROP TABLE` de la tabla `pagos` (qué información buscarías y cómo la traducirías en un objetivo), qué requisito de versión tiene `pg_waldump` y qué otras fuentes del material ayudan a determinar el objetivo. Explica también cómo avanzarías progresivamente durante una pausa si no estás seguro del punto exacto.

## 4. Timeline y acciones

a) Tras dos PITR anteriores, el clúster tiene varias *timelines*. Explica el riesgo de usar `latest` por defecto y cómo elegirías la correcta.
b) Explica qué hace cada valor de `recovery_target_action` y cuál usarías cuando hay intervención humana.
c) Indica qué pasa si se configuran dos objetivos a la vez, si se cambia el objetivo sin reiniciar o si se usa `pause` sin `hot_standby`.
d) Propón qué prepararías en el día a día para facilitar futuras recuperaciones.

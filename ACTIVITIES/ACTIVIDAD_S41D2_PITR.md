# Actividad práctica — Semana 41, Día 2: PITR

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S41D2_PITR.md`).

## 1. ¿PITR es posible?

Para cada situación, indica si se puede hacer una recuperación a un punto en el tiempo hasta las 14:30 de hoy y por qué:

a) Backup base de anoche a las 02:00 y archivado continuo sin huecos.
b) Backup base iniciado a las 14:00 y terminado a las 15:10.
c) Backup base de anoche y un hueco en el archivo de WAL entre las 09:00 y las 09:15.
d) Solo un `pg_dump` de anoche.
e) Backup base de hace 10 días, con una retención de WAL de 7 días.

## 2. Servidor original o auxiliar

A las 11:42, un proceso borró por error los movimientos de un único cliente en la base `contabilidad`. El resto de la actividad del clúster (otras bases y clientes) debe conservarse. Decide si harías el PITR sobre el servidor original o en un servidor auxiliar, justificando con el hecho de que PITR es de clúster completo, y describe cómo devolverías los datos recuperados a producción.

## 3. Procedimiento

Redacta el procedimiento de PITR en el servidor auxiliar: preservación del estado actual, restauración del backup base, configuración de recuperación (qué parámetros y qué archivo de señal), uso de `pause` para inspeccionar (y qué parámetro lo hace posible), promoción y extracción de datos. Indica qué efectos secundarios controlarías en el clúster recuperado (archivado, suscripciones, trabajos programados, conexiones de la aplicación).

## 4. Riesgos y RTO

a) Explica qué ocurre si la recuperación avanza más allá del punto deseado y por qué no se puede retroceder.
b) Explica qué es una nueva *timeline* tras la promoción y qué archivo se genera.
c) Estima los factores que determinan el RTO de un PITR (tamaño del backup, volumen de WAL, reaplicación monoproceso) y cómo lo medirías.
d) Si el PITR se hace sobre el clúster de producción, ¿qué harías inmediatamente después de promoverlo?

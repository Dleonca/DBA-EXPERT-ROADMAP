# Actividad práctica — Semana 44, Día 5: Lag

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S44D5_LAG.md`).

## 1. Fases del retraso

Explica las fases del retraso (envío, recepción, escritura, vaciado, aplicación) y relaciona cada una con un riesgo: pérdida de datos en un failover asíncrono, tiempo de promoción y frescura de las lecturas en la réplica. Indica qué columnas de `pg_stat_replication` usarías para medir cada fase en bytes y en tiempo.

## 2. Medir sin engañarse

Para cada observación, explica por qué puede llevar a una conclusión errónea y cómo la corregirías:

a) `now() - pg_last_xact_replay_timestamp()` marca 45 minutos a las 04:00, con el primario sin actividad.
b) `replay_lag` aparece como `NULL`.
c) El monitoreo del primario no muestra el standby remoto, que está desconectado.
d) El standby en cascada parece "al día" desde el primario.

Diseña una tabla de latido (heartbeat) y explica qué requisito de relojes tiene.

## 3. Diagnóstico por fase

Para cada caso, identifica la fase afectada, la causa probable y la acción:

a) El retraso de recepción crece en horas punta y la red entre CPDs está saturada.
b) El standby recibe el WAL a tiempo, pero la aplicación se retrasa durante una carga masiva nocturna en el primario.
c) La aplicación se detiene en el standby de informes cada vez que hay una consulta larga.
d) El standby tiene discos más lentos y la mitad de memoria que el primario.

## 4. Umbrales y operaciones

a) Define umbrales de alerta distintos para un standby de alta disponibilidad, uno de recuperación ante desastres, uno de informes y uno con retraso intencionado.
b) Explica la relación entre el retraso y el WAL retenido por los slots.
c) Propón cómo programar operaciones masivas en el primario para limitar su impacto en las réplicas.
d) Explica por qué un candidato a failover debe dimensionarse como el primario.

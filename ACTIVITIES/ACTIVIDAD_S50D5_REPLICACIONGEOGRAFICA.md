# Actividad práctica — Semana 50, Día 5: Replicación geográfica

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S50D5_REPLICACION_GEOGRAFICA.md`).

## 1. Latencia y patrones

La región principal está en Bogotá y la de recuperación en São Paulo, con 60 ms de latencia de ida y vuelta. Explica por qué no usarías replicación síncrona entre regiones para una carga OLTP y qué RPO real tendrías con replicación asíncrona en un pico. Compara los patrones de despliegue del material y elige uno para un sistema con RPO regional de 5 minutos y RTO regional de 2 horas.

## 2. Standby cluster y decisión de failover

Diseña la topología con un standby cluster de Patroni en la región de recuperación: DCS de cada región, origen de la replicación, repositorios de backups y WAL en ambas regiones, y red. Decide si el failover regional debe ser automático o manual, y justifica tu respuesta con el problema del DCS compartido sin tercera ubicación.

## 3. Procedimiento de DR y failback

Redacta el procedimiento ante la pérdida completa de la región principal: decisión, cercado del sitio original, promoción del clúster de recuperación, enrutamiento global, aplicaciones dependientes y comunicación. Después, describe el failback cuando la región principal vuelve y explica qué ocurriría si no se cercara el sitio original.

## 4. Requisitos adicionales

a) Explica cómo supervisarías el RPO real entre regiones.
b) Un regulador exige que los datos de clientes europeos no salgan de su región. Explica cómo usarías replicación lógica con filtro por región y qué limitación tiene un esquema activo-activo.
c) Enumera los requisitos no técnicos de un plan de DR geográfico (dependencias de aplicaciones, DNS, seguridad, cumplimiento, coste del tráfico).
d) Diseña una prueba periódica de DR regional.

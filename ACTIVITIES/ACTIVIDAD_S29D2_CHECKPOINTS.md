# Actividad práctica — Semana 29, Día 2: Checkpoints

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S29D2_CHECKPOINTS.md`).

## 1. Leer `log_checkpoints`

El registro muestra, durante la carga diurna, *checkpoints* cada 2–3 minutos iniciados por WAL (no por tiempo), con una `distance` de unos 1.000 MB y una fase `sync` de 6 segundos. La configuración es la de por defecto.

Interpreta cada dato (causa del inicio, distancia, sincronización), explica el efecto en el volumen de WAL (imágenes completas) y en la latencia de las consultas, y qué vista usarías para contar los *checkpoints* por tiempo frente a los solicitados.

## 2. Ajuste con método

El negocio acepta hasta 5 minutos de recuperación tras una caída. En la hora punta se generan 12 GB de WAL cada 15 minutos. Siguiendo la metodología del material, propone valores (o criterios) para `checkpoint_timeout`, `max_wal_size`, `min_wal_size`, `checkpoint_completion_target` y `wal_compression`, justifica cada uno y explica cómo verificarías el resultado.

## 3. Consecuencias de los extremos

Explica el riesgo de cada configuración y la alternativa:

a) `checkpoint_timeout = 2h` para "escribir menos".
b) `checkpoint_completion_target = 0.3`.
c) `max_wal_size` de 200 GB en un volumen `pg_wal` de 100 GB.
d) Un `CHECKPOINT` manual cada hora en horario punta "para estar seguros".

## 4. Réplicas y paradas

a) Explica qué es un *restartpoint*, por qué depende del primario y qué ocurre en la réplica si el primario hace *checkpoints* muy espaciados.
b) Antes de una parada planificada, un DBA ejecuta `CHECKPOINT`. Explica qué gana con ello.
c) Compara el *checkpoint* de PostgreSQL con el de Oracle: tipo predominante, parámetros de control y efecto de un *checkpoint* lento.

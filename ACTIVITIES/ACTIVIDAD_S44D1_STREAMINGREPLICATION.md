# Actividad práctica — Semana 44, Día 1: Streaming replication

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S44D1_STREAMING_REPLICATION.md`).

## 1. Procesos y posiciones

Describe los procesos que intervienen en la replicación por streaming en el primario y en el standby, y qué hace cada uno. Después, explica qué representan las posiciones de WAL que verías en `pg_stat_replication` (envío, escritura, vaciado, aplicación) y qué pregunta operativa responde cada una.

## 2. Construir un standby

Redacta el procedimiento para crear un standby nuevo: preparación del primario (rol, `pg_hba.conf`, parámetros), creación con `pg_basebackup -R`, identificación con `application_name`, protección de la credencial y comprobación desde ambos lados. Indica qué parámetros "de capacidad" del standby deben ser iguales o mayores que en el primario y por qué.

## 3. Continuidad del WAL

Un standby estuvo desconectado 18 horas por un problema de red y, al volver, muestra `requested WAL segment ... has already been removed`. Explica la causa, qué tres mecanismos del material habrían evitado el problema (y el riesgo de cada uno), y qué harías ahora para recuperar el standby.

## 4. Diseño y límites

a) Diseña una topología con un standby local para alta disponibilidad, uno remoto para recuperación ante desastres y un tercero en cascada desde el remoto. Justifica el papel de cada uno.
b) Para cada afirmación, indica si es correcta y corrígela si no: "puedo replicar solo la base `ventas`"; "el standby sirve para crear tablas temporales de informes"; "la réplica me protege de un `DELETE` erróneo"; "el WAL viaja cifrado por defecto"; "puedo tener el primario en 16 y el standby en 17".

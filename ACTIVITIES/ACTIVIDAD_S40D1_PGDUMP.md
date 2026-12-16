# Actividad práctica — Semana 40, Día 1: pg_dump

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S40D1_PG_DUMP.md`).

## 1. ¿Qué queda fuera?

Un equipo hace cada noche `pg_dump` de la base `erp` y cree que con eso "tiene backup del servidor". Enumera todo lo que **no** queda cubierto o requiere atención (globales, configuración, parámetros de base y de rol, extensiones, suscripciones, estadísticas) y cómo cubrirías cada elemento.

## 2. Elegir formato y opciones

Para cada necesidad, elige el formato de salida (plain, custom, directory, tar) y las opciones relevantes, justificando:

a) Backup diario de una base de 600 GB con varias tablas grandes, que debe terminar en la ventana nocturna.
b) Guardar la estructura en el repositorio de control de cambios para comparar versiones.
c) Poder restaurar más adelante solo algunas tablas del dump.
d) Volcar la base desde una réplica sin bloquear indefinidamente si hay DDL.
e) Migrar a una versión mayor más reciente.

## 3. Impacto en el origen

El dump nocturno dura 5 horas. Durante ese tiempo, un despliegue que ejecuta `ALTER TABLE` queda bloqueado y la aplicación se encola detrás, y al día siguiente varias tablas tienen más bloat. Explica, con el funcionamiento interno del material (instantánea MVCC, bloqueos `ACCESS SHARE`, transacción larga), por qué ocurre cada cosa y qué cambios harías en la planificación. Indica por qué el paralelismo no reduce el tiempo de una única tabla de 2 TB.

## 4. ¿Es suficiente como estrategia?

Una base crítica tiene un RPO de 15 minutos y un RTO de 2 horas, y su única protección es un `pg_dump` diario que tarda 30 minutos y cuya restauración nunca se ha probado. Evalúa la estrategia frente a las limitaciones del material, describe los riesgos de seguridad de los archivos de dump y propone qué cambiarías. Compara al final `pg_dump` con Data Pump de Oracle.

# Actividad práctica — Semana 22, Día 5: Jobs

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S22D5_JOBS.md`).

## 1. ¿Qué mecanismo?

Para cada tarea, elige entre `pg_cron`, un temporizador de `systemd`/`cron` del SO o un orquestador externo, y justifica:

a) Crear cada mes las particiones del mes siguiente de la tabla `eventos`.
b) Comprimir y mover a otro almacenamiento los registros del servidor más antiguos de 7 días.
c) Refrescar una vista materializada cada 15 minutos.
d) Un proceso que extrae datos de PostgreSQL, espera a que termine una carga en otro sistema y luego envía un informe.

## 2. Revisar un trabajo frágil

Un DBA hereda este trabajo, descrito en palabras: "cada noche a las 02:30 (hora local), un *script* en el `crontab` del servidor primario se conecta con la contraseña escrita en el propio *script* y ejecuta `DELETE FROM auditoria WHERE fecha < now() - interval '90 days'` en una sola transacción, sin tiempo máximo".

Identifica al menos seis problemas a la luz de los requisitos de un trabajo robusto y de las consideraciones del material, y propone la corrección de cada uno.

## 3. Alta disponibilidad

El clúster tiene un primario y una réplica con conmutación automática. Explica qué pasa con el trabajo del punto anterior tras una conmutación, y diseña cómo deberían comportarse los trabajos para que se ejecuten solo en el primario y sigan al primario tras el cambio, tanto si usas `pg_cron` como si usas el `cron` del SO.

## 4. Monitoreo de trabajos

Diseña las alertas para el conjunto de trabajos de la base. Para cada señal (fallo, ausencia de ejecución correcta, duración creciente, solapamiento, impacto en la carga), indica de qué fuente la obtendrías y qué umbral razonable propondrías. Explica por qué el material insiste en alertar por **ausencia** y no solo por fallo, y qué mantenimiento necesita el propio historial de `pg_cron`.

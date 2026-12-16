# Actividad práctica — Semana 24, Día 5: Logs

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S24D5_LOGS.md`).

## 1. Clasificar mensajes

Para cada mensaje del registro, indica el área (archivado, autovacuum, recursos, conexiones, integridad, etc.), si exige **alerta inmediata**, **revisión diaria** o **revisión semanal**, y qué harías:

a) Fallo repetido del comando de archivado de un segmento de WAL.
b) Línea de autovacuum con muchas tuplas "dead but not yet removable".
c) Varios `FATAL` de autenticación desde una misma IP.
d) Archivos temporales de varios GB creados por una consulta.
e) Un mensaje `PANIC`.

## 2. Diseño de la configuración de registro

Diseña la configuración de registro de un servidor de producción: prefijo (qué escapes incluirías y por qué `%e` y `%Q`), formato estructurado, muestreo de sentencias, `auto_explain` (con qué precauciones), ubicación de los archivos y retención. Justifica por qué no dejarías `log_statement = 'all'` de forma permanente.

## 3. Alertas que fallan

El equipo de monitoreo tenía alertas basadas en buscar textos de mensajes en español. Tras una actualización, dejaron de dispararse. Explica la causa probable y cómo rediseñarías las alertas usando SQLSTATE y formatos estructurados.

## 4. Registro o auditoría

Un auditor exige saber quién leyó la tabla `salarios`, incluidas las lecturas hechas dentro de funciones y con SQL dinámico. Un DBA propone activar `log_statement = 'all'`.

Compara ambas opciones (registro del servidor frente a pgAudit) en objetivo, granularidad, cobertura de funciones y SQL dinámico, y volumen. Indica qué propondrías, cómo protegerías esos registros frente a los propios administradores y qué equivalente tiene en Oracle.

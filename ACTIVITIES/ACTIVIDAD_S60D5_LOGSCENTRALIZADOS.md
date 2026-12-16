# Actividad práctica — Semana 60, Día 5: Logs centralizados

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S60D5_LOGS_CENTRALIZADOS.md`).

## 1. Pipeline y configuración

Diseña el pipeline de logs de una plataforma con PostgreSQL (servidores y Kubernetes), Patroni, PgBouncer, pgBackRest y Oracle: recolección (agente), procesamiento, almacenamiento, consulta y alertas. Después, diseña la configuración de logs de PostgreSQL con intención (consultas lentas, esperas de bloqueos, temporales, checkpoints, autovacuum, DDL) en formato estructurado, y explica qué no activarías y por qué (`log_statement = all`).

## 2. Etiquetas y cardinalidad

En Loki, un equipo usa como etiquetas el nombre del host, el usuario de base de datos, el identificador de consulta y el PID. Explica el problema, qué etiquetas de baja cardinalidad usarías y qué campos extraerías en la consulta en lugar de usarlos como etiquetas.

## 3. Consultas y alertas

a) Describe (en palabras o LogQL) consultas para: errores FATAL por clúster en la última hora, sentencias de más de 5 segundos y eventos de deadlock.
b) Explica cuándo crearías una alerta sobre logs y cuándo preferirías una métrica.
c) Explica cómo usarías pgBadger y qué aporta.

## 4. Privacidad, retención y correlación

a) Explica qué riesgos de privacidad tienen los logs de bases de datos y cómo los mitigarías (parámetros, enmascaramiento, acceso).
b) Explica por qué se separan la auditoría (SIEM, inmutable, retención normativa) y los logs operativos.
c) Diseña la retención y estima qué afecta al coste.
d) Explica por qué los relojes sincronizados son imprescindibles y qué ocurre con los logs de Pods sin centralización.
e) Explica cómo leerías y enviarías el alert log de Oracle.

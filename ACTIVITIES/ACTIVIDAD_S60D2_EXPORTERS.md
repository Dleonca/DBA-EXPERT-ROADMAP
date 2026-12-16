# Actividad práctica — Semana 60, Día 2: Exporters

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S60D2_EXPORTERS.md`).

## 1. Cubrir todas las capas

Diseña la instrumentación completa de una plataforma con PostgreSQL, Patroni, PgBouncer, pgBackRest y Oracle: qué exporter o integración usarías para cada capa (sistema, base de datos, pooler, HA, backups, comprobaciones externas, métricas de negocio) y cómo lo desplegarías en servidores tradicionales y en Kubernetes.

## 2. Impacto y seguridad

a) Diseña el usuario de monitorización de PostgreSQL con privilegios mínimos, tiempos máximos y límite de conexiones.
b) Explica qué impacto tiene cada recolección en la base y qué harías con colectores pesados y con `pg_stat_statements`.
c) Explica cómo protegerías los endpoints de los exporters y sus credenciales.
d) Indica qué debes revisar sobre licencias al monitorizar Oracle.

## 3. Métricas de backups y personalizadas

a) Diseña una métrica de "último backup correcto" con el textfile collector y explica por qué la escritura debe ser atómica.
b) Diseña una métrica personalizada con `sql_exporter` (por ejemplo, número de pedidos pendientes) y explica qué ocurre con el mecanismo de consultas personalizadas de postgres_exporter en versiones recientes.
c) Explica por qué Pushgateway no es adecuado para servicios de larga duración.

## 4. Diagnóstico

a) `pg_up` vale 0 para una instancia. Enumera las posibles causas y cómo distinguirías si el problema está en la base o en el exporter.
b) Diseña una comprobación externa con `blackbox_exporter` y explica qué aporta frente a las métricas internas.
c) Explica qué riesgo de cardinalidad tienen las métricas por tabla o por consulta.
d) Explica cómo gestionarías los cambios de nombres de métricas entre versiones de los exporters.

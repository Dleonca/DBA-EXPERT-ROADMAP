# Actividad práctica — Semana 60, Día 3: Grafana

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S60D3_GRAFANA.md`).

## 1. Jerarquía de dashboards

Diseña la jerarquía de dashboards de una plataforma con 40 clústeres PostgreSQL y 10 bases Oracle: flota, clúster, instancia y temas (replicación, almacenamiento, consultas, backups). Para cada nivel, indica qué preguntas operativas responde, qué paneles contiene, qué variables usa y cómo se enlaza con los demás.

## 2. Diseño de paneles

Revisa este dashboard (descrito en palabras) y propone mejoras según los principios del material:

"Un único dashboard con 60 paneles sin orden, todos de tipo gráfico de líneas, sin unidades, con colores aleatorios, consultas con un intervalo fijo de `[1m]`, rango por defecto de 90 días y sin variables; la mitad usa un panel de la comunidad pensado para otra versión del exporter."

## 3. Correlación

Durante un incidente, la latencia sube a las 10:42. Explica cómo usarías Grafana para correlacionar métricas, logs y eventos (anotaciones de despliegues y failovers). Explica qué ventaja tiene `$__rate_interval` sobre un intervalo fijo y por qué usarías reglas de registro en paneles costosos.

## 4. Gestión y seguridad

a) Diseña la gestión de Grafana como código (aprovisionamiento de fuentes de datos y dashboards, operador o Terraform, PR) y explica qué pasa con los cambios hechos en la interfaz.
b) Diseña el control de acceso (SSO, carpetas, permisos de edición) y explica por qué quien edita paneles puede consultar cualquier dato de la fuente.
c) Explica por qué usarías el repositorio DBA (y no producción) como fuente SQL para paneles de inventario, y qué cuidado tendrías con las variables en consultas SQL.
d) Explica por qué Grafana no sustituye la retención de las fuentes.

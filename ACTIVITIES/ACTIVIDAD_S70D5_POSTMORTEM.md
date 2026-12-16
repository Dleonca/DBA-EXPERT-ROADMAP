# Actividad práctica — Semana 70, Día 5: Postmortem

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S70D5_POSTMORTEM.md`).

## 1. ¿Hace falta un postmortem?

Indica si cada evento requiere un postmortem según criterios claros y justifica: caída Sev 1 de 2 horas; un failover automático que funcionó perfectamente sin impacto; un cuasi incidente en el que un DBA estuvo a punto de borrar una base de producción; un Sev 4 sin impacto; un incidente de seguridad con exposición de datos. Explica qué restricciones de publicación tiene el último.

## 2. Cronología e impacto con datos

Para un incidente de rendimiento, explica cómo reconstruirías el inicio real del impacto a partir de datos (métricas, logs, ASH o `pg_stat_statements`) y por qué hay que distinguir cuándo ocurrió algo y cuándo se supo. Diseña la cuantificación del impacto (operaciones fallidas, datos afectados, consumo del presupuesto de errores, coste) y explica qué retención de evidencias necesitas para hacerlo.

## 3. Análisis sistémico

El informe preliminar concluye: "Causa raíz: error humano del DBA al ejecutar el script en producción". Explica por qué esa conclusión es insuficiente y rehaz el análisis con el modelo del queso suizo: desencadenante, factores contribuyentes, condiciones latentes y factores organizativos. Enumera los sesgos que podrían haber influido en la conclusión inicial.

## 4. Acciones y aprendizaje

a) Define pocas acciones de calidad, de varios tipos (prevención, detección, mitigación, proceso), con propietario, fecha y verificación.
b) Explica cómo harías el seguimiento hasta verificar su eficacia y por qué las acciones sin verificación no garantizan la mejora.
c) Explica cómo facilitarías la reunión de revisión sin culpa.
d) Diseña una revisión trimestral de tendencias entre postmortems y define indicadores del programa.

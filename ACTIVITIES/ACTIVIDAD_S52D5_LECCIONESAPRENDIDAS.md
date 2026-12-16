# Actividad práctica — Semana 52, Día 5: Lecciones aprendidas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S52D5_LECCIONES_APRENDIDAS.md`).

## 1. ¿Cuándo y cómo revisar?

Indica si cada evento merece una revisión post-incidente y por qué:

a) Caída de 3 horas del ERP.
b) Un `DROP TABLE` en producción que se detectó y revirtió en 2 minutos sin impacto (near miss).
c) Una prueba de restauración que falló.
d) Un hallazgo grave de auditoría de backups.

Explica qué significa una cultura sin culpa y por qué es necesaria para obtener información veraz.

## 2. Análisis de causas

Incidente: "el primario PostgreSQL se detuvo a las 03:10 porque `pg_wal` se llenó; el archivado fallaba desde las 21:00 por credenciales caducadas del repositorio; la alerta de archivado existía, pero se enviaba a un buzón que nadie revisaba de noche".

- Distingue desencadenante, causa raíz y factores contribuyentes.
- Aplica la técnica de los 5 porqués.
- Elabora un diagrama de Ishikawa por categorías (personas, procesos, tecnología, entorno).

## 3. Acciones eficaces

Propón al menos cinco acciones para el incidente del punto 2, redactadas como acciones SMART, y ordénalas según la jerarquía de controles (eliminar el riesgo, barreras automáticas, automatización de procedimientos, procedimientos y listas de verificación, formación). Explica por qué "tener más cuidado" no es una acción válida.

## 4. Informe, seguimiento y mejora

a) Diseña la estructura del informe post-incidente y una línea de tiempo con las fuentes que usarías.
b) Explica cómo harías el seguimiento de las acciones hasta verificar su eficacia y cómo convertirías una lección en estándar.
c) Define indicadores de mejora (MTTD, MTTR, repeticiones, RTA/RPA) y cómo los medirías.
d) Explica qué precauciones tendrías con la difusión del informe.

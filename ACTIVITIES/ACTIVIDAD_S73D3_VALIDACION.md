# Actividad práctica — Semana 73, Día 3: Validación

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S73D3_VALIDACION.md`).

## 1. Plan de validación por niveles

Diseña el plan de validación de una migración de Oracle a PostgreSQL de una base de facturación con 300 tablas: niveles (estructura, recuentos, agregados de control, contenido, funcional, rendimiento, operación), técnica para cada nivel y criterios de aceptación. Explica cómo harías la validación proporcional a la criticidad de cada tabla y por qué los recuentos iguales no garantizan datos iguales.

## 2. Comparar datos entre motores

a) Explica por qué hay que normalizar las representaciones antes de comparar entre motores (fechas, decimales, nulos, juegos de caracteres, espacios).
b) Diseña una comparación por hash por bloques de clave con normalización, en PostgreSQL y su equivalente en Oracle, y explica por qué no usarías `hashtext` de PostgreSQL.
c) Explica cómo localizarías las filas distintas cuando un bloque no coincide.
d) Indica qué herramienta usarías para comparar Oracle con Oracle.

## 3. Consistencia temporal y continuidad

Explica por qué una comparación durante la replicación activa produce falsos positivos y cómo obtener una comparación consistente. Diseña la validación continua durante la convivencia y explica cómo reducirías al mínimo la validación necesaria en el momento del corte.

## 4. Rendimiento, operación y diferencias

a) Diseña la validación del rendimiento de las consultas críticas en el destino y explica qué herramientas de Oracle requieren licencia.
b) Diseña la validación operativa (backups, monitorización, alta disponibilidad, accesos).
c) Explica cómo gestionarías una diferencia encontrada (registro, análisis, corrección de la causa en el proceso).
d) Explica cómo involucrarías al negocio en la validación funcional y qué evidencias archivarías.
e) Explica qué impacto tiene la validación completa en los recursos de ambos sistemas.

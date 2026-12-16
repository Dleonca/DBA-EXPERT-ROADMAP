# Actividad práctica — Semana 55, Día 3: Pull requests

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S55D3_PULL_REQUESTS.md`).

## 1. Plantilla y propietarios

Diseña la plantilla de PR del equipo DBA (secciones obligatorias: motivo, impacto, pruebas, vuelta atrás, referencias) y un archivo CODEOWNERS que asigne revisores por área (migraciones PostgreSQL, migraciones Oracle, configuración, scripts de backup). Explica por qué un PR pequeño recibe mejor revisión que uno grande.

## 2. Pipeline de CI

Diseña el pipeline de CI para el repositorio: análisis estático de scripts, detección de secretos, linters de SQL, aplicación de migraciones en una base efímera de la **misma versión** que producción y validación de configuración. Explica qué puede y qué no puede demostrar un CI verde, y cómo protegerías los secretos del pipeline frente a PR no confiables.

## 3. Revisar una migración

Revisa este PR (descrito en palabras) y escribe los comentarios de revisión que harías, centrados en el impacto operativo:

"Migración que añade una columna `NOT NULL` con valor por defecto calculado, crea un índice sin `CONCURRENTLY` en una tabla de 300 millones de filas, añade una clave foránea validada de inmediato y no incluye vuelta atrás. CI en verde."

Indica también qué falsos positivos o negativos pueden tener los linters como Squawk o SQLFluff.

## 4. PR como control de cambios

a) Explica cómo sirve un PR como evidencia de control de cambios y qué significa segregación de funciones en este contexto.
b) Describe cómo regularizarías un cambio de emergencia hecho directamente en producción a las 03:00.
c) Elige el método de integración (merge, squash, rebase) para el repositorio y justifica.
d) Indica qué limitaciones tienen las imágenes de Oracle para CI.

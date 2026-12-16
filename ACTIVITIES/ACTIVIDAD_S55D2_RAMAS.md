# Actividad práctica — Semana 55, Día 2: Ramas

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S55D2_RAMAS.md`).

## 1. Estrategia de ramas

Compara las estrategias de ramas del material y recomienda una para un equipo DBA de seis personas que gestiona scripts, configuración y migraciones. Define la convención de nombres de ramas, las reglas de protección de `main` y por qué las ramas deben ser cortas. Explica por qué no usarías ramas permanentes por entorno (dev, test, prod).

## 2. Integrar cambios

a) Compara merge, rebase y squash en historia resultante, riesgos y cuándo usar cada uno.
b) Explica qué es la base común y el merge de tres vías.
c) Un compañero hizo rebase de una rama compartida y otro perdió trabajo tras un `push --force`. Explica qué falló y qué alternativa más segura existe.

## 3. Conflictos

Dos ramas modifican `pg_hba.conf`: una añade una regla para una subred de monitorización y otra restringe el acceso de un rol. Git muestra un conflicto. Describe cómo lo resolverías con criterio (incluido hablar con el autor) y explica por qué el orden de las reglas importa en este archivo. Después, explica por qué el merge textual no detecta conflictos semánticos y pon un ejemplo con migraciones de esquema creadas en paralelo con el mismo número de versión.

## 4. Hotfix y herramientas

a) Describe el procedimiento de un hotfix desde la versión en producción y por qué debe integrarse en la rama principal.
b) Diseña una comprobación en CI que detecte migraciones duplicadas.
c) Explica para qué sirven los *worktrees* en el trabajo diario del DBA.
d) Explica qué riesgo tiene una rama de larga vida y cómo dividirías un cambio grande.

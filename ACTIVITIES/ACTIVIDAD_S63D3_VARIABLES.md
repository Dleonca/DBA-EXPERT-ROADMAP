# Actividad práctica — Semana 63, Día 3: Variables

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S63D3_VARIABLES.md`).

## 1. Diseñar la interfaz

Diseña las variables de una configuración raíz para una base de datos: pocas, tipadas, documentadas y validadas. Incluye al menos: nombre, entorno, tier, clase de instancia, almacenamiento, versión del motor y lista de bases lógicas. Para cada variable, indica tipo, validación y valor por defecto (si procede). Explica cómo derivarías con `locals` la HA, la retención de backups y la monitorización a partir del tier y el entorno.

## 2. Entornos y valores

Compara un directorio (y estado) por entorno con el uso de workspaces, y elige uno justificando el riesgo de aplicar en el entorno equivocado. Diseña los archivos `.tfvars` por entorno y explica qué se versiona en Git y qué nunca debe estar en ellos. Explica el orden de precedencia de las asignaciones de valores.

## 3. Secretos

Explica por qué `sensitive = true` no basta para proteger una contraseña y compara las alternativas del material: secretos gestionados por el servicio, identidad cloud, valores efímeros y argumentos de solo escritura (con sus requisitos de versión). Explica también cómo evitarías que las variables de entorno del pipeline se filtren en los registros.

## 4. Expresiones y salidas

a) Una configuración crea bases con `count` sobre una lista; al eliminar el segundo elemento, el plan propone reemplazar el tercero. Explica la causa y la solución con `for_each` y claves estables.
b) Diseña las salidas que publicarías para el equipo de aplicaciones como un contrato estable, sin exponer el estado.
c) Explica cómo compartirías valores entre configuraciones.
d) Explica qué requisito tienen las validaciones que relacionan varias variables.

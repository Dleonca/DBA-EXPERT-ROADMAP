# Actividad práctica — Semana 53, Día 2: Funciones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S53D2_FUNCIONES.md`).

## 1. Diseñar una biblioteca común

Diseña la biblioteca común de scripts de un equipo DBA: qué funciones incluiría (registro, comprobación de requisitos, ejecución de SQL en PostgreSQL y Oracle, comprobación de rol, bloqueos, notificaciones, modo simulación), qué principios de diseño seguirías y cómo documentarías cada función. Explica por qué la biblioteca no debe ejecutar acciones al cargarse.

## 2. Ámbito y resultados

Explica el problema en cada caso y cómo lo resolverías:

a) Una función modifica una variable `i` que también usa el bucle del script principal.
b) Una función devuelve el tamaño de una base con `return 3500000000`.
c) `tam=$(obtener_tamano)` y dentro de la función se hace `exit 1` esperando terminar el script.
d) Una función escribe mensajes de progreso y el resultado por stdout, y el llamador captura todo con `$(...)`.
e) Se necesita que una función devuelva tres valores distintos.

## 3. Argumentos y simulación

Diseña el análisis de opciones de un script `purgar_logs.sh` con `getopts` (base, días de retención, modo simulación, ayuda) y explica cómo implementarías el patrón "run" para que en modo simulación se muestren los comandos sin ejecutarlos. Explica por qué los comandos se pasan como arrays y no con `eval`.

## 4. Envoltorios y pruebas

a) Diseña una función envoltorio para ejecutar SQL en PostgreSQL y otra para Oracle, con opciones seguras y uniformes y códigos de retorno significativos.
b) Define una convención de códigos de retorno para los scripts del equipo.
c) Explica cómo probarías las funciones de la biblioteca y qué herramientas menciona el material.
d) Describe la estructura de un script principal organizado con un `main`.

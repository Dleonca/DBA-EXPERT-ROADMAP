# Actividad práctica — Semana 59, Día 4: Estado deseado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S59D4_ESTADO_DESEADO.md`).

## 1. Imperativo frente a declarativo

Explica la diferencia entre gestión imperativa y declarativa, y qué significan `spec`, `status`, `generation` y `observedGeneration`. Compara este modelo con la gestión de configuración clásica (por ejemplo, Ansible) en cuanto a cuándo se corrigen las desviaciones.

## 2. Cambiar un parámetro

Un DBA cambia `max_connections` de 200 a 400 en el CR de un clúster de tres instancias mediante Git. Describe qué ocurre desde el *merge* hasta la convergencia, qué tipo de efecto tiene este parámetro (recarga, reinicio, switchover) y cómo seguirías la convergencia leyendo el `status`, las condiciones y los eventos. Explica el riesgo de encadenar un segundo cambio antes de que el primero converja.

## 3. Desviaciones y conflictos

a) Durante una emergencia, un DBA ejecuta un cambio directamente en la base y, horas después, el operador lo revierte. Explica por qué y cómo debió regularizarse.
b) Explica qué ocurre cuando dos controladores gestionan el mismo campo y cómo lo evitarías.
c) Clasifica qué pertenece al estado deseado y qué no (datos, parámetros, roles, backups, contenido de tablas).

## 4. Protección y DR

a) Explica cómo puede un cambio declarativo eliminar datos (eliminar un CR, `prune` en GitOps, owner references) y diseña las protecciones (`Retain`, RBAC, anotaciones que impiden la eliminación automática, `prune` desactivado, revisión de PR).
b) Diseña una aplicación de Argo CD para las bases de datos de un equipo y qué opciones de sincronización y poda elegirías.
c) Diseña el estado deseado de un clúster de DR preparado en Git y explica por qué los backups siguen siendo imprescindibles.
d) Explica qué campos son inmutables o solo actúan en la creación y qué implica.

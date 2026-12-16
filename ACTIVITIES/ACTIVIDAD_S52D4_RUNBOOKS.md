# Actividad práctica — Semana 52, Día 4: Runbooks

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S52D4_RUNBOOKS.md`).

## 1. Conceptos y catálogo

Explica la diferencia entre runbook, playbook, SOP y plan. Después, diseña el catálogo de runbooks de un equipo DBA que administra PostgreSQL con Patroni y Oracle con Data Guard: al menos diez runbooks agrupados por tipo (alertas, recuperación, HA, DR, mantenimiento, seguridad), indicando para cada uno la alerta asociada si la hay.

## 2. Revisar un runbook

Este runbook heredado dice: "FRA llena: entrar al servidor como oracle, borrar los archived logs viejos con `rm` y avisar si sigue fallando. Contraseña de SYS: ver correo de Juan". Identifica todos los problemas según los principios de redacción y las salvaguardas del material, y reescribe su estructura (sin todos los comandos) para que otra persona pueda ejecutarlo bajo presión.

## 3. Niveles de automatización

Para el runbook "`pg_wal` casi lleno por archivado fallido", propone qué pasos dejarías manuales, cuáles automatizarías con confirmación y cuáles podrían ejecutarse automáticamente. Describe las salvaguardas de un paso automatizado (simulación, confirmaciones, comprobaciones previas, registro) y por qué la automatización sin salvaguardas puede amplificar un error.

## 4. Ciclo de vida

a) Enumera señales de que un runbook está obsoleto.
b) Explica cómo se usa un runbook durante un incidente (registro de desviaciones) y qué se hace con esas desviaciones después.
c) Diseña dónde se almacenan los runbooks para que estén disponibles durante un desastre y qué ventajas aporta tratarlos como código.
d) Define tres métricas de los runbooks.

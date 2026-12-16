# Actividad práctica — Semana 26, Día 4: Procedimientos operativos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S26D4_PROCEDIMIENTOS_OPERATIVOS.md`).

## 1. Tipo de cambio

Clasifica cada cambio como **estándar**, **normal** o **emergencia**, y justifica qué aprobación y registro requiere:

a) Aplicar la versión menor trimestral de PostgreSQL en el clúster de facturación.
b) Ampliar un tablespace de Oracle siguiendo el procedimiento probado.
c) Terminar una sesión que bloquea toda la producción a las 11:00.
d) Reorganizar una tabla de 1 TB.
e) Crear un usuario con perfil estándar para un nuevo analista.
f) Cambiar un parámetro estático durante el periodo de cierre contable.

## 2. Revisar un *runbook*

Este procedimiento heredado dice: "Reiniciar la base: 1) parar el servicio; 2) arrancarlo; 3) comprobar que todo va bien". Señala qué secciones le faltan según la estructura del material y reescribe su estructura (sin la orden exacta de cada paso), incluyendo resultados esperados, puntos de decisión y vuelta atrás. Indica qué comprobaciones de entorno añadirías para no ejecutarlo en el servidor equivocado.

## 3. Ensayos de recuperación

La empresa nunca ha restaurado una copia completa. Diseña un calendario anual de ensayos (qué ensayo, frecuencia, qué demuestra) y explica qué documentarías de cada ensayo y por qué los procedimientos de recuperación no ensayados suelen fallar cuando más se necesitan.

## 4. Listo para producción

Mañana entra en producción una base nueva para una aplicación crítica. Prepara la lista de comprobación "listo para producción" por áreas y, para cada área, escribe la pregunta concreta que harías al equipo y qué evidencia aceptarías. Añade qué incluirías en el traspaso de guardia de esa noche.

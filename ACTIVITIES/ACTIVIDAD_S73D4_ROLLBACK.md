# Actividad práctica — Semana 73, Día 4: Rollback

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S73D4_ROLLBACK.md`).

## 1. Fases y punto de no retorno

Explica las dos fases de la vuelta atrás (antes y después de abrir escrituras en el destino) y qué es el punto de no retorno. Para cada método, indica cómo sería la vuelta atrás y qué la hace imposible:

a) `pg_upgrade --link`.
b) Actualización Oracle con AutoUpgrade y restore point garantizado (y qué ocurre al subir `COMPATIBLE`).
c) Migración con Data Guard a una plataforma nueva.
d) Migración con replicación lógica.

## 2. Replicación inversa

Diseña la replicación inversa para una migración PostgreSQL con replicación lógica: en qué momento se crea el slot inverso, qué compatibilidad de esquema exige durante la ventana, cómo se vigila y cómo se sincronizan las secuencias en la vuelta atrás. Explica qué ocurre si el destino recibió escrituras sin replicación inversa configurada.

## 3. Decidir volver atrás

Tras el corte, el rendimiento del destino es un 40 % peor en dos consultas críticas y han pasado 30 minutos desde que se abrieron escrituras. Usa una matriz de decisión del runbook para comparar vuelta atrás y corrección hacia delante con criterios de tiempo y riesgo, indica quién tiene la autoridad para decidir y explica el sesgo de coste hundido.

## 4. Preparación y comunicación

a) Define criterios de activación objetivos de la vuelta atrás.
b) Explica qué debe conservarse del origen durante la ventana de vuelta atrás (datos, infraestructura, licencias, aplicación anterior) y cuánto debe durar la ventana.
c) Diseña el ensayo de la vuelta atrás con tiempos medidos.
d) Explica qué consumo tienen los restore points garantizados en la FRA.
e) Redacta la comunicación de una vuelta atrás a usuarios y dirección.

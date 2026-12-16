# Actividad práctica — Semana 38, Día 3: Pruebas de carga

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S38D3_PRUEBAS_CARGA.md`).

## 1. Elegir el tipo de prueba

Para cada pregunta del negocio, elige el tipo de prueba (nominal, pico, escalonada, resistencia, ráfaga) y justifica:

a) ¿Aguantará el sistema el Black Friday, con el triple de pedidos durante 4 horas?
b) ¿Hasta qué carga mantiene el sistema el objetivo de latencia?
c) ¿Hay fugas de memoria o degradación tras 72 horas de uso continuo?
d) ¿Qué pasa cuando 5.000 usuarios inician sesión en el mismo minuto?
e) ¿Funciona el nuevo servidor con la carga de un día normal?

## 2. De la producción al modelo

Describe cómo caracterizarías la carga real de una base PostgreSQL de producción para construir una carga sintética: qué estadísticas usarías para obtener la mezcla de transacciones, cómo obtendrías el ritmo por hora, cómo modelarías los parámetros y los tiempos de reflexión, y qué modelo de carga (abierto o cerrado) elegirías. Indica qué ofrece Oracle para capturar y reproducir la carga real y qué licencia requiere.

## 3. Datos y riesgos

Evalúa cada práctica y propone la alternativa correcta:

a) Copiar la base de producción con datos personales al entorno de pruebas tal cual.
b) Activar `log_statement = 'all'` durante una semana en producción para capturar la carga.
c) Reproducir una carga capturada sin restaurar la base al punto de captura.
d) Reproducir una carga que incluye llamadas a la pasarela de pagos y al servicio de correo.
e) Ejecutar la prueba en un servidor compartido con otro entorno de QA.

## 4. Aceptación y discrepancias

a) Define criterios de aceptación concretos para la prueba de pico del caso a) del punto 1 (rendimiento, latencia, errores, recursos).
b) Indica qué monitorizarías durante la prueba en cada capa.
c) La prueba "pasó", pero producción falló el día del evento. Enumera causas del material que explican la diferencia y cómo las incluirías en el informe.

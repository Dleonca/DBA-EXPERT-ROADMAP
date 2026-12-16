# Actividad práctica — Semana 57, Día 5: Compose

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S57D5_COMPOSE.md`).

## 1. Diseñar el laboratorio

Diseña (en palabras, sin escribir el archivo completo) un `compose.yaml` para un laboratorio con un primario PostgreSQL, una réplica, PgBouncer, un servicio de migraciones de un solo uso y un exportador de métricas. Para cada servicio, indica imagen y versión (cómo la fijarías con `.env`), volúmenes, redes, puertos publicados, healthcheck, dependencias con condiciones, secretos, `stop_grace_period`, `shm_size` y límites de recursos.

## 2. Arranque ordenado

La migración se ejecuta antes de que PostgreSQL acepte conexiones y falla. Explica por qué `depends_on` sin condición no basta, cómo definirías un healthcheck adecuado para PostgreSQL y qué condición usarías para la migración y para la réplica.

## 3. Trampas de Compose

Explica el problema en cada caso y cómo evitarlo:

a) Se ejecuta `docker compose down -v` en el entorno compartido de desarrollo.
b) Se comparte la salida de `docker compose config` en un ticket.
c) Un comando del archivo contiene `$PGDATA` y Compose lo sustituye por una cadena vacía.
d) Se cambia `POSTGRES_PASSWORD` en `.env` y la contraseña de la base no cambia.
e) Se usa Compose para la "alta disponibilidad" de producción entre dos servidores.

## 4. Entornos y práctica

a) Diseña un archivo de anulación para CI y explica qué cambiaría respecto al laboratorio.
b) Explica cómo usarías perfiles para servicios opcionales.
c) Describe una práctica de failover manual en el laboratorio: pasos y qué observarías.
d) Explica cómo organizarías los archivos del laboratorio en el repositorio y qué diferencias hay con Podman.

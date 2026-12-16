# Actividad práctica — Semana 65, Día 4: Hardening

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S65D4_HARDENING.md`).

## 1. Línea base

Explica cómo convertirías una referencia de bastionado (CIS, STIG o guía del fabricante) en una línea base propia por motor y versión, y cómo la aplicarías como código desde la creación de cada base. Describe las capas del bastionado (SO, red, motor, cuentas, auditoría) y un control de cada capa.

## 2. Revisar `pg_hba.conf` y privilegios

Revisa este `pg_hba.conf` (descrito en palabras) y explica los problemas y la versión bastionada:

1. `host all all 0.0.0.0/0 md5`
2. `host replication replicador 10.0.0.0/8 trust`
3. `local all postgres peer`
4. `hostssl erp app_erp 10.20.30.0/24 scram-sha-256`

Explica por qué importa el orden de las reglas. Después, diseña el endurecimiento de privilegios por defecto en PostgreSQL (`PUBLIC`, esquema `public`, funciones) y explica por qué hay que probar antes de revocar.

## 3. Oracle

Diseña el bastionado de una base Oracle: perfil de contraseñas, cuentas por defecto y bloqueadas, privilegios concedidos a `PUBLIC` sobre paquetes peligrosos, análisis de privilegios de una aplicación (para quitar lo que no usa) y uso de DBSAT. Indica qué medidas requieren licencias adicionales.

## 4. Verificación y excepciones

a) Diseña la verificación continua del cumplimiento (InSpec, OpenSCAP, DBSAT, escáneres cloud) y qué haría con las desviaciones.
b) Diseña el proceso de gestión de excepciones (justificación, responsable, caducidad, controles compensatorios).
c) Explica qué controles quedan en manos del cliente en servicios gestionados y en contenedores.
d) Diseña el control del acceso privilegiado (nominativo, JIT, PAM, segregación) y la política de parches de seguridad.

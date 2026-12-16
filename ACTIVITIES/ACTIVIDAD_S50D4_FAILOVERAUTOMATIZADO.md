# Actividad práctica — Semana 50, Día 4: Failover automatizado

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S50D4_FAILOVER_AUTOMATIZADO.md`).

## 1. La cadena de recuperación

Describe la cadena completa de recuperación ante la caída del primario: detección, promoción, actualización del enrutamiento, reconexión del pooler y de la aplicación, y elementos periféricos. Desglosa el RTO en tiempos por eslabón y explica cuál suele dominar en una arquitectura con Patroni, HAProxy y PgBouncer.

## 2. Callbacks y enrutamiento

a) Diseña un callback de cambio de rol: qué debe hacer, cómo lo harías ligero, idempotente y con tiempo límite, y por qué no debe ser crítico para la HA.
b) Compara una VIP gestionada por el DCS, chequeos de HAProxy contra Patroni y un cambio de DNS como mecanismos de enrutamiento tras el failover. Explica por qué el DNS es lento.
c) Enumera los elementos periféricos que deberían seguir al nuevo primario (trabajos programados, backups, monitorización, etc.).

## 3. Aplicación resiliente

Diseña los requisitos de resiliencia para el equipo de desarrollo: reintentos con espera, idempotencia, timeouts y qué códigos SQLSTATE deben tratarse como reintentables tras un failover. Explica por qué, sin estos requisitos, cada failover se traduce en errores visibles para los usuarios.

## 4. Protección y pruebas

a) Explica qué automatismos pueden ser peligrosos (failovers en bucle, failover con mucho retraso) y qué protecciones aplicarías (tiempos, límites de retraso, watchdog, pausa de la automatización durante una investigación).
b) Diseña un simulacro de failover con un cliente de prueba que mida la interrupción real y la pérdida de datos.
c) Describe un switchover planificado automatizado y qué incluiría.
d) Explica qué registrarías y revisarías tras cada failover.

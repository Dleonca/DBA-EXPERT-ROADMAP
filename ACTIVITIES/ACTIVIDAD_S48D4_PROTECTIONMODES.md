# Actividad práctica — Semana 48, Día 4: Protection modes

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S48D4_PROTECTION_MODES.md`).

## 1. Los tres modos

Compara Maximum Protection, Maximum Availability y Maximum Performance en: requisito de transporte, qué espera un commit, qué ocurre si la standby síncrona no responde y RPO. Elige el modo para cada caso y justifica:

a) Sistema de pagos con dos standbys síncronas locales.
b) Sistema de pagos con una única standby síncrona.
c) Plataforma web con standby a 1.500 km.
d) Sistema financiero que acepta perder segundos solo si el enlace falla.

## 2. Modo frente a nivel

`V$DATABASE` muestra `PROTECTION_MODE = MAXIMUM AVAILABILITY` y `PROTECTION_LEVEL = RESYNCHRONIZATION`. Explica qué significa, por qué puede ocurrir sin que nadie lo note, qué parámetro determina cuánto se bloquean los commits antes de degradar y qué alerta configurarías.

## 3. Coste de la sincronía

Antes de pasar de Maximum Performance a Maximum Availability, describe cómo medirías el coste en latencia de commit (eventos de espera, prueba controlada). Explica qué es Fast Sync (`SYNC NOAFFIRM`), cuánto reduce el coste y por qué no es válido para Maximum Protection.

## 4. Configuración y transiciones

a) Describe cómo configurarías Maximum Availability con el Broker y qué propiedades de transporte cambian.
b) Explica qué ocurre si se intenta un modo incompatible con la configuración de los destinos.
c) Explica por qué los destinos deben configurarse de forma simétrica para que el modo se mantenga tras un switchover.
d) Relaciona cada modo con el comportamiento de Fast-Start Failover (pérdida cero o acotada).

# Actividad práctica — Semana 48, Día 3: Fast-start failover

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S48D3_FAST_START_FAILOVER.md`).

## 1. La regla de los dos de tres

Explica los tres participantes de FSFO y la regla de los dos de tres. Para cada escenario, indica si habrá failover automático y por qué:

a) La primaria cae; el observer y la standby se ven.
b) Se corta la red entre la primaria y la standby, pero el observer ve a ambas.
c) El observer cae y la primaria sigue funcionando.
d) La primaria queda aislada de la standby y del observer, pero sigue en marcha.
e) La standby tiene un retraso superior a `LagLimit` en modo Maximum Performance cuando cae la primaria.

Explica qué hace la primaria aislada en el caso d) y por qué es un comportamiento seguro.

## 2. Ubicación del observer

Una empresa ubicó el único observer en el mismo CPD que la primaria. Explica qué protección pierde, dónde debería ubicarse y por qué conviene tener observers de respaldo. Indica cómo comprobarías que FSFO está habilitado y "listo".

## 3. Configurar FSFO

Diseña la configuración de FSFO para dos casos y justifica umbral, modo y `LagLimit`:

a) Pérdida cero, con una standby síncrona en un CPD cercano.
b) Pérdida acotada a 30 segundos, con una standby asíncrona lejana.

Explica cómo calibrarías el umbral según la estabilidad real de la red y qué riesgo tiene un umbral muy bajo.

## 4. Operación

a) Explica qué necesita el reinstate automático y qué ocurre sin él.
b) Describe cómo harías un mantenimiento planificado de la red entre sitios con FSFO habilitado.
c) Explica qué eventos no provocan failover automático y cómo funciona un failover iniciado por la aplicación.
d) Explica qué necesitan los clientes para seguir a la nueva primaria tras un failover automático.

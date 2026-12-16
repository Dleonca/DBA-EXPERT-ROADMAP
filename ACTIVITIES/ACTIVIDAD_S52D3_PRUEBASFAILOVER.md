# Actividad práctica — Semana 52, Día 3: Pruebas de failover

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S52D3_PRUEBAS_DE_FAILOVER.md`).

## 1. La prueba como experimento

Diseña una prueba de failover de un clúster Patroni como un experimento: hipótesis medible, criterios de éxito, criterios de parada, plan de vuelta atrás, instrumentación (cliente de prueba, muestreo de roles, logs con relojes sincronizados) y comunicación. Explica por qué los relojes desincronizados falsean las mediciones.

## 2. Matriz de escenarios

Construye una matriz de al menos seis escenarios de fallo para una arquitectura con Patroni, etcd, HAProxy y PgBouncer, y para cada uno indica el comportamiento esperado y la métrica principal (RTO, RPO, unicidad del primario). Incluye al menos un escenario de aislamiento de red y uno de fallo del propio DCS.

## 3. Resultados inesperados

Durante un *game day* se observa lo siguiente. Explica qué revela cada hallazgo y qué acción correctora propondrías:

a) El failover tardó 12 segundos, pero la aplicación tardó 4 minutos en volver a funcionar.
b) Durante 20 segundos, el antiguo primario siguió aceptando escrituras.
c) Se perdieron 3 segundos de transacciones en un clúster que se creía síncrono.
d) El watchdog reinició un servidor que no estaba previsto.

## 4. Oracle y producción

a) Diseña una prueba de Fast-Start Failover con un cliente de prueba y una prueba de caída de instancia en RAC: qué medirías en cada una.
b) Explica cuándo llevarías una prueba a producción y qué requisitos exige.
c) Explica por qué una preproducción distinta de producción invalida parte de los resultados y por qué los resultados caducan.

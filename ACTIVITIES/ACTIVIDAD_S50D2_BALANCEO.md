# Actividad práctica — Semana 50, Día 2: Balanceo

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S50D2_BALANCEO.md`).

## 1. Nivel de balanceo

Compara el balanceo por conexión y por consulta, y las opciones de arquitectura (cadena multi-host de libpq, HAProxy, Pgpool-II, balanceadores de plataforma o DNS, lógica en la aplicación). Para cada situación, elige una opción y justifica:

a) Microservicios en Java con dos fuentes de datos (lectura y escritura) y Patroni.
b) Aplicación heredada que no puede distinguir lecturas de escrituras.
c) Clientes `psql` y scripts que solo necesitan encontrar el primario.
d) Reparto de lecturas entre tres réplicas con exclusión de las atrasadas.

## 2. Coherencia de lecturas

Un usuario actualiza su dirección y, al recargar la página, ve la dirección antigua porque la lectura fue a una réplica. Explica la causa, y diseña dos soluciones del material (enrutar al primario las lecturas tras escritura, esperar a que la réplica alcance un LSN), indicando su coste.

## 3. Errores frecuentes

Para cada situación, explica el problema y la corrección:

a) Se añaden tres réplicas "para escalar las escrituras".
b) `target_session_attrs=read-write` se usa como única protección frente a dos primarios.
c) Las conexiones persistentes del pool se quedan en las réplicas que arrancaron primero y el reparto se desequilibra.
d) Pgpool-II y Patroni están configurados para gestionar el failover a la vez.
e) Las consultas de informes en las réplicas se cancelan por conflictos de recuperación.

## 4. Dimensionar y supervisar

a) Explica cuánto puede escalar la lectura con réplicas y por qué conviene dedicar réplicas por perfil.
b) Define las métricas para supervisar el balanceo.
c) Diseña una prueba del comportamiento del balanceo durante un failover, la caída de una réplica y un retraso alto.
d) Indica qué opción de libpq reparte conexiones entre hosts y desde qué versión del cliente existe.

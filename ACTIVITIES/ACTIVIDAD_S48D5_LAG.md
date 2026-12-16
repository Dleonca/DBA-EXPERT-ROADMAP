# Actividad práctica — Semana 48, Día 5: Lag

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S48D5_LAG.md`).

## 1. Transport lag y apply lag

Explica qué mide cada retraso, cómo se calcula y su relación con el RPO y el RTO. Interpreta estos valores de `V$DATAGUARD_STATS` en una standby:

| Métrica | Valor | `DATUM_TIME` |
| --- | --- | --- |
| transport lag | +00 00:00:02 | hace 1 segundo |
| apply lag | +00 00:45:00 | hace 1 segundo |
| apply finish time | +00 00:06:00 | hace 1 segundo |

¿Qué riesgo hay para el RPO y cuál para el RTO? ¿Qué cambiaría si `DATUM_TIME` fuera de hace 20 minutos?

## 2. Causas del lag

Para cada situación, identifica si afecta al transport lag o al apply lag, la causa y la acción:

a) El cierre de mes genera el triple de redo y el enlace es insuficiente.
b) La standby tiene la mitad de CPU que la primaria y muchas consultas de Active Data Guard.
c) Una standby configurada con `DelayMins = 240`.
d) Una snapshot standby abierta para pruebas desde hace dos días.
e) Una base en Maximum Availability muestra transport lag sostenido.

## 3. Umbrales y alertas

Define umbrales de aviso y error del Broker para cuatro standbys con roles distintos (HA local, DR remota, informes con Active Data Guard, standby con retraso intencionado). Justifica cada valor y explica qué alerta adicional configurarías sobre el estado de FSFO cuando el lag impide el failover.

## 4. Análisis y capacidad

a) Describe cómo analizarías la distribución histórica del apply lag en lugar de mirar solo el valor actual.
b) Diseña una comparación entre la tasa de aplicación de la standby y la tasa de redo de la primaria en el pico.
c) Diseña un latido de aplicación para validar la frescura en una standby con Active Data Guard y explica qué requisito de relojes tiene.
d) Explica cómo integrarías el lag en los acuerdos de RPO/RTO por franja horaria.

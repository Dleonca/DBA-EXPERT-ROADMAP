# Actividad práctica — Semana 47, Día 4: Apply services

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S47D4_APPLY_SERVICES.md`).

## 1. Redo Apply y RTO

Explica qué es la aplicación en tiempo real, qué requisito tiene y por qué reduce el RTO de un failover. Relaciona `apply lag` y `apply finish time` con el tiempo que tardaría la standby en estar lista tras perder la primaria. Indica qué vistas consultarías para medir la tasa de aplicación y por qué debe medirse en los picos.

## 2. La aplicación se detiene

Para cada situación, explica la causa probable de que MRP se detenga o no avance, sus consecuencias y la acción:

a) La primaria añadió un datafile y en la standby aparece un archivo `UNNAMED`.
b) La standby perdió archived logs que ya no existen en la primaria (hueco irrecuperable), en 19c.
c) La tasa de aplicación de la standby es inferior a la generación de redo en el cierre de mes.
d) Los informes de Active Data Guard compiten por la CPU con la aplicación.

## 3. Protección contra errores lógicos

Compara dos alternativas para protegerse de un borrado masivo erróneo: una standby con `DELAY` de 4 horas frente a Flashback Database en la standby. Analiza su efecto en el RTO de failover, en el consumo de recursos y en la facilidad para recuperar datos anteriores al error. Indica cuál elegirías para una base crítica y por qué.

## 4. Uso y supervisión

a) Una aplicación de informes exige datos con menos de 5 segundos de antigüedad en la standby. Explica qué mecanismo de Active Data Guard usarías.
b) Explica qué aporta `DB_LOST_WRITE_PROTECT`.
c) Compara Redo Apply con SQL Apply (standby lógica) en tipos de datos soportados y uso.
d) Diseña la supervisión diaria de los servicios de aplicación.

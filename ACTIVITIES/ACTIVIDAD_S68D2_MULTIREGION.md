# Actividad práctica — Semana 68, Día 2: Multi-region

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S68D2_MULTI_REGION.md`).

## 1. Preguntas y patrones

Enumera las preguntas que definen una arquitectura multirregión y compara los cinco patrones del material (activo–pasivo, lecturas globales, escritura particionada por región, activo–activo multilíder, consenso entre regiones) en latencia de escritura, RPO, complejidad y riesgo de conflictos. Explica el dilema fundamental entre latencia y consistencia.

## 2. Matriz de decisión

Una plataforma de comercio global opera en América, Europa y Asia. Elige el patrón **por tipo de dato** y justifica:

a) Catálogo de productos.
b) Carritos y pedidos de clientes (con residencia de datos por región).
c) Inventario global compartido.
d) Pagos.
e) Datos de analítica.

## 3. Failover regional

Diseña el failover regional para el patrón activo–pasivo: árbitro en una tercera región o decisión humana, cercado de la región original, runbook, enrutamiento global y failback. Explica qué dependencias ocultas de la región primaria (secretos, IAM, DNS, observabilidad, artefactos) podrían impedir operar desde la región pasiva y cómo las eliminarías.

## 4. Multilíder y costes

a) Explica cómo evitar los bucles en una replicación lógica bidireccional (16+) y qué no resuelve la replicación lógica nativa (conflictos, DDL, secuencias).
b) Explica cómo generarías identificadores globales sin coordinación.
c) Enumera los costes de una arquitectura multirregión.
d) Compara las opciones gestionadas (Aurora Global Database) y Oracle Global Data Services con su licenciamiento.
e) Diseña una prueba periódica de pérdida de región que mida RPO y RTO reales.

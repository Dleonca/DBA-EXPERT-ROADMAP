# Actividad práctica — Semana 51, Día 5: Disaster recovery tests

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S51D5_DISASTER_RECOVERY_TESTS.md`).

## 1. Tipos de prueba y calendario

Explica los tipos de prueba del material (de revisión documental a prueba completa) y la diferencia entre pruebas de componente y de extremo a extremo. Diseña un calendario anual de pruebas para una organización con tres tiers de sistemas, indicando qué prueba se hace a cada tier y con qué frecuencia.

## 2. Plan de una prueba

Redacta el plan de una prueba de DR de la base del ERP en Oracle con Data Guard y FSFO en preproducción: objetivo, escenario, criterios de éxito medibles definidos de antemano (RTA, RPA, funcionalidad), roles (quién ejecuta, quién observa, quién decide), aislamiento del entorno, plan de vuelta atrás y comunicación.

## 3. Ejecución y hallazgos

Durante la prueba ocurren estas incidencias. Clasifica cada una como hallazgo y define la acción correctora, con responsable:

a) El runbook menciona un servidor que ya no existe.
b) La contraseña de emergencia está en un gestor que depende del CPD caído.
c) La restauración tardó el doble del RTO por el ancho de banda.
d) La aplicación no reconectó sola a la nueva primaria.
e) El entorno de prueba empezó a enviar correos a clientes reales.

Explica por qué el runbook debe ejecutarse tal como está escrito, idealmente por personas distintas de sus autores.

## 4. Automatización, ransomware y evidencia

a) Diseña una prueba automatizada de restauración de PostgreSQL y explica qué evidencia conservaría para auditoría.
b) Diseña una prueba específica de ransomware (desde copias inmutables, en entorno limpio) y una prueba de pérdida de claves.
c) Explica por qué una prueba que "no puede fallar" no aporta información y por qué los resultados de las pruebas caducan.
d) Explica cómo protegerías y eliminarías los datos reales restaurados durante las pruebas.

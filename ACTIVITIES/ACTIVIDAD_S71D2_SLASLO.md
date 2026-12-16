# Actividad práctica — Semana 71, Día 2: SLA y SLO

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S71D2_SLA_Y_SLO.md`).

## 1. Jerarquía y coherencia

Explica la jerarquía SLI → SLO → SLA y la relación entre SLA, OLA y UC. El negocio firmó con un cliente un SLA de disponibilidad del 99,95 % para una plataforma que depende de un proveedor cloud con un SLA del 99,9 % para la base de datos. Analiza la coherencia, calcula aproximadamente un SLA compuesto con los UC y explica qué compensan realmente los SLA de los proveedores.

## 2. Especificar SLI

Especifica (fuente, qué se cuenta como bueno, qué como total, ventana) un SLI para cada aspecto de un servicio de base de datos:

a) Disponibilidad.
b) Latencia de las consultas críticas.
c) Frescura de las réplicas de lectura (con datos del motor).
d) Durabilidad.
e) Recuperabilidad.

Explica por qué los SLI medidos solo en el servidor no incluyen red ni aplicación, y qué diferencia hay entre ventanas móviles y de calendario.

## 3. Presupuesto de errores y alertas

a) Calcula el presupuesto de errores mensual de un SLO del 99,9 % de disponibilidad.
b) Redacta una política de presupuesto de errores que afecte a la gestión de cambios.
c) Explica por qué se alerta por tasa de consumo del presupuesto y no por cada error, y diseña (en palabras) dos alertas de consumo rápido y lento.
d) Explica por qué un SLO del 100 % no es alcanzable ni deseable.

## 4. Definición, informe y revisión

a) Describe el proceso para definir los SLO de una base de datos a partir de líneas base, impacto en el negocio y coste, y por qué deben ser más exigentes que el SLA.
b) Propón SLO de ejemplo para una carga OLTP y otra analítica.
c) Diseña un informe mensual de cumplimiento para dos audiencias distintas.
d) Explica qué aporta publicar SLO de la plataforma de bases de datos interna como producto y con qué frecuencia revisarías los SLO.

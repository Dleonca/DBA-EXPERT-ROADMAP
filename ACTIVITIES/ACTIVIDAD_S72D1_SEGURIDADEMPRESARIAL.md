# Actividad práctica — Semana 72, Día 1: Seguridad empresarial

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S72D1_SEGURIDAD_EMPRESARIAL.md`).

## 1. La seguridad como programa

Explica por qué la seguridad de las bases de datos debe organizarse como un programa y no como medidas sueltas. Describe los roles del gobierno de seguridad del material y el papel del DBA en él, y explica qué aporta alinearse con un marco de referencia (ISO 27001, NIST CSF, CIS).

## 2. Amenazas y capas de defensa

Para cada amenaza principal de las bases de datos, indica qué capa de defensa la mitiga (red, identidad, configuración, cifrado, auditoría y detección, copias) y un control concreto:

a) Robo de credenciales de un DBA.
b) Inyección SQL desde la aplicación.
c) Abuso de privilegios por un administrador interno.
d) Ransomware que cifra servidores y backups.
e) Vulnerabilidad conocida sin parchear en el motor.
f) Exposición de una base a Internet por error de configuración.

## 3. Identidades, privilegios y separación de funciones

a) Diseña un modelo de roles con mínimo privilegio en PostgreSQL (propietario de objetos, aplicación, solo lectura, operadores, DBA nominales) y explica por qué la aplicación no debe ser propietaria del esquema.
b) Diseña la separación de funciones en Oracle (administración, auditoría, gestión de claves, backups) e indica qué productos tienen requisitos de licencia.
c) Explica el gobierno de identidades: cuentas nominales, PAM/JIT, cuentas de servicio con secretos gestionados y revisiones periódicas.

## 4. Operación del programa

a) Diseña la verificación automática de la línea base de seguridad en toda la flota.
b) Redacta una política de parches con plazos por severidad y gestión de excepciones, equilibrando seguridad y estabilidad.
c) Define al menos cuatro casos de uso de detección para el SIEM basados en la auditoría de bases de datos.
d) Explica cómo integrarías la seguridad en el desarrollo, los cambios, la nube y la cadena de suministro.
e) Define métricas del programa de seguridad.

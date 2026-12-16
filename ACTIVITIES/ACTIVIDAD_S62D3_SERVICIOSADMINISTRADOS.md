# Actividad práctica — Semana 62, Día 3: Servicios administrados

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S62D3_SERVICIOS_ADMINISTRADOS.md`).

## 1. Espectro y responsabilidades

Describe el espectro de modelos (on-premise, IaaS, servicio administrado, serverless o autónomo) y construye una matriz de responsabilidades para estas tareas en cada modelo: hardware, SO, parches del motor, backups, alta disponibilidad, diseño del esquema, optimización de consultas, seguridad de acceso y recuperación ante errores lógicos.

## 2. Matriz de decisión

Para un nuevo sistema de facturación en PostgreSQL con RPO de 5 minutos, RTO de 1 hora, extensiones específicas y requisitos de residencia de datos, construye una matriz de decisión entre RDS, Aurora, Azure Flexible Server, Kubernetes con operador y autogestión en máquinas virtuales. Incluye criterios funcionales, de disponibilidad, recuperación, seguridad, control, coste total y portabilidad, y justifica tu recomendación.

## 3. Coste total y dependencia

a) Enumera los costes ocultos de un servicio administrado que pueden superar el coste de las instancias.
b) Explica qué es la dependencia del proveedor y qué medidas la mitigan (backups lógicos, funciones propietarias, estrategia de salida).
c) Redacta el resumen de un plan de salida para una base en Aurora.
d) Explica por qué el SLA del proveedor no equivale a la disponibilidad que percibe el negocio.

## 4. Gobierno de la flota

a) Redacta un extracto de estándar de la organización para bases administradas por tier (red, cifrado, HA, backups, etiquetas, monitorización).
b) Explica cómo comprobarías automáticamente su cumplimiento.
c) Explica cómo gestionarías el mantenimiento y las retiradas de versiones impuestos por el proveedor.
d) Compara servicios administrados con Kubernetes y operadores para una organización con una plataforma Kubernetes madura.
e) Explica por qué el DBA debe seguir siendo experto en el motor aunque use servicios administrados.

# Actividad práctica — Semana 25, Día 5: Scheduler

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S25D5_SCHEDULER_MANTENIMIENTO.md`).

## 1. Tareas automáticas y licencias

Una base Enterprise Edition tiene contratado el Diagnostics Pack pero no el Tuning Pack. Indica, para cada cliente de las tareas automáticas descrito en el material, si lo mantendrías activo o lo desactivarías y por qué. Indica con qué paquete administrativo lo harías y qué vistas consultarías para comprobar su estado e historial.

## 2. Ajustar las ventanas

El negocio tiene esta agenda: facturación nocturna de 22:00 a 01:00 de lunes a viernes, copias de 01:00 a 02:00, y cargas masivas los sábados de 08:00 a 14:00. Las ventanas de mantenimiento están con los valores por defecto.

Propón el horario y la duración de las ventanas para días laborables y fin de semana, justifica cada decisión y explica qué precaución tomarías al cambiar los atributos de una ventana que podría estar abierta.

## 3. CDB con muchas PDB

Una CDB tiene 40 PDB y cada noche, al abrirse la ventana, la CPU del servidor se satura y algunas tareas acaban `STOPPED`. Diagnostica la causa y propone las medidas del material (límite de PDB simultáneas, escalonamiento, revisión del historial).

## 4. Trabajos del DBA

Diseña la organización de los trabajos de mantenimiento propios del DBA (purga de papelera, rotación de registros, validación de copias con alerta). Para cada uno decide: esquema propietario, clase, si usarías una cadena, cómo lo harías idempotente, qué notificaciones configurarías (por fallo y por ausencia) y qué harías con todos ellos al abrir un clon de producción. Justifica por qué no los crearías como `SYS`.

# Actividad práctica — Semana 23, Día 5: Scheduler

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S23D5_SCHEDULER.md`).

## 1. Elegir los objetos del Scheduler

La empresa tiene tres procesos nocturnos: una carga de ventas, una validación que solo debe ejecutarse si la carga terminó bien, y una publicación de informes; si la validación falla, debe enviarse una alerta. Además, hay una purga de históricos que comparten varias bases y una exportación que ejecuta un *script* del SO.

Diseña la solución indicando qué objetos usarías (programa, calendario, trabajo, clase, cadena, credencial) y por qué, sin escribir el código PL/SQL.

## 2. Revisar un trabajo

Revisa esta definición descrita en palabras y señala al menos cinco problemas con su corrección:

"Trabajo `PURGA_LOG` creado sin indicar si está habilitado, con `START_DATE` sin zona horaria, sin duración máxima, sin clase asignada, que borra todos los registros antiguos en una sola transacción y cuyo propietario tiene `CREATE ANY JOB`. El historial del Scheduler conserva todo indefinidamente."

## 3. El clon de producción

El equipo de QA abre un clon recién restaurado de producción y, a los pocos minutos, los clientes reales reciben correos duplicados y una integración envía pedidos a un proveedor. Explica qué ocurrió, qué parámetro debió ajustarse y en qué momento, y qué más revisarías en un clon antes de abrirlo.

## 4. Ventanas, recursos y migración

a) Las ventanas de mantenimiento por defecto coinciden con el horario de facturación nocturna del negocio. Explica qué tareas se ejecutan en ellas y qué decisión tomarías.
b) La base no tiene Tuning Pack, pero la tarea automática del asesor de SQL está activa. Clasifica el riesgo y la acción.
c) Hay trabajos antiguos en `DBMS_JOB` que se apoyaban en que su creación se confirmaba con la transacción. Explica qué cambia al migrarlos a `DBMS_SCHEDULER`.
d) Compara en una tabla breve qué ofrece el Scheduler frente a la solución que usarías en PostgreSQL para cadenas, trabajos del SO y ventanas con control de recursos.

# Actividad práctica — Semana 1, Día 1: Rol del DBA

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S1D1_ROLDBA.md`).

1. **Asignar la tarea al pilar y al tipo de DBA.** Una empresa de comercio electrónico recibió estas solicitudes en una semana. Para cada una, indica el pilar o los pilares de responsabilidad afectados (seguridad, disponibilidad, rendimiento, mantenimiento, integridad, recuperabilidad), el área de responsabilidad del material y qué tipo de DBA la atendería en una empresa grande. Justifica en una línea las que afecten a más de un pilar.
   - a) El checkout tarda 8 segundos en las horas pico.
   - b) Un pasante del área de marketing tiene permiso para borrar la tabla de pedidos.
   - c) Hay que aplicar el parche de seguridad de la nueva versión menor del motor.
   - d) Aparecen pedidos que apuntan a clientes que no existen.
   - e) Nadie sabe cuánto tardaría restaurar la base de datos si el disco principal falla.
   - f) La empresa quiere mover la base de datos a un servicio gestionado en la nube.

2. **Balancear pilares en conflicto.** Para cada propuesta, explica qué pilar mejora, cuál podría empeorar y qué información de negocio (SLA, RPO, RTO, normativa) necesitarías antes de recomendar o rechazar el cambio:
   - a) Activar la auditoría de todas las consultas sobre la tabla de clientes.
   - b) Configurar la replicación sincrónica hacia un segundo centro de datos.
   - c) Cifrar todos los datos almacenados.
   - d) Retrasar el mantenimiento mensual tres meses para no interrumpir la temporada de ventas.

3. **Diseñar una estrategia de backup a partir de RPO y RTO.** El negocio acuerda para la base de datos de pedidos un RPO de 15 minutos y un RTO de 2 horas; para la base de datos de reportes internos, un RPO de 24 horas y un RTO de 1 día. Para cada una, propone una combinación de backups (completo, incremental, diferencial), decide si necesita PITR y explica por qué. Indica cuál de las dos exige además mecanismos de alta disponibilidad (réplica, *standby*, *failover*) y por qué un backup no es suficiente por sí solo para cumplir su RTO.

4. **Analizar un incidente desde la perspectiva profesional.** Un viernes por la tarde, un desarrollador ejecuta un `DELETE` sin `WHERE` sobre la tabla de pedidos en producción. El último backup completo es de las 02:00 y nunca se ha probado una restauración. Analiza el caso y responde:
   - a) Qué escenario de falla del material es y por qué es el más común en la práctica.
   - b) Qué mecanismo te permitiría volver al estado anterior al `DELETE` y qué necesitas tener para usarlo.
   - c) Qué controles del rol del DBA habrían evitado o limitado el incidente (mínimo privilegio, documentación, pruebas de recuperación).
   - d) Con qué otros roles (desarrollo, infraestructura, seguridad, negocio) tendrías que comunicarte durante y después del incidente, y para qué.

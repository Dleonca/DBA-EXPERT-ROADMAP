# Actividad práctica — Semana 11, Día 2: ACID

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S11D2_ACID.md`).

1. **Mecanismo detrás de cada propiedad.** Construye una tabla con las cuatro propiedades ACID y, para cada una, el mecanismo que la implementa en PostgreSQL y en Oracle (log de escritura anticipada, undo o versiones de fila, restricciones, MVCC, bloqueos), y un ejemplo de qué podría romperla en la práctica (configuración, hardware, diseño). Explica en particular cómo consigue PostgreSQL la atomicidad sin un undo separado y qué consecuencia tiene esa decisión sobre el trabajo posterior de limpieza.

2. **Consistencia: lo que garantiza la base y lo que no.** Para cada regla de una aseguradora, indica si la consistencia la puede garantizar la base de datos (y con qué restricción: inmediata, diferida o no validada) o si depende de la aplicación:
   - a) Una póliza siempre pertenece a un cliente existente.
   - b) La prima nunca es negativa.
   - c) Dos pólizas intercambian su número de orden en la misma transacción.
   - d) Una póliza de vida solo puede emitirse si el cliente pasó un examen médico registrado en un sistema externo.
   - e) Hay que añadir una clave foránea a una tabla de 100 millones de filas sin bloquearla durante la validación.

3. **Recuperación tras una caída.** Describe, paso a paso, qué hace cada motor al arrancar después de un corte de corriente: desde dónde empieza a leer el log, qué rehace y qué deshace (y cuándo). Explica qué son las páginas rotas, cómo las evita `full_page_writes` en PostgreSQL y qué ocurre si el sistema operativo informa un fallo de `fsync`. Indica qué mensajes esperarías ver en el registro del servidor.

4. **Durabilidad configurable.** El equipo propone tres cambios para acelerar la escritura. Evalúa cada uno: qué ganancia aporta, qué datos podrían perderse y en qué escenario (caída del servidor, del sistema operativo o del almacenamiento):
   - a) `synchronous_commit = off` para todo el clúster de PostgreSQL.
   - b) Lo mismo, pero solo para la tabla de registros de navegación.
   - c) Confirmación asíncrona o sin espera del log en Oracle para un proceso de carga.
   - d) Tablas o cargas sin registro (*unlogged* / `NOLOGGING`) para una tabla de staging.

   Explica también por qué durabilidad no es lo mismo que recuperabilidad y qué datos podrían perderse en una conmutación por error con replicación asíncrona.

# Actividad práctica — Semana 7, Día 3: Procedimientos

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S7D3_PROCEDIMIENTOS.md`).

1. **¿Función o procedimiento?** Para cada necesidad, decide si la implementarías como función o como procedimiento en PostgreSQL y justifícalo:
   - a) Calcular el saldo de una cuenta para mostrarlo en una consulta junto a otros datos.
   - b) Purgar cada noche 40 millones de registros de auditoría antiguos sin generar una sola transacción enorme.
   - c) Validar un dato dentro de una restricción `CHECK`.
   - d) Recalcular en lotes los intereses de un millón de préstamos y confirmar cada lote.

2. **El error de contexto atómico.** Un procedimiento `purgar_auditoria(dias)` que hace `COMMIT` cada 10 000 filas funciona desde `psql`, pero falla con `invalid transaction termination` en cada una de estas situaciones. Explica la causa de cada una y cómo la resolverías:
   - a) Se invoca desde una aplicación Java con autocommit desactivado.
   - b) Se definió como `SECURITY DEFINER` para que un rol de operación lo ejecute sin privilegios sobre la tabla.
   - c) El `COMMIT` está dentro de un bloque con sección `EXCEPTION` para registrar errores.
   - d) Se llama desde una función que el planificador de tareas ejecuta con `SELECT`.

3. **Proceso reanudable e idempotente.** Diseña un procedimiento de purga por lotes que pueda interrumpirse (por un reinicio o un error) y retomarse sin repetir ni saltar trabajo. Describe la tabla de control que usarías, qué información guardaría tras cada lote, cómo decidirías el tamaño del lote según el material y cómo verían otras sesiones el progreso mientras el proceso se ejecuta.

4. **Operación en producción.** El procedimiento del punto 3 se ejecuta cada noche a través de PgBouncer en modo transacción y tarda 2 horas. Explica qué efecto tiene sobre las conexiones del *pooler* y qué recomendarías. Explica también qué ocurre con el nivel de aislamiento de cada nueva transacción tras un `COMMIT` dentro del procedimiento, cuándo usarías `COMMIT AND CHAIN` y cómo programarías la ejecución nocturna con `pg_cron`.

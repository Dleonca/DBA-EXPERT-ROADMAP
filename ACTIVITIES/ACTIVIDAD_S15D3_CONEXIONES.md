# Actividad práctica — Semana 15, Día 3: Conexiones

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S15D3_CONEXIONES.md`).

1. **Cuántas conexiones son útiles.** Una aplicación tiene 30 servidores web con un pool de 50 conexiones cada uno, contra un PostgreSQL de 16 núcleos con `max_connections = 1600`. Explica, según el material, qué problemas causa este número de conexiones (procesos, memoria, contención, instantáneas) aunque la mayoría estén inactivas. Propón un diseño con un pool central (PgBouncer en modo transacción), calcula un tamaño de pool razonable para el servidor y explica qué limitaciones de estado de sesión impone el modo transacción a la aplicación.

2. **Diseñar `pg_hba.conf`.** Escribe un `pg_hba.conf` de producción para estas necesidades: administración local por socket Unix sin contraseña para la cuenta del sistema; la aplicación desde la subred 10.20.0.0/24 con SCRAM y cifrado obligatorio; la réplica desde una IP concreta para replicación; los analistas desde la VPN solo a la base de reportes; y rechazo explícito de todo lo demás. Explica por qué importa el orden de las reglas, cómo se evalúan paso a paso y cómo validarías el archivo antes de recargarlo.

3. **Errores de conexión y su causa.** Para cada error, explica la causa probable y dónde mirarías:
   - a) "no pg_hba.conf entry for host ..., user ..., database ..., no encryption".
   - b) "sorry, too many clients already".
   - c) "password authentication failed for user" justo después de migrar el servidor.
   - d) "remaining connection slots are reserved for roles with the SUPERUSER attribute".
   - e) La conexión tarda 30 segundos en fallar.

4. **Tiempos, monitoreo y contraseñas.** Analiza y propone acción:
   - a) Hay decenas de sesiones "idle in transaction" desde hace horas: indica qué parámetro de tiempo máximo usarías y qué riesgo tienen esas sesiones.
   - b) Describe la consulta de monitoreo que agruparía las conexiones por aplicación, usuario, origen y estado.
   - c) Un rol tiene contraseña en MD5: describe el procedimiento para migrarlo a SCRAM sin cortar a la aplicación.
   - d) Decide cuándo cancelarías una sesión problemática y cuándo la terminarías.

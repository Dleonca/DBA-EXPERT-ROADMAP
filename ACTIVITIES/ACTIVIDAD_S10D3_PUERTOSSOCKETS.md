# Actividad práctica — Semana 10, Día 3: Puertos y sockets

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S10D3_PUERTOS_SOCKETS.md`).

1. **¿Dónde escucha la base?** Un servidor muestra estas líneas de escucha. Para cada una, explica qué significa la dirección de escucha, desde dónde se puede conectar y si representa un riesgo o una mala configuración:
   - a) PostgreSQL en `127.0.0.1:5432`.
   - b) PostgreSQL en `0.0.0.0:5432`.
   - c) El listener de Oracle en `*:1521`.
   - d) Un socket Unix de PostgreSQL en `/var/run/postgresql/.s.PGSQL.5432`.

   Indica qué parámetro cambiarías en cada motor para que la base acepte conexiones solo desde la interfaz de la red interna.

2. **Errores de conexión y su capa.** Para cada mensaje de error que recibe un cliente, indica qué está ocurriendo a nivel de sockets y en qué componente buscarías la causa:
   - a) "Connection refused".
   - b) "Connection timed out".
   - c) "ORA-12514: el listener no conoce actualmente el servicio solicitado".
   - d) "no pg_hba.conf entry for host".

   Describe cómo comprobarías la conectividad al puerto desde el cliente sin usar el cliente de la base de datos.

3. **El listener de Oracle.** Explica cómo se conecta un cliente a Oracle pasando por el listener (desde el `listen` hasta la sesión) y compáralo con el camino en PostgreSQL. Explica la diferencia entre el registro dinámico y el registro estático de servicios, y por qué hace falta el registro estático para conectarse con la instancia detenida y poder arrancarla de forma remota.

4. **Estados de conexión anómalos.** Analiza cada situación del material y propone acción:
   - a) Cientos de sockets en `CLOSE_WAIT` en el servidor de aplicaciones: explica qué lado no está cerrando y por qué no es un problema de la base.
   - b) Un servidor de aplicaciones que abre y cierra miles de conexiones por minuto empieza a fallar al conectar: explica el agotamiento de puertos efímeros y qué solución estructural propone el material.
   - c) En picos de conexiones, algunos clientes no consiguen conectar aunque la base tiene `max_connections` disponible: explica el desbordamiento de la cola de aceptación y cómo lo detectarías.

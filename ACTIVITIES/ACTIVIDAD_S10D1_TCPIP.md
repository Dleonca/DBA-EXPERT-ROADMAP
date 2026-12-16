# Actividad práctica — Semana 10, Día 1: TCP/IP

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S10D1_TCP_IP.md`).

1. **Ubicar el problema en su capa.** Para cada síntoma de conexión a una base de datos, indica en qué capa del modelo se origina probablemente (enlace, red, transporte, aplicación) y qué comprobarías primero:
   - a) El cliente no llega al servidor y `ping` a la puerta de enlace tampoco responde.
   - b) Las consultas pequeñas funcionan, pero las que devuelven muchos datos se quedan colgadas a través de una VPN.
   - c) La conexión se establece, pero la base rechaza al usuario.
   - d) El servidor de base de datos está en otra subred y no hay ruta hacia ella desde el cliente.

   Para la b), explica qué papel juegan la MTU y la fragmentación.

2. **Latencia y viajes de ida y vuelta.** Una aplicación en un centro de datos remoto con 40 ms de latencia ejecuta un proceso que recupera 100 000 filas, una por viaje, y además hace 5 000 consultas pequeñas en un bucle. Calcula aproximadamente cuánto tiempo se va solo en viajes de ida y vuelta y propone dos cambios para reducirlo según el material (tamaño de recuperación por lotes, menos llamadas). Explica también cómo afectaría esa misma latencia a una replicación síncrona hacia un segundo sitio y qué consecuencia tiene sobre el tiempo de cada `COMMIT`.

3. **Conexiones muertas y medio abiertas.** Entre la aplicación y la base hay un cortafuegos que elimina las conexiones inactivas tras 30 minutos. Los usuarios reciben errores al volver de comer y en la base aparecen sesiones que nadie usa. Explica qué es una conexión medio abierta, por qué ninguno de los dos extremos se entera, y diseña la configuración de *keepalive* en PostgreSQL y de detección de conexiones muertas en Oracle Net para resolverlo. Indica cómo detectarías esas sesiones fantasma desde cada motor.

4. **Socket local, NAT y responsabilidades.** Analiza y decide:
   - a) Un script de mantenimiento se ejecuta en el propio servidor: ¿conectarías por socket Unix o por TCP? Justifica por rendimiento y por seguridad.
   - b) Todas las conexiones aparecen en la base con la misma dirección IP de origen porque pasan por NAT: explica qué problema crea para la auditoría y el control de acceso.
   - c) Para medir si una consulta lenta es culpa de la red o del servidor, describe cómo compararías la latencia de red con el tiempo de ejecución medido en el servidor.
   - d) Indica qué parte del diagnóstico corresponde al DBA y cuál al equipo de redes.

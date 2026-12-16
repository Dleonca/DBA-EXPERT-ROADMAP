# Actividad práctica — Semana 10, Día 2: DNS

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S10D2_DNS.md`).

1. **Diseñar los nombres de una base de datos.** Una empresa tiene un PostgreSQL primario, una réplica de lectura y un Oracle RAC de 2 nodos. Diseña los registros DNS necesarios (tipo de registro, nombre y a qué apunta) para que las aplicaciones usen nombres de servicio estables y no nombres de servidores físicos. Justifica el TTL que elegirías para el nombre del primario de PostgreSQL pensando en un *failover*, y explica cómo resuelve Oracle RAC este problema con SCAN.

2. **La resolución paso a paso.** Describe el camino completo que sigue la resolución de un nombre en Linux cuando una aplicación se conecta a `bd-pedidos.empresa.local` (orden de `/etc/hosts` y DNS, `resolv.conf`, dominio de búsqueda, cachés). Luego explica por qué `dig` puede devolver una dirección correcta mientras la aplicación sigue conectándose a la antigua, indicando al menos dos causas del material (cachés del cliente, caché de la JVM, `/etc/hosts`, orden IPv6/IPv4).

3. **DNS como causa de incidentes.** Analiza cada caso, explica la causa y la solución:
   - a) Las conexiones a PostgreSQL tardan varios segundos en establecerse y el servidor tiene activado el registro de nombres de equipo de los clientes.
   - b) Tras un *failover* realizado a las 10:00, parte de las aplicaciones Java sigue escribiendo en el antiguo primario a las 10:30.
   - c) El servidor DNS corporativo cae y la base de datos deja de aceptar conexiones de ciertos clientes.
   - d) Un certificado TLS falla la verificación porque la aplicación se conecta por dirección IP.

4. **Conexiones con varios equipos.** Escribe una cadena de conexión de PostgreSQL que liste el primario y la réplica para que la aplicación encuentre siempre el servidor que acepta escrituras, y explica qué parámetro lo hace posible. Después, propone una política de uso de `/etc/hosts` en los servidores de bases de datos: en qué casos lo aceptarías (por ejemplo, para nombres internos del clúster) y qué riesgos introduce frente al DNS.

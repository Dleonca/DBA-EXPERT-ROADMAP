# Actividad práctica — Semana 1, Día 3: Arquitectura cliente-servidor

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md`).

1. **Diagrama de tu propio sistema.** Elige un sistema conocido (por ejemplo, la web de reservas de un cine, la aplicación de un banco o el sistema de matrículas de una universidad). Dibuja en Markdown (con texto y flechas) su arquitectura de tres capas, indicando para cada capa la tecnología que supones que usa. Después identifica todos los componentes que actúan a la vez como cliente y como servidor (incluido un *pooler* si lo añades) y justifica por qué cumplen ambos roles.

2. **Dos capas o tres capas.** Para cada uno de los siguientes casos, decide si usarías una arquitectura de dos capas o de tres capas (o N-Tier). Justifica en 2 líneas con al menos una ventaja o desventaja de la tabla del material.
   - a) Un DBA que revisa a diario el estado de una base de datos con pgAdmin.
   - b) Una tienda en línea con 20 000 visitantes simultáneos en temporada alta.
   - c) Una pequeña aplicación de escritorio de inventario que usan 3 personas en la misma oficina.
   - d) Una aplicación móvil de un banco que se usa desde internet.

3. **Diagnóstico por capas.** Una aplicación en Java que se conecta a PostgreSQL muestra cada uno de estos síntomas por separado. Para cada síntoma, indica en qué capa o paso del ciclo solicitud–respuesta está el problema (red, autenticación, autorización o capacidad del servidor), qué comprobarías primero y por qué.
   - a) El cliente no logra abrir la conexión: se agota el tiempo de espera sin recibir respuesta.
   - b) La conexión llega al servidor, pero se rechaza porque ninguna regla de `pg_hba.conf` coincide con su origen.
   - c) La aplicación se conecta sin problema, pero recibe un error al intentar leer la tabla `facturas`.
   - d) En la hora de mayor uso, algunas conexiones nuevas se rechazan, aunque a otras horas todo funciona.

4. **Conectar la misma aplicación a los dos motores.** Una empresa quiere que su backend se conecte a una base de datos PostgreSQL llamada `ventas` y a otra Oracle cuyo servicio es `ventasprod`, ambas en el servidor `db-ventas.empresa.local` y en sus puertos habituales. Escribe la cadena de conexión JDBC para cada motor (exigiendo cifrado en la de PostgreSQL), indicando qué parte corresponde al protocolo, al host, al puerto y al destino. Después explica, en un párrafo, qué componente recibe primero la conexión en cada motor, dónde se configuraría el cifrado del canal en el caso de Oracle y por qué el mismo driver no sirve para los dos.

# Actividad práctica — Semana 10, Día 5: TLS y certificados

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S10D5_TLS_CERTIFICADOS.md`).

1. **Elegir el nivel de protección del cliente.** Para cada conexión a PostgreSQL, elige el valor de `sslmode` del cliente y justifica qué ataque evita y cuál no:
   - a) Un desarrollador que se conecta a una base de pruebas en su propia red.
   - b) Una aplicación de pagos que se conecta a través de una red compartida.
   - c) Un proceso de replicación entre dos centros de datos.

   Explica por qué `require` cifra pero no protege contra un intermediario, y qué necesita el cliente para usar `verify-full`.

2. **Diseñar los certificados.** Diseña los certificados para un PostgreSQL con primario y réplica detrás de un nombre de servicio común, y para un Oracle con listener TCPS. Decide: qué autoridad de certificación usarías (interna o pública), qué nombres debe contener el certificado (incluidos los nombres alternativos), dónde se guardan la clave privada y la cadena (archivos en PostgreSQL, wallet en Oracle) y qué permisos deben tener. Explica cómo exigirías TLS para ciertos usuarios en `pg_hba.conf` y cómo implementarías autenticación por certificado de cliente (TLS mutuo).

3. **TLS frente al cifrado nativo de Oracle Net.** Un auditor pregunta si las conexiones a Oracle "están cifradas". Compara el cifrado nativo de Oracle Net con TLS (TCPS) en cuanto a autenticación del servidor, gestión de certificados y protección frente a intermediarios. Describe cómo comprobarías desde la base qué sesiones están cifradas y con qué método. Por último, explica qué protege TLS y qué no protege (datos en reposo, credenciales débiles, una aplicación comprometida).

4. **Operación de certificados.** Analiza y propone acción:
   - a) Un certificado del servidor caduca un sábado por la noche y todas las aplicaciones con verificación dejan de conectarse. Diseña un inventario y una alerta de caducidad.
   - b) Hay que rotar el certificado de PostgreSQL sin reiniciar la base: describe los pasos.
   - c) Un balanceador termina TLS delante de la base: explica qué tramo queda sin cifrar y qué implicaciones tiene.
   - d) Describe cómo comprobarías qué certificado presenta realmente el servicio en su puerto, independientemente de lo que diga el archivo de configuración.

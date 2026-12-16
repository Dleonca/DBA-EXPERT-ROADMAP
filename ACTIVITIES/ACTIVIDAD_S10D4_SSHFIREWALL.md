# Actividad práctica — Semana 10, Día 4: SSH y firewall

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S10D4_SSH_FIREWALL.md`).

1. **Endurecer el acceso SSH.** Diseña la configuración de acceso SSH a los servidores de bases de datos de una empresa con estas reglas: los administradores entran solo desde un bastión, nadie entra directamente como `root` ni como `postgres`/`oracle`, no se permiten contraseñas y un proceso automático de copias necesita copiar archivos a otro servidor. Indica las directivas de `sshd_config` que usarías, cómo restringirías la clave del proceso de copias en `authorized_keys` y por qué el reenvío del agente de SSH es un riesgo en un bastión compartido.

2. **Túneles.** Un analista necesita usar una herramienta gráfica desde su portátil contra una base PostgreSQL que solo es accesible desde la red interna, a la que se llega a través de un bastión. Describe el túnel SSH que montarías (qué puerto local, hacia qué destino, a través de qué equipo), qué tráfico protege y qué no protege, y qué riesgo existe si el analista deja el túnel abierto. Indica también qué pasaría con la verificación de `known_hosts` si el servidor se reinstala.

3. **Reglas del cortafuegos para cada plataforma.** Diseña las reglas de cortafuegos (con zonas y servicios de `firewalld`) para:
   - a) Un PostgreSQL que debe aceptar conexiones de la subred de aplicaciones y de su réplica, y SSH solo desde el bastión.
   - b) Un Oracle con listener en puerto estándar, Enterprise Manager y Data Guard hacia un servidor remoto.

   Justifica la elección entre descartar y rechazar el tráfico no permitido, y explica cómo se relacionan estas reglas con los cortafuegos de red y de la nube dentro de la defensa en profundidad.

4. **Diagnosticar un bloqueo.** Tras un cambio en el cortafuegos, una aplicación deja de conectarse a Oracle de forma intermitente: las conexiones nuevas funcionan, pero las sesiones largas se cortan. Describe el procedimiento del material para saber si el cortafuegos está bloqueando (registro de paquetes rechazados, seguimiento de conexiones, prueba desde el cliente), qué relación puede tener con los tiempos de inactividad del seguimiento de conexiones y cómo gestionarías el cambio para que no vuelva a ocurrir. Indica qué papel puede tener SELinux si cambias el puerto de la base.

# Actividad práctica — Semana 62, Día 5: Redes cloud

> Actividad de refuerzo, no es un examen. Apóyate solo en el material del día (`FUNDAMENTALS/S62D5_REDES_CLOUD.md`).

## 1. Red de una plataforma de datos

Diseña la red de una plataforma de datos en una región: VPC/VNet/VCN, subredes por capa (aplicación, base de datos aislada, administración), grupos de seguridad con reglas mínimas por grupo de origen y puerto, endpoints privados para backups, secretos, claves y logs, y acceso administrativo sin puertos públicos. Usa las equivalencias entre proveedores del material para indicar el nombre de cada componente en AWS, Azure y OCI.

## 2. Diagnóstico de conectividad

Para cada problema, identifica la causa probable y cómo lo diagnosticarías:

a) La aplicación resuelve el endpoint de la base a una IP pública en lugar de la privada.
b) La conexión se establece, pero las respuestas no vuelven en una subred con listas de seguridad sin estado.
c) No se puede crear el peering entre dos VPC porque los rangos se solapan.
d) Las transferencias grandes por VPN se cortan, pero las pequeñas funcionan.
e) La replicación entre regiones tiene un ancho de banda menor del esperado.

## 3. Latencia y costes

Explica por qué la aplicación y la base de datos deben estar cerca, por qué la replicación síncrona solo es razonable entre zonas y la asíncrona entre regiones, y qué costes de red tienen el tráfico entre zonas, entre regiones y por NAT. Estima cualitativamente qué componente de coste dominaría en una plataforma con réplicas en otra región y backups enviados por NAT.

## 4. Híbrido, cifrado y código

a) Diseña la conectividad híbrida con el CPD propio y el DNS privado coherente en todas las redes (hub, spokes, on-premise).
b) Explica por qué hay que cifrar en tránsito también sobre enlaces dedicados.
c) Explica qué consideraciones de red tienen las bases de datos en Kubernetes en la nube.
d) Explica por qué definirías la red como código y cómo coordinarías con el equipo de redes.

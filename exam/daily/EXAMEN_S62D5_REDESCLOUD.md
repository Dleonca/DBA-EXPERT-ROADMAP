# Examen diario — Semana 62, Día 5: Redes cloud

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 62, Día 5: *Redes cloud*), `FUNDAMENTALS/S62D5_REDES_CLOUD.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database en AWS, Azure y OCI.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Redes virtuales, subredes y rutas.
  - Cortafuegos con estado y sin estado.
  - Endpoints privados y DNS.
  - Latencia y ancho de banda.
  - Conexión con redes propias y otras nubes.
  - Costes de tráfico y diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Comparación cloud → Semana 62, Día 6 (no se evalúa); red como código → Semana 63.
  - Migraciones → Semana 64; certificados → Semana 65; varias regiones y latencia en profundidad → Semana 68.
  - TCP, DNS y cortafuegos básicos, IAM (Semana 62, Día 4), réplicas y NetworkPolicies (Semana 58) se dan por conocidos.

---

## Sección teórica

1. ¿Qué diferencia una subred pública de una aislada para datos?

2. ¿Qué diferencia hay entre un cortafuegos con estado y uno sin estado?

3. ¿Por qué se permite un grupo de seguridad y no un rango de IP?

4. ¿Por qué la replicación síncrona es viable entre zonas y no suele serlo entre continentes?

5. ¿Qué ventajas tiene un endpoint privado para S3?

6. ¿Por qué falla a menudo el DNS al pasar a endpoints privados?

7. ¿Por qué no deben solaparse los rangos de red?

8. ¿Un enlace dedicado cifra los datos? Explica.

9. ¿Qué tráfico suele aumentar la factura sin que se note?

---

## Sección práctica

**Ejercicio 1. Traducir y ubicar.** Indica el equivalente en Azure y OCI, o la subred adecuada:

a) VPC
b) Direct Connect
c) Grupo de seguridad
d) Subred para el balanceador web
e) Subred para PostgreSQL
f) Subred para la aplicación que descarga actualizaciones

**Ejercicio 2. Diseñar la red del ERP.** Usa `10.40.0.0/16`. Hay web, aplicación, PostgreSQL y herramientas de DBA.

a) Dibuja las subredes en tres zonas.
b) Escribe la tabla de reglas: origen, destino y puerto.
c) ¿Cómo entra el DBA sin abrir puertos a internet?
d) La oficina usa `10.40.0.0/20`. ¿Qué problema aparece al conectar ambas redes?
e) Corrige esta regla: «PostgreSQL, puerto 5432, desde `0.0.0.0/0`, porque tiene contraseña fuerte».

**Ejercicio 3. Calcular.**

a) Una pantalla ejecuta 200 consultas seguidas. Calcula el tiempo de red con ida y vuelta de 0,5 ms, 1 ms y 30 ms.
b) ¿Qué dos soluciones propones para el último caso?
c) El primario genera picos de 40 MB/s de WAL. ¿Basta una VPN de 250 Mb/s? Justifica.
d) Se envían 500 GB diarios de copias por NAT, a 0,045 por GB. Calcula el coste de proceso en 30 días.
e) ¿Cómo lo reduces?

**Ejercicio 4. Diagnosticar.** Indica la causa probable y la primera prueba:

a) La conexión agota el tiempo de espera
b) `connection refused`
c) `no pg_hba.conf entry`
d) El nombre resuelve a una IP pública desde la oficina, pero a una privada desde la nube
e) Las consultas pequeñas funcionan por la VPN y las grandes se quedan colgadas
f) Con una lista de control sin estado, llega la petición y no vuelve la respuesta

**Ejercicio 5. Conectar entornos.** Oracle está en el centro propio, la aplicación pasa a AWS y habrá réplica en otra región.

a) Compara VPN y enlace dedicado para tres meses de migración.
b) Diseña una conexión redundante.
c) ¿Qué efecto tendrá mover primero la aplicación y dejar la base en el centro propio?
d) ¿Qué puertos y sentidos revisas para Oracle y para PostgreSQL?
e) El cliente usa `sslmode=require` a través de un túnel hacia `127.0.0.1`. ¿Qué protege y qué no comprueba?
f) Define cuatro medidas de seguridad en capas y cuatro datos que vigilarías.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Ruta hacia internet; solo tráfico interno y privado. |
| T2 | Recuerda la conexión; exige permitir también la vuelta. |
| T3 | Sigue a los recursos aunque cambie su IP. |
| T4 | Cada confirmación espera la ida y vuelta. |
| T5 | No pasa por internet ni NAT: menos riesgo y coste. |
| T6 | Cada red debe resolver el nombre hacia la IP privada. |
| T7 | No se sabría a qué red enviar el tráfico. |
| T8 | No por defecto: añadir TLS, IPsec o MACsec. |
| T9 | Entre zonas o regiones, NAT y salida a internet. |
| P1 | a) VNet y VCN. b) ExpressRoute y FastConnect. c) NSG en ambos. d) Pública. e) Aislada. f) Privada con NAT. |
| P2 | a) Pública, aplicación y datos por zona, más herramientas. b) Web a aplicación, aplicación y DBA a 5432; el resto cerrado. c) Session Manager o bastión gestionado. d) Rangos solapados: cambiar la red o usar traducción temporal. e) Permitir solo grupos necesarios en red privada. |
| P3 | a) 100 ms, 200 ms y 6 segundos. b) Acercar aplicación y base; agrupar consultas. c) No: necesita 320 Mb/s, más margen. d) 675. e) Endpoint privado de S3, compresión y copias incrementales. |
| P4 | a) Reglas o rutas: analizador y prueba de puerto. b) Nadie escucha: servicio y puerto. c) Llegó a PostgreSQL, que rechaza el origen: `pg_hba.conf`. d) DNS privado sin reenvío en la oficina. e) MTU: bajar tamaño y probar. f) Falta permitir puertos efímeros de vuelta. |
| P5 | a) Rápida y variable; estable, cara y con más plazo. b) Dos enlaces y VPN de respaldo, con prueba. c) Más latencia por consulta y dependencia del enlace. d) 1521 o 1522 y 5432, desde orígenes concretos; ruta de vuelta. e) Cifra, pero no verifica la identidad del servidor. f) Red, identidad, TLS y permisos; latencia, tráfico, rechazos y estado del enlace. |

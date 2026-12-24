# Examen diario — Semana 57, Día 4: Redes

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 57, Día 4: *Redes*), `FUNDAMENTALS/S57D4_REDES.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database.
- **Temas incluidos (nivel de diseño y diagnóstico):**
  - Redes *bridge*, *host*, internas y sin red.
  - Resolución de nombres.
  - Publicación de puertos.
  - Relación con el cortafuegos.
  - `pg_hba.conf` y *listener* en contenedores.
  - Segmentación y diagnóstico.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Compose → Semana 57, Día 5; Services de Kubernetes → Semana 58, Día 3.
  - Redes en la nube → Semana 62; certificados en detalle → Semana 65.
  - Docker, imágenes y volúmenes (Semana 57, Días 1 a 3), HAProxy, PgBouncer y Patroni se dan por conocidos.

---

## Sección teórica

1. ¿Qué ventaja tiene una red creada por el usuario frente a la red `bridge` por defecto?

2. ¿Qué diferencia hay entre `EXPOSE` y `-p`?

3. Compara `-p 5432:5432` con `-p 127.0.0.1:5432:5432`.

4. ¿Por qué no se deben guardar las direcciones IP de los contenedores?

5. ¿Qué efecto tiene `--internal`?

6. ¿Por qué el cortafuegos del servidor puede no bloquear un puerto publicado?

7. ¿Qué se gana y qué se pierde con el modo `host`?

8. ¿Por qué un alias compartido por varios nodos no sirve como alta disponibilidad?

9. ¿Qué hace `POSTGRES_HOST_AUTH_METHOD=trust` y por qué es peligroso?

---

## Sección práctica

**Ejercicio 1. Predecir la conexión.** `pg1` y `app1` están en la red `backend`, creada por el usuario. `web1` está en `frontend`. `pg1` no publica puertos.

a) `app1` conecta con `pg1:5432`.
b) `web1` conecta con `pg1:5432`.
c) Otro equipo conecta con el puerto 5432 del servidor.
d) `app1` usa `localhost:5432`.
e) Se recrea `pg1` y cambia su IP. `app1` usa el nombre.
f) Haz que `web1` alcance `pg1` sin publicar puertos. Escribe el comando y valora el riesgo.

**Ejercicio 2. Diseñar la red.** El laboratorio tiene tres nodos Patroni, tres etcd, HAProxy, PgBouncer y un equipo de administración.

a) Define tres redes y qué contenedores van en cada una.
b) ¿Qué contenedores publican puertos y en qué interfaz?
c) Escribe la creación de la red de datos, interna y con subred fija.
d) Escribe la conexión de PgBouncer a dos redes.
e) La subred elegida coincide con la VPN de la empresa. ¿Qué ocurre y qué haces?

**Ejercicio 3. Revisar una exposición.** Se ejecuta `docker run -p 5432:5432 ...` en un servidor con `ufw`, que bloquea el puerto 5432. Un análisis externo lo encuentra abierto.

a) Explica la causa.
b) Escribe la corrección más sencilla.
c) Solo la red 10.50.0.0/24 debe entrar. ¿Dónde pones la regla y por qué ahí?
d) ¿Desde dónde verificas y por qué?
e) El puerto estuvo abierto diez días con `trust`. ¿Qué haces después de cerrarlo?

**Ejercicio 4. Escribir el acceso.** La red de datos es 172.30.10.0/24 y la de clientes es 172.30.20.0/24.

a) Escribe las reglas de `pg_hba.conf` para replicación, la aplicación `erp` y el rechazo del resto, con TLS.
b) ¿Por qué importa el orden?
c) PgBouncer está en ambas redes. ¿Con qué dirección puede llegar a PostgreSQL y qué regla le corresponde?
d) La auditoría muestra siempre la IP de la puerta de enlace. Da una causa y una alternativa.
e) ¿Qué debe valer `listen_addresses` en el contenedor y qué limita el acceso?

**Ejercicio 5. Diagnosticar.** Indica causa probable y comprobación:

a) `could not translate host name "pg1"`
b) `connection refused` desde otro contenedor
c) `no pg_hba.conf entry for host`
d) Funciona en el servidor, pero no desde otro equipo
e) Oracle acepta el primer contacto, pero la conexión falla después con una dirección interna
f) Escribe un comando que compruebe PostgreSQL desde dentro de la misma red

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Nombres DNS, aislamiento y conexión en caliente. |
| T2 | Documenta; publica de verdad. |
| T3 | Todas las interfaces; solo el propio servidor. |
| T4 | Cambian al recrear el contenedor. |
| T5 | Sin salida externa ni publicación útil hacia fuera. |
| T6 | Docker trata ese tráfico en NAT y reenvío, no en INPUT. |
| T7 | Rendimiento e IP real; se pierde aislamiento y hay conflictos. |
| T8 | No sabe qué nodo es primario ni si está sano. |
| T9 | Admite conexiones sin contraseña. |
| P1 | a) Sí. b) No. c) No. d) No: es el propio `app1`. e) Sí, al reconectar. f) `docker network connect backend web1`; amplía el acceso a todo `backend`, mejor una red o un intermediario. |
| P2 | a) Entrada, datos y administración; los intermediarios en dos redes. b) HAProxy y PgBouncer, en `127.0.0.1` o la interfaz necesaria. c) `docker network create --internal --subnet ...`. d) `docker network connect`. e) Rutas en conflicto: elegir otra y recrear. |
| P3 | a) El tráfico pasa por las cadenas de Docker. b) Publicar en `127.0.0.1` o no publicar. c) `DOCKER-USER`: se evalúa antes y Docker la respeta. d) Desde otro equipo: el local no sigue el mismo camino. e) Tratarlo como incidente: revisar accesos y cambios, renovar claves y avisar. |
| P4 | a) Reglas `hostssl` por base, usuario y subred, y `reject` final. b) Se aplica la primera coincidencia. c) Normalmente con su IP en la red de datos; hace falta una regla para ella. d) NAT o proxy de Docker; modo `host`, otra red o registro en el intermediario. e) `*`; red, publicación y `pg_hba.conf`. |
| P5 | a) Red por defecto o distinta; `docker network inspect` o `getent`. b) Servicio parado, puerto o `listen_addresses`; `ss` y logs. c) Falta la regla de esa subred, usuario, base o TLS. d) Publicado en `127.0.0.1` o filtrado. e) El *listener* anuncia una dirección interna; revisar el registro. f) `docker run --rm --network backend postgres:17.2 pg_isready -h pg1`. |

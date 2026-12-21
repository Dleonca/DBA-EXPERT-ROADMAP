# Examen diario — Semana 10, Día 2: DNS

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 10, Día 2: *DNS*), `FUNDAMENTALS/S10D2_DNS.md`.
- **Motores involucrados:** DNS y resolución de nombres en Linux, con su uso en PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y operativo para el DBA):**
  - Jerarquía, FQDN, zonas, DNS interno y externo (*split-horizon*).
  - Tipos de servidores (autoritativo, recursivo, *stub*, caché local) y de registros (A, AAAA, CNAME, PTR, SRV…); *round-robin*.
  - Resolución directa e inversa; TTL, caché y caché negativa; nombre del equipo y su coherencia.
  - NSS (`nsswitch.conf`), `/etc/hosts`, `/etc/resolv.conf` (`search`, `ndots`, `timeout`, `attempts`, `rotate`), `systemd-resolved`, `gai.conf`.
  - Herramientas (`getent` frente a `dig`).
  - DNS en Oracle (nombres de RAC, SCAN con tres direcciones, GNS, métodos de nombres de Oracle Net).
  - DNS en PostgreSQL (varias direcciones y equipos en libpq, `target_session_attrs`, `load_balance_hosts`, nombres en `pg_hba.conf`, `log_hostname`).
  - Alta disponibilidad y nube (cambio de DNS frente a VIP, proxy y lista de equipos).
  - Resolución paso a paso; coste de la resolución inversa; cachés en los clientes (JVM, pools); IPv6 frente a IPv4; fallos de DNS.
  - `/etc/hosts` en producción; nombres de servicio estables; DNS y TLS; seguridad (suplantación, DNSSEC); Kerberos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Puertos, sockets y listener → Semana 10, Día 3; SSH y firewall → Semana 10, Día 4; TLS en detalle → Semana 10, Día 5; diagnóstico de conexiones → Semana 10, Día 6.
  - `pg_hba.conf` y autenticación → Semana 16.
  - Instalación de Oracle y parámetros de instancia → Semanas 18 y 19.
  - Replicación, Patroni y PgBouncer → Semanas 44, 46 y 50; Data Guard → Semanas 47 y 48; RAC y SCAN en profundidad → Semana 49.
  - Kerberos y seguridad avanzada → Semanas 65 y 72.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica qué es un FQDN, una zona y el DNS *split-horizon*. ¿Por qué el DNS interno y el externo pueden resolver el mismo nombre de forma distinta?

2. Diferencia el servidor autoritativo, el resolvedor recursivo y el resolvedor del cliente. ¿Para qué sirven los registros A, AAAA, CNAME, PTR y SRV en el contexto de las bases de datos?

3. Explica el TTL y el compromiso entre TTL largo y corto. ¿Qué es la caché negativa y qué problema puede causar al crear un nombre nuevo?

4. ¿Por qué el nombre del servidor debe resolverse a su dirección real y no a `127.0.0.1`? ¿Por qué no debe cambiarse después de instalar Oracle?

5. Explica el orden de resolución definido en `/etc/nsswitch.conf` y el papel de `/etc/hosts`. ¿Por qué `dig` y una aplicación pueden obtener direcciones distintas para el mismo nombre?

6. Explica las directivas `search`, `ndots`, `timeout`, `attempts` y `rotate` de `resolv.conf`. ¿Qué retraso produce un primer servidor DNS caído con los valores por defecto?

7. Explica el SCAN de Oracle RAC: cuántas direcciones tiene, cómo se resuelve y por qué no se recomienda en `/etc/hosts`.

8. Explica cómo usa libpq los nombres que resuelven a varias direcciones, las listas de equipos y `target_session_attrs`. ¿Por qué `log_hostname` y los nombres en `pg_hba.conf` pueden ralentizar las conexiones?

9. ¿Por qué una conmutación por DNS con TTL de 30 segundos no garantiza que todas las aplicaciones apunten al nuevo primario en 30 segundos? Menciona la JVM y los pools de conexiones.

---

## Sección práctica

**Ejercicio 1. Diagnóstico de resolución.** Indica la causa probable y la acción:

a) `dig db-ventas` devuelve la dirección nueva tras una migración, pero la aplicación sigue conectándose al servidor antiguo.
b) Cada conexión por nombre tarda unos 5 segundos más de lo normal desde que cayó un servidor DNS.
c) Las conexiones a PostgreSQL tardan varios segundos en establecerse y `log_hostname = on`.
d) Un nombre recién creado en el DNS sigue "sin existir" para algunos clientes durante un rato.
e) Un cliente tarda mucho en conectarse a un servidor con registros A y AAAA, pero la base solo escucha en IPv4 y el cortafuegos descarta IPv6.
f) La instalación de Oracle falla en las comprobaciones de nombre del equipo.
g) Las nuevas conexiones fallan con `could not translate host name` u `ORA-12545`, pero las ya abiertas funcionan.

**Ejercicio 2. Diseño de nombres para un entorno.** Diseña los nombres para:

a) Una base PostgreSQL de ventas con primario y dos réplicas de lectura, de modo que migrar de servidor no requiera cambiar las aplicaciones.
b) Un clúster Oracle RAC de dos nodos: nombres públicos, VIP, interconexión y SCAN, indicando dónde se resuelve cada uno.
c) ¿Qué entradas de `/etc/hosts` son aceptables en esos servidores y por qué hay que documentarlas?
d) ¿Qué nombres debe incluir el certificado TLS del servidor si las aplicaciones se conectan por el alias?

**Ejercicio 3. Alta disponibilidad y DNS.** Compara las técnicas para dirigir a los clientes al nuevo primario tras una conmutación:

a) Cambio de DNS, IP virtual, proxy o balanceador, y lista de equipos en el cliente: velocidad y limitaciones.
b) ¿Qué riesgo grave existe si un cliente sigue resolviendo la dirección del antiguo primario y este sigue aceptando escrituras?
c) Describe una cadena de conexión de libpq que se conecte siempre al primario entre dos equipos.
d) En Oracle Data Guard, ¿qué técnica se usa habitualmente en lugar de cambiar el DNS?
e) ¿Qué debe hacer el pool de conexiones tras la conmutación?

**Ejercicio 4. Configuración del resolvedor.** Un servidor tiene `search empresa.local dc.empresa.local`, dos `nameserver` y las opciones por defecto.

a) Describe paso a paso la resolución de `db-ventas` cuando no existe en `empresa.local` y el primer servidor está caído.
b) ¿Qué ajustes de `options` reducirían el retraso?
c) ¿Qué herramienta usarías para comprobar la dirección que obtendrá realmente la aplicación?
d) Comprueba la resolución inversa de `10.0.4.21`. ¿En qué zona se busca?

**Ejercicio 5. Seguridad y Kerberos.** Analiza:

a) ¿Qué es el envenenamiento de caché DNS y por qué es peligroso para una base de datos?
b) ¿Por qué TLS con verificación de nombre protege contra la suplantación de DNS? ¿Qué ocurre si el cliente se conecta por IP con `sslmode=verify-full`?
c) ¿Por qué los servidores de base de datos no deben usar resolvedores públicos arbitrarios?
d) ¿Qué dos desajustes son las causas más frecuentes de fallos de autenticación Kerberos y por qué el FQDN importa?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | FQDN = nombre completo hasta la raíz; zona = nombres de una autoridad; split-horizon = respuestas distintas desde dentro y desde fuera. |
| T2 | El autoritativo responde por su zona; el recursivo resuelve y cachea; el stub del cliente consulta al recursivo. A/AAAA: nombre del servidor. CNAME: alias de servicio o endpoints en la nube. PTR: inversa. SRV: Kerberos o LDAP. |
| T3 | Tiempo de caché: largo = menos consultas pero propagación lenta; corto = conmutación rápida pero más dependencia del DNS. NXDOMAIN también se cachea. |
| T4 | Se publicarían direcciones inaccesibles (listener) y fallaría la instalación. Oracle guarda el nombre en `listener.ora`, Grid, inventario y diagnóstico. |
| T5 | `hosts: files dns`: `/etc/hosts` tiene prioridad. `dig` no lee `/etc/hosts`; `getent` resuelve como la aplicación. |
| T6 | `search` añade dominios; `ndots` decide cuándo un nombre es completo; `timeout` por defecto 5 s; `attempts` 2 rondas; `rotate` reparte. Al menos 5 s por resolución, multiplicado por los dominios de búsqueda. |
| T7 | Un nombre por clúster con tres A en round-robin (o GNS); en `/etc/hosts` se pierde el reparto y la redundancia. |
| T8 | Prueba cada dirección y cada equipo de la lista; `target_session_attrs` elige primario o réplica. Hacen resolución inversa por conexión, lenta si falta el PTR. |
| T9 | Hay cachés que ignoran el TTL (JVM según `networkaddress.cache.ttl`) y las conexiones ya abiertas del pool siguen en el servidor antiguo. |
| P1 | a) Entrada en `/etc/hosts` o caché del cliente: `getent`. b) Timeout del primer nameserver: `timeout`/`rotate` o arreglar el DNS. c) Resolución inversa: desactivar `log_hostname` y revisar PTR. d) Caché negativa. e) Preferencia por IPv6 con descarte silencioso: coherencia DNS/cortafuegos/escucha. f) Nombre que resuelve a 127.0.0.1 o incoherente. g) DNS caído. |
| P2 | a) Alias `db-ventas` (primario) y `db-ventas-ro` (réplicas) sobre nombres físicos. b) Públicos y VIP en DNS (y hosts); interconexión en hosts; SCAN en DNS con 3 A. c) El propio nombre e interconexión, documentados para no anular cambios del DNS. d) El alias en los SAN, además del nombre físico. |
| P3 | a) DNS: TTL y cachés, conexiones abiertas. VIP: inmediata, misma subred. Proxy: inmediato, componente redundante adicional. Lista: inmediata, configurada en cada cliente. b) Escrituras en el antiguo primario (*split-brain* de datos). c) `host=a,b target_session_attrs=read-write`. d) Listas de direcciones y servicios por rol. e) Renovar las conexiones (validación, tiempo máximo de vida). |
| P4 | a) `/etc/hosts`, luego `db-ventas.empresa.local` en ns1 (timeout 5 s), ns2, NXDOMAIN, `db-ventas.dc.empresa.local`… b) `timeout:2`, `attempts:2`, `rotate`. c) `getent hosts`. d) `21.4.0.10.in-addr.arpa` (`dig -x`). |
| P5 | a) El resolvedor devuelve una dirección falsa: las credenciales o datos van al atacante. b) El certificado no coincidiría con el servidor falso; por IP falla salvo que la IP figure en el certificado. c) Usar resolvedores controlados. d) Desajuste de nombres (FQDN, directa e inversa) y de hora (NTP); el principal incluye el FQDN. |

# Examen diario — Semana 10, Día 1: TCP/IP

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 10, Día 1: *TCP/IP*), `FUNDAMENTALS/S10D1_TCP_IP.md`.
- **Motores involucrados:** red TCP/IP, con su efecto sobre PostgreSQL y Oracle Database.
- **Temas incluidos (nivel conceptual y operativo para el DBA):**
  - Modelos OSI y TCP/IP y encapsulamiento; direcciones IPv4, CIDR y rangos especiales; IPv6 y doble pila.
  - Enrutamiento, puerta de enlace, ARP y tabla de rutas con varias interfaces.
  - Mecanismos de TCP; *three-way handshake*; respuestas `RST`, sin respuesta e ICMP; cierre y `TIME_WAIT`.
  - UDP y sus usos (DNS, NTP, interconexión RAC).
  - Conexiones medio abiertas y *keepalive*; MTU, tramas jumbo y cuelgues por MTU.
  - Pila de red en Linux y herramientas (`ip`, `ss`, `nstat`, `ethtool`); elementos intermedios (cortafuegos con estado, NAT, balanceadores, proxies).
  - Parámetros de red de PostgreSQL y de Oracle Net (`SQLNET.EXPIRE_TIME`, `SDU`, `ENABLE=BROKEN`…); redes de RAC y Data Guard.
  - Latencia y viajes de ida y vuelta; recuperación por lotes (*fetch size*); producto ancho de banda × retardo.
  - Replicación síncrona y latencia; pérdidas y retransmisiones; parámetros de red del kernel.
  - Tiempos de inactividad de cortafuegos; NAT e identidad del cliente; socket Unix frente a TCP; responsabilidades.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - DNS → Semana 10, Día 2; puertos, sockets y listener → Semana 10, Día 3; SSH y firewall → Semana 10, Día 4; TLS → Semana 10, Día 5.
  - Diagnóstico de conexiones como laboratorio → Semana 10, Día 6.
  - Transacciones y aislamiento → Semana 11.
  - Parámetros de conexiones de PostgreSQL → Semana 15, Día 3; `pg_hba.conf` → Semana 16.
  - Profiles (`IDLE_TIME`) → Semana 21; sesiones y conexiones como monitoreo → Semana 22.
  - Replicación síncrona en detalle → Semana 44; Data Guard → Semanas 47 y 48; RAC → Semana 49; PgBouncer y HAProxy → Semanas 46 y 50.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica los modelos OSI y TCP/IP y el encapsulamiento. ¿Cómo ayuda el modelo de capas a localizar un problema de conexión?

2. Interpreta `10.0.4.0/24`, `/32` y `0.0.0.0/0`. ¿Qué son las direcciones privadas, el bucle local y `0.0.0.0` en un servidor? ¿Por qué `0.0.0.0/0` es peligroso en reglas de acceso?

3. ¿Qué problemas típicos causa IPv6 en un servidor de doble pila respecto a `localhost` y a las reglas de acceso?

4. Enumera los mecanismos con los que TCP ofrece un canal fiable sobre IP. Describe el *three-way handshake* y su coste en tiempo.

5. Distingue las respuestas `RST`, sin respuesta e ICMP *unreachable* a un intento de conexión. ¿Qué error ve el cliente en cada caso y qué indica cada uno?

6. Explica las conexiones medio abiertas y sus efectos en el servidor y en el cliente. ¿Por qué el *keepalive* con los valores por defecto del kernel no las resuelve frente a los cortafuegos?

7. ¿Qué es la MTU? ¿Qué síntoma produce un problema de MTU y dónde se usan las tramas jumbo?

8. Explica la fórmula del tiempo total de una operación vista por la aplicación. ¿Por qué la ubicación de la aplicación respecto a la base es una decisión de arquitectura de primer orden?

9. Explica el producto ancho de banda × retardo y su efecto sobre Data Guard, la replicación y las copias remotas. ¿Por qué la replicación síncrona se usa entre ubicaciones cercanas?

---

## Sección práctica

**Ejercicio 1. Calcular el impacto de la latencia.** Una pantalla ejecuta 500 consultas de 0,2 ms cada una en el servidor.

a) Calcula el tiempo con la aplicación en la misma subred (RTT 0,3 ms) y en otra región (RTT 30 ms).
b) Un informe recupera 100.000 filas con 10 filas por viaje a 30 ms de RTT. Calcula el tiempo de latencia y compáralo con 1.000 filas por viaje.
c) ¿Cómo se comporta libpq por defecto con resultados grandes y qué alternativas existen?
d) Con replicación síncrona a 30 ms, ¿cuántas transacciones por segundo puede confirmar como máximo una sesión secuencial?
e) Propón tres optimizaciones para reducir el número de viajes.

**Ejercicio 2. Diagnosticar conexiones.** Indica la causa probable y la acción:

a) `psql -h db01 -p 5432` devuelve *Connection refused* inmediatamente.
b) El mismo comando tarda dos minutos y devuelve *Connection timed out*.
c) La aplicación devuelve *No route to host*.
d) `psql` sin `-h` funciona, pero `psql -h localhost` falla con un error de `pg_hba.conf`.
e) Las consultas pequeñas funcionan a través de una VPN, pero las que devuelven muchas filas se cuelgan.
f) Tras un cambio de rutas, el tráfico de copias de seguridad sale por la red de clientes.

**Ejercicio 3. Conexiones inactivas.** Por la mañana, la aplicación sufre cuelgues de varios minutos en las primeras consultas; en el servidor, las sesiones de la noche siguen "conectadas".

a) Explica la secuencia que produce el problema.
b) Propón las soluciones combinadas del material para PostgreSQL, Oracle y el pool.
c) Explica qué aportan `tcp_user_timeout` y `client_connection_check_interval` en PostgreSQL.
d) ¿Qué riesgo tienen las sesiones "fantasma" que mantienen transacciones abiertas?

**Ejercicio 4. Parámetros de red.** Indica qué parámetro o configuración ajustarías:

a) Detectar clientes muertos en Oracle.
b) Activar el *keepalive* en una conexión de cliente de Oracle.
c) Mejorar transferencias grandes de Oracle Net (Data Guard, exportaciones).
d) Ampliar los búferes de socket para replicación entre centros de datos.
e) Un servidor que inicia muchas conexiones salientes agota los puertos efímeros.
f) Acotar el tiempo que una conexión con datos sin confirmar tarda en abandonarse.

**Ejercicio 5. Arquitectura y NAT.** Analiza:

a) Describe las redes de un clúster Oracle RAC y los requisitos de la interconexión privada.
b) Un cliente se conecta a través de NAT. ¿Qué dirección ve `pg_stat_activity.client_addr` y cómo afecta a `pg_hba.conf` y a la auditoría?
c) ¿Qué ventaja tiene el socket Unix frente a TCP en el propio servidor?
d) ¿Cómo observarías las retransmisiones y qué indicaría su aumento coincidiendo con quejas de lentitud?
e) Reparte entre redes y DBA: cortafuegos, parámetros de la base y diagnóstico de conexiones.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Aplicación, transporte, internet, acceso; cada capa añade su cabecera. Se diagnostica por capas: enlace, ruta, puerto o cortafuegos, autenticación o protocolo. |
| T2 | /24 = 256 direcciones (254 utilizables); /32 = un equipo; /0 = todas. Privadas RFC 1918; 127/8 bucle local; 0.0.0.0 = todas las interfaces locales. /0 abre a cualquiera. |
| T3 | `localhost` resuelve `::1` y la regla solo cubre 127.0.0.1, o el servicio solo escucha en IPv4 o IPv6. |
| T4 | Secuencias, ACK, retransmisión con backoff, checksum, ventana, control de congestión. SYN, SYN+ACK, ACK: un RTT antes de enviar datos. |
| T5 | RST: refused (nadie escucha o rechazo activo). Sin respuesta: timed out (descartado, equipo caído). ICMP: no route o unreachable. |
| T6 | Corte silencioso de una conexión inactiva: sesión fantasma con transacciones y bloqueos en el servidor; cuelgue del cliente hasta ~15 min. Por defecto 2 h + 75 s × 9; los cortafuegos expiran antes. |
| T7 | Tamaño máximo de paquete (1.500). Las consultas pequeñas funcionan y las grandes se cuelgan (si se bloquea ICMP). Jumbo en almacenamiento, copias e interconexión RAC, con MTU coherente en todo el camino. |
| T8 | viajes × RTT + transferencia + servidor. La latencia domina con muchos viajes (nube, N+1). |
| T9 | Caudal ≈ ventana/RTT: con poca ventana el redo o WAL se retrasa. En síncrono cada COMMIT paga un RTT. |
| P1 | a) ~250 ms frente a ~15 s. b) 10.000 viajes ≈ 5 min frente a 100 viajes ≈ 3 s. c) Envía el resultado completo y lo guarda en el cliente; usar cursores, modo fila a fila o `setFetchSize` con autocommit desactivado. d) ~33 tps. e) Consultas por conjuntos, procedimientos, lotes, más filas por viaje. |
| P2 | a) Nadie escucha (`listen_addresses`, puerto) o rechazo activo. b) Cortafuegos que descarta o equipo caído. c) Rutas. d) `local` frente a `host`, o `::1` sin regla. e) MTU/PMTU con ICMP bloqueado. f) Tabla de rutas (`ip route get`). |
| P3 | a) Pool inactivo, el cortafuegos expira el estado, descarta paquetes, cuelgue y sesiones fantasma. b) Keepalive menor que el timeout del cortafuegos (`tcp_keepalives_idle`, `SQLNET.EXPIRE_TIME`), validación y tiempo máximo de vida en el pool, ajustar el cortafuegos, `idle_session_timeout`/`IDLE_TIME`. c) Cerrar ante datos sin confirmar; cancelar consultas cuyo cliente desapareció. d) Retienen bloqueos y recursos e impiden el vacuum. |
| P4 | a) `SQLNET.EXPIRE_TIME`. b) `(ENABLE=BROKEN)`. c) `SDU`, `RECV/SEND_BUF_SIZE`. d) `rmem_max`/`wmem_max`, `tcp_rmem`/`tcp_wmem`. e) `ip_local_port_range` (y pools). f) `tcp_user_timeout` (`tcp_retries2`). |
| P5 | a) Pública (VIP, SCAN), interconexión privada (Cache Fusion por UDP, dedicada, baja latencia, redundante con HAIP, jumbo), almacenamiento. b) La del NAT: reglas por la dirección traducida y auditoría poco precisa. c) Evita la pila TCP, menor latencia, autenticación peer. d) `nstat`, `ss -ti`, `sar -n ETCP`: problema de red (cables, congestión, MTU, NIC). e) Redes: cortafuegos; DBA: define requisitos y es responsable de los parámetros de la base; diagnóstico conjunto. |

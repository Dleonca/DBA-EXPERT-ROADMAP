# Examen diario — Semana 10, Día 3: Puertos y sockets

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 10, Día 3: *Puertos y sockets*), `FUNDAMENTALS/S10D3_PUERTOS_SOCKETS.md`.
- **Motores involucrados:** red y sockets en Linux, con PostgreSQL y el listener de Oracle Database.
- **Temas incluidos (nivel operativo para el DBA):**
  - Puertos y rangos (bien conocidos, registrados, efímeros); la cuádrupla de una conexión.
  - API de sockets (socket, bind, listen, accept, connect); socket de escucha frente a conectado; sockets como descriptores (`nofile`).
  - Dirección de escucha (bucle local, concreta, comodín); estados TCP (`LISTEN`, `SYN-SENT`, `SYN-RECV`, `ESTABLISHED`, `CLOSE-WAIT`, `TIME-WAIT`).
  - Sockets de dominio Unix; colas de SYN y de aceptación (`somaxconn`, desbordamientos).
  - Puertos y sockets de PostgreSQL (puerto, `listen_addresses`, `unix_socket_directories`, replicación por el mismo puerto) y del ecosistema.
  - El listener de Oracle (traspaso del socket, sesiones que sobreviven al listener), registro dinámico (LREG, `LOCAL_LISTENER`) frente a estático; estados READY, UNKNOWN y BLOCKED.
  - Puertos del ecosistema Oracle (SCAN, ONS, EM Express).
  - Herramientas (`ss`, `lsof`, `nstat`); de `listen` a una sesión en cada motor; redirección SCAN–VIP.
  - Agotamiento de puertos efímeros; `CLOSE_WAIT`; dirección de origen con varias interfaces.
  - Comprobación de conectividad (`nc`, `pg_isready`, `tnsping`); errores de conexión por capa; puertos no estándar (SELinux, `LOCAL_LISTENER`); varias instancias; seguridad de puertos (`TCP.INVITED_NODES`).
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - SSH y firewall → Semana 10, Día 4; TLS → Semana 10, Día 5; diagnóstico como laboratorio → Semana 10, Día 6.
  - Parámetros de conexiones de PostgreSQL → Semana 15, Día 3; `pg_hba.conf` → Semana 16.
  - Instalación de Oracle y listener en la práctica → Semanas 18 y 19.
  - Sesiones y conexiones como monitoreo → Semana 22.
  - Replicación → Semana 44; Patroni, etcd y HAProxy → Semana 46; RAC y SCAN en profundidad → Semana 49; PgBouncer → Semana 50.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Explica los rangos de puertos y por qué las bases de datos usan puertos no privilegiados. ¿Qué es la cuádrupla de una conexión y cómo permite que un mismo puerto atienda miles de conexiones?

2. Describe la secuencia de llamadas de la API de sockets en el servidor y en el cliente. ¿Qué diferencia hay entre el socket de escucha y los sockets conectados?

3. ¿Por qué un socket cuenta como descriptor de archivo? ¿Qué implica para procesos como PgBouncer o el listener?

4. Explica las direcciones de escucha `127.0.0.1`, una dirección concreta y `0.0.0.0`. ¿Por qué `listen_addresses = 'localhost'` es la causa más habitual de "no puedo conectarme desde otro equipo"?

5. Explica qué indican acumulaciones de sockets en `CLOSE-WAIT`, `TIME-WAIT` y `SYN-SENT`, y en qué lado aparecen.

6. Explica las colas de SYN y de aceptación. ¿Qué ocurre si se llena la cola de aceptación y cuándo suele pasar?

7. Explica cómo funciona el listener de Oracle en modo dedicado. ¿Por qué las sesiones existentes siguen funcionando si se detiene el listener?

8. Compara el registro dinámico y el estático de servicios en el listener. ¿Por qué la instancia no se registra si el listener usa un puerto distinto de 1521 y no se configura `LOCAL_LISTENER`? ¿Qué significan los estados READY, UNKNOWN y BLOCKED?

9. Explica el agotamiento de puertos efímeros, el cálculo aproximado del máximo sostenido y sus mitigaciones.

---

## Sección práctica

**Ejercicio 1. Interpretar errores de conexión.** Indica la capa y la causa de cada error:

a) `could not translate host name "db01"`.
b) `ORA-12541: TNS:no listener`.
c) `ORA-12514: TNS:listener does not currently know of service requested in connect descriptor`.
d) `ORA-12528: listener: all appropriate instances are blocking new connections`.
e) `FATAL: sorry, too many clients already`.
f) `FATAL: no pg_hba.conf entry for host ...`.
g) `Cannot assign requested address` en un servidor de aplicaciones.
h) `Too many open files` en PgBouncer.
i) `ORA-12170` tras esperar mucho tiempo.

**Ejercicio 2. Verificar conectividad paso a paso.** Un desarrollador no puede conectarse a PostgreSQL en `db01:5432` desde otro equipo.

a) Describe el orden lógico de comprobación del material.
b) ¿Qué comando de `ss` usarías en el servidor para ver en qué direcciones escucha y qué proceso lo hace?
c) ¿Qué indicaría ver solo `127.0.0.1:5432` en `LISTEN`?
d) ¿Qué comprueba `pg_isready`? ¿Y qué comprueba (y qué no) `tnsping` en Oracle?
e) Un cliente local sin `-h` no encuentra el socket Unix. ¿Cuál es la causa típica?

**Ejercicio 3. Listener de Oracle.** Analiza:

a) Tras cambiar el listener al puerto 1531, las conexiones fallan con `ORA-12514`. Explica la causa y la corrección.
b) Necesitas arrancar remotamente una instancia detenida. ¿Qué tipo de registro necesitas?
c) `lsnrctl status` muestra el servicio en estado `BLOCKED`. ¿Qué indica?
d) En RAC, los clientes alcanzan las direcciones SCAN pero no las VIP de los nodos. ¿Qué ocurre y por qué?
e) ¿Qué puertos debe permitir el cortafuegos además del 1521 para que los clientes reciban notificaciones rápidas de fallos?

**Ejercicio 4. Fugas y ráfagas.** Analiza:

a) El servidor de aplicaciones acumula miles de sockets en `CLOSE-WAIT` hacia PostgreSQL tras configurar `idle_session_timeout`. Explica la causa y la solución.
b) Un servidor de aplicaciones sin pool abre y cierra 800 conexiones por segundo hacia la base y empieza a fallar. Explica la causa y tres mitigaciones.
c) Al reiniciar 200 servidores de aplicaciones a la vez, algunas conexiones fallan o tardan; `nstat` muestra `ListenOverflows`. ¿Qué ocurre y qué ajustarías?
d) Las conexiones salientes de una base Oracle hacia otra (enlace de base de datos) salen por la interfaz de copias de seguridad y el destino las rechaza. ¿Por qué?

**Ejercicio 5. Puertos no estándar y seguridad.** Se decide mover PostgreSQL al puerto 6543.

a) ¿Es una medida de seguridad real? ¿Qué aporta?
b) Enumera lo que debe cambiarse de forma coherente (base, socket Unix, SELinux, cortafuegos, documentación).
c) ¿Cómo se ejecutan varias instancias de PostgreSQL y de Oracle en un mismo servidor respecto a puertos y listeners?
d) ¿Qué aportan `TCP.VALIDNODE_CHECKING` y `TCP.INVITED_NODES`? ¿Cómo se administra el listener desde 12c?
e) ¿Por qué la replicación en streaming de PostgreSQL no necesita abrir otro puerto, pero sí una regla específica?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | 0–1023 requieren root o capacidad; 1024–49151 registrados (1521, 5432); efímeros configurables. Las bases no corren como root. (IP local, puerto local, IP remota, puerto remoto): cada cliente difiere en su IP o puerto. |
| T2 | Servidor: socket, bind, listen, accept (devuelve un socket nuevo). Cliente: socket, connect (puerto efímero). El de escucha solo acepta; cada conexión tiene su propio socket. |
| T3 | Cada socket consume un fd del límite `nofile`; procesos que manejan muchas conexiones necesitan un límite alto. |
| T4 | Solo local; una interfaz concreta; todas (incluidas futuras). El valor por defecto `localhost` solo acepta conexiones TCP locales. |
| T5 | CLOSE-WAIT en el lado que no cierra (fuga de conexiones); TIME-WAIT en el lado que cierra primero (conexiones cortas en exceso); SYN-SENT en el cliente (servidor caído o descarte). |
| T6 | SYN: medio establecidas (SYN cookies). Aceptación: limitada por backlog y `somaxconn`; si se llena se descartan conexiones y los clientes reintentan o expiran. Ocurre con ráfagas o un postmaster lento. |
| T7 | Recibe el CONNECT con el servicio, crea el proceso servidor y le traspasa el socket; después no participa en la sesión. |
| T8 | Dinámico: LREG registra servicios y carga. Estático: en `listener.ora`, necesario para instancias detenidas. LREG solo busca el 1521 por defecto: configurar `LOCAL_LISTENER`. READY = dinámico activo; UNKNOWN = estático; BLOCKED = registrado sin aceptar conexiones (MOUNT). |
| T9 | Un puerto local por conexión al mismo destino; ~28.000 / 60 s de TIME_WAIT ≈ 466 conexiones nuevas por segundo. Pools, ampliar `ip_local_port_range`, `tcp_tw_reuse` en el cliente, varias direcciones. |
| P1 | a) DNS. b) Transporte: nadie escucha. c) El servicio no está registrado. d) Instancia que bloquea (MOUNT). e) Límite de `max_connections`. f) Regla de acceso inexistente. g) Puertos efímeros agotados. h) Límite `nofile`. i) Descarte en red o cortafuegos (timeout). |
| P2 | a) Nombre → ruta → puerto o cortafuegos → proceso escuchando en la dirección → servicio → autenticación. b) `ss -ltnp`. c) `listen_addresses` local. d) `pg_isready` comprueba si acepta conexiones; `tnsping` solo que el listener responde, no el servicio ni la base. e) `unix_socket_directories` distinto del directorio con el que se compiló libpq. |
| P3 | a) LREG no encuentra el listener: `LOCAL_LISTENER` y `ALTER SYSTEM REGISTER`. b) Registro estático. c) La instancia no admite conexiones (MOUNT o restringida). d) La redirección SCAN envía al cliente a la VIP del nodo, que no alcanza. e) ONS (6200), además de SCAN y VIP. |
| P4 | a) El servidor cierra y la aplicación no: validar conexiones y fijar un tiempo de vida máximo. b) Agotamiento de puertos efímeros: pool, ampliar rango, `tcp_tw_reuse`. c) Desbordamiento de la cola de aceptación: `somaxconn`/backlog y escalonar los reinicios o usar pool. d) La dirección de origen la decide la tabla de rutas. |
| P5 | a) No; solo reduce ruido. b) `port` (cambia el nombre del socket y las cadenas de conexión), `semanage port`, cortafuegos, documentación. c) PG: un puerto por clúster; Oracle: normalmente un listener para todas las instancias. d) Lista de nodos permitidos en el listener; administración solo local. e) Usa el mismo protocolo y puerto con el parámetro `replication`; necesita su propia entrada en `pg_hba.conf`. |

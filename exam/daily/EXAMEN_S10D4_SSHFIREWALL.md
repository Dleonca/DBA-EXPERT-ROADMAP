# Examen diario — Semana 10, Día 4: SSH y firewall

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 10, Día 4: *SSH y firewall*), `FUNDAMENTALS/S10D4_SSH_FIREWALL.md`.
- **Motores involucrados:** SSH y cortafuegos en Linux, con las necesidades de PostgreSQL y Oracle Database.
- **Temas incluidos (nivel operativo y de seguridad):**
  - Protocolo SSH v2 y sus capas; claves de equipo, `known_hosts` y TOFU.
  - Métodos de autenticación; pares de claves (Ed25519, RSA ≥ 3072, DSA obsoleto); `authorized_keys` y sus restricciones (`from`, `command`, `restrict`); `StrictModes`.
  - `ssh-agent` y los riesgos del reenvío del agente; endurecimiento de `sshd_config` y validación con `sshd -t`.
  - Bastiones y `ProxyJump`; túneles local, remoto y dinámico, y sus consideraciones; transferencia de archivos (`scp`, `sftp`, `rsync`).
  - netfilter y sus enganches; nftables, iptables, firewalld y ufw; filtrado con estado y conntrack (tamaño máximo, expiración).
  - `DROP` frente a `REJECT`; zonas, servicios, reglas enriquecidas y configuración permanente de firewalld.
  - Cortafuegos de red y de la nube; defensa en profundidad.
  - Establecimiento de una sesión SSH; SSH en Oracle (equivalencia de usuarios en RAC) y en PostgreSQL (archivado, pgBackRest, Barman).
  - Evaluación de un paquete; reglas necesarias por plataforma (incluida la interconexión RAC sin filtrado).
  - Endurecimiento de SSH; gestión de cambios de cortafuegos; tiempos de inactividad; registro de paquetes denegados; SELinux y puertos.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - TLS y certificados → Semana 10, Día 5; diagnóstico de conexiones como laboratorio → Semana 10, Día 6.
  - Roles, `pg_hba.conf` y autenticación (SCRAM, certificados) → Semana 16.
  - Usuarios, privilegios y auditoría en Oracle → Semana 21.
  - Copias de seguridad, archivado y herramientas (pgBackRest, Barman, RMAN) → Semanas 40 a 43.
  - Replicación y alta disponibilidad (Patroni, etcd, Data Guard, RAC) → Semanas 44 a 49.
  - Seguridad avanzada y cumplimiento → Semanas 65 y 72.
  - No se pide ejecutar comandos.

---

## Sección teórica

1. Describe las tres capas de SSH v2. ¿Qué es el modelo TOFU y qué debe hacerse ante el aviso `REMOTE HOST IDENTIFICATION HAS CHANGED`?

2. Compara la autenticación por contraseña y por clave pública. ¿Qué tipos de clave se recomiendan y cómo debe protegerse la clave privada?

3. Explica las opciones de `authorized_keys` (`from`, `command`, `no-pty`, `restrict`, `expiry-time`). ¿Por qué son imprescindibles para las claves de procesos automáticos?

4. ¿Por qué el reenvío del agente es peligroso? ¿Qué alternativa segura existe para atravesar equipos intermedios y por qué lo es?

5. Explica los túneles local, remoto y dinámico. ¿Qué tramo cifra un túnel? ¿Desde qué dirección ve la base de datos las conexiones? ¿Por qué los túneles pueden eludir controles?

6. Explica el filtrado con estado y los estados de conntrack. ¿Qué ocurre si se llena la tabla de seguimiento?

7. Compara `DROP` y `REJECT`: qué ve el cliente y qué consecuencias tiene para la seguridad y el diagnóstico.

8. Explica las zonas, los servicios, los orígenes y las reglas enriquecidas de firewalld, y la diferencia entre configuración en ejecución y permanente.

9. Explica la defensa en profundidad aplicada al acceso a la base de datos, con las capas de cada motor.

---

## Sección práctica

**Ejercicio 1. Endurecer SSH.** Diseña la configuración de acceso SSH a un servidor de base de datos de producción.

a) Enumera las directivas de `sshd_config` que cambiarías y su valor recomendado.
b) ¿Cómo validarías y aplicarías el cambio sin quedarte sin acceso?
c) ¿Por qué no deben iniciar sesión las personas directamente como `postgres` u `oracle`?
d) Un proceso de copias en `srv-backup` debe enviar archivos al servidor de base de datos. Describe la línea de `authorized_keys` adecuada.
e) Enumera tres medidas de auditoría o protección adicionales.

**Ejercicio 2. Acceso a través de un bastión.** Un DBA necesita administrar `db01`, solo accesible desde `bastion`, y conectarse con `psql` a su puerto 5432.

a) Describe la conexión SSH con `ProxyJump` y su configuración permanente en `~/.ssh/config`.
b) Describe el túnel local para usar `psql` desde el equipo del DBA.
c) ¿Qué dirección verá PostgreSQL como origen y qué implica para `pg_hba.conf` y la auditoría?
d) ¿Está cifrado el tráfico entre el bastión y `db01`? ¿Qué debería usarse?
e) ¿Qué directivas del bastión controlan qué túneles se permiten?

**Ejercicio 3. Reglas de cortafuegos.** Define las reglas de entrada necesarias para:

a) Un primario PostgreSQL con aplicaciones, dos réplicas, pgBackRest por SSH, un exportador de Prometheus y Patroni con etcd.
b) Un nodo Oracle RAC con aplicaciones (incluida FAN), Data Guard, administración y Enterprise Manager.
c) ¿Qué indica Oracle sobre los cortafuegos en la interconexión privada y por qué?
d) Escribe conceptualmente una regla enriquecida de firewalld que permita el 5432 solo desde la red de aplicaciones.
e) ¿Por qué no debe mezclarse `iptables` escrito a mano con firewalld?

**Ejercicio 4. Diagnóstico.** Indica la causa probable y la acción:

a) Una aplicación nueva recibe *Connection timed out* al conectarse a la base, aunque el cortafuegos del servidor permite el puerto.
b) Una regla se añadió con `firewall-cmd --add-service=postgresql` y desapareció tras un reinicio.
c) Las sesiones SSH interactivas se cortan tras un periodo de inactividad.
d) Un proxy con decenas de miles de conexiones empieza a perder conexiones nuevas; el log del kernel muestra `nf_conntrack: table full`.
e) PostgreSQL movido al puerto 6543 no arranca en RHEL, aunque el cortafuegos permite ese puerto.
f) ¿Cómo comprobarías si el cortafuegos está rechazando las conexiones de la nueva aplicación?

**Ejercicio 5. SSH en los motores.** Analiza:

a) ¿Qué requisito de SSH tiene la instalación de Grid Infrastructure y RAC y cómo deben protegerse esas claves?
b) ¿Usa `pg_basebackup` SSH? ¿Y Barman o pgBackRest?
c) ¿Qué herramienta se recomienda para copiar copias de seguridad entre servidores conservando permisos y atributos?
d) ¿Qué riesgo tiene una clave privada sin frase de paso con permisos 0644?

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | Transporte (algoritmos, claves, autenticación del servidor, cifrado), autenticación del usuario, conexión (canales). Se guarda la huella en `known_hosts` en el primer uso. Si cambia, verificar por otra vía antes de aceptar: puede ser un ataque. |
| T2 | La contraseña es vulnerable a fuerza bruta; la clave pública prueba la posesión de la privada sin enviarla. Ed25519, RSA ≥ 3072, ECDSA; DSA obsoleto. Privada con frase de paso, 0600, solo en el equipo del usuario. |
| T3 | Restringen origen, comando forzado, terminal, túneles y caducidad. Si se roba la clave, solo permite el comando y el origen autorizados. |
| T4 | Quien tenga root en el intermedio puede usar el agente para entrar en otros servidores. `ProxyJump`: cifrado de extremo a extremo sin exponer el agente. |
| T5 | Local: puerto local hacia destino vía servidor. Remoto: puerto del servidor hacia el cliente. Dinámico: SOCKS. Cifra hasta el servidor SSH; la base ve al bastión como origen. Saltan la segmentación: restringir con `AllowTcpForwarding`/`PermitOpen`. |
| T6 | NEW, ESTABLISHED, RELATED, INVALID: aceptar establecidas y nuevas autorizadas. Al llenarse descarta conexiones nuevas (`table full`). |
| T7 | DROP: sin respuesta, timeout, menos información para un atacante pero diagnóstico lento. REJECT: RST/ICMP, fallo inmediato, más claro internamente. |
| T8 | Zona = reglas asignadas a interfaz u origen; servicio = puertos con nombre; regla enriquecida = origen + servicio + acción + log. En ejecución se pierde al recargar; `--permanent` requiere `--reload`. |
| T9 | Segmentación, cortafuegos de red y del servidor, escucha acotada, `pg_hba.conf`/nodos válidos, autenticación, cifrado y privilegios: capas independientes. |
| P1 | a) `PermitRootLogin no`, `PasswordAuthentication no`, `AllowGroups`, `MaxAuthTries`, `LoginGraceTime`, `ClientAlive*`, sin X11, túneles ni agente, `UseDNS no`, `Banner`, `LogLevel VERBOSE`. b) `sshd -t`, reload y prueba en una sesión nueva manteniendo la existente. c) Trazabilidad: cuentas personales + `sudo`. d) `from=… ,restrict,command="…"` + clave. e) Segundo factor, fail2ban, registros centralizados, revisión de `authorized_keys`. |
| P2 | a) `ssh -J`; `Host db-*` con `ProxyJump bastion`. b) `ssh -N -L 15432:db01:5432 bastion` + `psql host=localhost port=15432`. c) El bastión: regla en `pg_hba` para él y auditoría con IP del bastión. d) No, salvo TLS en la base (`verify-full`). e) `AllowTcpForwarding`, `PermitOpen`. |
| P3 | a) 5432 desde aplicaciones y réplicas; 22 desde el servidor de copias y bastión; 9187; 8008 y 2379-2380 entre nodos. b) 1521 en SCAN y VIP, 6200 ONS, 1521 entre primario y standby en ambos sentidos, 22 y 5500 desde administración, 3872 y OMS. c) No filtrar la interconexión: latencia y puertos dinámicos UDP de Cache Fusion. d) Origen 10.x/24 + servicio postgresql + accept. e) Configuración incoherente. |
| P4 | a) Cortafuegos de red o grupo de seguridad que descarta. b) Faltó `--permanent`. c) Timeout del cortafuegos: `ServerAliveInterval`/`ClientAliveInterval`. d) Tabla conntrack llena: ampliar `nf_conntrack_max`. e) SELinux: `semanage port`. f) `--set-log-denied` o reglas con log en el log del kernel. |
| P5 | a) Equivalencia de usuarios sin contraseña entre nodos para `grid` y `oracle`; claves tratadas como credenciales privilegiadas. b) No (protocolo de replicación); Barman usa SSH y pgBackRest puede hacerlo. c) `rsync -aAX -e ssh`. d) OpenSSH la rechaza; si se roba, se usa sin frase de paso. |

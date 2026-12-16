# Examen diario — Semana 1, Día 3: Arquitectura cliente-servidor

## Bloque de alcance verificado

- **Archivos consultados:** `calendario.md` (Semana 1, Día 3: *Arquitectura cliente-servidor*), `FUNDAMENTALS/S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md`.
- **Motores involucrados:** PostgreSQL y Oracle Database, a nivel conceptual: cómo cada uno materializa el modelo cliente-servidor (protocolo, componentes y flujo de conexión).
- **Temas incluidos (nivel conceptual e introductorio):**
  - Cliente y servidor como roles de software, y el ciclo solicitud–respuesta en seis pasos.
  - Conceptos de red de soporte: IP, puerto, protocolo, TCP/IP, socket, latencia y firewall.
  - Puertos habituales de cada motor.
  - Arquitecturas 2-Tier, 3-Tier y N-Tier, y el flujo de una consulta por capas.
  - Protocolo *frontend/backend* de PostgreSQL: mensaje de inicio, `pg_hba.conf` y proceso backend dedicado.
  - Oracle Net: Listener, TNS, `tnsnames.ora`, Service Name y SID.
  - Autenticación frente a autorización.
  - Sesión, *connection pooling* (PgBouncer, Pgpool-II, Universal Connection Pool, Oracle Connection Manager) a nivel de propósito.
  - *Thick client* frente a *thin client*, middleware y cifrado del canal.
  - Lectura (no redacción) de los ejemplos ilustrativos: cadenas JDBC, `pg_hba.conf`, `tnsnames.ora` y `SHOW` de parámetros.
- **Temas excluidos explícitamente** (pertenecen a puntos posteriores del plan y no se evalúan aquí):
  - Arquitectura interna de PostgreSQL y Oracle (postmaster, procesos y memoria) → Semana 3 (Mes 1).
  - TCP/IP, DNS, puertos y sockets, SSH, firewall y TLS en profundidad → Semana 10 (Mes 3).
  - Parámetros de conexión de PostgreSQL (`listen_addresses`, `max_connections`) y su dimensionamiento → Semana 15, Día 3; Semana 22, Día 4.
  - Configuración real de `pg_hba.conf`, roles, `GRANT`/`REVOKE` y autenticación SSL → Semana 16 (Mes 4).
  - Configuración del Listener, instancias, CDB/PDB y SQL*Plus en Oracle → Semanas 18–19 (Mes 5).
  - Usuarios, roles y privilegios en Oracle → Semana 21 (Mes 5).
  - Operación de PgBouncer, modos de pooling y balanceo → Semana 50 (Mes 13).
  - Certificados y cifrado avanzado → Semana 65 (Mes 16).
  - No se pide escribir archivos de configuración, cadenas de conexión ni comandos.

---

## Sección teórica

1. El material afirma que un servidor "no es necesariamente una máquina física dedicada, sino un rol de software". Explica esta idea y pon un ejemplo en el que un mismo equipo cumpla ambos roles.

2. Ordena y describe los seis pasos del ciclo solicitud–respuesta. ¿Por qué el material dice que balanceadores, *poolers* y cachés no cambian la naturaleza del modelo?

3. Explica la diferencia entre **autenticación** y **autorización**. En PostgreSQL, ¿qué mecanismo corresponde a cada una según el material?

4. Compara las arquitecturas **2-Tier** y **3-Tier**: responsabilidades de cada capa, ventajas y desventajas. ¿Por qué el material insiste en que la arquitectura de dos capas no ha desaparecido?

5. En una arquitectura de tres capas, ¿por qué las conexiones que ve el servidor de base de datos no provienen de cada usuario final? ¿Qué consecuencia tiene esto para el DBA?

6. Explica la diferencia arquitectónica clave entre el **Listener** de Oracle y el proceso principal de PostgreSQL al recibir conexiones.

7. ¿Por qué el material advierte que un puerto no implica un protocolo compartido entre motores? ¿Qué consecuencia tiene para un cliente que debe conectarse a PostgreSQL y a Oracle?

8. Explica qué es el ***connection pooling*** y por qué es especialmente relevante en PostgreSQL, teniendo en cuenta lo que implica cada conexión según el material.

9. Compara un ***thick client*** con un ***thin client*** y explica qué implicación operativa tiene cada uno para quien administra los servidores de aplicación.

---

## Sección práctica

**Ejercicio 1. Leer una cadena de conexión.** Observa estas cadenas, del mismo nivel que los ejemplos ilustrativos del material:

```text
(A) jdbc:postgresql://pg-finanzas.empresa.local:5433/contabilidad?ssl=true
(B) jdbc:oracle:thin:@ora-rrhh.empresa.local:1521/nominaprod
```

a) Identifica en cada una el protocolo o driver, el host, el puerto y el destino (base de datos o servicio).
b) La cadena (A) usa el puerto 5433. ¿Qué te dice esto según las consideraciones técnicas del material?
c) La cadena (B) usa el driver Thin. ¿Qué no necesita instalarse en el servidor de aplicación y por qué?
*(No se pide escribir cadenas de conexión.)*

**Ejercicio 2. Interpretar `pg_hba.conf` y `tnsnames.ora`.** Observa estos fragmentos:

```ini
# TYPE  DATABASE  USER      ADDRESS        METHOD
host    crm       crm_app   10.1.2.0/24    scram-sha-256
hostssl crm       crm_app   0.0.0.0/0      scram-sha-256
```

```ini
CRM_PROD =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = ora-crm.empresa.local)(PORT = 1521))
    (CONNECT_DATA = (SERVICE_NAME = crmprod))
  )
```

a) Explica qué diferencia de tratamiento reciben las conexiones de `crm_app` desde la subred `10.1.2.0/24` frente a las de cualquier otro origen.
b) ¿Qué ventaja aporta el alias `CRM_PROD` frente a repetir host, puerto y servicio en cada aplicación?
c) ¿Qué paso del ciclo solicitud–respuesta y qué componente de cada motor intervienen en cada fragmento?
*(No se pide redactar ni modificar reglas; la configuración real se estudia en el Mes 4 y el Mes 5.)*

**Ejercicio 3. Diagnóstico por capas.** Para cada síntoma, indica en qué capa o paso probablemente está el problema (red/firewall/puerto, autenticación, autorización, capacidad del servidor, lógica de la aplicación o ejecución de la consulta) y justifícalo:

a) La aplicación recibe "conexión rechazada" justo después de que el equipo de red cambiara las reglas del firewall.
b) El usuario se conecta, pero recibe "permiso denegado" al consultar la tabla `nomina`.
c) Las conexiones nuevas fallan en horas punta, mientras que las existentes funcionan.
d) La pantalla tarda 8 segundos, pero la consulta SQL tarda 50 ms en el motor.
e) Una aplicación nueva no consigue autenticarse contra PostgreSQL desde una subred que no aparece en las reglas.

**Ejercicio 4. Elegir la arquitectura.** Para cada caso, recomienda 2-Tier, 3-Tier o N-Tier y justifica con las ventajas y desventajas del material:

a) Un DBA que administra la base desde pgAdmin.
b) Una tienda en línea con miles de usuarios simultáneos.
c) Una plataforma con API gateway, servicio de autenticación independiente y caché distribuida.
d) Una pequeña aplicación interna usada por cinco personas.

**Ejercicio 5. Middleware y seguridad.** Una empresa coloca PgBouncer entre su backend y PostgreSQL, y expone la base a Internet "para facilitar las pruebas de un proveedor".

a) Explica por qué PgBouncer actúa a la vez como servidor y como cliente según el modelo del material.
b) Según las consideraciones técnicas, ¿qué debe evaluarse antes de adoptar un modo de *pooling* agresivo?
c) Evalúa el riesgo de exponer el puerto del motor a Internet y qué debe verificar el DBA sobre el cifrado del canal.

---

## Guía de corrección

| # | Criterio esperado (no la respuesta literal) |
|---|---|
| T1 | El rol se define por quién inicia la solicitud y quién la atiende, no por el hardware. Ejemplo válido: un equipo de desarrollo con el motor y la herramienta cliente en la misma máquina. |
| T2 | Solicitud, recepción, autenticación/autorización, procesamiento, respuesta y presentación, en ese orden. Las capas adicionales optimizan, protegen o escalan alguno de esos pasos sin cambiar el modelo. |
| T3 | Autenticación = quién es; autorización = qué puede hacer. En PostgreSQL, `pg_hba.conf` para la autenticación según el origen, y roles con `GRANT`/`REVOKE` para la autorización. |
| T4 | 2-Tier: conexión directa, simple y con poca latencia, pero difícil de escalar, con lógica dispersa y servidor expuesto. 3-Tier: presentación, aplicación y datos separados. La 2-Tier sigue siendo adecuada para herramientas administrativas y sistemas pequeños. |
| T5 | Se conecta la capa de aplicación (o su pool), así que el número de conexiones es controlado. Esto cambia cómo se dimensionan y aseguran las conexiones. |
| T6 | El Listener de Oracle es un proceso independiente que puede dirigir conexiones a varias instancias según el servicio. En PostgreSQL, el propio proceso principal escucha para su cluster y no hay un intermediario equivalente. |
| T7 | El puerto identifica un servicio, no un protocolo común. Los protocolos de PostgreSQL y Oracle Net son incompatibles, así que el cliente necesita el driver correcto para cada motor. |
| T8 | Conjunto limitado de conexiones ya autenticadas que se reutilizan. En PostgreSQL cada conexión implica un proceso backend dedicado con su propio consumo de recursos, lo que hace inviable una conexión por usuario. |
| T9 | *Thick* = bibliotecas nativas instaladas (OCI y Oracle Client), con dependencia de instalación y mantenimiento. *Thin* = protocolo implementado en el lenguaje (JDBC Thin, psycopg), con despliegue simple a cambio de posibles funciones avanzadas ausentes. |
| P1a | (A) driver postgresql, host `pg-finanzas…`, puerto 5433, base `contabilidad`, con SSL exigido. (B) driver Oracle Thin, host `ora-rrhh…`, puerto 1521, servicio `nominaprod`. |
| P1b | El puerto por defecto puede cambiarse, así que no hay que asumir 5432 sin verificar la configuración real. |
| P1c | No requiere Oracle Client ni bibliotecas nativas, porque implementa Oracle Net en Java. |
| P2a | Desde la subred interna se permite la conexión sin forzar TLS; desde cualquier otro origen se exige conexión cifrada (`hostssl`). En ambos casos el método es `scram-sha-256`. |
| P2b | Indirección: un nombre lógico centraliza host, puerto y servicio, y facilita los cambios sin tocar cada aplicación. |
| P2c | `pg_hba.conf`: paso de autenticación, evaluado por el proceso principal de PostgreSQL. `tnsnames.ora`: resolución del destino del lado del cliente antes de conectar con el Listener. |
| P3 | a) Red, firewall o puerto. b) Autorización. c) Capacidad del servidor (límite de conexiones). d) Capa de aplicación o red entre capas, no el motor. e) Autenticación (ninguna regla de `pg_hba.conf` cubre ese origen). Cada caso con justificación coherente. |
| P4 | a) 2-Tier. b) 3-Tier (o N-Tier) por escalabilidad y control de conexiones. c) N-Tier. d) 2-Tier es aceptable por simplicidad. Debe reconocer que una arquitectura multicapa no es siempre superior. |
| P5a | Frente a la aplicación atiende solicitudes (servidor); frente al motor las inicia (cliente). Es un ejemplo de composición del modelo en capas. |
| P5b | Algunos modos (por ejemplo, *transaction*) no mantienen la misma conexión física entre transacciones y afectan al estado de sesión. Hay que evaluarlo antes. |
| P5c | Exponer el puerto a redes no confiables es un riesgo significativo: limitar la exposición y verificar que el cifrado esté realmente habilitado, sin suponer que lo está porque el motor lo soporte. |

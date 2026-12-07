# Arquitectura Cliente-Servidor

> **Módulo:** Fundamentos de bases de datos y arquitectura
> **Tema:** Arquitectura cliente-servidor

---

## 1. Introducción

La **arquitectura cliente-servidor** es el modelo de comunicación sobre el que operan prácticamente todos los RDBMS empresariales: un componente (**cliente**) solicita un servicio, y otro componente (**servidor**) lo recibe, lo procesa y devuelve una respuesta. En el contexto de bases de datos, el servidor es el **motor gestor de bases de datos** (PostgreSQL, Oracle Database, etc.), y el cliente es cualquier programa que necesita leer o escribir datos: una aplicación empresarial, una herramienta de administración, u otro servicio.

Esta arquitectura es importante para un DBA porque **la base de datos nunca opera de forma aislada**. Siempre forma parte de un sistema distribuido en red donde intervienen aplicaciones, controladores de conexión, protocolos de comunicación, mecanismos de autenticación y, con frecuencia, componentes intermedios (balanceadores, *poolers* de conexión). Comprender esta arquitectura permite al DBA diagnosticar correctamente problemas de conectividad, dimensionar la capacidad de conexiones del servidor, y diseñar configuraciones de red y seguridad apropiadas para producción.

Es importante distinguir dos niveles de análisis que se desarrollan en este documento:

1. **El modelo cliente-servidor como concepto general de comunicación en red**, aplicable a cualquier sistema distribuido, no solo a bases de datos.
2. **Su implementación específica** en cada motor de base de datos: cómo PostgreSQL y Oracle Database, en particular, materializan este modelo mediante sus propios protocolos, procesos y mecanismos de conexión.

---

## 2. Fundamentos y conceptos

### 2.1. Cliente y servidor

- **Cliente**: cualquier proceso que **inicia** una solicitud de servicio. En el contexto de bases de datos, puede ser una aplicación empresarial (por ejemplo, un backend en Java/Spring Boot, Node.js o .NET), una herramienta de administración (DBeaver, pgAdmin, SQL Developer, `psql`, SQL\*Plus) o un servicio automatizado (un proceso de integración de datos, un *scheduler*).
- **Servidor**: el proceso que **escucha** solicitudes, las valida, las procesa y devuelve una respuesta. Un servidor **no es necesariamente una máquina física dedicada**; es, ante todo, un **rol de software**: un mismo equipo físico puede alojar, simultáneamente, el proceso servidor de la base de datos y, en entornos de desarrollo, también el cliente que se conecta a él.

Esta distinción entre "rol" y "máquina física" es clave: lo que define a un cliente o a un servidor no es el hardware en el que corre, sino **quién inicia la solicitud** y **quién la atiende**.

### 2.2. El ciclo solicitud–respuesta

Toda interacción cliente-servidor sigue, en esencia, el mismo ciclo:

1. **Solicitud (*request*)**: el cliente envía una petición (por ejemplo, una sentencia SQL) al servidor.
2. **Recepción**: el servidor recibe la solicitud a través de la red (o de un mecanismo de comunicación local).
3. **Autenticación y autorización**: el servidor verifica la identidad del cliente y si tiene permisos para la operación solicitada.
4. **Procesamiento**: el servidor interpreta y ejecuta la solicitud sobre sus estructuras internas (en el caso de un RDBMS: análisis, optimización y ejecución de la sentencia SQL).
5. **Respuesta (*response*)**: el servidor devuelve el resultado (datos, confirmación, o un mensaje de error) al cliente.
6. **Presentación**: el cliente recibe la respuesta y la utiliza (la muestra al usuario, la procesa en la lógica de negocio, etc.).

Este ciclo es la base de todo lo demás: cada capa adicional que se introduzca (balanceadores, *poolers*, cachés) existe para optimizar, proteger o escalar alguno de estos seis pasos, sin cambiar la naturaleza fundamental del modelo.

### 2.3. Comunicación en red: conceptos de soporte

La comunicación cliente-servidor en bases de datos ocurre, casi siempre, sobre una red TCP/IP, por lo que requiere entender un conjunto mínimo de conceptos de red:

| Concepto | Explicación |
|---|---|
| **Dirección IP** | Identifica de forma única a un dispositivo (o interfaz de red) dentro de una red. |
| **Puerto** | Número que identifica un servicio específico dentro de un mismo host, permitiendo que varios servicios coexistan en la misma dirección IP. |
| **Protocolo** | Conjunto de reglas que define cómo se estructura y se interpreta la comunicación entre cliente y servidor. |
| **TCP/IP** | Conjunto de protocolos fundamentales de transporte y direccionamiento sobre los que se construyen los protocolos específicos de cada motor de base de datos. |
| **Socket** | Combinación de dirección IP y puerto (o, en el caso de un **socket Unix/local**, una ruta de archivo en el sistema de archivos) que identifica un punto de comunicación concreto. |
| **Latencia** | Tiempo que tarda una solicitud en viajar desde el cliente hasta el servidor y una respuesta en volver. Afecta directamente el rendimiento percibido de las aplicaciones que dependen de muchas interacciones pequeñas con la base de datos. |
| **Firewall** | Componente de red (o del propio sistema operativo) que permite o bloquea tráfico según reglas, habitualmente basadas en direcciones IP y puertos. |

### 2.4. Puertos habituales de los principales RDBMS

Cada motor de base de datos escucha, por convención, en un puerto TCP predeterminado, que puede modificarse en la configuración del servidor:

| Servicio / Motor | Puerto habitual |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| **PostgreSQL** | 5432 |
| **Oracle Database (Listener)** | 1521 |
| MySQL | 3306 |
| SQL Server | 1433 |

> **Nota importante**: el puerto identifica el servicio al que se desea acceder, pero **no implica ningún protocolo compartido entre motores**. El protocolo de comunicación de PostgreSQL y el protocolo de Oracle Net no son compatibles entre sí: un cliente debe utilizar el controlador (*driver*) correcto para cada motor.

---

## 3. Arquitectura y componentes

### 3.1. Arquitectura de dos capas (2-Tier)

En una arquitectura de **dos capas**, el cliente se conecta **directamente** al servidor de base de datos, sin componentes intermedios que procesen lógica de negocio.

```text
Cliente (aplicación o herramienta administrativa)
        |
        | Conexión directa (driver / protocolo del motor)
        v
Servidor de base de datos (PostgreSQL / Oracle Database)
```

**Ejemplo**: una herramienta como DBeaver, pgAdmin o SQL Developer conectándose directamente al motor para ejecutar sentencias SQL administrativas.

| Ventajas | Desventajas |
|---|---|
| Arquitectura simple, pocos componentes que administrar. | Difícil de escalar cuando crece el número de clientes concurrentes. |
| Comunicación directa, menor latencia añadida. | La lógica de negocio, si existe, queda dispersa entre los distintos clientes. |
| Adecuada para herramientas administrativas y sistemas pequeños. | Expone directamente el servidor de base de datos a cada cliente, lo que exige un control de acceso y de red más estricto. |

### 3.2. Arquitectura de tres capas (3-Tier) y arquitecturas multicapa (N-Tier)

La arquitectura de **tres capas** introduce una capa intermedia entre el cliente y la base de datos, separando responsabilidades:

```text
Capa de presentación          Capa de aplicación              Capa de datos
  (cliente final)        <->   (lógica de negocio)      <->   (servidor de BD)
  Navegador, app móvil         Backend: Java/Spring,           PostgreSQL,
  interfaz de escritorio       Node.js, .NET, Python           Oracle Database
```

| Capa | Responsabilidad | Ejemplos de tecnología |
|---|---|---|
| **Presentación** | Interactuar con el usuario final: mostrar información y capturar sus acciones. | Navegador web, aplicación móvil, interfaz de escritorio. |
| **Aplicación (lógica de negocio)** | Recibir solicitudes del cliente, validar datos, aplicar reglas de negocio, orquestar el acceso a los datos y preparar las respuestas. | Java/Spring Boot, Node.js, .NET, Python/Django. |
| **Datos** | Almacenar y administrar la información de forma persistente: ejecutar SQL, gestionar transacciones, controlar accesos y garantizar la integridad. | PostgreSQL, Oracle Database, y otros RDBMS. |

En esta arquitectura, el cliente final **ya no se conecta directamente** a la base de datos: lo hace la capa de aplicación, que actúa como intermediaria. Esto tiene una implicación importante para el DBA: **las conexiones que ve el servidor de base de datos no provienen de miles de usuarios finales individuales, sino de un número más controlado de procesos de la capa de aplicación**, lo cual cambia por completo la forma de dimensionar y asegurar el acceso.

Cuando se añaden más capas intermedias (por ejemplo, un *API gateway*, un servicio de autenticación independiente, una capa de caché distribuida), se habla de arquitecturas **N-Tier** (multicapa). El principio se mantiene: cada capa adicional existe para separar una responsabilidad específica del flujo cliente-servidor original.

### 3.3. Flujo completo de una consulta en una arquitectura de tres capas

```text
Usuario              Navegador           Backend (Java/Spring)        PostgreSQL / Oracle
  |                      |                        |                         |
  | Acción en la UI      |                        |                         |
  |--------------------->|                        |                         |
  |                      | Petición HTTP           |                         |
  |                      |----------------------->|                         |
  |                      |                        | Controlador recibe       |
  |                      |                        | Servicio aplica lógica   |
  |                      |                        | Repositorio arma SQL     |
  |                      |                        |------------------------>|
  |                      |                        |                         | Ejecuta la consulta
  |                      |                        |<------------------------|
  |                      |                        | Mapea resultado          |
  |                      |<-----------------------|                         |
  |                      | Respuesta HTTP (JSON)   |                         |
  |<---------------------|                        |                         |
```

Este flujo es importante porque permite ubicar con precisión, ante un problema de rendimiento o de error, **en qué capa** se originó: una lentitud puede estar en la red entre el navegador y el backend, en la lógica de negocio del backend, en la red entre el backend y la base de datos, o en la ejecución de la consulta SQL dentro del motor. Confundir estas capas lleva a diagnósticos incorrectos.

---

## 4. Funcionamiento interno: protocolos de conexión específicos por motor

Aunque el ciclo solicitud–respuesta descrito en la sección 2.2 es general, **cada motor de base de datos implementa su propio protocolo de comunicación**, con su propia terminología, componentes y mecanismos de autenticación. Mezclar la terminología de un motor con la de otro es un error conceptual frecuente que debe evitarse.

### 4.1. PostgreSQL: protocolo de frontend/backend

PostgreSQL define su propio **protocolo de mensajes** (conocido habitualmente como *frontend/backend protocol*) sobre TCP/IP (o sobre un socket Unix local), que regula cómo un cliente y el servidor intercambian información.

Secuencia simplificada de establecimiento de una conexión:

1. El cliente abre una conexión TCP (o un socket local) hacia el host y puerto del servidor PostgreSQL (habitualmente, `5432`).
2. El cliente envía un mensaje de inicio (*startup message*) indicando, entre otros datos, el nombre de usuario y la base de datos a la que desea conectarse.
3. El proceso principal de PostgreSQL recibe la solicitud y la evalúa contra las reglas definidas en `pg_hba.conf` (*host-based authentication*), que determina **qué método de autenticación** corresponde según el origen de la conexión, el usuario y la base de datos solicitada.
4. Se completa el intercambio de autenticación (por ejemplo, mediante contraseña, certificados u otro método configurado).
5. Si la autenticación es exitosa, el proceso principal crea un **proceso backend dedicado** para atender esa sesión específica.
6. A partir de ese momento, el cliente y el backend intercambian mensajes del protocolo PostgreSQL: envío de sentencias SQL, recepción de filas de resultado, notificaciones y mensajes de error.

**Drivers habituales**: los clientes no implementan este protocolo "a mano"; utilizan un **driver** (controlador) que lo encapsula. Los más comunes son **JDBC** (para aplicaciones Java), **libpq** (la biblioteca cliente oficial en C, utilizada internamente por muchos otros drivers), y controladores específicos para otros lenguajes (`psycopg` en Python, `node-postgres` en Node.js, entre otros).

### 4.2. Oracle Database: Oracle Net, Listener y TNS

Oracle Database implementa su propio protocolo de red, denominado **Oracle Net** (anteriormente conocido como *SQL*Net* o *Net8*), con una arquitectura de conexión que introduce componentes propios sin equivalente directo en PostgreSQL.

Componentes principales:

| Componente | Descripción |
|---|---|
| **Listener** | Proceso independiente de la instancia de base de datos que **escucha** las solicitudes de conexión entrantes en un puerto determinado (habitualmente `1521`) y las dirige hacia la instancia correspondiente. |
| **TNS (Transparent Network Substrate)** | La capa de red de Oracle sobre la que se construye Oracle Net; define cómo se describe y se localiza un servicio de base de datos en la red. |
| **TNS alias / `tnsnames.ora`** | Archivo de configuración, típicamente del lado del cliente, que asocia un nombre lógico (alias) con los datos de conexión reales (host, puerto, nombre de servicio). |
| **Service Name / SID** | Identificador del servicio o de la instancia a la que el cliente desea conectarse, que el Listener utiliza para dirigir la conexión correctamente. |

Secuencia simplificada de establecimiento de una conexión:

1. El cliente resuelve el destino de la conexión, típicamente a partir de un **TNS alias** definido en `tnsnames.ora`, o mediante una cadena de conexión que especifica directamente host, puerto y *service name*.
2. El cliente se conecta al **Listener**, que está escuchando en el puerto configurado (habitualmente `1521`) de forma independiente a cualquier instancia específica.
3. El Listener identifica, a partir del *service name* o SID solicitado, a qué **instancia** debe dirigir la conexión.
4. El Listener establece (o delega) la conexión hacia un **proceso servidor** de esa instancia, que atenderá la sesión.
5. Se completa la autenticación del usuario contra la base de datos.
6. A partir de ese momento, el cliente y el proceso servidor Oracle intercambian mensajes mediante el protocolo Oracle Net.

**Drivers habituales**: **JDBC Thin Driver** (para aplicaciones Java, que implementa el protocolo Oracle Net directamente en Java sin depender de bibliotecas nativas), **OCI (Oracle Call Interface)** y el **JDBC OCI Driver** (que sí dependen de bibliotecas cliente nativas de Oracle instaladas en el equipo), y **ODP.NET** para aplicaciones .NET.

> **Diferencia arquitectónica clave frente a PostgreSQL**: en Oracle, el **Listener** es un proceso independiente que puede incluso atender a varias instancias de base de datos distintas desde un mismo punto de escucha, dirigiendo cada conexión entrante hacia la instancia correspondiente según el servicio solicitado. En PostgreSQL, el propio proceso principal del servidor (postmaster) es quien escucha directamente las conexiones entrantes para su propio cluster; no existe un componente intermedio equivalente al Listener que distribuya conexiones hacia varias instalaciones independientes de PostgreSQL desde un único punto de escucha.

### 4.3. Autenticación: quién eres frente a qué puedes hacer

Es importante distinguir dos pasos que ocurren en secuencia pero que resuelven preguntas distintas:

- **Autenticación**: responde a *quién es el cliente* (verificación de identidad): usuario y contraseña, certificado TLS, integración con un directorio externo (LDAP/Active Directory), entre otros métodos según el motor y la configuración.
- **Autorización**: responde a *qué puede hacer* ese cliente una vez autenticado: qué bases de datos, esquemas, tablas u operaciones tiene permitido usar, determinado por los roles y privilegios otorgados dentro del motor.

En PostgreSQL, el archivo `pg_hba.conf` gobierna específicamente las reglas de **autenticación** según el origen de la conexión; los privilegios de **autorización** se administran por separado mediante roles y `GRANT`/`REVOKE`. En Oracle, la autenticación puede resolverse a nivel de base de datos, mediante integración externa, o mediante autenticación fuerte (certificados), y la autorización se administra mediante roles y privilegios otorgados a los usuarios de la base de datos.

---

## 5. Conceptos técnicos importantes

### 5.1. Conexión persistente y ciclo de vida de una sesión

Una conexión establecida entre un cliente y un servidor de base de datos no es una interacción única: normalmente permanece abierta durante un periodo de tiempo (una **sesión**), durante el cual el cliente puede enviar múltiples sentencias SQL sin necesidad de volver a autenticarse en cada una. Abrir y cerrar una conexión tiene un costo (negociación de red, autenticación, creación de procesos o estructuras del lado del servidor), por lo que reutilizar conexiones existentes es más eficiente que crear una nueva para cada operación.

### 5.2. Connection pooling (agrupación de conexiones)

El **connection pooling** es la técnica de mantener un conjunto limitado de conexiones ya establecidas y autenticadas contra el servidor de base de datos, que las aplicaciones reutilizan en lugar de abrir una conexión nueva por cada solicitud.

Es especialmente relevante porque, en una arquitectura de tres capas con muchos usuarios concurrentes en la capa de presentación, **no es viable ni deseable** que cada usuario final genere una conexión directa e independiente contra la base de datos: la capa de aplicación mantiene un *pool* de conexiones hacia la base de datos, y distribuye las solicitudes de los distintos usuarios entre esas conexiones ya existentes.

- En el ecosistema **PostgreSQL**, es común utilizar un *pooler* externo como **PgBouncer** o **Pgpool-II** cuando la cantidad de conexiones concurrentes requerida por las aplicaciones supera lo que resulta razonable administrar directamente contra `max_connections` del servidor (cada conexión en PostgreSQL implica, recordando el modelo de procesos descrito en la arquitectura del motor, un proceso backend dedicado con su propio consumo de recursos).
- En el ecosistema **Oracle**, existen mecanismos equivalentes como los *pools* de conexión de los propios *drivers* (por ejemplo, el *Universal Connection Pool* de Oracle) y, a nivel de infraestructura de red, componentes como **Oracle Connection Manager**, que puede intermediar y multiplexar conexiones entre clientes y la base de datos.

El *connection pooling* suele administrarse en la **capa de aplicación** o en un componente dedicado entre la aplicación y el motor, no dentro del propio RDBMS (salvo las excepciones de infraestructura mencionadas), y es una de las piezas que un DBA debe tener en cuenta al dimensionar cuántas conexiones reales llegarán al servidor de base de datos.

### 5.3. Cliente "grueso" (*thick client*) frente a cliente "ligero" (*thin client*)

- Un **thick client** incluye, del lado del cliente, bibliotecas nativas más completas del motor (por ejemplo, el *driver* OCI de Oracle, que requiere instalar el *Oracle Client* en la máquina que ejecuta la aplicación).
- Un **thin client** implementa el protocolo de comunicación directamente en el lenguaje de la aplicación, sin depender de bibliotecas nativas adicionales instaladas aparte (por ejemplo, el **JDBC Thin Driver** de Oracle, o los *drivers* nativos de PostgreSQL como `node-postgres` o `psycopg`).

Esta distinción es relevante operativamente: un *thick client* añade una dependencia de instalación y mantenimiento (la biblioteca nativa debe instalarse y mantenerse actualizada en cada servidor de aplicación), mientras que un *thin client* simplifica el despliegue a cambio de, en algunos casos, no exponer ciertas funcionalidades avanzadas específicas del *driver* nativo.

### 5.4. Middleware de base de datos

En arquitecturas más complejas, puede existir **middleware** especializado entre la capa de aplicación y el motor de base de datos, por ejemplo:

- **Balanceadores de conexión**, que distribuyen el tráfico entre varios nodos de un clúster o entre un servidor primario y réplicas de lectura.
- **Proxies de base de datos**, que además de agrupar conexiones (como PgBouncer), pueden aplicar reglas de enrutamiento (por ejemplo, dirigir automáticamente las lecturas hacia réplicas y las escrituras hacia el servidor primario).

Este middleware es, desde la perspectiva del modelo cliente-servidor, un componente que **actúa como servidor frente a la aplicación** y, simultáneamente, **como cliente frente al motor de base de datos real**, lo cual es un ejemplo de cómo el modelo cliente-servidor se compone en capas sucesivas dentro de arquitecturas más sofisticadas.

### 5.5. Cifrado del canal de comunicación

Dado que la comunicación cliente-servidor viaja normalmente por una red, puede estar expuesta a interceptación si no se protege. Ambos motores soportan cifrado del canal:

- **PostgreSQL** admite conexiones cifradas mediante **TLS/SSL**, configurable tanto del lado del servidor (`ssl = on` en `postgresql.conf`, certificados correspondientes) como exigible desde `pg_hba.conf` (por ejemplo, requiriendo el método `hostssl` para ciertos orígenes).
- **Oracle Database** admite cifrado de red mediante **Oracle Native Network Encryption** o mediante **TLS/SSL**, configurable a través de los parámetros de red de Oracle Net.

Un DBA en entornos de producción debe verificar que las conexiones que atraviesan redes no confiables (por ejemplo, internet o segmentos de red compartidos) estén cifradas, y no asumir que el cifrado está habilitado por defecto únicamente porque el motor lo soporta.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos, no instrucciones de ejecución: su objetivo es mostrar cómo los conceptos descritos se materializan en archivos y cadenas de conexión reales.

### 6.1. Cadena de conexión JDBC hacia PostgreSQL

```text
jdbc:postgresql://db-servidor.empresa.local:5432/ventas?ssl=true
```

Esta cadena expresa, en un solo fragmento, varios de los conceptos vistos: el **protocolo** (`postgresql`, interpretado por el *driver* JDBC correspondiente), el **host** (`db-servidor.empresa.local`), el **puerto** (`5432`), la **base de datos** destino (`ventas`) dentro del cluster, y la exigencia de **cifrado** de la conexión (`ssl=true`).

### 6.2. Fragmento de `pg_hba.conf` (PostgreSQL)

```ini
# TYPE  DATABASE   USER       ADDRESS            METHOD
host    ventas     app_user   10.0.5.0/24        scram-sha-256
hostssl ventas     app_user   0.0.0.0/0          scram-sha-256
```

La primera línea permite conexiones no forzadas a TLS únicamente desde la subred interna `10.0.5.0/24`; la segunda exige explícitamente una conexión cifrada (`hostssl`) para cualquier origen fuera de esa red. Esto ilustra cómo PostgreSQL resuelve, a nivel de archivo de configuración, la combinación de origen de red, base de datos, usuario y método de autenticación descrita en la sección 4.1.

### 6.3. Fragmento de `tnsnames.ora` (Oracle)

```ini
VENTAS_PROD =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = db-servidor.empresa.local)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = ventasprod)
    )
  )
```

Este alias (`VENTAS_PROD`) permite que una aplicación o una herramienta cliente se refiera a él por nombre, en lugar de repetir en cada configuración el host, el puerto y el *service name* reales. Es exactamente el mecanismo de indirección TNS descrito en la sección 4.2.

### 6.4. Cadena de conexión JDBC Thin hacia Oracle

```text
jdbc:oracle:thin:@db-servidor.empresa.local:1521/ventasprod
```

Equivalente, en su propósito, a la cadena JDBC de PostgreSQL del ejemplo 6.1, pero siguiendo la sintaxis y el protocolo propios del *driver* Thin de Oracle, que se conecta directamente contra el Listener en el puerto `1521`.

### 6.5. Parámetro de configuración de conexiones en PostgreSQL

```sql
SHOW listen_addresses;
SHOW port;
SHOW max_connections;
```

Permite verificar, directamente desde una sesión ya conectada, en qué interfaces de red escucha la instancia, en qué puerto, y cuántas conexiones concurrentes admite como máximo: tres parámetros que determinan directamente la capacidad del servidor para atender clientes.

---

## 7. Enfoque profesional DBA

- **Comprender la topología real de conexiones**: en una arquitectura de tres capas, el DBA debe saber que las conexiones que llegan al motor provienen, en su mayoría, de un número acotado de procesos de la capa de aplicación (o de un *pool* de conexiones), no de cada usuario final individual. Dimensionar `max_connections` (PostgreSQL) o los procesos/sesiones de una instancia (Oracle) sin este contexto lleva a configuraciones mal calibradas.
- **Configurar correctamente la autenticación de red**: dominar `pg_hba.conf` en PostgreSQL, o la configuración del Listener y los métodos de autenticación en Oracle, es una responsabilidad central: una regla demasiado permisiva expone el motor innecesariamente; una regla mal definida bloquea conexiones legítimas de la aplicación.
- **Dimensionar y recomendar *connection pooling***: cuando la cantidad de conexiones concurrentes requerida supera lo razonable para conexiones directas, el DBA debe poder recomendar e integrar un *pooler* adecuado (PgBouncer, Pgpool-II, Oracle Connection Manager, *pools* del lado de la aplicación), entendiendo el impacto de cada opción sobre el comportamiento transaccional.
- **Vigilar la seguridad del canal de comunicación**: verificar que las conexiones que atraviesan redes no confiables estén cifradas (TLS/SSL u otro mecanismo equivalente), y que los *drivers* y versiones de cliente utilizados no tengan vulnerabilidades conocidas.
- **Diagnosticar problemas de conectividad por capas**: ante un error de conexión, el DBA debe poder determinar si el problema está en la resolución de red (DNS, *firewall*, puerto bloqueado), en la autenticación (credenciales, reglas de `pg_hba.conf` o del Listener), en la autorización (permisos insuficientes una vez autenticado), o en la capacidad del servidor (límite de conexiones alcanzado).
- **Conocer los *drivers* utilizados por las aplicaciones**: saber qué *driver* (JDBC, ODBC, *driver* nativo del lenguaje) usa cada aplicación cliente, su versión, y si soporta las capacidades de red requeridas (TLS, *failover*, *connection pooling* integrado), es relevante para resolver incidentes de compatibilidad.
- **Coordinarse con los equipos de red e infraestructura**: la arquitectura cliente-servidor de una base de datos en producción casi siempre involucra *firewalls*, balanceadores y segmentación de red administrados por otros equipos; el DBA debe poder comunicar con precisión qué puertos, direcciones y protocolos necesita habilitar.

---

## 8. Consideraciones técnicas

- **No confundir el modelo general con la implementación de cada motor**: el ciclo solicitud–respuesta es un concepto general de cualquier RDBMS, pero los componentes concretos (Listener y TNS en Oracle; `pg_hba.conf` y el proceso principal en PostgreSQL) son propios de cada motor y no deben describirse como si fueran intercambiables.
- **El puerto por defecto puede modificarse**: aunque `5432` y `1521` son los puertos convencionales de PostgreSQL y Oracle respectivamente, cada instalación puede configurarse en un puerto distinto; no se debe asumir el puerto estándar sin verificarlo en la configuración real del entorno.
- **El *connection pooling* cambia el comportamiento transaccional observable**: algunos modos de *pooling* (por ejemplo, el modo *transaction* de PgBouncer) no garantizan que una misma conexión lógica de la aplicación se mantenga ligada a la misma conexión física del servidor entre transacciones, lo que puede afectar funcionalidades que dependen de estado de sesión (como ciertos parámetros de sesión o cursores). Esto debe evaluarse antes de adoptar un modo de *pooling* agresivo.
- **Un *thick client* introduce una dependencia operativa adicional**: instalar y mantener actualizado un cliente nativo (como el Oracle Client para *drivers* OCI) en cada servidor de aplicación es una responsabilidad adicional que debe planificarse, especialmente en entornos con despliegues frecuentes o contenedores.
- **La exposición de red debe limitarse al mínimo necesario**: exponer el puerto del motor de base de datos directamente a redes públicas o no confiables, sin intermediarios ni restricciones de *firewall* adecuadas, es un riesgo de seguridad significativo, independientemente del motor utilizado.
- **La arquitectura de dos capas no ha desaparecido**: sigue siendo el modelo habitual para herramientas administrativas (DBeaver, pgAdmin, SQL Developer) y para aplicaciones pequeñas; el DBA debe reconocer en qué contexto cada arquitectura (2-Tier, 3-Tier, N-Tier) es la apropiada, sin asumir que una arquitectura multicapa es siempre superior para cualquier caso de uso.

---

## 9. Resumen conceptual

- La **arquitectura cliente-servidor** es el modelo en el que un cliente solicita un servicio y un servidor lo atiende, siguiendo un ciclo de solicitud, procesamiento y respuesta; en bases de datos, el servidor es el motor gestor (PostgreSQL, Oracle Database, etc.).
- La arquitectura de **dos capas** conecta al cliente directamente con la base de datos; la arquitectura de **tres capas (o N-Tier)** introduce una capa de aplicación intermedia que concentra la lógica de negocio y reduce el número de conexiones directas que llegan al motor.
- Cada motor implementa el modelo cliente-servidor mediante su **propio protocolo**: PostgreSQL mediante su protocolo *frontend/backend* y las reglas de `pg_hba.conf`; Oracle Database mediante **Oracle Net**, su **Listener** y el mecanismo **TNS**, que son conceptos sin equivalente directo entre ambos motores.
- Conceptos de soporte como **puerto, protocolo, socket, latencia y cifrado del canal** son transversales a cualquier motor, mientras que mecanismos como el **connection pooling** (PgBouncer, Oracle Connection Manager) existen para optimizar cómo se reutilizan las conexiones entre la capa de aplicación y el servidor de base de datos.
- Un DBA debe comprender esta arquitectura para **dimensionar correctamente la capacidad de conexiones**, **configurar la autenticación y seguridad de red de forma apropiada**, y **diagnosticar por capas** cualquier problema de conectividad entre clientes, aplicaciones intermedias y el motor de base de datos.

---

## Referencias y documentación oficial

- PostgreSQL — [Connections and Authentication](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- PostgreSQL — [The `pg_hba.conf` File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- PostgreSQL — [How Connections Are Established](https://www.postgresql.org/docs/current/connect-estab.html)
- PostgreSQL — [Secure TCP/IP Connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html)
- PgBouncer — [Documentación oficial](https://www.pgbouncer.org/)
- Oracle Database — [Net Services Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/)
- Oracle Database — [Net Services Reference (tnsnames.ora, listener.ora)](https://docs.oracle.com/en/database/oracle/oracle-database/19/netrf/)
- Oracle JDBC — [Database JDBC Developer's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/jjdbc/)

# PostgreSQL: Arquitectura

> **Motor:** PostgreSQL  
> **Versión de referencia:** PostgreSQL 19, documentación vigente consultada en diciembre de 2026. Los fundamentos descritos también aplican a PostgreSQL 17, que es la versión presente en el entorno de estudio. Los parámetros, procesos auxiliares y detalles de implementación pueden cambiar entre versiones; se debe consultar siempre la documentación de la versión instalada.

---

## 1. Introducción

### 1.1. ¿Qué es la arquitectura de PostgreSQL?

La **arquitectura de PostgreSQL** es la organización interna de procesos, memoria, estructuras de almacenamiento y mecanismos de coordinación que permiten recibir conexiones, ejecutar sentencias SQL, mantener la integridad de los datos y recuperarse ante fallos.

PostgreSQL es un sistema gestor de bases de datos relacional y objeto-relacional, de código abierto, que implementa el modelo cliente-servidor. Su arquitectura está diseñada para atender múltiples sesiones concurrentes, conservar la consistencia transaccional y proporcionar durabilidad mediante el registro de escritura anticipada (**WAL, Write-Ahead Logging**).

Conocer la arquitectura permite al DBA entender no solo qué hace una instrucción SQL, sino qué recursos consume, qué procesos intervienen, dónde se almacenan los datos y qué mecanismos protegen la información.

### 1.2. ¿Por qué es importante para un DBA?

La arquitectura sirve de base para tareas profesionales como:

- Diagnosticar problemas de rendimiento relacionados con CPU, memoria, disco, conexiones y consultas.
- Dimensionar recursos y configurar parámetros del servidor.
- Comprender bloqueos, concurrencia, transacciones y aislamiento.
- Administrar almacenamiento, crecimiento de archivos y tablespaces.
- Supervisar `WAL`, checkpoints, archivado y recuperación.
- Mantener `VACUUM` y `autovacuum` para controlar las versiones antiguas de filas.
- Diseñar copias de seguridad, recuperación ante desastres, replicación y alta disponibilidad.
- Investigar errores de conexión, fallos de procesos y eventos de recuperación.

La arquitectura no es un conjunto de piezas independientes: los procesos ejecutan trabajo, la memoria reduce accesos a disco, el almacenamiento conserva las estructuras físicas y el WAL permite recuperar los cambios.

### 1.3. Alcance y distinciones

En este material se distinguen tres niveles:

1. **Conceptos generales de un RDBMS:** transacciones, SQL, índices, memoria, almacenamiento y concurrencia.
2. **Implementación específica de PostgreSQL:** procesos del sistema operativo por conexión, `shared_buffers`, MVCC, `pg_wal`, `postmaster`, entre otros.
3. **Detalles dependientes de versión o plataforma:** valores predeterminados, parámetros disponibles, procesos auxiliares y comportamiento del sistema operativo.

PostgreSQL no debe interpretarse como si utilizara la arquitectura interna de Oracle Database. Por ejemplo, los nombres y funciones de sus procesos, estructuras de memoria y mecanismos de almacenamiento son propios de cada producto.

---

## 2. Fundamentos y conceptos

### 2.1. Modelo cliente-servidor

PostgreSQL utiliza un modelo **cliente-servidor**:

- **Cliente:** aplicación que solicita operaciones sobre la base de datos. Puede ser `psql`, DBeaver, una aplicación Java mediante JDBC, un servicio web o una herramienta de administración.
- **Servidor:** conjunto de procesos de PostgreSQL que recibe las solicitudes, verifica permisos, ejecuta SQL y administra los datos.
- **Protocolo PostgreSQL:** protocolo de comunicación utilizado entre el cliente y el servidor. Transporta mensajes de inicio de sesión, consultas, resultados y errores.

El cliente y el servidor pueden ejecutarse en la misma máquina o en equipos diferentes. En una arquitectura empresarial, la aplicación suele conectarse al servidor mediante TCP/IP a través de una red.

Una conexión no significa que el cliente acceda directamente a los archivos de datos. El cliente envía solicitudes al servidor; es el servidor quien administra los archivos y ejecuta las operaciones.

### 2.2. Cluster, instancia, base de datos y esquema

Estos términos son fundamentales y no son equivalentes.

| Concepto | Significado en PostgreSQL |
|---|---|
| **Cluster de bases de datos** | Conjunto de bases de datos administradas por una misma instancia de servidor y almacenadas en un mismo directorio de datos. No significa necesariamente un clúster distribuido de alta disponibilidad. |
| **Instancia de PostgreSQL** | Servidor PostgreSQL en ejecución que administra un cluster de bases de datos, con sus procesos y memoria compartida. |
| **Base de datos** | Unidad lógica dentro del cluster. Las conexiones normales trabajan dentro de una base de datos concreta. |
| **Esquema** | Espacio de nombres dentro de una base de datos que agrupa objetos como tablas, vistas, secuencias y funciones. |
| **Tabla** | Relación lógica que contiene filas y columnas; sus datos se representan físicamente en archivos y páginas. |
| **Tablespace** | Ubicación física lógica que permite determinar dónde se almacenan los archivos de objetos de una base de datos. |

Un mismo cluster puede contener varias bases de datos, por ejemplo `postgres`, `spring_demo` y `reportes`. Cada base de datos contiene sus propios esquemas y objetos.

Una conexión se establece a una base de datos específica. No se cambia de base de datos con `USE` como en algunos otros motores; para conectarse a otra base se abre una nueva conexión indicando el nombre correspondiente.

**Importante:** en PostgreSQL, la palabra *cluster* en este contexto significa una colección de bases de datos bajo una instancia. No debe confundirse con un conjunto de servidores coordinados para alta disponibilidad.

### 2.3. Proceso y sesión

PostgreSQL tiene una arquitectura basada principalmente en **procesos del sistema operativo**, no en un único proceso multihilo que atienda todas las sesiones.

- Un **proceso backend** atiende una conexión cliente.
- Una **sesión** representa la interacción lógica de un cliente conectado al servidor.
- Un **proceso auxiliar** realiza tareas internas como escritura, checkpoints, registro, archivado o mantenimiento.
- Un **background worker** es un proceso de trabajo en segundo plano que puede ser utilizado por funciones internas o extensiones.

En el modelo habitual, cada conexión cliente aceptada tiene un proceso backend dedicado. Esto facilita el aislamiento entre sesiones, pero implica consumo de memoria y recursos del sistema operativo por conexión.

Las consultas paralelas pueden utilizar procesos trabajadores adicionales. Por tanto, una consulta puede involucrar más de un proceso aunque la conexión original tenga un backend principal.

### 2.4. Transacción y propiedades ACID

Una **transacción** es una unidad lógica de trabajo que se confirma completa o se revierte. PostgreSQL implementa las propiedades ACID:

- **Atomicidad:** todas las operaciones de la transacción se aplican o ninguna queda confirmada.
- **Consistencia:** las restricciones y reglas definidas deben mantenerse antes y después de una transacción válida.
- **Aislamiento:** las transacciones concurrentes se comportan de acuerdo con el nivel de aislamiento configurado.
- **Durabilidad:** una vez confirmada, la transacción debe sobrevivir a fallos cubiertos por las garantías de almacenamiento y configuración.

PostgreSQL utiliza WAL para respaldar la durabilidad y MVCC para gestionar la visibilidad de versiones de filas y la concurrencia.

### 2.5. SQL lógico y ejecución física

Una sentencia SQL expresa **qué resultado** se desea, no necesariamente cómo obtenerlo. PostgreSQL analiza la sentencia, determina qué objetos y permisos intervienen, genera alternativas de ejecución, elige un plan y lo ejecuta.

Por ejemplo, una consulta puede resolverse mediante:

- Lectura secuencial de una tabla (`Seq Scan`).
- Búsqueda mediante un índice (`Index Scan` o variantes).
- Combinación de tablas mediante `Nested Loop`, `Hash Join` o `Merge Join`.
- Ordenamiento, agregación o procesamiento paralelo.

La decisión depende de estadísticas, índices, selectividad de filtros, volumen de datos, costos estimados y configuración.

---

## 3. Arquitectura y componentes

### 3.1. Vista general

La arquitectura puede entenderse mediante cuatro capas relacionadas:

1. **Capa cliente y comunicación:** aplicaciones, controladores, protocolo, red y autenticación.
2. **Capa de procesos:** proceso supervisor, backends de sesión y procesos auxiliares.
3. **Capa de memoria y ejecución:** memoria compartida, memoria privada por proceso, parser, planner y executor.
4. **Capa de persistencia:** archivos de tablas e índices, catálogos, WAL, estados transaccionales y tablespaces.

Flujo conceptual simplificado:

```text
Aplicación cliente
    |
    | Protocolo PostgreSQL / TCP/IP o socket local
    v
Proceso principal (postmaster)
    |
    +---- Autenticación y creación de backend
    |          |
    |          v
    |      Backend de la sesión
    |          |
    |          +---- Parser y análisis semántico
    |          +---- Planner / Optimizer
    |          +---- Executor
    |          |
    |          +---- Memoria compartida
    |          +---- Archivos de datos
    |          +---- WAL
    |
    +---- Procesos auxiliares
               |
               +---- Checkpointer
               +---- Background writer
               +---- WAL writer
               +---- Autovacuum launcher / workers
               +---- Logger, archiver y otros
```

El esquema es conceptual: no representa todos los procesos ni todas las rutas internas. Los procesos comparten memoria y se coordinan mediante mecanismos de sincronización del sistema.

### 3.2. Proceso principal: `postgres` / postmaster

El programa servidor se denomina `postgres`. El proceso principal, tradicionalmente llamado **postmaster**, es el supervisor del cluster.

Responsabilidades principales:

- Inicializar la instancia y las estructuras de memoria compartida.
- Leer la configuración necesaria para iniciar el servidor.
- Escuchar solicitudes de conexión en las direcciones y puertos configurados.
- Crear procesos backend para las nuevas conexiones.
- Iniciar y supervisar procesos auxiliares.
- Gestionar el apagado y reaccionar ante fallos de procesos.
- Coordinar el ciclo de vida de la instancia.

El puerto TCP predeterminado suele ser `5432`, pero puede modificarse. El parámetro `listen_addresses` controla las interfaces de red en las que escucha el servidor.

### 3.3. Procesos backend

Cuando un cliente se conecta, el proceso principal crea un **backend** para atender esa sesión.

El backend se encarga de:

- Gestionar el protocolo de comunicación con el cliente.
- Recibir sentencias SQL y parámetros.
- Analizar y ejecutar consultas.
- Consultar o modificar datos.
- Administrar el contexto transaccional de la sesión.
- Devolver resultados y errores al cliente.

El backend utiliza memoria privada para el contexto de su sesión y operaciones, y accede a estructuras de memoria compartida para coordinarse con otros procesos.

**Implicación para el DBA:** un número elevado de conexiones concurrentes aumenta la cantidad de procesos y el consumo de recursos. Por ello, `max_connections` no debe elevarse sin analizar memoria, carga real y estrategia de pooling. En entornos con muchas conexiones de aplicación puede utilizarse un pooler externo, como PgBouncer, según las necesidades del sistema.

### 3.4. Procesos auxiliares principales

Los nombres y detalles pueden evolucionar entre versiones. Entre los procesos habituales se encuentran:

| Proceso | Responsabilidad |
|---|---|
| **Checkpointer** | Ejecuta checkpoints y coordina la escritura de páginas modificadas que deben quedar persistidas en los archivos de datos. |
| **Background writer** | Escribe páginas sucias de `shared_buffers` gradualmente para reducir la probabilidad de que los backends tengan que escribir páginas al necesitar liberar buffers. |
| **WAL writer** | Escribe periódicamente registros WAL desde los buffers WAL hacia los archivos WAL. |
| **Autovacuum launcher** | Supervisa la necesidad de mantenimiento y lanza procesos trabajadores de autovacuum. |
| **Autovacuum worker** | Ejecuta tareas automáticas de `VACUUM` y `ANALYZE` sobre tablas. |
| **WAL archiver** | Copia segmentos WAL completados a un archivo externo cuando el archivado está configurado. |
| **Logger / syslogger** | Gestiona la escritura de mensajes del servidor en archivos de registro cuando se utiliza el recolector de logs. |
| **WAL sender** | Envía registros WAL a servidores standby o a consumidores de replicación. |
| **WAL receiver** | Recibe WAL desde un servidor primario en una réplica física. |
| **Startup process** | Ejecuta recuperación durante el arranque y participa en la aplicación de WAL en servidores standby. |
| **Background workers** | Ejecutan tareas especializadas, incluidas funciones de extensiones y ciertas operaciones internas. |

No todos estos procesos tienen que estar activos simultáneamente. Algunos dependen de que estén habilitadas funciones como archivado, replicación o extensiones.

#### Diferencia entre background writer y checkpointer

Son procesos distintos:

- El **background writer** intenta mantener buffers limpios disponibles escribiendo páginas de forma gradual.
- El **checkpointer** garantiza que las páginas modificadas correspondientes al checkpoint se hayan volcado a los archivos de datos y registra el punto de recuperación en WAL.

No se debe asumir que el background writer sustituye al checkpointer.

### 3.5. Memoria de PostgreSQL

La memoria se organiza, de forma conceptual, en memoria compartida y memoria privada de procesos.

#### 3.5.1. Memoria compartida

Es un área de memoria accesible por varios procesos PostgreSQL. Se crea al iniciar la instancia y permite compartir páginas, información de transacciones y otros datos de coordinación.

Componentes importantes:

| Componente | Función |
|---|---|
| `shared_buffers` | Caché de páginas de datos e índices utilizadas por PostgreSQL. |
| WAL buffers | Memoria temporal para registros WAL antes de escribirlos en archivos WAL. |
| Lock tables | Estructuras para coordinar bloqueos y esperas entre procesos. |
| Proc array / información de procesos | Información de procesos y transacciones activas necesaria para MVCC y coordinación. |
| Otras estructuras compartidas | Estadísticas, información de sincronización y estructuras internas adicionales. |

**`shared_buffers`** es uno de los parámetros de memoria más conocidos. PostgreSQL mantiene allí copias de páginas leídas desde almacenamiento. Si una página solicitada ya está en memoria, puede evitarse una lectura física desde el dispositivo.

No significa que todos los datos deban caber en `shared_buffers`: el sistema operativo también mantiene su propia caché de archivos, y PostgreSQL se beneficia de ella.

#### 3.5.2. Memoria privada por proceso

Cada backend y ciertos procesos auxiliares disponen de memoria privada. Se utiliza para contextos de ejecución, estructuras temporales, planificación, cursores, operaciones de consulta y otros datos propios del proceso.

Parámetros relevantes:

- **`work_mem`:** límite base de memoria para operaciones como ordenamientos y tablas hash antes de recurrir a archivos temporales. Se aplica por operación, no como presupuesto global por servidor. Una consulta puede tener varias operaciones de este tipo y varias sesiones pueden ejecutarlas simultáneamente.
- **`maintenance_work_mem`:** memoria destinada a operaciones de mantenimiento como `VACUUM` y creación de índices.
- **`autovacuum_work_mem`:** memoria para cada trabajador de autovacuum; si usa el valor predeterminado `-1`, toma como referencia `maintenance_work_mem`.
- **`temp_buffers`:** buffers locales utilizados para tablas temporales de una sesión.

**Riesgo operativo:** configurar `work_mem` demasiado alto puede provocar presión de memoria cuando hay muchas sesiones y operaciones simultáneas. No debe multiplicarse únicamente por `max_connections`; también hay que considerar el número de operaciones por consulta y la concurrencia real.

### 3.6. Arquitectura de almacenamiento

PostgreSQL almacena la información en archivos dentro de un **directorio de datos**, comúnmente identificado mediante la variable `PGDATA`.

El directorio se inicializa mediante `initdb`. Un cluster inicializado contiene bases de datos predeterminadas, catálogos compartidos y estructuras de control.

Estructura ilustrativa:

```text
PGDATA/
├── base/
│   ├── <OID_base_datos>/
│   └── ...
├── global/
├── pg_wal/
├── pg_xact/
├── pg_multixact/
├── pg_tblspc/
├── pg_stat/
├── pg_logical/
├── postgresql.conf
├── pg_hba.conf
├── pg_ident.conf
└── PG_VERSION
```

La estructura exacta puede variar por versión, plataforma y configuración. Algunos archivos de configuración pueden ubicarse fuera de `PGDATA`.

Directorios y archivos importantes:

| Elemento | Propósito |
|---|---|
| `base/` | Archivos físicos de las bases de datos que usan el tablespace predeterminado. Cada base tiene un subdirectorio identificado por su OID. |
| `global/` | Catálogos y datos de control compartidos por todo el cluster. |
| `pg_wal/` | Segmentos del Write-Ahead Log. |
| `pg_xact/` | Información de estado de transacciones. |
| `pg_multixact/` | Información asociada a grupos de transacciones que comparten bloqueos sobre filas. |
| `pg_tblspc/` | Enlaces a ubicaciones físicas de tablespaces definidos por el usuario. |
| `pg_stat/` | Datos persistentes de estadísticas, según la versión y el tipo de estadística. |
| `pg_logical/` | Información utilizada por mecanismos de replicación lógica y decodificación, según configuración. |
| `PG_VERSION` | Identifica la versión principal del formato del cluster. |

**Advertencia:** los archivos internos de `PGDATA` no deben modificarse manualmente mientras PostgreSQL está en funcionamiento. Tampoco se debe intentar reconstruir una base copiando archivos individuales. Para copias y restauraciones se utilizan mecanismos soportados, como `pg_basebackup`, archivado WAL, `pg_dump` y herramientas de recuperación adecuadas.

### 3.7. Organización física de tablas e índices

Una tabla PostgreSQL es una relación lógica que se almacena físicamente mediante uno o más archivos. Los archivos se dividen en segmentos y páginas.

- **Relación:** término interno que engloba tablas, índices y otros objetos con almacenamiento.
- **Página o bloque:** unidad básica de almacenamiento y transferencia entre archivos y buffers. El tamaño habitual de bloque es 8 KB, aunque puede variar si PostgreSQL se compila con otro tamaño.
- **Tupla:** representación física de una fila de una tabla.
- **Índice:** estructura física separada que permite localizar filas de forma eficiente según una estrategia de acceso.
- **Fork:** archivo lógico asociado a una relación para almacenar datos auxiliares.

Una relación puede tener varios forks:

| Fork | Contenido |
|---|---|
| `main` | Datos principales de la tabla o índice. |
| `fsm` | Free Space Map: información aproximada del espacio libre disponible en páginas. |
| `vm` | Visibility Map: información sobre páginas cuyos registros son visibles para todas las transacciones relevantes y/o están libres de tuplas muertas, según los bits mantenidos. |
| `init` | Copia inicial utilizada por relaciones no registradas (`UNLOGGED`) para restaurarlas tras una caída. |

No todas las relaciones tienen todos los forks.

#### Páginas y tuplas

En una tabla heap, una página contiene una cabecera de página, un array de identificadores de elementos, espacio libre y datos de tuplas. Las tuplas incluyen información de cabecera interna, como identificadores de transacción asociados a su creación y eliminación lógica.

Este diseño permite que PostgreSQL gestione versiones de filas y visibilidad sin sobrescribir inmediatamente cada fila modificada.

#### TOAST

**TOAST** (*The Oversized-Attribute Storage Technique*) es el mecanismo que PostgreSQL utiliza para gestionar valores de columnas demasiado grandes para almacenarse cómodamente dentro de una tupla normal.

Dependiendo del tipo de dato y de la estrategia configurada, PostgreSQL puede comprimir el valor o almacenarlo fuera de la fila principal en una tabla TOAST asociada.

Es relevante para columnas como `text`, `bytea` y otros tipos de longitud variable. Una consulta que recupera una columna grande puede implicar lecturas adicionales.

#### Tablespaces

Un **tablespace** permite ubicar físicamente objetos de una base de datos en una ruta de almacenamiento diferente de la ubicación predeterminada.

Su propósito puede ser separar cargas de I/O, organizar almacenamiento o utilizar dispositivos con características distintas. No constituye por sí solo una solución de alta disponibilidad ni una copia de seguridad.

---

## 4. Funcionamiento interno

### 4.1. Inicio de la instancia

De forma simplificada, al iniciar PostgreSQL:

1. El sistema operativo inicia el programa servidor `postgres`, normalmente mediante un servicio o herramienta de control.
2. El proceso principal identifica el directorio de datos (`PGDATA` o la ruta indicada).
3. Lee la configuración necesaria, comprueba el estado del cluster y prepara las estructuras de memoria compartida.
4. Inicia los procesos auxiliares requeridos.
5. Abre los sockets y comienza a escuchar en las direcciones y el puerto configurados.
6. Queda preparado para aceptar conexiones.

Si el servidor detecta que el cluster no se apagó limpiamente, realiza recuperación utilizando WAL antes de permitir el funcionamiento normal.

### 4.2. Establecimiento de una conexión

Secuencia simplificada:

1. La aplicación cliente solicita conectarse a una base de datos, indicando host, puerto, base de datos y usuario.
2. La solicitud llega al proceso principal de PostgreSQL.
3. El servidor verifica que la conexión pueda aceptarse según la configuración de red y autenticación.
4. La configuración `pg_hba.conf` determina qué método de autenticación corresponde según tipo de conexión, dirección, base de datos y usuario.
5. Si la autenticación es satisfactoria, se crea un backend para atender esa sesión.
6. El cliente y el backend intercambian mensajes mediante el protocolo PostgreSQL.
7. El backend procesa las solicitudes hasta que la sesión termina.

La autenticación responde a **quién es el cliente**. La autorización determina **qué operaciones puede realizar** ese rol sobre los objetos.

### 4.3. Procesamiento de una consulta SQL

La ruta general de una consulta es:

1. **Recepción:** el backend recibe la sentencia SQL.
2. **Análisis sintáctico (parser):** verifica que la sentencia cumpla la gramática SQL y construye una representación interna.
3. **Análisis semántico y transformación:** resuelve nombres de tablas, columnas, funciones y operadores; comprueba tipos y permisos; transforma la consulta a una representación lógica.
4. **Reescritura:** aplica reglas del sistema, incluidas las asociadas a vistas.
5. **Planificación y optimización:** genera alternativas y estima sus costos utilizando estadísticas, índices, selectividad y parámetros.
6. **Ejecución:** el executor recorre el plan seleccionado y obtiene las filas requeridas.
7. **Entrega:** el backend transmite filas, estados y mensajes al cliente.

#### Ejemplo conceptual

```sql
SELECT nombre, apellido
FROM public.personas
WHERE id = 25;
```

PostgreSQL debe:

- Reconocer la sintaxis de `SELECT`.
- Resolver `public.personas` y verificar que las columnas existan.
- Comprobar los permisos del usuario.
- Determinar si conviene utilizar un índice sobre `id` o leer la tabla.
- Ejecutar el plan elegido.
- Devolver las columnas solicitadas.

Si existe un índice adecuado, el optimizador puede elegir una búsqueda indexada. No está obligado a hacerlo: si estima que leer toda la tabla es más barato, puede seleccionar un escaneo secuencial.

El DBA puede inspeccionar el plan con `EXPLAIN` y, cuando sea apropiado, medir la ejecución con `EXPLAIN (ANALYZE, BUFFERS)`. `ANALYZE` ejecuta realmente la consulta, por lo que no es una operación puramente descriptiva.

### 4.4. Lectura de datos y uso de buffers

Cuando el executor necesita una página de una tabla o índice:

1. Solicita la página a través del sistema de buffers.
2. PostgreSQL comprueba si ya está disponible en `shared_buffers`.
3. Si está presente, puede utilizar la copia en memoria.
4. Si no está presente, debe obtenerla del almacenamiento, normalmente con ayuda de la caché del sistema operativo.
5. La página se incorpora a `shared_buffers`, pudiendo desplazar otra página según el mecanismo de administración de buffers.
6. El executor procesa las tuplas necesarias y aplica las reglas de visibilidad MVCC.

Por ello, una consulta puede ser rápida cuando sus páginas están en caché y más lenta cuando debe realizar lecturas físicas. No toda lectura que no está en `shared_buffers` implica necesariamente una lectura directa del dispositivo: el sistema operativo puede tener el contenido cacheado.

### 4.5. Escritura y confirmación de una transacción

PostgreSQL utiliza **Write-Ahead Logging (WAL)**. La regla central es que los registros que describen los cambios deben persistirse en WAL antes de que las páginas de datos modificadas se consideren protegidas por ese mecanismo.

Secuencia conceptual de una transacción que modifica datos:

1. El backend identifica las filas y páginas que debe modificar.
2. PostgreSQL crea las nuevas versiones de las tuplas o realiza los cambios internos correspondientes.
3. Las páginas modificadas en memoria se consideran **dirty buffers** (buffers sucios).
4. Se generan registros WAL que describen los cambios necesarios para la recuperación.
5. Al confirmar la transacción, el servidor garantiza que los registros WAL necesarios para ese commit hayan sido volcados a almacenamiento persistente, según la configuración de durabilidad.
6. El cliente recibe la confirmación.
7. Las páginas de datos pueden escribirse a los archivos de datos más tarde, por el checkpointer, background writer o procesos que necesiten liberar buffers.

Esto explica por qué PostgreSQL no necesita escribir inmediatamente todas las páginas de tabla e índice en el momento de cada `COMMIT`. El WAL permite rehacer los cambios si ocurre una caída antes de que las páginas de datos se hayan persistido.

La garantía depende también del comportamiento correcto del sistema operativo, controladores, almacenamiento y cachés de escritura. Si el hardware informa falsamente que los datos se han persistido, la durabilidad puede verse comprometida.

### 4.6. Checkpoints y recuperación

Un **checkpoint** es un punto del WAL que permite establecer desde dónde debe comenzar la recuperación tras una caída.

Durante un checkpoint:

1. Se identifican las páginas modificadas que deben persistirse.
2. Se escriben las páginas sucias correspondientes a los archivos de datos.
3. Se registra en WAL la información del checkpoint.
4. El sistema conserva los segmentos WAL que todavía pueden ser necesarios para recuperación, archivado o replicación.

Si ocurre una caída:

1. PostgreSQL detecta que el apagado anterior no fue limpio.
2. El proceso de arranque localiza el último checkpoint válido.
3. Lee los registros WAL posteriores que sean necesarios.
4. Reaplica los cambios registrados mediante REDO.
5. Una vez completada la recuperación, permite conexiones normales.

Un checkpoint demasiado frecuente puede aumentar la carga de I/O y el volumen de WAL asociado a `full_page_writes`. Un checkpoint demasiado espaciado puede aumentar el tiempo de recuperación y las necesidades de WAL. La configuración debe responder al patrón de escritura, almacenamiento y objetivos de recuperación.

### 4.7. MVCC y concurrencia

**MVCC (Multiversion Concurrency Control)** es el mecanismo de control de concurrencia multiversión de PostgreSQL.

En lugar de sobrescribir inmediatamente una fila para todas las transacciones, PostgreSQL conserva versiones de tuplas. Cada transacción consulta una vista lógica de los datos, denominada **snapshot** o instantánea.

La visibilidad de una versión depende, entre otros factores, de identificadores de transacción asociados a la tupla y del snapshot de la consulta.

Conceptos relevantes:

- **XID (Transaction ID):** identificador de transacción utilizado por PostgreSQL para determinar el orden y la visibilidad de cambios.
- **`xmin`:** XID de la transacción que insertó la versión de la tupla.
- **`xmax`:** información de la transacción que eliminó o sustituyó lógicamente la versión; su interpretación puede involucrar estados especiales.
- **Snapshot:** conjunto de reglas que determina qué transacciones se consideran visibles para una consulta.
- **Tupla muerta:** versión de fila que ya no necesita ser visible para las transacciones activas y que puede ser candidata a limpieza.

Ejemplo conceptual:

- La transacción A consulta una fila y obtiene una versión.
- La transacción B actualiza esa fila y confirma.
- La transacción A puede seguir viendo la versión que corresponde a su snapshot, según el nivel de aislamiento.
- Las consultas nuevas pueden ver la versión confirmada más reciente.

MVCC reduce conflictos entre lectores y escritores: las lecturas normales no bloquean las modificaciones de filas del mismo modo que ocurriría en un sistema basado exclusivamente en bloqueos. Sin embargo, PostgreSQL sí utiliza bloqueos para coordinar modificaciones, DDL, restricciones, conflictos de escritura y otras operaciones.

#### VACUUM y autovacuum

Como las actualizaciones y eliminaciones generan versiones que eventualmente dejan de ser visibles, PostgreSQL necesita mantenimiento para recuperar espacio reutilizable y conservar información de visibilidad.

- **`VACUUM`:** identifica y gestiona tuplas muertas para que el espacio pueda reutilizarse, además de realizar tareas de mantenimiento relacionadas con visibilidad y congelamiento.
- **`ANALYZE`:** recopila estadísticas que utiliza el optimizador para estimar cardinalidades y costos.
- **`autovacuum`:** automatiza la ejecución de `VACUUM` y `ANALYZE` según umbrales y condiciones configuradas.

`VACUUM` normal generalmente hace que el espacio quede disponible para reutilización dentro de la relación; no necesariamente reduce el tamaño del archivo en el sistema operativo. `VACUUM FULL` reescribe la tabla y puede devolver espacio al sistema operativo, pero requiere un bloqueo fuerte y espacio adicional temporal.

El mantenimiento también evita el **transaction ID wraparound**, problema asociado al carácter finito de los identificadores XID almacenados en tuplas. PostgreSQL utiliza congelamiento de tuplas para conservar la interpretación correcta de versiones antiguas.

---

## 5. Conceptos técnicos importantes

### 5.1. WAL: Write-Ahead Logging

WAL es el registro secuencial de cambios que PostgreSQL utiliza para recuperación y, según la configuración, archivado y replicación.

Características:

- Los registros WAL describen operaciones necesarias para rehacer cambios.
- Se escriben de forma secuencial en segmentos dentro de `pg_wal`.
- La escritura secuencial suele ser más eficiente que forzar la escritura aleatoria de múltiples páginas de datos en cada commit.
- La recuperación de caída utiliza WAL para aplicar cambios posteriores al checkpoint.
- La replicación física transmite WAL a servidores standby.
- El archivado WAL permite conservar registros para recuperación a un punto en el tiempo (PITR), si se combina con una copia base adecuada.

Parámetros relevantes:

| Parámetro | Función general |
|---|---|
| `wal_level` | Determina la cantidad de información WAL generada; niveles superiores habilitan necesidades de replicación y decodificación. |
| `wal_buffers` | Memoria compartida temporal para registros WAL. |
| `max_wal_size` | Umbral orientativo que influye en la frecuencia de checkpoints; no es un límite rígido de todo el WAL retenido. |
| `min_wal_size` | Cantidad mínima de WAL que PostgreSQL intenta mantener disponible para reutilización. |
| `checkpoint_timeout` | Intervalo máximo entre checkpoints programados, sujeto a otras condiciones. |
| `synchronous_commit` | Controla cuándo se considera completado un commit respecto de la persistencia local y, en ciertos modos, la confirmación de réplicas síncronas. |
| `archive_mode` | Habilita el archivado de segmentos WAL completados. |
| `archive_command` / `archive_library` | Define el mecanismo de archivado, según versión y configuración. |

La configuración exacta debe consultarse en la documentación de la versión desplegada.

### 5.2. Durabilidad y `synchronous_commit`

Con `synchronous_commit = on`, el commit normalmente espera a que los registros WAL de esa transacción se hayan vaciado al almacenamiento persistente local. La interacción con réplicas síncronas depende de los modos de espera y de la configuración de replicación.

Desactivar o reducir la espera puede disminuir latencia, pero puede permitir que una transacción confirmada al cliente se pierda ante ciertos fallos del servidor. La decisión es un compromiso explícito entre rendimiento y garantía de durabilidad.

### 5.3. MVCC, bloqueos y niveles de aislamiento

PostgreSQL ofrece los niveles de aislamiento SQL:

- `READ COMMITTED` (predeterminado): cada sentencia obtiene su propia instantánea.
- `REPEATABLE READ`: las sentencias de una transacción utilizan una instantánea consistente de la transacción.
- `SERIALIZABLE`: busca garantizar un resultado equivalente a una ejecución serial, pudiendo abortar transacciones para evitar anomalías de serialización.

MVCC no elimina todos los bloqueos. Hay bloqueos de tabla, fila, objeto y otros mecanismos internos. Una sesión puede esperar por otra debido a un bloqueo incompatible, incluso si las lecturas normales suelen coexistir con escrituras.

### 5.4. Catálogos del sistema

Los **catálogos del sistema** son tablas internas donde PostgreSQL almacena metadatos: bases de datos, esquemas, tablas, columnas, índices, tipos, funciones, roles y dependencias.

Catálogos importantes:

| Catálogo | Información |
|---|---|
| `pg_database` | Bases de datos del cluster. |
| `pg_class` | Relaciones: tablas, índices, vistas, secuencias y otros objetos. |
| `pg_namespace` | Esquemas. |
| `pg_attribute` | Columnas de relaciones. |
| `pg_index` | Información de índices. |
| `pg_constraint` | Restricciones. |
| `pg_tablespace` | Tablespaces. |
| `pg_roles` / `pg_authid` | Roles y atributos de autenticación; el acceso a información sensible está restringido. |
| `pg_statistic` | Estadísticas utilizadas por el optimizador; normalmente se consulta mediante vistas y herramientas apropiadas. |

Las vistas `information_schema` proporcionan una interfaz más estandarizada, mientras que los catálogos `pg_catalog` exponen detalles específicos de PostgreSQL.

No se deben modificar directamente los catálogos mediante `INSERT`, `UPDATE` o `DELETE`. Se utilizan comandos SQL soportados, como `CREATE TABLE`, `ALTER TABLE`, `CREATE ROLE` y `CREATE INDEX`.

### 5.5. Estadísticas y optimizador

El planner/optimizer necesita estimar cuántas filas producirá cada operación y cuánto costará ejecutarla.

Las estadísticas se generan principalmente mediante `ANALYZE` y `autovacuum`. Incluyen distribuciones de valores, valores más frecuentes, histogramas y correlaciones, entre otros datos.

Si las estadísticas están desactualizadas o no representan bien la distribución real, el optimizador puede elegir un plan ineficiente.

El DBA debe distinguir entre:

- **Plan estimado:** estrategia que el optimizador prevé utilizar.
- **Plan ejecutado:** operaciones que realmente se realizaron.
- **Costo estimado:** unidad interna relativa para comparar alternativas; no representa directamente milisegundos.
- **Buffers:** páginas leídas o encontradas en caché durante la ejecución.

### 5.6. Replicación física y lógica

La replicación permite mantener datos en otros servidores, pero hay diferentes modelos.

- **Replicación física:** transmite y aplica WAL para mantener una copia del cluster a nivel físico. Es habitual en servidores standby y alta disponibilidad.
- **Replicación lógica:** transmite cambios lógicos de tablas mediante publicaciones y suscripciones. Permite seleccionar tablas y soporta escenarios de integración y migración.

En replicación física, procesos como WAL sender y WAL receiver participan en el envío y recepción de registros. En replicación lógica intervienen mecanismos de publicación, suscripción y decodificación lógica.

La replicación no reemplaza las copias de seguridad: un borrado accidental o una corrupción lógica pueden propagarse a las réplicas.

### 5.7. Archivos de configuración

Los archivos más relevantes son:

| Archivo | Función |
|---|---|
| `postgresql.conf` | Parámetros generales del servidor: memoria, conexiones, WAL, logging, autovacuum, etc. |
| `pg_hba.conf` | Reglas de autenticación de conexiones cliente. |
| `pg_ident.conf` | Mapeo de identidades externas a roles PostgreSQL, cuando se utiliza. |
| `postgresql.auto.conf` | Parámetros persistidos mediante `ALTER SYSTEM`; se procesa junto con la configuración principal. |

Algunos parámetros requieren reiniciar el servidor; otros pueden recargarse o modificarse a nivel de sesión o transacción. El contexto de cada parámetro debe verificarse en la documentación y en `pg_settings`.

### 5.8. Puertos, red y autenticación

Parámetros de conexión importantes:

- `listen_addresses`: interfaces de red en las que el servidor escucha.
- `port`: puerto TCP, habitualmente `5432`.
- `max_connections`: máximo de conexiones concurrentes admitidas.
- `superuser_reserved_connections`: conexiones reservadas para roles privilegiados, según versión.

`pg_hba.conf` evalúa reglas de autenticación en orden. La primera regla coincidente determina el método utilizado. Una regla demasiado permisiva puede exponer la base de datos; una regla incorrecta puede impedir conexiones legítimas.

La seguridad requiere combinar escucha de red restringida, autenticación robusta, cifrado TLS cuando corresponda, roles con privilegios mínimos y reglas de firewall.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ejemplos explicativos para reconocer los elementos de la arquitectura. No constituyen una guía de ejecución ni valores recomendados para producción.

### 6.1. Identificar la base de datos, usuario y servidor de una sesión

```sql
SELECT
    current_database() AS base_datos,
    current_user AS usuario,
    inet_server_addr() AS direccion_servidor,
    inet_server_port() AS puerto;
```

Permite identificar el contexto lógico y parte del contexto de conexión de la sesión actual.

### 6.2. Consultar parámetros de memoria

```sql
SELECT name, setting, unit, context
FROM pg_settings
WHERE name IN (
    'shared_buffers',
    'work_mem',
    'maintenance_work_mem',
    'max_connections'
)
ORDER BY name;
```

`pg_settings` expone parámetros efectivos del servidor. La columna `context` ayuda a identificar cuándo puede modificarse un parámetro: por ejemplo, si requiere reinicio, recarga o puede cambiarse por sesión.

### 6.3. Identificar procesos y sesiones

```sql
SELECT
    pid,
    usename,
    datname,
    application_name,
    client_addr,
    state,
    wait_event_type,
    wait_event
FROM pg_stat_activity;
```

`pg_stat_activity` permite observar sesiones, su estado y eventos de espera. Es una vista esencial para investigar conexiones activas, sesiones inactivas y esperas. El nivel de detalle visible depende de los privilegios del usuario.

### 6.4. Consultar información de las bases de datos

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS tamano
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

`pg_database` es un catálogo compartido a nivel de cluster. `pg_database_size()` permite estimar el espacio ocupado por cada base de datos.

### 6.5. Inspeccionar un plan de ejecución

```sql
EXPLAIN
SELECT nombre, apellido
FROM public.personas
WHERE id = 25;
```

Muestra el plan estimado sin ejecutar la consulta.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT nombre, apellido
FROM public.personas
WHERE id = 25;
```

Ejecuta la consulta y añade tiempos reales y estadísticas de buffers. Debe utilizarse con cuidado en consultas costosas o que produzcan efectos secundarios, ya que `EXPLAIN ANALYZE` realmente ejecuta la sentencia.

### 6.6. Reconocer el contexto transaccional

```sql
BEGIN;

UPDATE cuentas
SET saldo = saldo - 100
WHERE id = 10;

UPDATE cuentas
SET saldo = saldo + 100
WHERE id = 20;

COMMIT;
```

Las dos modificaciones pertenecen a una transacción. Si ocurre un error y se ejecuta `ROLLBACK`, los cambios no quedan confirmados. La durabilidad de un `COMMIT` se apoya en el mecanismo WAL.

### 6.7. Reconocer la configuración de WAL y checkpoints

```sql
SELECT name, setting, unit
FROM pg_settings
WHERE name IN (
    'wal_level',
    'wal_buffers',
    'max_wal_size',
    'min_wal_size',
    'checkpoint_timeout',
    'synchronous_commit',
    'archive_mode'
)
ORDER BY name;
```

Permite revisar los valores efectivos de parámetros relacionados con WAL y checkpoints. No se deben copiar valores de otra instalación sin analizar carga, almacenamiento, replicación y objetivos de recuperación.

### 6.8. Identificar archivos y ubicación de datos

```sql
SHOW data_directory;
SHOW config_file;
SHOW hba_file;
SHOW port;
```

Muestra las rutas efectivas del directorio de datos, archivos de configuración y puerto de la instancia a la que está conectada la sesión.

---

## 7. Enfoque profesional DBA

### 7.1. Comprender la cadena completa de una solicitud

Un DBA debe ser capaz de seguir mentalmente el recorrido de una operación:

1. La aplicación abre una conexión.
2. PostgreSQL autentica al cliente y crea un backend.
3. El backend analiza y planifica el SQL.
4. El executor solicita páginas de datos e índices.
5. Los buffers y la caché del sistema operativo pueden evitar lecturas físicas.
6. MVCC determina qué versiones de filas son visibles.
7. Si hay modificaciones, se generan WAL y páginas sucias.
8. El commit confirma la transacción de acuerdo con la configuración de durabilidad.
9. Los procesos auxiliares escriben páginas, ejecutan checkpoints y mantienen el sistema.
10. La recuperación y la replicación utilizan WAL cuando están configuradas.

Esta visión evita diagnosticar un problema mirando solamente la sentencia SQL o solamente el servidor.

### 7.2. Áreas que debe supervisar

| Área | Qué debe observar el DBA | Riesgos habituales |
|---|---|---|
| Conexiones | Cantidad de sesiones, estados, usuarios, aplicaciones y conexiones esperando. | Agotamiento de conexiones, exceso de backends, sesiones abandonadas. |
| CPU | Consumo por procesos y consultas; paralelismo. | Consultas costosas, concurrencia excesiva, planes ineficientes. |
| Memoria | `shared_buffers`, uso de `work_mem`, memoria del sistema operativo y presión global. | Intercambio a disco (swap), OOM, operaciones temporales excesivas. |
| I/O | Latencia, throughput, lecturas y escrituras, colas del almacenamiento. | Discos saturados, checkpoints intensivos, lecturas físicas lentas. |
| WAL | Generación, retención, archivado, retraso de réplicas y espacio libre. | Llenado del disco, archivado fallido, réplica atrasada. |
| Checkpoints | Frecuencia, duración y volumen de páginas escritas. | Picos de I/O y recuperación prolongada. |
| MVCC | Tuplas muertas, transacciones largas y edad de XID. | Bloat, vacuum atrasado, riesgo de wraparound. |
| Bloqueos | Sesiones bloqueadoras y bloqueadas, duración de transacciones. | Contención, latencia, deadlocks. |
| Estadísticas | Última ejecución de `ANALYZE`, cambios en tablas y calidad de estimaciones. | Planes de ejecución ineficientes. |
| Almacenamiento | Crecimiento de bases, tablas, índices, WAL y tablespaces. | Falta de espacio y caída del servicio. |
| Recuperación | Estado de backups, archivado WAL y pruebas de restauración. | Pérdida de datos o incumplimiento de RPO/RTO. |

### 7.3. Capacidad y conexiones

El modelo de procesos por conexión tiene consecuencias de capacidad:

- Cada conexión consume recursos.
- Un backend inactivo sigue ocupando recursos.
- Una consulta paralela puede crear procesos trabajadores adicionales.
- Aumentar `max_connections` incrementa ciertos recursos compartidos y potenciales consumidores de memoria.
- Un pooler puede reutilizar conexiones y controlar la cantidad de sesiones que llegan al servidor.

El DBA debe dimensionar conexiones a partir de la concurrencia real, el patrón de aplicación y los recursos disponibles, no del número máximo teórico de usuarios finales.

### 7.4. Gestión de memoria

No existe un único parámetro que represente toda la memoria utilizada por PostgreSQL.

El DBA debe considerar:

- Memoria compartida del servidor.
- Memoria privada de backends.
- Memoria para operaciones de ordenamiento y hash.
- Memoria de mantenimiento.
- Procesos auxiliares y extensiones.
- Caché del sistema operativo.
- Memoria requerida por el sistema operativo y otros servicios.

Una configuración segura para un servidor dedicado puede ser inadecuada en un servidor compartido. `work_mem` merece especial cuidado porque puede consumirse varias veces dentro de una consulta y por múltiples sesiones simultáneas.

### 7.5. Gestión de WAL, backups y recuperación

La arquitectura WAL es esencial para la continuidad del negocio.

El DBA debe entender la diferencia entre:

- **Backup lógico:** exportación de objetos y datos, por ejemplo con `pg_dump`.
- **Backup físico/base backup:** copia física consistente del cluster, por ejemplo con `pg_basebackup`.
- **Archivado WAL:** conservación de segmentos WAL para poder reproducir cambios posteriores al backup base.
- **PITR (Point-in-Time Recovery):** recuperación hasta un momento específico mediante backup base y secuencia continua de WAL.
- **Replicación:** mantenimiento de una o más copias de los cambios del servidor primario.

Un backup no se considera confiable solo porque el proceso terminó sin errores. Deben verificarse su integridad, disponibilidad, retención y capacidad de restauración mediante pruebas periódicas.

### 7.6. Autovacuum y salud de las tablas

El DBA debe vigilar:

- Si autovacuum está habilitado.
- Si los workers pueden atender la carga de mantenimiento.
- Si existen tablas con gran acumulación de tuplas muertas.
- Si transacciones largas impiden limpiar versiones antiguas.
- Si el archivado o las réplicas retienen recursos indirectamente.
- La edad de XID y los eventos de vacuum anti-wraparound.

Deshabilitar autovacuum globalmente sin una estrategia de mantenimiento alternativa puede poner en riesgo la estabilidad de la base de datos.

### 7.7. Diagnóstico basado en evidencias

La arquitectura permite relacionar síntomas con posibles causas:

- **Muchas sesiones esperando:** investigar bloqueos, I/O, recursos y consultas.
- **Alto uso de archivos temporales:** revisar operaciones de ordenamiento/hash, planes y `work_mem`.
- **Crecimiento acelerado de `pg_wal`:** revisar volumen de escritura, checkpoints, slots de replicación y archivado.
- **Consultas que empeoran con el tiempo:** revisar planes, estadísticas, crecimiento de tablas e índices y bloat.
- **Disco lleno:** identificar consumo en datos, WAL, temporales, logs, backups y tablespaces.
- **Recuperación lenta tras una caída:** revisar volumen de WAL desde el último checkpoint, almacenamiento y configuración de checkpoints.
- **Réplica atrasada:** revisar red, capacidad de escritura/lectura, WAL disponible, slots y carga de aplicación.

El DBA debe confirmar la causa con métricas, vistas estadísticas, logs y planes de ejecución antes de modificar parámetros.

### 7.8. Seguridad y operación

La arquitectura también determina límites de seguridad:

- El proceso servidor se ejecuta bajo una cuenta del sistema operativo; sus permisos deben estar restringidos.
- El directorio de datos debe tener permisos apropiados.
- `pg_hba.conf` controla qué conexiones pueden autenticarse y mediante qué método.
- `listen_addresses` y los firewalls limitan la exposición de red.
- Los roles de base de datos deben seguir el principio de privilegio mínimo.
- Las credenciales y certificados deben gestionarse de forma segura.
- Los logs deben permitir investigar eventos sin exponer información sensible innecesariamente.

---

## 8. Consideraciones técnicas

### 8.1. No confundir cluster de PostgreSQL con alta disponibilidad

Un cluster PostgreSQL puede contener varias bases de datos en una misma instancia. La alta disponibilidad requiere una arquitectura adicional, por ejemplo un servidor primario, uno o varios standby, replicación, detección de fallos y un mecanismo de failover.

### 8.2. No confundir `shared_buffers` con toda la caché

`shared_buffers` es la caché administrada por PostgreSQL. El sistema operativo también puede cachear bloques de archivos. Por ello, las métricas de lecturas de PostgreSQL y lecturas físicas del dispositivo no siempre coinciden.

### 8.3. `work_mem` no es un límite global por sesión

Una consulta puede ejecutar varias operaciones que consuman `work_mem`, y múltiples consultas pueden ejecutarse al mismo tiempo. El consumo total potencial puede ser varias veces el valor configurado.

### 8.4. WAL no es una copia de seguridad completa

WAL permite recuperar cambios, pero para reconstruir una base después de una pérdida de almacenamiento se necesita una copia base válida y la secuencia necesaria de WAL. Mantener solo WAL no sustituye una estrategia de backup.

### 8.5. Replicación no equivale a backup

Una réplica puede reproducir accidentalmente un `DROP TABLE`, un `DELETE` incorrecto o una corrupción lógica. El backup y la replicación resuelven problemas diferentes y deben coexistir.

### 8.6. MVCC requiere mantenimiento

La retención de versiones antiguas es parte del diseño de MVCC. Sin vacuum adecuado, pueden crecer tablas e índices, degradarse consultas y aumentar el riesgo relacionado con el wraparound de XID.

### 8.7. `VACUUM` no siempre reduce archivos

El vacuum normal permite reutilizar espacio internamente. No suele devolver inmediatamente el espacio al sistema operativo. La compactación física con `VACUUM FULL` tiene implicaciones de bloqueo, espacio y disponibilidad.

### 8.8. No manipular archivos internos

No se deben borrar, renombrar ni editar archivos dentro de `PGDATA` para resolver problemas de espacio o corrupción. Una intervención incorrecta puede impedir que el cluster arranque o provocar pérdida de datos.

### 8.9. Parámetros dependen de versión y carga

Los valores predeterminados no son recomendaciones universales. El ajuste debe basarse en versión, memoria, CPU, almacenamiento, concurrencia, tamaño de datos, patrón de consultas y objetivos de recuperación.

### 8.10. Diferencias frente a otros RDBMS

La arquitectura general de un RDBMS comparte conceptos como conexiones, transacciones, memoria, almacenamiento, índices y recuperación. Sin embargo, la implementación de PostgreSQL tiene particularidades:

- Modelo de procesos backend por conexión.
- MVCC basado en versiones de tuplas y snapshots.
- WAL en archivos dentro de `pg_wal`.
- `shared_buffers` como caché interna de páginas.
- Autovacuum como mantenimiento automático fundamental.
- Catálogos `pg_catalog` para metadatos internos.

No se deben trasladar directamente a PostgreSQL términos o supuestos operativos propios de Oracle Database, SQL Server o MySQL.

---

## 9. Resumen conceptual

La arquitectura de PostgreSQL se entiende relacionando procesos, memoria, ejecución SQL, almacenamiento y recuperación.

1. **Cliente-servidor:** las aplicaciones envían solicitudes mediante el protocolo PostgreSQL; el servidor administra los datos.
2. **Cluster e instancia:** una instancia administra un cluster de bases de datos ubicado en un directorio de datos.
3. **Procesos:** el proceso principal acepta conexiones y crea backends; otros procesos realizan tareas internas.
4. **Memoria:** `shared_buffers` mantiene páginas compartidas; cada proceso también utiliza memoria privada. `work_mem` se aplica por operación y requiere dimensionamiento cuidadoso.
5. **Ejecución SQL:** parser, análisis semántico, reescritura, planner y executor transforman una sentencia en operaciones concretas.
6. **Almacenamiento:** tablas e índices se organizan en relaciones, archivos, segmentos y páginas; TOAST permite gestionar valores grandes.
7. **WAL:** registra cambios antes de que las páginas de datos deban considerarse persistidas, permitiendo recuperación y soportando replicación.
8. **Checkpoints:** sincronizan páginas modificadas con los archivos de datos y establecen puntos de referencia para recuperación.
9. **MVCC:** conserva versiones de tuplas y utiliza snapshots para determinar qué datos ve cada transacción.
10. **VACUUM y autovacuum:** gestionan versiones antiguas, espacio reutilizable, estadísticas y prevención del wraparound.
11. **Catálogos:** guardan metadatos sobre bases, tablas, columnas, índices, roles y otros objetos.
12. **Responsabilidad DBA:** supervisar conexiones, CPU, memoria, I/O, WAL, checkpoints, vacuum, bloqueos, almacenamiento, seguridad y recuperación.

La idea central que debe conservar un DBA es que PostgreSQL no es simplemente un conjunto de tablas al que se envían consultas. Es un sistema coordinado de procesos y estructuras persistentes. Cada decisión de configuración o diseño puede repercutir en varias partes de la arquitectura: una consulta puede consumir memoria, provocar I/O, generar WAL, mantener bloqueos y retrasar tareas de mantenimiento. Comprender esas relaciones permite administrar el motor de forma confiable en producción.

---

## 10. Documentación oficial y referencias técnicas

La documentación oficial debe ser la referencia principal para validar comportamiento, parámetros y diferencias entre versiones.

### 10.1. Arquitectura e internals

- [PostgreSQL — Architectural Fundamentals](https://www.postgresql.org/docs/current/tutorial-arch.html)
- [PostgreSQL — Overview of PostgreSQL Internals](https://www.postgresql.org/docs/current/overview.html)
- [PostgreSQL — How Connections Are Established](https://www.postgresql.org/docs/current/connect-estab.html)
- [PostgreSQL — Parser Stage](https://www.postgresql.org/docs/current/parser-stage.html)
- [PostgreSQL — Planner/Optimizer](https://www.postgresql.org/docs/current/planner-optimizer.html)
- [PostgreSQL — Executor](https://www.postgresql.org/docs/current/executor.html)

### 10.2. Procesos y administración del servidor

- [PostgreSQL — Server Configuration](https://www.postgresql.org/docs/current/runtime-config.html)
- [PostgreSQL — Resource Consumption](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Connections and Authentication](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL — Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
- [PostgreSQL — The `pg_hba.conf` File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)

### 10.3. Almacenamiento físico

- [PostgreSQL — Database Physical Storage](https://www.postgresql.org/docs/current/storage.html)
- [PostgreSQL — Database File Layout](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [PostgreSQL — TOAST](https://www.postgresql.org/docs/current/storage-toast.html)
- [PostgreSQL — Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL — Tablespaces](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html)

### 10.4. Transacciones, MVCC y mantenimiento

- [PostgreSQL — Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)
- [PostgreSQL — Introduction to MVCC](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL — Vacuum Configuration](https://www.postgresql.org/docs/current/runtime-config-vacuum.html)

### 10.5. WAL, recuperación y replicación

- [PostgreSQL — Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL — WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html)
- [PostgreSQL — WAL Internals](https://www.postgresql.org/docs/current/wal-internals.html)
- [PostgreSQL — Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [PostgreSQL — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [PostgreSQL — Streaming Replication Protocol](https://www.postgresql.org/docs/current/protocol-replication.html)

### 10.6. Catálogos y monitoreo

- [PostgreSQL — System Catalogs](https://www.postgresql.org/docs/current/catalogs.html)
- [PostgreSQL — Monitoring Database Activity](https://www.postgresql.org/docs/current/monitoring.html)
- [PostgreSQL — The `pg_stat_activity` View](https://www.postgresql.org/docs/current/monitoring-stats.html)

### 10.7. Consultar documentación de una versión concreta

Para estudiar PostgreSQL 17, utilizar la documentación de esa versión en lugar de asumir que todo lo descrito en la documentación más reciente existe exactamente igual:

- [Documentación PostgreSQL 17](https://www.postgresql.org/docs/17/)
- [Documentación PostgreSQL 18](https://www.postgresql.org/docs/18/)
- [Documentación PostgreSQL 19](https://www.postgresql.org/docs/19/)

**Criterio profesional:** ante una duda sobre un parámetro, proceso, vista estadística o comportamiento interno, consultar primero la documentación correspondiente a la versión exacta que se administra y validar el valor efectivo en el servidor.

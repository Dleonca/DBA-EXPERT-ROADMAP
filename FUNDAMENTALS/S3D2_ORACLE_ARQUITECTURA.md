# Oracle Database: Arquitectura

**Módulo:** Fundamentos de bases de datos y arquitectura\
**Tema:** Oracle Database Architecture\
**Motor:** Oracle Database\
**Versión de referencia:** Oracle Database 19c (19.x)

> **Alcance de versiones:** el contenido utiliza Oracle Database 19c
> como referencia técnica. Oracle 19c admite bases de datos no
> contenedoras (non-CDB) y bases de datos contenedoras (CDB). Desde
> Oracle Database 21c, la arquitectura multitenant es la única
> arquitectura admitida para nuevas bases de datos. Los nombres y la
> disponibilidad de algunos procesos pueden variar según la versión, el
> sistema operativo, las opciones instaladas y la configuración.

------------------------------------------------------------------------

## 1. Introducción

La arquitectura de Oracle Database es el conjunto de estructuras de
memoria, procesos, archivos físicos y componentes lógicos que trabajan
coordinadamente para almacenar, procesar, proteger y recuperar
información.

Oracle está diseñado para proporcionar:

-   **Disponibilidad:** mantener el acceso a los datos y reducir las
    interrupciones del servicio.
-   **Integridad:** garantizar que las operaciones respeten las reglas y
    restricciones de los datos.
-   **Consistencia:** mantener la base de datos en un estado válido
    después de las transacciones.
-   **Rendimiento:** optimizar la ejecución de consultas y operaciones
    de modificación de datos.
-   **Recuperabilidad:** permitir la restauración de la información ante
    fallos.
-   **Concurrencia:** permitir que múltiples usuarios trabajen
    simultáneamente sobre la información.

Para administrar Oracle profesionalmente no es suficiente conocer SQL o
saber crear tablas. Un DBA debe comprender cómo Oracle recibe una
solicitud, procesa una sentencia, utiliza la memoria, accede a los
archivos físicos, registra los cambios y garantiza que la información
pueda recuperarse.

### 1.1. Concepto fundamental: Database e Instance

Uno de los conceptos más importantes de Oracle es que una **base de
datos (Database)** y una **instancia (Instance)** son elementos
diferentes, aunque trabajan conjuntamente.

  -----------------------------------------------------------------------
  Concepto                            Definición
  ----------------------------------- -----------------------------------
  Database                            Conjunto de archivos físicos que
                                      almacenan los datos y metadatos de
                                      la base de datos.

  Instance                            Conjunto de estructuras de memoria
                                      y procesos que permiten administrar
                                      y acceder a los archivos de la base
                                      de datos.
  -----------------------------------------------------------------------

La base de datos existe físicamente en almacenamiento persistente. La
instancia utiliza memoria RAM y procesos para gestionar esa información.

La instancia está formada principalmente por:

-   **SGA (System Global Area):** área de memoria compartida por los
    procesos de Oracle.
-   **Procesos en segundo plano:** procesos que realizan tareas de
    escritura, recuperación, limpieza y supervisión.
-   **Procesos servidores:** procesos que atienden las solicitudes de
    las aplicaciones cliente.
-   **PGA (Program Global Area):** memoria privada asociada a cada
    proceso Oracle.

La base de datos está formada por archivos como:

-   Data files.
-   Control files.
-   Online redo log files.

También existen archivos complementarios importantes para operación y
recuperación, como archived redo logs, archivos de parámetros, archivos
de contraseñas, archivos de diagnóstico y respaldos.

Una instancia puede estar iniciada sin que la base de datos esté
abierta. Los archivos físicos de una base de datos también pueden
existir aunque su instancia esté detenida.

### 1.2. Arquitectura general

La arquitectura puede estudiarse desde cuatro perspectivas relacionadas:

1.  **Memoria:** dónde se mantienen temporalmente los bloques de datos,
    las sentencias SQL compartidas y los registros de redo.
2.  **Procesos:** quién atiende las solicitudes y quién realiza las
    tareas internas.
3.  **Almacenamiento físico:** en qué archivos se conservan los datos y
    la información necesaria para recuperar la base.
4.  **Almacenamiento lógico:** cómo Oracle organiza el espacio mediante
    tablespaces, segmentos, extents y bloques.

La separación entre estas perspectivas permite diagnosticar problemas
sin confundir, por ejemplo, falta de espacio en un tablespace con
presión de memoria en la SGA.

------------------------------------------------------------------------

## 2. Fundamentos y conceptos

### 2.1. Arquitectura cliente-servidor

Oracle utiliza un modelo cliente-servidor.

-   **Cliente:** aplicación que solicita operaciones sobre la base de
    datos.
-   **Servidor:** entorno donde se ejecuta Oracle Database y se procesan
    las solicitudes.
-   **Oracle Net Services:** conjunto de componentes de comunicación que
    permite establecer conexiones de red entre clientes y servicios de
    base de datos.
-   **Listener:** proceso que recibe solicitudes iniciales de conexión y
    ayuda a dirigirlas al servicio correspondiente. El listener no
    ejecuta las consultas SQL; esa responsabilidad corresponde al
    proceso servidor.

Un cliente puede ser una aplicación empresarial, un servicio web, una
herramienta administrativa o una aplicación desarrollada en Java, Python
u otro lenguaje.

El cliente no necesita acceder directamente a los archivos físicos.
Envía solicitudes mediante el protocolo de Oracle Net. El servidor
autentica la conexión y ejecuta las operaciones autorizadas.

### 2.2. Conexión, sesión y proceso

Estos conceptos están relacionados, pero no significan lo mismo.

  -----------------------------------------------------------------------
  Concepto                            Descripción
  ----------------------------------- -----------------------------------
  Conexión                            Comunicación establecida entre un
                                      cliente y el servidor de base de
                                      datos.

  Sesión                              Estado lógico de una interacción
                                      autenticada con Oracle Database.

  Proceso cliente                     Proceso que ejecuta la aplicación
                                      que solicita servicios de la base
                                      de datos.

  Proceso servidor                    Proceso Oracle que atiende las
                                      solicitudes del cliente.
  -----------------------------------------------------------------------

Una sesión contiene información como la identidad del usuario,
privilegios, roles, parámetros de sesión, estado de la sesión y contexto
transaccional.

En una configuración de **servidor dedicado**, normalmente cada conexión
utiliza un proceso servidor dedicado durante su vida útil. En una
configuración de **servidor compartido**, varias sesiones pueden
utilizar un conjunto de procesos servidores compartidos mediante
dispatchers y colas de solicitudes.

La elección depende del patrón de conexiones, la carga, la memoria
disponible y la arquitectura de la aplicación. No debe suponerse que una
sesión equivale siempre a un proceso del sistema operativo.

### 2.3. Arquitectura de instancia y arquitectura de almacenamiento

**Arquitectura de instancia:**

-   SGA.
-   PGA.
-   Procesos cliente y servidor.
-   Procesos en segundo plano.

**Arquitectura de almacenamiento:**

-   Data files.
-   Control files.
-   Online redo log files.
-   Archived redo log files.
-   Tablespaces.
-   Segments.
-   Extents.
-   Data blocks.

La primera perspectiva explica cómo Oracle procesa las operaciones. La
segunda explica cómo organiza y conserva la información.

### 2.4. SQL y procesamiento de sentencias

Cuando una aplicación envía una sentencia SQL, Oracle debe determinar
qué significa, comprobar permisos, generar o reutilizar un plan de
ejecución y realizar el trabajo necesario.

En términos generales intervienen:

-   **Parse:** análisis sintáctico y semántico de la sentencia,
    resolución de objetos y comprobaciones de privilegios.
-   **Optimización:** selección de un plan de ejecución entre las
    alternativas disponibles, utilizando estadísticas y estimaciones de
    costos.
-   **Row source generation:** generación de los pasos ejecutables del
    plan.
-   **Execution:** ejecución del plan y acceso a los datos.
-   **Fetch:** entrega de filas al cliente cuando la operación devuelve
    resultados.

El optimizador basado en costos (Cost-Based Optimizer, CBO) utiliza
estadísticas sobre tablas, columnas, índices y otros objetos para
estimar cardinalidades y costos. Un plan eficiente depende de
estadísticas adecuadas, diseño correcto, índices pertinentes y
condiciones de ejecución.

No todas las sentencias siguen exactamente el mismo trabajo: una
sentencia DDL, una consulta, una operación DML y una llamada PL/SQL
tienen necesidades diferentes.

------------------------------------------------------------------------

## 3. Arquitectura y componentes

## 3.1. Estructuras de memoria

Oracle utiliza memoria para reducir operaciones de entrada/salida (I/O)
sobre almacenamiento y para coordinar el trabajo de sus procesos.

Las dos estructuras principales son:

-   **SGA (System Global Area):** memoria compartida de la instancia.
-   **PGA (Program Global Area):** memoria privada de un proceso Oracle.

### 3.1.1. SGA (System Global Area)

La SGA es un área de memoria compartida que contiene datos y estructuras
de control utilizados por los procesos de Oracle. Los procesos
servidores y los procesos en segundo plano acceden a componentes de la
SGA según sus responsabilidades.

Sus componentes principales son:

#### A. Database Buffer Cache

Es la caché de bloques de datos leídos desde los data files.

Cuando Oracle necesita un bloque, primero comprueba si está disponible
en el buffer cache. Si no está, debe leerlo desde el almacenamiento y
colocarlo en memoria.

Los bloques modificados en memoria se denominan **dirty buffers**. No se
escriben necesariamente al archivo de datos en el momento en que la
transacción confirma el cambio. El proceso DBWn escribe estos bloques
cuando corresponde, siguiendo las políticas internas de Oracle.

El buffer cache reduce I/O físico repetitivo y puede mejorar el
rendimiento de consultas y modificaciones.

#### B. Shared Pool

Almacena información compartida necesaria para ejecutar SQL y PL/SQL.
Sus componentes más relevantes incluyen:

-   **Library Cache:** contiene información de sentencias SQL y PL/SQL,
    cursores, planes y código ejecutable compartido.
-   **Data Dictionary Cache (Row Cache):** conserva en memoria
    información del diccionario de datos, como definiciones de objetos,
    usuarios y privilegios.
-   **Shared SQL Area:** contiene la representación compartida de
    sentencias SQL y sus planes de ejecución.
-   **PL/SQL Areas:** mantienen información relacionada con unidades de
    programa PL/SQL.

El objetivo es evitar análisis y carga repetidos cuando varias sesiones
ejecutan sentencias compatibles.

Las sentencias SQL con diferencias innecesarias en texto, literales o
formatos pueden dificultar la reutilización de cursores y aumentar el
trabajo de parse. El uso correcto de variables bind favorece la
reutilización cuando la semántica de las sentencias lo permite.

#### C. Redo Log Buffer

Es un área de memoria circular que almacena temporalmente entradas de
redo.

El **redo** registra información suficiente para reproducir cambios
realizados en la base de datos durante la recuperación. No debe
confundirse con una copia completa de cada fila modificada: es
información de registro de cambios que permite rehacer operaciones.

El proceso LGWR escribe el contenido del redo log buffer en los online
redo log files.

#### D. Large Pool

Área opcional de la SGA destinada a asignaciones de memoria que conviene
separar del Shared Pool. Puede utilizarse, según la configuración, para:

-   UGA en entornos de servidor compartido.
-   Buffers de ejecución paralela.
-   Buffers de backup y operaciones de I/O de RMAN.

Su uso puede reducir presión y fragmentación en el Shared Pool.

#### E. Java Pool

Memoria utilizada por Oracle JVM cuando se ejecuta Java dentro de la
base de datos.

Su necesidad depende de que se utilicen funcionalidades Java almacenadas
o ejecutadas en Oracle.

#### F. Streams Pool

Área relacionada con determinadas funcionalidades de captura,
propagación y consumo de flujos de datos. Su uso depende de las
características habilitadas en la instalación y versión.

#### G. Fixed SGA y otras áreas

La Fixed SGA contiene estructuras generales de control e información
interna de la instancia. También pueden existir áreas especializadas,
como la result cache, según la configuración.

No todas las áreas opcionales necesitan configurarse manualmente en
todos los entornos.

### 3.1.2. PGA (Program Global Area)

La PGA es memoria privada asociada a un proceso Oracle. No es un área
compartida por todos los procesos como la SGA.

Puede contener:

-   Información de control del proceso.
-   Estado de sesión, según el modelo de servidor.
-   Áreas privadas SQL.
-   Áreas de trabajo para operaciones de ordenamiento y hash.
-   Información utilizada durante la ejecución de sentencias.

Las **SQL Work Areas** son áreas de memoria usadas por operaciones como
sort, hash join, group by y bitmap merge. Si la memoria asignada no es
suficiente, algunas operaciones pueden utilizar espacio temporal en
disco, aumentando el I/O y el tiempo de ejecución.

Oracle puede administrar automáticamente parte de la memoria PGA
mediante parámetros como `PGA_AGGREGATE_TARGET` y `PGA_AGGREGATE_LIMIT`.

### 3.1.3. UGA (User Global Area)

La UGA almacena el estado de una sesión, por ejemplo información de
sesión y estado de cursores.

Su ubicación depende del modelo de conexión:

-   En servidor dedicado, la UGA se encuentra normalmente dentro de la
    PGA del proceso servidor.
-   En servidor compartido, la UGA se ubica en la SGA, normalmente en el
    Large Pool si está configurado, o en el Shared Pool.

Esta diferencia importa al analizar consumo de memoria y escalabilidad
de sesiones.

### 3.1.4. Gestión automática de memoria

Oracle dispone de mecanismos de gestión automática de memoria.
Dependiendo de la plataforma y configuración se pueden utilizar, entre
otros:

-   `MEMORY_TARGET` y `MEMORY_MAX_TARGET` para gestión automática de
    memoria de instancia (AMM).
-   `SGA_TARGET` y `SGA_MAX_SIZE` para gestión automática de componentes
    de SGA (ASMM).
-   `PGA_AGGREGATE_TARGET` para orientar la administración de memoria
    PGA.

Estos parámetros no deben combinarse arbitrariamente. La estrategia
depende del sistema operativo, la memoria disponible, el uso de
HugePages, las recomendaciones de plataforma y los requisitos de
producción.

------------------------------------------------------------------------

## 3.2. Procesos de Oracle

Un proceso es una unidad de ejecución que realiza una tarea. Oracle
utiliza procesos cliente, procesos servidores y procesos en segundo
plano.

### 3.2.1. Proceso cliente

Ejecuta la aplicación o herramienta que solicita operaciones a la base
de datos. Puede ejecutarse en el mismo servidor o en otro equipo.

### 3.2.2. Proceso servidor

Atiende las solicitudes del cliente. Entre sus responsabilidades se
encuentran:

-   Analizar y ejecutar sentencias SQL.
-   Ejecutar código PL/SQL.
-   Leer bloques desde data files hacia el buffer cache.
-   Acceder a estructuras de memoria compartida.
-   Devolver resultados al cliente.
-   Gestionar parte del trabajo transaccional de la sesión.

### 3.2.3. Procesos en segundo plano (Background Processes)

Son procesos internos que realizan tareas de mantenimiento y
coordinación. Algunos de los más importantes son:

  -----------------------------------------------------------------------
  Proceso                             Responsabilidad principal
  ----------------------------------- -----------------------------------
  DBWn (Database Writer)              Escribe bloques modificados del
                                      buffer cache a los data files.
                                      Puede haber varios escritores.

  LGWR (Log Writer)                   Escribe entradas del redo log
                                      buffer a los online redo logs.

  CKPT (Checkpoint)                   Coordina los checkpoints y
                                      actualiza información de checkpoint
                                      en los headers de data files y el
                                      control file; no escribe los
                                      bloques de datos.

  SMON (System Monitor)               Realiza tareas de recuperación de
                                      instancia y mantenimiento del
                                      sistema, según necesidad.

  PMON (Process Monitor)              Supervisa y limpia recursos
                                      asociados a procesos que terminan
                                      de forma anormal; algunas tareas se
                                      distribuyen entre procesos
                                      auxiliares.

  ARCn (Archiver)                     Copia online redo logs llenos a
                                      archivos archivados cuando la base
                                      opera en modo ARCHIVELOG y el
                                      archivado está habilitado.

  RECO (Recoverer)                    Resuelve fallos de transacciones
                                      distribuidas pendientes.

  MMON                                Ejecuta tareas de monitorización y
                                      captura de estadísticas de
                                      rendimiento.

  MMNL                                Apoya tareas de monitorización y
                                      escritura de información de
                                      estadísticas.

  LREG                                Registra servicios e información de
                                      la instancia con el listener de
                                      Oracle Net.

  RVWR                                Escribe información del Flashback
                                      Database en los flashback logs
                                      cuando esta funcionalidad está
                                      habilitada.
  -----------------------------------------------------------------------

Los procesos exactos y su actividad dependen de la configuración y de
las funcionalidades habilitadas. La nomenclatura `DBWn` representa una
familia de procesos, no necesariamente un único proceso.

#### DBWn y LGWR: diferencia crítica

Es habitual confundir las funciones de DBWn y LGWR:

-   **LGWR escribe redo:** registra los cambios para permitir la
    recuperación.
-   **DBWn escribe bloques de datos:** lleva bloques modificados desde
    el buffer cache hacia los data files.

El commit de una transacción no exige que DBWn haya escrito
inmediatamente todos los bloques modificados en los data files. La
durabilidad del commit se apoya en que LGWR haya escrito el redo
necesario al online redo log, conforme al comportamiento de commit
configurado.

### 3.2.4. Dedicated Server y Shared Server

**Dedicated Server:**

-   Una conexión utiliza un proceso servidor dedicado.
-   El proceso atiende las solicitudes de esa conexión.
-   La PGA corresponde al proceso servidor.
-   Es un modelo sencillo y habitual en aplicaciones empresariales.

**Shared Server:**

-   Varias sesiones comparten un conjunto de procesos servidores.
-   Los dispatchers reciben solicitudes y las colocan en colas.
-   Un shared server toma una solicitud, la procesa y devuelve la
    respuesta.
-   Puede reducir la cantidad de procesos servidores en escenarios con
    muchas sesiones y actividad intermitente.

Shared Server no es automáticamente más rápido ni apropiado para
cualquier aplicación. Debe evaluarse según el patrón de conexiones, el
uso de recursos y las características de las aplicaciones.

------------------------------------------------------------------------

## 3.3. Estructuras físicas de almacenamiento

Las estructuras físicas son archivos del sistema operativo o archivos
gestionados por Oracle que contienen datos y metadatos.

### 3.3.1. Data Files

Los data files almacenan físicamente los datos de la base de datos,
incluidos los segmentos de tablas, índices y otros objetos.

Características:

-   Cada data file pertenece a un tablespace.
-   Un tablespace puede contener uno o varios data files.
-   Los bloques de los segmentos se almacenan dentro de los data files.
-   Su tamaño y crecimiento deben administrarse para evitar falta de
    espacio.

Los data files no deben confundirse con las tablas: una tabla es un
objeto lógico que ocupa espacio dentro de segmentos, extents y bloques
almacenados en archivos físicos.

### 3.3.2. Control Files

El control file contiene información crítica sobre la estructura física
de la base de datos, por ejemplo:

-   Nombre e identificador de la base.
-   Información de los data files.
-   Información de los online redo logs.
-   Información de checkpoints.
-   Metadatos necesarios para montar y recuperar la base.

Oracle necesita el control file para montar la base de datos. Por su
importancia, se recomienda mantener copias multiplexadas en ubicaciones
de almacenamiento independientes, cuando la arquitectura lo permita.

La pérdida de todos los control files puede impedir el montaje normal de
la base de datos y exigir una recuperación especializada.

### 3.3.3. Online Redo Log Files

Los online redo logs almacenan los registros de redo generados por los
cambios de la base de datos.

Se organizan en **grupos de redo log**. Cada grupo contiene uno o varios
miembros, que son copias del mismo contenido lógico del grupo.

Oracle escribe secuencialmente en los grupos y realiza un **log switch**
cuando termina de utilizar un grupo y pasa al siguiente.

Los online redo logs son fundamentales para:

-   Recuperación ante fallos de instancia.
-   Recuperación de medios junto con backups y archived logs.
-   Garantizar la durabilidad de las transacciones confirmadas.

Multiplexar miembros en ubicaciones independientes reduce el riesgo de
perder un grupo completo por un fallo localizado de almacenamiento.

### 3.3.4. Archived Redo Log Files

Cuando la base está en modo `ARCHIVELOG`, Oracle puede archivar los
grupos de redo que dejan de estar activos.

Los archived redo logs permiten aplicar cambios posteriores a un backup
y son esenciales para estrategias de recuperación a un punto en el
tiempo (Point-in-Time Recovery, PITR).

El archivado no sustituye los backups. Un entorno recuperable necesita
una estrategia coherente de respaldos, retención de archived logs,
capacidad de almacenamiento y pruebas de restauración.

### 3.3.5. Temp Files

Los temp files almacenan datos temporales utilizados por operaciones que
requieren espacio temporal, por ejemplo:

-   Ordenamientos grandes.
-   Hash joins que exceden la memoria disponible.
-   Operaciones intermedias de consultas.
-   Determinadas operaciones de creación o mantenimiento de índices.

Los temp files pertenecen a temporary tablespaces. No son equivalentes a
los data files permanentes y su contenido no se administra como
información persistente de negocio.

### 3.3.6. Otros archivos importantes

-   **SPFILE:** archivo binario de parámetros de inicialización
    persistentes.
-   **PFILE:** archivo de parámetros de texto.
-   **Password file:** permite determinados mecanismos de autenticación
    administrativa remota.
-   **Archived logs:** registros archivados de redo.
-   **Backup pieces:** archivos generados por herramientas de backup,
    como RMAN.
-   **Trace files y alert log:** archivos de diagnóstico y eventos.

------------------------------------------------------------------------

## 3.4. Estructuras lógicas de almacenamiento

Oracle organiza el espacio lógico mediante una jerarquía de unidades.

**Tablespace → Segment → Extent → Data Block**

### 3.4.1. Data Block

Es la unidad lógica mínima de almacenamiento y de I/O de Oracle
Database.

Un bloque Oracle contiene información como:

-   Header del bloque.
-   Directorio de tablas.
-   Directorio de filas.
-   Espacio libre.
-   Datos de las filas.

El tamaño del bloque se define mediante `DB_BLOCK_SIZE` al crear la base
de datos. Los tamaños de bloque no estándar pueden habilitarse para
tablespaces específicos mediante la configuración correspondiente.

El tamaño del bloque Oracle no debe confundirse con el tamaño de bloque
del sistema operativo o del dispositivo de almacenamiento.

### 3.4.2. Extent

Un extent es un conjunto de bloques Oracle contiguos desde la
perspectiva lógica, asignados en una sola operación de espacio.

Cuando un segmento necesita más espacio, Oracle puede asignarle extents
adicionales.

### 3.4.3. Segment

Un segmento es un conjunto de extents que almacena un objeto o una
estructura que requiere espacio.

Ejemplos:

-   Segmento de tabla.
-   Segmento de índice.
-   Segmento de undo.
-   Segmento temporal.

Un segmento pertenece a un único tablespace, aunque sus extents pueden
ubicarse en diferentes data files de ese mismo tablespace.

### 3.4.4. Tablespace

Un tablespace es una unidad lógica de almacenamiento que agrupa
segmentos. Se relaciona con uno o varios data files o temp files, según
su tipo.

Tablespaces habituales:

  -----------------------------------------------------------------------
  Tablespace                          Propósito
  ----------------------------------- -----------------------------------
  SYSTEM                              Contiene el diccionario de datos y
                                      objetos fundamentales del sistema.

  SYSAUX                              Aloja componentes y repositorios
                                      auxiliares de Oracle.

  USERS                               Tablespace de usuarios, según
                                      configuración.

  TEMP                                Espacio temporal para operaciones
                                      que requieren almacenamiento
                                      temporal.

  UNDO                                Almacena información de undo para
                                      transacciones, consistencia de
                                      lectura y recuperación.
  -----------------------------------------------------------------------

`SYSTEM` y `SYSAUX` son tablespaces esenciales. En una base de datos
bien administrada, los datos de aplicación deben organizarse en
tablespaces apropiados, evitando colocar objetos de negocio
indiscriminadamente en `SYSTEM`.

### 3.4.5. Relación entre almacenamiento lógico y físico

La relación se puede representar así:

``` text
Base de datos Oracle
│
├── Data files
│   ├── Tablespace A
│   │   ├── Segmento de tabla
│   │   │   ├── Extent 1
│   │   │   │   ├── Bloque 1
│   │   │   │   └── Bloque 2
│   │   │   └── Extent 2
│   │   └── Segmento de índice
│   │
│   └── Tablespace B
│       └── Segmento de otra tabla
│
├── Control files
└── Online redo log files
```

El esquema es conceptual: los data files son archivos físicos asociados
a tablespaces; los segmentos, extents y bloques son estructuras lógicas
administradas dentro de esos archivos.

------------------------------------------------------------------------

## 3.5. Arquitectura multitenant: CDB y PDB

Desde Oracle Database 12c se introdujo la arquitectura multitenant. En
Oracle Database 19c, una base puede desplegarse como CDB o como non-CDB,
aunque la arquitectura multitenant es la base de las nuevas
implementaciones modernas. A partir de Oracle Database 21c, la
arquitectura non-CDB dejó de estar admitida.

### 3.5.1. CDB (Container Database)

Una **Container Database** es una base de datos contenedora que agrupa
uno o más contenedores.

Una CDB tiene:

-   Un contenedor raíz llamado `CDB$ROOT`.
-   Un contenedor plantilla llamado `PDB$SEED`.
-   Cero o más PDB creadas por el usuario.

La CDB comparte la instancia y varios componentes físicos, mientras
mantiene separación lógica entre sus PDB.

### 3.5.2. CDB\$ROOT

Es el contenedor raíz de la CDB.

Contiene:

-   Metadatos del sistema necesarios para administrar la CDB.
-   Usuarios y roles comunes.
-   Información compartida de la arquitectura multitenant.

No es el lugar destinado a almacenar los datos de negocio de las
aplicaciones.

### 3.5.3. PDB\$SEED

Es una PDB plantilla suministrada por Oracle. Se utiliza como base para
crear nuevas PDB.

No se administra como una PDB de aplicación ordinaria ni se modifica
libremente.

### 3.5.4. PDB (Pluggable Database)

Una PDB es una colección portable de esquemas, objetos y estructuras
relacionadas que se presenta a las aplicaciones como una base de datos
independiente.

Cada PDB dispone de sus propios objetos y diccionario de datos lógico.
Sus datos se almacenan en data files asociados a sus tablespaces.

Ventajas:

-   Consolidación de múltiples aplicaciones en una CDB.
-   Separación lógica de aplicaciones y usuarios.
-   Aprovisionamiento y clonación de bases de aplicación.
-   Posibilidad de mover PDB entre CDB compatibles.
-   Administración diferenciada entre el nivel CDB y PDB.

La PDB no tiene una instancia independiente en el mismo sentido que una
base non-CDB tradicional: utiliza la instancia de la CDB que la
contiene.

### 3.5.5. Usuarios comunes y locales

-   **Common user:** usuario cuya identidad existe en el root y, según
    las reglas de creación y visibilidad, en los contenedores de la CDB.
    Su nombre suele comenzar con el prefijo configurado para usuarios
    comunes, normalmente `C##`.
-   **Local user:** usuario definido dentro de una PDB y limitado a ese
    contenedor.

Los privilegios pueden concederse de forma común o local. La
administración debe respetar el alcance del usuario y el contenedor
actual.

### 3.5.6. Servicios y conexión a PDB

Las aplicaciones normalmente se conectan a una PDB mediante un servicio
de base de datos. El servicio permite dirigir la conexión al contenedor
correcto.

Una conexión exitosa a la CDB no implica que la sesión esté conectada a
la PDB que contiene los datos de la aplicación. El DBA debe verificar el
servicio y el contenedor actual antes de ejecutar operaciones
administrativas.

------------------------------------------------------------------------

## 4. Funcionamiento interno

## 4.1. Secuencia general de una consulta

Cuando una aplicación ejecuta una consulta, Oracle realiza una serie de
operaciones coordinadas.

Ejemplo conceptual:

``` sql
SELECT employee_id, first_name, salary
FROM employees
WHERE department_id = 10;
```

Flujo general:

1.  **Solicitud del cliente:** la aplicación envía la sentencia SQL al
    servicio de Oracle.
2.  **Recepción:** Oracle Net y el proceso servidor correspondiente
    reciben la solicitud.
3.  **Parse:** Oracle comprueba la sintaxis, resuelve nombres de objetos
    y verifica privilegios.
4.  **Shared Pool:** Oracle busca si existe una sentencia compatible y
    un cursor reutilizable en la Library Cache.
5.  **Optimización:** si es necesario, el optimizador determina un plan
    de ejecución usando estadísticas y estimaciones de costos.
6.  **Ejecución:** el proceso servidor ejecuta el plan.
7.  **Acceso a bloques:** Oracle busca los bloques en el Database Buffer
    Cache.
8.  **Lectura física:** si los bloques necesarios no están en memoria,
    Oracle los lee desde los data files.
9.  **Filtrado y proyección:** se aplican las condiciones y se
    seleccionan las columnas solicitadas.
10. **Entrega:** las filas resultantes se devuelven al cliente.

Una consulta puede utilizar índices, particiones, operaciones paralelas
u otras técnicas, según el plan elegido. No toda consulta requiere leer
la tabla completa.

### 4.2. Funcionamiento de una operación DML

Las operaciones DML (Data Manipulation Language) incluyen `INSERT`,
`UPDATE` y `DELETE`.

Ejemplo conceptual:

``` sql
UPDATE employees
SET salary = salary * 1.05
WHERE department_id = 10;
```

Flujo simplificado:

1.  El cliente envía la sentencia.
2.  El proceso servidor analiza y valida la operación.
3.  Oracle localiza los bloques afectados.
4.  Los bloques necesarios se encuentran en el buffer cache o se leen
    desde los data files.
5.  Oracle genera información de undo para permitir revertir la
    operación y mantener consistencia de lectura.
6.  Oracle genera entradas de redo que describen los cambios necesarios
    para recuperación.
7.  Los bloques de datos se modifican en memoria y quedan marcados como
    dirty buffers.
8.  La transacción permanece abierta hasta que se confirma con `COMMIT`
    o se revierte con `ROLLBACK`.
9.  Cuando se confirma, LGWR escribe el redo necesario en los online
    redo logs conforme a la política de commit.
10. DBWn escribe posteriormente los bloques modificados a los data
    files, de acuerdo con los mecanismos internos de escritura.

El punto esencial es que el commit no obliga a que todos los bloques
modificados se escriban inmediatamente en los data files. La durabilidad
se garantiza mediante el redo confirmado en almacenamiento persistente,
de acuerdo con la configuración de commit.

### 4.3. Undo: reversión y consistencia de lectura

**Undo** es la información que Oracle conserva para describir cómo
revertir cambios realizados por una transacción.

Se utiliza principalmente para:

-   Ejecutar `ROLLBACK`.
-   Proporcionar consistencia de lectura.
-   Facilitar determinadas operaciones de Flashback.
-   Apoyar la recuperación de transacciones.

Cuando una sesión consulta datos mientras otra sesión los modifica,
Oracle puede utilizar información de undo para reconstruir una versión
consistente de los bloques, correspondiente al instante lógico requerido
por la consulta.

Esto permite que las consultas normalmente no tengan que esperar a que
otras transacciones terminen para obtener una vista consistente de los
datos.

Si la información de undo necesaria ya fue sobrescrita, una consulta de
larga duración puede fallar con errores como
`ORA-01555: snapshot too old`.

### 4.4. Redo: registro de cambios

Redo permite rehacer cambios durante la recuperación.

El redo se genera para cambios realizados en la base de datos, incluidos
cambios relacionados con estructuras y operaciones internas. No debe
interpretarse como una copia de seguridad ni como un registro de
auditoría funcional de cada acción de usuario.

El flujo básico es:

1.  Un proceso genera cambios.
2.  Oracle produce las entradas de redo correspondientes.
3.  Las entradas se colocan en el redo log buffer.
4.  LGWR escribe el redo en los online redo logs.
5.  Cuando un grupo se llena, Oracle realiza un log switch.
6.  En modo ARCHIVELOG, ARCn u otro mecanismo de archivado copia el
    grupo lleno a un archived redo log.

### 4.5. COMMIT y durabilidad

Una transacción es una unidad lógica de trabajo. El `COMMIT` confirma
los cambios de la transacción.

En el comportamiento predeterminado de commit síncrono, Oracle no
devuelve el éxito del commit hasta que LGWR haya escrito el redo
necesario al online redo log.

Esto permite que, ante una caída de instancia inmediatamente posterior,
Oracle pueda recuperar los cambios confirmados aplicando redo.

Oracle ofrece opciones de configuración de commit que pueden modificar
el comportamiento de espera. Las opciones asíncronas reducen latencia en
ciertos escenarios, pero pueden alterar las garantías de durabilidad
percibidas por la aplicación ante una falla. Su uso debe ser una
decisión deliberada y documentada.

### 4.6. Checkpoint

Un checkpoint marca un punto de referencia para la recuperación y
coordina la actualización de información asociada a los archivos de
datos.

Durante un checkpoint:

-   Oracle identifica el avance del checkpoint.
-   CKPT actualiza los headers de los data files y el control file con
    información de checkpoint.
-   DBWn escribe los dirty buffers correspondientes según el trabajo
    coordinado.

Un checkpoint no significa que todos los bloques de la base estén
necesariamente escritos de forma instantánea ni sustituye el redo.

Su frecuencia y comportamiento afectan el tiempo de recuperación de
instancia y la carga de I/O.

### 4.7. Recuperación de instancia

Si la instancia termina inesperadamente, por ejemplo por una falla del
servidor, la base puede requerir recuperación al abrirse nuevamente.

Oracle utiliza información de redo para:

-   **Roll forward:** reaplicar cambios registrados en redo que todavía
    no estaban reflejados en los data files.
-   **Roll back:** deshacer los efectos de transacciones que no llegaron
    a confirmarse.

El proceso de recuperación garantiza que las transacciones confirmadas
se conserven y que las transacciones incompletas no queden aplicadas
como operaciones confirmadas.

SMON participa en la recuperación de instancia, mientras otros procesos
y mecanismos internos colaboran en la operación.

### 4.8. Inicio de la instancia y apertura de la base de datos

El inicio de Oracle se realiza por etapas.

  -----------------------------------------------------------------------
  Estado                              Qué ocurre
  ----------------------------------- -----------------------------------
  SHUTDOWN                            La instancia no está iniciada.

  NOMOUNT                             Se leen parámetros, se asigna
                                      memoria y se inician procesos en
                                      segundo plano.

  MOUNT                               Se abre el control file y Oracle
                                      identifica la estructura de la base
                                      de datos.

  OPEN                                Se abren los data files y online
                                      redo logs; la base queda disponible
                                      según su modo de apertura.
  -----------------------------------------------------------------------

#### NOMOUNT

Oracle lee el archivo de parámetros (PFILE o SPFILE), asigna la SGA e
inicia los procesos en segundo plano.

En esta etapa todavía no se ha abierto el control file.

#### MOUNT

Oracle abre el control file. Con esta información conoce la estructura
física de la base, como la ubicación de los data files y redo logs.

Esta etapa permite realizar determinadas tareas administrativas sin
abrir la base a los usuarios.

#### OPEN

Oracle abre los data files y online redo logs. Comprueba la consistencia
necesaria y, cuando corresponde, realiza recuperación de instancia.

Después de abrirse, la base puede aceptar conexiones y operaciones de
acuerdo con su modo de apertura y los servicios disponibles.

### 4.9. Cierre de la base de datos

El cierre implica coordinar el trabajo de las sesiones, finalizar
operaciones y cerrar los archivos de la base.

Oracle dispone de diferentes modos de shutdown, con comportamientos
distintos respecto a nuevas conexiones, transacciones activas y espera
de sesiones.

El cierre ordenado permite que Oracle complete las tareas necesarias
antes de detener la instancia. Un cierre abrupto puede requerir
recuperación de instancia durante el siguiente inicio.

------------------------------------------------------------------------

## 5. Conceptos técnicos importantes

### 5.1. Diccionario de datos

El **Data Dictionary** es un conjunto de tablas y vistas que almacena
metadatos sobre la base de datos.

Contiene información sobre:

-   Usuarios y privilegios.
-   Tablas, vistas e índices.
-   Constraints.
-   Tablespaces y data files.
-   Procedimientos y paquetes.
-   Objetos y dependencias.
-   Información de almacenamiento y administración.

Las vistas del diccionario suelen clasificarse por prefijo:

  -----------------------------------------------------------------------
  Prefijo                             Alcance
  ----------------------------------- -----------------------------------
  USER\_                              Objetos y metadatos accesibles o
                                      pertenecientes al usuario actual,
                                      según la vista.

  ALL\_                               Objetos a los que el usuario tiene
                                      acceso.

  DBA\_                               Información administrativa amplia,
                                      normalmente requiere privilegios
                                      adecuados.

  V\$                                 Vistas dinámicas de rendimiento e
                                      información de la instancia.

  GV\$                                Vistas dinámicas globales,
                                      especialmente relevantes en
                                      entornos RAC.
  -----------------------------------------------------------------------

El diccionario es fundamental para la administración porque permite
consultar la estructura y el estado de la base sin inspeccionar
directamente los archivos físicos.

### 5.2. Vistas dinámicas de rendimiento

Las vistas dinámicas, comúnmente conocidas como `V$`, exponen
información sobre el estado y la actividad de Oracle.

Ejemplos:

-   `V$INSTANCE`: información de la instancia.
-   `V$DATABASE`: información general de la base de datos.
-   `V$PROCESS`: procesos Oracle.
-   `V$SESSION`: sesiones conectadas.
-   `V$SGA`: información de la SGA.
-   `V$SGASTAT`: estadísticas de componentes de la SGA.
-   `V$PGASTAT`: estadísticas de PGA.
-   `V$DATAFILE`: información de data files.
-   `V$CONTROLFILE`: información de control files.
-   `V$LOG`: grupos de redo log.
-   `V$LOGFILE`: miembros de redo log.
-   `V$TABLESPACE`: tablespaces.
-   `V$UNDOSTAT`: estadísticas de uso de undo.

En entornos multitenant existen vistas `CDB_` y columnas como `CON_ID`
para identificar el contenedor al que corresponde la información.

### 5.3. Parámetros de inicialización

Los parámetros de inicialización controlan características de la
instancia y de la base de datos.

Pueden definirse en:

-   **PFILE:** archivo de texto.
-   **SPFILE:** archivo binario administrado por Oracle.

Ejemplos de parámetros:

  -----------------------------------------------------------------------
  Parámetro                           Propósito
  ----------------------------------- -----------------------------------
  `DB_NAME`                           Nombre de la base de datos.

  `DB_UNIQUE_NAME`                    Identificador único de la base en
                                      determinados entornos y
                                      configuraciones.

  `CONTROL_FILES`                     Ubicaciones de los control files.

  `DB_BLOCK_SIZE`                     Tamaño de bloque estándar de la
                                      base.

  `SGA_TARGET`                        Objetivo de memoria para gestión
                                      automática de SGA.

  `PGA_AGGREGATE_TARGET`              Objetivo de memoria PGA agregada.

  `PROCESSES`                         Límite de procesos de usuario y
                                      Oracle, sujeto a las reglas de la
                                      versión.

  `UNDO_TABLESPACE`                   Tablespace utilizado para undo.

  `DB_RECOVERY_FILE_DEST`             Ubicación de la Fast Recovery Area.

  `DB_RECOVERY_FILE_DEST_SIZE`        Límite de espacio configurado para
                                      la Fast Recovery Area.
  -----------------------------------------------------------------------

Los cambios de parámetros pueden ser dinámicos o requerir reinicio,
según el parámetro y su alcance. El DBA debe revisar la documentación
específica antes de modificar parámetros en producción.

### 5.4. Fast Recovery Area (FRA)

La **Fast Recovery Area** es un área de almacenamiento administrada por
Oracle para archivos relacionados con recuperación.

Puede contener:

-   Backups de RMAN.
-   Archived redo logs.
-   Flashback logs.
-   Copias de control files y otros archivos de recuperación, según
    configuración.

La FRA facilita la administración de espacio de recuperación, pero
necesita dimensionamiento, monitorización y políticas de retención. Si
se llena, puede detener el archivado y provocar interrupciones en la
operación de la base.

### 5.5. ARCHIVELOG y NOARCHIVELOG

Oracle puede funcionar en dos modos principales:

-   **ARCHIVELOG:** permite archivar redo logs llenos. Es el modo
    habitual en bases empresariales que requieren recuperación avanzada
    y backups en línea.
-   **NOARCHIVELOG:** no conserva copias archivadas de los grupos de
    redo reutilizados. Limita las posibilidades de recuperación.

ARCHIVELOG no garantiza por sí solo que la base sea recuperable. Se
requieren backups válidos, archived logs disponibles, control de
retención y pruebas de restauración.

### 5.6. RAC: Real Application Clusters

Oracle RAC es una arquitectura en la que varias instancias Oracle en
diferentes nodos acceden a una misma base de datos compartida, con
infraestructura de cluster y coordinación entre instancias.

Características relevantes:

-   Cada nodo ejecuta una instancia.
-   Las instancias acceden a los mismos archivos de base de datos.
-   Oracle Clusterware administra recursos del cluster.
-   Cache Fusion coordina la transferencia de bloques entre instancias
    mediante la interconexión del cluster.
-   Permite escalabilidad y alta disponibilidad, según diseño y
    configuración.

RAC no es lo mismo que Data Guard. RAC protege principalmente frente a
determinados fallos de instancia o nodo y permite operar con múltiples
instancias; Data Guard mantiene bases standby para protección ante
fallos y recuperación ante desastres.

### 5.7. Oracle Data Guard

Data Guard permite mantener una o más bases standby asociadas a una base
primaria.

Su propósito principal es la protección de datos y la continuidad del
negocio frente a fallos del sitio primario.

Conceptos importantes:

-   **Primary database:** base que recibe las operaciones principales.
-   **Standby database:** base que recibe y aplica redo de la primaria.
-   **Redo transport:** envío de redo desde primaria a standby.
-   **Redo apply:** aplicación del redo recibido.
-   **Switchover:** cambio planificado de roles entre primaria y
    standby.
-   **Failover:** cambio de rol ante una falla de la primaria, siguiendo
    la estrategia de recuperación.

Data Guard complementa los backups; no los reemplaza.

### 5.8. RMAN

**Recovery Manager (RMAN)** es la herramienta de Oracle para realizar
backups, restauraciones y recuperación.

Permite administrar:

-   Backups completos e incrementales.
-   Backups de data files y control files.
-   Archived redo logs.
-   Validación de backups.
-   Restauración y recuperación.
-   Catálogo de recuperación, cuando se utiliza.

Un backup solo es útil si puede restaurarse y recuperarse. La validación
periódica y las pruebas de recuperación forman parte de las
responsabilidades del DBA.

------------------------------------------------------------------------

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ejemplos de consulta y observación de la
arquitectura. Se incluyen para relacionar los conceptos con las vistas
de Oracle; no constituyen un laboratorio ni una guía de ejecución.

### 6.1. Identificar la base de datos y si es CDB

``` sql
SELECT
    name,
    dbid,
    cdb,
    open_mode
FROM
    v$database;
```

Representa:

-   `NAME`: nombre de la base de datos.
-   `DBID`: identificador numérico de la base.
-   `CDB`: indica si la base utiliza arquitectura multitenant.
-   `OPEN_MODE`: modo de apertura de la base.

### 6.2. Consultar información de la instancia

``` sql
SELECT
    instance_name,
    host_name,
    version,
    status,
    startup_time
FROM
    v$instance;
```

Permite observar la identidad de la instancia, el servidor donde se
ejecuta, la versión, su estado y el momento de inicio.

### 6.3. Consultar sesiones

``` sql
SELECT
    sid,
    serial#,
    username,
    status,
    machine,
    program
FROM
    v$session
WHERE
    username IS NOT NULL;
```

Permite observar sesiones de usuario y relacionarlas con aplicaciones,
equipos y estados de conexión.

### 6.4. Consultar procesos Oracle

``` sql
SELECT
    spid,
    program,
    pname
FROM
    v$process;
```

Permite relacionar procesos Oracle con identificadores del sistema
operativo y nombres de procesos internos cuando la información está
disponible.

### 6.5. Consultar componentes de SGA

``` sql
SELECT
    component,
    current_size,
    min_size,
    max_size
FROM
    v$sga_dynamic_components
ORDER BY
    component;
```

Permite observar tamaños actuales y límites de componentes dinámicos de
la SGA.

### 6.6. Consultar estadísticas de PGA

``` sql
SELECT
    name,
    value,
    unit
FROM
    v$pgastat
ORDER BY
    name;
```

Muestra estadísticas agregadas relacionadas con la PGA, útiles para
analizar el consumo de memoria privada.

### 6.7. Consultar data files

``` sql
SELECT
    file_id,
    file_name,
    tablespace_name,
    bytes / 1024 / 1024 AS size_mb,
    autoextensible
FROM
    dba_data_files
ORDER BY
    tablespace_name,
    file_id;
```

Relaciona los archivos físicos con los tablespaces y permite observar el
tamaño y la configuración de autoextensión.

### 6.8. Consultar tablespaces

``` sql
SELECT
    tablespace_name,
    block_size,
    status,
    contents,
    logging
FROM
    dba_tablespaces
ORDER BY
    tablespace_name;
```

Muestra características lógicas de los tablespaces, como tamaño de
bloque, estado y tipo de contenido.

### 6.9. Consultar grupos y miembros de redo

``` sql
SELECT
    l.group#,
    l.sequence#,
    l.status,
    lf.member
FROM
    v$log l
JOIN
    v$logfile lf
ON
    l.group# = lf.group#
ORDER BY
    l.group#;
```

Relaciona grupos de redo con sus miembros físicos. Permite comprender la
estructura de multiplexación de redo logs.

### 6.10. Consultar contenedores de una CDB

``` sql
SELECT
    name,
    con_id,
    open_mode
FROM
    v$containers
ORDER BY
    con_id;
```

Muestra los contenedores de una CDB, incluyendo el root, el seed y las
PDB existentes.

### 6.11. Identificar el contenedor actual

``` sql
SELECT
    sys_context('USERENV', 'CON_NAME') AS container_name,
    sys_context('USERENV', 'CON_ID') AS container_id
FROM
    dual;
```

Permite identificar el contenedor en el que se encuentra la sesión
actual. Es especialmente importante antes de realizar tareas
administrativas en una CDB.

------------------------------------------------------------------------

## 7. Enfoque profesional DBA

Un DBA profesional debe comprender la arquitectura como un sistema
integrado. Los problemas de rendimiento, disponibilidad y recuperación
rara vez pertenecen a un único componente aislado.

### 7.1. Administración de memoria

El DBA debe:

-   Comprender la diferencia entre SGA y PGA.
-   Supervisar el uso del buffer cache y Shared Pool.
-   Analizar presión de memoria y operaciones que utilizan espacio
    temporal.
-   Dimensionar memoria considerando carga, concurrencia y recursos del
    sistema operativo.
-   Evitar cambios arbitrarios en parámetros de memoria.
-   Correlacionar estadísticas de memoria con síntomas de rendimiento.

Una SGA grande no garantiza por sí sola un buen rendimiento. Una
configuración incorrecta puede desperdiciar memoria o perjudicar otros
procesos del servidor.

### 7.2. Supervisión de procesos y sesiones

El DBA debe conocer:

-   Cantidad y estado de sesiones.
-   Procesos servidores y procesos en segundo plano.
-   Sesiones inactivas y activas.
-   Sesiones bloqueadoras y bloqueadas.
-   Consumo de recursos por sesión.
-   Conexiones y servicios utilizados por las aplicaciones.

Una cantidad excesiva de conexiones puede consumir recursos incluso si
muchas sesiones están inactivas. Los pools de conexiones de las
aplicaciones deben diseñarse y dimensionarse adecuadamente.

### 7.3. Administración de almacenamiento

Es responsabilidad del DBA:

-   Vigilar el crecimiento de data files.
-   Controlar el espacio libre de tablespaces.
-   Definir políticas de autoextensión y límites de crecimiento.
-   Separar adecuadamente datos, índices, undo y temporales cuando el
    diseño lo requiera.
-   Supervisar el crecimiento de segmentos.
-   Evitar que los tablespaces críticos alcancen condiciones de falta de
    espacio.
-   Coordinar capacidad de almacenamiento con el equipo de
    infraestructura.

Debe diferenciarse el espacio libre dentro de un data file del espacio
disponible en el dispositivo físico que lo contiene.

### 7.4. Administración de redo y undo

El DBA debe supervisar:

-   Frecuencia de log switches.
-   Tamaño y cantidad de grupos de redo.
-   Multiplexación y ubicación de miembros.
-   Rendimiento de escritura de redo.
-   Destinos y espacio de archived logs.
-   Uso y retención de undo.
-   Errores de archivado.
-   Capacidad de la FRA.

Una tasa elevada de generación de redo puede relacionarse con cargas de
escritura, operaciones masivas, índices, cambios de configuración o
patrones transaccionales. Debe analizarse el origen antes de modificar
el tamaño de redo logs.

### 7.5. Recuperación y continuidad del negocio

El DBA debe diseñar y mantener una estrategia que defina:

-   Frecuencia y tipo de backups.
-   Retención de respaldos y archived logs.
-   Ubicación de copias y protección frente a fallos del almacenamiento.
-   Objetivo de punto de recuperación (**RPO**): cantidad máxima de
    pérdida de datos aceptable, medida en tiempo.
-   Objetivo de tiempo de recuperación (**RTO**): tiempo objetivo para
    restablecer el servicio.
-   Procedimientos de restauración y recuperación.
-   Pruebas periódicas de recuperación.
-   Uso de Data Guard u otras tecnologías cuando los requisitos lo
    justifiquen.

La existencia de archivos de backup no demuestra que el servicio pueda
recuperarse. La prueba de restauración es la evidencia operativa de que
la estrategia funciona.

### 7.6. Administración multitenant

En una CDB el DBA debe distinguir responsabilidades de administración:

-   **CDBA:** administra la base contenedora y sus componentes globales.
-   **PDB administrator:** administra los objetos y recursos permitidos
    dentro de una PDB.

Debe controlar:

-   Estado de apertura de cada PDB.
-   Servicios asociados.
-   Usuarios comunes y locales.
-   Privilegios comunes y locales.
-   Espacio y crecimiento por PDB.
-   Parámetros modificables a nivel de PDB.
-   Consumo de recursos y aislamiento.

La consolidación permite aprovechar recursos compartidos, pero también
significa que una falla o presión de recursos en la CDB puede afectar a
varias PDB.

### 7.7. Diagnóstico y rendimiento

El DBA debe interpretar la arquitectura junto con métricas y evidencias.

Herramientas y fuentes de diagnóstico habituales:

-   Alert log.
-   Trace files.
-   Vistas `V$` y `GV$`.
-   Automatic Workload Repository (AWR), sujeto a licenciamiento.
-   Automatic Database Diagnostic Monitor (ADDM), sujeto a
    licenciamiento.
-   Active Session History (ASH), sujeto a licenciamiento.
-   Automatic Workload Repository reports.
-   SQL Trace y TKPROF.
-   RMAN para validación y recuperación.

**Importante sobre licenciamiento:** AWR, ADDM y ASH, así como
determinadas funcionalidades de diagnóstico y tuning, pueden requerir
Oracle Diagnostics Pack o Tuning Pack. Su uso debe validarse contra el
contrato y la edición/licencia instalada. No debe asumirse que una vista
o herramienta disponible técnicamente está autorizada por la licencia
contratada.

------------------------------------------------------------------------

## 8. Consideraciones técnicas

### 8.1. Instancia no es lo mismo que base de datos

Una instancia es memoria y procesos; una base de datos es un conjunto de
archivos. Esta distinción es necesaria para comprender startup,
shutdown, mount, open y recuperación.

### 8.2. Commit no equivale a escritura inmediata de data files

El commit se apoya en la persistencia del redo necesario. DBWn escribe
bloques de datos posteriormente. Confundir ambas operaciones lleva a
diagnósticos incorrectos sobre durabilidad.

### 8.3. Redo y undo tienen propósitos diferentes

  -----------------------------------------------------------------------
  Característica          Redo                    Undo
  ----------------------- ----------------------- -----------------------
  Propósito               Rehacer cambios durante Revertir cambios y
                          recuperación.           reconstruir versiones
                                                  consistentes.

  Uso principal           Recuperación y          Rollback y consistencia
                          durabilidad.            de lectura.

  Almacenamiento          Redo log buffer y       Undo tablespace.
                          online/archived redo    
                          logs.                   

  Proceso relacionado     LGWR y ARCn.            Gestión transaccional y
                                                  mecanismos de
                                                  consistencia.
  -----------------------------------------------------------------------

No son mecanismos intercambiables. Ambos son necesarios para el
funcionamiento transaccional y la recuperación.

### 8.4. ARCHIVELOG no reemplaza los backups

ARCHIVELOG conserva redo archivado, pero sin backups utilizables no se
dispone necesariamente de una base desde la cual recuperar. La
estrategia debe integrar backups, archived logs, control files,
parámetros y procedimientos probados.

### 8.5. Un tablespace no es un data file

El tablespace es una unidad lógica. El data file es un archivo físico
que lo soporta. Un tablespace puede tener varios data files y un data
file pertenece a un solo tablespace.

### 8.6. CDB y PDB comparten recursos de instancia

Una PDB ofrece aislamiento lógico, pero no equivale a una instancia
independiente. Varias PDB comparten la instancia y recursos como SGA y
procesos de la CDB.

### 8.7. La configuración depende del entorno

Los valores óptimos de memoria, procesos, redo, undo, número de data
files y parámetros de I/O dependen de:

-   Versión y edición de Oracle.
-   Sistema operativo.
-   Memoria y CPU disponibles.
-   Tipo de almacenamiento.
-   Perfil de carga OLTP, analítica o mixto.
-   Concurrencia.
-   Objetivos de disponibilidad y recuperación.
-   Licenciamiento y funcionalidades habilitadas.

No existen valores universales que sean correctos para todas las bases
de datos.

### 8.8. Riesgos operativos habituales

-   Control files sin multiplexación o ubicados en un único dominio de
    fallo.
-   Miembros de redo log almacenados en el mismo dispositivo físico.
-   FRA sin capacidad suficiente.
-   Tablespaces sin monitorización de crecimiento.
-   Retención insuficiente de undo para consultas de larga duración.
-   Procesos y sesiones excesivos.
-   Estadísticas del optimizador desactualizadas.
-   Backups sin pruebas de restauración.
-   PDB que no se abren automáticamente después de reinicios, cuando la
    configuración esperada no se ha establecido.
-   Operaciones administrativas ejecutadas en el contenedor equivocado.
-   Cambios de parámetros sin evaluar impacto y necesidad de reinicio.

------------------------------------------------------------------------

## 9. Resumen conceptual

Oracle Database se compone de una **instancia** y una **base de datos**.
La instancia está formada por estructuras de memoria y procesos que
administran los archivos físicos donde se conserva la información.

Los conceptos esenciales son:

1.  **Database:** conjunto de archivos físicos que almacenan datos y
    metadatos.
2.  **Instance:** SGA y procesos que administran la base de datos.
3.  **SGA:** memoria compartida que incluye Database Buffer Cache,
    Shared Pool y Redo Log Buffer, entre otros componentes.
4.  **PGA:** memoria privada de cada proceso Oracle.
5.  **Procesos servidores:** atienden solicitudes de las aplicaciones.
6.  **Procesos en segundo plano:** realizan tareas como escritura,
    recuperación, archivado y supervisión.
7.  **DBWn:** escribe bloques modificados desde memoria hacia data
    files.
8.  **LGWR:** escribe redo desde memoria hacia online redo logs.
9.  **CKPT:** coordina checkpoints y actualiza información de
    checkpoint.
10. **SMON y PMON:** participan en tareas de recuperación, supervisión y
    limpieza.
11. **Data files:** almacenan físicamente los datos.
12. **Control files:** registran información esencial sobre la
    estructura de la base.
13. **Redo logs:** permiten rehacer cambios durante la recuperación.
14. **Undo:** permite revertir operaciones y mantener consistencia de
    lectura.
15. **Tablespace:** contenedor lógico de segmentos.
16. **Segment:** conjunto de extents asociado a un objeto o estructura.
17. **Extent:** conjunto de bloques asignados.
18. **Data block:** unidad lógica mínima de almacenamiento e I/O de
    Oracle.
19. **CDB:** base contenedora de la arquitectura multitenant.
20. **PDB:** base de datos conectable que proporciona separación lógica
    para aplicaciones.

El funcionamiento global puede resumirse así:

-   El cliente se conecta a un servicio Oracle.
-   Un proceso servidor recibe y ejecuta las sentencias.
-   La SGA permite compartir bloques, sentencias y redo entre procesos.
-   La PGA proporciona memoria privada para la ejecución.
-   Los data files conservan los datos.
-   Undo permite rollback y consistencia de lectura.
-   Redo permite recuperar cambios.
-   LGWR y DBWn cumplen funciones diferentes y complementarias.
-   Los control files permiten identificar y administrar la estructura
    física.
-   Los mecanismos de backup, archived logs y recuperación protegen la
    continuidad del servicio.

**Idea central para un DBA:** comprender la arquitectura de Oracle
significa entender cómo se relacionan memoria, procesos, transacciones y
almacenamiento. Esa comprensión es la base para administrar rendimiento,
disponibilidad, integridad y recuperación en entornos empresariales.

------------------------------------------------------------------------

## 10. Documentación oficial y referencias técnicas

Las siguientes referencias corresponden principalmente a Oracle Database
19c y son la fuente recomendada para profundizar en la arquitectura y
sus mecanismos.

### 10.1. Fundamentos y arquitectura

-   [Oracle Database Concepts 19c -- Introduction to Oracle
    Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/introduction-to-oracle-database.html)
-   [Oracle Database Concepts 19c -- Memory
    Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/memory-architecture.html)
-   [Oracle Database Concepts 19c -- Process
    Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/process-architecture.html)

### 10.2. Almacenamiento

-   [Oracle Database Concepts 19c -- Physical Storage
    Structures](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/physical-storage-structures.html)
-   [Oracle Database Concepts 19c -- Logical Storage
    Structures](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/logical-storage-structures.html)
-   [Oracle Database Administrator's Guide 19c -- Database Structure and
    Storage](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/oracle-database-structure-and-storage.html)

### 10.3. Transacciones y recuperación

-   [Oracle Database Concepts 19c --
    Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/transactions.html)
-   [Oracle Database Backup and Recovery User's Guide
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)
-   [Oracle Database Backup and Recovery Reference
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/rcmrf/)

### 10.4. Arquitectura multitenant

-   [Oracle Database 19c -- Introduction to the Multitenant
    Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/introduction-to-the-multitenant-architecture.html)
-   [Oracle Database 19c -- Overview of the Multitenant
    Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/overview-of-the-multitenant-architecture.html)
-   [Oracle Database 19c -- Managing a Multitenant
    Environment](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)

### 10.5. Administración y rendimiento

-   [Oracle Database Administrator's Guide
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/)
-   [Oracle Database Performance Tuning Guide
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/)
-   [Oracle Database Reference
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/)

### 10.6. Arquitectura de alta disponibilidad

-   [Oracle Real Application Clusters Administration and Deployment
    Guide
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
-   [Oracle Data Guard Concepts and Administration
    19c](https://docs.oracle.com/en/database/oracle/oracle-database/19/sbydb/)

> **Recomendación documental:** utilizar la documentación
> correspondiente a la versión exacta instalada en cada entorno. Aunque
> muchos fundamentos se mantienen entre versiones, los procesos
> internos, parámetros, funcionalidades, licenciamiento y opciones
> admitidas pueden cambiar.

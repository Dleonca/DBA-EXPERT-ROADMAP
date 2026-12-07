# Instancia vs. Base de Datos

> **Módulo:** Fundamentos de bases de datos y arquitectura
> **Tema:** Instancia vs. base de datos
> **Motores:** PostgreSQL y Oracle Database
> **Versiones de referencia:** PostgreSQL 17/19 y Oracle Database 19c. Los nombres de procesos, vistas y opciones pueden variar entre versiones; se debe validar siempre contra la documentación de la versión administrada.

---

## 1. Introducción

Uno de los errores conceptuales más frecuentes entre quienes se inician en la administración de bases de datos es usar los términos **instancia** y **base de datos** como sinónimos. No lo son, y confundirlos tiene consecuencias prácticas: lleva a interpretar mal un mensaje de error, a diagnosticar incorrectamente una caída del servicio, o a diseñar una arquitectura de alta disponibilidad sin entender qué componente se está replicando o conmutando realmente.

De forma general, en cualquier RDBMS (*Relational Database Management System*) coexisten dos realidades distintas:

- Un **componente en ejecución** (procesos del sistema operativo y memoria) que interpreta el SQL, coordina el acceso concurrente y administra los recursos del motor.
- Un **componente persistente** (archivos en disco) que contiene los datos, los metadatos y la información necesaria para garantizar su durabilidad.

La **instancia** es, en términos generales, la primera realidad: el motor en ejecución. La **base de datos** es la segunda: el conjunto de datos almacenados de forma persistente. Esta distinción es un concepto general de los RDBMS, pero **cada motor la implementa de forma distinta**, y es precisamente esa diferencia de implementación la que un DBA profesional debe dominar, porque cambia cómo se instala, se repara, se escala y se recupera un sistema.

Este tema profundiza específicamente en esa relación en **PostgreSQL** y en **Oracle Database**, dos motores que resuelven el mismo problema conceptual de maneras arquitectónicamente muy distintas:

- **Oracle Database** separa explícitamente *instance* y *database* como dos entidades con ciclos de vida propios, que se asocian entre sí.
- **PostgreSQL** utiliza una relación más directa entre una **instancia de servidor** y un **cluster de bases de datos**, donde una sola instancia aloja de forma nativa varias bases de datos lógicas.

Comprender esta diferencia es la base para entender, más adelante en el plan de estudio, por qué Oracle RAC permite varias instancias para una misma base de datos, por qué Oracle multitenant (CDB/PDB) añade un nivel adicional, o por qué en PostgreSQL no existe el concepto de "abrir" una base de datos de forma independiente del resto del cluster.

---

## 2. Fundamentos y conceptos

### 2.1. Definición general (válida para cualquier RDBMS)

| Concepto | Naturaleza | Qué contiene / qué hace |
|---|---|---|
| **Instancia** | Volátil, en memoria y en procesos del sistema operativo | Estructuras de memoria compartida, procesos de servidor/background, caché de datos, área de trabajo para ejecutar sentencias SQL. Deja de existir cuando el servidor se detiene. |
| **Base de datos** | Persistente, en almacenamiento físico | Archivos de datos, metadatos (catálogo/diccionario de datos), estructuras necesarias para la recuperación. Sigue existiendo aunque el proceso del servidor esté detenido. |

Una forma útil de fijar la distinción: **la base de datos es el archivo; la instancia es el programa que lo tiene abierto.** Si el programa se cierra (se detiene el servidor), el archivo no desaparece: solo queda inaccesible hasta que una instancia lo vuelva a abrir.

Esta distinción explica fenómenos que, de otro modo, resultan confusos para quien se inicia en el rol:

- Es posible que el **proceso del servidor esté activo** (la instancia existe) pero que la base de datos **no esté accesible** (por ejemplo, durante una fase de inicio o recuperación).
- Es posible **detener el servidor** sin que los **archivos de la base de datos se dañen o se pierdan** (la persistencia no depende de que la instancia siga viva).
- Entender esta separación permite distinguir una **falla de instancia** (el proceso se cayó, pero los datos en disco están intactos) de una **falla de base de datos** (los archivos físicos están dañados o corruptos, independientemente de si el proceso seguía en pie).

### 2.2. Por qué los motores no implementan esta relación de la misma forma

La relación entre instancia y base de datos no es un detalle arbitrario de diseño: refleja decisiones arquitectónicas profundas de cada motor sobre **cuántas bases de datos puede administrar un mismo proceso de servidor** y **cuántos procesos de servidor pueden administrar una misma base de datos**.

- Oracle, en su arquitectura clásica, diseñó la relación como **una instancia ↔ una base de datos** (1:1), con una extensión posterior (**RAC**, *Real Application Clusters*) que permite **varias instancias ↔ una base de datos** (N:1), y otra extensión posterior (**multitenant/CDB-PDB**) que introduce un nivel lógico adicional dentro de una misma base de datos física.
- PostgreSQL diseñó la relación como **una instancia de servidor ↔ varias bases de datos lógicas** (1:N), agrupadas bajo el concepto de **cluster de bases de datos**, sin un equivalente nativo a RAC dentro del motor base (la alta disponibilidad se resuelve mediante replicación de instancias completas, no mediante múltiples instancias compartiendo un mismo almacenamiento de forma simultánea).

Esta diferencia de diseño es la razón por la que **no se debe trasladar directamente** la intuición de un motor al otro: decir "voy a crear una nueva base de datos" significa operaciones y implicaciones distintas en cada uno, como se detalla en la siguiente sección.

---

## 3. Arquitectura y componentes

### 3.1. Oracle Database: Instance y Database como entidades separadas

En Oracle, **Instance** y **Database** son dos conceptos con existencia independiente, aunque normalmente se asocian entre sí para que el sistema sea utilizable.

#### La Instancia (Instance)

Una instancia Oracle está formada por:

| Componente | Descripción |
|---|---|
| **SGA (System Global Area)** | Área de memoria compartida por todos los procesos de la instancia: caché de bloques de datos, área compartida de SQL, buffers de redo, entre otros componentes. |
| **PGA (Program Global Area)** | Memoria privada asociada a cada proceso servidor, utilizada para el contexto de una sesión y operaciones como ordenamientos. |
| **Procesos en segundo plano (*background processes*)** | Procesos que realizan tareas internas: escritura de datos, escritura de redo log, checkpoints, recuperación, monitoreo, entre otros. |
| **Procesos servidores (*server processes*)** | Procesos que atienden directamente las solicitudes SQL de las sesiones cliente. |

Una instancia se identifica mediante un **SID (System Identifier)**, un nombre que la distingue en el sistema operativo donde se ejecuta.

#### La Base de Datos (Database)

Una base de datos Oracle está formada por archivos físicos persistentes:

| Archivo | Descripción |
|---|---|
| **Data files** | Contienen los datos reales de tablas, índices y otros segmentos. |
| **Control files** | Contienen metadatos estructurales: nombre de la base, ubicación de data files y redo logs, número de secuencia de log (SCN) de referencia y otra información necesaria para abrir la base correctamente. |
| **Online redo log files** | Registran los cambios realizados en la base de datos, de forma análoga en propósito al WAL de PostgreSQL, aunque con una implementación propia (grupos de redo log, *archived redo logs* si el modo `ARCHIVELOG` está habilitado). |

A estos se suman archivos complementarios igualmente importantes para la operación: el **archivo de parámetros** (`PFILE`/`SPFILE`), el **archivo de contraseñas**, los **archived redo logs**, y los archivos de **diagnóstico** y **backup**.

#### La relación entre ambos

La asociación clásica entre una instancia y su base de datos es **1:1**: una instancia Oracle administra una única base de datos a la vez. Sin embargo, esta asociación **no es permanente ni automática**: una instancia puede iniciarse sin tener abierta ninguna base de datos, y los archivos de una base de datos pueden existir en disco sin que haya ninguna instancia activa que los esté utilizando.

> **Extensión importante — Oracle RAC:** en una configuración **Real Application Clusters (RAC)**, **varias instancias**, cada una ejecutándose en un nodo distinto del clúster, acceden **simultáneamente a una misma base de datos** compartida en almacenamiento compartido. La relación pasa de 1:1 a **N:1** (N instancias, una base de datos). Esto permite escalabilidad horizontal y tolerancia a la caída de un nodo individual sin perder acceso a la base de datos.

> **Extensión importante — Arquitectura multitenant (CDB/PDB):** desde Oracle Database 12c, una base de datos física puede organizarse como un **CDB (Container Database)** que contiene una o varias **PDB (Pluggable Database)**. Cada PDB se comporta, desde la perspectiva de una aplicación, como una base de datos independiente, pero todas comparten una misma instancia (o conjunto de instancias, en RAC) y una misma infraestructura de memoria y procesos subyacente. Este nivel lógico adicional se estudiará en profundidad en un módulo posterior; por ahora basta con reconocer que introduce una distinción adicional entre "base de datos física" (el CDB) y "base de datos conectable" (cada PDB).

### 3.2. PostgreSQL: Instancia y Cluster de bases de datos

PostgreSQL no separa el concepto en dos entidades con nombres diferenciados de forma tan explícita como Oracle; en su lugar, utiliza los siguientes términos:

| Concepto | Descripción |
|---|---|
| **Instancia de PostgreSQL (servidor en ejecución)** | El proceso `postgres` (supervisado por el **postmaster**), junto con sus procesos backend y auxiliares, y su memoria compartida (`shared_buffers`, WAL buffers, etc.). |
| **Cluster de bases de datos (*database cluster*)** | El conjunto de bases de datos administradas por esa instancia, almacenado físicamente en un único **directorio de datos** (`PGDATA`), inicializado mediante `initdb`. |
| **Base de datos** | Una unidad lógica dentro del cluster. Cada conexión se establece contra una base de datos específica del cluster. |

> **Advertencia terminológica:** en PostgreSQL, la palabra *cluster* en este contexto **no significa** un clúster distribuido de alta disponibilidad (como podría sugerir el término en otros contextos), sino simplemente la colección de bases de datos que administra una misma instancia y que comparten un mismo directorio `PGDATA`.

La relación en PostgreSQL es, por diseño, **1 instancia ↔ 1 directorio de datos (`PGDATA`) ↔ N bases de datos lógicas**. Una sola instancia, con sus procesos y su memoria compartida, puede atender simultáneamente conexiones a varias bases de datos distintas (por ejemplo, `ventas`, `analitica` y `postgres`), siempre que todas residan en el mismo `PGDATA`.

A diferencia de Oracle, PostgreSQL **no tiene un equivalente nativo a RAC**: no es posible que dos instancias de servidor independientes abran simultáneamente el mismo directorio `PGDATA` para escritura. La alta disponibilidad y la escalabilidad se logran mediante **replicación** (una instancia primaria y una o varias instancias standby, cada una con su propia copia de los datos), no mediante instancias múltiples compartiendo el mismo almacenamiento activo.

### 3.3. Tabla comparativa de equivalencias conceptuales

| Concepto general | Oracle Database | PostgreSQL |
|---|---|---|
| Motor en ejecución (procesos + memoria) | **Instance** | **Instancia de servidor** (proceso `postgres`/postmaster + backends) |
| Conjunto de datos persistentes | **Database** (data files, control files, redo logs) | **Cluster de bases de datos** (directorio `PGDATA`) |
| Identificador del motor en ejecución | **SID** (System Identifier) | No existe un identificador equivalente formal; se distingue por el directorio `PGDATA`, el puerto y el host |
| Memoria compartida del motor | **SGA** (System Global Area) | **Memoria compartida** (`shared_buffers`, WAL buffers, lock tables, etc.) |
| Memoria privada por sesión | **PGA** (Program Global Area) | **Memoria privada por proceso backend** (`work_mem`, `maintenance_work_mem`, etc.) |
| Relación instancia–datos | 1 instancia ↔ 1 base de datos (clásico); N instancias ↔ 1 base de datos (RAC) | 1 instancia ↔ 1 cluster (`PGDATA`) ↔ N bases de datos lógicas |
| Varias "bases de datos" lógicas bajo un mismo motor | Mediante **PDB** dentro de un **CDB** (multitenant) | De forma nativa, mediante varias bases de datos dentro de un mismo cluster |
| Registro de cambios para recuperación | **Redo log** (online y archived) | **WAL** (*Write-Ahead Log*, en `pg_wal`) |
| Metadatos estructurales de la base física | **Control file** | No existe un archivo equivalente único; la información de control se distribuye entre `PG_VERSION`, catálogos en `global/` y archivos de configuración |

Esta tabla no implica que los conceptos sean intercambiables en la práctica: se incluye únicamente como mapa de equivalencias conceptuales para ubicar cada término dentro de la arquitectura general de un RDBMS, no como una afirmación de que ambos motores implementan estos componentes de forma idéntica.

---

## 4. Funcionamiento interno

### 4.1. Ciclo de vida de una instancia y su base de datos en Oracle

Oracle formaliza explícitamente los **estados** por los que pasa una instancia hasta que la base de datos queda disponible para los usuarios. Esta secuencia por etapas es una de las expresiones más claras de que instancia y base de datos son entidades separadas:

1. **SHUTDOWN**: ni la instancia ni la base de datos están activas. No hay procesos de Oracle en memoria para esa base.
2. **STARTUP NOMOUNT**: Oracle lee el archivo de parámetros, **crea la instancia** (asigna la SGA, inicia los procesos en segundo plano), pero **todavía no asocia ningún control file ni base de datos concreta**. En este estado la instancia existe, pero no hay base de datos asociada activamente.
3. **STARTUP MOUNT**: la instancia localiza y lee el **control file**, y a través de él identifica la ubicación de los data files y redo logs. La base de datos queda **montada**: la instancia conoce su estructura, pero los archivos de datos todavía no están abiertos para operaciones normales. Este estado se utiliza, por ejemplo, para ciertas tareas administrativas (algunas operaciones de recuperación, cambios de modo `ARCHIVELOG`).
4. **STARTUP OPEN** (estado normal): Oracle abre los data files y los redo logs, verifica la consistencia de la base de datos (y ejecuta recuperación de instancia si el cierre anterior no fue limpio), y la base de datos queda disponible para que los usuarios se conecten y trabajen con normalidad.

```text
SHUTDOWN
   |
   | STARTUP NOMOUNT
   v
NOMOUNT   → Instancia creada (SGA + procesos background), sin base de datos asociada
   |
   | ALTER DATABASE MOUNT
   v
MOUNT     → Control file leído; base de datos identificada pero no abierta
   |
   | ALTER DATABASE OPEN
   v
OPEN      → Data files y redo logs abiertos; base de datos disponible para los usuarios
```

Esta secuencia pone en evidencia, de forma concreta, que **una instancia puede existir (NOMOUNT) sin que haya ninguna base de datos abierta**, y que el paso de MOUNT a OPEN es precisamente el momento en que la instancia "toma control operativo" de los archivos físicos de la base de datos.

### 4.2. Inicio del servidor en PostgreSQL: un proceso más directo

PostgreSQL no formaliza una secuencia de estados equivalente a NOMOUNT/MOUNT/OPEN. El inicio del servidor es más directo porque la relación entre la instancia y su cluster de datos es fija desde el momento en que se indica el directorio `PGDATA`:

1. Se invoca el programa servidor (habitualmente mediante `pg_ctl start` o un servicio del sistema operativo), indicando la ubicación de `PGDATA`.
2. El proceso principal (postmaster) **lee la configuración** del cluster indicado y **crea las estructuras de memoria compartida** para ese cluster específico.
3. Si el cluster no se cerró de forma limpia en el apagado anterior, el proceso de arranque ejecuta **recuperación mediante WAL** antes de continuar.
4. El servidor abre los sockets de red y **queda listo para aceptar conexiones** contra cualquiera de las bases de datos contenidas en ese cluster.

```text
pg_ctl start -D PGDATA
       |
       v
Postmaster lee configuración y crea memoria compartida
       |
       v
¿Apagado anterior limpio?  --No--> Recuperación con WAL (REDO)
       |
      Sí
       |
       v
Servidor acepta conexiones a cualquier base de datos del cluster
```

No existe, en PostgreSQL, un estado intermedio en el que la instancia esté "creada pero sin cluster asociado": desde el momento en que se inicia el proceso, la instancia y su `PGDATA` están indisolublemente ligados para esa ejecución. Esto es consistente con el diseño 1 instancia : 1 `PGDATA` descrito en la sección 3.2.

### 4.3. Qué ocurre al conectarse a "una base de datos" en cada motor

- **En Oracle (sin multitenant):** como la instancia ya está asociada a una única base de datos desde que se abre (estado OPEN), conectarse a "la base de datos" significa simplemente autenticarse ante esa instancia; no se elige entre varias bases de datos dentro de la misma conexión.
- **En Oracle (con CDB/PDB):** la conexión debe especificar, mediante el *service name* correspondiente, a qué **PDB** dentro del CDB se desea acceder, ya que una misma instancia puede tener varias PDB abiertas simultáneamente.
- **En PostgreSQL:** cada conexión debe indicar explícitamente **a qué base de datos del cluster** desea conectarse (parámetro `dbname`). No existe un comando para cambiar de base de datos dentro de una conexión ya establecida (a diferencia de `USE` en otros motores); para acceder a otra base del mismo cluster se debe abrir una nueva conexión.

---

## 5. Conceptos técnicos importantes

### 5.1. SID y nombre de base de datos en Oracle

- **SID (System Identifier):** identifica una instancia concreta en el sistema operativo donde se ejecuta. Es el valor que, históricamente, se utiliza en variables de entorno (`ORACLE_SID`) y en ciertos mecanismos de conexión local.
- **DB_NAME:** nombre interno de la base de datos, almacenado en el control file y en los encabezados de los archivos físicos.
- En una configuración simple no RAC, SID y DB_NAME suelen coincidir o ser muy similares, pero conceptualmente identifican cosas distintas: uno identifica la instancia en ejecución; el otro, la base de datos a la que esa instancia se conecta.
- En **RAC**, cada nodo tiene su propio SID (por ejemplo, `ORCL1`, `ORCL2`), pero todos comparten el mismo `DB_NAME`, porque administran la misma base de datos física.

### 5.2. OID y `pg_database` en PostgreSQL

PostgreSQL no utiliza un identificador análogo al SID para la instancia en sí (se referencia por su `PGDATA`, host y puerto), pero sí identifica cada **base de datos dentro del cluster** mediante un **OID (Object Identifier)** interno, visible en el catálogo compartido `pg_database`. Este OID, entre otros usos, determina el nombre del subdirectorio dentro de `base/` donde residen físicamente los archivos de esa base de datos específica.

### 5.3. Instance Recovery vs. Media Recovery (Oracle) y su equivalente conceptual en PostgreSQL

Esta distinción es una consecuencia directa de separar instancia y base de datos, y resulta especialmente relevante para el enfoque profesional del DBA:

- **Instance recovery (recuperación de instancia):** ocurre cuando la **instancia** se cae (por ejemplo, un corte de energía o un fallo del sistema operativo) pero los **archivos de la base de datos no están dañados**. Al reiniciar, Oracle utiliza los online redo logs para reaplicar (*roll forward*) las transacciones confirmadas que aún no se habían escrito a los data files, y revierte (*roll back*) las transacciones no confirmadas. Es un proceso automático que no requiere intervención del DBA ni backups.
- **Media recovery (recuperación de medios):** ocurre cuando los **archivos físicos de la base de datos** están dañados o perdidos (por ejemplo, la pérdida de un data file). Requiere restaurar una copia de respaldo y aplicar los redo logs (online y archived) necesarios para llevar esos archivos a un estado consistente. Es un proceso que el DBA debe iniciar y supervisar explícitamente.

PostgreSQL no diferencia estos dos escenarios con nombres propios formales, pero el equivalente conceptual existe:

- Una caída del **proceso servidor** sin daño en los archivos de `PGDATA` se resuelve mediante la **recuperación automática con WAL** descrita en la sección 4.2 (equivalente conceptual a *instance recovery*).
- La pérdida o corrupción de archivos dentro de `PGDATA` requiere restaurar un **backup físico o lógico** y, en el caso de un backup físico, aplicar la secuencia de WAL necesaria (equivalente conceptual a *media recovery*, materializado mediante PITR).

### 5.4. Bases de datos *standby* y réplicas: ¿misma base de datos o distinta?

Este es otro punto donde la distinción instancia/base de datos aclara una confusión habitual:

- En **Oracle Data Guard**, una base de datos **standby** es, conceptualmente, **otra copia física de la misma base de datos**, mantenida sincronizada mediante el envío y aplicación de redo. Es administrada por su propia instancia (independiente de la instancia primaria), pero representa los mismos datos lógicos.
- En **replicación física de PostgreSQL**, un servidor **standby** ejecuta su propia **instancia** completa, con su propio `PGDATA`, que recibe y aplica continuamente el WAL generado por la instancia primaria para mantener una copia equivalente del cluster completo.

En ambos casos, lo que se replica no es "una instancia" (las instancias primaria y standby son procesos y memoria completamente independientes entre sí), sino el **contenido de la base de datos**, transmitido mediante el mecanismo de registro de cambios (redo log o WAL) de cada motor.

---

## 6. Ejemplos ilustrativos

Los siguientes fragmentos son ilustrativos y buscan mostrar cómo los conceptos de esta sección se reflejan en comandos reales. No son una guía de ejecución ni una secuencia de laboratorio.

### 6.1. Oracle: transición de estados de la instancia

```sql
-- Conexión administrativa (SYSDBA) para controlar el ciclo de vida de la instancia
CONNECT / AS SYSDBA

-- Detener por completo instancia y base de datos
SHUTDOWN IMMEDIATE;

-- Crear la instancia (SGA + procesos background) sin montar ninguna base de datos
STARTUP NOMOUNT;

-- Leer el control file y asociar la base de datos, sin abrir los data files
ALTER DATABASE MOUNT;

-- Abrir los data files y redo logs; la base de datos queda disponible
ALTER DATABASE OPEN;
```

Cada uno de estos comandos corresponde exactamente a los estados descritos en la sección 4.1. Un DBA que ejecuta `STARTUP NOMOUNT` seguido de `ALTER DATABASE MOUNT` está deliberadamente deteniéndose antes de abrir la base de datos, algo necesario, por ejemplo, para cambiar el modo de archivado de redo logs (`ARCHIVELOG`) o para ciertas operaciones de recuperación que requieren que los data files no estén abiertos todavía.

### 6.2. Oracle: distinguir información de instancia frente a información de base de datos

```sql
-- Información sobre la INSTANCIA en ejecución
SELECT instance_name, host_name, status, version
FROM v$instance;

-- Información sobre la BASE DE DATOS física asociada
SELECT name, created, log_mode, open_mode
FROM v$database;
```

`v$instance` describe el proceso en ejecución (su nombre, el host, su estado); `v$database` describe los archivos físicos y su configuración (nombre de la base, modo de archivado de redo, si está abierta en modo lectura/escritura). Son vistas distintas precisamente porque describen entidades distintas.

### 6.3. PostgreSQL: iniciar el servidor indicando el cluster de datos

```bash
# Iniciar la instancia indicando explícitamente el directorio de datos (PGDATA)
pg_ctl start -D /var/lib/postgresql/17/main -l logfile.log

# Detener la instancia (y por tanto dejar de dar servicio a todas las bases del cluster)
pg_ctl stop -D /var/lib/postgresql/17/main
```

A diferencia de Oracle, no hay un paso separado de "montar" la base de datos: en cuanto el servidor termina su inicialización (y, si corresponde, su recuperación con WAL), **todas** las bases de datos del cluster quedan accesibles simultáneamente.

### 6.4. PostgreSQL: listar las bases de datos de un mismo cluster (una sola instancia, varias bases)

```sql
SELECT datname, datdba, encoding, datcollate
FROM pg_database
ORDER BY datname;
```

Esta consulta, ejecutada contra **cualquier** base de datos del cluster, devuelve **todas** las bases de datos administradas por la instancia actual, lo cual ilustra directamente la relación 1 instancia : N bases de datos descrita en la sección 3.2. El equivalente interactivo en `psql` es el metacomando `\l`.

### 6.5. PostgreSQL: identificar a qué base de datos específica está conectada la sesión actual

```sql
SELECT current_database() AS base_actual,
       current_setting('data_directory') AS directorio_cluster;
```

Permite distinguir el contexto lógico (la base de datos específica a la que se está conectado) del contexto físico (el `PGDATA` del cluster completo que administra la instancia).

### 6.6. Oracle multitenant: una instancia, un CDB, varias PDB

```sql
-- Ver las bases de datos conectables (PDB) administradas por el mismo CDB/instancia
SELECT name, open_mode
FROM v$pdbs;

-- Cambiar el contenedor de la sesión hacia una PDB específica
ALTER SESSION SET CONTAINER = ventas_pdb;
```

Este ejemplo ilustra el nivel adicional introducido por la arquitectura multitenant: una misma instancia puede administrar simultáneamente varias PDB, cada una comportándose, de cara a la aplicación, como una base de datos independiente, aunque comparten procesos y memoria subyacentes (SGA, background processes).

---

## 7. Enfoque profesional DBA

- **Diagnóstico correcto de incidentes:** ante una caída del servicio, el DBA debe determinar primero si el problema está en la **instancia** (el proceso no responde, pero los archivos están intactos) o en la **base de datos** (los archivos físicos están dañados o inaccesibles). La estrategia de recuperación —y el tiempo que tomará— depende completamente de esta distinción.
- **Mantenimiento sin tocar los datos:** en Oracle, muchas tareas administrativas (cambiar parámetros de memoria, aplicar ciertos parches) solo requieren reiniciar la **instancia**, sin necesidad de restaurar ni tocar los **data files**. Comprender esta separación evita intervenciones innecesarias sobre el almacenamiento físico.
- **Planeación de alta disponibilidad:** diseñar HA/DR requiere saber exactamente qué se está duplicando o conmutando: en Oracle RAC se añaden instancias sobre la misma base de datos (escalabilidad y tolerancia a fallos de nodo); en Data Guard o en replicación de PostgreSQL se añaden copias completas e independientes de instancia **y** base de datos (tolerancia a la pérdida de un sitio completo). Son estrategias distintas que resuelven riesgos distintos.
- **Dimensionamiento de memoria y procesos:** la configuración de SGA/PGA en Oracle, o de memoria compartida/`work_mem` en PostgreSQL, es una propiedad de la **instancia**, no de la base de datos en sí; esto significa que, en Oracle multitenant o en un cluster PostgreSQL con varias bases de datos, ese dimensionamiento debe planearse considerando la carga **combinada** de todo lo que la instancia administra, no base de datos por base de datos de forma aislada.
- **Comprender el aprovisionamiento de nuevos entornos:** "crear una nueva base de datos" significa operaciones muy distintas según el motor y la arquitectura: en Oracle clásico implica crear una instancia y una base de datos completas; en Oracle multitenant puede significar simplemente crear una nueva PDB dentro de un CDB existente; en PostgreSQL normalmente significa ejecutar `CREATE DATABASE` dentro de un cluster ya en ejecución, sin crear una nueva instancia. Elegir la opción correcta tiene implicaciones directas en el uso de recursos y en la complejidad operativa.
- **Leer correctamente la documentación y los mensajes de error:** muchos mensajes de diagnóstico (por ejemplo, en Oracle, errores que ocurren en estado MOUNT frente a errores en estado OPEN) solo tienen sentido si el DBA entiende en qué estado se encontraba la instancia y la base de datos en el momento del fallo.

---

## 8. Consideraciones técnicas

- **No asumir una relación 1:1 universal:** asumir que siempre hay "una instancia por base de datos" es incorrecto tanto en Oracle (RAC rompe esa relación) como en PostgreSQL (una instancia aloja de forma nativa varias bases de datos). La relación exacta depende del motor y, en Oracle, también de si se usa RAC y/o multitenant.
- **La terminología no es intercambiable entre motores:** términos como *instance*, *database*, *cluster* o *SID* tienen significados precisos y distintos en cada motor. Usar el vocabulario de Oracle para describir PostgreSQL (o viceversa) genera comunicación ambigua en un equipo de trabajo y puede llevar a errores de configuración.
- **Dependencia de versión:** la arquitectura multitenant (CDB/PDB) de Oracle es opcional desde la versión 12c y obligatoria para nuevas bases de datos desde la versión 21c; el comportamiento exacto de comandos como `STARTUP` o `ALTER SESSION SET CONTAINER` debe validarse contra la versión específica administrada.
- **La separación no elimina la interdependencia operativa:** aunque instancia y base de datos son entidades distintas, en la práctica una base de datos **no es utilizable** sin una instancia que la abra, y una instancia **no tiene propósito** sin datos que administrar. La separación es conceptual y arquitectónica, no una indicación de que puedan operar de forma útil una sin la otra.
- **PostgreSQL no ofrece un equivalente nativo a RAC dentro del motor base:** cualquier solución que simule múltiples "instancias" accediendo al mismo almacenamiento en PostgreSQL requiere herramientas o arquitecturas externas al motor estándar, y no es el patrón recomendado ni soportado de forma nativa para alta disponibilidad en este motor.
- **Riesgo de combinar erróneamente ambos modelos en una explicación:** no se debe describir el `PGDATA` de PostgreSQL como si fuera "el control file" de Oracle, ni el redo log de Oracle como si fuera "igual" al WAL de PostgreSQL en su implementación interna. Ambos cumplen un propósito análogo (registrar cambios para permitir recuperación), pero su formato, administración y comandos asociados son propios de cada motor.

---

## 9. Resumen conceptual

- En cualquier RDBMS, **instancia** (procesos y memoria, volátil) y **base de datos** (archivos persistentes en disco) son conceptos distintos, aunque dependientes entre sí para que el sistema sea operativo.
- **Oracle Database** formaliza esta separación de forma explícita: *Instance* (SGA, PGA, procesos) y *Database* (data files, control files, redo logs) tienen ciclos de vida propios, visibles en la secuencia de estados `NOMOUNT → MOUNT → OPEN`.
- La relación clásica en Oracle es **1 instancia : 1 base de datos**, extendida a **N instancias : 1 base de datos** en **RAC**, y complementada con un nivel lógico adicional (**CDB/PDB**) en la arquitectura multitenant.
- **PostgreSQL** no formaliza la separación con nombres tan explícitos, pero la relación existe: **1 instancia de servidor : 1 cluster (`PGDATA`) : N bases de datos lógicas**, sin un equivalente nativo a RAC.
- Esta distinción permite diferenciar escenarios de recuperación (**instance recovery** vs. **media recovery** en Oracle; recuperación automática con WAL vs. restauración desde backup en PostgreSQL) y entender correctamente qué se replica en una arquitectura de alta disponibilidad.
- Para el trabajo diario del DBA, dominar esta distinción es indispensable para diagnosticar incidentes correctamente, dimensionar recursos de memoria a nivel de instancia, y diseñar estrategias de alta disponibilidad y recuperación ante desastres coherentes con la arquitectura real de cada motor.

---

## 10. Documentación oficial y referencias técnicas

### Oracle Database

- [Oracle Database Concepts — Oracle Database Instance](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/process-architecture.html)
- [Oracle Database Concepts — Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/)
- [Oracle Database Administrator's Guide — Starting Up and Shutting Down](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/starting-up-and-shutting-down.html)
- [Oracle Database Concepts — Overview of the CDB Architecture (Multitenant)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/cdb-pdb-architecture.html)
- [Oracle Real Application Clusters (RAC) — Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/)
- [Oracle Database Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/)

### PostgreSQL

- [PostgreSQL — Architectural Fundamentals](https://www.postgresql.org/docs/current/tutorial-arch.html)
- [PostgreSQL — Managing Databases](https://www.postgresql.org/docs/current/managing-databases.html)
- [PostgreSQL — Creating a Database Cluster](https://www.postgresql.org/docs/current/creating-cluster.html)
- [PostgreSQL — Starting the Database Server](https://www.postgresql.org/docs/current/server-start.html)
- [PostgreSQL — Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)

**Criterio profesional:** ante cualquier duda sobre el comportamiento exacto de un estado, comando o vista en una versión concreta, se debe validar contra la documentación oficial de esa versión específica, dado que tanto Oracle como PostgreSQL introducen cambios relevantes en su arquitectura entre versiones mayores (notablemente, la arquitectura multitenant en Oracle a partir de 12c).

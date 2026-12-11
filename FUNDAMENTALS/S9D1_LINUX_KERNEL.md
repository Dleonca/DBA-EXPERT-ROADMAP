# Linux y kernel

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia **Linux** como plataforma de los servidores de bases de datos y, en particular, su **kernel**: qué es, cómo se organiza (espacio de usuario y espacio del kernel, llamadas al sistema, subsistemas), qué servicios del kernel usan **PostgreSQL** y **Oracle Database** (procesos, memoria compartida, semáforos, E/S, red), cómo se configuran (**parámetros del kernel** con `sysctl`, **límites de recursos**, módulos) y cómo se observan (`/proc`, `/sys`, registros del kernel). Las distribuciones certificadas y las versiones del kernel se tratan desde el punto de vista del soporte. Los temas siguientes de la semana profundizan en **procesos y servicios** ([S9D2](S9D2_PROCESOS_SERVICIOS.md)), **usuarios y permisos** ([S9D3](S9D3_USUARIOS_PERMISOS.md)), **archivos y sistemas de archivos** ([S9D4](S9D4_ARCHIVOS_FILESYSTEM.md)) y **memoria y CPU** ([S9D5](S9D5_MEMORIA_CPU.md)); aquí solo se introducen. La arquitectura de procesos y memoria de cada motor se estudió en [S3D1](S3D1_PostgreSQL_Arquitectura.md), [S3D2](S3D2_ORACLE_ARQUITECTURA.md) y [S3D4](S3D4_PROCESOS_MEMORIA.md). Versiones de referencia: kernels **5.x y 6.x** de las distribuciones empresariales actuales (Oracle Linux 8/9, Red Hat Enterprise Linux 8/9, SUSE Linux Enterprise 15, Ubuntu LTS), PostgreSQL 17/18 y Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

**Linux** es, en sentido estricto, un **kernel** (núcleo) de sistema operativo, creado por Linus Torvalds en 1991 y desarrollado como software libre. En el uso cotidiano, "Linux" designa también a las **distribuciones**: el kernel junto con las bibliotecas del sistema (como `glibc`), el gestor de servicios (`systemd`), las herramientas de administración y los paquetes de software.

Linux es la plataforma dominante para bases de datos en producción:

- **PostgreSQL** se desarrolla y se prueba principalmente sobre Linux, y la mayoría de sus despliegues (incluidos los servicios gestionados en la nube) se ejecutan en él.
- **Oracle Database** tiene en Linux su plataforma de referencia: Oracle distribuye su propia distribución (**Oracle Linux**) y su propio kernel optimizado (**UEK**, *Unbreakable Enterprise Kernel*), y sus sistemas integrados (Exadata) usan Linux.

El **kernel** es el componente del sistema operativo que se ejecuta con **privilegios completos sobre el hardware** y ofrece a los programas los servicios básicos: crear y planificar procesos, asignar memoria, leer y escribir en discos, comunicarse por la red, sincronizar procesos. Un motor de base de datos es, desde el punto de vista del kernel, un conjunto de **procesos de usuario** que piden constantemente estos servicios.

Para un DBA, conocer el kernel no es una curiosidad técnica:

- **El rendimiento de la base de datos depende del kernel:** la forma en que gestiona la memoria (caché de páginas, páginas enormes, intercambio), la E/S (planificadores, sincronización a disco) y la CPU (planificador, NUMA) determina la latencia de cada `COMMIT` y de cada lectura.
- **La instalación y la estabilidad dependen de su configuración:** Oracle exige valores mínimos de **parámetros del kernel** (memoria compartida, semáforos, archivos abiertos, puertos) y de **límites de recursos**; PostgreSQL necesita ajustes de memoria y de protección frente al **OOM killer**.
- **Los incidentes más graves se diagnostican desde el sistema operativo:** una instancia que se cae porque el kernel mató su proceso por falta de memoria, un disco que deja de responder, un error de E/S que el kernel registró en su log.
- **La responsabilidad se comparte con los administradores de sistemas,** y el DBA debe poder hablar su idioma: qué pedir, cómo verificarlo y por qué.

---

## 2. Fundamentos y conceptos

### 2.1. Sistema operativo, kernel y distribución

| Componente | Función | Ejemplos |
| --- | --- | --- |
| **Hardware** | CPU, memoria, discos, interfaces de red | — |
| **Kernel** | Gestiona el hardware y ofrece servicios a los programas | Linux 5.14 (RHEL 9), UEK 7 (Oracle Linux) |
| **Bibliotecas del sistema** | Funciones que usan los programas para pedir servicios al kernel | `glibc` (biblioteca C de GNU) |
| **Gestor del sistema y de servicios** | Arranca el sistema y gestiona los servicios | `systemd` ([S9D2](S9D2_PROCESOS_SERVICIOS.md)) |
| **Herramientas y utilidades** | Intérpretes de comandos, utilidades de administración | `bash`, `coreutils`, `util-linux`, `procps` |
| **Aplicaciones** | El software que se ejecuta | PostgreSQL, Oracle Database |

Una **distribución** empaqueta y mantiene todo lo anterior, con un ciclo de soporte, actualizaciones de seguridad y certificaciones de terceros.

### 2.2. Espacio del kernel y espacio de usuario

El procesador ofrece distintos **niveles de privilegio**. Linux usa dos:

- **Espacio del kernel** (*kernel space*, modo supervisor): el código del kernel se ejecuta con acceso total al hardware y a toda la memoria.
- **Espacio de usuario** (*user space*): los programas (incluida la base de datos) se ejecutan con privilegios restringidos; no pueden acceder directamente al hardware ni a la memoria de otros procesos.

Esta separación protege la estabilidad del sistema: un error en un proceso de PostgreSQL puede terminar ese proceso, pero no corromper la memoria del kernel ni la de otros programas.

### 2.3. Llamadas al sistema

Cuando un programa necesita algo que solo el kernel puede hacer, realiza una **llamada al sistema** (*system call*, *syscall*): una transición controlada del modo usuario al modo kernel.

| Necesidad de la base de datos | Llamadas al sistema principales |
| --- | --- |
| Crear procesos para nuevas conexiones | `fork`, `clone`, `execve` |
| Abrir y leer archivos de datos | `open`/`openat`, `read`, `pread64`, `write`, `pwrite64` |
| Garantizar la durabilidad del `COMMIT` | **`fsync`**, `fdatasync`, `sync_file_range` |
| E/S asíncrona | `io_submit`/`io_getevents` (libaio), **`io_uring_*`** |
| Memoria compartida | `shmget`/`shmat` (System V), **`mmap`** |
| Sincronización entre procesos | `semop` (semáforos System V), **`futex`** |
| Red | `socket`, `bind`, `listen`, `accept`, `recv`, `send`, `epoll_wait` |
| Esperas y señales | `nanosleep`, `kill`, `rt_sigaction` |

Cada llamada al sistema tiene un costo (cambio de modo, comprobaciones de seguridad). Las bases de datos están diseñadas para **minimizarlas** en los caminos críticos: por ejemplo, agrupando escrituras del registro de transacciones antes de un único `fsync`.

Herramientas como **`strace`** (llamadas de un proceso) y **`perf`** (perfil de CPU, incluido el tiempo en el kernel) permiten ver qué llamadas hace un proceso de la base de datos y cuánto tardan: son instrumentos de diagnóstico avanzado del DBA.

### 2.4. Arquitectura del kernel de Linux

Linux es un **kernel monolítico modular**:

- **Monolítico:** los subsistemas principales (planificador, memoria, sistemas de archivos, red, controladores) se ejecutan **dentro** del kernel, en el mismo espacio de memoria privilegiado. Esto da rendimiento (no hay mensajes entre componentes separados), a cambio de que un fallo en un controlador puede afectar a todo el sistema.
- **Modular:** muchas partes (controladores de dispositivos, sistemas de archivos, protocolos) pueden cargarse y descargarse en tiempo de ejecución como **módulos del kernel** (`lsmod`, `modprobe`), sin reiniciar.

Subsistemas principales y su relevancia para las bases de datos:

| Subsistema | Función | Relevancia para el DBA | Tema |
| --- | --- | --- | --- |
| **Gestión de procesos y planificador** | Crear procesos e hilos, repartir la CPU entre ellos | Procesos por conexión de PostgreSQL y Oracle; prioridades; colas de ejecución | [S9D2](S9D2_PROCESOS_SERVICIOS.md), [S9D5](S9D5_MEMORIA_CPU.md) |
| **Gestión de memoria** | Memoria virtual, caché de páginas, intercambio (*swap*), páginas enormes | `shared_buffers`, SGA, doble almacenamiento en caché, OOM killer | [S9D5](S9D5_MEMORIA_CPU.md) |
| **Sistema de archivos virtual (VFS) y sistemas de archivos** | Interfaz común a ext4, XFS, NFS, etc. | Ubicación de archivos de datos, WAL y redo; opciones de montaje | [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md) |
| **Capa de bloques y planificadores de E/S** | Ordenar y enviar las peticiones a los discos | Latencia de lecturas y escrituras | [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md) |
| **Red** | Pila TCP/IP, sockets | Conexiones de clientes, replicación | Semana 10 |
| **Comunicación entre procesos (IPC)** | Memoria compartida, semáforos, señales, *pipes* | SGA, `shared_buffers`, sincronización interna de los motores | Este documento |
| **Seguridad** | Usuarios, permisos, capacidades, SELinux | Propietario de los archivos, aislamiento | [S9D3](S9D3_USUARIOS_PERMISOS.md) |
| **Grupos de control (cgroups) y espacios de nombres** | Limitar y aislar recursos | Contenedores, límites de memoria y CPU | [S9D5](S9D5_MEMORIA_CPU.md) |

### 2.5. Procesos, hilos y memoria virtual (introducción)

Algunos conceptos que se desarrollan en los días siguientes, pero que son necesarios desde ahora:

- **Proceso:** un programa en ejecución, con su propio espacio de memoria virtual, identificado por un **PID**. PostgreSQL usa un proceso por conexión más procesos auxiliares; Oracle, en Linux, usa por defecto también procesos (en modo de servidor dedicado), con la opción de un modelo de hilos (`THREADED_EXECUTION`).
- **Hilo** (*thread*): un flujo de ejecución dentro de un proceso, que comparte su memoria. Para el kernel de Linux, procesos e hilos son **tareas** (*tasks*) planificadas de la misma forma.
- **Memoria virtual:** cada proceso ve un espacio de direcciones propio; el kernel traduce las direcciones virtuales a memoria física en unidades llamadas **páginas** (normalmente de 4 KB), usando **tablas de páginas**. Varios procesos pueden compartir las mismas páginas físicas: así funciona la **memoria compartida** de las bases de datos.
- **Caché de páginas** (*page cache*): la memoria que el kernel usa para guardar el contenido de los archivos leídos y escritos recientemente. Es la razón por la que un servidor Linux parece tener "poca memoria libre": la memoria no usada por los programas se usa como caché.

### 2.6. Comunicación entre procesos: memoria compartida y semáforos

Los motores de bases de datos se componen de **muchos procesos** que deben compartir datos (la caché de bloques, el registro de transacciones en memoria, las estructuras de bloqueos) y coordinarse. Para ello usan los mecanismos de **IPC** del kernel:

| Mecanismo | Descripción | Uso en PostgreSQL | Uso en Oracle |
| --- | --- | --- | --- |
| **Memoria compartida System V** | Segmentos creados con `shmget`, identificados por una clave; persisten hasta que se eliminan; limitados por `kernel.shmmax`, `shmall`, `shmmni` | Un segmento **pequeño** (para detectar procesos huérfanos de una instancia anterior) | **SGA** cuando se usa ASMM o tamaños manuales (con páginas enormes) |
| **Memoria compartida POSIX / `mmap`** | Mapeo de memoria anónima compartida o de archivos en `/dev/shm` | **`shared_buffers`** y demás memoria compartida principal (desde 9.3, `shared_memory_type = mmap` por defecto) | SGA con **AMM** (`MEMORY_TARGET`), mediante archivos en `/dev/shm` |
| **Semáforos System V** | Contadores para sincronizar procesos; limitados por `kernel.sem` | Por defecto, semáforos POSIX sin nombre en Linux; System V en otras plataformas | Sí: limitados por `kernel.sem` |
| **Futex** | Mecanismo rápido de sincronización en espacio de usuario con ayuda del kernel | Usado por los semáforos POSIX | Usado internamente |
| **Señales** | Notificaciones asíncronas entre procesos | Para comunicar el postmaster y los procesos hijos (`SIGHUP` para recargar configuración, `SIGTERM`...) | Para procesos de la instancia |

Las herramientas `ipcs` (listar segmentos y semáforos System V) e `ipcrm` (eliminarlos) son útiles para diagnosticar recursos huérfanos tras una caída de una instancia Oracle.

### 2.7. Parámetros del kernel

El comportamiento del kernel se ajusta con **parámetros** expuestos en el sistema de archivos virtual **`/proc/sys/`**, que se consultan y modifican con **`sysctl`**:

```bash
sysctl kernel.shmmax                     # leer un parámetro
sysctl -w vm.swappiness=1                # cambiarlo en caliente (se pierde al reiniciar)
sysctl -a | grep -E '^kernel\.sem'       # listar
```

Para que los cambios sean **permanentes**, se escriben en archivos de `/etc/sysctl.d/` (por ejemplo, `/etc/sysctl.d/97-oracle-database.conf`) y se cargan con `sysctl --system`.

Las familias de parámetros más relevantes para un DBA son:

| Prefijo | Ámbito |
| --- | --- |
| `kernel.*` | Memoria compartida y semáforos (`shmmax`, `shmall`, `shmmni`, `sem`), comportamiento general (`panic_on_oops`, `numa_balancing`) |
| `vm.*` | Memoria virtual: intercambio (`swappiness`), escritura de páginas sucias (`dirty_*`), sobreasignación (`overcommit_*`), páginas enormes (`nr_hugepages`) |
| `fs.*` | Sistemas de archivos: archivos abiertos (`file-max`), E/S asíncrona (`aio-max-nr`) |
| `net.*` | Red: puertos efímeros (`ip_local_port_range`), búferes de sockets (`rmem_*`, `wmem_*`), *keepalive* |

### 2.8. Límites de recursos por proceso

Además de los parámetros globales del kernel, cada proceso tiene **límites de recursos** (*resource limits*, `rlimits`), heredados de su proceso padre:

| Límite | Significado | Relevancia |
| --- | --- | --- |
| `nofile` | Número máximo de **descriptores de archivo** abiertos (archivos y sockets) | Oracle abre muchos archivos de datos; cada conexión es un socket |
| `nproc` | Número máximo de procesos (tareas) del usuario | Un proceso (o varios) por conexión |
| `stack` | Tamaño de la pila | Oracle exige un mínimo |
| `memlock` | Memoria que puede **bloquearse** en RAM (no intercambiable) | Necesario para usar **páginas enormes** con la SGA de Oracle |
| `core` | Tamaño de los volcados de memoria (*core dumps*) | Diagnóstico de caídas |

Cada límite tiene un valor **blando** (*soft*, el vigente, que el proceso puede subir hasta el duro) y un valor **duro** (*hard*, el máximo). Se consultan con `ulimit -a` (en el intérprete actual) o en `/proc/<PID>/limits` (para un proceso en ejecución).

Dónde se configuran:

- **`/etc/security/limits.conf`** y `/etc/security/limits.d/*.conf`: aplicados por PAM a las **sesiones de inicio** de usuario (por ejemplo, al conectarse como `oracle` por SSH).
- **Unidades de `systemd`** (`LimitNOFILE=`, `LimitNPROC=`, `LimitMEMLOCK=`...): aplicadas a los **servicios** que arranca `systemd`, que **no** leen `limits.conf`. Un error frecuente es configurar los límites en `limits.conf` y arrancar la base de datos como servicio de `systemd`, que no los recibe ([S9D2](S9D2_PROCESOS_SERVICIOS.md)).

---

## 3. Arquitectura y componentes

### 3.1. Cómo usa el kernel un motor de base de datos

```text
┌──────────────────────────── Espacio de usuario ──────────────────────────────┐
│  Procesos de PostgreSQL / Oracle (postmaster, backends, DBWn, LGWR...)        │
│      │ memoria compartida (mmap / shm)   │ read/write/fsync   │ sockets       │
└──────┼───────────────────────────────────┼────────────────────┼──────────────┘
       ▼ llamadas al sistema               ▼                    ▼
┌──────────────────────────── Kernel de Linux ─────────────────────────────────┐
│  Planificador │ Memoria virtual + caché de páginas │ VFS → ext4/XFS          │
│  IPC          │ OOM killer, huge pages, swap       │ capa de bloques, E/S     │
│  Red TCP/IP   │ cgroups, namespaces                │ controladores            │
└──────────────────────────────────────────────────────────────────────────────┘
       ▼
   CPU · RAM · discos (NVMe, SAN) · interfaces de red
```

Cada operación de la base de datos atraviesa el kernel:

| Operación de la base de datos | Lo que ocurre en el kernel |
| --- | --- |
| Un cliente se conecta | La pila de red acepta la conexión TCP; el proceso padre crea un proceso hijo (`fork`) |
| Se lee un bloque que no está en la caché de la base | `pread` → VFS → caché de páginas (si está, se copia desde la memoria; si no, la capa de bloques lo lee del disco) |
| Se confirma una transacción | Escritura del WAL o del redo (`write`) + **`fsync`/`fdatasync`**: el kernel envía los datos al disco y espera la confirmación del dispositivo |
| El proceso de escritura de fondo escribe bloques sucios | `pwrite` en la caché de páginas; el kernel los envía al disco en segundo plano o en el `fsync` del checkpoint |
| La base usa memoria compartida | El kernel mapea las mismas páginas físicas en todos los procesos |
| Un proceso espera un bloqueo | Duerme en un semáforo o futex; el planificador ejecuta otro proceso |

### 3.2. La caché de páginas y el doble almacenamiento

Cuando PostgreSQL lee o escribe un archivo de datos con E/S normal (*buffered I/O*), los datos pasan por la **caché de páginas** del kernel. Como PostgreSQL tiene además su propia caché (`shared_buffers`), un mismo bloque puede estar **dos veces** en memoria: en `shared_buffers` y en la caché de páginas (*double buffering*). Por eso, en PostgreSQL:

- `shared_buffers` se dimensiona habitualmente en una fracción de la RAM (del orden del 25 %), dejando el resto al kernel, que actúa como caché de segundo nivel.
- El parámetro `effective_cache_size` informa al optimizador de cuánta caché (de la base más la del kernel) se espera disponible.
- PostgreSQL 18 introduce un **subsistema de E/S asíncrona** (`io_method`, con las opciones `worker` y, en Linux, **`io_uring`**), y el uso de E/S directa (sin caché de páginas) está en evolución para versiones posteriores.

**Oracle**, en cambio, suele usar **E/S directa** (`O_DIRECT`, con `FILESYSTEMIO_OPTIONS = SETALL` o `DIRECTIO`) y **E/S asíncrona** (`libaio`), o su propio gestor de almacenamiento **ASM** sobre dispositivos de bloques: los datos no pasan por la caché de páginas, y la **SGA** (*buffer cache*) es la caché principal, por lo que suele dimensionarse mucho más grande en proporción a la RAM.

Este contraste se desarrolla en [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md) y [S9D5](S9D5_MEMORIA_CPU.md).

### 3.3. `fsync` y la durabilidad

La durabilidad de una transacción ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 4.1) depende de una llamada al sistema: **`fsync`** (o `fdatasync`), que pide al kernel que escriba en el dispositivo los datos modificados de un archivo y **espere** a que el dispositivo confirme. Detalles críticos:

- La latencia de `fsync` determina la latencia del `COMMIT`: discos NVMe o controladoras con caché protegida por batería dan latencias de decenas de microsegundos a pocos milisegundos; discos sin caché segura, mucho más.
- Si el dispositivo o la controladora **mienten** (confirman escrituras que solo están en una caché volátil), una caída de corriente puede perder datos confirmados o corromper la base ([S4D2](S4D2_INTEGRIDAD.md), sección 4.4).
- Comportamiento ante **errores** de `fsync`: en Linux, si una escritura en segundo plano falla, el kernel puede **descartar** las páginas sucias y marcar el error una sola vez; un nuevo `fsync` posterior puede devolver éxito aunque los datos no se escribieron. En 2018 se descubrió que PostgreSQL reintentaba `fsync` tras un fallo suponiendo que los datos seguían pendientes (el llamado *fsyncgate*); desde entonces, PostgreSQL **detiene la instancia (PANIC)** ante un error de `fsync` y fuerza la recuperación desde el WAL (parámetro `data_sync_retry = off` por defecto).

### 3.4. El OOM killer

Linux, por defecto, permite que los procesos **reserven más memoria virtual** de la que existe físicamente (**sobreasignación**, *overcommit*), confiando en que no la usarán toda a la vez. Si finalmente la memoria física y el intercambio se agotan, el kernel activa el **OOM killer** (*Out Of Memory killer*), que elige un proceso según una puntuación (principalmente, cuánta memoria usa) y lo **termina** con `SIGKILL`.

Para una base de datos, las consecuencias son graves:

- **PostgreSQL:** si el OOM killer mata un proceso backend, el postmaster detecta que un proceso hijo murió de forma anómala mientras podía tener la memoria compartida en un estado inconsistente, **termina todas las conexiones** y ejecuta una **recuperación** desde el WAL. Si mata al propio **postmaster**, la instancia se detiene.
- **Oracle:** si mata un proceso de segundo plano crítico (PMON, LGWR, DBWn, SMON...), la **instancia se cae**.

Medidas habituales:

- Dimensionar la memoria correctamente y vigilarla ([S9D5](S9D5_MEMORIA_CPU.md)).
- En servidores dedicados a PostgreSQL, la documentación recomienda **`vm.overcommit_memory = 2`** (sin sobreasignación: las reservas que excedan el límite fallan con un error en el proceso que las pide, en lugar de activar el OOM killer más tarde), junto con un `vm.overcommit_ratio` adecuado.
- Proteger el proceso principal de la base ajustando su **`oom_score_adj`** (por ejemplo, `-1000` para el postmaster en la unidad de `systemd`, `OOMScoreAdjust=-1000`), dejando que los procesos hijos puedan ser elegidos (variable `PG_OOM_ADJUST_FILE`).
- Revisar el **log del kernel** tras caídas inexplicables: el OOM killer deja un mensaje `Out of memory: Killed process ...`.

### 3.5. Interfaces de observación del kernel

| Interfaz | Contenido | Ejemplos |
| --- | --- | --- |
| **`/proc`** | Sistema de archivos virtual con información de procesos y del sistema | `/proc/meminfo`, `/proc/cpuinfo`, `/proc/<PID>/status`, `/proc/<PID>/limits`, `/proc/<PID>/io`, `/proc/sys/...` |
| **`/sys`** (sysfs) | Dispositivos, controladores y parámetros de subsistemas | `/sys/block/<disco>/queue/scheduler`, `/sys/kernel/mm/transparent_hugepage/enabled` |
| **Log del kernel** | Mensajes del kernel: errores de hardware y de disco, OOM killer, avisos | `dmesg -T`, `journalctl -k` |
| **`uname`** | Versión del kernel y arquitectura | `uname -r`, `uname -a` |
| Herramientas de rendimiento | Contadores y trazas | `vmstat`, `iostat`, `mpstat`, `sar`, `top`, `perf`, `strace`, herramientas eBPF (`bpftrace`, `bcc`) |

### 3.6. Distribuciones y certificación

| Motor | Plataformas Linux de referencia |
| --- | --- |
| **Oracle Database 19c** | Oracle Linux 7, 8 y 9 (con UEK o con el kernel compatible con Red Hat); Red Hat Enterprise Linux 7, 8 y 9; SUSE Linux Enterprise Server 12 y 15 (según la actualización de 19c) |
| **Oracle Database 23ai/26ai** | Oracle Linux 8 y 9; Red Hat Enterprise Linux 8 y 9 |
| **PostgreSQL** | Prácticamente cualquier distribución actual; paquetes oficiales de la comunidad para las familias Red Hat (repositorio PGDG con `dnf`) y Debian/Ubuntu (repositorio `apt.postgresql.org`) |

La **certificación** de Oracle importa: el soporte de Oracle puede exigir que el problema se reproduzca en una combinación certificada (versión de la base, del sistema operativo y del kernel). La matriz exacta se consulta en la documentación de instalación y en *My Oracle Support*, y cambia con cada actualización trimestral.

Oracle Linux ofrece dos kernels:

- **RHCK** (*Red Hat Compatible Kernel*): el mismo kernel que Red Hat Enterprise Linux.
- **UEK** (*Unbreakable Enterprise Kernel*): un kernel más reciente, mantenido por Oracle, con optimizaciones para sus productos y soporte para funciones como **Ksplice** (aplicación de parches de seguridad del kernel **sin reiniciar**).

### 3.7. Paquetes de preinstalación de Oracle

Para simplificar la preparación del sistema, Oracle distribuye los paquetes **`oracle-database-preinstall-19c`** y **`oracle-database-preinstall-23ai`** (en Oracle Linux, y adaptables a Red Hat). Al instalarlos:

- Instalan las **dependencias** de software necesarias.
- Crean el usuario **`oracle`** y los grupos `oinstall`, `dba`, etc. ([S9D3](S9D3_USUARIOS_PERMISOS.md)).
- Configuran los **parámetros del kernel** en `/etc/sysctl.d/`.
- Configuran los **límites de recursos** en `/etc/security/limits.d/`.
- Ajustan otros valores recomendados (por ejemplo, la configuración de arranque del kernel).

Son el punto de partida recomendado; el DBA debe **revisar** lo que configuran y completar lo que depende de cada servidor (por ejemplo, el número de páginas enormes según el tamaño de la SGA).

---

## 4. Funcionamiento interno

### 4.1. Ciclo de una llamada al sistema

Cuando un proceso de la base ejecuta `pread()` para leer un bloque:

1. La función de `glibc` coloca el número de la llamada y sus argumentos en registros del procesador y ejecuta la instrucción de llamada al sistema.
2. El procesador cambia a **modo kernel** y salta al punto de entrada del kernel.
3. El kernel valida los argumentos (descriptor de archivo válido, dirección de memoria del proceso accesible).
4. El VFS identifica el sistema de archivos y busca las páginas en la **caché de páginas**:
   - Si están (*acierto de caché*), copia los datos al búfer del proceso.
   - Si no, pide la lectura a la **capa de bloques**; el proceso **se duerme** (estado `D`, espera ininterrumpible de E/S) hasta que el disco responde, y el planificador ejecuta otros procesos mientras tanto.
5. Al terminar, el kernel devuelve el resultado y el procesador vuelve a **modo usuario**.

El tiempo que los procesos pasan en el kernel aparece como `%sy` (*system*) en herramientas como `top` y `mpstat`; el tiempo esperando E/S, como `%wa` (*iowait*). Un `%sy` muy alto en un servidor de base de datos puede indicar problemas como contención en la gestión de memoria (por ejemplo, la compactación de páginas enormes transparentes) o un número excesivo de procesos.

### 4.2. Memoria compartida de PostgreSQL

Al arrancar, el **postmaster** de PostgreSQL:

1. Calcula el tamaño de la memoria compartida necesaria (`shared_buffers` más estructuras de bloqueos, WAL, procesos, etc.; consultable con `SHOW shared_memory_size` y `shared_memory_size_in_huge_pages` desde la versión 15).
2. La reserva como memoria **anónima compartida** con `mmap` (por defecto), opcionalmente en **páginas enormes** (`huge_pages = try | on | off`).
3. Crea además un pequeño segmento **System V** que sirve como "candado": si al arrancar encuentra un segmento de una instancia anterior que todavía tiene procesos conectados, se niega a arrancar, evitando que dos instancias usen el mismo directorio de datos.
4. Los procesos hijos (creados con `fork`) heredan el mapeo de la memoria compartida.

Gracias al uso de `mmap`, PostgreSQL moderno ya no requiere ajustar `kernel.shmmax` ni `shmall` (a diferencia de versiones anteriores a la 9.3), salvo valores extremadamente bajos.

### 4.3. Memoria compartida y semáforos de Oracle

Al arrancar la instancia, Oracle:

1. Reserva la **SGA**:
   - Con **ASMM** (`SGA_TARGET`) o tamaños manuales: como segmentos de **memoria compartida System V** (`shmget`), que deben caber en `kernel.shmmax` (tamaño máximo de un segmento; si la SGA es mayor, se usan varios segmentos), `kernel.shmall` (total de páginas de memoria compartida del sistema) y `kernel.shmmni` (número máximo de segmentos). Con páginas enormes configuradas, se usan esas páginas (parámetro `USE_LARGE_PAGES`).
   - Con **AMM** (`MEMORY_TARGET`): como archivos en **`/dev/shm`** (memoria compartida POSIX), lo que es **incompatible con las páginas enormes**. Por eso, en servidores Linux con SGA grandes, la recomendación habitual es **ASMM con páginas enormes** y no AMM.
2. Reserva **semáforos** System V para la sincronización de sus procesos, según el parámetro `PROCESSES`; deben caber en `kernel.sem` (cuatro valores: semáforos por conjunto, total de semáforos, operaciones por llamada y número de conjuntos).
3. Arranca sus procesos de segundo plano.

Si los parámetros del kernel son insuficientes, el arranque falla con errores como `ORA-27102: out of memory` (no se pudo reservar la memoria compartida) o `ORA-27300`/`ORA-27301`/`ORA-27302` con detalles de la llamada al sistema que falló (por ejemplo, `semget`).

### 4.4. Valores típicos de los parámetros del kernel

Los valores mínimos de Oracle (aplicados por el paquete de preinstalación) y las recomendaciones habituales para PostgreSQL son:

| Parámetro | Oracle (mínimo documentado o valor del paquete de preinstalación) | PostgreSQL | Significado |
| --- | --- | --- | --- |
| `kernel.shmmax` | Mitad de la RAM o más (el paquete suele fijar un valor muy alto) | Sin requisito especial (usa `mmap`) | Tamaño máximo de un segmento System V, en bytes |
| `kernel.shmall` | Suficiente para la SGA total (en páginas) | Sin requisito especial | Total de memoria compartida System V, en páginas |
| `kernel.shmmni` | 4096 | — | Número máximo de segmentos |
| `kernel.sem` | `250 32000 100 128` | Sin requisito en Linux moderno | Semáforos: por conjunto, total, operaciones, conjuntos |
| `fs.file-max` | 6815744 | Suficiente para las conexiones y archivos | Máximo de descriptores de archivo del sistema |
| `fs.aio-max-nr` | 1048576 | Relevante con E/S asíncrona | Peticiones de E/S asíncrona simultáneas |
| `net.ipv4.ip_local_port_range` | `9000 65500` | Según el número de conexiones salientes | Rango de puertos efímeros |
| `net.core.rmem_default/max`, `wmem_default/max` | 262144 / 4194304 y 262144 / 1048576 | Ajuste según la red | Búferes de sockets |
| `vm.swappiness` | Valores bajos (1–10) habituales | Valores bajos (1–10) habituales | Tendencia del kernel a intercambiar memoria de procesos |
| `vm.overcommit_memory` | 0 (por defecto) | **2** recomendado en servidores dedicados | Política de sobreasignación |
| `vm.nr_hugepages` | Según el tamaño de la SGA | Según `shared_memory_size_in_huge_pages` | Número de páginas enormes reservadas |
| `vm.dirty_background_ratio` / `vm.dirty_ratio` (o `*_bytes`) | Ajuste según la carga | Valores bajos para evitar ráfagas de escritura | Cuándo empieza el kernel a escribir páginas sucias en segundo plano y cuándo bloquea a los procesos que escriben |

Los valores concretos deben tomarse de la **documentación de instalación** de la versión exacta (y, en Oracle, del paquete de preinstalación) y ajustarse al hardware del servidor; la tabla es orientativa.

### 4.5. Páginas enormes y páginas enormes transparentes

Las **páginas enormes** (*huge pages*, de 2 MB o 1 GB en x86-64, frente a las páginas normales de 4 KB) reducen el tamaño de las **tablas de páginas** y los fallos de la caché de traducción de direcciones (TLB) cuando hay mucha memoria compartida entre muchos procesos:

- Con una SGA de 64 GB en páginas de 4 KB y 500 procesos, las tablas de páginas pueden ocupar **decenas de gigabytes** (cada proceso mapea la SGA completa con sus propias entradas). Con páginas de 2 MB, el consumo es una fracción mínima.
- Las páginas enormes se **reservan** al arrancar (o en caliente, si hay memoria contigua) con `vm.nr_hugepages`, no se intercambian a disco y se usan con `huge_pages = on` (PostgreSQL) o `USE_LARGE_PAGES = ONLY | TRUE` (Oracle).

Las **páginas enormes transparentes** (*Transparent Huge Pages*, THP) son un mecanismo distinto: el kernel intenta usar páginas grandes **automáticamente** para la memoria de los procesos y las **compacta** en segundo plano. Para bases de datos, THP suele causar **pausas y latencias impredecibles** (compactación, división de páginas), por lo que tanto **Oracle** como la comunidad de **PostgreSQL** recomiendan **desactivarlas** (`/sys/kernel/mm/transparent_hugepage/enabled = never`, normalmente mediante un parámetro de arranque del kernel `transparent_hugepage=never`).

El dimensionamiento y la configuración de las páginas enormes se desarrolla en [S9D5](S9D5_MEMORIA_CPU.md).

### 4.6. Del arranque del kernel al servicio de la base de datos

1. El firmware (UEFI/BIOS) carga el **cargador de arranque** (GRUB 2).
2. GRUB carga el **kernel** y su imagen inicial de arranque (*initramfs*), con los **parámetros de arranque** (por ejemplo, `transparent_hugepage=never`, `numa=off`, opciones de consola).
3. El kernel inicializa el hardware, monta el sistema de archivos raíz y arranca el primer proceso de usuario: **`systemd`** (PID 1).
4. `systemd` aplica los parámetros de `sysctl` (`systemd-sysctl.service`), monta los sistemas de archivos, configura la red y arranca los **servicios**, incluido el de la base de datos si está habilitado ([S9D2](S9D2_PROCESOS_SERVICIOS.md)).

Los parámetros de arranque vigentes se ven en `/proc/cmdline`, y se modifican con `grubby` (familia Red Hat) o editando `/etc/default/grub` y regenerando la configuración de GRUB.

---

## 5. Conceptos técnicos importantes

### 5.1. Versiones del kernel y actualizaciones

- `uname -r` muestra la versión del kernel en ejecución (por ejemplo, `5.14.0-427.el9.x86_64` en RHEL 9, o `5.15.0-200.el9uek.x86_64` con UEK 7).
- Las distribuciones empresariales **mantienen una versión base** del kernel durante todo el ciclo de vida de la versión mayor, a la que **retroportan** correcciones y funciones. Por eso un "kernel 5.14" de RHEL 9 puede tener funciones que, en el kernel oficial, aparecieron mucho después.
- Actualizar el kernel requiere normalmente **reiniciar** el servidor (salvo tecnologías de parcheo en caliente como **Ksplice** en Oracle Linux o **kpatch**/**Livepatch** en otras distribuciones, para correcciones de seguridad).
- Las actualizaciones de kernel pueden cambiar comportamientos relevantes (planificador, gestión de memoria, controladores de almacenamiento). El DBA debe estar informado, probarlas en entornos no productivos y vigilar el rendimiento tras aplicarlas.

### 5.2. Planificador de CPU (introducción)

El planificador decide qué tarea se ejecuta en cada CPU y durante cuánto tiempo:

- Linux usó durante muchos años el **CFS** (*Completely Fair Scheduler*), que reparte la CPU de forma proporcional según la prioridad (*nice*) de cada tarea. Desde el kernel **6.6**, el planificador por defecto es **EEVDF** (*Earliest Eligible Virtual Deadline First*), su sucesor. Las distribuciones empresariales actuales con kernels 5.x siguen usando CFS.
- En servidores con varios procesadores físicos, la arquitectura **NUMA** (*Non-Uniform Memory Access*) hace que el acceso a la memoria de otro nodo sea más lento; el kernel intenta ejecutar los procesos cerca de su memoria (balanceo NUMA automático, `kernel.numa_balancing`), lo que para bases de datos con grandes áreas de memoria compartida puede tener efectos adversos.

Se desarrolla en [S9D5](S9D5_MEMORIA_CPU.md).

### 5.3. Grupos de control y contenedores

Los **grupos de control** (*cgroups*, versión 2 en las distribuciones actuales) permiten **limitar y medir** los recursos (CPU, memoria, E/S, número de procesos) de un conjunto de procesos. Los **espacios de nombres** (*namespaces*) permiten **aislarlos** (ver solo sus propios procesos, su propia red, su propio sistema de archivos). Juntos son la base de los **contenedores** (Docker, Podman, Kubernetes).

Para el DBA:

- `systemd` coloca cada servicio en su propio cgroup y permite limitar sus recursos (`MemoryMax=`, `CPUQuota=`).
- Una base de datos en un contenedor con un **límite de memoria** puede ser terminada por el OOM killer **del cgroup** al superarlo, aunque el servidor tenga memoria libre.
- Los parámetros de `sysctl` del espacio `kernel.*` y `vm.*` son, en general, **globales del host**: no pueden ajustarse desde dentro de un contenedor sin privilegios, lo que condiciona la ejecución de Oracle o PostgreSQL en contenedores.

### 5.4. SELinux

**SELinux** (*Security-Enhanced Linux*) es un módulo de seguridad del kernel que aplica **control de acceso obligatorio** (*Mandatory Access Control*): además de los permisos tradicionales de usuario y grupo, cada proceso y cada archivo tienen una **etiqueta**, y una política define qué etiquetas pueden acceder a cuáles. Está activo por defecto (`enforcing`) en las distribuciones de la familia Red Hat.

Implicaciones para el DBA:

- Mover el directorio de datos de PostgreSQL a una ubicación no estándar o usar un puerto distinto requiere ajustar las **etiquetas** (`semanage fcontext`, `restorecon`, `semanage port`); si no, SELinux impide el acceso aunque los permisos tradicionales sean correctos.
- Los rechazos de SELinux se registran en el log de auditoría (`/var/log/audit/audit.log`, consultable con `ausearch -m AVC`).
- Desactivar SELinux "para que funcione" es una mala práctica de seguridad; lo correcto es configurar las etiquetas. Se desarrolla en [S9D3](S9D3_USUARIOS_PERMISOS.md).

### 5.5. Responsabilidades compartidas

| Tarea | Administrador de sistemas | DBA |
| --- | --- | --- |
| Instalación y actualización del sistema operativo y del kernel | Responsable | Informado; valida la certificación y prueba la base de datos |
| Parámetros del kernel y límites | Aplica | **Define los requisitos** según la base y verifica |
| Páginas enormes, THP, NUMA | Aplica | **Calcula y verifica** |
| Sistemas de archivos y opciones de montaje | Responsable | Define requisitos (separación de datos y registros, opciones) |
| Monitoreo del sistema | Responsable | Consume las métricas y correlaciona con la base |
| Diagnóstico de incidentes (OOM, E/S, red) | Colabora | Colabora; aporta el punto de vista de la base |

---

## 6. Ejemplos ilustrativos

### 6.1. Identificar el sistema y el kernel

```bash
cat /etc/os-release              # distribución y versión
uname -r                         # versión del kernel en ejecución
cat /proc/cmdline                # parámetros con los que arrancó el kernel
nproc; lscpu | head -20          # CPU: núcleos, sockets, nodos NUMA
free -h                          # memoria total, usada, caché y swap
```

Es el primer conjunto de comandos al recibir un servidor nuevo o al empezar a diagnosticar un incidente.

### 6.2. Parámetros del kernel para un servidor Oracle

```ini
# /etc/sysctl.d/97-oracle-database.conf (orientativo; usar los valores del paquete de preinstalación
# y de la documentación de la versión instalada, ajustados al servidor)
fs.file-max = 6815744
fs.aio-max-nr = 1048576
kernel.sem = 250 32000 100 128
kernel.shmmni = 4096
kernel.shmall = 1073741824
kernel.shmmax = 4398046511104
kernel.panic_on_oops = 1
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
net.ipv4.ip_local_port_range = 9000 65500
vm.swappiness = 1
vm.nr_hugepages = 24600          # calculado para una SGA de unos 48 GB en páginas de 2 MB, con margen
```

```bash
sudo sysctl --system             # aplicar todos los archivos de configuración
sysctl kernel.sem vm.nr_hugepages
grep -i huge /proc/meminfo       # HugePages_Total, HugePages_Free, Hugepagesize
```

`kernel.shmall` se expresa en **páginas** (normalmente de 4 KB) y `kernel.shmmax` en **bytes**: confundir las unidades es un error frecuente.

### 6.3. Parámetros del kernel para un servidor PostgreSQL dedicado

```ini
# /etc/sysctl.d/90-postgresql.conf (orientativo)
vm.overcommit_memory = 2         # sin sobreasignación: evita que intervenga el OOM killer
vm.overcommit_ratio = 90         # porcentaje de RAM (más swap) que puede reservarse; ajustar al servidor
vm.swappiness = 1
vm.dirty_background_bytes = 268435456    # 256 MB: escritura de páginas sucias en segundo plano más temprana
vm.dirty_bytes = 1073741824              # 1 GB: límite antes de bloquear a quien escribe
vm.nr_hugepages = 8400                    # según shared_memory_size_in_huge_pages
```

```sql
-- PostgreSQL 15+: memoria compartida necesaria en páginas enormes (con la configuración actual)
SHOW shared_memory_size_in_huge_pages;
```

```bash
# La consulta anterior también puede hacerse sin arrancar la instancia:
postgres -D /var/lib/pgsql/17/data -C shared_memory_size_in_huge_pages
```

Con `vm.overcommit_memory = 2`, el límite de memoria reservable es `swap + RAM × overcommit_ratio / 100`; si es demasiado bajo, los procesos (incluidos los de la base) recibirán errores de "out of memory" al reservar memoria. Debe calcularse según la memoria total del servidor y el resto del software que ejecuta.

### 6.4. Límites de recursos

```ini
# /etc/security/limits.d/oracle-database-preinstall-19c.conf (extracto)
oracle   soft   nofile    1024
oracle   hard   nofile    65536
oracle   soft   nproc     16384
oracle   hard   nproc     16384
oracle   soft   stack     10240
oracle   hard   stack     32768
oracle   hard   memlock   134217728     # en KB; debe permitir bloquear la SGA en páginas enormes
oracle   soft   memlock   134217728
```

```ini
# Unidad de systemd para PostgreSQL: los servicios NO leen limits.conf
# /etc/systemd/system/postgresql-17.service.d/override.conf
[Service]
LimitNOFILE=65536
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0
```

```bash
# Verificar los límites efectivos de un proceso en ejecución (por ejemplo, el postmaster)
cat /proc/$(head -1 /var/lib/pgsql/17/data/postmaster.pid)/limits
```

El ajuste de `OOMScoreAdjust=-1000` protege al postmaster frente al OOM killer, y las variables `PG_OOM_ADJUST_*` hacen que los procesos hijos vuelvan a un valor normal, de modo que, si hay que matar algo, sea una conexión y no el proceso principal.

### 6.5. Desactivar las páginas enormes transparentes

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled      # [always] madvise never  → activas
# Desactivación permanente mediante parámetro de arranque (familia Red Hat):
sudo grubby --update-kernel=ALL --args="transparent_hugepage=never"
# Tras reiniciar:
cat /sys/kernel/mm/transparent_hugepage/enabled      # always madvise [never]
```

### 6.6. Diagnóstico de una caída por el OOM killer

```bash
journalctl -k --since "2026-12-10 02:00" | grep -iE "out of memory|oom-kill|killed process"
dmesg -T | grep -i -A5 "out of memory"
```

```text
Out of memory: Killed process 48211 (postgres) total-vm:18432000kB, anon-rss:9120000kB, ...
```

```text
-- En el log de PostgreSQL, a la misma hora:
LOG:  server process (PID 48211) was terminated by signal 9: Killed
LOG:  terminating any other active server processes
LOG:  all server processes terminated; reinitializing
LOG:  database system was not properly shut down; automatic recovery in progress
```

La secuencia muestra el patrón típico: el kernel mató un backend que había crecido mucho (quizás una consulta con mucha memoria de trabajo; [S5D1](S5D1_JOIN_AVANZADOS.md), sección 4.7), y PostgreSQL reinició todas las conexiones y se recuperó desde el WAL. La investigación sigue por la consulta que ejecutaba ese proceso y por el dimensionamiento de `work_mem` y de la memoria del servidor.

### 6.7. Recursos IPC de Oracle

```bash
ipcs -m          # segmentos de memoria compartida System V (propietario oracle, tamaño de la SGA)
ipcs -s          # conjuntos de semáforos
sysresv          # utilidad de Oracle: identifica los recursos IPC de la instancia del ORACLE_SID actual
```

Si una instancia Oracle se cae de forma anómala y no consigue arrancar porque quedaron segmentos huérfanos, `sysresv` identifica cuáles pertenecen a la instancia y, una vez confirmado que no hay procesos de esa instancia activos, pueden liberarse con `ipcrm`. Es una operación delicada que debe hacerse solo con certeza de a qué instancia pertenecen los recursos.

### 6.8. Observar las llamadas al sistema de un proceso

```bash
# Resumen de llamadas al sistema de un backend de PostgreSQL durante 30 segundos
sudo timeout 30 strace -c -f -p 51234

# Tiempo de cada fsync/fdatasync del proceso de escritura del WAL
sudo strace -T -e trace=fsync,fdatasync -p $(pgrep -f "postgres: walwriter")
```

`strace` muestra cuántas veces y cuánto tiempo pasa un proceso en cada llamada al sistema. Tiene un **sobrecosto alto** (ralentiza mucho el proceso observado), por lo que se usa con precaución y por poco tiempo en producción; las herramientas basadas en **eBPF** (`bpftrace`, `bcc`) ofrecen información similar con mucho menos impacto.

---

## 7. Enfoque profesional DBA

- **Conocer la plataforma:** distribución, versión del kernel, CPU, memoria, NUMA y almacenamiento de cada servidor de base de datos, y su **certificación** para la versión de Oracle instalada.
- **Definir y verificar los requisitos del sistema operativo:** parámetros del kernel, límites de recursos (en `limits.conf` y en las unidades de `systemd`), páginas enormes, THP desactivadas, política de sobreasignación y protección frente al OOM killer. Partir de los paquetes de preinstalación de Oracle y de la documentación de PostgreSQL, y documentar cada valor y su justificación.
- **Verificar después de aplicar:** `sysctl`, `/proc/meminfo`, `/proc/<PID>/limits`, `/sys/kernel/mm/transparent_hugepage/enabled`, `/proc/cmdline`; la configuración escrita no siempre es la vigente.
- **Revisar el log del kernel** como parte de cualquier diagnóstico de caídas o lentitud: OOM killer, errores de E/S, errores de hardware, bloqueos de tareas (*hung task*).
- **Entender la relación entre la memoria de la base y la del kernel:** caché de páginas, doble almacenamiento en PostgreSQL, E/S directa en Oracle, tablas de páginas y páginas enormes.
- **Coordinarse con los administradores de sistemas** en actualizaciones del kernel, cambios de parámetros, parches de seguridad (incluidos los parches en caliente) y cambios de hardware, con pruebas previas en entornos no productivos.
- **Respetar la seguridad del sistema:** SELinux en modo `enforcing` con las etiquetas adecuadas, en lugar de desactivarlo.
- **Usar las herramientas de observación** del sistema (`vmstat`, `iostat`, `sar`, `perf`, `strace`, eBPF) para correlacionar la actividad de la base con el uso de recursos, con cuidado del sobrecosto en producción.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Parámetros del kernel por debajo de los mínimos de Oracle | Fallos al arrancar la instancia (`ORA-27102`, `ORA-273xx`) | Paquete de preinstalación; verificación con `sysctl` |
| `kernel.shmall` calculado en bytes en lugar de páginas | SGA que no cabe | Atención a las unidades |
| Cambios con `sysctl -w` sin persistirlos | Se pierden al reiniciar | Archivos en `/etc/sysctl.d/` |
| Límites en `limits.conf` con la base arrancada por `systemd` | Límites no aplicados | `LimitNOFILE=`, `LimitMEMLOCK=`, etc. en la unidad |
| `memlock` insuficiente con páginas enormes en Oracle | La SGA no usa páginas enormes (o no arranca con `USE_LARGE_PAGES = ONLY`) | `memlock` mayor que la SGA |
| THP activadas | Latencias y pausas impredecibles | `transparent_hugepage=never` |
| AMM (`MEMORY_TARGET`) en Linux con SGA grandes | Incompatible con páginas enormes | ASMM con páginas enormes |
| Sobreasignación de memoria por defecto | Intervención del OOM killer y caída o reinicio de la instancia | `vm.overcommit_memory = 2` (PostgreSQL dedicado), dimensionamiento, `oom_score_adj` |
| Base en un contenedor con límite de memoria | OOM del cgroup aunque el servidor tenga memoria | Dimensionar límites y memoria de la base de forma coherente |
| `vm.swappiness` alto | Intercambio de memoria de la base a disco | Valores bajos |
| Ignorar el log del kernel | Causas de caídas sin identificar | `journalctl -k`, `dmesg` en cada incidente |
| Controladoras o discos que confirman escrituras no persistentes | Pérdida de datos confirmados o corrupción | Hardware con caché protegida; verificar la configuración |
| Actualizaciones de kernel sin pruebas | Cambios de rendimiento o incompatibilidades | Pruebas previas; combinación certificada |
| SELinux desactivado para resolver un problema | Pérdida de una capa de seguridad | Configurar las etiquetas adecuadas |
| `strace` prolongado en producción | Degradación del proceso observado | Uso breve; preferir eBPF |
| Eliminación de recursos IPC sin certeza | Corrupción o caída de otra instancia | `sysresv` y verificación de procesos antes de `ipcrm` |

---

## 9. Resumen conceptual

- **Linux** es un kernel; las **distribuciones** lo empaquetan con bibliotecas, `systemd` y herramientas. Es la plataforma de referencia de PostgreSQL y de Oracle Database (con Oracle Linux y el kernel **UEK**).
- El **kernel** se ejecuta en **espacio del kernel** con acceso total al hardware; las bases de datos son procesos de **espacio de usuario** que piden servicios mediante **llamadas al sistema** (`read`, `write`, **`fsync`**, `mmap`, `semop`, `fork`...).
- Linux es un kernel **monolítico modular**: planificador, memoria virtual y caché de páginas, VFS y sistemas de archivos, capa de bloques, red, IPC, seguridad y cgroups.
- Los motores usan **memoria compartida** (PostgreSQL con `mmap`; Oracle con segmentos System V o `/dev/shm`) y **semáforos** para coordinar sus procesos.
- El kernel se ajusta con **parámetros** (`sysctl`, `/etc/sysctl.d/`) de las familias `kernel.*`, `vm.*`, `fs.*` y `net.*`, y cada proceso tiene **límites de recursos** (`nofile`, `nproc`, `memlock`, `stack`) configurados en `limits.conf` para las sesiones y en las **unidades de `systemd`** para los servicios.
- La **caché de páginas** almacena el contenido de los archivos: PostgreSQL la usa como caché de segundo nivel (doble almacenamiento), mientras que Oracle suele usar **E/S directa** y una SGA grande.
- La durabilidad depende de **`fsync`**; ante un error de `fsync`, PostgreSQL detiene la instancia y se recupera desde el WAL.
- El **OOM killer** termina procesos cuando se agota la memoria; para una base de datos, provoca reinicios de conexiones o caídas de la instancia. Se previene con dimensionamiento, `vm.overcommit_memory = 2` (PostgreSQL) y `oom_score_adj`.
- Las **páginas enormes** reducen el costo de gestionar grandes memorias compartidas; las **páginas enormes transparentes** deben **desactivarse** en servidores de bases de datos.
- `/proc`, `/sys`, `dmesg`/`journalctl -k`, `uname` y herramientas como `vmstat`, `perf`, `strace` y eBPF permiten **observar** el kernel.
- El DBA define y verifica los requisitos del sistema operativo, revisa el log del kernel en cada incidente y se coordina con los administradores de sistemas.

---

## Referencias y documentación oficial

### Linux y distribuciones

- [The Linux Kernel documentation](https://docs.kernel.org/)
- [Linux Kernel — Documentation for /proc/sys (sysctl)](https://docs.kernel.org/admin-guide/sysctl/index.html)
- [Linux Kernel — HugeTLB Pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
- [Linux Kernel — Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html)
- [Linux Kernel — Overcommit Accounting](https://docs.kernel.org/mm/overcommit-accounting.html)
- [Linux man-pages — syscalls(2), fsync(2), mmap(2), shmget(2), semget(2), getrlimit(2), proc(5)](https://man7.org/linux/man-pages/)
- [Red Hat Enterprise Linux 9 — Managing, monitoring, and updating the kernel](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/)
- [Oracle Linux — Documentación (UEK, Ksplice)](https://docs.oracle.com/en/operating-systems/oracle-linux/)
- [systemd — systemd.exec (límites de recursos de los servicios)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)

### PostgreSQL

- [PostgreSQL — Managing Kernel Resources (memoria compartida, semáforos, límites, sobreasignación, páginas enormes)](https://www.postgresql.org/docs/current/kernel-resources.html)
- [PostgreSQL — Linux Memory Overcommit](https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT)
- [PostgreSQL — Resource Consumption (`huge_pages`, `shared_memory_type`, `io_method`)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — Error Handling (`data_sync_retry`)](https://www.postgresql.org/docs/current/runtime-config-error-handling.html)
- [PostgreSQL Wiki — Fsync Errors](https://wiki.postgresql.org/wiki/Fsync_Errors)

### Oracle Database

- [Oracle Database 19c — Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/index.html)
- [Oracle Database 19c — Installation Guide for Linux: Configuring Kernel Parameters and Resource Limits](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/changing-kernel-parameter-values.html)
- [Oracle Database 19c — Installation Guide for Linux: Supported Oracle Linux and Red Hat Distributions](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/operating-system-checklist-for-oracle-database-installation-on-linux.html)
- [Oracle Database 19c — Administrator's Reference for Linux and UNIX: Configuring HugePages](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/administering-oracle-database-on-linux.html)
- [Oracle Database 23ai — Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/23/ladbi/)

# Archivos y sistemas de archivos en Linux

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia cómo Linux organiza y almacena los archivos, desde el punto de vista de un servidor de bases de datos: la jerarquía de directorios, los tipos de archivo, los **inodos** y los enlaces, la **pila de almacenamiento** (dispositivos de bloques, particiones, **LVM**, RAID, multipath, almacenamiento en red), los **sistemas de archivos** (XFS, ext4 y otros) y sus opciones de montaje, la **ruta de E/S** (caché de páginas, E/S directa y asíncrona, `fsync`, planificadores de E/S), la **distribución de los archivos** de PostgreSQL y Oracle (directorio de datos, WAL, tablespaces, OFA, ASM, área de recuperación), la gestión del espacio y el monitoreo de la E/S. Los fundamentos del kernel, la caché de páginas y `fsync` se introdujeron en [S9D1](S9D1_LINUX_KERNEL.md); los propietarios, permisos y SELinux de los archivos de la base, en [S9D3](S9D3_USUARIOS_PERMISOS.md); la memoria, en [S9D5](S9D5_MEMORIA_CPU.md). La arquitectura física de cada motor (archivos de datos, WAL, redo, archivos de control) se estudió en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y [S3D2](S3D2_ORACLE_ARQUITECTURA.md). Versiones de referencia: Oracle Linux 8/9, RHEL 8/9, SLES 15, Ubuntu LTS; PostgreSQL 17/18; Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Una base de datos es, en último término, un conjunto de **archivos** (o de bloques en dispositivos) en los que el motor guarda los datos, los registros de transacciones, la configuración y los metadatos. Todo lo que el motor promete (durabilidad, consistencia, rendimiento) depende de cómo el sistema operativo y el almacenamiento guardan y recuperan esos bytes.

Un **sistema de archivos** (*filesystem*) es la estructura con la que el sistema operativo organiza los datos en un dispositivo de almacenamiento: los convierte en archivos con nombre, organizados en directorios, con metadatos (propietario, permisos, tamaños, fechas) y con mecanismos para mantener la coherencia ante caídas.

Para un DBA, el almacenamiento es uno de los ámbitos más críticos:

- **Rendimiento:** la latencia de cada `COMMIT` es la latencia de una escritura sincronizada en el registro de transacciones; la velocidad de las consultas que no caben en memoria es la velocidad de lectura del almacenamiento.
- **Durabilidad:** la configuración del sistema de archivos, de las cachés de escritura de las controladoras y de los discos determina si una transacción confirmada sobrevive a un corte de corriente.
- **Disponibilidad:** un sistema de archivos **lleno** detiene la base de datos (PostgreSQL entra en pánico si no puede escribir el WAL; Oracle se bloquea si no puede archivar el redo). Es una de las causas más frecuentes de incidentes.
- **Diseño:** la separación de los datos, los registros de transacciones, los archivos archivados y las copias de seguridad en distintos volúmenes afecta al rendimiento, a la recuperación y al impacto de los fallos.
- **Operación:** ampliar volúmenes, mover archivos, preparar el almacenamiento para una nueva instancia o diagnosticar un disco lento son tareas que el DBA realiza o coordina constantemente.

---

## 2. Fundamentos y conceptos

### 2.1. La jerarquía de directorios

Linux organiza todos los archivos en un **árbol único** que parte de la raíz `/`, según el estándar **FHS** (*Filesystem Hierarchy Standard*). Los dispositivos y sistemas de archivos se **montan** en directorios de ese árbol.

| Directorio | Contenido | Relevancia para el DBA |
| --- | --- | --- |
| `/etc` | Configuración del sistema | `fstab`, `sysctl.d`, `security/limits.d`, `oratab`, configuración de PostgreSQL en Debian (`/etc/postgresql`) |
| `/var` | Datos variables: registros, colas, cachés, datos de servicios | `/var/lib/pgsql` o `/var/lib/postgresql` (directorio de datos por defecto), `/var/log` |
| `/opt` | Software adicional | Instalaciones de terceros |
| `/u01`, `/u02`... | Convención de Oracle (OFA) para puntos de montaje | Software y datos de Oracle |
| `/usr` | Programas y bibliotecas | Binarios de PostgreSQL (`/usr/pgsql-17`, `/usr/lib/postgresql/17`) |
| `/tmp`, `/var/tmp` | Archivos temporales | No usar para datos ni copias de seguridad (puede limpiarse automáticamente o ser un `tmpfs` en memoria) |
| `/dev` | Dispositivos | Discos (`/dev/sda`, `/dev/nvme0n1`, `/dev/mapper/...`), `/dev/shm` |
| `/proc`, `/sys` | Sistemas de archivos virtuales del kernel | Información y configuración ([S9D1](S9D1_LINUX_KERNEL.md)) |
| `/run` | Datos de ejecución (en memoria) | Sockets de PostgreSQL (`/run/postgresql`) |
| `/home` | Directorios personales | — |
| `/boot` | Kernel y cargador de arranque | — |

### 2.2. Tipos de archivo

En Linux, "todo es un archivo": además de los archivos normales, el sistema de archivos contiene otros tipos de objetos.

| Tipo (`ls -l`) | Descripción | Ejemplo |
| --- | --- | --- |
| `-` | Archivo regular | Archivos de datos, WAL, redo |
| `d` | Directorio | `PGDATA` |
| `l` | Enlace simbólico | `pg_wal` apuntando a otro volumen; enlaces en `pg_tblspc` |
| `b` | Dispositivo de bloques | Discos (`/dev/sdb`), discos de ASM |
| `c` | Dispositivo de caracteres | Terminales, `/dev/null` |
| `s` | Socket | `/run/postgresql/.s.PGSQL.5432` |
| `p` | Tubería con nombre (FIFO) | Comunicación entre procesos en scripts |

### 2.3. Inodos, nombres y enlaces

Un sistema de archivos separa el **contenido** de un archivo de su **nombre**:

- El **inodo** es la estructura que describe un archivo: tipo, propietario, permisos, tamaño, fechas, número de enlaces y la ubicación de sus bloques de datos. **No** contiene el nombre.
- Un **directorio** es una lista de entradas que asocian **nombres** con **números de inodo**.

Consecuencias:

- Un **enlace duro** (*hard link*, `ln origen destino`) es una segunda entrada de directorio que apunta al **mismo inodo**: el archivo existe mientras quede al menos un enlace. No puede cruzar sistemas de archivos ni apuntar a directorios.
- Un **enlace simbólico** (*symlink*, `ln -s`) es un archivo especial que contiene la **ruta** de otro; puede cruzar sistemas de archivos y apuntar a directorios, y queda "roto" si el destino desaparece. PostgreSQL usa enlaces simbólicos para los **tablespaces** (`pg_tblspc/<oid>`) y para un `pg_wal` en otro volumen.
- **Borrar** un archivo (`rm`) elimina la entrada del directorio. Si el archivo está **abierto** por algún proceso, su inodo y sus bloques **no se liberan** hasta que el último proceso lo cierre. Es la causa de un misterio clásico: se borra un archivo de registro enorme, pero el espacio del disco no se libera (`df` no cambia), porque el proceso que escribía en él lo sigue teniendo abierto (sección 6.7).
- El número de **inodos** de un sistema de archivos puede ser **limitado** (en ext4, se fija al crearlo): un sistema de archivos puede quedarse **sin inodos** con espacio libre, si contiene millones de archivos pequeños (por ejemplo, archivos de WAL archivados, trazas de Oracle o archivos de sesión). `df -i` lo muestra.

### 2.4. La pila de almacenamiento

Entre el archivo que ve la base de datos y el soporte físico hay varias capas:

```text
 Archivos de la base de datos (datos, WAL/redo, control...)
            │
 Sistema de archivos (XFS, ext4)          ← o ASM (Oracle), que trabaja directamente sobre dispositivos
            │
 Gestor de volúmenes lógicos (LVM)       ← volúmenes ampliables, instantáneas
            │
 Multipath / RAID por software (md)       ← rutas redundantes, redundancia
            │
 Dispositivos de bloques (/dev/sdX, /dev/nvme0n1)
            │
 Controladora / HBA / red de almacenamiento (FC, iSCSI, NVMe-oF)
            │
 Cabina de almacenamiento (SAN) o discos locales (SSD, NVMe, HDD)
```

| Capa | Función | Herramientas |
| --- | --- | --- |
| **Dispositivo de bloques** | Disco local, LUN de una cabina, disco virtual en la nube | `lsblk`, `blkid`, `/sys/block/` |
| **Particiones** | División del disco (tabla **GPT** en sistemas modernos) | `parted`, `gdisk`, `fdisk` |
| **RAID** | Combinar discos para redundancia y rendimiento (por hardware, en la cabina, o por software con `md`) | `mdadm`, herramientas de la controladora |
| **Multipath** | Varias rutas físicas a la misma LUN (redundancia ante fallos de un cable o puerto) | `multipathd`, `multipath -ll`, dispositivos `/dev/mapper/mpathX` |
| **LVM** | Agrupar dispositivos en volúmenes lógicos de tamaño flexible | `pvs`, `vgs`, `lvs`, `lvextend` |
| **Sistema de archivos** | Organizar archivos sobre un volumen | `mkfs.xfs`, `mount`, `findmnt`, `df` |

### 2.5. LVM: gestión de volúmenes lógicos

**LVM** (*Logical Volume Manager*) añade una capa de abstracción entre los discos y los sistemas de archivos:

| Concepto | Descripción |
| --- | --- |
| **Volumen físico** (PV) | Un disco o partición preparado para LVM (`pvcreate`) |
| **Grupo de volúmenes** (VG) | Un conjunto de PV que forma un "almacén" de espacio (`vgcreate`) |
| **Volumen lógico** (LV) | Un "disco virtual" creado a partir del espacio del VG, sobre el que se crea el sistema de archivos (`lvcreate`); aparece como `/dev/<vg>/<lv>` o `/dev/mapper/<vg>-<lv>` |

Ventajas para las bases de datos:

- **Ampliar** volúmenes en caliente: añadir un disco al VG (`vgextend`) y ampliar el LV y su sistema de archivos (`lvextend -r`), sin detener la base.
- **Instantáneas** (*snapshots*): copias en un instante de un LV, útiles para copias de seguridad consistentes a nivel de sistema de archivos (con las precauciones de la sección 5.4); tienen costo de rendimiento mientras existen.
- **Repartir** el espacio entre varios volúmenes con flexibilidad.

### 2.6. RAID

| Nivel | Funcionamiento | Capacidad útil | Tolerancia a fallos | Escrituras | Uso en bases de datos |
| --- | --- | --- | --- | --- | --- |
| **RAID 0** | Reparto (*striping*) | 100 % | Ninguna | Muy rápidas | Nunca para datos que importen |
| **RAID 1** | Espejo | 50 % | Un disco | Rápidas | Registros de transacciones, sistema |
| **RAID 5** | Reparto con paridad distribuida | (n−1)/n | Un disco | **Penalización**: cada escritura pequeña implica leer y escribir datos y paridad | Cargas de lectura; desaconsejado para cargas de escritura intensas |
| **RAID 6** | Doble paridad | (n−2)/n | Dos discos | Mayor penalización | Grandes volúmenes de lectura, archivo |
| **RAID 10** | Espejos repartidos | 50 % | Un disco por espejo | Rápidas | **Recomendado** para datos y registros de transacciones de OLTP |

En entornos empresariales, el RAID lo suele implementar la **cabina de almacenamiento**, y el servidor ve LUN ya protegidas. Oracle ASM añade su propio espejado (sección 3.5).

### 2.7. Sistemas de archivos

| Sistema de archivos | Características | Uso con bases de datos |
| --- | --- | --- |
| **XFS** | Sistema de archivos con registro (*journaling*) de alto rendimiento, diseñado para volúmenes y archivos grandes y E/S paralela; asignación por *extents*; ampliable en caliente pero **no reducible** | **Predeterminado** en RHEL y Oracle Linux; recomendado por Oracle; muy usado con PostgreSQL |
| **ext4** | Sucesor de ext3, con registro y *extents*; ampliable y reducible (desmontado); número de inodos fijado al crearlo; reserva por defecto un 5 % para `root` | Muy usado (predeterminado en Debian/Ubuntu); adecuado para ambos motores |
| **Btrfs** | Copia en escritura (*copy-on-write*), instantáneas, sumas de verificación, compresión | Poco recomendado para archivos de datos con muchas escrituras aleatorias (fragmentación por CoW); no soportado por Oracle para archivos de datos en la mayoría de configuraciones |
| **ZFS** | CoW, sumas de verificación, compresión, instantáneas, gestión de volúmenes integrada | Usado con PostgreSQL en algunos entornos (con ajustes: tamaño de registro, `full_page_writes`); no incluido en el kernel de las distribuciones empresariales por motivos de licencia |
| **NFS** | Sistema de archivos en red | Oracle lo soporta con opciones específicas y con su cliente **Direct NFS** (dNFS); PostgreSQL lo admite con precauciones (montajes `hard`, comportamiento de `fsync` y bloqueos) |
| **tmpfs** | Sistema de archivos en memoria | `/dev/shm`, `/run`; **nunca** para datos persistentes |
| **ACFS** (Oracle) | Sistema de archivos de clúster sobre ASM | Archivos compartidos en entornos Oracle (no para archivos de datos en la mayoría de los casos, que van directamente en ASM) |

Un sistema de archivos **con registro** (*journaling*) escribe primero en un **diario** las modificaciones de los **metadatos** (y, según el modo, de los datos), de modo que tras una caída puede reconstruir un estado coherente sin un `fsck` completo. Es el mismo principio que el WAL o el redo de las bases de datos, aplicado a la estructura del sistema de archivos. El registro del sistema de archivos **no sustituye** al de la base: protege la estructura de los archivos, no la consistencia de los datos que contienen.

### 2.8. Montaje y opciones

Un sistema de archivos se **monta** en un directorio (`mount /dev/vg_datos/lv_pgdata /datos/pgsql`), y los montajes permanentes se declaran en **`/etc/fstab`**:

```text
# dispositivo                                    punto de montaje   tipo  opciones                  dump fsck
UUID=3c1a2f6e-9b7d-4b51-8a2e-1d6f0e7c9a11        /datos/pgsql       xfs   defaults,noatime          0    0
UUID=8e5b...                                     /datos/pgwal       xfs   defaults,noatime          0    0
nas01:/export/backups                            /backups           nfs   rw,hard,_netdev,nofail    0    0
```

| Opción | Efecto | Recomendación |
| --- | --- | --- |
| `noatime` | No actualizar la fecha de último acceso en cada lectura | Recomendada para volúmenes de datos (evita escrituras innecesarias); `relatime` (por defecto) ya reduce mucho el costo |
| `nodiratime` | Igual para directorios | Implícito en `noatime` |
| `barrier` / `nobarrier` | Barreras de escritura que garantizan el orden de las escrituras del diario en el dispositivo | **Mantener las barreras** (valor por defecto); desactivarlas pone en riesgo la integridad ante cortes de corriente salvo cachés protegidas (y `nobarrier` está obsoleto en XFS moderno) |
| `discard` | Enviar TRIM al borrar | Preferir `fstrim` periódico (`fstrim.timer`) en SSD |
| `_netdev` | Esperar a la red antes de montar | Obligatoria para NFS e iSCSI |
| `nofail` | No impedir el arranque si el montaje falla | Útil para volúmenes no críticos (copias) |
| `hard` (NFS) | Reintentar indefinidamente las operaciones si el servidor NFS no responde | **Obligatoria** para archivos de bases de datos en NFS (`soft` puede provocar errores silenciosos y corrupción) |

En `fstab` se identifican los dispositivos por **UUID** o por la ruta estable de LVM, no por `/dev/sdX`, cuyo nombre puede cambiar entre arranques.

---

## 3. Arquitectura y componentes

### 3.1. La ruta de E/S en Linux

```text
 Proceso de la base de datos
    │  read / pread / write / pwrite / fsync         (llamadas al sistema)
    ▼
 VFS (Virtual File System)
    │
    ├─► Caché de páginas  ◄── E/S con búfer (por defecto)
    │       │ escritura diferida de páginas sucias (vm.dirty_*), o en fsync
    ▼       ▼
 Sistema de archivos (XFS / ext4)            ◄── E/S directa (O_DIRECT) evita la caché de páginas
    │
 Capa de bloques (blk-mq) + planificador de E/S (none, mq-deadline, bfq, kyber)
    │
 Controlador del dispositivo (NVMe, SCSI, virtio)
    ▼
 Dispositivo / cabina
```

Modos de E/S que usan las bases de datos:

| Modo | Funcionamiento | Uso |
| --- | --- | --- |
| **E/S con búfer** (*buffered I/O*) | Las lecturas y escrituras pasan por la **caché de páginas**; las escrituras se envían al disco más tarde o en `fsync` | **PostgreSQL** (por defecto, para los archivos de datos y el WAL) |
| **E/S directa** (`O_DIRECT`) | Los datos van directamente entre la memoria del proceso y el dispositivo, sin caché de páginas | **Oracle** en sistemas de archivos (`FILESYSTEMIO_OPTIONS = SETALL` o `DIRECTIO`); PostgreSQL para el WAL en algunos casos (`wal_sync_method = open_datasync` con `O_DIRECT` cuando no hay archivado) y como opción de desarrollo (`debug_io_direct`) |
| **E/S síncrona en la apertura** (`O_DSYNC`, `O_SYNC`) | Cada escritura vuelve solo cuando los datos están en el dispositivo | Alternativa a `fsync` para los registros de transacciones (`wal_sync_method = open_datasync`) |
| **E/S asíncrona** (`libaio`, `io_uring`) | El proceso envía varias peticiones y sigue trabajando; recoge los resultados después | **Oracle** (`DISK_ASYNCH_IO = TRUE`, con `FILESYSTEMIO_OPTIONS = SETALL`); **PostgreSQL 18** (`io_method = worker` o `io_uring`) para lecturas |

### 3.2. Planificadores de E/S

El **planificador de E/S** de la capa de bloques decide en qué orden se envían las peticiones a cada dispositivo:

| Planificador | Funcionamiento | Uso típico |
| --- | --- | --- |
| **`none`** | Sin reordenación: las peticiones se envían tal cual | **NVMe** y SSD rápidos; LUN de cabinas que ya reordenan; discos virtuales en la nube |
| **`mq-deadline`** | Ordena y agrupa peticiones con plazos máximos para evitar esperas indefinidas | Predeterminado en muchos discos SATA/SAS; buena opción general para bases de datos |
| `bfq` | Reparto equitativo entre procesos | Equipos de escritorio; no recomendado para servidores de bases de datos |
| `kyber` | Control de latencia para dispositivos rápidos | Casos específicos |

Se consulta y cambia en `/sys/block/<dispositivo>/queue/scheduler` (el valor activo aparece entre corchetes), y se fija de forma permanente con reglas de `udev` o perfiles de `tuned`. Otros parámetros de la cola: profundidad (`nr_requests`), lectura anticipada (`read_ahead_kb`), tamaño máximo de petición.

### 3.3. Distribución de los archivos de PostgreSQL

| Componente | Ubicación por defecto | Recomendación |
| --- | --- | --- |
| **Directorio de datos** (`PGDATA`): tablas, índices, catálogo, configuración (Red Hat) | `/var/lib/pgsql/17/data` (Red Hat), `/var/lib/postgresql/17/main` (Debian) | Volumen dedicado, no compartido con el sistema operativo |
| **`pg_wal`** (registro de transacciones) | Dentro de `PGDATA` | **Volumen separado** de baja latencia (`initdb --waldir`, o un enlace simbólico): aísla la E/S secuencial y sincronizada del WAL de la E/S aleatoria de los datos, y evita que un llenado del volumen de datos afecte al WAL (o al revés) |
| **Tablespaces** adicionales | Directorios elegidos por el DBA, enlazados desde `pg_tblspc/` | Para repartir datos en otros volúmenes; no deben estar dentro de `PGDATA` |
| **Archivado del WAL** (`archive_command` / `archive_library`) | Definido por el DBA | Volumen o sistema **distinto** del servidor (copia fuera del servidor) |
| **Registros** (`log_directory`) | `PGDATA/log` (Red Hat) o `/var/log/postgresql` (Debian) | Volumen que no comparta el riesgo de llenado con `pg_wal` |
| **Archivos temporales** (ordenaciones, hash) | `PGDATA/base/pgsql_tmp` o los de `temp_tablespaces` | Opcionalmente, un volumen rápido dedicado |
| **Copias de seguridad** | Definido por el DBA | **Nunca** en el mismo volumen ni en el mismo servidor que los datos como única copia |

Estructura del directorio de datos (resumen):

```text
PGDATA/
 ├─ base/<oid_bd>/<relfilenode>[.1, .2, _fsm, _vm]   ← archivos de tablas e índices (segmentos de 1 GB)
 ├─ global/                                           ← catálogos compartidos
 ├─ pg_wal/                                           ← segmentos del WAL (16 MB por defecto)
 ├─ pg_xact/, pg_multixact/, pg_subtrans/             ← estado de las transacciones
 ├─ pg_tblspc/<oid> → /ruta/del/tablespace           ← enlaces simbólicos
 ├─ pg_stat/, pg_logical/, pg_replslot/
 ├─ postgresql.conf, pg_hba.conf, pg_ident.conf, postgresql.auto.conf
 └─ postmaster.pid
```

Cada tabla o índice se guarda en uno o varios archivos de hasta **1 GB** (segmentos), más archivos auxiliares de espacio libre (`_fsm`) y de visibilidad (`_vm`). Una base con miles de tablas e índices tiene decenas de miles de archivos.

### 3.4. Distribución de los archivos de Oracle: OFA

Oracle recomienda la **arquitectura óptima y flexible** (*Optimal Flexible Architecture*, **OFA**), un conjunto de convenciones de nombres y ubicaciones:

| Elemento | Ruta OFA típica |
| --- | --- |
| Puntos de montaje | `/u01` (software), `/u02`, `/u03`... (datos y otros) |
| `ORACLE_BASE` | `/u01/app/oracle` |
| `ORACLE_HOME` | `/u01/app/oracle/product/19.0.0/dbhome_1` |
| Inventario central | `/u01/app/oraInventory` |
| Archivos de datos | `/u02/oradata/ORCL/` |
| Área de recuperación rápida (FRA) | `/u03/fast_recovery_area/ORCL/` |
| Registros de diagnóstico (ADR) | `$ORACLE_BASE/diag/rdbms/orcl/ORCL/` (alert log, trazas) |
| Grid Infrastructure | `/u01/app/19.0.0/grid` (fuera de `ORACLE_BASE` del propietario de la base) |

Recomendaciones de ubicación de los archivos de Oracle:

| Archivos | Recomendación |
| --- | --- |
| **Archivos de control** | **Multiplexados** (varias copias) en **volúmenes distintos** |
| **Redo logs en línea** | **Multiplexados** (dos miembros por grupo) en volúmenes distintos; almacenamiento de baja latencia; separados de los archivos de datos |
| **Archivos de datos** | Volúmenes con buen rendimiento aleatorio; con ASM, en el grupo de discos `DATA` |
| **Redo archivado, copias de RMAN, *flashback logs*** | En la **FRA** (`DB_RECOVERY_FILE_DEST`), con su tamaño limitado por `DB_RECOVERY_FILE_DEST_SIZE` |
| **Tablespace temporal y undo** | Volúmenes con buen rendimiento; vigilar su crecimiento |

### 3.5. Oracle ASM

**ASM** (*Automatic Storage Management*) es el gestor de volúmenes y sistema de archivos **integrado de Oracle**, recomendado para bases de datos en producción (y obligatorio en la práctica para RAC):

- Trabaja directamente sobre **dispositivos de bloques** (discos o LUN), sin sistema de archivos del sistema operativo.
- Agrupa los discos en **grupos de discos** (*disk groups*), habitualmente **`+DATA`** (archivos de datos, control, redo) y **`+FRA`** o **`+RECO`** (área de recuperación).
- **Reparte** automáticamente los datos de cada archivo entre todos los discos del grupo (*striping*), equilibrando la carga.
- Ofrece **redundancia** propia: **externa** (sin espejado: la protección la da la cabina), **normal** (dos copias), **alta** (tres copias), con **grupos de fallo** (*failure groups*) para que las copias estén en controladoras o cabinas distintas.
- **Reequilibra** los datos en caliente al añadir o quitar discos.
- Usa E/S directa y asíncrona; no hay caché de páginas del sistema operativo de por medio.
- Se administra con `asmcmd`, `srvctl`, las vistas `V$ASM_*` y SQL\*Plus conectado a la instancia ASM (`+ASM`).

Los discos de ASM deben tener propietarios y permisos persistentes (`grid:asmadmin`, `0660`), configurados con **reglas de `udev`** o con **ASM Filter Driver** (*ASMFD*), que además protege los discos contra escrituras de procesos ajenos a Oracle.

### 3.6. El espacio en disco de la base de datos

Las bases de datos crecen y generan archivos de forma continua. Los principales consumidores de espacio:

| Consumidor | PostgreSQL | Oracle |
| --- | --- | --- |
| Datos e índices | `base/` y tablespaces | Archivos de datos |
| Hinchazón y espacio no reutilizado | Tuplas muertas no limpiadas, índices hinchados | Espacio por encima de la marca de agua alta, segmentos fragmentados |
| Registro de transacciones activo | `pg_wal` (crece si el archivado falla o si una **ranura de replicación** retiene el WAL) | Redo en línea (tamaño fijo) |
| Registro archivado | Destino de archivado | FRA (redo archivado) |
| Temporales | `pgsql_tmp`, `temp_tablespaces` | Tablespace temporal |
| Deshacer | — (versiones en las tablas) | Tablespace de undo |
| Copias de seguridad locales | Directorio de copias | FRA (copias de RMAN) |
| Registros y trazas | `log_directory` | ADR (alert log, trazas, *core dumps*) |

---

## 4. Funcionamiento interno

### 4.1. Escritura y durabilidad paso a paso (PostgreSQL)

Para un `COMMIT` en PostgreSQL con la configuración por defecto:

1. Los registros del WAL de la transacción se escriben con `write()` en el archivo del segmento actual de `pg_wal`: los datos van a la **caché de páginas**.
2. Se llama a **`fdatasync()`** (el `wal_sync_method` por defecto en Linux): el kernel envía las páginas sucias de ese archivo al dispositivo y **espera** a que el dispositivo confirme que están en un medio persistente.
3. El sistema de archivos, con las **barreras** de escritura activadas, se asegura de que el dispositivo vacíe su caché volátil (con comandos de vaciado o escrituras FUA) antes de confirmar.
4. Solo entonces se confirma la transacción al cliente.

Los archivos de **datos** se escriben más tarde (checkpointer, background writer) en la caché de páginas, y el **checkpoint** llama a `fsync()` sobre ellos para garantizar que están en disco antes de poder reciclar el WAL anterior. La configuración `vm.dirty_*` determina cuánto puede acumular el kernel en páginas sucias antes de escribirlas: con valores altos, un checkpoint puede provocar una **ráfaga** de escritura de muchos gigabytes, con picos de latencia (de ahí las recomendaciones de valores moderados; [S9D1](S9D1_LINUX_KERNEL.md), sección 4.4).

`pg_test_fsync` mide en un volumen concreto la velocidad de cada método de sincronización, y es la herramienta para elegir el `wal_sync_method` y para comprobar que el almacenamiento ofrece latencias razonables (y no sospechosamente bajas, señal de una caché que no es segura).

### 4.2. Escritura y durabilidad en Oracle

En Oracle con archivos en sistema de archivos y `FILESYSTEMIO_OPTIONS = SETALL`:

- **LGWR** escribe el redo con **E/S directa y asíncrona** (o síncrona, según la configuración) en todos los miembros del grupo de redo actual; el `COMMIT` espera la confirmación (evento `log file sync`; la escritura en sí aparece como `log file parallel write`).
- **DBWn** escribe los bloques sucios de la *buffer cache* directamente en los archivos de datos, también con E/S directa y asíncrona.
- Al no usar la caché de páginas, Oracle no depende del comportamiento de `vm.dirty_*` para sus escrituras, y la SGA es la única caché de datos (de ahí que suela dimensionarse grande).

Con **ASM**, las escrituras van directamente a los dispositivos de bloques, sin sistema de archivos intermedio.

### 4.3. Qué ocurre cuando se llena un sistema de archivos

| Volumen lleno | PostgreSQL | Oracle |
| --- | --- | --- |
| **Registro de transacciones** (`pg_wal` / redo) | Si no puede escribir el WAL: **`PANIC`**, la instancia se detiene. Al arrancar, necesita espacio para la recuperación | El redo en línea tiene tamaño fijo, pero si el **archivado** no puede escribir (FRA llena), LGWR no puede reutilizar los grupos: la base se **detiene** a la espera (`ORA-00257: archiver error`, `ORA-19809`/`ORA-19815` por FRA llena), y las sesiones que modifican datos quedan colgadas |
| **Destino de archivado** | El `archive_command` falla, los segmentos **se acumulan** en `pg_wal` y, finalmente, llenan su volumen (con el `PANIC` anterior) | FRA llena: bloqueo del archivado |
| **Datos** | Las operaciones que necesitan espacio fallan con `could not extend file ... No space left on device`; la instancia sigue funcionando para lo demás | `ORA-01653`/`ORA-01654` (no se puede extender el segmento) si los archivos no pueden crecer; `ORA-1691`... con autoextensión limitada por el sistema de archivos |
| **Temporales** | Consultas que fallan por falta de espacio temporal | `ORA-01652` (no se puede extender el segmento temporal) |
| **Registros y trazas** | Pérdida de mensajes de registro; en algunos casos, problemas al arrancar | ADR lleno: pérdida de diagnósticos; `/u01` lleno puede afectar a la instancia |

Por eso:

- `pg_wal` y el destino de archivado se vigilan con **alertas tempranas** (por ejemplo, al 70–80 %).
- Las **ranuras de replicación** abandonadas en PostgreSQL (que retienen WAL indefinidamente) son una causa clásica de llenado de `pg_wal`; desde la versión 13, `max_slot_wal_keep_size` limita cuánto WAL puede retener una ranura.
- En Oracle, la FRA se dimensiona según la política de retención de RMAN y se vigila con `V$RECOVERY_FILE_DEST` y `V$RECOVERY_AREA_USAGE`.

### 4.4. Ampliar el almacenamiento en caliente

Con LVM y XFS o ext4, ampliar un volumen se hace sin detener la base:

1. Añadir capacidad: un disco nuevo (o ampliar la LUN o el disco virtual y volver a examinar el dispositivo).
2. Ampliar el volumen físico (`pvresize`) o añadir uno nuevo al grupo (`vgextend`).
3. Ampliar el volumen lógico **y el sistema de archivos** en un solo paso: `lvextend -r -L +100G /dev/vg_datos/lv_pgdata` (`-r` llama a `xfs_growfs` o `resize2fs`).

XFS **no puede reducirse**: para reducir un volumen XFS hay que crear uno nuevo y mover los datos. En ASM, se añaden discos al grupo (`ALTER DISKGROUP DATA ADD DISK ...`) y ASM reequilibra automáticamente.

### 4.5. Lectura anticipada y tamaño de bloque

- **Lectura anticipada** (*read-ahead*): al detectar una lectura secuencial, el kernel lee por adelantado los bloques siguientes. Beneficia a los recorridos completos de tablas (en PostgreSQL, que usa la caché de páginas); se ajusta por dispositivo (`read_ahead_kb`, `blockdev --setra`).
- **Tamaño de bloque:** PostgreSQL usa páginas de 8 KB (fijado al compilar); Oracle usa bloques de 8 KB por defecto (`DB_BLOCK_SIZE`, fijado al crear la base). Los sistemas de archivos usan bloques de 4 KB habitualmente. Una escritura de un bloque de la base implica varias del sistema de archivos, de ahí el riesgo de **páginas parcialmente escritas** que PostgreSQL cubre con `full_page_writes` y Oracle con sus comprobaciones de bloque ([S4D2](S4D2_INTEGRIDAD.md), sección 4.4).
- **Alineación:** las particiones y los volúmenes deben estar alineados con el tamaño de bloque de la cabina o del SSD (las herramientas modernas alinean a 1 MB por defecto) para evitar que cada escritura afecte a dos bloques físicos.

---

## 5. Conceptos técnicos importantes

### 5.1. Monitoreo de la E/S

**`iostat -xz 5`** (paquete `sysstat`) es la herramienta básica:

| Columna | Significado | Interpretación |
| --- | --- | --- |
| `r/s`, `w/s` | Operaciones de lectura y escritura por segundo (IOPS) | Carga del dispositivo |
| `rkB/s`, `wkB/s` | Caudal de lectura y escritura | Volumen transferido |
| **`r_await`**, **`w_await`** | Tiempo medio de cada operación (cola + servicio), en ms | **Latencia** percibida: la métrica más importante para las bases de datos |
| `aqu-sz` | Longitud media de la cola | Peticiones esperando |
| `rareq-sz`, `wareq-sz` | Tamaño medio de cada petición | Secuencial (grande) o aleatoria (pequeña) |
| `%util` | Porcentaje de tiempo con al menos una petición en curso | En discos únicos, cerca de 100 % indica saturación; en NVMe y cabinas (que atienden muchas peticiones en paralelo), **no** es un indicador fiable de saturación |

Referencias orientativas de latencia (dependen del hardware y la carga): NVMe local, decenas a cientos de microsegundos; SSD SATA/SAS, por debajo de 1 ms; cabinas SAN, 0,5 a pocos ms; discos mecánicos, 5–15 ms. Latencias de escritura del registro de transacciones de varios milisegundos degradan directamente el rendimiento de las transacciones.

Otras herramientas: `iotop` (E/S por proceso), `pidstat -d`, `sar -d` (histórico), `vmstat` (columnas `bi`, `bo`, `wa`), `/proc/<PID>/io`. Desde la base: `pg_stat_io` (PostgreSQL 16+), `pg_stat_wal`, tiempos de E/S con `track_io_timing`; en Oracle, `V$FILESTAT`, `V$IOSTAT_FILE`, `V$EVENT_HISTOGRAM` para `db file sequential read` y `log file parallel write`, y los informes de AWR (con licencia).

### 5.2. Herramientas de espacio y estructura

| Herramienta | Uso |
| --- | --- |
| `df -hT` | Espacio usado y libre por sistema de archivos, con su tipo |
| **`df -i`** | Inodos usados y libres |
| `du -sh ruta` | Espacio ocupado por un directorio |
| `lsblk -f` | Árbol de dispositivos, particiones, LVM y sistemas de archivos, con UUID |
| `findmnt` | Montajes con sus opciones (`findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS`) |
| `blkid` | UUID y tipo de cada dispositivo |
| `pvs`, `vgs`, `lvs` | Estado de LVM |
| `multipath -ll` | Rutas de los dispositivos multipath |
| `lsof +L1` | Archivos **borrados** que siguen abiertos (espacio no liberado) |
| `xfs_info`, `tune2fs -l` | Parámetros de un sistema de archivos XFS o ext4 |

Desde la base: `pg_database_size()`, `pg_total_relation_size()`, `pg_ls_waldir()`; en Oracle, `DBA_DATA_FILES`, `DBA_FREE_SPACE`, `DBA_SEGMENTS`, `V$RECOVERY_FILE_DEST`, y `asmcmd lsdg` para los grupos de ASM.

### 5.3. Cachés de escritura y protección ante cortes de corriente

Entre la llamada `fsync` y el medio físico puede haber **cachés de escritura** (en la controladora RAID, en la cabina, en el propio disco):

- Una caché **protegida** (con batería o con memoria no volátil) puede confirmar la escritura sin peligro: si se corta la corriente, conserva los datos y los escribe al recuperarla. Es lo que permite latencias de `fsync` muy bajas en cabinas y controladoras empresariales.
- Una caché **volátil** que confirma escrituras antes de que lleguen al medio persistente **rompe la durabilidad**: tras un corte de corriente se pierden transacciones confirmadas o se corrompe la base.
- Los **SSD de consumo** sin protección ante pérdida de energía (*power-loss protection*) pueden comportarse así.
- En la nube, los discos virtuales gestionados (EBS, discos persistentes, etc.) ofrecen durabilidad propia; las garantías y las latencias dependen del tipo de disco contratado.

El DBA debe **verificar** con el equipo de almacenamiento y con pruebas (`pg_test_fsync`, herramientas como `diskchecker`) que las escrituras confirmadas son realmente persistentes.

### 5.4. Instantáneas y copias de seguridad a nivel de almacenamiento

Las instantáneas (LVM, cabina, nube) permiten copias casi instantáneas de volúmenes completos, pero para una base de datos **no son automáticamente consistentes**:

- Si los datos y el registro de transacciones están en **un solo volumen** y la instantánea es **atómica**, equivale a una caída de corriente: la base se recupera desde su registro al arrancar. Si están en **varios volúmenes**, las instantáneas deben ser **atómicas en conjunto** (grupos de consistencia de la cabina), o la copia puede ser inutilizable.
- El procedimiento seguro es usar los mecanismos de copia en caliente de cada motor: **`pg_backup_start()` / `pg_backup_stop()`** en PostgreSQL (con el WAL archivado necesario para la recuperación), o **`ALTER DATABASE BEGIN BACKUP` / `END BACKUP`** en Oracle (o RMAN).

Las copias de seguridad se estudiarán en detalle en el módulo de copias y recuperación del plan.

### 5.5. Errores típicos de almacenamiento

| Error | Consecuencia |
| --- | --- |
| Datos y WAL/redo en el mismo volumen que el sistema operativo | Un llenado de `/` o de `/var` detiene la base |
| `pg_wal` sin vigilancia y ranuras de replicación abandonadas | Llenado y `PANIC` |
| FRA de Oracle subdimensionada | Base detenida por `ORA-00257` |
| Copias de seguridad en el mismo volumen que los datos | Pérdida de ambos ante un fallo del volumen |
| Dispositivos referenciados por `/dev/sdX` en `fstab` o en ASM | Cambios de nombre tras un reinicio |
| NFS con `soft` para archivos de datos | Errores de E/S silenciosos y corrupción |
| Barreras de escritura desactivadas con cachés volátiles | Pérdida de datos confirmados ante un corte de corriente |
| RAID 5 para cargas OLTP de escritura intensa | Latencia de escritura elevada |
| Btrfs para archivos de datos | Fragmentación y rendimiento irregular |
| Borrar registros abiertos para liberar espacio | El espacio no se libera hasta cerrar el archivo |
| Sistema de archivos sin inodos libres | Imposibilidad de crear archivos aunque haya espacio |

---

## 6. Ejemplos ilustrativos

### 6.1. Inventario del almacenamiento de un servidor

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS | grep -E 'datos|u0'
df -hT | grep -vE 'tmpfs|devtmpfs'
df -i  | grep -E 'datos|u0'
sudo pvs; sudo vgs; sudo lvs
cat /sys/block/nvme0n1/queue/scheduler          # [none] mq-deadline kyber bfq
```

Es el primer paso al recibir un servidor: qué discos hay, cómo están organizados, dónde se montan, con qué opciones y cuánto espacio e inodos quedan.

### 6.2. Preparar volúmenes separados para PostgreSQL con LVM y XFS

```bash
# Discos: /dev/nvme1n1 para datos, /dev/nvme2n1 para WAL
sudo pvcreate /dev/nvme1n1 /dev/nvme2n1
sudo vgcreate vg_pgdata /dev/nvme1n1
sudo vgcreate vg_pgwal  /dev/nvme2n1
sudo lvcreate -n lv_pgdata -l 90%FREE vg_pgdata       # deja margen en el VG para instantáneas o ampliaciones
sudo lvcreate -n lv_pgwal  -l 90%FREE vg_pgwal
sudo mkfs.xfs /dev/vg_pgdata/lv_pgdata
sudo mkfs.xfs /dev/vg_pgwal/lv_pgwal

sudo mkdir -p /datos/pgsql /datos/pgwal
echo '/dev/vg_pgdata/lv_pgdata /datos/pgsql xfs defaults,noatime 0 0' | sudo tee -a /etc/fstab
echo '/dev/vg_pgwal/lv_pgwal   /datos/pgwal xfs defaults,noatime 0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a

sudo mkdir -p /datos/pgsql/17/data /datos/pgwal/17/pg_wal
sudo chown -R postgres:postgres /datos/pgsql /datos/pgwal
sudo chmod 700 /datos/pgsql/17/data /datos/pgwal/17/pg_wal
# Etiquetas de SELinux (S9D3), y después:
sudo -u postgres /usr/pgsql-17/bin/initdb -D /datos/pgsql/17/data \
     --waldir=/datos/pgwal/17/pg_wal --data-checksums
```

El directorio de datos y el WAL quedan en volúmenes distintos; `initdb --waldir` crea `pg_wal` como enlace simbólico hacia el volumen del WAL. `--data-checksums` (activado por defecto desde PostgreSQL 18) protege frente a corrupción silenciosa ([S4D2](S4D2_INTEGRIDAD.md)).

### 6.3. Ampliar un volumen en caliente

```bash
df -h /datos/pgsql                                   # 92 % usado
sudo vgs vg_pgdata                                   # espacio libre en el grupo de volúmenes
sudo lvextend -r -L +200G /dev/vg_pgdata/lv_pgdata   # amplía el LV y el sistema de archivos XFS
df -h /datos/pgsql                                   # nuevo tamaño, sin detener PostgreSQL
```

Si el VG no tiene espacio, primero se añade un disco (`pvcreate` + `vgextend`) o se amplía la LUN o el disco virtual y se redimensiona el PV (`pvresize`).

### 6.4. Diagnóstico del crecimiento de `pg_wal`

```sql
-- Tamaño actual de pg_wal
SELECT count(*) AS segmentos, pg_size_pretty(sum(size)) AS tamano FROM pg_ls_waldir();

-- ¿El archivado funciona?
SELECT archived_count, failed_count, last_failed_wal, last_failed_time FROM pg_stat_archiver;

-- ¿Alguna ranura de replicación retiene WAL?
SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retenido
FROM   pg_replication_slots
ORDER  BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;
```

Las dos causas más frecuentes de un `pg_wal` que no deja de crecer son un `archive_command` que falla y una ranura de replicación inactiva (de una réplica o un consumidor de replicación lógica que ya no existe). La solución es corregir el archivado o eliminar la ranura abandonada (`pg_drop_replication_slot`), **nunca** borrar a mano archivos de `pg_wal`.

### 6.5. Espacio de la FRA de Oracle

```sql
SELECT name, space_limit/1024/1024/1024 AS limite_gb,
       space_used/1024/1024/1024 AS usado_gb,
       space_reclaimable/1024/1024/1024 AS recuperable_gb
FROM   v$recovery_file_dest;

SELECT file_type, percent_space_used, percent_space_reclaimable, number_of_files
FROM   v$recovery_area_usage;
```

El espacio **recuperable** es el que Oracle puede liberar automáticamente (por ejemplo, redo archivado ya respaldado según la política de RMAN). Si el uso se acerca al límite y lo recuperable es poco, hay que hacer copias de seguridad del redo archivado (y borrarlo según la política), ampliar la FRA o revisar la retención; **no** borrar archivos del sistema de archivos a mano, porque el archivo de control seguiría registrándolos (se corrige después con `CROSSCHECK` y `DELETE EXPIRED` en RMAN).

### 6.6. Grupos de discos de ASM

```bash
asmcmd lsdg
```

```text
State    Type    Rebal  Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Name
MOUNTED  EXTERN  N         512   4096  4194304   2097152   612400                0          612400  DATA/
MOUNTED  EXTERN  N         512   4096  4194304   1048576   180100                0          180100  RECO/
```

```sql
-- Desde la instancia ASM o la base
SELECT name, type, total_mb, free_mb, usable_file_mb FROM v$asm_diskgroup;
```

`Type = EXTERN` indica redundancia externa (la cabina protege los datos). Con redundancia `NORMAL` o `HIGH`, la columna `Usable_file_MB` (y no `Free_MB`) indica el espacio realmente utilizable teniendo en cuenta el espejado y la reserva para reconstruir tras el fallo de un disco.

### 6.7. Espacio que no se libera: archivos borrados pero abiertos

```bash
df -h /var                       # 100 % usado
sudo du -sh /var/* 2>/dev/null   # la suma no llega al espacio ocupado
sudo lsof +L1 | grep -i deleted
# postgres 2290 postgres 3w REG 253,3 48318382080 0 131 /var/lib/pgsql/17/data/log/postgresql-Mon.log (deleted)
```

El archivo de registro de 45 GB se borró, pero el proceso de registro de PostgreSQL (PID 2290) lo sigue teniendo abierto. El espacio se libera cuando el proceso cierra el archivo: en PostgreSQL, forzando la rotación del registro (`SELECT pg_rotate_logfile();`); en otros programas, reiniciándolos o, como último recurso, truncando el descriptor abierto (`: > /proc/2290/fd/3`). La lección operativa es configurar la **rotación** de los registros en lugar de borrarlos a mano.

### 6.8. Medir la latencia de sincronización del almacenamiento del WAL

```bash
sudo -u postgres /usr/pgsql-17/bin/pg_test_fsync -f /datos/pgwal/test_fsync -s 5
```

```text
Compare file sync methods using one 8kB write:
        open_datasync                     18432.511 ops/sec      54 usecs/op
        fdatasync                         17901.044 ops/sec      56 usecs/op
        fsync                             16110.280 ops/sec      62 usecs/op
        ...
```

Resultado ilustrativo de un NVMe con protección ante pérdida de energía: unas 18 000 sincronizaciones por segundo (≈ 55 µs por operación). En un disco mecánico sin caché protegida, el resultado sería de unos pocos cientos por segundo. Un valor de decenas de miles en un disco que **no** tiene caché protegida indicaría que alguna capa confirma escrituras que todavía no son persistentes.

---

## 7. Enfoque profesional DBA

- **Diseñar la distribución del almacenamiento** de cada instancia: volúmenes dedicados y separados para datos, registro de transacciones, archivado, temporales y registros; copias de seguridad fuera del servidor; en Oracle, convenciones OFA, multiplexación de control y redo, FRA dimensionada, y ASM para producción.
- **Definir los requisitos de almacenamiento** con el equipo de infraestructura: tipo de dispositivo, nivel de RAID (RAID 10 para OLTP), latencias objetivo (especialmente de escritura del registro de transacciones), cachés protegidas, multipath y alineación.
- **Elegir y configurar el sistema de archivos:** XFS o ext4, opciones de montaje adecuadas (`noatime`, barreras activas, `hard` y `_netdev` en NFS), identificación de los dispositivos por UUID o LVM, y planificador de E/S según el tipo de dispositivo.
- **Vigilar el espacio y los inodos** con alertas tempranas en los volúmenes críticos (`pg_wal`, destino de archivado, FRA, ADR, grupos de ASM), y vigilar sus causas de crecimiento (archivado fallido, ranuras de replicación, retenciones de RMAN).
- **Medir y vigilar la latencia de E/S** (`iostat`, estadísticas de E/S de la base), y saber interpretar `%util` según el tipo de dispositivo.
- **Planificar el crecimiento** y las ampliaciones en caliente con LVM o ASM.
- **Verificar la durabilidad real** del almacenamiento (`pg_test_fsync`, información del fabricante y del equipo de almacenamiento).
- **Usar instantáneas de almacenamiento solo con procedimientos consistentes** (grupos de consistencia, `pg_backup_start`/`BEGIN BACKUP`, RMAN).
- **Nunca borrar a mano** archivos del registro de transacciones o del área de recuperación; resolver la causa con las herramientas de la base.
- **Gestionar la rotación** de registros y trazas para evitar llenados, y conocer cómo liberar el espacio de archivos borrados pero abiertos.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Datos, WAL/redo y sistema operativo en el mismo volumen | Un llenado o un problema de rendimiento afecta a todo | Volúmenes separados |
| `pg_wal` lleno | `PANIC` y parada de PostgreSQL | Vigilancia, archivado correcto, `max_slot_wal_keep_size`, ranuras limpias |
| FRA llena | Base de Oracle detenida (`ORA-00257`) | Dimensionamiento, política de retención, copias del redo archivado |
| Borrar a mano WAL, redo archivado o copias de RMAN | Recuperación imposible o inconsistencias en el catálogo | Usar las herramientas de la base (`pg_archivecleanup`, RMAN) |
| Dispositivos por `/dev/sdX` | Cambio de nombres tras reinicios | UUID, rutas de LVM, reglas de `udev`, ASMFD |
| NFS con `soft` | Errores silenciosos y corrupción | `hard`, `_netdev`; dNFS en Oracle |
| Barreras desactivadas o cachés volátiles | Pérdida de datos confirmados | Barreras activas; cachés protegidas; verificación |
| RAID 5/6 con escrituras intensas | Latencia alta | RAID 10 |
| Btrfs o sistemas CoW para datos sin ajustes | Fragmentación y rendimiento irregular | XFS/ext4, o ajustes específicos (ZFS) |
| `%util` alto en NVMe o cabinas | Falsa alarma de saturación | Mirar latencias (`await`) y colas |
| Valores altos de `vm.dirty_*` con PostgreSQL | Ráfagas de escritura y picos de latencia en checkpoints | Valores moderados (`*_bytes`) |
| Instantáneas sin coordinación con la base | Copias inconsistentes | Grupos de consistencia y procedimientos de copia en caliente |
| Sistema de archivos sin inodos | Errores al crear archivos con espacio libre | `df -i`; dimensionar inodos (ext4) o usar XFS |
| Archivos borrados y abiertos | Espacio no liberado | `lsof +L1`; rotación de registros |
| Reducir un XFS | No es posible | Planificar tamaños; migrar a un volumen nuevo |
| `/tmp` o `tmpfs` para datos o copias | Pérdida al reiniciar o limpieza automática | Volúmenes persistentes dedicados |

---

## 9. Resumen conceptual

- Linux organiza los archivos en un árbol único (FHS) en el que se **montan** los sistemas de archivos; los archivos pueden ser regulares, directorios, enlaces, dispositivos o sockets.
- El **inodo** describe un archivo y sus bloques; los **directorios** asocian nombres con inodos. Un archivo borrado pero abierto **no libera** su espacio. Los sistemas de archivos pueden quedarse sin **inodos**.
- La **pila de almacenamiento** va desde el dispositivo (disco, LUN, NVMe) pasando por particiones, RAID, multipath y **LVM** hasta el **sistema de archivos** (XFS, ext4) u **Oracle ASM**.
- **LVM** permite ampliar volúmenes en caliente y hacer instantáneas; **RAID 10** es el nivel recomendado para OLTP; **XFS** es el sistema de archivos predeterminado en las distribuciones empresariales y el recomendado por Oracle.
- Las opciones de montaje importan: `noatime`, barreras activas, `hard` y `_netdev` en NFS; los dispositivos se identifican por **UUID** o LVM.
- **PostgreSQL** usa E/S con búfer (caché de páginas) y `fdatasync` para el WAL; **Oracle** suele usar **E/S directa y asíncrona** o **ASM**. PostgreSQL 18 añade E/S asíncrona (`io_method`).
- El **planificador de E/S** debe ajustarse al dispositivo (`none` para NVMe y cabinas, `mq-deadline` en general).
- PostgreSQL guarda los datos en `PGDATA` (`base/`, `pg_wal/`, tablespaces enlazados en `pg_tblspc/`); se recomienda separar **`pg_wal`**. Oracle sigue **OFA**, multiplexa archivos de control y redo, y usa la **FRA** para el redo archivado y las copias.
- Un sistema de archivos **lleno** detiene la base: `PANIC` por `pg_wal`, `ORA-00257` por la FRA. Se previene con alertas, archivado correcto, control de ranuras de replicación y políticas de retención.
- La latencia de E/S (`await` en `iostat`) es la métrica clave; la **durabilidad real** depende de las cachés de escritura y debe verificarse (`pg_test_fsync`).
- Las instantáneas de almacenamiento solo son copias válidas si son atómicas o se coordinan con los mecanismos de copia en caliente de la base.
- El DBA diseña la distribución del almacenamiento, define los requisitos, vigila espacio, inodos y latencias, y nunca borra a mano archivos del registro de transacciones o del área de recuperación.

---

## Referencias y documentación oficial

### Linux

- [Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux Kernel — Block layer: Multi-Queue Block IO Queueing Mechanism (blk-mq)](https://docs.kernel.org/block/blk-mq.html)
- [Linux Kernel — Switching Scheduler](https://docs.kernel.org/block/switching-sched.html)
- [Linux Kernel — XFS Filesystem](https://docs.kernel.org/filesystems/xfs/index.html), [ext4](https://docs.kernel.org/filesystems/ext4/index.html)
- [Linux man-pages — open(2) (`O_DIRECT`, `O_DSYNC`), fsync(2), io_uring(7), inode(7), fstab(5), mount(8)](https://man7.org/linux/man-pages/)
- [Red Hat Enterprise Linux 9 — Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_file_systems/)
- [Red Hat Enterprise Linux 9 — Configuring and managing logical volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/)
- [Red Hat Enterprise Linux 9 — Monitoring and managing system status and performance (I/O schedulers)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/)
- [sysstat — iostat](https://sysstat.github.io/)

### PostgreSQL

- [PostgreSQL — Database File Layout](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [PostgreSQL — Creating a Database Cluster (sistemas de archivos, NFS)](https://www.postgresql.org/docs/current/creating-cluster.html)
- [PostgreSQL — initdb (`--waldir`, `--data-checksums`)](https://www.postgresql.org/docs/current/app-initdb.html)
- [PostgreSQL — Tablespaces](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html)
- [PostgreSQL — Reliability and the Write-Ahead Log (cachés de escritura)](https://www.postgresql.org/docs/current/wal-reliability.html)
- [PostgreSQL — WAL Configuration (`wal_sync_method`, `max_slot_wal_keep_size`)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL — pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html)
- [PostgreSQL — Resource Consumption: Asynchronous Behavior (`io_method`, PostgreSQL 18)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL — `pg_stat_io`](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)

### Oracle Database

- [Oracle Database 19c — Installation Guide for Linux: Optimal Flexible Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/optimal-flexible-architecture.html)
- [Oracle Database 19c — Installation Guide for Linux: Supported Storage Options for Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/supported-storage-options-for-oracle-database-and-oracle-grid-infrastructure.html)
- [Oracle Database 19c — Automatic Storage Management Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/19/ostmg/index.html)
- [Oracle Database 19c — Administrator's Guide: Managing Control Files, Redo Log, Archived Redo Log Files](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/index.html)
- [Oracle Database 19c — Backup and Recovery User's Guide: Configuring the Fast Recovery Area](https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/configuring-rman-client-basic.html)
- [Oracle Database 19c — Reference: `FILESYSTEMIO_OPTIONS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/FILESYSTEMIO_OPTIONS.html), [`DISK_ASYNCH_IO`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/DISK_ASYNCH_IO.html)
- [Oracle Database 19c — Administrator's Reference for Linux and UNIX: Direct NFS Client](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/)

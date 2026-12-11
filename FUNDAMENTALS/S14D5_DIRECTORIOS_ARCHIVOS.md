# Directorios y archivos de PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia la **organización física** de un clúster de PostgreSQL en el sistema de archivos: el **directorio de datos** (`PGDATA`) y cada uno de sus subdirectorios y archivos (`base`, `global`, `pg_wal`, `pg_xact`, `pg_multixact`, `pg_subtrans`, `pg_commit_ts`, `pg_tblspc`, `pg_replslot`, `pg_logical`, `pg_stat`, `pg_twophase`, `pg_snapshots`, `pg_notify`, `pg_serial`, `pg_dynshmem`...); los **archivos de cada relación** (*relfilenode*, segmentos de 1 GB, mapas de espacio libre y de visibilidad, *fork* de inicialización) y las tablas **TOAST**; los **archivos de configuración** y de control (`postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf`, `pg_ident.conf`, `PG_VERSION`, `pg_control`, `postmaster.pid`, `postmaster.opts`, `current_logfiles`); los **archivos de señal** de recuperación y de copia (`standby.signal`, `recovery.signal`, `backup_label`, `tablespace_map`); los **tablespaces**; los archivos **temporales**; los **sockets** y archivos de bloqueo; las diferencias de **disposición entre distribuciones**; y lo que el DBA puede y **no debe** tocar. La instalación se estudió en [S14D1](S14D1_INSTALACION_AVANZADA.md), los clústeres en [S14D2](S14D2_CLUSTERS.md), `initdb` en [S14D3](S14D3_INITDB.md) y el arranque y la parada en [S14D4](S14D4_PG_CTL_SYSTEMD.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL guarda todo lo que forma un clúster (datos, índices, catálogo, registro de transacciones, estado de las transacciones, configuración) en **archivos normales** del sistema operativo, dentro de un directorio de datos. A diferencia de otros motores, no usa dispositivos en bruto ni un formato de almacenamiento propio opaco: cada tabla e índice es uno o varios archivos que se pueden ver con `ls`.

Conocer esta organización es imprescindible para:

- **Dimensionar y vigilar el espacio**: qué ocupa cada base, tabla, índice, el WAL, los archivos temporales y los registros.
- **Diagnosticar** problemas: un `pg_wal` que crece sin control, archivos temporales enormes, un tablespace en un volumen lleno, permisos incorrectos que impiden arrancar.
- **Planificar el almacenamiento**: qué separar en volúmenes distintos y cómo ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 5.2).
- **Entender las copias de seguridad** y la recuperación: qué archivos forman una copia física coherente y por qué no basta con copiarlos "en caliente".
- **Evitar errores graves**: borrar "archivos de log" que en realidad son el estado de las transacciones (`pg_xact`) o segmentos de WAL "viejos" destruye el clúster.

---

## 2. Fundamentos y conceptos

### 2.1. Mapa del directorio de datos

```text
PGDATA/
├── PG_VERSION                 versión mayor del formato (por ejemplo, 17)
├── postgresql.conf            configuración principal
├── postgresql.auto.conf       configuración escrita por ALTER SYSTEM
├── pg_hba.conf                autenticación de clientes
├── pg_ident.conf              correspondencias de usuarios externos
├── postmaster.opts            línea de comandos del último arranque
├── postmaster.pid             PID y estado del servidor en ejecución (solo mientras funciona)
├── current_logfiles           archivo de log actual del recolector
├── base/                      bases de datos (un subdirectorio por base, con su OID)
├── global/                    catálogos compartidos y pg_control
├── pg_wal/                    registro de escritura anticipada (WAL)
│   ├── archive_status/        estado del archivado de cada segmento
│   └── summaries/             resúmenes del WAL para copias incrementales (17+)
├── pg_xact/                   estado de las transacciones (confirmada, abortada...)
├── pg_multixact/              transacciones múltiples (bloqueos compartidos de filas)
├── pg_subtrans/               padres de las subtransacciones
├── pg_commit_ts/              marcas de tiempo de confirmación (si track_commit_timestamp)
├── pg_serial/                 información de transacciones serializables confirmadas
├── pg_snapshots/              instantáneas exportadas
├── pg_twophase/               transacciones preparadas (confirmación en dos fases)
├── pg_notify/                 cola de LISTEN/NOTIFY
├── pg_replslot/               ranuras de replicación
├── pg_logical/                estado de la decodificación lógica
├── pg_tblspc/                 enlaces simbólicos a los tablespaces
├── pg_stat/                   estadísticas acumuladas guardadas al detenerse
├── pg_stat_tmp/               (heredado; sin uso desde la versión 15)
├── pg_dynshmem/               memoria compartida dinámica respaldada en archivos (según el tipo)
└── log/                       registros del servidor (con logging_collector y la ruta por defecto)
```

### 2.2. Archivos de relación

Cada **relación** (tabla, índice, secuencia, vista materializada, tabla TOAST) se almacena en archivos dentro del directorio de su base (o de su tablespace):

| Archivo | Contenido |
| --- | --- |
| `<relfilenode>` | **Fork principal**: las páginas de datos (8 kB cada una) |
| `<relfilenode>.1`, `.2`... | **Segmentos** adicionales: cada archivo tiene como máximo 1 GB (configurable solo al compilar); una tabla de 5 GB son 5 archivos |
| `<relfilenode>_fsm` | **Mapa de espacio libre** (*free space map*): espacio disponible en cada página |
| `<relfilenode>_vm` | **Mapa de visibilidad**: páginas *all-visible* y *all-frozen* ([S11D3](S11D3_MVCC.md), sección 3.1) |
| `<relfilenode>_init` | *Fork* de inicialización de las tablas `UNLOGGED` (se copia sobre la tabla tras una caída para vaciarla) |

El **relfilenode** es el número que da nombre al archivo. Inicialmente coincide con el OID de la relación, pero **cambia** cuando la relación se reescribe (`TRUNCATE`, `VACUUM FULL`, `CLUSTER`, `REINDEX`, algunos `ALTER TABLE`): por eso no hay que suponer que el nombre del archivo es el OID. Las funciones `pg_relation_filenode()` y `pg_relation_filepath()` devuelven el valor actual.

### 2.3. TOAST

Una fila debe caber en una página de 8 kB. Los valores grandes (`text`, `bytea`, `jsonb` de varios kilobytes) se **comprimen** y, si siguen siendo grandes, se guardan **fuera de línea** en una tabla **TOAST** (*The Oversized-Attribute Storage Technique*) asociada a la tabla, troceados en fragmentos de unos 2 kB. Cada tabla con columnas de longitud variable tiene su tabla TOAST (en el esquema `pg_toast`) con su índice, y ambos son archivos adicionales. Por eso el tamaño "de la tabla" (`pg_relation_size`) puede ser mucho menor que su tamaño real (`pg_total_relation_size`, que incluye TOAST e índices).

### 2.4. El directorio `base`

```text
base/
├── 1/          ← template1 (OID 1)
├── 4/          ← template0
├── 5/          ← postgres
├── 16384/      ← base de datos "erp" (OID 16384)
│   ├── 16385          tabla (fork principal)
│   ├── 16385_fsm
│   ├── 16385_vm
│   ├── 16385.1        segundo segmento (tabla de más de 1 GB)
│   ├── 16390          índice
│   ├── PG_VERSION
│   └── pg_filenode.map   relaciones del catálogo "mapeadas"
└── pgsql_tmp/   archivos temporales de consultas (ordenaciones, hash) en el tablespace por defecto
```

Los OID concretos de las bases plantilla dependen de la versión; los de las bases de usuario se asignan al crearlas.

### 2.5. El directorio `global`

Contiene los **catálogos compartidos** por todas las bases ([S14D2](S14D2_CLUSTERS.md), sección 2.2) y:

| Archivo | Contenido |
| --- | --- |
| **`pg_control`** | Archivo de control (8 kB): versión del formato y del catálogo, **identificador del sistema**, estado del clúster, posición del último punto de control, tamaño de bloque y de segmento de WAL, versión de las sumas de verificación, parámetros críticos. Se lee con `pg_controldata`. Si se pierde o se corrompe, el clúster no arranca |
| `pg_filenode.map` | Correspondencia de los catálogos compartidos "mapeados" con sus archivos |
| `pg_internal.init` | Caché de descriptores del catálogo (se regenera si falta) |

### 2.6. El WAL: `pg_wal`

| Elemento | Descripción |
| --- | --- |
| **Segmentos** | Archivos de 16 MB (o el tamaño elegido en `initdb`) con nombres hexadecimales de 24 caracteres: `TTTTTTTTXXXXXXXXYYYYYYYY` (línea temporal + número de segmento) |
| `archive_status/` | Por cada segmento pendiente de archivar, `<segmento>.ready`; tras archivarlo con éxito, `<segmento>.done` |
| Archivos de historia | `<línea temporal>.history`: historia de las líneas temporales tras promociones y recuperaciones |
| `summaries/` (17+) | Resúmenes del WAL generados con `summarize_wal = on`, usados por las copias incrementales de `pg_basebackup` |

El número de segmentos conservados depende de `max_wal_size`, `min_wal_size`, `wal_keep_size`, las **ranuras de replicación** y el **archivado**: un segmento no se recicla ni se elimina hasta que lo ha cubierto un punto de control, se ha archivado (si `archive_mode` está activo) y lo han consumido las ranuras. Por eso un archivado que falla o una ranura abandonada hacen **crecer `pg_wal` sin límite** hasta llenar el volumen, y entonces el servidor se **detiene** (`PANIC: could not write to file "pg_wal/..."`).

### 2.7. Directorios del estado de las transacciones

| Directorio | Contenido | Estructura |
| --- | --- | --- |
| **`pg_xact`** (antes `pg_clog`) | Estado de cada XID (2 bits) | Archivos SLRU de 256 kB |
| `pg_subtrans` | Padre de cada subtransacción | SLRU (se reconstruye en cada arranque) |
| `pg_multixact/members`, `offsets` | Grupos de transacciones que comparten bloqueos de fila | SLRU |
| `pg_commit_ts` | Marca de tiempo de confirmación por XID | SLRU (con `track_commit_timestamp`) |
| `pg_serial` | Datos para SSI | SLRU |
| `pg_twophase` | Una entrada por transacción preparada | Archivos de estado |

Estos directorios **no son registros que se puedan borrar**: son parte esencial del clúster. Se truncan automáticamente cuando `VACUUM` avanza el horizonte de congelamiento. El cambio de nombre de `pg_clog` a `pg_xact` y de `pg_xlog` a `pg_wal` en la versión 10 se hizo precisamente porque había administradores que los borraban creyendo que eran logs.

### 2.8. Archivos de configuración

| Archivo | Función | Cómo se modifica |
| --- | --- | --- |
| **`postgresql.conf`** | Parámetros del servidor | Edición manual o gestión de configuración; admite `include`, `include_if_exists` e `include_dir` |
| **`postgresql.auto.conf`** | Parámetros fijados con `ALTER SYSTEM`; se lee **después** de `postgresql.conf` y **prevalece** | Solo con `ALTER SYSTEM` (no editarlo a mano); PostgreSQL 17 permite desactivar `ALTER SYSTEM` con `allow_alter_system = off` |
| **`pg_hba.conf`** | Reglas de autenticación | Edición y recarga; admite `include` (16+) |
| `pg_ident.conf` | Correspondencias de nombres de usuario externos (`peer`, certificados, GSSAPI) | Edición y recarga |

La ubicación de estos archivos puede cambiarse con los parámetros `config_file`, `hba_file`, `ident_file` y `data_directory` (este último permite tener la configuración fuera del directorio de datos, como hace Debian).

### 2.9. Archivos de señal y de copia

| Archivo | Significado |
| --- | --- |
| `postmaster.pid` | Bloqueo del directorio de datos y estado del servidor en ejecución ([S14D4](S14D4_PG_CTL_SYSTEMD.md), sección 4.1) |
| `postmaster.opts` | Opciones de línea de comandos del último arranque (usadas por `pg_ctl restart`) |
| **`standby.signal`** | Al arrancar, el servidor entra en modo **réplica** (desde la versión 12; antes, `recovery.conf`) |
| **`recovery.signal`** | Al arrancar, realiza una **recuperación desde el archivo** (por ejemplo, hasta un punto en el tiempo) y después se promociona |
| `backup_label` | Lo crea una copia base: indica desde qué punto de control debe empezar la recuperación de esa copia. Si se borra de una copia restaurada, la recuperación empezaría en un punto incorrecto y la copia quedaría **corrupta** |
| `tablespace_map` | En copias base, correspondencia de los tablespaces |
| `current_logfiles` | Archivos de log en uso por el recolector |

### 2.10. Tablespaces

Un **tablespace** es un directorio fuera de `PGDATA` donde PostgreSQL puede guardar tablas e índices:

```text
CREATE TABLESPACE rapido LOCATION '/pgfast/ts_rapido';

/pgfast/ts_rapido/
└── PG_17_202406281/         subdirectorio por versión mayor y versión del catálogo
    └── 16384/               una carpeta por base que tenga objetos en este tablespace
        └── 24577            archivos de relación

PGDATA/pg_tblspc/
└── 24576 -> /pgfast/ts_rapido     enlace simbólico (OID del tablespace)
```

| Consideración | Detalle |
| --- | --- |
| Uso legítimo | Colocar objetos en almacenamiento con otras características (más rápido, más barato), o repartir capacidad cuando un volumen no basta |
| **No** son unidades de copia ni de recuperación independientes | Un tablespace forma parte del clúster: no se puede restaurar ni mover a otro clúster por separado (a diferencia de los tablespaces transportables de Oracle) |
| Pérdida del volumen | El clúster queda dañado (los objetos de ese tablespace son inaccesibles y las copias físicas lo incluyen) |
| Nunca dentro de `PGDATA` | Provoca problemas en copias y herramientas |
| `temp_tablespaces` | Tablespaces para archivos temporales y tablas temporales |
| Con almacenamiento flexible (LVM, SAN, nube) | Suele ser preferible ampliar el volumen que crear tablespaces |

### 2.11. Archivos temporales y otros directorios fuera de `PGDATA`

| Elemento | Ubicación | Contenido |
| --- | --- | --- |
| Archivos temporales de consultas | `base/pgsql_tmp/` o `<tablespace>/PG_.../pgsql_tmp/` | Ordenaciones, *hash*, resultados intermedios que no caben en `work_mem`; se eliminan al terminar la operación (y al arrancar, si quedaron de una caída) |
| **Sockets Unix** y su bloqueo | `/run/postgresql/` (paquetes) o `/tmp` (compilado) — `unix_socket_directories` | `.s.PGSQL.5432` y `.s.PGSQL.5432.lock` ([S10D3](S10D3_PUERTOS_SOCKETS.md)) |
| Archivo PID externo | `external_pid_file` (opcional) | PID del *postmaster* fuera del directorio de datos |
| Memoria compartida dinámica | `/dev/shm` (tipo `posix`, habitual en Linux) | Segmentos para consultas paralelas y otras estructuras |
| Registros | `log_directory` (relativo a `PGDATA` o absoluto) | Archivos de log |

---

## 3. Arquitectura y componentes

### 3.1. Disposición según la distribución

| Elemento | Paquetes PGDG (Red Hat) | Debian/Ubuntu |
| --- | --- | --- |
| Binarios | `/usr/pgsql-17/bin` | `/usr/lib/postgresql/17/bin` |
| Datos | `/var/lib/pgsql/17/data` | `/var/lib/postgresql/17/main` |
| **Configuración** | **Dentro de `PGDATA`** | **`/etc/postgresql/17/main/`** (con `data_directory` apuntando a los datos) |
| Registros | `PGDATA/log/` (recolector) | `/var/log/postgresql/postgresql-17-main.log` |
| *Sockets* | `/run/postgresql` (y `/tmp`) | `/var/run/postgresql` |
| Directorio personal de `postgres` | `/var/lib/pgsql` | `/var/lib/postgresql` |
| Estándar habitual en producción | Volúmenes propios: `/pgdata/<versión>/<clúster>`, `/pgwal/...` | Igual, con `createcluster.conf` |

### 3.2. Permisos

| Elemento | Permisos | Motivo |
| --- | --- | --- |
| `PGDATA` y contenido | `0700` / `0600` (o `0750` / `0640` con acceso de grupo, `initdb -g`) propiedad de `postgres` | El servidor **se niega a arrancar** si el directorio tiene permisos más abiertos |
| Clave privada TLS | `0600` propiedad de `postgres` (o `0640` de `root`) | [S10D5](S10D5_TLS_CERTIFICADOS.md) |
| Tablespaces y directorio de WAL externo | Propiedad de `postgres`, `0700` | Igual que `PGDATA` |
| SELinux | Contexto `postgresql_db_t` para datos, WAL y tablespaces; `postgresql_log_t` para registros fuera de `PGDATA` | [S14D1](S14D1_INSTALACION_AVANZADA.md), sección 6.7 |

### 3.3. Copias físicas y estructura de archivos

Una copia física coherente **no** puede obtenerse copiando el directorio de datos con el servidor en marcha sin más: los archivos cambian durante la copia (páginas rotas, archivos copiados en momentos distintos). Las formas correctas son:

| Método | Fundamento |
| --- | --- |
| Servidor **detenido limpiamente** + copia de archivos | Los archivos están en un estado coherente |
| **`pg_basebackup`** (o herramientas como pgBackRest, Barman) | Inicia una copia base (punto de control, `backup_label`), copia los archivos mientras cambian y garantiza que el WAL necesario para hacerlos coherentes se incluya o se archive |
| Instantáneas del almacenamiento | Atómicas para **todos** los volúmenes a la vez (datos, WAL, tablespaces) o combinadas con el modo de copia base |

En una copia restaurada, hay archivos que se **excluyen** o regeneran (`postmaster.pid`, `pg_stat_tmp`, contenido de `pg_replslot`, `pgsql_tmp`, `pg_dynshmem`...), y otros **imprescindibles** (`backup_label`). Las copias de seguridad se estudiarán en profundidad en su módulo.

---

## 4. Funcionamiento interno

### 4.1. De una tabla a su archivo

```text
SELECT pg_relation_filepath('ventas.pedido');   →  base/16384/24611

  base/      directorio de bases del tablespace pg_default
  16384      OID de la base (pg_database.oid)
  24611      relfilenode actual de la tabla (pg_class.relfilenode)
```

Una página concreta se localiza por **número de bloque**: el bloque *n* está en el segmento `n / 131072` (bloques de 8 kB en segmentos de 1 GB), en el desplazamiento `(n mod 131072) × 8192`. El identificador físico de una fila (`ctid`, por ejemplo `(1523, 7)`) indica bloque y posición dentro del bloque ([S11D3](S11D3_MVCC.md), sección 2.2).

### 4.2. Reescritura de relaciones

Operaciones como `TRUNCATE`, `VACUUM FULL`, `CLUSTER`, `REINDEX` o `ALTER TABLE ... SET TABLESPACE` crean archivos **nuevos** con un relfilenode nuevo y, al confirmar, eliminan los antiguos. Consecuencias:

- Durante la operación, el espacio necesario es el de la relación **más** la nueva copia.
- Una transacción revertida elimina los archivos nuevos.
- Los archivos huérfanos (por una caída en mitad de la operación en versiones antiguas o por errores) pueden quedar ocupando espacio; se detectan comparando los archivos del directorio con el catálogo.

### 4.3. Ciclo de vida de los segmentos de WAL

1. Las sesiones escriben registros en los búferes de WAL; el *walwriter* y los `COMMIT` los escriben al **segmento actual**.
2. Al llenarse el segmento, se pasa al siguiente (preferentemente un segmento **reciclado**, renombrado, para no crear archivos nuevos).
3. Si `archive_mode = on`, se crea `archive_status/<segmento>.ready` y el **archivador** ejecuta `archive_command` (o `archive_library`); si tiene éxito, el estado pasa a `.done`.
4. Tras un punto de control, los segmentos anteriores a su posición de *redo* ya no son necesarios para la recuperación tras caída; se **reciclan** o **eliminan** si además están archivados y ninguna ranura de replicación ni `wal_keep_size` los retienen.

### 4.4. Estadísticas acumuladas en disco

Desde PostgreSQL 15, las estadísticas acumuladas (`pg_stat_*`) se mantienen en **memoria compartida** y se escriben en `pg_stat/` solo al **detenerse limpiamente**; al arrancar se cargan. Tras una **caída** o una parada inmediata, las estadísticas acumuladas se **reinician** (se pierden los contadores, como `n_dead_tup` o el uso de índices), lo que afecta a autovacuum hasta que se vuelven a acumular y a los análisis de "índices no usados" ([S13D1](S13D1_SQL_TUNING_BASICO.md), sección 6.8).

---

## 5. Conceptos técnicos importantes

### 5.1. Lo que nunca debe hacerse a mano

| Acción | Consecuencia |
| --- | --- |
| Borrar segmentos de `pg_wal` para liberar espacio | Clúster irrecuperable o pérdida de datos; réplicas y copias inservibles. La solución es corregir la causa (archivado, ranuras) |
| Borrar archivos de `pg_xact`, `pg_multixact`, `pg_subtrans` | Pérdida de la información de visibilidad: datos corruptos |
| Borrar `postmaster.pid` con el servidor en marcha | Posible arranque de un segundo servidor sobre los mismos datos |
| Borrar `backup_label` de una copia restaurada | Recuperación desde un punto incorrecto: copia corrupta |
| Editar `postgresql.auto.conf` a mano con el servidor en marcha | Cambios sobrescritos por `ALTER SYSTEM` |
| Copiar o mover archivos de relación entre bases o clústeres | Los archivos dependen del catálogo, del estado de las transacciones y del clúster; el resultado es basura |
| Ejecutar `pg_resetwal` sin necesidad extrema | Herramienta de último recurso que puede dejar datos inconsistentes |
| Antivirus o herramientas de copia de archivos sobre `PGDATA` en caliente | Bloqueos de archivos, copias incoherentes |

### 5.2. Vigilancia del espacio

| Elemento | Cómo medirlo |
| --- | --- |
| Bases | `pg_database_size()` |
| Tablas e índices | `pg_relation_size()`, `pg_table_size()` (con TOAST), `pg_indexes_size()`, `pg_total_relation_size()` |
| WAL | `pg_ls_waldir()`, `pg_ls_archive_statusdir()` (cuenta de `.ready` = archivado atrasado) |
| Retención por ranuras | `pg_replication_slots` (`restart_lsn`, `wal_status`, `safe_wal_size`) |
| Temporales | `pg_ls_tmpdir()`; `pg_stat_database.temp_bytes`; `log_temp_files` |
| Registros | `pg_ls_logdir()` |
| Volúmenes | `df` sobre cada punto de montaje (datos, WAL, tablespaces, registros) |

Alertas habituales: ocupación del volumen de WAL (con margen amplio), número de segmentos `.ready` crecientes, ranuras inactivas con WAL retenido, crecimiento de los temporales.

### 5.3. Mover componentes del clúster

| Movimiento | Procedimiento (resumen) |
| --- | --- |
| Directorio de datos completo | Detener; copiar conservando propietario, permisos y enlaces; ajustar `PGDATA` en la unidad (*drop-in*) o `data_directory`; SELinux; arrancar |
| WAL a otro volumen | Detener; mover `pg_wal`; crear el enlace simbólico; SELinux; arrancar |
| Tablas a otro tablespace | `ALTER TABLE ... SET TABLESPACE` (reescribe la tabla con bloqueo exclusivo) o herramientas en línea |
| Tablespace completo a otra ruta | Detener; mover el directorio; actualizar el enlace en `pg_tblspc`; arrancar |

---

## 6. Ejemplos ilustrativos

### 6.1. Recorrido del directorio de datos

```bash
sudo -u postgres ls -la /pgdata/17/main
# drwx------. 20 postgres postgres   4096 dic 11 07:02 .
# -rw-------.  1 postgres postgres      3 nov  2 10:15 PG_VERSION
# drwx------.  7 postgres postgres     67 nov  2 10:20 base
# -rw-------.  1 postgres postgres     30 dic 11 07:02 current_logfiles
# drwx------.  2 postgres postgres   4096 dic 11 07:02 global
# drwx------.  2 postgres postgres     58 dic 11 00:00 log
# ...
# lrwxrwxrwx.  1 postgres postgres     14 nov  2 10:15 pg_wal -> /pgwal/17/main
# ...
# -rw-------.  1 postgres postgres  30202 nov  2 10:30 postgresql.conf
# -rw-------.  1 postgres postgres    188 dic 11 07:02 postmaster.opts
# -rw-------.  1 postgres postgres     98 dic 11 07:02 postmaster.pid
```

`pg_wal` es un enlace simbólico al volumen de WAL creado con `initdb --waldir`.

### 6.2. Contenido de `postmaster.pid`

```bash
sudo -u postgres cat /pgdata/17/main/postmaster.pid
# 2208                       PID del postmaster
# /pgdata/17/main            directorio de datos
# 1733918534                 hora de inicio (época Unix)
# 5432                       puerto
# /run/postgresql            directorio del socket
# *                          direcciones de escucha
#   4718593     32769        clave y ID de la memoria compartida
# ready                      estado
```

### 6.3. De la tabla al archivo y tamaños

```sql
SELECT current_setting('data_directory')          AS pgdata,
       pg_relation_filepath('ventas.pedido')      AS archivo,
       pg_relation_filenode('ventas.pedido')      AS relfilenode,
       pg_size_pretty(pg_relation_size('ventas.pedido'))       AS tabla,
       pg_size_pretty(pg_table_size('ventas.pedido'))          AS tabla_con_toast,
       pg_size_pretty(pg_indexes_size('ventas.pedido'))        AS indices,
       pg_size_pretty(pg_total_relation_size('ventas.pedido')) AS total;
```

```text
     pgdata      |     archivo      | relfilenode | tabla | tabla_con_toast | indices | total
-----------------+------------------+-------------+-------+-----------------+---------+-------
 /pgdata/17/main | base/16384/24611 |       24611 | 18 GB | 21 GB           | 9 GB    | 30 GB
```

```bash
sudo -u postgres ls -lh /pgdata/17/main/base/16384/24611*
# -rw-------. 1 postgres postgres 1,0G ... 24611
# -rw-------. 1 postgres postgres 1,0G ... 24611.1
# ...
# -rw-------. 1 postgres postgres 412M ... 24611.17
# -rw-------. 1 postgres postgres 4,6M ... 24611_fsm
# -rw-------. 1 postgres postgres 584K ... 24611_vm
```

Resultado ilustrativo: 18 segmentos de hasta 1 GB más los mapas de espacio libre y de visibilidad.

### 6.4. Estado del WAL y del archivado

```sql
-- Número y tamaño de los segmentos en pg_wal
SELECT count(*) AS segmentos, pg_size_pretty(sum(size)) AS total FROM pg_ls_waldir();

-- Segmentos pendientes de archivar (crecimiento = archivado atrasado o fallando)
SELECT count(*) AS pendientes FROM pg_ls_archive_statusdir() WHERE name LIKE '%.ready';

-- Estado del archivador
SELECT archived_count, last_archived_wal, failed_count, last_failed_wal, last_failed_time
FROM   pg_stat_archiver;

-- WAL retenido por ranuras de replicación
SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retenido
FROM   pg_replication_slots;
```

### 6.5. Archivos temporales en uso

```sql
SELECT name, pg_size_pretty(size) AS tamano, modification
FROM   pg_ls_tmpdir()
ORDER  BY size DESC;
--          name           | tamano | modification
-- ------------------------+--------+------------------------
--  pgsql_tmp41822.0       | 1024 MB | 2026-12-11 10:41:07-05
--  pgsql_tmp41822.1       | 640 MB  | 2026-12-11 10:41:12-05

SELECT pid, usename, left(query, 60) FROM pg_stat_activity WHERE pid = 41822;
```

El número del nombre del archivo temporal es el PID del proceso que lo creó.

### 6.6. Tablespaces

```sql
SELECT spcname, pg_tablespace_location(oid) AS ubicacion,
       pg_size_pretty(pg_tablespace_size(oid)) AS tamano
FROM   pg_tablespace;
--   spcname   |     ubicacion     | tamano
-- ------------+-------------------+--------
--  pg_default |                   | 212 GB
--  pg_global  |                   | 1200 kB
--  rapido     | /pgfast/ts_rapido | 48 GB
```

```bash
sudo -u postgres ls -l /pgdata/17/main/pg_tblspc
# lrwxrwxrwx. 1 postgres postgres 17 ... 24576 -> /pgfast/ts_rapido
```

### 6.7. Configuración fuera del directorio de datos (Debian)

```sql
SELECT name, setting FROM pg_settings
WHERE  name IN ('data_directory', 'config_file', 'hba_file', 'ident_file', 'unix_socket_directories', 'log_directory');
--          name           |                 setting
-- ------------------------+------------------------------------------
--  config_file            | /etc/postgresql/17/main/postgresql.conf
--  data_directory         | /var/lib/postgresql/17/main
--  hba_file               | /etc/postgresql/17/main/pg_hba.conf
--  ident_file             | /etc/postgresql/17/main/pg_ident.conf
--  log_directory          | log
--  unix_socket_directories| /var/run/postgresql
```

Consultar estos parámetros es la forma fiable de saber dónde está cada archivo en un servidor desconocido.

### 6.8. Mover el WAL a otro volumen

```bash
sudo systemctl stop postgresql-17
sudo install -d -o postgres -g postgres -m 0700 /pgwal/17
sudo -u postgres mv /pgdata/17/main/pg_wal /pgwal/17/main
sudo -u postgres ln -s /pgwal/17/main /pgdata/17/main/pg_wal
sudo semanage fcontext -a -t postgresql_db_t "/pgwal(/.*)?" && sudo restorecon -Rv /pgwal
# Añadir /pgwal a RequiresMountsFor en el drop-in de la unidad (S14D4)
sudo systemctl start postgresql-17
```

### 6.9. Señales de recuperación en un directorio de datos

```bash
sudo -u postgres ls /pgdata/17/replica1 | grep -E 'signal|backup_label'
# standby.signal            ← al arrancar, este clúster funcionará como réplica
```

---

## 7. Enfoque profesional DBA

- **Conocer el mapa del directorio de datos** y la función de cada subdirectorio, para diagnosticar con rapidez y no confundir componentes esenciales con registros.
- **Localizar los archivos** de un servidor desconocido consultando `data_directory`, `config_file`, `hba_file`, `log_directory`, `unix_socket_directories` y `pg_tablespace`, en lugar de suponer rutas.
- **Vigilar el espacio** por componente (bases, relaciones con TOAST e índices, WAL, archivado pendiente, ranuras, temporales, registros) con alertas tempranas, en especial para `pg_wal`.
- **No tocar nunca a mano** `pg_wal`, `pg_xact`, `pg_multixact`, `postmaster.pid`, `backup_label` ni archivos de relación; corregir siempre la causa del crecimiento.
- **Mantener permisos y contextos de SELinux** correctos en datos, WAL, tablespaces y registros.
- **Usar tablespaces con criterio**: solo para necesidades reales de almacenamiento, nunca dentro de `PGDATA`, sabiendo que no son unidades de recuperación independientes.
- **Hacer copias físicas solo con métodos coherentes** (`pg_basebackup` o herramientas especializadas, o servidor detenido) y conservar `backup_label` en las restauraciones.
- **Planificar los movimientos** (datos, WAL, tablespaces) con parada, permisos, SELinux y dependencias de montajes actualizados.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `pg_wal` en el mismo volumen que los datos | Un volumen lleno detiene el servidor | Volumen separado y alertas |
| Archivado fallando | `pg_wal` crece hasta llenar el volumen | Vigilar `pg_stat_archiver` y los `.ready` |
| Ranura de replicación inactiva | WAL retenido indefinidamente | Vigilar ranuras; `max_slot_wal_keep_size` |
| Borrar WAL o `pg_xact` "para liberar espacio" | Clúster dañado | Nunca; corregir la causa |
| Permisos abiertos en `PGDATA` | El servidor no arranca; exposición de datos | `0700`/`0600` (o acceso de grupo controlado) |
| Directorios no estándar sin contexto SELinux | Acceso denegado | `semanage fcontext` + `restorecon` |
| Tablespace dentro de `PGDATA` | Problemas en copias y herramientas | Fuera de `PGDATA` |
| Tablespaces en volúmenes sin la misma protección que los datos | Pérdida parcial del clúster | Mismo nivel de redundancia y copia |
| Esperar que un tablespace se restaure por separado | No es posible | Recuperación del clúster completo |
| Copiar `PGDATA` en caliente con herramientas de archivos | Copia incoherente | `pg_basebackup` o herramientas especializadas |
| Eliminar `backup_label` de una restauración | Corrupción de la copia restaurada | Conservarlo |
| Archivos temporales muy grandes | Volumen lleno, consultas que fallan | `temp_file_limit`, `log_temp_files`, optimizar consultas |
| Suponer que el nombre de archivo es el OID | Diagnósticos erróneos tras reescrituras | `pg_relation_filepath()` |
| Parada inmediata o caída | Pérdida de las estadísticas acumuladas (15+) | Parada rápida; tenerlo en cuenta en análisis de uso |
| Antivirus o indexadores sobre `PGDATA` | Bloqueos y errores de E/S | Excluir los directorios de PostgreSQL |

---

## 9. Resumen conceptual

- Un clúster vive en el **directorio de datos** (`PGDATA`), con archivos normales del sistema operativo; la disposición difiere entre distribuciones (configuración dentro de `PGDATA` en Red Hat; en `/etc/postgresql/...` en Debian).
- **`base/<oid_base>/`** contiene los archivos de cada relación: el *fork* principal en **segmentos de 1 GB**, el **mapa de espacio libre** (`_fsm`), el **mapa de visibilidad** (`_vm`) y el *fork* de inicialización de las tablas `UNLOGGED`; el nombre es el **relfilenode**, que cambia al reescribir la relación. Los valores grandes van a tablas **TOAST**.
- **`global/`** contiene los catálogos compartidos y **`pg_control`** (identificador del sistema, estado, último punto de control, tamaños).
- **`pg_wal/`** contiene los segmentos de WAL (con `archive_status/` y, desde 17, `summaries/`); crece si falla el archivado o si hay ranuras abandonadas, y si se llena el servidor se detiene.
- **`pg_xact`**, `pg_multixact`, `pg_subtrans`, `pg_commit_ts`, `pg_serial` y `pg_twophase` guardan el **estado de las transacciones**: son esenciales y nunca se borran a mano.
- Los archivos de **configuración** (`postgresql.conf`, `postgresql.auto.conf` con prioridad, `pg_hba.conf`, `pg_ident.conf`) y de **control y señal** (`PG_VERSION`, `postmaster.pid`, `postmaster.opts`, `standby.signal`, `recovery.signal`, `backup_label`, `tablespace_map`) determinan cómo arranca y se comporta el clúster.
- Los **tablespaces** son directorios externos enlazados desde `pg_tblspc/`, útiles para colocar objetos en otro almacenamiento, pero no son unidades de recuperación independientes.
- Los **temporales** van a `pgsql_tmp`, los *sockets* a `/run/postgresql` y la memoria compartida dinámica a `/dev/shm`.
- El DBA localiza los archivos con los parámetros del servidor, vigila el espacio por componente, mantiene permisos y SELinux, mueve componentes con el servidor detenido y nunca manipula a mano los archivos internos.

---

## Referencias y documentación oficial

- [PostgreSQL — Database File Layout](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [PostgreSQL — TOAST](https://www.postgresql.org/docs/current/storage-toast.html)
- [PostgreSQL — Free Space Map](https://www.postgresql.org/docs/current/storage-fsm.html), [Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html) e [Initialization Fork](https://www.postgresql.org/docs/current/storage-init.html)
- [PostgreSQL — Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL — WAL Internals (nombres y ciclo de los segmentos)](https://www.postgresql.org/docs/current/wal-internals.html)
- [PostgreSQL — Write Ahead Log: configuración (`max_wal_size`, `wal_keep_size`, `summarize_wal`)](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [PostgreSQL — File Locations (`data_directory`, `config_file`, `hba_file`, `ident_file`, `external_pid_file`)](https://www.postgresql.org/docs/current/runtime-config-file-locations.html)
- [PostgreSQL — Tablespaces](https://www.postgresql.org/docs/current/manage-ag-tablespaces.html)
- [PostgreSQL — Database Object Management Functions (`pg_relation_filepath`, tamaños)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-DBOBJECT)
- [PostgreSQL — Generic File Access Functions (`pg_ls_waldir`, `pg_ls_tmpdir`, `pg_ls_logdir`, `pg_ls_archive_statusdir`)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-GENFILE)
- [PostgreSQL — Making a Base Backup Using the Low Level API (`backup_label`, `tablespace_map`)](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [PostgreSQL — Hot Standby y recuperación (`standby.signal`, `recovery.signal`)](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL — The Cumulative Statistics System (persistencia en `pg_stat`)](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL 10 — Release Notes (cambio de nombre de `pg_xlog` y `pg_clog`)](https://www.postgresql.org/docs/release/10.0/)

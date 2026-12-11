# `pg_ctl` y `systemd`: control del servicio

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia cómo se **arranca, detiene, reinicia y recarga** un clúster de PostgreSQL ([S14D2](S14D2_CLUSTERS.md)): la utilidad **`pg_ctl`** y sus operaciones; las **señales** con las que se controla el *postmaster*; los tres **modos de parada** (inteligente, rápido e inmediato) y sus consecuencias; la **secuencia de arranque** (archivo `postmaster.pid`, recuperación, aceptación de conexiones) y de parada (punto de control de cierre); la **recarga** de la configuración frente al **reinicio** (contexto de los parámetros); y la integración con **`systemd`**: las unidades de los paquetes PGDG y de Debian, la notificación de disponibilidad, `KillMode` y `KillSignal`, la protección frente al OOM killer, las modificaciones mediante archivos *drop-in*, las dependencias de montajes y red, los límites de recursos, los registros en `journald`, y la coexistencia con gestores de alta disponibilidad. Los procesos y servicios de Linux se estudiaron en [S9D2](S9D2_PROCESOS_SERVICIOS.md); la creación del clúster en [S14D3](S14D3_INITDB.md); los archivos del directorio de datos (incluido `postmaster.pid`) en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**; `systemd` en RHEL 8/9 y Debian/Ubuntu actuales.

---

## 1. Introducción

Arrancar y detener una base de datos parece trivial, pero en producción cada operación tiene consecuencias:

- Una **parada** puede esperar indefinidamente a que terminen las sesiones, cortarlas limpiamente o abortar todo y obligar a una **recuperación** en el siguiente arranque.
- Un **reinicio** innecesario corta todas las conexiones de las aplicaciones; muchos cambios de configuración solo requieren una **recarga** sin interrupción.
- Un **arranque** puede tardar segundos u horas según cuánto WAL haya que reproducir.
- Si el servicio se controla a la vez con `pg_ctl` y con `systemd`, el sistema puede **perder el control** del proceso: `systemd` cree que el servicio está detenido cuando está en ejecución, o lo reinicia cuando no debe.
- El arranque automático debe esperar a que estén **montados** los volúmenes de datos y WAL, y la parada del sistema operativo debe dar **tiempo suficiente** al servidor para cerrar limpiamente.

Este documento explica los mecanismos para que el DBA controle el servicio con precisión y sin sorpresas.

---

## 2. Fundamentos y conceptos

### 2.1. El *postmaster* y las señales

El proceso principal de un clúster, el **postmaster** (el ejecutable `postgres` lanzado con `-D directorio`), se controla mediante **señales** del sistema operativo ([S9D2](S9D2_PROCESOS_SERVICIOS.md)):

| Señal | Efecto en el *postmaster* |
| --- | --- |
| **`SIGHUP`** | **Recargar** los archivos de configuración (`postgresql.conf`, `postgresql.auto.conf`, `pg_hba.conf`, `pg_ident.conf`) y propagar la señal a todos los procesos |
| **`SIGTERM`** | Parada **inteligente** (*smart*) |
| **`SIGINT`** | Parada **rápida** (*fast*) |
| **`SIGQUIT`** | Parada **inmediata** (*immediate*) |
| `SIGUSR1`, `SIGUSR2` | Uso interno |
| `SIGKILL` | **No debe enviarse** al *postmaster*: muere sin poder avisar a sus procesos hijos ni liberar la memoria compartida, y los procesos huérfanos pueden seguir en ejecución |

`pg_ctl` y las unidades de `systemd` son, en esencia, formas cómodas y seguras de enviar estas señales.

### 2.2. Modos de parada

| Modo | Señal | Comportamiento | Siguiente arranque |
| --- | --- | --- | --- |
| **Smart** (inteligente) | `SIGTERM` | No admite conexiones nuevas y **espera a que terminen todas las sesiones** existentes (y, en una réplica, sigue aplicando el WAL); después realiza un punto de control de cierre | Normal, sin recuperación |
| **Fast** (rápido) — **por defecto en `pg_ctl` desde 9.5** | `SIGINT` | No admite conexiones nuevas, **termina las sesiones** (revirtiendo sus transacciones en curso), realiza un **punto de control de cierre** y termina | Normal, sin recuperación |
| **Immediate** (inmediato) | `SIGQUIT` | Termina todos los procesos **sin punto de control ni escritura de datos** pendientes | **Recuperación tras caída**: reproduce el WAL desde el último punto de control ([S11D2](S11D2_ACID.md), sección 4.1) |

Consideraciones:

- **Smart** casi nunca termina en sistemas con pools de conexiones (las conexiones del pool no se cierran solas); es útil solo en sistemas sin sesiones persistentes.
- **Fast** es la parada normal de un servidor de producción: rápida y limpia.
- **Immediate** no pierde datos confirmados (están en el WAL), pero el siguiente arranque tarda más; se reserva para emergencias (por ejemplo, cuando una parada rápida no progresa).

### 2.3. Recarga frente a reinicio

Cada parámetro de configuración tiene un **contexto** (`pg_settings.context`) que indica cuándo puede cambiarse:

| Contexto | Cuándo se aplica un cambio | Ejemplos |
| --- | --- | --- |
| `internal` | No se puede cambiar (fijado al compilar o al crear el clúster) | `block_size`, `wal_segment_size`, `data_checksums` |
| **`postmaster`** | Solo al **reiniciar** el servidor | `shared_buffers`, `max_connections`, `listen_addresses`, `port`, `shared_preload_libraries`, `wal_level`, `max_wal_senders` |
| **`sighup`** | Con una **recarga** (sin cortar sesiones) | `pg_hba.conf`, `log_*`, `autovacuum_*`, `checkpoint_timeout`, `max_wal_size`, `archive_command` |
| `superuser-backend`, `backend` | Al iniciar cada sesión (cambios en el archivo afectan a las sesiones nuevas tras recargar) | `log_connections`, `ignore_system_indexes` |
| `superuser` | Por sesión (superusuario o con privilegio concedido) o por recarga | `log_min_duration_statement`, `lc_messages` |
| `user` | Por sesión con `SET` | `work_mem`, `statement_timeout`, `search_path` |

Tras una recarga, los parámetros de contexto `postmaster` modificados en el archivo **no** se aplican: `pg_settings.pending_restart` muestra `true` y el log registra que se necesita un reinicio.

### 2.4. `pg_ctl`

`pg_ctl` es la utilidad de control del servidor incluida con PostgreSQL:

| Operación | Efecto |
| --- | --- |
| `init` / `initdb` | Ejecuta `initdb` |
| **`start`** | Arranca el *postmaster* en segundo plano (`-l archivo` para su salida, `-o "opciones"` para pasarle opciones) |
| **`stop`** | Detiene el servidor (`-m smart\|fast\|immediate`; `fast` por defecto) |
| **`restart`** | Detiene y arranca (reutilizando las opciones de línea de comandos guardadas en `postmaster.opts`) |
| **`reload`** | Envía `SIGHUP` |
| **`status`** | Indica si el servidor está en ejecución (según `postmaster.pid` y el proceso) y con qué línea de comandos |
| `promote` | Promociona una réplica a primario |
| `logrotate` | Pide al recolector de registros que rote el archivo de log (12+) |
| `kill SEÑAL PID` | Envía una señal (útil en Windows) |

Opciones de espera: desde PostgreSQL 10, `pg_ctl` **espera** por defecto (`-w`) a que la operación termine (por ejemplo, a que el servidor acepte conexiones o a que se haya detenido), hasta `-t` segundos (60 por defecto); `-W` no espera.

### 2.5. `systemd`

En las distribuciones Linux actuales, el servicio se gestiona con **`systemd`**: el gestor de servicios arranca el servidor al iniciar el sistema, lo detiene al apagarlo, lo vigila y registra su salida. El DBA interactúa con él mediante `systemctl` (`start`, `stop`, `restart`, `reload`, `status`, `enable`, `disable`) y `journalctl`.

Principio fundamental: **si un servicio se gestiona con `systemd`, se arranca y se detiene con `systemctl`**. Arrancar con `pg_ctl` un clúster cuyo servicio controla `systemd` hace que el proceso quede fuera de su control (no lo detendrá al apagar el sistema, no reflejará su estado), y detener con `pg_ctl` un servicio arrancado por `systemd` puede provocar que este lo considere fallido o lo reinicie según la política de la unidad.

---

## 3. Arquitectura y componentes

### 3.1. Unidad de `systemd` de los paquetes PGDG (Red Hat)

Contenido representativo (simplificado) de `postgresql-17.service`:

```ini
[Unit]
Description=PostgreSQL 17 database server
Documentation=https://www.postgresql.org/docs/17/static/
After=syslog.target
After=network-online.target

[Service]
Type=notify
User=postgres
Group=postgres
Environment=PGDATA=/var/lib/pgsql/17/data/
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0
ExecStartPre=/usr/pgsql-17/bin/postgresql-17-check-db-dir ${PGDATA}
ExecStart=/usr/pgsql-17/bin/postgres -D ${PGDATA}
ExecReload=/bin/kill -HUP $MAINPID
KillMode=mixed
KillSignal=SIGINT
TimeoutSec=0
TimeoutStopSec=1h

[Install]
WantedBy=multi-user.target
```

| Directiva | Significado |
| --- | --- |
| **`Type=notify`** | El servidor (compilado con `--with-systemd`) **avisa** a `systemd` cuando está listo para aceptar conexiones; los servicios que dependen de él no arrancan antes. Durante una recuperación larga, la unidad permanece en estado "activating" |
| `User`, `Group` | El servidor se ejecuta como `postgres` |
| `Environment=PGDATA=...` | Directorio de datos del clúster |
| **`OOMScoreAdjust=-1000`** + `PG_OOM_ADJUST_FILE`/`VALUE` | El *postmaster* queda **protegido** frente al OOM killer, mientras que los procesos hijos (las sesiones) restablecen su puntuación a 0, de modo que, si el kernel debe terminar algo, elija una sesión y no el *postmaster* |
| `ExecStartPre` | Comprueba que el directorio de datos existe e está inicializado |
| `ExecStart` | Lanza `postgres -D` directamente (sin `pg_ctl`): `systemd` vigila al *postmaster* como proceso principal |
| `ExecReload` | Recarga con `SIGHUP` |
| **`KillSignal=SIGINT`** | `systemctl stop` envía `SIGINT`: **parada rápida** |
| **`KillMode=mixed`** | La señal de parada se envía **solo al proceso principal** (el *postmaster*, que ordena la parada a sus hijos); si al agotar el tiempo quedan procesos, `systemd` envía `SIGKILL` a todo el grupo |
| `TimeoutSec=0`, `TimeoutStopSec` | Sin límite de tiempo para arrancar (la recuperación puede ser larga) y un margen amplio para detenerse |
| `WantedBy=multi-user.target` | Arranque con el sistema cuando la unidad está habilitada (`systemctl enable`) |

### 3.2. Unidades de Debian

| Unidad | Función |
| --- | --- |
| `postgresql.service` | Unidad "paraguas": arrancar o detener todos los clústeres con `start.conf = auto` |
| **`postgresql@.service`** | **Plantilla** por clúster: `postgresql@17-main.service`; usa `pg_ctlcluster` para arrancar, detener y recargar el clúster `17/main` |
| `/etc/postgresql/17/main/start.conf` | `auto`, `manual` o `disabled` |
| `/etc/postgresql/17/main/pg_ctl.conf` | Opciones adicionales para `pg_ctl` |

En Debian, `pg_ctlcluster` usa internamente `pg_ctl`, y `systemd` gestiona la unidad con un tipo de servicio adecuado a ese modelo; el comportamiento de parada (modo y tiempos) se configura con las opciones de `pg_ctlcluster` y de la unidad.

### 3.3. Personalización mediante *drop-ins*

Las unidades de los paquetes se instalan en `/usr/lib/systemd/system/` (o `/lib/systemd/system/`) y se **sobrescriben** al actualizar los paquetes. Las personalizaciones se hacen con archivos de modificación (*drop-in*) en `/etc/systemd/system/<unidad>.d/*.conf`, creados con `systemctl edit <unidad>`:

| Personalización | Directiva |
| --- | --- |
| Directorio de datos no estándar | `Environment=PGDATA=/pgdata/17/main/` |
| **Esperar a que estén montados los volúmenes** | `RequiresMountsFor=/pgdata /pgwal` |
| Límite de archivos abiertos | `LimitNOFILE=65536` |
| Límites de memoria o CPU del servicio (cgroups) | `MemoryMax=`, `CPUQuota=`, `CPUWeight=` (con cuidado) |
| Tiempos de arranque y parada | `TimeoutStartSec=`, `TimeoutStopSec=` |
| Reinicio automático ante fallos | `Restart=on-failure` (decisión de diseño, ver sección 5.3) |
| Páginas enormes y otros entornos | `Environment=` |

### 3.4. Registros

| Destino | Configuración | Consulta |
| --- | --- | --- |
| **`journald`** | Con `logging_collector = off`, la salida estándar y de errores del servidor va al diario de `systemd` | `journalctl -u postgresql-17` |
| **Archivos propios** | Con `logging_collector = on` (habitual en los paquetes PGDG), el proceso recolector escribe en `log_directory` (dentro de `PGDATA` por defecto) con rotación por tiempo o tamaño; `journald` solo recibe los mensajes del arranque previos al recolector | Archivos en `log/`; `pg_current_logfile()` |
| `syslog` | `log_destination = 'syslog'` | Sistema de registros del SO |

La configuración detallada de los registros se estudia en la [Semana 15](../calendario.md).

---

## 4. Funcionamiento interno

### 4.1. Secuencia de arranque

1. `systemd` (o `pg_ctl`) lanza `postgres -D PGDATA` como usuario `postgres`.
2. El *postmaster* lee la **configuración** (`postgresql.conf`, `postgresql.auto.conf`, archivos incluidos) y valida los parámetros.
3. Comprueba el archivo **`postmaster.pid`**: si existe y el PID que contiene corresponde a un *postmaster* en ejecución sobre ese directorio, se niega a arrancar (evita dos servidores sobre los mismos datos). Si el archivo es de una ejecución anterior que terminó de forma anormal (PID inexistente), lo sustituye.
4. Crea **`postmaster.pid`** con su PID, directorio, hora de inicio, puerto, directorio del *socket*, direcciones de escucha, clave de memoria compartida y estado.
5. Reserva la **memoria compartida** (con páginas enormes si están configuradas) y los semáforos.
6. Abre los **sockets** de escucha (TCP en `listen_addresses`/`port` y Unix en `unix_socket_directories`); si el puerto está ocupado, falla ([S10D3](S10D3_PUERTOS_SOCKETS.md)).
7. Lanza el proceso **startup**, que lee `pg_control`:
   - Si el clúster se cerró **limpiamente** (`shut down`), no hay nada que recuperar.
   - Si **no** (`in production` tras una caída o una parada inmediata), realiza la **recuperación tras caída** reproduciendo el WAL desde el último punto de control.
   - Si existe `standby.signal` o `recovery.signal`, entra en modo réplica o de recuperación de archivo ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)).
8. Lanza los procesos de fondo (*checkpointer*, *background writer*, *walwriter*, *autovacuum launcher*, recolector de registros, archivador, *walsenders*...).
9. Al terminar la recuperación, el servidor **acepta conexiones**, actualiza el estado en `postmaster.pid` a `ready` y, con `Type=notify`, avisa a `systemd`.

### 4.2. Secuencia de parada rápida

1. El *postmaster* recibe `SIGINT` (de `systemctl stop` o `pg_ctl stop -m fast`).
2. Deja de aceptar conexiones y envía `SIGTERM` a los procesos de las sesiones, que **revierten** sus transacciones y terminan.
3. Espera a que terminen los procesos de las sesiones y los de fondo que lo requieren.
4. El *checkpointer* realiza el **punto de control de cierre** (*shutdown checkpoint*): escribe todas las páginas modificadas y registra en `pg_control` el estado `shut down`.
5. Los *walsenders* envían el WAL pendiente a las réplicas conectadas (el cierre limpio intenta que las réplicas reciban el punto de control de cierre, lo que facilita conmutaciones planificadas).
6. Se eliminan `postmaster.pid` y los *sockets*, y el proceso termina.

La duración de la parada rápida está dominada por el **punto de control de cierre**: si hay muchas páginas modificadas en `shared_buffers`, puede tardar minutos. Una técnica habitual antes de una parada planificada es ejecutar un **`CHECKPOINT`** manual previo, de modo que el punto de control de cierre tenga poco trabajo.

### 4.3. Recarga

1. `systemctl reload` o `pg_ctl reload` envía `SIGHUP` al *postmaster*.
2. El *postmaster* relee los archivos de configuración; si hay errores de sintaxis, **mantiene la configuración anterior** y registra el error.
3. Propaga `SIGHUP` a todos los procesos, que aplican los parámetros de contexto `sighup` (y las sesiones, los de su contexto cuando corresponde).
4. `pg_hba.conf` y `pg_ident.conf` se aplican a las **conexiones nuevas**.

Desde SQL, `SELECT pg_reload_conf()` tiene el mismo efecto. Las vistas `pg_file_settings` y `pg_hba_file_rules` permiten **validar** los archivos antes de recargar, mostrando errores línea por línea.

### 4.4. Caída de un proceso de servidor

Si un proceso hijo termina de forma anormal (por ejemplo, por un error de segmentación o por el OOM killer), el *postmaster* no puede saber si la memoria compartida quedó en un estado inconsistente. Por seguridad:

1. Envía `SIGQUIT` a **todos** los demás procesos (todas las sesiones se cortan).
2. Reinicia los procesos de fondo y ejecuta una **recuperación tras caída**.
3. Vuelve a aceptar conexiones.

Este comportamiento (controlado por `restart_after_crash`, activado por defecto) explica por qué un OOM killer que termina una sola sesión provoca la desconexión de todas, y por qué se protege el *postmaster* y se configura el *overcommit* ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 4.5). Los gestores de alta disponibilidad suelen desactivar `restart_after_crash` para decidir ellos qué hacer.

---

## 5. Conceptos técnicos importantes

### 5.1. Qué operación usar

| Necesidad | Operación |
| --- | --- |
| Cambiar `pg_hba.conf`, parámetros `sighup` | **Recarga** (`systemctl reload`, `pg_reload_conf()`) |
| Cambiar parámetros `postmaster` (`shared_buffers`, `max_connections`, `shared_preload_libraries`) | **Reinicio** planificado |
| Actualización menor de PostgreSQL | Reinicio (los nuevos binarios solo se cargan al arrancar) |
| Mantenimiento del sistema operativo | Parada rápida, con `CHECKPOINT` previo |
| La parada rápida no progresa (un proceso bloqueado) | Parada inmediata (y recuperación al arrancar) |
| Saber si el servidor acepta conexiones | `pg_isready`, `systemctl status`, `pg_ctl status` |

### 5.2. Comprobaciones antes de reiniciar

| Comprobación | Motivo |
| --- | --- |
| Validar la configuración (`pg_file_settings`, `pg_hba_file_rules`, o `postgres -C parametro` con el servidor detenido) | Un error en `postgresql.conf` impide arrancar |
| Parámetros pendientes (`pending_restart`) | Saber qué cambia realmente |
| Sesiones activas y transacciones largas | La parada rápida las revertirá |
| Réplicas y procesos de copia en curso | Coordinar la parada |
| `CHECKPOINT` previo | Acortar la parada |
| Espacio en disco | Evitar fallos al escribir el punto de control |
| Comunicación con los equipos de aplicación | Las conexiones se cortarán |

### 5.3. Reinicio automático y alta disponibilidad

| Situación | Configuración habitual |
| --- | --- |
| Servidor independiente | La unidad de `systemd` arranca el servidor con el sistema; reinicio automático tras fallos de la unidad según la política (`Restart=`), decidida conscientemente |
| **Gestor de alta disponibilidad** (Patroni, Pacemaker, repmgr con su demonio) | El gestor **controla** el arranque, la parada y la promoción de PostgreSQL: la unidad de PostgreSQL **no** debe estar habilitada (`systemctl disable`), para que `systemd` no arranque por su cuenta un nodo que el gestor debe mantener detenido o como réplica |
| Contenedores y operadores | El orquestador controla el ciclo de vida |

Arrancar un antiguo primario con `systemd` tras una conmutación, sin que el gestor de alta disponibilidad lo haya convertido en réplica, puede producir **dos primarios** (*split brain*).

### 5.4. Parada del sistema operativo

Al apagar el servidor, `systemd` detiene las unidades en orden inverso a sus dependencias y respeta `TimeoutStopSec`. Si el tiempo se agota, envía `SIGKILL`: el siguiente arranque necesitará recuperación (sin pérdida de datos confirmados, pero más lento). Las dependencias con los montajes (`RequiresMountsFor`) garantizan también que los volúmenes **no se desmonten** antes de que PostgreSQL se detenga.

### 5.5. `pg_ctl` frente a `systemctl`

| Aspecto | `pg_ctl` | `systemctl` |
| --- | --- | --- |
| Disponible | Siempre (incluido con PostgreSQL) | En sistemas con `systemd` |
| Integración con el arranque del sistema | No | Sí |
| Vigilancia del proceso y estado | Basada en `postmaster.pid` | Seguimiento del proceso principal y de su grupo (cgroup) |
| Registros | Archivo indicado con `-l` | `journald` |
| Uso recomendado | Clústeres sin unidad de `systemd` (pruebas, clústeres temporales, `promote`, `logrotate`); dentro de herramientas | **Clústeres gestionados como servicio** |

---

## 6. Ejemplos ilustrativos

### 6.1. Operaciones con `systemctl`

```bash
sudo systemctl status postgresql-17
# ● postgresql-17.service - PostgreSQL 17 database server
#      Loaded: loaded (/usr/lib/systemd/system/postgresql-17.service; enabled; preset: disabled)
#     Drop-In: /etc/systemd/system/postgresql-17.service.d
#              └─override.conf
#      Active: active (running) since Fri 2026-12-11 07:02:14 -05; 3h 12min ago
#    Main PID: 2208 (postgres)
#      CGroup: /system.slice/postgresql-17.service
#              ├─2208 /usr/pgsql-17/bin/postgres -D /pgdata/17/main/
#              ├─2209 "postgres: main: logger "
#              ├─2210 "postgres: main: checkpointer "
#              ...

sudo systemctl reload postgresql-17          # SIGHUP: recarga sin cortar sesiones
sudo systemctl restart postgresql-17         # parada rápida + arranque
sudo systemctl stop postgresql-17            # parada rápida (KillSignal=SIGINT)
```

### 6.2. Operaciones con `pg_ctl`

```bash
# Clúster de pruebas sin servicio de systemd
pg_ctl -D /pgdata/pruebas -l /pgdata/pruebas/arranque.log start
pg_ctl -D /pgdata/pruebas status
# pg_ctl: server is running (PID: 41022)
# /usr/pgsql-17/bin/postgres "-D" "/pgdata/pruebas"

pg_ctl -D /pgdata/pruebas reload
pg_ctl -D /pgdata/pruebas stop -m fast
pg_ctl -D /pgdata/pruebas stop -m immediate      # emergencia: el siguiente arranque hará recuperación
```

### 6.3. Unidad personalizada con *drop-in*

```bash
sudo systemctl edit postgresql-17
```

```ini
# /etc/systemd/system/postgresql-17.service.d/override.conf
[Unit]
RequiresMountsFor=/pgdata /pgwal

[Service]
Environment=PGDATA=/pgdata/17/main/
LimitNOFILE=65536
TimeoutStopSec=30min
```

```bash
sudo systemctl daemon-reload
sudo systemctl cat postgresql-17          # muestra la unidad del paquete y la modificación
```

La unidad del paquete no se modifica: la actualización de los paquetes no borra los cambios.

### 6.4. Segundo clúster con una unidad propia (familia Red Hat)

```ini
# /etc/systemd/system/postgresql-17-informes.service
[Unit]
Description=PostgreSQL 17 - clúster informes
After=network-online.target
RequiresMountsFor=/pgdata/17/informes

[Service]
Type=notify
User=postgres
Group=postgres
Environment=PGDATA=/pgdata/17/informes/
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0
ExecStart=/usr/pgsql-17/bin/postgres -D ${PGDATA}
ExecReload=/bin/kill -HUP $MAINPID
KillMode=mixed
KillSignal=SIGINT
TimeoutSec=0
TimeoutStopSec=1h

[Install]
WantedBy=multi-user.target
```

El puerto y `cluster_name` del clúster se definen en su `postgresql.conf` ([S14D2](S14D2_CLUSTERS.md), sección 6.6).

### 6.5. Recarga frente a reinicio: parámetros pendientes

```sql
ALTER SYSTEM SET shared_buffers = '16GB';          -- contexto postmaster
ALTER SYSTEM SET log_min_duration_statement = '500ms';  -- contexto superuser (aplicable con recarga)
SELECT pg_reload_conf();

SELECT name, setting, context, pending_restart
FROM   pg_settings
WHERE  name IN ('shared_buffers', 'log_min_duration_statement');
```

```text
            name            | setting | context    | pending_restart
----------------------------+---------+------------+-----------------
 log_min_duration_statement | 500     | superuser  | f
 shared_buffers             | 16384   | postmaster | t
```

Resultado ilustrativo: el umbral de registro ya se aplica; `shared_buffers` esperará al próximo reinicio (el valor mostrado sigue siendo el actual, en páginas de 8 kB).

### 6.6. Validar la configuración antes de recargar o reiniciar

```sql
-- Errores en postgresql.conf / postgresql.auto.conf
SELECT sourcefile, sourceline, name, setting, error
FROM   pg_file_settings
WHERE  error IS NOT NULL;

-- Errores en pg_hba.conf
SELECT line_number, type, database, user_name, address, auth_method, error
FROM   pg_hba_file_rules
WHERE  error IS NOT NULL;
```

```bash
# Con el servidor detenido: valor que tomaría un parámetro (también detecta errores de sintaxis)
sudo -u postgres /usr/pgsql-17/bin/postgres -D /pgdata/17/main -C shared_buffers
```

### 6.7. Parada planificada con punto de control previo

```bash
psql -X -c "CHECKPOINT;"                                 # escribe ahora las páginas modificadas
sudo systemctl stop postgresql-17                        # el punto de control de cierre será breve
sudo -u postgres /usr/pgsql-17/bin/pg_controldata /pgdata/17/main | grep 'cluster state'
# Database cluster state:               shut down
```

### 6.8. Arranque con recuperación

```text
# journalctl -u postgresql-17 (o el log del servidor)
LOG:  database system was interrupted; last known up at 2026-12-11 09:41:03 -05
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at 3A/7C0012F8
LOG:  redo in progress, elapsed time: 10.01 s, current LSN: 3A/88A41B20
LOG:  redo done at 3A/9E4F1B20 system usage: CPU: user: 18.20 s ... elapsed: 41.77 s
LOG:  checkpoint starting: end-of-recovery immediate wait
LOG:  database system is ready to accept connections
```

Durante esos 42 segundos, `systemctl status` muestra el servicio como `activating` (con `Type=notify`), y `pg_isready` informa que el servidor rechaza conexiones porque está arrancando. Los mensajes de progreso de la recuperación (`log_startup_progress_interval`, 15+) indican cuánto falta.

### 6.9. Comprobar la disponibilidad desde scripts

```bash
pg_isready -h /run/postgresql -p 5432
# /run/postgresql:5432 - accepting connections
echo $?    # 0 = acepta conexiones, 1 = rechaza (por ejemplo, arrancando), 2 = sin respuesta, 3 = error de parámetros
```

### 6.10. Nodo gestionado por Patroni

```bash
sudo systemctl disable --now postgresql-17     # systemd no debe arrancar PostgreSQL por su cuenta
sudo systemctl enable --now patroni            # Patroni arranca, detiene y promociona PostgreSQL
```

---

## 7. Enfoque profesional DBA

- **Controlar cada clúster con un único mecanismo**: `systemctl` para los clústeres gestionados como servicio; `pg_ctl` solo para clústeres sin unidad o en herramientas; el gestor de alta disponibilidad cuando existe (con la unidad de PostgreSQL deshabilitada).
- **Conocer los modos de parada** y usar la parada rápida como estándar, con `CHECKPOINT` previo en paradas planificadas; reservar la inmediata para emergencias.
- **Distinguir recarga y reinicio** por el contexto de cada parámetro; comprobar `pending_restart` y validar la configuración (`pg_file_settings`, `pg_hba_file_rules`) antes de aplicarla.
- **Personalizar las unidades con *drop-ins***: directorio de datos, dependencias de montajes, límites, tiempos de parada; nunca editar las unidades del paquete.
- **Proteger el *postmaster*** frente al OOM killer (`OOMScoreAdjust` con `PG_OOM_ADJUST_FILE`) y entender por qué la caída de una sesión reinicia todas.
- **Vigilar el arranque**: duración de la recuperación, mensajes de progreso, estado de la unidad.
- **Planificar las paradas del sistema operativo** con tiempos suficientes y dependencias correctas.
- **Usar `pg_isready`** y el estado de la unidad en la automatización y el monitoreo.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Arrancar con `pg_ctl` un clúster gestionado por `systemd` | `systemd` no lo controla ni lo detiene al apagar | Usar `systemctl` |
| `kill -9` al *postmaster* | Procesos huérfanos, memoria compartida sin liberar | Nunca; parada inmediata si es necesario |
| Parada *smart* con pools de conexiones | La parada no termina | Parada rápida |
| Parada inmediata habitual | Arranques con recuperación, más lentos | Solo en emergencias |
| Reiniciar para cambios que solo requieren recarga | Corte innecesario de sesiones | Consultar el contexto del parámetro |
| Recargar esperando aplicar parámetros `postmaster` | El cambio no se aplica | `pending_restart`; reinicio planificado |
| Error de sintaxis en `postgresql.conf` y reinicio | El servidor no arranca | Validar antes |
| Editar la unidad del paquete | Cambios perdidos en la actualización | *Drop-ins* |
| Sin `RequiresMountsFor` con volúmenes separados | Arranque antes del montaje (fallo o, peor, `initdb` en el punto de montaje vacío) | Dependencias de montajes |
| `TimeoutStopSec` corto | `SIGKILL` durante el punto de control de cierre; recuperación al arrancar | Tiempo suficiente; `CHECKPOINT` previo |
| `Restart=always` sin análisis | Bucles de reinicio que ocultan el problema | Política decidida conscientemente |
| Unidad de PostgreSQL habilitada en nodos con Patroni | Arranques no coordinados, riesgo de dos primarios | Deshabilitarla |
| OOM killer sin protección del *postmaster* | Caída del clúster completo | `OOMScoreAdjust` y *overcommit* |
| `postmaster.pid` borrado a mano con el servidor en marcha | Posible arranque de un segundo servidor sobre los mismos datos (corrupción) | No borrarlo nunca con el servidor activo |

---

## 9. Resumen conceptual

- El *postmaster* se controla con **señales**: `SIGHUP` (recarga), `SIGTERM` (parada **smart**), `SIGINT` (parada **fast**, la habitual) y `SIGQUIT` (parada **immediate**, que obliga a recuperación al arrancar); nunca `SIGKILL`.
- **`pg_ctl`** (`start`, `stop -m`, `restart`, `reload`, `status`, `promote`, `logrotate`) envía esas señales y espera por defecto a que la operación termine; la parada por defecto es **fast**.
- Los parámetros tienen un **contexto**: los de contexto `postmaster` requieren **reinicio** (`pending_restart`); los `sighup` se aplican con una **recarga** sin cortar sesiones; `pg_file_settings` y `pg_hba_file_rules` validan los archivos antes.
- El **arranque** lee la configuración, comprueba y crea `postmaster.pid`, reserva memoria, abre los *sockets*, ejecuta la **recuperación** si el cierre no fue limpio y avisa de que está listo; la **parada rápida** termina las sesiones y realiza el **punto de control de cierre** (que un `CHECKPOINT` previo acelera).
- La caída de cualquier proceso de servidor provoca el **reinicio de todos** y una recuperación; por eso se protege el *postmaster* del OOM killer.
- Con **`systemd`**, las unidades de PGDG usan `Type=notify`, `KillSignal=SIGINT`, `KillMode=mixed` y `OOMScoreAdjust`; Debian usa la plantilla `postgresql@VERSION-NOMBRE` con `pg_ctlcluster`. Las personalizaciones se hacen con ***drop-ins*** (directorio de datos, `RequiresMountsFor`, límites, tiempos).
- Cada clúster se controla con **un único mecanismo**: `systemctl` para los servicios, `pg_ctl` para clústeres sin unidad, y el **gestor de alta disponibilidad** (con la unidad deshabilitada) cuando existe.

---

## Referencias y documentación oficial

- [PostgreSQL — pg_ctl](https://www.postgresql.org/docs/current/app-pg-ctl.html)
- [PostgreSQL — Starting the Database Server (incluido el uso con `systemd`)](https://www.postgresql.org/docs/current/server-start.html)
- [PostgreSQL — Shutting Down the Server (modos de parada y señales)](https://www.postgresql.org/docs/current/server-shutdown.html)
- [PostgreSQL — Setting Parameters (contextos, recarga, `ALTER SYSTEM`)](https://www.postgresql.org/docs/current/config-setting.html)
- [PostgreSQL — `pg_settings`](https://www.postgresql.org/docs/current/view-pg-settings.html), [`pg_file_settings`](https://www.postgresql.org/docs/current/view-pg-file-settings.html) y [`pg_hba_file_rules`](https://www.postgresql.org/docs/current/view-pg-hba-file-rules.html)
- [PostgreSQL — Linux Memory Overcommit (OOM killer, `PG_OOM_ADJUST_FILE`)](https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT)
- [PostgreSQL — Error Handling: `restart_after_crash`](https://www.postgresql.org/docs/current/runtime-config-error-handling.html)
- [PostgreSQL — pg_isready](https://www.postgresql.org/docs/current/app-pg-isready.html)
- [PostgreSQL — Database File Layout (`postmaster.pid`, `postmaster.opts`)](https://www.postgresql.org/docs/current/storage-file-layout.html)
- [systemd — systemd.service (`Type=notify`, `ExecReload`, tiempos)](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd — systemd.kill (`KillMode`, `KillSignal`)](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html)
- [systemd — systemd.unit (`RequiresMountsFor`, *drop-ins*)](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [Debian — pg_ctlcluster(1)](https://manpages.debian.org/unstable/postgresql-common/pg_ctlcluster.1.en.html)
- [Patroni — Documentación](https://patroni.readthedocs.io/)

# Procesos y servicios en Linux

> **Mes 3 — Sistemas operativos, redes y SQL profesional.**
> **Alcance de este documento:** se estudia cómo Linux crea, identifica, planifica y termina **procesos**, y cómo los **servicios** se gestionan con **`systemd`**, aplicado a los servidores de bases de datos. Se analizan el ciclo de vida de los procesos (`fork`, `exec`, estados, procesos zombis y huérfanos), las **señales** y su relación con los modos de parada de PostgreSQL y Oracle, la identificación de los procesos de cada motor, las herramientas de observación, la ejecución de tareas largas de forma segura, las **unidades de `systemd`** (tipos, dependencias, límites, reinicio, parada ordenada, registro con `journald`) y la programación de tareas (`cron`, temporizadores de `systemd`). Los fundamentos del kernel, los parámetros y los límites de recursos se vieron en [S9D1](S9D1_LINUX_KERNEL.md); los usuarios y permisos con los que se ejecutan los procesos se estudian en [S9D3](S9D3_USUARIOS_PERMISOS.md); el uso de CPU y memoria por proceso, en [S9D5](S9D5_MEMORIA_CPU.md). La arquitectura de procesos de cada motor se estudió en [S3D1](S3D1_PostgreSQL_Arquitectura.md), [S3D2](S3D2_ORACLE_ARQUITECTURA.md) y [S3D4](S3D4_PROCESOS_MEMORIA.md). Versiones de referencia: distribuciones con `systemd` (Oracle Linux 8/9, RHEL 8/9, SLES 15, Ubuntu LTS), PostgreSQL 17/18, Oracle Database 19c y 23ai/26ai.

---

## 1. Introducción

Un **proceso** es un programa en ejecución: el código, sus datos, su memoria, sus archivos abiertos y su estado, gestionados por el kernel como una unidad. Un **servicio** (o *demonio*, *daemon*) es un proceso (o un grupo de procesos) que se ejecuta en segundo plano, sin interacción directa con un usuario, normalmente arrancado con el sistema y dedicado a atender peticiones: un servidor web, un servidor SSH o un servidor de bases de datos.

Un motor de base de datos es, desde el punto de vista de Linux, un **servicio compuesto por muchos procesos**:

- **PostgreSQL:** un proceso principal (*postmaster*) que crea un **proceso por conexión** y varios procesos auxiliares (checkpointer, background writer, WAL writer, autovacuum, archivador, procesos de replicación).
- **Oracle Database:** los **procesos de segundo plano** de la instancia (PMON, SMON, DBWn, LGWR, CKPT, ARCn...), un **proceso servidor** por conexión en modo dedicado, y el **listener** como proceso independiente.

Para un DBA, dominar los procesos y los servicios de Linux es imprescindible porque:

- **Arrancar y parar** la base de datos de forma correcta (y garantizar que se detiene limpiamente cuando el servidor se reinicia) depende de `systemd` y de las señales.
- **Identificar** qué proceso del sistema corresponde a qué sesión de la base, qué consume CPU o memoria, y qué está bloqueado esperando E/S, es el punto de partida de muchos diagnósticos.
- **Terminar** un proceso de forma incorrecta (por ejemplo, `kill -9` sobre el proceso principal de PostgreSQL o sobre un proceso de segundo plano de Oracle) puede provocar caídas, recuperaciones o corrupción de recursos compartidos.
- Las **tareas largas** de mantenimiento (restauraciones, cargas, reconstrucciones) deben sobrevivir a la desconexión de la sesión SSH del administrador.

---

## 2. Fundamentos y conceptos

### 2.1. Identificación de un proceso

| Atributo | Significado |
| --- | --- |
| **PID** (*Process ID*) | Identificador único del proceso mientras existe |
| **PPID** (*Parent PID*) | PID del proceso que lo creó (su padre) |
| **UID / GID** | Usuario y grupo con los que se ejecuta (determinan sus permisos; [S9D3](S9D3_USUARIOS_PERMISOS.md)) |
| **Comando** y **argumentos** | Programa que ejecuta y cómo se invocó |
| **Estado** | Ejecutándose, durmiendo, esperando E/S, detenido, zombi (sección 2.4) |
| **Prioridad** y **valor *nice*** | Peso en el reparto de la CPU |
| **Directorio de trabajo**, **entorno**, **archivos abiertos** | Visibles en `/proc/<PID>/` |
| **Grupo de control** (cgroup) | Servicio de `systemd` al que pertenece |

Toda la información de un proceso está en **`/proc/<PID>/`**: `cmdline`, `environ`, `status`, `limits`, `io`, `fd/` (descriptores abiertos), `cwd`, `exe`, `cgroup`, `oom_score_adj`.

### 2.2. Creación de procesos: `fork` y `exec`

En Linux, los procesos se crean en dos pasos:

1. **`fork()`** (o `clone()`): el proceso actual crea una **copia** de sí mismo. El hijo recibe un PID nuevo y una copia del espacio de memoria del padre. La copia es **perezosa** (*copy-on-write*): las páginas se comparten hasta que uno de los dos las modifica, por lo que `fork` es rápido incluso para procesos grandes.
2. **`execve()`** (opcional): el hijo **reemplaza** su programa por otro (por ejemplo, el intérprete de comandos que ejecuta `/usr/bin/ls`).

Los motores de bases de datos aprovechan `fork` de formas distintas:

- **PostgreSQL:** el postmaster hace `fork` **sin `exec`** por cada nueva conexión. El hijo hereda el mapeo de la **memoria compartida** y el estado ya inicializado del postmaster, y se convierte en el *backend* de esa conexión. El costo de crear un proceso por conexión (y de inicializar su memoria local y sus cachés) es la razón por la que en PostgreSQL se recomiendan los **pools de conexiones** cuando hay muchas conexiones de corta duración.
- **Oracle:** en modo de servidor dedicado, el **listener** (o el propio cliente en conexiones locales) crea el proceso servidor (`oracle<SID>`), que se conecta a la SGA. En modo de servidor compartido, un conjunto fijo de procesos atiende a muchas sesiones. Desde 12c, existe el modo de ejecución con **hilos** (`THREADED_EXECUTION = TRUE`), en el que varios procesos de segundo plano y servidores se ejecutan como hilos de pocos procesos del sistema operativo.

### 2.3. El árbol de procesos

Todos los procesos forman un **árbol** cuya raíz es **`systemd`** (PID 1), el primer proceso de usuario que arranca el kernel. Cada proceso tiene un padre; cuando un padre termina antes que sus hijos, estos se convierten en **huérfanos** y son **adoptados** por PID 1 (o por un "subreaper" designado).

```text
systemd(1)
 ├─ sshd(1102) ── sshd(5512) ── bash(5513) ── psql(5590)
 ├─ postgres(2210)                          ← postmaster
 │   ├─ postgres: checkpointer
 │   ├─ postgres: background writer
 │   ├─ postgres: walwriter
 │   ├─ postgres: autovacuum launcher
 │   ├─ postgres: logical replication launcher
 │   └─ postgres: app_ventas erp 10.0.4.21(51234) idle    ← un backend por conexión
 └─ ...
```

`pstree -p` y `ps -ef --forest` muestran el árbol.

### 2.4. Estados de un proceso

| Estado (`ps`) | Nombre | Significado | Relevancia para el DBA |
| --- | --- | --- | --- |
| `R` | *Running / runnable* | Ejecutándose o en la cola de ejecución esperando CPU | Muchos procesos `R` con pocos núcleos: saturación de CPU |
| `S` | *Interruptible sleep* | Durmiendo, esperando un evento (datos de un socket, un bloqueo, un temporizador); puede despertarse con una señal | Estado normal de las conexiones inactivas |
| `D` | *Uninterruptible sleep* | Esperando E/S del kernel; **no** responde a señales (ni siquiera `SIGKILL`) hasta que la operación termina | Muchos procesos en `D`: almacenamiento lento o bloqueado (por ejemplo, un NFS que no responde) |
| `T` | *Stopped* | Detenido por una señal (`SIGSTOP`, `Ctrl+Z`) o por un depurador | Un proceso de la base detenido por error deja de responder |
| `Z` | *Zombie* | Terminado, pero su padre aún no ha recogido su código de salida | Los procesos de la base no deberían quedar zombis; si se acumulan, hay un problema en el padre |
| `I` | *Idle* (hilos del kernel) | Hilo del kernel inactivo | — |

Un proceso **zombi** ya no consume memoria ni CPU, solo una entrada en la tabla de procesos. Desaparece cuando el padre ejecuta `wait()` (o cuando el padre muere y el zombi es adoptado y recogido por PID 1). El postmaster de PostgreSQL recoge activamente a sus hijos y **detecta** así cuándo uno ha terminado de forma anómala.

El estado **`D`** es importante: un proceso en `D` no se puede matar. Si la base de datos tiene procesos en `D` durante mucho tiempo, el problema está en el almacenamiento o en el kernel, no en la base; el kernel lo registra como *hung task* (`task ... blocked for more than 120 seconds`) en su log.

### 2.5. Señales

Una **señal** es una notificación asíncrona que el kernel entrega a un proceso. El proceso puede **manejarla** (ejecutar una función), **ignorarla** o aplicar la acción **por defecto** (normalmente, terminar). Dos señales no pueden manejarse ni ignorarse: **`SIGKILL`** y **`SIGSTOP`**.

| Señal | Número | Acción por defecto | Uso habitual |
| --- | --- | --- | --- |
| `SIGHUP` | 1 | Terminar | Por convención en los demonios: **recargar la configuración** |
| `SIGINT` | 2 | Terminar | `Ctrl+C`; en PostgreSQL, parada **rápida** |
| `SIGQUIT` | 3 | Terminar con volcado | En PostgreSQL, parada **inmediata** |
| `SIGKILL` | 9 | **Terminar inmediatamente** (no se puede capturar) | Último recurso |
| `SIGUSR1`, `SIGUSR2` | 10, 12 | Terminar | Uso definido por cada programa (comunicación interna) |
| `SIGTERM` | 15 | Terminar | Petición de terminación ordenada (lo que envía `kill` por defecto); en PostgreSQL, parada **inteligente** |
| `SIGCHLD` | 17 | Ignorar | Un hijo terminó (el padre debe recogerlo) |
| `SIGSTOP` / `SIGCONT` | 19 / 18 | Detener / continuar | Pausar y reanudar |

Se envían con `kill -SEÑAL PID`, `pkill` (por nombre) o `systemctl kill`.

### 2.6. Señales y modos de parada de PostgreSQL

El postmaster de PostgreSQL interpreta las señales de forma específica:

| Señal al postmaster | Modo de parada (`pg_ctl stop -m`) | Comportamiento |
| --- | --- | --- |
| `SIGTERM` | **`smart`** | No admite conexiones nuevas; **espera** a que todas las sesiones existentes terminen por sí solas; después, checkpoint y parada |
| `SIGINT` | **`fast`** (por defecto en `pg_ctl` desde la versión 10) | No admite conexiones nuevas; **revierte** las transacciones en curso y termina las sesiones; checkpoint y parada limpia |
| `SIGQUIT` | **`immediate`** | Termina todos los procesos **sin checkpoint**; el siguiente arranque ejecuta una **recuperación** desde el WAL (como tras una caída) |
| `SIGHUP` | — (recarga, `pg_ctl reload`) | Vuelve a leer `postgresql.conf`, `pg_hba.conf` y `pg_ident.conf` sin reiniciar |

Y a nivel de **sesión**, desde SQL:

| Función | Señal al backend | Efecto |
| --- | --- | --- |
| `pg_cancel_backend(pid)` | `SIGINT` | Cancela la **consulta** en curso; la sesión sigue conectada |
| `pg_terminate_backend(pid)` | `SIGTERM` | Termina la **sesión** (revierte su transacción) |

**Nunca** debe enviarse `SIGKILL` (`kill -9`) a un proceso de PostgreSQL salvo como último recurso: si un backend muere sin poder limpiar su estado en la memoria compartida, el postmaster **termina todas las conexiones** y ejecuta una recuperación (porque no puede garantizar que la memoria compartida siga siendo coherente). Hacer `kill -9` al **postmaster** deja los procesos hijos y la memoria compartida en un estado del que el siguiente arranque tendrá que recuperarse.

### 2.7. Señales y procesos de Oracle

En Oracle, las paradas se gestionan desde SQL\*Plus (`SHUTDOWN NORMAL | TRANSACTIONAL | IMMEDIATE | ABORT`, [S3D3](S3D3_INSTANCIA_BASEDATOS.md)), no con señales. Para las sesiones:

- **`ALTER SYSTEM KILL SESSION 'sid,serial#' [IMMEDIATE]`**: termina una sesión desde la base de datos; Oracle revierte su transacción y libera sus recursos de forma ordenada (PMON limpia lo que quede).
- **`ALTER SYSTEM DISCONNECT SESSION 'sid,serial#' IMMEDIATE`**: desconecta la sesión terminando su proceso servidor.
- **`kill -9`** sobre el **proceso servidor** de una sesión (identificado con `V$PROCESS.SPID`) es una práctica habitual cuando una sesión no responde a `KILL SESSION`; PMON detecta la muerte del proceso y limpia la sesión.
- **`kill -9`** sobre un **proceso de segundo plano crítico** (PMON, SMON, LGWR, DBWn, CKPT...) **tira la instancia** (equivalente a un `SHUTDOWN ABORT`), con la consiguiente recuperación de instancia en el siguiente arranque.

---

## 3. Arquitectura y componentes

### 3.1. Identificar los procesos de PostgreSQL

PostgreSQL modifica el **título** de sus procesos para que `ps` muestre su función:

```text
postgres: checkpointer
postgres: background writer
postgres: walwriter
postgres: autovacuum launcher
postgres: autovacuum worker erp
postgres: archiver last was 0000000100000A2B00000041
postgres: walsender replicador 10.0.4.30(40122) streaming A2B/41000060
postgres: app_ventas erp 10.0.4.21(51234) idle
postgres: app_ventas erp 10.0.4.22(50110) SELECT
postgres: app_ventas erp 10.0.4.22(50118) idle in transaction
postgres: reportes erp 10.0.4.50(33010) UPDATE waiting
```

El título de un backend incluye **usuario, base, dirección y puerto del cliente, y estado** (la sentencia en curso, `idle`, `idle in transaction`, `waiting`). Esto permite correlacionar directamente lo que muestra `top` con lo que muestra `pg_stat_activity` (por el PID, que es el mismo).

### 3.2. Identificar los procesos de Oracle

| Proceso del SO | Función |
| --- | --- |
| `ora_pmon_ORCL`, `ora_smon_ORCL`, `ora_dbw0_ORCL`, `ora_lgwr_ORCL`, `ora_ckpt_ORCL`, `ora_arc0_ORCL`... | Procesos de segundo plano de la instancia `ORCL` (`ora_<proceso>_<SID>`) |
| `oracleORCL (LOCAL=NO)` | Proceso servidor dedicado de una sesión remota (llegada por el listener) |
| `oracleORCL (DESCRIPTION=(LOCAL=YES)(ADDRESS=(PROTOCOL=beq)))` | Proceso servidor de una sesión local (conexión *bequeath*) |
| `tnslsnr LISTENER -inherit` | Listener ([S1D3](S1D3_ARQUITECTURA_CLIENTE_SERVIDOR.md), sección 4.2) |
| `ohasd.bin`, `ocssd.bin`, `oraagent.bin`... | Procesos de Grid Infrastructure / Oracle Restart, si están instalados |

La correspondencia entre una sesión y su proceso del sistema operativo se obtiene con un join entre `V$SESSION` y `V$PROCESS`:

```sql
SELECT s.sid, s.serial#, s.username, s.program, p.spid AS pid_so
FROM   v$session s JOIN v$process p ON p.addr = s.paddr
WHERE  s.username IS NOT NULL;
```

### 3.3. Herramientas de observación de procesos

| Herramienta | Uso |
| --- | --- |
| **`ps`** | Instantánea de los procesos: `ps -ef`, `ps aux`, `ps -eo pid,ppid,user,stat,pcpu,pmem,rss,cmd --sort=-pcpu`, `ps -ef --forest` |
| **`top`** / **`htop`** | Vista interactiva en tiempo real: CPU, memoria, estados, carga |
| **`pidstat`** (paquete `sysstat`) | Uso de CPU, memoria, E/S y cambios de contexto por proceso a intervalos |
| `pstree -p` | Árbol de procesos |
| `pgrep` / `pkill` | Buscar y enviar señales por nombre o usuario (`pgrep -u postgres -a`) |
| **`lsof`** | Archivos y sockets abiertos por un proceso (`lsof -p PID`), o qué proceso tiene abierto un archivo (`lsof /ruta`) |
| `ss -tnp` | Conexiones de red y el proceso al que pertenecen |
| `/proc/<PID>/` | Toda la información del proceso |
| `strace`, `perf`, `gdb`, `pstack` | Llamadas al sistema, perfil de CPU, pila de ejecución (diagnóstico avanzado) |

La **carga del sistema** (*load average*, en `uptime`, `top` o `/proc/loadavg`) es la media de procesos en estado `R` **y `D`** durante 1, 5 y 15 minutos. En Linux incluye los procesos esperando E/S, por lo que una carga alta puede deberse a saturación de CPU **o** a un almacenamiento lento: hay que mirar `%wa` y los procesos en `D` para distinguirlo.

### 3.4. Prioridades: `nice` y `ionice`

- El **valor *nice*** (de −20, máxima prioridad, a 19, mínima; 0 por defecto) ajusta el peso de un proceso en el reparto de la CPU. Se fija al arrancar (`nice -n 10 comando`) o en caliente (`renice`). Solo `root` puede bajar el valor (dar más prioridad).
- **`ionice`** ajusta la prioridad de E/S (clases *realtime*, *best-effort*, *idle*), con efecto según el planificador de E/S del dispositivo.

Uso práctico: ejecutar tareas pesadas que no son de la base (compresión de copias de seguridad, transferencias) con `nice -n 19 ionice -c3` para reducir su impacto. **No** se recomienda cambiar la prioridad de procesos individuales de la base de datos (por ejemplo, bajar la de un backend con una consulta pesada): ese proceso puede tener bloqueos o *latches* que otros procesos esperan, y bajar su prioridad empeora la contención (**inversión de prioridades**). Para controlar el consumo de recursos de la base se usan sus propios mecanismos (Resource Manager en Oracle; límites por rol en PostgreSQL) o cgroups a nivel del servicio completo.

### 3.5. `systemd` y las unidades

**`systemd`** es el **sistema de inicio y gestor de servicios** de las distribuciones actuales. Gestiona los recursos del sistema mediante **unidades** (*units*), descritas en archivos de configuración:

| Tipo de unidad | Extensión | Función |
| --- | --- | --- |
| **Servicio** | `.service` | Un proceso o grupo de procesos (la base de datos, el listener) |
| Objetivo (*target*) | `.target` | Agrupación de unidades que representa un estado del sistema (`multi-user.target`, `network-online.target`) |
| Temporizador | `.timer` | Activación programada de un servicio (alternativa a `cron`) |
| Montaje | `.mount` | Sistemas de archivos |
| Socket | `.socket` | Activación por conexión |

Ubicaciones de los archivos de unidad:

| Ruta | Uso |
| --- | --- |
| `/usr/lib/systemd/system/` (o `/lib/systemd/system/`) | Unidades instaladas por los **paquetes** (no editar: se sobrescriben al actualizar) |
| **`/etc/systemd/system/`** | Unidades propias del administrador y **modificaciones** (prevalecen sobre las de los paquetes) |
| `/etc/systemd/system/<unidad>.d/*.conf` | **Fragmentos de modificación** (*drop-ins*): cambian solo algunas directivas de una unidad de paquete |

### 3.6. Estructura de una unidad de servicio

```ini
[Unit]
Description=PostgreSQL 17 database server
After=network-online.target           # orden: arrancar después de que la red esté lista
Wants=network-online.target           # dependencia débil

[Service]
Type=notify                            # el servicio avisa a systemd cuando está listo
User=postgres
Group=postgres
Environment=PGDATA=/var/lib/pgsql/17/data/
ExecStartPre=/usr/pgsql-17/bin/postgresql-17-check-db-dir ${PGDATA}
ExecStart=/usr/pgsql-17/bin/postgres -D ${PGDATA}
ExecReload=/bin/kill -HUP $MAINPID
KillMode=mixed                         # SIGTERM/KillSignal al proceso principal; SIGKILL al resto solo si hace falta
KillSignal=SIGINT                      # parada "fast" de PostgreSQL
TimeoutSec=0                           # sin límite de tiempo para arrancar/parar (la recuperación puede ser larga)
OOMScoreAdjust=-1000
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target             # se arranca al iniciar el sistema si está habilitado
```

| Directiva | Significado |
| --- | --- |
| `After=` / `Before=` | **Orden** de arranque (y de parada, en sentido inverso) respecto a otras unidades |
| `Wants=` / `Requires=` | **Dependencia**: arrancar también otras unidades (débil o fuerte) |
| **`Type=`** | Cómo sabe `systemd` que el servicio está listo: `simple` (en cuanto arranca el proceso), `forking` (el proceso se desdobla y el padre termina; habitual en scripts antiguos), **`notify`** (el servicio lo comunica explícitamente; usado por PostgreSQL compilado con soporte de `systemd`), `oneshot` (tarea que termina) |
| `User=` / `Group=` | Usuario y grupo de ejecución |
| `ExecStart=`, `ExecStop=`, `ExecReload=` | Comandos para arrancar, detener y recargar |
| **`KillMode=`**, **`KillSignal=`** | A qué procesos y con qué señal se pide la parada |
| **`TimeoutStartSec=`**, **`TimeoutStopSec=`** | Tiempo máximo para arrancar o parar; al superarse, `systemd` mata el servicio con `SIGKILL` |
| **`Restart=`** | Política de reinicio automático (`no`, `on-failure`, `always`...) |
| `Limit*=` | Límites de recursos ([S9D1](S9D1_LINUX_KERNEL.md), sección 2.8) |
| `OOMScoreAdjust=` | Ajuste de la puntuación del OOM killer |
| `MemoryMax=`, `CPUQuota=` | Límites de cgroup |
| `WantedBy=` | Objetivo en el que se habilita el servicio (`multi-user.target`) |

### 3.7. Operaciones con `systemctl`

| Comando | Efecto |
| --- | --- |
| `systemctl start servicio` / `stop` / `restart` | Arrancar, detener, reiniciar |
| `systemctl reload servicio` | Recargar la configuración (ejecuta `ExecReload`) |
| `systemctl status servicio` | Estado, PID principal, árbol de procesos del cgroup, últimas líneas del registro |
| `systemctl enable servicio` / `disable` | Arrancar (o no) automáticamente con el sistema |
| `systemctl is-active` / `is-enabled` / `is-failed` | Comprobaciones para scripts |
| **`systemctl edit servicio`** | Crear un fragmento de modificación (*drop-in*) en `/etc/systemd/system/servicio.d/override.conf` |
| `systemctl cat servicio` | Ver la unidad efectiva, con todos sus fragmentos |
| `systemctl daemon-reload` | Volver a leer los archivos de unidad tras modificarlos |
| `systemctl list-units --type=service --state=failed` | Servicios fallidos |

### 3.8. `journald`: el registro de `systemd`

`systemd-journald` recoge la salida estándar y de error de los servicios, los mensajes del kernel y los de `syslog`, en un registro binario indexado que se consulta con **`journalctl`**:

```bash
journalctl -u postgresql-17 --since "today"          # registro de un servicio
journalctl -u postgresql-17 -f                        # seguir en tiempo real
journalctl -k -p err --since "-1h"                    # mensajes del kernel con prioridad error o superior
journalctl -b -1                                      # registro del arranque anterior (tras un reinicio inesperado)
```

Para PostgreSQL, el log principal suele escribirse en archivos propios (`logging_collector = on`), pero los mensajes de arranque temprano y los errores de la unidad aparecen en el journal. Oracle escribe su información en el *alert log* y los archivos de traza (en `$ORACLE_BASE/diag`), no en el journal; los errores del arranque mediante `systemd` (por ejemplo, de un script de arranque) sí aparecen en él. La persistencia del journal entre reinicios depende de la configuración (`Storage=persistent` en `/etc/systemd/journald.conf`, o la existencia de `/var/log/journal`).

---

## 4. Funcionamiento interno

### 4.1. Arranque de PostgreSQL como servicio

Con el paquete de la comunidad (PGDG) en la familia Red Hat:

1. `systemctl start postgresql-17` lee la unidad `postgresql-17.service`.
2. `systemd` crea un **cgroup** para el servicio, aplica `User=`, los límites y el entorno, y ejecuta `ExecStartPre` (comprobaciones del directorio de datos).
3. Ejecuta `ExecStart`: el binario `postgres` arranca como **postmaster**, reserva la memoria compartida, lee la configuración, ejecuta la recuperación si es necesaria y arranca los procesos auxiliares.
4. Con `Type=notify`, el postmaster envía `READY=1` a `systemd` cuando **acepta conexiones**; solo entonces `systemctl start` termina y las unidades que dependen de él pueden arrancar.
5. Todos los procesos hijos (backends, auxiliares) quedan dentro del **cgroup** del servicio: `systemctl status` los muestra, y los límites del cgroup se aplican al conjunto.

En las distribuciones **Debian/Ubuntu**, el paquete usa un modelo propio de **clústeres** (`pg_ctlcluster`, `pg_lsclusters`) con una unidad plantilla **`postgresql@17-main.service`** por clúster (`versión-nombre`) y la configuración en `/etc/postgresql/17/main/`.

`pg_ctl` sigue siendo la herramienta de PostgreSQL para arrancar y detener, pero si la instancia está gestionada por `systemd`, debe usarse **`systemctl`**: arrancar con `pg_ctl` una instancia que `systemd` cree detenida deja a `systemd` sin conocimiento de ella (no la parará al apagar el servidor, no aplicará sus límites).

### 4.2. Parada ordenada al apagar el servidor

Cuando el servidor se apaga o reinicia (`systemctl reboot`, `shutdown`):

1. `systemd` detiene las unidades en orden **inverso** a sus dependencias (`After=` en el arranque implica que se detiene **antes**).
2. Para cada servicio, ejecuta `ExecStop` (si existe) o envía `KillSignal` al proceso principal (según `KillMode`).
3. Espera hasta `TimeoutStopSec`; si el servicio no ha terminado, envía **`SIGKILL`** a todos sus procesos.

Consecuencias para las bases de datos:

- Si el servicio de la base **no** está gestionado por `systemd` (arrancada a mano), en el apagado sus procesos reciben `SIGTERM` y después `SIGKILL` sin ninguna parada ordenada: el siguiente arranque necesitará **recuperación** (PostgreSQL desde el WAL; Oracle, recuperación de instancia).
- Un `TimeoutStopSec` demasiado corto puede **matar** la base a mitad de un checkpoint de parada. La unidad de PostgreSQL usa `TimeoutSec=0` (sin límite) por este motivo.
- La base debe detenerse **antes** que los recursos de los que depende (almacenamiento en red, ASM, red): el orden se expresa con `After=` (por ejemplo, `After=network-online.target remote-fs.target`).

### 4.3. Arranque y parada de Oracle

Oracle **no** instala por defecto una unidad de `systemd` para la base de datos. Hay tres enfoques habituales:

| Enfoque | Funcionamiento |
| --- | --- |
| **`dbstart` / `dbshut` + `/etc/oratab`** | Scripts de Oracle (`$ORACLE_HOME/bin/dbstart` y `dbshut`) que arrancan o detienen las instancias marcadas con `Y` en `/etc/oratab` (y el listener). Se envuelven en una unidad de `systemd` propia, de tipo `forking` u `oneshot` con `RemainAfterExit=yes` |
| **Unidad de `systemd` propia** | Scripts que ejecutan `sqlplus / as sysdba` con `STARTUP` y `SHUTDOWN IMMEDIATE`, y `lsnrctl start/stop` |
| **Oracle Restart** (*Grid Infrastructure* para un servidor independiente) | El demonio **`ohasd`**, arrancado por `systemd` (`oracle-ohasd.service`), gestiona automáticamente la base de datos, el listener y ASM: los arranca en el orden correcto, los **reinicia** si fallan y los detiene al apagar. Se administran con **`srvctl`** y **`crsctl`** |

En entornos con **ASM** o con **Oracle RAC**, la base se gestiona siempre con Grid Infrastructure (`srvctl start database -db ORCL`), y no debe arrancarse ni detenerse "por fuera" con SQL\*Plus salvo en procedimientos específicos.

### 4.4. Políticas de reinicio automático

`Restart=on-failure` hace que `systemd` vuelva a arrancar un servicio si termina con error. Para una base de datos, la conveniencia del reinicio automático es **discutible**:

- **A favor:** recupera el servicio tras una caída sin intervención (por ejemplo, tras el OOM killer).
- **En contra:** puede **ocultar** caídas recurrentes, provocar bucles de reinicio, o arrancar la base en una situación que requiere análisis previo (almacenamiento con errores, corrupción). En entornos de **alta disponibilidad** con conmutación por error (Patroni en PostgreSQL, Data Guard *Fast-Start Failover* u Oracle Clusterware), el reinicio lo decide el gestor del clúster, y un reinicio automático independiente de `systemd` puede **interferir** con él (por ejemplo, provocando que un antiguo primario vuelva a aceptar escrituras).

La unidad de PostgreSQL de la comunidad **no** establece reinicio automático por defecto. En entornos gestionados por un orquestador de alta disponibilidad, la unidad del motor suele estar **deshabilitada** y es el orquestador quien lo arranca.

### 4.5. Tareas largas y la sesión del terminal

Cuando un administrador se conecta por SSH y ejecuta un comando, ese comando es hijo de la sesión del terminal. Si la conexión SSH se corta, el terminal envía **`SIGHUP`** a los procesos de la sesión, que por defecto **terminan**. Para una restauración de varias horas, una reconstrucción de índices o una carga masiva, esto puede ser desastroso (en el caso de una restauración a medias, obliga a empezar de nuevo).

Soluciones:

| Herramienta | Funcionamiento |
| --- | --- |
| **`tmux`** o **`screen`** | Multiplexores de terminal: la sesión sigue viva en el servidor aunque se corte la conexión, y se puede **reconectar** (`tmux attach`). La herramienta recomendada para trabajo interactivo largo |
| `nohup comando &` | Ignora `SIGHUP` y redirige la salida a `nohup.out` |
| `setsid` | Ejecuta el comando en una nueva sesión, desligada del terminal |
| `systemd-run --unit=restauracion comando` | Ejecuta el comando como una unidad transitoria de `systemd`, con su registro en el journal y gestionable con `systemctl` |
| Trabajos de la propia base (Oracle Scheduler, `pg_cron`) | La tarea se ejecuta dentro del servidor de base de datos, independiente de cualquier terminal |

### 4.6. Programación de tareas

| Mecanismo | Configuración | Características |
| --- | --- | --- |
| **`cron`** | `crontab -e` (por usuario), `/etc/crontab`, `/etc/cron.d/` | Formato de cinco campos (minuto, hora, día, mes, día de la semana); la salida se envía por correo o se pierde si no se redirige; entorno mínimo (no carga el perfil del usuario: hay que definir `PATH`, `ORACLE_HOME`, etc.) |
| **Temporizadores de `systemd`** (`.timer` + `.service`) | Unidades en `/etc/systemd/system/` | Registro en el journal, dependencias, `Persistent=true` (ejecuta las tareas perdidas si el servidor estaba apagado), límites y cgroups del servicio, control de solapamientos (no arranca una nueva ejecución si la anterior sigue activa) |
| `at` | `at 02:00` | Ejecución única diferida |
| Planificadores de la base | Oracle Scheduler (`DBMS_SCHEDULER`), `pg_cron` | La tarea es interna a la base; se replica y respalda con ella |

Un problema clásico de los scripts de `cron` para Oracle: el entorno de `cron` no incluye las variables `ORACLE_HOME`, `ORACLE_SID` ni el `PATH` con los binarios de Oracle, por lo que un script que funciona en una sesión interactiva falla en `cron`. Los scripts deben **definir su entorno explícitamente** (o usar `oraenv`).

---

## 5. Conceptos técnicos importantes

### 5.1. Procesos por conexión y su costo

Tanto PostgreSQL como Oracle (en modo dedicado) usan **un proceso por conexión**:

- Cada proceso tiene memoria privada (memoria de trabajo, cachés de catálogo y de planes, pila) además de la memoria compartida que mapea.
- Crear el proceso (`fork`), inicializarlo y autenticar la conexión tiene un costo apreciable para conexiones de corta duración.
- Cientos o miles de procesos compiten por la CPU y aumentan los **cambios de contexto** del planificador, incluso si la mayoría están inactivos.
- Cada proceso consume un PID, descriptores de archivo y entradas de tablas de páginas ([S9D1](S9D1_LINUX_KERNEL.md), sección 4.5).

Por eso se usan **pools de conexiones**: en la aplicación, o como servicio intermedio (**PgBouncer**, **Pgpool-II** para PostgreSQL; **DRCP**, *Database Resident Connection Pooling*, y **servidor compartido** para Oracle). El límite de conexiones de la base (`max_connections` en PostgreSQL; `PROCESSES` y `SESSIONS` en Oracle) debe ser coherente con los límites del sistema operativo (`nproc`, `nofile`) y con la memoria disponible.

### 5.2. Procesos huérfanos tras caídas

Cuando una instancia se cae de forma anómala, pueden quedar recursos o procesos huérfanos:

- **PostgreSQL:** si el postmaster muere (por ejemplo, por `kill -9`), los backends existentes detectan la muerte del padre y terminan; un nuevo postmaster **se niega a arrancar** mientras queden procesos de la instancia anterior vinculados al segmento de memoria compartida (protección contra dos instancias sobre los mismos datos). El archivo **`postmaster.pid`** del directorio de datos indica el PID del postmaster; si queda un archivo obsoleto sin proceso, el arranque lo detecta y lo reemplaza.
- **Oracle:** pueden quedar procesos de segundo plano o servidores huérfanos, y segmentos de memoria compartida y semáforos ([S9D1](S9D1_LINUX_KERNEL.md), sección 6.7). Antes de arrancar de nuevo, se verifica que no queden procesos `ora_*_<SID>` (por ejemplo, con `ps -ef | grep ora_pmon`).

### 5.3. Procesos de la base y cgroups

Al ejecutarse como servicio de `systemd`, todos los procesos de la base están en el mismo **cgroup**:

- `systemd-cgtop` muestra el consumo de CPU, memoria y E/S **por servicio**.
- Se pueden aplicar límites al servicio completo (`MemoryMax=`, `CPUQuota=`, `IOWeight=`). Un `MemoryMax` mal dimensionado puede provocar que el kernel aplique el OOM killer **dentro** del cgroup aunque el servidor tenga memoria libre.
- `systemctl kill` y la parada del servicio actúan sobre **todo** el cgroup, por lo que ningún proceso de la base "se escapa" de la parada.

### 5.4. Servicios relacionados con las bases de datos

| Servicio | Función |
| --- | --- |
| `postgresql-17.service` / `postgresql@17-main.service` | Instancia de PostgreSQL |
| `pgbouncer.service` | Pool de conexiones |
| `patroni.service` | Orquestador de alta disponibilidad de PostgreSQL (gestiona el arranque de la instancia) |
| `oracle-ohasd.service` | Oracle Restart / Grid Infrastructure |
| Unidad propia (por ejemplo, `oracle-db.service`) | Arranque y parada de instancias Oracle con `dbstart`/`dbshut` |
| `chronyd.service` | Sincronización de hora (crítica para la replicación, la auditoría y los clústeres) |
| `tuned.service` | Perfiles de ajuste del sistema (existen perfiles para bases de datos y para Oracle) |
| `firewalld.service` | Cortafuegos (puertos de la base y del listener; Semana 10) |

### 5.5. Errores típicos con procesos y servicios

| Error | Consecuencia |
| --- | --- |
| Arrancar la base con `pg_ctl` o SQL\*Plus cuando debería gestionarla `systemd` | No se detiene limpiamente al apagar el servidor; no se aplican los límites de la unidad |
| Configurar límites solo en `limits.conf` para un servicio | Límites no aplicados ([S9D1](S9D1_LINUX_KERNEL.md), sección 2.8) |
| Editar las unidades de `/usr/lib/systemd/system/` | Los cambios se pierden al actualizar el paquete; usar `systemctl edit` |
| Olvidar `systemctl daemon-reload` tras modificar una unidad | `systemd` sigue usando la versión anterior |
| `kill -9` al postmaster o a procesos de segundo plano de Oracle | Caída de la instancia y recuperación |
| Ejecutar operaciones largas sin `tmux`/`screen` | Interrupción al cortarse la conexión SSH |
| Scripts de `cron` sin entorno | Fallos que no ocurren en las pruebas interactivas |
| `Restart=always` en una base con alta disponibilidad externa | Interferencia con el orquestador |
| `TimeoutStopSec` corto | Base terminada con `SIGKILL` durante la parada |

---

## 6. Ejemplos ilustrativos

### 6.1. Ver los procesos de PostgreSQL y correlacionarlos con las sesiones

```bash
ps -u postgres -o pid,ppid,stat,pcpu,rss,etime,cmd --forest
```

```text
  PID  PPID STAT %CPU   RSS     ELAPSED CMD
 2210     1 Ss    0.0 41200  9-04:11:02 /usr/pgsql-17/bin/postgres -D /var/lib/pgsql/17/data/
 2212  2210 Ss    0.1 23100  9-04:11:02  \_ postgres: checkpointer
 2213  2210 Ss    0.0  9800  9-04:11:02  \_ postgres: background writer
 2215  2210 Ss    0.0 12400  9-04:11:02  \_ postgres: walwriter
51234  2210 Rs   98.7 980300    00:42:10  \_ postgres: reportes erp 10.0.4.50(33010) SELECT
51240  2210 Ss    0.0 18200    01:15:33  \_ postgres: app_ventas erp 10.0.4.22(50118) idle in transaction
```

```sql
-- El mismo PID en la base de datos
SELECT pid, usename, application_name, state, now() - xact_start AS en_transaccion, left(query, 80)
FROM   pg_stat_activity
WHERE  pid IN (51234, 51240);
```

El proceso 51234 consume casi una CPU completa con una consulta de 42 minutos; el 51240 tiene una transacción abierta desde hace más de una hora sin actividad ([S4D5](S4D5_TRANSACCIONES_BASICAS.md), sección 5.2). La decisión de cancelar o terminar se toma desde la base (`pg_cancel_backend`, `pg_terminate_backend`), no con `kill` desde el sistema operativo.

### 6.2. Del proceso de Oracle a la sesión y viceversa

```bash
top -b -n 1 -u oracle | head -15        # identificar un proceso oracleORCL con mucho consumo, p. ej. PID 77120
```

```sql
SELECT s.sid, s.serial#, s.username, s.status, s.sql_id, s.event, s.module
FROM   v$session s JOIN v$process p ON p.addr = s.paddr
WHERE  p.spid = '77120';

-- Terminar la sesión de forma ordenada desde la base
ALTER SYSTEM KILL SESSION '1234,56789' IMMEDIATE;
```

Si la sesión queda marcada como `KILLED` sin terminar (por ejemplo, porque está revirtiendo una transacción enorme o esperando E/S), se puede terminar el proceso servidor desde el sistema operativo (`kill -9 77120`), sabiendo que la reversión la completará entonces otro proceso. **Nunca** se hace sobre procesos `ora_*_ORCL` de segundo plano.

### 6.3. Modificar la unidad de PostgreSQL con un fragmento

```bash
sudo systemctl edit postgresql-17
```

```ini
# /etc/systemd/system/postgresql-17.service.d/override.conf
[Service]
Environment=PGDATA=/datos/pgsql/17/data/
LimitNOFILE=65536
OOMScoreAdjust=-1000
Environment=PG_OOM_ADJUST_FILE=/proc/self/oom_score_adj
Environment=PG_OOM_ADJUST_VALUE=0
```

```bash
sudo systemctl daemon-reload            # 'systemctl edit' ya lo hace al guardar
sudo systemctl restart postgresql-17
systemctl cat postgresql-17             # unidad efectiva con el fragmento
systemctl show postgresql-17 -p LimitNOFILE -p OOMScoreAdjust -p Environment
```

El fragmento cambia solo lo necesario y sobrevive a las actualizaciones del paquete. En la familia Red Hat, mover `PGDATA` a otra ruta requiere además ajustar las etiquetas de **SELinux** ([S9D3](S9D3_USUARIOS_PERMISOS.md)).

### 6.4. Recargar la configuración sin reiniciar

```bash
sudo systemctl reload postgresql-17                     # envía SIGHUP al postmaster
sudo -u postgres psql -c "SELECT name, setting, pending_restart FROM pg_settings WHERE pending_restart;"
```

```sql
-- Equivalente desde SQL
SELECT pg_reload_conf();
```

La recarga aplica los parámetros que no necesitan reinicio (por ejemplo, `work_mem`, `log_min_duration_statement`, `pg_hba.conf`); los que sí lo necesitan (por ejemplo, `shared_buffers`, `max_connections`) quedan con `pending_restart = true` hasta el siguiente reinicio.

### 6.5. Unidad de `systemd` para Oracle con `dbstart` y `dbshut`

```ini
# /etc/systemd/system/oracle-db.service
[Unit]
Description=Oracle Database instances (dbstart/dbshut)
After=network-online.target remote-fs.target
Wants=network-online.target

[Service]
Type=forking
User=oracle
Group=oinstall
Environment=ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
ExecStart=/u01/app/oracle/product/19.0.0/dbhome_1/bin/dbstart /u01/app/oracle/product/19.0.0/dbhome_1
ExecStop=/u01/app/oracle/product/19.0.0/dbhome_1/bin/dbshut  /u01/app/oracle/product/19.0.0/dbhome_1
RemainAfterExit=yes
TimeoutStartSec=600
TimeoutStopSec=900
LimitNOFILE=65536
LimitNPROC=16384
LimitSTACK=33554432
LimitMEMLOCK=infinity

[Install]
WantedBy=multi-user.target
```

```text
# /etc/oratab: solo las instancias con 'Y' se arrancan y detienen automáticamente
ORCL:/u01/app/oracle/product/19.0.0/dbhome_1:Y
```

Unidad orientativa: los límites de recursos se definen **en la unidad**, porque los procesos de Oracle arrancados por `systemd` no reciben los de `limits.conf`. `dbshut` realiza un `SHUTDOWN IMMEDIATE`; `TimeoutStopSec` debe dar tiempo suficiente para revertir las transacciones en curso. En entornos con Oracle Restart, esta unidad no se usa: `ohasd` gestiona la base.

### 6.6. Ejecutar una restauración larga de forma segura

```bash
tmux new -s restauracion
# dentro de tmux:
pg_restore -j 8 -d erp_restaurada /backups/erp_2026-12-10.dump 2>&1 | tee restauracion.log
# desconectarse de tmux sin detener el proceso: Ctrl+b, luego d
# más tarde, desde otra conexión SSH:
tmux attach -t restauracion
```

```bash
# Alternativa: unidad transitoria de systemd, con el registro en el journal
sudo systemd-run --unit=restauracion-erp --uid=postgres \
     /usr/pgsql-17/bin/pg_restore -j 8 -d erp_restaurada /backups/erp_2026-12-10.dump
journalctl -u restauracion-erp -f
```

### 6.7. Tarea programada con un temporizador de `systemd`

```ini
# /etc/systemd/system/pg-vacuum-nocturno.service
[Unit]
Description=VACUUM ANALYZE nocturno de la base erp

[Service]
Type=oneshot
User=postgres
ExecStart=/usr/pgsql-17/bin/vacuumdb --analyze --jobs=4 --dbname=erp
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
```

```ini
# /etc/systemd/system/pg-vacuum-nocturno.timer
[Unit]
Description=Programación del VACUUM nocturno

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pg-vacuum-nocturno.timer
systemctl list-timers pg-vacuum*
journalctl -u pg-vacuum-nocturno --since yesterday
```

Frente a `cron`, el temporizador deja el resultado de cada ejecución en el journal, ejecuta la tarea pendiente si el servidor estaba apagado a la hora prevista (`Persistent=true`) y no lanza una nueva ejecución si la anterior sigue en curso.

### 6.8. Script para `cron` con el entorno de Oracle

```bash
#!/bin/bash
# /home/oracle/scripts/estadisticas.sh
export ORACLE_SID=ORCL
export ORAENV_ASK=NO
. /usr/local/bin/oraenv > /dev/null           # define ORACLE_HOME y PATH a partir de /etc/oratab

sqlplus -s / as sysdba <<EOF >> /home/oracle/logs/estadisticas_$(date +%F).log 2>&1
WHENEVER SQLERROR EXIT FAILURE
EXEC DBMS_STATS.GATHER_SCHEMA_STATS(ownname => 'VENTAS', options => 'GATHER STALE');
EXIT
EOF
```

```text
# crontab -e (usuario oracle)
15 3 * * * /home/oracle/scripts/estadisticas.sh
```

El script carga el entorno de Oracle explícitamente y redirige la salida a un archivo de registro: sin esto, funcionaría al probarlo a mano y fallaría (en silencio) desde `cron`.

---

## 7. Enfoque profesional DBA

- **Gestionar la base de datos como servicio de `systemd`** (o con Oracle Restart / Grid Infrastructure), para que arranque con el sistema, se detenga ordenadamente al apagarlo y reciba los límites adecuados; no arrancarla "a mano" en producción.
- **Personalizar las unidades con fragmentos** (`systemctl edit`), nunca editando los archivos de los paquetes, y verificar la configuración efectiva (`systemctl cat`, `systemctl show`, `/proc/<PID>/limits`).
- **Conocer el significado de cada señal** para cada motor: recarga con `SIGHUP`; modos de parada de PostgreSQL (`smart`, `fast`, `immediate`); terminar sesiones desde la base (`pg_terminate_backend`, `ALTER SYSTEM KILL SESSION`) antes que desde el sistema operativo; evitar `kill -9` sobre el postmaster y los procesos de segundo plano de Oracle.
- **Correlacionar procesos y sesiones** (PID en `pg_stat_activity`; `V$PROCESS.SPID` en Oracle) para diagnosticar consumo de CPU, memoria o E/S.
- **Interpretar los estados de los procesos y la carga**: procesos en `D` y `%wa` alto apuntan al almacenamiento; muchos procesos en `R`, a la CPU.
- **Proteger las tareas largas** con `tmux`/`screen` o unidades transitorias de `systemd`.
- **Programar las tareas de mantenimiento** con temporizadores de `systemd`, `cron` con entorno explícito, o los planificadores de la base; registrar siempre el resultado y alertar sobre los fallos.
- **Decidir conscientemente la política de reinicio automático**, especialmente en entornos con orquestadores de alta disponibilidad.
- **Controlar el número de procesos** con pools de conexiones y límites coherentes entre la base y el sistema operativo.
- **Revisar el journal** (servicio y kernel) en cada incidente de arranque, parada o caída.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Base arrancada fuera de `systemd` | Parada abrupta al apagar el servidor; límites no aplicados | Gestión con `systemctl` u Oracle Restart |
| `kill -9` a un backend de PostgreSQL | Reinicio de todas las conexiones y recuperación | `pg_cancel_backend` / `pg_terminate_backend` |
| `kill -9` al postmaster | Instancia detenida de forma anómala; procesos y memoria huérfanos | Parada con `systemctl stop` o `pg_ctl stop -m fast` |
| `kill -9` a procesos de segundo plano de Oracle | Caída de la instancia | `SHUTDOWN IMMEDIATE`; solo matar procesos servidores de sesiones |
| Procesos en estado `D` persistentes | No se pueden terminar; almacenamiento bloqueado | Diagnosticar el almacenamiento y el log del kernel |
| Carga del sistema alta interpretada como falta de CPU | Diagnóstico erróneo | Distinguir `R` y `D`, `%us`/`%sy` y `%wa` |
| Bajar la prioridad (`renice`) de procesos de la base | Inversión de prioridades y más contención | Mecanismos de gestión de recursos de la base o cgroups del servicio |
| Editar unidades de paquete | Cambios perdidos al actualizar | `systemctl edit` |
| No ejecutar `daemon-reload` | Cambios de unidad no aplicados | `systemctl daemon-reload` |
| `TimeoutStopSec` corto | `SIGKILL` durante la parada | Tiempo suficiente o `TimeoutSec=0` |
| `Restart=` agresivo con orquestadores de HA | Interferencias, riesgo de dos primarios | Dejar el control al orquestador |
| Operaciones largas en una sesión SSH simple | Interrupción por `SIGHUP` | `tmux`, `screen`, `systemd-run` |
| Scripts de `cron` sin entorno | Fallos silenciosos | Entorno explícito y registro de salida |
| Miles de conexiones directas | Memoria, cambios de contexto, límites de procesos | Pools de conexiones; límites coherentes |
| Journal no persistente | Pérdida de información tras un reinicio inesperado | `Storage=persistent` |

---

## 9. Resumen conceptual

- Un **proceso** es un programa en ejecución identificado por un **PID**, con un padre (**PPID**), un usuario, un estado y recursos visibles en `/proc/<PID>/`. Un **servicio** es un proceso (o grupo) en segundo plano gestionado por el sistema.
- Los procesos se crean con **`fork`** (copia con *copy-on-write*) y, opcionalmente, **`exec`**. PostgreSQL hace `fork` del postmaster por cada conexión; Oracle crea un proceso servidor por sesión en modo dedicado.
- Todos los procesos forman un **árbol** con **`systemd`** (PID 1) en la raíz, que adopta a los huérfanos.
- Estados: **`R`** (CPU), **`S`** (esperando un evento), **`D`** (esperando E/S, no se puede matar), **`T`** (detenido), **`Z`** (zombi). La **carga** del sistema incluye los procesos en `R` y en `D`.
- Las **señales** notifican eventos: `SIGHUP` recarga la configuración, `SIGTERM`/`SIGINT`/`SIGQUIT` corresponden a las paradas `smart`/`fast`/`immediate` de PostgreSQL, y **`SIGKILL`** termina sin posibilidad de limpieza. Las sesiones se terminan desde la base (`pg_terminate_backend`, `ALTER SYSTEM KILL SESSION`), y nunca se mata con `-9` al postmaster ni a los procesos de segundo plano de Oracle.
- Los procesos de PostgreSQL muestran su función y su sesión en el título; los de Oracle siguen el patrón `ora_<proceso>_<SID>` y `oracle<SID>`, y se relacionan con las sesiones mediante `V$PROCESS.SPID`.
- **`systemd`** gestiona los servicios mediante **unidades**: tipo de arranque (`notify`, `forking`...), usuario, límites, señal y tiempo de parada, dependencias y orden, reinicio y habilitación. Se personalizan con **fragmentos** (`systemctl edit`) y se registran en el **journal** (`journalctl`).
- `systemd` detiene los servicios en orden inverso al apagar el servidor y aplica `SIGKILL` si se supera el tiempo de parada: la base debe estar gestionada por `systemd` (o por Oracle Restart) con tiempos adecuados.
- Oracle se integra con `systemd` mediante unidades propias (`dbstart`/`dbshut`) o mediante **Oracle Restart** (`ohasd`, `srvctl`).
- Las tareas largas se protegen con **`tmux`/`screen`** o unidades transitorias; las tareas periódicas se programan con **temporizadores de `systemd`**, **`cron`** (con el entorno explícito) o los planificadores de la base.

---

## Referencias y documentación oficial

### Linux y `systemd`

- [Linux man-pages — fork(2), execve(2), wait(2), signal(7), proc(5)](https://man7.org/linux/man-pages/)
- [Linux man-pages — ps(1), top(1), kill(1), nice(1), ionice(1)](https://man7.org/linux/man-pages/)
- [systemd — systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd — systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [systemd — systemd.exec (usuario, entorno, límites)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [systemd — systemd.kill (`KillMode`, `KillSignal`)](https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html)
- [systemd — systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [systemd — journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Red Hat Enterprise Linux 9 — Using systemd unit files to customize and optimize your system](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_systemd_unit_files_to_customize_and_optimize_your_system/)
- [tmux — Manual](https://man.openbsd.org/tmux.1)

### PostgreSQL

- [PostgreSQL — Starting the Database Server (incluye el uso con systemd)](https://www.postgresql.org/docs/current/server-start.html)
- [PostgreSQL — Shutting Down the Server (señales y modos de parada)](https://www.postgresql.org/docs/current/server-shutdown.html)
- [PostgreSQL — pg_ctl](https://www.postgresql.org/docs/current/app-pg-ctl.html)
- [PostgreSQL — Server Signaling Functions (`pg_cancel_backend`, `pg_terminate_backend`, `pg_reload_conf`)](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADMIN-SIGNAL)
- [PostgreSQL — Standard Unix Tools (procesos y títulos)](https://www.postgresql.org/docs/current/monitoring-ps.html)
- [PostgreSQL — Linux Memory Overcommit (`PG_OOM_ADJUST_FILE`)](https://www.postgresql.org/docs/current/kernel-resources.html#LINUX-MEMORY-OVERCOMMIT)

### Oracle Database

- [Oracle Database 19c — Administrator's Reference for Linux and UNIX: Stopping and Starting Oracle Software (`dbstart`, `dbshut`, `oratab`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/unxar/stopping-and-starting-oracle-software.html)
- [Oracle Database 19c — Administrator's Guide: Managing Processes](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-processes.html)
- [Oracle Database 19c — Administrator's Guide: Configuring Automatic Restart of an Oracle Database (Oracle Restart)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/configuring-automatic-restart-of-an-oracle-database.html)
- [Oracle Database 19c — Administrator's Guide: Terminating Sessions (`ALTER SYSTEM KILL SESSION`)](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-processes.html)
- [Oracle Database 19c — Reference: `V$PROCESS`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-PROCESS.html)

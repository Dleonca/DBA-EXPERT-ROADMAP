# Semana 53 · Día 5 — Automatización e infraestructura como código: Cron y systemd timers

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 13 — Automatización e infraestructura como código
> **Tema:** Programación de tareas DBA con cron y systemd timers
> **Tecnologías:** cron (cronie / Vixie cron y derivados), systemd 240+ (algunas opciones requieren versiones más recientes, se indica), `flock` (util-linux). Distribuciones Linux habituales (RHEL/Oracle Linux, Debian/Ubuntu).

---

## 1. Introducción

### 1.1 Definición

La **programación de tareas** consiste en ejecutar automáticamente un comando o script en momentos definidos (horarios, periodos, tras el arranque) sin intervención humana. En Linux existen dos mecanismos principales:

- **cron**: el planificador clásico de Unix. Un demonio (`crond`) lee tablas (**crontabs**) con expresiones de tiempo y ejecuta los comandos asociados.
- **systemd timers**: unidades `.timer` de systemd que activan unidades `.service` según calendarios o intervalos, integradas con el resto de systemd (dependencias, registro en journald, control de recursos, seguridad).

### 1.2 Propósito

- Ejecutar **tareas periódicas** del DBA: backups, verificaciones, recolección de estadísticas, mantenimiento (`VACUUM`, `ANALYZE`, recolección de estadísticas en Oracle cuando no se usa la ventana automática), purgado de logs y archivos, informes, comprobaciones de salud, pruebas de restauración automatizadas (S52D2).
- Garantizar que se ejecutan **siempre**, en el **momento adecuado**, **sin solaparse** y dejando **rastro**.

### 1.3 Importancia y contexto

Esta lección cierra la semana: los scripts robustos (días 1–3) que registran su actividad (día 4) necesitan un planificador fiable. Muchos incidentes de backup no se deben a fallos del script sino a la **programación**: tareas que no se ejecutaron (crontab perdido tras una migración, servidor apagado a la hora prevista, entorno distinto bajo cron), que se solaparon con la anterior o que se ejecutaron en el nodo equivocado tras un failover. Conocer ambos mecanismos y sus diferencias es imprescindible.

---

## 2. Fundamentos y conceptos

### 2.1 cron

| Elemento | Descripción |
|---|---|
| **crontab de usuario** | `crontab -e` / `crontab -l`; almacenado en `/var/spool/cron/` (ruta según distribución); se ejecuta como ese usuario |
| **`/etc/crontab`** y **`/etc/cron.d/*`** | Crontabs del sistema; incluyen un campo adicional de **usuario** |
| **`/etc/cron.{hourly,daily,weekly,monthly}`** | Directorios con scripts ejecutados por `run-parts` (vía cron o anacron) |
| **anacron** | Ejecuta tareas diarias/semanales/mensuales que no se ejecutaron porque el equipo estaba apagado |
| **`cron.allow` / `cron.deny`** | Control de qué usuarios pueden usar cron |

Formato de una línea de crontab:

```text
┌───────── minuto (0–59)
│ ┌─────── hora (0–23)
│ │ ┌───── día del mes (1–31)
│ │ │ ┌─── mes (1–12)
│ │ │ │ ┌─ día de la semana (0–7; 0 y 7 = domingo)
│ │ │ │ │
* * * * *  comando
```

| Sintaxis | Significado |
|---|---|
| `*` | Todos los valores |
| `5,35` | Lista |
| `1-5` | Rango |
| `*/15` | Cada 15 |
| `@reboot`, `@daily`, `@hourly`... | Atajos (no todos los cron los admiten igual) |

**Particularidad:** si se especifican **día del mes y día de la semana** (ambos distintos de `*`), la tarea se ejecuta cuando se cumple **cualquiera** de los dos (OR), no ambos.

### 2.2 systemd timers

Un timer está formado por **dos unidades**:

| Unidad | Contenido |
|---|---|
| **`nombre.service`** | Qué se ejecuta: `Type=oneshot`, `ExecStart`, usuario, entorno, límites, seguridad |
| **`nombre.timer`** | Cuándo: `OnCalendar=`, `OnBootSec=`, `OnUnitActiveSec=`, `Persistent=`, `RandomizedDelaySec=`... |

| Opción del timer | Significado |
|---|---|
| **`OnCalendar=`** | Expresión de calendario (`*-*-* 02:00:00`, `Mon..Fri 06:30`, `daily`, `*:0/15`) |
| **`OnBootSec=`** | Tiempo tras el arranque |
| **`OnUnitActiveSec=`** / **`OnUnitInactiveSec=`** | Intervalo desde la última activación / finalización del servicio |
| **`Persistent=true`** | Si el sistema estaba apagado a la hora prevista, ejecuta la tarea al arrancar (equivalente a anacron) |
| **`RandomizedDelaySec=`** | Retraso aleatorio para no lanzar a la vez la misma tarea en muchos servidores |
| **`AccuracySec=`** | Precisión permitida (por defecto 1 min; reducir si se necesita exactitud) |
| **`Unit=`** | Servicio a activar (por defecto, el de igual nombre) |

`systemd-analyze calendar "Mon..Fri *-*-* 02:00"` muestra cuándo se ejecutará una expresión.

### 2.3 Comparación

| Aspecto | cron | systemd timers |
|---|---|---|
| Disponibilidad | Universal (incluidos sistemas antiguos y no systemd) | Sistemas con systemd (la mayoría de las distribuciones actuales) |
| Sintaxis | Compacta, conocida | Más verbosa (dos archivos), más expresiva |
| Entorno | Mínimo, distinto del interactivo | Explícito y controlado (`Environment=`, `EnvironmentFile=`) |
| Registro | Correo local o redirección manual | journald automático (stdout/stderr) con metadatos |
| Solapamiento | Hay que evitarlo (`flock`) | Un servicio no se inicia de nuevo si sigue activo |
| Tareas perdidas por apagado | anacron (para periodos diarios o mayores) | `Persistent=true` |
| Dependencias | No | `After=`, `Requires=`, condiciones (`ConditionPathExists=`...) |
| Límites de recursos | No (salvo `nice`/`ionice` manuales) | `CPUQuota=`, `MemoryMax=`, `IOWeight=`, `Nice=` |
| Tiempo máximo | No | `TimeoutStartSec=`, `RuntimeMaxSec=` |
| Seguridad / aislamiento | No | `ProtectSystem=`, `PrivateTmp=`, `NoNewPrivileges=`... |
| Ejecución manual | Ejecutar el comando a mano (con otro entorno) | `systemctl start nombre.service` (mismo entorno que el programado) |
| Estado y próxima ejecución | No | `systemctl list-timers`, `systemctl status` |
| Notificación de fallos | Correo (`MAILTO`) | `OnFailure=` (activar otra unidad: alerta) |

---

## 3. Arquitectura

### 3.1 Componentes de una tarea programada profesional

```text
 Planificador (cron / systemd timer)
      │  momento, aleatorización, recuperación tras apagado
      ▼
 Envoltorio de ejecución
      │  usuario correcto, entorno explícito, bloqueo (flock), límites, tiempo máximo
      ▼
 Script DBA (días 1–4)
      │  validación, comprobación de rol (primario/réplica), modo estricto, trap, logging
      ▼
 Resultado
      ├── código de salida → planificador (OnFailure / correo / monitorización)
      ├── log → journald / archivo / syslog
      └── resumen → tabla de ejecuciones (detección de ausencias)
```

### 3.2 Tareas habituales del DBA y consideraciones

| Tarea | Consideraciones de programación |
|---|---|
| Backup completo/incremental | Ventana de baja carga; no solapar; ejecutar en el nodo adecuado (primario o réplica según la estrategia) |
| Verificación de backups / restauraciones de prueba | Después del backup; entorno separado |
| Archivado/limpieza de logs y dumps | Retención; nunca sobre `pg_wal` ni archivos gestionados por RMAN |
| `VACUUM`/`ANALYZE` manuales (complemento de autovacuum) | Ventanas; límites de recursos |
| Estadísticas en Oracle | Normalmente la ventana de mantenimiento automática (`DBMS_SCHEDULER`); tareas adicionales con criterio |
| Comprobaciones de salud y capacidad | Frecuencia alta; ligeras |
| Informes | Fuera de horas pico |
| Rotación de particiones | Antes de que se necesite la partición siguiente; con margen |

### 3.3 Planificador del SO frente a planificadores de la base de datos

| Planificador | Ventajas | Uso típico |
|---|---|---|
| **cron / systemd** | Acceso a herramientas del SO (`pgbackrest`, `rman`, archivos), independiente del estado de la base de datos | Backups, limpieza de archivos, comprobaciones externas |
| **`pg_cron`** (extensión PostgreSQL) | Tareas SQL dentro de la base de datos; definido con SQL; registro en `cron.job_run_details` | `VACUUM`, refrescos de vistas materializadas, purgas SQL |
| **`DBMS_SCHEDULER`** (Oracle) | Integrado con la base de datos; ventanas, cadenas, jobs externos; sigue a la base de datos en RAC y Data Guard (según configuración de servicios y roles) | Mantenimiento SQL/PLSQL, estadísticas, purgas |

Una comprobación de salud que avisa de que la base de datos no responde **no puede** depender de un planificador que vive dentro de esa base de datos.

### 3.4 Tareas programadas y alta disponibilidad

En clústeres (Patroni, Data Guard, RAC) la tarea debe ejecutarse en el **nodo con el rol adecuado**, que cambia tras un failover/switchover:

| Estrategia | Descripción |
|---|---|
| **Programar en todos los nodos y comprobar el rol** al inicio | El script termina sin actuar si el nodo no tiene el rol requerido (`pg_is_in_recovery()`, `V$DATABASE.DATABASE_ROLE`) — la más robusta y simple |
| Usar la dirección del servicio/VIP | Ejecutar desde un servidor de administración contra el *endpoint* del primario |
| Planificadores en la base de datos que siguen el rol | `DBMS_SCHEDULER` con servicios/roles de base de datos; `pg_cron` solo se ejecuta en el primario |

---

## 4. Funcionamiento interno

### 4.1 El entorno de cron

- cron ejecuta los comandos con un **entorno mínimo**: `PATH` reducido (normalmente `/usr/bin:/bin`), sin cargar `.bash_profile`/`.bashrc`, `SHELL=/bin/sh` por defecto, sin variables de Oracle (`ORACLE_HOME`, `ORACLE_SID`), sin terminal.
- El símbolo **`%`** tiene un significado especial en la línea de crontab (salto de línea / entrada estándar) y debe escaparse (`\%`), por ejemplo en `date +\%F`.
- La salida no redirigida se envía por **correo** al usuario (o a `MAILTO`); si no hay correo configurado, se pierde (o queda en el buzón local).
- La **zona horaria** es la del sistema (algunas implementaciones admiten `CRON_TZ`).
- **Cambios de hora** (horario de verano): tareas entre las 02:00 y las 03:00 pueden ejecutarse dos veces o ninguna, según la implementación. Preferir horas fuera de esa franja o sistemas en UTC.

**Regla:** el script programado debe establecer **todo** lo que necesita (rutas absolutas, `PATH`, entorno de Oracle, ubicación del log).

### 4.2 Ejecución de un timer de systemd

1. systemd calcula la próxima activación del `.timer` (según `OnCalendar`, más `RandomizedDelaySec` y la tolerancia de `AccuracySec`).
2. Al vencer, **inicia** el `.service` asociado. Si el servicio **sigue activo** (ejecución anterior en curso), no se lanza una segunda instancia.
3. El servicio `Type=oneshot` se ejecuta hasta terminar; stdout/stderr van a **journald** asociados a la unidad.
4. Si termina con código distinto de 0 (o por tiempo máximo), la unidad queda en estado **failed** y se activan las unidades de `OnFailure=`.
5. Con `Persistent=true`, la hora de la última ejecución se guarda en disco (`/var/lib/systemd/timers/`), y al arrancar se ejecuta inmediatamente si se perdió alguna activación.

### 4.3 Bloqueo contra solapamientos con `flock`

```bash
flock -n /run/lock/backup_pg.lock /opt/dba/bin/backup_pg.sh
```

- `flock` adquiere un bloqueo de archivo; con `-n` falla inmediatamente si ya está tomado (otra ejecución en curso); `-w N` espera hasta N segundos.
- El bloqueo lo libera el **sistema operativo** cuando el proceso termina (incluido `SIGKILL`), evitando bloqueos "huérfanos" que dejan los archivos `.pid` manuales.
- Dentro de un script: `exec 9> "$LOCK"; flock -n 9 || { log_warn "Ejecución anterior en curso"; exit 0; }`.

### 4.4 Usuarios y permisos

| Opción | Consideración |
|---|---|
| Crontab del usuario `postgres`/`oracle` | Simple; las tareas se ejecutan con ese usuario |
| `/etc/cron.d/` con campo de usuario | Centralizado y gestionable por configuración (Ansible, semana 56) |
| systemd: `User=`/`Group=` en el servicio | Explícito; unidades del sistema bajo `/etc/systemd/system` |
| systemd `--user` | Unidades por usuario (requieren *lingering*, `loginctl enable-linger`, para funcionar sin sesión) |

Evitar ejecutar tareas de base de datos como `root` cuando no es necesario.

---

## 5. Conceptos técnicos importantes

### 5.1 Fallos típicos de la programación

| Fallo | Causa | Prevención |
|---|---|---|
| "Funciona a mano pero no en cron" | Entorno distinto (`PATH`, variables de Oracle, `%` sin escapar) | Entorno explícito; probar con `env -i` o con `systemctl start` |
| Tarea que no se ejecuta y nadie lo nota | Crontab perdido, timer deshabilitado, servidor nuevo sin configuración | Gestión de configuración (Ansible); detección de **ausencias** (día 4) |
| Ejecuciones solapadas | Una ejecución dura más que el intervalo | `flock`; servicio systemd |
| Tarea ejecutada en el nodo equivocado tras failover | Programación ligada al servidor, no al rol | Comprobación de rol al inicio |
| Todas las tareas de muchos servidores a las 02:00 | Contención en el almacenamiento de backups o la red | `RandomizedDelaySec`, escalonado |
| Tarea "colgada" indefinidamente | Bloqueos, red | `timeout`, `RuntimeMaxSec=`, `statement_timeout` |
| Salida perdida | Sin redirección ni correo | Logging del script; journald |
| Doble ejecución o ninguna en el cambio de hora | Horario de verano | Evitar 02:00–03:00 o usar UTC |

### 5.2 Gestión como código

- Las crontabs y las unidades systemd forman parte de la **configuración** del servidor: deben estar **versionadas** (semana 55) y **desplegadas** con herramientas de gestión de configuración (semana 56), no editadas a mano en cada servidor.
- Mantener un **inventario de tareas programadas** (qué, dónde, cuándo, responsable, runbook asociado) que coincida con la tabla `dba.programacion` usada para detectar ausencias.

### 5.3 Observabilidad de las tareas

| Pregunta | cron | systemd |
|---|---|---|
| ¿Qué tareas hay? | `crontab -l -u usuario`, `/etc/cron.d/` | `systemctl list-timers --all` |
| ¿Cuándo se ejecutó por última vez y cuándo será la próxima? | Log de cron (`/var/log/cron`, journal de `crond`/`cron`) | `systemctl list-timers` (LAST/NEXT) |
| ¿Qué resultado tuvo? | Log del script | `systemctl status`, `journalctl -u` |
| ¿Falló? | Log/correo/monitorización | Estado `failed`, `OnFailure=`, `systemctl --failed` |

### 5.4 Seguridad

- Scripts y unidades propiedad de usuarios privilegiados, **no modificables** por otros (un script programado como `oracle` editable por cualquiera es una vía de escalada).
- Archivos de entorno (`EnvironmentFile=`) sin secretos o con permisos restringidos; credenciales vía `.pgpass`, wallets o `LoadCredential=` de systemd (v247+).
- Endurecimiento del servicio: `NoNewPrivileges=yes`, `PrivateTmp=yes`, `ProtectSystem=strict` + `ReadWritePaths=` (comprobar que la tarea sigue teniendo acceso a lo que necesita).

---

## 6. Ejemplos ilustrativos

### 6.1 Crontab profesional del usuario `postgres`

```text
# /etc/cron.d/dba-postgres — gestionado por Ansible (no editar a mano)
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin:/usr/pgsql-17/bin
MAILTO=dba-alertas@example.com

# m  h  dom mon dow  usuario   comando
15   1  *   *   0    postgres  flock -n /run/lock/pg_full.lock   /opt/dba/bin/backup_pg.sh -t full  >> /var/log/dba/backup_pg.log 2>&1
15   1  *   *   1-6  postgres  flock -n /run/lock/pg_incr.lock   /opt/dba/bin/backup_pg.sh -t incr  >> /var/log/dba/backup_pg.log 2>&1
*/5  *  *   *   *    postgres  flock -n /run/lock/pg_health.lock /opt/dba/bin/health_pg.sh         >> /var/log/dba/health_pg.log 2>&1
30   4  *   *   *    postgres  /opt/dba/bin/purga_dumps.sh -d 14 >> /var/log/dba/purga.log 2>&1
```

**Qué representa:** archivo en `/etc/cron.d` (con campo de usuario) desplegado por gestión de configuración; `SHELL` y `PATH` explícitos; cada tarea protegida contra solapamiento con `flock` y con su salida redirigida a un log (el script además usa su propio logging); backup completo los domingos e incremental el resto de días a las 01:15 (fuera de la franja del cambio de hora).

### 6.2 Backup de PostgreSQL con systemd timer

```ini
# /etc/systemd/system/backup-pg@.service
[Unit]
Description=Backup pgBackRest (%i) de la stanza pg-erp
After=network-online.target
Wants=network-online.target
OnFailure=dba-alerta@%n.service

[Service]
Type=oneshot
User=postgres
Group=postgres
Environment=PGAPPNAME=backup_pg
ExecStart=/opt/dba/bin/backup_pg.sh -s pg-erp -t %i
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
TimeoutStartSec=6h
PrivateTmp=yes
NoNewPrivileges=yes
```

```ini
# /etc/systemd/system/backup-pg-full.timer
[Unit]
Description=Backup completo semanal de pg-erp

[Timer]
OnCalendar=Sun *-*-* 01:15:00
Unit=backup-pg@full.service
Persistent=true
RandomizedDelaySec=10min

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/backup-pg-incr.timer
[Unit]
Description=Backup incremental diario de pg-erp

[Timer]
OnCalendar=Mon..Sat *-*-* 01:15:00
Unit=backup-pg@incr.service
Persistent=true
RandomizedDelaySec=10min

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now backup-pg-full.timer backup-pg-incr.timer
systemctl list-timers 'backup-pg*'
systemctl start backup-pg@incr.service        # ejecución manual con el mismo entorno
journalctl -u 'backup-pg@*' --since yesterday
```

**Qué representa:** un servicio plantilla (`@`) parametrizado por el tipo de backup, ejecutado como `postgres`, con prioridad de CPU/E/S reducida, tiempo máximo, endurecimiento básico, alerta automática en caso de fallo (`OnFailure`) y registro en journald; los timers recuperan ejecuciones perdidas (`Persistent`) y escalonan el inicio (`RandomizedDelaySec`). systemd no inicia una segunda instancia del mismo servicio si la anterior sigue activa.

### 6.3 Unidad de alerta para `OnFailure`

```ini
# /etc/systemd/system/dba-alerta@.service
[Unit]
Description=Alerta DBA por fallo de %i

[Service]
Type=oneshot
ExecStart=/opt/dba/bin/notificar.sh "Fallo de la unidad %i en %H"
```

**Qué representa:** cualquier servicio que falle activa esta unidad con su nombre como parámetro (`%i`) y el host (`%H`); el script `notificar.sh` envía la alerta al canal del equipo.

### 6.4 Backup RMAN con entorno explícito

```ini
# /etc/systemd/system/backup-ora.service
[Unit]
Description=Backup RMAN incremental de ORCL
OnFailure=dba-alerta@%n.service

[Service]
Type=oneshot
User=oracle
Group=oinstall
EnvironmentFile=/etc/dba/oracle-ORCL.env
ExecStart=/opt/dba/bin/backup_ora.sh -l 1
TimeoutStartSec=8h
```

```text
# /etc/dba/oracle-ORCL.env
ORACLE_SID=ORCL
ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
PATH=/u01/app/oracle/product/19.0.0/dbhome_1/bin:/usr/bin:/bin
NLS_DATE_FORMAT=YYYY-MM-DD HH24:MI:SS
```

**Qué representa:** las variables de Oracle se definen en un archivo de entorno explícito (sin depender del perfil del usuario); `NLS_DATE_FORMAT` hace que los logs de RMAN muestren fechas con hora. Archivos de entorno distintos permiten reutilizar el mismo script para varias bases de datos.

### 6.5 Comprobación de rol al inicio del script

```bash
# Inicio de backup_pg.sh (ejecutado en todos los nodos del clúster Patroni)
rc=0
pg_is_primary || rc=$?          # 0 = primario, 1 = réplica, 2 = error (día 2)
case "$rc" in
  0) ;;                          # primario: continuar
  1) log_info "Nodo réplica: el backup se realiza en el primario; fin sin acciones"
     exit 0 ;;
  *) log_error "No se pudo determinar el rol del nodo"
     exit 2 ;;
esac
```

**Qué representa:** la misma programación en todos los nodos; solo actúa el que tiene el rol adecuado. El código se captura con `|| rc=$?` y no con `if ! ...; then rc=$?`, porque la negación `!` deja `$?` en 0 y se perdería la distinción entre réplica y error, de modo que la tarea "sigue" al primario tras un failover sin reconfigurar nada. (Según la estrategia, el backup puede hacerse desde una réplica: la comprobación se adapta.)

### 6.6 Ver próximas ejecuciones y validar expresiones

```bash
systemd-analyze calendar "Mon..Sat *-*-* 01:15:00" --iterations=3
systemctl list-timers --all
```

```text
  Original form: Mon..Sat *-*-* 01:15:00
Normalized form: Mon..Sat *-*-* 01:15:00
    Next elapse: Wed 2026-12-16 01:15:00 CET
       (in UTC): Wed 2026-12-16 00:15:00 UTC
       From now: 10h left
       Iter. #2: Thu 2026-12-17 01:15:00 CET
       Iter. #3: Fri 2026-12-18 01:15:00 CET
```

**Qué representa:** systemd permite comprobar una expresión antes de desplegarla y ver en todo momento la última y la próxima ejecución de cada timer (el formato exacto de la salida depende de la versión).

### 6.7 Equivalente con `pg_cron` y `DBMS_SCHEDULER`

```sql
-- PostgreSQL (extensión pg_cron, en la base de datos configurada en cron.database_name)
SELECT cron.schedule('purga_auditoria', '30 3 * * *',
       $$DELETE FROM auditoria.eventos WHERE fecha < now() - interval '400 days'$$);
SELECT jobid, status, start_time, end_time FROM cron.job_run_details ORDER BY start_time DESC LIMIT 5;
```

```sql
-- Oracle
BEGIN
  DBMS_SCHEDULER.CREATE_JOB(
    job_name        => 'PURGA_AUDITORIA',
    job_type        => 'PLSQL_BLOCK',
    job_action      => 'BEGIN DELETE FROM auditoria.eventos WHERE fecha < SYSDATE - 400; COMMIT; END;',
    repeat_interval => 'FREQ=DAILY;BYHOUR=3;BYMINUTE=30',
    enabled         => TRUE);
END;
/
SELECT job_name, status, actual_start_date, run_duration
FROM   dba_scheduler_job_run_details
WHERE  job_name = 'PURGA_AUDITORIA' ORDER BY actual_start_date DESC FETCH FIRST 5 ROWS ONLY;
```

**Qué representa:** para tareas puramente SQL, los planificadores internos ofrecen registro de ejecuciones dentro de la base de datos; las tareas que dependen del sistema operativo o que vigilan la propia base de datos siguen en cron/systemd.

---

## 7. Comparación entre motores (planificación)

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Planificador interno | `pg_cron` (extensión externa; sintaxis cron; se ejecuta en el primario) | `DBMS_SCHEDULER` (integrado: ventanas, cadenas, jobs externos, credenciales) |
| Mantenimiento automático integrado | Autovacuum (continuo, no programado) | Ventanas de mantenimiento automático (estadísticas, Segment Advisor, SQL Tuning) |
| Entorno para tareas del SO | Variables `PG*`, `.pgpass` | `ORACLE_HOME`, `ORACLE_SID`, `PATH` (archivo de entorno), wallet |
| Tareas en HA | Comprobar `pg_is_in_recovery()`; `pg_cron` solo en el primario | Comprobar `DATABASE_ROLE`; jobs ligados a servicios/roles en RAC y Data Guard |
| Historial de ejecuciones | `cron.job_run_details` (pg_cron); propio | `DBA_SCHEDULER_JOB_RUN_DETAILS`; `V$RMAN_STATUS` para backups |

---

## 8. Enfoque profesional DBA

- **Elegir el mecanismo**: systemd timers en sistemas modernos (registro, control, seguridad, `Persistent`, `OnFailure`); cron cuando es lo estándar en la organización o el sistema no usa systemd.
- **Definir el entorno explícitamente** (rutas absolutas, `PATH`, archivo de entorno de Oracle).
- **Evitar solapamientos** (`flock` o el comportamiento de systemd) y **limitar** duración y recursos.
- **Ejecutar en el nodo con el rol correcto** mediante comprobación al inicio.
- **Escalonar** las tareas entre servidores y evitar la franja del cambio de hora.
- **Gestionar la programación como código** (versionado, despliegue automatizado, inventario).
- **Alertar por fallos y por ausencias** de ejecución.
- **Usar el planificador interno** de la base de datos para tareas SQL cuando aporte ventajas, sin depender de él para vigilar la propia base de datos.

---

## 9. Consideraciones técnicas

- **cron** usa un entorno mínimo y trata `%` de forma especial.
- **Día del mes y día de la semana** combinados en cron funcionan como OR.
- **El cambio de hora** puede duplicar u omitir ejecuciones.
- **`Persistent=true`** puede lanzar tareas pesadas justo después de un arranque (por ejemplo, tras un failover o mantenimiento): valorar si es deseable para cada tarea.
- **`AccuracySec`** por defecto (1 min) puede retrasar la activación; ajustar si se necesita precisión.
- **Opciones de endurecimiento** de systemd pueden impedir el acceso a rutas necesarias.
- **Timers de usuario** requieren *lingering*.
- **Las versiones de systemd** difieren en opciones disponibles (por ejemplo, `LoadCredential=` desde v247).

---

## 10. Resumen conceptual

- **cron** (crontabs, `/etc/cron.d`, anacron) y **systemd timers** (`.timer` + `.service`) programan las tareas del DBA.
- systemd aporta **journald**, **`Persistent`**, **`RandomizedDelaySec`**, **no solapamiento**, **`OnFailure`**, **límites**, **tiempo máximo**, **seguridad** y **visibilidad** (`list-timers`); cron es universal y sencillo.
- Claves de robustez: **entorno explícito**, **`flock`**, **comprobación de rol** en clústeres, **escalonado**, evitar el **cambio de hora**, **tiempo máximo**.
- La programación es **configuración versionada** y desplegada automáticamente, con **inventario** y **detección de ausencias**.
- **`pg_cron`** y **`DBMS_SCHEDULER`** complementan al planificador del SO para tareas SQL.
- La semana 53 completa el ciclo: **scripts robustos** (Bash, funciones, errores) que **registran** su actividad y se **ejecutan de forma fiable**.

---

## 11. Referencias y documentación

- [systemd — systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [systemd — systemd.time (expresiones de calendario)](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html)
- [systemd — systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd — systemd.exec (entorno, usuario, seguridad)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [systemd — systemd.unit (OnFailure, especificadores %i, %n, %H)](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [crontab(5)](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [flock(1)](https://man7.org/linux/man-pages/man1/flock.1.html)
- [pg_cron (Citus Data)](https://github.com/citusdata/pg_cron)
- [Oracle Database Administrator's Guide — Scheduling Jobs with Oracle Scheduler](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/scheduling-jobs-with-oracle-scheduler.html)

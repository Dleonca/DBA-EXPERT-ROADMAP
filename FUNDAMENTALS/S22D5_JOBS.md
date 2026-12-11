# Trabajos programados (*jobs*) en PostgreSQL

> **Mes 6 — Administración operativa y mantenimiento.**
> **Alcance de este documento:** las sesiones, las conexiones y la observación de la actividad se estudiaron en [S22D3](S22D3_SESIONES.md) y [S22D4](S22D4_CONEXIONES.md); los bloqueos de asesoramiento, en [S11D5](S11D5_LOCKS_DEADLOCKS.md) (sección 2.7). Este documento estudia la **ejecución programada de tareas** en PostgreSQL, que **no incluye un planificador nativo**: los tipos de trabajos de una base de datos; las opciones disponibles —**`cron`** y **temporizadores de `systemd`** en el sistema operativo, la extensión **`pg_cron`**, **pgAgent**, **pg_timetable**, los planificadores externos (orquestadores, herramientas de CI/CD) y los **trabajadores en segundo plano**—; el funcionamiento interno de `pg_cron`; los requisitos de un trabajo robusto (**idempotencia**, **exclusión mutua**, tiempos máximos, **registro** y **monitoreo**, credenciales, zona horaria); los trabajos en entornos de **alta disponibilidad**; y la comparación con el **Scheduler de Oracle** (que se estudia en la Semana 23). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**; **pg_cron** 1.6.

---

## 1. Introducción

Toda base de datos en producción tiene tareas que deben ejecutarse periódicamente:

| Tipo | Ejemplos |
| --- | --- |
| **Mantenimiento** | `VACUUM`/`ANALYZE` adicionales a autovacuum, `REINDEX`, refresco de vistas materializadas, gestión de particiones (crear futuras, eliminar antiguas) |
| **Copias** | Copias base, verificación de copias, limpieza del archivo de WAL |
| **Datos de la aplicación** | Purga de datos caducados, agregaciones nocturnas, cargas y exportaciones, cierres de periodo |
| **Monitoreo** | Muestreo de `pg_stat_activity`, instantáneas de `pg_stat_statements`, comprobaciones de salud |
| **Seguridad** | Revisión de cuentas, rotación de registros, purga de auditoría |

Oracle incluye un planificador completo (**Scheduler**, `DBMS_SCHEDULER`). PostgreSQL **no**: deja la programación a herramientas externas o a extensiones. Esto ofrece flexibilidad, pero obliga al DBA a **elegir** un mecanismo, a garantizar que los trabajos sean **robustos** (que no se solapen, que se puedan repetir, que fallen de forma visible) y a **integrarlos** con la alta disponibilidad.

---

## 2. Fundamentos y conceptos

### 2.1. Opciones de programación

| Opción | Dónde se ejecuta | Ventajas | Inconvenientes |
| --- | --- | --- | --- |
| **`cron`** del sistema operativo | Servidor de base de datos u otro servidor | Universal, conocido, sin dependencias | Fuera de la base: credenciales, registro y monitoreo a cargo del DBA; no sigue a la base en una conmutación |
| **Temporizadores de `systemd`** | Servidor | Registro en el *journal*, dependencias, `Persistent=true` (recupera ejecuciones perdidas), control de recursos, evita solapamientos (una unidad no se inicia si ya está activa) | Específico de Linux con `systemd` |
| **`pg_cron`** | **Dentro de PostgreSQL** (trabajador en segundo plano) | Sintaxis de `cron`, trabajos definidos con SQL, historial en tablas, disponible en la mayoría de servicios gestionados en la nube | Extensión adicional; solo SQL (no *scripts* del SO); una base "de control" |
| **pgAgent** | Demonio externo que lee trabajos de tablas en la base | Integrado en pgAdmin; pasos SQL y de *shell* | Proceso adicional; menos activo |
| **pg_timetable** | Proceso externo | Cadenas de tareas, dependencias, tareas del SO y SQL, reintentos | Proceso adicional |
| **Orquestadores externos** (Airflow, Control-M, Jenkins, Rundeck, Kubernetes `CronJob`) | Fuera del servidor | Dependencias entre sistemas, reintentos, visibilidad centralizada | Infraestructura adicional |
| **Trabajadores en segundo plano propios** | Dentro de PostgreSQL | Lógica personalizada en C | Desarrollo y mantenimiento |
| Servicios gestionados | Plataforma | Integrados | Dependencia del proveedor |

La elección habitual: **`pg_cron`** para tareas SQL de la propia base (purgas, particiones, refrescos), **`systemd`/`cron`** u orquestadores para tareas del sistema operativo (copias, limpieza de archivos) y para procesos que involucran varios sistemas.

### 2.2. `pg_cron`

| Aspecto | Detalle |
| --- | --- |
| Instalación | `shared_preload_libraries = 'pg_cron'` (reinicio), `cron.database_name = 'postgres'` (base donde se guardan los metadatos), `CREATE EXTENSION pg_cron` en esa base |
| Programar | `cron.schedule('nombre', '30 3 * * *', $$SQL$$)`; `cron.schedule_in_database('nombre', 'calendario', $$SQL$$, 'base', 'usuario')` para ejecutar en otra base |
| Formato | Sintaxis de `cron` estándar (minuto, hora, día, mes, día de la semana); también intervalos en segundos (`'30 seconds'`) y `$` para el último día del mes (versiones recientes) |
| Eliminar o modificar | `cron.unschedule('nombre')`, `cron.alter_job(...)` |
| Metadatos | **`cron.job`** (definición), **`cron.job_run_details`** (historial: inicio, fin, estado, mensaje de retorno) |
| Ejecución | Por defecto, abre una **conexión** (`cron.use_background_workers = off`) mediante libpq al servidor local, como el usuario propietario del trabajo; con `on`, usa trabajadores en segundo plano (limitados por `max_worker_processes`) |
| Concurrencia | `cron.max_running_jobs`; un trabajo **no se lanza de nuevo** mientras su ejecución anterior sigue en curso |
| Zona horaria | Históricamente **GMT/UTC**; parámetro `cron.timezone` en versiones recientes (confirmar en la versión instalada) |
| Réplicas | El planificador solo ejecuta trabajos en el **primario** (en una réplica en recuperación no lanza trabajos) |
| Seguridad | Cada trabajo se ejecuta con los privilegios de su propietario; los usuarios no superusuarios solo ven y gestionan sus propios trabajos (con `GRANT USAGE ON SCHEMA cron`) |

### 2.3. Requisitos de un trabajo robusto

| Requisito | Por qué | Cómo |
| --- | --- | --- |
| **Idempotencia** | Un trabajo puede ejecutarse dos veces (reintento, ejecución manual, recuperación de ejecuciones perdidas) | Operaciones que dan el mismo resultado si se repiten (`CREATE ... IF NOT EXISTS`, `INSERT ... ON CONFLICT`, purgas por fecha) |
| **Exclusión mutua** | Dos ejecuciones simultáneas pueden corromper datos o bloquearse | `pg_try_advisory_lock` al inicio; `flock` en *scripts*; temporizadores de `systemd` (no se solapan) |
| **Tiempo máximo** | Un trabajo colgado no debe durar indefinidamente | `statement_timeout`, `lock_timeout` en la sesión del trabajo; `timeout` del SO; `RuntimeMaxSec` en `systemd` |
| **Lotes** | Las purgas masivas en una transacción generan bloqueos largos, mucho WAL y filas muertas | Borrar por lotes con confirmaciones intermedias (procedimientos con `COMMIT`, [S7D3](S7D3_PROCEDIMIENTOS.md)) o eliminar particiones |
| **Registro** | Saber qué se hizo, cuándo y con qué resultado | `cron.job_run_details`, *journal*, archivos de registro, tabla de control propia |
| **Monitoreo y alertas** | Un fallo silencioso puede pasar meses sin detectarse | Alertas sobre fallos **y sobre la ausencia de ejecuciones exitosas** recientes |
| **Credenciales** | Evitar contraseñas en *scripts* y en `crontab` | `.pgpass` con permisos 0600, autenticación `peer` local, certificados ([S16D5](S16D5_AUTENTICACION_SSL.md)) |
| **Zona horaria y cambios de hora** | Trabajos que se ejecutan dos veces o ninguna en el cambio de horario | Programar en UTC o evitar la franja del cambio |
| **`application_name`** | Identificar el trabajo en `pg_stat_activity` y en los registros | `SET application_name = 'job:purga_sesiones'` |
| **Ventanas** | No coincidir con las copias, la carga punta ni otros trabajos pesados | Calendario de trabajos documentado |

### 2.4. Trabajos y alta disponibilidad

| Mecanismo | Comportamiento tras una conmutación |
| --- | --- |
| `pg_cron` | Los trabajos están en la base (se replican); el nuevo primario los ejecuta automáticamente |
| `cron`/`systemd` en el servidor del primario | Siguen ejecutándose en el servidor antiguo (que ya no es primario) y **no** en el nuevo, salvo que se configuren en todos los nodos con una comprobación de rol |
| Comprobación de rol en *scripts* | `SELECT pg_is_in_recovery()`: si es `true`, el *script* termina sin hacer nada |
| Orquestador externo | Se conecta a la dirección del primario (IP virtual, DNS, `target_session_attrs=read-write`) |

---

## 3. Arquitectura y componentes

### 3.1. Arquitectura de `pg_cron`

```text
postmaster
  └─ pg_cron scheduler (trabajador en segundo plano, conectado a cron.database_name)
        ├─ lee cron.job cada minuto (y al cambiar la tabla)
        ├─ decide qué trabajos tocan en este minuto
        ├─ lanza cada trabajo:
        │     ├─ como conexión libpq al servidor (por defecto)  ──► sesión normal del usuario del trabajo
        │     └─ o como trabajador en segundo plano (cron.use_background_workers = on)
        └─ registra inicio, fin, estado y mensaje en cron.job_run_details
```

| Parámetro | Efecto |
| --- | --- |
| `cron.database_name` | Base de los metadatos |
| `cron.max_running_jobs` | Trabajos simultáneos |
| `cron.use_background_workers` | Conexiones libpq o trabajadores en segundo plano |
| `cron.host` | Servidor al que conectarse en modo libpq (por defecto, el local; un *socket* evita la autenticación por contraseña con `peer`/`trust` local) |
| `cron.log_run`, `cron.log_statement` | Registro de ejecuciones en la tabla y en el registro del servidor |
| `cron.timezone` | Zona horaria del calendario (versiones recientes) |

`cron.job_run_details` **crece indefinidamente**: necesita su propio trabajo de purga.

### 3.2. Temporizadores de `systemd`

| Unidad | Contenido |
| --- | --- |
| `.service` | Qué se ejecuta: usuario, entorno, comando, `TimeoutStartSec`/`RuntimeMaxSec`, límites de recursos |
| `.timer` | Cuándo: `OnCalendar=` (calendario), `Persistent=true` (si el servidor estaba apagado a la hora prevista, se ejecuta al arrancar), `RandomizedDelaySec=` (dispersión) |
| Consulta | `systemctl list-timers`, `journalctl -u nombre.service` |
| Fallos | `OnFailure=` permite lanzar una unidad de notificación |

---

## 4. Funcionamiento interno

### 4.1. Exclusión mutua con bloqueos de asesoramiento

```sql
-- Al inicio de un trabajo
SELECT pg_try_advisory_lock(hashtext('job:refresco_resumen_ventas')) AS obtenido;
-- Si devuelve false, otra ejecución está en curso: terminar sin hacer nada
-- Al final (o al desconectar, se libera automáticamente)
SELECT pg_advisory_unlock(hashtext('job:refresco_resumen_ventas'));
```

El bloqueo de sesión se libera automáticamente al desconectar, lo que evita bloqueos huérfanos si el trabajo falla. Los bloqueos de asesoramiento son **por servidor**: no protegen frente a ejecuciones en dos servidores distintos (por ejemplo, el antiguo y el nuevo primario).

### 4.2. Purga por lotes en un procedimiento

```sql
CREATE OR REPLACE PROCEDURE app.purgar_sesiones_caducadas(p_lote int DEFAULT 10000)
LANGUAGE plpgsql AS $$
DECLARE
  v_borradas int;
BEGIN
  LOOP
    DELETE FROM app.sesiones_web
    WHERE  ctid IN (SELECT ctid FROM app.sesiones_web
                    WHERE caduca < now() - interval '7 days' LIMIT p_lote);
    GET DIAGNOSTICS v_borradas = ROW_COUNT;
    COMMIT;                                   -- libera bloqueos y permite a vacuum avanzar
    EXIT WHEN v_borradas < p_lote;
    PERFORM pg_sleep(0.1);                    -- cede recursos a la carga normal
  END LOOP;
END $$;
```

Un procedimiento con `COMMIT` debe invocarse con `CALL` **fuera** de un bloque de transacción explícito: `pg_cron` ejecuta cada comando en su propia transacción, lo que lo permite.

---

## 5. Conceptos técnicos importantes

### 5.1. Monitoreo de trabajos

| Señal | Fuente |
| --- | --- |
| Ejecuciones fallidas | `cron.job_run_details.status = 'failed'`, código de salida en `systemd`/`cron` |
| **Ausencia** de ejecuciones exitosas | Última ejecución correcta de cada trabajo frente a su periodicidad |
| Duración creciente | Comparación de `end_time - start_time` en el tiempo |
| Trabajos en curso | `status = 'running'`, `pg_stat_activity` con `application_name` |
| Trabajos solapados o en cola | Ejecuciones omitidas (`pg_cron` no lanza un trabajo que sigue en curso) |
| Efecto en la carga | Correlación con `pg_stat_statements`, E/S y bloqueos en su ventana |

### 5.2. Trabajos en PostgreSQL frente a Oracle

| Aspecto | PostgreSQL | Oracle |
| --- | --- | --- |
| Planificador nativo | **No** | **Scheduler** (`DBMS_SCHEDULER`) |
| Opción integrada más usada | Extensión `pg_cron` | `DBMS_SCHEDULER` (y el antiguo `DBMS_JOB`) |
| Tipos de trabajo | SQL (`pg_cron`); SO con herramientas externas | PL/SQL, procedimientos, ejecutables del SO, cadenas, trabajos remotos |
| Ventanas y recursos | No | Ventanas, grupos de ventanas, integración con Resource Manager |
| Cadenas y dependencias | pg_timetable, orquestadores | *Chains* |
| Eventos | No | Trabajos activados por eventos (colas, archivos) |
| Mantenimiento automático | Autovacuum (proceso propio) | Tareas automáticas de mantenimiento en ventanas (estadísticas, asesores) |
| Historial | `cron.job_run_details` | `DBA_SCHEDULER_JOB_RUN_DETAILS`, `DBA_SCHEDULER_JOB_LOG` |

---

## 6. Ejemplos ilustrativos

### 6.1. Instalar y programar con `pg_cron`

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements,pg_cron'
cron.database_name = 'postgres'
cron.timezone = 'UTC'
```

```sql
-- En la base postgres, tras reiniciar
CREATE EXTENSION pg_cron;

-- Purga nocturna en la base de la aplicación, como el usuario propietario
SELECT cron.schedule_in_database('purga_sesiones', '15 3 * * *',
       $$CALL app.purgar_sesiones_caducadas()$$, 'erp', 'app_owner');

-- Refresco cada 10 minutos de una vista materializada
SELECT cron.schedule_in_database('refresco_resumen', '*/10 * * * *',
       $$REFRESH MATERIALIZED VIEW CONCURRENTLY app.resumen_ventas$$, 'erp', 'app_owner');

-- Purga del propio historial de pg_cron
SELECT cron.schedule('purga_historial_cron', '0 4 * * 0',
       $$DELETE FROM cron.job_run_details WHERE end_time < now() - interval '30 days'$$);
```

### 6.2. Consultar trabajos y ejecuciones

```sql
SELECT jobid, jobname, schedule, database, username, active FROM cron.job ORDER BY jobid;

SELECT j.jobname, d.status, d.start_time, d.end_time - d.start_time AS duracion,
       LEFT(d.return_message, 80) AS mensaje
FROM   cron.job_run_details d JOIN cron.job j USING (jobid)
WHERE  d.start_time > now() - interval '1 day'
ORDER  BY d.start_time DESC;
```

### 6.3. Alertar sobre trabajos sin ejecución correcta reciente

```sql
SELECT j.jobname, j.schedule, MAX(d.end_time) FILTER (WHERE d.status = 'succeeded') AS ultima_correcta
FROM   cron.job j LEFT JOIN cron.job_run_details d USING (jobid)
WHERE  j.active
GROUP  BY j.jobname, j.schedule
HAVING MAX(d.end_time) FILTER (WHERE d.status = 'succeeded') IS NULL
    OR MAX(d.end_time) FILTER (WHERE d.status = 'succeeded') < now() - interval '26 hours';   -- para trabajos diarios
```

### 6.4. Gestión de particiones programada

```sql
CREATE OR REPLACE PROCEDURE app.mantener_particiones_eventos()
LANGUAGE plpgsql AS $$
DECLARE
  v_mes date;
BEGIN
  -- Crear las particiones de los próximos 3 meses (idempotente)
  FOR i IN 0..3 LOOP
    v_mes := date_trunc('month', now() + make_interval(months => i));
    EXECUTE format('CREATE TABLE IF NOT EXISTS app.eventos_%s PARTITION OF app.eventos
                    FOR VALUES FROM (%L) TO (%L)',
                   to_char(v_mes, 'YYYYMM'), v_mes, v_mes + interval '1 month');
  END LOOP;
  -- Desconectar y eliminar las de más de 13 meses (ver retención acordada)
  -- ...
END $$;

SELECT cron.schedule_in_database('particiones_eventos', '0 2 1 * *',
       $$CALL app.mantener_particiones_eventos()$$, 'erp', 'app_owner');
```

### 6.5. Temporizador de `systemd` para una tarea del SO

```ini
# /etc/systemd/system/pg-verificar-copias.service
[Unit]
Description=Verificación de copias de PostgreSQL
After=network-online.target

[Service]
Type=oneshot
User=postgres
Environment=PGAPPNAME=job:verificar_copias
ExecStart=/opt/dba/bin/verificar_copias.sh
RuntimeMaxSec=2h
Nice=10
IOSchedulingClass=idle
```

```ini
# /etc/systemd/system/pg-verificar-copias.timer
[Unit]
Description=Verificación diaria de copias

[Timer]
OnCalendar=*-*-* 05:30:00 UTC
Persistent=true
RandomizedDelaySec=5min

[Install]
WantedBy=timers.target
```

```bash
systemctl enable --now pg-verificar-copias.timer
systemctl list-timers 'pg-*'
journalctl -u pg-verificar-copias.service --since today
```

### 6.6. *Script* de `cron` con comprobación de rol, exclusión y credenciales seguras

```bash
#!/bin/bash
# /opt/dba/bin/analizar_tablas_carga.sh — ejecutado por cron como usuario postgres
set -euo pipefail
export PGAPPNAME="job:analyze_carga"
exec 9>/var/lock/analyze_carga.lock
flock -n 9 || { echo "ya en ejecución"; exit 0; }                # exclusión mutua local

if [ "$(psql -XAtq -d erp -c 'SELECT pg_is_in_recovery()')" = "t" ]; then
  exit 0                                                          # solo en el primario
fi

psql -X -v ON_ERROR_STOP=1 -d erp <<'SQL'
SET statement_timeout = '30min';
SET lock_timeout = '10s';
ANALYZE app.carga_diaria;
ANALYZE app.carga_diaria_detalle;
SQL
```

```text
# crontab -u postgres -l
30 6 * * * /opt/dba/bin/analizar_tablas_carga.sh >> /var/log/dba/analyze_carga.log 2>&1
```

La conexión local usa autenticación `peer` (sin contraseña en el *script*); para conexiones remotas se usaría `.pgpass` con permisos `0600`.

---

## 7. Enfoque profesional DBA

- **Elegir el mecanismo** adecuado por tipo de tarea: `pg_cron` para SQL de la base, `systemd`/`cron` u orquestadores para tareas del SO y entre sistemas.
- **Diseñar trabajos robustos**: idempotentes, con exclusión mutua, tiempos máximos, procesamiento por lotes, `application_name` y registro.
- **Monitorear** fallos, duraciones y, sobre todo, la **ausencia** de ejecuciones correctas.
- **Integrar los trabajos con la alta disponibilidad**: que se ejecuten solo en el primario y sigan al primario tras una conmutación.
- **Gestionar las credenciales** sin contraseñas en *scripts* ni en `crontab`.
- **Mantener un calendario** de trabajos documentado, coordinado con copias, cargas y ventanas de mantenimiento.
- **Purgar los historiales** de los propios planificadores.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Trabajo no idempotente repetido | Datos duplicados o inconsistentes | Diseño idempotente |
| Ejecuciones solapadas | Bloqueos, deadlocks, trabajo duplicado | Bloqueos de asesoramiento, `flock`, temporizadores |
| Purga masiva en una sola transacción | Bloqueos largos, WAL y filas muertas, retraso de réplicas | Lotes o eliminación de particiones |
| `cron` solo en el servidor del primario | Trabajos que dejan de ejecutarse tras una conmutación | `pg_cron` o configuración en todos los nodos con comprobación de rol |
| Fallos sin alerta | Problemas latentes durante meses | Alertas por fallo y por ausencia |
| Contraseñas en `crontab` o *scripts* | Exposición de credenciales | `peer`, `.pgpass`, certificados |
| `cron.job_run_details` sin purga | Tabla creciente | Trabajo de purga |
| Zona horaria no considerada | Ejecuciones a horas inesperadas, dobles o perdidas en el cambio de hora | UTC y documentación |
| Trabajos pesados en hora punta | Degradación del servicio | Ventanas acordadas |
| Trabajos sin tiempo máximo | Ejecuciones colgadas que bloquean las siguientes | `statement_timeout`, `RuntimeMaxSec` |

---

## 9. Resumen conceptual

- PostgreSQL **no tiene planificador nativo**: los trabajos se programan con **`cron`** o **temporizadores de `systemd`**, con la extensión **`pg_cron`**, con **pgAgent** o **pg_timetable**, o con **orquestadores externos**.
- **`pg_cron`** se ejecuta como trabajador en segundo plano, programa SQL con sintaxis de `cron` (`cron.schedule`, `cron.schedule_in_database`), guarda las definiciones en `cron.job` y el historial en **`cron.job_run_details`**, no solapa ejecuciones de un mismo trabajo y solo actúa en el primario.
- Un trabajo robusto es **idempotente**, aplica **exclusión mutua** (`pg_try_advisory_lock`, `flock`), tiene **tiempos máximos**, procesa **por lotes**, se identifica con `application_name`, **registra** su resultado y se **monitorea** (incluida la ausencia de ejecuciones).
- En **alta disponibilidad**, los trabajos deben ejecutarse solo en el primario (`pg_is_in_recovery()`) y seguirlo tras una conmutación.
- Las credenciales se gestionan con autenticación `peer`, `.pgpass` o certificados, nunca en los *scripts*.
- Oracle ofrece un planificador integrado (**Scheduler**) con ventanas, cadenas y trabajos del SO, que se estudia en la Semana 23.

---

## Referencias y documentación oficial

- [pg_cron — repositorio y documentación (Citus Data)](https://github.com/citusdata/pg_cron)
- [PostgreSQL 17 — Background Worker Processes](https://www.postgresql.org/docs/17/bgworker.html)
- [PostgreSQL 17 — Advisory Lock Functions](https://www.postgresql.org/docs/17/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
- [PostgreSQL 17 — CREATE PROCEDURE y control de transacciones](https://www.postgresql.org/docs/17/plpgsql-transactions.html)
- [PostgreSQL 17 — The Password File (`.pgpass`)](https://www.postgresql.org/docs/17/libpq-pgpass.html)
- [pgAgent — documentación de pgAdmin](https://www.pgadmin.org/docs/pgadmin4/latest/pgagent.html)
- [pg_timetable — documentación](https://pg-timetable.readthedocs.io/)
- [systemd.timer — página del manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)

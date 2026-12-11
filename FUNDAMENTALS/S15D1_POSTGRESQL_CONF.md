# `postgresql.conf` y el sistema de configuración

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia el **sistema de configuración** de PostgreSQL (conocido internamente como **GUC**, *Grand Unified Configuration*): la **sintaxis** de `postgresql.conf` (valores, tipos, unidades, comentarios, directivas `include`), las **fuentes** de un parámetro y su **orden de precedencia** (valores por defecto, archivos, línea de comandos, base de datos, rol, conexión, sesión, transacción, función), `postgresql.auto.conf` y **`ALTER SYSTEM`** (y su desactivación con `allow_alter_system` en la 17), la vista **`pg_settings`** y sus columnas, los **privilegios** sobre parámetros (`GRANT SET`/`ALTER SYSTEM ON PARAMETER`, 15+), los **parámetros propios** de extensiones y aplicaciones, la **organización** del archivo en entornos profesionales (fragmentos en `conf.d`, control de versiones, gestión de configuración) y el **diagnóstico** de la configuración efectiva. Los **contextos** de los parámetros, la recarga y el reinicio se estudiaron en [S14D4](S14D4_PG_CTL_SYSTEMD.md) (sección 2.3) y la ubicación de los archivos en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md) (sección 2.8). Los parámetros concretos se estudian por áreas en los días siguientes: memoria ([S15D2](S15D2_MEMORIA.md)), conexiones ([S15D3](S15D3_CONEXIONES.md)), registros ([S15D4](S15D4_LOGS.md)) y el resto de parámetros del servidor ([S15D5](S15D5_PARAMETROS_SERVIDOR.md)); el Día 6 aplica todo ello a un ajuste inicial. Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

PostgreSQL tiene más de 350 parámetros de configuración que controlan la memoria, las conexiones, el registro de transacciones, el optimizador, los registros, la seguridad, la replicación y el comportamiento por defecto de las sesiones. Sus valores por defecto están pensados para que el servidor **arranque en cualquier máquina**, incluso muy pequeña, no para que rinda bien en un servidor de producción: `shared_buffers` es de 128 MB aunque el servidor tenga 256 GB de memoria.

Configurar PostgreSQL no consiste solo en conocer parámetros, sino en entender el **sistema** que los gestiona:

- Un mismo parámetro puede fijarse en **muchos lugares** (archivo, `ALTER SYSTEM`, base de datos, rol, sesión, función), y hay que saber **cuál prevalece** y **de dónde viene** el valor efectivo.
- Cada parámetro tiene un **contexto** que determina si se aplica con una recarga, con un reinicio o por sesión.
- `ALTER SYSTEM` escribe en un archivo distinto de `postgresql.conf` que **prevalece** sobre él, lo que causa confusión si no se conoce.
- En organizaciones con muchos servidores, la configuración debe gestionarse como **código**: versionada, revisada y aplicada de forma reproducible.

---

## 2. Fundamentos y conceptos

### 2.1. Sintaxis de `postgresql.conf`

```ini
# Comentario: desde '#' hasta el final de la línea
shared_buffers = 8GB                 # una asignación por línea; el '=' es opcional
work_mem = '64MB'                    # las comillas son opcionales salvo con espacios o caracteres especiales
log_line_prefix = '%m [%p] %q%u@%d ' # texto con espacios: entre comillas simples
search_path = '"$user", public'      # comillas dentro de un valor
listen_addresses = '*'
```

| Aspecto | Regla |
| --- | --- |
| Nombres | No distinguen mayúsculas de minúsculas |
| Repeticiones | Si un parámetro aparece varias veces, **gana la última** aparición (incluidos los archivos incluidos) |
| Líneas comentadas | Un parámetro comentado (o eliminado) vuelve a su **valor por defecto** al recargar (si su contexto lo permite) |
| Espacios en blanco | Ignorados alrededor de nombre y valor |

### 2.2. Tipos de parámetros

| Tipo | Valores | Ejemplo |
| --- | --- | --- |
| **Booleano** | `on`/`off`, `true`/`false`, `yes`/`no`, `1`/`0` (y prefijos inequívocos) | `fsync = on` |
| **Entero** | Número, opcionalmente con **unidad** | `max_connections = 200` |
| **Real** | Número decimal | `random_page_cost = 1.1` |
| **Cadena** | Texto | `log_directory = 'log'` |
| **Enumerado** | Uno de un conjunto de valores | `wal_level = replica` |

### 2.3. Unidades

Los parámetros de **memoria** y de **tiempo** tienen una **unidad base** (`pg_settings.unit`) y aceptan unidades explícitas:

| Magnitud | Unidades aceptadas | Observación |
| --- | --- | --- |
| Memoria | `B`, `kB`, `MB`, `GB`, `TB` (múltiplos de 1024) | Distinguen mayúsculas: `MB`, no `mb` |
| Tiempo | `us`, `ms`, `s`, `min`, `h`, `d` | — |

Un valor **sin unidad** se interpreta en la **unidad base** del parámetro, que no siempre es la intuitiva:

| Parámetro | Unidad base | `valor = 1000` significa |
| --- | --- | --- |
| `shared_buffers` | Páginas de 8 kB | 8 000 kB (≈ 7,8 MB) |
| `work_mem` | kB | 1 000 kB |
| `effective_cache_size` | Páginas de 8 kB | ≈ 7,8 MB |
| `statement_timeout` | ms | 1 segundo |
| `checkpoint_timeout` | s | 1 000 s |
| `log_rotation_age` | min | 1 000 min |

Por eso conviene **escribir siempre la unidad** (`shared_buffers = 8GB`, `statement_timeout = '30s'`).

### 2.4. Directivas de inclusión

| Directiva | Comportamiento |
| --- | --- |
| `include 'archivo'` | Incluye otro archivo (ruta relativa al archivo que lo incluye); error si no existe |
| `include_if_exists 'archivo'` | Igual, sin error si no existe |
| **`include_dir 'directorio'`** | Incluye todos los archivos `.conf` del directorio en **orden alfabético** (ignorando los que empiezan por `.`) |

Las inclusiones permiten **modularizar** la configuración: un archivo base común a todos los servidores y fragmentos específicos por función, entorno o servidor (sección 5.2). `pg_hba.conf` y `pg_ident.conf` admiten también inclusiones desde la versión 16.

### 2.5. Fuentes y precedencia

Un parámetro puede recibir valor de varias **fuentes**. De menor a mayor prioridad:

| Orden | Fuente | Ámbito | `pg_settings.source` |
| --- | --- | --- | --- |
| 1 | Valor por defecto compilado | Servidor | `default` |
| 2 | Variables de entorno del *postmaster* (pocos parámetros) | Servidor | `environment variable` |
| 3 | **`postgresql.conf`** (y sus inclusiones) | Servidor | `configuration file` |
| 4 | **`postgresql.auto.conf`** (`ALTER SYSTEM`) | Servidor | `configuration file` (con `sourcefile` = `postgresql.auto.conf`) |
| 5 | Línea de comandos del *postmaster* (`postgres -c`, `pg_ctl -o`) | Servidor | `command line` |
| 6 | `ALTER DATABASE ... SET` | Sesiones de esa base | `database` |
| 7 | `ALTER ROLE ... SET` | Sesiones de ese rol | `user` |
| 8 | `ALTER ROLE ... IN DATABASE ... SET` | Sesiones de ese rol en esa base | `database user` |
| 9 | Opciones de la conexión del cliente (`options` en la cadena de conexión, `PGOPTIONS`) | Sesión | `client` |
| 10 | **`SET`** en la sesión | Sesión | `session` |
| 11 | **`SET LOCAL`** / `set_config(..., true)` | Transacción | `session` (temporal) |
| 12 | **Cláusula `SET` de una función** | Durante la ejecución de la función | — |

Reglas complementarias:

- Los niveles 6 a 12 solo pueden cambiar parámetros cuyo **contexto** lo permita ([S14D4](S14D4_PG_CTL_SYSTEMD.md), sección 2.3): `ALTER ROLE ... SET shared_buffers` no tiene efecto, porque `shared_buffers` es de contexto `postmaster`.
- Los valores de base, rol y combinación se aplican **al iniciar la sesión**; los cambios posteriores afectan a las sesiones nuevas.
- `RESET parametro` devuelve el parámetro de la sesión a su valor **de inicio de sesión** (`reset_val`), no al valor por defecto compilado.

### 2.6. `ALTER SYSTEM` y `postgresql.auto.conf`

`ALTER SYSTEM SET parametro = valor` escribe el valor en **`postgresql.auto.conf`** (en el directorio de datos), que se lee **después** de `postgresql.conf` y, por tanto, **prevalece** sobre él.

| Aspecto | Detalle |
| --- | --- |
| Quién | Superusuarios o roles con privilegio `ALTER SYSTEM` sobre el parámetro (15+) |
| Efecto inmediato | Ninguno: hay que **recargar** (o reiniciar, según el contexto) |
| `ALTER SYSTEM RESET parametro` / `RESET ALL` | Elimina la entrada del archivo |
| Validación | Rechaza valores inválidos al escribir (mejor que editar un archivo a mano) |
| Edición manual de `postgresql.auto.conf` | Desaconsejada (se sobrescribe al usar `ALTER SYSTEM`) |
| **`allow_alter_system`** (17+) | Con `off` en `postgresql.conf`, `ALTER SYSTEM` queda desactivado: útil cuando la configuración la gestiona una herramienta externa y no se quiere que cambios hechos desde SQL la contradigan (no es un control de seguridad frente a superusuarios) |

El riesgo clásico: un DBA cambia un valor en `postgresql.conf`, recarga y el cambio "no se aplica" porque otro valor del mismo parámetro está en `postgresql.auto.conf`. `pg_settings.sourcefile` y `pg_file_settings` revelan el origen.

### 2.7. Privilegios sobre parámetros (15+)

Desde PostgreSQL 15, se puede permitir a roles no superusuarios modificar parámetros concretos:

```sql
GRANT SET ON PARAMETER log_min_duration_statement TO dba_soporte;      -- SET de un parámetro de contexto superuser
GRANT ALTER SYSTEM ON PARAMETER work_mem, maintenance_work_mem TO dba_soporte;
```

Los privilegios se registran en `pg_parameter_acl`. Permiten delegar tareas operativas sin conceder el atributo de superusuario.

### 2.8. Parámetros propios

Los nombres con un **punto** (`clase.nombre`) son parámetros **personalizados** (*custom options*):

| Uso | Ejemplo |
| --- | --- |
| Parámetros de extensiones | `pg_stat_statements.max`, `auto_explain.log_min_duration`, `pgaudit.log` |
| Variables de aplicación | `app.usuario`, `app.tenant_id` (con `set_config`/`current_setting`; [S12D1](S12D1_PLPGSQL_AVANZADO.md), sección 2.6) |

Antes de que la extensión se cargue, PostgreSQL acepta el valor como marcador de posición (*placeholder*); al cargarse la extensión, lo valida (y advierte si el nombre no corresponde a ningún parámetro de la extensión).

---

## 3. Arquitectura y componentes

### 3.1. La vista `pg_settings`

`pg_settings` muestra **todos** los parámetros con su valor **efectivo en la sesión** y sus metadatos:

| Columna | Significado |
| --- | --- |
| `name`, `setting`, `unit` | Nombre, valor (en la unidad base) y unidad |
| `category`, `short_desc`, `extra_desc` | Categoría y descripción |
| **`context`** | Cuándo se puede cambiar (`internal`, `postmaster`, `sighup`, `superuser-backend`, `backend`, `superuser`, `user`) |
| `vartype`, `min_val`, `max_val`, `enumvals` | Tipo y valores admitidos |
| **`source`** | De dónde viene el valor actual (sección 2.5) |
| **`sourcefile`**, `sourceline` | Archivo y línea si viene de un archivo (visibles para superusuarios y `pg_read_all_settings`) |
| `boot_val` | Valor por defecto compilado |
| `reset_val` | Valor al que volvería `RESET` en la sesión |
| **`pending_restart`** | El archivo tiene un valor distinto que requiere reinicio |

`SHOW parametro` y `current_setting('parametro')` devuelven el valor efectivo con unidades legibles.

### 3.2. Otras vistas y herramientas

| Elemento | Uso |
| --- | --- |
| **`pg_file_settings`** | Contenido **leído de los archivos** (todas las apariciones, con archivo y línea), si se **aplicaría** (`applied`) y **errores** (`error`): la herramienta para validar los archivos antes de recargar |
| `pg_db_role_setting` | Valores fijados con `ALTER DATABASE`/`ALTER ROLE` |
| `pg_parameter_acl` | Privilegios sobre parámetros (15+) |
| `postgres -C parametro -D PGDATA` | Valor que tomaría un parámetro con el servidor detenido (incluidos los calculados, como `shared_memory_size_in_huge_pages`) |
| `pg_settings_get_flags()` (15+) | Indicadores internos de un parámetro |
| Archivo de ejemplo `postgresql.conf.sample` | Lista comentada de los parámetros de la versión (en `share/`) |

### 3.3. Funcionamiento interno del sistema GUC

1. Al arrancar, el *postmaster* inicializa todos los parámetros con sus valores por defecto compilados.
2. Lee `postgresql.conf` (siguiendo las inclusiones) y después `postgresql.auto.conf`, y aplica la línea de comandos.
3. Cada proceso de servidor hereda esos valores al crearse.
4. Al iniciar una sesión, se aplican los valores de `pg_db_role_setting` (base, rol, combinación) y las opciones de la conexión.
5. Durante la sesión, `SET`, `SET LOCAL` y las cláusulas `SET` de las funciones apilan cambios temporales que se deshacen al terminar la transacción o la función (y también si la transacción se revierte, en el caso de `SET` dentro de ella).
6. Al recibir `SIGHUP`, todos los procesos releen los archivos y aplican los cambios permitidos por el contexto; los valores fijados por sesión **prevalecen** sobre los nuevos valores del archivo en esa sesión.

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre al editar y recargar

| Escenario | Resultado |
| --- | --- |
| Cambio de un parámetro `sighup` en `postgresql.conf` + recarga | Se aplica en todos los procesos (salvo sesiones que lo fijaron con `SET`) |
| Cambio de un parámetro `postmaster` + recarga | No se aplica; `pending_restart = true`; mensaje en el log |
| Error de sintaxis en un archivo + recarga | Se ignora **todo el archivo erróneo** (se mantiene la configuración anterior) y se registra el error; `pg_file_settings.error` lo muestra |
| Valor inválido de un parámetro + recarga | Ese parámetro conserva su valor anterior; mensaje en el log |
| Error de sintaxis + **reinicio** | El servidor **no arranca** |
| Parámetro comentado + recarga | Vuelve al valor por defecto (si el contexto lo permite) |

### 4.2. Diagnosticar "¿por qué este parámetro tiene este valor?"

1. `SHOW parametro` → valor efectivo en mi sesión.
2. `SELECT source, sourcefile, sourceline, reset_val, boot_val, pending_restart FROM pg_settings WHERE name = ...` → origen.
3. Si el origen es un archivo: `SELECT * FROM pg_file_settings WHERE name = ...` → todas las apariciones y cuál se aplica (la última).
4. Si el origen es `database`/`user`: `pg_db_role_setting` (`\drds` en `psql`).
5. Si es `session` o `client`: la propia sesión o la cadena de conexión de la aplicación lo fijaron.

---

## 5. Conceptos técnicos importantes

### 5.1. Categorías de parámetros

| Categoría (`pg_settings.category`) | Documento |
| --- | --- |
| File Locations | [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md) |
| Connections and Authentication | [S15D3](S15D3_CONEXIONES.md) |
| Resource Usage (memoria, disco, E/S, procesos) | [S15D2](S15D2_MEMORIA.md), [S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Write-Ahead Log, Replication | [S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Query Tuning | [S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Reporting and Logging | [S15D4](S15D4_LOGS.md) |
| Statistics (monitoreo) | [S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Autovacuum | [S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Client Connection Defaults | [S15D5](S15D5_PARAMETROS_SERVIDOR.md) |
| Lock Management, Error Handling, Preset Options, Developer Options | Según necesidad |

### 5.2. Organización profesional de la configuración

| Práctica | Descripción |
| --- | --- |
| **Archivo principal mínimo** | `postgresql.conf` contiene solo valores comunes y una directiva `include_dir 'conf.d'` al final |
| **Fragmentos por responsabilidad** | `conf.d/10-base.conf`, `20-memoria.conf`, `30-wal.conf`, `40-logs.conf`, `50-replicacion.conf`, `90-servidor.conf`: el orden alfabético determina la precedencia |
| **Control de versiones** | Los archivos de configuración en un repositorio, con cambios revisados |
| **Gestión de configuración** | Ansible, Salt, Puppet o el gestor de alta disponibilidad (Patroni gestiona la configuración de todo el clúster de alta disponibilidad) aplican los archivos y recargan |
| **Política sobre `ALTER SYSTEM`** | O bien se usa como mecanismo oficial, o bien se desactiva (`allow_alter_system = off`, 17+) para que no contradiga la gestión de configuración |
| Valores por rol y base | Documentados como parte de la configuración (por ejemplo, `statement_timeout` del rol de informes) |
| Registro de cambios | Fecha, motivo, valor anterior y medición del efecto |
| Comentarios | Explicar **por qué** se fijó cada valor no por defecto |

### 5.3. Parámetros por rol, base y función: usos habituales

| Necesidad | Mecanismo |
| --- | --- |
| Tiempo máximo para las consultas de informes | `ALTER ROLE informes SET statement_timeout = '15min'` |
| Más memoria para un proceso por lotes | `ALTER ROLE etl SET work_mem = '512MB'` (o `SET LOCAL` en la transacción) |
| `search_path` de una aplicación | `ALTER ROLE app SET search_path = app, public` |
| Registro detallado de un usuario concreto | `ALTER ROLE sospechoso SET log_statement = 'all'` (requiere privilegio) |
| Parámetros fijos para una función | `CREATE FUNCTION ... SET search_path = ... SET work_mem = ...` |
| Valores por defecto de una base de datos | `ALTER DATABASE dw SET default_statistics_target = 500` |

### 5.4. Errores frecuentes

| Error | Consecuencia |
| --- | --- |
| Valores sin unidad | Valores 8 o 1 000 veces distintos de lo previsto |
| Mismo parámetro en `postgresql.conf` y en `postgresql.auto.conf` | El de `auto.conf` prevalece; confusión |
| Parámetro repetido en varios fragmentos | Gana el último leído; difícil de detectar sin `pg_file_settings` |
| Copiar una configuración de otro servidor sin adaptar | Memoria o conexiones inadecuadas para el nuevo hardware |
| Cambiar parámetros globales para resolver un problema de una consulta | Efectos sobre todas las demás |
| Reiniciar sin validar el archivo | El servidor no arranca |
| Fijar parámetros por rol con contexto `postmaster` | Sin efecto |

---

## 6. Ejemplos ilustrativos

### 6.1. `postgresql.conf` modular

```ini
# /pgdata/17/main/postgresql.conf — gestionado por Ansible; no editar a mano
# Valores comunes a todos los servidores PostgreSQL 17 de la organización

listen_addresses = '*'
port = 5432
cluster_name = 'erp-prod'

# Fragmentos por responsabilidad (orden alfabético)
include_dir 'conf.d'
```

```text
/pgdata/17/main/conf.d/
├── 10-conexiones.conf
├── 20-memoria.conf
├── 30-wal-checkpoints.conf
├── 40-logs.conf
├── 50-autovacuum.conf
├── 60-optimizador.conf
└── 90-especifico-servidor.conf     ← ajustes propios de este servidor, al final para prevalecer
```

### 6.2. Origen de un parámetro

```sql
SELECT name, setting, unit, context, source, sourcefile, sourceline, boot_val, reset_val, pending_restart
FROM   pg_settings
WHERE  name IN ('shared_buffers', 'work_mem', 'max_connections', 'statement_timeout');
```

```text
       name        | setting | unit | context    | source             | sourcefile                                   | sourceline | boot_val | pending_restart
-------------------+---------+------+------------+--------------------+----------------------------------------------+------------+----------+----------------
 max_connections   | 300     |      | postmaster | configuration file | /pgdata/17/main/conf.d/10-conexiones.conf     |          4 | 100      | f
 shared_buffers    | 1048576 | 8kB  | postmaster | configuration file | /pgdata/17/main/postgresql.auto.conf          |          3 | 16384    | f
 statement_timeout | 900000  | ms   | user       | user               |                                              |            | 0        | f
 work_mem          | 65536   | kB   | user       | configuration file | /pgdata/17/main/conf.d/20-memoria.conf        |          2 | 4096     | f
```

Resultado ilustrativo: `shared_buffers` (1 048 576 páginas de 8 kB = 8 GB) viene de `postgresql.auto.conf` (alguien usó `ALTER SYSTEM`), y `statement_timeout` está fijado para el rol de esta sesión.

### 6.3. Validar los archivos antes de recargar

```sql
SELECT sourcefile, sourceline, seqno, name, setting, applied, error
FROM   pg_file_settings
WHERE  name = 'work_mem' OR error IS NOT NULL
ORDER  BY seqno;
```

```text
               sourcefile               | sourceline | seqno |   name   | setting | applied |            error
----------------------------------------+------------+-------+----------+---------+---------+------------------------------
 /pgdata/17/main/conf.d/20-memoria.conf |          2 |    14 | work_mem | 64MB    | f       |
 /pgdata/17/main/conf.d/90-esp.conf     |          7 |    41 | work_mem | 128MB   | t       |
 /pgdata/17/main/conf.d/40-logs.conf    |         12 |    27 | log_line_prefix |  | f    | setting could not be applied
```

`work_mem` aparece dos veces y se aplicaría la segunda; hay un error en `40-logs.conf` que debe corregirse antes de recargar.

### 6.4. `ALTER SYSTEM` y su efecto

```sql
ALTER SYSTEM SET max_wal_size = '8GB';           -- escribe en postgresql.auto.conf
SELECT pg_reload_conf();                         -- sighup: se aplica con la recarga
SHOW max_wal_size;                                -- 8GB

ALTER SYSTEM RESET max_wal_size;                  -- elimina la entrada de postgresql.auto.conf
SELECT pg_reload_conf();
```

```text
# /pgdata/17/main/postgresql.auto.conf
# Do not edit this file manually!
# It will be overwritten by the ALTER SYSTEM command.
shared_buffers = '8GB'
max_wal_size = '8GB'
```

### 6.5. Parámetros por base, rol y combinación

```sql
ALTER DATABASE dw SET work_mem = '256MB';
ALTER ROLE app_web SET statement_timeout = '5s';
ALTER ROLE analista IN DATABASE dw SET statement_timeout = '30min';

-- Listado (equivalente a \drds en psql)
SELECT coalesce(d.datname, '(todas)') AS base, coalesce(r.rolname, '(todos)') AS rol, s.setconfig
FROM   pg_db_role_setting s
LEFT   JOIN pg_database d ON d.oid = s.setdatabase
LEFT   JOIN pg_roles    r ON r.oid = s.setrole;
```

### 6.6. Ámbito de sesión, transacción y función

```sql
SET work_mem = '256MB';                      -- hasta el final de la sesión (o RESET)
BEGIN;
SET LOCAL statement_timeout = '2min';        -- solo esta transacción
-- ...
COMMIT;                                      -- statement_timeout vuelve a su valor anterior

CREATE FUNCTION informes.cierre_mensual() RETURNS void
LANGUAGE plpgsql
SET work_mem = '1GB'                         -- solo durante la ejecución de la función
SET search_path = informes, pg_temp
AS $$ BEGIN /* ... */ END $$;
```

### 6.7. Opciones desde la cadena de conexión

```text
postgresql://app_lote@db-erp:5432/erp?options=-c%20statement_timeout%3D0%20-c%20work_mem%3D256MB
PGOPTIONS='-c statement_timeout=0' psql -d erp
```

Útil para procesos concretos; con *poolers* en modo transacción, las opciones de arranque pueden no propagarse (PgBouncer solo admite algunas, como `search_path` mediante configuración propia) ([S15D3](S15D3_CONEXIONES.md)).

### 6.8. Delegar parámetros sin superusuario (15+)

```sql
GRANT SET ON PARAMETER log_min_duration_statement, log_statement TO soporte_n2;
GRANT ALTER SYSTEM ON PARAMETER autovacuum_vacuum_cost_limit TO soporte_n2;

SELECT parname, paracl FROM pg_parameter_acl;
```

### 6.9. Desactivar `ALTER SYSTEM` cuando la gestiona otra herramienta (17+)

```ini
# conf.d/10-base.conf
allow_alter_system = off
```

```sql
ALTER SYSTEM SET work_mem = '1GB';
-- ERROR:  ALTER SYSTEM is not allowed in this environment
```

---

## 7. Enfoque profesional DBA

- **Dominar la precedencia** de las fuentes y diagnosticar siempre el origen de un valor con `pg_settings` (`source`, `sourcefile`) y `pg_file_settings`, en lugar de suponer.
- **Escribir siempre las unidades** y comentar el motivo de cada valor no por defecto.
- **Organizar la configuración** de forma modular (`include_dir`), versionada y aplicada por gestión de configuración; decidir la política sobre `ALTER SYSTEM` (mecanismo oficial o desactivado con `allow_alter_system = off`).
- **Validar antes de aplicar** (`pg_file_settings`, `postgres -C`), saber si el cambio requiere recarga o reinicio (`context`, `pending_restart`) y registrar cada cambio con su medición.
- **Usar el ámbito mínimo**: parámetros por rol, base, transacción o función en lugar de globales cuando el ajuste solo concierne a una carga.
- **Delegar con privilegios sobre parámetros** (15+) en lugar de conceder superusuario.
- **Documentar los valores por rol y base** como parte de la configuración del servidor.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Valores sin unidad | Órdenes de magnitud erróneos | Unidades explícitas |
| `ALTER SYSTEM` y archivos gestionados por herramientas | Configuración contradictoria; cambios "que no se aplican" | Política clara; `allow_alter_system = off` (17+) |
| Parámetro repetido en varios archivos | Valor efectivo inesperado | `pg_file_settings` |
| Error de sintaxis antes de un reinicio | El servidor no arranca | Validar; `postgres -C` con el servidor detenido |
| Recargar esperando cambios de contexto `postmaster` | Sin efecto | Revisar `pending_restart`; reinicio planificado |
| Ajustes globales para problemas locales | Efectos colaterales | Rol, base, transacción o función |
| Configuración copiada de otro servidor | Inadecuada para el hardware y la carga | Adaptar y medir |
| Editar `postgresql.auto.conf` a mano | Cambios perdidos | Solo `ALTER SYSTEM` |
| Configuración sin control de versiones | Imposible saber qué cambió y cuándo | Repositorio y registro de cambios |
| Parámetros de extensiones sin la extensión cargada | Valores no validados | Cargar la extensión (`shared_preload_libraries`) |

---

## 9. Resumen conceptual

- La configuración de PostgreSQL (sistema **GUC**) consta de más de 350 parámetros de tipos booleano, entero, real, cadena y enumerado; los de memoria y tiempo tienen una **unidad base** que hace imprescindible escribir las unidades.
- `postgresql.conf` admite comentarios, repeticiones (**gana la última**) e inclusiones (`include`, `include_if_exists`, **`include_dir`**), lo que permite una configuración **modular**.
- Las **fuentes** tienen un orden de precedencia: valores por defecto < `postgresql.conf` < **`postgresql.auto.conf`** < línea de comandos < base < rol < rol en base < conexión < `SET` < `SET LOCAL` < `SET` de función; solo se aplican si el **contexto** del parámetro lo permite.
- **`ALTER SYSTEM`** escribe en `postgresql.auto.conf`, que prevalece sobre `postgresql.conf` y requiere recarga o reinicio; en la 17 puede desactivarse con `allow_alter_system`.
- **`pg_settings`** muestra el valor efectivo y su origen (`source`, `sourcefile`, `reset_val`, `boot_val`, `pending_restart`); **`pg_file_settings`** muestra lo leído de los archivos y sus errores; `pg_db_role_setting`, los valores por base y rol.
- Desde la 15, los **privilegios sobre parámetros** permiten delegar `SET` y `ALTER SYSTEM` de parámetros concretos.
- Los parámetros con punto son **personalizados** (extensiones, variables de aplicación).
- La configuración profesional es **modular, versionada, gestionada por herramientas, validada antes de aplicarse, documentada y con el ámbito mínimo necesario**.

---

## Referencias y documentación oficial

- [PostgreSQL — Setting Parameters (sintaxis, unidades, inclusiones, interacción con SQL)](https://www.postgresql.org/docs/current/config-setting.html)
- [PostgreSQL — Server Configuration (índice de todos los parámetros)](https://www.postgresql.org/docs/current/runtime-config.html)
- [PostgreSQL — ALTER SYSTEM](https://www.postgresql.org/docs/current/sql-altersystem.html)
- [PostgreSQL — `pg_settings`](https://www.postgresql.org/docs/current/view-pg-settings.html)
- [PostgreSQL — `pg_file_settings`](https://www.postgresql.org/docs/current/view-pg-file-settings.html)
- [PostgreSQL — `pg_db_role_setting`](https://www.postgresql.org/docs/current/catalog-pg-db-role-setting.html) y [ALTER ROLE](https://www.postgresql.org/docs/current/sql-alterrole.html)
- [PostgreSQL — GRANT (privilegios `SET` y `ALTER SYSTEM` sobre parámetros)](https://www.postgresql.org/docs/current/sql-grant.html)
- [PostgreSQL — Customized Options](https://www.postgresql.org/docs/current/runtime-config-custom.html)
- [PostgreSQL 17 — Release Notes (`allow_alter_system`)](https://www.postgresql.org/docs/release/17.0/)
- [PostgreSQL — SET](https://www.postgresql.org/docs/current/sql-set.html), [RESET](https://www.postgresql.org/docs/current/sql-reset.html) y [SHOW](https://www.postgresql.org/docs/current/sql-show.html)
- [PostgreSQL — postgres (`-C`, `-c`)](https://www.postgresql.org/docs/current/app-postgres.html)

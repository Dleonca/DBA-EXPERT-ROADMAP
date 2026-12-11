# Clústeres de base de datos en PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia el **clúster de base de datos** (*database cluster*) de PostgreSQL: qué es, qué contiene y qué comparten sus bases de datos; los objetos **globales** frente a los objetos **de cada base**; las bases **plantilla** (`template0`, `template1`) y la base `postgres`; la **identidad** de un clúster (identificador del sistema, `cluster_name`, puerto, *socket*); el clúster como **unidad de operación** (arranque, copia física, replicación, recuperación, actualización); la decisión entre **varias bases en un clúster** y **varios clústeres en un servidor**, y cómo convivir con varios clústeres (puertos, servicios, recursos, herramientas de `postgresql-common` en Debian y unidades de `systemd` en la familia Red Hat); y la relación con conceptos de otros motores (instancia y base de datos, contenedor y bases conectables de Oracle). La instalación se estudió en [S14D1](S14D1_INSTALACION_AVANZADA.md); la creación del clúster con `initdb` se estudia en [S14D3](S14D3_INITDB.md), su arranque y parada en [S14D4](S14D4_PG_CTL_SYSTEMD.md) y su estructura de archivos en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

En PostgreSQL, la palabra **clúster** tiene un significado preciso que no coincide con su uso habitual en informática:

| Uso de "clúster" | Significado |
| --- | --- |
| **Clúster de base de datos** (*database cluster*, término de PostgreSQL) | Un conjunto de bases de datos gestionado por **una única instancia** del servidor (un proceso *postmaster*), almacenado en **un único directorio de datos** y accesible por **un único puerto** |
| Clúster de alta disponibilidad | Varios servidores que trabajan juntos (primario y réplicas gestionados por Patroni, Pacemaker...) |
| Comando `CLUSTER` | Sentencia que reordena físicamente una tabla según un índice |

Este documento trata del primer significado. Entender el clúster es imprescindible porque es la **unidad básica de administración** en PostgreSQL:

- Se **arranca y se detiene** entero.
- Su **configuración** (`postgresql.conf`, `pg_hba.conf`) y su **memoria** (`shared_buffers`) son comunes a todas sus bases.
- Tiene **un único registro de transacciones** (WAL) para todas sus bases.
- Se **copia físicamente**, se **replica** y se **recupera** a un punto en el tiempo como un todo.
- Los **roles** (usuarios) y los **tablespaces** son del clúster, no de cada base.

Muchas decisiones de arquitectura (consolidar varias aplicaciones en un servidor, separar entornos, planificar copias y réplicas) dependen de comprender qué se comparte dentro de un clúster y qué no.

---

## 2. Fundamentos y conceptos

### 2.1. Jerarquía de objetos

```text
 Servidor (sistema operativo)
  └── Clúster de base de datos  ← una instancia (postmaster), un PGDATA, un puerto, un WAL
        ├── Objetos globales: roles, tablespaces, la lista de bases de datos, parámetros del servidor
        ├── Base de datos "postgres"
        ├── Base de datos "template1"
        ├── Base de datos "template0"
        └── Base de datos "erp"
              ├── Esquema "public"
              ├── Esquema "ventas"
              │     ├── Tablas, índices, vistas, secuencias, funciones, tipos...
              └── Esquema "pg_catalog" (catálogo de esta base)
```

| Nivel | Contiene | Se aísla de |
| --- | --- | --- |
| **Clúster** | Bases de datos, roles, tablespaces, configuración | Otros clústeres (completamente) |
| **Base de datos** | Esquemas y sus objetos; su propio catálogo | Otras bases del clúster: una sesión está conectada a **una sola base** y no puede consultar objetos de otra con SQL normal (se necesitan `postgres_fdw` o `dblink`) |
| **Esquema** | Objetos con nombre | Espacio de nombres dentro de la base; las consultas pueden combinar objetos de varios esquemas |

### 2.2. Objetos globales y objetos de cada base

Algunos catálogos del sistema son **compartidos** por todas las bases del clúster y otros son **locales** de cada base:

| Catálogos compartidos (globales) | Contenido |
| --- | --- |
| `pg_database` | Las bases de datos del clúster |
| `pg_authid` (vista `pg_roles`), `pg_auth_members` | Roles y pertenencias |
| `pg_tablespace` | Tablespaces |
| `pg_shdepend`, `pg_shdescription`, `pg_shseclabel` | Dependencias, comentarios y etiquetas de objetos compartidos |
| `pg_db_role_setting` | Parámetros fijados con `ALTER ROLE ... IN DATABASE` |
| `pg_parameter_acl` | Privilegios sobre parámetros (15+) |
| `pg_replication_origin` | Orígenes de replicación lógica |

| Catálogos de cada base | Contenido |
| --- | --- |
| `pg_class`, `pg_attribute`, `pg_index`... | Tablas, columnas, índices de esa base |
| `pg_namespace` | Esquemas |
| `pg_proc`, `pg_type`, `pg_extension`... | Funciones, tipos, extensiones instaladas en esa base |

Consecuencias prácticas:

- Un **rol** existe en todo el clúster: puede conectarse a cualquier base para la que tenga privilegio `CONNECT` (que por defecto tiene `PUBLIC` en las bases nuevas). Los **privilegios sobre objetos**, en cambio, son de cada base.
- Las **extensiones** se instalan **por base** (`CREATE EXTENSION`), aunque sus archivos estén instalados en el servidor para todo el clúster.
- `pg_dump` vuelca **una base**; los objetos globales (roles, tablespaces) se vuelcan con `pg_dumpall --globals-only`.

### 2.3. Bases de datos plantilla

`CREATE DATABASE` crea una base nueva **copiando** una base plantilla:

| Base | Función |
| --- | --- |
| **`template1`** | Plantilla **por defecto**. Lo que se instale en ella (extensiones, funciones, esquemas) aparecerá en todas las bases creadas después a partir de ella |
| **`template0`** | Plantilla **intacta**: contiene solo los objetos estándar de la versión, no admite conexiones (`datallowconn = false`) y no debe modificarse. Se usa para crear bases con **otra codificación o configuración regional** distinta de la de `template1`, y para restaurar volcados (que deben partir de una base limpia) |
| **`postgres`** | Base vacía creada por `initdb` como destino de conexión por defecto para usuarios y herramientas; no tiene ninguna función especial y puede eliminarse (aunque muchas herramientas la esperan) |

Una base se convierte en plantilla con `datistemplate = true` (`ALTER DATABASE ... IS_TEMPLATE true`). Para copiar una base como plantilla, **no** debe haber otras sesiones conectadas a ella durante la copia. Desde PostgreSQL 15, `CREATE DATABASE` usa por defecto la estrategia `WAL_LOG` (copia bloque a bloque registrada en el WAL), en lugar de `FILE_COPY` (copia de archivos con *checkpoints*), lo que evita los *checkpoints* forzados en clústeres con mucha actividad.

### 2.4. Identidad de un clúster

| Elemento | Descripción |
| --- | --- |
| **Directorio de datos** (`PGDATA`) | Ubicación física; un clúster es, ante todo, su directorio de datos |
| **Puerto** | Puerto TCP de escucha (5432 por defecto) y nombre del *socket* Unix (`.s.PGSQL.<puerto>`); dos clústeres en el mismo servidor necesitan puertos distintos ([S10D3](S10D3_PUERTOS_SOCKETS.md)) |
| **Identificador del sistema** (*database system identifier*) | Número de 64 bits generado por `initdb` y guardado en `pg_control`; identifica de forma única el clúster y **todas sus copias físicas y réplicas** (una réplica tiene el mismo identificador que su primario; un clúster distinto, no). La replicación física comprueba que coinciden |
| **`cluster_name`** | Parámetro opcional que aparece en los títulos de los procesos (`ps`) y se usa como `application_name` por defecto de las réplicas en `pg_stat_replication`; muy útil con varios clústeres en un servidor |
| Versión mayor | Fijada por el formato del directorio de datos (`PG_VERSION`); un clúster solo puede abrirlo un servidor de la misma versión mayor |
| Línea temporal (*timeline*) | Historia de recuperaciones y promociones del clúster (se verá con la replicación y la recuperación) |

### 2.5. El clúster como unidad de operación

| Operación | Granularidad en PostgreSQL |
| --- | --- |
| Arranque, parada, reinicio | **Clúster** |
| Parámetros de servidor (`postgresql.conf`) | **Clúster** (algunos ajustables por base, rol o sesión) |
| Memoria compartida (`shared_buffers`) | **Clúster** |
| WAL, *checkpoints* | **Clúster** |
| Copia física (`pg_basebackup`), archivado de WAL, recuperación a un punto en el tiempo | **Clúster** |
| Replicación física (*streaming*) | **Clúster** |
| Replicación lógica | Por tablas o publicaciones dentro de **una base** |
| Copia lógica (`pg_dump`) | Por **base** (o por esquemas y tablas) |
| Actualización mayor (`pg_upgrade`) | **Clúster** |
| Control de acceso (`pg_hba.conf`) | Clúster, con reglas por base y rol |
| `VACUUM`, `ANALYZE`, estadísticas | Por base (autovacuum recorre todas las bases) |

La consecuencia más importante: **no se puede restaurar físicamente una sola base** de un clúster a un punto en el tiempo sin restaurar el clúster completo (en otro lugar) y extraer después lo necesario. Si dos aplicaciones necesitan recuperarse de forma independiente, o replicarse a sitios distintos, conviene que estén en **clústeres distintos**.

---

## 3. Arquitectura y componentes

### 3.1. Lo que comparten las bases de un clúster

| Recurso | Compartido | Implicación |
| --- | --- | --- |
| Procesos de fondo (*checkpointer*, *walwriter*, *autovacuum launcher*...) | Sí | Un problema de una base (por ejemplo, autovacuum muy ocupado) afecta a todas |
| `shared_buffers` | Sí | Las bases compiten por la caché |
| `max_connections` | Sí (límite global, con límites opcionales por base y rol) | Una aplicación puede agotar las conexiones de las demás |
| WAL | Sí | Una carga masiva en una base retrasa la replicación de todas |
| Horizonte de `VACUUM` | Parcialmente | Las transacciones de una base afectan a la limpieza de los catálogos compartidos; para las tablas normales, el horizonte se calcula por base (salvo réplicas con `hot_standby_feedback` y ranuras de replicación física, que retienen para todo el clúster) |
| Edad de los XID | Sí (contador global) | El congelamiento de todas las bases se necesita para evitar el reinicio circular |
| Configuración y `pg_hba.conf` | Sí | Cambios y reinicios afectan a todas |
| Roles | Sí | Nombres únicos en todo el clúster |
| Versión de PostgreSQL | Sí | Todas las bases se actualizan a la vez |

### 3.2. Varios clústeres en un servidor

Un mismo servidor puede ejecutar varios clústeres, cada uno con su directorio de datos, su puerto, su proceso *postmaster*, su memoria compartida y su servicio:

| Motivo para separar en clústeres | Ejemplo |
| --- | --- |
| **Versiones distintas** | Una aplicación certificada solo con la versión 15 y otra en la 17; actualización mayor con `pg_upgrade` (clúster antiguo y nuevo en el mismo servidor) |
| **Ciclos de vida independientes** | Reinicios, parches, parámetros y ventanas de mantenimiento distintos |
| **Recuperación y replicación independientes** | Copias y recuperación a un punto en el tiempo de una aplicación sin afectar a otra; réplicas en sitios distintos |
| **Aislamiento de recursos** | Memoria compartida separada; límites de recursos con *cgroups* por servicio |
| **Seguridad** | Roles y superusuarios separados; distintos administradores |
| Entornos | Pruebas y preproducción en el mismo servidor (no en producción) |

| Motivo para varias bases en un clúster | Ejemplo |
| --- | --- |
| **Eficiencia de recursos** | Una sola memoria compartida y un solo conjunto de procesos para muchas bases pequeñas |
| Administración simplificada | Un servicio, una configuración, una copia, una réplica |
| Bases que se recuperan y replican juntas | Módulos de la misma aplicación |

Inconvenientes de varios clústeres por servidor: cada uno reserva su propia memoria compartida (la suma de `shared_buffers` debe caber en la memoria), hay que coordinar puertos y servicios, el monitoreo y las copias se multiplican, y siguen compitiendo por CPU, E/S y caché del sistema operativo (vecinos ruidosos) salvo que se limiten.

### 3.3. Gestión de varios clústeres en Debian: `postgresql-common`

| Herramienta | Función |
| --- | --- |
| `pg_lsclusters` | Lista versión, nombre, puerto, estado, propietario, directorio de datos y log de cada clúster |
| `pg_createcluster VERSION NOMBRE [opciones] [-- opciones de initdb]` | Crea un clúster (ejecuta `initdb`, crea `/etc/postgresql/VERSION/NOMBRE/`, asigna puerto libre) |
| `pg_ctlcluster VERSION NOMBRE start\|stop\|restart\|reload\|status` | Controla un clúster (normalmente a través de `systemctl ... postgresql@VERSION-NOMBRE`) |
| `pg_dropcluster` | Elimina un clúster (datos y configuración) |
| `pg_upgradecluster` | Actualiza un clúster a otra versión mayor (con volcado o con `pg_upgrade`) |
| `pg_conftool` | Lee y modifica parámetros de la configuración de un clúster |
| `/etc/postgresql/VERSION/NOMBRE/start.conf` | `auto`, `manual` o `disabled`: si el clúster arranca con el sistema |
| `pg_wrapper` | Hace que `psql` y otros clientes usen la versión y el puerto del clúster indicado (`--cluster 17/main`) o del clúster por defecto (`/etc/postgresql-common/user_clusters`, `~/.postgresqlrc`) |

### 3.4. Gestión de varios clústeres en la familia Red Hat

Los paquetes PGDG de RHEL incluyen una unidad de `systemd` por versión mayor (`postgresql-17.service`) apuntando a un directorio de datos por defecto. Para un segundo clúster de la misma versión:

- Se crea una **unidad adicional** (copia o plantilla) con su propio `PGDATA` (y, opcionalmente, su puerto en `postgresql.conf`), o un fichero de modificación (*drop-in*) para la unidad existente si solo cambia la ubicación.
- Se inicializa el directorio de datos con `initdb` (o con el script de configuración indicando el nombre del servicio).
- Se asigna un **puerto distinto** y, si procede, `cluster_name`.
- Se etiquetan los directorios para SELinux si no están en la ubicación estándar ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 6.7), y se permite el nuevo puerto en SELinux y en el cortafuegos.

Los detalles de las unidades se ven en [S14D4](S14D4_PG_CTL_SYSTEMD.md).

### 3.5. Comparación con Oracle

| Concepto | PostgreSQL | Oracle Database |
| --- | --- | --- |
| Lo que arranca y se detiene | Clúster (una instancia sobre un directorio de datos) | Instancia (memoria y procesos) que monta y abre una base de datos (archivos) ([S3D3](S3D3_INSTANCIA_BASEDATOS.md)) |
| Contenedor de varias "bases" | Clúster con varias bases de datos aisladas entre sí | **Base de datos contenedora** (CDB) con **bases conectables** (PDB) |
| Movilidad de una base | `pg_dump`/restauración o replicación lógica | Desconectar y conectar PDB (*unplug/plug*), clonación de PDB |
| Recuperación de una base independiente | No física (se restaura el clúster) | Recuperación a un punto en el tiempo de una PDB |
| Usuarios | Roles globales del clúster | Usuarios comunes (de la CDB) y locales (de cada PDB) |
| Espacio de nombres para objetos | Esquemas (independientes de los usuarios) | Esquemas ligados a usuarios |
| Consultas entre bases | No (salvo `postgres_fdw`/`dblink`) | Entre PDB mediante enlaces o vistas de contenedor |
| Varias versiones en un servidor | Varios clústeres con binarios distintos | Varios *Oracle Homes* |

La analogía "clúster de PostgreSQL ≈ CDB de Oracle" es útil solo a grandes rasgos: las bases de PostgreSQL no tienen la independencia operativa de las PDB (no se recuperan ni se mueven físicamente por separado), y los roles son globales.

---

## 4. Funcionamiento interno

### 4.1. Conexión a una base del clúster

1. El cliente se conecta al **puerto** (o *socket*) del clúster indicando usuario y **base de datos**.
2. El *postmaster* crea un proceso de servidor ([S3D1](S3D1_PostgreSQL_Arquitectura.md)).
3. Se evalúa `pg_hba.conf` con el tipo de conexión, la base, el usuario y la dirección.
4. Tras la autenticación, se comprueba el privilegio `CONNECT` sobre la base y `datallowconn`.
5. El proceso **se vincula a esa base** durante toda la sesión: carga su catálogo y solo puede acceder a sus objetos (y a los catálogos compartidos). Para trabajar con otra base, hay que abrir otra conexión.

Por eso los *poolers* de conexiones (PgBouncer) mantienen grupos de conexiones **por pareja base-usuario**.

### 4.2. `CREATE DATABASE` por dentro

| Paso | Detalle |
| --- | --- |
| 1 | Se comprueba que no hay otras sesiones en la plantilla (salvo con la estrategia adecuada y la plantilla sin escrituras) |
| 2 | Se asigna un OID a la nueva base y se registra en `pg_database` (con su codificación, configuración regional, proveedor de intercalación, tablespace por defecto, propietario) |
| 3 | Se copian los archivos de la plantilla al directorio `base/<oid>` ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)): con `WAL_LOG` (15+, por defecto), bloque a bloque con registro en el WAL; con `FILE_COPY`, copiando archivos y forzando *checkpoints* |
| 4 | La nueva base hereda todos los objetos de la plantilla |

`CREATE DATABASE` no puede ejecutarse dentro de un bloque de transacción. La codificación y la configuración regional de una base solo pueden diferir de las de la plantilla si la plantilla es `template0` (o una plantilla compatible), porque los índices de texto copiados dependen de ellas.

### 4.3. Varios clústeres y la memoria

Cada clúster reserva al arrancar su segmento de **memoria compartida** (`shared_buffers` y estructuras asociadas), independiente de los demás. Con varios clústeres:

```text
 Memoria del servidor: 128 GB
   Clúster A: shared_buffers 24 GB + conexiones (work_mem × operaciones activas) ...
   Clúster B: shared_buffers 16 GB + ...
   Clúster C: shared_buffers  8 GB + ...
   Caché de páginas del SO (compartida por todos los clústeres)
```

La suma de las memorias compartidas, más la memoria privada de todas las conexiones de todos los clústeres, más la caché del sistema operativo, debe planificarse en conjunto ([S9D5](S9D5_MEMORIA_CPU.md)). Si se usan **páginas enormes**, `vm.nr_hugepages` debe cubrir la suma de lo que necesitan todos los clústeres.

---

## 5. Conceptos técnicos importantes

### 5.1. Criterios de diseño: ¿bases, esquemas o clústeres?

| Necesidad | Unidad adecuada |
| --- | --- |
| Separar módulos de una misma aplicación que consultan datos entre sí | **Esquemas** en una base |
| Separar aplicaciones independientes que no comparten datos, con el mismo ciclo de vida operativo | **Bases** en un clúster |
| Multiempresa (*multi-tenant*) con muchos inquilinos pequeños | Esquemas o una columna de inquilino (muchas bases o clústeres pequeños multiplican el coste); bases si el aislamiento lo exige |
| Aplicaciones con requisitos distintos de versión, parámetros, mantenimiento, recuperación o replicación | **Clústeres** distintos (en el mismo servidor o, mejor, en servidores distintos) |
| Aislamiento fuerte de seguridad o de rendimiento | Clústeres (o servidores) distintos |

### 5.2. Límites por base y por rol

Aunque `max_connections` es global, el clúster permite repartir:

| Mecanismo | Ejemplo |
| --- | --- |
| Límite de conexiones por base | `ALTER DATABASE informes CONNECTION LIMIT 50` |
| Límite de conexiones por rol | `ALTER ROLE app_lote CONNECTION LIMIT 10` |
| Parámetros por base | `ALTER DATABASE informes SET work_mem = '256MB'` |
| Parámetros por rol y base | `ALTER ROLE analista IN DATABASE erp SET statement_timeout = '5min'` |
| Conexiones reservadas | `superuser_reserved_connections`, `reserved_connections` (16+, para roles con `pg_use_reserved_connections`) |

### 5.3. Privilegios iniciales de las bases nuevas

Por defecto, al crear una base:

- `PUBLIC` tiene privilegio `CONNECT` y `TEMPORARY` sobre ella: cualquier rol del clúster puede conectarse (si `pg_hba.conf` lo permite).
- Desde PostgreSQL 15, `PUBLIC` ya **no** tiene privilegio `CREATE` en el esquema `public` de las bases nuevas, y el esquema pertenece al propietario de la base (`pg_database_owner`).

En clústeres con varias aplicaciones, es habitual **revocar `CONNECT` de `PUBLIC`** en cada base y concederlo solo a los roles de su aplicación, además de restringir en `pg_hba.conf`.

### 5.4. Monitoreo de un clúster con varias bases

| Pregunta | Fuente |
| --- | --- |
| ¿Qué bases hay, su tamaño, codificación y configuración regional? | `pg_database`, `pg_database_size()` |
| ¿Actividad por base? | `pg_stat_database` (transacciones, lecturas, conflictos, *deadlocks*, temporales) |
| ¿Conexiones por base? | `pg_stat_activity` agrupado por `datname` |
| ¿Edad de congelamiento por base? | `age(datfrozenxid)` en `pg_database` |
| ¿Qué clúster es este? | `cluster_name`, `data_directory`, `port`, `pg_control_system()` |

---

## 6. Ejemplos ilustrativos

### 6.1. Bases de un clúster y sus propiedades

```sql
SELECT d.datname, pg_get_userbyid(d.datdba) AS propietario,
       pg_encoding_to_char(d.encoding) AS codificacion,
       d.datlocprovider AS proveedor, d.datcollate, d.datctype,
       d.datistemplate, d.datallowconn, d.datconnlimit,
       pg_size_pretty(pg_database_size(d.oid)) AS tamano,
       age(d.datfrozenxid) AS edad_xid
FROM   pg_database d
ORDER  BY d.datname;
```

```text
  datname  | propietario | codificacion | proveedor | datcollate  | datistemplate | datallowconn | tamano  | edad_xid
-----------+-------------+--------------+-----------+-------------+---------------+--------------+---------+----------
 erp       | erp_owner   | UTF8         | i         | es-CO       | f             | t            | 182 GB  | 41203550
 postgres  | postgres    | UTF8         | c         | C.UTF-8     | f             | t            | 7553 kB |  41203550
 template0 | postgres    | UTF8         | c         | C.UTF-8     | t             | f            | 7353 kB |  41203550
 template1 | postgres    | UTF8         | c         | C.UTF-8     | t             | t            | 7577 kB |  41203550
```

Resultado ilustrativo (`datlocprovider`: `c` = libc, `i` = ICU, `b` = builtin). La base `erp` usa ICU con configuración regional `es-CO`; las demás, la del clúster.

### 6.2. Identidad del clúster

```sql
SELECT current_setting('cluster_name')   AS cluster_name,
       current_setting('data_directory') AS pgdata,
       current_setting('port')           AS puerto,
       system_identifier, pg_control_version, catalog_version_no
FROM   pg_control_system();
```

```bash
/usr/pgsql-17/bin/pg_controldata /var/lib/pgsql/17/data | grep -E 'system identifier|cluster state|Database block size|WAL segment|checksum'
# Database system identifier:           7421389018355024918
# Database cluster state:               in production
# Database block size:                  8192
# Bytes per WAL segment:                16777216
# Data page checksum version:           1
```

Un primario y sus réplicas físicas muestran el **mismo** identificador del sistema.

### 6.3. Crear una base con otra configuración regional

```sql
-- Desde template0, porque la configuración regional difiere de la de template1
CREATE DATABASE erp
    OWNER erp_owner
    TEMPLATE template0
    ENCODING 'UTF8'
    LOCALE_PROVIDER icu
    ICU_LOCALE 'es-CO'
    LOCALE 'es_CO.UTF-8'
    CONNECTION LIMIT 300;

REVOKE CONNECT ON DATABASE erp FROM PUBLIC;
GRANT  CONNECT ON DATABASE erp TO app_erp, app_informes;
```

### 6.4. Personalizar `template1`

```sql
-- Todas las bases creadas después tendrán pg_stat_statements disponible y un esquema de utilidades
\c template1
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE SCHEMA IF NOT EXISTS util;
```

Personalizar `template1` es útil para estandarizar, pero conviene documentarlo: lo que contiene se propaga a todas las bases nuevas, y no afecta a las que ya existen.

### 6.5. Varios clústeres en Debian

```bash
# Crear un segundo clúster de la versión 17 con su puerto y opciones de initdb
sudo pg_createcluster 17 informes --port 5434 --start-conf auto \
     -- --data-checksums --locale-provider=icu --icu-locale=es-CO --locale=es_CO.UTF-8

pg_lsclusters
# Ver Cluster  Port Status Owner    Data directory                  Log file
# 17  main     5432 online postgres /var/lib/postgresql/17/main     /var/log/postgresql/postgresql-17-main.log
# 17  informes 5434 down   postgres /var/lib/postgresql/17/informes /var/log/postgresql/postgresql-17-informes.log

sudo systemctl start postgresql@17-informes
psql --cluster 17/informes -c "SHOW cluster_name;"
```

### 6.6. Segundo clúster en la familia Red Hat (esquema)

```bash
# Directorio y clúster nuevos
sudo install -d -o postgres -g postgres -m 0700 /pgdata/informes
sudo -u postgres /usr/pgsql-17/bin/initdb -D /pgdata/informes --data-checksums ...

# Puerto y nombre en su postgresql.conf
#   port = 5434
#   cluster_name = 'informes'

# Unidad de systemd propia (copia de la estándar con otro PGDATA; detalles en S14D4)
sudo cp /usr/lib/systemd/system/postgresql-17.service /etc/systemd/system/postgresql-17-informes.service
sudo sed -i 's#^Environment=PGDATA=.*#Environment=PGDATA=/pgdata/informes/#' /etc/systemd/system/postgresql-17-informes.service

# SELinux: contexto del directorio y puerto no estándar
sudo semanage fcontext -a -t postgresql_db_t "/pgdata/informes(/.*)?" && sudo restorecon -Rv /pgdata/informes
sudo semanage port -a -t postgresql_port_t -p tcp 5434

sudo systemctl daemon-reload && sudo systemctl enable --now postgresql-17-informes
```

Esquema orientativo: los procedimientos concretos dependen de la versión de los paquetes; [S14D4](S14D4_PG_CTL_SYSTEMD.md) explica cómo construir unidades propias sin copiar la del paquete (que se sobrescribe en las actualizaciones si se modifica en su ubicación original).

### 6.7. Procesos de varios clústeres identificados por `cluster_name`

```bash
ps -eo pid,user,args | grep -E 'postgres: (main|informes)' | head
#  2210 postgres postgres: main: checkpointer
#  2211 postgres postgres: main: background writer
#  2214 postgres postgres: main: erp_app erp 10.0.4.21(51344) idle
#  3305 postgres postgres: informes: checkpointer
#  3311 postgres postgres: informes: analista dw 10.0.6.40(40222) SELECT
```

### 6.8. Repartir conexiones y parámetros entre bases y roles

```sql
ALTER DATABASE informes CONNECTION LIMIT 40;
ALTER DATABASE informes SET work_mem = '128MB';
ALTER ROLE app_lote CONNECTION LIMIT 8;
ALTER ROLE analista IN DATABASE erp SET statement_timeout = '10min';

SELECT datname, count(*) AS conexiones FROM pg_stat_activity
WHERE  backend_type = 'client backend' GROUP BY datname ORDER BY 2 DESC;
```

---

## 7. Enfoque profesional DBA

- **Usar con precisión** el término clúster (clúster de base de datos frente a clúster de alta disponibilidad) en la documentación y en la comunicación con otros equipos.
- **Conocer qué se comparte** en un clúster (memoria, procesos, WAL, configuración, roles, conexiones, contador de XID) para decidir dónde colocar cada aplicación.
- **Diseñar la granularidad**: esquemas para módulos que se consultan entre sí, bases para aplicaciones con el mismo ciclo operativo, clústeres para requisitos distintos de versión, mantenimiento, recuperación, replicación o aislamiento.
- **Recordar que la unidad de copia física, recuperación y replicación física es el clúster**, y planificar en consecuencia los requisitos de recuperación de cada aplicación.
- **Gestionar las plantillas**: no modificar `template0`; personalizar `template1` de forma documentada; crear bases con otra configuración regional desde `template0`.
- **Proteger el acceso entre bases**: revocar `CONNECT` de `PUBLIC`, reglas por base en `pg_hba.conf`, límites de conexiones por base y rol.
- **Administrar varios clústeres por servidor** con identificación clara (`cluster_name`, puertos, servicios), memoria planificada en conjunto (incluidas las páginas enormes) y herramientas adecuadas (`postgresql-common` en Debian, unidades propias en Red Hat).
- **Vigilar cada clúster** y cada base: tamaño, actividad, conexiones y edad de congelamiento.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Varias aplicaciones críticas en un clúster | Reinicios, cargas y fallos de una afectan a todas; recuperación conjunta | Separar en clústeres o servidores según requisitos |
| Necesidad de recuperar una sola base a un punto en el tiempo | No es posible físicamente sin restaurar el clúster | Clúster propio para esa aplicación, o recuperación en otro servidor y extracción lógica |
| Una base con mucha escritura | Retraso de la replicación y del archivado para todas las bases | Separar o planificar capacidad del WAL |
| `max_connections` agotado por una aplicación | Las demás no pueden conectarse | Límites por base y rol; *pooling* |
| `PUBLIC` con `CONNECT` en todas las bases | Cualquier rol puede conectarse a cualquier base | Revocar y conceder explícitamente |
| Modificar `template0` | Plantilla de recuperación y restauración contaminada | No modificarla |
| Objetos olvidados en `template1` | Se propagan a todas las bases nuevas | Documentar su contenido |
| `CREATE DATABASE` con plantilla en uso | Error por sesiones conectadas a la plantilla | Desconectar sesiones o usar `template0` |
| Varios clústeres sin `cluster_name` | Procesos indistinguibles en `ps` y en el monitoreo | Definir `cluster_name` |
| Varios clústeres con `shared_buffers` que suman más que la memoria | Fallo de arranque o *swap* | Planificar la memoria en conjunto |
| Puertos o *sockets* repetidos | Un clúster no arranca | Puertos únicos por clúster |
| Puerto no estándar sin SELinux ni cortafuegos | No escucha o no es accesible | `semanage port`; reglas del cortafuegos |
| Confundir el clúster de PostgreSQL con una CDB de Oracle | Expectativas de movilidad o recuperación por base que no existen | Conocer las diferencias |

---

## 9. Resumen conceptual

- Un **clúster de base de datos** de PostgreSQL es un conjunto de bases gestionado por **una instancia** (*postmaster*), con **un directorio de datos**, **un puerto**, **una configuración**, **una memoria compartida** y **un WAL**; no es un clúster de alta disponibilidad.
- Las **bases** de un clúster están aisladas entre sí (una sesión se conecta a una sola base), pero comparten los **objetos globales**: roles, tablespaces, la lista de bases y la configuración del servidor; los demás catálogos son de cada base.
- `CREATE DATABASE` **copia una plantilla**: `template1` (por defecto, personalizable) o `template0` (intacta, para otra codificación o configuración regional y para restauraciones); `postgres` es una base de conexión por defecto.
- La **identidad** de un clúster está en su directorio de datos, su puerto, su **identificador del sistema** (compartido con sus réplicas físicas), su `cluster_name` y su versión mayor.
- El clúster es la **unidad de operación**: arranque, parámetros, memoria, WAL, copia física, recuperación a un punto en el tiempo, replicación física y actualización mayor; la copia lógica y la replicación lógica trabajan por base.
- La elección entre **esquemas, bases y clústeres** depende de si las aplicaciones comparten datos, ciclo de vida, requisitos de recuperación y replicación, y necesidades de aislamiento.
- Varios clústeres en un servidor requieren **puertos, servicios y memoria** planificados; en Debian se gestionan con `postgresql-common` (`pg_lsclusters`, `pg_createcluster`, `pg_ctlcluster`) y en Red Hat con unidades de `systemd` propias.
- El clúster de PostgreSQL se parece solo superficialmente a una CDB de Oracle: sus bases no se recuperan ni se mueven físicamente por separado y sus roles son globales.

---

## Referencias y documentación oficial

- [PostgreSQL — Creating a Database Cluster](https://www.postgresql.org/docs/current/creating-cluster.html)
- [PostgreSQL — Managing Databases (visión general, creación, plantillas, configuración por base)](https://www.postgresql.org/docs/current/managing-databases.html)
- [PostgreSQL — Template Databases](https://www.postgresql.org/docs/current/manage-ag-templatedbs.html)
- [PostgreSQL — CREATE DATABASE (`STRATEGY`, `LOCALE_PROVIDER`, `ICU_LOCALE`)](https://www.postgresql.org/docs/current/sql-createdatabase.html)
- [PostgreSQL — System Catalogs (catálogos compartidos y por base)](https://www.postgresql.org/docs/current/catalogs-overview.html)
- [PostgreSQL — Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
- [PostgreSQL — Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [PostgreSQL — Error Reporting and Logging: `cluster_name`](https://www.postgresql.org/docs/current/runtime-config-logging.html#GUC-CLUSTER-NAME)
- [PostgreSQL — Connections and Authentication (`max_connections`, conexiones reservadas)](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL — pg_controldata](https://www.postgresql.org/docs/current/app-pgcontroldata.html) y [System Information Functions: `pg_control_system()`](https://www.postgresql.org/docs/current/functions-info.html#FUNCTIONS-CONTROLDATA)
- [Debian — postgresql-common: `pg_createcluster`, `pg_ctlcluster`, `pg_lsclusters`](https://manpages.debian.org/unstable/postgresql-common/index.html)
- [Oracle Database 19c — Multitenant Administrator's Guide (para la comparación CDB/PDB)](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/)

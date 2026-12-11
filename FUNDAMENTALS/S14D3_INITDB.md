# `initdb`: creación de un clúster

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** se estudia **`initdb`**, la utilidad que crea un clúster de base de datos ([S14D2](S14D2_CLUSTERS.md)): **qué hace por dentro** (creación del directorio, archivo de control, modo de arranque *bootstrap*, construcción del catálogo de `template1`, pasos posteriores, creación de `template0` y `postgres`, generación de los archivos de configuración con valores ajustados al sistema); sus **opciones** y las decisiones que fijan (directorio de datos y de WAL, superusuario inicial, métodos de autenticación, **codificación**, **configuración regional** y **proveedor de intercalación**, **sumas de verificación**, tamaño de segmento de WAL, acceso de grupo, parámetros iniciales); qué se puede cambiar después y qué no; los **envoltorios** de las distribuciones (`postgresql-NN-setup` en Red Hat, `pg_createcluster` en Debian); y la verificación del clúster creado. La instalación se estudió en [S14D1](S14D1_INSTALACION_AVANZADA.md); el arranque del clúster en [S14D4](S14D4_PG_CTL_SYSTEMD.md) y los archivos que crea `initdb` en [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**.

---

## 1. Introducción

`initdb` crea un **clúster de base de datos vacío**: el directorio de datos con todas sus estructuras, el catálogo del sistema, las bases `template1`, `template0` y `postgres`, el superusuario inicial y los archivos de configuración. Se ejecuta **una sola vez** por clúster, pero sus decisiones lo acompañan durante toda su vida:

| Decisión de `initdb` | ¿Se puede cambiar después? |
| --- | --- |
| Ubicación del directorio de datos | Sí, moviendo el directorio con el servidor detenido |
| Ubicación del WAL | Sí, con el servidor detenido (enlace simbólico) |
| Superusuario inicial | Se puede renombrar o cambiar su contraseña |
| Métodos de autenticación | Sí, editando `pg_hba.conf` |
| **Codificación y configuración regional por defecto** | **No** para el clúster (sí al crear bases nuevas desde `template0`); cambiar la de una base existente exige volcar y recargar |
| **Proveedor de intercalación por defecto** | Igual que la anterior |
| **Sumas de verificación** | Solo con el clúster **detenido** (`pg_checksums`), recorriendo todos los datos |
| **Tamaño de segmento de WAL** | Solo con `pg_resetwal --wal-segsize` con el clúster detenido (operación delicada) |
| Tamaño de bloque | **No**: es de compilación ([S14D1](S14D1_INSTALACION_AVANZADA.md), sección 3.4) |

Por eso, en un entorno profesional, `initdb` no se ejecuta con los valores por defecto "porque funciona": sus opciones forman parte del **estándar de instalación** de la organización.

---

## 2. Fundamentos y conceptos

### 2.1. Requisitos de ejecución

| Requisito | Motivo |
| --- | --- |
| Ejecutarlo como el **usuario del sistema propietario del clúster** (habitualmente `postgres`), **nunca como `root`** | El servidor se niega a ejecutarse como `root`; los archivos deben pertenecer al usuario del servicio |
| El directorio de datos debe **no existir** o estar **vacío** | `initdb` no sobrescribe datos |
| Permisos del directorio | `initdb` crea los archivos con permisos `0700` (o `0750` con acceso de grupo) |
| Configuración regional disponible en el sistema operativo | Las configuraciones regionales de libc deben estar generadas en el sistema (por ejemplo, `es_CO.UTF-8`) |
| Espacio suficiente | Un clúster vacío ocupa unas decenas de megabytes, más los segmentos de WAL iniciales |

### 2.2. Opciones principales

| Opción | Efecto |
| --- | --- |
| **`-D`, `--pgdata`** | Directorio de datos (o variable de entorno `PGDATA`) |
| **`-X`, `--waldir`** | Directorio del WAL fuera del directorio de datos (`initdb` crea el enlace simbólico `pg_wal`) |
| `-U`, `--username` | Nombre del **superusuario inicial** (por defecto, el del usuario del sistema que ejecuta `initdb`) |
| `-W`, `--pwprompt` / `--pwfile` | Contraseña del superusuario (interactiva o desde un archivo) |
| **`-A`, `--auth`**, `--auth-local`, `--auth-host` | Métodos de autenticación de las reglas iniciales de `pg_hba.conf`. **Si no se indican, se usa `trust`** (con una advertencia) |
| **`-E`, `--encoding`** | Codificación por defecto (derivada de la configuración regional si no se indica) |
| **`--locale`**, `--lc-collate`, `--lc-ctype`, `--lc-messages`, `--lc-monetary`, `--lc-numeric`, `--lc-time` | Configuración regional por defecto (derivada del entorno del proceso si no se indica) |
| **`--locale-provider`** `libc` \| `icu` \| `builtin` | Proveedor de intercalación por defecto (`icu` desde 15; `builtin` desde 17) |
| `--icu-locale`, `--icu-rules` | Configuración regional ICU y reglas personalizadas (16+) |
| `--builtin-locale` | `C`, `C.UTF-8` (17+) o `PG_UNICODE_FAST` (18+) con el proveedor `builtin` |
| `--no-locale` | Equivale a `--locale=C` |
| **`-k`, `--data-checksums`** | Activa las sumas de verificación de página (por defecto desactivadas hasta la 17) |
| `--no-data-checksums` | Desactiva las sumas de verificación (18+, donde están activadas por defecto) |
| **`--wal-segsize`** | Tamaño de los segmentos de WAL en MB (potencia de 2 entre 1 y 1024; 16 por defecto) (11+) |
| `-g`, `--allow-group-access` | Permisos `0750`/`0640` para que un grupo pueda **leer** los archivos (por ejemplo, el usuario de una herramienta de copias) (11+) |
| `-c nombre=valor` | Fija parámetros en el `postgresql.conf` generado (16+) |
| `-T`, `--text-search-config` | Configuración de búsqueda de texto por defecto |
| `-N`, `--no-sync` | No sincroniza los archivos al disco al terminar (solo para pruebas) |
| `--sync-method` | Método de sincronización final (`fsync` o `syncfs`) (17+) |
| `-S`, `--sync-only` | Solo sincroniza un directorio de datos existente |
| `-d`, `--debug`, `-n`, `--no-clean` | Diagnóstico de fallos de `initdb` |

### 2.3. Codificación

La **codificación** (*encoding*) define cómo se representan los caracteres en bytes:

| Codificación | Uso |
| --- | --- |
| **`UTF8`** | La elección recomendada en casi todos los casos: representa todos los caracteres Unicode |
| `LATIN1`, `WIN1252`... | Sistemas heredados; no representan caracteres fuera de su repertorio |
| **`SQL_ASCII`** | **No es una codificación**: PostgreSQL no valida ni convierte los bytes; los datos pueden quedar con codificaciones mezcladas imposibles de interpretar. Debe evitarse |

La codificación de la base debe ser **compatible** con la configuración regional de libc elegida (por ejemplo, `UTF8` con `es_CO.UTF-8`; `initdb` y `CREATE DATABASE` rechazan combinaciones incompatibles). El cliente puede usar otra codificación (`client_encoding`) y el servidor convierte.

### 2.4. Configuración regional

La configuración regional (*locale*) tiene varias categorías:

| Categoría | Afecta a | Modificable después |
| --- | --- | --- |
| **`LC_COLLATE`** | **Orden** de las cadenas (`ORDER BY`, índices de texto, comparaciones `<`/`>`) | No en una base existente |
| **`LC_CTYPE`** | Clasificación de caracteres (mayúsculas y minúsculas, `upper()`/`lower()`, expresiones regulares) | No en una base existente |
| `LC_MESSAGES` | Idioma de los mensajes del servidor | Sí (parámetro) |
| `LC_MONETARY`, `LC_NUMERIC`, `LC_TIME` | Formato de funciones como `to_char` | Sí (parámetros) |

`LC_COLLATE` y `LC_CTYPE` se fijan por **base** al crearla (y `initdb` fija los de `template1`, `template0` y `postgres`). Cambiarlos en una base existente no es posible, porque los índices de texto dependen del orden.

### 2.5. Proveedor de intercalación: la decisión más duradera

| Proveedor | Características | Consideraciones |
| --- | --- | --- |
| **libc** | Usa las configuraciones regionales del sistema operativo | Orden lingüístico; depende de la versión de **glibc** (riesgo de cambios de orden al actualizar el SO; [S14D1](S14D1_INSTALACION_AVANZADA.md), sección 4.4) |
| **ICU** | Usa la biblioteca ICU | Orden lingüístico rico y configurable; también versionado (cambios de versión de ICU pueden exigir reconstruir índices); las categorías `LC_COLLATE`/`LC_CTYPE` de libc se siguen registrando en la base y algunas operaciones dependen de ellas (consultar la documentación de la versión) |
| **builtin** (17+) | Implementado en PostgreSQL | `C` (orden por bytes) o `C.UTF-8` (orden por punto de código con semántica Unicode para mayúsculas y clasificación de caracteres); **estable** entre plataformas y versiones del SO; el orden no es lingüístico |
| Configuración regional **`C`** (cualquier proveedor) | Orden por bytes | Máximo rendimiento en comparaciones e índices, estable; orden "extraño" para usuarios (mayúsculas antes que minúsculas, acentos al final) |

Una estrategia frecuente en sistemas nuevos es usar un proveedor **estable** (`builtin` con `C.UTF-8`, o `C`) como intercalación **por defecto** del clúster y de las bases, y aplicar intercalaciones **lingüísticas** (ICU) solo a las columnas o consultas que lo necesitan (`COLLATE "es-CO-x-icu"`), limitando así el impacto de los cambios de versión de las bibliotecas. Es una decisión de diseño que debe tomarse con los equipos de aplicación.

### 2.6. Autenticación inicial

Las reglas iniciales de `pg_hba.conf` dependen de `-A`/`--auth-local`/`--auth-host`:

| Elección | Efecto |
| --- | --- |
| Sin opciones | **`trust`** para todas las conexiones locales: cualquier usuario del sistema operativo puede conectarse como cualquier rol, incluido el superusuario. `initdb` advierte de ello |
| `--auth-local=peer --auth-host=scram-sha-256` | Conexiones por *socket* Unix autenticadas por el usuario del sistema operativo (`peer`); conexiones TCP con contraseña SCRAM. Combinación habitual |
| `--pwfile` | Contraseña del superusuario para los métodos que la requieren |

Los envoltorios de las distribuciones suelen aplicar valores más seguros que `trust` (por ejemplo, `peer` y `scram-sha-256`), pero conviene verificarlo siempre.

---

## 3. Arquitectura y componentes

### 3.1. Archivos que intervienen

| Elemento | Función |
| --- | --- |
| Binario `initdb` | Orquesta el proceso |
| Ejecutable `postgres` en **modo *bootstrap*** (`--boot`) y en **modo de usuario único** (`--single`) | `initdb` lo invoca para construir el catálogo y ejecutar los pasos posteriores |
| **`postgres.bki`** (en `share/`) | Descripción del catálogo inicial en un lenguaje especial (*BKI*, *backend interface*) generado al compilar a partir de las definiciones del catálogo |
| `system_views.sql`, `system_functions.sql`, `information_schema.sql`, `snowball_create.sql`... | Scripts SQL de los objetos que se crean tras el *bootstrap* (vistas del sistema, esquema de información, configuraciones de búsqueda de texto) |
| `postgresql.conf.sample`, `pg_hba.conf.sample`, `pg_ident.conf.sample` | Plantillas de los archivos de configuración |

### 3.2. Lo que crea `initdb`

| Resultado | Descripción |
| --- | --- |
| Estructura de directorios | `base/`, `global/`, `pg_wal/`, `pg_xact/`, `pg_multixact/`, `pg_tblspc/`... ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)) |
| `PG_VERSION` | Versión mayor del formato |
| `global/pg_control` | Archivo de control: identificador del sistema, versión del catálogo, tamaño de bloque y de segmento, versión de las sumas de verificación, estado del clúster |
| Catálogos compartidos | `pg_database`, `pg_authid`, `pg_tablespace`... |
| Bases `template1`, `template0`, `postgres` | Con el catálogo completo |
| Superusuario inicial | Rol con todos los atributos |
| `postgresql.conf` | Con algunos valores ajustados por `initdb` al sistema (`max_connections`, `shared_buffers`, configuración regional de mensajes y formatos, zona horaria, `dynamic_shared_memory_type`) y los indicados con `-c` |
| `postgresql.auto.conf` | Vacío (para `ALTER SYSTEM`) |
| `pg_hba.conf`, `pg_ident.conf` | Reglas iniciales según los métodos indicados |
| Segmento de WAL inicial | Primer archivo de `pg_wal/` |

---

## 4. Funcionamiento interno

### 4.1. Paso a paso

1. **Comprobaciones**: el usuario no es `root`; el directorio está vacío o no existe; la configuración regional y la codificación son válidas y compatibles; existe el binario `postgres` de la misma versión.
2. **Creación del directorio de datos** y de los subdirectorios, con los permisos adecuados (y del directorio de WAL externo y su enlace, si se usa `-X`).
3. **Escritura de `PG_VERSION`**.
4. **Pruebas de parámetros**: `initdb` arranca brevemente el servidor en modo de prueba con distintos valores para elegir el mayor `max_connections` (hasta 100) y `shared_buffers` (hasta 128 MB) que el sistema admite, y detecta el tipo de memoria compartida dinámica disponible.
5. **Generación de `postgresql.conf`** a partir de la plantilla con esos valores, la configuración regional y la zona horaria del sistema.
6. **Modo *bootstrap***: ejecuta `postgres --boot`, que, sin catálogo ni WAL normal todavía, lee `postgres.bki` y crea las tablas del catálogo de `template1` y los catálogos compartidos con sus filas iniciales (tipos, funciones, operadores básicos). En este paso se crea `pg_control` con un **identificador del sistema** nuevo (derivado de la hora y del identificador del proceso).
7. **Pasos posteriores en modo de usuario único** (`postgres --single` sobre `template1`): crea el superusuario y su contraseña, las vistas del sistema, el esquema `information_schema`, las intercalaciones (importando las del sistema operativo y de ICU), las conversiones de codificación, las configuraciones de búsqueda de texto, el lenguaje PL/pgSQL, los privilegios iniciales, y ejecuta `VACUUM FREEZE` sobre `template1`.
8. **Creación de `template0`** como copia de `template1` (sin conexiones permitidas) y de **`postgres`** como otra copia.
9. **Generación de `pg_hba.conf` y `pg_ident.conf`**.
10. **Sincronización** de todos los archivos al disco (`fsync` o `syncfs`), salvo `--no-sync`.
11. Mensaje final con la orden para arrancar el servidor.

### 4.2. Envoltorios de las distribuciones

| Familia | Envoltorio | Cómo se pasan las opciones |
| --- | --- | --- |
| **Red Hat (PGDG)** | `/usr/pgsql-17/bin/postgresql-17-setup initdb [servicio]` | Variable de entorno `PGSETUP_INITDB_OPTIONS` (por ejemplo, `--data-checksums --locale-provider=icu ...`); el directorio de datos se toma de la unidad de `systemd` del servicio indicado; aplica métodos de autenticación `peer`/`scram-sha-256` |
| **Debian** | `pg_createcluster VERSION NOMBRE [opciones] -- [opciones de initdb]` | Opciones tras `--`, o valores por defecto en `/etc/postgresql-common/createcluster.conf` (`initdb_options`, `data_directory`, `waldir`...); crea la configuración en `/etc/postgresql/VERSION/NOMBRE/` |
| Contenedor oficial | El *entrypoint* ejecuta `initdb` si el volumen está vacío | Variables `POSTGRES_INITDB_ARGS`, `POSTGRES_INITDB_WALDIR`, `POSTGRES_USER`, `POSTGRES_PASSWORD`... |

Usar el envoltorio de la distribución mantiene la coherencia con sus servicios y rutas; ejecutar `initdb` directamente requiere ajustar después el servicio y la configuración.

### 4.3. Cambios posteriores sobre decisiones de `initdb`

| Cambio | Procedimiento | Coste |
| --- | --- | --- |
| Activar o desactivar sumas de verificación | `pg_checksums --enable`/`--disable` con el clúster **detenido** | Lee y reescribe todo el clúster (horas en clústeres grandes); en entornos con réplicas, se aplica en cada nodo o se reconstruyen las réplicas |
| Tamaño de segmento de WAL | `pg_resetwal --wal-segsize` con el clúster detenido y apagado limpiamente | Herramienta de recuperación de último recurso; usar con copia de seguridad previa |
| Mover el WAL | Detener, mover `pg_wal`, crear el enlace simbólico | Breve parada |
| Codificación o configuración regional de una base | Crear una base nueva desde `template0` con la nueva configuración y cargar los datos (`pg_dump`/`pg_restore` o replicación lógica) | Volcado y recarga |
| Proveedor de intercalación por defecto del clúster | Nuevo clúster y migración de los datos | Migración completa |

---

## 5. Conceptos técnicos importantes

### 5.1. Decisiones recomendadas para un clúster de producción

| Decisión | Recomendación general | Notas |
| --- | --- | --- |
| Codificación | `UTF8` | Nunca `SQL_ASCII` |
| Configuración regional y proveedor | Decidida con los equipos de aplicación; considerar un proveedor estable por defecto e ICU para columnas lingüísticas | Documentar la versión de glibc/ICU de la plataforma |
| Sumas de verificación | Activadas | Por defecto en la 18; alinear con el clúster de origen en `pg_upgrade` |
| Autenticación inicial | `peer` local, `scram-sha-256` en TCP | Nunca `trust` |
| WAL | Volumen propio (`--waldir`) | [S14D1](S14D1_INSTALACION_AVANZADA.md), sección 5.2 |
| Tamaño de segmento de WAL | 16 MB salvo motivo concreto | Segmentos mayores (64 MB) reducen el número de archivos y de operaciones de archivado en sistemas con mucho WAL |
| Acceso de grupo | Solo si una herramienta lo necesita (copias con otro usuario) | — |
| Parámetros iniciales | Con `-c` o en la gestión de configuración posterior | [Semana 15](../calendario.md) |
| Superusuario | Nombre `postgres` (estándar esperado por muchas herramientas) con contraseña fuerte o solo `peer` | — |

### 5.2. Estándar de inicialización documentado

En organizaciones con muchos clústeres, las opciones de `initdb` se fijan en el estándar y en la automatización:

| Elemento | Ejemplo de contenido del estándar |
| --- | --- |
| Rutas | `PGDATA=/pgdata/<versión>/<clúster>`, WAL en `/pgwal/<versión>/<clúster>` |
| Opciones | `--encoding=UTF8 --locale-provider=... --data-checksums --auth-local=peer --auth-host=scram-sha-256` |
| Nombre | `cluster_name` según convención |
| Verificación | Salida de `pg_controldata` y consultas de `pg_database` registradas tras la creación |

### 5.3. Relación con la replicación y las copias

- Una **réplica física** no se crea con `initdb`: se crea copiando el clúster primario con `pg_basebackup` (y, por tanto, hereda su identificador del sistema, sus sumas de verificación, su tamaño de segmento y sus configuraciones regionales).
- Un clúster **restaurado** desde una copia física también conserva esas propiedades.
- Un clúster nuevo creado con `initdb` es siempre un clúster **distinto** (identificador diferente), aunque luego se carguen en él los mismos datos de forma lógica.

---

## 6. Ejemplos ilustrativos

### 6.1. `initdb` de un clúster de producción

```bash
sudo install -d -o postgres -g postgres -m 0700 /pgdata/17/main /pgwal/17/main

sudo -u postgres /usr/pgsql-17/bin/initdb \
     --pgdata=/pgdata/17/main \
     --waldir=/pgwal/17/main \
     --encoding=UTF8 \
     --locale-provider=builtin --builtin-locale=C.UTF-8 \
     --locale=es_CO.UTF-8 \
     --data-checksums \
     --auth-local=peer --auth-host=scram-sha-256 \
     --pwfile=/root/secrets/pg_superuser.txt \
     -c cluster_name=main -c port=5432
```

```text
The files belonging to this database system will be owned by user "postgres".
The database cluster will be initialized with this locale configuration:
  locale provider:   builtin
  default collation: C.UTF-8
  LC_COLLATE:  es_CO.UTF-8
  LC_CTYPE:    es_CO.UTF-8
  LC_MESSAGES: es_CO.UTF-8
  ...
The default text search configuration will be set to "spanish".
Data page checksums are enabled.
creating directory /pgdata/17/main ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default "max_connections" ... 100
selecting default "shared_buffers" ... 128MB
selecting default time zone ... America/Bogota
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

Success. You can now start the database server using:
    pg_ctl -D /pgdata/17/main -l logfile start
```

Salida ilustrativa. La intercalación por defecto es `C.UTF-8` del proveedor `builtin` (estable, incluida la clasificación de caracteres); los mensajes y formatos usan `es_CO.UTF-8`; las columnas que necesiten orden lingüístico usarán intercalaciones ICU explícitas. El archivo de contraseña debe eliminarse o protegerse tras la inicialización.

### 6.2. Opciones con los envoltorios de las distribuciones

```bash
# Red Hat (PGDG): opciones de initdb mediante variable de entorno
sudo PGSETUP_INITDB_OPTIONS="--encoding=UTF8 --locale=es_CO.UTF-8 --data-checksums" \
     /usr/pgsql-17/bin/postgresql-17-setup initdb
```

```ini
# Debian: /etc/postgresql-common/createcluster.conf
create_main_cluster = false
data_directory = '/pgdata/%v/%c'
waldir = '/pgwal/%v/%c'
initdb_options = '--data-checksums --auth-local=peer --auth-host=scram-sha-256'
```

```bash
sudo pg_createcluster 17 main --locale es_CO.UTF-8 -- --locale-provider=icu --icu-locale=es-CO
```

### 6.3. El aviso de `trust`

```text
initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.
```

```text
# pg_hba.conf resultante sin opciones de autenticación
local   all   all                 trust
host    all   all   127.0.0.1/32  trust
host    all   all   ::1/128       trust
```

En un servidor compartido, cualquier usuario del sistema podría conectarse como superusuario de la base. Debe corregirse antes de arrancar el servicio.

### 6.4. Verificar las decisiones tomadas

```bash
/usr/pgsql-17/bin/pg_controldata /pgdata/17/main | grep -E 'identifier|block size|WAL segment|checksum|state'
# Database system identifier:           7421389018355024918
# Database cluster state:               shut down
# Database block size:                  8192
# Bytes per WAL segment:                16777216
# Data page checksum version:           1        ← 0 indicaría sumas de verificación desactivadas
```

```sql
SELECT datname, pg_encoding_to_char(encoding) AS codificacion,
       datlocprovider, datlocale, datcollate, datctype, datcollversion
FROM   pg_database;
SHOW data_checksums;
SHOW wal_segment_size;
```

`datlocale` (17+; `daticulocale` en versiones anteriores) muestra la configuración regional del proveedor ICU o `builtin`, y `datcollversion` la versión de la intercalación registrada.

### 6.5. Activar sumas de verificación en un clúster existente

```bash
sudo systemctl stop postgresql-17
sudo -u postgres /usr/pgsql-17/bin/pg_checksums --enable --progress -D /var/lib/pgsql/17/data
# ... recorre todos los archivos de datos ...
# Checksum operation completed
# Data checksum version: 1
# Checksums enabled in cluster
sudo systemctl start postgresql-17
```

Requiere una parada proporcional al tamaño del clúster; en configuraciones con réplicas físicas, todos los nodos deben coincidir.

### 6.6. Base con intercalación lingüística en un clúster con intercalación estable

```sql
-- Clúster creado con builtin C.UTF-8; una tabla con una columna que se ordena lingüísticamente
CREATE TABLE ventas.cliente (
    cliente_id bigint PRIMARY KEY,
    nombre     text COLLATE "es-CO-x-icu",     -- intercalación ICU importada por initdb
    codigo     text                           -- intercalación por defecto (estable)
);

SELECT nombre FROM ventas.cliente ORDER BY nombre;   -- orden lingüístico en español
SELECT collname, collprovider, collversion FROM pg_collation WHERE collname LIKE 'es-CO%';
```

### 6.7. Una base con otra configuración regional

```sql
CREATE DATABASE informes_en
    TEMPLATE template0
    ENCODING 'UTF8'
    LOCALE_PROVIDER icu ICU_LOCALE 'en-US'
    LOCALE 'en_US.UTF-8';
```

Solo desde `template0` se puede crear una base con una configuración regional distinta de la de `template1`.

---

## 7. Enfoque profesional DBA

- **Tratar las opciones de `initdb` como decisiones de arquitectura**, documentadas en el estándar de instalación y aplicadas por automatización.
- **Elegir codificación `UTF8`** y decidir la **configuración regional y el proveedor de intercalación** con los equipos de aplicación, considerando el orden que necesitan los usuarios y la estabilidad ante actualizaciones del sistema operativo.
- **Activar las sumas de verificación** (o verificar que están activas en la 18) y mantener la coherencia entre clústeres que se actualizan con `pg_upgrade`.
- **No dejar nunca `trust`**: usar `peer` para conexiones locales y `scram-sha-256` para TCP desde la creación.
- **Separar el WAL** desde la inicialización con `--waldir`.
- **Usar los envoltorios de la distribución** de forma coherente con sus servicios, o, si se ejecuta `initdb` directamente, ajustar servicios, rutas y SELinux.
- **Verificar** cada clúster creado (`pg_controldata`, `pg_database`, `data_checksums`, `wal_segment_size`, `pg_hba.conf`) y registrar el resultado.
- **Saber qué se puede cambiar después** y con qué coste (sumas de verificación con parada, configuración regional solo con migración de datos).

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| `initdb` sin opciones de autenticación | `trust` para conexiones locales | `--auth-local`, `--auth-host` |
| Configuración regional heredada del entorno del proceso (por ejemplo, `POSIX` en un servicio) | Codificación `SQL_ASCII` u orden no deseado | Indicar explícitamente `--encoding` y `--locale` |
| `SQL_ASCII` | Datos con codificaciones mezcladas irrecuperables | `UTF8` |
| Intercalación libc por defecto sin plan para las actualizaciones del SO | Índices de texto desordenados tras cambiar glibc | Proveedor estable por defecto, ICU explícito, plan de `REINDEX` |
| Configuración regional no generada en el sistema | `initdb` falla | Generar la configuración regional (`localedef`, paquetes de idioma) |
| Sumas de verificación desactivadas | Corrupción silenciosa no detectada | `--data-checksums` (por defecto en la 18) |
| Sumas de verificación distintas entre clústeres antiguo y nuevo | `pg_upgrade` falla | Alinear al crear el nuevo |
| Ejecutar como `root` | Error; o archivos con propietario incorrecto si se copia después | Ejecutar como `postgres` |
| Directorio no vacío | `initdb` se niega | Directorio dedicado |
| `--no-sync` en producción | Riesgo ante caída inmediata tras la creación | Solo en pruebas |
| `--wal-segsize` no estándar sin motivo | Herramientas o procedimientos que suponen 16 MB | Documentar y verificar compatibilidad |
| Archivo de contraseña del superusuario olvidado | Credencial expuesta | Eliminarlo o protegerlo tras la creación |
| Clúster creado automáticamente por paquetes (Debian) | Opciones no deseadas | `create_main_cluster = false` o recrearlo |

---

## 9. Resumen conceptual

- **`initdb`** crea un clúster vacío: directorios, `PG_VERSION`, `pg_control` (con un **identificador del sistema** nuevo), el catálogo de `template1` construido en **modo *bootstrap*** a partir de `postgres.bki`, los pasos posteriores en modo de usuario único (superusuario, vistas, `information_schema`, intercalaciones, PL/pgSQL), las bases `template0` y `postgres`, y los archivos de configuración con algunos valores ajustados al sistema.
- Se ejecuta como el **usuario propietario** (nunca `root`) sobre un directorio vacío; los envoltorios de las distribuciones (`postgresql-NN-setup` con `PGSETUP_INITDB_OPTIONS`; `pg_createcluster` con `createcluster.conf`) lo integran con servicios y rutas.
- Sus opciones fijan decisiones **duraderas**: **codificación** (`UTF8`, nunca `SQL_ASCII`), **configuración regional** (`LC_COLLATE` y `LC_CTYPE` no se cambian en bases existentes), **proveedor de intercalación** (libc, ICU, `builtin` desde 17, con distinta estabilidad ante actualizaciones del SO), **sumas de verificación** (activas por defecto en la 18; cambio posterior solo con el clúster detenido), **tamaño de segmento de WAL** y ubicación del **WAL** (`--waldir`).
- Sin opciones de autenticación, `initdb` usa **`trust`**: debe indicarse `peer` y `scram-sha-256`.
- Las réplicas y las restauraciones físicas **no** se crean con `initdb`: heredan las propiedades del clúster de origen.
- Tras la creación se **verifican** las decisiones con `pg_controldata`, `pg_database` y los parámetros correspondientes, y se registran como parte del estándar.

---

## Referencias y documentación oficial

- [PostgreSQL — initdb](https://www.postgresql.org/docs/current/app-initdb.html)
- [PostgreSQL — Creating a Database Cluster (uso de almacenamiento secundario, sistemas de archivos)](https://www.postgresql.org/docs/current/creating-cluster.html)
- [PostgreSQL — Locale Support](https://www.postgresql.org/docs/current/locale.html)
- [PostgreSQL — Collation Support (proveedores libc, ICU y builtin)](https://www.postgresql.org/docs/current/collation.html)
- [PostgreSQL — Character Set Support (codificaciones, `SQL_ASCII`)](https://www.postgresql.org/docs/current/multibyte.html)
- [PostgreSQL — The pg_hba.conf File](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html)
- [PostgreSQL — Data Checksums](https://www.postgresql.org/docs/current/checksums.html) y [pg_checksums](https://www.postgresql.org/docs/current/app-pgchecksums.html)
- [PostgreSQL — pg_resetwal](https://www.postgresql.org/docs/current/app-pgresetwal.html)
- [PostgreSQL — pg_controldata](https://www.postgresql.org/docs/current/app-pgcontroldata.html)
- [PostgreSQL — BKI Backend Interface (archivos `.bki` y modo *bootstrap*)](https://www.postgresql.org/docs/current/bki.html)
- [PostgreSQL Yum Repository — notas sobre `postgresql-NN-setup` y `PGSETUP_INITDB_OPTIONS`](https://yum.postgresql.org/)
- [Debian — pg_createcluster(1) y createcluster.conf(5)](https://manpages.debian.org/unstable/postgresql-common/pg_createcluster.1.en.html)
- [Docker Hub — Imagen oficial `postgres` (variables `POSTGRES_INITDB_ARGS`, `POSTGRES_INITDB_WALDIR`)](https://hub.docker.com/_/postgres)

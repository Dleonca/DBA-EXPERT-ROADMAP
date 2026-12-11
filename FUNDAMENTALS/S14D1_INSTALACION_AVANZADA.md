# Instalación avanzada de PostgreSQL

> **Mes 4 — Administración avanzada de PostgreSQL.**
> **Alcance de este documento:** la arquitectura de PostgreSQL se estudió en [S3D1](S3D1_PostgreSQL_Arquitectura.md) y la preparación del sistema operativo en la Semana 9 ([S9D1](S9D1_LINUX_KERNEL.md) a [S9D5](S9D5_MEMORIA_CPU.md)). Este documento aborda la **instalación de PostgreSQL en entornos profesionales**: la **política de versiones** (versiones mayores y menores, ciclo de soporte, calendario de publicaciones); los **métodos de instalación** (paquetes de la distribución, repositorios oficiales del proyecto **PGDG**, compilación desde el código fuente, contenedores y operadores de Kubernetes, servicios gestionados en la nube) y sus diferencias; la **organización de los paquetes** en las familias Red Hat y Debian; la **compilación** y sus opciones (bibliotecas opcionales, tamaño de bloque y de segmento, opciones de depuración, sistemas de construcción); la **planificación previa** (sistema operativo, almacenamiento y volúmenes, configuración regional, intercalaciones y la elección del proveedor, sumas de verificación, usuarios, seguridad); la **convivencia de varias versiones**, las actualizaciones menores y la preparación de las mayores; la **verificación** de una instalación; y la **automatización** y estandarización. La creación del clúster de base de datos con `initdb`, la gestión de varios clústeres, el control del servicio con `pg_ctl` y `systemd`, y la estructura de directorios y archivos se estudian en los días siguientes: [S14D2](S14D2_CLUSTERS.md), [S14D3](S14D3_INITDB.md), [S14D4](S14D4_PG_CTL_SYSTEMD.md) y [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md). Versiones de referencia: **PostgreSQL 17**, con notas sobre la **18**; distribuciones de las familias RHEL 8/9 (Oracle Linux, Rocky, AlmaLinux) y Debian/Ubuntu.

---

## 1. Introducción

Instalar PostgreSQL en un equipo de pruebas consiste en un par de comandos. Instalarlo en **producción** es un proceso de ingeniería con consecuencias que duran años:

- La **fuente** de los paquetes determina qué versiones están disponibles, con qué rapidez llegan las correcciones de seguridad y cómo se actualizará el sistema.
- Las decisiones tomadas **antes** de crear el clúster (configuración regional, intercalación, codificación, sumas de verificación, tamaño de segmento de WAL, ubicación de los datos) son difíciles o imposibles de cambiar después sin volcar y recargar los datos.
- La **preparación del sistema operativo** (memoria, páginas enormes, sistema de archivos, límites, seguridad) condiciona la estabilidad y el rendimiento.
- La **convivencia de versiones** y la estrategia de actualización deben planificarse desde el primer día, porque cada versión mayor tiene un soporte limitado.
- Una instalación **no reproducible** (hecha a mano, distinta en cada servidor) se convierte en un riesgo operativo: los servidores divergen, los incidentes no se pueden reproducir y las actualizaciones fallan de forma imprevista.

Para el DBA, la instalación avanzada es la base de todo lo que se administra después: configuración ([Semana 15](../calendario.md)), copias de seguridad, replicación y alta disponibilidad se construyen sobre ella.

---

## 2. Fundamentos y conceptos

### 2.1. Versiones de PostgreSQL

Desde PostgreSQL 10, el número de versión tiene **dos partes**:

| Parte | Ejemplo | Significado |
| --- | --- | --- |
| **Versión mayor** | `17` en `17.4` | Nuevas funcionalidades; puede cambiar el **formato interno** de los archivos de datos y del catálogo. Pasar de una mayor a otra requiere un **procedimiento de actualización** (`pg_upgrade`, volcado y recarga, o replicación lógica) |
| **Versión menor** | `4` en `17.4` | Correcciones de errores y de seguridad, **sin** cambios de formato ni de funcionalidad (salvo excepciones documentadas). Se aplica sustituyendo los binarios y reiniciando |

Antes de la versión 10, la versión mayor tenía dos números (`9.6`), lo que todavía aparece en sistemas antiguos.

### 2.2. Ciclo de publicación y soporte

| Aspecto | Política del proyecto |
| --- | --- |
| Versiones mayores | Aproximadamente **una al año** (habitualmente en septiembre u octubre) |
| Versiones menores | Al menos **trimestrales** (febrero, mayo, agosto y noviembre), más publicaciones extraordinarias por problemas de seguridad graves o regresiones |
| **Soporte** | Cada versión mayor recibe versiones menores durante **5 años** desde su publicación; después queda sin soporte (*EOL*, fin de vida) |
| Recomendación del proyecto | Ejecutar siempre la **última versión menor** de la versión mayor en uso; las menores son acumulativas y se recomienda no quedarse atrás |
| Licencia | **Licencia PostgreSQL** (permisiva, similar a BSD/MIT): sin costes de licencia ni restricciones de uso |

Consecuencias para la planificación:

- Una instalación nueva debería usar una versión mayor **reciente** (para disponer del máximo tiempo de soporte), pero con al menos una o dos versiones menores publicadas en entornos conservadores.
- Hay que planificar una **actualización mayor** antes del fin de soporte (como máximo cada 5 años, a menudo con más frecuencia para aprovechar mejoras).
- Las versiones menores deben aplicarse con **regularidad**: muchas corrigen fallos que pueden provocar corrupción de datos o vulnerabilidades.

### 2.3. Distribuciones de PostgreSQL

| Fuente | Descripción |
| --- | --- |
| **Proyecto PostgreSQL (comunidad)** | El código fuente oficial y los paquetes del **PostgreSQL Global Development Group** (PGDG) |
| Paquetes de las distribuciones Linux | Versiones empaquetadas por Red Hat, Debian, Ubuntu, SUSE, con su propio calendario |
| Distribuciones comerciales o empresariales | Variantes con soporte, herramientas o funcionalidades adicionales (por ejemplo, EDB Postgres Advanced Server, Percona Distribution for PostgreSQL); se basan en PostgreSQL pero no son el producto de la comunidad |
| Servicios gestionados | Amazon RDS/Aurora, Azure Database for PostgreSQL, Google Cloud SQL/AlloyDB, OCI Database with PostgreSQL y otros: el proveedor instala y administra el motor (con limitaciones de acceso al sistema operativo y de extensiones) |

Este documento se centra en PostgreSQL de la comunidad instalado en servidores administrados por la organización.

### 2.4. Métodos de instalación

| Método | Ventajas | Inconvenientes | Uso típico |
| --- | --- | --- | --- |
| **Paquetes de la distribución** (repositorios del sistema operativo) | Integrados con el sistema, soporte del proveedor del SO | Pocas versiones disponibles (a menudo una sola, y no la más reciente); actualizaciones menores ligadas al calendario de la distribución | Sistemas que exigen solo software del proveedor del SO |
| **Repositorios PGDG** (`yum.postgresql.org`, `apt.postgresql.org`) | Todas las versiones mayores con soporte, últimas versiones menores rápidamente, extensiones empaquetadas, varias versiones en paralelo | Repositorio externo que hay que configurar y, en entornos aislados, replicar | **La opción habitual en servidores propios** |
| **Compilación desde el código fuente** | Control total de opciones, versiones de desarrollo, parches propios | Mantenimiento propio de actualizaciones y dependencias, integración con el sistema a cargo del equipo | Necesidades especiales, desarrollo de extensiones, plataformas sin paquetes |
| **Contenedores** (imagen oficial `postgres` de Docker Hub u otras) | Reproducibilidad, despliegue rápido | Gestión del almacenamiento persistente, de la memoria compartida y de las actualizaciones mayores; la imagen debe mantenerse | Desarrollo, pruebas, plataformas basadas en contenedores |
| **Operadores de Kubernetes** (CloudNativePG, Crunchy PGO, Zalando, StackGres) | Automatización de despliegue, réplicas, copias y conmutaciones | Complejidad de la plataforma; requiere conocimiento de Kubernetes y del operador | Organizaciones con plataforma Kubernetes madura |
| **Servicio gestionado** | Sin administración del sistema operativo ni de la instalación | Menos control (parámetros, extensiones, superusuario), dependencia del proveedor | Cuando la organización prefiere delegar la plataforma |

---

## 3. Arquitectura y componentes

### 3.1. Componentes de una instalación

Una instalación de PostgreSQL (los **binarios** y archivos asociados) es independiente de los **clústeres** de base de datos (los datos), que se crean después con `initdb` ([S14D3](S14D3_INITDB.md)). Una misma instalación puede servir a varios clústeres, y en un servidor pueden convivir varias instalaciones de versiones mayores distintas ([S14D2](S14D2_CLUSTERS.md)).

| Componente | Contenido |
| --- | --- |
| **Servidor** | El ejecutable `postgres` y las utilidades de servidor (`initdb`, `pg_ctl`, `pg_resetwal`, `pg_controldata`, `pg_checksums`, `pg_upgrade`, `pg_rewind`, `pg_basebackup`...) |
| **Cliente** | `psql`, `pg_dump`, `pg_dumpall`, `pg_restore`, `pg_isready`, `createdb`, `vacuumdb`... |
| **Bibliotecas** | `libpq` (biblioteca de cliente usada por casi todos los controladores y herramientas) |
| **Módulos contrib** | Extensiones y utilidades mantenidas con el núcleo (`pg_stat_statements`, `auto_explain`, `pgcrypto`, `pg_trgm`, `postgres_fdw`, `amcheck`, `pageinspect`, `pg_buffercache`...) |
| **JIT** | Módulo de compilación en tiempo de ejecución con LLVM (opcional) |
| **Archivos de desarrollo** | Cabeceras y `pg_config` para compilar extensiones |
| **Documentación** | Manuales y páginas de manual |
| **Extensiones de terceros** | PostGIS, pgvector, TimescaleDB, pg_partman, pgaudit, pg_cron... (paquetes separados) |

### 3.2. Paquetes PGDG en la familia Red Hat

Los paquetes del repositorio PGDG para RHEL y derivadas incluyen el número de versión mayor en el nombre, lo que permite instalar varias versiones en paralelo:

| Paquete | Contenido |
| --- | --- |
| `postgresql17` | Cliente y utilidades |
| `postgresql17-server` | Servidor |
| `postgresql17-libs` | Bibliotecas compartidas (`libpq`) |
| `postgresql17-contrib` | Módulos contrib |
| `postgresql17-llvmjit` | Soporte de JIT |
| `postgresql17-devel` | Cabeceras para compilar extensiones |
| `postgis35_17`, `pgvector_17`, `pg_cron_17`... | Extensiones compiladas para esa versión mayor |

| Elemento | Ubicación por defecto |
| --- | --- |
| Binarios | `/usr/pgsql-17/bin/` (no en el `PATH` por defecto; se enlazan algunos clientes mediante `alternatives`) |
| Bibliotecas y extensiones | `/usr/pgsql-17/lib/`, `/usr/pgsql-17/share/extension/` |
| Directorio de datos por defecto | `/var/lib/pgsql/17/data/` |
| Servicio de `systemd` | `postgresql-17.service` |
| Script de inicialización | `/usr/pgsql-17/bin/postgresql-17-setup initdb` |
| Usuario del sistema | `postgres` (directorio personal `/var/lib/pgsql`) |
| Configuración | **Dentro del directorio de datos** (`postgresql.conf`, `pg_hba.conf`, `pg_ident.conf`) |

En RHEL 8 y 9, la distribución incluye un **módulo** de PostgreSQL en sus propios repositorios (AppStream); para usar el repositorio PGDG hay que **desactivar ese módulo** (`dnf -qy module disable postgresql`) y evitar mezclar ambas fuentes.

### 3.3. Paquetes PGDG en la familia Debian

El repositorio `apt.postgresql.org` y los paquetes de Debian/Ubuntu usan la infraestructura **`postgresql-common`**, que gestiona varias versiones y varios clústeres de forma integrada:

| Elemento | Descripción |
| --- | --- |
| Paquetes | `postgresql-17` (servidor, incluidos los módulos contrib), `postgresql-client-17`, `libpq5`, `postgresql-server-dev-17`, extensiones `postgresql-17-postgis-3`, `postgresql-17-pgvector`... |
| Binarios | `/usr/lib/postgresql/17/bin/` |
| **Configuración** | **Separada de los datos**: `/etc/postgresql/17/main/` (`postgresql.conf`, `pg_hba.conf`, `pg_ident.conf`, `pg_ctl.conf`, `start.conf`) |
| Datos | `/var/lib/postgresql/17/main/` |
| Clúster por defecto | Al instalar el paquete del servidor se **crea automáticamente** un clúster llamado `main` (comportamiento configurable en `/etc/postgresql-common/createcluster.conf`) |
| Herramientas | `pg_lsclusters`, `pg_createcluster`, `pg_ctlcluster`, `pg_dropcluster`, `pg_upgradecluster`, `pg_conftool` |
| Envoltorio de clientes | `pg_wrapper`: `psql` y otros clientes ejecutan la versión adecuada al clúster indicado (`--cluster 17/main`) |
| Servicios | `postgresql@17-main.service` (unidad plantilla por clúster) |

Las diferencias entre ambas familias (configuración dentro o fuera del directorio de datos, creación automática del clúster, herramientas de gestión) son una fuente habitual de confusión en organizaciones con servidores de ambas.

### 3.4. Opciones de compilación

Al compilar desde el código fuente, la configuración (con `configure` de Autoconf o con **Meson**, sistema de construcción soportado desde PostgreSQL 16) determina qué funcionalidades incluye la instalación:

| Opción (Autoconf) | Funcionalidad | Consideración |
| --- | --- | --- |
| `--prefix=/ruta` | Directorio de instalación | Incluir la versión mayor en la ruta para permitir varias versiones |
| `--with-openssl` | TLS, `pgcrypto` completo, SCRAM con *channel binding* | Imprescindible en producción |
| `--with-icu` | Intercalaciones ICU | Activado por defecto desde PostgreSQL 16 (se desactiva con `--without-icu`) |
| `--with-llvm` | Compilación JIT | Requiere LLVM/Clang |
| `--with-systemd` | Notificación de estado a `systemd` (`Type=notify`) | Recomendado en Linux con `systemd` ([S14D4](S14D4_PG_CTL_SYSTEMD.md)) |
| `--with-lz4`, `--with-zstd` | Compresión de TOAST, WAL y copias base | Recomendado |
| `--with-libxml`, `--with-libxslt` | Tipo y funciones XML | Según necesidad |
| `--with-uuid=e2fs\|ossp\|bsd` | Módulo `uuid-ossp` | Según necesidad |
| `--with-pam`, `--with-ldap`, `--with-gssapi` | Métodos de autenticación externos | Según la integración con la organización |
| `--with-selinux` | Módulo `sepgsql` | Raro |
| `--with-liburing` | Método de E/S asíncrona `io_uring` en Linux (PostgreSQL 18) | Según la plataforma |
| `--enable-debug` | Símbolos de depuración (sin coste en tiempo de ejecución) | Útil para diagnosticar caídas |
| `--enable-cassert` | Aserciones internas | **Solo** para desarrollo: muy costoso |
| `--with-blocksize`, `--with-wal-blocksize` | Tamaño de página de datos y de WAL (8 kB por defecto) | Fijado al compilar; cambiarlo hace la instalación incompatible con las estándar y con muchas herramientas; casi nunca se modifica |
| `--with-segsize` | Tamaño de los archivos de segmento de tablas (1 GB) | Casi nunca se modifica |

El tamaño de los **segmentos de WAL** (16 MB por defecto) ya no es una opción de compilación: desde PostgreSQL 11 se elige al crear el clúster (`initdb --wal-segsize`).

`pg_config` muestra con qué opciones se compiló una instalación (también la de los paquetes), algo esencial para diagnosticar diferencias entre servidores o para compilar extensiones compatibles.

---

## 4. Funcionamiento interno

### 4.1. Qué ocurre al instalar los paquetes

| Paso | Familia Red Hat (PGDG) | Familia Debian |
| --- | --- | --- |
| Usuario del sistema | Crea el usuario y grupo `postgres` si no existen | Igual |
| Binarios y bibliotecas | En un directorio versionado | En un directorio versionado |
| Unidad de `systemd` | Instala `postgresql-17.service` (sin habilitar ni iniciar) | Instala `postgresql@.service` y `postgresql.service` |
| Clúster | **No** se crea: hay que inicializarlo | **Se crea** `17/main` y se **inicia** automáticamente |
| Configuración de la base | En el directorio de datos tras la inicialización | En `/etc/postgresql/17/main/` |

En Debian, que el clúster se cree automáticamente con la configuración regional del sistema en el momento de la instalación es cómodo, pero puede no coincidir con lo planificado (codificación, intercalación, ubicación, sumas de verificación). En entornos de producción, es habitual **desactivar la creación automática** o eliminar el clúster por defecto y crear el definitivo con los parámetros decididos.

### 4.2. Actualizaciones menores

Una actualización menor sustituye los binarios por los de la nueva versión menor de la **misma** versión mayor:

1. Leer las **notas de la versión** de todas las versiones menores intermedias: algunas exigen acciones adicionales tras la actualización (por ejemplo, reconstruir ciertos índices afectados por un error corregido).
2. Actualizar los paquetes (`dnf update postgresql17*`, `apt upgrade`), incluidas las **extensiones** compiladas para esa versión mayor.
3. **Reiniciar** el servidor: los procesos en ejecución siguen usando los binarios antiguos hasta el reinicio. En configuraciones con réplicas, se actualizan primero las réplicas y después el primario (o se conmuta).
4. Ejecutar las acciones adicionales indicadas en las notas, si las hay.

No hay cambios en los archivos de datos: la vuelta atrás consiste en reinstalar los binarios anteriores.

### 4.3. Actualizaciones mayores: lo que hay que prever en la instalación

Una actualización mayor requiere que convivan los **binarios de ambas versiones**:

| Método | Requisitos de instalación |
| --- | --- |
| **`pg_upgrade`** | Binarios de la versión antigua y de la nueva en el mismo servidor; las **mismas extensiones** (en versiones compatibles) instaladas para la nueva versión; nuevo clúster inicializado con parámetros compatibles (codificación, configuración regional, sumas de verificación) |
| Volcado y recarga (`pg_dump`/`pg_restore`) | La versión nueva en el destino; usar el `pg_dump` de la versión **nueva** |
| Replicación lógica | Dos servidores (o clústeres) con versiones distintas; tiempo de inactividad mínimo |

Por eso los repositorios PGDG y la organización de directorios **versionados** son tan útiles: permiten instalar la versión nueva junto a la antigua sin conflictos. Los detalles de las actualizaciones mayores se estudiarán en el módulo correspondiente.

### 4.4. Configuración regional, intercalaciones y bibliotecas del sistema

La **intercalación** (*collation*) define el orden de las cadenas de texto y, por tanto, el orden de las entradas en los **índices** sobre columnas de texto. PostgreSQL puede obtenerla de tres **proveedores**:

| Proveedor | Origen | Consideraciones |
| --- | --- | --- |
| **libc** | Biblioteca C del sistema operativo (glibc) | Tradicional. Las reglas de ordenación pueden **cambiar entre versiones de glibc**: el caso conocido es glibc 2.28 (RHEL 8, Debian 10), que cambió el orden de muchas cadenas; los índices creados con la versión anterior quedan **desordenados** respecto a la nueva, lo que provoca resultados incorrectos y violaciones de unicidad no detectadas hasta reconstruirlos |
| **ICU** | Biblioteca ICU | Reglas más ricas y consistentes entre plataformas; también versionadas: un cambio de versión de ICU puede requerir reconstruir índices |
| **builtin** (17+) | Implementado en PostgreSQL | Intercalaciones `C` y `C.UTF-8` (y en la 18, `PG_UNICODE_FAST`) independientes de bibliotecas externas: orden por punto de código, estable entre plataformas y versiones |

PostgreSQL registra la **versión de la intercalación** con la que se creó cada base (y cada intercalación) y emite advertencias si la biblioteca del sistema informa de otra versión (`ALTER DATABASE ... REFRESH COLLATION VERSION` tras reconstruir los índices afectados).

Implicaciones para la instalación:

- La **actualización del sistema operativo** (o el traslado de un clúster a otro servidor mediante replicación física o copia de archivos) con una versión distinta de glibc o ICU es una operación de riesgo para los índices de texto.
- La elección de configuración regional, codificación (**UTF-8** en casi todos los casos) e intercalación se hace al crear el clúster y cada base ([S14D3](S14D3_INITDB.md)), pero la plataforma (versión del SO, bibliotecas) se decide al instalar.

### 4.5. Memoria compartida y el sistema operativo

| Aspecto | Comportamiento y recomendación |
| --- | --- |
| Segmento de memoria compartida | Desde PostgreSQL 9.3, la memoria compartida principal se reserva con `mmap` anónimo; los límites antiguos `SHMMAX`/`SHMALL` casi nunca requieren ajuste |
| **Páginas enormes** (*huge pages*) | Reducen el coste de las tablas de páginas con `shared_buffers` grandes. `huge_pages = try` (por defecto) o `on`; el número de páginas necesario se obtiene con `postgres -D ... -C shared_memory_size_in_huge_pages` (15+) y se reserva con `vm.nr_hugepages` ([S9D5](S9D5_MEMORIA_CPU.md)) |
| Páginas enormes transparentes (THP) | Se recomienda desactivarlas para servidores de bases de datos por la latencia que puede causar su compactación |
| *Overcommit* y OOM killer | Con `vm.overcommit_memory = 2` (y `vm.overcommit_ratio` adecuado) se reduce el riesgo de que el kernel termine procesos de PostgreSQL; si el OOM killer termina un proceso de servidor, el *postmaster* reinicia todos los procesos (caída de todas las sesiones). Alternativa o complemento: proteger el *postmaster* con `OOMScoreAdjust` en la unidad de `systemd` |
| `RemoveIPC` de `systemd-logind` | Si el usuario `postgres` no es un usuario de sistema, `systemd` puede eliminar sus semáforos y memoria compartida al cerrar sus sesiones, provocando fallos; el usuario debe crearse como **usuario de sistema** (lo hacen los paquetes) o desactivarse `RemoveIPC` |

---

## 5. Conceptos técnicos importantes

### 5.1. Planificación previa a la instalación

| Área | Decisiones | Referencias |
| --- | --- | --- |
| **Versión** | Versión mayor (soporte restante, funcionalidades necesarias, compatibilidad de extensiones y aplicaciones); política de actualización menor | Sección 2.2 |
| **Fuente de paquetes** | PGDG, distribución, compilación; réplica interna del repositorio en entornos sin acceso a Internet | Sección 2.4 |
| **Sistema operativo** | Distribución y versión soportadas, parámetros del kernel, límites, páginas enormes, THP, *overcommit*, *swap*, sincronización horaria (chrony), NUMA | [S9D1](S9D1_LINUX_KERNEL.md), [S9D5](S9D5_MEMORIA_CPU.md) |
| **Almacenamiento** | Volúmenes separados para datos, **WAL**, archivos temporales y registros; sistema de archivos (XFS o ext4), opciones de montaje (`noatime`), tamaño y crecimiento, rendimiento de sincronización | [S9D4](S9D4_ARCHIVOS_FILESYSTEM.md), [S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md) |
| **Seguridad** | Usuario `postgres` sin acceso interactivo directo, permisos de directorios, SELinux (contextos para directorios no estándar), cortafuegos, TLS | [S9D3](S9D3_USUARIOS_PERMISOS.md), [S10D4](S10D4_SSH_FIREWALL.md), [S10D5](S10D5_TLS_CERTIFICADOS.md) |
| **Clúster** | Codificación, configuración regional, proveedor de intercalación, sumas de verificación, tamaño de segmento de WAL, métodos de autenticación iniciales | [S14D3](S14D3_INITDB.md) |
| **Extensiones** | Qué extensiones necesitan las aplicaciones y la operación (monitoreo, auditoría, programación de tareas), y su disponibilidad para la versión elegida | Sección 3.1 |
| **Topología** | Número de clústeres por servidor, puertos, réplicas, herramientas de alta disponibilidad y copias | [S14D2](S14D2_CLUSTERS.md) |

### 5.2. Separación de volúmenes

| Volumen | Contenido | Motivo de separarlo |
| --- | --- | --- |
| Datos (`PGDATA`) | Tablas, índices, catálogo | Capacidad y rendimiento de E/S aleatoria |
| **WAL** (`pg_wal`) | Registro de transacciones | E/S secuencial y sensible a la latencia de sincronización; si se llena, el servidor se **detiene** (con un volumen propio, el crecimiento de los datos no lo afecta, y viceversa) |
| Temporales | Ordenaciones y *hash* en disco (`temp_tablespaces`) | Aislar picos de uso |
| Registros | Log del servidor | Evitar que un log desbordado llene el volumen de datos |
| Archivado de WAL / copias | Destino de `archive_command` y copias base | Normalmente en otro servidor o almacenamiento |

El WAL se ubica en otro volumen indicándolo al crear el clúster (`initdb --waldir`) o mediante un enlace simbólico (con el servidor detenido) ([S14D5](S14D5_DIRECTORIOS_ARCHIVOS.md)).

### 5.3. Sumas de verificación de datos

Las **sumas de verificación de página** (`data_checksums`) detectan la corrupción silenciosa del almacenamiento ([S11D2](S11D2_ACID.md), sección 5.3). Se deciden al crear el clúster:

| Versión | Comportamiento por defecto |
| --- | --- |
| Hasta PostgreSQL 17 | **Desactivadas** salvo `initdb --data-checksums` (o activación posterior con `pg_checksums` con el clúster detenido) |
| PostgreSQL 18 | **Activadas** por defecto (se desactivan con `--no-data-checksums`) |

Para `pg_upgrade`, el clúster antiguo y el nuevo deben coincidir en este ajuste; al actualizar a la 18 un clúster sin sumas de verificación, hay que crear el nuevo con `--no-data-checksums` (o activarlas previamente en el antiguo).

### 5.4. Entornos sin acceso a Internet

En muchos centros de datos, los servidores de bases de datos no tienen acceso a Internet. Opciones:

| Opción | Descripción |
| --- | --- |
| **Réplica interna del repositorio** | Herramientas como `reposync`/Pulp/Satellite (Red Hat) o `aptly`/`apt-mirror` (Debian) mantienen una copia del repositorio PGDG en la red interna |
| Repositorio de artefactos | Nexus, Artifactory u otros con proxy de los repositorios |
| Paquetes descargados manualmente | Para casos puntuales; difícil de mantener actualizado |

En todos los casos se mantiene la **verificación de firmas** de los paquetes con las claves GPG del proyecto, y el proceso de actualización periódica del repositorio interno forma parte de la gestión de parches.

### 5.5. Contenedores y Kubernetes: consideraciones

| Aspecto | Consideración |
| --- | --- |
| Persistencia | El directorio de datos debe estar en un **volumen persistente**, nunca en la capa del contenedor |
| Memoria compartida | Docker asigna 64 MB a `/dev/shm` por defecto; PostgreSQL usa `/dev/shm` para la memoria compartida dinámica (consultas paralelas): hay que ampliarlo (`--shm-size`) |
| Límites de memoria | Los límites de memoria del contenedor (cgroups) provocan la terminación por falta de memoria si `shared_buffers` + `work_mem` × conexiones los superan |
| Versiones y extensiones | La imagen fija la versión menor y las extensiones disponibles; hay que reconstruirla para actualizar |
| Actualizaciones mayores | No basta con cambiar la etiqueta de la imagen: el formato de datos cambia (se necesita `pg_upgrade` o el mecanismo del operador) |
| Operadores | Gestionan réplicas, copias, conmutaciones y actualizaciones; el DBA debe conocer tanto PostgreSQL como el operador |

### 5.6. Automatización y estandarización

| Práctica | Objetivo |
| --- | --- |
| **Infraestructura como código** (Ansible, Terraform, Salt, Puppet) | Instalaciones idénticas y reproducibles; cambios revisados en control de versiones |
| Imágenes base (*golden images*) | Sistema operativo ya preparado (parámetros, paquetes, seguridad) |
| Estándar documentado | Versiones, rutas, puertos, nombres de clústeres, parámetros base, extensiones, usuarios |
| Verificación automática tras la instalación | Comprobar versión, opciones de compilación, extensiones, parámetros del SO, permisos, servicio |
| Inventario | Qué versión y qué clústeres hay en cada servidor, con fecha de fin de soporte |

---

## 6. Ejemplos ilustrativos

### 6.1. Instalación desde el repositorio PGDG en RHEL 9 y derivadas

```bash
# Repositorio PGDG (incluye la clave GPG para verificar los paquetes)
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm

# Desactivar el módulo de PostgreSQL de la distribución para no mezclar fuentes
sudo dnf -qy module disable postgresql

# Servidor, contrib y JIT de la versión 17
sudo dnf install -y postgresql17-server postgresql17-contrib postgresql17-llvmjit

# Inicializar el clúster por defecto y habilitar el servicio (el detalle de initdb, en S14D3)
sudo /usr/pgsql-17/bin/postgresql-17-setup initdb
sudo systemctl enable --now postgresql-17
```

Tras estos pasos existe un clúster en `/var/lib/pgsql/17/data` con los parámetros por defecto del script de inicialización. En producción, se suelen definir antes las opciones de `initdb` (sección 6.5) y la ubicación de los datos.

### 6.2. Instalación desde el repositorio PGDG en Debian/Ubuntu

```bash
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh      # configura el repositorio y su clave

# Evitar la creación automática del clúster 'main' para crearlo después con los parámetros decididos
echo "create_main_cluster = false" | sudo tee -a /etc/postgresql-common/createcluster.conf

sudo apt install -y postgresql-17 postgresql-17-pgvector
pg_lsclusters
# Ver Cluster Port Status Owner Data directory Log file     ← vacío: ningún clúster creado todavía
```

### 6.3. Varias versiones en el mismo servidor

```bash
# RHEL: dos versiones mayores instaladas en paralelo (por ejemplo, para pg_upgrade)
rpm -qa | grep -E '^postgresql1[67]-server'
# postgresql16-server-16.8-1PGDG.rhel9.x86_64
# postgresql17-server-17.4-1PGDG.rhel9.x86_64
ls -d /usr/pgsql-*
# /usr/pgsql-16  /usr/pgsql-17

# Debian: clústeres de distintas versiones gestionados por postgresql-common
pg_lsclusters
# Ver Cluster Port Status Owner    Data directory               Log file
# 16  main    5432 online postgres /var/lib/postgresql/16/main  /var/log/postgresql/postgresql-16-main.log
# 17  main    5433 online postgres /var/lib/postgresql/17/main  /var/log/postgresql/postgresql-17-main.log
```

Salidas ilustrativas. Cada versión tiene sus binarios, su servicio y su puerto.

### 6.4. Opciones de compilación de una instalación

```bash
/usr/pgsql-17/bin/pg_config --version
# PostgreSQL 17.4

/usr/pgsql-17/bin/pg_config --configure | tr ' ' '\n' | grep -E 'with|enable' | head
# '--with-icu' '--with-llvm' '--with-perl' '--with-python' '--with-tcl' '--with-openssl'
# '--with-pam' '--with-gssapi' '--with-ldap' '--with-selinux' '--with-systemd' '--with-lz4' '--with-zstd' ...

/usr/pgsql-17/bin/pg_config --sharedir --pkglibdir
# /usr/pgsql-17/share
# /usr/pgsql-17/lib
```

### 6.5. Compilación desde el código fuente (orientativo)

```bash
# Dependencias de compilación (RHEL): compilador, readline, zlib, openssl, icu, lz4, zstd, libxml2, systemd-devel, llvm...
tar xf postgresql-17.4.tar.bz2 && cd postgresql-17.4

./configure --prefix=/opt/postgresql/17 \
            --with-openssl --with-icu --with-lz4 --with-zstd \
            --with-systemd --with-llvm --with-libxml \
            --enable-debug
make -j"$(nproc)" world-bin          # servidor, clientes y módulos contrib, sin documentación
make check                           # pruebas de regresión en una instancia temporal
sudo make install-world-bin
```

```bash
# Alternativa con Meson (16+)
meson setup build --prefix=/opt/postgresql/17 -Dssl=openssl -Dicu=enabled -Dlz4=enabled -Dzstd=enabled -Dsystemd=enabled
ninja -C build && ninja -C build install
```

Una instalación compilada queda fuera del gestor de paquetes: el equipo debe documentar las opciones, gestionar las actualizaciones menores (recompilando) y crear la unidad de `systemd`, el usuario y los directorios.

### 6.6. Preparación del sistema operativo (fragmentos)

```ini
# /etc/sysctl.d/30-postgresql.conf (valores orientativos; dependen de la memoria y la carga)
vm.overcommit_memory = 2
vm.overcommit_ratio = 90
vm.swappiness = 1
vm.dirty_background_bytes = 67108864
vm.dirty_bytes = 536870912
vm.nr_hugepages = 8400          # según shared_memory_size_in_huge_pages del clúster
```

```bash
# Páginas enormes necesarias para la configuración de un clúster (servidor detenido, PostgreSQL 15+)
/usr/pgsql-17/bin/postgres -D /var/lib/pgsql/17/data -C shared_memory_size_in_huge_pages
# 8396

# Desactivar las páginas enormes transparentes (persistente mediante tuned, parámetro del kernel o unidad de systemd)
cat /sys/kernel/mm/transparent_hugepage/enabled
# always madvise [never]
```

```text
# Montaje de volúmenes separados (/etc/fstab)
/dev/mapper/vg_pg-datos   /pgdata   xfs  defaults,noatime  0 0
/dev/mapper/vg_pg-wal     /pgwal    xfs  defaults,noatime  0 0
```

Los valores de *overcommit* y de escritura diferida son orientativos: dependen de la memoria total, de la carga y de las recomendaciones vigentes ([S9D5](S9D5_MEMORIA_CPU.md)); deben probarse antes de generalizarse.

### 6.7. SELinux con un directorio de datos no estándar

```bash
# Etiquetar los directorios propios con los tipos que espera la política de PostgreSQL
sudo semanage fcontext -a -t postgresql_db_t "/pgdata(/.*)?"
sudo semanage fcontext -a -t postgresql_db_t "/pgwal(/.*)?"
sudo restorecon -Rv /pgdata /pgwal
```

Sin este paso, el servicio no puede acceder a los directorios aunque los permisos de Unix sean correctos ([S9D3](S9D3_USUARIOS_PERMISOS.md), sección 3.6).

### 6.8. Advertencia de versión de intercalación tras actualizar el sistema operativo

```text
WARNING:  database "erp" has a collation version mismatch
DETAIL:  The database was created using collation version 2.17, but the operating system provides version 2.28.
HINT:  Rebuild all objects in this database that use the default collation and run ALTER DATABASE erp REFRESH COLLATION VERSION, or build PostgreSQL with the right library version.
```

```sql
-- Tras reconstruir los índices de texto afectados (REINDEX), registrar la nueva versión
ALTER DATABASE erp REFRESH COLLATION VERSION;
```

Este mensaje (PostgreSQL 15+ para la intercalación de la base) es la señal de que los índices sobre texto pueden estar desordenados y deben reconstruirse.

### 6.9. Contenedor para pruebas

```bash
docker run -d --name pg17 \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_pass \
  -v pg17_datos:/var/lib/postgresql/data \
  --shm-size=1g \
  -p 127.0.0.1:5432:5432 \
  postgres:17.4
```

Volumen persistente, `/dev/shm` ampliado, versión menor fijada en la etiqueta y puerto expuesto solo localmente. La contraseña se pasa mediante un archivo de secretos, no en la línea de comandos.

### 6.10. Verificación tras la instalación

```bash
# Versión del servidor en ejecución y del cliente
psql -X -c "SELECT version();"
psql --version

# Extensiones disponibles para crear
psql -X -c "SELECT name, default_version FROM pg_available_extensions WHERE name IN ('pg_stat_statements','pgcrypto','postgres_fdw','vector') ORDER BY 1;"

# Rendimiento de sincronización del volumen de WAL y precisión del reloj del sistema
/usr/pgsql-17/bin/pg_test_fsync -f /pgwal/pg_test_fsync.tmp
/usr/pgsql-17/bin/pg_test_timing
```

`pg_test_fsync` detecta almacenamiento lento o cachés que mienten ([S11D2](S11D2_ACID.md), sección 3.4); `pg_test_timing` mide el coste de leer el reloj, que afecta a `EXPLAIN ANALYZE` y a `track_io_timing`.

---

## 7. Enfoque profesional DBA

- **Definir un estándar de instalación** para la organización: versión mayor, fuente de paquetes, rutas, puertos, extensiones, parámetros del sistema operativo, usuarios y seguridad.
- **Usar los repositorios PGDG** (o una réplica interna verificada) para disponer de las últimas versiones menores y de varias versiones mayores en paralelo, sin mezclar fuentes.
- **Planificar antes de crear el clúster** las decisiones irreversibles: codificación, configuración regional, proveedor de intercalación, sumas de verificación, tamaño de segmento de WAL y ubicación de datos y WAL.
- **Preparar el sistema operativo** con los parámetros adecuados (memoria, páginas enormes, THP, *overcommit*, almacenamiento, montaje, SELinux, cortafuegos, sincronización horaria) y verificarlos.
- **Separar volúmenes** para datos, WAL, temporales y registros.
- **Gestionar el ciclo de vida de las versiones**: aplicar versiones menores con regularidad (leyendo las notas), conocer la fecha de fin de soporte de cada versión en uso y planificar las actualizaciones mayores.
- **Tratar con cuidado las actualizaciones del sistema operativo** por su impacto en las intercalaciones (glibc, ICU) y en los índices de texto.
- **Automatizar** las instalaciones y verificarlas de forma sistemática; mantener un inventario de versiones y clústeres.
- **Evaluar con criterio** contenedores, operadores y servicios gestionados, conociendo sus implicaciones de almacenamiento, memoria, actualización y control.

---

## 8. Consideraciones técnicas

| Situación | Riesgo | Consideración |
| --- | --- | --- |
| Mezclar paquetes de la distribución y de PGDG | Conflictos de bibliotecas y binarios | Una sola fuente; desactivar el módulo de la distribución en RHEL |
| Usar la versión de la distribución por comodidad | Versión antigua, actualizaciones lentas | PGDG |
| No aplicar versiones menores | Errores y vulnerabilidades conocidas sin corregir | Calendario de parches |
| Aplicar menores sin leer las notas | Acciones posteriores omitidas (reconstrucción de índices) | Revisar las notas de todas las versiones intermedias |
| Versión mayor cerca del fin de soporte | Sin correcciones de seguridad | Planificar la actualización mayor con antelación |
| Clúster creado automáticamente (Debian) con la configuración regional del sistema | Codificación o intercalación no deseadas | Desactivar la creación automática; crear el clúster con parámetros decididos |
| Actualizar glibc/ICU sin reconstruir índices de texto | Índices corruptos lógicamente, resultados incorrectos | Planificar `REINDEX`; considerar el proveedor `builtin` o ICU |
| Datos y WAL en el mismo volumen | Un volumen lleno detiene el servidor; contención de E/S | Volúmenes separados |
| Directorios no estándar sin contexto de SELinux | El servicio no arranca | `semanage fcontext` + `restorecon` |
| Usuario `postgres` no de sistema con `RemoveIPC` | Pérdida de semáforos y memoria compartida | Usuario de sistema |
| *Overcommit* por defecto y memoria justa | OOM killer y reinicio de todos los procesos | `vm.overcommit_memory = 2` o protección del *postmaster* |
| THP activadas | Latencias irregulares | Desactivarlas |
| `--enable-cassert` en producción | Rendimiento muy degradado | Solo en desarrollo |
| Tamaño de bloque no estándar | Incompatibilidad con herramientas y binarios estándar | Mantener 8 kB |
| Contenedores con `/dev/shm` de 64 MB | Errores en consultas paralelas | `--shm-size` adecuado |
| Contenedores sin volumen persistente | Pérdida de datos | Volúmenes persistentes |
| Instalaciones manuales distintas en cada servidor | Divergencias, incidentes no reproducibles | Automatización y estándar |
| Sumas de verificación distintas entre versiones (18 por defecto activadas) | `pg_upgrade` rechaza la actualización | Alinear el ajuste al crear el nuevo clúster |

---

## 9. Resumen conceptual

- PostgreSQL distingue **versiones mayores** (nuevas funcionalidades y formato interno; requieren un procedimiento de actualización) y **menores** (correcciones; se aplican sustituyendo binarios y reiniciando). Cada mayor tiene **5 años de soporte**; las menores se publican al menos trimestralmente y deben aplicarse con regularidad.
- Los **métodos de instalación** son paquetes de la distribución, **repositorios PGDG** (la opción habitual en servidores propios), compilación, contenedores, operadores de Kubernetes y servicios gestionados, cada uno con su equilibrio entre control y esfuerzo.
- Una **instalación** (binarios, bibliotecas, contrib, JIT, extensiones) es independiente de los **clústeres** de datos; los directorios versionados permiten la convivencia de varias versiones mayores.
- Los paquetes PGDG difieren entre familias: en **RHEL**, binarios en `/usr/pgsql-NN`, configuración en el directorio de datos, clúster creado manualmente y servicio `postgresql-NN`; en **Debian**, `postgresql-common`, configuración en `/etc/postgresql/NN/cluster`, clúster `main` creado automáticamente y herramientas `pg_lsclusters`/`pg_ctlcluster`.
- La **compilación** fija funcionalidades (OpenSSL, ICU, LLVM, `systemd`, compresión, autenticación externa) y parámetros como el tamaño de bloque; `pg_config` muestra cómo se compiló una instalación.
- La **planificación previa** cubre versión, fuente, sistema operativo (memoria, páginas enormes, THP, *overcommit*), **volúmenes separados** (datos, WAL, temporales, registros), seguridad (SELinux, permisos, cortafuegos) y las decisiones del clúster (codificación, configuración regional, **proveedor de intercalación**, **sumas de verificación**, por defecto activadas en la 18).
- Las **intercalaciones** dependen de bibliotecas del sistema (glibc, ICU) cuyas versiones pueden cambiar el orden de los índices de texto; el proveedor **builtin** (17+) evita esa dependencia.
- La instalación profesional es **estandarizada, automatizada, verificada e inventariada**, y prevé desde el inicio las actualizaciones menores y mayores.

---

## Referencias y documentación oficial

### PostgreSQL

- [PostgreSQL — Versioning Policy](https://www.postgresql.org/support/versioning/)
- [PostgreSQL — Downloads: Linux (Red Hat family, Debian, Ubuntu)](https://www.postgresql.org/download/linux/)
- [PostgreSQL — Installation from Source Code](https://www.postgresql.org/docs/current/installation.html)
- [PostgreSQL — Building and Installation with Autoconf and Make (opciones de `configure`)](https://www.postgresql.org/docs/current/install-make.html)
- [PostgreSQL — Building and Installation with Meson](https://www.postgresql.org/docs/current/install-meson.html)
- [PostgreSQL — Server Setup and Operation (memoria compartida, *overcommit*, `RemoveIPC`, páginas enormes)](https://www.postgresql.org/docs/current/kernel-resources.html)
- [PostgreSQL — Collation Support (proveedores libc, ICU y builtin; versiones de intercalación)](https://www.postgresql.org/docs/current/collation.html)
- [PostgreSQL — Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/current/upgrading.html)
- [PostgreSQL — pg_config](https://www.postgresql.org/docs/current/app-pgconfig.html)
- [PostgreSQL — pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html) y [pg_test_timing](https://www.postgresql.org/docs/current/pgtesttiming.html)
- [PostgreSQL — Release Notes](https://www.postgresql.org/docs/release/)
- [PostgreSQL Wiki — Locale data changes (glibc 2.28)](https://wiki.postgresql.org/wiki/Locale_data_changes)

### Repositorios y empaquetado

- [PostgreSQL Yum Repository (PGDG para la familia Red Hat)](https://yum.postgresql.org/)
- [PostgreSQL APT Repository (PGDG para Debian y Ubuntu)](https://wiki.postgresql.org/wiki/Apt)
- [Debian — postgresql-common (README y herramientas `pg_*cluster`)](https://salsa.debian.org/postgresql/postgresql-common)

### Contenedores y Kubernetes

- [Docker Hub — Imagen oficial `postgres`](https://hub.docker.com/_/postgres)
- [CloudNativePG — Documentación](https://cloudnative-pg.io/documentation/)

### Sistema operativo

- [Red Hat Enterprise Linux 9 — Monitoring and managing system status and performance (tuned, páginas enormes)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/)
- [Linux Kernel — Documentation for /proc/sys/vm (`overcommit_memory`, `dirty_*`)](https://docs.kernel.org/admin-guide/sysctl/vm.html)

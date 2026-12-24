# Semana 57 · Día 3 — Contenedores, orquestación y monitoreo: Volúmenes

> **Etapa:** V — Automatización, cloud y administración empresarial
> **Módulo:** Mes 14 — Contenedores, orquestación y monitoreo
> **Tema:** Almacenamiento persistente en contenedores: volúmenes, montajes y su impacto en bases de datos
> **Tecnologías:** Docker Engine 24+ (controlador `overlay2`, volúmenes locales y plugins de volumen), Podman; imagen oficial `postgres`, imágenes de Oracle Database. El comportamiento en Docker Desktop (Windows/macOS) difiere del de Linux nativo.

---

## 1. Introducción

### 1.1 Definición

Un **volumen** es un mecanismo para que un contenedor lea y escriba datos en un almacenamiento **externo a su sistema de archivos efímero**, de modo que los datos **persistan** cuando el contenedor se detiene, se elimina o se sustituye por otro creado a partir de una imagen nueva. Docker ofrece tres tipos de montaje: **volúmenes con nombre** (gestionados por Docker), **montajes de directorio del anfitrión** (*bind mounts*) y **tmpfs** (en memoria).

### 1.2 Propósito

Para una base de datos, el volumen contiene lo más importante: el **directorio de datos** (PostgreSQL: `PGDATA` con tablas, WAL, configuración automática; Oracle: datafiles, redo logs, control files, FRA). Los volúmenes permiten:

- **Persistir** los datos más allá de la vida del contenedor.
- **Actualizar** la imagen (versión menor, parches) sin perder datos.
- **Separar** datos, WAL/redo, backups y configuración en almacenamientos distintos.
- **Controlar el rendimiento** y la fiabilidad del almacenamiento (evitando la capa de escritura del contenedor).

### 1.3 Importancia y contexto

En los días anteriores se vio que el contenedor es efímero (día 1) y que la imagen es inmutable (día 2). El **estado** de la base de datos vive en los volúmenes: su elección, permisos, rendimiento, durabilidad y protección (backups) determinan si una base de datos en contenedor es fiable. Esta lección enlaza con el almacenamiento y la E/S (S39D4) y con los backups (S40–S43), y prepara los Persistent Volumes de Kubernetes (semana 58).

---

## 2. Fundamentos y conceptos

### 2.1 Tipos de montaje

| Tipo | Sintaxis (`--mount`) | Dónde están los datos | Uso |
|---|---|---|---|
| **Volumen con nombre** | `type=volume,src=pgdata,dst=/var/lib/postgresql/data` | Área gestionada por Docker (`/var/lib/docker/volumes/<nombre>/_data` con el controlador local) | **Datos de bases de datos** en Docker; portabilidad; gestión con `docker volume` |
| **Volumen anónimo** | `type=volume,dst=...` (o `VOLUME` de la imagen sin montaje explícito) | Igual, con nombre aleatorio | Se pierde fácilmente la referencia; evitar para datos importantes |
| **Bind mount** | `type=bind,src=/datos/pg,dst=/var/lib/postgresql/data` | Directorio concreto del anfitrión | Control de la ubicación física (discos dedicados), configuración, dumps, scripts |
| **tmpfs** | `type=tmpfs,dst=/tmp,tmpfs-size=512m` | Memoria | Datos temporales; nunca datos persistentes |

La sintaxis corta `-v origen:destino[:opciones]` crea un volumen con nombre si el origen no es una ruta, o un *bind mount* si lo es (si la ruta no existe, la crea como directorio de root; `--mount` en cambio falla, lo que evita errores silenciosos).

### 2.2 Comandos de volúmenes

| Comando | Función |
|---|---|
| `docker volume create <nombre>` | Crear |
| `docker volume ls` | Listar |
| `docker volume inspect <nombre>` | Detalles (punto de montaje en el anfitrión, controlador, etiquetas) |
| `docker volume rm <nombre>` | Eliminar (**datos incluidos**) |
| `docker volume prune` | Eliminar los volúmenes **anónimos** no usados por ningún contenedor; con `-a` (`--all`), también los volúmenes **con nombre** (**peligroso**: incluye los de bases de datos cuyo contenedor se eliminó). Antes de Docker 23 eliminaba ambos por defecto |
| `docker rm -v <c>` | Eliminar el contenedor **y sus volúmenes anónimos** |

### 2.3 Capa de escritura frente a volumen

| Aspecto | Capa de escritura del contenedor | Volumen / bind mount |
|---|---|---|
| Persistencia | Se pierde al eliminar el contenedor | Independiente del contenedor |
| Rendimiento | Copy-on-write sobre overlay2: penalización en escrituras | Acceso directo al sistema de archivos del anfitrión |
| `fsync` y durabilidad | Depende del controlador de almacenamiento | La del sistema de archivos subyacente |
| Adecuado para bases de datos | **No** | **Sí** |

### 2.4 Permisos y propiedad

- El proceso de la base de datos se ejecuta con un **UID** concreto dentro del contenedor (imagen oficial de PostgreSQL Debian: `postgres` = 999; Alpine: 70; imágenes de Oracle: `oracle` = 54321).
- En un **bind mount**, el directorio del anfitrión debe pertenecer a ese **UID numérico** (el nombre de usuario del anfitrión puede ser otro) y PostgreSQL exige permisos `0700` (o `0750`) en el directorio de datos.
- Con **SELinux** (RHEL, Oracle Linux), los bind mounts requieren la etiqueta adecuada (`:Z` privada o `:z` compartida en `-v`), o el acceso será denegado.
- Con **contenedores rootless** (Podman, Docker rootless), los UID se **remapean** (namespaces de usuario): el UID del contenedor corresponde a otro UID en el anfitrión.

---

## 3. Arquitectura: almacenamiento para bases de datos en contenedores

### 3.1 Distribución de datos

```text
 PostgreSQL en contenedor
 ├── /var/lib/postgresql/data        ← volumen "pgdata"     (datos; disco con buen rendimiento)
 │     └── pg_wal  → symlink/volumen ← volumen "pgwal"      (WAL separado: opcional, initdb --waldir)
 ├── /var/lib/pgbackrest             ← volumen/bind "backups" (repositorio local: OTRO almacenamiento)
 ├── /etc/postgresql/                ← bind de solo lectura  (configuración gestionada)
 └── /dev/shm                        ← --shm-size           (memoria compartida dinámica, día 1)

 Oracle en contenedor
 ├── /opt/oracle/oradata             ← volumen (datafiles, redo, control files según la imagen)
 └── FRA / backups                   ← volumen en otro almacenamiento
```

| Principio | Motivo |
|---|---|
| Datos en volumen dedicado | Persistencia y rendimiento |
| WAL/redo en almacenamiento separado (cuando la carga lo justifica) | Separación de E/S secuencial y aleatoria (S39D4) |
| **Backups fuera del almacenamiento de los datos** | Un volumen no es un backup: si se pierde el almacenamiento, se pierden ambos |
| Configuración montada en solo lectura | Gestionada desde el repositorio (semanas 55–56) |

### 3.2 Controladores y plugins de volumen

| Opción | Descripción |
|---|---|
| Controlador `local` | Directorio en el anfitrión; admite opciones de montaje (por ejemplo, NFS: `type=nfs,o=addr=...`) |
| Plugins de volumen | Almacenamiento en red o en la nube (bloques iSCSI/FC, servicios de discos cloud) |
| Kubernetes (semana 58) | Persistent Volumes, StorageClasses y CSI sustituyen a los plugins de Docker |

**Almacenamiento en red de ficheros (NFS/SMB) para el directorio de datos**: requiere semánticas de bloqueo y `fsync` correctas; PostgreSQL y Oracle tienen requisitos específicos (Oracle documenta opciones de montaje NFS soportadas y dNFS; para PostgreSQL se desaconseja salvo configuraciones verificadas). En general, **almacenamiento de bloques** local o en red es la opción segura para datos.

### 3.3 Docker Desktop (Windows y macOS)

- Los contenedores se ejecutan en una **VM Linux**; los volúmenes con nombre viven dentro de esa VM (rendimiento aceptable).
- Los **bind mounts** desde el sistema de archivos de Windows/macOS atraviesan una capa de compartición de archivos: mucho **más lentos** y con diferencias en permisos y en la semántica de `fsync`.
- Para bases de datos en Docker Desktop: usar **volúmenes con nombre** para los datos; bind mounts solo para scripts, configuración o dumps.

---

## 4. Funcionamiento interno

### 4.1 Primer arranque e inicialización

- Si el volumen montado en el directorio de datos está **vacío**, el entrypoint de la imagen de PostgreSQL ejecuta `initdb` y los scripts de inicialización (día 2).
- Si contiene un clúster existente, **arranca** con él: las variables `POSTGRES_PASSWORD`, `POSTGRES_USER`, `POSTGRES_DB` **ya no tienen efecto** (un error habitual: cambiar la contraseña en la variable y esperar que cambie en la base de datos).
- Montar un volumen en el **directorio padre** equivocado puede hacer que la imagen cree datos en un volumen anónimo distinto: verificar con `docker inspect` que el montaje coincide con `PGDATA` (que depende de la versión de la imagen).
- La imagen de Oracle crea la base de datos en el volumen la primera vez y la reutiliza después.

### 4.2 Volúmenes y versiones de la imagen

| Cambio de imagen | Con el mismo volumen |
|---|---|
| Versión menor de PostgreSQL (17.1 → 17.2) | Funciona (mismo formato) |
| Versión mayor (16 → 17) | **No arranca** ("database files are incompatible with server"): requiere `pg_upgrade` o migración lógica |
| Cambio de variante (Debian ↔ Alpine) o de glibc | Arranca, pero con riesgo de **índices inconsistentes** por la collation (día 2) |
| Versión de Oracle | Actualización con los procedimientos de Oracle (AutoUpgrade), no con un cambio de imagen sin más |

### 4.3 Durabilidad

- La durabilidad de las transacciones depende de que `fsync` llegue al almacenamiento persistente; en un volumen local sobre un disco con caché de escritura protegida o deshabilitada, se comporta como en un servidor sin contenedores.
- Nunca desactivar `fsync` ni `full_page_writes` en contenedores con datos valiosos (solo, como mucho, en bases de datos efímeras de pruebas).
- `pg_test_fsync` dentro del contenedor mide el rendimiento real de sincronización del volumen.

### 4.4 Backups de bases de datos en contenedores

| Método | Descripción | Consideraciones |
|---|---|---|
| **Herramientas de la base de datos** (`pg_dump`, `pg_basebackup`, pgBackRest; RMAN) | Desde el propio contenedor, otro contenedor o el anfitrión | **Recomendado**: consistente y con PITR (S40–S43) |
| Copia del volumen con la base de datos **detenida** | `tar` del directorio de datos | Consistente pero requiere parada |
| Copia del volumen **en caliente** sin la herramienta | Copia de archivos mientras la base de datos escribe | **Inconsistente**: no válido como backup |
| Instantánea del almacenamiento (LVM, SAN, nube) | Atómica a nivel de bloque | Válida como copia tras caída si incluye datos y WAL en la misma instantánea atómica; mejor coordinada con `pg_backup_start`/`stop` o modo backup en Oracle |

El hecho de que los datos estén en un volumen **no** cambia los principios de backup: siguen siendo necesarios los backups con las herramientas del motor, en otro almacenamiento, probados (S51–S52).

---

## 5. Conceptos técnicos importantes

### 5.1 Pérdida accidental de datos

| Acción | Efecto |
|---|---|
| `docker rm <c>` | Elimina el contenedor; los **volúmenes con nombre** se conservan |
| `docker rm -v <c>` | Elimina también los **volúmenes anónimos** |
| `docker run --rm` sin volumen con nombre | Los datos desaparecen al detenerse |
| `docker volume prune` | Elimina los volúmenes **anónimos** no usados por ningún contenedor existente; con `-a`, también los volúmenes **con nombre** (antes de Docker 23, ambos por defecto) |
| `docker system prune --volumes` | Elimina los contenedores detenidos y otros recursos no usados, además de los volúmenes **anónimos** que queden sin usar |
| `docker compose down -v` | Elimina los volúmenes del proyecto (día 5) |

Medidas: volúmenes **con nombre** y **etiquetados** (`--label proyecto=erp-lab`), nunca `prune` sin filtros en anfitriones con bases de datos, y backups.

### 5.2 Rendimiento

| Factor | Recomendación |
|---|---|
| Capa de escritura | Nunca para datos |
| Bind mount o volumen local sobre disco dedicado | Rendimiento equivalente al nativo |
| Sistema de archivos | XFS/ext4 con opciones adecuadas (S39D4) |
| Docker Desktop | Volúmenes con nombre, no bind mounts de Windows/macOS |
| Límites de E/S | `--device-read-bps`, `--device-write-iops`, `--blkio-weight` (según cgroups) para evitar que un contenedor sature el disco |

### 5.3 Configuración y secretos montados

- Archivos de configuración (`postgresql.conf`, `pg_hba.conf`) como **bind mounts de solo lectura** (`:ro`), generados por Ansible o Compose desde el repositorio.
- Secretos (contraseñas, certificados TLS) como archivos montados con permisos restringidos (`/run/secrets/...`), nunca dentro del volumen de datos ni de la imagen.
- PostgreSQL exige que la clave privada TLS (`ssl_key_file`) tenga permisos restrictivos y pertenezca al usuario del servidor o a root: un montaje con permisos incorrectos impide arrancar con SSL.

### 5.4 Etiquetado y trazabilidad

`docker volume create --label sistema=erp --label entorno=lab --label propietario=dba pgdata_erp_lab`: las etiquetas permiten inventariar, filtrar (`docker volume ls --filter label=sistema=erp`) y evitar eliminaciones accidentales.

---

## 6. Ejemplos ilustrativos

### 6.1 Volúmenes separados para datos y WAL

```bash
docker volume create --label sistema=erp pgdata_erp
docker volume create --label sistema=erp pgwal_erp

docker run -d --name pg-erp-lab \
  --mount type=volume,src=pgdata_erp,dst=/var/lib/postgresql/data \
  --mount type=volume,src=pgwal_erp,dst=/var/lib/postgresql/wal \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
  -e POSTGRES_INITDB_ARGS="--data-checksums" \
  -e POSTGRES_INITDB_WALDIR=/var/lib/postgresql/wal/pg_wal \
  --mount type=bind,src="$PWD/secretos/pg_password",dst=/run/secrets/pg_password,readonly \
  --shm-size 1g --stop-timeout 120 \
  postgres:17.2
```

**Qué representa:** el WAL en un volumen distinto del de datos (en un anfitrión real, cada volumen estaría en un almacenamiento diferente) y `initdb` con checksums de datos. Se usa `POSTGRES_INITDB_WALDIR` (y no `--waldir` dentro de `POSTGRES_INITDB_ARGS`) porque así el entrypoint de la imagen crea ese directorio y le asigna el propietario correcto antes de `initdb`. Ambas variables solo se aplican en la primera inicialización. (La ruta de datos de la imagen puede variar según su versión.)

### 6.2 Directorio de datos en un disco dedicado (bind mount)

```bash
# En el anfitrión (disco dedicado montado en /srv/pgdata, XFS)
sudo mkdir -p /srv/pgdata/erp
sudo chown 999:999 /srv/pgdata/erp          # UID/GID de postgres en la imagen Debian
sudo chmod 700 /srv/pgdata/erp

docker run -d --name pg-erp \
  -v /srv/pgdata/erp:/var/lib/postgresql/data:Z \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
  -v "$PWD/secretos/pg_password:/run/secrets/pg_password:ro,Z" \
  postgres:17.2
```

**Qué representa:** control explícito de la ubicación física de los datos, con la propiedad numérica que espera la imagen y la etiqueta SELinux privada (`:Z`) para que el contenedor pueda acceder.

### 6.3 Backup lógico de una base de datos en contenedor

```bash
docker exec pg-erp pg_dump -U postgres -Fc -d erp > "/backups/erp_$(date +%F).dump"
docker exec -i pg-erp pg_restore -U postgres -l < "/backups/erp_$(date +%F).dump" > /dev/null \
  && echo "Dump legible"
```

**Qué representa:** el backup se hace con la herramienta del motor y se guarda **fuera** del volumen de datos (en el anfitrión o, mejor, en otro almacenamiento); la verificación con `pg_restore -l` confirma que el archivo es legible (S53D3).

### 6.4 Copia en frío de un volumen

```bash
docker stop -t 120 pg-lab
docker run --rm \
  -v pgdata_lab:/origen:ro \
  -v /backups:/destino \
  debian:bookworm-slim \
  tar -C /origen -czf "/destino/pgdata_lab_$(date +%F).tar.gz" .
docker start pg-lab
```

**Qué representa:** un contenedor auxiliar monta el volumen en solo lectura y lo archiva **con la base de datos detenida** (copia consistente). Útil para clonar un laboratorio; no sustituye a una estrategia de backup con PITR.

### 6.5 Diagnóstico de problemas de volumen

```bash
docker inspect -f '{{range .Mounts}}{{.Type}} {{.Name}} {{.Source}} -> {{.Destination}} rw={{.RW}}{{"\n"}}{{end}}' pg-erp
docker logs pg-erp 2>&1 | grep -Ei 'permission|incompatible|initdb'
# FATAL:  data directory "/var/lib/postgresql/data" has wrong ownership
# FATAL:  database files are incompatible with server   (versión mayor distinta)
docker exec pg-erp pg_test_fsync -s 2 -f /var/lib/postgresql/data/fsync_test.out
```

**Qué representa:** comprobar qué está montado y dónde, identificar los errores típicos (propiedad, versión mayor) y medir el rendimiento de sincronización del volumen.

### 6.6 Volúmenes para Oracle Database

```bash
docker volume create --label sistema=fact oradata_fact
docker volume create --label sistema=fact orafra_fact

docker run -d --name ora-fact \
  -v oradata_fact:/opt/oracle/oradata \
  -v orafra_fact:/opt/oracle/fra \
  -e ORACLE_SID=FACT -e ORACLE_PDB=FACTPDB1 \
  --shm-size 4g --stop-timeout 300 \
  container-registry.oracle.com/database/enterprise:19.3.0.0
```

**Qué representa:** datafiles y área de recuperación (FRA) en volúmenes separados. Las rutas (`/opt/oracle/oradata`), las variables y si la imagen usa otra ruta para la FRA dependen de la imagen concreta; la FRA debe configurarse en la base de datos (`db_recovery_file_dest`) para usar ese volumen.

---

## 7. Volúmenes en PostgreSQL y Oracle

| Aspecto | PostgreSQL | Oracle |
|---|---|---|
| Directorio principal | `PGDATA` (ruta según versión de la imagen) | `/opt/oracle/oradata` (según imagen) |
| Separación habitual | Datos / WAL (`--waldir`) / repositorio de backups | Datafiles / redo / FRA / backups |
| Usuario (UID) | 999 (Debian) / 70 (Alpine) | 54321 (`oracle`) |
| Primer arranque con volumen vacío | `initdb` + scripts | Creación de la base de datos (minutos) |
| Cambio de versión mayor | `pg_upgrade` / migración | AutoUpgrade / procedimientos de Oracle |
| Backup | `pg_dump`, `pg_basebackup`, pgBackRest | RMAN |

---

## 8. Enfoque profesional DBA

- **Datos siempre en volúmenes con nombre o bind mounts**, nunca en la capa del contenedor ni en volúmenes anónimos.
- **Separar** datos, WAL/redo y backups; los **backups en otro almacenamiento**.
- **Gestionar permisos** (UID numérico, `0700`, SELinux) y verificar los montajes con `inspect`.
- **Proteger contra borrados**: etiquetas, nada de `prune` indiscriminado, cuidado con `rm -v` y `compose down -v`.
- **Backups con las herramientas del motor**; copias de volumen solo en frío o con instantáneas coordinadas.
- **Medir** el almacenamiento (`pg_test_fsync`) y no desactivar la durabilidad.
- **Usar volúmenes con nombre** en Docker Desktop.

---

## 9. Consideraciones técnicas

- **Las variables de inicialización** no tienen efecto sobre un directorio de datos existente.
- **`-v` con una ruta inexistente** crea un directorio vacío propiedad de root.
- **Un volumen no es un backup**.
- **Las copias de archivos en caliente** de una base de datos no son consistentes.
- **NFS/SMB** para datos requiere configuraciones verificadas por el fabricante.
- **Los namespaces de usuario** (rootless) cambian los UID efectivos en el anfitrión.
- **Las rutas de datos** de las imágenes oficiales pueden cambiar entre versiones.

---

## 10. Resumen conceptual

- Los **volúmenes** guardan el estado fuera del contenedor efímero: **volúmenes con nombre**, **bind mounts** y **tmpfs**.
- Para bases de datos: datos en **volumen dedicado**, WAL/redo separados si procede, **backups en otro almacenamiento**, configuración y secretos montados en **solo lectura**.
- Claves: **permisos** (UID, `0700`, SELinux), **primer arranque** (inicialización solo con volumen vacío), **versiones** (mayor incompatible; collation), **durabilidad** (`fsync`).
- **Riesgos**: volúmenes anónimos, `prune`, `rm -v`, `down -v`; copias en caliente inconsistentes.
- **Backups** con las herramientas del motor; los volúmenes no cambian los principios de S40–S52.

---

## 11. Referencias y documentación

- [Docker — Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker — Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker — tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
- [Docker — Storage drivers (overlay2)](https://docs.docker.com/engine/storage/drivers/)
- [Docker Hub — postgres (PGDATA, inicialización, permisos)](https://hub.docker.com/_/postgres)
- [PostgreSQL — Creating a Database Cluster (sistemas de archivos, NFS)](https://www.postgresql.org/docs/current/creating-cluster.html)
- [PostgreSQL — pg_test_fsync](https://www.postgresql.org/docs/current/pgtestfsync.html)
- [Oracle — docker-images: Oracle Database (volúmenes y rutas)](https://github.com/oracle/docker-images/tree/main/OracleDatabase/SingleInstance)
